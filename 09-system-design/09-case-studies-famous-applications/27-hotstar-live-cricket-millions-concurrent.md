# Disney+ Hotstar: Live Cricket at Tens of Millions of Concurrent Viewers (Real-World Case Study)

> Designing a live-sports streaming platform that sustains 50M+ concurrent viewers and absorbs instantaneous "wicket spikes" of 10M+ simultaneous app opens.

| Metadata | Value |
| :--- | :--- |
| **Type** | Real-World Case Study |
| **Level** | Advanced |
| **Prerequisites** | [Fundamentals](../../07-cs-fundamentals/system-design-fundamentals/README.md), [YouTube Live Streaming](./07-youtube-live-streaming-and-premieres.md), [YouTube CDN Delivery](./04-youtube-delivery-with-cdn-and-adaptive-bitrate.md) |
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
- **Live Video Streaming:** Ingest broadcast cricket feeds, transcode into Adaptive Bitrate (ABR) ladders (240p to 1080p/4K), and deliver via multi-CDN.
- **Interactive Engagement:** Real-time live scorecard, social chat/watch-party, and live polls/predictions.
- **Auth & Entitlements:** Verify subscription/free-tier access and issue short-lived playback tokens.
- **Telemetry & Ad Insertion:** Playback heartbeats, QoS beacons, and Server-Side Ad Insertion (SSAI) during over breaks.

### Non-Functional Requirements
- **Extreme Concurrency & Synchronized Spikes:** Sustain 50M+ concurrent viewers; survive vertical "step-function" spikes (e.g., MS Dhoni walking out to bat, final over, or a wicket falling) where millions open the app within 10 seconds.
- **Low Rebuffer Ratio:** `< 0.5%` rebuffering across heterogeneous mobile networks (3G/4G/5G in India).
- **Resilience to CDN Degradation:** Automatic multi-CDN switching mid-playback without dropping the stream.

---

## 2. Capacity Estimation (Worked Math)

> **Note:** Disney+ Hotstar publicly reported peaking at **59 million concurrent viewers** during the 2023 ICC Cricket World Cup Final (documented). The breakdown calculations below are **illustrative** for a **50M concurrent** baseline.

| Metric | Assumption / Formula | Result |
| :--- | :--- | :--- |
| **Concurrent Viewers** | Major India vs. Pakistan / Final match | `50,000,000` |
| **Average Video Bitrate** | Blended ABR across mobile/TV | `2.5 Mbps` |
| **Total CDN Egress** | `50M * 2.5 Mbps` | `125.0 Tbps` |
| **HLS/DASH Segment RPS (CDN)** | 4-second segments -> `50M / 4s` | `12.50M req/s` |
| **Wicket / Dhoni Spike (API)** | 10M users open app within 10s -> `10M / 10s` | `1.00M API RPS` |
| **Playback Heartbeat RPS** | 1 beacon every 30s -> `50M / 30s` | `1.67M RPS` |
| **API Compute Pods (Spike)** | At `2,000 RPS/pod` for `1.00M RPS` | `500` pre-warmed pods |

---

## 3. API Design

```http
# 1. App Bootstrap / Home Feed (Heavily Cached at Edge)
GET /v1/home?country=IN&tier=free
Response 200 (CDN Cached, max-age=30): { "hero_match_id": "ind_aus_final", "layout": [...] }

# 2. Playback Authorization (Dynamic, Rate-Limited)
POST /v1/playback/token
Headers: Authorization: Bearer <user_jwt>
Body: { "content_id": "ind_aus_final", "device_id": "dev_991" }
Response 200: { "manifest_url": "https://cdn-a.example.com/live/master.m3u8?hdnea=...", "fallback_cdn": "https://cdn-b.example.com/..." }

# 3. Live Scorecard (Edge-Cached Polling)
GET /v1/matches/{match_id}/scorecard
Response 200 (max-age=2): { "runs": 241, "wickets": 4, "overs": "43.2" }

# 4. QoS & Heartbeat Beacon (Fire-and-Forget)
POST /v1/telemetry/heartbeat
Body: { "session_id": "s_112", "bitrate_kbps": 2400, "rebuffer_ms": 0 }
Response 202 Accepted
```

---

## 4. Data Model & Storage Choices

