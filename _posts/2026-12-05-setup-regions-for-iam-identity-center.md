---
layout: post
title: "ClickOps #21 - Set Up Regions for IAM Identity Center"
author: "John Lukach"
tags: [aws, iam-identity-center, multi-region, kms, key-replication]
---

On February 3, 2026, Amazon Web Services added multi-Region support to AWS IAM Identity Center.

[https://aws.amazon.com/blogs/aws/aws-iam-identity-center-now-supports-multi-region-replication-for-aws-account-access-and-application-use/](https://aws.amazon.com/blogs/aws/aws-iam-identity-center-now-supports-multi-region-replication-for-aws-account-access-and-application-use/)

First, create a multi-Region customer-managed KMS key.

[![create-customer-kms-key](/images/2026/12/05/1-create-customer-kms-key.png)](/images/2026/12/05/1-create-customer-kms-key.png)

Add an alias and description for the key.

[![add-kms-key-labels](/images/2026/12/05/2-add-kms-key-labels.png)](/images/2026/12/05/2-add-kms-key-labels.png)

Follow the linked documentation, starting at step 5, to edit the key policy.

[https://docs.aws.amazon.com/singlesignon/latest/userguide/baseline-KMS-key-policy.html](https://docs.aws.amazon.com/singlesignon/latest/userguide/baseline-KMS-key-policy.html)

Include the management and delegated administrator account IDs in the key policy. Then replicate the KMS key to each Region where you want to enable multi-Region support for IAM Identity Center.

[![replicate-keys](/images/2026/12/05/3-replicate-keys.png)](/images/2026/12/05/3-replicate-keys.png)

Open the IAM Identity Center settings.

[![iam-identity-center-settings](/images/2026/12/05/4-iam-identity-center-settings.png)](/images/2026/12/05/4-iam-identity-center-settings.png)

Select the new KMS key. If it does not appear in the list, review the key policy and confirm that IAM Identity Center has the required access.

[![select-new-kms-key](/images/2026/12/05/5-select-new-kms-key.png)](/images/2026/12/05/5-select-new-kms-key.png)

[![select-key-warning](/images/2026/12/05/6-select-key-warning.png)](/images/2026/12/05/6-select-key-warning.png)

After enabling the key, add the Regions where you want to replicate it.

[![add-sso-replica-regions](/images/2026/12/05/7-add-sso-replica-regions.png)](/images/2026/12/05/7-add-sso-replica-regions.png)

Click **Add** to finish.

[![region-replication-complete](/images/2026/12/05/8-region-replication-complete.png)](/images/2026/12/05/8-region-replication-complete.png)
