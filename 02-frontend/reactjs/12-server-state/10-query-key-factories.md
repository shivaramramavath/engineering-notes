# Query Key Factories

- **Topic**: `12-server-state`
- **React version**: React 19.3
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, TanStack Query v5.108
- **Bundle / compiler notes**: Query key factories are plain frozen/readonly tuple builders in `api/` with zero runtime overhead; Vite 8 tree-shakes unused feature key modules.

---

## 1. Concept Overview

TanStack Query identifies every cached query by a **serializable array key** (`queryKey`). When teams scatter inline array literals like `['todos', filter]` and `['todo', id]` across hooks and mutations, typos and mismatched shapes silently break cache invalidation and optimistic updates.

A **Query Key Factory** is a co-located, hierarchical object in `api/` that generates strictly typed `readonly` tuple keys from general (scope) to specific (resource + filters):

```text
['issues']                                   ──▶ all (invalidates entire feature)
['issues', 'list']                           ──▶ lists() (invalidates all filtered lists)
['issues', 'list', { status: 'open', page }] ──▶ list(filters) (targets one list view)
['issues', 'detail']                         ──▶ details() (invalidates all detail views)
['issues', 'detail', 'ISS-42']               ──▶ detail(id) (targets one item)
```

```mermaid
flowchart TD
    Root["issueKeys.all<br/>['issues']"]
    Lists["issueKeys.lists()<br/>['issues', 'list']"]
    List1["issueKeys.list({ status: 'open' })"]
    Details["issueKeys.details()<br/>['issues', 'detail']"]
    Detail1["issueKeys.detail('ISS-42')"]

    Root --> Lists --> List1
    Root --> Details --> Detail1
```

In our layered architecture, **key factories live in `api/`** alongside `ApiClient` interfaces and `queryOptions`. `model/` imports them for queries and invalidations, `domain/` defines the filter types, and **`ui/` never sees or imports query keys**. See [GLOSSARY.md](../GLOSSARY.md).

---

## 2. Key Mechanics & Architecture

1. **Prefix Matching (`exact: false` default)**: `queryClient.invalidateQueries({ queryKey: issueKeys.lists() })` invalidates every `issueKeys.list(...)` entry regardless of filter object, while leaving `issueKeys.detail(id)` untouched.
2. **Deterministic Object Hashing**: TanStack Query hashes object keys in `queryKey` deterministically regardless of property insertion order (`{ a: 1, b: 2 }` equals `{ b: 2, a: 1 }`), **provided** values are JSON-serializable and `undefined` fields are normalized.
3. **`as const` Tuple Narrowing**: Every factory method returns `as const` tuples so TypeScript preserves exact literal positions (required for `queryOptions` and `getQueryData` type inference).
4. **Multi-Tenant Scoping**: For apps with workspace/org switching, include `workspaceId` at the root (`['org', workspaceId, 'issues']`) so switching orgs isolates caches automatically.

### Technical Characteristics Table

| Characteristic | Behavior in React 19 + TanStack Query v5.108 |
| :--- | :--- |
| **Execution Phase** | Key factory functions are pure synchronous tuple constructors evaluated during render or event handlers. |
| **Batching Semantics** | Invalidating a parent key (`issueKeys.lists()`) batches refetches for all active matching observers. |
| **StrictMode Behavior** | Pure tuple creation is idempotent across StrictMode double-renders; identical keys map to the same `queryHash`. |
| **React Compiler Impact** | Small pure key builders are trivially inlined or memoized; no `useMemo` wrapper needed around key arrays. |

---

## 3. Real-World Code Examples

### Layer 1: `domain/` & `api/` — Normalized Filter Types and Key Factory

```ts
// features/issues/domain/issueFilters.ts
export type IssueStatus = 'all' | 'open' | 'closed';

export interface IssueListFilters {
  readonly status: IssueStatus;
  readonly page: number;
  readonly search?: string;
}

export function normalizeIssueFilters(filters: IssueListFilters) {
  return {
    status: filters.status,
    page: Math.max(1, filters.page),
    search: filters.search?.trim() || undefined,
  } as const;
}
```

```ts
// features/issues/api/issueKeys.ts
import { normalizeIssueFilters, type IssueListFilters } from '../domain/issueFilters';

export const issueKeys = {
  all: (workspaceId: string) => ['workspaces', workspaceId, 'issues'] as const,
  lists: (workspaceId: string) => [...issueKeys.all(workspaceId), 'list'] as const,
  list: (workspaceId: string, filters: IssueListFilters) =>
    [...issueKeys.lists(workspaceId), normalizeIssueFilters(filters)] as const,
  details: (workspaceId: string) => [...issueKeys.all(workspaceId), 'detail'] as const,
  detail: (workspaceId: string, issueId: string) =>
    [...issueKeys.details(workspaceId), issueId] as const,
};
```

