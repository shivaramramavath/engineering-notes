# Latency, Throughput, Bandwidth, and Little's Law

> How response time ($W$), arrival rate ($\lambda$), and concurrency ($L$) are mathematically locked together—and why latency degradation silently explodes in-flight concurrency during traffic spikes.

| Metadata | Value |
| :--- | :--- |
| **Category** | Foundations |
| **Level** | Beginner |
| **Prerequisites** | [Numbers Every Engineer Should Know](./04-numbers-every-engineer-should-know.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [What It Is & Why It Exists](#1-what-it-is--why-it-exists)
2. [Intuition & Mental Model](#2-intuition--mental-model)
3. [How It Works Inside](#3-how-it-works-inside)
4. [Worked Math / Estimation / Simulation](#4-worked-math--estimation--simulation)
5. [Scaling Behaviour (1x -> 10x -> 100x)](#5-scaling-behaviour-1x---10x---100x)
6. [Failure Modes & Traffic Spike Behaviour](#6-failure-modes--traffic-spike-behaviour)
7. [Trade-Offs & Alternatives](#7-trade-offs--alternatives)
8. [When to Use (and When NOT to Use)](#8-when-to-use-and-when-not-to-use)
9. [Interview Questions](#9-interview-questions)
10. [Further Reading](#10-further-reading)

---

## 1. What It Is & Why It Exists
- **Latency ($W$):** The time required to complete a single request or operation (measured in `ms` or `s`). Always specify percentiles (**p50**, **p95**, **p99**, **p99.9**) rather than averages, because tail latency governs user experience and fan-out calls.
- **Throughput ($\lambda$):** The rate of work completed per unit time (e.g., **QPS**, **RPS**, transactions/sec).
- **Bandwidth:** The maximum theoretical data transfer capacity of a channel (bits/sec, e.g., `10 Gbps` NIC). **Goodput** is the useful application payload bytes/sec after protocol headers and retransmissions.
- **Little's Law ($L = \lambda W$):** In any stable queueing system, the long-term average number of items in the system ($L$, concurrency) equals the average arrival rate ($\lambda$) multiplied by the average time an item spends in the system ($W$).

---

## 2. Intuition & Mental Model
Think of a **highway toll plaza**:
- **Latency ($W$):** How long it takes *one car* to pass through the toll booth.
- **Throughput ($\lambda$):** How many *cars per minute* exit the plaza.
- **Bandwidth:** How many *lanes* wide the highway is.
- **Little's Law ($L = \lambda W$):** If 60 cars/minute arrive ($\lambda = 1\text{ car/sec}$) and each car takes `10 s` at the booth ($W = 10\text{ s}$), there are on average $L = 1 \times 10 = 10$ cars inside the plaza at any instant. If a broken card reader slows service to `200 s`, the plaza suddenly holds **200 cars** ($20\times$ more) even though arrival rate $\lambda$ never changed!

> **Core Invariant:** You cannot increase latency $W$ without proportionally increasing in-flight concurrency $L$ (memory, threads, DB connections, sockets)—until a bounded resource saturates and the system collapses.

---

## 3. How It Works Inside
When arrival rate $\lambda$ approaches or exceeds service capacity $\mu$, queueing theory (M/M/1 and G/G/1 models) shows that wait time grows **non-linearly**—approaching infinity as utilization $\rho = \lambda / \mu \to 100\%$.

```mermaid
flowchart LR
    A[Arrivals lambda] --> Q[Queue / Connection Pool]
    Q --> S[Workers / Service mu]
    S --> D[Completed Responses]
    Q -.->|Bounded Capacity| X[429 / 503 Load Shed]
```
*Legend: Requests enter at rate $\lambda$, wait in queue, and are served at capacity $\mu$. Without bounded queues and load shedding, $W$ grows unboundedly when $\lambda > \mu$.*

### Why Averages Lie: Tail Latency & Fan-Out
If a single backend service has `p99 = 100 ms` (1% of calls are slow), and an API gateway makes **20 independent parallel calls** to render one page, the probability that *all 20* are fast is:
$$P(\text{all fast}) = 0.99^{20} \approx 0.818$$
Nearly **18.2%** of page loads will hit at least one slow call (`p99` becomes `p82` at the gateway!).

---

## 4. Worked Math / Estimation / Simulation

### Worked Little's Law: Normal (`10 ms`) vs Degraded (`200 ms`)
Using verified capacity figures from `E:\Learning\SD-scratch\sim_results.json`:
- **Baseline traffic:** `avg_qps = 2,314.8 QPS`
- **3x Peak traffic:** `peak_3x_qps = 6,944.4 QPS`
- **10x Spike traffic:** `peak_10x_qps = 23,148.1 QPS`

At **3x Peak ($\lambda = 6,944.4\text{ QPS}$)**:
1. **Healthy dependency ($W = 10\text{ ms} = 0.010\text{ s}$):**
   $$L = 6,944.4\text{ req/s} \times 0.010\text{ s} = 69.4\text{ concurrent in-flight requests}$$
2. **Degraded dependency ($W = 200\text{ ms} = 0.200\text{ s}$):**
   $$L = 6,944.4\text{ req/s} \times 0.200\text{ s} = 1,388.9\text{ concurrent in-flight requests}$$

**Takeaway:** A `20x` slowdown in a downstream DB or third-party API forces your API tier to hold **`1,388.9` open connections/goroutines/threads** instead of **`69.4`**—exhausting a 100-connection DB pool or 512-worker thread pool almost instantly.

### Queue Spike Simulation (`simulation, illustrative`)
From `E:\Learning\SD-scratch\sim_results.json` (`queue_spike`, modeling an intense burst where arrivals exceed worker capacity):

| Strategy | End Queue Depth | Requests Dropped | Requests Processed | Max Queue Wait |
| :--- | :--- | :--- | :--- | :--- |
| **Unbounded Queue (No Load Shed)** | `3,750` | `0` | `1,500` | `37.5 s` |
| **Bounded Queue (Load Shedding)** | `0` | `3,800` | `1,450` | `0.0 s` |

With an unbounded queue, **zero** requests are explicitly dropped, yet every caller waits up to `37.5 s`—well past client timeouts—meaning clients time out, retry, and waste server CPU on already-abandoned work. Bounded queues + fast `429`/`503` shedding keep `max_wait_s = 0.0 s` for the `1,450` requests that succeed.

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)
- **1x (`2,314.8 QPS`):** Utilization $\rho < 40\%$; Little's Law concurrency $L \approx 23$ at `10 ms`. Plenty of headroom for GC pauses and minor jitter.
- **10x (`23,148.1 QPS`):**
  - At `10 ms`, $L \approx 231.5$. If a dependency degrades to `200 ms`, $L \approx 4,630$.
  - NIC bandwidth, ephemeral ports, and DB connection pools saturate. You must introduce **connection pooling** (e.g., PgBouncer / Vitess), **read replicas**, and **async queues** for non-critical writes.
- **100x (`~231,480 QPS`):**
  - Single-region vertical scaling breaks. Requires **edge CDN caching** (absorbing 90%+ of reads before origin), **horizontal sharding**, **adaptive concurrency limits** (e.g., Netflix concurrency-limits / AIMD), and **prioritized load shedding**.

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Metastable queue buildup** | System stays slow long after spike ends | Unbounded queues accumulate `37.5 s` backlog; clients time out and retry | Bounded queues, LIFO/CoDel queue management, fast `503` load shedding |
| **Connection pool exhaustion** | `Timeout waiting for connection` errors | Downstream latency jumps (`10 ms` $\rightarrow$ `200 ms`), pushing $L$ past pool size | Circuit breakers, strict per-hop timeouts, bulkhead isolation |
| **Coordinated omission** | Load test shows `10 ms` p99, prod shows `5 s` | Benchmark client waits for response before sending next request (hiding queueing) | Use open-loop load generators (constant arrival rate $\lambda$) |
| **Fan-out tail amplification** | Gateway p95 degrades even when backends look healthy | Serial/parallel scatter-gather over 20+ shards amplifies `p99` | Hedged requests (bounded), partial/degraded responses, caching |

---

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **Increase Concurrency / Threads** | Absorbs brief I/O stalls | High RAM/context-switch overhead; pushes bottleneck to DB | I/O-bound services with spare downstream capacity |
| **Bounded Queue + Load Shedding** | Protects tail latency and prevents OOM | Drops excess requests (`429`/`503`) | Real-time APIs where stale work is useless |
| **Async Message Queue (Kafka/SQS)** | Smooths 10x–100x spikes; decouples $\lambda$ from $\mu$ | Eventual consistency; higher end-to-end latency | Emails, webhooks, analytics, billing events |
| **Hedged Requests** | Cuts tail latency on idempotent reads | Multiplies traffic by `1 + hedge_rate` (dangerous at 100% load) | Read-heavy fan-out with spare capacity & strict hedge budgets |

---

## 8. When to Use (and When NOT to Use)
- **Use Little's Law ($L = \lambda W$) when:**
  - Sizing thread pools, async worker counts, and database connection pools.
  - Calculating how much memory in-flight requests will consume during a 10x latency degradation.
- **Do NOT apply Little's Law blindly when:**
  - Arrivals are non-stationary (e.g., a 1-second flash crowd before steady state is reached) or when the system is **unstable** ($\lambda > \mu$, where $L$ grows without bound).

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Can a system have high throughput and high latency at the same time? Give an example.</summary>

- **Concise Answer:** Yes. A batch pipeline (e.g., Kafka + Spark or a cargo ship) can process millions of records per second (high throughput) while each individual record takes minutes to finish (high latency).
- **Go Deeper:** By Little's Law ($L = \lambda W$), high $\lambda$ and high $W$ simply mean huge in-flight concurrency $L$ (large buffers/queues).
- **Common Trap:** Assuming low latency is required for high throughput, or vice versa.
</details>

<details>
<summary>2. [Intermediate] Using Little's Law, how many DB connections do you need for 5,000 QPS if each query takes 4 ms?</summary>

- **Concise Answer:** $L = 5,000 \times 0.004 = 20$ active connections on average. With headroom for bursts and tail latency (say 3x), a pool of ~50–60 connections is appropriate.
- **Go Deeper:** Over-sizing a Postgres pool to 2,000 connections hurts throughput due to lock contention and context switching; use a pooler like PgBouncer or Vitess.
- **Common Trap:** Confusing *total* application requests/sec with *DB queries/sec* (one request might issue 5 queries).
</details>

<details>
<summary>3. [Intermediate] Why do unbounded queues cause systems to stay broken even after a traffic spike subsides?</summary>

- **Concise Answer:** Because queued requests age past client timeouts (`30 s+`). The server spends 100% of its CPU processing dead requests while new live requests pile up behind them, triggering client retries (metastable failure).
- **Go Deeper:** Dropping oldest requests (or using CoDel / LIFO with TTL) ensures workers only spend CPU on requests whose callers are still listening.
- **Common Trap:** Thinking "zero dropped requests = better reliability."
</details>

<details>
<summary>4. [Advanced] What is "coordinated omission" in benchmarking, and how does it invalidate Little's Law measurements?</summary>

- **Concise Answer:** Closed-loop load tools wait for a response before sending the next request. When the server pauses (e.g., GC), the client slows down $\lambda$, hiding the queue buildup and reporting artificially low p99 latency.
- **Go Deeper:** Always test with open-loop generators that maintain target arrival rate $\lambda$ regardless of server response time $W$.
- **Common Trap:** Trusting `ab` or default `wrk` closed-loop numbers for SLA sign-off.
</details>

<details>
<summary>5. [Advanced] Why are hedged requests dangerous during a 10x traffic spike?</summary>

- **Concise Answer:** If you retry/hedge after `p95` when the cluster is already overloaded, you add extra load to an already saturated system, accelerating collapse.
- **Go Deeper:** Gate hedged requests with a token bucket (e.g., max 5% of total traffic) and disable hedging when error rates or queue depths rise.
- **Common Trap:** Enabling unconditional retries/hedges on every RPC client.
</details>

---

## 10. Further Reading
- [Google SRE Book — Handling Overload (Ch. 21)](https://sre.google/sre-book/handling-overload/)
- [Google SRE Book — Addressing Cascading Failures (Ch. 22)](https://sre.google/sre-book/addressing-cascading-failures/)
- [Vitess — Connection Pooling & Query Limits](https://vitess.io/docs/)

---

**Navigation:** [Prev: Numbers Every Engineer Should Know](./04-numbers-every-engineer-should-know.md) | [Module Index](./README.md) | [Next: Availability, Reliability, Durability, and Nines](./06-availability-reliability-durability-and-nines.md)
