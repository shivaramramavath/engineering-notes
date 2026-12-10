# CSP & XSS Hardening in React

- **Topic**: `19-production`
- **React version**: React 19.3+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Keep `DOMPurify` and URL allow-listing in `domain/`, pass pre-sanitized strings (`cleanHtml`, `safeHref`) to `ui/`, and pair React JSX escaping with a nonce-based Strict CSP + Trusted Types.

---

## 1. Concept Overview

React escapes text interpolated in JSX (`{userInput}`) automatically, neutralizing basic reflected HTML injection. However, enterprise React apps still face **XSS** through `dangerouslySetInnerHTML`, `javascript:` URLs in `<a href>`, compromised npm dependencies, and injected third-party scripts.

A **Strict Content Security Policy (CSP)** with cryptographic nonces and **W3C Trusted Types** provides browser-enforced defense in depth.

```mermaid
flowchart LR
    Edge["Edge / Origin Server"] -->|"CSP Header + Nonce"| Browser["Browser Engine"]
    Untrusted["Untrusted HTML / URL"] --> Domain["domain/ (DOMPurify + toSafeHttpUrl)"]
    Domain -->|"cleanHtml / safeHref"| Model["model/ (View-Model)"]
    Model -->|"Plain Props Only"| UI["ui/ (SanitizedArticleView, SafeLink)"]
    Browser -->|"Blocked Script / Sink"| Telemetry["api/ (TelemetryPort CSP Report)"]
```

In our layered architecture:
- **`domain/`** performs HTML sanitization (`sanitizeRichHtml`) and URL protocol allow-listing (`toSafeHttpUrl`).
- **`api/`** receives CSP violation reports (`Reporting-Endpoints`) and routes them through `LoggerPort` / `TelemetryPort`.
- **`model/`** transforms untrusted DTOs into sanitized view-model props.
- **`ui/`** renders `cleanHtml` and `safeHref` purely from props—never importing `dompurify`, `window.trustedTypes`, or raw `new URL()`.

---

## 2. Key Mechanics & Architecture

### Defense-in-Depth Layers

| Layer | Threat Addressed | Mechanism |
| :--- | :--- | :--- |
| **React JSX Escaping** | Text-node XSS (`{comment}`) | React encodes `<`, `>`, `&`, `"`, `'` as text nodes via `textContent`. |
| **`domain/` Sanitization** | Rich-text `dangerouslySetInnerHTML` & `javascript:` links | `DOMPurify.sanitize` with tag/attr allow-list + `https:`/`http:` URL check. |
| **Strict Nonce CSP** | Injected `<script>` tags & supply-chain exfiltration | Per-request 128-bit nonce + `'strict-dynamic'`, `object-src 'none'`, `base-uri 'none'`. |
| **Trusted Types** | DOM XSS sinks (`innerHTML`, `script.src`) | `require-trusted-types-for 'script'` enforces `TrustedHTML` policy. |

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | CSP headers are enforced by the browser parser before JS executes; `domain/` sanitization runs prior to React's render/commit of `dangerouslySetInnerHTML`. |
| **Batching Semantics** | CSP violation reports are dispatched asynchronously by the browser via `Reporting-Endpoints` without blocking React renders or transitions. |
| **StrictMode Behavior** | StrictMode double-renders `ui/` in dev; because `DOMPurify.sanitize` lives in `domain/`/`model/` (not inside `ui/` render), sanitization overhead is not duplicated on visual re-renders. |
| **React Compiler Impact** | React Compiler 1.0 memoizes `ui/` views receiving `cleanHtml` strings, eliminating manual `useMemo` wrappers in components. |

---

## 3. Real-World Code Examples

### 1. Basic: `domain/` URL Allow-List & DOMPurify Sanitizer (Pure Functions)

```ts
// features/security/domain/sanitize.ts
import DOMPurify from "dompurify";

export function toSafeHttpUrl(rawUrl: string): string {
  try {
    const parsed = new URL(rawUrl, "https://placeholder.invalid");
    if (parsed.protocol === "https:" || parsed.protocol === "http:") {
      return rawUrl;
    }
    return "#";
  } catch {
    return "#";
  }
}

export function sanitizeRichHtml(dirtyHtml: string): string {
  return DOMPurify.sanitize(dirtyHtml, {
    ALLOWED_TAGS: ["b", "i", "em", "strong", "a", "p", "ul", "ol", "li", "code", "pre"],
    ALLOWED_ATTR: ["href", "title", "target", "rel"],
    FORBID_TAGS: ["script", "iframe", "object", "embed", "style"],
    FORBID_ATTR: ["onerror", "onload", "onclick", "onmouseover"],
  });
}
```

