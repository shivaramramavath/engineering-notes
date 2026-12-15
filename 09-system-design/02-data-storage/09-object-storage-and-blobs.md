# Object Storage & Blobs

> Virtually unlimited, 11-nines durable HTTP-addressed blob storage (AWS S3, Google Cloud Storage) built on flat namespaces, prefix partitioning, multipart uploads, and automated lifecycle tiering.

| Metadata | Value |
| :--- | :--- |
| **Category** | Storage |
| **Level** | Intermediate |
| **Prerequisites** | [OLAP & Columnar Stores](./08-olap-and-columnar-stores.md) (optional), [Numbers Every Engineer Should Know](../00-foundations/04-numbers-every-engineer-should-know.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [What It Is & Why It Exists](#1-what-it-is--why-it-exists)
2. [Intuition & Mental Model](#2-intuition--mental-model)
3. [How It Works Inside](#3-how-it-works-inside)
4. [Worked Math / Estimation / Simulation](#4-worked-math--estimation--simulation)
5. [Scaling Behaviour (1x -> 10x -> 100x)](#5-scaling-behaviour-1x---10x---100x)
6. [Failure Modes & Traffic Spike Behaviour](#6-failure-modes--traffic-spike-behaviour)
7. [Trade-Offs & Alternatives](#7-trade-offs--alternatives)
8. [When to Use (and When NOT to Use)](#8-when-to-use-and-when-not-to-use)
9. [Interview Questions](#9-interview-questions)
10. [Further Reading](#10-further-reading)

---

## 1. What It Is & Why It Exists
- **Plain-English Definition:** Object storage (e.g., AWS S3, GCS, Azure Blob) stores unstructured immutable payloads (**objects/blobs**) with attached metadata under a unique string **key** inside a **bucket**, accessed over HTTP/HTTPS (`PUT`, `GET`, `DELETE`) rather than POSIX filesystem calls.
- **Why It Exists:** Traditional filesystems and block volumes hit scaling ceilings (inode limits, mount-point limits, single-rack/AZ blast radius) and cost too much for petabytes of images, videos, backups, and Parquet data lakes. Object storage decouples metadata from erasure-coded data nodes across multiple Availability Zones, providing **99.999999999% (11 nines)** durability at a fraction of block storage cost.

---

## 2. Intuition & Mental Model
Think of object storage as a **massive automated valet warehouse**:
- You don't walk down aisles or pick a shelf (no POSIX directories, no `fseek` / partial in-place byte overwrites).
- You hand the valet a sealed box (the blob) plus a claim ticket string (`photos/2026/12/cat.jpg`) and a sticky note of metadata (`Content-Type: image/jpeg`).
- The `/` characters in the key are just part of the ticket name—the warehouse uses the prefix of the ticket to route it to different sorting bays (**prefix partitioning**).

> **Core Invariant:** Objects are **immutable**. Updating 1 byte of a 5 GB object requires uploading a new 5 GB version (or using multipart upload copy-parts), never an in-place write.

---

## 3. How It Works Inside

```mermaid
flowchart LR
    C["Client"] -->|"Presigned PUT (Part 1..N)"| LB["S3 / GCS Edge Frontends"]
    LB -->|"Route by Key Prefix"| M["Metadata Index (Key -> Placement)"]
    LB -->|"Parallel Multipart Chunks"| D1["AZ-1 Erasure-Coded Shards"]
    LB -->|"Parallel Multipart Chunks"| D2["AZ-2 Erasure-Coded Shards"]
    LB -->|"Parallel Multipart Chunks"| D3["AZ-3 Erasure-Coded Shards"]
```
*Legend: Object storage separates metadata routing (prefix-partitioned) from erasure-coded payload shards replicated across >= 3 Availability Zones.*

### Key Mechanisms
1. **Prefix Partitioning & Request Scaling:**
   - S3 automatically partitions its metadata index by key prefix and scales to **3,500 PUT/COPY/POST/DELETE** and **5,500 GET/HEAD requests per second per partitioned prefix** (with no hard limit on the number of prefixes in a bucket).
   - If you get `503 SlowDown`, S3 is telling you a single hot prefix is saturating before S3 finishes auto-splitting the partition. Adding a short hash/UUID prefix (`a3f9/2026-12-15/...`) spreads load immediately.
2. **Multipart Upload (MPU):**
   - For objects `> 100 MB` (mandatory `> 5 GB`, max `5 TB` on S3), clients split the file into parts (`5 MB` to `5 GB` each), upload parts in parallel over multiple TCP connections, and issue a final `CompleteMultipartUpload`.
   - Failed parts can be retried independently without restarting the whole upload.
   - **Gotcha:** Incomplete multipart uploads still consume storage and cost money until aborted via a lifecycle rule (`AbortIncompleteMultipartUpload`).
3. **Presigned URLs (Direct-to-Object-Store):**
   - Instead of proxying 50 MB images or 2 GB videos through your API servers (which exhausts backend bandwidth and memory), your API generates a short-lived cryptographic **presigned URL** (`?X-Amz-Signature=...`). The client uploads/downloads directly to/from S3/GCS.
4. **Strong Read-After-Write Consistency & Conditional Writes:**
   - Modern S3 (since Dec 2020) and GCS provide **strong read-after-write consistency** for all `PUT`, `DELETE`, and `LIST` operations.
   - S3 also supports conditional writes (`If-None-Match: *` or `If-Match: <etag>`), enabling lightweight distributed locking and zero-overwrite guarantees.
5. **Lifecycle Tiering:**
   - Automated rules transition objects by age/access pattern: `Standard` $\rightarrow$ `Standard-IA` (Infrequent Access) $\rightarrow$ `Glacier Instant Retrieval` $\rightarrow$ `Glacier Deep Archive` (hours to restore, ~20x cheaper).

---

## 4. Worked Math / Estimation / Simulation

### Example 1: Multipart Upload Time & Part Sizing
Assumptions:
- File size: `50 GiB` (`51,200 MiB`).
- Part size: `64 MiB`.
- Effective client upload bandwidth (across 16 parallel connections): `1,000 MiB/s` (`~8 Gbps`).

Calculation:
- Number of parts: `51,200 MiB / 64 MiB = 800 parts` (well under S3's 10,000-part limit).
- Total upload time: `51,200 MiB / 1,000 MiB/s = 51.20 s`.
- If a single TCP stream (`~100 MiB/s`) dropped at 90%, a non-multipart upload would waste `460 s`; multipart retries only 1 part (`64 MiB` $\rightarrow$ `< 1 s`).

### Example 2: Prefix Partitioning for Viral Spikes
- Single S3 prefix limit: `3,500 PUT/s`, `5,500 GET/s`.
- **10x spike (`35,000 PUT/s`):** Requires at least `35,000 / 3,500 = 10` distinct prefixes (e.g., 16 hex prefixes `0/`–`f/`).
- **100x spike (`350,000 PUT/s`):** Requires at least `350,000 / 3,500 = 100` distinct prefixes (e.g., 256 hex prefixes `00/`–`ff/`).

### Example 3: Lifecycle Tiering Cost for 1 PB (Illustrative Cloud Pricing)
Using illustrative rates (`$23/TB-mo` Standard, `$12.50/TB-mo` Standard-IA, `$0.99/TB-mo` Deep Archive):
- **All Standard (1,000 TB):** `1,000 * $23 = $23,000/month`.
- **Tiered (20% Hot Standard, 30% IA, 50% Deep Archive):**
  `1,000 * (0.20 * $23 + 0.30 * $12.50 + 0.50 * $0.99) = $8,845/month` (**61.5% savings**).

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)
- **1x (Normal):** Requests hit a few date-based prefixes; presigned URLs offload media traffic from app servers; CDN absorbs hot reads.
- **10x (Flash Crowd / Batch Pipeline):**
  - Sequential date prefixes (`logs/2026-12-15/...`) trigger `503 SlowDown` until S3 splits the partition; jittered exponential backoff + hash-prefixed keys prevent stalls.
  - Direct-to-S3 presigned GETs without a CDN spike egress bills and hit per-prefix `5,500 GET/s` limits.
- **100x (Viral Video / Global Event):**
  - Object storage alone cannot absorb 500k+ GET/s on a single viral object key without throttling or massive egress cost.
  - **Adaptation:** Put a **CDN** (CloudFront/Cloudflare) in front of the bucket so 99%+ of reads never hit S3; use **request coalescing** at CDN edge; shard write prefixes across `256+` hash buckets; use **S3 Transfer Acceleration** or multi-region replication for global uploads.

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **`503 SlowDown` on hot prefix** | Upload/read latency spikes; retries amplify load | `> 3,500 PUT/s` or `> 5,500 GET/s` hitting one lexicographical prefix | Add random/hash prefix (`ab/2026/...`), use exponential backoff with jitter |
| **App server OOM / NIC saturation** | API gateways crash during media upload spike | Backend proxies multipart bodies instead of issuing presigned URLs | Issue short-lived **presigned URLs**; client uploads directly to S3/GCS |
| **Viral single-key read storm** | High egress bill + `503 SlowDown` on one object | Millions of clients fetching the same uncached S3 URL | Serve behind a **CDN** with long `Cache-Control` + versioned/content-hashed keys |
| **Orphaned multipart uploads** | Storage bill grows silently despite few visible objects | Aborted client uploads leave uncommitted parts in S3 | Configure bucket lifecycle rule: `AbortIncompleteMultipartUpload` after 1–7 days |
| **Small-object tax** | Unexpectedly high PUT/LIST costs and slow scans | Writing millions of 1 KB objects (`$0.005/1000 PUTs` + IA min-size 128 KB billing) | Batch/compact small blobs into tar/Parquet bundles before writing |

---

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **Object Storage (S3 / GCS)** | 11-nines durability, infinite scale, cheap tiering, HTTP-native | `20–100 ms` TTFB; no in-place byte append; no POSIX locks | Media, backups, static assets, data lakes (Parquet/Iceberg) |
| **Block Storage (EBS / NVMe)** | Sub-millisecond latency, random R/W, POSIX filesystem | Single-AZ/node attached, expensive per GB, fixed capacity | Databases (PostgreSQL, Kafka, ClickHouse local cache) |
| **Distributed File Storage (EFS / NFS)** | Shared POSIX mounts across many nodes | Higher latency than EBS; metadata/IOPS limits under small-file storms | Legacy shared-filesystem apps, CMS, ML training checkpoints |

---

## 8. When to Use (and When NOT to Use)
- **Use when:**
  - Storing blobs (`> 100 KB` ideally), user-generated media, backups, ML datasets, or Parquet data lakes.
  - You want serverless, virtually infinite capacity with 11-nines durability.
- **Do NOT use when:**
  - You need `< 1 ms` random read/write latency or in-place byte-range mutations (use Block/NVMe).
  - You need POSIX file locking or millions of tiny `< 1 KB` mutable state files.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why should clients upload large media files via presigned URLs instead of through your API servers?</summary>

- **Concise Answer:** Proxying uploads through API servers wastes server CPU, memory, and network bandwidth, and ties up worker threads/connections for seconds or minutes—causing your API tier to collapse under 10x–100x upload spikes.
- **Go Deeper:** With presigned URLs, your API only does a fast `1 ms` cryptographic HMAC signature, and the client streams gigabytes directly to S3's massively scaled edge.
- **Common Trap:** Forgetting to enforce `Content-Length` bounds and `Content-Type` conditions in the presigned policy, allowing attackers to upload 5 TB files or malicious HTML.
</details>

<details>
<summary>2. [Intermediate] How do S3 prefix limits work, and why do sequential timestamps cause throttling?</summary>

- **Concise Answer:** S3 scales to `3,500 PUT/s` and `5,500 GET/s` per partitioned prefix. Sequential keys like `2026-12-15-0001` all land on the same tail partition, saturating it faster than S3 can split it.
- **Go Deeper:** Prefixing keys with a 2–4 character hash (e.g., `7b/2026-12-15/...`) distributes load evenly across 256+ partitions from second zero. Note that S3 also has automatic partitioning, so steady ramps survive, whereas sudden 100x spikes still hit `503 SlowDown` without hash prefixes.
- **Common Trap:** Assuming S3 has a hard bucket-wide limit of 3,500 PUT/s—the limit is **per prefix**, not per bucket.
</details>

<details>
<summary>3. [Intermediate] Why is storing millions of 1 KB files in S3 an anti-pattern?</summary>

- **Concise Answer:** Per-request API costs (`PUT`/`LIST`) dominate storage costs, `LIST` pagination becomes slow, and lifecycle tiers like `Standard-IA` bill a **128 KB minimum object size**—meaning a 1 KB object is billed as 128 KB!
- **Go Deeper:** Bundle small records into larger Parquet/Avro/tar archives (64–256 MB) before uploading, or store small metadata in DynamoDB/PostgreSQL.
- **Common Trap:** Ignoring minimum object size and minimum storage duration charges (e.g., 30–180 days) when enabling lifecycle tiering.
</details>

<details>
<summary>4. [Advanced] How can you safely implement optimistic locking or leader election using only S3?</summary>

- **Concise Answer:** Use S3's **strong read-after-write consistency** combined with **conditional writes** (`If-None-Match: *` for create-if-not-exists, or `If-Match: <ETag>` for compare-and-swap).
- **Go Deeper:** This is how modern lakehouse formats (like Apache Iceberg / Delta Lake) can commit metadata pointers directly on S3 without an external lock service.
- **Common Trap:** Assuming S3 is still eventually consistent (a pre-2020 fact) or using `PUT` without `If-Match`, which silently overwrites concurrent writers.
</details>

<details>
<summary>5. [Advanced] Your video platform experiences a 100x viral read spike on a newly uploaded 2 GB MP4 in S3. What breaks first and how do you fix it?</summary>

- **Concise Answer:** Direct S3 `GET`s hit the `5,500 GET/s` single-prefix limit (`503 SlowDown`) and incur massive internet egress costs. Fix it by serving through a **CDN** with **HLS/DASH chunked segments** (2–6 s per chunk) and **request coalescing** at the edge.
- **Go Deeper:** Chunking into HLS/DASH also enables adaptive bitrate (ABR) streaming and byte-range caching at CDN edge PoPs so S3 sees only ~1 fetch per edge PoP instead of millions of client connections.
- **Common Trap:** Leaving the bucket public without a CDN or Origin Access Control (OAC), letting scrapers bypass the CDN and hit S3 directly.
</details>

---

## 10. Further Reading
- [AWS S3 Performance Guidelines](https://docs.aws.amazon.com/AmazonS3/latest/userguide/optimizing-performance.html)
- [AWS S3 Strong Consistency](https://aws.amazon.com/s3/consistency/)
- [Google Cloud Storage Architecture](https://cloud.google.com/storage/docs/architecture)

---

**Navigation:** [Prev: OLAP & Columnar Stores](./08-olap-and-columnar-stores.md) | [Module Index](./README.md) | [Next: File & Block Storage](./10-file-and-block-storage.md)
