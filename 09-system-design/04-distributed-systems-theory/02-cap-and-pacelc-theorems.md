# CAP and PACELC Theorems

> Why network partitions force an unavoidable choice between Consistency and Availability (CAP), and why even healthy networks force a latency-vs-consistency trade-off (PACELC).

| Metadata | Value |
| :--- | :--- |
| **Category** | Distributed Theory |
| **Level** | Intermediate |
| **Prerequisites** | [01 — Time, Clocks, and Ordering](./01-time-clocks-and-ordering.md) |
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

Formulated by Eric Brewer (2000) and proved by Gilbert & Lynch (2002), the **CAP Theorem** states that in a distributed data store with mutable state, during a **network partition (P)** you can guarantee at most one of:
- **Consistency (C — specifically Linearizability):** Every read receives the most recent write or an error.
- **Availability (A):** Every request received by a non-failing node returns a non-error response (without guaranteeing it contains the most recent write).

Because partitions are a physical reality of networks, "CA" does not exist in distributed systems—your real choice during a partition is **CP** (reject writes/reads on the minority side) or **AP** (serve potentially stale or conflicting data).

**PACELC** (Daniel Abadi, 2012) extends CAP to normal operation when there is *no* partition:
> **If there is a Partition (P)**, trade **Availability (A)** vs **Consistency (C)**; **Else (E)**, trade **Latency (L)** vs **Consistency (C)**.

- **PC/EC** (e.g., Spanner, CockroachDB, etcd): Rejects minority writes on partition; pays synchronous replication latency in normal operation.
- **PA/EL** (e.g., DynamoDB default reads, Cassandra `ONE`, DNS): Stays available on partition; serves fast local reads/writes in normal operation.
- **PA/EC** (e.g., MongoDB with `majority` write concern when healthy, tunable fallback): Consistent when healthy, available if configured to relax during partitions.

---

## 2. Intuition & Mental Model

Imagine two bank branches (US and EU) sharing a customer's `$100` balance, connected by a transatlantic fiber cable:
- **During a cable cut (Partition):** A customer walks into the EU branch to withdraw `$100`.
  - **CP Branch:** "Our link to US is down; we cannot verify you didn't already withdraw it there. Request rejected." (Consistent, Unavailable).
  - **AP Branch:** "Here is your `$100`!" (Available, risking a `$200` overdraft if the customer also withdrew in the US).
- **When the cable is healthy (Else):** Every synchronous confirmation between EU and US adds `~150 ms` transatlantic RTT (**EC**), whereas updating locally and syncing asynchronously takes `< 2 ms` (**EL**).

---

## 3. How It Works Inside

```mermaid
flowchart TD
    Req["Incoming Write / Read"] --> Part{"Network Partition?"}
    Part -->|Yes: CAP| CP["CP: Minority returns Error/Timeout"]
    Part -->|Yes: CAP| AP["AP: Both sides accept + diverge"]
    Part -->|No: PACELC Else| EC["EC: Wait for Quorum RTT"]
    Part -->|No: PACELC Else| EL["EL: Respond from Local Node"]
```

*Legend: CAP governs the left branch (partitioned state); PACELC adds the right branch (normal-case latency vs consistency).*

---

## 4. Worked Math / Estimation / Simulation

Calculations verified in `E:\Learning\SD-scratch\distributed_theory_part1_sim.py`:

1. **Quorum Survival Under 3-AZ Partition (5-Node Cluster, 2-2-1 Placement):**
   Quorum = $\lfloor 5/2 \rfloor + 1 = 3$ nodes.
   - **1-node AZ isolated:** Majority side has $4 \ge 3$ nodes -> **100% available** for CP writes; isolated AZ (20% of nodes) rejects writes.
   - **2-node AZ isolated:** Majority side has $3 \ge 3$ nodes -> **100% available** for CP writes; minority AZ rejects writes.
   - **3-way split (2 / 2 / 1):** No partition has 3 nodes -> **0% CP write availability**; AP continues at 100% with divergence.

2. **PACELC Latency Ceiling (Unbatched Synchronous Quorum Writes):**
   - **Cross-AZ (`PC/EC`, `RTT = 2 ms`):** Max unbatched sync writes/thread = $\frac{1000}{2} = \mathbf{500\text{ ops/s}}$
   - **Cross-Region (`PC/EC`, `RTT = 150 ms`):** Max unbatched sync writes/thread = $\frac{1000}{150} = \mathbf{6.67\text{ ops/s}}$
   This explains why global `PC/EC` systems rely heavily on **regional home placement**, **pipelining/batching**, and **bounded stale follower reads**.

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)

- **1x (Normal):** `PC/EC` pays cross-AZ RTT (`~2 ms`) effortlessly; `PA/EL` responds in `< 1 ms` locally.
- **10x (Spike):** `PC/EC` cross-AZ replication bandwidth and leader CPU saturate first; queue wait time inflates tail latency (`p99`), which can trip health-check timeouts and *look* like a partition (**grey failure**).
- **100x (Flash Crowd / Grey Partition):** Saturated NICs drop heartbeats, causing false-positive leader elections in CP systems (brief unavailability) or massive replication lag and conflicting siblings in AP systems.

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Grey / Asymmetric Partition** | Node A reaches B, B reaches C, A cannot reach C | Switch/firewall drop on one link | Use consensus with **Pre-Vote** (Raft) to avoid disruptive election storms |
| **3-Way Partition in 2-2-1** | Entire CP cluster stops accepting writes | No side holds majority ($<3$) | Place witnesses/arbiters across >= 3 failure domains; avoid even node counts |
| **AP Conflict Storm on Spike** | Hot key accumulates hundreds of siblings | Concurrent AP writes during partition/lag | Use **CRDTs** (see [11](./11-eventual-consistency-and-crdts.md)) or bounded LWW/application merge |
| **False Partition from Load** | Healthy leader loses quorum under 100x CPU spike | Heartbeats delayed in OS/NIC queue | Prioritize consensus heartbeats (QoS/separate thread pool) and shed client load |

