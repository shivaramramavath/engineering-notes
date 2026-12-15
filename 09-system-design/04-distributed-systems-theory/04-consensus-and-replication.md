# Consensus and Replication

> How distributed nodes agree on a single replicated log despite crashes and packet loss—covering Paxos, Raft, Zab, quorums, and why batching + fsync dictate throughput.

| Metadata | Value |
| :--- | :--- |
| **Category** | Distributed Theory |
| **Level** | Advanced |
| **Prerequisites** | [02 — CAP and PACELC Theorems](./02-cap-and-pacelc-theorems.md), [03 — Consistency Models](./03-consistency-models.md) |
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

**Distributed Consensus** ensures a group of $N$ nodes agrees on a single sequence of values (Replicated State Machine) even if up to $f$ nodes crash or messages are delayed. For crash-fault tolerance (non-Byzantine), consensus requires:
$$N = 2f + 1 \quad \text{and} \quad \text{Quorum } Q = f + 1 = \lfloor N/2 \rfloor + 1$$
Because any two quorums of size $f + 1$ share at least **one overlapping node**, no two conflicting decisions can both reach a majority.

The **FLP Impossibility Result** (Fischer, Lynch, Paterson, 1985) proves no *deterministic* consensus protocol can guarantee both **safety** (never agree on wrong value) and **liveness** (eventually decide) in a purely asynchronous network with even 1 unannounced crash. Practical protocols (**Paxos, Raft, Zab**) guarantee **safety always** and achieve **liveness** using randomized timeouts.

---

## 2. Intuition & Mental Model

Think of a parliament of 5 judges recording laws into identical ledgers:
- A law is only enacted when a **majority (3 of 5)** judges sign it into their ledger.
- Even if 2 judges go home sick, the remaining 3 can still pass laws.
- When a new Speaker (Leader) is elected, they must first collect signatures from 3 judges—which guarantees they see *every* law already passed by any previous majority, because two sets of 3 out of 5 must overlap by at least 1 judge.

---

## 3. How It Works Inside

```mermaid
sequenceDiagram
    participant C as Client
    participant L as Raft Leader
    participant F1 as Follower 1
    participant F2 as Follower 2
    C->>L: Write(x=5)
    L->>L: Append to WAL + fsync
    par Replicate to Quorum
        L->>F1: AppendEntries(term, idx, x=5)
        L->>F2: AppendEntries(term, idx, x=5)
    end
    F1-->>L: ACK (fsynced)
    L->>L: Commit (2/3 Quorum) & Apply
    L-->>C: 200 OK
```

*Legend: Leader appends locally, replicates in parallel, commits once a majority (Leader + 1 Follower in a 3-node cluster) acknowledges, then applies to state machine.*

### Protocol Comparison
- **Multi-Paxos:** Classic quorum consensus; allows out-of-order log slots and flexible leaderless/multi-leader variants, but notoriously underspecified for production edge cases.
- **Raft (etcd, CockroachDB, Kafka KRaft):** Decomposes consensus into Leader Election, Log Replication, and Safety; enforces **strict in-order log** and **leader completeness** (only a node with the most up-to-date log can win election).
- **Zab (ZooKeeper Atomic Broadcast):** Designed specifically for primary-backup state machines; guarantees **FIFO client order** and **primary-order prefix property** across epoch transitions.

---

## 4. Worked Math / Estimation / Simulation

Calculations verified in `E:\Learning\SD-scratch\distributed_theory_part1_sim.py`:

1. **Cluster Sizing & Fault Tolerance:**
   - **3 nodes:** Quorum = $2$, tolerates $f = 1$ failure, leader fan-out = $2$ RPCs/batch.
   - **5 nodes:** Quorum = $3$, tolerates $f = 2$ failures, leader fan-out = $4$ RPCs/batch.
   - **7 nodes:** Quorum = $4$, tolerates $f = 3$ failures, leader fan-out = $6$ RPCs/batch.
   *(Why clusters rarely exceed 5–7 nodes: every added node increases leader fan-out and tail-latency quorum wait while diminishing marginal availability.)*

2. **Batching & Pipelining Throughput:**
   Assume cross-AZ RTT = `2 ms` and NVMe `fsync` = `1 ms` -> `3 ms` per unbatched commit cycle:
   - `batch = 1` -> $\frac{1000}{3} \approx \mathbf{333\text{ ops/s}}$
   - `batch = 10` -> $\mathbf{3,333\text{ ops/s}}$
   - `batch = 100` -> $\mathbf{33,333\text{ ops/s}}$
   - `batch = 500` -> $\mathbf{166,667\text{ ops/s}}$
   Production consensus engines (etcd, TiKV, KRaft) achieve high throughput exclusively through **group commit (batching)** and **pipelining** `AppendEntries` RPCs.

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)

- **1x (Normal):** Leader batches writes over `1–2 ms`; quorum commits finish in `~3–5 ms`.
- **10x (Spike):** Batch sizes grow automatically (group commit absorbs concurrency without adding `fsync` calls!). Leader NIC egress ($N-1$ copies) and disk IOPS begin to warm up.
- **100x (Saturation):** A single consensus group hits a hard ceiling on **leader CPU, NIC bandwidth, or WAL disk `fsync`**. Consensus does *not* scale horizontally by adding more replicas to one group (that makes it *slower*); you must **shard into multiple independent Raft groups** (e.g., CockroachDB Ranges, TiKV Regions).

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Leader WAL Disk Stall** | Entire cluster stalls for seconds | Slow `fsync` on leader's NVMe/EBS volume | Separate WAL onto dedicated fast NVMe; **CheckQuorum** + leadership transfer on slow disk |
| **Dueling Elections (Livelock)** | Repeated term increments, zero commits | Split votes under high load or symmetric timeouts | **Randomized election timeouts** (e.g., `150–300 ms`) + **Pre-Vote** |
| **Follower Catch-Up Storm** | New/restarted node saturates leader NIC | Leader streams full snapshot + WAL during 10x traffic | **Rate-limit snapshot transfers**; use **Learner (non-voting)** role until caught up |
| **Single-Group Hotspot** | One hot key bottlenecks entire shard | All writes serialize through one Raft leader | Split hot range (**Range Splitting**) or shard keys with hash prefixes |

