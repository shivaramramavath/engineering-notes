# Offline `networkMode` and Cache Persistence

- **Topic**: `12-server-state`
- **React version**: React 19.3 (TanStack Query v5.108, `@tanstack/react-query-persist-client`)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, TanStack Query v5.108
- **Bundle / compiler notes**: `StoragePort` interface and persister wiring live in `api/` / `app/`; `model/` exposes `isPaused` and `isOnline` booleans; `ui/` never accesses `localStorage`, `indexedDB`, or `navigator.onLine`.

---

## 1. Concept Overview

By default, TanStack Query assumes an internet connection (`networkMode: 'online'`). When the browser goes offline, queries and mutations pause (`fetchStatus: 'paused'`) rather than failing immediately, and automatically resume when connectivity returns.

For offline-capable apps (field-service tools, note-taking apps, PWAs), two capabilities work together:
1. **`networkMode` (`'online'` | `'always'` | `'offlineFirst'`)**: Controls whether queries/mutations pause or execute when `onlineManager.isOnline()` is `false`.
2. **Cache Persistence (`PersistQueryClientProvider`)**: Dehydrates `QueryCache` to a pluggable `StoragePort` (`localStorage` or `IndexedDB`) so cached data survives page reloads and offline launches.

```text
App Boot (Offline)
  ├── PersistQueryClientProvider restores dehydrated cache from StoragePort
  ├── Query has cached data + networkMode: 'offlineFirst'
  │     └── Renders cached data immediately; pauses background refetch
  └── User submits mutation while offline
        └── Paused in MutationCache ──▶ Resumed automatically when online!
```

### When to Use
- **`networkMode: 'offlineFirst'`**: Apps with Service Workers / HTTP caches or persisted `QueryCache` that should read cached data immediately and attempt one fetch.
- **`networkMode: 'always'`**: Local-only queries (reading from `IndexedDB`, Electron IPC, or `localhost` dev servers) that do not require internet access.
- **`PersistQueryClientProvider`**: When users need instant warm-start UX across reloads or offline read access.

### When NOT to Use
- Do **not** persist sensitive PII/auth tokens to `localStorage` without encryption or explicit `shouldDehydrateQuery` filtering.

---

## 2. Key Mechanics & Architecture

1. **`networkMode` Options**:
   - `'online'` (default): Does not fire `queryFn` when offline; sets `fetchStatus: 'paused'`.
   - `'always'`: Ignores `onlineManager`; always calls `queryFn` and retries normally.
   - `'offlineFirst'`: Fires `queryFn` *once* even if offline (allowing Service Worker / HTTP cache to respond), then pauses retries until online.
2. **Persistence & `gcTime` Alignment**:
   - `PersistQueryClientProvider` (`@tanstack/react-query-persist-client`) saves and restores dehydrated queries.
   - **Critical rule**: `QueryClient`'s `gcTime` must be **greater than or equal to** `persistOptions.maxAge` (e.g., both 24 hours). Otherwise, restored queries with a 5-minute `gcTime` are garbage-collected before they are even used!
3. **`buster` & `shouldDehydrateQuery`**:
   - Pass `buster: APP_BUILD_VERSION` (or schema version) so incompatible cached shapes from an older app release are automatically discarded on boot.
   - Use `dehydrateOptions.shouldDehydrateQuery` to persist only specific safe `queryKey`s.
4. **Resuming Paused Mutations**:
   - Call `queryClient.resumePausedMutations()` in `PersistQueryClientProvider`'s `onSuccess` callback after restoring the cache on reload.

### Technical Characteristics Table

| Characteristic | Behavior in TanStack Query v5.108 + React 19.3 |
| :--- | :--- |
| **Execution Phase** | `PersistQueryClientProvider` restores cache asynchronously (or synchronously) before/during initial render; `fetchStatus: 'paused'` pauses `Retryer`. |
| **Batching Semantics** | `onlineManager.setOnline(true)` unpauses all queued queries/mutations and batches state updates via `notifyManager`. |
| **StrictMode Behavior** | Persistence restoration is idempotent; `onlineManager` event listeners clean up properly. |
| **React Compiler Impact** | `isPaused` / `isOffline` booleans projected in `model/` are plain primitives, requiring zero manual memoization. |

