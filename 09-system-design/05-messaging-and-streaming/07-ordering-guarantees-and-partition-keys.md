# Ordering Guarantees & Partition Keys

> Partitioned logs trade global total ordering for horizontal throughput by guaranteeing strict FIFO order only within a single partition key—making key selection the primary lever against hot-key bottlenecks.

| Metadata | Value |
| :--- | :--- |
| **Category** | Messaging & Streaming |
| **Level** | Intermediate |
| **Prerequisites** | [01. Message Queues vs. Event Logs](./01-message-queues-vs-event-logs.md), [02. Apache Kafka Architecture](./04-kafka-internals-partitions-offsets-consumer-groups.md) |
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
- **Plain-English definition:** An **ordering guarantee** defines whether consumers observe messages in the exact sequence producers emitted them. A **partition key** is a deterministic routing attribute (such as `user_id`, `order_id`, or `tenant_id`) hashed by the producer to assign all related events to the same append-only partition.
- **Why it exists:** Global total ordering across a distributed system requires a single serialized bottleneck (one leader, one queue, one consumer), capping throughput at single-node I/O and CPU limits. By relaxing global order to **per-key causal order** (`hash(key) mod P`), systems like Apache Kafka, Amazon Kinesis, and Pulsar scale horizontally across $P$ independent partitions while preserving strict order for every entity that matters (e.g., `OrderCreated` before `OrderCancelled`).

## 2. Intuition & Mental Model
- **Grocery store checkout lanes:**
  - *Global ordering* is one single checkout lane for the entire city: everyone is served in exact arrival order, but throughput is capped at one cashier.
  - *Partitioned ordering* is 32 parallel checkout lanes where each family (`partition_key = family_id`) must stay in the same lane so items are scanned in order, while different families check out concurrently.
- **Core invariants:**
  1. **Single-partition FIFO:** Within partition $p_i$, offsets $0, 1, 2, \dots$ are strictly ordered and consumed sequentially by at most one consumer per consumer group.
  2. **Cross-partition independence:** No ordering guarantee exists between $p_i$ and $p_j$ ($i \ne j$).
  3. **Parallelism ceiling:** Maximum active consumer parallelism in a group equals the partition count $P$. Adding a $(P+1)$-th consumer leaves it idle.

## 3. How It Works Inside
Producers compute `partition = murmur2(key) % P` (default in Kafka) and send batches to that partition's leader broker. To prevent out-of-order writes on network retries, producers enable idempotent/in-flight ordering (`enable.idempotence=true`, `max.in.flight.requests.per.connection <= 5` in Kafka), which assigns monotonic sequence numbers per `(producer_id, partition)`.

```mermaid
flowchart LR
    P1["Producer (order_id=42)"] -->|hash mod P| P0["Partition 0 (FIFO)"]
    P2["Producer (order_id=99)"] -->|hash mod P| P1_p["Partition 1 (FIFO)"]
    P3["Producer (hot tenant)"] -->|hash mod P| P2_p["Partition 2 (Hot!)"]
    P0 --> C0["Consumer A"]
    P1_p --> C1["Consumer B"]
    P2_p --> C2["Consumer C (Saturated)"]
```
*Legend: Producers route events deterministically by key hash; each partition maps to at most one consumer in a group, so a hot key saturates a single consumer (`C2`) while others stay idle.*

### Handling Partition Count Changes & Rebalances
- **Partition expansion trap:** Increasing $P$ from $32 \to 64$ changes `hash(key) % P`. Existing keys route to new partitions while older events for the same key remain in old partitions—temporarily breaking per-key ordering until old offsets drain.
- **Rebalance pauses:** Under eager rebalancing, all consumers stop reading during partition reassignment. Modern Kafka 4.0 uses **KIP-848** (next-gen consumer group protocol) and cooperative sticky assignment to minimize stop-the-world pauses.

## 4. Worked Math / Estimation / Simulation
**Scenario (simulation, illustrative):** A topic has $P = 32$ partitions. Each single-partition consumer processes $5{,}000\text{ msg/s}$ (cluster ceiling $= 32 \times 5{,}000 = 160{,}000\text{ msg/s}$). Suppose one enterprise tenant generates **30%** of total traffic (a hot key) while the remaining **70%** is uniformly distributed across the other $31$ partitions.

- **Formula:**
  $$\text{Hot Partition Rate} = 0.30 \times R + \frac{0.70 \times R}{P - 1}$$
  $$\text{Salted Key Rate }(k=8) = \frac{0.30 \times R}{8} + \frac{0.70 \times R}{P}$$

