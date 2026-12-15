# Sharding & Partitioning Patterns (System Design Pattern)

> Breaking past single-node write and storage ceilings by splitting data horizontally across independent shards—and surviving Zipfian hot shards and live resharding.

| Metadata | Value |
| :--- | :--- |
| **Category** | Scalability / Data Storage |
| **Level** | Advanced |
| **Prerequisites** | [03 Read/Write Splitting & CQRS](./03-read-write-splitting-and-cqrs.md), [02-data-storage](../02-data-storage/README.md) |
| **Time to Read** | 25–30 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [The Problem](#1-the-problem)
2. [Forces & Constraints](#2-forces--constraints)
3. [The Pattern & Diagram](#3-the-pattern--diagram)
4. [Step-by-Step Flow](#4-step-by-step-flow)
5. [Worked Simulation / Numbers & Behaviour Under Traffic Spikes](#5-worked-simulation--numbers--behaviour-under-traffic-spikes)
6. [Where It Breaks](#6-where-it-breaks)
7. [Variants & Combining with Other Patterns](#7-variants--combining-with-other-patterns)
8. [Real-World Examples (DOCUMENTED / INFERRED)](#8-real-world-examples-documented--inferred)
9. [Interview Questions](#9-interview-questions)
10. [Further Reading](#10-further-reading)

---

## 1. The Problem
Vertical scaling and read replicas hit a hard wall when **write throughput**, **dataset size**, or **index working set** exceeds what a single primary database node can handle. Even with 20 read replicas, every replica must apply 100% of writes. To scale writes and storage 10x–100x, you must split the dataset into disjoint subsets (**shards / partitions**) hosted on independent primary nodes.

## 2. Forces & Constraints
- **Shard Key Selection:** Every query that includes the shard key routes to 1 shard ($O(1)$). Queries *without* the shard key trigger a **scatter-gather** across all $N$ shards.
- **Hot Shards (Skew):** Real-world traffic is Zipfian (celebrities, viral posts, whale tenants). Uniform key distribution does *not* guarantee uniform load.
- **Cross-Shard Operations:** Distributed joins and ACID transactions across shards require 2PC/Saga coordination and destroy latency under load.
- **Resharding:** Adding shards from $N \to 2N$ must move data online without downtime or massive key remapping.

## 3. The Pattern & Diagram

```mermaid
flowchart LR
    App[App / Query Router<br/>e.g. Vitess VTGate] -->|Hash or Range Lookup| Map[Shard Map / Ring]
    Map -->|Key A..F / Hash 0..3| S1[(Shard 1 Primary + Replicas)]
    Map -->|Key G..M / Hash 4..7| S2[(Shard 2 Primary + Replicas)]
    Map -->|Key N..Z / Hash 8..15| S3[(Shard N Primary + Replicas)]
    S1 -.->|Cross-Shard Join = Avoid| S2
```
*Legend: A stateless routing layer inspects the shard key and forwards the query directly to the owning shard; cross-shard operations must be avoided or handled asynchronously.*

## 4. Step-by-Step Flow
1. **Pick a Shard Key:** High cardinality, present in 95%+ of hot-path queries, and aligned with transaction boundaries (e.g., `tenant_id`, `user_id`, `order_id`).
2. **Choose Partitioning Strategy:**
   - **Hash / Consistent Hashing:** `hash(key) % N` (or virtual nodes on a hash ring). Spreads writes evenly, prevents sequential hotspots, but breaks range scans.
   - **Range Partitioning:** Contiguous key ranges (`user_id 1M–2M` on Shard 1). Enables fast range scans, but sequential keys (`auto_increment`, timestamps) create a write hotspot on the newest shard.
   - **Directory / Lookup Sharding:** Explicit `key -> shard_id` lookup table (cached in Redis/router). Maximum flexibility for moving whale tenants, at the cost of a lookup dependency.
3. **Route & Execute:** Router resolves `shard_id` in memory (cached topology) and executes single-shard ACID transactions.
4. **Reshard Online (Split):** Create a new shard, copy snapshot + stream binlog/WAL changes (CDC) until caught up, pause writes briefly (ms), flip routing metadata atomically, and drop old data.

## 5. Worked Simulation / Numbers & Behaviour Under Traffic Spikes
From `E:\Learning\SD-scratch\scalability_part1_math.py` (`simulation, illustrative`):
- **Setup:** 16 shards, 1,000 keys following a **Zipfian distribution** ($s = 1.1$, typical for social/e-commerce traffic), **100,000 requests**, hashed evenly (`key % 16`).
- **Results:**
  - Ideal uniform load per shard: `100,000 / 16` = **6,250 requests/shard**.
  - **Actual Max Shard (Shard 0):** **21,233 requests** (**3.40x** the average!).
  - **Top-1 Hot Key Alone:** Receives **17.94%** of all traffic (**17,944 requests**) on a single shard.
- **10x -> 100x Spike Impact:**
  - If a viral celebrity or flash-sale SKU hits 100x traffic, **hash sharding does NOT save you**—all 100x requests for that key still land on **one shard**.
  - **Mitigations:** (1) L1/L2 caching in front of the hot shard for reads; (2) **Key salting / write sharding** (`key#0`..`key#9` for writes, fan-in on reads); (3) **Dedicated shard isolation** (directory routing moves a whale tenant onto its own hardware).

## 6. Where It Breaks
- **Naive Modulo (`hash(k) % N`):** Changing $N = 16 \to 17$ remaps ~94% of all keys, causing a massive cache miss + data migration storm. Always use **consistent hashing** or **fixed logical shards** (e.g., 1,024 virtual shards mapped to 16 physical nodes).
- **Sequential ID Hotspots:** Using `AUTO_INCREMENT` or `UUIDv7` (time-ordered) with **range** sharding sends 100% of new writes to the last shard. (Use hash sharding for `UUIDv7`, or range sharding only when you want time-series retention drops).
- **Global Secondary Indexes (GSI):** Querying by `email` when sharded by `user_id` forces a scatter-gather across all $N$ shards unless you maintain an async secondary index table.

## 7. Variants & Combining with Other Patterns
- **Virtual Shards (Logical-to-Physical):** Pre-create 1,024 logical shards; initially map 64 logical shards per physical DB (16 DBs). Scaling to 32 DBs only moves half the logical shards with zero key re-hashing.
- **Composite Shard Keys:** `(tenant_id, bucket_id)` keeps a tenant's data together while splitting mega-tenants across buckets.
- **Combining with Read/Write Splitting:** Each shard is itself a Primary + Read Replicas cluster.

## 8. Real-World Examples (DOCUMENTED / INFERRED)
- **DOCUMENTED (Vitess / YouTube & Slack):** Vitess scales MySQL horizontally via **keyspaces** and **Vindexes**, routing queries in `vtgate` and supporting online **Resharding** via VReplication (streamed binlog catch-up + atomic cutover) ([Vitess Docs](https://vitess.io/docs/)).
- **DOCUMENTED (Dynamo / Bigtable):** Amazon Dynamo used consistent hashing with virtual nodes for even ring distribution ([DeCandia et al., SOSP 2007](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)); Google Bigtable used lexicographical range partitioning with dynamic tablet splitting ([Chang et al., OSDI 2006](https://research.google/pubs/bigtable-a-distributed-storage-system-for-structured-data/)).

## 9. Interview Questions

<details>
<summary>1. [Basic] When should you shard a database vs. just adding read replicas?</summary>

- **Concise Answer:** Add read replicas when **read QPS** is the bottleneck. Shard when **write QPS**, **total storage**, or **working-set RAM** exceeds a single primary node.
- **Go Deeper:** Sharding is a one-way complexity door (cross-shard joins/transactions break); exhaust vertical scaling, indexing, query tuning, caching, and read replicas first.
- **Common Trap:** Jumping straight to sharding in a system with 500 writes/s.
</details>

<details>
<summary>2. [Intermediate] Hash sharding vs. Range sharding: which handles a 10x write spike better?</summary>

- **Concise Answer:** Hash sharding distributes concurrent writes evenly across all shards; range sharding on monotonically increasing keys (timestamps, auto-increment IDs) funnels 100% of new writes onto a single "tail" shard.
- **Go Deeper:** Range sharding shines for time-series retention (drop old partitions instantly) and range queries (`WHERE created_at BETWEEN ...`).
- **Common Trap:** Using `UUIDv7` or `AUTO_INCREMENT` as a range-sharding key for high-velocity writes.
</details>

<details>
<summary>3. [Intermediate] How do you avoid resharding 94% of your data when scaling from 16 to 17 shards?</summary>

- **Concise Answer:** Never use `key % N` directly on physical nodes. Use **consistent hashing** (only $1/N$ keys move) or **fixed logical shards** (e.g., 1,024 virtual shards mapped to physical nodes via a shard map).
- **Go Deeper:** Logical-to-physical mapping lets you split a hot physical node cleanly by migrating half of its logical shards without re-hashing any keys.
- **Common Trap:** Forgetting that consistent hashing still requires moving data *and* updating caches cleanly during rebalancing.
</details>

<details>
<summary>4. [Advanced] A single celebrity's posts receive 100x normal traffic, saturating Shard #7 even though we use hash sharding. How do you fix it?</summary>

- **Concise Answer:** Hash sharding only spreads *distinct* keys—it cannot split a single hot key. Add an **L1/L2 read cache** in front of the shard, and for hot writes, use **key salting** (`celebrity_id#0..9`) with read-time aggregation.
- **Go Deeper:** For multi-tenant systems, directory routing + shuffle sharding can also isolate whale tenants onto dedicated hardware.
- **Common Trap:** Claiming "consistent hashing prevents hot shards." It prevents *key-count* skew, not *traffic-per-key* skew.
</details>

<details>
<summary>5. [Advanced] How do you handle queries that don't include the shard key (e.g., lookup by `email` when sharded by `user_id`)?</summary>

- **Concise Answer:** Maintain an asynchronous **global secondary index** (lookup table mapping `email -> user_id` sharded by `email`) instead of doing scatter-gather across all shards on every login.
- **Go Deeper:** In Vitess, this is a **Lookup Vindex** updated via VReplication or transactional outbox.
- **Common Trap:** Allowing scatter-gather queries on the hot path—at 100 shards, 1 slow shard ruins p99 for every login.
</details>

## 10. Further Reading
- [Vitess Sharding & Resharding](https://vitess.io/docs/concepts/shard/)
- [Dynamo Paper (SOSP 2007)](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)
- [Bigtable Paper (OSDI 2006)](https://research.google/pubs/bigtable-a-distributed-storage-system-for-structured-data/)

---

**Navigation:** [Prev: 03 Read/Write Splitting & CQRS](./03-read-write-splitting-and-cqrs.md) | [Module Index](./README.md) | [Next: 05 Scatter-Gather & Fanout](./05-scatter-gather-and-fanout.md)
