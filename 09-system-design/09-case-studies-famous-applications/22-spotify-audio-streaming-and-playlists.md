# Spotify: Audio Streaming, Playlists & Recommendations (Real-World Case Study)

> A global audio streaming platform delivering low-latency, stutter-free playback across hundreds of millions of users by separating a lightweight metadata control plane from a CDN-backed audio data plane.

| Metadata | Value |
| :--- | :--- |
| **Type** | Real-World Case Study |
| **Level** | Advanced |
| **Prerequisites** | [CDNs & Edge Caching](../03-building-blocks/README.md), [HTTP Range Requests & BBR](../01-foundations/README.md), [NoSQL & Caching](../03-building-blocks/README.md) |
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
- **Instant Audio Playback:** Start playback in <200 ms, support seeking, adaptive bitrate (96 / 160 / 320 kbps + lossless), and gapless crossfade.
- **Playlists & Library:** Create, reorder, and share playlists (up to 10,000+ tracks); collaborative playlists; offline downloads with DRM.
- **Search & Personalized Discovery:** Search tracks/artists/podcasts; serve personalized home feeds ("Discover Weekly", "Daily Mix").
- **Play-Count & Royalty Tracking:** Log every stream >= 30 seconds accurately for artist royalty payouts and analytics.

### Non-Functional Requirements
- **Playback Start Latency:** p95 < 250 ms from tap to first audio frame.
- **Zero Stutter:** <0.1% rebuffer rate even on fluctuating 3G/4G/5G mobile networks.
- **Availability:** 99.99% for playback; offline cached playback continues working even during total backend outages.
- **Bandwidth Scale:** Terabits per second of global audio egress.

---

## 2. Capacity Estimation (Worked Math)

> **Note:** The numbers below are **illustrative** sizing estimates, not official Spotify internal metrics.

### Assumptions (Illustrative)
- **DAU:** 250 million daily active listeners.
- **Listening Time:** Average 60 minutes/day (3,600 seconds/day).
- **Average Audio Bitrate:** 160 kbps = 20 KB/sec.
- **Control Plane API Calls:** ~50 calls/user/day (track metadata, playlists, search, playback events).
- **Audio Catalog:** 100 million tracks $\times$ 4 encoded bitrates $\times$ 4 MB avg file size.

### Bandwidth, QPS & Storage Math
- **Daily Audio Egress:**
  $$250 \times 10^6 \times 3{,}600 \text{ s} \times 20 \text{ KB/s} = 18.00 \text{ PB/day}$$
- **Average Egress Bandwidth:**
  $$\frac{18.00 \times 10^{15} \text{ bytes} \times 8}{86{,}400 \text{ s}} \approx 1{,}666.7 \text{ Gbps} \quad (1.67 \text{ Tbps})$$
- **Peak Egress Bandwidth (3x commute/evening peak):**
  $$1{,}666.7 \times 3 = 5{,}000.0 \text{ Gbps} \quad (5.00 \text{ Tbps})$$
- **Control Plane API QPS:**
  $$\text{Avg} = \frac{250 \times 10^6 \times 50}{86{,}400} \approx 144{,}676 \text{ QPS}, \quad \text{Peak (3x)} \approx 434{,}028 \text{ QPS}$$
- **Encoded Audio Catalog Storage:**
  $$100 \times 10^6 \times 4 \times 4 \text{ MB} = 1.60 \text{ PB}$$
  *(Tiny compared to video! A 1.6 PB catalog fits easily in regional origin clusters, and the top 5% hot tracks fit in RAM/NVMe at CDN edge POPs.)*

---

## 3. API Design

### 1. Resolve Track Playback (`GET /v1/tracks/{track_id}/playback?quality=high`)
- **Response (`200 OK`):**
  ```json
  {
    "track_id": "trk_8821",
    "codec": "ogg_vorbis_160",
    "cdn_url": "https://audio-cdn.example.com/v1/obj/trk_8821_160.ogg?sig=...",
    "prefetch_first_chunk_kb": 512,
    "drm_license_token": "eyJ..."
  }
  ```

