# DevTools & Debugging in TanStack Query

- **Topic**: `12-server-state`
- **React version**: React 19.3 (TanStack Query v5.108+)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: `@tanstack/react-query-devtools` is tree-shaken out of production bundles by default (`NODE_ENV === 'production'`); use `React.lazy` with `@tanstack/react-query-devtools/production` when shipping an opt-in production inspector.

---

## 1. Concept Overview

Caching bugs are notoriously hard to diagnose from network tabs alone. A request might not appear in the browser Network panel because TanStack Query served fresh data from memory, deduplicated three simultaneous mounts into one flight, or paused a mutation because `navigator.onLine` was `false`.

**TanStack Query Devtools** exposes the live in-memory `QueryCache` and `MutationCache` as an interactive state inspector. Instead of guessing whether `staleTime`, `gcTime`, or a query key mismatch caused a refetch, you inspect:

- **Query state**: `fresh`, `fetching`, `paused`, `stale`, `inactive`
- **Observer count**: how many mounted components currently subscribe to a query key
- **Cache timeline & payloads**: exact `data`, `error`, `dataUpdatedAt`, `meta`, and structural sharing diffs
- **Manual state overrides**: Refetch, Invalidate, Reset, Remove, Trigger Loading, and Trigger Error

```text
+-------------------------------------------------------------------+
| app/ (Composition Root)                                           |
|  <QueryClientProvider client={queryClient}>                       |
|    <AppShell />                                                   |
|    <ReactQueryDevtools initialIsOpen={false} />  <-- Dev-only     |
|  </QueryClientProvider>                                           |
+-------------------------------------------------------------------+
        | observes QueryCache + MutationCache
        v
+------------------+     +------------------+     +-----------------+
| api/             | --> | model/           | --> | ui/             |
| queryOptions &   |     | use*ViewModel    |     | Pure JSX        |
| queryKey factory |     | (no Devtools)    |     | (props only)    |
+------------------+     +------------------+     +-----------------+
```

In our layered architecture, Devtools belongs strictly in the `app/` composition root alongside `QueryClientProvider`. Neither `ui/` nor `model/` nor `domain/` ever imports Devtools.

---

## 2. Key Mechanics & Architecture

### How Devtools Subscribes Without Polluting Components

`ReactQueryDevtools` reads the `QueryClient` from React Context (`useQueryClient()`), subscribes to `queryCache.subscribe(...)` and `mutationCache.subscribe(...)`, and renders its floating panel in a shadow-like isolated container. Because it is mounted as a sibling of `<AppShell />` (never inside feature `ui/`), opening or interacting with Devtools does **not** trigger re-renders in your feature components unless you click an action like **Invalidate** or **Trigger Error**.

### Query Status Badges & Counts

| Badge Color | Status | Meaning | Common Debugging Clue |
| :--- | :--- | :--- | :--- |
| **Green** | `fresh` | `Date.now() - dataUpdatedAt < staleTime` | Query will NOT refetch on mount or window focus |
| **Blue** | `fetching` | `fetchStatus === 'fetching'` | Active in-flight request (initial or background) |
| **Purple** | `paused` | `fetchStatus === 'paused'` | Offline (`networkMode: 'online'`) waiting for reconnect |
| **Yellow** | `stale` | `staleTime` elapsed (`0` by default) | Next mount, focus, or invalidation triggers refetch |
| **Gray** | `inactive` | `observers === 0` | Countdown to `gcTime` (default 5 min) garbage collection |

### Technical Characteristics Table

| Characteristic | Behavior in TanStack Query v5 + React 19 |
| :--- | :--- |
| **Execution Phase** | Subscribes after commit via `QueryCache.subscribe`; zero impact on render phase of feature trees |
| **Batching Semantics** | Cache notifications use `notifyManager.batch(...)`; Devtools panel updates coalesce with React 19 automatic batching |
| **StrictMode Behavior** | Double-mount in dev creates and cleans up observers; Devtools briefly shows observer count `1 -> 0 -> 1` without duplicating requests |
| **React Compiler Impact** | Devtools is pre-compiled library code; your `model/` hooks and `ui/` components remain independently memoizable by React Compiler 1.0 |

