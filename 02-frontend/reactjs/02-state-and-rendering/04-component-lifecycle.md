# Component Lifecycle

- **Topic**: `02-state-and-rendering`
- **React version**: React 19.3+ (including React 19.2+ `useEffectEvent` and `<Activity>`)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: `useEffect` and `useEffectEvent` are core React hooks; React Compiler 1.0 automatically tracks reactive dependencies and warns on missing/extra effect dependencies via `eslint-plugin-react-hooks`.

---

## 1. Concept Overview

Every React component instance goes through three lifecycle phases:
1. **Mount**: React creates the Fiber instance, renders it for the first time, and inserts its DOM nodes.
2. **Update**: State, props, or consumed Context changes; React re-renders and commits minimal DOM diffs.
3. **Unmount**: The component is removed from the tree (parent stops rendering it, its type changes, or its `key` changes); React discards its state and runs effect cleanups.

In legacy class components, you wrote imperative methods (`componentDidMount`, `componentDidUpdate`, `componentWillUnmount`). In modern function components, you do **not** think in lifecycle timestamps—you think in **synchronization**: *"What external system should this component stay synchronized with, and how do I start and stop that connection?"*

```text
Mount   ──> Render ──> Commit DOM ──> Effect Setup (connect)
                                           │
Update  ──> Render ──> Commit DOM ──> Cleanup(old) ──> Effect Setup(new)
                                           │
Unmount ────────────────────────────> Cleanup(final) ──> State & DOM Destroyed
```

In our layered architecture (`domain/` → `api/` → `state/` → `model/` → `ui/`):
- **External connections** (`WebSocket`, `RealtimeClient`, `IntersectionObserver`) are abstracted in `api/` or `shared/dom-hooks/`.
- **Effect synchronization** lives in `model/` (`use*ViewModel`).
- **`ui/` components** remain pure, stateless/presentational views with zero `useEffect` business logic.

---

## 2. Key Mechanics & Architecture

### `useEffect` Dependency Semantics

| Dependency Array | When Setup Runs | When Cleanup Runs |
| :--- | :--- | :--- |
| `[]` | Once after initial Mount | Once on Unmount (and once extra in dev StrictMode) |
| `[roomId]` | After Mount, and after any Commit where `roomId` changed (`Object.is`) | Before each re-run with stale `roomId`, and on Unmount |
| *(omitted)* | After **every** Commit | Before every re-run, and on Unmount |

### Mapping Legacy Class Lifecycles to Modern React

| Class Method | Modern Function Equivalent |
| :--- | :--- |
| `constructor` | `useState(() => init)` lazy initializer |
| `render` | Component function body returning JSX |
| `componentDidMount` | `useEffect(() => { ... }, [])` |
| `componentDidUpdate` | `useEffect(() => { ... }, [deps])` |
| `componentWillUnmount` | Cleanup function returned from `useEffect` |
| `shouldComponentUpdate` | React Compiler 1.0 auto-memoization (or `React.memo`) |
| `getDerivedStateFromProps` | Compute synchronously during render |
| `componentDidCatch` | Error Boundary (`react-error-boundary` or class boundary) |

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Component body runs in **Render**; `useLayoutEffect` runs synchronously in **Commit** (pre-paint); `useEffect` runs asynchronously **post-paint**. |
| **Batching Semantics** | State updates inside `useEffect` are batched automatically; synchronous updates inside `useLayoutEffect` flush before paint. |
| **StrictMode Behavior** | In development, React runs `setup -> cleanup -> setup` once on mount to verify cleanup symmetry. |
| **React Compiler Impact** | React Compiler 1.0 stabilizes functions and values passed into dependency arrays, preventing spurious effect restarts. |

---

## 3. Real-World Code Examples

### Example 1: Synchronization Thinking (`ChatRoom` Connection)

```tsx
// features/chat/api/realtimeClient.ts (Interface + Fake)
export interface RealtimeConnection {
  connect: () => void;
  disconnect: () => void;
}

export function createChatConnection(roomId: string, onMessage: (msg: string) => void): RealtimeConnection {
  let timer: ReturnType<typeof setInterval> | null = null;
  return {
    connect() {
      console.log(`[Connected] room=${roomId}`);
      timer = setInterval(() => onMessage(`Ping in ${roomId}`), 5000);
    },
    disconnect() {
      if (timer) clearInterval(timer);
      console.log(`[Disconnected] room=${roomId}`);
    },
  };
}
```

### Example 2: Layered Effect Lifecycle in `model/` + Pure `ui/`

