# Server State Anti-Patterns

- **Topic**: `12-server-state`
- **React version**: React 19.3 (TanStack Query v5.108+)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Anti-patterns like copying `useQuery` data into `useState` via `useEffect` defeat React Compiler 1.0 memoization and trigger cascading double renders.

---

## 1. Concept Overview

Most bugs in TanStack Query applications are not caused by the library—they happen when developers fight its cache model by treating server state like local client state, passing unstable keys, or embedding `useQuery` directly inside `ui/` components.

```text
ANTI-PATTERN FLOW (Broken):
  API -> useQuery -> useEffect(setState) -> Zustand/useState -> ui/
                     ^ extra render, stale copy, broken background refetch!

CLEAN LAYERED FLOW:
  API -> QueryCache (single source of truth) -> model/ (use*ViewModel) -> ui/ (pure props)
```

Recognizing and eliminating these anti-patterns preserves a single source of truth for server data while keeping `ui/` components pure and `state/` (Zustand) strictly for client-only UI state.

---

## 2. Key Mechanics & Architecture

### Why Copying Server Data into `useState` or Zustand Breaks

When you write `useEffect(() => { if (data) setLocal(data); }, [data])`:
1. **Stale mirror**: Background refetches, window-focus updates, and `invalidateQueries` update the `QueryCache`, then require an extra render + effect tick to sync into `useState`/Zustand—or diverge permanently if someone mutates the local copy.
2. **Broken optimistic rollbacks**: Rolling back `QueryCache` in `onError` does not revert local `useState` if the user edited the mirror.
3. **Lost structural sharing**: TanStack Query preserves unchanged object references across refetches; copying into a new Zustand object breaks referential equality.

### Technical Characteristics Table

| Characteristic | Impact of Server-State Anti-Patterns |
| :--- | :--- |
| **Execution Phase** | `useEffect` state syncing forces a second synchronous/passive commit cycle after every fetch |
| **Batching Semantics** | Extra `setState` inside `useEffect` cannot be batched with the initial `useSyncExternalStore` render |
| **StrictMode Behavior** | Unstable `queryKey`s (e.g., `new Date()`) or missing `AbortSignal`s trigger duplicate requests under `<StrictMode>` |
| **React Compiler Impact** | Mutating cached arrays (`data.sort()`) or syncing via `useEffect` triggers `eslint-plugin-react-hooks` compiler diagnostics |

---

## 3. Real-World Code Examples

### Example 1 (Failure Mode & Fix): Copying `useQuery` Data into `useState` or Zustand

**Before (Anti-Pattern — Fat Component + Stale Mirror):**

```tsx
// BAD: ui/ProfileForm.tsx
import { useQuery } from '@tanstack/react-query';
import { useEffect, useState } from 'react';

export function ProfileForm({ userId }: { userId: string }) {
  const { data } = useQuery({
    queryKey: ['user', userId],
    queryFn: () => fetch(`/api/users/${userId}`).then((r) => r.json()),
  });

  // Anti-pattern: mirroring server data into useState!
  const [name, setName] = useState('');
  useEffect(() => {
    if (data?.name) setName(data.name);
  }, [data]);

  return <input value={name} onChange={(e) => setName(e.target.value)} />;
}
```

**Problems:**
1. `ui/` imports `useQuery` and `fetch`.
2. Background refetch overwrites the user's in-progress typing when `data` changes.
3. Extra render cycle on every mount.

**After (Layered — `api/` + `model/` + Pure `ui/`):**

```ts
// features/profile/api/profileApi.ts
import { queryOptions } from '@tanstack/react-query';

export interface UserProfile {
  id: string;
  name: string;
}

export interface ProfileApiClient {
  getProfile: (userId: string, signal?: AbortSignal) => Promise<UserProfile>;
}

export const profileQueries = {
  detail: (api: ProfileApiClient, userId: string) =>
    queryOptions({
      queryKey: ['users', 'profile', userId] as const,
      queryFn: ({ signal }) => api.getProfile(userId, signal),
    }),
};
```

```tsx
// features/profile/model/useProfileFormViewModel.ts
import { useQuery } from '@tanstack/react-query';
import { useState } from 'react';
import { profileQueries, type ProfileApiClient } from '../api/profileApi';

export function useProfileFormViewModel(api: ProfileApiClient, userId: string) {
  const query = useQuery(profileQueries.detail(api, userId));
  // Track ONLY the user's unsaved draft; fall back to server data!
  const [draftName, setDraftName] = useState<string | null>(null);

  return {
    isLoading: query.isPending,
    name: draftName ?? query.data?.name ?? '',
    onNameChange: (next: string) => setDraftName(next),
  };
}
```

