# API Security

> **Summary:** API Security protects REST, GraphQL, and gRPC endpoints against object-level authorisation flaws (BOLA), property-level tampering (BOPLA), unrestricted resource consumption, and improper inventory management through schema validation, centralised authz, and rate limiting.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Cyber Security |
| **Level** | Intermediate |
| **Prerequisites** | [Broken Access Control & IDOR](./05-broken-access-control-and-idor.md), [CORS, CSP & Security Headers](./10-cors-csp-and-security-headers.md) |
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
**API Security** addresses the unique threat surface of machine-to-machine and SPA/mobile backend interfaces (REST, GraphQL, gRPC, WebSockets). Alongside the **OWASP Top 10:2025**, OWASP publishes the **OWASP API Security Top 10** highlighting risks where APIs expose structured data models directly:
- **API1: BOLA (Broken Object Level Authorization)** — IDOR at the API object level (`A01:2025`).
- **API2: Broken Authentication** — Weak JWT validation, missing token expiry, credential stuffing (`A07:2025`).
- **API3: BOPLA (Broken Object Property Level Authorization)** — Excessive data exposure in responses + mass assignment in requests.
- **API4: Unrestricted Resource Consumption** — Missing rate limits, unbounded pagination/GraphQL depth, payload size bombs.
- **API5: BFLA (Broken Function Level Authorization)** — Missing role checks on admin/sensitive endpoints.
- **API9: Improper Inventory Management** — Forgotten `/api/v1/` shadow or deprecated endpoints lacking current security patches.

---

## 2. Why It Exists
Traditional server-rendered web apps only returned the specific HTML fields a user was meant to see. Modern APIs return raw JSON/GraphQL objects directly from databases and accept rich JSON payloads back—making **data over-exposure**, **mass assignment**, **automated scraping**, and **costly query abuse** far easier unless explicitly constrained at the API gateway and service layers.

---

## 3. Intuition & Analogy
Think of a traditional restaurant versus a wholesale warehouse. In a restaurant (classic HTML page), the chef plates only your ordered dish and hands it to you. In a warehouse API, you send a machine-readable order slip straight to the stockroom. If the warehouse doesn't check your badge on every aisle (**BOLA**), lets you write `"discount": 99%` on your own slip (**BOPLA**), or lets you request 10 million boxes at once (**Unrestricted Resource Consumption**), the warehouse is quickly emptied or overwhelmed.

---

## 4. How It Works
```mermaid
flowchart LR
    C["Client (SPA / Mobile / Partner)"] --> G["API Gateway:<br/>TLS 1.3, Rate Limit, Size Cap,<br/>JWT Signature/Alg Check"]
    G --> S["Service Layer:<br/>Strict Input DTO Schema +<br/>BOLA / BFLA Authz Policy"]
    S --> D["Data Layer:<br/>Scoped Query +<br/>Output DTO Allowlist"]
```

### Key API-Specific Controls
1. **Strict Input & Output DTOs (Stops BOPLA):** Never serialise raw ORM database entities directly to JSON (which leaks `password_hash`, `internal_notes`, or `ssn`), and never bind raw `req.body` directly into DB updates (mass assignment).
2. **JWT & Token Hardening:** Always verify signature using an explicit algorithm allowlist (reject `alg: none` and key-confusion), check `exp`, `iss`, `aud`, and use short-lived access tokens + revocable refresh tokens.
3. **Rate Limiting, Pagination & GraphQL Depth/Cost Limits:** Enforce per-IP and per-user/API-key rate limits, cap `limit`/`page_size` (e.g., max 100), and enforce query depth/complexity limits on GraphQL.
4. **API Inventory & Lifecycle Management:** Maintain an OpenAPI/Swagger source of truth, retire deprecated versions (`/v1/`), and ensure every exposed route passes through the same gateway security policies.

---

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **BOLA** | Broken Object Level Authorization; failing to verify the caller is authorised to access a specific object ID (API equivalent of IDOR). |
| **BOPLA** | Broken Object Property Level Authorization; combines *Excessive Data Exposure* (returning sensitive fields) and *Mass Assignment* (accepting restricted fields). |
| **BFLA** | Broken Function Level Authorization; failing to enforce role/permission checks on privileged endpoints or HTTP methods. |
| **DTO (Data Transfer Object)** | An explicit request/response schema defining only the exact fields allowed in or out of an API. |
| **Rate Limiting / Throttling** | Capping request frequency (e.g., Token Bucket) per user/IP/key to prevent brute-force, scraping, and DoS. |
| **GraphQL Query Complexity** | A static cost score assigned to nested GraphQL fields to reject overly expensive queries before execution. |

---

## 6. Worked Example / Numerical
Suppose an API endpoint `GET /api/users?page=1&limit=50` and `PATCH /api/users/me` are under review:

