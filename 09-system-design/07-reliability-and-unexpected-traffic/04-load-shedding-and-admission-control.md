# Load Shedding & Admission Control (System Design Pattern)

> When arrival rate exceeds capacity, accepting every request into an unbounded queue destroys throughput for *all* users; intentionally rejecting excess load early keeps latency bounded and goodput near 100%.

| Metadata | Value |
| :--- | :--- |
| **Category** | Reliability & Unexpected Traffic |
| **Level** | Advanced |
| **Prerequisites** | [Detecting Spikes Early](./01-detecting-spikes-early.md), [Little's Law](../00-foundations/05-latency-throughput-bandwidth-and-littles-law.md) |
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
When a server's capacity is `100 req/s` and `500 req/s` arrive, engineers often assume a large queue will "smooth out the spike." In reality, **unbounded or oversized queues cause catastrophic collapse**:
- Every queued request waits longer than the client's timeout (`e.g., 5–10s`), so the server wastes `100%` of its CPU processing **zombie requests** whose clients have already disconnected.
- Memory fills with buffered request payloads and goroutines/threads, triggering GC pauses or OOM kills.
- Clients see timeouts and retry, turning a `5x` spike into a `20x` cascading failure.

As **Google SRE Ch. 21 (Handling Overload)** emphasizes: a server should do **useful work (goodput)** up to its sustainable limit and **gracefully reject** excess requests as cheaply as possible (`HTTP 503 Service Unavailable` or `429 Too Many Requests`).

---

## 2. Forces & Constraints
- **Goodput vs. Total Throughput:** Total requests processed means nothing if `90%` of them already missed their client deadline. Bounding queue wait time preserves **goodput**.
- **Cost of Rejection:** Rejecting a request must cost orders of magnitude less CPU/memory than serving it (`< 0.1 ms` at the ingress filter vs. `50 ms` of DB/TLS/serialization work).
- **FIFO vs. LIFO Under Overload:** In a FIFO queue under sustained overload, *every* request waits the maximum time and may expire; **LIFO (or CoDel)** serves the freshest requests that still have deadline budget left and drops stale ones from the head/tail.
- **Concurrency Limits vs. Static RPS Limits:** A static RPS limit breaks if downstream DB latency doubles (`10 ms -> 20 ms`); **adaptive concurrency limits** (Little's Law / AIMD / Vegas) automatically shrink admitted requests when latency rises.

---

## 3. The Pattern & Diagram
Place a **cheap admission controller** at the front of the service that tracks **in-flight concurrency** and **bounded queue depth**, immediately shedding excess requests before expensive parsing or DB work begins.

```mermaid
flowchart LR
    Req["Incoming Request"] --> Adm{"Admission Check\n(In-Flight < Max & Queue < Cap)"}
    Adm -->|"Admit"| Q["Bounded Queue (LIFO / CoDel)"]
    Adm -->|"Shed (Cheap 503)"| Rej["Fast Reject (< 0.1 ms)"]
    Q -->|"Deadline OK"| W["Worker Pool (100% Healthy Goodput)"]
    Q -->|"Wait > MaxWait"| Drop["Drop Stale Request"]
```

**Legend:** The admission gate enforces a hard ceiling on concurrency and queue size; excess requests are fast-rejected before consuming worker threads or downstream connections.

---

## 4. Step-by-Step Flow
1. **Measure Capacity via Concurrency, Not Just QPS:**
   - Set a concurrency limit `L_max` (or use adaptive AIMD/Vegas concurrency control that probes capacity without fixed magic numbers).
2. **Enforce a Strict Admission Gate at Ingress:**
   - Before deserializing large JSON bodies or acquiring DB connections, check `in_flight < L_max` (or `queue_depth < Q_max`).
   - If full, immediately return `503 Service Unavailable` (with `Retry-After` if appropriate) and **do not** block the event loop.
3. **Bound Queue Wait Time (CoDel / LIFO):**
   - Size the queue for micro-bursts only (e.g., `100–200 ms` of capacity, not `30 seconds`).
   - Use **CoDel (Controlled Delay)** or **LIFO** during overload: if the oldest item in the queue has waited longer than `target_delay` (e.g., `50 ms`) continuously, start dropping stale items so fresh requests succeed within SLA.
4. **Propagate Deadlines:**
   - If a request arrives with `deadline_remaining < min_processing_time`, shed it immediately—it cannot succeed.

---

## 5. Worked Simulation / Numbers & Behaviour Under Traffic Spikes
Exact simulation output from [`E:\Learning\SD-scratch\sim_results.json`](file:///E:/Learning/SD-scratch/sim_results.json) (`queue_spike`, `simulation, illustrative` — server capacity `100 req/s`, `5x` spike of `500 req/s` for `10 s` followed by `50 req/s` for `5 s`, bounded `max_queue = 200`):

| Metric (over 15s window) | Unbounded Queue (No Shedding) | Bounded Queue + Load Shedding (`max_q=200`) |
| :--- | :---: | :---: |
| **Processed Requests** | `1,500` | `1,450` |
| **Dropped Requests** | `0` | `3,800` |
| **End Queue Depth (at `t=15s`)** | **`3,750`** (still severely backlogged!) | **`0`** (fully recovered!) |
| **Max Wait Time at `t=15s`** | **`37.5 s`** (total SLA failure) | **`0.0 s`** (healthy latency) |

*(Note: During the spike itself, `max_q=200` caps queue wait at `200 / 100 = 2.0 s`, and once traffic subsides at `t=10s`, the bounded queue drains completely to `0` by `t=15s`, whereas the unbounded queue is still `37.5 seconds` behind!)*

### Behaviour Under 10x and 100x Load
- **10x Load (`1,000 req/s` on `100 req/s` server):** `90%` of excess requests are fast-rejected at the ingress gate (`~0.05 ms` each = `45 ms` CPU/s, `< 5%` of 1 core), leaving `95%+` CPU for the `100 req/s` admitted requests. Goodput remains `~100 req/s`.
- **100x Load (`10,000 req/s` on `100 req/s` server):** Even fast-rejecting `10,000 req/s` at the app layer consumes significant TLS/socket/syscall CPU (`~500 ms` CPU/s + NIC interrupts). At `100x`, load shedding must be pushed upstream to **L7 edge proxies (Envoy/Nginx)** and **L4/CDN edge** so app pods don't drown in TCP handshakes.

---

## 6. Where It Breaks
- **Shedding at the Wrong Layer:** If your app pod sheds load *after* TLS termination, auth JWT verification, and JSON parsing, `100x` traffic will still saturate CPU just rejecting requests. Shed as early as possible (edge / reverse proxy).
- **Retrying `503`s Immediately:** If clients treat `503` load-shed responses as transient errors and retry immediately without backoff/jitter, load shedding amplifies incoming QPS. Pair `503` with `Retry-After` or client-side retry budgets.
- **Health Check Starvation:** If `/healthz` goes through the same admission queue as user traffic, the load balancer marks healthy overloaded pods as dead—shrinking capacity and accelerating a cascading failure. Always exempt health/readiness endpoints (or give them a dedicated tiny thread pool).

---

## 7. Variants & Combining with Other Patterns
- **Adaptive Concurrency Limits (Netflix `concurrency-limits` / Envoy Adaptive Concurrency):** Uses gradient/Vegas algorithms (`min_rtt` vs `sample_rtt`) to dynamically adjust `L_max` without manual tuning.
- **Combine with:** [Priority & Criticality-Based Shedding](./05-priority-and-criticality-based-shedding.md) (shed `NON_CRITICAL` before `CRITICAL`) and [Virtual Waiting Rooms](./07-virtual-waiting-rooms-and-queueing-users.md) (when users shouldn't see raw `503` errors).

---

## 8. Real-World Examples (DOCUMENTED / INFERRED)
- **DOCUMENTED (Google SRE Book, Ch. 21, "Handling Overload", 2016):** Google documents why measuring capacity in **requests per second** fails when request costs vary, advocating **client-side throttling**, **per-customer quotas**, and **criticality-based load shedding** (`https://sre.google/sre-book/handling-overload/`).
- **DOCUMENTED (Envoy Proxy Adaptive Concurrency & Overload Manager):** Envoy provides built-in `Overload Manager` (shedding based on heap/CPU) and `Adaptive Concurrency` filters using Little's Law gradient control (`https://www.envoyproxy.io/`).
- **INFERRED:** Payment gateways and checkout services intentionally cap in-flight DB transactions via bounded semaphores and fast-fail excess requests rather than letting connection pools deadlock.

---

## 9. Interview Questions
<details>
<summary>1. Why does Google SRE Ch. 21 recommend measuring capacity by concurrency/CPU rather than static RPS?</summary>

Not all requests cost the same: a cache hit takes `1 ms`, while a complex search or cold DB query takes `200 ms`. A static `1,000 RPS` limit either wastes capacity on cheap requests or melts the server when expensive requests dominate. Concurrency (`in_flight` + latency via Little's Law) naturally adapts to changing request cost.
</details>

<details>
<summary>2. Under sustained overload, why is LIFO (Last-In, First-Out) often better than FIFO for an internal request queue?</summary>

In a FIFO queue that is `5 seconds` deep, *every* request waits `5 seconds`—meaning `100%` of requests may miss a `2-second` client timeout (`0%` goodput). In a LIFO queue, the newest arrivals are served in `< 50 ms` (`high goodput`), while older requests at the bottom expire and are dropped cheaply.
</details>

<details>
<summary>3. What is the difference between Rate Limiting and Load Shedding?</summary>

- **Rate Limiting** enforces a *client/tenant policy* ("User A gets 100 req/min") regardless of whether the server is currently busy.
- **Load Shedding** protects *server health* ("I am at 90% saturation right now, so I am dropping excess requests regardless of who sent them").
</details>

<details>
<summary>4. How do you prevent health checks from failing when a service is actively shedding load?</summary>

Route `/healthz` and `/readyz` on a separate listener/pool or exempt them from the admission-control semaphore. Note: `/readyz` may intentionally fail if a pod's *own* dependency (e.g., local DB) is broken, but it should **not** fail just because the pod is busy shedding excess global traffic—otherwise the LB removes pods and worsens the overload.
</details>

<details>
<summary>5. What should a service return when it sheds load, and how should clients behave?</summary>

Return `HTTP 503 Service Unavailable` (for server overload) or `HTTP 429 Too Many Requests` (for per-client quota), ideally with a `Retry-After` header. Clients must honor `Retry-After` or apply exponential backoff with full jitter and a strict retry budget.
</details>

---

## 10. Further Reading
- [Google SRE Book — Handling Overload (Ch. 21)](https://sre.google/sre-book/handling-overload/)
- [Prev: Request Coalescing & Single-Flight](./03-request-coalescing-and-single-flight.md) | [Next: Priority & Criticality-Based Shedding](./05-priority-and-criticality-based-shedding.md)

---

**Navigation:** [Prev: 03 Request Coalescing & Single-Flight](./03-request-coalescing-and-single-flight.md) | [Module Index](./README.md) | [Next: 05 Priority & Criticality-Based Shedding](./05-priority-and-criticality-based-shedding.md)
