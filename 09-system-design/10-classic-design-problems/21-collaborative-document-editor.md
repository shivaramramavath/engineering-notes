# Collaborative Document Editor (Classic System Design Problem)

> Real-time multi-user editing (Google Docs / Notion-style) using OT or CRDTs for conflict-free convergence, stateful WebSocket doc-sharding, and operation-log compaction under viral "all-hands" doc spikes.

| Metadata | Value |
| :--- | :--- |
| **Type** | Classic Design Problem |
| **Level** | Advanced |
| **Prerequisites** | [Distributed Systems Theory](../04-distributed-systems-theory/README.md), [Messaging & Streaming](../05-messaging-and-streaming/README.md), [Networking & Edge](../01-networking-and-edge/README.md) |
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
1. **Concurrent Real-Time Editing:** Multiple users edit the same document simultaneously with live character/block updates and remote cursor presence.
2. **Offline Edits & Reconnect:** Users edit offline on a flight and merge cleanly upon reconnect without losing work.
3. **Version History & Snapshots:** View past revisions, restore earlier versions, and comment/suggest.
4. **Permissions:** Owner, Editor, Commenter, Viewer access control.

### Non-Functional Requirements
- **Convergence:** Strong Eventual Consistency—all editors converge to the exact same document state regardless of network order.
- **Latency:** Keystroke-to-remote-screen `< 150 ms` p95; local keystroke `< 10 ms` (optimistic local apply).
- **Availability:** `99.99%` for doc viewing and local editing.
- **Scale:** 20M DAU, 5M concurrent editors, 100M total documents.

### Clarifying Questions to Ask
- Max concurrent editors/viewers on a single hot doc? *(Typically 50–100 editors, up to 10,000 viewers on a viral/all-hands doc.)*
- Rich text + tables + comments, or plain text? *(Rich text tree/blocks—impacts OT/CRDT granularity.)*

---

## 2. Capacity Estimation (Worked Math)

**Assumptions (Illustrative):**
- `5M` concurrent connected editors during work hours; `20%` (`1M`) actively typing at `1 op/sec` at any instant.
- Average `5` collaborators per active document.
- Operation payload = `128 B`; active workday = `8 hours` (`28,800 s`).
- `100M` total docs, avg `50 KB` snapshot.

| Metric | Formula | Result |
| :--- | :--- | :--- |
| **Edit Ops / Sec (1x)** | `5M * 0.20 * 1 op/s` | `1,000,000 ops/sec` |
| **WebSocket Broadcast / Sec** | `1M ops/s * 5 collaborators` | `5,000,000 msgs/sec` |
| **Raw Op-Log / Day (8h)** | `1M/s * 128 B * 28,800 s` | `3.69 TB/day` |
| **Compacted Op-Log / Day (10:1)** | `3.69 TB / 10` | `368.64 GB/day` |
| **Snapshot Storage (100M docs)** | `100M * 50 KB` | `5.00 TB` |

---

## 3. API Design

```http
GET /v1/docs/{doc_id}?revision=latest
-> 200 OK { "doc_id": "d_99", "rev": 412, "snapshot": {...}, "ws_endpoint": "wss://collab-shard-12.example.com/d_99" }

# WebSocket Frames (wss://.../d_99)
Client -> Server: { "type": "OP", "base_rev": 412, "client_op_id": "c7_81", "ops": [{"ins": "hello", "pos": 14}] }
Server -> Client: { "type": "ACK", "client_op_id": "c7_81", "server_rev": 413 }
Server -> Peers:  { "type": "REMOTE_OP", "server_rev": 413, "ops": [...], "user_id": "u_2" }
Server -> Peers:  { "type": "CURSOR", "user_id": "u_2", "pos": 19 } # Ephemeral, unpersisted
```

---

## 4. Data Model & Storage Choices

| Data | Store | Key / Schema | Purpose |
| :--- | :--- | :--- | :--- |
| **Active Doc State (In-Memory)** | Stateful Collab Server RAM + Redis | `doc_id` pinned via consistent hashing | Applies OT/CRDT ops in memory at `< 1 ms`, broadcasts to connected sockets. |
| **Append-Only Op-Log** | Cassandra / ScyllaDB / DynamoDB | `PK = doc_id`, `CK = server_rev` | Durable ordered history of operations since last snapshot (`1M writes/s` linear scale). |
| **Document Snapshots** | S3 / Object Storage + Metadata in Postgres | `s3://docs/{doc_id}/rev_{N}.zst` | Periodic compacted document state (every 500 ops or 5 min) for fast doc open. |
| **Permissions & Metadata** | Sharded PostgreSQL + Redis Cache | `doc_id`, `acl` | Checked on WebSocket handshake and permission changes. |

