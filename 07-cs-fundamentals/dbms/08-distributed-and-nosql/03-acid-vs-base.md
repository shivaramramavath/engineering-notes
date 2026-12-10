# ACID vs. BASE

> **Summary:** ACID prioritizes strict transactional correctness and immediate consistency (typically in relational and NewSQL systems), whereas BASE prioritizes high availability and horizontal scale by accepting eventual consistency.

| Attribute | Details |
| :--- | :--- |
| **Subject** | DBMS |
| **Level** | Beginner |
| **Prerequisites** | [CAP Theorem & PACELC](./02-cap-theorem-and-pacelc.md), [Module 04: Transactions & Concurrency](../04-transactions-and-concurrency/README.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 15–25 min |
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

**ACID** and **BASE** are two contrasting transaction/consistency philosophies in database design:

- **ACID** (traditional RDBMS & distributed SQL):
  - **Atomicity:** All operations in a transaction succeed together or roll back completely.
  - **Consistency:** Every transaction preserves all database invariants (constraints, triggers, foreign keys). *(Note: This is invariant preservation, distinct from CAP's linearizability.)*
  - **Isolation:** Concurrent transactions do not interfere with each other according to the chosen isolation level (e.g., Read Committed, Repeatable Read, Serializable).
  - **Durability:** Once committed, changes survive crashes via non-volatile storage (WAL).

- **BASE** (coined by Dan Pritchett, 2008, for large-scale distributed/NoSQL systems):
  - **Basically Available:** The system remains responsive and serves requests even during partial node failures or partitions (aligned with CAP's **AP**).
  - **Soft State:** Data state may change over time even without new user input (e.g., via background anti-entropy, TTL expiration, or asynchronous replication).
  - **Eventual Consistency:** If writes stop, all replicas will eventually converge to the same value, though reads in the meantime may return stale data.

---

## 2. Why It Exists

In the mid-2000s, web-scale companies hit a wall trying to run cross-node ACID transactions (via 2PC and distributed locks) across thousands of commodity servers: lock contention and network partitions caused severe latency spikes and outages. BASE emerged as a pragmatic alternative for workloads (shopping carts, social feeds, catalogs) where **always accepting writes** mattered more than **instantaneous global agreement**.

---

## 3. Intuition & Analogy

- **ACID is a Bank Wire Transfer:** Before your screen says "Transfer Complete," both the debit from Account A and the credit to Account B are locked, validated (`balance >= 0`), and durably recorded. Nobody can ever observe the money "in flight."
- **BASE is an Airline Standby / Check-In Board:** When you buy a ticket, the booking service confirms your order immediately (**Basically Available**), and over the next few seconds the seat map, loyalty points, and boarding-pass cache update asynchronously (**Soft State** $\to$ **Eventually Consistent**). In the rare case two people grabbed the last seat simultaneously, the airline resolves it later via compensation (upgrade or voucher).

---

## 4. How It Works

```mermaid
flowchart LR
    subgraph ACID["ACID Flow (Pessimistic / Coordinated)"]
        A1[Begin Tx] --> A2[Acquire Locks / MVCC Snapshot]
        A2 --> A3[Validate Constraints]
        A3 --> A4[Flush WAL + Sync Commit]
        A4 --> A5[Immediately Visible to All]
    end
    subgraph BASE["BASE Flow (Optimistic / Async)"]
        B1[Write to Local/Quorum Node] --> B2[Return Success Immediately]
        B2 -.->|Async Replication / Anti-Entropy| B3[Replicas Converge Over Time]
    end
```

In an **ACID** system, coordination happens **on the write path** (before returning `COMMIT` to the client), ensuring readers never see partial or invalid states. In a **BASE** system, coordination is **deferred off the write path**—writes return immediately, and background mechanisms (async log shipping, hinted handoff, read repair, Merkle trees) reconcile replicas afterward.

---

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **ACID** | Atomicity, Consistency (invariants), Isolation, Durability—the classic relational transaction guarantee. |
| **BASE** | Basically Available, Soft State, Eventually Consistent—availability-first distributed model. |
| **Soft State** | State that can evolve asynchronously without direct user input as background sync/TTL runs. |
| **Eventual Consistency** | Liveness guarantee that all replicas converge to the same state once new writes cease. |
| **Compensating Transaction** | An application-level undo action (e.g., refund) used in BASE/Saga workflows when an async step fails. |
| **Idempotency** | Property that applying an operation multiple times yields the same result as applying it once (critical in BASE retries). |

---

## 6. Worked Example / Numerical

### Problem: E-Commerce Inventory Under ACID vs. BASE
A store has **1 unit** of `Item X` left in stock. Two users (`Alice` and `Bob`) click "Buy" at the exact same millisecond ($t = 0\text{ ms}$).

- **Under ACID (PostgreSQL `READ COMMITTED` with row lock or `UPDATE ... WHERE stock > 0`):**
  1. Alice's transaction acquires the row lock on `Item X`, decrements `stock` from `1` to `0`, and commits at $t = 5\text{ ms}$.
  2. Bob's transaction waits for the lock, sees `stock = 0`, fails `WHERE stock > 0`, rolls back, and returns **"Out of Stock"**.
  3. **Result:** 0 oversells, 100% invariant accuracy.

- **Under BASE (Multi-region AP store with local writes):**
  1. `Alice` hits US-East replica (`stock = 1` locally) $\to$ decrements to `0`, returns **"Order Confirmed"** at $t = 2\text{ ms}$.
  2. `Bob` hits EU-West replica (`stock = 1` locally, hasn't received US-East's update yet) $\to$ decrements to `0`, returns **"Order Confirmed"** at $t = 2\text{ ms}$.
  3. At $t = 120\text{ ms}$, replicas sync and discover **2 orders for 1 physical item**.
  4. **Result:** Both users got fast, available responses, but the business must trigger a **compensating workflow** (backorder email + refund/voucher for Bob).

---

## 7. Advantages, Disadvantages & Trade-Offs

### ACID
- **Pros:** Strong correctness guarantees; simple application logic (database enforces invariants); zero dirty/partial reads.
- **Cons:** Higher write latency across distributed nodes; lock contention on hot rows; reduced availability during minority partitions.

### BASE
- **Pros:** Ultra-low write latency; high availability even during network partitions; effortless horizontal write scaling.
- **Cons:** Complex application logic (must handle stale reads, conflicts, idempotency, and compensating actions); temporary anomalies visible to users.

---

## 8. Comparison Table

| Dimension | ACID | BASE |
| :--- | :--- | :--- |
| **Primary Goal** | Data correctness & strict isolation | High availability & horizontal scale |
| **CAP / PACELC Alignment** | CP (PC/EC) | AP (PA/EL) |
| **Consistency Timing** | Immediate (at commit) | Eventual (after async convergence) |
| **Conflict Handling** | Prevented upfront via locks / MVCC | Resolved later via LWW / CRDTs / compensation |
| **Application Complexity** | Low (DB does heavy lifting) | High (app handles retries, staleness, merges) |
| **Typical Workloads** | Banking, ledgers, inventory, booking | Social feeds, caches, telemetry, shopping carts |
| **Example Systems** | PostgreSQL, MySQL InnoDB, Spanner, CockroachDB | Cassandra, DynamoDB (default), Riak, CouchDB |

---

## 9. Real-World Usage

- **Not Strictly SQL vs. NoSQL Anymore:** Modern relational databases can run with async replicas (exposing BASE-like read staleness), while modern NoSQL databases like MongoDB (multi-document ACID transactions) and DynamoDB (`TransactWriteItems`) support ACID transactions within limits.
- **Polyglot / Hybrid Architecture:** Most production backends use **ACID** for the system of record (payments, user auth, ledger) and **BASE** for derived/high-volume views (search indexes in Elasticsearch, Redis caches, analytics streams in Kafka/ClickHouse).

---

## 10. Common Misconceptions

1. **"NoSQL databases cannot do ACID, and SQL databases are always ACID."**
   - *Reality:* DynamoDB, MongoDB, and Fauna/Spanner support ACID transactions; meanwhile, MySQL with `MyISAM` (legacy) wasn't ACID, and PostgreSQL with async read replicas exhibits eventual consistency on reads.
2. **"BASE means 'no consistency at all' or random data loss."**
   - *Reality:* BASE still persists writes durably on reachable nodes and guarantees **convergence** (eventual consistency)—it trades *immediate global visibility*, not durability.
3. **"ACID 'Consistency' means replicas are always in sync."**
   - *Reality:* ACID "C" means database constraints/invariants (`balance >= 0`) hold after every transaction; cross-replica freshness is **linearizability** (CAP "C").

---

## 11. Quick Revision

- **ACID:** Atomicity, Consistency (invariants), Isolation, Durability $\to$ correctness first.
- **BASE:** Basically Available, Soft State, Eventually Consistent $\to$ availability & scale first.
- **Where work happens:** ACID coordinates *before* commit (locks/MVCC/consensus); BASE coordinates *after* commit (async replication/anti-entropy).
- **Modern reality:** It's a spectrum—use ACID for financial/inventory truth and BASE for caches, feeds, and high-throughput telemetry.
- **1-Minute Spoken Interview Answer:** "ACID and BASE represent two ends of the consistency-versus-availability spectrum. ACID—Atomicity, Consistency of invariants, Isolation, and Durability—validates rules and coordinates locks or consensus before committing, which guarantees correctness for banking or inventory at the cost of higher distributed latency. BASE—Basically Available, Soft State, and Eventual Consistency—accepts writes immediately on reachable nodes and reconciles replicas asynchronously, prioritizing uptime and scale for workloads like social feeds or telemetry. Today it's not strictly SQL versus NoSQL: systems like DynamoDB and MongoDB offer scoped ACID transactions, while PostgreSQL with async read replicas has eventually consistent reads."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Define each letter in ACID and BASE.</summary>

- **Concise Answer (2–5 sentences):** ACID stands for **Atomicity** (all-or-nothing execution), **Consistency** (all schema constraints and invariants remain valid), **Isolation** (concurrent transactions don't corrupt each other's intermediate state), and **Durability** (committed data survives crashes). BASE stands for **Basically Available** (every request gets a response, even during partial failures), **Soft State** (data state may shift asynchronously over time), and **Eventual Consistency** (replicas converge to the same state once writes stop).
- **Go Deeper:** Notice that ACID is a *precise* transactional guarantee, whereas BASE is a *broader architectural philosophy* aligned with the AP side of CAP.
- **Likely Follow-Up:** *Which letter in ACID is most directly compromised when you lower the isolation level from Serializable to Read Committed?* — **Isolation** (allowing non-repeatable reads and phantom reads).
- **Common Trap:** Mixing up ACID's "Consistency" (constraints) with CAP's "Consistency" (linearizability).
</details>

<details>
<summary>2. [Basic] When would you choose BASE over ACID in a system design?</summary>

- **Concise Answer (2–5 sentences):** Choose BASE when high write availability, ultra-low latency, and massive horizontal scale matter more than immediate global consistency—such as social media timelines, view/like counters, IoT telemetry, or shopping carts. In these domains, briefly seeing a stale count or merging a cart is far better than rejecting user actions during a network hiccup.
- **Go Deeper:** Even in e-commerce, Amazon's classic Dynamo paper noted that a shopping cart should *always* accept "Add to Cart" (BASE), while the final "Checkout/Payment" step switches to ACID.
- **Likely Follow-Up:** *What extra engineering work does BASE push onto the application team?* — Idempotent retries, conflict resolution (LWW/CRDTs), and compensating transactions.
- **Common Trap:** Choosing BASE for a financial ledger or double-entry accounting system—reconciling silent overwrites in money transfers is a nightmare.
</details>

<details>
<summary>3. [Intermediate] What does "Soft State" mean in BASE, and give a concrete example?</summary>

- **Concise Answer (2–5 sentences):** Soft State means the state of the system may change over time even without new user writes, because background processes are still propagating, merging, or expiring data. For example, in a distributed cache or Cassandra cluster, a replica's value can change seconds after a client disconnected as anti-entropy repair delivers a newer write or a TTL expires a record.
- **Go Deeper:** In contrast, an ACID database is "hard state": once a transaction commits, no row changes unless another explicit transaction modifies it.
- **Likely Follow-Up:** *How does read repair relate to Soft State?* — A client read itself can trigger a background write to update a stale replica, changing that node's state without any new user write.
- **Common Trap:** Confusing Soft State with "volatile/in-memory only"—BASE systems still persist data to disk.
</details>

<details>
<summary>4. [Intermediate] Can a NoSQL database be ACID, and can a relational database be BASE?</summary>

- **Concise Answer (2–5 sentences):** Yes to both. Modern NoSQL databases like MongoDB (multi-document transactions), DynamoDB (`TransactWriteItems`), and FoundationDB support full ACID transactions, while distributed SQL databases like Spanner and CockroachDB are ACID across shards. Conversely, a PostgreSQL primary with asynchronous read replicas serves eventually consistent reads, and Redis/Memcached clusters operate under BASE semantics.
- **Go Deeper:** The trade-off is scope and cost: DynamoDB's ACID transactions double the read/write capacity units consumed and are capped at 100 items, whereas single-node PostgreSQL does ACID natively at low cost.
- **Likely Follow-Up:** *Why did early NoSQL databases skip ACID?* — To avoid distributed locks and 2PC across commodity nodes, maximizing horizontal throughput.
- **Common Trap:** Treating "SQL = ACID" and "NoSQL = BASE" as rigid laws.
</details>

<details>
<summary>5. [Intermediate] How does eventual consistency differ from "weak consistency" or "no consistency"?</summary>

- **Concise Answer (2–5 sentences):** Weak consistency makes no promise about *when* or *if* replicas converge. Eventual consistency is a specific liveness guarantee: if no new updates are made to a given data item, all replicas will **guaranteedly** converge to the exact same value over time.
- **Go Deeper:** Stronger variants on top of eventual consistency include **session guarantees** like read-your-own-writes and monotonic reads, which prevent confusing UX without requiring full linearizability.
- **Likely Follow-Up:** *Does eventual consistency bound how long convergence takes?* — No, by definition it only says "eventually"; systems that bound staleness (e.g., max 5 seconds) offer *bounded staleness*.
- **Common Trap:** Saying eventual consistency means "data might stay inconsistent forever."
</details>

<details>
<summary>6. [Intermediate] Why is idempotency essential in BASE-style distributed systems?</summary>

- **Concise Answer (2–5 sentences):** In a BASE system without distributed ACID transactions, network timeouts leave clients unsure whether a write succeeded, so clients retry. Without idempotency, retrying a payment or inventory decrement executes it twice. Assigning a unique `idempotency_key` (or using conditional writes / CRDTs) ensures retries produce the exact same final state as a single execution.
- **Go Deeper:** Idempotency keys are stored alongside the result in the target store (with a TTL) so duplicate requests return the cached response instead of re-executing side effects.
- **Likely Follow-Up:** *Is `SET x = 5` idempotent? What about `UPDATE x = x + 1`?* — `SET x = 5` is naturally idempotent; `x = x + 1` is not, unless guarded by a request ID or version number.
- **Common Trap:** Assuming TCP retries or "at-least-once" message queues prevent duplicate execution at the application layer.
</details>

<details>
<summary>7. [Advanced] How do you preserve business invariants (like "no negative balance") in a BASE architecture?</summary>

- **Concise Answer (2–5 sentences):** You cannot enforce global invariants synchronously across partitioned nodes without coordination, so BASE architectures use one of three patterns: (1) **partition ownership** (route all writes for a given `account_id` to a single home shard/leader that enforces local ACID), (2) **reservation/escrow** (split a quota across nodes so each node can decrement locally without exceeding the global total), or (3) **detect-and-compensate** (allow temporary overdrafts and trigger alerts/fees/reversals asynchronously).
- **Go Deeper:** The **Escrow pattern** is famous in high-scale inventory: if 100 tickets remain across 2 regions, give Region A 50 and Region B 50; they only coordinate when one region runs out and borrows from the other.
- **Likely Follow-Up:** *What is a Saga in this context?* — A sequence of local ACID transactions across services linked by events and compensating undo actions if any step fails.
- **Common Trap:** Thinking you can just run a `CHECK (balance >= 0)` constraint independently on two disconnected active-active leaders and prevent overdrafts.
</details>

<details>
<summary>8. [Advanced] How does Google's Spanner / CockroachDB bridge the gap between ACID and horizontal scale?</summary>

- **Concise Answer (2–5 sentences):** Distributed SQL ("NewSQL") databases partition data horizontally across Raft or Paxos consensus groups and layer **Two-Phase Commit (2PC)** + **MVCC** on top for cross-shard ACID transactions. By using replicated consensus groups instead of single-node coordinators, even the 2PC coordinator is fault-tolerant, delivering full ACID across shards at the cost of cross-node consensus latency.
- **Go Deeper:** This shows that ACID is achievable at horizontal scale—you just pay the PACELC **EC** latency cost (network round-trips) rather than sacrificing correctness.
- **Likely Follow-Up:** *Why don't all companies use distributed SQL for everything?* — Single-region single-leader PostgreSQL/MySQL is simpler, cheaper, and has lower single-row write latency when 1 node handles the load.
- **Common Trap:** Assuming horizontal sharding *always* forces you to give up ACID.
</details>

---

## 13. Practice Problems with Solutions

### Problem 1: Classifying System Guarantees
An app writes a user's `profile_bio` to a primary database, returns `200 OK`, and asynchronously pushes the update to an Elasticsearch cluster for full-text search (taking ~500 ms).
1. Is the primary database write ACID or BASE?
2. Is the end-to-end user search experience ACID or BASE?
3. What anomaly might the user observe if they edit their bio and immediately search for a keyword in the new bio?

<details>
<summary>Solution</summary>

1. **ACID** (if committed to a transactional primary RDBMS).
2. **BASE / Eventually Consistent** (derived search index lags behind the system of record).
3. **Stale Read / Read-Your-Own-Writes Violation:** The search query hits Elasticsearch before the 500 ms async pipeline finishes, so the new keyword isn't found yet.

</details>

### Problem 2: Designing Around BASE Over-Selling
A flash-sale system has 1,000 units of a product and expects 50,000 writes/sec across 5 regional datacenters. Using the **Escrow / Quota Partitioning** pattern, how can each datacenter stay **Basically Available** locally without overselling the 1,000 units?

<details>
<summary>Solution</summary>

Allocate **200 units** of local inventory quota to each of the 5 datacenters ($5 \times 200 = 1,000$). Each datacenter decrements its local quota with fast local ACID transactions (zero cross-region coordination). If one region sells out early while another still has stock, a background rebalancing job transfers unused quota between regions. Total sales can never exceed 1,000.

</details>

---

## 14. Further Reading
- [Dan Pritchett — BASE: An Acid Alternative (ACM Queue, 2008)](https://queue.acm.org/detail.cfm?id=1394128)
- [Martin Kleppmann — Designing Data-Intensive Applications, Chapter 7 & 9](https://dataintensive.net/)
- [DynamoDB Transactions Developer Guide](https://docs.aws.amazon.com/amazondynamodb/latest/developerguide/transaction-apis.html)

---
**Navigation:** [Previous: CAP Theorem & PACELC](./02-cap-theorem-and-pacelc.md) | [Module Index](./README.md) | [Next: Two-Phase Commit & Saga](./04-two-phase-commit-and-saga.md)
