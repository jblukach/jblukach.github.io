---
layout: post
title: "ClickOps #8 - Configure CloudTrail Lake Logging"
author: "John Lukach"
tags: [aws, cloudtrail, cloudtrail-lake, centralized-logging]
---

CloudTrail Event History is available by default and retains events for 90 days in each account and Region. I use CloudTrail Lake to centralize events with one-year retention, avoiding the extra work of managing S3 logs.

First, delegate CloudTrail administration to a dedicated account to reduce the workload in the management account.

[![delegated administrator](/images/2025/12/14/1-cloudtrail.png)](/images/2025/12/14/1-cloudtrail.png)

[![delegated administrator](/images/2025/12/14/2-cloudtrail.png)](/images/2025/12/14/2-cloudtrail.png)

Switch to the delegated administrator account to configure CloudTrail Lake.

[![cloudtrail lake](/images/2025/12/14/3-cloudtrail.png)](/images/2025/12/14/3-cloudtrail.png)

### Create the event data store

[![cloudtrail lake](/images/2025/12/14/4-cloudtrail.png)](/images/2025/12/14/4-cloudtrail.png)

[![cloudtrail lake](/images/2025/12/14/5-cloudtrail.png)](/images/2025/12/14/5-cloudtrail.png)

### Choose the events to capture

[![cloudtrail lake](/images/2025/12/14/6-cloudtrail.png)](/images/2025/12/14/6-cloudtrail.png)

[![cloudtrail lake](/images/2025/12/14/7-cloudtrail.png)](/images/2025/12/14/7-cloudtrail.png)

### Configure event enrichment and large events (optional)

[![cloudtrail lake](/images/2025/12/14/8-cloudtrail.png)](/images/2025/12/14/8-cloudtrail.png)

Termination protection is now enabled by default, so one less step for a new deployment!

[![cloudtrail lake](/images/2025/12/14/9-cloudtrail.png)](/images/2025/12/14/9-cloudtrail.png)

[![cloudtrail lake](/images/2025/12/14/10-cloudtrail.png)](/images/2025/12/14/10-cloudtrail.png)
