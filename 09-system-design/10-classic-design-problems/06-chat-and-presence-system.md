# Chat & Presence System (Classic System Design Problem)

> Design a real-time 1:1 and group messaging system serving `100M DAU` (`50M` concurrent WebSocket connections, `138.9K msg/sec` peak, `1.67M heartbeats/sec`) with stateful WebSocket gateways, per-conversation sequence ordering, offline sync, and reconnect-storm protection.

| Metadata | Value |
| :--- | :--- |
| **Type** | Classic Design Problem |
| **Level** | Advanced |
| **Prerequisites** | [Real-Time & WebSockets](../05-networking-and-edge/README.md), [Kafka & Messaging](../03-messaging-and-streaming/README.md), [Unique ID Generator](./02-unique-id-generator-snowflake-uuidv7.md) |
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
1. **1:1 & Group Chat:** Send/receive text and media pointers in 1:1 chats and groups (up to `500` members).
2. **Delivery & Read Receipts:** `sent`, `delivered`, `read` status indicators.
3. **Online Presence & Typing Indicators:** Show `online`, `offline`, `last_seen_at`, and `typing...` without hammering the database.
4. **Multi-Device Sync & Offline History:** Messages sent while a user is offline are stored and synced in order upon reconnect.

### Non-Functional Requirements
- **Ultra-Low Delivery Latency:** `p99 <= 150 ms` intra-region for online recipients.
- **Total Per-Conversation Ordering:** All participants see messages in the exact same order.
- **High Availability:** `99.99%` connection & message ingest uptime.
- **Scale:** `100M DAU`, `50M` concurrent connections, `4B` messages/day.

### Key Clarifying Questions to Ask
- *Are messages persisted on servers (Slack/Discord/Messenger) or ephemeral once delivered (WhatsApp-style)?* Server-persisted for multi-device history sync.
- *Max group size?* `500` members for standard chat (massive `100K+` live-stream rooms use a different pub/sub broadcast architecture; see [Live Streaming & Low-Latency Chat](./14-live-streaming-and-low-latency-chat.md)).

---

## 2. Capacity Estimation (Worked Math)

Assumptions: `100M DAU`, `50M` concurrent WebSocket connections at peak, avg `40 messages/user/day` (`4B messages/day`), `3x` peak factor, avg message `200 B` stored (`500 B` on wire), presence heartbeat every `30s`, `100K` concurrent WebSockets per gateway server, `128 B` per session entry in Redis.

| Metric | Formula | Value |
| :--- | :--- | :--- |
| **Message QPS (Avg / Peak 3x)** | `4B / 86,400` (`* 3`) | **`46,296 QPS`** / **`138,889 QPS`** |
| **10x / 100x Message Spike** | `138,889 * 10` / `* 100` | **`1.39M QPS`** / **`13.9M QPS`** |
| **Presence Heartbeat QPS** | `50M concurrent / 30s` | **`1,666,667 QPS`** (`~1.67M/s`) |
| **Message Storage (Day / Year)** | `4B * 200 B` (`* 365`) | **`800 GB/day`** / **`292 TB/year`** |
| **WebSocket Gateway Fleet** | `50M / 100K conn/node` | **`500 servers`** (`1,000` with 2x headroom) |
| **Session Routing RAM (Redis)** | `50M * 128 B` | **`6.4 GB`** |
| **Peak Message Bandwidth** | `138,889 * 500 B * 8 bits` | **`0.56 Gbps`** (`560 Mbps` payload; TLS overhead ~2x) |

---

## 3. API Design

| Channel / Endpoint | Protocol | Purpose |
| :--- | :--- | :--- |
| `wss://chat.example.com/v1/ws` | WebSocket | Persistent bidirectional stream (`send_msg`, `ack`, `typing`, `heartbeat`) |
| `POST /v1/messages` | HTTPS | Fallback send / media upload metadata |
| `GET /v1/conversations/{id}/messages?after_seq={seq}` | HTTPS | Delta sync on reconnect or scrollback history |
| `POST /v1/presence/batch` | HTTPS | Query online status for visible contact list (`<= 100` IDs) |

---

## 4. Data Model & Storage Choices

- **Messages Table (ScyllaDB / Cassandra):**
  - `messages(conversation_id PK, seq_id CK, msg_id, sender_id, body, created_at)`
  - Partitioned by `conversation_id`, clustered by `seq_id DESC`. Optimized for sequential writes (`139K–1.4M/s`) and range scans (`seq_id > last_seen_seq`).
  - *Hot-partition guard:* For very active long-lived groups, bucket partition key as `(conversation_id, month)` or `(conversation_id, seq_bucket)`.
