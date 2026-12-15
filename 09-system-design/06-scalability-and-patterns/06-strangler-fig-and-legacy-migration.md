# Strangler Fig & Legacy Migration (System Design Pattern)

> Replacing a brittle monolith incrementally behind a routing proxy—with shadow traffic, CDC sync, and instant rollback—without a "big bang" outage.

| Metadata | Value |
| :--- | :--- |
| **Category** | Scalability / Evolution & Migration |
| **Level** | Intermediate |
| **Prerequisites** | [03 Read/Write Splitting & CQRS](./03-read-write-splitting-and-cqrs.md), [16 Zero-Downtime Schema Migrations](./16-zero-downtime-schema-migrations.md) |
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
A legacy monolith cannot scale to 10x–100x load (tightly coupled DB, vertical ceiling, slow deploys), yet a **"big bang" rewrite** takes 12–24 months while business requirements keep moving—and switching 100% of production traffic on day one almost always causes catastrophic outages. You need a way to carve out high-value or bottlenecked capabilities one slice at a time while keeping production live.

## 2. Forces & Constraints
- **Zero Downtime & Instant Rollback:** Any migrated route must be reversible in seconds if error rates or p99 latency spike.
- **Data Gravity:** Splitting compute is easy; splitting the shared monolith database without breaking ACID invariants or causing stale data is the hard part.
- **Load Amplification During Transition:** Shadowing traffic and dual-writing temporarily *increase* load on both old and new systems.

## 3. The Pattern & Diagram

```mermaid
flowchart LR
    C[Clients] --> Proxy[Strangler Routing Proxy / Gateway]
    Proxy -->|Unmigrated Routes| Mono[Legacy Monolith]
    Proxy -.->|Shadow Read / Canary %| NewSvc[New Microservice]
    Proxy -->|Migrated Route 100%| NewSvc
    Mono --> LegacyDB[(Legacy DB)]
    LegacyDB -->|CDC / Debezium| NewDB[(New Service DB)]
    NewSvc --> NewDB
```
*Legend: An edge routing proxy intercepts all traffic, initially sending everything to the monolith while gradually shadowing, canarying, and cutting over specific routes to new services backed by CDC-synced data.*

## 4. Step-by-Step Flow
1. **Place an Edge Proxy:** Route all client traffic through an L7 gateway (Envoy, Nginx, API Gateway) without changing any backend yet.
2. **Identify a Seam:** Pick a bounded capability (e.g., `/v1/search`, `/v1/auth`, or `/v1/checkout`) that is either a scaling bottleneck or cleanly separable.
3. **Sync Data (CDC):** Stream changes from the Legacy DB to the New Service DB via Change Data Capture (e.g., Debezium -> Kafka 4.0) + backfill historical rows.
4. **Dark Launch / Shadow Traffic:** Mirror a percentage of live **read** requests to the New Service asynchronously (discarding its response to the user) and diff results against the monolith.
5. **Canary Cutover:** Shift live traffic `1% -> 10% -> 50% -> 100%` using weighted routing or feature flags, keeping the monolith warm for instant rollback.
6. **Decommission:** Once 100% stable for an observation window, delete the legacy code path and reverse/retire the CDC sync.

## 5. Worked Simulation / Numbers & Behaviour Under Traffic Spikes
From `E:\Learning\SD-scratch\scalability_part1_math.py`:
- **Baseline:** Legacy monolith handles **10,000 RPS** at 70% capacity.
- **Shadowing Overhead:** Mirroring 100% of reads to the new service while still serving from the monolith creates **2x total compute/read load** (10k legacy + 10k new). If both hit the *same* legacy database, **DB read load doubles to 20,000 RPS**.
- **10x Spike During Migration:**
  - A 10x traffic spike (100,000 RPS) during 100% shadowing turns into **200,000 internal RPS** (20x baseline) if shadow traffic isn't shed!
  - **100x Spike Impact:** Shadowing and dual-writes *must* have an automated **kill switch / circuit breaker**: shed 100% of shadow traffic first, and ensure async CDC/dual-write queues are bounded so a slow new service never blocks the legacy critical path.

## 6. Where It Breaks
- **Shadowing Mutating Requests (`POST`/`DELETE`):** Mirroring a live payment or order creation to both old and new services charges the customer twice! Only shadow **idempotent reads** (`GET`), or run writes against isolated test/sandbox state.
- **Circular Dual-Write Loops:** If Legacy DB syncs to New DB *and* New DB syncs back to Legacy DB during partial cutover without an `origin_source` tag, every update echoes infinitely.
- **Shared Database Trap:** Building a "new microservice" that still reads/writes the monolith's 50 tables creates a **distributed monolith**—you get network latency *plus* database coupling.
- **Half-Finished Strangler:** Leaving the migration at 60% forever means maintaining *two* systems, two on-call rotations, and permanent CDC lag risk.

