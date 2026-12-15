# The Request Lifecycle End-to-End

> Every millisecond between a user tapping a button and pixels rendering on screen is spent crossing DNS, BGP Anycast, transport/TLS handshakes, CDN edges, load balancers, and origin tiers—and every hop behaves differently under 10x–100x spikes.

| Metadata | Value |
| :--- | :--- |
| **Category** | Networking |
| **Level** | Beginner |
| **Prerequisites** | [Numbers Every Engineer Should Know](../00-foundations/04-numbers-every-engineer-should-know.md), [Latency, Throughput & Little's Law](../00-foundations/05-latency-throughput-bandwidth-and-littles-law.md) |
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

The **end-to-end request lifecycle** is the ordered sequence of network resolutions, cryptographic handshakes, routing decisions, cache lookups, and compute/storage calls required to turn a client action (e.g., `GET https://api.example.com/feed`) into a response.

In system design interviews and production incident reviews, treating the network as a single arrow (`Client --> Server`) hides the **edge layer**, where:
- **80–95% of read traffic** can be absorbed before ever touching your origin databases.
- **Cold-start latency** is dominated by round-trip times (RTTs) for DNS, TCP/QUIC, and TLS—not by application CPU.
- **Traffic spikes (10x–100x)** either terminate cleanly at the edge or amplify into origin meltdowns depending on connection pooling, caching, and load shedding.

---

## 2. Intuition & Mental Model

Think of a global request like an **express parcel delivery** from a local customer to a regional warehouse:
1. **Address Lookup (DNS):** Look up the nearest hub's street address in your phonebook (local cache) or call directory assistance (recursive/authoritative DNS).
2. **Highway On-Ramp (Anycast / BGP):** Drive to the closest physical highway entrance sharing the same global route number.
3. **Security Check & Lane Setup (TCP/QUIC + TLS 1.3):** Show ID and establish a sealed courier lane.
4. **Local Locker (CDN Edge):** If the item is already stocked in the neighborhood locker, pick it up immediately (15 ms RTT) without calling the central factory.
5. **Regional Dispatcher & Warehouse (L4/L7 LB -> API Gateway -> Origin):** If it is custom or out of stock, the edge sends a pre-authorized truck (persistent connection pool) to the origin factory, which queries databases/caches and returns the parcel.

**Core Invariant:** Every uncached round trip across a continent costs **~70–150 ms** (speed of light in fiber + routing). You cannot optimize away physics; you can only **eliminate round trips** (0-RTT/1-RTT, persistent pools) and **move data closer** (CDN edge).

---

## 3. How It Works Inside

```mermaid
flowchart LR
    C[Client Device] -->|1. DNS Query| DNS[Recursive / Auth DNS]
    C -->|2. Anycast + TLS/QUIC| CDN[CDN Edge PoP]
    CDN -->|Cache Hit| C
    CDN -->|3. Cache Miss: Pooled| Shield[Origin Shield]
    Shield -->|4. L4/L7 LB| LB[Load Balancer]
    LB -->|5. Reverse Proxy| GW[API Gateway]
    GW -->|6. App Compute| App[Origin Services]
    App -->|7. Read/Write| Data[(Cache / DB)]
```

**Legend:**
- **Steps 1–2 (Control & Edge Entry):** Client resolves domain via DNS, connects to the nearest Anycast Edge PoP, and completes TCP+TLS 1.3 or QUIC handshake.
- **Steps 3–4 (Cache & Shielding):** Edge serves cache hits directly; misses coalesce at an Origin Shield and traverse persistent connections to the origin Load Balancer.
- **Steps 5–7 (Origin Tier):** Load balancer distributes across API Gateways, stateless application servers, and stateful cache/database tiers.

### Step-by-Step Cold vs Warm Path
1. **DNS Resolution:** Browser cache -> OS resolver -> ISP/Public Recursive Resolver (e.g., `1.1.1.1`, `8.8.8.8`) -> Root -> TLD -> Authoritative NS. Cached for `TTL` seconds.
2. **Transport & TLS:**
   - **HTTP/2 over TCP + TLS 1.3:** 1 RTT TCP (`SYN`/`SYN-ACK`/`ACK` with data on `ACK`) + 1 RTT TLS 1.3 = **2 RTT** before HTTP request arrives (1 RTT if TLS session resumption is warm).
   - **HTTP/3 over QUIC (RFC 9114 / RFC 9000):** Combines transport + TLS 1.3 into **1 RTT** cold, or **0 RTT** on resumed connections.
3. **Edge Processing:** CDN checks normalized cache key. On a hit, returns immediately. On a miss, checks **request coalescing** (if another request is already fetching the same key) and forwards over a **warm persistent pool** to Origin Shield / Origin LB.
4. **Origin Processing:** L4 LB (e.g., Maglev/ECMP) -> L7 Reverse Proxy/Gateway (auth, rate limiting, routing) -> App Server -> Redis/DB.

---

## 4. Worked Math / Estimation / Simulation

Let's compare end-to-end latency for a transatlantic user (`Edge RTT = 15 ms`, `Origin RTT = 150 ms`, `Origin App = 20 ms`, `Cold DNS = 30 ms`) and compute concurrency via **Little's Law** ($L = \lambda \times W$).

### Latency Breakdown (Verified in `E:\Learning\SD-scratch\networking_part1_sim.py`)
- **Cold HTTP/2 Edge Hit:** $30\text{ ms (DNS)} + 15\text{ ms (TCP)} + 15\text{ ms (TLS 1.3)} + 15\text{ ms (HTTP)} = \mathbf{75.0\text{ ms}}$
- **Cold HTTP/3 (QUIC) Edge Hit:** $30\text{ ms (DNS)} + 15\text{ ms (QUIC+TLS 1.3)} + 15\text{ ms (HTTP/3)} = \mathbf{60.0\text{ ms}}$
- **Cold HTTP/2 Origin Miss (no origin pooling):** $30\text{ ms (DNS)} + 30\text{ ms (Edge TCP+TLS)} + 300\text{ ms (Edge}\to\text{Origin TCP+TLS)} + 20\text{ ms (App)} + 15\text{ ms (Return)} = \mathbf{395.0\text{ ms}}$
- **Warm Edge -> Origin Miss (persistent connection pool):** $15\text{ ms (Edge)} + 150\text{ ms (Origin RTT)} + 20\text{ ms (App)} = \mathbf{185.0\text{ ms}}$

### Little's Law Concurrency Scaling
Assume 90% CDN hit rate ($W_{\text{hit}} = 20\text{ ms}$) and 10% origin miss ($W_{\text{miss}} = 200\text{ ms}$), giving weighted average $W_{\text{avg}} = 0.9(0.020) + 0.1(0.200) = 38.0\text{ ms}$:
- **1x (10,000 RPS):** $L = 10,000 \times 0.038 = \mathbf{380}$ concurrent in-flight requests.
- **10x (100,000 RPS):** $L = 100,000 \times 0.038 = \mathbf{3,800}$ concurrent in-flight requests.
- **100x (1,000,000 RPS):** $L = 1,000,000 \times 0.038 = \mathbf{38,000}$ concurrent in-flight requests.

If a cache miss storm drops hit rate from 90% to 0% ($W_{\text{avg}} \to 200\text{ ms}$ and rising under DB contention to $2\text{ s}$), at 100,000 RPS concurrency jumps from **3,800 to 200,000**, exhausting file descriptors and thread pools!

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)

