# Document Databases

> Document databases store self-describing JSON/BSON records together so an entire aggregate—like a user profile, product catalog entry, or order—can be read or updated in a single disk seek without multi-table joins.

| Metadata | Value |
| :--- | :--- |
| **Category** | Storage |
| **Level** | Intermediate |
| **Prerequisites** | [Relational Databases](./00-relational-databases-and-when-they-win.md), [MongoDB & Node.js Integration](../../03-backend/nodejs/README.md) |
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
- **Plain-English Definition:** A document database (e.g., MongoDB, Couchbase, Amazon DocumentDB) stores data as nested JSON/BSON documents grouped into collections, allowing each document to have its own shape while still supporting secondary indexes on nested fields.
- **Formal Precision:** Built around **aggregate-oriented data modeling**, a document store trades normalized relational tables and arbitrary cross-entity `JOIN`s for **data locality** (one document = one logical object) and **horizontal range/hash sharding**.
- **Why It Exists:** Object-relational impedance mismatch—assembling a single product page from 8 normalized SQL tables requires 8 index lookups or joins. Storing the product + specs + variants as one document turns 8 reads into 1.

---

## 2. Intuition & Mental Model
Think of a **physical manila folder** in a filing cabinet versus a **normalized spreadsheet**:
- In a normalized RDBMS, an order's header, line items, shipping address, and payment metadata live in four separate binders linked by IDs.
- In a document DB, they all sit inside **one manila folder** (the `order` document). Grabbing the folder gives you everything at once—and replacing a single field inside it is atomic at the document level.
- **The Catch:** If you put a shared entity (like `user_name`) inside 10,000 order folders, renaming that user requires updating 10,000 folders (denormalization fan-out).

---

## 3. How It Works Inside

```mermaid
flowchart LR
    App[App Service] --> Router[mongos Query Router]
    Router --> Cfg[(Config Server Replica Set)]
    Router --> S1[(Shard 1: Primary + Replicas)]
    Router --> S2[(Shard 2: Primary + Replicas)]
    S1 --> WT1[(WiredTiger Cache + Journal)]
    S2 --> WT2[(WiredTiger Cache + Journal)]
```

*Legend:* `mongos` = stateless query router; `Config Server` = stores chunk-to-shard metadata; `WiredTiger` = B-tree/LSM storage engine with Snappy/Zstd compression and WAL journal.

1. **Storage Engine (WiredTiger in MongoDB):** Encodes JSON into binary **BSON** (typed fields + length prefixes for fast field skipping), compresses blocks with Snappy/Zstd on disk, and keeps uncompressed hot pages + indexes in the **WiredTiger RAM cache** (typically 50% of host RAM).
2. **Replication (Replica Set):** One Primary receives writes, records them in an idempotent **oplog**, and Secondaries tail the oplog asynchronously. Majority write concern (`w: "majority"`) waits for quorum ack before returning.
3. **Sharding:** Collections are split into **chunks** (e.g., 64–128 MB) by a **shard key** (hashed or ranged). `mongos` routes targeted queries (containing the shard key) to 1 shard, and scatter-gathers untargeted queries across all shards.

---

## 4. Worked Math / Estimation / Simulation
Consider a **50 million** user profile / catalog collection:
- **Raw Dataset & Index Footprint:** Suppose each BSON document averages `4 KB` and secondary indexes add `1 KB` per document (`5 KB` total):
  $$\text{Total Footprint} = 50{,}000{,}000 \times 5\text{ KB} = 238.4\text{ GB}$$
  (Disk compression via Zstd/Snappy typically shrinks the `4 KB` data portion by ~2–3x on disk, while RAM holds uncompressed active pages.)
- **WiredTiger RAM Working Set:** If `20%` of documents and indexes are actively hot:
  $$\text{Hot Working Set} = 238.4\text{ GB} \times 0.20 = 47.7\text{ GB RAM}$$
  Provisioning `~128 GB` RAM (giving WiredTiger ~`64 GB` cache) keeps the working set memory-resident (`~100 ns` access vs `~100 us` NVMe read).
- **Document Size Limit:** MongoDB caps a single document at `16 MB`. Unbounded embedded arrays (e.g., storing all user activity logs inside the user doc) cause repeated document relocation and oplog bloat.

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)

| Scale | Architecture | Schema & Query Strategy | What Saturates First |
| :--- | :--- | :--- | :--- |
| **1x (Baseline)** | 3-node Replica Set (Primary + 2 Secondaries) | Embed 1:few subdocuments; index hot query predicates | Unindexed collection scans, WiredTiger cache eviction |
| **10x** | Larger RAM instances + read preference on Secondaries (for non-critical reads) | Move unbounded arrays to separate collection (bucket/outlier pattern) | Primary write lock / oplog replication bandwidth, WiredTiger eviction threads |
| **100x** | Sharded Cluster (`mongos` + Config RS + `N` Shards) | Choose high-cardinality **compound shard key**; avoid scatter-gather | Hot shard (monotonic shard key), chunk balancer I/O during spikes, cross-shard transactions |

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Scatter-Gather Storm** | P99 latency jumps 10x; all shards hit 100% CPU | Query omits shard key under 10x–100x traffic | Require shard key on hot paths; add covering indexes; shed unindexed queries |
| **Hot Shard (Monotonic Key)** | 1 shard at 100% CPU/disk, 15 shards idle | Sharding on `created_at` or auto-increment ID sends all writes to last chunk | Use **hashed shard key** or compound `{tenant_id, timestamp}` |
| **Cache Eviction Stall** | Sudden multi-second write/read stalls | Working set exceeds WiredTiger cache (>80% dirty pages) | Size RAM for working set + indexes; cap unbounded arrays; rate-limit bulk backfills |
| **Primary Failover Window** | 5–12 seconds of write errors during election | Primary crash or network partition triggers Raft-like election | Use retryable writes (`retryWrites=true`), exponential backoff + jitter in clients |

