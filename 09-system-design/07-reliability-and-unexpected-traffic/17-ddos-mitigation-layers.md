# DDoS Mitigation Layers (System Design Pattern)

> Surviving volumetric L3/L4 floods and L7 application-layer bot storms requires shedding malicious traffic as far from the origin as possible—at BGP Anycast edges, stateless scrubbing centers, and edge WAFs—before it consumes stateful kernel sockets or application CPU.

| Metadata | Value |
| :--- | :--- |
| **Category** | Reliability / Unexpected Traffic |
| **Level** | Intermediate–Advanced |
| **Prerequisites** | [Module Index](./README.md), [Networking Fundamentals](../../07-cs-fundamentals/system-design-fundamentals/README.md) |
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

During a Distributed Denial of Service (DDoS) attack or a massive malicious bot flood, traffic jumps **10x to 100x+** within seconds. Unlike organic flash crowds, DDoS traffic is specifically crafted to exhaust bottlenecks at different OSI layers:

- **L3/L4 Volumetric Floods (UDP amplification, ICMP, GRE):** Saturate the physical network pipe (`10 Gbps`–`100+ Gbps`) before packets even reach your load balancer.
- **L4 State Exhaustion (SYN Floods):** Spoofed TCP `SYN` packets fill the OS kernel's half-open `SYN` backlog (`tcp_max_syn_backlog`) in milliseconds, blocking legitimate new connections even when CPU and bandwidth are idle.
- **L7 Application Floods (HTTP GET/POST floods):** Valid TLS connections hit expensive endpoints (`/search`, `/login`, `/api/checkout`) that trigger database queries or bcrypt hashing, exhausting origin CPU and DB connections with relatively little bandwidth.

---

## 2. Forces & Constraints

| Force | Tension |
| :--- | :--- |
| **False Positives vs. Origin Survival** | Aggressive rate limits or strict challenges block bots fast, but can lock out legitimate users behind shared corporate/carrier NATs (CGNAT). |
| **Bandwidth Absorption vs. Latency** | Routing all traffic through a centralized scrubbing center cleans L3/L4 floods, but adds network detours (`+10–50 ms`); Anycast edge scrubbing avoids detours. |
| **Stateless Speed vs. L7 Accuracy** | Kernel XDP/eBPF and SYN cookies drop millions of packets/sec with near-zero memory, but cannot inspect encrypted HTTP payloads without TLS termination. |
| **Origin Concealment vs. Direct Access** | If attackers discover the origin's raw IP address, they bypass the CDN/WAF completely. |

---

## 3. The Pattern & Diagram

DDoS mitigation uses **layered filtering** so each layer eliminates cheap-to-generate attack traffic before it reaches more expensive stateful tiers:

1. **Layer 1 — Anycast + BGP Flowspec / Scrubbing:** Advertises the same IP prefix from dozens of global PoPs so volumetric floods dilute across edges rather than hitting one datacenter.
2. **Layer 2 — L3/L4 Stateless Drop & SYN Cookies:** eBPF/XDP drops malformed/amplification packets at the NIC driver; **SYN cookies** encode connection state into the TCP initial sequence number (`ISN`), eliminating half-open state allocation.
3. **Layer 3 — L7 Edge TLS Termination, CDN & WAF:** Terminates TLS at the edge, serves cached responses, and runs JA3/JA4 TLS fingerprinting, rate limiting, and JS/Turnstile/Managed challenges against bot floods.
4. **Layer 4 — Origin Shield & IP Allowlisting:** Origin firewalls drop all public ingress except the CDN/WAF IP ranges (or mTLS-authenticated edge tunnels).

```mermaid
flowchart LR
    Attacker["Botnet + Users (100x Flood)"] --> Anycast["BGP Anycast Edge PoPs"]
    Anycast -->|"L3/L4 Drop + SYN Cookies (eBPF/XDP)"| Scrub["Stateless Scrubbing"]
    Scrub -->|"L7 TLS + WAF + Bot Challenge"| Edge["CDN Cache & Rate Limiter"]
    Edge -->|"80-95% Absorbed / Blocked"| Blocked["Dropped (429 / 403 / Drop)"]
    Edge -->|"mTLS / IP Allowlist Only"| Origin["Origin Load Balancer & App"]
```

**Legend:** Traffic is progressively filtered from left to right. Any attacker attempting to hit the Origin IP directly is dropped at the Origin firewall.

---

## 4. Step-by-Step Flow

