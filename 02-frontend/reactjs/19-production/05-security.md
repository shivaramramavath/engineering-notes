# Frontend Security Architecture

- **Topic**: `19-production`
- **React version**: React 19.3+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Security boundaries rely on server-enforced authorization, HTTP response headers, and `domain/` validation (Zod v4 + URL allow-listing)—never client-side UI hiding.

---

## 1. Concept Overview

Frontend security begins with one truth: **the user controls the browser.** Anyone can read your bundle, inspect network calls, and bypass client-side route guards or disabled buttons. Client checks are **UX**; the **server** enforces authorization.

```mermaid
flowchart LR
    Untrusted["Untrusted Input (URLs, CMS HTML, Redirects)"] --> Domain["domain/ (Zod v4 + safeUrl + sanitize)"]
    Domain --> Model["model/ (Auth & State Orchestration)"]
    Model -->|Clean Props Only| UI["ui/ (Presentational Views)"]
    Server["Server / Edge"] -->|CSP + HSTS + HttpOnly Cookies| Browser["Browser Sandbox"]
```

In our layered architecture, URL allow-listing, redirect validation, and PII scrubbing live in `domain/` as pure TypeScript functions, while `ui/` receives already-validated props (`safeHref`, `cleanHtml`) and never touches raw `localStorage` or `dangerouslySetInnerHTML` unsanitized.

---

## 2. Key Mechanics & Architecture

| Threat | Mechanism | Primary Defense |
| :--- | :--- | :--- |
| **XSS** | Attacker script runs in user's browser | JSX escaping, DOMPurify, URL protocol allow-list, strict CSP |
| **CSRF** | Cross-origin site triggers authenticated request | `SameSite=Lax/Strict` `HttpOnly` cookies, CSRF tokens |
| **Clickjacking** | Invisible `<iframe>` hijacks user clicks | `Content-Security-Policy: frame-ancestors 'none'` |
| **Open Redirect** | `?next=https://evil.com` phishes after login | Validate `next` starts with single `/` (not `//`) in `domain/` |
| **Secret Leakage** | Keys in `VITE_*`, `dist/`, URLs, or `.map` files | Server-side secrets, `sourcemap: "hidden"`, PII scrubbing |
| **Supply Chain** | Compromised npm package or CDN script | `npm ci`, lockfile, `npm audit`, SRI (`integrity="sha384-..."`) |

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Input validation in `domain/` at parse/render boundary; headers enforced by browser on HTTP response |
| **Batching Semantics** | N/A — React escapes JSX text nodes synchronously during Fiber commit |
| **StrictMode Behavior** | Double-render does not bypass JSX escaping or `domain/` pure sanitizers |
| **React Compiler Impact** | Pure `domain/` validators (`safeUrl`) are memoized cleanly when called in render |

---

## 3. Real-World Code Examples

### Basic: Safe URL Protocol Allow-List (`domain/`)

```ts
// src/features/security/domain/safeUrl.ts (pure TS, zero React)
const ALLOWED_PROTOCOLS = new Set(["http:", "https:", "mailto:"]);

export function toSafeExternalUrl(raw: string, baseOrigin = "https://app.example.com"): string | null {
  try {
    const parsed = new URL(raw, baseOrigin);
    return ALLOWED_PROTOCOLS.has(parsed.protocol) ? parsed.href : null;
  } catch {
    return null;
  }
}

export function toSafeInternalRedirect(nextPath: string | null): string {
  if (!nextPath || !nextPath.startsWith("/") || nextPath.startsWith("//")) {
    return "/";
  }
  return nextPath;
}
```

### Realistic: Presentational Link View Receiving Pre-Validated Props (`ui/`)

```tsx
// src/features/security/ui/SafeExternalLinkView.tsx (presentational only)
export interface SafeExternalLinkViewProps {
  readonly safeHref: string | null;
  readonly label: string;
}

export function SafeExternalLinkView({ safeHref, label }: SafeExternalLinkViewProps) {
  if (!safeHref) {
    return <span className="text-slate-500">{label}</span>;
  }
  return (
    <a href={safeHref} target="_blank" rel="noopener noreferrer" className="text-blue-600 underline">
      {label}
    </a>
  );
}
```

### Edge Case: Zod v4 Validation for Untrusted `postMessage` Payloads

```ts
// src/features/security/domain/postMessageSchema.ts
import { z } from "zod";

export const WidgetEventSchema = z.object({
  type: z.enum(["RESIZE", "READY"]),
  height: z.number().int().min(0).max(5000).optional(),
});

export function parseWidgetMessage(event: MessageEvent, trustedOrigin: string) {
  if (event.origin !== trustedOrigin) return null;
  const parsed = WidgetEventSchema.safeParse(event.data);
  return parsed.success ? parsed.data : null;
}
```

