# Distributed Log Aggregation System (Classic System Design Problem)

> High-throughput append-only log ingestion, indexing, and search pipeline that decouples bursty log producers via Kafka and balances full-text search cost with tiered cold object storage.

| Metadata | Value |
| :--- | :--- |
| **Type** | Classic Design Problem |
| **Level** | Intermediate |
| **Prerequisites** | [Kafka & Buffering](../../06-project-patterns/README.md), [Inverted Indexes & LSM](../../07-cs-fundamentals/system-design-fundamentals/README.md) |
| **Time to Read** | 25–30 minutes |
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
- **Log Collection:** Tail/collect structured (JSON) and unstructured logs from thousands of hosts/containers without blocking application threads.
- **Search & Live Tail:** Filter logs by time range, `service`, `level`, `trace_id`, and keyword/regex; support near-real-time "live tail" for debugging.
- **Retention & Tiering:** Hot searchable logs for 7 days, warm for 30 days, cold/compliance archive in S3 for 1 year.

### Non-Functional Requirements
- **High write throughput:** Multi-GB/s sustained ingestion; must absorb 10x–100x error-log storms when an application crashes in a tight loop.
- **Freshness:** Logs searchable within 5–15 seconds of emission.
- **Zero app impact:** Logging agent backpressure must never stall or OOM the host application.

### Clarifying Questions to Ask
1. *Do we need full-text inverted indexing on every field, or indexed metadata + compressed raw log chunks (Loki/ClickHouse style)?* (Highlight the massive cost trade-off: indexing only metadata labels + bloom filters is 5–10x cheaper than full-text Elasticsearch on petabytes.)
2. *What is the tolerance for log loss during extreme spikes?* (Drop `DEBUG`/`INFO` before `ERROR`, or spill to local disk ring-buffer.)

---

## 2. Capacity Estimation (Worked Math)

**Assumptions (illustrative):**
- **Nodes/Pods:** 50,000
- **Average log rate per node:** 200 logs/sec
- **Average log size:** 512 B
- **Zstd compression ratio:** 5:1

**Worked Calculations:**
- **Total Log Events/sec:**
  $$50{,}000 \times 200 = 10{,}000{,}000\text{ logs/s}$$
- **Raw Ingestion Bandwidth:**
  $$10{,}000{,}000 \times 512\text{ B} = 5.12\text{ GB/s}$$
- **Compressed Ingestion Bandwidth (Zstd 5:1):**
  $$\frac{5.12\text{ GB/s}}{5} \approx 1.02\text{ GB/s}$$
- **10x / 100x Spike (Crash/Error Storm):**
  - **10x:** 51.2 GB/s raw (~10.2 GB/s compressed)
  - **100x:** 512 GB/s raw (~102 GB/s compressed)
- **Daily Storage:**
  - **Raw:** $5.12\text{ GB/s} \times 86{,}400\text{ s} \div 1000 \approx 442.4\text{ TB/day}$
  - **Compressed (5:1):** $\approx 88.5\text{ TB/day}$ (~2.65 PB for 30 days!)

---

## 3. API Design

- **Ingest (`POST /v1/logs/ingest`):** Batched, Zstd-compressed NDJSON/OTLP (`[{ts, service, env, level, trace_id, msg}]`).
- **Search (`GET /v1/logs/search?q=service:checkout+level:ERROR+"timeout"&from=...&to=...&limit=100`):** Cursor-paginated results.
- **Live Tail (`WS /v1/logs/tail?filter=service:checkout`):** Server-pushed stream bypassing deep disk indexing.

---

## 4. Data Model & Storage Choices

1. **Buffer Tier (Apache Kafka 4.0 KRaft):**
   - Absorbs traffic spikes and decouples ingestion from indexing/S3 flush speed. Partitioned by `(tenant_id, service_hash)` with 24–72h retention.
