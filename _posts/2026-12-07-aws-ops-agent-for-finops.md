---
layout: post
title: "ClickOps #24 - AWS Ops Agent for FinOps Preview"
author: "John Lukach"
tags: [aws, finops, aws-billing, cost-management, ops-agent]
---

This walkthrough sets up the AWS Ops Agent for FinOps Preview across an organization, using a delegated administrator account and Billing and Cost Management Data Hub.

## Management account

Budget and cost anomaly emails required a lot of manual work. Delegating access also helps limit who needs access to the management account.

### AWS Ops Agent for FinOps - Preview

[![setup-organization-wide-access](/images/2026/12/07/1-setup-organization-wide-access.png)](/images/2026/12/07/1-setup-organization-wide-access.png)

As described in an earlier post, I created a new, empty account to delegate FinOps Agent access.

[![choose-delegated-administrator](/images/2026/12/07/2-choose-delegated-administrator.png)](/images/2026/12/07/2-choose-delegated-administrator.png)

The AWS Billing and Cost Management Data Hub is the only new management-account component to set up. I also review the existing configuration.

[![optional-cost-management-tools](/images/2026/12/07/3-optional-cost-management-tools.png)](/images/2026/12/07/3-optional-cost-management-tools.png)

Select **Finish setup**.

### Data Hub - Preview

[![data-hub-preview](/images/2026/12/07/4-data-hub-preview.png)](/images/2026/12/07/4-data-hub-preview.png)

Create a dataset in the management account for organization-wide access.

[![data-hub-create-dataset](/images/2026/12/07/5-data-hub-create-dataset.png)](/images/2026/12/07/5-data-hub-create-dataset.png)

## Delegated administrator account

Create an organization-wide agent.

[![create-org-wide-agent](/images/2026/12/07/6-create-org-wide-agent.png)](/images/2026/12/07/6-create-org-wide-agent.png)

Choose a name for the agent. You can change it later.

[![name-your-agent](/images/2026/12/07/7-name-your-agent.png)](/images/2026/12/07/7-name-your-agent.png)

Create the role that provides access to the web UI.

[![create-webui-role](/images/2026/12/07/8-create-webui-role.png)](/images/2026/12/07/8-create-webui-role.png)

Select **Use Data Hub for this agent**.


[![use-data-hub-for-agent](/images/2026/12/07/9-use-data-hub-for-agent.png)](/images/2026/12/07/9-use-data-hub-for-agent.png)

Set up the Slack or Jira integration.

[![third-party-integrations](/images/2026/12/07/10-third-party-integrations.png)](/images/2026/12/07/10-third-party-integrations.png)

Review the configuration and create the agent.

[![review-and-create](/images/2026/12/07/11-review-and-create.png)](/images/2026/12/07/11-review-and-create.png)

In the upper-right corner, click **Open agent with IAM** to access AWS Ops Agent for FinOps. It will already have access to the Data Hub you created.

[![open-agent-with-iam](/images/2026/12/07/12-open-agent-with-iam.png)](/images/2026/12/07/12-open-agent-with-iam.png)

### Slack Integration

Before setting up the connection, add AWS Ops Agent for FinOps to the Slack channels it needs to access.

[![slack-integration-setup](/images/2026/12/07/13-slack-integration-setup.png)](/images/2026/12/07/13-slack-integration-setup.png)

[![authorize-slack-connection](/images/2026/12/07/14-authorize-slack-connection.png)](/images/2026/12/07/14-authorize-slack-connection.png)

[![slack-authorization](/images/2026/12/07/15-slack-authorization.png)](/images/2026/12/07/15-slack-authorization.png)

[![completed-slack-integration](/images/2026/12/07/16-completed-slack-integration.png)](/images/2026/12/07/16-completed-slack-integration.png)

[![slack-channel-access](/images/2026/12/07/17-slack-channel-access.png)](/images/2026/12/07/17-slack-channel-access.png)

### Cost Optimization Hub

Verify the Cost Optimization Hub settings used by the new FinOps agent.

[![cost-optimization-hub](/images/2026/12/07/18-cost-optimization-hub.png)](/images/2026/12/07/18-cost-optimization-hub.png)