### 2. Realistic: Strict Nonce CSP Header (Edge / Express Middleware)

```ts
// server/cspMiddleware.ts
import crypto from "node:crypto";
import type { NextFunction, Request, Response } from "express";

export function cspMiddleware(_req: Request, res: Response, next: NextFunction): void {
  const nonce = crypto.randomBytes(16).toString("base64");
  res.locals.nonce = nonce;

  const policy = [
    "default-src 'self'",
    `script-src 'self' 'nonce-${nonce}' 'strict-dynamic'`,
    `style-src 'self' 'nonce-${nonce}'`,
    "img-src 'self' data: https:",
    "connect-src 'self' https://api.company.com",
    "object-src 'none'",
    "base-uri 'none'",
    "frame-ancestors 'none'",
    "form-action 'self'",
    "require-trusted-types-for 'script'",
    "report-to csp-violations",
  ].join("; ");

  res.setHeader("Content-Security-Policy", policy);
  next();
}
```

### 3. Edge Case: `model/` Preparation + Presentational `ui/` Views

```tsx
// features/article/model/useArticleViewModel.ts
import { sanitizeRichHtml, toSafeHttpUrl } from "../../security/domain/sanitize";

export interface ArticleDto {
  readonly title: string;
  readonly bodyHtml: string;
  readonly authorUrl: string;
}

export function useArticleViewModel(dto: ArticleDto) {
  return {
    title: dto.title,
    cleanHtml: sanitizeRichHtml(dto.bodyHtml),
    safeAuthorHref: toSafeHttpUrl(dto.authorUrl),
  };
}
```

```tsx
// features/article/ui/ArticleView.tsx — UI ONLY (zero DOMPurify or URL parsing)
interface ArticleViewProps {
  title: string;
  cleanHtml: string;
  safeAuthorHref: string;
}

export function ArticleView({ title, cleanHtml, safeAuthorHref }: ArticleViewProps) {
  return (
    <article className="space-y-4">
      <h1 className="text-2xl font-bold">{title}</h1>
      <div className="prose" dangerouslySetInnerHTML={{ __html: cleanHtml }} />
      <a
        href={safeAuthorHref}
        target="_blank"
        rel="noopener noreferrer"
        className="text-blue-600 hover:underline"
      >
        Author Profile
      </a>
    </article>
  );
}
```

### 4. Failure Mode & Fix: Trusted Types Policy in Bootstrap

Without a Trusted Types policy, enabling `require-trusted-types-for 'script'` breaks legitimate sanitization sinks. Register the default policy in `src/security/trustedTypes.ts` before `createRoot`:

```ts
// src/security/trustedTypes.ts
import DOMPurify from "dompurify";

export function initTrustedTypes(): void {
  if (!window.trustedTypes?.createPolicy) return;
  window.trustedTypes.createPolicy("default", {
    createHTML: (input) =>
      DOMPurify.sanitize(input, { RETURN_TRUSTED_TYPE: true }) as unknown as string,
    createScript: () => {
      throw new Error("Dynamic script creation is blocked by Trusted Types policy.");
    },
    createScriptURL: (url) => {
      if (url.startsWith(window.location.origin) || url.startsWith("https://trusted-cdn.company.com/")) {
        return url;
      }
      throw new Error(`Untrusted script URL: ${url}`);
    },
  });
}
```

### 5. Modern React 19: Report-Only Rollout & `LoggerPort` Forwarding

