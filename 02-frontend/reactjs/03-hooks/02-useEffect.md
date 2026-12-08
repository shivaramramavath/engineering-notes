# useEffect

- **Topic**: `03-hooks`
- **React version**: React 19+ (React 19.2 adds stable `useEffectEvent` for non-reactive Effect Events)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: React Compiler 1.0 auto-memoizes dependencies passed to `useEffect` (preventing spurious re-runs from object/callback identity churn), though it cannot change when an Effect itself runs.

---

## 1. Concept Overview

`useEffect` synchronizes a React component with an **external system** (network subscriptions, browser APIs, WebSockets, third-party DOM widgets) **after** React commits the DOM and the browser paints. It is **not** a lifecycle hook for reacting to user clicks or deriving state.

```mermaid
flowchart LR
  R["Render (Pure)"] --> C["Commit to DOM"]
  C --> P["Browser Paint"]
  P --> CL["Previous Cleanup()"]
  CL --> S["New Setup()"]
```

In our layered architecture:
- **`ui/`**: **Avoid `useEffect` for business/data logic.** Only neutral DOM-behavior hooks from `shared/dom-hooks/` (e.g., `useResizeObserver`, `useInView`) or purely visual DOM focus/measurement belong here.
- **`model/`**: Owns synchronization Effects (e.g., analytics page-view logging, WebSocket subscriptions via `api/`, `document.title` sync) and data fetching via TanStack Query (`useQuery` in `model/` + `queryOptions` in `api/`).
- **`domain/`**: Pure TypeScript — zero Effects.

---

## 2. Key Mechanics & Architecture

1. **Setup & Cleanup Lifecycle:**
   - **Mount:** `setup()` runs after paint.
   - **Dependency Change:** `cleanup()` runs with **previous** closure values, then `setup()` runs with **new** values.
   - **Unmount:** `cleanup()` runs one final time.
2. **Dependency Array Semantics:**
   - `[a, b]`: Re-runs when `Object.is(prev, next)` is `false` for any listed dependency.
   - `[]`: Runs once on mount, cleans up on unmount (no reactive values read inside).
   - *Omitted*: Runs after **every** render (rarely intentional).
3. **Reactive Values Rule:** Every prop, state, or component-body variable read inside `useEffect` is a **reactive value** and must be declared in the dependency array (`react-hooks/exhaustive-deps`).
4. **Separating Events from Effects (`useEffectEvent`, React 19.2+):** When an Effect needs the latest value (e.g., `theme` for analytics) without reconnecting when `theme` changes, extract that logic into [`useEffectEvent`](./19-useEffectEvent.md).

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Passive Effect phase (asynchronously **after** browser paint) |
| **Batching Semantics** | State updates inside `useEffect` are batched and trigger a subsequent render pass |
| **StrictMode Behavior** | Runs `setup -> cleanup -> setup` once on mount in dev to verify cleanup symmetry |
| **React Compiler Impact** | Stabilizes object/function dependencies automatically, reducing accidental Effect re-runs |

---

## 3. Real-World Code Examples

### Basic: Browser Event Subscription with Cleanup

```tsx
// shared/dom-hooks/useWindowWidth.ts
import { useEffect, useState } from 'react';

export function useWindowWidth(): number {
  const [width, setWidth] = useState(() =>
    typeof window !== 'undefined' ? window.innerWidth : 1024
  );

  useEffect(() => {
    const onResize = () => setWidth(window.innerWidth);
    window.addEventListener('resize', onResize);
    return () => window.removeEventListener('resize', onResize);
  }, []);

  return width;
}
```

### Realistic: Layered Chat Sync + React 19.2 `useEffectEvent` (`api/` + `model/` + `ui/`)

```ts
// features/chat/api/chatClient.ts
export interface ChatConnection {
  connect(): void;
  disconnect(): void;
}
export type CreateChatConnection = (roomId: string) => ChatConnection;
```

