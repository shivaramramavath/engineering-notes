# TanStack Router: 100% Type-Safe Routing & URL Search State

- **Topic**: `10-routing`
- **React version**: React 19.3+ (TanStack Router `v1.171+`, Zod v4)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, `@tanstack/react-router` 1.171, Zod 4.6
- **Bundle / compiler notes**: Ground-up type-safe routing engine (~14 KB gzipped); generates `routeTree.gen.ts` via `@tanstack/router-plugin/vite` and treats Zod-validated search params as first-class reactive state.

---

## 1. Concept Overview

Traditional SPA routing treats URLs as untyped strings: `<Link to="/dashbord" />` compiles without error and 404s at runtime, while `useSearchParams()` returns raw `string | null` dictionaries. **TanStack Router** (`@tanstack/react-router`) solves both at compile time:

1. **100% Type-Safe Paths & Params**: Every `<Link to="..." params={...} />` and `navigate(...)` call is checked against the generated `routeTree.gen.ts`. Missing a required `$projectId` param is a TypeScript compile error.
2. **First-Class Validated Search State**: `validateSearch` parses query strings with Zod v4 into strictly typed objects (`page: number`, `status: 'ALL' | 'SETTLED' | 'DISPUTED'`).
3. **Structural Sharing & Fine-Grained Selectors**: `useSearch({ select: (s) => s.page })` only re-renders when `page` changes, even if another query param updates.
4. **Built-In Intent Prefetching**: `defaultPreload: 'intent'` preloads route chunks and `loader` data on hover/focus.

```mermaid
flowchart LR
  Vite["@tanstack/router-plugin/vite"] --> Gen["routeTree.gen.ts"]
  Domain["domain/: Zod v4 Search Schema"] --> Route["routes/: createFileRoute + validateSearch"]
  Gen --> Route
  Route --> Model["model/: Route Container (useSearch, useNavigate)"]
  Model --> UI["ui/: Pure View (props + callbacks only)"]
```

**Architecture Rule:** Never call `Route.useSearch()`, `Route.useParams()`, or `useNavigate()` inside `ui/` components. Keep TanStack Router hooks in `model/` containers (or route files), passing plain typed props and callbacks to `ui/`.

---

## 2. Key Mechanics & Architecture

### React Router v7/v8 vs. TanStack Router v1

| Feature | React Router v7/v8 | TanStack Router v1.171 |
| :--- | :--- | :--- |
| **Type-Safe Links & Params** | Via Framework Mode `./+types/*` | Native compile-time safety across Library & File routing |
| **Search Params Model** | String-based `URLSearchParams` (or `nuqs`) | Built-in `validateSearch` with Zod / Valibot |
| **Route Generation** | `app/routes.ts` or manual objects | Automated `routeTree.gen.ts` via Vite plugin |
| **Data Loading** | `loader` / `clientLoader` | `loader` + `loaderDeps` + TanStack Query `ensureQueryData` |
| **Fine-Grained Search Selectors** | Manual memoization | Built-in `select` with structural sharing |

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | `validateSearch` runs before `loaderDeps` and `loader`, so loaders receive already-validated typed search objects. |
| **Batching Semantics** | `navigate({ search: (prev) => ... })` batches URL updates and notifies only subscribers whose selected slice changed. |
| **StrictMode Behavior** | Double-render in dev works cleanly; router registration via `declare module '@tanstack/react-router'` is compile-time only. |
| **React Compiler Impact** | React Compiler 1.0 memoizes `ui/` views receiving typed search props and `onPageChange` callbacks from `model/`. |

---

## 3. Real-World Code Examples

### Example 1: Basic — Router Registration & Type-Safe Links (`model/` Shell)

```tsx
// app/router.tsx
import { createRouter, RouterProvider } from '@tanstack/react-router';
import { routeTree } from './routeTree.gen';

export const router = createRouter({
  routeTree,
  defaultPreload: 'intent',
});

// Enables 100% autocomplete and typechecking on <Link> and useNavigate across the app
declare module '@tanstack/react-router' {
  interface Register {
    router: typeof router;
  }
}

export function App() {
  return <RouterProvider router={router} />;
}
```