---

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **Document DB (MongoDB)** | Aggregate locality, flexible schema, built-in horizontal sharding | Weak multi-doc join performance, RAM-hungry indexes, 16 MB doc cap | Product catalogs, user profiles, CMS, heterogeneous event payloads |
| **PostgreSQL + `JSONB`** | Full ACID + SQL joins alongside indexed `JSONB` | Harder horizontal sharding; `JSONB` updates rewrite entire value | Mostly relational data with a few flexible metadata columns |
| **Wide-Column (Cassandra)** | Higher sustained write throughput, linear leaderless scale | Rigid query-first schema, no rich secondary indexes/aggregations | Massive append-heavy time-series/messaging at `>100k` writes/s |

---

## 8. When to Use (and When NOT to Use)
- **Use a Document DB when:** Data naturally maps to self-contained trees/aggregates, schemas evolve rapidly per record type, and 95% of reads fetch or update a single document by ID or indexed attribute.
- **Do NOT use a Document DB when:** You have dense many-to-many relationships requiring multi-hop joins (use RDBMS or Graph DB), require complex multi-table ACID accounting ledgers (use RDBMS), or need ultra-high-throughput raw KV lookups without secondary indexes (use Key-Value store).

---

## 9. Interview Questions

<details>
<summary>1. [Basic] When should you embed a subdocument vs reference another collection?</summary>

- **Concise Answer:** Embed when the relationship is 1:1 or 1:few, read together, and bounded in size. Reference when the child list is unbounded (e.g., comments on a viral post) or shared across many parents.
- **Go Deeper:** Embedding avoids joins and gives single-document atomicity, but exceeding the `16 MB` limit or updating a large array frequently causes heavy oplog and disk rewrite amplification.
- **Common Trap:** Embedding an unbounded `followers[]` or `logs[]` array inside a `User` document—it works at 1x and explodes at 100x.
</details>

<details>
<summary>2. [Intermediate] Why is choosing a timestamp as a shard key dangerous under high write load?</summary>

- **Concise Answer:** A monotonically increasing timestamp routes 100% of new writes to the single "highest" chunk on one shard, creating a hot spot while all other shards sit idle.
- **Go Deeper:** Even if the balancer splits chunks, it cannot move hot chunks fast enough during a write spike, and moving chunks consumes extra disk/network I/O.
- **Common Trap:** Fixing it with a purely random/hashed key when your main queries are range scans by time—prefer a compound key like `{tenant_id, created_at}` or `{bucket_hash, created_at}`.
</details>

<details>
<summary>3. [Intermediate] How does WiredTiger behave when the working set no longer fits in RAM?</summary>

- **Concise Answer:** Read latency jumps from microseconds (RAM) to hundreds of microseconds/milliseconds (NVMe), and background eviction threads compete with foreground queries for CPU and IOPS.
- **Go Deeper:** If dirty pages exceed WiredTiger's `eviction_dirty_trigger` (typically 20%), application threads themselves are forced to perform page eviction synchronously, causing sharp tail-latency spikes.
- **Common Trap:** Measuring only disk size and forgetting that indexes must stay in RAM for fast lookups.
</details>

<details>
<summary>4. [Advanced] What is the "Outlier Pattern" in document modeling?</summary>

- **Concise Answer:** Store normal-sized arrays (e.g., up to 100 items) embedded in the main document, and spill overflow items for viral/celebrity records into linked overflow documents (`has_overflow: true`).
- **Go Deeper:** This preserves 1-read locality for 99.9% of users while preventing the 0.1% power users from breaking document size limits or blowing up cache pages.
- **Common Trap:** Designing the entire schema around the 0.1% outlier and forcing extra round trips on 99.9% of normal requests.
</details>

<details>
<summary>5. [Advanced] Why are multi-document ACID transactions in a sharded document DB discouraged on hot paths?</summary>

- **Concise Answer:** Cross-shard transactions require Two-Phase Commit (2PC) across shards, holding locks over network RTTs and multiplying tail latency and deadlock/abort rates under contention.
- **Go Deeper:** Designing aggregates so mutations stay within a single document (atomic without 2PC) or a single shard keeps throughput linear.
- **Common Trap:** Treating MongoDB multi-document transactions as identical in cost to single-node PostgreSQL transactions.
</details>

---

## 10. Further Reading
- [MongoDB Architecture & Sharding Docs](https://www.mongodb.com/docs/manual/sharding/)
- [WiredTiger Storage Engine Architecture](https://source.wiredtiger.com/)

---

**Navigation:** [Prev: 00 Relational Databases](./00-relational-databases-and-when-they-win.md) | [Module Index](./README.md) | [Next: 02 Key-Value Stores](./02-key-value-stores.md)
