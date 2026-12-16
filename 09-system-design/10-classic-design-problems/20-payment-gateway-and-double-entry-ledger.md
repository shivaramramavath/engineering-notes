# Payment Gateway & Double-Entry Ledger (Classic System Design Problem)

> Mission-critical financial system guaranteeing **zero lost or duplicated money**, strict **double-entry bookkeeping** (`SUM(debits) == SUM(credits)`), idempotent PSP orchestration, and automated T+1 reconciliation.

| Metadata | Value |
| :--- | :--- |
| **Type** | Classic Design Problem |
| **Level** | Advanced |
| **Prerequisites** | [Data Storage](../02-data-storage/README.md), [Distributed Systems Theory](../04-distributed-systems-theory/README.md), [Idempotency & Patterns](../../06-project-patterns/README.md) |
| **Time to Read** | 30–35 minutes |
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
18. [Further Reading](#18-further-reading)

---

## 1. Requirements & Clarifying Questions

### Functional Requirements
1. **Pay-In & Payouts:** Accept payments via external PSPs (Stripe, Adyen, local rails) and settle payouts to merchants/sellers.
2. **Double-Entry Immutable Ledger:** Record every financial movement as balanced debit/credit entries—never `UPDATE` or `DELETE` posted balances.
3. **Idempotency & State Machine:** Guarantee at-most-once charge per `payment_intent_id` despite client/network retries.
4. **Reconciliation:** Daily automated matching of internal ledger vs external PSP settlement reports to catch silent discrepancies.

### Non-Functional Requirements
- **Correctness:** Strict serializability for ledger postings; zero floating-point math (integer minor units / cents + currency code).
- **Availability:** `99.99%` for payment intake (with multi-PSP failover).
- **Latency:** Payment API `< 800 ms` p95 (dominated by external PSP RTT); Ledger posting `< 30 ms` p99.
- **Auditability:** 7–10 year immutable retention for PCI/SOX compliance.

### Clarifying Questions to Ask
- Multi-currency & FX? *(Yes—store `amount_minor_units`, `currency`, and FX rate snapshot at posting time; never mix currencies in one ledger entry pair.)*
- Single-PSP or multi-PSP routing? *(Multi-PSP for failover and cost optimization.)*

---

## 2. Capacity Estimation (Worked Math)

**Assumptions (Illustrative):**
- `10M` transactions/day (`$500M` daily volume).
- Peak factor = `5x` (10x/100x during major sales/events).
- Each payment generates `4` double-entry ledger rows on average (Buyer, Merchant, Platform Fee, Tax).
- Ledger row = `256 B`.

| Metric | Formula | Result |
| :--- | :--- | :--- |
| **Payment TPS (Avg / Peak 5x)** | `10M / 86,400` (`* 5`) | `115.7 TPS avg` / `578.7 TPS peak` |
| **Payment TPS (10x / 100x)** | `115.7 * 10` / `* 100` | `1,157.4 TPS` / `11,574.1 TPS` |
| **Ledger Rows / Day** | `10M * 4` | `40,000,000 rows/day` |
| **Ledger Storage / Day** | `40M * 256 B` | `10.24 GB/day` (`~3.74 TB/year`) |

---

## 3. API Design

```http
POST /v1/payments
Idempotency-Key: <uuid>
{ "order_id": "ord_551", "amount_cents": 10000, "currency": "USD", "payment_method_token": "pm_tok_9" }
-> 200 OK { "payment_id": "pay_882", "status": "SUCCEEDED", "psp_ref": "ch_3Qx..." }

GET /v1/accounts/{account_id}/balance
-> 200 OK { "account_id": "acct_m1", "currency": "USD", "available_cents": 450200, "pending_cents": 12000 }
```

---

## 4. Data Model & Storage Choices

| Table | Engine | Schema / Constraints | Purpose |
| :--- | :--- | :--- | :--- |
| **`payment_intents`** | Sharded PostgreSQL (or CockroachDB/Spanner) | `payment_id PK`, `idempotency_key UNIQUE`, `status`, `psp_name`, `amount_cents`, `currency` | Payment state machine (`CREATED -> PENDING_PSP -> SUCCEEDED / FAILED`). |
| **`ledger_transactions`** | PostgreSQL (append-only) | `tx_id PK`, `idempotency_key UNIQUE`, `created_at` | Groups balanced legs of one atomic financial event. |
| **`ledger_entries`** | PostgreSQL (append-only, partitioned by month) | `entry_id PK`, `tx_id FK`, `account_id`, `direction` (`DEBIT`/`CREDIT`), `amount_cents > 0`, `currency` | Immutable double-entry lines; DB trigger/check enforces `SUM(debits) == SUM(credits)` per `tx_id`. |
| **`account_balances`** | PostgreSQL | `account_id PK`, `currency`, `balance_cents`, `version` | Materialized balance updated atomically in the same TX as `ledger_entries`. |

---

## 5. High-Level Architecture & Request Flows

```mermaid
flowchart LR
    Client["Checkout / Client"] --> GW["API Gateway (PCI Edge)"]
    GW --> PaySvc["Payment Orchestrator"]
    PaySvc --> IdemDB[("Idempotency & Intent DB")]
    PaySvc --> Fraud["Risk / Fraud Check"]
    PaySvc --> Router["Smart PSP Router"]
    Router --> PSP1["PSP A (Stripe)"]
    Router --> PSP2["PSP B (Adyen)"]
    PaySvc --> Ledger["Double-Entry Ledger Service"]
    Ledger --> LedgerDB[("Append-Only Ledger DB")]
    LedgerDB -->|CDC| Kafka["Kafka (Webhooks / Recon)"]
    Recon["T+1 Recon Engine"] --> LedgerDB
    Recon --> PSP1
```
*Legend: Payment Orchestrator manages idempotency and multi-PSP routing; Ledger Service commits balanced debit/credit pairs in an ACID transaction; Recon Engine verifies external settlement files.*

1. **Payment Flow:** Client sends `POST /v1/payments` with `Idempotency-Key`. Payment Orchestrator inserts `payment_intent` (`CREATED`), runs Fraud Check, routes to PSP A (without holding a DB transaction open during the HTTP call!), records `SUCCEEDED`, and calls Ledger Service to post balanced entries (`DEBIT buyer_clearing $100`, `CREDIT merchant $97`, `CREDIT platform_fee $3`).
2. **Reconciliation Flow:** Daily, Recon Engine downloads PSP settlement CSV/API, joins on `psp_ref`, and flags any missing, duplicate, or amount-mismatched transactions for automated or ops resolution.

---

## 6. Deep Dives (Hardest Parts)

### 6.1 Idempotency Without Holding DB Locks Across External PSP Calls
Never wrap an external HTTP call to Stripe (`300–2000 ms`) inside a SQL `BEGIN ... COMMIT` transaction—it exhausts DB connection pools immediately.
- **Two-Phase State Machine:**
  1. `TX 1`: Insert `payment_intent` with `idempotency_key` (`UNIQUE`) and `status = 'PROCESSING'`. If `idempotency_key` already exists: if `SUCCEEDED`/`FAILED`, return cached response; if `PROCESSING`, return `409 In-Progress` (or wait briefly).
  2. `External Call`: Call PSP with the *same* `idempotency_key` in the PSP's `Idempotency-Key` header.
  3. `TX 2`: Update `payment_intent` to `SUCCEEDED` + post `ledger_entries` + emit outbox event atomically.

### 6.2 Hot Account Contention in Double-Entry Ledger
Every transaction credits the single `platform_fee_account` (`578 TPS` peak -> `11,574 TPS` at 100x). Updating one row `WHERE account_id = 'platform_fee'` serializes all payments!
- **Account Sharding (Sub-Accounts):** Split hot system accounts (`platform_fee`, `tax_clearing`, `psp_settlement`) into `N = 64` or `256` sub-accounts (`platform_fee_00`..`platform_fee_63`). Pick `tx_id % N` at write time; sum across the `N` sub-accounts when reading total platform revenue.
- **Append-Only + Async Balance Aggregation:** For ultra-high-throughput accounts, insert into `ledger_entries` without updating `account_balances` synchronously, and roll up balances every `1–5 s` in batches.

### 6.3 Ambiguous PSP Timeouts (Did the Charge Succeed?)
If the network drops after sending `POST /charges` to the PSP, we don't know if the user was charged.
- **Active Polling + Webhook Convergence:** Mark intent `PENDING_RECON`. An async poller queries the PSP's `GET /charges?idempotency_key=...` with exponential backoff while also listening for PSP webhooks. Only transition to `FAILED` (safe to retry with a *new* card/PSP) once the PSP explicitly confirms it never received/processed the charge.

---

## 7. The Scaling Path (1x -> 10x -> 100x -> Multi-Region)

| Scale | Payment Peak TPS | Ledger Rows/s | Architecture Evolution |
| :--- | :--- | :--- | :--- |
| **1x (Baseline)** | `579 TPS` | `2,315/s` | Single Postgres primary (with sync standby), 64 sub-accounts for `platform_fee`. |
| **10x** | `5.8K TPS` | `23.1K/s` | Shard `payment_intents` and `ledger` by `merchant_id` / `tx_id` (Vitess / Citus / CockroachDB); partition `ledger_entries` monthly by `created_at`. |
| **100x** | `58K TPS` | `231K/s` | Dedicated Ledger cells (e.g., TigerBeetle or Spanner-backed sharded ledger); async balance materialization; multi-PSP active-active load balancing. |
| **Multi-Region** | Geo-local Intake | Home-Currency / Region | Route payments to regional PSPs (EU SEPA in EU, US ACH/Cards in US) for latency & data-residency (GDPR/PCI). Global reporting aggregates via CDC to a central analytical warehouse. |

---

## 8. Bottlenecks & Hot Spots
1. **Single `platform_fee` Row Lock:** Solved by 64–256 sub-account sharding.
2. **Huge `ledger_entries` Table (3.7 TB/year):** Index bloat slows inserts. **Mitigation:** Range-partition by month (`ledger_entries_2026_12`), keep only current + previous month on fast NVMe, archive older partitions to S3/Iceberg.
3. **PSP Webhook Floods:** Batch webhook bursts during settlements. **Mitigation:** Ingest webhooks into Kafka immediately (`200 OK`), process asynchronously.

---

## 9. Handling Unexpected Traffic (Spikes, Storms & Degradation)

- **PSP Timeout & Retry Storm:**
  - *Illustrative simulation (`classic_problems_16_22_sim.py`, simulation, illustrative):* At `1,000 TPS` base traffic, if a PSP degrades to `40%` success (`60%` failure) and clients/services do unbounded 3x retries, load amplifies to `~2,176 TPS` (`2.18x`), crushing the PSP further. Enforcing a **10% Retry Budget** caps total load at `1,100 TPS`.
  - **Smart Multi-PSP Failover:** Circuit breaker monitors PSP A error rate (`> 10%` or p99 > `3 s` over `30 s`). Automatically shifts `90%` of new traffic to PSP B while sending `10%` canary probes to PSP A.
- **100x Flash Sale Spike:**
  - Shed non-critical risk enrichment calls (e.g., third-party IP reputation lookup) if latency exceeds `100 ms`, falling back to fast local rules + velocity checks.
  - Queue asynchronous ledger analytics and email receipts in Kafka; protect the synchronous `Intent -> PSP -> Ledger` path.

---

## 10. Failure Scenarios Table

| Failure | Blast Radius | Detection | Automated Mitigation |
| :--- | :--- | :--- | :--- |
| **PSP A Outage** | All PSP A traffic | Error rate > 10% / timeout | Circuit breaker opens; Smart Router fails over to PSP B within `30 s`. |
| **Ledger DB Crash After PSP Capture** | Charge succeeded, unposted | Outbox / `PENDING_LEDGER` alert | Payment Orchestrator retries ledger posting idempotently via Kafka DLQ; Recon Engine catches any gap within 24h. |
| **Duplicate Webhook Delivery** | Double credit risk | `psp_event_id` check | `UNIQUE(psp_name, psp_event_id)` in DB drops duplicate webhooks cleanly. |
| **Ledger Imbalance Bug** | Accounting invariant broken | DB constraint + hourly audit | SQL transaction aborts immediately if `SUM(debits) != SUM(credits)`; pages on-call immediately. |

---

## 11. Consistency & Correctness Choices
- **Ledger & Balances:** Strict serializability / ACID (`READ COMMITTED` with atomic `UPDATE` or `SERIALIZABLE` in Spanner/CockroachDB).
- **Integer Minor Units:** Store `$19.99` as `1999` (`BIGINT`) + `'USD'` (`CHAR(3)`). Never use `FLOAT`/`DOUBLE`.
- **Reconciliation as Safety Net:** Even with ACID + Idempotency, external PSPs can have bugs—automated T+1 (and near-real-time) 3-way reconciliation (App Order <-> Internal Ledger <-> PSP Settlement) is mandatory.

---

## 12. Security & Abuse Prevention
- **PCI-DSS Scope Isolation:** Never let raw PAN (card numbers) touch Payment Orchestrator or Ledger DBs. Tokenize card details at the browser/mobile SDK directly with the PSP or a minimal isolated PCI Vault (`pm_tok_*`).
- **HMAC Webhook Verification:** Verify cryptographic signatures + timestamp tolerance (`< 5 min`) on all incoming PSP webhooks to prevent spoofed "payment succeeded" callbacks.
- **Tamper-Evident Ledger:** Hash-chain or cryptographic audit log on `ledger_entries` + strict RBAC (zero `UPDATE`/`DELETE` grants even for DBAs).

---

## 13. Observability & SLOs
- **SLOs:** Payment API availability `99.99%`, Ledger imbalance count `0` (hard invariant), Reconciliation discrepancy `< 0.001%` auto-resolved.
- **Key Metrics:** `psp_authorization_rate` (by PSP/card-brand), `idempotency_conflict_rate`, `pending_recon_age_seconds`, `ledger_post_latency_p99`.

---

## 14. Cost & Efficiency
- **Least-Cost PSP Routing:** Route domestic debit transactions to lower-fee local rails/PSPs when authorization rates are equivalent, saving `20–50 bps` per transaction.
- **Partitioned Archival:** Compressing old `ledger_entries` monthly partitions to S3 Glacier cuts hot NVMe DB costs by `> 80%`.

---

## 15. Trade-Offs & Alternatives

| Choice | Alternative | Why We Chose It |
| :--- | :--- | :--- |
| **Double-Entry Append-Only Ledger** | Mutable `balance` column only | Mutable balances lose audit history and cannot explain *why* a balance changed or detect silent corruption. |
| **2-Phase State Machine (No Lock Across PSP)** | Single DB Transaction around PSP HTTP call | Prevents slow external PSPs from holding DB locks and exhausting connection pools. |
| **Sharded System Accounts (64 buckets)** | Single `platform_fee` row | Eliminates global write serialization on hot fee/tax accounts. |

---

## 16. Curveball Follow-Up Questions

<details>
<summary>1. A user initiates a $100 payment, then gets a partial refund of $30. How does the ledger represent this?</summary>
Never modify the original $100 entries. Append a new `ledger_transaction` (`REFUND`) with reversed directions: `DEBIT merchant_account $30` (and/or `platform_fee` proportional reversal) and `CREDIT buyer_clearing $30`. The full history remains intact.
</details>

<details>
<summary>2. What if a merchant's payout account goes negative due to a chargeback after they already withdrew their funds?</summary>
Allow `merchant_reserve` or `merchant_available` to go negative (or track a `clawback_receivable` asset account) depending on account rules, block future payouts until covered by new sales, and trigger an automated ACH debit/collection workflow.
</details>

<details>
<summary>3. How do you handle a cross-currency payment (Buyer pays in EUR, Merchant settles in USD)?</summary>
Introduce an explicit **FX Clearing Account**. TX 1 (EUR): `DEBIT buyer_eur €100`, `CREDIT fx_clearing_eur €100`. TX 2 (USD at locked rate `1.08`): `DEBIT fx_clearing_usd $108`, `CREDIT merchant_usd $108`. Every single transaction balances in *one* currency (`SUM(debits) == SUM(credits)` per currency).
</details>

<details>
<summary>4. Why not use Kafka as the primary ledger instead of PostgreSQL/Spanner?</summary>
Kafka lacks multi-row atomic constraints (`SUM(debits) == SUM(credits)`), non-negative balance checks (`balance >= 0` for payouts), and ad-hoc indexed queries by `account_id`. Use SQL/Spanner for the ledger truth and Kafka for downstream event distribution.
</details>

<details>
<summary>5. How do you migrate a live payment ledger to a new database without double-charging or downtime?</summary>
Use **Dual-Write + Shadow Reconciliation**: mirror read-only ledger postings to the new DB, run continuous diff checks until `0` discrepancies for 7 days, then cut over writes per-merchant cohort using feature flags.
</details>

---

## 17. Strong vs Weak Interview Answer
- **Weak:** "Have a `users` table with a `balance` column, call Stripe inside a DB transaction, and run `balance = balance + amount`." (Loses auditability, locks DB connections during external HTTP calls, fails on retries and hot accounts.)
- **Strong:** Uses an **append-only double-entry ledger** with integer minor units, **two-phase idempotent state machine** (never holding DB locks across PSP calls), **sub-account sharding** for hot fee accounts, **multi-PSP circuit breakers**, and **T+1 automated reconciliation**.

---

## 18. Further Reading
- [Stripe Engineering: Designing Robust and Predictable APIs with Idempotency](https://stripe.com/blog/idempotency)
- [Square / Block Engineering: Books — An Immutable Double-Entry Accounting Database](https://developer.squareup.com/blog/books-an-immutable-double-entry-accounting-database-service/)
- [TigerBeetle: Financial Accounting Database Architecture](https://tigerbeetle.com/)

---

**Navigation:** [Prev: E-Commerce Cart, Checkout & Inventory](./19-ecommerce-cart-checkout-and-inventory.md) | [Module Index](./README.md) | [Next: Collaborative Document Editor](./21-collaborative-document-editor.md)
