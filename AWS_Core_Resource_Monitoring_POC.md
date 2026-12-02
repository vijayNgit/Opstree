# AWS Core Resource Monitoring POC

**Architecture, implementation phases, dashboard coverage and cost considerations**

* **Primary region:** `ap-south-1`
* **CloudFront-scope services:** `us-east-1`
* **Status:** Phases 00–05 implemented as a proof of concept; Phase 05 WAF telemetry and dashboard pipeline validated.

---

## 1. The Big Picture in 30 Seconds

Before any detail, here is the one idea behind this whole POC: AWS already knows how every resource is doing. We just need a way to bring that knowledge into one dashboard, cheaply.

That is where **YACE** comes in. Think of YACE (*Yet Another CloudWatch Exporter*) as a translator and courier. CloudWatch speaks the AWS language. Grafana and VictoriaMetrics speak the Prometheus language. YACE picks up the selected metrics from CloudWatch, translates them to Prometheus format, and hands them over.


> **YACE is the bridge between CloudWatch and Grafana** *(5 stages, 1 bridge)*
>
> * **Produces:** AWS resources (`EC2`, `ALB`, `CloudFront`, `EBS`, `VPC endpoints`, `WAF`)
> * **Stores:** CloudWatch *(native AWS metrics store)*
> * **Translates (You Are Here):** YACE *(5-min polling, serves `:5000`, no agents needed)*
> * **Remembers:** VictoriaMetrics *(scrapes every 60 s, keeps 15 days)*
> * **Shows:** Grafana *(dashboards per phase)*

Nothing is installed on the AWS resources themselves. YACE only reads from CloudWatch.

**How to read it:**

* AWS resources (EC2, ALB, CloudFront, EBS, VPC endpoints, WAF) publish metrics to CloudWatch on their own. Nothing to install on them.
* YACE pulls the metrics we care about from CloudWatch every 5 minutes and exposes them on port `5000`.
* VictoriaMetrics scrapes YACE every 60 seconds and stores the time series for 15 days.
* Grafana queries VictoriaMetrics and draws the phase dashboards.

**One-line summary:** `AWS resource → CloudWatch → YACE → VictoriaMetrics → Grafana`

YACE is the CloudWatch-to-Prometheus bridge. It is not the database and it does not replace CloudWatch.

---

## 2. Executive Summary

The AWS Core Resource Monitoring POC provides a centralized, cost-conscious way to observe selected AWS infrastructure through a single monitoring stack. CloudWatch remains the source of service metrics. YACE collects them, VictoriaMetrics stores them, and Grafana presents them through phase-specific dashboards.

The design deliberately reuses one monitoring EC2 instance, one YACE service, one VictoriaMetrics service, and one Grafana service across all phases. Each phase adds a focused resource group and its own dashboard instead of a new monitoring stack per AWS service.

### What the POC covers

| Phase | Focus | What you can see |
| :--- | :--- | :--- |
| **00** | Foundation and stack health | Exporter availability, EC2 CPU |
| **01** | ALB and CloudFront | Requests, latency, errors, target health, edge traffic |
| **02** | EBS storage | IOPS, throughput, latency, queue length |
| **03** | VPC PrivateLink endpoints | Connections, traffic, drops, endpoint inventory |
| **04** | EC2 fleet | State, CPU, network, status checks |
| **05** | AWS WAF | Allowed, blocked and counted requests, rule activity |

> **Scope note:** This is an infrastructure-monitoring POC, not a full application APM platform. The EC2 fleet dashboard uses CloudWatch-provided CPU, network, and status-check metrics. It does not provide guest operating-system memory or filesystem utilization.

---

## 3. Goals and Design Principles

