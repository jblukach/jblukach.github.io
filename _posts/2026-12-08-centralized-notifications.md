---
layout: post
title: "ClickOps #25 - Centralized Notifications"
author: "John Lukach"
tags: [aws, organizations, aws-health, user-notifications, slack, aws-billing]
---

I want AWS Health and billing notifications in Slack instead of relying on email alone. This setup uses a delegated administrator account to manage the notifications.

## Management account

Enable the organizational view in the AWS Health Dashboard.

[![enable-organizational-health-view](/images/2026/12/08/1-enable-organizational-health-view.png)](/images/2026/12/08/1-enable-organizational-health-view.png)

Register the delegated administrator for AWS Health using the command line. Replace `123456789012` with the account ID.

```bash
aws organizations register-delegated-administrator --account-id 123456789012 --service-principal health.amazonaws.com
```

In AWS User Notifications, enable trusted access and register the delegated administrator through the console.

[![user-notifications-delegated](/images/2026/12/08/2-user-notifications-delegated.png)](/images/2026/12/08/2-user-notifications-delegated.png)

[![register-delegated-administrator](/images/2026/12/08/3-register-delegated-administrator.png)](/images/2026/12/08/3-register-delegated-administrator.png)

## Delegated administrator account

Set up the Slack workspace in Amazon Q Developer in chat applications, formerly AWS Chatbot.

[![configured-slack-chat](/images/2026/12/08/4-configured-slack-chat.png)](/images/2026/12/08/4-configured-slack-chat.png)


[![allow-slack-access](/images/2026/12/08/5-allow-slack-access.png)](/images/2026/12/08/5-allow-slack-access.png)


[![configure-slack-channel](/images/2026/12/08/6-configure-slack-channel.png)](/images/2026/12/08/6-configure-slack-channel.png)

Configure a Slack channel for the notifications.

[![slack-channel-settings-one](/images/2026/12/08/7-slack-channel-settings-one.png)](/images/2026/12/08/7-slack-channel-settings-one.png)


[![slack-channel-settings-two](/images/2026/12/08/8-slack-channel-settings-two.png)](/images/2026/12/08/8-slack-channel-settings-two.png)


[![slack-channel-integrated](/images/2026/12/08/9-slack-channel-integrated.png)](/images/2026/12/08/9-slack-channel-integrated.png)

In AWS User Notifications, configure the managed subscriptions for AWS Health and Billing and Cost Management.

[![managed-user-notifications](/images/2026/12/08/10-managed-user-notifications.png)](/images/2026/12/08/10-managed-user-notifications.png)


[![aws-health-notifications](/images/2026/12/08/11-aws-health-notifications.png)](/images/2026/12/08/11-aws-health-notifications.png)


[![aws-billing-notifications](/images/2026/12/08/12-aws-billing-notifications.png)](/images/2026/12/08/12-aws-billing-notifications.png)


For each subscription, review the email contacts and add the Slack channel as a delivery channel.

[![managed-subscriptions](/images/2026/12/08/13-managed-subscriptions.png)](/images/2026/12/08/13-managed-subscriptions.png)


[![add-slack-channel](/images/2026/12/08/14-add-slack-channel.png)](/images/2026/12/08/14-add-slack-channel.png)
