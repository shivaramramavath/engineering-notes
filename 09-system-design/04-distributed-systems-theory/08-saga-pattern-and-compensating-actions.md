# Saga Pattern and Compensating Actions (System Design Pattern)

> Breaking distributed transactions into a sequence of local ACID transactions paired with idempotent compensating actions—trading strict isolation for high availability under 10x–100x load.

| Metadata | Value |
| :--- | :--- |
| **Category** | Reliability / Messaging |
| **Level** | Intermediate |
| **Prerequisites** | [07 — Distributed Transactions: 2PC and 3PC](./07-distributed-transactions-2pc-3pc.md), [Consistency & Concurrency Patterns](../../06-project-patterns/consistency-and-concurrency/README.md) |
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

In a microservice or multi-database architecture (e.g., `Order Service` -> `Payment Service` -> `Inventory Service` -> `Shipping Service`), you need business-level atomicity ("either the order is fully placed, or payment is refunded and inventory is released") **without** holding cross-service distributed locks (2PC), which kill availability and collapse under 10x traffic spikes.

## 2. Forces & Constraints

1. **No Cross-Service Rollback:** Once `Payment Service` commits a local transaction, a traditional `ROLLBACK` cannot undo it. You must execute a new **compensating transaction** (e.g., `refund_payment()`).
2. **Lack of Isolation (ACD, not ACID):** Intermediate states (`ORDER_PENDING`, `FUNDS_RESERVED`) are visible to concurrent requests while the Saga is still in flight.
3. **Partial Failures & Retries:** Network timeouts can leave a step in an unknown state; both forward steps and compensations **must be idempotent** and retried until completion (backward recovery or forward recovery).
4. **Pivot Transaction:** There is a point of no return (e.g., charging a card or dispatching a physical shipment) after which you must **retry forward** rather than compensate backward.

## 3. The Pattern & Diagram

```mermaid
flowchart LR
    Orch["Saga Orchestrator<br/>(Persistent State Machine)"] -->|T1: Reserve Inventory| Inv["Inventory DB"]
    Orch -->|T2: Charge Card (Pivot)| Pay["Payment DB"]
    Orch -->|T3: Create Shipment| Ship["Shipping DB"]
    Ship -.->|T3 Fails!| Orch
    Orch -.->|C2: Refund Card| Pay
    Orch -.->|C1: Release Inventory| Inv
```

*Legend: Solid arrows show forward local ACID transactions (`T1..T3`); dashed arrows show backward compensating actions (`C2, C1`) triggered when `T3` fails.*

## 4. Step-by-Step Flow

1. **T1 (`Create Order` — Compensatable):** Order Service persists `order_id` with status `PENDING` (**Semantic Lock**) and starts the Saga log.
2. **T2 (`Reserve Inventory` — Compensatable):** Inventory Service decrements `available_qty` (or increments `reserved_qty`) in a local ACID transaction, keyed by `saga_id` for idempotency.
3. **T3 (`Charge Payment` — Pivot / Compensatable):** Payment Service charges the customer using `idempotency_key = saga_id`.
4. **Failure Branch (e.g., T4 `Schedule Shipment` fails permanently):**
   - Orchestrator transitions state to `COMPENSATING`.
   - Executes **C3 (`Refund Payment`)**, then **C2 (`Release Inventory`)**, then **C1 (`Mark Order CANCELLED`)** in reverse order.
   - Retries compensations with exponential backoff + jitter until `200 OK` (or routes to a **Dead-Letter Queue / Manual Ops** after max attempts).

## 5. Worked Simulation / Numbers & Behaviour Under Traffic Spikes

Calculations verified in `E:\Learning\SD-scratch\distributed_theory_part1_sim.py`:

1. **Expected RPC Amplification Under Failure Spikes:**
   Consider a 5-step Saga (`20 ms` per step = `100 ms` happy path). If Step 4 fails with probability $p$ and triggers 3 compensating actions:
   $$\mathbb{E}[\text{Steps}] = (1 - p) \cdot 5 + p \cdot (4 + 3)$$
   - **1x Normal ($p = 0.1\%$):** $\mathbb{E}[\text{Steps}] = \mathbf{5.002}$ (`~100 ms`)
   - **10x Spike ($p = 5.0\%$ downstream timeouts):** $\mathbb{E}[\text{Steps}] = \mathbf{5.100}$
   - **100x Degradation ($p = 25.0\%$ failure rate):** $\mathbb{E}[\text{Steps}] = \mathbf{5.500}$ (+ retry traffic!)
   If compensations also hit a saturated Payment/Inventory service without **backoff + jitter** and **circuit breakers**, compensating traffic compounds the outage.

2. **Behaviour Under 10x / 100x Load:**
   - **10x:** Because no distributed DB locks are held across steps, throughput scales linearly with local DB capacity and worker concurrency.
   - **100x:** Long-running Sagas accumulate `PENDING` state in the orchestrator DB and `reserved` inventory rows. Mitigate with **TTL-based reservation expiry** (auto-release `PENDING` holds after 15 minutes) and **backpressure / queue shedding** at Saga ingress.

## 6. Where It Breaks

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Dirty Reads / Lost Updates** | User cancels order *while* payment is in flight; double refund or stuck state | Saga lacks Isolation (`I` in ACID) | Use **Semantic Locks** (`status = PENDING`), **Commutative Updates**, and **Pessimistic View** (update balances safely) |
| **Compensation Fails Repeatedly** | Inventory stays reserved forever after failed payment | Downstream service down during rollback | Compensations must be **idempotent & retriable** via durable queue + DLQ + alerting |
| **Dual-Write Lost Event** | Order committed to DB, but Kafka event to start Saga never published | App crashes between DB commit and broker publish | Use **Transactional Outbox + CDC** (see [10 — Outbox and CDC](./10-outbox-and-cdc-patterns.md)) |
| **Choreography Spaghetti** | Cyclic events, impossible to trace order state | 8+ services emitting/listening to each other's events | Switch to **Orchestration** (Temporal / Step Functions / custom state machine) when steps > 3–4 |

