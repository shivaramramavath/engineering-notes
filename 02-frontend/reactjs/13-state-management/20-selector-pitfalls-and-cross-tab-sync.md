# Selector Pitfalls and Cross-Tab Sync

- **Topic**: `13-state-management`
- **React version**: React 19.3 (`useSyncExternalStore` strict snapshot caching)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, Zustand 5.1
- **Bundle / compiler notes**: `useShallow` (`zustand/react/shallow`) is ~200 bytes; React Compiler 1.0 does **not** fix unstable object/array allocations inside Zustand selector callbacks—you must still use atomic selectors or `useShallow`.

---

## 1. Concept Overview

Two of the most common production bugs in Zustand v5 applications are:
1. **The v5 Infinite Re-Render Loop**: In Zustand v5, selectors feed directly into React's `useSyncExternalStore`. If a selector returns a freshly allocated object or array (`(s) => ({ a: s.a, b: s.b })` or `s.items.filter(...)`), `Object.is(prev, next)` is *always* `false`, triggering React's `Maximum update depth exceeded` error.
2. **Stale State Across Browser Tabs**: A user logs out or switches theme in Tab A, while Tab B keeps running with stale Zustand state—or worse, naive `BroadcastChannel` syncing causes an **infinite ping-pong echo loop** between Tab A and Tab B.

```text
Tab A                                          Tab B
┌───────────────────────────┐                  ┌───────────────────────────┐
│ state/themeStore.ts       │                  │ state/themeStore.ts       │
│  setTheme("dark")         │                  │  onmessage:               │
│   └─► postMessage({       │ ──Broadcast──▶   │   if (src === tabId) skip │
│         src: tabIdA,      │    Channel       │   setState(payload)       │
│         theme: "dark"     │                  │   (NO re-broadcast!)      │
│       })                  │                  │                           │
└───────────────────────────┘                  └───────────────────────────┘
```

In our layered architecture:
- **`state/`** owns the Zustand store and the `BroadcastChannel` sync adapter (with `tabId` / `isRemote` echo guard).
- **`model/`** writes safe selectors using atomic primitives or `useShallow`.
- **`ui/`** receives plain props—zero Zustand, zero `BroadcastChannel`.

---

## 2. Key Mechanics & Architecture

1. **Why Zustand v5 Throws on Unstable Selectors**:
   - React's `useSyncExternalStore` requires `getSnapshot()` to return a **cached/stable** reference when the underlying store hasn't changed.
   - Calling `useStore(store, (s) => ({ count: s.count, inc: s.inc }))` or `(s) => s.items.filter(x => x.active)` creates a new reference on *every* call, failing `Object.is` immediately during React's consistency check.
2. **The Three Safe Selector Patterns**:
   - **Atomic primitive selectors**: `const count = useStore(store, (s) => s.count)`.
   - **`useShallow` from `zustand/react/shallow`**: `const { count, inc } = useStore(store, useShallow((s) => ({ count: s.count, inc: s.inc })))`.
   - **Derived data in `model/` outside the selector**: Select `s.items` (stable array reference) in `useStore`, then compute `.filter(...)` in the `model/` hook body (auto-memoized by React Compiler 1.0!).
3. **Echo-Free Cross-Tab Sync with `BroadcastChannel`**:
   - Give each tab a unique `tabId = crypto.randomUUID()`.
   - Only broadcast *local* mutations (`if (!isApplyingRemote)`), and ignore incoming messages where `msg.sourceTabId === tabId`.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | `useShallow` caches the previous selected object/array and compares keys/elements shallowly during render. |
| **Batching Semantics** | `BroadcastChannel.onmessage` runs as a browser task; `store.setState` notifies React 19 subscribers cleanly. |
| **StrictMode Behavior** | Double-mount in dev verifies `BroadcastChannel.close()` cleanup; unclosed channels leak listeners. |
| **React Compiler Impact** | React Compiler 1.0 memoizes `.filter()`/`.map()` in `model/` *after* `useStore(s => s.items)`, avoiding the need for manual `useMemo`—but cannot fix an unstable selector *inside* `useStore(...)`. |

---

## 3. Real-World Code Examples

