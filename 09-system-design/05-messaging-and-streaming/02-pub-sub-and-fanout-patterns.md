# Pub/Sub & Fan-Out Patterns (System Design Pattern)

> Broadcasting a single published event to $N$ independent subscribers via topic or content filtering, while preventing $O(N)$ fan-out amplification from saturating brokers under 10x–100x spikes.

| Metadata | Value |
| :--- | :--- |
| **Category** | Messaging & Streaming |
| **Level** | Intermediate |
| **Prerequisites** | [01 Message Queues vs. Event Logs](./01-message-queues-vs-event-logs.md) |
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
When an event occurs (e.g., `OrderPlaced`, `VideoUploaded`, `CelebrityPosted`), multiple independent downstream services (Billing, Inventory, Notifications, Analytics, Search Index) need to react. Hardcoding HTTP calls from the producer to all $N$ services creates tight coupling, slows down the producer to the slowest downstream service, and fails partially if one service is down.

## 2. Forces & Constraints
- **Producer Isolation:** The publisher must emit the event once (`O(1)` work) without knowing how many subscribers exist or whether they are currently healthy.
- **Independent Failure & Speed:** A slow Analytics consumer must not delay real-time Fraud Detection or Notifications.
- **Fan-Out Amplification:** A single incoming event multiplied by $F$ subscribers turns a `10x` ingress spike into a `10 * F` egress/storage explosion.

## 3. The Pattern & Diagram
```mermaid
flowchart LR
    P["Producer (Order Service)"] -->|"1 event"| T["Pub/Sub Topic (OrderPlaced)"]
    T -->|"Fan-out"| Q1["Queue: Notifications"]
    T -->|"Filter: total > $100"| Q2["Queue: Fraud"]
    T -->|"Fan-out"| Q3["Queue: Analytics"]
    Q1 --> W1["Email/Push Workers"]
    Q2 --> W2["Fraud Workers"]
    Q3 --> W3["Warehouse Sink"]
```
*Legend: Topic-to-Queue fan-out (e.g., SNS -> SQS or Kafka Topic -> Consumer Groups) gives each subscriber an isolated buffer so slow consumers never block fast ones.*

## 4. Step-by-Step Flow
1. **Publish Once:** Producer sends `OrderPlaced` (with event metadata/attributes like `country=US`, `total=250`) to the Pub/Sub topic.
2. **Subscription Matching & Filtering:** The broker evaluates subscriptions—either **Topic-based** (wildcards like `orders.*.created`) or **Content/Attribute-based** (filter `total > 100`)—at the broker layer so irrelevant subscribers never wake up.
3. **Isolated Delivery (Fan-Out-to-Queues):** For durable workloads, the topic fans out into **per-subscriber queues** (SNS -> SQS) or **per-subscriber consumer groups** (Kafka). Each subscriber drains at its own pace.

## 5. Worked Simulation / Numbers & Behaviour Under Traffic Spikes
**Fan-Out Amplification Math:**
- **Assumptions:** Baseline publisher rate = `1,000 events/s`, payload = `2 KiB` (`2,048 bytes`).

| Fan-Out Factor ($F$) | 1x Egress Bandwidth | 10x Spike Egress ($10{,}000\text{ evt/s}$) | Architectural Impact |
| :--- | :--- | :--- | :--- |
| $F = 5$ | `10.24 MB/s` | `0.10 GB/s` | Single broker NIC handles easily |
| $F = 50$ | `102.40 MB/s` | `1.02 GB/s` | Approaches 10 Gbps NIC limit; needs partitioning/sharding |
| $F = 1{,}000$ | `2,048.00 MB/s` (`2.05 GB/s`) | `20.48 GB/s` | Saturates standard brokers; requires hierarchical fan-out or pull-on-read |
| $F = 10{,}000$ | `20,480.00 MB/s` (`20.48 GB/s`) | `204.80 GB/s` | **Push fan-out collapses**; must switch to **Fan-out on Read** |

- **Key Takeaway at 10x–100x:** Fan-out multiplies ingress spikes by $F$. If $F = 50$ and ingress jumps 100x, egress jumps **5,000x** relative to a single stream.

## 6. Where It Breaks
- **The "Celebrity" / High-Fan-Out Problem:** Pushing a single celebrity post to `10M` follower queues (`F = 10,000,000`) creates massive write amplification and delays delivery for minutes/hours. **Fix:** Hybrid **Fan-out on Write** (for normal users `< 10k` followers) + **Fan-out on Read** (for celebrities, merged at timeline read time).
- **Ephemeral Pub/Sub Data Loss:** Pure in-memory Pub/Sub (e.g., basic Redis `PUBLISH/SUBSCRIBE` without Streams) drops messages if a subscriber disconnects for 1 second during a deploy. **Fix:** Always pair Pub/Sub topics with durable queues or an event log for critical business events.
- **Filter CPU Bottleneck:** Complex regex/JSON-body content filtering on `100k msg/s` burns broker CPU. **Fix:** Filter only on flat message **header attributes** (`event_type`, `tier`), never parse deep JSON bodies in the broker.