```ts
// features/chat/model/useChatRoomViewModel.ts
import { useEffect, useEffectEvent, useState } from 'react';
import { createChatConnection } from '../api/realtimeClient';

export function useChatRoomViewModel(roomId: string, theme: 'light' | 'dark') {
  const [messages, setMessages] = useState<string[]>([]);

  // React 19.2+ useEffectEvent: reads latest `theme` without reconnecting the socket!
  const onIncomingMessage = useEffectEvent((msg: string) => {
    setMessages((prev) => [...prev, `[${theme}] ${msg}`]);
  });

  useEffect(() => {
    const connection = createChatConnection(roomId, onIncomingMessage);
    connection.connect();
    return () => {
      connection.disconnect();
    };
  }, [roomId]);

  return { roomId, messages };
}
```

```tsx
// features/chat/ui/ChatRoomView.tsx (Presentational ONLY)
export interface ChatRoomViewProps {
  roomId: string;
  messages: readonly string[];
}

export function ChatRoomView({ roomId, messages }: ChatRoomViewProps) {
  return (
    <section aria-label={`Chat room ${roomId}`}>
      <h2>Room: {roomId}</h2>
      <ul>
        {messages.map((m, idx) => (
          <li key={idx}>{m}</li>
        ))}
      </ul>
    </section>
  );
}
```

Console Output when switching `roomId` from `"general"` to `"engineering"` (in production):
```text
[Connected] room=general
[Disconnected] room=general
[Connected] room=engineering
```

### Example 3: StrictMode `setup -> cleanup -> setup` Verification

In development under `<StrictMode>`, mounting `<ChatRoomContainer roomId="general" />` logs:
```text
[Connected] room=general
[Disconnected] room=general
[Connected] room=general
```
If `disconnect()` were missing, two intervals would run simultaneously—immediately exposing the leak.

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Running subscriptions or `fetch` directly in the component body | Executes during Render phase (multiple times, interruptible) | Move external synchronization into `useEffect` (in `model/`) or TanStack Query (`api/` + `model/`) |
| Missing cleanup return function in `useEffect` | Timers, listeners, and sockets leak after unmount or prop change | Always return a cleanup `() => { ... }` that mirrors setup |
| Suppressing `exhaustive-deps` lint warnings with `// eslint-disable` | Causes stale closures over outdated props/state | Include all reactive values, or extract non-reactive reads with React 19.2 `useEffectEvent` |
| Using `useEffect` for user-triggered actions (e.g., form submit) | Couples user events to render cycles and breaks on StrictMode remounts | Run user-initiated logic directly in event handlers (`onSubmit`, `onClick`) |
| Writing `useEffect` to copy props into state (`setLocal(prop)`) | Causes double renders and synchronization lag | Derive the value during render or reset via `key` |
| Placing `useEffect` data-fetching inside `ui/` components | Violates layer boundaries and prevents pure props-only UI testing | Keep `useEffect` / queries in `model/` and pass plain data props to `ui/` |

---

## 5. React Internals: Beneath the Abstraction

- **Passive Effect Queue**: During the Render phase, `useEffect` pushes an effect descriptor (`create`, `destroy`, `deps`) onto the Fiber's `updateQueue` tagged with `Passive`.
- **Post-Paint Flush**: After the Commit phase mutates the DOM and the browser paints, React's Scheduler flushes passive effects asynchronously:
  1. First, it runs all `destroy` (cleanup) functions from the **previous** render for effects whose dependencies changed or whose Fibers unmounted.
  2. Next, it runs all `create` (setup) functions for the **new** render, storing their returned cleanup functions on `effect.destroy`.
- **`useEffectEvent` (React 19.2+)**: Stores a mutable function reference updated during Commit so effects can invoke the latest closure without listing non-reactive values in `deps`.

---

## 6. Performance, Bundling & React Compiler

- **Separate unrelated effects**: One `useEffect` per external synchronization concern ensures changing `roomId` doesn't unnecessarily tear down an unrelated `window` resize listener.
- **React Compiler 1.0**: Auto-memoizes objects and callbacks defined in the component body, preventing unnecessary effect re-runs when those references appear in dependency arrays.
- **`useEffectEvent`**: Eliminates the classic dilemma between stale closures and over-reconnecting sockets/subscriptions when reading theme, locale, or logger callbacks.

---

## 7. Accessibility (a11y) & Usability

