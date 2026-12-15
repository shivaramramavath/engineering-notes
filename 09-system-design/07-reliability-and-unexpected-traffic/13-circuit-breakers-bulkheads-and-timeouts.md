# Circuit Breakers, Bulkheads & Timeouts (System Design Pattern)

> Fail fast when a downstream dependency is unhealthy (circuit breaker), isolate failure blast radii into separate resource pools (bulkheads), and bound every wait (timeouts) so one slow service cannot freeze the entire system.

| Metadata | Value |
| :--- | :--- |
| **Category** | Reliability / Unexpected Traffic |
| **Level** | Intermediate–Advanced |
| **Prerequisites** | [Graceful Degradation](./12-graceful-degradation.md), [Backpressure End-to-End](./08-backpressure-end-to-end.md) |
| **Time to Read** | 25 minutes |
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

In microservice architectures, **a slow dependency is far worse than a dead dependency**:
- If Service B crashes immediately (`ECONNREFUSED`), Service A fails in `< 1 ms`.
- If Service B hangs for `30 s` (GC pause, lock contention, packet blackhole), Service A's threads/goroutines/connections pile up waiting for `30 s`. Within seconds, Service A runs out of threads/sockets and **stops serving even healthy endpoints** that don't depend on Service B!

Timeouts, bulkheads, and circuit breakers work together as a three-layer defense:
1. **Timeouts:** Cap how long any single call can wait.
2. **Bulkheads:** Partition thread pools / connection pools / semaphores per dependency so one hanging dependency cannot starve others.
3. **Circuit Breakers:** Stop calling a failing dependency altogether for a cooldown period, failing fast in `< 1 ms` and giving the dependency room to recover.

---

## 2. Forces & Constraints

| Force | Tension |
| :--- | :--- |
| **Tight Timeouts vs. False Positives** | Short timeouts (`100 ms`) free threads fast, but may abort legitimate slow requests (e.g., cold cache misses) and trigger retries. |
| **Per-Service Isolation vs. Utilization** | Dedicated bulkhead pools prevent cross-service starvation, but idle capacity in Pool A cannot be borrowed by Pool B. |
| **Sensitivity vs. Flapping** | Tripping a circuit breaker on `3` errors causes false trips; waiting for `50%` over `100` calls reacts slower during a sudden brownout. |

---

## 3. The Pattern & Diagram

```mermaid
stateDiagram-v2
    [*] --> CLOSED
    CLOSED --> OPEN: Failure rate >= threshold (e.g. 50% in window)
    OPEN --> HALF_OPEN: Cooldown timer expires (e.g. 5s–30s)
    HALF_OPEN --> CLOSED: Probe requests succeed (e.g. 3/3)
    HALF_OPEN --> OPEN: Any probe fails
```
*Legend: Circuit breaker state machine. In `OPEN`, calls short-circuit immediately in `< 1 ms` to a fallback or fast error without touching the downstream service.*

```mermaid
flowchart LR
    API["API Service"] --> BH1["Bulkhead Pool A (max 50 conn)"]
    API --> BH2["Bulkhead Pool B (max 20 conn)"]
    BH1 -->|"Timeout 200ms + CB"| SA["Service A (Healthy)"]
    BH2 -->|"Timeout 500ms + CB (OPEN)"| SB["Service B (Slow/Down)"]
    BH2 -.->|"Fast Fallback"| FB["Stale Cache / Default"]
```
*Legend: Bulkheads isolate Service A's connection/thread pool from Service B's failure; when Service B's circuit breaker opens, calls route to a fast fallback.*

---

## 4. Step-by-Step Flow

1. **Always Set Explicit Timeouts (Connect + Read/Total):**
   - Never rely on language/framework defaults (many HTTP clients default to `infinite`!).
   - Use **deadline propagation** (e.g., gRPC `grpc-timeout`): if the gateway has `500 ms` remaining, pass `450 ms` to Service A so Service B doesn't start work after the client already gave up.
2. **Enforce Bulkheads:**
   - Give each downstream dependency (DB, Payment API, Search) its own **semaphore / max-concurrent-calls** or connection pool.
   - If Search hangs and saturates its `20`-slot bulkhead, requests needing Search fail fast while Auth and Checkout (`50`-slot pool) continue unaffected.