2. **Hot Search Tier (2 Options — Discuss Trade-Off):**
   - **Option A (Full-Text Inverted Index — OpenSearch/Elasticsearch):** Fast arbitrary keyword search, but index size is 1.2x–1.5x raw data (~500+ TB/day!).
   - **Option B (Indexed Metadata + Compressed Columnar Chunks — ClickHouse / Grafana Loki):** Index only low-cardinality labels (`service`, `env`, `level`) + Bloom/n-gram skip indexes on `trace_id`/`msg`, and store Zstd-compressed chunks in S3/NVMe. **5–10x cheaper** at 442 TB/day!
3. **Cold Archive Tier (S3 Parquet / Zstd Chunks):**
   - Partitioned by `dt=YYYY-MM-DD/hr=HH/service=...`. Queryable ad-hoc via Trino/Athena or rehydrated on demand.

---

## 5. High-Level Architecture & Request Flows

```mermaid
flowchart LR
    APP["App Pods (stdout / file)"] -->|"Non-blocking"| AG["Node Agent (FluentBit / Vector)"]
    AG -->|"Zstd Batch + PII Scrub"| COL["Stateless Collectors"]
    COL -->|"Partitioned Append"| K["Kafka 4.0 (Spike Buffer)"]
    K -->|"Stream Read"| IDX["Indexers / Chunk Writers"]
    K -->|"Filtered Stream"| TAIL["Live Tail WebSocket Tier"]
    IDX -->|"Hot (7d)"| HOT["Hot NVMe / ClickHouse / OpenSearch"]
    IDX -->|"Warm/Cold (30d-1y)"| S3["Object Storage (S3 Parquet/Chunks)"]
    Q["Query Coordinator"] --> HOT
    Q --> S3
```

*Legend: Node agents tail local files with bounded disk buffers, scrub PII, and ship compressed batches through Kafka to decouple spikes from indexers and S3 chunk writers.*

---

## 6. Deep Dives (Hardest Parts)

### 6.1 Non-Blocking Agent & Local Backpressure
- If an app writes to a synchronous network logger and Kafka slows down, the app threads block and crash.
- **Solution:** App writes to `stdout` / local file (non-blocking OS pipe/page cache). Node DaemonSet agent (e.g., Vector/FluentBit) tails the file, maintains a **bounded disk ring-buffer** (e.g., 2 GB), and drops oldest `DEBUG` logs first if the buffer fills.

### 6.2 Partitioning & Time-Based Index Rollover
- Deleting old logs via `DELETE FROM logs WHERE ts < ...` causes massive compaction/tombstone storms.
- **Solution:** Use **time-sliced indices/partitions** (e.g., hourly or daily partitions). Dropping 7-day-old data is an instant $O(1)$ metadata drop (`DROP PARTITION` / delete S3 prefix).

### 6.3 Deduplication & Ordering
- **Ordering:** Logs from distributed hosts have clock skew. Store both `client_ts` and `ingest_ts`, and break ties with `(host, file_offset)` or a `uuidv7()` sequence ID.
- **Deduplication:** Assign a deterministic `log_id = hash(host, file_inode, byte_offset, client_ts)` at the agent so retries don't create duplicate lines.

---

## 7. The Scaling Path (1x -> 10x -> 100x -> Multi-Region)

| Scale | Raw Ingest | Architecture Changes |
| :--- | :--- | :--- |
| **1x** | 5.12 GB/s | Kafka cluster + Zstd batching + ClickHouse/Loki hot NVMe (7d) + S3 (30d+). |
| **10x** | 51.2 GB/s | **Zero-index cold tiering** for `INFO`/`DEBUG` (straight from Kafka to S3 Parquet); only `WARN`/`ERROR` and trace-IDs indexed in hot tier. |
| **100x** | 512 GB/s | **Edge/Node-level sampling & deduplication** (collapse identical stack traces per host/sec: `"Connection refused (repeated 10,000x)"`); regional isolated pipelines. |
| **Multi-Region** | Global | **Keep logs in-region** (cross-region transfer of 442 TB/day costs ~$8.8M/year in egress!). Query federates across regional query coordinators. |

---

## 8. Bottlenecks & Hot Spots