### Example 2: Realistic Layered Feature — `domain/` Zod v4 Schema + `model/` Route + `ui/` View

```ts
// features/transactions/domain/transactionSearch.ts (pure TS + Zod v4 — zero React)
import { z } from 'zod';

export const transactionSearchSchema = z.object({
  page: z.coerce.number().int().min(1).catch(1),
  status: z.enum(['ALL', 'SETTLED', 'DISPUTED']).catch('ALL'),
  query: z.string().catch(''),
});

export type TransactionSearch = z.infer<typeof transactionSearchSchema>;
```

```tsx
// features/transactions/ui/TransactionsView.tsx (UI ONLY — zero TanStack Router imports)
import type { TransactionSearch } from '../domain/transactionSearch';

export interface TransactionsViewProps {
  page: number;
  status: TransactionSearch['status'];
  query: string;
  onQueryChange: (next: string) => void;
  onStatusChange: (next: TransactionSearch['status']) => void;
  onPageChange: (nextPage: number) => void;
}

export function TransactionsView({
  page,
  status,
  query,
  onQueryChange,
  onStatusChange,
  onPageChange,
}: TransactionsViewProps) {
  return (
    <section className="max-w-lg space-y-4 rounded-xl border p-6">
      <h1 className="text-base font-bold">Transactions Ledger</h1>
      <div className="flex gap-2">
        <input
          value={query}
          aria-label="Filter customer"
          onChange={(e) => onQueryChange(e.target.value)}
          placeholder="Filter customer..."
          className="flex-1 rounded border p-1.5 text-xs"
        />
        <select
          value={status}
          aria-label="Filter status"
          onChange={(e) => onStatusChange(e.target.value as TransactionSearch['status'])}
          className="rounded border bg-white p-1.5 text-xs"
        >
          <option value="ALL">All Statuses</option>
          <option value="SETTLED">Settled</option>
          <option value="DISPUTED">Disputed</option>
        </select>
      </div>
      <div className="flex items-center justify-between text-xs">
        <button type="button" disabled={page <= 1} onClick={() => onPageChange(page - 1)}>
          Previous
        </button>
        <span>Page {page}</span>
        <button type="button" onClick={() => onPageChange(page + 1)}>
          Next
        </button>
      </div>
    </section>
  );
}
```

```tsx
// routes/transactions.tsx (model / route container owning TanStack Router hooks)
import { createFileRoute, useNavigate } from '@tanstack/react-router';
import { transactionSearchSchema } from '../features/transactions/domain/transactionSearch';
import { TransactionsView } from '../features/transactions/ui/TransactionsView';

export const Route = createFileRoute('/transactions')({
  validateSearch: (search) => transactionSearchSchema.parse(search),
  component: TransactionsContainer,
});

function TransactionsContainer() {
  const { page, status, query } = Route.useSearch();
  const navigate = useNavigate({ from: Route.fullPath });

  return (
    <TransactionsView
      page={page}
      status={status}
      query={query}
      onQueryChange={(next) =>
        navigate({ search: (prev) => ({ ...prev, query: next, page: 1 }), replace: true })
      }
      onStatusChange={(next) =>
        navigate({ search: (prev) => ({ ...prev, status: next, page: 1 }) })
      }
      onPageChange={(nextPage) =>
        navigate({ search: (prev) => ({ ...prev, page: nextPage }) })
      }
    />
  );
}
```

### Example 3: Edge Case — `loaderDeps` + TanStack Query `ensureQueryData`

In TanStack Router, loaders don't re-run on search param changes automatically unless you declare `loaderDeps`—preventing unnecessary refetches when unrelated params change:

```tsx
// routes/transactions-with-loader.tsx
import { createFileRoute } from '@tanstack/react-router';
import { queryOptions } from '@tanstack/react-query';
import { transactionSearchSchema } from '../features/transactions/domain/transactionSearch';

const txQuery = (deps: { page: number; status: string }) =>
  queryOptions({
    queryKey: ['transactions', deps] as const,
    queryFn: () => fetch(`/api/tx?page=${deps.page}&status=${deps.status}`).then((r) => r.json()),
  });

export const Route = createFileRoute('/transactions')({
  validateSearch: (search) => transactionSearchSchema.parse(search),
  loaderDeps: ({ search: { page, status } }) => ({ page, status }),
  loader: ({ context: { queryClient }, deps }) => queryClient.ensureQueryData(txQuery(deps)),
});
```

### Example 4: Failure Mode & Fix — Missing Required `params` on `<Link>`

```tsx
// ❌ COMPILE ERROR: Property 'params' is missing in type '{ to: "/projects/$projectId"; }'
<Link to="/projects/$projectId">Open Project</Link>

// ✅ GOOD: TypeScript enforces exact param keys and types
<Link to="/projects/$projectId" params={{ projectId: 'prj_9021' }} preload="intent">
  Open Project
</Link>
```

### Example 5: Modern React 19 Pattern — Fine-Grained `useSearch({ select })`

In a deep `model/` container, subscribe only to the exact search field you need:

```tsx
// Only re-renders when `page` changes, ignoring `query` or `status` updates
const page = Route.useSearch({ select: (s) => s.page });
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Calling `Route.useSearch()` / `useNavigate` inside `ui/`** | Couples presentational views to TanStack Router's generated route tree. | Keep `Route.useSearch()` in `model/` containers; pass plain props to `ui/`. |
| **Forgetting `declare module '@tanstack/react-router'`** | `Link` and `useNavigate` lose all autocomplete and type checking. | Register `interface Register { router: typeof router }` once in `app/router.tsx`. |
| **Using `.parse()` without `.catch()` in `validateSearch`** | A user hand-editing `?page=invalid` throws an uncaught validation error. | Use `.catch(defaultValue)` on Zod fields so invalid URLs fall back gracefully. |
| **Expecting `loader` to read search params without `loaderDeps`** | TanStack Router only re-runs loaders when `params` or declared `loaderDeps` change. | Extract needed search keys in `loaderDeps: ({ search }) => ({ ... })`. |
| **Editing `routeTree.gen.ts` by hand** | Overwritten automatically by `@tanstack/router-plugin/vite`. | Add/rename files in `src/routes/` and let Vite regenerate `routeTree.gen.ts`. |
| **Passing `search={{ page: 1 }}` without `prev` spread when preserving filters** | Overwrites existing search params on the target route. | Use functional `search={(prev) => ({ ...prev, page: 1 })}`. |

---

## 5. React Internals: Beneath the Abstraction

1. **Structural Sharing**: TanStack Router runs structural sharing on parsed search params—if `?q=a` changes to `?q=b` while `page` stays `1`, `select: (s) => s.page` returns the identical primitive/reference and skips re-rendering.
2. **Preload Cache**: Hovering a `<Link preload="intent">` triggers the route's `loader` and caches the result for `defaultPreloadStaleTime` (default 30s) before the user even clicks.

---

## 6. Performance, Bundling & React Compiler

- **Code Splitting**: Pair `@tanstack/router-plugin/vite` (`autoCodeSplitting: true`) with `createFileRoute` so route components split into lazy chunks automatically while keeping `validateSearch` and `loader` lightweight.
- **React Compiler 1.0**: Auto-memoizes `TransactionsView` props and `onQueryChange`/`onStatusChange` callbacks in `TransactionsContainer`.

---

## 7. Accessibility (a11y) & Usability

- **Active Link Styling**: TanStack Router's `<Link>` adds `data-status="active"` and `aria-current="page"` automatically when matched.
- **Accessible Inputs in `ui/`**: Keep `aria-label` on filter inputs and `disabled={page <= 1}` on pagination buttons in `TransactionsView`.

---

## 8. Testing & Verification Patterns

Test `transactionSearchSchema` in `domain/` with zero React, and test `TransactionsView` (`ui/`) with plain props:

```tsx
// features/transactions/domain/transactionSearch.test.ts
import { describe, it, expect } from 'vitest';
import { transactionSearchSchema } from './transactionSearch';