**1. Preventing Unrestricted Resource Consumption (Pagination Cap):**
If a caller requests `?limit=10000000`, the database attempts to load 10 million rows into memory.
- **Fix:** Clamp `limit` in schema validation: `1 <= limit <= 100`, with a `5s` query timeout and rate limit of `60 req/min` per user.

**2. Preventing BOPLA (Excessive Data Exposure + Mass Assignment):**
- **Response DTO** returns *only*: `{"id": 42, "displayName": "Alice", "avatarUrl": "..."}` — omitting `email`, `password_hash`, `role`, and `mfa_secret`.
- **Request DTO** accepts *only*: `{"displayName": string(1..50), "avatarUrl": httpsUrl}` — rejecting unknown/privileged fields like `"role": "admin"` with `400 Bad Request` (`additionalProperties: false` in OpenAPI/JSON Schema).

---

## 7. Advantages, Disadvantages & Trade-Offs
| Control | Benefit | Trade-Off |
| :--- | :--- | :--- |
| **Explicit Input/Output DTOs** | Eliminates mass assignment and accidental PII leaks | Extra mapping boilerplate (mitigated by Pydantic/Zod/OpenAPI codegen) |
| **API Gateway Rate Limiting** | Stops credential stuffing, scraping, and resource exhaustion | Must tune thresholds carefully to avoid blocking legitimate burst traffic or shared NAT IPs |
| **GraphQL Depth/Cost Limits** | Prevents nested-query DoS | Complex legitimate client queries may need persisted queries (allowlisted query hashes) |
| **Strict API Versioning & Sunset** | Eliminates unpatched "shadow" `/v1` endpoints | Requires communicating deprecation timelines to clients |

---

## 8. Comparison Table
| Risk | REST API Manifestation | GraphQL Manifestation | Primary Fix |
| :--- | :--- | :--- | :--- |
| **BOLA** | `GET /orders/1042` without owner check | `order(id: 1042)` resolver without owner check | Centralised object-level authz in service/resolver |
| **BOPLA** | Returning `SELECT *` JSON / accepting `role` in `PATCH` | Over-fetching sensitive fields on `User` type | Explicit output DTOs / GraphQL field-level authz + input schemas |
| **Resource Exhaustion** | `?limit=9999999` or missing rate limits | Deeply nested `user { friends { friends { ... } } }` or query batching | Max pagination cap, rate limits, GraphQL depth/complexity limits |
| **Inventory / Recon** | Forgotten `/api/v1/debug` endpoint | Introspection enabled in production | Central API catalogue, disable introspection in prod |

---

## 9. Real-World Usage
- **Persisted Queries in GraphQL:** High-traffic GraphQL APIs only accept pre-registered query hashes in production (like an allowlist of stored queries), eliminating arbitrary nested-query DoS and shrinking payload sizes.
- **API Gateways (Kong, Envoy, AWS API Gateway):** Centralise TLS termination, JWT verification, schema validation against OpenAPI specs, and token-bucket rate limiting before requests ever reach backend microservices.
- **mTLS for Service-to-Service APIs:** Internal microservice APIs use mutual TLS (mTLS) + short-lived workload identities (SPIFFE/SPIRE) rather than static shared API keys.

---

## 10. Common Misconceptions
1. **"If the frontend UI only reads 3 fields from the JSON response, returning the full database row is fine."** — False. Anyone inspecting the network tab or calling the API directly sees every field in the JSON response (**Excessive Data Exposure / BOPLA**).
2. **"Disabling GraphQL introspection secures our GraphQL API."** — False. Introspection only hides the schema documentation; field names can still be guessed or discovered, and every resolver must enforce BOLA/BFLA independently.
3. **"API keys authenticate individual end-users."** — False. API keys identify an *application/project* for billing and throttling; user identity requires OAuth2/OIDC tokens or authenticated sessions.

---

## 11. Quick Revision
- **API Security** focuses on **BOLA** (object-level authz), **BFLA** (function-level authz), **BOPLA** (excessive data exposure + mass assignment), **Unrestricted Resource Consumption**, and **Improper Inventory Management**.
- **Use explicit Input & Output DTOs**—never return raw DB models or bind `req.body` directly to DB updates.
- **Verify JWTs strictly:** explicit algorithm allowlist, `exp`, `iss`, `aud`.
- **Protect availability:** rate limits, request size caps, bounded pagination (`limit <= 100`), and GraphQL depth/complexity limits (or persisted queries).
- **Retire shadow/legacy API versions** (`/v1`) and validate requests against an OpenAPI schema at the gateway.
- **1-Minute Spoken Interview Answer:** "API security centres on the fact that APIs expose structured data models directly. The top risks are BOLA—object-level access control flaws like IDOR; BOPLA—returning sensitive database fields or allowing mass assignment on updates; and unrestricted resource consumption like unbounded pagination or deep GraphQL queries. We defend by enforcing centralised object- and function-level authorisation on every endpoint or resolver, using strict input and output DTOs with schema validation, verifying JWTs with explicit algorithm allowlists, applying rate limiting and query complexity caps at the API gateway, and retiring unmaintained shadow API versions."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is BOLA, and why is it #1 in the OWASP API Security Top 10?</summary>

