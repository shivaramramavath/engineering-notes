# What Is System Design & the Three Layers

> System design is the discipline of making explicit engineering trade-offs under constraints—decomposing any distributed application into Edge/Ingress, Compute/Application, and Data/State layers that can survive 10x–100x traffic spikes.

| Metadata | Value |
| :--- | :--- |
| **Category** | Foundations |
| **Level** | Beginner |
| **Prerequisites** | [CS System Design Fundamentals](../../07-cs-fundamentals/system-design-fundamentals/README.md) |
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

- **Plain-English Definition:** System design is the process of defining the architecture, components, interfaces, data flows, and failure boundaries of a software system so it satisfies both what users need (**functional requirements**) and how reliably, fast, and cheaply it must run (**non-functional requirements**).
- **Formal Precision:** At scale, no single machine can hold all data, serve all concurrent connections, or survive hardware faults alone. System design exists to partition work and state across unreliable nodes over an asynchronous network while preserving explicit guarantees on **latency**, **throughput**, **availability**, **consistency**, and **cost**.
- **Core Principle:** There is no "best" architecture in the abstract—only architectures optimized for specific constraints. Every box you add to a diagram (a cache, a queue, a replica) buys one property (e.g., lower read latency) at the expense of another (e.g., stale reads, operational complexity, or higher cost).

---

## 2. Intuition & Mental Model

Think of a busy **international airport** rather than a single ticket booth:
1. **Layer 1 — Edge & Ingress (Security Check & Terminal Gates):** Filters out bad actors (WAF/DDoS), terminates TLS, routes passengers to the right terminal (L4/L7 Load Balancer), and answers common questions at the info desk without bothering the back office (CDN/Edge Cache).
2. **Layer 2 — Compute & Application (Check-in Counters & Baggage Handlers):** Stateless workers that follow business rules—verifying tickets, orchestrating calls, and handing off heavy or slow tasks (like loading luggage onto a plane) to async conveyors (message queues and background workers).
3. **Layer 3 — Data & State (The Manifest & Vault):** The source of truth where durable records live (OLTP databases, object storage, search indexes) alongside a fast short-term memory desk (distributed cache like Redis).

**Three Core Invariants:**
- **Keep Layer 2 stateless** whenever possible so you can add or kill app servers in seconds during a traffic spike.
- **Protect Layer 3 at all costs** because disks, locks, and consensus protocols scale orders of magnitude more slowly than stateless compute.
- **Shed or absorb spikes at Layer 1** before they ever reach Layer 3.

---

## 3. How It Works Inside

Every request traverses the three layers in order, though **cache hits** and **edge rejections** short-circuit early to protect deeper layers:

```mermaid
flowchart LR
    C[Client] --> E1[CDN / WAF / DNS]
    E1 --> E2[L4 / L7 Load Balancer]
    E2 --> A1[Stateless App Servers]
    A1 --> A2[Async Queue + Workers]
    A1 --> D1[(Distributed Cache)]
    A1 --> D2[(Primary OLTP DB)]
    D2 --> D3[(Read Replicas / Object Store)]
    A2 --> D2
```

*Legend:* `E*` = Layer 1 (Edge & Ingress), `A*` = Layer 2 (Compute & Application), `D*` = Layer 3 (Data & State).

1. **Read Path:** Client -> DNS/CDN (static/cacheable responses served here) -> Load Balancer -> App Server -> Distributed Cache (`hit` returns in ~1–2 ms; `miss` queries Read Replica or Primary DB and populates cache).
2. **Write Path:** Client -> Load Balancer (rate-limited & authenticated) -> App Server -> Primary DB (ACID transaction) -> optional async event pushed to Queue -> Workers update search index, analytics, or fan-out caches.

---

## 4. Worked Math / Estimation / Simulation

Why does separating the three layers matter quantitatively? Consider a system serving **10,000 QPS** at peak:
- **Without Layer 1 & Cache (every request hits Layer 3 DB):** If a DB query takes `5 ms` on average and a single PostgreSQL node saturates around `5,000` complex read QPS, `10,000 QPS` saturates the DB, queues build up, latency spikes to seconds, and connections exhaust.
- **With Layer 1 CDN + Layer 3 Cache (90% hit rate):**
  - `50%` (`5,000 QPS`) served at **Layer 1 CDN** (~10–20 ms RTT, zero origin load).
  - `40%` (`4,000 QPS`) served by **Layer 2 + Redis Cache** (~1–2 ms internal RTT).
  - Only `10%` (`1,000 QPS`) reaches **Layer 3 DB**—leaving **80% headroom** for writes and spikes.

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)

