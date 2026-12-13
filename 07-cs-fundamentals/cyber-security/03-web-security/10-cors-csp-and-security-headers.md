# CORS, CSP & Security Headers

> **Summary:** HTTP security headers—including CORS, Content Security Policy (CSP), HSTS, `X-Content-Type-Options`, and `Referrer-Policy`—instruct browsers to enforce strict origin isolation, transport security, and script-execution boundaries as defence in depth (`A02:2025`).

| Attribute | Details |
| :--- | :--- |
| **Subject** | Cyber Security |
| **Level** | Intermediate |
| **Prerequisites** | [Cross-Site Scripting (XSS)](./02-xss.md), [Cross-Site Request Forgery (CSRF)](./03-csrf.md), [Clickjacking](./09-clickjacking.md) |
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
**Browser security headers** are HTTP response headers sent by a web server (or reverse proxy/CDN) that configure the browser's built-in security policies for that origin:
- **CORS (Cross-Origin Resource Sharing):** Controlled relaxation of the Same-Origin Policy (SOP) so authorised cross-origin JavaScript can read API responses.
- **CSP (Content Security Policy):** Allowlist governing where scripts, styles, images, and frames may load from, plus `frame-ancestors` and `base-uri`.
- **HSTS (`Strict-Transport-Security`):** Forces browsers to connect strictly over HTTPS, preventing SSL-stripping downgrades.
- **`X-Content-Type-Options: nosniff`:** Disables MIME-type sniffing.
- **`Referrer-Policy`:** Controls how much URL path/query metadata is leaked in the `Referer` header when navigating away.

---

## 2. Why It Exists
Browsers enforce the **Same-Origin Policy (SOP)** by default, where an **origin** is the exact tuple `(scheme, host, port)`. However, modern apps legitimately span multiple origins (e.g., `app.example` calling `api.example`), load third-party assets, or face downgrade/XSS/framing threats. Security headers give servers a declarative way to tighten browser behaviour (`CSP`, `HSTS`, `nosniff`) or safely relax SOP (`CORS`) without guesswork.

---

## 3. Intuition & Analogy
Think of the browser as a **security-conscious embassy**. By default (Same-Origin Policy), visitors from other countries (`evil.example`) cannot read documents inside `app.example`. **CORS** is a formal guest list at the embassy gate specifying *exactly* which partner origin may read responses. **CSP** is the embassy's internal rulebook saying *"Only staff wearing a valid one-time cryptographic badge (nonce) may run instructions here."* **HSTS** is a rule that says *"Never travel to this embassy on an unencrypted road—always use the armoured HTTPS highway."*

---

## 4. How It Works
```mermaid
sequenceDiagram
    participant B as Browser (https://app.example)
    participant A as API (https://api.example)

    Note over B,A: Non-simple request (e.g. Authorization header or application/json)
    B->>A: 1. OPTIONS /data (Origin: https://app.example, Access-Control-Request-Headers: authorization)
    A-->>B: 2. 204 No Content (Access-Control-Allow-Origin: https://app.example,<br/>Access-Control-Allow-Credentials: true)
    B->>A: 3. GET /data (Origin: https://app.example)
    A-->>B: 4. 200 OK + Data (readable by JS only if ACAO matches!)
```

### Critical CORS Misconfiguration to Avoid
Never blindly reflect the incoming `Origin` header into `Access-Control-Allow-Origin` alongside `Access-Control-Allow-Credentials: true`, and never use weak substring/regex checks like `origin.endsWith("example.com")` (which matches `evilexample.com`!). Always validate against an **exact origin allowlist**.

---

## 5. Key Terms
| Term | Definition |
| :--- | :--- |
| **Origin** | Exact `(scheme, host, port)` tuple (e.g., `https://app.example:443`). |
| **Same-Origin Policy (SOP)** | Browser rule blocking scripts on Origin A from reading responses/DOM of Origin B. |
| **CORS Preflight** | Automatic `OPTIONS` request sent by the browser before non-simple cross-origin requests to check server permission. |
| **CSP Nonce** | A cryptographically random per-response token (`nonce-r4nd0m`) allowing only `<script nonce="...">` tags with the matching value. |
| **HSTS (`Strict-Transport-Security`)** | Header telling browsers to automatically upgrade `http://` to `https://` for `max-age` seconds and refuse untrusted cert bypasses. |

---

## 6. Worked Example / Numerical
Consider a hardened production HTTP response header baseline for `https://app.example`:

```http
Strict-Transport-Security: max-age=31536000; includeSubDomains; preload
Content-Security-Policy: default-src 'self'; script-src 'self' 'nonce-K9x2mPq8...'; object-src 'none'; base-uri 'self'; frame-ancestors 'none'; form-action 'self'
X-Content-Type-Options: nosniff
Referrer-Policy: strict-origin-when-cross-origin
Permissions-Policy: geolocation=(), microphone=(), camera=()
```

