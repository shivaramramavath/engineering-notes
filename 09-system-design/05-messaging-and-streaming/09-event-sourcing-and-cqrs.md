# Event Sourcing & CQRS (System Design Pattern)

> Store every state change as an immutable append-only event log (Event Sourcing) and separate write-optimized command validation from read-optimized materialized views (CQRS) to scale reads, writes, and auditability independently.

| Metadata | Value |
| :--- | :--- |
| **Category** | Messaging & Data Architecture |
| **Level** | Intermediate / Advanced |
| **Prerequisites** | [07. Ordering Guarantees & Partition Keys](./07-ordering-guarantees-and-partition-keys.md) |
| **Time to Read** | 25–35 minutes |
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
In traditional CRUD architectures, a single normalized relational table serves both transactional writes (`UPDATE orders SET status='SHIPPED'`) and complex analytical/search reads (`JOIN`s across 6 tables). Two structural failures emerge at scale:
1. **Lost history & auditability:** In-place `UPDATE`/`DELETE` overwrites prior state. You cannot answer *"What was the cart state 5 minutes before checkout?"* or replay events to build a new search index.
2. **Read/write contention:** Heavy analytical queries lock or thrash buffer pools needed for low-latency OLTP writes, while a single schema cannot simultaneously be optimal for ACID mutations, full-text search, and graph traversals.

## 2. Forces & Constraints
- **Write-side invariants:** Commands must still enforce strong consistency per aggregate (e.g., preventing double-spending via optimistic concurrency control: `expected_version`).
- **Eventual consistency on reads:** Decoupled read projections lag behind the event store by milliseconds under normal load—and by minutes during traffic spikes.
- **Unbounded log growth:** Replaying 50,000 events on every write to rebuild aggregate state destroys tail latency unless **snapshotting** is used.

## 3. The Pattern & Diagram
**Event Sourcing** persists every domain transition as an immutable event in an append-only **Event Store**. **CQRS** (Command Query Responsibility Segregation) splits the application into a **Command Side** (validates commands against rehydrated aggregates and appends events) and a **Query Side** (asynchronously projects events into purpose-built read models like PostgreSQL, Elasticsearch, or Redis).

```mermaid
flowchart LR
    C["Client"] -->|Command| CMD["Command Handler"]
    CMD -->|"Load Snapshot + Events"| ES["Event Store (Append-Only)"]
    CMD -->|"Append (expected_version)"| ES
    ES -->|"Async Stream"| P1["Projector: Postgres Read DB"]
    ES -->|"Async Stream"| P2["Projector: Search / Redis"]
    C2["Client"] -->|Query| Q["Query API"]
    Q --> P1
    Q --> P2
```
*Legend: Commands validate against the Event Store using optimistic concurrency; asynchronous projectors materialize read-optimized views for the Query API.*

## 4. Step-by-Step Flow
1. **Command arrival:** Client sends `ReserveInventory(order_id, items)` to the Command Handler.
2. **Rehydration:** Handler loads the latest **snapshot** for `order_id` (e.g., at `version=500`) plus any events with `version > 500` to reconstruct current in-memory state.
3. **Validation & append:** Handler checks business invariants and appends `InventoryReserved` with `expected_version = N`. If another writer appended version `N+1` concurrently, the Event Store rejects with a conflict (`OptimisticConcurrencyException`).
4. **Async projection:** Projectors consume the event stream (via Kafka, EventStoreDB, or CDC), idempotently updating read tables (`INSERT ... ON CONFLICT DO UPDATE WHERE version < event_version`).
5. **Query serving:** Read requests hit the materialized read DB directly with zero joins and zero write-lock contention.

## 5. Worked Simulation / Numbers & Behaviour Under Traffic Spikes
**Scenario (simulation, illustrative):** An e-commerce order system processes $10{,}000{,}000\text{ events/day}$ at $512\text{ B/event}$ average payload:
- **Storage growth:** $10{,}000{,}000 \times 512\text{ B} = 5.12\text{ GB/day} \implies \mathbf{1.87\text{ TB/year}}$ (before compression).
- **Snapshot impact on rehydration:** Rehydrating an aggregate with $10{,}000$ events without snapshots reads $10{,}000 \times 512\text{ B} = \mathbf{5{,}000\text{ KiB}}$ ($4.88\text{ MiB}$) per write. Snapshotting every $100$ events bounds reads to $1\text{ snapshot} + \le 100\text{ events} \approx \mathbf{50\text{ KiB}}$ (**$100\times$ less I/O**).