---

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **Raft / Multi-Paxos** | Strong consistency; automatic failover | Single-leader write bottleneck; quorum RTT | Metadata stores (etcd), NewSQL shards |
| **Async Primary-Backup** | Lowest write latency; simple | Potential data loss on primary crash | Non-critical logs, read-heavy caches |
| **Leaderless Quorum (Dynamo)** | No leader failover pause; multi-writer | Conflicts/read repair; no multi-key tx | High-availability KV stores (Cassandra) |

---

## 8. When to Use (and When NOT to Use)

- **Use Consensus (Raft/Paxos/Zab)** for cluster metadata, service discovery, distributed locks, and strongly consistent database shards.
- **Do NOT** add 9+ voting nodes to a consensus group—use **3 or 5 voters** plus **non-voting Learner/Read-only replicas** if you need read scale.
- **Do NOT** put bulk blob/media data inside a Raft log—store blobs in object storage and commit only metadata pointers via consensus.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why do Raft and Paxos almost always use odd numbers of nodes (3 or 5) instead of even numbers (4 or 6)?</summary>

- **Concise Answer:** A 4-node cluster has quorum 3 (tolerates $4 - 3 = 1$ failure)—the exact same fault tolerance as a 3-node cluster, but with higher replication cost and a 2-2 split risk.
- **Go Deeper:** Similarly, 6 nodes (quorum 4, $f=2$) gives no better fault tolerance than 5 nodes (quorum 3, $f=2$).
- **Common Trap:** Thinking 4 nodes gives "halfway between 3 and 5" fault tolerance.
</details>

<details>
<summary>2. [Intermediate] Why does adding more voting replicas to a Raft cluster *reduce* write throughput instead of increasing it?</summary>

- **Concise Answer:** Every write still goes through the **single leader**, which must now serialize and send `AppendEntries` to more followers ($N-1$ fan-out) and wait for a larger quorum.
- **Go Deeper:** To scale writes, you must **partition (shard)** data across multiple independent Raft groups (Multi-Raft), not grow one group.
- **Common Trap:** Confusing Raft replication (fault tolerance) with sharding (throughput scaling).
</details>

<details>
<summary>3. [Intermediate] What is the FLP Impossibility Theorem, and how does Raft work around it?</summary>

- **Concise Answer:** FLP proves no deterministic protocol can guarantee both safety and liveness in an asynchronous network if even one node can crash. Raft guarantees **safety deterministically** and uses **randomized election timeouts** to achieve liveness with probability 1.
- **Go Deeper:** Randomization breaks symmetry between competing candidates so split votes resolve quickly in practice.
- **Common Trap:** Claiming FLP means consensus is impossible in real systems—it only rules out *deterministic* liveness in *purely asynchronous* models.
</details>

<details>
<summary>4. [Advanced] What happens if you run a 3-node Raft cluster across 2 Availability Zones (2 nodes in AZ-1, 1 node in AZ-2)?</summary>

- **Concise Answer:** If AZ-1 fails, only 1 node remains in AZ-2 (< quorum 2), so the **entire cluster loses write availability**.
- **Go Deeper:** You must spread 3 nodes across **3 independent failure domains (3 AZs)** so losing any 1 AZ leaves 2 nodes (quorum). If you only have 2 AZs, a 3rd lightweight witness/arbiter is needed in a 3rd zone.
- **Common Trap:** Deploying 3 nodes in 2 AZs and assuming "multi-AZ" means HA.
</details>

<details>
<summary>5. [Advanced] How does Apache Kafka 4.0's KRaft mode improve over the legacy ZooKeeper architecture?</summary>

- **Concise Answer:** KRaft replaces the external ZooKeeper ensemble with an internal event-sourced Raft metadata log inside Kafka brokers, eliminating dual-system operational overhead and metadata divergence.
- **Go Deeper:** Instead of ZooKeeper watches and slow controller failovers loading millions of partition states, standby KRaft controllers stay hot in-memory by tailing the Raft metadata log, cutting failover from minutes to milliseconds. (Verified in `SD_FACTS.md`—Kafka 4.0 removes ZooKeeper completely.)
- **Common Trap:** Thinking KRaft uses Raft for *every* data partition's replication—KRaft is for the **cluster metadata quorum**, while data partitions still use Kafka's ISR replication.
</details>

---

## 10. Further Reading
- [In Search of an Understandable Consensus Algorithm (Raft, Ongaro & Ousterhout, USENIX ATC 2014)](https://raft.github.io/raft.pdf)
- [Apache Kafka KRaft Documentation](https://kafka.apache.org/)
- [Paxos Made Simple (Lamport, 2001)](https://lamport.azurewebsites.net/pubs/paxos-simple.pdf)

---

**Navigation:** [Prev: Consistency Models](./03-consistency-models.md) | [Module Index](./README.md) | [Next: Leader Election and Split-Brain](./05-leader-election-and-split-brain.md)
