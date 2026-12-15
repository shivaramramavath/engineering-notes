# Cost of Handling Peaks (System Design Pattern)

> Provisioning 100x peak capacity 24/7 is financially ruinous, while pure reactive autoscaling is too slow for sudden flash crowds; the highest-ROI architecture pairs modest baseline headroom with edge caching, async queues, and prioritized load shedding.

| Metadata | Value |
| :--- | :--- |
| **Category** | Scalability / Unexpected Traffic |
| **Level** | Intermediate–Advanced |
| **Prerequisites** | [Module Index](./README.md), [Incident Response and Postmortems](./20-incident-response-and-postmortems.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [The Problem](#1-the-problem)
2. [Forces & Constraints](#2-forces--constraints)
3. [The Pattern & Diagram](#3-the-pattern--diagram)
4. [Step-by-Step Flow](#4-step-by-step-flow)
5. [Worked Simulation / Numbers & Behaviour Under Traffic Spikes](#5-worked-simulation--numbers--behaviour-under-traffic-spikes)
6. [Where It Breaks](#6-where-it-breaks)
7. [Variants & Combining with Other Patterns](#7-variants--combining-with-other-patterns)
8. [Real-World Examples (DOCUMENTED / INFERRED)](#8-real-world-examples-documented--inferred)
9. [Interview Questions](#9-interview-questions)
10. [Further Reading](#10-further-reading)

---

## 1. The Problem

Traffic in real-world applications is heavily skewed: **97% of the month** runs near `1x` baseline, **~2.5%** runs at `10x`, and **< 0.5%** (a viral mention, flash sale, or live event) spikes to **100x**. Designing for peaks creates a brutal economic dilemma:
- **Static 100x Overprovisioning:** Paying for `100x` compute, database IOPS, and idle licenses 24/7 destroys unit economics (`~98%` wasted spend).
- **Pure Reactive Autoscaling:** Spinning up `2,000` instances when a `100x` spike hits in `10 seconds` fails because VM/container boot + warm-up takes `2–5 minutes`, and cloud providers may hit regional capacity limits.
- **Unbounded Egress & Third-Party API Bills:** Even if compute autoscales, serving `100x` uncached media or calling paid external APIs (SMS, LLM tokens, maps) can generate a surprise six-figure bill in one weekend.

---

## 2. Forces & Constraints

| Force | Tension |
| :--- | :--- |
| **Capex/Opex vs. Warmth** | Reserved/Savings-Plan baseline instances cost `40–60%` less than on-demand, but cannot scale down; on-demand/spot bursts cost more per hour (or risk preemption) but only run during peaks. |
| **Scaling Speed vs. Idle Headroom** | Keeping `30–50%` headroom absorbs `1.5x` micro-bursts instantly while autoscalers spin up, whereas `95%` utilization leaves zero reaction time. |
| **Revenue Preservation vs. Shedding Cost** | Paying `$50,000` for extra burst capacity during a 2-hour Black Friday peak makes sense if it generates `$500,000` in checkout revenue—but makes zero sense for free/bot traffic. |
| **Stateful DB Cost vs. Edge/Queue Cost** | Scaling a relational DB `100x` is slow and astronomically expensive; absorbing `90%` of the spike at a CDN/Redis/Kafka tier costs a fraction as much. |

---

## 3. The Pattern & Diagram

Cost-optimal peak handling matches **each traffic tier to the cheapest layer that can absorb it**:

```mermaid
flowchart LR
    Traffic["Traffic: 1x (700h) | 10x (18h) | 100x (2h)"] --> Edge["1. CDN & WAF (Absorbs 80-90% Reads + Bots)"]
    Edge --> Shed["2. Priority Load Shedder (Drops Low-Value Work)"]
    Shed --> Elastic["3. Baseline Reserved (30 inst) + Elastic Burst (Spot/On-Demand)"]
    Elastic --> Queue["4. Async Queue (Smooths Write Peaks for 1x-2x DB)"]
```

**Legend:** Instead of scaling expensive stateful databases `100x`, the CDN absorbs read spikes, the shedder drops low-ROI requests, elastic compute handles remaining burst, and queues flatten write spikes.

---

## 4. Step-by-Step Flow

1. **Profile Traffic & Business Value:** Measure monthly hours spent at `1x`, `10x`, and `100x`, and rank endpoints by revenue/criticality (e.g., `/checkout` = P0, `/recommendations` = P2, `/analytics` = P3).
2. **Commit Baseline + Headroom:** Purchase Reserved Instances / Savings Plans for `1x` baseline plus `50%` headroom (`30` instances instead of `20`), absorbing sudden `1.5x`–`2x` bursts with zero cold-start delay.
3. **Offload Reads to Edge/Cache:** Serve `80–90%` of `10x/100x` read spikes from CDN/Redis (`$0.01–$0.08/GB` or cheap memory) rather than scaling application servers and databases `100x`.
4. **Smooth Writes via Queues:** Buffer bursty writes in Kafka/SQS so the database only scales `2x` instead of `100x`.
5. **Shed Low-ROI Load at 10x–100x:** When origin utilization crosses `75%`, shed P2/P3 features and block bots at the edge—preserving `100%` of capacity for P0 revenue-generating traffic.

---

## 5. Worked Simulation / Numbers & Behaviour Under Traffic Spikes

*(Simulation, illustrative — verified via Python model in `E:\Learning\SD-scratch\sim_part3.py`)*

**Baseline Assumptions (720-hour month, `$0.20/hr` per compute instance, `20` instances = `10,000 RPS`):**
- **700 hours** at `1x` (`10,000 RPS` → `20` instances needed)
- **18 hours** at `10x` (`100,000 RPS` → `200` instances needed)
- **2 hours** at `100x` (`1,000,000 RPS` → `2,000` instances needed)

| Strategy | Monthly Compute + Edge Cost | Cost vs. Strategy A | Behaviour Under 10x & 100x Spikes |
| :--- | :--- | :--- | :--- |
| **A. Static 100x Overprovisioning** (`2,000` inst 24/7) | **`$288,000.00/mo`** | `100%` (Baseline worst) | Zero cold-start lag, but `98.5%` of spend is wasted on idle servers. |
| **B. Static 10x Overprovisioning** (`200` inst 24/7 + shed >10x) | **`$28,800.00/mo`** | `10.0%` | Handles `10x` instantly, but wastes `$25k+/mo` idle and still sheds `90%` of `100x` traffic. |
| **C. Pure Elastic Autoscale** (`20`→`200`→`2,000` inst) | **`$4,320.00/mo`** (idealized) | `1.5%` | **Fails in practice on sudden 100x spikes:** 2–5 min boot lag causes outage before `2,000` instances come online (and DB still melts). |
| **D. Baseline Headroom + CDN/Cache (90%) + Shedding + Burst** (`30` base + `40` at 10x + `200` at 100x + `$500` CDN) | **`$4,924.00/mo`** | **`1.7%`** (**98.3% savings vs. A**) | `30` instances absorb initial burst while CDN/cache absorbs `90%` of `100x` reads and shedding drops P2/P3 work; origin only needs `200` instances (not `2,000`), protecting the DB. |

---

## 6. Where It Breaks

1. **Unplanned Egress / Serverless Traps:** Serverless (Lambda/Cloud Functions) has zero idle cost, but at `100x` sustained traffic (`1,000,000 RPS` for 2 hours = `7.2 billion` invocations), per-request pricing + NAT Gateway egress can cost *more* than provisioned containers.
2. **Pre-Warming Ignored for Known Events:** Even Strategy D fails if a scheduled `100x` live event starts at 20:00:00 sharp and `200` burst instances haven't been pre-warmed by 19:50:00.
3. **Spot Instance Reclaim During Peak:** Relying 100% on Spot/Preemptible instances for the `10x` burst can backfire if a cloud-wide event causes Spot interruptions right during your peak. Mix On-Demand + multi-AZ Spot pools.

---

## 7. Variants & Combining with Other Patterns

- **FinOps Spike Budget / Hard Spend Caps:** Configure cloud billing alerts and hard rate limits on expensive third-party APIs (e.g., LLM inference, SMS OTPs) so a `100x` bot attack cannot rack up an uncapped bill.
- **Combine with Pre-Provisioned Read Replicas / Serverless DBs:** Use scheduled scaling for known events (Black Friday, product drops) and load shedding for unexpected ones.

---

## 8. Real-World Examples (DOCUMENTED / INFERRED)

- **DOCUMENTED — Netflix Open Connect & Elastic AWS Bursting (Netflix Tech Blog):** Netflix offloads massive video bandwidth (`> 95%` of bytes) to ISP-embedded Open Connect CDN appliances rather than paying cloud egress for `100x` peak evening streams, while keeping control-plane microservices elastic on AWS.
- **DOCUMENTED — Shopify Flash-Sale Architecture (Shopify Engineering Blog, 2020–2024):** Shopify uses edge caching, Pod/Worker pre-warming before major merchant drops, and graceful degradation/queueing ("checkout queue") so they don't have to pay for `100x` idle database capacity all year.
- **INFERRED:** Teams that run `100%` static overprovisioning for rare peaks almost always end up under-investing in actual resilience (load shedding, caching), meaning they still crash when an unexpected `100x` bot flood exceeds their static `10x` buffer.
- **OUR DESIGN:** Buy Reserved/Savings Plans for `1.5x` baseline, offload `80–90%` of read spikes to CDN/Redis, buffer writes in Kafka, pre-warm burst pools for scheduled events, and enforce priority load shedding for unexpected `100x` spikes.

---

## 9. Interview Questions

<details>
<summary>1. Why is pure elastic autoscaling insufficient for a sudden 100x spike even if it looks cheapest on paper?</summary>

Autoscaling takes `1–5 minutes` to detect metrics, provision VMs/pods, pull container images, warm JIT/caches, and pass health checks. A sudden `100x` spike saturates queues and crashes the origin within `10–30 seconds`. You need baseline headroom + edge caching + load shedding to bridge the gap.
</details>

<details>
<summary>2. How does CDN caching change the cost equation of a 100x spike?</summary>

If a CDN absorbs `90%` of read requests at the edge, your origin compute and database only see `10x` instead of `100x`—cutting required burst instances by `90%` and preventing expensive database tier upgrades.
</details>

<details>
<summary>3. When is static overprovisioning actually cheaper or better than autoscaling?</summary>

When traffic is relatively flat (`peak-to-average < 1.5x`), reserved instances with `40–60%` discounts are cheaper than running on-demand, and when stateful systems (like primary relational databases or in-memory caches) cannot scale out quickly without painful rebalancing.
</details>

<details>
<summary>4. How do you prevent a 100x bot flood from causing a massive cloud/API bill?</summary>

Enforce WAF rate limits and bot challenges at the edge (free/cheap drop before origin), cache aggressively, and put hard per-tenant/global quotas on expensive metered dependencies (LLM APIs, SMS, paid external enrichment).
</details>

<details>
<summary>5. What is the ROI of implementing priority load shedding?</summary>

Load shedding costs almost nothing to build (a middleware/gateway priority check) yet eliminates the need to overprovision `10x–100x` capacity for low-value endpoints, while protecting `100%` of high-margin P0 traffic (like checkout/payments) during extreme peaks.
</details>

---

## 10. Further Reading
- [Cloud FinOps & AWS Well-Architected Cost Optimization Pillar](https://docs.aws.amazon.com/wellarchitected/latest/cost-optimization-pillar/welcome.html)
- [Google SRE Book — Handling Overload (Ch. 21)](https://sre.google/sre-book/handling-overload/)

---

**Navigation:** [Prev: Incident Response and Postmortems](./20-incident-response-and-postmortems.md) | [Module Index](./README.md) | [Next: A Checklist for Spike Readiness](./22-a-checklist-for-spike-readiness.md)
