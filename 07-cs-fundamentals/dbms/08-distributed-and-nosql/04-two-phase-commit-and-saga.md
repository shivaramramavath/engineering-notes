# Two-Phase Commit (2PC) & Saga Pattern

> **Summary:** Two-Phase Commit (2PC) enforces atomic all-or-nothing commits across distributed participants via blocking locks, whereas the Saga pattern decomposes long-running distributed transactions into sequential local commits paired with compensating undo actions.

| Attribute | Details |
| :--- | :--- |
| **Subject** | DBMS |
| **Level** | Intermediate |
| **Prerequisites** | [ACID vs BASE](./03-acid-vs-base.md), [Module 04: Transactions & Concurrency](../04-transactions-and-concurrency/README.md) |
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

When a single business operation spans multiple databases or microservices (e.g., `Orders DB` + `Payments DB` + `Inventory DB`), a single-node `COMMIT` no longer suffices. Two primary patterns solve distributed atomicity:

1. **Two-Phase Commit (2PC):** A **blocking consensus-style protocol** led by a **Coordinator** that asks all **Participants** to `PREPARE` (write undo/redo logs and hold locks), then sends `COMMIT` only if every participant voted `YES`. Provides strict ACID atomicity and isolation across nodes.
2. **Saga Pattern:** A **non-blocking, eventually consistent workflow** where each service runs a **local ACID transaction** and publishes an event/command to trigger the next step. If step $k$ fails, the Saga executes **compensating transactions** ($C_{k-1}, \dots, C_1$) in reverse order to semantically undo prior steps.

---

## 2. Why It Exists

In monolithic databases, a single WAL ensures atomicity. Once data is sharded across nodes or split across microservice-owned databases, partial failures become normal: Service A commits while Service B crashes or times out. We need a mechanism to prevent orphaned charges, ghost orders, or leaked inventory—either via synchronous locking (**2PC**) or asynchronous compensation (**Saga**).

---

## 3. Intuition & Analogy

- **2PC is a Wedding Ceremony:**
  - *Phase 1 (Prepare):* The officiant asks both partners, *"Do you take...?"* Both must hold their breath and say *"I do"* (locking themselves in). Neither can walk away once they say *"I do"*.
  - *Phase 2 (Commit):* Only if *both* say *"I do"*, the officiant pronounces them married. If the officiant passes out right after both say *"I do"*, everyone stands frozen at the altar waiting for the officiant to wake up!
- **Saga is Booking a Multi-Leg Trip Yourself:**
  - You book Flight 1 (local commit), then Hotel (local commit), then Rental Car. If the Rental Car is sold out, you don't "roll back time"—you execute **compensating actions**: cancel the Hotel (maybe pay a cancellation fee) and cancel Flight 1.

---

## 4. How It Works

### 4.1 Two-Phase Commit (2PC) Protocol

```mermaid
sequenceDiagram
    participant C as Coordinator
    participant P1 as Participant 1 (DB A)
    participant P2 as Participant 2 (DB B)
    C->>P1: 1a. PREPARE
    C->>P2: 1b. PREPARE
    P1-->>C: 2a. VOTE_YES (WAL flushed, locks held)
    P2-->>C: 2b. VOTE_YES (WAL flushed, locks held)
    Note over C: Writes COMMIT to Coordinator Log
    C->>P1: 3a. COMMIT
    C->>P2: 3b. COMMIT
    P1-->>C: 4a. ACK
    P2-->>C: 4b. ACK
```

- **Phase 1 (Prepare / Voting):** Coordinator asks participants if they can commit. Each participant executes the transaction locally *up to commit*, flushes its WAL (`PREPARED` state), holds all row locks, and replies `VOTE_YES` or `VOTE_NO`. Once a participant votes `YES`, it **forfeits the right to unilaterally abort**.
- **Phase 2 (Commit / Abort):**
  - If **all** vote `YES`: Coordinator durably logs `COMMIT` and sends `COMMIT` to all participants, which release locks and reply `ACK`.
  - If **any** votes `NO` or times out: Coordinator logs `ABORT` and sends `ABORT` to all participants to roll back.
