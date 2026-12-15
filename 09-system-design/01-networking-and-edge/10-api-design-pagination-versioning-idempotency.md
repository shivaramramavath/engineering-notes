# API Design: Pagination, Versioning & Idempotency

> Production APIs fail at scale not from bad business logic, but from unbounded `OFFSET` scans, breaking schema changes, and duplicate mutations during network retries.

| Metadata | Value |
| :--- | :--- |
| **Category** | Networking |
| **Level** | Intermediate |
| **Prerequisites** | [RPC, REST, GraphQL & gRPC](./09-rpc-rest-graphql-and-grpc.md) |
| **Time to Read** | 20–25 minutes |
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
- **Pagination (Offset vs Cursor/Keyset):** Splitting large result sets into bounded pages. **Offset** (`LIMIT 20 OFFSET 100000`) counts and discards prior rows; **Cursor (Keyset)** seeks directly to the last seen composite key (`WHERE (created_at, id) < (:ts, :id) LIMIT 20`).
- **API Versioning:** Evolving an API's contract over time (URI `/v1/`, `Accept` header media types, or date-based versions like `2026-12-01`) without breaking existing mobile or partner integrations.
- **Idempotency Keys:** A client-generated unique token (`Idempotency-Key: <uuid>`) attached to non-idempotent requests (`POST /payments`) so retries after network timeouts return the **exact original result** without double-charging or duplicating records.
- *Implementation Recipes:* For language-neutral SQL, Redis, and One-Database-Hit idempotency/keyset patterns, see [Project Patterns (`06-project-patterns/`)](../../06-project-patterns/README.md).

## 2. Intuition & Mental Model
- **Analogy:**
  - *Offset Pagination:* Reading a 1,000-page book by starting from Page 1 and flipping past 900 pages every time you want Page 901—and if someone inserts a page at the front, you read the same paragraph twice (drift).
  - *Cursor Pagination:* Using a bookmark placed at the exact sentence you stopped on.
  - *Idempotency Key:* Writing a unique check number on a bank check. Even if you mail a photocopy of the check three times because you weren't sure the first arrived, the bank only cashes that check number once.
- **Core Invariants:**
  - **Keyset Stability:** Cursor pagination requires a **deterministic, unique tie-breaker** (e.g., `(created_at, id)`) backed by a composite B-tree index; otherwise rows with identical timestamps are skipped.
  - **Idempotency Atomicity:** The check-and-record step for an idempotency key must be **atomic** (e.g., single-statement `INSERT ... ON CONFLICT DO NOTHING` or DB transaction) and **verify a request payload hash** so reusing a key with different parameters returns `422`/`409`.

## 3. How It Works Inside

```mermaid
flowchart LR
    C["Client (POST + Idempotency-Key)"] --> GW["API Gateway / App"]
    GW --> DB{"Atomic Key Check"}
    DB -- "New Key (In-Progress)" --> EXEC["Execute Mutation + Save Response"]
    EXEC --> R1["Return 201 Created"]
    DB -- "Completed + Same Hash" --> R2["Replay Cached Response"]
    DB -- "In-Progress (Concurrent)" --> R3["Return 409 Conflict / Retry-After"]
    DB -- "Different Payload Hash" --> R4["Return 422 Unprocessable"]
```

*Legend: Atomic idempotency state machine prevents race conditions when two identical retries arrive concurrently.*

1. **Offset vs Cursor Execution:**
   - `SELECT * FROM orders ORDER BY created_at DESC OFFSET 1000000 LIMIT 20`: Database must scan and sort/skip `1,000,020` index/heap entries (`O(N + K)`). Moreover, if a new order is inserted while the user paginates, every subsequent page shifts by 1, causing **duplicate items** across pages.
   - `SELECT * FROM orders WHERE (created_at, id) < (:last_ts, :last_id) ORDER BY created_at DESC, id DESC LIMIT 20`: Uses a B-tree index seek (`O(log N + K)`), scanning only 20 rows regardless of page depth, and never drifts on inserts. Encode `(last_ts, last_id)` as an opaque Base64URL token so clients cannot depend on internal schema details.
2. **Idempotency Lifecycle:**
   - Client generates a UUIDv4/UUIDv7 `Idempotency-Key` *before* the first attempt and reuses it across all retries.
   - Server atomically claims the key with status `IN_PROGRESS` and a `request_hash` (SHA-256 of method + path + body).
   - If the mutation succeeds, store `(status_code, response_body, COMPLETED)` in the same DB transaction (or Redis + outbox). If a transient 5xx fails *before* committing side effects, delete/unlock the key so retries can proceed.
3. **API Versioning Strategies:**
   - **Additive-first (Zero-versioning):** Add new optional fields, never remove/rename existing ones—works for 80% of changes.
   - **URI Path (`/v1/orders` -> `/v2/orders`):** Explicit, easy to route at the API gateway, browser/CDN-friendly, though it duplicates resource URLs.
   - **Date-header (`Stripe-Version: 2026-12-01`):** Keeps clean URLs and transforms responses at the gateway/serializer layer per pinned version.

## 4. Worked Math / Estimation / Simulation