---

## 5. High-Level Architecture & Request Flows

```mermaid
flowchart LR
    C1["Editor A"] <-->|WSS| WS["WS Edge Gateway"]
    C2["Editor B"] <-->|WSS| WS
    WS -->|Consistent Hash doc_id| Collab["Stateful Collab Server"]
    Collab --> OpLog[("ScyllaDB Op-Log")]
    Collab --> PubSub["Redis Pub/Sub / Kafka"]
    Collab --> Snap["Snapshot Compactor"]
    Snap --> S3[("S3 Snapshots")]
    WS --> Auth["Auth & ACL Service"]
```
*Legend: WS Edge Gateways terminate TLS/WebSockets and route all connections for a `doc_id` to a single Stateful Collab Server via consistent hashing.*

1. **Open Doc:** Client fetches latest S3 snapshot (`rev=400`) + tail ops (`401..412`) from ScyllaDB, then opens a WebSocket routed to the Collab Server owning `doc_id`.
2. **Edit & Broadcast:** Editor A applies keystroke locally (`0 ms`), sends `OP(base_rev=412)`. Collab Server transforms/merges it against ops `413..N` if needed, assigns `server_rev=413`, appends to Op-Log, ACKs Editor A, and broadcasts to Editor B.

---

## 6. Deep Dives (Hardest Parts)

### 6.1 OT (Operational Transformation) vs CRDT (Conflict-Free Replicated Data Types)
- **OT (Google Docs style):** Requires a central authority (the Collab Server for `doc_id`) to assign total order (`server_rev`) and transform incoming ops against concurrent ops. **Pros:** Compact op payloads, low memory overhead. **Cons:** Complex transformation matrix for rich text; hard to do true P2P/offline multi-hop merges.
- **CRDT (Yjs / Automerge / Fugue style):** Each character/block has a globally unique ID (e.g., `(client_id, lamport_clock)`). Commutative & associative merge—no central server needed for correctness. **Pros:** Effortless offline editing and decentralized sync. **Cons:** Tombstone memory growth (requires periodic GC/compaction).
- **Hybrid Production Choice:** Use **CRDTs (e.g., Yjs/Fugue)** on clients for offline resilience + a **single-owner Collab Server per `doc_id`** to serialize broadcasts, persist op-logs, and trigger tombstone compaction.

### 6.2 Stateful Doc-Sharding & Failover
Routing all editors of `doc_id` to one Collab Server avoids cross-node lock coordination.
- **Consistent Hashing with Lease:** A coordinator (etcd/ZooKeeper/Redis lease) maps `doc_id -> collab_node_7`.
- **Node Crash Recovery:** If `collab_node_7` dies, WS Edge Gateways detect disconnect, wait `1–3 s` jitter, and route reconnects to the new owner `collab_node_9`, which hydrates from `S3 Snapshot + ScyllaDB Op-Log` in `< 100 ms`.

### 6.3 Compaction & Snapshot Garbage Collection
Replaying 100,000 ops on doc open is too slow.
- **Background Compactor:** Every `500 ops` or `5 minutes` of inactivity, serialize the in-memory document state, compress (`zstd`), write to `S3`, update `latest_snapshot_rev` in Postgres, and asynchronously prune older op-log segments (or keep for Version History).

---

## 7. The Scaling Path (1x -> 10x -> 100x -> Multi-Region)

| Scale | Edit Ops/s | Broadcast Msg/s | Architecture Evolution |
| :--- | :--- | :--- | :--- |
| **1x (Baseline)** | `1M ops/s` | `5M msg/s` | Consistent-hashed Collab Servers, ScyllaDB Op-Log, S3 Snapshots. |
| **10x** | `10M ops/s` | `50M msg/s` | Decouple **WS Edge Gateways** (fan-out) from **Collab Engine** (state); batch client ops every `50–100 ms` (coalescing 5 keystrokes into 1 op). |
| **100x** | `100M ops/s` | `500M msg/s` | Cell-based architecture (shard by `workspace_id` / `org_id`); hierarchical fan-out trees for large viewer docs. |
| **Multi-Region** | Geo-local WS | Regional Doc Home | Pin each `doc_id` to the region of its primary editors; remote editors connect to local WS Edge and traverse private backbone to the doc's home Collab Server (or use CRDT async geo-replication for read/offline-heavy workspaces). |

