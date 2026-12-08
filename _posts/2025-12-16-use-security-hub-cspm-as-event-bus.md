---
layout: post
title: "ClickOps #10 - Use Security Hub CSPM as Event Bus"
author: "John Lukach"
tags: [aws, security-hub, cspm, security-findings, event-bus]
---

I use Security Hub CSPM as a central event bus for security alerts across accounts and Regions.

[![enable security hub](/images/2025/12/16/1-securityhub.png)](/images/2025/12/16/1-securityhub.png)

First, delegate administration to a dedicated Security Hub account before enabling the service in the management account.

[![initial security hub](/images/2025/12/16/2-securityhub.png)](/images/2025/12/16/2-securityhub.png)

Security Hub can automatically enable security standards that I prefer to leave disabled. AWS Config is required to evaluate security standards.

[![delegated administrator](/images/2025/12/16/3-securityhub.png)](/images/2025/12/16/3-securityhub.png)

I also turned off automatic enablement of new security controls.

[![security hub configuration](/images/2025/12/16/4-securityhub.png)](/images/2025/12/16/4-securityhub.png)

### Start centralized configuration

[![security hub configuration](/images/2025/12/16/5-securityhub.png)](/images/2025/12/16/5-securityhub.png)

[![security hub configuration](/images/2025/12/16/6-securityhub.png)](/images/2025/12/16/6-securityhub.png)

[![security hub configuration](/images/2025/12/16/7-securityhub.png)](/images/2025/12/16/7-securityhub.png)

[![security hub configuration](/images/2025/12/16/8-securityhub.png)](/images/2025/12/16/8-securityhub.png)

[![security hub configuration](/images/2025/12/16/9-securityhub.png)](/images/2025/12/16/9-securityhub.png)

[![security hub configuration](/images/2025/12/16/10-securityhub.png)](/images/2025/12/16/10-securityhub.png)

If you encounter errors, remove the centralized configuration policy and delegated administrator before trying again.

[![security hub error](/images/2025/12/16/11-securityhub.png)](/images/2025/12/16/11-securityhub.png)

[![security hub error](/images/2025/12/16/12-securityhub.png)](/images/2025/12/16/12-securityhub.png)
