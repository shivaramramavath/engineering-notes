# E-Commerce Cart, Checkout & Inventory (Classic System Design Problem)

> High-availability shopping cart (Dynamo-style eventual consistency) paired with strongly consistent sharded inventory reservation and Saga-orchestrated checkout under Black Friday spikes.

| Metadata | Value |
| :--- | :--- |
| **Type** | Classic Design Problem |
| **Level** | Intermediate / Advanced |
| **Prerequisites** | [Data Storage](../02-data-storage/README.md), [Distributed Systems Theory](../04-distributed-systems-theory/README.md), [Scalability & Patterns](../06-scalability-and-patterns/README.md) |
| **Time to Read** | 25–35 minutes |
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
1. **Shopping Cart:** Add, update quantity, remove items, and merge guest cart into logged-in user cart across devices.
2. **Checkout & Pricing:** Validate SKU prices, taxes, shipping, and promo codes; reserve inventory; capture payment; create order.
3. **Inventory Management:** Track available stock per `(sku_id, warehouse_id)`; prevent overselling; release stock on cancelled/failed orders.

### Non-Functional Requirements
- **Cart Availability:** `99.99%` ("always writable" — never lose an add-to-cart).
- **Inventory Correctness:** Strong consistency at checkout (zero overselling).
- **Latency:** Cart read/write `< 50 ms` p99; Checkout `< 1.5 s` p99.
- **Scale:** 30M DAU, 5M orders/day, 100M SKUs.

### Clarifying Questions to Ask
- Does adding an item to the cart reserve inventory? *(No—only clicking Checkout reserves inventory for `10 min`, otherwise bots could lock all stock in carts.)*
- Single-item flash drops vs broad catalog? *(Both—must handle a hot SKU with 100K req/s on Black Friday.)*

---

## 2. Capacity Estimation (Worked Math)

**Assumptions (Illustrative):**
- `30M` DAU, `5M` orders/day, `100M` SKUs.
- Average user makes `20` browse/cart requests/day (`600M` req/day); peak factor = `5x` (Black Friday = `20x` checkout).
- Average active cart size = `4 KB`.

| Metric | Formula | Result |
| :--- | :--- | :--- |
| **Browse / Cart QPS (Avg / Peak 5x)** | `600M / 86,400` (`* 5`) | `6,944.4 QPS avg` / `34,722.2 QPS peak` |
| **Checkout TPS (Avg / Peak 5x)** | `5M / 86,400` (`* 5`) | `57.9 TPS avg` / `289.4 TPS peak` |
| **Checkout TPS (Black Friday 20x)** | `57.9 * 20` | `1,157.4 TPS` |
| **Active Cart Storage** | `30M * 4,096 B` | `122.88 GB` |

---

## 3. API Design

```http
PUT /v1/carts/{cart_id}/items
{ "sku_id": "sku_991", "qty": 2 }
-> 200 OK { "cart_id": "c_12", "items": [...], "version": 7 }

POST /v1/checkout
Idempotency-Key: <uuid>
{ "cart_id": "c_12", "shipping_addr_id": "addr_4", "payment_method_id": "pm_88" }
-> 201 Created { "order_id": "ord_551", "status": "CONFIRMED", "total_cents": 12999 }
```

---

## 4. Data Model & Storage Choices

| Data | Store | Key / Schema | Why |
| :--- | :--- | :--- | :--- |
| **Shopping Carts** | DynamoDB / ScyllaDB / Redis Cluster | `PK = user_id` (or `guest_id`), `TTL = 30 days` | High availability, single-digit ms writes, automatic TTL cleanup for abandoned carts. |
| **Inventory** | Sharded PostgreSQL / Vitess (by `sku_id`) | `(sku_id, warehouse_id, bucket_id) PK`, `available_qty` | ACID conditional updates (`available_qty >= $qty`) prevent overselling. |
| **Orders & Outbox** | Sharded PostgreSQL (by `user_id`) | `order_id PK`, `idempotency_key UNIQUE`, `status` | Durable order history + transactional outbox for Kafka events. |