3. **Run the Circuit Breaker State Machine:**
   - **CLOSED:** Requests pass through; a sliding window tracks failure rate and slow-call rate (`latency > slow_threshold`).
   - **OPEN:** Once failure rate `>= 50%` (with minimum sample size, e.g., `10` calls), the breaker trips `OPEN`. All calls short-circuit in `< 1 ms` (returning fallback or `503`).
   - **HALF-OPEN:** After cooldown (`5–30 s`), allow a small number of probe requests (`1–5`). If probes succeed, transition to `CLOSED`; if any fails, reset the `OPEN` timer.

---

## 5. Worked Simulation / Numbers & Behaviour Under Traffic Spikes

### Circuit Breaker State Simulation (Simulation, Illustrative)

From `E:\Learning\SD-scratch\part2_reliability_sim.py` (`sim_circuit_breaker`, `"simulation, illustrative"`):
- **Config:** Sliding window `10` calls (min `5` calls), trip `OPEN` at `failure_rate >= 50%`, `5 s` cooldown, `3` consecutive successes in `HALF_OPEN` to close.
- **20-request timeline (`t = 0..9 s`):** Downstream healthy at `t = 0..1 s`, unhealthy at `t = 2..7 s`, recovers at `t = 8..9 s`:
  - `t = 3 s`: **`CLOSED -> OPEN`** (after `4` healthy + `5` failed calls in window).
  - `t = 4..7 s`: **`7` requests short-circuited** immediately without hitting the broken downstream.
  - `t = 8 s`: **`OPEN -> HALF_OPEN`** (cooldown expired), `3` probe requests succeed $\rightarrow$ **`HALF_OPEN -> CLOSED`**.
  - **Totals:** `13` executed (`9` succeeded, `4` failed), `7` short-circuited, final state `CLOSED`.

### Behaviour Under 10x & 100x Unexpected Spikes

- **10x Spike (`10,000 RPS`) when a dependency slows down:**
  - **Without timeouts/bulkheads/CB:** At `10,000 RPS` and `10 s` hang, Little's Law requires $10,000 \times 10 = 100,000$ concurrent threads/sockets—crashing the caller in `< 2 s`.
  - **With CB + Bulkhead (`max_concurrent = 50`, `timeout = 200 ms`):** Only `50` requests wait up to `200 ms`; within `1 s`, the circuit breaker opens and **short-circuits `9,950+ RPS` in `< 1 ms`**, preserving caller RAM/threads and letting the downstream recover.
- **100x Spike (`100,000 RPS`):**
  - **Per-pod vs. Distributed CB:** On a `100`-pod fleet, each pod's local circuit breaker independently sends `3–5` probes in `HALF_OPEN`—that's `300–500` simultaneous probes hitting a recovering service! Add **jitter to the `OPEN` cooldown** (`5s + random(0..3s)`) and **load shedding** at the edge so `100x` traffic doesn't hammer a `HALF_OPEN` dependency.

---

## 6. Where It Breaks

1. **Client-Side CB Without Server-Side Load Shedding:** If `500` client pods each have an independent circuit breaker, `500` pods × `10` failed probes = `5,000` errors before *each* pod trips—still enough to crush a small downstream service.
2. **Retry + Circuit Breaker Misconfiguration:** If your HTTP client retries `3` times *inside* a single circuit-breaker call, or counts `400 Bad Request` (client error) as a failure, you either trip the breaker on user typos or amplify load before the breaker trips.
3. **Timeout Mismatch Across Hops:** If Gateway timeout = `2 s` and Service A timeout = `5 s`, Service A keeps working for `3` wasted seconds after the Gateway already closed the connection.
4. **Slow-Call Blindness:** A circuit breaker that only tracks `5xx` exceptions won't trip when a DB slows from `5 ms` to `4.9 s` (below a `5 s` timeout). Always include **slow-call duration threshold** in the breaker!

---

## 7. Variants & Combining with Other Patterns