### Layer 2: `model/` — Granular Invalidation & Cache Reads

```ts
// features/issues/model/useUpdateIssueMutation.ts
import { useMutation, useQueryClient } from '@tanstack/react-query';
import { issueKeys } from '../api/issueKeys';

export interface Issue {
  readonly id: string;
  readonly title: string;
  readonly status: 'open' | 'closed';
}

export interface IssueApiClient {
  updateStatus(issueId: string, status: 'open' | 'closed'): Promise<Issue>;
}

export function useUpdateIssueMutation(client: IssueApiClient, workspaceId: string) {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: ({ issueId, status }: { issueId: string; status: 'open' | 'closed' }) =>
      client.updateStatus(issueId, status),
    onSuccess: (updated) => {
      // 1. Patch exact detail entry synchronously
      queryClient.setQueryData(issueKeys.detail(workspaceId, updated.id), updated);
      // 2. Invalidate all filtered lists for this workspace, without touching other details
      void queryClient.invalidateQueries({ queryKey: issueKeys.lists(workspaceId) });
    },
  });
}
```

### Layer 3: `ui/` — Presentational Component (Zero Keys, Zero Query Imports)

```tsx
// features/issues/ui/IssueRow.tsx
import type { Issue } from '../model/useUpdateIssueMutation';

interface IssueRowProps {
  issue: Issue;
  isUpdating: boolean;
  onToggleStatus: (issueId: string, nextStatus: 'open' | 'closed') => void;
}

export function IssueRow({ issue, isUpdating, onToggleStatus }: IssueRowProps) {
  const nextStatus = issue.status === 'open' ? 'closed' : 'open';
  return (
    <li className="flex items-center justify-between py-2">
      <span>{issue.title}</span>
      <button
        type="button"
        disabled={isUpdating}
        onClick={() => onToggleStatus(issue.id, nextStatus)}
      >
        {issue.status === 'open' ? 'Close' : 'Reopen'}
      </button>
    </li>
  );
}
```

