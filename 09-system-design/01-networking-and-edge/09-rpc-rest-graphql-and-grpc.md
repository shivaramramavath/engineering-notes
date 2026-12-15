# RPC, REST, GraphQL & gRPC

> API communication styles trade human-readability and cacheability (REST) against client-driven query flexibility (GraphQL) and strict-contract, binary HTTP/2 performance (gRPC/Protobuf).

| Metadata | Value |
| :--- | :--- |
| **Category** | Networking |
| **Level** | Intermediate |
| **Prerequisites** | [Reverse Proxies & API Gateways](./06-reverse-proxies-and-api-gateways.md) |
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
- **REST (Representational State Transfer):** Resource-oriented HTTP APIs (`GET /orders/123`, `POST /orders`) using standard HTTP verbs, status codes, JSON payloads, and HTTP caching (`Cache-Control`, `ETag`).
- **RPC (Remote Procedure Call):** Action-oriented invocation (`CreateOrder(req)`) that makes calling a remote service look like a local function call.
- **gRPC:** Google's high-performance open-source RPC framework using **Protocol Buffers (Protobuf)** for compact binary serialization and **HTTP/2** for multiplexed streaming, header compression (HPACK), and deadline propagation.
- **GraphQL:** A query language and runtime for APIs (typically a single `POST /graphql` endpoint) where the **client** specifies the exact nested shape of data it wants, eliminating over-fetching and under-fetching across multiple REST calls.

## 2. Intuition & Mental Model
- **Analogy:**
  - *REST:* Ordering from a fixed restaurant menu—easy to cache ("make 500 pre-packaged combo #3s"), universally understood, but you might get fries you didn't want (over-fetching) or have to place 3 separate orders for a full meal (under-fetching).
  - *GraphQL:* A custom buffet/salad bar—you ask for *exact* ingredients in one trip, which is great for mobile clients, *unless* a customer asks for an infinitely nested "salad inside a salad" (query-depth attack).
  - *gRPC:* A high-speed pneumatic tube system between factory floors—strictly typed canisters (Protobuf), zero wasted air, and multiple canisters flying concurrently through one pipe (HTTP/2 multiplexing).
- **Core Invariants:**
  - **Contract vs Flexibility:** Protobuf/gRPC enforces strict compile-time schemas and backward/forward compatibility via field numbers; REST/JSON is loosely coupled; GraphQL shifts selection flexibility to the client at the cost of server-side query complexity analysis.
  - **HTTP Cacheability:** REST `GET` requests are natively cacheable by CDNs, browsers, and reverse proxies; `POST /graphql` and `gRPC` bypass standard HTTP edge caching unless special techniques (GraphQL persisted `GET` queries) are used.

## 3. How It Works Inside

```mermaid
flowchart LR
    C["Client"] -- "REST (JSON / H1-H3)" --> GW["API Gateway"]
    C -- "GraphQL (POST /graphql)" --> GW
    GW -- "gRPC (Protobuf / H2)" --> S1["Order Service"]
    GW -- "DataLoader Batch" --> S2["User Service"]
```

*Legend: Public clients typically speak REST or GraphQL to the API gateway; internal service-to-service calls use gRPC over HTTP/2 for low latency and strict contracts.*

1. **Protobuf Binary Wire Format:** Instead of repeating JSON field names (`"user_id": 12345`) on every message, `.proto` schemas assign integer **field tags** (`1`, `2`, `3`). On the wire, Protobuf encodes `(tag << 3 | wire_type)` + **varint** or length-delimited bytes—shrinking payloads by ~3–5x and parsing ~5–10x faster than JSON (no string scanning or reflection).
2. **HTTP/2 Multiplexing (gRPC):**
   - HTTP/1.1 suffers from **application-layer head-of-line (HOL) blocking**: a browser opens ~6 TCP connections per origin and must wait for request 1 to finish before request 2 uses that connection.
   - HTTP/2 splits requests and responses into binary **frames** tagged with a `Stream ID` over **a single TCP connection**, allowing 100+ concurrent RPCs in flight simultaneously, plus **HPACK** header compression and bidirectional streaming.
   - *Caveat:* HTTP/2 still shares **one TCP connection**, so packet loss triggers **TCP-level HOL blocking** (solved by HTTP/3 over QUIC).
3. **GraphQL N+1 & Query-Depth Attacks:**
   - *N+1 Problem:* Querying `users { orders { items } }` naively runs 1 query for 50 users, then 50 queries for `orders`, then 500 queries for `items`. Solved with **DataLoader** (per-request batching + caching over a single event-loop tick: `SELECT * FROM orders WHERE user_id IN (...)`).
   - *Depth / Complexity Attacks:* Cyclic schemas (`user -> friends -> friends -> ...`) allow a 200-byte query to trigger exponential database work.

## 4. Worked Math / Estimation / Simulation

**1. Serialization Size & Bandwidth (Illustrative Typical Order Payload):**
- **JSON:** `~450 bytes` uncompressed (~180 bytes gzipped). At 100,000 RPS = `45 MB/s` (`360 Mbps`) raw.
- **Protobuf:** `~110 bytes` uncompressed (~90 bytes gzipped). At 100,000 RPS = `11 MB/s` (`88 Mbps`) raw—**~4x smaller** wire size and far lower serialization CPU.

