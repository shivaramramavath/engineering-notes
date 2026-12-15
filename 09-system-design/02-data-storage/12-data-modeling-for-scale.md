# Data Modeling for Scale

> Designing schemas for high-throughput distributed systems using access-pattern-first modeling, intentional denormalization, wide-row partitioning, and time-bucketed keys to prevent hot shards and unbounded partitions.

| Metadata | Value |
| :--- | :--- |
| **Category** | Storage |
| **Level** | Intermediate |
| **Prerequisites** | [Choosing a Database](./11-choosing-a-database.md) |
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
- **Plain-English Definition:**
  - **Relational Modeling (3NF):** Models entities and relationships first (*"What is the data?"*), then relies on `JOIN`s and secondary indexes to answer arbitrary queries.
  - **Access-Pattern-First Modeling:** Models queries first (*"How is the data read and written?"*), pre-joining and duplicating (**denormalizing**) data into **wide rows** or **single-table designs** so every critical read hits **exactly one partition** in `O(1)` network hops.
- **Why It Exists:** Distributed `JOIN`s across network shards require scatter-gather RPCs, amplify tail latency, and collapse under 10x–100x load. Pre-shaping data around the primary read path eliminates cross-node joins.

---

## 2. Intuition & Mental Model
Think of a **normalized library** vs. an **emergency-room crash cart**:
- **Normalized (3NF):** Bandages are in Room A, syringes in Room B, patient charts in Room C. Zero duplication, easy to update inventory, but assembling a kit takes 3 trips.
- **Denormalized / Wide Row:** Every crash cart already packs bandages, syringes, and meds together for one specific emergency. Updating the bandage brand means updating 20 carts (higher write cost), but during a code-blue spike, the doctor grabs **one drawer** in milliseconds.

> **Core Invariant:** At scale, you trade **storage space and write-time fan-out** (denormalization) for **single-partition, zero-join read latency**.

---

## 3. How It Works Inside

```mermaid
flowchart LR
    PK["Partition Key: (channel_id, day_bucket)"] -->|"Consistent Hash -> Node 3"| P["Single Storage Partition"]
    P --> C1["Clustering Key: msg_id (DESC)"]
    C1 --> R1["Row 1: 15:04:02 | Alice | 'Hello'"]
    C1 --> R2["Row 2: 15:03:59 | Bob | 'Hi!'"]
    C1 --> R3["Row 3: 15:03:10 | Alice | 'Ping'"]
```
*Legend: Wide-row data model (e.g., Cassandra/ScyllaDB/DynamoDB) where `(channel_id, day_bucket)` routes to one node and `msg_id DESC` keeps recent messages physically contiguous on disk.*

### Core Modeling Patterns
1. **Access-Pattern-First Workflow (DynamoDB / Wide-Column):**
   - List all read/write queries upfront (e.g., `Q1: Get last 50 messages in channel`, `Q2: Get user's channels`).
   - Design one **Partition Key (PK)** (determines *which node/shard* owns the row) and **Clustering / Sort Key (SK)** (determines *physical sort order* within the partition).
   - **Rule of thumb:** One query = one partition read (`WHERE PK = ? AND SK > ? LIMIT 50`).
2. **Time-Bucketing to Bound Partition Size:**
   - Using `PK = device_id` alone creates an **unbounded partition** that grows forever until it hits DynamoDB's `10 GB` item-collection limit or Cassandra's `~100 MB` compaction sweet spot.
   - Fix: Compound the PK with a time bucket: `PK = (device_id, 2026-12-15)` or `(channel_id, month_bucket)`.
3. **Write Sharding (Key Salting) for Hot Keys:**
   - If one celebrity (`user_id = 42`) or breaking-news channel gets 100k writes/sec, a single partition melts.
   - Fix: Append a deterministic or random shard suffix: `PK = (channel_id, bucket, shard_0..9)`. Writes spread across 10 nodes; reads scatter-gather across 10 partitions and merge in memory.
4. **Intentional Denormalization & Consistency:**
   - Duplicate `author_name` and `author_avatar` onto each `post` or `comment` row so rendering a feed requires 0 `JOIN`s.
   - Handle rare profile updates asynchronously via **eventual consistency** (background fan-out) or accept immutable snapshots (e.g., invoice `shipping_address` at checkout time).

