# Polling and Realtime with the Query Cache (`refetchInterval`, WebSocket/SSE)

- **Topic**: `12-server-state`
- **React version**: React 19.3 (TanStack Query v5.108)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, TanStack Query v5.108
- **Bundle / compiler notes**: WebSocket/SSE clients live behind a `RealtimeClient` interface in `api/`; subscriptions and `setQueryData` / `invalidateQueries` live in `model/`; `ui/` receives pure state props.

---

## 1. Concept Overview

Some server state changes without user-initiated mutations: background export jobs, live order statuses, chat messages, or stock/telemetry feeds. TanStack Query supports two complementary synchronization models:
1. **Polling (`refetchInterval`)**: Periodically re-runs `queryFn` (e.g., every 2 seconds) and can dynamically stop (`return false`) once a job reaches a terminal state (`'completed' | 'failed'`).
2. **Push-based Realtime (WebSocket / SSE)**: A persistent `RealtimeClient` pushes deltas or invalidation hints directly into `QueryClient` via `setQueryData` or `invalidateQueries`—turning TanStack Query into the single source of truth for both REST and realtime data.

```text
Polling:
  useQuery({ refetchInterval: (q) => q.state.data?.done ? false : 2000 })
     └── ticks every 2s while tab is visible ──▶ stops automatically when done!

WebSocket / SSE Push:
  RealtimeClient.subscribe(topic, event)
     ├── full payload delta? ──▶ queryClient.setQueryData(key, patch)
     └── lightweight ping?   ──▶ queryClient.invalidateQueries({ queryKey })
```

### When to Use
- **`refetchInterval`**: Short-lived async job polling (PDF export, payment confirmation) or low-frequency dashboards (every 30–60s).
- **WebSocket / SSE + Query Cache**: High-frequency updates, collaborative editing, or instant notifications where polling would waste bandwidth.

### When NOT to Use
- Do **not** store WebSocket messages in a separate Zustand store when the same entities are already fetched via TanStack Query—you will create split-brain state. Patch the Query Cache directly!

---

## 2. Key Mechanics & Architecture

1. **Dynamic `refetchInterval(query)`**:
   - In v5, `refetchInterval` receives the `Query` instance (`query.state.data`, `query.state.error`). Returning `false` stops polling cleanly; returning a number (ms) schedules the next tick.
   - By default, polling **pauses when the browser tab is hidden** (`refetchIntervalInBackground: false`), saving battery and server load.
2. **Realtime Cache Patching (`setQueryData` vs `invalidateQueries`)**:
   - **Event-carried state**: If the WebSocket message contains the updated `JobStatus`, patch via `queryClient.setQueryData(key, (old) => ...)` using a version/timestamp guard so out-of-order messages never regress newer state.
   - **Signal-only events**: If the SSE message only says `{ type: 'INVOICES_CHANGED' }`, call `queryClient.invalidateQueries({ queryKey: ['invoices'] })`.
3. **Dependency Inversion (`RealtimeClient` Port)**:
   - Wrap `WebSocket`, `EventSource`, or `socket.io-client` behind a `RealtimeClient` interface in `api/` so `model/` hooks can be unit-tested with an in-memory fake emitter.

### Technical Characteristics Table

| Characteristic | Behavior in TanStack Query v5.108 + React 19.3 |
| :--- | :--- |
| **Execution Phase** | `refetchInterval` timers run inside `QueryObserver`; WebSocket listeners register in `useEffect` inside `model/`. |
| **Batching Semantics** | Burst WebSocket updates in the same tick can be coalesced by `notifyManager` or throttled in `model/`. |
| **StrictMode Behavior** | `useEffect` cleanup unsubscribes from `RealtimeClient` on simulated unmount, preventing duplicate socket listeners. |
| **React Compiler Impact** | `RealtimeClient` subscriptions stay inside `useEffect` in `model/`, keeping render pure for React Compiler 1.0. |

---

## 3. Real-World Code Examples

