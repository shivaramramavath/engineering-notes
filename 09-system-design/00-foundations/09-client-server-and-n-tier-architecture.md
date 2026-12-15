# Client-Server & N-Tier Architecture

> How separating presentation, stateless application logic, caching, and persistent state lets each layer scale independently—and where connection pools and queues snap under 10x–100x load.

| Metadata | Value |
| :--- | :--- |
| **Category** | Foundations |
| **Level** | Beginner |
| **Prerequisites** | [08-monolith-vs-modular-monolith-vs-microservices.md](./08-monolith-vs-modular-monolith-vs-microservices.md) |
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

**Plain-English Definition:**
- **Client-Server Model:** A split of responsibilities where **clients** (browsers, mobile apps, CLI tools) initiate requests and render UI, while **servers** validate input, enforce business rules, and manage shared state.
- **N-Tier Architecture:** Organizing the server side into **physically or logically separated horizontal layers** (typically Edge/CDN, Load Balancer/Gateway, Stateless Application Tier, Caching/Messaging Tier, and Data Tier) where each tier communicates only with adjacent tiers.

**Why It Exists:** In a naive 1-tier or 2-tier setup (clients connecting directly to a database), you cannot safely enforce auth, you leak schema details to untrusted devices, and every client holds an expensive database socket. N-tier architecture isolates **untrusted clients**, **stateless compute** (cheap to autoscale), and **stateful storage** (hard to scale, needs protection).

---

## 2. Intuition & Mental Model

Think of a **modern bank branch**:
- **Client:** The customer walking in (untrusted, unpredictable arrival rate).
- **Edge / Load Balancer (Security & Greeter):** Checks ID, blocks obvious attackers, and directs customers to an open teller.
- **Application Tier (Tellers):** Stateless workers—any teller can serve any customer using the shared rulebook. If a rush hits, the bank opens more teller windows.
- **Cache Tier (Quick-Access Clipboard):** Holds today's exchange rates and frequently requested balances so tellers don't walk to the vault every time.
- **Database Tier (The Vault):** Single source of truth with strict locks and limited doors. If 500 tellers all try to squeeze into the vault at once, everything grinds to a halt.

**Core Invariant:** *Keep the Application Tier stateless.* The moment an app server stores user session state only in local RAM, you lose the ability to freely autoscale, drain, or replace instances during a traffic spike.

---

## 3. How It Works Inside

```mermaid
flowchart LR
    C["Client (Web/Mobile)"] --> CDN["Edge / CDN"]
    CDN -- "Cache miss" --> LB["L7 Load Balancer"]
    LB --> APP1["App Server 1"]
    LB --> APP2["App Server N"]
    APP1 --> CACHE[("Redis Cache")]
    APP2 --> CACHE
    APP1 --> POOL["Connection Pooler"]
    APP2 --> POOL
    POOL --> DB[("Primary DB")]
    DB -. "Async repl" .-> RDB[("Read Replica")]
```

*Legend: Solid arrows = synchronous request/response path. Dashed arrow = asynchronous WAL replication. The Connection Pooler (e.g., PgBouncer / Vitess) decouples app instance count from physical DB connections.*

How a request flows through the tiers:
1. **Presentation / Client Tier:** Renders UI, caches local state, retries idempotent requests with jitter. Never holds DB credentials.
2. **Edge & Load Balancing Tier (Tier 1):** Terminates TLS, absorbs static traffic at CDN, enforces rate limits/WAF, and distributes dynamic requests across healthy app servers.
3. **Stateless Application Tier (Tier 2):** Executes business logic, authz checks, and orchestration. Scales horizontally via Kubernetes HPA or VM autoscaling groups.
4. **Caching & Async Tier (Tier 3):** Redis/Memcached absorbs hot reads; message queues (Kafka/SQS) absorb bursty writes and decouple slow work.
5. **Data Tier (Tier 4):** Primary relational/NoSQL store + read replicas. Protected by a **connection pooler** so 200 app pods do not open 4,000 raw DB sockets.

For concrete caching and queue patterns, see [Project Patterns](../../06-project-patterns/README.md) and [DevOps & Infrastructure](../../04-devops/README.md).

---

## 4. Worked Math / Estimation / Simulation

All numbers below are verified via `E:\Learning\SD-scratch\foundations_part3_sim.py` (illustrative model).

### A. Connection Pool Explosion Across 1x -> 10x -> 100x
**Assumptions:** Baseline `1x = 1,000 RPS`. Each stateless app instance handles `500 RPS` (min 4 instances for HA) and opens a local DB pool of `20 connections`.

| Load Tier | Traffic ($\lambda$) | App Instances ($\lceil \lambda / 500 \rceil$, min 4) | Direct DB Connections ($20/\text{instance}$) | Impact on Primary PostgreSQL |
| :--- | :--- | :--- | :--- | :--- |
| **1x (Baseline)** | 1,000 RPS | 4 | **80** | Healthy; well within default `max_connections`. |
| **10x Spike** | 10,000 RPS | 20 | **400** | Context-switching & memory overhead rise; latency degrades. |
| **100x Viral** | 100,000 RPS | 200 | **4,000** | **DB OOM / connection exhaustion** unless pooled (PgBouncer) + cached. |

