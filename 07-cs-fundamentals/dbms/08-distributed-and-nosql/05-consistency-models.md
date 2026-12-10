# Distributed Consistency Models (Linearizability to Eventual Consistency)

> **Summary:** Distributed consistency models define the exact contract between a replicated data store and its clients regarding the ordering and freshness of reads and writes—from strict real-time linearizability down to eventual consistency.

| Attribute | Details |
| :--- | :--- |
| **Subject** | DBMS |
| **Level** | Advanced |
| **Prerequisites** | [Replication](./00-replication.md), [CAP Theorem & PACELC](./02-cap-theorem-and-pacelc.md) |
| **Interview Importance** | Editorial judgement: Common |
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

A **consistency model** is a formal contract specifying what values a read operation is allowed to return in a concurrent, replicated system. Because strong real-time guarantees require expensive cross-node coordination, distributed systems offer a **hierarchy of consistency models** ranging from strongest (and slowest/least partition-tolerant) to weakest (and fastest/most available):

1. **Strict Serializability (External Consistency):** Multi-object transactional serializability + real-time linearizability.
2. **Linearizability (Atomic Consistency — CAP "C"):** Single-object real-time recency; once a write completes, *all* subsequent reads see it.
3. **Sequential Consistency:** All nodes observe all operations in the *same* global order, though not necessarily matching real-time wall-clock order across different clients.
4. **Causal Consistency:** Operations that are causally related (e.g., write then read, or Question then Answer) must be seen by every node in the same causal order; concurrent unrelated writes may appear in different orders.
5. **Session Guarantees:** Client-centric bounds—**Read-Your-Own-Writes**, **Monotonic Reads**, **Monotonic Writes**, **Writes-Follow-Reads**.
6. **Eventual Consistency:** If writes stop, all replicas eventually converge to the same state, with no ordering or staleness bound during updates.

---

## 2. Why It Exists

"Consistent" is one of the most overloaded words in computer science. Saying a database is "strongly consistent" without specifying *which* model hides critical trade-offs:
- A distributed lock service (`etcd`) needs **linearizability** (real-time recency).
- A comment thread needs **causal consistency** (replies never appear before the parent comment), without paying the global coordination cost of linearizability.
- A read-replica dashboard only needs **monotonic reads** so metrics don't jump backward on refresh.

---

## 3. Intuition & Analogy

Think of **a shared live sports scoreboard**:
- **Linearizability:** The moment the referee blows the whistle and updates the stadium clock to `1–0`, *every* TV viewer, radio listener, and app user sees `1–0` simultaneously—no one can ever see `0–0` after the update completes.
- **Sequential Consistency:** Everyone's scoreboard shows the exact same sequence of goals (`0–0` $\to$ `1–0` $\to$ `1–1`), even if your neighbor's TV is 5 seconds behind yours.
- **Causal Consistency:** If Player A scores and Player B responds with an equalizer, everyone sees Player A's goal *before* Player B's equalizer. However, two unrelated fouls at opposite ends of the field might be reported in different orders on different broadcasts.
- **Eventual Consistency:** Spectators text each other updates; during the match some texts arrive late or out of order, but 10 minutes after the final whistle everyone agrees on the final score.

---

## 4. How It Works

### 4.1 The Consistency Hierarchy

```mermaid
flowchart TD
    SS["Strict Serializability (Transactions + Real-Time)"] --> LIN["Linearizability (Single-Object Real-Time — CAP 'C')"]
    SS --> SER["Serializability (Multi-Object Transaction Order)"]
    LIN --> SEQ["Sequential Consistency (Global Order, No Real-Time)"]
    SEQ --> CAUS["Causal Consistency (Happens-Before Order)"]
    CAUS --> SESS["Session Guarantees (RYOW, Monotonic Reads)"]
    SESS --> EV["Eventual Consistency (Convergence Only)"]
```

### 4.2 How Linearizability Works in Practice
To guarantee that a read never returns stale data from a lagging leader or follower:
- **Consensus-based writes:** Every write commits through a Raft/Paxos majority quorum.
- **Linearizable reads:** A leader *cannot* simply read its local memory (it might have been partitioned and deposed!). It must either:
  1. Run a **ReadIndex** heartbeat round with a majority of followers to confirm it is still leader, OR
  2. Hold a **leader lease** (bounded by clock drift) during which no other node can be elected leader.