**2. GraphQL Query-Depth Attack Amplification (Verified in `E:\Learning\SD-scratch\networking_part2_math.py`):**
Suppose a GraphQL schema allows nesting `friends` (average branching factor `b = 10` per node) with no depth limit:

| Query Depth (`d`) | Formula (`sum_{i=0}^{d-1} 10^i`) | Total Resolver Invocations | Impact Without DataLoader |
| :--- | :--- | :--- | :--- |
| **1** | `1` | **1** | 1 DB query (~1 ms) |
| **3** | `1 + 10 + 100` | **111** | 111 DB queries (~50 ms) |
| **5** | `1 + ... + 10,000` | **11,111** | 11,111 DB queries (timeout / DB CPU spike) |
| **6** | `1 + ... + 100,000` | **111,111** | **DB connection pool exhaustion / outage** |

## 5. Scaling Behaviour (1x -> 10x -> 100x)
- **1x (10k RPS):** REST/JSON, GraphQL, and gRPC all perform well. Serialization CPU is negligible.
- **10x (100k RPS):**
  - *What saturates first:* JSON `stringify`/`parse` CPU in interpreted languages (Python/Node) for large payloads; GraphQL gateway CPU on query parsing/validation; L4 load balancers pinning long-lived gRPC HTTP/2 connections to uneven pod counts.
  - *Adaptation:* Move internal east-west calls to **gRPC**, enable **GraphQL Persisted Queries** (client sends a SHA-256 hash instead of parsing ASTs on every request, enabling CDN `GET` caching), and use L7 proxy/client-side LB for gRPC.
