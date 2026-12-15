# Consistency Models

> The spectrum from Linearizability and Sequential Consistency down to Causal, Read-Your-Writes, Monotonic Reads, and Eventual Consistency—and what users actually see under replication lag.

| Metadata | Value |
| :--- | :--- |
| **Category** | Distributed Theory |
| **Level** | Intermediate |
| **Prerequisites** | [01 — Time, Clocks, and Ordering](./01-time-clocks-and-ordering.md), [02 — CAP and PACELC Theorems](./02-cap-and-pacelc-theorems.md) |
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

In distributed systems, "consistency" means **what ordering and freshness guarantees a data store provides to concurrent readers and writers** (distinct from ACID's *C*, which means application invariants like `balance >= 0`; see [DBMS Transactions](../../07-cs-fundamentals/dbms/04-transactions-and-concurrency/README.md)).

From strongest to weakest:
1. **Linearizability (Strong / External Consistency on 1 object):** Every operation appears to take effect atomically at a single point in real time between its invocation and response. Once any client reads `v2`, *no* client can ever read `v1` again.
2. **Sequential Consistency:** All nodes see the *same* global order of operations, and each client's operations appear in program order—but that global order need not match real-time wall-clock order across clients.
3. **Causal Consistency:** Operations that are causally related ($A \rightarrow B$) are seen by every node in the same order; concurrent operations may be seen in different orders.
4. **Session Guarantees (Client-Centric):**
   - **Read-Your-Writes (RYW):** After a user writes `x = 2`, their own subsequent reads see `>= 2` (prevents "I posted a comment and refreshed, where did it go?").
   - **Monotonic Reads:** A user never sees time go backward (if they read `v2`, they never later read `v1` from a lagging replica).
5. **Eventual Consistency:** If writes stop, all replicas *eventually* converge to the same state, with zero bound on staleness while writes continue.

---

## 2. Intuition & Mental Model

Think of a sports scoreboard updated by a referee:
- **Linearizable:** The instant the referee flips the board from `0` to `1` and lowers their hand, *every* spectator in the stadium sees `1`.
- **Sequential:** All spectators see the exact same sequence of score changes (`0 -> 1 -> 2`), even if one section of the stadium receives the broadcast 2 seconds later.
- **Causal:** Nobody sees a "Goal celebration!" banner before seeing the "Goal scored!" update that caused it.
- **Monotonic Reads:** A spectator's app might lag behind live play, but the score on their screen never drops from `2` back down to `1`.
- **Eventual:** By the end of the match, every app shows the final score, even if some fans saw updates out of order mid-game.

---

## 3. How It Works Inside

```mermaid
flowchart TB
    LIN["Linearizability (Real-Time + Total Order)"] --> SEQ["Sequential (Global Order, No Real-Time)"]
    SEQ --> CAU["Causal (Partial Order of Dependencies)"]
    CAU --> SESS["Session: Read-Your-Writes / Monotonic Reads"]
    SESS --> EVT["Eventual (Convergence Only)"]
```

*Legend: Stronger models (top) require cross-node coordination on reads/writes; weaker models (bottom) allow fast local replica reads.*

### Implementing Session Guarantees on Async Replicas
- **Read-Your-Writes:** Route user's reads to the primary for $T$ seconds after their write (e.g., `sticky_primary_until` cookie), or pass the client's `last_write_lsn` and have the replica wait until `replica_lsn >= last_write_lsn`.
- **Monotonic Reads:** Hash `user_id` to a sticky read replica (consistent hashing), or track `max_seen_lsn` in the client session.

---

## 4. Worked Math / Estimation / Simulation

Simulation verified in `E:\Learning\SD-scratch\distributed_theory_part1_sim.py` (exponentially distributed async replication lag, $N = 50,000$ trials, re-read $50\text{ ms}$ after write):

| Traffic State | Mean Replication Lag | Stale Read Rate at `50 ms` | Label |
| :--- | :---: | :---: | :--- |
| **1x (Normal)** | `20 ms` | **8.18%** | `simulation, illustrative` |
| **10x (Write Spike)** | `200 ms` | **77.60%** | `simulation, illustrative` |
| **100x (Replication Backlog)** | `2,000 ms` | **97.58%** | `simulation, illustrative` |

Even at a healthy `20 ms` average lag, nearly **1 in 12** immediate post-write refreshes hits a stale replica! Under a 10x write spike (`200 ms` lag), **77.6%** of users see their own write vanish on refresh unless Read-Your-Writes is enforced.

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)

- **1x (Normal):** Linearizable reads via leader lease or `ReadIndex` add `0–2 ms` cross-AZ RTT; async read replicas stay within `10–20 ms` of primary.
- **10x (Spike):** If you route all RYW traffic to the primary after writes, a write-heavy spike can overload the primary with read traffic. Meanwhile, async replicas fall hundreds of milliseconds behind.
- **100x (Flash Crowd):** Linearizable reads bottleneck on a single leader's NIC/CPU. Systems scale by: (1) **sharding** keyspaces across multiple consensus groups, (2) **bounded-staleness follower reads** (e.g., CockroachDB `AS OF SYSTEM TIME '-5s'`), and (3) **sticky LSN-gated replica reads**.

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **"Disappearing Write" on Spike** | User updates profile, refreshes, sees old data | Replication lag spikes to seconds; read hits lagging replica | **Read-Your-Writes** via `last_write_lsn` wait or short primary-sticky window |
| **Time-Travel UI Flicker** | Feed alternates between new and old state on refresh | Load balancer round-robins across replicas at different lags | **Monotonic Reads** via sticky replica routing or `max_seen_lsn` |
| **Linearizable Read Overload** | Leader CPU hits 100% during viral read spike | Every read hits leader for `ReadIndex` / lease check | Cache immutable/read-heavy keys; allow **bounded-staleness** or **eventual** reads on non-critical paths |
| **Split-Brain Stale Leader Read** | Old leader serves stale data for seconds | Leader serves reads from memory without checking quorum/lease | Require **leader lease** or **ReadIndex** quorum heartbeat before serving linearizable read |

