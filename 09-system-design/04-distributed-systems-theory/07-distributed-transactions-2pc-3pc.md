# Distributed Transactions: 2PC and 3PC

> How Two-Phase Commit (2PC) achieves atomic commit across multiple databases, why it blocks on coordinator failure and collapses under 10x–100x lock contention, and why Three-Phase Commit (3PC) isn't safe in real networks.

| Metadata | Value |
| :--- | :--- |
| **Category** | Distributed Theory |
| **Level** | Advanced |
| **Prerequisites** | [04 — Consensus and Replication](./04-consensus-and-replication.md), [DBMS Transactions](../../07-cs-fundamentals/dbms/04-transactions-and-concurrency/README.md) |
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

When an operation must atomically update **two or more independent shards or databases** (e.g., debiting Shard A and crediting Shard B), a single-node ACID transaction cannot span both machines. **Two-Phase Commit (2PC)** is an atomic commitment protocol ensuring either **all** participants commit or **all** abort:
- **Phase 1 (Prepare / Voting):** Coordinator asks all participants if they can commit. Each participant acquires locks, writes undo/redo records to its WAL (`fsync`), and replies `YES` (a binding promise it will not unilaterally abort) or `NO`.
- **Phase 2 (Commit / Abort):** If *all* vote `YES`, coordinator logs `COMMIT` (`fsync`) and instructs all participants to commit and release locks. If *any* votes `NO` or times out, coordinator logs `ABORT` and instructs all to roll back.

**Three-Phase Commit (3PC)** adds a `Pre-Commit` phase to avoid blocking if the coordinator crashes, assuming bounded network delays. Because real networks are asynchronous (partitions happen), 3PC can still violate atomicity during a partition—so **production systems use 2PC over Raft/Paxos** (replicated coordinator) or **Sagas**, almost never 3PC.

---

## 2. Intuition & Mental Model

Think of 2PC like a traditional wedding ceremony:
- **Phase 1 (Prepare):** The officiant asks both partners, *"Do you take this person...?"* Once Partner A says *"I do"* (`YES`), Partner A cannot unilaterally walk away—they are locked in waiting for the officiant's final pronouncement.
- **Phase 2 (Commit):** Only after *both* say *"I do"* does the officiant declare *"I now pronounce you married."*
- **The Blocking Trap:** If the officiant faints (coordinator crashes) right after both partners said *"I do"*, the partners are stuck standing at the altar holding locks indefinitely—because neither knows whether the officiant privately wrote down "Married" before fainting!

---

## 3. How It Works Inside

```mermaid
sequenceDiagram
    participant C as Coordinator
    participant P1 as Participant 1
    participant P2 as Participant 2
    C->>P1: Prepare(tx_1)
    C->>P2: Prepare(tx_1)
    P1-->>C: YES (WAL fsynced, Locks held)
    P2-->>C: YES (WAL fsynced, Locks held)
    Note over C: Log COMMIT + fsync (Point of No Return)
    C->>P1: Commit(tx_1)
    C->>P2: Commit(tx_1)
    P1-->>C: ACK (Locks released)
    P2-->>C: ACK (Locks released)
```

*Legend: Between `YES` and `Commit`, participants hold row locks in an **in-doubt** state; if `Coordinator` crashes here without replication, locks remain stuck until recovery.*

---

## 4. Worked Math / Estimation / Simulation

Calculations verified in `E:\Learning\SD-scratch\distributed_theory_part1_sim.py`:

1. **2PC Lock-Hold Duration & Hot-Row Throughput Ceiling:**
   A participant holds row locks across: `Prepare RTT + Participant fsync + Coordinator fsync + Commit RTT`:
   - **Same-DC / Cross-AZ (`2 ms + 1 ms + 1 ms + 2 ms = 6 ms`):**
     $$\text{Max single-row tx/s} = \frac{1000}{6} = \mathbf{166.67\text{ tx/s}}$$
   - **Cross-Region (`150 ms + 1 ms + 1 ms + 150 ms = 302 ms`):**
     $$\text{Max single-row tx/s} = \frac{1000}{302} = \mathbf{3.31\text{ tx/s}}$$
   - **Slow Participant / GC Spike (`500 ms` hold):**
     $$\text{Max single-row tx/s} = \frac{1000}{500} = \mathbf{2.00\text{ tx/s}}$$

2. **Little's Law Queue Explosion ($L = \lambda W$):**
   If a hot merchant account normally sees $\lambda = 50\text{ tx/s}$ (safe under $166.67\text{ tx/s}$), a **10x spike** ($\lambda = 500\text{ tx/s}$) exceeds capacity by $3\times$. Queued transactions waiting for locks grow without bound, exhausting DB connection pools within seconds.

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)

- **1x (Normal):** Cross-AZ 2PC finishes in `6–10 ms`; low contention keeps lock queues empty.
- **10x (Spike):** One slow participant (GC pause, disk stall) stretches lock-hold time $W$ for *every* transaction touching that shard, causing a **lock convoy** across unrelated rows sharing connection pools.
- **100x (Flash Crowd):** End-to-end availability collapses because 2PC multiplies failure probability across all $N$ participants (`100%` of participants must be healthy for Phase 1 to succeed) and hot-row throughput drops to single digits.

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Coordinator Crash (In-Doubt Locks)** | Rows stay locked for minutes/hours | Coordinator dies after `YES` votes, before sending `COMMIT` | Replicate coordinator state via **Raft/Paxos** (Spanner/CockroachDB style) |
| **Straggler Participant** | All 2PC transactions stall at slowest node's speed | 2PC waits for *all* $N$ participants to vote | Tight `Prepare` timeouts + abort fast; avoid cross-region 2PC on hot paths |
| **Lock Convoy Under 10x Spike** | DB connection pools exhaust (`max_connections`) | Long lock-hold times + Little's Law queue buildup | Replace 2PC with **Sagas** (no cross-service locks) or **single-shard placement** |
| **3PC Split-Brain Commit** | Half of participants commit, half abort | Network partition fools 3PC timeout into committing | Never use 3PC in asynchronous networks; use **Paxos/Raft-backed 2PC** |

