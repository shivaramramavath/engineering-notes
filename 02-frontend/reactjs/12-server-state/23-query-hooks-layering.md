# Query Hooks Layering (`api/` -> `queryOptions` -> `model/` -> `ui/`)

- **Topic**: `12-server-state`
- **React version**: React 19.3 (TanStack Query v5.108+)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Keeping `domain/` pure TypeScript and `ui/` free of TanStack Query maximizes Vite tree-shaking and React Compiler 1.0 auto-memoization across feature boundaries.

---

## 1. Concept Overview

The most common architectural mistake in TanStack Query apps is calling `useQuery` directly inside JSX components (`ui/`). That single shortcut couples your markup to HTTP DTOs, cache keys, loading/error branching, and `QueryClient` providers—making UI components impossible to render in isolation or reuse across screens.

Instead, server state flows through four cleanly separated layers:

```text
domain/   Pure TS entities, Zod v4 schemas, business rules, DTO -> VM mappers (NO React)
   ^
   |
api/      ApiClient interface, Http/Fake adapters, queryKey factory, queryOptions()
   ^
   |
model/    use*Query / use*ViewModel hooks + 3-line thin container
   |
   v  (plain props in, event callbacks out)
ui/       Pure presentational JSX (ZERO TanStack Query, ZERO api/, ZERO domain rules)
```

Why `queryOptions()` in `api/` is the linchpin:
- **Reusability**: The exact same `queryOptions` object works in `useQuery`, `useSuspenseQuery`, `queryClient.ensureQueryData` (router loaders), and `queryClient.prefetchQuery` (SSR/hover prefetch).
- **Type safety**: `queryOptions` binds `queryKey` and `queryFn` together so `queryClient.getQueryData(opts.queryKey)` infers the exact return type automatically.

---

## 2. Key Mechanics & Architecture

### Layer Responsibilities

| Layer | Allowed Imports | Owns | Forbidden |
| :--- | :--- | :--- | :--- |
| **`domain/`** | `zod` (pure schemas) | Entity types, invariants, DTO-to-UI formatters | `react`, `@tanstack/react-query`, `fetch` |
| **`api/`** | `domain/`, `@tanstack/react-query` (`queryOptions`) | `ApiClient` interface, `Http`/`Fake` adapters, `queryKeys`, `queryOptions` | `ui/`, `model/`, `state/`, React hooks |
| **`model/`** | `api/`, `state/`, `domain/`, `@tanstack/react-query` (`useQuery`, `useMutation`) | Custom query/mutation hooks, `use*ViewModel`, thin `<FeatureContainer />` | Direct `fetch`, rich JSX markup |
| **`ui/`** | `shared/ui`, `motion/react` | Pure JSX, ARIA attributes, visual-only state (`isOpen`) | `api/`, `model/`, `state/`, `domain/`, `useQuery` |

### Technical Characteristics Table

| Characteristic | Behavior in Layered TanStack Query v5 + React 19 |
| :--- | :--- |
| **Execution Phase** | `api/` `queryOptions` are plain objects created lazily; `model/` hooks run during render and subscribe after commit |
| **Batching Semantics** | `model/` combines query + mutation states into a single returned object; React 19 batches updates from `QueryCache` |
| **StrictMode Behavior** | Double-mount in dev re-runs `model/` hooks cleanly; `api/` `AbortSignal` cancels abandoned fetches |
| **React Compiler Impact** | `ui/` components become pure functions of props—React Compiler 1.0 memoizes them without manual `React.memo` |

---

## 3. Real-World Code Examples

### Example 1 (`domain/`): Pure Types & Zod v4 Validation

```ts
// features/invoices/domain/invoice.ts
import { z } from 'zod';

export const InvoiceSchema = z.object({
  id: z.string(),
  number: z.string(),
  amountCents: z.number().int().nonnegative(),
  status: z.enum(['draft', 'sent', 'paid']),
});

export type Invoice = z.infer<typeof InvoiceSchema>;

export function formatInvoiceAmount(amountCents: number): string {
  return new Intl.NumberFormat('en-US', {
    style: 'currency',
    currency: 'USD',
  }).format(amountCents / 100);
}
```

### Example 2 (`api/`): `ApiClient` Interface, Keys, and `queryOptions`

