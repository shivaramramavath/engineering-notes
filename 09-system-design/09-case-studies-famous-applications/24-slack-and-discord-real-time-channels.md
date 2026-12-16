# Slack & Discord: Real-Time Channels, Presence & Fanout (Real-World Case Study)

> A multi-tenant real-time messaging platform delivering sub-200 ms channel fanout, persistent searchable message history across trillions of rows, and online presence across millions of concurrent WebSocket connections.

| Metadata | Value |
| :--- | :--- |
| **Type** | Real-World Case Study |
| **Level** | Advanced |
| **Prerequisites** | [WebSockets & Fanout](../05-messaging-and-streaming/README.md), [Wide-Column Stores (ScyllaDB/Cassandra)](../05-messaging-and-streaming/README.md), [Kafka & Pub/Sub](../04-distributed-systems-theory/README.md) |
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
- **Channels, Threads & DMs:** Persistent group channels (Slack workspaces / Discord guilds) with ordered message history, replies, reactions, and edits/deletes.
- **Real-Time Delivery:** Push new messages, typing indicators, and read-receipts/unread badges within <200 ms.
- **Presence:** Online / Idle / Do-Not-Disturb / Offline status for workspace/guild members.
- **Search & Attachments:** Full-text search across channels and secure media/file uploads.

### Non-Functional Requirements
- **Fanout Skew:** Must handle both 2-person DMs and **500,000-member public Discord servers** (with 50,000+ online simultaneously) without crashing.
- **Message Ordering:** Total causal order per channel (Snowflake IDs).
- **Durability:** Zero message loss once acknowledged.
- **Availability:** 99.99% for core messaging; presence/typing can degrade gracefully under load.

---

## 2. Capacity Estimation (Worked Math)

> **Note:** The numbers below are **illustrative** sizing estimates, not official Slack or Discord internal metrics.

### Assumptions (Illustrative)
- **Concurrent WebSocket Users:** 50 million online simultaneously.
- **Ingress Message Rate (Avg):** 500,000 messages/sec.
- **Average Online Fanout per Message:** 20 recipients (heavily skewed: 1 for DMs, 50,000 for mega-guilds).
- **Average Message Payload:** 500 bytes (metadata + text).

### Throughput & Storage Math
- **Average Outbound Fanout Deliveries:**
  $$500{,}000 \text{ msgs/s} \times 20 = 10{,}000{,}000 \text{ deliveries/sec}$$
- **Single Hot Guild / Viral Channel Spike:**
  - 50,000 online users in 1 channel $\times$ 100 msgs/sec = **5,000,000 deliveries/sec from a single channel!**
- **Daily Message Storage:**
  $$500{,}000 \text{ msgs/s} \times 86{,}400 \text{ s} \times 500 \text{ bytes} = 21.60 \text{ TB/day} \quad (\sim 7.9 \text{ PB/year})$$

---

## 3. API Design

### 1. Send Message (`POST /v1/channels/{channel_id}/messages`)
```json
{
  "nonce": "uuidv7_client_idempotency",
  "content": "Deploying v2.4 now!",
  "thread_id": null
}
```
- **Response (`201 Created`):** `{ "message_id": "12983719283712", "created_at": "..." }` (Snowflake ID).

### 2. Fetch Channel History (`GET /v1/channels/{channel_id}/messages?before=12983719283712&limit=50`)
- Keyset pagination on `message_id` (Snowflake ID)—never `OFFSET/LIMIT`!

### 3. Real-Time Gateway Protocol (WebSocket)
- **Connect:** `wss://gateway.example.com/?v=10&encoding=etf` (binary ETF/Protobuf + zlib-stream compression).
- **Heartbeat:** Client sends `{ "op": "heartbeat", "seq": 42 }` every 30–45s.
- **Resume:** On disconnect, client sends `{ "op": "resume", "session_id": "...", "last_seq": 42 }` to replay missed events from a short-lived Gateway buffer without re-fetching all guild state.

---

## 4. Data Model & Storage Choices