---

## 8. Bottlenecks & Hot Spots
1. **Viral / All-Hands Company Doc (10,000 Viewers, 50 Editors):** Broadcasting every keystroke to 10,000 sockets overwhelms a single Collab Server. **Mitigation:** Separate **Editor Channel** (direct to Collab Server) from **Viewer Fan-Out Tier** (Kafka/PubSub -> stateless WS Edge Gateways).
2. **Large Copy-Paste (100 KB Paste):** Blocks event loop during OT/CRDT parse. **Mitigation:** Chunk large pastes into `16 KB` operations or offload asset/image uploads to S3 presigned URLs (only store the URL in the doc).
3. **Presence / Cursor Storm:** 500 users moving cursors at 20 Hz = `10,000 * 500 = 5M` cursor frames/sec. **Mitigation:** Throttle cursor updates to `2–4 Hz` per client, drop cursor frames under load, and disable remote cursors entirely when `active_users > 100`.

---

## 9. Handling Unexpected Traffic (Spikes, Storms & Degradation)

- **All-Hands / Viral Public Doc (`10,000` Viewers + `50` Editors):**
  - *Illustrative simulation (`classic_problems_16_22_sim.py`, simulation, illustrative):* `50` editors at `2 ops/s` (`100 ops/s`) to `10,000` viewers generates `1,000,000 msg/s` unbatched. Coalescing operations into `100 ms` frames (`10 frames/s`) drops fan-out by **10x** to `100,000 msg/s` with imperceptible latency.
  - **Degradation Ladder:**
    1. `> 100` users: Disable remote cursor & selection broadcasts.
    2. `> 500` users: Switch viewers from live WebSocket op-stream to `2-second` CDN-cached snapshot polling (or `500 ms` batched SSE).
    3. `> 5,000` users: Auto-promote doc to "High-Traffic Viewer Mode" (read-only CDN static/delta endpoint for non-editors).
- **WebSocket Reconnect Storm (Regional Network Blip):**
  - `5M` clients disconnect and reconnect simultaneously. Use **exponential backoff + full jitter** (`1s..30s`) on client reconnects and **local optimistic editing** (buffer ops in IndexedDB) so users keep typing seamlessly while the socket reconnects.

---

## 10. Failure Scenarios Table

| Failure | Blast Radius | Detection | Automated Mitigation |
| :--- | :--- | :--- | :--- |
| **Collab Server Node Crash** | Docs hosted on 1/N nodes | Lease expiration (`5 s`) | Consistent hash re-routes `doc_id` to healthy node; hydrates from S3 + ScyllaDB in `< 100 ms`; clients resend un-ACKed ops. |
| **ScyllaDB Write Spike / Slow** | Op persistence lag | Write p99 > `50 ms` | Collab Server buffers ops in memory +WAL briefly, coalesces client batches (`200 ms`), and sheds cursor updates. |
| **Split-Brain (2 Owners for `doc_id`)** | Divergent op-log | Fencing token mismatch | ScyllaDB `IF NOT EXISTS` / Paxos lightweight transaction or epoch fencing token rejects writes from stale owner. |
| **Client Offline for 3 Days** | Stale client state | `base_rev` far behind | Server sends latest S3 snapshot + CRDT merge (or 3-way diff), avoiding replaying millions of intermediate ops. |

---

## 11. Consistency & Correctness Choices
- **Document State:** Strong Eventual Consistency (SEC) — all clients converge to identical state; total order per `doc_id` via `server_rev`.
- **Presence / Cursors:** Best-effort ephemeral (in-memory only, dropped first under load).
- **Permissions (ACL):** Strong consistency on revoke—when a user's edit access is revoked, push an immediate `REVOKE` control frame to close their WebSocket.

---

## 12. Security & Abuse Prevention
- **ACL Enforcement:** Check `can_edit(user_id, doc_id)` on WebSocket connect *and* cache invalidation on permission downgrade so a revoked editor cannot keep sending `OP` frames over an already-open socket.
- **Payload Bomb / XSS:** Validate op schema, cap max doc size (`50 MB`) and max ops/sec per user (`30 ops/s`), and sanitize rich-text HTML/Markdown on render.

---