| Data | Storage Engine | Rationale |
| :--- | :--- | :--- |
| **Video Segments (`.ts`/`.m4s`)** | Origin Shield + Multi-CDN (Akamai, CloudFront, Fastly) | 99.9%+ cache hit ratio; origin only serves 1 copy per CDN PoP/shield. |
| **Home Layout & Scorecard** | CDN Edge Cache + Redis Cluster | Read-heavy, identical for millions of users; 2s–30s TTL eliminates DB reads. |
| **User Entitlements / Sessions** | Redis Cluster + DynamoDB/Cassandra | Sub-millisecond key-value lookup for playback token issuance. |
| **Chat / Polls** | Kafka + Redis Pub/Sub / WebSocket Gateway | High-throughput ephemeral fan-out; sheddable under panic mode. |
| **Telemetry / Heartbeats** | Kafka -> ClickHouse / S3 Data Lake | Append-only high-volume ingestion; async batch analytics. |

---

## 5. High-Level Architecture & Request Flows

```mermaid
flowchart TB
    CAM[Stadium Feed] --> ING[MediaConnect / RTMP Ingest]
    ING --> ENC[MediaLive ABR Transcoder]
    ENC --> PKG[MediaPackage Origin]
    PKG --> MCDN[Multi-CDN Edge: Akamai / CloudFront]
    MCDN --> CLI[50M Mobile & TV Clients]
    CLI -->|Bootstrap / Scorecard| MCDN
    CLI -->|Auth / Playback Token| ALB[API Gateway & ALB]
    ALB --> K8S[Pre-Warmed K8s API Pods]
    K8S --> RED[(Redis Entitlements)]
    CLI -->|Heartbeats| ING_T[Telemetry Collector]
    ING_T --> KAF[Kafka]
```

**Legend:**
- **Multi-CDN Edge:** Absorbs `125 Tbps` of video segments and `95%+` of static/semi-static API reads.
- **Pre-Warmed K8s API Pods:** Sized ahead of match start using predictive concurrency models, not reactive autoscaling.
- **Telemetry Collector -> Kafka:** Decouples 1.67M RPS heartbeats from core playback paths.

---

## 6. Deep Dives (Hardest Parts)

### 6.1 Why Reactive Auto-Scaling Fails in Live Cricket
- Standard Kubernetes HPA / EC2 ASG takes **2–5 minutes** to spin up new nodes, pull images, and warm caches.
- A cricket wicket or final-over chase creates a **step-function spike** (traffic doubles or triples in **10–30 seconds**).
- **Solution (Predictive Pre-Warming):** Provision compute capacity *before* match milestones (toss, 1st innings start, 2nd innings chase, last 5 overs) using historical match curves + mix of On-Demand and EC2 Spot instances.

### 6.2 Client-Side "App-Open" Storm & Jittered Retries
- When millions receive a push notification ("Kohli scores 100!"), everyone taps it simultaneously.
- **Jittered Push Delivery:** Stagger push notifications across user cohorts over 60–120 seconds instead of blasting 50M devices at once.
- **Client Caching & Fallback Manifests:** Clients cache the home-screen layout locally; if the `/home` API returns `503` or times out, the app immediately renders a local fallback card pointing directly to the live match stream.

### 6.3 Multi-CDN Steering & Failover
- No single CDN can reliably serve `125 Tbps` in one country without localized ISP congestion.
- A **CDN Steering Service** monitors real-time QoS beacons (rebuffer rate, segment download time) per ISP/region (e.g., Jio in Maharashtra vs. Airtel in Delhi) and dynamically updates `manifest_url` weights or instructs clients via manifest/player config to fail over mid-stream.

---

## 7. The Scaling Path (1x -> 10x -> 100x -> Multi-Region)

| Scale | Architecture Evolution |
| :--- | :--- |
| **1x (500K concurrent)** | Single CDN, standard K8s HPA, direct DB reads for user profiles. |
| **10x (5M concurrent)** | Edge caching for `/home` and `/scorecard`, Redis for user entitlements, dedicated origin shield. |
| **100x (50M+ concurrent)** | Multi-CDN with real-time ISP-aware steering, predictive pre-warming (thousands of EC2 cores), "Panic Mode" feature flags, Project-HULK-style 50M-user chaos load testing. |
| **Multi-Region** | Regional ingest/transcode origins (e.g., Mumbai, Singapore, US-East) with global DNS/Anycast routing to nearest healthy CDN PoP. |

---

## 8. Bottlenecks & Hot Spots

1. **Origin Shield Meltdown on Cache Miss:** If 500 CDN edge PoPs simultaneously miss on a new 4-second `.m4s` segment, origin gets hit 500x. **Mitigation:** Request collapsing at CDN Shield + pre-pushing segments from MediaPackage to shield.
2. **Auth / Playback Token DB Bottleneck:** `1M RPS` hitting primary SQL for subscription checks. **Mitigation:** Cache entitlements in Redis + embed signed subscription claims in the client's JWT so token verification is stateless.
3. **NAT / Ephemeral Port Exhaustion:** High-volume telemetry collectors opening/closing HTTP/1.1 connections. **Mitigation:** HTTP/2 or HTTP/3 (QUIC) connection multiplexing + long-lived keep-alives.

