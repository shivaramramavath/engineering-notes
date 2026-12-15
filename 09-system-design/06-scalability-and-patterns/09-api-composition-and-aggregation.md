# API Composition & Aggregation (System Design Pattern)

> Combining data from multiple downstream microservices behind a single logical endpoint while bounding fan-out amplification, tail-latency explosion, and partial-failure cascades under 10x–100x traffic spikes.

| Metadata | Value |
| :--- | :--- |
| **Category** | Scalability / Microservices Patterns |
| **Level** | Intermediate |
| **Prerequisites** | [08 — BFF (Backend for Frontend)](./08-bff-backend-for-frontend.md), [SD_FACTS](../SD_FACTS.md) |
| **Time to Read** | 20–25 minutes |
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
In a microservice architecture, data that used to live in one relational join is split across domain-owned services (e.g., an e-commerce product page needs **Catalog**, **Pricing**, **Inventory**, **Reviews**, **Promotions**, and **Recommendations**).

If the client (mobile/web) calls all 6 services directly:
- **High client latency:** Mobile networks have high RTT; multiple sequential or parallel round-trips drain battery and stall rendering.
- **Tight coupling:** Every client must know internal service boundaries, auth tokens, and retry logic.
- **No graceful degradation:** If **Recommendations** times out, a naive client or naive aggregator fails the entire page instead of rendering without recommendations.

**API Composition** introduces an **API Composer (Aggregator)**—often inside an API Gateway, BFF, or GraphQL Federation router—that accepts one client request, fans out to downstream services in parallel, merges the responses, and returns a single unified payload.

---

## 2. Forces & Constraints
- **Tail-Latency Amplification:** A composed response is only as fast as the *slowest* required downstream call (`max(L_1, L_2, ..., L_N)`).
- **Fan-Out Amplification:** 1 incoming request triggers $N$ downstream requests. At 10x–100x traffic spikes, downstream QPS multiplies by $N$ (and even more if retries/hedging are misconfigured).
- **Partial Availability:** Non-critical dependencies (e.g., Recommendations) must not drag down critical paths (e.g., Price & Inventory).
- **Cross-Service Joins & Pagination:** In-memory joins work for small bounded sets (e.g., 20 items), not for joining 10M rows across services without CQRS/materialized views.

---

## 3. The Pattern & Diagram

```mermaid
flowchart LR
    C[Client] -->|1 Request| AG[API Composer / Gateway]
    AG -->|Required: 50ms budget| S1[Catalog Service]
    AG -->|Required: 50ms budget| S2[Pricing & Inventory]
    AG -->|Optional: 30ms budget| S3[Reviews Service]
    AG -->|Optional: 30ms budget| S4[Recommendations]
    S3 -.->|Timeout / Fallback| FB[Empty / Cached Fallback]
    AG -->|Merged JSON| C
```

*Legend:* Solid arrows represent required/parallel RPCs; dashed arrows represent bounded-timeout fallback paths for non-critical enrichments.

---

## 4. Step-by-Step Flow
1. **Ingress & Deadline Assignment:** The API Composer receives `GET /product/123` and attaches a **request-scoped deadline** (e.g., `100 ms` total budget).
2. **Dependency Classification:**
   - **Critical:** Catalog, Pricing, Inventory (failure = `5xx` or stale-cache fallback).
   - **Optional (Enrichment):** Reviews, Recommendations (timeout = omit field or return cached default).
3. **Parallel Scatter (Fan-Out):** Using non-blocking I/O (or structured concurrency), the composer dispatches all independent RPCs concurrently, propagating the remaining deadline (`deadline - elapsed`).
4. **Gather & Partial Degradation:**
   - Responses arriving within budget are merged into the DTO.
   - If an optional service exceeds its `30 ms` sub-budget or trips its circuit breaker, the composer cancels the in-flight call and substitutes a fallback.
5. **Response Shaping:** The composer strips internal fields, compresses the payload, and returns `200 OK` (with optional `X-Partial-Response: true` header for observability).

---

## 5. Worked Simulation / Numbers & Behaviour Under Traffic Spikes

### Tail-Latency Math
Suppose an API Composer fans out to $N$ independent services in parallel, each with `p99 = 50 ms` (meaning 1% of calls take $\ge 50\text{ ms}$). The probability that **at least one** of the $N$ calls hits $\ge \text{p99}$ is:

$$P(\text{at least 1 slow}) = 1 - (0.99)^N$$