* **Centralized visibility:** View many AWS resource types from one Grafana.
* **Incremental phases:** Add configuration and dashboards one phase at a time.
* **Reuse shared components:** No separate Prometheus/Grafana stack per phase.
* **Tag-based discovery where practical:** Scope collection with project and phase tags so unrelated infrastructure is not pulled in.
* **Low operational overhead:** Use CloudWatch service metrics through YACE rather than installing an agent on every resource.
* **Controlled retention:** Keep time series for a defined 15 days in this POC.
* **Secure administration:** Use Systems Manager (SSM) instead of routine inbound SSH.
* **Evidence-led dashboards:** Show only metrics that are collected and useful. A panel with no datapoints is not a working signal.

---

## 4. High-Level Architecture

### 4.1 Monitoring data path

This is the same flow as the first diagram, with the working details added: versions, ports, and cadence.

1. AWS services publish their metrics to CloudWatch (`ap-south-1` + `us-east-1`).
2. **YACE (`v0.68.0`)** queries the selected namespaces, regions, dimensions, and statistics, then exposes Prometheus-formatted time series on port `5000`.
3. **VictoriaMetrics (`v1.157.0`)** scrapes YACE every 60 s and stores the series with 15-day retention (listens on `:8428`).
4. **Grafana (`13.3.0`)** queries VictoriaMetrics through the configured datasource and renders the Phase 00–05 dashboards (listens on `:3000`).

*(Monitoring stack · 3 containers on a single `t3.medium` EC2 instance running Docker Compose. The same three containers serve every phase; only the scrape jobs and dashboards change. YACE is the only one of the three containers that calls CloudWatch.)*

### 4.2 Main AWS resource relationships

The architecture separates the **application path** (what users hit) from the **monitoring path** (how we watch it):

* **Application path:** `WAF web ACL (Phase 05)` protects `CloudFront (E1V9SIACLSXZWX, Phase 01)` → `ALB (origin header check, Phase 01)` → `Target group (acm-dev-p01-tg, Phase 01)` → `Backend EC2 (i-0cd9b6c6a40e2c276, Phase 01)` inside `VPC 10.40.0.0/16` in `ap-south-1`.
* **Additional VPC resources:** `EBS gp3 volumes (Phase 02 - backend root volume)` and `VPC endpoints (Phase 03 - SSM + SSM Messages + S3 gateway)`.
* **Monitoring path:** CloudFront and WAF metrics publish to Amazon CloudWatch in `us-east-1`, while EC2, ALB, EBS, and endpoint metrics publish in `ap-south-1`. `Monitoring EC2 (Phase 00 - YACE, VM, Grafana)` reads independently from Amazon CloudWatch via YACE.

### 4.3 Grafana access path

The monitoring stack runs on the monitoring EC2 instance in the primary region. Grafana is reached through a separate CloudFront and VPC-origin path using a Grafana proxy instance:

* **Application distribution:** `E1V9SIACLSXZWX` (`d1eo98zwlq46r5.cloudfront.net`) → Phase 01 ALB.
* **Grafana access distribution:** `E2IGXSVRJZKL25` (`dmapoxd5rvzz4.com`) → VPC origin / Grafana proxy → Grafana on the monitoring host.

Keeping the two paths distinct avoids confusing application delivery with monitoring-console access.

---

## 5. Shared Monitoring Components

| Component | Current implementation | Responsibility |
| :--- | :--- | :--- |
| **Monitoring EC2** | `i-0158333d86d304d5f`, private IP `10.40.1.154`, `t3.medium`, Amazon Linux 2023 | Hosts the monitoring containers |
| **YACE** | `prometheuscommunity/yet-another-cloudwatch-exporter:v0.68.0` | Queries selected CloudWatch metrics, exports Prometheus metrics |
| **VictoriaMetrics** | `victoriametrics/victoria-metrics:v1.157.0` | Scrapes and stores time series, 15-day retention |
| **Grafana** | `grafana/grafana:13.3.0` | Dashboards, visualization, exploration |
| **Docker Compose** | Runs the shared services | Simple deployment and lifecycle management |
| **SSM** | `AmazonSSMManagedInstanceCore` on the monitoring EC2 role | Secure administration and session access |
| **S3** | Project deployment bundle in the project bucket | Stores bootstrap and deployment assets |
| **Grafana datasource** | VictoriaMetrics at `http://victoriametrics:8428` | Connects Grafana to stored metrics |