---

## 3. Real-World Code Examples

### Layer 1: `domain/note.ts`
```ts
export interface OfflineNote {
  id: string;
  title: string;
  updatedAt: string;
}
```

### Layer 2: `api/storagePort.ts` & `api/notesPersistence.ts` (Replaceable `StoragePort`)
```ts
import type { PersistedClient, Persister } from '@tanstack/react-query-persist-client';
import { queryOptions } from '@tanstack/react-query';
import type { OfflineNote } from '../domain/note';

// Dependency-inverted StoragePort (can be backed by IndexedDB, localStorage, or in-memory fake)
export interface StoragePort {
  getItem(key: string): Promise<string | null>;
  setItem(key: string, value: string): Promise<void>;
  removeItem(key: string): Promise<void>;
}

export function createPortPersister(storage: StoragePort, key = 'APP_QUERY_CACHE'): Persister {
  return {
    persistClient: (client: PersistedClient) => storage.setItem(key, JSON.stringify(client)),
    restoreClient: async () => {
      const raw = await storage.getItem(key);
      return raw ? (JSON.parse(raw) as PersistedClient) : undefined;
    },
    removeClient: () => storage.removeItem(key),
  };
}

export interface NotesApiClient {
  listNotes(signal?: AbortSignal): Promise<OfflineNote[]>;
}

export const notesQueryOptions = (api: NotesApiClient) =>
  queryOptions({
    queryKey: ['notes', 'offline-capable'] as const,
    queryFn: ({ signal }) => api.listNotes(signal),
    networkMode: 'offlineFirst',
    staleTime: 60_000,
    gcTime: 24 * 60 * 60 * 1000, // Must be >= persister maxAge
  });
```

### Layer 3: `model/useOfflineNotesViewModel.ts`
```tsx
import { onlineManager, useQuery } from '@tanstack/react-query';
import { useSyncExternalStore } from 'react';
import { notesQueryOptions, type NotesApiClient } from '../api/notesPersistence';

function subscribeOnline(cb: () => void) {
  return onlineManager.subscribe(cb);
}

export function useOfflineNotesViewModel(api: NotesApiClient) {
  const isOnline = useSyncExternalStore(
    subscribeOnline,
    () => onlineManager.isOnline(),
    () => true,
  );
  const query = useQuery(notesQueryOptions(api));

  return {
    notes: query.data ?? [],
    isLoading: query.isPending && query.fetchStatus !== 'paused',
    isPausedOffline: query.fetchStatus === 'paused',
    isOnline,
    onRetry: () => void query.refetch(),
  };
}
```

### Layer 4: `ui/OfflineNotesView.tsx` (Pure Presentational Component)
```tsx
import type { OfflineNote } from '../domain/note';

export interface OfflineNotesViewProps {
  notes: OfflineNote[];
  isLoading: boolean;
  isPausedOffline: boolean;
  isOnline: boolean;
  onRetry: () => void;
}

export function OfflineNotesView({
  notes,
  isLoading,
  isPausedOffline,
  isOnline,
  onRetry,
}: OfflineNotesViewProps) {
  return (
    <section aria-label="Notes">
      {!isOnline && (
        <p role="status">Offline mode — showing cached notes.</p>
      )}
      {isPausedOffline && (
        <p role="status">
          Sync paused until connection returns.{' '}
          <button type="button" onClick={onRetry}>Retry now</button>
        </p>
      )}
      {isLoading ? (
        <p role="status">Loading notes...</p>
      ) : (
        <ul>
          {notes.map((n) => (
            <li key={n.id}>{n.title}</li>
          ))}
        </ul>
      )}
    </section>
  );
}
```

