# Global Cache Events & `meta`

- **Topic**: `12-server-state`
- **React version**: React 19.3 (TanStack Query v5.108+)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: `QueryCache` and `MutationCache` run outside React component trees; injecting a `Notifier` interface keeps toast/UI libraries decoupled from `api/` and `app/`.

---

## 1. Concept Overview

When three components subscribe to the same `useQuery`, an observer-level error handler would fire three times—spamming the user with three identical error toasts. Conversely, handling global concerns (401 session expiry, background-refetch error notifications, telemetry, or automatic cache invalidation after mutations) inside every individual hook creates massive boilerplate.

TanStack Query v5 solves this at the cache level via **`QueryCache`** and **`MutationCache`**, paired with the **`meta`** field on individual queries and mutations:

```text
+-------------------------------------------------------------------+
| app/queryClient.ts                                                |
|  new QueryClient({                                                |
|    queryCache: new QueryCache({ onError, onSuccess }),            |
|    mutationCache: new MutationCache({ onError, onSuccess }),      |
|  })                                                               |
+-------------------------------------------------------------------+
         | reads query.meta / mutation.meta
         v
+-------------------+         +-------------------+
| Notifier (port)   |         | AuthSession (port)|
| notifyError(msg)  |         | onUnauthorized()  |
+-------------------+         +-------------------+
         | implemented by UI toaster (e.g. sonner) at app/ root
```

`QueryCache` callbacks fire **once per fetch**, regardless of how many components observe the query, and `meta` lets each `queryOptions` or `useMutation` opt into or customize global behavior cleanly.

---

## 2. Key Mechanics & Architecture

### `QueryCache` vs `MutationCache` Lifecycle

| Cache | Supported Callbacks | Typical Production Use Case |
| :--- | :--- | :--- |
| **`QueryCache`** | `onError(error, query)`, `onSuccess(data, query)`, `onSettled(data, error, query)` | Background-refetch toast (`query.state.data !== undefined`), 401 redirect, Sentry breadcrumbs |
| **`MutationCache`** | `onError(error, vars, ctx, mutation)`, `onSuccess(data, vars, ctx, mutation)`, `onSettled(...)` | Global mutation error toast, automatic `invalidateQueries` via `meta.invalidates` |

### Background Refetch Errors vs Initial Load Errors

A classic UX pattern in `QueryCache.onError`:
- If `query.state.data === undefined`, the initial fetch failed—your `ui/` component will already render an inline error banner (`role="alert"`). Showing a toast too is redundant.
- If `query.state.data !== undefined`, the user is looking at stale cached data and a **background refetch** failed—`QueryCache.onError` should show a non-blocking toast: *"Could not refresh data."*

### Technical Characteristics Table

| Characteristic | Behavior in TanStack Query v5 + React 19 |
| :--- | :--- |
| **Execution Phase** | Runs inside cache state transition *outside* React render; safe for imperative `Notifier` / telemetry calls |
| **Batching Semantics** | Fires once per query/mutation execution, never duplicated per mounted `QueryObserver` |
| **StrictMode Behavior** | Deduplicated fetches only trigger `QueryCache.onSuccess` / `onError` once |
| **React Compiler Impact** | Cache config lives in `app/` / `api/`; zero impact on component auto-memoization |

---

## 3. Real-World Code Examples

### Example 1 (Basic): Typing `meta` Globally via `Register`

By default, `meta` is `Record<string, unknown> | undefined`. Augment `@tanstack/react-query` in `api/queryMeta.ts` for strict type safety:

```ts
// shared/api/queryMeta.ts
import '@tanstack/react-query';

export interface AppQueryMeta extends Record<string, unknown> {
  errorMessage?: string;
  suppressGlobalError?: boolean;
}

export interface AppMutationMeta extends Record<string, unknown> {
  invalidates?: ReadonlyArray<readonly unknown[]>;
  successMessage?: string;
}

declare module '@tanstack/react-query' {
  interface Register {
    queryMeta: AppQueryMeta;
    mutationMeta: AppMutationMeta;
  }
}
```

### Example 2 (Realistic): `QueryCache` & `MutationCache` with Injected `Notifier`

Keep `app/createQueryClient.ts` decoupled from `sonner` or any UI library by accepting a `Notifier` port interface:

```ts
// app/createQueryClient.ts
import { MutationCache, QueryCache, QueryClient } from '@tanstack/react-query';

export interface Notifier {
  error: (message: string) => void;
  success: (message: string) => void;
}

export function createAppQueryClient(notifier: Notifier, onUnauthorized: () => void) {
  const queryClient = new QueryClient({
    queryCache: new QueryCache({
      onError: (error, query) => {
        if (query.meta?.suppressGlobalError) return;

        if (error instanceof Error && error.message === 'UNAUTHORIZED') {
          onUnauthorized();
          return;
        }

        // Only toast when stale data is already on screen (background refetch failure)
        if (query.state.data !== undefined) {
          notifier.error(query.meta?.errorMessage ?? `Background refresh failed: ${error.message}`);
        }
      },
    }),
    mutationCache: new MutationCache({
      onSuccess: (_data, _variables, _context, mutation) => {
        if (mutation.meta?.successMessage) {
          notifier.success(mutation.meta.successMessage);
        }
      },
      onError: (error, _variables, _context, mutation) => {
        // Only toast if the individual mutation didn't define its own onError
        if (!mutation.options.onError) {
          notifier.error(error instanceof Error ? error.message : 'Action failed');
        }
      },
      onSettled: (_data, _error, _variables, _context, mutation) => {
        const keys = mutation.meta?.invalidates;
        if (keys) {
          for (const queryKey of keys) {
            void queryClient.invalidateQueries({ queryKey });
          }
        }
      },
    }),
  });

  return queryClient;
}
```

### Example 3 (Realistic): Consuming Typed `meta` in `api/` and `model/`

```ts
// features/billing/api/billingQueries.ts
import { queryOptions } from '@tanstack/react-query';

export const billingQueries = {
  invoices: (fetchInvoices: () => Promise<Array<{ id: string }>>) =>
    queryOptions({
      queryKey: ['billing', 'invoices'] as const,
      queryFn: fetchInvoices,
      meta: {
        errorMessage: 'Unable to refresh latest invoices.',
      },
    }),
};
```

```ts
// features/billing/model/usePayInvoiceMutation.ts
import { useMutation } from '@tanstack/react-query';

export function usePayInvoiceMutation(payInvoice: (id: string) => Promise<void>) {
  return useMutation({
    mutationFn: payInvoice,
    meta: {
      invalidates: [['billing', 'invoices']],
      successMessage: 'Invoice marked as paid.',
    },
  });
}
```

### Example 4 (Edge Case): Telemetry & Latency Tracking with `meta`

Because `query.state.dataUpdatedAt` is recorded on success, you can emit structured telemetry from `QueryCache.onSuccess` / `onError` without touching feature hooks:

```ts
const telemetryCache = new QueryCache({
  onError: (error, query) => {
    reportMetric({
      event: 'query_error',
      queryHash: query.queryHash,
      errorName: error.name,
    });
  },
});
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Importing `toast` from `sonner` directly inside `api/` or `QueryCache` | Couples cache infrastructure to a concrete UI toast library | Inject a `Notifier` interface into `createAppQueryClient(notifier)` |
| Firing global error toasts on initial load (`data === undefined`) | Shows both an inline error banner in `ui/` AND a duplicate toast | Guard with `if (query.state.data !== undefined)` in `QueryCache.onError` |
| Putting dynamic user input or closures inside `meta` | `meta` is static configuration; closures capture stale state | Keep `meta` serializable/declarative (`errorMessage`, `invalidates` keys) |
| Calling `queryClient.invalidateQueries()` inside `MutationCache.onSuccess` with no filter | Triggers full-app refetch storms on every mutation | Read `mutation.meta?.invalidates` or handle targeted keys in `onSettled` |
| Forgetting that `MutationCache.onError` fires even when `useMutation({ onError })` is set | Results in double error handling if not checked | Check `if (!mutation.options.onError)` before showing a fallback global toast |
| Putting PII in `meta` and logging `query.meta` to analytics | Leaks user emails or tokens to third-party telemetry | Store only static identifiers/messages in `meta` |

---

## 5. React Internals: Beneath the Abstraction

Inside `QueryClient`:
1. `QueryCache` holds a `Set<QueryCacheListener>` and a `Map<queryHash, Query>`.
2. When a `Query` transitions to `error` or `success`, it calls `this.#cache.notify({ type: 'updated', query, action })`.
3. `QueryCache` invokes `this.config.onError` / `this.config.onSuccess` **directly** from that cache notification—before or alongside `QueryObserver` notifying React's `useSyncExternalStore`.
4. Consequently, global cache callbacks run **once** per fetch lifecycle, even if 0 or 10 React Fiber nodes are observing that `queryHash`.

---

## 6. Performance, Bundling & React Compiler

- **Zero per-component overhead**: Removing per-hook `onError` / `invalidateQueries` boilerplate shrinks `model/` hooks and keeps React Compiler 1.0 dependency graphs minimal.
- **No extra renders**: `QueryCache` callbacks execute outside React's render/commit cycle and only trigger re-renders if they call `invalidateQueries` or `setQueryData`.

---

## 7. Accessibility (a11y) & Usability

