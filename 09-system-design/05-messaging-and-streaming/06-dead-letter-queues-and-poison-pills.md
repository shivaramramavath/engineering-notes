# Dead Letter Queues & Poison Pills (System Design Pattern)

> Isolating unprocessable "poison pill" messages after bounded retries so they do not cause head-of-line blocking, infinite retry loops, or worker exhaustion during 10x–100x spikes.

| Metadata | Value |
| :--- | :--- |
| **Category** | Messaging & Streaming / Reliability |
| **Level** | Intermediate |
| **Prerequisites** | [05 Backpressure & Consumer Lag](./05-backpressure-and-consumer-lag.md) |
| **Time to Read** | 20–25 minutes |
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
A **poison pill** is a message that repeatedly crashes a consumer or fails permanently (e.g., malformed JSON, missing required field, deserialization schema mismatch, or a permanent `400 Bad Request` bug). Without isolation:
- In a **Queue**, the message keeps returning after visibility timeout, burning 100% of worker CPU/threads in an infinite retry loop.
- In a **Kafka Partition**, a consumer that crashes before committing the offset restarts at the exact same offset forever—halting the entire partition (**head-of-line blocking**).

## 2. Forces & Constraints
- **Transient vs. Permanent Errors:** A `503 Service Unavailable` or DB deadlock is *transient* (should retry with backoff); a `DeserializationException` or `400 Bad Request` is *permanent* (retrying 1,000 times will never succeed and wastes capacity).
- **Zero Silent Data Loss:** You cannot simply `catch (Exception e) { log.error(...); ACK(); }`—that silently drops customer orders or payments.
- **Safe Replay:** Messages moved to a Dead Letter Queue (DLQ) must retain enough context (original topic, partition, offset, exception stack trace, retry count) to be inspected, fixed, and replayed safely.

## 3. The Pattern & Diagram
```mermaid
flowchart LR
    M["Main Topic / Queue"] --> C["Consumer"]
    C -->|"Transient Error"| R["Retry Topic / Backoff"]
    R -->|"Retry <= N"| C
    C -->|"Permanent Error OR Retries > N"| DLQ[("Dead Letter Queue (DLQ)")]
    DLQ -->|"Alert + Fix Bug"| OPS["Ops / Automated Replay"]
    OPS -->|"Rate-Limited Replay"| M
```
*Legend: Permanent errors route immediately to the DLQ; transient errors retry up to `N` times with backoff before DLQ isolation, unblocking healthy messages.*

## 4. Step-by-Step Flow
1. **Error Classification:**
   - **Permanent (`4xx`, schema/JSON parse failure):** Skip retries—route straight to the **DLQ** and commit/ACK the offset immediately.
   - **Transient (`5xx`, timeout, deadlock):** Route to a delayed retry (`retry-5s` -> `retry-1m`) or increment `ApproximateReceiveCount` (SQS).
2. **Bounded Retry Threshold (`maxReceiveCount`):** Once `attempts >= N` (typically `3–5`), move the message to the DLQ with enriched headers (`x-original-topic`, `x-error-class`, `x-failed-at`).
3. **Alerting & Retention:** Trigger an alert when DLQ ingress rate spikes (e.g., `> 0.1%` of traffic). Retain DLQ messages longer than main topics (e.g., `14–30 days`) so engineers have time to deploy a fix.
4. **Rate-Limited Replay:** After deploying the fix, replay DLQ messages back into the main pipeline through a **token-bucket rate limiter** so a 100k-message replay doesn't cause a second outage.

## 5. Worked Simulation / Numbers & Behaviour Under Traffic Spikes
**Poison Pill Worker Exhaustion Math:**
- **Assumptions:** Normal throughput = `10,000 msg/s`, poison pill rate = `1%` (`100 poison pills/s`). Each failed attempt retries `5 times` with a `2-second` downstream timeout.
- **Wasted Capacity:**
  $$100\text{ pills/s} \times 5\text{ retries} \times 2\text{ s/retry} = \mathbf{1{,}000\text{ wasted worker-seconds/s}}$$
  You need **1,000 extra worker threads** doing nothing except timing out on poison pills!
- **Under a 10x Spike (`100,000 msg/s` for 60s) with 1% Poison Rate:**
  - `100,000 * 0.01 * 60 = 60,000` DLQ messages (`~61.4 MB` at `1 KiB/msg`).
  - With immediate permanent-error DLQ routing (`0` retries for `4xx`/parse errors), healthy `99,000 msg/s` traffic flows uninterrupted, and DLQ storage stays tiny (`61.4 MB`).

## 6. Where It Breaks
- **Out-of-Order Execution (Kafka):** Moving message `k=42` (e.g., `OrderCreated`) to a retry/DLQ topic while letting `k=43` (`OrderShipped`) proceed breaks per-key ordering! **Fix:** For strict per-key ordering, either halt only key `42` in a per-key state store, or accept that DLQ replay must handle out-of-order/stale events idempotently.
- **DLQ Flood During Downstream Outage:** If a downstream DB goes down for 10 minutes, *every* message fails `3` retries and lands in the DLQ—flooding the DLQ with `10M` healthy messages that weren't poison pills! **Fix:** Pair retries with a **Circuit Breaker** that pauses consumption (`consumer.pause()`) when downstream failure rate exceeds `50%`, instead of dumping valid traffic into the DLQ.
- **Poison Pill Replay Loop:** Replaying the DLQ without fixing the bug—or without a `replay_count` header—creates an infinite ping-pong loop.