| Load Tier | Bottleneck That Appears | Architectural Adaptation |
| :--- | :--- | :--- |
| **1x (Baseline)** | Origin round-trip latency for distant users | Single region + basic CDN for static assets; TLS termination at LB |
| **10x** | TLS handshake CPU, ephemeral port exhaustion, origin DB reads | Dedicated L4/L7 load balancers, HTTP/2 & HTTP/3 multiplexing, persistent edge-to-origin connection pools, Origin Shield |
| **100x** | Single-PoP bandwidth saturation, DNS TTL herds, origin miss storms | Global Anycast across 50+ PoPs, multi-region active-active origins, aggressive edge caching + stale-while-revalidate, edge rate limiting & load shedding |

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Flash Crowd (Cold Connections)** | Spike in p99 latency & CPU at edge | Millions of simultaneous TCP+TLS handshakes | HTTP/3 0-RTT/1-RTT, TLS session tickets, Anycast distribution |
| **Cache Stampede / Purge Storm** | Origin CPU 100%, 502/504 errors | 50+ edge PoPs miss on the same viral key simultaneously | Request coalescing + Origin Shield + `stale-while-revalidate` |
| **Retry Storm** | 3x–10x amplification of RPS during partial outage | Clients/SDKs retry failed requests immediately without backoff | Exponential backoff + full jitter, retry budgets (e.g., max 10% retries) |
| **Ephemeral Port Exhaustion** | `EADDRNOTAVAIL` between LB/Edge and Origin | Short-lived connections stuck in `TIME_WAIT` (60s) | Keep-alive persistent pools, HTTP/2 multiplexing, multiple VIPs/tuples |

