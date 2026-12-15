# Ad Click Aggregation & Fraud Detection (Classic System Design Problem)

> Design a high-throughput, auditable ad-click aggregation and real-time fraud detection pipeline that guarantees accurate billing counts, sub-minute advertiser dashboards, and resilience against 100x bot-click floods.

| Metadata | Value |
| :--- | :--- |
| **Type** | Classic Design Problem |
| **Level** | Advanced |
| **Prerequisites** | [System Design Fundamentals](../../07-cs-fundamentals/system-design-fundamentals/README.md), [Project Patterns](../../06-project-patterns/README.md) |
| **Time to Read** | 30–35 minutes |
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
- **Click Redirect & Capture:** Redirect users to the advertiser's landing page with minimal latency while durably logging the click event (`click_id`, `ad_id`, `campaign_id`, `user_id`, `ip`, `ua`, `ts`).
- **Real-Time Aggregation:** Aggregate valid click counts per `(ad_id, campaign_id, minute/hour)` for live advertiser dashboards and budget pacing (pause campaign immediately when budget is exhausted).
- **Deduplication & Fraud Filtering:** Filter duplicate clicks (double-taps, page refreshes) and bot/click-farm traffic *before* billing.
- **Auditability & Reconciliation (Lambda/Kappa):** Financial billing requires exact, reproducible numbers even if real-time streams experience late data or outages.

### Non-Functional Requirements
- **Redirect Latency:** `GET /click` p99 `< 30 ms` (never block redirect on fraud ML or DB writes).
- **Throughput:** Hundreds of thousands of clicks/sec at peak; survive 100x bot-click floods.
- **Correctness:** **Effectively-once** billing counts (no double-charging advertisers on Kafka/Flink retries).
- **Freshness:** Dashboard & budget-pacing lag `< 30–60 seconds`.

---

## 2. Capacity Estimation (Worked Math)

### Assumptions (Illustrative)
- **Volume:** 5B ad clicks/day.
- **Peak Factor:** 4x peak-to-average.
- **Click Payload:** 512 bytes.
- **Deduplication Window:** 1 hour (sliding/tumbling) for fast duplicate-click suppression.

### Worked Math
- **Average Click QPS:**
  $$\frac{5 \times 10^9}{86{,}400\text{ s}} \approx 57{,}870\text{ clicks/s}$$
- **Peak Click QPS (4x):**
  $$57{,}870 \times 4 \approx 231{,}481\text{ clicks/s}$$
- **10x Spike:** $\approx 2.31\text{M clicks/s}$; **100x Bot Flood:** $\approx 23.15\text{M clicks/s}$.
- **1-Hour Peak Clicks (for Dedup State):**
  $$231{,}481 \times 3{,}600\text{ s} \approx 833{,}333{,}333\text{ clicks}$$
- **Bloom Filter Memory for 1-Hour Dedup ($p = 0.001$ false positive):**
  $$m = \left\lceil -\frac{n \ln p}{(\ln 2)^2} \right\rceil = \left\lceil -\frac{8.33 \times 10^8 \times \ln(0.001)}{0.48045} \right\rceil \approx 1.20 \times 10^{10}\text{ bits} \approx 1.50\text{ GB}$$
  With $k = \text{round}\left(\frac{m}{n}\ln 2\right) = 10$ hash functions. Distributed across 50 Flink partitions, that is only **30 MB/partition**! (Note: for strict billing where false positives would drop *valid* clicks, use an exact RocksDB state store with TTL for `click_id` / `(impression_id, user_id)` and use Bloom filters only as a fast pre-filter or for IP/bot velocity heuristics.)

---

## 3. API Design

```text
GET /v1/click?ad_id=ad_77&imp_id=imp_9912&sig=hmac_abc123&dest=https%3A%2F%2Fexample.com
Response: 302 Found
Location: https://example.com

GET /v1/analytics/ads/{ad_id}?from=2026-12-15T00:00Z&to=2026-12-15T12:00Z&granularity=1m
Response: 200 OK
{ "ad_id": "ad_77", "valid_clicks": 14820, "filtered_fraud_clicks": 912 }
```