---

## 4. Worked Math / Estimation / Simulation

### Sizing a Wide-Row Partition (IoT Telemetry)
Assumptions:
- `100,000` IoT devices, each sending `1` reading/minute (`200 B` per reading).
- Baseline write rate: `100,000 / 60 = 1,666.7 writes/s`.
- **10x spike:** `16,667 writes/s`; **100x spike:** `166,667 writes/s`.

Partition size per device under different time buckets:
- **Daily bucket `(device_id, YYYY-MM-DD)`:**
  - Rows/partition: `1,440` rows/day.
  - Size/partition: `1,440 * 200 B = 288,000 B` (`281.2 KiB`). Very small—ideal if retention is short, or slightly under-packed.
- **Monthly bucket `(device_id, YYYY-MM)`:**
  - Rows/partition: `30 * 1,440 = 43,200` rows/month.
  - Size/partition: `43,200 * 200 B = 8.64 MB`. **Sweet spot** (`1–50 MB` per partition, fast sequential range scan, bounded compaction).
- **Yearly / Unbounded bucket `(device_id, YYYY)`:**
  - Rows/partition: `365 * 1,440 = 525,600` rows/year.
  - Size/partition: `105.12 MB` (and `> 1 GB` after 10 years, or `> 10 GB` if devices send every 5 seconds!). **Risk:** Slow compactions, tombstones, and OOMs during repair.

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)
- **1x (Normal):** Partitions stay under `50 MB`; single-partition reads take `< 5 ms`; denormalized async updates lag `< 1 s`.
- **10x (Traffic Spike):**
  - A viral user/channel hits a single partition key $\rightarrow$ one shard's CPU/NVMe saturates.
  - **Adaptation:** Enable **write-sharding** (`key#0..9`) on known hot entities and **read-through caching** (Redis) in front of hot partitions.
