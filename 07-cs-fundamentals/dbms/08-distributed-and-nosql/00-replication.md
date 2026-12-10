# Database Replication (Single-Leader, Multi-Leader, Leaderless & Quorums)

> **Summary:** Replication keeps copies of the same data on multiple database nodes to improve read throughput, fault tolerance, and geographic locality while trading off replication lag and write coordination complexity.

| Attribute | Details |
| :--- | :--- |
| **Subject** | DBMS |
| **Level** | Intermediate |
| **Prerequisites** | [Module 04: Transactions & Concurrency](../04-transactions-and-concurrency/README.md), [Module 06: Storage & Indexing](../06-storage-and-indexing/README.md) |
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

**Database replication** is the process of maintaining identical (or eventually identical) copies of a dataset across multiple nodes (servers, availability zones, or geographic regions) connected over a network. Each node storing a copy of the data is called a **replica**.

Replication topologies fall into three primary architectures:
1. **Single-Leader (Primary-Replica / Master-Slave):** One designated **leader** accepts all writes and streams change logs to **followers**, which serve reads.
2. **Multi-Leader (Active-Active):** Multiple nodes accept writes and asynchronously replicate changes to one another, requiring conflict resolution.
3. **Leaderless (Dynamo-style):** Clients send reads and writes directly to multiple replicas using **quorums** ($W + R > N$) and resolve stale values via read repair and anti-entropy.

---

## 2. Why It Exists

A single database server hits hard physical and availability limits:
- **Single Point of Failure (SPOF):** If the sole disk or host dies, the application goes down until backups are restored.
- **Read Bottleneck:** Most workloads (social feeds, e-commerce catalogs, analytics dashboards) are heavily read-skewed (e.g., 90%+ reads). A single CPU/disk pair cannot scale reads indefinitely.
- **Geographic Latency:** Users in Tokyo querying a single server in Virginia suffer ~150–200 ms network round-trip latency on every read.
- **Zero-Downtime Maintenance:** Rolling OS patches, hardware upgrades, and schema changes require taking a node offline without dropping traffic.

---

## 3. Intuition & Analogy

Think of a **newspaper publisher and regional printing presses**:
- **Single-Leader:** One central editorial desk (leader) approves every article edit, then telegraphs the final typeset (replication log) to regional presses (followers). Readers buy papers from their nearest press. If a regional press falls behind (replication lag), readers briefly see yesterday's edition.
- **Multi-Leader:** Two editorial desks (New York and London) both publish edits independently and sync overnight. If both edit the same headline differently, an editor must resolve the **write conflict**.
- **Leaderless:** A committee of $N$ clerks keeps notebooks. To record a fact, you tell $W$ clerks; to look it up, you ask $R$ clerks and trust the newest timestamped entry. As long as $W + R > N$, at least one clerk in your read group was also in your write group.

---

## 4. How It Works

### 4.1 Single-Leader Replication (Synchronous vs. Asynchronous)

1. Client sends a write (`INSERT`/`UPDATE`/`DELETE`) to the **Leader**.
2. Leader writes to its local storage and **Write-Ahead Log (WAL)** / **binlog**.
3. Leader streams log records to **Followers**:
   - **Synchronous:** Leader waits for follower acknowledgment (`ACK`) before confirming the commit to the client. Guarantees zero data loss if the leader dies, at the cost of write latency and availability if a follower stalls.
   - **Asynchronous:** Leader commits locally and returns `OK` immediately; followers catch up in the background. Low latency, but uncommitted-to-follower writes are lost on leader crash (**RPO > 0**).
   - **Semi-synchronous:** Leader waits for *at least one* follower to `ACK` (common in production MySQL/PostgreSQL setups) and replicates asynchronously to the rest.

```mermaid
flowchart LR
    C[Client] -->|1. Write| L[Leader Node]
    L -->|2. Sync ACK| F1[Follower 1 - Sync]
    L -.->|3. Async Stream| F2[Follower 2 - Async]
    C2[Read Client] -->|Read| F1
    C3[Read Client] -->|Read| F2
```

### 4.2 Replication Log Formats
- **Statement-based:** Logs SQL statements (`UPDATE t SET x = x + 1`). Breaks with non-deterministic functions (`NOW()`, `RAND()`).
- **WAL / Physical shipping:** Ships raw disk-block byte changes (e.g., PostgreSQL streaming replication). Fast and exact, but tightly couples engine versions.
- **Logical / Row-based:** Logs changed rows (`row_id=42, old={x:1}, new={x:2}`). Decouples storage format, enables CDC (Change Data Capture), and supports cross-version upgrades.