### Failure Mode & Fix: `gcTime` Shorter Than `maxAge`
```ts
// ❌ BAD: Default gcTime is 5 minutes, but maxAge is 24 hours.
// Restored queries older than 5 minutes are immediately garbage-collected!
const badClient = new QueryClient();

// ✅ GOOD: Match gcTime >= maxAge (24 hours) and use a buster for schema changes
const goodClient = new QueryClient({
  defaultOptions: {
    queries: {
      gcTime: 1000 * 60 * 60 * 24,
    },
  },
});
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Persisting cache without raising `gcTime` | Default `gcTime` (5 min) purges restored entries older than 5 minutes. | Set `gcTime >= maxAge` (e.g., 24 hours). |
| Checking only `isPending` when offline | A paused initial query has `status: 'pending'` and `fetchStatus: 'paused'`, showing a spinner forever. | Check `isPausedOffline: query.fetchStatus === 'paused'` and render an offline message. |
| Persisting every query including auth/PII | Leaks sensitive data into `localStorage`/`IndexedDB`. | Filter via `dehydrateOptions.shouldDehydrateQuery` and `queryClient.clear()` on logout. |
| Forgetting `buster` on `PersistQueryClientProvider` | Old persisted DTO shapes crash the new app version after deployment. | Pass `buster: import.meta.env.VITE_APP_VERSION` (or schema version). |
| Importing `localStorage` or `onlineManager` inside `ui/` | Violates layer boundaries and breaks SSR/props-only unit tests. | Wrap storage in `StoragePort` (`api/`) and expose `isOnline`/`isPausedOffline` from `model/`. |
| Using `networkMode: 'online'` for local IndexedDB/Tauri queries | Local queries pause unnecessarily when Wi-Fi is off. | Set `networkMode: 'always'` for local-only data sources. |

---

## 5. React Internals: Beneath the Abstraction

1. **`onlineManager`**: Subscribes to `window` `'online'` / `'offline'` events (replaceable via `onlineManager.setEventListener`). When offline, `Retryer` checks `canFetch(networkMode)` and transitions `query.state.fetchStatus` to `'paused'` instead of rejecting.
2. **`PersistQueryClientProvider`**: Subscribes to `QueryCache` and `MutationCache` changes, throttling writes to `persister.persistClient(...)` (default `throttleTime: 1000` ms) so rapid cache updates don't thrash disk I/O.

---

## 6. Performance, Bundling & React Compiler

- **Async storage (`IndexedDB`) vs `localStorage`**: `localStorage` is synchronous and blocks the main thread on large JSON payloads (> 1–2 MB). Use an async `StoragePort` backed by `idb-keyval` / `IndexedDB` for large caches.
- **Throttled persistence**: Keep `throttleTime: 1000` (or higher) so high-frequency `setQueryData` calls don't serialize the whole cache on every tick.

---

## 7. Accessibility (a11y) & Usability

- **Clear offline status**: Use a polite `role="status"` banner (`"Offline mode — showing cached notes"`) so screen reader users understand why data may be stale or why a mutation is queued.
- **Never trap users in an infinite spinner**: Always handle `fetchStatus === 'paused'` in `ui/` so users see actionable offline feedback instead of a frozen loading skeleton.

---

## 8. Testing & Verification Patterns

### 1. `api/` `StoragePort` Persister Test
```ts
import { describe, expect, it } from 'vitest';
import { createPortPersister, type StoragePort } from './storagePort';

