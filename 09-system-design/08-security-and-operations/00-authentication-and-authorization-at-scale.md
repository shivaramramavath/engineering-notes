# Authentication & Authorization at Scale

> Verifying who a caller is (**authentication / AuthN**) and what they may do (**authorization / AuthZ**) at 100k–10M+ RPS without turning a central identity database into a single point of failure during traffic spikes or re-login storms.

| Metadata | Value |
| :--- | :--- |
| **Category** | Security & Operations |
| **Level** | Intermediate |
| **Prerequisites** | [`../../06-project-patterns/auth/README.md`](../../06-project-patterns/auth/README.md), [`../03-caching/README.md`](../03-caching/README.md) |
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
- **Authentication (AuthN):** Proving identity (who you are) via credentials, OAuth 2.0 / OIDC tokens, or cryptographic keys.
- **Authorization (AuthZ):** Deciding whether an authenticated principal can perform an action on a resource (RBAC, ABAC, or relationship-based ReBAC).
- **Why it matters at scale:** Every incoming API call must pass AuthN/AuthZ. If each request makes a synchronous round-trip to a central Auth database, authentication becomes the #1 latency bottleneck and availability single point of failure—especially during **auth storms** (mass token expiry or post-outage reconnects).

*(For implementation-level recipes—JWT signing, OAuth2 flows, and session middleware—see [`../../06-project-patterns/auth/README.md`](../../06-project-patterns/auth/README.md).)*

---

## 2. Intuition & Mental Model
- **Opaque Session Token = Hotel Keycard Check at Front Desk:** Every time you enter a room, the door calls the front desk to ask if your card is still valid. Instant revocation, but the front desk melts down when 10,000 guests arrive at once.
- **Stateless JWT = Embossed Passport:** Signed by an issuing authority with an expiration date. Any border guard (API gateway) can verify the signature offline using cached public keys (JWKS). Fast and horizontally scalable, but hard to revoke before expiry without a small side-channel (short TTL + revocation list).
- **Core Invariant:** Separate **token issuance** (rare, heavy: password hashing, MFA, DB writes) from **token verification** (frequent, cheap: local signature check + cached policy).

---

## 3. How It Works Inside
1. **Edge Gateway / Envoy** extracts the Bearer JWT and verifies its signature (`RS256`/`ES256`/`EdDSA`) against a locally cached **JWKS** (JSON Web Key Set) fetched from the Identity Provider (IdP).
2. **Revocation Check (Optional for high-risk ops):** Checks a compact **Bloom filter** or local Redis replica of revoked `jti` (JWT IDs) for tokens invalidated before their short (5–15 min) expiry.
3. **Policy Evaluation (AuthZ):**
   - Coarse-grained scopes/roles (`RBAC`) are read directly from JWT claims at the gateway.
   - Fine-grained resource permissions (`ReBAC`, e.g., Google Zanzibar-style *"user X is editor of doc Y"*) are evaluated by a local policy sidecar (OPA / SpiceDB) backed by replicated relationship tuples.

```mermaid
flowchart LR
    C[Client] -->|1. Bearer JWT| GW[API Gateway]
    GW -->|2. Verify Sig via Cached JWKS| JWKS[(Local JWKS Cache)]
    GW -->|3. Check Revoked JTI| BF[Bloom Filter / Redis]
    GW -->|4. Coarse RBAC| SVC[Backend Service]
    SVC -->|5. Fine ReBAC Check| OPA[Policy Engine / Zanzibar]
    IDP[Identity Provider] -.->|Async Key Rotation| JWKS
```
*Legend: Solid lines = hot request path (sub-millisecond); dashed line = asynchronous background JWKS refresh.*

---

## 4. Worked Math / Estimation / Simulation
From `E:\Learning\SD-scratch\module08_math.py`:

### A. Bloom Filter for Early JWT Revocation
Suppose we have **10,000,000** active short-lived JWTs and **1%** (**100,000** `jti`s) are revoked before expiry (logout, compromised device), with target false-positive rate $p = 0.001$ (0.1%):
- Bit array size:
  $$m = -\frac{n \ln p}{(\ln 2)^2} = -\frac{100{,}000 \times \ln(0.001)}{0.48045} = 1{,}437{,}759\text{ bits} \approx 175.5\text{ KiB}$$
- Optimal hash count:
  $$k = \frac{m}{n} \ln 2 \approx 10.0\text{ hashes}$$