- **Clean up global keyboard/focus listeners**: If a `model/` or `shared/dom-hooks/` effect attaches a `keydown` (`Escape` to close modal) listener on `window`, its cleanup must remove it on unmount so closed modals don't hijack keyboard events.
- **Focus restoration on unmount**: When a dialog unmounts, restore focus to the trigger button inside the cleanup or close handler so keyboard users aren't dropped back to `<body>`.

---

## 8. Testing & Verification Patterns

### View-Model Lifecycle & Cleanup Test (`renderHook`)

```ts
import { renderHook } from '@testing-library/react';
import { describe, it, expect, vi } from 'vitest';
import * as realtime from '../api/realtimeClient';
import { useChatRoomViewModel } from './useChatRoomViewModel';

describe('useChatRoomViewModel', () => {
  it('disconnects old room and connects new room on roomId change', () => {
    const connect = vi.fn();
    const disconnect = vi.fn();
    vi.spyOn(realtime, 'createChatConnection').mockReturnValue({ connect, disconnect });

    const { rerender, unmount } = renderHook(
      ({ roomId }) => useChatRoomViewModel(roomId, 'light'),
      { initialProps: { roomId: 'general' } }
    );

    expect(connect).toHaveBeenCalledTimes(1);
    rerender({ roomId: 'random' });
    expect(disconnect).toHaveBeenCalledTimes(1);
    expect(connect).toHaveBeenCalledTimes(2);

    unmount();
    expect(disconnect).toHaveBeenCalledTimes(2);
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Effects ran once on mount in dev; cleanup ran asynchronously on unmount | Missing cleanups often went unnoticed until production navigation |
| **React 18** | StrictMode double-invokes `setup -> cleanup -> setup` on mount in dev | Exposed missing `AbortController` / `disconnect()` cleanups across apps |
| **React 19.2–19.3** | `useEffectEvent` stable (19.2); `<Activity>` hides subtrees & cleans up effects without destroying state | Use `useEffectEvent` instead of `eslint-disable` for non-reactive reads inside effects |

---

## 10. Security & Hardening

- **Abort stale async requests**: Always pass an `AbortController.signal` to `fetch` inside `useEffect` (or use TanStack Query in `api/`/`model/`) so unmounted components or rapidly switched IDs never write stale responses into state.
- **Teardown privileged listeners**: Always remove `postMessage`, WebSocket, and `storage` event listeners in cleanup to prevent cross-view data leaks after logout or route transitions.

---

## 11. Real-World Case Study

In a collaborative whiteboard app, switching boards left phantom cursors from the previous board updating on screen. The root cause was a `useEffect` subscribing to a WebSocket channel without returning a cleanup `unsubscribe()` function, combined with a missing `roomId` dependency. Refactoring the subscription into `api/boardSocket.ts` and `model/useBoardSyncViewModel.ts` with symmetric `subscribe()` / `unsubscribe()` cleanup—and verifying under `<StrictMode>`—eliminated ghost cursors completely.

---

## 12. Interview Q&A

<details>
<summary>1. What are the three lifecycle phases of a React component?</summary>

Mount (created and added to DOM), Update (re-rendered on state/props/context change), and Unmount (removed from tree, state destroyed, effect cleanups executed).

</details>

<details>
<summary>2. Why does React encourage "synchronization thinking" over "lifecycle thinking"?</summary>

Lifecycle thinking splits a single concern across `componentDidMount`, `componentDidUpdate`, and `componentWillUnmount`. Synchronization thinking groups setup and teardown for one external system inside a single `useEffect`, handling mount, prop changes, and unmount uniformly.

</details>

<details>
<summary>3. When does a `useEffect` cleanup function execute?</summary>

Before the effect re-runs (using the previous render's closure values) whenever dependencies change, and once when the component unmounts (plus once extra on mount in dev StrictMode).

</details>

<details>
<summary>4. What is the difference between `useEffect` and `useLayoutEffect`?</summary>

`useLayoutEffect` runs synchronously during the Commit phase *before* the browser paints (ideal for DOM measurements to avoid flicker). `useEffect` runs asynchronously *after* the browser paints so it doesn't block visual rendering.

</details>

<details>
<summary>5. Why does StrictMode run `setup -> cleanup -> setup` on mount in development?</summary>

To stress-test that your effect cleanup genuinely undoes your setup—ensuring resilience to React features like `<Activity>`, Fast Refresh, and offscreen pre-rendering.

</details>

<details>
<summary>6. What problem does React 19.2's `useEffectEvent` solve?</summary>

It lets you read the latest reactive props/state (like `theme` or `onMessage` callbacks) inside a `useEffect` without adding them to the dependency array and needlessly restarting the effect's connection.

</details>

<details>
<summary>7. What happens to a component's state when it unmounts?</summary>

React discards its Fiber node and all associated `useState`/`useReducer` state permanently. Remounting starts fresh from initial state (unless preserved via `<Activity>` or lifted state).

</details>

<details>
<summary>8. Should you use `useEffect` to handle a form submission?</summary>

No. Form submission is triggered by a user event, not by rendering. Handle it in the `onSubmit` event handler or a React 19 Form Action (`useActionState`).

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Add Missing Interval Cleanup</summary>

Fix the memory leak in this timer hook:
```tsx
function useTicker() {
  const [ticks, setTicks] = useState(0);
  useEffect(() => {
    setInterval(() => setTicks((t) => t + 1), 1000);
  }, []);
  return ticks;
}
```

```tsx
// Solution
function useTicker() {
  const [ticks, setTicks] = useState(0);
  useEffect(() => {
    const id = setInterval(() => setTicks((t) => t + 1), 1000);
    return () => clearInterval(id);
  }, []);
  return ticks;
}
```

</details>

<details>
<summary>Exercise 2 (Easy): Map Class Lifecycle to Hook</summary>

Convert `componentDidUpdate(prevProps) { if (prevProps.id !== this.props.id) trackView(this.props.id); }` into a modern hook.

```tsx
// Solution
useEffect(() => {
  trackView(id);
}, [id]);
```

</details>

<details>
<summary>Exercise 3 (Medium): Abortable Fetch in `model/`</summary>

Write a `useUserProfileViewModel(userId, fetchUser)` hook that aborts in-flight requests when `userId` changes or the component unmounts.

```ts
// Solution
import { useEffect, useState } from 'react';