| Fan-Out ($N$) | $P(\ge 1 \text{ call hits } \ge \text{p99})$ | Downstream RPS at 10k Ingress RPS | Downstream RPS at 100x (1M Ingress RPS) |
| :--- | :--- | :--- | :--- |
| $N = 1$ | **1.00%** | 10,000 RPS | 1,000,000 RPS |
| $N = 6$ | **5.85%** | 60,000 RPS | 6,000,000 RPS |
| $N = 12$ | **11.36%** | 120,000 RPS | 12,000,000 RPS |
| $N = 20$ | **18.21%** | 200,000 RPS | 20,000,000 RPS |

### Spike Simulation (10,000 Requests, $N = 6$ Services, `"simulation, illustrative"`)
Using lognormal service latencies (baseline median `10 ms`, widening tail under `10x` and `100x` load) across `10,000` composed requests:

| Load Tier | No Mitigation (`p50` / `p99`) | `50 ms` Timeout + Fallback (`p99` / Degraded %) | `25 ms` Hedged Request (`p99`) |
| :--- | :--- | :--- | :--- |
| **1x (Normal)** | `22.3 ms` / **`66.1 ms`** | **`50.0 ms`** (`3.6%` degraded) | **`44.9 ms`** |
| **10x Spike** | `44.7 ms` / **`222.2 ms`** | **`50.0 ms`** (`42.9%` degraded) | `88.8 ms` *(see warning below)* |
| **100x Spike** | `131.8 ms` / **`1,326.5 ms`** | **`50.0 ms`** (`88.5%` degraded) | `281.8 ms` *(see warning below)* |

> **Critical 10x–100x Insight:** Under **1x** load, hedged requests (firing a duplicate request if the first takes `> 25 ms`) cut `p99` from `66.1 ms` to `44.9 ms`. Under **10x–100x** saturation, unconstrained hedging **doubles downstream QPS** and triggers a self-inflicted retry/hedge storm! Production composers **disable hedging** when circuit breakers open or enforce a strict **hedge budget** (e.g., max `10%` extra RPS).

### Behaviour Under Unexpected Traffic (1x → 10x → 100x)
- **1x:** Parallel scatter-gather keeps `p50` near `22 ms`. Connection pools stay warm.
- **10x (Flash Crowd):** Thread-per-request composers exhaust worker pools waiting on slow downstream services. Non-blocking I/O + per-dependency timeouts (`50 ms`) + circuit breakers shed optional enrichments (`Recommendations`), keeping core `Checkout`/`Catalog` alive.
- **100x (Viral Event):** Even `600k`–`6M` RPS fan-out is unsustainable for live RPCs. The composer shifts to **edge/gateway response caching** (micro-caching `1–5s` with request coalescing/singleflight) and **static/stale-while-revalidate** fallbacks, cutting downstream fan-out by `> 95%`.

---

## 6. Where It Breaks
1. **Cross-Service Pagination & Filtering:** Composing `GET /orders?sort=merchant_rating` when Orders lives in Service A and Merchant Rating lives in Service B requires fetching *all* rows into memory to sort/filter—catastrophic at scale. **Fix:** Use CQRS / materialized read-model projections instead.
2. **Thread-Pool Exhaustion:** If the composer uses synchronous blocking HTTP clients with a shared thread pool, one slow optional service (`Reviews` hanging for `30s`) starves threads for `Catalog`. **Fix:** Bulkhead isolation (separate pools/semaphores per downstream) + async I/O.
3. **Retry Storms:** Retrying at *both* the client and the composer multiplies load exponentially ($3 \times 3 = 9\text{x}$ per hop). **Fix:** Retry only at one layer, with jitter and a retry-budget cap.

---

## 7. Variants & Combining with Other Patterns
- **BFF (Backend for Frontend):** Specialized API Composer per client platform (iOS, Android, Web) — see [08 — BFF](./08-bff-backend-for-frontend.md).
- **GraphQL Federation / Supergraph:** Declarative schema-driven API Composition where a router builds a query plan across subgraphs.
- **Request Coalescing (Singleflight):** Deduplicates identical concurrent requests at the composer during viral spikes on hot keys.
- **CQRS Read Replicas:** Replaces runtime fan-out joins with pre-joined, asynchronously updated read views.

---

