---
layout: post
title: "ClickOps #26 - GuardDuty Health Check"
author: "John Lukach"
tags: [aws, guardduty, organizations, eventbridge, centralized-security, health-check]
---

AWS added several new GuardDuty features at pre:Invent 2026:

- Custom Detection Rules
- Threat Detection Rules for Runtime Monitoring
- Expanded RDS Protection
- GuardDuty AI Protection
- AI-Powered Investigations
- Sensitive File Modification Detections

What I really wanted was a way to centralize GuardDuty alerts without requiring Security Hub, so I built a custom solution to aggregate them.

[https://github.com/jblukach/guardduty](https://github.com/jblukach/guardduty)

### Health Check

In the GuardDuty console, open **Settings** and check the findings export frequency. New findings are sent to EventBridge within five minutes; I set updated findings to be sent every 15 minutes.

[![guardduty-check-settings](/images/2026/12/09/1-guardduty-check-settings.png)](/images/2026/12/09/1-guardduty-check-settings.png)

GuardDuty now supports [centralized policies for protection plans](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_policies_guardduty.html). I still like to check the plans in the console.

In the delegated administrator account, open **Protection Plans** and review the enabled plans and member account coverage. Repeat this check in each Region your organization uses.

[![guardduty-review-plans](/images/2026/12/09/2-guardduty-review-plans.png)](/images/2026/12/09/2-guardduty-review-plans.png)
