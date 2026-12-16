# etcd & ZooKeeper (Component Deep Dive)

> Strongly consistent, CP-oriented distributed key-value and coordination stores powered by consensus (Raft / ZAB), designed for cluster metadata, leader election, and service discovery—never for high-volume application data.

| Metadata | Value |
| :--- | :--- |
| **Category** | Coordination / Consensus Metadata |
| **Level** | Advanced |
| **Prerequisites** | [Distributed Systems Theory](../04-distributed-systems-theory/README.md), [Data Storage](../02-data-storage/README.md) |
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

Distributed systems (Kubernetes, Kafka < 4.0, HBase, Vitess) need a single source of truth for **who is the leader**, **which nodes are alive**, and **cluster configuration**. Using an eventually consistent store or a single primary database causes split-brain or single points of failure.

**etcd** (Raft + MVCC/BoltDB, powering Kubernetes) and **Apache ZooKeeper** (ZAB + in-memory tree/snapshots) solve this by providing **linearizable writes**, **fencing tokens / revisions**, **ephemeral leases**, and **push-based watches** across a small quorum of nodes (typically 3 or 5).

---

## 2. How It Works Inside

```mermaid
flowchart LR
    Client["Client (Write / Lease / Watch)"] --> Leader["Leader Node (Raft / ZAB)"]
    Leader -->|"1. Append WAL + Replicate"| F1["Follower 1"]
    Leader -->|"1. Append WAL + Replicate"| F2["Follower 2"]
    F1 -->|"2. fsync + Ack"| Leader
    F2 -->|"2. fsync + Ack"| Leader
    Leader -->|"3. Commit (Quorum) + Notify"| Watchers["Watch Streams (gRPC / TCP)"]
```

**Legend:**
- **Quorum Consensus:** A cluster of $N$ nodes tolerates $\lfloor (N-1)/2 \rfloor$ failures ($N=3 \rightarrow 1$, $N=5 \rightarrow 2$). Writes commit only after a majority ($> N/2$) `fsync` to their Write-Ahead Log (WAL).
- **etcd MVCC (BoltDB):** Stores every key mutation with a monotonically increasing global **revision**. Clients can watch from any historical revision without missing events, and old revisions are periodically **compacted** + **defragmented**.
- **ZooKeeper Data Tree:** Hierarchical znode tree held **entirely in RAM** (backed by transaction logs and snapshots), using **ephemeral znodes** tied to client sessions for liveness detection.
- **Leases & Fencing:** Both systems issue TTL-backed leases/ephemeral nodes; the Raft revision or `zxid` acts as a **fencing token** so a paused zombie leader cannot corrupt downstream storage.

---

## 3. Key Configuration & Design Decisions

| Decision | Guidance | Impact |
| :--- | :--- | :--- |
| **Cluster Size ($N$)** | Always odd: **3** (standard) or **5** (high-availability / rolling upgrades); never 7+ | Larger $N$ increases replication fan-out and write latency |
| **Disk Hardware** | Dedicated **local NVMe SSD** for WAL (`fsync` p99 `< 2 ms`); never shared EBS/NFS | Slow `fsync` triggers false leader elections and cluster freezes |
| **etcd DB Quota** | Default `2 GB`, hard recommended ceiling **`8 GB`** (`--quota-backend-bytes`) | Exceeding quota triggers `NOSPACE` alarm and rejects all writes |
| **Compaction & Defrag** | Enable `--auto-compaction-retention` (e.g., `1h`); schedule rolling `defrag` | Prevents BoltDB bloat and `NOSPACE` without blocking reads |
| **Linearizable vs Serializable Reads** | Default `Linearizable` (leader checks quorum); `Serializable` reads any node | `Serializable` scales reads at the cost of potential stale reads |