---

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **Direct-to-Origin (No CDN)** | Simple architecture, zero cache staleness | High RTT for global users, origin absorbs all spikes & DDoS | Internal/enterprise apps in one region |
| **CDN + Single Origin** | Offloads 80–95% reads, absorbs L3/L4 DDoS | Write latency & cache misses still cross WAN to one region | Read-heavy global apps (media, SaaS, e-commerce) |
| **Multi-Region Active-Active + Anycast** | Lowest global write/miss latency, survives region loss | Complex data replication & conflict resolution | Global tier-1 apps requiring <100 ms writes & 99.99%+ SLA |

---

## 8. When to Use (and When NOT to Use)
- **Always map the full lifecycle** when designing any user-facing system with >1,000 RPS or global users.
- **Do NOT add multi-region active-active origins** prematurely if a single origin behind a well-tuned CDN + Origin Shield already meets your write-latency SLO.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why does a cold HTTPS request to a nearby CDN take 3–4 RTTs even though the payload is tiny?</summary>

- **Concise Answer:** Because DNS resolution (if uncached), TCP 3-way handshake, TLS handshake, and the HTTP request/response each consume round trips sequentially before data is rendered.
- **Go Deeper:** With HTTP/2 over TCP + TLS 1.3, TCP takes 1 RTT and TLS 1.3 takes 1 RTT (2 RTTs total after DNS). HTTP/3 over QUIC merges transport and TLS 1.3 into 1 RTT cold (0 RTT resumed).
- **Common Trap:** Forgetting DNS lookup time or claiming TLS 1.3 takes 2 RTTs (that was TLS 1.2).
</details>

<details>
<summary>2. [Intermediate] How does a persistent connection pool between the CDN Edge and Origin save 150–300 ms on cache misses?</summary>

- **Concise Answer:** It eliminates the TCP and TLS handshake RTTs across the long-haul WAN between the edge PoP and origin server.
- **Go Deeper:** A cold Edge-to-Origin handshake over a 150 ms transatlantic link costs 300 ms (2 RTTs) plus TCP slow-start ramp-up. A pre-warmed HTTP/2 or HTTP/1.1 keep-alive pool already has an open, congestion-window-warmed connection ready to send immediately.
- **Common Trap:** Assuming connection pooling only helps database connections, not Edge-to-Origin HTTP hops.
</details>

<details>
<summary>3. [Intermediate] During a 100x viral traffic spike, which layer in the request lifecycle fails first if unmitigated?</summary>

- **Concise Answer:** Usually the stateful Origin Database or unpooled Origin Compute, triggered by cache misses, connection exhaustion, or retry storms.
- **Go Deeper:** Edge PoPs and L4 load balancers scale horizontally to millions of packets/sec, but a 10% cache miss rate at 100x traffic sends 10x normal miss traffic to the origin. If origin latency rises, Little's Law ($L = \lambda W$) multiplies in-flight connections until thread/DB pools exhaust.
- **Common Trap:** Blaming network bandwidth first when connection state and DB locks saturate much earlier.
</details>

<details>
<summary>4. [Advanced] Why can aggressive client retries turn a 2-second origin blip into a 30-minute outage?</summary>

- **Concise Answer:** Synchronized retries multiply traffic (e.g., 3 retries = 4x load) right when the origin is already overloaded, preventing recovery—a metastable retry storm.
- **Go Deeper:** Without exponential backoff + jitter and server-side retry budgets, every timeout triggers immediate retries across all clients, keeping queues full even after the root cause clears.
- **Common Trap:** Saying "just increase timeouts"—longer timeouts hold connections open longer, worsening Little's Law concurrency exhaustion.
</details>

<details>
<summary>5. [Advanced] How does HTTP/3 (QUIC) change the cold-start request lifecycle on lossy mobile networks?</summary>

- **Concise Answer:** It reduces handshake latency to 1 RTT (0 RTT on resume), eliminates TCP head-of-line blocking across multiplexed streams, and survives Wi-Fi-to-cellular IP changes via Connection IDs.
- **Go Deeper:** In TCP, changing IP addresses breaks the 4-tuple and forces a full reconnect. QUIC identifies connections by a 64-bit Connection ID, enabling seamless connection migration.
- **Common Trap:** Assuming QUIC has zero head-of-line blocking *within* a single stream—ordered delivery still applies per stream, just not across independent streams.
</details>

---

## 10. Further Reading
- [Google SRE Book — Handling Overload (Ch. 21)](https://sre.google/sre-book/handling-overload/)
- [RFC 9114 — HTTP/3](https://www.rfc-editor.org/rfc/rfc9114)
- [RFC 9000 — QUIC Transport](https://www.rfc-editor.org/rfc/rfc9000)

---

**Navigation:** [Module Index](./README.md) | [Next: 01 DNS & Geo-Routing](./01-dns-and-geo-routing.md)
