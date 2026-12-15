# Eventual Consistency & CRDTs (Conflict-Free Replicated Data Types)

> How replicas converge to the exact same state **without coordination or locks** using mathematical join-semilattices—covering G-Counter, PN-Counter, LWW-Element-Set, and OR-Set, plus tombstone blowup under 10x–100x churn.

| Metadata | Value |
| :--- | :--- |
| **Category** | Distributed Theory / Storage |
| **Level** | Advanced |
| **Prerequisites** | [09-idempotency-and-exactly-once-myth.md](./09-idempotency-and-exactly-once-myth.md), [15-quorums-sloppy-quorums-and-read-repair.md](./15-quorums-sloppy-quorums-and-read-repair.md) |
| **Time to Read** | 30–35 minutes |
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

- **Eventual Consistency (EC):** If no new updates are made to an object, all replicas will *eventually* converge to the same value. Traditional EC still needs **conflict resolution** when concurrent writes happen during a network partition (e.g., Last-Write-Wins, which can silently drop updates, or application-level sibling resolution).
- **Strong Eventual Consistency (SEC):** Any two replicas that have received the **same set of updates** (in *any* order, possibly with duplicates) are **guaranteed to be in the exact same state**—deterministically and without coordination.
- **CRDTs (Conflict-Free Replicated Data Types):** Data structures designed to achieve SEC. Because their `merge` operation is mathematically guaranteed to converge, replicas can accept writes locally at memory speed—even while partitioned—and synchronize asynchronously.

---

## 2. Intuition & Mental Model

Imagine three friends tracking the maximum temperature recorded in a city across three thermometers:
- Instead of asking a central coordinator "what's the current max?", each friend records their own local reading and periodically shares it.
- When two friends compare notes, they simply take `max(A, B)`.
- Does order matter? No: `max(28, 31) = max(31, 28) = 31` (**Commutative**).
- Does grouping matter? No: `max(max(28, 31), 25) = max(28, max(31, 25))` (**Associative**).
- What if a friend sends the same reading twice? `max(31, 31) = 31` (**Idempotent**).

Any data structure whose `merge(A, B)` is **Commutative, Associative, and Idempotent** forms a **Join-Semilattice**, and is guaranteed to converge regardless of network delays, packet reordering, or duplicate deliveries.

---

## 3. How It Works Inside

There are two flavors of CRDTs:
1. **State-based (CvRDT — Convergent):** Replicas send their full (or delta) local state; receivers apply `merge(local, remote)`. Easy to reason about over lossy networks (idempotent), but payload size grows with state.
2. **Operation-based (CmRDT — Commutative):** Replicas broadcast each update operation. Smaller messages, *but* requires **reliable, causal, exactly-once** delivery from the messaging layer.

### The 4 Classic State-Based CRDTs

```mermaid
flowchart LR
    subgraph R1["Replica A"]
        A1["G-Counter: A=5, B=2"]
    end
    subgraph R2["Replica B"]
        B1["G-Counter: A=3, B=7"]
    end
    R1 -->|"Gossip / Sync"| M["Merge: element-wise max()"]
    R2 -->|"Gossip / Sync"| M
    M --> C["Converged: A=5, B=7 -> Sum=12"]
```

*Legend: Each replica only increments its own slot; `merge` takes the element-wise `max` across all replica slots.*

1. **G-Counter (Grow-Only Counter):**
   - State: vector `V[0..N-1]` of non-negative integers (one slot per replica).
   - `increment(replica_i)`: `V[i] += 1`.
   - `value()`: $\sum_i V[i]$.
   - `merge(V1, V2)`: `result[i] = max(V1[i], V2[i])` for all $i$.

2. **PN-Counter (Positive-Negative Counter):**
   - Supports both `increment` and `decrement` by pairing **two G-Counters**: `P` (increments) and `N` (decrements).
   - `value()`: $\sum_i P[i] - \sum_i N[i]$.
   - `merge((P1, N1), (P2, N2))`: `(merge(P1, P2), merge(N1, N2))`.

3. **LWW-Element-Set (Last-Write-Wins Element Set):**
   - Maintains two sets with timestamps: `AddSet` `(element, ts)` and `RemoveSet` `(element, ts)`.
   - An element `e` is in the set if `e in AddSet` and (`e not in RemoveSet` or `ts_add(e) > ts_remove(e)`). Ties (`ts_add == ts_remove`) are broken consistently by bias (`add-wins` or `remove-wins`).
   - **Hazard:** Relies on synchronized physical clocks (NTP). Clock skew can cause an older write with a fast clock to overwrite a newer delete!

