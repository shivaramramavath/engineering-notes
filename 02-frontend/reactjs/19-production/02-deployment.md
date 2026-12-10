# Deployment & CDN Caching

- **Topic**: `19-production`
- **React version**: React 19.3+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Vite 8.4 emits content-hashed chunks (`assets/*-[hash].js`) and an unhashed `index.html`, requiring split `Cache-Control` policies at the CDN/edge layer.

---

## 1. Concept Overview

A built Vite React SPA is static files: HTML, JS, CSS, and assets. Deploying it means serving those files over HTTPS with the right **routing**, **caching**, **security headers**, and **rollback** guarantees.

```mermaid
flowchart LR
    Browser["Browser Request"] --> CDN["CDN / Edge Host"]
    CDN -->|"GET /assets/*.js"| Assets["200 OK (max-age=31536000, immutable)"]
    CDN -->|"GET /assets/missing.js"| NotFound["404 Not Found (no HTML fallback)"]
    CDN -->|"GET /projects/42"| Fallback["200 OK -> index.html (no-cache)"]
    CDN -->|"GET /api/*"| Backend["Proxy to Backend API (same-origin)"]
```

In a layered React app, deployment affects how `api/` talks to the backend (same-origin `/api` proxy vs. CORS) and how `model/` recovers from stale chunk errors after a release by delegating to a `TelemetryPort` and rendering a presentational `ErrorFallbackView`.

---

## 2. Key Mechanics & Architecture

Every static host or CDN serving a React SPA must satisfy six requirements:
1. **SPA Fallback**: Return `index.html` (HTTP 200) for unknown routes, while returning real `404`s for missing `/assets/*` files so browsers don't parse HTML as JavaScript (`Unexpected token '<'`).
2. **Split Caching**: `index.html` and `config.js` must use `Cache-Control: no-cache`, while hashed `/assets/*` use `public, max-age=31536000, immutable`.
3. **Atomic Deploys & Old Asset Retention**: Switch `index.html` atomically, and keep previous release chunks briefly so open tabs don't crash mid-navigation.
4. **HTTPS + Compression**: Enforce HTTPS with Brotli/gzip compression.
5. **Same-Origin `/api` Proxy (Recommended)**: Eliminates CORS preflights and simplifies `HttpOnly; SameSite=Lax` cookies.
6. **Instant Rollback**: Promote the previous immutable deploy without rebuilding.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Edge/CDN HTTP request-response lifecycle before React boots |
| **Batching Semantics** | N/A — static asset delivery and HTTP cache validation |
| **StrictMode Behavior** | N/A — production builds strip StrictMode; deep-link refreshes test real routing |
| **React Compiler Impact** | Content hashes change when compiled output changes, automatically busting CDN caches |

---

## 3. Real-World Code Examples

### Basic: SPA Fallback Configurations

```text
# Netlify: public/_redirects (exclude /assets/ before fallback if needed)
/assets/*  /404.html  404
/*         /index.html  200
```

```json
// Vercel: vercel.json
{
  "rewrites": [
    { "source": "/((?!assets/).*)", "destination": "/index.html" }
  ]
}
```

### Realistic: Split Caching & Security Headers (`_headers`)

```text
# Cloudflare Pages / Netlify: public/_headers
/index.html
  Cache-Control: no-cache, no-store, must-revalidate

/config.js
  Cache-Control: no-cache, no-store, must-revalidate

/assets/*
  Cache-Control: public, max-age=31536000, immutable

/*
  X-Content-Type-Options: nosniff
  Referrer-Policy: strict-origin-when-cross-origin
  Strict-Transport-Security: max-age=31536000; includeSubDomains
```

### Edge Case: Handling Stale Chunk Errors Across Deploys (`domain/` + `model/` + `ui/`)

When a user keeps an old tab open across a deploy and clicks a lazy route, the old chunk might 404. Detect it cleanly in `domain/`, log via `TelemetryPort`, and render `ErrorFallbackView`:

```ts
// src/features/deployment/domain/chunkError.ts (pure TS)
export function isChunkLoadError(error: unknown): boolean {
  if (!(error instanceof Error)) return false;
  return (
    error.name === "ChunkLoadError" ||
    /Failed to fetch dynamically imported module|Importing a module script failed/i.test(error.message)
  );
}
```

```tsx
// src/features/deployment/ui/ChunkReloadFallbackView.tsx (strictly presentational)
export interface ChunkReloadFallbackViewProps {
  readonly title: string;
  readonly message: string;
  readonly onReload: () => void;
}

export function ChunkReloadFallbackView({ title, message, onReload }: ChunkReloadFallbackViewProps) {
  return (
    <section role="alert" className="mx-auto max-w-md rounded-lg border p-6 text-center">
      <h1 className="text-lg font-semibold">{title}</h1>
      <p className="mt-2 text-sm text-slate-600">{message}</p>
      <button type="button" onClick={onReload} className="mt-4 rounded bg-slate-900 px-4 py-2 text-white">
        Reload Application
      </button>
    </section>
  );
}
```