### Worked Sizing Math
- **Watch Fan-out Bandwidth:** Suppose **10,000 Kubernetes nodes/controllers** watch a busy key prefix, and a single endpoint update emits a **1 KiB** event:
  - Fan-out per update = $10{,}000 \times 1\text{ KiB} = \mathbf{9.77\text{ MiB}}$ across the leader's gRPC streams.
  - At 100 endpoint updates/sec during a rolling deploy, outbound watch traffic hits **~977 MiB/s (~8.2 Gbps)**—saturating a single node's NIC if not chunked/cached (which is why `kube-apiserver` caches watches in front of etcd).
- **Write Latency Floor:** Same-AZ RTT (~0.5 ms) + NVMe `fsync` (~1 ms) $\approx 1.5\text{–}3\text{ ms}$ per committed Raft batch. Cross-AZ RTT (~2 ms) pushes commit latency to ~4–6 ms.

---

## 4. Scaling Behaviour (Where It Scales & Where It Stops)

- **It does NOT scale writes horizontally:** Every write goes through **one Leader** and must be replicated to a quorum. Adding more nodes *reduces* write throughput.
- **Read scaling:** Linearizable reads still hit the leader (or require a ReadIndex quorum check); serializable reads can be served by followers.
- **Where it stops:**
  - **Dataset size:** etcd tops out at **~8 GB**; ZooKeeper must fit its entire znode tree in **JVM heap** (typically `< 4–8 GB`).
  - **Write throughput:** ~10k–30k small writes/sec (batched); drops drastically with large values (>100 KB) or slow disks.
  - **Watchers:** Tens of thousands of concurrent watches on hot keys saturate leader CPU and network egress.

---

## 5. Failure Modes & How to Survive Them

| Failure Mode | Root Cause | Mitigation |
| :--- | :--- | :--- |
| **`fsync` Jitter / Leader Election Storm** | Shared/throttled disk causes `fsync > heartbeat_interval` | Dedicated NVMe; tune `heartbeat-interval` (100ms) & `election-timeout` (1000ms) across AZs |
| **etcd `mvcc: database space exceeded`** | Missing auto-compaction or un-defragmented BoltDB | Set `--auto-compaction-retention`, run periodic rolling `etcdctl defrag` |
| **ZooKeeper Session Expiration / Herd** | Long JVM GC pause drops client heartbeats; all ephemeral nodes vanish | Use G1GC/ZGC, keep heap small, or prefer etcd (Go, no stop-the-world GC) |
| **Loss of Quorum** | 2 of 3 nodes fail simultaneously | Use 5 nodes in production across 3 AZs; take automated snapshots to S3 |

---

## 6. Behaviour Under Traffic Spikes

- **10x Spike (e.g., 10x Pod churn or Service Discovery registrations):**
  - Raft batches concurrent proposals into single WAL `fsync`s, so throughput holds up until leader CPU, WAL I/O, or gRPC watch fan-out saturates.
  - Watchers falling behind trigger etcd's **watch buffer eviction** or force full `LIST` re-syncs, which spike memory and network.
- **100x Spike (Thundering Herd on Restart / Mass Reconnect):**
  - If a network blip disconnects 10,000 clients and all reconnect simultaneously with `LIST + WATCH` (e.g., K8s Pods/Nodes), the `LIST` responses (megabytes each × 10,000) OOM the leader or saturate its NIC.
  - **Surviving 10x/100x:**
    1. **Put a Read/Watch Cache in front:** Never expose etcd/ZK directly to 10k workers; proxy through `kube-apiserver` (watch cache) or a stateless discovery cache.
    2. **Jittered Reconnects & Lease TTLs:** Add random jitter to client reconnects and lease renewals so expirations don't synchronize.
    3. **Keep Values Small:** Store pointers/metadata (`< 10 KB`), never large configs or blobs.

---

## 7. Trade-Offs & Alternatives

