# Functional vs Non-Functional Requirements

> Functional requirements define what a system does; non-functional requirements (latency, availability, durability, consistency, throughput) are what actually dictate the distributed architecture.

| Metadata | Value |
| :--- | :--- |
| **Category** | Foundations |
| **Level** | Beginner |
| **Prerequisites** | [The Answering Framework](./01-the-answering-framework.md) |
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

- **Functional Requirements (FRs):** Concrete behaviors, features, and business rules the system must perform for users (e.g., *"A user can shorten a URL, optionally set an expiration TTL, and be redirected via HTTP 302"*).
- **Non-Functional Requirements (NFRs):** Measurable operational qualities and constraints under which the system must operate:
  - **Latency** (`p50`, `p95`, `p99` response times)
  - **Availability** (uptime SLAs: `99.9%` vs `99.99%`)
  - **Throughput** (QPS / MBps at average and 10x–100x peak)
  - **Durability** (zero data loss vs acceptable loss window, RPO/RTO)
  - **Consistency** (linearizable/ACID vs eventual/causal)
  - **Security, Compliance & Cost** (encryption, GDPR/PII residency, budget)
- **Why Separating Them Matters:** Two systems with identical FRs (e.g., a 50-user internal URL shortener vs a global 100k QPS URL shortener) have completely different architectures solely because of their NFRs.

---

## 2. Intuition & Mental Model

Think of designing a **bridge**:
- **Functional Requirement:** "Cars and trucks must cross from Bank A to Bank B."
- **Non-Functional Requirements:** "Must carry 100,000 vehicles/day, withstand a 100-year earthquake, require < 2 hours/year of maintenance closure, and cost under $50M."

You can build a wooden plank to satisfy the FR—only the **NFRs** force you to engineer steel suspension cables, seismic dampers, and redundant lanes.

---

## 3. How It Works Inside

Every major NFR directly maps to specific architectural mechanisms:

```mermaid
flowchart LR
    N1[Low Latency p99] --> M1[CDN / Edge Cache / In-Memory Redis]
    N2[High Availability 99.99%] --> M2[Multi-AZ / Redundancy / Failover]
    N3[Strong Consistency] --> M3[ACID DB / Raft / Spanner]
    N4[High Write Throughput] --> M4[Sharding / LSM-Tree / Async Queue]
```

*Legend:* NFRs (left) directly force concrete architectural choices (right).

- **SLI -> SLO -> SLA:**
  - **SLI (Indicator):** The measured metric (e.g., `% of HTTP requests returning < 200 ms`).
  - **SLO (Objective):** Internal target (e.g., `99.95%` of requests < 200 ms over 30 days).
  - **SLA (Agreement):** External contract with consequences (e.g., `99.9%` uptime or customer credits). Always set **SLO stricter than SLA** so you get paged before breaching contracts.

---

## 4. Worked Math / Estimation / Simulation

### A. Availability "Nines" & Downtime Budget
Using a 365.25-day year (`525,960` minutes/year, verified in Python):

| Availability SLA | Allowed Downtime / Year | Allowed Downtime / Month | Typical Architecture Required |
| :---: | :---: | :---: | :--- |
| **99%** ("two nines") | `5,259.60 min` (~3.65 days) | `438.30 min` (~7.3 hrs) | Single-AZ, manual recovery |
| **99.9%** ("three nines") | `525.96 min` (~8.77 hrs) | `43.83 min` | Multi-AZ, automated health checks |
| **99.95%** | `262.98 min` (~4.38 hrs) | `21.91 min` | Multi-AZ + automated DB failover |
| **99.99%** ("four nines") | `52.60 min` | `4.38 min` | Active-active Multi-AZ + graceful degradation |
| **99.999%** ("five nines") | `5.26 min` | `0.44 min` (~26 sec) | Multi-region active-active + zero-downtime deploys |

### B. Serial vs Parallel Component Availability
*(Verified in `E:\Learning\SD-scratch\sim_results.json`)*
- **Serial dependencies multiply (availability drops):** If Service A (`99.9%`) synchronously calls Service B (`99.9%`), combined availability is:
  $$A_{\text{serial}} = 0.999 \times 0.999 = 0.998001 \text{ (99.80\%)}$$
  Adding 5 serial microservices at `99.9%` each drops overall availability to `0.999^5 = 99.50%`!
- **Parallel redundancy multiplies failure probabilities (availability rises):** If two independent replicas each have `99.9%` availability (`0.001` failure probability):
  $$A_{\text{parallel}} = 1 - (1 - 0.999)^2 = 1 - 0.000001 = 0.999999 \text{ (99.9999\%)}$$

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)