- **User Inbox / Sync Cursor (ScyllaDB / Postgres):**
  - `user_conversations(user_id PK, conversation_id CK, last_read_seq, last_delivered_seq, muted)`
- **Session Routing Table (Redis Cluster):**
  - `session:{user_id}:{device_id} -> gateway_node_id` (TTL `90s`, refreshed by heartbeats).
- **Presence Store (Redis Cluster, Ephemeral):**
  - `presence:{user_id} -> {status, last_seen_ts}` with `60s` TTL. Never written to disk/SQL on every heartbeat!

---

## 5. High-Level Architecture & Request Flows

```mermaid
flowchart LR
    C1["Sender Client"] -->|WebSocket| GW1["WS Gateway 1"]
    C2["Receiver Client"] -->|WebSocket| GW2["WS Gateway 2"]
    GW1 --> CS["Chat Service"]
    CS -->|"1. Persist (seq_id)"| DB[("ScyllaDB Messages")]
    CS -->|"2. Lookup Session"| Sess[("Redis Session + Presence")]
    CS -->|"3a. Online: Route"| MQ["Kafka / NATS PubSub"]
    MQ --> GW2
    CS -->|"3b. Offline: Push"| Notif["Notification Service (APNs/FCM)"]
    GW1 -.->|Heartbeat| Sess
```

**Legend:** Clients hold persistent WebSocket connections to stateful WS Gateways. When Sender sends a message, Chat Service assigns a per-conversation `seq_id`, writes to ScyllaDB, checks Redis for Receiver's active `gateway_node_id`, and routes via internal pub/sub (Kafka/NATS/gRPC) to `GW2`—or triggers Push Notifications if offline.

---

## 6. Deep Dives (Hardest Parts)

### 6.1 Stateful WebSocket Gateways & Message Routing
Unlike stateless HTTP APIs, a WebSocket connection terminates on a specific `WS Gateway` node (`GW1`).
- **Session Discovery:** When `C2` connects to `GW2`, `GW2` registers `session:{user_id}:{device_id} = gw2_addr` in Redis.
- **Routing:** Chat Service looks up all active devices for `C2` (and all members of a group) and publishes the message to each target gateway's dedicated NATS/gRPC/Redis-PubSub channel. If a user has 0 active sessions, hand off to the [Notification System](./04-notification-system-multi-channel.md).

### 6.2 Per-Conversation Ordering (Why Timestamps Fail)
Client clocks drift, and distributed servers have NTP skew. If Alice and Bob send messages 5ms apart, server timestamps can invert order across devices.
- **Solution:** Assign a **monotonically increasing per-conversation `seq_id`** (`1, 2, 3, ...`) via a single-writer sequencer (e.g., sharded actor / Redis `INCR seq:{conversation_id}` with DB fallback, or Kafka partition keyed by `conversation_id`).
- **Client Dedup & Gap Detection:** Client sends `(client_msg_id, conversation_id)`. Server deduplicates on `client_msg_id`, assigns `seq_id`, and returns `ack(seq_id)`. If Receiver sees `seq_id = 42` after `40`, it knows `41` is missing and calls `GET /messages?after_seq=40`.

### 6.3 Presence Heartbeat Storm (`1.67M QPS`)
`50M` concurrent users sending heartbeats every `30s` = `1.67M writes/sec`—far higher than chat messages (`139K/s`)!
- **Optimizations:**
  1. **Gateway-Level Coalescing:** WS Gateway tracks TCP/WebSocket liveness locally via lightweight WebSocket `PING/PONG` frames; it only writes a **batched** Redis `MSET`/`PIPELINE` update every `30s` (or **on state change**: connect/disconnect/idle).
  2. **Pull-on-View, Not Global Broadcast:** Never broadcast presence changes to all 500 friends on every heartbeat. Clients **subscribe** only to friends currently visible on screen (or poll `/presence/batch` every `30s`).

---

## 7. The Scaling Path (1x -> 10x -> 100x -> Multi-Region)

- **1x (`50M` concurrent, `139K msg/s`):** `1,000` WS Gateway pods (`100K` conn/node with 2x headroom, tuned Linux `ulimit -n`, `epoll`), 12-node ScyllaDB cluster, 6-node Redis session/presence cluster.
- **10x (`500M` concurrent, `1.39M msg/s`):** Scale WS Gateways horizontally (`5,000–10,000` pods); shard Redis session/presence by `user_id`; partition Chat Service by `conversation_id` so each shard owns in-memory `seq_id` counters without cross-node locking.
- **100x (`13.9M msg/s`):** Regionalize WS Gateways + ScyllaDB; use edge Anycast/GeoDNS; shed non-essential features (`typing...` indicators, read receipts, presence) automatically under extreme load.
- **Multi-Region:** Users connect to their nearest regional WS Gateway. Cross-region messages traverse a high-speed **inter-region Kafka/gRPC mesh** to the recipient's home region gateway. Global session directory replicates `user_id -> home_region` (tiny, rarely changes) while `user_id -> gateway_node` stays regional.

