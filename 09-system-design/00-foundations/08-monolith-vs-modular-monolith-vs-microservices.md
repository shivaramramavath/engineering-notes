# Monolith vs. Modular Monolith vs. Microservices

> How deployment topology and module boundaries trade off operational simplicity, latency, failure isolation, and team autonomy—and why premature microservices amplify traffic spikes into cascading outages.

| Metadata | Value |
| :--- | :--- |
| **Category** | Foundations |
| **Level** | Beginner |
| **Prerequisites** | [07-slo-sli-sla-and-error-budgets.md](./07-slo-sli-sla-and-error-budgets.md) |
| **Time to Read** | 25–30 minutes |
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

**Plain-English Definition:** These three architectures describe **how you package, deploy, and isolate your backend code and data**:
- **Monolith:** One deployable binary/process where modules call each other in-memory and typically share one database. (Often devolves into a "Big Ball of Mud" when internal boundaries are ignored.)
- **Modular Monolith:** One deployable binary/process with **strict internal module boundaries** (enforced interfaces, separate schemas or table prefixes, no cross-module joins) so modules are decoupled logically without paying network overhead.
- **Microservices:** Multiple independently deployable processes, each owning its own data store and communicating over the network (RPC, HTTP/gRPC, or async event buses).

**Why It Exists:** Systems rarely fail because a single CPU is too slow; they fail because **blast radius, deployment coupling, and team coordination** break down as an organization grows from 5 engineers to 500. Choosing the wrong topology either buries a small team in distributed-systems tax (network partitions, distributed tracing, eventual consistency) or traps a large organization in a single release train where one bad commit breaks everything.

---

## 2. Intuition & Mental Model

Think of a **restaurant kitchen**:
- **Monolith (Big Ball of Mud):** One giant kitchen where every chef shares the same knives, cutting boards, and walk-in fridge without labeled stations. Fast to hand a plate across the counter (in-memory call), but if one chef spills oil on the floor, everyone slips.
- **Modular Monolith:** One kitchen under one roof, but with **strictly separated stations** (grill, pastry, cold prep). Chefs pass finished dishes through a defined pass-through window (public module interface) and never reach into another station's fridge (private module tables).
- **Microservices:** **Separate food trucks** parked across the city, connected by delivery bikes (network RPCs). If the pastry truck catches fire, the grill truck stays open—but assembling a 3-course meal now requires coordinating couriers, handling lost orders, and paying delivery latency on every course.

**Core Invariant:** *Network boundaries are failure, latency, and consistency boundaries.* You should only pay for a network boundary when you need **independent scaling, independent deployment, or fault/security isolation** that a process boundary cannot provide.

---

## 3. How It Works Inside

```mermaid
flowchart TB
    subgraph MM["Modular Monolith (Single Process)"]
        direction LR
        API["API Layer"] --> ORD["Orders Module"]
        API --> INV["Inventory Module"]
        ORD -- "In-proc interface" --> INV
        ORD --> DB1[("Orders Schema")]
        INV --> DB2[("Inventory Schema")]
    end

    subgraph MS["Microservices (Distributed Processes)"]
        direction LR
        GW["API Gateway"] --> OS["Orders Service"]
        GW --> IS["Inventory Service"]
        OS -- "gRPC / Event" --> IS
        OS --> ODB[("Orders DB")]
        IS --> IDB[("Inventory DB")]
    end
```

*Legend: Solid arrows = synchronous call path (in-process function call inside `MM`, network RPC inside `MS`). Cylinders = isolated logical schemas (`MM`) or physically separate databases (`MS`).*

Key internal mechanics:
1. **Communication:**
   - *Monolith / Modular Monolith:* Function calls (~10–50 ns), shared memory, ACID transactions across modules when needed.
   - *Microservices:* Serialization (Protobuf/JSON) + TLS + TCP/HTTP2/gRPC + service discovery/load balancing (~1–3 ms per hop same-DC/cross-AZ). No distributed ACID transactions without 2PC (slow, blocking) or Sagas (eventual consistency + compensating actions).