---

## 3. Real-World Code Examples

### Example 1 (Basic): Mounting Devtools at the Composition Root

```tsx
// app/Providers.tsx
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { ReactQueryDevtools } from '@tanstack/react-query-devtools';
import type { ReactNode } from 'react';

const queryClient = new QueryClient({
  defaultOptions: {
    queries: { staleTime: 30_000, gcTime: 5 * 60_000 },
  },
});

export function Providers({ children }: { children: ReactNode }) {
  return (
    <QueryClientProvider client={queryClient}>
      {children}
      <ReactQueryDevtools initialIsOpen={false} buttonPosition="bottom-right" />
    </QueryClientProvider>
  );
}
```

### Example 2 (Realistic): Opt-In Production Devtools via `React.lazy`

In production, `@tanstack/react-query-devtools` renders `null` and is stripped by Vite/Rolldown dead-code elimination. When support engineers need to inspect a live production cache, lazy-load the `/production` entry behind a local toggle:

```tsx
// app/ProductionDevtools.tsx
import { lazy, Suspense, useEffect, useState } from 'react';

const ReactQueryDevtoolsProduction = lazy(() =>
  import('@tanstack/react-query-devtools/production').then((mod) => ({
    default: mod.ReactQueryDevtools,
  })),
);

export function ProductionDevtools() {
  const [enabled, setEnabled] = useState(false);

  useEffect(() => {
    const win = window as Window & { toggleQueryDevtools?: () => void };
    win.toggleQueryDevtools = () => setEnabled((prev) => !prev);
    return () => {
      delete win.toggleQueryDevtools;
    };
  }, []);

  if (!enabled) return null;

  return (
    <Suspense fallback={null}>
      <ReactQueryDevtoolsProduction />
    </Suspense>
  );
}
```

```text
Output (Vite 8.4 production build):
dist/assets/index-B4k9x.js                  184.20 kB │ gzip: 58.14 kB
dist/assets/ReactQueryDevtools-C91m2.js      42.10 kB │ gzip: 13.80 kB  (only fetched if window.toggleQueryDevtools() is called)
```

### Example 3 (Edge Case): Debugging Key Mismatches with Structured Keys

A frequent bug is invalidating `['orders']` while the query uses `['order', id]` (singular vs plural) or passing unstable object references. Centralizing keys in `api/` makes Devtools inspection deterministic:

```ts
// features/orders/api/orderKeys.ts
export interface OrderFilters {
  status: 'all' | 'open' | 'shipped';
  page: number;
}

export const orderKeys = {
  all: ['orders'] as const,
  lists: () => [...orderKeys.all, 'list'] as const,
  list: (filters: OrderFilters) => [...orderKeys.lists(), filters] as const,
  detail: (id: string) => [...orderKeys.all, 'detail', id] as const,
};
```

In Devtools, filtering by `orders` immediately groups `["orders","list",{"status":"open","page":1}]` and `["orders","detail","ord_42"]` together.

### Example 4 (Failure Mode & Fix): Layered View-Model Debugging Without `ui/` Coupling

**Failure Mode**: Putting `useQuery` inside `ui/OrderCard.tsx` and logging `console.log(data)` on every render—impossible to isolate in unit tests and floods the console.

**Clean Layered Fix**: Keep `api/`, `model/`, and `ui/` strictly separated, and inspect cache transitions using Devtools **Trigger Loading** / **Trigger Error** buttons:

```ts
// features/orders/domain/order.ts (Pure TS — zero React)
export interface Order {
  id: string;
  totalCents: number;
  status: 'open' | 'shipped';
}

export function formatOrderTotal(cents: number): string {
  return `$${(cents / 100).toFixed(2)}`;
}
```

