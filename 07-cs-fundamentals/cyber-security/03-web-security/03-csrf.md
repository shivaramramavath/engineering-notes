# Cross-Site Request Forgery (CSRF)

> **Summary:** Cross-Site Request Forgery (CSRF) is a confused-deputy attack (`A01:2025`) where a malicious third-party site causes an authenticated user's browser to send an unintended state-changing request, prevented by anti-CSRF tokens, `SameSite` cookies, and Fetch Metadata checks.

| Attribute | Details |
| :--- | :--- |
| **Subject** | Cyber Security |
| **Level** | Beginner |
| **Prerequisites** | [Cross-Site Scripting (XSS)](./02-xss.md) |
| **Interview Importance** | Editorial judgement: Core |
| **Estimated Time** | 20–25 min |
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
**Cross-Site Request Forgery (CSRF)** (CWE-352, mapped under **`A01:2025` Broken Access Control**) occurs when a third-party website tricks a victim's browser into submitting an unintended HTTP request (such as changing an email address or transferring funds) to a target web application where the victim is currently logged in. Because browsers automatically attach ambient credentials (like session cookies) to cross-site requests, the target server cannot distinguish the forged request from a legitimate user action unless explicit CSRF protections are enforced.

---

## 2. Why It Exists
HTTP is stateless, so browsers store session identifiers in **cookies** and automatically include them on every request to the matching domain—even when the request originates from a form submission or `<img>`/`<form>` element on a completely different site. Without verifying user intent (via a secret token or browser origin/fetch-site metadata), the server mistakes an ambient cookie for intentional authorisation.

---

## 3. Intuition & Analogy
Imagine you have a VIP wristband that lets you walk into your bank and sign withdrawal slips without showing ID again. A stranger outside hands you a sealed envelope and asks you to drop it in the bank's mailbox on your way in—except the envelope contains a pre-filled instruction signed in your name because your wristband automatically stamped it. **Anti-CSRF tokens** are like a unique one-time code printed inside the bank's lobby that only someone actually standing inside the lobby can read and write onto the slip.

---

## 4. How It Works
```mermaid
sequenceDiagram
    participant U as User's Browser
    participant T as Trusted App (bank.example)
    participant E as Untrusted Site (evil.example)

    U->>T: 1. Log in -> receives Session Cookie
    U->>E: 2. User visits third-party page
    E-->>U: 3. Page auto-submits hidden POST form to bank.example
    U->>T: 4. Browser sends POST + Session Cookie automatically
    Note over T: Without CSRF protection: action executes!<br/>With CSRF token + SameSite: rejected (403)
```

### Core Defences
1. **Synchroniser Token Pattern (Anti-CSRF Token):** The server generates a cryptographically random, per-session (or per-request) secret token, embeds it in the form/meta tag, and verifies it in constant time on every state-changing request (`POST`, `PUT`, `PATCH`, `DELETE`).
2. **`SameSite` Cookie Attribute:**
   - `SameSite=Lax` (modern browser default): Cookie is withheld on cross-site `POST` forms/AJAX, while still sent on top-level `GET` navigations (links).
   - `SameSite=Strict`: Cookie is never sent on any cross-site request (even clicking a link from an email).
3. **Fetch Metadata (`Sec-Fetch-Site`):** Modern browsers send `Sec-Fetch-Site: cross-site` on cross-origin requests; servers can reject state-changing requests where `Sec-Fetch-Site` is `cross-site`.
4. **Custom Request Headers + CORS:** Sending `Authorization: Bearer <token>` (not stored in a cookie) or requiring a custom header like `X-Requested-With` forces a CORS preflight, which untrusted origins fail unless explicitly allowed.

---

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Ambient Credentials** | Credentials automatically attached by the browser (cookies, HTTP Basic Auth, client TLS certs) without explicit JavaScript action. |
| **Synchroniser Token** | A server-generated secret token tied to the user's session that must be submitted with state-changing requests. |
| **Double-Submit Cookie** | Stateless CSRF pattern where a random token is sent both in a cookie and in a request header/body, and the server verifies they match (best paired with HMAC-signed tokens). |
| **`SameSite=Lax` / `Strict`** | Cookie attributes controlling whether cookies are sent on cross-site requests. |
| **State-Changing Request** | Any request that creates, updates, or deletes server state (`POST`, `PUT`, `PATCH`, `DELETE`—and never `GET`). |

---

## 6. Worked Example / Numerical
Consider an email-change endpoint `POST /account/email`:

**Vulnerable configuration:**
- Session cookie: `Set-Cookie: sid=abc123; HttpOnly; Secure` (no `SameSite`, no CSRF token).
- A third-party page submits a hidden `<form method="POST" action="https://app.example/account/email">`.
- Browser attaches `Cookie: sid=abc123`, and the server updates the email.