4. **OR-Set (Observed-Remove Set):**
   - Solves LWW's clock dependency and accidental resurrection using **unique tags** (e.g., UUIDv4/v7) per `add`.
   - `add(e)`: generates a fresh unique tag `t` and adds `(e, t)` to `AddSet`.
   - `remove(e)`: moves all **currently observed** tags for `e` at that replica into `RemoveSet` (tombstones).
   - `lookup(e)`: `e` is present if there exists `(e, t) in AddSet` that is *not* in `RemoveSet`.
   - **Concurrent add + remove:** If Replica A removes `e` (observing `t1`) while Replica B concurrently adds `e` (creating `t2`), `t2` is not in `RemoveSet`, so **add wins** cleanly without clocks!

---

## 4. Worked Math / Estimation / Simulation

### A. Counter State Size vs. Replica Count
For a G-Counter or PN-Counter with $N$ replicas (`8 bytes` per `uint64` slot):
- **3 replicas:** $3 \times 8\text{ B} = 24\text{ B}$ (G-Counter), $48\text{ B}$ (PN-Counter).
- **1,000 replicas (e.g., per-edge-PoP or per-client):** $1{,}000 \times 16\text{ B} = \mathbf{16\text{ KB}}$ *per counter key*! If you have `1M` active counters, metadata alone is `16 GB`.
- **Lesson:** Never key CRDT vector slots by ephemeral client/pod IDs; key by **stable region/datacenter/shard IDs** (e.g., `3–15` regions).

### B. Tombstone Metadata Growth Under 1x -> 10x -> 100x Churn
In an **LWW-Element-Set** or **OR-Set**, `remove(e)` does not delete data—it records a **tombstone** (`~32 bytes` per tag/entry) so late-arriving `add` messages don't resurrect deleted items.

| Churn Tier | Removes / Day | Tombstone Growth / Day (No GC) | 30-Day Retained Tombstones |
| :--- | :--- | :--- | :--- |
| **1x (Baseline)** | `1,000,000` | `30.5 MiB/day` | `915 MiB` |
| **10x (Spike)** | `10,000,000` | `305.2 MiB/day` | `9.15 GiB` |
| **100x (Bot / Flash Churn)** | `100,000,000` | `3,051.8 MiB/day` (`~3.0 GiB/day`) | `~91.5 GiB` |

Without **tombstone garbage collection** (e.g., causal stability / vector-clock watermarks proving all replicas have seen the delete), 100x churn exhausts RAM/disk even when the *logical* set size is tiny!

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)

- **1x:** Full-state CvRDT gossip works smoothly; small payloads (`< 1 KB`), sub-second regional convergence.
- **10x:**
  - **What saturates first:** Network bandwidth from shipping full CRDT state on every sync.
  - **Adaptation:** Switch to **Delta-State CRDTs ($\delta$-CRDTs)**—send only the *mutated delta* since the last sync rather than the entire state.
- **100x:**
  - **What saturates first:** Tombstone memory/disk in OR-Sets and vector-slot explosion if replicas scale horizontally (e.g., 500 pods).
  - **Adaptation:** Aggregate writes at regional gateways (fixed `N` regions, not `N` pods), run periodic **causal-stability tombstone compaction**, and shed/coalesce non-critical counter updates at the edge before merging.

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Tombstone Explosion (100x Churn)** | Read latency spikes 10x; OOM on replicas | `OR-Set` / `LWW-Set` retains every deleted tag forever | Implement causal-stability GC (prune tombstones older than global minimum acked vector) or use **Optimized OR-Set (Dotted Version Vectors)** |
| **Clock Skew Resurrection** | Deleted items reappear or newer writes vanish | `LWW-Element-Set` uses unsynchronized wall clocks | Use **Hybrid Logical Clocks (HLC)** or switch to **OR-Set** |
| **Replica ID Explosion** | Every counter bloats to megabytes | Autoscaling pods use ephemeral `pod_uuid` as G-Counter keys | Key counters by **datacenter/shard ID** or **Dotted Version Vectors** |
| **Sync Bandwidth Storm** | Cross-DC WAN link saturates during partition heal | Full-state CvRDTs re-sent repeatedly after partition | Use **$\delta$-CRDTs** + Merkle-tree anti-entropy ([Note 14](./14-merkle-trees-and-anti-entropy.md)) |

---

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **CRDTs (SEC)** | Zero write coordination; offline/partition-tolerant; deterministic merge | Cannot enforce global invariants (`balance >= 0`); metadata/tombstone overhead | Collaborative editing, shopping carts, likes/views, active-active multi-region |
| **Consensus (Raft/Paxos)** | Strong consistency; enforces global invariants (`balance >= 0`) | Cross-region RTT (`~150 ms`) on every write; unavailable to minority partition | Bank balances, inventory reservation, leader election |
| **LWW-Register (Simple)** | Tiny metadata (1 timestamp) | Silently loses concurrent writes; vulnerable to clock skew | User profile settings, last-seen timestamps |

