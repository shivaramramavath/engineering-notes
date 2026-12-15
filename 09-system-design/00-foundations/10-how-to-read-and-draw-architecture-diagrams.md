# How to Read & Draw Architecture Diagrams

> Conventions for drawing clear Mermaid architecture diagrams (`<= 15` nodes, explicit legends, annotated QPS/protocols)—and how to read any diagram to spot 10x–100x bottlenecks in 30 seconds.

| Metadata | Value |
| :--- | :--- |
| **Category** | Foundations |
| **Level** | Beginner |
| **Prerequisites** | [09-client-server-and-n-tier-architecture.md](./09-client-server-and-n-tier-architecture.md) |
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

**Plain-English Definition:** An architecture diagram is a **visual contract** showing components, data stores, trust boundaries, and communication paths (synchronous vs. asynchronous). In system design interviews and design docs, we use three core Mermaid diagram types:
1. **Flowcharts (`flowchart LR` / `TB`):** Static topology—what talks to what, where caches/queues/DBs sit, and how traffic funnels down.
2. **Sequence Diagrams (`sequenceDiagram`):** Time-ordered interactions—exact request/response hops, timeouts, retries, and async handoffs.
3. **State Diagrams (`stateDiagram-v2`):** Lifecycle transitions—order states, circuit breakers (`Closed -> Open -> Half-Open`), or saga/job states.

**Why It Exists:** Prose hides ambiguity. A diagram forces you to commit to **direction of dependencies, sync vs. async boundaries, and where state lives**. A good diagram lets a reviewer spot a single point of failure (SPOF) or a 100x spike bottleneck before a single line of code is written.

---

## 2. Intuition & Mental Model

Think of **map zoom levels** (like Google Maps or the C4 model):
- You never print street-level traffic lights, sewer pipes, and continental flight routes on the **same sheet of paper**.
- Similarly, never cram 40 microservices, Kubernetes sidecars, DNS, and DB shards into one Mermaid diagram. Keep each diagram to **`<= 15` nodes** and split large systems into:
  - **System Context / Edge-to-Origin Flow** (10,000-foot view)
  - **Write Path vs. Read Path** (focused flowcharts)
  - **Critical Failure / Timeout Sequence** (sequence diagram)

**Core Invariant:** *Every diagram must have a legend, a clear direction of flow, and zero unlabeled mystery arrows.*

---

## 3. How It Works Inside

### A. Mermaid Flowchart Conventions (`<= 15` Nodes + Legend)
Use `flowchart LR` (left-to-right) for request pipelines and `flowchart TB` (top-to-bottom) for layered tiers. Always quote labels containing parentheses or brackets (`id["Label (Detail)"]`) and avoid HTML tags.

```mermaid
flowchart LR
    U["Client (100k RPS)"] --> CDN["CDN (80% Hit)"]
    CDN -- "20k RPS (HTTPS)" --> GW["API Gateway"]
    GW -- "Sync gRPC" --> API["App Tier"]
    API -- "85% Hit" --> R[("Redis Cache")]
    API -- "3k RPS (SQL)" --> DB[("Primary DB")]
    API -. "Async Event" .-> Q[["Kafka Topic"]]
    Q -. "Batch Write" .-> W["Worker"]
    W --> DB
```

*Legend: Solid arrow (`-->`) = synchronous blocking call; dashed arrow (`-.->`) = asynchronous fire-and-forget/queued; rectangle = stateless compute; cylinder (`[()]`) = stateful store; double-bracket (`[[]]`) = message broker/queue.*

### B. Mermaid Sequence Diagram Conventions
Use `sequenceDiagram` to prove **latency budgets, timeouts, and async handoffs**—especially for write paths or failure recovery.

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant GW as API Gateway
    participant API as Order Service
    participant Q as Kafka
    C->>GW: POST /orders (Idempotency-Key)
    GW->>API: Forward (timeout 500ms)
    API->>Q: Produce OrderCreated (ack=all)
    Q-->>API: Ack (4ms)
    API-->>GW: 202 Accepted
    GW-->>C: 202 Accepted
```

*Legend: Solid arrows (`->>`) = synchronous request; dashed arrows (`-->>`) = response; `autonumber` tracks exact hop count for latency budgeting.*

### C. Mermaid State Diagram Conventions
Use `stateDiagram-v2` for **circuit breakers, Saga/order lifecycles, and rate-limiter/autoscaler states**.

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open : "Error rate > 50% (10s)"
    Open --> HalfOpen : "Cooldown timer (30s)"
    HalfOpen --> Closed : "Probe succeeds"
    HalfOpen --> Open : "Probe fails"
```

*Legend: Rounded boxes = valid states; labeled arrows = explicit trigger conditions (thresholds/timers) causing transitions.*

---

## 4. Worked Math / Estimation / Simulation

All numbers below are verified via `E:\Learning\SD-scratch\foundations_part3_sim.py` (illustrative model).

