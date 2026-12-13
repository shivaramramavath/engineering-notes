# Sessions and JWT

> **Summary:** Server-side sessions store state centrally for instant revocation, whereas JSON Web Tokens (JWTs) carry signed stateless claims that require careful algorithm, lifetime, and storage controls.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Cyber Security |
| **Level** | Intermediate |
| **Prerequisites** | [SSO, SAML, OAuth, and OIDC](./01-sso-saml-oauth-oidc.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 25 min |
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
HTTP is stateless, so applications maintain authenticated state using one of two primary mechanisms:
1. **Server-Side Sessions (Opaque Session IDs):** The server generates a high-entropy random `session_id` (stored in an `HttpOnly`, `Secure`, `SameSite` cookie) and keeps user state (ID, role, expiry) in a server-side store like Redis or PostgreSQL.
2. **JSON Web Tokens (JWTs, RFC 7519):** Self-contained, Base64URL-encoded tokens with three dot-separated parts: `Header.Payload.Signature`. The server signs the token (JWS) so any service with the verification key can validate claims without a central session lookup—though **signing is not encryption** (payloads are readable by anyone unless wrapped in JWE).

## 2. Why It Exists
- **Server-side sessions** excel when you need **instant revocation** (logout, password reset, compromised device) and minimal token size over the wire.
- **JWTs** excel in **distributed/federated** architectures where multiple microservices or third-party APIs need to verify identity/claims locally using a public key (JWKS) without hitting a shared session database on every request.

## 3. Intuition & Analogy
- **Server-side session** is a **coat-check ticket**: the ticket has a random number (`sid=8f2a...`) with no personal info on it. The attendant looks up #8f2a in the back room; if you report it stolen, they cross out #8f2a and it stops working immediately.
- **JWT** is a **laminated, tamper-evident VIP wristband** stamped with your name, role, and expiry time (`exp: 14:15`). Any bouncer can verify the hologram signature without calling the front desk—*but* if someone steals your wristband, they can use it until 14:15 unless bouncers check a revocation list.

## 4. How It Works

### Secure Short-Lived JWT + Refresh Token Rotation Pattern
```mermaid
sequenceDiagram
    participant C as Client (Browser/App)
    participant A as Auth Service
    participant R as Redis / DB (Refresh Store)
    participant API as Resource API

    C->>A: 1. Login (Credentials + MFA)
    A->>R: 2. Store Refresh Token family (hashed)
    A->>C: 3. Return Short-Lived Access JWT (5-15m) + HttpOnly Refresh Token
    C->>API: 4. Request with Access JWT
    API->>API: 5. Verify JWT signature + exp + iss + aud locally
    Note over C,API: Access JWT expires after 10 min
    C->>A: 6. POST /refresh (Refresh Token_1)
    A->>R: 7. Atomic Rotate: invalidate RT_1, issue RT_2 + new Access JWT
    Note over A,R: If RT_1 is replayed later -> theft detected -> revoke entire token family!
```

### Hardening Rules
- **Cookie Flags (for web apps):** `HttpOnly` (blocks JS/XSS reading), `Secure` (HTTPS only), `SameSite=Lax` or `Strict` (mitigates CSRF), `__Host-` prefix.
- **JWT Validation:** Explicitly pin allowed `alg` (e.g., `ES256`/`EdDSA`/`RS256`—never trust the header's `alg` blindly, rejecting `alg=none` and symmetric/asymmetric confusion).

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Opaque Session ID** | A random, meaningless identifier pointing to server-side session state. |
| **JWT (JSON Web Token)** | Compact, URL-safe token (`Header.Payload.Signature`) defined in RFC 7519. |
| **JWS vs. JWE** | JWS = signed JWT (integrity + authenticity, readable payload); JWE = encrypted JWT (confidentiality). |
| **Refresh Token Rotation** | Issuing a new refresh token on every `/refresh` call and invalidating the old one; reuse triggers family revocation. |
| **Session Fixation** | Attack where an attacker sets a known `session_id` before login and hijacks it after login (prevented by regenerating `session_id` on login). |
| **`HttpOnly` / `Secure` / `SameSite`** | Cookie attributes protecting against XSS theft, plaintext sniffing, and CSRF respectively. |

## 6. Worked Example / Numerical
**Session ID Entropy & JWT Size vs. Revocation Window:**
1. **Session ID Entropy:** NIST SP 800-63B recommends at least **64 bits** of entropy (modern frameworks use **128–256 bits** from a CSPRNG, e.g., 32 bytes = 256 bits).
   - Guessing a 128-bit session ID at $10^6$ requests/sec takes $\approx \frac{2^{127}}{10^6} \approx 5.4 \times 10^{24}\text{ years}$ on average.
2. **Revocation Window Math:**
   - Suppose you issue a stateless Access JWT with `exp = 15 min` and Refresh Token with `exp = 7 days` (stored hashed in Redis).
   - If a user clicks "Log out" or their account is disabled, the server deletes the Refresh Token immediately; the **maximum residual exposure window** is **15 minutes** (until the Access JWT expires)—versus 7 days if you issued a 7-day Access JWT!

## 7. Advantages, Disadvantages & Trade-Offs
- **Server-Side Sessions:**
  - *Pros:* Instant revocation, small cookie size, zero sensitive data exposed to client, no JWT signature-pitfall surface.
  - *Cons:* Requires shared low-latency store (Redis) for horizontal scaling.
- **Stateless JWTs:**
  - *Pros:* Horizontal scaling without central session DB lookups per API call; ideal for cross-service/federated verification.
  - *Cons:* Cannot be trivially revoked before `exp` without re-introducing state (blocklist/token version); larger HTTP headers; dangerous if stored in `localStorage` (exposed to XSS).

## 8. Comparison Table
| Dimension | Server-Side Session (Cookie) | Stateless JWT (Access Token) |
| :--- | :--- | :--- |
| **Where State Lives** | Server (Redis / DB) | Client (signed token payload) |
| **Instant Revocation** | **Yes** (delete row/key) | **No** (valid until `exp` unless blocklisted) |
| **Payload Confidentiality** | **High** (only random ID in cookie) | **None** by default (Base64URL-encoded, readable!) |
| **XSS Exposure** | Safe from reading if `HttpOnly` | **High** if stored in `localStorage`/`sessionStorage` |
| **CSRF Exposure** | Needs `SameSite` + CSRF token | Immune if sent via `Authorization` header (still needs XSS defence) |
| **Best Use Case** | Monoliths / BFF web apps | Microservice APIs, federated OIDC/OAuth |

## 9. Real-World Usage
- **BFF (Backend-for-Frontend) Pattern:** Browser holds an `HttpOnly`, `Secure`, `SameSite=Lax` session cookie to the BFF; the BFF holds OAuth tokens server-side and attaches short-lived JWTs when calling internal microservices—getting the best of both worlds.
- **Cross-Link:** For atomic refresh token rotation, session regeneration, and CSRF protection pseudocode, see [Auth Patterns — Tokens & Sessions](../../../06-project-patterns/auth/README.md).

## 10. Common Misconceptions
- **"JWTs are encrypted."** False. Standard JWTs (JWS) are only **Base64URL-encoded** and signed—anyone who sees the token can decode the payload. Never put passwords, SSNs, or secrets in a JWS payload.
- **"JWTs are always more scalable than sessions."** False. For a single web backend, a Redis lookup takes `<1 ms`, and adding a JWT revocation list re-introduces Redis lookups anyway.
- **"Storing JWTs in `localStorage` is best practice."** False. Any XSS vulnerability (including a compromised third-party analytics script) can read `localStorage` and exfiltrate the token.

## 11. Quick Revision
- **Server-Side Sessions:** Random CSPRNG ID ($\ge 128$ bits) in `HttpOnly`, `Secure`, `SameSite` cookie; instant revocation; regenerate ID on login/privilege change to stop **Session Fixation**.
- **JWT (`Header.Payload.Signature`):** Signed (JWS), **not** encrypted—payload is publicly readable.
- **JWT Hardening:** Pin `alg` server-side (reject `alg=none` and HS256/RS256 confusion), validate `iss`, `aud`, `exp`, `nbf`, keep Access JWTs short-lived (5–15 min).
- **Refresh Token Rotation:** Rotate on every use; detect reuse of an already-rotated token to revoke the entire token family.
- **Web Storage Rule:** Prefer `HttpOnly` cookies (or BFF pattern) over `localStorage` for sensitive tokens.
- **1-Minute Spoken Interview Answer:** "Server-side sessions store user state in a central store like Redis and send only a random high-entropy session ID in an `HttpOnly`, `Secure`, `SameSite` cookie—giving instant revocation and keeping payloads private. Stateless JWTs embed signed claims directly in the token so microservices can verify them locally via public keys without hitting a session store, which is great for distributed APIs. However, JWTs are Base64URL-encoded, not encrypted, and can't be revoked before expiry without adding state. In modern web apps, we combine both using short-lived 5-to-15-minute Access JWTs paired with `HttpOnly` rotating Refresh Tokens—or a Backend-for-Frontend that keeps tokens out of browser JavaScript entirely."

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] When would you choose server-side sessions over JWTs?</summary>

- **Concise Answer (2–5 sentences):** Choose server-side sessions when you have a single web application or BFF architecture and need **instant revocation** (immediate logout, forced session termination on password change), minimal header overhead, and zero risk of leaking claims to the client. Use JWTs when multiple independent microservices or third-party APIs need to verify identity/scopes without a shared session lookup.
- **Go Deeper:** Even with microservices, a BFF can hold a traditional session cookie facing the browser and mint short-lived internal JWTs behind the gateway.
- **Likely Follow-Up:** What is the main operational cost of server-side sessions? *Answer:* Operating a shared, highly available session store (like Redis Cluster) across regions.
- **Common Trap:** Picking JWTs for a simple monolith "for scale" while losing easy logout/revocation.
</details>

<details>
<summary>2. [Basic] Are JWTs encrypted? What happens if you put sensitive data in a JWT payload?</summary>

- **Concise Answer (2–5 sentences):** No—standard JWTs (JWS) are only **Base64URL-encoded** and cryptographically signed, not encrypted. Anyone who intercepts the token (or any script on the client) can decode and read the JSON payload in plaintext, so you must never store secrets, passwords, or unnecessary PII inside a JWS.
- **Go Deeper:** If confidentiality of claims is required, use **JWE (JSON Web Encryption)** or keep sensitive attributes server-side and put only an opaque `sub` ID in the token.
- **Likely Follow-Up:** What does the JWT signature actually protect? *Answer:* Integrity and authenticity—proving the claims were issued by the holder of the signing key and weren't tampered with.
- **Common Trap:** Assuming HTTPS + JWT means the JWT payload is secret from the client or browser extensions.
</details>

<details>
<summary>3. [Basic] Explain `HttpOnly`, `Secure`, and `SameSite` cookie flags.</summary>

- **Concise Answer (2–5 sentences):** `HttpOnly` prevents client-side JavaScript (`document.cookie`) from reading the cookie, protecting against XSS token theft. `Secure` ensures the browser only sends the cookie over encrypted HTTPS connections. `SameSite` (`Lax` or `Strict`) restricts sending cookies on cross-site requests, mitigating Cross-Site Request Forgery (CSRF).
- **Go Deeper:** Adding the `__Host-` prefix (`__Host-session=...`) also enforces `Secure`, `Path=/`, and no `Domain` attribute, preventing subdomain cookie-injection attacks.
- **Likely Follow-Up:** Does `HttpOnly` prevent XSS from making authenticated requests? *Answer:* No—an XSS payload can still `fetch()` endpoints as the user, though it cannot exfiltrate the cookie for offline replay elsewhere.
- **Common Trap:** Thinking `HttpOnly` stops CSRF or that `SameSite=Lax` eliminates the need for CSRF tokens on state-changing `POST`s in all legacy browsers.
</details>

<details>
<summary>4. [Intermediate] What is Session Fixation, and how do you prevent it?</summary>

- **Concise Answer (2–5 sentences):** Session Fixation occurs when an attacker tricks a victim into using a known `session_id` before authentication, and the server keeps that same `session_id` after the victim logs in—giving the attacker an authenticated session. Prevention is simple: **always regenerate a brand-new `session_id`** upon login and privilege elevation, invalidating the pre-login ID.
- **Go Deeper:** Also avoid accepting session IDs in URL query parameters (`?jsessionid=...`), which leak via browser history and `Referer` headers.
- **Likely Follow-Up:** When else should a session ID be rotated? *Answer:* On MFA step-up or role escalation.
- **Common Trap:** Generating random session IDs only when a user *first visits* the homepage and reusing that ID after login.
</details>

<details>
<summary>5. [Intermediate] Explain the `alg=none` and HS256/RS256 algorithm-confusion vulnerabilities in JWTs.</summary>

- **Concise Answer (2–5 sentences):** In `alg=none` attacks, an attacker alters the JWT header to `"alg": "none"`, strips the signature, and tricks naive libraries into accepting unsigned tokens. In algorithm confusion, a server expecting `RS256` (asymmetric) is tricked by `"alg": "HS256"` (symmetric) into verifying an HMAC signature using the *public* RSA key as the HMAC secret.
- **Go Deeper:** Both are prevented by **pinning the exact expected algorithm(s)** on the server (`algorithms=["RS256"]`) and never letting the untrusted token header dictate how verification runs.
- **Likely Follow-Up:** Which modern asymmetric signing algorithm is preferred for new JWT systems? *Answer:* `EdDSA` (Ed25519) or `ES256` (ECDSA P-256) for compact signatures and strong security.
- **Common Trap:** Calling `jwt.decode()` without signature/algorithm verification or trusting `header.alg` dynamically.
</details>

<details>
<summary>6. [Intermediate] How does Refresh Token Rotation detect token theft?</summary>

- **Concise Answer (2–5 sentences):** Each refresh token is single-use: when the client calls `/refresh`, the server atomically invalidates the old refresh token and issues a new one within the same token family. If an attacker steals and uses a refresh token (or the legitimate user uses an already-rotated one), the server detects **reuse of an invalidated token** and immediately revokes the entire token family, forcing re-authentication.
- **Go Deeper:** "Atomic" matters—concurrent browser tabs refreshing simultaneously can trigger false reuse alarms unless a tiny grace window (a few seconds) or single-flight lock is handled carefully.
- **Likely Follow-Up:** How should refresh tokens be stored on the server? *Answer:* Hashed (e.g., SHA-256), never plaintext, so a database read leak doesn't hand out live refresh tokens.
- **Common Trap:** Allowing refresh tokens to be reused indefinitely without rotation or reuse detection.
</details>

<details>
<summary>7. [Advanced] Why is `localStorage` discouraged for storing Access/Refresh tokens, and what is the BFF alternative?</summary>

- **Concise Answer (2–5 sentences):** `localStorage` is accessible to any JavaScript running on the origin, so a single XSS flaw or compromised third-party npm/analytics script can steal tokens silently. The **Backend-for-Frontend (BFF)** pattern keeps OAuth/JWT tokens strictly on a thin server proxy and gives the browser only an `HttpOnly`, `Secure`, `SameSite` session cookie.
- **Go Deeper:** For SPAs without a BFF, keeping short-lived Access Tokens only in JavaScript memory (lost on reload, refreshed via an `HttpOnly` refresh cookie) is safer than `localStorage`.
- **Likely Follow-Up:** Does moving tokens to `HttpOnly` cookies re-introduce CSRF? *Answer:* Yes—so pair it with `SameSite=Lax`/`Strict` and CSRF tokens/custom headers on state-changing requests.
- **Common Trap:** Claiming "we don't have XSS" while bundling dozens of third-party scripts without strict CSP.
</details>

<details>
<summary>8. [Advanced] How can you support immediate revocation in a JWT-based microservices system without losing all stateless benefits?</summary>

- **Concise Answer (2–5 sentences):** Use very short-lived Access JWTs (e.g., 5 minutes) to bound risk for routine calls, and pair them with a lightweight **token-revocation cache** (e.g., a small Redis set or Bloom filter of revoked `jti` IDs / per-user `revoked_before` timestamps) checked only at the API gateway or on high-sensitivity endpoints (password change, wire transfer).
- **Go Deeper:** Storing a `min_iat` (minimum issued-at timestamp) per user in a fast in-memory cache lets you invalidate *all* active JWTs for a user on password reset with a single tiny record.
- **Likely Follow-Up:** What is the `jti` claim? *Answer:* JWT ID—a unique identifier for a specific token instance used for revocation or replay tracking.
- **Common Trap:** Issuing 30-day stateless JWTs with no revocation story at all.
</details>

## 13. Practice Problems with Solutions

**Problem 1:** A web app stores a 30-day Access JWT in `localStorage` and sets `alg` verification dynamically from the JWT header. List 3 critical flaws and how to fix each.

<details>
<summary>Solution</summary>

1. **30-day Access JWT:** Too long without revocation. *Fix:* 5–15 min Access JWT + rotating Refresh Token.
2. **`localStorage` storage:** Exposed to XSS. *Fix:* Use `HttpOnly`, `Secure`, `SameSite` cookies (or BFF pattern).
3. **Dynamic `alg` from header:** Vulnerable to `alg=none` and HS256/RS256 confusion. *Fix:* Hardcode/pin allowed `alg` (e.g., `ES256`) on the server.
</details>

**Problem 2:** A user logs in, and their browser already had an anonymous cart cookie `sid=abc123`. After login, the server keeps `sid=abc123` and attaches `user_id=42` to it in Redis. Name the vulnerability and the fix.

<details>
<summary>Solution</summary>

- **Vulnerability:** **Session Fixation**.
- **Fix:** Generate a brand-new high-entropy `session_id` upon login, migrate any needed cart state, and delete `abc123`.
</details>

## 14. Further Reading
- [IETF RFC 7519: JSON Web Token (JWT)](https://datatracker.ietf.org/doc/html/rfc7519)
- [IETF RFC 8725: JSON Web Token Best Current Practices](https://datatracker.ietf.org/doc/html/rfc8725)
- [OWASP Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)
- [Auth Patterns (`06-project-patterns/auth/`)](../../../06-project-patterns/auth/README.md)

---
**Navigation:** [Previous: SSO, SAML, OAuth, and OIDC](./01-sso-saml-oauth-oidc.md) | [Module Index](./README.md) | [Next: Authorisation Models](./03-authorisation-models.md)