1. **Noisy Service / Crash-Loop Pod:** One broken service emits 80% of all logs, saturating a single Kafka partition if partitioned by `service`.
   - **Fix:** Partition Kafka by `(service, random_subshard)` or round-robin across collector -> Kafka partitions; apply per-service rate limits.
2. **Regex Full-Scan Queries (`*timeout*` over 7 days):** Scans hundreds of TB.
   - **Fix:** Require a time bound + at least one indexed filter (`service` or `env`); parallelize chunk scans across stateless query workers using Bloom/trigram skip indexes.

---

## 9. Handling Unexpected Traffic (Spikes, Storms & Degradation)

- **Error-Log Storm (10x–100x Spike):** A downstream DB outage causes 50,000 pods to log 5 KB stack traces on every failed request.
  - **Defense:**
    1. **Agent-side Stack-Trace Deduplication & Rate Limiting:** Per-pod token bucket; collapse identical exceptions within a 10 s window (`count=4,210`).
    2. **Kafka Buffer Absorption:** Kafka absorbs 10x bursts on sequential disk I/O while Indexers lag behind safely without dropping data.
    3. **Priority Tiering:** Separate Kafka topics for `ERROR/FATAL` vs `INFO/DEBUG`. Under 100x saturation, shed/sample `DEBUG` and `INFO` at 10% while keeping 100% of `ERROR` logs.

---

## 10. Failure Scenarios Table

| Failure | Impact | Detection | Automated Mitigation |
| :--- | :--- | :--- | :--- |
| **Kafka broker disk full** | Collectors backpressure | Disk > 80% / ISR shrink | Auto-drop `DEBUG` topic retention to 1h; spill collectors to S3 raw emergency bucket. |
| **Indexer cluster falls behind** | Search freshness degrades (15s -> 10m) | Kafka consumer lag alert | KEDA autoscales stateless indexers; Live Tail continues reading directly from Kafka. |
| **Bad log format (10 MB single JSON line)** | Parser OOMs | Agent memory spike | Enforce max log line size (e.g., 64 KB) at agent; truncate oversized payloads. |
| **S3 throttling** | Cold writes/reads slow | HTTP 503 SlowDown metrics | Increase chunk batch size (fewer, larger 64 MB Parquet files) + exponential backoff. |

---

## 11. Consistency & Correctness Choices

- **At-Least-Once Ingestion:** Agents checkpoint file byte-offsets locally after collector `200 OK`; Kafka uses `acks=1` (or `acks=all` for audit/security logs).
- **Audit vs. App Logs:** Separate **Security/Audit logs** into a dedicated `acks=all`, zero-sampling, WORM (Write-Once-Read-Many) S3 Object Lock pipeline.

---

## 12. Security & Abuse Prevention

- **PII / Secret Scrubbing:** Developers accidentally log JWTs, credit cards, or passwords. Run regex/entropy scrubbers (e.g., `Bearer .*`, `\b\d{16}\b`) **at the node agent** before logs ever leave the host.
- **RBAC:** Enforce row-level / tenant-level access control at the Query Coordinator so teams only query their own services' logs.

---

## 13. Observability & SLOs

- **SLOs:** Ingestion availability $\ge 99.95\%$; Search freshness p99 < 15 s; Query latency p95 < 3 s (24h window).
- **Key Metrics:** Dropped-log counter at node agents, Kafka consumer lag, bytes-ingested per service (for chargeback/anomaly detection).

---

## 14. Cost & Efficiency

- **Dominant Cost:** Storage (88.5 TB/day compressed) + Hot NVMe compute + Cross-AZ network transfer.
- **Optimizations:**
  - Keep collectors & Kafka in the **same AZ** where possible (AZ-aware routing) to avoid cross-AZ transfer fees (~$0.01/GB $\times$ 88 TB/day = huge savings).
  - Use **ClickHouse / Loki** (metadata-only index + Zstd S3 chunks) instead of full-text Elasticsearch for 80–90% cost reduction.
  - Drop `DEBUG` logs in prod by default; enable dynamically per service during incidents.

---