## 7. Variants & Combining with Other Patterns
- **Branch by Abstraction:** Add an internal interface inside the monolith first, implement the new remote call behind it, and swap via feature flag—useful when you can't intercept at the HTTP gateway.
- **Dual-Write + Reconciliation:** For bidirectional migration periods, write to primary source of truth + emit outbox event, and run a nightly/hourly diff checker to catch drift.
- **Combine with Canary & Blue-Green:** Use progressive traffic shifting (`15-feature-flags-canary-and-blue-green.md`) on the Strangler proxy.

## 8. Real-World Examples (DOCUMENTED / INFERRED)
- **DOCUMENTED (Martin Fowler — Strangler Fig Application, 2004 / 2024):** Coined the pattern after strangler fig vines that grow around a host tree and eventually replace it, advocating incremental interception at the edges over big-bang rewrites ([martinfowler.com](https://martinfowler.com/bliki/StranglerFigApplication.html)).
- **INFERRED:** Legacy monoliths migrating to microservices commonly extract read-heavy endpoints (search, product catalog, user profile) first via Strangler proxy + CDC because read cutovers have lower blast radius and immediate 10x scaling payoff compared to core financial ledgers.

## 9. Interview Questions

<details>
<summary>1. [Basic] Why is the Strangler Fig pattern preferred over a "big bang" rewrite?</summary>

- **Concise Answer:** It delivers incremental value, validates the new system under real production traffic early, and limits blast radius to one route/capability at a time with instant rollback.
- **Go Deeper:** Big-bang rewrites suffer from "second-system effect" and moving requirements—by the time the rewrite finishes, the monolith has changed underneath it.
- **Common Trap:** Skipping the edge routing proxy and forcing clients to call two different URLs during migration.
</details>

<details>
<summary>2. [Intermediate] How do you test a new service with real production traffic without risking user-visible errors or duplicate writes?</summary>

- **Concise Answer:** Use **shadow traffic (dark launch)** for idempotent `GET` requests: asynchronously mirror a copy of live requests to the new service, discard the response from the user path, and log/diff any discrepancies.
- **Go Deeper:** Never shadow mutating `POST/PUT/DELETE` requests directly against live state—use replayable test tenants or offline comparison.
- **Common Trap:** Making the user wait for *both* the monolith and the shadow call before returning the HTTP response.
</details>

<details>
<summary>3. [Intermediate] What happens during a 10x traffic spike while you are shadowing 100% of traffic?</summary>

- **Concise Answer:** Total system load doubles (20x baseline). If shadow requests share the same database or downstream APIs, shadowing can push the system into cascading failure.
- **Go Deeper:** Put shadow traffic behind a separate low-priority thread pool, strict short timeouts, and an automatic load-shedding kill switch.
- **Common Trap:** Unbounded async shadow queues that OOM the routing proxy during a spike.
</details>

<details>
<summary>4. [Advanced] During a Strangler migration, both the monolith and the new service need to read/write the same domain data for 3 months. How do you prevent infinite sync loops and data drift?</summary>

- **Concise Answer:** Assign a **single source of truth** per record/phase (avoid bidirectional active-active writes if possible). If bidirectional sync is unavoidable, tag every CDC event with `source_system` so consumers ignore their own echoed changes, and run continuous reconciliation diffs.
- **Go Deeper:** Prefer cutting over **all writes** for a given entity at once while keeping read-only CDC back to the monolith for legacy consumers.
- **Common Trap:** Implementing ad-hoc dual-writes in application code without transactional outbox or loop prevention.
</details>

<details>
<summary>5. [Advanced] How do you avoid creating a "distributed monolith" during a Strangler migration?</summary>

- **Concise Answer:** Give the new service its own private database populated via CDC/events, and enforce API-only boundaries—never let the new service query the monolith's internal tables directly.
- **Go Deeper:** If the new service must call the monolith synchronously on every request, check if you chose the wrong service boundary.
- **Common Trap:** Sharing one PostgreSQL database across 10 "strangled" services.
</details>

## 10. Further Reading
- [Martin Fowler — Strangler Fig Application](https://martinfowler.com/bliki/StranglerFigApplication.html)
- [Envoy Proxy — Traffic Mirroring (Shadowing)](https://www.envoyproxy.io/docs/envoy/latest/intro/arch_overview/http/http_routing#traffic-mirroring)

---

**Navigation:** [Prev: 05 Scatter-Gather & Fanout](./05-scatter-gather-and-fanout.md) | [Module Index](./README.md) | [Next: 07 Sidecar, Ambassador & Adapter](./07-sidecar-ambassador-adapter.md)
