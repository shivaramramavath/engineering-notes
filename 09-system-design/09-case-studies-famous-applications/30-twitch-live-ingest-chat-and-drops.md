# Twitch: Live Video Ingest, Real-Time Chat & Drops (Real-World Case Study)

> Designing a low-latency live-streaming platform that ingests 100K+ concurrent broadcasts globally, fans out billions of chat messages, and survives "Drops" claim thundering herds.

| Metadata | Value |
| :--- | :--- |
| **Type** | Real-World Case Study |
| **Level** | Advanced |
| **Prerequisites** | [Fundamentals](../../07-cs-fundamentals/system-design-fundamentals/README.md), [YouTube Live Streaming](./07-youtube-live-streaming-and-premieres.md), [Hotstar Live Cricket](./27-hotstar-live-cricket-millions-concurrent.md) |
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
- **Global Live Ingest:** Streamers push RTMP/RTMPS/SRT feeds from OBS Studio to the nearest Edge PoP, routed to transcoding origins for ABR packaging (LL-HLS).
- **Real-Time Chat:** Sub-second IRCv3-over-WebSocket chat with badges, emotes, moderation (slow mode, timeouts, AutoMod), and third-party bot support.
- **Twitch Drops & Raids:** Track viewer watch-time milestones for in-game rewards ("Drops") and transfer 100K+ viewers instantly from one channel to another ("Raids").

### Non-Functional Requirements
- **Glass-to-Glass Video Latency:** `2–5s` (LL-HLS) so streamer-to-chat interaction feels conversational.
- **Hot-Room Chat Fan-Out:** Sustain `500,000+` concurrent chatters in a single esports channel without WebSocket server collapse.
- **Zero Duplicate Drop Claims:** Exactly-once reward grant per user per Drops campaign despite bursty claim clicks.

---

## 2. Capacity Estimation (Worked Math)

> **Note:** Figures below are **illustrative** for a global live-streaming platform.

| Metric | Assumption / Formula | Result |
| :--- | :--- | :--- |
| **Concurrent Streamers** | `100,000` live channels @ `6 Mbps` ingest | `600 Gbps` total ingest |
| **Concurrent Viewers** | `3,000,000` viewers @ `3.5 Mbps` avg | `10.5 Tbps` CDN egress |
| **Hot Chat Room Fan-Out** | `500K` viewers, `2,000` chat msgs/sec | `1.00B` raw deliveries/sec |
| **Batched Chat Delivery** | Flush every `200 ms` (`5` frames/s/viewer) | `2.50M` WebSocket frames/sec |
| **Drops Claim Spike** | `500K` users claim Drop within `60s` | `8,333` claim RPS |
| **Watch-Time Heartbeats** | `3M` viewers * 1 ping / `60s` | `50,000` RPS |

---

## 3. API Design

```http
# 1. Stream Ingest Allocation (Capacity-Aware)
POST /v1/ingest/session
Headers: Authorization: Bearer <stream_key>
Response 200: { "ingest_url": "rtmps://iad02.ingest.example.com/app", "fallback_url": "rtmps://jfk01..." }

# 2. Chat WebSocket (Modified IRCv3 over WSS)
WSS wss://irc-ws.chat.example.com
Client -> JOIN #esports_finals
Server -> @badge-info=subscriber/12;color=#1E90FF :user!user@tmi PRIVMSG #esports_finals :GG!

# 3. Claim Twitch Drop (Idempotent)
POST /v1/drops/{campaign_id}/claim
Headers: Authorization: Bearer <jwt>, Idempotency-Key: <uuid_v7>
Response 200: { "reward_id": "skin_01", "status": "GRANTED" }
```

---

## 4. Data Model & Storage Choices

| Data | Storage Engine | Rationale |
| :--- | :--- | :--- |
| **Live Video Segments** | Origin Memory/NVMe + Multi-CDN | Ephemeral (last ~30s of LL-HLS chunks); zero disk seek latency. |
| **Chat Pub/Sub Routing** | Distributed Pub/Sub Tree (Go/C++ in-memory brokers) | Fan-out without persistent DB write amplification. |
| **Chat Moderation & Bans** | Redis Cluster (per-channel TTL keys) | `< 1 ms` check on `user_banned:{channel}:{user}` before publishing. |
| **Drops Watch-Time Progress** | Redis + Kafka -> DynamoDB/PostgreSQL | Redis `INCRBY` accumulates minutes in memory; flushed async to durable ledger. |
| **Drop Claims (Entitlements)** | Sharded PostgreSQL / DynamoDB | `UNIQUE(user_id, drop_id)` guarantees exactly-once reward grant. |

