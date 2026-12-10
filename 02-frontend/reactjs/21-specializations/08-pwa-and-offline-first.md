# Progressive Web Apps (PWA) & Offline-First React

- **Topic**: `21-specializations`
- **React version**: React 19.3
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: `vite-plugin-pwa` generates a Workbox Service Worker at build time; Dexie (`dexie` + `dexie-react-hooks`) adds ~25 KB gzipped and should live strictly behind `api/` storage interfaces.

---

## 1. Concept Overview

Traditional SPAs fail when network connectivity drops. An **Offline-First PWA** treats the network as an enhancement rather than a prerequisite:

1. **Application Shell (`vite-plugin-pwa` / Workbox)**: Precaches HTML, JS, CSS, and fonts in Cache Storage so the app boots in <200 ms offline.
2. **Local-First Persistence (IndexedDB / Dexie)**: Reads and writes structured entities to local disk first, eliminating round-trip latency.
3. **Outbox Queue & Background Sync**: Offline mutations are queued with `synced: false` and flushed when connectivity returns.

```mermaid
sequenceDiagram
    participant UI as ui/: OfflineTaskListView
    participant Model as model/: useOfflineTasksViewModel
    participant Store as api/: TaskSyncStore (Dexie / Fake)
    participant SW as Service Worker (Workbox)
    UI->>Model: onCreateTask("Draft contract")
    Model->>Store: saveLocal({ synced: false })
    Store-->>Model: Instant local update
    Model-->>UI: Renders optimistic task
    SW->>Store: Connectivity restored -> flush outbox
```

In our layered architecture, **outbox schemas and conflict/merge rules live in `domain/`**, IndexedDB/Dexie and network sync live in `api/`, online/offline status lives in `state/`/`shared/dom-hooks`, and `ui/` components only render task items, sync badges, and emit `onCreateTask` / `onRetrySync`.

---

## 2. Key Mechanics & Architecture

| Workbox Strategy | Mechanism | Best For |
| :--- | :--- | :--- |
| **`CacheFirst`** | Serves Cache Storage; falls back to network | Hashed Vite JS/CSS bundles, fonts, static icons |
| **`NetworkFirst`** | Tries network (with timeout); falls back to cache | Fresh API reads that still need offline fallback |
| **`StaleWhileRevalidate`** | Serves cache immediately, updates in background | Avatars, reference catalogs, non-critical metadata |

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Service Worker runs in a separate worker thread; IndexedDB reads are asynchronous promises resolved in `model/` hooks. |
| **Batching Semantics** | `useSyncExternalStore` (for `navigator.onLine` / SW update events) and Dexie's `useLiveQuery` trigger synchronous React 19 state updates on DB writes. |
| **StrictMode Behavior** | Double-mounted `useEffect` listeners for `online`/`offline` or `BroadcastChannel` must unsubscribe cleanly in cleanup. |
| **React Compiler Impact** | Compiler 1.0 memoizes filtered task lists (`pendingCount`) and callback props (`onCreateTask`) passed to `ui/`. |

---

## 3. Real-World Code Examples

### 3.1 `domain/` — Task & Outbox Schema (No React)

```ts
// src/features/offline-tasks/domain/offlineTask.ts
import { z } from 'zod';

export const OfflineTaskSchema = z.object({
  id: z.string().min(1),
  title: z.string().min(1).max(120),
  completed: z.boolean(),
  synced: z.boolean(),
  updatedAt: z.number().int().nonnegative(),
});

export type OfflineTask = z.infer<typeof OfflineTaskSchema>;

export function countPendingSync(tasks: readonly OfflineTask[]): number {
  return tasks.filter((t) => !t.synced).length;
}
```

### 3.2 `api/` — `TaskSyncStore` Interface & In-Memory Fake

