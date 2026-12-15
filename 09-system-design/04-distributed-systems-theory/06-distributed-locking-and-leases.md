# Distributed Locking and Leases

> Correctness vs efficiency in distributed locks—comparing Chubby/etcd consensus leases against Redis Redlock, and why fencing tokens + jittered backoff matter under contention.

| Metadata | Value |
| :--- | :--- |
| **Category** | Distributed Theory |
| **Level** | Intermediate |
| **Prerequisites** | [01 — Time, Clocks, and Ordering](./01-time-clocks-and-ordering.md), [05 — Leader Election and Split-Brain](./05-leader-election-and-split-brain.md) |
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

A **distributed lock** grants temporary mutual exclusion over a shared resource across separate processes. Distributed locks serve two distinct goals:
1. **Efficiency (Optimization):** Avoid duplicate work (e.g., two cron workers sending the same digest email—an occasional duplicate is annoying, not catastrophic).
2. **Correctness (Safety):** Prevent data corruption or double-spending (e.g., two workers writing to the same ledger file).

For **correctness**, a lock alone is *never* enough unless paired with a **lease** (TTL so crashed holders don't deadlock the system forever) and a **fencing token** (monotonically increasing ID checked by the target resource). For implementation recipes (Redis `SET NX PX` + Lua unlock, Postgres advisory locks), see [Consistency & Concurrency Patterns](../../06-project-patterns/consistency-and-concurrency/README.md).

---

## 2. Intuition & Mental Model

- **Efficiency Lock:** Putting a "Cleaning in Progress" cone in front of a restroom—almost everyone respects it, and if two janitors accidentally mop the same floor once a month, nothing breaks.
- **Correctness Lock (Chubby/etcd + Fencing):** A numbered ticket machine at a bank vault: the vault door records the highest ticket number ever admitted (`token = 42`), so even if someone with ticket `41` was delayed in the hallway, the vault refuses to open for them.

---

## 3. How It Works Inside

```mermaid
flowchart LR
    C["Client"] -->|"1. Acquire Lease"| LS["Lock Service<br/>(etcd / Chubby / Redis)"]
    LS -->|"2. Lease + Fencing Token (N)"| C
    C -->|"3. Write(payload, token=N)"| DB["Storage / DB<br/>(Checks N >= max_token)"]
```

*Legend: The Lock Service issues a time-bounded lease and monotonic token; the Storage layer is the final enforcer of mutual exclusion.*

### The Redlock Debate (Kleppmann vs Antirez)
- **Single-Redis `SET key val NX PX ttl`:** Fast, but has a single point of failure; async replication to a replica can lose the lock on failover (two clients hold the lock!).
- **Redlock (5 independent Redis masters):** Acquires `NX PX` on $\ge 3$ of 5 nodes within a strict time budget (`TTL - elapsed - clock_drift`).
  - **Kleppmann's Critique:** Redlock still lacks a **monotonic fencing token** (Redis `INCR` isn't coordinated across the 5 independent masters) and relies on bounded wall-clock assumptions (`clock_drift`, GC pauses). Therefore, Redlock is unsafe for strict *correctness* without external fencing, and overkill for mere *efficiency*.
  - **Consensus Locks (etcd / ZooKeeper / Chubby):** Use Raft/Zab to generate globally monotonic `revision`/`zxid` fencing tokens safely without relying on wall clocks for mutual exclusion.

---

## 4. Worked Math / Estimation / Simulation

Simulation verified in `E:\Learning\SD-scratch\distributed_theory_part1_sim.py` (`200` concurrent clients competing for `1` hot lock held for `10 ms` over a `1,000 ms` window — **simulation, illustrative**):

| Retry Strategy | Locks Acquired | Total Lock Attempts | Wasted Attempts | Lock-Server Load |
| :--- | :---: | :---: | :---: | :--- |
| **Fixed `10 ms` Spin-Retry** | `100` | `15,040` | `14,940` (`99.3%`) | **8.0x higher** |
| **Exp Backoff + Full Jitter** | `97` | `1,876` | `1,779` | **Baseline (8x less load)** |

Under hot-key contention, naive fixed-interval polling generates **15,040 RPCs** to do 100 units of work—crushing the lock server just when the critical section is busiest.

### Redlock Validity Math
If `TTL = 10,000 ms`, client takes $T_2 - T_1 = 2,500\text{ ms}$ during a network spike to acquire 3/5 nodes, and estimated clock drift is $50\text{ ms}$:
$$\text{Remaining Validity} = 10,000 - 2,500 - 50 = 7,450\text{ ms}$$
If $T_2 - T_1 \ge \text{TTL}$, acquisition **must** fail and release all partial locks.

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)

- **1x (Normal):** Uncontended lock acquisition completes in `1–3 ms` (Redis or etcd).
- **10x (Spike):** Contention rises on popular keys (e.g., flash-sale SKU lock). Spin-retrying clients multiply lock-service QPS by `50–150x`.
- **100x (Hot-Lock Stampede):** Lock service saturates; lease renewals time out, causing locks to expire *while* holders are still running. Fix by: (1) **exponential backoff + jitter** or **watch-based blocking**, (2) **sharding/striping** hot resources, or (3) replacing distributed locks with **optimistic concurrency control (CAS / version columns)** or **partitioned queues**.

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Unlocking Someone Else's Lock** | Client A deletes Client B's active lock | Client A's lease expired during slow DB call, then A calls `DEL key` blindly | Always check ownership atomically: Redis Lua `if GET(k) == my_uuid then DEL(k)` |
| **Hot-Key Lock Stampede** | Redis/etcd CPU hits 100% on 1 SKU | 1,000s of workers spin-polling the same lock | Use **exponential backoff + full jitter**, **singleflight**, or **shard-by-key queue** |
| **Deadlock on Crash** | Resource locked forever | Lock acquired without TTL/lease | Always use **leases (TTL)** + background renewal heartbeat (with fencing) |
| **Redis Async Failover Race** | Two clients hold the same single-Redis lock | Primary crashes before replicating `SET NX` to replica | Use **etcd/ZooKeeper** + fencing tokens for correctness; treat Redis locks as best-effort |

