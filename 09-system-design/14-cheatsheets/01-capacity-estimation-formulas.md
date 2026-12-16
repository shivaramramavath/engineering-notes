# 01 — Capacity Estimation Formulas

> 5-minute back-of-the-envelope formulas for QPS, concurrency, storage, bandwidth, shards, and probabilistic data structures.

---

## 1. Core Traffic & Concurrency Formulas

| Metric | Formula | Example (`10M DAU`, `20 req/day`, `10:1 R:W`) |
| :--- | :--- | :--- |
| **Average QPS** | `(DAU * req_per_day) / 86,400` (use `10^5` for fast math) | `(10^7 * 20) / 10^5 = 2,000 QPS` |
| **Read / Write QPS** | `QPS_read = QPS * R/(R+W)`, `QPS_write = QPS * W/(R+W)` | `~1,818 read QPS`, `~182 write QPS` |
| **Peak QPS** | `Avg_QPS * Peak_Factor` (`3x–5x` daily; `10x–100x` viral) | `2,000 * 5 = 10,000 QPS` (daily peak) |
| **Concurrency (`L`)** | **Little's Law:** `L = lambda * W` (QPS * avg latency in sec) | `10,000 QPS * 0.05 s = 500` concurrent reqs |
| **Server / Pod Count** | `ceil(Peak_QPS / QPS_per_pod)` * `1.3` (headroom) | `ceil(10,000 / 1,000) * 1.3 = 13 pods` |

---

## 2. Storage, Bandwidth & Sharding Formulas

| Metric | Formula | Example |
| :--- | :--- | :--- |
| **Daily Storage** | `Writes_per_day * Payload_bytes * Replication_factor` | `20M * 1 KB * 3 = 60 GB/day` |
| **5-Year Storage** | `Daily_storage * 365 * 5 * (1 + index_overhead)` | `60 GB * 1,825 * 1.2 ≈ 131 TB` |
| **Ingress / Egress BW** | `Peak_QPS * Avg_payload_bytes * 8` (bits/sec) | `10,000 * 2 KB * 8 = 160 Mbps` |
| **Cache Memory (80/20)** | `0.20 * Daily_active_data` (or `Hot_items * Item_bytes`) | `0.20 * 20 GB = 4 GB` (fits in 1 Redis node) |
| **DB Shard Count** | `max(Total_storage / Shard_cap, Peak_Write_QPS / Shard_TPS)` | `max(131 TB / 2 TB, 1,820 / 5,000) = 66 shards` |

---

## 3. Probabilistic Data Structures (Exact Bounds)

| Structure | Use Case | Space Formula | Verified Bounds |
| :--- | :--- | :--- | :--- |
| **Bloom Filter** | Set membership (no false negatives) | `m/n = -ln(p) / (ln 2)^2`, `k = (m/n) ln 2` | `p = 1%` -> `9.59 bits/item`, `k = 7`<br>`p = 0.1%` -> `14.38 bits/item`, `k = 10` |
| **HyperLogLog (HLL)** | Approximate `COUNT(DISTINCT)` | `m = 2^b` registers (~6 bits each) | `b = 12` (`4,096` regs, `~3 KB`) -> `1.62%` std err<br>`b = 14` (`16,384` regs, `~12 KB`) -> `0.81%` std err |
| **Count-Min Sketch** | Heavy hitters / top-K frequency | `w = ceil(e / eps)`, `d = ceil(ln(1/delta))` | `eps = 0.001, delta = 0.01` -> `2,719 x 5` counters |

---

## 4. Estimation Decision Flow

```mermaid
flowchart TD
    A["1. State DAU & req/user/day"] --> B["2. Avg QPS = DAU*req / 10^5"]
    B --> C["3. Peak QPS = Avg * 3x..10x"]
    C --> D["4. Spike QPS = Avg * 10x..100x"]
    D --> E["5. Storage = Writes * Size * RF * Years"]
    E --> F["6. Bandwidth = Peak_QPS * Size * 8"]
    F --> G["7. Shards = max(Storage/Cap, Write_QPS/TPS)"]
```
*Legend: Always round to powers of 10, carry units at every step, and size stateless tiers for 10x–100x spikes separately from durable storage.*

---

## 5. Behavior Under 10x and 100x Unexpected Traffic

| Load Multiplier | What Breaks First in Capacity Math | Adjustment Rule |
| :--- | :--- | :--- |
| **10x Spike** | Little's Law (`L = lambda * W`) if `W` also rises 5x due to contention -> `50x` concurrency! | Size connection pools & FDs for `10x lambda * degraded W`, not nominal `W` |
| **100x Viral Spike** | Egress bandwidth & DB read QPS if cache miss rate rises from `1%` to `20%` (`2,000x` DB load) | Never size DB for 100x reads; absorb 99%+ at CDN/Redis + shed non-critical writes |
| **Retry Storm** | Effective `lambda` becomes `lambda * (1 + retries)` | Cap retry budget at `<= 10%` of normal traffic; fail fast at edge |

---

## 6. Quick Failure-Mode Checklist
- **Divided by `86,400` in head and slipped a zero?** Use `10^5` (`~15%` conservative).
- **Forgot replication factor (`RF = 3`) & index overhead (`20%`)?** Storage will be 3.6x higher than raw payload math.
- **Sized shards only by storage, ignoring write TPS?** Hot write workloads bottleneck on IOPS/locks long before disk fills.

---

**Navigation:** [Previous: 00 Numbers Every Engineer Should Know](./00-numbers-every-engineer-should-know.md) | [Module Index](./README.md) | [Next: 02 Database Selection Decision Tree](./02-database-selection-decision-tree.md)
