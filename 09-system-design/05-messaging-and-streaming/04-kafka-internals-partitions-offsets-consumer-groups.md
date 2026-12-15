# Kafka Internals: Partitions, Offsets & Consumer Groups

> How Apache Kafka 4.0 (KRaft metadata quorum without ZooKeeper + KIP-848 consumer protocol) achieves millions of messages per second via partitioned append-only logs, OS page cache, zero-copy `sendfile`, and cooperative rebalancing.

| Metadata | Value |
| :--- | :--- |
| **Category** | Messaging & Streaming |
| **Level** | Intermediate |
| **Prerequisites** | [01 Message Queues vs. Event Logs](./01-message-queues-vs-event-logs.md) |
| **Time to Read** | 25–30 minutes |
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
Apache Kafka is a distributed, partitioned, replicated **commit log**. Instead of storing all messages in one monolithic queue, a Kafka **Topic** is split into **Partitions** distributed across **Brokers**.
- **Kafka 4.0 Milestone (Verified 2026):** Apache Kafka 4.0 completely removes Apache ZooKeeper. Cluster metadata (topics, partition leaders, ISR membership, ACLs) is managed natively inside Kafka via **KRaft** (Kafka Raft metadata mode), eliminating split-brain metadata sync and enabling clusters with hundreds of thousands of partitions and sub-second controller failover.
- **KIP-848 (Next-Gen Consumer Rebalance Protocol):** Moves partition assignment logic from the client leader to the **Group Coordinator** on the broker, enabling incremental, non-stop-the-world rebalances.

## 2. Intuition & Mental Model
- **Topic = Multi-Lane Highway; Partition = Single Lane:** Within a single lane (partition), cars (events) stay in strict FIFO order. To scale throughput 10x, you add more lanes (partitions) across more bridges (brokers).
- **Consumer Group = Team of Drivers:** If you have 6 lanes (partitions) and 3 drivers (consumers in one `group.id`), each driver handles 2 lanes. If you add a 7th driver, they sit on the bench—because **at most one consumer per group reads a given partition at any time**.
- **Core Invariant:** Partition count sets the **upper bound on consumer parallelism** within a single consumer group.

## 3. How It Works Inside
```mermaid
flowchart LR
    KR["KRaft Quorum (Metadata, No ZK)"] -.->|"Leader/ISR state"| B1["Broker 1 (P0 Leader)"]
    KR -.->|"Leader/ISR state"| B2["Broker 2 (P1 Leader)"]
    P["Producer"] -->|"key hash -> P0"| B1
    P -->|"key hash -> P1"| B2
    B1 <-->|"Replication (ISR)"| B2
    B1 -->|"sendfile() Zero-Copy"| C1["Consumer 1 (Group A)"]
    B2 -->|"sendfile() Zero-Copy"| C2["Consumer 2 (Group A)"]
```
*Legend: KRaft controllers manage cluster metadata without ZooKeeper; producers route by partition key; brokers replicate partitions via ISR and serve consumers directly from OS page cache via `sendfile()`.*

1. **Zero-Copy & OS Page Cache:** Kafka does **not** cache messages in JVM heap (avoiding GC pauses). Brokers write sequentially to `.log` segment files in the OS page cache. Caught-up consumers read directly from RAM via the Linux `sendfile()` syscall—bypassing user-space memory copies entirely.
2. **Replication & Durability (`acks=all` + `min.insync.replicas`):** Each partition has 1 **Leader** and $R-1$ **Followers**. Followers in sync within `replica.lag.time.max.ms` form the **ISR (In-Sync Replicas)**. With `acks=all` and `min.insync.replicas=2` (on `RF=3`), a write succeeds only after 2 replicas persist it, surviving any single-broker crash with zero data loss.
3. **Offsets & `__consumer_offsets`:** Consumers periodically commit their read position (`offset`) to an internal compacted Kafka topic (`__consumer_offsets`), not to ZooKeeper.