| Data | Primary Key / Partitioning | Engine | Why |
| :--- | :--- | :--- | :--- |
| **Messages** | `(channel_id, bucket)` as partition key; `message_id` (Snowflake) as clustering key | **ScyllaDB / Cassandra** | Time-bucketed partitions (`bucket = 10-day window`) prevent unbounded partition growth while keeping recent channel reads sequential on disk. |
| **Workspaces / Channels / ACLs** | `guild_id`, `channel_id`, `user_id` | Sharded PostgreSQL (Vitess) + Redis | Relational integrity for roles, permissions, and channel membership. |
| **Live Sessions & Guild Routing** | `guild_id -> Guild Actor` | Stateful Erlang/Elixir/Rust Actors + Consistent Hashing | In-memory subscriber lists for ultra-fast fanout. |
| **Search Index** | `channel_id + tokens` | Elasticsearch / OpenSearch (sharded by `workspace_id`) | Full-text search with ACL filtering. |

---

## 5. High-Level Architecture & Request Flows

```mermaid
flowchart LR
    C1[Client A] <-->|WSS + Zlib| GW[WebSocket Gateway]
    C2[Client B] <-->|WSS + Zlib| GW
    C1 -->|POST /messages| API[Message API]
    API -->|1. Persist| SCY[(ScyllaDB Messages)]
    API -->|2. Publish| GUILD[Channel / Guild Fanout Actor]
    GUILD -->|3. Coalesced Push| GW
    API -->|4. Async| KAFKA[Kafka]
    KAFKA --> SEARCH[Search Indexer]
    KAFKA --> PUSH[Mobile Push APNs/FCM]
```

**Legend:**
- **WebSocket Gateway:** Terminates 50M persistent connections; maintains per-user session state and zlib-compressed outbound streams.
- **Channel / Guild Fanout Actor:** Consistent-hashed actor per `guild_id` (or `channel_id`) that knows which Gateway nodes currently hold online members of that channel.
- **Data Services / ScyllaDB:** Coalesces/deduplicates concurrent reads (request coalescing) and stores trillions of time-bucketed messages.

---

## 6. Deep Dives (Hardest Parts)

### 6.1 Time-Bucketed Partitions in ScyllaDB (Avoiding Hot Partitions)
- If you partition messages only by `channel_id`, a 5-year-old active channel grows to **hundreds of millions of rows in 1 partition**, causing compaction timeouts and OOMs.
- **Solution:** Partition key is **`(channel_id, bucket)`** where `bucket` is a 10-day time window derived from the Snowflake `message_id` (`timestamp_ms / 10_days_ms`).
  - Each partition stays bounded (<100 MB).
  - Reading recent messages only hits the latest 1–2 buckets!

### 6.2 Guild / Channel Fanout & "Request Coalescing"
- **The Mega-Guild Problem:** In a 500,000-member Discord server, broadcasting every message to 500,000 individual user queues on every keystroke is wasteful.
- **Two-Tier Routing:**
  - The **Guild Actor** maintains `gateway_node_id -> [user_ids_in_guild]`.
  - When a message arrives, the Guild Actor sends **1 batch frame per Gateway node** (e.g., 500 gateways instead of 50,000 individual RPCs), and each Gateway fans out locally over its in-memory WebSocket map!
- **Read Storm Coalescing:** When 10,000 users click into a channel simultaneously, **Data Services** in front of ScyllaDB coalesce identical `(channel_id, bucket)` queries into **1 DB read** and serve all 10,000 callers from memory.

### 6.3 Presence at Scale (Why It's Harder Than Messages)
- If 50,000 users are online in a server and 1,000 users go idle/offline per minute, broadcasting presence updates to all 50,000 members creates **$O(N^2)$ traffic** (`50,000 * 1,000 = 50M` presence events/min for 1 server!).
- **Solution (Lazy / Viewport Presence):**
  - Never broadcast presence for mega-guilds (>1,000 members) to everyone.
  - Clients only subscribe to presence for **currently visible UI members** (e.g., the 50–100 users in the sidebar list + active DM friends), and updates are batched every 5–10 seconds.

---

## 7. The Scaling Path (1x -> 10x -> 100x -> Multi-Region)

