# Multi-Region Failover and Traffic Shifting (System Design Pattern)

> When an entire cloud region degrades or experiences a 10x–100x localized spike, surviving requires pre-provisioned N+1 headroom, fast traffic draining (Anycast/DNS), cell-based blast-radius isolation, and gray-failure detection that doesn't rely solely on binary up/down pings.

| Metadata | Value |
| :--- | :--- |
| **Category** | Reliability / Unexpected Traffic |
| **Level** | Advanced |
| **Prerequisites** | [Module Index](./README.md), [DDoS Mitigation Layers](./17-ddos-mitigation-layers.md) |
| **Time to Read** | 25–30 minutes |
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

Single-region deployments fail catastrophically during regional control-plane outages, fiber cuts, or localized flash crowds. However, naive multi-region failover often *causes* a global outage during a traffic spike:

1. **Cold-Standby Overload:** A passive backup region scaled to `10%` capacity cannot absorb `100%` of traffic when the primary fails—especially during a **10x** spike—because autoscaling takes minutes while connection pools and cold caches melt in seconds.
2. **Thundering Herd on Failover:** Shifting `100%` of Region A's traffic to Region B in one step doubles Region B's load instantaneously, triggering cascading timeouts (the "domino effect" across regions).
3. **DNS Stale Caching:** Even with a `60 s` DNS TTL, misbehaving mobile/ISP resolvers cache records for `5–30 minutes`, leaving users stranded on a dead region.
4. **Gray Failures:** A region passes `/health` TCP/HTTP 200 checks while `15%` of packet transmissions drop or cross-AZ latency spikes to `2 s`—a partial degradation that naive binary health checks miss completely.

---

## 2. Forces & Constraints

| Force | Tension |
| :--- | :--- |
| **Cost vs. Failover Readiness** | Keeping `N+1` active-active headroom (`<= 66.7%` steady-state utilization across 3 regions) costs `~50%` more baseline compute than running at `95%` utilization, but avoids cold-start collapse during failover. |
| **Consistency vs. Availability (CAP)** | Synchronous cross-region database writes add `50–150 ms` WAN RTT per commit; asynchronous replication risks losing the last `1–5 s` of writes (RPO > 0) on hard region loss. |
| **DNS vs. Anycast Shifting** | DNS weights are easy to configure per-region, but slow to converge (`1–10 min`); BGP Anycast / Global Load Balancers shift in `10–30 s`, but can sever stateful TCP connections unless drained gracefully. |
| **Global Routing vs. Cell Isolation** | Shared global control planes let a single bad config take down all regions simultaneously; cell-based isolation caps blast radius at `5–10%` per cell. |

---

## 3. The Pattern & Diagram

Modern multi-region resilience combines **Active-Active N+1 Capacity**, **Global Anycast / Weighted Traffic Shifting**, and **Cell-Based Architecture**:

```mermaid
flowchart TD
    Users["Global Users (1x / 10x / 100x)"] --> Edge["Anycast Global Edge (Route53 / Global LB)"]
    Edge -->|"Healthy: 33% | Drain: 0%"| R1["Region 1 (US-East) - Cells 1..4"]
    Edge -->|"Healthy: 33% | Drain: 50%"| R2["Region 2 (US-West) - Cells 5..8"]
    Edge -->|"Healthy: 33% | Drain: 50%"| R3["Region 3 (EU-Central) - Cells 9..12"]
    Obs["Gray-Failure Detector (Synthetic + p99)"] -.->|"Trigger Drain"| Edge
    R1 <-->|"Async Replication (RPO < 1s)"| R2
    R2 <-->|"Async Replication (RPO < 1s)"| R3
```

**Legend:** Solid arrows represent user traffic and async state replication; dashed arrows represent automated gray-failure detection triggering weighted traffic drains away from an impaired region.

---

## 4. Step-by-Step Flow