## 4. Worked Math / Estimation / Simulation
**Partition Sizing & Page Cache Window:**
- **Assumptions:** 10x peak write throughput = `200 MB/s`; safe single-partition throughput budget = `15 MB/s` (bounded by single-partition leader/consumer network & serialization); broker OS page cache = `64 GiB`.
- **Minimum Partitions:**
  $$\text{Partitions}_{\min} = \left\lceil \frac{200\text{ MB/s}}{15\text{ MB/s}} \right\rceil = 14 \rightarrow \text{provision } \mathbf{16\text{ or }24\text{ partitions}}$$
  *(Rule of thumb: size partitions for future 10x peak + target consumer parallelism, because increasing partitions later changes `hash(key) % N` routing!)*
- **Page Cache "Hot Window" Before Cold Disk Reads:**
  $$\text{Cache Window} = \frac{64\text{ GiB} \times 1{,}024\text{ MiB/GiB}}{200\text{ MB/s}} = \mathbf{327.7\text{ s}\;(\approx 5.46\text{ minutes})}$$
  - **Crucial Insight:** As long as consumer lag stays under `~5.5 minutes`, reads hit RAM (`sendfile` from page cache) at `> 1 GB/s`. Once lag exceeds `5.5 minutes`, consumers fall out of the page cache and trigger **cold disk reads**, competing with incoming writes for disk I/O!

## 5. Scaling Behaviour (1x -> 10x -> 100x)
- **1x (Baseline):** `20 MB/s` across 16 partitions; consumers stay caught up within `< 10 ms` inside OS page cache; disk read IOPS is near `0`.
- **10x (Spike):** `200 MB/s`. Producer batching (`linger.ms=5–20`, `batch.size=64KB`, `compression.type=lz4/zstd`) keeps broker CPU and network efficient. If consumers lag `> 5.5 min`, cold disk reads begin—separate SSDs or NVMe RAID + page cache headroom prevents write stalls.
- **100x (Extreme Spike):** `2 GB/s`.
  - **What saturates first:** Network NICs on brokers (remember `RF=3` triples cross-AZ replication traffic: `2 GB/s` ingress = `4 GB/s` inter-broker replication + `2 GB/s` consumer egress = `8 GB/s` total cluster NIC load!), or hot-partition leaders.
  - **How architecture adapts:** Scale out broker count + partition count (e.g., `64–128+` partitions), enable **rack-aware / follower fetching** (KIP-392) so consumers read from a local-AZ follower instead of paying cross-AZ egress, and use **Tiered Storage** (offloading older segments to S3/GCS).

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Consumer Rebalance Storm** | Lag spikes sharply; zero progress for 30–60s | Classic eager rebalance stops all consumers during autoscaling or GC pauses | Upgrade to **Kafka 4.0 / KIP-848** (or `CooperativeStickyAssignor`), tune `session.timeout.ms` |
| **Page Cache Eviction Spiral** | Producer latency jumps 10x when one consumer falls behind | Backfill/lagging consumer reads old segments from disk, polluting page cache | Isolate backfill reads, add RAM, or enable **Tiered Storage** |
| **Hot Partition Saturation** | 1 broker at 100% CPU/NIC while 9 other brokers are idle | Skewed partition key (e.g., `tenant_id="mega_corp"`) routes 80% traffic to 1 partition | Salt hot keys or use round-robin when strict ordering isn't needed ([Note 07](./07-ordering-guarantees-and-partition-keys.md)) |
| **Unclean Leader Election** | Silent data loss after double-broker failure | `unclean.leader.election.enable=true` promotes out-of-sync replica | Keep `unclean.leader.election.enable=false` and `acks=all`, `min.insync.replicas=2` |

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **Apache Kafka 4.0 (KRaft)** | Massive throughput, zero-copy page cache, no ZooKeeper, huge ecosystem | Partition count tied to max consumer parallelism; rebalancing complexity | High-throughput event backbone, CDC, stream processing |
| **Apache Pulsar** | Separates compute (brokers) from storage (BookKeeper); instant partition scaling | More moving parts (Brokers + BookKeeper + metadata store) | Multi-tenant SaaS, independent storage/compute scaling |
| **Amazon Kinesis / Managed Kafka** | Zero cluster ops | Per-shard `1 MB/s` write / `2 MB/s` read hard caps (Kinesis) | Teams preferring managed cloud primitives |

