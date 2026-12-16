# Google Docs & Notion: Real-Time Collaborative Editing (Real-World Case Study)

> A collaborative document platform enabling thousands of concurrent users to edit shared rich-text documents and block trees simultaneously with sub-100 ms sync, offline support, and conflict-free convergence.

| Metadata | Value |
| :--- | :--- |
| **Type** | Real-World Case Study |
| **Level** | Advanced |
| **Prerequisites** | [WebSockets & Real-Time](../02-data-storage/README.md), [Consistency Models](../04-distributed-systems-theory/README.md), [Idempotency](../../06-project-patterns/README.md) |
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
- **Real-Time Co-Editing:** Multiple users edit the same document simultaneously (text, formatting, nested blocks/tables) and see each other's changes in <100 ms.
- **Presence & Cursors:** Ephemeral cursor positions, selection highlights, and active collaborator avatars.
- **Offline Editing & Reconnect:** Clients can edit while offline (browser IndexedDB / local SQLite) and merge cleanly upon reconnecting without losing work.
- **Version History:** Browse and restore prior document revisions (named versions or time-based checkpoints).
- **Permissions & Sharing:** Fine-grained ACLs (Owner, Editor, Commenter, Viewer) at workspace, folder, and document/page levels.

### Non-Functional Requirements
- **Convergence (Strong Eventual Consistency):** All clients observing the same set of operations must converge to the exact same document state—even if edits arrive out of order.
- **Low Latency:** Operation broadcast p99 < 100 ms within a region.
- **Durability:** Zero silent data loss once an edit is acknowledged by the server.
- **Hot-Document Scale:** Support 100+ active editors and 10,000+ concurrent viewers on a single viral public doc (e.g., shared syllabus, incident doc, public Notion page).

---

## 2. Capacity Estimation (Worked Math)

> **Note:** The numbers below are **illustrative** sizing estimates, not official Google or Notion internal metrics.

### Assumptions (Illustrative)
- **DAU:** 50 million daily active users.
- **Concurrent Connected Clients (Peak):** 10% of DAU = 5,000,000 concurrent WebSocket connections.
- **Actively Typing Users:** 10% of connected = 500,000 users typing at peak, averaging 1 batched operation every 2 seconds (0.5 ops/sec).
- **Average Operation Size:** 200 bytes (JSON/Protobuf delta).
- **Average Collaborators per Active Doc:** 5 connected clients receiving fanout.

### Throughput & Storage Math
- **Ingress Operations/sec (Peak):**
  $$500{,}000 \times 0.5 \text{ ops/s} = 250{,}000 \text{ ops/s}$$
- **Ingress Bandwidth:**
  $$250{,}000 \times 200 \text{ bytes} = 50.00 \text{ MB/s} \quad (400 \text{ Mbps})$$
- **Fanout Deliveries/sec (Peak):**
  $$250{,}000 \text{ ops/s} \times 5 \text{ collaborators} = 1{,}250{,}000 \text{ outbound msgs/s}$$
- **Daily Operation Log Storage (30% average duty cycle over 24h):**
  $$250{,}000 \times 86{,}400 \times 0.30 = 6{,}480{,}000{,}000 \text{ ops/day}$$
  $$6.48 \times 10^9 \times 200 \text{ bytes} = 1.30 \text{ TB/day (uncompressed op log)}$$
  *(With periodic snapshot compaction + Zstd compression, retained long-term storage drops by 5–10x.)*

---

## 3. API Design

### Document Load (HTTP/2)
```http
GET /v1/docs/{doc_id}?include_snapshot=true
Authorization: Bearer <jwt>
```
- **Response:** `{ doc_id, base_rev: 10482, snapshot: {...}, tail_ops: [...] }` (returns the latest compacted snapshot plus any operations since that snapshot).

### Real-Time Sync Protocol (WebSocket)
- **Client -> Server (`submit_op`):**
  ```json
  {
    "type": "op",
    "doc_id": "doc_9a8f",
    "client_id": "cli_42",
    "op_id": "uuidv7_...",
    "base_rev": 10482,
    "mutations": [{ "block_id": "b_12", "op": "insert_text", "pos": 14, "text": "hello" }]
  }
  ```
- **Server -> Client (`ack` & `broadcast`):**
  - `ack`: `{ "op_id": "uuidv7_...", "assigned_rev": 10483 }`
  - `broadcast`: `{ "assigned_rev": 10483, "client_id": "cli_42", "mutations": [...] }`
