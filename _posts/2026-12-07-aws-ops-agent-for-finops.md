---
layout: post
title: "ClickOps #24 - AWS Ops Agent for FinOps Preview"
author: "John Lukach"
tags: aws agent billing budget cost finops
---

## Management Account

The budget and cost anomaly emails were very manual, and limiting who has access to the management account is a win!

### AWS Ops Agent for FinOps - Preview

[![setup-organization-wide-access](/images/2026/12/07/1-setup-organization-wide-access.png)](/images/2026/12/07/1-setup-organization-wide-access.png)

Previously, we created a new empty account to delegate FinOps Agent access.

[![choose-delegated-administrator](/images/2026/12/07/2-choose-delegated-administrator.png)](/images/2026/12/07/2-choose-delegated-administrator.png)

AWS Billing and Cost Management Data Hub is the only new item to set up, but we will validate the configurations for the rest as well.

[![optional-cost-management-tools](/images/2026/12/07/3-optional-cost-management-tools.png)](/images/2026/12/07/3-optional-cost-management-tools.png)

Finish Setup

### Data Hub - Preview

[![data-hub-preview](/images/2026/12/07/4-data-hub-preview.png)](/images/2026/12/07/4-data-hub-preview.png)

Create Dataset in the Management Account for Organization-wide access

[![data-hub-create-dataset](/images/2026/12/07/5-data-hub-create-dataset.png)](/images/2026/12/07/5-data-hub-create-dataset.png)

## Delegated Administrator Account

Create Organization-wide agent

[![create-org-wide-agent](/images/2026/12/07/6-create-org-wide-agent.png)](/images/2026/12/07/6-create-org-wide-agent.png)

Name your agent; you can change this later.

[![name-your-agent](/images/2026/12/07/7-name-your-agent.png)](/images/2026/12/07/7-name-your-agent.png)

Create role for access to the WebUI

[![create-webui-role](/images/2026/12/07/8-create-webui-role.png)](/images/2026/12/07/8-create-webui-role.png)

Check Use Data Hub for this Agent


[![use-data-hub-for-agent](/images/2026/12/07/9-use-data-hub-for-agent.png)](/images/2026/12/07/9-use-data-hub-for-agent.png)

Set up Slack or Jira

[![third-party-integrations](/images/2026/12/07/10-third-party-integrations.png)](/images/2026/12/07/10-third-party-integrations.png)

Create Agent

[![review-and-create](/images/2026/12/07/11-review-and-create.png)](/images/2026/12/07/11-review-and-create.png)

In the upper right-hand corner, click the “Open agent with IAM” button to access AWS Ops Agent for FinOps, which will already have access to the created Data Hub.

[![open-agent-with-iam](/images/2026/12/07/12-open-agent-with-iam.png)](/images/2026/12/07/12-open-agent-with-iam.png)

### Slack Integration

[![slack-integration-setup](/images/2026/12/07/13-slack-integration-setup.png)](/images/2026/12/07/13-slack-integration-setup.png)

[![authorize-slack-connection](/images/2026/12/07/14-authorize-slack-connection.png)](/images/2026/12/07/14-authorize-slack-connection.png)

[![slack-authorization](/images/2026/12/07/15-slack-authorization.png)](/images/2026/12/07/15-slack-authorization.png)

[![completed-slack-integration](/images/2026/12/07/16-completed-slack-integration.png)](/images/2026/12/07/16-completed-slack-integration.png)

Add AWS Ops Agent for FinOps to specific Slack channels prior to setup.

[![slack-channel-access](/images/2026/12/07/17-slack-channel-access.png)](/images/2026/12/07/17-slack-channel-access.png)

### Cost Optimization Hub

Verify the settings currently configured in Cost Optimization Hub for the new FinOps agent.

[![cost-optimization-hub](/images/2026/12/07/18-cost-optimization-hub.png)](/images/2026/12/07/18-cost-optimization-hub.png)
