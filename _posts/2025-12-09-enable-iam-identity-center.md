---
layout: post
title: "ClickOps #3 - Enable IAM Identity Center"
author: "John Lukach"
tags: [aws, iam-identity-center, sso, access-management]
---

For this landing zone, I chose us-east-2 (USE2) for IAM Identity Center because I prefer not to depend on us-east-1 (USE1), where I have experienced more AWS outages.

[![enable iam identity center](/images/2025/12/09/1-identity-center.png)](/images/2025/12/09/1-identity-center.png)

First, create an administrator user with a verified email address. Then set up multi-factor authentication (MFA).

[![create new user details](/images/2025/12/09/2-identity-center.png)](/images/2025/12/09/2-identity-center.png)

[![create new user details](/images/2025/12/09/3-identity-center.png)](/images/2025/12/09/3-identity-center.png)

Next, create an administrator permission set.

[![create permission set](/images/2025/12/09/4-identity-center.png)](/images/2025/12/09/4-identity-center.png)

[![create permission set](/images/2025/12/09/5-identity-center.png)](/images/2025/12/09/5-identity-center.png)

[![create permission set](/images/2025/12/09/6-identity-center.png)](/images/2025/12/09/6-identity-center.png)

Then assign the administrator user and permission set to the accounts in the organization.

Assigning administrator permissions from the management account is important because it helps protect the identity provider (IdP) from privilege escalation.

Next, create a dedicated **identity** account and delegate IAM Identity Center administration to it. This avoids requiring the IAM team to access the management account or deploy resources there. The delegated administrator cannot change permission settings in the management account.

[![assign account permmissions](/images/2025/12/09/7-identity-center.png)](/images/2025/12/09/7-identity-center.png)

[![assign account permmissions](/images/2025/12/09/8-identity-center.png)](/images/2025/12/09/8-identity-center.png)

[![assign account permmissions](/images/2025/12/09/9-identity-center.png)](/images/2025/12/09/9-identity-center.png)

Finally, name the instance and choose an AWS Access Portal URL. Changing this URL later requires a support ticket.

Log out of the management account's root user and access the organization through the single sign-on portal.