### Layer 1: `domain/job.ts` (Pure Domain Rules + Version Guard)
```ts
export interface ExportJob {
  id: string;
  status: 'queued' | 'running' | 'completed' | 'failed';
  progress: number;
  updatedAt: number;
}

export function isTerminalJob(job: ExportJob | undefined): boolean {
  return job?.status === 'completed' || job?.status === 'failed';
}

export function applyJobUpdateIfNewer(
  current: ExportJob | undefined,
  incoming: ExportJob,
): ExportJob {
  if (!current || incoming.updatedAt >= current.updatedAt) {
    return incoming;
  }
  return current;
}
```

### Layer 2: `api/jobApi.ts` (`JobApiClient` + `RealtimeClient` Port)
```ts
import { queryOptions } from '@tanstack/react-query';
import type { ExportJob } from '../domain/job';

export interface JobApiClient {
  getJob(jobId: string, signal?: AbortSignal): Promise<ExportJob>;
}

export interface RealtimeClient {
  subscribeJob(jobId: string, onEvent: (job: ExportJob) => void): () => void;
}

export const jobKeys = {
  detail: (jobId: string) => ['jobs', jobId] as const,
};

export const jobQueryOptions = (api: JobApiClient, jobId: string) =>
  queryOptions({
    queryKey: jobKeys.detail(jobId),
    queryFn: ({ signal }) => api.getJob(jobId, signal),
  });
```

### Layer 3: `model/useJobMonitorViewModel.ts` (Polling + Optional Realtime Stream)
```tsx
import { useQuery, useQueryClient } from '@tanstack/react-query';
import { useEffect } from 'react';
import {
  jobKeys,
  jobQueryOptions,
  type JobApiClient,
  type RealtimeClient,
} from '../api/jobApi';
import { applyJobUpdateIfNewer, isTerminalJob, type ExportJob } from '../domain/job';

export function useJobMonitorViewModel(
  api: JobApiClient,
  realtime: RealtimeClient | null,
  jobId: string,
) {
  const queryClient = useQueryClient();

  const query = useQuery({
    ...jobQueryOptions(api, jobId),
    // Fallback polling when realtime is absent; stops automatically on terminal state
    refetchInterval: (q) => {
      if (realtime) return false;
      return isTerminalJob(q.state.data) ? false : 2_000;
    },
  });

  useEffect(() => {
    if (!realtime) return;
    return realtime.subscribeJob(jobId, (incoming) => {
      queryClient.setQueryData<ExportJob>(jobKeys.detail(jobId), (old) =>
        applyJobUpdateIfNewer(old, incoming),
      );
    });
  }, [realtime, jobId, queryClient]);

  return {
    job: query.data ?? null,
    isLoading: query.isPending,
    isLive: Boolean(realtime) && !isTerminalJob(query.data),
  };
}
```

### Layer 4: `ui/JobMonitorView.tsx` (Pure Presentational Component)
```tsx
import type { ExportJob } from '../domain/job';

export interface JobMonitorViewProps {
  job: ExportJob | null;
  isLoading: boolean;
  isLive: boolean;
}

export function JobMonitorView({ job, isLoading, isLive }: JobMonitorViewProps) {
  if (isLoading || !job) return <p role="status">Checking export status...</p>;

  return (
    <section aria-label="Export job status">
      <h2>Export {job.id}</h2>
      <p>
        Status: <strong>{job.status}</strong> ({job.progress}%)
        {isLive && <span> • Live</span>}
      </p>
      <progress value={job.progress} max={100} />
    </section>
  );
}
```

