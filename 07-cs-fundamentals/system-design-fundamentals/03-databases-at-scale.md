# Databases at Scale

> **Summary:** Scaling databases requires separating read and write traffic via replication, partitioning data across nodes via sharding, and routing shards cleanly with techniques like consistent hashing.

| Attribute | Details |
| :--- | :--- |
| **Subject** | System Design |
| **Level** | Intermediate |
| **Prerequisites** | [Scalability Basics](./00-scalability-basics.md), [Caching](./02-caching.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 30–35 min |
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
Unlike stateless app servers, databases hold durable state—making them the hardest tier to scale. Scaling databases involves three core techniques:
1. **Replication (Read Replicas):** Copying data from a primary (leader) node to one or more replica (follower) nodes to scale **reads** and improve **availability**.
2. **Sharding (Horizontal Partitioning):** Splitting a large dataset across multiple independent database instances (shards), each holding a subset of rows, to scale **writes** and **storage**.
3. **Consistent Hashing:** A partitioning scheme that maps keys and shards onto a virtual ring so adding or removing a shard moves minimal data.

---

## 2. Why It Exists
1. **Read Bottlenecks:** A single primary DB cannot serve 100,000+ read QPS alongside transactional writes.
2. **Write & Storage Ceilings:** Read replicas *all* still process every write; once write IOPS or dataset size exceeds one machine's disk/RAM, you must **shard**.
3. **High Availability & Disaster Recovery:** Replicas in different availability zones or regions enable failover if the primary dies.
4. **Rebalancing Without Chaos:** Naive `hash(key) % N` sharding forces massive data migration whenever `N` changes; consistent hashing keeps migrations proportional to $1/N$.

---

## 3. Intuition & Analogy
Imagine a giant phonebook for a country of 100 million people:
- **Read Replicas:** Printing 10 identical copies of the phonebook so 10 operators can look up numbers simultaneously, while one master editor updates the book and mails out change sheets.
- **Sharding:** Splitting the phonebook into 26 volumes (`A`, `B`, ..., `Z`). Now 26 editors can update different letters concurrently, and no single book is too heavy to carry.
- **Consistent Hashing:** Placing letters around a circular clock face; if you add a 27th editor, you only split one slice of the clock instead of rebinding all 26 volumes.

---

## 4. How It Works

```mermaid
flowchart TD
    App["App Tier / Router"] -->|"Writes"| Primary["Primary DB (Leader)"]
    App -->|"Reads"| R1["Read Replica 1"]
    App -->|"Reads"| R2["Read Replica 2"]
    Primary -. "Async WAL / Binlog" .-> R1
    Primary -. "Async WAL / Binlog" .-> R2

    subgraph Sharding["Sharded Cluster (Scale Writes & Storage)"]
        S1["Shard A (Users 0-33M)"]
        S2["Shard B (Users 33M-66M)"]
        S3["Shard C (Users 66M-100M)"]
    end
```

### Replication Mechanics
- **Single-Leader (Primary-Replica):** All writes go to the primary, which streams its Write-Ahead Log (WAL) / binlog to replicas. Asynchronous replication is fast but creates **replication lag** (a user might write a comment and not immediately see it on a read replica).
- **Multi-Leader / Leaderless:** Multiple nodes accept writes (used in multi-region or Dynamo-style DBs), requiring conflict resolution (LWW, vector clocks, CRDTs).

### Sharding Strategies
1. **Range-Based Sharding:** Partition by key range (e.g., `user_id` 1–1M on Shard 1). Good for range scans, but risks **hotspots** (e.g., sharding by timestamp puts all new writes on the latest shard).
2. **Hash-Based Sharding:** Partition by `hash(shard_key)`. Spreads writes evenly, but destroys range queries.
3. **Directory-Based Sharding:** A lookup service maps each tenant/key to a shard. Flexible, but the lookup service itself becomes a critical dependency.

### Consistent Hashing Ring
- Hash both shard IDs (with multiple **virtual nodes** per physical shard) and data keys onto a ring $[0, 2^{32}-1]$.
- A key belongs to the first shard encountered moving clockwise.
- Adding a shard only steals keys from its immediate clockwise neighbor (~$1/N$ of total keys).

---

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Read Replica** | A follower database receiving replicated writes from the primary to serve read queries. |
| **Replication Lag** | Time delay between a write committing on the primary and appearing on a replica. |
| **Read-Your-Own-Writes** | Consistency guarantee ensuring a user immediately sees their own recent updates. |
| **Sharding** | Horizontal partitioning of rows across multiple independent database nodes. |
| **Shard Key** | Column(s) used to determine which shard stores a given row (e.g., `tenant_id`, `user_id`). |
| **Hot Shard (Celebrity Problem)** | One shard receives disproportionate traffic due to a skewed shard key. |
| **Virtual Nodes (vnodes)** | Multiple positions on a consistent hash ring assigned to each physical node for even balance. |
| **Cross-Shard Join** | A query needing data from multiple shards, requiring expensive scatter-gather at the app/proxy layer. |

---

## 6. Worked Example / Numerical
**Scenario:** You have a 12 TB database growing at 2 TB/year, handling 40,000 read QPS and 8,000 write QPS. A single DB node comfortably handles 5,000 write QPS, 10,000 read QPS, and 3 TB of storage.
1. **Can Read Replicas Alone Solve This?**
   - **No!** Write QPS (8,000 > 5,000) and storage (12 TB > 3 TB) both exceed a single node's capacity. You *must* shard.
2. **Minimum Shards Needed:**
   - By storage (with 3-year horizon: $12 + 3\times 2 = 18\text{ TB}$): $\lceil 18 / 3 \rceil = 6\text{ shards}$ (aim for 8 shards for power-of-two / headroom).
   - By writes: $\lceil 8{,}000 / 5{,}000 \rceil = 2\text{ shards}$.
   - Storage dominates -> **8 shards** (each holds ~1.5 TB now, 2.25 TB in 3 years, and 1,000 write QPS).
3. **Reads per Shard:**
   - $40{,}000 / 8 = 5{,}000\text{ read QPS per shard}$ (fits within 10,000 QPS, plus 1–2 read replicas per shard for HA).

---

## 7. Advantages, Disadvantages & Trade-Offs
| Technique | Advantages | Disadvantages |
| :--- | :--- | :--- |
| **Read Replicas** | Easy to add; scales read QPS linearly; provides failover redundancy. | Does not scale writes; introduces replication lag (stale reads). |
| **Sharding** | Scales writes and storage nearly infinitely; isolates blast radius. | Breaks cross-shard joins and ACID transactions; painful resharding; hot-key skew. |
| **Consistent Hashing** | Minimal key movement ($1/N$) when scaling cluster; no central directory needed. | Harder to do range queries; requires vnodes to prevent uneven key distribution. |

---

## 8. Comparison Table
| Dimension | Vertical DB Scaling | Read Replicas | Horizontal Sharding |
| :--- | :--- | :--- | :--- |
| **Scales Reads** | Limited | Yes | Yes |
| **Scales Writes** | Limited | No | Yes |
| **Scales Storage** | Limited | No | Yes |
| **Cross-Row Joins / ACID** | Full | Full (on primary) | Hard / Distributed (2PC) |
| **Operational Complexity** | Low | Moderate | High |
| **When to Adopt** | First step | Read-heavy bottleneck | Write or storage bottleneck |

---

## 9. Real-World Usage
- **SQL at Scale:** Vitess (used by YouTube/Slack) and Citus (PostgreSQL) automate sharding, routing, and resharding on top of MySQL/PostgreSQL.
- **NoSQL Built-in Sharding:** Cassandra and DynamoDB use consistent hashing with virtual nodes out of the box to distribute partitions across clusters.
- **Read-Your-Own-Writes Workaround:** Applications route a user's reads to the primary for 2–5 seconds after they perform a write, then return to read replicas.

---

## 10. Common Misconceptions
1. **"Read replicas help scale write traffic."**
   - *Reality:* Every read replica must replay *all* writes from the primary, so adding replicas does not increase write capacity (and can slightly increase primary overhead).
2. **"Sharding is the first step when a database slows down."**
   - *Reality:* Always index queries, optimize N+1s, add caching, scale vertically, and add read replicas *before* sharding. Sharding adds permanent architectural complexity.
3. **"Any primary key makes a good shard key."**
   - *Reality:* Sharding by `created_at` creates a write hotspot on the newest shard; sharding by `country` creates huge skew. A good shard key has high cardinality and aligns with your most frequent query access pattern.

---

## 11. Quick Revision
- **Order of DB Scaling:** Optimize/Index -> Cache -> Vertical Scale -> Read Replicas -> Sharding.
- **Read Replicas** scale reads & HA, but **not writes**, and introduce **replication lag**.
- **Sharding** scales writes & storage, but breaks **cross-shard joins** and **local ACID transactions**.
- **Consistent Hashing** with **virtual nodes** limits key movement to $\sim 1/N$ when nodes join/leave.
- **1-Minute Spoken Interview Answer:** "To scale a database, we first optimize queries, add caching, and scale vertically. When reads exceed one node, we add read replicas via primary-replica replication—keeping in mind replication lag for read-your-own-writes. When writes or storage exceed one node, we shard horizontally by a high-cardinality shard key like `user_id` or `tenant_id`. To avoid reshuffling all data when adding shards, systems like DynamoDB and Cassandra use consistent hashing with virtual nodes so only $1/N$ of keys move."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between replication and sharding?</summary>

- **Concise Answer (2–5 sentences):** Replication copies the *same* data across multiple database nodes (typically one primary and multiple read replicas) to scale reads and provide high availability. Sharding splits *different* subsets of rows across multiple independent database nodes to scale writes and total storage capacity.
- **Go Deeper:** In production, you combine both: each shard is itself a primary-replica set so that every shard is highly available and can handle read spikes.
- **Likely Follow-Up:** *Which should you implement first?* Answer: Read replicas (after caching and indexing), because replication is natively supported by almost all databases without changing application query logic.
- **Common Trap:** Saying read replicas increase write throughput—every replica still has to apply every write.
</details>

<details>
<summary>2. [Basic] How do you handle replication lag when a user updates their profile and immediately refreshes the page?</summary>

- **Concise Answer (2–5 sentences):** Because asynchronous replication takes milliseconds (or seconds under load), reading from a replica right after writing to the primary can return stale data. To guarantee "read-your-own-writes," route the user's reads to the primary for a short window after a write, or track a replication LSN/timestamp and only read from replicas that have caught up.
- **Go Deeper:** You can also return the updated object directly in the HTTP response and update the client's local state, avoiding an immediate re-fetch.
- **Likely Follow-Up:** *Why not just use synchronous replication to all replicas?* Answer: Synchronous replication to all replicas hurts write latency and availability—if one replica is slow or down, writes block.
- **Common Trap:** Routing *all* reads to the primary to avoid lag, which defeats the purpose of read replicas.
</details>

<details>
<summary>3. [Intermediate] What makes a good shard key? Give an example of a bad one.</summary>

- **Concise Answer (2–5 sentences):** A good shard key has high cardinality, distributes reads and writes evenly across shards, and aligns with your primary query pattern so most queries hit a single shard. A bad shard key is `timestamp` (all new writes hit the latest shard) or `country` (massive skew toward large countries).
- **Go Deeper:** For multi-tenant SaaS, `tenant_id` is great because queries stay within one shard; for social networks, `user_id` works well for user data, though celebrity users can still create hot shards.
- **Likely Follow-Up:** *How do you handle a celebrity "hot shard" if you shard by `user_id`?* Answer: Cache celebrity reads aggressively, or split hot keys further by appending a random suffix (`user_id#1..k`) for write-heavy sub-resources.
- **Common Trap:** Choosing a shard key that forces every common query to scatter-gather across all shards.
</details>

<details>
<summary>4. [Intermediate] Why is `hash(key) % N` problematic for sharding, and how does consistent hashing fix it?</summary>

- **Concise Answer (2–5 sentences):** With `hash(key) % N`, changing the number of shards $N$ (adding or removing a node) changes the modulo result for nearly every key, forcing massive data migration. Consistent hashing maps both nodes and keys onto a circular hash ring so adding or removing a node only moves roughly $1/N$ of the keys.
- **Go Deeper:** Without virtual nodes, a small number of physical shards can land unevenly on the ring. Assigning 100–200 virtual nodes per physical shard guarantees balanced key distribution.
- **Likely Follow-Up:** *What happens if two physical servers have different hardware capacities?* Answer: Assign more virtual nodes to the beefier server proportional to its capacity.
- **Common Trap:** Thinking consistent hashing eliminates *all* data movement during resharding—it minimizes it to $1/N$, which is still non-zero for stateful databases.
</details>

<details>
<summary>5. [Intermediate] How do you handle queries that need data from multiple shards (e.g., secondary indexes or joins)?</summary>

- **Concise Answer (2–5 sentences):** You have three main options: (1) scatter-gather across all shards and merge results in the app/coordinator (high latency, poor scalability), (2) denormalize data so related fields live together on the same shard, or (3) maintain an asynchronous global secondary index or search index (e.g., Elasticsearch) via CDC.
- **Go Deeper:** For example, if you shard `orders` by `user_id` but occasionally look up by `order_id`, you can either embed the shard ID inside the `order_id` or maintain a lightweight `order_id -> user_id` lookup table.
- **Likely Follow-Up:** *What about distributed transactions across shards?* Answer: Avoid them if possible; if required, use Two-Phase Commit (2PC) or the Saga pattern with compensating actions.
- **Common Trap:** Trying to run `ORDER BY ... OFFSET 10000 LIMIT 20` across 50 shards—every shard must return 10,020 rows to the coordinator!
</details>

<details>
<summary>6. [Intermediate] What is a "split-brain" scenario in database replication, and how is it prevented?</summary>

- **Concise Answer (2–5 sentences):** Split-brain occurs when a network partition tricks a replica into promoting itself to primary while the old primary is still alive and accepting writes, causing diverging, conflicting data. It is prevented using quorum-based consensus (Raft/Paxos) where a node can only act as leader if a majority ($> N/2$) agrees, plus fencing tokens or STONITH.
- **Go Deeper:** In a 2-node primary-replica setup, neither side can form a strict majority on its own during a partition—which is why production consensus clusters use an odd number of nodes (3 or 5).
- **Likely Follow-Up:** *What is a fencing token?* Answer: A monotonically increasing number issued by the lock/consensus service with each leader lease; storage rejects writes carrying an older token.
- **Common Trap:** Thinking a 2-node active-active database cluster is immune to split-brain.
</details>

<details>
<summary>7. [Advanced] Compare vertical partitioning (functional partitioning) vs. horizontal sharding.</summary>

- **Concise Answer (2–5 sentences):** Vertical partitioning splits a database by tables or columns—for example, moving `users`, `orders`, and `analytics_events` onto separate database servers, or splitting a large `blob` column into its own table. Horizontal sharding keeps the same schema on every node and splits rows across nodes. Vertical partitioning is much simpler and often delays the need for horizontal sharding.
- **Go Deeper:** Microservices naturally apply vertical partitioning ("database per service"). Its limit is reached when a single table (like `messages` or `transactions`) grows too large for one machine.
- **Likely Follow-Up:** *What is the downside of splitting tables across separate databases?* Answer: You lose foreign-key constraints and single-DB ACID joins across those tables.
- **Common Trap:** Confusing vertical *scaling* (bigger machine) with vertical *partitioning* (splitting columns/tables).
</details>

<details>
<summary>8. [Advanced] How do modern distributed SQL (NewSQL) databases like CockroachDB or Spanner scale without manual sharding?</summary>

- **Concise Answer (2–5 sentences):** Distributed SQL databases automatically split tables into small contiguous key ranges (e.g., 64 MB chunks), replicate each range across nodes using Raft/Paxos consensus, and route/execute distributed ACID transactions transparently. They give developers a standard SQL interface while scaling horizontally like NoSQL.
- **Go Deeper:** The trade-off is higher write latency compared to a single-node RDBMS because every write requires a cross-node (or cross-AZ) consensus round-trip, plus clock synchronization considerations (e.g., TrueTime or HLC).
- **Likely Follow-Up:** *When would you still prefer single-node Postgres over Distributed SQL?* Answer: When your dataset fits on one vertical node and you want sub-millisecond local transaction latency with simpler operations.
- **Common Trap:** Assuming Distributed SQL has zero latency penalty compared to a local single-node database.
</details>

---

## 13. Practice Problems with Solutions

1. **Problem:** A `transactions` table has 10 billion rows, averaging 500 bytes/row, growing by 1 billion rows/month. Peak writes are 25,000 TPS. Each shard supports 4 TB max disk and 4,000 TPS. How many shards are needed for 6 months of growth?
   - **Solution:**
     - Current size = $10\text{B} \times 500\text{ B} = 5\text{ TB}$.
     - 6-month growth = $6 \times 1\text{B} \times 500\text{ B} = 3\text{ TB}$ -> Total = $8\text{ TB}$.
     - Shards by storage (with 25% headroom -> 3 TB usable/shard) = $\lceil 8 / 3 \rceil = 3\text{ shards}$.
     - Shards by write TPS = $\lceil 25{,}000 / 4{,}000 \rceil = 7\text{ shards}$.
     - Write TPS dominates -> provision **8 shards** (clean power of 2, ~3,125 TPS/shard).

2. **Problem:** On a consistent hash ring of $[0, 360^\circ)$, Node A is at $30^\circ$, Node B at $150^\circ$, Node C at $270^\circ$. Where do keys hashing to $45^\circ$, $200^\circ$, and $310^\circ$ land (moving clockwise)?
   - **Solution:**
     - $45^\circ \to$ **Node B** ($150^\circ$)
     - $200^\circ \to$ **Node C** ($270^\circ$)
     - $310^\circ \to$ **Node A** ($30^\circ$, wrapping around $360^\circ$)

---

## 14. Further Reading
- [Designing Data-Intensive Applications — Chapters 5 & 6 (Replication & Partitioning)](https://dataintensive.net/)
- [AWS Builders' Library — Challenges with Distributed Systems](https://aws.amazon.com/builders-library/)
- [Consistent Hashing — Tom White / Karger et al.](https://en.wikipedia.org/wiki/Consistent_hashing)

---
**Navigation:** [Previous: Caching](./02-caching.md) | [Module Index](./README.md) | [Next: CAP & Consistency](./04-cap-and-consistency.md)