export function useUserProfileViewModel(
  userId: string,
  fetchUser: (id: string, signal: AbortSignal) => Promise<{ name: string }>
) {
  const [name, setName] = useState<string>('Loading...');

  useEffect(() => {
    const controller = new AbortController();
    fetchUser(userId, controller.signal)
      .then((u) => setName(u.name))
      .catch((err) => {
        if (err.name !== 'AbortError') setName('Error');
      });
    return () => controller.abort();
  }, [userId, fetchUser]);

  return { name };
}
```

</details>

<details>
<summary>Exercise 4 (Medium): Split Unrelated Effects</summary>

Separate a single `useEffect` that both connects to `roomId` and sets `document.title = title` into two independent effects.

```tsx
// Solution
useEffect(() => {
  const conn = createChatConnection(roomId, onMsg);
  conn.connect();
  return () => conn.disconnect();
}, [roomId]);

useEffect(() => {
  document.title = title;
}, [title]);
```

</details>

<details>
<summary>Exercise 5 (Hard): Non-Reactive Logging with `useEffectEvent`</summary>

Use `useEffectEvent` so changing `userRole` doesn't reconnect the WebSocket when logging `Connected as ${userRole}`.

```tsx
// Solution
import { useEffect, useEffectEvent } from 'react';

export function useSocketLogger(url: string, userRole: string) {
  const onConnected = useEffectEvent(() => {
    console.log(`Connected to ${url} as ${userRole}`);
  });

  useEffect(() => {
    const ws = new WebSocket(url);
    ws.addEventListener('open', onConnected);
    return () => ws.close();
  }, [url]);
}
```

</details>

<details>
<summary>Exercise 6 (Hard): Verify Cleanup Order in Vitest</summary>

Write a Vitest test asserting that cleanup runs *before* the next setup when a dependency changes.

```ts
import { renderHook } from '@testing-library/react';
import { useEffect } from 'react';
import { describe, it, expect } from 'vitest';

describe('Effect cleanup order', () => {
  it('runs previous cleanup before next setup', () => {
    const log: string[] = [];
    const { rerender, unmount } = renderHook(
      ({ id }: { id: string }) => {
        useEffect(() => {
          log.push(`setup:${id}`);
          return () => log.push(`cleanup:${id}`);
        }, [id]);
      },
      { initialProps: { id: '1' } }
    );

    rerender({ id: '2' });
    unmount();

    expect(log).toEqual(['setup:1', 'cleanup:1', 'setup:2', 'cleanup:2']);
  });
});
```

</details>

---

**Navigation:** [← Previous: Rendering](./03-rendering.md) | [Module Index](./README.md) | [Next: State Preservation and Reset →](./05-state-preservation-and-reset.md)