| Scale | Layer 1: Edge & Ingress | Layer 2: Compute & App | Layer 3: Data & State | What Saturates First |
| :--- | :--- | :--- | :--- | :--- |
| **1x (Baseline)** | Single DNS + managed LB / reverse proxy | 2–4 stateless containers behind LB | 1 Primary DB + 1 standby replica + small Redis | Single-node DB connections or unindexed queries |
| **10x** | Multi-AZ LBs, CDN for static/public reads, edge rate limiting | Auto-scaling group (HPA/ASG), async queues for slow jobs | Read replicas, connection pooling (PgBouncer/ProxySQL), larger cache tier | Primary DB write IOPS, cache memory, or NAT/LB ephemeral ports |
| **100x** | Anycast DNS, Geo-routing, WAF, L4 DSR (Maglev/IPVS) + L7 Envoy | Multi-region stateless fleets, cell-based isolation, circuit breakers | Horizontal sharding (Vitess/Citus/NoSQL), multi-tier cache, CQRS, cold tiering | Cross-AZ/region network bandwidth, hot-key shards, consensus/lock contention |

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Flash Crowd (100x reads)** | Origin 503s, DB CPU 100% | Cache miss storm or uncached query path | Serve stale-while-revalidate at CDN/Edge; request coalescing (`singleflight`) |
| **Retry Storm** | Traffic multiplies 3x–10x during partial outage | Clients retry immediately without backoff/jitter | Exponential backoff + full jitter; server-side load shedding (`429`/`503` + `Retry-After`) |
| **Layer 3 Lock Contention** | App threads block; Little's Law concurrency explodes | Long DB transactions or hot-row updates | Shorten transactions, queue writes, shard hot keys, add circuit breakers |
| **LB / Gateway Saturation** | High TCP SYN drops, TLS handshake timeouts | Ephemeral port exhaustion or L7 CPU spike | Use L4 load balancing in front of L7, keep-alive connection reuse, HTTP/2 & HTTP/3 |

---

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **Three-Layer Modular Monolith** | Simple deployment, ACID joins, low network hops | Shared blast radius, single language/runtime scaling | Early stage (`1x–10x`), small teams (< 30 engineers) |
| **Three-Layer Microservices** | Independent scaling & deploys per domain, fault isolation | Network latency, distributed tracing/debugging, eventual consistency | Large orgs (`10x–100x+`), distinct scaling profiles per service |
| **Serverless / Edge-First** | Zero idle cost, instant burst scaling for stateless compute | Cold starts, execution time limits, DB connection storms | Spiky/unpredictable workloads paired with connection pooling |

---

## 8. When to Use (and When NOT to Use)

- **Always use the Three-Layer mental model** when designing web, mobile, API, or streaming backends—it immediately clarifies where state lives and where spikes should be absorbed.
- **Do NOT over-engineer Layer 2/3 at 1x scale:** Do not introduce Kafka, 10 microservices, and sharded NoSQL for a 50 QPS internal tool; start with a clean modular monolith on a managed relational DB, while keeping interfaces clean enough to extract layers later.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why is Layer 3 (Data & State) almost always the hardest layer to scale?</summary>

- **Concise Answer:** Stateless compute (Layer 2) can be cloned horizontally in seconds because instances share nothing. Data (Layer 3) is bound by physics: disk I/O, network replication latency, and coordination/locking invariants.
- **Go Deeper:** Adding a database shard requires data migration, rebalancing, and updating routing metadata—plus distributed transactions or eventual consistency trade-offs.
- **Common Trap:** Saying "just add more databases" without explaining read replicas vs write sharding and consistency implications.
</details>

<details>
<summary>2. [Basic] What happens if you scale Layer 2 (app servers) 10x during a traffic spike without protecting Layer 3?</summary>

- **Concise Answer:** You accelerate the death of Layer 3. Ten times as many app servers open 10x as many DB connections and fire 10x as many queries at an already-saturated database.
- **Go Deeper:** Always pair Layer 2 autoscaling with connection pooling (e.g., PgBouncer), circuit breakers, and backpressure/load shedding.
- **Common Trap:** Assuming Kubernetes HPA alone solves traffic spikes.
</details>

<details>
<summary>3. [Intermediate] Where should rate limiting live—Layer 1, Layer 2, or Layer 3?</summary>

- **Concise Answer:** Coarse, high-volume protection (IP/ASN/DDoS) belongs at **Layer 1 (Edge/WAF/API Gateway)**. Fine-grained business quotas (per-tenant, per-plan) live at **Layer 1/2** backed by a fast **Layer 3** store (Redis) or local token buckets.
- **Go Deeper:** Rejecting abusive traffic at Layer 1 saves TLS, serialization, and compute cost downstream.
- **Common Trap:** Putting rate-limit checks inside the primary OLTP database.
</details>

<details>
<summary>4. [Intermediate] How does a CDN at Layer 1 help even for dynamic, personalized apps?</summary>

- **Concise Answer:** Even if the main feed is personalized, 70–90% of bytes (JS/CSS/images/video segments) and unauthenticated/public endpoints can be offloaded to the CDN, plus the CDN terminates TLS close to users.
- **Go Deeper:** Edge workers can also perform JWT verification, A/B routing, and serve stale-while-revalidate fallbacks during origin brownouts.
- **Common Trap:** Claiming "CDNs only work for static HTML websites."
</details>

<details>
<summary>5. [Advanced] Why do systems fail catastrophically at 10x load even when average CPU was only 30% at 1x?</summary>

- **Concise Answer:** Non-linear bottlenecks: lock contention, queue buildup (Little's Law), GC pauses, and retry storms push latency past client timeouts, triggering a positive feedback loop of retries.
- **Go Deeper:** Once queue arrival rate `λ` exceeds service rate `μ`, queue depth and latency grow unboundedly until memory or timeouts fail.
- **Common Trap:** Extrapolating capacity linearly from CPU utilization alone.
</details>

---

## 10. Further Reading
- [Google SRE Book — Handling Overload (Ch. 21)](https://sre.google/sre-book/handling-overload/)
- [Google SRE Book — Addressing Cascading Failures (Ch. 22)](https://sre.google/sre-book/addressing-cascading-failures/)
- [CS System Design Fundamentals](../../07-cs-fundamentals/system-design-fundamentals/README.md)

---

**Navigation:** [Module Index](./README.md) | [Next: The Answering Framework](./01-the-answering-framework.md)
