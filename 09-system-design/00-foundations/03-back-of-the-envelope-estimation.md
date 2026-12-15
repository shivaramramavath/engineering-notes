# Back-of-the-Envelope Estimation

> Order-of-magnitude capacity math for QPS, peak multipliers, storage, network bandwidth, shard counts, and concurrency (Little's Law)—completed in under 4 minutes to justify every architectural decision.

| Metadata | Value |
| :--- | :--- |
| **Category** | Foundations |
| **Level** | Intermediate |
| **Prerequisites** | [Functional vs Non-Functional Requirements](./02-functional-vs-non-functional-requirements.md) |
| **Time to Read** | 25–30 minutes |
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

- **Plain-English Definition:** Back-of-the-envelope (BOTE) estimation is quick, unit-checked arithmetic using powers of 10 to estimate **traffic (QPS)**, **peak load**, **storage**, **bandwidth**, **cache size**, **shard count**, and **concurrency** before choosing technologies.
- **Why It Exists:** You cannot choose between a single PostgreSQL instance, a Redis cache, or a 30-shard Cassandra cluster without knowing whether your workload is `100 QPS` or `100,000 QPS`, and whether 5-year storage is `500 GB` or `500 TB`.
- **Golden Rule:** Aim for **order-of-magnitude accuracy** (within 2x), not 4-decimal precision. Round `86,400 seconds/day` to `10^5` (`100,000`) during live whiteboarding when speed matters, and use exact `86,400` when verifying.

---

## 2. Intuition & Mental Model

Every system is constrained by **five physical budgets**:
1. **CPU / Compute Budget (QPS):** How many requests/sec hit our servers?
2. **Disk / Storage Budget (TB):** How many bytes accumulate over 5 years (including replication & indexes)?
3. **Memory / Cache Budget (GB):** How much RAM holds the hot 20% working set (or 1 day of hot keys)?
4. **Network / Bandwidth Budget (Mbps / Gbps):** How many bits/sec cross the NIC, LB, and cloud egress?
5. **Concurrency Budget (Little's Law, $L = \lambda W$):** How many threads, sockets, and DB connections are held open simultaneously?

### Essential Powers-of-10 Cheat Sheet

| Quantity | Exact / Engineering Approximation | Mental Shortcut |
| :--- | :--- | :--- |
| **Seconds per day** | `86,400` | `~10^5` (`100,000`) |
| **Seconds per month (30d)** | `2,592,000` | `~2.5 x 10^6` |
| **Seconds per year (365d)** | `31,536,000` | `~3 x 10^7` |
| **1 Million requests/day** | `10^6 / 86,400 = 11.57 QPS` | `~10–12 QPS` |
| **10^3 / 10^6 / 10^9 / 10^12 bytes** | `KB / MB / GB / TB` (decimal) | `KiB / MiB / GiB / TiB` (base-2) |

---

## 3. How It Works Inside

Follow this 5-step pipeline for any system:

```mermaid
flowchart LR
    A["1. Assumptions (DAU, R:W, Payload)"] --> B["2. Avg & Peak QPS (3x-10x)"]
    B --> C["3. 5-Year Storage (+3x Repl)"]
    B --> D["4. Bandwidth (Ingress/Egress)"]
    C --> E["5. Shards = max(Storage, QPS)"]
    B --> E
```

*Legend:* Always compute both **storage-bound** and **QPS-bound** shard counts and take the maximum.

1. **State Assumptions Explicitly:** DAU, actions per user per day, read:write ratio, average record size, and peak multiplier (`3x` daily diurnal peak; `10x–100x` flash/viral spike).
2. **Compute Average & Peak QPS:**
   $$\text{Avg QPS} = \frac{\text{DAU} \times \text{Actions/Day}}{86{,}400}, \quad \text{Peak QPS} = \text{Avg QPS} \times \text{Peak Factor}$$
3. **Compute 5-Year Storage:**
   $$\text{Storage} = \text{Writes/Day} \times 365 \times 5 \times \text{Record Bytes} \times \text{Replication Factor}$$
4. **Compute Bandwidth (in bits/sec!):**
   $$\text{Bandwidth (bps)} = \text{QPS} \times \text{Payload Bytes} \times 8$$
5. **Compute Shard Count & Concurrency:**
   $$\text{Shards} = \max\left(\frac{\text{Total Storage}}{\text{Max Storage/Shard}}, \frac{\text{Peak QPS}}{\text{Max QPS/Shard}}\right), \quad L = \lambda \times W$$

---

## 4. Worked Math / Estimation / Simulation

Let's size a **URL Shortener / Social Link Service** *(all figures verified via Python in `E:\Learning\SD-scratch\sim_results.json` and scratch verification)*:

### Assumptions
- **DAU:** `10,000,000` (`10M`)
- **Writes:** `2` per user/day (`20M` writes/day) | **Reads:** `20` per user/day (`200M` reads/day, `10:1` read:write)
- **Payload sizes:** `500 bytes` per stored record; `1,000 bytes` (`1 KB`) per read response
- **Retention:** `5 years` with `3x` replication
- **Single-shard limits (illustrative):** `2 TB` max storage or `5,000` max QPS

### Step-by-Step Results

| Metric | Formula | Exact Verified Result | Rounded Mental Check |
| :--- | :--- | :--- | :--- |
| **Avg Write QPS** | `20,000,000 / 86,400` | **`231.5 QPS`** | `~200–250 QPS` |
| **Avg Read QPS** | `200,000,000 / 86,400` | **`2,314.8 QPS`** | `~2,000–2,300 QPS` |
| **3x Diurnal Peak Read QPS** | `2,314.8 x 3` | **`6,944.4 QPS`** | `~7,000 QPS` |
| **10x Spike Read QPS** | `2,314.8 x 10` | **`23,148.1 QPS`** | `~23,000 QPS` |
| **100x Viral Spike Read QPS** | `2,314.8 x 100` | **`231,481.5 QPS`** | `~230,000 QPS` |
| **5-Year Records** | `20M x 365 x 5` | **`36,500,000,000` (36.5B)** | `~36.5B rows` |
| **5-Year Raw Storage** | `36.5B x 500 B` | **`18.25 TB`** (`16.60 TiB`) | `~18 TB` |
| **5-Year Replicated Storage (3x)** | `18.25 TB x 3` | **`54.75 TB`** | `~55 TB` |
| **Shards (Storage-bound)** | `54.75 TB / 2 TB` | **`27.4` -> `28 shards`** | `~28 shards` |
| **Shards (10x QPS-bound)** | `23,148.1 / 5,000` | **`4.6` -> `5 shards`** | `~5 shards` |
| **Final Shard Count** | `max(28, 5)` | **`28 shards`** (storage-bound) | `~28–32 shards` |
| **Avg Ingress Bandwidth** | `231.5 x 500 B x 8` | **`0.93 Mbps`** | `~1 Mbps` |
| **Avg Egress Bandwidth** | `2,314.8 x 1 KB x 8` | **`18.52 Mbps`** | `~20 Mbps` |
| **10x Spike Egress** | `23,148.1 x 1 KB x 8` | **`185.19 Mbps`** | `~200 Mbps` |
| **100x Viral Egress** | `231,481.5 x 1 KB x 8` | **`1.85 Gbps`** | `~2 Gbps` |

### Little's Law ($L = \lambda W$) — Why Latency Multiplies Concurrency
*(Verified in `E:\Learning\SD-scratch\sim_results.json`)*
- At **3x peak** ($\lambda = 6{,}944.4$ req/s):
  - Normal `10 ms` ($W = 0.010$ s) response -> $L = 69.4$ concurrent in-flight requests.
  - Degraded `200 ms` ($W = 0.200$ s) DB slowdown -> $L = 1{,}388.9$ concurrent in-flight requests (**20x more** threads/connections!).
- At **10x spike** ($\lambda = 23{,}148.1$ req/s) + `200 ms` slowdown -> $L = 4{,}629.6$ concurrent connections, enough to exhaust default DB connection pools!

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)

- **1x (`~2.3k` read QPS, `231` write QPS):** A single primary DB + 1 read replica + small Redis cache handles this comfortably. Storage grows ~`3.65 TB/yr` raw, so no immediate sharding needed on day 1.
- **10x (`~23k` read QPS, `2.3k` write QPS):** Read QPS exceeds a single DB node; you add a **CDN / Redis cache** (offloading 80–90% of reads) and **read replicas**. Egress hits `~185 Mbps` (well within 1–10 Gbps NICs).
- **100x (`~231k` read QPS, `23k` write QPS):** Writes (`23k/s`) exceed a single primary DB's write IOPS; you **must shard writes** across multiple primaries, serve hot reads from **edge CDN + multi-node Redis cluster**, and shed excess load before `L = λW` exhausts connection pools.

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Designing for Average QPS** | System crashes every evening at peak | Provisioned for `2.3k` avg instead of `7k–23k` peak | Always size compute/cache for **3x–10x peak** |
| **Bytes vs Bits Confusion** | Underestimated network NICs by `8x` | Forgot `x 8` when converting `MB/s` to `Mbps` | Always write units explicitly (`B` vs `b`) |
| **Latency-Induced Pool Exhaustion** | `502`/`504` errors even though QPS didn't change | Little's Law: `W` jumped 20x, so `L` jumped 20x | Strict timeouts, connection pool caps, circuit breakers |
| **Hot-Key Skew on Shards** | 1 of 28 shards at 100% CPU while 27 are idle | Viral URL sends `50k QPS` to a single shard | Cache hot keys in Redis/CDN + local in-process LRU |

---

## 7. Trade-Offs & Alternatives

| Estimation Style | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **Quick Powers-of-10 (`10^5` s/day)** | Finished in 2–3 minutes; zero arithmetic errors under pressure | ~15% off from `86,400` | Live 45-min whiteboard interviews |
| **Exact Spreadsheet / Python Model** | Exact capacity, cost, and shard sizing | Slower; false sense of precision if assumptions are guesses | Production capacity planning & FinOps budgets |
| **Load Testing + Empirical Profiling** | Captures real GC, lock, and serialization overhead | Requires built system; cannot do before designing | Validating an architecture before 10x launch |

---

## 8. When to Use (and When NOT to Use)

- **Always run BOTE estimation** in Step 2 of every system design interview and every new production RFC.
- **Do NOT obsess over 3 significant digits** (e.g., arguing `231.5` vs `250` QPS) when your DAU assumption (`10M`) is itself a rough estimate—spend that time on the architecture.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] How do you convert 100 Million Daily Active Users (DAU) into average QPS in 10 seconds?</summary>