2. **Data Ownership:**
   - *Monolith:* Shared tables, arbitrary `JOIN`s—easy to query, hard to split later.
   - *Modular Monolith:* Logical schemas per module; cross-module reads go through module APIs or read models.
   - *Microservices:* Database-per-service; cross-service queries require API composition, CQRS materialized views, or event-driven replication.
3. **Deployment & Blast Radius:**
   - *Monolith / Modular Monolith:* Single CI/CD artifact. A memory leak or unhandled panic in one module can OOM-kill the entire process (mitigated by running multiple stateless replicas behind a load balancer).
   - *Microservices:* Independent CI/CD pipelines per service. A crash in Recommendations does not kill Checkout—*unless* Checkout makes a synchronous blocking call to Recommendations without timeouts or fallbacks.

For enforcing clean internal interfaces in a Modular Monolith, see [SOLID & Design Patterns](../../08-solid-design-patterns/README.md).

---

## 4. Worked Math / Estimation / Simulation

All numbers below are verified via `E:\Learning\SD-scratch\foundations_part3_sim.py` (illustrative model).

### A. Latency Overhead (5-Module Workflow)
- **Assumptions:** In-process call = `50 ns` (`0.00005 ms`), 1 shared DB round-trip = `2.0 ms`. Microservice hop (serialization + TLS + cross-AZ RTT + proxy) = `2.0 ms`, plus `1.5 ms` per-service DB query.
- **Monolith / Modular Monolith:** $5 \times 0.00005\text{ ms} + 2.0\text{ ms} = \mathbf{2.0002\text{ ms}}$.
- **Microservices (5 sequential RPCs):** $5 \times 2.0\text{ ms} + 5 \times 1.5\text{ ms} = \mathbf{17.50\text{ ms}}$ (~8.75x slower before any tail-latency spikes).

### B. Composite Availability & Tail-Latency Amplification
Assume each microservice meets a **99.9% SLO** (`0.999` availability; `525.6 min/yr` downtime) and has a **1% chance** of hitting its p99 latency on any given call:

| Synchronous / Fan-Out Services ($N$) | Composite Availability ($0.999^N$) | Annual Downtime | $P(\ge 1\text{ parallel call hits p99})$ ($1 - 0.99^N$) |
| :--- | :--- | :--- | :--- |
| $N = 1$ | **99.900%** | 525.6 min/yr | 1.00% |
| $N = 5$ | **99.501%** | 2,622.7 min/yr | 4.90% |
| $N = 10$ | **99.004%** | 5,232.4 min/yr | 9.56% |
| $N = 20$ | **98.019%** | 10,412.7 min/yr | 18.21% |
| $N = 50$ | **95.121%** | 25,646.3 min/yr | **39.50%** |

*Takeaway:* At $N=50$ fan-out calls, nearly **40% of user requests** experience p99 tail latency!

### C. Retry Storm Amplification (Simulation, Illustrative)
If every service in a call chain of depth $D$ issues $R$ retries on timeout ($1 + R$ total attempts per hop), worst-case load arriving at the deepest tier is $(1 + R)^D$:
- $D = 2, R = 2 \implies 3^2 = \mathbf{9\times}$ load.
- $D = 3, R = 2 \implies 3^3 = \mathbf{27\times}$ load.
- $D = 3, R = 3 \implies 4^3 = \mathbf{64\times}$ load.
- $D = 4, R = 3 \implies 4^4 = \mathbf{256\times}$ load!

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)