---

## 8. When to Use (and When NOT to Use)

**Use CRDTs when:**
- You need **local-first / multi-region active-active writes** with sub-10ms latency and partition tolerance (AP).
- Semantics are naturally monotonic or set/counter-based (likes, carts, presence, collaborative text).

**Do NOT use CRDTs when:**
- You must enforce **hard global invariants** that span operations—e.g., *preventing double-spending*, *never overselling the last concert ticket*, or *unique username registration*. Those require consensus or single-leader serialization.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] What mathematical properties must a state-based CRDT's `merge` function satisfy?</summary>

- **Concise Answer:** **Commutativity** ($A \sqcup B = B \sqcup A$), **Associativity** ($(A \sqcup B) \sqcup C = A \sqcup (B \sqcup C)$), and **Idempotency** ($A \sqcup A = A$).
- **Go Deeper:** Together, these three properties define a **join-semilattice**, guaranteeing that replicas converge to the exact same state regardless of message order, batching, or duplicate deliveries.
- **Common Trap:** Thinking `merge` is just "pick the newer timestamp." Naive LWW loses concurrent updates unless you explicitly accept LWW semantics.
</details>

<details>
<summary>2. [Intermediate] How does a PN-Counter support decrements if CRDTs must be monotonically increasing?</summary>

- **Concise Answer:** It pairs two grow-only G-Counters: `P` (for increments) and `N` (for decrements).
- **Go Deeper:** Both `P` and `N` only ever increase monotonically. The logical counter value is `sum(P) - sum(N)`. Because both components merge via element-wise `max()`, the PN-Counter converges cleanly.
- **Common Trap:** Trying to subtract directly from a single G-Counter vector—decrementing breaks monotonicity and causes `max()` merges to undo decrements.
</details>

<details>
<summary>3. [Intermediate] Why is an OR-Set preferred over an LWW-Element-Set for a distributed shopping cart?</summary>

- **Concise Answer:** OR-Set does not depend on synchronized physical clocks and resolves concurrent `add(X)` + `remove(X)` deterministically (add-wins) using unique tags.
- **Go Deeper:** In an LWW-Element-Set, if Replica A's clock is 5 seconds fast and deletes `Item X`, a user on Replica B adding `Item X` 2 seconds later will have their add silently dropped! OR-Set tags each `add` with a unique ID, so `remove` only removes tags it has *observed*.
- **Common Trap:** Forgetting that OR-Set still accumulates tombstones/tags and needs causal-stability garbage collection.
</details>

<details>
<summary>4. [Curveball] Can you use a PN-Counter CRDT to track inventory stock so you never oversell `1` remaining item?</summary>

- **Concise Answer:** **No.** A CRDT allows concurrent decrements on partitioned replicas without coordination, so two replicas can each decrement `1 -> 0`, resulting in `-1` after merge (oversold).
- **Go Deeper:** Preventing negative stock is a **global invariant** that requires coordination (consensus/Raft, single-leader DB lock, or pre-allocating bounded stock quotas per region as a **Bounded Counter CRDT**).
- **Common Trap:** Claiming CRDTs solve all distributed state problems—they only guarantee convergence, not invariant preservation.
</details>

<details>
<summary>5. [Advanced] You deploy a G-Counter across an autoscaling Kubernetes cluster where each pod uses its `pod_id` as its vector slot. What goes wrong at 100x scale?</summary>

- **Concise Answer:** Every scale-up/down creates new `pod_id` entries that are never removed, causing the G-Counter state size to grow unboundedly (megabytes per key).
- **Go Deeper:** Vector slots must be keyed by **bounded, long-lived replica/shard IDs** (e.g., `region_id` or fixed partition IDs), not ephemeral compute instances.
- **Common Trap:** Confusing stateless compute scaling with stateful CRDT replica identity.
</details>

---

## 10. Further Reading
- [Shapiro et al., "Conflict-Free Replicated Data Types" (SSS 2011)](https://hal.inria.fr/inria-00555588/document)
- [Redis Enterprise — Active-Active Geo-Distribution (CRDTs)](https://redis.io/docs/latest/operate/rs/clusters/active-active/)
- [Quorums, Sloppy Quorums & Read Repair](./15-quorums-sloppy-quorums-and-read-repair.md)

---

**Navigation:** [Prev: Outbox & CDC Patterns](./10-outbox-and-cdc-patterns.md) | [Module Index](./README.md) | [Next: Gossip Protocols & Failure Detectors](./12-gossip-protocols-and-failure-detectors.md)