### 4.3 Replication Lag & Read Anomalies
Asynchronous followers lag behind the leader by milliseconds to seconds, causing three classic anomalies:
1. **Read-Your-Own-Writes Violation:** User updates profile on Leader, refreshes page, reads stale data from Follower. *Fix:* Route user's own reads (or reads within $T$ seconds of a write) to the Leader.
2. **Monotonic Reads Violation:** User's first read hits fresh Follower A ($t=10$), second read hits lagging Follower B ($t=7$)—time appears to go backward. *Fix:* Sticky sessions (hash user ID to the same replica).
3. **Consistent Prefix Reads Violation:** Causally ordered writes (Question, then Answer) arrive out of order on a partitioned/multi-leader replica, so a reader sees the Answer before the Question. *Fix:* Causal tracking (Lamport timestamps / version vectors).

### 4.4 Leaderless Quorums & Sloppy Quorums
In a cluster of $N$ replicas:
- Write succeeds when **$W$** replicas acknowledge.
- Read succeeds when **$R$** replicas respond; client picks the version with the highest version number / timestamp.
- **Strict Quorum Condition:** $W + R > N$ guarantees overlap between the write set and read set.
- **Read Repair:** When a client reads stale data from a subset of the $R$ replicas, it writes the newer value back to those stale replicas.
- **Anti-Entropy:** Background process (often using **Merkle trees**) compares hash ranges between replicas and syncs missing keys.
- **Sloppy Quorum & Hinted Handoff:** If network partitions prevent reaching $W$ home nodes, writes go to reachable non-home nodes temporarily, which hand them back once the partition heals. Increases availability, breaks strict $W + R > N$ freshness during the partition.

---

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **Leader / Primary** | The designated replica that serializes writes (in single-leader) and ships change logs to followers. |
| **Follower / Read Replica** | A node that applies the leader's replication stream and serves read-only queries. |
| **Replication Lag** | The time or log-offset delay between a write committing on the leader and being applied on a follower. |
| **Split-Brain** | A failure mode where two nodes both believe they are the leader simultaneously, causing diverging writes and data corruption. |
| **Failover** | Promoting a follower to become the new leader when the current leader becomes unreachable. |
| **Quorum ($W + R > N$)** | Minimum write ($W$) and read ($R$) acknowledgments across $N$ replicas required to guarantee read-write overlap. |
| **Version Vector / Vector Clock** | A per-replica logical counter structure used to detect causal ordering vs. concurrent write conflicts. |
| **Last-Write-Wins (LWW)** | A conflict resolution rule that keeps the write with the highest timestamp and silently drops concurrent writes. |
| **Merkle Tree** | A hash tree enabling two replicas to detect differing key ranges with minimal network bandwidth. |

---

## 6. Worked Example / Numerical

### Problem: Designing Quorum Parameters ($N, W, R$)
A distributed key-value store replicates each key across $N = 5$ nodes. Network round-trip latency to any single node is $12\text{ ms}$, and node responses are independent.

1. **What $(W, R)$ pairs satisfy strict quorum ($W + R > N$)?**
   - Balanced: $W = 3, R = 3 \implies 3 + 3 = 6 > 5$. Tolerates $\lfloor (5-1)/2 \rfloor = 2$ node failures for both reads and writes.
   - Read-heavy: $W = 4, R = 2 \implies 4 + 2 = 6 > 5$. Reads wait for only 2 nodes (fast reads, tolerates 3 node failures on read, only 1 on write).
   - Write-heavy: $W = 2, R = 4 \implies 2 + 4 = 6 > 5$. Writes wait for only 2 nodes (fast writes, tolerates 3 node failures on write, only 1 on read).

2. **What happens if $W = 2, R = 2$ with $N = 5$?**
   - $W + R = 4 \le 5$. A write to `{Node 1, Node 2}` and a read from `{Node 4, Node 5}` have **zero overlap**. The client can read stale data even when no nodes have failed.