| Scale | Architecture Evolution |
| :--- | :--- |
| **1x (50M WS, 500K msgs/s)** | Sharded WS Gateways; Erlang/Rust Guild Actors; ScyllaDB with 10-day buckets + Request Coalescing Data Services. |
| **10x (500M WS, 5M msgs/s)** | Shard mega-guilds across multiple Fanout Actors; switch mega-channels to **lazy-load** (clients only receive events for the channel currently open in UI); edge POPs terminate TLS/WebSockets. |
| **100x (5B WS)** | Cell-based isolation (each cell owns a subset of workspaces/guilds); shed typing indicators & presence completely on hot guilds; batch message fanout every 200 ms. |
| **Multi-Region** | Home-region per `workspace_id` / `guild_id` (all writes & fanout happen in one region for strict ordering); regional Edge WS POPs proxy over private backbone to home region. |

---

## 8. Bottlenecks & Hot Spots

1. **Hot Partition in ScyllaDB (Viral Channel):** A mega-server channel gets 5,000 messages/sec during a livestream event.
   - *Mitigation:* Request coalescing in front of ScyllaDB + aggressive Redis/in-memory ring buffer for the latest 100 messages of hot channels (99% of reads never hit ScyllaDB!).
2. **Gateway Reconnect Storm (Thundering Herd):** A deployment or network blip drops 2 million WebSocket connections at once.
   - *Mitigation:* Client-side jittered exponential backoff + **`Identify` rate-limiting** (e.g., max 1,000 new sessions/sec per cluster) + **Gateway `Resume` tokens** so reconnecting clients don't trigger full guild state hydration.
3. **Typing Indicator Storm:** 1,000 users typing in a viral channel.
   - *Mitigation:* Throttle typing events per channel (e.g., max 1 broadcast/sec per channel, or disable typing indicators entirely when `online_members > 500`).

---

## 9. Handling Unexpected Traffic (Spikes, Storms & Degradation)

- **10x Spike (Major Game Launch / Global Outage / Celebrity AMA):**
  - Enable **Slowmode** or automatic fanout batching (coalesce messages into 250 ms frames).
  - Shed typing indicators and presence updates on hot channels automatically.
- **100x Spike / Gateway Storm:**
  - **Degradation Ladder:**
    1. Shed all ephemeral events (`typing_start`, `presence_update`).
    2. Disable `Resume` replay buffers -> force clients to `GET /messages` lazily only for the channel they are currently viewing.
    3. Rate-limit `Identify` handshakes at the edge with `Retry-After` + jitter.
    4. Pause search indexing & link-preview unfurling workers (core message delivery stays online).

---

## 10. Failure Scenarios Table

| Failure | Blast Radius | Detection | Automated Mitigation |
| :--- | :--- | :--- | :--- |
| **WebSocket Gateway Node Dies** | ~100K–500K users disconnected | L4 health check | Clients reconnect with jitter + `Resume` token to healthy Gateways without full re-sync. |
| **Guild Actor Crashes** | 1–500 guilds pause real-time push for ~2s | Actor supervisor / consistent hash ring | Supervisor restarts actor on healthy node; Gateways re-subscribe; missed msgs fetched via `after=last_msg_id`. |
| **ScyllaDB Node Slow / Down** | 1/N partitions degraded | Quorum timeout / p99 alarm | `LOCAL_QUORUM` (2/3 replicas) continues serving; Data Services coalescing shields DB from retry storms. |
| **Search Cluster Outage** | `Ctrl+F` search fails | Circuit breaker open | Core messaging and real-time WebSocket fanout are 100% unaffected (decoupled via Kafka). |

---

## 11. Consistency & Correctness Choices

- **Per-Channel Ordering:** Snowflake IDs (64-bit: `42 bits timestamp + 10 bits worker + 12 bits sequence`) generated at the Message API/Channel Sequencer guarantee monotonic ordering per channel.
- **Idempotency (`nonce`):** Mobile clients attach a client-generated `nonce`. If a message send times out on 3G and retries, the API deduplicates `(channel_id, author_id, nonce)` in Redis so the message isn't posted twice.
- **Unread Counts:** Maintained asynchronously per `(user_id, channel_id)` via `last_read_message_id` vs `channel.last_message_id` (computed lazily on open for mega-guilds to avoid updating 500,000 unread counters on every message!).