- **Ephemeral Presence (`cursor`):** Sent over the same WebSocket but **never persisted** to the op log; dropped silently under load.

---

## 4. Data Model & Storage Choices

| Data | Google Docs Style (OT / Linear) | Notion Style (Block Tree) | Storage Engine |
| :--- | :--- | :--- | :--- |
| **Document Structure** | Flat character/annotation stream + revision log | Recursive tree of typed **Blocks** (`page`, `text`, `table`, `todo`) with `parent_id` & `content[]` | Sharded PostgreSQL (Vitess/Citus) or Spanner for metadata + block state |
| **Operation Log** | Append-only `(doc_id, rev, op_payload)` | Append-only `(doc_id, tx_id, block_deltas)` | Wide-column / KV store (Bigtable / DynamoDB / Cassandra) partitioned by `doc_id` |
| **Compacted Snapshots** | Periodic full state at `rev = K * 1000` | Materialized block tree snapshot | Object storage (S3 / GCS) + Redis hot cache |
| **Live Session State** | In-memory document actor per active doc | In-memory room/document coordinator | Stateful Document Service pods (sticky-routed by `doc_id`) |

---

## 5. High-Level Architecture & Request Flows

```mermaid
flowchart LR
    C1[Client A Browser] <-->|WebSocket| GW[WS Gateway]
    C2[Client B Browser] <-->|WebSocket| GW
    GW -->|Sticky Route by doc_id| DOC[Document Coordinator Pod]
    DOC -->|1. Transform & Sequence| DOC
    DOC -->|2. Append Op| OPLOG[(Op Log Store)]
    DOC -->|3. Broadcast| GW
    DOC -->|4. Async Snapshot| SNAP[Snapshot Worker]
    SNAP --> S3[(Object Storage)]
    GW -->|Presence / Cursors| PRES[Ephemeral Presence Bus]
```

**Legend:**
- **WS Gateway:** Stateless-ish edge terminating millions of TLS WebSocket connections, handling auth/ACL checks and keepalives.
- **Document Coordinator Pod:** Single-writer-per-document actor (routed via consistent hashing + etcd/ZooKeeper lease) that sequences operations in memory for `doc_id`, persists to the Op Log, and fans out to connected gateways.
- **Snapshot Worker:** Periodically compacts every $N$ operations (e.g., 500 ops) into a checkpoint in Object Storage so new joiners don't replay millions of historical ops.

---

## 6. Deep Dives (Hardest Parts)

### 6.1 OT (Operational Transformation) vs. CRDTs
| Dimension | OT (Google Docs style) | CRDTs (e.g., Yjs / Automerge / Figma-style) |
| :--- | :--- | :--- |
| **Authority** | Requires a central server to assign a total order (`rev = 1, 2, 3...`) and transform concurrent ops against intervening ops. | Decentralized; each character/block has a globally unique causal ID (e.g., Lamport clock + `client_id`). Merging is commutative & associative. |
| **Server Memory / CPU** | Server must keep active doc state or recent op history in RAM to transform `base_rev` -> `head_rev`. | Server can act as a dumb relay/persister of binary CRDT updates (much simpler server logic). |
| **Metadata Overhead** | Tiny op payloads; deleted text leaves no tombstones in current state. | Tombstones for deleted characters/blocks grow memory over time unless garbage-collected via vector-clock epochs. |
| **Offline Merge** | Tricky if offline for days (transforming against 10,000 intervening ops is $O(N^2)$ unless rebased/squashed). | Natural offline support; local edits merge cleanly regardless of delay. |
| **Choice** | **OT** for server-authoritative linear rich text with strict ACLs and low payload overhead. | **CRDTs (or Hybrid Block-CRDT)** for local-first, offline-heavy apps or peer-to-peer/multi-region active-active sync. |

### 6.2 Single-Writer Document Coordinator & Sticky Routing
- **Why Sticky Routing?** If two servers simultaneously accept edits for `doc_123`, they will assign conflicting `rev = 105` numbers.
- **Mechanism:** Consistent hashing maps `doc_123` -> Coordinator Pod 7, backed by a distributed lease (e.g., etcd/Spanner lease).
  - If Pod 7 dies, Pod 8 acquires the lease, loads the latest snapshot + tail ops from the Op Log Store, and becomes the new coordinator within ~1–2 seconds.
  - Clients automatically reconnect their WebSocket or the WS Gateway re-routes `doc_123` RPCs to Pod 8.

