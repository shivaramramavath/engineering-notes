# Multi-Region Active-Active vs Active-Passive

> Architectural trade-offs between single-writer regional failover (Active-Passive) and concurrent multi-region writes (Active-Active) across RPO, RTO, cross-WAN latency, and 10x–100x capacity headroom.

| Metadata | Value |
| :--- | :--- |
| **Category** | Scalability / Distributed Architecture |
| **Level** | Advanced |
| **Prerequisites** | [11 — Cell-Based Architecture & Shuffle Sharding](./11-cell-based-architecture-and-shuffle-sharding.md), [SD_FACTS](../SD_FACTS.md) |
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
Single-region deployments—even across multiple Availability Zones (AZs)—can fail simultaneously due to regional control-plane outages, fiber cuts, bad global config pushes, or natural disasters. To survive a full region loss and serve global users with low latency, systems replicate across multiple geographic regions:

- **Active-Passive (Primary-Standby):** One **Primary** region serves all writes (and usually reads, or reads are served locally from async replicas). A **Standby** region receives asynchronous replication and only takes over writes during failover.
- **Active-Active (Multi-Master / Global):** Two or more regions simultaneously accept reads **and** writes for users, either via **async multi-master** (CRDTs / Last-Write-Wins), **home-region sharding** (each user's writes route to their home region), or **global consensus** (Spanner / CockroachDB).

---

## 2. Intuition & Mental Model
- **Active-Passive** is like a single **headquarters** with a **disaster recovery bunker**: one source of truth, zero write conflicts, simple accounting—but if HQ goes dark, someone must unlock the bunker and promote it (taking seconds to minutes, and risking un-replicated recent writes).
- **Active-Active** is like **branch offices** all taking orders concurrently: customers get fast local service and instant survival if one branch closes, *but* two branches might sell the last item in stock at the exact same millisecond unless they coordinate across the ocean (`70–150 ms` RTT) or reconcile conflicts afterward.

---

## 3. How It Works Inside

```mermaid
flowchart LR
    subgraph AP["Active-Passive (Async Failover)"]
        U1[Global Users] --> DNS1[GeoDNS / Failover]
        DNS1 -->|100% Writes| R1[Primary Region]
        R1 -.->|Async WAL / CDC| R2[Standby Region]
    end
    subgraph AA["Active-Active (Concurrent Regions)"]
        U2[US Users] --> R3[US Region]
        U3[EU Users] --> R4[EU Region]
        R3 <-->|Sync Quorum OR Async CRDT/LWW| R4
    end
```

*Legend:* Solid arrows indicate live client/quorum traffic; dashed arrows indicate asynchronous cross-region replication.

---

## 4. Worked Math / Estimation / Simulation

### Cross-Region Replication Bandwidth
Suppose a platform processes `10,000 writes/sec` at `2 KB` per write (including WAL/CDC metadata):

| Load Tier | Write QPS | Cross-Region Bandwidth | Network Reality |
| :--- | :--- | :--- | :--- |
| **1x (Normal)** | `10,000/s` | **`20.0 MB/s` (`160 Mbps`)** | Fits easily on standard inter-region links |
| **10x Spike** | `100,000/s` | **`200.0 MB/s` (`1.60 Gbps`)** | Requires dedicated/high-throughput WAN & batched replication |
| **100x Spike** | `1,000,000/s` | **`2,000.0 MB/s` (`16.0 Gbps`)** | Replication lag grows rapidly if cross-region pipe saturates |

### Write Latency & Failover Capacity Headroom
- **Speed-of-Light Floor:** Cross-AZ RTT in one region is `~2 ms`; Transatlantic RTT is `~150 ms` (`SD_FACTS.md`). Global synchronous consensus (Raft/Paxos across US-East, US-West, EU-West) pays **`~75–150 ms` per write** just for network propagation, whereas local async writes complete in **`~2–5 ms`**.
- **Active-Active Failover Capacity Rule:** In a 2-region Active-Active setup, if both regions run at `80%` CPU during normal peak and Region A dies, Region B suddenly receives `160%` load and **cascades into total failure**. Each region must run at **`<= 40–45%` utilization** (or have pre-warmed autoscaling headroom) to absorb 100% of a failed peer's traffic.

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)
- **1x:** Active-Passive handles reads locally if read-replicas exist; Active-Active serves low-latency local reads/writes.
- **10x:**
  - *Active-Passive:* Single primary region scales vertically/horizontally, but cross-region async replication (`1.60 Gbps`) can lag by several seconds, increasing **RPO** (data loss window if primary dies mid-spike).
  - *Active-Active:* Traffic spreads across $R$ regions (`5x` per region in 2-region setup). However, cross-region conflict resolution or synchronous quorum locks suffer severe contention on hot keys.
- **100x:**
  - *Active-Passive:* A single primary DB region hits physical/lock limits unless sharded; failing over during a 100x spike onto a cold standby cache causes an immediate **thundering herd** against the newly promoted DB.
  - *Active-Active (Home-Region Sharded):* Scales cleanly by adding regional cells, provided cross-region writes are rare and **edge caches** absorb hot read spikes.

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Split-Brain (Two Primaries)** | Silent data divergence / lost updates | Both regions accept writes during a WAN partition | Use fencing tokens / epoch numbers; require quorum witness in 3rd region |
| **Cold Standby Thundering Herd** | Standby DB crashes 10s after failover | Standby Redis/caches are empty; 100% cache misses hit DB | Keep standby caches warm via shadow/async replication or rate-limit post-failover |
| **Replication Lag Spike (RPO Drift)** | Failover loses minutes of writes | 10x–100x write burst saturates cross-WAN replication | Compress/batch CDC streams; shed non-critical writes before lag breaches SLA |
| **False Failover Flap** | Traffic bounces between regions | Aggressive health check trips on transient packet loss | Require multi-AZ quorum health check + manual/hysteresis gate for DB promotion |