---

## 12. Security & Abuse Prevention

- **Channel ACLs:** Checked at Message API *and* before the Guild Actor pushes a message to a Gateway for a user (so a kicked/banned user immediately stops receiving live messages).
- **Spam / Raid Protection:** Token-bucket rate limits per `(user_id, channel_id)` + automated raid detection (sudden burst of new accounts joining and posting links).
- **Safe Link Unfurling & Attachments:** Link previews are fetched by an isolated proxy blocking RFC1918 IPs (SSRF prevention); image/file attachments are served from a separate sandboxed CDN domain (`cdn.example-usercontent.com`) to prevent XSS/cookie theft.

---

## 13. Observability & SLOs

- **SLIs / SLOs:**
  - Message Send -> Fanout Delivery Latency: p50 < 50 ms, p99 < 200 ms.
  - Message Durability: 0% acknowledged loss.
  - Gateway Availability: 99.99%.
- **Key Metrics:** Gateway `Identify` queue depth, ScyllaDB p99 & compaction lag, request coalescing hit ratio, and per-guild fanout queue depth.

---

## 14. Cost & Efficiency

- **Erlang/Elixir (BEAM) or Rust Actors:** Lightweight processes/tasks allow a single node to hold hundreds of thousands of guild/session actors with minimal RAM overhead.
- **Zlib-Stream / Zstd WebSocket Compression:** Compressing repetitive JSON/ETF payloads over long-lived WebSockets cuts egress bandwidth by **60–75%**.
- **Lazy Channel Loading:** On connect, don't send message history for all 100 channels a user belongs to—only send metadata (`last_message_id`) and fetch messages on-demand when the user clicks a channel.

---

## 15. Trade-Offs & Alternatives

| Decision | Chosen | Alternative | Trade-Off |
| :--- | :--- | :--- | :--- |
| **Message Storage** | ScyllaDB (time-bucketed) | Sharded PostgreSQL | ScyllaDB handles massive write throughput and trillions of rows effortlessly with predictable tail latency; loses cross-channel SQL joins (not needed for chat). |
| **Presence** | Lazy / Viewport-based | Global broadcast to all members | Avoids $O(N^2)$ explosion in 500K-member servers; users don't see offline/online flips for off-screen members. |
| **Fanout** | Gateway-batched Guild Actors | Direct Redis Pub/Sub per channel | Dedicated Guild Actors + Gateway batching avoid Redis Pub/Sub memory/network bottlenecks on mega-guilds. |

---

## 16. Curveball Follow-Up Questions

<details>
<summary>1. Why did Discord migrate from MongoDB -> Cassandra -> ScyllaDB for storing trillions of messages?</summary>

- **Answer:** MongoDB's working-set index outgrew RAM, causing random disk I/O bottlenecks. Cassandra solved write scalability, but JVM **Garbage Collection (GC) pauses** and compaction storms caused severe p99 latency spikes on hot partitions. **ScyllaDB** (C++ rewrite of Cassandra, shard-per-core, no JVM GC) combined with **Request Coalescing Data Services** cut p99 read/write latency dramatically.

</details>

<details>
<summary>2. How do you compute "Unread Badges" for a user who is in 500 channels without doing 500 DB queries on login?</summary>

- **Answer:** Store a compact **Read-State map** per user (`channel_id -> last_read_msg_id`) in a fast KV/Redis store, and keep `channel_id -> last_msg_id` in memory/Redis. On login, compare the two in memory (1 fast read) rather than counting unread rows in ScyllaDB!

</details>

<details>
<summary>3. What happens if 100,000 users in a Discord server all have the app open and a bot posts 50 messages/sec?</summary>

- **Answer:** **Lazy channel subscription + batching:** Only users *currently viewing that specific channel* receive the 50 msgs/sec stream; users viewing other channels only get a throttled unread-dot update. Additionally, the Gateway batches frames every 100–250 ms.

</details>

<details>
<summary>4. How do you handle message edits and deletes in an append-heavy wide-column store like ScyllaDB without creating tombstones everywhere?</summary>

