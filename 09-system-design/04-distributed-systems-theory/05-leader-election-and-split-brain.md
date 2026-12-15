# Leader Election and Split-Brain

> Why having two nodes simultaneously believe they are the leader ("split-brain") silently corrupts data—and how leases, consensus terms, and fencing tokens eliminate the danger.

| Metadata | Value |
| :--- | :--- |
| **Category** | Distributed Theory |
| **Level** | Intermediate |
| **Prerequisites** | [01 — Time, Clocks, and Ordering](./01-time-clocks-and-ordering.md), [04 — Consensus and Replication](./04-consensus-and-replication.md) |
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

Many distributed architectures (databases, cron schedulers, stream consumers, shard coordinators) designate a single **leader** to serialize writes or own a partition. **Leader election** chooses that leader automatically when the previous leader fails.

**Split-brain** occurs when two (or more) nodes simultaneously act as leader—typically due to a network partition, an asymmetric link, or a long Stop-The-World (STW) garbage-collection pause. Without **fencing**, the deposed "zombie" leader continues writing to shared storage, overwriting or corrupting state written by the new leader.

Production coordination systems (**ZooKeeper**, **etcd**, **Consul**) prevent split-brain by combining:
1. **Quorum-backed Ephemeral Leases:** Only a majority quorum can grant or renew a leadership lease.
2. **Monotonic Fencing Tokens (Epochs / Terms):** Every leadership election increments a strictly increasing integer (`term` / `zxid` / `revision`). Downstream storage rejects any write carrying a stale token.

---

## 2. Intuition & Mental Model

Imagine a hotel room with a keycard:
- **Without Fencing:** Guest A's keycard expires at noon, and Guest B checks in at 12:01. If Guest A was asleep inside (a GC pause) and wakes up at 12:05, Guest A can still rearrange the furniture unless the door lock invalidates old keycards.
- **With Fencing Tokens:** Every new check-in programs the door lock with a strictly higher keycard generation (`epoch = 34`). The moment Guest B (`epoch = 34`) touches the door, Guest A's old card (`epoch = 33`) is permanently rejected.

---

## 3. How It Works Inside

```mermaid
sequenceDiagram
    participant L1 as Old Leader (Token 33)
    participant Coord as etcd / ZooKeeper
    participant L2 as New Leader (Token 34)
    participant Store as Storage Engine
    Note over L1: STW GC Pause (12s) > Lease (10s)
    Coord->>L2: Elect Leader + Issue Token 34
    L2->>Store: Write(data, token=34)
    Store-->>L2: OK (highest_token = 34)
    Note over L1: Wakes up, thinks still leader!
    L1->>Store: Write(stale, token=33)
    Store-->>L1: REJECTED (33 < 34)
```

*Legend: Even when a STW GC pause causes `Old Leader` and `New Leader` to overlap in real time, `Storage Engine` enforces monotonicity via the fencing token.*

---

## 4. Worked Math / Estimation / Simulation

Calculations verified in `E:\Learning\SD-scratch\distributed_theory_part1_sim.py`:

1. **Dual-Leader Overlap Window (STW GC Pause vs Lease):**
   - Suppose leader lease TTL $T_L = 10.0\text{ s}$ and heartbeat/renew interval $T_H = 2.0\text{ s}$.
   - Leader renews at $t = 0\text{ s}$ (lease valid until $t = 10.0\text{ s}$), then enters a **$12.0\text{ s}$ Stop-The-World GC pause** (or OS swap stall).
   - Coordinator expires the lease at $t = 10.0\text{ s}$ and elects **Leader 2** at $t = 10.0\text{ s}$.
   - Leader 1 wakes up at $t = 12.0\text{ s}$, checks its local clock? Even worse: if it didn't check *before* sending the RPC (or checked right before pausing), it overlaps with Leader 2 for **$12.0 - 10.0 = 2.0\text{ s}$** without fencing!

2. **Safe Lease Timing Budget:**
   To avoid false elections under normal jitter, set $T_L \ge 3\text{–}5 \times T_H$ (e.g., `2 s` heartbeat, `10 s` lease). Never rely on lease timing alone for safety—always pair with a **fencing token** checked by the storage layer.

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)

- **1x (Normal):** A single 3–5 node etcd/ZooKeeper cluster handles thousands of leader leases with `2–5 ms` renewal RTTs.
- **10x (Spike):** Application worker GC pressure increases; slow renewals trigger **lease expirations** and rapid leader churn across shards.
- **100x (Thundering Herd on Coordinator):** If 5,000 microservice pods all watch the same ZooKeeper/etcd key or renew `1 s` leases simultaneously after a brief network blip, the coordination cluster saturates (**herd effect**). Mitigate with **sharded locks**, **longer leases + jittered renewals**, and **Watch-based notifications** instead of polling.

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Zombie Leader Corruption** | Silent overwrites after failover | Storage does not check fencing token | Enforce `if token < max_seen_token: reject` at the storage/DB layer |
| **2-Node Split-Brain** | Both nodes promote themselves to primary | 2-node cluster without external witness/quorum | Use **odd-numbered quorum (3+)** or an external **witness/STONITH** |
| **GC-Induced Failover Storm** | Leadership bounces between nodes every 10 s | Heap pressure during traffic spike triggers STW GC > lease | Tune GC / move to off-heap, increase lease TTL, shed load before OOM/GC thrash |
| **ZooKeeper/etcd Herd** | Coordinator CPU 100% after reconnect | Thousands of clients polling/re-electing on same key | Use **sequential ephemeral nodes** (watch only predecessor) + jittered backoff |

