# 04 — Distributed Systems Theory

> Foundational theory, coordination primitives, and consistency/reliability trade-offs for building distributed systems that survive partitions, clock skew, and 10x–100x traffic spikes.

| Metadata | Value |
| :--- | :--- |
| **Track** | `09-system-design` |
| **Module** | `04-distributed-systems-theory` |
| **Total Notes** | 17 (`00`–`16`) |
| **Prerequisites** | [00 — Foundations](../00-foundations/README.md), [01 — Networking & Edge](../01-networking-and-edge/README.md), [02 — Data Storage](../02-data-storage/README.md) |

---

## Why This Module Exists

Single-machine abstractions break the moment state crosses a network boundary. Packets drop, clocks drift, garbage-collection pauses look like node crashes, and a naive retry loop turns a 10x flash crowd into a 64x self-inflicted outage. This module bridges theoretical distributed-systems results (CAP, PACELC, FLP, consensus, CRDTs) with practical production engineering (fencing tokens, Sagas, outbox/CDC, quorum tuning, and anti-entropy).

---

## Module Index (`00`–`16`)

### Part 1: Clocks, Consistency, Consensus & Distributed Transactions (`00`–`08`)

| # | Note | Core Topics |
| :---: | :--- | :--- |
| `00` | [Fallacies of Distributed Computing](./00-fallacies-of-distributed-computing.md) | 8 fallacies, partial failure, tail-latency amplification, retry storms |
| `01` | [Time, Clocks, and Ordering](./01-time-clocks-and-ordering.md) | Quartz drift, NTP, TrueTime, Lamport timestamps, Vector Clocks, HLC |
| `02` | [CAP and PACELC Theorems](./02-cap-and-pacelc-theorems.md) | Partition tolerance, CP vs AP, PACELC (`PC/EC` vs `PA/EL`), quorum latency |
| `03` | [Consistency Models](./03-consistency-models.md) | Linearizability, Sequential, Causal, Eventual, Read-your-writes, Monotonic reads |
| `04` | [Consensus and Replication](./04-consensus-and-replication.md) | Paxos, Raft, Zab, quorums, batching/pipelining, fsync & RTT limits |
| `05` | [Leader Election and Split-Brain](./05-leader-election-and-split-brain.md) | Heartbeats, leases, STW GC pauses, fencing tokens, ZooKeeper/etcd |
| `06` | [Distributed Locking and Leases](./06-distributed-locking-and-leases.md) | Redlock debate, Chubby/etcd leases, fencing, hot-lock backoff + jitter |
| `07` | [Distributed Transactions: 2PC and 3PC](./07-distributed-transactions-2pc-3pc.md) | Two-Phase Commit, coordinator blocking, 3PC limits, lock-hold collapse |
| `08` | [Saga Pattern and Compensating Actions](./08-saga-pattern-and-compensating-actions.md) | Orchestration vs Choreography, semantic locks, pivot transactions, retries |

### Part 2: Messaging Guarantees, Eventual Consistency & Partitioning (`09`–`16`)

| # | Note | Core Topics |
| :---: | :--- | :--- |
| `09` | [Idempotency and the Exactly-Once Myth](./09-idempotency-and-exactly-once-myth.md) | At-most-once, at-least-once, idempotency keys, deduplication |
| `10` | [Outbox and CDC Patterns](./10-outbox-and-cdc-patterns.md) | Dual-write problem, transactional outbox, Debezium/WAL CDC |
| `11` | [Eventual Consistency and CRDTs](./11-eventual-consistency-and-crdts.md) | G-Counter, PN-Counter, LWW-Element-Set, OR-Set, state vs op-based |
| `12` | [Gossip Protocols and Failure Detectors](./12-gossip-protocols-and-failure-detectors.md) | SWIM, Phi Accrual failure detector, epidemic broadcast |
| `13` | [Consistent Hashing and Rendezvous Hashing](./13-consistent-hashing-and-rendezvous-hashing.md) | Hash rings, virtual nodes, bounded-load hashing, HRW |
| `14` | [Merkle Trees and Anti-Entropy](./14-merkle-trees-and-anti-entropy.md) | Merkle tree diffing, Dynamo read repair, hinted handoff |
| `15` | [Quorums, Sloppy Quorums, and Read Repair](./15-quorums-sloppy-quorums-and-read-repair.md) | $R + W > N$, sloppy quorums, hinted handoff, tail-latency hedging |
| `16` | [Byzantine Fault Tolerance Overview](./16-byzantine-fault-tolerance-overview.md) | Crash vs Byzantine faults, $3f+1$ bound, PBFT overview |

---

## Cross-Repository References (No Duplication)

- **Implementation recipes (idempotency keys, Redis locks, workflow state machines):** [Consistency & Concurrency Patterns](../../06-project-patterns/consistency-and-concurrency/README.md)
- **Single-node ACID, MVCC, and isolation levels:** [DBMS Transactions & Concurrency](../../07-cs-fundamentals/dbms/04-transactions-and-concurrency/README.md)
- **Database sharding & NoSQL fundamentals:** [DBMS Distributed & NoSQL](../../07-cs-fundamentals/dbms/08-distributed-and-nosql/README.md)
- **CS summary of system design:** [System Design Fundamentals](../../07-cs-fundamentals/system-design-fundamentals/README.md)

---

**Navigation:** [Prev Module: Caching](../03-caching/README.md) | [Start: 00 — Fallacies](./00-fallacies-of-distributed-computing.md)
