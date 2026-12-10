# API Error Handling

- **Topic**: `11-api-integration`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Pure classification predicates in `domain/` add zero React runtime cost; global `QueryCache`/`MutationCache` error policies live in `api/`/`model/`, keeping `ui/` strictly presentational.

---

## 1. Concept Overview

Network requests fail constantly: Wi-Fi drops, tokens expire, validation rejects fields, and proxies return `502`s. Treating every failure as `"Something went wrong"` breaks UX. Effective error handling has three steps: **classify** the failure in `domain/`, **decide** the policy (retry, ignore, redirect, log) in `api/` & `model/`, and **render** it on the right UI surface in `ui/`.

```mermaid
flowchart TD
  Api["api/ApiClient throws ApiError"] --> Classify["domain/classifyError (status + code)"]
  Classify -->|422 Validation| Form["model/ maps fieldErrors -> ui/Form (inline)"]
  Classify -->|401 Auth| Refresh["api/RefreshingApiClient (silent refresh)"]
  Classify -->|5xx / Network| Retry["model/ TanStack Query retry (idempotent GETs)"]
  Classify -->|AbortError| Ignore["Ignore (navigation / cleanup)"]
```

| Failure Kind | Example | Policy | UI Surface |
| :--- | :--- | :--- | :--- |
| **Network / Timeout** | Offline (`status: 0`), `TimeoutError` | Retry idempotent `GET`s | Inline error + Retry button |
| **Abort** | `AbortError` from navigation | **Ignore** | None |
| **Validation (`400`/`422`)** | RFC 9457 field errors | Do not retry | Inline under each field |
| **Auth / Forbidden (`401`/`403`)** | Expired token / no role | `401` -> refresh; `403` -> stop | Redirect or permission alert |
| **Rate Limit (`429`) / `5xx`** | Burst limit / outage | Exponential backoff + jitter | Inline retry or toast |

---

## 2. Key Mechanics & Architecture

- **Branch on `status` and machine `code`, never `message`**: Human messages get translated or reworded; branch on `ApiError.status` and RFC 9457 `code` (e.g., `"VALIDATION_FAILED"`).
- **Hide raw `5xx` details**: Never render SQL errors or stack traces in `ui/`. Show a safe fallback message and log context (`endpoint`, `status`, `X-Request-Id`) with sensitive fields redacted.
- **Retry rules**: Retry transient network errors, timeouts, `429`, and `502`/`503`/`504` on idempotent `GET`s (max 2–3 attempts with exponential backoff + jitter). Never auto-retry `4xx` validation/auth errors or non-idempotent `POST`s unless using idempotency keys.
- **Prevent double-reporting**: In TanStack Query v5.108, configure `MutationCache.onError` to toast only when `mutation.options.onError` is absent, and `QueryCache.onError` to toast only on background refetches (`query.state.data !== undefined`).

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Predicates run synchronously in `domain/`; retry/toast policies run in `model/`/`QueryClient` callbacks. |
| **Batching Semantics** | `setError` + toast/banner state updates batch in React 19 async handlers. |
| **StrictMode Behavior** | Aborted first-mount queries reject with `AbortError`—must be filtered by `isAbort(err)`. |
| **React Compiler Impact** | Compiler 1.0 auto-memoizes `onRetry` and `onDismiss` callbacks passed to `ui/ErrorAlert`. |

---

## 3. Real-World Code Examples

### Layered Example: `domain/` -> `api/` -> `model/` -> `ui/`

#### 1. `domain/error-classifier.ts` (Pure TS + Zod v4 RFC 9457 Validation)
```ts
import { z } from "zod";
import { ApiError } from "./api-error";

export const FieldErrorsSchema = z.record(z.string(), z.array(z.string()));
export type FieldErrors = z.infer<typeof FieldErrorsSchema>;

export const isApiError = (e: unknown): e is ApiError => e instanceof ApiError;
export const isAbort = (e: unknown): boolean => e instanceof DOMException && e.name === "AbortError";
export const isNetworkError = (e: unknown): boolean => isApiError(e) && e.status === 0;
export const isUnauthorized = (e: unknown): boolean => isApiError(e) && e.status === 401;
export const isForbidden = (e: unknown): boolean => isApiError(e) && e.status === 403;
export const isValidation = (e: unknown): boolean =>
  isApiError(e) && (e.status === 400 || e.status === 422);
export const isServerError = (e: unknown): boolean => isApiError(e) && e.status >= 500;

export function extractFieldErrors(error: unknown): FieldErrors | null {
  if (!isValidation(error)) return null;
  const parsed = FieldErrorsSchema.safeParse(error.details);
  return parsed.success ? parsed.data : null;
}

export function getSafeErrorMessage(error: unknown): string {
  if (isNetworkError(error)) return "Cannot reach the server. Check your connection.";
  if (isForbidden(error)) return "You do not have permission to perform this action.";
  if (isServerError(error)) return "Something went wrong on our side. Please try again.";
  if (isApiError(error)) return error.message;
  return "An unexpected error occurred.";
}
```