```ts
// src/features/offline-tasks/api/taskSyncStore.ts
import { OfflineTaskSchema, type OfflineTask } from '../domain/offlineTask';

export interface TaskSyncStore {
  listTasks(): Promise<OfflineTask[]>;
  upsertTask(task: OfflineTask): Promise<void>;
  flushPending(): Promise<number>;
}

export function createFakeTaskSyncStore(seed: OfflineTask[] = []): TaskSyncStore {
  let rows = [...seed];
  return {
    async listTasks() {
      return [...rows].sort((a, b) => b.updatedAt - a.updatedAt);
    },
    async upsertTask(task) {
      const valid = OfflineTaskSchema.parse(task);
      rows = [valid, ...rows.filter((r) => r.id !== valid.id)];
    },
    async flushPending() {
      let count = 0;
      rows = rows.map((r) => {
        if (!r.synced) {
          count += 1;
          return { ...r, synced: true };
        }
        return r;
      });
      return count;
    },
  };
}
```

### 3.3 `model/` — Connectivity Subscription (`useSyncExternalStore`) & View-Model

```ts
// src/features/offline-tasks/model/useOfflineTasksViewModel.ts
import { useEffect, useState, useSyncExternalStore } from 'react';
import type { TaskSyncStore } from '../api/taskSyncStore';
import { countPendingSync, type OfflineTask } from '../domain/offlineTask';

function subscribeOnline(cb: () => void) {
  window.addEventListener('online', cb);
  window.addEventListener('offline', cb);
  return () => {
    window.removeEventListener('online', cb);
    window.removeEventListener('offline', cb);
  };
}

export function useOfflineTasksViewModel(store: TaskSyncStore) {
  const isOnline = useSyncExternalStore(subscribeOnline, () => navigator.onLine, () => true);
  const [tasks, setTasks] = useState<OfflineTask[]>([]);

  const reload = async () => setTasks(await store.listTasks());

  useEffect(() => {
    void reload();
  }, [store]);

  useEffect(() => {
    if (isOnline) {
      void store.flushPending().then(reload);
    }
  }, [isOnline, store]);

  const createTask = async (title: string) => {
    await store.upsertTask({
      id: crypto.randomUUID(),
      title,
      completed: false,
      synced: isOnline,
      updatedAt: Date.now(),
    });
    await reload();
  };

  return {
    tasks,
    isOnline,
    pendingCount: countPendingSync(tasks),
    onCreateTask: createTask,
    onRetrySync: async () => {
      await store.flushPending();
      await reload();
    },
  };
}
```

### 3.4 `ui/` — Presentational Offline Task View (Props Only)

```tsx
// src/features/offline-tasks/ui/OfflineTaskListView.tsx
import { useState } from 'react';

export interface TaskRowProps {
  readonly id: string;
  readonly title: string;
  readonly synced: boolean;
}

interface OfflineTaskListViewProps {
  tasks: readonly TaskRowProps[];
  isOnline: boolean;
  pendingCount: number;
  onCreateTask: (title: string) => void;
  onRetrySync: () => void;
}

export function OfflineTaskListView({
  tasks,
  isOnline,
  pendingCount,
  onCreateTask,
  onRetrySync,
}: OfflineTaskListViewProps) {
  const [draft, setDraft] = useState('');

  return (
    <section className="mx-auto max-w-md rounded-xl border p-4" aria-label="Offline tasks">
      <div role="status" className="mb-3 flex items-center justify-between text-xs">
        <span>{isOnline ? 'Online' : 'Offline mode'}</span>
        {pendingCount > 0 && (
          <button type="button" onClick={onRetrySync} className="underline">
            Sync {pendingCount} pending
          </button>
        )}
      </div>

      <form
        onSubmit={(e) => {
          e.preventDefault();
          if (!draft.trim()) return;
          onCreateTask(draft.trim());
          setDraft('');
        }}
        className="mb-3 flex gap-2"
      >
        <input
          value={draft}
          onChange={(e) => setDraft(e.target.value)}
          placeholder="New task…"
          aria-label="Task title"
          className="flex-1 rounded border px-2 py-1 text-sm"
        />
        <button type="submit" className="rounded bg-blue-600 px-3 py-1 text-sm text-white">
          Add
        </button>
      </form>

      <ul className="space-y-1">
        {tasks.map((task) => (
          <li key={task.id} className="flex justify-between rounded border px-3 py-2 text-sm">
            <span>{task.title}</span>
            <span className="text-xs text-slate-500">{task.synced ? 'Synced' : 'Queued'}</span>
          </li>
        ))}
      </ul>
    </section>
  );
}
```

### 3.5 Vite 8 PWA Configuration (`vite.config.ts`)

