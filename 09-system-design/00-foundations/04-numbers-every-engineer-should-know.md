# Numbers Every Engineer Should Know

> Hardware, network, and LLM serving latency orders of magnitude (2020–2026) that govern whether a system design hits its SLA or collapses under tail latency.

| Metadata | Value |
| :--- | :--- |
| **Category** | Foundations |
| **Level** | Beginner |
| **Prerequisites** | [Back-of-the-Envelope Estimation](./03-back-of-the-envelope-estimation.md) |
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
- **Plain-English Definition:** A compact reference table of modern (2020–2026) CPU, memory, NVMe storage, datacenter/WAN network, and LLM inference latencies—originally popularized by Jeff Dean and Peter Norvig and updated for DDR5, PCIe Gen4/Gen5 NVMe, cloud cross-AZ networking, and generative AI workloads.
- **Why It Exists:** In system design, orders of magnitude decide architecture. Reading 1 MB sequentially from NVMe (~1 ms) is ~10,000x slower than reading from DDR5 RAM (~100 ns), and a transatlantic round-trip (~150 ms) is ~300x slower than a same-datacenter round-trip (~500 us). Without these anchors, engineers routinely design chatty RPC graphs or N+1 database loops that are mathematically impossible to serve within a 50 ms p99 budget.

---

## 2. Intuition & Mental Model
Human brains struggle to feel the difference between nanoseconds, microseconds, and milliseconds. Scaling **1 nanosecond = 1 second** maps computer time onto human intuition:

| Operation | Modern Hardware Latency (2020–2026) | Human Scale (`1 ns = 1 s`) | Intuitive Equivalent |
| :--- | :--- | :--- | :--- |
| **L1 cache reference** | `0.5–0.7 ns` | `0.5–0.7 s` | A single heartbeat |
| **L2 cache reference** | `2.5–4 ns` | `2.5–4 s` | Taking a deep breath |
| **Branch mispredict** | `3–8 ns` | `3–8 s` | Checking your watch |
| **L3 cache reference** | `8–15 ns` | `8–15 s` | Tying a shoelace |
| **Mutex lock/unlock** | `17–25 ns` | `17–25 s` | Crossing a street |
| **DDR5 RAM reference** | `70–100 ns` | `~1.4 min` (at 85 ns) | Brewing a quick espresso |
| **NVMe 4 KB random read** | `20–150 us` | `~13.9 hr` (at 50 us) | A full night's sleep + commute |
| **Same-DC network RTT** | `500 us` | `5.8 days` | A workweek |
| **NVMe 1 MB sequential read** | `1 ms` | `11.6 days` | Nearly two weeks |
| **AWS cross-AZ RTT** | `~2 ms` | `23.1 days` | Almost a month |
| **LLM local TTFT** | `~75 ms` | `2.4 years` | A master's degree |
| **Transatlantic RTT** | `~150 ms` | `4.8 years` | An Olympic cycle |
| **LLM hosted TTFT** | `250–1000 ms` | `15.8 years` (at 500 ms) | Raising a child to high school |

> **Core Invariant:** Every boundary you cross (CPU cache $\rightarrow$ RAM $\rightarrow$ NVMe $\rightarrow$ Same-AZ $\rightarrow$ Cross-AZ $\rightarrow$ WAN $\rightarrow$ GPU/LLM) jumps latency by **10x to 1,000x**. Good architectures push hot paths up the hierarchy and keep cold paths asynchronous.

---

## 3. How It Works Inside
Every user-facing request accumulates latency across a **critical path** of serial hops. Parallel hops only cost `max(latencies)`, whereas serial hops add `sum(latencies)`.