## 7. Variants & Combining with Other Patterns
- **Non-Blocking Retry Topics (Kafka):** `main-topic` -> `retry-10s` -> `retry-60s` -> `dlq-topic`. Prevents a single slow/failing message from blocking a Kafka partition.
- **SQS Redrive Policy + Redrive-to-Source:** Built-in `maxReceiveCount` moves poison messages to a dead-letter SQS queue, with one-click rate-limited redrive back to the source queue.
- **Schema Registry Enforcement (Avro/Protobuf):** Reject malformed schemas at the **producer** before they ever enter the broker, eliminating deserialization poison pills.

## 8. Real-World Examples (DOCUMENTED / INFERRED)
- **DOCUMENTED (Uber Engineering — Kafka Non-Blocking Retry & DLQ):** Uber documented its multi-topic retry/DLQ architecture for Kafka (using delayed retry topics + DLQ) to prevent poison pills from blocking entire partitions at high scale.
- **DOCUMENTED (AWS SQS Dead-Letter Queues):** Native `RedrivePolicy` (`maxReceiveCount`) and `StartMessageMoveTask` for rate-limited (`maxNumberOfMessagesPerSecond`) DLQ replay.

## 9. Interview Questions

<details>
<summary>1. [Basic] What is a poison pill message, and why is it especially dangerous in Kafka compared to SQS?</summary>

- **Concise Answer:** A poison pill is a message that consistently fails processing (e.g., malformed payload or deterministic bug). In SQS, other workers keep draining the queue; in Kafka, a crash loop before offset commit halts the entire partition (head-of-line blocking).
- **Go Deeper:** In Kafka, you must catch the exception, publish the failed record to a retry/DLQ topic, and commit the main offset so healthy messages behind it can proceed.
- **Common Trap:** Assuming Kafka automatically moves failed messages to a DLQ—Kafka brokers have no built-in DLQ; the consumer framework (e.g., Spring Kafka, Kafka Connect) must implement it.
</details>

<details>
<summary>2. [Intermediate] How do you prevent a 10-minute downstream database outage from dumping millions of valid messages into your DLQ?</summary>

- **Concise Answer:** Use a **Circuit Breaker** on the downstream dependency. When failure rate spikes (e.g., `> 50%` over 10s), open the circuit and pause consumption (`consumer.pause()`), keeping messages safely in the main queue/log instead of burning retries into the DLQ.
- **Go Deeper:** DLQs are for *bad individual messages*, not *systemic downstream outages*. Mixing both makes DLQ replay painful and triggers false poison-pill alerts.
- **Common Trap:** Relying solely on `maxRetries=3` for all errors without a circuit breaker.
</details>

<details>
<summary>3. [Intermediate] Why should you classify errors before retrying, instead of retrying every exception 5 times?</summary>

- **Concise Answer:** Permanent errors (`JsonParseException`, `400 Bad Request`, `NullPointerException`) will never succeed on retry. Retrying them 5 times with timeouts wastes `5x` worker capacity during a 10x spike and delays DLQ alerting.
- **Go Deeper:** At `10,000 msg/s` with `1%` poison rate, 5 retries * 2s timeout wastes `1,000` worker-seconds every second. Route permanent errors straight to the DLQ on attempt 1.
- **Common Trap:** Treating `catch (Exception e)` uniformly for both network timeouts and schema validation errors.
</details>

<details>
<summary>4. [Advanced] What happens to per-key ordering when you route a failed event to a retry topic or DLQ?</summary>

- **Concise Answer:** Per-key ordering is broken if newer events for the same `partition_key` continue processing on the main topic while the older event sits in the retry/DLQ topic.
- **Go Deeper:** If strict per-key ordering is mandatory (e.g., bank ledger state transitions), you must either block that key (store pending events for `key` in a side state store until resolved) or design consumers with monotonic `version` checks so out-of-order replays are safely ignored/reconciled.
- **Common Trap:** Enabling non-blocking retry topics on an ordered Kafka stream without checking if downstream consumers tolerate out-of-order events.
</details>

<details>
<summary>5. [Basic] What metadata should every message in a DLQ carry, and how should you replay it?</summary>

- **Concise Answer:** Carry `original_topic`, `original_partition/offset`, `error_class`, `stack_trace`, `first_failed_at`, and `retry_count`. Replay through a **rate limiter** after fixing the root cause.
- **Go Deeper:** Without rate limiting, replaying `500,000` DLQ messages at max speed can trigger a thundering herd against the main service.
- **Common Trap:** Replaying a DLQ directly in a tight loop without inspecting why messages failed or throttling the replay rate.
</details>

## 10. Further Reading
- [AWS SQS — Dead-Letter Queues & Redrive](https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/sqs-dead-letter-queues.html)
- [Confluent — Error Handling & Dead Letter Queues in Kafka](https://developer.confluent.io/patterns/event-processing/dead-letter-queue/)

---

**Navigation:** [Prev: 05 Backpressure & Consumer Lag](./05-backpressure-and-consumer-lag.md) | [Module Index](./README.md) | [Next: 07 Ordering Guarantees & Partition Keys](./07-ordering-guarantees-and-partition-keys.md)