- **Adaptive / Concurrency-Based Circuit Breaking:** Trip or shed based on in-flight concurrency + RTT gradients rather than fixed error percentages.
- **Tenant / Key-Level Bulkheads (Shuffle Sharding):** Give each tenant a virtual subset of workers/shards so one `100x` noisy tenant cannot fill the bulkhead for other tenants.
- **Circuit Breaker + Graceful Degradation:** Never just throw `500` when the breaker opens—wire the `OPEN` state directly to a cached/static fallback.

---

## 8. Real-World Examples (DOCUMENTED / INFERRED)

- **DOCUMENTED — Netflix Hystrix & Resilience4j (Netflix Tech Blog, 2012–present):** Netflix popularized thread-pool/semaphore bulkheads, per-command timeouts, and sliding-window circuit breakers with fallback hooks in Hystrix (now succeeded in the JVM ecosystem by Resilience4j) (https://netflixtechblog.com/).
- **DOCUMENTED — Envoy Proxy Outlier Detection & Circuit Breaking:** Envoy implements L7 circuit breaking (`max_connections`, `max_pending_requests`, `max_requests`, `max_retries`) and outlier detection (ejecting unhealthy upstream hosts from the load-balancing pool) at the sidecar/gateway layer (https://www.envoyproxy.io/).
- **INFERRED — Payment Gateway Integrations:** E-commerce checkouts isolate each payment provider (Stripe, Adyen, PayPal) behind separate bulkheads and circuit breakers so an outage at one provider triggers automatic failover to a secondary processor without blocking gift-card or wallet checkouts.

---

## 9. Interview Questions

<details>
<summary>1. Why is a slow downstream service more dangerous than a crashed downstream service?</summary>

A crashed service fails immediately (`ECONNREFUSED` in `< 1 ms`), freeing the caller's thread/socket. A slow service holds caller threads, DB connections, and memory open until timeout—exhausting the caller's resources and propagating the outage upstream across unrelated endpoints.
</details>

<details>
<summary>2. What is deadline propagation, and why does it matter in a 5-hop microservice call?</summary>

Deadline propagation passes the remaining request budget (e.g., `x-request-deadline` or gRPC `grpc-timeout`) from hop to hop, subtracting elapsed time. Without it, if Hop 1 times out at `500 ms`, Hop 3 and Hop 4 may still spend `2 s` executing expensive DB writes for a request the user already abandoned.
</details>

<details>
<summary>3. Should `4xx` HTTP errors (like `404 Not Found` or `400 Bad Request`) trip a circuit breaker?</summary>

**No.** `4xx` responses indicate client input errors or missing entities—the downstream service is healthy. Tripping a circuit breaker on `4xx` lets a single buggy client or bot sending bad IDs take down the service for all legitimate users. Only count `5xx`, timeouts, and network errors.
</details>

<details>
<summary>4. Semaphore bulkhead vs. Thread-pool bulkhead: what's the trade-off?</summary>

A **semaphore bulkhead** (`max_concurrent = 50`) has near-zero overhead (runs on the caller's thread) but cannot interrupt a blocking network call that ignores timeouts. A **thread-pool bulkhead** isolates blocking I/O onto a separate pool so the caller can always time out cleanly, at the cost of context-switching and extra memory per thread.
</details>

<details>
<summary>5. How do you avoid a "thundering herd of probes" when 200 pods all exit `OPEN` into `HALF_OPEN` at the same time?</summary>

Add **random jitter** to each pod's `OPEN` cooldown duration (e.g., `15 s ± 5 s`), allow only `1–3` probe requests per pod in `HALF_OPEN`, and ensure the downstream service has **server-side load shedding** so probes cannot overwhelm it.
</details>

---

## 10. Further Reading

- [Envoy Proxy — Circuit Breaking](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/upstream/circuit_breaking)
- [Google SRE Book — Handling Overload (Ch. 21)](https://sre.google/sre-book/handling-overload/)
- [Retries, Backoff, Jitter & Retry Budgets](./14-retries-backoff-jitter-and-retry-budgets.md)

---

**Navigation:** [Prev: Graceful Degradation](./12-graceful-degradation.md) | [Module Index](./README.md) | [Next: Retries, Backoff, Jitter & Retry Budgets](./14-retries-backoff-jitter-and-retry-budgets.md)
