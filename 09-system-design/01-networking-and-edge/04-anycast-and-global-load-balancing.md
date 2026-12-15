# Anycast & Global Load Balancing

> Anycast advertises the exact same IP prefix from dozens of global PoPs via BGP so the internet routes users to the nearest healthy edge in seconds—while Global Server Load Balancing (GSLB) steers traffic across regional origins.

| Metadata | Value |
| :--- | :--- |
| **Category** | Networking |
| **Level** | Advanced |
| **Prerequisites** | [DNS & Geo-Routing](./01-dns-and-geo-routing.md), [CDN In-Depth](./03-cdn-in-depth.md) |
| **Time to Read** | 25–30 minutes |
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

- **Unicast:** One IP address belongs to one server/location.
- **BGP Anycast:** Multiple geographically distributed Points of Presence (PoPs) announce the **same IPv4 `/24` (or IPv6 `/48`) prefix** over **Border Gateway Protocol (BGP)**. Internet routers forward packets to the topologically closest PoP (shortest AS-path / lowest BGP metric).
- **Global Server Load Balancing (GSLB):** Application/DNS-level steering that routes users across regional clusters based on **health checks, capacity utilization, latency, and business rules**.

Together, Anycast + GSLB provide **sub-second edge failover**, **massive DDoS absorption** (attack traffic stays local to the attacker's nearest PoP), and **capacity-aware origin routing**.

---

## 2. Intuition & Mental Model

Think of **Anycast** like dialing **`911` (or `112`)**:
- Everyone dials the exact same number, and the telecom network automatically routes your call to the nearest local dispatch center.
- If one dispatch center loses power, it stops answering/advertising, and calls immediately route to the next closest center.

Think of **GSLB** as an **airline operations center**:
- Even if a hub airport is open, if its runways are 95% full, GSLB diverts incoming flights (via DNS or edge-to-origin routing) to a less congested regional hub.

**Core Invariant:** BGP Anycast routes on **network topology (AS-path)** and **does not know server CPU or PoP load**; GSLB knows server health and capacity, **but** operates at slower timescales (DNS TTL or edge-to-origin control loops).

---

## 3. How It Works Inside

```mermaid
flowchart TB
    U[Global Clients] -->|Same Anycast IP 198.51.100.1| BGP[Internet BGP Routers]
    BGP -->|Shortest AS-Path| P1[PoP US-East]
    BGP -->|Shortest AS-Path| P2[PoP EU-West]
    BGP -->|PoP Down: BGP Withdrawn| P3[PoP APAC - Withdrawn]
    P1 -->|GSLB / Origin Routing| O1[Origin US]
    P2 -->|GSLB / Origin Routing| O2[Origin EU]
```

**Legend:**
- **Anycast Ingress:** Clients connect to `198.51.100.1`. When `PoP APAC` fails health checks, its BGP daemon withdraws the route, and BGP routers reconverge APAC users to `US-East` or `EU-West` within seconds.
- **Edge-to-Origin GSLB:** Edge PoPs terminate TLS/QUIC locally and forward cache misses to healthy origins (`Origin US` / `Origin EU`) using private/backbone tunnels, avoiding BGP path flaps for stateful origin connections.

### Why Anycast Works Safely with TCP & QUIC
A common misconception is that BGP Anycast breaks TCP because packets might flap mid-connection. In practice:
1. BGP routes are stable over timescales of minutes/hours for >99% of flows.
2. When a route *does* change, **QUIC** migrates seamlessly if connection state is shared or gracefully resets; for **TCP**, edge PoPs terminate TCP locally and forward over unicast/backbone to origins.

---

## 4. Worked Math / Estimation / Simulation

### N-1 PoP Failover & 10x Spike Headroom (`E:\Learning\SD-scratch\networking_part1_sim.py`)
Suppose a global service runs **4 Anycast PoPs**, each provisioned for **100,000 RPS max** (`400,000 RPS` total fleet capacity), serving **100,000 RPS** steady state:

- **Steady State (4 healthy PoPs):**
  $$\frac{100,000}{4} = \mathbf{25,000\text{ RPS/PoP}} \quad (\mathbf{25\%\text{ utilization}})$$
- **1 PoP Fails ($N-1 = 3$ PoPs):**
  $$\frac{100,000}{3} = \mathbf{33,333\text{ RPS/PoP}} \quad (\mathbf{33.3\%\text{ utilization}})$$
- **10x Global Spike (1,000,000 RPS) + 1 PoP Fails:**
  $$\frac{1,000,000}{3} = \mathbf{333,333\text{ RPS/PoP}} \quad (\mathbf{333.3\%\text{ utilization} \to \text{overload!}})$$

**Takeaway:** Because Anycast cannot shed excess traffic to a distant underutilized PoP without risking BGP oscillation, every PoP needs **N-1 headroom + edge load shedding / autoscaling** (or DNS-based GSLB overflow to shift prefixes to unicast/regional PoPs).

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)

