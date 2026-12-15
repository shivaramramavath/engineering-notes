# File & Block Storage

> Comparing low-latency Block Storage (local NVMe, AWS EBS) against shared POSIX File Storage (AWS EFS, NFS, Lustre), and mastering the relationship between IOPS, block size, throughput, and queue depth.

| Metadata | Value |
| :--- | :--- |
| **Category** | Storage |
| **Level** | Intermediate |
| **Prerequisites** | [Object Storage & Blobs](./09-object-storage-and-blobs.md), [Numbers Every Engineer Should Know](../00-foundations/04-numbers-every-engineer-should-know.md) |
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
- **Plain-English Definition:**
  - **Block Storage** (e.g., local NVMe SSD, AWS EBS, GCP Persistent Disk) exposes raw fixed-size blocks (typically 4 KB) over PCIe or a storage network. The OS mounts a filesystem (`ext4`, `XFS`) on top of it, usually attached to **one** compute instance at a time.
  - **File Storage** (e.g., NFS, AWS EFS, GCP Filestore, FSx for Lustre) exposes a shared hierarchical POSIX directory tree (`open`, `read`, `write`, `flock`) mounted simultaneously by **hundreds or thousands** of compute instances over the network.
- **Why It Exists:** Databases need raw, sub-millisecond random block I/O (Block/NVMe), whereas shared applications, legacy CMSs, and distributed ML training jobs need multiple servers to read/write the same POSIX directory tree concurrently (File/NFS).

---

## 2. Intuition & Mental Model
- **Local NVMe SSD:** A private desk drawer inside your office (`20–150 us`). Fastest possible, but if the building loses power (instance stops/terminates), the drawer is gone (ephemeral).
- **Network Block Storage (EBS):** A dedicated private locker down the hall (`~300–500 us` over dedicated Nitro/SAN fabric). Slightly slower than your desk drawer, but survives if you swap desks (instance replacement within the same Availability Zone).
- **Network File Storage (EFS / NFS):** A shared team whiteboard/filing cabinet across the campus (`1–5 ms` per metadata/RPC hop). Everyone can read/write at once, but every file open/stat/lock pays a network round-trip.

> **Core Invariant:** `Throughput (MB/s) = IOPS * Block Size`. You cannot saturate 1 GB/s with 4 KB random reads unless your storage delivers **262,144 IOPS** *and* your queue depth is high enough to keep the pipeline full.

---

## 3. How It Works Inside

```mermaid
flowchart LR
    A1["App Server 1 (DB)"] -->|"PCIe (~50 us)"| NV["Local NVMe (Ephemeral)"]
    A1 -->|"Dedicated SAN (~500 us)"| EBS["EBS Volume (Single-AZ Replicated)"]
    A2["Web Node 1"] -->|"NFSv4 (~2 ms)"| EFS["EFS / Shared File System (Multi-AZ)"]
    A3["Web Node 2"] -->|"NFSv4 (~2 ms)"| EFS
```
*Legend: Storage attachment topology showing latency and sharing boundaries across Local NVMe, Network Block (EBS), and Distributed File (EFS/NFS).*

### Key Mechanisms
1. **Local NVMe vs. Network Block (EBS `gp3` / `io2`):**
   - **Local NVMe (Instance Store):** Directly on the host PCIe bus. Delivers `100k–1M+` IOPS at `20–150 us` latency. Ephemeral—data is lost on hardware failure or instance stop, so it must be paired with replication (e.g., Cassandra, Kafka, ClickHouse, ScyllaDB).
   - **Network Block (EBS):** Attached over a dedicated low-latency network fabric. Replicated within a **single Availability Zone** (`99.8%–99.999%` durability depending on tier).
   - **`gp3` vs `io2`:** `gp3` gives baseline `3,000 IOPS` and `125 MB/s` (scalable independently up to `16,000 IOPS` / `1,000 MB/s`); `io2 Block Express` scales to `256,000 IOPS` and `4,000 MB/s` with sub-millisecond tail latency for mission-critical OLTP.
2. **IOPS vs. Throughput & I/O Merging:**
   - Small random reads/writes (`4–16 KB`, typical of B-Tree OLTP pages) are **IOPS-bound**.
   - Large sequential scans/WAL writes (`128 KB–1 MB`, typical of Kafka/OLAP/backups) are **throughput-bound** (`MB/s`), because the OS/hypervisor merges adjacent I/Os up to `256 KB`–`1 MB` per I/O operation.
3. **EFS / NFS & Metadata Choke Points:**
   - Every `open()`, `stat()`, `readdir()`, and `unlink()` is a synchronous network RPC to the NFS metadata server.
   - Extracting a tarball with 100,000 small files on EFS takes minutes (100k serial metadata RPCs at `~1–2 ms` each), whereas on local NVMe it takes `< 2 seconds`.

---

## 4. Worked Math / Estimation / Simulation

