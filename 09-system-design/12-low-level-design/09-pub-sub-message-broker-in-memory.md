# In-Memory Pub/Sub Message Broker (Low-Level Design)

> Thread-safe, partitioned in-memory Pub/Sub broker with subscriber offsets, bounded per-subscriber queues, slow-consumer backpressure, and dead-letter handling.

| Metadata | Value |
| :--- | :--- |
| **Type** | Low-Level Design (LLD) |
| **Primary Sketch Language** | Java (interfaces, records, concurrent queues) |
| **Prerequisites** | [`08-solid-design-patterns`](../../08-solid-design-patterns/README.md) |
| **Time to Read** | 25 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [Requirements (Functional & Non-Functional)](#1-requirements-functional--non-functional)
2. [Class Diagram (Mermaid)](#2-class-diagram-mermaid)
3. [Interfaces & Relationships (Java Sketches)](#3-interfaces--relationships-java-sketches)
4. [Design Patterns Used & Why](#4-design-patterns-used--why)
5. [Key Flows (Sequence Diagram)](#5-key-flows-sequence-diagram)
6. [Core Algorithms (Pseudocode / Java)](#6-core-algorithms-pseudocode--java)
7. [Extension Points](#7-extension-points)
8. [Concurrency & Thread-Safety Considerations](#8-concurrency--thread-safety-considerations)
9. [Test Cases](#9-test-cases)
10. [Interview Follow-Ups](#10-interview-follow-ups)

---

## 1. Requirements (Functional & Non-Functional)

### Functional Requirements
1. **Topics & Partitions:** Create `Topic`s with $P$ ordered partitions; messages with the same `partitionKey` land in the same partition (per-key FIFO ordering).
2. **Pub/Sub & Consumer Groups:** Support both **fan-out** (multiple independent `Subscriber`s receive every message) and **consumer groups** (each message in a partition is delivered to one subscriber in the group).
3. **Offset Tracking & Replay:** Track `offset` per `(topic, partition, subscriberId)` so subscribers can `seek(offset)` or replay from retention buffer.
4. **Retries & Dead-Letter Queue (DLQ):** Failed deliveries retry with bounded attempts before routing to a `DLQ` topic.

### Non-Functional & Unexpected-Traffic Requirements
1. **Slow-Consumer Isolation:** One slow or crashed subscriber must **never** block publishers or fast subscribers on the same topic.
2. **Bounded Memory:** Topic retention buffers and subscriber dispatch queues must have strict capacity bounds.
3. **10x / 100x Burst & Slow-Consumer Storms:**
   - **Publisher 100x Spike:** Use per-partition `ReentrantReadWriteLock` / append-only ring buffers; apply configurable `OverflowPolicy` (`DROP_OLDEST`, `DROP_NEWEST`, `BLOCK_WITH_TIMEOUT`) when a subscriber lags.
   - **Poison-Pill Message:** A message that throws an exception on every delivery attempt must be moved to `DLQ` after `maxRetries` rather than looping infinitely and stalling the partition.

---

## 2. Class Diagram (Mermaid)

```mermaid
classDiagram
    class MessageBroker {
        -Map~String, Topic~ topics
        +createTopic(String name, int partitions)
        +publish(String topic, Message)
        +subscribe(String topic, Subscriber, OverflowPolicy)
    }
    class Topic {
        -String name
        -List~Partition~ partitions
        -Partitioner partitioner
        +publish(Message) long
    }
    class Partition {
        -int id
        -RingBuffer~Message~ log
        -List~SubscriberWorker~ subscribers
        +append(Message) long
    }
    class SubscriberWorker {
        -Subscriber subscriber
        -BlockingQueue~Message~ queue
        -AtomicLong offset
        -OverflowPolicy policy
        +enqueue(Message)
        +run()
    }
    class Subscriber {
        <<interface>>
        +onMessage(Message) AckStatus
    }
    class Partitioner {
        <<interface>>
        +partition(String key, int numPartitions) int
    }

    MessageBroker *-- Topic
    Topic *-- Partition
    Topic --> Partitioner
    Partition o-- SubscriberWorker
    SubscriberWorker --> Subscriber
```

*Legend:* `MessageBroker` routes `Message`s to `Topic` -> `Partition`; each `Partition` fans out asynchronously to independent `SubscriberWorker` queues.

---

## 3. Interfaces & Relationships (Java Sketches)

```java
public enum AckStatus { ACK, RETRY, DEAD_LETTER }
public enum OverflowPolicy { BLOCK_WITH_TIMEOUT, DROP_OLDEST, DROP_NEWEST, DISCONNECT_SLOW }

public record Message(String id, String partitionKey, byte[] payload, long timestampMs) {}

public interface Subscriber {
    String id();
    AckStatus onMessage(Message msg);
}

public interface Partitioner {
    int selectPartition(String key, int partitionCount);
}

public interface Broker {
    void createTopic(String name, int partitions, int retentionCapacity);
    void publish(String topicName, Message message);
    Subscription subscribe(String topicName, Subscriber subscriber, OverflowPolicy policy);
}
```

---

## 4. Design Patterns Used & Why

| Pattern | Where Applied | Why It Fits |
| :--- | :--- | :--- |
| **Observer** | `Partition` -> `SubscriberWorker`s | Decouples publishers from consumers; adding/removing subscribers requires zero publisher changes. |
| **Strategy** | `Partitioner` (`HashPartitioner`, `RoundRobinPartitioner`) & `OverflowPolicy` | Swaps routing and backpressure semantics per topic/subscriber without altering core broker loops. |
| **Producer-Consumer** | Bounded `ArrayBlockingQueue` inside `SubscriberWorker` | Isolates publisher threads from slow `Subscriber.onMessage()` execution. |
| **Proxy / Decorator** | `RetryingSubscriberDecorator` | Wraps `Subscriber` with exponential backoff + DLQ routing cleanly. |

---

## 5. Key Flows (Sequence Diagram)

```mermaid
sequenceDiagram
    actor Pub as Publisher
    participant Broker as MessageBroker
    participant Part as Partition
    participant W1 as FastWorker
    participant W2 as SlowWorker

    Pub->>Broker: publish("orders", msg)
    Broker->>Part: selectPartition(msg.key) & append(msg)
    Part->>W1: enqueue(msg) [non-blocking]
    Part->>W2: enqueue(msg)
    alt W2 queue full (DROP_OLDEST)
        W2->>W2: poll oldest & offer(msg)
    end
    Part-->>Pub: ack(offset)

    par Async Delivery
        W1->>W1: subscriber1.onMessage(msg) -> ACK
    and
        W2->>W2: subscriber2.onMessage(msg) -> slow!
    end
```

---

## 6. Core Algorithms (Pseudocode / Java)

### Non-Blocking Fan-Out with Slow-Consumer Backpressure
```java
public void enqueue(Message msg) {
    if (queue.offer(msg)) return; // fast path

    switch (overflowPolicy) {
        case DROP_NEWEST -> droppedCount.incrementAndGet();
        case DROP_OLDEST -> {
            queue.poll(); // evict oldest unread message
            if (!queue.offer(msg)) droppedCount.incrementAndGet();
        }
        case BLOCK_WITH_TIMEOUT -> {
            if (!queue.offer(msg, 50, TimeUnit.MILLISECONDS)) {
                droppedCount.incrementAndGet();
            }
        }
        case DISCONNECT_SLOW -> closeAndUnsubscribe();
    }
}
```

### Bounded Retry + Dead-Letter Routing
```java
int attempt = 0;
while (attempt < maxRetries) {
    AckStatus status = subscriber.onMessage(msg);
    if (status == AckStatus.ACK) {
        offset.incrementAndGet();
        return;
    }
    if (status == AckStatus.DEAD_LETTER) break;
    attempt++;
    backoff(attempt);
}
dlqBroker.publish(topicName + ".DLQ", msg);
offset.incrementAndGet(); // advance past poison pill
```

---

## 7. Extension Points

1. **Consumer Groups (`ConsumerGroupCoordinator`):** Assign each `Partition` to at most one active `SubscriberWorker` in a group (rebalancing when a consumer joins/leaves).
2. **TTL / Time-Based Retention:** Evict messages from `Partition`'s ring buffer once `now - msg.timestampMs > retentionMs` in addition to `maxSize`.
3. **Wildcard / Topic Filtering:** Add a `TopicMatcher` (`orders.*`) or header-based `MessageFilter` predicate on `SubscriberWorker` to skip irrelevant messages before enqueueing.

---

## 8. Concurrency & Thread-Safety Considerations

- **Per-Partition Append Lock:** `Partition.append()` locks only that partition, allowing $P$ publishers to write to $P$ partitions in parallel.
- **Zero Lock Held During Delivery:** `Partition` copies/enqueues references to `SubscriberWorker` queues and releases its lock immediately. `Subscriber.onMessage()` runs on the worker's own thread (or virtual thread), never inside a partition lock.
- **Behavior Under 10x / 100x Load & Unexpected Traffic:**
  - **100x Fan-Out Burst:** Bounded `ArrayBlockingQueue` (e.g., `capacity = 10_000`) caps heap usage per subscriber; `DROP_OLDEST` or `DISCONNECT_SLOW` protects fast subscribers and the JVM from OOM when one consumer stalls.
  - **Hot-Key Skew (100x traffic on `key = "VIP"`):** All messages for `"VIP"` hit one partition, preserving strict FIFO order; non-keyed messages (`key == null`) use `RoundRobinPartitioner` to spread load evenly across all $P$ partitions.

---

## 9. Test Cases

1. **Per-Key Ordering:** Publish 1,000 messages with `key = "order-1"` across 4 partitions -> all 1,000 arrive at the subscriber in exact publish order.
2. **Slow-Consumer Isolation:** `Subscriber A` sleeps `100 ms` per message; `Subscriber B` processes immediately -> `Subscriber B` receives all 100 messages in `< 50 ms` without waiting on `A`.
3. **Overflow Policy (`DROP_OLDEST`):** Queue capacity 2; publish `M1, M2, M3, M4` before worker starts -> worker receives `M3, M4` (`droppedCount == 2`).
4. **Poison-Pill DLQ:** Subscriber returns `RETRY` 3 times -> message is published to `orders.DLQ` and subsequent messages continue processing.

---

## 10. Interview Follow-Ups

<details>
<summary>1. Push (per-subscriber queue) vs. Pull (Kafka-style offset polling) — which is better?</summary>

- **Push:** Lower latency for small in-memory event buses, but requires per-subscriber queues and explicit backpressure (`OverflowPolicy`).
- **Pull:** Consumers pull batches at their own pace from a shared `Partition` log using their `offset`; naturally handles slow consumers with zero extra per-subscriber memory, at the cost of polling/long-polling complexity.

</details>

<details>
<summary>2. How do you support message replay (`seek(offset)`) without keeping messages in memory forever?</summary>

Store messages in a **bounded ring buffer** (`capacity = R`) inside each `Partition`. A subscriber can `seek(targetOffset)` as long as `targetOffset >= oldestAvailableOffset`; if older, return `OffsetOutOfRangeException`.

</details>

<details>
<summary>3. What if you have 10,000 topics and 50,000 subscribers — can you spawn 50,000 platform threads?</summary>

No—50,000 OS threads would exhaust stack memory and cause context-switch thrashing. Use **Java Virtual Threads** (or a shared bounded `ForkJoinPool` / reactor `ExecutorService` scheduling non-empty `SubscriberWorker`s).

</details>

<details>
<summary>4. How do you guarantee "at-least-once" vs "at-most-once" delivery?</summary>

- **At-most-once:** Advance `offset` *before* calling `subscriber.onMessage()`.
- **At-least-once:** Advance `offset` *only after* `onMessage()` returns `AckStatus.ACK` (and design subscribers to be idempotent using `Message.id()`).

</details>

<details>
<summary>5. How do you avoid losing messages during graceful broker shutdown?</summary>

Stop accepting new `publish()` calls, drain in-flight `SubscriberWorker` queues up to a `shutdownTimeoutMs`, persist/log uncommitted offsets, and then terminate worker executors.

</details>

---

**Navigation:** [Prev: 08 Movie Ticket Booking Concurrency](./08-movie-ticket-booking-concurrency.md) | [Module Index](./README.md) | [Next: 10 Task Scheduler and Thread Pool](./10-task-scheduler-and-thread-pool.md)