- **Concise Answer (2–5 sentences):** BOLA (Broken Object Level Authorization) is the API equivalent of IDOR: an endpoint accepts an object ID (like `/api/v2/invoices/901`) and returns or modifies it without verifying that the authenticated caller is authorised to access that specific record. It is #1 because APIs expose predictable endpoints and structured IDs, making missing ownership checks both common and trivial to automate.
- **Go Deeper:** In microservice architectures, BOLA often happens when an API gateway checks *authentication* (valid JWT) and assumes the downstream service checks *authorisation*, while the downstream service assumes the gateway already checked it.
- **Likely Follow-Up:** *How do you fix BOLA?* — Enforce ownership/permission checks in the service layer (or centralised policy engine) using the verified caller ID from the JWT/session.
- **Common Trap:** Relying on API gateway JWT validation alone for per-record access control.
</details>

<details>
<summary>2. [Basic] Explain BOPLA (Broken Object Property Level Authorization) with its two sub-problems.</summary>

- **Concise Answer (2–5 sentences):** BOPLA combines two closely related flaws: **Excessive Data Exposure** (the API returns an entire database object containing sensitive fields like `password_hash` or internal flags, expecting the frontend to ignore them) and **Mass Assignment** (the API blindly binds all JSON fields from a request onto a database model, letting a caller overwrite `role` or `is_admin`). Fix both with explicit Input and Output DTOs.
- **Go Deeper:** In OpenAPI/JSON Schema, set `additionalProperties: false` on request bodies to reject unexpected properties.
- **Likely Follow-Up:** *Why is filtering fields in React/mobile code not enough?* — Because any user can inspect the raw HTTP JSON response directly.
- **Common Trap:** Using `SELECT *` / `model.toJSON()` directly in API controllers.
</details>

<details>
<summary>3. [Basic] Why are rate limiting and pagination caps essential for APIs?</summary>

- **Concise Answer (2–5 sentences):** Without rate limiting, attackers can brute-force logins/OTPs, scrape entire datasets, or overwhelm backend databases. Without pagination caps (`limit <= 100`), a single request like `?limit=10000000` can trigger memory exhaustion or database DoS. Both controls belong under **API4: Unrestricted Resource Consumption**.
- **Go Deeper:** Apply rate limits per authenticated user/API key *and* per IP, and return standard `429 Too Many Requests` with `Retry-After` headers.
- **Likely Follow-Up:** *What happens if you rate-limit solely by `X-Forwarded-For` header without trusting only your own proxy?* — Clients can spoof `X-Forwarded-For` to bypass the rate limit.
- **Common Trap:** Enforcing rate limits only on `/login` while leaving expensive search/export endpoints unlimited.
</details>

<details>
<summary>4. [Intermediate] What JWT validation mistakes commonly occur in APIs?</summary>

- **Concise Answer (2–5 sentences):** Common mistakes include trusting the JWT header's `alg` field without an explicit allowlist (enabling `alg: none` or `RS256`-to-`HS256` key-confusion), failing to verify `exp`, `iss`, and `aud` claims, using weak HMAC secrets, or decoding the payload without verifying the signature (`jwt.decode` vs `jwt.verify`).
- **Go Deeper:** Also avoid putting sensitive PII inside JWT payloads since JWTs are only Base64URL-encoded (readable by anyone) unless JWE encryption is used.
- **Likely Follow-Up:** *How do you revoke a compromised JWT before its `exp`?* — Keep access token lifetimes short (5–15 min) and store revocable refresh tokens (or maintain a short-lived JTI blocklist in Redis for high-security revocations).
- **Common Trap:** Calling `decode()` instead of `verify()` in a helper library.
</details>

<details>
<summary>5. [Intermediate] How do you secure a GraphQL API against Denial of Service?</summary>

- **Concise Answer (2–5 sentences):** GraphQL lets clients request deeply nested relationships (`user -> friends -> friends -> ...`) or batch hundreds of aliases in one HTTP request. Defend by enforcing **maximum query depth**, **query complexity/cost limits** (rejecting queries above a threshold before execution), **alias/batching limits**, strict execution timeouts, or **persisted queries** in production.
- **Go Deeper:** Also disable GraphQL introspection in production unless the API is intentionally public.
- **Likely Follow-Up:** *Does GraphQL need BOLA checks on every field/resolver?* — Yes; checking auth only at the `/graphql` HTTP endpoint is not enough because one query can traverse into restricted nested types.
- **Common Trap:** Thinking a standard HTTP rate limit (e.g., 100 req/min) stops GraphQL DoS when a *single* HTTP request can contain 500 batched mutations.
</details>