| Load Multiplier | Total Rate ($R$) | Uniform / Partition | Hot Key (1 Partition) | Hot Partition Lag Growth | Salted Key ($k=8$ Partitions) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1x (Baseline)** | $30{,}000\text{ msg/s}$ | $938\text{ msg/s}$ | $9{,}677\text{ msg/s}$ | $+4{,}677\text{ msg/s}$ | $1{,}781\text{ msg/s}$ (OK) |
| **10x (Spike)** | $300{,}000\text{ msg/s}$ | $9{,}375\text{ msg/s}$ | $96{,}774\text{ msg/s}$ | $+91{,}774\text{ msg/s}$ | $17{,}812\text{ msg/s}$ (Needs $>3.6\times$ P) |
| **100x (Extreme)** | $3{,}000{,}000\text{ msg/s}$ | $93{,}750\text{ msg/s}$ | $967{,}742\text{ msg/s}$ | $+962{,}742\text{ msg/s}$ | $178{,}125\text{ msg/s}$ |

*Key takeaway:* Even at **1x** baseline where the cluster is at only $18.75\%$ average utilization ($30\text{k}/160\text{k}$), a single 30% hot key pushes its partition to $193\%$ capacity, growing consumer lag by $4{,}677\text{ msg/s}$. Salting the hot key across $k=8$ sub-keys drops per-partition load by $5.4\times$ back into safe territory.

## 5. Scaling Behaviour (1x -> 10x -> 100x)
- **1x ($30{,}000\text{ msg/s}$):** $P=32$ partitions handle uniform load with $<20\%$ utilization. Hot keys (celebrity users, bulk imports) are the #1 failure mode.
- **10x ($300{,}000\text{ msg/s}$):** Uniform load ($9{,}375\text{ msg/s/partition}$) exceeds single-consumer CPU ($5{,}000\text{ msg/s}$). You must scale partitions ($P \ge 128$) *and* decouple I/O from ordering using **virtual/key-level concurrency** inside each consumer (an in-memory actor/worker per key, committing offsets only up to the lowest contiguous completed offset).
- **100x ($3{,}000{,}000\text{ msg/s}$):** Single-topic partition counts above a few thousand strain broker metadata, leader elections, and file descriptors (even with Kafka 4.0 KRaft). Architecture adapts via **multi-cluster sharding** (regional or tenant-tiered clusters), **dedicated hot-tenant topics**, and **batch/vectorized consumers** that process micro-batches per key.

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Hot Partition Key** | 1 partition lag spikes while 31 others have 0 lag | Zipfian skew (celebrity user, `null` key defaulting to sticky partition, or giant tenant) | Key salting (`key#0..k-1`), isolated VIP topic, or dynamic key-level worker pools |
| **Producer Retry Reordering** | `OrderShipped` arrives before `OrderCreated` | `max.in.flight.requests > 1` without idempotence; Batch 1 fails, Batch 2 succeeds, Batch 1 retries | Enable `enable.idempotence=true` (Kafka) or FIFO deduplication IDs (SQS FIFO) |
| **Consumer Rebalance Storm** | Periodic 30–60s throughput drops to zero | Slow message processing exceeds `max.poll.interval.ms`, triggering group eviction | Decouple poll loop from heavy work, tune `max.poll.records`, use KIP-848 / cooperative sticky |
| **Partition Expansion Skew** | Brief out-of-order state mutations after `alter --partitions` | `hash(key) % P_new != hash(key) % P_old` | Drain topic first, or use two-phase migration / versioned topic (`events-v2`) |
| **Head-of-Line Blocking** | Healthy users' events stall behind 1 failing key | Consumer retries one poison-pill message indefinitely on the partition thread | Route failing key to a DLQ or per-key retry topic (see [06. DLQs & Poison Pills](./06-dead-letter-queues-and-poison-pills.md)) |

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **Single-Key Partitioning (`hash(key) % P`)** | Strict per-entity FIFO; simple consumer logic | Vulnerable to hot keys; parallelism capped at $P$ | Standard stateful workflows (`order_id`, `account_id`) |
| **Salted Keys (`key#0..k-1`)** | Breaks hot-key bottlenecks across $k$ partitions | Loses strict ordering across salts (requires downstream merge/version check) | High-volume telemetry, metrics, or idempotent last-write-wins |
| **In-Consumer Key-Level Concurrency** | Scales beyond $P$ without changing topic partitions | Complex offset tracking (watermark of completed offsets) | Slow downstream I/O (DB/HTTP calls) per message |
| **Keyless / Round-Robin / Sticky Batch** | Maximum throughput, zero skew | Zero ordering guarantees | Stateless logs, analytics clickstreams, notifications |

## 8. When to Use (and When NOT to Use)
- **Use strict partition keys when:** State transitions depend on sequence (financial ledgers, order state machines, CDC row streams) and events carry an entity ID with natural cardinality $\gg P$.
- **Do NOT use strict partition keys when:** Events are commutative or idempotent with timestamps (e.g., `SET status = X WHERE ts > last_ts`), or when a single key can exceed 1 partition's throughput—use keyless routing or salted keys instead.

## 9. Interview Questions

<details>
<summary>1. [Basic] Why can't we just add more consumers to speed up a lagging Kafka consumer group?</summary>

