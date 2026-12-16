# Unique ID Generator — Snowflake & UUIDv7 (Classic System Design Problem)

> Design a distributed, zero-coordination unique ID generator capable of `1M IDs/sec` baseline and `100M IDs/sec` burst, producing time-ordered (`k`-sortable) 64-bit Snowflake or 128-bit UUIDv7 IDs that avoid database B-tree page splits and survive NTP clock skew.

| Metadata | Value |
| :--- | :--- |
| **Type** | Classic Design Problem |
| **Level** | Intermediate |
| **Prerequisites** | [Distributed Systems & Clocks](../04-distributed-systems-theory/README.md), [Data Storage & B-Trees](../02-data-storage/README.md) |
| **Time to Read** | 25–30 minutes |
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
1. **Global Uniqueness:** Zero collisions across all regions, data centers, and restarts.
2. **Time-Ordered (`k`-Sortable):** Roughly monotonically increasing by creation time so database inserts append to the right-hand edge of B-trees and support cursor pagination (`WHERE id > last_id`).
3. **Zero Central Bottleneck:** Applications generate IDs locally or via a stateless/ephemeral sidecar without a per-ID network lock.

### Non-Functional Requirements
- **Throughput:** `1M IDs/sec` baseline, `10M IDs/sec` at 10x, `100M IDs/sec` at 100x.
- **Latency:** `< 1 ms` (`p99`) for RPC service, or `< 100 ns` for in-process library/sidecar.
- **Bit Budget:** Support both **64-bit integers** (Snowflake — compact for FKs/indexes) and **128-bit UUIDv7** (RFC 9562 — zero worker-ID coordination).
- **Clock Safety:** Must never emit duplicate IDs if NTP steps the system clock backward.

### Key Clarifying Questions to Ask
- *Must IDs fit in a signed 64-bit integer (`BIGINT`) or is 128-bit (`UUID`) allowed?* Legacy SQL schemas and JavaScript (`Number.MAX_SAFE_INTEGER` is `2^53 - 1`, so JS needs strings!) often dictate this.
- *Do IDs need to be unguessable?* Snowflake leaks timestamp and creation rate; UUIDv7 leaks timestamp (`48 bits`) but has `74 bits` of randomness.

---

## 2. Capacity Estimation (Worked Math)

Assumptions: `10B IDs/day` (`~115.7K/s` avg, `1M/s` peak), `5-year` retention, comparing 8-byte Snowflake, 16-byte binary UUIDv7, and 36-byte string UUID.

| Metric | Formula | Value |
| :--- | :--- | :--- |
| **Snowflake Max / Worker / Sec** | `4,096 seq/ms * 1,000 ms/s` | **`4,096,000 IDs/sec`** (~4.1M/s) |
| **Snowflake Max Global (1024 workers)** | `1,024 * 4,096,000` | **`4,194,304,000 IDs/sec`** (~4.19B/s) |
| **Snowflake 41-bit Epoch Lifespan** | `2^41 / (1000 * 86,400 * 365)` | **`69.7 years`** (from custom epoch) |
| **UUIDv7 48-bit Epoch Lifespan** | `2^48 / (1000 * 86,400 * 365)` | **`8,926 years`** (until ~10895 AD) |
| **5-Year ID Storage (10B/day = `1.82e13` IDs)** | `1.825e13 * 8 B` (Snowflake) | **`146.0 TB`** |
| **5-Year ID Storage (16 B UUIDv7)** | `1.825e13 * 16 B` | **`292.0 TB`** |
| **5-Year ID Storage (36 B UUID String)** | `1.825e13 * 36 B` | **`657.0 TB`** (4.5x Snowflake!) |

---

## 3. API Design

| Mode | Interface | Notes |
| :--- | :--- | :--- |
| **In-Process Library (Preferred)** | `next_id() -> int64` / `uuidv7() -> bytes[16]` | Zero network hop (`~50–100 ns`); ideal for 100M/s |
| **gRPC Sidecar / Service** | `GenerateIds(count: int32) -> repeated int64` | Batching (`count=100`) amortizes network RTT |
| **HTTP/REST (Internal)** | `POST /v1/ids/batch?count=100` -> `200 { "ids": ["..."] }` | Return Snowflake as **string** in JSON to avoid JS `2^53` precision loss |

---

## 4. Data Model & Storage Choices

### Bit Layouts

#### A. 64-Bit Snowflake (Twitter / Discord style)
```text
+---+-------------------------------------------+------------+--------------+
| 1 |                  41 bits                  |  10 bits   |   12 bits    |
| 0 |         timestamp_ms (custom epoch)       | worker_id  |   sequence   |
+---+-------------------------------------------+------------+--------------+
  ^                                                   ^             ^
sign=0                                          0..1023 (or     0..4095 per ms
(always +ve)                                    5b DC + 5b node) per worker
```

