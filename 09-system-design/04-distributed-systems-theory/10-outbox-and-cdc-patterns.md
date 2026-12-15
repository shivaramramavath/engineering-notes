# Outbox & Change Data Capture (CDC) Patterns

> Solving the dual-write problem atomically by committing domain state and events in one local transaction, then streaming changes asynchronously—and surviving WAL bloat and replication lag under 10x–100x spikes.

| Metadata | Value |
| :--- | :--- |
| **Category** | Distributed Theory / Messaging / Reliability |
| **Level** | Intermediate |
| **Prerequisites** | [09-idempotency-and-exactly-once-myth.md](./09-idempotency-and-exactly-once-myth.md), [09-queue-based-load-leveling.md](../07-reliability-and-unexpected-traffic/09-queue-based-load-leveling.md) |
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

Services frequently need to **update their local database** *and* **publish an event to a message broker** (e.g., create an order in PostgreSQL and publish `OrderCreated` to Kafka):

1. **DB commit first, then publish to Kafka:** If the process crashes or Kafka is unreachable *after* the DB commits, the event is **lost forever**. Downstream services (billing, inventory) never hear about the order.
2. **Publish to Kafka first, then DB commit:** If the DB transaction rolls back (constraint violation, deadlock), downstream services act on a **phantom order** that never existed.
3. **Wrap both in a distributed transaction (2PC/XA):** Slow, couples availability of DB and broker, and modern brokers like Kafka do not participate in XA transactions with relational DBs.

This is the **Dual-Write Problem**: you cannot atomically update two independent systems without distributed consensus.

---

## 2. Forces & Constraints

- **Atomicity:** Either both the domain state and the event are recorded, or neither is.
- **No Distributed Locks:** We want local ACID transaction performance without 2PC blocking.
- **At-Least-Once Delivery:** The relay/CDC pipeline may crash after publishing to Kafka but before advancing its checkpoint, so consumers **must be idempotent**.
- **Ordering:** Events for the same aggregate (`order_id`) must be published in commit order.
- **Database Protection:** Under 10x–100x spikes, the event relay must not starve the primary DB of CPU, IOPS, or disk space (WAL retention).

---

## 3. The Pattern & Diagram

Instead of calling the message broker inside the request path, the service writes the event into an **`outbox` table inside the same local ACID transaction** as the domain entity. A separate asynchronous relay reads the outbox (either via **Polling** or **WAL-based CDC**) and publishes to the broker.

```mermaid
flowchart LR
    App["Order Service"] -->|"1. Single ACID Tx"| DB[("Primary DB: orders + outbox")]
    DB -->|"2a. WAL Stream (CDC)"| Relay["CDC Connector (e.g., Debezium)"]
    DB -.->|"2b. Alt: Poll WHERE sent=false"| Relay
    Relay -->|"3. Produce + Partition Key"| Kafka["Message Broker (Kafka)"]
    Kafka -->|"4. At-Least-Once + Idempotent"| Cons["Downstream Consumers"]
```

*Legend: Solid arrows show the preferred **WAL-based CDC** path (zero polling load on DB); dashed arrow shows the simpler **Polling Publisher** alternative.*

---

## 4. Step-by-Step Flow

1. **Begin Local Transaction:** The service starts an ACID transaction on the primary database.
2. **Mutate Domain Table:** `INSERT INTO orders (...) VALUES (...)`.
3. **Insert Outbox Event:** `INSERT INTO outbox (event_id, aggregate_id, event_type, payload, created_at) VALUES (...)`.
4. **Commit Transaction:** Both rows become durable atomically. The HTTP response returns immediately—Kafka latency is **off the critical path**.
5. **Relay Reads Changes:**
   - **WAL-based CDC (e.g., Debezium):** Tails the database Write-Ahead Log (`pgoutput` logical replication slot in PostgreSQL, `binlog` in MySQL). Reads sequentially from disk/OS page cache with minimal query overhead.
   - **Polling Publisher:** Periodically runs `SELECT * FROM outbox WHERE published = false ORDER BY seq LIMIT 500 FOR UPDATE SKIP LOCKED`.
6. **Publish to Broker:** Relay publishes to Kafka keyed by `aggregate_id` (preserving per-entity order) with `event_id` in headers.
7. **Advance Checkpoint / Cleanup:**
   - CDC advances the replication slot LSN (Log Sequence Number) only after Kafka `ACK`.
   - With CDC, you can even `DELETE` the outbox row immediately or use daily time-partitioned outbox tables (`DROP PARTITION`) to avoid `VACUUM` bloat.

---

## 5. Worked Simulation / Numbers & Behaviour Under Traffic Spikes