- **The Blocking Failure Mode:** If the Coordinator crashes *after* participants vote `YES` but *before* sending `COMMIT`/`ABORT`, participants are stuck in an **in-doubt** state holding locks until the Coordinator recovers (3PC tries to solve this with an extra round-trip, but still breaks under network partitions).

### 4.2 Saga Pattern: Choreography vs. Orchestration
A Saga executes $T_1 \to T_2 \to \dots \to T_n$. If $T_k$ fails, it runs $C_{k-1} \to \dots \to C_1$ (where $C_i$ is the semantic undo of $T_i$, e.g., `RefundPayment` for `ChargePayment`).

- **Choreography (Event-Driven):** Each service listens to domain events and emits the next event (e.g., `OrderCreated` $\to$ `PaymentCharged` $\to$ `InventoryReserved`). *Pros:* No central SPOF. *Cons:* Hard to trace/debug cyclic dependencies as workflows grow.
- **Orchestration (Central State Machine):** A dedicated **Saga Orchestrator** (e.g., Temporal, AWS Step Functions) commands each service and tracks state. *Pros:* Clear control flow, easy retries and compensation ordering. *Cons:* Central orchestrator infrastructure to operate.

```mermaid
flowchart LR
    T1[T1: Create Order - PENDING] --> T2[T2: Charge Payment]
    T2 -->|Success| T3[T3: Reserve Inventory]
    T3 -->|Success| Done[Order CONFIRMED]
    T3 -->|Fail| C2[C2: Refund Payment]
    C2 --> C1[C1: Cancel Order]
```

### 4.3 Saga Isolation Anomalies & Countermeasures
Because Sagas commit each local transaction immediately (**no global `I` in ACID**), concurrent Sagas can observe intermediate states (**dirty reads**, **lost updates**, **non-repeatable reads**). Standard countermeasures (**ACD** without global **I**):
- **Semantic Locks:** Mark records `PENDING` / `RESERVED` during $T_1$ and flip to `CONFIRMED` only at the end.
- **Commutative Updates:** Design updates to be order-independent (e.g., `balance += delta`).
- **Pivot Transaction:** Structure the Saga as: **Compensatable** steps $\to$ **Pivot** step (point of no return) $\to$ **Retryable** steps (must succeed via idempotent retries).

---

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **Coordinator** | The node driving 2PC (`PREPARE` $\to$ `COMMIT`/`ABORT`) and logging the global decision. |
| **In-Doubt State** | The blocked state of a 2PC participant after voting `YES` while waiting for the coordinator's final decision. |
| **XA Protocol** | X/Open Distributed Transaction Processing standard implementing 2PC across heterogeneous databases/queues. |
| **Compensating Transaction** | A forward semantic undo operation (e.g., issuing a credit/refund) because a committed local transaction cannot be rolled back. |
| **Pivot Transaction** | The go/no-go step in a Saga; once it commits, the Saga must drive forward to completion via retries. |
| **Transactional Outbox** | Pattern writing both domain state and an outbox event in one local ACID transaction so messages are never lost after commit. |

---

## 6. Worked Example / Numerical

### Problem: Latency & Lock Hold Time of 2PC vs. Saga
An order checkout touches 3 services (`Orders`, `Payments`, `Inventory`) across 3 shards/databases, where each network hop takes **$10\text{ ms}$** RTT and local DB work takes **$5\text{ ms}$**.

1. **2PC Latency & Lock Hold Time:**
   - Phase 1 (`PREPARE` in parallel): $10\text{ ms}$ network + $5\text{ ms}$ local WAL flush = $15\text{ ms}$.
   - Coordinator decision log flush: $5\text{ ms}$.
   - Phase 2 (`COMMIT` in parallel): $10\text{ ms}$ network + $5\text{ ms}$ commit/unlock = $15\text{ ms}$.
   - **Total Client Latency:** $15 + 5 + 15 = \mathbf{35\text{ ms}}$ (2 full network RTTs + 3 fsyncs).
   - **Lock Hold Time:** Participants hold exclusive row locks for **at least $25\text{ ms}$** (from Phase 1 execution until Phase 2 `COMMIT` arrives)—and **indefinitely** if the coordinator crashes!

