# Quorums, Sloppy Quorums & Read Repair

> Tuning consistency, availability, and tail latency with $R + W > N$—and why **quorum reads amplify $p99$ latency** under 10x–100x load while sloppy quorums trade linearizability for write uptime.

| Metadata | Value |
| :--- | :--- |
| **Category** | Distributed Theory / Storage / Reliability |
| **Level** | Intermediate |
| **Prerequisites** | [13-consistent-hashing-and-rendezvous-hashing.md](./13-consistent-hashing-and-rendezvous-hashing.md), [14-merkle-trees-and-anti-entropy.md](./14-merkle-trees-and-anti-entropy.md) |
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

In a leaderless replicated store with $N$ replicas per key:
- **$W$ (Write Quorum):** Number of replicas that must acknowledge a write before it succeeds.
- **$R$ (Read Quorum):** Number of replicas queried on a read; the coordinator returns the value with the highest version/timestamp.

**Strict Quorum Rule:**
$$R + W > N$$

By the Pigeonhole Principle, any read set of size $R$ and write set of size $W$ must overlap in at least **$R + W - N \ge 1$ replica**, guaranteeing that the reader sees at least one copy of the latest acknowledged write. (For write-write ordering without lost updates, $W > N/2$ is also required.)

**Sloppy Quorum:** If a network partition prevents reaching $W$ of the $N$ *designated* ("preference list") replicas, the coordinator **borrows healthy nodes outside the preference list** to hit $W$ acknowledgments (storing **hinted handoffs**). This keeps writes **available (AP)** during partitions, at the cost of breaking $R + W > N$ overlap until the partition heals.

---

## 2. Intuition & Mental Model

Imagine `N = 5` notebooks storing your phone number:
- **Strict Quorum (`W=3, R=3`):** Whenever you update your number, you write it in at least `3` notebooks. When you look it up, you check `3` notebooks. Because $3 + 3 > 5$, at least `1` of the notebooks you check *must* have the latest number.
- **Sloppy Quorum:** Three of your notebooks are locked in a room during a fire drill (partition). Instead of failing, you write your new number on `2` sticky notes on your friends' desks (`W=3` using `2` stand-ins). Writes stay available, *but* someone checking the original `3` notebooks might temporarily read your old number until the sticky notes are copied back!

---

## 3. How It Works Inside

```mermaid
flowchart TD
    C["Client"] --> Coord["Coordinator Node"]
    Coord -->|"Read (R=2 of N=3)"| R1["Replica 1 (v5)"]
    Coord -->|"Read"| R2["Replica 2 (v4 - Stale!)"]
    Coord -.->|"Async / Blocking Read Repair (v5)"| R2
    Coord -->|"Return v5"| C
```

*Legend: The coordinator fans out reads to $R$ (or all $N$, waiting for $R$) replicas, picks the highest version (`v5`), returns it, and repairs stale replicas (`R2`) via Read Repair.*

### Strict Quorum vs. Linearizability Nuance
Even with $R + W > N$, Dynamo-style quorums do **not** automatically guarantee strict **linearizability** without extra rules:
1. **Partial / Failed Writes:** If a write reaches 1 of 3 replicas before the coordinator crashes (`W=2` failed), a subsequent read *might* see the new value (`v5`) or the old value (`v4`).
2. **Stale Read Before Repair:** If Reader 1 sees `v5` (from `R1` and `R2(v4)`) and returns `v5` *before* async read repair updates `R2`, Reader 2 (hitting `R2` and `R3(v4)`) could still read `v4`! **Blocking read repair** fixes this at the cost of +1 RTT on divergent reads.

---

## 4. Worked Math / Estimation / Simulation

### A. Common Quorum Configurations ($N = 3$ and $N = 5$)

| $N$ | $W$ | $R$ | $R+W > N$? | Fault Tolerance | Best For |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `3` | `2` | `2` | Yes (`4 > 3`) | Tolerates `1` dead node | Balanced read/write strong quorum |
| `3` | `1` | `3` | Yes (`4 > 3`) | Writes tolerate `2` down; Reads `0` | Ultra-fast writes, rare reads |
| `3` | `3` | `1` | Yes (`4 > 3`) | Reads tolerate `2` down; Writes `0` | Read-heavy, tolerate slow/fragile writes |
| `5` | `3` | `3` | Yes (`6 > 5`) | Tolerates `2` dead nodes | Multi-AZ high availability |
| `3` | `1` | `1` | **No** (`2 \le 3`) | Tolerates `2` dead nodes | Eventual consistency, lowest latency (`ONE`) |