### Example 1: Failure Mode & Fix — Zustand v5 Infinite Selector Loop

```ts
// ✗ BAD: Returns a new object AND a new array on every call -> Maximum update depth exceeded!
function useBrokenDashboardModel() {
  return useStore(dashboardStore, (s) => ({
    activeItems: s.items.filter((i) => i.active),
    filter: s.filter,
  }));
}
```

```text
Output (React 19 + Zustand v5):
Warning: The result of getSnapshot should be cached to avoid an infinite loop
Uncaught Error: Maximum update depth exceeded.
```

```ts
// ✓ GOOD: Select stable references with useShallow, derive filtered arrays in model/
import { useStore } from "zustand";
import { useShallow } from "zustand/react/shallow";
import { dashboardStore } from "../state/dashboardStore";

export function useDashboardViewModel() {
  const { items, filter, setFilter } = useStore(
    dashboardStore,
    useShallow((s) => ({
      items: s.items,
      filter: s.filter,
      setFilter: s.setFilter,
    }))
  );

  // Derived outside selector (React Compiler 1.0 auto-memoizes this)
  const activeItems = items.filter((i) => i.active && i.title.includes(filter));

  return { activeItems, filter, onFilterChange: setFilter };
}
```

### Example 2: Echo-Free `BroadcastChannel` Cross-Tab Sync (`state/crossTabSync.ts`)

```ts
// state/crossTabSync.ts
import type { StoreApi } from "zustand/vanilla";

interface SyncMessage<T> {
  sourceTabId: string;
  payload: Partial<T>;
}

export function attachCrossTabSync<T extends object>(
  store: StoreApi<T>,
  channelName: string,
  pickSyncedFields: (state: T) => Partial<T>
): () => void {
  if (typeof BroadcastChannel === "undefined") {
    return () => {};
  }

  const tabId = crypto.randomUUID();
  const channel = new BroadcastChannel(channelName);
  let isApplyingRemote = false;

  const unsubscribeStore = store.subscribe((nextState, prevState) => {
    if (isApplyingRemote) return;

    const nextPicked = pickSyncedFields(nextState);
    const prevPicked = pickSyncedFields(prevState);
    if (JSON.stringify(nextPicked) === JSON.stringify(prevPicked)) return;

    const message: SyncMessage<T> = { sourceTabId: tabId, payload: nextPicked };
    channel.postMessage(message);
  });

  channel.onmessage = (event: MessageEvent<SyncMessage<T>>) => {
    if (event.data.sourceTabId === tabId) return;
    isApplyingRemote = true;
    try {
      store.setState(event.data.payload);
    } finally {
      isApplyingRemote = false;
    }
  };

  return () => {
    unsubscribeStore();
    channel.close();
  };
}
```

### Example 3: Pure `ui/` Component Consuming `useDashboardViewModel`