---

## 8. Bottlenecks & Hot Spots

1. **Reconnect Storm (Thundering Herd) on Gateway Restart:** If 100 WS Gateways deploy or lose power, `10M` clients reconnect simultaneously, overwhelming TLS handshakes and Redis/DB syncs. *Mitigation:* **Client-side exponential backoff + full jitter** on reconnect; **rolling/canary gateway restarts** (drain 2% of connections at a time with `GOAWAY` frame).
2. **Large Group Fan-Out:** A 500-person group sends 100 msgs/sec = `50K` deliveries/sec. *Mitigation:* Group delivery workers batch lookups of active sessions and use `MGET` in Redis.
3. **File Descriptors & Kernel Memory:** Each idle WebSocket consumes `~10–20 KB` of kernel/app RAM (`100K` conn = `1–2 GB` RAM). Tune `somaxconn`, `tcp_rmem`/`wmem`, and `fs.file-max`.

---

## 9. Handling Unexpected Traffic (Spikes, Storms & Degradation)

| Scenario | Impact at 10x / 100x | Mitigation & Graceful Degradation |
| :--- | :--- | :--- |
| **Network Blip -> 50M Reconnect Storm** | `100x` TLS handshake + `GET /messages` sync spike | **Client exponential backoff + jitter**; L4/Envoy TLS session resumption; rate-limit sync queries per user |
| **Viral Event (New Year's Eve / World Cup Goal)** | `10x` message burst in 60 seconds | Autoscale stateless Chat Service; Kafka buffers bursts; **shed `typing...` and presence updates first** (drop at gateway) |
| **Celebrity Group / Mega-Channel** | Single `conversation_id` partition saturates | Enforce `500`-member cap on standard ordered chat; route broadcast channels to pub/sub fan-out tier |
| **ScyllaDB Write Latency Spike** | Chat Service threads block waiting for DB | Bounded queues + circuit breaker; shed read-receipts (`read_ack`) and presence writes to preserve core text delivery |

---

## 10. Failure Scenarios Table

| Failure Mode | Detection | Blast Radius | Automated Recovery |
| :--- | :--- | :--- | :--- |
| **WS Gateway Node Crash** | L4 health check fails | `~50K–100K` users disconnect | Clients reconnect with jitter to healthy gateways; delta sync via `after_seq` |
| **Redis Session Shard Down** | Timeout | Online routing fails for `1/N` users | Redis Replica failover (`< 5s`); fallback to Push Notification if session unknown |
| **ScyllaDB Node Down** | Coordinator timeout | None (`RF=3`, `LOCAL_QUORUM`) | Automatic hinted handoff + read repair; zero message loss |
| **Cross-Region Link Partition** | Inter-region RTT/error spike | Cross-region messages delayed | Buffer in regional Kafka outbox; drain in `seq_id` order when link heals |

---

## 11. Consistency & Correctness Choices

- **Ordering:** **Strict per-conversation total order** via `seq_id`.
- **Durability:** **Quorum write (`LOCAL_QUORUM` with `RF=3`)** before sending `ack` to sender—guarantees acknowledged messages are never lost.
- **Presence:** **Eventual consistency** (`30–60s` staleness acceptable); never block message delivery on presence.

---

## 12. Security & Abuse Prevention

- **End-to-End Encryption (E2EE, Signal Protocol):** Server stores ciphertext blobs; keys live only on user devices (server only sees `conversation_id`, `sender_id`, `seq_id`, size).
- **Auth & Hijacking Prevention:** Authenticate WebSocket upgrade via short-lived JWT; validate `sender_id` membership in `conversation_id` on every `send_msg`.
- **Spam / Flooding:** Per-user token bucket on `send_msg` (e.g., max `10 msgs/sec`) and group creation limits.

---

## 13. Observability & SLOs

- **SLOs:** Message delivery `p99 <= 150 ms` (online), `99.99%` availability, `0` acknowledged message loss.
- **Key Metrics:** Active WebSocket connections per gateway, reconnect rate/sec, message end-to-end latency, ScyllaDB write `p99`, dropped `typing` / presence shed count.

---

## 14. Cost & Efficiency

- **Connection Density:** Terminating `100K+` WebSockets per node (using Go/Rust/Netty epoll) minimizes gateway fleet cost (`500–1,000` nodes for `50M` concurrent users).
- **Presence Coalescing:** Moving heartbeats to gateway-level `PING/PONG` + batched delta updates cuts Redis write ops by `> 90%`.

---

## 15. Trade-Offs & Alternatives

| Choice | Alternative | Why We Chose This |
| :--- | :--- | :--- |
| **WebSockets** | HTTP Long Polling / SSE | Full-duplex, lowest framing overhead (`2–6 B` per frame vs HTTP headers), ideal for bi-directional chat + typing |
| **Per-conversation `seq_id`** | Client/Server Wall-Clock Timestamps | Immune to clock skew; enables exact gap detection (`after_seq=40`) on reconnect |
| **ScyllaDB (LSM-tree)** | Sharded PostgreSQL | Handles `140K–1.4M` sequential append writes/sec with predictable `p99` and native clustering by `seq_id` |

---

## 16. Curveball Follow-Up Questions

<details>
<summary>1. How do you handle "Offline Sync" when a user opens the app after 2 weeks with 5,000 unread messages across 50 chats?</summary>

Don't push 5,000 messages over the WebSocket on connect. Instead, send a lightweight **Conversation Summary** (`conversation_id -> latest_seq_id, unread_count`). The client renders the chat list immediately and lazy-fetches `GET /v1/conversations/{id}/messages?before_seq=...&limit=50` only for the active/opened chat.
</details>

<details>
<summary>2. How do you support "Multi-Device" (Phone + Laptop) so both stay in sync?</summary>

Store `session:{user_id}` as a Redis Hash/Set mapping `device_id -> gateway_node`. On message send, route to **all** online devices of the recipient *and* all other online devices of the sender (so sent messages appear on the sender's laptop too). Read receipts (`last_read_seq`) are synced the same way.
</details>

<details>
<summary>3. What if a user sends a message while offline in a subway tunnel?</summary>

The client queues the message locally in SQLite/IndexedDB with a UUID `client_msg_id` and `status=pending`. Upon reconnect, it flushes pending messages; the server deduplicates by `client_msg_id` (in case an earlier attempt succeeded before the ack was lost) and returns `seq_id`.
</details>

<details>
<summary>4. How do you prevent a single 500-person group from causing hot-partition contention on ScyllaDB?</summary>

`500` members sending `50 msgs/sec` is small for ScyllaDB, *unless* the partition grows unboundedly over years (hundreds of MBs per partition). Bucket partitions by `(conversation_id, seq_id / 100_000)` so each SSTable partition stays `< 20 MB`.
</details>

<details>
<summary>5. How do you gracefully drain a WebSocket Gateway during a deployment without causing a reconnect storm?</summary>

Perform rolling drains (`2%` of pods per minute). The draining pod stops accepting new connections, sends a custom `RECONNECT` control frame (with a random `0–30s` jitter delay) to connected clients, waits for clients to migrate, and then shuts down.
</details>

<details>
<summary>6. How do you implement "Delete for Everyone" across offline and online devices?</summary>

Write a tombstone/edit event (`type=DELETE, target_seq_id=42`) as a new `seq_id=43` in the conversation stream and update the original row in ScyllaDB (`body=null, is_deleted=true`). Online devices receive `seq_id=43` immediately; offline devices process it during normal delta sync.
</details>

---

## 17. Strong vs Weak Interview Answer

- **Weak Answer:** "Use HTTP polling every 2 seconds against a MySQL `messages` table ordered by `created_at`, and update a `last_seen` column in MySQL on every poll." (Melts the DB at `1.67M QPS` and breaks ordering.)
- **Strong Answer:** Designs **stateful WebSocket gateways** with a **Redis session routing table**, assigns **per-conversation monotonic `seq_id`** for strict ordering and gap-free offline sync, **coalesces presence** at gateways (pull-on-view, ephemeral Redis), persists messages in **ScyllaDB**, and mitigates **reconnect storms** with jittered backoff and rolling drains.

---

## 18. Further Reading

- [Multi-Channel Notification System](./04-notification-system-multi-channel.md)
- [Live Streaming & Low-Latency Chat](./14-live-streaming-and-low-latency-chat.md)
- [Discord: How Discord Stores Trillions of Messages (2023)](https://discord.com/blog/how-discord-stores-trillions-of-messages)

---

**Navigation:** [Prev: 05 News Feed & Timeline](./05-news-feed-and-timeline.md) | [Module Index](./README.md) | [Next: 07 Web Crawler & Politeness](./07-web-crawler-and-politeness.md)