### B. Quorum Tail-Latency Amplification Under 10x Load (Simulation, Illustrative)
Simulating `20,000` requests to `N = 5` replicas where each replica's latency follows a log-normal distribution (median `2.0 ms`):
- **1x Normal Load (`sigma = 0.6`):** Occasional minor jitter.
- **10x Overloaded (`sigma = 1.1`):** Heavy GC/queueing tail spikes on individual replicas.

| Quorum Waited | 1x `p50` | 1x `p99` | 10x `p50` | 10x `p99` | Takeaway |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`Q = 1` (Fastest 1 of 5)** | `1.01 ms` | `2.32 ms` | `0.58 ms` | `2.66 ms` | Fastest-of-5 **absorbs** tail spikes! |
| **`Q = 3` (Majority 3 of 5)** | `2.00 ms` | `4.19 ms` | `2.01 ms` | **`7.84 ms`** | Majority shields against the slowest 2 nodes |
| **`Q = 5` (ALL 5 of 5)** | `3.93 ms` | `10.97 ms` | `6.91 ms` | **`48.44 ms`** | **Tail-at-scale explosion** (`4.4x` worse `p99`) |

**Key Insight:** Requiring `W = N` or `R = N` (`ALL`) makes your `p99` equal to the **slowest** replica out of $N$. Under 10x load, `Q=5` `p99` explodes to **`48.44 ms`**, whereas `Q=3` stays at `7.84 ms` and `Q=1` stays at `2.66 ms`!

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)

- **1x:** `QUORUM` ($W=2, R=2$ for $N=3$) runs with `< 5 ms` `p99` and zero dropped writes.
- **10x:**
  - **What saturates first:** Coordinator fan-out (`N` RPCs per client request) and tail latency on `R/W` waits as GC pauses hit replicas.
  - **Adaptation:** Use **speculative retries / hedged reads** (query `R` replicas; if one is slow after `p95`, fire to the remaining `N-R` replica) and **digest reads** (ask `1` replica for the full payload and `R-1` replicas for only a checksum/hash to save bandwidth).
- **100x:**
  - **What saturates first:** Cross-AZ network bandwidth (`~2 ms` RTT per hop) and coordinator CPU/connection pools.
  - **Adaptation:** Use **`LOCAL_QUORUM`** (quorum within the local datacenter/region, async replication to remote regions) instead of `EACH_QUORUM` / `ALL`, and apply admission control + load shedding before queues cause `p99` death spirals.

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Tail-at-Scale Amplification (`ALL`)** | `p99` jumps 10x when *any* 1 of $N$ nodes is slow | `R=N` or `W=N` waits for the slowest replica | Never use `ALL` on hot paths; use `QUORUM` / `LOCAL_QUORUM` + speculative/hedged reads |
| **Sloppy Quorum Stale Reads** | Client writes `X=2`, immediately reads `X=1` | Partition forced write onto a non-preference-list node; reader queried preference-list nodes | Disable sloppy quorums when strict consistency is needed, or use `R+W>N` strict quorums |
| **Split-Brain Concurrent Writes (LWW Loss)** | Two concurrent updates overwrite each other silently | Leaderless writes using wall-clock LWW without vector clocks | Use **Version Vectors / Dotted Version Vectors** (Riak) or **Lightweight Transactions (Paxos/Raft)** for CAS |
| **Read-Repair Storm** | Network bandwidth doubles during heavy reads of stale partitions | Coordinator sends full payload repairs synchronously on every read | Use **digest reads** (checksums first) and rate-limit async read repair |

---

## 7. Trade-Offs & Alternatives

| Option | Consistency | Availability (Partition) | Latency | Best When |
| :--- | :--- | :--- | :--- | :--- |
| **Strict Quorum ($R+W>N$)** | Tunable (no stale read after completed write, modulo LWW) | Fails if $> N - \max(R, W)$ nodes down | Moderate (`max` of $Q$ replicas) | Cassandra/DynamoDB strong-ish reads (`LOCAL_QUORUM`) |
| **Sloppy Quorum + Hinted Handoff** | Eventual (stale reads possible during partition) | **High** (writes succeed while *any* $W$ cluster nodes are up) | Low | Shopping carts, telemetry, high-write-availability AP systems |
| **Single-Leader + Sync Quorum (Raft)** | **Linearizable** (with leader lease / read-index) | Unavailable on minority partition | `1` RTT (local) or `1` WAN RTT (multi-region) | Financial ledgers, metadata, locks |

