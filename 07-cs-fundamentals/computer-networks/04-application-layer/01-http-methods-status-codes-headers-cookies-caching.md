# HTTP Methods, Status Codes, Headers, Cookies & Caching (RFC 9110)

> **Summary:** RFC 9110 defines the shared semantics of HTTP across all versions—standardizing request methods (safe/idempotent), status codes, metadata headers, stateless session cookies, and conditional/time-based caching.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Computer Networks |
| **Level** | Beginner / Intermediate |
| **Prerequisites** | [HTTP Evolution](./00-http-evolution.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 25–35 min |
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
**RFC 9110 (HTTP Semantics)** decouples *what* an HTTP message means from *how* it is serialized on the wire (HTTP/1.1, HTTP/2, or HTTP/3). It defines five core building blocks:
1. **Methods:** Verbs indicating the desired action on a target resource (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`, `HEAD`, `OPTIONS`).
2. **Status Codes:** Three-digit integers (`1xx`–`5xx`) communicating the outcome of a request.
3. **Headers:** Key-value metadata controlling content negotiation, authentication, routing, and security.
4. **Cookies (RFC 6265):** Server-issued state tokens stored by the browser and sent back on matching requests (`Set-Cookie` / `Cookie`).
5. **Caching (RFC 9111):** Rules allowing browsers and CDNs to reuse stored responses (`Cache-Control`, `ETag`, `If-None-Match`).

---

## 2. Why It Exists
HTTP is **stateless** by design—each request contains all information needed to understand it, which makes horizontal scaling easy. However, real applications need:
- **Predictable retry behavior:** Knowing which requests can be safely retried after a network timeout (**idempotency**).
- **Session continuity:** Remembering logged-in users or shopping carts across stateless requests (**cookies**).
- **Bandwidth and latency reduction:** Avoiding re-downloading unchanged assets (**caching** and **revalidation**).

---

## 3. Intuition & Analogy
Think of HTTP as mailing standardized forms to a government office:
- **Method:** The form type ("Read record" = `GET`, "Submit new application" = `POST`, "Replace entire address" = `PUT`).
- **Status Code:** The stamped reply (`200` Approved, `404` File not found, `503` Office closed temporarily).
- **Headers:** Routing slips and instructions on the envelope (`Accept: application/json`, `Authorization: Bearer ...`).
- **Cookie:** A numbered claim ticket stapled to your future letters so the clerk remembers your case.
- **Caching (`ETag`):** Keeping a photocopy of your birth certificate (`v1`) and asking the clerk, "Has anything changed since `v1`?" If not (`304 Not Modified`), you save printing and postage.

---

## 4. How It Works

### HTTP Caching & Conditional Revalidation Flow
```mermaid
sequenceDiagram
    participant C as Client (Browser)
    participant S as Origin / CDN

    C->>S: GET /app.js
    S-->>C: 200 OK | Cache-Control: max-age=60 | ETag: "v1" | [body]
    Note over C: t=0..60s: Fresh! Serve from local cache (0 network RTT)

    Note over C: t=65s: Expired (stale). Revalidate!
    C->>S: GET /app.js | If-None-Match: "v1"
    alt Resource unchanged
        S-->>C: 304 Not Modified | Cache-Control: max-age=60 (No body!)
    else Resource updated
        S-->>C: 200 OK | ETag: "v2" | [new body]
    end
```

### 1. HTTP Methods (RFC 9110)
- **Safe:** Does not alter server state (read-only).
- **Idempotent:** Calling it 1 time or $N$ times produces the **same server state** (though responses like `404` on a second `DELETE` may differ).

| Method | Safe? | Idempotent? | Cacheable? | Typical Use |
| :--- | :---: | :---: | :---: | :--- |
| `GET` | Yes | Yes | Yes | Retrieve a resource |
| `HEAD` | Yes | Yes | Yes | Retrieve headers only (check size/existence) |
| `OPTIONS` | Yes | Yes | No | Discover allowed methods / CORS preflight |
| `PUT` | No | Yes | No | Create or **fully replace** a resource at known URI |
| `DELETE` | No | Yes | No | Remove a resource |
| `POST` | No | No | Only with explicit headers | Create a sub-resource or trigger non-idempotent action |
| `PATCH` | No | Depends (usually No) | No | Partial update to a resource |

### 2. Status Code Classes (RFC 9110)
- **`1xx` (Informational):** `100 Continue`, `101 Switching Protocols` (WebSocket), `103 Early Hints`.
- **`2xx` (Success):** `200 OK`, `201 Created`, `204 No Content`.
- **`3xx` (Redirection):** `301 Moved Permanently` (may change POST->GET), `302 Found`, `304 Not Modified`, `307 Temporary Redirect` / `308 Permanent Redirect` (strictly preserve method & body).
- **`4xx` (Client Error):** `400 Bad Request`, `401 Unauthorized` (actually *unauthenticated*), `403 Forbidden` (authenticated but lacks permission), `404 Not Found`, `409 Conflict`, `429 Too Many Requests`.
- **`5xx` (Server Error):** `500 Internal Server Error`, `502 Bad Gateway` (upstream returned invalid response), `503 Service Unavailable`, `504 Gateway Timeout`.

### 3. Cookies & Security Flags (RFC 6265)
```http
Set-Cookie: sid=abc123; HttpOnly; Secure; SameSite=Lax; Path=/; Max-Age=3600
```
- **`HttpOnly`:** Blocks JavaScript (`document.cookie`) from reading the cookie (mitigates XSS token theft).
- **`Secure`:** Browser sends cookie only over HTTPS.
- **`SameSite`:** Controls cross-site sending to mitigate CSRF (`Strict`, `Lax` [modern default], `None; Secure`).

### 4. Caching Directives (RFC 9111)
- `Cache-Control: public, max-age=3600`: Any cache (CDN/browser) may reuse for 1 hour.
- `Cache-Control: private, max-age=600`: Only the user's browser may cache, not shared CDNs.
- `Cache-Control: no-cache`: **May store**, but *must* revalidate with origin (`ETag` / `Last-Modified`) before every reuse.
- `Cache-Control: no-store`: **Never store** in any cache (sensitive banking/PII data).

---

## 5. Key Terms

| Term | Definition |
| :--- | :--- |
| **Safe Method** | An HTTP method (`GET`, `HEAD`, `OPTIONS`) that does not modify server state. |
| **Idempotency** | Property where repeating the same request produces the same resulting server state as executing it once. |
| **ETag (Entity Tag)** | An opaque version identifier (hash/revision) of a resource used for conditional requests (`If-None-Match`). |
| **Content Negotiation** | Selecting the best representation (JSON vs XML, gzip vs br) via `Accept` and `Accept-Encoding` headers. |
| **CORS Preflight** | An automatic `OPTIONS` request sent by browsers before non-simple cross-origin requests. |
| **`no-cache` vs `no-store`** | `no-cache` allows storage with mandatory revalidation; `no-store` forbids writing to disk/memory cache. |

---

## 6. Worked Example / Numerical

**Scenario:** A 2 MB JavaScript bundle (`app.js`) is served with `Cache-Control: max-age=300` and `ETag: "8f3a"`. A user loads the page at `t = 0s`, reloads at `t = 120s`, and reloads again at `t = 350s` (file unchanged on server). Calculate bandwidth transferred:
1. **`t = 0s` (Cache Miss):** Browser fetches `app.js` -> `200 OK`, transfers `2,000,000 B` + ~300 B headers.
2. **`t = 120s` (Fresh Cache Hit):** `120s < 300s` (`max-age`). Browser serves directly from local cache. Network bytes = `0 B`, network latency = `0 ms`.
3. **`t = 350s` (Stale -> Conditional Revalidation):** `350s > 300s`. Browser sends `GET /app.js` with `If-None-Match: "8f3a"`. Server compares ETag, sees no change, and replies `304 Not Modified` with **no body** (~250 B headers).
- **Total saved across 3 loads:** Instead of `6 MB`, only `~2 MB + 550 B` was transferred (~66.6% bandwidth reduction).

---

## 7. Advantages, Disadvantages & Trade-Offs

- **Aggressive `max-age` (e.g., `max-age=31536000, immutable`):** Eliminates revalidation RTTs, *but* requires content-hashed filenames (`app.9a2f.js`) so updates are not stuck in stale caches.
- **Stateless Bearer Tokens (`Authorization`) vs Cookies:** Cookies are sent automatically by browsers (convenient, requires CSRF protection via `SameSite`); Bearer tokens require explicit JS headers (immune to CSRF, vulnerable to XSS if stored in `localStorage`).
- **PUT vs PATCH:** `PUT` is naturally idempotent (full replacement) and safe to retry on network failure, whereas `PATCH` saves bandwidth for partial edits but is harder to make idempotent (e.g., `{"op": "increment"}` is not idempotent).

---

## 8. Comparison Table

| Directive / Header | Stored in Cache? | Revalidates Before Use? | Shared CDN Allowed? | Best For |
| :--- | :---: | :---: | :---: | :--- |
| `public, max-age=31536000, immutable` | Yes | Never (until expiry) | Yes | Versioned/hashed static assets |
| `public, max-age=60` | Yes | After 60s | Yes | Semi-static API responses |
| `no-cache` | Yes | **Every time** | Yes (if `public`) | HTML entrypoints (`index.html`) |
| `private, max-age=300` | Browser only | After 300s | **No** | User-specific non-sensitive data |
| `no-store` | **Never** | N/A | **No** | Banking, auth tokens, PII |

---

## 9. Real-World Usage
- **SPA Deployments (React/Vite/Next.js):** `index.html` is served with `Cache-Control: no-cache` so users always check for the latest release, while hashed assets (`/assets/main.4b1c.js`) use `Cache-Control: public, max-age=31536000, immutable`.
- **Optimistic Concurrency Control:** APIs use `ETag` with `If-Match` on `PUT`/`PATCH` requests to prevent lost updates (returning `412 Precondition Failed` if another user modified the record).
- **API Gateways & Rate Limiting:** Return `429 Too Many Requests` with a `Retry-After` header.

---

## 10. Common Misconceptions
- **"`Cache-Control: no-cache` means do not cache."** False. `no-cache` means "you *may* cache it, but you must revalidate with the server before serving it." `no-store` is what prevents caching altogether.
- **"`401 Unauthorized` means lack of authorization."** Historically misnamed; in RFC 9110, `401` means *unauthenticated* (missing/invalid credentials), while `403 Forbidden` means *unauthorized* (authenticated, but lacks permission).
- **"`PUT` is for updating and `POST` is for creating."** Not strictly true. `PUT` creates or replaces a resource at a *client-known* URI idempotently; `POST` submits data to a collection/processor where the server assigns the URI or performs non-idempotent work.
- **"Idempotent means safe."** False. `DELETE` is idempotent (deleting `/users/5` twice leaves `/users/5` deleted), but it is definitely *not* safe (it mutates state).

---

## 11. Quick Revision
- **RFC 9110** defines HTTP Semantics (methods, status codes, headers) independently of HTTP/1.1, HTTP/2, or HTTP/3.
- **Safe** = read-only (`GET`, `HEAD`, `OPTIONS`); **Idempotent** = same server state on repeat (`GET`, `HEAD`, `PUT`, `DELETE`).
- **`307`/`308`** preserve HTTP method and body on redirect; `301`/`302` historically allow changing `POST` to `GET`.
- **`401`** = unauthenticated; **`403`** = forbidden (insufficient permissions); **`502`** = bad upstream response; **`504`** = upstream timeout.
- **Cookies:** Always pair `HttpOnly`, `Secure`, and `SameSite=Lax/Strict` for session cookies.
- **Caching:** `no-cache` = store + revalidate via `ETag`/`If-None-Match` (`304`); `no-store` = never store.
- **1-Minute Spoken Interview Answer:** "RFC 9110 standardizes HTTP semantics across HTTP/1.1, HTTP/2, and HTTP/3. Methods are classified by safety and idempotency: GET and HEAD are safe and idempotent; PUT and DELETE are not safe because they mutate state, but they are idempotent because repeating them yields the same final state; POST is neither. Status codes communicate outcomes—notably 401 means unauthenticated whereas 403 means authenticated but forbidden, and 307/308 preserve the original method unlike 301/302. For state, cookies use HttpOnly to block XSS access, Secure for HTTPS-only transport, and SameSite to mitigate CSRF. Finally, HTTP caching uses Cache-Control—where `no-cache` still stores the response and revalidates via ETag and `If-None-Match` for a lightweight 304 Not Modified, whereas `no-store` forbids caching entirely."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is the difference between Safe and Idempotent HTTP methods?</summary>

- **Concise Answer (2–5 sentences):** A **safe** method (`GET`, `HEAD`, `OPTIONS`) does not alter server state—it is read-only. An **idempotent** method (`GET`, `PUT`, `DELETE`) produces the same final server state whether executed once or multiple times. All safe methods are idempotent, but not all idempotent methods are safe (e.g., `DELETE` mutates state).
- **Go Deeper:** Idempotency matters for network reliability: if a client times out waiting for a `PUT` response, a proxy or client can safely retry it, whereas retrying a `POST` payment could double-charge unless an `Idempotency-Key` header is used.
- **Likely Follow-Up:** Does idempotent mean the HTTP status code must be identical on retry? (No—the first `DELETE` may return `200`/`204` and the second `404`, yet the server state is identical.)
- **Common Trap:** Confusing "idempotent" with "returns the exact same response body/status every time."
</details>

<details>
<summary>2. [Basic] Distinguish between HTTP 401 Unauthorized and 403 Forbidden.</summary>

- **Concise Answer (2–5 sentences):** `401 Unauthorized` actually means **unauthenticated**—the client did not provide valid credentials (e.g., missing or expired token) and may retry after logging in. `403 Forbidden` means the server understands who the client is, but the client lacks **authorization/permission** to access the resource, so re-authenticating with the same account will not help.
- **Go Deeper:** A `401` response should include a `WWW-Authenticate` header indicating the authentication scheme (e.g., `Bearer`).
- **Likely Follow-Up:** When might an API intentionally return `404` instead of `403`? (To avoid leaking the existence of private resources to unauthorized users.)
- **Common Trap:** Taking the word "Unauthorized" in `401` literally.
</details>

<details>
<summary>3. [Basic] What is the difference between `301`/`302` and `308`/`307` redirects?</summary>

- **Concise Answer (2–5 sentences):** `301` (Moved Permanently) and `302` (Found) historically allowed browsers to rewrite a `POST` request into a `GET` request when following the redirect. `308` (Permanent Redirect) and `307` (Temporary Redirect) strictly require the client to preserve both the original HTTP method and request body.
- **Go Deeper:** For APIs and form submissions where `POST` must remain `POST` at the new URL, `307` or `308` should be used.
- **Likely Follow-Up:** How do browsers cache `301` vs `302`? (`301` is cached aggressively by default; `302` is not cached unless explicit `Cache-Control` headers are set.)
- **Common Trap:** Using `301` for temporary maintenance redirects (browsers will cache the redirect permanently).
</details>

<details>
<summary>4. [Intermediate] Explain the difference between `Cache-Control: no-cache` and `no-store`.</summary>

- **Concise Answer (2–5 sentences):** `no-cache` allows browsers and CDNs to store the response, but forbids serving it without first revalidating with the origin server (typically via `ETag` / `If-None-Match`). `no-store` completely prohibits storing any part of the request or response in any cache.
- **Go Deeper:** `no-cache` is ideal for `index.html` or frequently updated resources because if nothing changed, the server only sends a tiny `304 Not Modified` header. `no-store` is reserved for sensitive data like banking statements.
- **Likely Follow-Up:** What does `must-revalidate` do? (It forbids serving a stale response after `max-age` expires, even if the origin server is unreachable.)
- **Common Trap:** Using `no-cache` on sensitive PII thinking it prevents the browser from writing it to disk.
</details>

<details>
<summary>5. [Intermediate] How do `HttpOnly`, `Secure`, and `SameSite` protect cookies?</summary>

- **Concise Answer (2–5 sentences):** `HttpOnly` prevents client-side JavaScript (`document.cookie`) from reading the cookie, protecting session tokens from XSS attacks. `Secure` ensures the cookie is only transmitted over encrypted HTTPS connections. `SameSite` (`Strict` or `Lax`) restricts sending cookies on cross-site requests, mitigating Cross-Site Request Forgery (CSRF).
- **Go Deeper:** `SameSite=Lax` (the modern browser default) blocks cookies on cross-site `POST` forms and `fetch` calls, while still allowing them on top-level `GET` navigations (like clicking a link).
- **Likely Follow-Up:** Does `HttpOnly` protect against CSRF? (No—the browser still attaches `HttpOnly` cookies automatically on requests.)
- **Common Trap:** Thinking `SameSite=None` works over plain HTTP—browsers require `SameSite=None` to be paired with `Secure`.
</details>

<details>
<summary>6. [Intermediate] Compare `PUT` and `PATCH` with an example.</summary>

- **Concise Answer (2–5 sentences):** `PUT` replaces the **entire** target resource with the request payload and is idempotent—omitted fields are cleared or reset to defaults. `PATCH` applies a **partial modification** to the resource (sending only changed fields) and is not inherently idempotent.
- **Go Deeper:** If a user profile has `{name, email, role}` and you send `PUT /users/1` with `{"name": "Ada"}`, `email` and `role` are wiped/rejected. Sending `PATCH /users/1` with `{"name": "Ada"}` updates only `name`.
- **Likely Follow-Up:** How can you make a `POST` or `PATCH` endpoint safe to retry? (Require a client-generated `Idempotency-Key` header cached by the server.)
- **Common Trap:** Using `PUT` to perform partial updates.
</details>

<details>
<summary>7. [Intermediate] Explain the difference between `502 Bad Gateway`, `503 Service Unavailable`, and `504 Gateway Timeout`.</summary>

- **Concise Answer (2–5 sentences):** `502 Bad Gateway` means a reverse proxy or load balancer received an invalid or malformed response from an upstream server (or the upstream crashed mid-response). `504 Gateway Timeout` means the proxy waited too long for the upstream server to respond. `503 Service Unavailable` means the server itself is temporarily overloaded or in maintenance mode.
- **Go Deeper:** In Nginx or cloud load balancers, `502` often points to a crashed app process or port mismatch, while `504` points to a slow database query or deadlocked worker.
- **Likely Follow-Up:** Which header often accompanies `503`? (`Retry-After`.)
- **Common Trap:** Blaming the client for `5xx` errors or confusing `502` (invalid upstream response) with `504` (no response in time).
</details>

<details>
<summary>8. [Advanced] How does `Vary` header work in HTTP caching, and what happens if you set `Vary: User-Agent`?</summary>

- **Concise Answer (2–5 sentences):** The `Vary` header tells caches (like CDNs) which request headers must match for a cached response to be reused—effectively adding those headers to the cache key. Setting `Vary: Accept-Encoding` is standard so `gzip` and `br` responses stay separate, whereas `Vary: User-Agent` explodes the cache key into thousands of variants and destroys the CDN cache hit ratio.
- **Go Deeper:** Every unique `User-Agent` string (browser version, OS patch) creates a distinct cache entry. If you need `Vary: Origin` for CORS, ensure the CDN normalizes or keys it carefully.
- **Likely Follow-Up:** What is cache poisoning, and how does `Vary` relate to it? (If an unkeyed header alters the response body, attackers can poison a shared cache; adding it to `Vary` or ignoring the header prevents it.)
- **Common Trap:** Adding `Vary: *` or `Vary: Cookie` on a public CDN expecting high cache hit rates.
</details>

---

## 13. Practice Problems with Solutions

1. **Problem:** An API returns `Cache-Control: public, max-age=120` and `ETag: "abc"` for `GET /catalog`. A CDN sits in front of the origin.
   - (a) User A requests `/catalog` at `t = 0s`.
   - (b) User B requests `/catalog` at `t = 90s`.
   - (c) User C requests `/catalog` at `t = 150s` (catalog has not changed).
   How many requests hit the origin server, and what status codes do the CDN and origin return?
   - **Solution:**
     - (a) `t = 0s`: CDN miss -> hits origin -> origin returns `200 OK` -> CDN caches and returns `200 OK`.
     - (b) `t = 90s`: `90s < 120s` -> CDN cache hit -> **0** origin hits -> CDN returns `200 OK`.
     - (c) `t = 150s`: `150s > 120s` (stale) -> CDN sends `If-None-Match: "abc"` to origin -> origin returns `304 Not Modified` (no body) -> CDN refreshes TTL and returns `200 OK` to User C.
     - **Total origin hits:** 2 (one `200`, one lightweight `304`).

2. **Problem:** You are designing a payment API endpoint `POST /payments` that charges a credit card. A mobile client loses Wi-Fi right after sending the request and never receives the response. What happens if the client naively retries, and how do you solve it?
   - **Solution:** Because `POST` is not idempotent, a naive retry would charge the user twice. **Solution:** Have the client generate a unique UUID in an `Idempotency-Key` header before the first attempt. The server stores `(Idempotency-Key -> result)` atomically; on retry, it detects the existing key and returns the original `201 Created` response without charging the card again.

---

## 14. Further Reading
- [RFC 9110: HTTP Semantics (IETF)](https://www.rfc-editor.org/rfc/rfc9110)
- [RFC 9111: HTTP Caching (IETF)](https://www.rfc-editor.org/rfc/rfc9111)
- [MDN Web Docs: HTTP Overview & Headers](https://developer.mozilla.org/en-US/docs/Web/HTTP)

---
**Navigation:** [Previous: HTTP Evolution](./00-http-evolution.md) | [Module Index](./README.md) | [Next: HTTPS and the TLS Handshake](./02-https-and-tls-handshake.md)