---

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **etcd / ZooKeeper Lease** | Consensus-backed; monotonic fencing tokens | Higher write latency (`~3–10 ms`); lower max QPS | Correctness-critical locks, leader election |
| **Redis `SET NX PX`** | Sub-ms latency; high throughput | Not safe across async failover; no built-in fencing | Efficiency/dedup locks, rate-limit guards |
| **Optimistic Concurrency (CAS)** | Zero lock-server hop; no deadlocks/leases | Retries under high contention | Database rows (`UPDATE ... WHERE version = v`) |
| **Single-Writer Partitioned Queue** | Zero lock contention; sequential throughput | Adds async queuing hop | Flash-sale inventory, order processing |

---

## 8. When to Use (and When NOT to Use)

- **Use distributed locks** when coordinating access to an *external* non-transactional resource (e.g., third-party API, S3 object overwrite, hardware device).
- **Do NOT** use a distributed lock when a simple **database transaction, `SELECT ... FOR UPDATE`, or CAS `version` column** already protects the state.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why must an unlock operation in Redis compare a unique client token before deleting the key?</summary>

- **Concise Answer:** Because if Client A's lock TTL expired while A was stalled, Client B may have acquired the lock. A blind `DEL key` by Client A would delete *Client B's* active lock.
- **Go Deeper:** The check-and-delete must be atomic (via a Redis Lua script) so the key doesn't expire *between* `GET` and `DEL`.
- **Common Trap:** Using `SETNX` without a unique random value per holder.
</details>

<details>
<summary>2. [Intermediate] Summarize the core argument of the Redlock debate between Martin Kleppmann and Salvatore Sanfilippo (Antirez).</summary>

- **Concise Answer:** Kleppmann argued Redlock is unsafe for *correctness* because it lacks fencing tokens and relies on bounded clock drift/GC pauses, while being too heavy for *efficiency*. Antirez countered that fencing/monotonicity can be added by the application or avoided when TTLs are generous relative to delays.
- **Go Deeper:** In practice, if you need strict mutual exclusion for correctness, use a consensus store (`etcd`/`ZooKeeper`) + fencing tokens at the storage layer, or database transactions.
- **Common Trap:** Claiming "Redlock is 100% linearizable" or "Redis single-node locks never fail."
</details>

<details>
<summary>3. [Intermediate] How do you size a lock's lease TTL when operations usually take 50 ms but occasionally take 5 s?</summary>

- **Concise Answer:** Either set TTL comfortably above the worst-case operation (e.g., `30 s`) with explicit release on completion, **or** use a short lease (`5–10 s`) renewed by a background watchdog/heartbeat thread that aborts work if renewal fails.
- **Go Deeper:** Shorter leases recover faster from sudden process crashes (`kill -9`), while watchdogs prevent premature expiry during legitimate long runs—though neither replaces fencing tokens.
- **Common Trap:** Setting a `500 ms` TTL for fast recovery without a watchdog, causing frequent mid-operation lock expirations.
</details>

<details>
<summary>4. [Advanced] During a flash sale (100x spike on 1 SKU), why do distributed locks collapse and what should you replace them with?</summary>

- **Concise Answer:** Thousands of requests contend on a single lock key, causing spin-retry storms and serializing all traffic through one lock RTT. Replace the lock with **partitioned/sharded queues** (Kafka partition by `sku_id`), **atomic Redis `DECRBY` with floor check**, or **inventory bucketing** (split 1,000 units into 10 shards of 100).
- **Go Deeper:** Atomic single-operation commands (`DECR` / Lua / SQL `UPDATE ... WHERE stock >= qty`) eliminate lock-hold round trips completely.
- **Common Trap:** Keeping a coarse-grained distributed lock in front of a hot flash-sale item.
</details>

<details>
<summary>5. [Advanced] How does Google Chubby's "sequencer" solve the stale-lock problem?</summary>

- **Concise Answer:** Chubby issues an opaque **sequencer** (containing lock name, mode, and monotonic generation number) that the client passes to the file/storage server, which validates the sequencer against Chubby before executing the I/O.
- **Go Deeper:** This is the original production blueprint for **fencing tokens**.
- **Common Trap:** Assuming Chubby is a high-QPS data store—Chubby is a low-QPS coarse-grained lock and configuration service.
</details>

---

## 10. Further Reading
- [How to Do Distributed Locking (Martin Kleppmann)](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html)
- [Is Redlock Safe? (Antirez Reply)](https://antirez.com/news/101)
- [The Chubby Lock Service for Loosely-Coupled Distributed Systems (Burrows, OSDI 2006)](https://research.google/pubs/the-chubby-lock-service-for-loosely-coupled-distributed-systems/)

---

**Navigation:** [Prev: Leader Election and Split-Brain](./05-leader-election-and-split-brain.md) | [Module Index](./README.md) | [Next: Distributed Transactions: 2PC and 3PC](./07-distributed-transactions-2pc-3pc.md)
