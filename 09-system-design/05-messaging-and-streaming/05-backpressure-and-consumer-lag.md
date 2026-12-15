# Backpressure & Consumer Lag (System Design Pattern)

> Preventing memory exhaustion, cascading retries, and multi-hour backlog spirals when producer arrival rate exceeds consumer drain capacity under 10x–100x spikes.

| Metadata | Value |
| :--- | :--- |
| **Category** | Messaging & Streaming / Reliability |
| **Level** | Intermediate |
| **Prerequisites** | [04 Kafka Internals: Partitions, Offsets & Consumer Groups](./04-kafka-internals-partitions-offsets-consumer-groups.md) |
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
Even with an asynchronous broker in the middle, **infinite buffering is a myth**. If producers emit `80,000 msg/s` during a 10x flash crowd while consumers only drain `10,000 msg/s`:
- **Consumer Lag** ($\text{Latest Offset} - \text{Committed Offset}$) grows at `70,000 msg/s`.
- If the broker **pushes** unbounded messages to consumers, consumer memory overflows (`OOMKilled`).
- If lag drains too slowly after the spike ends, SLA-sensitive messages (OTPs, fraud alerts, checkout confirmations) expire before being processed.

## 2. Forces & Constraints
- **Pull vs. Push:** Push brokers risk overwhelming slow consumers; pull consumers (`Kafka poll()`, `SQS ReceiveMessage`) naturally pace themselves to their own processing speed.
- **Downstream Bottleneck:** Scaling consumers 10x is useless—and dangerous—if the downstream PostgreSQL database or 3P API can only handle `15,000 writes/s`.
- **Cold-Start Delay:** Autoscaling pods (KEDA/HPA) takes `20–60 seconds` to pull images, warm caches, and rebalance partitions; lag accumulates rapidly during that window.

## 3. The Pattern & Diagram
```mermaid
flowchart LR
    P["Producers"] -->|"1. Rate limit / Shed if lag > crit"| B[("Broker / Kafka")]
    B -->|"2. Pull up to max.poll.records"| C["Consumers (Bounded Pool)"]
    B -.->|"3. Lag metric"| KEDA["KEDA Autoscaler"]
    KEDA -.->|"4. Scale pods (up to partitions)"| C
    C -->|"5. Token Bucket / Circuit Breaker"| DB[("Downstream DB / 3P API")]
```
*Legend: Pull-based consumption caps in-flight memory; KEDA scales consumers on lag metrics within partition and downstream DB limits; edge load shedding protects the broker if lag crosses critical thresholds.*

## 4. Step-by-Step Flow
1. **Consumer-Side Pull & Bounded Prefetch:** Consumers request a bounded batch (`max.poll.records`, `MaxNumberOfMessages`, or RabbitMQ `basic.qos` prefetch count) only when local worker slots are free.
2. **Lag-Driven Autoscaling (KEDA):** Monitor **consumer lag** (and **lag velocity**, i.e., `d(lag)/dt`) rather than CPU alone—a consumer waiting on slow DB I/O has low CPU even while lag explodes! Scale pods via **KEDA** up to `min(num_partitions, downstream_max_concurrency)`.
3. **Downstream Protection:** Wrap downstream calls in a **Circuit Breaker** + **Concurrency Limiter**. If the DB degrades, consumers pause (`pause()` partition in Kafka) instead of burning CPU on doomed retries.
4. **Upstream Backpressure / Load Shedding:** If lag exceeds SLA (e.g., `> 10 minutes` of backlog), shed low-priority traffic at the API edge (`429 Too Many Requests` / `503 Retry-After`) or drop expired TTL messages.

## 5. Worked Simulation / Numbers & Behaviour Under Traffic Spikes
**Lag Accumulation & Drain Simulation (`simulation, illustrative`):**
- **Assumptions:** Baseline arrival = `8,000 msg/s`; baseline consumer capacity = `10,000 msg/s` (10 pods @ `1,000 msg/s` each).
- **Spike:** At $t = 10\text{ s}$ to $t = 70\text{ s}$ (`60 seconds`), a 10x spike hits at `80,000 msg/s`, then returns to `8,000 msg/s`.

| Strategy | Peak Lag (at $t=69\text{ s}$) | Post-Spike Drain Time | Operational Outcome |
| :--- | :--- | :--- | :--- |
| **Static 10 Pods (No Autoscale)** | `4,200,000 msgs` | `2,100 s` (**35.0 minutes**) | Only `2,000 msg/s` spare capacity; SLA breached for 35 min |
| **KEDA Autoscale (10 -> 40 Pods, 30s Cold Start)** | `3,300,000 msgs` | `103 s` (**1.7 minutes**) | Scales at $t=40\text{ s}$ to `40,000 msg/s`; drains 20x faster |

- **100x Spike (`800,000 msg/s` for 60s):** Generates `~47.4M` messages in 1 minute. Even with 40 pods (`40k msg/s`), drain takes `~20 minutes`. Without **priority lanes** ([Note 13](./13-priority-queues-and-delayed-jobs.md)) or **edge load shedding**, critical OTPs/payments get stuck behind 47M low-priority analytics events.

## 6. Where It Breaks
- **CPU-Based HPA Trap:** Scaling consumers on `CPU > 70%` fails when consumers are I/O-bound (waiting on DB/HTTP)—CPU stays at `15%` while lag hits `10 million`. **Fix:** Scale on **Consumer Lag** via KEDA.
- **Pause-Induced Rebalance:** Pausing a Kafka consumer by stopping `poll()` triggers a `max.poll.interval.ms` timeout and rebalance storm. **Fix:** Call `consumer.pause(partitions)` and keep calling `poll()` in the loop so heartbeats continue while backpressure is active.
- **Autoscaling Past Partition Count:** Scaling from 16 to 64 pods on a 16-partition topic leaves 48 pods idle.