---

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **CP / PC-EC** (etcd, Spanner, CockroachDB) | No lost/conflicting writes; linearizable | Minority unavailable on partition; quorum RTT cost | Financial ledgers, inventory, metadata/locks |
| **AP / PA-EL** (Cassandra, DynamoDB eventual) | High availability; sub-ms local latency | Stale reads; conflict resolution needed | Shopping carts, feeds, telemetry, caches |
| **Tunable Quorum** (Dynamo/Cassandra) | Per-request `R`/`W` trade-off | Easy to misconfigure (`R+W <= N` silently stale) | Mixed workloads needing per-endpoint tuning |

---

## 8. When to Use (and When NOT to Use)

- **Choose CP (`PC/EC`)** when duplicate or lost updates cost real money or violate invariants (payments, seat reservations, leader leases).
- **Choose AP (`PA/EL`)** when availability and low latency outweigh brief staleness (social likes, analytics counters, session caches).
- **Do NOT** assume "CAP is binary per database"—modern systems like DynamoDB and Cassandra let you choose per-operation (`ConsistentRead=true` vs `false`, `QUORUM` vs `LOCAL_ONE`).

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why is "CA" (Consistent + Available without Partition tolerance) not a valid choice for distributed databases?</summary>

- **Concise Answer:** Because networks inevitably drop or delay packets (partitions happen). A "CA" system only works on a single node or by pretending partitions don't exist—and the moment a partition occurs, it must still pick C or A.
- **Go Deeper:** Even a single-AZ cluster experiences top-of-rack switch reboots, BGP flaps, and packet loss. For further DBMS context, see [DBMS Distributed & NoSQL](../../07-cs-fundamentals/dbms/08-distributed-and-nosql/README.md).
- **Common Trap:** Labeling PostgreSQL single-primary with async replication as "CA"—it is actually AP (reads) or single-node (writes) with failover data loss risk.
</details>

<details>
<summary>2. [Intermediate] What does PACELC explain that CAP misses?</summary>

- **Concise Answer:** CAP only describes behaviour *during* a network partition (rare), whereas PACELC captures the everyday trade-off between **Latency (L)** and **Consistency (C)** when the network is completely healthy.
- **Go Deeper:** For example, MongoDB and Cassandra can both be configured for AP or CP on partition, yet their normal-case replication latency profiles differ dramatically depending on whether writes wait for majority (`EC`) or return after one local write (`EL`).
- **Common Trap:** Thinking a CP system is slow *only* during partitions—it pays the `EC` latency tax on *every* write.
</details>

<details>
<summary>3. [Intermediate] If a 5-node CP cluster is split into partitions of 3 nodes and 2 nodes, what happens to reads and writes on each side?</summary>

- **Concise Answer:** The 3-node majority side elects/retains a leader and serves both linearizable reads and writes; the 2-node minority side rejects writes and linearizable reads.
- **Go Deeper:** If the minority side serves *stale* local reads, it is sacrificing linearizability on reads while staying CP for writes.
- **Common Trap:** Saying the entire cluster goes down on any partition—only the minority side loses availability (unless it's a 3-way 2-2-1 split).
</details>

<details>
<summary>4. [Advanced] How can an asymmetric partition ("A reaches B, B reaches C, A cannot reach C") break naive leader election?</summary>

- **Concise Answer:** Node A keeps timing out on C and starting new elections, incrementing terms and disrupting B's leadership even though B has healthy connectivity to both A and C.
- **Go Deeper:** Raft solves this with **Pre-Vote**: A asks peers if they would vote for it *before* incrementing its term. Since B still hears from the leader, B rejects the pre-vote and prevents disruption.
- **Common Trap:** Assuming network partitions are always clean two-way cuts.
</details>

<details>
<summary>5. [Advanced] Under a 100x traffic spike, how can a healthy CP cluster accidentally trigger a self-inflicted CAP partition?</summary>

- **Concise Answer:** CPU or NIC saturation delays Raft/Paxos heartbeats past `election_timeout`, causing followers to think the leader is dead and trigger continuous re-elections.
- **Go Deeper:** During each election, writes stall. Mitigate by isolating consensus traffic on dedicated threads/queues, increasing `election_timeout` safely above GC/CPU jitter, and shedding client load at the ingress.
- **Common Trap:** Setting aggressive `100 ms` failover timeouts in cloud VMs without load isolation.
</details>

---

## 10. Further Reading
- [Brewer's Conjecture and the Feasibility of Consistent, Available, Partition-Tolerant Web Services (Gilbert & Lynch, 2002)](https://users.ece.cmu.edu/~adrian/731-sp04/readings/GL-cap.pdf)
- [Consistency Tradeoffs in Modern Distributed Database System Design (Abadi, PACELC 2012)](https://www.cs.umd.edu/~abadi/papers/abadi-pacelc.pdf)

---

**Navigation:** [Prev: Time, Clocks, and Ordering](./01-time-clocks-and-ordering.md) | [Module Index](./README.md) | [Next: Consistency Models](./03-consistency-models.md)
