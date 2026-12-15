# Long-Running Workflows & Durable Execution (System Design Pattern)

> Persist every workflow step, timer, and activity result into an append-only execution history so multi-step business processes (sagas, payments, provisioning) survive crashes, deploys, and weeks-long waits without losing state.

| Metadata | Value |
| :--- | :--- |
| **Category** | Messaging & Reliability |
| **Level** | Intermediate / Advanced |
| **Prerequisites** | [09. Event Sourcing & CQRS](./09-event-sourcing-and-cqrs.md) |
| **Time to Read** | 25–35 minutes |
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
Distributed business workflows—such as order fulfillment (`ReserveInventory -> ChargeCard -> ShipOrder`), cloud VM provisioning, or 30-day subscription trials—span seconds to months and call unreliable external APIs.
- **In-memory orchestration fails:** If a service crashes or deploys mid-flight, local variables and `sleep(7 days)` timers vanish.
- **Ad-hoc cron + DB state tables rot:** Manually maintaining `status = 'CHARGING_RETRY_3'` columns, polling loops, and compensating rollback logic across 10 microservices quickly becomes an unmaintainable tangle of race conditions and zombie states.

## 2. Forces & Constraints
- **Deterministic replay requirement:** To recover a crashed workflow from its event history without re-executing already-completed side effects (like charging a credit card twice!), workflow orchestration code must be **deterministic** (no raw `Date.now()`, `Math.random()`, or direct network I/O inside workflow logic—only inside **Activities**).
- **Persistence write amplification:** Every state transition appends an event to the durable history store, multiplying DB writes relative to workflow start rate.
- **Timer thundering herds:** Scheduling millions of workflows to wake up at the exact same wall-clock boundary (e.g., `00:00:00 UTC` billing) creates massive spike storms.

## 3. The Pattern & Diagram
A **Durable Execution** engine (e.g., Temporal, Cadence, Restate, AWS Step Functions) separates:
1. **Workflow Server (History & Matching):** Persists the append-only **History Log** per `workflow_id`, manages durable **Timers**, and dispatches tasks onto **Task Queues** (Workflow Tasks vs. Activity Tasks).
2. **Stateless Workers:** Poll task queues, execute deterministic workflow code (replaying history on cache miss), and run non-deterministic side effects (HTTP/DB calls) inside **Activities** with automatic retries and **Saga compensations**.

```mermaid
flowchart LR
    C["Client"] -->|"StartWorkflow(order-42)"| TS["Workflow Server (History + Timers)"]
    TS -->|"Write History"| HDB["History DB (Cassandra / Postgres)"]
    TS -->|"Dispatch Workflow Task"| WQ["Workflow Task Queue"]
    WQ --> W["Stateless Worker (Deterministic Replay)"]
    W -->|"Schedule Activity"| TS
    TS -->|"Dispatch Activity Task"| AQ["Activity Task Queue"]
    AQ --> AW["Activity Worker (ChargeCard / Saga)"]
    AW -->|"Heartbeat / Result"| TS
```
*Legend: The Workflow Server persists every transition in the History DB and routes tasks via queues to stateless workers; workers replay history deterministically to reconstruct exact execution state.*

## 4. Step-by-Step Flow
1. **Start:** Client calls `StartWorkflow("order-42")`. Server writes `WorkflowExecutionStarted` to History DB and enqueues a Workflow Task.
2. **Decision & Activity Scheduling:** A Worker polls the Workflow Task, runs workflow code up to `await chargeCard()`, and returns a command `ScheduleActivityTask(ChargeCard)`. Server records `ActivityTaskScheduled` and pushes it to the Activity Task Queue.
3. **Side-Effect Execution:** An Activity Worker executes `ChargeCard` (with idempotency key `order-42-charge`). If the payment gateway times out, the server automatically retries with exponential backoff; for long tasks, the worker sends periodic **heartbeats**.
4. **Durable Timer / Crash Recovery:** If the workflow hits `await sleep(30 days)`, the server persists a durable timer and frees all worker RAM. If a worker crashes mid-replay, another worker pulls the history, replays past completed activities (returning cached results from history—zero duplicate charges!), and resumes cleanly.
5. **Saga Compensation:** If `ShipOrder` fails permanently after `ChargeCard` succeeded, the workflow catches the error and executes compensating activities (`RefundCard`, `ReleaseInventory`) with the same durability guarantees.

## 5. Worked Simulation / Numbers & Behaviour Under Traffic Spikes
**Scenario (simulation, illustrative):** Each workflow executes **20 state transitions** (start, 5 activities $\times$ scheduled/started/completed, 2 timers, completion), with $1\text{ KiB}$ per history event ($20\text{ KiB}$ total history per workflow).