### Failure Mode & Fix: Unbounded `refetchInterval` Never Stopping
```ts
// ❌ BAD: Polls forever even after job completed or failed 404
useQuery({
  queryKey: ['jobs', jobId],
  queryFn: () => api.getJob(jobId),
  refetchInterval: 2_000,
});

// ✅ GOOD: Stop polling on terminal status or error
useQuery({
  queryKey: ['jobs', jobId],
  queryFn: () => api.getJob(jobId),
  refetchInterval: (q) => {
    if (q.state.status === 'error') return false;
    return isTerminalJob(q.state.data) ? false : 2_000;
  },
});
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Duplicating WebSocket data in Zustand alongside TanStack Query | Creates two out-of-sync sources of truth for the same entity. | Patch `queryClient.setQueryData` directly from the `RealtimeClient` listener. |
| Leaving `refetchInterval: 2000` active after job completion | Wastes network and battery indefinitely. | Return `false` from `refetchInterval(query)` when terminal or errored. |
| Calling `new WebSocket(...)` inside `ui/` components | Breaks testability, leaks sockets on re-render, and violates layer boundaries. | Put `RealtimeClient` in `api/` and subscribe in `model/` `useEffect`. |
| Ignoring out-of-order WebSocket messages | An older delayed message can overwrite newer state from a REST refetch. | Guard `setQueryData` with `incoming.updatedAt >= current.updatedAt` in `domain/`. |
| Calling `invalidateQueries` on every 50 ms ticker event | Floods the server with HTTP GETs on every socket tick. | Use `setQueryData` for high-frequency deltas; reserve `invalidateQueries` for coarse change notifications. |
| Setting `refetchIntervalInBackground: true` unnecessarily | Drains mobile battery and hits APIs for hidden background tabs. | Keep the default (`false`) unless the user explicitly monitors an active live feed. |

---

## 5. React Internals: Beneath the Abstraction

1. **`refetchInterval` scheduling**: `QueryObserver` stores a `setInterval` / timer tied to the observer's mount lifecycle and `focusManager.isFocused()`. When `refetchInterval(query)` returns `false`, `QueryObserver` clears the timer immediately.
2. **Single cache subscription**: Even if 5 `ui/` components display the same `ExportJob` (e.g., header badge + detail drawer), `useJobMonitorViewModel` / `setQueryData` updates the single `Query` in `QueryCache`, and all observers re-render in one batched `notifyManager` flush.

---

## 6. Performance, Bundling & React Compiler

- **Throttling bursty streams**: For 60 Hz WebSocket streams (e.g., live metrics), buffer incoming events in `model/` and flush to `queryClient.setQueryData` every 200–500 ms so React doesn't re-render 60 times per second.
- **Avoid `socket.io-react-hook`**: Use a thin `RealtimeClient` interface wrapping `WebSocket` / `EventSource` / `socket.io-client` in `api/`.

---

## 7. Accessibility (a11y) & Usability

- **Polite live updates**: Use `<progress value={job.progress} max={100} />` with an accessible label, and avoid `aria-live="assertive"` on rapid progress ticks (which interrupts screen readers). Announce only major milestones (`"Export completed"`).

---

## 8. Testing & Verification Patterns

### 1. `model/` Realtime Patch Test with Fake `RealtimeClient`
```tsx
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { act, renderHook, waitFor } from '@testing-library/react';
import type { ReactNode } from 'react';
import { describe, expect, it, vi } from 'vitest';
import type { RealtimeClient } from '../api/jobApi';
import type { ExportJob } from '../domain/job';
import { useJobMonitorViewModel } from './useJobMonitorViewModel';

