# 04 — Distributed Systems & Consistency Cheatsheet

> CAP, PACELC, consistency models, quorum math, Raft/Paxos, logical clocks, CRDTs, and distributed transactions.

---

## 1. CAP & PACELC Quick Reference

- **CAP Theorem:** Under a network **Partition (`P`)**, choose **Consistency (`C`)** (reject/block minority) or **Availability (`A`)** (serve potentially stale data). *Note: `P` is not optional in distributed systems.*
- **PACELC Extension:** If **P**, choose **A** or **C**; **E**lse (normal operation), choose **L**atency or **C**onsistency.

| System | PACELC Classification | Practical Meaning |
| :--- | :--- | :--- |
| **DynamoDB / Cassandra / ScyllaDB** | **PA/EL** (tunable to **PC/EC**) | Default fast, available writes; `QUORUM` trades latency for consistency |
| **PostgreSQL (Sync Replica) / Spanner** | **PC/EC** | Always consistent; pays cross-AZ/region RTT on writes |
| **MongoDB (default)** | **PA/EC** | Primary-based; waits for acks in normal mode, prioritizes availability/rollback on partition |
| **ZooKeeper / etcd / Kafka KRaft** | **PC/EC** | Raft/ZAB consensus; minority partition cannot elect leader or commit |

---

## 2. Consistency Models (Strongest -> Weakest)

| Model | Guarantee | Typical Cost | Use Case |
| :--- | :--- | :--- | :--- |
| **Linearizability** | Every op appears atomic at a single global timestamp | Consensus RTT (`2–150 ms`) | Distributed locks, leader election, bank balances |
| **Sequential** | All nodes see same order, not necessarily real-time | Lower than linearizable | Ordered event logs within a shard |
| **Causal** | Causally related ops seen in order; concurrent ops may differ | Vector clocks / Lamport timestamps | Comment threads (reply after parent) |
| **Read-Your-Writes** | User always sees their own latest mutations | Sticky routing or version token | User profile edits, posting a tweet |
| **Eventual** | Replicas converge if writes stop | `< 1 ms` local write | View counters, DNS, shopping cart (with CRDT) |

---

## 3. Quorum & Consensus Math

- **Quorum Formula:** `W + R > N` guarantees at least 1 overlapping node with the latest write (e.g., `N = 3, W = 2, R = 2`).
- **Sloppy Quorum & Hinted Handoff:** Write to `W` reachable nodes outside preference list when partition occurs; maximizes availability (`PA`), sacrifices strict `C`.
- **Raft / Paxos:** Requires `2F + 1` nodes to tolerate `F` crash failures (`3` nodes -> `F=1`; `5` nodes -> `F=2`). Even node counts (`4`) give same fault tolerance as `3` while shrinking quorum availability.

---

## 4. Consistency & Transaction Decision Tree

```mermaid
flowchart TD
    A["Need multi-node coordination?"] --> B{"Single-region, strict ACID?"}
    B -->|Yes| C["2PC / Spanner / CockroachDB<br/>or single-shard PostgreSQL"]
    B -->|No| D{"Cross-service workflow?"}
    D -->|Yes| E["Saga Pattern + Outbox<br/>(Choreography or Orchestration)"]
    D -->|No| F{"Concurrent offline/multi-master?"}
    F -->|Yes| G["CRDTs (G-Counter, OR-Set, LWW)"]
    F -->|No| H["Quorum KV (W + R > N)<br/>+ Fencing Tokens"]
```
*Legend: Prefer Sagas + Idempotency over distributed 2PC across microservices; use fencing tokens whenever holding distributed locks.*

---

## 5. Clocks, Locks & Distributed Transactions

| Primitive | Key Pitfall | Production Fix |
| :--- | :--- | :--- |
| **Wall Clock (NTP)** | Skew (`10–250 ms`), backward jumps | Never order distributed events by wall clock; use **Lamport/HLC** or **TrueTime** |
| **Distributed Lock (Redlock / etcd)** | GC pause expires TTL -> two clients think they hold lock | **Fencing tokens** (monotonically increasing token checked by storage layer) |
| **2PC (Two-Phase Commit)** | Coordinator crash leaves participants locked & blocked | Use only inside tightly coupled DBs with Raft-replicated coordinators |
| **Saga (Orchestration / Choreography)** | No isolation (dirty reads between steps) | Semantic locks (`PENDING` state), idempotent compensating actions |

---

## 6. Behavior Under 10x and 100x Unexpected Traffic

| Load / Failure | Distributed Systems Impact | Mitigation |
| :--- | :--- | :--- |
| **10x Write Spike on Consensus** | Raft/Paxos leader saturates network/fsync; heartbeats miss -> spurious leader elections | Batch/group-commit proposals, separate Raft heartbeat priority, shard keys |
| **100x Split-Brain / Partition** | Clients retry against stale minority; thundering herd on leader re-election | Pre-vote extension in Raft, lease-based reads, jittered client reconnects |
| **Quorum Tail Latency** | `W = 2, R = 2` waits for slowest of 2 nodes; p99 spikes if 1 AZ degrades | Speculative/hedged reads to 3rd replica, local-quorum (`LOCAL_QUORUM`) |

---

## 7. Quick Failure-Mode Checklist
- **Using `N = 3, W = 1, R = 1`?** Silent stale reads and lost updates on concurrent writes; use `W = 2, R = 2` or CRDTs.
- **No fencing token on Redis lock?** A 5-second JVM/Go GC pause will corrupt your database.
- **Forgetting Transactional Outbox with Sagas?** Writing DB then publishing to Kafka without outbox loses events on crash.

---

**Navigation:** [Previous: 03 Caching & Invalidation Cheatsheet](./03-caching-and-invalidation-cheatsheet.md) | [Module Index](./README.md) | [Next: 05 Messaging & Streaming Cheatsheet](./05-messaging-and-streaming-cheatsheet.md)
