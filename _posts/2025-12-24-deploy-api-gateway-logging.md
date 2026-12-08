---
layout: post
title: "ClickOps #18 - Deploy API Gateway Logging"
author: "John Lukach"
tags: [aws, api-gateway, cloudwatch, logging]
---

I prefer managing resources with infrastructure as code (IaC), but some configuration still requires a console step. Although the Cloud Development Kit (CDK) can create the API Gateway role for writing logs to CloudWatch, I could not use it to perform the one-time configuration in each Region.

[![api gateway logs](/images/2025/12/24/1-api-logging.png)](/images/2025/12/24/1-api-logging.png)

[![api gateway logs](/images/2025/12/24/2-api-logging.png)](/images/2025/12/24/2-api-logging.png)

[![api gateway logs](/images/2025/12/24/3-api-logging.png)](/images/2025/12/24/3-api-logging.png)

I also ran into an issue configuring logging for the automatically created `$Default` stage of an API Gateway HTTP API using CDK constructs.

[![api gateway logs](/images/2025/12/24/4-api-logging.png)](/images/2025/12/24/4-api-logging.png)

[![api gateway logs](/images/2025/12/24/5-api-logging.png)](/images/2025/12/24/5-api-logging.png)

[![api gateway logs](/images/2025/12/24/6-api-logging.png)](/images/2025/12/24/6-api-logging.png)

[![api gateway logs](/images/2025/12/24/7-api-logging.png)](/images/2025/12/24/7-api-logging.png)