---

## 8. When to Use (and When NOT to Use)

**Use Strict Quorums (`LOCAL_QUORUM`) when:**
- You run a leaderless multi-AZ store and want high availability (`1` AZ can die) while reading recent writes.

**Use Sloppy Quorums when:**
- Write availability is paramount (e.g., logging, user cart adds) and temporary stale reads during a partition are acceptable.

**Do NOT use Dynamo-style Quorums when:**
- You need **multi-key ACID transactions** or **compare-and-set (CAS)** invariants—use Raft/Paxos-backed consensus or a relational/NewSQL DB instead.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why does $R + W > N$ guarantee that a read sees the latest write?</summary>

- **Concise Answer:** By the Pigeonhole Principle, any subset of $R$ replicas and any subset of $W$ replicas out of $N$ total replicas must overlap in at least $R + W - N \ge 1$ replica.
- **Go Deeper:** The coordinator queries $R$ replicas, receives at least one copy with the latest version/timestamp, and returns the highest-versioned value.
- **Common Trap:** Claiming $R + W > N$ gives full **linearizability**—it still has edge cases with failed partial writes and async read repair unless additional mechanisms (like blocking read repair) are used.
</details>

<details>
<summary>2. [Intermediate] What is a Sloppy Quorum, and what does it sacrifice?</summary>

- **Concise Answer:** When fewer than $W$ of the $N$ designated preference-list replicas are reachable, a sloppy quorum writes to healthy **stand-in nodes** elsewhere in the cluster (with hinted handoff). It sacrifices **strict overlap ($R+W>N$)** in exchange for **high write availability**.
- **Go Deeper:** Because the stand-in nodes aren't in the normal read set, reads can return stale data until the partition heals and hints are replayed.
- **Common Trap:** Confusing sloppy quorum with `W = 1`—sloppy quorum still requires `W` acknowledgments, just from non-home nodes.
</details>

<details>
<summary>3. [Intermediate] How do "digest reads" optimize quorum read bandwidth?</summary>

- **Concise Answer:** Instead of fetching a `100 KB` value from all `R = 3` replicas (`300 KB` over the network), the coordinator fetches the full value from `1` replica and only a `32-byte` **hash (digest)** from the other `R - 1` replicas.
- **Go Deeper:** If all hashes match, the coordinator returns immediately. Only on a hash mismatch does it fetch full values from the other replicas to resolve and repair the divergence.
- **Common Trap:** Forgetting that digest reads still incur `R` disk/cache lookups on replicas—they save *network bandwidth*, not replica IOPS.
</details>

<details>
<summary>4. [Curveball] Why does `R = 5, W = 1` (with `N = 5`) destroy your `p99` read latency during a 10x traffic spike?</summary>

- **Concise Answer:** `R = N` means every read must wait for the **slowest** of all 5 replicas (`max` of 5 draws). Under 10x load, if any single replica has a GC pause or queue spike, *every* read stalls (`p99` jumps from `~11 ms` to `~48 ms` in our simulation).
- **Go Deeper:** This is Dean & Barroso's "Tail at Scale" effect. Using `R = 3` (majority) lets you ignore the slowest 2 replicas, cutting `p99` by `> 6x`.
- **Common Trap:** Thinking `R = 5` only costs "5x network"—the real killer is **tail-latency amplification**.
</details>

---

## 10. Further Reading
- [Dean & Barroso, "The Tail at Scale" (CACM 2013)](https://research.google/pubs/the-tail-at-scale/)
- [DeCandia et al., "Dynamo" (SOSP 2007)](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)
- [Merkle Trees & Anti-Entropy](./14-merkle-trees-and-anti-entropy.md)

---

**Navigation:** [Prev: Merkle Trees & Anti-Entropy](./14-merkle-trees-and-anti-entropy.md) | [Module Index](./README.md) | [Next: Byzantine Fault Tolerance Overview](./16-byzantine-fault-tolerance-overview.md)
