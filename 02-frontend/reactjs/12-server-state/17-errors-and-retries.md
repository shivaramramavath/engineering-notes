# Errors, Retries, and Recovery (`retry`, `throwOnError`, `QueryErrorResetBoundary`)

- **Topic**: `12-server-state`
- **React version**: React 19.3 (TanStack Query v5.108, `react-error-boundary`)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, TanStack Query v5.108
- **Bundle / compiler notes**: Domain error classes (`ApiError`) live in `domain/`; retry predicates and `QueryCache.onError` live in `api/` / `model/`; `ui/` receives plain `errorMessage` strings and `onRetry` callbacks.

---

## 1. Concept Overview

Network requests fail—sometimes transiently (503 gateway timeout, flaky mobile connection) and sometimes permanently (401 unauthorized, 404 not found, 422 validation error). Blindly retrying every error wastes bandwidth and delays error feedback for 4xx responses, while never retrying drops transient hiccups.

TanStack Query v5 provides a structured error-handling pipeline:
1. **Per-query `retry` & `retryDelay`**: Smart exponential backoff that skips non-retryable 4xx errors.
2. **Inline vs Boundary errors (`throwOnError`)**: Route fatal 5xx errors to a React `ErrorBoundary` while keeping recoverable/inline errors in local UI state.
3. **Global `QueryCache({ onError })`**: Side-effect notifications (toasts/telemetry) fired **once per failed query**, never duplicated across multiple mounted observers.

```text
queryFn throws ApiError(status)
  ├── status < 500 (except 408/429)? ──▶ retry: false ──▶ immediate error state
  └── status >= 500 / network error?  ──▶ exponential backoff (1s -> 2s -> 4s)
        └── retries exhausted ──▶ QueryCache.onError (toast) + throwOnError / inline UI
```

### When to Use
- **Custom `retry(failureCount, error)`**: In every production `QueryClient` so 400/401/403/404 errors fail fast while 5xx/network errors retry.
- **`QueryErrorResetBoundary` + `ErrorBoundary`**: When using `useSuspenseQuery` or `throwOnError: true` so clicking "Try Again" resets the failed query state before re-rendering.

### When NOT to Use
- Do **not** put toast notifications inside `useEffect` watching `query.error` in components—if 3 components subscribe to the same `queryKey`, you will fire 3 duplicate toasts. Use `QueryCache({ onError })` instead.

---

## 2. Key Mechanics & Architecture

1. **`retry` & `retryDelay` Defaults**:
   - Default `retry` is `3` on client (`0` on SSR).
   - Default `retryDelay` is `attemptIndex => Math.min(1000 * 2 ** attemptIndex, 30_000)`.
   - Note: `useMutation` defaults to `retry: 0` because non-idempotent mutations (`POST /orders`) should not blindly retry without idempotency keys.
2. **`throwOnError` (v5 replacement for `useErrorBoundary`)**:
   - Accepts a boolean or predicate `(error, query) => boolean`.
   - Example: `throwOnError: (error) => error instanceof ApiError && error.status >= 500` lets 404s render an inline "Not found" state while 500s bubble to the nearest `<ErrorBoundary>`.
3. **`QueryErrorResetBoundary` & `useQueryErrorResetBoundary()`**:
   - When an ErrorBoundary catches a thrown query error, TanStack Query still holds the error state in cache. Wrapping the `ErrorBoundary` in `<QueryErrorResetBoundary>` and calling `reset()` inside `onReset` clears the error so the retry actually re-fetches.

### Technical Characteristics Table

| Characteristic | Behavior in TanStack Query v5.108 + React 19.3 |
| :--- | :--- |
| **Execution Phase** | `Retryer` manages backoff timers outside React render; `throwOnError` throws during render when `status === 'error'`. |
| **Batching Semantics** | During retries, `status` stays `'pending'` (initial load) or `'success'` (background refetch) while `failureCount` increments. |
| **StrictMode Behavior** | Retry timers are cleaned up if the query is cancelled/unmounted during StrictMode checks. |
| **React Compiler Impact** | Pure `onRetry` callbacks from `model/` (`() => void query.refetch()`) are auto-memoized by React Compiler 1.0. |

---

## 3. Real-World Code Examples