---

## 4. Data Model & Storage Choices

| Layer | Technology | Purpose |
| :--- | :--- | :--- |
| **Click Event Bus** | Apache Kafka 4.0 (KRaft) | Durable buffer between redirect edge and stream processors. |
| **Stream Processor** | Apache Flink (RocksDB state) | Stateful dedup, fraud scoring, and 1-minute tumbling aggregations. |
| **Raw Click Archive** | S3 / Object Storage (Parquet) | Immutable audit log for ML retraining, disputes, and batch reconciliation. |
| **Real-Time OLAP** | ClickHouse / Apache Pinot | Sub-second advertiser dashboard queries (`GROUP BY ad_id, minute`). |
| **Billing Ledger** | PostgreSQL 18 / Spanner | Finalized hourly/daily ACID billing records after reconciliation. |

---

## 5. High-Level Architecture & Request Flows

```mermaid
flowchart LR
    U["User Click"] -->|"1. GET /click"| EDGE["Redirect Edge (HMAC Verify)"]
    EDGE -->|"2. 302 Redirect (< 15ms)"| U
    EDGE -->|"3. Async Produce"| KAFKA_RAW["Kafka: raw_clicks"]
    KAFKA_RAW --> FLINK_DEDUP["Flink: Dedup + Fraud Filter"]
    FLINK_DEDUP -->|"Valid Clicks"| FLINK_AGG["Flink: 1m Window Agg"]
    FLINK_DEDUP -->|"All Events"| S3["S3 Parquet (Audit Archive)"]
    FLINK_AGG -->|"Upsert Minute Counts"| OLAP["ClickHouse / Pinot"]
    FLINK_AGG -->|"Budget Exhausted"| PACER["Budget Pacer (Redis)"]
    S3 -->|"Hourly Batch Reconcile"| BILL["Billing Ledger (ACID DB)"]
```

**Legend:**
- **Fast Redirect Path:** Edge verifies the signed `imp_id` token (preventing forged clicks), emits asynchronously to Kafka, and returns `302 Found` in `< 15 ms`.
- **Two-Speed Truth (Kappa/Lambda Reconciliation):** Real-time Flink powers dashboards and budget pacing in `< 30s`; hourly batch Spark/Flink reads immutable S3 Parquet to produce auditable invoices.

---

## 6. Deep Dives (Hardest Parts)

### 6.1 Cryptographic Impression Signing (Preventing Blind Replay)
Every ad impression served gets a unique `imp_id` signed with an **HMAC-SHA256** (`sig = HMAC(secret, imp_id | ad_id | ts)`).
- On `/click`, the edge verifies `sig` in microseconds *without a DB lookup*.
- Forged or tampered `ad_id`/`dest` URLs are rejected at the edge before ever touching Kafka.
- Each `imp_id` can only yield **at most 1 billable click** within its TTL (e.g., 24h), enforced by Flink partitioning on `imp_id`.

### 6.2 Real-Time Fraud Detection Signals
1. **Exact / Near-Duplicate Suppression:** Same `(imp_id)` or `(user_id, ad_id)` within 5 minutes $\rightarrow$ drop as accidental double-click.
2. **Velocity & Cardinality Rules (Flink Sliding Windows):**
   - `clicks_per_ip_1m > 50` (excluding known carrier NATs / corporate proxies).
   - `click_to_conversion_time < 300ms` (inhumanly fast headless browser).
3. **Conversion / Engagement Anomaly:** Async ML model scores `CTR` vs. publisher baseline and flags click-farms for **post-hoc clawback** before final billing.

### 6.3 Effectively-Once Aggregation & Late Events
- Flink checkpoints state to S3/HDFS every 30s. On crash, it rewinds Kafka offsets and RocksDB state together.
- Downstream ClickHouse uses `ReplacingMergeTree` keyed by `(ad_id, window_start)` so re-emitted window updates overwrite rather than double-count.
- **Watermarks:** Set 30s watermark for real-time dashboards; events arriving 5m–2h late (e.g., mobile offline buffering) are routed to a side-output and picked up by the **hourly batch reconciliation** job.