**10x Write Spike Projection Lag (simulation, illustrative):**
- Baseline write rate: $5{,}000\text{ events/s}$. Projector cluster max throughput: $20{,}000\text{ events/s}$.
- Sudden 10x flash-sale spike: $50{,}000\text{ events/s}$ for $60\text{ s}$.
  - **Queue buildup during spike:** $(50{,}000 - 20{,}000) \times 60\text{ s} = \mathbf{1{,}800{,}000\text{ events}}$ peak lag.
  - **Drain time after spike returns to $5{,}000\text{ events/s}$:** $\frac{1{,}800{,}000}{20{,}000 - 5{,}000} = \mathbf{120\text{ s}}$.
  - **Total read-staleness window:** $60\text{ s} + 120\text{ s} = \mathbf{180\text{ s}}$ ($3\text{ minutes}$).

**Behaviour across 1x -> 10x -> 100x:**
- **1x ($5\text{k writes/s}$):** Projectors stay $<10\text{ ms}$ behind; read-your-own-writes rarely trips.
- **10x ($50\text{k writes/s}$):** Event Store (append-only) absorbs the burst easily, while read projectors lag by minutes. **Mitigation:** Return the new `event_version` in the command response; clients pass `min_version` to the Query API, which either polls briefly or falls back to the Event Store/cache for *that* user's read.
- **100x ($500\text{k writes/s}$):** Single-aggregate hot keys hit optimistic concurrency retry storms (`expected_version` conflicts). **Mitigation:** Shard hot aggregates (e.g., split global inventory counter into 64 sub-buckets) and batch projector writes (`COPY`/bulk upserts).

## 6. Where It Breaks
- **Read-your-own-writes violation:** User creates an order, immediately refreshes `/orders`, and sees "Not Found" because the projector is lagging by 30 seconds during a spike.
- **Schema evolution / event versioning:** Changing an event payload structure breaks old events stored for years. Requires **upcasters** (transforming `v1 -> v2` on read) or additive-only schemas (Protobuf/Avro).
- **GDPR / Right to be Forgotten:** Immutable logs conflict with deleting PII. **Fix:** Encrypt PII per user with a **crypto-shredding** key stored in a mutable keystore; deleting the key renders historical PII unreadable.
- **Dual-write bug:** Publishing to Kafka *and* writing to Postgres without an Outbox/CDC causes ghost events or silent data loss.

## 7. Variants & Combining with Other Patterns
- **CQRS without Event Sourcing:** Keep a normal CRUD write DB (PostgreSQL) and stream changes via [10. Change Data Capture (Debezium)](./10-change-data-capture-debezium.md) to Elasticsearch/Redis read replicas. Gets 80% of CQRS's read scaling with 20% of the complexity.
- **Event Sourcing + Snapshotting + Sagas:** Pair with [12. Long-Running Workflows (Temporal)](./12-long-running-workflows-temporal.md) for cross-aggregate transactions.