- **Answer:** Edits overwrite the `content` column in-place (with `edited_at` timestamp) using the same `(channel_id, bucket, message_id)` primary key. For deletes, instead of massive range tombstones, use **soft-deletes** (`deleted = true`) or single-row deletes, and tune `gc_grace_seconds` + compaction carefully.

</details>

<details>
<summary>5. How does Slack's "Workspace" model differ architecturally from Discord's "Guild" model?</summary>

- **Answer:** Slack workspaces are typically smaller (tens to low thousands of employees) with strict enterprise compliance (DLP, retention, eDiscovery, SSO), whereas Discord guilds can have **1M+ members** with extreme fanout skew, requiring aggressive lazy presence, sharded guild actors, and request coalescing.

</details>

<details>
<summary>6. A user loses Wi-Fi in an elevator for 2 minutes and reconnects. How do they catch up without downloading everything?</summary>

- **Answer:** The client sends a WebSocket `Resume` frame with `session_id` and `last_seq`. The Gateway checks its short-lived ring buffer (e.g., last 5 minutes of events) and replays only the missed events. If the gap is too large, the client falls back to `GET /messages?after=last_msg_id` for the active channel.

</details>

---

## 17. Strong vs Weak Interview Answer

| Dimension | Weak Answer | Strong Answer |
| :--- | :--- | :--- |
| **Fanout** | "Loop over all channel members and push to Redis Pub/Sub." | Explains Gateway-batched fanout, lazy channel subscriptions, and $O(N^2)$ presence pitfalls in mega-guilds. |
| **Storage** | "Store messages in MySQL with `OFFSET` pagination." | Uses time-bucketed partitions `(channel_id, bucket)` in ScyllaDB/Cassandra, Snowflake keyset pagination, and Request Coalescing. |
| **Spikes** | "Add more WebSocket servers." | Handles Gateway reconnect storms with jittered `Identify` rate limits, `Resume` tokens, and shedding typing/presence first. |

---

## 18. DOCUMENTED / INFERRED / OUR DESIGN

### DOCUMENTED (Verified Public Sources)
- **Discord Message Storage (ScyllaDB & Request Coalescing):** Bo Ingram, *"How Discord Stores Trillions of Messages"* (Discord Engineering Blog, 2023) — https://discord.com/blog/how-discord-stores-trillions-of-messages — documents migrating from Cassandra to ScyllaDB, 10-day time-bucketed partitions, and Rust **Data Services** performing request coalescing to eliminate hot-partition read storms.
- **Discord Gateway & Elixir/Rust Architecture:** Discord Engineering Blog (*"Using Rust to Scale Elixir for 11 Million Concurrent Users"*, 2020) — documents stateful guild actors and Gateway fanout batching.
- **Slack Architecture:** Slack Engineering Blog documents WebSocket Edge Gateways (`Flannel` edge cache for workspace state) and Vitess-sharded MySQL for workspace/channel data.

### INFERRED (Engineering Deductions)
- Viewport/lazy presence subscriptions and automatic typing-indicator shedding are used when channels exceed hundreds/thousands of concurrent online users.
- `Identify` handshake rate-limiting and `Resume` ring buffers protect Gateways during regional network drops.

### OUR DESIGN (First-Principles Design in This Note)
- The illustrative capacity math (50M concurrent WS, 500K msgs/s, 10M avg fanout, 5M/s single-channel spike, 21.6 TB/day) and the 4-step degradation ladder are **our first-principles design**.

---

## 19. Sources & Further Reading
- [How Discord Stores Trillions of Messages (Discord Blog, 2023)](https://discord.com/blog/how-discord-stores-trillions-of-messages)
- [Slack Engineering Blog](https://slack.engineering/)
- [Google SRE Book — Addressing Cascading Failures](https://sre.google/sre-book/addressing-cascading-failures/)

---

**Navigation:** [Prev: Zoom & Google Meet WebRTC SFU](./23-zoom-and-google-meet-webrtc-sfu.md) | [Module Index](./README.md) | [Next: Stripe & Payment Ledgers](./25-stripe-and-payment-ledgers.md)
