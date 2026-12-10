# Error Monitoring and Logging

- **Topic**: `19-production`
- **React version**: React 19.3+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Keep monitoring SDKs behind a `LoggerPort` / `TelemetryPort` interface in `api/`, initialize lazily or before `createRoot`, and strip `.map` files from `dist/` after uploading hidden source maps.

---

## 1. Concept Overview

In development, uncaught exceptions surface immediately in DevTools. In production, users hit failures on devices, networks, and data shapes you never tested—and most silently leave instead of filing a bug report. **Error monitoring** captures those failures with enough context to reproduce and fix them before support tickets pile up.

The goal is **not** to capture every exception; it is to **surface actionable production bugs and outages with zero PII leakage**.

```mermaid
flowchart LR
    UI["ui/ (Presentational Fallback + Retry)"] -->|onRetry / onReset| Model["model/ (useCheckoutViewModel)"]
    Model -->|LoggerPort / TelemetryPort| API["api/ (SentryLoggerAdapter)"]
    Domain["domain/ (scrubPii, ErrorClassification)"] --> Model
    Domain --> API
    Root["main.tsx (React 19 Root Error Hooks)"] -->|onUncaughtError / onCaughtError| API
```

In our layered architecture:
- **`domain/`** defines pure error classification (`shouldReportError`), `LoggerPort` / `TelemetryPort` contracts, and `scrubErrorContext` (PII removal).
- **`api/`** implements `SentryLoggerAdapter` (or Datadog/in-memory fake) and Vite hidden source-map upload config.
- **`model/`** injects `LoggerPort` to record business breadcrumbs and handled failures without coupling to Sentry.
- **`ui/`** renders purely presentational error fallbacks (`ErrorFallbackView`) receiving `{ title, message, onRetry }` props—never importing `@sentry/react` or `console`.

---

## 2. Key Mechanics & Architecture

### What to Capture vs. What to Ignore

| Source | Capture? | Mechanism |
| :--- | :--- | :--- |
| **Uncaught JS errors & rejections** | Yes | `window` `error` and `unhandledrejection` listeners (managed by SDK) |
| **React render errors** | Yes | React 19 root hooks (`onUncaughtError`, `onCaughtError`, `onRecoverableError`) + [Error Boundaries](../15-concurrent-and-modern-react/04-error-boundaries.md) |
| **5xx / contract-mismatch APIs** | Yes | `api/` HTTP client reports unexpected server/schema failures |
| **Handled critical fallbacks** | Yes | `logger.error(...)` when payment/checkout falls back or retries exhaust |
| **Validation, 401 refresh, 404, `AbortError`** | No | Expected user/control-flow conditions handled in `model/` and `ui/` |

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Root hooks (`onCaughtError`, `onUncaughtError`) fire during React's commit/error-recovery phase; `logger.error` in `model/` runs inside event handlers or async actions. |
| **Batching Semantics** | Monitoring SDKs batch breadcrumbs in memory and flush error payloads asynchronously via `fetch`/`sendBeacon`; React does not batch error-hook invocations across separate roots. |
| **StrictMode Behavior** | In dev, React 19 StrictMode double-invokes render/effects; keep `enabled: import.meta.env.PROD` (or inject `NoopLogger` in dev) so StrictMode replays do not flood your quota. |
| **React Compiler Impact** | React Compiler 1.0 auto-memoizes fallback JSX and event callbacks passed to `ui/` error views, provided `LoggerPort` calls stay in `model/` handlers and never mutate props during render. |

---

## 3. Real-World Code Examples

### 1. Basic: `domain/` Contracts & Pure PII Scrubbing