And for `https://api.example` serving `https://app.example` with credentials:
```http
Access-Control-Allow-Origin: https://app.example
Access-Control-Allow-Credentials: true
Access-Control-Allow-Methods: GET, POST, PATCH, DELETE
Access-Control-Allow-Headers: Authorization, Content-Type
Vary: Origin
```
Notice `Vary: Origin`: whenever `Access-Control-Allow-Origin` is set dynamically from an allowlist, `Vary: Origin` prevents CDNs/caches from caching Origin A's CORS header and serving it to Origin B.

---

## 7. Advantages, Disadvantages & Trade-Offs
| Header | Primary Benefit | Trade-Off / Caveat |
| :--- | :--- | :--- |
| **Strict CSP (`nonce` / `strict-dynamic`)** | Strong XSS defence-in-depth | Requires refactoring inline `<script>` / `onclick="..."` handlers |
| **CORS Allowlist** | Enables safe cross-origin SPAs | Misconfigured `Origin` reflection + `Credentials: true` leaks private data |
| **HSTS (`includeSubDomains`)** | Stops SSL-stripping MitM | If *any* subdomain lacks valid HTTPS, users are locked out until `max-age` expires |
| **`Referrer-Policy: strict-origin-when-cross-origin`** | Prevents leaking tokens/IDs in URL paths to third parties | Third-party analytics only see your origin, not full path |

---

## 8. Comparison Table
| Header | Threat Mitigated | Common Mistake |
| :--- | :--- | :--- |
| **CORS (`Access-Control-Allow-Origin`)** | Cross-origin data theft | Reflecting arbitrary `Origin` with `Allow-Credentials: true` |
| **CSP (`script-src`, `frame-ancestors`)** | XSS impact, Clickjacking | Using `'unsafe-inline'`, `'unsafe-eval'`, or forgetting `frame-ancestors` |
| **HSTS (`Strict-Transport-Security`)** | SSL stripping / HTTP downgrade | Setting `includeSubDomains` before all subdomains have HTTPS |
| **`X-Content-Type-Options: nosniff`** | MIME-confusion script execution | Omitting `Content-Type` header |
| **`Referrer-Policy`** | URL path/query leakage in `Referer` | Leaving unsafe defaults on sensitive password-reset/token URLs |

---

## 9. Real-World Usage
- **CSP Rollout via `Report-Only`:** Teams deploy `Content-Security-Policy-Report-Only` with `report-to` first to collect violation telemetry in production without breaking legitimate scripts, then switch to enforcing mode once clean.
- **CDN / Reverse Proxy Enforcement:** Platforms like Cloudflare, Nginx, and AWS CloudFront inject `HSTS`, `X-Content-Type-Options: nosniff`, and `Referrer-Policy` uniformly at the edge.

---

## 10. Common Misconceptions
1. **"CORS stops attackers from calling my API with `curl` or Python."** — False! CORS is enforced *only by web browsers* to protect users' browsers from malicious websites reading responses. Non-browser clients ignore CORS completely; always enforce server-side authentication and authorisation (`A01:2025`).
2. **"`Access-Control-Allow-Origin: *` allows any site to read authenticated cookie responses."** — False by spec: browsers forbid `Access-Control-Allow-Credentials: true` when `ACAO` is `*`. The real danger is dynamically reflecting `Origin` + `Allow-Credentials: true`.
3. **"CSP replaces HTML output encoding."** — False. CSP is defence-in-depth; always fix the root XSS bug with context-aware encoding.

---

## 11. Quick Revision
- **Origin** = `(scheme, host, port)`. **Same-Origin Policy (SOP)** blocks cross-origin reads by default.
- **CORS** selectively relaxes SOP; validate `Origin` against an **exact allowlist** and include **`Vary: Origin`**. Never reflect arbitrary `Origin` with `Access-Control-Allow-Credentials: true`.
- **CSP** mitigates XSS (`nonce`/`hash`, no `unsafe-inline`, `object-src 'none'`, `base-uri 'self'`) and Clickjacking (`frame-ancestors`). Deploy safely with `Report-Only` first.
- **HSTS** locks browsers to HTTPS; test before adding `includeSubDomains` and `preload`.
- **`X-Content-Type-Options: nosniff`** blocks MIME sniffing; **`Referrer-Policy`** prevents URL leakage.
- **1-Minute Spoken Interview Answer:** "Browser security headers provide defence-in-depth around origin isolation, transport security, and script execution. CORS safely relaxes the Same-Origin Policy using an exact origin allowlist and `Vary: Origin`—never reflecting arbitrary `Origin` headers with `Allow-Credentials: true`, and remembering CORS is a browser control, not server auth. CSP mitigates XSS and clickjacking using per-request nonces, `object-src 'none'`, and `frame-ancestors 'none'`, rolled out safely via `Report-Only`. Finally, HSTS prevents HTTP downgrade attacks, `X-Content-Type-Options: nosniff` stops MIME sniffing, and `Referrer-Policy` prevents URL path leakage."