describe('createPortPersister', () => {
  it('persists and restores dehydrated client through StoragePort', async () => {
    const memory = new Map<string, string>();
    const port: StoragePort = {
      getItem: async (k) => memory.get(k) ?? null,
      setItem: async (k, v) => { memory.set(k, v); },
      removeItem: async (k) => { memory.delete(k); },
    };

    const persister = createPortPersister(port);
    const sample = { timestamp: 123, buster: 'v1', clientState: { queries: [], mutations: [] } };
    await persister.persistClient(sample);
    await expect(persister.restoreClient()).resolves.toEqual(sample);
  });
});
```

### 2. `model/` Offline Pause & Resume Test
```tsx
import { onlineManager, QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { act, renderHook, waitFor } from '@testing-library/react';
import type { ReactNode } from 'react';
import { afterEach, describe, expect, it, vi } from 'vitest';
import { useOfflineNotesViewModel } from './useOfflineNotesViewModel';

describe('useOfflineNotesViewModel', () => {
  afterEach(() => {
    onlineManager.setOnline(true);
  });

  it('pauses when offline and resumes fetch when back online', async () => {
    onlineManager.setOnline(false);
    const listNotes = vi.fn().mockResolvedValue([{ id: '1', title: 'Field Note', updatedAt: '2026-12-01' }]);
    const qc = new QueryClient({ defaultOptions: { queries: { retry: false } } });
    const wrapper = ({ children }: { children: ReactNode }) => (
      <QueryClientProvider client={qc}>{children}</QueryClientProvider>
    );

    const { result } = renderHook(() => useOfflineNotesViewModel({ listNotes }), { wrapper });
    expect(result.current.isOnline).toBe(false);

    act(() => {
      onlineManager.setOnline(true);
    });

    await waitFor(() => expect(result.current.notes).toHaveLength(1));
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React / Query Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **Query v4** | `cacheTime` had to match `maxAge`; `networkMode` introduced in v4. | Rename `cacheTime` to `gcTime` when upgrading to v5. |
| **Query v5.0** | `gcTime` replaces `cacheTime`; `fetchStatus: 'paused'` and `PersistQueryClientProvider` stabilized. | Ensure `gcTime >= maxAge` on `QueryClient` and `queryOptions`. |
| **React 19.3 + Query v5.108** | `useSyncExternalStore` with `onlineManager.subscribe` works cleanly in concurrent rendering. | Wrap storage behind `StoragePort` in `api/` and pass `isOnline` to `ui/`. |

---

## 10. Security & Hardening

- **Selective dehydration**: Use `dehydrateOptions.shouldDehydrateQuery: (query) => query.queryKey[0] !== 'secrets'` to prevent persisting sensitive endpoints.
- **Logout wipe**: Call `await persister.removeClient()` alongside `queryClient.clear()` during sign-out so the next user on the device cannot read persisted cache.

---

## 11. Real-World Case Study

**Scenario**: A field-inspection PWA failed in underground garages—users saw endless loading spinners and lost form edits when closing the tab.
- **Before**: Default `networkMode: 'online'` with no persistence; offline launch showed empty screens.
- **After**: `PersistQueryClientProvider` + an IndexedDB `StoragePort` restored inspection checklists (`gcTime: 24h`, `buster: BUILD_HASH`), `networkMode: 'offlineFirst'` served cached data immediately, and `resumePausedMutations()` synced queued inspections when technicians regained signal.

---

## 12. Interview Q&A

<details>
<summary>1. What are the three `networkMode` values in TanStack Query v5?</summary>

`'online'` (default: pauses queries/mutations when offline), `'always'` (ignores network status, ideal for local IndexedDB/IPC), and `'offlineFirst'` (runs `queryFn` once to allow Service Worker/HTTP cache hits, then pauses retries).
</details>

<details>
<summary>2. Why does a persisted query disappear on reload if you forget to configure `gcTime`?</summary>

The default `gcTime` is 5 minutes. When `PersistQueryClientProvider` restores a query that is older than 5 minutes, TanStack Query immediately garbage-collects it unless `gcTime` is set >= `maxAge` (e.g., 24 hours).
</details>

<details>
<summary>3. What is the purpose of the `buster` option in `PersistQueryClientProvider`?</summary>

`buster` (e.g., app version or schema hash) invalidates and discards persisted caches from older app builds whose data shapes may be incompatible with the current code.
</details>

<details>
<summary>4. How do you distinguish a loading query from an offline-paused query?</summary>

Check `query.fetchStatus === 'paused'`. A paused initial query has `status: 'pending'` and `fetchStatus: 'paused'`, whereas an actively loading query has `fetchStatus: 'fetching'`.
</details>

<details>
<summary>5. Why prefer an async `IndexedDB` `StoragePort` over `localStorage` for cache persistence?</summary>

`localStorage` is synchronous, limited to ~5 MB, and blocks the main thread during `JSON.stringify`/`JSON.parse`. `IndexedDB` is asynchronous and handles larger caches without jank.
</details>

<details>
<summary>6. How do you prevent sensitive queries from being written to persistent storage?</summary>

Configure `dehydrateOptions.shouldDehydrateQuery` on `PersistQueryClientProvider` to return `false` for sensitive `queryKey` prefixes, and call `persister.removeClient()` on logout.
</details>

<details>
<summary>7. How do paused offline mutations resume after a full page reload?</summary>

Persist mutations alongside queries (default in `dehydrateOptions`) and call `queryClient.resumePausedMutations()` inside `PersistQueryClientProvider`'s `onSuccess` callback.
</details>

<details>
<summary>8. How can you test offline behavior in Vitest without disconnecting the machine's network?</summary>

Call `onlineManager.setOnline(false)` in your Vitest test and reset it to `true` in `afterEach`.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Configure `offlineFirst` with Matching `gcTime`</summary>

Define `queryOptions` that work offline-first and survive 24 hours in persisted cache.

```ts
import { queryOptions } from '@tanstack/react-query';

export const catalogOptions = (fetchCatalog: () => Promise<string[]>) =>
  queryOptions({
    queryKey: ['catalog'] as const,
    queryFn: fetchCatalog,
    networkMode: 'offlineFirst',
    gcTime: 1000 * 60 * 60 * 24,
  });
```
</details>

<details>
<summary>Exercise 2 (Easy): Offline Banner in Pure `ui/`</summary>

Render an accessible offline notice without importing `onlineManager`.

```tsx
export function ConnectionBanner({ isOnline }: { isOnline: boolean }) {
  if (isOnline) return null;
  return <div role="status">You are offline. Changes will sync when reconnected.</div>;
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Exclude Sensitive Keys from Persistence</summary>

Write a `shouldDehydrateQuery` predicate that persists `['public', ...]` queries but skips `['auth', ...]`.

```ts
import type { Query } from '@tanstack/react-query';

export function shouldPersistQuery(query: Query): boolean {
  return query.state.status === 'success' && query.queryKey[0] !== 'auth';
}
```
</details>

<details>
<summary>Exercise 4 (Medium): `useIsOnline` Hook Using `useSyncExternalStore`</summary>

Subscribe to TanStack Query's `onlineManager` in `model/` using `useSyncExternalStore`.

```ts
import { onlineManager } from '@tanstack/react-query';
import { useSyncExternalStore } from 'react';

export function useIsOnline(): boolean {
  return useSyncExternalStore(
    (cb) => onlineManager.subscribe(cb),
    () => onlineManager.isOnline(),
    () => true,
  );
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Resume Paused Mutations After Cache Restoration</summary>

Wire `PersistQueryClientProvider` `onSuccess` to resume any persisted offline mutations.

```tsx
import type { QueryClient } from '@tanstack/react-query';
import { PersistQueryClientProvider, type Persister } from '@tanstack/react-query-persist-client';
import type { ReactNode } from 'react';

export function AppQueryProvider({
  client,
  persister,
  children,
}: {
  client: QueryClient;
  persister: Persister;
  children: ReactNode;
}) {
  return (
    <PersistQueryClientProvider
      client={client}
      persistOptions={{ persister, maxAge: 1000 * 60 * 60 * 24, buster: 'v1' }}
      onSuccess={() => {
        void client.resumePausedMutations();
      }}
    >
      {children}
    </PersistQueryClientProvider>
  );
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Test `StoragePort` Logout Cleanup</summary>

Verify that calling `removeClient()` clears persisted cache data from an in-memory `StoragePort`.

```ts
import { expect, it } from 'vitest';
import { createPortPersister, type StoragePort } from './storagePort';

it('removes persisted cache on logout', async () => {
  const store = new Map<string, string>();
  const port: StoragePort = {
    getItem: async (k) => store.get(k) ?? null,
    setItem: async (k, v) => { store.set(k, v); },
    removeItem: async (k) => { store.delete(k); },
  };
  const persister = createPortPersister(port);
  await persister.persistClient({ timestamp: 1, buster: 'v1', clientState: { queries: [], mutations: [] } });
  await persister.removeClient();
  await expect(persister.restoreClient()).resolves.toBeUndefined();
});
```
</details>

---

**Navigation:** [← Previous: Polling and Realtime with the Query Cache](./19-polling-and-realtime-with-the-query-cache.md) | [Module Index](./README.md) | [Next: DevTools and Debugging →](./21-devtools-and-debugging.md)