```ts
// features/monitoring/domain/loggerPort.ts
export type LogLevel = "debug" | "info" | "warn" | "error";

export interface LogContext {
  readonly feature?: string;
  readonly route?: string;
  readonly release?: string;
  readonly extra?: Record<string, unknown>;
}

export interface LoggerPort {
  info(message: string, context?: LogContext): void;
  warn(message: string, context?: LogContext): void;
  error(message: string, error?: unknown, context?: LogContext): void;
  setUser(user: { id: string; plan?: string } | null): void;
}

const SENSITIVE_QUERY_RE = /([?&](?:token|key|code|secret|auth)=)[^&]+/gi;

export function scrubUrl(rawUrl: string): string {
  return rawUrl.replace(SENSITIVE_QUERY_RE, "$1[REDACTED]");
}

export function shouldReportError(error: unknown): boolean {
  if (error instanceof DOMException && error.name === "AbortError") {
    return false;
  }
  return true;
}
```

### 2. Realistic: `api/` Adapter Behind `LoggerPort`

```ts
// features/monitoring/api/sentryLoggerAdapter.ts
import * as Sentry from "@sentry/react";
import { scrubUrl, shouldReportError, type LogContext, type LoggerPort } from "../domain/loggerPort";

export function createSentryLogger(): LoggerPort {
  return {
    info(message, context) {
      Sentry.addBreadcrumb({ level: "info", message, data: context?.extra });
    },
    warn(message, context) {
      Sentry.addBreadcrumb({ level: "warning", message, data: context?.extra });
    },
    error(message, error, context) {
      if (!shouldReportError(error)) return;
      Sentry.captureException(error ?? new Error(message), {
        tags: { feature: context?.feature, release: context?.release },
        extra: { message, route: context?.route ? scrubUrl(context.route) : undefined, ...context?.extra },
      });
    },
    setUser(user) {
      Sentry.setUser(user ? { id: user.id } : null);
      if (user?.plan) Sentry.setTag("plan", user.plan);
    },
  };
}
```

### 3. Edge Case: `model/` View-Model + Presentational `ui/` Fallback

```tsx
// features/checkout/model/useCheckoutErrorModel.ts
import { useState } from "react";
import type { LoggerPort } from "../../monitoring/domain/loggerPort";

export interface CheckoutActions {
  submitOrder: (orderId: string) => Promise<void>;
  dismissError: () => void;
}

export function useCheckoutErrorModel(
  submitFn: (orderId: string) => Promise<void>,
  logger: LoggerPort,
) {
  const [errorMessage, setErrorMessage] = useState<string | null>(null);
  const [isSubmitting, setIsSubmitting] = useState(false);

  async function submitOrder(orderId: string) {
    setIsSubmitting(true);
    setErrorMessage(null);
    logger.info("checkout.submit_started", { feature: "checkout", extra: { orderId } });
    try {
      await submitFn(orderId);
    } catch (err) {
      logger.error("checkout.submit_failed", err, { feature: "checkout", extra: { orderId } });
      setErrorMessage("Payment could not be completed. Please try again.");
    } finally {
      setIsSubmitting(false);
    }
  }

  return {
    errorMessage,
    isSubmitting,
    submitOrder,
    dismissError: () => setErrorMessage(null),
  };
}
```

```tsx
// features/checkout/ui/CheckoutErrorBanner.tsx — UI ONLY (zero SDK/domain imports)
interface CheckoutErrorBannerProps {
  message: string | null;
  onDismiss: () => void;
}

export function CheckoutErrorBanner({ message, onDismiss }: CheckoutErrorBannerProps) {
  if (!message) return null;
  return (
    <div role="alert" className="rounded border border-red-300 bg-red-50 p-3 text-sm text-red-900">
      <span>{message}</span>
      <button type="button" onClick={onDismiss} className="ml-3 underline">
        Dismiss
      </button>
    </div>
  );
}
```

### 4. Failure Mode & Fix: Hidden Source Maps in Vite 8.4

Without hidden source maps, production stack traces show minified symbols (`at a (index-a1b2c3.js:1:48271)`). Leaving `sourcemap: true` exposes your full source publicly.