```tsx
// features/profile/ui/ProfileFormView.tsx (Pure UI)
export interface ProfileFormViewProps {
  isLoading: boolean;
  name: string;
  onNameChange: (next: string) => void;
}

export function ProfileFormView({ isLoading, name, onNameChange }: ProfileFormViewProps) {
  if (isLoading) return <span role="status">Loading profile...</span>;
  return (
    <label>
      Display Name
      <input value={name} onChange={(e) => onNameChange(e.target.value)} />
    </label>
  );
}
```

### Example 2 (Edge Case): Unstable Query Keys & Missing Dependencies

```ts
// BAD: Unstable key spawns a new cache entry on every render
useQuery({
  queryKey: ['logs', new Date().toISOString()], // changes every millisecond!
  queryFn: () => api.getLogs(),
});

// BAD: Missing filter in queryKey causes stale data when `status` changes
useQuery({
  queryKey: ['orders'], // missing `status`!
  queryFn: () => api.getOrders(status),
});

// GOOD: Deterministic key including every variable used by queryFn
useQuery({
  queryKey: ['orders', { status }] as const,
  queryFn: () => api.getOrders(status),
});
```

### Example 3 (Failure Mode & Fix): Mutating Cached Data In-Place

```ts
// BAD: Array.prototype.sort mutates the cached array in QueryCache!
const sorted = query.data?.sort((a, b) => a.name.localeCompare(b.name));

// GOOD: Copy first (or use toSorted() in ES2023+ / domain helper)
const sorted = query.data ? [...query.data].sort((a, b) => a.name.localeCompare(b.name)) : [];
```

### Example 4 (Realistic): Over-Invalidation vs Targeted Key Prefixes

```ts
// BAD: Invalidates every single query in the entire app on a single comment edit
await queryClient.invalidateQueries();

// GOOD: Targets only comments for that specific post
await queryClient.invalidateQueries({ queryKey: ['posts', postId, 'comments'] });
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Syncing `useQuery` `data` into `useState` or Zustand via `useEffect` | Duplicates server state, causes stale copies and overwrite bugs | Read directly from `QueryCache` in `model/`; store only `draft` overrides in `useState` |
| Calling `useQuery` / `useMutation` directly in `ui/` components | Couples JSX to `QueryClient`, HTTP DTOs, and cache keys | Move queries to `model/use*ViewModel`; pass plain props to `ui/` |
| Omitting `queryFn` parameters from `queryKey` | TanStack Query treats keys as dependencies; missing params serve stale data | Include all `queryFn` inputs in a `queryKeys` factory in `api/` |
| Calling `data.sort()` or `data.reverse()` directly on `query.data` | Mutates the shared `QueryCache` reference in place | Use `[...data].sort(...)` or `data.toSorted(...)` in `domain/` / `model/` |
| Conditional hook calls (`if (id) useQuery(...)`) | Violates React's Rules of Hooks | Always call `useQuery({ ..., enabled: Boolean(id) })` |
| Using `queryClient.invalidateQueries()` with no filter | Refetches every active query in the application simultaneously | Invalidate hierarchical key prefixes (`['orders', 'list']`) |
| Disabling `refetchOnWindowFocus` globally to "stop extra fetches" | Hides missing `staleTime` configuration and leaves tabs stale | Set a sensible `staleTime` (e.g., `30_000`–`60_000` ms) per resource |

---

## 5. React Internals: Beneath the Abstraction

When you copy `query.data` into `useState` via `useEffect`:
1. **Render 1**: `useSyncExternalStore` delivers `query.data` to the Fiber; `useState` still holds the old value.
2. **Passive Effect**: React runs `useEffect` after paint and calls `setState(query.data)`.
3. **Render 2**: React schedules a second render pass for the same data update.
By contrast, deriving `draft ?? query.data` directly during render in `model/` computes the exact UI value in **Render 1** with zero extra effect or render pass, and React Compiler 1.0 can memoize the derived expression automatically.

---

## 6. Performance, Bundling & React Compiler

- **Eliminate cascade renders**: Removing `useEffect` state mirrors cuts render counts in half on every query resolution.
- **Structural sharing**: TanStack Query v5 runs structural sharing on JSON responses by default. Keeping `query.data` immutable in `QueryCache` preserves reference equality so React Compiler 1.0 skips re-rendering unchanged child rows.

---

## 7. Accessibility (a11y) & Usability

- **Avoid wiping user input**: The `useEffect(() => setName(data.name))` anti-pattern destroys a keyboard/screen-reader user's unsaved form input mid-typing whenever a background window-focus refetch completes. Using `draftName ?? query.data?.name` preserves user input without unexpected jumps.
- **Keep error boundaries non-destructive**: Returning `status: 'error'` to `ui/` lets users keep context and click a focusable `Retry` button (`role="alert"`).

---

## 8. Testing & Verification Patterns

```tsx
// Verify draft override does NOT get clobbered by background refetch
import { renderHook, act, waitFor } from '@testing-library/react';
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { describe, expect, it } from 'vitest';
import { useProfileFormViewModel } from './useProfileFormViewModel';