### Baseline vs 10x vs 100x WAL & Backlog Math
**Assumptions:**
- Baseline (`1x`): `5,000 orders/s`.
- Each order writes `2 KB` domain row + `1 KB` outbox row + index/header overhead $\approx \mathbf{4\text{ KB}}$ of WAL per order.
- CDC connector sustained throughput cap: `20,000 events/s` (downstream Kafka/network limit).

| Load Tier | Order Rate | WAL Generation Rate | Behaviour |
| :--- | :--- | :--- | :--- |
| **1x (Baseline)** | `5,000/s` | `19.53 MB/s` | CDC keeps up in real time (`< 50 ms` lag). |
| **10x (Spike, 10 min)** | `50,000/s` | `195.31 MB/s` | CDC saturates at `20k/s`; backlog grows at `30k events/s`. |
| **100x (Flash Crowd)** | `500,000/s` | `1,953.12 MB/s` (`~1.95 GB/s`) | Primary DB NVMe/network saturates; requires sharding + [load leveling](../07-reliability-and-unexpected-traffic/09-queue-based-load-leveling.md). |

**10x Spike Backlog & Recovery (10-minute spike = 600s):**
- Backlog accumulated: $(50{,}000 - 20{,}000) \times 600\text{ s} = \mathbf{18{,}000{,}000\text{ events}}$.
- **Retained WAL on Primary DB disk:** $18{,}000{,}000 \times 4\text{ KB} = \mathbf{68.66\text{ GiB}}$!
- **Drain time after spike ends:** $18{,}000{,}000 / 20{,}000 = \mathbf{900\text{ s}\ (15.0\text{ min})}$.

**Key Insight:** Under a 10x spike, an active replication slot pins WAL segments on the primary DB until the CDC connector catches up. If the disk lacks `> 100 GiB` headroom, **the primary DB will run out of disk space and crash**.

---

## 6. Where It Breaks

| Failure Mode | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Unbounded WAL Retention** | Primary DB disk hits 100% and halts all writes | CDC connector is down or lagging behind a 10x spike; replication slot prevents WAL recycling | Set `max_slot_wal_keep_size` (PostgreSQL); alert on replication lag bytes; fall back to snapshot/re-sync if breached |
| **Outbox Table Bloat & `VACUUM` Storm** | Polling queries slow from `2 ms` to `2,000 ms` | Deleting millions of rows leaves dead tuples and fragmented B-tree indexes | Use **time-partitioned outbox tables** (drop old partitions) or WAL-CDC where rows are inserted-only and dropped by partition |
| **Poison Pill Event** | CDC lag climbs indefinitely; entire partition stalls | Malformed payload or schema mismatch causes connector/consumer crash loop | Route unparseable events to a **Dead Letter Queue (DLQ)** after bounded retries |
| **Duplicate Events on Failover** | Downstream processes the same `OrderCreated` twice | CDC crashed after Kafka `ACK` but before flushing LSN offset | Downstream consumers **must** deduplicate using `event_id` ([Note 09](./09-idempotency-and-exactly-once-myth.md)) |
| **Polling Thundering Herd** | Multiple relay instances lock the same rows or hammer DB CPU | Naive `SELECT ... LIMIT 500` without row locking or single-leader lease | Use `FOR UPDATE SKIP LOCKED` or elect a single active CDC/relay leader |

---

## 7. Variants & Combining with Other Patterns