- **Takeaway:** A **175.5 KiB** Bloom filter fits inside L2/L3 CPU cache on every API gateway node, absorbing 99.9% of revocation checks in nanoseconds without touching Redis! Only the 0.1% positives hit Redis to confirm.

### B. Password-Hashing Auth Storm Math
Suppose a 5-minute outage drops all clients, and **1,000,000 users** attempt to re-login within **60 seconds**:
- Re-auth rate: $1{,}000{,}000 / 60 = \mathbf{16{,}667\text{ RPS}}$.
- Password hashing (Argon2id / bcrypt) is intentionally CPU-bound at **100 ms per core** (**10 hashes/sec/core**).
- CPU cores required to serve 16,667 logins/sec synchronously:
  $$\frac{16{,}667\text{ RPS}}{10\text{ hashes/sec/core}} = \mathbf{1{,}667\text{ CPU cores}}$$
- **Takeaway:** Never force mass re-login on refresh failure; use **refresh tokens with jittered expiry** and **strict admission control / queueing** on `/login`.

---

## 5. Scaling Behaviour (1x -> 10x -> 100x)
| Load Tier | RPS | AuthN / AuthZ Bottleneck | Architectural Adaptation |
| :--- | :--- | :--- | :--- |
| **1x (Baseline)** | 50,000 | Negligible; single IdP + Redis session store handles traffic easily. | Standard JWT + Redis refresh tokens; central OPA/AuthZ DB. |
| **10x (Spike)** | 500,000 | Central Redis for opaque tokens or ReBAC DB saturates network/CPU; JWKS cache-miss storm on `kid` rotation. | Edge JWT verification (stateless); **single-flight JWKS refresh**; local in-memory Bloom filter for revocations. |
| **100x (Extreme)** | 5,000,000 | Asymmetric crypto (`RS256`) at gateway burns CPU; ReBAC graph lookups fan out. | Switch to faster **`EdDSA` (Ed25519)** or hardware TLS/crypto offload; edge-cached **signed capability tokens (macaroons/biscuits)**; shed non-critical `/login` & `/signup` traffic first. |

---

## 6. Failure Modes & Traffic Spike Behaviour

| Failure / Spike | Symptom | Root Cause | Mitigation |
| :--- | :--- | :--- | :--- |
| **Auth / Re-Login Storm** | IdP CPU hits 100%; login latency > 30s; cascading timeouts. | Synchronized JWT expiry or outage recovery causes all clients to call `/token` simultaneously. | Add **±20% random jitter** to token TTLs; clients use exponential backoff + jitter on refresh; shed/queue `/login` separately from API traffic. |
| **JWKS Cache-Miss Storm** | 500s across all gateways right after key rotation. | New `kid` in JWT triggers every gateway worker to hammer the IdP `/.well-known/jwks.json` endpoint concurrently. | **Pre-publish** new public keys 24h before signing; use **single-flight coalescing** + stale-while-revalidate on JWKS fetch. |
| **Opaque Token Redis Outage** | 100% API downtime (fail-closed) or security breach (fail-open). | Every API call depends synchronously on a central Redis cluster. | Use short-lived (5–15 min) stateless JWTs for the hot path; keep Redis only for refresh tokens and high-risk revocation. |
| **Policy Engine (ReBAC) Slowdown** | Tail latency spikes on read/write endpoints. | Deep recursive group-membership traversal (`user -> team -> org -> folder`) on every request. | Flatten/denormalize hot tuples into a **Zanzibar Leopard-style** index; cache `(user, resource, permission)` decisions with short TTL + CDC invalidation. |

---

## 7. Trade-Offs & Alternatives

| Option | Pros | Cons | Best When |
| :--- | :--- | :--- | :--- |
| **Stateless JWT (Short TTL + Refresh)** | Zero DB/Redis lookup on hot path; scales linearly to millions of RPS. | Cannot instantly revoke without a side-channel (Bloom filter / short TTL). | High-scale public APIs, microservices, CDN/edge verification. |
| **Opaque Session Token (Redis)** | Instant global revocation; minimal payload size; hides claims from client. | Central Redis is a hot-path dependency and scaling bottleneck. | Strict enterprise/banking apps with moderate RPS or BFF (Backend-for-Frontend) pattern. |
| **Hybrid (Opaque at Edge -> Internal JWT)** | Best of both: client gets opaque cookie; edge exchanges/caches short-lived internal JWT. | Extra edge state (cache/Redis) at the API gateway layer. | Web/mobile apps where you want instant logout + stateless internal microservices. |

