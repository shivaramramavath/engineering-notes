# File Storage, Sync & Deduplication (Classic System Design Problem)

> Content-defined chunking (CDC), delta sync, and separate metadata/block planes that cut daily storage and bandwidth by 60%+ while keeping multi-device file trees eventually consistent.

| Metadata | Value |
| :--- | :--- |
| **Type** | Classic Design Problem |
| **Level** | Advanced |
| **Prerequisites** | [Object Storage & Hashing](../../07-cs-fundamentals/system-design-fundamentals/README.md), [Long-Polling / WebSockets](../../06-project-patterns/README.md) |
| **Time to Read** | 25–35 minutes |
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
- **Upload / Download / Sync:** Upload large files (GBs), sync edits across desktop/mobile devices automatically, and support offline edits with conflict resolution.
- **Delta Sync & Deduplication:** Upload/download only changed chunks when a 500 MB file has 10 KB edited; deduplicate identical chunks across versions/users.
- **Sharing & Version History:** Share folders/links with permissions and restore previous file versions (30-day history).

### Non-Functional Requirements
- **Durability:** 11 nines ($99.999999999\%$) for stored file blocks.
- **Low sync notification latency:** Other online devices notified within 1–3 seconds of a file commit.
- **Bandwidth efficiency:** Minimize mobile/desktop upload bytes via client-side chunking and compression.

### Clarifying Questions to Ask
1. *Are we syncing arbitrary binary files or collaborative live-text documents?* (Arbitrary files—Dropbox/Drive sync model, not Google Docs OT/CRDT.)
2. *Cross-user deduplication or per-user/per-org?* (Highlight the security trade-off: cross-user dedup saves massive storage on common binaries/PDFs, but leaks existence via timing side-channels unless mitigated!)

---

## 2. Capacity Estimation (Worked Math)

**Assumptions (illustrative):**
- **Total users:** 500,000,000 (500M) | **DAU:** 100,000,000 (100M)
- **Files modified/synced per DAU per day:** 5
- **Average file size:** 2 MB (chunked into up to 4 MB variable blocks)
- **Peak factor:** 4x average
- **Deduplication + delta savings:** 60% reduction in unique uploaded bytes

**Worked Calculations:**
- **Daily Sync Operations:**
  $$100{,}000{,}000 \times 5 = 500{,}000{,}000\text{ syncs/day}$$
- **Average & Peak Sync QPS:**
  - **Average:** $500{,}000{,}000 \div 86{,}400 \approx 5{,}787\text{ QPS}$
  - **Peak (4x):** $\approx 23{,}148\text{ QPS}$
  - **10x / 100x Spike:** ~231k QPS / ~2.31M QPS (e.g., viral shared link or OS upgrade)
- **Daily Storage Growth:**
  - **Raw Logical Upload:** $500{,}000{,}000 \times 2\text{ MB} = 1{,}000{,}000{,}000\text{ MB} = 1.00\text{ PB/day}$
  - **Net Physical Storage (after 60% dedup/delta):** $0.40\text{ PB/day}$ (~12 PB/month)

---

## 3. API Design

1. **Pre-flight Chunk Check (`POST /v1/files/check_chunks`):**
   - Client sends `[{chunk_hash_sha256, size}]`. Server returns `missing_hashes[]` + pre-signed S3 upload URLs for only the missing chunks.
2. **Commit File Version (`POST /v1/files/commit`):**
   - Body: `{file_id, parent_rev, chunk_hashes: [...], device_id, idempotency_key}`.
   - Returns `200 OK` with new `rev` (or `409 Conflict` if `parent_rev` is stale).
3. **Sync Cursor / Long-Poll (`GET /v1/sync/delta?cursor=seq_9921` or `POST /v1/sync/longpoll`):**
   - Returns list of changed file metadata since `cursor`.

---

## 4. Data Model & Storage Choices

