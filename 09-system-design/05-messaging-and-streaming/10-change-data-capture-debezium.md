# Change Data Capture (CDC) & Outbox/Debezium (System Design Pattern)

> Capture committed row-level mutations directly from the database write-ahead log (WAL) to stream reliable, ordered changes to downstream systems—eliminating dual-write inconsistency without polling overhead.

| Metadata | Value |
| :--- | :--- |
| **Category** | Messaging & Data Integration |
| **Level** | Intermediate / Advanced |
| **Prerequisites** | [07. Ordering Guarantees & Partition Keys](./07-ordering-guarantees-and-partition-keys.md), [09. Event Sourcing & CQRS](./09-event-sourcing-and-cqrs.md) |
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
Whenever a service updates its primary database (PostgreSQL/MySQL) *and* publishes an event to Kafka (to update Elasticsearch, invalidate Redis, or notify another microservice), **dual-write bugs** occur:
- **DB commits, Kafka fails:** Downstream search index and microservices never learn about the order.
- **Kafka succeeds, DB rolls back:** Downstream systems process a phantom order that never existed.
- **Polling anti-pattern:** Running `SELECT * FROM orders WHERE updated_at > ?` every second adds continuous read load, misses `DELETE`s, and breaks under clock skew or long-running uncommitted transactions.

## 2. Forces & Constraints
- **Zero-data-loss atomicity:** The business mutation and event emission must succeed or fail together inside a single ACID database transaction.
- **Minimal OLTP impact:** Capturing changes must not add heavy `SELECT` queries or table locks to the primary database.
- **WAL retention risk:** Log-based CDC relies on the database retaining its Write-Ahead Log (WAL) / binlog until the CDC connector acknowledges the LSN (Log Sequence Number). If the connector stalls during a traffic spike, **the primary DB disk can fill up and crash**.

## 3. The Pattern & Diagram
Log-based **CDC (Debezium)** attaches to the database's native replication stream (PostgreSQL logical replication slot using `pgoutput`, or MySQL binlog). Combined with the **Transactional Outbox Pattern**, the application writes both the domain row (`orders`) and an `outbox` event row in **one ACID transaction**; Debezium tails the WAL and publishes the outbox row to Kafka with at-least-once delivery.

```mermaid
flowchart LR
    APP["Order Service"] -->|"1. Single ACID Tx (orders + outbox)"| DB["PostgreSQL Primary"]
    DB -->|"2. Logical Replication (WAL)"| DEB["Debezium (Kafka Connect)"]
    DEB -->|"3. Publish Event (key=aggregate_id)"| K["Apache Kafka"]
    DEB -.->|"4. Ack LSN"| DB
    K --> ES["Search / Cache / Analytics"]
```
*Legend: Application commits domain state and outbox row atomically; Debezium streams committed WAL records to Kafka and advances the PostgreSQL replication slot LSN.*

## 4. Step-by-Step Flow
1. **Initial Snapshot (Bootstrap):** On first startup, Debezium takes a consistent snapshot of existing tables (using a repeatable-read transaction or lockless incremental chunked snapshot) and records the exact WAL LSN, then seamlessly switches to streaming the WAL.
2. **Atomic Outbox Write:** The service executes `BEGIN; UPDATE orders ...; INSERT INTO outbox (id, aggregate_id, payload) ...; COMMIT;`.
3. **WAL Streaming:** PostgreSQL's `walsender` streams committed changes for `outbox` (or domain tables) over the replication slot to Debezium. Uncommitted/rolled-back transactions are filtered out.
4. **Transform & Publish:** Debezium's Outbox Event Router SMT (Single Message Transform) extracts `aggregate_id` as the Kafka partition key and publishes to the target topic.
5. **Offset & LSN Commit:** Once Kafka brokers `acks=all`, Debezium flushes its Kafka Connect offset and sends a `Standby Status Update` to PostgreSQL, allowing the primary DB to recycle old WAL segments.

## 5. Worked Simulation / Numbers & Behaviour Under Traffic Spikes
**Scenario (simulation, illustrative):** A PostgreSQL OLTP database generates $1{,}536\text{ B}$ ($1.5\text{ KiB}$) of WAL per transaction on average (row image + outbox row). What happens if Debezium or Kafka goes down for **4 hours** while traffic surges?

- **Formulas:**
  $$\text{WAL Rate (MiB/s)} = \frac{\text{tx/s} \times 1{,}536\text{ B}}{1024^2}$$
  $$\text{4-Hour Retained WAL (GiB)} = \text{WAL Rate (MiB/s)} \times \frac{3{,}600 \times 4}{1024}$$

