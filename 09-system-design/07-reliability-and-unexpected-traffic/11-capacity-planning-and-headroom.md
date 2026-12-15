# Capacity Planning & Headroom (System Design Pattern)

> Measure true per-unit capacity, reserve N+1/N+2 fault-tolerance headroom, and continuously validate limits with load tests, soak tests, and game days before real traffic finds them.

| Metadata | Value |
| :--- | :--- |
| **Category** | Reliability / Scalability |
| **Level** | Intermediate |
| **Prerequisites** | [Autoscaling](./10-autoscaling.md), [Back-of-the-Envelope Estimation](../../07-cs-fundamentals/system-design-fundamentals/README.md) |
| **Time to Read** | 25 minutes |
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

Most production outages during traffic spikes aren't caused by a lack of raw hardware—they happen because teams **don't actually know their system's breaking point** or run at `85–95%` utilization with zero margin for a single AZ failure or deploy.
- Running at `90%` utilization means losing just `1` of `10` nodes (or `1` of `3` Availability Zones) pushes remaining nodes to `>100%`, triggering a cascading failure.
- Synthetic microbenchmarks lie: a service that handles `5,000 RPS` in a 5-minute test may OOM after 4 hours of GC fragmentation or lock contention.

Capacity planning & headroom engineering turns "we think it scales" into **verified, budgeted capacity margins**.

---

## 2. Forces & Constraints

| Force | Tension |
| :--- | :--- |
| **Cost vs. Safety Margin** | Maintaining `30–50%` headroom (`N+1` / `N+2`) costs more idle compute, but prevents catastrophic outages during failovers and spikes. |
| **Mean Utilization vs. Tail Latency** | Queueing theory ($M/M/1$): latency grows as $\frac{1}{1 - \rho}$—above `70–80%` utilization ($\rho$), small traffic blips cause exponential p99 spikes. |
| **Test Realism vs. Blast Radius** | Load testing in staging rarely matches prod data skew/scale; testing in prod risks real user impact without strict guardrails. |

---

## 3. The Pattern & Diagram

```mermaid
flowchart TD
    D["1. Forecast Demand (Organic + Peak + Events)"] --> M["2. Measure Unit Capacity (Load + Soak Tests)"]
    M --> H["3. Add Headroom (N+1 / N+2 AZs + 30% Buffer)"]
    H --> G["4. Validate via Game Days & Load Shedding"]
    G -.->|"Drift / Regressions"| M
```
*Legend: Capacity planning is a continuous closed loop—demand forecasting, empirical load/soak measurement, N+1/N+2 headroom budgeting, and game-day validation.*

---

## 4. Step-by-Step Flow

1. **Quantify Demand & Unit Capacity:**
   - Measure **goodput** (successful requests/sec within SLO, e.g., `p99 < 100 ms`), not raw RPS before errors.
   - Identify the **limiting resource** per tier (CPU, memory, network NIC, DB IOPS, connection pool, or lock contention).
2. **Apply N+1 and N+2 Redundancy Rules:**
   - **N+1:** System sustains peak load even if **1 unit** (instance, rack, or Availability Zone) fails or is undergoing a rolling deploy.
   - **N+2:** System sustains peak load if **1 unit is down for maintenance AND a second unit fails unexpectedly** (standard for critical multi-AZ/multi-region services).
   - **Multi-AZ rule of thumb:** If you run across `3 AZs` and must survive losing an entire AZ (`N+1` AZs), each AZ can run at most **`66%` of its capacity** at peak (so `2` surviving AZs carry `100%` of load). For `N+2` across `3` regions, each region runs at `<= 33%`!
3. **Run Four Distinct Test Types:**
   - **Load Test:** Ramp to `1x`, `2x`, `3x` expected peak to verify SLOs.
   - **Stress / Breakpoint Test:** Push until the system breaks (`10x+`) to find the *exact* bottleneck and verify load shedding engages cleanly.
   - **Soak (Endurance) Test:** Run at `1.5x` peak for `8–24 hours` to catch memory leaks, connection leaks, disk-full logs, and GC drift.
   - **Game Days (Chaos / Failover):** Kill an AZ, inject `200 ms` DB latency, or replay a `5x` traffic surge in production/shadow traffic to verify runbooks and alerts.

---

## 5. Worked Simulation / Numbers & Behaviour Under Traffic Spikes

### N+1 / N+2 Headroom Math (Illustrative)

Suppose your service has a daily peak of `6,944.4 RPS` (from `SD-scratch/sim_results.json` `peak_3x_qps` for `10M DAU`, `20 req/user/day`) and each pod safely serves `250 RPS` at `p99 < 50 ms`:
- **Minimum pods for 1x peak ($N$):** $\lceil 6,944.4 / 250 \rceil = \mathbf{28\text{ pods}}$.
- **Target `70%` max utilization (queueing headroom):** $\lceil 28 / 0.70 \rceil = \mathbf{40\text{ pods}}$.
- **Survive 1 AZ failure across 3 AZs (`N+1` AZs):** We need `40` pods surviving in `2` AZs $\rightarrow$ `20` pods per AZ $\rightarrow$ **total `60 pods`** (`20 × 3`).
- **Survive 1 AZ maintenance + 1 AZ failure (`N+2` across 4 AZs):** Need `40` pods in `2` surviving AZs $\rightarrow$ `20` pods/AZ $\rightarrow$ **total `80 pods`**.

### Behaviour Under 10x & 100x Unexpected Traffic