### Example 1: IOPS Needed for 1 GiB/s Throughput by Block Size
Using `Throughput = IOPS * Block Size`, to sustain `1 GiB/s` (`1,048,576 KiB/s`):
- At `4 KiB` random blocks: `1,048,576 / 4 = 262,144 IOPS` (requires `io2` or local NVMe).
- At `16 KiB` (PostgreSQL/InnoDB page size `8–16 KiB`): `1,048,576 / 16 = 65,536 IOPS`.
- At `64 KiB` blocks: `1,048,576 / 64 = 16,384 IOPS`.
- At `256 KiB` sequential blocks: `1,048,576 / 256 = 4,096 IOPS` (fits comfortably on `gp3`!).

### Example 2: Required Queue Depth via Little's Law (`L = lambda * W`)
To achieve `lambda = 10,000 IOPS` across different storage latencies (`W`):
- **Local NVMe (`W = 0.1 ms = 0.0001 s`):** `L = 10,000 * 0.0001 = 1.0` in-flight I/O.
- **EBS `gp3`/`io2` (`W = 0.5 ms = 0.0005 s`):** `L = 10,000 * 0.0005 = 5.0` concurrent in-flight I/Os.
- **EFS / NFS (`W = 2.0 ms = 0.002 s`):** `L = 10,000 * 0.002 = 20.0` concurrent in-flight I/Os.
- **Takeaway:** A single-threaded synchronous loop (`L = 1`) on EFS caps out at `1 / 0.002 s = 500 IOPS` regardless of how much throughput you pay for! Async I/O (`io_uring` in PostgreSQL 18) is essential to keep `L` high.

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)
- **1x (Normal):** EBS `gp3` stays under provisioned `3,000 IOPS`; OS page cache serves hot reads from RAM (`100 ns`); EFS metadata cache absorbs `stat()` calls.
- **10x (Traffic / Compaction Spike):**
  - Working set spills out of RAM page cache $\rightarrow$ random disk reads jump 10x, hitting `gp3` IOPS or `MB/s` ceilings.
  - EBS throttles excess I/Os (`IOQueue` depth builds, latency jumps from `0.5 ms` to `20–50 ms`).
  - **Adaptation:** Scale `gp3` provisioned IOPS/throughput dynamically (zero downtime), or move hot read-heavy nodes to local NVMe / read replicas.
- **100x (Flash Crowd / Small-File Storm):**
  - Single EBS volume hits hard ceiling (`64k–256k IOPS` or EC2 instance EBS-bandwidth cap).
  - EFS metadata server saturates on `open()`/`stat()` bursts across thousands of containers.
  - **Adaptation:** Shard the database across multiple nodes (each with its own NVMe/EBS), stop storing shared assets on EFS (move to S3 + CDN), and bake code/dependencies into container images instead of loading from NFS at startup.

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **EC2 EBS-bandwidth bottleneck** | Volume has spare IOPS, but disk latency spikes anyway | Instance type's network-attached EBS bandwidth (e.g., `4.75 Gbps`) is saturated | Upgrade to EBS-optimized instance with higher dedicated storage bandwidth |
| **EFS "Burst Credit" exhaustion** | Shared filesystem suddenly drops to `1–5 MB/s` and hangs pods | `Bursting` mode volume depleted credits during a spike | Use EFS **Elastic** or **Provisioned** throughput mode; avoid EFS on hot request paths |
| **Node_modules / Python venv on NFS** | Container autoscaling at 10x spike takes 10+ minutes per pod | Thousands of pods doing millions of serial `stat()`/`open()` RPCs | Bundle dependencies inside immutable container images / local overlayfs |
| **Single-AZ EBS outage** | Database primary becomes unreachable; cannot mount EBS in another AZ | EBS volumes are pinned to a single Availability Zone | Replicate at the DB/app layer across AZs (Multi-AZ RDS, Raft/Paxos, Kafka replication) |
| **Cold EBS snapshot restore penalty** | Newly restored DB has `50 ms` read latency for hours | EBS snapshots hydrate lazily from S3 on first block read | Enable **Fast Snapshot Restore (FSR)** or pre-warm blocks (`fio`/`dd`) before taking traffic |

---

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **Local NVMe** | Lowest latency (`20–150 us`), highest IOPS (`1M+`), cheap per TB | Ephemeral; tied to host hardware | Replicated distributed DBs (Cassandra, ScyllaDB, ClickHouse, Kafka) |
| **Network Block (EBS `gp3`/`io2`)** | Persistent across instance replacement; independent IOPS/throughput scaling | Single-AZ; network hop (`~0.5 ms`); instance bandwidth cap | Single-node OLTP (PostgreSQL/MySQL primary), stateful Kubernetes PVs |
| **Shared File (EFS / NFS)** | Multi-writer POSIX across AZs; elastic capacity | High metadata latency (`1–5 ms`); poor small-file IOPS | Shared uploads/CMS, legacy apps requiring POSIX, ML training datasets |
| **Object Storage (S3 / GCS)** | 11-nines durability, multi-AZ, infinite scale, cheapest | No POSIX, no in-place byte writes (`20–100 ms` TTFB) | Static media, backups, Parquet data lakes |

