# BFF — Backend for Frontend (System Design Pattern)

> Giving each client experience (Mobile, Web, TV/IoT) its own dedicated aggregation layer—cutting mobile WAN round-trips and isolating client-specific traffic spikes.

| Metadata | Value |
| :--- | :--- |
| **Category** | Scalability / API Architecture |
| **Level** | Intermediate |
| **Prerequisites** | [05 Scatter-Gather & Fanout](./05-scatter-gather-and-fanout.md), [07 Sidecar, Ambassador & Adapter](./07-sidecar-ambassador-adapter.md) |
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
A single general-purpose API gateway or monolithic REST API serves Web, iOS, Android, and Smart TVs simultaneously. Either:
- Clients make **5–10 chatty calls** over slow cellular/WAN links to render one screen, blowing latency and battery budgets; or
- The shared API returns **bloated 60 KB payloads** stuffed with fields only the desktop web app needs, wasting mobile bandwidth and forcing constant breaking-change negotiations across frontend teams.

## 2. Forces & Constraints
- **WAN Latency vs. DC Fanout:** A mobile LTE round-trip takes `50–100 ms`, whereas an intra-datacenter RPC takes `0.5–2 ms`. Moving fanout from the client to a server-side BFF saves orders of magnitude in latency.
- **Team Autonomy vs. Code Duplication:** Separate BFFs let mobile and web teams iterate independently, but putting *domain business logic* inside BFFs causes dangerous duplication.
- **Blast-Radius Isolation:** A buggy mobile app release triggering a 10x retry storm shouldn't take down the Web checkout BFF.

## 3. The Pattern & Diagram

```mermaid
flowchart LR
    Mob[Mobile App<br/>LTE 60ms RTT] --> MBFF[Mobile BFF<br/>Trimmed 8 KB JSON]
    Web[Web App] --> WBFF[Web BFF<br/>Rich Desktop Payload]
    TV[Smart TV] --> TBFF[TV BFF<br/>10-ft UI]
    MBFF -->|Parallel DC RPCs<br/>~2ms| Auth[Auth Service]
    MBFF --> Cat[Catalog Service]
    MBFF --> Rec[Recommendations]
    WBFF --> Auth
    WBFF --> Cat
    WBFF --> Rec
```
*Legend: Each client type talks to its own tailored BFF over the WAN; each BFF performs fast parallel intra-datacenter calls to shared domain microservices and shapes the response for its client.*

## 4. Step-by-Step Flow
1. Mobile client sends **1 coarse-grained request** (`GET /mobile/home-screen`) to the Mobile BFF.
2. Mobile BFF validates auth and fires **parallel** intra-DC calls (with tight deadlines) to `User`, `Catalog`, `Cart`, and `Recommendations`.
3. If `Recommendations` times out (`> 40 ms`), the Mobile BFF **degrades gracefully** (omits the carousel or serves a cached fallback) and still returns `200 OK` with `User + Catalog + Cart`.
4. Mobile BFF strips unused desktop fields, formats prices/images for the mobile viewport, and returns a single compact **8 KB** response.

## 5. Worked Simulation / Numbers & Behaviour Under Traffic Spikes
From `E:\Learning\SD-scratch\scalability_part1_math.py`:
- **Scenario:** Mobile home screen needs data from 6 microservices; Mobile LTE RTT = `60 ms`, Intra-DC RTT = `2 ms`.
  - **Direct Mobile (3 sequential/batched RTTs over LTE, full 60 KB payloads):**
    $$3 \times 60\text{ ms} = \mathbf{180\text{ ms}}\text{ network RTT}, \quad \mathbf{60\text{ KB}}\text{ transferred}$$
  - **Via Mobile BFF (1 LTE RTT + 1 parallel DC fanout, trimmed payload):**
    $$60\text{ ms} + 2\text{ ms} = \mathbf{62\text{ ms}}\text{ network RTT (2.9x faster)}, \quad \mathbf{8\text{ KB}}\text{ transferred (7.5x smaller)}$$
- **10x -> 100x Spike Behaviour:**
  - **Fanout Amplification:** 1 BFF request = 6 downstream calls. A 10x spike on the Mobile BFF (50,000 RPS) becomes **300,000 RPS** on downstream services!
  - **Isolation Advantage:** If a buggy iOS update triggers a 100x retry storm, **rate-limiting / shedding at the Mobile BFF** protects the Web BFF and TV BFF completely.
  - **Partial Degradation:** Under 100x load, the BFF drops non-critical downstream calls (e.g., `Recommendations`, `Reviews`) via circuit breakers so core `Catalog` and `Checkout` stay within SLO.

## 6. Where It Breaks
- **Business Logic Creep:** Teams start putting pricing rules, discount calculations, or DB queries directly inside BFFs—turning 3 BFFs into 3 inconsistent monoliths. Keep BFFs strictly **orchestration + presentation shaping**.
- **Thread/Connection Pool Exhaustion:** A slow downstream service (`Recommendations` taking 5s instead of 20 ms) ties up BFF threads/connections across all endpoints unless **bulkheads and per-downstream timeouts** are enforced.
- **Too Many BFFs:** Creating a separate BFF for every micro-version (`iOS-v12-BFF`, `iOS-v13-BFF`) creates operational sprawl. Scope BFFs by **client platform** (Mobile, Web, TV/Partner), not every release.