- **100x (1M RPS):**
  - *What saturates first:* Cross-AZ bandwidth (where Protobuf's 3–4x size reduction saves real money and NIC capacity), HTTP/2 `MAX_CONCURRENT_STREAMS` per connection (typically 100, forcing connection pools of `N` HTTP/2 connections), and GraphQL federation hop amplification.
  - *Adaptation:* Pool multiple HTTP/2 connections per upstream target, enforce strict **gRPC deadlines** (`grpc-timeout`), and pre-compute/materialize hot GraphQL/REST read models into Redis/CDN edge caches.

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **GraphQL Depth / Alias Attack** | Single 1 KB `POST /graphql` query pegs DB CPU to 100% | Deeply nested cyclic query or 500 aliases (`a1: user, a2: user...`) | Enforce **max query depth** (e.g., 5–7), **query cost/complexity budget**, **persisted queries** in prod, and **DataLoader** |
| **gRPC Connection Pinning** | 1 of 10 new autoscaled pods takes 100% of traffic, others sit at 0% | Client opens 1 persistent HTTP/2 connection through an L4 LB; new pods get 0 traffic | Use **L7 load balancing** (Envoy/mesh) or client-side gRPC LB + `MAX_CONNECTION_AGE` (e.g., 5m) to force periodic reconnects |
| **HTTP/2 TCP HOL Blocking** | High tail latency (p99) on lossy mobile networks | All HTTP/2 streams share 1 TCP socket; 1 lost packet stalls all streams | Use **HTTP/3 (QUIC)** at the edge so packet loss only stalls the affected stream |
| **Protobuf Schema Drift** | Old clients crash or silently drop fields | Engineer reuses a deleted `.proto` field number or changes field type | Never reuse tag numbers (`reserved 4, 5;`), only add `optional` fields, lint with `buf breaking` |
| **Missing gRPC Deadlines** | Cascading thread exhaustion during downstream brownout | Default gRPC calls have no timeout (`infinity`) | Require explicit **deadline propagation** at the edge; reject requests with remaining budget `<= 0` |

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **REST + JSON** | Universal tooling, browser-native, CDN-cacheable (`GET`), human-readable | Over/under-fetching, larger payloads, weaker schema enforcement | Public/partner APIs, CRUD services, CDN-heavy read APIs |
| **gRPC + Protobuf** | 3–5x smaller payloads, fast binary parsing, streaming, strict contracts, deadlines | Not natively browser-friendly (needs `gRPC-Web`), hard to `curl`/debug, bypasses HTTP caches | Internal microservice-to-microservice RPC, mobile-to-BFF with strict bandwidth |
| **GraphQL** | Zero over-fetching, strong typed schema, ideal for diverse mobile/web UIs | N+1 risk, DoS via complex queries, breaks standard HTTP caching | BFF (Backend-for-Frontend) aggregating multiple services for rich UIs |
| **tRPC / ConnectRPC** | End-to-end TypeScript inference (tRPC) or Protobuf-over-HTTP/1.1+2+curl-friendly (Connect) | tRPC couples client/server to TypeScript | Monorepo full-stack TS apps (tRPC) or browser+server Protobuf (Connect) |

## 8. When to Use (and When NOT to Use)
- **Use REST** for public/external developer APIs and cacheable read endpoints.
- **Use gRPC** for internal **east-west** microservice communication, high-throughput streaming, and polyglot backends.
- **Use GraphQL** as a **BFF (Backend-for-Frontend)** layer when mobile/web clients need flexible projections across many domain entities.
- **Do NOT use GraphQL** for simple 1:1 CRUD APIs, bulk file/binary transfers, or untrusted public APIs without persisted queries & cost limits.
- **Do NOT use gRPC** directly from browsers without a `gRPC-Web` / `Connect` proxy, or when CDN edge caching of responses is a primary scaling lever.

## 9. Interview Questions

<details>
<summary>1. [Basic] Why is gRPC typically faster than REST over JSON for microservice-to-microservice calls?</summary>

- **Concise Answer:** Two reasons: (1) **Protobuf** encodes data as compact binary using integer field tags instead of repeating string keys, reducing payload size (~3–5x) and CPU parsing cost; (2) **HTTP/2** multiplexes many concurrent RPCs over a single persistent TCP connection with HPACK header compression, avoiding TCP/TLS handshake overhead and HTTP/1.1 HOL blocking.
- **Go Deeper:** gRPC also propagates **deadlines** natively via `grpc-timeout`, preventing wasted work on already-timed-out requests.
- **Common Trap:** Saying "HTTP/2 has zero head-of-line blocking"—it eliminates *HTTP-layer* HOL blocking, but still has *TCP-layer* HOL blocking on packet loss.
</details>

<details>
<summary>2. [Intermediate] Explain the GraphQL N+1 problem and how DataLoader solves it.</summary>

- **Concise Answer:** Resolving a list of `N` parents where each child resolver independently queries the DB executes `1 + N` queries. **DataLoader** collects all child IDs requested during a single event-loop tick and dispatches **one batched query** (`WHERE id IN (...)`), then caches results per-request to deduplicate repeated IDs.
- **Go Deeper:** DataLoader must be instantiated **per-request** (not globally!) so users never leak cached private data across requests.
- **Common Trap:** Trying to solve N+1 by writing a giant SQL `JOIN` inside every resolver—it breaks GraphQL's modular resolver tree and causes Cartesian row explosions on 1-to-many relations.
</details>

<details>
<summary>3. [Intermediate] How do you protect a public GraphQL endpoint from malicious or accidental DoS queries?</summary>

- **Concise Answer:** Use four defenses: (1) **Query depth limiting** (e.g., max depth 5–7), (2) **Query cost/complexity analysis** (assign weights to list fields and reject queries exceeding a budget before execution), (3) **Persisted Queries** in production (allowlist pre-approved query hashes only), and (4) **Timeouts + rate limiting by cost**, not just by HTTP request count.
- **Go Deeper:** Watch out for **field aliases** (`a1: users, a2: users...`) which bypass depth limits while multiplying work horizontally—cost analysis catches this.
- **Common Trap:** Relying on standard API gateway RPS rate limits (`100 req/min`)—one expensive GraphQL query can equal 10,000 REST calls.
</details>

<details>
<summary>4. [Advanced] You autoscale a gRPC service from 2 pods to 20 pods during a spike, but the 18 new pods receive almost zero traffic. Why?</summary>

- **Concise Answer:** Because gRPC uses **long-lived HTTP/2 connections**. Existing clients keep multiplexing all new RPCs onto their already-open TCP connections to the original 2 pods.
- **Go Deeper:** Fix it by (a) using **L7 load balancing** (Envoy / service mesh) that balances *per-RPC*, (b) enabling **client-side gRPC load balancing** with DNS/xDS updates, and (c) setting `MAX_CONNECTION_AGE` (e.g., 5 minutes + jitter) on the gRPC server so clients periodically reconnect and discover new pods.
- **Common Trap:** Blaming Kubernetes readiness probes—the new pods *are* ready, clients just never open new TCP connections to them.
</details>

<details>
<summary>5. [Advanced] How do you evolve a Protobuf schema safely without breaking deployed mobile clients?</summary>

- **Concise Answer:** Never change or reuse existing **field numbers** (`tag`), never change a field's wire type incompatibly, and reserve deleted tag numbers/names (`reserved 4; reserved "old_name";`). New fields are ignored by older clients and default to zero-values on newer servers reading old payloads.
- **Go Deeper:** Automate checks in CI with tools like `buf breaking` before merging `.proto` changes.
- **Common Trap:** Treating `.proto` field *names* as the wire identifier—renaming a field is wire-safe in Protobuf (though it breaks JSON mapping), whereas renumbering a field silently corrupts data.
</details>

## 10. Further Reading
- [gRPC Core Concepts & Deadlines](https://grpc.io/docs/what-is-grpc/core-concepts/)
- [Protocol Buffers Encoding Guide](https://protobuf.dev/programming-guides/encoding/)
- [GraphQL Best Practices — Caching, Pagination & Security](https://graphql.org/learn/best-practices/)

---

**Navigation:** [Prev: WebSockets, SSE & Long Polling](./08-websockets-sse-and-long-polling.md) | [Module Index](./README.md) | [Next: API Design, Pagination, Versioning & Idempotency](./10-api-design-pagination-versioning-idempotency.md)