## 15. Trade-Offs & Alternatives

| Choice | Alternative | Why Chosen / Trade-Off |
| :--- | :--- | :--- |
| **Metadata Index + Compressed S3 Chunks** | Full-Text Inverted Index (Elasticsearch) | 5–10x lower storage/RAM cost at petabyte scale; slightly slower arbitrary substring search on cold data (mitigated by Bloom/trigram skip indexes). |
| **Kafka Buffer** | Direct Agent -> DB writes | Kafka absorbs 10x crash-loop spikes via sequential disk writes and enables Live Tail + multiple consumers (SIEM, billing, search). |
| **Node Agent Tailing** | App SDK pushing over HTTP | Zero impact on app latency/threads; survives app crashes (last error line is still on disk). |

---

## 16. Curveball Follow-Up Questions

<details>
<summary>1. How do you handle multi-line stack traces (e.g., Java/Python exceptions) when tailing line-by-line?</summary>

- **Answer:** Configure multi-line regex parsers at the node agent (e.g., lines starting with whitespace or `at ` / `Caused by:` are merged into the preceding timestamped log line) before batching. Even better: encourage structured JSON logging so stack traces are a single JSON string field.
</details>

<details>
<summary>2. How does "Live Tail" work with < 1 second latency if indexing takes 10 seconds?</summary>

- **Answer:** Live Tail **bypasses the indexing/storage tier** entirely. The Live Tail service consumes directly from Kafka (or receives a tee from Collectors), evaluates the user's filter in memory, and pushes matching lines over WebSockets.
</details>

<details>
<summary>3. One team accidentally turns on `DEBUG` logging in production and 10x-es global log volume. How do you stop it without touching their code?</summary>

- **Answer:** Enforce **per-service ingestion quotas** at the Collector/Agent control plane. When a service breaches its quota, the collector dynamically samples/drops `DEBUG`/`INFO` logs for *that service only* and fires an alert to the owning team.
</details>

<details>
<summary>4. How do you make `trace_id=abc123` searches fast without indexing every word in every log?</summary>

- **Answer:** Build a lightweight **Bloom Filter** (or compact inverted index) *only* for `trace_id` per 64 MB S3/NVMe chunk. A query for `trace_id=abc123` checks chunk Bloom filters in microseconds and only decompresses the 1–2 chunks that match.
</details>

<details>
<summary>5. Why is cross-AZ traffic such a big deal in log aggregation?</summary>

- **Answer:** At 5 GB/s raw (1 GB/s compressed), shipping logs across AZs even once adds up to ~88 TB/day ($\times$ cloud cross-AZ fees). Use **AZ-local Collectors -> AZ-local Kafka partitions -> AZ-local Indexers** writing directly to regional S3 (which has free intra-region upload).
</details>

---

## 17. Strong vs Weak Interview Answer

| Aspect | Weak Answer | Strong Answer |
| :--- | :--- | :--- |
| **Ingestion** | "App sends HTTP POST logs to Elasticsearch." | Non-blocking stdout/file -> Node Agent (disk ring-buffer + PII scrub + Zstd) -> Kafka spike buffer -> Indexers. |
| **Storage Cost** | "Put everything in Elasticsearch." | Contrasts full-text ES cost vs metadata-indexed + Zstd S3 chunks (Loki/ClickHouse) + Bloom filters for `trace_id`. |
| **Error Storms** | "Add more Kafka brokers." | Agent stack-trace deduplication, priority topics (`ERROR` > `DEBUG`), per-service quotas, and AZ-local routing. |

---

## 18. Further Reading
- [Grafana Loki Architecture](https://grafana.com/docs/loki/latest/get-started/architecture/)
- [Apache Kafka 4.0 (KRaft)](https://kafka.apache.org/)

---

**Navigation:** [Prev: Metrics Monitoring & Alerting (TSDB)](./10-metrics-monitoring-and-alerting-tsdb.md) | [Module Index](./README.md) | [Next: File Storage, Sync & Deduplication](./12-file-storage-sync-and-deduplication.md)
