# CAP Theorem & Consistency Models

> **Summary:** The CAP theorem states that during a network partition, a distributed data store must choose between returning consistent data (CP) or remaining available for every request (AP).

| Attribute | Details |
| :--- | :--- |
| **Subject** | System Design |
| **Level** | Intermediate |
| **Prerequisites** | [Databases at Scale](./03-databases-at-scale.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 25–30 min |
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
Formulated by Eric Brewer and proven by Gilbert & Lynch, the **CAP Theorem** states that a distributed system can simultaneously guarantee at most two of three properties—and because network partitions (`P`) are unavoidable in real networks, the real design choice is between **CP** and **AP**:
- **Consistency (Linearizability):** Every read receives the most recent write or an error.
- **Availability:** Every request to a non-failing node receives a non-error response (without guaranteeing it contains the latest write).
- **Partition Tolerance:** The system continues to operate despite arbitrary message loss or network splits between nodes.

**PACELC** extends CAP: *if* there is a Partition (`P`), choose `A` or `C`; *else* (`E`, normal operation), choose between Latency (`L`) and Consistency (`C`).

---

## 2. Why It Exists
1. **Network Failures Are Inevitable:** Cables get cut, switches drop packets, and garbage collection pauses mimic dead nodes. A distributed system *must* tolerate partitions (`P`).
2. **Design Alignment:** Banking ledgers cannot return stale balances (choose `CP`), whereas social media feeds or shopping carts prefer staying online even if a replica is slightly behind (choose `AP`).
3. **Latency vs. Consistency in Normal Times:** Even without partitions, waiting for synchronous cross-region replication adds latency—explaining why many systems choose `PA/EL` (eventual consistency for speed).

---

## 3. Intuition & Analogy
Imagine two branch offices of a bank (`Node A` and `Node B`) that normally sync balances over a phone line:
- Suddenly, a storm cuts the phone line (**Network Partition**).
- A customer walks into `Branch B` and tries to withdraw $100:
  - **CP Choice:** `Branch B` says, *"Sorry, I can't reach Branch A to verify you didn't already withdraw it there—transaction refused."* (Consistent, but unavailable on `Branch B`).
  - **AP Choice:** `Branch B` says, *"Sure, here's $100 based on my local ledger; we'll reconcile with Branch A when the phone line comes back."* (Available, but risks temporary inconsistency/overdraft).

---

## 4. How It Works

```mermaid
flowchart TD
    P["Network Partition Occurs (Node A cannot reach Node B)"]
    P -->|"Choose Consistency (CP)"| CP["Reject writes/reads on minority side"]
    P -->|"Choose Availability (AP)"| AP["Both sides accept reads/writes locally"]
    CP --> CP_Result["Zero stale reads, partial downtime"]
    AP --> AP_Result["100% uptime, must reconcile conflicts later"]
```

### Consistency Spectrum (Strongest to Weakest)
1. **Linearizability (Strong Consistency):** All clients see a single global timeline of writes; once a write completes, all subsequent reads see it.
2. **Sequential Consistency:** Operations appear in the same order to all nodes, though not necessarily matching real-time wall clock.
3. **Causal Consistency:** Causally related operations (e.g., question then answer) are seen in order by everyone; concurrent unrelated writes may appear in different orders.
4. **Eventual Consistency:** If no new writes occur, all replicas eventually converge to the same value.

### Quorum Reads & Writes ($R + W > N$)
In leaderless Dynamo-style stores with $N$ replicas, write quorum $W$, and read quorum $R$:
- If $W + R > N$, the read set and write set overlap by at least one node, enabling strong quorum consistency (e.g., $N=3, W=2, R=2$).
- If $W + R \le N$ (e.g., $N=3, W=1, R=1$), latency is minimal, but reads may be stale.

---

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Linearizability** | Strongest single-object consistency; reads always reflect the latest completed write. |
| **Eventual Consistency** | Replicas may temporarily diverge but converge once writes stop and sync completes. |
| **Network Partition** | Communication breakdown splitting a cluster into isolated subgroups. |
| **PACELC Theorem** | Extends CAP: Partition -> A/C; Else -> Latency vs Consistency. |
| **Quorum ($R + W > N$)** | Overlapping read/write replica counts ensuring at least one node has the latest write. |
| **Sloppy Quorum / Hinted Handoff** | Allowing writes to temporary fallback nodes during partitions to preserve availability. |
| **Conflict Resolution** | Reconciling divergent AP writes via Last-Write-Wins (LWW), Vector Clocks, or CRDTs. |

---

## 6. Worked Example / Numerical
**Scenario:** A distributed key-value cluster has $N = 5$ replicas across 5 racks.
- **Configuration A (Strong Quorum):** $W = 3, R = 3$.
  - $W + R = 6 > 5$ (overlap of at least $6 - 5 = 1$ node).
  - *Fault tolerance:* Can lose up to $5 - 3 = 2$ nodes and still serve both reads and writes!
- **Configuration B (Fast Reads, Durable Writes):** $W = 4, R = 2$.
  - $W + R = 6 > 5$ (still overlaps!).
  - Reads only wait for 2 fastest replicas (lower read latency), but writes fail if $>1$ node is down.
- **Configuration C (Eventual / AP):** $W = 1, R = 1$.
  - $W + R = 2 \le 5$.
  - Survives up to 4 node failures with lowest latency, but reads can easily return stale values.

---

## 7. Advantages, Disadvantages & Trade-Offs
| Choice | Advantages | Disadvantages |
| :--- | :--- | :--- |
| **CP (e.g., Raft/Paxos, HBase, Zookeeper)** | No stale reads or lost updates; simpler application logic. | Minority partition rejects requests (reduced availability). |
| **AP (e.g., Cassandra, DynamoDB default)** | High uptime; low latency; survives multi-AZ splits. | Application must tolerate stale reads and resolve write conflicts. |

---

## 8. Comparison Table
| System | CAP / PACELC Classification | Default Consistency | Conflict / Coordination Mechanism |
| :--- | :--- | :--- | :--- |
| **ZooKeeper / etcd** | CP / PC/EC | Linearizable | Raft / Zab consensus |
| **Google Spanner** | CP / PC/EC | External consistency | Paxos + TrueTime |
| **PostgreSQL (Sync)** | CP / PC/EC | Strong (single primary) | Synchronous WAL replication |
| **Cassandra** | AP / PA/EL | Tunable (Eventual default) | Quorum + LWW / Read Repair |
| **DynamoDB** | AP (tunable) / PA/EL | Eventual (Strong optional) | Paxos per partition, tunable reads |

---

## 9. Real-World Usage
- **CP for Metadata & Money:** Distributed locks (etcd/ZooKeeper), inventory counts, and payment ledgers use CP consensus so two users never buy the last seat or double-spend.
- **AP for Feeds, Carts & Metrics:** E-commerce shopping carts (Amazon Dynamo paper), user activity logs, and social likes prioritize availability—a temporary duplicate or 1-second lag is far better than showing a "Site Down" error.
- **Read-Your-Own-Writes + Eventual Consistency:** Most web apps use eventual consistency globally while routing a user's own session to see their immediate writes.

---

## 10. Common Misconceptions
1. **"You can build a CA distributed database."**
   - *Reality:* Network partitions (`P`) are a fact of physics, not a tunable knob. A "CA" system only exists on a single non-distributed node; any networked cluster must pick CP or AP when partitioned.
2. **"CAP's 'C' is the same as ACID's 'C'."**
   - *Reality:* ACID Consistency means preserving database invariants (foreign keys, non-negative balance); CAP Consistency specifically means **linearizability** across distributed replicas.
3. **"CP systems are unavailable all the time."**
   - *Reality:* CP systems are only unavailable on the *minority* side *during* an active network partition. During normal operation, they are both consistent and available.

---

## 11. Quick Revision
- **CAP:** Under a network partition (`P`), choose **Consistency** (`CP`) or **Availability** (`AP`).
- **PACELC:** Even without partitions (`E`), trade off **Latency** (`L`) vs. **Consistency** (`C`).
- **Quorum:** $R + W > N$ guarantees read/write overlap for strong consistency.
- **Consistency levels:** Linearizable > Sequential > Causal > Eventual.
- **Conflict resolution in AP:** Last-Write-Wins (timestamps), Vector Clocks, or CRDTs.
- **1-Minute Spoken Interview Answer:** "The CAP theorem says that when a network partition happens in a distributed system, you must choose between Consistency—returning only the latest data or an error—and Availability—always returning a response even if it might be stale. Because partitions are unavoidable, real systems are either CP like etcd and Spanner, or AP like Cassandra. PACELC extends this by noting that even during normal operation without partitions, systems still trade off latency against consistency."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Explain the CAP theorem and why "CA" is not a practical option for distributed systems.</summary>

- **Concise Answer (2–5 sentences):** The CAP theorem states that a distributed data store can provide at most two of Consistency (linearizability), Availability, and Partition Tolerance. Because network partitions—dropped packets, switch failures, or AZ splits—are unavoidable in distributed networks, Partition Tolerance (`P`) is mandatory. Therefore, systems must choose between CP (sacrifice availability during a partition) and AP (serve potentially stale data during a partition).
- **Go Deeper:** A single-node RDBMS is sometimes called "CA" because it has no network between replicas, so it never partitions—but the moment you replicate it over a network, CAP applies.
- **Likely Follow-Up:** *What does "Available" mean strictly in CAP?* Answer: Every non-failing node must return a non-error response—not just "99.9% uptime," literally 100% of reachable nodes respond.
- **Common Trap:** Saying "we use a CA database like MySQL"—a single MySQL server isn't distributed, and a replicated MySQL cluster is either CP (sync) or AP/async.
</details>

<details>
<summary>2. [Basic] What is the difference between strong consistency and eventual consistency?</summary>

- **Concise Answer (2–5 sentences):** Strong consistency (linearizability) guarantees that once a write completes, every subsequent read from any client returns that new value (or a newer one). Eventual consistency guarantees only that if writes stop, all replicas will converge to the same value over time—so reads right after a write may return stale data.
- **Go Deeper:** Strong consistency simplifies app code but adds cross-node coordination latency and reduces availability during partitions. Eventual consistency gives sub-millisecond local reads/writes at the cost of handling stale reads or concurrent write conflicts.
- **Likely Follow-Up:** *Give an example where eventual consistency is totally fine, and one where it's dangerous.* Answer: Fine for video view counts or social feeds; dangerous for bank account withdrawals or concert ticket seat reservations.
- **Common Trap:** Confusing "eventual consistency" with "data loss"—eventually consistent systems still persist data durably, they just converge asynchronously.
</details>

<details>
<summary>3. [Intermediate] What is the PACELC theorem and why is it more useful than CAP in interviews?</summary>

- **Concise Answer (2–5 sentences):** PACELC extends CAP by stating: if there is a Partition (`P`), trade off Availability (`A`) vs. Consistency (`C`); **Else** (`E`, normal operation), trade off Latency (`L`) vs. Consistency (`C`). It is more useful because partitions are rare, whereas the latency-vs-consistency trade-off affects every single request in production.
- **Go Deeper:** For example, DynamoDB/Cassandra are `PA/EL` (choose availability on partition, low latency normally), whereas Spanner/ZooKeeper are `PC/EC` (always choose consistency, paying consensus latency on every write).
- **Likely Follow-Up:** *Can a system be `PA/EC`?* Answer: Yes—MongoDB with default settings can be configured to prefer consistency normally (`EC`) while falling back or allowing stale reads under specific configurations.
- **Common Trap:** Only discussing CAP during partitions and ignoring the everyday cross-region replication latency cost.
</details>

<details>
<summary>4. [Intermediate] How does quorum math ($R + W > N$) work in leaderless databases?</summary>

- **Concise Answer (2–5 sentences):** With $N$ replicas, a write succeeds after $W$ nodes acknowledge it, and a read queries $R$ nodes (returning the newest version). If $W + R > N$, the read set and write set are guaranteed to overlap by at least one node, ensuring the reader sees the latest write.
- **Go Deeper:** For example, with $N=3, W=2, R=2$, any 2 nodes written and any 2 nodes read must share at least $2+2-3 = 1$ node. Note that this alone doesn't guarantee strict linearizability during concurrent writes unless paired with read repair or version checks.
- **Likely Follow-Up:** *What if $W=3, R=1$?* Answer: Reads are super fast (1 node), but if even 1 of the 3 nodes is down, all writes fail!
- **Common Trap:** Assuming $R + W > N$ automatically prevents all race conditions without synchronized clocks or conflict resolution.
</details>

<details>
<summary>5. [Intermediate] How do AP systems resolve conflicting writes that happen during a partition?</summary>

- **Concise Answer (2–5 sentences):** AP systems resolve conflicts using Last-Write-Wins (LWW) via timestamps, Vector Clocks (tracking causality and returning siblings to the client to merge), or CRDTs (Conflict-free Replicated Data Types) that mathematically merge without coordination.
- **Go Deeper:** LWW is simple (used by Cassandra) but can silently drop writes if node clocks drift due to NTP skew. Vector clocks preserve both conflicting versions (like Amazon's classic shopping cart merging items) so no data is lost.
- **Likely Follow-Up:** *Give an example of a CRDT.* Answer: A distributed like counter (`G-Counter` or `PN-Counter`) where each node tracks its own increments and total count is the sum across nodes.
- **Common Trap:** Relying on wall-clock timestamps (`Date.now()`) across distributed servers without recognizing clock drift.
</details>

<details>
<summary>6. [Intermediate] What is Causal Consistency, and when is it a sweet spot?</summary>

- **Concise Answer (2–5 sentences):** Causal consistency ensures that operations that are causally related (e.g., posting a comment and then someone replying to it) are seen by every node in that exact order, while unrelated concurrent operations can appear in any order. It is the strongest consistency model that remains achievable with high availability during partitions.
- **Go Deeper:** A classic violation without causal consistency: Alice posts "I found my wallet!" and Bob replies "Great!"—a reader with stale replicas might see "Great!" before Alice's post. Causal tracking (e.g., Lamport/vector timestamps) prevents this without global locks.
- **Likely Follow-Up:** *Does linearizability imply causal consistency?* Answer: Yes, linearizability is strictly stronger than causal consistency.
- **Common Trap:** Thinking you need full global linearizability just to keep comment threads in order.
</details>

<details>
<summary>7. [Advanced] Why does Consensus (Raft/Paxos) require an odd number of nodes like 3 or 5?</summary>

- **Concise Answer (2–5 sentences):** Consensus algorithms require a strict majority ($\lfloor N/2 \rfloor + 1$) to elect a leader or commit a write. With 4 nodes, a majority is 3—meaning you can only tolerate 1 failure, the exact same fault tolerance as 3 nodes (majority 2) but with higher cost and risk of a 2-2 tie!
- **Go Deeper:** Similarly, 5 nodes tolerate 2 failures (majority 3), whereas 6 nodes require majority 4 and still only tolerate 2 failures.
- **Likely Follow-Up:** *Why not use 7 or 9 nodes for even higher fault tolerance?* Answer: Larger quorums increase network chatter and write latency; 3 or 5 nodes is the sweet spot for almost all clusters.
- **Common Trap:** Thinking 4 nodes tolerate 2 failures (a 2-2 split leaves neither side with a majority).
</details>

<details>
<summary>8. [Advanced] Compare "ACID Consistency" vs. "CAP Consistency."</summary>

- **Concise Answer (2–5 sentences):** ACID Consistency means a transaction moves the database from one valid state to another, respecting all schema constraints, triggers, and invariants (e.g., total money conserved). CAP Consistency means **linearizability**: every read across distributed replicas sees the most recent completed write.
- **Go Deeper:** A distributed system can be CAP-consistent (linearizable key-value store) yet lack multi-row ACID transactions, or vice versa (single-node ACID DB with async read replicas is not CAP-consistent).
- **Likely Follow-Up:** *Which property in ACID corresponds closest to CAP Consistency?* Answer: Isolation (specifically Strict Serializability combines ACID Serializability with CAP Linearizability).
- **Common Trap:** Saying "NoSQL isn't consistent because it doesn't have ACID"—when discussing CAP, consistency strictly means linearizability.
</details>

---

## 13. Practice Problems with Solutions

1. **Problem:** A cluster has $N = 7$ replicas. You want to tolerate up to 2 node failures for both reads and writes while maintaining quorum overlap ($R + W > N$). What should $W$ and $R$ be?
   - **Solution:**
     - To tolerate 2 failures, both $W \le 5$ and $R \le 5$.
     - Balanced quorum: $W = 4, R = 4$ ($4 + 4 = 8 > 7$, tolerates $7 - 4 = 3$ failures!).
     - Or write-optimized: $W = 3, R = 5$ ($3 + 5 = 8 > 7$, tolerates 4 write failures and 2 read failures).

2. **Problem:** A bank transfers $500 between two accounts across two data centers (US-East and EU-West, 80 ms RTT). Under PACELC, why can't a strictly consistent transfer complete in 5 ms?
   - **Solution:** Under PACELC's `EC` (Else Consistency) branch, committing a linearizable/serializable distributed transaction requires at least one cross-DC consensus round-trip ($\ge 80\text{ ms}$) before acknowledging the client.

---

## 14. Further Reading
- [Designing Data-Intensive Applications — Chapter 9 (Consistency and Consensus)](https://dataintensive.net/)
- [CAP Twelve Years Later: How the "Rules" Have Changed — Eric Brewer](https://www.infoq.com/articles/cap-twelve-years-later-how-the-rules-have-changed/)
- [Jepsen — Consistency Models](https://jepsen.io/consistency)

---
**Navigation:** [Previous: Databases at Scale](./03-databases-at-scale.md) | [Module Index](./README.md) | [Next: Message Queues & Async Processing](./05-message-queues.md)
