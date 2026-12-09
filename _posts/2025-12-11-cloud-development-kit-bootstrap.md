---
layout: post
title: "ClickOps #5 - Cloud Development Kit Bootstrap"
author: "John Lukach"
tags: [aws, cdk, cloudformation, stacksets, bootstrap]
---

I use CloudFormation StackSets to deploy the Cloud Development Kit (CDK) bootstrap template across the organization as I move from ClickOps to infrastructure as code (IaC). First, enable trusted access for CloudFormation StackSets in the management account.

[![organization trust](/images/2025/12/11/1-stacksets.png)](/images/2025/12/11/1-stacksets.png)

I created a dedicated StackSets account and registered it as a delegated administrator from the management account.

[![delegated administrator](/images/2025/12/11/2-stacksets.png)](/images/2025/12/11/2-stacksets.png)

In the StackSets account, create an S3 bucket to host the CDK bootstrap CloudFormation template.

[https://github.com/jblukach/cdkv2/blob/main/bootstrap/template.yaml](https://github.com/jblukach/cdkv2/blob/main/bootstrap/template.yaml)

[![s3 bucket](/images/2025/12/11/3-stacksets.png)](/images/2025/12/11/3-stacksets.png)

[![s3 bucket](/images/2025/12/11/4-stacksets.png)](/images/2025/12/11/4-stacksets.png)

[![s3 bucket](/images/2025/12/11/5-stacksets.png)](/images/2025/12/11/5-stacksets.png)

The bucket policy needs to allow organization members to list the bucket and download its objects.

[![bucket policy](/images/2025/12/11/6-stacksets.png)](/images/2025/12/11/6-stacksets.png)

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Principal": {
                "AWS": "*"
            },
            "Action": "s3:ListBucket",
            "Resource": "arn:aws:s3:::stacksets-deployment-lukach-io",
            "Condition": {
                "StringEquals": {
                    "aws:PrincipalOrgID": "o-xxxxxxxxxx"
                }
            }
        },
        {
            "Effect": "Allow",
            "Principal": {
                "AWS": "*"
            },
            "Action": "s3:GetObject",
            "Resource": "arn:aws:s3:::stacksets-deployment-lukach-io/*",
            "Condition": {
                "StringEquals": {
                    "aws:PrincipalOrgID": "o-xxxxxxxxxx"
                }
            }
        }
    ]
}
```

Now create a service-managed StackSet to configure the required IAM permissions.

[![stacksets](/images/2025/12/11/7-stacksets.png)](/images/2025/12/11/7-stacksets.png)

### Choose a template

[![stacksets](/images/2025/12/11/8-stacksets.png)](/images/2025/12/11/8-stacksets.png)

### Specify stack set details

[![stacksets](/images/2025/12/11/9-stacksets.png)](/images/2025/12/11/9-stacksets.png)

[![stacksets](/images/2025/12/11/10-stacksets.png)](/images/2025/12/11/10-stacksets.png)

### Configure stack set options

[![stacksets](/images/2025/12/11/11-stacksets.png)](/images/2025/12/11/11-stacksets.png)

### Set deployment options

[![stacksets](/images/2025/12/11/12-stacksets.png)](/images/2025/12/11/12-stacksets.png)

[![stacksets](/images/2025/12/11/13-stacksets.png)](/images/2025/12/11/13-stacksets.png)

### Review

Review the StackSet configuration, then submit it to deploy the CDK bootstrap permissions to the selected accounts and Regions.