## 7. Variants & Combining with Other Patterns

- **Choreography:** Services emit domain events (`OrderCreated`, `PaymentCharged`) via Kafka/SNS without a central coordinator. Great for 2–3 simple steps; hard to debug at 6+ steps.
- **Orchestration:** A central state machine (e.g., Temporal, AWS Step Functions, or an orchestrator service) commands each participant. Clear visibility, centralized retry/timeout policies, easier compensation ordering.
- **Combine With:**
  - **Idempotency Keys** ([09](./09-idempotency-and-exactly-once-myth.md)) so retries of `T_i` or `C_i` never double-charge or double-refund.
  - **Transactional Outbox** ([10](./10-outbox-and-cdc-patterns.md)) so local DB state and Saga messages commit atomically.

## 8. Real-World Examples (DOCUMENTED / INFERRED)

- **DOCUMENTED (Uber / Temporal & Cadence, 2017–2024):** Uber built Cadence (which evolved into Temporal) to orchestrate long-running, failure-prone distributed workflows (trip lifecycle, driver payouts, Uber Eats orders) using durable execution and compensating activities rather than cross-service 2PC locks ([Temporal / Cadence Architecture](https://temporal.io/)).
- **INFERRED (E-Commerce Checkout):** Large marketplaces separate `Reserve Inventory` (compensatable with TTL), `Authorize Card` (compensatable via void), and `Capture/Fulfill` (pivot + forward retry) using orchestrated Sagas backed by outbox tables.

## 9. Interview Questions

<details>
<summary>1. [Basic] What is the difference between Choreography and Orchestration in a Saga?</summary>

- **Concise Answer:** In **Choreography**, services react to each other's events without a central brain; in **Orchestration**, a central coordinator explicitly invokes each step and triggers compensations on failure.
- **Go Deeper:** Choreography avoids a central orchestrator bottleneck for 2–3 services, while Orchestration prevents cyclic dependencies and makes observability/timeouts trivial for complex workflows.
- **Common Trap:** Claiming Orchestration re-introduces a single point of failure—modern orchestrators (Temporal, DB-backed state machines) are stateless workers backed by a replicated durable store.
</details>

<details>
<summary>2. [Intermediate] Why doesn't a Saga provide the "I" (Isolation) in ACID, and what anomalies can happen?</summary>

- **Concise Answer:** Because each step commits its local transaction immediately, other concurrent transactions can read intermediate state (**dirty read**) or overwrite it before a compensation runs (**lost update**).
- **Go Deeper:** Countermeasures include **Semantic Locks** (`status = PENDING` blocks conflicting mutations), **Commutative Updates** (add/subtract deltas instead of overwriting absolute values), and **Reread Value** checks before mutating.
- **Common Trap:** Assuming Saga gives full ACID across microservices.
</details>

<details>
<summary>3. [Intermediate] What is a "Pivot Transaction" in a Saga?</summary>

- **Concise Answer:** The step that acts as the point of no return—if it fails, you compensate backward; once it succeeds, the Saga **must** complete forward (retrying subsequent steps until success).
- **Go Deeper:** Identifying the pivot (e.g., non-refundable external API call or physical dispatch) lets you order **compensatable** steps *before* the pivot and **retriable** steps *after* the pivot.
- **Common Trap:** Putting an irreversible action at Step 1 before checking inventory or fraud.
</details>

<details>
<summary>4. [Advanced] What happens if a compensating action itself fails (e.g., `Refund` times out)? Can you compensate a compensation?</summary>

- **Concise Answer:** No—you cannot simply "give up" on a compensation. Compensating actions must be **retriable (idempotent)** until they succeed, backed by a durable queue and a Dead-Letter Queue (DLQ) with automated/human reconciliation alerts.
- **Go Deeper:** This is why compensatable steps must be designed to never fail permanently due to business logic (e.g., releasing reserved inventory should always be valid).
- **Common Trap:** Treating a failed compensation with a `try/catch { log.error() }` block.
</details>

<details>
<summary>5. [Advanced] Under a 100x flash-sale spike, how do Saga "Semantic Locks" on inventory avoid becoming a bottleneck?</summary>

- **Concise Answer:** Set a strict **reservation TTL** (e.g., 10–15 minutes) on `reserved_qty` so abandoned carts/failed Sagas don't lock stock forever, and use atomic `UPDATE inventory SET reserved = reserved + 1 WHERE available - reserved >= 1` rather than pessimistic row-level `SELECT ... FOR UPDATE` held across HTTP calls.
- **Go Deeper:** For extreme hot-key SKUs, shard inventory into multiple buckets or front the Saga with an edge token-bucket / virtual waiting room.
- **Common Trap:** Holding a database row lock while waiting for a downstream Payment Service HTTP call.
</details>

---

## 10. Further Reading
- [Sagas (Garcia-Molina & Salem, SIGMOD 1987)](https://www.cs.cornell.edu/andru/cs711/2002fa/reading/sagas.pdf)
- [Microservices Patterns — Saga Pattern (Chris Richardson)](https://microservices.io/patterns/data/saga.html)
- [Temporal Durable Execution](https://temporal.io/)

---

**Navigation:** [Prev: Distributed Transactions: 2PC and 3PC](./07-distributed-transactions-2pc-3pc.md) | [Module Index](./README.md) | [Next: Idempotency and the Exactly-Once Myth](./09-idempotency-and-exactly-once-myth.md)