#### 2. `api/query-client-factory.ts` (`Notifier` interface + Real & Fake + Retry Policy)
```ts
import { MutationCache, QueryCache, QueryClient } from "@tanstack/react-query";
import { getSafeErrorMessage, isAbort, isApiError, isUnauthorized } from "../domain/error-classifier";

export interface Notifier {
  error(message: string): void;
}

export class FakeNotifier implements Notifier {
  readonly messages: string[] = [];
  error(message: string) { this.messages.push(message); }
}

export function createAppQueryClient(notifier: Notifier) {
  return new QueryClient({
    defaultOptions: {
      queries: {
        retry: (failureCount, error) => {
          if (isAbort(error)) return false;
          if (isApiError(error) && error.status >= 400 && error.status < 500 && error.status !== 429) {
            return false;
          }
          return failureCount < 2;
        },
      },
      mutations: { retry: false },
    },
    queryCache: new QueryCache({
      onError: (error, query) => {
        if (isAbort(error) || isUnauthorized(error)) return;
        // Initial loads show inline errors; only toast failed background refetches
        if (query.state.data !== undefined) notifier.error(getSafeErrorMessage(error));
      },
    }),
    mutationCache: new MutationCache({
      onError: (error, _vars, _ctx, mutation) => {
        if (mutation.options.onError || isAbort(error) || isUnauthorized(error)) return;
        notifier.error(getSafeErrorMessage(error));
      },
    }),
  });
}
```

#### 3. `model/useCreateProjectViewModel.ts` & `ui/ErrorAlert.tsx`
```tsx
// model/useCreateProjectViewModel.ts
import { useState } from "react";
import { useMutation } from "@tanstack/react-query";
import type { ApiClient } from "../api/api-client";
import { extractFieldErrors, getSafeErrorMessage, type FieldErrors } from "../domain/error-classifier";

export function useCreateProjectViewModel(api: ApiClient) {
  const [fieldErrors, setFieldErrors] = useState<FieldErrors>({});
  const [bannerError, setBannerError] = useState<string | null>(null);

  const mutation = useMutation({
    mutationFn: (name: string) => api.post("/projects", { name }),
    onMutate: () => {
      setFieldErrors({});
      setBannerError(null);
    },
    onError: (err) => {
      const fields = extractFieldErrors(err);
      if (fields) {
        setFieldErrors(fields);
        return;
      }
      setBannerError(getSafeErrorMessage(err));
    },
  });

  return {
    fieldErrors,
    bannerError,
    isPending: mutation.isPending,
    submit: (name: string) => mutation.mutate(name),
  };
}
```

```tsx
// ui/ErrorAlert.tsx — Pure UI: Props in, Events out
type ErrorAlertProps = {
  message: string | null;
  onRetry?: () => void;
};

export function ErrorAlert({ message, onRetry }: ErrorAlertProps) {
  if (!message) return null;
  return (
    <div role="alert">
      <p>{message}</p>
      {onRetry && (
        <button type="button" onClick={onRetry}>Try again</button>
      )}
    </div>
  );
}
```