- **Concise Answer:** A partition can be assigned to at most one consumer within a consumer group to preserve FIFO ordering. If a topic has 32 partitions and you launch 64 consumers, 32 consumers will sit idle.
- **Go Deeper:** To scale beyond $P$ consumers, you must either increase $P$ (noting the temporary key-routing shift) or decouple polling from processing by dispatching messages to an internal worker pool keyed by `partition_key` and tracking the lowest contiguous completed offset per partition.
- **Common Trap:** Assuming horizontal pod autoscaling (HPA) on consumer CPU automatically scales Kafka throughput when `replicas > partitions`.
</details>

<details>
<summary>2. [Intermediate] How do you handle a celebrity user who generates 40% of all events on a partitioned topic?</summary>

- **Concise Answer:** Use **key salting** (append a random or hashed suffix `user_id#0..k-1`) or route VIP/hot tenants to a dedicated topic with higher partition count and isolated consumers.
- **Go Deeper:** If strict ordering is still required for the salted key, embed a monotonic producer sequence number or timestamp in each event and perform a lightweight re-sequencer or `WHERE version > current_version` check at the sink.
- **Common Trap:** Increasing the global partition count $P$ from 32 to 256—that does *not* help a single hot key, because `hash(hot_key) % 256` still maps to exactly one partition!
</details>

<details>
<summary>3. [Intermediate] How does Kafka prevent out-of-order messages when a producer retries a failed batch?</summary>

- **Concise Answer:** Enabling `enable.idempotence=true` attaches a `ProducerID` and per-partition monotonic sequence number to every batch. The broker rejects out-of-sequence batches until earlier ones succeed.
- **Go Deeper:** In Kafka, `max.in.flight.requests.per.connection` can be up to `5` while still preserving strict per-partition ordering when idempotence is enabled. Without idempotence, `max.in.flight > 1` risks Batch 2 landing before a retried Batch 1.
- **Common Trap:** Assuming `acks=all` alone guarantees ordering; `acks=all` guarantees durability, not retry ordering.
</details>

<details>
<summary>4. [Advanced] What happens to ordering if you increase a topic's partition count from 16 to 32 in production?</summary>

- **Concise Answer:** `hash(key) % 32` routes keys to different partitions than `hash(key) % 16`, so new events for a key may be consumed *before* older unconsumed events for the same key in the original partition.
- **Go Deeper:** Safe migration patterns include: (1) creating a new topic `topic-v2` with 32 partitions, switching producers, and draining `topic-v1` first; or (2) using a custom partitioner only after consumer lag reaches zero during a maintenance window.
- **Common Trap:** Treating `kafka-topics --alter --partitions` as a zero-side-effect operation for stateful, order-sensitive consumers.
</details>

<details>
<summary>5. [Advanced] How do you achieve >10x consumer parallelism without increasing topic partitions?</summary>

- **Concise Answer:** Implement **key-sharded in-memory worker pools** inside each consumer instance (similar to Confluent's Parallel Consumer).
- **Go Deeper:** The poll thread reads batches into memory, hashes `key` to $W$ local worker queues (preserving per-key FIFO), and tracks completed offsets in a bitset/interval tree. It commits only the highest *contiguous* offset (or uses per-record acking in brokers like Pulsar Key_Shared).
- **Common Trap:** Committing the highest completed offset regardless of gaps—if offset 105 finishes before offset 102 and the pod crashes, offset 102 is silently lost!
</details>

<details>
<summary>6. [Scenario] During a 10x flash sale, an external payment API slows down from 20ms to 2,000ms, causing partition lag to explode. How does ordering interact with this?</summary>

- **Concise Answer:** Because a single partition processes messages sequentially (or with bounded in-flight work), one slow external call blocks every subsequent key mapped to that same partition (**head-of-line blocking**).
- **Go Deeper:** Separate fast local state updates from slow external calls, enforce strict timeouts + circuit breakers, and use per-key async execution or a non-blocking retry topic so one failing/slow key does not stall 10,000 other keys on the same partition.
- **Common Trap:** Increasing consumer `request.timeout.ms` to 30 seconds, which triggers `max.poll.interval.ms` timeouts and causes a cluster-wide rebalance storm.
</details>

## 10. Further Reading
- [Apache Kafka Documentation — Producers & Partitioning (Kafka 4.0 / KRaft)](https://kafka.apache.org/documentation/)
- [KIP-848: The Next Generation of the Consumer Rebalance Protocol](https://cwiki.apache.org/confluence/display/KAFKA/KIP-848%3A+The+Next+Generation+of+the+Consumer+Rebalance+Protocol)
- [Amazon SQS FIFO Queues & Message Group IDs](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/FIFO-queues.html)

---

**Navigation:** [Prev: 06. Dead-Letter Queues & Poison Pills](./06-dead-letter-queues-and-poison-pills.md) | [Module Index](./README.md) | [Next: 08. Stream Processing: Windows & Watermarks](./08-stream-processing-windows-watermarks.md)
