# Netflix: Streaming & Open Connect CDN (Real-World Case Study)

> Global subscription video-on-demand (SVOD) and live-event streaming platform serving hundreds of terabits per second by decoupling a multi-region AWS control plane from an ISP-embedded Open Connect CDN data plane, protected by prioritized load shedding and Chaos Engineering.

| Metadata | Value |
| :--- | :--- |
| **Type** | Real-World Case Study |
| **Level** | Advanced |
| **Prerequisites** | [Module Index](./README.md), [YouTube CDN & ABR](./04-youtube-delivery-with-cdn-and-adaptive-bitrate.md), [SD Conventions](../SD_CONVENTIONS.md) |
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

### Functional Requirements (`OUR DESIGN`)
- **Browse & Personalization:** Render home rows, continue-watching state, and search results across TVs, mobile, and web.
- **Playback Start & Steering:** Authenticate device, validate DRM license, return an ordered list of optimal CDN edge URLs (steering), and start video within `< 2 s`.
- **Adaptive Bitrate (ABR) Streaming:** Seamlessly switch video/audio chunks across bitrates (e.g., 200 kbps to 15+ Mbps 4K HDR) without rebuffering.
- **Live Events & Premieres:** Support simultaneous global drops (e.g., *Squid Game* season drop) and live broadcasts (e.g., live sports/boxing).

### Non-Functional Requirements (`OUR DESIGN`)
- **Availability:** `99.99%` for playback start (`PlayAPI`); non-critical UI features (trailers, personalized rows) may degrade gracefully.
- **Latency:** Playback start `< 2 s` p95; control-plane API `< 150 ms` p99; CDN chunk TTFB `< 50 ms` from ISP-embedded edge.
- **Throughput:** Hundreds of Tbps of sustained evening video egress without saturating transit/peering links.

---

## 2. Capacity Estimation (Worked Math)

> **Note:** The numbers below are **illustrative (`OUR DESIGN`)** for a global SVOD platform at Netflix-like scale, verified in Python.

**Assumptions:**
- Paid memberships / active accounts: `250M`
- Peak concurrent streams (20% during evening prime time): `50M` concurrent streams
- Blended average bitrate (mobile SD + 1080p + 4K): `8 Mbps`
- Open Connect Appliance (OCA) edge cache hit ratio: `95%` (remaining `5%` is cache fill / long-tail from regional origin)
- Control-plane manifest / playback / heartbeat rate: `~1 req/min` per active stream

**Calculations:**
- **Peak Video Egress:**
  `50,000,000 streams × 8 Mbps = 400,000,000 Mbps = 400.0 Tbps`
- **Origin / Cache-Fill Egress (5% miss/long-tail):**
  `400.0 Tbps × 0.05 = 20.0 Tbps`
- **Control-Plane Playback/Heartbeat QPS (Normal Peak):**
  `50,000,000 / 60 s = 833,333 QPS`
- **10x Spike (Major Season Drop / Live Event Start):**
  `8,333,333 QPS` (millions of clients hitting `PlayAPI` simultaneously at `00:00 UTC`).
- **100x Spike (Client Retry Storm on Control-Plane Brownout):**
  `83,333,333 QPS` if clients retry aggressively without backoff/jitter.

---

## 3. API Design

```http
POST /v1/playback/manifest
Authorization: Bearer <device-jwt>
Idempotency-Key: <play-session-uuid>
{
  "title_id": "81040344",
  "device_caps": { "codecs": ["av1", "hevc", "h264"], "max_res": "2160p", "drm": "widevine_l1" },
  "network_hint": { "asn": 7922, "client_ip_prefix": "73.15.0.0/16" }
}
-> 200 OK
{
  "manifest_url": "https://ipv4-c042-sjc001.oca.example.net/...",
  "fallback_urls": ["https://ipv4-c099-ixp.oca.example.net/..."],
  "license_url": "https://drm.example.net/v1/license",
  "ttl_seconds": 300
}
```

```http
POST /v1/playback/bookmark
{ "profile_id": "p_123", "title_id": "81040344", "position_ms": 1420000 }
-> 202 Accepted (async buffered write; non-critical under load)
```

---

## 4. Data Model & Storage Choices