```text
Output:
- 422 { errors: { name: ["Too short"] } } -> extractFieldErrors returns { name: ["Too short"] }; bannerError stays null.
- 500 Internal Server Error -> getSafeErrorMessage returns generic safe string; FakeNotifier not double-called because mutation defines onError.
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Matching `error.message.includes("not found")` | Fragile against localization and backend copy edits | Branch on `ApiError.status` and machine `code` |
| Toasting `422` validation errors | Users lose context on which input failed | Map `extractFieldErrors` to inline per-field messages |
| Double-toasting in both `useMutation` and `MutationCache` | Global cache handler fires even when component handled the error | Guard `if (mutation.options.onError) return;` in `MutationCache` |
| Auto-retrying `4xx` or `POST` mutations | `4xx` won't succeed on retry; `POST` retries duplicate records | Return `false` for `4xx` (except `429`) and disable `mutations.retry` |
| Rendering raw `5xx` server text in `ui/` | Leaks stack traces, SQL fragments, or internal hostnames | Map `>= 500` to a generic message in `getSafeErrorMessage` |
| Trusting `navigator.onLine === true` | Only checks network interface presence, not internet reachability | Treat `false` as offline, but rely on `status === 0` request failures |

---

## 5. React Internals: Beneath the Abstraction

TanStack Query's `QueryCache` and `MutationCache` operate outside React components, receiving every settled observer result. Keeping `Notifier` as an injected interface lets `createAppQueryClient` route background errors to Sonner (`<Toaster />` in `ui/`) without importing UI components into `api/`. Meanwhile, `ErrorBoundary` catches synchronous render errors, whereas async `ApiError`s are handled explicitly via query/mutation error states.

---

## 6. Performance, Bundling & React Compiler

- **Zero-cost predicates**: `domain/error-classifier.ts` is pure TS (~0.4 kB) and tree-shaken cleanly.
- **Controlled backoff**: TanStack Query's default exponential backoff (`min(1000 * 2 ** attempt, 30_000)`) prevents retry storms against recovering servers.
- **React Compiler 1.0**: Auto-memoizes `onRetry` callbacks passed into `ErrorAlert`.

---

## 7. Accessibility (a11y) & Usability

- Render inline error banners with `role="alert"` and associate field errors with inputs via `aria-invalid="true"` and `aria-describedby`.
- Every error state must offer a **next step** (Retry button, Back link, or field correction hint)—never a dead-end message.

---

## 8. Testing & Verification Patterns

1. **Domain unit test**: Test `extractFieldErrors` and `getSafeErrorMessage` with `422`, `500`, `403`, and `status: 0` `ApiError`s—zero React.
2. **QueryClient policy test**: Pass `FakeNotifier` to `createAppQueryClient`, trigger a failed background refetch vs. initial load, and assert `FakeNotifier.messages` only receives the background failure.
3. **UI props-only test**: Render `<ErrorAlert message="Server unavailable" onRetry={vi.fn()} />` and assert `role="alert"` and button callback.

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Component-level `try/catch` + local `error` state common. | Centralize `ApiError` + `QueryCache` policies. |
| **React 18** | StrictMode double-effects expose unhandled `AbortError`s. | Filter `isAbort(err)` in global error handlers. |
| **React 19.3** | `useActionState` returns action errors directly; TanStack Query v5.108 drops `useQuery.onError`. | Handle per-mutation errors in `useMutation.onError` and global policies in `QueryCache`/`MutationCache`. |

---

## 10. Security & Hardening

- **No information leakage**: Generic login errors (`"Invalid email or password"`) prevent account enumeration; generic `5xx` messages prevent stack-trace disclosure.
- **Sanitized monitoring**: Log `status`, `code`, `endpoint`, and `X-Request-Id` to observability tools—never `Authorization` headers, cookies, or raw request bodies.
- **Field allow-listing**: Only map server field errors onto known form fields; ignore unexpected keys.

---

## 11. Real-World Case Study

A checkout flow suffered duplicate order submissions and confusing double toasts because `axios-retry` retried `POST /orders` on `500`s and both `useMutation` and `QueryCache` toasted errors. Moving error classification into `domain/`, disabling mutation retries, guarding `mutation.options.onError` in `MutationCache`, and routing `422`s to inline field errors eliminated duplicate charges and halved support tickets.

---

## 12. Interview Q&A

<details>
<summary>1. Why should you never branch on <code>error.message</code> text?</summary>
Human-readable messages change with copy edits and localization. Always branch on HTTP <code>status</code> and stable machine-readable <code>code</code>s (e.g., RFC 9457).
</details>

<details>
<summary>2. Which HTTP failures should be retried automatically, and which should not?</summary>
Retry transient network errors, timeouts, <code>429</code>, and <code>502/503/504</code> on idempotent <code>GET</code>s. Never auto-retry <code>4xx</code> validation/auth errors or non-idempotent <code>POST</code>s without idempotency keys.
</details>

<details>
<summary>3. How do you avoid double-toasting in TanStack Query v5?</summary>
In <code>MutationCache.onError</code>, return early if <code>mutation.options.onError</code> is defined. In <code>QueryCache.onError</code>, only toast when <code>query.state.data !== undefined</code> (background refetch).
</details>

<details>
<summary>4. Why must <code>AbortError</code> be excluded from error alerts and monitoring?</summary>
Aborts happen normally on route navigation, superseded searches, and StrictMode double-mounts. Reporting them creates false alerts and log noise.
</details>

<details>
<summary>5. Why is <code>navigator.onLine === true</code> unreliable?</summary>
It only indicates that a network interface is up, not that the internet or your API is reachable. Actual request failures (<code>status: 0</code>) are the reliable signal.
</details>

<details>
<summary>6. Where do <code>422</code> field validation errors belong in the UI?</summary>
Inline next to the corresponding form inputs (with <code>aria-describedby</code>), never in a generic toast that disappears before the user can fix the fields.
</details>

<details>
<summary>7. Why hide raw <code>5xx</code> error messages from users?</summary>
Raw server messages can expose SQL queries, file paths, or stack traces. Show a safe fallback message and log the technical context separately.
</details>

<details>
<summary>8. Why did TanStack Query v5 remove <code>onError</code> from <code>useQuery</code>?</summary>
Component-level <code>useQuery.onError</code> fired once per observer, causing N duplicate toasts when N components subscribed to the same query. <code>QueryCache.onError</code> runs once per query failure.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Write a safe retry predicate for TanStack Query</summary>

```ts
import { isAbort, isApiError } from "../domain/error-classifier";