```ts
// vite.config.ts
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';
import { VitePWA } from 'vite-plugin-pwa';

export default defineConfig({
  plugins: [
    react(),
    VitePWA({
      registerType: 'prompt',
      workbox: {
        runtimeCaching: [
          {
            urlPattern: /\/api\/v1\/.*/i,
            handler: 'NetworkFirst',
            options: { cacheName: 'api-cache', networkTimeoutSeconds: 3 },
          },
        ],
      },
    }),
  ],
});
```

```text
Output:
OfflineTask created while navigator.onLine === false -> synced: false, pendingCount: 1.
When 'online' event fires -> store.flushPending() marks item synced: true, pendingCount: 0.
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Using `registerType: 'autoUpdate'` with active form editors | `skipWaiting()` reloads or swaps SW mid-session, breaking lazy chunk hashes | Use `registerType: 'prompt'` and show an "Update ready — Reload" banner |
| Caching `POST`/`PUT` API mutations in Workbox `CacheFirst` | Cache API only supports `GET` requests reliably | Queue mutations in IndexedDB (`TaskSyncStore`) and replay via Background Sync |
| Reading `window.navigator.onLine` directly in JSX render | Causes SSR hydration mismatch & misses `online`/`offline` transitions | Subscribe via `useSyncExternalStore` with `() => true` server snapshot |
| Importing `db` (Dexie singleton) inside `ui/` components | Couples `ui/` to IndexedDB and breaks unit tests | Hide Dexie behind `TaskSyncStore` in `api/` and inject via `model/` |
| Precaching 50 MB of media assets in Workbox | Exhausts mobile browser storage quota and delays SW install | Precache only the app shell; runtime-cache media with `maxEntries` expiration |
| Treating `navigator.onLine === true` as guaranteed server reachability | Captive portals / flaky Wi-Fi report `onLine: true` with no internet | Use `NetworkFirst` with `networkTimeoutSeconds` and idempotent retry backoff |

---

## 5. React Internals: Beneath the Abstraction

React 19's `useSyncExternalStore(subscribe, getSnapshot, getServerSnapshot)` is the canonical way to bridge browser event sources (`navigator.onLine`, Service Worker `controllerchange`, or IndexedDB observers) into concurrent rendering. Unlike `useState` + `useEffect`, `useSyncExternalStore` guarantees **tear-free reads** during concurrent transitions and automatically uses `getServerSnapshot` during SSR hydration so client/server HTML never mismatches.

---

## 6. Performance, Bundling & React Compiler

- **Zero-network boot**: Pre-caching Vite's hashed `index.html` + entry chunks gives instant cold starts on repeat visits.
- **IndexedDB batching**: Batch bulk sync writes inside `db.transaction('rw', db.tasks, ...)` in `api/` rather than firing 500 individual `put()` calls.
- **React Compiler 1.0**: Automatically memoizes derived `pendingCount` and list rows when `isOnline` toggles.

---

## 7. Accessibility (a11y) & Usability

- **Live status announcements**: Use `role="status"` or `aria-live="polite"` on the online/offline banner and sync-update toast so screen readers announce connectivity changes without stealing focus.
- **Update prompt control**: Never force-reload a page unexpectedly (WCAG 2.2 `2.2.1` Timing Adjustable); offer a keyboard-focusable "Reload to update" button.

---

## 8. Testing & Verification Patterns

```ts
// src/features/offline-tasks/domain/offlineTask.test.ts
import { describe, it, expect } from 'vitest';
import { countPendingSync } from './offlineTask';

describe('countPendingSync', () => {
  it('counts unsynced tasks', () => {
    expect(
      countPendingSync([
        { id: '1', title: 'A', completed: false, synced: true, updatedAt: 1 },
        { id: '2', title: 'B', completed: false, synced: false, updatedAt: 2 },
      ]),
    ).toBe(1);
  });
});
```

```tsx
// src/features/offline-tasks/ui/OfflineTaskListView.test.tsx
import { render, screen, fireEvent } from '@testing-library/react';
import { describe, it, expect, vi } from 'vitest';
import { OfflineTaskListView } from './OfflineTaskListView';

