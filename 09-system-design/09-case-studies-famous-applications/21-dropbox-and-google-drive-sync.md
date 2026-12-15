# Dropbox & Google Drive: Cloud File Sync & Storage (Real-World Case Study)

> A cross-device cloud storage and synchronization platform that chunks, deduplicates, delta-syncs, and reliably delivers petabytes of user files while keeping metadata consistent across millions of devices.

| Metadata | Value |
| :--- | :--- |
| **Type** | Real-World Case Study |
| **Level** | Advanced |
| **Prerequisites** | [Blob Storage & Chunking](../03-building-blocks/README.md), [Consistent Hashing](../../07-cs-fundamentals/system-design-fundamentals/README.md), [Long Polling / Notifications](../03-building-blocks/README.md) |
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
- **Upload / Download / Sync:** Upload files of any size (KB to 50 GB), resume interrupted transfers, and automatically sync changes across desktop, mobile, and web clients.
- **Delta Sync & Deduplication:** Only upload/download modified chunks of a large file rather than re-transmitting the entire file on a 1 KB edit.
- **Offline & Conflict Resolution:** Allow offline edits; detect concurrent edits across devices and preserve both versions (e.g., `report (conflicted copy).docx`) without silent overwrites.
- **Sharing & Permissions:** Share files/folders via ACLs or public links (`anyone with link can view`).
- **Versioning & Trash:** Recover deleted files or restore prior file versions within a retention window (e.g., 30–180 days).

### Non-Functional Requirements
- **Durability:** 99.999999999% (11 nines) for committed file blocks.
- **Sync Latency:** Metadata notification to online devices within 1–3 seconds of commit.
- **Bandwidth Efficiency:** Minimize WAN egress/ingress via chunking, compression, and content-addressed deduplication.

---

## 2. Capacity Estimation (Worked Math)

> **Note:** The numbers below are **illustrative** sizing estimates, not official Dropbox or Google Drive internal metrics.

### Assumptions (Illustrative)
- **DAU:** 100 million daily active users.
- **Sync Activity:** Average 5 file uploads/updates per user/day = $500 \times 10^6$ file syncs/day.
- **Average File Size:** 2 MB (skewed: many 100 KB docs, occasional 1 GB videos); 4 MB max chunk size.
- **Peak Factor:** 4x average.
- **Deduplication + Delta Sync Savings:** ~60% reduction in newly stored bytes (only 40% is net-new unique chunks).

### Throughput & Storage Math
- **Upload / Sync QPS:**
  $$\text{Avg QPS} = \frac{500{,}000{,}000}{86{,}400} \approx 5{,}787 \text{ files/sec}$$
  $$\text{Peak QPS (4x)} = 5{,}787 \times 4 \approx 23{,}148 \text{ files/sec}$$
- **Raw Daily Upload Volume:**
  $$500{,}000{,}000 \times 2 \text{ MB} = 1.00 \text{ PB/day}$$
- **Net New Storage / Day (after 60% dedup/delta savings):**
  $$1.00 \text{ PB/day} \times 0.40 = 400.00 \text{ TB/day} \quad (\sim 146 \text{ PB/year})$$
- **Peak Upload Bandwidth (before dedup):**
  $$23{,}148 \text{ files/s} \times 2 \text{ MB} \times 8 \text{ bits/byte} \approx 370.4 \text{ Gbps}$$

---

## 3. API Design

### 1. Pre-Flight Check & Deduplication (`POST /v1/files/commit-intent`)
```json
{
  "parent_folder_id": "fld_99",
  "filename": "design.pdf",
  "base_rev": 14,
  "chunk_hashes": ["sha256:aaa...", "sha256:bbb...", "sha256:ccc..."]
}
```
- **Response (`200 OK`):**
  ```json
  {
    "upload_id": "upl_771",
    "missing_chunks": ["sha256:bbb..."],
    "presigned_urls": { "sha256:bbb...": "https://block-edge.example.com/put/..." }
  }
  ```
  *(Chunks `aaa` and `ccc` already exist in Block Storage—the client skips uploading them!)*