- **Separation of Control Plane (Metadata) and Data Plane (Blocks):**
  1. **Metadata DB (Sharded PostgreSQL 18 / Vitess, sharded by `namespace_id` / `user_id`):**
     - `namespaces(namespace_id, root_folder_id, latest_cursor)`
     - `files(file_id, namespace_id, path, latest_rev, is_deleted)`
     - `file_versions(file_id, rev, chunk_list_json, size, mtime, created_by_device)`
     - `chunks_ref(chunk_hash, ref_count)` (or mark-and-sweep GC)
  2. **Block Store (Object Storage — S3 / GCS):**
     - Immutable content-addressed blobs: `s3://blocks/{sha256[0:2]}/{sha256}`.
     - Never mutated in place!
  3. **Notification Service (Stateful WebSocket / Long-Poll Tier + Redis Pub/Sub):**
     - Maps `namespace_id -> connected_device_sockets[]`.

---

## 5. High-Level Architecture & Request Flows

```mermaid
flowchart LR
    C1["Desktop/Mobile Client (CDC Chunker)"] -->|"1. Check Missing Hashes"| META["Metadata Service"]
    C1 -->|"2. Upload Missing Chunks (Direct)"| S3["Block Storage (S3)"]
    C1 -->|"3. Commit Chunk List (CAS)"| META
    META -->|"ACID Write"| MDB["Sharded Metadata DB (Postgres)"]
    META -->|"Publish Cursor Event"| NOTIF["Notification Service (WS / Long-Poll)"]
    NOTIF -->|"4. Sync Wakeup"| C2["Other Devices"]
    C2 -->|"5. Fetch Delta + Missing Chunks"| S3
```

*Legend: Clients chunk files locally, upload only missing content-addressed blocks directly to S3, commit the ordered chunk list atomically to the Metadata DB, and wake peer devices via the Notification Service.*

---

## 6. Deep Dives (Hardest Parts)

### 6.1 Content-Defined Chunking (CDC) vs. Fixed-Size Chunking
- **Problem with Fixed 4 MB Chunks:** Inserting 1 byte at the beginning of a 100 MB file shifts every byte offset, invalidating **all 25 chunks**!
- **Solution (Rabin Fingerprinting / FastCDC):** Compute a rolling hash over a sliding window (e.g., 48 bytes). Whenever `(rolling_hash & mask) == 0` (with min 512 KB, max 8 MB bounds), cut a chunk boundary. Inserting 1 byte at the start only alters **the first chunk**; the remaining 24 chunks keep identical boundaries and SHA-256 hashes!

### 6.2 Conflict Resolution (Concurrent Offline Edits)
- Device A and Device B both go offline, edit `report.docx` (base `rev=5`), and reconnect.
- Device A commits first (`parent_rev=5` -> succeeds, becomes `rev=6`).
- Device B attempts commit with `parent_rev=5`. Metadata DB rejects with `409 Conflict`.
- **Resolution:** Never silently overwrite! Device B saves its version as a **conflicted copy** (`report (Device B's conflicted copy).docx`) at `rev=7` so zero user work is lost.

### 6.3 Garbage Collection of Orphaned Chunks
- Deleting a file or expiring a 30-day version cannot immediately delete S3 chunks if another file/version references the same `chunk_hash`.
- **Solution:** Periodic **Mark-and-Sweep GC** (or reference counting with grace period): scan active `file_versions` to mark live `chunk_hash`es, and delete unreferenced S3 objects older than a 7-day safety window (avoiding races with in-flight uploads).

---

## 7. The Scaling Path (1x -> 10x -> 100x -> Multi-Region)

| Scale | Sync QPS | Architecture Changes |
| :--- | :--- | :--- |
| **1x** | ~23k QPS | Sharded Postgres (8–16 shards by `namespace_id`), S3 Block Store, WebSocket notification tier. |
| **10x** | ~231k QPS | Put **CloudFront/CDN** in front of popular public/shared S3 blocks; separate read-only sync-delta replicas from commit primaries. |
| **100x** | ~2.31M QPS | Shard Metadata DB into 1,000+ logical shards (Vitess/CockroachDB); **batch client syncs** (debounce rapid local saves for 2–5 s before committing). |
| **Multi-Region** | Global | **Home-region metadata** per `namespace_id` (for strict CAS `rev` ordering) + **multi-region S3 block replication** + Edge POPs terminating TLS/uploads close to users. |