### Failure Mode & Fix: `javascript:` URLs and Open Redirects

```text
Input: toSafeExternalUrl("javascript:alert(document.cookie)")
Output: null   -> SafeExternalLinkView renders plain <span> instead of <a>

Input: toSafeInternalRedirect("//evil.com/phish")
Output: "/"    -> Open redirect blocked!
```

### Modern React 19: Token Handling Behind an `AuthPort`

Keep short-lived access tokens in memory and refresh tokens in `HttpOnly; Secure; SameSite=Lax` cookies—never in `localStorage`, URLs, or `ui/` components (see [Authentication](../11-api-integration/03-authentication.md)).

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Hiding admin buttons as "security" | Users can still call the API directly | Enforce authorization on every server endpoint |
| Storing JWTs in `localStorage` | Any XSS script can read `localStorage` | Keep access tokens in memory + `HttpOnly` refresh cookies |
| Rendering `<a href={userUrl}>` unchecked | `javascript:...` executes on click | Allow-list `http:`/`https:`/`mailto:` in `domain/` |
| Checking `!url.startsWith("javascript:")` | Bypassed by whitespace/encoding (`JaVaScRiPt:`) | Parse with `new URL()` and allow-list `url.protocol` |
| Unvalidated `?next=` redirects | `//evil.com` redirects users off-site | Require single leading `/` (`!startsWith("//")`) |
| Calling `DOMPurify` or `fetch` inside `ui/` | Mixes security/network logic into presentation | Sanitize/validate in `domain/`/`model/`; pass clean props to `ui/` |

---

## 5. React Internals: Beneath the Abstraction

React's DOM renderer escapes string children (`<p>{bio}</p>`) by assigning `textContent` rather than `innerHTML`. However, attribute bindings like `href`, `src`, and `formAction` still pass strings to the DOM, which is why React warns on `javascript:` URLs in dev and why `domain/` allow-listing is mandatory in production.

---

## 6. Performance, Bundling & React Compiler

- Keep `domain/` validators lightweight and dependency-free (`new URL()` is native and zero-KB).
- Avoid loading heavy third-party analytics or chat widgets synchronously; they execute with full page privileges and bloat INP/LCP.

---

## 7. Accessibility (a11y) & Usability

- When `SafeExternalLinkView` falls back to `<span>` for an invalid URL, avoid `aria-disabled="true"` on a fake link; render plain text so screen readers don't announce a broken interactive element.
- For valid `target="_blank"` links, indicate external navigation clearly in accessible text or `aria-label`.

---

## 8. Testing & Verification Patterns

```ts
// src/features/security/domain/safeUrl.test.ts
import { describe, expect, it } from "vitest";
import { toSafeExternalUrl, toSafeInternalRedirect } from "./safeUrl";

describe("security URL validators", () => {
  it("blocks javascript: and data: schemes", () => {
    expect(toSafeExternalUrl("javascript:alert(1)")).toBeNull();
    expect(toSafeExternalUrl("data:text/html,<script>alert(1)</script>")).toBeNull();
  });

  it("blocks protocol-relative open redirects", () => {
    expect(toSafeInternalRedirect("//attacker.test")).toBe("/");
    expect(toSafeInternalRedirect("/dashboard?tab=1")).toBe("/dashboard?tab=1");
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `javascript:` URLs warned in dev; allowed in prod | Enforce `toSafeExternalUrl` in `domain/` |
| **React 18** | Same JSX escaping + hydration security | Pair SSR with safe JSON serialization (`<` escaped) |
| **React 19** | `javascript:` URLs blocked/errored more strictly in React DOM | Continue allow-listing in `domain/` + strict CSP (see `09`) |

---

## 10. Security & Hardening

- **HTTP Headers**: Pair `Content-Security-Policy` (detailed in [09 — CSP & XSS Hardening](./09-csp-and-xss-hardening.md)), `Strict-Transport-Security`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: strict-origin-when-cross-origin`, and `Permissions-Policy`.
- **Supply Chain**: Use `npm ci`, commit `package-lock.json`, run `npm audit`, and use Subresource Integrity (`integrity="sha384-..."`) for any external CDN script.
- **CORS**: Never combine `Access-Control-Allow-Origin: *` with `Access-Control-Allow-Credentials: true`.

---

## 11. Real-World Case Study

During a security audit of a B2B dashboard, penetration testers discovered an open redirect on `/login?next=//phish.example` and a stored `javascript:` URL in a user profile link. Moving both checks into pure `domain/` validators (`toSafeInternalRedirect` and `toSafeExternalUrl`) with 100% Vitest coverage and adding `SafeExternalLinkView` closed both findings across the entire app.