- **Formulas:**
  $$\text{Transitions/s} = \text{Workflows/s} \times 20, \quad \text{History Write Rate (MiB/s)} = \frac{\text{Transitions/s} \times 1{,}024\text{ B}}{1024^2}$$

| Load Multiplier | Workflow Start Rate | DB State Transitions/s | History Write Throughput |
| :--- | :--- | :--- | :--- |
| **1x (Baseline)** | $1{,}000\text{ wf/s}$ | $20{,}000\text{ transitions/s}$ | **$19.53\text{ MiB/s}$** |
| **10x (Spike)** | $10{,}000\text{ wf/s}$ | $200{,}000\text{ transitions/s}$ | **$195.31\text{ MiB/s}$** |
| **100x (Extreme)** | $100{,}000\text{ wf/s}$ | $2{,}000{,}000\text{ transitions/s}$ | **$1{,}953.12\text{ MiB/s}$ ($1.91\text{ GiB/s}$)** |

**Midnight Timer Thundering Herd (simulation, illustrative):**
- Suppose **1,000,000** subscription workflows all schedule `sleepUntil("2026-01-01T00:00:00Z")`.
- Without jitter: At `00:00:00Z`, $1{,}000{,}000$ tasks fire simultaneously. With worker capacity $= 10{,}000\text{ tasks/s}$, backlog takes $\frac{1{,}000{,}000}{10{,}000} = \mathbf{100\text{ s}}$ to drain (while saturating History DB & task queues).
- With $\pm 15\text{ min}$ ($900\text{ s}$) deterministic jitter: Burst smooths to $\frac{1{,}000{,}000}{900} = \mathbf{1{,}111\text{ tasks/s}}$—**$11\%$** of worker capacity, zero backlog!

**Behaviour across 1x -> 10x -> 100x:**
- **1x ($1\text{k wf/s}$):** Single-region PostgreSQL/MySQL persistence handles $20\text{k}$ transitions/s comfortably with sticky worker caches ($>95\%$ cache hit rate, avoiding history replay).
- **10x ($10\text{k wf/s}$):** $200\text{k}$ transitions/s saturates a single Postgres primary. Requires **sharded history partitions** (Cassandra/ScyllaDB or sharded MySQL/Postgres) and **worker task-queue rate limiting** so a burst of workflows doesn't DDoS downstream payment/email APIs.
- **100x ($100\text{k wf/s}$):** $2\text{M}$ transitions/s requires **multi-cluster / regional Temporal namespaces**, strict history size caps (`Continue-As-New` every few thousand events), and aggressive sticky-cache sizing to avoid replaying huge histories on worker restarts.

## 6. Where It Breaks
- **Non-determinism bugs on code deploy:** Changing workflow branching logic while 100,000 workflows are mid-flight causes `NonDeterministicError` during replay. **Fix:** Use workflow versioning (`patched()` / `GetVersion()`) or task-queue worker versioning.
- **Unbounded history growth:** An entity workflow running for months in a `while(true)` loop accumulates $50{,}000+$ events, making every replay take seconds and blowing DB/memory limits. **Fix:** Periodically call **`Continue-As-New`** to start a fresh execution carrying only the compact summary state.
- **Activity worker starvation vs. downstream overload:** Unlimited concurrent activity workers will happily DDoS your own payment DB during a 10x backlog drain. **Fix:** Set `MaxTaskQueueActivitiesPerSecond` on the task queue.

## 7. Variants & Combining with Other Patterns
- **Orchestration (Temporal / Step Functions) vs. Choreography (Kafka Events):**
  - *Choreography* (services reacting to Kafka topics) decouples teams well for simple pipelines, but global state and multi-step rollbacks (Sagas) are hard to trace.
  - *Orchestration* centralizes the workflow state machine in code with built-in visibility, retries, timers, and Saga compensation.
- **Transactional Outbox + Temporal:** Use [10. CDC / Outbox](./10-change-data-capture-debezium.md) to reliably trigger a Temporal workflow when an order row is committed.

