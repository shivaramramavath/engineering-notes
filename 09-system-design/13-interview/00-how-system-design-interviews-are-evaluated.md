# How System Design Interviews Are Evaluated

> System design interviews are not quizzes on memorizing Netflix's architecture—they are structured simulations of how you make ambiguous engineering decisions under time pressure.

| Metadata | Value |
| :--- | :--- |
| **Category** | Interview Preparation |
| **Level** | All Levels (Mid / Senior / Staff) |
| **Prerequisites** | [`00-foundations`](../00-foundations/README.md) |
| **Time to Read** | 15–20 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [What Interviewers Actually Score](#1-what-interviewers-actually-score)
2. [The 5-Axis Evaluation Rubric](#2-the-5-axis-evaluation-rubric)
3. [Level Calibration: Mid vs Senior vs Staff](#3-level-calibration-mid-vs-senior-vs-staff)
4. [How Interviewers Probe](#4-how-interviewers-probe)
5. [Interview Questions](#5-interview-questions)

---

## 1. What Interviewers Actually Score

An interviewer leaves a 45-minute session with one core question to answer in their feedback packet:

> *"If we put this candidate in a room with two teammates to design a new production service tomorrow, would they drive toward a sound, operable architecture—or would they over-complicate, miss bottlenecks, or stall on ambiguity?"*

Because there is no single "correct" architecture, interviewers score **signal density**:
- **Justification over buzzwords:** Saying "use Kafka and Redis" scores zero. Saying "put Kafka between ingestion and indexing so search indexing spikes don't backpressure checkout writes, accepting 1–2s eventual consistency" scores high.
- **Bottleneck-first thinking:** Identifying the single resource that saturates first (connections, IOPS, lock contention, egress bandwidth, hot partition) rather than drawing 15 microservices.
- **Failure & spike awareness:** Explaining what breaks at **10x** and **100x** load, and how the system degrades gracefully instead of collapsing.

---

## 2. The 5-Axis Evaluation Rubric

Most major tech companies evaluate candidates along five weighted dimensions:

| Axis | Weight (Typical) | Strong Signal | Weak Signal |
| :--- | :--- | :--- | :--- |
| **1. Problem Exploration & Scoping** | 15–20% | Asks targeted questions; defines SLOs (latency, availability, consistency); derives QPS/storage from first principles | Jumps straight to boxes; accepts vague requirements; calculates numbers and never uses them |
| **2. High-Level Architecture** | 20–25% | Clean separation of read/write/control planes; end-to-end request flow; appropriate storage & APIs | Missing data model; disconnected boxes; no clear path for how data moves |
| **3. Deep Dives & Technical Depth** | 25–30% | Drills into the hardest 1–2 components (e.g., sharding key, fan-out, locking, consensus, backpressure) | Stays at 30,000 feet; hand-waves hard problems ("the DB handles it") |
| **4. Reliability, Scaling & Spikes** | 15–20% | Plans for 10x/100x spikes, hot keys, thundering herds, retries, timeouts, and observability | Single points of failure; assumes uniform traffic and infinite downstream capacity |
| **5. Trade-Offs & Communication** | 15–20% | Articulates alternatives + why they were rejected; adapts when constraints change; drives the session | Defensive when challenged; monolithic monologue; requires constant prompting |

---

## 3. Level Calibration: Mid vs Senior vs Staff

The **same prompt** (e.g., "Design a Notification System") is graded on a sliding bar depending on target level:

| Dimension | Mid-Level (L4 / E4) | Senior (L5 / E5) | Staff+ (L6 / E6+) |
| :--- | :--- | :--- | :--- |
| **Autonomy** | Needs gentle nudges to cover bottlenecks | Drives the 45-min agenda independently | Sets the agenda, anticipates follow-ups before asked |
| **Scope** | Builds a working single-region design | Designs for multi-AZ, scale, and failure modes | Balances org constraints, cost, migration, and multi-region |
| **Trade-Offs** | Knows standard patterns (cache, queue, SQL vs NoSQL) | Quantifies trade-offs (latency vs consistency, cost vs freshness) | Reasons about tail latency (p99), blast radius, and operational complexity |
| **Spikes (10x–100x)** | Mentions autoscaling and caching | Adds rate limiting, jitter, circuit breakers, and dead-letter queues | Designs prioritized load shedding, cell-based isolation, and graceful degradation |

---

## 4. How Interviewers Probe

Interviewers use predictable probes to test whether your knowledge is surface-level or deep:

1. **The Constraint Shift:** *"What if reads jump 100x in 30 seconds?"* -> Tests caching, singleflight, load shedding, and edge absorption.
2. **The Failure Injection:** *"Your Redis cluster just lost 20% of its nodes—what happens?"* -> Tests consistent hashing rebalance, DB connection pool protection, and degraded modes.
3. **The Consistency Push:** *"A user updates their profile and immediately refreshes, seeing stale data. Acceptable?"* -> Tests read-your-own-writes, session stickiness, or cache invalidation.
4. **The Cost/Simplicity Check:** *"Do you really need Kafka here for 50 QPS?"* -> Tests whether you over-engineer by habit.

---

## 5. Interview Questions

<details>
<summary>1. [Core] Should I wait for the interviewer to ask about scaling and failures, or bring them up myself?</summary>

- **Concise Answer:** Bring them up proactively once the happy-path architecture is drawn (around minute 20–25).
- **Go Deeper:** At Senior+, waiting to be asked about SPOFs, hot keys, or retry storms caps your score. State: *"Now that the happy path works at 1x, let's look at what breaks at 10x–100x and if a dependency fails."*
- **Common Trap:** Spending 15 minutes on edge-case failures before you have drawn a working end-to-end flow.
</details>

<details>
<summary>2. [Core] What if I realize at minute 25 that my initial database or sharding choice was wrong?</summary>

- **Concise Answer:** Pivot openly and explain *why* the new constraint invalidates your first choice.
- **Go Deeper:** Interviewers reward engineering adaptability far more than stubbornly defending a flawed choice. Say: *"Given the new requirement for range queries on timestamps, hash-sharding by `user_id` alone will scatter reads; let's switch to a composite key `(user_id, created_at)`."*
- **Common Trap:** Silently erasing boxes or pretending you meant something else.
</details>

<details>
<summary>3. [Staff] How do I demonstrate Staff-level judgment without over-engineering the whiteboard?</summary>

- **Concise Answer:** Start simple, explicitly state *when* you would evolve to the complex architecture (the trigger threshold), and call out operational cost.
- **Go Deeper:** Example: *"At 1k QPS, a single primary PostgreSQL instance with a read replica is plenty and keeps ops simple. We only introduce Vitess/sharding when write IOPS or table size crosses ~2 TB or ~10k write QPS."*
- **Common Trap:** Drawing multi-region active-active Kafka+Flink+Spanner for an internal tool with 500 users.
</details>

---

**Navigation:** [Prev: Low-Level Design](../12-low-level-design/README.md) | [Module Index](./README.md) | [Next: 01 The 45-Minute Framework](./01-the-45-minute-framework.md)
