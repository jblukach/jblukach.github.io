---
layout: post
title: "ClickOps #22 - CloudTrail Lake Migration"
author: "John Lukach"
tags: [aws, cloudtrail-lake, cloudwatch, migration, data-retention]
---

Since May 31, 2026, new customers have not been able to access CloudTrail Lake. That is disappointing, especially after AWS had made the service so useful.

[https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-lake-service-availability-change.html](https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-lake-service-availability-change.html)

[![cloudtrail-lake-actions](/images/2026/12/06/1-cloudtrail-lake-actions.png)](/images/2026/12/06/1-cloudtrail-lake-actions.png)

There are two migration options: stop ingesting logs and retain the CloudTrail Lake event data store until the data ages out, or export the data to CloudWatch to meet your retention requirements.

[![export-to-cloudwatch](/images/2026/12/06/2-export-to-cloudwatch.png)](/images/2026/12/06/2-export-to-cloudwatch.png)

Whichever option you choose, stop log ingestion when the migration is complete.

[![stop-ingesting-logs](/images/2026/12/06/3-stop-ingesting-logs.png)](/images/2026/12/06/3-stop-ingesting-logs.png)

Next, turn off termination protection.

[![change-termination-protection](/images/2026/12/06/4-change-termination-protection.png)](/images/2026/12/06/4-change-termination-protection.png)

Finally, delete the event data store. AWS provides a seven-day recovery window.

[![delete-event-data-store](/images/2026/12/06/5-delete-event-data-store.png)](/images/2026/12/06/5-delete-event-data-store.png)