---

## 9. Handling Unexpected Traffic (Spikes, Storms & Degradation)

- **10x / 100x Wicket Spike:** Pre-warmed API pods absorb initial burst; CDN absorbs 100% of `/home` and `/scorecard`.
- **"Panic Mode" Graceful Degradation Ladder:**
  1. **Level 1:** Shed non-essential personalization (serve generic trending home feed from CDN).
  2. **Level 2:** Disable live social chat, reactions, and interactive polls.
  3. **Level 3:** Drop telemetry/heartbeat sampling from 100% to 5%.
  4. **Level 4:** Bypass strict entitlement DB checks for free-tier live match streams (fail-open to playback) so paying and free users both watch uninterrupted.

---

## 10. Failure Scenarios Table

| Failure | Blast Radius | Detection | Mitigation |
| :--- | :--- | :--- | :--- |
| **Primary CDN PoP Congestion (ISP)** | Regional buffering spike | Real-time rebuffer % > 2% in region | Mid-stream manifest/player switch to secondary CDN. |
| **Transcoder / Encoder Crash** | Stream freeze for all viewers | Missing segment alarm (> 4s) | Hot-standby redundant MediaLive pipeline (active-active dual ingest). |
| **Redis Entitlement Cluster Down** | Users cannot start new streams | Redis error rate / timeout | Fail-open to stateless JWT validation or cached entitlement tier during live match. |
| **Push Notification Stampede** | 10M users hit `/home` in 5s | Edge 5xx / API latency spike | Staggered push cohorts + CDN-cached `/home` + client local fallback. |

---

## 11. Consistency & Correctness Choices

- **Video Segments:** *Immutable & Strongly Consistent per segment ID* (each 4s chunk is write-once, read-many).
- **Live Scorecard:** *Eventual Consistency (1–2s lag)* via CDN micro-caching; synced with video stream latency (~15–30s behind real life).
- **User Watch History / Telemetry:** *Eventual / Best-Effort* (lossy sampling allowed during panic mode).

---

## 12. Security & Abuse Prevention

- **Signed Playback URLs (Token Auth):** Short-lived HMAC/EdDSA tokens (`hdnea=...`) bound to IP/session prevent hotlinking and unauthorized restreaming.
- **DRM (Widevine / FairPlay):** Hardware-backed encryption for premium 1080p/4K feeds.
- **Edge WAF & Rate Limiting:** Block credential stuffing and scraper bots at the CDN edge before they reach `/playback/token`.

---

## 13. Observability & SLOs

- **SLOs:**
  - Playback start success rate: `> 99.9%`.
  - Video Rebuffer Ratio: `< 0.5%`.
  - API `/playback/token` `p99 < 150 ms`.
- **Key Metrics:** Real-time concurrency counter, per-ISP rebuffer rate, CDN cache hit ratio (`> 99.5%`), segment availability latency.

---

## 14. Cost & Efficiency

- **EC2 Spot + Predictive Pre-Warming:** Running 50,000+ cores 24/7 is prohibitively expensive when cricket spikes last 4–8 hours. Mixing Spot instances with ML-predicted pre-warming cuts compute cost dramatically.
- **ABR Bitrate Ladder Tuning:** Using Per-Title / Content-Aware encoding (and AV1/HEVC for supported devices) reduces average bitrate from `3.5 Mbps` to `2.5 Mbps`, saving `50 Tbps` of CDN egress (`40%` bandwidth savings at 50M concurrent).

---

## 15. Trade-Offs & Alternatives

| Decision | Chosen Approach | Alternative | Trade-Off |
| :--- | :--- | :--- | :--- |
| **Video Protocol** | HLS / LL-HLS & DASH over Multi-CDN | WebRTC (SFU) | WebRTC gives `< 1s` latency but cannot scale cost-effectively to 50M viewers via CDN caching; HLS trades 5–15s latency for infinite CDN scale. |
| **Scaling Strategy** | Predictive Pre-Warming | Pure Reactive HPA | Pre-warming wastes some idle compute before toss, but guarantees zero cold-start drops during 10-second wicket spikes. |
| **Scorecard Sync** | 2s CDN-cached polling | 50M WebSocket connections | Polling at CDN edge costs near-zero origin compute; 50M persistent WebSockets require massive stateful connection fleets. |