### B. Little's Law ($L = \lambda \cdot W$) Under DB Slowdown
Little's Law states that the average number of concurrent in-flight requests $L$ equals arrival rate $\lambda$ multiplied by average response time $W$:
- **Healthy 10x ($\lambda = 10,000\text{ RPS}, W = 5\text{ ms}$):** $L = 10,000 \times 0.005 = \mathbf{50}$ concurrent in-flight requests.
- **Degraded DB 10x ($\lambda = 10,000\text{ RPS}, W = 200\text{ ms}$):** $L = 10,000 \times 0.200 = \mathbf{2,000}$ concurrent requests (40x jump in held threads/sockets!).
- **100x Spike + Degraded DB ($\lambda = 100,000\text{ RPS}, W = 200\text{ ms}$):** $L = 100,000 \times 0.200 = \mathbf{20,000}$ concurrent requests—instant thread-pool saturation and `502/504` cascade unless requests are shed or timeouts cut $W$ short.

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)

| Load Tier | What Holds | What Saturates First | How Architecture Adapts |
| :--- | :--- | :--- | :--- |
| **1x (1k RPS)** | Simple 3-tier (LB -> 4 App -> 1 Primary DB) handles load with < 10 ms p95. | Nothing, assuming basic indexes exist. | Keep it simple; avoid premature sharding or complex meshes. |
| **10x (10k RPS)** | Stateless app tier scales out smoothly to ~20 pods. | **Primary DB read IOPS & connections** (400 direct connections). | Add **CDN** for static/cacheable GETs, **Redis** for hot reads, **Read Replicas** for read-heavy queries, and **PgBouncer/Proxy** for connection multiplexing. |
| **100x (100k RPS)** | CDN + Redis + stateless app tier (200+ pods) absorb 85–95% of read volume. | **Single Primary DB write throughput**, network NAT/LB limits, and synchronous write bursts. | Partition/shard DB writes, move non-critical writes to **async queues (Kafka/SQS)**, use **rate limiting & prioritized load shedding** at the gateway. |

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **DB Connection Exhaustion** | App autoscaler spins up 100 new pods; DB starts rejecting connections (`FATAL: too many clients`). | Each app pod opens its own fixed pool directly to the DB. | Put a transaction-mode **connection pooler** (PgBouncer, RDS Proxy, Vitess) in front of the DB; cap per-pod pool sizes. |
| **Little's Law Queue Pileup** | App CPU is low, yet all worker threads are stuck and latency spikes to 30s. | Slow downstream DB increases $W$, causing $L = \lambda \cdot W$ to exceed thread/worker limits. | Strict downstream timeouts, bounded queues (fail fast with `503`), and circuit breakers. |
| **Sticky Session Imbalance** | One app server hits 100% CPU while 10 others sit at 10% during a spike. | Stateful in-memory sessions + L7 sticky cookies pin viral users/tenants to specific pods. | Move session state to Redis or signed JWTs so any app server can handle any request. |
| **Cache Stampede on Tier 3** | Redis key expires during a flash crowd; 5,000 app threads hit the DB simultaneously. | Uncoordinated cache-aside misses all query the DB for the same key. | Request coalescing (`singleflight`), jittered TTLs, or probabilistic early refresh. |
| **Autoscaler Lag (Cold Start)** | Traffic jumps 10x in 30 seconds; pods take 3 minutes to boot and warm up. | Reactive CPU-based HPA scales too slowly for sudden spikes. | Over-provision headroom (e.g., 30–40% buffer), use pre-warmed pools, and shed non-critical load at the gateway. |

---

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **2-Tier (Client -> DB)** | Zero middleware; trivial for internal/desktop tools. | Exposes DB to untrusted clients; no shared cache; connection explosion. | Prototyping, internal admin tools, or BaaS with row-level security (e.g., Supabase) at small scale. |
| **Classic 3-Tier (LB -> App -> DB)** | Clean separation of concerns; stateless app scaling; easy to reason about. | Single DB becomes bottleneck at 10x–100x without cache/pooling. | Most web/mobile backends from 0 to ~10k RPS. |
| **N-Tier (+ CDN, Cache, Pooler, Queue)** | Protects DB; absorbs 10x–100x spikes gracefully; independent tier scaling. | More moving parts, cache invalidation complexity, eventual consistency on async paths. | Production systems facing public internet traffic and unpredictable spikes. |
| **Serverless / Edge-First** | Scales from 0 to bursty load without managing VMs; low idle cost. | Cold starts, strict execution limits, and **still** hits DB connection limits without an HTTP/pool proxy. | Spiky, event-driven, or cron/webhook workloads. |

---

## 8. When to Use (and When NOT to Use)

