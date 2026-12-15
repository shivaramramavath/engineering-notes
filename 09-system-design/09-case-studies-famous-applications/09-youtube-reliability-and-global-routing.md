# YouTube Reliability and Global Routing (Case Study Part 2.9)

> Planetary-scale ingress and fault containment: Anycast BGP, Maglev consistent-hash load balancing, Google Front End (GFE), cell-based isolation, and adaptive load shedding.

| Metadata | Value |
| :--- | :--- |
| **Type** | Real-World Case Study |
| **Level** | Advanced |
| **Prerequisites** | [08-youtube-handling-viral-videos-and-unexpected-traffic.md](./08-youtube-handling-viral-videos-and-unexpected-traffic.md) |
| **Time to Read** | 30–40 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [Requirements & Clarifying Questions](#1-requirements--clarifying-questions)
2. [Capacity & Blast-Radius Math](#2-capacity--blast-radius-math)
3. [API & Routing Contracts](#3-api--routing-contracts)
4. [Data Model & Control-Plane State](#4-data-model--control-plane-state)
5. [High-Level Architecture & Request Flows](#5-high-level-architecture--request-flows)
6. [Deep Dives (Hardest Parts)](#6-deep-dives-hardest-parts)
7. [The Scaling Path (1x -> 10x -> 100x -> Multi-Region)](#7-the-scaling-path-1x---10x---100x---multi-region)
8. [Bottlenecks & Hot Spots](#8-bottlenecks--hot-spots)
9. [Handling Unexpected Traffic (Spikes, Storms & Degradation)](#9-handling-unexpected-traffic-spikes-storms--degradation)
10. [Failure Scenarios Table](#10-failure-scenarios-table)
11. [Consistency & Correctness Choices](#11-consistency--correctness-choices)
12. [Security & DDoS Defense](#12-security--ddos-defense)
13. [Observability & SLOs](#13-observability--slos)
14. [Cost & Efficiency](#14-cost--efficiency)
15. [Trade-Offs & Alternatives](#15-trade-offs--alternatives)
16. [Curveball Follow-Up Questions](#16-curveball-follow-up-questions)
17. [Strong vs Weak Interview Answer](#17-strong-vs-weak-interview-answer)
18. [DOCUMENTED / INFERRED / OUR DESIGN](#18-documented--inferred--our-design)
19. [Sources & Further Reading](#19-sources--further-reading)

---

## 1. Requirements & Clarifying Questions

### Functional Requirements
- **Global Anycast Ingress:** Route any user on Earth to the nearest healthy edge PoP with minimal RTT.
- **L4 -> L7 Termination:** Terminate TCP/QUIC/TLS at the edge and route HTTP/RPC requests to healthy backend cells.
- **Fault Containment:** A bad config push, regional power loss, or traffic spike in one cell must not take down global YouTube.

### Non-Functional Requirements
- **Availability:** `99.99%+` global availability.
- **Latency:** Sub-20ms TLS termination at edge PoPs; zero-downtime PoP draining during maintenance or overload.

---

## 2. Capacity & Blast-Radius Math

> **Note:** **Illustrative** reliability and overload math.

- **Cell Isolation Blast Radius:**
  - Suppose global serving is partitioned into $N = 100$ independent cells.
  - A total failure of 1 cell impacts at most:
    $$\text{Blast Radius} = \frac{1}{100} = 1.0\%\text{ of traffic}$$
  - Even during a 1% cell failure, Anycast + GFE health checks drain the cell and shift traffic to the remaining 99 cells (~1.01% load increase per healthy cell).
- **Load Shedding Survival Math:**
  - A backend cell has capacity $C = 10{,}000\text{ QPS}$ and receives a $10\times$ overload ($100{,}000\text{ QPS}$).
  - Without load shedding: thread pools and queues saturate, GC/context-switching explodes, and goodput collapses toward `0%`.
  - With adaptive load shedding rejecting $\text{Shed Rate} = 1 - \frac{10{,}000}{100{,}000} = 90.0\%$ at the edge/proxy, goodput remains near `~9,500 QPS` (healthy utilization).

---

## 3. API & Routing Contracts

- **Anycast VIP:** Single global IPv4/IPv6 Virtual IP announced via BGP from all Edge PoPs.
- **Health Checks & Drain:** Backends expose `/healthz` and load/utilization signals (`CPU`, `queue_depth`, `error_rate`) in response trailers so GFE/Maglev can shed or shift traffic in `< 1 s`.

---

## 4. Data Model & Control-Plane State

- **Maglev Lookup Table:** Fixed-size prime lookup table (e.g., $M = 65{,}537$ slots in Eisenbud et al., 2016) mapping 5-tuple packet hashes to GFE backends with minimal disruption on backend changes.
- **Cell Directory:** Replicated, locally cached routing map (`user_cohort / region -> cell_id`) so GFEs can route without calling a central database per request.

---

## 5. High-Level Architecture & Request Flows

```mermaid
flowchart LR
    U[Global Users] -->|BGP Anycast| R[Edge Router: ECMP]
    R --> MG[Maglev L4 LB Fleet]
    MG -->|Consistent Hash| GFE[Google Front End: TLS/HTTP3]
    GFE -->|Drain / Load Shed| C1[Cell 1: US-East]
    GFE --> C2[Cell 2: EU-West]
    GFE --> C3[Cell N: APAC]
```

**Legend:** `R` spreads packets across `MG` via ECMP; `MG` uses consistent hashing to route packets for a connection to the same `GFE`; `GFE` terminates TLS/QUIC and routes to isolated regional `Cells`.

---

## 6. Deep Dives (Hardest Parts)

### 6.1 Anycast + ECMP + Maglev (**DOCUMENTED**)
- **DOCUMENTED (Eisenbud et al., NSDI 2016; Google SRE):**
  1. **Anycast BGP** announces the same IP from PoPs worldwide; internet routing sends users to the topologically nearest PoP.
  2. **ECMP (Equal-Cost Multi-Path)** at the PoP router hashes packets across a fleet of **Maglev** software L4 load balancers.
  3. **Maglev** runs on commodity Linux servers (bypassing the kernel network stack for line-rate forwarding) and uses a **consistent-hashing lookup table** plus local connection tracking so packets of the same TCP/QUIC connection consistently reach the same **GFE**, even if a Maglev node is added or removed.

### 6.2 Google Front End (GFE) (**DOCUMENTED**)
- **DOCUMENTED (Google Cloud / SRE Docs):** GFE is Google's globally distributed L7 reverse proxy. It terminates TCP, HTTP/2, HTTP/3 (QUIC), and TLS close to the user, enforces DDoS/security policies, and proxies requests over Google's private backbone to internal services.

### 6.3 Cell-Based Architecture (**OUR DESIGN** + **INFERRED**)
- Instead of one giant global cluster where a bad config or memory leak kills everything, partition the serving stack into **autonomous Cells** (each with its own stateless APIs, caches, and regional DB replicas).
- **Canary & Rollout Isolation:** Deploy code/configs to 1 canary cell (1% blast radius) before rolling out wave-by-wave.

### 6.4 Adaptive Load Shedding & Priority Queuing (**DOCUMENTED** SRE)
- **DOCUMENTED (Google SRE Book Ch. 21):**
  - **LIFO / CoDel Queueing:** Under overload, old requests in a FIFO queue have already timed out at the client; serving newest requests first (or dropping stale ones) maximizes useful goodput.
  - **Criticality Tiers:** Tag requests (`CRITICAL_PLUS` playback -> `SHEDDABLE_PLUS` analytics/telemetry). Shed lowest-criticality traffic first.

---

## 7. The Scaling Path (1x -> 10x -> 100x -> Multi-Region)

- **1x:** Traffic lands on nearest PoP -> local cell.
- **10x (Regional Overload):** GFE observes rising latency/CPU in local Cell 1 and **overflows** excess stateless requests over Google's private backbone to neighboring Cell 2 with spare capacity.
- **100x (Global Overload):** GFE sheds `SHEDDABLE` traffic at the edge (never even forwarding to cells), protecting backend CPUs.
- **Multi-Region:** If an entire metro PoP goes dark, BGP withdraws its Anycast route in seconds and adjacent PoPs absorb traffic seamlessly.

---

## 8. Bottlenecks & Hot Spots

1. **BGP Anycast Route Flap:** If an internet BGP route flaps mid-TCP connection, packets land at a new PoP that lacks TCP state. **Mitigation:** QUIC (HTTP/3) connection IDs + shared/stateless session resumption tickets; stable PoP health thresholds to avoid flapping.
2. **Maglev Table Recompute Disruption:** Adding/removing backends shifts ~1% of flows. **Mitigation:** Maglev's connection-tracking table pins existing flows to their original GFE while new flows use the updated consistent-hash table.

---

## 9. Handling Unexpected Traffic (Spikes, Storms & Degradation)

- **SYN Flood / L4 DDoS:** Absorbed at Anycast Edge + Maglev (stateless SYN cookies / eBPF/XDP packet drops) before reaching GFE.
- **L7 Spike / Botnet:** GFE rate-limits and sheds low-priority endpoints at the edge in `< 1 ms`, keeping core playback endpoints responsive.

---

## 10. Failure Scenarios Table

| Failure | Detection | Automated Recovery |
| :--- | :--- | :--- |
| **Single GFE Instance Crashes** | Health check fails | Maglev removes instance; consistent hash shifts only $1/K$ flows |
| **Entire Edge PoP Dark** | BGP session drops | BGP withdraws Anycast VIP; traffic routes to next-nearest PoP |
| **Cell Config Bug (500s)** | Error-rate spike in canary | Automated rollback + GFE drains bad cell to healthy neighbor cells |
| **10x Traffic Overload** | GFE utilization signals | Adaptive load shedding drops 90% low-priority/excess load |

---

## 11. Consistency & Correctness Choices

- **Eventual Consistency for Routing Maps:** Cell health and load weights propagate every ~1–2 seconds; short-lived discrepancies are handled by per-request retries/hedges at GFE.

---

## 12. Security & DDoS Defense

- **Anycast Absorption:** Because Anycast spreads volumetric DDoS traffic across dozens of global PoPs simultaneously, no single data center uplink is saturated by a localized attack.

---

## 13. Observability & SLOs

- **Key Signals:** PoP-to-cell RTT, Maglev packet drop rate, GFE TLS handshake latency, cell goodput vs. shed rate, and Anycast BGP stability.

---

## 14. Cost & Efficiency

- **Software LB (Maglev) vs. Hardware Appliances:** Running Maglev on commodity servers scales horizontally at a fraction of proprietary hardware load balancer cost and upgrades via software rollouts.

---

## 15. Trade-Offs & Alternatives

| Choice | Alternative | Why Chosen |
| :--- | :--- | :--- |
| **Anycast VIP** | GeoDNS | GeoDNS suffers from stale ISP resolver caches (minutes-hours); Anycast fails over in seconds via BGP |
| **Maglev Software LB** | Hardware F5/NetScaler | Commodity hardware, linear horizontal scaling, programmable consistent hashing |
| **Cell Isolation** | Monolithic Global Cluster | Caps blast radius of bad deploys or spikes to $1/N$ |

---

## 16. Curveball Follow-Up Questions

<details>
<summary>1. What is the biggest downside of BGP Anycast for long-lived TCP/video connections?</summary>

Internet BGP routing changes can shift a user's packets to a different PoP mid-stream, breaking stateful TCP connections. **Mitigation:** Keep BGP announcements stable (don't flap on minor load changes; use GFE-to-backend routing for fine-grained load balancing) and use **QUIC (HTTP/3)**, which survives IP/path changes via Connection IDs.
</details>

<details>
<summary>2. How does Maglev ensure two packets of the same TCP flow don't go to different GFEs during a backend scale-up?</summary>

**DOCUMENTED (Eisenbud et al., NSDI 2016):** Maglev combines its consistent-hashing lookup table with a **local connection-tracking table**; existing established flows stay pinned to their original backend while only new flows use the updated lookup table.
</details>

<details>
<summary>3. Why shed load at the GFE/edge instead of inside the backend database?</summary>

Once a request reaches the database, you have already spent CPU/memory/network at GFE, API gateway, and service layers—and a rejected DB query still consumes DB threads. Failing fast at the outermost edge (`< 1 ms`) preserves 100% of downstream capacity for valid work.
</details>

<details>
<summary>4. What happens if all cells in North America hit 95% CPU simultaneously?</summary>

GFE overflows non-latency-critical or excess requests over Google's private WAN to off-peak continents (e.g., Europe/APAC during their night) while shedding `SHEDDABLE` tiers locally.
</details>

<details>
<summary>5. How do you test that cell failover actually works without breaking production?</summary>

Scheduled **DiRT (Disaster Recovery Testing)** / chaos drills that intentionally drain a live cell or PoP during off-peak (and eventually peak) hours to verify capacity headroom and automated BGP/GFE failover.
</details>

---

## 17. Strong vs Weak Interview Answer

- **Weak Answer:** "We use Route53 GeoDNS and an AWS ALB in each region." (Misses Anycast vs GeoDNS failover speed, L4 consistent hashing, edge TLS termination, cell blast radius, and load shedding.)
- **Strong Answer:** Walks packet-by-packet from **Anycast BGP -> ECMP -> Maglev (consistent hash + conn-track) -> GFE (TLS/QUIC + edge shedding) -> Isolated Cells (1% blast radius)**, grounded in Maglev (2016) and Google SRE overload principles.

---

## 18. DOCUMENTED / INFERRED / OUR DESIGN

- **DOCUMENTED:** Maglev L4 software load balancer (ECMP, consistent-hashing lookup table, connection tracking; Eisenbud et al., NSDI 2016). GFE global reverse proxy & Anycast edge architecture (Google Cloud / SRE Docs). Request criticality & adaptive load shedding (Google SRE Book Ch. 21).
- **INFERRED:** YouTube's cell-based regional isolation and cross-region overflow over Google's private backbone.
- **OUR DESIGN:** Illustrative 100-cell blast-radius math (1.0%) and 10x overload shedding math (90.0% shed rate).

---

## 19. Sources & Further Reading
- Eisenbud, D. E., et al. (2016). *Maglev: A Fast and Reliable Software Network Load Balancer*. USENIX NSDI 2016. https://www.usenix.org/conference/nsdi16/technical-sessions/presentation/eisenbud
- Google SRE Book — *Handling Overload (Ch. 21)*: https://sre.google/sre-book/handling-overload/
- Google SRE Book — *Addressing Cascading Failures (Ch. 22)*: https://sre.google/sre-book/addressing-cascading-failures/

---

**Navigation:** [Prev: Handling Viral Videos and Unexpected Traffic](./08-youtube-handling-viral-videos-and-unexpected-traffic.md) | [Module Index](./README.md) | [Next: Cost and Efficiency](./10-youtube-cost-and-efficiency.md)