---

## 8. When to Use (and When NOT to Use)
- **Use Stateless JWTs + Edge Verification** when API traffic exceeds tens of thousands of RPS or spans multiple regions.
- **Do NOT put sensitive PII or mutable fine-grained permissions inside a long-lived JWT**—claims become stale immediately and bloat every HTTP header.
- **Do NOT run password hashing (`Argon2id`/`bcrypt`) without a dedicated worker pool and rate limiter**—an attacker or reconnect storm can CPU-starve your entire API fleet.

---

## 9. Interview Questions

<details>
<summary>1. [Basic] Why use short-lived JWTs + long-lived refresh tokens instead of one long-lived JWT?</summary>

- **Concise Answer:** Short-lived access tokens (5–15 min) limit the blast radius of a stolen token without requiring a DB check on every request, while refresh tokens allow revoking sessions at the next refresh boundary.
- **Go Deeper:** Refresh tokens are rotated on each use (refresh token rotation); if an old refresh token is replayed, the IdP detects token theft and revokes the entire token family.
- **Common Trap:** Storing refresh tokens in `localStorage` instead of `HttpOnly; Secure; SameSite` cookies or secure mobile keychains, exposing them to XSS.
</details>

<details>
<summary>2. [Intermediate] How do you handle immediate user ban/logout if your architecture uses stateless JWTs?</summary>

- **Concise Answer:** Keep access token TTL short (e.g., 5 min) and distribute a compact **revocation list** (e.g., a 175 KiB Bloom filter or Redis pub/sub set of revoked `jti`s) to API gateways.
- **Go Deeper:** You can also track a `revoked_before` timestamp per `user_id` for "log out all devices" events, avoiding per-token tracking.
- **Common Trap:** Querying the primary SQL database on every request to check `is_revoked`, which defeats the entire purpose of stateless JWTs.
</details>

<details>
<summary>3. [Intermediate] What happens when you rotate your JWT signing key at 500,000 RPS?</summary>

- **Concise Answer:** If gateways don't already have the new public key (`kid`), they will simultaneously stampede the IdP's JWKS endpoint, causing a self-inflicted DDoS.
- **Go Deeper:** Always **pre-publish** the new public key in JWKS hours before activating the new private key, and use single-flight coalescing on cache misses.
- **Common Trap:** Replacing the old key immediately instead of keeping both old and new public keys in JWKS until all old tokens expire.
</details>

<details>
<summary>4. [Advanced] How does Google Zanzibar-style ReBAC scale compared to RBAC/ABAC?</summary>

- **Concise Answer:** RBAC checks static roles (`admin`), which breaks down for per-document sharing; ReBAC models a graph of `(object, relation, user)` tuples and uses consistent snapshots (**Zookies**) + flattened indexes (**Leopard**) to answer checks in milliseconds.
- **Go Deeper:** Zanzibar avoids the "new enemy" stale-ACL problem by passing a causal timestamp token (Zookie) with the document update.
- **Common Trap:** Running recursive SQL `JOIN`s across 5+ group tables on every API read.
</details>

<details>
<summary>5. [Advanced] Your IdP just recovered from a 10-minute outage, and 2M mobile apps are all retrying `/oauth/token` at once. How do you survive?</summary>

- **Concise Answer:** Shed/rate-limit `/token` with `429 Retry-After` + jitter, prioritize existing refresh tokens over CPU-heavy password logins, and shed non-critical background syncs at the edge.
- **Go Deeper:** Clients must implement exponential backoff with **full jitter**; otherwise `Retry-After: 60` simply schedules another synchronized spike 60 seconds later.
- **Common Trap:** Scaling only the API stateless pods while the IdP's password-hashing CPU or Redis refresh-token store melts down.
</details>

---

## 10. Further Reading
- [RFC 7519 — JSON Web Token (JWT)](https://datatracker.ietf.org/doc/html/rfc7519)
- [RFC 9700 — Best Current Practice for OAuth 2.0 Security](https://datatracker.ietf.org/doc/html/rfc9700)
- [Google Zanzibar: Consistent, Global Authorization System (USENIX ATC 2019)](https://research.google/pubs/zanzibar-googles-consistent-global-authorization-system/)

---

**Navigation:** [Prev: 23 Spike Playbooks](../07-reliability-and-unexpected-traffic/23-spike-playbooks.md) | [Module Index](./README.md) | [Next: 01 Zero Trust & mTLS](./01-zero-trust-and-mtls.md)