### 6.3 Separating Editors from Read-Only Viewers
- A public Google Doc or Notion page shared on social media may have **5 editors and 50,000 viewers**.
- If all 50,000 viewers connect directly to the Document Coordinator Pod, it will OOM or saturate its NIC.
- **Solution:** Editors connect to the **Coordinator Pod**; read-only Viewers subscribe to a **Pub/Sub Fanout Tree** (Redis Pub/Sub / Kafka -> WS Gateway edge nodes) that receives a single stream of committed ops from the Coordinator.

---

## 7. The Scaling Path (1x -> 10x -> 100x -> Multi-Region)

| Scale | Architecture Evolution |
| :--- | :--- |
| **1x (5M WS, 250K ops/s)** | Consistent-hashed Document Coordinator pods; Op Log in sharded KV; WS Gateways behind L4/L7 LB. |
| **10x (50M WS, 2.5M ops/s)** | Batch client keystrokes (200–500 ms debounce) to cut ops/s by 3–5x; split Viewers onto edge CDN/SSE fanout; shard Op Log by `(doc_id, chunk_id)`. |
| **100x (500M WS)** | Cell-based architecture (isolated regional cells of WS Gateways + Coordinators + DB); shed cursor/presence broadcasts first; switch viewers from live WS push to 5-second HTTP polling. |
| **Multi-Region** | Home-region per workspace/document (`doc_id` pinned to US/EU/APAC) for low-latency OT sequencing; cross-region read replicas for viewers; or CRDTs for true multi-region active-active editing. |

---

## 8. Bottlenecks & Hot Spots

1. **Hot Document (Viral Public Page):** 100,000 viewers open one public Notion/Google Doc simultaneously.
   - *Mitigation:* Cache the rendered snapshot + tail at the **Edge CDN** for anonymous/public viewers; decouple read-only viewer fanout from the Coordinator Pod.
2. **Thundering Herd on WS Gateway Restart:** Deploying or crashing a WS Gateway drops 100,000 WebSocket connections, causing all 100,000 clients to reconnect and call `GET /v1/docs/{doc_id}` at the exact same millisecond.
   - *Mitigation:* Exponential backoff + full jitter on client reconnect; **delta-sync** (`?since_rev=10480`) instead of re-downloading the full snapshot; graceful drain (`CLOSE_GOING_AWAY` staggered over 60 seconds).
3. **Large Document / Tombstone Bloat:** A 500-page doc with 1M historical edits slows down initial load.
   - *Mitigation:* Paginated block loading (Notion loads only visible blocks/subtrees) + background snapshot compaction.

---

## 9. Handling Unexpected Traffic (Spikes, Storms & Degradation)

- **10x Spike (Classroom / All-Hands Doc):** 500 people open and edit the same doc at 9:00 AM.
  - Client-side batching (coalesce typing into 300 ms chunks) keeps op rate bounded.
  - Coordinator switches presence/cursor broadcasts from 20 Hz to 1 Hz or disables them above 50 active editors.
- **100x Spike (Viral Link / Reconnect Storm):**
  - **Degradation Ladder:**
    1. Disable ephemeral cursor/selection broadcasts (`presence` shed first).
    2. Downgrade read-only viewers from live WebSocket push to 5–10s HTTP cacheable polling (`Cache-Control: max-age=5`).
    3. Rate-limit edits per user/doc (e.g., max 2 ops/sec) while queuing excess locally on the client (IndexedDB).
    4. Lock anonymous public docs to read-only cached snapshots.

---

## 10. Failure Scenarios Table

| Failure | Blast Radius | Detection | Automated Mitigation |
| :--- | :--- | :--- | :--- |
| **Document Coordinator Pod Crash** | Brief 1–2s pause on its assigned docs | Missed lease heartbeat | Another pod acquires lease, reloads snapshot + tail ops, clients resend unacked ops (idempotent `op_id`). |
| **WS Gateway Node Dies** | ~50K–100K users disconnected | L4 health check / TCP RST | Clients reconnect with jittered backoff; local IndexedDB holds unsent ops safely. |
| **Op Log DB Latency Spike** | Edit acks slow down (>500 ms) | Write p99 alarm | Coordinator buffers ops in memory briefly, applies backpressure to clients (coalesce more aggressively), fails over to healthy DB replica. |
| **Split-Brain Coordinator** | Divergent revisions (`rev=105` twice) | Fencing token mismatch on Op Log write | Op Log DB rejects writes with stale fencing token (`expected_epoch = N`), forcing zombie pod to step down. |

