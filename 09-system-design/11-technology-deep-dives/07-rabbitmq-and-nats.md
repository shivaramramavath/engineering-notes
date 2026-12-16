# RabbitMQ & NATS (Component Deep Dive)

> Push-based **AMQP** task/routing broker (**RabbitMQ** with Raft-based Quorum Queues) contrasted with ultra-lightweight subject-based pub/sub and **JetStream** (**NATS**)—covering routing topologies, prefetch backpressure, memory alarms, and 100x queue-buildup survival.

| Metadata | Value |
| :--- | :--- |
| **Category** | Messaging / Pub-Sub & Work Queues |
| **Level** | Intermediate |
| **Prerequisites** | [Messaging & Streaming](../05-messaging-and-streaming/README.md), [Apache Kafka](./06-apache-kafka.md) |
| **Time to Read** | 25–30 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [What It Is & The Problem It Solves](#1-what-it-is--the-problem-it-solves)
2. [How It Works Inside](#2-how-it-works-inside)
3. [Key Configuration & Design Decisions](#3-key-configuration--design-decisions)
4. [Scaling Behaviour (Where It Scales & Where It Stops)](#4-scaling-behaviour-where-it-scales--where-it-stops)
5. [Failure Modes & How to Survive Them](#5-failure-modes--how-to-survive-them)
6. [Behaviour Under Traffic Spikes](#6-behaviour-under-traffic-spikes)
7. [Trade-Offs & Alternatives](#7-trade-offs--alternatives)
8. [When to Use (and When NOT to Use)](#8-when-to-use-and-when-not-to-use)
9. [Typical Technologies, Monitoring Signals & Cost Notes](#9-typical-technologies-monitoring-signals--cost-notes)
10. [Interview Questions](#10-interview-questions)
11. [Further Reading](#11-further-reading)

---

## 1. What It Is & The Problem It Solves

Not every messaging workload is a multi-TB append-only event log. Often you need **competing-worker task queues** (ack/nack individual jobs, dead-lettering, per-message TTL/priority), **fine-grained routing** (`orders.eu.paid`), or **sub-millisecond microservice RPC / edge pub-sub**.

- **RabbitMQ:** An **Erlang/OTP** smart broker implementing **AMQP 0-9-1** (and MQTT/STOMP). Producers publish to **Exchanges**, which route messages to **Queues**; RabbitMQ pushes messages to consumers and deletes them upon acknowledgment (`basic.ack`).
- **NATS:** A **Go-based**, ultra-lightweight, cloud-native messaging system built around hierarchical **subjects** (`sensors.us.*.temp`) and wildcard matching. **Core NATS** is fire-and-forget at-most-once (`< 1 ms` latency); **NATS JetStream** adds Raft-replicated persistent streams, consumer groups, and built-in KV/Object stores.

---

## 2. How It Works Inside

```mermaid
flowchart LR
    subgraph RMQ["RabbitMQ (Smart Broker)"]
        P1["Publisher"] -->|"Routing Key"| Ex["Exchange (Direct/Topic/Fanout)"]
        Ex -->|"Binding"| Q["Quorum Queue (Raft Replicated)"]
        Q -->|"Push + basic.qos"| W1["Worker Pool"]
    end
    subgraph NATS["NATS + JetStream"]
        P2["Publisher"] -->|"Subject: a.b.c"| Core["NATS Core Router (Wildcard Trie)"]
        Core -->|"At-Most-Once"| Sub["Subscribers"]
        Core -->|"Persist"| JS["JetStream (Raft Stream)"]
    end
```

**Legend:** RabbitMQ decouples routing (`Exchange`) from storage (`Queue`) and tracks per-message ACK state. NATS routes via an in-memory subject trie (`*` single token, `>` multi-token tail), optionally persisting into **JetStream** Raft groups.

### Core Mechanics
1. **RabbitMQ Exchanges & Queue Types:**
   - **Exchanges:** `Direct` (exact key), `Topic` (wildcard `*.error`), `Fanout` (broadcast), `Headers`.
   - **Quorum Queues (Default for HA):** Replaced deprecated Classic Mirrored Queues; uses **Raft consensus** across 3/5 nodes for strong durability and predictable failover.
   - **RabbitMQ Streams:** Append-only log queues for Kafka-like high-throughput replay without deleting on ACK.
2. **NATS Core vs. JetStream:**
   - **Core NATS:** Purely in-memory TCP pub/sub. If a subscriber is offline, messages are dropped (ideal for real-time telemetry, presence, RPC). Supports **Queue Groups** for load-balanced workers.
   - **JetStream:** Persists subjects into Raft-replicated streams with at-least-once / exactly-once (dedup window) delivery, pull/push consumers, and built-in **KV** & **Object Store**.
   - **Topologies:** **Superclusters** (mesh of clusters) + **Leaf Nodes** (edge/IoT gateways bridging to cloud).

---

## 3. Key Configuration & Design Decisions

| System | Key Setting | Recommended Practice | Why It Matters |
| :--- | :--- | :--- | :--- |
| **RabbitMQ** | **`basic.qos` (Prefetch)** | `10`–`100` (not `0` unlimited!) | Prevents a fast-connecting worker from hoarding 100k unacked messages in RAM while others starve. |
| **RabbitMQ** | **Queue Type** | **Quorum Queue** (`x-queue-type: quorum`) | Classic queues lose data or split-brain on network partitions; Quorum Queues use Raft. |
| **RabbitMQ** | **Publisher Confirms** | Enabled + `mandatory` flag | Guarantees broker persisted the message to Raft quorum before returning success. |
| **NATS** | **Core vs. JetStream** | Core for ephemeral RPC; JetStream for durable tasks | Core gives sub-ms, zero-disk overhead; JetStream adds Raft fsync cost. |
| **NATS** | **`MaxMsgs` / `MaxBytes` / `DiscardPolicy`** | Explicit limits (`DiscardOld` or `DiscardNew`) | Prevents runaway streams from filling broker disks during consumer outages. |

### Sizing & Capacity Math (Worked Example)
Suppose a **RabbitMQ Quorum Queue** (3-node cluster, `RF=3`) processes **20,000 msg/sec** with **2 KB** average payload:
- **Ingress rate:** $20{,}000 \times 2\text{ KB} = \mathbf{40\text{ MB/s}}$.
- **Raft replication + WAL:** Leader writes locally and replicates to 2 followers ($40\text{ MB/s} \times 3 = 120\text{ MB/s}$ total disk writes + `80 MB/s` inter-node traffic).
- **Queue backlog during 1-hour consumer outage:** $20{,}000 \times 3{,}600 \times 2\text{ KB} \approx \mathbf{144\text{ GB}}$ (134 GiB).
- **Crucial insight:** RabbitMQ is *not* designed to hold 100+ GB backlogs in classic RAM-heavy queues; if multi-hour backlogs are common, use **RabbitMQ Streams**, **NATS JetStream**, or **Kafka**—or set `x-max-length` + Dead-Letter Exchange (DLX) to shed excess.

---

## 4. Scaling Behaviour (Where It Scales & Where It Stops)

- **RabbitMQ:**
  - **Scales** by adding **more queues** across cluster nodes (each Quorum Queue has 1 Raft leader) and adding competing consumers (`prefetch` tuned).
  - **Stops:** A **single queue** is bound to one Raft leader (typically caps at ~20k–50k msg/s for Quorum Queues). Deep queues (> millions of queued messages) increase memory/disk overhead.
- **NATS:**
  - **Scales** Core NATS to **millions of msg/sec** per server and across global **Superclusters** with virtually zero per-subject overhead (unlike Kafka partitions).
  - **Stops:** JetStream streams are Raft-replicated; a single stream's write throughput is bounded by Raft quorum `fsync` (~50k–200k msg/s depending on batching/payload). Scale further by sharding streams by subject prefix.

---

## 5. Failure Modes & How to Survive Them

| Failure Mode | Mechanism | Mitigation |
| :--- | :--- | :--- |
| **RabbitMQ Memory / Disk Alarm (Global Freeze)** | When queue backlog pushes RAM > `vm_memory_high_watermark` (40%) or disk < limit, RabbitMQ **blocks ALL publishers** across the cluster! | Cap queue lengths (`x-max-length` + DLX), keep consumers scaled, and monitor `mem_alarm` / `disk_free_alarm`. |
| **Channel / Connection Churn** | Opening/closing an AMQP connection + channel per HTTP request kills RabbitMQ CPU. | Always reuse long-lived connections and pool channels per thread/goroutine. |
| **NATS Slow Consumer Cut-Off** | In Core NATS, if a subscriber cannot keep up, its outbound buffer fills and the broker **disconnects the slow consumer** to protect other subscribers. | Use **Queue Groups** to load-balance across workers, or move to **JetStream** pull consumers. |
| **Unbounded Redelivery Loop** | A crashing worker `nack`s with `requeue=true` endlessly, burning 100% CPU. | Set `x-delivery-limit` on Quorum Queues (RabbitMQ) or `MaxDeliver` (NATS JetStream) to route poison pills to a **Dead-Letter Queue**. |

---

## 6. Behaviour Under Traffic Spikes

- **10x Spike:**
  - **RabbitMQ:** Prefetch (`basic.qos`) prevents workers from OOMing; queues absorb the burst on disk/RAM while KEDA autoscales workers on queue depth.
  - **NATS:** Core NATS routes 10x spikes in microseconds; JetStream absorbs bursts into NVMe-backed Raft logs.
- **100x Spike (Consumer Outage / Backlog Avalanche):**
  - **Symptom:** Producers spike 100x or consumers crash $\rightarrow$ RabbitMQ queue grows to millions of messages $\rightarrow$ broker hits `vm_memory_high_watermark` $\rightarrow$ **TCP backpressure blocks all publishers**, cascading timeouts back to API gateways!
  - **Defense:**
    1. **Queue Length Caps (`x-max-length`) + `overflow: reject-publish` or `drop-head`:** Fail fast or shed oldest non-critical messages rather than freezing the entire broker.
    2. **Priority / Tenant Isolation:** Separate critical queues (payments) from noisy queues (emails/analytics) onto separate clusters or vhosts.
    3. **NATS JetStream Pull Consumers:** Workers pull batches (`Fetch(100)`) at their own pace, eliminating broker-side push overload.

---

## 7. Trade-Offs & Alternatives

| Dimension | RabbitMQ (Quorum) | NATS (Core / JetStream) | Apache Kafka |
| :--- | :--- | :--- | :--- |
| **Primary Strength** | Complex routing, per-msg ACK/TTL/DLX | Ultra-low latency, wildcards, edge leaf nodes | Multi-GB/s durable replayable event log |
| **Delivery Model** | Push (with `basic.qos`) | Push (Core) / Pull & Push (JetStream) | Pull (offset-based) |
| **Deep Backlog Handling** | Weak (use Streams or cap length) | Good (JetStream disk retention) | Excellent (TB/PB + S3 tiered storage) |
| **Operational Footprint** | Erlang cluster (3–7 nodes) | Single Go binary (~20 MB!) | Heavy JVM cluster (KRaft + brokers) |

---

## 8. When to Use (and When NOT to Use)

- **Use RabbitMQ when:** You need a **smart work queue** with flexible routing (topic/headers exchanges), per-message ACKs, dead-lettering, priority queues, or AMQP compatibility.
- **Use NATS when:** You need **sub-millisecond microservice RPC/pub-sub**, millions of dynamic wildcard subjects, edge/IoT **Leaf Nodes**, or a lightweight single-binary broker with optional **JetStream** persistence.
- **Do NOT use RabbitMQ/NATS Core when:** You need a multi-day/multi-month replayable event log at GB/s scale for analytics & stream processing (use **Kafka** or **ClickHouse** ingestion pipelines).

---

## 9. Typical Technologies, Monitoring Signals & Cost Notes

- **Ecosystem:** RabbitMQ 3.13/4.x (Quorum Queues, Streams), NATS Server 2.10+ (JetStream), KEDA (`rabbitmq` / `nats-jetstream` scalers), Amazon MQ.
- **Golden Monitoring Signals:**
  - **RabbitMQ:** `queue_messages_ready`, `queue_messages_unacknowledged`, `mem_alarm`, `disk_free_alarm`, `consumer_utilisation`.
  - **NATS:** `slow_consumers` (Core), JetStream `stream_messages`, `consumer_num_ack_pending`, `consumer_num_redelivered`, Raft leader elections.
- **Cost Notes:** NATS has one of the lowest resource footprints in distributed systems (a few hundred MB RAM for 100k+ msg/s in Core mode), making it dramatically cheaper than JVM-based brokers at small-to-medium scale.

---

## 10. Interview Questions

<details>
<summary>1. What happens in RabbitMQ if you leave `basic.qos` (prefetch) unset (`0`) during a traffic spike?</summary>

RabbitMQ pushes *all* available messages as fast as TCP allows to the first connected consumer. That single worker's memory explodes with unacknowledged messages (and OOM-crashes), while newly autoscaled workers sit idle because no messages remain ready in the queue. Always set `prefetch` (e.g., `10–50`) so work distributes fairly.
</details>

<details>
<summary>2. Why did RabbitMQ replace Classic Mirrored Queues with Quorum Queues?</summary>

Classic Mirrored Queues used a custom primary-backup protocol that struggled with split-brain recovery, blocking synchronization of large queues, and subtle data-loss edge cases on node restarts. **Quorum Queues** use **Raft consensus**, giving mathematically proven safety, automatic leader election, and `x-delivery-limit` poison-pill protection.
</details>

<details>
<summary>3. How does NATS Core differ from NATS JetStream, and when do you use each?</summary>

**Core NATS** is purely in-memory, at-most-once pub/sub with sub-millisecond latency—if a subscriber is offline or slow, messages are dropped. Use it for live telemetry, presence, and synchronous request-reply RPC. **JetStream** adds Raft-replicated disk persistence, replay, and at-least-once/exactly-once ACKs for durable workflows and task queues.
</details>

<details>
<summary>4. Your RabbitMQ cluster suddenly stops accepting publishes from *every* microservice, even for healthy queues. What happened?</summary>

RabbitMQ triggered a **global memory or disk alarm** (`vm_memory_high_watermark` or `disk_free_limit`). When *any* queue builds a huge backlog (e.g., a dead consumer) and exhausts node RAM/disk, RabbitMQ blocks **all publisher TCP connections** across the broker to avoid crashing. Fix: cap non-critical queues with `x-max-length` + `overflow: reject-publish` or `drop-head`, and isolate critical workloads.
</details>

<details>
<summary>5. Compare RabbitMQ, NATS, and Kafka for a system with 100,000 IoT devices sending telemetry to edge gateways and cloud.</summary>

**NATS** excels here: IoT devices publish to hierarchical subjects (`device.<id>.telemetry`), **NATS Leaf Nodes** run on lightweight edge hardware (~20 MB binary) and bridge to cloud **JetStream** clusters over intermittent WANs, and wildcard subscriptions (`device.*.telemetry`) avoid creating 100,000 Kafka partitions.
</details>

---

## 11. Further Reading
- [RabbitMQ Quorum Queues & Production Checklist](https://www.rabbitmq.com/docs/quorum-queues)
- [NATS & JetStream Architecture Docs](https://docs.nats.io/)
- [Messaging & Streaming Fundamentals](../05-messaging-and-streaming/README.md)

---

**Navigation:** [Prev: 06 Apache Kafka](./06-apache-kafka.md) | [Module Index](./README.md) | [Next: 08 Apache Cassandra & ScyllaDB](./08-apache-cassandra-and-scylladb.md)