### 2. Finalize Commit (`POST /v1/files/commit`)
- Client sends `{ "upload_id": "upl_771", "base_rev": 14, "chunk_hashes": [...] }`.
- Server atomically verifies all chunks exist, increments `rev` to `15` (if `current_rev == 14`, else returns `409 Conflict`), and publishes a `file_updated` event to the Notification Service.

### 3. Delta Sync Polling / Long-Poll (`GET /v1/sync/longpoll?cursor=981234`)
- Blocks up to 60 seconds; returns immediately when any file in the user's subscribed namespaces changes, then client calls `POST /v1/sync/delta` to fetch changed metadata rows.

---

## 4. Data Model & Storage Choices

| Component | Schema / Key Structure | Engine | Why |
| :--- | :--- | :--- | :--- |
| **Metadata DB** | `files(namespace_id, file_id, parent_id, name, rev, chunk_list_json, deleted, updated_at)` | Sharded MySQL (Vitess) or Spanner, sharded by `namespace_id` (shared folder / user root) | ACID transactions for atomic folder renames, ACL checks, and optimistic concurrency (`base_rev`). |
| **Block / Chunk Store** | `chunk_hash (SHA-256) -> encrypted raw bytes` (up to 4 MB) | Custom exabyte object store (Magic Pocket style) or S3 + Erasure Coding | Immutable, content-addressed blocks allow lock-free deduplication and cheap Reed-Solomon durability. |
| **Notification / Sync Cursor** | `namespace_id -> latest_journal_seq` | In-memory Pub/Sub + Redis + Kafka journal | Decouples high-throughput long-polling from Metadata DB reads. |

---

## 5. High-Level Architecture & Request Flows

```mermaid
flowchart LR
    C[Desktop / Mobile Client] -->|1. Check Hashes & Commit| API[Metadata API]
    C -->|2. Put Missing Chunks| EDGE[Block Upload Edge]
    EDGE --> BS[(Immutable Block Store)]
    API -->|ACID Tx| META[(Sharded Metadata DB)]
    META -->|CDC / Outbox| KAFKA[Event Bus]
    KAFKA --> NOTIF[Notification / Long-Poll Tier]
    NOTIF -->|3. Wakeup Push| C2[Other Devices]
    C2 -->|4. Fetch Delta + Chunks| EDGE
```

**Legend:**
- **Control Plane (Metadata API + Metadata DB):** Handles small JSON metadata, ACLs, folder trees, and `base_rev` conflict checks.
- **Data Plane (Block Upload Edge + Block Store):** Handles heavy 4 MB binary chunks directly, never passing megabytes through the Metadata DB.
- **Notification Tier:** Maintains millions of lightweight long-poll / WebSocket connections to wake up other devices within seconds.

---

## 6. Deep Dives (Hardest Parts)

### 6.1 Content-Defined Chunking (CDC) vs. Fixed-Size Chunking
- **Fixed-Size (e.g., every 4 MB):** If a user inserts 10 bytes at the beginning of a 100 MB file, **every** 4 MB boundary shifts! All 25 chunks get new SHA-256 hashes and must be re-uploaded.
- **Content-Defined Chunking (Rabin Fingerprinting / FastCDC):** A rolling hash slides over the file and places chunk boundaries wherever `(hash & mask) == 0` (with min 1 MB, avg 4 MB, max 8 MB). Inserting 10 bytes at offset 0 only changes **Chunk 1**; Chunks 2..25 keep identical boundaries and hashes!

### 6.2 Deduplication: Global vs. Per-User / Per-Org
- **Global Dedup Security Trap (Side-Channel Attack):** If deduplication is global across all users, an attacker can upload a sensitive file (e.g., `"secret_merger.pdf"`) and check `missing_chunks`—if `missing_chunks` is empty, the attacker learns someone else on the platform already has that exact file!
- **Solution:** Encrypt chunks with a **convergent encryption** key or scope deduplication to **per-user / per-organization**, or require proof-of-ownership before skipping upload.

