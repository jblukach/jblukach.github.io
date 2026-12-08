---
layout: post
title: "ClickOps #1 - New AWS Control Tower Landing Zone 4.0"
author: "John Lukach"
tags: [aws, control-tower, landing-zone, management-account]
---

I was excited about the release of AWS Control Tower landing zone version 4.0 on November 12, 2025, because it added the option to disable AWS Config. I had already been running Control Tower with Config disabled for a long time.

[https://docs.aws.amazon.com/en_us/controltower/latest/userguide//2025-all.html#lz-40](https://docs.aws.amazon.com/en_us/controltower/latest/userguide//2025-all.html#lz-40)

I was hesitant to update my landing zone because the announcement described breaking changes to IAM Identity Center and security roles when Config is disabled. AWS Organizations continues to add services, increasing complexity and the risk of unplanned outages. As with software development, I believe there should be separate development and production landing zones for validating operational and security changes.

What would it take to migrate **"All of the Things!"** to a new AWS environment?

Many of my AWS accounts have been around for a decade and contain years of experiments and iterations. So, hold my Diet Mountain Dew: I am going to try something new. Fingers crossed.

I decided to build a new management account and document the process in three series:

- ClickOps
- Infrastructure as Code (IaC)
- ScriptOps

I first opened and configured a new Amazon Web Services (AWS) account to deploy the Control Tower landing zone.

### Step 1 - Select a landing zone version and configure automatic account enrollment

[![landing zone version selection](/images/2025/12/07/1-landing-zone.png)](/images/2025/12/07/1-landing-zone.png)

### Step 2 - Updated governed regions

[![update governed regions](/images/2025/12/07/2-landing-zone.png)](/images/2025/12/07/2-landing-zone.png)

### Step 3 - Update service integrations

[![update service integrations](/images/2025/12/07/3-landing-zone.png)](/images/2025/12/07/3-landing-zone.png)

[![update service integrations](/images/2025/12/07/4-landing-zone.png)](/images/2025/12/07/4-landing-zone.png)

### Step 4 - Review and update landing zone

[![review and update landing zone](/images/2025/12/07/5-landing-zone.png)](/images/2025/12/07/5-landing-zone.png)

[![review and update landing zone](/images/2025/12/07/6-landing-zone.png)](/images/2025/12/07/6-landing-zone.png)

[![review and update landing zone](/images/2025/12/07/7-landing-zone.png)](/images/2025/12/07/7-landing-zone.png)

AWS Control Tower takes some time to configure a new landing zone. In my setup, I used the Sandbox and Security organizational units (OUs) instead of the Audit and Log Archive accounts in the Core OU. Enabling integrated services would have created the accounts in the Security OU.

I turned off VPC network creation in the Account Factory configuration.

[![edit account factory network configuration](/images/2025/12/07/8-landing-zone.png)](/images/2025/12/07/8-landing-zone.png)

First, Account Factory returned an unknown error. I could still create accounts directly in AWS Organizations.

[![unknown error occurred](/images/2025/12/07/9-landing-zone.png)](/images/2025/12/07/9-landing-zone.png)

Second, I could not register OUs with Control Tower without enabling AWS Config and IAM Identity Center in the landing zone.

[![register ou error](/images/2025/12/07/10-landing-zone.png)](/images/2025/12/07/10-landing-zone.png)

My bigger concern was the impact on the service control policies (SCPs) deployed by Control Tower: the **Region Deny control was not working**.

I had two choices: pay $29 for a Business Support+ plan or leave feedback for the Control Tower team using the link in the bottom-left corner.

[![service feedback link](/images/2025/12/07/11-landing-zone.png)](/images/2025/12/07/11-landing-zone.png)

If Business Support+ were not priced per account, I would have chosen that option to help get this fixed.

[![submit feedback forum](/images/2025/12/07/12-landing-zone.png)](/images/2025/12/07/12-landing-zone.png)
