# Time, Clocks, and Ordering

> Why physical wall-clock time cannot safely order distributed events—and how NTP, Google TrueTime, Lamport clocks, Vector Clocks, and Hybrid Logical Clocks (HLC) establish order at scale.

| Metadata | Value |
| :--- | :--- |
| **Category** | Distributed Theory |
| **Level** | Intermediate |
| **Prerequisites** | [00 — Fallacies of Distributed Computing](./00-fallacies-of-distributed-computing.md) |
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

Every server has a **time-of-day clock** (quartz oscillator synced via NTP) and a **monotonic clock** (counts ticks since boot). Neither gives a global total order across machines:
- **Quartz crystals drift** with temperature and age ($\pm 20\text{–}200\text{ ppm}$).
- **NTP sync jumps backward or forward**, breaking `t2 - t1` duration math and Last-Write-Wins (LWW) ordering if you use wall-clock timestamps.
- **Monotonic clocks** are only valid on a single host.

To order events across nodes without a single global clock, distributed systems use:
1. **Bounded Physical Clocks (TrueTime):** GPS + atomic clocks return an interval $[t_{\text{earliest}}, t_{\text{latest}}]$ with bounded uncertainty $\epsilon$, plus a **commit-wait** of $2\epsilon$.
2. **Lamport Clocks:** Single integer counter $L$ capturing causal **happens-before** ($a \rightarrow b \implies L(a) < L(b)$), though $L(a) < L(b)$ does *not* prove $a \rightarrow b$.
3. **Vector Clocks:** Array of $N$ counters (one per node) that detects both causality and **concurrent conflicts** ($V(a) \parallel V(b)$).
4. **Hybrid Logical Clocks (HLC):** Combines physical time $pt$ with a logical counter $l$ (used by CockroachDB, YugabyteDB, MongoDB) to give causal ordering *and* timestamps close to wall time.

---

## 2. Intuition & Mental Model

Imagine two reporters in different cities writing updates to a shared story without synchronized watches:
- **Wall Clock (NTP):** Reporter A's watch is 2 seconds fast. A writes at "12:00:02", emails B, and B replies at "12:00:01" on B's watch. Sorting by watch time puts the **reply before the question**!
- **Lamport Clock:** Every email carries a sequence number (`max(local, received) + 1`). B's reply is guaranteed to have a higher number than A's email—even if B's watch is slow.
- **Vector Clock:** Each reporter tracks the latest sequence number seen from *every* reporter, so if two people edit offline at the same time, the system sees neither vector dominates the other and flags a merge conflict.
- **TrueTime:** Both reporters carry GPS-synced atomic watches guaranteed accurate within $\pm 7\text{ ms}$, and wait $14\text{ ms}$ before publishing so no earlier event can ever carry a larger timestamp.

---

## 3. How It Works Inside

```mermaid
flowchart LR
    subgraph Physical["Physical / Bounded"]
        NTP["NTP Wall Clock<br/>(Can jump backward)"]
        TT["TrueTime [t-e, t+e]<br/>(GPS + Atomic + Commit-Wait)"]
    end
    subgraph Logical["Logical & Hybrid"]
        LC["Lamport Clock (int)<br/>a -> b => L(a) < L(b)"]
        VC["Vector Clock (N-array)<br/>Detects concurrency"]
        HLC["HLC (pt, logical)<br/>Causal + Wall-clock bound"]
    end
```

*Legend: Clock mechanisms trade hardware/latency cost (`TrueTime`) or metadata size (`Vector Clock`) for stronger ordering guarantees.*

### Core Update Rules
- **Lamport Clock:** On local event: $L \leftarrow L + 1$. On send: attach $L$. On receive $(m, L_m)$: $L \leftarrow \max(L, L_m) + 1$.
- **HLC `(pt, l)`:** Tracks $pt = \max(pt_{\text{local}}, \text{physical\_now}, pt_{\text{msg}})$. If $pt$ didn't advance, increment logical counter $l$; otherwise reset $l = 0$.

---

## 4. Worked Math / Estimation / Simulation

Calculations verified in `E:\Learning\SD-scratch\distributed_theory_part1_sim.py`:

