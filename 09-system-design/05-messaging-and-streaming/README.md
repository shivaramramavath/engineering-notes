# Module 05: Messaging & Streaming

> Asynchronous decoupling, message queues vs. append-only event logs, pub/sub fan-out, delivery guarantees and deduplication, Apache Kafka 4.0 internals (KRaft & KIP-848), backpressure, dead-letter queues, ordering, stream processing, CDC, workflows, and priority/delayed jobs under 10x–100x traffic spikes.

---

## Learning Outcomes
By completing this module, you will be able to:
- **Decouple services asynchronously** to prevent thread-pool exhaustion and cascading failures when downstream latency spikes 10x–100x.
- Choose between **ephemeral message queues** (RabbitMQ/SQS) and **replicated append-only event logs** (Kafka/Pulsar) based on replayability, retention, and fan-out needs.
- Design **idempotent consumers and deduplication pipelines** (Bloom filters, idempotency keys, outbox pattern) that survive at-least-once delivery and retry storms.
- Reason about **Kafka 4.0 internals** (KRaft metadata quorum without ZooKeeper, partitions, zero-copy page cache, KIP-848 next-gen consumer group protocol) and size partitions for 10x–100x load.
- Control **backpressure, consumer lag, and poison pills** using KEDA lag-based autoscaling, load shedding, circuit breakers, and bounded dead-letter queues (DLQs).
- Architect **ordered streams, stateful windowing with watermarks, Event Sourcing / CQRS, Debezium CDC, Temporal workflows, and priority/delayed job queues**.

---

## Prerequisites & Cross-References
- **System Design Foundations:** [`../00-foundations/README.md`](../00-foundations/README.md)
- **Data Storage & Replication:** [`../02-data-storage/README.md`](../02-data-storage/README.md)
- **Reliability & Unexpected Traffic:** [`../07-reliability-and-unexpected-traffic/README.md`](../07-reliability-and-unexpected-traffic/README.md)
- **CS Fundamentals — Distributed Messaging Summary:** [`../../07-cs-fundamentals/system-design-fundamentals/README.md`](../../07-cs-fundamentals/system-design-fundamentals/README.md)
- **Implementation Patterns (Idempotency & Queues):** [`../../06-project-patterns/README.md`](../../06-project-patterns/README.md)

---

## Module Contents

| # | Topic | Level | Focus | Status |
| :-: | :--- | :--- | :--- | :-: |
| `00` | [Async Messaging & Decoupling](./00-async-messaging-and-decoupling.md) | Beginner | Temporal/spatial decoupling, Little's Law, load leveling under 10x–100x spikes | Complete |
| `01` | [Message Queues vs. Event Logs](./01-message-queues-vs-event-logs.md) | Beginner | Competing consumers vs. offset-tracked append-only logs, retention, replay | Complete |
| `02` | [Pub/Sub & Fan-Out Patterns](./02-pub-sub-and-fanout-patterns.md) | Intermediate | Topic/content filtering, fan-out amplification, celebrity topic mitigation | Complete |
| `03` | [Delivery Guarantees & Deduplication](./03-delivery-guarantees-and-deduplication.md) | Intermediate | At-most-once, at-least-once, effective exactly-once, Bloom + Redis dedup, retry storms | Complete |
| `04` | [Kafka Internals: Partitions, Offsets & Consumer Groups](./04-kafka-internals-partitions-offsets-consumer-groups.md) | Intermediate | Kafka 4.0 KRaft (no ZooKeeper), KIP-848, zero-copy `sendfile`, page cache | Complete |
| `05` | [Backpressure & Consumer Lag](./05-backpressure-and-consumer-lag.md) | Intermediate | Pull vs. push flow control, lag-drain math, KEDA autoscaling, load shedding | Complete |
| `06` | [Dead Letter Queues & Poison Pills](./06-dead-letter-queues-and-poison-pills.md) | Intermediate | Head-of-line blocking, max-receive thresholds, DLQ isolation, safe replay | Complete |
| `07` | [Ordering Guarantees & Partition Keys](./07-ordering-guarantees-and-partition-keys.md) | Intermediate | Per-key ordering, hot partition skew, key salting vs. global ordering | Complete |
| `08` | [Stream Processing: Windows & Watermarks](./08-stream-processing-windows-watermarks.md) | Advanced | Tumbling/sliding/session windows, event time vs. processing time, late data | Complete |
| `09` | [Event Sourcing & CQRS](./09-event-sourcing-and-cqrs.md) | Advanced | Immutable event store, projections, snapshots, eventual consistency | Complete |
| `10` | [Change Data Capture (Debezium)](./10-change-data-capture-debezium.md) | Advanced | Log-based CDC, transactional outbox, schema evolution, dual-write elimination | Complete |
| `11` | [Batch vs. Micro-Batch vs. Streaming](./11-batch-vs-microbatch-vs-streaming.md) | Intermediate | Latency/throughput/cost trade-offs, Lambda vs. Kappa architecture | Complete |
| `12` | [Long-Running Workflows (Temporal)](./12-long-running-workflows-temporal.md) | Advanced | Durable execution, sagas, compensating transactions, timers & retries | Complete |
| `13` | [Priority Queues & Delayed Jobs](./13-priority-queues-and-delayed-jobs.md) | Intermediate | Multi-lane queues, starvation prevention, timing wheels, Redis/DB schedulers | Complete |

---

**Navigation:** [Prev Module: 03 Caching](../03-caching/README.md) | [Next: 00 Async Messaging & Decoupling](./00-async-messaging-and-decoupling.md)