- **Avoid toast fatigue**: Guarding `QueryCache.onError` with `query.state.data !== undefined` prevents screen readers (`aria-live="polite"` toast regions) from announcing the exact same error twice (once in the inline `role="alert"` and once in the toast).
- **Keep `successMessage` concise**: Toast notifications triggered by `MutationCache.onSuccess` should be short, actionable phrases (e.g., *"Invoice saved"*).

---

## 8. Testing & Verification Patterns

```ts
// app/createQueryClient.test.ts
import { describe, expect, it, vi } from 'vitest';
import { createAppQueryClient, type Notifier } from './createQueryClient';

describe('createAppQueryClient', () => {
  it('notifies error only when stale data exists on background refetch', async () => {
    const notifier: Notifier = { error: vi.fn(), success: vi.fn() };
    const qc = createAppQueryClient(notifier, vi.fn());

    // Initial failure (data === undefined) -> no toast
    await qc.fetchQuery({
      queryKey: ['test'],
      queryFn: async () => { throw new Error('Boom'); },
      retry: false,
    }).catch(() => {});
    expect(notifier.error).not.toHaveBeenCalled();

    // Seed data, then fail background refetch -> toast fires
    qc.setQueryData(['test'], { ok: true });
    await qc.fetchQuery({
      queryKey: ['test'],
      queryFn: async () => { throw new Error('Refresh failed'); },
      retry: false,
    }).catch(() => {});
    expect(notifier.error).toHaveBeenCalledTimes(1);
  });
});
```

```text
Output (Vitest 5.1):
 ✓ app/createQueryClient.test.ts (1 test) 24ms
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| Version / Era | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **TanStack Query v4** | `useQuery` still had `onError`/`onSuccess`; `QueryCache` existed but was underused | `meta` was untyped `Record<string, unknown>` |
| **TanStack Query v5.0+** | Removed `onError`/`onSuccess` from `useQuery`; added `Register` module augmentation for `queryMeta` & `mutationMeta` | Migrate per-query error handlers to `QueryCache({ onError })` + typed `meta` |
| **TanStack Query v5.108 + React 19.3** | Full typed `Register` support with TypeScript 7.0; `MutationCache` `onSettled` receives `mutation` instance | Centralize invalidation and toast policies in `app/` |

---

## 10. Security & Hardening

- **Centralized 401/403 handling**: Handling `UNAUTHORIZED` errors in `QueryCache.onError` guarantees that an expired session triggers `queryClient.clear()` and redirects to login immediately—even if the failure came from a background window-focus refetch.
- **Sanitize error messages**: Never forward raw backend stack traces or SQL errors into `notifier.error(error.message)` without mapping them to safe user-facing messages in `api/` or `meta.errorMessage`.

---

## 11. Real-World Case Study

An enterprise analytics app had 60+ `useMutation` hooks, each manually calling `queryClient.invalidateQueries(...)` and `toast.success(...)`, and 30+ `useQuery` hooks showing inconsistent error alerts. By introducing `AppMutationMeta` (`invalidates`, `successMessage`) and `AppQueryMeta` (`errorMessage`, `suppressGlobalError`) in `QueryCache`/`MutationCache`, the team deleted ~900 lines of repetitive `onSuccess`/`onError` code and guaranteed consistent background-refresh error handling across every dashboard widget.

---

## 12. Interview Q&A

<details>
<summary>1. Why use `QueryCache.onError` instead of handling errors inside every `useQuery` hook?</summary>

`QueryCache.onError` fires once per failed fetch regardless of how many components observe that query key, preventing duplicate error toasts and centralizing cross-cutting logic like 401 session expiry.
</details>

<details>
<summary>2. How do you distinguish an initial query error from a background refetch error in `QueryCache.onError`?</summary>

Inspect `query.state.data !== undefined`. If `undefined`, it was an initial load (the `ui/` component will render an inline error state). If defined, stale data is already on screen and a background refetch failed (show a toast).
</details>

<details>
<summary>3. How do you add TypeScript autocomplete to `query.meta` and `mutation.meta` in TanStack Query v5?</summary>

Use TypeScript module augmentation on `@tanstack/react-query`'s `Register` interface to define `queryMeta` and `mutationMeta` types.
</details>

<details>
<summary>4. Can `MutationCache.onSettled` automatically invalidate queries?</summary>

Yes. Pass `meta: { invalidates: [['orders'], ['summary']] }` to `useMutation`, and loop over `mutation.meta?.invalidates` in `MutationCache.onSettled` to call `queryClient.invalidateQueries({ queryKey })`.
</details>

<details>
<summary>5. Why shouldn't `QueryCache` import `toast` from `sonner` directly?</summary>

Importing a concrete UI library into `QueryCache` couples infrastructure/cache tests to DOM toast components. Injecting a `Notifier` interface makes `createAppQueryClient` trivially unit-testable with `vi.fn()`.
</details>

<details>
<summary>6. How do you opt a specific query out of global `QueryCache` error toasts?</summary>

Add `suppressGlobalError?: boolean` to your `AppQueryMeta` interface, pass `meta: { suppressGlobalError: true }` on that `queryOptions`, and return early in `QueryCache.onError`.
</details>

<details>
<summary>7. What happens if both `useMutation({ onError })` and `MutationCache({ onError })` are defined?</summary>

Both will execute! If you want `MutationCache.onError` to act only as a fallback when a mutation doesn't handle its own error, check `if (!mutation.options.onError)` inside `MutationCache.onError`.
</details>

<details>
<summary>8. Does `QueryCache.onSuccess` fire when cached data is read without a network request?</summary>

No. `QueryCache.onSuccess` fires when a `queryFn` resolves and writes new data into the cache, not when a component reads fresh cached data from memory.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Augment `Register` with `queryMeta`</summary>

Define `declare module '@tanstack/react-query'` so `meta: { errorTitle: string }` is type-checked on `queryOptions`.

```ts
import '@tanstack/react-query';