describe('OfflineTaskListView', () => {
  it('emits onCreateTask with trimmed title and shows pending sync button', () => {
    const onCreateTask = vi.fn();
    const onRetrySync = vi.fn();
    render(
      <OfflineTaskListView
        tasks={[{ id: '1', title: 'Draft', synced: false }]}
        isOnline={false}
        pendingCount={1}
        onCreateTask={onCreateTask}
        onRetrySync={onRetrySync}
      />,
    );
    fireEvent.change(screen.getByLabelText('Task title'), { target: { value: '  Ship PWA  ' } });
    fireEvent.submit(screen.getByRole('button', { name: 'Add' }).closest('form')!);
    expect(onCreateTask).toHaveBeenCalledWith('Ship PWA');
    fireEvent.click(screen.getByRole('button', { name: 'Sync 1 pending' }));
    expect(onRetrySync).toHaveBeenCalledOnce();
  });
});
```

```text
Output:
 ✓ src/features/offline-tasks/domain/offlineTask.test.ts (1)
 ✓ src/features/offline-tasks/ui/OfflineTaskListView.test.tsx (1)
Test Files  2 passed (2)
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Manual `useState` + `useEffect` for `online`/`offline` listeners. | Prone to hydration mismatches in SSR. |
| **React 18** | `useSyncExternalStore` introduced for tear-free external subscriptions. | Replace manual `online` state with `useSyncExternalStore`. |
| **React 19.3** | React Compiler 1.0 + Vite 8 `vite-plugin-pwa` work seamlessly with `useSyncExternalStore`. | Prefer `registerType: 'prompt'` with a React-managed update toast. |

---

## 10. Security & Hardening

- **Sensitive data in Cache Storage / IndexedDB**: Never cache authenticated PII or bearer tokens in unencrypted Workbox caches on shared devices; clear IndexedDB and Cache Storage (`caches.keys()`) on user logout in `api/`.
- **HTTPS requirement**: Service Workers only register on `https://` (or `localhost` in dev) to prevent MITM poisoning of cached scripts.

---

## 11. Real-World Case Study

A field-inspection tablet app lost unsaved inspection forms whenever technicians entered basements. Wrapping IndexedDB behind `api/TaskSyncStore` (Dexie implementation in prod, in-memory fake in Vitest), subscribing to connectivity with `useSyncExternalStore` in `model/`, and rendering `ui/OfflineTaskListView` purely from props eliminated data loss and cut sync-bug regressions to zero.

---

## 12. Interview Q&A

<details>
<summary>1. Why is `registerType: 'prompt'` safer than `autoUpdate` for complex React SPAs?</summary>

With `autoUpdate`, a new Service Worker can take control mid-session and delete old hashed JS chunks from Cache Storage before the user navigates to a lazy-loaded route, causing `ChunkLoadError`. `prompt` lets the user trigger `updateServiceWorker(true)` cleanly.

</details>

<details>
<summary>2. Why use IndexedDB instead of `localStorage` for offline-first data?</summary>

`localStorage` is synchronous (blocks the main thread), string-only, and capped at ~5 MB. IndexedDB is asynchronous, supports structured objects/indexes, and scales to hundreds of megabytes.

</details>

<details>
<summary>3. When should you use `NetworkFirst` vs `CacheFirst` in Workbox?</summary>

Use `CacheFirst` for immutable content-hashed build assets (`main.abc123.js`). Use `NetworkFirst` (with `networkTimeoutSeconds`) for API `GET` endpoints where fresh data is preferred when online.

</details>

<details>
<summary>4. Why does `navigator.onLine === true` not guarantee API calls will succeed?</summary>

`navigator.onLine` only reports whether the device has a local network interface up; captive portals, DNS failures, or server outages still fail `fetch`. Always handle network timeouts and outbox retries.

</details>

<details>
<summary>5. How do you prevent React hydration mismatches with offline status?</summary>

Use `useSyncExternalStore(subscribeOnline, () => navigator.onLine, () => true)` so the server snapshot is deterministic (`true`) and React reconciles the live client value after hydration.

</details>

<details>
<summary>6. How do you handle logout in an offline-first PWA?</summary>

In `api/`, wipe all user-scoped IndexedDB tables and delete runtime API caches via `caches.delete('api-cache')` so the next user on the device cannot read cached responses.

</details>

