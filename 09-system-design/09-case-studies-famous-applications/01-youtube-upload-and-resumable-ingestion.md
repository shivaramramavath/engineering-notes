# YouTube: Upload & Resumable Ingestion (`01`)

> **Case Study Part 1 (`01` of `11`)** — Designing a fault-tolerant, globally distributed video ingestion pipeline supporting **chunked resumable uploads (`HTTP 308`)**, stateless edge termination, object storage staging, and **exact/perceptual deduplication**.

| Metadata | Value |
| :--- | :--- |
| **Type** | Real-World Case Study (Part `01`: Ingestion) |
| **Level** | Advanced |
| **Prerequisites** | [00 Requirements & Estimation](./00-youtube-requirements-and-estimation.md), [Idempotency & Retries](../../06-project-patterns/README.md) |
| **Time to Read** | 25–35 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [Source Discipline: DOCUMENTED vs INFERRED vs OUR DESIGN](#1-source-discipline-documented-vs-inferred-vs-our-design)
2. [Why Naive Single-Request Uploads Fail at Scale](#2-why-naive-single-request-uploads-fail-at-scale)
3. [The Resumable Upload Protocol (DOCUMENTED)](#3-the-resumable-upload-protocol-documented)
4. [Ingestion Architecture & Request Flow (OUR DESIGN)](#4-ingestion-architecture--request-flow-our-design)
5. [Deduplication: Exact Hash vs Perceptual Fingerprinting](#5-deduplication-exact-hash-vs-perceptual-fingerprinting)
6. [Scaling (1x -> 10x -> 100x) & Unexpected Traffic](#6-scaling-1x---10x---100x--unexpected-traffic)
7. [Curveball Follow-Up Questions](#7-curveball-follow-up-questions)
8. [Sources & Further Reading](#8-sources--further-reading)

---

## 1. Source Discipline: DOCUMENTED vs INFERRED vs OUR DESIGN

| Category | What Is Covered in This Note |
| :--- | :--- |
| **DOCUMENTED** | **YouTube Data API v3 Resumable Upload Protocol** (`https://developers.google.com/youtube/v3/guides/using_resumable_upload_protocol`): `POST` with `uploadType=resumable` returning a `Location` session URI; chunked `PUT`s in multiples of `256 KB` (`262,144` bytes); `308 Resume Incomplete` with `Range` header; status probe via `Content-Range: bytes */TOTAL`; exponential backoff on `5xx`/`429`. |
| **INFERRED** | Upload edge servers are stateless proxies that terminate TLS close to the user (Anycast PoPs), store session offsets in a distributed metadata store, and stream chunks directly into Google's distributed object/blob storage (Colossus/GCS-equivalent) without buffering entire multi-GB files on local VM disks. |
| **OUR DESIGN** | Chunk-size trade-offs (`8 MB` illustrative), Little's Law concurrency sizing (`6,000` avg / `60,000` at 10x), two-stage deduplication (SHA-256 + perceptual video hash), and overload shedding strategies. |

---

## 2. Why Naive Single-Request Uploads Fail at Scale

1. **Long-Lived Connections Break:** A `5 GB` 4K video over a `10 Mbps` residential uplink takes `~67 minutes`. Mobile handoffs (Wi-Fi -> 5G -> tunnel), NAT timeouts, or load balancer deployments will drop TCP connections mid-transfer.
2. **Wasted Bandwidth on Retry:** Without byte-range checkpoints, a failure at `99%` forces the client to re-upload `4.95 GB`, doubling ingress bandwidth and frustrating creators.
3. **Gateway Memory/Disk Exhaustion:** Buffering `6,000` concurrent `500 MB–5 GB` uploads on upload server local disks requires terabytes of ephemeral NVMe and pins sessions to specific hosts (breaking zero-downtime deploys).

---

## 3. The Resumable Upload Protocol (**DOCUMENTED**)

Per the official YouTube Data API v3 specification:

1. **Initiate Session (`POST`):**
   - Client sends `POST /upload/youtube/v3/videos?uploadType=resumable&part=snippet,status` with OAuth 2.0 Bearer token, `X-Upload-Content-Type`, `X-Upload-Content-Length`, and JSON metadata.
   - Server creates a durable upload session and returns `200 OK` / `201 Created` with `Location: <unique_session_uri>`.
2. **Chunked Transfer (`PUT`):**
   - Client splits the file into chunks whose byte size is a **multiple of `256 KB` (`262,144 bytes`)** (except the final chunk).
   - Each `PUT` to the `Location` URI includes `Content-Length` and `Content-Range: bytes <start>-<end>/<total>`.
3. **Checkpoint & Resume (`308 Resume Incomplete`):**
   - For intermediate chunks, the server responds with **`308 Resume Incomplete`** and a `Range: bytes=0-<last_received>` header confirming durable persistence.
   - If the connection drops, the client probes progress by sending an empty `PUT` with `Content-Range: bytes */<total>`. The server replies `308` with the last committed byte offset, and the client resumes from `<last_received + 1>`.
4. **Completion (`200 OK` / `201 Created`):**
   - Once the final byte arrives and checksums match, the server finalizes the object, creates the `videoId` record, and returns the video resource JSON.

---

## 4. Ingestion Architecture & Request Flow (**OUR DESIGN**)

```mermaid
flowchart TD
    C["Creator Client"] -->|"1. POST initiate"| Edge["Anycast Upload Edge"]
    Edge -->|"2. Create session"| Sess["Session Store (Spanner/Redis)"]
    Edge -->|"3. Return Location URI"| C
    C -->|"4. PUT 8MB Chunk (Content-Range)"| Edge
    Edge -->|"5. Check offset & lock"| Sess
    Edge -->|"6. Append / Multipart Put"| Obj["Object Storage (GCS / Colossus)"]
    Edge -->|"7. 308 Resume Incomplete"| C
    Edge -->|"8. Finalize & Verify Hash"| Obj
    Edge -->|"9. Emit VideoUploaded Event"| Bus["Event Bus (Pub/Sub / Kafka)"]
```

**Legend:**
- **Control Plane (`Sess`):** Tracks `upload_id`, `expected_total_bytes`, `committed_offset`, `chunk_etags`, and `idempotency_key` with short TTL (`7 days` for abandoned uploads).
- **Data Plane (`Obj`):** Receives raw byte ranges directly via streaming append or S3/GCS-style multipart upload (`Compose` / `CompleteMultipartUpload`), avoiding local disk buffering on `Edge`.

### Worked Concurrency & Chunk Math (Verified via `youtube_part1_sim.py`)
- **Upload Rate:** `50 videos/sec` avg (`150/sec` peak 3x, `500/sec` at 10x).
- **Concurrent Uploaders (Little's Law, $L = \lambda \cdot W$):** Assuming average upload duration $W = 120\text{ s}$ (`500 MB` @ `~33 Mbps`):
  - Baseline: $50 \times 120 = 6{,}000$ concurrent active upload sessions.
  - **10x Spike:** $500 \times 120 = 60{,}000$ concurrent active upload sessions.
- **Chunk QPS (`8 MB` chunks = `32 x 256 KB`):**
  - Chunks per `500 MB` video $= \lceil 500 / 8 \rceil = 63\text{ chunks}$.
  - Chunk `PUT` QPS $= 50 \times 63 = 3{,}150\text{ QPS}$ avg (`31,500 QPS` at 10x).
  - *Why `8 MB` instead of `256 KB`?* Using `256 KB` chunks would multiply HTTP request overhead by `32x` (`100,800 QPS` avg), burning TLS/auth CPU. Adaptive clients use `8–32 MB` on fiber/Wi-Fi and drop to `512 KB–2 MB` on flaky cellular links.

---

## 5. Deduplication: Exact Hash vs Perceptual Fingerprinting

Storing and transcoding duplicate uploads wastes exabytes and massive VCU compute:

| Dedup Layer | How It Works | Catches | Limitation |
| :--- | :--- | :--- | :--- |
| **1. Exact Cryptographic Hash (SHA-256)** | Client/Edge computes rolling SHA-256 over raw bytes; checked against a Bloom filter + KV index before finalizing storage. | Exact re-uploads (e.g., creator retries with a new `upload_id`, viral meme re-uploads). | Fails if a single metadata byte or re-encode changes. |
| **2. Perceptual Video/Audio Hash** | Lightweight preflight extracts keyframes and audio fingerprints (e.g., pHash / Chromaprint) before full ABR transcode. | Re-encoded, cropped, or container-converted duplicates; feeds Content ID. | Compute-heavier; runs async post-upload, before `4K/AV1` transcode. |

*Note on Privacy & Ownership:* Even when raw bytes deduplicate in object storage (content-addressable blob with reference counting), each `videoId` maintains **independent metadata, ACLs, and view counters** so deleting one user's upload only decrements the blob refcount.

---

## 6. Scaling (1x -> 10x -> 100x) & Unexpected Traffic

- **1x -> 10x:** Move from single-region upload servers to Anycast-routed Edge PoPs that terminate TLS locally and stream chunks over Google's private backbone (B4/Jupiter) to regional object storage.
- **10x -> 100x:** Shard the Upload Session Store by `upload_id` (consistent hashing / Spanner); decouple upload completion from transcoding via durable partitioned queues so transcode backlogs never back-pressure upload HTTP connections.
- **Unexpected Traffic Behaviors:**
  1. **Mobile Event Upload Storm (10x–100x):** During a major concert or breaking news event, thousands of users in one cell/metro upload simultaneously. Edge gateways enforce **token-bucket rate limits per user/IP** and return `429` / `503` with `Retry-After` + jitter when regional ingress links saturate.
  2. **Retry Storm on Edge PoP Failure:** If an Edge PoP restarts, `6,000–60,000` active clients lose TCP connections. Because the protocol is **stateless at the edge** (offset lives in `Sess`), clients reconnect to a healthy PoP via Anycast, issue `bytes */TOTAL` with **jittered exponential backoff**, and resume seamlessly without restarting from byte `0`.
  3. **Slowloris / Stalled Uploaders:** A malicious or dead mobile client holds an open HTTP `PUT` sending `1 byte/sec`. Edge proxies enforce strict **per-chunk read timeouts** (e.g., `30 s` idle timeout) and minimum throughput floors, tearing down stalled sockets while preserving the `308` session checkpoint.

---

## 7. Curveball Follow-Up Questions

<details>
<summary>1. What if a client retries the exact same chunk PUT twice because the 308 response was lost on the network?</summary>

Chunk `PUT`s carry an explicit `Content-Range: bytes start-end/total`. The edge checks `committed_offset` in the session store: if `end <= committed_offset`, the chunk was already durably persisted, so the server **idempotently** returns `308` with the current `Range` without duplicating bytes in object storage. If `start > committed_offset` (out-of-order chunk), the server rejects with `409 Conflict` / `400` or buffers only if parallel multipart upload is enabled.
</details>

<details>
<summary>2. How can we allow a creator to start watching/sharing a video link *before* the upload even finishes?</summary>

Because the `POST` initiation step already mints the `videoId` and reserves the metadata row (in `uploading` state), the creator immediately gets the shareable URL (`youtube.com/watch?v=<videoId>`). Furthermore, if the client uploads a **streamable container** (e.g., fragmented MP4 or `moov`-atom-at-front MP4), the ingestion tier can stream early `5s` GOP segments into the transcoding pipeline *while later chunks are still uploading* (pipelined ingestion).
</details>

<details>
<summary>3. Why not let clients upload directly to GCS/S3 via pre-signed URLs instead of routing through an Upload Edge?</summary>

Direct pre-signed URLs work well at `1x–10x`, but at YouTube scale an Upload Edge provides: (1) **Anycast TCP/QUIC termination** close to the user (faster congestion window ramp-up), (2) centralized **OAuth/quota/abuse enforcement**, (3) **streaming hash computation** and header preflight validation before bytes hit core storage, and (4) seamless migration of underlying storage backends without changing client protocols.
</details>

<details>
<summary>4. How do you clean up abandoned partial uploads so they don't leak petabytes of raw storage?</summary>

Every upload session has a **7-day TTL** (documented standard for resumable upload URIs). Object storage lifecycle rules automatically garbage-collect uncommitted multipart parts or staging blobs older than `7 days` when the session record expires.
</details>

<details>
<summary>5. What happens if a creator uploads a maliciously crafted 10 KB file claiming Content-Length: 100 GB?</summary>

The edge tracks `bytes_received_so_far` against `X-Upload-Content-Length` and enforces per-chunk size caps (e.g., max `64 MB` per `PUT`) plus account-tier max file size limits (e.g., `256 GB` / `12 hours` for verified accounts). Storage quota is only allocated as chunks actually arrive, not pre-allocated from the untrusted header.
</details>

---

## 8. Sources & Further Reading
- **YouTube Data API v3 — Resumable Upload Protocol:** [https://developers.google.com/youtube/v3/guides/using_resumable_upload_protocol](https://developers.google.com/youtube/v3/guides/using_resumable_upload_protocol)
- **Google SRE Book — Handling Overload (Ch. 21):** [https://sre.google/sre-book/handling-overload/](https://sre.google/sre-book/handling-overload/)
- **System Design Patterns — Idempotency & Retries:** [../../06-project-patterns/README.md](../../06-project-patterns/README.md)

---

**Navigation:** [Prev: 00 Requirements & Estimation](./00-youtube-requirements-and-estimation.md) | [Module Index](./README.md) | [Next: 02 Transcoding Pipeline](./02-youtube-transcoding-pipeline.md)