describe('useProfileFormViewModel', () => {
  it('preserves user draft when server data refetches', async () => {
    let serverName = 'Alice';
    const fakeApi = { getProfile: async () => ({ id: '1', name: serverName }) };
    const qc = new QueryClient({ defaultOptions: { queries: { retry: false } } });
    const wrapper = ({ children }: { children: React.ReactNode }) => (
      <QueryClientProvider client={qc}>{children}</QueryClientProvider>
    );

    const { result } = renderHook(() => useProfileFormViewModel(fakeApi, '1'), { wrapper });
    await waitFor(() => expect(result.current.name).toBe('Alice'));

    act(() => result.current.onNameChange('Alice (editing)'));
    serverName = 'Alice Updated';
    await act(async () => {
      await qc.invalidateQueries();
    });

    expect(result.current.name).toBe('Alice (editing)');
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| Version / Era | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **TanStack Query v4** | `onSuccess` in `useQuery` often abused to `setState` or update Zustand | Removed from `useQuery` in v5 specifically to stop state-syncing anti-patterns |
| **TanStack Query v5 + React 19** | `onSuccess` removed from `useQuery`; `eslint-plugin-react-hooks` flags `setState` in `useEffect` | Derive state during render in `model/` or use `QueryCache` global callbacks |

---

## 10. Security & Hardening

- **Never cache secrets in Zustand alongside server state**: Copying authenticated user payloads from `QueryCache` into persisted Zustand (`localStorage`) can accidentally persist sensitive PII or session metadata across logouts. Keep server state in memory (`QueryCache`) and call `queryClient.clear()` on logout.

---

## 11. Real-World Case Study

A CRM app stored fetched `leads` inside a Zustand store (`useLeadsStore.getState().setLeads(data)`) inside a `useEffect` because legacy components read from Zustand. Whenever a user opened two tabs or edited a lead, optimistic updates in TanStack Query conflicted with stale Zustand snapshots, causing deleted leads to reappear. Removing the `leads` array from Zustand, keeping Zustand strictly for `selectedFilterPanelOpen`, and reading `leads` from `useLeadsViewModel` eliminated all ghost-record bugs.

---

## 12. Interview Q&A

<details>
<summary>1. Why is copying `useQuery` data into `useState` via `useEffect` an anti-pattern?</summary>

It creates a second, disconnected copy of server state, triggers an extra render cycle after every fetch, breaks automatic background refetching/structural sharing, and can overwrite a user's unsaved form edits when a window-focus refetch completes.
</details>

<details>
<summary>2. How should you handle editable form fields initialized from `useQuery`?</summary>

Keep `useState` only for the local `draft` (initially `null` or initialized once via key/reset) and compute `draft ?? query.data?.field`, or pass `defaultValues` / `values` to React Hook Form in `model/` rather than syncing via `useEffect`.
</details>

<details>
<summary>3. Should server data ever be stored in Zustand?</summary>

No. Zustand is for client-only UI/session state (sidebar open, active modal, multi-step wizard draft). Server state belongs in TanStack Query's `QueryCache` so caching, deduplication, `staleTime`, and invalidation work automatically.
</details>

<details>
<summary>4. What happens if `queryFn` uses a filter variable that is missing from `queryKey`?</summary>

TanStack Query identifies cache entries solely by `queryKey`. If `filter` changes but `queryKey` stays `['items']`, TanStack Query returns the stale cached result for the previous filter instead of fetching the new one.
</details>

<details>
<summary>5. Why is `data.sort()` dangerous on `useQuery` results?</summary>

`Array.prototype.sort()` mutates the array in place—directly mutating the object stored inside `QueryCache`. This breaks React's immutability assumptions and structural sharing. Always clone first (`[...data].sort(...)` or `data.toSorted(...)`).
</details>

<details>
<summary>6. How do you conditionally run a query without breaking Rules of Hooks?</summary>

Always call `useQuery` unconditionally at the top level of your `model/` hook and pass `enabled: Boolean(id)` in the options object.
</details>

<details>
<summary>7. Why is calling `useQuery` directly in `ui/` components considered an anti-pattern?</summary>

It couples presentational markup to `QueryClientProvider`, network DTO shapes, and cache keys, preventing pure props-only unit testing and forcing `ui/` tests to spin up query clients and mocks.
</details>

<details>
<summary>8. What is the problem with calling `queryClient.invalidateQueries()` with no arguments?</summary>

It marks every query in the cache as stale and refetches all currently mounted queries simultaneously, causing unnecessary backend load. Always scope invalidation to a specific `queryKey` prefix.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Fix a Conditional `useQuery` Hook Violation</summary>

Refactor `if (userId) { const q = useQuery(...); }` to obey Rules of Hooks.

```ts
import { useQuery } from '@tanstack/react-query';

export function useUserEmail(userId: string | null, fetchUser: (id: string) => Promise<{ email: string }>) {
  return useQuery({
    queryKey: ['users', userId] as const,
    queryFn: () => fetchUser(userId!),
    enabled: Boolean(userId),
  });
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Fix In-Place Mutation of Cached Data</summary>

Fix a selector that mutates `query.data` with `.sort()`.

```ts
export function sortTasksByTitle<T extends { title: string }>(tasks: readonly T[] | undefined): T[] {
  if (!tasks) return [];
  return [...tasks].sort((a, b) => a.title.localeCompare(b.title));
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Replace a `useEffect` + Zustand Server-Data Mirror</summary>

Refactor a pattern that copies `useQuery` `items` into Zustand `useItemsStore` so Zustand only holds `selectedId: string | null`.

```ts
// state/useItemsUiStore.ts
import { create } from 'zustand';

export const useItemsUiStore = create<{
  selectedId: string | null;
  select: (id: string | null) => void;
}>((set) => ({
  selectedId: null,
  select: (selectedId) => set({ selectedId }),
}));

// model/useItemsViewModel.ts
import { useQuery } from '@tanstack/react-query';
import { useItemsUiStore } from '../state/useItemsUiStore';

export function useItemsViewModel(fetchItems: () => Promise<Array<{ id: string; name: string }>>) {
  const query = useQuery({ queryKey: ['items'] as const, queryFn: fetchItems });
  const selectedId = useItemsUiStore((s) => s.selectedId);
  const select = useItemsUiStore((s) => s.select);
  const items = query.data ?? [];

  return {
    items,
    selectedItem: items.find((i) => i.id === selectedId) ?? null,
    onSelect: select,
  };
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Stabilize an Unstable `queryKey`</summary>

Fix `queryKey: ['events', { from: new Date().setHours(0, 0, 0, 0) }]` so it doesn't recompute on every render or drift across timezones.

```ts
// domain/dateKey.ts
export function toUtcDayKey(date: Date): string {
  return date.toISOString().slice(0, 10); // e.g. "2026-12-09"
}

// api/eventKeys.ts
export const eventKeys = {
  byDay: (dayIso: string) => ['events', 'day', dayIso] as const,
};
```
</details>

<details>
<summary>Exercise 5 (Hard): Extract a Fat Component into `api/` + `model/` + `ui/`</summary>

Split a fat `<NotificationBell />` that calls `useQuery` and `useMutation` inside JSX into layered modules.

```tsx
// ui/NotificationBellView.tsx
export function NotificationBellView({ unreadCount, onMarkAllRead }: { unreadCount: number; onMarkAllRead: () => void }) {
  return (
    <button type="button" onClick={onMarkAllRead} aria-label={`Notifications (${unreadCount} unread)`}>
      Bell ({unreadCount})
    </button>
  );
}

// model/NotificationBellContainer.tsx
import { useMutation, useQuery, useQueryClient } from '@tanstack/react-query';
import { NotificationBellView } from '../ui/NotificationBellView';

export interface NotificationApi {
  getUnreadCount: () => Promise<number>;
  markAllRead: () => Promise<void>;
}

export function NotificationBellContainer({ api }: { api: NotificationApi }) {
  const qc = useQueryClient();
  const { data = 0 } = useQuery({ queryKey: ['notifications', 'unread'], queryFn: api.getUnreadCount });
  const markRead = useMutation({
    mutationFn: api.markAllRead,
    onSuccess: () => qc.invalidateQueries({ queryKey: ['notifications', 'unread'] }),
  });

  return <NotificationBellView unreadCount={data} onMarkAllRead={() => markRead.mutate()} />;
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Scope Invalidation After a Nested Resource Mutation</summary>

Given `orderKeys.all = ['orders']`, `orderKeys.list(f)`, and `orderKeys.detail(id)`, invalidate only the affected order detail and all order lists—without invalidating unrelated `['users']` queries.

```ts
await Promise.all([
  queryClient.invalidateQueries({ queryKey: ['orders', 'detail', orderId] }),
  queryClient.invalidateQueries({ queryKey: ['orders', 'list'] }),
]);
```
</details>

---

**Navigation:** [← Previous: Query Hooks Layering](./23-query-hooks-layering.md) | [Module Index](./README.md) | [Next: Migrating v4 to v5 →](./25-migrating-v4-to-v5.md)