1. **Quartz Clock Drift:**
   A standard server crystal drifting at $\pm 20\text{ ppm}$ to $\pm 50\text{ ppm}$ ($\mu\text{s/s}$) accumulates:
   - $20\text{ ppm} \times 86,400\text{ s/day} = \mathbf{1.728\text{ s/day}}$
   - $50\text{ ppm} \times 86,400\text{ s/day} = \mathbf{4.320\text{ s/day}}$
   - $200\text{ ppm} \times 86,400\text{ s/day} = \mathbf{17.280\text{ s/day}}$
   Without continuous NTP slewing, nodes diverge by seconds within a single day.

2. **TrueTime Commit-Wait Throughput Ceiling:**
   To guarantee external consistency, Spanner waits $2\epsilon$ before releasing locks/committing:
   $$\text{Max single-row tx/s} = \frac{1000\text{ ms}}{2\epsilon}$$
   - $\epsilon = 1\text{ ms} \implies 2\text{ ms}$ wait $\implies \mathbf{500\text{ tx/s}}$ max on one hot row
   - $\epsilon = 7\text{ ms} \implies 14\text{ ms}$ wait $\implies \mathbf{71.43\text{ tx/s}}$
   - $\epsilon = 100\text{ ms}$ (GPS/NTP degradation) $\implies 200\text{ ms}$ wait $\implies \mathbf{5.00\text{ tx/s}}$

3. **Vector Clock Metadata Overhead:**
   If $N = 10,000$ clients write to a Dynamo-style key, storing a full per-client vector requires $10,000 \times 8\text{ B} \approx 80\text{ KB}$ of metadata *per key*—forcing systems to bound vectors by **server/replica IDs** or prune old entries (**Dotted Version Vectors**).

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)

- **1x (Normal):** NTP keeps drift within `1–10 ms`; HLC logical counters stay near `0`; TrueTime $\epsilon \approx 1\text{–}7\text{ ms}$.
- **10x (Spike):** High message rate causes HLC logical counters $l$ to increment rapidly within the same millisecond without blocking; Vector Clocks grow if client-scoped instead of server-scoped.
- **100x (Hot-Key / Network Spike):** Commit-wait ($2\epsilon$) in TrueTime holds row locks longer, amplifying contention on hot keys. In NTP-based clusters, congested network paths skew NTP round-trip estimates, widening clock uncertainty.

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **NTP Backward Step** | Negative durations; LWW drops newer writes | `ntpd` steps clock backward after drift | Use **monotonic clock** (`CLOCK_MONOTONIC`) for durations; use **HLC** or consensus sequence for ordering |
| **Clock-Skew Spike in HLC** | Node with clock 10 s ahead poisons cluster HLC | Max-physical-time propagation (`pt = max(...)`) | Enforce **max clock offset bound** (e.g., CockroachDB `max_offset = 500 ms`); self-terminate node if exceeded |
| **TrueTime $\epsilon$ Spike** | Write latency jumps & hot-row throughput collapses | GPS antenna loss or NTP master unreachable | Multi-source atomic + GPS clocks; shed non-critical writes on hot keys |
| **Vector Clock Explosion** | Object size balloons with thousands of client IDs | Unbounded per-client actor IDs in vector | Scope actors to **storage nodes/replicas** (Dotted Version Vectors) and prune stale entries |

---

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **Wall Clock (NTP + LWW)** | Zero extra metadata; fast local read | Silent data loss on clock skew; non-monotonic | Ephemeral caches, non-critical metrics |
| **Lamport Clock** | Tiny (1 integer); guarantees $a \rightarrow b \implies L(a) < L(b)$ | Cannot detect concurrent writes ($L(a) < L(b) \not\implies a \rightarrow b$) | Total tie-breaking order with node ID |
| **Vector Clock** | Exact causality + conflict detection | $O(N)$ metadata size per record | Small replica sets ($N \le 10$) in AP stores |
| **HLC** | Compact; tracks wall time + causality | Requires bounded clock skew (`max_offset`) | Distributed SQL (CockroachDB, YugabyteDB) |
| **TrueTime** | External consistency without central coordinator | Specialized GPS/atomic hardware + $2\epsilon$ commit wait | Global multi-region ACID (Google Spanner) |

---

## 8. When to Use (and When NOT to Use)

- **Use monotonic clocks** for all timeouts, TTLs, and latency measurements.
- **Use HLC or consensus log index** when ordering distributed database transactions.
- **Do NOT use wall-clock timestamps** (`Date.now()`) for distributed concurrency control, distributed locks, or financial ledger ordering.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why should you never measure request timeouts or cache TTLs with wall-clock time (`System.currentTimeMillis()` / `Date.now()`)?</summary>