---

## 12. Interview Questions with Answers

<details>
<summary>1. [Basic] What defines a browser "origin," and how does "same-origin" differ from "same-site"?</summary>

- **Concise Answer (2–5 sentences):** An **origin** is the exact combination of scheme, host, and port (e.g., `https://app.example:443`). Two URLs are **same-origin** only if all three match. **Same-site** is broader and refers to the registrable domain (eTLD+1, like `example.com`), so `a.example.com` and `b.example.com` are same-site but cross-origin.
- **Go Deeper:** The Same-Origin Policy and CORS operate on *origins*, whereas `SameSite` cookies operate on *sites*.
- **Likely Follow-Up:** *Are `http://app.example` and `https://app.example` same-origin?* — No, their schemes differ.
- **Common Trap:** Thinking `api.example.com` and `www.example.com` are same-origin.
</details>

<details>
<summary>2. [Basic] Does CORS protect an API from unauthorised `curl` or script access?</summary>

- **Concise Answer (2–5 sentences):** No. CORS is purely a browser-enforced policy that prevents a malicious website opened in a victim's browser from reading cross-origin responses. Command-line tools like `curl`, Python scripts, and servers do not enforce CORS at all. APIs must always enforce authentication and authorisation (`A01:2025`) on the server.
- **Go Deeper:** Similarly, CORS preflight (`OPTIONS`) does not stop simple `<form>` POSTs—that's why CSRF protection is still required for cookie-authenticated endpoints.
- **Likely Follow-Up:** *When is `Access-Control-Allow-Origin: *` actually safe?* — Only on truly public, unauthenticated resources (like public fonts or open read-only data) where `Allow-Credentials` is false.
- **Common Trap:** Treating CORS as an authentication or firewall mechanism.
</details>

<details>
<summary>3. [Basic] What does `Strict-Transport-Security` (HSTS) do, and why is it needed if the server already redirects HTTP to HTTPS?</summary>

- **Concise Answer (2–5 sentences):** A server's HTTP-to-HTTPS `301` redirect only happens *after* the browser sends the initial unencrypted HTTP request, which an on-path attacker can intercept (SSL stripping). Once a browser receives the HSTS header over HTTPS, it remembers for `max-age` seconds to upgrade all future `http://` links internally to `https://` *before* sending any packet, and refuses to let users click through invalid certificate warnings.
- **Go Deeper:** Adding the domain to the browser **HSTS Preload** list protects even the very first visit.
- **Likely Follow-Up:** *What happens if you set `includeSubDomains` when an internal dev subdomain only has HTTP?* — Browsers will refuse to connect to that subdomain over HTTP.
- **Common Trap:** Assuming a `301` redirect alone stops SSL stripping on repeat visits.
</details>

<details>
<summary>4. [Intermediate] Why is reflecting the `Origin` header into `Access-Control-Allow-Origin` with `Allow-Credentials: true` a critical bug?</summary>

- **Concise Answer (2–5 sentences):** If a server echoes back whatever `Origin` header the client sends alongside `Access-Control-Allow-Credentials: true`, any malicious website (`https://evil.example`) can make credentialed `fetch()` requests from a logged-in victim's browser and read private API responses (like profile data, PII, or CSRF tokens). Always compare `Origin` against an exact allowlist of trusted origins.
- **Go Deeper:** Also avoid naive regexes like `^https://.*example\.com$` (matches `evil-example.com`) or allowing `Origin: null` (which sandboxed iframes can produce).
- **Likely Follow-Up:** *Why should you also send `Vary: Origin`?* — So intermediate caches/CDNs don't serve a cached `ACAO: https://app.example` response to a request from a different origin.
- **Common Trap:** Thinking `Allow-Credentials: true` only matters for cookies—it also applies to HTTP Auth and client TLS certificates.
</details>

<details>
<summary>5. [Intermediate] What makes a CSP "strict," and why does `'unsafe-inline'` weaken it?</summary>

- **Concise Answer (2–5 sentences):** A strict CSP blocks arbitrary inline scripts and `eval()`, requiring every legitimate `<script>` to carry a fresh cryptographically random per-request `nonce` (or SHA-256 hash), setting `object-src 'none'` (disabling plugins), `base-uri 'self'` (preventing `<base>` hijacking), and `frame-ancestors 'none'`. Adding `'unsafe-inline'` tells the browser to execute any inline `<script>` or `onclick` handler—completely defeating CSP's XSS protection.
- **Go Deeper:** `'strict-dynamic'` lets a nonce-trusted root script dynamically load its own dependencies without listing every CDN domain.
- **Likely Follow-Up:** *How do you roll out a strict CSP on a legacy app without breaking production?* — Start with `Content-Security-Policy-Report-Only` and a `report-to` endpoint to fix violations before enforcing.
- **Common Trap:** Copying a permissive CSP with `'unsafe-inline' 'unsafe-eval' https:` and assuming XSS is mitigated.
</details>