1. **Gray-Failure Detection:** Instead of relying only on local `/health` endpoints, external synthetic probes and client-side telemetry track **end-to-end error rate** and **`p99` latency** per region/cell. If Region 1's `p99` jumps `5x` or error rate exceeds `2%` while Region 2 & 3 remain healthy, Region 1 is flagged degraded.
2. **Pre-Flight Headroom & Cache Warmth Check:** Automated failover verifies that Region 2 and Region 3 have sufficient capacity (`<= 66.7%` baseline utilization) or triggers emergency load shedding of non-critical features *before* shifting traffic.
3. **Gradual Weighted Drain:** The Global Load Balancer / Anycast controller shifts Region 1's weight down in steps (`33% → 20% → 10% → 0%`) over `30–120 s` (or immediately on hard outage), allowing active connections to drain without a sudden step-function shock.
4. **Cell-Level Containment:** Within each region, users are partitioned into independent **cells** (e.g., 10–20 cells globally, each with its own compute, cache, and DB shard). A poison-pill request or bad deployment in Cell 1 cannot spill into Cell 2.
5. **Write Fencing & Reconciliation:** When Region 1 is drained, its primary DB shards are fenced (marked read-only) to prevent split-brain writes while Region 2 promotes its async replica.

---

## 5. Worked Simulation / Numbers & Behaviour Under Traffic Spikes

*(Simulation, illustrative — verified via Python model in `E:\Learning\SD-scratch\sim_part3.py`)*

**Baseline Assumptions (`1x`):**
- `3` active-active regions (US-East, US-West, EU-Central), total `1x` load = `30,000 RPS` (`10,000 RPS` per region).
- **N+1 Capacity Rule:** Each region is provisioned for `15,000 RPS` (`66.7%` steady-state utilization) so any 2 regions can absorb `100%` of `1x` traffic (`30,000 RPS`).
- Global user base partitioned into `20` isolated cells (`5%` blast radius per cell).

| Scenario | Without N+1 & Cell Isolation | With N+1 + Weighted Drain + Cell Isolation |
| :--- | :--- | :--- |
| **1x + Region 1 Failure (`30,000 RPS`)** | Remaining regions provisioned at `11,000 RPS` each collapse under `15,000 RPS` each (`136%` load). | Region 2 & 3 absorb `15,000 RPS` each (`100%` of provisioned N+1 capacity) with zero dropped requests. |
| **10x Spike (`300,000 RPS`) + Region 1 Gray Failure** | DNS takes 5+ min to drain; Region 2 & 3 melt from `150,000 RPS` each; global outage. | Anycast/Global LB drains Region 1 in `~30 s`; Region 2 & 3 autoscale + shed low-priority tier (`50%` non-critical reads/writes) + serve `80%` from edge cache, keeping origin within capacity. |
| **100x Localized Bot/Viral Spike (`1,000,000 RPS` on 1 Cell)** | Shared global DB/cache pool melts all 3 regions (`100%` blast radius). | Cell isolation caps impact to **1 cell (`5%` of users)**; other `19` cells (`95%` of users) experience zero degradation. |

---

## 6. Where It Breaks

1. **Correlated Global Control-Plane Failure:** If all 3 regions share one global configuration store, auth service, or DNS provider, a bad push breaks all regions at once—defeating multi-region isolation. Control planes must be deployed per-region/per-cell with staggered rollouts.
2. **Failover During a 10x/100x Spike:** `N+1` headroom covers `1x` (or `2x`) traffic, not a simultaneous `100x` spike + region loss. Under combined catastrophes, you *must* pair traffic shifting with **automatic load shedding** in the surviving regions.
3. **DNS Pinning & Long-Lived HTTP/2 / gRPC Connections:** Shifting DNS weights does not move existing multiplexed HTTP/2 or gRPC connections. Clients will keep hammering the degraded region until servers actively send `GOAWAY` frames or close idle connections.
4. **Split-Brain Writes:** If Region 1's network partitions rather than crashing, clients with stale DNS may keep writing to Region 1 after Region 2 promotes a new primary, creating conflicting writes.

---

## 7. Variants & Combining with Other Patterns

- **Active-Active (All Regions Serve Writes):** Lowest latency and instant failover, but requires conflict-free data models (CRDTs, multi-primary Dynamo/Spanner, or home-region user pinning).
- **Active-Passive (Warm Standby):** Cheaper for strict single-writer relational DBs, but requires automated promotion runbooks and regular failover drills (GameDays) so standby caches aren't ice-cold.
- **Combine with Edge Caching & Load Shedding:** Always shed non-critical work in surviving regions *before* accepting drained traffic from a failing region.

---

## 8. Real-World Examples (DOCUMENTED / INFERRED)

