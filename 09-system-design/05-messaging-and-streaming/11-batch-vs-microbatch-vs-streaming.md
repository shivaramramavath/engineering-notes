# Batch vs. Micro-Batch vs. Streaming

> Data processing engines trade end-to-end latency for per-record amortization efficiency: continuous streaming achieves millisecond freshness, micro-batching optimizes high-throughput recovery, and batch maximizes compute efficiency over bounded datasets.

| Metadata | Value |
| :--- | :--- |
| **Category** | Messaging & Streaming |
| **Level** | Intermediate |
| **Prerequisites** | [08. Stream Processing: Windows & Watermarks](./08-stream-processing-windows-watermarks.md) |
| **Time to Read** | 20–30 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [What It Is & Why It Exists](#1-what-it-is--why-it-exists)
2. [Intuition & Mental Model](#2-intuition--mental-model)
3. [How It Works Inside](#3-how-it-is-inside)
4. [Worked Math / Estimation / Simulation](#4-worked-math--estimation--simulation)
5. [Scaling Behaviour (1x -> 10x -> 100x)](#5-scaling-behaviour-1x---10x---100x)
6. [Failure Modes & Traffic Spike Behaviour](#6-failure-modes--traffic-spike-behaviour)
7. [Trade-Offs & Alternatives](#7-trade-offs--alternatives)
8. [When to Use (and When NOT to Use)](#8-when-to-use-and-when-not-to-use)
9. [Interview Questions](#9-interview-questions)
10. [Further Reading](#10-further-reading)

---

## 1. What It Is & Why It Exists
- **Plain-English definition:**
  - **Batch Processing:** Executes over a *bounded*, finite dataset on a schedule (hourly/daily) using engines like Spark SQL, Trino, or dbt. Latency: minutes to hours.
  - **Micro-Batch Processing:** Slices an unbounded stream into small, discrete time intervals (e.g., 5–30 seconds in Spark Structured Streaming) and runs a mini-batch DAG for each interval. Latency: seconds.
  - **Continuous (True) Streaming:** Processes each event immediately as it arrives through long-lived, stateful operators (Apache Flink, Kafka Streams). Latency: 5–100 milliseconds.
- **Why it exists:** No single execution model wins on every axis. Amortizing disk I/O, network serialization, and transaction commits across millions of rows makes batch orders of magnitude cheaper per GB—while fraud detection, live pricing, and anomaly alerting cannot wait an hour for a cron job.

## 2. Intuition & Mental Model
- **Freight train vs. city bus vs. taxi:**
  - *Batch* is a **freight train**: loads cargo for an hour, moves massive tonnage at the lowest cost per ton, high departure delay.
  - *Micro-batch* is a **city bus**: departs every 10 seconds with whoever is at the stop; predictable amortization, moderate wait.
  - *Continuous streaming* is a **taxi**: leaves the millisecond you step in; lowest latency, highest per-trip coordination overhead.
- **Core invariants:**
  1. **Latency vs. Throughput/Cost:** Smaller batch intervals reduce latency but increase per-batch scheduling, metadata commit, and shuffle overhead.
  2. **Catch-up headroom:** Any near-real-time pipeline *must* be provisioned above 1x steady-state capacity (typically $2\times$–$5\times$) or it can never drain a backlog after an outage.

## 3. How It Works Inside
```mermaid
flowchart LR
    K["Event Log (Kafka / S3)"] --> S["Continuous Stream (Flink: ms)"]
    K --> MB["Micro-Batch (Spark 5s-30s)"]
    K --> B["Batch (Spark / Trino: 1h-24h)"]
    S -->|"RocksDB + Barrier Ckpt"| OUT1["Low-Latency Alerts / Features"]
    MB -->|"Task Scheduling + Parquet"| OUT2["Near-RT Dashboards / Lakehouse"]
    B -->|"Vectorized Sort/Merge"| OUT3["Billing / ML Training / BI"]
```
*Legend: Continuous streaming maintains resident stateful operators; micro-batch schedules discrete tasks per trigger interval; batch processes large immutable files with vectorized execution.*

- **Architectural convergence (Kappa vs. Lambda):** Historically, teams ran **Lambda** (both a streaming layer for speed and a nightly batch layer for accuracy—doubling code maintenance). Modern lakehouse formats (Apache Iceberg / Delta Lake) + **Kappa** (replaying Kafka or Iceberg streams through a single Flink/Spark engine) unify both via one codebase.

## 4. Worked Math / Estimation / Simulation
**Scenario (simulation, illustrative):** A data platform ingests **$10\text{ TiB/day}$** of compressed telemetry events:
- **Steady-state 1x ingress:**
  $$\frac{10 \times 1024 \times 1024\text{ MiB}}{86{,}400\text{ s}} = \mathbf{121.36\text{ MiB/s}}$$
- **10x flash-crowd spike:** $\mathbf{1{,}213.63\text{ MiB/s}}$ ($1.19\text{ GiB/s}$).

**Outage Catch-Up Math (simulation, illustrative):** Suppose the pipeline goes down for **1 hour** while upstream Kafka buffers $121.36\text{ MiB/s} \times 3{,}600\text{ s} \approx \mathbf{426.7\text{ GiB}}$. How long does it take to drain the backlog once recovered, given provisioned capacity multiplier $M$?
$$\text{Catch-up Time} = \frac{\text{Outage Duration}}{M - 1}$$

| Provisioned Capacity ($M$) | Net Drain Rate ($M - 1$) | Catch-Up Time (after 1h outage) | Operational Verdict |
| :--- | :--- | :--- | :--- |
| **$1.5\times$** | $0.5\times$ steady state | **120 min (2.00 hr)** | Dangerously slow; vulnerable to second spike |
| **$2.0\times$** | $1.0\times$ steady state | **60 min (1.00 hr)** | Standard minimum for production streaming |
| **$5.0\times$** | $4.0\times$ steady state | **15 min (0.25 hr)** | Fast recovery; achieved via elastic autoscaling |

*Key takeaway:* Micro-batch and batch engines naturally absorb 10x bursts by processing larger files/batches with high vectorized efficiency, whereas continuous streaming without $2\times$–$5\times$ headroom or autoscaling falls behind and triggers backpressure.

## 5. Scaling Behaviour (1x -> 10x -> 100x)
- **1x ($121\text{ MiB/s}$):** Continuous streaming handles sub-second SLAs on a modest cluster; micro-batch (10s trigger) writes well-sized Parquet files cleanly.
- **10x ($1.2\text{ GiB/s}$):**
  - *Continuous streaming:* RocksDB compaction and checkpoint uploads saturate NVMe/network unless autoscaled (e.g., Flink Reactive Mode / KEDA).
  - *Micro-batch:* Automatically processes $10\times$ larger batches per trigger interval—amortizing Spark driver scheduling overhead! However, if batch duration exceeds the trigger interval, batches queue up until latency degrades gracefully into minutes.
- **100x ($12.1\text{ GiB/s}$):**
  - *Continuous streaming* becomes prohibitively expensive for heavy global joins/sorts; teams push heavy aggregations into **micro-batch / batch lakehouse tiers** (1–5 min freshness) and reserve continuous streaming strictly for lightweight filtering, routing, and real-time fraud/alerting.
  - *Small-file problem in micro-batch:* Writing to S3/Iceberg every 5 seconds across 100 partitions creates $100 \times 12 \times 60 = 72{,}000\text{ files/hour}$, crushing query planning. Requires **async compaction** (merging small files into $256\text{ MB}$–$512\text{ MB}$ Parquet files).

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Micro-Batch Trigger Overrun** | Batch time ($45\text{ s}$) > trigger ($10\text{ s}$); lag grows monotonically | 10x spike exceeds per-trigger cluster capacity | Cap `maxOffsetsPerTrigger` (rate-limit each micro-batch) and autoscale workers |
| **Iceberg / S3 Small-File Explosion** | Downstream Trino/Spark queries slow down 50x | 5s micro-batch commits thousands of 100 KB Parquet files | Increase trigger interval (30s–60s) + run background Iceberg compaction |
| **Streaming Backpressure Death Spiral** | Checkpoints time out; job restarts and reprocesses same spike | Slow sink (e.g., Elastic/Postgres) blocks streaming operators | Decouple slow sinks via Kafka, enable unaligned checkpoints, shed non-critical load |
| **Cold-Start Replay Storm** | Reprocessing 7 days of Kafka data overwhelms external enrichment APIs | Streaming job calls live RPCs during historical backfill | Use async I/O with rate limits, or join against local/broadcast snapshots during backfill |

## 7. Trade-Offs & Alternatives

| Option | Latency | Throughput / Cost Efficiency | Operational Complexity | Best When |
| :--- | :--- | :--- | :--- | :--- |
| **Continuous Streaming (Flink)** | $10\text{ ms}$–$1\text{ s}$ | Medium (resident state & checkpoints) | High (watermarks, RocksDB, barriers) | Fraud, real-time pricing, SLA alerting, sessionization |
| **Micro-Batch (Spark Structured Streaming)** | $2\text{ s}$–$60\text{ s}$ | High (amortized shuffles & commits) | Medium (driver scheduling, compaction) | Near-RT ETL, lakehouse ingestion (Kafka $\to$ Iceberg) |
| **Batch (Spark / Trino / dbt)** | $15\text{ min}$–$24\text{ hr}$ | Highest (vectorized sort/merge, spot VMs) | Low (stateless retries, no watermarks) | Billing, daily reports, ML training, backfills |

## 8. When to Use (and When NOT to Use)
- **Use Continuous Streaming when:** Business value decays within seconds (fraud blocking, live bidding, circuit-breaker alerting, real-time personalization).
- **Use Micro-Batch when:** Seconds-to-minutes freshness is plenty (executive dashboards, lakehouse ETL, search index batching) and you want simpler fault recovery and high throughput per dollar.
- **Use Batch when:** Data is naturally bounded (daily invoicing, monthly compliance, ML feature backfills) or you need cheap spot-instance compute.

## 9. Interview Questions

<details>
<summary>1. [Basic] What is the core difference between micro-batching and continuous streaming?</summary>

- **Concise Answer:** Continuous streaming processes each event as it arrives through persistent, long-lived operators (millisecond latency), whereas micro-batching accumulates events for a short interval (e.g., 5–30 seconds) and executes a mini-batch job per interval.
- **Go Deeper:** Micro-batching amortizes task scheduling and sink commits (writing larger Parquet files or bulk DB upserts) at the cost of higher baseline latency.
- **Common Trap:** Claiming micro-batching cannot do event-time windowing—engines like Spark Structured Streaming *do* support event-time watermarks, just evaluated at micro-batch boundaries.
</details>

<details>
<summary>2. [Intermediate] Why is the Lambda Architecture largely considered an anti-pattern today compared to Kappa / Lakehouse?</summary>

- **Concise Answer:** Lambda requires maintaining two separate codebases (a streaming engine for speed and a batch engine for accuracy), leading to logic drift, double bugs, and operational overhead.
- **Go Deeper:** With modern engines (Flink/Spark) and transactional table formats (Apache Iceberg / Delta Lake), one pipeline can process both real-time streams and historical replays (**Kappa Architecture**).
- **Common Trap:** Assuming Kappa means storing *forever* in Kafka—in practice, you store short-term streams in Kafka and long-term history in Iceberg/S3.
</details>

<details>
<summary>3. [Intermediate] If a 5-second micro-batch job writes directly to S3 Parquet, what breaks after 24 hours?</summary>

- **Concise Answer:** The **small-file problem**: writing every 5 seconds across 100 partitions creates $>1.7\text{ million}$ tiny files per day, causing S3 `LIST`/metadata overhead and crippling downstream query engines.
- **Go Deeper:** Fix by (1) increasing trigger interval to 60s–300s where acceptable, (2) coalescing/repartitioning before write, and (3) running asynchronous table compaction (`OPTIMIZE` / Iceberg `rewrite_data_files`).
- **Common Trap:** Blaming Parquet compression instead of file count and metadata/S3 request overhead.
</details>

<details>
<summary>4. [Advanced] During a 10x traffic spike, why does a micro-batch job often survive better than an un-throttled continuous streaming job writing to a relational DB?</summary>

- **Concise Answer:** Micro-batching naturally **coalesces** $10\times$ more events into fewer, larger bulk upserts (`COPY` / batch `INSERT`), whereas naive per-event streaming amplifies RPCs and transaction commits by $10\times$, saturating DB connections and locks.
- **Go Deeper:** Continuous streaming can achieve the same resilience by buffering small micro-batches at the sink operator (`flushInterval = 500ms` or `batchSize = 5000`).
- **Common Trap:** Designing a streaming sink that opens a DB transaction per individual Kafka message.
</details>

<details>
<summary>5. [Scenario] Your streaming pipeline runs at 80% CPU at 1x steady state. After a 2-hour Kafka outage, how long will it take to catch up—and what happens if a 2x spike hits during recovery?</summary>

- **Concise Answer:** At 80% utilization ($M = 1.25\times$ capacity), catching up a 2-hour outage takes $2 / (1.25 - 1) = \mathbf{8\text{ hours}}$. If a $2\times$ spike hits during recovery, ingress exceeds capacity and **the backlog grows indefinitely**.
- **Go Deeper:** Provision streaming pipelines with at least $2\times$ headroom (or KEDA/autoscaling) and set `maxOffsetsPerTrigger` / rate limits so recovery doesn't OOM operators or overwhelm downstream sinks.
- **Common Trap:** Provisioning streaming clusters for 80–90% average CPU like stateless web servers.
</details>

## 10. Further Reading
- [Apache Flink — Unified Batch & Streaming](https://flink.apache.org/what-is-flink/flink-architecture/)
- [Spark Structured Streaming Programming Guide](https://spark.apache.org/docs/latest/structured-streaming-programming-guide.html)
- [Jay Kreps — Questioning the Lambda Architecture](https://www.oreilly.com/radar/questioning-the-lambda-architecture/)

---

**Navigation:** [Prev: 10. Change Data Capture (Debezium)](./10-change-data-capture-debezium.md) | [Module Index](./README.md) | [Next: 12. Long-Running Workflows (Temporal)](./12-long-running-workflows-temporal.md)