### A. Why the `<= 15` Node Rule Exists (Graph Density)
In a graph with $V$ nodes, the theoretical maximum undirected edges is $\frac{V(V-1)}{2}$, while a clean layered diagram averages $\sim 1.4V$ edges:

| Nodes ($V$) | Full-Mesh Max Edges | Clean Layered Edges ($\sim 1.4V$) | Readability |
| :--- | :--- | :--- | :--- |
| $V = 8$ | 28 | **11** | Scannable in < 10 seconds |
| $V = 12$ | 66 | **17** | Ideal for interview whiteboards |
| $V = 15$ | 105 | **21** | **Upper bound** for a single diagram |
| $V = 30$ | 435 | 42 | Too dense; split into 2–3 diagrams |
| $V = 50$ | 1,225 | 70 | Unreadable wall-of-boxes |

### B. Flow-Rate Annotation Consistency Check (Reading a Diagram)
When you annotate QPS and hit rates on edges (as in Diagram 3A), you can immediately verify whether the math holds under **100k RPS**:
- **Edge:** `100,000 RPS` enters CDN.
- **CDN (80% hit rate):** $100,000 \times (1 - 0.80) = \mathbf{20,000\text{ RPS}}$ reaches API Gateway & App Tier.
- **Redis Cache (85% hit rate):** $20,000 \times (1 - 0.85) = \mathbf{3,000\text{ RPS}}$ reaches Primary DB.
- **What this reveals immediately:** If CDN or Redis flushes simultaneously (cache stampede), DB load jumps from `3,000 RPS` to `100,000 RPS` (**33.3x spike**).

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)

How to **read** any architecture diagram at 1x, 10x, and 100x load:

| Load Tier | What to Look For When Reading a Diagram | Red Flag on the Diagram |
| :--- | :--- | :--- |
| **1x (Baseline)** | Are responsibilities clear? Does every arrow have a direction and protocol? | Unlabeled boxes ("Backend"), bidirectional arrows (`<-->`) hiding who initiates calls. |
| **10x Load** | Trace every **solid (sync) arrow** into a cylinder (DB). Count how many app replicas fan into one DB without a cache or pooler. | Missing cache/CDN in front of read-heavy DBs; synchronous calls to slow third-party APIs on the hot path. |
| **100x Load** | Trace **fan-out** and **single-node bottlenecks** (single primary DB, single message broker, single NAT/LB). Look for **backpressure** (queues, rate limiters, circuit breakers). | A single Primary DB taking 100% of writes synchronously; no queue between bursty ingest and slow workers; no circuit breaker on optional dependencies. |

---

## 6. Failure Modes & Traffic Spike Behaviour

| Diagram Anti-Pattern | Symptom in Production | Root Cause Hidden by Diagram | How to Fix the Diagram |
| :--- | :--- | :--- | :--- |
| **Hidden Sync Dependency** | Core checkout fails when Analytics/Email goes down. | Diagram drew a generic arrow without marking **sync vs. async** or timeouts. | Use dashed arrows (`-.->`) for async queues; annotate timeouts and fallbacks on sync arrows. |
| **Missing Scale / QPS Numbers** | DB melts at 10x spike despite "having a cache." | Diagram didn't annotate cache hit rate or origin/DB RPS. | Annotate `RPS` and `% hit` on edges to expose stampede blast radius. |
| **The "Cloud" Black Box** | Unplanned cross-AZ egress bills and 50 ms tail latency. | Drawing one box called `AWS / K8s` hides AZ boundaries and L4/L7 hops. | Group by trust/network boundary (`subgraph`) when latency or egress matters. |
| **Omitted Retry & Timeout Loops** | 27x retry storm during partial outage. | Sequence diagram only drew the "happy path." | Add an `alt` / `loop` block or state diagram showing retry budget + circuit breaker. |

---

## 7. Trade-Offs & Alternatives

| Diagram Type | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **`flowchart LR/TB`** | Best for topology, data flow, and spotting SPOFs at a glance. | Doesn't show time ordering or concurrency/race conditions. | High-level system design, read/write path separation. |
| **`sequenceDiagram`** | Exposes exact hop count, sync blocking, timeouts, and race conditions. | Gets tall and unreadable beyond ~6–7 participants. | Auth flows, payment/Saga workflows, debugging latency budgets. |
| **`stateDiagram-v2`** | Eliminates ambiguity around edge-case transitions and recovery. | Only models one entity/mechanism at a time. | Circuit breakers, order state machines, distributed locks/leases. |
| **ASCII Diagrams** | Zero rendering dependencies; works in any terminal/code comment. | Hard to maintain for > 6–8 boxes; no automatic layout. | Tiny inline explanations inside code comments or RFCs. |

---

## 8. When to Use (and When NOT to Use)