2. **Saga Latency & Lock Hold Time:**
   - Each service commits locally in **$5\text{ ms}$** and immediately releases its DB locks.
   - **Lock Hold Time per DB:** **$5\text{ ms}$** (5× shorter, zero cross-network lock holding).
   - **End-to-End Workflow Time:** Sequential $3 \times (10 + 5) = 45\text{ ms}$ (often returned `202 Accepted` after $T_1$ in $5\text{ ms}$ if async), with **zero** blocking if any single service temporarily goes down (retries resume later).

---

## 7. Advantages, Disadvantages & Trade-Offs

### Two-Phase Commit (2PC)
- **Pros:** True **ACID** across nodes (no dirty reads, no partial states visible to other queries, no manual compensating logic).
- **Cons:** **Blocking** on coordinator failure; high latency (2 RTTs + synchronous fsyncs); poor availability across wide-area networks or microservices; cannot span third-party APIs (e.g., Stripe) that don't support `PREPARE`.

### Saga Pattern
- **Pros:** **Non-blocking** and highly available; works across heterogeneous microservices and external HTTP APIs; keeps DB locks local and short.
- **Cons:** **No global Isolation** (intermediate states like `PENDING` are visible); requires writing and testing compensating transactions for every reversible step; debugging distributed async failures is harder.

---

## 8. Comparison Table

| Dimension | Two-Phase Commit (2PC) | Saga (Choreography / Orchestration) |
| :--- | :--- | :--- |
| **Consistency Model** | Strong (distributed ACID) | Eventual (ACD per step; no global Isolation) |
| **Blocking Behavior** | Blocking (in-doubt participants hold locks on coordinator crash) | Non-blocking (local commits release locks immediately) |
| **Latency & Throughput** | High latency (2 RTTs, long locks); low throughput on hot keys | High throughput; short local locks |
| **Failure Recovery** | Rollback via `ABORT` before commit | Forward recovery (retries) or backward semantic compensation |
| **External API Support** | Impossible (requires XA/`PREPARE` support) | Native (HTTP/gRPC calls + compensating APIs) |
| **Best Fit** | Cross-shard DB transactions inside a single NewSQL engine (Spanner, CockroachDB) | Cross-microservice business workflows (e-commerce, travel, payments) |

---

## 9. Real-World Usage

- **Where 2PC Thrives (Inside Distributed SQL):** Google Spanner, CockroachDB, and TiDB use 2PC *internally* across shards, solving the coordinator-SPOF problem by making the coordinator itself a **Paxos/Raft consensus group** rather than a single machine.
- **Where Sagas Thrive (Microservices):** E-commerce checkout (`Order` $\to$ `Payment` $\to$ `Inventory` $\to$ `Shipping`), ride-hailing trips, and banking transfers across external clearinghouses use Orchestrated Sagas (e.g., Temporal, Conductor, AWS Step Functions) paired with the **Transactional Outbox** pattern (or Debezium CDC) so local commits and event emissions never diverge.

---

## 10. Common Misconceptions

1. **"3PC solves 2PC's blocking problem in the real world."**
   - *Reality:* Three-Phase Commit (3PC) assumes bounded network delays and fails under real asynchronous network partitions—if a partition occurs between `PRE-COMMIT` and `DO-COMMIT`, nodes can still diverge. Real systems use **Raft/Paxos-replicated coordinators** with 2PC instead of 3PC.
2. **"Sagas give you ACID across microservices."**
   - *Reality:* Sagas explicitly give up **I (Isolation)**! They provide Atomicity (eventually, via compensation), Consistency, and Durability, which is why semantic locks (`PENDING` status) are required.
3. **"Compensating transactions can undo anything."**
   - *Reality:* External side effects (sending an email, shipping a physical package) cannot be "rolled back." Always place non-compensatable actions *after* the **Pivot Transaction** so they only run once the Saga is guaranteed to proceed.

---

## 11. Quick Revision

