# Idempotency & The Exactly-Once Myth

> Why "exactly-once delivery" is impossible over an unreliable network, and how idempotent operations + deduplication keys achieve **effectively-once processing** even under 100x retry storms.

| Metadata | Value |
| :--- | :--- |
| **Category** | Distributed Theory / Reliability |
| **Level** | Intermediate |
| **Prerequisites** | [08-saga-pattern-and-compensating-actions.md](./08-saga-pattern-and-compensating-actions.md), [14-retries-backoff-jitter-and-retry-budgets.md](../07-reliability-and-unexpected-traffic/14-retries-backoff-jitter-and-retry-budgets.md) |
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

In distributed systems, **delivery guarantees** describe what happens between a sender and a receiver over an unreliable network:

1. **At-most-once:** Fire and forget. If the packet or response is lost, the sender never retries. Zero duplicates, but silent data loss.
2. **At-least-once:** The sender retries until it receives an acknowledgment (`ACK`). Zero data loss (assuming bounded crashes), but if the `ACK` is lost after the receiver already processed the request, the retry causes a **duplicate execution**.
3. **Exactly-once delivery (the myth):** Truly guaranteeing that a physical network packet or RPC executes *once and only once* without coordination is impossible—this is equivalent to the **Two Generals Problem**. Even if TCP retransmits transparently, application-level crashes between committing state and sending the HTTP response leave the client uncertain.

What systems actually build is **effectively-once processing** (often marketed as "exactly-once semantics"):

$$\text{At-Least-Once Delivery} + \text{Idempotent Receiver} = \text{Effectively-Once Processing}$$

**Idempotency** means applying an operation $f$ multiple times produces the same state change as applying it once: $f(f(x)) = f(x)$.
- **Naturally idempotent:** `SET balance = 100`, `DELETE FROM sessions WHERE id = 42`, `PUT /users/7` (full replacement).
- **Not naturally idempotent:** `POST /payments` (`balance -= 50`), `INSERT INTO orders`, `INCR counter`. These require an **idempotency key** (deduplication token) stored atomically with the state change.

For implementation recipes in application code, see [06-project-patterns: Consistency & Concurrency](../../06-project-patterns/consistency-and-concurrency/README.md).

---

## 2. Intuition & Mental Model

Imagine mailing a check with a unique serial number `#9001` to your bank:
- **Without idempotency:** If the mail carrier loses the bank's receipt, you mail a second check. The bank cashes both—you are charged twice.
- **With idempotency:** You write `Check #9001` on the memo line. When the duplicate arrives, the teller checks the ledger: *"`#9001` was already cashed for $50; here is a copy of your original receipt."* Your balance changes once, no matter how many times the check is delivered.

**Core Invariants:**
1. **Client-generated key:** The client (or edge gateway) must generate the `Idempotency-Key` *before* the first attempt and reuse the exact same key across all retries.
2. **Atomic commit:** The idempotency record and the business mutation must commit in the **same atomic transaction** (or use a conditional write / state machine with `IN_PROGRESS` -> `COMPLETED`).
3. **Payload fingerprint check:** Store a hash of the request payload alongside the key. If a client reuses the same key with *different* parameters, reject with `422 Unprocessable Entity` / `409 Conflict` instead of silently returning a stale result.

---

## 3. How It Works Inside

A production idempotency layer uses a **three-state lifecycle** (`IN_PROGRESS`, `COMPLETED`, `FAILED_RETRYABLE`) to handle both sequential retries and **concurrent duplicate requests** (e.g., user double-clicks or hedged retries).

```mermaid
flowchart TD
    Req["Client Request + Key K"] --> Check{"Key K in Store?"}
    Check -->|No| Lock["Insert K: IN_PROGRESS"]
    Lock -->|Unique Violation| Busy["409 Conflict / Retry-After"]
    Lock -->|Acquired| Exec["Begin DB Tx: Mutate + Save Result"]
    Exec --> Done["Update K: COMPLETED + Response"]
    Done --> Resp["Return Response"]
    Check -->|Yes: COMPLETED| Match{"Payload Hash Matches?"}
    Match -->|Yes| Replay["Return Cached Response"]
    Match -->|No| Err["422 Key Reused With Different Body"]
    Check -->|Yes: IN_PROGRESS| Busy
```

