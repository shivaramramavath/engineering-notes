# Geo-Routing & Data Residency

> Directing global users to the fastest healthy region via Anycast and GeoDNS while strictly obeying legal data-sovereignty boundaries (GDPR, localized PII) under normal and spike traffic.

| Metadata | Value |
| :--- | :--- |
| **Category** | Networking / Compliance / Scalability |
| **Level** | Intermediate |
| **Prerequisites** | [12 — Multi-Region Active-Active vs Active-Passive](./12-multi-region-active-active-vs-active-passive.md), [SD_FACTS](../SD_FACTS.md) |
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
Global applications face two competing demands:
1. **Performance (Geo-Routing):** Route every user to the closest healthy edge/region (`Anycast BGP`, `GeoDNS`, or `Latency-Based Routing`) to minimize RTT.
2. **Compliance (Data Residency):** Laws like **GDPR** (EU), **LGPD** (Brazil), or **data localization mandates** require that a user's Personal Identifiable Information (PII) be stored—and often processed—exclusively inside a specific geographic jurisdiction.

**Geo-Routing** solves the network path problem; **Data Residency** architectures ensure that routing never accidentally writes or caches EU PII onto a US server—even during a failover or traffic spike.

---

## 2. Intuition & Mental Model
- **Anycast** is like calling `911`: every city answers the same number, and the phone network automatically connects you to the nearest dispatch center.
- **GeoDNS** is like looking up a local branch in a phone book—your ISP's DNS resolver gives you the IP of the nearest branch, *and caches that phone number for the TTL*.
- **Data Residency** is like a **passport vault**: even if an EU citizen travels to New York, their medical/banking vault stays in Frankfurt, and the New York branch only proxies encrypted tokens or anonymized views.

---

## 3. How It Works Inside

```mermaid
flowchart LR
    U[EU User] -->|Anycast / GeoDNS| EDGE[Nearest Edge PoP]
    EDGE -->|Lookup user_id -> home_region| DIR[(Global Routing Index: No PII)]
    DIR -->|home_region = EU| EU_DB[(EU-Central DB: PII + Data)]
    EDGE -.->|US User| US_DB[(US-East DB: PII + Data)]
```

*Legend:* The **Global Routing Index** stores only opaque `(user_id_hash -> home_region)` metadata with zero PII; all PII storage and processing stay pinned to the user's legal region.

---

## 4. Worked Math / Estimation / Simulation

### Latency Savings (Regional vs Cross-Oceanic)
Using `SD_FACTS.md` baseline RTTs (Transatlantic `~150 ms`, Regional `~20 ms`):
- **Without Geo-Routing (EU user -> US-East):** TCP + TLS 1.3 (1-RTT) + HTTP request = `~2 RTTs` = **`~300 ms`** before first byte.
- **With Anycast Edge Termination + Regional Backend (EU user -> EU-Central):** `2 * 20 ms` = **`~40 ms`** (**7.5x faster** handshake & TTFB).

### GeoDNS TTL Failover Math
Suppose `EU-Central` goes down and GeoDNS switches records to `EU-West` with a `TTL = 300s` (5 minutes):
- Clients/ISPs that resolved the IP right before the outage keep hitting the dead `EU-Central` IP for up to **300 seconds**.
- Even with `TTL = 30s`, `~10–20%` of ISP/enterprise DNS resolvers ignore TTLs below `60s` (TTL clamping), meaning a meaningful tail of traffic still hits the dead IP unless **Anycast BGP** withdraws the route (`~10–30s` convergence) or the edge PoP proxies traffic over private backbone.

### Data Residency Storage Split
For `50M` global users (`40%` EU = `20M`, `35%` US = `17.5M`, `25%` APAC = `12.5M`):
- **Global Routing Directory** (`500 B` opaque ID + region tag per user): $50\text{M} \times 500\text{ B} = \mathbf{25\text{ GB}}$ (easily replicated globally in Redis/DynamoDB with zero PII).
- **Regional PII Store** (`50 KB` per user): `1.0 TB` pinned in EU, `875 GB` pinned in US, `625 GB` pinned in APAC.

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)
- **1x:** Anycast terminates TLS at `100+` edge PoPs; regional backends handle local reads/writes.
- **10x (Regional Event, e.g., World Cup in EU):** `EU-Central` scales out; **critical rule:** overflow/burst routing must **NOT** spill EU PII writes into `US-East` just because `US-East` has idle CPU!
- **100x (Global Viral Spike):** Edge PoPs absorb static/public cacheable traffic (`90%+` offload). Dynamic requests for traveling users (e.g., EU user visiting US) traverse private cloud backbone from the US Edge PoP to `EU-Central` (using persistent mTLS/HTTP2 connection pools), avoiding public internet jitter.

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **DNS Resolver Geo-Mismatch** | EU user routed to US backend | User uses `1.1.1.1` / VPN / corporate DNS in another country | Enable **EDNS Client Subnet (ECS)** or use **Anycast + L7 Edge Routing** |
| **GeoDNS Stale Cache on Outage** | 15% of users still fail 5 min after failover | ISP resolvers clamp/ignore short DNS TTLs | Use **Anycast** at the edge + L7 health-checked origin proxying |
| **Accidental Residency Violation** | EU PII logged/cached in US | Centralized logging (Datadog/Splunk) or CDN caches PII globally | Keep **logs, metrics, and backups** in-region; strip PII before central telemetry |
| **Anycast BGP Route Flap** | Long-lived TCP/WebSocket connections drop | BGP reroutes mid-connection to a different PoP | Terminate at stable edge or use **QUIC (Connection IDs)** / stateless edge proxies |

