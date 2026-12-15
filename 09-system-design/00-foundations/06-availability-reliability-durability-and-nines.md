# Availability, Reliability, Durability, and Nines

> Quantifying uptime vs data survival, serial vs parallel dependency math, and why correlated failures break naive "five nines" promises.

| Metadata | Value |
| :--- | :--- |
| **Category** | Foundations |
| **Level** | Beginner |
| **Prerequisites** | [Latency, Throughput, Bandwidth, and Little's Law](./05-latency-throughput-bandwidth-and-littles-law.md) |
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
- **Availability:** The percentage of time (or requests) a system is operational and serving valid responses:
  $$A = \frac{\text{MTTF}}{\text{MTTF} + \text{MTTR}} \quad \text{or} \quad \frac{\text{Good Requests}}{\text{Total Valid Requests}}$$
  where **MTTF** is Mean Time To Failure and **MTTR** is Mean Time To Recovery.
- **Reliability:** The probability that a system performs its intended function *correctly* without failure over a specified interval. A system can be **available** (returning HTTP 200) yet **unreliable** (returning corrupted data or wrong balances).
- **Durability:** The probability that stored data is **not permanently lost or corrupted** over a period (typically 1 year). Object stores like Amazon S3 target **11 nines** (`99.999999999%`) durability while offering **4 nines** (`99.99%`) availability.

---

## 2. Intuition & Mental Model
Think of a **bank vault vs bank teller**:
- **Availability:** Is the teller window open when you walk in? If the power is out for 50 minutes a year, the bank is `99.99%` available.
- **Durability:** Is your gold still inside the vault when power comes back? Even if the teller window is closed (`unavailable`), your money is not gone (`durable`).
- **Reliability:** Does the teller hand you the exact right amount of money without miscounting?

> **Core Invariant:** Adding **serial** dependencies *reduces* availability; adding **parallel** redundant replicas *increases* availability—**only** if their failure modes are independent.

---

## 3. How It Works Inside
```mermaid
flowchart LR
    subgraph Serial["Serial (AND): Both must work"]
        S1[API 99.9%] --> S2[DB 99.9%]
    end
    subgraph Parallel["Parallel (OR): Either works"]
        LB[Router] --> P1[AZ-1 99.9%]
        LB --> P2[AZ-2 99.9%]
    end
```
*Legend: Serial chains multiply availabilities ($A_1 \times A_2$). Parallel redundancy multiplies unavailabilities ($1 - (1-A_1)(1-A_2)$).*

### The Nines Table (365.25-day year = 525,960 minutes)
Verified against `E:\Learning\SD-scratch\sim_results.json`:

| Availability | Downtime / Year | Downtime / 30-Day Month | Typical Architecture Tier |
| :--- | :--- | :--- | :--- |
| **99%** (2 nines) | `5,259.6 min` (~87.7 hr) | `432.0 min` (7.2 hr) | Single-instance app, manual recovery |
| **99.9%** (3 nines) | `525.96 min` (~8.8 hr) | `43.2 min` | Multi-instance single-AZ, automated health checks |
| **99.95%** (3.5 nines) | `262.98 min` (~4.4 hr) | `21.6 min` | Multi-AZ active-passive DB, fast failover |
| **99.99%** (4 nines) | `52.6 min` | `4.32 min` | Multi-AZ active-active, zero-downtime deploys |
| **99.999%** (5 nines) | `5.26 min` | `25.9 sec` | Multi-region active-active, automated chaos-tested failover |

---

## 4. Worked Math / Estimation / Simulation

### Serial vs Parallel Availability Math
From `E:\Learning\SD-scratch\sim_results.json`:
1. **Serial Composition (2 components, each `99.9%`):**
   $$A_{\text{serial}} = 0.999 \times 0.999 = 0.998001 \quad (99.8001\%)$$
   Two three-nines services in series drop below three nines (`~17.5 hours` downtime/year). With **5** serial `99.9%` services: $0.999^5 = 0.99501$ (`99.5%`, `~43.8 hours/year`).
2. **Parallel Redundancy (2 independent replicas, each `99.9%`):**
   $$A_{\text{parallel}} = 1 - (1 - 0.999)^2 = 1 - 0.001^2 = 0.999999 \quad (99.9999\%)$$
   In theory, two `99.9%` replicas yield **six nines** (`~31.6 seconds/year`).

### Why Parallel Math Fails in Practice (Correlated Failures)
In reality, two replicas share:
- Bad config pushes / schema migrations (takes out 100% of replicas simultaneously).
- Shared control planes, DNS, or BGP routes.
- **Retry storms** during partial degradation.

If a shared bug has `0.05%` probability per year, effective availability is capped at `99.95%` regardless of how many parallel replicas you deploy.

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)
- **1x (Normal):** Redundant instances handle rolling deploys and single-node crashes seamlessly; MTTR is seconds.
- **10x (Peak / Viral):**
  - Loss of **one** AZ in a 2-AZ active-active cluster shifts 100% of traffic onto the remaining AZ (now at 20x local load). If the remaining AZ wasn't provisioned with **N+1 / 50% headroom**, it cascades and fails—turning a 50% capacity loss into 0% availability.