### 4.3 How Causal Consistency Works
Causal consistency is the **strongest consistency model achievable with 100% availability under network partitions** (it does not violate CAP!). Systems track **happens-before** dependencies ($\to$) using **Lamport timestamps** or **Vector Clocks / Version Vectors**, ensuring a replica only applies an operation once all its causal predecessors have been applied.

---

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **Linearizability** | Single-object guarantee where every operation appears to take effect atomically at a single point between its invocation and response. |
| **Serializability** | Multi-object transaction isolation guarantee equivalent to *some* serial execution order of committed transactions. |
| **Strict Serializability** | Serializability + Linearizability (also called External Consistency). |
| **Sequential Consistency** | All processes observe the same total order of operations, preserving each individual process's program order, without real-time bounds. |
| **Causal Consistency** | Causally related operations (`A -> B`) are seen in order by all nodes; concurrent operations (`A || C`) may be seen in any order. |
| **Happens-Before ($\to$)** | Lamport's partial order: `A -> B` if they occur in the same process, `A` is a send and `B` is its receive, or by transitivity. |
| **Read-Your-Own-Writes** | Session guarantee that a client always sees its own prior writes on subsequent reads. |
| **Monotonic Reads** | Session guarantee that a client's consecutive reads never observe an older state than a previous read. |

---

## 6. Worked Example / Numerical

### Problem: Classifying Execution Histories
Consider a single register $x$ initially $0$. Three clients execute operations in real time (left-to-right):

```text
Time --->   t1          t2          t3          t4
Client 1:   |-- Write(x=1) --|
Client 2:                     |-- Read(x)->1 --|
Client 3:                                       |-- Read(x)->0 --|
```

1. **Is this execution Linearizable?**
   - **No.** `Write(x=1)` completed at $t_2$. `Client 3`'s `Read(x)` started at $t_3 > t_2$ and returned `0` (stale). Linearizability forbids returning `0` after `Write(x=1)` has completed.

2. **What if `Client 2`'s read overlapped `Write(x=1)`?**
```text
Time --->   t1          t2          t3          t4
Client 1:   |----- Write(x=1) -----|
Client 2:        |-- Read(x)->1 --|
Client 3:                           |-- Read(x)->0 --|
```
   - **Still NOT Linearizable!** Even though `Client 2` overlapped `Write(x=1)`, once `Client 2` observed `1`, the write's linearization point must have already occurred before `Client 2` finished. Therefore `Client 3` (which started *after* `Client 2` finished) **must** also see `1`, not `0`. (Seeing `1` then `0` is a classic **new-old inversion** bug.)

---

## 7. Advantages, Disadvantages & Trade-Offs

- **Stronger Models (Linearizability / Strict Serializability):**
  - *Pros:* Easiest for developers to reason about; prevents subtle race conditions in locks, uniqueness constraints, and balances.
  - *Cons:* Requires cross-node quorum round-trips on writes *and* reads; unavailable on minority partitions (CP).
- **Mid-Tier Models (Causal / Session Guarantees):**
  - *Pros:* Preserves intuitive cause-and-effect UX (e.g., comment threads, user edits) while remaining **AP** during partitions.
  - *Cons:* Requires tracking causal metadata (vector clocks/tokens) on clients and requests.
- **Eventual Consistency:**
  - *Pros:* Lowest latency, highest availability, minimal metadata overhead.
  - *Cons:* Exposes stale reads, out-of-order updates, and non-monotonic time jumps to users.

---

## 8. Comparison Table

| Model | Scope | Real-Time Order? | Total Order? | Available Under Partition (AP)? | Example Systems |
| :--- | :--- | :---: | :---: | :---: | :--- |
| **Strict Serializability** | Multi-object txns | Yes | Yes | No (CP) | Google Spanner |
| **Linearizability** | Single object | Yes | Yes | No (CP) | etcd, ZooKeeper, Chubby |
| **Sequential Consistency** | Multi-operation | No | Yes | No (CP for writes) | ZooKeeper (default reads without `sync`) |
| **Causal Consistency** | Causally linked ops | No | Partial (causal) | **Yes (AP)** | MongoDB Causal Sessions, COPS |
| **Eventual Consistency** | Single/multi object | No | No | **Yes (AP)** | Cassandra (`ONE`), DynamoDB (default) |

---

## 9. Real-World Usage

