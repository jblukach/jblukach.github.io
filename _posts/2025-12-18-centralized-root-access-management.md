---
layout: post
title: "ClickOps #12 - Centralized Root Access Management"
author: "John Lukach"
tags: [aws, organizations, root-access-management, mfa, identity-security]
---

Securing each root user and enabling multi-factor authentication (MFA) is essential. As an organization grows, managing root access account by account becomes harder. AWS Root Access Management can simplify this work.

[![enable root access](/images/2025/12/18/1-rootaccess.png)](/images/2025/12/18/1-rootaccess.png)

[![enable root access](/images/2025/12/18/2-rootaccess.png)](/images/2025/12/18/2-rootaccess.png)

As with the other services in this series, I want to limit activity in the management account by delegating administration to the identity account for the IAM team.

[![enable root access](/images/2025/12/18/3-rootaccess.png)](/images/2025/12/18/3-rootaccess.png)

[![enable root access](/images/2025/12/18/4-rootaccess.png)](/images/2025/12/18/4-rootaccess.png)

The number of supported features has not expanded much since the original release.

[![root access features](/images/2025/12/18/5-rootaccess.png)](/images/2025/12/18/5-rootaccess.png)
