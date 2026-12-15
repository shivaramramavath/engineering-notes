# DNS & Geo-Routing

> DNS is the internet's distributed directory and first traffic-steering control plane—fast and invisible when cached, but a single point of global outage or thundering-herd amplification when TTLs or authoritative servers are misconfigured.

| Metadata | Value |
| :--- | :--- |
| **Category** | Networking |
| **Level** | Intermediate |
| **Prerequisites** | [The Request Lifecycle End-to-End](./00-the-request-lifecycle-end-to-end.md) |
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

**Domain Name System (DNS)** translates human-readable hostnames (`api.example.com`) into IP addresses (`A` for IPv4, `AAAA` for IPv6) or aliases (`CNAME` / `ALIAS`). **Geo-Routing (GeoDNS)** extends authoritative DNS so that the returned IP depends on the requester's geographic location, network latency, or regional health.

DNS exists for two reasons:
1. **Decoupling:** Clients do not hardcode server IPs, allowing operators to replace hardware, shift traffic between clouds, and route around regional outages.
2. **Hierarchical Caching:** By delegating authority (`Root -> TLD -> Authoritative NS`) and caching records for a **Time-To-Live (TTL)**, billions of devices resolve names without hammering a central database.

---

## 2. Intuition & Mental Model

Think of DNS as a **hierarchical phonebook with sticky notes**:
- Your **Browser/OS** checks its own sticky note first.
- If expired, it asks the **Recursive Resolver** (your ISP or `1.1.1.1` / `8.8.8.8`), which acts like a research assistant.
- The assistant walks the tree (**Root -> `.com` TLD -> `example.com` Authoritative NS**) only when its own cache misses, then sticks the answer on its desk for `TTL` seconds.
- **GeoDNS** is a smart receptionist at `example.com` who looks at *where* the caller is calling from and hands out the phone number of the closest regional branch.

**Core Invariant:** Lowering `TTL` speeds up DNS-based failover, **but** linearly increases authoritative DNS QPS and exposes you to cache-miss thundering herds during traffic spikes.

---

## 3. How It Works Inside

```mermaid
flowchart LR
    C[Client Browser/OS] -->|1. Query| R[Recursive Resolver]
    R -->|2. Miss: Root| Root[Root NS]
    R -->|3. TLD .com| TLD[TLD NS]
    R -->|4. Auth + EDNS0 ECS| Auth[GeoDNS Authoritative NS]
    Auth -->|5. Nearest Healthy VIP| R
    R -->|6. Cached for TTL| C
    C -->|7. Connect| PoP[Regional PoP / VIP]
```

**Legend:**
- **Steps 1–4:** Recursive resolution only happens on cache misses; `EDNS0 Client Subnet (ECS)` passes the client's `/24` IPv4 (or `/56` IPv6) prefix so GeoDNS sees the user's region rather than the resolver's IP.
- **Steps 5–7:** Authoritative DNS checks health probes and GeoIP/latency maps, returning the closest healthy regional VIP.

### Key Mechanisms
1. **Record Types:** `A`/`AAAA` (IP mapping), `CNAME` (canonical alias; cannot be used at zone apex `example.com`), `ALIAS`/`ANAME` (provider-flattened apex alias), `NS` (delegation), `CAA` (allowed CAs).
2. **Routing Policies:**
   - **Geo-Proximity / GeoIP:** Maps client IP prefix to continent/country/state.
   - **Latency-Based Routing (LBR):** Uses continuous RTT measurements from PoPs to client networks.
   - **Weighted Round-Robin:** Splits traffic (e.g., 95% Region A, 5% canary Region B).
   - **Health-Checked Failover:** Withdraws unhealthy VIPs from DNS answers within `health_check_interval + TTL`.
3. **EDNS0 Client Subnet (ECS):** Without ECS, a user in Tokyo using a US-based corporate VPN or misrouted resolver gets routed to a US PoP. ECS forwards a truncated client subnet to the authoritative NS—at the cost of fragmenting the recursive resolver's cache per subnet.