| Data Domain | Store (`DOCUMENTED` / `OUR DESIGN`) | Why |
| :--- | :--- | :--- |
| **Video Chunks (Encoded Media)** | Cloud Object Storage (S3) -> **Open Connect Appliances (OCAs)** (`DOCUMENTED`) | Immutable, multi-PB/EB blobs; OCAs use FreeBSD + NGINX + NVMe/HDD tiers inside ISPs. |
| **Playback Bookmarks / History** | **Cassandra / EVCache** (`DOCUMENTED`) | High-write-throughput, AP/tunable consistency; last-write-wins timestamp is sufficient. |
| **User Accounts & Billing** | **CockroachDB / RDS / Spanner-class SQL** (`OUR DESIGN` / `DOCUMENTED` multi-region SQL) | Strong ACID consistency for subscriptions, entitlements, and payments. |
| **Catalog Metadata & Steering Map** | **EVCache (Memcached)** + in-memory process caches (`DOCUMENTED`) | Sub-millisecond reads for title metadata and OCA health/BGP maps. |

---

## 5. High-Level Architecture & Request Flows

```mermaid
flowchart LR
    Client["Client App (TV/Mobile)"] -->|1. Browse & PlayAPI| Zuul["Zuul API Gateway (Load Shedding)"]
    Zuul -->|2. Auth & Entitlement| PlayAPI["PlayAPI & Steering Service"]
    PlayAPI -->|3. OCA Map & Health| EVCache["EVCache / Cassandra"]
    PlayAPI -->|4. Ranked OCA URLs| Client
    Client -->|5. HTTP Range / DASH-HLS Chunks| OCA["Open Connect Appliance (ISP Edge)"]
    OCA -.->|6. Cache Miss / Nightly Fill| Origin["AWS S3 / Cloud Origin Shield"]
    Zuul -.->|7. Async Telemetry| Kafka["Kafka / Keystone Pipeline"]
```

*Legend: Solid arrows = synchronous request path; dashed arrows = background cache fill and async telemetry.*

1. **Control Plane (AWS Multi-Region):** Client calls `Zuul`, which routes to `PlayAPI` and `Steering`. Steering inspects the client's ASN/BGP prefix and OCA health telemetry to return ranked OCA URLs.
2. **Data Plane (Open Connect):** Client streams encrypted video segments directly from the nearest ISP-embedded OCA over TLS/HTTP(2/3), keeping 95%+ of bytes off the public internet transit backbone.

---

## 6. Deep Dives (Hardest Parts)

### A. Open Connect & Proactive Nightly Fill (`DOCUMENTED`)
Instead of waiting for cache misses during prime time (reactive CDN), Netflix pushes newly released or predicted popular titles to ISP-embedded OCAs **during off-peak hours (e.g., 2 AM–8 AM local time)**. Because OCAs sit inside the ISP's own network (free peering/colocation), evening prime-time traffic never traverses expensive Tier-1 transit links.

### B. Per-Title & Per-Shot Encoding + VMAF (`DOCUMENTED`)
Rather than using a fixed bitrate ladder for all videos, Netflix analyzes each title (and individual shots) using **VMAF** (Video Multimethod Assessment Fusion). A simple animated show needs far fewer bits for 1080p perceptual perfection than a grainy action film. This cuts bandwidth by ~20–50% without degrading perceived quality, directly increasing effective OCA cache capacity.

### C. Prioritized Load Shedding in Zuul (`DOCUMENTED`)
During brownouts or spikes, dropping random requests kills playback. Zuul assigns every request a **priority score (1–100)** and buckets (`CRITICAL`, `DEGRADED_EXPERIENCE`, `NON_CRITICAL`). Under overload, Zuul sheds along a **cubic curve**: telemetry, A/B logging, and personalized trailer auto-play are dropped first, preserving `PlayAPI` and DRM license calls.

---

## 7. The Scaling Path (1x -> 10x -> 100x -> Multi-Region)

| Scale | Bottleneck | Architectural Evolution |
| :--- | :--- | :--- |
| **1x (Regional)** | Origin egress bandwidth & DB reads | Commercial CDN + read replicas + Memcached. |
| **10x (Global SVOD)** | Transit peering costs & cold-start latency | Deploy **Open Connect Appliances** inside ISPs; proactive nightly fill; **EVCache** + Cassandra. |
| **100x (Global Live / Premiere)** | Control-plane `PlayAPI` thundering herd + origin shield | **Zuul prioritized load shedding**, edge manifest caching, active-active multi-region **Chaos Kong** failover. |

---

## 8. Bottlenecks & Hot Spots

1. **00:00 UTC Season Drop Thundering Herd:** Millions of clients refresh homepages and hit `PlayAPI` at the exact same second.
   - *Mitigation:* Pre-warm EVCache/OCA storage before release; jitter client background refreshes; shed non-critical personalization.
2. **ISP Edge Saturation (Live Event):** A single live broadcast cannot rely on 24-hour pre-fill; all viewers request the *same* 2-second live segments simultaneously.
   - *Mitigation:* Origin shield / hierarchical OCA tiering (IXP-level OCAs feed ISP-level OCAs) + request coalescing (single-flight).