3. **Edge Case Warning (Even with $W + R > N$):**
   Suppose $N = 3, W = 2, R = 2$ ($2 + 2 = 4 > 3$). Client A writes $x = 5$ to `{N1, N2}`, but **N2 crashes** before persisting, or a concurrent write $x = 6$ hits `{N2, N3}` using LWW with skewed clocks. A strict quorum guarantees *set intersection*, not linearizability on its own—concurrent writes or sloppy quorums can still return stale/divergent values without read-repair-before-return or consensus (Raft/Paxos).

---

## 7. Advantages, Disadvantages & Trade-Offs

### Advantages
- **High Read Scalability:** Adding followers scales read QPS nearly linearly for read-heavy workloads.
- **Fault Tolerance & High Availability:** Survives single-node, rack, or AZ failures via failover or quorum routing.
- **Geo-Locality:** Placing replicas near users cuts read latency dramatically.

### Disadvantages & Trade-Offs
- **Sync vs. Async Dilemma:** Synchronous replication guarantees durability ($RPO = 0$) but turns any follower outage or network spike into leader write latency/downtime. Asynchronous replication keeps writes fast but risks losing recent commits on leader crash.
- **Split-Brain Risk:** Automatic failover with unreliable failure detection (e.g., GC pauses or asymmetric network partitions) can elect two leaders. Mitigation requires **fencing tokens** and consensus (Raft/Paxos) with odd-sized quorums.
- **Conflict Resolution Complexity:** Multi-leader and leaderless setups push conflict handling (LWW data loss, CRDTs, or application-level merge) onto engineers.

---

## 8. Comparison Table

| Dimension | Single-Leader | Multi-Leader | Leaderless (Dynamo-style) |
| :--- | :--- | :--- | :--- |
| **Write Entry Point** | Single leader node | Any leader (e.g., per region) | Any $W$ of $N$ replicas |
| **Write Conflicts** | None (serialized at leader) | Yes (must resolve asynchronously) | Yes (concurrent writes resolved via LWW / CRDTs / sibling merge) |
| **Write Latency** | 1 RTT (async) or 1+ RTT (sync) | Low local RTT per region | Depends on $W$ slowest of $W$ replicas |
| **Read Consistency** | Strong on leader; eventual on async followers | Eventual across regions | Tunable via $W + R > N$ + read repair |
| **Failover Complexity** | High (election + fencing) | Medium (reroute to healthy leader) | Low (no leader; route around dead nodes) |
| **Typical Systems** | PostgreSQL, MySQL, MongoDB | CockroachDB (multi-region), CouchDB, Active-Active MySQL | Cassandra, Amazon DynamoDB, Riak |

---

## 9. Real-World Usage

- **PostgreSQL Streaming Replication:** Uses physical WAL shipping in asynchronous mode by default, or `synchronous_commit = remote_apply` for read-after-write guarantees across replicas. Logical replication (`pgoutput`) is used for zero-downtime major upgrades and CDC to Kafka.
- **MySQL InnoDB:** Uses binlog replication (row-based `binlog_format = ROW` is standard) and **GTIDs (Global Transaction Identifiers)** so followers can reliably resume from the exact transaction after a failover.
- **Apache Cassandra:** Leaderless ring with tunable consistency (`ONE`, `QUORUM`, `LOCAL_QUORUM`, `ALL`), Merkle-tree anti-entropy repair (`nodetool repair`), and hinted handoff.
- **Raft / Paxos-backed Databases (etcd, CockroachDB, TiKV, Spanner):** Use consensus-based replication per shard so every write commits on a strict majority quorum, eliminating split-brain and silent data loss on failover.

---

## 10. Common Misconceptions

1. **"Replication is a backup."**
   - *Reality:* Replication immediately propagates accidental `DROP TABLE` or `DELETE` statements to all replicas. You still need point-in-time recovery (PITR) backups and snapshots.
2. **"Adding read replicas scales writes too."**
   - *Reality:* In single-leader systems, *every* replica still must apply *every* write from the leader. Adding followers only scales reads; to scale writes, you must **shard/partition** the data.
3. **"$W + R > N$ guarantees linearizability."**
   - *Reality:* $W + R > N$ only ensures read/write replica overlap. Without read-before-write or consensus ordering, concurrent writes, clock skew (with LWW), or sloppy quorums can still violate linearizability.
4. **"Asynchronous replication never loses committed data."**
   - *Reality:* If the leader crashes before shipping its latest WAL/binlog entries to any follower and a follower is promoted, those committed transactions are lost (or become split-brain conflicts if the old leader rejoins).

