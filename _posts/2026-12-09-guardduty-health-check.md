---
layout: post
title: "ClickOps #26 - GuardDuty Health Check"
author: "John Lukach"
tags: [aws, guardduty, organizations, centralized-security, health-check]
---

A bunch of new features were added to GuardDuty for pre:Invent 2026.

• Custom Detection Rules
• Threat Detection Rules for Runtime Monitoring
• Expanded RDS Protection
• GuardDuty AI Protection
• AI-Powered Investigations
• Sensitive File Modification Detections

What I really wanted was a way to centralize GuardDuty alerts without needing Security Hub, so I built a custom solution to aggregate them.

[https://github.com/jblukach/guardduty](https://github.com/jblukach/guardduty)

### Health Check

I always like to double-check that the 15-minute dwell time for EventBridge events is set.

[![guardduty-check-settings](/images/2026/12/09/1-guardduty-check-settings.png)](/images/2026/12/09/1-guardduty-check-settings.png)

GuardDuty added the capability to centrally manage policies for enabled protection plans.

[https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_guardduty.html](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_guardduty.html)

It might still be easier to flip through the 17 default regions to guarantee the required protection plans are enabled in the delegated administrator account.

[![guardduty-review-plans](/images/2026/12/09/2-guardduty-review-plans.png)](/images/2026/12/09/2-guardduty-review-plans.png)