## 7. Variants & Combining with Other Patterns
- **Reactive Streams / TCP Backpressure:** End-to-end credit-based flow control (e.g., gRPC streaming, RSocket, Akka Streams) where consumers grant explicit `request(n)` credits upstream.
- **Priority / Multi-Lane Topics:** Separate `events.critical` from `events.bulk` so a 100x bulk spike never creates lag for critical user flows.
- **Stale-Message TTL Drop:** If a message's `now - enqueue_ts > max_sla`, discard/log it immediately instead of wasting scarce drain capacity on expired work.

## 8. Real-World Examples (DOCUMENTED / INFERRED)
- **DOCUMENTED (KEDA — Kubernetes Event-Driven Autoscaling):** Widely used CNCF project that reads Kafka consumer group lag or SQS `ApproximateNumberOfMessagesVisible` directly to scale worker Deployments from `0` or `N` up to `maxReplicaCount` (https://keda.sh/).
- **DOCUMENTED (Netflix Zuul / Prioritized Load Shedding):** Netflix Tech Blog documents shedding lower-priority requests at the edge during overload so critical playback paths remain healthy (https://netflixtechblog.com/).

## 9. Interview Questions

<details>
<summary>1. [Basic] Why is pull-based consumption (Kafka, SQS) generally safer than push-based consumption during a traffic spike?</summary>

- **Concise Answer:** In a pull model, consumers only request messages when they have free worker slots and memory, preventing the broker from overwhelming slow consumers with unbounded in-flight data.
- **Go Deeper:** Even push brokers like RabbitMQ mitigate this via `basic.qos` (`prefetchCount`), which turns push into a bounded credit-based pull window.
- **Common Trap:** Setting `prefetchCount = 0` (unlimited) in RabbitMQ or `max.poll.records = 5000` in Kafka when each record takes 100 ms—causing OOM crashes or rebalance timeouts.
</details>

<details>
<summary>2. [Intermediate] Why does a 1-minute 10x spike take 35 minutes to drain if your consumers only have 20% headroom?</summary>

- **Concise Answer:** Because drain time equals $\frac{\text{Excess Backlog}}{\text{Consumer Capacity} - \text{Post-Spike Arrival Rate}}$. With `80k/s` arrival vs `10k/s` capacity for `60s`, you accumulate `4.2M` messages; draining at `2k/s` spare capacity takes `4.2M / 2k = 2,100 s` (`35 min`).
- **Go Deeper:** This is why static capacity planning for "average + 20%" fails catastrophically under bursty workloads—you need either **elastic consumer autoscaling (KEDA)** or **high spare headroom**.
- **Common Trap:** Thinking "a 1-minute spike only delays things by 1 minute."
</details>

<details>
<summary>3. [Intermediate] How should you autoscale Kafka consumers in Kubernetes—CPU/Memory HPA or KEDA Lag?</summary>

- **Concise Answer:** Use **KEDA** on Kafka consumer lag (and lag growth rate), capped at the topic's partition count and the downstream database's safe concurrency limit.
- **Go Deeper:** Also configure a **stabilization window** (scale-down cooldown, e.g., 5 minutes) so pods don't flap up and down and cause unnecessary consumer rebalances.
- **Common Trap:** Scaling on CPU when consumers are waiting on network/DB I/O—HPA will never trigger while lag climbs to millions.
</details>

<details>
<summary>4. [Advanced] Your downstream payment gateway is returning `429 Too Many Requests`. How do you apply backpressure in a Kafka consumer without triggering a rebalance?</summary>

- **Concise Answer:** Call `consumer.pause(partitions)` on the Kafka client while continuing to call `consumer.poll()` on each loop iteration, and resume only after a backoff/circuit-breaker probe succeeds.
- **Go Deeper:** Calling `poll()` while paused returns 0 records immediately, keeping the consumer's group membership and heartbeats alive without dropping offsets or triggering rebalances.
- **Common Trap:** Calling `Thread.sleep(60_000)` inside the poll loop, which exceeds `max.poll.interval.ms` and kicks the consumer out of the group.
</details>

<details>
<summary>5. [Basic] What is "lag velocity" and why is it better than raw lag for alerting?</summary>

- **Concise Answer:** Raw lag is `latest_offset - committed_offset`; lag velocity is its derivative (`d(lag)/dt`). A positive velocity means consumers are actively falling behind *right now*, whereas a high-but-falling lag means autoscaling is already draining the backlog.
- **Go Deeper:** Alerting on `lag > 10,000` causes false pages during normal batch jobs; alerting on `estimated_drain_time > SLA` (or `lag_velocity > 0` for 5 minutes) catches real incidents.
- **Common Trap:** Setting static raw-lag thresholds that ignore throughput differences between topics.
</details>

## 10. Further Reading
- [KEDA — Kubernetes Event-Driven Autoscaling](https://keda.sh/)
- [Google SRE Book — Handling Overload (Ch. 21)](https://sre.google/sre-book/handling-overload/)

---

**Navigation:** [Prev: 04 Kafka Internals: Partitions, Offsets & Consumer Groups](./04-kafka-internals-partitions-offsets-consumer-groups.md) | [Module Index](./README.md) | [Next: 06 Dead Letter Queues & Poison Pills](./06-dead-letter-queues-and-poison-pills.md)