```tsx
// ui/DashboardList.tsx — UI ONLY: zero Zustand, zero BroadcastChannel
interface DashboardItem {
  id: string;
  title: string;
}

interface DashboardListProps {
  items: DashboardItem[];
  filter: string;
  onFilterChange: (value: string) => void;
}

export function DashboardList({ items, filter, onFilterChange }: DashboardListProps) {
  return (
    <section aria-label="Active items">
      <input
        aria-label="Filter active items"
        value={filter}
        onChange={(e) => onFilterChange(e.target.value)}
      />
      <ul>
        {items.map((item) => (
          <li key={item.id}>{item.title}</li>
        ))}
      </ul>
    </section>
  );
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Returning `{ a: s.a, b: s.b }` from `useStore` without `useShallow` | `Object.is` fails on every call in Zustand v5, causing an infinite loop. | Use atomic selectors or wrap the selector with `useShallow(...)`. |
| Calling `s.items.filter(...)` or `Object.keys(s.map)` inside the selector | Allocates a new array every render even with `useShallow` if nested objects differ, or without `useShallow` triggers infinite loop. | Select `s.items` / `s.map` directly and derive in `model/` outside `useStore`. |
| Broadcasting every `store.subscribe` event without `isApplyingRemote` guard | Tab B receives Tab A's message, calls `setState`, and broadcasts back to Tab A forever. | Set `isApplyingRemote = true` around `setState` in `onmessage` and filter by `sourceTabId`. |
| Using `useCounterStore()` with no selector | Subscribes to the entire store; unrelated updates re-render the component. | Always pass an explicit selector `(s) => s.field`. |
| Creating `BroadcastChannel` inside `ui/` component `useEffect` | Violates `ui/` layer boundary and mixes transport with presentation. | Keep `BroadcastChannel` sync in `state/` or `model/`. |
| Broadcasting sensitive auth tokens over `BroadcastChannel` | Any same-origin script can listen on the channel name. | Broadcast only `{ isAuthenticated: false }` (logout signal) or non-sensitive preferences like `theme`. |

---

## 5. React Internals: Beneath the Abstraction

Why did Zustand v4 allow `(s) => ({ a: s.a, b: s.b })` with a second `shallow` argument (`useStore(selector, shallow)`), whereas v5 removed that second argument from `create` / `useStore`?
- In v4, Zustand wrapped `useSyncExternalStoreWithSelector` from `use-sync-external-store/shim/with-selector`.
- In v5, Zustand dropped the shim and uses React 18/19's native `useSyncExternalStore` directly, which only supports `Object.is`.
- `useShallow(selector)` works by storing the *previous* selected value in a `useRef` and returning that **exact previous reference** whenever shallow equality passes—satisfying `Object.is`!

---

## 6. Performance, Bundling & React Compiler

- **Smaller Bundle in v5**: Dropping `use-sync-external-store/shim/with-selector` reduced Zustand v5's bundle size.
- **Avoid `JSON.stringify` on Huge State in `attachCrossTabSync`**: For large stores, compare specific primitive fields (`nextState.theme === prevState.theme`) instead of `JSON.stringify`.

---

## 7. Accessibility (a11y) & Usability

- When a background tab syncs a destructive state change (e.g., another tab signed the user out), `ui/` should display a clear, accessible `role="status"` or `role="alert"` message explaining why the session ended rather than silently blanking the screen.

---

## 8. Testing & Verification Patterns

```ts
// state/crossTabSync.test.ts — Testing echo-free sync with a BroadcastChannel mock
import { describe, it, expect, vi, beforeEach } from "vitest";
import { createStore } from "zustand/vanilla";
import { attachCrossTabSync } from "./crossTabSync";

class FakeBroadcastChannel {
  static channels = new Map<string, Set<FakeBroadcastChannel>>();
  onmessage: ((ev: MessageEvent) => void) | null = null;
  constructor(public name: string) {
    const set = FakeBroadcastChannel.channels.get(name) ?? new Set();
    set.add(this);
    FakeBroadcastChannel.channels.set(name, set);
  }
  postMessage(data: unknown) {
    FakeBroadcastChannel.channels.get(this.name)?.forEach((ch) => {
      if (ch !== this) ch.onmessage?.({ data } as MessageEvent);
    });
  }
  close() {
    FakeBroadcastChannel.channels.get(this.name)?.delete(this);
  }
}

describe("attachCrossTabSync", () => {
  beforeEach(() => {
    FakeBroadcastChannel.channels.clear();
    vi.stubGlobal("BroadcastChannel", FakeBroadcastChannel);
  });

  it("syncs theme from Tab A to Tab B without echoing back", () => {
    const tabA = createStore<{ theme: string }>()(() => ({ theme: "light" }));
    const tabB = createStore<{ theme: string }>()(() => ({ theme: "light" }));

    const stopA = attachCrossTabSync(tabA, "prefs", (s) => ({ theme: s.theme }));
    const stopB = attachCrossTabSync(tabB, "prefs", (s) => ({ theme: s.theme }));

    const spyA = vi.fn();
    tabA.subscribe(spyA);

    tabA.setState({ theme: "dark" });
    expect(tabB.getState().theme).toBe("dark");
    // Tab A only notified once (for its own setState), NOT echoed back from Tab B!
    expect(spyA).toHaveBeenCalledTimes(1);

    stopA();
    stopB();
  });
});
```

```text
Output:
 ✓ state/crossTabSync.test.ts (1 test) 3ms
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React / Zustand Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **Zustand v4** | `useStore(selector, shallow)` 2-arg signature supported. | Deprecated in v5. |
| **Zustand v5.0 / v5.1 + React 19.3** | Native `useSyncExternalStore` only; `useShallow` hook required for multi-field object/array selectors. | Replace `useStore(sel, shallow)` with `useStore(useShallow(sel))` or use `createWithEqualityFn` from `zustand/traditional`. |