<details>
<summary>6. [Intermediate] What is the purpose of `Referrer-Policy: strict-origin-when-cross-origin`?</summary>

- **Concise Answer (2–5 sentences):** When a user clicks an external link on your site, the browser normally sends the full current URL in the `Referer` header—which can leak sensitive query parameters (like `?reset_token=...` or internal IDs) to third-party sites. `strict-origin-when-cross-origin` sends the full URL for same-origin requests, sends *only* the origin (`https://app.example/`) for cross-origin HTTPS requests, and sends nothing on HTTPS-to-HTTP downgrades.
- **Go Deeper:** Note that sensitive tokens (like password reset tokens) should also be placed in POST bodies or moved out of URLs quickly via redirects, never left in query strings.
- **Likely Follow-Up:** *Which `Referrer-Policy` sends nothing at all?* — `no-referrer`.
- **Common Trap:** Leaving sensitive tokens in `GET` query strings on pages with third-party images/analytics scripts.
</details>

<details>
<summary>7. [Advanced] Why does `Access-Control-Allow-Origin: null` create a security vulnerability?</summary>

- **Concise Answer (2–5 sentences):** Browsers send `Origin: null` in several untrusted contexts, including local `file://` pages and—crucially—inside `<iframe sandbox>` elements (which any attacker site can create without `allow-same-origin`). If a server allowlists `null` with `Allow-Credentials: true`, an attacker can embed a sandboxed iframe and read credentialed responses from the API.
- **Go Deeper:** Never include `"null"` in a CORS origin allowlist.
- **Likely Follow-Up:** *What other CORS header controls how long preflight `OPTIONS` responses are cached?* — `Access-Control-Max-Age` (in seconds).
- **Common Trap:** Allowing `Origin: null` because developers saw it while testing local `file://` HTML files.
</details>

<details>
<summary>8. [Advanced] Explain how `base-uri 'self'` and `object-src 'none'` prevent CSP bypasses.</summary>

- **Concise Answer (2–5 sentences):** Even if `script-src` uses nonces, if an attacker injects HTML without a nonce and `base-uri` is unrestricted, they can inject `<base href="https://evil.example/">` to hijack relative `<script src="/app.js">` URLs so they load from their server instead. Setting `base-uri 'self'` (or `'none'`) blocks that. Setting `object-src 'none'` disables legacy `<object>`/`<embed>` plugins that could otherwise execute active content.
- **Go Deeper:** Both directives do *not* fall back to `default-src` in the way developers often expect for `base-uri`, so always declare `base-uri 'self'` and `object-src 'none'` explicitly.
- **Likely Follow-Up:** *What does `form-action 'self'` do?* — Restricts where HTML `<form>` elements on the page can submit data, helping prevent injected-HTML credential exfiltration.
- **Common Trap:** Writing only `script-src 'nonce-...'` and omitting `base-uri` and `object-src`.
</details>

---

## 13. Practice Problems with Solutions

**Problem 1:** An API checks `if origin.endswith(".example.com"): res.setHeader("Access-Control-Allow-Origin", origin); res.setHeader("Access-Control-Allow-Credentials", "true")`. Is this safe?
- **Solution:** If it checks `".example.com"` with a leading dot, `notexample.com` won't match—*however*, if *any* subdomain (like `blog.example.com` or an abandoned S3 CNAME) is compromised or has XSS, it can read credentialed API responses. Better: maintain an **exact allowlist** of specific origins (`https://app.example.com`) and include `Vary: Origin`.

**Problem 2:** A site sets `Content-Security-Policy: default-src 'self'; script-src 'self' 'unsafe-inline'`. Does this stop Reflected XSS?
- **Solution:** **No.** `'unsafe-inline'` permits inline `<script>` tags and `onclick`/`onerror` attributes, negating CSP's XSS protection. **Fix:** Remove `'unsafe-inline'` and use per-request cryptographic nonces (`'nonce-...'`) plus `object-src 'none'`, `base-uri 'self'`, and `frame-ancestors 'none'`.

---

## 14. Further Reading
- [OWASP HTTP Headers Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/HTTP_Headers_Cheat_Sheet.html)
- [OWASP Content Security Policy Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Content_Security_Policy_Cheat_Sheet.html)
- [MDN: Cross-Origin Resource Sharing (CORS)](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS)

---
**Navigation:** [Previous: Clickjacking](./09-clickjacking.md) | [Module Index](./README.md) | [Next: API Security](./11-api-security.md)