describe('transactionSearchSchema', () => {
  it('falls back safely on invalid query params', () => {
    expect(transactionSearchSchema.parse({ page: '-3', status: 'BOGUS' })).toEqual({
      page: 1,
      status: 'ALL',
      query: '',
    });
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| Ecosystem Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React Location (Legacy)** | Predecessor to TanStack Router | Migrate to `@tanstack/react-router` v1. |
| **TanStack Router v1.0–v1.80** | `createFileRoute`, `validateSearch`, `loaderDeps` | Upgrade to `v1.171+` for React 19.3 compatibility and `autoCodeSplitting`. |
| **React 19.3 + TR v1.171 + Zod v4** | Zod v4 `.catch()` + `select` structural sharing | Keep Zod schemas in `domain/` and `Route.useSearch()` in `model/`. |

---

## 10. Security & Hardening

- **Sanitize Validated Search Params**: Even with `validateSearch`, never pass `query` directly to `dangerouslySetInnerHTML` or raw SQL/HTML—treat validated strings as plain text.
- **Auth Context in `beforeLoad`**: Use `beforeLoad` on protected layout routes to check auth context before child loaders run, and still enforce authorization on every backend API endpoint.

---

## 11. Real-World Case Study

A financial operations dashboard with 35+ routes suffered frequent production 404s from refactored link strings and runtime `NaN` bugs in table pagination. Adopting TanStack Router with `transactionSearchSchema` in `domain/` and `TransactionsView` in `ui/` turned every broken `<Link>` into an immediate TypeScript build error and eliminated search-param parsing bugs across all data tables.

---

## 12. Interview Q&A

<details><summary>1. What problems does TanStack Router solve that traditional React Router Library Mode does not?</summary>

TanStack Router provides 100% compile-time type safety for route paths, path params, and Zod-validated search params, plus built-in structural sharing on search selectors and intent-based preloading.

</details>

<details><summary>2. What is the purpose of `declare module '@tanstack/react-router' { interface Register { router: typeof router } }`?</summary>

It globally registers your app's generated `routeTree` types with TanStack Router's TypeScript module augmentation so every `<Link>` and `useNavigate` call autocompletes and type-checks routes across the codebase.

</details>

<details><summary>3. Why should `validateSearch` fields use `.catch(defaultValue)` in Zod?</summary>

Users can hand-edit query strings to invalid values like `?page=abc`. Using `.catch(1)` prevents `validateSearch` from throwing an error and gracefully resets the field to a safe default.

</details>

<details><summary>4. Why does TanStack Router require `loaderDeps` to react to search params in a `loader`?</summary>

Unlike React Router (which re-runs loaders on any URL change), TanStack Router caches loaders by path params + explicit `loaderDeps`. Declaring `loaderDeps` ensures the loader only re-runs when the specific search keys it depends on change.

</details>

<details><summary>5. How does `useSearch({ select })` prevent unnecessary re-renders?</summary>

TanStack Router applies structural sharing and compares the selected slice. If `?filter=abc` changes while `page` remains `1`, a component selecting `s => s.page` will not re-render.

</details>

<details><summary>6. How do you keep `ui/` components decoupled from TanStack Router?</summary>

Call `Route.useSearch()`, `Route.useParams()`, and `useNavigate()` only inside `model/` route containers, and pass plain primitive props and callbacks (`onPageChange`, `onStatusChange`) to `ui/`.

</details>

<details><summary>7. What does `defaultPreload: 'intent'` do?</summary>

When a user hovers or focuses a `<Link>`, TanStack Router automatically preloads the target route's lazy JS chunk and executes its `loader` before the click occurs.

</details>

<details><summary>8. When should you pick React Router Framework Mode instead of TanStack Router?</summary>

Choose React Router Framework Mode when you want an integrated full-stack SSR/SSG framework out of the box today; choose TanStack Router when you want maximum compile-time type safety for SPAs (or pair it with TanStack Start for full-stack).

</details>

---

## 13. Practical Challenges & Exercises

<details><summary>Exercise 1 (Easy): Register a TanStack Router Instance for Global Type Safety</summary>

Write the `declare module` block for `router` with `defaultPreload: 'intent'`.

```ts
import { createRouter } from '@tanstack/react-router';
import { routeTree } from './routeTree.gen';

export const router = createRouter({ routeTree, defaultPreload: 'intent' });

declare module '@tanstack/react-router' {
  interface Register {
    router: typeof router;
  }
}
```

</details>

<details><summary>Exercise 2 (Easy): Add a Zod v4 `validateSearch` Schema with Safe Fallbacks</summary>

Define a `usersSearchSchema` in `domain/` with `page` (default 1) and `role` (`'all' | 'admin' | 'member'`, default `'all'`).

```ts
import { z } from 'zod';

export const usersSearchSchema = z.object({
  page: z.coerce.number().int().min(1).catch(1),
  role: z.enum(['all', 'admin', 'member']).catch('all'),
});
```

</details>

<details><summary>Exercise 3 (Medium): Functional Search Update Preserving Other Params</summary>

Write a `navigate` call from `Route.fullPath` that resets `page` to `1` when `status` changes while keeping `query`.

```ts
navigate({
  search: (prev) => ({ ...prev, status: 'SETTLED', page: 1 }),
});
```

</details>

<details><summary>Exercise 4 (Medium): `beforeLoad` Auth Guard in TanStack Router</summary>

Redirect unauthenticated users to `/login` inside `beforeLoad` using `throw redirect(...)`.

```ts
import { createFileRoute, redirect } from '@tanstack/react-router';

export const Route = createFileRoute('/_authenticated')({
  beforeLoad: ({ context, location }) => {
    if (!context.auth.isAuthenticated) {
      throw redirect({ to: '/login', search: { redirect: location.href } });
    }
  },
});
```

</details>

<details><summary>Exercise 5 (Hard): Wire `loaderDeps` to TanStack Query `ensureQueryData`</summary>

Create a route definition that extracts `{ page, status }` in `loaderDeps` and warms `queryClient` in `loader`.

```ts
import { createFileRoute } from '@tanstack/react-router';
import { queryOptions } from '@tanstack/react-query';
import { transactionSearchSchema } from '../features/transactions/domain/transactionSearch';

const listQuery = (deps: { page: number; status: string }) =>
  queryOptions({
    queryKey: ['tx', deps] as const,
    queryFn: () => fetch(`/api/tx?page=${deps.page}&status=${deps.status}`).then((r) => r.json()),
  });

export const Route = createFileRoute('/transactions')({
  validateSearch: (s) => transactionSearchSchema.parse(s),
  loaderDeps: ({ search: { page, status } }) => ({ page, status }),
  loader: ({ context: { queryClient }, deps }) => queryClient.ensureQueryData(listQuery(deps)),
});
```

</details>

<details><summary>Exercise 6 (Hard): Props-Only Test for `TransactionsView` (`ui/`)</summary>

Test `TransactionsView` in Vitest without any router provider, verifying `onStatusChange` fires with `'SETTLED'`.

```tsx
import { describe, it, expect, vi } from 'vitest';
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { TransactionsView } from './TransactionsView';

describe('TransactionsView (props-only)', () => {
  it('calls onStatusChange without router provider', async () => {
    const user = userEvent.setup();
    const onStatusChange = vi.fn();
    render(
      <TransactionsView
        page={1}
        status="ALL"
        query=""
        onQueryChange={vi.fn()}
        onStatusChange={onStatusChange}
        onPageChange={vi.fn()}
      />
    );
    await user.selectOptions(screen.getByLabelText('Filter status'), 'SETTLED');
    expect(onStatusChange).toHaveBeenCalledWith('SETTLED');
  });
});
```

</details>

---

**Navigation:** [← Previous: 07 — React Router v7/v8 Library vs Framework Mode](./07-react-router-v7-library-vs-framework.md) | [Module Index](./README.md) | Next: —
