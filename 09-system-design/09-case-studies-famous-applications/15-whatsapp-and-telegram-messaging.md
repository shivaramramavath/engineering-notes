# WhatsApp & Telegram: Real-Time Messaging (Real-World Case Study)

> Global real-time messaging platforms sustaining hundreds of millions of persistent connections, end-to-end encryption (Signal/Noise vs MTProto), store-and-forward offline delivery, and massive group/channel fanout under New Year's Eve 10x–100x spikes.

| Metadata | Value |
| :--- | :--- |
| **Type** | Real-World Case Study |
| **Level** | Advanced |
| **Prerequisites** | [Module Index](./README.md), [Twitter/X Timeline](./14-twitter-x-timeline-and-celebrity-fanout.md), [SD Conventions](../SD_CONVENTIONS.md) |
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
- **1:1 & Group Chat:** Send/receive text and media with delivery receipts (`sent`, `delivered`, `read`).
- **Offline Store-and-Forward:** Queue messages for offline recipients and deliver immediately on reconnect.
- **Online Presence & Last Seen:** Show online/typing indicators with privacy controls.
- **Broadcast Channels (Telegram-style):** 1-to-millions public channel broadcasts alongside E2E encrypted 1:1 chats.

### Non-Functional Requirements (`OUR DESIGN`)
- **Latency:** Message delivery `< 100 ms` p95 for online users.
- **Ordering:** Strict causal/per-conversation ordering.
- **Connection Scale:** Hundreds of millions of concurrent long-lived TCP/WebSocket connections.
- **Availability:** `99.99%` message routing.

---

## 2. Capacity Estimation (Worked Math)

> **Note:** The numbers below are **illustrative (`OUR DESIGN`)** for a global 2B-DAU messaging platform, verified in Python.

**Assumptions:**
- Daily Active Users (DAU): `2B`
- Messages per day: `100B`
- Concurrent persistent TCP/WebSocket connections (25% of DAU): `500M`
- Memory per connection (Erlang/BEAM lightweight process + kernel socket buffers): `20 KB`
- Connections per tuned gateway node: `2M`

