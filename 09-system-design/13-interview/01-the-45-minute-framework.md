# The 45-Minute Framework

> A disciplined time-boxing script that ensures you finish with a complete architecture, deep dives, and failure/spike analysis—never running out of time at box #3.

| Metadata | Value |
| :--- | :--- |
| **Category** | Interview Execution |
| **Level** | All Levels |
| **Prerequisites** | [`00-how-system-design-interviews-are-evaluated`](./00-how-system-design-interviews-are-evaluated.md) |
| **Time to Read** | 15–20 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [Why Candidates Run Out of Time](#1-why-candidates-run-out-of-time)
2. [The 45-Minute Pacing Loop](#2-the-45-minute-pacing-loop)
3. [Phase-by-Phase Execution & Verbal Scripts](#3-phase-by-phase-execution--verbal-scripts)
4. [What to Skip vs What to Emphasize](#4-what-to-skip-vs-what-to-emphasize)
5. [Interview Questions](#5-interview-questions)

---

## 1. Why Candidates Run Out of Time

Most failed system design interviews die in one of two places:
1. **The 20-Minute Requirements Trap:** Debating minor UI features or doing 10 minutes of arithmetic that never informs the design.
2. **The Premature Deep-Dive Trap:** Spending 15 minutes explaining Consistent Hashing or Raft internals while the rest of the system isn't even on the board.

Time-boxing fixes both.

---

## 2. The 45-Minute Pacing Loop

```mermaid
flowchart LR
    P1["0-5m: Clarify & SLOs"] --> P2["5-12m: Capacity & API/Data"]
    P2 --> P3["12-24m: High-Level Design"]
    P3 --> P4["24-38m: Deep Dives & Spikes"]
    P4 --> P5["38-45m: Trade-Offs & Wrap"]
```
*Legend: Five time-boxed phases for a standard 45-minute interview (leaving ~5 min buffer for intros/questions).*

| Phase | Time Window | Deliverable on Board | Checkpoint Question |
| :--- | :--- | :--- | :--- |
| **1. Clarify & Scope** | `00:00 – 05:00` | 3–4 functional reqs, 3–4 NFRs/SLOs | *"Does this scope match what you had in mind?"* |
| **2. Estimate & Contracts** | `05:00 – 12:00` | Peak QPS, storage, bandwidth, 2–3 APIs, core schema | *"These numbers tell us we're read-heavy / egress-bound..."* |
| **3. High-Level Design** | `12:00 – 24:00` | End-to-end boxes + numbered request flows | *"That covers the happy path. Where would you like to go deeper?"* |
| **4. Deep Dives & Spikes** | `24:00 – 38:00` | Hardest 2 bottlenecks + 10x/100x spike & failure plan | *"Under a 100x spike, here is how we shed load and protect the DB."* |
| **5. Trade-Offs & Ops** | `38:00 – 45:00` | Alternatives, monitoring/SLOs, cost, wrap-up | *"If we had another 6 months, here is what we'd evolve next."* |

---

## 3. Phase-by-Phase Execution & Verbal Scripts

### Phase 1: Clarify & Scope (`00:00 – 05:00`)
- **Goal:** Bound the problem so you don't design all of YouTube when asked for video upload.
- **Script:** *"Before I draw anything, let me spend 3–4 minutes aligning on scope, scale, and SLOs so we focus on the right bottlenecks."*
- Lock in: Core user flows (2–3), scale (DAU/concurrent), consistency needs, and latency targets.

### Phase 2: Capacity, API & Data Model (`05:00 – 12:00`)
- **Goal:** Establish *quantitative* constraints that justify your architecture.
- **Script:** *"Let's do quick back-of-the-envelope math to see if we're bottlenecked by write QPS, read QPS, storage, or network egress."*
- Write 2–3 clean REST/gRPC/WebSocket endpoints and the core table/document schema (primary key + shard key). Don't write boilerplate CRUD fields.

### Phase 3: High-Level Design (`12:00 – 24:00`)
- **Goal:** Get a working, end-to-end architecture on the board *before* optimizing.
- **Script:** *"I'll start with the simplest architecture that satisfies our functional requirements, then we'll stress-test it."*
- Trace **Write Path** (`1 -> 2 -> 3`) and **Read Path** (`A -> B -> C`) explicitly.

### Phase 4: Deep Dives & Unexpected Traffic (`24:00 – 38:00`)
- **Goal:** Prove Senior/Staff depth on the hardest 1–2 problems *plus* 10x/100x spike resilience.
- **Script:** *"I see two main risks here: [e.g., hot-key celebrity fan-out] and [e.g., cache stampede during a 100x spike]. Let's dive into [Risk 1] first—unless you'd prefer to start elsewhere?"*
- Always include:
  - What saturates first at **10x** and **100x** load.
  - How you protect stateful stores (connection pools, singleflight, rate limiting, load shedding, graceful degradation).

### Phase 5: Trade-Offs, Observability & Wrap-Up (`38:00 – 45:00`)
- **Goal:** Show production ownership.
- Cover: Key SLO metrics/alerts (p99 latency, error rate, queue lag, cache hit ratio), 1–2 rejected alternatives, and cost drivers.

---

## 4. What to Skip vs What to Emphasize

| Skip (Low Signal) | Emphasize (High Signal) |
| :--- | :--- |
| Login/OAuth boilerplate (unless auth *is* the prompt) | Exact sharding/partitioning key and why it avoids hot shards |
| Listing 15 columns (`created_at`, `updated_at`, `is_deleted`) | Access patterns, indexes, and storage engine fit (LSM vs B-tree) |
| Drawing generic "Load Balancer" explanations | What happens when a cache node dies or traffic jumps 100x |
| Calculating exact byte counts of HTTP headers | Order-of-magnitude bottlenecks (e.g., 20 Tbps egress vs 1k write QPS) |

---

## 5. Interview Questions

<details>
<summary>1. [Execution] What if the interviewer interrupts my Phase 2 math and says "Skip the math, just design it"?</summary>

- **Concise Answer:** Immediately stop calculating and move to Phase 3, keeping only the key scale assumption (e.g., "Got it—we'll assume read-heavy at ~100k QPS and jump straight into the architecture").
- **Go Deeper:** Never argue to finish your math. The interviewer is signaling they already know the scale and want to spend time on architecture and deep dives.
- **Common Trap:** Insisting on finishing storage calculations for 3 more minutes.
</details>

<details>
<summary>2. [Execution] How do I handle a silent interviewer who gives zero feedback?</summary>

- **Concise Answer:** Use explicit "micro-checkpoints" every 5–7 minutes: summarize what you just decided, state the next step, and ask *"Does that direction work for you?"*
- **Go Deeper:** Silent interviewers are often taking notes or intentionally testing whether you can drive the meeting autonomously. Keep narrating your *why*, not just your *what*.
- **Common Trap:** Falling silent yourself while drawing boxes for 4 minutes straight.
</details>

---

**Navigation:** [Prev: 00 Evaluation](./00-how-system-design-interviews-are-evaluated.md) | [Module Index](./README.md) | [Next: 02 Requirements Clarification](./02-requirements-clarification-checklist.md)