```ts
// features/orders/model/useOrderDetailViewModel.ts
import { useQuery } from '@tanstack/react-query';
import type { OrderApiClient } from '../api/orderApi';
import { orderKeys } from '../api/orderKeys';
import { formatOrderTotal } from '../domain/order';

export function useOrderDetailViewModel(orderId: string, api: OrderApiClient) {
  const query = useQuery({
    queryKey: orderKeys.detail(orderId),
    queryFn: ({ signal }) => api.getOrder(orderId, signal),
  });

  return {
    status: query.status,
    isFetching: query.isFetching,
    formattedTotal: query.data ? formatOrderTotal(query.data.totalCents) : null,
    errorMessage: query.error instanceof Error ? query.error.message : null,
    onRetry: () => void query.refetch(),
  };
}
```

```tsx
// features/orders/ui/OrderDetailView.tsx (Pure UI — zero TanStack Query imports)
export interface OrderDetailViewProps {
  status: 'pending' | 'error' | 'success';
  isFetching: boolean;
  formattedTotal: string | null;
  errorMessage: string | null;
  onRetry: () => void;
}

export function OrderDetailView({
  status,
  isFetching,
  formattedTotal,
  errorMessage,
  onRetry,
}: OrderDetailViewProps) {
  if (status === 'pending') return <div role="status">Loading order...</div>;
  if (status === 'error') {
    return (
      <div role="alert">
        <p>{errorMessage ?? 'Failed to load order'}</p>
        <button type="button" onClick={onRetry}>Retry</button>
      </div>
    );
  }
  return (
    <section>
      <h2>Total: {formattedTotal}</h2>
      {isFetching && <span aria-live="polite">Refreshing...</span>}
    </section>
  );
}
```

Clicking **Trigger Error** in Devtools sets `query.status = 'error'` in the cache, allowing you to verify `<OrderDetailView />`'s error state and `Retry` button without mocking the backend.

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Importing `ReactQueryDevtools` inside `features/*/ui/` | Violates `ui/` layer boundary and risks mounting duplicate Devtools panels | Mount `ReactQueryDevtools` once in `app/Providers.tsx` |
| Static import of `@tanstack/react-query-devtools/production` | Ships ~42 kB of devtools UI to every user on initial load | Wrap `/production` import in `React.lazy` behind a runtime flag |
| Putting auth tokens or raw PII in `queryKey` | Query keys are serialized as plain JSON in Devtools and error logs | Key by opaque IDs (`['user', userId]`), pass tokens via `ApiClient` headers |
| Debugging stale data by disabling `staleTime` globally | Masks missing `invalidateQueries` calls and causes request storms | Keep realistic `staleTime` and use Devtools **Invalidate** to test cache busting |
| Assuming `inactive` queries are deleted immediately | `gcTime` defaults to 5 minutes (`300_000` ms) after last observer unmounts | Inspect `gcTime` timer in Devtools; lower `gcTime` only for sensitive/huge payloads |
| Calling `queryClient.clear()` in `ui/` to "fix" stale state | Nukes unrelated caches and couples `ui/` to `QueryClient` | Fix the targeted `queryKey` invalidation in `model/` or `api/` mutation callbacks |

---

## 5. React Internals: Beneath the Abstraction

Inside TanStack Query v5, each `useQuery` call creates a `QueryObserver` instance bound to the `QueryClient`. The component subscribes to that observer via React's `useSyncExternalStore(subscribe, getSnapshot)`.

1. **Snapshot tracking**: `QueryObserver` tracks which properties (`data`, `error`, `isFetching`) your `model/` hook actually reads during render (`trackResult`).
2. **Devtools subscription**: `ReactQueryDevtools` attaches a listener directly to `QueryCache` and `MutationCache` (bypassing `QueryObserver` tracked-property filtering) so it always sees every state transition, observer count change, and garbage-collection sweep.
3. **Fiber commit**: When you click **Trigger Loading** in Devtools, Devtools dispatches a state update on the internal `Query` instance, which calls `notifyManager.batch` to schedule a `useSyncExternalStore` re-render on only the subscribed Fiber nodes.