---

## 8. Bottlenecks & Hot Spots

1. **Viral Shared File / Folder:** A public link to a 100 MB PDF is downloaded by 1M users simultaneously.
   - **Fix:** CDN edge caches immutable content-addressed chunks (`Cache-Control: immutable, max-age=31536000`). Origin S3 sees ~1 fetch per edge POP!
2. **IDE / Build Folder Sync Storms:** A developer puts `node_modules/` or `target/` inside their sync folder—creating 100,000 tiny file events per minute.
   - **Fix:** Client-side **local event coalescing** (debounce 2 s) + batch commit API (commit 500 small files in 1 RPC) + default `.syncignore` heuristics.

---

## 9. Handling Unexpected Traffic (Spikes, Storms & Degradation)

- **Reconnect Thundering Herd (Notification Server Restart):** 10M desktop clients lose WebSocket connection simultaneously and reconnect at once.
  - **Defense:** Exponential backoff + full jitter on client reconnect; Notification tier degrades gracefully to **randomized long-poll intervals** (e.g., poll every 60–120 s instead of persistent sockets).
- **10x/100x Upload Storm:**
  - **Defense:** Metadata service issues S3 pre-signed URLs with **rate-limited token buckets** per user/tier; clients throttle background sync bandwidth so interactive metadata reads (`ls`, `download`) stay fast.

---

## 10. Failure Scenarios Table

| Failure | Impact | Detection | Automated Mitigation |
| :--- | :--- | :--- | :--- |
| **Client crashes mid-upload** | Partial chunks in S3; no commit | File never committed | Unreferenced chunks cleaned up by 7-day Mark-and-Sweep GC; client resumes uploading only missing chunks on restart. |
| **Metadata DB shard failover** | Brief write pause for subset of users | Replication lag / healthcheck | Automated primary promotion (< 15 s); clients retry `commit` with `idempotency_key`. |
| **Notification tier outage** | Real-time push delayed | WS drop rate > 20% | Clients fall back to exponential-jittered polling (`GET /v1/sync/delta`). |
| **Silent bit-rot on client/network** | Corrupted file block | Hash mismatch on S3 PUT/GET | S3 `Content-MD5` / SHA-256 checksum verification on every upload and client-side hash verification on every download. |

---

## 11. Consistency & Correctness Choices

- **Strong Consistency on Metadata (`rev` CAS):** Prevents lost updates and guarantees linearizable version history per file.
- **Eventual Consistency for Cross-Device Sync:** Devices converge to the latest `cursor` asynchronously; conflict resolution handles offline divergence cleanly.

---

## 12. Security & Abuse Prevention

- **Cross-User Deduplication Side-Channel (Oracle Attack):** If User A asks `check_chunks(hash)` and the server says "already exists, skip upload," User A learns someone else has that exact file!
  - **Mitigation:** Scope deduplication to **per-user or per-organization** (especially with zero-knowledge / customer-managed encryption keys), OR require a **Proof of Ownership** (server challenges client to hash a random byte range of the chunk before allowing dedup).
- **Encryption:** TLS in transit; AES-256 at rest in S3 (with per-tenant DEKs wrapped by KMS).

---

## 13. Observability & SLOs

- **SLOs:** Durability $99.999999999\%$; Metadata commit availability $\ge 99.99\%$; Sync propagation p95 < 3 s.
- **Key Metrics:** Dedup ratio, chunk upload failure rate, conflict rate, notification reconnect rate.

---

## 14. Cost & Efficiency

- **Dominant Cost:** 0.40 PB/day physical S3 storage (~12 PB/month) and egress bandwidth.
- **Optimizations:**
  - **Zstd-compress chunks** client-side before hashing/uploading (saves both bandwidth and S3 storage).
  - **Cold Tiering:** Move old file versions (> 30 days) or inactive accounts to S3 Glacier Instant Retrieval.
  - **Client-side CDC:** Eliminates 60%+ redundant uploads.

