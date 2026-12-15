# The Answering Framework

> A repeatable 9-step, 45-minute engineering blueprint that turns ambiguous prompts ("Design YouTube") into defensible architectures complete with capacity math, deep dives, 10x–100x scaling, and failure-mode mitigations.

| Metadata | Value |
| :--- | :--- |
| **Category** | Foundations |
| **Level** | Beginner |
| **Prerequisites** | [What Is System Design & the Three Layers](./00-what-is-system-design-and-the-three-layers.md) |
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

- **Plain-English Definition:** The Answering Framework is a structured, time-boxed sequence of 9 engineering phases: **(1) Requirements -> (2) Estimation -> (3) API -> (4) Data Model -> (5) High-Level Architecture -> (6) Deep Dive -> (7) Bottlenecks -> (8) Scaling & Spikes -> (9) Trade-Offs**.
- **Why It Exists:** Without a framework, engineers either jump straight into drawing databases before knowing the read/write ratio, or spend 25 minutes on CRUD schemas and run out of time before discussing the hardest distributed systems problems (sharding, hot keys, consensus, or traffic spikes).
- **Real-World Parallel:** In production, this same sequence is how senior engineers write **RFCs / Architecture Design Docs**—never proposing a technology until requirements, scale, and failure modes are explicit.

---

## 2. Intuition & Mental Model

Think of the framework as **zooming a camera lens in three passes**:
1. **Pass 1 — Frame the Shot (Steps 1–2, ~8 min):** What are we building, for whom, and how big is it? (Requirements + Back-of-the-Envelope Math).
2. **Pass 2 — Wide-Angle Blueprint (Steps 3–5, ~14 min):** Define the contracts (APIs), source of truth (Data Model), and end-to-end boxes (High-Level Architecture).
3. **Pass 3 — Macro Lens & Stress Test (Steps 6–9, ~23 min):** Zoom into the 2–3 hardest problems (Deep Dive), find what breaks first (Bottlenecks), push the system to **10x–100x** and unexpected spikes (Scaling), and justify why you chose X over Y (Trade-Offs).

---

## 3. How It Works Inside

```mermaid
flowchart LR
    S1["1. Requirements (4m)"] --> S2["2. Estimation (4m)"]
    S2 --> S3["3. API Design (4m)"]
    S3 --> S4["4. Data Model (5m)"]
    S4 --> S5["5. High-Level Arch (5m)"]
    S5 --> S6["6. Deep Dive (12m)"]
    S6 --> S7["7. Bottlenecks (4m)"]
    S7 --> S8["8. Scaling & Spikes (4m)"]
    S8 --> S9["9. Trade-Offs (3m)"]
```

*Legend:* Recommended time-boxing for a **45-minute** interview or design review.

### Step-by-Step Breakdown
1. **Requirements (Functional & Non-Functional):**
   - Clarify **3–5 core user flows** (in-scope vs out-of-scope).
   - Pin down **NFRs**: DAU/MAU, latency targets (`p95`/`p99`), availability (`99.9%` vs `99.99%`), consistency (strong vs eventual), durability, and read:write ratio.
2. **Back-of-the-Envelope Estimation:**
   - Compute average QPS, **peak QPS (3x–10x)**, 5-year storage, ingress/egress bandwidth, and cache memory. Use these numbers to justify every architectural choice later.
3. **API Design:**
   - Define core endpoints (`REST`, `gRPC`, or `WebSocket`/SSE), request/response shapes, pagination (`cursor` vs `offset`), and **idempotency keys** for mutating operations.
4. **Data Model & Storage Choice:**
   - List core entities, primary keys/partition keys, indexes, and access patterns. Choose SQL vs NoSQL vs Object Store vs Search Index based on access patterns and consistency needs.
5. **High-Level Architecture:**
   - Draw the three layers (Edge -> Compute -> Data) and walk through both the **write path** and **read path** end-to-end.