**Calculations:**
- **Message QPS (Avg):** `100,000,000,000 / 86,400 s = 1,157,407 msg/s`
  - Peak (3x): `3,472,222 msg/s`
  - **10x Spike (New Year's Eve Midnight):** `11,574,074 msg/s`
  - **100x Reconnect Storm (After ISP/DC Flap):** Hundreds of millions of TLS handshakes/sec if clients reconnect without jitter.
- **Gateway Memory & Node Count:**
  - `500,000,000 × 20 KB = 10 TB` RAM total across the gateway fleet.
  - `500,000,000 / 2,000,000 per node = 250` gateway nodes (plus N+2 redundancy).

---

## 3. API Design (Stateful Wire Protocol)

Unlike REST/HTTP polling, messaging uses persistent binary frames over **TCP / WebSocket / QUIC** (e.g., XMPP-derived binary frames in WhatsApp, MTProto in Telegram):

```json
// Client -> Gateway (Send Message)
{
  "type": "MSG_SEND",
  "client_msg_id": "uuid-v7-0192...",
  "chat_id": "c_8812",
  "ciphertext": "<Signal-Double-Ratchet-base64>",
  "ts_ms": 1765810800000
}
// Gateway -> Client (Server Ack)
{ "type": "MSG_ACK", "client_msg_id": "uuid-v7-0192...", "seq_id": 994812, "status": "SENT" }
```

---

## 4. Data Model & Storage Choices

| Data Domain | Store (`DOCUMENTED` / `OUR DESIGN`) | Why |
| :--- | :--- | :--- |
| **Connection & Session Routing** | **Erlang/BEAM ETS & Mnesia** (`DOCUMENTED` WhatsApp) / Redis Cluster (`OUR DESIGN`) | Maps `user_id -> gateway_node_id, socket_pid` in microseconds. |
| **Offline Message Queue** | **Store-and-Forward Queue (Cassandra/ScyllaDB or Mnesia)** (`DOCUMENTED`: WhatsApp deletes from server once delivered; `DOCUMENTED`: Telegram stores cloud history across DCs) | Partitioned by `(recipient_id, seq_id)` for fast sequential drain on reconnect. |
| **Encrypted Media Blobs** | **Object Storage + CDN** (`OUR DESIGN`) | Client encrypts media with a random AES-256 key, uploads ciphertext blob, and sends the URL + key inside the E2E encrypted message. |
| **Group Membership & Channels** | **Sharded SQL / KV** (`OUR DESIGN`) | Authoritative member list for fanout workers. |

---

## 5. High-Level Architecture & Request Flows

```mermaid
flowchart LR
    Alice["Alice (Sender)"] -->|Persistent TCP/WS| GW1["Gateway Node A (BEAM/Go)"]
    GW1 -->|1. Lookup Bob's Gateway| Dir["Session Directory (ETS/Redis)"]
    GW1 -->|2a. Bob Online| GW2["Gateway Node B"]
    GW2 -->|3a. Push Frame| Bob["Bob (Online)"]
    GW1 -->|2b. Bob Offline| OfflineQ["Offline Store-and-Forward Queue"]
    OfflineQ -.->|3b. Push Notification| APNs["APNs / FCM"]
    Alice -->|Upload Encrypted Media| MediaCDN["Media Store + CDN"]
```

*Legend: Solid arrows = real-time message routing; dashed arrow = wake-up push notification when recipient is offline.*

---

## 6. Deep Dives (Hardest Parts)

### A. Sustaining Millions of Connections per Box (`DOCUMENTED` — WhatsApp)
WhatsApp famously ran **2M+ concurrent TCP connections per FreeBSD server** using:
- **Erlang / BEAM VM:** Each connection is a lightweight actor (~few KB, isolated heap, preemptive scheduling, hot code upgrades).
- **OS/Kernel Tuning:** Raising `maxfiles`, tuning `somaxconn`, and shrinking TCP send/receive buffers so `500M` sockets don't exhaust kernel slab memory.

### B. E2E Encryption: WhatsApp (Signal) vs Telegram (MTProto) (`DOCUMENTED`)
- **WhatsApp (Signal Protocol + Noise):** Every 1:1 and group chat is E2E encrypted by default using **X3DH** key agreement + **Double Ratchet** (forward secrecy + post-compromise security). For groups, **Sender Keys** avoid encrypting `N` separate copies on the client—the client encrypts once with its Sender Key, and the server fans out the ciphertext.
- **Telegram (MTProto):** Default Cloud Chats use **client-server encryption** (stored encrypted on Telegram's multi-DC servers for instant multi-device sync), while **Secret Chats** use device-to-device E2E encryption.

### C. Group Chats vs 1M-Subscriber Channels
- **Small Groups (<= 1,000 members):** Server-side fanout workers look up each member's session and route to their gateway or offline queue.
- **Mega-Channels (1M+ subscribers, Telegram):** Cannot fan out 1M writes per post! Channels act like **fanout-on-read** / pub-sub trees: the channel writes once to a partitioned log, and only active subscribers pull/receive lightweight invalidation notifications.

---

## 7. The Scaling Path (1x -> 10x -> 100x -> Multi-Region)

| Scale | Bottleneck | Architectural Evolution |
| :--- | :--- | :--- |
| **1x** | Single WebSocket server + Postgres | Sticky LB + Redis Pub/Sub for cross-node routing. |
| **10x** | Kernel FD limits & Pub/Sub broadcast storm | **BEAM/FreeBSD** 2M-conn nodes + **Session Directory** (direct node-to-node RPC, no global pub/sub). |
| **100x** | Reconnect storms & group fanout | **Jittered client backoff**, edge TLS termination, **Sender Keys** + **channel pub/sub trees**. |

---

## 8. Bottlenecks & Hot Spots

1. **Thundering Herd Reconnect Storm:** After a regional network blip, 50M mobile clients reconnect at the exact same second -> TLS handshake CPU exhaustion.
   - *Mitigation:* Mandatory **exponential backoff + full jitter** in client SDKs + **TLS session resumption** + **connection admission rate limiting** at L4/Edge.
2. **Presence ("Online / Last Seen") Broadcast Storm:** Sending "Alice is online" to 500 contacts every time Alice unlocks her phone creates `10x` more traffic than actual messages.
   - *Mitigation:* **Lazy presence**—only query/subscribe to presence when a user actually opens a specific chat window.

---

## 9. Handling Unexpected Traffic (Spikes, Storms & Degradation)

- **10x Spike (New Year's Eve Midnight):**
  - **Shed Presence & Typing Indicators:** Immediately drop `typing...`, `online`, and read-receipt broadcasts (`DEGRADED_EXPERIENCE`), reserving 100% of gateway/routing capacity for actual text messages.
  - **Defer Media Pre-Fetching:** Disable automatic thumbnail/video pre-download on mobile clients via server config flags.
- **100x Spike (Reconnect Storm / Viral Channel):**
  - **Edge Admission Control:** Token-bucket new TLS handshakes per gateway node so existing connected users aren't dropped.
  - **Offline Queue Backpressure:** Batch writes into Cassandra/ScyllaDB and coalesce push notifications (send 1 APNs/FCM wake-up instead of 50).

---

## 10. Failure Scenarios Table

| Failure Scenario | Blast Radius | Detection | Automated Mitigation |
| :--- | :--- | :--- | :--- |
| **Gateway Node Crash** | ~2M connected users | Health check / TCP FIN | Clients reconnect with **jitter** to healthy gateways; Session Directory updates. |
| **Session Directory Stale** | Misrouted messages | RPC `USER_NOT_HERE` | Gateway returns negative ack; sender falls back to Offline Queue + directory refresh. |
| **APNs / FCM Throttling** | Delayed offline wake-ups | Push error rate | Coalesce multiple unread messages into a single push notification per user. |

---

## 11. Consistency & Correctness Choices

- **Deduplication:** Clients attach a `client_msg_id` (UUIDv7); server/recipient deduplicate retries idempotently.
- **Per-Chat Ordering:** Assign a monotonically increasing `seq_id` per `chat_id` (or server-received timestamp + tie-breaker) so messages render in consistent order.

---

## 12. Security & Abuse Prevention

- **E2E Key Verification:** Safety numbers / QR codes to detect MITM key changes.
- **Spam & Bulk Messaging:** Rate-limit new accounts on how many *unique* non-contact recipients they can message per hour.

---

## 13. Observability & SLOs

- **SLOs:** Online message delivery `< 100 ms` p95; Reconnect time `< 3 s` p95 (excluding jitter); `0` silent message drops.
- **Key Metrics:** Active connections per node, TLS handshake queue depth, Offline Queue drain rate.

---

## 14. Cost & Efficiency

- **Ephemeral Server Storage (WhatsApp model):** Deleting messages from server storage immediately after delivery ack keeps storage costs near zero compared to retaining years of cloud history.
- **Lazy Presence:** Cuts presence-related network chatter by `> 80%`.

---

## 15. Trade-Offs & Alternatives

| Decision | Chosen | Alternative | Trade-Off |
| :--- | :--- | :--- | :--- |
| **History Storage** | **Device-primary + Ephemeral Queue** (WhatsApp) vs **Cloud Sync** (Telegram) | Either/Or | Ephemeral queue is cheap & private, but multi-device sync is harder; Cloud sync makes multi-device effortless, but requires massive server storage & trust. |
| **Presence** | **Lazy / On-Demand** | Eager broadcast to all contacts | Slight delay (~100 ms) when opening a chat, but eliminates 80%+ of wasted fanout traffic. |

---

## 16. Curveball Follow-Up Questions

<details>
<summary>1. How does WhatsApp support multiple linked devices (Web/Desktop) if messages are E2E encrypted and deleted from the server?</summary>

Each linked device has its own Signal identity key pair. The sender's client maintains a separate Signal session per recipient device (or fans out Sender Key distributions) and sends `N` device-encrypted copies (capped at e.g. 4–5 devices), so the phone doesn't even need to be online for Web/Desktop to receive messages.
</details>

<details>
<summary>2. Why not use HTTP long-polling or gRPC-Web for 500M mobile clients?</summary>

HTTP polling wastes battery and creates massive header/connection overhead. Persistent binary TCP/WebSocket frames keep per-message overhead to a few bytes and allow instant server-to-client push.
</details>

<details>
<summary>3. How do you guarantee a message isn't lost if the recipient's Gateway Node crashes *just* after the sender's Gateway Node hands it off?</summary>

The message is only deleted from the sender's / Offline Queue **after** the recipient's *client device* sends an application-level `DELIVERED_ACK` back to the server—never on mere TCP `send()`.
</details>

<details>
<summary>4. What happens in a 200,000-member Telegram supergroup when someone types a message?</summary>

It cannot use 200k Signal Sender Keys or 200k individual DB writes per message. Supergroups are stored as a single shared conversation log (cloud-encrypted) and delivered via pub-sub to currently online members viewing the chat, while offline members pull new messages lazily when they open the app.
</details>

<details>
<summary>5. Why does a "typing..." indicator never go to the Offline Queue?</summary>

Typing indicators are ephemeral state (`TTL ~ 3–5 s`). If the recipient is offline or the system is under 10x load, dropping typing indicators is completely invisible and saves huge bandwidth.
</details>

---

## 17. Strong vs Weak Interview Answer

- **Weak Answer:** "Use WebSockets with a load balancer and Kafka, and store all messages in MySQL." (Ignores 2M-conn-per-node memory math, reconnect storms, E2E encryption key distribution, lazy presence, and store-and-forward ack semantics.)
- **Strong Answer:** Calculates **500M connections = 10 TB RAM / ~250 BEAM nodes**, explains **Session Directory** direct routing, **client-ack-driven Offline Queue deletion**, **lazy presence**, **Signal vs MTProto**, and **shedding presence/typing under NYE 10x spikes**.

---

## 18. DOCUMENTED / INFERRED / OUR DESIGN

- **DOCUMENTED:**
  - **WhatsApp:** Erlang/BEAM VM, FreeBSD tuning (`2M+` connections/node), Mnesia/ETS, Noise + Signal Protocol (`WhatsApp Security Whitepaper`, `1 million is so 2011` blog).
  - **Telegram:** MTProto, Cloud Chats vs E2E Secret Chats, Supergroups/Channels (`https://core.telegram.org/mtproto`).
- **INFERRED:**
  - Exact modern connection-per-node ratios post-Meta infrastructure integration and exact Telegram DC sharding.
- **OUR DESIGN:**
  - Illustrative `2B` DAU / `100B` msgs/day / `500M` concurrent connections math and NYE 10x–100x load-shedding architecture.

---

## 19. Sources & Further Reading

- WhatsApp — [WhatsApp Encryption Overview (Whitepaper)](https://www.whatsapp.com/security/WhatsApp-Security-Whitepaper.pdf)
- Rick Reed (WhatsApp) — *1 million is so 2011* (Erlang/FreeBSD scaling)
- Telegram — [MTProto Mobile Protocol](https://core.telegram.org/mtproto)

---

**Navigation:** [Prev: Twitter/X Timeline & Celebrity Fanout](./14-twitter-x-timeline-and-celebrity-fanout.md) | [Module Index](./README.md) | [Next: Uber & Ola Dispatch & Geospatial](./16-uber-and-ola-dispatch-and-geospatial.md)
