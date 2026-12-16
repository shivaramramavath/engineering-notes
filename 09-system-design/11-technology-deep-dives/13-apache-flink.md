# Apache Flink (Component Deep Dive)

> Stateful stream-processing engine with true event-time semantics, watermarks, and Chandy-Lamport asynchronous checkpoints for low-latency, exactly-once pipelines—vulnerable to backpressure cascades and checkpoint stalls under 10x–100x skew.

| Metadata | Value |
| :--- | :--- |
| **Category** | Stream Processing / Compute |
| **Level** | Advanced |
| **Prerequisites** | [Distributed Systems Theory](../04-distributed-systems-theory/README.md), [Kafka & Event Streaming](./04-kafka-and-event-streaming.md) |
| **Time to Read** | 25–35 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [What It Is & The Problem It Solves](#1-what-it-is--the-problem-it-solves)
2. [How It Works Inside](#2-how-it-works-inside)
3. [Key Configuration & Design Decisions](#3-key-configuration--design-decisions)
4. [Scaling Behaviour (Where It Scales & Where It Stops)](#4-scaling-behaviour-where-it-scales--where-it-stops)
5. [Failure Modes & How to Survive Them](#5-failure-modes--how-to-survive-them)
6. [Behaviour Under Traffic Spikes](#6-behaviour-under-traffic-spikes)
7. [Trade-Offs & Alternatives](#7-trade-offs--alternatives)
8. [When to Use (and When NOT to Use)](#8-when-to-use-and-when-not-to-use)
9. [Typical Technologies, Monitoring Signals & Cost Notes](#9-typical-technologies-monitoring-signals--cost-notes)
10. [Interview Questions](#10-interview-questions)
11. [Further Reading](#11-further-reading)

---

## 1. What It Is & The Problem It Solves

Stateless consumers reading from Kafka cannot reliably compute **windowed aggregations** (e.g., 5-minute fraud velocity per card), **stream-to-stream joins**, or **out-of-order event-time logic** across millions of keys without losing state on crashes or double-counting on retries.

**Apache Flink** solves this by co-locating **partitioned local state** (in-memory heap or embedded **RocksDB**) with each parallel operator subtask, advancing **event-time watermarks** to bound lateness, and taking **asynchronous distributed snapshots** (Chandy-Lamport checkpoint barriers) to object storage (S3/GCS/HDFS) so pipelines recover with **exactly-once state consistency**.

---

## 2. How It Works Inside

```mermaid
flowchart LR
    Src["Kafka Source Subtasks"] -->|"Records + Barrier n"| KeyBy["KeyBy Hash Shuffle"]
    KeyBy -->|"Keyed Stream"| Op["Window / Join Operator"]
    Op <-->|"Local Read/Write"| Rocks["RocksDB State Backend"]
    Op -->|"Async SST Upload"| S3["Object Storage (Checkpoints)"]
    Op -->|"Committed Output"| Sink["Two-Phase Commit Sink"]
    JM["JobManager (Coordinator)"] -.->|"Trigger Barrier n"| Src
    Op -.->|"Ack Barrier n"| JM
```

**Legend:**
- **JobManager (JM) & TaskManagers (TMs):** The JobManager schedules the DAG, triggers checkpoints, and tracks acknowledgments. TaskManagers execute operator subtasks in **Task Slots** (isolated memory slices sharing a JVM).
- **Chandy-Lamport Checkpoints:** The JM injects a lightweight **checkpoint barrier** into sources. As barriers flow alongside data, operators snapshot their local RocksDB SST files asynchronously to S3 without stopping record processing.
- **Event Time & Watermarks:** Watermarks (`W(t)`) assert that no more events with timestamp `< t` are expected, triggering window evaluation even when network delays reorder events.
- **Credit-Based Flow Control:** Downstream tasks advertise available network buffers to upstream tasks. When a downstream task slows down, credits drop to zero and **backpressure** propagates cleanly back to the Kafka source.

---

## 3. Key Configuration & Design Decisions

| Decision | Guidance | Impact |
| :--- | :--- | :--- |
| **State Backend** | `EmbeddedRocksDBStateBackend` for >10 GB state; `HashMapStateBackend` for small/low-latency state | RocksDB spills to local NVMe and enables **incremental checkpoints**; Heap is faster but OOMs if state grows unexpectedly |
| **Checkpointing Mode** | `EXACTLY_ONCE` with **Unaligned Checkpoints** enabled under heavy backpressure | Aligned checkpoints wait for barriers on all input channels; unaligned checkpoints serialize in-flight buffers so checkpoints complete during backpressure |
| **Watermark Strategy** | `forBoundedOutOfOrderness(Duration)` + `withIdleness(Duration)` | Without `withIdleness`, a single quiet Kafka partition stalls the global watermark indefinitely |
| **Two-Phase Commit Sink** | Kafka transactional sink or idempotent upsert (e.g., Iceberg/ClickHouse/Postgres) | End-to-end exactly-once requires sink transactions committed only after checkpoint completion |
| **Key Distribution** | Avoid hot keys; use two-phase **local-global aggregation** (salted keys) | Prevents one subtask from saturating CPU/RocksDB while 63 other slots sit idle |

### Worked Sizing Example (Illustrative)
Assume a stateful aggregation job at **100,000 events/s** (1 KiB/event), **1,000,000 active keys** (2 KiB state/key), **64 TaskManager slots**, and **30s incremental checkpoints** (5% dirty keys per interval):
- **Ingress throughput:** `100,000 * 1,024 B = 102.4 MB/s` (`~1,562.5 events/s/slot`).
- **Total RocksDB state:** `1,000,000 * 2,048 B = 2.05 GB` (~32 MB/slot).
- **Incremental checkpoint upload:** `2.05 GB * 5% = 102.4 MB` every 30s = **`3.41 MB/s`** sustained write bandwidth to S3.

---

## 4. Scaling Behaviour (Where It Scales & Where It Stops)

- **Linear Horizontal Scale (1x → 10x):** Adding TaskManagers and increasing operator parallelism scales throughput linearly as long as the upstream Kafka topic has enough partitions (`partitions >= max_parallelism` or `keyBy` redistributes evenly) and state is well-keyed.
- **Where It Stops (10x → 100x):**
  1. **Checkpoint Coordination & S3 Rate Limits:** At 1,000+ parallelism, a single checkpoint generates `parallelism * subtasks` small SST file uploads (`PUT` requests) to S3 simultaneously, hitting S3 prefix rate limits or overwhelming the JobManager's checkpoint coordinator RPCs.
  2. **RocksDB Write Amplification & Compaction:** Under 100x state churn, RocksDB background compaction saturates local NVMe IOPS, starving operator threads.
  3. **Rescaling Downtime:** Changing parallelism without **Reactive Mode** / **Adaptive Scheduler** requires a stop-with-savepoint and restart, causing temporary lag spikes.

---

## 5. Failure Modes & How to Survive Them

| Failure Mode | Symptom | Mitigation |
| :--- | :--- | :--- |
| **TaskManager OOM / Crash** | Subtask lost; job restarts from last completed checkpoint | Use RocksDB managed memory (`state.backend.rocksdb.memory.managed: true`) to cap off-heap native memory; enable **task-local recovery** so restarts read local disk instead of downloading GBs from S3 |
| **Checkpoint Alignment Timeout** | Checkpoints time out repeatedly under backpressure; lag grows unbounded | Enable **Unaligned Checkpoints** (`execution.checkpointing.unaligned.enabled: true`) and **buffer debloating** so barriers bypass queued buffers |
| **Idle Partition Watermark Stall** | Windows never fire; state grows until disk fills | Configure `WatermarkStrategy.withIdleness(...)` and **State TTL** (`StateTtlConfig`) to evict orphaned keys |
| **JobManager Single Point of Failure** | Running job loses coordinator; tasks fail | Run **JobManager HA** backed by **Kubernetes ConfigMaps/Leases** (or ZooKeeper) with checkpoints persisted in S3 |

---

## 6. Behaviour Under Traffic Spikes

- **10x Spike (Flash Crowd / Viral Event):**
  - Flink's credit-based flow control absorbs short bursts in network buffers and then applies **backpressure** to the Kafka source. Kafka acts as the shock absorber—Flink does not drop data or crash, though end-to-end latency increases until autoscaling (Flink Kubernetes Operator + Adaptive Scheduler) adds TaskManagers.
- **100x Spike / Hot-Key Skew (Retry Storm or Celebrity Account):**
  - If 80% of the 100x spike hashes to a single `keyBy` key, **one subtask** hits 100% CPU and stalls. Because checkpoint barriers cannot pass the stalled subtask under aligned checkpointing, **the entire job's checkpoints fail**, and backpressure propagates upstream across all partitions.
  - **Survival Pattern:** Apply **salted two-stage aggregation** (append `hash(event) % N` for pre-aggregation, then strip salt for final merge) and **async I/O** (`AsyncDataStream`) with circuit breakers for external enrichment lookups.

---

## 7. Trade-Offs & Alternatives

| Engine | Latency | State Size | Ops Complexity | Best Fit |
| :--- | :--- | :--- | :--- | :--- |
| **Apache Flink** | Sub-second (10–100 ms) | Multi-TB (RocksDB + S3) | High | Complex event-time windows, CEP, stream-stream joins, exactly-once |
| **Kafka Streams** | Sub-second | Medium (RocksDB) | Low (library in your app) | Microservices already on Kafka needing simple stateful transforms without a cluster |
| **Spark Structured Streaming** | 100 ms–seconds (micro-batch) | Large | Medium | Teams unified on Spark/Databricks batch + streaming |
| **ClickHouse / RisingWave** | Sub-second–seconds | Large | Low–Medium | SQL-first streaming materialized views and real-time OLAP |

---

## 8. When to Use (and When NOT to Use)

**Use Apache Flink when:**
- You need **event-time windowing**, **late-arrival handling**, or **multi-stream temporal joins** with strict **exactly-once** guarantees.
- State per operator exceeds single-node RAM (tens of GBs to TBs).

**Do NOT use Apache Flink when:**
- You only need stateless `map`/`filter` enrichment (a lightweight consumer group or Kafka Streams is far simpler).
- You need ad-hoc OLAP queries over historical + real-time data (use ClickHouse, Pinot, or Druid).
- Your team lacks operational capacity to tune JVM/RocksDB memory, checkpointing, and Kafka lag recovery.

---

## 9. Typical Technologies, Monitoring Signals & Cost Notes

- **Ecosystem:** Flink Kubernetes Operator, RocksDB, Apache Kafka, Apache Iceberg / Paimon (lakehouse sinks), S3/GCS.
- **Critical Monitoring Signals:**
  - `backPressuredTimeMsPerSecond` (should be near `0`; sustained `1000` means downstream bottleneck).
  - `lastCheckpointDuration` and `numberOfFailedCheckpoints` (rising duration precedes OOM/timeouts).
  - `currentOutputWatermark` lag vs wall-clock time (detects stalled partitions).
  - `records-lag-max` on Kafka source.
- **Cost Notes:** Compute is always-on (unlike serverless batch), and RocksDB requires fast local NVMe SSDs (`i3en`/`c6id` instances) plus S3 `PUT` request costs if checkpoint intervals are too aggressive (e.g., `< 10s`).

---

## 10. Interview Questions

<details>
<summary>1. Why does Flink use Chandy-Lamport checkpoint barriers instead of pausing the whole pipeline?</summary>

Pausing all operators to flush state to S3 would introduce multi-second latency spikes on every checkpoint. By injecting **barriers** into the data stream, operators continue processing records from unblocked channels while asynchronously uploading immutable RocksDB SST files in the background—keeping p99 latency low.

</details>

<details>
<summary>2. What happens to aligned checkpoints during severe backpressure, and how do unaligned checkpoints fix it?</summary>

In **aligned checkpointing**, an operator with two input channels must buffer records from the faster channel once it receives Barrier *n* until Barrier *n* arrives on the slower, backpressured channel. Under severe backpressure, barriers take minutes to travel through full network buffers, causing checkpoint timeouts. **Unaligned checkpoints** let the barrier overtake queued buffers and persist those in-flight buffers as part of the checkpoint state, guaranteeing progress at the cost of larger checkpoint sizes.

</details>

<details>
<summary>3. How do you handle a 100x hot-key spike in a Flink `keyBy` window?</summary>

Split the aggregation into **two phases**: (1) salt the key (`key + "_" + (random % 32)`) to spread the hot key across 32 subtasks for partial aggregation, and (2) `keyBy(originalKey)` to merge the 32 partial results. This eliminates single-subtask CPU/RocksDB saturation.

</details>

<details>
<summary>4. Why can a single idle Kafka partition freeze all event-time windows in Flink?</summary>

An operator's watermark is the **minimum** of all incoming channel watermarks. If 1 of 64 Kafka partitions receives no data, its watermark stays at `-infinity`, holding back the global watermark. Configuring `withIdleness(Duration)` marks quiet partitions as idle so the operator advances its watermark using the active partitions.

</details>

<details>
<summary>5. How does Flink guarantee end-to-end exactly-once when writing to Kafka or S3?</summary>

Flink pairs internal checkpointed state with a **Two-Phase Commit (`TwoPhaseCommitSinkFunction` / Sink V2)** sink: operators pre-commit data into a Kafka transaction (or staged S3 part) during checkpoint *n*, and the JobManager instructs sinks to **commit** the transaction only after all operators acknowledge checkpoint *n*. Consumers must read with `isolation.level=read_committed`.

</details>

---

## 11. Further Reading

- Carbone et al., *Apache Flink: Stream and Batch Processing in a Single Engine* (IEEE Data Eng. Bull., 2015)
- Apache Flink Checkpointing & Unaligned Checkpoints Docs: https://nightlies.apache.org/flink/flink-docs-stable/
- Flink Kubernetes Operator: https://nightlies.apache.org/flink/flink-kubernetes-operator-docs-stable/

---

**Navigation:** [Prev: etcd & ZooKeeper](./12-etcd-and-zookeeper.md) | [Module Index](./README.md) | [Next: Temporal Workflow Engine](./14-temporal-workflow-engine.md)