### 2. Chunked Audio Fetch (Client -> Edge CDN)
```http
GET /v1/obj/trk_8821_160.ogg?sig=...
Range: bytes=0-524287
```
- **Response (`206 Partial Content`):** Returns the first 512 KB (~25 seconds of audio) immediately. Client pre-fetches the next track's first 512 KB ~10 seconds before the current track ends.

### 3. Playback Event Ingestion (`POST /v1/events/playback`)
- Batched telemetry (`track_id`, `ms_played`, `offline_timestamp`, `idempotency_key`) sent asynchronously to Kafka for royalty accounting and recommendations.

---

## 4. Data Model & Storage Choices

| Data | Schema / Pattern | Engine | Why |
| :--- | :--- | :--- | :--- |
| **Audio Blobs** | `track_id + bitrate -> encoded .ogg/.aac` | Object Storage (GCS/S3) + Multi-CDN | Immutable, highly cacheable; 95%+ of bytes served directly from Edge CDN POPs. |
| **Playlists** | `playlist_id -> ordered list of (item_id, track_id, added_by, added_at)` | Cassandra / ScyllaDB or sharded PostgreSQL | High write/reorder throughput; playlists up to 10K tracks read sequentially. |
| **User Library & Saved Tracks** | `user_id -> set of track_ids, albums` | Cassandra / Bigtable + Redis cache | Fast point-lookups and sync diffs across mobile/desktop devices. |
| **Play Events / Royalties** | Append-only event stream | Kafka -> BigQuery / Dataflow | Auditable, idempotent aggregation for artist payouts and ML training. |

---

## 5. High-Level Architecture & Request Flows

```mermaid
flowchart LR
    APP[Mobile / Desktop App] -->|1. Metadata & Signed URL| APIGW[API Gateway]
    APIGW --> PLAY[Playback & Playlist Service]
    PLAY --> CACHE[(Redis / Memcached)]
    PLAY --> DB[(Playlist & User DB)]
    APP -->|2. HTTP Range Requests| CDN[Multi-CDN Edge POPs]
    CDN -->|Cache Miss| ORIGIN[(Object Storage Origin)]
    APP -->|3. Play Events| INGEST[Event Collector]
    INGEST --> KAFKA[Kafka]
    KAFKA --> ROYALTY[Royalty & ML Pipelines]
```

**Legend:**
- **Control Plane:** `API Gateway -> Playback/Playlist Service -> Cache/DB` handles tiny JSON payloads and issues short-lived signed CDN URLs.
- **Data Plane:** `App <-> Edge CDN <-> Origin` streams 5 Tbps of audio bytes without ever touching application servers.
- **Analytics Plane:** `Event Collector -> Kafka` decouples royalty/recommendation logging from playback latency.

---

## 6. Deep Dives (Hardest Parts)

### 6.1 Instant Playback (<250 ms) & Zero-Stutter Streaming
- **512 KB HTTP Range Requests:** Instead of downloading a full 4 MB song before playing, the client requests `bytes=0-524287` (first 512 KB). Audio begins decoding as soon as the first ~32 KB arrives.
- **Next-Track Prefetching:** 10 seconds before Song A finishes, the client silently fetches the first 512 KB of Song B in the queue. Tapping "Next" or letting a song end plays Song B in **0 ms** from local RAM.
- **Local Client Cache:** Mobile/desktop apps maintain an LRU disk cache (e.g., 1–5 GB) of recently played songs, eliminating repeat CDN fetches when users replay favorites.
- **TCP BBR Congestion Control:** On lossy mobile networks, traditional Cubic TCP halves its congestion window on random packet loss. **BBR** models bottleneck bandwidth and RTT independently, dramatically reducing audio buffer underruns.

### 6.2 Audio Ingestion & Normalization ("Wiggly Air")
- Labels upload lossless masters (FLAC/WAV). An async **Media Processing Pipeline** (e.g., Apache Beam / Klio):
  1. Transcodes into multiple bitrates (96, 160, 320 kbps Ogg Vorbis / AAC).
  2. Computes **ReplayGain / LUFS loudness normalization** metadata so quiet acoustic tracks and loud EDM tracks play at consistent volume.
  3. Extracts audio embeddings/spectrograms for cold-start recommendations on brand-new tracks.

