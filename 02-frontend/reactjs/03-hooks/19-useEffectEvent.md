# React `useEffectEvent`: Non-Reactive Effect Callbacks (React 19.2+)

- **Topic**: `03-hooks`
- **React version**: React 19.2+ (Stabilized in 19.2; standard in React 19.3)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Built into `'react'` and natively supported by `eslint-plugin-react-hooks` v7+. React Compiler 1.0 treats `useEffectEvent` as an explicit non-reactive boundary.

---

## 1. Concept Overview

In React's `useEffect` model, every reactive value (prop, state, or derived value) read inside an effect must appear in its dependency array—causing the effect to tear down and re-synchronize whenever any of those values change.

Often, however, an effect needs to read the **latest** value of a theme, notification setting, or callback **without** re-running the effect when that value changes. For example, toggling dark mode should not disconnect and reconnect a chat WebSocket; it should simply be read when a room connection event fires.

`useEffectEvent` (stabilized in React 19.2) extracts **non-reactive event logic** from effects. The returned function always sees the latest props and state, yet is **omitted from the effect's dependency array**.

```text
Without useEffectEvent:
  theme changes ─▶ [roomId, theme] changes ─▶ WebSocket disconnects & reconnects!

With useEffectEvent:
  theme changes ─▶ Effect does NOT re-run (WebSocket stays connected)
  roomId changes ─▶ Effect re-runs ─▶ calls onConnected() ─▶ reads latest theme!
```

- **Architecture Layer Fit**: `useEffectEvent` belongs in **`model/`** hooks (e.g., `useChatRoomViewModel`, `useAnalyticsEffect`) or **`shared/dom-hooks/`** (e.g., `useVisibilityTracker`), never inside `domain/` (pure TS) or pure `ui/` leaves.

---

## 2. Key Mechanics & Architecture

```ts
import { useEffectEvent } from 'react';

const onEvent = useEffectEvent((...args: Args) => Return);
```

### Technical Characteristics Table

| Property | Behavior / Specification |
| :--- | :--- |
| **Execution Phase** | Invoked only from inside `useEffect` or `useLayoutEffect` (throws if called during render or DOM events) |
| **Batching Semantics** | Reads latest committed props/state snapshot at invocation time |
| **StrictMode Behavior** | Double-runs effects in dev; `onEvent` stays omitted from dependency arrays |
| **React Compiler Impact** | Compiler 1.0 + `eslint-plugin-react-hooks` v7+ recognize `useEffectEvent` as non-reactive |
| **Dependency Array Rule** | **Must NOT** be included in `useEffect` / `useLayoutEffect` dependency arrays |

---

## 3. Real-World Code Examples

### Example 1: Basic Pattern — Chat Connection Without Reconnect Thrashing

```tsx
// features/chat/model/useChatRoomViewModel.ts
import { useEffect, useEffectEvent } from 'react';
import type { ChatClient, AnalyticsClient } from '../api/chatApi';

export function useChatRoomViewModel(
  roomId: string,
  soundEnabled: boolean,
  chatApi: ChatClient,
  analytics: AnalyticsClient
) {
  const onConnected = useEffectEvent((connectedRoom: string) => {
    analytics.track('room_connected', { roomId: connectedRoom, soundEnabled });
  });

  useEffect(() => {
    const conn = chatApi.connect(roomId, () => onConnected(roomId));
    return () => conn.disconnect();
  }, [roomId, chatApi]); // soundEnabled is intentionally NOT a dependency!
}
```

### Example 2: Realistic Layered Analytics Tracker (`api/` + `model/` + pure `ui/`)

```tsx
// features/product/api/analyticsApi.ts
export interface AnalyticsApi {
  logProductView(payload: { productId: string; cartCount: number }): void;
}

// features/product/model/useProductViewModel.ts
import { useEffect, useEffectEvent } from 'react';
import type { AnalyticsApi } from '../api/analyticsApi';

export function useProductViewModel(productId: string, cartCount: number, analytics: AnalyticsApi) {
  const onProductView = useEffectEvent((id: string) => {
    analytics.logProductView({ productId: id, cartCount });
  });

  useEffect(() => {
    onProductView(productId);
  }, [productId]); // Adding items to cart does NOT re-log product_view!
}

// features/product/ui/ProductBanner.tsx (Pure UI — props in, events out)
export function ProductBanner({ productId, cartCount }: { productId: string; cartCount: number }) {
  return (
    <div className="p-4 border rounded">
      <h2 className="font-semibold">Product: {productId}</h2>
      <p className="text-xs text-zinc-500">Items in cart: {cartCount}</p>
    </div>
  );
}
```