export function shouldRetryQuery(failureCount: number, error: unknown): boolean {
  if (isAbort(error)) return false;
  if (isApiError(error) && error.status >= 400 && error.status < 500 && error.status !== 429) {
    return false;
  }
  return failureCount < 2;
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Parse <code>Retry-After</code> header into milliseconds</summary>

```ts
export function parseRetryAfterMs(headerValue: string | null, fallbackMs = 2000): number {
  if (!headerValue) return fallbackMs;
  const seconds = Number(headerValue);
  if (Number.isFinite(seconds)) return Math.max(0, seconds * 1000);
  const dateMs = Date.parse(headerValue);
  return Number.isFinite(dateMs) ? Math.max(0, dateMs - Date.now()) : fallbackMs;
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Exponential backoff with full jitter</summary>

```ts
export function backoffWithJitter(attempt: number, baseMs = 500, maxMs = 15_000): number {
  const cap = Math.min(maxMs, baseMs * 2 ** attempt);
  return Math.round(Math.random() * cap);
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Filter server field errors to known form fields</summary>

```ts
export function pickKnownFieldErrors<K extends string>(
  serverErrors: Record<string, string[]>,
  allowedKeys: ReadonlySet<K>,
): Partial<Record<K, string>> {
  const result: Partial<Record<K, string>> = {};
  for (const [key, messages] of Object.entries(serverErrors)) {
    if (allowedKeys.has(key as K) && messages[0]) {
      result[key as K] = messages[0];
    }
  }
  return result;
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Test <code>QueryCache.onError</code> with <code>FakeNotifier</code></summary>

```ts
import { describe, expect, it } from "vitest";
import { createAppQueryClient, FakeNotifier } from "../api/query-client-factory";
import { ApiError } from "../domain/api-error";

describe("QueryClient error policy", () => {
  it("toasts only on background refetch errors, not initial load", async () => {
    const notifier = new FakeNotifier();
    const qc = createAppQueryClient(notifier);
    await qc.fetchQuery({ queryKey: ["k"], queryFn: async () => "cached" });
    await qc.fetchQuery({
      queryKey: ["k"],
      queryFn: async () => { throw new ApiError({ status: 500, message: "DB crash" }); },
      retry: false,
    }).catch(() => {});
    expect(notifier.messages).toEqual(["Something went wrong on our side. Please try again."]);
  });
});
```
</details>

<details>
<summary>Exercise 6 (Hard): Pure <code>ui/FieldErrorList.tsx</code> accessible error summary</summary>

```tsx
type FieldErrorListProps = {
  errors: Record<string, string[]>;
};

export function FieldErrorList({ errors }: FieldErrorListProps) {
  const entries = Object.entries(errors);
  if (entries.length === 0) return null;
  return (
    <ul role="alert" aria-label="Form errors">
      {entries.map(([field, msgs]) => (
        <li key={field}><strong>{field}:</strong> {msgs[0]}</li>
      ))}
    </ul>
  );
}
```
</details>

---

**Navigation:** [← Previous: Refresh Token Flow](./04-refresh-token-flow.md) | [Module Index](./README.md) | [Next: Realtime Communication →](./06-realtime-communication.md)
