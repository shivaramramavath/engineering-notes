# Live Streaming & Low-Latency Chat (Classic System Design Problem)

> Real-time 1-to-many media broadcast (LL-HLS/DASH or WebRTC/MoQ) paired with a massive-room chat fanout engine where **batching and hierarchical pub/sub** tame $O(N^2)$ mega-event delivery storms.

| Metadata | Value |
| :--- | :--- |
| **Type** | Classic Design Problem |
| **Level** | Advanced |
| **Prerequisites** | [WebSockets & Fanout](../../06-project-patterns/README.md), [CDN & Media Protocols](../../07-cs-fundamentals/system-design-fundamentals/README.md) |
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
- **Live Video Ingest & Broadcast:** Creators stream via RTMP/SRT/WHIP; system transcodes in real time into ABR ladders and delivers to millions of concurrent viewers.
- **Low-Latency Chat:** Viewers in a stream room send/receive text + emoji reactions in real time, with moderation (slow-mode, ban, auto-mod).
- **Stream Lifecycle:** Live -> DVR rewind (optional) -> VOD archive after broadcast ends.

### Non-Functional Requirements
- **Video end-to-end latency:** 2–5 seconds (LL-HLS/LL-DASH) for mega-broadcasts, or < 500 ms (WebRTC/MoQ) for interactive co-streaming.
- **Chat latency:** < 500 ms–1 s end-to-end; must not fall behind or OOM when 5M viewers spam chat during a goal/climax.
- **Sync:** Chat should not spoil the video by 30 seconds (keep chat and video roughly aligned, or buffer/sync on client).

### Clarifying Questions to Ask
1. *1-to-many broadcast (Twitch/YouTube Live) or many-to-many video call (Zoom)?* (1-to-many broadcast: CDN-cacheable LL-HLS/DASH or MoQ scales to millions; WebRTC SFU only scales to thousands per cluster.)
2. *Do all 5M viewers need to see every single chat message?* (At 50,000 msgs/sec, humans cannot read 50,000 lines/sec—chat UI becomes a blur; sampling/slow-mode/batching is essential!)

---

## 2. Capacity Estimation (Worked Math)

**Assumptions (Single Mega-Event, e.g., Esports Finals / Celebrity Stream):**
- **Concurrent viewers in 1 room:** 5,000,000 (5M)
- **Active chatters:** 10% (500,000) sending 1 message every 10 seconds
- **Blended video bitrate:** 4 Mbps
- **Chat batching interval:** 200 ms (5 batches/sec)

**Worked Calculations:**
- **Video Egress (Single Mega-Event):**
  $$5{,}000{,}000 \times 4\text{ Mbps} = 20{,}000{,}000\text{ Mbps} = 20.0\text{ Tbps}$$
- **Chat Ingress QPS:**
  $$5{,}000{,}000 \times 0.10 \times 0.1\text{ msg/s} = 50{,}000\text{ msg/s}$$
- **Chat Egress Fanout (The $O(N^2)$ Trap!):**
  - **Naive unbatched fanout:** $50{,}000 \times 5{,}000{,}000 = 250{,}000{,}000{,}000$ (**250 BILLION** deliveries/sec — impossible!)
  - **With 200 ms batching (5 Hz) + edge fanout:** $5{,}000{,}000 \times 5 = 25{,}000{,}000\text{ batch frames/s}$ (and capped at e.g. 20–50 msgs/batch, **not** all 10,000 msgs!).
- **10x / 100x Spike:**
  - **10x:** 50M viewers (200 Tbps video, 500k chat ingress/s).
  - **100x:** Platform-wide 500M viewers across multiple simultaneous events.

---

## 3. API Design

- **Ingest:** RTMP / SRT / WHIP (`ingest.live.example.com/app/{stream_key}`).
- **Playback:** `GET /v1/streams/{stream_id}/live.m3u8` (LL-HLS partial segments `.m4s`, ~200–500 ms chunks).
- **Chat WebSocket:** `WSS /v1/streams/{stream_id}/chat`
  - Client -> Server: `{type: "SEND_MSG", text: "GG!", client_msg_id: "uuid"}`
  - Server -> Client (batched): `{type: "MSG_BATCH", messages: [...]}`

---

## 4. Data Model & Storage Choices

1. **Live Media Buffer (In-Memory Ring Buffer / Edge Origin):**
   - Live transcoders push 200–500 ms **CMAF chunks** into an in-memory origin cache + S3 (for DVR/VOD).
