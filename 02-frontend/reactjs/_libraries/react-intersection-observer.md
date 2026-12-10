# React Intersection Observer (`react-intersection-observer`)

- **Category**: Browser APIs
- **Package**: `react-intersection-observer`
- **Version tested**: `11.0.1` (verified late 2026)
- **Maintenance status**: Active
- **Architecture layer**: `shared/dom-hooks/` | `ui/`

---

## 1. Purpose & When to Use (and Not Use)

`react-intersection-observer` provides a React-idiomatic hook (`useInView`) and declarative component (`<InView>`) around the browser's `IntersectionObserver` API. Version `11.0.1` features a ground-up observer lifecycle rewrite for React 17–19, automatically deduplicating observer instances that share the same `root`, `rootMargin`, and `threshold` options.

**Use it when:**
- Implementing infinite scroll sentinels at the bottom of a list.
- Triggering lazy media loading, scroll-reveal animations, or section-active navigation indicators.
- Tracking impression analytics when an element enters the viewport (`triggerOnce: true`).

**Do NOT use it when:**
- You only need native image/iframe lazy loading — `<img loading="lazy" />` and `<iframe loading="lazy" />` require zero JavaScript.
- You are virtualizing a large list of 500+ items — use `@tanstack/react-virtual` instead of attaching hundreds of observers.
- You need element dimensions rather than viewport visibility — use `ResizeObserver` (`react-resize-detector`).

---

## 2. Installation & Setup

```bash
npm install react-intersection-observer
```

- Bundled TypeScript types are included; no `@types/*` package is needed.
- For Vitest/jsdom unit tests that mount components using `useInView`, mock `IntersectionObserver` or use `react-intersection-observer/test-utils` (`mockAllIsIntersecting`).

---

## 3. Minimal Layered Example

Wrap `useInView` in `shared/dom-hooks/` so `ui/` depends only on a neutral hook, and wire pagination triggers through `model/`.

```ts
// src/shared/dom-hooks/useInfiniteSentinel.ts
import { useInView } from 'react-intersection-observer';

export interface UseInfiniteSentinelOptions {
  enabled: boolean;
  rootMargin?: string;
}

export function useInfiniteSentinel({
  enabled,
  rootMargin = '200px 0px',
}: UseInfiniteSentinelOptions) {
  const { ref, inView } = useInView({
    rootMargin,
    threshold: 0,
    skip: !enabled,
  });

  return { sentinelRef: ref, isIntersecting: inView };
}
```

```tsx
// src/features/feed/ui/FeedList.tsx — UI only (no api/, state/, or model/ imports)
import { useEffect } from 'react';
import { useInfiniteSentinel } from '@/shared/dom-hooks/useInfiniteSentinel';

export interface FeedItemView {
  id: string;
  title: string;
}

export interface FeedListProps {
  items: FeedItemView[];
  hasNextPage: boolean;
  isFetchingNextPage: boolean;
  onLoadMore: () => void;
}

export function FeedList({
  items,
  hasNextPage,
  isFetchingNextPage,
  onLoadMore,
}: FeedListProps) {
  const { sentinelRef, isIntersecting } = useInfiniteSentinel({
    enabled: hasNextPage && !isFetchingNextPage,
  });

  useEffect(() => {
    if (isIntersecting) {
      onLoadMore();
    }
  }, [isIntersecting, onLoadMore]);

  return (
    <section aria-label="Activity feed" className="space-y-3">
      {items.map((item) => (
        <article key={item.id} className="rounded-lg border p-4">
          {item.title}
        </article>
      ))}
      {hasNextPage && (
        <div ref={sentinelRef} className="py-4 text-center text-sm text-slate-500">
          {isFetchingNextPage ? 'Loading more…' : 'Scroll to load more'}
        </div>
      )}
    </section>
  );
}
```

---

## 4. Key API Reference

| Export / Hook / Component | Role | Layer | Notes |
| :--- | :--- | :--- | :--- |
| `useInView(options)` | Returns `{ ref, inView, entry }` | `shared/dom-hooks/` | Callback `ref` safely handles conditional/remounted DOM nodes |
| `<InView>` | Render-prop wrapper around `useInView` | `ui/` | Useful for declarative list items without creating subcomponents |
| `onChange(inView, entry)` | Event callback option in `useInView` | `shared/dom-hooks/` | Fires only on intersection transitions; avoids extra `useEffect` |
| `triggerOnce` | Disconnects observer after first `inView: true` | `shared/dom-hooks/` | Ideal for one-shot reveal animations or impression tracking |
| `skip` | Temporarily disables observation | `shared/dom-hooks/` | Set `skip: !hasNextPage` to avoid idle observers |
| `mockAllIsIntersecting(bool)` | Test helper from `react-intersection-observer/test-utils` | Test files | Simulates viewport entry/exit in Vitest + jsdom |

---

## 5. Gotchas & Common Mistakes

- **Passing a `useRef` object instead of the returned callback `ref`:** `useInView` returns a callback ref function (`(node?: Element | null) => void`). Always attach `ref={ref}` directly (or compose refs if you also need a local `RefObject`).
- **Triggering duplicate fetches on fast scroll:** Without `skip: isFetchingNextPage` or a guard in `onLoadMore`, a sentinel remaining in view after a page resolves can fire `onLoadMore` multiple times.
- **Animating the observed element out of view:** If you apply `transform: translateY(...)` or `scale(0)` on the same node being observed, the observer measures the transformed bounding box and can flicker between `true` and `false`. Observe a non-transformed outer wrapper instead.
- **Unstable `rootMargin` or `threshold` array literals:** Passing a new inline array like `threshold: [0, 0.5, 1]` on every render forces observer re-registration unless memoized or handled by React Compiler.

---

## 6. Layer Fit & Replaceability

`react-intersection-observer` belongs in `shared/dom-hooks/` (or `ui/` for pure visual reveal wrappers). It must never import `api/` or `state/` directly—when an element enters the viewport, the `ui/` component invokes a callback prop (`onLoadMore`, `onImpression`) provided by the `model/` view-model. Wrapping `useInView` behind `shared/dom-hooks/useInfiniteSentinel` makes it trivial to swap in a custom `IntersectionObserver` hook later without touching feature components.

---

## 7. Official Links & Further Reading

- [Official Docs (`react-intersection-observer` on GitHub)](https://github.com/thebuilder/react-intersection-observer)
- Deep dive in this track: [Intersection Observer in React](../25-browser-apis-in-react/01-intersection-observer.md) and [`react-intersection-observer` Library Guide](../25-browser-apis-in-react/02-react-intersection-observer-library.md)
