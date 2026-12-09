---
layout: post
title: "BuildIt #1 - Minimum Viable Landing Zone v1"
author: "John Lukach"
tags: [aws, control-tower, landing-zone, security, aws-config]
---

AWS Control Tower became generally available on June 24, 2019, as a managed service for governing AWS accounts. It followed AWS Landing Zone, a manual collection of best practices. [AWS Organizations Formation](https://github.com/org-formation) launched its first landing zone release on March 10, 2020, and the initial [Landing Zone Accelerator on AWS](https://github.com/awslabs/landing-zone-accelerator-on-aws) followed on May 23, 2022, to address gaps in the managed service.

I spent six years working around Control Tower to make it fit my needs, especially its AWS Config requirement. The November 12, 2025 release of AWS Control Tower landing zone version 4.0 pushed me to build my own **Minimum Viable Landing Zone (MVLZ)**.

Control Tower still has many console steps during initial setup. For each task, I had to decide whether a one-time console change was simpler than investing time in infrastructure as code (IaC).

## Identity and access

### IAM Identity Center and single sign-on (SSO)

I started with a new management account and configured IAM Identity Center so I could stop using the **root** user for routine access.

- [ClickOps #3 - Enable IAM Identity Center](https://blog.lukach.io/2025/12/09/enable-iam-identity-center.html)

## Logging and security monitoring

### Centralized CloudTrail and CloudWatch logging

A bug with account creation required a support ticket, delaying my CloudTrail Lake setup for mission-critical logging.

- [ClickOps #8 - Configure CloudTrail Lake Logging](https://blog.lukach.io/2025/12/14/configure-cloudtrail-lake-logging.html)

CloudWatch Logs Centralization provides a single view for logs, simplifying security investigations and observability.

- [ClickOps #20 - Centralized CloudWatch Observability](https://blog.lukach.io/2025/12/26/centralized-cloudwatch-observability.html)

### Threat detection and alerting

I enabled GuardDuty for threat detection and used Security Hub CSPM to centralize findings across accounts and Regions. I then added email notifications for those findings.

- [ClickOps #9 - Enable GuardDuty Threat Monitoring](https://blog.lukach.io/2025/12/15/enable-guardduty-threat-monitoring.html)
- [ClickOps #10 - Use Security Hub CSPM as Event Bus](https://blog.lukach.io/2025/12/16/use-security-hub-cspm-as-event-bus.html)
- [ClickOps #11 - Shipping Basic Security Alerts to Email](https://blog.lukach.io/2025/12/17/shipping-basic-security-alerts-to-email.html)

### Preventive controls

I have seen the consequences of root users without MFA and public S3 buckets. Both risks can be reduced with preventive controls.

- [ClickOps #12 - Centralized Root Access Management](https://blog.lukach.io/2025/12/18/centralized-root-access-management.html)
- [ClickOps #13 - Block All S3 Public Bucket Access](https://blog.lukach.io/2025/12/19/block-all-s3-public-bucket-access.html)

### Cost management and alerts

I monitor costs for budgetary and security reasons. Unexpected EC2 spending could indicate a cryptominer or a new AWS service that needs a security review.

- [ClickOps #15 - Enable Compute Optimizer Hub](https://blog.lukach.io/2025/12/21/enable-compute-optimizer-hub.html)
- [ClickOps #16 - Create Cost Anomaly Monitor](https://blog.lukach.io/2025/12/22/create-cost-anomaly-monitor.html)
- [ClickOps #17 - Create Advanced Budget Alert](https://blog.lukach.io/2025/12/23/create-advanced-budget-alert.html)

## Application migration

With the MVLZ in place, I can spend more time on security and less time maintaining infrastructure. I ported the [MaxMind GeoLite2](https://github.com/jblukach/geolite) stack to the new AWS environment to confirm that it works as expected.

### Continuous deployment

I use the Cloud Development Kit (CDK) for IaC and AWS CodeBuild for continuous deployment, with GitHub OpenID Connect (OIDC) for authentication.

- [ClickOps #5 - Cloud Development Kit Bootstrap](https://blog.lukach.io/2025/12/11/cloud-development-kit-bootstrap.html)
- [ClickOps #7 - Setup CodeBuild for Continuous Deployment](https://blog.lukach.io/2025/12/13/setup-codebuild-for-continuous-deployment.html)

### Centralized domain name system (DNS)

I transferred my domains to a central AWS account to simplify management, using the [domains](https://github.com/jblukach/domains) repository.

- [ClickOps #6 - Transfer Domain to another AWS Account](https://blog.lukach.io/2025/12/12/transfer-domain-to-another-aws-account.html)

### Centralized network ingress

I moved from distributed ingress to a centralized model using API Gateway from the [api](https://github.com/jblukach/api) repository. Route 53 provides multi-Region failover. I prefer IaC, but CDK issues required me to configure a couple of settings in the console.

- [ClickOps #18 - Deploy API Gateway Logging](https://blog.lukach.io/2025/12/24/deploy-api-gateway-logging.html)
- [ClickOps #19 - Route53 Failover Routing Policy](https://blog.lukach.io/2025/12/25/route53-failover-routing-policy.html)

### Patching

An earlier project, [packages](https://blog.lukach.io/2025/03/23/aws-lambda-layer-patching.html), was over-engineered. I simplified the process and now use the [stacksets](https://github.com/jblukach/stacksets) repository to publish updated Python packages weekly. GuardDuty Malware Protection for S3 scans the packages stored in S3.

- [ClickOps #14 - Malware Protection for S3 Buckets](https://blog.lukach.io/2025/12/20/malware-protection-for-s3-buckets.html)

### Centralized data processing

The [MaxMind GeoLite2](https://github.com/jblukach/geolite) service runs in USE1 and USW2 with DNS failover. Its data processing runs in USE2, where I do not need the same level of availability.

## Next steps

I still need to expand the service control policies (SCPs) to match the controls in my previous landing zone. The foundation will continue to need iterative improvements.