---

## 11. Quick Revision

- **Why replicate:** Read scalability, fault tolerance (HA), and lower geographic read latency.
- **Single-leader:** Simple, conflict-free writes; sync gives durability at latency/availability cost, async gives speed at lag/data-loss risk.
- **Multi-leader:** Low-latency local writes across regions, but requires conflict resolution (LWW, CRDTs, custom merge).
- **Leaderless:** No single leader; uses tunable quorums ($W + R > N$), read repair, and Merkle-tree anti-entropy.
- **Lag anomalies:** Read-your-own-writes, monotonic reads, consistent prefix reads.
- **Failover danger:** Split-brain solved via majority consensus (Raft/Paxos) and fencing tokens.
- **1-Minute Spoken Interview Answer:** "Database replication stores copies of data across multiple nodes for high availability, read scaling, and lower geographic latency. In single-leader replication, one leader serializes all writes and streams logs to followers—synchronously for zero data loss at higher latency, or asynchronously for low latency with replication lag. Multi-leader allows writes in multiple regions but introduces write conflicts, while leaderless systems like Cassandra use quorums where $W + R > N$ ensures read-write overlap. Critically, replication is not a backup—destructive queries replicate immediately—and adding read replicas doesn't scale writes."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between synchronous and asynchronous replication?</summary>

- **Concise Answer (2–5 sentences):** In synchronous replication, the leader waits for at least one follower to confirm it has persisted the write before returning success to the client. In asynchronous replication, the leader commits locally and replies immediately, streaming changes to followers in the background. Sync guarantees zero data loss on leader failure ($RPO = 0$) at the cost of higher write latency and reduced availability, while async prioritizes low latency and availability at the risk of losing unshipped writes.
- **Go Deeper:** Most production relational systems use **semi-synchronous** replication (1 sync follower for durability, remaining followers async) so a single slow follower does not stall the entire cluster.
- **Likely Follow-Up:** *What happens in synchronous replication if the only sync follower goes offline?* — Writes block until it recovers or the leader degrades to async (losing strict durability).
- **Common Trap:** Saying synchronous replication makes reads strongly consistent on *all* followers—if only 1 of 3 followers is sync, the other 2 can still serve stale reads.
</details>

<details>
<summary>2. [Basic] Why doesn't adding read replicas scale write throughput in a single-leader database?</summary>

- **Concise Answer (2–5 sentences):** In single-leader replication, every write must still go through the single leader, and every follower must execute/apply that same write stream to stay in sync. Adding followers distributes read queries, not write work; in fact, more followers slightly increase the leader's network and replication overhead. To scale write throughput, you must partition (shard) the dataset across multiple leaders.
- **Go Deeper:** Write scaling requires horizontal partitioning (sharding) so different subsets of keys are owned by different leaders.
- **Likely Follow-Up:** *Can read replicas ever reduce write load on the leader?* — Indirectly, yes: offloading heavy read queries frees leader CPU and buffer pool I/O for writes, but it doesn't partition the write stream itself.
- **Common Trap:** Confusing **replication** (copying the same data) with **sharding** (splitting data across nodes).
</details>

<details>
<summary>3. [Basic] What is replication lag, and how do you solve "read-your-own-writes" inconsistency?</summary>

- **Concise Answer (2–5 sentences):** Replication lag is the delay between a write committing on the leader and appearing on an asynchronous follower. It breaks read-your-own-writes when a user updates their profile on the leader and immediately reads old data from a lagging follower. You solve it by routing reads of a user's own mutable data (or any read within a short window after a write, or by tracking the client's last-written LSN/timestamp) to the leader or an up-to-date follower.
- **Go Deeper:** PostgreSQL/MySQL drivers and proxies (e.g., ProxySQL, PgBouncer + LSN checks) can inspect the write's Log Sequence Number (LSN) and wait until a follower's replayed LSN $\ge$ the client's LSN before serving the read.
- **Likely Follow-Up:** *How does "monotonic reads" differ from "read-your-own-writes"?* — Monotonic reads ensures a user's consecutive reads never go backward in time (solved by pinning the user to one replica).
- **Common Trap:** Routing *all* reads to the leader to fix it—that defeats the purpose of read replicas.
</details>