---

## 10. Security & Hardening

- **Validate `BroadcastChannel` Messages**: Even though `BroadcastChannel` is same-origin, validate incoming `event.data.payload` with Zod v4 before passing it to `store.setState(...)` so corrupted payloads from older tab versions cannot break the current tab.

---

## 11. Real-World Case Study

After upgrading from Zustand v4 to v5, a team saw `Maximum update depth exceeded` on 12 dashboard widgets because their selectors returned `{ rows: s.rows.slice(0, 10), total: s.rows.length }`. They fixed all 12 by selecting `s.rows` with a single primitive/array selector in `model/` and slicing in the view-model body—eliminating the crash and reducing unnecessary re-renders by 60%.

---

## 12. Interview Q&A

<details>
<summary>1. Why does `useStore((s) => ({ a: s.a, b: s.b }))` cause an infinite loop in Zustand v5?</summary>

Zustand v5 uses React's `useSyncExternalStore`, which compares snapshots with `Object.is`. Returning a new object literal on every selector call fails `Object.is`, forcing React to re-render infinitely.

</details>

<details>
<summary>2. How does `useShallow` fix multi-property selectors in Zustand v5?</summary>

`useShallow` caches the previous selected result and performs a shallow comparison against the new result. If all top-level properties/elements are `Object.is`-equal, it returns the **cached previous reference**, passing `Object.is`.

</details>

<details>
<summary>3. Does React Compiler 1.0 prevent the Zustand v5 selector infinite loop?</summary>

No. React Compiler memoizes values *inside* your component/hook body, not inside the callback passed to `useStore(store, selector)` when `useSyncExternalStore` calls it. You must still use atomic selectors or `useShallow`.

</details>

<details>
<summary>4. What is `createWithEqualityFn` in `zustand/traditional`?</summary>

An optional v5 compatibility export for teams migrating from v4 who still want the `useStore(selector, equalityFn)` two-argument API.

</details>

<details>
<summary>5. How do you prevent an infinite ping-pong loop when syncing two tabs with `BroadcastChannel`?</summary>

Set an `isApplyingRemote` boolean flag to `true` while applying incoming `onmessage` updates to `store.setState`, and skip `channel.postMessage` whenever `isApplyingRemote` is `true`.

</details>

<details>
<summary>6. What is the difference between `BroadcastChannel` and the `window` `storage` event?</summary>

`BroadcastChannel` works for in-memory stores without writing to `localStorage` and fires in all other tabs on the same origin. The `storage` event only fires when `localStorage` actually changes (and also excludes the originating tab).

</details>

<details>
<summary>7. Why should you derive `.filter()` or `.map()` in `model/` *after* `useStore` rather than inside the selector?</summary>

Inside the selector, `.filter()` creates a new array reference every time. Selecting the raw `s.items` array keeps the reference stable until `items` actually changes, and React Compiler 1.0 auto-memoizes the `.filter()` in `model/`.

</details>

<details>
<summary>8. Should you sync every Zustand store across tabs?</summary>

No. Sync global user intent like `theme`, `locale`, or `logout` signals. Never sync tab-local UI state like `isModalOpen` or `activeWizardStep`, which would hijack another tab's UI unexpectedly.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Fix a Broken v5 Object Selector with `useShallow`</summary>

Fix `useStore(userStore, (s) => ({ name: s.name, role: s.role }))` so it does not infinite-loop in Zustand v5.

**Solution:**
```ts
// model/useUserSummary.ts
import { useStore } from "zustand";
import { useShallow } from "zustand/react/shallow";
import { userStore } from "../state/userStore";

export function useUserSummary() {
  return useStore(
    userStore,
    useShallow((s) => ({ name: s.name, role: s.role }))
  );
}
```

</details>

