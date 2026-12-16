# HAProxy & L4 Load Balancing (Component Deep Dive)

> Ultra-fast L4/L7 TCP proxy and kernel/XDP-level load-balancing patterns (DSR, Maglev consistent hashing) built for millions of concurrent connections and multi-million PPS spikes.

| Metadata | Value |
| :--- | :--- |
| **Category** | Networking |
| **Level** | Intermediate |
| **Prerequisites** | [Load Balancing & Proxies](../01-networking-and-edge/02-load-balancing-and-proxies.md), [DNS, Anycast & Geo-Routing](../01-networking-and-edge/01-dns-anycast-and-geo-routing.md) |
| **Time to Read** | 25–30 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [What It Is & The Problem It Solves](#1-what-it-is--the-problem-it-solves)
2. [How It Works Inside](#2-how-it-works-inside)
3. [Key Configuration & Design Decisions](#3-key-configuration--design-decisions)
4. [Scaling Behaviour (Where It Scales & Where It Stops)](#4-scaling-behaviour-where-it-scales--where-it-stops)
5. [Failure Modes & How to Survive Them](#5-failure-modes--how-to-survive-them)
6. [Behaviour Under Traffic Spikes](#6-behaviour-under-traffic-spikes)
7. [Trade-Offs & Alternatives](#7-trade-offs--alternatives)
8. [When to Use (and When NOT to Use)](#8-when-to-use-and-when-not-to-use)
9. [Typical Technologies, Monitoring Signals & Cost Notes](#9-typical-technologies-monitoring-signals--cost-notes)
10. [Interview Questions](#10-interview-questions)
11. [Further Reading](#11-further-reading)

---

## 1. What It Is & The Problem It Solves

**L4 Load Balancing** distributes raw TCP/UDP packets or streams based on the 5-tuple (`src_ip, src_port, dst_ip, dst_port, proto`) without parsing HTTP headers. **HAProxy** is the gold-standard open-source software load balancer supporting both **L4 (TCP)** and **L7 (HTTP)** modes, while **IPVS / eBPF / Maglev** handle stateless packet-level L4 forwarding at line rate.

Why L4 matters:
- **Throughput & Latency:** L4 does not terminate TLS or parse HTTP payloads, cutting CPU per packet by an order of magnitude.
- **Asymmetric Bandwidth (DSR):** In video, file download, or CDN origin tiers, responses are 10–100x larger than requests. **Direct Server Return (DSR)** lets backends reply directly to clients, bypassing the load balancer on the egress path.

---

## 2. How It Works Inside

```mermaid
flowchart LR
    Client["Client"] -->|"SYN / Request"| Anycast["BGP Anycast / ECMP"]
    Anycast --> L4["L4 LB (HAProxy / Maglev / IPVS)"]
    L4 -->|"DSR: IPIP / MAC Rewrite"| B1["Backend 1 (VIP on lo)"]
    L4 -->|"DSR: IPIP / MAC Rewrite"| B2["Backend 2 (VIP on lo)"]
    B1 -->|"Direct Response (Bypass LB)"| Client
    B2 -->|"Direct Response (Bypass LB)"| Client
```

*Legend: Inbound packets hit ECMP/L4 LB; in DSR mode, backends hold the VIP on loopback and send outbound responses directly to the client.*

### Core Mechanics
1. **HAProxy Architecture:** Uses a single-process, multi-threaded event loop (`nbthread`) with shared **stick tables** (in-memory key-value tables for rate limiting, DDoS tracking, and session persistence synchronized via `peers` protocol).
2. **Linux `splice()` Zero-Copy:** In L4 TCP mode, HAProxy can use `splice()` to move bytes between client and server socket buffers inside the kernel without copying into user space.
3. **Maglev Consistent Hashing (Google NSDI 2016):** Stateless L4 load balancers behind **ECMP** (Equal-Cost Multi-Path) routers need every LB node to map a packet's 5-tuple to the *same* backend without sharing connection state. Maglev builds a deterministic lookup table (size $M$, prime e.g. `65537`) via permutation preferences so backend additions/removals disrupt only $\approx 1/N$ of flows.
4. **Direct Server Return (DSR):** The L4 LB forwards packets to a backend by rewriting the destination MAC (L2 DSR) or wrapping in IPIP/GRE (L3 DSR). The backend has the Virtual IP (VIP) configured on its `lo` interface (with ARP suppressed) and replies straight to the internet gateway.

---

## 3. Key Configuration & Design Decisions

| Decision | Option A | Option B | Guidance |
| :--- | :--- | :--- | :--- |
| **Forwarding Mode** | **NAT / Reverse Proxy** (HAProxy L4/L7) | **DSR** (IPVS / Katran / Maglev) | Use NAT for simplicity & TLS termination; use DSR for egress-heavy media/CDN |
| **Hashing** | Round-robin / `leastconn` | **Maglev** consistent hash | Use `leastconn` on stateful proxies; use **Maglev** behind ECMP for stateless L4 |
| **Health Checks** | Aggressive (100 ms interval) | Jittered + passive fallback (`observe layer4`) | Aggressive checks across 1,000 backends cause **health-check storms** |
| **Connection Draining** | Hard close on deploy | `graceful` / `on-marked-down shutdown-sessions` | Drain active TCP flows for 30–60s during rolling deploys |

---

## 4. Scaling Behaviour (Where It Scales & Where It Stops)

### Tuning & Sizing Math
- **Packet Rate (PPS) Bottleneck:** Network equipment and NICs bottleneck on **packets per second (PPS)** before Gbps.
  - A **10M SYN packets/sec** flood at 64 bytes/packet is only:
    $$\frac{10^7 \times 64 \times 8}{10^9} = 5.12\text{ Gbps}$$
    yet it will crush a standard kernel TCP stack (`conntrack` table lock contention) unless handled in **XDP/eBPF** or **SYN cookies**.
- **Conntrack Exhaustion:** Linux `nf_conntrack_max` defaults to ~65K–262K entries; each entry consumes ~320 bytes. At 5M concurrent flows, `conntrack` alone needs ~1.6 GiB RAM and suffers hash-bucket contention—bypass `conntrack` with `NOTRACK` or XDP for high-PPS L4 LBs.
- **Where It Stops Scaling:**
  1. **Single-NIC Bandwidth / Interrupts:** A single HAProxy VM saturates at ~10–40 Gbps or ~1–2M PPS depending on NIC RSS queues and TLS usage. Fix: **BGP Anycast + ECMP** across a fleet of stateless L4 LBs (e.g., Facebook Katran / Google Maglev) feeding L7 proxies (HAProxy/Envoy).

---

## 5. Failure Modes & How to Survive Them

| Failure Mode | Root Cause | Mitigation |
| :--- | :--- | :--- |
| **ECMP Reshuffle Storm** | Adding/removing an L4 LB changes ECMP 5-tuple hash, breaking stateful TCP connections | Run stateless L4 LBs with **Maglev** + **connection tracking sync** (or terminate TCP at L7 behind L4) |
| **Health-Check Thundering Herd** | 100 LB nodes × 500 backends × 10 Hz checks = 500K checks/sec; or all LBs mark backends down during a brief GC pause | Use **passive health checks**, **jittered intervals**, and **slow-start** (`slowstart 30s`) on recovery |
| **Keep-Alive / Ephemeral Port Exhaustion** | HAProxy in NAT mode exhausts `ip_local_port_range` (~28K ports) to a single backend `IP:port` | Bind multiple source IPs (`source 0.0.0.0 usesrc` or IP pool) or scale backend VIPs/ports |
| **SYN Flood** | Half-open TCP connections fill `tcp_max_syn_backlog` | Enable `tcp_syncookies = 1`, raise `somaxconn`, drop invalid SYNs at **XDP/eBPF** |

---

## 6. Behaviour Under Traffic Spikes

- **10x Load (Flash Crowd):**
  - HAProxy L4 `splice()` handles 10x bandwidth with minimal CPU jump; `maxconn` queues excess connections in kernel/HAProxy rather than crashing backends.
  - **Stick tables** track per-IP connection rate and tarpit or reject abusive clients in microseconds.
- **100x Load (Viral Spike / DDoS / Live Event):**
  - Kernel TCP stack and `conntrack` become the bottleneck.
  - **Two-Tier Edge Architecture:** Put **stateless XDP/Maglev L4 LBs** at the edge (absorbing 100x SYN/UDP floods and spreading flows via ECMP) in front of an autoscaling tier of **HAProxy/Envoy L7 proxies**.
  - **Graceful Degradation:** HAProxy `be_conn` / `queue` limits shed excess requests with `503` at the edge instead of letting backend DBs/APIs collapse under cascading timeouts.

---

## 7. Trade-Offs & Alternatives

| Approach | Strengths | Weaknesses |
| :--- | :--- | :--- |
| **HAProxy (L4/L7)** | Stick tables, zero-copy `splice()`, mature queueing (`maxconn`), low RAM | Single-node NIC limit without ECMP; not XDP-line-rate for 10M+ PPS |
| **IPVS / Katran (eBPF/XDP)** | Line-rate 10–100 Gbps, DSR support, bypasses `conntrack` | No L7 routing, no TLS termination, harder to debug |
| **Cloud NLB (AWS NLB)** | Managed multi-AZ L4, preserves client IP, millions of RPS | Less fine-grained L7/stick-table control than self-managed HAProxy |

---

## 8. When to Use (and When NOT to Use)

- **Use HAProxy** when you need high-throughput L4/L7 proxying, **connection queueing (`maxconn`)** to protect fragile backends (like databases), or **stick-table** rate limiting.
- **Use XDP/Maglev L4 + DSR** at the outermost edge of large datacenters or egress-heavy video/CDN platforms.
- **Do NOT use L4-only LB** when you need HTTP path routing, gRPC load balancing (L4 pins a long-lived HTTP/2 TCP connection to *one* backend!), or JWT auth—use L7 (Envoy/NGINX/HAProxy HTTP mode).

---

## 9. Typical Technologies, Monitoring Signals & Cost Notes

- **Ecosystem:** HAProxy, Linux IPVS, Facebook Katran (XDP), Google Maglev, AWS NLB, MetalLB / Cilium L4LB.
- **Key Metrics:** `scur` (current sessions), `qcur` (queued requests), `ereq`/`econ` (connection errors), NIC `rx_dropped` / `softnet_stat` drops, `nf_conntrack_count / nf_conntrack_max`.
- **Cost Notes:** Offloading egress traffic via **DSR** eliminates paying for 2x load-balancer bandwidth on cloud/inter-rack links.

---

## 10. Interview Questions

<details>
<summary>1. Why does L4 load balancing fail to balance gRPC or HTTP/2 traffic?</summary>

HTTP/2 and gRPC multiplex thousands of RPCs over a **single long-lived TCP connection**. An L4 load balancer only routes at TCP connection setup—so all RPCs from a client stay pinned to one backend pod until the TCP connection closes. You need **L7 load balancing** (Envoy/NGINX/HAProxy HTTP/2) to distribute individual streams.
</details>

<details>
<summary>2. How does Maglev consistent hashing survive ECMP load-balancer node failures without shared state?</summary>

Each Maglev node independently computes the exact same prime-sized lookup table (`65,537` entries) from the ordered list of healthy backends. Because the mapping is deterministic per 5-tuple, if ECMP shifts a flow to a different Maglev node, that node still forwards packets to the **same backend** (unless the backend set itself changed, which disrupts only $\approx 1/N$ flows).
</details>

<details>
<summary>3. Explain Direct Server Return (DSR) and when it is worth the operational complexity.</summary>

In DSR, inbound requests hit the L4 LB, which forwards them to backends (via MAC rewrite or IPIP) without SNAT. Backends configure the VIP on loopback (`lo`, ARP disabled) and send responses directly to the client. It is worth the complexity for **egress-heavy workloads** (video streaming, CDN origins, large file downloads) where outbound traffic is 10–100x inbound.
</details>

<details>
<summary>4. Why can `nf_conntrack` become a silent killer during a 100x traffic spike?</summary>

Stateful firewalls and NAT use `nf_conntrack` to track every flow. Under a SYN flood or 100x connection spike, the table fills (`nf_conntrack: table full, dropping packet`), dropping legitimate traffic even when CPU and bandwidth look fine. Mitigation: `NOTRACK` for stateless VIPs, XDP/eBPF bypass, or tuning `nf_conntrack_max`.
</details>

<details>
<summary>5. How does HAProxy's `maxconn` per server protect a database or legacy API during a spike?</summary>

Setting `server db1 ... maxconn 50` caps concurrent connections to the backend and holds excess requests in HAProxy's lightweight user-space queue (`timeout queue`) instead of letting the backend thrash on context switches or locks.
</details>

---

## 11. Further Reading
- [Maglev: A Fast and Reliable Software Network Load Balancer (Google, NSDI 2016)](https://research.google/pubs/maglev-a-fast-and-reliable-software-network-load-balancer/)
- [HAProxy Architecture & Performance Tuning](https://www.haproxy.com/blog/haproxy-forwards-over-2-million-http-requests-per-second-on-a-single-aws-arm-instance)
- [Cloudflare — How to Drop 10 Million Packets Per Second with XDP](https://blog.cloudflare.com/how-to-drop-10-million-packets/)

---

**Navigation:** [Prev: 00 NGINX & Envoy](./00-nginx-and-envoy.md) | [Module Index](./README.md) | [Next: 02 Redis & Valkey](./02-redis-and-valkey.md)
