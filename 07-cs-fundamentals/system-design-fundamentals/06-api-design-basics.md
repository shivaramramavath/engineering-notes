# API Design Basics

> **Summary:** Well-designed APIs provide clean, versioned contracts between clients and services using protocols like REST, gRPC, or GraphQL paired with safe pagination and idempotency.

| Attribute | Details |
| :--- | :--- |
| **Subject** | System Design |
| **Level** | Beginner |
| **Prerequisites** | [Load Balancing](./01-load-balancing.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 25–30 min |
| **Status** | Complete |

---

## Table of Contents
- [1. What It Is](#1-what-it-is)
- [2. Why It Exists](#2-why-it-exists)
- [3. Intuition & Analogy](#3-intuition--analogy)
- [4. How It Works](#4-how-it-works)
- [5. Key Terms](#5-key-terms)
- [6. Worked Example / Numerical](#6-worked-example--numerical)
- [7. Advantages, Disadvantages & Trade-Offs](#7-advantages-disadvantages--trade-offs)
- [8. Comparison Table](#8-comparison-table)
- [9. Real-World Usage](#9-real-world-usage)
- [10. Common Misconceptions](#10-common-misconceptions)
- [11. Quick Revision](#11-quick-revision)
- [12. Interview Questions with Answers](#12-interview-questions-with-answers)
- [13. Practice Problems with Solutions](#13-practice-problems-with-solutions)
- [14. Further Reading](#14-further-reading)

---

## 1. What It Is
An **API (Application Programming Interface)** is the formal contract defining how clients communicate with a backend service—covering transport protocols, data formats, error semantics, pagination, versioning, and retry safety (**idempotency**).

The three most common API styles in system design are:
- **REST (Representational State Transfer):** Resource-oriented HTTP/JSON APIs (`GET /users/42`, `POST /orders`).
- **gRPC:** High-performance RPC framework using **HTTP/2** and binary **Protocol Buffers (Protobuf)**.
- **GraphQL:** Query language allowing clients to request the exact fields they need from a typed graph schema over a single endpoint.

---

## 2. Why It Exists
1. **Decoupled Evolution:** Mobile apps, web frontends, and internal microservices can evolve independently as long as API contracts remain backward-compatible.
2. **Performance & Bandwidth Efficiency:** Binary serialization (gRPC) cuts internal microservice payload sizes; GraphQL prevents over-fetching on mobile networks.
3. **Predictable Scaling & Safety:** Cursor pagination keeps database queries $O(1)$ per page; idempotency keys prevent double-charging users on network retries.

---

## 3. Intuition & Analogy
Imagine ordering food:
- **REST:** A standard **combo menu**—you ask for "Combo #3" (`GET /combos/3`) and get the fixed burger, fries, and drink. Easy to cache and understand, even if you didn't want the fries (**over-fetching**).
- **GraphQL:** A **customizable buffet order sheet**—you check boxes for *only* the exact items you want in one trip, avoiding multiple trips (**under-fetching**) and wasted food (**over-fetching**).
- **gRPC:** Two chefs in the back kitchen shouting **compact shorthand codes** over an intercom—zero fluff, ultra-fast, strict vocabulary, not meant for customers at the front counter.

---

## 4. How It Works

```mermaid
flowchart LR
    Web["Web / Mobile Client"] -->|"REST (JSON) or GraphQL"| GW["API Gateway"]
    GW -->|"gRPC (HTTP/2 + Protobuf)"| S1["Order Service"]
    GW -->|"gRPC (HTTP/2 + Protobuf)"| S2["Payment Service"]
    S2 -->|"Idempotency-Key check"| Redis[("Idempotency Store")]
```

### Pagination: Offset vs. Cursor
- **Offset Pagination (`?limit=20&offset=10000`):**
  - SQL `OFFSET 10000` scans and discards 10,000 rows ($O(N)$), and new inserts cause duplicate/skipped items between pages.
- **Cursor (Keyset) Pagination (`?limit=20&cursor=eyJpZCI6MTAwMDB9`):**
  - Uses an indexed column (`WHERE id > 10000 ORDER BY id LIMIT 20`). Always $O(\log N)$ / $O(1)$ via index seek, stable even when new rows are inserted!

### Idempotency Keys
- HTTP `GET`, `PUT`, `DELETE` are naturally idempotent; `POST` (e.g., `POST /payments`) is **not**.
- Client generates a UUID `Idempotency-Key: <uuid>` header.
- Server checks Redis/DB: if seen before, return the stored response immediately without re-executing the charge.

---

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **REST** | Architectural style mapping nouns/resources to URLs and actions to HTTP verbs (`GET`, `POST`, `PUT`, `DELETE`). |
| **gRPC** | Binary RPC framework built on HTTP/2 and Protocol Buffers, supporting streaming. |
| **GraphQL** | Client-driven query language over a single `/graphql` endpoint with a strongly typed schema. |
| **Over-fetching / Under-fetching** | Receiving unneeded fields (waste) vs. needing multiple round-trips to assemble one screen. |
| **Cursor Pagination** | Keyset-based paging using an opaque pointer to the last seen indexed item. |
| **Idempotency** | Guaranteeing that retrying the same request $N$ times produces the exact same side effects as 1 time. |
| **API Versioning** | Managing breaking changes via URL (`/v1/`), headers (`Accept`), or additive-only schema evolution. |

---

## 6. Worked Example / Numerical
**Scenario:** An API returns a list of 1,000,000 `posts` sorted by `created_at DESC`, with `limit = 20`.
1. **Offset Pagination at Page 25,000 (`OFFSET 500000`):**
   - DB must scan 500,020 index/table entries and discard 500,000.
   - At ~10 µs/row, that single page takes $\approx 500{,}020 \times 10\text{ }\mu\text{s} \approx 5\text{ seconds}$!
2. **Cursor Pagination (`WHERE (created_at, id) < ('2026-12-01', 98765) LIMIT 20`):**
   - B-tree index seek jumps directly to the cursor and reads 20 rows.
   - Takes $\approx 1\text{–}2\text{ ms}$ regardless of whether you are on page 1 or page 25,000!

**Payload Size Example (REST JSON vs. gRPC Protobuf):**
- JSON: `{"user_id":123456,"is_active":true,"role":"ADMIN"}` = **46 bytes** (plus HTTP/1.1 headers).
- Protobuf: field tags + varint + bool + enum = **~8 bytes** (~5–6x smaller, plus HTTP/2 header compression).

---

## 7. Advantages, Disadvantages & Trade-Offs
| API Style | Advantages | Disadvantages |
| :--- | :--- | :--- |
| **REST** | Universal tooling, browser-native, easy HTTP/CDN caching (`GET`), human-readable. | Over/under-fetching; schema drift without OpenAPI; no native bidirectional streaming. |
| **gRPC** | Very fast (HTTP/2 + binary), strict `.proto` contracts, codegen, bidirectional streaming. | Poor browser support (needs gRPC-Web proxy); harder to debug with `curl`; L4 LB skew. |
| **GraphQL** | Zero over/under-fetching; great for complex mobile UIs; self-documenting schema. | Hard to HTTP-cache; N+1 DB query risk; complex rate limiting (query cost analysis needed). |

---

## 8. Comparison Table
| Dimension | REST (HTTP/1.1 or 2) | gRPC (HTTP/2) | GraphQL (HTTP) |
| :--- | :--- | :--- | :--- |
| **Data Format** | JSON (text) | Protobuf (binary) | JSON (text) |
| **Contract** | Optional (OpenAPI) | Strict (`.proto` IDL) | Strict (SDL schema) |
| **Caching** | Native HTTP/CDN (`GET`) | Manual / app-level | Complex (normalized client cache / persisted queries) |
| **Streaming** | SSE / WebSockets needed | Native bidirectional | Subscriptions (WebSocket) |
| **Primary Use Case** | Public APIs, CRUD | Internal microservices | Mobile/web BFFs aggregating many sources |

---

## 9. Real-World Usage
- **Public Edge = REST / GraphQL; Internal Mesh = gRPC:** Companies commonly expose REST or GraphQL at the API Gateway for web/mobile clients, while internal microservices talk over gRPC for speed and strict typing.
- **Stripe-Style Idempotency:** Payment and booking APIs require `Idempotency-Key` headers on `POST` endpoints, storing keys for 24–48 hours so flaky mobile networks can safely retry.
- **GraphQL DataLoader:** Backends pair GraphQL resolvers with a batching `DataLoader` to collapse N+1 SQL queries into a single `WHERE id IN (...)`.

---

## 10. Common Misconceptions
1. **"POST is never idempotent, and PUT is always idempotent."**
   - *Reality:* By HTTP spec, `PUT` should be idempotent, and `POST` is not—but in practice, you *make* `POST` idempotent using an `Idempotency-Key`, and a poorly written `PUT` that increments a counter (`balance += 10`) violates idempotency!
2. **"Offset pagination is fine for infinite scroll feeds."**
   - *Reality:* Offset pagination breaks on real-time feeds—if a new post is added while a user scrolls, every item shifts down by 1 and the user sees duplicates. Always use cursor pagination for feeds.
3. **"GraphQL replaces databases or fixes backend performance."**
   - *Reality:* GraphQL shifts complexity to the server; without query depth limits and DataLoader batching, a single nested GraphQL query can DDoS your database.

---

## 11. Quick Revision
- **REST:** Public APIs, HTTP caching, CRUD resources.
- **gRPC:** Internal microservices, HTTP/2 + Protobuf, streaming, low latency.
- **GraphQL:** Flexible client queries, solves over/under-fetching, needs N+1 & query-cost protection.
- **Cursor pagination** ($O(1)$ index seek, stable) > **Offset pagination** ($O(N)$ scan, drifts on inserts).
- **Idempotency keys** make `POST` retries safe against duplicate charges/orders.
- **1-Minute Spoken Interview Answer:** "When designing APIs, we pick the protocol based on the consumer: REST for public cacheable APIs, GraphQL when mobile or web clients need flexible aggregation without over-fetching, and gRPC for low-latency internal microservices using HTTP/2 and Protobuf. For reliability at scale, we use cursor-based pagination instead of offset pagination so deep pages stay fast and consistent, and we enforce idempotency keys on mutating `POST` endpoints so client retries never cause duplicate side effects."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] Compare REST, gRPC, and GraphQL. When would you choose each?</summary>

- **Concise Answer (2–5 sentences):** REST uses HTTP verbs and JSON over resource URLs, making it ideal for public APIs and CDN caching. gRPC uses HTTP/2 and binary Protobuf with strict contracts, making it ideal for high-throughput internal microservices and streaming. GraphQL lets clients query exact fields from a single endpoint, making it ideal for mobile/web frontends aggregating complex data.
- **Go Deeper:** In a large system, you often use *both*—an API Gateway exposes REST or GraphQL externally and translates into gRPC calls internally.
- **Likely Follow-Up:** *Why not use gRPC directly from web browsers?* Answer: Browsers don't expose raw HTTP/2 framing control needed by gRPC, requiring a gRPC-Web translation proxy.
- **Common Trap:** Saying GraphQL is always faster than REST—GraphQL reduces *round-trips* and *payload bytes*, but server-side resolver execution can be slower if not batched.
</details>

<details>
<summary>2. [Basic] Why is cursor-based pagination preferred over offset-based pagination at scale?</summary>

- **Concise Answer (2–5 sentences):** Offset pagination (`OFFSET 100000`) forces the database to scan and discard all skipped rows, degrading linearly as page depth grows, and causes duplicate or skipped items when rows are inserted or deleted. Cursor pagination uses an indexed keyset (`WHERE id > last_id LIMIT 20`), keeping every page fast in $O(\log N)$ time and stable under concurrent writes.
- **Go Deeper:** The trade-off is that cursor pagination doesn't easily support "jump to page 47" UIs—which is fine for infinite scroll feeds, timelines, and APIs.
- **Likely Follow-Up:** *What if you sort by a non-unique column like `created_at`?* Answer: Use a composite cursor `(created_at, id)` as a tie-breaker so rows with identical timestamps aren't skipped.
- **Common Trap:** Using `OFFSET` on a 10M-row table and wondering why page 5,000 times out.
</details>

<details>
<summary>3. [Intermediate] How do you implement idempotency for a payment `POST /charges` endpoint?</summary>

- **Concise Answer (2–5 sentences):** Require the client to send a unique `Idempotency-Key` header (e.g., UUIDv4) per logical payment attempt. On the server, atomically check and lock that key in Redis/DB: if it's new, process the payment and persist the response keyed by `(user_id, idempotency_key)`; if it already succeeded, return the cached response without charging again.
- **Go Deeper:** Handle edge cases: (1) if a *concurrent* duplicate arrives while the first is still `IN_PROGRESS`, return `409 Conflict` or wait briefly; (2) if the key is reused with a *different* request body hash, reject with `422` to catch client bugs.
- **Likely Follow-Up:** *How long should you retain idempotency keys?* Answer: Typically 24–48 hours (long enough for client retries), with a TTL or periodic cleanup.
- **Common Trap:** Checking the idempotency key *outside* a transaction/atomic lock—two concurrent retries can both pass the check and double-charge!
</details>

<details>
<summary>4. [Intermediate] How do you handle API versioning without breaking existing mobile clients?</summary>

- **Concise Answer (2–5 sentences):** First, prefer **backward-compatible additive changes** (adding optional fields, never renaming or removing existing fields) so you rarely need a new version. When a breaking change is unavoidable, use explicit versioning via URL path (`/v1/`, `/v2/`) or `Accept` headers, and maintain old versions with deprecation headers until client telemetry shows old app versions have upgraded.
- **Go Deeper:** In Protobuf/gRPC, backward compatibility is built in via field numbers: never reuse or change the type of an existing field tag, and mark deprecated fields rather than deleting them.
- **Likely Follow-Up:** *How does GraphQL handle versioning?* Answer: GraphQL typically avoids `/v2/` endpoints altogether, instead adding new fields and marking old ones `@deprecated` in the schema.
- **Common Trap:** Deploying a breaking JSON rename (`userName` -> `username`) assuming all users refresh their browser or update their mobile app immediately.
</details>

<details>
<summary>5. [Intermediate] What is the N+1 query problem in GraphQL (and REST), and how do you solve it?</summary>

- **Concise Answer (2–5 sentences):** The N+1 problem happens when fetching a list of $N$ parent items (1 query) triggers a separate database query per item to fetch a child relation ($N$ queries), e.g., 1 query for 50 posts + 50 queries for their authors. You solve it with **batching** (e.g., GraphQL `DataLoader` collecting IDs in one event-loop tick into `WHERE id IN (...)`) or SQL joins.
- **Go Deeper:** Beyond N+1, GraphQL APIs must also enforce **query depth limits** and **query complexity/cost budgets** so a malicious client cannot send a 10-level deeply nested query.
- **Likely Follow-Up:** *Why does `DataLoader` also cache within a single request?* Answer: If 50 posts share only 5 unique authors, DataLoader deduplicates the IDs before querying and reuses the result within that request's lifecycle.
- **Common Trap:** Caching DataLoader *across* requests—that leaks one user's data or serves stale results unless explicitly scoped per-request.
</details>

<details>
<summary>6. [Intermediate] When should you use HTTP `429`, `503`, `409`, and `422` status codes?</summary>

- **Concise Answer (2–5 sentences):** Use `429 Too Many Requests` when a client exceeds a rate limit (with `Retry-After`); `503 Service Unavailable` when the server/dependency is overloaded or in maintenance; `409 Conflict` for state conflicts (like duplicate unique keys or optimistic lock failures); and `422 Unprocessable Entity` for syntactically valid JSON that fails semantic validation.
- **Go Deeper:** Distinguishing `4xx` (client error—don't blindly retry!) from `5xx` (transient server error—safe to retry with backoff) is critical for well-behaved clients and circuit breakers.
- **Likely Follow-Up:** *Should a client retry on `429`?* Answer: Yes, *only* after respecting the `Retry-After` header or exponential backoff.
- **Common Trap:** Returning `200 OK` with `{"error": "something failed"}` inside the body—this breaks HTTP caches, monitoring dashboards, and retry middleware.
</details>

<details>
<summary>7. [Advanced] How does HTTP/2 multiplexing improve API performance, and what is its remaining bottleneck?</summary>

- **Concise Answer (2–5 sentences):** HTTP/2 multiplexes multiple concurrent request/response streams over a single TCP connection and compresses headers (HPACK), eliminating HTTP/1.1 head-of-line blocking and reducing TLS handshake overhead. Its remaining bottleneck is **TCP-level head-of-line blocking**: if a single TCP packet drops, the OS kernel stalls *all* multiplexed streams on that connection until retransmission arrives.
- **Go Deeper:** HTTP/3 (QUIC over UDP) solves TCP head-of-line blocking by giving each stream independent packet loss recovery and faster 0-RTT/1-RTT connection setup.
- **Likely Follow-Up:** *Why does HTTP/2 multiplexing affect L4 load balancing?* Answer: Because all streams share one TCP connection, an L4 LB pins all of them to one backend server unless L7 balancing is used.
- **Common Trap:** Thinking HTTP/2 eliminates head-of-line blocking completely—it only eliminates it at the *application* layer, not the TCP transport layer.
</details>

<details>
<summary>8. [Advanced] How would you design a webhook delivery API for external customers?</summary>

- **Concise Answer (2–5 sentences):** Enqueue webhook events asynchronously (never block internal transactions), sign payloads with HMAC-SHA256 (`X-Signature` header) so receivers can verify authenticity, enforce strict per-delivery timeouts (e.g., 5s), and retry failures with exponential backoff + jitter. Isolate per-customer queues/workers so one slow customer endpoint doesn't starve everyone else's webhooks.
- **Go Deeper:** Include an event ID for receiver idempotency, a circuit breaker that disables a customer's webhook after days of 100% failure, and an SSRF filter blocking private/metadata IPs (`169.254.169.254`, `10.0.0.0/8`) when customers register webhook URLs.
- **Likely Follow-Up:** *Why is SSRF protection critical for webhooks?* Answer: You are making outbound HTTP requests to user-supplied URLs; without IP allowlisting/blocking, attackers could probe your internal VPC.
- **Common Trap:** Sending webhooks synchronously inside the API request handler or using a single shared queue without per-tenant isolation.
</details>

---

## 13. Practice Problems with Solutions

1. **Problem:** A mobile app fetches a user's profile (`GET /users/1`), their 10 recent orders (`GET /users/1/orders`), and product details for each order (10 `GET /products/:id` calls) over a 100 ms RTT cellular network. How long does sequential REST loading take vs. a single GraphQL or BFF endpoint?
   - **Solution:**
     - Sequential REST: $1 + 1 + 10 = 12$ round trips $\times 100\text{ ms} = 1{,}200\text{ ms}$ (1.2s just in network RTT!). Even parallelizing the 10 product calls still takes 3 sequential hops = $300\text{ ms}$.
     - Single GraphQL / BFF call: **1 round trip = $100\text{ ms}$** (plus internal low-latency gRPC calls inside the data center).

2. **Problem:** Design an idempotency table schema for a `POST /orders` endpoint.
   - **Solution:**
     ```sql
     CREATE TABLE idempotency_keys (
         user_id         BIGINT NOT NULL,
         idempotency_key VARCHAR(64) NOT NULL,
         request_hash    CHAR(64) NOT NULL,
         status          VARCHAR(16) NOT NULL, -- 'IN_PROGRESS' | 'COMPLETED'
         response_code   INT,
         response_body   TEXT,
         created_at      TIMESTAMP NOT NULL DEFAULT NOW(),
         PRIMARY KEY (user_id, idempotency_key)
     );
     ```

---

## 14. Further Reading
- [Stripe Engineering — Designing Robust and Predictable APIs with Idempotency](https://stripe.com/blog/idempotency)
- [gRPC Official Documentation — Core Concepts](https://grpc.io/docs/what-is-grpc/core-concepts/)
- [GraphQL Best Practices — Pagination & Caching](https://graphql.org/learn/best-practices/)

---
**Navigation:** [Previous: Message Queues & Async Processing](./05-message-queues.md) | [Module Index](./README.md) | [Next: Rate Limiting](./07-rate-limiting.md)