---

## 5. High-Level Architecture & Request Flows

```mermaid
flowchart LR
    OBS[100K Streamers: OBS] -->|RTMP| POP[100+ Edge PoPs]
    POP -->|Intelligest Backbone| ORG[Origin Transcoders]
    ORG -->|LL-HLS| CDN[CDN Edge]
    CDN --> VIEW[3M Viewers]
    VIEW <-->|WSS IRCv3| CEDGE[Chat Edge Nodes]
    CEDGE <-->|Batched Pub/Sub| PUB[Pub/Sub Fan-Out Tree]
    VIEW -->|Watch Pings| KAF[Kafka]
    KAF --> DRP[Drops Progress & Claim DB]
```

**Legend:**
- **Intelligest Backbone:** Routes RTMP streams from nearest PoP to Origin Transcoders based on real-time compute capacity and network congestion, not static geography.
- **Chat Edge + Pub/Sub Tree:** Decouples millions of stateful WebSocket connections from channel-level message fan-out.
- **Drops Pipeline:** Aggregates watch-time heartbeats asynchronously in Kafka before writing durable entitlements.

---

## 6. Deep Dives (Hardest Parts)

### 6.1 Capacity-Aware Live Ingest (Intelligest)
- **The Problem:** Static DNS/PoP-to-Origin mapping overloads regional transcoding clusters during prime time (e.g., EU evening) while US origins sit idle.
- **Solution:** Streamer connects via RTMP to the nearest of ~100 Edge PoPs (minimizing first-mile packet loss). The PoP queries **Intelligest**, which evaluates origin CPU/GPU transcode capacity, backbone link utilization, and RTT, then proxies the stream over Twitch's private backbone to an optimal Origin data center.

### 6.2 Scaling Hot-Room Chat (`1.00B` Deliveries/Sec)
- Sending `2,000` individual WebSocket frames/sec to `500,000` connections (`1B` syscalls/sec) saturates kernel network stacks.
- **200ms Message Batching:** Chat Edge nodes coalesce messages for a channel over a `100–200 ms` window into a single WebSocket frame, slashing syscalls by **400x** (`2.50M` frames/sec).
- **Hierarchical Pub/Sub + Rate Limiting:** Per-channel rate limiters (Slow Mode, Follower-Only Mode) drop spam *before* entering the Pub/Sub tree. For mega-rooms, Pub/Sub uses a 2-tier fan-out tree (Room Broker -> Edge Group -> Edge Nodes).
- **Why IRCv3:** Tiny packet overhead and native compatibility with thousands of third-party moderation/utility bots.

### 6.3 Raids & Drops Thundering Herds
- **Raids:** When a 100K-viewer streamer raids a small channel, 100K clients simultaneously `JOIN` the target chat room and fetch channel metadata/emotes. **Mitigation:** Stagger client raid-redirects with `0–15s` random jitter and cache target channel metadata at CDN/Redis.
- **Drops Claims:** When an esports match ends and a Drop unlocks, `500K` users click "Claim" in 60s (`8,333 RPS`). **Mitigation:** Rate-limit per user, enforce `UNIQUE(user_id, drop_id)` in DB, and queue external game-publisher webhook grants via Kafka so slow third-party game APIs never back up Twitch.

---

## 7. The Scaling Path (1x -> 10x -> 100x -> Multi-Region)

| Scale | Architecture Evolution |
| :--- | :--- |
| **1x (1K streamers)** | Static RTMP ingest -> single origin transcoder, single Redis Pub/Sub for chat. |
| **10x (10K streamers)** | Multi-PoP edge ingest, partitioned Pub/Sub chat brokers, LL-HLS via CDN. |
| **100x (100K+ streamers)** | Capacity-aware **Intelligest** backbone routing, 200ms batched WebSocket fan-out, hierarchical Pub/Sub trees, Kafka-buffered Drops ledger. |
| **Multi-Region** | Anycast/Geo-DNS routes streamers to nearest PoP and chatters to nearest Chat Edge; Pub/Sub tree bridges regions over private backbone. |

---

## 8. Bottlenecks & Hot Spots

