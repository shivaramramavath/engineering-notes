# Back-of-the-Envelope Estimation Drills

> Fast, accurate mental math turns vague hand-waving into concrete architectural decisions—telling you whether you need 1 database or 100, and 10 Gbps or 20 Tbps.

| Metadata | Value |
| :--- | :--- |
| **Category** | Quantitative Design |
| **Level** | All Levels |
| **Prerequisites** | [`00-foundations`](../00-foundations/README.md) |
| **Time to Read** | 20–25 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [Speed Shortcuts & Modern Anchors](#1-speed-shortcuts--modern-anchors)
2. [Drill 1: URL Shortener (Read-Heavy + 100x Spike)](#2-drill-1-url-shortener-read-heavy--100x-spike)
3. [Drill 2: News Feed (Fan-Out Amplification)](#3-drill-2-news-feed-fan-out-amplification)
4. [Drill 3: Chat Application (Stateful Connections)](#4-drill-3-chat-application-stateful-connections)
5. [Drill 4: Live Video & Chat (Egress + Fan-Out)](#5-drill-4-live-video--chat-egress--fan-out)
6. [Interview Questions](#6-interview-questions)

---

## 1. Speed Shortcuts & Modern Anchors

### Mental Math Shortcuts
- **Seconds in a day:** $86{,}400 \approx 10^5$ (exact: $86{,}400$; using $10^5$ is ~15% conservative on QPS, or divide by $8.64 \times 10^4$ when easy).
  - *Quick rule:* **100M events/day $\approx$ 1,157/sec** (round to **~1,200 QPS**).
  - **1B events/day $\approx$ 11,574/sec** (round to **~12,000 QPS**).
- **Peak factor:** Standard diurnal peak is **3x–5x** average; flash crowds / viral spikes are **10x–100x**.
- **Bits vs Bytes:** $1\text{ Byte} = 8\text{ bits}$ (often round to **10 bits** with framing overhead for quick Mbps/Gbps math).
  - $\text{Bandwidth (bps)} = \text{QPS} \times \text{Payload Bytes} \times 8$.

### Latency & Capacity Anchors (2020–2026 Hardware)

| Resource / Operation | Typical Value | Interview Rule of Thumb |
| :--- | :--- | :--- |
| **DDR5 RAM Read** | `70–100 ns` | In-memory is effectively instant |
| **NVMe 4KB Random Read** | `20–150 us` | ~100k+ random IOPS per NVMe drive |
| **Same-DC / Cross-AZ RTT** | `500 us` / `~2 ms` | Cross-AZ sync replication adds ~2 ms |
| **Transatlantic RTT** | `~150 ms` | Never put sync cross-ocean calls on hot path |
| **Single Postgres/MySQL Node** | `~5k–20k` simple QPS | Shard or add read replicas beyond ~10k writes/s |
| **Single Redis Node** | `~100k+` QPS | Network/CPU bound; shard for memory or >100k QPS |
| **WebSocket Gateway Pod** | `~50k–100k` conns | ~20 KB/conn $\approx$ 1–2 GB RAM per 100k conns |

---

## 2. Drill 1: URL Shortener (Read-Heavy + 100x Spike)

**Assumptions:** 100M DAU, 100M new URLs/day, 100:1 read:write ratio (10B reads/day), 5x normal peak factor, 500 bytes/record, 5-year retention.

*(Exact values verified via `E:\Learning\SD-scratch\interview_drills.py`)*

- **Write QPS:**
  $$\text{Avg} = \frac{10^8}{86{,}400} = 1{,}157.4\text{ QPS} \quad | \quad \text{Peak (5x)} = 5{,}787\text{ QPS}$$
- **Read QPS:**
  $$\text{Avg} = 1{,}157.4 \times 100 = 115{,}740.7\text{ QPS} \quad | \quad \text{Peak (5x)} = 578{,}704\text{ QPS}$$
- **5-Year Storage:**
  $$10^8 \times 365 \times 5 = 1.825 \times 10^{11}\text{ records} \times 500\text{ B} = 82.99\text{ TiB}$$
- **Hot Cache (20M daily hot keys $\times$ 500 B):** `9.31 GiB` (easily fits in a single small Redis cluster or even L1 app memory!).
- **Bandwidth (500 B response):**
  - Avg Read: `463.0 Mbps` | Peak (5x): `2.31 Gbps`
  - **100x Viral Spike:** `11,574,074 QPS` (`~11.6M QPS`), `46.30 Gbps` egress.

**Design Takeaway:** Storage (`83 TiB`) is trivial across a few shards, and writes (`~5.8k` peak) are easy. The **entire battle** is serving `~580k` normal-peak QPS—and surviving `~11.6M QPS` (`46.3 Gbps`) during a 100x viral spike via CDN/edge caching and L1+Redis caching.

---

## 3. Drill 2: News Feed (Fan-Out Amplification)

**Assumptions:** 50M DAU, 2 posts/user/day (100M posts/day), avg 200 followers/user, feed cache stores 500 post IDs (8 B each) per DAU.

- **Post Write QPS:** `1,157.4 QPS` avg.
- **Fan-Out Writes/sec (Push model):**
  $$1{,}157.4 \times 200 = 231{,}481\text{ feed writes/sec}$$
- **Celebrity Spike:** 1 celebrity with 20M followers posts -> if pushed in 10s:
  $$\frac{20{,}000{,}000}{10} = 2{,}000{,}000\text{ writes/sec}$$
- **Feed Cache Memory:**
  $$50 \times 10^6 \times 500 \times 8\text{ B} = 186.26\text{ GiB}$$

**Design Takeaway:** `186 GiB` fits in ~4–8 Redis nodes (`64 GiB` each). However, pushing a single celebrity's post creates a **2M writes/sec** thundering herd—forcing a **hybrid push/pull** model.

---

## 4. Drill 3: Chat Application (Stateful Connections)

**Assumptions:** 200M DAU, 25% concurrent at peak (50M concurrent WebSockets), 100k connections/pod, 20 KB RAM/connection, 40 messages/user/day (8B msgs/day), 4x peak factor.

- **Concurrent WebSocket Pods:**
  $$\frac{50{,}000{,}000}{100{,}000} = 500\text{ gateway pods}$$
- **Gateway Memory:**
  $$50{,}000{,}000 \times 20\text{ KB} = 0.93\text{ TiB RAM}$$
- **Message QPS:**
  $$\text{Avg} = \frac{8 \times 10^9}{86{,}400} = 92{,}593\text{ QPS} \quad | \quad \text{Peak (4x)} = 370{,}370\text{ QPS}$$

**Design Takeaway:** You need ~500 stateful gateway pods (plus ~2x headroom for rolling deploys and 10x reconnect storms after a network blip).

---

## 5. Drill 4: Live Video & Chat (Egress + Fan-Out)

**Assumptions:** 5M concurrent viewers, 4 Mbps blended ABR video bitrate; 10% of viewers (500k) send 1 chat msg/min.

- **Video CDN Egress:**
  $$5{,}000{,}000 \times 4\text{ Mbps} = 20.00\text{ Tbps}$$
  - **10x Spike (50M viewers):** `200.00 Tbps` (cannot be served from origin; demands multi-CDN + edge shielding).
- **Chat Ingest QPS:**
  $$\frac{500{,}000}{60} = 8{,}333.3\text{ msgs/sec}$$
- **Naive Global Fan-Out:**
  $$8{,}333.3 \times 5{,}000{,}000 = 41{,}666{,}666{,}667\text{ deliveries/sec (41.7 billion/sec!)}$$
- **Capped/Batched Display Rate (e.g., 20 batched msgs/sec):**
  $$20 \times 5{,}000{,}000 = 100{,}000{,}000\text{ msg-frames/sec}$$

**Design Takeaway:** Naive 1-to-5M chat fan-out is physically impossible (`41.7B/sec`). You **must** shard chat rooms or sample/batch messages (e.g., 1-second frames) to drop fan-out by 400x+.

---

## 6. Interview Questions

<details>
<summary>1. [Core] How precise do my numbers need to be in an interview?</summary>

- **Concise Answer:** Order-of-magnitude accuracy (within 2x) is all that matters. Round `86,400` to `100,000` (`10^5`) and `365` to `400` if it keeps you fast.
- **Go Deeper:** Nobody fails because they wrote `1,000 QPS` instead of `1,157 QPS`. Candidates fail because they don't notice that `41.7 billion deliveries/sec` breaks their architecture.
- **Common Trap:** Spending 4 minutes doing long division on a whiteboard.
</details>

<details>
<summary>2. [Senior] What should I always check after finishing an estimation?</summary>

- **Concise Answer:** Ask: *"Which single number here is the bottleneck—CPU, RAM, disk IOPS, lock contention, or network egress?"* and explicitly state it.
- **Go Deeper:** Connecting math back to architecture (e.g., "20 Tbps means we must push video to a multi-CDN; origin servers can't touch it") is what separates great candidates from calculators.
- **Common Trap:** Computing QPS, storage, and bandwidth, then never referencing those numbers again.
</details>

---

**Navigation:** [Prev: 02 Requirements Clarification](./02-requirements-clarification-checklist.md) | [Module Index](./README.md) | [Next: 04 Follow-Up Curveballs](./04-common-follow-up-curveballs-bank.md)