**Use this diagramming checklist before finalizing any design doc or interview whiteboard:**
1. **Node Count:** Is each diagram `<= 15` nodes? If not, split into **Read Path**, **Write Path**, or **Control Plane vs. Data Plane**.
2. **Legend:** Did you explain solid vs. dashed arrows and shapes?
3. **Sync vs. Async:** Can a reader tell in 2 seconds which arrows block the user request?
4. **Numbers on Edges:** Are baseline and 10x/100x QPS/bandwidth annotated on critical paths?
5. **Failure Path:** Did you show where rate limiting, caching, circuit breaking, or DLQs sit?

**Do NOT:**
- Draw a single 40-node "everything diagram" to impress an interviewer—it signals you cannot prioritize the critical path.
- Use unquoted parentheses `A[Service (v2)]` or HTML `<br/>` tags in Mermaid labels (they break parsers or violate Markdown portability).

---

## 9. Interview Questions

<details>
<summary>1. [Basic] When should you draw a Flowchart vs. a Sequence Diagram in a system design interview?</summary>

- **Concise Answer:** Use a **Flowchart** to establish the overall architecture (components, caches, queues, DBs, traffic funnel). Switch to a **Sequence Diagram** when you need to prove ordering, race-condition safety, or latency budgets across hops (e.g., distributed locking, OAuth, or Saga compensation).
- **Go Deeper:** In a 45-minute interview, spend the first 10 minutes on a clean `< 15`-node Flowchart, then draw a small Sequence Diagram only for the trickiest write/consistency path.
- **Common Trap:** Trying to show time-ordered retries and race conditions inside a static flowchart.
</details>

<details>
<summary>2. [Intermediate] You are handed an architecture diagram during a design review. What are the first 3 things you check to find 10x–100x bottlenecks?</summary>

- **Concise Answer:** (1) Every **synchronous arrow** hitting a single database or third-party API, (2) **Missing buffers/caches** (no CDN, no Redis, no queue for bursty writes), and (3) **Single points of failure** (single LB, single primary DB without replica/failover).
- **Go Deeper:** Next, check the **QPS math** across edges—if edge is 100k RPS and there's no cache hit-rate annotation, ask what happens when cache misses spike.
- **Common Trap:** Focusing on cosmetic details (e.g., language choice) before tracing the critical-path bottleneck.
</details>

<details>
<summary>3. [Intermediate] Why is `<= 15` nodes a hard practical limit for architecture diagrams?</summary>

- **Concise Answer:** Cognitive load and edge density. At 15 nodes, even a clean layered graph has ~21 edges; at 30–50 nodes, edges explode (40+ to 1,200+ possible connections) and the reader cannot trace the critical path in under 30 seconds.
- **Go Deeper:** Split large systems using **zoom levels** (C4 Context -> Container -> Component) or **path separation** (Ingest Path, Query Path, Async Reconciliation Path).
- **Common Trap:** Putting monitoring, logging, CI/CD, DNS, and every microservice into the primary request-path diagram.
</details>

<details>
<summary>4. [Basic] Why should you never use bidirectional arrows (`<-->`) in a system architecture diagram?</summary>

- **Concise Answer:** Bidirectional arrows hide **who initiates the connection** (dependency direction) and **whether the call is synchronous or asynchronous**, making it impossible to trace cascading failures or firewall/trust boundaries.
- **Go Deeper:** Every request/response has an initiator (`A --> B`). Even for WebSockets or gRPC streams, label who opens the connection and what flows each way.
- **Common Trap:** Using `<-->` as shorthand for "they talk to each other," which masks circular dependencies.
</details>

<details>
<summary>5. [Advanced] How do you represent backpressure and load shedding clearly on a diagram?</summary>

- **Concise Answer:** Place explicit **Rate Limiter / Load Shedder** nodes at the Gateway/Edge, **bounded Queues** (`[[]]`) between fast producers and slow consumers, and **Circuit Breaker** states (`stateDiagram-v2`) on external/non-critical dependencies.
- **Go Deeper:** Annotate failure behavior on the edge—e.g., `429 Too Many Requests` at the gateway or `Fallback: cached response` on a tripped circuit breaker.
- **Common Trap:** Drawing an unbounded queue (`App --> Kafka --> Worker`) and assuming it solves 100x spikes without showing lag, DLQs, or shedding when the queue fills.
</details>

---

## 10. Further Reading

- [The C4 Model for Visualising Software Architecture](https://c4model.com/)
- [Mermaid.js Official Documentation (Flowchart, Sequence, State)](https://mermaid.js.org/intro/)
- [System Design Track Conventions (`SD_CONVENTIONS.md`)](../SD_CONVENTIONS.md)

---

**Navigation:** [Prev: Client-Server & N-Tier Architecture](./09-client-server-and-n-tier-architecture.md) | [Module Index](./README.md) | [Next: Networking & Edge](../01-networking-and-edge/README.md)