6. **Deep Dive (The Differentiator):**
   - Spend the largest block here on the **2–3 hardest domain-specific problems**: e.g., fan-out-on-write vs fan-out-on-read, celebrity hot keys, distributed locking, idempotent payments, or video transcoding DAGs.
7. **Bottlenecks & Single Points of Failure (SPOFs):**
   - Audit every arrow: What happens if a DB primary dies? If a cache node restarts? If an AZ goes dark?
8. **Scaling (1x -> 10x -> 100x) & Unexpected Traffic:**
   - Explain how the design evolves at 10x and 100x, and how it survives **flash crowds, viral spikes, thundering herds, and retry storms** (rate limiting, load shedding, circuit breakers, jittered backoff, request coalescing).
9. **Trade-Offs & Operational Reality:**
   - Summarize what you sacrificed (e.g., eventual consistency for low write latency, higher storage cost for pre-computed feeds) and key observability metrics (SLIs, lag, p99).

---

## 4. Worked Math / Estimation / Simulation

How time-boxing prevents the most common design failure (running out of time before Deep Dive & Scaling):

| Phase | Target Minutes (45m total) | % of Time | Primary Output |
| :--- | :---: | :---: | :--- |
| **1–2. Requirements & Estimation** | 8 min | 18% | Scope, SLAs, QPS, Peak, Storage |
| **3–5. API, Data Model & High-Level** | 14 min | 31% | Endpoints, Schema, End-to-End Flow |
| **6. Deep Dive** | 12 min | 27% | 2–3 hard mechanisms solved in detail |
| **7–9. Bottlenecks, 10x–100x & Trade-Offs** | 11 min | 24% | SPOFs, Spike defenses, Explicit trade-offs |

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)

How the **design itself** should adapt across scales when you present Step 8:
- **1x (Launch / MVP):** Single-region, managed relational DB + standby, small Redis cache, stateless containers behind a managed LB. *Goal: ship fast, keep ops simple.*
- **10x (Growth):** Read replicas, CDN for static/public reads, async message queue for non-critical side effects (emails, analytics), connection pooling, HPA autoscaling. *Goal: remove synchronous bottlenecks.*
- **100x (Hyper-Scale):** Horizontal sharding by tenant/entity key, multi-region active-active or edge-read/home-write, cell-based isolation, priority-based load shedding, and automated chaos testing. *Goal: bound blast radius and survive regional faults.*

---

## 6. Failure Modes & Traffic Spike Behaviour

| Design Mistake / Failure | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Skipping Step 2 (Estimation)** | Over-engineered Kafka/Cassandra for 10 QPS, or single MySQL for 100k write QPS | Guessing architecture without numbers | Always compute avg QPS, 10x peak, and 5-year TB first |
| **Happy-Path-Only Architecture** | Design collapses on first viral spike or DB failover | No mention of Steps 7–8 (SPOFs, retries, load shedding) | Explicitly trace retry storms, cache stampedes, and AZ loss |
| **Schema-First Without Access Patterns** | Slow joins, full-table scans at 10x | Designed normalized tables without checking read queries | Write down top 3 read/write queries before picking DB/indexes |
| **No Idempotency on Writes** | Duplicate orders/charges during client retries | Non-idempotent `POST` under network timeouts | Require `Idempotency-Key` header + unique constraint / Redis dedup |

---

## 7. Trade-Offs & Alternatives

| Approach | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **Top-Down 9-Step Framework** | Ensures requirements & numbers drive architecture; leaves time for deep dives | Can feel rigid if interviewer wants to jump straight to one component | Standard 45–60 min interviews & production RFCs |
| **Bottom-Up (Data-Model First)** | Strong schema rigor early | Risks missing scale/latency constraints that invalidate the schema | Data-intensive internal tools with fixed, small QPS |
| **Iterative / Conversational** | Adapts to interviewer cues ("let's zoom into sharding now") | Easy to lose track of unaddressed NFRs | Senior/Staff interviews—use the 9 steps as a mental checklist |