| Load Tier | Monolith / Modular Monolith | Microservices |
| :--- | :--- | :--- |
| **1x (Baseline)** | Runs on 2–4 stateless app replicas + 1 primary DB (+ 1 read replica). Simple deploys, low latency, minimal infra overhead. | Overkill for small teams: requires service discovery, distributed tracing, mTLS/mesh, CI/CD per repo, and separate DBs. |
| **10x Load** | Horizontal scaling of the whole binary works well for CPU/stateless traffic, **but** a single hot endpoint (e.g., video transcoding or search) forces you to scale the *entire* monolith, wasting RAM/CPU and risking DB connection exhaustion. | Hot services scale independently (e.g., 50 pods for Search, 4 pods for Billing). Requires connection pooling/caching per service and careful timeout budgets. |
| **100x Load** | **Saturates first:** Single primary DB write lock/connections and monolithic cache/deployment blast radius. Teams step on each other's releases. Usually extracted into targeted services (Strangler Fig) or sharded DBs. | **Saturates first:** Cross-AZ network bandwidth, service-mesh proxy CPU, retry storms, and fan-out tail latency. Survives 100x only with async queues (Kafka), circuit breakers, load shedding, and aggressive caching. |

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Retry Storm (Microservices)** | Downstream DB/service stays down long after traffic spike ends; 10x–256x amplified QPS. | Every hop retries independently without coordination or backoff. | Retry budgets (cap retries at ~10% of total requests), exponential backoff + full jitter, **only retry at the edge** or use deadline propagation. |
| **Noisy Neighbor / OOM (Monolith)** | One viral report/export endpoint crashes the whole app, taking down login and checkout. | Shared process memory and thread/worker pool across all features. | Separate worker pools/queues for heavy jobs; isolate hot/risky workloads into a dedicated service or worker tier. |
| **Cascading Timeout (Microservices)** | Gateway threads hang; unrelated endpoints return `503`. | Synchronous call to a slow non-critical service (e.g., Recommendations) without short timeouts or circuit breakers. | Strict per-hop timeouts, circuit breakers, bulkheads, and **graceful degradation** (serve cached/empty recommendations). |
| **Thundering Herd on Cold Start** | Autoscaled pods crash-loop during a flash crowd. | Heavy monolith startup (ORM init, cache warmup) or 50 microservices simultaneously hammering Auth/Config DB on boot. | Pre-warmed pools, readiness probes, jittered cache TTLs, request coalescing (singleflight). |
| **Distributed Deadlock / Saga Failure** | Orders stuck in `PENDING` during partial outage. | Network partition mid-Saga without idempotency keys or dead-letter queues. | Idempotent consumers, outbox pattern, DLQs, and reconciliation jobs (see [Project Patterns](../../06-project-patterns/README.md)). |

---

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **Monolith** | Fastest initial velocity; trivial local debugging; ACID transactions; lowest latency. | Couples all teams; easy to become tangled spaghetti; coarse scaling unit. | Early-stage startups (< 10–15 engineers), MVPs, simple CRUD domains. |
| **Modular Monolith** | Keeps single-deploy simplicity + low latency **while** enforcing clean module/data boundaries; easy to extract a service later. | Requires discipline (linting/ArchUnit/module rules) to prevent boundary leaks; still scales as one process. | **Default choice** for 10–80 engineers or until a clear scaling/compliance boundary emerges. |
| **Microservices** | Independent deploys, tech stacks, fault isolation, and granular scaling; aligns with Conway's Law for large orgs. | High distributed-systems tax (tracing, eventual consistency, retry storms, network latency, ops overhead). | Large orgs (> 80–100 engineers), strict compliance/isolation needs, or wildly skewed scaling profiles (e.g., ML inference vs. CRUD). |

---

## 8. When to Use (and When NOT to Use)

**Start with a Modular Monolith when:**
- You are still discovering product-market fit or domain boundaries (wrong microservice boundaries are 10x harder to refactor than module boundaries).
- Your team is small enough that a single CI/CD pipeline doesn't block daily releases.
- You need strict ACID transactions across core entities without Saga complexity.

**Extract to Microservices (Strangler Fig pattern) ONLY when you hit a concrete trigger:**
1. **Asymmetric Scaling:** One subsystem needs GPU/high-RAM/100x replicas while the rest is idle.
2. **Organizational Friction:** Multiple teams are blocked on each other's release cadence or test suites.
3. **Fault / Security Isolation:** Untrusted/heavy workloads (PDF/video processing, third-party webhooks) must never OOM-kill core checkout/auth, or PCI/HIPAA scope must be isolated.

**Do NOT use Microservices when:**
- You want "resume-driven development" or assume microservices automatically make a system faster or more reliable (they usually **increase** latency and **decrease** availability unless engineered carefully).

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why is a Modular Monolith often recommended over Microservices for a new system?</summary>

