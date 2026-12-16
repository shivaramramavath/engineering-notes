# Metrics Monitoring & Alerting (TSDB) (Classic System Design Problem)

> Write-heavy time-series ingestion and alerting pipeline where cardinality explosion—not raw sample volume—is the primary existential threat, requiring Gorilla/XOR compression, downsampling, and strict label-cardinality guardrails.

| Metadata | Value |
| :--- | :--- |
| **Type** | Classic Design Problem |
| **Level** | Advanced |
| **Prerequisites** | [LSM Trees & Time-Series Storage](../../07-cs-fundamentals/system-design-fundamentals/README.md), [Kafka & Stream Processing](../../06-project-patterns/README.md) |
| **Time to Read** | 25–35 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [Requirements & Clarifying Questions](#1-requirements--clarifying-questions)
2. [Capacity Estimation (Worked Math)](#2-capacity-estimation-worked-math)
3. [API Design](#3-api-design)
4. [Data Model & Storage Choices](#4-data-model--storage-choices)
5. [High-Level Architecture & Request Flows](#5-high-level-architecture--request-flows)
6. [Deep Dives (Hardest Parts)](#6-deep-dives-hardest-parts)
7. [The Scaling Path (1x -> 10x -> 100x -> Multi-Region)](#7-the-scaling-path-1x---10x---100x---multi-region)
8. [Bottlenecks & Hot Spots](#8-bottlenecks--hot-spots)
9. [Handling Unexpected Traffic (Spikes, Storms & Degradation)](#9-handling-unexpected-traffic-spikes-storms--degradation)
10. [Failure Scenarios Table](#10-failure-scenarios-table)
11. [Consistency & Correctness Choices](#11-consistency--correctness-choices)
12. [Security & Abuse Prevention](#12-security--abuse-prevention)
13. [Observability & SLOs](#13-observability--slos)
14. [Cost & Efficiency](#14-cost--efficiency)
15. [Trade-Offs & Alternatives](#15-trade-offs--alternatives)
16. [Curveball Follow-Up Questions](#16-curveball-follow-up-questions)
17. [Strong vs Weak Interview Answer](#17-strong-vs-weak-interview-answer)
18. [Further Reading](#18-further-reading)

---

## 1. Requirements & Clarifying Questions

### Functional Requirements
- **Metric Ingestion:** Collect numeric time-series samples `(metric_name, labels{}, timestamp, value)` at 10–15 s resolution.
- **Querying & Dashboards:** Range queries (`rate()`, `sum by (az)`, `histogram_quantile()`) over recent hours (raw) and months (downsampled).
- **Alerting:** Evaluate alert rules (e.g., `error_rate > 1% for 5m`) continuously and route notifications (PagerDuty, Slack, Webhook) with deduplication and grouping.

### Non-Functional Requirements
- **Write-heavy:** 99%+ writes, < 1% reads; ingestion must stay available even during infrastructure outages (when operators need dashboards most!).
- **Low alert latency:** Alerts fire within 30–60 s of threshold breach.
- **Retention:** 15 days raw (15 s), 90 days 5-min rollup, 2 years 1-hour rollup.

### Clarifying Questions to Ask
1. *Pull (Prometheus scrape) vs. Push (OTel/StatsD agent)?* (Support **both**: local agent scrapes targets or receives OTLP push, batches, and remote-writes compressed chunks.)
2. *What is the cardinality limit?* (Must enforce per-tenant/per-metric active series limits to prevent OOM from unbounded labels like `user_id` or `request_id`.)
3. *Does monitoring share the same failure domain as the app?* (No—control plane and alerting must run in an isolated cluster/region.)

---

## 2. Capacity Estimation (Worked Math)

**Assumptions (illustrative):**
- **Monitored hosts/pods:** 100,000
- **Active metrics (series) per host:** 200
- **Scrape/emit interval:** 15 seconds
- **Compression:** Gorilla/XOR time-series compression (~1.5 bytes/sample vs 16 B uncompressed)

**Worked Calculations:**
- **Active Time Series:**
  $$100{,}000 \times 200 = 20{,}000{,}000\text{ active series}$$
- **Ingestion Rate (Samples/sec):**
  $$\frac{20{,}000{,}000}{15\text{ s}} \approx 1{,}333{,}333\text{ samples/s}$$
- **10x / 100x Spike (e.g., Kubernetes pod churn / deployment):**
  - **10x:** ~13.3M samples/s (or 200M active series during a bad deploy!)
  - **100x:** ~133M samples/s
- **Ingestion Bandwidth:**
  - **Uncompressed (16 B/sample):** $1{,}333{,}333 \times 16\text{ B} \approx 21.33\text{ MB/s}$
  - **Compressed (~1.5 B/sample):** $1{,}333{,}333 \times 1.5\text{ B} \approx 2.00\text{ MB/s}$
- **Daily Storage (Compressed Raw):**
  $$1{,}333{,}333 \times 86{,}400\text{ s} \times 1.5\text{ B} \approx 0.17\text{ TB/day} \quad (\text{30 days} \approx 5.2\text{ TB})$$

---

## 3. API Design

- **Ingest (`POST /v1/metrics/write`):** Snappy/Zstd-compressed Protobuf (Prometheus Remote Write / OTLP) batches.
- **Query (`GET /v1/query_range?query=rate(http_requests_total[5m])&start=...&end=...&step=60s`):** Returns array of `{metric: labels, values: [[ts, val], ...]}`.
- **Alert Rule (`POST /v1/alerts/rules`):** `{expr, for_duration, severity, route_group}`.

---

## 4. Data Model & Storage Choices

1. **Inverted Index (for Label Matching):**
   - Maps `label_name=label_value -> roaring_bitmap(series_id)`.
   - Enables fast filtering like `{env="prod", service="checkout", status=~"5.."}` by intersecting compressed bitmaps.
2. **Time-Series Chunk Store (Gorilla/XOR + LSM/Blocks):**
   - Each `series_id` appends `(timestamp, float64)` into a 2-hour in-memory block using **delta-of-delta encoding** for timestamps (often 1 bit!) and **XOR encoding** for float values (~1.3–1.5 B/sample).
   - Flushed every 2 hours as immutable blocks to **Object Storage (S3)** with a local NVMe cache for the last 24–48 hours.
3. **Downsampled Rollup Blocks:**
   - Background compactor computes `min`, `max`, `sum`, `count` at 5-min and 1-hour resolutions so 90-day dashboard queries scan 20x–240x fewer samples.

---

## 5. High-Level Architecture & Request Flows

```mermaid
flowchart LR
    APP["App Pods / Exporters"] -->|"Scrape / OTLP"| AG["Local Collector Agent (Batch + Compress)"]
    AG -->|"Remote Write (Zstd)"| ING["Ingestor Router (Consistent Hash by Series)"]
    ING -->|"Append + WAL"| TSDB["TSDB Ingesters (Mem Blocks + NVMe)"]
    TSDB -->|"Flush 2h Blocks"| S3["Object Storage (S3)"]
    COMP["Compactor & Downsampler"] -->|"Read/Merge/Rollup"| S3
    Q["Query Engine (Querier)"] -->|"Recent (<6h)"| TSDB
    Q -->|"Historical"| S3
    AE["Alert Evaluator"] -->|"Poll Rules (15s)"| Q
    AE -->|"Fire/Dedup"| AM["Alertmanager (PagerDuty / Slack)"]
```

*Legend: Agents batch and compress samples locally; Ingestors shard by series hash into in-memory Gorilla blocks flushed to S3. Queriers merge recent in-memory samples with historical S3 blocks; Alert Evaluators run decoupled from dashboards.*

---

## 6. Deep Dives (Hardest Parts)

### 6.1 Cardinality Explosion (The #1 TSDB Killer)
- Adding a high-cardinality label like `user_id` or `trace_id` turns 1 metric into 50,000,000 series. Every new series allocates an entry in the **Inverted Index** and an open in-memory chunk buffer, causing OOM crashes.
- **Defenses:**
  1. **Edge Relabeling / Drop Rules:** Collector agents strip banned labels (`user_id`, `ip`, `url_path` without normalization) before shipping.
  2. **Per-Tenant Active Series Quota:** Ingestor tracks active series count per tenant; rejects new series with `429` once quota is exceeded (while still accepting samples for *existing* series!).
  3. **Use Logs/Traces for High Cardinality:** Metrics are for bounded aggregates; unbounded IDs belong in logs/traces.

### 6.2 Gorilla / XOR Compression
- Timestamps are usually periodic (e.g., every 15s: `t0, t0+15, t0+30`). Delta-of-delta `(t2 - t1) - (t1 - t0)` is `0`, encoded as a single `0` bit!
- Consecutive float values (CPU %, memory) change slowly; `XOR(v_curr, v_prev)` has many leading/trailing zeros, shrinking 64-bit floats to ~1–2 bytes on average.

### 6.3 Alerting Reliability & Deduplication
- **Problem:** An incident causes 500 pods to breach latency SLO simultaneously—if each fires an alert, on-call gets 500 pages.
- **Solution:** **Alertmanager** groups alerts by `(cluster, service, alertname)` into a single notification, applies **inhibition rules** (e.g., if `ClusterDown` is firing, suppress `PodHighLatency`), and uses a gossip/Raft state store to prevent duplicate pages across HA Alertmanager replicas.

---

## 7. The Scaling Path (1x -> 10x -> 100x -> Multi-Region)

| Scale | Ingestion Rate | Architecture Changes |
| :--- | :--- | :--- |
| **1x** | 1.33M samples/s | 6–10 TSDB Ingestors (3x replication), S3 block storage, 2 HA Alert Evaluators. |
| **10x** | 13.3M samples/s | Shard by `tenant_id + series_hash`; separate **Query Frontend** with result caching and query splitting (split 30-day query into 30x 1-day parallel subqueries). |
| **100x** | 133M samples/s | Cell-based TSDB clusters per region/BU; **Streaming Recording Rules** pre-aggregate `sum(rate(...))` at ingestion time so raw high-res series can expire in 24h. |
| **Multi-Region** | Global | **Store locally, query globally.** Each region runs its own TSDB + Alerting (so a WAN cut never blinds local alerting). Global Querier fans out read queries across regional Store Gateways. |

---

## 8. Bottlenecks & Hot Spots

1. **Tenant / Metric Hot Shard:** One massive metric (e.g., `http_requests_total` with 1M label combinations) hashed only by `metric_name` lands on one ingestor.
   - **Fix:** Hash by `(metric_name, sorted_label_set)` so each individual series distributes uniformly.
2. **Heavy Regex Queries (`{pod=~".*"}` over 30 days):** Scans millions of series in the inverted index.
   - **Fix:** Enforce query timeouts, max series scanned per query (e.g., 100k series), and Query Frontend per-tenant concurrency limits.

---

## 9. Handling Unexpected Traffic (Spikes, Storms & Degradation)

- **Deployment / Rolling Restart Cardinality Spike:** Deploying 5,000 new pods creates 5,000 new `pod_id` values every few minutes, temporarily 5x–10x-ing active series.
  - **Defense:** Provision ingester RAM with 2x headroom for churn; aggressively compact and evict stale series (no samples for 15 min) from memory to disk.
- **Dashboard Refresh Storm (Incident Thundering Herd):** During an outage, 500 engineers open Grafana simultaneously with 5-second auto-refresh.
  - **Defense:**
    1. **Query Result Caching & Coalescing (Singleflight)** in the Query Frontend (aligned to `step` boundaries, e.g., 60s).
    2. **Priority Shedding:** Protect **Ingestion** and **Alert Evaluation** first! Shed ad-hoc/long-range dashboard queries (`503 Query Shed`) before letting ingesters drop samples.
- **Agent Buffer Overflow during Network Partition:** Agents buffer compressed samples in a bounded disk ring-buffer (e.g., 1–2 hours). On reconnect, agents **pace** backfill writes (`max_backoff` + token bucket) so they don't DDoS the recovering TSDB.

---

## 10. Failure Scenarios Table

| Failure | Impact | Detection | Automated Mitigation |
| :--- | :--- | :--- | :--- |
| **Ingestor pod crashes** | Recent (< 2h) un-flushed samples at risk | Heartbeat miss | 3x replication factor on write (quorum 2/3) + WAL replay on restart. |
| **Cardinality bomb from bad deploy** | Ingester OOM risk | Active series rate-of-change alert | Per-tenant series cap trips (`429`); offending metric quarantined automatically. |
| **S3 / Object Store slow** | Historical queries slow; compaction lags | S3 p99 > 1s alert | Serve recent data from local NVMe; Shed > 7-day queries temporarily. |
| **Alert Evaluator down** | Missed alerts (silent failure!) | **Dead-Man's Switch** (`Watchdog` alert) | External heartbeat (e.g., Healthchecks/PagerDuty) pages on-call if `Watchdog` stops firing every 60s. |

---

## 11. Consistency & Correctness Choices

- **Eventual Consistency for Reads:** Samples ingested in the last 1–2 seconds may not yet appear in queries; acceptable for monitoring.
- **Out-of-Order Samples:** Network retries can deliver older timestamps. Buffer a small out-of-order window (e.g., 15–30 minutes) in an in-memory sorted buffer before sealing Gorilla chunks.
- **Alert "For" Duration:** Require a condition to hold for `N` consecutive evaluations (e.g., `for: 5m`) to avoid paging on single-sample scrape glitches.

---

## 12. Security & Abuse Prevention

- **Tenant Isolation:** Require mTLS / API keys; inject `tenant_id` at the gateway (never trust client-supplied `tenant_id` in query strings) to prevent cross-tenant data leaks.
- **Query DoS:** Limit max query time range, max regex length, and max memory per query.

---

## 13. Observability & SLOs

- **Who monitors the monitoring?** Run a minimal **meta-monitoring** stack (plus an external Dead-Man's Switch) in a separate failure domain.
- **SLOs:** Ingestion availability $\ge 99.95\%$; Alert evaluation lag < 30 s; Dashboard p99 < 2 s.

---

## 14. Cost & Efficiency

- **Dominant Cost:** RAM on ingestors (proportional to active series) and S3 GET/PUT requests for queries.
- **Optimizations:**
  - **Recording Rules:** Precompute expensive aggregations at ingest/eval time.
  - **Aggressive Downsampling:** Drop raw 15 s samples after 15 days; keep 5m/1h rollups.
  - **Drop Unused Metrics:** Identify metrics with 0 dashboard/alert references over 30 days and drop them at the collector agent.

---

## 15. Trade-Offs & Alternatives

| Choice | Alternative | Why Chosen / Trade-Off |
| :--- | :--- | :--- |
| **Custom TSDB (Gorilla + S3)** | PostgreSQL / Relational | 10–20x better compression and write throughput; no B-tree write amplification. |
| **Local Agent + Remote Write** | Central server pulling all pods | Agents scale linearly with hosts, buffer locally during network blips, and pre-compress. |
| **Strict Series Quotas** | Unlimited dynamic labels | Prevents one bad deploy from taking down monitoring for the entire company. |

---

## 16. Curveball Follow-Up Questions

<details>
<summary>1. Why do counters reset on pod restart, and how does `rate()` handle it?</summary>

- **Answer:** Cumulative counters (`http_requests_total`) reset to `0` when a process restarts. `rate()` detects a drop (`v[i] < v[i-1]`) and treats `v[i]` as a post-reset increment added to the running total, avoiding negative spikes.
</details>

<details>
<summary>2. How do you compute accurate p99 latency across 1,000 pods?</summary>

- **Answer:** Never average percentiles (`avg(p99)` is mathematically invalid!). Emit **cumulative histograms** (`le` buckets) or **DDSketch / T-Digest** per pod, sum the bucket counts across pods (`sum by (le) (rate(latency_bucket[5m]))`), and interpolate the 99th percentile on the aggregated histogram.
</details>

<details>
<summary>3. What is a "Dead-Man's Switch" in alerting, and why is it mandatory?</summary>

- **Answer:** A synthetic alert rule (`vector(1)`) that is *always* firing and sends a heartbeat every minute to an external SaaS (e.g., PagerDuty). If the monitoring system itself crashes or loses internet access, the heartbeat stops and the external service pages the on-call engineer.
</details>

<details>
<summary>4. How do you handle sparse metrics (e.g., a batch job that runs once a day)?</summary>

- **Answer:** Do not keep sparse series pinned in ingestor RAM all day. Flush inactive series after 15–30 minutes of no samples, and mark series staleness explicitly when a target shuts down so `rate()` doesn't extrapolate stale values for 5 minutes.
</details>

<details>
<summary>5. Pull vs. Push: when does Push beat Pull?</summary>

- **Answer:** Pull (scraping) works great for long-lived services and gives automatic `up` health detection. Push (OTLP/StatsD) is required for **short-lived serverless/batch jobs** (which may exit before a 15 s scrape) and edge devices behind NATs.
</details>

---

## 17. Strong vs Weak Interview Answer

| Aspect | Weak Answer | Strong Answer |
| :--- | :--- | :--- |
| **Storage** | "Store metrics in MySQL or Cassandra as `(ts, val)` rows." | Inverted index (roaring bitmaps) + Gorilla/XOR compressed chunks in memory flushed to S3 + downsampled rollups. |
| **Failure / Spikes** | "Just auto-scale the database." | **Cardinality quotas**, collector ring-buffer with paced backfill, Query Frontend singleflight caching, and shedding dashboards to protect ingestion/alerting. |
| **Alerting** | "Query DB every second and send email." | Decoupled alert evaluators, Alertmanager grouping/inhibition, and an external **Dead-Man's Switch**. |

---

## 18. Further Reading
- [Gorilla: A Fast, Scalable, In-Memory Time Series Database (Pelkonen et al., VLDB 2015)](https://www.vldb.org/pvldb/vol8/p1816-teller.pdf)
- [Prometheus & Cortex/Mimir Architecture](https://prometheus.io/docs/introduction/overview/)

---

**Navigation:** [Prev: Distributed Job Scheduler & Cron](./09-distributed-job-scheduler-and-cron.md) | [Module Index](./README.md) | [Next: Distributed Log Aggregation System](./11-distributed-log-aggregation-system.md)