<details>
<summary>6. [Intermediate] What is "Improper Inventory Management" (Shadow/Zombie APIs), and how do you prevent it?</summary>

- **Concise Answer (2–5 sentences):** Improper Inventory Management occurs when organisations leave old, undocumented, or forgotten API versions (e.g., `/api/v1/` or `/beta/`) running in production without modern rate limits, auth fixes, or monitoring. Prevent it by maintaining a central OpenAPI catalogue, routing all traffic through a managed API gateway, and formally decommissioning deprecated versions on a schedule.
- **Go Deeper:** Staging/debug endpoints accidentally exposed on production hostnames also fall into this category.
- **Likely Follow-Up:** *Why are `/v1` APIs especially risky?* — They often predate newer security controls like MFA enforcement or BOLA fixes added in `/v2`.
- **Common Trap:** Deploying `/v2` while leaving `/v1` active indefinitely "just in case an old client still calls it."
</details>

<details>
<summary>7. [Advanced] Compare API Keys, OAuth 2.0 Bearer Tokens, and mTLS for API authentication.</summary>

- **Concise Answer (2–5 sentences):** **API Keys** are static secrets best suited for identifying a calling *application* for quota/billing—never for individual user identity. **OAuth 2.0 / OIDC Bearer Tokens** provide scoped, short-lived, delegated *user* or service authorisation. **Mutual TLS (mTLS)** authenticates both client and server at the transport layer using X.509 certificates, making it ideal for high-trust B2B or internal service-to-service APIs.
- **Go Deeper:** For high-security financial APIs, OAuth 2.0 tokens can even be **sender-constrained** (bound to the client's mTLS certificate via RFC 8705 or DPoP) so a stolen token cannot be replayed from another machine.
- **Likely Follow-Up:** *Why shouldn't API keys be passed in URL query strings?* — Query strings are logged in web server access logs, proxy logs, and browser history. Always pass keys/tokens in headers (`Authorization` or `X-API-Key`).
- **Common Trap:** Using a single static API key for user-level access control.
</details>

<details>
<summary>8. [Advanced] How does schema validation at an API gateway complement service-layer security?</summary>

- **Concise Answer (2–5 sentences):** An API gateway validating incoming requests against a strict OpenAPI schema rejects malformed JSON, wrong data types, oversized payloads, and unexpected fields (`additionalProperties: false`) at the edge before backend services spend CPU or touch databases. However, the backend service must still enforce **BOLA** and **BFLA**, because an API gateway usually lacks the domain data needed to know whether User A owns Invoice 1042.
- **Go Deeper:** Gateway schema validation also catches undocumented "shadow" routes by rejecting any path/method not defined in the published OpenAPI spec.
- **Likely Follow-Up:** *Can an API gateway prevent SQL injection?* — It helps by enforcing strict types (e.g., `integer` for IDs), but parameterised queries in the backend remain mandatory.
- **Common Trap:** Expecting the API gateway to handle object-level ownership checks automatically.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** A REST endpoint `GET /api/v1/employees/15` returns `{"id": 15, "name": "Bob", "salary": 120000, "ssn_last4": "1234", "password_hash": "..."}` to any logged-in employee. Identify two OWASP API Security issues.
- **Solution:**
  1. **API1: BOLA** — Any logged-in employee can read another employee's private record.
  2. **API3: BOPLA (Excessive Data Exposure)** — Returning `password_hash`, `salary`, and `ssn_last4` in the JSON payload. **Fix:** Enforce role/ownership authorisation and return an explicit Output DTO containing only permitted public fields.

**Problem 2:** A GraphQL endpoint allows unlimited query depth and has no rate limit on batched queries. What risk does this create, and how do you fix it?
- **Solution:** **API4: Unrestricted Resource Consumption (DoS).** An attacker can send a single deeply nested or batched query that exhausts CPU/database connections. **Fix:** Enforce max query depth, query complexity/cost limits, batching limits, and ideally persisted queries in production.

---

## 14. Further Reading
- [OWASP API Security Top 10](https://owasp.org/www-project-api-security/)
- [OWASP REST Security Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/REST_Security_Cheat_Sheet.html)
- [OWASP GraphQL Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/GraphQL_Cheat_Sheet.html)

---
**Navigation:** [Previous: CORS, CSP & Security Headers](./10-cors-csp-and-security-headers.md) | [Module Index](./README.md) | [Next: —](./README.md)