- **DOCUMENTED — Netflix Multi-Region Active-Active & Chaos Kong (Netflix Tech Blog, 2013–2023):** Netflix runs active-active across multiple AWS regions and regularly simulates full-region evacuation ("Chaos Kong") using Zuul/Eureka traffic shifting and pre-provisioned regional headroom.
- **DOCUMENTED — AWS Cell-Based Architecture & Shuffle Sharding (AWS Builders' Library, 2020–2024):** AWS documents isolating services into independent cells (often paired with shuffle sharding for multi-tenant workloads) so a single toxic tenant or regional gray failure cannot affect the whole fleet.
- **DOCUMENTED — Slack & Discord Gray-Failure Mitigation (Public Engineering Blogs):** Both documented using synthetic end-to-end health checks and client-side error telemetry rather than simple `/healthz` probes to detect partial network/AZ brownouts.
- **INFERRED:** Many teams claim "multi-region" in architecture diagrams, yet share a single `us-east-1` identity/auth database or global feature-flag service—meaning `us-east-1` outage still takes down `eu-west-1`.
- **OUR DESIGN:** Run active-active in 3 regions at `<= 60%` steady-state utilization, partition users into `20` home-pinned cells (`5%` blast radius), terminate long-lived connections with HTTP/2 `GOAWAY` during drains, and test full-region evacuation quarterly.

---

## 9. Interview Questions

<details>
<summary>1. Why is DNS-based failover alone insufficient for shifting traffic during a fast spike or outage?</summary>

Recursive DNS resolvers, browsers, and mobile OSes frequently ignore short TTLs (like `30 s` or `60 s`) and cache IPs for minutes. Furthermore, existing long-lived HTTP/2, gRPC, or WebSocket connections do not re-resolve DNS until disconnected. Pair DNS with Anycast/Global L4-L7 proxies and server-initiated `GOAWAY` / connection draining.
</details>

<details>
<summary>2. What is a "gray failure" and how do you detect it?</summary>

A gray failure is a partial degradation—such as `10%` packet loss, slow disk IOPS, or cross-AZ latency spikes—where a node's local `/health` endpoint still returns `200 OK`. Detect it via **differential observability**: compare end-to-end synthetic probes and client-observed `p99`/error rates across regions/cells, and automatically drain any region whose error rate or `p99` diverges significantly from peers.
</details>

<details>
<summary>3. How does a cell-based architecture limit blast radius under a 100x spike?</summary>

Each cell is a complete, independent stack (compute, cache, DB shard) serving a fixed subset of users (e.g., `5%` in a 20-cell setup). If a viral celebrity or bot flood hits a single tenant/user in Cell 3 with `100x` traffic, only Cell 3 saturates; the remaining `19` cells (`95%` of users) have isolated resources and continue operating normally.
</details>

<details>
<summary>4. What happens if you shift 100% of traffic out of a degraded region into a healthy region whose caches are cold?</summary>

If the healthy region's caches don't hold the drained region's hot keys (e.g., user-pinned sessions), cache miss rates spike suddenly, sending a wave of DB queries that can overload the healthy region's database. Mitigate by replicating hot cache keys asynchronously, using weighted gradual drains (`10%` increments), and enabling request coalescing (singleflight).
</details>

<details>
<summary>5. How much steady-state utilization should you target in a 3-region N+1 active-active setup?</summary>

At most `66.7%` (`2/3`) of each region's capacity (ideally `50–60%` to leave buffer for micro-spikes during failover). If all 3 regions run at `85%` utilization, losing one region pushes the remaining two to `127.5%` load, causing a multi-region cascading failure.
</details>

---

## 10. Further Reading
- [AWS Builders' Library — Avoiding Fallback in Distributed Systems & Cell-Based Architectures](https://aws.amazon.com/builders-library/)
- [Google SRE Book — Managing Critical State & Multi-Region](https://sre.google/sre-book/table-of-contents/)
- [Netflix Tech Blog — Active-Active for Multi-Regional Resiliency](https://netflixtechblog.com/)

---

**Navigation:** [Prev: DDoS Mitigation Layers](./17-ddos-mitigation-layers.md) | [Module Index](./README.md) | [Next: Chaos Engineering and Resilience Testing](./19-chaos-engineering-and-resilience-testing.md)
