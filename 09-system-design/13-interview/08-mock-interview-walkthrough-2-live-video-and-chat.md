# Mock Interview 2: Live Video & Chat Platform

> A complete 45-minute Senior/Staff walkthrough: designing a Twitch/YouTube-Live-scale broadcast + live chat system for **5M concurrent viewers** (`20 Tbps` egress) that survives a **10x spike** (`50M` viewers, `200 Tbps`) and **chat fan-out storms**.

| Metadata | Value |
| :--- | :--- |
| **Category** | Mock Walkthrough |
| **Level** | Senior / Staff |
| **Prerequisites** | [`03-back-of-the-envelope-estimation-drills`](./03-back-of-the-envelope-estimation-drills.md), [`05-unexpected-traffic-interview-questions`](./05-unexpected-traffic-interview-questions.md) |
| **Time to Read** | 25–30 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [00:00–05:00 | Requirements & Clarifications](#1-00000500--requirements--clarifications)
2. [05:00–12:00 | Capacity Math & Protocol Choices](#2-05001200--capacity-math--protocol-choices)
3. [12:00–24:00 | High-Level Architecture (Two Planes)](#3-12002400--high-level-architecture-two-planes)
4. [24:00–38:00 | Deep Dives: 200 Tbps Egress & Chat Fan-Out](#4-24003800--deep-dives-200-tbps-egress--chat-fan-out)
5. [38:00–45:00 | Trade-Offs, Degradation Ladder & Debrief](#5-38004500--trade-offs-degradation-ladder--debrief)
6. [Post-Interview Curveballs](#6-post-interview-curveballs)

---

## 1. 00:00–05:00 | Requirements & Clarifications

> **Interviewer:** *"Design a live video streaming and real-time chat platform for a massive event—think 5 million concurrent viewers in one stream, with potential 10x spikes."*

**Candidate:** *"Let's clarify scope and SLOs:*
1. *Core flows: Broadcaster ingests live video; 5M viewers watch with Adaptive Bitrate (ABR) and exchange live chat messages.*
2. *Latency targets: Is sub-second interactive latency required (like a Zoom call), or 2–5 second broadcast latency (like Twitch/YouTube Live)?*
3. *Chat scale: In a 5M-viewer room, do all 5M viewers need to see every single message, or can we apply slow-mode / sampling / room sharding?"*

> **Interviewer:** *"2–5s broadcast latency is fine. Chat should feel real-time, and you tell me how to make 5M-viewer chat actually work."*

---

## 2. 05:00–12:00 | Capacity Math & Protocol Choices

### Worked Estimation (Verified)
- **Video Egress (5M viewers @ 4 Mbps blended ABR):**
  $$5{,}000{,}000 \times 4\text{ Mbps} = \mathbf{20.00\text{ Tbps}}$$
  - **10x Spike (50M viewers):** **`200.00 Tbps`** — impossible from origin servers; requires **multi-CDN** + origin shield.
- **Chat Ingest (10% of 5M = 500k chatters @ 1 msg/min):**
  $$\frac{500{,}000}{60} = \mathbf{8{,}333\text{ msgs/sec}}$$
- **Naive Chat Fan-Out (8,333 msgs/sec $\times$ 5M viewers):**
  $$\mathbf{41{,}666{,}666{,}667\text{ deliveries/sec (41.7 billion/sec!)}}$$
- **Batched/Capped Display Rate (20 msgs/sec batched in 1s frames to 5M viewers):**
  - `5M` WebSocket connections @ `100k conns/pod` = **50–100 gateway pods** (plus headroom for reconnect storms).
  - `1` batched frame/sec per viewer = **5M frames/sec** instead of `41.7B` individual deliveries/sec!

**Candidate:** *"That `41.7 billion deliveries/sec` number is the single biggest insight here. It proves we cannot do naive 1-to-N chat fan-out, and `20–200 Tbps` proves video must never touch our application servers."*

### Protocol Choices
- **Video Ingest:** RTMP / SRT / WHIP from broadcaster -> **Transcoding Pipeline** (1080p, 720p, 480p, 360p) -> **LL-HLS / DASH** segments (2s segments, 200ms–500ms chunked parts) for cacheable CDN delivery.
- **Chat:** Persistent **WebSockets** (or HTTP/3 streams) terminated at stateful Chat Gateway pods.

---

## 3. 12:00–24:00 | High-Level Architecture (Two Planes)

```mermaid
flowchart LR
    B[Broadcaster] -->|"RTMP / SRT"| ING["Ingest & Transcoder"]
    ING -->|"LL-HLS Segments"| SH["Origin Shield"]
    SH --> CDN["Multi-CDN Edge"]
    CDN -->|"20-200 Tbps"| V[5M-50M Viewers]

    V <-->|"WebSockets"| WSG["Chat WS Gateways"]
    WSG -->|"Publish"| KIN["Kafka Chat Ingest"]
    KIN --> AGG["Room Aggregator / Sampler"]
    AGG -->|"1s Batched Frames"| PUB["Pub/Sub Fanout"]
    PUB --> WSG
```
*Legend: Top = stateless, cacheable Video Plane (LL-HLS over Multi-CDN); Bottom = stateful Chat Plane with aggregation/sampling.*

**Candidate:** *"Separating the Video Plane and Chat Plane is critical because their failure modes are independent: if chat melts under a spam attack, video playback must continue uninterrupted."*

---

## 4. 24:00–38:00 | Deep Dives: 200 Tbps Egress & Chat Fan-Out

### Deep Dive 1: Surviving `20–200 Tbps` Video Egress & Thundering Kickoff
> **Interviewer:** *"Everyone clicks 'Watch' at the exact same second when the event starts. How do you avoid melting your origin?"*

**Candidate:** *"Three mechanisms:*
1. *Request Coalescing at CDN & Origin Shield: Millions of edge requests for `segment_1042.m4s` collapse at each CDN PoP to 1 request to our Origin Shield, and 1 request to our packager/object store.*
2. *Multi-CDN Steering: No single CDN wants 200 Tbps concentrated in one metro. A DNS/steering service splits traffic across 2–3 CDNs (e.g., CloudFront, Fastly, Akamai) and shifts weights dynamically if one CDN's error rate or rebuffer ratio spikes.*
3. *ABR Step-Down: Under extreme regional congestion, manifest steering can temporarily cap max bitrate (e.g., 1080p -> 720p), cutting egress bandwidth by ~40–50% immediately."*

### Deep Dive 2: Solving `41.7B/sec` Chat Fan-Out & Reconnect Storms
> **Interviewer:** *"How do you keep chat usable at 8,333 msgs/sec without `41.7B` deliveries/sec?"*

**Candidate:** *"At 8,333 msgs/sec, no human can read 8,333 lines per second anyway—the UI blurs past. We combine three techniques:*
1. *Room Sharding or Sampling/Batching: Either shard a mega-room into logical sub-rooms of ~5,000 viewers (each sub-room sees ~8 msgs/sec), OR run a **Room Aggregator** that samples/rate-limits to **20–30 messages/sec** (prioritizing moderators, highlighted/paid messages, and random sample) and pushes **one batched JSON/Protobuf frame every 250–500ms** to Chat Gateways.*
2. *Hierarchical Pub/Sub: Aggregator publishes the 1-second batch to regional Pub/Sub brokers -> 100 Chat Gateway pods -> fan-out locally over `epoll`/`kqueue` sockets.*
3. *Reconnect Storm Protection: If an AZ drops 1M WebSockets, clients use **exponential backoff + full jitter**, JWT auth is verified locally via cached public keys (zero DB calls), and chat history hydration is deferred or disabled during storm mode."*

---

## 5. 38:00–45:00 | Trade-Offs, Degradation Ladder & Debrief

**Candidate:** *"Under a 10x unexpected spike (50M viewers), we follow a clear degradation ladder:*
1. *Level 1 (Normal): Full 1080p60 ABR + 20 msgs/sec chat + presence counts.*
2. *Level 2 (10x Spike): Enable aggressive chat slow-mode + sampling (5 msgs/sec), pause non-essential presence/viewer-count updates.*
3. *Level 3 (Extreme Overload): Shed chat writes (`read-only` or `emoji-only` mode) and cap video bitrate at 720p to protect CDN capacity—keeping video playback at 99.99%."*

---

## 6. Post-Interview Curveballs

<details>
<summary>1. [Curveball] Why LL-HLS instead of WebRTC for 5M viewers?</summary>

- **Concise Answer:** WebRTC SFUs require stateful per-viewer peer connections and scale poorly/expensively to 5M viewers; LL-HLS uses standard HTTP range/chunked requests that **CDNs cache natively** at 200 Tbps.
- **Go Deeper:** Reserve WebRTC for `<500ms` interactive calls (e.g., co-hosts or small auctions). Media over QUIC (MoQ) is emerging to bridge ~1s latency with CDN cacheability, but LL-HLS is the proven default for 5M+ broadcast.
- **Common Trap:** Trying to run 5M WebRTC SFU streams—which blows up server CPU, stateful routing, and egress cost.
</details>

<details>
<summary>2. [Curveball] How do you handle chat moderation (spam/toxic messages) at 8,333 msgs/sec?</summary>

- **Concise Answer:** Run a fast **inline filter** (bloom filter for banned words + per-user token bucket) before Kafka publish, and an **async ML/moderation worker** that emits `delete_message(msg_id)` tombstones to connected clients.
- **Go Deeper:** Never put a heavy 200ms LLM moderation call synchronously on the chat ingest hot path; fast heuristics block 95% of spam in `<1ms`, and async moderation removes edge cases within ~1–2s.
- **Common Trap:** Blocking every chat message on a synchronous ML inference RPC.
</details>

---

**Navigation:** [Prev: 07 Mock Interview 1: URL Shortener](./07-mock-interview-walkthrough-1-url-shortener-and-spike.md) | [Module Index](./README.md) | [Next: 09 Anti-Patterns](./09-anti-patterns-that-fail-interviews.md)
