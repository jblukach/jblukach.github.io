---
layout: post
title: "ClickOps #21 - Setup Regions for IAM Identity Center"
author: "John Lukach"
tags: aws iam identity center sso 
---

On February 3rd, 2026, Amazon Web Servcies added multi-region support to AWS IAM Identity Center.

[https://aws.amazon.com/blogs/aws/aws-iam-identity-center-now-supports-multi-region-replication-for-aws-account-access-and-application-use/](https://aws.amazon.com/blogs/aws/aws-iam-identity-center-now-supports-multi-region-replication-for-aws-account-access-and-application-use/)

First, a multi-region Customer Managed KMS key needs to be created.

[![create-customer-kms-key](/images/2026/12/05/1-create-customer-kms-key.png)](/images/2026/12/05/1-create-customer-kms-key.png)

Next, add the alias and descrtipoing for the key being created.

[![add-kms-key-labels](/images/2026/12/05/2-add-kms-key-labels.png)](/images/2026/12/05/2-add-kms-key-labels.png)

Skip, to step 5 to edit the key policy and follow the provided documentation.

[https://docs.aws.amazon.com/singlesignon/latest/userguide/baseline-KMS-key-policy.html](https://docs.aws.amazon.com/singlesignon/latest/userguide/baseline-KMS-key-policy.html)

Make sure to include the managagment and delegated administrator account ids in the resource policy. Once completed, replicate the newly created KMS key to the regions where you want to provide multi-region support for AWS IAM Identity Center.

[![replicate-keys](/images/2026/12/05/3-replicate-keys.png)](/images/2026/12/05/3-replicate-keys.png)

Switch over to the IAM Identity Center Settings.

[![iam-identity-center-settings](/images/2026/12/05/4-iam-identity-center-settings.png)](/images/2026/12/05/4-iam-identity-center-settings.png)

Select the newly created KMS key, if it does not appear in the drop down, review the key policy so IAM Identity Center has the correct access.

[![select-new-kms-key](/images/2026/12/05/5-select-new-kms-key.png)](/images/2026/12/05/5-select-new-kms-key.png)

[![select-key-warning](/images/2026/12/05/6-select-key-warning.png)](/images/2026/12/05/6-select-key-warning.png)

Once the key is enabled, you will have the option to add regions for replication.

[![add-sso-replica-regions](/images/2026/12/05/7-add-sso-replica-regions.png)](/images/2026/12/05/7-add-sso-replica-regions.png)

Click Add

[![region-replication-complete](/images/2026/12/05/8-region-replication-complete.png)](/images/2026/12/05/8-region-replication-complete.png)