---

## 7. Trade-Offs & Alternatives

| Model | Read Latency | Write Latency | Partition Tolerance | Best For |
| :--- | :--- | :--- | :--- | :--- |
| **Linearizable** | Medium (Leader/Quorum) | High (Quorum) | Minority unavailable | Locks, balances, unique constraints |
| **Sequential** | Low (Local log order) | High (Total order) | Minority unavailable | Multi-core memory, single-log event streams |
| **Causal** | Very Low (Local DC) | Very Low (Local DC) | Always available | Social comments/replies, collaborative edits |
| **RYW / Monotonic** | Low (Replica + LSN) | Low (Primary) | Available with lag | User profiles, e-commerce order history |
| **Eventual** | Lowest (Any node) | Lowest (Any node) | Always available | View counters, caches, analytics |

---

## 8. When to Use (and When NOT to Use)

- **Use Linearizability** for single-key/multi-key invariants where reading stale data causes double-spending or broken locks.
- **Use Read-Your-Writes + Monotonic Reads** as the default UX baseline for user-facing web/mobile apps backed by read replicas.
- **Do NOT** pay for global linearizability on feeds, counters, or search indexes where 100 ms–2 s staleness is harmless.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] What is the difference between Linearizability and Serializability?</summary>

- **Concise Answer:** **Linearizability** is a recency guarantee on *single objects* (real-time order of reads/writes); **Serializability** is an isolation guarantee for *multi-object transactions* (equivalent to some serial order, not necessarily real-time).
- **Go Deeper:** Combining both gives **Strict Serializability** (External Consistency), as in Google Spanner.
- **Common Trap:** Using "consistency" interchangeably for ACID *C* (invariants), Serializability (TX isolation), and Linearizability (replication recency).
</details>

<details>
<summary>2. [Intermediate] How can a user experience "non-monotonic reads" even when the database has a single primary?</summary>

- **Concise Answer:** When the primary replicates asynchronously to multiple read replicas (e.g., Replica A at lag `10 ms`, Replica B at lag `2,000 ms`) and a round-robin load balancer sends Request 1 to A and Request 2 to B.
- **Go Deeper:** Request 1 sees `v2`; Request 2 sees `v1`. Fix with sticky user-to-replica routing or tracking `max_seen_lsn` in the session.
- **Common Trap:** Thinking single-primary replication automatically guarantees monotonic reads across all replicas.
</details>

<details>
<summary>3. [Intermediate] How do Raft/Paxos systems serve linearizable reads without writing a no-op entry to the log on every read?</summary>

- **Concise Answer:** Either via **ReadIndex** (leader records current `commitIndex`, sends a heartbeat round to a quorum to confirm it is still leader, and serves once `applied >= commitIndex`) or **Leader Leases** (bounded clock lease where followers promise not to elect a new leader).
- **Go Deeper:** ReadIndex avoids disk `fsync` on reads (only lightweight network heartbeats), while Leader Leases avoid even the network RTT at the cost of relying on bounded clock drift.
- **Common Trap:** Assuming reading directly from the leader's memory is automatically linearizable—a partitioned old leader can serve stale reads!
</details>

<details>
<summary>4. [Advanced] Under a 10x write spike, why does "route all Read-Your-Writes to the primary" backfire?</summary>

- **Concise Answer:** Because every active writer immediately becomes a primary reader, concentrating both write and read load onto the single primary node just as it is already saturated.
- **Go Deeper:** Better pattern: return the write's **LSN / version token** to the client; let read replicas serve the read immediately if `replica_lsn >= client_lsn`, only falling back to primary (or waiting briefly) for that specific user's lagging window.
- **Common Trap:** Leaving users pinned to the primary for 60 seconds after any trivial write.
</details>

<details>
<summary>5. [Advanced] Give a concrete example where Causal Consistency prevents a bug that Eventual Consistency allows.</summary>

- **Concise Answer:** In a Q&A forum, Alice posts a question ($A$) and Bob posts an answer ($B$, which depends on $A$). Under Eventual Consistency, Carol's replica might receive $B$ before $A$, showing an answer to a non-existent question. Causal Consistency guarantees $A$ is visible before $B$.
- **Go Deeper:** Causal consistency is the strongest consistency model achievable in an **AP** system (available under network partitions), per the CALM / Mahajan et al. theorem.
- **Common Trap:** Thinking you need full linearizability just to preserve reply-after-question ordering.
</details>

---

## 10. Further Reading
- [Linearizability vs Serializability (Peter Bailis)](http://www.bailis.org/blog/linearizability-versus-serializability/)
- [Jepsen Consistency Models Reference](https://jepsen.io/consistency)
- [Designing Data-Intensive Applications — Ch. 9: Consistency and Consensus](https://dataintensive.net/)

---

**Navigation:** [Prev: CAP and PACELC Theorems](./02-cap-and-pacelc-theorems.md) | [Module Index](./README.md) | [Next: Consensus and Replication](./04-consensus-and-replication.md)