---

## 5. High-Level Architecture & Request Flows

```mermaid
flowchart LR
    Client["Web / Mobile"] --> GW["API Gateway"]
    GW --> CartSvc["Cart Service"]
    GW --> Checkout["Checkout Orchestrator (Saga)"]
    CartSvc --> CartDB[("DynamoDB / Redis (Carts)")]
    Checkout --> CartSvc
    Checkout --> InvSvc["Inventory Service"]
    Checkout --> PaySvc["Payment Service"]
    Checkout --> OrderDB[("Orders DB + Outbox")]
    InvSvc --> InvDB[("Sharded Inventory DB")]
    OrderDB -->|CDC| Kafka["Kafka (Fulfillment / Email)"]
```
*Legend: Cart operations hit a low-latency KV store; Checkout orchestrates a Saga across Inventory, Payment, and Orders DB.*

1. **Cart Flow:** Add-to-cart writes directly to DynamoDB/Redis (`< 20 ms`), reading cached catalog price for display.
2. **Checkout Saga Flow:**
   - Step 1: Fetch cart & recompute authoritative prices/taxes/discounts.
   - Step 2: `ReserveInventory` (atomic decrement in Inventory DB with `10 min` hold).
   - Step 3: `AuthorizeAndCapturePayment` (with `Idempotency-Key`).
   - Step 4: Write `CONFIRMED` order + outbox event; clear cart asynchronously.
   - **Compensating Action:** If Payment fails, `ReleaseInventory` restores `available_qty`.

---

## 6. Deep Dives (Hardest Parts)

### 6.1 Sharded Inventory Buckets for Hot SKUs
On a flash drop (e.g., 10,000 GPUs or sneakers, 100K req/s), a single row `(sku_id, warehouse_id)` in Postgres becomes a lock bottleneck (~500 TPS max at `2 ms` lock hold).
- **Sub-Bucket Sharding:** Split hot SKUs into `B = 64` sub-rows: `(sku_id, warehouse_id, bucket_id IN 0..63)`, each holding `10,000 / 64 ≈ 156` units.
- *Illustrative throughput (`classic_problems_16_22_sim.py`, simulation, illustrative):* Single-row lock caps at `~500 TPS` (`2 ms` hold), whereas `64` sharded buckets scale to `~32,000 TPS`.
- **Fallback Routing:** If a randomly chosen bucket has `0` units left, probe `bucket = (bucket + 1) % 64` (or use a Redis bitmap tracking which buckets still have stock > 0).

### 6.2 Cart Merging & Conflict Resolution
When a user adds items as a guest on mobile, then logs in on desktop:
- **CRDT / Set-Union Merge:** Treat cart items as an Observed-Remove Set (OR-Set) or take `max(guest_qty, user_qty)` per `sku_id` rather than blindly overwriting, ensuring a user never loses items added while logged out.

### 6.3 Multi-Item Checkout Deadlocks
If Cart A has `[SKU_1, SKU_2]` and Cart B has `[SKU_2, SKU_1]`, locking in cart order causes DB deadlocks.
- **Fix:** Always sort `items` by `sku_id ASC` before acquiring inventory locks/updates.

---

## 7. The Scaling Path (1x -> 10x -> 100x -> Multi-Region)

| Scale | Browse/Cart Peak | Checkout Peak | Architecture Evolution |
| :--- | :--- | :--- | :--- |
| **1x (Baseline)** | `34.7K QPS` | `289 TPS` | Single Dynamo/Redis cart cluster; 16-shard Postgres for inventory & orders. |
| **10x** | `347K QPS` | `2.9K TPS` | CDN caching for product/price catalog; 64-shard Vitess/Postgres; read-replicas for order history. |
| **100x** | `3.47M QPS` | `28.9K TPS` | Multi-cell regional deployment; hot-SKU dynamic bucketing (`64–256` buckets); dedicated flash-drop queue/token-bucket in front of Checkout. |
| **Multi-Region** | Active-Active Carts | Home-Warehouse Inventory | Carts replicate active-active (DynamoDB Global Tables / CRDT merge). Inventory is partitioned by **physical warehouse region** (`us-east` warehouse owned in `us-east`), avoiding cross-ocean inventory locks. |