- **Concise Answer:** Multiply DAU by actions/user/day, then divide by `10^5` (`100,000` seconds/day). At `2` actions/day: `200M / 10^5 = 2,000 QPS` (exact: `2,315 QPS`).
- **Go Deeper:** Then immediately multiply by `3x` for normal daily peak (`~6,000–7,000 QPS`) and `10x` for spike headroom (`~20,000 QPS`).
- **Common Trap:** Dividing by `24` (getting requests/hour) or forgetting to convert minutes/seconds.
</details>

<details>
<summary>2. [Basic] Why do we multiply raw 5-year storage by 3x (or more) when sizing disks?</summary>

- **Concise Answer:** For high availability and durability, databases store at least 3 replicas (1 primary + 2 replicas/standbys), plus B-tree/secondary indexes and WAL logs add 20–50% overhead.
- **Go Deeper:** You also need 20–30% disk headroom so compaction (LSM-trees) and vacuuming (PostgreSQL) don't stall at 100% disk full.
- **Common Trap:** Sizing disk capacity for 1x raw payload bytes only.
</details>

<details>
<summary>3. [Intermediate] How do you decide how many database shards you need?</summary>

- **Concise Answer:** Compute shards needed for **storage** (`Total TB / Max TB per shard`) and shards needed for **throughput** (`Peak QPS / Max QPS per shard`), then take the **maximum** of the two.
- **Go Deeper:** In our worked example, storage required `28` shards while 10x QPS only required `5` shards—so storage was the binding constraint. For a high-QPS, tiny-state cache, QPS is the binding constraint.
- **Common Trap:** Sharding only by storage and discovering a single shard's CPU saturates under QPS.
</details>