- **Concise Answer:** Because NTP adjustments or leap seconds can jump wall-clock time backward or forward abruptly, causing negative durations or premature/stuck timeouts.
- **Go Deeper:** Always use `CLOCK_MONOTONIC` (e.g., `System.nanoTime()`, `time.monotonic()`, `process.hrtime.bigint()`) for elapsed time on a single host.
- **Common Trap:** Thinking NTP only *slews* clocks smoothly—large offsets often trigger a hard step (`settimeofday`).
</details>

<details>
<summary>2. [Intermediate] What is the limitation of Lamport timestamps compared to Vector Clocks?</summary>

- **Concise Answer:** Lamport clocks give a one-way implication: $a \rightarrow b \implies L(a) < L(b)$, but $L(a) < L(b)$ does **not** tell you whether $a$ caused $b$ or they were concurrent.
- **Go Deeper:** Vector Clocks provide the bidirectional iff: $a \rightarrow b \iff V(a) < V(b)$, allowing a database to detect concurrent conflicting writes and preserve siblings instead of silently overwriting one.
- **Common Trap:** Claiming Lamport clocks can detect concurrent conflicts.
</details>

<details>
<summary>3. [Intermediate] How does Google Spanner achieve external consistency without a single global lock manager?</summary>

- **Concise Answer:** Using TrueTime's bounded uncertainty interval $[t_{\text{earliest}}, t_{\text{latest}}]$ and waiting $2\epsilon$ (**commit-wait**) before making a committed transaction's writes visible.
- **Go Deeper:** By waiting until `TT.now().earliest > commit_timestamp`, any transaction $T_2$ that starts in real time after $T_1$ commits is guaranteed to receive a strictly higher timestamp $s_2 > s_1$.
- **Common Trap:** Thinking TrueTime eliminates clock uncertainty—it merely *bounds* it and pays the cost in commit latency.
</details>

<details>
<summary>4. [Advanced] What happens in an HLC cluster if one node's physical clock jumps 1 hour into the future?</summary>

- **Concise Answer:** Because HLC updates $pt = \max(pt_{\text{local}}, \text{physical}, pt_{\text{msg}})$, that rogue timestamp can spread across the cluster via messages, making future writes appear 1 hour ahead.
- **Go Deeper:** Systems like CockroachDB defend against this by configuring a strict `max_offset` (e.g., `500 ms`): if a node sees a peer or local clock offset exceeding `max_offset`, it shuts itself down rather than corrupting transaction ordering.
- **Common Trap:** Assuming HLC is completely immune to physical clock anomalies.
</details>

<details>
<summary>5. [Advanced] Why does CockroachDB use HLC + read restarts instead of TrueTime's commit-wait?</summary>

- **Concise Answer:** Commodity cloud VMs lack GPS/atomic clocks, so $\epsilon$ is much larger (`100–500 ms` vs `1–7 ms`). Paying a $2\epsilon$ commit-wait on every write would crush write latency.
- **Go Deeper:** Instead, CockroachDB commits immediately using HLC and, if a read encounters a value inside its uncertainty window `[read_ts, read_ts + max_offset]`, it restarts the read at the higher timestamp (preserving linearizability per key via Raft, while trading strict global real-time ordering across unrelated keys).
- **Common Trap:** Assuming HLC gives full external consistency for free without hardware clock bounds.
</details>

---

## 10. Further Reading
- [Time, Clocks, and the Ordering of Events in a Distributed System (Lamport, 1978)](https://lamport.azurewebsites.net/pubs/time-clocks.pdf)
- [Spanner: Google's Globally-Distributed Database (Corbett et al., OSDI 2012)](https://research.google/pubs/spanner-googles-globally-distributed-database/)
- [Logical Physical Clocks and Consistent Snapshots (HLC, Kulkarni et al., 2014)](https://cse.buffalo.edu/tech-reports/2014-04.pdf)

---

**Navigation:** [Prev: Fallacies of Distributed Computing](./00-fallacies-of-distributed-computing.md) | [Module Index](./README.md) | [Next: CAP and PACELC Theorems](./02-cap-and-pacelc-theorems.md)
