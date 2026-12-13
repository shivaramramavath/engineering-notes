# REST vs gRPC vs GraphQL Overview

> **Summary:** REST uses resource-oriented HTTP/JSON semantics for broad interoperability, GraphQL uses a typed query language to eliminate over/under-fetching on complex UIs, and gRPC uses HTTP/2 + binary Protobuf for high-throughput, low-latency microservice communication.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Computer Networks |
| **Level** | Intermediate |
| **Prerequisites** | [HTTP Evolution](./00-http-evolution.md), [HTTP Methods & Headers](./01-http-methods-status-codes-headers-cookies-caching.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 20–30 min |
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
API communication paradigms sit at the top of the application layer (typically over HTTP/1.1, HTTP/2, or HTTP/3):
1. **REST (Representational State Transfer):** An architectural style modeling entities as **resources** (`/users/42`) manipulated via standard HTTP verbs (`GET`, `POST`, `PUT`, `DELETE`) and usually serialized as **JSON**.
2. **gRPC (Google Remote Procedure Call):** A high-performance RPC framework built on **HTTP/2** and **Protocol Buffers (Protobuf)** binary serialization, supporting unary calls and bidirectional streaming.
3. **GraphQL:** A strongly typed **query language** and runtime where clients send a single query (usually `POST /graphql`) specifying the exact fields and nested relations they need.

---

## 2. Why It Exists
- **REST** became the web's default because it leverages native HTTP caching, status codes, and human-readable JSON—but complex mobile screens often suffer from **over-fetching** (receiving 50 unused fields) and **under-fetching** (making 4 sequential round trips: `/user` -> `/orders` -> `/items`).
- **GraphQL** was created (at Meta) so frontend/mobile clients can fetch an exact graph of nested data in **one request**.
- **gRPC** was created (at Google) for internal **service-to-service** calls where JSON parsing is too slow, HTTP/1.1 connection overhead is too high, and strict cross-language contracts + streaming are needed.

---

## 3. Intuition & Analogy
- **REST:** Ordering from a **fixed restaurant menu**—you order Combo #1 (`/users/1`) and Combo #2 (`/orders?user=1`); you get everything in the combo even if you only wanted the fries.
- **GraphQL:** A **customizable salad bar**—you hand over one slip listing the exact ingredients (`user { name, orders(last: 3) { total } }`) and get back one bowl with nothing extra.
- **gRPC:** A **pneumatic tube system inside a factory**—standardized, tightly sealed binary capsules (`Protobuf`) shooting at high speed over multiplexed rails (`HTTP/2`), unreadable by humans without the blueprint (`.proto` file), but ultra-fast for machines.

---

## 4. How It Works

### Wire & Request Pattern Comparison
```mermaid
flowchart LR
    subgraph REST["REST (Resource URLs + JSON)"]
        RC["Client"] -- "GET /users/1\nGET /users/1/orders" --> RS["REST API (HTTP/1.1 or 2)"]
    end

    subgraph GQL["GraphQL (Single Endpoint + Exact Fields)"]
        GC["Client"] -- "POST /graphql\n{ user(id:1) { name orders { id } } }" --> GS["GraphQL Resolver"]
    end

    subgraph GRPC["gRPC (HTTP/2 + Binary Protobuf)"]
        CC["Service A"] -- "HTTP/2 POST /UserService/GetUser\n[Binary Protobuf]" --> CS["Service B"]
    end
```

### Key Mechanics
1. **REST:** Uses HTTP semantics directly—`GET` responses are trivially cached by browsers and CDNs via `Cache-Control` and `ETag`; errors map to `4xx`/`5xx` status codes.
2. **GraphQL:** Exposes a single endpoint (`POST /graphql`) backed by a strongly typed **Schema (SDL)**. Queries read data, **Mutations** modify data, and **Subscriptions** (usually over WebSockets) push real-time updates.
3. **gRPC:** Developers define services and messages in `.proto` files and compile strongly typed client/server stubs in Go, Java, Python, Rust, etc. Runs over **HTTP/2** for multiplexed streaming, header compression (HPACK), and deadlines/cancellation propagation.

---

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **Over-fetching / Under-fetching** | Receiving more JSON fields than needed, or needing multiple REST round trips to assemble one view. |
| **Protocol Buffers (Protobuf)** | Binary serialization format using numeric field tags instead of repeating string key names. |
| **SDL (Schema Definition Language)** | GraphQL's strongly typed contract defining types, queries, and mutations. |
| **N+1 Problem (GraphQL)** | Naive nested resolvers firing 1 query for a list of $N$ parents + $N$ separate DB queries for children (solved with **DataLoader** batching). |
| **gRPC-Web** | Proxy/translation layer required because browsers cannot natively control raw HTTP/2 trailers required by gRPC. |

---

## 6. Worked Example / Numerical

**Scenario:** Compare payload size for transferring 1,000 records of `{ "user_id": 1042, "is_active": true, "score": 98.5 }`:
1. **JSON (REST/GraphQL):**
   - Each record as compact JSON = `{"user_id":1042,"is_active":true,"score":98.5}` = **43 bytes**.
   - 1,000 records $\approx$ **43,000 bytes (~43 KB)** uncompressed (repeats `"user_id"`, `"is_active"`, `"score"` 1,000 times).
2. **Protobuf (gRPC):**
   - Field names are replaced by 1-byte field tags (`1`, `2`, `3`) + varint/fixed encoding:
     - `user_id` (tag 1 + varint 1042) = `1 + 2 = 3 B`
     - `is_active` (tag 2 + 1 B bool) = `1 + 1 = 2 B`
     - `score` (tag 3 + 4 B float) = `1 + 4 = 5 B`
     - Record wrapper = `~12 B` per record $\times 1,000 \approx$ **12,000 bytes (~12 KB)** (~72% smaller before compression, and ~5–10x faster to parse without string scanning).

---

## 7. Advantages, Disadvantages & Trade-Offs

| Paradigm | Advantages | Disadvantages / Trade-Offs |
| :--- | :--- | :--- |
| **REST** | Universal browser/CDN caching (`GET`), simple debugging, loose coupling, massive ecosystem. | Over/under-fetching on complex UIs; no built-in schema without OpenAPI; versioning headaches (`/v1`, `/v2`). |
| **GraphQL** | Zero over/under-fetching; single round trip; strongly typed schema; great for multi-platform UIs. | Breaks standard HTTP/CDN caching (`POST`); N+1 DB query risk; complex rate limiting (query depth/cost). |
| **gRPC** | Smallest payloads (Protobuf); fastest serialization; HTTP/2 streaming; strict `.proto` codegen. | Not human-readable; poor native browser support (needs `grpc-web` proxy); harder ad-hoc `curl` testing. |

---

## 8. Comparison Table

| Feature | REST | GraphQL | gRPC |
| :--- | :--- | :--- | :--- |
| **Transport** | HTTP/1.1, 2, or 3 | Usually HTTP (`POST`) + WS | **HTTP/2** (mandatory) |
| **Payload Format** | JSON (text) | JSON (text) | **Protobuf (binary)** |
| **Contract / Schema** | Optional (OpenAPI) | **Mandatory** (GraphQL SDL) | **Mandatory** (`.proto`) |
| **Browser Support** | Native | Native | Requires `grpc-web` proxy |
| **HTTP/CDN Caching** | **Built-in (`GET`)** | Hard (usually `POST`) | Hard (binary `POST`) |
| **Streaming** | Via SSE / WS | Subscriptions (WS) | **Native 4 streaming modes** |
| **Best Fit** | Public APIs, CRUD | Mobile/web BFFs, complex graphs | **Internal microservices** |

---

## 9. Real-World Usage
- **Hybrid Architecture (Very Common):** Public external APIs use **REST**; mobile/web frontends talk to a Backend-for-Frontend (BFF) via **GraphQL**; and internal microservices behind the API gateway communicate via **gRPC**.
- **gRPC in Infrastructure:** Kubernetes, Envoy, etcd, and TensorFlow Serving use gRPC extensively for control-plane and data-plane RPCs.

---

## 10. Common Misconceptions
- **"GraphQL replaces the database or only works with graph databases."** False. GraphQL is an *API query layer*; resolvers can fetch from PostgreSQL, REST APIs, Redis, or anything else.
- **"gRPC is always better than REST."** False. For public browser-facing APIs that benefit from CDN caching (`GET` + `Cache-Control`) and easy developer onboarding, REST is usually superior.
- **"GraphQL queries cannot be cached."** They can—via client-side normalized caches (Apollo/Relay) or **Persisted Queries** (converting `GET /graphql?hash=...`), though it requires extra tooling compared to REST.

---

## 11. Quick Revision
- **REST:** Resource URLs + HTTP verbs (`GET`/`POST`/`PUT`/`DELETE`) + JSON; best for public APIs and HTTP/CDN caching.
- **GraphQL:** Single endpoint (`POST /graphql`) + typed SDL; solves over/under-fetching for mobile/web UIs, but loses native HTTP caching and needs DataLoader against N+1 queries.
- **gRPC:** Binary **Protobuf** over **HTTP/2**; smallest payloads, fastest parsing, 4 streaming modes, ideal for internal microservices (needs `grpc-web` for browsers).
- **1-Minute Spoken Interview Answer:** "REST, GraphQL, and gRPC solve different API problems. REST models resources via standard HTTP verbs and JSON, making it ideal for public APIs because it leverages built-in HTTP status codes and CDN caching—though complex UIs can suffer from over-fetching or multiple round trips. GraphQL solves that by letting clients request exact nested fields from a strongly typed schema in one request, making it great for mobile and web BFFs, at the cost of losing native HTTP caching and needing DataLoader to avoid N+1 database queries. gRPC uses binary Protocol Buffers over HTTP/2 with strict `.proto` contracts and native bidirectional streaming, making it the fastest choice for internal microservice-to-microservice communication, though browsers require a gRPC-Web proxy."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What are over-fetching and under-fetching in REST, and how does GraphQL solve them?</summary>

- **Concise Answer (2–5 sentences):** **Over-fetching** happens when a REST endpoint returns an entire object (e.g., 30 user fields) when the UI only needs `name` and `avatar`. **Under-fetching** happens when one endpoint doesn't return related data, forcing the client to make multiple sequential requests (`/users/1`, then `/users/1/posts`). GraphQL solves both by letting the client specify the exact nested fields in a single query.
- **Go Deeper:** In REST, teams sometimes mitigate this with sparse fieldsets (`?fields=name,avatar`) or BFF endpoints, whereas GraphQL makes it a first-class feature.
- **Likely Follow-Up:** Does GraphQL reduce backend database work automatically? (No—unless resolvers inspect the requested AST, the backend might still fetch full rows.)
- **Common Trap:** Thinking GraphQL automatically optimizes SQL queries without resolver engineering.
</details>

<details>
<summary>2. [Basic] Why is gRPC typically faster than REST over JSON?</summary>

- **Concise Answer (2–5 sentences):** First, gRPC uses **Protobuf**, a compact binary format that replaces repeated JSON key strings with tiny numeric field tags, shrinking payloads and eliminating expensive text parsing. Second, gRPC runs over **HTTP/2**, using a single multiplexed TCP connection with HPACK header compression instead of opening multiple HTTP/1.1 connections.
- **Go Deeper:** Strongly typed generated stubs also avoid runtime reflection/JSON schema validation overhead.
- **Likely Follow-Up:** What are the four communication patterns gRPC supports? (Unary, Server Streaming, Client Streaming, Bidirectional Streaming.)
- **Common Trap:** Attributing gRPC's speed *only* to HTTP/2 (REST can also run over HTTP/2—Protobuf binary serialization is a huge part of the win).
</details>

<details>
<summary>3. [Intermediate] Why doesn't GraphQL work out-of-the-box with CDN/HTTP caching like REST?</summary>

- **Concise Answer (2–5 sentences):** Standard HTTP caches (browsers, CDNs like Cloudflare) cache `GET` responses keyed by URL. Because GraphQL sends queries in the request body of `POST /graphql`, CDNs treat `POST` as non-cacheable mutations and cannot distinguish two different queries hitting the same URL.
- **Go Deeper:** Teams work around this using **Automatic Persisted Queries (APQ)**, sending a SHA-256 hash of the query in a `GET /graphql?extensions=...` request so CDNs can cache by URL.
- **Likely Follow-Up:** How do GraphQL clients cache data locally instead? (Normalized in-memory object caches keyed by `__typename` + `id`, as in Apollo Client or Relay.)
- **Common Trap:** Saying GraphQL *cannot* be cached at all.
</details>

<details>
<summary>4. [Intermediate] What is the N+1 problem in GraphQL, and how does DataLoader fix it?</summary>

- **Concise Answer (2–5 sentences):** If a GraphQL query asks for 50 posts and each post's `author`, a naive `Post.author` resolver executes 1 query for the 50 posts and then **50 separate** `SELECT * FROM users WHERE id = ?` queries. **DataLoader** fixes this by batching all `authorId` requests within a single event-loop tick into one `WHERE id IN (...)` query and caching per-request results.
- **Go Deeper:** REST endpoints usually avoid N+1 by writing a single SQL `JOIN` for that specific route, whereas GraphQL's composable field resolvers execute independently.
- **Likely Follow-Up:** Should a DataLoader instance be shared globally across all users? (No—create a fresh DataLoader per HTTP request so user A's private data isn't cached for user B.)
- **Common Trap:** Sharing a single global DataLoader across requests (security/data-leak bug).
</details>

<details>
<summary>5. [Intermediate] Why can't browsers call a standard gRPC server directly?</summary>

- **Concise Answer (2–5 sentences):** Native gRPC relies on HTTP/2 **trailers** (headers sent at the end of a response to convey `grpc-status` and `grpc-message`) and low-level HTTP/2 framing control that browser `fetch()` and `XMLHttpRequest` APIs do not expose. Browsers must use **gRPC-Web**, which translates requests through a proxy (like Envoy) into standard gRPC.
- **Go Deeper:** gRPC-Web supports unary and server-streaming calls in browsers, though full client/bidirectional streaming over HTTP/2 still faces browser limitations.
- **Likely Follow-Up:** What proxy is most commonly used to bridge gRPC-Web to gRPC? (Envoy Proxy.)
- **Common Trap:** Assuming any HTTP/2-capable browser can speak raw gRPC natively.
</details>

<details>
<summary>6. [Intermediate] How does Protobuf maintain backward and forward compatibility without breaking clients?</summary>

- **Concise Answer (2–5 sentences):** Protobuf identifies fields by **numeric tags** (`1`, `2`, `3`) rather than field names. As long as you never reuse a deleted tag number or change a field's wire type, old clients safely ignore unknown new tags, and new servers use default values for missing old tags.
- **Go Deeper:** Best practice is to mark deleted field numbers with `reserved 4, 5;` in the `.proto` file so future developers never accidentally reassign them.
- **Likely Follow-Up:** Can you rename a field in `.proto` without breaking binary compatibility? (Yes—only the numeric tag goes on the wire, though JSON mapping would change.)
- **Common Trap:** Reusing a previously deleted field tag number for a new field of a different type.
</details>

<details>
<summary>7. [Advanced] What security risks are unique to GraphQL compared to REST, and how do you mitigate them?</summary>

- **Concise Answer (2–5 sentences):** Because GraphQL lets clients construct arbitrary nested queries, an attacker can send a deeply nested cyclical query (e.g., `user { friends { friends { ... } } }`) to exhaust CPU/DB resources in a single HTTP request. Mitigations include **query depth limiting**, **query complexity/cost analysis**, **disabled introspection in production**, and **persisted queries**.
- **Go Deeper:** Standard HTTP rate limiting (e.g., 100 req/min) fails for GraphQL because 1 giant query can cost as much as 10,000 REST calls; rate limiting must be weighted by query cost.
- **Likely Follow-Up:** What is batching attack in GraphQL? (Sending an array of 1,000 login mutations in one `POST` to bypass per-request brute-force limits.)
- **Common Trap:** Relying solely on HTTP request-count rate limiting for a GraphQL endpoint.
</details>

<details>
<summary>8. [Advanced] How does gRPC propagate timeouts/deadlines across a microservice call chain?</summary>

- **Concise Answer (2–5 sentences):** gRPC embeds a `grpc-timeout` header in HTTP/2 requests representing the remaining deadline. When Service A calls Service B with a 500 ms deadline and Service B calls Service C after 200 ms, Service B automatically forwards the remaining 300 ms deadline; if the deadline expires, HTTP/2 sends a `RST_STREAM` cancellation across the whole tree to stop wasted work.
- **Go Deeper:** Propagating deadlines prevents cascading failures ("retry storms" and zombie work) when an upstream client has already disconnected.
- **Likely Follow-Up:** What is the difference between a timeout and a deadline? (A timeout is a relative duration for one hop; a deadline is an absolute wall-clock cutoff shared across the entire distributed trace.)
- **Common Trap:** Setting independent static timeouts on every hop without propagating the caller's remaining deadline.
</details>

---

## 13. Practice Problems with Solutions

1. **Problem:** Design the APIs for an e-commerce platform with: (a) a public partner webhook/CRUD API, (b) a mobile app home screen needing user profile, cart count, and top 5 recommended items, and (c) an internal fraud-scoring service called on every checkout. Choose REST, GraphQL, or gRPC for each and justify.
   - **Solution:**
     - **(a) Public Partner API:** **REST** — universal HTTP/JSON tooling, easy OpenAPI docs, standard HTTP caching and status codes.
     - **(b) Mobile App Home Screen:** **GraphQL (BFF)** — fetches profile, cart, and recommendations in 1 round trip with zero over-fetching over cellular networks.
     - **(c) Internal Fraud-Scoring Service:** **gRPC** — low-latency binary Protobuf over HTTP/2 with strict `.proto` contracts and deadline propagation.

2. **Problem:** A GraphQL query fetches 20 `Orders`, and each `Order` has a `customer` field. Without DataLoader, how many SQL queries run? With DataLoader, how many run?
   - **Solution:**
     - **Without DataLoader:** $1 + 20 = \mathbf{21}$ SQL queries (1 for orders, 20 individual lookups for customers).
     - **With DataLoader:** $\mathbf{2}$ SQL queries (1 for orders, 1 batched `SELECT * FROM customers WHERE id IN (...)`).

---

## 14. Further Reading
- [gRPC Official Documentation](https://grpc.io/docs/what-is-grpc/introduction/)
- [GraphQL Official Specification & Learn](https://graphql.org/learn/)
- [RFC 9110: HTTP Semantics (IETF)](https://www.rfc-editor.org/rfc/rfc9110)

---
**Navigation:** [Previous: WebSockets & Server-Sent Events (SSE)](./06-websockets-and-sse.md) | [Module Index](./README.md) | [Next: CDN, Proxies & Reverse Proxies](./08-cdn-proxies-and-reverse-proxies.md)