---

## 11. Consistency & Correctness Choices

- **Linearizability per Document (OT):** Every committed operation has a single global `rev` number enforced by the Coordinator's fencing token on the Op Log DB.
- **Idempotent Operations:** Clients attach a unique `op_id` (UUIDv7). If a network blip causes the client to retry `submit_op`, the Coordinator deduplicates `op_id` against a recent sliding window so `"hello"` is never inserted twice.
- **Permission Revocation:** Removing a user's edit access must immediately invalidate their WebSocket session (pushing a `permission_revoked` control frame from the Coordinator) rather than waiting for JWT expiry.

---

## 12. Security & Abuse Prevention

- **Authorization on Every Mutation:** Check document ACLs on WebSocket handshake *and* re-verify on permission-change events.
- **XSS / Malicious Rich-Text Payloads:** Sanitize HTML/markdown attributes server-side and render via strict schema-validated block trees (never `innerHTML` raw user strings).
- **Document Bombing:** Cap max document size, max single-op payload (e.g., 64 KB), and max ops/sec per user to prevent a rogue script from filling a shared doc with 100 MB of garbage.

---

## 13. Observability & SLOs

- **SLIs / SLOs:**
  - Op Ack Latency: p50 < 30 ms, p99 < 100 ms.
  - Broadcast Propagation: p99 < 150 ms.
  - Durability: 0% acknowledged op loss.
  - Reconnect Recovery: < 3 seconds after network restore.
- **Key Metrics:** Active WebSockets per gateway, Coordinator lease churns, op-log write latency, client queue depth (reported via telemetry), and presence-shedding triggers.

---

## 14. Cost & Efficiency

- **Client-Side Debouncing:** Batching keystrokes every 250–300 ms reduces WebSocket frames, Coordinator CPU, and Op Log writes by **~4–5x** with imperceptible UX impact.
- **Hibernating Idle Documents:** If no user edits a doc for 5 minutes, the Coordinator flushes a snapshot and **evicts the doc from RAM**, freeing memory for active docs.
- **Binary Encoding (Protobuf / Yjs binary):** Switching from verbose JSON ops to binary Protobuf cuts network egress and Op Log storage by ~50–70%.

---

## 15. Trade-Offs & Alternatives

| Decision | Chosen | Alternative | Trade-Off |
| :--- | :--- | :--- | :--- |
| **Sync Algorithm** | Server-authoritative OT (or Block-Transaction) | Pure P2P CRDT | OT keeps server/client state compact and ACL enforcement trivial; CRDTs excel at long offline merges and multi-region active-active. |
| **Transport** | WebSockets (with SSE/HTTP fallback) | Long Polling | WebSockets avoid HTTP header overhead for high-frequency typing/cursors; requires stateful connection management at gateways. |
| **Storage Model** | Op Log + Periodic Snapshots | Update full doc row on every keystroke | Full-row rewrites cause massive write amplification (100 KB rewrite per 1-byte keystroke); op logs turn writes into tiny appends. |

---

## 16. Curveball Follow-Up Questions

<details>
<summary>1. Two users are offline on an airplane and both edit the same paragraph. What happens when they land?</summary>

- **Answer:** With **OT**, the first user to reconnect commits their ops (`rev 10 -> 15`). The second user's client sends ops based on `base_rev = 10`. The server transforms the second user's ops against `rev 11..15` (or, for huge divergence, uses a semantic/CRDT merge on blocks). With **CRDTs**, both clients hold causal IDs for every character/block, so merging is deterministic and order-independent.

</details>

<details>
<summary>2. What happens if two users simultaneously move the same Notion block into two different parent pages (creating a cycle or split)?</summary>

- **Answer:** Naive CRDTs can create cycles when moving tree nodes concurrently (`A` moves under `B` while `B` moves under `A`). Notion-style block trees solve this either via **server-serialized transactions** (the second move is rejected or rebased if it creates a cycle) or **Kleppmann's tree-move CRDT** (using total order of move timestamps and undoing/skipping cycle-forming moves deterministically).

</details>

<details>
<summary>3. How do you handle Undo (Ctrl+Z) in a collaborative document without undoing someone else's typing?</summary>

- **Answer:** **Selective / Local Undo:** Each client maintains its own undo stack of *its own* operations. When User A hits Ctrl+Z, the client computes the inverse of User A's last op, **transforms that inverse op** against all intervening ops from User B (`OT`), and submits it as a brand-new forward operation.