```ts
// features/invoices/api/invoiceApi.ts
import { queryOptions } from '@tanstack/react-query';
import { InvoiceSchema, type Invoice } from '../domain/invoice';

export interface InvoiceApiClient {
  listInvoices: (status: string, signal?: AbortSignal) => Promise<Invoice[]>;
  markPaid: (id: string) => Promise<Invoice>;
}

export const invoiceKeys = {
  all: ['invoices'] as const,
  list: (status: string) => [...invoiceKeys.all, 'list', status] as const,
};

export const invoiceQueries = {
  list: (api: InvoiceApiClient, status: string) =>
    queryOptions({
      queryKey: invoiceKeys.list(status),
      queryFn: async ({ signal }) => {
        const raw = await api.listInvoices(status, signal);
        return InvoiceSchema.array().parse(raw);
      },
      staleTime: 60_000,
    }),
};
```

### Example 3 (`model/`): View-Model Hook + Thin Container

```tsx
// features/invoices/model/useInvoicesViewModel.ts
import { useMutation, useQuery, useQueryClient } from '@tanstack/react-query';
import { invoiceKeys, invoiceQueries, type InvoiceApiClient } from '../api/invoiceApi';
import { formatInvoiceAmount } from '../domain/invoice';

export function useInvoicesViewModel(api: InvoiceApiClient, statusFilter: string) {
  const queryClient = useQueryClient();
  const listQuery = useQuery(invoiceQueries.list(api, statusFilter));

  const payMutation = useMutation({
    mutationFn: (id: string) => api.markPaid(id),
    onSuccess: () => {
      void queryClient.invalidateQueries({ queryKey: invoiceKeys.all });
    },
  });

  const rows = (listQuery.data ?? []).map((inv) => ({
    id: inv.id,
    number: inv.number,
    formattedAmount: formatInvoiceAmount(inv.amountCents),
    canMarkPaid: inv.status !== 'paid',
  }));

  return {
    status: listQuery.status,
    rows,
    isUpdating: payMutation.isPending,
    onMarkPaid: (id: string) => payMutation.mutate(id),
    onRetry: () => void listQuery.refetch(),
  };
}
```

```tsx
// features/invoices/model/InvoicesContainer.tsx (Thin 4-line container)
import { InvoicesView } from '../ui/InvoicesView';
import type { InvoiceApiClient } from '../api/invoiceApi';
import { useInvoicesViewModel } from './useInvoicesViewModel';

export function InvoicesContainer({ api, statusFilter }: { api: InvoiceApiClient; statusFilter: string }) {
  const vm = useInvoicesViewModel(api, statusFilter);
  return <InvoicesView {...vm} />;
}
```

### Example 4 (`ui/`): Pure Presentational Component

```tsx
// features/invoices/ui/InvoicesView.tsx (ZERO TanStack Query imports)
export interface InvoiceRowVM {
  id: string;
  number: string;
  formattedAmount: string;
  canMarkPaid: boolean;
}

export interface InvoicesViewProps {
  status: 'pending' | 'error' | 'success';
  rows: InvoiceRowVM[];
  isUpdating: boolean;
  onMarkPaid: (id: string) => void;
  onRetry: () => void;
}

export function InvoicesView({ status, rows, isUpdating, onMarkPaid, onRetry }: InvoicesViewProps) {
  if (status === 'pending') return <p role="status">Loading invoices...</p>;
  if (status === 'error') {
    return (
      <div role="alert">
        <p>Unable to load invoices.</p>
        <button type="button" onClick={onRetry}>Retry</button>
      </div>
    );
  }

  return (
    <ul>
      {rows.map((row) => (
        <li key={row.id}>
          <span>{row.number} — {row.formattedAmount}</span>
          {row.canMarkPaid && (
            <button type="button" disabled={isUpdating} onClick={() => onMarkPaid(row.id)}>
              Mark Paid
            </button>
          )}
        </li>
      ))}
    </ul>
  );
}
```

### Example 5 (Edge Case): Automated Boundary Enforcement (ESLint 10)

```js
// eslint.config.js
export default [
  {
    files: ['src/features/*/ui/**/*.{ts,tsx}'],
    rules: {
      'no-restricted-imports': [
        'error',
        {
          paths: [
            { name: '@tanstack/react-query', message: 'ui/ must stay pure; move queries to model/.' },
            { name: 'zustand', message: 'ui/ must not subscribe to stores directly.' },
          ],
          patterns: ['../api/*', '../model/*', '../state/*'],
        },
      ],
    },
  },
];
```