The containers are `aws-monitoring-yace`, `aws-monitoring-victoriametrics`, and `aws-monitoring-grafana`, shared by all phases.

### 5.1 Collection and storage cadence

* **YACE → CloudWatch:** every `300 seconds` (5 minutes)
* **VictoriaMetrics → YACE:** scrape every `60 seconds`
* **Retention:** `15 days`
* **Ports:** YACE `5000`, VictoriaMetrics `8428`, Grafana `3000`

> A 60-second scrape does not mean YACE calls CloudWatch every 60 seconds. YACE's CloudWatch collection interval stays at five minutes.

---

## 6. Why YACE? Cost and Operational Benefits

### 6.1 What YACE contributes

YACE gives the project one common metrics pipeline for EC2, ALB, CloudFront, EBS, VPC endpoint, and WAF metrics, with no per-resource agents.

### 6.2 Cost-conscious design choices

| Design choice | Benefit |
| :--- | :--- |
| **One shared YACE service** | No separate exporter per phase or service |
| **One shared VictoriaMetrics and Grafana stack** | No duplicated storage or dashboard infrastructure as phases grow |
| **No per-instance agent for basic metrics** | EC2 CPU, network and status checks come from CloudWatch without a guest agent |
| **Tag and phase-scoped collection** | Collects only resources belonging to this POC |
| **Five-minute collection** | Lower polling frequency, suitable for infrastructure overview dashboards |
| **15-day local retention** | Useful short history without keeping samples forever |
| **Standard CloudFront metrics only** | Avoids paid additional metrics such as `CacheHitRate` |
| **S3 gateway endpoint and SSM interface endpoints** | Private S3 and SSM connectivity without a NAT Gateway on these paths |

### 6.3 Honest cost qualifications

* YACE is open source, but it does not make AWS costs disappear. CloudWatch API usage, metric types, data transfer, EC2, EBS, interface endpoints, CloudFront, and storage can all appear on the bill.
* The POC intentionally avoids paid CloudFront additional metrics such as `CacheHitRate`.
* The S3 gateway endpoint has no hourly charge. SSM interface endpoints do have endpoint-hour and data-processing charges, so compare them with a NAT Gateway for the real traffic profile.
* The project budget alert is a notification, not a hard cap. A baseline of about **$39/month** was estimated earlier, while **$25/month** was set as the alert target. Check current billing before treating either number as live cost.
* Five-minute collection is a trade-off. It lowers polling but is not meant for second-by-second incident response.

### 6.4 YACE limitations

YACE exports what CloudWatch exposes and what its scrape jobs are configured to collect. EC2 memory and filesystem utilization are not in the standard EC2 CloudWatch metric set. Those need another guest-level source, such as the CloudWatch Agent or a host exporter.

---

## 7. Phase-by-Phase Implementation

### Phase 00: Foundation and Monitoring Stack

* **Purpose:** Build the base AWS environment and deploy the shared monitoring platform.
* **Infrastructure:**
  * VPC `10.40.0.0/16` in `ap-south-1`.
  * Public subnets `10.40.1.0/24` and `10.40.2.0/24`, Internet Gateway, and routing.
  * Monitoring EC2 `i-0158333d86d304d5f` (`t3.medium`).
  * Docker/Compose bootstrap, SSM access, IAM role with CloudWatch read permissions.
  * S3 deployment bundle and an SSM Parameter Store secret for the Grafana admin password.
  * YACE, VictoriaMetrics, and Grafana containers.
* **Dashboard:** `AWS Core Monitoring – Phase 00 Foundation`
* **Panels:** YACE Availability (`up`), YACE Scrape Status, EC2 CPU Average, EC2 CPU Maximum.
* **What it proves:** The exporter is up, VictoriaMetrics can scrape it, the datasource works, and CloudWatch EC2 CPU metrics reach Grafana.

### Phase 01: ALB and CloudFront Monitoring