- **2PC:** Phase 1 (`PREPARE` + lock + WAL) $\to$ Phase 2 (`COMMIT`/`ABORT`). Gives distributed ACID, but **blocks** if the coordinator crashes while participants are in-doubt.
- **Saga:** Sequence of local ACID transactions $T_1 \dots T_n$; on failure, runs compensating actions $C_{k-1} \dots C_1$.
- **Choreography vs. Orchestration:** Event-driven (decoupled, harder to trace) vs. central state machine (clear flow, easy debugging).
- **Saga caveat:** Lacks **Isolation**—use semantic locks (`PENDING`), idempotency keys, and the Transactional Outbox pattern.
- **1-Minute Spoken Interview Answer:** "Two-Phase Commit and the Saga pattern solve distributed atomicity in opposite ways. 2PC uses a coordinator to run a Prepare phase—where all participants flush logs and hold locks—followed by a Commit or Abort phase. It gives full distributed ACID, but it's blocking: if the coordinator crashes after participants vote yes, locks stay held indefinitely, so it works best inside consensus-backed NewSQL databases rather than across microservices. Sagas avoid distributed locks by executing a chain of local ACID transactions; if a later step fails, the Saga runs compensating transactions in reverse to semantically undo earlier steps. Sagas scale and handle external APIs well, at the cost of losing global isolation and requiring semantic locks and idempotency."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Walk through the two phases of Two-Phase Commit (2PC).</summary>

- **Concise Answer (2–5 sentences):** In **Phase 1 (Prepare)**, the coordinator asks all participants to prepare the transaction; each participant executes the work, flushes a `PREPARED` record to its WAL, holds its locks, and replies `YES` or `NO`. In **Phase 2 (Commit/Abort)**, if every participant voted `YES`, the coordinator logs `COMMIT` durably and sends `COMMIT` to all participants; if any voted `NO` or timed out, it sends `ABORT`. Participants then finalize or roll back and release locks.
- **Go Deeper:** The coordinator's durable log write between Phase 1 and Phase 2 is the true **commit point** of the distributed transaction.
- **Likely Follow-Up:** *Can a participant abort on its own after voting `YES`?* — No; voting `YES` is a binding promise to obey whatever decision the coordinator makes.
- **Common Trap:** Forgetting that participants must hold locks and flush to disk *during Phase 1*, not Phase 2.
</details>

<details>
<summary>2. [Basic] Why is 2PC called a "blocking" protocol?</summary>

- **Concise Answer (2–5 sentences):** If the coordinator crashes *after* participants have voted `YES` in Phase 1 (entering the "in-doubt" state) and *before* they receive the Phase 2 `COMMIT`/`ABORT` message, participants cannot safely commit or abort on their own. Another participant might have voted `NO` (meaning the coordinator decided `ABORT`), or everyone might have voted `YES` (meaning `COMMIT`). Therefore, participants must remain blocked, holding locks until the coordinator recovers.
- **Go Deeper:** In production XA setups, stuck in-doubt transactions hold row locks for minutes or hours, cascading into connection-pool exhaustion across the whole application.
- **Likely Follow-Up:** *How do modern distributed databases like Spanner avoid this SPOF?* — By replacing the single-node coordinator with a **Paxos/Raft consensus group** so the coordinator survives node crashes.
- **Common Trap:** Saying 2PC blocks when a *participant* crashes—if a participant crashes before voting `YES`, the coordinator simply times out and aborts without blocking.
</details>

<details>
<summary>3. [Basic] What is the Saga pattern, and when should you use it instead of 2PC?</summary>

- **Concise Answer (2–5 sentences):** A Saga breaks a distributed transaction into a sequence of local ACID transactions across services, paired with compensating transactions to undo completed steps if a later step fails. You should use a Saga instead of 2PC when spanning independent microservices, third-party APIs (like payment gateways), or long-running workflows where holding distributed database locks across network calls would destroy availability and throughput.
- **Go Deeper:** Sagas trade **immediate isolation** for **non-blocking availability**, making them the default choice in microservice architectures.
- **Likely Follow-Up:** *Give an example of a compensating transaction.* — If `ReserveInventory` succeeds and `ChargeCard` fails, the compensating transaction is `ReleaseInventory` (incrementing available stock back up).
- **Common Trap:** Calling a Saga "rollback"—a database rollback erases uncommitted work, whereas a Saga's compensation is a *new committed forward transaction* that reverses the business effect.
</details>

