# Requirements Clarification Checklist

> Five minutes of sharp scoping prevents thirty minutes of designing the wrong system.

| Metadata | Value |
| :--- | :--- |
| **Category** | Interview Execution |
| **Level** | All Levels |
| **Prerequisites** | [`01-the-45-minute-framework`](./01-the-45-minute-framework.md) |
| **Time to Read** | 15 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [Why Scoping Matters](#1-why-scoping-matters)
2. [The 10-Question Clarification Checklist](#2-the-10-question-clarification-checklist)
3. [Domain-Specific Probes](#3-domain-specific-probes)
4. [Translating Answers into Architectural Choices](#4-translating-answers-into-architectural-choices)
5. [Interview Questions](#5-interview-questions)

---

## 1. Why Scoping Matters

Prompts like *"Design Twitter"*, *"Design a Rate Limiter"*, or *"Design a Payment System"* are intentionally underspecified. Two candidates given the same prompt might build completely different systems if one assumes global multi-region strong consistency and the other assumes single-region eventual consistency.

**Rule of thumb:** Never ask a question unless the answer changes your architecture.
- Bad question: *"What color is the UI?"* / *"Do users have profile pictures?"* (unless media upload is core).
- Good question: *"Do we need strict FIFO ordering per conversation, or is causal/approximate timestamp ordering sufficient?"*

---

## 2. The 10-Question Clarification Checklist

Pick the **4–6 most relevant** questions for the prompt—never interrogate the interviewer with all 10 mechanically:

| # | Question | Why It Changes Architecture |
| :--- | :--- | :--- |
| **1** | **Who are the users & what are the top 2–3 core flows?** | Bounds scope (e.g., tweet + timeline vs DMs + spaces + ads) |
| **2** | **What is the scale (DAU, concurrent users, read:write ratio)?** | Determines single-node vs sharded, cache tier, and CDN need |
| **3** | **What is the peak-to-average ratio and spike profile?** | 3x diurnal curve vs 100x flash crowd (ticket drop, live event) |
| **4** | **What are the latency SLOs (p50 / p99)?** | Sub-50ms p99 requires edge/in-memory cache; 500ms allows DB/fan-out |
| **5** | **What consistency model is required?** | Strong/linearizable (payments, inventory) vs eventual (feeds, counters) |
| **6** | **What is the durability / data-loss tolerance?** | Zero data loss (WAL + sync replication) vs best-effort (metrics/logs) |
| **7** | **Is this single-region or global multi-region?** | Drives geo-DNS, CDN, cross-region replication, and active-active conflicts |
| **8** | **What is the payload type & size?** | 200B JSON vs 4K video segments vs 10MB images (object store + CDN) |
| **9** | **What are the retention / compliance requirements?** | TTL/compaction, GDPR deletion, audit immutability |
| **10** | **Are there multi-tenancy or abuse/anti-bot concerns?** | Per-tenant rate limits, noisy-neighbor isolation, WAF/bot mitigation |

---

## 3. Domain-Specific Probes

| Problem Archetype | Must-Ask Questions |
| :--- | :--- |
| **Read-Heavy (URL Shortener, Feed)** | Custom aliases? Link expiration? Celebrity follower skew (10M+ followers)? |
| **Real-Time / Messaging (Chat, Live)** | 1:1 vs group size limit (500 vs 1M)? Online presence? Offline message history? |
| **Transactional (Payments, Booking)** | Idempotency keys? Double-spend/double-booking tolerance (zero)? Refund/chargeback flows? |
| **Infrastructure (Rate Limiter, Queue)** | Hard vs soft limit? Fail-open vs fail-closed if Redis is down? Exact vs approximate counting? |
| **Search / Analytics** | Freshness SLA (1s vs 1hr)? Exact counts vs HyperLogLog (~1% error)? |

---

## 4. Translating Answers into Architectural Choices

Always close Phase 1 by **connecting requirements to design implications** out loud:

- *"Since reads outnumber writes 100:1 and p99 redirect latency must be < 50ms, our architecture will optimize for edge/in-memory caching on the read path."*
- *"Because double-charging is unacceptable, we need idempotency keys and ACID transactions or conditional writes on the ledger, even if it costs extra p99 latency."*
- *"Because a live event can spike 50x at kickoff, we must decouple chat ingestion from fan-out and support graceful degradation (sampling/slow-mode)."*

---

## 5. Interview Questions

<details>
<summary>1. [Core] What if the interviewer says "You tell me—what do you think the scale/SLOs should be?"</summary>

- **Concise Answer:** Propose concrete, realistic numbers immediately and ask for confirmation: *"Let's target 50M DAU, 100:1 read:write, and < 100ms p99 read latency. Does that sound like a good baseline?"*
- **Go Deeper:** Interviewers often say "you decide" to test whether you can anchor an ambiguous problem without freezing.
- **Common Trap:** Hesitating or asking "Are you sure? Could it be 100M?"
</details>

<details>
<summary>2. [Senior] How do I avoid forgetting non-functional requirements (NFRs)?</summary>

- **Concise Answer:** Memorize the 5-letter mnemonic **S-C-L-D-C**: **S**cale, **C**onsistency, **L**atency, **D**urability/Availability, **C**ost/Compliance.
- **Go Deeper:** Spending 60 seconds checking off S-C-L-D-C ensures you never miss a critical constraint like GDPR deletion or p99 latency.
- **Common Trap:** Listing only "high availability, high scalability, low latency" as generic buzzwords without numbers.
</details>

---

**Navigation:** [Prev: 01 The 45-Minute Framework](./01-the-45-minute-framework.md) | [Module Index](./README.md) | [Next: 03 Estimation Drills](./03-back-of-the-envelope-estimation-drills.md)