#### B. 128-Bit UUIDv7 (RFC 9562 — Native in PostgreSQL 18 `uuidv7()`)
```text
+-----------------------------------+-----+----------+-----+---------------------------+
|             48 bits               | 4b  |  12 bits | 2b  |          62 bits          |
|       unix_ts_ms (since 1970)     | 0x7 |  rand_a  | 10b |          rand_b           |
+-----------------------------------+-----+----------+-----+---------------------------+
```
- **Why UUIDv7 over UUIDv4?** UUIDv4 is 100% random, causing **random B-tree page splits**, massive write amplification, and poor buffer-pool hit rates. UUIDv7 is time-ordered like Snowflake **without needing `worker_id` coordination**!

---

## 5. High-Level Architecture & Request Flows

```mermaid
flowchart LR
    App1["App Pod 1 (Local Gen)"] -->|Lease worker_id| Coord["etcd / ZooKeeper"]
    App2["App Pod 2 (Local Gen)"] -->|Lease worker_id| Coord
    App1 -->|Monotonic Clock + Seq| ID1["64-bit Snowflake ID"]
    App3["App Pod 3 (UUIDv7)"] -->|OS CSPRNG + Clock| ID2["128-bit UUIDv7"]
    App1 --> DB[("PostgreSQL 18 / Sharded DB")]
    App3 --> DB
```

*Legend: App pods generate IDs locally in memory. `etcd`/ZooKeeper is only contacted at startup/lease-renewal (never on the per-ID hot path).*

### Startup & Generation Flow (Snowflake)
1. On startup, pod acquires a unique `worker_id` (`0..1023`) via an **ephemeral lease** in `etcd`/ZooKeeper (or derives it from K8s StatefulSet ordinal / VPC IP last 10 bits).
2. Pod reads `CLOCK_MONOTONIC` anchored to `CLOCK_REALTIME` at startup (or tracks `last_ts`).
3. On `next_id()`:
   - If `now_ms == last_ts`: increment `sequence = (sequence + 1) & 0xFFF`. If `sequence == 0` (4,096 IDs exhausted in 1 ms), **spin-wait** until `now_ms > last_ts` (or borrow `1 ms` from future within a small `<= 5 ms` tolerance).
   - If `now_ms < last_ts` (clock stepped backward): **refuse/wait** or switch to a backup `worker_id` bit!

---

## 6. Deep Dives (Hardest Parts)

### A. Handling NTP Clock Skew (Backward Jumps)
NTP slewing/stepping can move `CLOCK_REALTIME` backward, risking duplicate `(ts, worker_id, seq)` tuples.
1. **Anchor to `CLOCK_MONOTONIC`:** Read wall clock once at boot (`boot_wall_ms`), then compute `ts = boot_wall_ms + monotonic_elapsed_ms()`. Monotonic clocks never jump backward; NTP only gently slews rate.
2. **Small Backward Jump (`<= 5 ms`):** Spin-wait until `now_ms >= last_ts`.
3. **Large Backward Jump (`> 5 ms`):** Trigger an alert, mark node unhealthy for new leases, or flip a dedicated **1-bit `clock_epoch` / backup `worker_id`** so generation continues without collisions.

### B. Avoiding B-Tree Page Splits & Write Hotspots
- **UUIDv4 problem:** Inserts scatter across all B-tree leaf pages -> dirty page thrashing -> `2x–5x` IOPS overhead.
- **Snowflake / UUIDv7 trade-off:** Sequential IDs append cleanly to the rightmost B-tree leaf page (`~100%` page fill), *but* in a range-sharded distributed DB (like Spanner/CockroachDB), monotonic keys create a **single-range write hotspot**.
  - *Fix for distributed range-sharded DBs:* Hash-prefix the shard key (`hash(tenant_id) || id`) or place `tenant_id` first in the composite PK `(tenant_id, id)` while keeping `id` time-ordered within each tenant!

### C. Sequence Exhaustion Under 100x Burst
- A single Snowflake worker maxes out at `4,096 IDs/ms` (`4.096M/s`).
- If one hot pod bursts `10,000 IDs` in `1 ms`, spinning for `2.4 ms` adds tail latency.
- **Fix:** Allow **logical timestamp borrowing** (advance `last_ts` by `+1 ms` up to a `10 ms` lookahead budget) or allocate **2–4 `worker_id`s** per high-throughput pod.

---

## 7. The Scaling Path (1x -> 10x -> 100x -> Multi-Region)