```text
Output (ESLint 10 when ui/InvoicesView.tsx imports useQuery):
error  '@tanstack/react-query' import is restricted from being used. ui/ must stay pure; move queries to model/.
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Calling `useQuery` directly inside `ui/` components | Mixes data-fetching lifecycle with JSX markup | Move `useQuery` into `model/use*ViewModel` and pass plain props to `ui/` |
| Importing a concrete `httpClient` singleton inside `model/` | Makes `renderHook` tests require global `fetch` mocking | Inject an `ApiClient` interface into `queryOptions(api)` / `use*ViewModel(api)` |
| Scattering raw `['invoices', status]` arrays across files | Causes cache key drift and broken `invalidateQueries` calls | Centralize all keys in `api/*Keys.ts` and `queryOptions` |
| Parsing Zod schemas inside `ui/` components | Leaks DTO shape and validation errors into presentation | Validate DTOs inside `api/` `queryFn` or map to VM in `domain/` |
| Wrapping `useQuery` in a thin hook that returns the raw `UseQueryResult` | Leaks server DTOs and `isPlaceholderData`/`fetchStatus` details into `ui/` | Transform data into a UI-ready ViewModel `{ status, rows, onAction }` in `model/` |
| Exporting JSX from `model/` hooks (e.g., `renderError`) | Blurs `model/` and `ui/` responsibilities | Return `errorMessage` / `status` from `model/`; let `ui/` render JSX |

---

## 5. React Internals: Beneath the Abstraction

Because `useInvoicesViewModel` lives in `model/` and returns plain objects/arrays, you can trace its exact Fiber interaction:
1. `InvoicesContainer` calls `useInvoicesViewModel`, which mounts one `QueryObserver` (`useQuery`) and one `MutationObserver` (`useMutation`) on the container's Fiber node.
2. When `listQuery.data` updates, `useInvoicesViewModel` maps `Invoice[]` to `InvoiceRowVM[]` and passes it to `<InvoicesView />`.
3. Under React Compiler 1.0, `InvoicesView` is compiled into fine-grained memoized JSX blocks—if `rows` and `status` haven't changed, sibling DOM nodes do not reconcile.

---

## 6. Performance, Bundling & React Compiler

- **Code-splitting**: `api/` `queryOptions` can be imported in route loaders (`ensureQueryData`) without pulling in heavy `ui/` charts or tables until the lazy route component loads.
- **Compiler friendliness**: Separating `useQuery` into `model/` keeps `ui/` components free of external hook side effects, giving React Compiler 1.0 clean data-flow graphs to auto-memoize.

---

## 7. Accessibility (a11y) & Usability

- **Predictable states**: By mapping `QueryObserver` state into an explicit discriminated or tri-state `status: 'pending' | 'error' | 'success'` in `model/`, `ui/` guarantees consistent `role="status"` loading announcements and `role="alert"` error banners.
- **Action locking**: Passing `isUpdating: payMutation.isPending` to `ui/` disables buttons cleanly without removing focusable elements from the tab order.

---

## 8. Testing & Verification Patterns

```ts
// features/invoices/domain/invoice.test.ts (Zero React)
import { describe, expect, it } from 'vitest';
import { formatInvoiceAmount } from './invoice';

describe('formatInvoiceAmount', () => {
  it('formats cents as USD', () => {
    expect(formatInvoiceAmount(1299)).toBe('$12.99');
  });
});
```

- **`domain/`**: Plain Vitest unit tests (`formatInvoiceAmount`).
- **`model/`**: `renderHook(() => useInvoicesViewModel(new FakeInvoiceApi(), 'all'), { wrapper })`.
- **`ui/`**: `render(<InvoicesView status="success" rows={[...]} ... />)` with zero providers.

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| Version / Era | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **TanStack Query v4** | Hand-rolled `{ queryKey, queryFn }` objects; `queryOptions` did not exist | Upgrading to v5 lets you replace ad-hoc factories with `queryOptions(...)` |
| **TanStack Query v5.0+** | Introduced `queryOptions()` and `infiniteQueryOptions()` helpers | Share one `queryOptions` object across `useQuery`, `useSuspenseQuery`, and `ensureQueryData` |
| **React 19.3 + TS 7.0** | `ref` as regular prop removes `forwardRef` boilerplate in `ui/` | Combine with React Compiler 1.0 for zero-boilerplate pure `ui/` views |

---

## 10. Security & Hardening

- **Boundary validation in `api/`**: Running `InvoiceSchema.array().parse(raw)` inside `api/` `queryFn` ensures malformed or tampered API responses fail fast before entering the `QueryCache` or reaching `ui/`.
- **Dependency inversion**: Injecting `InvoiceApiClient` prevents `ui/` from ever importing `fetch` or auth token helpers directly.

---

## 11. Real-World Case Study

A SaaS billing team migrated from TanStack Query v4 to v5 while adopting React Router loaders. Previously, every component had its own `useQuery(['invoices', filter], ...)`. When they added route prefetching, keys drifted between loaders and components, causing double fetches. Consolidating all keys and `queryFn`s into `api/invoiceQueries.ts` using `queryOptions()`, and restricting `ui/` via ESLint, eliminated duplicate requests and made `InvoicesView` reusable in both the main dashboard and a PDF export drawer.

---

## 12. Interview Q&A

<details>
<summary>1. What problem does `queryOptions()` in TanStack Query v5 solve?</summary>

`queryOptions()` co-locates `queryKey`, `queryFn`, and default options (`staleTime`, `gcTime`) in a single type-safe object without executing a hook. It can be passed to `useQuery`, `useSuspenseQuery`, `queryClient.prefetchQuery`, and `queryClient.ensureQueryData` while preserving full TypeScript inference.
</details>

<details>
<summary>2. Why shouldn't `ui/` components import custom query hooks like `useInvoicesQuery`?</summary>

Even a custom hook wrapping `useQuery` still couples `ui/` to `QueryClientProvider`, async cache state, and the `api/` layer. Passing plain props from a `model/` container into a pure `ui/` component keeps `ui/` testable without providers and reusable with Storybook or static data.
</details>

<details>
<summary>3. Where should DTO-to-ViewModel transformation happen: `api/`, `domain/`, or `model/`?</summary>

Pure transformation functions (formatting currency, computing derived flags) belong in `domain/` as framework-free TypeScript. `api/` validates/parses raw DTOs (e.g., via Zod), and `model/` orchestrates calling `domain/` mappers on `query.data` before passing the result to `ui/`.
</details>

<details>
<summary>4. How do you inject `ApiClient` into `model/` hooks in a real app?</summary>

Provide `ApiClient` (or a service registry) via a React 19 `<ApiContext value={apiClient}>` at the `app/` composition root, or pass `api` as a parameter to `useFeatureViewModel(api)` from the thin container. Tests can then pass an in-memory fake directly.
</details>

<details>
<summary>5. What is a "thin container" in `model/`?</summary>

A 3–5 line component whose only job is calling `const vm = useFeatureViewModel(...)` and returning `<FeatureView {...vm} />`. It bridges the hook-based `model/` layer to the pure `ui/` layer without containing layout JSX or styling.
</details>

<details>
<summary>6. Should `queryOptions` call `useQueryClient` or React hooks?</summary>

No. `queryOptions` is a pure factory in `api/` that returns a configuration object. It must never call React hooks so that it works in non-React contexts like router loaders and SSR prefetchers.
</details>

<details>
<summary>7. How does ESLint enforce layer boundaries in this architecture?</summary>

Using ESLint 10 flat config `no-restricted-imports` targeting `src/features/*/ui/**` to forbid `@tanstack/react-query`, `zustand`, `../api/*`, `../model/*`, and `../state/*`, alongside `dependency-cruiser` rules in CI.
</details>

<details>
<summary>8. Can you use `select` inside `queryOptions`?</summary>

Yes, `queryOptions` supports `select`, which transforms cached data per observer while keeping the underlying cache entry intact. However, if `select` returns a new object/array, ensure it is stable or simple, or perform UI-specific formatting in `model/`.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Create a `queryKey` Factory for Users</summary>

Write `features/users/api/userKeys.ts` with keys for `all`, `lists`, `list(role)`, and `detail(id)`.

```ts
export const userKeys = {
  all: ['users'] as const,
  lists: () => [...userKeys.all, 'list'] as const,
  list: (role: 'admin' | 'member' | 'all') => [...userKeys.lists(), role] as const,
  detail: (id: string) => [...userKeys.all, 'detail', id] as const,
};
```
</details>

<details>
<summary>Exercise 2 (Easy): Extract a Pure `ui/` Component from a Coupled Component</summary>

Split a component that calls `useQuery` internally into `UserBadgeView.tsx` (`ui/`) and `UserBadgeContainer.tsx` (`model/`).

```tsx
// ui/UserBadgeView.tsx
export function UserBadgeView({ name, isLoading }: { name: string | null; isLoading: boolean }) {
  if (isLoading) return <span role="status">...</span>;
  return <span>{name ?? 'Guest'}</span>;
}

// model/UserBadgeContainer.tsx
import { useQuery } from '@tanstack/react-query';
import { UserBadgeView } from '../ui/UserBadgeView';
import { userQueries, type UserApiClient } from '../api/userApi';

export function UserBadgeContainer({ id, api }: { id: string; api: UserApiClient }) {
  const { data, isPending } = useQuery(userQueries.detail(api, id));
  return <UserBadgeView name={data?.name ?? null} isLoading={isPending} />;
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Share `queryOptions` Between a Router Loader and a View-Model</summary>

Define `projectQueries.detail(api, id)` with `queryOptions` and use it in both `ensureQueryData` and `useQuery`.

```ts
import { queryOptions, type QueryClient } from '@tanstack/react-query';

export interface ProjectApi {
  getProject: (id: string) => Promise<{ id: string; name: string }>;
}

export const projectQueries = {
  detail: (api: ProjectApi, id: string) =>
    queryOptions({
      queryKey: ['projects', 'detail', id] as const,
      queryFn: () => api.getProject(id),
      staleTime: 30_000,
    }),
};

export async function projectLoader(qc: QueryClient, api: ProjectApi, id: string) {
  return qc.ensureQueryData(projectQueries.detail(api, id));
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Add Zod v4 Validation to `api/` `queryFn`</summary>

Update `getProject` in `queryOptions` to validate the response with Zod v4 before returning it to the cache.

```ts
import { queryOptions } from '@tanstack/react-query';
import { z } from 'zod';

const ProjectSchema = z.object({ id: z.string(), name: z.string().min(1) });

export const validatedProjectQuery = (fetcher: (id: string) => Promise<unknown>, id: string) =>
  queryOptions({
    queryKey: ['projects', 'detail', id] as const,
    queryFn: async () => ProjectSchema.parse(await fetcher(id)),
  });
```
</details>

<details>
<summary>Exercise 5 (Hard): Compose Two Queries and One Mutation in `use*ViewModel`</summary>

Write `useProjectSettingsViewModel(api, projectId)` combining `project` and `members` queries plus an `updateName` mutation into a single `{ status, projectName, memberCount, isSaving, onRename }` object.

```ts
import { useMutation, useQuery, useQueryClient } from '@tanstack/react-query';

export interface SettingsApi {
  getProject: (id: string) => Promise<{ id: string; name: string }>;
  getMembers: (id: string) => Promise<Array<{ id: string }>>;
  renameProject: (id: string, name: string) => Promise<void>;
}

export function useProjectSettingsViewModel(api: SettingsApi, projectId: string) {
  const qc = useQueryClient();
  const project = useQuery({ queryKey: ['project', projectId], queryFn: () => api.getProject(projectId) });
  const members = useQuery({ queryKey: ['project', projectId, 'members'], queryFn: () => api.getMembers(projectId) });
  const rename = useMutation({
    mutationFn: (name: string) => api.renameProject(projectId, name),
    onSuccess: () => qc.invalidateQueries({ queryKey: ['project', projectId] }),
  });

  const status =
    project.isPending || members.isPending ? 'pending'
    : project.isError || members.isError ? 'error'
    : 'success';

  return {
    status,
    projectName: project.data?.name ?? '',
    memberCount: members.data?.length ?? 0,
    isSaving: rename.isPending,
    onRename: (name: string) => rename.mutate(name),
  } as const;
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Write a Negative ESLint Boundary Rule</summary>

Configure `eslint.config.js` so importing `../domain/invoice` business helpers or `@tanstack/react-query` inside `features/*/ui/**` fails linting.

```js
export default [
  {
    files: ['src/features/*/ui/**/*.{ts,tsx}'],
    rules: {
      'no-restricted-imports': [
        'error',
        {
          paths: [{ name: '@tanstack/react-query', message: 'Forbidden in ui/ layer.' }],
          patterns: ['../api/*', '../model/*', '../state/*', '../domain/*'],
        },
      ],
    },
  },
];
```
</details>

---

**Navigation:** [← Previous: Testing Queries & Mutations](./22-testing-queries-and-mutations.md) | [Module Index](./README.md) | [Next: Server State Anti-Patterns →](./24-server-state-anti-patterns.md)