---

## 8. When to Use (and When NOT to Use)
- **Use Block (EBS/NVMe) when:** Running databases, message brokers, or search indexes that manage their own replication/durability and require `< 1 ms` random or sequential block I/O.
- **Use File (EFS/NFS) when:** Multiple servers genuinely need concurrent read/write access to a shared POSIX directory tree (e.g., legacy enterprise apps, shared ML checkpoints).
- **Do NOT use EFS/NFS when:** Serving high-QPS web assets, storing millions of tiny files, or running an OLTP database—use S3 + CDN for assets and EBS/NVMe for databases.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] What is the difference between Block Storage (EBS) and File Storage (EFS)?</summary>

- **Concise Answer:** Block storage provides raw, low-latency fixed-size blocks mounted by a single server (`< 1 ms`), while File storage provides a shared POSIX directory tree mounted by many servers over NFS (`~1–5 ms`).
- **Go Deeper:** Block storage leaves filesystem locking to the single host OS; File storage must coordinate distributed locks and metadata RPCs across clients, which adds latency.
- **Common Trap:** Trying to run PostgreSQL or SQLite on EFS across multiple pods—distributed file locking contention and NFS latency will destroy database performance and risk corruption.
</details>

<details>
<summary>2. [Intermediate] Your database is provisioned with 10,000 IOPS on EBS, yet a single-threaded batch job only achieves 500 IOPS. Why?</summary>

- **Concise Answer:** By **Little's Law (`L = lambda * W`)**, a single-threaded synchronous I/O loop has queue depth `L = 1`. At `0.5–2 ms` network storage latency, `1 / 0.002 s = 500 IOPS` maximum.
- **Go Deeper:** To utilize provisioned IOPS on network block/file storage, the application or OS must submit concurrent I/Os (high queue depth via `io_uring`/AIO, read-ahead, or multiple worker threads).
- **Common Trap:** Buying a more expensive `io2` volume with 64,000 IOPS when the bottleneck is `Queue Depth = 1` in the client!
</details>

<details>
<summary>3. [Intermediate] Why is local NVMe preferred over EBS for Cassandra, ScyllaDB, or ClickHouse, even though local NVMe is ephemeral?</summary>

- **Concise Answer:** Those systems already replicate data across 3+ nodes in different AZs at the application layer. Paying for EBS's underlying network replication adds latency (`500 us` vs `50 us`), cost, and bandwidth bottlenecks without extra durability.
- **Go Deeper:** If a local NVMe node dies, the cluster streams data from surviving replicas to a fresh node. By contrast, a standalone PostgreSQL primary *needs* EBS durability because it has no local-NVMe quorum if it's a single writer.
- **Common Trap:** Putting a single-node database with no replication on local NVMe—one host reboot or hardware fault wipes all data permanently.
</details>

<details>
<summary>4. [Advanced] You restore a 4 TB PostgreSQL database from an EBS snapshot and immediately put it in production. Why does p99 latency spike to 50 ms for the first 2 hours?</summary>

- **Concise Answer:** EBS snapshots are stored in S3 and **lazily hydrated**—blocks are fetched from S3 on first read, adding `10–50 ms` per cold block access.
- **Go Deeper:** Mitigate this by enabling **Fast Snapshot Restore (FSR)** on critical snapshots or pre-warming the volume (`fio` / `dd` sequential read of all blocks) before routing live traffic.
- **Common Trap:** Assuming a volume showing `"Available"` after snapshot restore already has all 4 TB sitting on local SAN SSDs.
</details>

<details>
<summary>5. [Advanced] During a 10x Kubernetes autoscaling event, new pods take 8 minutes to boot instead of 15 seconds. They mount an EFS volume containing shared Python libraries. What happened?</summary>

- **Concise Answer:** Hundreds of pods simultaneously issued millions of serial NFS `stat()`/`open()` metadata RPCs to import Python packages, saturating EFS metadata throughput and queuing behind `~2 ms` network round-trips.
- **Go Deeper:** Never mount shared code/dependencies over NFS. Bake dependencies into the container image (local overlayfs/EBS) and reserve EFS/S3 only for dynamic data.
- **Common Trap:** Increasing EFS provisioned throughput (`MB/s`) without realizing the bottleneck is **metadata operations per second**, not byte throughput.
</details>

---

## 10. Further Reading
- [AWS EBS Volume Types & Performance](https://docs.aws.amazon.com/ebs/latest/userguide/ebs-volume-types.html)
- [AWS EFS Performance & Throughput Modes](https://docs.aws.amazon.com/efs/latest/ug/performance.html)
- [PostgreSQL 18 Asynchronous I/O (`io_uring`)](https://www.postgresql.org/docs/18/runtime-config-resource.html)

---

**Navigation:** [Prev: Object Storage & Blobs](./09-object-storage-and-blobs.md) | [Module Index](./README.md) | [Next: Choosing a Database](./11-choosing-a-database.md)
