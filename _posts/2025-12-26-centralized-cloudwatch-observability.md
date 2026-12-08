---
layout: post
title: "ClickOps #20 - Centralized CloudWatch Observability"
author: "John Lukach"
tags: [aws, cloudwatch, log-centralization, observability, cross-account]
---

On [September 17, 2025](https://aws.amazon.com/about-aws/whats-new/2025/09/amazon-cloudwatch-cross-account-cross-region-log-centralization/), Amazon Web Services (AWS) released one of my favorite features of the year: [CloudWatch Logs Centralization](https://aws.amazon.com/blogs/mt/simplifying-log-management-using-amazon-cloudwatch-logs-centralization/).

The first copy of centralized logs has no additional ingestion or cross-Region data transfer charges. Customers still pay standard CloudWatch storage and feature charges.

Centralizing logs reduces the complexity of security monitoring and alerting by providing a single view. I was also able to use an organization-level view for CloudWatch alarms instead of creating them per function, making it easier to find Lambda functions in an error state. This significantly reduced my monthly spend.

First, enable trusted access for CloudWatch in the management account.

[![centralized cloudwatch](/images/2025/12/26/1-cloudwatch.png)](/images/2025/12/26/1-cloudwatch.png)

[![centralized cloudwatch](/images/2025/12/26/2-cloudwatch.png)](/images/2025/12/26/2-cloudwatch.png)

[![centralized cloudwatch](/images/2025/12/26/3-cloudwatch.png)](/images/2025/12/26/3-cloudwatch.png)

Next, register the delegated administrator for CloudWatch.

[![centralized cloudwatch](/images/2025/12/26/4-cloudwatch.png)](/images/2025/12/26/4-cloudwatch.png)

[![centralized cloudwatch](/images/2025/12/26/5-cloudwatch.png)](/images/2025/12/26/5-cloudwatch.png)

Switch to the new CloudWatch account and configure it as the monitoring account. Since the first copy is free, I selected all data sources for the organization.

[![centralized cloudwatch](/images/2025/12/26/6-cloudwatch.png)](/images/2025/12/26/6-cloudwatch.png)

[![centralized cloudwatch](/images/2025/12/26/7-cloudwatch.png)](/images/2025/12/26/7-cloudwatch.png)

Next, link all accounts using organization StackSets. Deploy them in each Region with unique identifiers, and enable CloudWatch telemetry configuration in every Region you use.

[![centralized cloudwatch](/images/2025/12/26/8-cloudwatch.png)](/images/2025/12/26/8-cloudwatch.png)

[![centralized cloudwatch](/images/2025/12/26/9-cloudwatch.png)](/images/2025/12/26/9-cloudwatch.png)

Configure a centralization rule to consolidate CloudWatch data in the central USE2 Region in the CloudWatch account.

[![centralized cloudwatch](/images/2025/12/26/10-cloudwatch.png)](/images/2025/12/26/10-cloudwatch.png)

[![centralized cloudwatch](/images/2025/12/26/11-cloudwatch.png)](/images/2025/12/26/11-cloudwatch.png)

[![centralized cloudwatch](/images/2025/12/26/12-cloudwatch.png)](/images/2025/12/26/12-cloudwatch.png)

[![centralized cloudwatch](/images/2025/12/26/13-cloudwatch.png)](/images/2025/12/26/13-cloudwatch.png)

Finally, enable resource tags on telemetry to unlock advanced CloudWatch features in each Region you use.

[![centralized cloudwatch](/images/2025/12/26/14-cloudwatch.png)](/images/2025/12/26/14-cloudwatch.png)

My first use case is a CloudWatch alarm that monitors Lambda error metrics in active Regions and triggers an SNS topic to send an email alert. The code is available in my [cloudwatch](https://github.com/jblukach/cloudwatch) repository.
