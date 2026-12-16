# Stripe: Payment Processing, Idempotency & Double-Entry Ledgers (Real-World Case Study)

> A mission-critical financial infrastructure platform executing ACID double-entry ledgers, strict idempotency under network retries, and reliable orchestration across flaky external card networks and banks.

| Metadata | Value |
| :--- | :--- |
| **Type** | Real-World Case Study |
| **Level** | Advanced |
| **Prerequisites** | [Idempotency & Outbox Pattern](../../06-project-patterns/README.md), [ACID Transactions & Sharding](../04-distributed-systems-theory/README.md), [Rate Limiting & Circuit Breakers](../02-data-storage/README.md) |
| **Time to Read** | 35–45 minutes |
| **Status** | Complete |

---

## Table of Contents
1. [Requirements & Clarifying Questions](#1-requirements--clarifying-questions)
2. [Capacity Estimation (Worked Math)](#2-capacity-estimation-worked-math)
3. [API Design](#3-api-design)
4. [Data Model & Storage Choices](#4-data-model--storage-choices)
5. [High-Level Architecture & Request Flows](#5-high-level-architecture--request-flows)
6. [Deep Dives (Hardest Parts)](#6-deep-dives-hardest-parts)
7. [The Scaling Path (1x -> 10x -> 100x -> Multi-Region)](#7-the-scaling-path-1x---10x---100x---multi-region)
8. [Bottlenecks & Hot Spots](#8-bottlenecks--hot-spots)
9. [Handling Unexpected Traffic (Spikes, Storms & Degradation)](#9-handling-unexpected-traffic-spikes-storms--degradation)
10. [Failure Scenarios Table](#10-failure-scenarios-table)
11. [Consistency & Correctness Choices](#11-consistency--correctness-choices)
12. [Security & Abuse Prevention](#12-security--abuse-prevention)
13. [Observability & SLOs](#13-observability--slos)
14. [Cost & Efficiency](#14-cost--efficiency)
15. [Trade-Offs & Alternatives](#15-trade-offs--alternatives)
16. [Curveball Follow-Up Questions](#16-curveball-follow-up-questions)
17. [Strong vs Weak Interview Answer](#17-strong-vs-weak-interview-answer)
18. [DOCUMENTED / INFERRED / OUR DESIGN](#18-documented--inferred--our-design)
19. [Sources & Further Reading](#19-sources--further-reading)

---

## 1. Requirements & Clarifying Questions

### Functional Requirements
- **Payment Intents & Charges:** Authorize, capture, refund, and void card/wallet/bank payments across global currencies (zero-decimal JPY vs. 2-decimal USD).
- **Double-Entry Immutable Ledger:** Every cent moved must be recorded as balanced debits and credits (`sum(debits) == sum(credits)`), never updated or deleted in place.
- **Idempotency:** Retrying a timed-out `POST /v1/payment_intents` with the same `Idempotency-Key` must return the exact original result without double-charging the customer.
- **Webhooks & Reconciliation:** Reliably deliver `payment_intent.succeeded` webhooks to merchants and run automated daily settlement reconciliation against bank/card-network files.

### Non-Functional Requirements
- **Correctness Over Everything:** Zero double-charges, zero lost money, 100% auditable ledger invariant (`debits == credits`).
- **Availability:** 99.999% (five nines) for payment acceptance—even when a downstream acquiring bank or card network degrades.
- **Latency:** Internal API overhead < 50 ms (total end-to-end p95 ~500–1,500 ms dominated by external card networks).
- **Compliance:** PCI-DSS Level 1 isolation (raw PAN/CVV never touch core business databases).

---

## 2. Capacity Estimation (Worked Math)

> **Note:** The numbers below are **illustrative** sizing estimates, not official Stripe internal metrics.

### Assumptions (Illustrative)
- **Average Payment Throughput:** 10,000 TPS (transactions per second).
- **Daily Peak (5x):** 50,000 TPS.
- **Flash Sale / Black Friday Spike (10x):** 100,000 TPS; **100x Extreme Storm:** 1,000,000 TPS (requires edge shedding of non-critical APIs + retry-storm dampening).
- **Ledger Entries per Payment:** ~4 double-entry rows (Customer Receivable, Merchant Payable, Platform Fee, Reserve/Tax) $\times$ 500 bytes/row.

### Throughput & Storage Math
- **Daily Transactions (at 10,000 TPS avg):**
  $$10{,}000 \text{ TPS} \times 86{,}400 \text{ s} = 864{,}000{,}000 \text{ tx/day}$$
- **Daily Ledger Rows:**
  $$864{,}000{,}000 \times 4 = 3{,}456{,}000{,}000 \text{ rows/day}$$
- **Daily Ledger Storage:**
  $$3.456 \times 10^9 \times 500 \text{ bytes} = 1.73 \text{ TB/day} \quad (\sim 631 \text{ TB/year})$$
- **Notice:** Unlike video/audio, payment data volume is **modest (1.73 TB/day)**, so you can afford **synchronous ACID SQL databases** with strong consistency, rather than eventual-consistency NoSQL!

---

## 3. API Design

### Create & Confirm Payment Intent
```http
POST /v1/payment_intents
Authorization: Bearer sk_live_...
Idempotency-Key: idem_0193a8f2_checkout_991
Content-Type: application/json

{
  "amount": 4999,
  "currency": "usd",
  "payment_method": "pm_tok_visa_4242",
  "merchant_id": "acct_123"
}
```
- **Integer Minor Units:** `amount` is always an integer in smallest currency unit (`4999` cents = `$49.99`)—never floating-point!
- **Response (`200 OK` or `402 Payment Required`):**
  ```json
  {
    "id": "pi_3Qx8...",
    "status": "succeeded",
    "amount": 4999,
    "currency": "usd"
  }
  ```

---

## 4. Data Model & Storage Choices

| Table / Store | Key Columns | Engine | Why |
| :--- | :--- | :--- | :--- |
| **Card Vault (PCI CDE)** | `token_id -> encrypted_pan, exp, fingerprint` | Isolated HSM-backed Vault DB | Isolates PCI-DSS scope from the rest of the company. |
| **Idempotency Keys** | `(merchant_id, idempotency_key) -> request_hash, recovery_point, response_blob, locked_at` | Sharded ACID SQL (PostgreSQL / Spanner / Vitess) | Atomic `INSERT ... ON CONFLICT` prevents concurrent duplicate charges. |
| **Payment Intents & Outbox** | `payment_id, merchant_id, amount, status, psp_ref` + `outbox_events` | Sharded PostgreSQL / Spanner (sharded by `merchant_id` or `payment_id`) | ACID state machine + Transactional Outbox for reliable webhooks. |
| **Double-Entry Ledger** | `entry_id, tx_id, account_id, direction (DEBIT/CREDIT), amount, currency, created_at` | Append-only sharded SQL / Spanner | Enforces `SUM(DEBIT) == SUM(CREDIT)` per `tx_id` inside a single DB transaction. |

---

## 5. High-Level Architecture & Request Flows

```mermaid
flowchart LR
    M[Merchant Server] -->|1. POST + Idempotency-Key| EDGE[API Gateway & Auth]
    EDGE --> PAY[Payment Orchestrator]
    PAY <-->|2. Atomic Lock & Recovery Point| IDEM[(Idempotency & Payment DB)]
    PAY -->|3. Detokenize in PCI Zone| VAULT[PCI Card Vault]
    VAULT -->|4. Auth Request| PSP[Acquiring Bank / Card Network]
    PAY -->|5. Balanced Double-Entry| LEDGER[(Immutable Ledger DB)]
    PAY -->|6. Outbox Event| KAFKA[Kafka]
    KAFKA --> WH[Webhook Dispatcher]
    KAFKA --> RECON[Daily Bank Reconciliation]
```

**Legend:**
- **PCI Vault Isolation:** Only the Vault touches raw card numbers; the Payment Orchestrator passes opaque `pm_tok_...` tokens.
- **Recovery Points:** Before calling an external bank (`PSP`), the Orchestrator checkpoints its state in the DB so a crash mid-flight can resume safely without double-charging.
- **Transactional Outbox:** Webhook events are written in the *same* DB transaction as the payment state update, then tailed to Kafka.

---

## 6. Deep Dives (Hardest Parts)

### 6.1 Atomic Idempotency with "Recovery Points"
Calling an external bank takes 500–1,500 ms. You **cannot** hold a database row lock open for 1,500 ms while waiting on a third-party bank, or you will exhaust DB connections in seconds!
- **Stripe-Style State Machine:**
  1. **Start Tx:** `INSERT INTO idempotency_keys (key, state='STARTED', locked_at=now())`. If row already exists and `locked_at` is recent -> return `409 Conflict` (concurrent retry in flight). If `state='COMPLETED'` -> return cached `response_blob` immediately!
  2. **Validate Request Hash:** If `hash(body) != stored_request_hash`, return `422 Unprocessable Entity` (client reused an idempotency key with a different amount!).
  3. **Release DB Lock & Call External PSP:** Transition `recovery_point = 'PSP_CALLING'`, commit the DB tx, and call the external acquiring bank over HTTPS.
  4. **Record Result & Ledger:** On bank response, open a new ACID tx: write balanced **Double-Entry Ledger** rows, update `payment_intent.status = 'succeeded'`, write `outbox` webhook event, and set `idempotency_key.state = 'COMPLETED'`.

### 6.2 Double-Entry Immutable Ledger & Hot-Account Contention
- **Invariant:** Every financial event creates a balanced `ledger_transaction` where $\sum \text{debits} = \sum \text{credits}$. Corrections (refunds, chargebacks) **never** `UPDATE` old rows; they append reversing entries.
- **Hot-Account Contention Problem:** If a mega-merchant (e.g., Amazon or Uber) processes 5,000 TPS, updating a single `merchant_balance` row (`UPDATE accounts SET balance = balance + 4999 WHERE id = 'acct_uber'`) serializes all 5,000 TPS behind **1 row lock**!
- **Solution (Account Sharding / Batched Materialization):**
  - Append immutable rows to `ledger_entries` (zero row-lock contention—pure `INSERT`s!).
  - Shard hot internal/merchant balance buckets into $N$ sub-accounts (e.g., `acct_uber_00..31`) or materialize balances asynchronously in micro-batches (every 100–500 ms) from the append-only ledger stream.

### 6.3 External PSP Flakiness & Adaptive Routing
- Card networks and acquiring banks routinely suffer 500s or latency spikes.
- **Circuit Breakers & Smart Retries:** If Acquirer A's error rate > 5% or p95 > 3s, trip a circuit breaker and **dynamically route** new authorizations to backup Acquirer B.
- **Load Shedding Non-Critical Traffic:** During a bank brownout, shed `GET /v1/invoices` or analytics exports so checkout `POST /v1/payment_intents` keeps all available worker threads.

---

## 7. The Scaling Path (1x -> 10x -> 100x -> Multi-Region)

| Scale | Architecture Evolution |
| :--- | :--- |
| **1x (10K TPS, 1.73 TB/day)** | Sharded PostgreSQL/Spanner for Payments & Ledger; Transactional Outbox -> Kafka -> Webhooks; Redis rate limiters. |
| **10x (100K TPS, 17.3 TB/day)** | Shard Ledger across 64–256 DB shards by `tx_id` / `account_shard`; decouple balance reads into materialized CQRS views; pre-warmed PSP connection pools. |
| **100x (1M TPS)** | Cell-based isolation (partition merchants into independent cells so 1 mega-merchant flash sale cannot affect other cells); shed dashboard/reporting queries; queue non-real-time payouts/subscriptions. |
| **Multi-Region** | **Spanner / CockroachDB** (or home-region per merchant) for synchronous cross-AZ / regional quorum; stateless API edges globally terminate TLS close to buyers to shave 100+ ms off TCP/TLS handshakes. |

---

## 8. Bottlenecks & Hot Spots

1. **Mega-Merchant Flash Sale (e.g., Taylor Swift Tickets / Sneaker Drop):** 100,000 buyers hit checkout for **1 merchant (`acct_tickets`)** in 10 seconds.
   - *Mitigation:* Append-only `ledger_entries` + sharded balance buckets (`acct_tickets_0..63`) eliminate single-row balance lock contention; per-merchant rate limits + priority queues protect other merchants.
2. **Webhook Retry Storm:** A merchant's server goes down during a flash sale -> 50,000 webhooks fail -> if retried naively every 10s, they DDoS both the webhook dispatcher and the merchant!
   - *Mitigation:* Exponential backoff with full jitter (`1m, 5m, 30m, 2h...`), per-merchant circuit breaker (pause webhook delivery after 100 consecutive failures and alert merchant), and separate webhook worker pools per priority.
3. **Database Connection Exhaustion During Slow Bank Responses:**
   - *Mitigation:* Never hold DB connections open during external HTTP calls to banks; use strict timeouts (e.g., 5–10s) and connection poolers (PgBouncer / Vitess).

---

## 9. Handling Unexpected Traffic (Spikes, Storms & Degradation)

- **10x Spike (Black Friday / Flash Sale):**
  - Pre-scale Payment Orchestrator pods and bank-acquirer connection pools.
  - Prioritize **Synchronous Checkout (`POST /payment_intents`)** over asynchronous batch jobs (subscriptions, payouts, invoicing, radar model retraining).
- **100x Spike (Retry Storm from Misconfigured Client):**
  - **Idempotency Shield:** Misconfigured mobile clients retrying in a tight `while(true)` loop hit the Idempotency layer and get fast cached responses or `429 Too Many Requests` with `Retry-After` + jitter, never reaching the card network.
  - **Degradation Ladder:**
    1. Defer webhook deliveries and analytics/reporting pipelines.
    2. Pause recurring subscription billing runs (shift off-peak).
    3. Shed heavy ML fraud-scoring features and fall back to fast deterministic rule-based fraud checks.
    4. Enforce per-merchant concurrency caps (`max_in_flight_psp_calls`) so one broken merchant doesn't starve the platform.

---

## 10. Failure Scenarios Table

| Failure | Blast Radius | Detection | Automated Mitigation |
| :--- | :--- | :--- | :--- |
| **Timeout Calling External Bank (Unknown Outcome)** | 1 payment in `processing` state | PSP HTTP timeout (10s) | Never guess! Mark `unknown`, query bank's `GET /tx_status` or wait for settlement file reconciliation before refunding/retrying. |
| **Payment Orchestrator Crashes Mid-Flight** | In-flight requests on that pod | Client retry with same `Idempotency-Key` | New pod reads `recovery_point` from DB, resumes safely without double-charging. |
| **Acquiring Bank A Outage** | Auth rate drops (<80%) | Real-time auth-success SLO alarm | Circuit breaker shifts traffic to backup Acquiring Bank B automatically. |
| **Ledger Imbalance Detected** | Critical correctness alert | Continuous invariant checker (`SUM(D) != SUM(C)`) | Halt automated payouts for affected `tx_id`, page on-call immediately, reconcile via immutable audit trail. |

---

## 11. Consistency & Correctness Choices

- **Strong Consistency (ACID) for Money Movement:** Eventual consistency is unacceptable for balances and double-entry ledgers. Every `ledger_transaction` commits atomically.
- **3-Way Reconciliation:** Because external banks are outside your ACID boundary, run automated daily/hourly **3-way reconciliation** comparing:
  1. Internal `payment_intents`
  2. Internal `ledger_entries`
  3. External Bank Settlement Files (SFTP/API)
  Discrepancies (e.g., bank settled a charge that timed out locally) are automatically flagged or resolved via compensating ledger entries.

---

## 12. Security & Abuse Prevention

- **PCI-DSS Tokenization:** Raw PANs are encrypted and stored solely inside the isolated Card Vault (CDE); core services only ever see `pm_tok_...`.
- **HMAC-Signed Webhooks:** Every outbound webhook carries `Stripe-Signature: t=...,v1=hmac_sha256(...)` so merchants verify authenticity and prevent replay attacks.
- **Card Testing / BIN Attacks:** Bots testing stolen credit cards with $1 charges are blocked via velocity rate limits (per IP, card fingerprint, merchant) and real-time ML fraud scoring (Radar-style).

---

## 13. Observability & SLOs

- **SLIs / SLOs:**
  - Payment API Availability: 99.999%.
  - Internal Orchestration Latency: p99 < 100 ms (excluding external bank RTT).
  - Ledger Invariant: 0 unbalanced transactions (100% `debits == credits`).
  - Webhook Delivery: p95 < 5 seconds when merchant endpoint is healthy.
- **Key Metrics:** Authorization approval rate per acquirer/card-brand, idempotency cache-hit rate, outbox lag, and dead-letter webhook queue depth.

---

## 14. Cost & Efficiency

- **Network Tokenization & Local Acquiring:** Routing European cards through European local acquirers instead of cross-border US acquirers cuts interchange/cross-border fees and boosts auth approval rates by 1–3%.
- **Ledger Archival:** Partition `ledger_entries` by month; keep recent 90 days on fast NVMe SSDs and archive older immutable partitions to cheaper cold storage/S3 Parquet for compliance audits.

---

## 15. Trade-Offs & Alternatives

| Decision | Chosen | Alternative | Trade-Off |
| :--- | :--- | :--- | :--- |
| **Ledger Model** | Immutable Double-Entry Append-Only | Mutable `balance` column `UPDATE` | Append-only uses more storage (1.73 TB/day) but provides complete auditability and eliminates hot-account row locks. |
| **Idempotency Locking** | Release DB lock before PSP HTTP call (Recovery Points) | Hold DB transaction open during PSP call | Slightly more complex state machine, but prevents 1.5s bank calls from exhausting DB connection pools under spikes. |
| **Webhook Delivery** | Transactional Outbox + Kafka | Fire-and-forget async HTTP call | Guarantees at-least-once webhook delivery even if the API pod crashes right after committing the payment. |

---

## 16. Curveball Follow-Up Questions

<details>
<summary>1. A client calls POST /payment_intents, the bank approves the charge, and your server crashes BEFORE writing to your DB. What happens?</summary>

- **Answer:** Because we recorded a `recovery_point = 'PSP_CALLING'` with a deterministic `psp_idempotency_key` *before* calling the bank, when the client retries (or a background sweeper cleans up stale `STARTED` keys), the server queries the bank using that `psp_idempotency_key` (or `GET /tx_status`), discovers the bank already approved it, and writes the Ledger + `COMPLETED` state without charging the card a second time!

</details>

<details>
<summary>2. Why can't you just use `amount` as a `float` or `double` in JSON and SQL?</summary>

- **Answer:** IEEE-754 binary floating-point cannot represent base-10 fractions like `0.1` or `0.01` exactly (`0.1 + 0.2 = 0.30000000000000004`), causing rounding drift across millions of transactions. Always use **integer minor units** (`4999` for `$49.99 USD`, `500` for `¥500 JPY`) + explicit ISO-4217 currency code.

</details>

<details>
<summary>3. How do you handle a merchant that receives 5,000 payments/sec without locking their balance row?</summary>

- **Answer:** Never `UPDATE` a single `balance` row synchronously on the hot write path. Write pure `INSERT`s to `ledger_entries` (using sharded sub-accounts `acct_X_0..N` if needed) and compute/materialize the merchant's spendable balance asynchronously or via short-window micro-batching.

</details>

<details>
<summary>4. A client retries a request with the same Idempotency-Key, but this time `amount` is $100 instead of $50. What should happen?</summary>

- **Answer:** Store a **SHA-256 hash of the request parameters** alongside the `idempotency_key`. On mismatch, immediately reject with `400/422` (`Idempotency key reused with different parameters`)—never silently return the $50 response for a $100 request!

</details>

<details>
<summary>5. Why are webhooks "at-least-once" instead of "exactly-once", and how should merchants handle them?</summary>

- **Answer:** Network partitions mean the merchant might process a webhook and crash before returning `200 OK`, causing Stripe to retry. Therefore, webhooks are **at-least-once**; merchants must make their webhook handlers **idempotent** by deduplicating on the webhook `event.id`!

</details>

<details>
<summary>6. How do you prevent a merchant from withdrawing money twice in a race condition (`POST /payouts`)?</summary>

- **Answer:** Payouts debit the merchant's `available_balance` inside a serializable/pessimistic DB transaction (`SELECT ... FOR UPDATE` on the merchant's payout-lock row) *plus* an `Idempotency-Key`, ensuring two concurrent payout requests cannot both pass the `balance >= amount` check.

</details>

---

## 17. Strong vs Weak Interview Answer

| Dimension | Weak Answer | Strong Answer |
| :--- | :--- | :--- |
| **Correctness** | "Use a `balance` float column and `UPDATE accounts`." | Designs an **immutable double-entry ledger** with integer minor units, `SUM(debits) == SUM(credits)`, and 3-way bank reconciliation. |
| **Idempotency** | "Put the key in Redis." | Explains ACID idempotency keys with **request-hash validation**, **recovery points** (never holding DB locks during 1.5s bank HTTP calls), and Transactional Outbox. |
| **Spikes** | "Increase DB size." | Solves hot-merchant lock contention via append-only ledger + sharded sub-accounts, isolates PCI Vault, and sheds non-checkout traffic during bank brownouts. |

---

## 18. DOCUMENTED / INFERRED / OUR DESIGN

### DOCUMENTED (Verified Public Sources)
- **Stripe Idempotency & Recovery Points:** Brandur Leach, *"Designing robust and predictable APIs with idempotency"* (Stripe Engineering Blog, 2017) — https://stripe.com/blog/idempotency — documents ACID idempotency keys, atomic state transitions, and recovery points so DB transactions are not held open across external network calls.
- **Stripe Ledger & Payments Infrastructure:** Stripe Engineering Blog (*"Scaling Stripe's ledger"* / *"Online migrations at scale"*) — documents immutable double-entry accounting, sharded relational databases, and strict PCI vault isolation.

### INFERRED (Engineering Deductions)
- Hot-merchant balance contention during flash sales is mitigated by append-only ledger inserts and sharded balance buckets / micro-batched materialization.
- Per-acquirer circuit breakers and prioritized load shedding (protecting synchronous checkout over async billing/reporting) maintain 99.999% payment availability.

### OUR DESIGN (First-Principles Design in This Note)
- The illustrative capacity math (10K–100K TPS, 3.456B ledger rows/day, 1.73 TB/day) and the 4-step degradation ladder are **our first-principles design**.

---

## 19. Sources & Further Reading
- [Designing robust and predictable APIs with idempotency (Stripe Blog, 2017)](https://stripe.com/blog/idempotency)
- [Designing Data-Intensive Applications — Ch. 7 & 11 (Kleppmann)](https://dataintensive.net/)
- [Google SRE Book — Handling Overload](https://sre.google/sre-book/handling-overload/)

---

**Navigation:** [Prev: Slack & Discord Real-Time Channels](./24-slack-and-discord-real-time-channels.md) | [Module Index](./README.md) | [Next: Ticketmaster, BookMyShow & IRCTC Waiting Rooms](./26-ticketmaster-bookmyshow-irctc-waiting-rooms.md)