1. **Outbox + WAL CDC (Debezium):** Best for high throughput (`> 10k events/s`), low DB read overhead, and strict ordering.
2. **Outbox + Polling Publisher:** Simpler operationally (no Kafka Connect/Debezium cluster), fine for `< 5k events/s`, but adds read/lock load to the primary DB.
3. **CDC directly on Domain Tables (No Outbox):** Avoids an extra table write, *but* leaks internal DB schemas as public contracts and loses business intent (an `UPDATE` doesn't tell consumers *why* a row changed).
4. **Combine with:**
   - [Idempotency & Deduplication](./09-idempotency-and-exactly-once-myth.md) on every consumer.
   - [Protecting Databases Under Load](../07-reliability-and-unexpected-traffic/16-protecting-databases-under-load.md) to guard WAL disk and IOPS.

---

## 8. Real-World Examples (DOCUMENTED / INFERRED)

- **DOCUMENTED:** **Debezium** (Red Hat / open-source) implements the transactional outbox pattern via its `Outbox Event Router` Single Message Transform (SMT), tailing PostgreSQL `pgoutput` or MySQL `binlog` into Apache Kafka (`https://debezium.io/`).
- **DOCUMENTED:** **PostgreSQL 18** (`https://www.postgresql.org/`) provides logical replication slots (`pgoutput`) and `max_slot_wal_keep_size` specifically to bound WAL retention when CDC consumers lag.
- **INFERRED:** High-throughput e-commerce and fintech platforms (e.g., Shopify, Stripe-like ledger architectures) pair `uuidv7()` primary keys with daily partitioned outbox tables so WAL-based CDC avoids `DELETE` + `VACUUM` amplification during flash sales.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why can't I just update my database and then call `kafkaProducer.send()` in the same method?</summary>

- **Concise Answer:** Because if the process crashes, times out, or Kafka is unavailable after the DB commit, the event is permanently lost, leaving downstream systems out of sync.
- **Go Deeper:** Reversing the order (publish first, then DB commit) is equally broken: a DB rollback leaves a phantom event in Kafka. The Outbox pattern reduces the problem to a single local ACID commit.
- **Common Trap:** Assuming wrapping both in a `try/catch` makes it atomic—it doesn't protect against process crashes (`SIGKILL`, OOM) between the two network calls.
</details>

<details>
<summary>2. [Intermediate] Polling the outbox table vs. WAL-based CDC: when do you choose each?</summary>

- **Concise Answer:** Start with Polling for simplicity at low-to-moderate scale (`< 2k–5k events/s`); use WAL-based CDC (Debezium) when polling queries hurt DB CPU/IOPS or you need sub-second latency at high throughput.
- **Go Deeper:** Polling requires `SELECT ... FOR UPDATE SKIP LOCKED` + `UPDATE`/`DELETE`, which generates extra IOPS and dead tuples (`VACUUM` overhead). WAL-CDC reads sequential append-only logs with near-zero query impact.
- **Common Trap:** Underestimating the operational complexity of running Kafka Connect + Debezium + replication slot monitoring for a tiny service.
</details>

<details>
<summary>3. [Intermediate] Does the Outbox pattern guarantee exactly-once event delivery?</summary>

- **Concise Answer:** No—it guarantees **at-least-once** delivery.
- **Go Deeper:** If the CDC connector publishes to Kafka, receives an `ACK`, and crashes before persisting its LSN offset, it will re-read from the previous LSN on restart and publish a duplicate. Consumers must be idempotent.
- **Common Trap:** Saying "Debezium + Kafka gives exactly-once end-to-end." Consumers still need deduplication by `event_id`.
</details>

<details>
<summary>4. [Curveball] During a 10x traffic spike, your CDC consumer falls 30 minutes behind. What happens to your primary PostgreSQL database?</summary>

- **Concise Answer:** The PostgreSQL logical replication slot pins all unconsumed WAL files on disk, which can fill the primary DB's storage and crash the entire database.
- **Go Deeper:** You must configure `max_slot_wal_keep_size` so Postgres drops the lagging slot before disk exhaustion (triggering a controlled snapshot recovery rather than an outage), and scale Kafka partitions / consumer concurrency.
- **Common Trap:** Only monitoring Kafka consumer lag and forgetting that Postgres WAL disk usage is coupled to CDC connector lag.
</details>

<details>
<summary>5. [Advanced] How do you prevent `outbox` table bloat without slowing down the primary DB?</summary>

- **Concise Answer:** With WAL-CDC, partition the `outbox` table by time (e.g., hourly or daily) and `DROP` old partitions instead of running row-by-row `DELETE`s.
- **Go Deeper:** Since WAL-CDC captures the `INSERT` from the transaction log, the row doesn't even need to stay in the table long-term—dropping a partition is an $O(1)$ metadata operation that generates zero `VACUUM` dead tuples.
- **Common Trap:** Running a cron job `DELETE FROM outbox WHERE created_at < NOW() - INTERVAL '1 day'` on a 500M-row table, causing massive WAL amplification and lock contention.
</details>

---

## 10. Further Reading
- [Debezium Documentation — Outbox Event Router](https://debezium.io/documentation/reference/stable/transformations/outbox-event-router.html)
- [PostgreSQL Documentation — Logical Replication](https://www.postgresql.org/docs/current/logical-replication.html)
- [Queue-Based Load Leveling](../07-reliability-and-unexpected-traffic/09-queue-based-load-leveling.md)
- [Protecting Databases Under Load](../07-reliability-and-unexpected-traffic/16-protecting-databases-under-load.md)

---

**Navigation:** [Prev: Idempotency & The Exactly-Once Myth](./09-idempotency-and-exactly-once-myth.md) | [Module Index](./README.md) | [Next: Eventual Consistency & CRDTs](./11-eventual-consistency-and-crdts.md)
