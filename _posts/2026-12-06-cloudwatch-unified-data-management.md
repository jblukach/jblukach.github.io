---
layout: post
title: "ClickOps #23 - CloudWatch Unified Data Management"
author: "John Lukach"
tags: aws cloudtrail lake logs
---

CloudWatch Unified Data Management was released on December 2nd, 2025, and is recommended as a migration path for CloudTrail Lake customers.

[https://aws.amazon.com/blogs/aws/amazon-cloudwatch-introduces-unified-data-management-and-analytics-for-operations-security-and-compliance/](https://aws.amazon.com/blogs/aws/amazon-cloudwatch-introduces-unified-data-management-and-analytics-for-operations-security-and-compliance/)

I really didn't want to go back to the historic CloudTrail options! 

[![cloudwatch-ingest-enablement](/images/2026/12/06/1-cloudwatch-ingest-enablement.png)](/images/2026/12/06/1-cloudwatch-ingest-enablement.png)

Configure Ingest for the CloudTrail Data Source

[![cloudwatch-ingest-scope](/images/2026/12/06/2-cloudwatch-ingest-scope.png)](/images/2026/12/06/2-cloudwatch-ingest-scope.png)

Provide a Rule Name and Select All Regions

[![cloudwatch-ingest-destination](/images/2026/12/06/3-cloudwatch-ingest-destination.png)](/images/2026/12/06/3-cloudwatch-ingest-destination.png)

Minimum configure the Retention Setting

[![cloudwatch-ingest-data-options](/images/2026/12/06/4-cloudwatch-ingest-data-options.png)](/images/2026/12/06/4-cloudwatch-ingest-data-options.png)

Select the required CloudTrail events to be captured.

Review and click Configure CloudTrail Enablement

[![cloudwatch-ingest-complete](/images/2026/12/06/5-cloudwatch-ingest-complete.png)](/images/2026/12/06/5-cloudwatch-ingest-complete.png)
