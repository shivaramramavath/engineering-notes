# 00 — Numbers Every Engineer Should Know (2020–2026)

> Modern hardware, network, LLM inference, availability, and data-size reference numbers for back-of-the-envelope design.

---

## 1. Latency Numbers (Modern Hardware 2020–2026)

*Source baseline: Google SRE Book & modern NVMe/DDR5/LLM benchmarks (`SD_FACTS.md`, verified 2026).*

| Operation | Typical Latency | Human Scale (`1 ns = 1 s`) | Design Implication |
| :--- | :--- | :--- | :--- |
| L1 cache reference | `0.5–0.7 ns` | `~0.6 s` | CPU-local; keep hot loops cache-line friendly (`64 B`) |
| L2 cache reference | `2.5–4 ns` | `~3 s` | Per-core private cache |
| Branch mispredict | `3–8 ns` | `~5 s` | Avoid unpredictable branches in tight parsers |
| L3 cache reference | `8–15 ns` | `~12 s` | Shared across cores; false sharing hurts here |
| Mutex lock / unlock | `17–25 ns` | `~20 s` | Cheap uncontended; collapses under contention |
| DDR5 RAM reference | `70–100 ns` | `~85 s` | ~100x slower than L1; pointer chasing stalls CPU |
| Compress 1 KB (LZ4 / Zstd) | `1–3 us` | `~30 min` | Worth it before network/disk I/O |
| NVMe 4 KB random read | `20–150 us` | `~1 day` | ~1,000x slower than RAM; ~100x faster than spinning HDD |
| Same-DC network RTT | `500 us` (`0.5 ms`) | `~6 days` | Microservice hop budget baseline |
| NVMe 1 MB sequential read | `~1 ms` | `~12 days` | Batching sequential reads beats random I/O |
| AWS cross-AZ RTT | `~2 ms` | `~23 days` | Sync multi-AZ DB replication adds `2–4 ms` per write |
| Transatlantic / cross-region RTT | `~150 ms` | `~4.7 years` | Never do chatty sync RPCs cross-region |
| **LLM local TTFT** (Time To First Token) | `~75 ms` | `~2.4 years` | Edge / dedicated GPU inference |
| **LLM hosted TTFT** | `250–1,000 ms` | `8–32 years` | Must stream via SSE; never block sync HTTP threads |
| **LLM inter-token latency** | `15–20 ms / token` | `~6 months / token` | `50–65 tok/s`; 500 tokens takes `7.5–10 s` |

---

## 2. Scale Intuition & Latency Hierarchy

```mermaid
flowchart LR
    CPU["CPU L1/L2/L3<br/>0.5 - 15 ns"] --> RAM["DDR5 RAM<br/>70 - 100 ns"]
    RAM --> NVMe["NVMe 4KB Random<br/>20 - 150 us"]
    NVMe --> DC["Same-DC RTT<br/>0.5 ms"]
    DC --> AZ["Cross-AZ RTT<br/>2 ms"]
    AZ --> WAN["Cross-Region RTT<br/>150 ms"]
    WAN --> LLM["Hosted LLM TTFT<br/>250 - 1000 ms"]
```
*Legend: Each step jumps roughly 10x–1,000x in latency; crossing a network or LLM boundary dominates CPU cost.*

---

## 3. Data Size, Throughput & Availability Nines

### Powers of 10 & Time Conversions
| Metric | Value | Rule of Thumb |
| :--- | :--- | :--- |
| Seconds in a day | `86,400 s` | Use `10^5` (`100,000`) for quick QPS math |
| Seconds in a month (`30 d`) | `2,592,000 s` | `~2.6M s` (`1M req/mo ≈ 0.38 QPS`) |
| Seconds in a year (`365.25 d`) | `31,557,600 s` | `~3.15 x 10^7 s` |
| `1 KB` / `1 MB` / `1 GB` / `1 TB` / `1 PB` | `10^3` / `10^6` / `10^9` / `10^{12}` / `10^{15}` B | `1 Gbps = 125 MB/s` |
| Typical single-node Redis throughput | `~100K ops/s` | CPU-bound on single thread (or I/O threads) |
| Typical single-node PostgreSQL writes | `~5K–15K TPS` | Depends on WAL sync, indexes, row size |
| Typical single-node NVMe bandwidth | `3–7 GB/s` seq | Network NIC (`10–100 Gbps`) often bottlenecks first |

### Availability "Nines" Table
| Availability | Downtime / Year | Downtime / Month | Downtime / Day | Typical Architecture |
| :--- | :--- | :--- | :--- | :--- |
| `99%` (2 nines) | `87.66 hours` | `7.30 hours` | `14.40 min` | Single instance, manual recovery |
| `99.9%` (3 nines) | `8.77 hours` | `43.83 min` | `86.40 s` | Multi-AZ stateless + managed primary/replica |
| `99.95%` | `4.38 hours` | `21.91 min` | `43.20 s` | Automated failover + health-checked LB |
| `99.99%` (4 nines) | `52.60 min` | `4.38 min` | `8.64 s` | Active-active multi-AZ + automated degradation |
| `99.999%` (5 nines) | `5.26 min` | `26.3 s` | `0.86 s` | Multi-region active-active + zero-downtime deploys |

---

## 4. Tail Latency & 10x–100x Spike Behavior

| Scenario | What Happens to Latency Numbers | Mitigation |
| :--- | :--- | :--- |
| **10x Load (Queueing)** | Little's Law (`L = lambda * W`) saturates thread/connection pools; p99 jumps from `5 ms` to `500+ ms` | Bounded queues, backpressure, autoscaling ahead of saturation (`< 70%` CPU/pool) |
| **100x Viral Spike / Flash Crowd** | Cache miss storm turns `100 ns` RAM / `0.5 ms` Redis hits into `20 ms+` DB queries; DB connection pool exhausts | Singleflight / request coalescing, stale-while-revalidate, edge CDN caching |
| **Fan-out Amplification** | A page calling `N = 50` services in parallel at `p99 = 10 ms` sees `1 - 0.99^50 = 39.5%` chance of a slow response | Hedged requests (at p95), aggressive per-hop timeouts, partial/degraded responses |
| **Retry Storm** | `100 ms` timeout + 3 retries = `4x` traffic amplification onto an already saturated cross-AZ link | Exponential backoff + full jitter, retry budgets (`<= 10%` of requests), circuit breakers |
| **LLM Streaming Spike** | `500 ms` TTFT + `10 s` stream holds open connections; 100x spike exhausts file descriptors & GPU KV-cache | Token-bucket admission control, semantic/prompt caching, shed non-critical inference |

---

## 5. Quick Failure-Mode Checklist
- **Forgot cross-AZ RTT (`2 ms`)?** Synchronous 20-hop microservice chains add `40 ms` before any compute.
- **Treated HDD/NVMe/RAM as equal?** A single unindexed DB scan (`100 ms+`) equals `1,000,000` RAM lookups.
- **Blocked worker threads on LLM `10 s` streams?** Use async I/O + SSE/WebSockets; size FDs by `QPS * 10 s`.

---

**Navigation:** [Previous: Module 13 Interview](../13-interview/README.md) | [Module Index](./README.md) | [Next: 01 Capacity Estimation Formulas](./01-capacity-estimation-formulas.md)