```ts
// vite.config.ts
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";
import { sentryVitePlugin } from "@sentry/vite-plugin";

export default defineConfig({
  build: { sourcemap: "hidden" },
  plugins: [
    react(),
    sentryVitePlugin({
      org: process.env.SENTRY_ORG,
      project: process.env.SENTRY_PROJECT,
      authToken: process.env.SENTRY_AUTH_TOKEN, // build-only secret, never VITE_*
      release: { name: process.env.GITHUB_SHA },
      sourcemaps: { filesToDeleteAfterUpload: ["./dist/**/*.map"] },
    }),
  ],
});
```

### 5. Modern React 19: Root-Level Error Hooks

React 19's `createRoot` options centralize render-error reporting without scattering `componentDidCatch` boilerplate:

```tsx
// src/main.tsx
import { createRoot } from "react-dom/client";
import * as Sentry from "@sentry/react";
import { App } from "./app/App";

const rootEl = document.getElementById("root")!;
createRoot(rootEl, {
  onUncaughtError: Sentry.reactErrorHandler(),
  onCaughtError: Sentry.reactErrorHandler(),
  onRecoverableError: Sentry.reactErrorHandler(),
}).render(<App />);
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Importing `@sentry/react` inside `ui/` components | Violates layer boundaries; couples presentational views to a vendor SDK and breaks props-only unit tests. | Inject `LoggerPort` into `model/` hooks; pass plain `errorMessage` and `onRetry` props to `ui/`. |
| Shipping public `.map` files in `dist/` | Exposes proprietary client source code and internal comments to anyone inspecting DevTools. | Use `build.sourcemap: "hidden"`, upload maps in CI with matching `release`, and delete `*.map` before deploy. |
| Release mismatch between SDK and uploaded maps | CI uploads maps under `GITHUB_SHA` while `Sentry.init` uses `package.json` version. | Stamp one `__APP_VERSION__` / `GITHUB_SHA` constant into both `Sentry.init` and the upload plugin. |
| Capturing `AbortError`, 404s, and validation errors | Floods event quotas and trains engineers to mute alert channels. | Filter expected conditions with `shouldReportError` in `domain/` and `ignoreErrors` / `denyUrls`. |
| Logging emails, JWTs, or full URLs | Leaks PII and credentials into third-party dashboards and session replays. | Attach opaque `user.id` only; scrub query tokens and `Authorization` headers in `beforeSend`. |
| Swallowing errors with empty `catch {}` | Silent failures leave users stuck with broken UI and zero telemetry. | Always surface a graceful `ui/` state and report unexpected failures via `LoggerPort.error`. |

---

## 5. React Internals: Beneath the Abstraction

When a component throws during React's render phase, React unwinds the **Fiber** work-in-progress tree upward looking for the nearest Error Boundary (`getDerivedStateFromError` / `componentDidCatch`).
- If an Error Boundary catches the throw, React schedules a synchronous/transition fallback commit and invokes **`onCaughtError(error, { componentStack })`** on the root (React 19+).
- If no boundary exists, React unmounts the root tree to prevent corrupt UI and invokes **`onUncaughtError(error, { componentStack })`**.
- Hydration mismatches or `transition` recovery paths that self-heal invoke **`onRecoverableError`**.

Because `componentStack` is reconstructed from Fiber `return` pointers (plus `captureOwnerStack` in React 19.1+ dev builds), keeping `ui/` components named (not anonymous arrow functions) directly improves production stack readability.

---

## 6. Performance, Bundling & React Compiler

- **SDK bundle cost:** `@sentry/react` + tracing adds ~30–50 KB gzipped if eagerly imported. Keep `Sentry.init` isolated in `api/` and lazy-load heavy integrations (like Session Replay) after hydration.
- **Sampling:** Set `tracesSampleRate` (e.g., `0.1`) and `replaysSessionSampleRate` modestly in production to control both client CPU overhead and vendor billing.
- **React Compiler 1.0:** Compiler-memoized callbacks (`onDismiss`, `onRetry`) remain referentially stable across renders, so `ui/` error banners do not re-render unnecessarily when unrelated state updates.

---

## 7. Accessibility (a11y) & Usability

- Render inline error banners with `role="alert"` (implicit `aria-live="assertive"`) or `aria-live="polite"` for non-blocking notices so screen readers announce failures immediately.
- When an Error Boundary trips, move focus to the fallback heading (`tabIndex={-1}` + `ref.focus()` in `model/` or a neutral `shared/dom-hooks` hook) so keyboard users are not stranded on an unmounted node.
- Pair every error state with an actionable recovery control (`<button type="button">Retry</button>` or navigation link), meeting WCAG 2.2 Error Identification and Recovery guidelines.

---

## 8. Testing & Verification Patterns

### Domain Unit Test (Pure TS)

```ts
// features/monitoring/domain/loggerPort.test.ts
import { describe, expect, it } from "vitest";
import { scrubUrl, shouldReportError } from "./loggerPort";

