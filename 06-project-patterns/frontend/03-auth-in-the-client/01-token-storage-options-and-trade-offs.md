# Token Storage Options and Trade-Offs

> **Intent:** Choose client token storage (`HttpOnly` cookies, in-memory variables, or `localStorage`/`sessionStorage`) by explicitly trading off XSS exfiltration risk against CSRF exposure.

| Attribute | Value |
| :--- | :--- |
| **Level** | Intermediate |
| **Area** | Both |
| **Prerequisites** | [Auth State Machine](./00-auth-state-machine.md), [CSRF](../../auth/04-sessions/05-csrf.md) |
| **Datastores** | Client State (Memory, Cookies, Web Storage) |
| **Estimated Time** | 20–30 min |
| **Status** | Complete |

---

## Table of Contents
- [1. Problem](#1-problem)
- [2. The Naive Approach (and Why It Fails)](#2-the-naive-approach-and-why-it-fails)
- [3. Forces and Constraints](#3-forces-and-constraints)
- [4. The Pattern](#4-the-pattern)
- [5. Pseudocode & JavaScript Implementation](#5-pseudocode--javascript-implementation)
- [6. Sequence Diagram](#6-sequence-diagram)
- [7. Data Model & Constraints Required](#7-data-model--constraints-required)
- [8. Trace Tables (Naive vs Fixed)](#8-trace-tables-naive-vs-fixed)
- [9. Round Trips, Locks & Consistency Level](#9-round-trips-locks--consistency-level)
- [10. Failure Modes & Edge Cases](#10-failure-modes--edge-cases)
- [11. Security & Privacy Notes](#11-security--privacy-notes)
- [12. Datastore Variants](#12-datastore-variants)
- [13. Test Checklist](#13-test-checklist)
- [14. When NOT to Use It](#14-when-not-to-use-it)
- [15. Related Patterns](#15-related-patterns)
- [16. Interview Questions](#16-interview-questions)
- [17. Exercises](#17-exercises)
- [18. Summary](#18-summary)
- [19. Further Reading](#19-further-reading)

---

## 1. Problem

A SPA must store credentials across API calls and page reloads. Developers often reach for `localStorage.setItem("refresh_token", token)` because it is three lines of code and works across cross-origin APIs without CORS cookie headaches.

However, modern SPAs pull in dozens of third-party scripts (analytics, chat widgets, npm dependencies). A single Cross-Site Scripting (XSS) vulnerability anywhere in the origin can run `localStorage.getItem("refresh_token")` and exfiltrate a long-lived credential to an attacker's server—granting persistent account takeover even after the victim closes the tab.

## 2. The Naive Approach (and Why It Fails)

```js
// Naive: Persisting long-lived tokens in localStorage
async function login(email, password) {
  const res = await fetch("https://api.example.com/auth/login", {
    method: "POST",
    body: JSON.stringify({ email, password }),
  });
  const { accessToken, refreshToken } = await res.json();
  // Any XSS script or malicious npm package can read and exfiltrate both tokens
  localStorage.setItem("accessToken", accessToken);
  localStorage.setItem("refreshToken", refreshToken);
}
```

**Why it fails:**
1. **Unbounded XSS blast radius:** `localStorage` and `sessionStorage` are readable by any JavaScript executing in the same origin. An attacker does not just hijack the active session—they steal the `refreshToken` and mint new tokens indefinitely from anywhere.
2. **No `HttpOnly` or `Path` scoping:** Web Storage lacks cookie attributes like `HttpOnly`, `Secure`, `SameSite`, and `Path=/auth/refresh`.
3. **Sync across tabs exposes stale tokens:** Leaving tokens in `localStorage` without strict cleanup leaves credentials on shared/kiosk machines after closing the browser.

## 3. Forces and Constraints

- **XSS vs. CSRF trade-off:** No browser storage mechanism is simultaneously immune to XSS and CSRF; you must pick the smallest blast radius and pair it with the matching defence.
- **Persistence across reloads:** In-memory tokens disappear on `F5` reload, so persistent sessions require an `HttpOnly` refresh cookie (or BFF session cookie).
- **Least privilege per endpoint:** Refresh tokens should only be sent to `/auth/refresh`, never attached to every `GET /api/products` request.

## 4. The Pattern

Choose storage based on credential lifetime and threat model:

| Storage | XSS Exposure | CSRF Exposure | Best For |
| :--- | :--- | :--- | :--- |
| **`HttpOnly; Secure; SameSite=Lax/Strict` Cookie** | **Protected** (JS cannot read) | Needs CSRF defence (`Origin` + `SameSite` + token) | Web apps & SPAs with same-site/BFF backend |
| **In-Memory Only** | Protected on page reload, readable if XSS active | Immune (explicit `Authorization` header) | Short-lived access tokens paired with `HttpOnly` refresh cookie |
| **`localStorage` / `sessionStorage`** | **High** (any XSS script steals token) | Immune | Avoid for sensitive refresh/session tokens |

The recommended SPA split-token architecture:
1. Store the **refresh token** (or opaque session ID) in an `HttpOnly; Secure; SameSite=Lax; Path=/auth/refresh` cookie.
2. Keep the short-lived **access token** (5–15 min) in a private JavaScript closure (in-memory only), sent via `Authorization: Bearer <token>`.

```mermaid
flowchart LR
    Login["POST /auth/login"] -->|"Set-Cookie: refresh=... (HttpOnly)"| BrowserCookie["Browser Cookie Jar"]
    Login -->|"JSON: { accessToken }"| Memory["JS Closure (In-Memory)"]
    Memory -->|"Authorization: Bearer"| API["Resource API"]
    BrowserCookie -->|"Auto-sent only to /auth/refresh"| Refresh["POST /auth/refresh"]
```

## 5. Pseudocode & JavaScript Implementation

### Language-Neutral Pseudocode

```pseudo
MODULE InMemoryTokenVault
    PRIVATE accessToken = NULL

    FUNCTION setAccessToken(token)
        accessToken = token
    END FUNCTION

    FUNCTION getAccessToken()
        RETURN accessToken
    END FUNCTION

    FUNCTION clear()
        accessToken = NULL
    END FUNCTION
END MODULE

FUNCTION apiFetch(vault, url, options)
    token = vault.getAccessToken()
    headers = merge(options.headers, token ? { Authorization: "Bearer " + token } : {})
    // credentials: "include" only needed on /auth/* endpoints for HttpOnly refresh cookie
    RETURN fetch(url, { ...options, headers })
END FUNCTION
```

### Clean JavaScript Implementation

```js
// Dependency-free In-Memory Access Token Vault + Cookie-backed Refresh Adapter (ES2024+)
export function createTokenVault() {
  // Private closure variable: not attached to window, localStorage, or React state
  let accessToken = null;
  let expiresAtMs = 0;

  return Object.freeze({
    setToken(token, expiresInSeconds) {
      if (typeof token !== "string" || token.length === 0) {
        throw new TypeError("Access token must be a non-empty string");
      }
      accessToken = token;
      expiresAtMs = Date.now() + expiresInSeconds * 1000;
    },
    getToken() {
      if (!accessToken || Date.now() >= expiresAtMs) {
        return null;
      }
      return accessToken;
    },
    clear() {
      accessToken = null;
      expiresAtMs = 0;
    },
  });
}

export async function refreshViaHttpOnlyCookie(fetchImpl, vault, refreshUrl = "/auth/refresh") {
  const res = await fetchImpl(refreshUrl, {
    method: "POST",
    credentials: "include", // Sends HttpOnly; Secure; SameSite=Lax refresh cookie
    headers: {
      "X-Requested-With": "XMLHttpRequest", // Forces CORS preflight / custom header check
    },
  });

  if (!res.ok) {
    vault.clear();
    return { ok: false, status: res.status };
  }

  const data = await res.json();
  vault.setToken(data.accessToken, data.expiresIn);
  return { ok: true, status: 200 };
}
```

### Step-by-Step Explanation

1. **Private closure (`createTokenVault`):** `accessToken` lives inside a function closure rather than `window`, `localStorage`, or a serializable Redux store. Browser DevTools extensions or `JSON.stringify(state)` dumps cannot accidentally persist it.
2. **Client-side expiry tracking (`expiresAtMs`):** `getToken()` returns `null` once the local clock passes `expiresAtMs`, allowing proactive refresh or avoiding sending a known-expired token.
3. **Scoped `credentials: "include"`:** Only `/auth/refresh` (and `/auth/login`, `/auth/logout`) send cookies. Regular API calls attach `Authorization: Bearer` without cookies, eliminating CSRF on resource endpoints.
4. **Custom header (`X-Requested-With`):** Combined with `SameSite=Lax` and server-side `Origin` header validation, prevents simple cross-origin form/fetch CSRF attacks against `/auth/refresh`.

## 6. Sequence Diagram

```mermaid
sequenceDiagram
    participant JS as SPA (In-Memory Vault)
    participant Jar as Browser Cookie Jar
    participant Auth as Auth Server (/auth/refresh)
    participant API as Resource API (/api/*)

    Note over JS,Jar: Page reloads -> JS memory is empty, HttpOnly cookie persists
    JS->>Auth: POST /auth/refresh (credentials: include, X-Requested-With)
    Jar-->>Auth: Attaches HttpOnly; SameSite=Lax refresh cookie
    Auth-->>JS: 200 OK { accessToken, expiresIn } + Set-Cookie (rotated)
    JS->>JS: vault.setToken(accessToken, expiresIn)
    JS->>API: GET /api/invoices (Authorization: Bearer <accessToken>)
    API-->>JS: 200 OK (no cookies needed -> CSRF-immune)
```

## 7. Data Model & Constraints Required

Server `Set-Cookie` header attributes for the refresh/session cookie:

```text
Set-Cookie: __Host-refresh=<opaque-random-token>;
  HttpOnly;
  Secure;
  SameSite=Lax;
  Path=/auth/refresh;
  Max-Age=1209600
```

- `__Host-` prefix: Enforces `Secure`, `Path=/` (note: if scoping to `Path=/auth/refresh`, omit `__Host-` and use `__Secure-refresh`), and forbids `Domain` attribute so subdomains cannot overwrite or read the cookie.
- `HttpOnly`: Blocks `document.cookie` access.
- `SameSite=Lax` (or `Strict` if OAuth redirects do not depend on top-level GET cookie): Blocks cross-site `POST` requests from attaching the cookie.

## 8. Trace Tables (Naive vs Fixed)

**Naive (`localStorage` for Refresh Token):**

| Step | Actor | Storage State | Outcome |
| :--- | :--- | :--- | :--- |
| 1 | User logs in | `localStorage.refreshToken = "rt_999"` | Session works across reloads |
| 2 | Third-party script has XSS | Reads `localStorage.refreshToken` | Exfiltrates `"rt_999"` to attacker server |
| 3 | User closes tab / logs out | Attacker holds `"rt_999"` | Attacker mints new access tokens for days |

**Fixed (`HttpOnly` Refresh Cookie + In-Memory Access Token):**

| Step | Actor | Storage State | Outcome |
| :--- | :--- | :--- | :--- |
| 1 | User logs in | Cookie jar: `HttpOnly` `rt_999`; JS memory: `at_1` | Session works; refresh token hidden from JS |
| 2 | Third-party script has XSS | `document.cookie` omits `rt_999`; closure blocks direct read | XSS cannot steal `rt_999` for offline persistence |
| 3 | User logs out | Server revokes `rt_999` & clears cookie; `vault.clear()` | Session terminated everywhere; no lingering token |

## 9. Round Trips, Locks & Consistency Level

- **Reload overhead:** 1 extra `POST /auth/refresh` (or `GET /me` in pure cookie BFF) on hard page reload to repopulate in-memory `accessToken`.
- **Storage consistency:** Cookies are shared across all tabs of the same origin automatically by the browser; in-memory `accessToken` is per-tab and refreshed independently or synced via `BroadcastChannel` (see [Multi-Tab Sync](./04-multi-tab-sync-and-logout-everywhere.md)).

## 10. Failure Modes & Edge Cases

| Failure / Edge Case | What Happens | Mitigation |
| :--- | :--- | :--- |
| **Third-party cookie blocking (Safari ITP / Chrome)** | Cross-origin `api.other.com` `Set-Cookie` is silently dropped | Serve API under same site (`app.example.com/api` or `api.example.com` with `SameSite=Lax`) or use a BFF proxy |
| **CSRF on `/auth/refresh`** | Attacker site triggers `POST /auth/refresh` | Enforce `SameSite=Lax`, validate `Origin`/`Referer` server-side, and require custom header `X-Requested-With` |
| **Access token in Redux/Zustand devtools** | State snapshots expose bearer token in plain text | Keep token in private closure outside store state; only store non-secret `user` profile in UI store |
| **Browser blocks cookies in incognito/embed** | `HttpOnly` cookie cannot be stored in third-party `<iframe>` | Detect cookie failure on boot and show clear message or avoid iframe embedding |

## 11. Security & Privacy Notes

- **XSS still matters:** Even with `HttpOnly` cookies, an active XSS script can make authenticated `fetch()` calls *while the tab is open* ("XSS-riding"). Always pair storage hygiene with Content Security Policy (CSP), output escaping, and Trusted Types.
- **Subdomain isolation:** Never use `Domain=.example.com` if untrusted apps (e.g., `blog.example.com`) share the parent domain; a compromised subdomain can plant cookies or steal shared cookies.
- **No tokens in URLs:** Never pass `accessToken` or `refreshToken` in query strings (`?token=...`), as they leak into server logs, browser history, and `Referer` headers.

## 12. Datastore Variants

| Variant | Pattern / Syntax | Key Caveat |
| :--- | :--- | :--- |
| **BFF (Backend-for-Frontend) Cookie** | `HttpOnly` opaque session cookie only; zero tokens in browser JS | Best security posture; requires BFF proxy in front of microservices |
| **In-Memory Access + `HttpOnly` Refresh** | Closure holds 5–15 min JWT; cookie holds rotating refresh token | Balances stateless API verification with XSS protection |
| **Service Worker Token Vault** | Service worker intercepts `fetch` and injects `Authorization` header | Isolates token from main-thread JS, but adds SW lifecycle complexity |
| **`sessionStorage` (PKCE / OAuth transient)** | Stores ephemeral `code_verifier` and `state` for 1 redirect | Clear immediately on `/callback`; never store long-lived refresh tokens here |
| **Mobile / Electron Secure Storage** | OS Keychain (iOS) / Keystore (Android) / `safeStorage` | Native equivalents of `HttpOnly` storage; avoid plain `AsyncStorage` |

## 13. Test Checklist

| Scenario | Setup | Expected Outcome |
| :--- | :--- | :--- |
| Token not exposed globally | Log in and inspect `window`, `localStorage`, `sessionStorage`, `document.cookie` | Neither `accessToken` nor `refreshToken` appears in any of them |
| Hard reload recovery | Reload page with valid `HttpOnly` refresh cookie | App calls `/auth/refresh` (or `/me`), repopulates in-memory token, stays logged in |
| Expired in-memory token | Advance clock past `expiresAtMs`, call `vault.getToken()` | Returns `null` instead of serving an expired token |
| CSRF protection on refresh | Send `POST /auth/refresh` from foreign `Origin` without custom header | Backend rejects with `403` |

## 14. When NOT to Use It

- **Pure BFF server-rendered apps:** If all API calls go through same-origin cookie sessions, you do not need an in-memory access token at all—just an `HttpOnly` session cookie.
- **Cross-origin public APIs with no BFF and third-party cookie restrictions:** If you cannot host a same-site proxy/BFF, `sessionStorage` with short-lived tokens + sender-constrained DPoP is a fallback, though still weaker than `HttpOnly` cookies.

## 15. Related Patterns

- [Auth State Machine](./00-auth-state-machine.md)
- [Single-Flight Token Refresh](./02-single-flight-token-refresh.md)
- [OAuth Redirect & PKCE in a SPA](./06-oauth-redirect-and-pkce-in-a-spa.md)
- [Token Storage (Backend)](../../auth/03-tokens/06-token-storage.md)
- [Cookie Sessions](../../auth/04-sessions/02-cookie-sessions.md)
- [CSRF](../../auth/04-sessions/05-csrf.md)

## 16. Interview Questions

<details>
<summary>1. Why is `localStorage` dangerous for refresh tokens even if your app uses HTTPS?</summary>

HTTPS only encrypts traffic in transit. Any JavaScript running on your origin (via an XSS bug, compromised npm dependency, or malicious browser extension/injected tag) can synchronously call `localStorage.getItem(...)` and send the refresh token to an attacker's server, giving them persistent access long after the user closes the tab.
</details>

<details>
<summary>2. Does an `HttpOnly` cookie make an app completely immune to XSS?</summary>

No. `HttpOnly` prevents XSS from *reading* and exfiltrating the raw cookie value for offline reuse, but an active XSS payload can still issue `fetch()` calls from the victim's browser ("session riding") while the tab is open. You still need strict CSP, escaping, and step-up auth for sensitive actions.
</details>

<details>
<summary>3. Why pair an `HttpOnly` refresh cookie with an in-memory access token instead of putting both in cookies?</summary>

Putting the short-lived access token in memory (`Authorization: Bearer`) means regular `/api/*` endpoints do not accept cookies and are therefore immune to CSRF, while the `HttpOnly` refresh cookie is path-scoped to `/auth/refresh` and protected by `SameSite=Lax` + `Origin` checks.
</details>

## 17. Exercises

<details>
<summary>Exercise 1: Add proactive expiry margin to `createTokenVault`</summary>

```pseudo
// Modify getToken(skewSeconds = 30) so it returns NULL 30 seconds before actual expiry,
// triggering a silent refresh before a request fails with 401.
FUNCTION getToken(skewSeconds = 30)
    IF accessToken IS NULL OR nowMs() >= (expiresAtMs - skewSeconds * 1000)
        RETURN NULL
    END IF
    RETURN accessToken
END FUNCTION
```
</details>

## 18. Summary

- Never store long-lived refresh or session tokens in `localStorage` or `sessionStorage`.
- Use an `HttpOnly; Secure; SameSite=Lax` cookie for persistent session/refresh credentials (paired with CSRF defences).
- Keep short-lived access tokens in a private JavaScript closure in memory, or eliminate client tokens altogether with a BFF cookie architecture.

## 19. Further Reading

- [OWASP HTML5 Security Cheat Sheet: Web Storage](https://cheatsheetseries.owasp.org/cheatsheets/HTML5_Security_Cheat_Sheet.html#local-storage)
- [MDN: Using HTTP Cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Cookies)

---

**Navigation:** [Previous: Auth State Machine](./00-auth-state-machine.md) | [Section Index](./README.md) | [Next: Single-Flight Token Refresh](./02-single-flight-token-refresh.md)