## 8. Real-World Examples (DOCUMENTED / INFERRED)
- **DOCUMENTED — Netflix API Gateway (Zuul / GraphQL Federation):** Netflix has publicly documented (Netflix Tech Blog, 2013–2020) using an edge API gateway and GraphQL Federation to compose personalized homepages from dozens of backend microservices, relying heavily on **bulkheads, timeouts, and graceful fallbacks** (e.g., returning generic/cached rows if personalized recommendations time out).
- **INFERRED — E-Commerce Product Pages:** Large marketplaces compose Catalog, Pricing, Inventory, and Ads in parallel with strict `20–50 ms` sub-budgets on Ads/Reviews so checkout-critical data is never blocked by auxiliary widgets.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why is API Composition preferred over having the mobile client call 6 microservices directly?</summary>

- **Concise Answer:** It reduces mobile RTTs, hides internal service topology, centralizes auth/rate-limiting, and enables server-side graceful degradation.
- **Go Deeper:** On cellular networks (`50–150 ms` RTT), TLS handshakes and multiple HTTP calls dominate latency. A server-side composer sits in the same VPC (`< 1 ms` RTT to downstream services).
- **Common Trap:** Forgetting that the composer itself becomes a single point of contention if not horizontally scaled and isolated with bulkheads.
</details>

<details>
<summary>2. [Intermediate] How do you prevent one slow optional microservice from ruining p99 latency for the whole composed endpoint?</summary>

- **Concise Answer:** Assign strict per-dependency timeouts (smaller than the overall request deadline), isolate each dependency with a bulkhead/semaphore, and return a fallback (empty list or cached value) on timeout or open circuit breaker.
- **Go Deeper:** Always propagate the remaining request deadline (`context.WithDeadline`) so downstream services stop doing wasted work after the composer has already given up.
- **Common Trap:** Using a global HTTP client timeout of `30s`—by the time it fires, the user has already left and your composer threads are exhausted.
</details>

<details>
<summary>3. [Intermediate] When should you NOT use API Composition and instead use CQRS / materialized views?</summary>

- **Concise Answer:** When you need cross-service joins, sorting, filtering, or pagination over large datasets (e.g., thousands of records), or when fan-out exceeds ~10–15 services on a high-QPS path.
- **Go Deeper:** In-memory joins in the composer require fetching full candidate lists from each service, causing massive network and memory overhead.
- **Common Trap:** Trying to paginate a composed result by fetching `page * limit` from every service.
</details>

<details>
<summary>4. [Advanced] Under a 100x traffic spike, why can hedged requests make an API Composer outage worse?</summary>

- **Concise Answer:** Hedging sends duplicate requests when the primary call exceeds a latency threshold (e.g., `p95`). During a 100x spike, *most* requests exceed `p95`, turning hedging into a 2x load amplifier that pushes saturated downstream services into total collapse.
- **Go Deeper:** Hedging only works when tail latency is caused by *localized* slowness (GC pauses, noisy neighbors) while overall cluster capacity has headroom. Cap hedging with a token bucket (e.g., max `5–10%` extra RPS).
- **Common Trap:** Enabling unconditional hedging or retries without circuit breakers or retry budgets.
</details>

<details>
<summary>5. [Advanced] How does request coalescing (singleflight) protect an API Composer during a viral flash crowd?</summary>

- **Concise Answer:** If 10,000 users request the exact same hot `product_id` within `50 ms`, the composer executes only **1** downstream fan-out and shares the result with all 10,000 waiting callers.
- **Go Deeper:** Combine singleflight with a `1–5s` micro-cache (`stale-while-revalidate`) so downstream services see `1 RPS` per hot key instead of `10,000 * N` RPS.
- **Common Trap:** Coalescing personalized responses (e.g., user-specific pricing or cart state) across different users—always include auth/segment keys in the coalesce key when data is user-specific.
</details>

---

## 10. Further Reading
- [Google SRE Book — Handling Overload (Ch. 21)](https://sre.google/sre-book/handling-overload/)
- [Google SRE Book — Addressing Cascading Failures (Ch. 22)](https://sre.google/sre-book/addressing-cascading-failures/)
- [Netflix Tech Blog](https://netflixtechblog.com/)
- [Microservices.io — API Composition Pattern](https://microservices.io/patterns/data/api-composition.html)

---

**Navigation:** [Prev: 08 — BFF (Backend for Frontend)](./08-bff-backend-for-frontend.md) | [Module Index](./README.md) | [Next: 10 — Multi-Tenancy & Noisy Neighbor Isolation](./10-multi-tenancy-and-noisy-neighbor-isolation.md)
