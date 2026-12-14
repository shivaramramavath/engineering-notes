# Back-of-the-Envelope Estimation

> **Summary:** Back-of-the-envelope estimation uses powers of two, latency constants, and round-number math to quickly size QPS, storage, bandwidth, and servers during system design.

| Attribute | Details |
| :--- | :--- |
| **Subject** | System Design |
| **Level** | Intermediate |
| **Prerequisites** | [Scalability Basics](./00-scalability-basics.md), [Caching](./02-caching.md), [Databases at Scale](./03-databases-at-scale.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 25–30 min |
| **Status** | Complete |

---

## Table of Contents
- [1. What It Is](#1-what-it-is)
- [2. Why It Exists](#2-why-it-exists)
- [3. Intuition & Analogy](#3-intuition--analogy)
- [4. How It Works](#4-how-it-works)
- [5. Key Terms](#5-key-terms)
- [6. Worked Example / Numerical](#6-worked-example--numerical)
- [7. Advantages, Disadvantages & Trade-Offs](#7-advantages-disadvantages--trade-offs)
- [8. Comparison Table](#8-comparison-table)
- [9. Real-World Usage](#9-real-world-usage)
- [10. Common Misconceptions](#10-common-misconceptions)
- [11. Quick Revision](#11-quick-revision)
- [12. Interview Questions with Answers](#12-interview-questions-with-answers)
- [13. Practice Problems with Solutions](#13-practice-problems-with-solutions)
- [14. Further Reading](#14-further-reading)

---

## 1. What It Is
**Back-of-the-envelope (BOE) estimation** is the practice of doing quick, order-of-magnitude mental math (within 2x–5x accuracy) to determine a system's **QPS (avg & peak)**, **storage growth**, **cache RAM**, **network bandwidth**, and **server count** before writing code or drawing detailed architectures.

---

## 2. Why It Exists
1. **Reveals Bottlenecks Early:** Math immediately tells you whether a dataset fits in one Postgres server (100 GB) or needs sharded object storage (10 PB), or whether 500 QPS is trivial vs. 500,000 QPS needing caching and sharding.
2. **Grounds Architectural Choices:** Justifies *why* you added Redis, a CDN, or 8 DB shards instead of guessing buzzwords.
3. **Budget & Hardware Sanity:** Prevents designing a 100-server cluster for a workload that runs on 2 machines—or under-sizing a pipeline by 100x.

---

## 3. Intuition & Analogy
Before building a bridge, a civil engineer doesn't simulate every bolt on a supercomputer—they first estimate on a napkin: *"10,000 cars/day $\times$ 2 tons = 20,000 tons, peak rush hour is 3x, so we need a 4-lane steel truss, not a wooden footbridge."* That 2-minute calculation rules out impossible designs immediately.

---

## 4. How It Works

```mermaid
flowchart LR
    U["Users (DAU)"] -->|"Actions/day / 86,400 (~10^5)"| QPS["Avg QPS"]
    QPS -->|"x 2-5x Peak Factor"| Peak["Peak QPS"]
    QPS -->|"x Payload Size"| BW["Bandwidth (MB/s or Gbps)"]
    U -->|"x Daily Data x 365 x Years"| Stor["Total Storage (TB/PB)"]
    Peak -->|"x 20% Hot Rule"| Cache["Cache RAM (GB)"]
```

### Cheat-Sheet Numbers Every Engineer Should Know
1. **Time Conversions:**
   - $1\text{ day} = 86{,}400\text{ s} \approx 10^5\text{ s}$ (great for quick mental division!)
   - $1\text{ month} \approx 2.6 \times 10^6\text{ s}$; $1\text{ year} \approx 3.15 \times 10^7\text{ s}$
2. **Powers of 2 & Data Units:**
   - $2^{10} \approx 10^3$ (**1 KB**), $2^{20} \approx 10^6$ (**1 MB**), $2^{30} \approx 10^9$ (**1 GB**), $2^{40} \approx 10^{12}$ (**1 TB**), $2^{50} \approx 10^{15}$ (**1 PB**)
3. **Latency Numbers (Jeff Dean / Peter Norvig):**
   - L1 cache: ~1 ns | RAM read: ~100 ns | SSD random read: ~100 µs | Same-AZ network: ~0.5 ms | HDD seek: ~10 ms | Cross-continent RTT: ~80–150 ms
4. **Throughput Benchmarks (Rule-of-Thumb):**
   - Single stateless app server: ~1,000–10,000 RPS (workload-dependent)
   - Single RDBMS: ~5,000–10,000 QPS
   - Single Redis node: ~100,000 ops/sec

---

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **DAU / MAU** | Daily Active Users / Monthly Active Users. |
| **QPS / RPS** | Queries Per Second / Requests Per Second. |
| **Peak-to-Average Ratio** | Multiplier (typically 2x–5x) converting average QPS to peak rush-hour QPS. |
| **Read-to-Write Ratio** | Ratio of read requests to write requests (e.g., 10:1 or 100:1 for social feeds). |
| **80/20 Rule (Pareto)** | ~80% of reads target ~20% of data (used to size cache RAM). |
| **Replication Factor** | Number of durable copies stored (typically 3x for HDFS/S3/DBs), multiplying raw storage. |

---

## 6. Worked Example / Numerical
**Scenario: Design a Photo-Sharing App (Instagram-like)**
- **Assumptions:** 100M DAU, each user views 50 photos/day and uploads 1 photo/day. Average photo = 2 MB; metadata row = 500 bytes. Retention = 5 years.

1. **Write QPS (Uploads):**
   - Daily uploads = $100\text{M} \times 1 = 10^8\text{ photos/day}$.
   - Avg Write QPS = $\frac{10^8}{10^5\text{ s}} = 1{,}000\text{ QPS}$ (exact: $10^8 / 86{,}400 \approx 1{,}157\text{ QPS}$).
   - Peak Write QPS ($\times 3$) $\approx 3{,}000\text{–}3{,}500\text{ QPS}$.
2. **Read QPS (Views):**
   - Daily views = $100\text{M} \times 50 = 5 \times 10^9\text{ views/day}$.
   - Avg Read QPS = $\frac{5 \times 10^9}{10^5} = 50{,}000\text{ QPS}$.
   - Peak Read QPS ($\times 3$) $\approx 150{,}000\text{ QPS}$ -> **CDN + Cache mandatory!**
3. **Storage (5 Years):**
   - Daily photo storage = $10^8 \times 2\text{ MB} = 200\text{ TB/day}$.
   - 5-year photo storage = $200\text{ TB/day} \times 365 \times 5 \approx 365{,}000\text{ TB} = 365\text{ PB}$ (object storage like S3, not RDBMS!).
   - Daily metadata = $10^8 \times 500\text{ B} = 50\text{ GB/day} \implies 5\text{ years} \approx 50\text{ GB} \times 1{,}825 \approx 91\text{ TB}$ (needs sharded DB!).
4. **Ingress & Egress Bandwidth:**
   - Ingress (avg) = $1{,}000\text{ QPS} \times 2\text{ MB} = 2\text{ GB/s} = 16\text{ Gbps}$.
   - Egress (avg) = $50{,}000\text{ QPS} \times 2\text{ MB} = 100\text{ GB/s} = 800\text{ Gbps}$ (CDN absorbs >90%!).

---

## 7. Advantages, Disadvantages & Trade-Offs
| Aspect | Advantages | Disadvantages |
| :--- | :--- | :--- |
| **Quick Mental Math ($10^5\text{ s/day}$)** | Fast, keeps interview flowing, catches 10x–1000x errors. | Off by ~15% vs 86,400 (acceptable for BOE, not billing). |
| **Detailed Exact Math** | Precise server/cost budgeting. | Wastes 10 minutes in a 45-minute interview without changing the architecture. |

---

## 8. Comparison Table
| Metric | Small Startup Scale | Medium Growth Scale | Hyperscale |
| :--- | :--- | :--- | :--- |
| **DAU** | 10K – 100K | 1M – 10M | 100M – 1B+ |
| **Avg QPS** | 10 – 100 QPS | 1K – 10K QPS | 100K – 1M+ QPS |
| **5-Year Metadata** | < 50 GB | 500 GB – 5 TB | 50 TB – 1 PB+ |
| **Typical Architecture** | 1–2 app servers + 1 DB | LB + Redis + DB + Replicas | Multi-region, CDN, Sharded DB, Kafka |

---

## 9. Real-World Usage
- **System Design Interviews:** Spend 3–5 minutes upfront estimating QPS, storage, and bandwidth—then explicitly connect those numbers to your design (e.g., *"91 TB of metadata means we'll shard Postgres; 800 Gbps egress means we must put photos on a CDN"*).
- **Cloud Cost Forecasting:** Estimating S3 storage, DynamoDB RCUs/WCUs, and NAT Gateway / egress bandwidth before launching a new microservice.

---

## 10. Common Misconceptions
1. **"You need exact precision (e.g., 1,157.407 QPS)."**
   - *Reality:* Dividing by $10^5$ instead of $86{,}400$ gives 1,000 instead of 1,157—well within order-of-magnitude accuracy and 10x faster to compute aloud.
2. **"Bytes and bits are interchangeable for bandwidth."**
   - *Reality:* Storage is measured in **Bytes (GB, TB)**, while network links are measured in **bits per second (Mbps, Gbps)**. Always multiply Bytes/s by **8** to get bits/s!
3. **"Raw data size equals total disk provisioned."**
   - *Reality:* Always account for **indexes** (+20–30%), **replication** (3x), and **headroom** (don't run disks at 95% full).

---

## 11. Quick Revision
- **$1\text{ day} \approx 10^5\text{ s}$** (86,400s); **$1\text{ year} \approx 365 \times 10^5 \approx 3.65 \times 10^7\text{ s}$**.
- **Peak QPS** $\approx 2\times \text{to } 5\times$ Average QPS.
- **Bytes vs. Bits:** $1\text{ GB/s} = 8\text{ Gbps}$.
- **Cache sizing:** Apply the **80/20 rule** (20% of daily/hot read dataset).
- **Always tie numbers to architecture** (don't compute numbers and ignore them!).
- **1-Minute Spoken Interview Answer:** "Back-of-the-envelope estimation lets us size traffic, storage, and bandwidth in a few minutes before designing. I approximate a day as $10^5$ seconds to convert daily active actions into average QPS, multiply by 3x for peak traffic, and convert payload sizes to Gbps (multiplying bytes by 8). The goal isn't exact decimals—it's knowing whether data fits on one database or requires sharding, caching, and a CDN."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] How many seconds are in a day, and what shortcut makes QPS math instant?</summary>

- **Concise Answer (2–5 sentences):** There are $86{,}400$ seconds in a day ($24 \times 60 \times 60$). In back-of-the-envelope math, we round this to $10^5$ ($100{,}000$) seconds, which lets you drop 5 zeros from any daily total to get average QPS immediately (e.g., 100 million requests/day $\approx 1{,}000\text{ QPS}$).
- **Go Deeper:** Similarly, 1 million requests/day $\approx 10\text{ QPS}$ (exact: 11.57 QPS), and 1 billion requests/day $\approx 10{,}000\text{ QPS}$ (exact: 11,574 QPS).
- **Likely Follow-Up:** *How do you adjust for peak traffic?* Answer: Traffic isn't uniform across 24 hours; multiply average QPS by 2x–5x (commonly 3x) to size for peak hours.
- **Common Trap:** Confusing millions ($10^6$) and billions ($10^9$) when dropping zeros—always write powers of 10 explicitly ($10^8 / 10^5 = 10^3$).
</details>

<details>
<summary>2. [Basic] Why is it important to distinguish between MB/s and Mbps in bandwidth estimation?</summary>

- **Concise Answer (2–5 sentences):** Storage and payload sizes are measured in **Bytes** (KB, MB, GB), while network interfaces and cloud bandwidth limits are measured in **bits per second** (Mbps, Gbps). Since 1 Byte = 8 bits, forgetting to multiply by 8 underestimates network capacity needs by nearly an order of magnitude.
- **Go Deeper:** For example, a 10 Gbps NIC can transfer at most $10 / 8 = 1.25\text{ GB/s}$ of raw payload (and closer to ~1.0 GB/s after TCP/IP/TLS header overhead).
- **Likely Follow-Up:** *What happens if you saturate a server's NIC before its CPU?* Answer: Packet queuing and drops spike p99 latency, even though CPU looks only 30% utilized!
- **Common Trap:** Saying "1 GB/s fits easily on a 1 Gbps network card."
</details>

<details>
<summary>3. [Intermediate] How do you estimate cache memory size for a read-heavy system?</summary>

- **Concise Answer (2–5 sentences):** Apply the 80/20 rule: estimate the size of the *hot* working set (typically 10%–20% of daily active read data, not 5 years of historical cold data). Multiply the number of hot keys/objects by average object size plus ~50–100 bytes of Redis key/metadata overhead, and add 25% headroom.
- **Go Deeper:** For example, if 50M daily read requests touch 10M unique user profiles at 1 KB each, 20% hot working set = $2\text{M} \times 1\text{ KB} = 2\text{ GB}$—tiny compared to 5 years of archive data!
- **Likely Follow-Up:** *What if the workload has a flat (uniform) access distribution instead of 80/20?* Answer: Cache hit rate drops proportionally to the fraction of total data you can afford in RAM, making caching less cost-effective.
- **Common Trap:** Sizing Redis to hold 100% of 5 years of database storage.
</details>

<details>
<summary>4. [Intermediate] Estimate QPS and 5-year storage for a URL shortener with 100M new URLs/month and a 100:1 read-to-write ratio.</summary>

- **Concise Answer (2–5 sentences):** 100M writes/month $\div 2.5\times 10^6\text{ s} \approx 40\text{ write QPS}$ (peak ~120 QPS). At 100:1 read-to-write, reads are ~4,000 QPS (peak ~12,000 QPS). Over 5 years (60 months), $6\text{B}$ URLs at ~500 bytes/row = **3 TB** of raw storage.
- **Go Deeper:** 40 write QPS and 3 TB of storage fit comfortably on a single modern primary database (or 2–4 small shards for safety), while 12,000 read QPS is easily served by a single Redis cache + DB read replicas.
- **Likely Follow-Up:** *How many characters should the short code be?* Answer: $62^7 \approx 3.5\text{ trillion}$ combinations (Base62), plenty for 6 billion URLs!
- **Common Trap:** Over-engineering a 40 write-QPS URL shortener with 50 Kafka partitions and 100 DB shards.
</details>

<details>
<summary>5. [Intermediate] What overhead factors should you include when converting raw row size into actual database disk storage?</summary>

- **Concise Answer (2–5 sentences):** Beyond raw row bytes, include B-tree/secondary **indexes** (+20–40%), **WAL/binlog** and vacuum/fragmentation space (+20%), **replication factor** (typically 3x for primary + 2 replicas), and **disk headroom** (keep utilization below 70–80%). In total, provisioned disk across the cluster is often 4x–5x the raw data size.
- **Go Deeper:** Object storage (like S3) handles replication transparently behind the scenes, whereas self-managed EBS volumes or Cassandra nodes require you to size the replication multiplier explicitly.
- **Likely Follow-Up:** *Why shouldn't you run an SSD database disk at 95% capacity?* Answer: Write amplification, compaction (LSM trees), and WAL bursts can quickly hit 100% and crash the database.
- **Common Trap:** Multiplying `rows * row_size` and provisioning the exact resulting GB of disk.
</details>

<details>
<summary>6. [Intermediate] How do you estimate how many application servers a stateless service needs?</summary>

- **Concise Answer (2–5 sentences):** Divide Peak QPS by the sustainable QPS per server (measured via load testing or estimated from CPU time per request: $\text{Cores} / \text{CPU\_time\_per\_req}$), then add N+1 or 30% headroom for deployments and node failures. For example, 30,000 peak QPS at 1,500 QPS/server = 20 servers, plus 30% headroom = ~26 servers.
- **Go Deeper:** Check whether the service is CPU-bound (encryption, JSON parsing, ML) or I/O-bound (waiting on DB/network); I/O-bound services scale concurrency with async event loops or threads, bounded by memory and file descriptors.
- **Likely Follow-Up:** *If you deploy across 3 Availability Zones, how do you size for an entire AZ outage?* Answer: Provision at least $1.5\times$ normal peak capacity (e.g., 10 servers per AZ = 30 total, so losing 1 AZ leaves 20 servers to handle peak).
- **Common Trap:** Sizing servers for *average* QPS instead of *peak* QPS + failure headroom.
</details>

<details>
<summary>7. [Advanced] Why do Jeff Dean's latency numbers matter when choosing between in-memory, SSD, and network calls?</summary>

- **Concise Answer (2–5 sentences):** Knowing orders of magnitude—RAM (~100 ns) is 1,000x faster than SSD (~100 µs), which is 100x faster than disk seek (~10 ms), and cross-region RTT (~100 ms) is 200x slower than same-AZ RPC (~0.5 ms)—lets you immediately spot when a design's latency budget is physically impossible.
- **Go Deeper:** For example, if a user request makes 10 sequential cross-region RPCs at 80 ms each, minimum latency is 800 ms regardless of how fast your CPU or Redis is.
- **Likely Follow-Up:** *How do you cut cross-region latency for global users?* Answer: Edge CDNs, multi-region read replicas, and async cross-region replication.
- **Common Trap:** Designing a synchronous multi-region consensus write and promising "<10 ms p99 latency globally."
</details>

<details>
<summary>8. [Advanced] When is back-of-the-envelope estimation misleading, and what should you watch out for?</summary>

- **Concise Answer (2–5 sentences):** BOE estimation assumes roughly uniform traffic and average payload sizes, which breaks down under extreme **skew** (one viral celebrity post generating 80% of traffic), **micro-bursts** (100,000 users clicking at 12:00:00 sharp), or **fan-out amplification** (one post by a user with 10M followers).
- **Go Deeper:** Always ask: *"What is the worst-case skew or fan-out?"* A system averaging 1,000 QPS might see 50,000 QPS in a single 1-second flash-sale spike.
- **Likely Follow-Up:** *How do you handle a 50x 1-second micro-burst?* Answer: Edge rate limiting, CDN caching, and message queues for writes.
- **Common Trap:** Treating "daily average QPS" as if traffic arrives smoothly every second of the day.
</details>

---

## 13. Practice Problems with Solutions

1. **Problem:** A chat app has 50M DAU. Each user sends 40 messages/day (average 100 bytes/message). Estimate: (a) Avg & Peak (3x) Write QPS, (b) Daily & 5-year message storage, (c) Ingress bandwidth at peak.
   - **Solution:**
     - (a) Daily messages = $50\text{M} \times 40 = 2 \times 10^9$. Avg QPS = $2 \times 10^9 / 10^5 = 20{,}000\text{ QPS}$. Peak QPS = $60{,}000\text{ QPS}$.
     - (b) Daily storage = $2 \times 10^9 \times 100\text{ B} = 200\text{ GB/day}$. 5 years = $200\text{ GB} \times 1{,}825 \approx 365\text{ TB}$ raw (~1 PB with 3x replication).
     - (c) Peak ingress = $60{,}000 \times 100\text{ B} = 6\text{ MB/s} = 48\text{ Mbps}$ (tiny bandwidth, huge QPS/storage!).

2. **Problem:** A video platform serves 10M video views/day, average video streamed = 50 MB. What is the average egress bandwidth in Gbps?
   - **Solution:**
     - Daily egress = $10^7 \times 50\text{ MB} = 5 \times 10^8\text{ MB} = 500\text{ TB/day}$.
     - Avg Bytes/s = $5 \times 10^{14}\text{ B} / 10^5\text{ s} = 5 \times 10^9\text{ B/s} = 5\text{ GB/s}$.
     - Avg Gbps = $5 \times 8 = \mathbf{40\text{ Gbps}}$ (peak ~120 Gbps -> CDN edge caching essential).

---

## 14. Further Reading
- [Latency Numbers Every Programmer Should Know (Interactive)](https://colin-scott.github.io/personal_website/research/interactive_latency.html)
- [System Design Primer — Powers of Two & Back-of-the-Envelope](https://github.com/donnemartin/system-design-primer#powers-of-two)
- [ByteByteGo — Back-of-the-Envelope Estimation Guide](https://bytebytego.com/courses/system-design-interview/back-of-the-envelope-estimation)

---
**Navigation:** [Previous: Rate Limiting](./07-rate-limiting.md) | [Module Index](./README.md) | [Next: Reliability & Observability](./09-reliability-and-observability.md)