| Load Multiplier | Transaction Rate | WAL Generation Rate | Hourly WAL | 4-Hour Outage Retained WAL |
| :--- | :--- | :--- | :--- | :--- |
| **1x (Baseline)** | $2{,}000\text{ tx/s}$ | $2.93\text{ MiB/s}$ | $10.30\text{ GiB/hr}$ | **$41.2\text{ GiB}$** |
| **10x (Flash Sale / Migration)** | $20{,}000\text{ tx/s}$ | $29.30\text{ MiB/s}$ | $103.00\text{ GiB/hr}$ | **$412.0\text{ GiB}$** |
| **100x (Bulk Backfill / Surge)** | $200{,}000\text{ tx/s}$ | $292.97\text{ MiB/s}$ | $1{,}029.97\text{ GiB/hr}$ | **$4{,}119.9\text{ GiB}$ ($4.0\text{ TiB}$)** |

*Key takeaway:* A 4-hour Debezium/Kafka outage during a **10x** spike retains **$412\text{ GiB}$** of unrecycled WAL on the primary database—easily exhausting a $500\text{ GiB}$ NVMe volume and taking down all OLTP writes!

**Behaviour across 1x -> 10x -> 100x:**
- **1x ($2\text{k tx/s}$):** Sub-50ms end-to-end CDC latency; single Debezium task handles WAL decoding effortlessly.
- **10x ($20\text{k tx/s}$):** Bulk `UPDATE`/`DELETE` statements (e.g., `DELETE FROM sessions WHERE expired < now()`) emit millions of row events into the WAL. Single-threaded Debezium `pgoutput` decoding saturates 1 CPU core. **Mitigation:** Use **Outbox-only CDC** (exclude noisy internal tables from the publication), set `max_slot_wal_keep_size` in PostgreSQL to cap WAL bloat, and batch Kafka Connect producer flushes (`linger.ms`, `batch.size`, `lz4`/`zstd`).
- **100x ($200\text{k tx/s}$):** Single-node PostgreSQL WAL + single-threaded Debezium connector hits a physical ceiling. Architecture adapts via **horizontal DB sharding** (one Debezium connector per shard, e.g., Vitess VStream or Citus/sharded Postgres) and **heartbeat tables** to advance LSNs on low-traffic shards.