1. **Single Esports Channel Chat Broker:** One channel holds 20% of all platform chatters. **Mitigation:** Shard the channel's Pub/Sub fan-out across multiple Edge-Group brokers (each handling 50K viewers) rather than one broker pushing to all Chat Edges.
2. **Transcoding GPU/CPU Limits:** Only top streamers or partners get full ABR transcode ladders (`1080p60`, `720p`, `480p`, `360p`, `160p`); long-tail 2-viewer streams get passthrough ("Source" only) when transcode capacity is tight.

---

## 9. Handling Unexpected Traffic (Spikes, Storms & Degradation)

- **10x / 100x Chat Spam ("Kappa" Floods):** Auto-engage **Slow Mode** (1 msg per 5–30s per user) or **Emote-Only / Subscriber-Only Mode**; shed non-essential chat metadata (badges/custom animations) under CPU pressure.
- **Ingest Origin Overload:** Intelligest dynamically spills transcoding load to underutilized remote regions; if global transcode capacity hits 95%, shed lower-tier ABR renditions (e.g., drop `900p`/`480p`, keep `1080p` + `360p`) for non-partnered streams.
- **Chat Edge Disconnect Storm:** Clients use exponential backoff with full jitter (`2s -> 4s -> 8s + rand`) to avoid thundering-herd `JOIN` storms.

---

## 10. Failure Scenarios Table

| Failure | Blast Radius | Detection | Mitigation |
| :--- | :--- | :--- | :--- |
| **Edge Ingest PoP Down** | Streamers on that PoP disconnect | Healthcheck / BGP withdraw | OBS auto-reconnects to `fallback_url` (second-nearest PoP) within 3–5s. |
| **Chat Pub/Sub Node Crash** | Chat messages pause for affected channels | Heartbeat timeout (`< 2s`) | Chat Edge nodes fail over to standby Pub/Sub partition; users see brief reconnect notice. |
| **Game Publisher Drop API Down** | Drop rewards delayed | HTTP `5xx` / timeout from partner | Mark Drop `CLAIMED_PENDING_FULFILLMENT` in Twitch DB; Kafka worker retries partner API with backoff. |
| **Origin Transcoder Crash** | Live video freezes | Segment gap > 2s | PoP detects TCP reset and re-routes RTMP stream via Intelligest to healthy origin. |

---

## 11. Consistency & Correctness Choices

- **Chat Message Ordering:** *Best-effort causal ordering per channel* (no global cross-channel ordering needed). Dropping a few messages during extreme overload is preferable to OOMing brokers.
- **Drops Entitlements:** *Strict Exactly-Once* via `UNIQUE(user_id, drop_id)` and `Idempotency-Key`.
- **Viewer Count:** *Approximate / Eventually Consistent* (updated every 30–60s via HyperLogLog or sampled heartbeats).

---

## 12. Security & Abuse Prevention

- **Stream Key Protection:** RTMPS (TLS) ingest + instant key rotation if leaked.
- **Chat Abuse:** Automated ML toxicity filtering (AutoMod), per-user token-bucket rate limits, and Shadowban / Verified-Phone-Only chat modes to stop bot raids.
- **Drops Farming:** Validate active playback beacons + anti-bot heuristics before crediting watch-time minutes.

---

## 13. Observability & SLOs

- **SLOs:** Video ingest uptime `99.95%`; Chat message delivery `p99 < 500 ms`; Drop claim `p99 < 250 ms`.
- **Key Metrics:** Ingest bitrate stability, transcode frame-drop rate, Chat Pub/Sub fan-out lag, WebSocket connection churn.

---

## 14. Cost & Efficiency

- **Tiered Transcoding:** Allocate expensive GPU/ASIC transcoding to partnered/high-viewer streams first; serve long-tail streams in passthrough mode until viewer count crosses a threshold (e.g., > 10 viewers).
- **200ms Chat Batching:** Cuts Chat Edge CPU and egress packet overhead by >80% in mega-channels.

---

## 15. Trade-Offs & Alternatives

| Decision | Chosen Approach | Alternative | Trade-Off |
| :--- | :--- | :--- | :--- |
| **Ingest Protocol** | RTMP/RTMPS -> LL-HLS | End-to-end WebRTC | RTMP is universally supported by OBS/hardware encoders and LL-HLS scales cheaply via CDNs; WebRTC gives `< 500 ms` latency at much higher SFU cost. |
| **Chat Protocol** | Modified IRCv3 over WebSockets | Custom gRPC/JSON REST | IRCv3 is compact and powers Twitch's massive third-party bot ecosystem. |