```mermaid
flowchart LR
    C[Client] -->|150 ms WAN RTT| E[Edge / CDN]
    E -->|2 ms Cross-AZ| A[API Gateway]
    A -->|0.5 ms Same-DC| S[Service]
    S -->|0.5 ms Same-DC| R[Redis RAM Cache]
    S -->|2 ms Cross-AZ + 0.1 ms NVMe| D[Primary DB]
```
*Legend: Typical web request critical path. Notice how a single WAN hop dominates same-DC hops, while N+1 serial DB calls quickly compound cross-AZ and NVMe latencies.*

### Baseline Hardware & Serving Table (2020–2026)
From [SD_FACTS.md](../SD_FACTS.md) (citing [Google SRE](https://sre.google/) and modern hardware measurements):

| Layer | Operation | Latency | Notes |
| :--- | :--- | :--- | :--- |
| **CPU** | L1 / L2 / L3 cache | `0.5–0.7 ns` / `2.5–4 ns` / `8–15 ns` | Cache-line (64 B) locality matters for tight loops |
| **CPU** | Branch mispredict / Mutex | `3–8 ns` / `17–25 ns` | Uncontended mutex; contended locks stall cores |
| **Memory** | DDR5 RAM access | `70–100 ns` | ~100x slower than L1; pointer chasing stalls CPU |
| **Storage** | NVMe 4 KB random read | `20–150 us` | ~1,000x faster than spinning HDD (`~5–10 ms`) |
| **Storage** | NVMe 1 MB sequential read | `~1 ms` | Sequential I/O + AIO (`io_uring`) maximizes throughput |
| **Network** | Same-DC RTT | `~500 us` | Intra-AZ VPC traffic |
| **Network** | Cloud cross-AZ RTT | `~2 ms` | High availability zones; synchronous quorum writes pay this |
| **Network** | Transatlantic RTT | `~150 ms` | Bounded by speed of light in fiber (~200,000 km/s) |
| **LLM** | Time to First Token (TTFT) | `~75 ms` local / `250–1000 ms` hosted | Prompt prefill + network/queueing |
| **LLM** | Inter-token latency (ITL) | `15–20 ms` / token | Memory-bandwidth bound during autoregressive decode |

---

## 4. Worked Math / Estimation / Simulation

### Example 1: Why N+1 Cross-AZ Queries Blow a 50 ms Budget
Suppose an API endpoint has a **50 ms** server-side p99 budget (excluding client WAN).
- **Bad design (N+1 serial DB queries across AZ):**
  - 1 query to fetch 25 item IDs: `2 ms (cross-AZ RTT) + 0.15 ms (NVMe index) = 2.15 ms`
  - 25 serial queries for item details: `25 * 2.15 ms = 53.75 ms`
  - Total = `55.9 ms` $\rightarrow$ **Already exceeds 50 ms budget** before serialization or auth!
- **Good design (1 batched `IN (...)` query + Redis cache):**
  - 1 Redis `MGET` in same DC: `0.5 ms`
  - Cache miss fallback (10% of requests) = 1 batched SQL query: `2.5 ms`
  - Expected latency = `0.5 ms` (p50), `3.0 ms` (p99) $\rightarrow$ **18x headroom**.

### Example 2: LLM Streaming Response Budget
Suppose a RAG endpoint retrieves 5 chunks and streams a 300-token answer using a hosted LLM:
- Vector DB + rerank (same-DC): `15 ms`
- Hosted LLM TTFT: `250–1000 ms` (use `500 ms` midpoint)
- Decode 300 tokens at `18 ms/token`: `300 * 0.018 s = 5,400 ms (5.4 s)`
- **Total wall-clock time:** `0.015 + 0.5 + 5.4 = 5.915 s`
- **Design implication:** You **must** stream tokens (SSE/WebSockets) so the user sees output at `~515 ms` (TTFT) instead of staring at a spinner for `~6 s` (and risking HTTP gateway timeouts).

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)
- **1x (Normal):** Working set fits in L3/RAM/Redis; NVMe queue depth stays shallow (`< 4`); cross-AZ links are uncongested; LLM requests hit warm KV-caches.
- **10x (Peak / Viral):**
  - Working set spills out of Redis/OS page cache $\rightarrow$ cache misses jump from `100 ns`/`500 us` to `150 us` NVMe random reads or `2 ms` DB queries.
  - Mutex contention (`25 ns` uncontended) escalates into OS scheduler context switches (`~1–5 us`) and lock convoys.
  - LLM prefill queues grow, pushing hosted TTFT from `250 ms` toward `1,000+ ms`.
- **100x (Flash Crowd / Attack):**
  - NVMe IOPS saturate; random read tail latency jumps from `150 us` to `10–50 ms` due to SSD controller queueing.
  - Cross-AZ network bandwidth and NAT gateways saturate, causing packet drops and TCP retransmission timeouts (`200 ms+`).
  - Architecture must shed load at the edge, serve stale-while-revalidate from CDN/RAM, and degrade non-essential LLM calls to cached/smaller models.

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Cache miss storm (RAM $\rightarrow$ NVMe)** | p99 spikes 100x (`0.5 ms` $\rightarrow$ `50 ms+`) | Hot key evicted or expired; 1,000s of requests hit disk/DB simultaneously | Request coalescing (`singleflight`), probabilistic early expiration, stale-while-revalidate |
| **Cross-AZ chatter amplification** | High tail latency & elevated AWS data-transfer bill | Chatty microservice fan-out across availability zones (`2 ms` per hop $\times$ 20 hops) | Topology-aware routing (prefer same-AZ), batching, denormalized read models |
| **Head-of-line blocking on WAN** | Mobile clients stall for `300 ms+` on packet loss | TCP single-stream packet loss stalls all multiplexed HTTP/2 streams | HTTP/3 (QUIC) over UDP, edge CDN termination near users |
| **LLM TTFT spike under burst** | Gateway `504` timeouts on AI endpoints | GPU compute/KV-cache saturated during prompt prefill | Token streaming (SSE), strict max-input-token limits, semantic caching, priority queues |

---

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **In-memory (RAM / Redis)** | Sub-ms same-DC (`500 us`), huge IOPS | Expensive per GB, volatile without persistence | Hot read paths, session/rate-limit state |
| **NVMe SSD (Local / EBS)** | Cheap per GB, persistent, `~1 ms` sequential | Random read tail spikes under high queue depth | Primary databases, logs, append-only WALs |
| **Same-AZ Placement** | `~500 us` RTT, zero cross-AZ transfer cost | Single-AZ outage takes down the stack | High-frequency internal compute/cache hops |
| **Cross-AZ Replication** | Survives full AZ failure | `+2 ms` RTT per synchronous write | Durable primary databases, consensus quorums |
| **Edge / CDN Caching** | Eliminates `150 ms` WAN RTT for users | Harder invalidation, eventual consistency | Static assets, public feeds, read-heavy APIs |

---

## 8. When to Use (and When NOT to Use)
- **Use hardware latency math when:**
  - Setting realistic p95/p99 SLOs before writing code.
  - Deciding between synchronous cross-AZ replication vs asynchronous replication.
  - Sizing connection pools, timeouts, and deciding whether to stream (e.g., LLM responses).
- **Do NOT over-optimize for nanosecond differences when:**
  - A `150 ms` WAN RTT or `500 ms` LLM TTFT already dominates 99% of the critical path—shaving `50 ns` off an in-memory map lookup will not be visible to users.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why is an NVMe 4 KB random read (~50 us) so much faster than a HDD (~10 ms), and why does RAM still beat it by ~1,000x?</summary>

- **Concise Answer:** HDDs require physical mechanical seek and platter rotation (`~5–10 ms`). NVMe SSDs use solid-state flash over PCIe lanes (`20–150 us`), eliminating moving parts. DDR5 RAM (`70–100 ns`) sits directly on the CPU memory bus without block-device/PCIe/OS I/O stack overhead.
- **Go Deeper:** Even with NVMe, Linux kernel block-layer overhead matters; PostgreSQL 18 introduces asynchronous I/O (`io_uring`-style) to hide NVMe latency via concurrency.
- **Common Trap:** Assuming NVMe is "fast enough" to replace caching—under 100x load, random SSD queue depth explodes latency from microseconds to tens of milliseconds.
</details>

<details>
<summary>2. [Intermediate] Your service has a 20 ms p99 budget, and an engineer proposes making 12 serial microservice calls across AZs. Will this work?</summary>

- **Concise Answer:** No. At `~2 ms` per cross-AZ RTT, 12 serial calls cost `24 ms` in pure network transit before any serialization, auth, or DB work.
- **Go Deeper:** You must either parallelize independent calls (costing `max` instead of `sum`), co-locate tightly coupled services in the same AZ (topology-aware routing), or batch/denormalize data.
- **Common Trap:** Testing only in `localhost` (`< 0.1 ms` RTT) and discovering the latency cliff only in production across AZs.
</details>

<details>
<summary>3. [Intermediate] Why are LLM responses almost always streamed token-by-token instead of returned as a single JSON payload?</summary>

- **Concise Answer:** Hosted LLM TTFT is `250–1000 ms`, and each token takes `15–20 ms`. A 500-token response takes `~8–10 seconds` total; streaming gives perceived latency of `< 1 s` and avoids reverse-proxy/CDN idle timeouts.
- **Go Deeper:** Prefill (TTFT) is compute-bound (processing input tokens in parallel), while decode (per-token) is memory-bandwidth-bound (loading model weights + KV cache per token).
- **Common Trap:** Setting a 2-second HTTP timeout on a non-streaming LLM endpoint and causing massive retry storms.
</details>

<details>
<summary>4. [Advanced] Under a 10x traffic spike, why does a mutex that normally takes 20 ns suddenly cause multi-millisecond stalls?</summary>

- **Concise Answer:** `17–25 ns` is an *uncontended* user-space atomic CAS. Under contention, threads block in the kernel (`futex`), triggering context switches (`1–5 us`), cache-line bouncing across CPU cores, and queueing behind slow lock holders.
- **Go Deeper:** If a thread holding the mutex gets descheduled by the OS or hits a page fault, all waiting threads form a lock convoy.
- **Common Trap:** Benchmarking lock performance on 1–2 threads and extrapolating linearly to 64+ cores.
</details>

<details>
<summary>5. [Advanced] Can you reduce a Transatlantic RTT (~150 ms) below 50 ms using better routers or HTTP/3?</summary>

- **Concise Answer:** No. Speed of light in optical fiber (~200,000 km/s) sets a hard physical floor of `~55–60 ms` round-trip across ~5,500 km, plus routing/switching hops (`~100–150 ms` total).
- **Go Deeper:** HTTP/3 reduces *handshake* round-trips (0-RTT/1-RTT vs TCP+TLS 2–3 RTTs) and eliminates TCP head-of-line blocking, which helps *total* page load, but cannot beat physics for a single RTT. To get `< 50 ms`, you must terminate/serve at the edge (CDN, multi-region active-active).
- **Common Trap:** Confusing bandwidth (throughput, which you can buy more of) with propagation latency (bounded by $c$).
</details>

---

## 10. Further Reading
- [SD_FACTS.md — Modern Hardware & LLM Latency Baseline](../SD_FACTS.md)
- [Google SRE Book — Handling Overload](https://sre.google/sre-book/handling-overload/)
- [Envoy Proxy — HTTP/3 & QUIC](https://www.envoyproxy.io/)

---

**Navigation:** [Prev: Back-of-the-Envelope Estimation](./03-back-of-the-envelope-estimation.md) | [Module Index](./README.md) | [Next: Latency, Throughput, Bandwidth & Little's Law](./05-latency-throughput-bandwidth-and-littles-law.md)