- **100x (Global Live Event / Thundering Herd):**
  - Fan-out-on-write for denormalized feeds (e.g., celebrity with 50M followers posts) triggers 50M writes in seconds, overwhelming queues.
  - **Adaptation:** Switch to **hybrid fan-out**—fan-out-on-write for normal users (`< 10k` followers), and **fan-out-on-read** (pull from celebrity's cached timeline) for mega-accounts.

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Unbounded partition ("Giant Row")** | Node OOMs during compaction; p99 read spikes to seconds | Partition key lacks a time bucket (`PK = user_id` forever) | Add time bucket `PK = (user_id, YYYY-MM)` and TTL |
| **Hot-partition meltdown** | 1 node at 100% CPU, 99 other nodes idle; cascading timeouts | Viral item/celebrity hashes to one shard | Salt/shard hot keys (`key#0..N`) + cache hot reads in Redis |
| **Tombstone storm (wide-row deletes)** | Range scans slow down 100x even though table looks empty | Deleting individual cells in LSM wide-rows leaves tombstones that must be scanned | Use **partition-level TTL / `DROP PARTITION`** instead of row-by-row `DELETE` |
| **Stale denormalized data** | User renames profile, old name persists on comments | Async fan-out job failed or dropped events | Use durable CDC/outbox + idempotent consumers; or only denormalize immutable/low-churn fields |

---

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **Normalized (3NF SQL)** | Zero duplication, strong integrity, flexible ad-hoc queries | Needs `JOIN`s; harder to shard across nodes | Complex relational domains, moderate scale, evolving queries |
| **Denormalized Wide-Row (NoSQL)** | `O(1)` single-partition reads, linear horizontal write scale | Rigid access patterns; duplicate writes; eventual consistency | Chat history, feeds, IoT time-series, high-write KV |
| **Hybrid (Normalized SoT + Materialized Views)** | SQL source of truth + fast pre-joined read models | Extra pipeline complexity (CDC/Kafka) | E-commerce, SaaS apps needing both ACID and fast feeds |

---

## 8. When to Use (and When NOT to Use)
- **Use access-pattern-first / wide-row modeling when:**
  - Read/write patterns are well-known and stable (timelines, messages, telemetry, order history by user).
  - You are scaling beyond a single primary node and must avoid cross-shard `JOIN`s.
- **Do NOT use when:**
  - Product requirements change weekly and analysts/engineers need arbitrary ad-hoc queries (use normalized SQL + OLAP).

---

## 9. Interview Questions

<details>
<summary>1. [Basic] What is denormalization, and why do we intentionally duplicate data in large-scale systems?</summary>

- **Concise Answer:** Denormalization stores pre-joined or duplicated fields (e.g., `author_name` inside a `comment` row) so reads avoid expensive `JOIN`s across tables or network shards.
- **Go Deeper:** In distributed databases, a `JOIN` across two sharded tables requires multiple network round-trips. Denormalization trades extra disk space and slightly more complex writes for predictable `< 5 ms` single-partition reads.
- **Common Trap:** Denormalizing *everything* in a small PostgreSQL app before `JOIN`s are actually a bottleneck—creating update anomalies for zero real gain.
</details>

<details>
<summary>2. [Intermediate] How do you model a Discord/Slack-style chat message table in Cassandra or DynamoDB?</summary>

- **Concise Answer:** Use `PK = (channel_id, month_bucket)` and `SK = message_id DESC` (using a time-ordered ID like Snowflake or UUIDv7).
- **Go Deeper:** `channel_id` + `month_bucket` bounds partition size while keeping all recent messages in one partition; `message_id DESC` lets `"get last 50 messages"` read 50 contiguous rows sequentially from disk.
- **Common Trap:** Using `PK = channel_id` without a time bucket—an active channel with millions of messages becomes an unbounded giant partition.
</details>

<details>
<summary>3. [Intermediate] Why is deleting rows in a wide-row LSM database (like Cassandra) dangerous for read performance?</summary>

- **Concise Answer:** LSM-trees don't delete in place; they write **tombstone** markers. Range scans must still read and skip over thousands of tombstones, causing read latency spikes and OOMs.
- **Go Deeper:** Model time-expiring data with **time-bucketed partitions** and **Time Window Compaction Strategy (TWCS)** so entire expired SSTables/partitions are dropped cleanly without scanning tombstones.
- **Common Trap:** Using wide-row tables as a FIFO job queue (`INSERT` then `DELETE` constantly)—queues belong in Kafka/SQS, not wide-row LSMs.
</details>

<details>
<summary>4. [Advanced] You have a hot-key problem where 50% of writes hit a single partition key (`live_event_123`). How do you fix it in the data model?</summary>

- **Concise Answer:** Apply **write sharding (key salting)**: append a suffix `#0`..`#N` (e.g., `live_event_123#7`) to spread writes across `N` partitions.
- **Go Deeper:** For reads, either scatter-gather all `N` shards and merge in the app layer, or run a periodic aggregator that rolls the `N` shards into a single cached summary.
- **Common Trap:** Picking `N` too large (e.g., `N = 1000`), which forces every read to fan out to 1,000 partitions! Keep `N` adaptive (e.g., `10–20` for hot keys only).
</details>

<details>
<summary>5. [Advanced] During a 100x spike, a celebrity with 30M followers posts an update. Your denormalized `user_feed` table collapses under 30M writes. How do you redesign the data model?</summary>

- **Concise Answer:** Switch to **hybrid fan-out**: keep fan-out-on-write (denormalized `user_feed` rows) for regular users, and use **fan-out-on-read** for celebrities (store their posts once in `celebrity_posts` and merge at read time from Redis).
- **Go Deeper:** You can also dynamically classify users as "celebrities" when follower count exceeds a threshold (e.g., `10,000`).
- **Common Trap:** Trying to solve 30M synchronous fan-out writes just by adding more DB nodes—it's cheaper and faster to merge 5–10 celebrity timelines at read time.
</details>

---

## 10. Further Reading
- [AWS DynamoDB Single-Table Design Guide](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-general-nosql-design.html)
- [ScyllaDB Data Modeling Best Practices](https://university.scylladb.com/courses/data-modeling/)

---

**Navigation:** [Prev: Choosing a Database](./11-choosing-a-database.md) | [Module Index](./README.md) | [Next: Indexing Strategies](./13-indexing-strategies.md)