### 6.3 Playlist Reordering at Scale
- Storing playlist items with integer positions (`pos = 1, 2, 3...`) requires rewriting $O(N)$ rows when inserting at index 0.
- **Solution:** Use **fractional indexing** (lexicographical strings or float gaps like `1000`, `2000`, insert at `1500`) or store the playlist as a compact ordered array/chunked CRDT for collaborative playlists, rebalancing only when gaps shrink below a threshold.

---

## 7. The Scaling Path (1x -> 10x -> 100x -> Multi-Region)

| Scale | Architecture Evolution |
| :--- | :--- |
| **1x (1.67 Tbps avg, 5 Tbps peak)** | Single-region origin + Multi-CDN (Cloudflare/Fastly/Akamai); Redis cache in front of Playlist DB. |
| **10x (16.7 Tbps avg, 50 Tbps peak)** | Regional origin shields in US/EU/APAC to protect Object Storage from CDN miss storms; client-side prefetching tuned to cellular vs. Wi-Fi. |
| **100x (167 Tbps avg)** | ISP-embedded edge caches (peering directly inside carrier networks for top 1% hit tracks); shed personalized ML home-feed generation and serve precomputed global/genre charts. |
| **Multi-Region** | Stateless Control Plane deployed active-active globally; user library/playlists replicated asynchronously across regions; CDN routes audio to the closest POP automatically. |

---

## 8. Bottlenecks & Hot Spots

1. **Major Album Drop (e.g., Taylor Swift / Bad Bunny at Midnight):** 20 million users press play on the exact same 12 tracks at `00:00:01`.
   - *Mitigation:* Because the catalog is small and hot tracks are few, **12 tracks $\times$ 4 bitrates = 192 MB**. Pre-warming CDN POPs before scheduled midnight releases absorbs 99.99% of audio traffic at the edge. The real bottleneck is the **Control Plane** (metadata + home feed)!
2. **Midnight Control-Plane Stampede:** Millions of notifications ("New Album Out Now!") drive users to open the app simultaneously.
   - *Mitigation:* Stagger push notifications over 5–15 minutes; cache album/track metadata aggressively at the edge and in Redis with request coalescing.

---

## 9. Handling Unexpected Traffic (Spikes, Storms & Degradation)

- **10x Spike (Viral TikTok Song / Album Release):**
  - Edge CDN absorbs audio bytes effortlessly (cache hit ratio >99% on viral tracks).
  - Redis + local in-process caches absorb track/album metadata reads.
- **100x Spike / Backend Outage:**
  - **Degradation Ladder:**
    1. **Home Feed Fallback:** Skip real-time ML personalization; serve precomputed static/genre playlists from CDN.
    2. **Defer Non-Critical Writes:** Buffer `playback_events` and `recently_played` locally on the client and flush with jittered backoff.
    3. **Stale-While-Revalidate:** Serve stale cached playlists and track metadata for up to 24 hours.
    4. **Offline Mode:** Client plays cached/downloaded tracks seamlessly without network calls.

---

## 10. Failure Scenarios Table

| Failure | Blast Radius | Detection | Automated Mitigation |
| :--- | :--- | :--- | :--- |
| **Primary CDN Provider Outage** | Regional playback stalls | Client-reported CDN error telemetry + synthetic probes | Control Plane dynamically issues signed URLs pointing to secondary CDN provider. |
| **Recommendation / ML Service Down** | Personalized home feed fails | RPC timeout / circuit breaker open | Fallback to cached user mixes or precomputed regional Top-50 charts. |
| **Kafka Event Ingestion Lag** | Delayed royalty/history updates | Consumer lag > threshold | Playback is unaffected (decoupled); client retries batched telemetry; KEDA autoscales consumers. |
| **Database Shard Slowdown** | Playlist edits slow | p99 latency > 200 ms | Serve playlist reads from Redis cache; queue non-urgent library writes. |