- **etcd / ZooKeeper (Linearizable):** Used for Kubernetes cluster state, leader election, and distributed locks. Note that ZooKeeper's default reads are only *sequentially* consistent (a follower may be slightly behind); you must call `sync()` before `read()` for linearizability.
- **MongoDB Causal Consistency Sessions:** A client session passes an `operationTime` / cluster time token on every read/write so even reads from secondary replicas respect **Read-Your-Own-Writes**, **Monotonic Reads**, and **Causal Order**.
- **Amazon DynamoDB:** Offers Eventually Consistent reads (default, half the RCU cost) and Strongly Consistent (Linearizable) reads (`ConsistentRead=true`) per query.

---

## 10. Common Misconceptions

1. **"Linearizability and Serializability are the same thing."**
   - *Reality:* Linearizability is **single-object, real-time** recency. Serializability is **multi-object, transaction** isolation (without requiring real-time order). You need **both** (Strict Serializability) for full external consistency.
2. **"If a leader handles all reads, they are automatically linearizable."**
   - *Reality:* If the leader was partitioned and a new leader was elected, the old leader doesn't know it was deposed until it checks a quorum (`ReadIndex`) or holds a valid clock-bounded lease. Reading local memory on a stale leader violates linearizability!
3. **"Causal consistency requires a global lock or consensus."**
   - *Reality:* Causal consistency can be implemented in an **AP** system (available even during network partitions) using version vectors/Lamport clocks, making it the strongest practical model for always-available geo-distributed apps.

---

## 11. Quick Revision

