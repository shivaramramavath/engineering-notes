# Message Queues vs. Event Logs

> Comparing destructive competing-consumer message queues (SQS, RabbitMQ) with immutable, offset-tracked append-only event logs (Apache Kafka, Pulsar) across retention, replayability, ordering, and 10x–100x throughput scaling.

| Metadata | Value |
| :--- | :--- |
| **Category** | Messaging & Streaming |
| **Level** | Beginner |
| **Prerequisites** | [00 Async Messaging & Decoupling](./00-async-messaging-and-decoupling.md) |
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
- **Message Queue (Point-to-Point / Competing Consumers):** A broker holds messages until a single consumer processes and acknowledges (`ACK`) each message, after which the broker **deletes** it. Examples: **Amazon SQS**, **RabbitMQ** (classic queues), **Redis Streams/Lists**.
- **Event Log (Append-Only Distributed Log):** A broker appends events sequentially into partitioned, immutable log segments retained for a configured time or size window (e.g., 7 days or forever). Consumers track their own **offset** (read cursor); reading an event does **not** delete it, allowing multiple independent consumer groups to read and **replay** history. Examples: **Apache Kafka 4.0**, **Apache Pulsar**, **Amazon Kinesis**.

## 2. Intuition & Mental Model
- **Message Queue = Post Office / Task Tray:** Once a worker picks up a task slip and stamps it `DONE` (`ACK`), the slip goes into the shredder. You cannot rewind yesterday's tray to recompute a bug fix.
- **Event Log = Newspaper Archive / Ledger:** New editions are appended to the end of the shelf. Reader A (Billing) may be on Page 104, while Reader B (Analytics) is on Page 80, and a new Reader C (Fraud ML) can start from Page 0 and read the entire 7-day history without affecting A or B.
- **Core Invariant:** Queues optimize for **per-message work distribution and flexible routing**; event logs optimize for **high-throughput sequential I/O, multi-consumer fan-out, and time-travel replay**.

## 3. How It Works Inside
```mermaid
flowchart LR
    subgraph MQ["Message Queue (Delete on ACK)"]
        P1[Producer] --> Q["Queue: m1, m2, m3"]
        Q -->|"m1 (in-flight)"| W1[Worker A]
        Q -->|"m2 (in-flight)"| W2[Worker B]
        W1 -->|"ACK -> delete m1"| Q
    end
    subgraph LOG["Event Log (Offset-Tracked Append)"]
        P2[Producer] --> L["Partition 0: [0][1][2][3]"]
        L -->|"offset=2"| G1["Group A (Billing)"]
        L -->|"offset=1"| G2["Group B (Analytics)"]
    end
```
*Legend: Message queues delete items upon `ACK` across competing workers; event logs retain immutable offsets read independently by multiple consumer groups.*

1. **Queue Lifecycle:** Message enters queue -> delivered to one worker (`visibility timeout` starts) -> if `ACK` arrives before timeout, broker deletes it; if timeout expires or `NACK`, message becomes visible again for another worker.
2. **Event Log Lifecycle:** Producer appends record to partition tail -> broker writes sequentially to OS page cache (`O(1)` append) -> each Consumer Group commits its offset periodically -> old segments are deleted only by retention TTL or compaction, never by consumer `ACK`.

## 4. Worked Math / Estimation / Simulation
**Storage & Throughput Sizing for an Event Log (50,000 events/s):**
- **Assumptions:** Baseline rate = `50,000 events/s`, average payload = `500 bytes`, retention = `7 days`, replication factor `RF = 3`.
- **Throughput:**
  $$\text{Write Bandwidth} = 50{,}000\text{ /s} \times 500\text{ B} = 25.0\text{ MB/s}$$
- **Daily Logical Volume:**
  $$25.0\text{ MB/s} \times 86{,}400\text{ s/day} = 2.16\text{ TB/day}$$
- **7-Day Cluster Disk (with RF = 3):**
  $$2.16\text{ TB/day} \times 7\text{ days} \times 3 = 45.36\text{ TB raw disk}$$