### Example 3: Edge Case — Legacy Shim for React 18 / 19.0–19.1

If your codebase has not yet upgraded to React 19.2+, use a `useInsertionEffect`-backed ref shim in `shared/dom-hooks/`:

```ts
import { useCallback, useInsertionEffect, useRef } from 'react';

export function useEffectEventShim<T extends (...args: never[]) => unknown>(fn: T): T {
  const ref = useRef<T>(fn);
  useInsertionEffect(() => {
    ref.current = fn;
  });
  return useCallback((...args: Parameters<T>) => ref.current(...args), []) as T;
}
```

### Example 4: Failure Mode & Fix — Calling `useEffectEvent` in `onClick` or Passing as a Prop

```tsx
// ❌ WRONG: Calling an Effect Event from a DOM event handler or passing it to children
function BrokenButton({ onSave }: { onSave: () => void }) {
  const handleSave = useEffectEvent(() => onSave());
  return <button onClick={() => handleSave()}>Save</button>;
  // Throws: A function wrapped in useEffectEvent can only be called inside an Effect!
}

// ✅ FIXED: Event handlers already read fresh props/state directly
function FixedButton({ onSave }: { onSave: () => void }) {
  return <button type="button" onClick={onSave}>Save</button>;
}
```

Output:

```text
1. Initial render (roomId="general", theme="light") -> spy("general", "light") [calls=1]
2. Rerender (roomId="general", theme="dark")       -> effect skipped!          [calls=1]
3. Rerender (roomId="random", theme="dark")        -> spy("random", "dark")   [calls=2]
```

### Example 5: Modern React 19.2+ Pattern — Interval Poller with Dynamic Headers

```tsx
import { useEffect, useEffectEvent } from 'react';

export function useTokenAwarePoller(
  endpoint: string,
  authToken: string,
  poll: (url: string, token: string) => Promise<void>
) {
  const onTick = useEffectEvent(() => {
    void poll(endpoint, authToken);
  });

  useEffect(() => {
    const id = setInterval(() => onTick(), 5000);
    return () => clearInterval(id);
  }, [endpoint]); // Token refresh does NOT reset the 5s polling timer!
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Passing `useEffectEvent` to child components as props** | Effect Events are strictly private to the enclosing component's effects | Pass regular callbacks (Compiler 1.0 auto-memoizes them) |
| **Calling `useEffectEvent` inside `onClick` / `onChange`** | Effect Events throw if invoked outside `useEffect` / `useLayoutEffect` | Call props/state directly in event handlers |
| **Adding `onEvent` to `useEffect` dependency array** | Defeats non-reactive isolation and triggers lint errors | Omit Effect Events from `useEffect` deps |
| **Hiding truly reactive dependencies inside `useEffectEvent`** | If changing `userId` *should* re-fetch, hiding it causes stale UI | Keep reactive triggers in `useEffect` deps; extract only non-reactive reads |
| **Calling `useEffectEvent` conditionally** | It is still a Hook and must obey top-level Rules of Hooks | Declare `useEffectEvent` unconditionally at hook/component top level |
| **Using `experimental_useEffectEvent` in React 19.2+** | Experimental prefix was removed when stabilized in 19.2 | Import `{ useEffectEvent } from 'react'` |

---

## 5. React Internals: Beneath the Abstraction

Inside `ReactFiberHooks`:
1. `useEffectEvent(callback)` allocates an event wrapper object `{ impl: callback }` on the fiber.
2. During each render commit, React updates `inst.impl = latestCallback` before passive effects run.
3. React tracks an internal `isRunningEffect` execution guard. Calling the returned wrapper while `isRunningEffect === false` (e.g., during render or a click handler) throws an error in development/runtime.
4. `eslint-plugin-react-hooks` v7+ recognizes `useEffectEvent` bindings and exempts them from `exhaustive-deps`.

---

## 6. Performance, Bundling & React Compiler

- **Prevents Connection Thrashing**: Eliminates needless WebSocket/EventSource/observer teardowns on non-reactive state changes.
- **Zero Extra Bundle Cost**: Built into `'react'` (19.2+).
- **React Compiler 1.0**: Understands `useEffectEvent` semantics and avoids over-memoizing or falsely flagging non-reactive reads.

---

## 7. Accessibility (a11y) & Usability

When effects manage audio cues, focus restoration, or `aria-live` announcements, `useEffectEvent` ensures that changing user preferences (like muting sound or toggling high-contrast mode) does not cancel or replay in-flight announcements.

---

## 8. Testing & Verification Patterns

```tsx
import { render } from '@testing-library/react';
import { useEffect, useEffectEvent } from 'react';
import { describe, it, expect, vi } from 'vitest';

