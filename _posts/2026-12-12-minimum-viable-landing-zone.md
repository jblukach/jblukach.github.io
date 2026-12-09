---
layout: post
title: "BuildIt #5 - Minimum Viable Landing Zone v2"
author: "John Lukach"
tags: [aws, landing-zone, architecture, multi-region, security, observability, cost-management, serverless]
---

With re:Invent 2026 complete, it is time to review the Minimum Viable Landing Zone (MVLZ) after its first year.

In [v1](https://blog.lukach.io/2025/12/26/minimum-viable-landing-zone.html), I documented the new management account. Moving away from Control Tower has worked well for my workloads, and I have since replaced several of the original service choices.

## What changed

### Identity

IAM Identity Center remains the foundation for workforce access. I added multi-Region replication and a customer-managed KMS key, improving on the original [setup](https://blog.lukach.io/2025/12/09/enable-iam-identity-center.html). See [ClickOps #21 - Set Up Regions for IAM Identity Center](https://blog.lukach.io/2026/12/05/setup-regions-for-iam-identity-center.html).

One limitation in my sign-in setup is that direct access through the additional Regions depends on configuring the external identity provider with those Regions' ACS URLs. This step applies to external IdPs; users of the IAM Identity Center directory do not need it. See the [AWS replication guidance](https://docs.aws.amazon.com/singlesignon/latest/userguide/replicate-to-additional-region.html).

### Logging and security monitoring

CloudTrail Lake is no longer part of the design. I followed the [migration plan](https://blog.lukach.io/2026/12/06/cloudtrail-lake-migration.html) and moved to [CloudWatch Unified Data Management](https://blog.lukach.io/2026/12/06/cloudwatch-unified-data-management.html), building on the earlier [CloudWatch Logs Centralization setup](https://blog.lukach.io/2025/12/26/centralized-cloudwatch-observability.html).

GuardDuty remains the threat-detection service. The [health check](https://blog.lukach.io/2026/12/09/guardduty-health-check.html) improves on the original [organization-wide setup](https://blog.lukach.io/2025/12/15/enable-guardduty-threat-monitoring.html).

I also retired Security Hub CSPM. A custom solution now centralizes GuardDuty findings, while [AWS Health and billing notifications](https://blog.lukach.io/2026/12/08/centralized-notifications.html) cover the notifications I still need. I documented the [Security Hub decommission](https://blog.lukach.io/2026/12/10/decommission-security-hub.html); the earlier [Security Hub event-bus setup](https://blog.lukach.io/2025/12/16/use-security-hub-cspm-as-event-bus.html) and [email alert workflow](https://blog.lukach.io/2025/12/17/shipping-basic-security-alerts-to-email.html) are no longer needed.

### FinOps

The [AWS Ops Agent for FinOps Preview](https://blog.lukach.io/2026/12/07/aws-ops-agent-for-finops.html) brings together work from the earlier [Compute Optimizer](https://blog.lukach.io/2025/12/21/enable-compute-optimizer-hub.html) and [cost anomaly monitor](https://blog.lukach.io/2025/12/22/create-cost-anomaly-monitor.html) setups. It also removes the need for the separate [advanced budget alert](https://blog.lukach.io/2025/12/23/create-advanced-budget-alert.html).

### Supply-chain monitoring

I kept [GuardDuty Malware Protection for S3](https://blog.lukach.io/2025/12/20/malware-protection-for-s3-buckets.html) in the Python package publishing workflow. [Amazon Inspector vulnerability scanning](https://blog.lukach.io/2026/12/11/inspector-vulnerability-scans.html) adds a separate check for vulnerabilities in Lambda packages. Inspector currently supports Lambda scanning for Python runtimes through 3.13, so functions using newer runtimes are outside that coverage ([AWS scanning documentation](https://docs.aws.amazon.com/inspector/latest/user/scanning_resources_lambda.html)). The [stacksets](https://github.com/jblukach/stacksets) repository continues to publish package updates.

### What stayed

The [CDK bootstrap](https://blog.lukach.io/2025/12/11/cloud-development-kit-bootstrap.html) and [CodeBuild deployment workflow](https://blog.lukach.io/2025/12/13/setup-codebuild-for-continuous-deployment.html) are still in use. I also kept [Centralized Root Access Management](https://blog.lukach.io/2025/12/18/centralized-root-access-management.html) and [S3 public-access protection](https://blog.lukach.io/2025/12/19/block-all-s3-public-bucket-access.html).

## Environment strategy

- **Development and data processing:** `USE2` (`us-east-2`).
- **High availability:** `USE1` (`us-east-1`) is primary and `USW2` (`us-west-2`) is secondary.
- **Public ingress:** `api.lukach.io` is served by a multi-Region HTTP API Gateway with Route53 failover. USE1 is primary and USW2 is secondary; the [MCP discovery endpoint](https://api.lukach.io/mcp) lists the available APIs.
- **Service access:** Lambda resource-based policies let API Gateway in another account invoke functions; internal AWS workloads can invoke Lambda directly.

These components are built with IaC rather than one-off console steps. The [domains](https://github.com/jblukach/domains) repository manages DNS for `api.lukach.io`, the [api](https://github.com/jblukach/api) repository provisions the network and regional ingress, and [geo](https://github.com/jblukach/geo) is an example application using it.

The MVLZ is not a generic landing-zone template. It is the smallest foundation that supports my current workloads. Its shape changes with those workloads and with AWS releases that introduce capabilities worth adopting.