*Legend: `Lock` and `Exec` either share a single ACID database transaction (for local DBs) or use a short-lived lease (`IN_PROGRESS` with TTL) before calling downstream services.*

### Handling Downstream Side Effects (Payment Gateways, Emails)
If `Exec` must call an external non-transactional API (e.g., Stripe):
1. Record `IN_PROGRESS` in your DB with a lease expiry.
2. Pass your `Idempotency-Key` downstream if the provider supports it.
3. On response, update the DB record to `COMPLETED` with the serialized response.
4. If your worker crashes *after* calling Stripe but *before* saving `COMPLETED`, the lease expires; the next retry re-calls Stripe with the same `Idempotency-Key`, and Stripe returns its cached response.

---

## 4. Worked Math / Estimation / Simulation

### A. Idempotency Store Sizing (1x -> 10x -> 100x)
**Assumptions:**
- Baseline (`1x`): `10,000 req/s` mutating endpoints.
- Retention TTL: `24 hours` (`86,400 s`).
- Record size: `256 bytes` (UUIDv7 key 16B + payload SHA-256 32B + status/timestamps 32B + serialized response summary + index overhead).

| Load Tier | Mutating RPS | Keys Retained (24h) | Raw Store Size | With 2x Index & Replication Overhead |
| :--- | :--- | :--- | :--- | :--- |
| **1x (Baseline)** | `10,000` | `864,000,000` (`864M`) | `205.99 GiB` | `~412 GiB` |
| **10x (Spike)** | `100,000` | `8,640,000,000` (`8.64B`) | `2,059.94 GiB` (`~2.0 TiB`) | `~4.1 TiB` |
| **100x (Flash Crowd)** | `1,000,000` | `86,400,000,000` (`86.4B`) | `20,599.37 GiB` (`~20.1 TiB`) | `~40.2 TiB` |

**Takeaway:** Keeping 24h of idempotency keys in pure RAM (Redis) works at `1x` (~412 GiB across a cluster), becomes expensive at `10x` (~4.1 TiB), and is **economically unviable** at `100x` (~40.2 TiB). At `10x–100x`, hot keys (last 5–15 minutes, where 99% of retries occur) live in Redis/Valkey, while older keys spill to SSD-backed KV (RocksDB/DynamoDB) or partitioned SQL tables, or use shorter TTLs for non-financial endpoints.

### B. Retry Storm Amplification (Simulation, Illustrative)
Suppose downstream experiences `50%` error rate (`p = 0.5`) under overload, and clients perform up to `3` retries per hop:
- **Single hop:** $\sum_{i=0}^{3} 0.5^i = 1 + 0.5 + 0.25 + 0.125 = \mathbf{1.875\times}$ traffic amplification.
- **3-hop microservice chain** (each hop naively retries `3` times on `50%` failure): $(1 + 3 \times 0.5)^3 = 2.5^3 = \mathbf{15.625\times}$ amplification!

An idempotency layer **prevents duplicate side effects**, but **does not prevent retry amplification** unless paired with [retry budgets, exponential backoff + jitter](../07-reliability-and-unexpected-traffic/14-retries-backoff-jitter-and-retry-budgets.md) and [request coalescing](../07-reliability-and-unexpected-traffic/03-request-coalescing-and-single-flight.md).

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)

- **1x (`10k RPS`):** A single sharded Redis/Valkey cluster or partitioned PostgreSQL 18 table (`uuidv7()` keys are time-ordered, giving sequential B-tree inserts and cheap time-range `DROP PARTITION` cleanup) handles lookups in `< 2 ms`.
- **10x (`100k RPS`):**
  - **What saturates first:** Write IOPS on the idempotency store and lock contention if hot keys collide.
  - **Adaptation:** Shard the idempotency store by `hash(tenant_id, idempotency_key)`. Separate the fast-path cache (5-minute TTL in Redis) from the 24h audit store.