---

## 8. When to Use (and When NOT to Use)

- **Use this 9-step framework** for every open-ended system design interview and every new production architecture RFC.
- **Adapt the pacing** if the interviewer explicitly narrows the scope (e.g., "Assume APIs and DB are given; focus 35 minutes on the distributed rate limiter"). Check off Steps 1–4 in 3 minutes and move straight to Step 6.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] How much time should you spend on requirements and estimation in a 45-minute interview?</summary>

- **Concise Answer:** Roughly 8 minutes total (~4 minutes for requirements/NFRs, ~4 minutes for estimation).
- **Go Deeper:** The goal of estimation is order-of-magnitude sizing (is this 100 QPS or 100,000 QPS? 100 GB or 100 TB?), not 4-decimal precision.
- **Common Trap:** Spending 15 minutes clarifying minor UI edge cases and running out of time for the deep dive.
</details>

<details>
<summary>2. [Basic] Why should API Design (Step 3) come before High-Level Architecture (Step 5)?</summary>

- **Concise Answer:** APIs define the exact inputs, outputs, protocols (REST vs WebSocket vs gRPC), and consistency expectations that the architecture must fulfill.
- **Go Deeper:** Discovering mid-architecture that you need real-time bidirectional push (WebSockets) instead of polling changes your load balancer, connection state, and scaling model.
- **Common Trap:** Drawing generic "API Gateway -> Service" boxes without ever specifying what endpoints or payloads exist.
</details>

<details>
<summary>3. [Intermediate] What makes a good "Deep Dive" (Step 6)?</summary>

- **Concise Answer:** Tackling the 2–3 hardest, non-obvious bottlenecks specific to the problem—not explaining basic CRUD or how a load balancer works.
- **Go Deeper:** For a URL shortener, deep dive into collision-free short-code generation and hot-key caching; for a chat app, deep dive into WebSocket connection routing, fan-out, and offline delivery ordering.
- **Common Trap:** Waiting for the interviewer to drag you into a deep dive instead of proactively proposing the hardest areas.
</details>

<details>
<summary>4. [Intermediate] How do you handle an interviewer who changes a requirement mid-way (e.g., "Now scale it 100x")?</summary>

- **Concise Answer:** Treat it as a natural transition to Step 8: identify which component saturates first at 100x and evolve only what breaks.
- **Go Deeper:** Walk layer by layer—CDN/edge absorbs reads, stateless compute scales out, primary DB splits into read replicas or horizontal shards, and load shedding protects the core.
- **Common Trap:** Starting the entire diagram over from scratch instead of evolving the existing bottlenecks.
</details>

<details>
<summary>5. [Advanced] Why do Staff+ interviews weight Steps 7–9 (Bottlenecks, Spikes, Trade-Offs) so heavily?</summary>

- **Concise Answer:** Any mid-level engineer can draw a happy-path diagram with a cache and a queue; senior/staff engineers are evaluated on how systems fail, degrade gracefully, and balance cost/complexity.
- **Go Deeper:** Discussing error budgets, blast-radius isolation (cells), operational toil, and explicit trade-offs shows production ownership.
- **Common Trap:** Claiming your architecture "has no bottlenecks" or "handles infinite scale with Kubernetes."
</details>

---

## 10. Further Reading
- [CS System Design Fundamentals — Common Design Question Outlines](../../07-cs-fundamentals/system-design-fundamentals/10-common-design-questions-outlines.md)
- [Google SRE Book — Handling Overload](https://sre.google/sre-book/handling-overload/)

---

**Navigation:** [Prev: What Is System Design](./00-what-is-system-design-and-the-three-layers.md) | [Module Index](./README.md) | [Next: Functional vs Non-Functional Requirements](./02-functional-vs-non-functional-requirements.md)