## 8. Real-World Examples (DOCUMENTED / INFERRED)
- **DOCUMENTED — Temporal (originally Uber Cadence):** Built at Uber to replace brittle cron/queue state machines for trip/driver lifecycle, billing, and infrastructure provisioning; separates sharded History Service, Matching Service (task queues), and stateless Worker processes ([Temporal Architecture Docs](https://docs.temporal.io/)).
- **DOCUMENTED — Stripe / Coinbase / Netflix (Durable Workflows):** Payment processors and cloud platforms use durable execution (Temporal / Cadence / custom state machines) to guarantee idempotent multi-day payout retries and Saga rollbacks without manual reconciliation scripts.

## 9. Interview Questions

<details>
<summary>1. [Basic] How does Temporal resume a crashed workflow without charging a customer's credit card a second time?</summary>

- **Concise Answer:** Completed activity results are persisted in the workflow's History Log. On recovery, the new worker replays the workflow code from the beginning, but whenever it encounters an already-completed activity, it injects the **recorded result from history** instead of re-executing the activity.
- **Go Deeper:** Because replay relies on executing the exact same sequence of commands, workflow code must be deterministic—never call `time.Now()` or `rand()` directly (use the SDK's deterministic wrappers, which record values in history).
- **Common Trap:** Putting an HTTP call directly inside workflow code instead of inside an Activity—which *will* re-execute on every replay!
</details>

<details>
<summary>2. [Intermediate] When should you choose Orchestration (Temporal) over Choreography (Kafka events)?</summary>

- **Concise Answer:** Choose **Orchestration** when a workflow has complex branching, multi-step rollbacks (Sagas), long-lived timers/sleeps, or strict SLA visibility; choose **Choreography** for simple, loosely coupled pub-sub fan-out where services don't need coordinated rollback.
- **Go Deeper:** In choreography, debugging *"why did order 42 get stuck between 5 microservices?"* requires stitching distributed traces; in orchestration, the workflow history gives a single source of truth.
- **Common Trap:** Building a 12-step Saga with timers and compensations purely via Kafka choreography—resulting in a distributed state machine spread across 12 repos.
</details>

<details>
<summary>3. [Intermediate] What is the "Continue-As-New" pattern and why is it mandatory for long-running entity workflows?</summary>

- **Concise Answer:** `Continue-As-New` atomically closes the current workflow execution and starts a brand-new execution with the same `workflow_id`, passing only the current compact state—preventing the History Log from growing without bound.
- **Go Deeper:** Without `Continue-As-New` (e.g., every 1,000 iterations), a daily subscription workflow running for 5 years accumulates tens of thousands of events, causing multi-second replay latency and hitting history size limits.
- **Common Trap:** Treating a durable workflow like an infinite `while (true)` loop in a normal daemon.
</details>

<details>
<summary>4. [Advanced] How do you deploy a breaking change to workflow logic when 50,000 workflows are currently sleeping mid-execution?</summary>

- **Concise Answer:** Use **Workflow Versioning** (`GetVersion` / `patched` APIs) to keep the old code path for in-flight histories and run the new path for newly started workflows, or route new versions to versioned **Worker Build IDs / Task Queues**.
- **Go Deeper:** You only delete the old `if version == 1` branch once all workflows started before the deploy have completed or continued-as-new.
- **Common Trap:** Editing workflow steps in place and deploying, causing `NonDeterministicError` across all 50,000 waking workflows.
</details>

<details>
<summary>5. [Scenario] 1,000,000 users' free trials expire at midnight UTC, waking up 1M workflows at once and crushing your email/billing downstream APIs. How do you prevent this?</summary>

- **Concise Answer:** Two defenses: (1) add **deterministic jitter** (e.g., `hash(user_id) % 900s`) to trial-expiration timers so wakeups spread over 15 minutes, and (2) configure **Activity Task Queue rate limiting** (`MaxTaskQueueActivitiesPerSecond`) so workers drain backlogs at a safe pace for downstream APIs.
- **Go Deeper:** Also separate critical billing activities from low-priority email activities onto separate task queues so a slow email provider never starves billing workers.
- **Common Trap:** Scaling worker pods to 500 replicas to clear the midnight spike—which just DDoS-es your own downstream database/payment gateway 10x faster.
</details>

## 10. Further Reading
- [Temporal Documentation — Durable Execution & Architecture](https://docs.temporal.io/evaluate/why-temporal)
- [Temporal — Workflow Versioning & Continue-As-New](https://docs.temporal.io/workflows#continue-as-new)
- [Microservices.io — Saga Pattern](https://microservices.io/patterns/data/saga.html)

---

**Navigation:** [Prev: 11. Batch vs. Micro-Batch vs. Streaming](./11-batch-vs-microbatch-vs-streaming.md) | [Module Index](./README.md) | [Next: 13. Priority Queues & Delayed Jobs](./13-priority-queues-and-delayed-jobs.md)