1. **Anycast Dispersion:** Global BGP Anycast routes each attacker's packets to the nearest edge PoP, spreading a `1 Tbps` volumetric flood across 50+ PoPs instead of saturating one region's uplink.
2. **XDP/eBPF Packet Filtering:** At the edge NIC driver, stateless XDP programs drop known UDP amplification ports (e.g., DNS, NTP, Memcached reflection) and invalid packet flags at wire speed.
3. **SYN Cookie Handshake:** When the SYN queue fills under a SYN flood, the kernel stops allocating `request_sock` structs. Instead, it replies with `SYN-ACK` whose `ISN` is a cryptographic hash of `(src_ip, src_port, dst_ip, dst_port, timestamp, MSS, secret)`. Only if the client returns a valid `ACK` (proving IP ownership) does the kernel allocate socket memory.
4. **L7 Bot Detection & Challenges:** At the edge proxy, requests are scored using IP reputation, ASN, JA3/JA4 TLS fingerprint, and behavioral rate limits. Suspicious spikes receive a lightweight cryptographic/JS challenge or `429 Too Many Requests` without touching the origin.
5. **CDN Cache & Origin Protection:** Cacheable `GET` requests are served from edge memory. Only clean, uncached requests traverse an authenticated mTLS/allowlisted tunnel to the origin.

---

## 5. Worked Simulation / Numbers & Behaviour Under Traffic Spikes

*(Simulation, illustrative — verified via Python model in `E:\Learning\SD-scratch\sim_part3.py`)*

**Baseline Assumptions (`1x`):**
- Normal traffic: `5,000 RPS` (`1x`).
- Origin capacity: `15,000 RPS` max (each origin request consumes ~`10 ms` CPU across app + DB).
- Kernel SYN backlog (without SYN cookies): `4,096` entries.

| Attack / Spike Regime | Without Layered Mitigation | With Layered Mitigation (Anycast + SYN Cookies + WAF + CDN) |
| :--- | :--- | :--- |
| **10x SYN Flood (`100,000 SYN/sec`)** | `4,096`-entry SYN backlog fills in **`40.96 ms`**. All legitimate new TCP handshakes time out. | SYN cookies allocate **0 bytes** on `SYN`; `100,000 SYN/s` handled statelessly at edge; legitimate `ACK`s complete normally. |
| **10x Flash Crowd (`50,000 RPS` legit)** | Origin (`15,000 RPS` cap) saturates `3.3x`, triggering timeouts and retry storms. | CDN absorbs `80%` (`40,000 RPS`) of cacheable reads → **`10,000 RPS`** reaches origin (`66.7%` utilization — healthy). |
| **100x L7 Bot Flood (`500,000 RPS`: `450k` bots + `50k` legit)** | Origin crushed `33x` over capacity; DB connections exhausted in seconds. | WAF blocks `99%` of bots (`445,500 RPS` dropped, `4,500` bypass); CDN caches `80%` of `50k` legit (`40,000` served at edge) → **`14,500 RPS`** reaches origin (`10,000` legit + `4,500` bot bypass), staying below `15,000 RPS` origin ceiling. |

---

## 6. Where It Breaks

1. **Direct-to-Origin IP Leak:** Historical DNS records, outbound webhooks, or email headers (`SPF`/SMTP) often leak the origin's real IP. Attackers bypass the CDN/WAF entirely unless the origin firewall strictly drops all non-CDN traffic.
2. **Cache-Busting L7 Attacks:** Bots append random query strings (`?cb=982341`) to bypass CDN caching and force every request to hit the origin. Mitigation requires ignoring unknown query parameters in the CDN cache key and rate-limiting cache-miss storms per IP/ASN.
3. **CGNAT Collateral Damage:** Blocking an entire IPv4 `/32` under L7 flood can block thousands of mobile carrier users sharing one NAT IP. Mitigation must combine IP with TLS fingerprint (JA4), session cookies, and progressive challenges rather than blunt IP bans.
4. **SYN Cookie Trade-offs:** Classic SYN cookies disable TCP options (like Window Scaling and SACK) unless encoded in timestamps, slightly reducing peak single-stream throughput during active floods.

---

## 7. Variants & Combining with Other Patterns

- **Always-On Edge Proxy vs. On-Demand BGP Diversion:** Always-on Anycast CDN/WAF (Cloudflare, CloudFront, Fastly) mitigates spikes in `< 1 s` with zero BGP convergence delay. On-demand scrubbing (diverting BGP `/24` prefixes only when an attack is detected) takes `10–60 s` to converge, during which the origin may briefly suffer.
- **Combine with Adaptive Rate Limiting & Load Shedding:** If `1%` bot bypass still pushes origin above `15,000 RPS`, origin Envoy/Nginx proxies must shed non-critical endpoints (`/recommendations`, `/analytics`) first.

