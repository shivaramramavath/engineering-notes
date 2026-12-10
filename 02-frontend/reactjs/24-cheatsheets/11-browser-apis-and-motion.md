# Browser APIs & Motion (`motion/react`) Cheatsheet

> **Version baseline:** React 19.3 (`useSyncExternalStore`) | `motion` v15.0.x (`motion/react`) | `react-intersection-observer` v11.0.1 | **Layer:** `shared/dom-hooks/` & `ui/`

---

## 1. `useSyncExternalStore` for External Browser Stores (`shared/dom-hooks/`)

Use `useSyncExternalStore(subscribe, getSnapshot, getServerSnapshot)` instead of `useState` + `useEffect` for browser globals so concurrent rendering never tears.

```ts
// shared/dom-hooks/useMediaQuery.ts
import { useSyncExternalStore } from 'react';

export function useMediaQuery(query: string): boolean {
  return useSyncExternalStore(
    (onStoreChange) => {
      const mql = window.matchMedia(query);
      mql.addEventListener('change', onStoreChange);
      return () => mql.removeEventListener('change', onStoreChange);
    },
    () => window.matchMedia(query).matches,
    () => false // SSR snapshot
  );
}
```

---

## 2. `IntersectionObserver` & `ResizeObserver` Neutral Hooks

Encapsulate DOM observers in `shared/dom-hooks/` with zero business logic so `ui/` components can observe visibility or element dimensions cleanly.

```ts
// shared/dom-hooks/useInView.ts (callback-ref pattern handles conditional nodes)
import { useCallback, useEffect, useState } from 'react';

export function useInView(options?: IntersectionObserverInit) {
  const [node, setNode] = useState<Element | null>(null);
  const [inView, setInView] = useState(false);

  const ref = useCallback((el: Element | null) => setNode(el), []);

  useEffect(() => {
    if (!node) return;
    const observer = new IntersectionObserver(([entry]) => {
      setInView(entry.isIntersecting);
    }, options);
    observer.observe(node);
    return () => observer.disconnect();
  }, [node, options?.rootMargin, options?.threshold]);

  return { ref, inView };
}
```

> **Ecosystem note:** For production edge cases, `react-intersection-observer` v11.0.1 and `react-resize-detector` (bundled TS types—do not install `@types/react-resize-detector`) fit directly in `shared/dom-hooks/`.

---

## 3. `BroadcastChannel` Multi-Tab Sync (`shared/dom-hooks/` or `state/`)

```ts
import { useEffect, useEffectEvent } from 'react';

export function useBroadcastChannel<T>(channelName: string, onMessage: (data: T) => void) {
  const handleMessage = useEffectEvent(onMessage);

  useEffect(() => {
    if (typeof BroadcastChannel === 'undefined') return;
    const channel = new BroadcastChannel(channelName);
    channel.onmessage = (event: MessageEvent<T>) => handleMessage(event.data);
    return () => channel.close();
  }, [channelName]);

  const post = (data: T) => {
    if (typeof BroadcastChannel === 'undefined') return;
    const channel = new BroadcastChannel(channelName);
    channel.postMessage(data);
    channel.close();
  };

  return { post };
}
```

---

## 4. `motion/react` v15 Essentials (`ui/` Layer)

Import from `'motion/react'` (not `'framer-motion'`). Animations are purely presentational and belong in `ui/`.

```tsx
import { motion } from 'motion/react';

export function FadeSlideCard({ children }: { children: React.ReactNode }) {
  return (
    <motion.div
      initial={{ opacity: 0, y: 12 }}
      animate={{ opacity: 1, y: 0 }}
      exit={{ opacity: 0, y: -8 }}
      transition={{ duration: 0.2, ease: 'easeOut' }}
      whileHover={{ scale: 1.01 }}
      whileTap={{ scale: 0.99 }}
    >
      {children}
    </motion.div>
  );
}
```

---

## 5. `AnimatePresence` & Layout Animations (`layout`, `layoutId`)

```tsx
import { AnimatePresence, motion } from 'motion/react';

export function ToastStack({ items }: { items: readonly { id: string; text: string }[] }) {
  return (
    // mode="popLayout" keeps exiting items out of flow so siblings animate smoothly
    <AnimatePresence mode="popLayout">
      {items.map((item) => (
        <motion.div
          key={item.id}
          layout
          initial={{ opacity: 0, scale: 0.95 }}
          animate={{ opacity: 1, scale: 1 }}
          exit={{ opacity: 0, scale: 0.95 }}
        >
          {item.text}
        </motion.div>
      ))}
    </AnimatePresence>
  );
}
```

- **`mode="wait"`:** Exit animation finishes before entering component mounts (good for route/tab swaps).
- **`layoutId="active-tab-pill"`:** Shared-element morphing between two mounted `<motion.div>`s across state changes.

---

## 6. Reduced Motion & GPU Performance

1. **Respect OS preference globally:** Wrap the app root in `<MotionConfig reducedMotion="user">` so `motion/react` automatically disables transform/layout motion when `prefers-reduced-motion: reduce` is enabled.
2. **Manual branch:** Use `const shouldReduce = useReducedMotion();` in `ui/` to swap slide animations for instant opacity fades.
3. **Animate compositor-only properties:** Prefer `x`, `y`, `scale`, `rotate`, and `opacity` (`transform` + `opacity`) over `width`, `height`, `top`, or `left` to avoid layout thrashing.

---

**Navigation:** [← Previous: Layered Architecture & ViewModels](./10-layered-architecture-and-viewmodels.md) | [Module Index](./README.md)