## 13. Observability & SLOs
- **SLOs:** Keystroke broadcast p95 `< 150 ms`, Doc open p95 `< 500 ms`, Zero lost ACKed edits (`0.000%`).
- **Key Metrics:** `op_broadcast_latency_ms`, `collab_server_memory_bytes`, `oplog_compaction_lag_ops`, `ws_reconnect_rate`.

---

## 14. Cost & Efficiency
- **Op Coalescing (50–100 ms):** Batching rapid keystrokes reduces WebSocket frames, ScyllaDB writes, and CPU serialization costs by `5x–10x`.
- **Idle Doc Eviction:** Unload `doc_id` from Collab Server RAM after `5 min` with zero connected users, keeping RAM proportional to *active* docs, not `100M` total docs.

---

## 15. Trade-Offs & Alternatives

| Choice | Alternative | Why We Chose It |
| :--- | :--- | :--- |
| **Stateful Doc-Sharded Collab Server** | Stateless servers + Redis lock per keystroke | In-memory doc state + single-writer sequencing gives `< 5 ms` op processing without distributed lock overhead on every keystroke. |
| **CRDT + Central Sequencer** | Pure OT | CRDTs handle offline multi-day edits cleanly without complex OT transformation proofs, while central sequencing keeps broadcasts fast. |
| **ScyllaDB Op-Log + S3 Snapshots** | Store full JSON doc in Postgres on every keystroke | Rewriting 50 KB per keystroke at `1M ops/s` would require `50 GB/s` of DB writes; append-only `128 B` ops are 400x smaller. |

---

## 16. Curveball Follow-Up Questions

<details>
<summary>1. How does "Undo" (Ctrl+Z) work in a multi-user collaborative editor without undoing someone else's typing?</summary>
Use **selective/local undo**: maintain a per-user undo stack storing inverse operations targeting only the specific CRDT item IDs (or OT-transformed positions) created by that user, rather than reverting global `server_rev`.
</details>

<details>
<summary>2. Two users edit the same paragraph offline on an airplane and reconnect 6 hours later. How do you merge cleanly?</summary>
With CRDTs (like Yjs/Fugue), each character has a unique `(client_id, clock)` ID and parent reference. On reconnect, both clients exchange state vectors and merge deterministically without data loss—even if both inserted at the exact same offset.
</details>

<details>
<summary>3. How do you implement "Version History" (e.g., "Restore Tuesday 2:00 PM") without storing 10,000 full snapshots?</summary>
Store periodic snapshots (every 500 ops) in S3 and retain compacted op-log chunks. To view Tuesday 2:00 PM, load the nearest preceding snapshot and replay ops up to `timestamp <= Tue 14:00`. Restoring appends a new diff op-set rather than deleting history.
</details>

<details>
<summary>4. What happens if a malicious user sends `OP`s with `pos: 99999999` or negative offsets?</summary>
The Collab Server validates every incoming op against the authoritative in-memory document bounds/schema before persisting or broadcasting, rejecting malformed ops and disconnecting abusive clients.
</details>

<details>
<summary>5. How do you handle comments anchored to text that another user deletes?</summary>
Anchor comments to CRDT character/block IDs (`start_item_id`, `end_item_id`) rather than integer string offsets. If the anchored text is deleted, the comment remains attached to the tombstone IDs and is marked "Resolved / Deleted context" in the sidebar.
</details>

---

## 17. Strong vs Weak Interview Answer
- **Weak:** "Send the whole document JSON over REST on every keystroke and save it to MongoDB." (Destroys bandwidth, overwrites concurrent edits, melts DB.)
- **Strong:** Uses **OT/CRDT delta ops** over persistent **WebSockets**, pins active docs to **consistent-hashed Collab Servers** backed by an **append-only Op-Log + periodic S3 snapshots**, coalesces ops (`100 ms`), and degrades viral viewer docs to CDN-cached snapshots.

---

## 18. Further Reading
- [Kleppmann et al., *CRDTs and Local-First Software*](https://www.inkandswitch.com/local-first/)
- [Figma Engineering: How Figma's Multiplayer Technology Works](https://www.figma.com/blog/how-figmas-multiplayer-technology-works/)

---

**Navigation:** [Prev: Payment Gateway & Double-Entry Ledger](./20-payment-gateway-and-double-entry-ledger.md) | [Module Index](./README.md) | [Next: Leaderboard & Real-Time Gaming Rank](./22-leaderboard-and-real-time-gaming-rank.md)