**Use Stateless N-Tier Architecture when:**
- You serve untrusted external clients (web, mobile, public APIs) and need centralized auth, rate limiting, and schema hiding.
- Your read/write workloads are asymmetric (e.g., 95% reads) and benefit from CDN + Redis + Read Replicas.
- You need horizontal autoscaling of compute without touching stateful storage.

**Do NOT over-tier when:**
- Every tier adds a network hop (~0.5–2 ms). Avoid adding unnecessary internal proxies or "pass-through" microservice tiers that only forward JSON without adding caching, security, or isolation value.
- Ultra-low-latency systems (e.g., HFT matching engines, in-memory game servers) often co-locate state and compute in memory and persist asynchronously, bypassing classic N-tier request/response DB round-trips.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why must the Application Tier be stateless in an N-Tier architecture?</summary>

- **Concise Answer:** So any load-balanced app server can handle any request, allowing you to autoscale out during spikes, drain nodes for deploys, and survive instance crashes without losing user sessions.
- **Go Deeper:** Externalize session state to Redis or use stateless signed tokens (JWTs). Stateful in-memory sessions force sticky routing, which breaks even load distribution and causes hot-spotting.
- **Common Trap:** Saying "stateless means no database." Stateless means *no per-client state stored in the app server's local memory/disk* between requests.
</details>

<details>
<summary>2. [Intermediate] You autoscale your stateless app tier from 10 to 200 pods during a 20x spike, and suddenly the database crashes. Why?</summary>

- **Concise Answer:** Connection pool exhaustion. If each pod opens 20 DB connections, 200 pods open 4,000 connections, overwhelming PostgreSQL/MySQL memory and lock/context-switch overhead.
- **Go Deeper:** Fix by placing a transaction-mode connection pooler (PgBouncer, RDS Proxy, Vitess) between the app tier and DB, capping active DB connections while multiplexing thousands of client sockets.
- **Common Trap:** Increasing `max_connections` on the DB to 5,000—which just causes OOM or severe CPU thrashing under contention.
</details>

<details>
<summary>3. [Intermediate] How does Little's Law ($L = \lambda \cdot W$) explain why a slow database kills the entire web tier?</summary>

- **Concise Answer:** Even if arrival rate $\lambda$ stays constant, a 40x increase in DB response time $W$ (e.g., 5 ms to 200 ms) increases concurrent in-flight requests $L$ by 40x, exhausting all app worker threads and memory.
- **Go Deeper:** Once threads are exhausted, healthy endpoints that don't even touch the slow query also time out. Mitigate with strict per-query timeouts, bulkheads (separate pools), and fast-fail load shedding.
- **Common Trap:** Looking only at CPU utilization; during a Little's Law pileup, app CPU is often near 0% because threads are blocked waiting on I/O.
</details>

<details>
<summary>4. [Advanced] How do you scale a 3-tier architecture from 1,000 RPS to 100,000 RPS without rewriting the core app?</summary>

- **Concise Answer:** Push work outward and async: (1) CDN for static/cacheable GETs (cuts ~80% of edge traffic), (2) Redis cache + Read Replicas for remaining reads, (3) Connection pooler in front of DB, and (4) Queue (Kafka/SQS) for bursty non-blocking writes.
- **Go Deeper:** Annotate the traffic funnel: 100k RPS at edge $\to$ 20k RPS origin $\to$ 3k RPS DB reads. If writes still saturate the primary DB, introduce sharding or CQRS.
- **Common Trap:** Scaling only the app tier and forgetting that the database is the single-point bottleneck.
</details>

<details>
<summary>5. [Basic] What is the difference between L4 and L7 load balancing in the Edge/LB tier?</summary>

- **Concise Answer:** L4 operates on TCP/UDP (IP + port) and forwards packets fast without inspecting payloads; L7 terminates TLS and inspects HTTP headers/paths/cookies to route, rate-limit, or cache.
- **Go Deeper:** Production N-tier stacks often use both: an L4 LB (e.g., Maglev/NLB) at the front for massive packet throughput, feeding L7 proxies (Envoy/ALB/Nginx) for smart routing and auth.
- **Common Trap:** Assuming L7 is always better without noting its TLS/parsing CPU cost, or forgetting that L4 cannot route `/api/v1` vs `/api/v2`.
</details>

---

## 10. Further Reading

- [Google SRE Book — Handling Overload (Ch. 21)](https://sre.google/sre-book/handling-overload/)
- [Vitess Documentation — Connection Pooling & Scaling MySQL](https://vitess.io/docs/)
- [Nginx / Envoy Proxy Architecture](https://www.envoyproxy.io/)
- [Project Patterns (Internal)](../../06-project-patterns/README.md)

---

**Navigation:** [Prev: Monolith vs Modular Monolith vs Microservices](./08-monolith-vs-modular-monolith-vs-microservices.md) | [Module Index](./README.md) | [Next: How to Read & Draw Architecture Diagrams](./10-how-to-read-and-draw-architecture-diagrams.md)