```text
Output:
- issueKeys.list('ws-1', { status: 'open', page: 1, search: '  bug  ' })
  -> ['workspaces', 'ws-1', 'issues', 'list', { status: 'open', page: 1, search: 'bug' }]
- invalidateQueries({ queryKey: issueKeys.lists('ws-1') }) invalidates all pages/filters in ws-1 only.
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Hardcoding inline keys (`['issue', id]`)** | Singular vs plural typos silently skip cache hits and invalidations. | Centralize every key in `api/*Keys.ts`. |
| **Flat keys (`['issues-open-page-1']`)** | String concatenation prevents prefix invalidation of all lists at once. | Use hierarchical tuples (`['issues', 'list', { status, page }]`). |
| **Omitting `as const` on factory tuples** | TypeScript widens return type to `(string \| object)[]`, losing inference. | Suffix every key tuple with `as const`. |
| **Unnormalized filter strings (`' bug '` vs `'bug'`)** | Creates duplicate cache entries for semantically identical queries. | Normalize filters in `domain/` before placing them in the key. |
| **Missing tenant/user ID in key** | Switching accounts/workspaces serves stale data from the prior user. | Prefix keys with `workspaceId` / `userId` at `all(workspaceId)`. |
| **Passing query keys into `ui/` props** | Leaks `api/` cache-addressing details into presentational components. | Pass domain IDs and plain callbacks (`onToggleStatus(id)`) to `ui/`. |

---

## 5. React Internals: Beneath the Abstraction

TanStack Query hashes each `queryKey` into a deterministic `queryHash` string via `hashKey()` (sorting object keys lexicographically during `JSON.stringify`). The `QueryCache` stores `Query` instances in a `Map<string, Query>` keyed by `queryHash`. When `invalidateQueries({ queryKey: issueKeys.lists(wsId) })` executes with `exact: false`, `partialMatchKey(query.queryKey, partialKey)` recursively checks tuple prefixes from index `0`, marking every matching `Query` stale and notifying active `QueryObserver`s subscribed via `useSyncExternalStore`.

---

## 6. Performance, Bundling & React Compiler

- **Avoid Over-Invalidation**: Calling `invalidateQueries({ queryKey: issueKeys.all(wsId) })` refetches every active list *and* detail query. Targeting `issueKeys.lists(wsId)` plus `setQueryData` on `issueKeys.detail(wsId, id)` cuts redundant network traffic.
- **Zero-Cost Abstraction**: Key factories are tiny pure functions with no external dependencies, adding negligible bytes to the Vite bundle.
- **Predicate Escape Hatch**: When a key hierarchy isn't enough (e.g., invalidating across workspaces for a global profile), use `queryClient.invalidateQueries({ predicate: (q) => q.queryKey[2] === 'issues' })`.

---

## 7. Accessibility (a11y) & Usability

- **Consistent Cache = Consistent UI**: Properly structured key factories prevent stale list rows from disagreeing with detail drawers, avoiding confusing screen-reader state discrepancies after mutations.
- **Optimistic Feedback**: Predictable keys let `model/` hooks update `setQueryData` immediately and expose `isUpdating` booleans to `ui/` (`aria-busy` / disabled states).

---

## 8. Testing & Verification Patterns

```ts
// features/issues/api/issueKeys.test.ts
import { describe, expect, it } from 'vitest';
import { issueKeys } from './issueKeys';

describe('issueKeys', () => {
  it('normalizes search whitespace to prevent duplicate cache keys', () => {
    const k1 = issueKeys.list('ws-1', { status: 'open', page: 1, search: '  auth ' });
    const k2 = issueKeys.list('ws-1', { status: 'open', page: 1, search: 'auth' });
    expect(k1).toEqual(k2);
  });

  it('keeps lists() as a strict prefix of list()', () => {
    const prefix = issueKeys.lists('ws-1');
    const full = issueKeys.list('ws-1', { status: 'all', page: 2 });
    expect(full.slice(0, prefix.length)).toEqual(prefix);
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React / Query Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17 + RQ v3/v4** | String or array keys; manual `@lukemorales/query-key-factory` popular. | v4 required array keys; v5 standardized `queryOptions` alongside key factories. |
| **React 18 + TQ v5** | Strict array `queryKey` + `queryOptions` data-tag type inference. | Pair key factories with `queryOptions()` (see [11-queryoptions-and-type-safe-reuse.md](./11-queryoptions-and-type-safe-reuse.md)). |
| **React 19 + TQ v5.108** | Full TypeScript 7 tuple inference + React Compiler compatibility. | Keep key factories in `api/`; never pass keys into `ui/`. |

---

## 10. Security & Hardening

- **Never Put Secrets in `queryKey`**: Query keys appear in React Query Devtools, error logs, and dehydrated SSR HTML. Never include bearer tokens, passwords, or PII in a `queryKey`—use opaque IDs (`workspaceId`, `userId`) instead.
- **Clear on Logout**: Call `queryClient.clear()` during sign-out in `model/` so no prior tenant's keyed entries remain in memory.

---

## 11. Real-World Case Study

A SaaS project tool had 30+ components calling `useQuery(['tasks', ...])` with inconsistent shapes (`['task', id]`, `['tasks', id]`, `['tasks', filter, page]`). Updating a task's title failed to refresh the board until a full page reload. Consolidating all keys into `features/tasks/api/taskKeys.ts` with `all`, `lists()`, `list(filters)`, `details()`, and `detail(id)` eliminated stale UI bugs and reduced invalidation code by 60%.

---

## 12. Interview Q&A

<details>
<summary>1. Why use a hierarchical Query Key Factory instead of inline array literals?</summary>

A factory eliminates typo mismatches between queries and `invalidateQueries` calls, enforces TypeScript parameter types, and creates a prefix tree (`all -> lists -> list`) for granular cache invalidation.
</details>

<details>
<summary>2. Why is `as const` important in Query Key Factories?</summary>

Without `as const`, TypeScript widens `['issues', 'detail', id]` to `string[]`, losing tuple structure and breaking TanStack Query's type inference for `getQueryData` and `queryOptions`.
</details>

<details>
<summary>3. Does object property order inside a `queryKey` affect cache hits?</summary>

No. TanStack Query's `hashKey` sorts object keys deterministically, so `['issues', { a: 1, b: 2 }]` and `['issues', { b: 2, a: 1 }]` produce the same `queryHash`.
</details>

<details>
<summary>4. How do you invalidate all filtered lists of a resource without invalidating detail views?</summary>

Call `queryClient.invalidateQueries({ queryKey: issueKeys.lists(workspaceId) })`. Because `lists()` is `['workspaces', wsId, 'issues', 'list']`, prefix matching hits all `list(...)` queries while skipping `['workspaces', wsId, 'issues', 'detail', id]`.
</details>

<details>
<summary>5. Why should multi-tenant apps include `workspaceId` or `userId` in the root key?</summary>

If the user switches workspaces without a full page reload, keys without `workspaceId` would serve the previous workspace's cached data until refetched.
</details>

<details>
<summary>6. What happens if you put an `ApiClient` instance or function inside a `queryKey`?</summary>

Functions and class instances are not JSON-serializable, breaking `hashKey` determinism and SSR `dehydrate()`. Only pass serializable primitives and plain objects.
</details>

<details>
<summary>7. How do you handle `undefined` vs omitted optional filter fields in keys?</summary>

Normalize filters in `domain/` (e.g., `search: filters.search?.trim() || undefined`) so empty strings and `undefined` map consistently.
</details>

<details>
<summary>8. Which architectural layer owns Query Key Factories?</summary>

`api/`. Key factories are cache-addressing contracts coupled to TanStack Query and `ApiClient` endpoints. `model/` consumes them; `ui/` never imports them.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Build a Hierarchical Key Factory for Comments</summary>

Create `commentKeys` with `all`, `byPost(postId)`, and `detail(commentId)` using `as const`.

```ts
export const commentKeys = {
  all: ['comments'] as const,
  byPost: (postId: string) => [...commentKeys.all, 'post', postId] as const,
  detail: (commentId: string) => [...commentKeys.all, 'detail', commentId] as const,
};
```
</details>

<details>
<summary>Exercise 2 (Easy): Add Multi-Tenant Isolation to `billingKeys`</summary>

Update a flat `['invoices']` key factory so every key is scoped by `orgId`.

```ts
export const billingKeys = {
  all: (orgId: string) => ['orgs', orgId, 'billing'] as const,
  invoices: (orgId: string, year: number) => [...billingKeys.all(orgId), 'invoices', { year }] as const,
  subscription: (orgId: string) => [...billingKeys.all(orgId), 'subscription'] as const,
};
```
</details>

<details>
<summary>Exercise 3 (Medium): Normalize Sort & Filter Params in `domain/`</summary>

Write a `normalizeProductFilters` function so `{ sort: 'price', q: '  hat ' }` and `{ q: 'hat', sort: 'price' }` produce identical keys.

```ts
export interface ProductFilters {
  sort?: 'price' | 'newest';
  q?: string;
}

export function normalizeProductFilters(f: ProductFilters) {
  return {
    sort: f.sort ?? 'newest',
    q: f.q?.trim().toLowerCase() || undefined,
  } as const;
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Targeted Invalidation vs Exact Invalidation</summary>

Write a `model/` helper that invalidates only the exact page `1` list vs all lists.

```ts
import type { QueryClient } from '@tanstack/react-query';
import { issueKeys } from '../api/issueKeys';

export async function refreshIssues(qc: QueryClient, wsId: string, onlyFirstPage: boolean) {
  if (onlyFirstPage) {
    await qc.invalidateQueries({
      queryKey: issueKeys.list(wsId, { status: 'open', page: 1 }),
      exact: true,
    });
    return;
  }
  await qc.invalidateQueries({ queryKey: issueKeys.lists(wsId) });
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Predicate Invalidation Across Multiple Features</summary>

Invalidate all `list` queries across every workspace when a global user preference (e.g., timezone) changes.

```ts
import type { QueryClient } from '@tanstack/react-query';

export function invalidateAllListsGlobally(queryClient: QueryClient) {
  return queryClient.invalidateQueries({
    predicate: (query) => query.queryKey.includes('list'),
  });
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Unit Test Key Prefix Guarantees</summary>

Write a Vitest test asserting that `issueKeys.details('ws-1')` does NOT match `issueKeys.list('ws-1', ...)`.

```ts
import { describe, expect, it } from 'vitest';
import { issueKeys } from './issueKeys';

describe('issueKeys isolation', () => {
  it('does not overlap details() prefix with list() keys', () => {
    const detailsPrefix = issueKeys.details('ws-1');
    const listKey = issueKeys.list('ws-1', { status: 'open', page: 1 });
    expect(listKey.slice(0, detailsPrefix.length)).not.toEqual(detailsPrefix);
  });
});
```
</details>

---

**Navigation:** [← Previous: SSR Hydration & Prefetching](./09-ssr-hydration-prefetching.md) | [Module Index](./README.md) | [Next: queryOptions & Type-Safe Reuse →](./11-queryoptions-and-type-safe-reuse.md)
