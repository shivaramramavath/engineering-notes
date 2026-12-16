# S3 & MinIO Object Storage (Component Deep Dive)

> Durable, infinitely scalable blob storage accessed over HTTP REST APIs, separating metadata lookup from erasure-coded data chunks—delivering 99.999999999% (11 nines) durability at low $/TB while trading away POSIX filesystem semantics and sub-millisecond random writes.

| Metadata | Value |
| :--- | :--- |
| **Category** | Storage (Object / Blob) |
| **Level** | Intermediate |
| **Prerequisites** | [Data Storage](../02-data-storage/README.md), [Networking & Edge](../01-networking-and-edge/README.md) |
| **Time to Read** | 25–35 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [What It Is & The Problem It Solves](#1-what-it-is--the-problem-it-solves)
2. [How It Works Inside](#2-how-it-works-inside)
3. [Key Configuration & Design Decisions](#3-key-configuration--design-decisions)
4. [Scaling Behaviour (Where It Scales & Where It Stops)](#4-scaling-behaviour-where-it-scales--where-it-stops)
5. [Failure Modes & How to Survive Them](#5-failure-modes--how-to-survive-them)
6. [Behaviour Under Traffic Spikes](#6-behaviour-under-traffic-spikes)
7. [Trade-Offs & Alternatives](#7-trade-offs--alternatives)
8. [When to Use (and When NOT to Use)](#8-when-to-use-and-when-not-to-use)
9. [Typical Technologies, Monitoring Signals & Cost Notes](#9-typical-technologies-monitoring-signals--cost-notes)
10. [Interview Questions](#10-interview-questions)
11. [Further Reading](#11-further-reading)

---

## 1. What It Is & The Problem It Solves

Traditional POSIX filesystems (NFS, ext4) hit severe bottlenecks at petabyte/exabyte scale: hierarchical directory locking (`inode` contention), fixed volume sizes, and expensive 3x replication.

**Object Storage** (Amazon S3 in the cloud; **MinIO** for self-hosted/on-prem S3-compatible clusters) replaces directories and inodes with a **flat `(bucket, key) -> immutable blob + metadata` namespace** over HTTP/REST:
- **Horizontal metadata scaling:** Key prefixes are partitioned across distributed metadata stores rather than a single filesystem tree.
- **Space-efficient durability:** **Reed-Solomon Erasure Coding** achieves higher durability than 3x replication at ~1.3x–1.5x storage overhead.
- **Stateless HTTP access:** Presigned URLs let clients upload/download directly to/from object storage without proxying bytes through application servers.

---

## 2. How It Works Inside

```mermaid
flowchart LR
    Client["Client (HTTP PUT/GET)"] --> LB["API Gateway / Load Balancer"]
    LB --> Meta["Metadata Index (Key -> Object Map)"]
    LB --> EC["Erasure Coding Engine (e.g., 12 Data + 4 Parity)"]
    EC --> D1["AZ1 / Drive Set A (Shards 1..6)"]
    EC --> D2["AZ2 / Drive Set B (Shards 7..12)"]
    EC --> D3["AZ3 / Drive Set C (Parity 1..4)"]
```

**Legend:**
- **Immutable Objects:** Objects are never modified in place; overwriting a key writes a new version and atomically swaps the metadata pointer. (Since Dec 2020, Amazon S3 provides **strong read-after-write consistency** for all PUTs and DELETEs.)
- **Multipart Upload (MPU):** Large objects (>100 MB) are split into parts (5 MB–5 GB each), uploaded in parallel, and committed via a metadata-only `CompleteMultipartUpload` manifest.
- **Erasure Coding (EC):** Splits each object into $k$ data shards and $m$ parity shards. Any $k$ of $k+m$ shards reconstruct the original object.

### MinIO vs S3 Internals
- **MinIO** groups drives into **Erasure Sets** (e.g., 4–16 drives per set) and writes inline Reed-Solomon parity + `xl.meta` directly per object, avoiding a separate central metadata database (eliminating metadata SPOFs).
- **Amazon S3** uses a massive distributed key-index tier (partitioned by key prefix) decoupled from storage nodes across >= 3 Availability Zones.

---

## 3. Key Configuration & Design Decisions

| Decision | Guidance | Impact |
| :--- | :--- | :--- |
| **Erasure Set Parity** | MinIO default `EC:4` on 16-drive set (12 data + 4 parity) | 75% usable capacity; survives 4 simultaneous drive failures |
| **Multipart Part Size** | 16–64 MiB for multi-GB files; max 10,000 parts/object | Enables parallel TCP streams and fast retry of failed chunks |
| **Storage Classes & Lifecycle** | Hot (`Standard`) -> `Infrequent Access` -> `Glacier` via lifecycle rules | Cuts cold storage cost by 70–85%; adds retrieval latency/fees |
| **Pre-Signed URLs** | Generate short-lived (e.g., 5–15 min) signed URLs on app server | Offloads 100% of data-plane bandwidth from backend APIs |
| **Bucket Versioning & Object Lock** | Enable for critical backups / WORM compliance | Protects against accidental `DELETE` or ransomware |

### Worked Sizing Math
1. **MinIO Erasure Coding Capacity:**
   - 16 drives × 16 TB each = 256 TB raw. With `EC:4` ($12$ data + $4$ parity):
   - Usable capacity = $256\text{ TB} \times (12 / 16) = \mathbf{192\text{ TB}}$ (**75.0% usable**), tolerating up to **4 drive failures** per set.
2. **Multipart Upload Sizing:**
   - Uploading a **100 GiB** checkpoint using **64 MiB** parts:
   - $\lceil (100 \times 1024) / 64 \rceil = \mathbf{1{,}600\text{ parts}}$ (well under the 10,000-part limit).
   - Over a **10 Gbps** link ($1.25\text{ GB/s}$ theoretical): $100\text{ GiB} / 1.16\text{ GiB/s} \approx \mathbf{86\text{ s}}$ (or **80 s** for 100 GB decimal).

---

## 4. Scaling Behaviour (Where It Scales & Where It Stops)

- **Throughput & capacity scale nearly infinitely:** Adding S3 partitions or MinIO server pools scales aggregate TB/s bandwidth linearly.
- **S3 per-prefix rate limits:** Amazon S3 supports **3,500 PUT/COPY/POST/DELETE** and **5,500 GET/HEAD requests/sec per partitioned prefix**.
- **Where it stops:**
  - **Small-object metadata overhead:** Storing billions of 1 KB objects wastes IOPS on metadata/headers and increases `LIST` latency; bundle small files into Parquet/TAR/Iceberg files.
  - **First-byte latency (TTFB):** 10–50 ms typical; unsuitable as a low-latency OLTP block device or random-read database page store without local NVMe caching.
  - **MinIO drive-set expansion:** You cannot add a single drive to an existing Erasure Set; you scale out by adding a new Server Pool (new erasure sets).

---

## 5. Failure Modes & How to Survive Them

| Failure Mode | Root Cause | Mitigation |
| :--- | :--- | :--- |
| **`503 SlowDown` (Prefix Throttling)** | Hot key prefix exceeds 3,500 PUT/s or 5,500 GET/s on S3 | Shard keys with random/hash prefixes (`<hash>/2026-12-15/...`) or place **CloudFront/CDN** in front of GETs |
| **Incomplete Multipart Orphans** | Crashed clients leave un-committed MPU parts billed forever | Configure **Lifecycle Rule** to `AbortIncompleteMultipartUpload` after 1–7 days |
| **Drive Rebuild Storm (MinIO)** | Multiple drives fail; healing saturates remaining disk/network I/O | Use `EC:4`; throttle healing bandwidth; monitor SMART health proactively |
| **Data-Plane Proxy Bottleneck** | App servers proxy file uploads/downloads instead of presigned URLs | Always issue **Presigned PUT/GET URLs** or use S3 Transfer Acceleration |

---

## 6. Behaviour Under Traffic Spikes

- **10x Spike (e.g., viral media download or batch ML training start):**
  - **Reads:** If served directly from S3 without a CDN, 10x GETs on a single hot object/prefix can trigger `503 SlowDown` while S3 auto-partitions the prefix (which takes minutes). A CDN (CloudFront/Cloudflare) absorbs 95–99% of read spikes at the edge.
  - **Writes:** 10x PUTs distributed across randomized prefixes scale seamlessly on S3; on self-hosted MinIO, 10x writes saturate NICs or NVMe write bandwidth first, increasing tail latency.
- **100x Spike (Flash Crowd / Retry Storm):**
  - If clients retry `503 SlowDown` aggressively without **exponential backoff + jitter**, they create a retry storm against the S3/MinIO metadata tier.
  - **Surviving 100x:**
    1. **CDN Shielding:** Cache immutable content-addressed objects (`Cache-Control: max-age=31536000, immutable`).
    2. **Prefix Sharding:** Distribute writes across hundreds of hash prefixes from day one.
    3. **SDK Backoff & Circuit Breakers:** Use adaptive retry modes and shed non-critical batch jobs (e.g., analytics compaction) when user-facing `503` rates rise.

---

## 7. Trade-Offs & Alternatives

| System | Strengths | Weaknesses vs S3/MinIO |
| :--- | :--- | :--- |
| **Amazon S3** | Zero ops, exabyte scale, 11-nines durability, lifecycle tiers | Egress fees ($0.05–$0.09/GB), per-request API costs, cloud lock-in |
| **MinIO** | S3-compatible, self-hosted, blazing NVMe throughput, zero egress fees | You manage hardware, drive replacements, upgrades, and cross-DC replication |
| **Ceph RGW** | Unified block (RBD) + file (CephFS) + object (S3) | Complex operations (OSDs, MONs, PG tuning) |
| **EFS / NFS** | POSIX locking, random byte-range writes, directory renames | High cost/GB, metadata bottlenecks at millions of files |

---

## 8. When to Use (and When NOT to Use)

**Use S3 / MinIO when:**
- Storing unstructured blobs (images, videos, backups, ML checkpoints, data lake Parquet/Iceberg tables).
- Decoupling compute from storage in stateless microservices or analytics engines (Spark, Trino, ClickHouse).

**Do NOT use S3 / MinIO when:**
- You need sub-millisecond random byte-range writes or POSIX file locking (use EBS/NVMe or EFS).
- You are storing millions of tiny `< 4 KB` mutable records with frequent updates (use DynamoDB/Postgres).

---

## 9. Typical Technologies, Monitoring Signals & Cost Notes

- **Ecosystem:** Amazon S3, MinIO, Cloudflare R2 (zero egress), GCS, Apache Iceberg / Delta Lake (ACID table formats on top of S3).
- **Key Metrics:**
  - `5xxErrors` / `503 SlowDown` rate (prefix hotspotting)
  - `FirstByteLatency` and `TotalRequestLatency` (p99)
  - MinIO: `minio_cluster_drive_offline_total`, `minio_heal_objects_total`, NIC saturation
- **Cost Notes:** S3 Standard (~$23/TB/mo) is cheap for storage, but **egress** ($90/TB) and **PUT/LIST API calls** ($0.005/1k PUTs) dominate bills if you write millions of tiny files instead of batching.

---

## 10. Interview Questions

<details>
<summary>1. Why shouldn't your API server stream file uploads/downloads through itself to S3?</summary>

Proxying bytes through application servers wastes CPU, memory, and NIC bandwidth, and ties up worker threads for slow mobile clients—making the API tier collapse under a 10x upload spike. Instead, the API server authenticates the request and returns a short-lived **Presigned URL**, letting the client transfer bytes directly to/from S3/MinIO.
</details>

<details>
<summary>2. How do you avoid S3 503 SlowDown errors during a massive parallel Spark/Flink job or traffic spike?</summary>

S3 limits each partitioned prefix to 3,500 PUT/s and 5,500 GET/s. Avoid sequential/date-first keys (`2026-12-15/file1`) that funnel all writes to one partition; instead, prepend a 4-char hash (`a3f9/2026-12-15/file1`) to spread load across partitions, and front hot reads with a CDN.
</details>

<details>
<summary>3. Why does S3/MinIO use Erasure Coding instead of 3x replication?</summary>

3x replication requires 200% storage overhead (300% total) to survive 2 failures. Reed-Solomon Erasure Coding (e.g., 12 data + 4 parity) requires only **33% overhead** (75% usable) while surviving **4 simultaneous failures**—saving petabytes of hardware cost.
</details>

<details>
<summary>4. What happens if you store 1 billion 500-byte JSON files in S3 instead of batching them?</summary>

1B PUTs cost ~$5,000 in API fees alone, `LIST` operations become painfully slow, and analytical readers (Trino/Spark) spend 99% of their time on HTTP TLS handshakes and TTFB rather than reading data. Batch small records into compressed 128–512 MB Parquet files.
</details>

<details>
<summary>5. How does S3 achieve strong read-after-write consistency without sacrificing availability?</summary>

S3's metadata index tier coordinates writes across a quorum within a region before returning `200 OK` to the client, and subsequent `GET`/`LIST` calls read from the consistent metadata state. (Cross-region replication remains asynchronous/eventual.)
</details>

---

## 11. Further Reading

- Amazon S3 Performance Guidelines: https://docs.aws.amazon.com/AmazonS3/latest/userguide/optimizing-performance.html
- MinIO Erasure Coding & Architecture Docs: https://min.io/docs/minio/linux/operations/concepts/erasure-coding.html

---

**Navigation:** [Prev: ClickHouse](./10-clickhouse.md) | [Module Index](./README.md) | [Next: etcd & ZooKeeper](./12-etcd-and-zookeeper.md)