---

## 11. Consistency & Correctness Choices

- **Eventual Consistency for Play Counts & Recommendations:** Seeing a song's play count update 10 minutes later is completely fine.
- **Idempotent Royalty Accounting:** Every stream event carries a deterministic `event_id` (UUID). Deduplication in the Flink/Beam stream pipeline ensures network retries never double-pay royalties.
- **Playlist Edits:** Optimistic versioning (`revision_id`) prevents concurrent edits across two devices from silently dropping tracks.

---

## 12. Security & Abuse Prevention

- **Stream-Ripping & DRM:** Audio chunks are encrypted (Widevine/FairPlay for DRM tiers, or custom per-track encryption); signed CDN URLs expire quickly and bind to client session/IP heuristics.
- **Streaming Fraud (Bot Farms):** Fake accounts looping 31-second tracks to farm royalties are detected via graph anomaly detection (IP/device clusters, unnatural 24/7 playback patterns) before royalty settlement.

---

## 13. Observability & SLOs

- **SLIs / SLOs:**
  - Playback Start Time: p95 < 250 ms.
  - Rebuffer Ratio: < 0.1% of playback hours.
  - Control Plane Availability: 99.99%.
- **Client-Side Telemetry (Crucial):** CDN logs don't tell you if a user's phone stalled on a subway. Mobile SDKs report `time_to_first_audio_frame`, `stall_count`, and `cdn_provider` for real-user monitoring (RUM).

---

## 14. Cost & Efficiency

- **Audio vs. Video Economics:** 1 hour of 160 kbps audio is only **~72 MB** (vs. ~1.5–3 GB for HD video). A 100M-track catalog is ~1.6 PB—small enough that aggressive edge caching and multi-CDN arbitrage keep bandwidth costs manageable.
- **Bitrate Adaptation:** Automatically step down from 320 kbps to 96 kbps on cellular networks to save user data and prevent stalls.
- **Smart Prefetching:** Only prefetch the next track's first 512 KB (not the whole 4 MB file) so if the user skips after 5 seconds, 87% of bandwidth isn't wasted.

---

## 15. Trade-Offs & Alternatives

| Decision | Chosen | Alternative | Trade-Off |
| :--- | :--- | :--- | :--- |
| **Audio Delivery** | Multi-CDN + HTTP Range (`512 KB` chunks) | Stream through app servers / WebSockets | App-server streaming cannot scale to 5+ Tbps; CDN + Range requests offload 99% of bytes to the edge. |
| **Congestion Control** | TCP BBR | Default TCP Cubic | BBR reduces rebuffering on lossy mobile links; requires kernel tuning on edge/origin nodes. |
| **Home Feed Under Load** | Precomputed fallback charts | Real-time ML inference for every request | Fallback trades personalization freshness for 99.99% availability during traffic storms. |

---

## 16. Curveball Follow-Up Questions

<details>
<summary>1. Why does Spotify use 512 KB range requests instead of HLS/DASH segments like YouTube?</summary>

- **Answer:** Audio files are tiny (~4 MB total) compared to video. Fetching byte ranges of a single encoded file avoids maintaining millions of tiny 2-second `.ts`/`.m4s` segment files on origin and CDN, reduces cache-key fragmentation, and still allows instant start (first 512 KB) and arbitrary seeking via `Range` headers.

</details>

<details>
<summary>2. How do you support "Spotify Connect" (controlling desktop playback from your phone in real time)?</summary>

- **Answer:** Maintain a lightweight **Session / Device State Service** over persistent WebSockets (or MQTT). Your phone sends a control command (`play_track`, `seek_to: 45s`) to the Session Service, which pushes it to the active desktop player and syncs playback state back to all your connected devices.

</details>

<details>
<summary>3. How do you handle offline downloads securely so a user can't just copy the `.ogg` files off their phone?</summary>

