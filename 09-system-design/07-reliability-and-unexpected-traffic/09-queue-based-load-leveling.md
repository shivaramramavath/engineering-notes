# Queue-Based Load Leveling (System Design Pattern)

> Decouple spiky producers from fixed-capacity consumers with a durable message queue so burst traffic buffers smoothly instead of crushing downstream databases and workers.

| Metadata | Value |
| :--- | :--- |
| **Category** | Scalability / Reliability / Unexpected Traffic |
| **Level** | Intermediate |
| **Prerequisites** | [Backpressure End-to-End](./08-backpressure-end-to-end.md), [Messaging & Queues](../../06-project-patterns/README.md) |
| **Time to Read** | 20 minutes |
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

Many workloads—webhooks, video transcoding, order fulfillment, notification fan-out, audit logging—experience **10x–100x bursts** over seconds or minutes while downstream services (SQL databases, third-party payment/email APIs, GPU workers) have **rigid throughput ceilings**.
- Provisioning downstream databases for peak `100x` bursts is prohibitively expensive and often impossible (e.g., third-party API rate limits).
- Calling downstream services synchronously during a spike exhausts connection pools, triggers timeouts, and drops user writes.

Queue-Based Load Leveling places a **durable, high-throughput queue** (Kafka, SQS, RabbitMQ) between producers and consumers to **flatten peaks into steady consumption**.

---

## 2. Forces & Constraints

| Force | Tension |
| :--- | :--- |
| **Async Acceptance vs. Immediate Feedback** | Producers return `202 Accepted` quickly, but clients cannot immediately see final processing results without polling/WebSockets/webhooks. |
| **Queue Retention vs. Storage Cost** | Long spikes require enough disk/broker retention to hold the backlog without dropping messages. |
| **At-Least-Once Delivery vs. Idempotency** | Retries and consumer crashes mean workers *will* process duplicates; consumers must be idempotent. |
| **Drain Time vs. SLA** | If a spike builds a 30-minute backlog, low-latency SLA items stuck behind bulk items will miss their deadlines unless prioritized. |

---

## 3. The Pattern & Diagram

```mermaid
flowchart LR
    P["Spiky Producers (10x–100x)"] -->|"202 Accepted (Fast Write)"| Q["Durable Queue (Kafka / SQS)"]
    Q -->|"Steady Pull (Fixed Rate)"| W1["Worker Pool (Autoscaled / Capped)"]
    W1 -->|"Controlled Connections"| DB["Database / 3rd-Party API"]
    W1 -->|"On Repeated Failure"| DLQ["Dead-Letter Queue (DLQ)"]
```
*Legend: Producers append at burst speed; the queue absorbs the spike; workers pull at a rate the Database/3rd-Party API can safely sustain.*

---

## 4. Step-by-Step Flow

1. **Ingress Validation & Enqueue:** The API tier validates the request, assigns an `idempotency_key`, writes the event to the durable queue (Kafka 4.0 KRaft partition or SQS), and immediately returns `202 Accepted` (plus a `job_id` if the client needs to track status).
2. **Buffering the Spike:** During a burst, queue depth (consumer lag) grows on disk/brokers while the API tier stays fast (`< 10 ms` enqueue).
3. **Steady Consumption:** Worker instances pull batches at a controlled rate (bounded by worker count, semaphore, or token bucket matching downstream capacity).
4. **Failure Isolation:** Poison pills (malformed messages) or persistent downstream errors are retried with backoff and eventually routed to a **Dead-Letter Queue (DLQ)** so they don't block the queue head.
5. **Drain & Scale Down:** Once the burst ends, workers drain the backlog at full safe capacity until lag returns to zero.

---

## 5. Worked Simulation / Numbers & Behaviour Under Traffic Spikes

### Worked Capacity & Drain Math (Simulation, Illustrative)

From `E:\Learning\SD-scratch\part2_reliability_sim.py` (`sim_queue_leveling`, `"simulation, illustrative"`):
- **Steady state:** `1,000 req/s`
- **Worker + DB safe ceiling:** `2,000 req/s` (`2x` steady state)
- **10x Spike:** `10,000 req/s` for `60 seconds`, average message size `2 KB` (`2,048 bytes`)

1. **Net backlog growth rate during spike:** $10,000 - 2,000 = 8,000\text{ msgs/s}$
2. **Peak backlog at $t = 60\text{ s}$:** $8,000 \times 60 = 480,000\text{ messages}$
3. **Peak queue storage needed:** $480,000 \times 2,048\text{ B} = 983,040,000\text{ B} \approx \mathbf{937.5\text{ MB}}$ (trivial for Kafka/SQS)
4. **Drain time after spike returns to steady `1,000 req/s`:**
   - Excess drain capacity = $2,000 - 1,000 = 1,000\text{ msgs/s}$
   - Drain time = $480,000 / 1,000 = \mathbf{480\text{ s}\ (8\text{ minutes})}$

### Behaviour Under 10x & 100x Unexpected Traffic

- **10x Spike (`10,000 req/s` for 1 min):** Absorbed with `< 1 GB` of queue storage; downstream DB never sees more than `2,000 req/s`. Latency of *processing* rises to `~4–8 min` at the tail, while *API ingress latency* stays `< 10 ms`.
- **100x Spike (`100,000 req/s` for 5 min):**
  - **Queue partition/broker limits:** A single Kafka partition or RabbitMQ queue cannot ingest `100,000 msgs/s` (`~200 MB/s`). You need **sharded/partitioned topics** (e.g., `64–128` partitions) and batching (`linger.ms`, compression) at producers.
  - **Drain math:** $98,000 \times 300\text{ s} = 29.4\text{ M messages}$ (`~56 GB`), taking `~8.2 hours` to drain at `1,000 req/s` headroom! At 100x, you must combine load leveling with **autoscaling workers** (e.g., KEDA) *if* downstream allows, or **priority queues + TTL/load shedding** so stale non-critical jobs expire instead of starving fresh traffic for hours.