3. **Control-Plane Region Failure:** An entire AWS region (e.g., `us-east-1`) degrades.
   - *Mitigation:* Active-active multi-region control plane with DNS/traffic steering to evacuate a region in minutes (tested via **Chaos Kong**).

---

## 9. Handling Unexpected Traffic (Spikes, Storms & Degradation)

- **10x Spike (Viral Premiere):**
  - **Data Plane:** Already pre-positioned on OCAs overnight; bandwidth scales horizontally across thousands of ISP-local appliances.
  - **Control Plane:** `Zuul` sheds `NON_CRITICAL` requests (e.g., "Top 10" badges, hover previews, bookmark syncs) and serves cached fallback homepages.
- **100x Spike (Retry Storm / Live Event Stampede):**
  - **Edge Protection:** Client SDKs enforce exponential backoff + full jitter and switch to fallback OCA URLs provided in the initial steering response (`ttl_seconds: 300`), avoiding re-hitting `PlayAPI` mid-stream.
  - **Service-Level Shedding:** Even inside `PlayAPI` and File Origin services, reads for non-critical assets are shed based on datastore latency/SLO signals while writes remain protected.

---

## 10. Failure Scenarios Table

| Failure Scenario | Blast Radius | Detection | Automated Mitigation |
| :--- | :--- | :--- | :--- |
| **Single ISP OCA dies** | Local ISP subscribers | Health check / client error telemetry | Client immediately fails over to `fallback_urls` (IXP OCA). |
| **AWS Region Outage** | 1/3 of global control plane | Synthetic probes + SPS (Stream Starts/Sec) drop | **Chaos Kong**-tested traffic evacuation to healthy regions. |
| **EVCache Cluster Brownout** | Personalization & metadata latency | p99 latency > SLO | **Hystrix/Resilience4j** circuit breaker trips; serve static/cached fallback rows. |
| **Retry Storm on `PlayAPI`** | Control plane CPU/DB saturation | Queue depth & SLO burn | **Zuul** cubic prioritized load shedding drops non-critical calls. |

---

## 11. Consistency & Correctness Choices

- **Entitlements & Billing:** Strong consistency (serializable/ACID) — a canceled user must not stream indefinitely.
- **Bookmarks ("Continue Watching"):** Eventual consistency (last-write-wins) — losing 10 seconds of progress during a partition is acceptable.
- **Catalog & Home Rows:** Eventual consistency with aggressive edge/EVCache caching (`TTL` seconds to minutes).

---

## 12. Security & Abuse Prevention

- **DRM:** Widevine (L1/L3), FairPlay, PlayReady; encrypted media segments + short-lived license tokens.
- **Signed URLs:** OCA URLs are time-bounded and IP/ASN-bound (`HMAC`/token) to prevent hotlinking.
- **Account Sharing / Bot Scraping:** Device fingerprinting, ASN velocity checks, and rate limiting at Zuul.

---

## 13. Observability & SLOs

- **North-Star Metric (`DOCUMENTED`):** **SPS (Stream Starts Per Second)** — if SPS drops unexpectedly, an automated rollback or regional evacuation triggers within minutes.
- **QoE Metrics:** Rebuffer ratio, Video Start Time (VST), bitrate switches, VMAF delivered.
- **Chaos Engineering (`DOCUMENTED`):** Chaos Monkey (instance kills), FIT (Failure Injection Testing), Chaos Kong (full region evacuation).

---

## 14. Cost & Efficiency

- **Transit Savings:** Offloading `95%+` of `400 Tbps` to ISP-embedded OCAs eliminates massive transit/peering bills.
- **Codec ROI:** Investing GPU/CPU in **AV1** and per-shot encoding reduces average bitrate by ~30%, saving both ISP bandwidth and OCA SSD space.
- **Spot / Reserved AWS Compute:** Stateless control-plane services scale on auto-scaling groups; encoding runs on spot/preemptible compute.

---

## 15. Trade-Offs & Alternatives

| Decision | Chosen | Alternative | Trade-Off |
| :--- | :--- | :--- | :--- |
| **CDN Strategy** | Custom **Open Connect** inside ISPs | 100% third-party CDN (Akamai/Cloudflare) | Massive CapEx & hardware logistics, but ~95% transit savings and full steering control. |
| **Load Shedding** | **Prioritized** (drop non-critical first) | Uniform rate limiting / LIFO | More complex priority tagging, but keeps playback alive during 10x–100x spikes. |
| **Control Plane** | **Multi-region Active-Active** | Active-Passive DR | Higher infra cost & cross-region replication complexity, but zero cold-failover delay. |