- **10x Spike for 1 Hour (`500,000 events/s = 250 MB/s`):**
  - Additional logical data = `250 MB/s * 3,600 s = 900.0 GB` (`+2.70 TB` raw with `RF=3`).
  - **Why Logs Win at 50k–500k/s:** Appending sequentially to disk achieves `> 500 MB/s` per NVMe drive, whereas a traditional queue tracking per-message `ACK`/delete state in a B-tree or RAM suffers random-IOPS and lock contention at `> 50k–100k/s`.

## 5. Scaling Behaviour (1x -> 10x -> 100x)
- **1x (Baseline):** Both queues and logs handle `1k–10k msg/s` comfortably. Queues are simpler when you only need 1 consumer group and per-message retries.
- **10x (Spike):**
  - **Message Queue:** In-memory queues (e.g., RabbitMQ classic) risk RAM exhaustion and paging stalls when millions of unacked/queued messages accumulate; managed queues (SQS) scale horizontally but lose strict ordering unless using FIFO (which caps throughput per message group).
  - **Event Log:** Sequential disk append + OS page cache absorbs 10x writes with flat `~2–5 ms` producer latency, provided partition count supports the aggregate throughput.
- **100x (Extreme Spike):**
  - **Message Queue:** Per-message `ACK` state tracking and visibility-timeout timers become a CPU/lock bottleneck unless sharded across hundreds of independent queues.
  - **Event Log:** Scales linearly by adding brokers and partitions (e.g., `100+` partitions), batching records (`linger.ms`), and enabling Zstd/LZ4 compression—regularly sustaining `> 1M msg/s` per cluster.

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Queue RAM Exhaustion** | RabbitMQ blocks all producers (flow control / OOM) | Consumers stall during a 10x spike; queue overflows RAM | Use lazy/quorum queues (disk-backed), set max-length + DLQ, or use an event log |
| **Log Disk Exhaustion** | Brokers reject writes (`DiskFull`) during multi-hour 10x spike | Retention set by time (`7 days`) without a `retention.bytes` cap | Set both `retention.ms` and `retention.bytes`, or enable **Tiered Storage** (S3/GCS) |
| **Visibility Timeout Expiry** | Duplicate processing storm under slow downstream | Worker takes `45 s` to process, but queue visibility timeout is `30 s` | Extend visibility lease via heartbeat or size timeout `> p99` processing time |
| **Replay Storm** | Replaying 7 days of log saturates consumer DB | New consumer group starts at `earliest` at max poll rate | Rate-limit replay consumers or replay into an isolated shadow/backfill topic |

## 7. Trade-Offs & Alternatives

| Dimension | Message Queue (SQS / RabbitMQ) | Event Log (Kafka 4.0 / Pulsar) |
| :--- | :--- | :--- |
| **Message Lifecycle** | Deleted after `ACK` | Retained by TTL/size; replayable |
| **Consumer Model** | Competing consumers (1 message -> 1 worker) | Consumer groups (1 partition -> 1 consumer per group) |
| **Fan-Out** | Needs explicit Exchange / SNS -> SQS per subscriber | Native: add a new Consumer Group ID |
| **Per-Message Retry / Delay** | Native (`NACK`, visibility timeout, delay queues) | Awkward (head-of-line blocking; needs retry topics) |
| **Ordering** | Weak (or low-throughput FIFO) | Strict within a partition |
| **100x Throughput** | Moderate–High (sharded SQS) | Very High (`1M+ msg/s` sequential I/O) |

## 8. When to Use (and When NOT to Use)
- **Use a Message Queue when:**
  - You have **task/job processing** where each job needs independent retry, backoff, or priority (e.g., PDF generation, email sending, webhook delivery).
  - Workers scale independently of partitions (e.g., 500 workers on 1 queue) and messages can be processed out-of-order.
- **Use an Event Log when:**
  - Multiple downstream systems need the same stream (analytics, search indexing, billing, audit).
  - You need **time-travel replay** (bug recovery, rebuilding read models/CQRS, ML feature backfills).
  - Throughput exceeds `50k+ msg/s` or strict per-key ordering is required.