### 6.3 Conflict Resolution & Folder Moves
- **File Edit Conflict:** Device A and Device B both edit `notes.txt` offline at `rev = 5`. Device A commits first (`rev = 6`). Device B tries `commit(base_rev=5)` -> Server returns `409 Conflict`. Device B downloads `rev = 6`, saves its own local version as `notes (Device B's conflicted copy).txt`, and uploads it as a new file. Zero data is lost.
- **Atomic Folder Move:** Moving a folder with 100,000 files only updates **1 row** (`parent_id` of the folder) in the Metadata DB because files reference `parent_id`, not full path strings!

---

## 7. The Scaling Path (1x -> 10x -> 100x -> Multi-Region)

| Scale | Architecture Evolution |
| :--- | :--- |
| **1x (5.7K files/s, 400 TB/day)** | Sharded MySQL metadata by `namespace_id`; 4 MB chunks in erasure-coded Block Store; long-poll notification fleet. |
| **10x (57K files/s, 4 PB/day)** | Split Block Store into Hot NVMe/SSD ingest tier -> async compaction into Cold SMR/HDD Erasure-Coded volumes (e.g., Reed-Solomon 6+3); edge CDN caching for viral shared downloads. |
| **100x (570K files/s)** | Client-side batching of rapid saves (e.g., IDE saving 50 files/sec coalesced every 2 seconds); metadata read replicas; regional edge POPs terminating TLS & chunk uploads locally. |
| **Multi-Region** | Home-region metadata per `namespace_id` (GDPR/data residency); multi-region replication of immutable chunks; global Anycast upload edge with dedicated backbone to home region. |

---

## 8. Bottlenecks & Hot Spots

1. **Viral Public Share Link:** Someone posts a Dropbox/Drive link to a 500 MB dataset on Hacker News / X -> 500,000 people download it simultaneously.
   - *Mitigation:* Serve public/shared read-heavy chunks through an **Edge CDN** (CloudFront/Fastly/own POPs) with signed URLs; enforce per-link bandwidth quotas if abused.
2. **Notification Thundering Herd (10,000-Person Shared Folder):** One person drops 1,000 files into a company-wide shared folder -> 10,000 clients get notified and call `sync/delta` at the exact same second.
   - *Mitigation:* Coalesce rapid `file_updated` events per `namespace_id` over a 1–2s window; add jitter (0–5s) to client wakeups; cache `sync/delta` responses per `(namespace_id, cursor)` in Redis.
3. **Small-File Metadata Explosion:** Syncing `node_modules/` (50,000 tiny 1 KB files) hammers the Metadata DB.
   - *Mitigation:* Batch-commit API (`commit_batch` up to 500 files per transaction) and client-side ignore rules / debounce.

---

## 9. Handling Unexpected Traffic (Spikes, Storms & Degradation)

- **10x Spike (Corporate Migration / Ransomware Encrypting Files):** A user's laptop gets hit by ransomware and encrypts 100,000 files in 5 minutes, triggering 100,000 massive uploads.
  - *Mitigation:* Per-user/per-device upload rate limits + anomaly detection (flagging sudden mass-renames/high-entropy writes to protect version history from ransomware).
- **100x Spike (Notification Fleet Reconnect Storm):**
  - **Degradation Ladder:**
    1. Increase client long-poll backoff / switch from 1s push to 30–60s polling interval.
    2. Pause background thumbnail generation, OCR, and full-text indexing (prioritize core sync).
    3. Rate-limit anonymous public-link downloads while keeping authenticated enterprise sync at full speed.

---

## 10. Failure Scenarios Table

| Failure | Blast Radius | Detection | Automated Mitigation |
| :--- | :--- | :--- | :--- |
| **Block Storage Volume Disk Failure** | 1 chunk shard degraded | Scrubbing / checksum mismatch | Reed-Solomon erasure coding reconstructs missing parity from remaining disks automatically. |
| **Metadata DB Primary Crash** | Writes paused for 1 shard (~1% users) | Health check / Raft/orchestrator timeout | Automated failover to synchronous standby replica in <10s; clients retry idempotent `commit`. |
| **Notification Tier Outage** | Real-time push delayed | Long-poll error rate spike | Clients fall back to exponential-backoff periodic polling (e.g., every 60s) until push recovers. |
| **Corrupt Client Upload** | Bad chunk bytes | End-to-end SHA-256 verification | Block Edge hashes incoming stream; rejects if `computed_sha256 != declared_sha256` before writing to Block Store. |