describe('useJobMonitorViewModel', () => {
  it('patches cache when RealtimeClient emits a newer job update', async () => {
    let emit: ((job: ExportJob) => void) | undefined;
    const realtime: RealtimeClient = {
      subscribeJob: (_id, cb) => {
        emit = cb;
        return () => { emit = undefined; };
      },
    };
    const api = {
      getJob: vi.fn().mockResolvedValue({ id: 'j1', status: 'running', progress: 20, updatedAt: 100 }),
    };

    const qc = new QueryClient({ defaultOptions: { queries: { retry: false } } });
    const wrapper = ({ children }: { children: ReactNode }) => (
      <QueryClientProvider client={qc}>{children}</QueryClientProvider>
    );

    const { result } = renderHook(() => useJobMonitorViewModel(api, realtime, 'j1'), { wrapper });
    await waitFor(() => expect(result.current.job?.progress).toBe(20));

    act(() => {
      emit?.({ id: 'j1', status: 'completed', progress: 100, updatedAt: 200 });
    });

    expect(result.current.job?.status).toBe('completed');
    expect(result.current.isLive).toBe(false);
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React / Query Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **Query v4** | `refetchInterval: (data, query) => ...` (two arguments). | Changed in v5 to `refetchInterval: (query) => ...` (single `Query` argument). |
| **Query v5.0** | `refetchInterval(query)` accesses `query.state.data` and `query.state.status`. | Update two-arg callbacks `(data, query)` to `(query) => ... query.state.data`. |
| **React 19.3 + Query v5.108** | Clean `useEffect` subscription + `setQueryData` batching via `notifyManager`. | Wrap sockets behind `RealtimeClient` interface in `api/`. |

---

## 10. Security & Hardening

- **Validate WebSocket payloads**: Parse incoming WebSocket/SSE JSON with a `domain/` Zod schema before calling `queryClient.setQueryData` so malformed frames cannot corrupt the cache.
- **Authenticated SSE/WebSocket**: Use short-lived ticket tokens or same-origin `HttpOnly` cookies rather than putting long-lived JWTs in WebSocket URL query strings.

---

## 11. Real-World Case Study

**Scenario**: A CI/CD pipeline UI polled 12 running build logs every 1.5 seconds, generating 480 requests/minute per user.
- **Before**: Fixed `refetchInterval: 1500` ran even after builds finished and when tabs were backgrounded.
- **After**: `model/useBuildViewModel` switched to an SSE `RealtimeClient` patching `setQueryData` with `updatedAt` guards, with a dynamic `refetchInterval` fallback that stopped as soon as `status` became `'passed' | 'failed'`. API load dropped by 92%.

---

## 12. Interview Q&A

<details>
<summary>1. How did `refetchInterval`'s callback signature change in TanStack Query v5?</summary>

In v4 it was `(data, query) => number | false`. In v5 it takes a single `(query) => number | false` argument, where you read `query.state.data` and `query.state.status`.
</details>

<details>
<summary>2. What happens to `refetchInterval` when the user switches browser tabs?</summary>

By default (`refetchIntervalInBackground: false`), polling pauses while the tab is hidden and resumes when the user returns to the tab.
</details>

<details>
<summary>3. When should a WebSocket listener call `setQueryData` vs `invalidateQueries`?</summary>

Call `setQueryData` when the socket event carries the full or patchable entity payload (zero extra HTTP requests). Call `invalidateQueries` when the socket only sends a lightweight invalidation signal or when complex server sorting/filtering is required.
</details>

<details>
<summary>4. How do you prevent stale WebSocket messages from overwriting newer REST data?</summary>

Include a monotonic `version` or `updatedAt` timestamp on the entity and guard `setQueryData` in `domain/` so `incoming.updatedAt >= current.updatedAt`.
</details>

<details>
<summary>5. Why shouldn't you store WebSocket-updated server entities in Zustand if they are also fetched with `useQuery`?</summary>

Keeping the same server entity in both TanStack Query and Zustand creates split-brain synchronization bugs. Keeping it in `QueryCache` gives you one cache, automatic GC, and `staleTime` semantics.
</details>

<details>
<summary>6. How do you prevent React from re-rendering 60 times a second on a high-frequency socket?</summary>

Buffer incoming events in `model/` (e.g., via `requestAnimationFrame` or a 250 ms timer) and flush batched updates into `queryClient.setQueryData`.
</details>

<details>
<summary>7. Why should `WebSocket` / `EventSource` be hidden behind a `RealtimeClient` interface in `api/`?</summary>

It keeps transport details out of `model/` and `ui/`, and lets Vitest `renderHook` tests inject an in-memory fake emitter without mocking globals.
</details>

<details>
<summary>8. What happens if `realtime.subscribeJob` isn't unsubscribed in `useEffect` cleanup?</summary>

React 19 StrictMode double-mounts will register duplicate listeners, causing memory leaks and duplicate cache updates. Always return the unsubscribe function from `useEffect`.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Stop Polling on Terminal State</summary>

Write a `refetchInterval` callback that polls every 3s until `status === 'done'`.

```ts
const refetchInterval = (query: { state: { data?: { status: string } } }) =>
  query.state.data?.status === 'done' ? false : 3_000;
```
</details>

<details>
<summary>Exercise 2 (Easy): Pure Live Indicator in `ui/`</summary>

Render a pure `LiveBadge` component showing `"Live"` when `isLive` is true.

```tsx
export function LiveBadge({ isLive }: { isLive: boolean }) {
  return isLive ? <span aria-label="Live updates active">• Live</span> : null;
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Invalidation-Based SSE Listener in `model/`</summary>

Subscribe to an `EventSource`-like port and invalidate `['orders']` whenever an `'order-changed'` event arrives.

```tsx
import { useQueryClient } from '@tanstack/react-query';
import { useEffect } from 'react';

export function useOrdersRealtimeSync(subscribe: (cb: () => void) => () => void) {
  const qc = useQueryClient();
  useEffect(() => {
    return subscribe(() => void qc.invalidateQueries({ queryKey: ['orders'] }));
  }, [qc, subscribe]);
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Monotonic Version Guard for `setQueryData`</summary>

Write a pure `domain/` helper that only applies a socket patch if `incoming.version > current.version`.

```ts
export interface VersionedDoc { id: string; body: string; version: number }

export function mergeIfNewer(current: VersionedDoc | undefined, incoming: VersionedDoc): VersionedDoc {
  if (!current || incoming.version > current.version) return incoming;
  return current;
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Buffered Cache Flush for High-Frequency Events</summary>

Batch incoming messages every 200 ms before calling `setQueryData`.

```ts
import type { QueryClient } from '@tanstack/react-query';

export function createBufferedCacheWriter<T>(qc: QueryClient, queryKey: readonly unknown[], delayMs = 200) {
  let queue: T[] = [];
  let timer: ReturnType<typeof setTimeout> | null = null;
  return (item: T) => {
    queue.push(item);
    if (!timer) {
      timer = setTimeout(() => {
        const batch = queue;
        queue = [];
        timer = null;
        qc.setQueryData<T[]>(queryKey, (old = []) => [...old, ...batch]);
      }, delayMs);
    }
  };
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Test Polling Termination in Vitest</summary>

Verify with Vitest fake timers that `refetchInterval` stops calling `getJob` once `status` becomes `'completed'`.

```tsx
import { QueryClient, QueryClientProvider, useQuery } from '@tanstack/react-query';
import { renderHook, waitFor } from '@testing-library/react';
import type { ReactNode } from 'react';
import { expect, it, vi } from 'vitest';

it('stops polling once job is completed', async () => {
  const getJob = vi
    .fn()
    .mockResolvedValueOnce({ status: 'running' })
    .mockResolvedValueOnce({ status: 'completed' });
  const qc = new QueryClient();
  const wrapper = ({ children }: { children: ReactNode }) => (
    <QueryClientProvider client={qc}>{children}</QueryClientProvider>
  );

  const { result } = renderHook(
    () =>
      useQuery({
        queryKey: ['job'],
        queryFn: getJob,
        refetchInterval: (q) => (q.state.data?.status === 'completed' ? false : 50),
      }),
    { wrapper },
  );

  await waitFor(() => expect(result.current.data?.status).toBe('completed'));
  expect(getJob).toHaveBeenCalledTimes(2);
});
```
</details>

---

**Navigation:** [← Previous: Cancellation and AbortSignal](./18-cancellation-and-abortsignal.md) | [Module Index](./README.md) | [Next: Offline NetworkMode and Persistence →](./20-offline-networkmode-and-persistence.md)