### Layer 1: `domain/errors.ts` (Pure Domain Error Model)
```ts
export class ApiError extends Error {
  readonly status: number;
  readonly code: string;

  constructor(status: number, code: string, message: string) {
    super(message);
    this.name = 'ApiError';
    this.status = status;
    this.code = code;
  }
}

export function isRetryableHttpError(error: unknown): boolean {
  if (!(error instanceof ApiError)) return true; // Network / timeout errors are retryable
  return error.status === 408 || error.status === 429 || error.status >= 500;
}

export function toUserErrorMessage(error: unknown): string {
  if (error instanceof ApiError) {
    if (error.status === 404) return 'The requested billing record was not found.';
    if (error.status === 403) return 'You do not have permission to view this billing record.';
    return `Service error (${error.status}): ${error.message}`;
  }
  return 'Unable to reach the server. Please check your connection.';
}
```

### Layer 2: `api/billingApi.ts` & `api/queryClient.ts` (Global Error Policy)
```ts
import { QueryCache, QueryClient, queryOptions } from '@tanstack/react-query';
import { isRetryableHttpError } from '../domain/errors';

export interface BillingSummary {
  accountId: string;
  balanceCents: number;
}

export interface BillingApiClient {
  getSummary(accountId: string, signal?: AbortSignal): Promise<BillingSummary>;
}

export interface NotifierPort {
  error(message: string): void;
}

export const billingSummaryOptions = (api: BillingApiClient, accountId: string) =>
  queryOptions({
    queryKey: ['billing', 'summary', accountId] as const,
    queryFn: ({ signal }) => api.getSummary(accountId, signal),
  });

export function createAppQueryClient(notifier: NotifierPort): QueryClient {
  return new QueryClient({
    queryCache: new QueryCache({
      onError: (error, query) => {
        // Only toast on background refetch failures when stale data is already on screen
        if (query.state.data !== undefined) {
          notifier.error(`Background sync failed: ${error.message}`);
        }
      },
    }),
    defaultOptions: {
      queries: {
        retry: (failureCount, error) => failureCount < 3 && isRetryableHttpError(error),
        retryDelay: (attempt) => Math.min(1000 * 2 ** attempt, 30_000),
      },
    },
  });
}
```

### Layer 3: `model/useBillingViewModel.ts` (Model Layer)
```tsx
import { useQuery } from '@tanstack/react-query';
import { billingSummaryOptions, type BillingApiClient } from '../api/billingApi';
import { toUserErrorMessage } from '../domain/errors';

export function useBillingViewModel(api: BillingApiClient, accountId: string) {
  const query = useQuery(billingSummaryOptions(api, accountId));

  return {
    summary: query.data ?? null,
    isLoading: query.isPending,
    errorMessage: query.isError ? toUserErrorMessage(query.error) : null,
    isRetrying: query.isFetching && query.failureCount > 0,
    onRetry: () => void query.refetch(),
  };
}
```

### Layer 4: `ui/BillingPanelView.tsx` (Pure Presentational Component)
```tsx
import type { BillingSummary } from '../api/billingApi';

export interface BillingPanelViewProps {
  summary: BillingSummary | null;
  isLoading: boolean;
  isRetrying: boolean;
  errorMessage: string | null;
  onRetry: () => void;
}

export function BillingPanelView({
  summary,
  isLoading,
  isRetrying,
  errorMessage,
  onRetry,
}: BillingPanelViewProps) {
  if (isLoading) {
    return (
      <p role="status">
        {isRetrying ? 'Temporary issue, retrying...' : 'Loading billing summary...'}
      </p>
    );
  }

  if (errorMessage) {
    return (
      <div role="alert">
        <p>{errorMessage}</p>
        <button type="button" onClick={onRetry}>
          Try again
        </button>
      </div>
    );
  }

  if (!summary) return null;

  return (
    <section aria-label="Billing summary">
      <h2>Account {summary.accountId}</h2>
      <p>Balance: ${(summary.balanceCents / 100).toFixed(2)}</p>
    </section>
  );
}
```

