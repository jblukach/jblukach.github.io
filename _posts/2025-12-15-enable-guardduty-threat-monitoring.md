---
layout: post
title: "ClickOps #9 - Enable GuardDuty Threat Monitoring"
author: "John Lukach"
tags: [aws, guardduty, threat-detection, security-monitoring]
---

Amazon GuardDuty provides security monitoring using CloudTrail, VPC Flow Logs, and Route 53 DNS logs. Enable it in every Region used by the organization. Service control policies (SCPs) do not apply to the management account.

[![enable guardduty](/images/2025/12/15/1-guardduty.png)](/images/2025/12/15/1-guardduty.png)

In the management account, first delegate GuardDuty administration to a dedicated account.

[![guardduty error](/images/2025/12/15/2-guardduty.png)](/images/2025/12/15/2-guardduty.png)

You may see the following error during configuration if GuardDuty is not enabled in the management account.

[![initial guardduty](/images/2025/12/15/3-guardduty.png)](/images/2025/12/15/3-guardduty.png)

Enable **Auto-enable** so new accounts joining the organization receive security monitoring by default.

[![guardduty auto enable](/images/2025/12/15/4-guardduty.png)](/images/2025/12/15/4-guardduty.png)

In addition to the foundational data sources, I enabled S3 Protection to monitor my buckets.

[![enable guardduty](/images/2025/12/15/5-guardduty.png)](/images/2025/12/15/5-guardduty.png)

Click **Enable** to start GuardDuty for the organization in this Region.

[![publish gd findings](/images/2025/12/15/6-guardduty.png)](/images/2025/12/15/6-guardduty.png)

I also increased the frequency at which GuardDuty publishes findings. Repeat the Region-specific setup for the 17 default Regions and any others used by the organization.

[![malware protection](/images/2025/12/15/7-guardduty.png)](/images/2025/12/15/7-guardduty.png)

Finally, return to the management account and enable the delegated administrator's **Permissions** setting. This lets the delegated administrator attach the permissions needed to run malware scans in member accounts. The setting is Region-specific, so repeat it in every Region where you plan to use GuardDuty-initiated malware scans. See the [AWS multi-account malware protection guidance](https://docs.aws.amazon.com/guardduty/latest/ug/configure-malware-protection-guardduty-initiated-multi-account.html).
