# Unexpected Traffic Interview Questions

> Senior and Staff interviews increasingly pivot on one question: *"Your architecture works at 1x—now traffic jumps 10x–100x in 60 seconds. What breaks first, and how does it survive?"*

| Metadata | Value |
| :--- | :--- |
| **Category** | Reliability & Overload |
| **Level** | Senior / Staff |
| **Prerequisites** | [`07-reliability-and-unexpected-traffic`](../07-reliability-and-unexpected-traffic/README.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [The 5 Unexpected-Traffic Archetypes](#1-the-5-unexpected-traffic-archetypes)
2. [Defense-in-Depth Overload Architecture](#2-defense-in-depth-overload-architecture)
3. [Why Autoscaling Alone Fails](#3-why-autoscaling-alone-fails)
4. [Unexpected-Traffic Interview Q&A Bank](#4-unexpected-traffic-interview-qa-bank)

---

## 1. The 5 Unexpected-Traffic Archetypes

| Archetype | Example | What Saturates First | Primary Defense |
| :--- | :--- | :--- | :--- |
| **1. Flash Crowd (10x–100x)** | Super Bowl QR code, sneaker drop | Edge bandwidth, LB connections, DB pool | CDN edge caching, waiting room, load shedding |
| **2. Hot Key / Celebrity Skew** | 1 tweet/URL gets 50% of all QPS | Single cache shard / single DB partition | L1 in-process cache, key salting, hybrid push/pull |
| **3. Cache Stampede (Thundering Herd)** | Hot key TTL expires at peak | DB CPU & connection pool | `singleflight` coalescing, probabilistic early refresh |
| **4. Retry Storm** | Brief 500ms blip triggers client retries | Downstream CPU & thread pools (2x–10x amplification) | Exponential backoff + full jitter, retry budgets, circuit breakers |
| **5. Reconnect Storm** | Network/AZ flap drops 5M WebSockets | TLS handshake CPU, auth service, presence DB | Jittered reconnect, stateless/cached JWT auth, phased presence sync |

---

## 2. Defense-in-Depth Overload Architecture

```mermaid
flowchart LR
    C[Clients + Retries] --> CDN["Edge / CDN + WAF"]
    CDN --> RL["Gateway: Rate Limit & Load Shed"]
    RL --> L1["App: L1 Cache + Singleflight"]
    L1 --> CB["Circuit Breaker + Bulkhead"]
    CB --> R["Redis Cluster"]
    CB --> DB["DB + Bounded Pool"]
    RL -.->|"Overload: Shed Low-Priority"| DEG["Degraded / Static Response"]
```
*Legend: Multi-layer defense stopping 10x–100x spikes before they reach stateful databases (solid = normal path, dashed = overload shedding).*

---

## 3. Why Autoscaling Alone Fails

A common mid-level answer is *"Kubernetes HPA will scale up pods."* At 10x–100x sudden spikes, **HPA is too slow**:
- Metric scrape + evaluation + pod scheduling + container image pull + JVM/app warmup + connection pool warmup takes **1–5 minutes**.
- A 100x spike saturates DB connection pools and triggers cascading OOM kills in **5–15 seconds**.
- **Rule:** Autoscaling handles *planned ramps* and *diurnal curves*. **Load shedding, caching, singleflight, and circuit breakers** handle *unexpected spikes*.

---

## 4. Unexpected-Traffic Interview Q&A Bank

<details>
<summary>1. [Flash Crowd] "A viral post sends 100x traffic to one endpoint in 10 seconds. Walk through what happens."</summary>

- **Concise Answer:** Absorb static/cacheable reads at the **CDN**, coalesce origin misses with **singleflight**, and **shed low-priority traffic** before DB pools saturate.
- **Go Deeper:** (1) Serve cacheable `GET`s from CDN (`Cache-Control` + `stale-while-revalidate`). (2) Cache hot keys in app-local L1 memory (1–5s TTL) so even Redis doesn't melt on a single hot key. (3) If origin queue depth or p99 crosses threshold, shed non-critical requests (analytics, recommendations) via priority-based load shedding (e.g., Netflix-style criticality tiers).
- **Common Trap:** Relying solely on Kubernetes HPA or assuming Redis can take infinite QPS on a single shard.
</details>

<details>
<summary>2. [Retry Storm] "A downstream service slows from 20ms to 2s, and suddenly total QPS jumps 5x. Why, and how do you stop it?"</summary>

- **Concise Answer:** Clients are timing out and retrying, multiplying load (`1 + retries`) on an already struggling service. Stop it with **tight timeouts, exponential backoff + full jitter, retry budgets, and circuit breakers**.
- **Go Deeper:** Never retry without jitter (synchronized retries create periodic waves). Enforce a **retry budget** (e.g., retries capped at 10% of total requests). Open the circuit breaker when error rate or latency trips the threshold, failing fast in <1ms instead of holding threads open for 2s.
- **Common Trap:** Increasing client timeouts to "fix" errors—which holds connections/threads longer and accelerates OOM across upstream callers.
</details>

<details>
<summary>3. [Cache Stampede] "A popular item's cache TTL expires at peak, and 5,000 requests hit the DB simultaneously."</summary>

- **Concise Answer:** Use **request coalescing (`singleflight`)** per pod + **probabilistic early expiration (XFetch)** or **background refresh**.
- **Go Deeper:** With `singleflight`, only 1 goroutine/thread per pod queries Redis/DB for a given key; the other 4,999 wait on the same future. Adding **stale-while-revalidate** serves the slightly stale value immediately while refreshing asynchronously in the background.
- **Common Trap:** Thinking a mutex lock across all pods is better than per-pod `singleflight`—distributed locks add network latency and failure modes to every cache miss.
</details>

<details>
<summary>4. [Reconnect Storm] "An AZ outage drops 2 million WebSocket connections. All 2 million clients reconnect at once."</summary>

- **Concise Answer:** Clients must use **exponential backoff + full jitter** on reconnect; servers must rate-limit TLS handshakes, cache JWT verification keys locally, and defer non-critical presence/history syncs.
- **Go Deeper:** TLS handshakes are CPU-bound; `2M` simultaneous handshakes will peg gateway CPU at 100%. Use TLS session resumption, keep gateway pods over-provisioned (or shed new non-authenticated handshakes with `503 + Retry-After`), and load chat history lazily after connection stabilizes.
- **Common Trap:** Treating WebSocket reconnects like stateless HTTP—forgetting that TLS + auth + initial state hydration is 10x–50x heavier than steady-state messaging.
</details>

<details>
<summary>5. [Queue Backlog] "A downstream payment/email provider was down for 30 minutes, leaving 50M messages in Kafka. It just came back—what happens next?"</summary>

- **Concise Answer:** If consumers drain at max speed, they will immediately DDoS the recovering provider (a **backlog-drain spike**). Throttle consumer drain rate with a **distributed token bucket / adaptive concurrency limit** and prioritize fresh/critical messages.
- **Go Deeper:** Separate `live` vs `backfill` topics so new user requests aren't stuck behind 30-minute-old retries. Ramp consumer concurrency gradually (slow-start) while monitoring downstream p99 and error rate.
- **Common Trap:** Celebrating that Kafka buffered the spike, then crashing the downstream partner the second it recovers.
</details>

<details>
<summary>6. [Load Shedding] "Your API gateway is at 95% capacity. Which requests do you drop, and how?"</summary>

- **Concise Answer:** Use **priority-based load shedding** (drop `BULK`/`ANALYTICS` first, then `NON_CRITICAL`, preserving `CHECKOUT`/`AUTH`) and return `429` or `503` with `Retry-After` as early as possible (at the edge/gateway).
- **Go Deeper:** Never shed based on CPU alone—use **adaptive concurrency limits** (e.g., Little's Law / Vegas-style RTT-based limits) or queue-sojourn time (CoDel: drop requests that sat in queue > 100ms because the client likely already timed out).
- **Common Trap:** Random 50% dropping, which fails a checkout flow at step 4 after steps 1–3 already succeeded.
</details>

<details>
<summary>7. [10x vs 100x] "How does your architecture's behavior differ between a 10x spike and a 100x spike?"</summary>

- **Concise Answer:** At **10x**, headroom, caches, and async queues absorb the spike with zero user-visible degradation. At **100x**, you intentionally **degrade features** (read-only mode, cached/stale feeds, slow-mode chat, waiting rooms) to preserve core availability.
- **Go Deeper:** Explicitly naming the **degradation ladder** (100% features -> drop recommendations -> stale cache -> static fallback / queue) is a hallmark Staff-level signal.
- **Common Trap:** Claiming the system runs identically at 100x with zero cost or degradation.
</details>

---

**Navigation:** [Prev: 04 Follow-Up Curveballs](./04-common-follow-up-curveballs-bank.md) | [Module Index](./README.md) | [Next: 06 Senior vs Staff Signals](./06-senior-vs-staff-tradeoff-signals.md)