2. **Chat Pub/Sub & Fanout Tree (Hierarchical Redis / Kafka + Edge WS Gateways):**
   - **Room State & Moderation:** Redis 8 (slow-mode cooldowns, banned user sets, room metadata).
   - **Chat History (Optional):** ScyllaDB / Cassandra partitioned by `(stream_id, time_bucket_hour)` for VOD chat replay.
   - **Connection State:** Stateful **WebSocket Edge Gateways** holding ~100k–250k connections per node (5M viewers = ~25–50 WS nodes).

---

## 5. High-Level Architecture & Request Flows

```mermaid
flowchart LR
    STR["Streamer (OBS / RTMP / SRT)"] -->|"1 Stream"| ING["Ingest POP (Auth + Remux)"]
    ING -->|"Raw Frames"| TR["Live GPU Transcoder (ABR Ladder)"]
    TR -->|"200ms CMAF Chunks"| ORI["Live Origin Shield"]
    ORI -->|"LL-HLS / MoQ"| CDN["Edge CDN"]
    CDN -->|"Video"| VW["5M Viewers"]

    VW <-->|"WebSocket"| WSG["Edge WS Gateways (50 nodes)"]
    WSG -->|"Publish Msg"| MOD["Chat Filter & Rate Limiter"]
    MOD -->|"200ms Batcher"| PUB["Hierarchical Pub/Sub Fanout"]
    PUB -->|"1 Batch / 200ms"| WSG
```

*Legend: Video flows left-to-right from 1 streamer through real-time GPU transcoders and Origin Shield to CDN-cached viewers. Chat flows through Edge WS Gateways, moderation/rate-limiting, and a 200 ms batching fanout tree.*

---

## 6. Deep Dives (Hardest Parts)

### 6.1 Low-Latency Live Video (LL-HLS vs. WebRTC vs. MoQ)
- **Standard HLS (6 s segments):** Buffer of 3 segments = 18–30 s latency (too slow; chat/Twitter spoils the game!).
- **LL-HLS / LL-DASH:** Splits 2 s segments into 200–500 ms **partial segments (chunks)** using HTTP/2 / HTTP/3 push/blocking playlist reloads. Achieves **2–4 s latency** while remaining **100% CDN-cacheable** for 5M+ viewers!
- **WebRTC (SFU):** Sub-500 ms latency, great for 1-on-1 or 100-person interactive rooms, but **not CDN-cacheable** (requires stateful SFU clusters per viewer).
- **Media over QUIC (MoQ):** Emerging QUIC-based protocol combining ~1 s WebRTC-like latency with CDN relay cacheability.

### 6.2 Taming $O(N^2)$ Mega-Room Chat Fanout
- Sending 50,000 individual WebSocket frames/sec to 5,000,000 connections melts CPU and NICs.
- **3-Layer Defense:**
  1. **Batching & Sampling:** Aggregate messages in a **200 ms window** per room. If > 20 messages arrive in 200 ms, sample/select the top 20 (prioritizing streamer, mods, subscribers, and diverse users) + emit an aggregate count (`+4,980 more messages`). Humans cannot read > 100 msgs/sec anyway!
  2. **Hierarchical Pub/Sub Fanout:** Instead of 1 Redis node pushing to 50 WS Gateways (or 5M clients), use a 2-tier fanout: `Room Aggregator -> Regional Fanout Nodes -> 50 Edge WS Gateways`. Each WS Gateway receives **1 batched frame** every 200 ms and writes it to its local 100k sockets!
  3. **Slow Mode & Per-User Token Bucket:** Enforce 1 msg per 5–30 s per user during mega-events.

### 6.3 Streamer Failover (Zero Dropped Broadcast)
- Streamers have flaky home Wi-Fi. If OBS disconnects for 5 seconds, **do not kill the viewer stream!**
- **Solution:** Ingest POP holds a **10–15 second grace buffer** and injects a "Stream reconnecting..." slate/hold-frame into the transcoder so the HLS timeline (`EXT-X-MEDIA-SEQUENCE`) stays continuous when OBS reconnects.

---

## 7. The Scaling Path (1x -> 10x -> 100x -> Multi-Region)