**Hardened configuration (layered):**
1. Set cookie with `SameSite=Lax; Secure; HttpOnly`:
   ```http
   Set-Cookie: sid=abc123; Path=/; HttpOnly; Secure; SameSite=Lax
   ```
2. Server generates a 128-bit (16-byte) CSPRNG token bound to the session and renders it in the form:
   ```html
   <form method="POST" action="/account/email">
     <input type="hidden" name="csrf_token" value="9f8e7d6c5b4a3210...">
     <input type="email" name="email" required>
     <button type="submit">Update</button>
   </form>
   ```
3. Server middleware checks:
   - Method is not `GET`/`HEAD` for state changes.
   - `Sec-Fetch-Site` (if present) is `same-origin` or `same-site`.
   - Submitted `csrf_token` matches `session.csrf_token` using constant-time comparison; otherwise return `403 Forbidden`.

---

## 7. Advantages, Disadvantages & Trade-Offs
| Control | Pros | Cons / Trade-Offs |
| :--- | :--- | :--- |
| **Synchroniser CSRF Token** | Works across all browsers; blocks even same-site sibling subdomains if scoped carefully | Requires server-side session state |
| **Signed Double-Submit Cookie** | Stateless (no session storage needed) | Must be HMAC-bound to session ID/user to prevent cookie-tossing from subdomains |
| **`SameSite=Lax` Cookies** | Zero code changes in forms; blocks cross-site `POST`s | Does not protect if state changes happen over `GET`, or from compromised sibling subdomains (`sub.example.com` is "same-site"!) |
| **`Bearer` Token in `Authorization` Header** | Immune to CSRF (not an ambient credential) | Must be stored safely (e.g., in memory) because `localStorage` is readable by XSS |

---

## 8. Comparison Table
| Aspect | CSRF | XSS |
| :--- | :--- | :--- |
| **What It Abuses** | Browser's automatic sending of session cookies | Browser's trust in content from the target origin |
| **Can Attacker Read the Response?** | **No** (blocked by Same-Origin Policy) | **Yes** (runs inside the same origin) |
| **Needs User to Be Logged In?** | Usually yes (to abuse their session) | Not necessarily |
| **Primary Defence** | CSRF tokens + `SameSite` cookies + Fetch Metadata | Context-aware output encoding + CSP |

---

## 9. Real-World Usage
- **Web Frameworks:** Django (`CsrfViewMiddleware`), Rails (`protect_from_forgery`), and Spring Security enable Synchroniser Token verification by default on non-idempotent HTTP methods.
- **SPAs + APIs:** Modern SPAs using cookie-based auth pair `SameSite=Lax` cookies with a custom header or CSRF token cookie, or use `Authorization: Bearer` tokens in memory with OAuth2/OIDC.
- **Re-authentication for High-Risk Actions:** Sensitive actions (password change, adding MFA keys, wire transfers) require current password or step-up MFA in addition to CSRF protection.

---

## 10. Common Misconceptions
1. **"Using `POST` instead of `GET` prevents CSRF."** — False. A third-party HTML `<form method="POST">` can auto-submit cross-origin without needing JavaScript or CORS.
2. **"Using JSON (`Content-Type: application/json`) alone prevents CSRF."** — Mostly true in modern browsers *only if* the server strictly rejects `text/plain` and `application/x-www-form-urlencoded` (check `Content-Type` header!), because an HTML form can send `text/plain` with JSON-shaped body text.
3. **"`SameSite=Lax` protects against all CSRF, including `GET`."** — False. If your app mutates state on a `GET` endpoint (e.g., `GET /delete?id=5`), `SameSite=Lax` *still sends the cookie* on top-level link clicks!

---

## 11. Quick Revision
- **CSRF** tricks an authenticated user's browser into sending unintended state-changing requests using ambient cookies.
- **Never mutate state on `GET` requests** (violates HTTP semantics and bypasses `SameSite=Lax`).
- **Primary defences:** **Synchroniser anti-CSRF tokens**, **`SameSite=Lax`/`Strict` cookies**, and **`Sec-Fetch-Site` (Fetch Metadata)** checks.
- **CORS does NOT block simple cross-site `<form>` POSTs**—it only blocks reading the response.
- **XSS defeats CSRF tokens**, because an XSS script on the same origin can read the token and submit it.
- **1-Minute Spoken Interview Answer:** "CSRF happens when a third-party site tricks an authenticated user's browser into sending a state-changing request to a target app, taking advantage of the browser automatically attaching session cookies. The attacker can't read the response due to the Same-Origin Policy, but the server still executes the action. We prevent it with layered controls: never mutating state on GET requests, enforcing per-session anti-CSRF tokens validated in constant time, setting `SameSite=Lax` or `Strict` on session cookies, and checking `Sec-Fetch-Site` Fetch Metadata headers."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What is CSRF, and why do browsers allow the forged request to be sent?</summary>