```ts
// features/chat/model/useChatRoomViewModel.ts
import { useEffect, useEffectEvent, useState } from 'react';
import type { CreateChatConnection } from '../api/chatClient';

export function useChatRoomViewModel(
  roomId: string,
  theme: 'light' | 'dark',
  createConnection: CreateChatConnection,
  onNotify: (msg: string) => void
) {
  const [connected, setConnected] = useState(false);

  // React 19.2 useEffectEvent: reads latest `theme` & `onNotify` without reconnecting!
  const onConnected = useEffectEvent((id: string) => {
    onNotify(`Connected to ${id} (${theme})`);
  });

  useEffect(() => {
    const conn = createConnection(roomId);
    conn.connect();
    setConnected(true);
    onConnected(roomId);

    return () => {
      conn.disconnect();
      setConnected(false);
    };
  }, [roomId, createConnection]);

  return { roomId, connected };
}
```

```tsx
// features/chat/ui/ChatStatusView.tsx (UI only — zero useEffect)
export function ChatStatusView({ roomId, connected }: { roomId: string; connected: boolean }) {
  return <p role="status">{roomId}: {connected ? 'Connected' : 'Disconnected'}</p>;
}
```

### Edge Case: Race-Safe Fetch with `AbortController`

```tsx
useEffect(() => {
  const controller = new AbortController();
  fetch(`/api/search?q=${encodeURIComponent(query)}`, { signal: controller.signal })
    .then((res) => res.json())
    .then((data) => setResults(data))
    .catch((err) => {
      if (err.name !== 'AbortError') setError(err.message);
    });
  return () => controller.abort();
}, [query]);
```

For production apps, prefer TanStack Query in `model/` + `api/` rather than hand-rolled `useEffect` fetching.

### Failure Mode & Fix: Unstable Object Dependency

```tsx
// ❌ Reconnects on EVERY render because `options` is a new object reference
const options = { serverUrl, roomId };
useEffect(() => {
  const c = connect(options);
  return () => c.disconnect();
}, [options]);

// ✅ Construct the object inside the Effect and depend on primitives
useEffect(() => {
  const c = connect({ serverUrl, roomId });
  return () => c.disconnect();
}, [serverUrl, roomId]);
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Passing `async () => {}` directly to `useEffect` | Async function returns a `Promise`, not a cleanup function | Define an inner `async function load()` and invoke it inside |
| Suppressing `react-hooks/exhaustive-deps` | Causes stale closures over old props/state | Declare all reactive values or extract `useEffectEvent` |
| Missing cleanup for listeners/timers | Memory leaks and duplicate handlers after StrictMode remount | Always return `() => cleanup()` |
| Fetching in `useEffect` without `AbortController` / `ignore` | Out-of-order responses overwrite newer results | Abort in cleanup or use TanStack Query in `model/` |
| Using `useEffect` to derive state or handle button clicks | Causes extra render pass and cascading bugs | Compute during render or put logic in event handlers |
| Putting `fetch()` / API `useEffect` inside `ui/` components | Violates layer boundaries; makes UI untestable without mocks | Move Effects to `model/` view-models; pass props to `ui/` |

---

## 5. React Internals: Beneath the Abstraction

Effects are stored on the Fiber's `updateQueue` as a circular list of `Effect` nodes (`{ tag, create, destroy, deps, next }`). During the **Commit** phase, React updates the DOM synchronously and schedules `flushPassiveEffects` via the Scheduler **after** the browser paints. On each flush, React runs all `destroy()` cleanups across the tree before running any new `create()` setups, ensuring no two Effect instances overlap.

---

## 6. Performance, Bundling & React Compiler

- **Non-Blocking Paint:** Because `useEffect` runs after paint, heavy subscriptions don't delay initial frame presentation. (For synchronous pre-paint DOM measurements, use [`useLayoutEffect`](./08-useLayoutEffect.md).)
- **React Compiler 1.0:** Automatically memoizes objects and callbacks created in the component body, eliminating many accidental Effect re-runs caused by unstable references.
- **Avoid Cascading Effects:** Every `setState` inside `useEffect` forces a second render + commit cycle; eliminating unnecessary Effects ([`03-you-might-not-need-an-effect.md`](./03-you-might-not-need-an-effect.md)) is one of the highest-impact performance wins.

---

## 7. Accessibility (a11y) & Usability

- Use `useEffect` in `shared/dom-hooks/` only when synchronizing external browser focus or `document.title` on route transitions (helpful for screen reader navigation announcements).
- Never trap focus inside a `useEffect` without restoring focus to the trigger element in the cleanup function when a modal/dialog closes.

---

## 8. Testing & Verification Patterns

Verify `useEffect` + `useEffectEvent` behavior in `model/` using `render` / `rerender` with an injected fake:

```tsx
// Verified in rr-scratch-workspace (Vitest 5.1 + RTL 16)
test('reads latest theme via useEffectEvent without re-running connection effect', () => {
  const { rerender } = render(<ChatRoom roomId="general" theme="light" />);
  rerender(<ChatRoom roomId="general" theme="dark" />);
  rerender(<ChatRoom roomId="random" theme="dark" />);
  expect(events).toEqual([
    'setup:general',
    'connected:general:theme=light',
    'cleanup:general',
    'setup:random',
    'connected:random:theme=dark',
  ]);
});
```

```text
Output:
 ✓ 02-useEffect & useEffectEvent patterns > reads latest theme via useEffectEvent without re-running connection effect
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Effect cleanups ran asynchronously; single mount in dev | Missing cleanups often went unnoticed locally |
| **React 18** | StrictMode double-invokes `setup -> cleanup -> setup` on mount in dev | Fix missing cleanups & race conditions rather than removing StrictMode |
| **React 19 (19.2+)** | `useEffectEvent` becomes stable; Compiler 1.0 stabilizes deps | Replace `ref`-sync workarounds inside Effects with `useEffectEvent` |