- **100x (`1M RPS`):**
  - **What saturates first:** Network bandwidth to a centralized idempotency cluster and tail latency on synchronous cross-AZ writes (`~2 ms` RTT).
  - **Adaptation:** Edge/API-gateway-level deduplication using consistent hashing to route the same `Idempotency-Key` to the same stateful shard, combined with **adaptive load shedding**—if the idempotency store itself saturates, shed non-critical writes early rather than executing un-deduplicated mutations.

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Retry Storm (10x–100x)** | DB CPU hits 100% checking duplicate keys; legitimate new requests time out | Clients retry immediately without backoff/jitter across multiple hops | Enforce exponential backoff + full jitter, **retry budgets** (max 10% extra traffic), and retry only at the outermost edge |
| **Stuck `IN_PROGRESS` Lock** | Client receives `409 Conflict` forever after a worker crashes mid-request | Worker died before updating state to `COMPLETED` or deleting the key | Attach a fencing token + short lease TTL (`10–30 s`) to `IN_PROGRESS` records so crashed workers' locks expire |
| **Clock Skew / Early TTL Expiry** | Duplicate charge occurs when a delayed retry arrives after key eviction | TTL was shorter than client retry window + queue delay (e.g., 1h TTL vs 4h webhook retry) | Set TTL $\ge$ max retry window + safety margin; for payments, persist transaction IDs permanently via `UNIQUE` constraint |
| **Thundering Herd on Hot Key** | 1,000 concurrent requests with the same key hammer the DB | Double-clicks or bot/client bug sending parallel identical requests | Use single-flight / in-memory request coalescing at the gateway before hitting the DB |
| **Idempotency Store Outage** | All mutating APIs return `500` or `503` | Hard dependency on centralized Redis/DB for every `POST` | Fail closed for financial/irreversible ops; optionally fail open only for naturally idempotent or low-risk ops |

---

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **DB `UNIQUE` Constraint (Business Key)** | Zero extra infrastructure; atomic with mutation | Requires natural unique key (e.g., `order_id`); hard to return original response body | Internal state machines, order creation, ledger entries |
| **Dedicated Idempotency Table (ACID)** | Atomic commit; stores exact cached response; works for any API | Doubles write IOPS on the primary DB; table bloat without partitioning | Payments, checkout, moderate RPS (`< 50k RPS`) |
| **Redis/Valkey + DB Hybrid** | Sub-millisecond duplicate rejection; shields primary DB during retry storms | Two systems to coordinate; risk of split-brain if Redis evicts early | High-scale APIs (`10x–100x`), read-heavy retry storms |
| **Kafka Transactions / Consumer Offset** | Built-in `enable.idempotence=true` for producer-to-broker | Only covers Kafka-to-Kafka; external DB/API sinks still need idempotency | Stream processing pipelines |

---

## 8. When to Use (and When NOT to Use)

**Use Idempotency Keys when:**
- Operations mutate state non-idempotently (`POST /payments`, `POST /transfers`, `POST /orders`).
- Clients or webhooks use **at-least-once** delivery and will retry on timeouts or `5xx`.

**Do NOT over-engineer with idempotency stores when:**
- The operation is read-only (`GET`) or **naturally idempotent** (`PUT /profile` with full state or `DELETE /item/123`).
- Occasional duplicates are acceptable and cheaper than storage overhead (e.g., best-effort analytics clicks, telemetry heartbeats).

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why is "exactly-once delivery" considered a myth in distributed systems?</summary>