- **Answer:** Offline files are stored **encrypted** on device storage using a device-bound key (Keystore/Keychain) and a time-bounded **offline license lease** (e.g., valid for 30 days). If the user cancels their subscription or doesn't check in online within 30 days, the license expires and the app refuses to decrypt the local files.

</details>

<details>
<summary>4. A famous artist drops a surprise album at midnight. What breaks first: the CDN or the backend?</summary>

- **Answer:** The **backend Control Plane** breaks first. The CDN caches the 12 new audio files at 99.99% hit rate within seconds. Meanwhile, millions of users open the app at once, hammering personalized home-feed ML services, album metadata DBs, and search. Pre-warming metadata caches and staggering push notifications protects the backend.

</details>

<details>
<summary>5. How do you count a "stream" accurately when users scrub, replay, or listen offline?</summary>

- **Answer:** Client SDKs track **cumulative continuous playback milliseconds** (e.g., >= 30,000 ms) rather than just file-fetch events (since prefetching fetches 512 KB of songs the user might skip!). Offline plays are queued in local SQLite with timestamps and `event_id`s, then uploaded and deduplicated when online.

</details>

<details>
<summary>6. How does "Discover Weekly" scale to 250M users without running heavy ML for every user synchronously?</summary>

- **Answer:** Batch precomputation! Collaborative filtering, audio embeddings, and NLP models run in offline/nearline pipelines (e.g., Spark/Dataflow) to materialize each user's 30-track playlist once a week into a fast KV store, so Monday morning reads are simple $O(1)$ cache lookups.

</details>

---

## 17. Strong vs Weak Interview Answer

| Dimension | Weak Answer | Strong Answer |
| :--- | :--- | :--- |
| **Streaming** | "Backend reads MP3 from S3 and streams it to the user." | Separates Control Plane (signed URLs, metadata) from Data Plane (Multi-CDN + 512 KB HTTP Range requests + BBR). |
| **Latency** | "Use a fast database." | Explains first-chunk sizing, next-track 10s prefetching, local LRU cache, and precomputed home feeds. |
| **Spikes** | "Autoscale the API servers." | Identifies that album drops hit the Control Plane, not CDN; staggers push notifications and degrades to static charts. |

---

## 18. DOCUMENTED / INFERRED / OUR DESIGN

### DOCUMENTED (Verified Public Sources)
- **TCP BBR for Audio Streaming:** Spotify Engineering Blog, *"Smoother Streaming with BBR"* — documents adopting Google's BBR congestion control and ~512 KB chunked HTTP range requests to reduce audio stutter on mobile networks.
- **Audio ML & Transcoding Pipelines (Klio):** Spotify Engineering Blog, *"It's All Just Wiggly Air: Building Infrastructure to Support Audio Research"* — documents Klio (Apache Beam + Python) for large-scale audio processing and feature extraction.
- **Control Plane vs. Data Plane Separation:** Standard documented industry pattern used by Spotify and Netflix (signed CDN URLs offloading media bytes from API servers).

### INFERRED (Engineering Deductions)
- Multi-CDN dynamic routing based on client RUM telemetry allows seamless failover if a single CDN degrades regionally.
- Push notification staggering and precomputed fallback home feeds protect the Control Plane during midnight album drops.

### OUR DESIGN (First-Principles Design in This Note)
- The illustrative capacity math (250M DAU, 18 PB/day egress, 5 Tbps peak, 1.6 PB catalog, 144K–434K API QPS) and the degradation ladder are **our first-principles design**.

---

## 19. Sources & Further Reading
- [Spotify Engineering Blog](https://engineering.atspotify.com/)
- [BBR Congestion Control (Google, ACM Queue 2016)](https://queue.acm.org/detail.cfm?id=3022184)
- [Google SRE Book — Handling Overload](https://sre.google/sre-book/handling-overload/)

---

**Navigation:** [Prev: Dropbox & Google Drive Sync](./21-dropbox-and-google-drive-sync.md) | [Module Index](./README.md) | [Next: Zoom & Google Meet WebRTC SFU](./23-zoom-and-google-meet-webrtc-sfu.md)