| Load Tier | Bottleneck That Appears | Architectural Adaptation |
| :--- | :--- | :--- |
| **1x (Baseline)** | High RTT for distant continents | GeoDNS across 2–3 regional unicast VIPs |
| **10x** | DNS failover lag & regional DDoS | Anycast edge PoPs (10–30+ locations) terminating TLS/QUIC + GSLB to regional origins |
| **100x** | Individual PoP capacity limits & uneven BGP traffic skew | Unicast overflow (per-PoP/regional VIPs via DNS) + BGP traffic engineering (AS-path prepending, BGP communities) + edge load shedding |

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **BGP Route Flap / Oscillation** | Mid-connection TCP `RST`s for affected users | Flapping health check withdraws/re-announces BGP prefix repeatedly | Hysteresis (require N consecutive passes before re-announcing), graceful drain before withdrawal |
| **Suboptimal BGP Routing** | User in Brazil routed to Europe instead of São Paulo | Peering/transit economics (shortest AS-path != lowest RTT) | Direct peering at IXPs, BGP communities, or DNS-steered unicast fallback |
| **Regional Flash Crowd Overloads 1 PoP** | 1 PoP at 100% CPU while other PoPs sit at 20% | BGP Anycast ignores PoP load | Overflow via DNS GSLB to less-loaded PoPs, or Anycast + selective BGP withdrawal / edge shedding |
| **BGP Hijack / Leak** | Global traffic blackholed | Misconfigured third-party ASN announces your `/24` | RPKI (ROA) cryptographic route origin validation + BGP monitoring |

---

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **BGP Anycast** | Sub-second failover, single IP, absorbs DDoS locally | Load-unaware, requires owning `/24` IPv4 + ASN + BGP peering | CDNs, DNS servers, global edge proxies |
| **DNS GSLB (Unicast)** | Load-aware, latency-aware, easy canary weights | Slow failover (DNS TTL), no L3/L4 DDoS localization | Multi-region origin steering behind an edge/CDN |
| **Anycast Edge + Unicast Origin** | Fast edge failover + load-aware origin routing | Requires operating or buying a global edge network | Modern cloud/SaaS/media architectures |

---

## 8. When to Use (and When NOT to Use)
- **Use Anycast** (usually via a CDN/cloud edge like Cloudflare, Fastly, CloudFront, or GCP Global LB) for public ingress, DNS, and DDoS resilience.
- **Do NOT build your own BGP Anycast** unless you operate your own ASN, `/24` IPv4 blocks, and multi-continent PoPs—use a managed Anycast edge and focus on GSLB between your cloud regions.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why does BGP Anycast require at least a `/24` IPv4 prefix (256 IPs)?</summary>

- **Concise Answer:** Most internet backbone routers filter out IPv4 prefixes smaller than `/24` (and IPv6 smaller than `/48`) to keep the global BGP routing table from exploding.
- **Go Deeper:** If you announce a `/25` or `/32`, tier-1 ISPs will drop the announcement, making your PoP unreachable.
- **Common Trap:** Thinking you can Anycast a single `/32` IP over the public internet.
</details>

<details>
<summary>2. [Intermediate] How does Anycast help defend against a 1 Tbps volumetric DDoS attack?</summary>

- **Concise Answer:** Because BGP routes each attacker's packets to the *nearest* PoP, a globally distributed botnet's traffic is naturally diluted across dozens of PoPs instead of hitting one datacenter.
- **Go Deeper:** Even if a regional attack saturates one PoP, other continents remain unaffected, and each PoP can drop malformed packets at the NIC/XDP layer before they reach user space.
- **Common Trap:** Claiming Anycast "blocks" DDoS—it *distributes and localizes* the volume so scrubbing capacity can absorb it.
</details>

<details>
<summary>3. [Intermediate] Why doesn't BGP Anycast automatically shift traffic away from a PoP whose CPUs are at 99%?</summary>

- **Concise Answer:** BGP only knows network reachability and AS-path length; it has no visibility into server CPU, memory, or application queue depth.
- **Go Deeper:** To shift load away from a hot PoP, operators use DNS GSLB (pointing new queries to a unicast/other PoP) or carefully shed/withdraw prefixes if the PoP is failing health checks.
- **Common Trap:** Confusing BGP Anycast with an L7 load balancer.
</details>

<details>
<summary>4. [Advanced] What happens to existing TCP connections if an Anycast PoP withdraws its BGP route during maintenance?</summary>

- **Concise Answer:** In-flight TCP packets get routed to a *different* PoP that has no TCP socket state for that 4-tuple, causing it to reply with `TCP RST` and breaking active connections.
- **Go Deeper:** To perform zero-downtime maintenance, operators first stop accepting *new* connections (or shift DNS if hybrid), drain existing connections, and *only then* withdraw the BGP announcement—or share connection state across PoPs (rare at global scale).
- **Common Trap:** Assuming BGP withdrawal is graceful for long-lived TCP/WebSocket connections.
</details>

<details>
<summary>5. [Advanced] How does Google's or Cloudflare's architecture combine Anycast with GSLB?</summary>

- **Concise Answer:** They terminate client TCP/TLS/QUIC at the nearest Anycast Edge PoP, then route over their private WAN backbone using software-defined GSLB to the healthiest, least-loaded regional origin.
- **Go Deeper:** This decouples user-facing ingress (fast Anycast failover, DDoS absorption) from origin placement (capacity-aware, latency-aware routing over congested-free private fiber).
- **Common Trap:** Thinking Anycast routes packets all the way to the final backend database pod.
</details>

---

## 10. Further Reading
- [RFC 4786 — Operation of Anycast Services](https://www.rfc-editor.org/rfc/rfc4786)
- [Cloudflare — Load Balancing & Anycast Overview](https://www.cloudflare.com/learning/cdn/glossary/anycast-network/)

---

**Navigation:** [Prev: 03 CDN In-Depth](./03-cdn-in-depth.md) | [Module Index](./README.md) | [Next: 05 Load Balancers](./05-load-balancers.md)