## 7. Variants & Combining with Other Patterns
- **GraphQL BFF:** Let mobile/web clients specify exact fields in 1 query; pair with **persisted queries** at 10x–100x scale to prevent expensive arbitrary query attacks.
- **BFF + Edge Cache:** Cache unauthenticated BFF responses (e.g., Mobile Home Screen for anonymous users) at the CDN/Edge so 100x spikes never even hit the BFF compute tier.
- **Combine with API Composition (`09`):** BFFs are a specialized form of API Composition (`09-api-composition-and-aggregation.md`) scoped per client type.

## 8. Real-World Examples (DOCUMENTED / INFERRED)
- **DOCUMENTED (Sam Newman — "Backends For Frontends", 2015):** Formalized the BFF pattern based on SoundCloud's evolution from a single public API to tailored APIs per client experience ([samnewman.io](https://samnewman.io/patterns/architectural/bff/)).
- **DOCUMENTED (Netflix):** Netflix's API gateway architecture evolved client-specific adapters/endpoints (e.g., Groovy/Node scripts for TV, mobile, web devices) on top of core domain microservices so device teams could iterate independently ([Netflix Tech Blog](https://netflixtechblog.com/)).

## 9. Interview Questions

<details>
<summary>1. [Basic] What problem does the BFF pattern solve compared to a single shared API Gateway?</summary>

- **Concise Answer:** A single shared API forces all clients (mobile, web, TV) into one compromise schema—causing chatty round-trips or bloated payloads. A BFF tailors aggregation, payload size, and release cadence to each client type.
- **Go Deeper:** It also isolates client-specific traffic spikes (e.g., a mobile push-notification storm) from affecting other clients.
- **Common Trap:** Putting core domain logic (e.g., payment validation, inventory locking) inside the BFF instead of downstream domain services.
</details>

<details>
<summary>2. [Intermediate] How does a BFF behave when one of its 5 downstream microservices goes down during a 10x spike?</summary>

- **Concise Answer:** Using per-downstream timeouts, circuit breakers, and bulkheads, the BFF drops or serves a cached fallback for the failing non-critical service (e.g., Recommendations) and still returns `200 OK` for the rest of the screen.
- **Go Deeper:** Without bulkheads, one slow downstream service can exhaust the BFF's entire thread/connection pool and take down *all* screens.
- **Common Trap:** Wrapping all 5 downstream calls in a `Promise.all()` without individual timeouts or `.allSettled()` fallback handling.
</details>

<details>
<summary>3. [Intermediate] Should you have one BFF per microservice, or one BFF per client experience?</summary>

- **Concise Answer:** One BFF **per client experience** (e.g., Mobile BFF, Web BFF, TV BFF)—never one per microservice.
- **Go Deeper:** Sometimes iOS and Android share a single Mobile BFF if their screens and release cadences are nearly identical, splitting only when they diverge significantly.
- **Common Trap:** Creating 15 BFFs for 15 app screens or OS versions, creating massive maintenance overhead.
</details>

<details>
<summary>4. [Advanced] A marketing push notification sends 2M mobile users to the home screen at the exact same second (100x spike). How does your Mobile BFF survive?</summary>

- **Concise Answer:** (1) Cache the non-personalized portion of the home screen at CDN/Edge or L1/Redis; (2) use single-flight coalescing on cache misses; (3) shed non-critical downstream fanout calls (personalization/recs) when concurrency exceeds threshold; (4) enforce rate limits on the Mobile BFF so Web/API traffic stays healthy.
- **Go Deeper:** Pre-warming the home-screen cache 60 seconds before a scheduled push campaign avoids the cold-cache stampede entirely.
- **Common Trap:** Letting 2M mobile requests fan out `2M * 6 = 12M` synchronous calls directly to downstream databases.
</details>

<details>
<summary>5. [Advanced] When is a GraphQL gateway a better fit than custom REST BFFs, and what is its biggest risk at 100x scale?</summary>

- **Concise Answer:** GraphQL excels when many frontend views need flexible field selection without backend deployments. Its biggest risk at 100x scale is **unbounded query complexity / N+1 resolver explosions**—mitigated by **persisted queries**, depth/cost limits, and DataLoader batching.
- **Go Deeper:** With persisted queries, clients send only a query hash over the wire, enabling CDN `GET` caching just like REST.
- **Common Trap:** Exposing an unrestricted GraphQL introspection/query endpoint to the public internet without query-cost limiting.
</details>

## 10. Further Reading
- [Sam Newman — Pattern: Backends For Frontends](https://samnewman.io/patterns/architectural/bff/)
- [Netflix Tech Blog](https://netflixtechblog.com/)

---

**Navigation:** [Prev: 07 Sidecar, Ambassador & Adapter](./07-sidecar-ambassador-adapter.md) | [Module Index](./README.md) | [Next: 09 API Composition & Aggregation](./09-api-composition-and-aggregation.md)