- **1x (Baseline):** Latency NFRs are easy to hit because queues are empty; a single-AZ DB easily meets `99.9%` if traffic is light.
- **10x:** **Tail latency (`p99`) diverges from `p50`**. Cache misses, GC pauses, and DB lock contention push `p99` 5x–20x higher even if `p50` looks healthy. Error budgets burn 10x faster during incidents because 10x more requests fail per minute.
- **100x:** Strict NFRs become mutually exclusive on a single path—you must **degrade non-critical FRs** (e.g., disable personalized recommendations, serve cached/stale feeds) to preserve core NFRs (checkout/login availability and `p99` latency).

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Error Budget Exhaustion** | 10-minute spike burns entire monthly `99.99%` budget | A 100x traffic spike with 10% errors = 10x normal error volume/min | Priority load shedding; isolate critical vs non-critical paths |
| **Serial Dependency Cascade** | One slow downstream service drops overall SLA to `0%` | Synchronous fan-out across 5+ services without timeouts | Aggressive timeouts, circuit breakers, async queues, cached fallbacks |
| **Unbounded Consistency Cost** | Write latency spikes 10x during cross-AZ/region congestion | Requiring synchronous quorum across distant regions | Relax non-critical reads to eventual consistency; keep strong consistency local |
| **SLA/SLO Mismatch** | Customer SLA breached before on-call is alerted | Alerting threshold set equal to external SLA | Set internal SLO tighter (e.g., `99.95%` SLO for `99.9%` SLA) |

---

## 7. Trade-Offs & Alternatives

| NFR Priority | Architectural Gain | What You Sacrifice | Example |
| :--- | :--- | :--- | :--- |
| **Strong Consistency (CP)** | Zero stale reads, linearizable correctness | Higher write latency, reduced availability during partitions | Banking ledger, inventory seat reservation |
| **High Availability (AP)** | Always accepts reads/writes during partitions | Stale reads, conflict resolution complexity | Social feed, shopping cart, DNS |
| **Ultra-Low Latency (`< 10 ms`)** | Instant UX via edge caches & in-memory stores | Higher RAM/CDN cost, cache invalidation complexity | Ad bidding, autocomplete, URL redirect |
| **Low Cost** | Minimal infrastructure spend | Higher latency, lower redundancy, manual recovery | Internal batch analytics, dev/staging |

---

## 8. When to Use (and When NOT to Use)

- **Always quantify NFRs in the first 4 minutes** of any design: ask for DAU, read:write ratio, latency target, consistency requirement, and availability target.
- **Do NOT chase "five nines" (`99.999%`) blindly:** Going from `99.9%` to `99.999%` often multiplies infrastructure cost and operational complexity by 5x–10x. Match the SLA to the business impact of downtime.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] What is the difference between an SLI, an SLO, and an SLA?</summary>

- **Concise Answer:** An **SLI** is the measured metric (e.g., latency); an **SLO** is the internal reliability target; an **SLA** is the external legal/business contract with penalties.
- **Go Deeper:** The gap between SLO and SLA is your operational safety margin—giving engineers time to respond and deploy fixes before owing customer credits.
- **Common Trap:** Using "SLA" to mean any internal performance metric.
</details>

<details>
<summary>2. [Basic] Give an example of a system where strong consistency is mandatory vs where eventual consistency is preferred.</summary>

- **Concise Answer:** Mandatory: bank account balance transfers or airline seat booking (double-spend/double-booking is unacceptable). Preferred: social media like counts or view counters.
- **Go Deeper:** Even in e-commerce, product catalog descriptions can be eventually consistent, while checkout inventory deduction must be strongly consistent.
- **Common Trap:** Claiming an entire application must be "100% strongly consistent" rather than scoping consistency per entity/operation.
</details>

<details>
<summary>3. [Intermediate] Why does a system with 5 serial microservices at 99.9% each fail to meet a 99.9% SLA?</summary>

- **Concise Answer:** Serial availability multiplies: `0.999^5 = 99.50%`, which allows ~3.6 hours/month of downtime—nearly 5x worse than `99.9%` (43.8 min/month).
- **Go Deeper:** To hit `99.9%` end-to-end across 5 serial hops, each service needs ~`99.98%` availability, or you must decouple them asynchronously / add fallbacks.
- **Common Trap:** Assuming overall system availability equals the lowest individual service's availability.
</details>

<details>
<summary>4. [Intermediate] Why are p95 and p99 latency much more important than average (mean) latency?</summary>

- **Concise Answer:** Averages hide tail outliers; at scale, 1% of 100,000 QPS means 1,000 users every second are experiencing terrible latency—and those users are often your power users with the largest data sets.
- **Go Deeper:** In fan-out architectures (1 request triggers 20 parallel sub-calls), the parent request waits for the *slowest* child, turning a `p99` child delay into a `~18%` chance of parent slowness (`1 - 0.99^20 = 18.2%`).
- **Common Trap:** Designing capacity around mean response time.
</details>

<details>
<summary>5. [Advanced] How does an error budget govern feature velocity vs reliability?</summary>

- **Concise Answer:** If your SLO is `99.9%` over 30 days, your error budget is `0.1%` (~43.8 min). As long as budget remains, teams ship features freely; if a spike or bad deploy burns the budget, feature launches freeze and engineering focuses on reliability.
- **Go Deeper:** Error budgets align product and SRE incentives—eliminating both reckless deployments and zero-risk stagnation.
- **Common Trap:** Treating `100%` reliability as the goal (which leaves zero room for change or maintenance).
</details>

---

## 10. Further Reading
- [Google SRE Book — Service Level Objectives (Ch. 4)](https://sre.google/sre-book/service-level-objectives/)
- [CS System Design Fundamentals — Reliability & Observability](../../07-cs-fundamentals/system-design-fundamentals/09-reliability-and-observability.md)

---

**Navigation:** [Prev: The Answering Framework](./01-the-answering-framework.md) | [Module Index](./README.md) | [Next: Back-of-the-Envelope Estimation](./03-back-of-the-envelope-estimation.md)