## 7. Variants & Combining with Other Patterns
- **SNS + SQS (Fan-Out-to-Queue):** Combines Pub/Sub routing with per-subscriber durable queues, DLQs, and independent scaling.
- **Kafka Multi-Consumer-Group:** Zero-copy fan-out—the broker stores the message **once** on disk, and $N$ consumer groups read from the shared OS page cache.
- **Claims-Check Pattern (Large Payloads):** For `> 256 KiB` payloads (e.g., images/videos), store the blob in S3/GCS and fan out only the tiny S3 URI; otherwise fan-out bandwidth explodes by $F \times \text{payload size}$.

## 8. Real-World Examples (DOCUMENTED / INFERRED)
- **DOCUMENTED (Twitter / X Home Timeline, 2012–2013 architecture talks):** Twitter famously combined **fan-out on write** (pushing tweets to followers' Redis timeline caches) for regular users with **fan-out on read** for high-follower "celebrity" accounts to avoid massive write amplification during viral spikes.
- **DOCUMENTED (AWS SNS + SQS Fan-Out):** Standard cloud pattern documented by AWS where a single SNS topic fans out with attribute filtering into multiple isolated SQS queues so billing, analytics, and notifications scale and fail independently.

## 9. Interview Questions

<details>
<summary>1. [Basic] Why should you fan out from a Pub/Sub topic into per-subscriber queues instead of having one shared queue?</summary>

- **Concise Answer:** A shared queue uses competing consumers—only *one* subscriber would receive each message. Per-subscriber queues ensure every service receives a copy and isolates slow or crashed subscribers.
- **Go Deeper:** In Kafka, this isolation is achieved natively by giving each service its own `group.id` on the same topic.
- **Common Trap:** Subscribing multiple different microservices to the *same* Kafka `group.id`—they will accidentally load-balance events between each other and each miss half the events!
</details>

<details>
<summary>2. [Intermediate] How does Redis Pub/Sub differ from Kafka or SNS+SQS during a subscriber restart?</summary>

- **Concise Answer:** Classic Redis `PUBLISH/SUBSCRIBE` is fire-and-forget (at-most-once): if a subscriber is disconnected for 5 seconds during a restart or spike, all messages published during that window are permanently lost.
- **Go Deeper:** Use **Redis Streams** (`XADD` / `XREADGROUP`), Kafka, or SNS+SQS whenever message durability across restarts is required.
- **Common Trap:** Using basic Redis Pub/Sub for order events or billing notifications because it's "already in the stack."
</details>

<details>
<summary>3. [Advanced] You have a Pub/Sub system where 0.1% of topics have 1,000,000 subscribers ("celebrity topics"). How do you prevent them from starving normal topics?</summary>

- **Concise Answer:** Switch celebrity topics from **fan-out on write** (pushing 1M copies) to **fan-out on read** (pull/merge at read time), or route celebrity fan-out to an isolated worker tier so normal low-fan-out topics stay sub-second.
- **Go Deeper:** Also use **broker-side storage sharing** (like Kafka's single log read by many groups) instead of duplicating payloads into 1M separate queues.
- **Common Trap:** Trying to solve 1M-subscriber push fan-out simply by adding more queue workers—you'll saturate network and storage IOPS.
</details>

<details>
<summary>4. [Intermediate] How do you handle 5 MB payloads in a Pub/Sub system with 20 subscribers during a 10x spike?</summary>

- **Concise Answer:** Use the **Claim-Check pattern**: upload the 5 MB payload once to object storage (S3/GCS) and publish only a `< 1 KB` metadata pointer event through Pub/Sub.
- **Go Deeper:** At `10,000 events/s` with `F=20`, pushing 5 MB directly requires `1 TB/s` of broker egress; Claim-Check reduces broker egress to `~200 MB/s` and lets only subscribers that actually need the blob fetch it.
- **Common Trap:** Raising broker `max.message.bytes` to 10 MB, which wrecks broker memory, replication latency, and GC pauses.
</details>

<details>
<summary>5. [Basic] What is the difference between topic-based filtering and content-based filtering?</summary>

- **Concise Answer:** Topic-based filtering routes solely on the topic/subject string (e.g., `payments.us.failed`), whereas content-based filtering evaluates predicates against message attributes or payload fields (e.g., `amount > 1000`).
- **Go Deeper:** Header-attribute filtering (`O(1)` lookup on indexed headers) scales well under 10x–100x spikes; deep payload parsing does not.
- **Common Trap:** Putting high-cardinality IDs (like `user_id`) into topic names—creating millions of topics overwhelms broker metadata.
</details>

## 10. Further Reading
- [AWS Architecture — Fanout with SNS and SQS](https://docs.aws.amazon.com/sns/latest/dg/sns-sqs-as-subscriber.html)
- [Enterprise Integration Patterns — Publish-Subscribe Channel & Claim Check](https://www.enterpriseintegrationpatterns.com/)

---

**Navigation:** [Prev: 01 Message Queues vs. Event Logs](./01-message-queues-vs-event-logs.md) | [Module Index](./README.md) | [Next: 03 Delivery Guarantees & Deduplication](./03-delivery-guarantees-and-deduplication.md)
