# Apache Kafka (Component Deep Dive)

> Distributed, append-only commit log delivering multi-GB/s throughput via sequential disk I/O, OS page-cache zero-copy (`sendfile()`), and partitioned parallelism—running in **Apache Kafka 4.0** completely without ZooKeeper via **KRaft** metadata consensus and **KIP-848** rebalance-free consumer groups.

| Metadata | Value |
| :--- | :--- |
| **Category** | Messaging / Event Streaming |
| **Level** | Intermediate / Advanced |
| **Prerequisites** | [Messaging & Streaming](../05-messaging-and-streaming/README.md), [Distributed Systems Theory](../04-distributed-systems-theory/README.md) |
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

Traditional message brokers track per-message delivery state in memory/DB and delete messages upon acknowledgment, which collapses under high throughput or when multiple downstream consumers need to replay history.

**Apache Kafka** reframes messaging as a **durable, partitioned, append-only commit log**:
- **Sequential I/O + OS Page Cache:** Producers append to segment files; consumers read from OS page cache via **`sendfile()` zero-copy** (kernel transfers bytes directly from page cache to NIC socket buffer without user-space copies).
- **Independent Replayable Consumers:** Consumers track their own numeric **offset** (`__consumer_offsets`), allowing multiple teams to read the same stream at different speeds or replay days of history.
- **Kafka 4.0 (Verified 2026):** Completely removes Apache ZooKeeper. Metadata runs natively on **KRaft** (Kafka Raft metadata quorum), and **KIP-848** introduces a server-side consumer group protocol eliminating stop-the-world consumer rebalances.

---

## 2. How It Works Inside

```mermaid
flowchart LR
    Prod["Producers (Batch + LZ4/Zstd)"] -->|"key hash -> Partition"| Lead["Partition Leader Broker"]
    Lead -->|"Append"| Seg["Log Segments + Page Cache"]
    Lead -->|"ISR Replicate"| Fol["Follower Brokers (RF=3)"]
    Seg -->|"Zero-Copy sendfile()"| CG["Consumer Group (KIP-848)"]
    KRaft["KRaft Controller Quorum (Raft)"] -.->|"Metadata Log"| Lead
```

**Legend:** Producers batch records per partition and send to the **Partition Leader**, which appends to local log segments and replicates to **In-Sync Replicas (ISR)**. Consumers pull from the leader (or closest replica with Rack Awareness) via `sendfile()`. **KRaft** controllers manage cluster metadata via an internal Raft log.

### Core Mechanics
1. **Topics, Partitions & Ordering:** A topic is split into $P$ ordered partitions. Records with the same key (`murmur2(key) % P`) land on the same partition, guaranteeing per-key ordering.
2. **ISR & High Watermark (HW):**
   - Followers fetch from the leader. Replicas caught up within `replica.lag.time.max.ms` form the **ISR**.
   - A message is **committed** (and visible to consumers) only when all ISR members have written it (advancing the **High Watermark**).
3. **KRaft (No ZooKeeper in Kafka 4.0):** Metadata (topics, partitions, ACLs, ISR changes) is stored in an internal `@metadata` topic replicated via Raft across 3 or 5 controller nodes—enabling millions of partitions and sub-second controller failover.
4. **KIP-848 Next-Gen Consumer Protocol:** Moves partition assignment from client-side "stop-the-world" sync barriers to incremental, server-side assignment on the group coordinator, preventing rebalance storms during pod autoscaling.

---

## 3. Key Configuration & Design Decisions

| Parameter | Recommended Production Setting | Why It Matters |
| :--- | :--- | :--- |
| **`acks` + `min.insync.replicas`** | `acks=all` + `min.insync.replicas=2` (`RF=3`) | Zero data loss if 1 broker dies; blocks writes rather than losing data if 2 brokers die. |
| **`enable.idempotence`** | `true` (default in modern Kafka) | Assigns Producer ID + sequence number to deduplicate retries on the broker. |
| **`compression.type`** | `lz4` or `zstd` | Cuts network & disk usage 3x–5x with minimal CPU when paired with `linger.ms=5–20`. |
| **`unclean.leader.election.enable`** | `false` | Prevents out-of-sync replicas from becoming leader and silently truncating committed data. |
| **Partition Count** | $\max(\text{Target Throughput} / \text{Partition MB/s}, \text{Max Consumer Pods})$ | Too few limits parallelism; too many (> 4,000/broker) increases open file handles and replication overhead. |