| Stage | Throughput | Architecture Changes |
| :--- | :--- | :--- |
| **1x (Baseline)** | `1M IDs/sec` | In-process Snowflake library (10–50 pods) or native DB `uuidv7()`. |
| **10x** | `10M IDs/sec` | Stateless sidecar / in-process generator; `worker_id` leased from `etcd`; batching if remote RPC is used. |
| **100x** | `100M IDs/sec` | **Zero network calls** per ID: pure in-process **UUIDv7** (zero `worker_id` limit!) or Snowflake with `12-bit` worker ID (`4,096` workers) + `10 ms` sequence lookahead. |
| **Multi-Region** | Global | Partition Snowflake `worker_id` by region (`3 bits region_id + 7 bits worker_id` = 8 regions × 128 workers) OR use **UUIDv7** (`62 bits` random per ms = collision-free globally without any region IDs). |

---

## 8. Bottlenecks & Hot Spots

1. **`etcd` / ZooKeeper Lease Storm on Cluster Restart:** All `1,000` pods restart simultaneously and hammer `etcd` for `worker_id`s.
   - *Mitigation:* Use **UUIDv7** (no `etcd` needed) OR derive `worker_id` deterministically from K8s StatefulSet ordinal / pod IP + jittered lease retry.
2. **Thread Contention on `next_id()` Mutex:** Multiple threads in one pod contend on the Snowflake mutex.
   - *Mitigation:* Use **lock-free CAS** (`AtomicU64` packing `(ts, seq)`) or **thread-local sub-sequences**.

---

## 9. Handling Unexpected Traffic (Spikes, Storms & Degradation)

| Scenario | What Breaks First | Mitigation & Graceful Degradation |
| :--- | :--- | :--- |
| **10x Batch Job Burst** | Single worker hits `4,096 IDs/ms` cap, causing `1–5 ms` spin-waits | Enable `<= 10 ms` logical timestamp lookahead or switch to **UUIDv7** (`2^74` IDs/ms!). |
| **100x Traffic + Pod Autoscaling** | `1,024` Snowflake `worker_id` pool exhausted when K8s scales to `2,000` pods | Rebalance bits (`12-bit` worker = `4,096` pods, `10-bit` seq = `1M/s/pod`) or use **UUIDv7** which scales to infinite pods. |
| **NTP Leap Second / Skew** | Clock steps backward; naive generator emits duplicate IDs | Anchor to `CLOCK_MONOTONIC`; spin-wait `<= 5 ms`; fail-safe to secondary `worker_id` on `> 5 ms` jump. |

---

## 10. Failure Scenarios Table

| Failure | Blast Radius | Detection | Automated Recovery |
| :--- | :--- | :--- | :--- |
| **`etcd` Unavailable** | Existing pods keep running; new pods can't get `worker_id` | Lease renewal warning | Existing pods hold long leases (e.g., 24h) + local file cache; fallback to UUIDv7 for new pods. |
| **Worker ID Collision (Split Brain)** | Duplicate IDs possible | Lease fencing token mismatch | `etcd` linearizable lease with TTL; pod stops generating if lease renewal fails before TTL expires. |
| **Clock Jump > 5 ms** | Sequence stall / error | `now_ms < last_ts` counter | Switch to backup `worker_id` or raise readiness probe failure so LB drains pod. |

---

## 11. Consistency & Correctness Choices

- **Uniqueness:** **Strict global uniqueness** (guaranteed by disjoint `(worker_id, ts, seq)` tuples in Snowflake, or `74 bits` CSPRNG per ms in UUIDv7 where birthday collision at `100M/ms` is `< 10^-7`).
- **Ordering:** **Approximate (`k`-sortable) global ordering** (within NTP clock drift `~1–10 ms` across nodes), **strict monotonic ordering** within a single worker.

---

## 12. Security & Abuse Prevention

1. **Information Leakage:** Snowflake IDs expose exact creation timestamp (to the ms) and approximate system throughput (via `sequence`).
   - *Mitigation:* Never expose raw internal Snowflake IDs in public URLs if business volume is sensitive; encrypt/permute with a 64-bit block cipher (e.g., **Feistel / SipHash-derived bijection**) at the API boundary, or use **UUIDv7** (random `74 bits` hides volume).
2. **ID Enumeration:** Sequential Snowflake IDs can be guessed if `worker_id` and `seq` are small. Use UUIDv7 or Feistel-obfuscated IDs for public resource IDs.

---

## 13. Observability & SLOs

| SLI | SLO Target | Alert Threshold |
| :--- | :--- | :--- |
| ID Generation Latency (`p99`) | `<= 1 ms` (RPC) / `< 1 us` (local) | `> 2 ms` (indicates sequence exhaustion spin-wait) |
| Clock Skew Across Fleet | `<= 10 ms` | `> 50 ms` |
| Backward Clock Jump Events | `0` | `>= 1` (page on-call if `> 5 ms`) |

---

## 14. Cost & Efficiency