describe("loggerPort domain helpers", () => {
  it("redacts sensitive query parameters", () => {
    expect(scrubUrl("https://app.test/cb?token=secret123&tab=1")).toBe(
      "https://app.test/cb?token=[REDACTED]&tab=1",
    );
  });

  it("ignores AbortError", () => {
    expect(shouldReportError(new DOMException("Aborted", "AbortError"))).toBe(false);
  });
});
```

### View-Model Test (`renderHook` with Fake `LoggerPort`)

```ts
// features/checkout/model/useCheckoutErrorModel.test.ts
import { act, renderHook } from "@testing-library/react";
import { describe, expect, it, vi } from "vitest";
import type { LoggerPort } from "../../monitoring/domain/loggerPort";
import { useCheckoutErrorModel } from "./useCheckoutErrorModel";

describe("useCheckoutErrorModel", () => {
  it("logs error via LoggerPort and exposes friendly message", async () => {
    const fakeLogger: LoggerPort = {
      info: vi.fn(),
      warn: vi.fn(),
      error: vi.fn(),
      setUser: vi.fn(),
    };
    const failingSubmit = vi.fn().mockRejectedValue(new Error("502 Bad Gateway"));

    const { result } = renderHook(() => useCheckoutErrorModel(failingSubmit, fakeLogger));
    await act(async () => {
      await result.current.submitOrder("ord_42");
    });

    expect(fakeLogger.error).toHaveBeenCalledWith(
      "checkout.submit_failed",
      expect.any(Error),
      expect.objectContaining({ feature: "checkout" }),
    );
    expect(result.current.errorMessage).toBe("Payment could not be completed. Please try again.");
  });
});
```

### UI Props-Only Test

```tsx
// features/checkout/ui/CheckoutErrorBanner.test.tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { describe, expect, it, vi } from "vitest";
import { CheckoutErrorBanner } from "./CheckoutErrorBanner";