## 6. Where It Breaks
- **Disk exhaustion from stale replication slots:** If a Debezium connector is paused/deleted without dropping its PostgreSQL replication slot, WAL accumulates until `ENOSPC` crashes the primary DB.
- **Idle-database WAL retention bug:** If a PostgreSQL database has multiple DBs on one cluster and the CDC-monitored DB receives *zero* writes while another DB on the same cluster writes heavily, the slot's `restart_lsn` never advances—retaining WAL indefinitely! **Fix:** Configure Debezium `heartbeat.interval.ms` writing to a tiny heartbeat table.
- **Schema coupling (if CDC'ing internal tables directly):** Renaming a column on an internal table breaks downstream Kafka consumers. **Fix:** Use the **Outbox pattern** as a stable, versioned public contract.
- **Long-running transactions:** A 30-minute open transaction forces Debezium to buffer its uncommitted changes in memory (or disk) until `COMMIT`, risking OOM on large batch jobs.

## 7. Variants & Combining with Other Patterns
- **Direct Table CDC vs. Outbox Pattern:** Direct CDC is great for replicating tables to a data warehouse (Snowflake/BigQuery); Outbox CDC is better for domain events between microservices.
- **Read-Replica CDC (PostgreSQL 16+):** Run logical replication slots on a **standby read replica** rather than the primary, isolating decoding CPU/network overhead from OLTP writes.
- **Vitess VStream / ScyllaDB Alternator Streams:** Native distributed CDC for sharded MySQL / DynamoDB-compatible stores.

## 8. Real-World Examples (DOCUMENTED / INFERRED)
- **DOCUMENTED — Debezium & Kafka Connect:** Widely adopted open-source CDC platform supporting PostgreSQL (`pgoutput`), MySQL binlog, MongoDB oplog, and SQL Server, with built-in Outbox Event Router and incremental signal-based snapshotting ([Debezium Documentation](https://debezium.io/documentation/)).
- **DOCUMENTED — Shopify / Vitess:** Sharded MySQL architectures use **VReplication / VStream** to stream row-level binlog changes across shards for online resharding, materialized views, and downstream event buses ([Vitess Documentation](https://vitess.io/docs/)).

## 9. Interview Questions

<details>
<summary>1. [Basic] Why is log-based CDC (Debezium) preferred over polling `SELECT * FROM table WHERE updated_at > ?`?</summary>

- **Concise Answer:** Log-based CDC captures every `INSERT`, `UPDATE`, and `DELETE` in exact commit order with minimal read load on the primary database, whereas polling misses hard `DELETE`s, struggles with concurrent uncommitted transactions, and adds continuous query overhead.
- **Go Deeper:** Polling also suffers from clock skew between app servers and DB servers—an uncommitted transaction with an earlier `updated_at` can be skipped forever once the poller advances past it.
- **Common Trap:** Claiming CDC is "exactly-once"—Debezium provides **at-least-once** delivery (duplicates can occur on connector restart), so downstream consumers must still be idempotent.
</details>

<details>
<summary>2. [Intermediate] How does the Transactional Outbox Pattern solve the dual-write problem?</summary>

- **Concise Answer:** Instead of writing to the DB and calling Kafka separately, the service inserts the event into an `outbox` table inside the **same ACID database transaction** as the domain mutation, and CDC asynchronously tails the `outbox` table into Kafka.
- **Go Deeper:** You can periodically prune (`DELETE`) or partition-drop old `outbox` rows (or even `DELETE` immediately after `INSERT`—the WAL still records the `INSERT` for Debezium while keeping the table empty!).
- **Common Trap:** Forgetting that if the `outbox` table grows to 100M rows without partitioning/cleanup, `INSERT`s slow down due to index bloat.
</details>

<details>
<summary>3. [Intermediate] What is the #1 operational risk of PostgreSQL logical replication slots with Debezium, and how do you guard against it?</summary>

- **Concise Answer:** If Debezium stops acknowledging LSNs (connector crash or Kafka outage), PostgreSQL retains WAL segments indefinitely, filling the primary disk and crashing the database.
- **Go Deeper:** Guard against this by: (1) setting `max_slot_wal_keep_size` (Postgres 13+) to auto-invalidate lagging slots before disk fills, (2) alerting on `pg_wal_lsn_diff(pg_current_wal_lsn(), confirmed_flush_lsn)`, and (3) configuring Debezium heartbeats so low-traffic DBs advance their LSN.
- **Common Trap:** Monitoring only Kafka consumer lag instead of PostgreSQL's replication slot WAL retention bytes.
</details>

<details>
<summary>4. [Advanced] Why would a PostgreSQL replication slot retain hundreds of GB of WAL even when the CDC-monitored database has zero traffic?</summary>

- **Concise Answer:** WAL is shared cluster-wide across all databases in a PostgreSQL instance. If Database A is busy while Database B (monitored by Debezium) is idle, Debezium receives no events from B and never sends an LSN confirmation, pinning `restart_lsn` behind A's WAL.
- **Go Deeper:** Enable Debezium `heartbeat.interval.ms` with `heartbeat.action.query` updating a 1-row heartbeat table in Database B every 30 seconds, forcing PostgreSQL to emit a WAL record and advance `confirmed_flush_lsn`.
- **Common Trap:** Assuming an idle database generates zero WAL retention risk.
</details>

<details>
<summary>5. [Advanced] How do you take an initial snapshot of a 5 TB PostgreSQL table in Debezium without locking writes or timing out?</summary>

- **Concise Answer:** Use Debezium's **incremental snapshotting** (DBLog algorithm): it reads the table in small primary-key chunks (`SELECT ... WHERE id BETWEEN a AND b`) interleaved with live WAL streaming, using a signaling table to track progress.
- **Go Deeper:** Unlike an initial `REPEATABLE READ` dump (which holds a single long snapshot for hours and bloats MVCC dead tuples / `VACUUM`), incremental snapshotting can be paused, resumed across restarts, and throttled to protect OLTP latency.
- **Common Trap:** Running a default blocking/long-transaction snapshot on a 5 TB production OLTP table during peak hours.
</details>

<details>
<summary>6. [Scenario] A developer runs `UPDATE users SET last_login_ip = NULL` across 50 million rows during peak traffic. How does this impact CDC?</summary>

- **Concise Answer:** A single 50M-row `UPDATE` writes 50M row images into the WAL, creating a massive **50M-event CDC spike** that saturates Debezium's single-threaded WAL reader and floods downstream Kafka consumers for hours.
- **Go Deeper:** Mitigate by (1) chunking bulk migrations into small batches (e.g., 5,000 rows/tx with sleep), (2) using Outbox CDC instead of raw table CDC so internal maintenance updates don't emit domain events, or (3) excluding non-domain columns from replication.
- **Common Trap:** Treating bulk SQL `UPDATE`/`DELETE` maintenance as "free" for downstream event consumers.
</details>

## 10. Further Reading
- [Debezium Documentation — Architecture & Outbox Event Router](https://debezium.io/documentation/reference/stable/)
- [PostgreSQL 18 Documentation — Logical Replication & `max_slot_wal_keep_size`](https://www.postgresql.org/docs/current/logical-replication.html)
- [Microservices.io — Transactional Outbox Pattern](https://microservices.io/patterns/data/transactional-outbox.html)

---

**Navigation:** [Prev: 09. Event Sourcing & CQRS](./09-event-sourcing-and-cqrs.md) | [Module Index](./README.md) | [Next: 11. Batch vs. Micro-Batch vs. Streaming](./11-batch-vs-microbatch-vs-streaming.md)