### Resetting Error Boundaries (`app/BillingErrorBoundary.tsx`)
```tsx
import { QueryErrorResetBoundary } from '@tanstack/react-query';
import type { ReactNode } from 'react';
import { ErrorBoundary } from 'react-error-boundary';

export function BillingErrorBoundary({ children }: { children: ReactNode }) {
  return (
    <QueryErrorResetBoundary>
      {({ reset }) => (
        <ErrorBoundary
          onReset={reset}
          fallbackRender={({ error, resetErrorBoundary }) => (
            <div role="alert">
              <p>Unexpected error: {error instanceof Error ? error.message : 'Unknown'}</p>
              <button type="button" onClick={resetErrorBoundary}>
                Reload section
              </button>
            </div>
          )}
        >
          {children}
        </ErrorBoundary>
      )}
    </QueryErrorResetBoundary>
  );
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Retrying 401/403/404 errors 3 times | Default `retry: 3` treats all thrown errors identically, delaying error UI by ~7 seconds. | Use `isRetryableHttpError(error)` in `defaultOptions.queries.retry`. |
| Firing toast notifications inside `useEffect` on `query.error` | Fires N duplicate toasts if N components subscribe to the same `queryKey`. | Use `QueryCache({ onError })` once at the `QueryClient` root. |
| Using `ErrorBoundary` without `QueryErrorResetBoundary` | Clicking "Try Again" re-renders the boundary, which immediately re-throws the cached error. | Wrap `ErrorBoundary` in `QueryErrorResetBoundary` and pass `onReset={reset}`. |
| Returning `null` instead of throwing in `queryFn` on HTTP errors | `fetch()` does not reject on 404/500; returning `null` caches a fake success. | Check `if (!res.ok) throw new ApiError(...)` inside the `ApiClient` adapter. |
| Calling `useQueryErrorResetBoundary` inside `ui/` | Couples `ui/` to `@tanstack/react-query`. | Keep `QueryErrorResetBoundary` in `app/` or `model/` boundary wrappers. |
| Using `useErrorBoundary: true` (v4 API) | Removed in TanStack Query v5. | Use `throwOnError: true` (or a predicate function). |

---

## 5. React Internals: Beneath the Abstraction

1. **`Retryer` lifecycle**: When `queryFn` rejects, `Retryer` checks `retry(failureCount, error)`. If `true`, it schedules a `setTimeout` for `retryDelay(failureCount, error)` and updates `query.state.failureCount` + `failureReason`.
2. **Render-time throwing**: When `throwOnError` evaluates to `true` and `status === 'error'`, `useBaseQuery` throws `result.error` synchronously during React's render phase so React's `ErrorBoundary` unwinds the Fiber tree.
3. **`QueryErrorResetBoundary`**: Provides a context value holding `reset()` which calls `queryErrorResetBoundary.clearReset()` / resets `isError` state on `Query` instances so the next render triggers a fresh fetch.

---

## 6. Performance, Bundling & React Compiler

- **Fail-fast 4xx**: Skipping retries on 4xx errors saves 3 wasted HTTP round-trips and ~7 seconds of timer overhead per failed resource.
- **Test speed**: Always set `defaultOptions: { queries: { retry: false } }` in Vitest `QueryClient` helpers; otherwise failing tests wait 7+ seconds and time out.

---

## 7. Accessibility (a11y) & Usability

- **`role="alert"` for terminal errors**: Announce unrecoverable or actionable errors immediately via `role="alert"`, and provide a keyboard-focusable `<button type="button" onClick={onRetry}>Try again</button>`.
- **`role="status"` during retries**: While `isRetrying` is true, inform the user politely (`role="status"`) rather than flashing an error alert prematurely.

---

## 8. Testing & Verification Patterns

### 1. `domain/` Error Predicate Test
```ts
import { describe, expect, it } from 'vitest';
import { ApiError, isRetryableHttpError } from './errors';

describe('isRetryableHttpError', () => {
  it('skips 404 and 401 but retries 503 and 429', () => {
    expect(isRetryableHttpError(new ApiError(404, 'NOT_FOUND', 'Missing'))).toBe(false);
    expect(isRetryableHttpError(new ApiError(401, 'UNAUTH', 'Denied'))).toBe(false);
    expect(isRetryableHttpError(new ApiError(503, 'DOWN', 'Unavailable'))).toBe(true);
    expect(isRetryableHttpError(new ApiError(429, 'RATE', 'Slow down'))).toBe(true);
  });
});
```

### 2. `model/` Retry & Recovery Test
```tsx
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { act, renderHook, waitFor } from '@testing-library/react';
import type { ReactNode } from 'react';
import { describe, expect, it, vi } from 'vitest';
import { ApiError } from '../domain/errors';
import { useBillingViewModel } from './useBillingViewModel';