---

## 10. Security & Hardening

- **Abort Stale Requests:** Always cancel in-flight fetches on unmount or user/account switch so a previous user's response never populates the next user's view.
- **Sanitize External Messages:** Validate `window.addEventListener('message', ...)` payloads with a Zod schema in `domain/` and verify `event.origin` before updating state.

---

## 11. Real-World Case Study

A live collaboration editor leaked 12 WebSocket connections per minute because a `useEffect` depended on an inline `handlers` object (`{ onMessage, onError }`) recreated on every keystroke, and forgot to call `socket.close()` in cleanup. Moving the socket lifecycle into `model/useCollabSessionViewModel.ts`, wrapping callbacks in `useEffectEvent`, and returning `() => socket.close()` reduced active connections per user from ~15 to exactly 1.

---

## 12. Interview Q&A

<details>
<summary>1. When does `useEffect` run relative to rendering and browser painting?</summary>

`useEffect` runs asynchronously **after** React commits DOM mutations and **after** the browser paints the frame, so it doesn't block visual updates.

</details>

<details>
<summary>2. Why does React StrictMode run `useEffect` twice on mount in development?</summary>

To stress-test your cleanup function. If your Effect properly undoes its setup (cancels requests, unsubscribes listeners, closes sockets), running `setup -> cleanup -> setup` produces no leaks or duplicate behavior.

</details>

<details>
<summary>3. Why can't you pass an `async` function directly to `useEffect`?</summary>

An `async` function implicitly returns a `Promise`, whereas React expects `useEffect` to return either `undefined` or a synchronous cleanup function `() => void`.

</details>

<details>
<summary>4. What problem does React 19.2's `useEffectEvent` solve?</summary>

It lets you extract non-reactive logic inside an Effect (such as logging analytics with the latest `theme` or `toast` callback) so the callback always sees the latest props/state without forcing the Effect to re-run when those values change.

</details>

<details>
<summary>5. How do you prevent race conditions when fetching inside `useEffect`?</summary>

Use an `AbortController` and call `controller.abort()` in the cleanup function, or use a boolean `let ignore = false` flag set to `true` in cleanup. Better yet, use TanStack Query in `model/` + `api/`.

</details>

<details>
<summary>6. What happens if you omit the dependency array entirely?</summary>

The Effect runs after **every single render**, which is almost always a performance bug or an infinite loop if it updates state.

</details>