---

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **Quorum Lease + Fencing Token** (etcd/ZK) | Safe against GC pauses and partitions | Requires storage layer to validate tokens | Database primaries, storage controllers |
| **STONITH / Power Fencing** | Physically kills old leader (IPMI/cloud API) | Slow failover (seconds); cloud API dependency | Legacy storage that lacks fencing-token support |
| **Leaderless / Active-Active** | No election pause; no single leader bottleneck | Harder conflict resolution (CRDTs/quorums) | Stateless services, AP KV stores |

---

## 8. When to Use (and When NOT to Use)

- **Use Leader Election + Fencing** when exactly one worker should own a stateful resource (shard primary, singleton cron, Kafka partition consumer).
- **Do NOT** elect a leader for **stateless** HTTP/gRPC services—load-balance across all healthy instances instead.
- **Do NOT** use a 2-node active-passive setup with local heartbeats and no 3rd quorum witness.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why can't two nodes safely elect a leader using only a heartbeat link between themselves?</summary>

- **Concise Answer:** If the link between Node A and Node B breaks, both nodes think the other crashed and both promote themselves to leader—classic split-brain.
- **Go Deeper:** You need at least **3 nodes (quorum = 2)** or an external consensus coordinator (etcd/ZooKeeper) so at most one side can hold a majority.
- **Common Trap:** Relying on a single heartbeat cable or VIP (Virtual IP) takeover without quorum or STONITH.
</details>

<details>
<summary>2. [Intermediate] If Node A checks "is my lease still valid?" right before writing to S3/DB, why can split-brain still happen?</summary>

- **Concise Answer:** Because a **TOCTOU (Time-of-Check to Time-of-Use)** race occurs if Node A pauses (GC, OS preemption, network delay) *after* checking the lease and *before* the write reaches storage.
- **Go Deeper:** The only complete fix is passing a **fencing token** with the write so the storage server atomically rejects stale tokens.
- **Common Trap:** Thinking `if (now < lease_expiry)` in application code prevents split-brain.
</details>

<details>
<summary>3. [Intermediate] How does ZooKeeper prevent the "herd effect" during leader election with 1,000 candidates?</summary>

- **Concise Answer:** Each candidate creates an **ephemeral sequential node** (`lock-0001`, `lock-0002`, ...) and watches **only the node immediately preceding it**, rather than all 1,000 candidates watching the single leader node.
- **Go Deeper:** When the leader dies, only **one** successor (`lock-0002`) receives a watch notification, reducing wakeups from $O(N)$ to $O(1)$.
- **Common Trap:** Having every candidate watch the same `/leader` key and race to recreate it simultaneously.
</details>

<details>
<summary>4. [Advanced] What is STONITH, and when is it used instead of fencing tokens?</summary>

- **Concise Answer:** **STONITH ("Shoot The Other Node In The Head")** forcibly powers off or detaches the network/disk of the suspected old leader via hypervisor/cloud APIs (e.g., AWS EBS `detach-volume` / EC2 terminate) before promoting the new leader.
- **Go Deeper:** It is used when the downstream storage (e.g., an attached block volume or legacy DB) does not natively understand fencing tokens.
- **Common Trap:** Assuming STONITH is instantaneous—cloud control-plane APIs can lag or fail during regional incidents.
</details>

<details>
<summary>5. [Advanced] How do you handle leader election for 100,000 independent tenants or partitions without overloading etcd?</summary>

- **Concise Answer:** Do **not** run 100,000 separate etcd elections. Instead, elect a small set of **shard controllers** (or use **consistent hashing** backed by one cluster membership lease per worker pod) to assign partitions in bulk.
- **Go Deeper:** This is how Kafka KRaft and Kubernetes controllers work: membership is $O(\text{nodes})$, not $O(\text{partitions})$.
- **Common Trap:** Creating one etcd key/lease per user or per fine-grained task.
</details>

---

## 10. Further Reading
- [How to Do Distributed Locking (Martin Kleppmann, 2016)](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html)
- [ZooKeeper Recipes: Leader Election](https://zookeeper.apache.org/doc/current/recipes.html#sc_leaderElection)
- [etcd Concurrency & Leases Documentation](https://etcd.io/docs/latest/dev-guide/interacting_v3/)

---

**Navigation:** [Prev: Consensus and Replication](./04-consensus-and-replication.md) | [Module Index](./README.md) | [Next: Distributed Locking and Leases](./06-distributed-locking-and-leases.md)
