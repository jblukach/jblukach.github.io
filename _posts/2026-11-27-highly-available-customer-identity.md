---
layout: post
title: "BuildIt #4 - Highly Available Customer Identity"
author: "John Lukach"
tags: [aws, cognito, customer-identity, high-availability, mfa, passkeys, cloudfront]
---

Every application that gets its own login page also gets its own password
table, MFA flow, reset emails, and audit trail. A central identity provider
fixes that, which is why companies pay Okta or Auth0 for one. For customer
sign-in, I built the same core from AWS managed services in two CDK apps:

- [cognito](https://github.com/jblukach/cognito) is the identity provider: a
  Cognito user pool replicated across two Regions, with its login pages at
  `auth.4n6ir.com`.
- [domains](https://github.com/jblukach/domains) is the first application to
  use it: the dashboard at `4n6ir.com` and `www.4n6ir.com`, served by
  CloudFront and a Lambda@Edge function.

They are built to run in separate AWS accounts, so the identity provider is
not tied to any one application.

## How a sign-in works

```text
browser
  --> 4n6ir.com (CloudFront + Lambda@Edge)
  --> auth.4n6ir.com (Cognito)
        us-east-1: primary
        us-west-2: replica
```

The Lambda@Edge function runs on every viewer request and answers it directly;
nothing is forwarded to an origin. `/` is a public landing page. `/login`
starts an OAuth authorization code flow with PKCE and keeps the state, nonce,
and code verifier in an encrypted cookie that expires in ten minutes.

Cognito Managed Login handles the password, the second factor, and passkeys.
On `/callback`, the function exchanges the code using a client secret held in
Secrets Manager, verifies the ID token's signature, issuer, audience, and
nonce, and checks for the `DashboardUsers` group.

The session is three `__Host-` cookies marked `Secure`, `HttpOnly`, and
`SameSite=Lax`: a 15-minute ID token, a 15-minute access token, and a one-day
refresh token encrypted with AES-256-GCM. Refresh tokens rotate on use.
Sign-out is a same-origin POST that revokes the refresh token before clearing
the cookies. An ID token still verifies offline after revocation, so every
signed-in request also presents the access token to Cognito's `userInfo`
endpoint. A copied session stops working as soon as it is revoked, and the
request fails with a 503 if Cognito cannot answer. Images come from
`cdn.4n6ir.com`, a private S3 bucket behind its own CloudFront distribution.

## Two Regions, one issuer

Cognito multi-Region replication keeps a replica of the pool in `us-west-2`
with the same pool ID, app client, and token issuer. A Route 53 health check
requests the primary's login page every 30 seconds. After three consecutive
failures, Cognito serves `auth.4n6ir.com` from the replica. The application's
URLs and token validation do not change.

The edge function follows the same rule. The issuer and client secret are
published in both Regions through shared SSM parameters, a replicated secret,
and a KMS key per Region. Signing keys come from the pool's issuer endpoint in
either Region. The function tries `us-east-1`, then `us-west-2`. It caches
configuration for five minutes and signing keys for an hour.

Know the limits before you rely on it. The replica signs users in, refreshes
tokens, and revokes them. It cannot register users, reset passwords, or edit
profiles. It also
[does not support TOTP](https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-multi-region.html),
so a customer who depends on an authenticator app cannot start a new session
during a failover. Passkeys are not on AWS's list of replica limitations, and
the relying party stays `auth.4n6ir.com`. If failover matters to you, move
customers to passkeys and test it.

## Security from day one

The pool requires MFA: a password plus TOTP, or a passkey with user
verification. The rest is configuration:

- Plus-tier threat protection blocks known-compromised passwords and high-risk
  sign-ins.
- User data is encrypted with a customer-managed, multi-Region KMS key.
- Sign-in events are logged in both Regions, and the pool has deletion
  protection.
- The login domain and the site accept TLS 1.3 only.
- The client secret never reaches the browser. The edge role's secret access
  is limited to the credentials secret, and it can decrypt only through
  Secrets Manager.
- Every response carries a `default-src 'none'` content security policy,
  `nosniff`, `no-store`, and `frame-ancestors 'none'`.
- GitHub Actions deploys both apps through OIDC with no stored AWS keys, and
  runs the unit tests first.

The gaps are just as specific. Neither repository configures AWS WAF or rate
limiting, and there is no HSTS header. The secret is shared with the whole
Domains account rather than one role. Self-registration is open and every
confirmed user joins `DashboardUsers`, so that group is a default, not an
approval step.

## What it takes to run

There are no auth servers, password hashes, or patch schedules to own. Both
apps deploy from `main` on every push and once a month. Cognito keeps up to 14
days of point-in-time recovery for user data. A manual failover is one CLI
call that forces the health check unhealthy.

Adding an application means a new app client and a new entry in the shared
secret, with no new user store. Each application still enforces its own
authorization.

## What it costs

Cognito [bills per monthly active user](https://aws.amazon.com/cognito/pricing/)
with no minimum. The Plus tier used here lists at $0.02 per active user, so
10,000 active customers is about $200 a month before replication, which is a
second per-user add-on. Essentials is $0.015 with the first 10,000 users free,
if you can live without threat protection and with a one-day recovery window.
Route 53, KMS, Secrets Manager, and Lambda@Edge bill by usage.

That pricing is why this fits both ends of the market. A small business pays
for the customers it has, with no seat minimum or contract. A large one gets
multi-Region sign-in and threat protection at a published per-user price.

What the money does not buy is the product around the identity provider.
Administration is the AWS console and CLI. There is no app catalog, support
tooling, or compliance reporting until you build it.