<details>
<summary>4. [Intermediate] Compare Choreography vs. Orchestration in Sagas.</summary>

- **Concise Answer (2–5 sentences):** In **Choreography**, services react to domain events from a message broker (e.g., `OrderCreated` triggers `PaymentService`, which emits `PaymentSucceeded`) with no central controller. In **Orchestration**, a central Saga orchestrator explicitly commands each service in sequence and manages retries and compensations. Choreography is simpler for 2–3 steps, while Orchestration scales much better for complex workflows (5+ steps) because the entire state machine lives in one visible place.
- **Go Deeper:** Choreography risks **cyclic event loops** and scattered business logic when multiple teams add listeners to the same events.
- **Likely Follow-Up:** *Is the Saga Orchestrator a single point of failure like a 2PC coordinator?* — No, because it doesn't hold database locks; if it restarts, it resumes the state machine from its persisted event log.
- **Common Trap:** Choosing Choreography for a 10-step financial workflow—debugging which service dropped an event becomes a nightmare.
</details>

<details>
<summary>5. [Intermediate] What isolation anomaly occurs in Sagas, and how do you mitigate it?</summary>

- **Concise Answer (2–5 sentences):** Because each Saga step commits locally before the full workflow finishes, other concurrent transactions can observe intermediate states (**dirty reads** at the business level) or overwrite fields before a compensation runs (**lost updates**). You mitigate this using **semantic locks** (e.g., setting `order.status = 'PENDING'` so other queries ignore or block on it), **commutative updates**, and **pessimistic view/order** (putting risky steps before the pivot transaction).
- **Go Deeper:** For example, if `Account` has `$100`, Saga A debits `$80` (committed locally), and Saga B reads `$20` and fails, that's a business-level dirty read if Saga A later compensates and refunds `$80`. Semantic `reserved_balance` columns prevent this.
- **Likely Follow-Up:** *What is a "Pivot Transaction"?* — The single step in a Saga (like `ChargePayment`) that marks the point of no return: steps before it are compensatable, steps after it must be retried until they succeed.
- **Common Trap:** Assuming local ACID per service gives global ACID across the Saga.
</details>

<details>
<summary>6. [Intermediate] What is the Transactional Outbox pattern, and why do Sagas need it?</summary>

- **Concise Answer (2–5 sentences):** When a service updates its local database and then publishes a Kafka/RabbitMQ event to trigger the next Saga step, a crash between those two actions causes either a lost event (DB updated, event never sent) or a phantom event (event sent, DB rolled back). The **Transactional Outbox** pattern writes the domain update *and* the event row into an `outbox` table inside the **same local ACID transaction**, and a separate relay (polling or Debezium CDC) reliably publishes from `outbox` to the broker.
- **Go Deeper:** Because the relay guarantees **at-least-once** delivery, downstream Saga consumers must still be **idempotent** (deduplicating by `event_id`).
- **Likely Follow-Up:** *Why not just use 2PC (XA) between the database and Kafka?* — Modern brokers like Kafka don't participate in XA transactions with external RDBMSs, and 2PC reintroduces blocking.
- **Common Trap:** Publishing to Kafka *inside* the DB transaction before `COMMIT`—if the DB commit fails, consumers process an event for data that never existed.
</details>

<details>
<summary>7. [Advanced] Why can't a compensating transaction simply fail and give up?</summary>

- **Concise Answer (2–5 sentences):** Once a Saga enters backward recovery, failing a compensating transaction (e.g., `RefundPayment` times out) leaves the system permanently inconsistent—money charged, order cancelled. Therefore, **compensating transactions must be idempotent and retried indefinitely** (with exponential backoff and dead-letter alerts for manual intervention) until they succeed.
- **Go Deeper:** Similarly, every step *after* the Pivot Transaction must be **retryable** to guarantee forward completion.
- **Likely Follow-Up:** *What happens if a user deletes their account mid-Saga while a compensation is pending?* — Compensations must be designed to handle missing/soft-deleted records gracefully (e.g., tombstones or ledger credit entries).
- **Common Trap:** Treating compensations as "best-effort" fire-and-forget HTTP calls.
</details>