---

## 11. Consistency & Correctness Choices

- **Strong Consistency on Metadata Commits:** `base_rev` optimistic locking in the sharded Metadata DB guarantees no two devices silently overwrite each other.
- **Read-Your-Own-Writes:** After `commit` returns `rev = 15`, the client includes `min_rev=15` if reading from a replica, or routes immediate reads to primary.
- **Orphaned Chunks Cleanup:** If a client uploads 3 chunks and crashes before calling `commit`, those chunks are unreferenced. A background **Mark-and-Sweep Garbage Collector** deletes unreferenced chunks after a 7-day grace period.

---

## 12. Security & Abuse Prevention

- **Encryption in Transit & at Rest:** TLS 1.3 in transit; per-file/per-chunk AES-256-GCM data encryption keys (DEKs) wrapped by a KMS master key (KEK).
- **Malware & Phishing:** Async hash-lookup (known malware SHA-256) and AV scanning on public-link shares; quarantine malicious public links immediately.
- **Signed Short-Lived URLs:** Block Edge URLs expire in 15 minutes and are scoped to specific `chunk_hash` + `GET/PUT` verb.

---

## 13. Observability & SLOs

- **SLIs / SLOs:**
  - Metadata Commit Availability: 99.99%.
  - Sync Propagation Latency (Commit -> Other Device Notified): p95 < 3 seconds.
  - Chunk Durability: 11 nines (verified via continuous background bit-rot scrubbing).
- **Key Metrics:** Dedup hit ratio, chunk upload failure rate, Metadata DB lock contention, orphan GC lag, and long-poll connection count.

---

## 14. Cost & Efficiency

- **Erasure Coding vs. 3x Replication:** Storing 146 PB/year with 3x replication requires **438 PB** of raw disk (200% overhead). Using Reed-Solomon `(6, 3)` erasure coding gives higher durability at only **50% overhead** (219 PB raw), saving hundreds of petabytes of hardware.
- **Cold Storage Tiering:** Chunks belonging only to old file versions or deleted trash are moved to archival cold storage (SMR HDD / Glacier-class).
- **Compression:** Compress chunks (Zstd/LZ4) before encryption if content is compressible (skip already-compressed `.jpg`, `.mp4`, `.zip`).

---

## 15. Trade-Offs & Alternatives

| Decision | Chosen | Alternative | Trade-Off |
| :--- | :--- | :--- | :--- |
| **Chunking** | Content-Defined (FastCDC / Rabin) | Fixed 4 MB chunks | CDC uses slightly more client CPU to compute rolling hashes, but saves huge bandwidth on mid-file edits. |
| **Metadata Storage** | Sharded SQL (`parent_id` adjacency) | Full-path string keys in NoSQL | `parent_id` makes folder renames $O(1)$ atomic transactions, whereas full-path keys require $O(N)$ updates. |
| **Block Durability** | Erasure Coding (cold/warm) | 3x Replication everywhere | Erasure coding saves 50%+ raw disk cost at the expense of higher network/CPU cost during disk rebuilds. |

---

## 16. Curveball Follow-Up Questions

<details>
<summary>1. How do you sync a 10 GB virtual machine image where only 50 MB changed?</summary>

- **Answer:** Content-Defined Chunking (FastCDC) splits the 10 GB file into ~2,500 chunks of ~4 MB. The client hashes each chunk locally, sends the 2,500 hashes (~80 KB) to `commit-intent`, and only uploads the ~13 changed chunks (50 MB) instead of 10 GB.

</details>

<details>
<summary>2. How do you prevent a user from exhausting storage by uploading 10,000 versions of a 1 GB file?</summary>

- **Answer:** Because chunks are content-addressed and deduplicated, only the *changed* 4 MB chunks consume extra quota; unchanged chunks are reference-counted. For billing/quota, either charge only for unique delta blocks or enforce a version retention window (e.g., 30 days) with automatic expiration.

</details>

<details>
<summary>3. What if two users in a shared folder simultaneously rename the same folder `A` -> `B` and `A` -> `C`?</summary>