---

## 4. Worked Math / Estimation / Simulation

### TTL vs Authoritative DNS QPS (Verified in `E:\Learning\SD-scratch\networking_part1_sim.py`)
Suppose **1,000,000 active clients** sit behind **20,000 distinct recursive resolvers** globally. Each resolver refreshes a record at most once per `TTL` under steady traffic:

- `TTL = 300s` (5 min): $\frac{20,000}{300} = \mathbf{66.7\text{ QPS}}$ at Authoritative NS.
- `TTL = 60s` (1 min): $\frac{20,000}{60} = \mathbf{333.3\text{ QPS}}$.
- `TTL = 5s` (aggressive failover): $\frac{20,000}{5} = \mathbf{4,000.0\text{ QPS}}$ (**60x higher** than 300s).
- `TTL = 1s`: $\frac{20,000}{1} = \mathbf{20,000.0\text{ QPS}}$.

**Flash Crowd + ECS Fragmentation:** If you enable ECS per `/24` subnet, 20,000 resolvers effectively multiply into hundreds of thousands of `(resolver, /24 subnet)` cache keys. During a flash crowd of 500,000 new users with `TTL = 5s`, authoritative QPS can spike **10x–50x** above steady state, and if the authoritative NS drops packets, recursive resolvers retry aggressively (3x amplification).

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)

| Load Tier | Bottleneck That Appears | Architectural Adaptation |
| :--- | :--- | :--- |
| **1x (Baseline)** | Single authoritative DNS provider or high TTL slowing failover | Managed DNS with 60–300s TTL; basic GeoIP routing |
| **10x** | Resolver cache misses from low TTLs or ECS fragmentation | Increase TTL on static subdomains (`cdn.example.com`), Anycast authoritative DNS, health-checked failover |
| **100x** | DNS DDoS amplification, regional PoP overload, stale resolver caches | Multi-provider authoritative DNS (e.g., Route 53 + NS1/Cloudflare), BGP Anycast VIPs so failover happens in seconds *without* relying solely on DNS TTL |

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **TTL = 0 / Very Low TTL Herd** | Authoritative DNS 100% CPU, `SERVFAIL` | Every client/resolver misses cache during flash crowd | Keep TTL $\ge 60\text{s}$ for high-volume records; use Anycast for sub-second failover |
| **Stale Resolver Caching** | Users keep hitting a dead region for minutes/hours | ISP/enterprise resolvers ignore `TTL < 30s` and clamp to 60–300s | Combine DNS with BGP Anycast or keep dead region returning graceful redirects/errors |
| **Authoritative DNS Outage** | Global 100% unavailability ("it's always DNS") | Single DNS provider outage or bad zone push | Multi-provider DNS, automated zone validation/canary, long NS record TTLs |
| **Negative Caching (`NXDOMAIN`)** | Brief bad deploy breaks domain for 15+ minutes | Resolvers cache `NXDOMAIN` per SOA `MINIMUM` field | Set SOA negative-caching TTL low (e.g., 60s) and validate DNS changes in CI |

---

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **GeoDNS (LBR / GeoIP)** | Fine-grained traffic weights, canarying, ISP-level steering | Slow failover (bounded by TTL & resolver clamping); ECS cache fragmentation | Multi-region origins, active-passive failover, weighted rollouts |
| **BGP Anycast** | Sub-second failover, single IP globally, absorbs DDoS | Coarse network-layer routing (BGP paths != lowest latency), stateful TCP risk on flap | CDN edges, authoritative DNS servers, stateless L4 ingress |
| **Hybrid (Anycast Edge + GeoDNS Origin)** | Fast edge failover + smart origin steering | Two control planes to reason about | Large-scale global architectures |

---

## 8. When to Use (and When NOT to Use)
- **Use GeoDNS** for steering traffic across independent regional origins, canary percentages, and planned maintenance drains.
- **Do NOT rely on DNS alone for sub-10-second failover**—some recursive resolvers and JVM/mobile HTTP clients cache DNS indefinitely unless configured otherwise.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why can't you put a CNAME record at the zone apex (example.com)?</summary>