<details>
<summary>4. [Intermediate] Explain how $W + R > N$ works in leaderless replication and what its limitations are.</summary>

- **Concise Answer (2–5 sentences):** With $N$ replicas per key, if every write must succeed on $W$ replicas and every read queries $R$ replicas, the pigeonhole principle guarantees at least one replica in the read set has the latest write whenever $W + R > N$. The client compares versions/timestamps from the $R$ responses and returns the newest value. However, this only guarantees set overlap—sloppy quorums, concurrent writes with clock-skewed Last-Write-Wins, or failing nodes before read-repair can still cause stale or lost updates.
- **Go Deeper:** Tuning $(W, R)$ lets you optimize for read-heavy ($W=N, R=1$) or write-heavy ($W=1, R=N$) workloads, though extreme settings lose fault tolerance if any single node is down.
- **Likely Follow-Up:** *What are read repair and anti-entropy?* — Read repair fixes stale replicas lazily during a read; anti-entropy (using Merkle trees) syncs replicas in the background even for cold keys.
- **Common Trap:** Claiming $W + R > N$ provides linearizability—without consensus or synchronous read-repair before returning, two consecutive reads can still observe non-linearizable anomalies.
</details>

<details>
<summary>5. [Intermediate] What is split-brain during failover, and how do systems prevent it?</summary>

- **Concise Answer (2–5 sentences):** Split-brain occurs when a network partition or long GC pause causes followers to believe the leader is dead and elect a new leader, while the old leader is still alive and accepting writes. Both leaders diverge, causing silent data corruption when the partition heals. Systems prevent it using majority-quorum consensus (Raft/Paxos) for leader election and **fencing tokens** (monotonically increasing epoch numbers) that storage/clients reject if presented by a stale leader.
- **Go Deeper:** STONITH ("Shoot The Other Node In The Head") is a hardware/cloud-API fencing mechanism that powers off or revokes network/disk access from the deposed leader.
- **Likely Follow-Up:** *Why do consensus clusters almost always use an odd number of nodes (3, 5, 7)?* — An even number like 4 has the same fault tolerance as 3 (both tolerate 1 failure: majority of 4 is 3, majority of 3 is 2) while adding extra network overhead and tie-vote risk.
- **Common Trap:** Thinking timeouts alone prevent split-brain—timeouts cannot distinguish a dead node from a slow network.
</details>

<details>
<summary>6. [Intermediate] Compare statement-based, physical WAL-based, and row-based (logical) replication.</summary>

- **Concise Answer (2–5 sentences):** Statement-based replication ships raw SQL statements, which is compact but breaks on non-deterministic functions like `NOW()` or `UUID()`. Physical WAL-based replication ships exact disk-page byte changes, making it fast and exact, but it requires identical engine versions and architectures. Row-based (logical) replication ships the actual inserted/updated/deleted row values, avoiding non-determinism and enabling cross-version upgrades and CDC pipelines, at the cost of larger log volume for bulk updates.
- **Go Deeper:** In MySQL, `UPDATE big_table SET flag = 1` is 1 line in statement format but millions of row events in row format; yet `ROW` is the default because correctness outweighs log size.
- **Likely Follow-Up:** *How does CDC (Change Data Capture) tools like Debezium work?* — They tap into the database's logical/row-based replication stream (PostgreSQL logical decoding or MySQL binlog) to publish row changes to Kafka.
- **Common Trap:** Assuming physical WAL replication allows replicating only a single table—physical logs apply to the entire cluster/tablespace; selective replication requires logical replication.
</details>

<details>
<summary>7. [Advanced] Why is Last-Write-Wins (LWW) dangerous for conflict resolution, and what are the alternatives?</summary>

- **Concise Answer (2–5 sentences):** LWW resolves concurrent writes by keeping the one with the highest wall-clock timestamp and silently discarding all others. Because physical clocks across servers drift (NTP skew, leap seconds), a slightly earlier write on a fast clock can overwrite a genuinely later write, causing silent data loss even when writes don't overlap logically. Alternatives include **CRDTs** (Conflict-Free Replicated Data Types) for counters/sets, **version vectors** to preserve concurrent siblings for application-level merge, or avoiding multi-leader writes via consensus.
- **Go Deeper:** Even with Google's TrueTime (atomic clocks + GPS bounding uncertainty $\epsilon$), Spanner waits out $2\epsilon$ rather than trusting raw timestamps blindly.
- **Likely Follow-Up:** *Give an example of a CRDT.* — A Grow-Only Counter (`G-Counter`) or `PN-Counter` where each replica increments its own slot and the total is the sum of all slots, making merges associative, commutative, and idempotent.
- **Common Trap:** Thinking NTP keeps server clocks synchronized tightly enough for LWW to be safe—NTP skew of 10–100 ms easily exceeds network RTTs in a datacenter.
</details>