---

## 6. Performance, Bundling & React Compiler

- **Zero production cost**: `@tanstack/react-query-devtools` checks `process.env.NODE_ENV !== 'development'` and exports a no-op component in production builds, so Vite 8 / Rolldown drops the entire UI bundle.
- **Observer isolation**: Devtools renders outside your feature subtrees. With React Compiler 1.0 enabled, your `ui/` components only re-render when the props returned by `use*ViewModel` actually change.
- **Large cache warning**: If a query returns a 10 MB array, expanding it in the Devtools JSON tree inspector can momentarily freeze the browser tab. Use `select` in `model/` or pagination in `api/` to keep cached payloads lean.

---

## 7. Accessibility (a11y) & Usability

- **Keyboard shortcut & focus**: The Devtools toggle button is focusable via keyboard (`Tab`), and the panel supports keyboard navigation across query rows and action buttons.
- **Feature a11y verification**: Use Devtools' **Trigger Loading** and **Trigger Error** actions to manually verify that your `ui/` components announce loading states (`role="status"`, `aria-live="polite"`) and errors (`role="alert"`) to screen readers without throttling your network.
- **Z-index collisions**: Position the floating Devtools button (`buttonPosition="bottom-right"`) away from floating action buttons or toast viewports (`sonner`) so keyboard focus rings remain visible.

---

## 8. Testing & Verification Patterns

Devtools itself is a manual inspection tool, so automated tests verify the same cache behaviors through `QueryClient` and layered tests:

```tsx
// features/orders/ui/OrderDetailView.test.tsx (Props-only UI test — ZERO QueryClient)
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { describe, expect, it, vi } from 'vitest';
import { OrderDetailView } from './OrderDetailView';

describe('OrderDetailView', () => {
  it('renders error alert and calls onRetry when clicked', async () => {
    const onRetry = vi.fn();
    render(
      <OrderDetailView
        status="error"
        isFetching={false}
        formattedTotal={null}
        errorMessage="Gateway timeout"
        onRetry={onRetry}
      />,
    );

    expect(screen.getByRole('alert')).toHaveTextContent('Gateway timeout');
    await userEvent.click(screen.getByRole('button', { name: /retry/i }));
    expect(onRetry).toHaveBeenCalledTimes(1);
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| Version / Era | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **TanStack Query v4 + React 17/18** | Devtools lived in `@tanstack/react-query-devtools`; `cacheTime` shown in panel | `position` prop used `'bottom-right'` |
| **TanStack Query v5 + React 18** | `buttonPosition` replaces `position` for toggle button; `gcTime` replaces `cacheTime` | Update `<ReactQueryDevtools buttonPosition="bottom-right" />` |
| **TanStack Query v5.108 + React 19.3** | Full React 19 compatibility, `<Suspense>` + `React.lazy` production devtools, `paused` offline badge | Remove any `forwardRef` wrappers around custom app shells |

---

## 10. Security & Hardening

- **Never expose PII or secrets in `queryKey`**: Anything in `queryKey` appears verbatim in Devtools and crash reports. Use opaque resource IDs instead of emails, SSNs, or JWTs.
- **Gate production devtools**: If you ship `ProductionDevtools`, guard it behind an admin role check or feature flag—not just a global `window` function—on sensitive applications so untrusted browser extensions cannot trivially inspect cached payloads.
- **Disable mutation replay on sensitive actions**: Be cautious when using Devtools' **Reset** or **Refetch** on non-idempotent endpoints during local testing against staging databases.

---

## 11. Real-World Case Study

An e-commerce checkout team noticed duplicate `GET /api/cart` requests whenever users switched tabs. Opening `ReactQueryDevtools` revealed two separate cache entries: `["cart"]` (green, `staleTime: 60_000`) and `["cart", {"currency":"USD"}]` (yellow, `staleTime: 0`). One `model/` hook used the key factory while another component had an inline `useQuery` call. Moving all queries into `features/cart/api/cartQueries.ts` and enforcing ESLint `no-restricted-imports` on `ui/` eliminated the duplicate entry and cut `/api/cart` traffic by 48%.

---

## 12. Interview Q&A

<details>
<summary>1. Does mounting `ReactQueryDevtools` increase the production bundle size?</summary>

No. By default, `@tanstack/react-query-devtools` checks `process.env.NODE_ENV === 'production'` and renders `null`, allowing Vite/Rolldown to tree-shake the inspector code out of production builds. Only `@tanstack/react-query-devtools/production` ships code to production, and it should be loaded via `React.lazy`.
</details>

<details>
<summary>2. What is the difference between a `stale` (yellow) and `inactive` (gray) query in Devtools?</summary>

A `stale` query has at least one mounted observer (`observers > 0`) and its `staleTime` has elapsed. An `inactive` query has `observers === 0` (no mounted component is subscribed to it) and is waiting for its `gcTime` timer to expire before being garbage collected from memory.
</details>

<details>
<summary>3. Why does a query show `paused` (purple) in Devtools?</summary>

With the default `networkMode: 'online'`, TanStack Query pauses fetches when the browser reports no network connection (`navigator.onLine === false`). Once connectivity returns, it automatically resumes and transitions to `fetching` (blue).
</details>

<details>
<summary>4. How can Devtools help test loading and error UI states without modifying backend code?</summary>

Select any query in the Devtools panel and click **Trigger Loading** or **Trigger Error**. Devtools forces the `Query` state in memory so you can inspect skeletons, spinners, and error boundaries immediately.
</details>

<details>
<summary>5. Why do you sometimes see observer count flicker `1 -> 0 -> 1` in development?</summary>

React 19 `<StrictMode>` intentionally mounts, unmounts, and remounts components in development to surface impure effects. TanStack Query unsubscribes and resubscribes the `QueryObserver`, causing the brief `1 -> 0 -> 1` transition in Devtools while reusing the cached/deduplicated promise.
</details>

<details>
<summary>6. What changed in `ReactQueryDevtools` props from v4 to v5?</summary>

In v5, `buttonPosition` controls where the floating toggle button sits (`"top-left" | "top-right" | "bottom-left" | "bottom-right"`), while `position` controls where the drawer panel opens (`"top" | "bottom" | "left" | "right"`).
</details>

<details>
<summary>7. Why should `QueryClient` and `ReactQueryDevtools` live in `app/` rather than `ui/`?</summary>

In layered architecture, `ui/` components must remain pure presentational views with zero dependency on TanStack Query. Mounting `QueryClientProvider` and `ReactQueryDevtools` at the `app/` composition root keeps feature `ui/` portable and testable with plain props.
</details>

<details>
<summary>8. How do you debug a query that never refetches even though `invalidateQueries` was called?</summary>

Open Devtools and compare the exact serialized `queryKey` of the active query against the key passed to `invalidateQueries`. Common culprits are singular vs plural prefixes (`'order'` vs `'orders'`), missing filter properties, or `exact: true` being passed unintentionally.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Configure Devtools with Custom Position and Initial State</summary>

Update `Providers.tsx` so Devtools starts closed and places its toggle button in the top-right corner.

```tsx
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { ReactQueryDevtools } from '@tanstack/react-query-devtools';
import type { ReactNode } from 'react';

const client = new QueryClient();