---

## 8. Bottlenecks & Hot Spots
1. **Hot SKU Lock Contention:** Solved via 64-bucket inventory sharding + Redis `SOLD_OUT` negative cache.
2. **Promo Code Engine:** Evaluating complex cart rules ("Buy 2 get 1 free") at 30K QPS. **Mitigation:** Evaluate promo rules only on cart-view/checkout (not on every catalog browse), and cache compiled rule trees in-process.
3. **Cart Bloat:** Bots creating 100M anonymous carts. **Mitigation:** Aggressive `7-day` TTL for guest carts vs `90-day` TTL for logged-in users.

---

## 9. Handling Unexpected Traffic (Spikes, Storms & Degradation)

- **Black Friday / Viral Flash Drop (100x Spike on 1 SKU):**
  - **Pre-Check in Redis:** Before touching Inventory DB, check a Redis counter/flag; if `sold_out == true`, return `409 Out of Stock` in `< 2 ms` at the gateway.
  - **Per-SKU Token Bucket:** Cap checkout attempts for a single hot SKU to `10,000/s` with fast `429` + jittered retry, protecting all other non-flash-sale checkouts on the same shard.
- **Payment Gateway Degradation:**
  - Shed non-essential checkout features (gift-wrap options, loyalty-point earn preview, upsell carousels); prioritize core `Reserve -> Pay -> Confirm`.
- **Retry Storm:**
  - Client retries on `503` must use `Idempotency-Key` + exponential backoff with full jitter; Checkout Orchestrator enforces a `10%` retry budget on downstream Payment/Inventory calls.

---

## 10. Failure Scenarios Table

| Failure | Blast Radius | Detection | Automated Mitigation |
| :--- | :--- | :--- | :--- |
| **Cart DB Node Down** | ~1/N of user carts | Health check / latency spike | Dynamo/Scylla routes to surviving quorum replicas (`RF=3`); zero downtime. |
| **Checkout Crashes After Inventory Reserve** | Stock stuck reserved | Saga timeout (`10 min`) | Saga recovery worker or TTL reaper releases `HELD` inventory back to `available_qty`. |
| **Payment Captured, Order Write Fails** | User charged, no order | Outbox / Saga mismatch | Orchestrator retries `Orders DB` write with idempotency key; if permanent failure, triggers automatic `Refund` Saga. |
| **Inventory DB Shard Down** | SKUs on 1/N shards | Primary health check fail | Promote synchronous standby (`< 15 s`); other shards unaffected. |

---

## 11. Consistency & Correctness Choices
- **Shopping Cart:** Eventual consistency / AP (Amazon Dynamo model: never reject an add-to-cart; merge concurrent edits).
- **Inventory & Order Placement:** Strong consistency / CP (`available_qty >= qty` atomic SQL check; `Idempotency-Key` prevents double orders).

---

## 12. Security & Abuse Prevention
- **Price Manipulation:** Client sends only `sku_id` and `qty`; Checkout fetches authoritative prices from Catalog/Pricing Service.
- **Sneaker/GPU Scalper Bots:** Velocity limits per account/IP/shipping-address, CAPTCHA on high-demand SKUs, and one-unit-per-account enforcement at checkout.

---

## 13. Observability & SLOs
- **SLOs:** Cart write availability `99.99%`, Checkout availability `99.95%`, Oversell rate `0.000%`.
- **Key Metrics:** `checkout_saga_failure_rate`, `inventory_lock_wait_ms`, `cart_abandonment_rate`, `payment_gateway_p99_ms`.

---