---

## 15. Trade-Offs & Alternatives

| Choice | Alternative | Why Chosen / Trade-Off |
| :--- | :--- | :--- |
| **Content-Defined Chunking (FastCDC)** | Fixed 4 MB chunking | Immune to byte-shift invalidation on edits; slightly more client CPU for rolling hash. |
| **Pre-signed S3 Direct Upload** | Proxy bytes through API servers | Saves massive API server bandwidth/memory; API tier stays lightweight. |
| **Conflicted Copy** | Last-Writer-Wins (LWW) | Never silently destroys user data. |

---

## 16. Curveball Follow-Up Questions

<details>
<summary>1. How do you sync a 10,000-file folder rename (`mv /proj /proj_v2`) without re-uploading anything?</summary>

- **Answer:** Separate **folder/tree hierarchy** from **file content**. A folder rename is a single `UPDATE files SET parent_id=..., name='proj_v2'` (or path-prefix metadata update) in the Metadata DB—zero block uploads or downloads!
</details>

<details>
<summary>2. What if a user deletes a 10 GB file, then realizes they need it back 5 minutes later?</summary>

- **Answer:** Deletes are **soft deletes** (`is_deleted = true, deleted_at = NOW()`). The `file_versions` and S3 chunks remain intact for the 30-day trash retention window, so restore is an instant metadata flip.
</details>

<details>
<summary>3. How do you prevent a malicious client from passing `check_chunks` with someone else's `chunk_hash` to read their private file?</summary>

- **Answer:** Never trust `check_chunks` alone for cross-user dedup! Either (a) scope dedup strictly per `tenant_id`, or (b) use **Convergent Encryption + Proof-of-Ownership** (client must prove it possesses the plaintext bytes via a Merkle/random-offset challenge before the server links the chunk to their account).
</details>

<details>
<summary>4. How does selective sync (or "Files On-Demand" / placeholders) work?</summary>

- **Answer:** Clients sync **100% of the Metadata tree** (tiny—a few MBs for 100k files) and render virtual OS placeholders (`CFAPI` on Windows, `FileProvider` on macOS). Actual S3 chunks are fetched lazily on `open()/read()` and evicted locally via LRU when disk space is low.
</details>

<details>
<summary>5. How do you handle tiny files (e.g., 100,000 files of 1 KB each) in S3 without paying huge per-object PUT/GET fees?</summary>

- **Answer:** **Pack small files/chunks into 4 MB "pack blobs"** (like Git packfiles) on the client or a compaction worker, and store `(pack_blob_id, byte_offset, length)` in the metadata DB. Cuts S3 PUTs and metadata overhead by 100x+.
</details>

---

## 17. Strong vs Weak Interview Answer

| Aspect | Weak Answer | Strong Answer |
| :--- | :--- | :--- |
| **Upload & Sync** | "Upload whole file to server, save to disk, notify clients." | Client-side **FastCDC** chunking, pre-flight hash check, direct pre-signed S3 upload, atomic metadata CAS commit. |
| **Conflicts** | "Last-writer-wins overwrites the file." | Optimistic `parent_rev` check (`409 Conflict`) -> preserves **conflicted copy**. |
| **Security & Spikes** | "Dedup across all users." | Highlights cross-user dedup oracle attack (Proof-of-Ownership / tenant-scoped dedup) + jittered reconnects + CDN for viral shared links. |

---

## 18. Further Reading
- [FastCDC: A Fast and Efficient Content-Defined Chunking Approach (USENIX ATC 2016)](https://www.usenix.org/conference/atc16/technical-sessions/presentation/xia)
- [Dropbox Engineering Blog (Sync Engine & Storage)](https://dropbox.tech/)

---

**Navigation:** [Prev: Distributed Log Aggregation System](./11-distributed-log-aggregation-system.md) | [Module Index](./README.md) | [Next: Video Streaming & Transcoding Platform](./13-video-streaming-and-transcoding-platform.md)