## 8. Real-World Examples (DOCUMENTED / INFERRED)
- **DOCUMENTED — Axon Framework / EventStoreDB & Banking Ledgers:** Financial ledgers naturally model balances as append-only credit/debit events (double-entry bookkeeping) rather than mutable balance columns, enabling exact point-in-time regulatory audits ([EventStoreDB Architecture](https://www.eventstore.com/)).
- **INFERRED — E-commerce & Marketplace Platforms:** High-traffic marketplaces commonly separate write-side order state machines from Elasticsearch/OpenSearch query projections so heavy faceted search queries never contend with checkout transactions.

## 9. Interview Questions

<details>
<summary>1. [Basic] Can you use CQRS without Event Sourcing?</summary>

- **Concise Answer:** Yes. CQRS simply means separating the write model from the read model. You can use a standard relational database for writes and sync changes to a separate read store (via CDC or read replicas).
- **Go Deeper:** Using CQRS without Event Sourcing avoids event schema migration headaches and aggregate rehydration overhead while still solving read/write lock contention and polyglot read indexing.
- **Common Trap:** Treating Event Sourcing and CQRS as an inseparable monolith and forcing Event Sourcing onto simple CRUD services.
</details>

<details>
<summary>2. [Intermediate] How do you solve the "user created an item, refreshed the page, and didn't see it" problem under CQRS lag?</summary>

- **Concise Answer:** Return the committed `version` (or event offset) from the Command API and implement **session consistency** (pass `min_version` to the Query API, or cache the user's recent mutation locally/in Redis for a short TTL).
- **Go Deeper:** For critical post-write redirects, the Command API can also return the updated DTO directly in the `201 Created` response so the UI renders immediately without waiting for the async projection.
- **Common Trap:** Making the Command API synchronously block until all downstream projectors finish—which couples write availability to read-store latency and defeats CQRS.
</details>

<details>
<summary>3. [Intermediate] How do you enforce uniqueness (e.g., unique email on registration) in an Event-Sourced system?</summary>

- **Concise Answer:** Maintain a small synchronous **set-reservation index** (e.g., a unique constraint table in the Event Store DB committed in the same transaction as the event).
- **Go Deeper:** Relying on the async CQRS read model for uniqueness checks creates a race condition where two concurrent registrations both pass validation before the projector updates the read DB.
- **Common Trap:** Querying the eventually consistent read model inside a Command Handler to enforce global uniqueness.
</details>

<details>
<summary>4. [Advanced] How do you delete a user's personal data (GDPR) from an immutable append-only Event Store?</summary>

- **Concise Answer:** Use **crypto-shredding**: encrypt PII fields inside events using a per-user encryption key stored in a separate mutable key vault; to "delete" the user, delete their encryption key.
- **Go Deeper:** Alternatively, store PII in a separate mutable reference table and only store opaque `user_id` references in the immutable event stream.
- **Common Trap:** Attempting to rewrite or `DELETE` historical records inside compacted Kafka topics or immutable object-storage backups.
</details>

<details>
<summary>5. [Advanced] During a 100x spike on a single popular item (e.g., concert ticket inventory), optimistic concurrency causes 95% of writes to fail and retry. How do you fix it?</summary>

- **Concise Answer:** **Shard the aggregate** (split 10,000 tickets into 100 sub-aggregates of 100 tickets each) so writes distribute across 100 independent streams with 100x less version contention.
- **Go Deeper:** Pair aggregate sharding with a fast reservation queue or Redis atomic `DECR` gate in front of the Command Handler.
- **Common Trap:** Increasing retry loops on a single aggregate stream, which amplifies load into a self-inflicted retry storm.
</details>

<details>
<summary>6. [Scenario] You need to backfill a brand-new Elasticsearch read model from 2 TB of historical events without impacting live production traffic. How do you do it?</summary>

- **Concise Answer:** Spin up an isolated projector consumer group reading from offset 0 (preferring cold snapshots + recent events or a read-replica/object-storage copy of the Event Store), bulk-index into Elasticsearch, and cut over query traffic once lag hits zero.
- **Go Deeper:** Throttle the backfill consumer or run it on dedicated read replicas so sequential scans don't evict the OLTP Event Store's hot page cache.
- **Common Trap:** Replaying 2 TB of events through the live production Kafka topic/bus, starving real-time projectors.
</details>

## 10. Further Reading
- [Martin Fowler — CQRS](https://martinfowler.com/bliki/CQRS.html)
- [Martin Fowler — Event Sourcing](https://martinfowler.com/eaaDev/EventSourcing.html)
- [EventStoreDB — Projections & Snapshots](https://developers.eventstore.com/)

---

**Navigation:** [Prev: 08. Stream Processing: Windows & Watermarks](./08-stream-processing-windows-watermarks.md) | [Module Index](./README.md) | [Next: 10. Change Data Capture (Debezium)](./10-change-data-capture-debezium.md)