---

## 8. Real-World Examples (DOCUMENTED / INFERRED)

- **DOCUMENTED — Cloudflare L3/L4/L7 Architecture (Cloudflare Engineering Blog, 2017–2025):** Cloudflare uses BGP Anycast across 300+ cities, Linux `XDP`/`eBPF` (`L4Drop` / `Gatebot`) to drop volumetric packets in kernel space, and edge WAF/bot management to mitigate multi-terabit and tens-of-millions-RPS HTTP/2 & HTTP/3 floods.
- **DOCUMENTED — AWS Shield & CloudFront (AWS Architecture Whitepapers, 2020–2025):** AWS combines Anycast edge locations, SYN-proxy/SYN-cookie defenses, and CloudFront + AWS WAF rate-based rules, recommending VPC Security Groups / prefix lists so origins only accept traffic from CloudFront.
- **INFERRED:** Most production outages blamed on "DDoS" at smaller companies are actually L7 cache-busting floods hitting uncached search/login endpoints or exposed origin IPs that bypassed the CDN.
- **OUR DESIGN:** Put every public endpoint behind an Always-On Anycast CDN + WAF, lock origin ingress to CDN mTLS/prefix-list only, normalize cache keys (strip unknown query params), and enable progressive JS/rate-limit challenges before origin CPU exceeds 70%.

---

## 9. Interview Questions

<details>
<summary>1. How do SYN cookies stop a SYN flood without breaking legitimate TCP clients?</summary>

Normally, a server allocates a state entry in the SYN backlog upon receiving `SYN` and waits for `ACK`. A SYN flood spoofs source IPs so the `ACK` never arrives, exhausting the backlog. With SYN cookies, the server allocates no memory on `SYN`; instead, it encodes the connection parameters into the 32-bit `ISN` of its `SYN-ACK` using a secret hash. Legitimate clients echo `ISN + 1` in their `ACK`, allowing the server to reconstruct the socket state only after the client proves reachability.
</details>

<details>
<summary>2. Why isn't L3/L4 scrubbing enough against a modern L7 botnet?</summary>

An L7 botnet completes real TCP and TLS handshakes from real residential or compromised IoT IPs, sending valid HTTP requests. Because packet headers and TCP state are completely valid, L3/L4 filters pass them through. Only L7 inspection (rate limits, TLS fingerprinting, cache-key normalization, behavioral scoring, and challenges) can distinguish bots from humans.
</details>

<details>
<summary>3. How can an attacker bypass your WAF/CDN, and how do you prevent it?</summary>

Attackers query historical DNS databases (like SecurityTrails), SSL certificate SANs, or trigger outbound SSRF/webhooks from your app to discover your origin server's raw IP address, then attack that IP directly. Prevent this by rotating origin IPs after placing them behind the CDN and enforcing firewall rules (or mTLS) that reject all traffic not originating from the CDN's IP ranges.
</details>

<details>
<summary>4. What is a cache-busting attack and how do you mitigate it?</summary>

Attackers send requests like `GET /products?rand=12345` so every request misses the CDN cache and hits the origin database. Mitigate by configuring the CDN cache key to include only allowlisted query parameters, stripping unrecognized params, and applying strict per-IP/JA4 rate limits on cache-miss paths.
</details>

<details>
<summary>5. Why is BGP Anycast superior to DNS-based traffic steering during a volumetric DDoS?</summary>

DNS-based steering relies on recursive resolvers and client caches respecting short TTLs (often ignored or pinned for minutes), and still routes all attackers who target a single regional IP to one datacenter. BGP Anycast advertises the exact same IP from all global PoPs simultaneously, so network routers automatically route attack packets to the nearest PoP, containing volumetric floods locally.
</details>

---

## 10. Further Reading
- [Cloudflare Blog — How Cloudflare Mitigates DDoS Attacks (L4Drop / eBPF)](https://blog.cloudflare.com/)
- [AWS Best Practices for DDoS Resiliency](https://docs.aws.amazon.com/whitepapers/latest/aws-best-practices-ddos-resiliency/aws-best-practices-ddos-resiliency.html)
- [Google SRE Book — Addressing Cascading Failures (Ch. 22)](https://sre.google/sre-book/addressing-cascading-failures/)

---

**Navigation:** [Prev: Protecting Databases Under Load](./16-protecting-databases-under-load.md) | [Module Index](./README.md) | [Next: Multi-Region Failover and Traffic Shifting](./18-multi-region-failover-and-traffic-shifting.md)