## 14. Cost & Efficiency
- **Async Fulfillment Fan-Out:** Decouple email receipts, warehouse pick-list generation, and analytics from the synchronous checkout critical path via Kafka + Outbox, keeping Checkout pods lean.
- **Guest Cart Eviction:** 7-day TTL prevents unbounded KV storage growth from web crawlers.

---

## 15. Trade-Offs & Alternatives

| Choice | Alternative | Why We Chose It |
| :--- | :--- | :--- |
| **Reserve at Checkout (not Add-to-Cart)** | Reserve on Add-to-Cart | Prevents bots and window-shoppers from locking 100% of inventory without buying. |
| **64-Bucket Sharded Inventory** | Single-row `UPDATE` | Scales hot-SKU checkout throughput by ~64x without distributed locks. |
| **Saga Orchestration** | Distributed 2PC across Inventory & Payment | External Payment Gateways (Stripe/Adyen) don't support XA/2PC; Sagas handle external APIs cleanly. |

---

## 16. Curveball Follow-Up Questions

<details>
<summary>1. What if a user has 10 items in their cart, and 1 item goes out of stock during checkout?</summary>
Support configurable partial-checkout or atomic fail-fast: by default fail fast, return the exact out-of-stock `sku_id`s, and let the UI prompt "Remove out-of-stock item and continue?".
</details>

<details>
<summary>2. How do you handle inventory distributed across 50 physical warehouses when a user orders 3 items?</summary>
Run a lightweight Fulfillment Optimizer during Checkout: prefer a single warehouse that has all 3 items (1 shipping box) before splitting across warehouses. Reserve `(sku_id, chosen_warehouse_id)` atomically.
</details>

<details>
<summary>3. If you shard an inventory SKU into 64 buckets, how do you know the exact total stock left for display?</summary>
For display ("Only 3 left!"), read an asynchronously aggregated cache (`SUM(available_qty)` updated every `5 s` or via CDC). For checkout, if a bucket hits `0`, probe remaining buckets or consolidate remaining units into bucket `0` when total drops below `64`.
</details>

<details>
<summary>4. How do you prevent a user from double-clicking "Place Order" and being charged twice?</summary>
Generate a deterministic `Idempotency-Key` per checkout attempt on the client. Store it in `orders` with a `UNIQUE` constraint and pass it through to the Payment Gateway; the second click returns the exact same `201 Created` response.
</details>

<details>
<summary>5. How do you handle physical warehouse shrinkage (e.g., DB says 2 left, but warehouse worker finds both damaged)?</summary>
Warehouse WMS emits an `InventoryAdjustment(-2)` event -> Inventory Service decrements `available_qty` (clamped at 0) and, if an active `CONFIRMED` order can no longer be fulfilled, triggers an automated backorder/re-source-from-other-warehouse or refund workflow.
</details>

---

## 17. Strong vs Weak Interview Answer
- **Weak:** "Store cart and inventory in the same MySQL table and decrement inventory when the user clicks Add to Cart." (Locks inventory for window-shoppers, couples AP cart to CP inventory, melts on Black Friday hot SKUs.)
- **Strong:** Separates AP Carts (Dynamo/Redis with TTL) from CP Inventory (sharded SQL with 64-bucket hot-SKU splitting), orchestrates Checkout via a Saga with `Idempotency-Key` and sorted `sku_id` locking, and shields the DB with Redis `SOLD_OUT` negative caching.

---

## 18. Further Reading
- [DeCandia et al., *Dynamo: Amazon's Highly Available Key-Value Store* (SOSP 2007)](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)
- [Microservices.io: Saga Pattern](https://microservices.io/patterns/data/saga.html)

---

**Navigation:** [Prev: Ticket Booking (Flash Sale & Waiting Room)](./18-ticket-booking-flash-sale-waiting-room.md) | [Module Index](./README.md) | [Next: Payment Gateway & Double-Entry Ledger](./20-payment-gateway-and-double-entry-ledger.md)
