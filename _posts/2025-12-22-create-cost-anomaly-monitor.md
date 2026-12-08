---
layout: post
title: "ClickOps #16 - Create Cost Anomaly Monitor"
author: "John Lukach"
tags: [aws, cost-anomaly-detection, billing, sns, alerts]
---

AWS automatically created a cost anomaly monitor when I created the management account. I removed the default monitor before setting up my own.

[![cost anomaly](/images/2025/12/22/1-cost-anomaly.png)](/images/2025/12/22/1-cost-anomaly.png)

[![cost anomaly](/images/2025/12/22/2-cost-anomaly.png)](/images/2025/12/22/2-cost-anomaly.png)

[![cost anomaly](/images/2025/12/22/3-cost-anomaly.png)](/images/2025/12/22/3-cost-anomaly.png)

I want to be notified when service costs increase by 10%. I wanted to configure multiple increments, but the console allowed only one AWS Services monitor.

[![cost anomaly](/images/2025/12/22/4-cost-anomaly.png)](/images/2025/12/22/4-cost-anomaly.png)

[![cost anomaly](/images/2025/12/22/5-cost-anomaly.png)](/images/2025/12/22/5-cost-anomaly.png)

An SNS topic is required for notifications, so I used an email subscription.

[![cost anomaly](/images/2025/12/22/6-cost-anomaly.png)](/images/2025/12/22/6-cost-anomaly.png)

[![cost anomaly](/images/2025/12/22/7-cost-anomaly.png)](/images/2025/12/22/7-cost-anomaly.png)
