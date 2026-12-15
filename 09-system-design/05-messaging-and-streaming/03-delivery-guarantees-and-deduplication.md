# Delivery Guarantees & Deduplication

> Why distributed messaging cannot provide magical network-level exactly-once delivery, how **At-Least-Once + Idempotent Consumers** achieves effective exactly-once outcomes, and how to size Bloom filters and tame retry storms under 10x–100x spikes.

| Metadata | Value |
| :--- | :--- |
| **Category** | Messaging & Streaming |
| **Level** | Intermediate |
| **Prerequisites** | [02 Pub/Sub & Fan-Out Patterns](./02-pub-sub-and-fanout-patterns.md) |
| **Time to Read** | 25–30 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [What It Is & Why It Exists](#1-what-it-is--why-it-exists)
2. [Intuition & Mental Model](#2-intuition--mental-model)
3. [How It Works Inside](#3-how-it-works-inside)
4. [Worked Math / Estimation / Simulation](#4-worked-math--estimation--simulation)
5. [Scaling Behaviour (1x -> 10x -> 100x)](#5-scaling-behaviour-1x---10x---100x)
6. [Failure Modes & Traffic Spike Behaviour](#6-failure-modes--traffic-spike-behaviour)
7. [Trade-Offs & Alternatives](#7-trade-offs--alternatives)
8. [When to Use (and When NOT to Use)](#8-when-to-use-and-when-not-to-use)
9. [Interview Questions](#9-interview-questions)
10. [Further Reading](#10-further-reading)

---

## 1. What It Is & Why It Exists
In an asynchronous network, packets can be dropped or delayed, and processes can crash *after* executing work but *before* sending an `ACK`. Because of the **Two Generals' Problem**, no messaging protocol can guarantee a message crosses a network link *literally once* in all failure modes. Instead, systems choose among three semantics:
- **At-Most-Once:** Producer sends without retrying, or consumer `ACK`s *before* processing. Fast, zero duplicates, but messages can be silently lost.
- **At-Least-Once:** Producer retries until `ACK`ed; consumer `ACK`s *after* processing. Zero data loss, but crashes or timeouts cause **duplicate deliveries**.
- **Effectively-Once (Exact End-to-End State):** **At-Least-Once delivery + Idempotent Consumer** (or broker-level transactional `read-process-write`, like Kafka Transactions within a closed Kafka-to-Kafka boundary).

## 2. Intuition & Mental Model
- **Analogy:** Paying a restaurant bill.
  - *At-most-once:* Drop cash on the table and walk out—maybe the wind blows it away.
  - *At-least-once:* Keep handing the cashier a check until you get a signed receipt—if the receipt gets lost, you might hand over two checks.
  - *Idempotent Consumer:* Put a unique `invoice_id` on the check so the cashier's ledger rejects a duplicate `invoice_id` instead of charging you twice.
- **Core Invariant:** Never rely on the broker alone for exactly-once side effects to external databases or 3P APIs. The **destination state store** must enforce idempotency.

## 3. How It Works Inside
```mermaid
flowchart LR
    P["Producer (key=evt_123)"] -->|"1. Retry on timeout"| B[("Broker")]
    B -->|"2. Deliver (maybe 2x)"| C["Consumer"]
    C -->|"3. Check Bloom / Redis"| D{"Seen evt_123?"}
    D -->|"Yes (Duplicate)"| ACK["ACK & Skip"]
    D -->|"No (New)"| TX["DB TX: Apply + Insert idemp_key"]
    TX -->|"4. Commit & ACK"| B
```
*Legend: Producers retry safely using stable event IDs; consumers check a fast deduplication layer and commit business state + `idempotency_key` atomically.*

1. **Producer Idempotence (Kafka `enable.idempotence=true`):** Producer attaches `(ProducerID, SequenceNumber)` per partition. If a network glitch causes a retry, the broker sees the duplicate sequence number and `ACK`s without writing twice to the log.
2. **Consumer Idempotency (Two Layers):**
   - **Fast-Path Filter (Optional):** In-memory/Redis **Bloom filter** rejects obvious recent duplicates in microseconds, or falls through on "maybe seen" to the exact store.
   - **Authoritative Dedup (Required):** A `UNIQUE(idempotency_key)` constraint in the same ACID DB transaction as the business mutation (e.g., `INSERT INTO processed_events ... ON CONFLICT DO NOTHING`).

## 4. Worked Math / Estimation / Simulation
**Deduplication Store Sizing (24-Hour Window at 50,000 msg/s):**
- **Assumptions:** `50,000 msg/s` -> $n = 50{,}000 \times 86{,}400 = 4{,}320{,}000{,}000$ (`4.32 billion`) keys/day.
- **Exact Hash Set (Redis/Memcached):** At `~64 bytes` per entry (UUID + hash overhead + TTL):
  $$\text{RAM} = 4.32 \times 10^9 \times 64\text{ B} \approx 257.49\text{ GiB RAM}$$
- **Bloom Filter Pre-Filter ($p = 10^{-4}$ false-positive rate):**
  $$m = -\frac{n \ln p}{(\ln 2)^2} \approx 82.81\text{ Gbits} = 9.64\text{ GiB RAM}, \quad k = \frac{m}{n}\ln 2 \approx 13.3\text{ hashes}$$
  - **26.7x RAM reduction** (`9.64 GiB` vs. `257.49 GiB`). Remember: a Bloom filter has false positives (`0.01%`), so a positive hit must still double-check the exact DB/Redis store, while a negative hit (`99.99%` of new traffic) skips the exact store lookup!

**Retry Storm Amplification (`simulation, illustrative`):**
- **Scenario:** `10,000 req/s` baseline, `50%` transient failure during a downstream brownout.
  - **Immediate 3 Retries (No Backoff):** Geometric amplification $1 + 0.5 + 0.25 + 0.125 = 1.875\times \rightarrow \mathbf{18{,}750\text{ req/s}}$ hitting an already-struggling service (and with 5 retries on 90% failure, load explodes up to `~5.9x`!).
  - **Exponential Backoff + Full Jitter (spread over 30s):** Immediate load stays at `10,000 req/s` with retries amortized as a `~292 req/s` trickle, giving the downstream time to recover.

## 5. Scaling Behaviour (1x -> 10x -> 100x)
- **1x (Baseline):** `UNIQUE` key table in Postgres/MySQL or Redis `SET NX EX` handles `1k–10k checks/s` effortlessly.
- **10x (Spike):** Dedup index (`processed_events`) grows 10x faster. If unbounded without TTL/partitioning, B-tree index no longer fits in DB buffer pool and random IOPS spike. **Fix:** Partition `processed_events` by day/hour and `DROP PARTITION` after retention window, or put a Redis/Bloom pre-filter in front.
- **100x (Extreme Spike / Retry Storm):**
  - **What saturates first:** Central Redis dedup cluster or DB primary write IOPS.
  - **How architecture adapts:** Switch to **natural idempotency** wherever possible (`SET balance = 500` or `UPSERT` with monotonic `version > current_version`) which needs **zero** separate dedup table, and enforce **retry budgets** (e.g., max 10% of total requests may be retries) to kill retry storms.

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Retry Storm** | Downstream stays down long after root cause is fixed | Synchronized immediate retries multiply load by 3x–10x | Exponential backoff + full jitter + client-side **retry budget** |
| **Non-Atomic Dedup** | Duplicate charge despite having a Redis dedup check | Consumer writes to DB, crashes before `SET idemp_key` in Redis | Store `idemp_key` inside the **same** ACID DB transaction as the business write |
| **Bloom Filter False Drop** | Valid new event skipped as "duplicate" | Using a Bloom filter alone without checking exact store on positive hit | Bloom filter is only a fast negative check; always verify positives against DB |
| **Dedup Table Bloat** | DB writes slow down 10x after 30 days | `processed_events` table never pruned; B-tree exceeds RAM | Time-partitioned table (`DROP PARTITION` old days) or Redis TTL |

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **At-Most-Once** | Lowest latency; zero dedup state | Silent data loss on crash/network drop | Metrics, telemetry, clickstreams where 0.1% loss is acceptable |
| **At-Least-Once + Idempotent DB** | Zero data loss; works across any external DB/API | Requires `idempotency_key` & dedup storage/design | Payments, orders, inventory, webhooks (95% of business systems) |
| **Kafka Transactions (EOS)** | Built-in `read-process-write` atomicity | Only covers Kafka -> Kafka; ~15–30% latency/throughput overhead | Pure stream-processing pipelines (e.g., Kafka Streams / Flink) |

## 8. When to Use (and When NOT to Use)
- **Use At-Least-Once + Idempotency** for all financial, state-changing, and customer-facing workflows.
- **Use At-Most-Once** only for high-volume observability/analytics where dropping a fraction of events during a 100x spike is preferable to slowing down the primary request path.

## 9. Interview Questions

<details>
<summary>1. [Basic] Why is "exactly-once delivery" over a network considered impossible, and what do engineers actually mean by it?</summary>

- **Concise Answer:** Due to the Two Generals' Problem, a sender cannot distinguish a lost message from a lost `ACK`. Engineers achieve **effectively-once processing** by combining **at-least-once delivery** with **idempotent consumers**.
- **Go Deeper:** Even Kafka's "Exactly-Once Semantics (EOS)" only guarantees atomic `read-process-write` *within* Kafka topics; the moment you write to an external DB or email API, you still need an idempotency key.
- **Common Trap:** Claiming "we just turn on Kafka EOS and never worry about duplicates in our Postgres database."
</details>

<details>
<summary>2. [Intermediate] How do you make an email-sending or payment-charging consumer idempotent if the 3P API doesn't support transactions with your DB?</summary>

- **Concise Answer:** Pass a deterministic `idempotency_key` (e.g., `order_id + step_name`) to the 3P API (like Stripe's `Idempotency-Key` header), and record the outcome in your local DB before `ACK`ing the message.
- **Go Deeper:** If the 3P API does *not* support idempotency keys (e.g., legacy SMTP), use a local state machine (`PENDING -> SENDING -> SENT`) with a lease/lock so only one worker attempts the call, accepting the tiny crash window between SMTP send and DB update.
- **Common Trap:** Generating a fresh `uuid4()` inside the consumer right before calling Stripe—retries will generate a new UUID and double-charge the customer!
</details>

<details>
<summary>3. [Intermediate] When would you use a Bloom filter in front of a deduplication database, and what is the danger?</summary>

- **Concise Answer:** Use a Bloom filter when 99%+ of incoming keys are unique and `4B+` keys won't fit in RAM (`9.64 GiB` vs `257.49 GiB`). The danger is **never** trusting a Bloom filter's "yes" (false positive) to drop a message without checking the exact DB.
- **Go Deeper:** A Bloom filter has zero false negatives: if it says "not seen," the key is guaranteed new. If it says "maybe seen," fall back to the exact Redis/DB check.
- **Common Trap:** Dropping messages solely on a Bloom filter hit, silently losing `0.01%` (or more as the filter fills) of valid customer events.
</details>

<details>
<summary>4. [Advanced] During a 10x spike, your Kafka consumer's `max.poll.interval.ms` expires during a slow DB write. What happens?</summary>

- **Concise Answer:** Kafka assumes the consumer is dead, triggers a consumer group rebalance, and reassigns the partition to another consumer—which re-reads from the last committed offset and **re-processes the entire un-committed batch** (duplicate storm).
- **Go Deeper:** Keep `max.poll.records` small enough that a batch finishes well inside `max.poll.interval.ms`, or offload slow I/O while heartbeating, and ensure all writes are idempotent.
- **Common Trap:** Setting `max.poll.interval.ms` to 30 minutes to hide slowness instead of fixing batch size and idempotency.
</details>

<details>
<summary>5. [Basic] What is "natural idempotency" vs. "key-based idempotency"?</summary>

- **Concise Answer:** Natural idempotency means the operation itself produces the same state if repeated (e.g., `SET status = 'SHIPPED'`, `DELETE`, or `UPSERT` with `version`), requiring no extra dedup table. Key-based idempotency tracks explicit `event_id`s for non-idempotent ops like `balance += 10`.
- **Go Deeper:** Converting `INCREMENT balance BY 10` into `UPSERT` with a monotonic version or ledger entry (`INSERT INTO ledger(tx_id, amount) ON CONFLICT DO NOTHING`) eliminates duplicate-application bugs.
- **Common Trap:** Assuming `UPDATE ... SET count = count + 1` is idempotent.
</details>

## 10. Further Reading
- [Stripe Engineering — Designing Robust and Predictable APIs with Idempotency](https://stripe.com/blog/idempotency)
- [Confluent / Apache Kafka — Idempotent Producer & Transactions](https://kafka.apache.org/documentation/#semantics)

---

**Navigation:** [Prev: 02 Pub/Sub & Fan-Out Patterns](./02-pub-sub-and-fanout-patterns.md) | [Module Index](./README.md) | [Next: 04 Kafka Internals: Partitions, Offsets & Consumer Groups](./04-kafka-internals-partitions-offsets-consumer-groups.md)