---

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **GeoDNS (Latency / Geo-IP)** | Simple; no BGP/AS number needed; routes directly to region | Slow failover (TTL caching); inaccurate for VPN/remote DNS | Standard multi-region web APIs |
| **Anycast BGP + L7 Edge** | Instant routing to nearest PoP; `10–30s` BGP failover; DDoS absorption | Requires own AS/CDN; BGP flap risks for long TCP streams | Global high-scale APIs, CDNs, Edge Compute |
| **Client-Side Region Pinning** | Zero extra hop after login (`eu.api.app.com`) | Requires login/redirect flow first; harder to rebalance | B2B SaaS with explicit tenant region selection |

---

## 8. When to Use (and When NOT to Use)
- **Use Regional Data Residency** whenever GDPR, HIPAA, or local sovereignty laws mandate where PII lives, or when enterprise customers require contractual region pinning.
- **Use Anycast + L7 Edge** when global TTFB and fast failover matter more than simple DNS setups.
- **Do NOT** replicate full PII tables globally just to make reads faster—store an **opaque Global Routing Index** globally and keep PII strictly in-region.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why does GeoDNS sometimes route a user in Berlin to a datacenter in Virginia?</summary>

- **Concise Answer:** GeoDNS sees the IP address of the user's **recursive DNS resolver**, not always the user's IP. If the user is on a corporate VPN or a resolver without EDNS Client Subnet (ECS), GeoDNS routes based on the resolver's location.
- **Go Deeper:** Anycast avoids this for the initial edge hop because BGP routes packets based on the *client's* actual source IP.
- **Common Trap:** Assuming GeoDNS always knows the end user's true city.
</details>

<details>
<summary>2. [Intermediate] How do you handle a user who signed up in Germany (GDPR) and travels to New York?</summary>

- **Concise Answer:** The user hits the nearest **New York Edge PoP** (fast TLS termination), which looks up their `home_region = EU` in the opaque Global Routing Index and proxies their API requests over a private backbone to **EU-Central**.
- **Go Deeper:** Their PII never gets written to a US database or US disk cache; only transient in-memory response bytes pass through the proxy.
- **Common Trap:** Copying the user's PII to a US read replica "for performance," which violates GDPR residency guarantees.
</details>

<details>
<summary>3. [Intermediate] Compare Anycast failover vs. GeoDNS failover during a sudden region outage.</summary>

- **Concise Answer:** GeoDNS failover is bound by DNS TTLs (`30s–300s+`) and misbehaving ISP caches; Anycast BGP withdraws the dead PoP's route in `~10–30s`—or even faster (`< 1s`) if a healthy Edge PoP simply proxies to a healthy backup origin.
- **Go Deeper:** Decoupling **Edge Anycast** from **Origin Health** is the gold standard: the edge stays up and shifts origin traffic instantaneously without waiting on DNS or BGP.
- **Common Trap:** Setting DNS TTL to `1s` and expecting `1s` failover—many ISPs enforce a minimum TTL of `60s`.
</details>

<details>
<summary>4. [Advanced] What hidden systems commonly break Data Residency compliance even when the primary database is pinned to the EU?</summary>

- **Concise Answer:** **Centralized logs, error trackers (Sentry), analytics pipelines, DB backups, and CDN edge caches** that ship EU user emails/IPs into a US-hosted bucket.
- **Go Deeper:** Enforce regional log pipelines, scrub PII at the edge before emitting global metrics, and pin S3/KMS backup keys to the same region (`eu-central-1`).
- **Common Trap:** Focusing only on Postgres/DynamoDB while ignoring observability and backups.
</details>

---

## 10. Further Reading
- [Cloudflare — What is Anycast?](https://www.cloudflare.com/learning/cdn/what-is-anycast/)
- [AWS Route 53 — Routing Policies](https://docs.aws.amazon.com/Route53/latest/DeveloperGuide/routing-policy.html)
- [RFC 7871 — Client Subnet in DNS Queries (ECS)](https://datatracker.ietf.org/doc/html/rfc7871)

---

**Navigation:** [Prev: 12 — Multi-Region Active-Active vs Active-Passive](./12-multi-region-active-active-vs-active-passive.md) | [Module Index](./README.md) | [Next: 14 — Edge Compute & Serverless at Scale](./14-edge-compute-and-serverless-at-scale.md)