---

## 16. Curveball Follow-Up Questions

<details>
<summary>1. Why can't Netflix use proactive nightly fill for live sports (like a boxing match)?</summary>

Live video doesn't exist before the event! Segments are generated in real time (every 2 seconds). Instead of nightly pre-fill, live events rely on **reactive hierarchical caching** (Origin -> Origin Shield -> IXP OCA -> ISP OCA) with **request coalescing (single-flight)** so 1M viewers watching the same live second only trigger 1 origin fetch per OCA.
</details>

<details>
<summary>2. What happens if an ISP refuses to host Open Connect Appliances?</summary>

Netflix places larger OCAs at **Internet Exchange Points (IXPs)** where the ISP peers. Traffic still reaches the ISP over free/cheap settlement-free peering rather than paid Tier-1 transit, though latency is slightly higher than an in-ISP box.
</details>

<details>
<summary>3. If `PlayAPI` goes completely down, why do users who are already watching a movie keep streaming uninterrupted?</summary>

Because the control plane (`PlayAPI`) is decoupled from the data plane (`OCA`). Once the client receives the manifest and ranked OCA URLs (plus DRM license), it streams chunks directly from the OCA for the duration of the movie without needing `PlayAPI` unless it needs a new steering decision.
</details>

<details>
<summary>4. How do you prevent a bad personalization microservice deploy from taking down playback?</summary>

Bulkheading + circuit breakers (**Hystrix/Resilience4j**) + **Zuul prioritized load shedding**. Playback (`PlayAPI`) is isolated from recommendation services; if recommendations time out, the UI falls back to pre-computed generic "Popular Now" rows.
</details>

<details>
<summary>5. Why does Netflix prefer Chaos Kong (evacuating a region) over just testing individual instance kills?</summary>

Instance kills (Chaos Monkey) don't catch regional control-plane dependencies, DNS TTL issues, cross-region replication lag, or capacity shortfalls when 1/3 of global traffic shifts to the remaining two regions.
</details>

---

## 17. Strong vs Weak Interview Answer

- **Weak Answer:** "Netflix puts videos in S3 and puts CloudFront in front of it, with a load balancer and a MySQL database." (Misses ISP-embedded Open Connect, proactive nightly fill, control/data plane separation, and prioritized load shedding.)
- **Strong Answer:** Separates **AWS Control Plane** (`Zuul`, `PlayAPI`, `Steering`, `EVCache`, `Cassandra`) from **Open Connect Data Plane** (ISP-embedded OCAs with nightly fill); explains **cubic prioritized load shedding** under 10x–100x spikes; uses **SPS** as the north-star metric and **Chaos Kong** for regional resilience.

---

## 18. DOCUMENTED / INFERRED / OUR DESIGN

- **DOCUMENTED:**
  - **Open Connect CDN:** ISP-embedded Open Connect Appliances, proactive off-peak fill, BGP/steering (`https://openconnect.netflix.com/`, Netflix Tech Blog).
  - **Prioritized Load Shedding:** Zuul edge cubic shedding + service-level SLO shedding (`Keeping Netflix Reliable Using Prioritized Load Shedding`, Netflix Tech Blog, 2020; `Enhancing Netflix Reliability with Service-Level Prioritized Load Shedding`, Netflix Tech Blog).
  - **Chaos Engineering & SPS:** Chaos Monkey, FIT, Chaos Kong, Stream Starts Per Second (`https://netflixtechblog.com/`).
  - **Per-Title / Per-Shot Encoding & VMAF:** Netflix Tech Blog (2015–2023).
- **INFERRED:**
  - Exact internal OCA steering weights, exact Cassandra/EVCache shard counts, and exact live-event origin-shield hierarchy thresholds.
- **OUR DESIGN:**
  - Illustrative `250M` subscribers / `400 Tbps` egress / `833k–83M QPS` capacity math, API schemas, and 10x/100x live-event scaling blueprint.

---

## 19. Sources & Further Reading

- Netflix Tech Blog — [Keeping Netflix Reliable Using Prioritized Load Shedding (2020)](https://netflixtechblog.com/)
- Netflix Open Connect — [Open Connect Overview](https://openconnect.netflix.com/)
- Google SRE Book — [Handling Overload (Ch. 21)](https://sre.google/sre-book/handling-overload/)

---

**Navigation:** [Prev: YouTube — What We Can and Cannot Know](./11-youtube-what-we-can-and-cannot-know.md) | [Module Index](./README.md) | [Next: Instagram & Facebook Feed](./13-instagram-and-facebook-feed.md)
