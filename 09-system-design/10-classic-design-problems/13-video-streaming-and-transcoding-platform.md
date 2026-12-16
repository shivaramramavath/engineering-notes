# Video Streaming & Transcoding Platform (Classic System Design Problem)

> Bandwidth-dominated VOD architecture (40+ Tbps egress) that splits uploads into parallel GOP-aligned chunks for DAG transcoding and serves adaptive-bitrate HLS/DASH segments from multi-tier CDNs.

| Metadata | Value |
| :--- | :--- |
| **Type** | Classic Design Problem |
| **Level** | Advanced |
| **Prerequisites** | [CDNs & Edge Caching](../../07-cs-fundamentals/system-design-fundamentals/README.md), [Task Queues & DAGs](../../06-project-patterns/README.md) |
| **Time to Read** | 30–35 minutes |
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
18. [Further Reading](#18-further-reading)

---

## 1. Requirements & Clarifying Questions

### Functional Requirements
- **Upload & Resumability:** Creators upload multi-GB videos reliably over flaky networks (chunked/resumable uploads).
- **Transcoding Pipeline:** Convert raw uploads into multiple resolutions (240p to 4K) and codecs (H.264, VP9, AV1) packaged as HLS/DASH segments.
- **Adaptive Bitrate (ABR) Playback:** Smooth playback on variable networks with fast startup (< 1 s TTFF — Time To First Frame) and minimal rebuffering.
- **Metadata & Search:** Video titles, descriptions, thumbnails, view counts.

### Non-Functional Requirements
- **Massive egress bandwidth:** Read-to-write ratio is ~100:1+ in bytes; playback egress dominates everything.
- **High availability:** 99.99% playback availability; transcoding can be asynchronous (eventual consistency of a few minutes for high-res rungs).

### Clarifying Questions to Ask
1. *VOD (YouTube/Netflix) or Live Streaming?* (This note covers **VOD + Transcoding**; Live Streaming is covered in `./14-live-streaming-and-low-latency-chat.md`.)
2. *Do we need DRM (Widevine/FairPlay) or public playback?* (Mention signed URLs / tokenized manifests + optional CENC DRM.)

---

## 2. Capacity Estimation (Worked Math)

**Assumptions (illustrative):**
- **DAU:** 200,000,000 (200M)
- **Videos watched per DAU:** 4/day | **Avg watch duration:** 5 min
- **Average streaming bitrate:** 5 Mbps (blended 720p/1080p)
- **Peak factor:** 3x average
- **Uploads:** 500 hours of raw video uploaded per minute (~3 GB/hour raw, 2.5x storage multiplier after encoding 6–8 ABR ladder rungs)

**Worked Calculations:**
- **Daily Views & View QPS:**
  - $200{,}000{,}000 \times 4 = 800{,}000{,}000\text{ views/day}$
  - **Avg:** $800{,}000{,}000 \div 86{,}400 \approx 9{,}259\text{ views/s}$ | **Peak (3x):** $\approx 27{,}778\text{ views/s}$
- **Concurrent Viewers & Playback Egress:**
  - **Avg concurrent:** $200{,}000{,}000 \times \frac{4 \times 5}{1440} \approx 2{,}777{,}778$
  - **Peak concurrent (3x):** $\approx 8{,}333{,}333\text{ viewers}$
  - **Peak Egress Bandwidth:** $8{,}333{,}333 \times 5\text{ Mbps} \approx 41.67\text{ Tbps}$
  - **10x / 100x Spike:** 416 Tbps / 4.17 Pbps (must be absorbed by ISP-embedded edge CDN caches!)
- **Upload & Transcoded Storage:**
  - **Daily uploaded hours:** $500 \times 1440 = 720{,}000\text{ hours/day}$
  - **Raw upload:** $720{,}000 \times 3\text{ GB} = 2{,}160\text{ TB/day}$ (~2.16 PB/day)
  - **Transcoded ABR output (2.5x):** $5{,}400\text{ TB/day}$ (~5.4 PB/day)

---

## 3. API Design

- **Initiate Upload (`POST /v1/videos/uploads`):** Returns `video_id` + resumable upload session URL (TUS / S3 Multipart).
- **Get Playback Manifest (`GET /v1/videos/{video_id}/manifest.m3u8`):** Returns HLS/DASH master playlist listing available bitrates/codecs and CDN segment URLs.
- **Heartbeat / QoE Telemetry (`POST /v1/telemetry/qoe`):** Reports buffer health, bitrate switches, and rebuffer events.

---

## 4. Data Model & Storage Choices

1. **Metadata DB (Vitess / Sharded MySQL or Postgres 18):**
   - `videos(video_id, creator_id, status, duration_ms, manifest_url, created_at)`
   - `video_renditions(video_id, codec, resolution, bitrate_kbps, status)`
2. **Raw & Transcoded Segment Store (Object Storage — S3):**
   - Immutable 2–6 second `.m4s` / `.ts` media segments + `.m3u8`/`.mpd` manifests.
3. **Edge & Mid-Tier Cache (Multi-Tier CDN + ISP Embedded Caches):**
   - Hot/viral videos cached in NVMe/RAM inside ISP POPs; long-tail videos served from Regional Origin Shield -> S3.

---

## 5. High-Level Architecture & Request Flows

```mermaid
flowchart LR
    CR["Creator"] -->|"Resumable Chunk Upload"| S3R["Raw Object Store (S3)"]
    S3R -->|"Upload Complete Event"| DAG["Transcoding DAG Orchestrator"]
    DAG -->|"Split by GOP"| K["Job Queue (Kafka / SQS)"]
    K -->|"Parallel Encode"| W["GPU/CPU Transcode Workers"]
    W -->|"Segments + Manifests"| S3T["Transcoded S3 Origin"]
    V["Viewer Player (ABR)"] -->|"Manifest + Segments"| CDN["Edge CDN / ISP Cache"]
    CDN -->|"Cache Miss"| SH["Origin Shield"]
    SH --> S3T
    V -->|"View/Metadata"| API["Playback API + Metadata DB"]
```

*Legend: Creators upload raw chunks directly to S3; a DAG splits videos at keyframe (GOP) boundaries for parallel worker transcoding. Viewers stream immutable ABR segments through a shielded multi-tier CDN.*

---

## 6. Deep Dives (Hardest Parts)

### 6.1 Parallel GOP-Aligned Transcoding (Cutting Latency from Hours to Minutes)
- Encoding a 2-hour 4K movie sequentially on one machine takes hours.
- **Solution (Split-and-Stitch DAG):**
  1. **Inspect & Split:** Lightweight preprocessor scans the raw video header/keyframes and splits it into independent **GOP (Group of Pictures)** chunks (e.g., 10–30 second segments aligned on I-frames).
  2. **Parallel Encode:** Dispatch `N chunks x M renditions` to stateless transcoding workers in parallel. Encode **360p/720p H.264 first** (fast!) so the video becomes playable within 30–60 seconds, while expensive **4K / AV1** rungs finish asynchronously.
  3. **Package:** Stitch segments into HLS/DASH playlists (fMP4 / CMAF so one set of segments serves both HLS and DASH!).

### 6.2 Adaptive Bitrate (ABR) & Fast Startup
- Players start with the **manifest** (cached at edge) and fetch Segment 1 at a conservative medium-low bitrate (e.g., 480p) to guarantee **TTFF < 1 s**, then measure throughput and step up to 1080p/4K seamlessly because all rungs share identical 2–4 second segment boundaries.

### 6.3 Per-Title Encoding
- A static bitrate ladder wastes bytes on simple cartoons/slideshows and starves high-motion sports. Run a quick complexity analysis (CRF / VMAF probe) per video to tailor the bitrate ladder, cutting egress bandwidth by 20–30% at equal visual quality.

---

## 7. The Scaling Path (1x -> 10x -> 100x -> Multi-Region)

| Scale | Peak Egress | Architecture Changes |
| :--- | :--- | :--- |
| **1x** | 41.7 Tbps | Multi-CDN (Cloudflare/Akamai/Fastly) + Origin Shield + S3 + auto-scaling transcode workers. |
| **10x** | 417 Tbps | Deploy **custom ISP-embedded CDN appliances** (like Netflix Open Connect) in major telcos so 90%+ of video bytes never cross transit links. |
| **100x** | 4.17 Pbps | **Pre-position** trending/new-release segments onto ISP edge disks during off-peak hours (nighttime) before daytime/evening traffic hits. |
| **Multi-Region** | Global | Replicate hot video segments across regional S3 origins; DNS/Anycast routes viewers to nearest healthy CDN POP; Metadata DB read-replicated globally. |

---

## 8. Bottlenecks & Hot Spots

1. **Origin Stampede on Newly Published Viral Video:** Creator with 50M subscribers drops a video; 1M viewers request `seg_001.m4s` in the first second.
   - **Fix:** **Origin Shield + Request Coalescing (Singleflight)** at every CDN tier—1M edge misses collapse into 1 S3 GET per shield.
2. **Transcoding Queue Backlog:** Huge upload spike (e.g., global event) creates 10x raw hours.
   - **Fix:** Priority queues—publish **fast 480p/720p H.264** first for all uploads; defer **AV1 / 4K** transcoding to off-peak spot/preemptible GPU instances!

---

## 9. Handling Unexpected Traffic (Spikes, Storms & Degradation)

- **Viral Release / Super Bowl Highlight Spike (10x–100x):**
  - **Defense:** Immutable segment URLs (`Cache-Control: public, max-age=31536000, immutable`) ensure 99%+ CDN hit ratio. Multi-CDN traffic steering shifts load away from congested CDN providers in real time using client QoE telemetry.
- **Graceful Degradation under Regional Egress Saturation:**
  - Cap maximum served ABR rung at **1080p or 720p** (temporarily hiding 4K from manifests for non-premium users) to cut egress bandwidth by 50–70% instantly without dropping a single playback session!
- **View-Count Hot Row Contention:** Never run `UPDATE videos SET views = views + 1` on every play! Buffer view events in Kafka -> Flink/Redis HyperLogLog + batched flush every 30 s.

---

## 10. Failure Scenarios Table

| Failure | Impact | Detection | Automated Mitigation |
| :--- | :--- | :--- | :--- |
| **Transcode worker crashes mid-chunk** | Single 10s GOP delayed | Visibility timeout / Spot preemption notice | Queue re-dispatches that single GOP chunk to another worker (idempotent S3 key). |
| **Primary CDN POP outage** | Rebuffering in one metro | Client QoE telemetry spike | Multi-CDN DNS/manifest steering switches client segment URLs to backup CDN mid-stream. |
| **Corrupt source codec / malformed upload** | Transcode worker OOM/hang | Worker exit code / 2x timeout | Quarantine job after 2 retries; mark video `FAILED_UNSUPPORTED_FORMAT` without blocking queue. |
| **S3 Origin slow** | Cache-miss startup latency | Origin p99 > 500 ms | Origin Shield coalescing + multi-region S3 failover. |

---

## 11. Consistency & Correctness Choices

- **Eventual Consistency for Uploads & Views:** Video becomes playable as soon as the first low-res rung + manifest are written; high-res rungs and view counts converge asynchronously.
- **Immutable Segments:** Never overwrite a `.m4s` segment URL; if a video is re-encoded, bump a version prefix (`/v2/seg_001.m4s`) so stale CDN caches never mix incompatible frames.

---

## 12. Security & Abuse Prevention

- **Signed Manifests / Cookies:** Short-lived HMAC/JWT tokens (`exp`, `ip_prefix`, `video_id`) validated at the CDN edge to prevent hotlinking and unauthorized scraping.
- **Upload Bombs (Zip/Pixel Bombs):** Validate video container headers in a sandboxed FFmpeg probe container with strict CPU/RAM/disk `ulimit`s before splitting.

---

## 13. Observability & SLOs

- **SLOs:** Playback availability $\ge 99.99\%$; Rebuffer ratio < 0.5% of watch hours; Startup TTFF p95 < 1.0 s.
- **Key Metrics:** CDN cache hit ratio (target > 98%), QoE bitrate downgrades, transcode time-to-playable (p95).

---

## 14. Cost & Efficiency

- **Dominant Cost:** Egress bandwidth (41+ Tbps) and transcoding compute (5.4 PB/day output).
- **Optimizations:**
  - **Only transcode expensive rungs (4K / AV1) on demand or by popularity:** Transcode 360p/720p H.264 for all uploads; only spend GPU cycles on AV1 (which saves 30–40% bandwidth!) for the top 5–10% of videos that generate 90% of views!
  - **CMAF packaging:** One set of fMP4 segments serves both HLS and DASH (halves origin/CDN storage).
  - **Spot/Preemptible instances** for non-urgent AV1/4K batch rungs.

---

## 15. Trade-Offs & Alternatives

| Choice | Alternative | Why Chosen / Trade-Off |
| :--- | :--- | :--- |
| **GOP-Parallel Transcoding** | Single-node sequential FFmpeg | Cuts time-to-playable from hours to ~30 seconds; requires keyframe splitter + segment stitcher. |
| **Selective AV1 (Top 10% videos)** | Encode AV1 for 100% of uploads | Avoids burning massive GPU cost on 0-view long-tail uploads while saving 30%+ egress on viral videos. |
| **Multi-CDN + Origin Shield** | Single CDN / direct S3 | Survives CDN outages and prevents viral origin stampedes. |

---

## 16. Curveball Follow-Up Questions

<details>
<summary>1. Why encode H.264 for everything and AV1 only for popular videos?</summary>

- **Answer:** Power-law distribution: ~10% of videos drive ~90% of watch time. AV1 encoding is 5–20x more CPU/GPU-intensive than H.264. Encoding AV1 for a video that gets 3 views wastes far more compute money than it saves in bandwidth. Trigger AV1 encoding only once a video crosses a view-velocity threshold.
</details>

<details>
<summary>2. How do you achieve sub-1-second Time To First Frame (TTFF)?</summary>

- **Answer:** (1) Inline or pre-fetch the initial manifest, (2) keep segments short (2 s) and start playback on the first **low/medium bitrate** segment (480p) cached at the edge, and (3) pre-connect TLS/QUIC (HTTP/3) when the user hovers/scrolls near a video thumbnail.
</details>

<details>
<summary>3. What happens if a creator deletes or edits a video, but millions of segments are cached on CDNs with `max-age=1 year`?</summary>

- **Answer:** The **manifest** (`.m3u8`) has a short TTL (or is purged via CDN Instant Purge API on delete/edit), and signed segment URLs expire quickly. Without the manifest or valid signature, cached segments are inaccessible.
</details>

<details>
<summary>4. How do you generate scrubbing preview thumbnails (the hover bar) efficiently?</summary>

- **Answer:** During transcoding, extract 1 frame every 5–10 seconds, pack 50–100 small JPEGs into a single **sprite sheet** image + a WebVTT coordinate file. That way the player downloads 1 HTTP image instead of 100 tiny thumbnails.
</details>

<details>
<summary>5. How do you handle duplicate video uploads (e.g., 1,000 users upload the exact same viral clip)?</summary>

- **Answer:** Compute a fast perceptual hash (or exact file SHA-256) post-upload. If an identical raw file was already transcoded, reuse the existing transcoded segments (or symlink the manifest) and skip the entire GPU transcode job.
</details>

---

## 17. Strong vs Weak Interview Answer

| Aspect | Weak Answer | Strong Answer |
| :--- | :--- | :--- |
| **Transcoding** | "Upload video to server, run FFmpeg, save MP4." | Resumable chunk upload -> **GOP-aligned DAG split** -> parallel workers (fast 480p/720p first, selective AV1 for hot videos) -> CMAF HLS/DASH. |
| **Delivery & Spikes** | "Put S3 behind CloudFront." | Multi-tier CDN + **Origin Shield coalescing** + ISP-embedded caches + dynamic 4K->720p cap during egress storms. |
| **View Counts** | "`UPDATE videos SET views = views + 1`." | Async Kafka/Flink buffered aggregation. |

---

## 18. Further Reading
- [Netflix Tech Blog — Open Connect & Per-Title Encoding](https://netflixtechblog.com/)
- [HTTP/3 & QUIC (RFC 9114 / RFC 9000)](https://www.envoyproxy.io/)

---

**Navigation:** [Prev: File Storage, Sync & Deduplication](./12-file-storage-sync-and-deduplication.md) | [Module Index](./README.md) | [Next: Live Streaming & Low-Latency Chat](./14-live-streaming-and-low-latency-chat.md)