<details>
<summary>8. [Advanced] How does a Merkle tree optimize anti-entropy repair between two replicas?</summary>

- **Concise Answer (2–5 sentences):** A Merkle tree is a binary hash tree where leaves are hashes of individual key-value pairs (or key buckets) and internal nodes are hashes of their children. Two replicas exchange only their root hashes first; if they match, the entire dataset is identical in $O(1)$ message size. If they differ, they recursively compare child hashes down only the differing branches, locating mismatched keys in $O(\log K)$ round-trips instead of transferring the full dataset.
- **Go Deeper:** Cassandra builds Merkle trees per token range during `nodetool repair`. Because hashing is expensive on huge datasets, implementations bucket ranges rather than creating one leaf per key.
- **Likely Follow-Up:** *What happens if two replicas have different partition/token-range boundaries?* — Their Merkle tree structures won't align, which is why repair runs per shared virtual-node (vnode) token range.
- **Common Trap:** Confusing Merkle trees (background anti-entropy) with read repair (on-the-fly repair during client reads).
</details>

---

## 13. Practice Problems with Solutions

### Problem 1: Quorum Availability & Fault Tolerance
A cluster uses $N = 7$ replicas for a critical configuration store.
1. If you choose $W = 5, R = 3$, how many simultaneous node failures can **writes** tolerate? How many can **reads** tolerate?
2. Is $W = 5, R = 3$ a strict quorum?
3. If 3 nodes go down during a network partition, can the system still serve reads and writes?

<details>
<summary>Solution</summary>

1. **Write fault tolerance:** $N - W = 7 - 5 = 2$ node failures. **Read fault tolerance:** $N - R = 7 - 3 = 4$ node failures.
2. **Strict quorum check:** $W + R = 5 + 3 = 8 > 7 = N$. Yes, it is a strict quorum.
3. **With 3 nodes down:** Only $7 - 3 = 4$ nodes remain reachable. Reads ($R = 3 \le 4$) **succeed**, but writes ($W = 5 > 4$) **fail** (unless sloppy quorum is enabled, which sacrifices strict consistency).

</details>

### Problem 2: Diagnosing a Replication Anomaly
An e-commerce app uses 1 PostgreSQL Leader and 2 async Read Replicas (Replica A with 20 ms lag, Replica B with 800 ms lag).
1. A customer places an order (hits Leader), is redirected to `/orders` (load-balanced to Replica B), and sees "No orders found." Which anomaly is this, and what is the cleanest fix?
2. The customer refreshes `/orders` twice: the first refresh hits Replica A (shows the order), and the second refresh hits Replica B (order disappears!). Which anomaly is this, and how do you fix it?

<details>
<summary>Solution</summary>

1. **Read-Your-Own-Writes Violation.** Fix: Either route the user's `/orders` reads to the Leader for a short window (e.g., 2 seconds) after a write, or pass the commit LSN in the session/cookie and only allow replicas with `replay_lsn >= commit_lsn` to serve that request.
2. **Monotonic Reads Violation.** Fix: Pin the user's session (via user ID hash) to a single consistent replica so their read view never jumps backward to a more lagging node.

</details>

---

## 14. Further Reading
- [Martin Kleppmann — Designing Data-Intensive Applications, Chapter 5: Replication](https://dataintensive.net/)
- [PostgreSQL Documentation — High Availability, Load Balancing, and Replication](https://www.postgresql.org/docs/current/high-availability.html)
- [MySQL Documentation — Replication](https://dev.mysql.com/doc/refman/8.0/en/replication.html)
- [Apache Cassandra Documentation — Dynamo Architecture & Tunable Consistency](https://cassandra.apache.org/doc/latest/cassandra/architecture/dynamo.html)

---
**Navigation:** Previous: — | [Module Index](./README.md) | [Next: Partitioning & Sharding](./01-partitioning-and-sharding.md)
