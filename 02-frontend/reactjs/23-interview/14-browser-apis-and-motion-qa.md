# Browser APIs & Motion — Senior Interview Questions & Deep Dives

- **Topic**: `23-interview`
- **React version**: React 19.3
- **Tested with**: React 19.3, Motion v15 (`motion/react`), `react-intersection-observer` v11, TypeScript 7.0
- **Bundle / compiler notes**: Browser-API hooks live in `shared/dom-hooks/`; Motion v15 (`motion/react`) lives strictly in `ui/` and `shared/ui/` for presentational animations.

> Deep-dive interview guide on `useSyncExternalStore` for external browser stores, `IntersectionObserver` & `ResizeObserver` lifecycles, `BroadcastChannel` cross-tab sync, Motion v15 (`motion/react`), `AnimatePresence` exit traps, and `reducedMotion` accessibility.

---

## Question 1: Why is `useSyncExternalStore` preferred over `useState` + `useEffect` when subscribing to Browser APIs?

### The Tearing & Stale-Read Problem
With `useState` + `useEffect`:
1. The component renders once with a stale initial value before `useEffect` subscribes.
2. In Concurrent Rendering (Transitions), an external mutation (`window.matchMedia`, `navigator.onLine`) mid-render can cause **tearing**—two components reading different values in the same frame.

### `useSyncExternalStore` Contract (`shared/dom-hooks/useOnlineStatus.ts`)
```ts
import { useSyncExternalStore } from 'react';

function subscribe(callback: () => void) {
  window.addEventListener('online', callback);
  window.addEventListener('offline', callback);
  return () => {
    window.removeEventListener('online', callback);
    window.removeEventListener('offline', callback);
  };
}

function getSnapshot() {
  return navigator.onLine;
}

function getServerSnapshot() {
  return true; // Deterministic SSR fallback
}

export function useOnlineStatus() {
  return useSyncExternalStore(subscribe, getSnapshot, getServerSnapshot);
}
```

### Critical Rules
1. `getSnapshot()` **must return a cached/primitive value** when nothing changed—returning a fresh `{ online: true }` object triggers an infinite render loop.
2. Always provide `getServerSnapshot` if your app uses SSR/prerendering, otherwise React throws on hydration.

---

## Question 2: How do you safely manage `IntersectionObserver` and `ResizeObserver` lifecycles in React 19?

### Common Mistakes
- Recreating the `Observer` on every render because `options` (`{ threshold: 0.5 }`) is an inline object.
- Forgetting `.disconnect()` on unmount, leaking detached DOM nodes.

### Clean `shared/dom-hooks/` Pattern (Callback Ref + Cleanup)
In React 19, callback `ref`s support **returning a cleanup function**, making observer hooks cleaner than `useEffect` + `useRef`:

```ts
// shared/dom-hooks/useElementWidth.ts
import { useCallback, useState } from 'react';

export function useElementWidth() {
  const [width, setWidth] = useState(0);

  const ref = useCallback((node: HTMLElement | null) => {
    if (!node) return;
    const observer = new ResizeObserver(([entry]) => {
      if (entry) setWidth(entry.contentRect.width);
    });
    observer.observe(node);

    // React 19 ref cleanup function!
    return () => observer.disconnect();
  }, []);

  return { ref, width };
}
```

For viewport visibility/infinite scroll sentinels, `react-intersection-observer` v11 provides a battle-tested `useInView` hook rewritten for React 17–19.

---

## Question 3: How does `BroadcastChannel` enable zero-backend cross-tab synchronization?

### Use Cases: Multi-Tab Logout & Cache Invalidation
When a user signs out in Tab A, Tab B should immediately clear sensitive UI without waiting for a 401 API failure:

