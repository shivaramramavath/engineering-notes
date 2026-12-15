# Cloudflare: Anycast Edge and DDoS Mitigation (Real-World Case Study)

> How Cloudflare uses BGP Anycast across 300+ global PoPs, kernel-level XDP/eBPF packet dropping (L4Drop), and a memory-safe Rust proxy (Pingora) to absorb multi-terabit DDoS floods and tens of millions of HTTP requests per second.

| Metadata | Value |
| :--- | :--- |
| **Type** | Real-World Case Study |
| **Level** | Advanced |
| **Prerequisites** | [System Design Fundamentals](../../07-cs-fundamentals/system-design-fundamentals/README.md), [DevOps & Networking](../../04-devops/README.md) |
| **Time to Read** | 35–45 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [Requirements & Clarifying Questions](#1-requirements--clarifying-questions)
2. [Capacity Estimation (Worked Math)](#2-capacity-estimation-worked-math)
3. [API Design](#3-api-design)
4. [Data Model & Storage Choices](#4-data-model--storage-choices)
5. [High-Level Architecture & Request Flows](#5-high-level-architecture--request-flows)
6. [Deep Dives (Hardest Parts)](#6-deep-dives-hardest-parts)
7. [The Scaling Path (1x -> 10x -> 100x -> Multi-Region)](#7-the-scaling-path-1x---10x---100x---multi-region)
8. [Bottlenecks & Hot Spots](#8-bottlenecks--hot-spots)
9. [Handling Unexpected Traffic (Spikes, Storms & Degradation)](#9-handling-unexpected-traffic-spikes-storms--degradation)
10. [Failure Scenarios Table](#10-failure-scenarios-table)
11. [Consistency & Correctness Choices](#11-consistency--correctness-choices)
12. [Security & Abuse Prevention](#12-security--abuse-prevention)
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
1. **Global Anycast Ingress:** Route every user/packet to the topologically nearest healthy PoP without DNS-TTL lag.
2. **L3/L4 Volumetric DDoS Mitigation:** Drop multi-Tbps SYN floods, UDP amplification, and malformed packets at NIC/kernel wire speed before user-space proxies see them.
3. **L7 Reverse Proxy, WAF & Caching:** Terminate TLS 1.3 / HTTP/2 / HTTP/3 (QUIC), execute WAF rules & Workers, cache static/dynamic assets, and pool connections to origin servers via **Pingora**.
4. **Autonomous Rule Propagation:** Detect attacks globally/locally and push mitigation signatures to all 300+ PoPs within seconds.

### Non-Functional Requirements
- **Wire-Speed Packet Budget:** At `100 GbE` line rate (`148.81 Mpps` for 64B frames), per-packet CPU budget is **nanoseconds** (no `sk_buff` allocation or DRAM-heavy locks for dropped packets).
- **Proxy Overhead:** Added L7 proxy latency `< 5–10 ms` `p95` at edge.
- **Availability:** `99.99%+` global edge uptime (automatic BGP drain if a PoP fails).
- **Scale Target (Illustrative):** 300+ PoPs, 50M HTTP RPS avg, 150M RPS peak, 20+ Tbps volumetric DDoS resilience.

---

## 2. Capacity Estimation (Worked Math)

> All figures below are **OUR DESIGN** illustrative estimates verified in `E:\Learning\SD-scratch\verify_33_39.py`.

### Assumptions
- **L7 HTTP Traffic:** 50M RPS avg, 3x daily peak, 10x–100x L7 DDoS / flash crowd; `10 KB` avg response size
- **100GbE NIC Line Rate (64B Ethernet frame + 20B preamble/IFG = 84B):** $\frac{100 \times 10^9}{84 \times 8} = \mathbf{148.81\text{ Mpps}}$
- **Volumetric L3/L4 DDoS:** `20 Tbps` global attack

### QPS, Bandwidth & CPU Budget
| Metric | Average | 3x Daily Peak | 10x Spike | 100x / DDoS Spike |
| :--- | ---: | ---: | ---: | ---: |
| **L7 HTTP RPS** | `50,000,000` | `150,000,000` | `500,000,000` | `5,000,000,000` |
| **L7 Egress Bandwidth** | `4.10 Tbps` | `12.29 Tbps` | `40.96 Tbps` | (mitigated at edge) |
| **L3/L4 Volumetric Flood** | — | — | `2 Tbps` (`2.98 Bpps`) | `20 Tbps` (`29.76 Bpps`) |

- **Per-Packet CPU Budget (100GbE on 64-core server):**
  $$\text{Budget} = \frac{1}{148.81 \times 10^6\text{ s}^{-1}} \times 64\text{ cores} = \mathbf{430.1\text{ ns/packet/core}}$$
  Since a single DDR5 DRAM miss costs `70–100 ns` and Linux `sk_buff` allocation + socket lookup costs `1,000+ ns`, **L4 drops MUST happen in XDP (eBPF) using L1/L2-resident maps before `sk_buff` is ever allocated!**

---

## 3. API Design

```http
POST /client/v4/zones/{zone_id}/firewall/rules
  Body: { "filter": "ip.src in $attack_asns and http.request.uri.path eq \"/login\"", "action": "managed_challenge" }
  -> 201 Created { "rule_id": "fr_991", "propagation_sla_sec": 3 }

GET /client/v4/zones/{zone_id}/analytics/ddos
  -> 200 OK { "mitigated_pps": 142000000, "mitigated_bps": 980000000000 }
```

---

## 4. Data Model & Storage Choices

| Data | Store | Location | Why |
| :--- | :--- | :--- | :--- |
| **L3/L4 Drop Signatures** | **eBPF Per-CPU Hash/LPM Maps** | Linux Kernel (XDP) | Zero-lock, L1/L2 cache-friendly packet drops in `< 100 ns`. |
| **Zone Configs & WAF Rules** | **Quicksilver** (distributed edge KV) | Replicated to all 300+ PoPs | Sub-second global config push (`< 3s`) with local NVMe/RAM reads. |
| **Edge Asset Cache** | Tiered RAM + NVMe SSD per PoP | Local PoP + Tiered Cache | Absorbs 90%+ of static/cacheable origin reads; zero cross-PoP cache chatter. |
| **Flow & Attack Telemetry** | Sampled sFlow / eBPF RingBuf -> ClickHouse | Regional/Central Control Plane | Real-time anomaly detection without slowing the data path. |

---

## 5. High-Level Architecture & Request Flows

```mermaid
flowchart LR
    U["Users + Botnets"] -->|"BGP Anycast"| POP["Nearest Edge PoP"]
    POP --> ECMP["ECMP Router + Unimog L4 LB"]
    ECMP --> XDP["XDP / L4Drop (eBPF Kernel)"]
    XDP -->|"Drop Flood (ns)"| DRP["XDP_DROP"]
    XDP -->|"Clean L7 TCP/QUIC"| PNG["Pingora Rust Proxy + WAF"]
    PNG -->|"Cache Hit"| CCH["RAM / NVMe Cache"]
    PNG -->|"Cache Miss / Pooled"| ORG["Origin Server"]
    XDP -.->|"Sampled Flows"| CTL["Autonomous DDoS Control"]
    CTL -.->|"Push Rules (< 3s)"| XDP
```
*Legend: BGP Anycast absorbs traffic at the nearest PoP; XDP/L4Drop discards L3/L4 floods in-kernel before Pingora handles TLS, WAF, caching, and origin connection pooling.*

---

## 6. Deep Dives (Hardest Parts)

### Deep Dive 1: BGP Anycast & Homogeneous PoP Architecture
Why don't traditional centralized "scrubbing centers" work at `20 Tbps`? Routing all traffic to 3–5 scrubbing centers creates massive bandwidth choke points and adds 50–150 ms latency.
- **Every PoP Runs Everything:** Cloudflare announces the **same IP prefixes via BGP Anycast** from all 300+ PoPs globally. Attack traffic from a compromised botnet in Brazil hits São Paulo; botnets in Germany hit Frankfurt. Every PoP runs the full stack (XDP -> Unimog -> Pingora -> Workers), naturally **diluting a 20 Tbps global attack** across 300+ cities (~66 Gbps/PoP avg!).
- **BGP Traffic Engineering:** If one PoP gets overwhelmed by a localized attack or fiber cut, Cloudflare adjusts BGP `AS-PATH` prepending or withdraws the prefix in seconds, shifting traffic cleanly to neighboring PoPs.

### Deep Dive 2: XDP / L4Drop — Dropping Packets Before Linux Sees Them
Standard `iptables` / `nftables` run *after* the kernel allocates an `sk_buff` and traverses the network stack—collapsing at ~2–5 Mpps per server.
- **XDP (eXpress Data Path):** Hooks an eBPF program directly into the **NIC driver's RX ring buffer**, executing before `sk_buff` allocation.
- **L4Drop:** Compiles dynamic DDoS signatures (e.g., specific UDP payload lengths, DNS/NTP amplification ports, invalid TCP flags, BPF-bytecode filters) into eBPF programs. Malicious packets return `XDP_DROP` in `< 100 ns`—allowing a single commodity server to drop **tens of millions of packets per second** while legitimate SSH/HTTP traffic flows untouched to user space.

### Deep Dive 3: Pingora — Replacing NGINX with Memory-Safe Rust
As Cloudflare scaled past tens of millions of RPS, multi-process C proxies (NGINX) suffered from: (1) memory safety risks, (2) inability to share connection pools and caches across worker processes, and (3) rigid event-loop bottlenecks.
- **Pingora (Rust + Tokio):** Multi-threaded async architecture where **all threads share connection pools** to origin servers (dramatically improving TLS session reuse and cutting origin TCP handshakes by > 3x), reducing CPU and memory footprint by **~70%** vs. legacy NGINX while eliminating buffer-overflow CVEs.

---

## 7. The Scaling Path (1x -> 10x -> 100x -> Multi-Region)

| Stage | Traffic Scale | Key Architectural Shift |
| :--- | :--- | :--- |
| **1x (Baseline)** | `50M RPS` | 300+ Anycast PoPs, ECMP + Unimog L4 LB, XDP/L4Drop, Pingora L7 proxy. |
| **10x** | `500M RPS` | **Tiered Cache** (upper-tier PoPs shield origin from 300+ edge PoPs); **0-RTT QUIC / HTTP/3**; per-CPU eBPF maps to eliminate cross-core cache-line bouncing. |
| **100x / 20+ Tbps** | `5B RPS / 20 Tbps` | **NIC hardware offload** (programming drop rules onto SmartNICs); autonomous edge-local DDoS mitigation (each PoP drops floods autonomously in `< 1s` without waiting for central control plane). |
| **Multi-Region** | Global | **Inherently multi-region by design** via BGP Anycast + global Quicksilver KV replication; zero single-region dependency for the data plane. |

---

## 8. Bottlenecks & Hot Spots

1. **Localized Anycast Flood (Single-City Botnet):** If an attacker's botnet is concentrated in one region (e.g., 5 Tbps hitting Frankfurt alone), BGP Anycast funnels all 5 Tbps into that single PoP.
2. **Origin Server Collapse on Cache-Busting L7 Attack:** Attackers send valid-looking HTTPS `GET /search?rand=981234` requests that bypass CDN cache and slam the customer's small origin DB.
3. **TLS Handshake CPU Exhaustion:** Millions of new TCP+TLS connections/sec (`SYN` + `ClientHello` floods) can saturate user-space crypto CPU if not rate-limited or offloaded.

---

## 9. Handling Unexpected Traffic (Spikes, Storms & Degradation)

### 10x & 100x Spike / Attack Simulation (`simulation, illustrative`)
- **Scenario:** A `20 Tbps` (`29.76 Bpps`) L3/L4 flood + `100M RPS` L7 cache-busting HTTP flood targets a major e-commerce/news customer.
- **Without Protection:** Linux kernel `ksoftirqd` hits 100% CPU allocating `sk_buff`s -> legitimate packets drop at NIC -> Pingora worker threads stall waiting on origin timeouts -> entire PoP goes dark.
- **With Protection:**
  1. **Autonomous Edge Mitigation (`dosd`):** Within `1–3s`, local PoP sampling detects the anomalous packet/TLS/URI fingerprint and injects an eBPF rule into **XDP/L4Drop** (drops `29.76 Bpps` at wire speed) and a **Pingora WAF challenge** (`JS/Turnstile` or `429`) for the cache-busting URI.
  2. **Graceful Degradation Ladder:**
     - *10x:* Activate **Stale-While-Error / Always Online** (serve expired cached pages if origin returns `5xx` or times out); enable **Request Coalescing (Collapsed Forwarding)** in Pingora so 10,000 concurrent cache misses for `/index.html` send **1** request to origin.
     - *100x:* Engage **Under Attack Mode** (cryptographic proof-of-work / Turnstile challenge at edge before touching origin); drop non-essential telemetry sampling (`1:1000 -> 1:100,000`); shed BGP Anycast traffic from saturated PoP via `AS-PATH` prepending to neighboring PoPs with spare headroom.

---

## 10. Failure Scenarios Table

| Failure | Impact | Detection | Mitigation & Recovery |
| :--- | :--- | :--- | :--- |
| **Single Edge PoP Saturated / Dark** | Local users see packet loss | Synthetic probes + BGP telemetry | Withdraw BGP Anycast prefix for that PoP (`< 5s`); Internet BGP automatically routes users to next-nearest PoP. |
| **Central Control Plane Unreachable** | Cannot push new dashboard rules | PoP control-plane heartbeat | **Fail-open / Autonomous Data Plane:** All 300+ PoPs continue serving Quicksilver cached rules and running local `dosd` DDoS detection indefinitely. |
| **Origin Server Melts Down** | Cache misses return `502/504` | Origin healthcheck / 5xx spike | Pingora serves **Stale-If-Error** from edge NVMe cache and trips origin circuit breaker. |
| **Bad WAF/eBPF Rule Push** | False-positive blocking of valid traffic | Canary PoP error spike | Staged rollout (canary PoP -> 10% -> 100%) + instant Quicksilver version rollback in `< 3s`. |

---

## 11. Consistency & Correctness Choices

- **Data Plane (Packet/HTTP Routing):** **Zero central coordination** (each PoP acts autonomously on local Quicksilver state).
- **Control Plane (WAF/DNS/DDoS Rules):** **Eventual consistency** (`1–3s` global propagation via Quicksilver) with monotonic version numbers so PoPs never apply out-of-order stale configs.
- **Rate-Limiting Counters:** **PoP-local approximate counters** (or async gossip for global quotas)—never block an HTTP request waiting on a cross-continent Redis lock!

---

## 12. Security & Abuse Prevention

- **SYN Cookies & XDP SYN-Proxy:** Mitigate massive SYN floods without maintaining per-connection state tables in kernel memory.
- **JA3/JA4 TLS Fingerprinting & Bot Management:** Identify headless scrapers pretending to be Chrome by inspecting TLS cipher suites, ALPN, and HTTP/2 frame ordering inside Pingora before forwarding to origin.
- **Memory Safety:** Replacing C/C++ proxy code with **Rust (Pingora)** eliminates entire classes of edge RCE/Heartbleed-style memory corruption vulnerabilities.

---

## 13. Observability & SLOs

- **SLOs:** Edge Availability `99.99%+`; Added Edge Proxy Latency `p95 < 10 ms`; DDoS Detection-to-Mitigation `< 3 s`.
- **Key Metrics:** `XDP_DROP` packets/sec, `ksoftirqd` CPU %, Pingora origin connection-pool reuse ratio, cache hit ratio, and BGP route-flap rate.

---

## 14. Cost & Efficiency

- **Pingora 70% CPU Reduction:** Moving from NGINX to multi-threaded Rust Pingora saved massive server fleet capacity across 300+ PoPs while improving origin connection reuse.
- **XDP vs. Dedicated Scrubbing Hardware:** Dropping Tbps floods in software on commodity Linux NICs via XDP/eBPF eliminates expensive proprietary hardware scrubbing appliances (`Magic Transit`).

---

## 15. Trade-Offs & Alternatives

| Decision | Chosen Approach | Alternative | Trade-Off |
| :--- | :--- | :--- | :--- |
| **Ingress Routing** | **BGP Anycast** (homogeneous PoPs) | GeoDNS + centralized scrubbing centers | Harder to debug asymmetric BGP paths, but zero DNS-TTL lag and massive distributed DDoS absorption. |
| **L4 Mitigation** | **XDP / eBPF (L4Drop)** in kernel | `iptables` or user-space DPDK | XDP keeps standard Linux networking stack intact for clean packets (unlike DPDK) while dropping floods at wire speed. |
| **L7 Proxy** | Custom Rust **Pingora** | NGINX / Envoy (C/C++) | High upfront engineering cost, but memory safety, shared connection pools, and 70% lower CPU. |

---

## 16. Curveball Follow-Up Questions

<details>
<summary>1. Doesn't BGP Anycast break stateful TCP connections if Internet routing flaps mid-stream?</summary>

- In practice, BGP routes are stable over the lifetime of most HTTP requests, and for long-lived connections, **consistent hashing inside the PoP (Unimog)** ensures packets land on the same server. If an inter-PoP BGP flap *does* occur, QUIC (HTTP/3) handles IP/path migration natively via Connection IDs, and TCP clients reconnect cleanly to the new PoP.

</details>

<details>
<summary>2. Why use XDP instead of DPDK for DDoS mitigation?</summary>

- **DPDK** bypasses the Linux kernel completely, meaning you have to reimplement TCP/IP, routing, and tooling in user space (or use complex KNI interfaces). **XDP** runs inside the Linux kernel *before* `sk_buff` allocation: malicious packets are dropped (`XDP_DROP`), while legitimate packets pass (`XDP_PASS`) straight into the battle-tested Linux TCP/QUIC stack.

</details>

<details>
<summary>3. How do you mitigate a "cache-busting" L7 attack where every URL has a random query string (`?rand=12345`)?</summary>

- First, configure cache keys to **ignore unknown query parameters** (Cache Key Normalization) so `?rand=12345` still hits the cached `/page`! Second, if the attack targets uncacheable endpoints (`/api/login`), Pingora's WAF scores TLS/HTTP2 fingerprints (JA4) + ASN velocity and issues a **Turnstile/JS challenge** or `429` at the edge.

</details>

<details>
<summary>4. What is "Collapsed Forwarding" (Request Coalescing) and why is it critical during spikes?</summary>

- If 50,000 users simultaneously request an uncached or newly expired `/breaking-news` page, Pingora's cache layer holds 49,999 requests and sends **only 1** request to the origin, streaming the single origin response to all 50,000 clients simultaneously. This prevents origin thundering herds.

</details>

<details>
<summary>5. How does a PoP enforce rate limits if an attacker hits 10 different Anycast PoPs?</summary>

- Each PoP enforces local rate limits independently (zero cross-continent latency). For global distributed botnets, each PoP streams lightweight sampled counters to the control plane, which pushes a global eBPF/WAF block rule via **Quicksilver** in `< 3s` once the aggregate threshold is crossed.

</details>

---

## 17. Strong vs Weak Interview Answer

- **Weak Answer:** "Put an AWS ALB in front of NGINX, add Cloudflare CDN, and block bad IPs in `iptables`." (`iptables` collapses at ~2 Mpps; single-region ALB cannot absorb 20 Tbps; lacks BGP Anycast and collapsed forwarding.)
- **Strong Answer:** Explains **BGP Anycast** across homogeneous PoPs, **Unimog** L4 load balancing, **XDP/eBPF (`L4Drop`)** wire-speed packet dropping (`< 430 ns/pkt` budget) before `sk_buff` allocation, **Pingora** Rust L7 proxy with shared connection pools & collapsed forwarding, and **autonomous edge control (`Quicksilver` + `dosd`)** surviving control-plane partitions.

---

## 18. DOCUMENTED / INFERRED / OUR DESIGN

| Category | Details |
| :--- | :--- |
| **DOCUMENTED** | - **BGP Anycast** across 300+ global cities + **Magic Transit** network-layer protection (Cloudflare Blog, *Magic Transit* / *Anycast*, 2019–2024; [Cloudflare Blog](https://blog.cloudflare.com/)).<br>- **L4Drop** built on **XDP / eBPF** to drop volumetric floods before `sk_buff` allocation (Cloudflare Blog, *L4Drop: XDP DDoS Mitigations*, 2018).<br>- **Pingora** open-source memory-safe Rust proxy replacing NGINX (~70% CPU reduction, shared connection pools) (Cloudflare Blog, 2022–2024; [GitHub](https://github.com/cloudflare/pingora)).<br>- **Unimog** L4 load balancer and **Quicksilver** global edge KV store (Cloudflare Blog). |
| **INFERRED** | - Specific `100GbE` 64-core per-packet nanosecond budget derivation (`430.1 ns`) and exact `dosd` sampling/canary rollback thresholds. |
| **OUR DESIGN** | - Complete illustrative capacity math (`50M` avg / `5B` 100x HTTP RPS, `4.10 Tbps` avg L7 egress, `20 Tbps` / `29.76 Bpps` flood), API contracts, and 10x/100x degradation ladder. |

---

## 19. Sources & Further Reading
- [Cloudflare Blog: L4Drop — XDP DDoS Mitigations (2018)](https://blog.cloudflare.com/l4drop-xdp-ebpf-based-ddos-mitigations/)
- [Cloudflare Blog: How we built Pingora, the proxy that connects Cloudflare to the Internet (2022)](https://blog.cloudflare.com/how-we-built-pingora-the-proxy-that-connects-cloudflare-to-the-internet/)
- [Pingora Open-Source Repository](https://github.com/cloudflare/pingora)

---

**Navigation:** [Prev: 38 ChatGPT LLM Serving & RAG at Scale](./38-chatgpt-llm-serving-and-rag-at-scale.md) | [Module Index](./README.md) | [Next: 10 Classic Design Problems](../10-classic-design-problems/README.md)