- **Answer:** Both operations hit the same `namespace_id` shard in the Metadata DB. The first transaction succeeds (`rev 10 -> 11`), and the second fails optimistic concurrency (`409 Conflict`). The second client fetches the delta, sees `A` is now `B`, and either re-applies or surfaces a conflict.

</details>

<details>
<summary>4. How do you garbage-collect deleted chunks safely without race conditions against concurrent uploads?</summary>

- **Answer:** **Two-phase mark-and-sweep with a grace period:** Never delete a chunk immediately when a file is deleted. Wait until `chunk_created_at < now - 7 days` *and* `ref_count == 0` in the Metadata DB snapshot before physically reclaiming space in the Block Store.

</details>

<details>
<summary>5. How do you handle `node_modules` or build artifacts where thousands of files are created and deleted in seconds?</summary>

- **Answer:** Client-side **event debouncing** (wait 1–2 seconds for file-system quiescence before uploading) + `.dropboxignore` / default ignore patterns for `.git/index.lock`, `*.tmp`, and OS swap files.

</details>

<details>
<summary>6. Why not store file chunks directly inside the SQL Metadata DB as BLOBs?</summary>

- **Answer:** Storing megabytes of binary blobs in an OLTP database bloats buffer pools, slows down backups/replication, and makes horizontal scaling extremely expensive. Separating Metadata (KB-sized ACID rows) from immutable Block Storage (MB-sized erasure-coded blobs) lets each tier scale independently.

</details>

---

## 17. Strong vs Weak Interview Answer

| Dimension | Weak Answer | Strong Answer |
| :--- | :--- | :--- |
| **Uploads** | "Upload the whole file to S3 via an API server." | Separates Control Plane (Metadata) from Data Plane (presigned Block Edge), uses Content-Defined Chunking (CDC) + SHA-256 dedup. |
| **Conflicts** | "Last write wins." | Uses `base_rev` optimistic locking + conflicted copy preservation so user data is never silently lost. |
| **Storage Cost** | "Store 3 copies in S3." | Explains Erasure Coding (Reed-Solomon), compression before encryption, and mark-and-sweep orphan GC with grace period. |

---

## 18. DOCUMENTED / INFERRED / OUR DESIGN

### DOCUMENTED (Verified Public Sources)
- **Dropbox Magic Pocket Architecture:** James Cowling, *"Inside the Magic Pocket"* (Dropbox Tech Blog, 2016) — https://dropbox.tech/infrastructure/inside-the-magic-pocket — documents Dropbox's custom exabyte-scale immutable 4 MB block storage system using erasure coding, SMR drives, and separation of metadata from block storage.
- **Dropbox Metadata Sharding (Edgestore):** Dropbox Engineering Blog documents sharded MySQL-backed metadata storage partitioned by namespace/user.
- **Google Drive / GFS / Colossus:** Google stores Drive binary blobs on Colossus (successor to GFS, Ghemawat et al., SOSP 2003) with Reed-Solomon encoding and Spanner/F1 for strongly consistent metadata.

### INFERRED (Engineering Deductions)
- Notification services coalesce rapid file-system bursts per namespace and add jitter to prevent thundering herds when large shared folders update.
- Global cross-tenant deduplication is avoided or gated by proof-of-ownership to prevent side-channel file-existence leaks.

### OUR DESIGN (First-Principles Design in This Note)
- The illustrative capacity math (100M DAU, 5,787–23,148 files/s, 400 TB/day net storage), REST/long-poll contracts, and degradation ladder are **our first-principles design**.

---

## 19. Sources & Further Reading
- [Inside the Magic Pocket (Dropbox Tech Blog, 2016)](https://dropbox.tech/infrastructure/inside-the-magic-pocket)
- [Google File System (Ghemawat et al., SOSP 2003)](https://research.google/pubs/the-google-file-system/)
- [FastCDC: Efficient Content-Defined Chunking](https://www.usenix.org/conference/atc16/technical-sessions/presentation/xia)

---

**Navigation:** [Prev: Google Docs & Notion Collaboration](./20-google-docs-and-notion-collaboration.md) | [Module Index](./README.md) | [Next: Spotify Audio Streaming & Playlists](./22-spotify-audio-streaming-and-playlists.md)