- **Concise Answer:** Because over an asynchronous, unreliable network, a sender cannot distinguish between "the receiver crashed before processing" and "the receiver processed the request, but the `ACK` was lost."
- **Go Deeper:** This is the Two Generals Problem. Even with TCP, the application can crash after writing to disk and before flushing the HTTP response. Therefore, systems use **at-least-once delivery** paired with **idempotent receivers** to achieve *effectively-once processing*.
- **Common Trap:** Claiming Kafka's `exactly-once` mode solves end-to-end exactly-once for external REST APIs or databases without an idempotent sink.
</details>

<details>
<summary>2. [Intermediate] How do you handle two identical requests with the same Idempotency-Key arriving at the exact same millisecond?</summary>

- **Concise Answer:** Use an atomic `INSERT ... ON CONFLICT DO NOTHING` (or Redis `SET NX`) to mark the key as `IN_PROGRESS` with a short lease TTL.
- **Go Deeper:** The winner executes the request; the concurrent duplicate sees `IN_PROGRESS` and either receives `409 Conflict` with `Retry-After` or waits briefly via single-flight coalescing until the first completes and then receives the cached response.
- **Common Trap:** Doing a `SELECT` followed by an `INSERT` without a unique constraint/transaction—this creates a TOCTOU (time-of-check to time-of-use) race condition.
</details>

<details>
<summary>3. [Intermediate] What happens if a client retries with the same Idempotency-Key but a different request body (e.g., $100 instead of $50)?</summary>

- **Concise Answer:** Reject the request with `422 Unprocessable Entity` or `409 Conflict`.
- **Go Deeper:** Store a cryptographic hash (e.g., SHA-256) of the canonicalized request method, path, and body alongside the idempotency key. Comparing hashes prevents silent data corruption from client bugs.
- **Common Trap:** Blindly returning the cached `$50` response for a `$100` request, misleading the client into thinking `$100` was charged.
</details>

<details>
<summary>4. [Advanced] Your payment service crashes *after* calling Stripe's API but *before* committing the `COMPLETED` state to your Postgres DB. How do you recover?</summary>

- **Concise Answer:** Pass your internal `Idempotency-Key` to Stripe as well, and use a short lease TTL on your `IN_PROGRESS` record.
- **Go Deeper:** When the lease expires, the client's retry acquires the lock again and calls Stripe with the same `Idempotency-Key`. Stripe recognizes the key, does not charge again, and returns the original charge object, which your service then commits as `COMPLETED`.
- **Common Trap:** Generating a *new* random UUID on your backend before calling Stripe—each retry would then create a new charge at Stripe.
</details>

<details>
<summary>5. [Curveball] During a 100x flash sale, your idempotency Redis cluster hits 100% memory and starts evicting keys early. What happens?</summary>

- **Concise Answer:** Evicting keys early breaks deduplication and can cause **double charges** if retries arrive after eviction.
- **Go Deeper:** Never use `allkeys-lru` eviction on an idempotency store; use `noeviction` so memory pressure surfaces as explicit errors, or back it with a persistent DB `UNIQUE` constraint on the business transaction ID (e.g., `order_id` + `attempt_seq`). Pair with load shedding at the edge to protect the store.
- **Common Trap:** Treating an idempotency store like a best-effort read cache where LRU eviction is harmless.
</details>

---

## 10. Further Reading
- [Google SRE Book — Addressing Cascading Failures](https://sre.google/sre-book/addressing-cascading-failures/)
- [Stripe Engineering — Designing Robust and Predictable APIs with Idempotency](https://stripe.com/blog/idempotency)
- [06-project-patterns: Consistency & Concurrency](../../06-project-patterns/consistency-and-concurrency/README.md)
- [Retries, Backoff, Jitter, and Retry Budgets](../07-reliability-and-unexpected-traffic/14-retries-backoff-jitter-and-retry-budgets.md)

---

**Navigation:** [Prev: Saga Pattern & Compensating Actions](./08-saga-pattern-and-compensating-actions.md) | [Module Index](./README.md) | [Next: Outbox & CDC Patterns](./10-outbox-and-cdc-patterns.md)