- **Concise Answer:** Domain boundaries are rarely known upfront. A modular monolith gives you in-process latency, ACID transactions, and simple operations while keeping modules decoupled enough to extract into microservices later if needed.
- **Go Deeper:** Refactoring a bad boundary in a monolith is a rename/move in an IDE; refactoring a bad boundary across microservices requires migrating databases, versioning APIs, and coordinating dual-writes.
- **Common Trap:** Claiming a monolith "can't scale." Horizontal stateless replicas of a monolith behind a load balancer scale to tens of thousands of RPS easily.
</details>

<details>
<summary>2. [Intermediate] How do microservices affect tail latency and overall availability?</summary>

- **Concise Answer:** Both degrade multiplicatively with call depth/fan-out. Five sequential RPCs add ~10–15 ms of serialization/network overhead, and 50 parallel fan-out calls at 99% per-call reliability give a ~39.5% chance that the overall request hits p99 latency.
- **Go Deeper:** Composite availability of $N$ synchronous dependencies at 99.9% each is $0.999^N$ (e.g., $N=20 \implies 98.02\%$). You must decouple non-critical paths asynchronously (queues/events) and use hedged requests or fallbacks.
- **Common Trap:** Adding per-service SLAs together or assuming 99.9% services yield a 99.9% system.
</details>

<details>
<summary>3. [Intermediate] Explain how a retry storm happens in microservices and how to stop it.</summary>

- **Concise Answer:** When a downstream service slows down, each upstream tier retries timed-out requests. Across 3 tiers with 2 retries each ($3^3$), load multiplies **27x**, keeping the system pinned down even after the original spike passes.
- **Go Deeper:** Fix with (1) exponential backoff + full jitter, (2) **retry budgets** (e.g., max 10% extra traffic), (3) retrying only at the outermost client/gateway or propagating request deadlines so deep tiers don't retry expired requests, and (4) circuit breakers.
- **Common Trap:** Saying "just add retries" without mentioning jitter, budgets, or deadline propagation.
</details>

<details>
<summary>4. [Advanced] You have a 10x traffic spike hitting one heavy endpoint (e.g., report generation) in a monolith. How do you handle it without rewriting everything into microservices?</summary>

- **Concise Answer:** Offload the heavy endpoint to an asynchronous worker queue (e.g., Kafka/SQS) and run the same monolith artifact in two deployment pools: `web-pool` (low latency) and `worker-pool` (autoscaled on queue lag).
- **Go Deeper:** This preserves a single codebase while isolating CPU/memory blast radius and letting you autoscale workers independently (e.g., via KEDA). If needed later, extract only that worker using the Strangler Fig pattern.
- **Common Trap:** Jumping straight to "split the entire app into 15 microservices."
</details>

<details>
<summary>5. [Advanced] How do you handle a transaction that spans two microservices without 2PC (Two-Phase Commit)?</summary>

- **Concise Answer:** Use the **Saga pattern** (choreography via events or orchestration via a coordinator) paired with the **Transactional Outbox** pattern and idempotent consumers.
- **Go Deeper:** 2PC blocks locks across network partitions and hurts availability. Sagas break the workflow into local ACID transactions; if step 3 fails, compensating transactions undo steps 1 and 2.
- **Common Trap:** Ignoring partial failures or forgetting that compensating actions must be idempotent and retryable.
</details>

---

## 10. Further Reading

- [Martin Fowler — MonolithFirst (2015)](https://martinfowler.com/bliki/MonolithFirst.html)
- [Martin Fowler — Microservices](https://martinfowler.com/articles/microservices.html)
- [Google SRE Book — Addressing Cascading Failures (Ch. 22)](https://sre.google/sre-book/addressing-cascading-failures/)
- [SOLID & Design Patterns (Internal)](../../08-solid-design-patterns/README.md)

---

**Navigation:** [Prev: SLO, SLI, SLA & Error Budgets](./07-slo-sli-sla-and-error-budgets.md) | [Module Index](./README.md) | [Next: Client-Server & N-Tier Architecture](./09-client-server-and-n-tier-architecture.md)
