---
layout: post
title: "ClickOps #22 - CloudTrail Lake Migration"
author: "John Lukach"
tags: aws cloudtrail lake logs
---

Starting May 31st, 2026, new customers would no longer have access to AWS CloudTrail Lake. A real shame when Amazon Web Services got the service right!

[https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-lake-service-availability-change.html](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-lake-service-availability-change.html)

[![cloudtrail-lake-actions](/images/2026/12/06/1-cloudtrail-lake-actions.png)](/images/2026/12/06/1-cloudtrail-lake-actions.png)

Two migration options exist: stop ingesting the logs and retain the CloudTrail Lake event data store until the logs age out or export to CloudWatch to meet your retention requirements.

[![export-to-cloudwatch](/images/2026/12/06/2-export-to-cloudwatch.png)](/images/2026/12/06/2-export-to-cloudwatch.png)

Once that is complete, you need to stop log ingestion either way.

[![stop-ingesting-logs](/images/2026/12/06/3-stop-ingesting-logs.png)](/images/2026/12/06/3-stop-ingesting-logs.png)

Next, turn off the termination protection.

[![change-termination-protection](/images/2026/12/06/4-change-termination-protection.png)](/images/2026/12/06/4-change-termination-protection.png)

Finally, delete the event data store, with a 7-day recovery window.

[![delete-event-data-store](/images/2026/12/06/5-delete-event-data-store.png)](/images/2026/12/06/5-delete-event-data-store.png)