| Scale | Concurrent Viewers | Architecture Changes |
| :--- | :--- | :--- |
| **1x** | 5M (1 mega-event) | LL-HLS + Origin Shield + Multi-CDN + 50 Edge WS Gateways + 200 ms chat batcher. |
| **10x** | 50M | **Shard massive chat rooms into virtual sub-rooms** (or edge-local fanout trees) + client-side adaptive chat sampling + regional Live Origin Shields. |
| **100x** | 500M | Dedicated **ISP-embedded edge relays** for LL-HLS/MoQ + regional chat isolation (viewers in EU chat/fanout locally while global highlights/streamer messages bridge across regions). |
| **Multi-Region** | Global | **Ingest nearest to streamer** (Anycast SRT/RTMP POP) -> transcode in nearest GPU region -> replicate CMAF chunks to Regional Origin Shields -> global CDN. |

---

## 8. Bottlenecks & Hot Spots

1. **Single-Room Hot Partition (5M users in `stream_99`):** Hashing chat by `stream_id` pins 100% of a mega-event onto 1 Redis/Kafka shard.
   - **Fix:** **Room Sharding**—split `stream_99` ingress across `K` stateless Chat Filter/Rate-Limiter shards (`stream_99#0..K-1`), merge at a lightweight 200 ms Room Batcher, and fan out via a tree to WS Gateways.
2. **WS Gateway Ephemeral Port / File Descriptor Exhaustion:** Linux default `ulimit` and TCP memory per socket.
   - **Fix:** Tune `fs.file-max`, `somaxconn`, `tcp_rmem`/`wmem`, use `epoll`/`io_uring`, and terminate TLS at L4/Edge proxies.

---

## 9. Handling Unexpected Traffic (Spikes, Storms & Degradation)

- **Raid / Hosting / Breaking Live Event (0 -> 2M viewers in 60 seconds):**
  - **Defense:**
    1. **Video:** Origin Shield coalesces all CDN cache misses for `chunk_N.m4s` into 1 fetch.
    2. **WebSocket Join Storm:** 2M clients open WS connections simultaneously. Enforce **jittered reconnects**, pre-warmed WS Gateway pools, and **stateless JWT auth** on WS handshake (avoid hitting the User DB on connect!).
- **Chat Degradation Ladder under 10x/100x Spike:**
  1. **Level 1:** Auto-enable **Slow Mode** (e.g., 1 msg / 15 s) and tighten 200 ms batch cap to 10 msgs/batch.
  2. **Level 2:** Switch chat to **Subscribers/Moderators-only** or **Read-Only** while keeping **100% of video playback** healthy.
  3. **Level 3:** Drop `CHAT_TYPING` / presence events and shed non-critical emoji reactions.

---

## 10. Failure Scenarios Table

| Failure | Impact | Detection | Automated Mitigation |
| :--- | :--- | :--- | :--- |
| **Live GPU Transcoder crashes** | Stream freezes for 2–5s | Heartbeat miss / frame gap | Dual-active (primary + hot-standby) transcoders ingesting same RTMP feed; Origin switches seamlessly on next GOP. |
| **WS Gateway pod dies (100k users)** | 100k users lose chat | Pod healthcheck / TCP FIN | Clients reconnect with exponential backoff + full jitter (spread over 10–30 s) to healthy gateways; video continues uninterrupted. |
| **Chat spam botnet** | Floods ingress | Per-IP / account velocity spike | Auto-trigger slow-mode + CAPTCHA/verified-phone gate for new accounts. |
| **CDN Origin Shield failure** | Origin stampede | 5xx spike at edge | Failover to secondary Origin Shield in adjacent AZ/region. |

---

## 11. Consistency & Correctness Choices

- **Chat Ordering:** Strict total global order across 5M users is unnecessary and harmful to throughput; **per-batch causal order** (monotonically increasing `seq` assigned by the Room Batcher) is sufficient.
- **Video vs. Chat Sync:** Attach `stream_pts` (presentation timestamp) or server wall-clock offset to chat batches so viewers on a 10-second delayed buffer don't see chat spoilers before the video plays!

---

## 12. Security & Abuse Prevention

- **Stream Key Hijacking:** Rotate stream keys, bind ingest to IP allowlists (optional), and support short-lived OAuth/WHIP tokens.
- **Chat Moderation:** Pipeline runs async/sync toxicity & regex filters *before* the 200 ms batcher; banned users are kicked at the Edge WS Gateway immediately via a fast Redis pub/sub revocation list.

---

## 13. Observability & SLOs

- **SLOs:** Video glass-to-glass latency < 4 s (LL-HLS); Rebuffer ratio < 0.5%; Chat delivery p95 < 500 ms.
- **Key Metrics:** Ingest bitrate/frame-drop rate, transcoder segment-publish lag, WS Gateway memory/FD utilization, chat messages dropped by sampler.

---

## 14. Cost & Efficiency