---

## 7. The Scaling Path (1x -> 10x -> 100x -> Multi-Region)

- **1x (231k clicks/s):** 64 Kafka partitions, ~30 Flink TaskManagers, 3-node ClickHouse cluster.
- **10x (2.3M clicks/s):** Edge local pre-filtering drops invalid HMACs and obvious bot User-Agents before Kafka; scale Kafka/Flink horizontally by `hash(imp_id)`.
- **100x (23M clicks/s Bot Flood):** Activate **Edge WAF / Token-Bucket Rate Limiting** per IP/ASN + **Salted Two-Stage Aggregation** for hot `ad_id`s (if one campaign is targeted by a botnet).
- **Multi-Region:** Active-active edge redirects in every region; clicks land in regional Kafka + S3, and regional Flink aggregates roll up to a global ClickHouse/Billing store.

---

## 8. Bottlenecks & Hot Spots

1. **Hot-Campaign Skew:** A viral Super Bowl ad gets 40% of all clicks. Partitioning Flink aggregation by `ad_id` overloads 1 worker. **Fix:** Partition dedup by `imp_id` (uniform!), then **salt** the aggregation key `(ad_id, salt 0..15)` before a final merge.
2. **RocksDB State I/O:** Storing 24h of `imp_id`s (~10B keys/day) in RocksDB can hit disk IOPS. **Fix:** Partition cleanly, use SSDs, and keep a 1-hour in-memory Bloom/LRU cache in front of RocksDB.

---

## 9. Handling Unexpected Traffic (Spikes, Storms & Degradation)

- **100x Bot-Click Flood:**
  - **Edge Isolation:** Redirects must still work for real users; shed *analytics/fraud logging* only after verifying HMAC, or sample obvious bot-ASN floods at the edge while tagging `sampled_rate` so real users aren't blocked.
  - **Kafka Backpressure:** If Kafka brokers saturate, edge servers buffer briefly in RAM and spill non-billable/suspected-bot clicks to local disk/S3 fallback rather than failing `302 Redirect`.
- **Graceful Degradation:** Pause non-critical dashboard dimensions (e.g., `device_os` breakdown) to preserve `ad_id` budget-pacing accuracy.

---

## 10. Failure Scenarios Table

| Failure Scenario | Blast Radius | Detection | Automated Mitigation |
| :--- | :--- | :--- | :--- |
| **Flink Job Crash** | Dashboard lag spikes | Checkpoint failure / lag | Auto-restart from last checkpoint; idempotent ClickHouse upserts prevent double-counting. |
| **Kafka Partition Outage** | Partial click ingest delay | Broker ISR alert | Edge fails over to secondary Kafka cluster or S3 spill bucket; replayed when healthy. |
| **Budget Pacer (Redis) Down** | Risk of campaign overspend | Health check fail | Fallback to local in-memory budget cache in ad-server (conservative 10% spend cap). |

---

## 11. Consistency & Correctness Choices

- **Real-Time Dashboard:** Eventual consistency (`< 30s` lag); approximate bot filtering acceptable.
- **Billing Ledger:** **Strong ACID consistency** via hourly/daily batch reconciliation over immutable S3 Parquet logs. Never bill directly from un-reconciled real-time counters.

---

## 12. Security & Abuse Prevention

- **HMAC-Signed Click URLs:** Stops open-redirect abuse (`dest=` tampering) and forged `imp_id` injection.
- **Click-Farm / Botnet Defense:** IP/ASN reputation, TLS fingerprinting (JA3/JA4), and behavioral mouse/touch signals.
- **PII Protection:** Hash `user_id` and truncate/anonymize `ip` before writing to ClickHouse/S3 to comply with GDPR/CCPA.

---

## 13. Observability & SLOs

- **SLOs:** Redirect `302` p99 `< 30 ms`, Dashboard freshness `< 60 s`, Billing discrepancy `< 0.01%`.
- **Key Metrics:** `raw_clicks` vs `valid_clicks` ratio (sudden drop = bot attack or broken signature), Kafka consumer lag, Flink checkpoint size/time, reconciliation delta.

