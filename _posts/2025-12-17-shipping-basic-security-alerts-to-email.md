---
layout: post
title: "ClickOps #11 - Shipping Basic Security Alerts to Email"
author: "John Lukach"
tags: [aws, guardduty, security-hub, eventbridge, sns, email-alerts]
---

If an alert fires and no one hears about it, what is the point?

For a simple starting point, use Amazon Simple Notification Service (SNS) and an EventBridge rule to email GuardDuty findings from the centralized Security Hub.

### Create an SNS topic

[![sns topic](/images/2025/12/17/1-securityalert.png)](/images/2025/12/17/1-securityalert.png)

### Create an email subscription

[![sns subscription](/images/2025/12/17/2-securityalert.png)](/images/2025/12/17/2-securityalert.png)

[![sns subscription](/images/2025/12/17/3-securityalert.png)](/images/2025/12/17/3-securityalert.png)

### Confirm the email subscription

[![sns email validation](/images/2025/12/17/4-securityalert.png)](/images/2025/12/17/4-securityalert.png)

[![sns email validation](/images/2025/12/17/5-securityalert.png)](/images/2025/12/17/5-securityalert.png)

### Create an EventBridge rule

[![eventbridge rule](/images/2025/12/17/6-securityalert.png)](/images/2025/12/17/6-securityalert.png)

[![eventbridge rule](/images/2025/12/17/7-securityalert.png)](/images/2025/12/17/7-securityalert.png)

[![eventbridge rule](/images/2025/12/17/8-securityalert.png)](/images/2025/12/17/8-securityalert.png)

[![eventbridge rule](/images/2025/12/17/9-securityalert.png)](/images/2025/12/17/9-securityalert.png)

[![eventbridge rule](/images/2025/12/17/10-securityalert.png)](/images/2025/12/17/10-securityalert.png)