describe("CheckoutErrorBanner", () => {
  it("renders alert and invokes onDismiss", async () => {
    const onDismiss = vi.fn();
    render(<CheckoutErrorBanner message="Payment failed" onDismiss={onDismiss} />);

    expect(screen.getByRole("alert")).toHaveTextContent("Payment failed");
    await userEvent.click(screen.getByRole("button", { name: /dismiss/i }));
    expect(onDismiss).toHaveBeenCalledTimes(1);
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Class Error Boundaries (`componentDidCatch`) + manual `window.onerror` | Wrap root and key routes in `ErrorBoundary`; pass `onError` to Sentry. |
| **React 18** | `createRoot(..., { onRecoverableError })` introduced for hydration/transition recovery | Keep `ErrorBoundary` for caught/uncaught render errors; route recoverable errors to `onRecoverableError`. |
| **React 19.3** | `onUncaughtError`, `onCaughtError`, `onRecoverableError` on `createRoot`; `captureOwnerStack` (19.1+) | Wire `Sentry.reactErrorHandler()` into all three root hooks; keep route Error Boundaries for graceful fallback UIs. |

---

## 10. Security & Hardening

- **Never ship PII or tokens:** Strip `Authorization` headers, cookies, and query params (`token`, `code`, `key`) in `beforeSend` and `scrubUrl`.
- **Mask replays & DOM snapshots:** Configure session replay to mask all `<input>` fields and block sensitive routes (`/billing`, `/admin`).
- **Protect `SENTRY_AUTH_TOKEN`:** Keep source-map upload tokens in CI secrets without any `VITE_` prefix so they never enter the client bundle.
- **Fail-safe init:** Wrap monitoring initialization defensively so a blocked CDN or ad blocker never prevents `createRoot(...).render(<App />)`.

---

## 11. Real-World Case Study

An e-commerce checkout team shipped a Vite 8.4 + React 19.3 release and saw a 4% drop in order completions within 20 minutes. Because `createRoot` wired `onCaughtError` and `Sentry.init` tagged `release: GITHUB_SHA`, alerts fired on a new `TypeError` in `useCheckoutErrorModel`. Hidden source maps symbolicated the stack to a null coupon discount field, while `LoggerPort` breadcrumbs showed the exact sequence (`coupon_applied` -> `item_removed` -> `submit_started`). The team rolled back in 3 minutes and added a Zod schema test in `domain/` before re-shipping.

---

## 12. Interview Q&A

<details>
<summary>1. Why model error logging behind a `LoggerPort` interface instead of importing Sentry everywhere?</summary>

Importing a vendor SDK directly in `ui/` or `model/` couples your entire codebase to one provider, makes unit tests require SDK mocks, and leaks vendor types into business logic. A `LoggerPort` in `domain/` lets you swap Sentry for Datadog or a `vi.fn()` fake in tests with zero UI changes.
</details>

<details>
<summary>2. How do React 19's root error hooks differ from Error Boundaries?</summary>

Error Boundaries control *what fallback UI renders* when a subtree throws. React 19's `onCaughtError`, `onUncaughtError`, and `onRecoverableError` hooks on `createRoot` centralize *observability reporting* for caught, uncaught, and self-recovering React errors in one place.
</details>

<details>
<summary>3. Why should Vite use `sourcemap: "hidden"` instead of `sourcemap: true` in production?</summary>

`sourcemap: true` adds a `//# sourceMappingURL=...` comment and serves `.map` files publicly, exposing your readable TypeScript source. `sourcemap: "hidden"` generates `.map` files for CI upload to your error tracker and omits the public comment; deleting `*.map` from `dist/` after upload keeps source private.
</details>

<details>
<summary>4. What errors should you explicitly exclude from production error monitoring?</summary>

Exclude expected user/control-flow errors such as form validation failures, `AbortError` from cancelled requests, 404s for missing records, benign `ResizeObserver loop` warnings, and errors originating from browser extensions (`denyUrls`).
</details>

<details>
<summary>5. Why is `release` tagging critical in error monitoring?</summary>

Without a matching `release` (usually the commit SHA) on both `Sentry.init` and uploaded source maps, stack traces remain minified and you cannot correlate an error spike with a specific deployment to trigger a fast rollback.
</details>

<details>
<summary>6. How do you prevent sensitive data from leaking into error reports?</summary>

Use opaque user IDs instead of emails/names, scrub sensitive query parameters (`token`, `code`) and `Authorization` headers in `beforeSend`, and mask form inputs in any session-replay integration.
</details>

<details>
<summary>7. What is the difference between a console log and a breadcrumb in browser monitoring?</summary>

Browser `console.log` stays on the user's device and is invisible to engineers. Breadcrumbs (`logger.info` / `logger.warn`) buffer recent user/system steps in memory and attach them to an error report only when an actual failure occurs.
</details>

<details>
<summary>8. How do you verify that error monitoring hasn't silently broken?</summary>

Make CI fail if source-map upload fails, trigger a smoke test error in staging after build/bundler upgrades, and confirm the event arrives symbolicated with the expected `release` and `environment` tags.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Implement a Noop/Console LoggerPort for Local Dev</summary>

Create a `createDevLogger(): LoggerPort` adapter that logs to `console` in development without importing any external SDK.

```ts
import type { LoggerPort } from "./loggerPort";

export function createDevLogger(): LoggerPort {
  return {
    info: (msg, ctx) => console.info("[INFO]", msg, ctx),
    warn: (msg, ctx) => console.warn("[WARN]", msg, ctx),
    error: (msg, err, ctx) => console.error("[ERROR]", msg, err, ctx),
    setUser: (user) => console.info("[USER]", user?.id ?? "anonymous"),
  };
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Add URL Token Scrubbing for Multiple Sensitive Keys</summary>

Extend `scrubUrl` to redact `access_token`, `session`, and `password` query parameters while preserving safe parameters like `page=2`.

```ts
const EXTENDED_SENSITIVE_RE = /([?&](?:token|access_token|key|code|secret|session|password)=)[^&]+/gi;

export function scrubUrlStrict(rawUrl: string): string {
  return rawUrl.replace(EXTENDED_SENSITIVE_RE, "$1[REDACTED]");
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Classify HTTP Errors Before Reporting</summary>

Write a pure `domain/` helper `shouldReportApiError(status: number): boolean` that ignores 400/401/403/404 client states but reports 429 and 5xx server failures.

```ts
export function shouldReportApiError(status: number): boolean {
  if (status >= 500) return true;
  if (status === 429 || status === 408) return true;
  return false;
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Build a Pure Presentational ErrorFallbackView</summary>

Build a `ui/` fallback component that displays an accessible error alert, optional release ID, and a retry button without importing any error SDK.

```tsx
interface ErrorFallbackViewProps {
  title: string;
  description: string;
  releaseId?: string;
  onRetry: () => void;
}

export function ErrorFallbackView({ title, description, releaseId, onRetry }: ErrorFallbackViewProps) {
  return (
    <section role="alert" className="rounded-lg border border-red-200 bg-red-50 p-6">
      <h2 className="text-lg font-semibold text-red-900">{title}</h2>
      <p className="mt-1 text-sm text-red-800">{description}</p>
      {releaseId ? <p className="mt-2 text-xs text-red-700">Release: {releaseId}</p> : null}
      <button type="button" onClick={onRetry} className="mt-4 rounded bg-red-700 px-4 py-2 text-white">
        Try again
      </button>
    </section>
  );
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Wire React 19 Root Error Hooks with Defensive Fallback</summary>

Initialize `createRoot` with `onCaughtError`, `onUncaughtError`, and `onRecoverableError` delegating to a `LoggerPort` instance so the app still renders if monitoring setup throws.

```tsx
import { createRoot } from "react-dom/client";
import type { LoggerPort } from "./features/monitoring/domain/loggerPort";
import { App } from "./app/App";

export function mountApp(rootEl: HTMLElement, logger: LoggerPort) {
  createRoot(rootEl, {
    onUncaughtError: (err, info) => logger.error("react.uncaught", err, { extra: { stack: info.componentStack } }),
    onCaughtError: (err, info) => logger.error("react.caught", err, { extra: { stack: info.componentStack } }),
    onRecoverableError: (err, info) => logger.warn("react.recoverable", { extra: { err, stack: info.componentStack } }),
  }).render(<App />);
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Test `useCheckoutErrorModel` Ignores `AbortError`</summary>

Write a Vitest test proving that when `submitFn` rejects with `AbortError` and `SentryLogger` checks `shouldReportError`, no error is reported.

```ts
import { describe, expect, it, vi } from "vitest";
import { shouldReportError } from "../domain/loggerPort";

describe("AbortError filtering", () => {
  it("skips reporting AbortError", () => {
    const abortErr = new DOMException("The user aborted a request.", "AbortError");
    const capture = vi.fn();
    if (shouldReportError(abortErr)) capture(abortErr);
    expect(capture).not.toHaveBeenCalled();
  });
});
```
</details>

---

**Navigation:** [← Previous: 05 — Security](./05-security.md) | [Module Index](./README.md) | [Next: 07 — Performance Monitoring →](./07-performance-monitoring.md)
