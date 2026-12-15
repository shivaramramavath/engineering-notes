# Time-Series Databases

> Time-series databases (TSDBs) are engineered for append-only streams of timestamped measurements—using time-partitioned chunks, Gorilla delta-of-delta/XOR compression, and rollups to absorb millions of samples/sec at ~10x lower storage cost than general-purpose databases.

| Metadata | Value |
| :--- | :--- |
| **Category** | Storage |
| **Level** | Intermediate |
| **Prerequisites** | [Wide-Column Stores](./03-wide-column-stores.md), [Back-of-the-Envelope Estimation](../00-foundations/03-back-of-the-envelope-estimation.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [What It Is & Why It Exists](#1-what-it-is--why-it-exists)
2. [Intuition & Mental Model](#2-intuition--mental-model)
3. [How It Works Inside](#3-how-it-works-inside)
4. [Worked Math / Estimation / Simulation](#4-worked-math--estimation--simulation)
5. [Scaling Behaviour (1x -> 10x -> 100x)](#5-scaling-behaviour-1x---10x---100x)
6. [Failure Modes & Traffic Spike Behaviour](#6-failure-modes--traffic-spike-behaviour)
7. [Trade-Offs & Alternatives](#7-trade-offs--alternatives)
8. [When to Use (and When NOT to Use)](#8-when-to-use-and-when-not-to-use)
9. [Interview Questions](#9-interview-questions)
10. [Further Reading](#10-further-reading)

---

## 1. What It Is & Why It Exists
- **Plain-English Definition:** A Time-Series Database (e.g., Prometheus/Thanos, VictoriaMetrics, InfluxDB, TimescaleDB, QuestDB) stores sequences of `(timestamp, value)` points grouped by a metric name and tag set (e.g., `cpu_usage{host="web-01", az="us-east-1a"}`).
- **Formal Precision:** TSDBs separate **series metadata** (an inverted index mapping tag pairs to integer `series_id`s) from **sample blocks** (immutable, time-windowed chunks compressed with Gorilla delta-of-delta timestamps and XOR float encoding), and drop expired data by unlinking whole time-partition files (`O(1)`) instead of row-by-row `DELETE`s.
- **Why It Exists:** Storing `500,000` samples/sec in a standard B-tree RDBMS thrashes random disk I/O, bloats indexes, and makes retention cleanup (`DELETE WHERE ts < now() - 30d`) an expensive vacuum nightmare.

---

## 2. Intuition & Mental Model
Think of a **hospital ECG paper roll** rather than a filing cabinet:
- Every heart monitor writes points **strictly forward in time**—you almost never go back to edit yesterday's heartbeat.
- Because consecutive timestamps arrive every `10s` (`10, 20, 30...`), you don't need to write full 64-bit timestamps every time—the **second derivative (delta-of-delta)** is `0`, which takes **1 bit**!
- When the 2-hour paper roll ends, you seal it, compress it, and after 30 days you throw the entire roll in the shredder in one motion instead of erasing individual ink dots.

---

## 3. How It Works Inside

```mermaid
flowchart LR
    Agent[Scrapers / Agents] --> Ingest[Ingestor / Head Block]
    Ingest --> WAL[(Write-Ahead Log)]
    Ingest --> TagIdx[(Inverted Tag Index: Labels -> SeriesID)]
    Ingest -->|Every 2h Window| Chunk[(Compressed Time Chunks)]
    Chunk -->|TTL / Compaction| Cold[(Object Store / Downsampled Rollups)]
```

*Legend:* `Head Block` = mutable in-memory buffer for the active 2-hour window; `TagIdx` = inverted index resolving `{env="prod", host="..."}` to `series_id`; `Cold` = S3/GCS long-term retention + 5m/1h rollups.

1. **Tag Inverted Index:** Maps label-value pairs (`service="checkout"`) to sorted bitmaps of `series_id`s. Lookups intersect bitmaps in microseconds.
2. **Gorilla Compression (Facebook, 2015):**
   - **Timestamps (Delta-of-Delta):** `D = (t_n - t_{n-1}) - (t_{n-1} - t_{n-2})`. If `D == 0`, store a single `0` bit!
   - **Values (XOR):** `v_n XOR v_{n-1}`. Since telemetry values change slowly, most bits match, requiring only a few bits for leading/trailing zeros + changed mantissa bits.
3. **Retention & Downsampling:** Data is partitioned into time blocks (e.g., 2 hours or 1 day). Expiring old data simply `rm`s the directory. Background workers compute **rollups** (`min`, `max`, `avg`, `p99` per 5 minutes) for multi-year dashboards.

---

## 4. Worked Math / Estimation / Simulation
Consider monitoring **100,000 hosts**, each emitting **50 metrics** every **10 seconds**:
- **Ingestion Rate:**
  $$\text{Samples/sec} = \frac{100{,}000 \times 50}{10\text{ s}} = 500{,}000\text{ samples/sec}$$
  $$\text{Daily Samples} = 500{,}000 \times 86{,}400 = 43.2\text{ billion samples/day}$$
- **Uncompressed vs Gorilla Compressed Storage:**
  - Raw (`8 B` timestamp + `8 B` float64 = `16 B/sample`):
    $$43.2 \times 10^9 \times 16\text{ B} = 643.7\text{ GB/day}$$
  - Gorilla compressed (`~1.37 bytes/sample` average):
    $$43.2 \times 10^9 \times 1.37\text{ B} = 55.1\text{ GB/day}\ (\sim 11.7\text{x smaller!})$$
- **30-Day Hot Retention:** `30 * 55.1 GB = 1.65 TB` compressed—easily served by a small NVMe cluster, while 1-year `5m` rollups take `< 60 GB` in S3!

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)

| Scale | Architecture | Ingestion & Query Strategy | What Saturates First |
| :--- | :--- | :--- | :--- |
| **1x (Baseline)** | Single Prometheus / TimescaleDB / InfluxDB node | 2-hour in-memory Head + local NVMe chunks | Single-node RAM (Head block + active series index) |
| **10x** | Sharded Ingestors (consistent hash on `series_id`) + VictoriaMetrics / Thanos | Remote-write batching, 5m/1h downsampling rules | **High-cardinality tag index** RAM, query fan-out across blocks |
| **100x** | Stateless Query Frontend + Sharded Ingestors + S3/GCS Compactor (Thanos/Mimir) | Query result caching, time-range splitting, strict per-tenant series limits | Cardinality explosions (ephemeral K8s pod IDs / `user_id` tags), object-store GET latency |

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **High-Cardinality Explosion** | TSDB OOMs within minutes; query latency spikes 50x | Developer adds `user_id`, `request_id`, or unbounded `pod_uid` as a metric tag | Drop/relabel unbounded tags at ingestion; enforce per-tenant `max_series` quotas |
| **K8s Autoscaling / Deploy Churn** | Active series count jumps 10x during rolling deploy | Thousands of short-lived pods create brand-new tag combinations | Increase Head block RAM headroom, tune series GC, aggregate by `deployment` not `pod` |
| **Dashboards / Alerting Storm** | Query CPU 100% during an outage | 100 engineers open 30-day Grafana dashboards simultaneously during an incident | Query frontend caching + time-splitting, recording rules (precomputed alerts), rate limits |
| **Out-of-Order Backfill Spike** | Compaction & WAL replay stall | Network partition heals and agents flush 2 hours of buffered samples at once | Enable bounded out-of-order ingestion windows, separate backfill queue from live scrapes |

---

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **Purpose-Built TSDB (Prometheus/Mimir/VictoriaMetrics)** | ~10x compression, PromQL, O(1) TTL drops | Poor at ad-hoc joins or high-cardinality event logs | Infrastructure metrics, IoT sensors, SLA/SLO alerting |
| **TimescaleDB (Postgres Extension)** | Full SQL + joins with relational metadata + hypertables | Lower compression & ingestion ceiling than Mimir/VictoriaMetrics | Metrics tightly joined with relational business tables |
| **OLAP / Columnar (ClickHouse)** | Handles **high-cardinality** events/traces/logs + SQL aggregations | Less specialized for PromQL rate/histogram functions | High-cardinality observability (logs, traces, billing events) |

---

## 8. When to Use (and When NOT to Use)
- **Use a TSDB when:** Data is an append-only stream of `(metric, tags, timestamp, numeric_value)` with bounded tag cardinality, time-range aggregations (`rate()`, `p99`), and fixed retention TTLs.
- **Do NOT use a TSDB when:** You have **unbounded high-cardinality** dimensions like `trace_id`, `user_id`, or `url_with_query_params` (use ClickHouse/Elasticsearch), or you need frequent random updates/transactions (use RDBMS).

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why is deleting old data in a TSDB so much faster than in a standard RDBMS?</summary>

- **Concise Answer:** TSDBs partition data into immutable time-windowed directories/chunks (e.g., 2 hours or 1 day). Dropping expired data just unlinks whole files (`O(1)`), whereas an RDBMS `DELETE` marks individual rows dead and triggers expensive index updates and `VACUUM`.
- **Go Deeper:** In TimescaleDB (PostgreSQL), this is implemented via "hypertables" that automatically create and `DROP` child partition tables by time.
- **Common Trap:** Running row-level `DELETE` queries on a time-series table instead of using time-partitioned `DROP` / TTL.
</details>

<details>
<summary>2. [Intermediate] What is a "cardinality explosion" and why does it crash TSDBs?</summary>

- **Concise Answer:** Each unique combination of `(metric_name, tag1=val1, tag2=val2...)` creates a separate time series in the in-memory inverted index. Putting an unbounded ID like `user_id` or `request_id` in a tag multiplies series from `100k` to `100M+`, exhausting RAM and crashing the TSDB.
- **Go Deeper:** Even if each series only emits 1 point, its metadata, Head chunk buffer, and inverted index postings stay pinned in RAM for the entire Head window (e.g., 2 hours).
- **Common Trap:** Confusing *sample rate* (QPS) with *series cardinality* (unique label sets). A TSDB handles 1M samples/s across 100k series easily, but dies on 100k samples/s across 50M unique series.
</details>

<details>
<summary>3. [Intermediate] How does Gorilla compression shrink 16-byte samples down to ~1.37 bytes?</summary>

- **Concise Answer:** It encodes timestamps as **delta-of-deltas** (usually `0`, stored as a single bit) and float values as **XOR** against the previous value (storing only the tiny changed bit window).
- **Go Deeper:** Because telemetry arrives at regular intervals (e.g., `10s`) and metrics like CPU/temperature change gradually, Gorilla achieves `~10x–12x` lossless compression with minimal CPU overhead.
- **Common Trap:** Assuming Gorilla works well on random/encrypted IDs or unordered timestamps—randomness destroys both delta-of-delta and XOR locality.
</details>

<details>
<summary>4. [Advanced] Why do large-scale TSDBs (like Thanos/Mimir) use "recording rules" and downsampling?</summary>

- **Concise Answer:** Scanning 30 days of 10-second raw samples for a dashboard query touches `259,200` points per series. Recording rules precompute common aggregations (`5m` rate), and downsampling stores `5m`/`1h` rollups so long-range queries touch 30x–360x fewer points.
- **Go Deeper:** During an incident, dozens of engineers and alert rules query the TSDB simultaneously; precomputed recording rules turn expensive fan-out scans into single-series lookups.
- **Common Trap:** Computing `avg(p99)` during downsampling—you cannot mathematically average percentiles across buckets; you must store `sum/count` or mergeable histograms (e.g., Prometheus native histograms / DDSketch).
</details>

<details>
<summary>5. [Advanced] How would you store high-cardinality observability events (e.g., per-request latency with `user_id` and `trace_id`)?</summary>

- **Concise Answer:** Do not put them in a metric TSDB—route them to a columnar OLAP store like **ClickHouse** or a distributed log/search engine, and keep only low-cardinality aggregated metrics in the TSDB.
- **Go Deeper:** Columnar stores compress high-cardinality strings well with dictionary/Zstd encoding and scan billions of rows via vectorized SIMD without needing an in-memory inverted index for every unique `user_id`.
- **Common Trap:** Trying to force per-request tracing/analytics into Prometheus labels.
</details>

---

## 10. Further Reading
- [Gorilla: A Fast, Scalable, In-Memory Time Series Database (VLDB 2015)](https://www.vldb.org/pvldb/vol8/p1816-teller.pdf)
- [Prometheus Storage & TSDB Internals](https://prometheus.io/docs/prometheus/latest/storage/)

---

**Navigation:** [Prev: 04 Graph Databases](./04-graph-databases.md) | [Module Index](./README.md) | [Next: 06 Search Engines & Inverted Indexes](./06-search-engines-and-inverted-indexes.md)