<details>
<summary>Exercise 2 (Easy): Fix a Broken `.filter()` Selector</summary>

Refactor `useStore(todoStore, (s) => s.todos.filter((t) => !t.done))` into a v5-safe `model/` hook.

**Solution:**
```ts
// model/usePendingTodos.ts
import { useStore } from "zustand";
import { todoStore } from "../state/todoStore";

export function usePendingTodos() {
  const todos = useStore(todoStore, (s) => s.todos);
  return todos.filter((t) => !t.done);
}
```

</details>

<details>
<summary>Exercise 3 (Medium): Broadcast Logout Events Across Tabs</summary>

Write a `syncLogoutAcrossTabs(onRemoteLogout)` helper using `BroadcastChannel("auth-events")`.

**Solution:**
```ts
// state/authBroadcast.ts
export function createAuthBroadcaster(onRemoteLogout: () => void) {
  if (typeof BroadcastChannel === "undefined") {
    return { broadcastLogout: () => {}, close: () => {} };
  }
  const channel = new BroadcastChannel("auth-events");
  channel.onmessage = (ev) => {
    if (ev.data?.type === "LOGOUT") onRemoteLogout();
  };
  return {
    broadcastLogout: () => channel.postMessage({ type: "LOGOUT" }),
    close: () => channel.close(),
  };
}
```

</details>

<details>
<summary>Exercise 4 (Medium): Validate Incoming `BroadcastChannel` Theme Messages with Zod v4</summary>

Parse incoming `BroadcastChannel` payloads with `z.enum(["light", "dark", "system"])` before updating the store.

**Solution:**
```ts
// state/safeThemeSync.ts
import { z } from "zod";
import type { StoreApi } from "zustand/vanilla";

const ThemeMsgSchema = z.object({
  theme: z.enum(["light", "dark", "system"]),
});

export function handleThemeMessage(
  store: StoreApi<{ theme: "light" | "dark" | "system" }>,
  rawData: unknown
) {
  const parsed = ThemeMsgSchema.safeParse(rawData);
  if (parsed.success) {
    store.setState({ theme: parsed.data.theme });
  }
}
```

</details>

<details>
<summary>Exercise 5 (Hard): Write a Vitest Test Catching an Unstable Selector</summary>

Verify with `renderHook` that selecting `(s) => ({ a: s.a })` without `useShallow` throws or triggers excessive renders, while `useShallow` renders once.

**Solution:**
```ts
// model/useShallow.test.ts
import { renderHook, act } from "@testing-library/react";
import { describe, it, expect } from "vitest";
import { createStore } from "zustand/vanilla";
import { useStore } from "zustand";
import { useShallow } from "zustand/react/shallow";

describe("useShallow render stability", () => {
  it("does not re-render when unselected fields change", () => {
    const store = createStore<{ a: number; b: number }>()(() => ({ a: 1, b: 1 }));
    let renders = 0;

    const { result } = renderHook(() => {
      renders += 1;
      return useStore(store, useShallow((s) => ({ a: s.a })));
    });

    expect(renders).toBe(1);
    act(() => store.setState({ b: 2 }));
    expect(renders).toBe(1);
    expect(result.current.a).toBe(1);
  });
});
```

</details>

<details>
<summary>Exercise 6 (Hard): Fallback to `window` `storage` Event When `BroadcastChannel` Is Unavailable</summary>

Write a `createCrossTabChannel(name)` abstraction that uses `BroadcastChannel` if present and falls back to `window.addEventListener("storage", ...)` otherwise.

**Solution:**
```ts
// state/crossTabChannel.ts
export function subscribeStorageFallback(
  key: string,
  onRemoteValue: (rawJson: string) => void
): () => void {
  const handler = (event: StorageEvent) => {
    if (event.key === key && event.newValue !== null) {
      onRemoteValue(event.newValue);
    }
  };
  window.addEventListener("storage", handler);
  return () => window.removeEventListener("storage", handler);
}
```

</details>

---

**Navigation:** [← Previous: Stores Behind Interfaces](./19-stores-behind-interfaces.md) | [Module Index](./README.md) | [Next: UI State Stores Done Right →](./21-ui-state-stores-done-right.md)