Before enforcing a strict CSP, deploy `Content-Security-Policy-Report-Only` for 7 days, collect violation reports via `Reporting-Endpoints`, and forward unexpected violations through `LoggerPort` so third-party widgets or Vite chunks are never broken silently.

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Calling `DOMPurify.sanitize` or `dangerouslySetInnerHTML` with raw DTOs inside `ui/` | Mixes security sanitization into presentational markup and risks forgetting sanitization on another view. | Sanitize in `domain/`/`model/` and pass `cleanHtml` props to `ui/`. |
| Using `script-src 'unsafe-inline'` | Allows any injected `<script>` or `onclick=` attribute to execute immediately. | Use per-request cryptographic nonces with `'strict-dynamic'`. |
| Hardcoding a static nonce (`nonce="dev123"`) | Attackers read the static nonce from source and attach it to injected scripts. | Generate a fresh 128-bit random nonce per HTTP response at the edge or origin. |
| Allowing `data:` or `blob:` in `script-src` | Bypasses host allow-lists via `<script src="data:text/javascript,...">`. | Omit `data:` and `blob:` from `script-src`. |
| Setting CSP only in `<meta http-equiv="Content-Security-Policy">` | `<meta>` CSPs ignore `frame-ancestors`, `report-uri`, and Trusted Types enforcement. | Emit CSP as an HTTP response header from Nginx, CDN edge, or Node server. |
| Storing JWTs in `localStorage` | Any successful XSS or compromised dependency can read `localStorage` instantly. | Store session tokens in `HttpOnly; Secure; SameSite=Strict` cookies. |

---

## 5. React Internals: Beneath the Abstraction

React 19 handles DOM properties and text safely by default, with two explicit escape hatches:
1. **Text vs. HTML sinks:** Standard JSX `{value}` sets `textContent` / text nodes, so `<script>` renders literally. `dangerouslySetInnerHTML={{ __html }}` assigns directly to `element.innerHTML` during Fiber commit—which Trusted Types intercepts unless the string is a `TrustedHTML` instance.
2. **Href & event attributes:** React 19 warns in development on `javascript:` URLs in `href`, but does **not** strip them in production builds. Enforcing `toSafeHttpUrl` in `domain/` closes this gap deterministically.

---

## 6. Performance, Bundling & React Compiler

- **DOMPurify size:** `dompurify` is ~7 KB gzipped; keep it isolated in `domain/` so routes that never render rich HTML can tree-shake or lazy-load it.
- **Edge Worker nonce injection:** For static SPAs on S3/Cloudflare Pages, an Edge Worker replaces `__NONCE__` in `index.html` and attaches the `Content-Security-Policy` header at near-zero latency while keeping hashed JS/CSS chunks `immutable`.
- **React Compiler 1.0:** Automatically memoizes `ArticleView` props so `dangerouslySetInnerHTML` does not re-apply identical `cleanHtml` on parent re-renders.

---

## 7. Accessibility (a11y) & Usability

- When `toSafeHttpUrl` falls back to `"#"` on an invalid link, avoid rendering a dead interactive `<a>` that scrolls to the top; in `model/`, prefer omitting the link (`safeAuthorHref: string | null`) so `ui/` renders plain text instead of a confusing trap for keyboard/screen-reader users.
- Always pair `target="_blank"` with `rel="noopener noreferrer"` and indicate external links clearly to assistive tech.

---

## 8. Testing & Verification Patterns

### Domain Unit Test (XSS & `javascript:` Vectors)

```ts
// features/security/domain/sanitize.test.ts
import { describe, expect, it } from "vitest";
import { sanitizeRichHtml, toSafeHttpUrl } from "./sanitize";

describe("security domain sanitization", () => {
  it("strips script tags and inline event handlers", () => {
    const dirty = `<p>Hello</p><img src="x" onerror="alert(1)"><script>steal()</script>`;
    const clean = sanitizeRichHtml(dirty);
    expect(clean).not.toContain("<script>");
    expect(clean).not.toContain("onerror");
    expect(clean).toContain("<p>Hello</p>");
  });

  it("blocks javascript: and data: URLs", () => {
    expect(toSafeHttpUrl("javascript:alert(1)")).toBe("#");
    expect(toSafeHttpUrl("data:text/html,<script>alert(1)</script>")).toBe("#");
    expect(toSafeHttpUrl("https://react.dev")).toBe("https://react.dev");
  });
});
```

### UI Props-Only Test

