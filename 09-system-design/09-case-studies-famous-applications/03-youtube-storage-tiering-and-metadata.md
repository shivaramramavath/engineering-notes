# YouTube: Storage Tiering & Metadata (`03`)

> **Case Study Part 1 (`03` of `11`)** — Scaling petabytes of relational metadata and exabytes of video bytes using **Vitess/MySQL**, **Bigtable**, **Spanner**, and **hot/warm/cold object storage tiering**.

| Metadata | Value |
| :--- | :--- |
| **Type** | Real-World Case Study (Part `03`: Storage & Metadata) |
| **Level** | Advanced |
| **Prerequisites** | [02 Transcoding Pipeline](./02-youtube-transcoding-pipeline.md), [SQL & Indexing](../../01-languages/sql/README.md) |
| **Time to Read** | 30–40 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [Source Discipline: DOCUMENTED vs INFERRED vs OUR DESIGN](#1-source-discipline-documented-vs-inferred-vs-our-design)
2. [Vitess Architecture: Scaling MySQL Horizontally (DOCUMENTED)](#2-vitess-architecture-scaling-mysql-horizontally-documented)
3. [Data Model & Multi-Store Mapping (INFERRED & OUR DESIGN)](#3-data-model--multi-store-mapping-inferred--our-design)
4. [Exabyte Video Storage Tiering (Hot / Warm / Cold)](#4-exabyte-video-storage-tiering-hot--warm--cold)
5. [Scaling (1x -> 10x -> 100x) & Unexpected Traffic](#5-scaling-1x---10x---100x--unexpected-traffic)
6. [Curveball Follow-Up Questions](#6-curveball-follow-up-questions)
7. [Sources & Further Reading](#7-sources--further-reading)

---

## 1. Source Discipline: DOCUMENTED vs INFERRED vs OUR DESIGN

| Category | What Is Covered in This Note |
| :--- | :--- |
| **DOCUMENTED** | **Vitess** (`https://vitess.io/docs/`): Originated at YouTube in 2010 to shard MySQL horizontally (`VTGate`, `VTTablet`, `Topology Service`, `VTCtld`, `VSchema`, `PRIMARY`/`REPLICA`/`RDONLY` tablets). **Bigtable** (`https://research.google/pubs/bigtable-a-distributed-storage-system-for-structured-data/`, OSDI 2006) & **Spanner** (`https://research.google/pubs/spanner-googles-globally-distributed-database/`, OSDI 2012) as Google's foundational storage systems, plus **Colossus** (GFS successor) for distributed blob storage. |
| **INFERRED** | Workload partitioning across Google's storage stack: Vitess/MySQL for core video/channel relational metadata; Bigtable for wide-column/high-throughput access (thumbnails, segment maps, comment/event streams); Spanner for globally consistent financial/policy state; Colossus for immutable media blobs. |
| **OUR DESIGN** | Concrete sharding keys (`video_id`, `channel_id`), hot/warm/cold tiering thresholds (`~2 EB/year` growth from Note `00`), Redis/Memcache look-aside caching with singleflight, and cold-revival thundering herd protection. |

---

## 2. Vitess Architecture: Scaling MySQL Horizontally (**DOCUMENTED**)

Before Vitess (2010), YouTube hit MySQL's single-node write ceiling and suffered from connection exhaustion and painful manual resharding. Vitess solves this while keeping the MySQL ecosystem:

```mermaid
flowchart LR
    App["Stateless API Services"] -->|"MySQL Protocol"| VTG["VTGate (Stateless Router)"]
    VTG -->|"Consults VSchema"| Topo["Topology Service (etcd/ZK)"]
    VTG -->|"Routed Query"| VTT1["VTTablet Sidecar (Shard 0)"]
    VTG -->|"Routed Query"| VTT2["VTTablet Sidecar (Shard 1)"]
    VTT1 --> My1["MySQL Instance (PRIMARY / REPLICA)"]
    VTT2 --> My2["MySQL Instance (PRIMARY / REPLICA)"]
    Ctl["VTCtld (Control Plane)"] -.->|"Reshard / Failover"| Topo
```

**Legend:**
- **VTGate:** Stateless proxy presenting a single logical database to apps. Parses SQL, checks `VSchema`, and routes queries to the right shard and tablet type.
- **VTTablet:** Sidecar co-located with every `mysqld`. Enforces **connection pooling** (multiplexing thousands of app connections onto dozens of MySQL threads), **query rewriting/timeouts**, **row-limit guards**, and **ACLs**—protecting MySQL from runaway queries.
- **Tablet Types:** `PRIMARY` (writes), `REPLICA` (low-lag reads), `RDONLY` (heavy batch/analytics/backups isolated from production reads).
- **Online Resharding:** Vitess splits shards (`VReplication`) with minimal downtime by streaming binlogs to new target shards and atomically cutting over traffic.

---

## 3. Data Model & Multi-Store Mapping (**INFERRED** & **OUR DESIGN**)

No single database fits all YouTube workloads:

| Data Domain | Store Choice | Why This Store? | Sharding / Key Design (**OUR DESIGN**) |
| :--- | :--- | :--- | :--- |
| **Videos, Channels, Playlists, Subscriptions** | **Vitess (MySQL)** | Relational integrity, secondary indexes, mature ops, horizontal write scaling. | `videos` sharded by `video_id`; `channels`/`subscriptions` sharded by `channel_id` (with Vitess lookup Vindexes for cross-key lookups). |
| **Global Policy, Rights, Billing/Ads Ledger** | **Spanner** | External consistency (TrueTime), multi-region Paxos transactions. | Primary key `(account_id, transaction_id)` / `(video_id)`. |
| **Thumbnails, Segment Maps, Watch History, Activity** | **Bigtable** | Massive write throughput, predictable low-latency key-range scans, sparse columns. | Row key: `reverse_hash(user_id)#reverse_ts` or `video_id#segment_idx` to avoid monotonic hot-spotting. |
| **Raw Uploads & Transcoded ABR Segments** | **Colossus / GCS** | Exabyte durability (`11 nines`), erasure coding, high sequential throughput. | Content-addressed / `video_id/codec/res/seg_0001.m4s`. |

---

## 4. Exabyte Video Storage Tiering (Hot / Warm / Cold)

From Note `00`, transcoded storage grows by **`5.40 PB/day` (`1.971 EB/year`)** (**OUR DESIGN** illustrative). Storing `100%` on fast NVMe or 3x-replicated disks would bankrupt the platform:

| Tier | Media & Access Profile | Storage Medium & Redundancy | Cost / Latency Trade-off |
| :--- | :--- | :--- | :--- |
| **Hot Tier** | Top `1–5%` viral/recent videos (`~50–70%` of requests) + `360p/720p` segments of active uploads. | NVMe / SSD edge caches + GGC appliances + high-IOPS origin cache. | Highest $/GB, sub-ms to few-ms read latency. |
| **Warm Tier** | Standard catalog (`30–365` days old, moderate views). | High-density HDDs with **Reed-Solomon Erasure Coding** (e.g., `1.3x–1.5x` overhead vs `3x` replication). | `~2x` storage savings over 3x replication; `10–50 ms` first-byte. |
| **Cold / Archive Tier** | Zero/low-view long-tail videos (`> 1 year` untouched); raw master originals. | Deep cold archival storage (high-density erasure-coded HDD / tape-like cold blobs) + **lazy re-transcode** of rare `4K/AV1` renditions. | Lowest $/GB; `seconds` retrieval or on-demand re-encode. |

---

## 5. Scaling (1x -> 10x -> 100x) & Unexpected Traffic

- **1x -> 10x:** Add MySQL read replicas + Redis/Memcache look-aside cache in front of metadata (`watch` page metadata is read `57,870+ QPS` avg, `173,611+ QPS` peak).
- **10x -> 100x:** Shard via Vitess; split `RDONLY` analytics off `REPLICA` pools; introduce multi-tier object storage with erasure coding.
- **Unexpected Traffic Behaviors:**
  1. **Viral Video Watch-Page Stampede (100x Hot Key):** A single `video_id` gets `100,000+` metadata reads/sec. If the Redis/Memcache key expires, `100,000` threads stampede the single Vitess shard holding that `video_id`. **Mitigation:** Look-aside cache with **singleflight (request coalescing)**, probabilistic early expiration (jittered TTLs), and local in-process L1 cache (`1–5 s` TTL) on API servers.
  2. **VTTablet Overload Protection (**DOCUMENTED**):** Under a `100x` query spike or bad deployment, `VTTablet` sheds excess queries, kills slow transactions exceeding deadlines, and caps active MySQL connections—preventing cascading MySQL lockups.
  3. **Cold-Video Revival ("Sleeping Giant" Spike):** A 7-year-old video stored in the **Cold Tier** is linked by a major celebrity and gets `50,000` concurrent viewers in `60 seconds`. **Mitigation:** Origin Shield coalesces the cold-tier restore into a **single** fetch, promotes the video's segments immediately to **Warm/Hot** tier, and serves `360p/720p` first while any pruned `AV1/4K` renditions are asynchronously re-transcoded.

---

## 6. Curveball Follow-Up Questions

<details>
<summary>1. Why shard videos by video_id instead of channel_id?</summary>

Sharding by `channel_id` would concentrate a mega-creator's entire catalog (millions of views/sec) onto a single MySQL shard, creating severe **hot-shard imbalance**. Sharding `videos` by `video_id` (random/hash-distributed) spreads even a single creator's uploads uniformly across all shards. Queries like *"list all videos by channel X"* are served via a **lookup Vindex** or a separate `channel_videos` table sharded by `channel_id`.
</details>

<details>
<summary>2. What happens if a creator updates a video title while 50,000 viewers/sec are loading the watch page?</summary>

The write goes to the `PRIMARY` Vitess tablet, which commits and asynchronously updates `REPLICA`s (lag typically `< 50–200 ms`). Meanwhile, the creator's own session uses **read-your-writes** routing (reading from `PRIMARY` or session-pinned GTID) while public viewers tolerate `1–5 s` of cached staleness via cache invalidation or short TTLs.
</details>

<details>
<summary>3. Why use Bigtable for segment maps / thumbnails instead of storing them in Vitess/MySQL?</summary>

MySQL B-trees degrade when tables grow into tens of terabytes with high-churn random inserts, and relational joins aren't needed for `key -> blob/manifest` lookups. Bigtable's LSM-tree architecture handles massive sustained write throughput and predictable key-range scans (`video_id#...`) with automatic tablet splitting.
</details>

<details>
<summary>4. How do you prevent a Bigtable tablet hot-spot when all new uploads use sequential timestamps or monotonic IDs?</summary>

Never use a raw timestamp or auto-incrementing integer as the leading prefix of a Bigtable row key, as all writes will hit the last tablet server. Instead, prefix with a **hashed/reversed ID** (e.g., `hash_prefix(video_id)#video_id#segment_id`) so writes distribute uniformly across all tablet servers.
</details>

<details>
<summary>5. If erasure coding saves ~50% storage over 3x replication, why not erasure-code the Hot Tier too?</summary>

Erasure coding (e.g., Reed-Solomon `(10, 4)`) requires reading and reconstructing from multiple data/parity chunks across nodes on degraded reads or small writes, increasing **tail latency** and **network/CPU overhead**. Hot-tier segments need instant, low-latency random/range reads, making simple replication or SSD caching superior for hot data.
</details>

---

## 7. Sources & Further Reading
- **Vitess Official Documentation:** [https://vitess.io/docs/](https://vitess.io/docs/)
- **Google Research (OSDI 2006) — Bigtable:** [https://research.google/pubs/bigtable-a-distributed-storage-system-for-structured-data/](https://research.google/pubs/bigtable-a-distributed-storage-system-for-structured-data/)
- **Google Research (OSDI 2012) — Spanner:** [https://research.google/pubs/spanner-googles-globally-distributed-database/](https://research.google/pubs/spanner-googles-globally-distributed-database/)

---

**Navigation:** [Prev: 02 Transcoding Pipeline](./02-youtube-transcoding-pipeline.md) | [Module Index](./README.md) | [Next: 04 Delivery with CDN & ABR](./04-youtube-delivery-with-cdn-and-adaptive-bitrate.md)