---

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **Active-Passive (Warm Standby)** | Zero write conflicts; strong consistency; simpler ops | Higher RTO (`30s–5m`); RPO > 0 (`1–10s` async lag); idle standby cost | Financial ledgers, B2B SaaS with regional compliance |
| **Active-Active (Async / CRDT)** | Lowest local write latency (`~2 ms`); instant failover | Eventual consistency; conflict resolution bugs | Social feeds, shopping carts, presence/counters |
| **Active-Active (Home-Region Sharded)** | Local latency for user's home region; no conflicts | User traveling abroad pays WAN RTT; cross-region joins hard | Global consumer apps (e.g., user profiles, chat) |
| **Active-Active (Global Sync / Spanner)** | External consistency + zero RPO | `75–150 ms` write latency across continents | Global strong-consistency metadata & payments |

---

## 8. When to Use (and When NOT to Use)
- **Use Active-Passive** when strict single-region consistency and simplicity outweigh sub-second RTO, or when 95% of your users live on one continent.
- **Use Active-Active** when you have a genuinely global user base requiring `< 50 ms` local writes **and** near-zero RTO—and only if your data model supports home-region sharding, CRDTs, or global consensus latency.
- **Do NOT use Active-Active** just for "disaster recovery" if your team cannot test split-brain and conflict resolution regularly; poorly tested Active-Active fails *more* often than Active-Passive.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] What are RPO and RTO, and how do they differ between Active-Passive and Active-Active?</summary>

- **Concise Answer:** **RPO (Recovery Point Objective)** is max acceptable data loss; **RTO (Recovery Time Objective)** is max acceptable downtime. Active-Passive with async replication typically has `RPO > 0` (seconds of lag) and `RTO = 30s–5min`; Active-Active has near-zero RTO and `RPO = 0` (sync) or `RPO > 0` (async).
- **Go Deeper:** Even in Active-Active with async replication, a sudden region crash drops any un-replicated writes buffered in that region.
- **Common Trap:** Claiming Active-Active automatically gives `RPO = 0`—only **synchronous** cross-region quorum commits guarantee `RPO = 0`.
</details>

<details>
<summary>2. [Intermediate] Why is running two Active-Active regions at 75% CPU each a disaster waiting to happen?</summary>

- **Concise Answer:** If one region fails, the surviving region receives `75% + 75% = 150%` of its capacity, causing immediate overload and a cascading global outage.
- **Go Deeper:** For $N=2$ regions, steady-state utilization must stay below `~40–45%` (or you must shed non-critical load immediately on failover). With $N=3$ regions, each runs at `~60%` to absorb `1/3` loss.
- **Common Trap:** Sizing multi-region clusters based on normal peak rather than `N - 1` failover peak.
</details>

<details>
<summary>3. [Intermediate] How do you avoid cross-region write conflicts in Active-Active without paying 150 ms Spanner latency?</summary>

- **Concise Answer:** Use **Home-Region Sharding** (each user/tenant has a single home region where their writes execute) or **CRDTs** (Conflict-Free Replicated Data Types) for commutative state like counters/sets.
- **Go Deeper:** For rare global state (e.g., unique username registration), keep a small strongly-consistent global lock/consensus service while keeping 99% of user writes regional.
- **Common Trap:** Using naive Last-Write-Wins (LWW) with wall-clock timestamps—clock skew (`NTP drift`) silently drops newer writes.
</details>

<details>
<summary>4. [Advanced] Why does failing over to a "Warm Standby" often crash the standby database even when it has identical hardware?</summary>

- **Concise Answer:** The standby's **OS page cache, DB buffer pool, and Redis cache are cold** (or populated with stale/different keys). When 100% of live traffic shifts over, cache miss rates spike to near 100%, saturating disk IOPS.
- **Go Deeper:** Mitigate by pre-warming standby caches (replay read logs or mirror cache writes), using connection pooling, and applying **progressive traffic shifting** (`10% -> 50% -> 100%`) with load shedding.
- **Common Trap:** Assuming identical CPU/RAM specs on standby means it can absorb instant 100% traffic cutover.
</details>

<details>
<summary>5. [Advanced] How does Google Spanner achieve Active-Active strong consistency across regions?</summary>

- **Concise Answer:** Spanner combines **Paxos** groups per shard with **TrueTime** (GPS + atomic clocks in datacenters) to bound clock uncertainty ($\epsilon \approx 1–7\text{ ms}$), committing writes across a Paxos quorum and waiting out the uncertainty window (`commit wait`).
- **Go Deeper:** Reads at a timestamp can be served locally from any up-to-date replica without locking, while writes still pay the cross-region Paxos RTT.
- **Common Trap:** Thinking TrueTime eliminates network latency—writes still take at least 1 WAN RTT to reach a Paxos majority.
</details>

---

## 10. Further Reading
- [Google Cloud — Spanner: TrueTime and External Consistency](https://cloud.google.com/spanner/docs/true-time-external-consistency)
- [AWS Multi-Region Architectures](https://docs.aws.amazon.com/whitepapers/latest/aws-multi-region-fundamentals/aws-multi-region-fundamentals.html)
- [Google SRE Book — Managing Critical State](https://sre.google/sre-book/managing-critical-state/)

---

**Navigation:** [Prev: 11 — Cell-Based Architecture & Shuffle Sharding](./11-cell-based-architecture-and-shuffle-sharding.md) | [Module Index](./README.md) | [Next: 13 — Geo-Routing & Data Residency](./13-geo-routing-and-data-residency.md)
