# 05 — Messaging & Streaming Cheatsheet

> Queue vs log brokers, Kafka 4.0 (KRaft) vs SQS vs RabbitMQ vs Redis Streams, delivery semantics, ordering, and backpressure.

---

## 1. Broker Comparison Matrix (2026 Baseline)

| Broker | Model | Ordering | Retention | Throughput / Scale | Sweet Spot |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Apache Kafka 4.0** | Append-only partitioned log (**KRaft** default, no ZooKeeper, KIP-848 consumer protocol) | Per-partition | Time/size-based (days–infinite via tiered storage) | `Millions msg/s` | Event streaming, CDC, replayable logs, high-throughput fan-out |
| **Amazon SQS** | Managed pull queue (Standard / FIFO) | Best-effort (Standard) / Per-GroupId (FIFO) | Up to 14 days (deleted on ack) | Virtually unlimited (Standard) / `3K–70K TPS` (FIFO batch) | Decoupling microservices, serverless triggers, zero ops |
| **RabbitMQ** | Smart push broker (AMQP exchanges/bindings) | Per-queue (single consumer) | Deleted on ack (Quorum queues / Streams add log) | `Tens of K msg/s` | Complex routing rules, priority queues, RPC patterns |
| **Redis Streams** | In-memory append-only log + consumer groups | Per-stream | Bounded (`MAXLEN ~`) | `100K+ msg/s` | Ultra-low-latency (`< 1 ms`) lightweight eventing |

---

## 2. Messaging Selection Decision Tree

```mermaid
flowchart TD
    A["Need async messaging?"] --> B{"Need replay / multi-consumer<br/>or > 100K msg/s?"}
    B -->|Yes| K["Kafka 4.0 (KRaft)<br/>Partition by entity_id"]
    B -->|No| C{"Complex routing / priority?"}
    C -->|Yes| R["RabbitMQ (Quorum Queues)"]
    C -->|No| D{"Sub-ms latency & ephemeral?"}
    D -->|Yes| RS["Redis Streams"]
    D -->|No| SQS["Amazon SQS (Standard / FIFO)<br/>+ DLQ"]
```
*Legend: Use Kafka when multiple independent consumers need to replay history; use SQS/RabbitMQ for work queues where tasks are deleted after completion.*

---

## 3. Delivery Semantics & Key Patterns

| Semantic | How Achieved | Trade-off |
| :--- | :--- | :--- |
| **At-Most-Once** | Fire-and-forget / ack before processing | Fast; loses messages on crash (OK for metrics) |
| **At-Least-Once** | Ack after processing + producer retries | Standard default; **requires idempotent consumers** |
| **Exactly-Once (EOS)** | Idempotent producer + transactional outbox / Kafka EOS | Higher latency & complexity; still needs idempotent external side effects |

- **Partitioning Formula:** `partition = hash(partition_key) % num_partitions`. Choose a high-cardinality key (`user_id`, `order_id`), never a low-cardinality key (`country`) that creates hot partitions.
- **Transactional Outbox:** Write business row + `outbox` row in the same ACID DB transaction -> CDC (Debezium) or poller publishes to Kafka. Eliminates dual-write inconsistency.
- **Poison Pill & DLQ:** Cap retries (e.g., `maxReceiveCount = 5`), then route to a **Dead-Letter Queue (DLQ)** with alert + replay tooling.

---

## 4. Behavior Under 10x and 100x Unexpected Traffic

| Load Multiplier | Failure Mode | Mitigation |
| :--- | :--- | :--- |
| **10x Producer Spike** | Consumer lag grows; DB downstream of consumer saturates | **KEDA** autoscales consumers on Kafka/SQS lag up to `num_partitions` |
| **100x Spike / Poison Pill** | Rebalance storm in Kafka (slow consumer misses `max.poll.interval.ms`), stalling all partitions | Kafka 4.0 KIP-848 incremental rebalance, async worker pool, bounded `max.poll.records` |
| **Hot Partition** | Celebrity `entity_id` hits 1 partition -> 1 consumer lags behind while others are idle | Sub-sharding (`entity_id#0..N`) if strict global order isn't required |
| **DLQ Flood** | Downstream outage sends 100K msgs/s to DLQ | Circuit-break consumer (pause consumption) when downstream health check fails |

---

## 5. Quick Failure-Mode Checklist
- **More consumers than partitions in a Kafka consumer group?** Extra consumers sit 100% idle; over-partition (`e.g., 12–64`) for future headroom.
- **Acking SQS/Kafka before DB commit?** Crash between ack and commit = silent data loss.
- **Unbounded in-memory prefetch?** Set `prefetch_count` / `max.poll.records` so one slow batch doesn't OOM the worker.

---

**Navigation:** [Previous: 04 Distributed Systems & Consistency Cheatsheet](./04-distributed-systems-and-consistency-cheatsheet.md) | [Module Index](./README.md) | [Next: 06 Rate Limiting & Resilience Cheatsheet](./06-rate-limiting-and-resilience-cheatsheet.md)
