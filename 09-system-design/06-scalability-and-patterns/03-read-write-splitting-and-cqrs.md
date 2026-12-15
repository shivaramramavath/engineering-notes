# Read/Write Splitting & CQRS (System Design Pattern)

> Decoupling read scale from write throughput—from simple primary-replica query routing to full Command Query Responsibility Segregation (CQRS) with independent read projections.

| Metadata | Value |
| :--- | :--- |
| **Category** | Scalability / Data Architecture |
| **Level** | Intermediate |
| **Prerequisites** | [02-data-storage](../02-data-storage/README.md), [01 Stateless vs. Stateful Services](./01-stateless-vs-stateful-services.md) |
| **Time to Read** | 25–30 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [The Problem](#1-the-problem)
2. [Forces & Constraints](#2-forces--constraints)
3. [The Pattern & Diagram](#3-the-pattern--diagram)
4. [Step-by-Step Flow](#4-step-by-step-flow)
5. [Worked Simulation / Numbers & Behaviour Under Traffic Spikes](#5-worked-simulation--numbers--behaviour-under-traffic-spikes)
6. [Where It Breaks](#6-where-it-breaks)
7. [Variants & Combining with Other Patterns](#7-variants--combining-with-other-patterns)
8. [Real-World Examples (DOCUMENTED / INFERRED)](#8-real-world-examples-documented--inferred)
9. [Interview Questions](#9-interview-questions)
10. [Further Reading](#10-further-reading)

---

## 1. The Problem
Most production workloads are heavily **read-skewed** (10:1 to 100:1 reads vs. writes), yet a single primary database handles both transactional writes and heavy analytical/feed reads. Under a 10x–100x read spike, read queries exhaust primary CPU, buffer pool, and IOPS—starving critical writes (checkout, auth, payments). Conversely, a normalized OLTP schema optimized for ACID writes often requires expensive multi-table `JOIN`s for read views.

## 2. Forces & Constraints
- **Write Consistency vs. Read Scale:** Adding read replicas scales read QPS horizontally, but asynchronous replication introduces **replication lag** (stale reads).
- **Read-Your-Own-Writes (RYOW):** A user who updates their profile or places an order expects to see that change immediately on the next page load—even if replicas lag behind.
- **Model Mismatch:** The optimal schema for validating writes (3NF, strict foreign keys) is rarely optimal for serving reads (denormalized documents, full-text search, or graph views).

## 3. The Pattern & Diagram

```mermaid
flowchart LR
    C[Client] --> R[Router / API]
    subgraph RWS ["Read/Write Splitting (Same Schema)"]
        R -->|Writes + RYOW| P[(Primary DB)]
        P -->|Async WAL| Rep1[(Read Replica 1)]
        P -->|Async WAL| Rep2[(Read Replica N)]
        R -->|Reads| Rep1
        R -->|Reads| Rep2
    end
    subgraph CQRS ["Full CQRS (Separate Models)"]
        Cmd[Command Service] --> WriteDB[(Write Store)]
        WriteDB -->|CDC / Kafka 4.0| Proj[Projector Workers]
        Proj --> ReadES[(Search / Elastic)]
        Proj --> ReadCache[(Denormalized Read DB)]
        Query[Query Service] --> ReadES
        Query --> ReadCache
    end
```
*Legend: Read/Write Splitting routes writes to the primary and reads to replicas of the same engine; CQRS separates the write model from specialized read projections updated asynchronously via CDC/events.*

## 4. Step-by-Step Flow
### Read/Write Splitting Flow
1. Application (or proxy like Vitess/ProxySQL) classifies each query: `INSERT/UPDATE/DELETE` (and transactions) go to **Primary**; `SELECT` goes to **Read Replicas**.
2. To preserve **Read-Your-Own-Writes**, after a write, the client receives a **LSN/GTID watermark** (or a short-lived `sticky-primary` cookie/Redis flag for 5s) so immediate follow-up reads route to the primary (or wait for replica catch-up).

### Full CQRS Flow
1. **Command Side:** Validates business invariants against the normalized Write DB and commits atomically (using the **Transactional Outbox** pattern to emit domain events).
2. **Projection Side:** Consumers (e.g., via Debezium CDC or Kafka 4.0) transform events into denormalized read views (Elasticsearch for search, Redis for hot feeds, ClickHouse for analytics).
3. **Query Side:** Reads directly from the pre-joined, optimized read store with zero impact on the transactional write DB.

## 5. Worked Simulation / Numbers & Behaviour Under Traffic Spikes
From `E:\Learning\SD-scratch\scalability_part1_math.py`:
- **Baseline (1x):** **2,000 writes/s**, **20,000 reads/s** (10:1 ratio). Primary handles 2,000 writes/s; 2 read replicas handle 10,000 reads/s each. Each replica's max WAL apply rate is **8,000 writes/s**.
- **10x Read Spike (200,000 reads/s, writes stay 2,000/s):**
  - Primary writes are **completely unaffected**.
  - Scale read replicas horizontally (e.g., 2 -> 20 replicas) + front with Redis/CDN caching.
- **10x Write Spike (20,000 writes/s for 60 seconds):**
  - If the primary absorbs 20,000 writes/s (or queues them), each replica can only apply **8,000 writes/s**.
  - Excess WAL accumulation = $(20{,}000 - 8{,}000) \times 60 = \mathbf{720{,}000\text{ queued writes}}$.
  - **Replication lag at $t = 60\text{s}$** = $720{,}000 / 8{,}000 = \mathbf{90\text{ seconds}}$!
  - **100x Spike Impact:** Under a 100x write burst, async replicas fall minutes behind, RYOW fallbacks route *all* reads back to the primary (causing a **primary overload cascade**), and CQRS projector queues build massive lag unless projectors scale horizontally (KEDA on Kafka lag) and stale-read tolerances are enforced.

## 6. Where It Breaks
- **Replication Lag Feedback Loop:** If you route reads to primary whenever `replica_lag > 5s`, a write spike that causes 10s lag suddenly dumps 100% of read traffic onto the already-overloaded primary, crashing it.
- **Replica Failure Cascade:** If 1 of 4 replicas dies during a 10x read spike, the remaining 3 replicas absorb +33% load and may tip over in sequence.
- **CQRS Eventual Consistency Bugs:** Users submit a form, get `200 OK`, refresh, and see "Item not found" because the async projector hasn't processed the event yet.
- **Dual-Write Without Outbox:** Writing to DB and publishing to Kafka separately leads to phantom events or missing projections on crash.

## 7. Variants & Combining with Other Patterns
- **Read/Write Splitting + Cache-Aside:** Absorb 80–95% of reads in Redis/Valkey before they even touch read replicas.
- **CQRS + Event Sourcing:** Store state solely as an append-only event log; rebuild read projections from scratch if schemas change.
- **CQRS + Transactional Outbox:** Guarantees at-least-once event delivery from Write DB to Read Projections without distributed 2PC.
- **Lag-Aware Load Shedding:** Drop or serve stale cached views for non-critical reads when replica lag exceeds threshold, instead of falling back to the primary.

## 8. Real-World Examples (DOCUMENTED / INFERRED)
- **DOCUMENTED (Vitess / YouTube):** Vitess (`vtgate` + `vttablet`) routes read-only queries to MySQL `REPLICA` or `RDONLY` tablets while directing writes to `PRIMARY`, enforcing connection pooling and row-limit guards ([Vitess Docs](https://vitess.io/docs/)).
- **INFERRED:** Large e-commerce platforms commonly use Read/Write Splitting for catalog browsing on replicas while keeping cart/checkout on the primary, and use CQRS (MySQL/Postgres -> Kafka -> Elasticsearch) for product search because SQL `LIKE '%...%'` cannot scale to 100x search traffic.

## 9. Interview Questions

<details>
<summary>1. [Basic] What is the difference between Read/Write Splitting and CQRS?</summary>

- **Concise Answer:** Read/Write Splitting uses the *same* database engine and schema across a primary and read replicas. CQRS uses *separate* data models (and often different storage engines) for writes vs. reads, synced via events/CDC.
- **Go Deeper:** Read/Write Splitting is an infrastructure routing pattern; CQRS is an architectural separation of domain models.
- **Common Trap:** Adopting full CQRS + Event Sourcing for a simple CRUD app when a single read replica would suffice.
</details>

<details>
<summary>2. [Intermediate] How do you solve "Read-Your-Own-Writes" (RYOW) with Read/Write Splitting?</summary>

- **Concise Answer:** Either pin that specific user's reads to the primary for a short window (e.g., 5s after their write), or pass the commit LSN/GTID to the router so it only picks a replica that has applied up to that position.
- **Go Deeper:** Pinning only the *writing user* (not all users) keeps primary read load tiny.
- **Common Trap:** Routing *all* reads to the primary whenever *any* replica lags—which triggers a cascading primary meltdown during write spikes.
</details>

<details>
<summary>3. [Intermediate] Why can read replicas still fall behind even if they serve zero read traffic?</summary>

- **Concise Answer:** Replicas must apply the primary's WAL/binlog stream, and if replication apply is single-threaded (or bottlenecked on disk/locks), a high-concurrency write burst on the primary outpaces the replica's apply rate.
- **Go Deeper:** Long-running analytical `SELECT`s on a replica can also block WAL replay (hot standby conflicts in PostgreSQL).
- **Common Trap:** Assuming read replicas scale *write* throughput. They do not—every replica must still execute every write!
</details>

<details>
<summary>4. [Advanced] Under a 100x write spike, how do you protect CQRS read projections from falling hours behind?</summary>

- **Concise Answer:** Partition the event stream by entity ID, autoscale projector consumers (e.g., KEDA on Kafka lag) up to partition count, batch writes to the read store, and shed/defer non-critical projections (e.g., analytics) to protect core user views.
- **Go Deeper:** Idempotent upserts (`ON CONFLICT DO UPDATE` / versioned writes) ensure replayed or out-of-order events don't corrupt the read model.
- **Common Trap:** Using a single-threaded projector or doing 1-by-1 synchronous HTTP calls inside the projector loop.
</details>

<details>
<summary>5. [Advanced] How do you guarantee the Write DB and CQRS Read Store never permanently diverge?</summary>

- **Concise Answer:** Use the Transactional Outbox pattern (or Debezium CDC reading the WAL) so every committed write reliably emits an event, plus idempotent consumers and a periodic reconciliation/rebuild job.
- **Go Deeper:** Never do `db.commit()` followed by `kafka.send()` without an outbox—a crash between the two causes silent permanent drift.
- **Common Trap:** Ignoring out-of-order event delivery across retries.
</details>

## 10. Further Reading
- [Vitess Architecture & Tablet Routing](https://vitess.io/docs/concepts/tablet/)
- [Martin Fowler — CQRS](https://martinfowler.com/bliki/CQRS.html)
- [PostgreSQL Streaming Replication](https://www.postgresql.org/docs/current/warm-standby.html)

---

**Navigation:** [Prev: 02 Auto-Scaling: HPA, VPA, KEDA & Cold Starts](./02-auto-scaling-hpa-vpa-keda-and-cold-starts.md) | [Module Index](./README.md) | [Next: 04 Sharding & Partitioning Patterns](./04-sharding-and-partitioning-patterns.md)