describe('useEffectEvent', () => {
  it('reads latest theme without re-triggering room effect', () => {
    const spy = vi.fn();

    function Room({ roomId, theme }: { roomId: string; theme: string }) {
      const onJoin = useEffectEvent((id: string) => spy(id, theme));
      useEffect(() => {
        onJoin(roomId);
      }, [roomId]);
      return null;
    }

    const { rerender } = render(<Room roomId="general" theme="light" />);
    expect(spy).toHaveBeenCalledTimes(1);

    rerender(<Room roomId="general" theme="dark" />);
    expect(spy).toHaveBeenCalledTimes(1);

    rerender(<Room roomId="random" theme="dark" />);
    expect(spy).toHaveBeenLastCalledWith('random', 'dark');
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17 / 18** | No native API; used `useRef` + `useLayoutEffect` (`useLatest`) or `eslint-disable` | Replace `eslint-disable` comments with `useEffectEvent` on upgrade |
| **React 19.0–19.1** | Available only as `experimental_useEffectEvent` | Use `useInsertionEffect` ref shim if on 19.0/19.1 |
| **React 19.2+** | **Stable `useEffectEvent` in `'react'`** + `eslint-plugin-react-hooks` v7+ | Migrate `experimental_useEffectEvent` / shims to `{ useEffectEvent } from 'react'` |

---

## 10. Security & Hardening

1. **Telemetry & Token Hygiene**: Never capture raw auth tokens or PII inside analytics `useEffectEvent` closures when logging page/room events.
2. **Synchronous Access Control**: Because `useEffect` runs asynchronously after paint, never use `useEffectEvent` for synchronous authorization gates.

---

## 11. Real-World Case Study

A real-time trading terminal maintained a WebSocket subscription in `model/useTickerViewModel.ts` keyed by `symbol` (`BTC-USD`). Previously, including `alertThresholds` in `useEffect` deps tore down and re-established the WebSocket whenever a trader adjusted a price alert slider, dropping live ticks. Extracting threshold evaluation into `useEffectEvent` kept the socket uninterrupted while always checking incoming ticks against the latest thresholds.

---

## 12. Interview Q&A

<details>
<summary>1. What problem does `useEffectEvent` solve?</summary>

It separates non-reactive logic (reading the latest props/state when an effect fires) from reactive dependencies that should trigger effect re-synchronization.
</details>

<details>
<summary>2. Why must `useEffectEvent` functions be omitted from `useEffect` dependency arrays?</summary>

By design, `useEffectEvent` represents non-reactive logic. `eslint-plugin-react-hooks` v7+ exempts it from `exhaustive-deps` so changes inside it never re-trigger the effect.
</details>

<details>
<summary>3. Why can't you call a `useEffectEvent` function inside `onClick` or pass it as a prop?</summary>

Event handlers already read fresh props and state without effect re-runs. React restricts `useEffectEvent` execution strictly to `useEffect` and `useLayoutEffect` to prevent misuse as a general callback wrapper.
</details>

<details>
<summary>4. How does `useEffectEvent` differ from `useCallback`?</summary>

`useCallback` changes identity when its dependencies change and *must* be listed in `useEffect` deps (re-running the effect). `useEffectEvent` is never listed in deps and always reads the latest values without re-running the effect.
</details>

<details>
<summary>5. In which React version did `useEffectEvent` become stable?</summary>

**React 19.2** (alongside `<Activity>`), supported by `eslint-plugin-react-hooks` v7+.
</details>

<details>
<summary>6. Can a `useEffectEvent` function return a value?</summary>

Yes, it executes synchronously when called inside an effect and can return values normally.
</details>

<details>
<summary>7. What is the difference between reactive and non-reactive values?</summary>

Reactive values (props, state, derived render values) drive effect re-synchronization when they change. Non-reactive values are read as a snapshot during an effect without driving its lifecycle.
</details>

<details>
<summary>8. How do you polyfill `useEffectEvent` in React 18 or 19.0–19.1?</summary>

Store the callback in a `useRef`, update `ref.current = fn` inside `useInsertionEffect`, and invoke `ref.current(...args)` inside a stable `useCallback(..., [])`.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Auto-Save Interval with Latest Tags</summary>

```tsx
import { useEffect, useEffectEvent } from 'react';

export function useDraftAutoSave(docId: string, tags: string[], save: (id: string, t: string[]) => void) {
  const onTick = useEffectEvent(() => save(docId, tags));

  useEffect(() => {
    const id = setInterval(() => onTick(), 5000);
    return () => clearInterval(id);
  }, [docId]);
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Mute-Aware Route Visit Logger</summary>

```tsx
import { useEffect, useEffectEvent } from 'react';

export function useRouteLogger(path: string, muted: boolean, playChime: () => void, log: (p: string) => void) {
  const onVisit = useEffectEvent((p: string) => {
    if (!muted) playChime();
    log(p);
  });

  useEffect(() => {
    onVisit(path);
  }, [path]);
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Scroll Spy Without Listener Rebinding</summary>

```tsx
import { useEffect, useEffectEvent } from 'react';

export function useScrollSpy(activeSection: string, onReport: (section: string) => void) {
  const onScroll = useEffectEvent(() => onReport(activeSection));

  useEffect(() => {
    const handler = () => onScroll();
    window.addEventListener('scroll', handler);
    return () => window.removeEventListener('scroll', handler);
  }, []);
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Unmount Telemetry Flusher</summary>

```tsx
import { useEffect, useEffectEvent } from 'react';

export function useUnmountFlush(sessionId: string, flush: (id: string) => void) {
  const onUnmount = useEffectEvent(() => flush(sessionId));

  useEffect(() => {
    return () => onUnmount();
  }, []);
}
```
</details>

<details>
<summary>Exercise 5 (Hard): IntersectionObserver Visibility Tracker (`shared/dom-hooks/`)</summary>

```tsx
import { useEffect, useEffectEvent, type RefObject } from 'react';

export function useVisibilityTracker(
  ref: RefObject<HTMLElement | null>,
  metadata: Record<string, string>,
  onVisible: (meta: Record<string, string>) => void
) {
  const handleVisible = useEffectEvent(() => onVisible(metadata));

  useEffect(() => {
    const el = ref.current;
    if (!el) return;
    const obs = new IntersectionObserver(([entry]) => {
      if (entry.isIntersecting) handleVisible();
    });
    obs.observe(el);
    return () => obs.disconnect();
  }, [ref]);
}
```
</details>

<details>
<summary>Exercise 6 (Hard): WebSocket Price Alert Monitor</summary>

```tsx
import { useEffect, useEffectEvent } from 'react';

export function usePriceAlerts(
  symbol: string,
  maxPrice: number,
  subscribe: (sym: string, onPrice: (p: number) => void) => () => void,
  notify: (msg: string) => void
) {
  const onPrice = useEffectEvent((price: number) => {
    if (price > maxPrice) notify(`${symbol} exceeded $${maxPrice}: $${price}`);
  });

  useEffect(() => {
    return subscribe(symbol, (p) => onPrice(p));
  }, [symbol, subscribe]);
}
```
</details>

---

**Navigation:** [← Previous: `use()`](./18-use-hook.md) | [Module Index](./README.md) | Next: —
