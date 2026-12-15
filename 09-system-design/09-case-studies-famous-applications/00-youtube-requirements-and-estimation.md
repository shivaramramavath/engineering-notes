# YouTube: Requirements & Capacity Estimation (`00`)

> **Case Study Part 1 (`00` of `11`)** — Establishing functional/non-functional requirements, SLOs, and back-of-the-envelope capacity math for a global video platform ingesting **500+ hours of video per minute** (**DOCUMENTED**) and serving multi-terabit-per-second adaptive streams (**OUR DESIGN**).

| Metadata | Value |
| :--- | :--- |
| **Type** | Real-World Case Study (Part `00`: Requirements & Estimation) |
| **Level** | Advanced |
| **Prerequisites** | [Back-of-the-Envelope Estimation](../00-foundations/03-back-of-the-envelope-estimation.md), [SLO, SLI, SLA](../00-foundations/07-slo-sli-sla-and-error-budgets.md) |
| **Time to Read** | 25–35 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [Source Discipline: DOCUMENTED vs INFERRED vs OUR DESIGN](#1-source-discipline-documented-vs-inferred-vs-our-design)
2. [Requirements & Clarifying Questions](#2-requirements--clarifying-questions)
3. [Capacity Estimation (Worked Math)](#3-capacity-estimation-worked-math)
4. [High-Level System Boundary](#4-high-level-system-boundary)
5. [Scaling Trajectory (1x -> 10x -> 100x)](#5-scaling-trajectory-1x---10x---100x)
6. [Handling Unexpected Traffic (Flash Crowds & Upload Storms)](#6-handling-unexpected-traffic-flash-crowds--upload-storms)
7. [Curveball Follow-Up Questions](#7-curveball-follow-up-questions)
8. [Sources & Further Reading](#8-sources--further-reading)

---

## 1. Source Discipline: DOCUMENTED vs INFERRED vs OUR DESIGN

| Category | What Is Covered in This Note |
| :--- | :--- |
| **DOCUMENTED** | YouTube's official upload volume of **500+ hours of video uploaded every minute** (720,000 hours/day, ~82 years/day), announced May 2019 and maintained on YouTube Official Blog / Press (`https://blog.youtube/`). YouTube's origin of **Vitess** (2010) for MySQL horizontal scaling (`https://vitess.io/docs/`). |
| **INFERRED** | Because YouTube does not publish exact internal daily active view counts, average watch-time bitrates, or raw byte-per-minute ingress totals, we infer architectural bounds (e.g., multi-codec ABR storage multipliers, edge-heavy egress ratios) from standard video engineering and Google's published VCU/GGC architectures. |
| **OUR DESIGN** | All specific DAU/view counts (`5B views/day`), average video durations (`10 min`), raw bitrates, and QPS/Tbps figures below are **illustrative** engineering assumptions used to size the reference architecture. |

---

## 2. Requirements & Clarifying Questions

### Functional Requirements (Scope of Notes `00`–`05`)
1. **Resumable Video Upload:** Creators upload multi-GB videos reliably over flaky mobile/desktop networks with pause/resume and deduplication.
2. **Distributed Transcoding:** Ingested raw videos are validated, split, and transcoded into an Adaptive Bitrate (ABR) ladder (`240p`–`4K`) across multiple codecs (`H.264`, `VP9`, `AV1`) so low-res playback is available within minutes.
3. **Metadata & Tiered Storage:** Store video metadata, creator channels, and permissions with strong transactional integrity; tier video segments across hot/warm/cold storage.
4. **Global Adaptive Playback:** Stream video smoothly via DASH/HLS with minimal buffering (`< 2s` startup latency) using edge caches.
5. **Engagement Signals:** Track high-velocity view counts, likes/dislikes, and nested comments at global scale.

*(Search/recommendations, live streaming, monetization/ads, Content ID, and multi-region failover are covered in parts `06`–`11`.)*

### Non-Functional Requirements & SLOs (**OUR DESIGN**)
- **Availability:** `99.99%` for video playback control plane & CDN delivery; `99.95%` for upload initiation (uploads are resumable).
- **Durability:** `11 nines` (`99.999999999%`) for uploaded master video objects and transcode outputs across multi-zone/multi-region erasure-coded storage.
- **Latency Targets:**
  - Playback start (Time-To-First-Frame, TTFF): `p95 < 1.5 s`, `p99 < 2.5 s`.
  - Metadata API (watch page load): `p99 < 150 ms`.
  - Time-to-Publish (360p playable after upload completes): `p95 < 2–5 min` for short/medium videos.
- **Consistency Model:**
  - Video metadata edits (title, privacy/visibility, takedowns): **Strong/read-your-writes** consistency for creator & moderation states.
  - View counts & likes: **Eventual consistency** (bounded staleness of seconds to minutes; audited for fraud).
- **Read:Write Ratio:** Heavily read-skewed for video bytes (`~1000:1` to `10,000:1` egress vs ingress bytes), while metadata/engagement writes (views, likes, comments) have high write velocity.

---

## 3. Capacity Estimation (Worked Math)

All calculations below were verified via `E:\Learning\SD-scratch\youtube_part1_sim.py`.

### A. Ingestion & Storage Math
- **DOCUMENTED Baseline:** `500 hours` of video uploaded per minute.
  $$\text{Hours/day} = 500 \times 60 \times 24 = 720{,}000 \text{ hours/day}$$
- **Illustrative Upload QPS (`OUR DESIGN`):** Assume average uploaded video duration $= 10\text{ minutes}$:
  $$\text{Videos/day} = \frac{720{,}000 \times 60}{10} = 4{,}320{,}000 \text{ videos/day}$$
  $$\text{Upload QPS}_{\text{avg}} = \frac{4{,}320{,}000}{86{,}400} = 50.0 \text{ videos/sec}$$
  $$\text{Upload QPS}_{\text{peak (3x)}} = 50.0 \times 3 = 150.0 \text{ videos/sec}$$
- **Raw Ingress Bandwidth (`OUR DESIGN`):** Assume illustrative average raw upload rate $= 50\text{ MB/min}$ ($\approx 6.67\text{ Mbps}$, typical compressed 1080p upload):
  $$\text{Raw Ingress/min} = 500 \times 60 \times 50\text{ MB} = 1{,}500{,}000\text{ MB/min} = 1.5\text{ TB/min}$$
  $$\text{Raw Ingress/day} = 1.5\text{ TB/min} \times 1{,}440\text{ min/day} = 2{,}160.0\text{ TB/day} = 2.16\text{ PB/day}$$
  $$\text{Sustained Ingress Bandwidth} = \frac{1.5\text{ TB} \times 8\text{ bits/byte}}{60\text{ s}} = 200.0\text{ Gbps avg } (600\text{ Gbps peak at 3x})$$
- **Transcoded Storage Footprint (`OUR DESIGN`):** An ABR ladder across `H.264`, `VP9`, and `AV1` (`240p` to `4K`) adds roughly `2.5x` the raw upload size across all renditions (lower resolutions are small; `4K` is selective):
  $$\text{New Transcoded Storage/day} = 2.16\text{ PB} \times 2.5 = 5.40\text{ PB/day}$$
  $$\text{New Storage/year} = 5.40\text{ PB/day} \times 365 = 1{,}971\text{ PB/year} \approx 1.971\text{ EB/year}$$
  *(Note: With 3x replication or `1.5x` Reed-Solomon erasure coding overhead, raw physical disk growth is `~3.0 EB/year` for erasure-coded cold/warm tiers.)*

### B. Playback & Egress Math (`OUR DESIGN` — Illustrative)
- **Assumptions:** `5 billion` video views/day, average watch duration $= 8\text{ minutes}$ (`480 s`), average delivered bitrate across mobile/desktop/TV $= 3.5\text{ Mbps}$.
- **Watch Page QPS:**
  $$\text{Watch QPS}_{\text{avg}} = \frac{5 \times 10^9}{86{,}400} \approx 57{,}870\text{ views/sec}$$
  $$\text{Watch QPS}_{\text{peak (3x)}} \approx 173{,}611\text{ views/sec}$$
- **Daily Egress Volume & Bandwidth:**
  $$\text{Bytes/view} = \frac{480\text{ s} \times 3.5 \times 10^6\text{ bps}}{8} = 210\text{ MB/view}$$
  $$\text{Daily Egress} = 5 \times 10^9 \times 210\text{ MB} = 1.050\text{ EB/day}$$
  $$\text{Egress Bandwidth}_{\text{avg}} = \frac{1.050 \times 10^{18}\text{ bytes} \times 8}{86{,}400\text{ s}} = 97.22\text{ Tbps}$$
  $$\text{Egress Bandwidth}_{\text{peak (3x)}} = 97.22 \times 3 = 291.67\text{ Tbps}$$

### Summary Table

| Metric | Daily Volume | Average Rate | Peak Rate (`3x`) | Label |
| :--- | :--- | :--- | :--- | :--- |
| **Video Hours Uploaded** | `720,000 hrs` | `500 hrs/min` | `1,500 hrs/min` | **DOCUMENTED** (avg) |
| **Videos Uploaded** | `4.32M videos` | `50 videos/sec` | `150 videos/sec` | **OUR DESIGN** (illustrative) |
| **Raw Upload Ingress** | `2.16 PB` | `200.0 Gbps` | `600.0 Gbps` | **OUR DESIGN** (illustrative) |
| **New Transcoded Storage** | `5.40 PB` (`1.971 EB/yr`) | `62.5 GB/sec` | `187.5 GB/sec` | **OUR DESIGN** (illustrative) |
| **Video Views** | `5.0B views` | `57,870 req/s` | `173,611 req/s` | **OUR DESIGN** (illustrative) |
| **Video Egress** | `1.050 EB` | `97.22 Tbps` | `291.67 Tbps` | **OUR DESIGN** (illustrative) |

---

## 4. High-Level System Boundary

```mermaid
flowchart LR
    U["Creator Client"] -->|Resumable HTTPS| ING["Upload Edge & Gateway"]
    ING -->|Raw Chunks| OBJ["Object Storage (Raw)"]
    ING -->|Metadata| META["Metadata Tier (Vitess / Spanner)"]
    OBJ -->|Trigger DAG| TRAN["Distributed Transcoder (VCUs)"]
    TRAN -->|ABR Segments| SEG["Tiered Segment Store"]
    SEG -->|Origin Fill| SHD["Origin Shield"]
    SHD -->|Cache Fill| CDN["Edge CDN / ISP GGC Nodes"]
    V["Viewer Client"] -->|DASH / HLS| CDN
    V -->|Watch / Engage| ENG["Engagement & Counters"]
```

**Legend:**
- **Write/Ingest Path:** `Creator -> Upload Edge -> Object Storage -> Transcoder DAG -> Tiered Segment Store`.
- **Read/Playback Path:** `Viewer -> Edge CDN / GGC -> Origin Shield -> Tiered Segment Store`, with control metadata served from `Metadata Tier` and engagement writes buffered asynchronously.

---

## 5. Scaling Trajectory (1x -> 10x -> 100x)

| Dimension | `1x` (Startup / MVP) | `10x` (Regional Scale) | `100x` (Global YouTube Scale) |
| :--- | :--- | :--- | :--- |
| **Upload** | Single-region HTTPS upload to S3/GCS | Resumable chunked uploads (`308`), regional upload PoPs | Anycast upload edges, client-side dedup hash, multi-region raw staging |
| **Transcoding** | Single `ffmpeg` worker pool on VMs | GOP split-and-stitch across autoscaled worker VMs | Custom ASICs (**DOCUMENTED**: Google VCUs), DAG scheduler, priority queues (`360p` first) |
| **Metadata** | Single primary-replica SQL DB | Read replicas + Redis cache; vertical partitioning | Horizontal sharding (**DOCUMENTED**: Vitess), Spanner for global control state |
| **Delivery** | Origin + commercial CDN | Multi-CDN + Origin Shield | ISP-embedded edge appliances (**DOCUMENTED**: Google Global Cache / GGC) |
| **Engagement** | Direct `UPDATE count = count + 1` | Redis `INCR` + periodic DB flush | Sharded counters + worker-level write buffering + approximate counting |

---

## 6. Handling Unexpected Traffic (Flash Crowds & Upload Storms)

At `97+ Tbps` baseline egress, a **10x global spike** (`~1 Pbps`?) or **100x localized spike** on a single resource breaks naive architectures:
1. **Viral Premiere / Breaking News Flash Crowd (100x on 1 Video):**
   - *Failure mode:* Millions of viewers request the exact same manifest and `Segment_0` simultaneously. If edge caches miss, they stampede the Origin Shield and Segment Store (**thundering herd**).
   - *Mitigation:* Request coalescing (singleflight) at Edge PoP and Origin Shield so only **one** origin fetch occurs per missing segment; pre-warming GGC nodes for scheduled premieres; serving stale-while-revalidate manifests.
2. **Global Event Upload Storm (10x–100x Uploads):**
   - *Failure mode:* A major live event (e.g., eclipse, World Cup final) triggers millions of simultaneous mobile uploads, saturating transcoding queues and delaying *all* creators.
   - *Mitigation:* Decouple upload acceptance from transcoding via durable queues; enforce **per-creator token-bucket rate limits**; shed load on `4K`/`AV1` transcodes first while preserving `360p`/`720p` fast-path; use Google SRE overload practices (client-side exponential backoff + jitter, adaptive concurrency limits).
3. **Retry Storm After Partial Outage:**
   - *Failure mode:* If an upload gateway or metadata shard blips for 10 seconds, `60,000+` concurrent uploaders (at 10x) retry immediately in lockstep, keeping the service pinned in a death spiral.
   - *Mitigation:* Mandatory jittered exponential backoff on `308`/`503` responses, `Retry-After` headers, and circuit breakers at the gateway layer ([Google SRE Book Ch. 21](https://sre.google/sre-book/handling-overload/)).

---

## 7. Curveball Follow-Up Questions

<details>
<summary>1. Why does egress bandwidth (97 Tbps) dwarf ingress bandwidth (200 Gbps) by ~500x, and how does that dictate the architecture?</summary>

Video is **write-once, read-millions-of-times** for popular content. Because `200 Gbps` of ingress is small enough to ingest into a handful of regional data centers, we can afford heavy compute (multi-pass transcoding, Content ID, perceptual hashing) on the write path. Conversely, `97–292 Tbps` of egress cannot physically traverse centralized data center uplinks economically—forcing us to push bytes as close to the ISP eyeball network as possible (Google Global Cache).
</details>

<details>
<summary>2. What happens to our capacity math if 4K (2160p) adoption jumps from 5% to 50% of views?</summary>

Average delivered bitrate jumps from `3.5 Mbps` to `~12–15 Mbps` (a `3.5x–4.3x` increase), pushing average egress from `97 Tbps` to `~340–415 Tbps` and peak egress past `1 Pbps`. Storage also grows because `4K` renditions dominate the ABR ladder size. This is why YouTube invests heavily in **AV1** (20–30%+ bitrate savings over VP9) and **VCU hardware accelerators** to make AV1 encoding economically viable at scale.
</details>

<details>
<summary>3. Why not transcode on-the-fly (just-in-time) at the edge instead of pre-transcoding 12+ renditions?</summary>

For the **head** of the Zipf distribution (top 1–10% of videos receiving 50–70%+ of views), pre-transcoding once and caching static segments across thousands of edge nodes is orders of magnitude cheaper than transcoding per viewer. However, for the **extreme long tail** (videos with 0–5 views), pre-transcoding `AV1` + `4K` wastes massive compute and storage—so **lazy/tiered transcoding** (transcoding `360p/720p` immediately, and `AV1/4K` only once a view-velocity threshold is crossed) is a critical cost optimization.
</details>

<details>
<summary>4. How do you estimate concurrent uploaders if average upload time doubles on slow 3G mobile networks?</summary>

By **Little's Law** ($L = \lambda \cdot W$): at $\lambda = 50\text{ uploads/sec}$, if average upload duration $W$ rises from `120 s` to `240 s`, concurrent active upload sessions double from `6,000` to `12,000` (or `120,000` at 10x). This requires stateless upload gateways that do not hold local disk/memory buffers per connection, instead persisting chunk state in distributed storage.
</details>

<details>
<summary>5. If a creator deletes a copyrighted or private video, how fast must it disappear from 292 Tbps of CDN caches?</summary>

Metadata visibility (watch page, search index, signed URL generation) is invalidated within seconds via strongly consistent metadata + pub/sub invalidation. For already-cached CDN segments, we issue asynchronous **cache purge** broadcasts to edge PoPs/GGC nodes and use short-lived signed segment tokens so players cannot fetch subsequent segments once authorization is revoked.
</details>

<details>
<summary>6. How do you prevent a single botnet from exhausting the 500 hrs/min transcoding pipeline with garbage 10-hour black-screen videos?</summary>

Before any video enters the expensive VCU/CPU transcoding DAG, the ingestion pipeline runs lightweight **preflight validation** (container/codec header inspection, duration/file-size quotas per channel reputation tier, perceptual/black-frame sampling, and cryptographic hash dedup against known spam/duplicates). Unverified accounts face strict daily upload-hour quotas.
</details>

---

## 8. Sources & Further Reading
- **YouTube Official Blog / Press (500+ hours/min):** [https://blog.youtube/](https://blog.youtube/)
- **Vitess Documentation (YouTube MySQL Horizontal Scaling):** [https://vitess.io/docs/](https://vitess.io/docs/)
- **Google SRE Book — Handling Overload (Ch. 21):** [https://sre.google/sre-book/handling-overload/](https://sre.google/sre-book/handling-overload/)
- **Google SRE Book — Addressing Cascading Failures (Ch. 22):** [https://sre.google/sre-book/addressing-cascading-failures/](https://sre.google/sre-book/addressing-cascading-failures/)
- **ASPLOS 2021 — Warehouse-Scale Video Acceleration (VCU):** [https://research.google/pubs/warehouse-scale-video-acceleration-co-design-and-deployment-in-the-wild/](https://research.google/pubs/warehouse-scale-video-acceleration-co-design-and-deployment-in-the-wild/)

---

**Navigation:** [Module Index](./README.md) | [Next: 01 Upload & Resumable Ingestion](./01-youtube-upload-and-resumable-ingestion.md)