- **100x (Flash Crowd / Regional Event):**
  - Failover itself becomes dangerous: draining connections or cold-starting caches in a backup region under 100x load triggers thundering herds.
  - High-availability architectures at 100x rely on **cell-based architectures** (blast-radius isolation per shard/cell) and **static stability** (no control-plane calls needed to keep serving data-plane traffic).

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Non-redundant failover** | Remaining AZ crashes 30s after first AZ fails | Cluster ran at 75% utilization; failover pushed survivor to 150% | Provision with $N+1$ / multi-AZ headroom; shed non-critical load |
| **Correlated bad deploy** | All regions/AZs return `500` simultaneously | Global config/code rollout without canarying | Canary deployments, staged regional rollouts, automated rollback |
| **Gray failure** | Health checks pass (`200`), users see timeouts | Health check only tests `/ping`, not DB/disk/dependency | Deep health checks (with circuit-breaker hysteresis), client-side outlier detection |
| **Availability vs Durability trap** | Data silently lost after failover | Async replication (`RPO > 0`) promoted stale replica on crash | Synchronous quorum writes (`Raft`/`Paxos`) for zero-RPO data |

---

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **Single-AZ + Backups** | Lowest cost, simplest ops | Minutes–hours MTTR (`~99.5–99.9%`) | Internal tools, dev/staging, batch jobs |
| **Multi-AZ Active-Active** | Survives AZ loss in seconds (`99.99%`) | `+2 ms` sync replication latency, 2x compute | Production customer-facing APIs & transactional DBs |
| **Multi-Region Active-Active** | Survives regional outage (`99.999%`) | Complex conflict resolution, high cost, WAN latency | Global auth, payments, edge routing |
| **Cell-Based Architecture** | Caps blast radius to 1 cell (e.g., 5% of users) | Operational complexity, cross-cell routing layer | Massive scale systems (100x) targeting 4–5 nines |

---

## 8. When to Use (and When NOT to Use)
- **Target 99.99%–99.999% when:**
  - Downtime directly costs revenue, safety, or core trust (payments, auth, emergency/healthcare, cloud control planes).
- **Do NOT pay for 99.999% when:**
  - A `99.9%` (`~43 min/month`) target satisfies users. Each extra nine roughly **doubles to quadruples** infrastructure and operational complexity. Also remember: if your users' ISP/mobile network is `99.5%` available, chasing `99.999%` on a non-critical app yields diminishing returns.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] How can Amazon S3 be 99.999999999% (11 nines) durable but only 99.99% (4 nines) available?</summary>

- **Concise Answer:** Durability means your bytes are not permanently destroyed (stored redundantly across multiple facilities/AZs with checksums and background repair). Availability means you can read/write them *right now*. A network partition or API outage can make S3 briefly unavailable without losing a single byte.
- **Go Deeper:** Erasure coding (e.g., Reed-Solomon) achieves high durability with lower storage overhead than 3x full replication.
- **Common Trap:** Using "11 nines" as an availability SLA.
</details>

<details>
<summary>2. [Intermediate] Your service calls 4 downstream microservices sequentially, each with 99.9% availability. What is your maximum theoretical availability?</summary>

- **Concise Answer:** $0.999^4 \approx 0.9960$ (`99.6%`), which is ~35 hours of downtime per year—even if your own code has zero bugs.
- **Go Deeper:** To hit `99.99%`, you must remove hard synchronous dependencies on the critical path (cache results, use fallbacks/graceful degradation, or move writes to async queues).
- **Common Trap:** Averaging component availabilities instead of multiplying them.
</details>

<details>
<summary>3. [Intermediate] Why does reducing MTTR often improve availability faster than trying to increase MTTF?</summary>

- **Concise Answer:** $A = \text{MTTF} / (\text{MTTF} + \text{MTTR})$. Preventing *all* failures (infinite MTTF) is impossible in complex distributed systems, whereas cutting MTTR from 1 hour to 1 minute via automated rollback/failover gives an immediate **60x** reduction in downtime.
- **Go Deeper:** Canary deploys, feature flags, and automated health-check failover are pure MTTR reducers.
- **Common Trap:** Focusing 100% on pre-prod testing while ignoring fast rollback and observability.
</details>

<details>
<summary>4. [Advanced] What is "static stability" in high-availability design?</summary>

- **Concise Answer:** A system is statically stable if it continues operating during a dependency/control-plane outage without needing to make new control-plane calls (e.g., pre-provisioning capacity rather than relying on autoscaling during an AZ failure).
- **Go Deeper:** During a major AWS AZ failure, the EC2/autoscaling control plane itself may be throttled by thousands of customers scaling up simultaneously. Pre-provisioned $N+1$ capacity avoids that dependency.
- **Common Trap:** Assuming Kubernetes HPA/cluster autoscaler will save you during an AZ loss.
</details>

<details>
<summary>5. [Advanced] Two databases are in active-passive replication across AZs. How do you avoid split-brain during a network partition?</summary>

- **Concise Answer:** Never let two nodes promote themselves using only a 2-node heartbeat. Use a **3+ node consensus quorum** (Raft/Paxos) or an external witness/fencing mechanism (STONITH / epoch fencing tokens) so at most one primary can hold a lease.
- **Go Deeper:** Even with fencing, clients with stale connections might write to the old primary unless the storage layer checks fencing epochs.
- **Common Trap:** Building a 2-node active-passive cluster with automatic failover and no witness/quorum.
</details>

---

## 10. Further Reading
- [Google SRE Book — Embracing Risk & Reliability](https://sre.google/sre-book/embracing-risk/)
- [AWS Builders' Library — Static Stability Using Availability Zones](https://aws.amazon.com/builders-library/static-stability-using-availability-zones/)

---

**Navigation:** [Prev: Latency, Throughput, Bandwidth & Little's Law](./05-latency-throughput-bandwidth-and-littles-law.md) | [Module Index](./README.md) | [Next: SLO, SLI, SLA, and Error Budgets](./07-slo-sli-sla-and-error-budgets.md)
