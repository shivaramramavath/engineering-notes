# Backpressure End-to-End (System Design Pattern)

> Propagate saturation signals upstream from the slowest consumer to the ingress edge so queues stay bounded, latency stays predictable, and the system sheds excess work instead of collapsing.

| Metadata | Value |
| :--- | :--- |
| **Category** | Reliability / Unexpected Traffic |
| **Level** | Intermediate–Advanced |
| **Prerequisites** | [Rate Limiting & Load Shedding](./README.md), [HTTP/3 & QUIC](../SD_FACTS.md) |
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

In a multi-tier distributed system (Client -> Edge/Gateway -> API Service -> Worker -> Database), a downstream bottleneck (e.g., slow DB queries or saturated Kafka consumers) rarely stays localized. If upstream services keep pushing requests at full speed:
- **Unbounded in-memory buffers** grow until processes hit Out-Of-Memory (OOM) kills or catastrophic GC pauses.
- **Latency balloons** because requests sit in queues longer than the client's timeout, meaning the server wastes CPU doing work for clients that already disconnected.
- **Hidden saturation** occurs when transport-layer buffers (TCP receive windows, reverse proxy queues) mask downstream overload until multiple tiers fail simultaneously.

End-to-end backpressure solves this by making **capacity limits explicit across every hop**—from the storage engine all the way back to the client.

---

## 2. Forces & Constraints