**1. Offset vs Cursor Cost at Depth:**
- Table with `100,000,000` rows, `20` rows/page:
  - **Offset at page 50,000 (`OFFSET 1,000,000`):** Scans `1,000,020` entries -> ~50–200 ms+ per query and heavy buffer-pool churn; 1,000 concurrent scrapers crawling deep pages = **1 billion row scans/sec** (instant DB CPU meltdown).
  - **Cursor at depth 1,000,000:** B-tree height `log2(10^8) ~ 27` comparisons + 20 leaf rows -> **~0.5–2 ms** constant time (`O(log N)`).

**2. Idempotency Key Storage Sizing (Verified in `E:\Learning\SD-scratch\networking_part2_math.py`):**
Assume **10,000 write RPS** (`POST`/`PATCH`) with a **24-hour TTL** (`86,400 s`):
- Total active keys = `10,000 * 86,400` = **864,000,000 keys/day**.
- At **128 bytes/key** (key + hash + status + pointer): **103.0 GB** RAM/storage.
- At **512 bytes/key** (storing full cached JSON response inline): **412.0 GB** RAM/storage.
- *Optimization:* Store only small/critical responses (e.g., payment IDs) in Redis/PostgreSQL, compress larger bodies, or partition/drop daily PostgreSQL tables instead of expensive row-by-row `DELETE`s.