- **Hierarchy (strongest $\to$ weakest):** Strict Serializability $\to$ Linearizability / Serializability $\to$ Sequential $\to$ Causal $\to$ Session Guarantees $\to$ Eventual.
- **Linearizability:** Single object, real-time recency (CAP's "C"). Requires `ReadIndex` or leader leases—even on the leader!
- **Sequential Consistency:** Global total order, no real-time guarantee.
- **Causal Consistency:** Preserves `happens-before` order; strongest model compatible with **AP** availability.
- **Session Guarantees:** Read-Your-Own-Writes, Monotonic Reads, Monotonic Writes, Writes-Follow-Reads.
- **1-Minute Spoken Interview Answer:** "Distributed consistency models form a spectrum from strongest to fastest. At the top, linearizability guarantees single-object real-time recency—once a write finishes, every subsequent read anywhere sees it—while serializability guarantees multi-object transactions execute as if in some serial order; combining them gives strict serializability. Below that, sequential consistency preserves a single global order without real-time bounds, causal consistency preserves cause-and-effect ordering while staying available during partitions, and eventual consistency only guarantees convergence once writes stop. In practice, systems like etcd need linearizability for locks, whereas apps like social feeds use causal or session guarantees to get intuitive UX without global coordination latency."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between Linearizability and Eventual Consistency?</summary>

- **Concise Answer (2–5 sentences):** Linearizability guarantees that as soon as a write completes, every subsequent read across any node returns that new value (or a newer one), giving the illusion of a single copy. Eventual consistency makes no freshness guarantee during or immediately after writes—reads may return stale data for milliseconds or seconds—and only promises that replicas will converge once writes stop.
- **Go Deeper:** Linearizability pays a latency and availability cost (requires quorum/consensus on reads and writes), while eventual consistency maximizes speed and uptime.
- **Likely Follow-Up:** *Which one does CAP's "C" refer to?* — **Linearizability**, not eventual consistency or ACID consistency.
- **Common Trap:** Thinking eventual consistency means "linearizable after 1 second"—eventual consistency has no fixed time bound.
</details>

<details>
<summary>2. [Basic] Explain "Read-Your-Own-Writes" and "Monotonic Reads" with concrete examples.</summary>

- **Concise Answer (2–5 sentences):** **Read-Your-Own-Writes** guarantees that after a user updates data (e.g., changes their avatar), their own subsequent reads never show the old avatar. **Monotonic Reads** guarantees that if a user sees state at version $t_2$, their next read will never jump backward to an older version $t_1 < t_2$ (which happens when load-balancing across replicas with different lag).
- **Go Deeper:** Neither requires global linearizability—other users can still see stale data briefly while *your* session stays consistent.
- **Likely Follow-Up:** *How do you implement Monotonic Reads with async followers?* — Route each user consistently to the same replica (sticky routing) or pass the client's last-seen LSN/version token.
- **Common Trap:** Confusing Monotonic Reads (never going backward for *one* client) with Linearizability (never returning stale data for *any* client).
</details>

<details>
<summary>3. [Intermediate] How does Sequential Consistency differ from Linearizability?</summary>

- **Concise Answer (2–5 sentences):** Both require all nodes to observe operations in the same global order. **Linearizability** additionally constrains that order to respect **real-time wall-clock precedence**: if operation $B$ starts after $A$ finishes, $B$ must come after $A$. **Sequential consistency** drops the real-time constraint—it only preserves each individual client's program order, so a read by Client 2 starting slightly after Client 1's write can still be ordered before it as long as *everyone* agrees on that order.
- **Go Deeper:** ZooKeeper's default `getData()` is sequentially consistent (fast local read on the connected follower), whereas `sync() + getData()` is linearizable.
- **Likely Follow-Up:** *Is a sequentially consistent system AP during a partition?* — No, writes still require global ordering (consensus), though reads from a follower can lag behind real time.
- **Common Trap:** Thinking sequential consistency allows two nodes to see writes in *opposite* orders—that's causal or eventual, not sequential.
</details>

<details>
<summary>4. [Intermediate] What is Causal Consistency, and why is it special in distributed systems?</summary>

- **Concise Answer (2–5 sentences):** Causal consistency guarantees that if operation $A$ causally precedes $B$ (e.g., $A$ is a post and $B$ is a reply to $A$, or both were done by the same client), every node sees $A$ before $B$; unrelated concurrent operations may be seen in different orders. It is special because it is provably the **strongest consistency model achievable while remaining 100% available under network partitions (AP)**.
- **Go Deeper:** Systems implement it by attaching a **causal context** (Lamport timestamp or vector clock) to client requests so a replica buffers $B$ until it has applied $A$.
- **Likely Follow-Up:** *Give an example of a bug caused by lacking causal consistency.* — A user deletes a private photo, then revokes a friend's access? Wait—opposite: a user *revokes* a friend's access ($A$), then *uploads* a private photo ($B$); without causal consistency, a lagging replica might apply $B$ before $A$!
- **Common Trap:** Assuming causal consistency prevents two users from concurrently buying the last item—concurrent independent operations are *not* causally ordered, so both can succeed and conflict.
</details>

<details>
<summary>5. [Intermediate] Why is a read from a Raft/Paxos leader NOT automatically linearizable without extra work?</summary>

- **Concise Answer (2–5 sentences):** Suppose Leader `N1` gets network-partitioned from `{N2, N3}`, which elect `N2` as the new leader and commit `x = 2`. Before `N1`'s election timeout expires, `N1` still believes it is leader; if `N1` serves a read directly from its local memory, it returns stale `x = 1`, violating linearizability. To prevent this, a leader must either confirm leadership with a majority quorum (`ReadIndex` heartbeat) or hold a **leader lease** bounded by hardware clock drift.
- **Go Deeper:** `etcd` uses `ReadIndex` by default (1 network heartbeat round-trip, no disk fsync) for linearizable reads, and optionally `Serializable` reads to bypass it when staleness is okay.
- **Likely Follow-Up:** *What is the risk of using leader leases instead of `ReadIndex`?* — If a node's CPU stalls (e.g., long GC pause or VM live migration) or its clock drifts faster than expected, the lease assumption can break.
- **Common Trap:** Answering "just read from the leader" as a complete recipe for linearizability.
</details>

<details>
<summary>6. [Advanced] Distinguish Linearizability, Serializability, and Strict Serializability.</summary>

- **Concise Answer (2–5 sentences):** **Linearizability** is a real-time recency property for *single-object* reads and writes. **Serializability** is a *multi-object* transaction isolation property ensuring the outcome matches *some* serial execution order, without tying that order to real time. **Strict Serializability** (external consistency) combines both: transactions execute atomically as if in a serial order that *also* respects real-time wall-clock precedence.
- **Go Deeper:** PostgreSQL's `Serializable` (SSI) on a single node is strictly serializable, whereas a distributed database without real-time commit ordering could be serializable without being linearizable.
- **Likely Follow-Up:** *Why do financial ledgers care about Strict Serializability rather than just Serializability?* — Without external consistency, a user could wire money in Transaction $T_1$, call their friend to check their phone ($T_2$), and $T_2$ could be serialized *before* $T_1$!
- **Common Trap:** Using "serializable" when you mean "linearizable" for a single-key `SET`/`GET` store.
</details>

<details>
<summary>7. [Advanced] What is "new-old inversion" in a replicated key-value store, and how does it happen?</summary>

- **Concise Answer (2–5 sentences):** New-old inversion occurs when Client 1 writes `x = 1`, Client 2 reads `x = 1`, and then Client 3 (starting *after* Client 2 finished) reads `x = 0`. This happens in quorum/replication systems when Client 2 reads from a replica that received the write early, while Client 3 reads from replicas that haven't received it yet (e.g., due to sloppy quorums or missing read-repair-before-return).
- **Go Deeper:** Even with $W + R > N$, if a write fails mid-way after reaching 1 of $W$ nodes, Client 2 might see the partial write on that 1 node, while Client 3's quorum misses it—unless reads perform synchronous read-repair before returning to the client.
- **Likely Follow-Up:** *Does Monotonic Reads prevent new-old inversion across two different clients?* — No, Monotonic Reads only protects a *single* client's session; preventing it across different clients requires Linearizability.
- **Common Trap:** Assuming a read that overlaps a write can never affect subsequent reads' linearizability requirements.
</details>

<details>
<summary>8. [Advanced] How does Jepsen test whether a database actually satisfies Linearizability?</summary>

- **Concise Answer (2–5 sentences):** Jepsen runs concurrent read/write/CAS operations from multiple clients against a cluster while injecting network partitions, clock skew, and process pauses, recording the exact invocation and completion timestamps of every operation. Afterward, a checker (like Knossos/Elle) searches for a valid sequential interleaving of all operations where each operation falls between its real-time start and end timestamps; if no such ordering exists, linearizability was violated.
- **Go Deeper:** Jepsen has famously uncovered subtle linearizability bugs in production databases (e.g., stale leader reads, broken LWW clock assumptions, incomplete Raft implementations).
- **Likely Follow-Up:** *Why is checking linearizability NP-complete in general?* — Searching over all valid permutations of concurrent overlapping operations grows exponentially, though bounding concurrency per key keeps checks tractable.
- **Common Trap:** Thinking unit tests on a healthy local cluster can prove distributed consistency—fault injection is mandatory.
</details>

---

## 13. Practice Problems with Solutions

### Problem 1: Identifying Consistency Violations
A system has two operations on key `k` (initially `0`):
- `C1`: `Write(k, 5)` from $t=1$ to $t=4$
- `C2`: `Read(k)` returns `5` from $t=2$ to $t=3$
- `C3`: `Read(k)` returns `0` from $t=5$ to $t=6$

1. Does this violate **Linearizability**? Why?
2. Does this violate **Monotonic Reads** if `C2` and `C3` are the *same* client? What if they are *different* clients?

<details>
<summary>Solution</summary>

1. **Yes, it violates Linearizability.** `Write(k, 5)` completed at $t=4$, and `C3` started at $t=5 > 4$ yet returned `0`. (Even without $t=4$, `C2` observed `5` before $t=3$, so `C3` starting at $t=5$ could not return `0`.)
2. If `C2` and `C3` are the **same client**, it **violates Monotonic Reads** (saw `5`, then went backward to `0`). If they are **different clients**, Monotonic Reads is *not* violated because it is a per-client/per-session guarantee.

</details>

### Problem 2: Picking the Right Consistency Model
Match each feature to the *weakest* (cheapest) consistency model that still guarantees correctness:
1. Distributed mutex lock for a cron job.
2. Social media comment thread (replies must appear after parent comments).
3. User editing their own profile bio and refreshing the page.
4. Real-time global active-user counter on a marketing page.

<details>
<summary>Solution</summary>

1. **Linearizability** (two workers must never think they both hold the lock simultaneously).
2. **Causal Consistency** (replies causally depend on parent comments; unrelated threads need no global order).
3. **Read-Your-Own-Writes** (session guarantee; other users can see the new bio a few seconds later).
4. **Eventual Consistency** (approximate count is completely fine).

</details>

---

## 14. Further Reading
- [Kyle Kingsbury (Aphyr) — Jepsen: Consistency Models](https://jepsen.io/consistency)
- [Martin Kleppmann — Designing Data-Intensive Applications, Chapter 9: Consistency and Consensus](https://dataintensive.net/)
- [Leslie Lamport — Time, Clocks, and the Ordering of Events in a Distributed System (1978)](https://lamport.azurewebsites.net/pubs/time-clocks.pdf)
- [MongoDB Documentation — Causal Consistency and Read/Write Concerns](https://www.mongodb.com/docs/manual/core/causal-consistency-read-write-concerns/)

---
**Navigation:** [Previous: Two-Phase Commit & Saga](./04-two-phase-commit-and-saga.md) | [Module Index](./README.md) | [Next: NoSQL Database Types](./06-nosql-types.md)