* **Purpose:** Observe the delivery path from the CloudFront edge through the ALB to the backend EC2 target.
* **Application path:** CloudFront `E1V9SIACLSXZWX` → ALB → target group `acm-dev-p01-tg` → backend EC2 `i-0cd9b6c6a40e2c276`.
* **Routing note:** The ALB listener uses a custom origin-verification header, so direct requests without the expected header are rejected. The backend health endpoint was verified and the target group confirmed healthy.
* **Dashboard:** `AWS Core Monitoring – Phase 01 ALB + CloudFront`
* **Panels:**
  * *At a Glance:* Request Count, Target Success Rate, 5XX Errors, CloudFront error rates, Unhealthy Targets.
  * *ALB:* Request Count, Target Response Time, HTTP 4XX Errors, HTTP 5XX Errors, Healthy Targets, Unhealthy Targets.
  * *CloudFront:* Requests, Data Transfer, Error Rates.
* **What it proves:** Request volume, target latency, load-balancer and target errors, target health, edge request volume, response time, data transfer, and edge error rates can be viewed together.
* **Collection notes:** ALB metrics come from `ap-south-1`. CloudFront metrics are queried in `us-east-1`. `CacheHitRate` was excluded to avoid the paid additional-metrics subscription. `TargetConnectionErrorCount` gave no useful datapoints in the test window, so it is not presented as a validated signal.

### Phase 02: EBS Storage Monitoring

* **Purpose:** Observe storage activity and performance for the project's EBS `gp3` volumes, including the 8-GiB root volume `vol-09dfc741b154e2b69` on the Phase 01 backend.
* **Dashboard:** `AWS Core Monitoring – Phase 02 EBS` (UID `aws-core-phase02-ebs`)
* **Metrics covered:**
  * Read and write operations (`VolumeReadOps`, `VolumeWriteOps`).
  * Read and write throughput (`VolumeReadBytes`, `VolumeWriteBytes`).
  * Total read and write time (`VolumeTotalReadTime`, `VolumeTotalWriteTime`).
  * Average write latency (`VolumeAvgWriteLatency`).
  * Volume queue length (`VolumeQueueLength`).
  * Utilization and Capacity (how busy the volumes really are and how much headroom they have).
* **What it proves:** Together these separate plain low activity from throughput demand, write latency, and queued I/O. The dashboard is its own phase view on the shared YACE, VictoriaMetrics, and Grafana services.

### Phase 03: VPC Health and PrivateLink Endpoints

* **Purpose:** Monitor the VPC endpoints that keep the private environment reachable, especially those that allow Systems Manager access without a NAT Gateway.
* **Endpoint inventory:**
  * SSM interface endpoint: `vpce-0b5aa5ec4478e5d68`
  * SSM Messages interface endpoint: `vpce-01030abd802115ebc`
  * S3 gateway endpoint: `vpce-018932ed6546ffae5`
  * *Note:* The two SSM interface endpoints provide the private control-plane connectivity for Systems Manager sessions. The S3 gateway endpoint provides private routing to S3. No NAT Gateway or VPN was found in the reviewed VPC inventory.
* **Dashboard:** `AWS Core Monitoring – Phase 03 VPC Health` (12 panels, grouped by purpose)
  * **Active Connections:** current value, average, and maximum.
  * **New Connections:** five-minute sum and trend.
  * **Processed Traffic:** CloudWatch sum and trend.
  * **Packets Dropped:** five-minute sum and trend.
  * **RST Packets:** five-minute sum and received-packet trend.
  * **VPC Infrastructure Inventory:** an assessment snapshot.
* **Collection notes:** The dashboard uses the `AWS/PrivateLinkEndpoints` namespace with endpoint ID dimensions. The inventory snapshot is an assessment view, not live telemetry. `BytesProcessed` is shown as the CloudWatch-reported sum and unit, not silently converted to a byte rate.
* **What it proves:** Endpoint-level connection and traffic behavior can be reviewed next to a record of which endpoints exist.

### Phase 04: EC2 Fleet Monitoring

