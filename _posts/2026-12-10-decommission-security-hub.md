---
layout: post
title: "ClickOps #27 - Decommission Security Hub"
author: "John Lukach"
tags: [aws, security-hub, cspm, organizations, centralized-security, security-findings]
---

Security Hub CSPM was only being used to centralize security findings across multiple AWS accounts and Regions. Since it was no longer needed for that purpose, I removed its organization-level management and disabled the service.

Before disabling Security Hub CSPM, decide whether you need to retain any findings. Disabling it stops generating and ingesting findings and disables standards and controls. AWS permanently deletes archived findings after 30 days, active findings after 90 days, and insights and configuration settings after 90 days. Export anything you need to keep before proceeding. See the [AWS guidance for disabling Security Hub CSPM](https://docs.aws.amazon.com/securityhub/latest/userguide/securityhub-disable.html).

### Disable CSPM through the central policy

In the delegated administrator account's home Region, open **Settings** > **Configuration** and edit the policy that enables Security Hub CSPM. Set Security Hub CSPM to **Disabled**, review the account scope, and save and apply the policy. Applying this change across the organization disables CSPM in the policy's target accounts and linked Regions.

[![securityhub-find-policies](/images/2026/12/10/1-securityhub-find-policies.png)](/images/2026/12/10/1-securityhub-find-policies.png)

[![disable-security-hub-policies](/images/2026/12/10/2-disable-security-hub-policies.png)](/images/2026/12/10/2-disable-security-hub-policies.png)

[![save-policy-apply](/images/2026/12/10/3-save-policy-apply.png)](/images/2026/12/10/3-save-policy-apply.png)

### Change accounts to self-managed

Next, change the relevant organization accounts or organizational units from centrally managed to **Self-managed**. Review the selected scope before applying the change; the console warns that it can override existing configurations. Self-managed accounts keep their current settings, but they are no longer configured through central policies.

[![securityhub-find-organization](/images/2026/12/10/4-securityhub-find-organization.png)](/images/2026/12/10/4-securityhub-find-organization.png)

[![select-self-managed](/images/2026/12/10/5-select-self-managed.png)](/images/2026/12/10/5-select-self-managed.png)

[![review-and-apply](/images/2026/12/10/6-review-and-apply.png)](/images/2026/12/10/6-review-and-apply.png)

Once the accounts and organizational units are no longer associated with the policies, delete the policies that are no longer needed.

[![delete-all-policies](/images/2026/12/10/7-delete-all-policies.png)](/images/2026/12/10/7-delete-all-policies.png)

Then switch the organization from **Central configuration** to **Local configuration** in **Settings** > **Configuration**. Leave the options to automatically enable Security Hub CSPM and its default standards for new accounts off if the goal is to fully retire it. This change only stops central management; it does not disable Security Hub CSPM in existing accounts.

[![switch-local-configuration](/images/2026/12/10/8-switch-local-configuration.png)](/images/2026/12/10/8-switch-local-configuration.png)

### Remove account associations and aggregation

Disassociate all member accounts from Security Hub CSPM. This removes their relationship with the delegated administrator, but does not itself disable the service in those accounts.

[![disassociate-all-accounts](/images/2026/12/10/9-disassociate-all-accounts.png)](/images/2026/12/10/9-disassociate-all-accounts.png)

In **Settings** > **Regions**, stop cross-Region aggregation by selecting **No home Region**. Findings will no longer be replicated to a home Region.

[![no-home-region](/images/2026/12/10/10-no-home-region.png)](/images/2026/12/10/10-no-home-region.png)

From the organization's management account, remove the delegated administrator for Security Hub CSPM. Using the console removes the delegated administrator across Regions.

[![remove-delegated-administrator](/images/2026/12/10/11-remove-delegated-administrator.png)](/images/2026/12/10/11-remove-delegated-administrator.png)

### Disable CSPM in the management and delegated administrator accounts

Finally, disable Security Hub CSPM in the delegated administrator account and the organization's management account.

[![disable-security-hub](/images/2026/12/10/12-disable-security-hub.png)](/images/2026/12/10/12-disable-security-hub.png)