<details>
<summary>7. Why is suppressing `react-hooks/exhaustive-deps` dangerous?</summary>

If you omit a reactive value the Effect reads, the Effect closes over a stale snapshot from an earlier render, causing subtle, hard-to-reproduce bugs.

</details>

<details>
<summary>8. Where should `useEffect` live in a layered feature architecture?</summary>

Data/business synchronization Effects belong in `model/` view-models (never `ui/`). `ui/` should only use neutral DOM hooks from `shared/dom-hooks/` (like `useInView` or `useResizeObserver`).

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Fix the Missing Cleanup on `setInterval`</summary>

**Solution:**
```tsx
function useHeartbeat(intervalMs: number, onTick: () => void) {
  useEffect(() => {
    const id = setInterval(onTick, intervalMs);
    return () => clearInterval(id);
  }, [intervalMs, onTick]);
}
```

</details>

<details>
<summary>Exercise 2 (Easy): Fix the `async` `useEffect` Signature</summary>

**Solution:**
```tsx
useEffect(() => {
  const controller = new AbortController();
  async function loadUser() {
    const res = await fetch(`/api/users/${userId}`, { signal: controller.signal });
    setUser(await res.json());
  }
  loadUser().catch((e) => { if (e.name !== 'AbortError') setError(e); });
  return () => controller.abort();
}, [userId]);
```

</details>

<details>
<summary>Exercise 3 (Medium): Stabilize an Unstable Options Object</summary>

**Solution:**
```tsx
function useSocket(url: string, channel: string) {
  useEffect(() => {
    const client = createClient({ url, channel });
    client.connect();
    return () => client.disconnect();
  }, [url, channel]);
}
```

</details>

<details>
<summary>Exercise 4 (Medium): Separate `useEffectEvent` in a Notification Effect</summary>

**Solution:**
```tsx
import { useEffect, useEffectEvent } from 'react';

export function usePageVisitLogger(pageId: string, userRole: string, track: (p: string, r: string) => void) {
  const logVisit = useEffectEvent((id: string) => {
    track(id, userRole);
  });

  useEffect(() => {
    logVisit(pageId);
  }, [pageId]);
}
```

</details>

<details>
<summary>Exercise 5 (Hard): Move `ui/` Fetching Effect into `api/` + `model/`</summary>

Refactor a `ui/` component that calls `fetch` in `useEffect` into a pure `ui/` view + `model/` hook with injected `ApiClient`:
```ts
// api/itemsClient.ts
export interface ItemsClient {
  list(signal?: AbortSignal): Promise<Array<{ id: string; name: string }>>;
}

// model/useItemsViewModel.ts
import { useEffect, useState } from 'react';
import type { ItemsClient } from '../api/itemsClient';

export function useItemsViewModel(client: ItemsClient) {
  const [items, setItems] = useState<Array<{ id: string; name: string }>>([]);
  useEffect(() => {
    const ac = new AbortController();
    client.list(ac.signal).then(setItems).catch((e) => {
      if (e.name !== 'AbortError') console.error(e);
    });
    return () => ac.abort();
  }, [client]);
  return { items };
}
```

</details>

<details>
<summary>Exercise 6 (Hard): Build a Race-Safe Debounced Search Hook in `model/`</summary>

**Solution:**
```ts
import { useEffect, useState } from 'react';

export function useDebouncedSearch(query: string, searchFn: (q: string, signal: AbortSignal) => Promise<string[]>) {
  const [results, setResults] = useState<string[]>([]);

  useEffect(() => {
    if (!query.trim()) {
      setResults([]);
      return;
    }
    const ac = new AbortController();
    const timer = setTimeout(() => {
      searchFn(query, ac.signal).then(setResults).catch((e) => {
        if (e.name !== 'AbortError') throw e;
      });
    }, 250);

    return () => {
      clearTimeout(timer);
      ac.abort();
    };
  }, [query, searchFn]);

  return results;
}
```

</details>

---

**Navigation:** [← Previous: useState](./01-useState.md) | [Module Index](./README.md) | [Next: You Might Not Need an Effect →](./03-you-might-not-need-an-effect.md)