- **Storage & Index RAM:** Choosing **64-bit Snowflake** (`8 B`) over **36-byte UUID strings** saves **`511 TB`** of raw table + index storage at `10B IDs/day` over 5 years, and keeps **2x–4x more B-tree index pages in RAM**.
- **PostgreSQL 18 Native `uuidv7()`:** Eliminates an entire microservice if IDs are generated at DB insert time, with native 16-byte binary `uuid` storage.

---

## 15. Trade-Offs & Alternatives

| Decision | Chosen Option | Alternative | Why Chosen |
| :--- | :--- | :--- | :--- |
| **64-bit vs 128-bit** | **Snowflake (64-bit)** for FKs/indexes; **UUIDv7 (128-bit)** for zero-coord | UUIDv4 (random 128-bit) | UUIDv4 destroys B-tree locality; Snowflake halves storage; UUIDv7 removes `worker_id` ops. |
| **Coordination** | Startup `etcd` lease (or none for UUIDv7) | DB `AUTO_INCREMENT` / `flickr` ticket server | Ticket server adds a network hop per batch and single-point contention at `100M/s`. |

---

## 16. Curveball Follow-Up Questions

<details>
<summary>1. Why does Snowflake fail in JavaScript / JSON APIs if returned as a raw integer?</summary>

- JavaScript `Number` is IEEE 754 double-precision float with `53 bits` of integer precision (`Number.MAX_SAFE_INTEGER = 9,007,199,254,740,991`). A 64-bit Snowflake ID (`~1.8e18`) silently rounds its lower 10 bits in `JSON.parse()`! Always serialize 64-bit IDs as **JSON strings** (`"id": "184729104729104384"`).
</details>

<details>
<summary>2. How does UUIDv7 guarantee monotonicity within the same millisecond across threads?</summary>

- RFC 9562 defines optional **Method 1/2/3** monotonicity: pack a monotonic counter into the `12-bit rand_a` field (and optionally upper bits of `rand_b`) so IDs generated within the same millisecond on the same host remain strictly sorted.
</details>

<details>
<summary>3. What happens in 69.7 years when Snowflake's 41-bit timestamp overflows?</summary>

- Anchor the custom epoch to your company's launch date (e.g., `2025-01-01`), giving until `2094`. Migration path: expand to `UUIDv7` (8,926-year epoch) or `128-bit` IDs well before year 60.
</details>

<details>
<summary>4. How do you assign `worker_id` in Kubernetes without `etcd`?</summary>

- Use a **StatefulSet** (pods get stable ordinals `0..N-1`), or hash/extract the pod's unique VPC IPv4 address (e.g., in a `/22` subnet, the host bits are 10 bits = `0..1023`, guaranteed unique while the pod holds the IP).
</details>

<details>
<summary>5. If we use Snowflake as the Primary Key in CockroachDB or Spanner, why might write throughput drop?</summary>

- Globally monotonic PKs route **all** inserts to the single rightmost range/tablet, creating a **write hotspot**. Fix by prefixing with a hash/tenant shard (`shard_id || snowflake_id`) or bit-reversing only for the shard prefix.
</details>

---

## 17. Strong vs Weak Interview Answer

| Dimension | Weak Answer | Strong Answer |
| :--- | :--- | :--- |
| **Algorithm** | "Use `UUID.randomUUID()` (UUIDv4) or DB `AUTO_INCREMENT`." | Explains B-tree page-split penalty of UUIDv4, single-DB bottleneck of `AUTO_INCREMENT`, and compares **Snowflake (64-bit)** vs **UUIDv7 (128-bit)**. |
| **Clock Skew** | "Sync clocks with NTP." | Explains NTP backward jumps, anchors to `CLOCK_MONOTONIC`, handles `<= 5 ms` spin-wait vs `> 5 ms` epoch/worker failover. |
| **Scale** | "Put an ID service behind a load balancer." | Generates IDs **in-process** (zero network hop), handles `4,096/ms` exhaustion via lookahead/UUIDv7, and warns about JS `2^53` precision loss. |

---

## 18. Further Reading
- [RFC 9562 — Universally Unique IDentifiers (UUIDs: UUIDv7)](https://datatracker.ietf.org/doc/html/rfc9562)
- [PostgreSQL 18 Release Notes — Native `uuidv7()`](https://www.postgresql.org/docs/18/functions-uuid.html)
- [Twitter Engineering — Announcing Snowflake (2010)](https://blog.x.com/engineering/en_us/a/2010/announcing-snowflake)

---

**Navigation:** [Prev: 01 Distributed Rate Limiter](./01-rate-limiter-distributed.md) | [Module Index](./README.md) | [Next: 03 Distributed Key-Value Store](./03-key-value-store-distributed.md)