- **Concise Answer (2–5 sentences):** CSRF is an attack where a malicious website causes a logged-in user's browser to send an unintended state-changing request to another site. Browsers allow cross-site navigation and form submissions for web compatibility, and they automatically attach matching cookies to those requests. Without an anti-CSRF token or `SameSite` restriction, the server treats the request as intentional.
- **Go Deeper:** The Same-Origin Policy stops the attacker from *reading* the server's response, not from *sending* the simple request.
- **Likely Follow-Up:** *Does CSRF work if the user is logged out?* — Generally no, because there is no active authenticated session to abuse.
- **Common Trap:** Thinking CORS blocks `<form>` submissions—CORS only governs JavaScript access to responses and non-simple requests.
</details>

<details>
<summary>2. [Basic] Why must `GET` requests never perform state-changing operations?</summary>

- **Concise Answer (2–5 sentences):** According to HTTP semantics (RFC 9110), `GET` must be safe and idempotent. From a security standpoint, `SameSite=Lax` cookies are still attached on top-level `GET` navigations (such as clicking a link or redirecting), and `GET` endpoints can even be triggered by `<img>` tags. Putting state changes on `GET` bypasses `SameSite=Lax` CSRF protection.
- **Go Deeper:** Caching proxies and browser prefetching can also replay `GET` URLs unexpectedly.
- **Likely Follow-Up:** *What HTTP methods should be protected by CSRF tokens?* — All state-changing methods: `POST`, `PUT`, `PATCH`, and `DELETE`.
- **Common Trap:** Relying on `SameSite=Lax` while leaving `/logout` or `/follow` as `GET` endpoints.
</details>

<details>
<summary>3. [Basic] How does `SameSite=Lax` differ from `SameSite=Strict` and `SameSite=None`?</summary>

- **Concise Answer (2–5 sentences):** `SameSite=Strict` never sends the cookie on any cross-site request, even when clicking a link from another site. `SameSite=Lax` withholds the cookie on cross-site `POST` forms, iframes, and `fetch()` calls, but sends it on safe top-level `GET` navigations. `SameSite=None` sends the cookie on all cross-site requests and requires the `Secure` attribute (HTTPS).
- **Go Deeper:** `SameSite=Lax` is the practical default for session cookies so users clicking a link from an email or search engine stay logged in.
- **Likely Follow-Up:** *Does `SameSite=Lax` protect against a compromised sibling subdomain?* — No; `a.example.com` and `b.example.com` are **same-site** (same eTLD+1), even though they are different origins.
- **Common Trap:** Confusing "same-site" (registrable domain) with "same-origin" (scheme + host + port).
</details>

<details>
<summary>4. [Intermediate] Explain the Synchroniser Token Pattern vs. Double-Submit Cookie Pattern.</summary>

- **Concise Answer (2–5 sentences):** In the Synchroniser Token Pattern, the server stores a random CSRF token in the user's session and compares it against the token submitted in the form or custom header. In the Double-Submit Cookie Pattern, the server avoids session storage by sending the token in a cookie and requiring the client to echo the same value in a header or form field. To prevent subdomain cookie-tossing attacks, Double-Submit tokens should be HMAC-signed and bound to the user's session ID.
- **Go Deeper:** Both patterns rely on the fact that a third-party origin cannot read cookies or HTML tokens from the target origin due to the Same-Origin Policy.
- **Likely Follow-Up:** *Why can't the CSRF cookie in Double-Submit be `HttpOnly` if client JS reads it?* — If SPA JavaScript must read the cookie to copy it into a header (like `X-XSRF-TOKEN`), that specific CSRF cookie cannot be `HttpOnly`, though the actual *session* cookie still should be `HttpOnly`.
- **Common Trap:** Implementing naive Double-Submit without HMAC binding, which can be bypassed if an attacker can set a cookie from a sibling subdomain.
</details>

<details>
<summary>5. [Intermediate] Why doesn't `Access-Control-Allow-Origin` (CORS) alone prevent CSRF?</summary>

- **Concise Answer (2–5 sentences):** CORS prevents cross-origin JavaScript from *reading* responses and triggers a preflight `OPTIONS` check for custom headers or `application/json` payloads. However, a "simple request" (such as an HTML `<form method="POST">` with `application/x-www-form-urlencoded` or `text/plain`) is sent *without* a preflight check. If the server executes the action before checking headers, the CSRF succeeds even though the attacker cannot read the response.
- **Go Deeper:** Requiring `Content-Type: application/json` strictly on the server *and* rejecting `text/plain` or form-encoded bodies forces a CORS preflight for cross-origin `fetch()`, which helps block simple-form CSRF.
- **Likely Follow-Up:** *What happens if an API sets `Access-Control-Allow-Origin: *` with `Access-Control-Allow-Credentials: true`?* — Browsers reject that combination by spec, but reflecting an arbitrary `Origin` header with `Credentials: true` is a severe vulnerability allowing cross-origin data theft.
- **Common Trap:** Assuming "we didn't enable CORS, so we are immune to CSRF."
</details>