---

## 6. Where It Breaks

1. **Synchronous UX Requirements:** You cannot use queue-based load leveling for synchronous user actions that require immediate confirmation (e.g., login, real-time search, synchronous card authorization) unless you redesign the UX to be async.
2. **Queue Head-of-Line Blocking & Starvation:** If a 100x batch of low-priority bulk emails enters the same FIFO queue as password-reset emails, password resets wait hours to drain.
3. **Partition Skew / Hot Keys:** In Kafka, partitioning by `tenant_id` means one viral tenant (`100x` traffic) floods a single partition and stalls a single consumer while other partitions sit idle.
4. **Poison Pill Loops:** A single corrupt message that crashes the worker on every redelivery halts partition progress unless moved to a DLQ after `N` attempts.
5. **Broker Saturation:** If producers don't set timeouts and backpressure, a saturated queue broker causes producers to block and OOM.

---

## 7. Variants & Combining with Other Patterns

- **Priority Queues (Multi-Topic / Tiered):** Maintain separate `high-priority` (password resets, payments) and `bulk` (marketing, analytics) queues; workers always drain `high-priority` first (with weighted fair queueing to prevent total bulk starvation).
- **Competing Consumers + KEDA:** Scale worker pods from `2` to `50` based on queue lag, capped at the DB's safe connection limit.
- **Transactional Outbox:** Ensures DB state changes and queue publishes happen atomically without distributed 2PC.
- **Backpressure at Ingress:** Bound the queue's max retention/depth; if a 100x spike threatens broker disk, shed low-priority producers with `429` + `Retry-After`.

---

## 8. Real-World Examples (DOCUMENTED / INFERRED)

- **DOCUMENTED — Apache Kafka 4.0 (KRaft + KIP-848, 2025):** Kafka decouples producers and consumers via partitioned append-only logs on disk; Kafka 4.0 removes ZooKeeper in favor of KRaft metadata consensus and introduces KIP-848 for faster consumer group rebalancing under spiky consumer scaling (https://kafka.apache.org/).
- **DOCUMENTED — AWS SQS + Lambda / ECS Architecture Guidance:** AWS explicitly documents Queue-Based Load Leveling using SQS in front of RDS/DynamoDB, using `ReservedConcurrency` on Lambda consumers to cap downstream DB connections during traffic spikes (https://docs.aws.amazon.com/).
- **INFERRED — Payment Webhook & Notification Platforms (e.g., Stripe/Twilio-style pipelines):** Webhook delivery engines buffer bursts of merchant events in partitioned queues and pace per-merchant HTTP deliveries with token buckets so a burst from one merchant doesn't overwhelm either the platform or the merchant's own endpoint.

---

## 9. Interview Questions

<details>
<summary>1. When is Queue-Based Load Leveling the WRONG pattern?</summary>

When the caller **must** have an immediate, synchronous result tied to downstream state—such as authentication, inventory reservation during final checkout, or real-time fraud blocking. Adding a queue there just adds latency and complexity without hiding the synchronous dependency.
</details>

<details>
<summary>2. How do you prevent a bulk tenant from starving real-time users in a shared queue?</summary>

Split into **separate priority queues** (`critical` vs. `bulk`), or use **per-tenant fair queueing / virtual queues** (shuffle-sharding tenants across topics) so a single noisy neighbor's 100x spike only fills their own lane.
</details>

<details>
<summary>3. Your queue has 10 million messages backed up after a 100x spike, and each message takes 10 ms to process. How do you recover faster without melting the DB?</summary>

First, check if old messages have **expired business value** (e.g., stale push notifications or price alerts)—drop anything older than a TTL (e.g., 15 minutes). Second, **batch writes** (e.g., insert 100 rows per SQL transaction instead of 1) to multiply DB throughput `5x–10x` without adding connections. Third, route new traffic to a `high-priority` queue while draining the backlog on a capped background pool.
</details>

<details>
<summary>4. Why must consumers be idempotent when using Queue-Based Load Leveling?</summary>

Distributed queues guarantee **at-least-once** delivery (exactly-once across external DBs/APIs is either impossible or prohibitively slow). If a worker processes a message and crashes *before* committing the Kafka offset or deleting the SQS message, another worker will re-process it. Store a unique `idempotency_key` in the target DB (unique constraint) or Redis to make retries safe.
</details>

<details>
<summary>5. In Kafka, if you have 10 partitions and scale workers to 20 pods, what happens during a spike?</summary>

**10 of the 20 pods sit completely idle.** In Kafka's consumer group model, each partition is assigned to at most one consumer per group. To scale consumers beyond 10, you must either increase partition count ahead of time or decouple consumption from processing (e.g., consumer threads pull from Kafka and hand off to an internal worker pool, carefully managing offset commits).
</details>

---

## 10. Further Reading

- [Backpressure End-to-End](./08-backpressure-end-to-end.md)
- [Autoscaling (HPA, VPA, KEDA)](./10-autoscaling.md)
- [Apache Kafka Documentation (KRaft & KIP-848)](https://kafka.apache.org/)

---

**Navigation:** [Prev: Backpressure End-to-End](./08-backpressure-end-to-end.md) | [Module Index](./README.md) | [Next: Autoscaling](./10-autoscaling.md)