</details>

<details>
<summary>4. How do you avoid split-brain if a Coordinator pod pauses for 10 seconds due to GC and loses its lease?</summary>

- **Answer:** **Fencing tokens:** Every lease acquisition increments a monotonically increasing `epoch` number. Every write to the Op Log DB includes `WHERE expected_epoch = current_epoch`. When the paused pod wakes up and tries to write with the old epoch, the DB rejects it and the pod immediately drops its WebSocket streams and steps down.

</details>

<details>
<summary>5. A company has 10,000 employees opening the "Q4 All-Hands" doc at once. How do you prevent it from crashing?</summary>

- **Answer:** Separate **Editors** (e.g., 5 presenters) from **Viewers** (9,995 employees). Viewers are served from a **read-only Pub/Sub fanout tier** or edge-cached snapshots, and presence/cursor updates are automatically disabled above a threshold (e.g., >50 active users).

</details>

<details>
<summary>6. How do you support full-text search across 10 billion private blocks while respecting document permissions?</summary>

- **Answer:** Index blocks asynchronously into a sharded search cluster (e.g., Elasticsearch/Lucene) tagged with `workspace_id` / `acl_group_ids`. At query time, filter by the user's authorized `doc_ids` or `acl_group_ids` (post-filtering for small result sets or pre-filtering via roaring bitmaps for large workspaces).

</details>

---

## 17. Strong vs Weak Interview Answer

| Dimension | Weak Answer | Strong Answer |
| :--- | :--- | :--- |
| **Concurrency** | "Use database row locks or last-write-wins." | Explains OT vs. CRDTs, causal ordering, idempotent `op_id`, and selective collaborative undo. |
| **Storage** | "Save the whole JSON document on every keystroke." | Designs an append-only Operation Log + periodic compacted snapshots + in-memory Document Coordinator. |
| **Hot Docs** | "Put a load balancer in front." | Separates Editors (Coordinator) from Viewers (Pub/Sub fanout / CDN), sheds presence first, and uses fencing tokens against split-brain. |

---

## 18. DOCUMENTED / INFERRED / OUR DESIGN

### DOCUMENTED (Verified Public Sources)
- **Notion's Block Data Model & Sharding:** Jake Teton-Landis, *"The data model behind Notion's flexibility"* (Notion Engineering Blog, 2021) — https://www.notion.so/blog/data-model-behind-notion — documents that everything in Notion is a **Block** with `id`, `type`, `properties`, `content` (ordered child block IDs), and `parent`, stored in sharded PostgreSQL.
- **Google Docs OT:** Google Docs uses Operational Transformation (OT) with a central server maintaining document revision history and transforming client operations (documented in Google Wave / Drive / Docs engineering talks and Wave OT whitepaper, 2009–2010).
- **Figma's CRDT-inspired Sync (Adjacent Reference):** Evan Wallace, *"Multiplayer Technology"* (Figma Blog, 2019) — https://www.figma.com/blog/how-figmas-multiplayer-technology-works/ — documents CRDT-inspired property/tree sync with a central authoritative server for ordering.

### INFERRED (Engineering Deductions)
- Large collaborative platforms separate ephemeral presence/cursor traffic from durable operation logs so presence can be shed during viral load spikes without affecting document integrity.
- Sticky routing with distributed leases and fencing tokens is used to serialize operations per active document in memory before persisting to the op log.

### OUR DESIGN (First-Principles Design in This Note)
- The illustrative capacity numbers (50M DAU, 5M concurrent WebSockets, 250K ops/s, 1.30 TB/day op log), the 4-step degradation ladder, and the specific WebSocket/REST payloads are **our first-principles design**.

---

## 19. Sources & Further Reading
- [The data model behind Notion's flexibility (Notion Blog, 2021)](https://www.notion.so/blog/data-model-behind-notion)
- [How Figma's multiplayer technology works (Figma Blog, 2019)](https://www.figma.com/blog/how-figmas-multiplayer-technology-works/)
- [Designing Data-Intensive Applications — Ch. 5 & 9 (Kleppmann)](https://dataintensive.net/)

---

**Navigation:** [Prev: Google Search](./19-google-search-crawling-indexing-ranking.md) | [Module Index](./README.md) | [Next: Dropbox & Google Drive Sync](./21-dropbox-and-google-drive-sync.md)