---

## 12. Interview Q&A

<details>
<summary>1. Why are client-side route guards and hidden buttons not security?</summary>

Users control the browser and can modify JavaScript or call API endpoints directly with `curl`. Client checks only improve UX; authorization must be enforced on the server.
</details>

<details>
<summary>2. Why is allow-listing URL protocols safer than block-listing `javascript:`?</summary>

Block-lists miss encodings, whitespace, mixed casing, or `data:`/`vbscript:` schemes. Parsing with `new URL()` and checking `http:`/`https:`/`mailto:` rejects everything else by default.
</details>

<details>
<summary>3. Why is `localStorage` risky for storing JWT access tokens?</summary>

Any JavaScript executing on the page—including an XSS payload or compromised third-party script—can read `localStorage`. Keeping access tokens in memory and refresh tokens in `HttpOnly` cookies reduces theft risk.
</details>

<details>
<summary>4. How do you prevent open redirect vulnerabilities after login?</summary>

Validate the `next` query parameter in `domain/` so it must start with a single `/` and must not start with `//` or contain a protocol/host.
</details>

<details>
<summary>5. What does `rel="noopener noreferrer"` prevent on `target="_blank"` links?</summary>

It prevents the opened tab from accessing `window.opener` (reverse tabnabbing) and omits the `Referer` header.
</details>

<details>
<summary>6. Is CORS a security defense against attackers calling your API?</summary>

No. CORS only instructs browsers which cross-origin websites may read responses. Attackers using `curl` or scripts bypass CORS completely.
</details>

<details>
<summary>7. Why check `event.origin` and Zod-parse `event.data` in `postMessage` handlers?</summary>

Any window can send a `postMessage`. Verifying `event.origin` against an exact allow-list and validating the payload shape prevents cross-origin spoofing and prototype/type confusion.
</details>

<details>
<summary>8. What is Subresource Integrity (SRI)?</summary>

An HTML attribute (`integrity="sha384-..."`) that makes the browser verify a cryptographic hash of a CDN-hosted script or stylesheet before executing it.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Write a `toSafeExternalUrl` helper allowing only `https:`</summary>

```ts
export function toSafeHttpsUrl(input: string): string | null {
  try {
    const url = new URL(input);
    return url.protocol === "https:" ? url.href : null;
  } catch {
    return null;
  }
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Add `Permissions-Policy` and `X-Content-Type-Options` headers</summary>

```text
X-Content-Type-Options: nosniff
Referrer-Policy: strict-origin-when-cross-origin
Permissions-Policy: camera=(), microphone=(), geolocation=()
```
</details>

<details>
<summary>Exercise 3 (Medium): Validate login `returnTo` query params against open redirects</summary>

```ts
export function sanitizeReturnTo(raw: string | null): string {
  if (!raw || !raw.startsWith("/") || raw.startsWith("//") || raw.startsWith("/\\")) {
    return "/dashboard";
  }
  return raw;
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Write a Vitest test for `parseWidgetMessage` rejecting untrusted origins</summary>

```ts
import { expect, test } from "vitest";
import { parseWidgetMessage } from "./postMessageSchema";

test("rejects messages from untrusted origins", () => {
  const evt = new MessageEvent("message", { origin: "https://evil.test", data: { type: "READY" } });
  expect(parseWidgetMessage(evt, "https://trusted.test")).toBeNull();
});
```
</details>

<details>
<summary>Exercise 5 (Hard): Scrub sensitive query parameters (`token`, `code`) from URLs before logging</summary>

```ts
export function redactSensitiveQueryParams(rawUrl: string): string {
  const url = new URL(rawUrl, "https://app.example.com");
  for (const key of ["token", "code", "secret", "password"]) {
    if (url.searchParams.has(key)) url.searchParams.set(key, "[REDACTED]");
  }
  return url.pathname + url.search;
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Build a layered `LogoutPort` that clears in-memory token and query cache</summary>

```ts
export interface LogoutPort {
  clearSession(): Promise<void>;
}

export function createLogoutHandler(auth: { clearToken(): void }, cache: { clear(): void }, api: { logout(): Promise<void> }): LogoutPort {
  return {
    async clearSession() {
      await api.logout();
      auth.clearToken();
      cache.clear();
    },
  };
}
```
</details>

---

**Navigation:** [← Previous: 04 — CI/CD](./04-ci-cd.md) | [Module Index](./README.md) | [Next: 06 — Error Monitoring & Logging →](./06-error-monitoring-and-logging.md)