* **Purpose:** A fleet-level and instance-level view of EC2 state, CPU, network activity, and AWS status checks.
* **Dashboard:** `AWS Core Monitoring – Phase 04 EC2 Fleet Overview` (UID `aws-core-phase04-ec2-v3`)
* **Inventory summary:** Total, running, stopped, and terminated instances, with a region selector initially focused on `ap-south-1`.
* **Panels:**
  * Fleet Average CPU and Fleet Peak CPU.
  * Failed Status Checks.
  * High-CPU Instances (average above 85%) and Low-CPU Instances (average below 5%).
  * Network In + Out, Network In (bytes/sec), Network Out (bytes/sec).
  * Top 5 Instances by CPU.
  * CPU Utilization Average by Instance.
  * CPU Utilization Maximum (spike detection).
  * Instance Status Checks.
* **Collection notes:** The dashboard combines YACE CloudWatch metrics with an EC2 inventory metric that links instance IDs to state. The inventory path needs `ec2:DescribeInstances` permission on the monitoring role.
* **What it proves:** Operators can go from a fleet summary down to individual instances and spot CPU hotspots, idle instances, network patterns, and status-check failures.
* **Scope limitation:** CPU, network, state, and status checks only. No guest memory or filesystem utilization.

### Phase 05: AWS WAF Monitoring

* **Purpose:** Visibility into requests evaluated by AWS WAF on the Phase 01 CloudFront distribution: allowed, blocked, and counted.
* **WAF configuration:**
  * Web ACL: `aws-core-monitoring-dev-phase05-waf`, scope `CLOUDFRONT`, attached to distribution `E1V9SIACLSXZWX`.
  * CloudFront-scope WAF metrics are queried in `us-east-1`.
  * Default action: `Allow`.
  * Rules: `/waf-test-block` (`Block` rule), `/waf-test-count` (`Count` rule).
  * Sampled requests and rule metrics enabled. Managed rules and WAF logging were not part of the initial POC.
* **Dashboard:** `AWS Core Monitoring – Phase 05 WAF` (UID `aws-core-phase05-waf`)
* **Panels:** Allowed Requests, Blocked Requests, Counted Requests, Block Rate, WAF Traffic Trends, Block Rule Activity, Count Rule Activity, and a *How to Read This Dashboard* text panel.
* **Reading the metrics:**
  * `AllowedRequests`: Requests allowed by the web ACL.
  * `BlockedRequests`: Requests blocked by the web ACL.
  * `CountedRequests`: Requests that matched a Count rule. Count does not end evaluation, so the request continues and may still be allowed or blocked.
  * **Block rate:** `BlockedRequests / (AllowedRequests + BlockedRequests) × 100`. Counted requests are excluded because they are rule matches, not a final request outcome.
* **Validated traffic test:** A controlled run of 300 requests produced 210 HTTP `2xx`, 45 HTTP `403`, and 45 HTTP `404` responses. The `403`s came from the Block rule. The `404`s came from the Count path continuing to the origin, which returned `404` for the test path. This shows why HTTP response classes and WAF action metrics are related but not interchangeable.
* **What it proves:** WAF rule matches and enforcement can be observed through the same `CloudWatch → YACE → VictoriaMetrics → Grafana` pipeline as every other phase.

---

## 8. Region and Metric Namespace Reference

| Phase | Resource / metric family | CloudWatch namespace | Region |
| :--- | :--- | :--- | :--- |
| **00** | EC2 foundation CPU | `AWS/EC2` | `ap-south-1` |
| **01** | ALB | `AWS/ApplicationELB` | `ap-south-1` |
| **01** | CloudFront | `AWS/CloudFront` | `us-east-1` |
| **02** | EBS | `AWS/EBS` | `ap-south-1` |
| **03** | VPC endpoint metrics | `AWS/PrivateLinkEndpoints` | `ap-south-1` |
| **04** | EC2 fleet | `AWS/EC2` plus inventory exporter | `ap-south-1` |
| **05** | CloudFront-scope WAF | `AWS/WAFV2` | `us-east-1` |