<details>
<summary>6. [Intermediate] How do Fetch Metadata headers (`Sec-Fetch-Site`) help prevent CSRF?</summary>

- **Concise Answer (2–5 sentences):** Modern browsers automatically attach `Sec-Fetch-*` headers (such as `Sec-Fetch-Site: cross-site`, `same-origin`, `same-site`, or `none`) that client-side JavaScript cannot spoof. A server can enforce a simple stateless policy: reject any state-changing request where `Sec-Fetch-Site` is `cross-site`.
- **Go Deeper:** Because older browsers or non-browser API clients may omit `Sec-Fetch-Site`, Fetch Metadata works best alongside `SameSite` cookies and CSRF tokens.
- **Likely Follow-Up:** *Can an attacker spoof `Sec-Fetch-Site` from JavaScript?* — No; `Sec-` prefixed headers are forbidden header names in the Fetch spec.
- **Common Trap:** Blocking requests when `Sec-Fetch-Site` is absent if legitimate mobile/CLI clients also call that endpoint.
</details>

<details>
<summary>7. [Intermediate] Why do `Authorization: Bearer <token>` APIs generally not need CSRF protection?</summary>

- **Concise Answer (2–5 sentences):** Because `Authorization: Bearer` headers are not ambient credentials—the browser does not attach them automatically to cross-site requests. An explicit JavaScript call is required to read and attach the token, which a third-party origin cannot do.
- **Go Deeper:** However, if the API *also* accepts a fallback session cookie, or if the Bearer token is stored in a cookie, CSRF risk returns immediately.
- **Likely Follow-Up:** *What is the trade-off of storing JWTs in `localStorage` vs. `HttpOnly` cookies?* — `localStorage` avoids CSRF but exposes the token to XSS; `HttpOnly` cookies protect against token theft via XSS but require CSRF protection.
- **Common Trap:** Thinking "our API uses JWTs so we're safe from CSRF" when the JWT is actually stored in a cookie.
</details>

<details>
<summary>8. [Advanced] Explain Login CSRF and why it matters.</summary>

- **Concise Answer (2–5 sentences):** Login CSRF occurs when an attacker forces a victim's browser to log in to an account controlled by the attacker on a target site. If the victim doesn't notice and proceeds to enter personal data, payment methods, or search history into that session, the attacker can later log into that same account and view it.
- **Go Deeper:** Pre-login sessions should still issue a CSRF token (bound to a pre-auth anonymous session or signed double-submit cookie) and verify it on the login `POST` endpoint, then rotate the session ID upon successful authentication.
- **Likely Follow-Up:** *Why do many apps skip CSRF on `/login`?* — Developers assume pre-auth endpoints have no session to protect, overlooking account-binding/privacy risks.
- **Common Trap:** Rotating the session ID on login without protecting the login form itself.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** An API endpoint `POST /api/transfer` accepts JSON, sets `SameSite=Lax` on its session cookie, and does not check `Content-Type` (it parses the raw body as JSON regardless of `Content-Type`). Is it vulnerable to CSRF?
- **Solution:**
  - `SameSite=Lax` blocks cross-site `POST` cookies in modern browsers, which helps.
  - However, relying solely on `SameSite=Lax` leaves legacy browsers and compromised sibling subdomains exposed, and failing to enforce `Content-Type: application/json` allows simple `text/plain` `<form>` submissions to reach the parser.
  - **Fix:** Enforce `Content-Type: application/json`, check `Sec-Fetch-Site`, and require an anti-CSRF token or custom header.

**Problem 2:** A developer changes `GET /account/delete` to `POST /account/delete` to fix CSRF, without adding a CSRF token or `SameSite` cookie. Did they fix CSRF?
- **Solution:** **No.** A third-party page can still auto-submit a hidden `<form method="POST" action="...">` with the browser attaching the session cookie.

---

## 14. Further Reading
- [OWASP Cross-Site Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)
- [MDN: SameSite Cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Set-Cookie#samesitesamesite-value)
- [web.dev: Protect your resources from web attacks with Fetch Metadata](https://web.dev/articles/fetch-metadata)

---
**Navigation:** [Previous: Cross-Site Scripting (XSS)](./02-xss.md) | [Module Index](./README.md) | [Next: Server-Side Request Forgery (SSRF)](./04-ssrf.md)