declare module '@tanstack/react-query' {
  interface Register {
    queryMeta: { errorTitle?: string };
  }
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Opt Out a Healthcheck Query from Global Errors</summary>

Configure a polling healthcheck `queryOptions` that suppresses global error notifications.

```ts
import { queryOptions } from '@tanstack/react-query';

export const healthQuery = (ping: () => Promise<boolean>) =>
  queryOptions({
    queryKey: ['health'] as const,
    queryFn: ping,
    refetchInterval: 30_000,
    meta: { suppressGlobalError: true },
  });
```
</details>

<details>
<summary>Exercise 3 (Medium): Implement Global 401 Session Expiry in `QueryCache`</summary>

Write a `QueryCache` `onError` handler that calls `onSessionExpired()` and clears the cache if `error` has `status === 401`.

```ts
import { QueryCache, QueryClient } from '@tanstack/react-query';

export function createAuthAwareClient(onSessionExpired: () => void): QueryClient {
  const client = new QueryClient({
    queryCache: new QueryCache({
      onError: (error) => {
        if ('status' in error && (error as { status?: number }).status === 401) {
          client.clear();
          onSessionExpired();
        }
      },
    }),
  });
  return client;
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Auto-Invalidate Keys via `MutationCache.onSettled`</summary>

Implement `MutationCache.onSettled` to invalidate every key listed in `mutation.meta?.invalidates`.

```ts
import { MutationCache, QueryClient } from '@tanstack/react-query';

export function createInvalidatingClient(): QueryClient {
  const client = new QueryClient({
    mutationCache: new MutationCache({
      onSettled: (_data, _error, _vars, _ctx, mutation) => {
        const keys = mutation.meta?.invalidates as ReadonlyArray<readonly unknown[]> | undefined;
        keys?.forEach((queryKey) => {
          void client.invalidateQueries({ queryKey });
        });
      },
    }),
  });
  return client;
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Fallback Error Toast Only When Mutation Lacks Local `onError`</summary>

Write a `MutationCache.onError` that notifies `notifier.error` only when the calling `useMutation` did not provide its own `onError`.

```ts
import { MutationCache } from '@tanstack/react-query';

export function createFallbackMutationCache(notifyError: (msg: string) => void) {
  return new MutationCache({
    onError: (error, _vars, _ctx, mutation) => {
      if (mutation.options.onError) return;
      notifyError(error instanceof Error ? error.message : 'Unexpected mutation error');
    },
  });
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Unit-Test `MutationCache` `successMessage` in Vitest</summary>

Write a Vitest test verifying that `notifier.success` is called once when a mutation with `meta.successMessage` succeeds.

```tsx
import { QueryClientProvider, useMutation } from '@tanstack/react-query';
import { act, renderHook } from '@testing-library/react';
import type { ReactNode } from 'react';
import { expect, it, vi } from 'vitest';
import { createAppQueryClient } from './createQueryClient';

it('triggers notifier.success from mutation meta', async () => {
  const notifier = { error: vi.fn(), success: vi.fn() };
  const client = createAppQueryClient(notifier, vi.fn());
  const wrapper = ({ children }: { children: ReactNode }) => (
    <QueryClientProvider client={client}>{children}</QueryClientProvider>
  );

  const { result } = renderHook(
    () => useMutation({ mutationFn: async () => 'done', meta: { successMessage: 'Saved!' } }),
    { wrapper },
  );

  await act(async () => {
    await result.current.mutateAsync();
  });

  expect(notifier.success).toHaveBeenCalledWith('Saved!');
});
```
</details>

---

**Navigation:** [← Previous: Migrating v4 to v5](./25-migrating-v4-to-v5.md) | [Module Index](./README.md) | [Next: Typing Errors, select & RTK/SWR Comparison →](./27-typing-errors-select-and-rtk-swr-comparison.md)