<details>
<summary>7. How do you test offline sync logic in Vitest without a browser Service Worker?</summary>

Hide Dexie/IndexedDB behind a `TaskSyncStore` interface in `api/` and test `useOfflineTasksViewModel` with `createFakeTaskSyncStore()` in Vitest; verify actual SW caching in Playwright Chromium.

</details>

<details>
<summary>8. What is the outbox pattern in offline-first apps?</summary>

Local writes are persisted immediately to IndexedDB with `synced: false` (or a separate `outbox` table) and replayed idempotently to the server when connectivity returns.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Pure Domain Conflict Resolver</summary>

Write a pure `domain/` function `mergeLastWriteWins(local: OfflineTask, remote: OfflineTask): OfflineTask` that keeps whichever record has the newer `updatedAt`.

```ts
export function mergeLastWriteWins(local: { updatedAt: number }, remote: { updatedAt: number }) {
  return local.updatedAt >= remote.updatedAt ? local : remote;
}
```

</details>

<details>
<summary>Exercise 2 (Easy): Accessible SW Update Banner</summary>

Create a `ui/` `SwUpdateBannerView` that renders only when `needsRefresh` is true and invokes `onReload` / `onDismiss`.

```tsx
export function SwUpdateBannerView({ needsRefresh, onReload, onDismiss }: { needsRefresh: boolean; onReload: () => void; onDismiss: () => void }) {
  if (!needsRefresh) return null;
  return (
    <div role="status" className="flex items-center gap-3 rounded border bg-slate-900 p-3 text-white">
      <span>A new version is available.</span>
      <button type="button" onClick={onReload} className="underline">Reload</button>
      <button type="button" onClick={onDismiss}>Dismiss</button>
    </div>
  );
}
```

</details>

<details>
<summary>Exercise 3 (Medium): Logout Cache & IDB Cleanup</summary>

Write an `api/` helper `clearOfflineStorage(clearDb: () => Promise<void>)` that clears IndexedDB and deletes `'api-cache'` from Cache Storage.

```ts
export async function clearOfflineStorage(clearDb: () => Promise<void>): Promise<void> {
  await clearDb();
  if ('caches' in globalThis) {
    await caches.delete('api-cache');
  }
}
```

</details>

<details>
<summary>Exercise 4 (Medium): Idempotent Outbox Key</summary>

Ensure `createTask` in `useOfflineTasksViewModel` assigns a client-generated UUID (`crypto.randomUUID()`) so server retries with `Idempotency-Key` never create duplicate rows.

```ts
const idempotencyKey = crypto.randomUUID();
// Pass idempotencyKey as both task.id and the HTTP `Idempotency-Key` header in api/.
```

</details>

<details>
<summary>Exercise 5 (Hard): Exponential Backoff Outbox Flush</summary>

Implement `flushWithBackoff(fn: () => Promise<void>, maxRetries = 3)` in `api/` with capped jittered delay.

```ts
export async function flushWithBackoff(fn: () => Promise<void>, maxRetries = 3): Promise<void> {
  for (let attempt = 0; attempt <= maxRetries; attempt++) {
    try {
      await fn();
      return;
    } catch (err) {
      if (attempt === maxRetries) throw err;
      await new Promise((r) => setTimeout(r, 200 * 2 ** attempt));
    }
  }
}
```

</details>

<details>
<summary>Exercise 6 (Hard): View-Model Test Simulating Offline-to-Online Transition</summary>

In Vitest, mock `navigator.onLine` to `false`, create a task, assert `pendingCount === 1`, dispatch `new Event('online')` with `navigator.onLine = true`, and assert `pendingCount === 0`.

```ts
// Stub vi.spyOn(navigator, 'onLine', 'get').mockReturnValue(false), call result.current.onCreateTask('Offline note'),
// then flip mockReturnValue(true) and window.dispatchEvent(new Event('online')), waiting for pendingCount === 0.
```

</details>

---

**Navigation:** [← Previous: 07 — Rich Text Editing: Tiptap vs. Lexical](./07-rich-text-tiptap-lexical.md) | [Module Index](./README.md) | [Next: 09 — Real-Time Collaboration with CRDTs & Yjs →](./09-realtime-collaboration-crdt-yjs.md)