describe('useBillingViewModel', () => {
  it('exposes formatted error and recovers on onRetry', async () => {
    const qc = new QueryClient({ defaultOptions: { queries: { retry: false } } });
    const getSummary = vi
      .fn()
      .mockRejectedValueOnce(new ApiError(404, 'NOT_FOUND', 'Missing'))
      .mockResolvedValueOnce({ accountId: 'acc-1', balanceCents: 1200 });

    const wrapper = ({ children }: { children: ReactNode }) => (
      <QueryClientProvider client={qc}>{children}</QueryClientProvider>
    );
    const { result } = renderHook(() => useBillingViewModel({ getSummary }, 'acc-1'), { wrapper });

    await waitFor(() => expect(result.current.errorMessage).toContain('not found'));

    await act(async () => {
      result.current.onRetry();
    });

    await waitFor(() => expect(result.current.summary?.balanceCents).toBe(1200));
    expect(result.current.errorMessage).toBeNull();
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React / Query Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **Query v4** | `useErrorBoundary` option; `onError` callback on individual `useQuery` calls. | Both removed in v5. |
| **Query v5.0** | `throwOnError` replaces `useErrorBoundary`; `onError` removed from `useQuery` in favor of `QueryCache({ onError })`. | Move side-effect toasts to `QueryCache.onError` and rename `useErrorBoundary` to `throwOnError`. |
| **React 19.3 + Query v5.108** | Seamless integration with React 19 `ErrorBoundary` and `QueryErrorResetBoundary`. | Keep domain error mapping in `domain/` and boundary wrappers in `app/`. |

---

## 10. Security & Hardening

- **Sanitize server error messages**: Never render raw stack traces or SQL/internal server messages in `ui/`. Map `ApiError` codes to safe user-facing messages in `domain/errors.ts`.
- **401 handling**: Trigger session refresh or redirect in `ApiClient` / `QueryCache.onError` rather than scattering auth redirects inside `ui/` components.

---

## 11. Real-World Case Study

**Scenario**: A checkout page showed a blank screen for 7 seconds before displaying "Coupon not found" (HTTP 404).
- **Before**: Default `retry: 3` retried the 404 three times with exponential backoff (1s + 2s + 4s), and `useEffect` fired 2 duplicate error toasts.
- **After**: `domain/errors.ts` introduced `ApiError` + `isRetryableHttpError`, failing 4xx immediately (< 50 ms), while `QueryCache({ onError })` deduplicated background sync alerts.

---

## 12. Interview Q&A

<details>
<summary>1. Why did TanStack Query v5 remove `onError` from `useQuery`?</summary>

In v4, `useQuery({ onError })` ran once per component observer—if 4 components used the same query, `onError` fired 4 times. Moving it to `QueryCache({ onError })` guarantees it runs once per failed query fetch.
</details>

<details>
<summary>2. Why does `fetch()` often fool developers into thinking TanStack Query retries aren't working?</summary>

The browser `fetch()` API only rejects on network failures, not HTTP 4xx/5xx status codes. Your `ApiClient` adapter must explicitly check `if (!res.ok) throw new ApiError(...)`.
</details>

<details>
<summary>3. What is `QueryErrorResetBoundary` and why is it needed?</summary>

When a query throws to an `ErrorBoundary`, its error remains cached. `QueryErrorResetBoundary` provides a `reset` callback for `ErrorBoundary.onReset` that clears the query error state so clicking "Retry" actually re-fetches.
</details>

<details>
<summary>4. How do you send 5xx errors to an `ErrorBoundary` while handling 404s inline?</summary>

Use `throwOnError: (error) => error instanceof ApiError && error.status >= 500`. 404s stay in `query.error` for inline rendering; 5xx errors throw to the boundary.
</details>

<details>
<summary>5. Why does `useMutation` default to `retry: 0` while `useQuery` defaults to `retry: 3`?</summary>

Queries are read-only and idempotent, so retrying is safe. Mutations often modify server state (`POST /charge`), so automatic retries without idempotency keys could cause duplicate side effects.
</details>

<details>
<summary>6. How do you prevent Vitest tests from timing out on expected query errors?</summary>

Create test `QueryClient` instances with `defaultOptions: { queries: { retry: false } }` so failed queries settle immediately.
</details>

<details>
<summary>7. What is `failureCount` vs `errorUpdateCount` in TanStack Query?</summary>

`failureCount` tracks consecutive failures for the *current* fetch cycle (resetting to 0 on success). `errorUpdateCount` tracks total errors over the lifetime of the query.
</details>

<details>
<summary>8. Where should `toUserErrorMessage` live in a layered React app?</summary>

In `domain/` (pure TypeScript) so both `model/` view-models and unit tests can map `ApiError` codes to safe user-facing messages without React or DOM dependencies.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Skip Retries on 404</summary>

Write a `retry` function that retries up to 2 times, but never retries HTTP 404.

```ts
const retry = (failureCount: number, error: unknown) => {
  if (error instanceof Error && error.message.includes('404')) return false;
  return failureCount < 2;
};
```
</details>

<details>
<summary>Exercise 2 (Easy): Inline Error Banner in Pure `ui/`</summary>

Build a pure `ErrorBanner` component accepting `message: string | null` and `onRetry: () => void`.

```tsx
export function ErrorBanner({ message, onRetry }: { message: string | null; onRetry: () => void }) {
  if (!message) return null;
  return (
    <div role="alert">
      <span>{message}</span>
      <button type="button" onClick={onRetry}>Retry</button>
    </div>
  );
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Selective `throwOnError` for 5xx Only</summary>

Configure `useQuery` so 5xx errors bubble to an `ErrorBoundary` while 4xx errors remain inline.

```ts
import { useQuery } from '@tanstack/react-query';
import { ApiError } from '../domain/errors';

export function useSafeQuery(key: readonly unknown[], fn: () => Promise<unknown>) {
  return useQuery({
    queryKey: key,
    queryFn: fn,
    throwOnError: (err) => err instanceof ApiError && err.status >= 500,
  });
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Exponential Backoff with Jitter</summary>

Implement a `retryDelay` function that adds ±20% jitter to avoid thundering-herd retries.

```ts
export function retryDelayWithJitter(attemptIndex: number): number {
  const base = Math.min(1000 * 2 ** attemptIndex, 30_000);
  const jitter = base * 0.2 * (Math.random() * 2 - 1);
  return Math.round(base + jitter);
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Deduplicated Global Error Telemetry in `QueryCache`</summary>

Log failed queries to an `AnalyticsPort` only when all retries are exhausted.

```ts
import { QueryCache, QueryClient } from '@tanstack/react-query';

export function createClientWithTelemetry(logError: (key: string, msg: string) => void) {
  return new QueryClient({
    queryCache: new QueryCache({
      onError: (error, query) => {
        logError(JSON.stringify(query.queryKey), error.message);
      },
    }),
  });
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Test `QueryErrorResetBoundary` Recovery</summary>

Verify with RTL + Vitest that clicking "Reset" after a thrown query error triggers a second fetch and recovers.

```tsx
import { QueryClient, QueryClientProvider, QueryErrorResetBoundary, useSuspenseQuery } from '@tanstack/react-query';
import { fireEvent, render, screen } from '@testing-library/react';
import { ErrorBoundary } from 'react-error-boundary';
import { expect, it, vi } from 'vitest';

it('recovers from thrown error on boundary reset', async () => {
  const qc = new QueryClient({ defaultOptions: { queries: { retry: false } } });
  const fn = vi.fn().mockRejectedValueOnce(new Error('Boom')).mockResolvedValueOnce('Recovered');

  function Child() {
    const { data } = useSuspenseQuery({ queryKey: ['test'], queryFn: fn });
    return <p>{data}</p>;
  }

  render(
    <QueryClientProvider client={qc}>
      <QueryErrorResetBoundary>
        {({ reset }) => (
          <ErrorBoundary onReset={reset} fallbackRender={({ resetErrorBoundary }) => (
            <button type="button" onClick={resetErrorBoundary}>Reset</button>
          )}>
            <Child />
          </ErrorBoundary>
        )}
      </QueryErrorResetBoundary>
    </QueryClientProvider>,
  );

  fireEvent.click(await screen.findByText('Reset'));
  expect(await screen.findByText('Recovered')).toBeInTheDocument();
});
```
</details>

---

**Navigation:** [← Previous: Prefetching and Route Loaders](./16-prefetching-and-route-loaders.md) | [Module Index](./README.md) | [Next: Cancellation and AbortSignal →](./18-cancellation-and-abortsignal.md)