## 9. Interview Questions

<details>
<summary>1. [Basic] What is the fundamental difference between a message queue and an event log?</summary>

- **Concise Answer:** A message queue deletes a message once a consumer acknowledges it, whereas an event log appends events immutably and retains them for a configured window so multiple consumer groups can read and replay at their own offsets.
- **Go Deeper:** Because logs don't track per-message `ACK` state, brokers only store one integer offset per `(consumer_group, partition)`, enabling `O(1)` sequential disk I/O and massive throughput.
- **Common Trap:** Saying "Kafka can't do queuing." Kafka can act like a queue via a single consumer group, though concurrency is capped by partition count unless using shared queues (e.g., Kafka KIP-932 Queues for Kafka / Pulsar Shared subscriptions).
</details>

<details>
<summary>2. [Intermediate] Why is per-message retry with backoff easy in SQS/RabbitMQ but awkward in an append-only event log?</summary>

- **Concise Answer:** In a queue, a failed message is hidden (`visibility timeout`) and other workers immediately process the next message. In an event log, a partition has a single sequential offset—if you block on offset `42`, offsets `43+` stall (head-of-line blocking).
- **Go Deeper:** To retry without blocking in Kafka, you publish the failed event to a separate `retry-5s` or `retry-1m` topic (or a DLQ), advancing the main partition offset.
- **Common Trap:** Using `Thread.sleep(10_000)` inside a Kafka consumer loop—this stalls the entire partition and can trigger a consumer group rebalance if `max.poll.interval.ms` is exceeded.
</details>

<details>
<summary>3. [Intermediate] How does an event log achieve higher throughput than a traditional message queue at 100k+ msg/s?</summary>

- **Concise Answer:** Append-only sequential disk writes, OS page-cache batching, and zero-copy (`sendfile`) network transfers avoid random disk IOPS and per-message lock/delete overhead.
- **Go Deeper:** In addition, producers batch hundreds of messages into a single compressed network frame, amortizing syscalls and replication RTTs.
- **Common Trap:** Assuming disk-backed means slow. Modern NVMe sequential writes (~1 ms per 1 MB) with OS page cache outperform in-memory queues that must sync per-message state to disk for durability.
</details>

<details>
<summary>4. [Advanced] You have 100 workers, but your Kafka topic has only 8 partitions. What happens during a 10x spike?</summary>

- **Concise Answer:** Only 8 workers can actively read; the other 92 workers sit idle because Kafka assigns at most one consumer per partition within a single consumer group.
- **Go Deeper:** To scale beyond partition count without repartitioning, decouple ingestion from execution: 8 fast consumer threads pull from Kafka and hand off tasks into an in-memory worker pool (careful with offset commits!) or an SQS/task queue.
- **Common Trap:** Assuming adding more Kubernetes pods automatically increases Kafka consumer throughput when `pods > partitions`.
</details>

<details>
<summary>5. [Basic] When would you run BOTH an event log and a message queue in the same architecture?</summary>

- **Concise Answer:** Use an event log (Kafka) as the central event backbone for domain events and replayable streams, and bridge specific side-effect consumers (like 3P webhook delivery with per-job exponential backoff) into a task queue (SQS/RabbitMQ).
- **Go Deeper:** This combines Kafka's multi-consumer fan-out and auditability with a task queue's flexible per-message retry and unbounded worker concurrency.
- **Common Trap:** Forcing every async job into Kafka or every event stream into SQS when their access patterns clearly diverge.
</details>

## 10. Further Reading
- [Apache Kafka Documentation — Design & Log Internals](https://kafka.apache.org/documentation/#design)
- [Martin Kleppmann — Designing Data-Intensive Applications, Ch. 11 (Stream Processing)](https://dataintensive.net/)

---

**Navigation:** [Prev: 00 Async Messaging & Decoupling](./00-async-messaging-and-decoupling.md) | [Module Index](./README.md) | [Next: 02 Pub/Sub & Fan-Out Patterns](./02-pub-sub-and-fanout-patterns.md)