---

## 16. Curveball Follow-Up Questions

<details>
<summary>1. Why not persist every chat message in PostgreSQL/Cassandra on the hot path?</summary>

**Answer:** At `2,000+ msgs/sec` in a single hot room (and tens of thousands globally), synchronous DB writes on the hot path would add latency and create hot-partition bottlenecks. Chat fan-out is purely in-memory via Pub/Sub; if VOD chat replay is needed, an async Kafka consumer batches and writes compressed chat logs to S3/object storage.

</details>

<details>
<summary>2. How do you sync chat replay with VOD playback later?</summary>

**Answer:** Stamp every chat message with the stream's **video offset timestamp** (`video_offset_ms = msg_ts - stream_start_ts`). Store archived chat chunks in S3 indexed by `vod_id` and 30-second time buckets so the VOD player fetches chat chunks alongside `.ts` video segments.

</details>

<details>
<summary>3. What happens if a streamer's home internet drops for 5 seconds?</summary>

**Answer:** Keep the ingest session and viewer playback alive for a grace window (e.g., 30–90 seconds, "disconnect protection") by injecting a static slate/holding frame into the LL-HLS packager so viewers don't get disconnected while OBS reconnects.

</details>

<details>
<summary>4. How do you prevent a "Raid" from DDoSing a small streamer's channel?</summary>

**Answer:** Stagger the client redirect over `0–15s` with jitter, pre-warm the target channel's metadata in CDN/Redis before executing the raid, and auto-enable follower-only or slow-mode safeguards if chat velocity spikes abnormally.

</details>

<details>
<summary>5. How do you handle "Channel Points" or "Drops" watch-time without 3M DB writes every minute?</summary>

**Answer:** Clients send lightweight heartbeats every 60s. An aggregator buffers increments in Redis (`INCRBY` per user/campaign) or Flink state windows and flushes checkpoints to durable storage only every 5–10 minutes or on campaign completion.

</details>

---

## 17. Strong vs Weak Interview Answer

- **Weak Answer:** "Streamers send video to S3, viewers poll for chat messages every second." (Misses ingest routing, transcoding bottlenecks, `1B/s` chat fan-out, and Drops idempotency.)
- **Strong Answer:** Separates **media plane** (100+ Edge PoPs -> **Intelligest** capacity-aware backbone -> Origin transcoders -> LL-HLS CDN), **chat plane** (IRCv3 WebSocket Edge + `200ms` batching + hierarchical Pub/Sub + Slow Mode shedding), and **Drops plane** (Kafka-buffered watch-time + idempotent entitlement DB).

---

## 18. DOCUMENTED / INFERRED / OUR DESIGN

- **DOCUMENTED:**
  - Twitch operates ~100 global Edge PoPs, migrated from static HAProxy forwarding to **Intelligest** (capacity- and network-aware ingest routing over its private backbone to transcoding origins), and runs a modified **IRCv3** chat protocol over TCP/WebSockets (`wss://irc-ws.chat.twitch.tv`) backed by Edge Nodes + an internal Pub/Sub layer (Twitch Engineering Blog: *"Ingesting Live Video Streams at Global Scale"*, 2018–2023, https://blog.twitch.tv/).
- **INFERRED:**
  - Exact `200ms` chat batching intervals, Pub/Sub fan-out tree depth, and Drops database schemas are inferred from standard real-time messaging and entitlement patterns.
- **OUR DESIGN:**
  - The `100K` streamers / `3M` viewers / `1.00B` raw chat deliveries -> `2.50M` batched frames worked math, Raid jitter mitigation, and Drops Kafka-to-DB fulfillment pipeline are our first-principles design.

---

## 19. Sources & Further Reading
- Twitch Engineering Blog — Ingesting Live Video Streams at Global Scale: https://blog.twitch.tv/
- Twitch IRC & Chat Architecture Docs: https://dev.twitch.tv/docs/irc/

---

**Navigation:** [Prev: TikTok Short Video Feed & Ranking](./29-tiktok-short-video-feed-and-ranking.md) | [Module Index](./README.md) | [Next: Google Maps Routing & Live Traffic](./31-google-maps-routing-and-live-traffic.md)
