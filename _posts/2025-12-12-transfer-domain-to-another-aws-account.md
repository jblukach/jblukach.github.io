---
layout: post
title: "ClickOps #6 - Transfer Domain to Another AWS Account"
author: "John Lukach"
tags: [aws, route53, dns, domain-transfer, hosted-zone]
---

Now that CloudFormation StackSets has deployed the Cloud Development Kit (CDK) bootstrap template, I can use infrastructure as code (IaC) from my GitHub profile to create Route 53 public hosted zones.

[https://github.com/jblukach/domains](https://github.com/jblukach/domains)

Create the hosted zone in the destination account before updating the name servers from the existing account. This avoids interrupting DNS.

[![transfer domain out](/images/2025/12/12/1-registered-domains.png)](/images/2025/12/12/1-registered-domains.png)

[![transfer domain out](/images/2025/12/12/2-registered-domains.png)](/images/2025/12/12/2-registered-domains.png)

[![transfer domain out](/images/2025/12/12/3-registered-domains.png)](/images/2025/12/12/3-registered-domains.png)

Once the new hosted zone is serving DNS, transfer the registered domain. First, turn off the transfer lock; this triggers a security email notification.

[![transfer lock](/images/2025/12/12/4-registered-domains.png)](/images/2025/12/12/4-registered-domains.png)

After turning off the transfer lock, start the domain transfer to the destination AWS account.

[![transfer domain out](/images/2025/12/12/5-registered-domains.png)](/images/2025/12/12/5-registered-domains.png)

[![transfer domain out](/images/2025/12/12/6-registered-domains.png)](/images/2025/12/12/6-registered-domains.png)

[![transfer domain out](/images/2025/12/12/7-registered-domains.png)](/images/2025/12/12/7-registered-domains.png)

In the destination AWS account, select the domain and enter the generated password. Previously, this step required a support ticket and delayed the transfer.

[![transfer domain in](/images/2025/12/12/8-registered-domains.png)](/images/2025/12/12/8-registered-domains.png)

[![transfer domain in](/images/2025/12/12/9-registered-domains.png)](/images/2025/12/12/9-registered-domains.png)

Remember to turn the transfer lock back on.

[![transfer lock](/images/2025/12/12/10-registered-domains.png)](/images/2025/12/12/10-registered-domains.png)
