# Partitioning & Sharding (Range, Hash, Consistent Hashing & Rebalancing)

> **Summary:** Partitioning (sharding) splits a large dataset across multiple independent database nodes so both storage capacity and write throughput scale horizontally.

| Attribute | Details |
| :--- | :--- |
| **Subject** | DBMS |
| **Level** | Intermediate |
| **Prerequisites** | [Replication](./00-replication.md), [Module 06: Hashing](../06-storage-and-indexing/04-hashing-static-and-extendible.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 25–35 min |
| **Status** | Complete |

---

## Table of Contents
- [1. What It Is](#1-what-it-is)
- [2. Why It Exists](#2-why-it-exists)
- [3. Intuition & Analogy](#3-intuition--analogy)
- [4. How It Works](#4-how-it-works)
- [5. Key Terms](#5-key-terms)
- [6. Worked Example / Numerical](#6-worked-example--numerical)
- [7. Advantages, Disadvantages & Trade-Offs](#7-advantages-disadvantages--trade-offs)
- [8. Comparison Table](#8-comparison-table)
- [9. Real-World Usage](#9-real-world-usage)
- [10. Common Misconceptions](#10-common-misconceptions)
- [11. Quick Revision](#11-quick-revision)
- [12. Interview Questions with Answers](#12-interview-questions-with-answers)
- [13. Practice Problems with Solutions](#13-practice-problems-with-solutions)
- [14. Further Reading](#14-further-reading)

---

## 1. What It Is

**Partitioning** (often called **sharding** when distributed across separate database servers) divides a single logical dataset into smaller, disjoint subsets called **partitions** (or **shards**), each stored and served by an independent node (and typically replicated for fault tolerance).

Every row/document belongs to **exactly one** partition, determined by a **partition key** (shard key). While **vertical partitioning** splits columns across tables/services, **horizontal partitioning (sharding)** splits rows across nodes.

---

## 2. Why It Exists

Replication alone cannot solve two scaling walls:
1. **Storage Limit:** A single machine's NVMe/disk capacity eventually fills up (e.g., 100 TB of time-series events or user messages).
2. **Write Throughput Limit:** In single-leader replication, all writes still funnel through one CPU, memory bus, and WAL disk. Sharding lets $K$ shards accept $K\times$ parallel writes.
3. **Cache / Working Set Fit:** Splitting a 2 TB index into 16 shards of 128 GB each allows each shard's hot working set to stay in RAM.

---

## 3. Intuition & Analogy

Think of an **encyclopedia split into 26 volumes (A–Z)**:
- **Range Partitioning:** Volumes A–F sit on Shelf 1, G–M on Shelf 2, N–Z on Shelf 3. Looking up a range ("all words from `ca` to `ch`") is easy—just open Shelf 1. However, if everyone looks up "S" words simultaneously, Shelf 3 becomes a **hotspot**.
- **Hash Partitioning:** Instead of alphabetical order, you hash each word's title (`hash(word) % 3`) to pick a shelf. Load is spread evenly, eliminating alphabetical hotspots, but range queries now require checking *all* shelves (**scatter-gather**).
- **Consistent Hashing:** Arrange shelves on a circular clock face (`0` to `2^32 - 1`). Adding a new shelf only moves a small slice from its neighbor rather than reshuffling the entire library.

---

## 4. How It Works

### 4.1 Key-Range Partitioning
- Assigns contiguous ranges of the shard key to each partition (e.g., `user_id` `1..1M` $\to$ Shard 1, `1M+1..2M` $\to$ Shard 2).
- **Pros:** Fast range scans (`WHERE created_at BETWEEN t1 AND t2`); keys stay sorted within each shard.
- **Cons:** Severe **write hotspots** if the key is monotonically increasing (e.g., `timestamp` or auto-increment IDs—all new writes hit the last shard).

### 4.2 Hash Partitioning & Consistent Hashing
- Applies a hash function to the partition key:
  - **Naive Modulo (`hash(key) % N`):** Uniform distribution, but changing $N$ (adding/removing a node) remaps nearly $100\%$ of keys, causing a massive data-migration storm.
  - **Consistent Hashing:** Maps both nodes and keys onto a circular hash ring $[0, 2^{32}-1]$. A key belongs to the first node encountered clockwise. Adding/removing a node only moves $\approx 1/N$ of keys.
  - **Virtual Nodes (vnodes):** Each physical server owns multiple positions (e.g., 128–256 tokens) on the ring, preventing uneven load distribution and smoothing rebalancing across all peers when a node fails.

```mermaid
flowchart LR
    C[Client Query] --> R[Router / Coordinator]
    R -->|hash key -> Shard 1| S1["Shard 1 (Leader + Replicas)"]
    R -->|hash key -> Shard 2| S2["Shard 2 (Leader + Replicas)"]
    R -->|hash key -> Shard 3| S3["Shard 3 (Leader + Replicas)"]
```

### 4.3 Secondary Indexes on Sharded Data
Two strategies exist when querying by a *non-shard key* (e.g., sharded by `user_id`, querying by `email`):
1. **Local Secondary Index (Document-Partitioned):** Each shard indexes only its own rows. Writes are fast (single-shard), but reads by `email` must **scatter-gather** across all $N$ shards.
2. **Global Secondary Index (Term-Partitioned):** The secondary index itself is sharded by `email` on separate nodes. Reads hit 1 index shard, but writes must update multiple shards asynchronously (or via distributed transactions).

### 4.4 Rebalancing Strategies
- **Fixed Number of Partitions (e.g., 1,024 logical shards on 16 nodes):** Create many more partitions than nodes upfront. When adding a node, simply move whole logical partitions without rehashing keys.
- **Dynamic Partitioning:** Split a partition when it exceeds a size threshold (e.g., 10 GB) and merge small ones (like B-tree node splits).

---

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **Shard / Partition** | A disjoint horizontal subset of a database's rows hosted on an independent node/replica set. |
| **Shard Key (Partition Key)** | The column(s) whose value determines which shard stores a given row. |
| **Hotspot / Celebrity Key** | A shard or key receiving disproportionately high read/write traffic, creating a bottleneck. |
| **Scatter-Gather** | A query pattern where a coordinator queries all shards and merges the results (required when the filter lacks the shard key). |
| **Consistent Hashing** | A ring-based hashing scheme where adding or removing a node moves only $O(K/N)$ keys instead of $O(K)$. |
| **Virtual Nodes (vnodes)** | Multiple logical ring positions assigned to a single physical node to balance load and speed up recovery. |
| **Cross-Shard Transaction** | An atomic operation touching rows on two or more shards, requiring 2PC/consensus or Saga compensation. |

---

## 6. Worked Example / Numerical

### Problem: Naive Modulo vs. Consistent Hashing Migration Cost
Suppose a sharded key-value store holds **$K = 12,000,000$ keys** across **$N = 3$ nodes** (`Node A`, `Node B`, `Node C`), and you scale out to **$N' = 4$ nodes** by adding `Node D`.

1. **Naive Modulo (`hash(k) % N`):**
   - A key stays on the same node only if `hash(k) % 3 == hash(k) % 4`, which happens only when `hash(k) % 12` is `0, 1, or 2` (i.e., $3/12 = 25\%$ of keys).
   - **Keys moved:** $75\%$ of $12,000,000 = \mathbf{9,000,000\text{ keys}}$ must be transferred across the network!

2. **Consistent Hashing (with vnodes):**
   - Each of the 4 nodes should own $\approx 1/4 = 25\%$ of the ring.
   - `Node D` takes roughly $1/12$ of the keys from each of `A`, `B`, and `C`.
   - **Keys moved:** $\approx \frac{1}{N'} \times K = \frac{12,000,000}{4} = \mathbf{3,000,000\text{ keys}}$ ($25\%$).
   - **Reduction:** Consistent hashing cuts network migration traffic by **3×** (and at $N = 100 \to 101$, naive modulo moves $\sim 99\%$ while consistent hashing moves $< 1\%$).

---

## 7. Advantages, Disadvantages & Trade-Offs

### Advantages
- **Horizontal Write & Storage Scaling:** Breaking the single-node ceiling for both disk and write IOPS.
- **Fault Isolation:** If one shard goes down, queries targeting other shards continue unaffected.

### Disadvantages & Trade-Offs
- **No Cheap Cross-Shard Joins or Transactions:** Joining tables sharded on different keys requires expensive network shuffles; multi-shard ACID transactions need 2PC/Raft coordination.
- **Scatter-Gather Tail Latency:** A query missing the shard key hits all $N$ shards, so its latency equals the *slowest* shard ($p99$ amplifies with $N$).
- **Re-sharding Pain:** Choosing a poor shard key initially is notoriously hard to change later without dual-writing and backfilling.

---

## 8. Comparison Table

| Dimension | Range Partitioning | Modulo Hash Partitioning | Consistent Hashing (with vnodes) |
| :--- | :--- | :--- | :--- |
| **Data Distribution** | Prone to skew/hotspots | Uniform | Uniform (with sufficient vnodes) |
| **Range Queries** | Fast (single/few shards) | Scatter-gather (all shards) | Scatter-gather (all shards) |
| **Node Addition Cost** | Split hot range (low) | Rehashes $\approx \frac{N-1}{N}$ keys (catastrophic) | Moves $\approx \frac{1}{N+1}$ keys (minimal) |
| **Routing Overhead** | Metadata lookup table | Simple `hash % N` | Ring binary search / token map |
| **Typical Systems** | HBase, CockroachDB, TiDB, Bigtable | PostgreSQL `PARTITION BY HASH` (single-host) | Cassandra, DynamoDB, Riak, Memcached |

---

## 9. Real-World Usage

- **PostgreSQL Declarative Partitioning:** Single-node table partitioning (`RANGE`, `LIST`, `HASH`) improves vacuuming, index size, and archival (`DROP TABLE old_partition`), while extensions like **Citus** distribute shards across multiple PostgreSQL nodes.
- **Amazon DynamoDB & Apache Cassandra:** Use consistent hashing (with vnodes in Cassandra) on the partition key, plus an optional **sort/clustering key** so items sharing a partition key are stored sorted for fast range queries within that shard.
- **Vitess (MySQL) & MongoDB:** Use a **shard router** (`vtgate` / `mongos`) plus a configuration/metadata service to map key ranges or hashed keys to underlying replica sets.
- **Composite / Salted Shard Keys:** To prevent celebrity hotspots (e.g., a viral user with millions of followers), systems append a random salt (`user_id#0..9`) to spread writes across 10 shards, accepting 10-way fan-out on reads.

---

## 10. Common Misconceptions

1. **"Partitioning and replication are mutually exclusive."**
   - *Reality:* Production distributed databases do **both**: data is sharded across $K$ partitions, and each partition is replicated across $N$ nodes (e.g., 16 shards × 3 replicas = 48 nodes).
2. **"Hashing eliminates all hotspots."**
   - *Reality:* Hashing spreads *distinct keys* evenly, but if a single key (`celebrity_id = 1`) gets 50% of all traffic, hashing still sends 100% of that key's traffic to one shard. You need key salting or caching to fix single-key hotspots.
3. **"Adding more shards always makes queries faster."**
   - *Reality:* Single-shard key lookups stay $O(1)$ regardless of shard count, while scatter-gather queries *slow down* as $N$ grows because tail latency is bounded by the slowest shard.

---

## 11. Quick Revision

- **Sharding** splits rows horizontally across independent nodes to scale **writes** and **storage**.
- **Range partitioning** supports fast range scans but suffers from monotonic-key write hotspots.
- **Hash partitioning** balances writes uniformly but forces scatter-gather on range queries.
- **Consistent hashing + vnodes** minimizes data movement ($\approx 1/N$) when nodes join or leave.
- **Secondary indexes:** Local (fast writes, scatter-gather reads) vs. Global (fast reads, multi-shard write overhead).
- **Choosing a shard key:** Needs high cardinality, even distribution, and alignment with the most frequent query predicates.
- **1-Minute Spoken Interview Answer:** "Partitioning, or sharding, splits a dataset horizontally across multiple nodes based on a shard key so both storage and write throughput scale beyond a single machine. Range partitioning keeps keys sorted for fast range queries but risks write hotspots on monotonically increasing keys like timestamps. Hash partitioning distributes writes evenly, and consistent hashing with virtual nodes ensures adding or removing a node only moves roughly $1/N$ of the keys. The main trade-off is that queries without the shard key require scatter-gather across all shards, and cross-shard joins or transactions become much more expensive."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between horizontal partitioning (sharding) and vertical partitioning?</summary>

- **Concise Answer (2–5 sentences):** Vertical partitioning splits a table by **columns**—for example, moving large `BLOB` columns or infrequently accessed profile fields into a separate table or service. Horizontal partitioning (sharding) splits a table by **rows** across multiple nodes using a shard key, where every shard shares the same schema. Vertical partitioning reduces row width and I/O per scan, while horizontal sharding scales total storage and write throughput across machines.
- **Go Deeper:** In practice, teams often vertically partition into microservices first (e.g., Users DB vs. Orders DB) before horizontally sharding a single massive table.
- **Likely Follow-Up:** *Can you combine both?* — Yes; a service can own a vertically partitioned domain table that is itself horizontally sharded by `tenant_id`.
- **Common Trap:** Confusing *sharding* (across separate servers) with *single-node table partitioning* (splitting one table into child tables on the same disk/server for easier archival and smaller B+ trees).
</details>

<details>
<summary>2. [Basic] How do you choose a good shard key?</summary>

- **Concise Answer (2–5 sentences):** A good shard key has **high cardinality** (many distinct values), **even access distribution** (no single value dominates traffic), and **query alignment** (most latency-sensitive queries include the shard key in their `WHERE` clause). For example, `user_id` or `tenant_id` is usually strong for SaaS apps, whereas `country` (low cardinality, skewed) or `created_at` (monotonic write hotspot under range sharding) is poor.
- **Go Deeper:** If you need both even distribution and sorted ranges per entity, use a composite key: `(partition_key, sort_key)` such as `(tenant_id, created_at)`.
- **Likely Follow-Up:** *Why is `boolean` or `status` a terrible shard key?* — It has only 2–5 values, capping your maximum shards and creating massive skew toward `'active'` or `'completed'`.
- **Common Trap:** Picking a shard key solely for even storage without checking whether your top read queries actually include that key.
</details>

<details>
<summary>3. [Intermediate] Explain consistent hashing and why virtual nodes (vnodes) are needed.</summary>

- **Concise Answer (2–5 sentences):** Consistent hashing maps both node IDs and data keys onto a circular hash space (e.g., $0$ to $2^{32}-1$), assigning each key to the first node clockwise. When a node is added or removed, only keys in the adjacent arc ($\approx 1/N$) move, unlike `hash(k) % N` which reshuffles almost everything. Virtual nodes assign each physical server many positions (e.g., 128 tokens) around the ring so data is balanced evenly and a failed node's load is absorbed by all remaining nodes rather than one unlucky neighbor.
- **Go Deeper:** Vnodes also allow heterogeneous hardware—a machine with 2× RAM/CPU can be assigned 2× as many vnodes.
- **Likely Follow-Up:** *What data structure does a client/router use to look up the owner of a key on the ring?* — A sorted array or balanced BST of ring tokens queried with binary search in $O(\log(\text{nodes} \times \text{vnodes}))$.
- **Common Trap:** Forgetting vnodes—with only 1 position per physical node and small $N$ (like 3–10 nodes), random hashing produces wildly unequal partition sizes.
</details>

<details>
<summary>4. [Intermediate] How do you handle a "celebrity / hot key" problem in a hash-sharded database?</summary>

- **Concise Answer (2–5 sentences):** Hash partitioning distributes distinct keys evenly, but if one key (e.g., a celebrity's `user_id`) receives 100× normal traffic, its single shard still melts down. The standard fix is **key salting**: append a random or deterministic suffix (`celebrity_id#0` through `celebrity_id#9`) to spread writes across 10 shards. Reads must then query all 10 salted keys and merge the results, often paired with an in-memory cache (Redis/CDN) in front of the hot reads.
- **Go Deeper:** You only need to salt *known* hot keys (via a hot-key registry) so normal keys continue to use single-shard lookups.
- **Likely Follow-Up:** *What is the downside of salting?* — Read amplification (reading $S$ partitions for one logical entity) and loss of single-partition atomic uniqueness/transactions across the salted slices.
- **Common Trap:** Answering "just use consistent hashing"—consistent hashing still hashes the identical key to the exact same node.
</details>

<details>
<summary>5. [Intermediate] Compare local (document-partitioned) vs. global (term-partitioned) secondary indexes in a sharded database.</summary>

- **Concise Answer (2–5 sentences):** In a local secondary index, each shard indexes only the rows it stores, so writes stay fast on a single shard, but querying by a non-shard-key column requires scatter-gather across every shard. In a global secondary index, the index itself is partitioned by the indexed column across nodes, allowing single-shard index lookups, but every write must update both the data shard and the remote index shard.
- **Go Deeper:** Because synchronous cross-shard updates hurt availability, global secondary indexes in systems like DynamoDB are updated asynchronously (eventually consistent) unless explicit distributed transactions are used.
- **Likely Follow-Up:** *Which one scales better as the cluster grows to 100+ shards?* — Global indexes for read-heavy secondary lookups (since scatter-gather tail latency degrades with 100 shards), provided eventual consistency on the index is acceptable.
- **Common Trap:** Assuming a secondary index on a sharded DB works identically to a single-node B+ tree with zero network cost.
</details>

<details>
<summary>6. [Intermediate] Why is `hash(key) % N` problematic when scaling out a database cluster?</summary>

- **Concise Answer (2–5 sentences):** Changing $N$ to $N+1$ alters the modulo result for nearly every key, forcing $\approx \frac{N}{N+1}$ of the entire dataset to migrate between nodes simultaneously. During migration, cache hit rates collapse and network/disk I/O saturates, often causing cascading outages. Fixed-partition schemes or consistent hashing avoid this by remapping only $\approx \frac{1}{N+1}$ of keys.
- **Go Deeper:** Fixed logical partitions (e.g., 1,024 virtual shards mapped to physical nodes via a routing table) achieve zero rehashing—you simply reassign ownership of whole logical partitions to the new node.
- **Likely Follow-Up:** *What happens if you double $N$ ($N \to 2N$) with `hash(k) % N`?* — Exactly 50% of keys move (one bit changes), which is better than $N \to N+1$ but still much worse than consistent hashing ($\approx 50\%$ vs. moving only what the new nodes need).
- **Common Trap:** Thinking `hash(k) % N` only moves $1/N$ of the data.
</details>

<details>
<summary>7. [Advanced] How does dynamic range partitioning avoid hot spots on auto-increment IDs or timestamps?</summary>

- **Concise Answer (2–5 sentences):** Pure range partitioning on a monotonically increasing key sends 100% of new inserts to the highest-range partition, bottlenecking one node even if dynamic splitting splits it repeatedly. To avoid this, you prefix the key with a hash bucket or tenant ID (e.g., `(hash(id) % 16, timestamp)`), or use UUIDv4/hash-sharding instead of raw sequential keys.
- **Go Deeper:** Time-series databases like TimescaleDB or InfluxDB intentionally keep recent time chunks hot in RAM while archiving older chunks, scaling writes by partitioning on `(device_id_hash, time_bucket)`.
- **Likely Follow-Up:** *Why do some systems avoid random UUIDv4 in B+ tree primary keys?* — Random UUIDv4 causes random page splits and poor buffer-pool locality inside each shard; UUIDv7 (time-ordered) + hash prefix balances locality and distribution.
- **Common Trap:** Thinking dynamic splitting solves write hotspots on timestamps—splitting the tail partition still leaves the *newest* half receiving 100% of future inserts.
</details>

<details>
<summary>8. [Advanced] How do distributed SQL databases (like CockroachDB or Spanner) execute cross-shard joins?</summary>

- **Concise Answer (2–5 sentences):** Distributed SQL engines use a cost-based optimizer to choose between **broadcast joins** (shipping a small lookup table to every shard holding the large table) and **distributed hash/merge joins** (re-shuffling both tables over the network by the join key so matching rows meet on the same worker). If both tables are co-located/interleaved by the same shard key, the join executes locally on each shard with zero network shuffle.
- **Go Deeper:** Co-partitioning `orders` and `order_items` by `order_id` (or `customer_id`) turns an expensive network shuffle into parallel local joins.
- **Likely Follow-Up:** *When is a broadcast join better than a shuffle join?* — When one side of the join is very small (e.g., a 10 MB `countries` table joined with a 1 TB `events` table).
- **Common Trap:** Assuming SQL `JOIN`s are impossible on sharded databases—they work, but unaligned join keys incur heavy network latency.
</details>

---

## 13. Practice Problems with Solutions

### Problem 1: Shard Routing & Scatter-Gather Analysis
An analytics table `events(tenant_id, event_id, event_type, created_at, payload)` is hash-sharded by `tenant_id` across 16 shards, with a **local** secondary index on `(event_type, created_at)` on each shard. Classify each query as **Single-Shard** or **Scatter-Gather**:
1. `SELECT * FROM events WHERE tenant_id = 42 AND created_at > '2026-01-01';`
2. `SELECT * FROM events WHERE event_id = 'evt_999';`
3. `SELECT COUNT(*) FROM events WHERE event_type = 'click';`

<details>
<summary>Solution</summary>

1. **Single-Shard:** `tenant_id = 42` identifies the exact shard; that shard scans its local data.
2. **Scatter-Gather:** `tenant_id` is missing, so all 16 shards must be queried for `evt_999`.
3. **Scatter-Gather:** `tenant_id` is missing; all 16 shards use their local secondary index on `event_type = 'click'` to compute partial counts, and the coordinator sums them.

</details>

### Problem 2: Consistent Hashing Ring Trace
A consistent hashing ring uses space $[0, 100)$. Nodes are placed at: `N1 = 15`, `N2 = 45`, `N3 = 80`. Keys are assigned clockwise.
1. Which node owns keys `10`, `30`, `80`, and `95`?
2. A new node `N4` is added at `60`. Which of the above keys move, and to which node?

<details>
<summary>Solution</summary>

1. Clockwise ownership:
   - `10` $\to$ first node $\ge 10$ is **N1 (15)**.
   - `30` $\to$ first node $\ge 30$ is **N2 (45)**.
   - `80` $\to$ **N3 (80)** (at or clockwise from 80).
   - `95` $\to$ wraps around past `0` to **N1 (15)**.
2. After adding `N4 = 60`, only keys in $(45, 60]$ move from `N3` to `N4`. None of `{10, 30, 80, 95}` fall in $(45, 60]$, so **none of those four keys move**. Only keys in $(45, 60]$ (previously owned by `N3`) migrate to `N4`.

</details>

---

## 14. Further Reading
- [Martin Kleppmann — Designing Data-Intensive Applications, Chapter 6: Partitioning](https://dataintensive.net/)
- [PostgreSQL Documentation — Table Partitioning](https://www.postgresql.org/docs/current/ddl-partitioning.html)
- [DynamoDB Developer Guide — Best Practices for Designing and Using Partition Keys](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/bp-partition-key-design.html)
- [Karger et al. — Consistent Hashing and Random Trees (1997)](https://dl.acm.org/doi/10.1145/258533.258660)

---
**Navigation:** [Previous: Replication](./00-replication.md) | [Module Index](./README.md) | [Next: CAP Theorem & PACELC](./02-cap-theorem-and-pacelc.md)