- **Dominant Cost:** 20 Tbps live CDN egress + GPU transcoding clusters.
- **Optimizations:**
  - **Only transcode full ABR ladder** for streams with > `N` viewers (e.g., $\ge 10$ viewers); for 1-viewer streams, pass through source stream (saves 80%+ GPU cost on long-tail streams!).
  - **Binary Protobuf + Zstd/permessage-deflate** (or batched JSON) over WebSockets.

---

## 15. Trade-Offs & Alternatives

| Choice | Alternative | Why Chosen / Trade-Off |
| :--- | :--- | :--- |
| **LL-HLS / CMAF** | WebRTC for 5M viewers | LL-HLS is CDN-cacheable (2–4 s latency) at 10x–100x lower cost than stateful WebRTC SFU meshes. |
| **200 ms Chat Batching + Sampling** | Unbatched per-message fanout | Eliminates $O(N^2)$ delivery explosion while keeping chat readable and sub-second. |
| **Dual-Active Transcoding (Hot Streams)** | Cold-restart on failure | Prevents 30-second black screens during mega-events. |

---

## 16. Curveball Follow-Up Questions

<details>
<summary>1. Why not use WebRTC for a 5M-viewer Twitch/YouTube Live broadcast?</summary>

- **Answer:** WebRTC uses encrypted SRTP over stateful SFUs (Selective Forwarding Units) that maintain per-viewer congestion control and NACK/PLI state—it cannot be cached by standard HTTP CDNs. Scaling WebRTC to 5M viewers requires thousands of stateful SFU servers, whereas LL-HLS/MoQ leverages standard stateless HTTP/QUIC CDN POPs.
</details>

<details>
<summary>2. How do you prevent chat from spoiling a goal 5 seconds before a viewer with a slower buffer sees it?</summary>

- **Answer:** Stamp each chat batch with the **streamer's current media timestamp (`pts`)** (or `server_epoch`). The viewer's player knows the `pts` of the video frame currently on screen and holds incoming chat messages in a small client-side buffer until `player_pts >= msg_pts`!
</details>

<details>
<summary>3. If a streamer's internet drops for 3 seconds, how do you avoid breaking the HLS player on 5M devices?</summary>

- **Answer:** The Ingest POP / Transcoder generates **synthetic keep-alive frames** (freezing the last frame or showing a "Reconnecting" slate) and keeps incrementing `EXT-X-MEDIA-SEQUENCE` smoothly. When the streamer reconnects, frames resume on the same timeline without forcing 5M players to reload the stream.
</details>

<details>
<summary>4. How do you handle "view count" for 5M concurrent viewers accurately?</summary>

- **Answer:** Viewers send a lightweight heartbeat every 60 s (or WS Gateway reports active connection counts per `stream_id` every 10 s). Aggregate counts in Redis/Flink and cache the display number at the CDN/API for 10–15 seconds.
</details>

<details>
<summary>5. What happens when a moderator bans a user—how fast does it take effect across 50 WS Gateways?</summary>

- **Answer:** Publish `{action: "BAN", stream_id, user_id}` to a high-priority control channel consumed by all 50 WS Gateways (and stored in Redis). WS Gateways immediately drop that user's active socket and reject new messages within < 100 ms.
</details>

---

## 17. Strong vs Weak Interview Answer

| Aspect | Weak Answer | Strong Answer |
| :--- | :--- | :--- |
| **Video Protocol** | "Use WebRTC for everything" or "Use 10s HLS." | Contrasts **LL-HLS/MoQ** (2–4 s, CDN-cacheable for 5M viewers) vs **WebRTC** (< 500 ms, interactive/small rooms). |
| **Chat Fanout** | "Push every message from Redis Pub/Sub to 5M sockets." | Identifies the **$O(N^2)$ trap**; uses **200 ms batching + sampling**, **hierarchical fanout**, and **jittered stateless WS reconnects**. |
| **Degradation** | "Buy bigger servers." | Slow mode -> subscriber-only -> read-only chat, always protecting live video delivery. |

---

## 18. Further Reading
- [HLS Authoring Specification & Low-Latency HLS (Apple)](https://developer.apple.com/documentation/http-live-streaming)
- [Media over QUIC (MoQ) Working Group](https://datatracker.ietf.org/wg/moq/about/)

---

**Navigation:** [Prev: Video Streaming & Transcoding Platform](./13-video-streaming-and-transcoding-platform.md) | [Module Index](./README.md) | [Next: Ride-Hailing Dispatch & ETA](./15-ride-hailing-dispatch-and-eta.md)