```ts
// api/tabSyncChannel.ts (api/ or state/ adapter — zero ui/ imports)
export type TabEvent = { type: 'AUTH_LOGOUT' } | { type: 'CART_UPDATED' };

export function createTabSync(onEvent: (event: TabEvent) => void) {
  if (typeof BroadcastChannel === 'undefined') {
    return { publish: () => {}, close: () => {} };
  }

  const channel = new BroadcastChannel('app-sync-v1');
  channel.onmessage = (msg: MessageEvent<TabEvent>) => onEvent(msg.data);

  return {
    publish: (event: TabEvent) => channel.postMessage(event),
    close: () => channel.close(),
  };
}
```

> **Note**: `BroadcastChannel` only delivers messages to **other** tabs/windows of the same origin—never back to the sender tab itself.

---

## Question 4: How does Motion v15 (`motion/react`) animate mount/unmount transitions with `AnimatePresence`, and what breaks exit animations?

### Modern Import (`motion/react`)
In Motion v15 (formerly Framer Motion), import from `'motion/react'` strictly inside `ui/` or `shared/ui/`:

```tsx
// ui/ToastItem.tsx (pure ui/ component)
import { AnimatePresence, motion } from 'motion/react';

export interface ToastItemProps {
  toast: { id: string; message: string } | null;
}

export function ToastItem({ toast }: ToastItemProps) {
  return (
    <AnimatePresence mode="wait">
      {toast ? (
        <motion.div
          key={toast.id}
          initial={{ opacity: 0, y: 12 }}
          animate={{ opacity: 1, y: 0 }}
          exit={{ opacity: 0, y: -12 }}
          transition={{ duration: 0.18 }}
          role="status"
        >
          {toast.message}
        </motion.div>
      ) : null}
    </AnimatePresence>
  );
}
```

### Top 3 `AnimatePresence` Failure Modes
1. **Missing or Unstable `key`**: Without a unique `key` on the direct child of `<AnimatePresence>`, Motion cannot track which element is exiting.
2. **Wrapping Conditional Outside `<AnimatePresence>`**: `{isOpen && <AnimatePresence><motion.div /></AnimatePresence>}` unmounts `<AnimatePresence>` itself before the exit animation can run! `<AnimatePresence>` must stay mounted *outside* the conditional.
3. **Plain Wrapper Component Without `motion`**: A custom `<Card>` child inside `<AnimatePresence>` won't animate exit unless it renders a `motion.*` element or forwards props/ref.

---

## Question 5: How do you ensure animations respect `prefers-reduced-motion` and stay off the main-thread layout engine?

### 1. `<MotionConfig reducedMotion="user">`
Wrap your app shell in `<MotionConfig reducedMotion="user">`. Motion v15 automatically disables transform/layout motion for users with OS-level reduced motion enabled while preserving opacity fades.

### 2. GPU-Composited Properties Only
- **Animate**: `transform` (`x`, `y`, `scale`, `rotate`) and `opacity` — handled on the GPU compositor thread (zero layout/paint).
- **Avoid animating**: `width`, `height`, `top`, `left`, `margin` — triggers synchronous layout recalculation on every 16.6ms frame, degrading INP and FPS. Use Motion's `layout` prop (FLIP technique via transforms) when size changes must animate.

---

## Quick-Check Interview Traps

<details>
<summary>Trap 1: Can `localStorage` changes in the *same* tab trigger the `window` `'storage'` event?</summary>

No! The native `'storage'` event only fires in **other** tabs of the same origin. For same-tab reactivity, wrap writes in a custom event or Zustand store, and use `'storage'` / `BroadcastChannel` for cross-tab sync.

</details>

<details>
<summary>Trap 2: How do you reduce Motion v15 bundle size in a performance-critical app?</summary>

Use `<LazyMotion features={domAnimation}>` with `m.div` instead of full `motion.div` to tree-shake drag/3D/layout features out of the initial bundle.

</details>

---

**Navigation:** [← Previous: RHF & Forms Q&A](./13-rhf-and-forms-qa.md) | [Module Index](./README.md) | [Next: Layered Architecture & ViewModels Q&A →](./15-layered-architecture-and-viewmodels-qa.md)