The monitoring host and most monitored resources are in `ap-south-1`. CloudFront and CloudFront-scope WAF metrics are collected from `us-east-1`. This does not mean the monitoring stack moved to that region.

---

## 9. Security and Operational Considerations

* The monitoring EC2 uses an IAM role for AWS API access. Keep it read-only and scoped to the metrics and inventory operations required.
* SSM handles administration, supported by the SSM interface endpoints and the managed-instance role.
* The Grafana admin password lives in SSM Parameter Store and is supplied at deployment time. Secrets must not be committed to source control.
* The dashboard directory is mounted read-only into Grafana. Change dashboard JSON in project source and deploy it consistently.
* Terraform modules and phases let new resources be added without rebuilding unrelated phases. Review every change with a Terraform plan before apply.
* `terraform destroy` is not used as a routine cost-saving step, since it removes infrastructure instead of pausing or reducing cost.
* The WAF test rules are demonstration rules. Before production, replace them with an application-specific managed and custom rule strategy, tune in Count mode, and check for false positives before enforcing.

---

## 10. Current POC Outcomes

* One monitoring host runs the shared collection, storage, and visualization stack.
* YACE centralizes CloudWatch collection across services and regions.
* VictoriaMetrics provides a Prometheus-compatible store with 15-day retention.
* Grafana serves phase-specific dashboards through one datasource.
* Phase 01 connects edge delivery, load balancing, and backend health.
* Phase 02 adds storage performance. Phase 03 adds private endpoint activity and inventory. Phase 04 adds EC2 fleet state and utilization. Phase 05 adds WAF decisions and rule matches.
* The POC validates the monitoring path and the selected dashboards. By itself it does not establish production-grade high availability, long-term retention, alert coverage for every failure mode, full guest OS telemetry, or a complete security logging/SIEM solution.

---

## 11. Suggested Next Improvements

These are follow-on opportunities, not features already built:

* Add alert rules for sustained CPU pressure, failed status checks, unhealthy ALB targets, abnormal 5xx rates, EBS queue and latency, endpoint drops, and WAF block spikes.
* Add guest-level memory and filesystem telemetry only if needed, accounting for the extra agent, API, and storage cost.
* Add WAF logging to a deliberately chosen destination if request-level investigation is needed. Metrics and sampled requests are not a substitute for full logs.
* Review IAM permissions regularly and keep YACE and the EC2 inventory exporter least-privileged.
* Compare actual AWS billing with the budget alerts and tune collection scope and retention to observed usage.

---

## Appendix A: Key Architecture Summary

| Area | Flow |
| :--- | :--- |
| **Collection** | `CloudWatch → YACE` |
| **Storage** | `YACE → VictoriaMetrics` |
| **Visualization** | `VictoriaMetrics → Grafana` |
| **Administration** | `SSM → monitoring EC2` |
| **Application delivery** | `CloudFront → ALB → target group → backend EC2` |
| **WAF protection** | `WAF web ACL → CloudFront distribution` |
| **Private management connectivity** | `SSM interface endpoints + S3 gateway endpoint` |

---

## Appendix B: Key Resource Identifiers

| Resource | Identifier |
| :--- | :--- |
| **AWS account** | `406617775812` |
| **Primary region** | `ap-south-1` |
| **VPC** | `vpc-002fb0db5d5776eaa` |
| **VPC CIDR** | `10.40.0.0/16` |
| **Monitoring EC2** | `i-0158333d86d304d5f` |
| **Monitoring EC2 private IP** | `10.40.1.154` |
| **Phase 01 backend EC2** | `i-0cd9b6c6a40e2c276` |
| **Phase 01 CloudFront distribution** | `E1V9SIACLSXZWX` |
| **Grafana access CloudFront distribution** | `E2IGXSVRJZKL25` |
| **Phase 05 WAF web ACL** | `aws-core-monitoring-dev-phase05-waf` |
| **S3 project bucket** | `aws-core-monitoring-dev-406617775812-ap-south-1` |
```[cite: 1]