| System | Strengths | Weaknesses |
| :--- | :--- | :--- |
| **etcd** | Raft, MVCC revisions, gRPC HTTP/2, no JVM GC pauses, K8s native | 8 GB DB limit, requires compaction + defrag |
| **ZooKeeper** | Mature, fast in-memory reads, battle-tested in Hadoop/legacy Kafka | JVM GC pauses, single-threaded proposal bottlenecks, no historical revision watch |
| **Consul** | Built-in service discovery, health checks, multi-DC federation | Raft write limits similar to etcd; heavier feature surface |
| **KRaft (Kafka 4.0)** | Eliminates external ZK; embeds Raft metadata directly in Kafka | Kafka-specific (not a general-purpose KV store) |

---

## 8. When to Use (and When NOT to Use)

**Use etcd / ZooKeeper when:**
- Coordinating distributed locks, leader election with fencing tokens, cluster membership, and small dynamic configuration (< 1 GB total).

**Do NOT use etcd / ZooKeeper when:**
- Storing user data, session state, job queues, or >10 GB datasets (use PostgreSQL, Redis, or DynamoDB).
- You need >50k writes/sec or horizontal write sharding.

---

## 9. Typical Technologies, Monitoring Signals & Cost Notes

- **Ecosystem:** etcd v3, Apache ZooKeeper, ClickHouse Keeper (C++ Raft), HashiCorp Consul.
- **Key Metrics:**
  - `etcd_disk_wal_fsync_duration_seconds` (p99 must be `< 10 ms`)
  - `etcd_server_leader_changes_seen_total` (alert on > 1/hour)
  - `etcd_mvcc_db_total_size_in_bytes` vs quota
  - `etcd_network_client_grpc_sent_bytes_total` (watch fan-out)
- **Cost Notes:** Small cluster footprint (3–5 medium instances with local NVMe), but **disk IOPS starvation** is the #1 hidden operational cost/failure cause.

---

## 10. Interview Questions

<details>
<summary>1. Why can't you scale etcd write throughput by adding more nodes (e.g., from 3 to 9)?</summary>

All writes must pass through a single Raft Leader and be replicated to a quorum ($\lfloor N/2 \rfloor + 1$). Adding nodes increases the quorum size and replication fan-out, which *increases* tail latency and *reduces* write throughput.
</details>

<details>
<summary>2. Why did Apache Kafka 4.0 remove ZooKeeper in favor of KRaft?</summary>

ZooKeeper required operating a separate distributed system, had JVM GC pause risks, and became a metadata bottleneck when scaling to hundreds of thousands of partitions (slow controller failover loading all znodes). KRaft embeds Raft metadata directly into Kafka with event-driven snapshots, cutting failover from minutes to milliseconds.
</details>

<details>
<summary>3. What is a fencing token and why does a distributed lock need one?</summary>

A client holding a lease can experience a long GC pause or network partition, causing its lease to expire while it still believes it holds the lock. A monotonically increasing **fencing token** (etcd `mod_revision` or ZK `zxid`) is passed to the storage layer, which rejects any write with a token older than the highest seen.
</details>

<details>
<summary>4. How do you survive a "thundering herd" when thousands of clients watch etcd/ZooKeeper?</summary>

Place a caching proxy layer (like `kube-apiserver`'s watch cache) between clients and etcd, use jittered exponential backoff on reconnects, and keep watched objects small so `LIST` snapshots don't OOM the leader.
</details>

<details>
<summary>5. Why does etcd require dedicated NVMe disks instead of standard network-attached block storage?</summary>

Raft's safety depends on `fsync`ing every WAL entry before acknowledging. If shared block storage experiences a 100–500 ms I/O stall, followers miss heartbeats, trigger unnecessary leader elections, and freeze the entire cluster's control plane.
</details>

---

## 11. Further Reading

- Ongaro & Ousterhout, *In Search of an Understandable Consensus Algorithm (Raft)* (USENIX ATC 2014)
- etcd Performance & Hardware Recommendations: https://etcd.io/docs/latest/op-guide/hardware/
- Apache Kafka 4.0 KRaft Documentation: https://kafka.apache.org/

---

**Navigation:** [Prev: S3 & MinIO Object Storage](./11-s3-and-minio-object-storage.md) | [Module Index](./README.md) | [Next: Apache Flink](./13-apache-flink.md)