## 5. Scaling Behaviour (1x -> 10x -> 100x)
- **1x (1,000 write RPS, 10M rows):** Even `OFFSET` feels fast in dev/staging; a single PostgreSQL table holds idempotency keys easily.
- **10x (10,000 write RPS, 100M rows):**
  - *What saturates first:* Deep `OFFSET` queries (crawlers, pagination UIs, export jobs) peg DB CPU/IOPS; `DELETE FROM idempotency_keys WHERE expires_at < NOW()` causes PostgreSQL vacuum bloat and lock contention.
  - *Adaptation:* Switch all public/feed endpoints to **cursor pagination** (cap `OFFSET` at e.g. `10,000` if needed for admin UIs), and use **time-partitioned tables** (drop yesterday's partition in O(1)) or Redis with native `TTL` for idempotency keys.
- **100x (100,000 write RPS, 1B+ rows):**
  - *What saturates first:* Single-primary DB write throughput for idempotency + business writes (`400+ GB/day` of idempotency state).
  - *Adaptation:* **Shard** business + idempotency data together by `tenant_id` / `user_id` so the idempotency check and the mutation stay in the **same local ACID transaction** (avoiding distributed 2PC), and scope idempotency keys per `(tenant_id, idempotency_key)` with shorter TTLs (e.g., 1–24h) for non-financial endpoints.

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Deep-Offset Scraper Spike** | DB CPU jumps to 100% with low QPS | Bot/client paginates `OFFSET 500000` repeatedly | Replace with **cursor pagination**; hard-reject `OFFSET > 10,000` at gateway |
| **Retry Storm + Missing Idempotency** | Users charged 3–5x during checkout latency spike | Client/gateway retries `POST /pay` on 504 timeout while server already committed | Require `Idempotency-Key` on all non-idempotent mutations; pair with **exponential backoff + jitter** |
| **Idempotency Check-Then-Act Race** | Two concurrent retries both pass `SELECT` and double-charge | Non-atomic `SELECT` followed by `INSERT` | Use **single-statement atomic claim** (`INSERT ... ON CONFLICT DO NOTHING RETURNING`) or DB unique constraint |
| **Key Reuse With Mutated Payload** | Client gets wrong cached receipt after editing cart | Client reused same `Idempotency-Key` for a different request body | Store `SHA-256(request)` with key; return `422 Unprocessable Entity` on hash mismatch |
| **Expired Key Replay** | Duplicate order created 25 hours later | Client retried after 24h TTL expired | Match TTL to max retry window + business SLA (e.g., 24h–7d for payments), and use natural unique constraints (e.g., `client_order_id`) |

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **Cursor (Keyset) Pagination** | Constant `O(log N)` performance at any depth, no duplicate/skipped rows on inserts | Cannot jump directly to "Page 42", requires indexed unique tie-breaker | Infinite scroll, feeds, mobile APIs, large datasets (>100k rows) |
| **Offset Pagination** | Simple SQL, supports arbitrary page jumps (`Page 1..N`) and total counts | `O(N)` degradation at depth, row drift on concurrent writes | Small admin tables (<10k rows) where page jumping is required |
| **URI Versioning (`/v1/`)** | Explicit, trivial gateway routing, easy to test in browser/`curl` | Duplicates resource URLs across versions, encourages coarse big-bang versions | Public REST APIs with occasional breaking releases |
| **Header / Date Versioning** | Clean canonical URLs, fine-grained backward-compatibility transforms | Harder to inspect/test in browser, requires gateway/middleware transform layer | Mature SaaS/developer platforms (e.g., Stripe-style APIs) |

## 8. When to Use (and When NOT to Use)
- **Use Cursor Pagination** for every public list endpoint, feed, or export API that can grow beyond ~10,000 rows.
- **Use Idempotency Keys** on every state-mutating `POST` (payments, orders, webhooks, job submissions) where network timeouts or client retries can occur.
- **Do NOT use Offset Pagination** on large, frequently updated tables or unauthenticated public endpoints (easy DoS vector).
- **Do NOT use Idempotency Keys** on `GET`, `HEAD`, `PUT` (which should already be naturally idempotent by resource state), or read-only `POST /search` endpoints—it wastes hundreds of GBs of storage.

## 9. Interview Questions

<details>
<summary>1. [Basic] Why does `OFFSET 1000000 LIMIT 20` get slower as the page number increases, even with an index?</summary>

- **Concise Answer:** An index lets the database walk in sorted order, *not* jump directly to row 1,000,000. The engine still has to scan and count through `1,000,020` index entries (and often heap rows) to discard the first million before returning 20.
- **Go Deeper:** Keyset/cursor pagination (`WHERE (created_at, id) < (:ts, :id)`) uses a B-tree seek to jump straight to the boundary in `O(log N)` time.
- **Common Trap:** Saying "add an index on `created_at` and `OFFSET` will be `O(1)`"—an index avoids a full *sort*, not the `O(N)` *scan-and-discard*.
</details>

<details>
<summary>2. [Intermediate] What happens if you implement cursor pagination using only `WHERE created_at < :last_ts` without a tie-breaker?</summary>

- **Concise Answer:** If 25 rows share the exact same `created_at` timestamp and page size is 20, the next page's `created_at < :last_ts` will **skip the remaining 5 rows** forever.
- **Go Deeper:** Always use a composite unique tuple `(created_at, id)` with a matching composite index `(created_at DESC, id DESC)` and tuple comparison `(created_at, id) < (:ts, :id)`.
- **Common Trap:** Using `<=` instead of `<` to "avoid skipping"—that causes infinite loops if all rows on a page share the same timestamp.
</details>

<details>
<summary>3. [Intermediate] Where should idempotency keys be stored: Redis or the primary SQL database?</summary>

- **Concise Answer:** For critical mutations (payments, orders), store the idempotency record in the **same primary SQL database** as the business mutation so both commit atomically in **one ACID transaction**. If Redis is used separately from SQL, a crash between SQL commit and Redis write leaves you vulnerable to double-charges.
- **Go Deeper:** Redis works well as a fast *first-pass deduplication cache* or for non-financial idempotency, or when paired with a unique constraint in the DB as the ultimate safety net.
- **Common Trap:** Writing to Redis *before* the DB transaction commits and forgetting to clean up if the DB transaction rolls back, or vice versa.
</details>

<details>
<summary>4. [Advanced] Two identical `POST /orders` requests with the same `Idempotency-Key` arrive within 2 milliseconds of each other. How should the server handle the second one?</summary>

- **Concise Answer:** The first request atomically inserts `(key, status=IN_PROGRESS, hash)` and proceeds. The second request hits the conflict while status is still `IN_PROGRESS` and immediately receives **`409 Conflict`** (or `425 Too Early` / `Retry-After: 1`)—never blocking a worker thread indefinitely waiting for request 1, and never executing the order twice.
- **Go Deeper:** Add a lease timeout (`locked_until`) on `IN_PROGRESS` rows so if server 1 crashes mid-flight without committing or rolling back, a retry after the lease expires can safely recover.
- **Common Trap:** Using `SELECT` then `INSERT` in application code—both 2 ms requests see "not found" and execute concurrently.
</details>

<details>
<summary>5. [Advanced] How do you avoid breaking mobile clients that stay on old app versions for 18+ months?</summary>

- **Concise Answer:** Prefer **additive, backward-compatible evolution** (never remove/rename fields, make new fields optional, tolerate unknown enum values on clients). When a breaking change is unavoidable, introduce a new version (`/v2/` or date header) and run an **API compatibility/adapter layer** translating `/v1/` requests to internal `/v2/` models while tracking `/v1/` traffic for eventual sunsetting (`Sunset` HTTP header).
- **Go Deeper:** Enforce `Minimum Supported App Version` force-upgrade gates only for critical security/schema cutovers, and test contracts in CI with OpenAPI/Protobuf breaking-change linters.
- **Common Trap:** Versioning the entire API on every minor field addition—maintaining 12 versions of every endpoint creates exponential test and deployment overhead.
</details>

## 10. Further Reading
- [Stripe Engineering — Designing Robust and Predictable APIs with Idempotency](https://stripe.com/blog/idempotency)
- [Use The Index, Luke — Keyset (No-Offset) Pagination](https://use-the-index-luke.com/no-offset)
- [RFC 9457 — Problem Details for HTTP APIs](https://www.rfc-editor.org/rfc/rfc9457)
- Cross-link: [Project Patterns (`06-project-patterns/`) — Idempotency, Keyset Pagination & API Patterns](../../06-project-patterns/README.md)

---

**Navigation:** [Prev: RPC, REST, GraphQL & gRPC](./09-rpc-rest-graphql-and-grpc.md) | [Module Index](./README.md) | [Next: Data Storage Module](../02-data-storage/README.md)