<details>
<summary>8. [Advanced] How does the Saga pattern handle "commutativity" when two Sagas touch the same record concurrently?</summary>

- **Concise Answer (2–5 sentences):** If Saga A increments a balance (`+10`) and Saga B decrements it (`-20`), using relative deltas (`UPDATE accounts SET balance = balance + delta`) rather than absolute overwrites (`SET balance = 110`) ensures the operations commute—regardless of execution or compensation order, the final balance is exact without needing long-lived locks.
- **Go Deeper:** Non-commutative operations (like overwriting a status field from `DRAFT` $\to$ `APPROVED` $\to$ `CANCELLED`) cannot be safely interleaved without a **semantic lock** or optimistic version check (`WHERE version = v`).
- **Likely Follow-Up:** *What if `balance = balance - 20` could go negative?* — Add a guard `WHERE balance >= 20` so the local ACID check rejects overdrafts atomically.
- **Common Trap:** Writing `SET balance = new_balance` computed in application memory—this causes classic lost updates under concurrent Sagas.
</details>

---

## 13. Practice Problems with Solutions

### Problem 1: Designing a Travel Booking Saga
A travel app books a trip across 3 services: `FlightService`, `HotelService`, and `NotificationService` (sends confirmation email—cannot be unsent!).
1. Order the steps and identify the **Compensatable**, **Pivot**, and **Retryable** transactions.
2. What happens if `HotelService` fails?

<details>
<summary>Solution</summary>

1. **Order:**
   - $T_1$: `FlightService.ReserveFlight()` (**Compensatable** via $C_1$: `CancelFlight`).
   - $T_2$: `HotelService.BookHotel()` (**Pivot Transaction** — once both flight and hotel are booked, the trip is confirmed).
   - $T_3$: `NotificationService.SendEmail()` (**Retryable** — cannot be un-sent, so it must run *after* the pivot and retry until delivered).
2. If `HotelService.BookHotel()` fails, $T_3$ never runs, and the orchestrator executes $C_1$ (`FlightService.CancelFlight()`) with idempotent retries until the flight reservation is released.

</details>

### Problem 2: 2PC Failure Scenarios
In a 2PC transaction with Coordinator `C` and Participants `P1`, `P2`:
1. `P1` votes `YES`, `P2` crashes before receiving `PREPARE`. What does `C` do? Are locks held forever?
2. `P1` and `P2` both vote `YES`. `C` writes `COMMIT` to its WAL and immediately crashes before sending `COMMIT` to `P1`/`P2`. What state are `P1` and `P2` in, and how is it resolved?

<details>
<summary>Solution</summary>

1. `C` times out waiting for `P2`, logs `ABORT`, and sends `ABORT` to `P1`. `P1` rolls back and releases its locks. **No indefinite blocking.**
2. `P1` and `P2` are **in-doubt** and **blocked holding their locks**. When `C` restarts, it reads `COMMIT` from its WAL and resends `COMMIT` to `P1` and `P2`, which commit and release their locks.

</details>

---

## 14. Further Reading
- [Hector Garcia-Molina & Kenneth Salem — Sagas (1987)](https://www.cs.cornell.edu/andru/cs711/2002fa/reading/sagas.pdf)
- [Chris Richardson — Microservices Patterns: Pattern: Saga](https://microservices.io/patterns/data/saga.html)
- [Chris Richardson — Pattern: Transactional Outbox](https://microservices.io/patterns/data/transactional-outbox.html)
- [Martin Kleppmann — Designing Data-Intensive Applications, Chapter 9 (2PC & Consensus)](https://dataintensive.net/)

---
**Navigation:** [Previous: ACID vs BASE](./03-acid-vs-base.md) | [Module Index](./README.md) | [Next: Consistency Models](./05-consistency-models.md)