- **Concise Answer:** RFC 1034/1912 forbids a `CNAME` from coexisting with any other record (`SOA`, `NS`, `MX`) at the same name, and the zone apex *must* have `SOA` and `NS` records.
- **Go Deeper:** DNS providers work around this using proprietary `ALIAS`/`ANAME` records or CNAME flattening, where the authoritative server resolves the target internally and returns synthesized `A`/`AAAA` records.
- **Common Trap:** Saying `CNAME` works everywhere if the TTL is low.
</details>

<details>
<summary>2. [Intermediate] If you set DNS TTL to 5 seconds, why do some users still hit a failed region 10 minutes later?</summary>

- **Concise Answer:** Many ISP recursive resolvers, corporate proxies, and client runtimes (e.g., older JVM defaults, browser connection pools) clamp TTLs upward or reuse existing TCP/QUIC connections.
- **Go Deeper:** Even after DNS expires, an active HTTP/2 or WebSocket connection stays pinned to the old IP until it closes or times out.
- **Common Trap:** Assuming DNS TTL is an exact upper bound on traffic drain time.
</details>

<details>
<summary>3. [Intermediate] What problem does EDNS0 Client Subnet (ECS) solve, and what new problem does it introduce?</summary>

- **Concise Answer:** ECS lets GeoDNS see the user's approximate `/24` IPv4 subnet instead of the recursive resolver's IP, improving geo-routing accuracy; however, it fragments resolver caches and increases authoritative DNS QPS.
- **Go Deeper:** Without ECS, users using a distant public resolver get routed near the resolver. With ECS, the resolver must cache separate answers per client subnet, multiplying cache misses during viral spikes.
- **Common Trap:** Thinking ECS exposes the user's exact full IP address (it truncates to `/24` IPv4 or `/56` IPv6 for privacy).
</details>

<details>
<summary>4. [Advanced] How do you survive a complete outage of your primary authoritative DNS provider?</summary>

- **Concise Answer:** Run active-active dual authoritative DNS providers (e.g., NS records pointing to both Provider A and Provider B) synced via Terraform/OctoDNS.
- **Go Deeper:** Recursive resolvers automatically fail over to healthy `NS` servers on timeout/SERVFAIL. Both providers must serve identical zone files (and avoid provider-specific `ALIAS` features unless both support them cleanly).
- **Common Trap:** Thinking a secondary backup DNS provider that you "switch to during an outage" works—updating `NS` records at the registrar can take 24–48 hours to propagate!
</details>

<details>
<summary>5. [Advanced] Why did a bad DNS record deletion cause a 30-minute outage even though you restored the A record 2 minutes later?</summary>

- **Concise Answer:** Negative caching: recursive resolvers cached the `NXDOMAIN` response for the duration of the SOA record's `MINIMUM` (negative TTL) field.
- **Go Deeper:** RFC 2308 defines negative caching using the minimum of the SOA `MINIMUM` field and the SOA record's own TTL. If that is set to 1800s or 3600s, resolvers won't re-query for 30–60 minutes.
- **Common Trap:** Only checking the `A` record's TTL and ignoring the SOA negative-caching TTL.
</details>

---

## 10. Further Reading
- [RFC 1034 / 1035 — Domain Names](https://www.rfc-editor.org/rfc/rfc1035)
- [RFC 7871 — Client Subnet in DNS Queries (ECS)](https://www.rfc-editor.org/rfc/rfc7871)
- [RFC 2308 — Negative Caching of DNS Queries](https://www.rfc-editor.org/rfc/rfc2308)

---

**Navigation:** [Prev: 00 Request Lifecycle](./00-the-request-lifecycle-end-to-end.md) | [Module Index](./README.md) | [Next: 02 TCP, TLS, HTTP/1.1, HTTP/2, HTTP/3 & QUIC](./02-tcp-tls-http1-http2-http3-quic.md)