---

## 14. Cost & Efficiency

- **Biggest Cost:** Retaining raw click logs and RocksDB state for 24h dedup.
- **Optimization:** Reject invalid HMACs and known bots *at the edge* before paying for Kafka/Flink/S3; compress S3 Parquet with Zstd (~5x–8x compression).

---

## 15. Trade-Offs & Alternatives

| Decision | Chosen | Alternative | Trade-Off |
| :--- | :--- | :--- | :--- |
| **Architecture** | Kappa + Batch Reconciliation | Pure Real-Time Flink for Billing | Guarantees 100% auditable invoices & handles late mobile clicks vs. extra batch pipeline. |
| **Dedup Store** | Partitioned RocksDB + Bloom pre-filter | Central Redis Cluster | Scales to billions of `imp_id`s on NVMe at 1/10th the RAM cost of Redis. |

---

## 16. Curveball Follow-Up Questions

<details>
<summary>1. Why not use a Bloom filter alone for click deduplication?</summary>

A Bloom filter has **false positives** (~0.1% at 1.5 GB for 1h). A false positive on billing means you silently drop a *valid* user click and under-bill (or fail to charge) legitimately. Use a Bloom filter only as a fast negative check ("definitely not seen") or for fraud heuristics, backed by exact RocksDB/key-value state for `imp_id` billing dedup.

</details>

<details>
<summary>2. What if a user clicks an ad while offline on a subway, and the app flushes the click 3 hours later?</summary>

Real-time Flink's 30s watermark will drop it from the live dashboard window (or route it to a late-data topic). The **hourly/daily batch reconciliation** job reading S3 Parquet includes all events with valid `imp_id` timestamps within the attribution window (e.g., 24h) and updates the final billing ledger.

</details>

<details>
<summary>3. How do you stop a competitor from intentionally clicking an advertiser's ads to drain their daily budget?</summary>

Combine **real-time velocity filtering** (don't deduct budget for suspected bot/repeat clicks) with **shadow budgeting** (pause only on *validated* clicks) and **automated post-hoc refunds** if delayed fraud ML flags an attack.

</details>

<details>
<summary>4. How do you handle "View-Through" or "Click-to-Install" attribution (joining impressions, clicks, and conversions)?</summary>

Use a **Flink Interval Join** (or Kafka Streams windowed join) keyed by `imp_id` / `user_id` over a 1-hour to 7-day window, backed by RocksDB for short windows and Iceberg/Parquet batch joins for 7–30 day attribution windows.

</details>

<details>
<summary>5. What if ClickHouse falls behind on upserts during a 10x spike?</summary>

Batch Flink-to-ClickHouse writes into micro-batches (e.g., every 5 seconds or 10,000 rows) rather than row-by-row inserts; ClickHouse handles large batch inserts at millions of rows/sec, whereas small frequent inserts cause `Too many parts` errors.

</details>

---

## 17. Strong vs Weak Interview Answer

- **Weak Answer:** *"Store clicks in MySQL, run `SELECT COUNT(*)` for dashboards, and check `DISTINCT user_id` in Redis."* (Breaks at 231k QPS, no HMAC anti-spoofing, no hot-campaign salting, no billing reconciliation.)
- **Strong Answer:** Separates **fast `302` redirect** from **async Kafka + Flink**, uses **HMAC-signed `imp_id`** for zero-DB edge validation, handles **hot-ad skew** via `imp_id` dedup + salted aggregation, and pairs **real-time ClickHouse** with **batch S3 Parquet reconciliation** for auditable billing.

---

## 18. Further Reading
- [Apache Flink Event Time & Watermarks](https://nightlies.apache.org/flink/flink-docs-stable/docs/concepts/time/)
- [Google SRE Book — Addressing Cascading Failures](https://sre.google/sre-book/addressing-cascading-failures/)

---

**Navigation:** [Prev: Proximity Service & Geofencing](./24-proximity-service-and-geofencing.md) | [Module Index](./README.md) | [Next: Feature Flag & Experimentation Platform](./26-feature-flag-and-experimentation-platform.md)