## 8. When to Use (and When NOT to Use)
- **Use Kafka** for high-throughput (`10k–10M+ msg/s`), multi-consumer, replayable event streams and ordered per-key pipelines.
- **Do NOT Use Kafka** for simple low-volume task queues (`< 500 msg/s`) needing per-message priority, arbitrary delay timers, or 1,000+ dynamic workers on a single logical queue (use SQS/RabbitMQ/Temporal instead).

## 9. Interview Questions

<details>
<summary>1. [Basic] What changed in Apache Kafka 4.0 regarding ZooKeeper, and why does it matter?</summary>

- **Concise Answer:** Kafka 4.0 completely removes ZooKeeper, replacing it with **KRaft** (Kafka Raft metadata mode) built directly into Kafka controllers.
- **Go Deeper:** Previously, metadata lived in ZooKeeper while data lived in Kafka, causing split-brain risks, slow controller failover (minutes for 100k partitions), and dual-cluster ops. KRaft stores metadata in an internal Raft-replicated log, enabling sub-second failover and millions of partitions.
- **Common Trap:** Drawing ZooKeeper in a modern 2026 Kafka architecture diagram.
</details>

<details>
<summary>2. [Intermediate] How does Kafka achieve high throughput while persisting everything to disk?</summary>

- **Concise Answer:** Sequential append-only disk writes, OS page-cache buffering (avoiding JVM heap GC), producer/broker batching with compression, and Linux `sendfile()` zero-copy transfers.
- **Go Deeper:** `sendfile()` transfers bytes from the OS page cache straight to the NIC socket buffer without copying into user-space JVM memory, cutting CPU and memory bandwidth dramatically.
- **Common Trap:** Assuming Kafka keeps all recent messages in JVM RAM—it deliberately relies on the OS kernel's page cache.
</details>

<details>
<summary>3. [Intermediate] What happens if you set `acks=1` instead of `acks=all` during a sudden broker crash?</summary>

- **Concise Answer:** With `acks=1`, the leader acknowledges the producer as soon as it writes to its own local log. If the leader crashes before followers replicate that record, the newly elected follower won't have it—causing **data loss**.
- **Go Deeper:** Production durability requires `acks=all` + `min.insync.replicas=2` + `replication.factor=3`, which guarantees every acknowledged message is on at least 2 replicas.
- **Common Trap:** Setting `acks=all` with `min.insync.replicas=1` (the default!)—if no followers are in-sync, `acks=all` silently degrades to `acks=1`!
</details>

<details>
<summary>4. [Advanced] Why does a lagging consumer hurt *other* healthy consumers or producers on the same Kafka broker?</summary>

- **Concise Answer:** Once lag exceeds the OS page cache window (e.g., `~5.5 min` at `200 MB/s` on `64 GiB` RAM), the lagging consumer forces cold disk reads, saturating disk IOPS and evicting hot pages needed by caught-up consumers.
- **Go Deeper:** Mitigation includes **Tiered Storage** (offloading old segments to S3 so backfills don't hit broker NVMe), dedicated read-replica/follower fetching, or rate-limiting backfill consumer groups.
- **Common Trap:** Treating Kafka disk I/O as isolated per consumer group.
</details>

<details>
<summary>5. [Basic] If a topic has 12 partitions and you deploy 20 consumers in the same consumer group, what happens?</summary>

- **Concise Answer:** 12 consumers each get 1 partition; the remaining 8 consumers sit completely idle as hot standbys.
- **Go Deeper:** To utilize all 20 consumers, you must either increase the topic's partition count to `>= 20` or decouple Kafka polling from parallel worker threads/queues.
- **Common Trap:** Confusing two *different* consumer groups (each gets all 12 partitions) with 20 instances in the *same* consumer group.
</details>

## 10. Further Reading
- [Apache Kafka 4.0 Documentation — KRaft & KIP-848](https://kafka.apache.org/documentation/)
- [Confluent — Zero-Copy & Page Cache Design](https://kafka.apache.org/documentation/#efficiency)

---

**Navigation:** [Prev: 03 Delivery Guarantees & Deduplication](./03-delivery-guarantees-and-deduplication.md) | [Module Index](./README.md) | [Next: 05 Backpressure & Consumer Lag](./05-backpressure-and-consumer-lag.md)
