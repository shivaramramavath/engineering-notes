# CAP Theorem & PACELC

> **Summary:** The CAP theorem proves a distributed data store cannot simultaneously guarantee linearizability (CAP "C") and 100% availability ("A") during a network partition ("P"), while PACELC extends CAP to capture the latency-vs-consistency trade-off during normal operation.

| Attribute | Details |
| :--- | :--- |
| **Subject** | DBMS |
| **Level** | Intermediate |
| **Prerequisites** | [Replication](./00-replication.md), [Partitioning & Sharding](./01-partitioning-and-sharding.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 20–30 min |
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

The **CAP Theorem** (conjectured by Eric Brewer in 2000, proved by Seth Gilbert and Nancy Lynch in 2002) states that a distributed data store with shared mutable state can simultaneously guarantee at most two of the following three properties:
- **C — Consistency (Linearizability / Atomic Consistency):** Every read receives the most recent write or an error. **Crucial distinction:** CAP "C" is *linearizability* (single-copy semantics across replicas), **NOT** ACID "C" (application-defined data invariants like `balance >= 0` or foreign-key integrity).
- **A — Availability:** Every request received by a *non-failing* node must result in a non-error response (without guaranteeing it contains the most recent write).
- **P — Partition Tolerance:** The system continues to operate despite arbitrary message loss or delay (network partitions) between nodes.

Because real networks **always** experience partitions ($P$ is unavoidable), the real CAP choice during a partition is **CP** (preserve linearizability by rejecting/blocking requests on the minority side) vs. **AP** (keep answering everywhere, accepting stale reads or divergent writes).

**PACELC** (Daniel Abadi, 2012) extends CAP to normal, partition-free operation:
> If there is a **P**artition, trade off **A**vailability vs. **C**onsistency; **E**lse (normal operation), trade off **L**atency vs. **C**onsistency.

---

## 2. Why It Exists

Distributed systems engineers needed a formal impossibility boundary to stop promising "zero-latency, always-available, strongly consistent global databases." CAP explains why network partitions force a binary choice between returning an error (CP) and returning potentially stale data (AP). PACELC exists because CAP says *nothing* about normal operation (when there is no partition)—yet synchronous replication still pays a latency penalty even when the network is healthy.

---

## 3. Intuition & Analogy

Imagine two bank branches (**Node A** and **Node B**) that both hold a copy of Alice's $100 account ledger, connected by a phone line:
- **Normal operation:** Alice deposits $50 at Node A. If Node A waits on the phone for Node B to write down "$150" before handing Alice a receipt, the deposit is **consistent** but has higher **latency** (**EC** in PACELC). If Node A hands over the receipt immediately and calls Node B later, latency is low (**EL**), risking stale reads at Node B.
- **The phone line is cut (Partition $P$):** Bob walks into Node B and asks for Alice's balance.
  - **CP choice:** Node B says *"Sorry, the phone line is down, I cannot verify the latest balance—please try again later"* (sacrifices Availability to preserve Linearizability).
  - **AP choice:** Node B says *"My ledger says $100"* (stays Available, sacrifices Linearizability because Alice already deposited $50 at Node A).

---

## 4. How It Works

### 4.1 Decision Tree: CAP and PACELC

```mermaid
flowchart TD
    Start[Distributed Request] --> P{"Network Partition (P)?"}
    P -->|Yes| CAP{"Choose CP or AP"}
    CAP -->|CP| CP["Reject / block minority side (Linearizable, Unavailable on minority)"]
    CAP -->|AP| AP["Serve from any reachable node (Available, Stale / Divergent)"]
    P -->|No - Else| E{"PACELC: Choose EL or EC"}
    E -->|EL| EL["Ack locally, replicate async (Low Latency, Eventual Consistency)"]
    E -->|EC| EC["Replicate sync / quorum before ACK (Higher Latency, Linearizable)"]
```

### 4.2 Why "CA" Doesn't Exist in Distributed Systems
A "CA" system would guarantee both Linearizability and 100% Availability *only if* network partitions never occurred. Over any real network (switches, NICs, fiber cuts, long GC pauses), packets can be delayed or dropped arbitrarily. Therefore, a single-node database is "CA" (no distributed network between replicas), whereas any distributed database must tolerate $P$ and choose **CP** or **AP** during a partition.

---

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **Linearizability (CAP "C")** | Single-copy consistency: once a write completes, every subsequent read across any node sees that write (or a newer one). |
| **ACID Consistency (Contrast)** | Database invariant preservation (constraints, triggers, foreign keys) across a transaction—unrelated to CAP's "C". |
| **Availability (CAP "A")** | Every non-failing node returns a non-error response to every request (even if partitioned from other nodes). |
| **Partition Tolerance (P)** | System continues functioning when network messages between nodes are dropped or arbitrarily delayed. |
| **CP System** | Chooses linearizability over availability during a partition (e.g., etcd, ZooKeeper, Spanner, HBase). |
| **AP System** | Chooses availability over linearizability during a partition (e.g., Cassandra with `ONE`, DynamoDB default reads, CouchDB). |
| **PACELC** | Framework modeling both partition behavior (**P** $\to$ **A** vs **C**) and normal-state behavior (**E** $\to$ **L** vs **C**). |

---

## 6. Worked Example / Numerical

### Problem: Classifying a 3-Node Consensus Cluster Under Partition
Consider a 3-node Raft cluster (`N1`, `N2`, `N3`) storing distributed locks (`etcd`), where `N1` is the current leader. A network partition isolates `N3` from `{N1, N2}`.

1. **Client writes `lock_owner = "svc-A"` to `N1`:**
   - `N1` replicates to `N2`. Majority quorum is $\lfloor 3/2 \rfloor + 1 = 2$ nodes.
   - `{N1, N2}` has 2 nodes $\ge$ quorum $\implies$ **Write commits**!
2. **Client reads `lock_owner` from isolated `N3`:**
   - If `N3` answered locally from its stale log, it would violate linearizability (CAP "C").
   - Because `etcd` is **CP**, `N3` (or a linearizable read requiring a leader heartbeat quorum) cannot reach a majority and **returns an error / times out**.
3. **What if the partition splits `N1` alone vs. `{N2, N3}`?**
   - `N1` loses majority quorum and steps down (rejects new writes).
   - `{N2, N3}` elects a new leader (say `N2`) and continues serving reads and writes.
   - **Takeaway:** "CP" does *not* mean the entire cluster goes down during a partition—only the **minority** side becomes unavailable, while the **majority** partition remains both consistent and available!

---

## 7. Advantages, Disadvantages & Trade-Offs

### Advantages of CAP & PACELC Frameworks
- **Clear Architecture Vocabulary:** Forces teams to explicitly decide whether stale reads or rejected requests are more acceptable for each microservice.
- **Per-Operation Tuning:** Modern systems let you choose per query (e.g., Cassandra `QUORUM` for payments = **PC/EC**, `ONE` for view counts = **PA/EL**).

### Disadvantages & Trade-Offs
- **CAP Is Overly Binary:** Real systems have partial degradation, tunable quorums, and bounded staleness rather than pure "C" or "A".
- **Latency Cost of EC:** Choosing strong consistency in normal operation (**EC**) requires cross-node/cross-AZ round-trips on every write (and often every linearizable read), adding 1–100+ ms depending on geography.

---

## 8. Comparison Table

| System | CAP Class | PACELC Class | Why |
| :--- | :--- | :--- | :--- |
| **etcd / ZooKeeper** | CP | PC/EC | Raft/ZAB requires majority quorum for writes and linearizable reads. |
| **Google Spanner / CockroachDB** | CP | PC/EC | Raft/Paxos consensus + TrueTime/HLC; rejects minority partition writes. |
| **Apache Cassandra (default `ONE`)** | AP | PA/EL | Any reachable node serves reads/writes; async anti-entropy reconciles later. |
| **Amazon DynamoDB (default)** | AP (tunable) | PA/EL (tunable) | Eventual reads are PA/EL; `ConsistentRead=true` shifts reads toward PC/EC. |
| **MongoDB (default `w:majority`, primary reads)** | CP | PC/EC | Minority primary steps down; writes require majority ACK. |
| **Single-Node PostgreSQL** | "CA" (non-distributed) | N/A (single node) | No network partition between replicas; fails completely if the node dies. |

---

## 9. Real-World Usage

- **Financial Ledgers, Inventory Locks, Auth Tokens (CP / PC-EC):** Returning a stale balance or granting the same lock twice causes double-spending or split-brain corruption. Systems prefer rejecting requests on an isolated minority node (`503 Service Unavailable`) over serving stale data.
- **Shopping Carts, Social Feeds, Telemetry, DNS Caching (AP / PA-EL):** Slightly stale likes, view counts, or cached DNS records are harmless, whereas downtime directly loses revenue or breaks user experience.
- **Hybrid Per-Endpoint Choice:** An e-commerce site uses **AP (PA/EL)** for the product catalog and recommendations, and **CP (PC/EC)** for checkout and payment capture.

---

## 10. Common Misconceptions

1. **"CAP's 'C' is the same as ACID's 'C'."**
   - *Reality:* **Completely different concepts.** ACID "C" means preserving application invariants (`NOT NULL`, `FOREIGN KEY`, `total_debits == total_credits`). CAP "C" means **linearizability** (every read sees the latest write across replicas).
2. **"You can pick 'CA' for a distributed database."**
   - *Reality:* Network partitions are physical realities, not a configuration flag you can turn off. Choosing "CA" simply means your system hasn't been tested under a network partition (and will silently become AP or CP—or corrupt data—when one hits).
3. **"A CP system shuts down completely during any network partition."**
   - *Reality:* In a 3-node or 5-node cluster, only the **minority** side of the partition loses availability; the **majority** side continues serving both reads and writes.
4. **"CAP tells you everything about database performance."**
   - *Reality:* CAP says nothing about latency when there is *no* partition. That is why **PACELC** is needed.

---

## 11. Quick Revision

- **CAP Theorem:** Under a network partition ($P$), a distributed store must choose **CP** (linearizability) or **AP** (availability).
- **CAP "C" $\ne$ ACID "C":** CAP "C" is **linearizability** (latest write visibility); ACID "C" is **invariant/constraint validity**.
- **P is mandatory:** Distributed networks always partition eventually, so "CA" does not exist for distributed systems.
- **PACELC:** **P**artition $\to$ **A** vs **C**; **E**lse $\to$ **L**atency vs **C**onsistency.
- **Majority vs. Minority:** CP systems keep the majority partition available and block only the minority partition.
- **1-Minute Spoken Interview Answer:** "The CAP theorem states that during a network partition, a distributed database must choose between linearizability—meaning every read sees the latest write—and availability, meaning every reachable node responds without error. Crucially, CAP's Consistency is linearizability across replicas, not ACID's Consistency of schema invariants. Because network partitions are unavoidable in distributed systems, 'CA' isn't a real distributed option, so systems are either CP like etcd and Spanner, or AP like Cassandra. PACELC extends this by noting that even when there's no partition, systems still trade off normal-case latency against consistency—either replicating asynchronously for speed (EL) or synchronously for freshness (EC)."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between "C" in CAP and "C" in ACID?</summary>

- **Concise Answer (2–5 sentences):** CAP "C" stands for **linearizability** (atomic consistency): once a write completes on one replica, every subsequent read on any replica must return that value or a newer one. ACID "C" stands for **database invariant consistency**: a transaction moves the database from one valid state to another, respecting constraints like `CHECK`, `UNIQUE`, and foreign keys. A database can be 100% ACID-consistent on a single node while offering zero CAP linearizability if async replicas lag behind.
- **Go Deeper:** CAP is a *distributed systems* property about single-object read/write freshness across replicas; ACID is a *transactional* property about multi-statement correctness.
- **Likely Follow-Up:** *Can a system be AP and still satisfy ACID "C"?* — Yes, each individual node can enforce local schema constraints, even though different partitioned nodes hold divergent states.
- **Common Trap:** Defining CAP "C" as "foreign keys and constraints don't break."
</details>

<details>
<summary>2. [Basic] Why can't a distributed database be "CA" (Consistent and Available without Partition Tolerance)?</summary>

- **Concise Answer (2–5 sentences):** Partition tolerance ($P$) is not an optional feature—it is a property of the physical network. Switches fail, cables are cut, and packets drop or stall due to GC pauses. If two nodes cannot communicate, one node must either refuse requests (CP) or answer using potentially stale local state (AP); there is no third option.
- **Go Deeper:** A single-node RDBMS is sometimes called "CA" because there is no network between replicas, but it has no fault tolerance if that single machine crashes.
- **Likely Follow-Up:** *What happens to a system that claims to be "CA" when a real network partition occurs?* — Usually it suffers split-brain (acting AP and corrupting data) or hangs indefinitely (acting CP).
- **Common Trap:** Saying "we run in a single AWS region, so partitions don't happen"—intra-AZ and cross-AZ network partitions happen regularly in cloud environments.
</details>

<details>
<summary>3. [Basic] Explain PACELC in simple terms and why it improves on CAP.</summary>

- **Concise Answer (2–5 sentences):** CAP only describes what happens *during* a network partition, which is a rare failure state. PACELC adds the **E**lse clause for normal, healthy operation: **E**lse, trade off **L**atency vs. **C**onsistency. For example, asynchronous replication gives low latency (**EL**) at the risk of stale reads, whereas synchronous quorum replication gives strong consistency (**EC**) at the cost of extra network round-trips.
- **Go Deeper:** DynamoDB and Cassandra are typically **PA/EL** by default, while Spanner, CockroachDB, and etcd are **PC/EC**.
- **Likely Follow-Up:** *Can a database be PA/EC?* — Yes, in theory (e.g., MongoDB with certain configurations or systems that replicate synchronously when healthy but fall back to local reads/writes during a partition), though it's less common.
- **Common Trap:** Thinking PACELC replaces CAP—it strictly *extends* CAP by adding the normal-operation (`EL`/`EC`) dimension.
</details>

<details>
<summary>4. [Intermediate] During a network partition in a 5-node CP system (like CockroachDB or etcd), is the entire system unavailable?</summary>

- **Concise Answer (2–5 sentences):** No. A 5-node Raft/Paxos cluster requires a majority quorum of $\lfloor 5/2 \rfloor + 1 = 3$ nodes. If a partition splits the cluster into 3 nodes and 2 nodes, the **3-node majority side** continues accepting both reads and writes with full linearizability. Only the **2-node minority side** becomes unavailable for writes and linearizable reads.
- **Go Deeper:** If the partition splits the cluster into `{2, 2, 1}` (no group has 3 nodes), then *all* writes halt until at least 3 nodes can reconnect—preserving linearizability at the cost of total write unavailability.
- **Likely Follow-Up:** *What if you run a 2-node cluster for CP?* — A 2-node cluster has a majority of 2, meaning *any* single node failure takes down the entire cluster! Always use odd counts $\ge 3$.
- **Common Trap:** Assuming "CP" means 0% availability during any partition.
</details>

<details>
<summary>5. [Intermediate] How can a single database like Cassandra or DynamoDB be tuned between AP and CP?</summary>

- **Concise Answer (2–5 sentences):** Leaderless/quorum databases expose per-query consistency levels. Setting `W = 1, R = 1` (Cassandra `ONE`) makes the system **PA/EL**—any reachable replica answers fast, even if partitioned or stale. Setting `W + R > N` (e.g., `QUORUM` for both) with strict quorums moves it toward **PC/EC**, rejecting requests if a majority of replicas isn't reachable.
- **Go Deeper:** Note that Cassandra's `QUORUM` is still not strictly linearizable for concurrent writes (it uses LWW), unless you use Lightweight Transactions (`IF NOT EXISTS` / Paxos) which are true CP.
- **Likely Follow-Up:** *What does `LOCAL_QUORUM` do in multi-region Cassandra?* — It requires a quorum only within the local datacenter, keeping cross-region latency out of the write path (**EL** globally, **EC** locally).
- **Common Trap:** Saying Cassandra is strictly CP just because you set `QUORUM`.
</details>

<details>
<summary>6. [Intermediate] What is "linearizability" formally, and how does it differ from "serializability"?</summary>

- **Concise Answer (2–5 sentences):** **Linearizability** is a recency guarantee on *single objects*: if operation $B$ starts in real time after operation $A$ completes, $B$ must see $A$'s effect. **Serializability** is an isolation guarantee on *multi-operation transactions*: concurrent transactions produce the same result as some serial execution order, even if that order doesn't match real-time wall-clock order. Combining both gives **strict serializability** (external consistency).
- **Go Deeper:** For example, a serializable database could execute $T_1$ and $T_2$ in order $T_2 \to T_1$ even if $T_1$ finished before $T_2$ began, unless it is also linearizable.
- **Likely Follow-Up:** *Which databases provide strict serializability?* — Google Spanner (using TrueTime) and CockroachDB (for single-key / causal chains, with caveats on clock skew across disjoint keys).
- **Common Trap:** Using "linearizable" and "serializable" interchangeably.
</details>

<details>
<summary>7. [Advanced] Why does the "99.999% availability" of an AP system not mean it is free of anomalies?</summary>

- **Concise Answer (2–5 sentences):** An AP system achieves high availability during partitions by letting disconnected nodes accept writes independently, which creates **divergent states** and **stale reads**. Once the partition heals, the system must reconcile conflicts—using Last-Write-Wins (which silently drops data), CRDTs (which only work for specific data types), or sibling resolution (which pushes merge complexity onto application code).
- **Go Deeper:** In practice, many applications that *claim* to want AP actually cannot tolerate silent lost updates (e.g., inventory counts going negative) and end up adding compensating locks or moving critical state to a CP store.
- **Likely Follow-Up:** *When is LWW acceptable in an AP system?* — For idempotent overwrites where only the latest state matters and updates are infrequent (e.g., user's last known GPS location or "last seen" timestamp).
- **Common Trap:** Treating AP as "free availability" without accounting for conflict-resolution and stale-read costs.
</details>

<details>
<summary>8. [Advanced] How does Google Spanner achieve PC/EC globally without sacrificing too much latency?</summary>

- **Concise Answer (2–5 sentences):** Spanner shards data across Paxos groups (CP per shard) and uses **TrueTime**—GPS receivers and atomic clocks in every datacenter that bound global clock uncertainty to $\epsilon$ (typically 1–7 ms). When committing a write, Spanner waits out the uncertainty window ($2\epsilon$, commit-wait) so that any transaction starting later in real time is guaranteed to receive a strictly higher timestamp, achieving external consistency (strict serializability) without a global lock service.
- **Go Deeper:** Reads at a slightly stale timestamp (`stale read` by e.g. 15 seconds) can be served from the nearest replica with **zero** Paxos coordination, bypassing the EC latency penalty when freshness isn't required.
- **Likely Follow-Up:** *What happens in Spanner if a Paxos group loses majority?* — Writes to that shard block (CP), proving Spanner obeys CAP despite marketing sometimes confusing people.
- **Common Trap:** Claiming "Spanner breaks the CAP theorem"—Eric Brewer himself wrote that Spanner is a **CP** system that maximizes availability via high-redundancy WANs, not a violation of CAP.
</details>

---

## 13. Practice Problems with Solutions

### Problem 1: Choosing CP vs. AP for Microservices
Classify each use case as **CP** or **AP** and justify in one sentence:
1. Distributed leader election / service discovery (`etcd` / `ZooKeeper`).
2. User "Like" counter on a social media post.
3. Seat reservation system for airline flights.
4. CDN edge cache for static product images.

<details>
<summary>Solution</summary>

1. **CP:** Two services believing they are the leader simultaneously (split-brain) causes data corruption.
2. **AP:** Showing 1,042 instead of 1,043 likes for a few seconds is harmless; downtime hurts UX.
3. **CP:** Double-booking the last seat on a plane during a partition creates severe business and legal problems.
4. **AP:** Serving a slightly older cached image is far better than failing the page load.

</details>

### Problem 2: Partition Majority Math
A consensus-based database has $N = 7$ replicas across 3 datacenters: DC1 (3 nodes), DC2 (2 nodes), DC3 (2 nodes).
1. If DC1 is completely cut off from DC2 and DC3, which side can continue serving writes?
2. If DC2 is cut off from DC1 and DC3, which side can continue serving writes?

<details>
<summary>Solution</summary>

Majority quorum for $N = 7$ is $\lfloor 7/2 \rfloor + 1 = \mathbf{4\text{ nodes}}$.
1. **DC1 (3) vs. DC2+DC3 (4):** **DC2+DC3** has 4 nodes $\ge 4$, so it continues serving writes; DC1 (3 nodes) cannot reach quorum and rejects writes.
2. **DC2 (2) vs. DC1+DC3 (5):** **DC1+DC3** has 5 nodes $\ge 4$, so it continues serving writes; DC2 (2 nodes) cannot.

</details>

---

## 14. Further Reading
- [Seth Gilbert & Nancy Lynch — Brewer's Conjecture and the Feasibility of Consistent, Available, Partition-Tolerant Web Services (2002)](https://users.ece.cmu.edu/~adrian/731-sp04/readings/GL-cap.pdf)
- [Daniel Abadi — Consistency Tradeoffs in Modern Distributed Database System Design (PACELC, 2012)](https://cs-www.cs.yale.edu/homes/dna/papers/abadi-pacelc.pdf)
- [Eric Brewer — CAP Twelve Years Later: How the "Rules" Have Changed](https://www.infoq.com/articles/cap-twelve-years-later-how-the-rules-have-changed/)
- [Martin Kleppmann — Please Stop Calling Databases CP or AP](https://martin.kleppmann.com/2015/05/11/please-stop-calling-databases-cp-or-ap.html)

---
**Navigation:** [Previous: Partitioning & Sharding](./01-partitioning-and-sharding.md) | [Module Index](./README.md) | [Next: ACID vs BASE](./03-acid-vs-base.md)