---

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **Classic 2PC (XA)** | Strong cross-DB atomicity | Blocking coordinator; terrible tail latency & lock hold | Low-QPS internal legacy integrations |
| **2PC over Raft/Paxos** (Spanner, CockroachDB) | Non-blocking coordinator; ACID across shards | High cross-AZ/region RTT cost on contended rows | Distributed SQL needing strict serializability |
| **3PC** | Non-blocking in *synchronous* networks | Unsafe under real network partitions | Theoretical study only |
| **Saga Pattern** | No distributed locks; high availability & throughput | Eventual consistency; requires compensations | Microservices, high-QPS e-commerce/payments |

---

## 8. When to Use (and When NOT to Use)

- **Use 2PC (with Raft-replicated coordinator)** inside a single distributed database (Spanner, CockroachDB, TiDB) where shards are co-designed and latency is controlled.
- **Do NOT** use XA / 2PC across independent **microservices**, third-party APIs (Stripe/Twilio), or high-contention flash-sale paths—use the **Saga Pattern** + **Outbox** instead.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why is Two-Phase Commit called a "blocking" protocol?</summary>

- **Concise Answer:** If the coordinator crashes after participants have voted `YES` in Phase 1 and before Phase 2 (`COMMIT`/`ABORT`) is delivered, participants cannot safely commit or abort on their own—they must hold locks and block until the coordinator recovers.
- **Go Deeper:** Because a participant that voted `YES` doesn't know if *another* participant voted `NO` (causing abort) or if the coordinator already logged `COMMIT` before crashing.
- **Common Trap:** Thinking a participant can just time out and roll back after voting `YES`—that would violate atomicity if other participants already committed.
</details>

<details>
<summary>2. [Intermediate] How do modern distributed SQL databases (Spanner, CockroachDB) make 2PC non-blocking?</summary>

- **Concise Answer:** By replicating both the **coordinator** and **each participant** using Raft or Paxos. If the coordinator node crashes, its Raft group immediately elects a new leader with the exact same `COMMIT`/`ABORT` log state.
- **Go Deeper:** This combines consensus (fault-tolerant state) with 2PC (atomic commitment across independent consensus groups).
- **Common Trap:** Thinking Spanner uses Raft *instead* of 2PC—it uses **2PC across Paxos groups**.
</details>

<details>
<summary>3. [Intermediate] Why is Three-Phase Commit (3PC) rarely used in production despite claiming to be non-blocking?</summary>

- **Concise Answer:** 3PC assumes bounded network delay (synchronous network). During a real asynchronous network partition, one side can time out and `COMMIT` while the other side aborts, violating atomicity.
- **Go Deeper:** It also adds an extra network round-trip (`CanCommit` -> `PreCommit` -> `DoCommit`), hurting normal-case latency.
- **Common Trap:** Assuming 3PC is strictly better than 2PC in cloud environments.
</details>

<details>
<summary>4. [Advanced] Why does 2PC throughput collapse on a hot row when moving from single-AZ to multi-region?</summary>

- **Concise Answer:** Because locks are held for at least `2 * RTT` (Prepare + Commit). Moving from `2 ms` cross-AZ RTT to `150 ms` cross-region RTT drops maximum single-row throughput from `~167 tx/s` to `~3.3 tx/s`!
- **Go Deeper:** Under a 10x spike, transactions queue up behind that `302 ms` lock window, exhausting connection pools across the service.
- **Common Trap:** Sizing distributed transaction capacity using local single-node TPS benchmarks.
</details>

<details>
<summary>5. [Advanced] You have two microservices (Orders DB and Inventory DB). Why shouldn't you use XA/2PC between them?</summary>

- **Concise Answer:** Microservices own independent databases and failure domains; XA/2PC couples their availability (`A_total = A_1 * A_2`), holds long-lived DB locks across service boundaries, and cannot span non-XA external APIs.
- **Go Deeper:** Instead, use **Transactional Outbox + Saga** (see [08 — Saga Pattern](./08-saga-pattern-and-compensating-actions.md) and [10 — Outbox and CDC](./10-outbox-and-cdc-patterns.md)).
- **Common Trap:** Suggesting distributed 2PC across heterogeneous services in a microservice system design interview.
</details>

---

## 10. Further Reading
- [Consensus on Transaction Commit (Gray & Lamport, 2006)](https://lamport.azurewebsites.net/pubs/paxos-commit.pdf)
- [CockroachDB Transaction Layer Architecture](https://www.cockroachlabs.com/docs/stable/architecture/transaction-layer)
- [Spanner: Google's Globally-Distributed Database (Corbett et al., OSDI 2012)](https://research.google/pubs/spanner-googles-globally-distributed-database/)

---

**Navigation:** [Prev: Distributed Locking and Leases](./06-distributed-locking-and-leases.md) | [Module Index](./README.md) | [Next: Saga Pattern and Compensating Actions](./08-saga-pattern-and-compensating-actions.md)