| Force | Tension |
| :--- | :--- |
| **Throughput vs. Tail Latency** | Larger buffers absorb micro-bursts and keep CPU busy, but increase queueing delay ($W = L / \lambda$ by Little's Law). |
| **Push vs. Pull** | Push-based RPC (HTTP/gRPC) requires explicit rejection (`429`/`503`) or flow-control windows; pull-based consumers (Kafka) naturally pace themselves. |
| **Sync vs. Async Boundaries** | Synchronous APIs must fail fast when downstream is full; asynchronous pipelines can pause consumption or spill to bounded durable queues. |
| **Client Behaviour** | Returning `503` without `Retry-After` or client-side backoff triggers retry storms that amplify load. |

---

## 3. The Pattern & Diagram

Backpressure works through **two complementary mechanisms**:
1. **Explicit Pushback (Synchronous):** Bounded queues + admission control return `429 Too Many Requests` / `503 Service Unavailable` with `Retry-After` when concurrency or queue depth crosses a threshold.
2. **Flow-Control Windows (Transport / Streaming):** Protocols like TCP, HTTP/2 (`WINDOW_UPDATE`), gRPC, and Reactive Streams (`request(n)`) prevent senders from transmitting more frames than receivers can process.

```mermaid
flowchart LR
    C["Clients / Mobile"] -->|"1. Request (capped retries)"| GW["API Gateway (Bounded Pool)"]
    GW -->|"2. gRPC / HTTP2 Flow Control"| API["API Service (Semaphore Limit)"]
    API -->|"3. Bounded Work Queue"| DB["Database / Storage"]
    DB -.->|"4. Slow / Pool Full (503 / Stall)"| API
    API -.->|"5. Shrink Window / Reject (429/503)"| GW
    GW -.->|"6. 429 + Retry-After + Jitter"| C
```
*Legend: Solid arrows show forward request flow; dashed arrows show backpressure signals propagating from the bottleneck (Database) back to Clients.*

---

## 4. Step-by-Step Flow

1. **Downstream Saturation:** The Database connection pool (`max_connections = 100`) saturates, or query latency rises from `5 ms` to `250 ms`.
2. **Local Admission Control Trips:** The API Service's concurrency limiter (e.g., adaptive concurrency or fixed semaphore of `200` in-flight calls) hits its cap. New requests fail fast locally in `< 1 ms` instead of blocking threads.
3. **Transport & Gateway Pushback:**
   - For **streaming/gRPC**, the API stops issuing HTTP/2 `WINDOW_UPDATE` frames or Reactive `request(n)` credits, pausing the Gateway's sender.
   - For **request/response**, the API returns `503 Service Unavailable` (or `Overloaded` gRPC `RESOURCE_EXHAUSTED`).
4. **Edge Shedding:** The API Gateway sees downstream `503` / latency spike and sheds non-critical traffic at the edge with `429 Too Many Requests` + `Retry-After: <seconds>` + jitter hint.
5. **Client Adaptation:** Well-behaved clients pause or back off exponentially with jitter; browsers/apps degrade gracefully (e.g., showing cached data).

---

## 5. Worked Simulation / Numbers & Behaviour Under Traffic Spikes

### Baseline vs. 10x and 100x Load (Simulation, Illustrative)

Using the bounded-vs-unbounded queue simulation from `E:\Learning\SD-scratch\sim_results.json` (`queue_spike`: service capacity `100 req/s`, `max_queue = 200`, `5x` spike of `500 req/s` for `10s`, then `50 req/s` for `5s`, `"simulation, illustrative"`):

| Strategy | End Queue Depth | Dropped Requests | Processed Requests | Max Wait Time |
| :--- | :--- | :--- | :--- | :--- |
| **Unbounded (No Backpressure / No Shedding)** | `3,750` | `0` | `1,500` | `37.5 s` |
| **Bounded + Backpressure (Fast Shedding)** | `0` | `3,800` | `1,450` | `0.0 s` |

### Scaling Behaviour Under 10x & 100x Unexpected Spikes

- **Normal Load (1x = `1,000 req/s`, `10 ms` latency):** By Little's Law ($L = \lambda W$), concurrency is $1,000 \times 0.01 = 10$ in-flight requests per tier. Buffers stay near zero.
- **10x Flash Crowd (`10,000 req/s`):**
  - **Without end-to-end backpressure:** Gateways accept all `10,000 req/s`, forwarding them to API workers whose threads block on the DB. Queues grow by `9,000 req/s`, exhausting RAM in seconds and causing `> 30 s` latency (100% client timeout).
  - **With end-to-end backpressure:** Once in-flight concurrency hits the adaptive limit (e.g., `250`), the API rejects `~9,000 req/s` in `< 1 ms`. The `1,000 req/s` that do pass complete in `~12 ms` (`goodput` stays at 100% of capacity).
- **100x Viral Spike / DDoS (`100,000 req/s`):**
  - Backpressure at the application tier alone is **not enough** because `100,000 req/s` of TLS handshakes and `503` responses can still saturate gateway NICs/CPUs.
  - Backpressure must extend to **L4/L7 edge rate limiting, CDN/WAF absorption, and TCP SYN cookies / socket `listen()` backlog drops** so excess connections are dropped at the kernel/edge before consuming app memory.

---

## 6. Where It Breaks

1. **Head-of-Line (HoL) Blocking on Shared Connections:** Over a single multiplexed HTTP/2 TCP connection, shrinking the connection-level flow-control window for one slow endpoint stalls *all* unrelated streams on that connection. (HTTP/3 over QUIC solves transport-level HoL blocking, though app-level pools can still block.)
2. **Amplified Retries ("Retry Storm"):** If upstream callers treat `503` backpressure as a transient error and immediately retry 3x without jitter, a `2x` spike becomes a `6x` spike.
3. **Unbounded Thread Pools / Async Executors:** Using `Executors.newCachedThreadPool()` or unbounded Go channels silently breaks backpressure by buffering infinitely in RAM.
4. **TCP Buffer Bloat:** Large OS socket `SO_RCVBUF` / `SO_SNDBUF` values hide downstream stalls for seconds until buffers fill, delaying the backpressure signal.

---

## 7. Variants & Combining with Other Patterns

| Pattern | How It Combines with End-to-End Backpressure |
| :--- | :--- |
| **Adaptive Concurrency Limits** | Instead of static queue sizes, dynamically adjust concurrency limits using Little's Law and gradient-based RTT tracking (e.g., Netflix `concurrency-limits`). |
| **Circuit Breakers** | Backpressure slows or sheds incrementally; circuit breakers trip completely when failure rates cross a threshold. |
| **Queue-Based Load Leveling** | Decouples ingress from workers with a *bounded* durable queue (Kafka/SQS); when the queue hits its high-watermark, ingress switches to `429`/`503`. |
| **Prioritized Load Shedding** | When backpressure triggers, drop low-priority traffic (analytics, prefetch) first while reserving capacity for checkout/auth. |

---

## 8. Real-World Examples (DOCUMENTED / INFERRED)

- **DOCUMENTED — Reactive Streams & Project Reactor / Akka Streams (JVM ecosystem, 2015–present):** The Reactive Streams specification standardizes non-blocking backpressure via `Subscription.request(n)`—a downstream subscriber explicitly pulls `n` items, preventing fast producers from overwhelming slow consumers (https://www.reactive-streams.org/).
- **DOCUMENTED — Netflix Adaptive Concurrency Limits (Netflix Tech Blog, 2018):** Netflix open-sourced `concurrency-limits` (inspired by TCP Vegas/BBR congestion control) to dynamically estimate the optimal concurrency limit at each service hop using RTT gradients, shedding excess requests before queues build (https://netflixtechblog.com/).
- **DOCUMENTED — Google SRE Book, Ch. 21 "Handling Overload" (2016):** Google documents propagating overload signals via per-customer quotas, client-side throttling (adaptive throttling), and rejecting requests early when CPU/memory saturation threatens goodput (https://sre.google/sre-book/handling-overload/).
- **INFERRED — Mobile / Video Streaming Ingestion:** Upload pipelines often combine QUIC/HTTP/2 flow-control windows with application-level `429` + `Retry-After` tokens so mobile SDKs pause chunk uploads when transcoding queues hit high-watermark thresholds.

---

## 9. Interview Questions

<details>
<summary>1. Why isn't TCP flow control (receive window = 0) enough for microservice backpressure?</summary>

TCP flow control operates at the **byte/socket level**, not the **request/semantic level**. When a reverse proxy or gRPC client multiplexes thousands of requests over a few persistent TCP connections, a zero TCP window stalls *all* requests on that connection—including health checks and high-priority calls. Furthermore, modern servers read bytes off the socket into user-space buffers/queues immediately, so the TCP window stays open even while the app's internal worker queue is overflowing.
</details>

<details>
<summary>2. What happens if Tier C applies backpressure to Tier B, and Tier B buffers infinitely instead of propagating it to Tier A?</summary>

The bottleneck simply moves from Tier C to Tier B. Tier B's memory fills up with queued requests, GC pauses spike, and Tier B crashes with OOM—causing Tier A to time out anyway, but now with a dead middle tier that takes minutes to restart and warm up. Backpressure only works if **every** hop has bounded queues and propagates rejection upstream.
</details>

<details>
<summary>3. How do you distinguish between a legitimate backpressure `503` and a broken node that should be retried on another instance?</summary>

Use **distinct signals and headers**:
- A single unhealthy instance returns `502`/`503` without cluster-wide overload headers; the load balancer retries *once* on a different healthy instance.
- A cluster-wide overload signal includes `Retry-After` (or a custom header like `X-Overload-Shed: true` / gRPC `RESOURCE_EXHAUSTED` with retry info), telling the caller/gateway **not** to retry immediately on another replica (which would just shift the stampede).
</details>

<details>
<summary>4. At 100x traffic, why does returning `429 Too Many Requests` from the application server still fail?</summary>

Serializing HTTP headers, logging the rejection, and running TLS/middleware for `100,000 req/s` still consumes significant CPU and memory. At 100x, you must push backpressure outward: shed at the CDN/edge WAF, use L4/L7 Envoy local rate limits, or drop excess connections at the OS/kernel layer (`SO_MAXCONN` / eBPF XDP) before they reach application runtimes.
</details>

<details>
<summary>5. How does Little's Law help you size queues and concurrency limits for backpressure?</summary>

Little's Law states $L = \lambda \times W$. If a downstream service can sustain $\lambda = 500\text{ req/s}$ at $W = 20\text{ ms}$ ($0.02\text{ s}$), its healthy in-flight concurrency is $L = 500 \times 0.02 = 10$. Setting a queue/concurrency cap around $2\times$–$3\times$ that (e.g., `25–30`) allows micro-bursts while capping worst-case queuing delay to `~40–60 ms` before shedding.
</details>

<details>
<summary>6. How do you apply backpressure to a Kafka consumer when a downstream DB slows down?</summary>

Call `pause()` on the Kafka consumer's assigned partitions (or stop calling `poll()` within `max.poll.interval.ms`—though `pause()` is safer because it keeps heartbeats alive and avoids unnecessary consumer group rebalances!). This stops pulling new messages into memory, letting the lag sit safely on Kafka's disk until the DB recovers.
</details>

---

## 10. Further Reading

- [Google SRE Book — Handling Overload (Ch. 21)](https://sre.google/sre-book/handling-overload/)
- [Reactive Streams Specification](https://www.reactive-streams.org/)
- [Netflix Tech Blog — Performance Under Load (Adaptive Concurrency Limits)](https://netflixtechblog.com/)
- [Queue-Based Load Leveling](./09-queue-based-load-leveling.md)

---

**Navigation:** [Prev: Virtual Waiting Rooms & Queueing Users](./07-virtual-waiting-rooms-and-queueing-users.md) | [Module Index](./README.md) | [Next: Queue-Based Load Leveling](./09-queue-based-load-leveling.md)