```tsx
// features/article/ui/ArticleView.test.tsx
import { render, screen } from "@testing-library/react";
import { describe, expect, it } from "vitest";
import { ArticleView } from "./ArticleView";

describe("ArticleView", () => {
  it("renders sanitized HTML and safe external link attributes", () => {
    render(
      <ArticleView
        title="CSP Guide"
        cleanHtml="<p>Safe body</p>"
        safeAuthorHref="https://example.com"
      />,
    );
    expect(screen.getByText("Safe body")).toBeInTheDocument();
    const link = screen.getByRole("link", { name: /author profile/i });
    expect(link).toHaveAttribute("rel", "noopener noreferrer");
    expect(link).toHaveAttribute("target", "_blank");
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `javascript:` URLs in `href` executed silently with no warning | Always validate URLs in `domain/` with an `https:`/`http:` allow-list. |
| **React 18** | Dev warning on `javascript:` URLs; `nonce` prop supported on `<script>`/`<style>` | Pass request `nonce` for SSR streaming scripts. |
| **React 19.3** | Native `<script>`/`<link>` hoisting + Trusted Types compatibility for `innerHTML` | Combine `domain/` DOMPurify sanitization with `require-trusted-types-for 'script'`. |

---

## 10. Security & Hardening

- **Never trust client-only checks:** CSP and DOMPurify protect the browser, but the backend must also validate and sanitize persisted rich text before storing it.
- **Clickjacking & MIME sniffing:** Pair CSP `frame-ancestors 'none'` with `X-Content-Type-Options: nosniff` and `Referrer-Policy: strict-origin-when-cross-origin`.
- **Subresource Integrity (SRI):** Any third-party CDN script not covered by your own nonce/hash should carry `integrity="sha384-..."` and `crossOrigin="anonymous"`.

---

## 11. Real-World Case Study

A SaaS knowledge-base product allowed Markdown-to-HTML rendering via `dangerouslySetInnerHTML` without `DOMPurify` or CSP. A user pasted a crafted `<img src=x onerror=fetch(...)>` payload that exfiltrated session tokens from `localStorage`. The team remediated by: (1) moving auth tokens to `HttpOnly; SameSite=Strict` cookies, (2) routing all HTML through `sanitizeRichHtml` in `domain/`, (3) rolling out `Content-Security-Policy-Report-Only` with nonces + `'strict-dynamic'` for 7 days, and (4) flipping to enforced CSP + `require-trusted-types-for 'script'`.

---

## 12. Interview Q&A

<details>
<summary>1. Does React's built-in JSX escaping make a Content Security Policy unnecessary?</summary>

No. JSX escaping only protects `{value}` text interpolations. It does not protect `dangerouslySetInnerHTML`, `javascript:` links in `href`, compromised npm packages, or injected browser-extension scripts. CSP provides browser-level defense in depth.
</details>

<details>
<summary>2. Why is `script-src 'unsafe-inline'` effectively the same as having no script CSP?</summary>

`'unsafe-inline'` allows any inline `<script>` block or `onerror=`/`onclick=` handler to execute, so any HTML injection immediately achieves full JavaScript execution.
</details>

<details>
<summary>3. How does `'strict-dynamic'` simplify third-party scripts in a nonce-based CSP?</summary>

When a root script carrying a valid nonce loads, `'strict-dynamic'` transitively trusts child `<script>` elements that it creates dynamically, eliminating the need to maintain brittle domain allow-lists for tag managers or analytics loaders.
</details>

<details>
<summary>4. What do W3C Trusted Types prevent that JSX escaping cannot?</summary>

Trusted Types locks down native DOM XSS sinks (`innerHTML`, `outerHTML`, `script.src`). Any library or developer code attempting to assign a raw string to `innerHTML` throws a `TypeError` unless it passes through a verified `TrustedHTML` policy (such as DOMPurify).
</details>

<details>
<summary>5. Why roll out `Content-Security-Policy-Report-Only` before enforcing CSP?</summary>

Report-Only logs violations to `Reporting-Endpoints` without blocking scripts or styles in production, letting you catch legitimate third-party widgets or inline styles before switching to blocking mode.
</details>

<details>
<summary>6. Why must `target="_blank"` always include `rel="noopener noreferrer"`?</summary>

Without `noopener`, opened tabs in older browsers can access `window.opener.location` and redirect the original tab to a phishing page (reverse tabnabbing).
</details>

<details>
<summary>7. Why is an HTTP header CSP superior to a `<meta http-equiv="Content-Security-Policy">` tag?</summary>

Meta-tag CSPs cannot enforce `frame-ancestors` (clickjacking protection), `report-to`/`report-uri` reporting, or `require-trusted-types-for`. Always emit CSP as an HTTP response header.
</details>

<details>
<summary>8. How do you inject per-request nonces into a static Vite SPA?</summary>

Use an Edge Worker (Cloudflare Worker, CloudFront Function, or Nginx `sub_filter`) on `index.html` requests to generate a cryptographic nonce, replace a `__NONCE__` placeholder in HTML `<script>` tags, and set the matching `Content-Security-Policy` response header.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Audit a Broken CSP Header</summary>

Identify the three critical flaws in `Content-Security-Policy: default-src *; script-src 'self' 'unsafe-inline' 'unsafe-eval';`

**Solution:**
1. `default-src *` permits loading images, frames, objects, and fonts from any origin.
2. `'unsafe-inline'` allows arbitrary inline `<script>` XSS execution.
3. `'unsafe-eval'` enables `eval()` and `new Function()`, weakening DOM XSS defenses.
</details>

<details>
<summary>Exercise 2 (Easy): Harden `toSafeHttpUrl` to Return `null` for Invalid URLs</summary>

Update `toSafeHttpUrl` in `domain/` so invalid schemes return `null` instead of `"#"`, allowing `ui/` to omit dead links.

```ts
export function toSafeHttpUrlOrNull(rawUrl: string): string | null {
  try {
    const parsed = new URL(rawUrl, "https://placeholder.invalid");
    return parsed.protocol === "https:" || parsed.protocol === "http:" ? rawUrl : null;
  } catch {
    return null;
  }
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Presentational `SafeExternalLink` Component</summary>

Build a `ui/` link component that accepts `safeHref: string | null` and renders plain text when `null`.

```tsx
interface SafeExternalLinkProps {
  safeHref: string | null;
  label: string;
}

export function SafeExternalLink({ safeHref, label }: SafeExternalLinkProps) {
  if (!safeHref) return <span className="text-slate-500">{label}</span>;
  return (
    <a href={safeHref} target="_blank" rel="noopener noreferrer" className="text-blue-600 underline">
      {label}
    </a>
  );
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Forward CSP Violations to `LoggerPort`</summary>

Listen to `securitypolicyviolation` in `api/` and forward blocked URIs to `LoggerPort.warn` without touching `ui/`.

```ts
import type { LoggerPort } from "../../monitoring/domain/loggerPort";

export function attachCspViolationListener(logger: LoggerPort): () => void {
  const handler = (event: SecurityPolicyViolationEvent) => {
    logger.warn("csp.violation", {
      extra: {
        directive: event.violatedDirective,
        blockedUri: event.blockedURI,
        disposition: event.disposition,
      },
    });
  };
  document.addEventListener("securitypolicyviolation", handler);
  return () => document.removeEventListener("securitypolicyviolation", handler);
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Edge Worker Nonce Replacement</summary>

Write a Web Standard `fetch` handler (Cloudflare Worker style) that injects a fresh `crypto.randomUUID()` nonce into `index.html` and sets the `Content-Security-Policy` header.

```ts
export async function injectCspNonce(htmlResponse: Response): Promise<Response> {
  const nonce = crypto.randomUUID().replaceAll("-", "");
  const html = (await htmlResponse.text()).replaceAll("__CSP_NONCE__", nonce);
  const headers = new Headers(htmlResponse.headers);
  headers.set(
    "Content-Security-Policy",
    `default-src 'self'; script-src 'self' 'nonce-${nonce}' 'strict-dynamic'; object-src 'none'; base-uri 'none'; frame-ancestors 'none'`,
  );
  return new Response(html, { status: htmlResponse.status, headers });
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Unit Test `useArticleViewModel` Against XSS Payloads</summary>

Write a Vitest test proving `useArticleViewModel` strips `<script>` tags and neutralizes `javascript:` author URLs.

```ts
import { renderHook } from "@testing-library/react";
import { describe, expect, it } from "vitest";
import { useArticleViewModel } from "./useArticleViewModel";

describe("useArticleViewModel", () => {
  it("sanitizes HTML and rejects javascript: links", () => {
    const { result } = renderHook(() =>
      useArticleViewModel({
        title: "Test",
        bodyHtml: `<p>Hi</p><script>alert(1)</script>`,
        authorUrl: "javascript:alert(document.cookie)",
      }),
    );

    expect(result.current.cleanHtml).toBe("<p>Hi</p>");
    expect(result.current.safeAuthorHref).toBe("#");
  });
});
```
</details>

---

**Navigation:** [← Previous: 08 — Production Checklist](./08-production-checklist.md) | [Module Index](./README.md)