### Sizing & Capacity Math (Worked Example)
Suppose a cluster ingests **500 MB/s** raw events with **Replication Factor = 3**, **7-day retention**, and `zstd` compression (assume 2x compression $\rightarrow$ **250 MB/s** on wire/disk; let's size conservatively for **500 MB/s uncompressed**):
- **Total cluster disk write rate:** $500\text{ MB/s} \times 3\text{ (RF=3)} = \mathbf{1{,}500\text{ MB/s}}$.
- **Inter-broker replication bandwidth:** $500\text{ MB/s} \times 2\text{ followers} = \mathbf{1{,}000\text{ MB/s}}$ (8 Gbps).
- **Daily raw ingress:** $500\text{ MB/s} \times 86{,}400\text{ s} / 1024^2 \approx \mathbf{41.2\text{ TB/day}}$.
- **7-day storage (RF=3):** $41.2\text{ TB} \times 7 \times 3 \approx \mathbf{865.2\text{ TB}}$ (plus ~20% headroom $\rightarrow$ ~1 PB NVMe/SSD, or use **Tiered Storage** to offload older segments to S3!).

---

## 4. Scaling Behaviour (Where It Scales & Where It Stops)

- **Throughput Scaling:** Add brokers and increase topic partitions; throughput scales nearly linearly to **tens of GB/s** across hundreds of brokers.
- **Consumer Scaling:** A consumer group can scale up to $N = \text{partition count}$ parallel consumer instances. Extra consumers sit idle.
- **Where It Stops:**
  1. **Hot Partition (Key Skew):** If 80% of events share `key="default"` or one celebrity tenant, one partition (and its single leader broker) saturates its NIC/disk while 99 other partitions sit idle.
  2. **Cold Reads (Cache Misses):** Kafka assumes consumers read near the tail (hot in OS page cache). If 50 consumers suddenly replay 3-day-old data, they thrash page cache and saturate random disk reads, hurting live producer latency.
  3. **Slow Consumer != Backpressure:** Kafka does not slow producers when consumers lag; if lag exceeds `retention.ms`, unconsumed messages are deleted.

---

## 5. Failure Modes & How to Survive Them

| Failure Mode | Mechanism | Mitigation |
| :--- | :--- | :--- |
| **Rebalance Storm (Pre-KIP-848)** | A slow consumer misses `max.poll.interval.ms` (default 5 min), triggering a group rebalance that pauses *all* consumers repeatedly. | Upgrade to **Kafka 4.0 (KIP-848)** or use `CooperativeStickyAssignor`; decouple heavy processing from the `poll()` loop. |
| **Under-Replicated Partitions (URP)** | Broker disk/NIC saturation or GC pauses cause followers to drop out of ISR; with `min.insync.replicas=2`, producers get `NotEnoughReplicasException`. | Monitor `UnderReplicatedPartitions > 0`; throttle partition reassignments (`leader.replication.throttled.rate`). |
| **Broker Disk Full** | Consumer lag + long `retention.ms` fills broker disks, crashing brokers immediately. | Set `retention.bytes` per partition (not just `retention.ms`) and enable **Tiered Storage** (S3/GCS). |
| **Poison Pill Message** | A malformed record causes a consumer to crash in an infinite retry loop, halting the entire partition. | Route failed records to a **Dead-Letter Topic (DLT)** after $N$ retries with schema validation (Protobuf/Avro + Schema Registry). |

---

## 6. Behaviour Under Traffic Spikes

- **10x Producer Spike:** Producers buffer in `buffer.memory` and compress larger batches (`batch.size`, `linger.ms`), actually *improving* broker efficiency per byte. Ensure broker NICs and disk IOPS have >= 2x–3x headroom.
- **100x Spike / Backlog Catch-Up:**
  - **Symptom:** Producers spike 100x $\rightarrow$ consumers fall behind $\rightarrow$ consumer lag grows to millions of messages $\rightarrow$ once consumers read older segments, OS page cache misses trigger heavy disk reads, competing with producer writes.
  - **Defense:**
    1. **Pre-provision Partitions (or Over-Partition Modestly):** You cannot easily autoscale consumers past the partition count without splitting partitions (which breaks key ordering).
    2. **KEDA Autoscaling:** Scale consumer pods on `kafka_consumergroup_lag` up to the partition count.
    3. **Quota Enforcement:** Configure broker **client quotas** (`producer_byte_rate`, `consumer_byte_rate`) so one runaway tenant doesn't starve the cluster.
    4. **Hot-Key Mitigation:** For skewed keys where strict ordering isn't required, salt keys (`key#0..9`) or use round-robin (`null` key).

---

## 7. Trade-Offs & Alternatives

| Dimension | Apache Kafka (4.0) | RabbitMQ (Quorum Queues) | NATS JetStream |
| :--- | :--- | :--- | :--- |
| **Model** | Pull-based partitioned commit log | Smart broker / dumb consumer (push) | Subject-based stream + Raft |
| **Replayability** | Native (days/months/tiered S3) | Limited (Streams only; classic deletes on ACK) | Native (stream retention) |
| **Per-Message Routing** | Partition-level only | Rich AMQP exchanges & routing keys | Wildcard subjects (`orders.*.eu`) |
| **Throughput Ceiling** | Highest (GB/s via zero-copy) | Moderate (10k–100k msg/s per queue) | High (100k–1M+ msg/s) |

---

## 8. When to Use (and When NOT to Use)

- **Use Kafka when:** You need high-throughput event streaming, durable replayable logs, Event Sourcing / CDC (Debezium), stream processing (Flink/Kafka Streams), or decoupling multiple independent consumer groups.
- **Do NOT use Kafka when:**
  - You need **per-message priority queues**, delayed/scheduled jobs (`deliver at T+30m`), or complex routing per message (use RabbitMQ or Temporal).
  - You need **ultra-low-latency RPC / request-reply** across thousands of dynamic topics/subjects (use NATS).
  - Your volume is `< 1,000 msg/s` and you don't want to operate a distributed cluster (use SQS, RabbitMQ, or Postgres-backed queues).

---

## 9. Typical Technologies, Monitoring Signals & Cost Notes

- **Ecosystem:** Apache Kafka 4.0 (KRaft), Redpanda (C++ Kafka-compatible), Confluent Platform/Cloud, AWS MSK, Debezium, Apache Flink.
- **Golden Monitoring Signals:**
  - `UnderReplicatedPartitions` (must be `0` steady state) & `OfflinePartitionsCount` (must be `0`).
  - `ConsumerLag` (messages & time-lag per consumer group/partition).
  - `RequestHandlerAvgIdlePercent` & `NetworkProcessorAvgIdlePercent` (broker CPU/network headroom).
  - `LogEndOffset` growth rate vs disk utilization.
- **Cost Notes:** Cross-AZ replication & consumer traffic in cloud environments (`RF=3` across 3 AZs) often costs more than compute/storage! Use **Rack-Aware Follower Fetching** (`client.rack`) so consumers read from a replica in the *same AZ*.

---

## 10. Interview Questions

<details>
<summary>1. Why is Kafka faster than traditional databases/brokers even though it persists every message to disk?</summary>

Two reasons: (1) **Sequential disk I/O** on append-only segments (hundreds of MB/s even on HDD, GB/s on NVMe) avoids random seeks; (2) **OS Page Cache + Zero-Copy (`sendfile()`)** lets producers write to page cache and consumers read directly from page cache to NIC without copying bytes into JVM heap or user space.
</details>

<details>
<summary>2. What changed in Apache Kafka 4.0 regarding ZooKeeper and consumer rebalances?</summary>

Kafka 4.0 **completely removes ZooKeeper**, running exclusively on **KRaft** (Kafka Raft metadata mode) where controller nodes manage cluster metadata in an internal Raft log. It also introduces **KIP-848** (next-gen consumer group protocol), moving partition assignment to incremental server-side coordination so scaling consumers no longer triggers stop-the-world rebalance pauses.
</details>

<details>
<summary>3. If a topic has 10 partitions and you spin up 20 consumers in the same consumer group, what happens?</summary>

Only **10 consumers** receive partitions (1 each), and the other **10 consumers sit completely idle**. In Kafka, a partition can be assigned to at most one consumer per consumer group to preserve per-partition ordering. To scale to 20 consumers, you must either increase partitions (which changes key hashing) or decouple processing onto worker threads inside each consumer (carefully managing offset commits).
</details>

<details>
<summary>4. How do you guarantee zero data loss in Kafka without killing throughput?</summary>

Set `acks=all`, `min.insync.replicas=2` (with `replication.factor=3`), `unclean.leader.election.enable=false`, and `enable.idempotence=true`. You do *not* need `flush.messages=1` (per-message `fsync`), because durability comes from **in-memory replication across 2+ independent AZs/brokers** before acknowledging the producer.
</details>

<details>
<summary>5. A consumer group has 50 million messages of lag after an outage. When it starts catching up, producer latency spikes across the whole cluster. Why?</summary>

Consumers catching up on old offsets miss the **OS page cache**, forcing the broker to perform **heavy disk reads** from older log segments. Those disk reads contend with producer writes and follower replication on the same disks/PCIe bus, spiking `produce` latency. Mitigations: isolate workloads, use **Tiered Storage**, or throttle consumer catch-up byte rates via Kafka quotas.
</details>

---

## 11. Further Reading
- [Apache Kafka Documentation (KRaft & KIP-848)](https://kafka.apache.org/documentation/)
- [Messaging & Streaming Fundamentals](../05-messaging-and-streaming/README.md)

---

**Navigation:** [Prev: 05 MySQL InnoDB & Vitess](./05-mysql-innodb-and-vitess.md) | [Module Index](./README.md) | [Next: 07 RabbitMQ & NATS](./07-rabbitmq-and-nats.md)