- **10x Spike (`23,148.1 RPS` from `sim_results.json` `peak_10x_qps`, or `10x` of peak `~69,444 RPS`):**
  - Headroom (`60 pods` = `15,000 RPS` max goodput) **cannot** absorb `69,444 RPS` alone—nor should you pay for `10x` idle headroom 24/7.
  - Instead, headroom gives **time** (`N+1` pods don't immediately die at `1.5x` while autoscaling boots), and **load shedding + graceful degradation** kick in cleanly once utilization hits `80–85%`.
- **100x Spike:**
  - Capacity planning's job at 100x is **knowing your exact ceiling** (e.g., "DB maxes out at `18,000 QPS`") so you configure edge rate limits, CDN stale-while-revalidate, and waiting rooms *before* the 100x event hits.

---

## 6. Where It Breaks

1. **Hidden Single-Point Bottlenecks:** You provision `N+2` stateless pods, but all pods share a single primary database or a single NAT Gateway bandwidth cap that saturates at `1.2x`.
2. **Correlated / Grey Failures:** Assuming AZ failures are independent fails when a shared control plane, DNS outage, or bad config deploy hits all `3` AZs simultaneously.
3. **Synthetic Test Skew:** Load testing with uniform random IDs hits `0%` hot-key contention, completely missing the Zipfian (`alpha = 1.0`) hot-partition lockup that happens in production.
4. **Silent Headroom Erosion:** Organic traffic grows `10%/month` while nobody updates the load test; six months later, your `40%` headroom has quietly shrunk to `5%`.

---

## 7. Variants & Combining with Other Patterns

- **Traffic Shadowing / Dark Launches:** Mirror a copy of live production requests (`1x` or multiplied `5x`) to a canary/test cluster to measure real capacity without risking users.
- **Load Shedding + Capacity Budgets:** Tie `max_concurrency` limits directly to the last verified load-test breakpoint.
- **Chaos Engineering:** Combine game days with automated fault injection (AZ blackhole, packet loss) to verify `N+1`/`N+2` math in reality, not just spreadsheets.

---

## 8. Real-World Examples (DOCUMENTED / INFERRED)

- **DOCUMENTED — Google SRE Book & DiRT (Disaster Recovery Testing) (2016):** Google conducts regular **DiRT** game days—deliberately failing datacenters, injecting network partitions, and testing overload shedding across live systems to ensure `N+2` capacity and runbooks actually work under stress (https://sre.google/sre-book/).
- **DOCUMENTED — Netflix Chaos Kong (Netflix Tech Blog):** Netflix periodically simulates the loss of an entire AWS region ("Chaos Kong"), evacuating traffic to surviving regions to prove regional capacity headroom and failover automation work before a real outage forces it (https://netflixtechblog.com/).
- **INFERRED — E-Commerce Black Friday Readiness:** Major retailers run weekly escalating load tests (`2x`, `5x`, `10x` normal peak) starting months before Q4, freezing non-critical schema changes and pre-scaling `N+2` headroom across edge, payment, and inventory tiers.

---

## 9. Interview Questions

<details>
<summary>1. Why shouldn't you run servers at 95% CPU utilization if you're paying for the hardware anyway?</summary>

Two reasons: (1) **Queueing theory**—latency scales roughly as $\frac{1}{1-\rho}$; at `95%` utilization, a tiny `+4%` traffic jitter pushes latency up by `5x` and triggers timeouts. (2) **Zero fault tolerance**—a single node crash or GC pause pushes surviving nodes over `100%`, kicking off a cascading failure. Keep steady-state peak utilization around `60–70%`.
</details>

<details>
<summary>2. What is the difference between `N+1` and `N+2` capacity, and when do you need `N+2`?</summary>

`N+1` survives losing **one** unit (node, rack, or AZ). `N+2` survives losing **two** units—typically **one planned maintenance/deploy + one unexpected failure** occurring at the same time. Use `N+2` for stateful clusters (databases, Kafka brokers) where rebuilding a node takes hours, and for multi-AZ/region tiers where you cannot pause deployments.
</details>

<details>
<summary>3. Why did a service pass a 15-minute `5x` load test in staging but crash 6 hours into production?</summary>

A 15-minute load test misses **time-dependent failures** that only **soak tests** catch: slow memory leaks, unclosed DB connections, log files filling disk, connection pool fragmentation, or long-tail cache eviction. It also may have missed production **Zipfian data skew** (hot keys).
</details>

<details>
<summary>4. You run in 3 AWS Availability Zones and want to survive a full AZ outage (`N+1` AZs). What is the maximum utilization each AZ can run at during normal peak?</summary>

**`66.7%` (two-thirds)** of its safe maximum. If `1` AZ disappears, the remaining `2` AZs must carry `100%` of the peak load (`50% + 50%` of total = `75%`? Wait: if each AZ normally carries `33.3%` of total traffic and runs at `66.7%` of its capacity, then when 1 AZ dies, each of the 2 remaining AZs carries `50%` of total traffic—which is `1.5 × 66.7% = 100%` of its safe capacity!).
</details>

<details>
<summary>5. How do you run a Game Day without causing an actual customer-facing outage?</summary>

Start small and increase blast radius gradually: (1) run in staging first, (2) in production, test during low-traffic windows with an **instant abort switch** (feature flag / traffic shift rollback), (3) start with a single canary pod/AZ before evacuating a whole region, and (4) ensure on-call engineers and clear SLO abort criteria are active.
</details>

---

## 10. Further Reading

- [Google SRE Book — Managing Critical State & DiRT](https://sre.google/sre-book/)
- [Autoscaling](./10-autoscaling.md)
- [Graceful Degradation](./12-graceful-degradation.md)

---

**Navigation:** [Prev: Autoscaling](./10-autoscaling.md) | [Module Index](./README.md) | [Next: Graceful Degradation](./12-graceful-degradation.md)