### Failure Mode & Fix: HTML Cached Forever

```text
# Failure: index.html served with max-age=31536000
# Users stay on yesterday's index.html -> requests deleted chunk -> "Unexpected token '<'"
# Fix: Verify deployed headers with curl:
curl -I https://app.example.com/
# Output:
# HTTP/2 200
# cache-control: no-cache, no-store, must-revalidate
# content-type: text/html; charset=utf-8
```

### Modern React 19: Declarative `<meta>` for Preview Environments

```tsx
// React 19 native metadata hoists <meta> to <head> automatically
export function StagingRobotsMeta({ isPreview }: { readonly isPreview: boolean }) {
  return isPreview ? <meta name="robots" content="noindex, nofollow" /> : null;
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Caching `index.html` for hours/days | Browsers keep referencing old hashed JS chunks | Set `Cache-Control: no-cache` on `index.html` and `config.js` |
| Blanket `/* -> /index.html` for `/assets/` | Missing JS returns HTML 200 -> `Unexpected token '<'` | Exclude `/assets/*` from the SPA fallback so missing chunks 404 |
| Deleting old assets immediately | Open tabs fail when lazy-loading previous chunks | Retain previous release's `/assets/*` for 24–72 hours |
| Rebuilding to roll back | Under pressure, `npm ci` or deps may drift | Promote the previous immutable artifact/deploy directly |
| Indexing staging/preview URLs | Search engines crawl PR preview environments | Send `X-Robots-Tag: noindex` header on previews |
| Putting `window.location.reload()` in `ui/` | Couples UI component to browser globals & loops | Keep reload orchestration in `model/` with a loop guard |

---

## 5. React Internals: Beneath the Abstraction

React's `React.lazy()` wraps dynamic `import()` promises inside `<Suspense>`. When a chunk fails to fetch after a deployment, the promise rejects and bubbles to the nearest Error Boundary fiber (`onCaughtError` in React 19's `createRoot`). Separating `isChunkLoadError` in `domain/` lets `model/` distinguish a stale deployment from a logic crash and offer a one-click reload without polluting `ui/`.

---

## 6. Performance, Bundling & React Compiler

- **Immutable asset caching**: `max-age=31536000, immutable` eliminates conditional `304 Not Modified` round-trips on repeat visits.
- **Same-origin `/api` proxy**: Removes CORS `OPTIONS` preflight latency on every `POST`/`PUT` request.
- **Brotli + HTTP/2+**: Reduces Vite 8.4 Rolldown JS chunk transfer sizes by ~70–80%.

---

## 7. Accessibility (a11y) & Usability

- `ChunkReloadFallbackView` uses `role="alert"` and a native `<button type="button">` so keyboard and screen-reader users can trigger a reload effortlessly.
- Ensure every deep link updates `document.title` (via React 19 native `<title>`) and manages focus cleanly on route transitions.

---

## 8. Testing & Verification Patterns

```ts
// src/features/deployment/domain/chunkError.test.ts
import { describe, expect, it } from "vitest";
import { isChunkLoadError } from "./chunkError";

describe("isChunkLoadError", () => {
  it("detects Vite dynamic import failure", () => {
    expect(isChunkLoadError(new Error("Failed to fetch dynamically imported module: /assets/x.js"))).toBe(true);
  });

  it("ignores standard type errors", () => {
    expect(isChunkLoadError(new TypeError("Cannot read properties of null"))).toBe(false);
  });
});
```

Verify deployed routing and headers in CI after every deploy:
```bash
curl -sI https://staging.example.com/projects/42 | grep -iE "http/|cache-control"
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `react-helmet` for `<title>`/`<meta>`; hash routing common | Switch to BrowserRouter + host SPA fallback rules |
| **React 18** | `<Suspense>` + `React.lazy` streaming/code-splitting | Add chunk-error boundary handling for lazy routes |
| **React 19** | Native `<title>`/`<meta>` hoisting + `onCaughtError` root hook | Replace `react-helmet` with native `<meta>` and root hooks |

---

## 10. Security & Hardening

- **Enforce HTTPS + HSTS**: Redirect HTTP -> HTTPS and verify `Strict-Transport-Security` once subdomains are ready.
- **Verify headers on the live URL**: Run `curl -I` against production; misnamed `_headers` files fail silently.
- **Same-origin cookies**: Proxying `/api` under the SPA domain enables `HttpOnly; Secure; SameSite=Lax` cookies without `SameSite=None` exposure (see [Authentication](../11-api-integration/03-authentication.md)).

---

## 11. Real-World Case Study

After a Friday deployment, support received dozens of `SyntaxError: Unexpected token '<'` reports. Investigation showed the CDN rewrote `/assets/reports-88aa11.js` to `/index.html` (HTTP 200) after the old chunk was purged. Retaining previous release assets for 48 hours, excluding `/assets/*` from the SPA rewrite, and adding `ChunkReloadFallbackView` eliminated the incident class.

---

## 12. Interview Q&A

<details>
<summary>1. Why do deep links return 404 on a freshly deployed React SPA?</summary>

Routes like `/projects/42` are handled client-side by React Router and don't exist as files on disk. The host must be configured with an SPA fallback to serve `index.html` with HTTP 200 for unknown non-asset paths.
</details>

<details>
<summary>2. What is the correct `Cache-Control` split for a Vite SPA?</summary>

Serve `index.html` and `config.js` with `no-cache, no-store, must-revalidate`, and serve content-hashed `/assets/*` files with `public, max-age=31536000, immutable`.
</details>

<details>
<summary>3. What causes `Unexpected token '<'` after a new deployment?</summary>

A stale tab requests an old hashed JS chunk that was deleted; the host's blanket SPA fallback returns `index.html` (HTML starting with `<`) with status 200, and the browser tries to parse HTML as JavaScript.
</details>

<details>
<summary>4. Why prefer a same-origin `/api` proxy over cross-origin API calls?</summary>

Same-origin requests eliminate CORS preflight overhead, simplify `HttpOnly; SameSite=Lax` cookie authentication, and keep frontend API URLs identical (`/api`) across environments.
</details>

<details>
<summary>5. Why shouldn't you roll back by reverting in Git and rebuilding?</summary>

Rebuilding takes minutes and can fail or pull different transitive packages. Promoting the previous immutable deployment artifact restores service in seconds.
</details>

<details>
<summary>6. How do you prevent search engines from indexing PR preview deployments?</summary>

Return `X-Robots-Tag: noindex` in the preview environment's HTTP response headers and/or render `<meta name="robots" content="noindex, nofollow" />`.
</details>

<details>
<summary>7. Why should you keep old release assets briefly after deploying?</summary>

Users who already loaded `index.html` before the deploy will request old lazy-loaded chunks when they navigate. Keeping old assets for 24–72 hours prevents chunk-load errors.
</details>

<details>
<summary>8. How do you verify deployment headers and routing after a release?</summary>

Run `curl -I` on `/` (check `no-cache` and security headers), `/assets/index-*.js` (check `immutable`), a deep link (check 200), and a missing `/assets/nope.js` (check 404), plus Playwright smoke tests.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Write a `vercel.json` rewrite excluding `/assets/` from SPA fallback</summary>

```json
{
  "rewrites": [
    { "source": "/((?!assets/).*)", "destination": "/index.html" }
  ]
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Write a `_headers` file for `index.html` and `/assets/*`</summary>

```text
/index.html
  Cache-Control: no-cache, no-store, must-revalidate

/assets/*
  Cache-Control: public, max-age=31536000, immutable
```
</details>

<details>
<summary>Exercise 3 (Medium): Implement a sessionStorage-guarded reload helper in `model/`</summary>

```ts
export function reloadOnceForChunkError(storage: Storage = sessionStorage): boolean {
  const key = "chunk_reload_attempted";
  if (storage.getItem(key)) return false;
  storage.setItem(key, "1");
  window.location.reload();
  return true;
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Write a Vitest test for `ChunkReloadFallbackView`</summary>

```tsx
import { fireEvent, render, screen } from "@testing-library/react";
import { vi } from "vitest";
import { ChunkReloadFallbackView } from "./ChunkReloadFallbackView";

test("calls onReload when button is clicked", () => {
  const onReload = vi.fn();
  render(<ChunkReloadFallbackView title="Update Available" message="Please reload." onReload={onReload} />);
  fireEvent.click(screen.getByRole("button", { name: /reload/i }));
  expect(onReload).toHaveBeenCalledOnce();
});
```
</details>

<details>
<summary>Exercise 5 (Hard): Write a Node smoke-check script verifying `Cache-Control` headers</summary>

```ts
const res = await fetch("https://staging.example.com/");
const cc = res.headers.get("cache-control") ?? "";
if (!cc.includes("no-cache")) {
  throw new Error(`Expected no-cache on index.html, got: ${cc}`);
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Model a `NavigationPort` interface for test-friendly reloads in `model/`</summary>

```ts
export interface NavigationPort {
  reload(): void;
}

export function handleChunkRecovery(nav: NavigationPort, error: unknown, isChunk: (e: unknown) => boolean) {
  if (isChunk(error)) {
    nav.reload();
    return true;
  }
  return false;
}
```
</details>

---

**Navigation:** [← Previous: 01 — Build](./01-build.md) | [Module Index](./README.md) | [Next: 03 — Docker →](./03-docker.md)