export function Providers({ children }: { children: ReactNode }) {
  return (
    <QueryClientProvider client={client}>
      {children}
      <ReactQueryDevtools initialIsOpen={false} buttonPosition="top-right" />
    </QueryClientProvider>
  );
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Interpret a Devtools Cache Snapshot</summary>

Given a Devtools row showing `["products", "list", {"page": 2}]` with `observers: 0`, `status: success`, `fetchStatus: idle`, and `gcTime: 300000`, determine:
1. Why is it gray (`inactive`)?
2. Will navigating back to page 2 within 2 minutes make a network request if `staleTime` is `60_000`?

**Answer:**
1. `observers: 0` means no mounted component currently subscribes to page 2.
2. Within `staleTime` (60s), it returns cached data with zero network request. Between 60s and 300s (`gcTime`), it returns cached data immediately and refetches in the background. After 300s, it is garbage collected.
</details>

<details>
<summary>Exercise 3 (Medium): Gate Production Devtools Behind an Admin Flag</summary>

Write a `ProductionDevtools` component that only loads `@tanstack/react-query-devtools/production` when `isAdmin` is `true` and the user presses `Ctrl+Shift+D`.

```tsx
import { lazy, Suspense, useEffect, useState } from 'react';

const DevtoolsProd = lazy(() =>
  import('@tanstack/react-query-devtools/production').then((m) => ({
    default: m.ReactQueryDevtools,
  })),
);

export function ProductionDevtools({ isAdmin }: { isAdmin: boolean }) {
  const [open, setOpen] = useState(false);

  useEffect(() => {
    if (!isAdmin) return;
    const onKeyDown = (e: KeyboardEvent) => {
      if (e.ctrlKey && e.shiftKey && e.key.toLowerCase() === 'd') {
        setOpen((prev) => !prev);
      }
    };
    window.addEventListener('keydown', onKeyDown);
    return () => window.removeEventListener('keydown', onKeyDown);
  }, [isAdmin]);

  if (!isAdmin || !open) return null;
  return (
    <Suspense fallback={null}>
      <DevtoolsProd initialIsOpen />
    </Suspense>
  );
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Sanitize Query Keys to Prevent PII Leakage</summary>

Refactor a leaky key `['user-profile', { email: 'alice@example.com', token: 'jwt_123' }]` into a safe `api/userKeys.ts` factory.

```ts
export const userKeys = {
  all: ['users'] as const,
  profile: (userId: string) => [...userKeys.all, 'profile', userId] as const,
};
```
</details>

<details>
<summary>Exercise 5 (Hard): Programmatic Cache Inspector Hook in `model/`</summary>

Build a `model/useCacheDiagnostics.ts` hook (for an internal admin page) that subscribes to `QueryCache` and counts `stale`, `fetching`, and `inactive` queries without importing Devtools.

```ts
import { useQueryClient } from '@tanstack/react-query';
import { useEffect, useState } from 'react';

export interface CacheStats {
  total: number;
  fetching: number;
  inactive: number;
}

export function useCacheDiagnostics(): CacheStats {
  const queryClient = useQueryClient();
  const [stats, setStats] = useState<CacheStats>({ total: 0, fetching: 0, inactive: 0 });

  useEffect(() => {
    const compute = () => {
      const queries = queryClient.getQueryCache().getAll();
      setStats({
        total: queries.length,
        fetching: queries.filter((q) => q.state.fetchStatus === 'fetching').length,
        inactive: queries.filter((q) => q.getObserversCount() === 0).length,
      });
    };
    compute();
    return queryClient.getQueryCache().subscribe(compute);
  }, [queryClient]);

  return stats;
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Diagnose and Fix a Ghost Refetch Loop</summary>

A team sees `["metrics", {"range": ...}]` endlessly switching between blue (`fetching`) and yellow (`stale`) in Devtools every render. Identify the root cause and fix it.

**Root Cause:** Passing a freshly constructed Date (`new Date()`) inside the `queryKey` on every render creates a brand-new serialized key each render, spawning an infinite chain of new cache entries.

**Fix:** Normalize the range bucket in `domain/` (e.g., truncate to the minute or pass `'24h' | '7d'`) before constructing the key in `api/`.

```ts
export type TimeRange = '24h' | '7d' | '30d';

export const metricsKeys = {
  summary: (range: TimeRange) => ['metrics', 'summary', range] as const,
};
```
</details>

---

**Navigation:** [← Previous: Offline, networkMode & Persistence](./20-offline-networkmode-and-persistence.md) | [Module Index](./README.md) | [Next: Testing Queries & Mutations →](./22-testing-queries-and-mutations.md)
