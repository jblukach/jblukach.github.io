---
layout: post
title: "ClickOps #23 - CloudWatch Unified Data Management"
author: "John Lukach"
tags: [aws, cloudwatch, cloudtrail, unified-data-management, logging]
---

CloudWatch Unified Data Management was released on December 2, 2025, and is recommended as a migration path for CloudTrail Lake customers.

[https://aws.amazon.com/blogs/aws/amazon-cloudwatch-introduces-unified-data-management-and-analytics-for-operations-security-and-compliance/](https://aws.amazon.com/blogs/aws/amazon-cloudwatch-introduces-unified-data-management-and-analytics-for-operations-security-and-compliance/)

I did not want to go back to the older CloudTrail options.

[![cloudwatch-ingest-enablement](/images/2026/12/06/1-cloudwatch-ingest-enablement.png)](/images/2026/12/06/1-cloudwatch-ingest-enablement.png)

Configure ingestion for the CloudTrail data source.

[![cloudwatch-ingest-scope](/images/2026/12/06/2-cloudwatch-ingest-scope.png)](/images/2026/12/06/2-cloudwatch-ingest-scope.png)

Enter a rule name and select all Regions.

[![cloudwatch-ingest-destination](/images/2026/12/06/3-cloudwatch-ingest-destination.png)](/images/2026/12/06/3-cloudwatch-ingest-destination.png)

At minimum, configure the retention setting.

[![cloudwatch-ingest-data-options](/images/2026/12/06/4-cloudwatch-ingest-data-options.png)](/images/2026/12/06/4-cloudwatch-ingest-data-options.png)

Select the CloudTrail events to capture.

Review the settings, then click **Configure CloudTrail enablement**.

[![cloudwatch-ingest-complete](/images/2026/12/06/5-cloudwatch-ingest-complete.png)](/images/2026/12/06/5-cloudwatch-ingest-complete.png)