---

## 16. Curveball Follow-Up Questions

<details>
<summary>1. Why not use WebSockets for 50M live scorecard updates?</summary>

**Answer:** 50M concurrent WebSockets require ~800 GB–1.5 TB of RAM just for connection state, plus complex fan-out trees. Since the scorecard is identical for all 50M users and updates every ~5–15 seconds (each ball), a `GET /scorecard` endpoint with `Cache-Control: max-age=2` served from CDN edge absorbs 99.99% of traffic at negligible origin cost.

</details>

<details>
<summary>2. How do you prevent "spoiler" lag where the scorecard updates 20 seconds before the video stream?</summary>

**Answer:** Attach the broadcast **PTS (Presentation Timestamp)** or wall-clock offset to the scorecard event and delay displaying the new score on the client until the player's current video playback timestamp reaches that PTS.

</details>

<details>
<summary>3. What happens during a sudden rain delay when 30M viewers drop off and then all return 45 minutes later?</summary>

**Answer:** Keep a baseline warm pool during rain delays (do not scale down aggressively) and use gradual push notifications ("Play resuming!") combined with client-side jittered reconnects so the return wave is spread over 2–3 minutes.

</details>

<details>
<summary>4. How do you load-test for 50 million concurrent users?</summary>

**Answer:** Hotstar documented building **Project HULK**, a distributed load-testing framework spinning up thousands of geo-distributed EC2 instances to replay realistic user journeys (toss, innings break, wicket spikes) against production-like infrastructure.

</details>

<details>
<summary>5. How does Server-Side Ad Insertion (SSAI) work at 50M scale without melting the ad server?</summary>

**Answer:** Do not stitch personalized manifests for 50M individual users in real time. Group users into **cohort buckets** (e.g., 500–2,000 demographic/geo cohorts) so the CDN still caches 500–2,000 manifest variants with `99.9%+` hit rate, and prefetch ad decisioning ahead of the over break.

</details>

<details>
<summary>6. What if an entire AWS availability zone or region fails mid-match?</summary>

**Answer:** Run active-active ingest and packaging across two independent regions/AZs, with DNS/edge health checks automatically shifting CDN origin pulls to the healthy origin without interrupting cached edge playback.

</details>

---

## 17. Strong vs Weak Interview Answer

- **Weak Answer:** "Use AWS S3 + CloudFront for video, and Kubernetes autoscaling for APIs." (Ignores step-function wicket spikes where HPA is too slow, single-CDN limits at 100+ Tbps, and `1M RPS` auth/home storms.)
- **Strong Answer:** Distinguishes **video plane** (multi-CDN + origin shield + dual MediaLive ingest) from **control plane** (CDN-cached `/home`, pre-warmed Spot+On-Demand K8s, Panic Mode feature-shedding, cohort-based SSAI, and chaos-tested 50M load simulation).

---

## 18. DOCUMENTED / INFERRED / OUR DESIGN

- **DOCUMENTED:**
  - Disney+ Hotstar scaled past **59 million concurrent viewers** during the 2023 ICC Cricket World Cup, using AWS (`EC2`, `Kubernetes`, `MediaLive`, `MediaPackage`, `MediaConnect`), Spot+On-Demand predictive pre-warming, multi-CDN (including Akamai), **Project HULK** distributed load testing, and Panic Mode graceful degradation (Hotstar Engineering Blog / AWS Case Studies, 2019–2024, https://blog.hotstar.com/).
- **INFERRED:**
  - Exact cohort counts for SSAI, internal Redis cluster topologies, and specific CDN traffic split ratios are proprietary; inferred from standard large-scale live-streaming architectures.
- **OUR DESIGN:**
  - The 50M concurrent worked math (`125 Tbps` egress, `12.5M` segment RPS, `1.0M` wicket-spike API RPS, `500` pre-warmed pods) and the 4-level Panic Mode degradation ladder are our illustrative engineering design.

---

## 19. Sources & Further Reading
- Hotstar Engineering Blog (Scaling for Live Cricket, Project HULK): https://blog.hotstar.com/
- Google SRE Book — Addressing Cascading Failures (Ch. 22): https://sre.google/sre-book/addressing-cascading-failures/

---

**Navigation:** [Prev: Ticketmaster, BookMyShow & IRCTC](./26-ticketmaster-bookmyshow-irctc-waiting-rooms.md) | [Module Index](./README.md) | [Next: Flipkart Big Billion Days](./28-flipkart-big-billion-days-flash-sale.md)