<details>
<summary>4. [Intermediate] Explain Little's Law ($L = \lambda W$) and how it causes outages during slowdowns.</summary>

- **Concise Answer:** `L` (average concurrent requests in a system) equals `λ` (arrival rate) times `W` (average response time). If `W` jumps 20x from `10 ms` to `200 ms` due to a slow query, `L` jumps 20x even at constant traffic.
- **Go Deeper:** That 20x jump in concurrent requests exhausts worker threads, DB connection pools, and memory, causing cascading timeouts.
- **Common Trap:** Assuming concurrency only rises when incoming QPS (`λ`) rises.
</details>

<details>
<summary>5. [Advanced] How do you estimate cache memory (RAM) for a 200M reads/day service?</summary>

- **Concise Answer:** Apply the **80/20 rule (Pareto / Zipf)**: caching the hottest 20% of daily unique objects (or 1 day of active keys) typically yields 70–85%+ hit rates.
- **Go Deeper:** If `20M` unique URLs are accessed/day at `500 B` each, 20% = `4M` URLs x `500 B` = `2 GB` (plus ~2x Redis/allocator overhead = `~4 GB` RAM—easily fits on a single Redis node!).
- **Common Trap:** Trying to cache 100% of 5-year historical data (`18 TB`) in RAM.
</details>

---

## 10. Further Reading
- [CS System Design Fundamentals — Back-of-the-Envelope Estimation](../../07-cs-fundamentals/system-design-fundamentals/08-back-of-the-envelope-estimation.md)
- [Google SRE Book — Overload & Little's Law](https://sre.google/sre-book/handling-overload/)

---

**Navigation:** [Prev: Functional vs Non-Functional Requirements](./02-functional-vs-non-functional-requirements.md) | [Module Index](./README.md) | [Next: Numbers Every Engineer Should Know](./04-numbers-every-engineer-should-know.md)
