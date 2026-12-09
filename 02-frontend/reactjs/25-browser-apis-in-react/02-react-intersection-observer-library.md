# `react-intersection-observer` Library (`v11.0.1`)

- **Topic**: `25-browser-apis-in-react`
- **React version**: React 19+ (supports React 17–19)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, `react-intersection-observer` 11.0.1, Playwright
- **Bundle / compiler notes**: ~1.5 KB gzipped; tree-shakeable ESM exports (`useInView`, `<InView>`). v11.0.1 features a ground-up observer lifecycle rewrite that pools `IntersectionObserver` instances by configuration tuple.

---

## 1. Concept Overview

While building your own `useIntersectionObserver` hook in `shared/dom-hooks/` is great for simple cases, production feeds with hundreds of observed items benefit from **observer pooling**. Creating 200 separate `IntersectionObserver` instances wastes browser memory; `react-intersection-observer` (`v11.0.1`) solves this by sharing a single `IntersectionObserver` instance per unique `{ root, rootMargin, threshold }` configuration.

In plain words: `react-intersection-observer` gives you a battle-tested `useInView` hook (and `<InView>` render-prop component) with:
- Automatic **callback-ref** attachment (works even when the target element mounts conditionally after an async load).
- Built-in `triggerOnce`, `skip`, `delay`, `initialInView`, and `fallbackInView` (for SSR / unsupported browsers).
- Official Vitest/Jest test helpers (`mockAllIsIntersecting`) so you don't have to hand-roll `IntersectionObserver` mocks in every test file.

```mermaid
flowchart LR
    C1["Card 1 (ref)"] --> POOL["Observer Pool (rootMargin: 100px)"]
    C2["Card 2 (ref)"] --> POOL
    C3["Card 3 (ref)"] --> POOL
    POOL -->|"react-intersection-observer v11"| HOOK["shared/dom-hooks/useElementInView"]
    HOOK --> UI["ui/ Card / Sentinel"]
```

In our layered architecture, we wrap `useInView` inside `shared/dom-hooks/` (or use it directly in `shared/dom-hooks/`), keeping `features/*/ui/` decoupled from third-party library specifics if we ever swap implementations.

---

## 2. Key Mechanics & Architecture

### Why Callback Refs Matter

A common bug with naive `useRef` hooks is that if the target element is conditionally rendered (e.g., `if (isLoading) return <Spinner />; return <div ref={ref} />`), `useEffect` runs on the first mount when `ref.current` is `null` and never re-runs when `<div>` appears. `useInView` returns a **callback ref** `(node: Element | null) => void` that React invokes the exact moment the DOM node attaches or detaches.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Callback `ref` attaches/detaches during **Commit Phase** (`commitAttachRef` / `commitDetachRef`); state updates from observer callbacks run asynchronously. |
| **Batching Semantics** | Pooled observer callbacks trigger batched React 19 state updates across all intersecting components. |
| **StrictMode Behavior** | v11.0.1's lifecycle rewrite handles React 19 StrictMode's double ref-attach/detach cleanly without leaving stale entries in the pool. |
| **React Compiler Impact** | `useInView` returns a stable `[ref, inView, entry]` tuple/object; React Compiler 1.0 memoizes downstream JSX automatically. |

---

## 3. Real-World Code Examples

### 3.1 Wrapping `useInView` in `shared/dom-hooks/` (Replaceability Port)

```ts
// src/shared/dom-hooks/useElementInView.ts
import { useInView, type IntersectionOptions } from 'react-intersection-observer';

export interface ElementInViewOptions {
  rootMargin?: string;
  threshold?: number | number[];
  triggerOnce?: boolean;
  skip?: boolean;
  initialInView?: boolean;
}

export function useElementInView(options: ElementInViewOptions = {}) {
  const { ref, inView, entry } = useInView({
    rootMargin: options.rootMargin ?? '0px',
    threshold: options.threshold ?? 0,
    triggerOnce: options.triggerOnce ?? false,
    skip: options.skip ?? false,
    initialInView: options.initialInView ?? false,
    fallbackInView: false,
  } satisfies IntersectionOptions);

  return { ref, inView, entry };
}
```

### 3.2 Pure `ui/` Sentinel Consuming the Neutral Hook

```tsx
// src/shared/ui/FeedSentinel.tsx
import { useEffect, useEffectEvent } from 'react';
import { useElementInView } from '../dom-hooks/useElementInView';

export interface FeedSentinelProps {
  hasMore: boolean;
  isLoading: boolean;
  onReachEnd: () => void;
}

export function FeedSentinel({ hasMore, isLoading, onReachEnd }: FeedSentinelProps) {
  const { ref, inView } = useElementInView({
    rootMargin: '300px 0px',
    skip: !hasMore || isLoading,
  });

  const handleReachEnd = useEffectEvent(onReachEnd);

  useEffect(() => {
    if (inView && hasMore && !isLoading) {
      handleReachEnd();
    }
  }, [inView, hasMore, isLoading]);

  if (!hasMore) return null;

  return (
    <div ref={ref} role="status" aria-live="polite" className="py-6 text-center text-sm text-slate-500">
      {isLoading ? 'Loading next batch...' : 'End of current batch'}
    </div>
  );
}
```

### 3.3 Using `onChange` Callback Directly (Zero Extra `useEffect`)

`useInView` also supports an `onChange(inView, entry)` option, which avoids an extra render-then-effect cycle for analytics impressions:

```tsx
// src/features/catalog/ui/TrackedProductCard.tsx
import { useInView } from 'react-intersection-observer';

export interface TrackedProductCardProps {
  id: string;
  title: string;
  priceFormatted: string;
  onImpression: (id: string) => void;
}

export function TrackedProductCard({
  id,
  title,
  priceFormatted,
  onImpression,
}: TrackedProductCardProps) {
  const { ref } = useInView({
    threshold: 0.5,
    triggerOnce: true,
    onChange: (inView) => {
      if (inView) onImpression(id);
    },
  });

  return (
    <article ref={ref} className="rounded-lg border p-4">
      <h3 className="font-semibold">{title}</h3>
      <p className="text-sm text-slate-600">{priceFormatted}</p>
    </article>
  );
}
```

### 3.4 Failure Mode & Fix: Merging `useInView`'s `ref` with Your Own `ref`

```tsx
// BAD: Overwriting ref loses either your local ref or useInView's callback ref
// <div ref={localRef} ref={inViewRef} /> // Syntax error / overwritten prop
```

**Fix (React 19):** Compose both refs cleanly with a React 19 ref cleanup callback or `useMergeRefs`:

```tsx
function mergeRefs<T>(...refs: Array<React.Ref<T> | undefined>) {
  return (node: T | null) => {
    for (const ref of refs) {
      if (typeof ref === 'function') ref(node);
      else if (ref && typeof ref === 'object') {
        (ref as React.RefObject<T | null>).current = node;
      }
    }
  };
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Importing `useInView` with `fallbackInView: true` for infinite scroll | Causes SSR or unsupported browsers to immediately trigger `onReachEnd` on mount. | Keep `fallbackInView: false` for pagination sentinels; use `true` only for critical above-the-fold content. |
| Destructuring `inView` without attaching `ref` to a DOM element | Observer has no target node, so `inView` stays `initialInView` forever. | Always attach `ref` to a real DOM element (or a React 19 component forwarding `ref` prop). |
| Calling `fetchNextPage` inside `onChange` directly from `api/` inside `ui/` | Violates `RR_ARCHITECTURE_RULES.md` (`ui/` must not import `api/`). | Pass `onImpression` / `onReachEnd` callbacks from `model/` view-model into `ui/`. |
| Forgetting to reset `mockAllIsIntersecting` between Vitest tests | Pooled mock observers leak state across test cases. | Call `resetIntersectionMocking()` in `afterEach` when using `react-intersection-observer/test-utils`. |
| Wrapping `<InView>` around a component that doesn't accept `ref` | `InView` needs a DOM node; custom components in React 18 needed `forwardRef`. | In React 19, accept `ref` as a regular prop on custom components. |
| Passing unstable inline `rootMargin` strings or `threshold` arrays | Creates unnecessary observer pool entries. | Use constant `threshold` values or module-level constants. |

---

## 5. React Internals: Beneath the Abstraction

In `react-intersection-observer` v11.0.1, `useInView` maintains a module-level `Map<Element, ObserverInstance>` keyed by serialized options (`root`, `rootMargin`, `threshold`). When React invokes the callback `ref(node)` during the Commit Phase, the library looks up or creates the shared `IntersectionObserver` and calls `observe(node)`. When `ref(null)` is called on unmount (or StrictMode cleanup), it calls `unobserve(node)` and deletes the pooled observer once its target count reaches zero.

---

## 6. Performance, Bundling & React Compiler

- **Pooling wins at scale**: 100 cards sharing `{ threshold: 0.5 }` use **1** `IntersectionObserver` instead of 100.
- **Zero-rerender tracking with `onChange`**: When you only need to fire an analytics callback (`onImpression`) and don't need to re-render the card UI, omit reading `inView` in JSX or rely on `onChange`—avoiding unnecessary component re-renders.
- **Bundle size**: `react-intersection-observer` v11.0.1 is ~1.5 KB min+gzip with zero runtime dependencies.

---

## 7. Accessibility (a11y) & Usability

- **Focus preservation**: Infinite-scroll sentinels using `useInView` must never steal focus when new items append above or below.
- **Status announcements**: Pair `<FeedSentinel />` with `role="status"` and `aria-live="polite"` so screen-reader users hear loading feedback without interruption.
- **Skeleton sizing**: Provide explicit height/aspect-ratio placeholders for lazy-loaded `<InView>` blocks to avoid layout shifts (CLS).

---

## 8. Testing & Verification Patterns

### 8.1 Vitest Testing with `react-intersection-observer/test-utils`

`react-intersection-observer` ships official test utilities (`mockAllIsIntersecting`, `mockIsIntersecting`, `setupIntersectionMocking`, `resetIntersectionMocking`):

```tsx
// src/shared/ui/__tests__/FeedSentinel.test.tsx
import { render, screen } from '@testing-library/react';
import {
  mockAllIsIntersecting,
  resetIntersectionMocking,
  setupIntersectionMocking,
} from 'react-intersection-observer/test-utils';
import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest';
import { FeedSentinel } from '../FeedSentinel';

beforeEach(() => {
  setupIntersectionMocking(vi.fn);
});

afterEach(() => {
  resetIntersectionMocking();
});

describe('FeedSentinel', () => {
  it('calls onReachEnd when sentinel enters viewport', () => {
    const onReachEnd = vi.fn();
    render(<FeedSentinel hasMore isLoading={false} onReachEnd={onReachEnd} />);

    mockAllIsIntersecting(false);
    expect(onReachEnd).not.toHaveBeenCalled();

    mockAllIsIntersecting(true);
    expect(onReachEnd).toHaveBeenCalledTimes(1);
    expect(screen.getByRole('status')).toHaveTextContent('End of current batch');
  });
});
```

### 8.2 Playwright Real-Browser Verification Notes

In Playwright:
- Verify that scrolling down a 50-item list triggers `onReachEnd` at `300px` before the bottom (`rootMargin: '300px 0px'`).
- Verify `TrackedProductCard` fires `onImpression` **exactly once** even if the user scrolls past the card, back up, and down again (`triggerOnce: true`).

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React / Library Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **v8 / v9 (React 17–18)** | `useInView` + `<InView>` | Required `forwardRef` on custom child components; occasional StrictMode double-fire edge cases. |
| **v10** | ESM-first, `skip` option | Improved TypeScript types and SSR fallback handling. |
| **v11.0.1 (React 17–19)** | Ground-up observer lifecycle rewrite | Built specifically for React 19 StrictMode & Concurrent rendering; works seamlessly with React 19 `ref` prop. |

---

## 10. Security & Hardening

- **Impression fraud / duplicate beacons**: `triggerOnce: true` prevents client-side re-fires on scroll, but always validate impression tokens server-side.
- **No dynamic script injection**: Never use `onChange` visibility to dynamically `eval` or inject untrusted HTML snippets.

---

## 11. Real-World Case Study

A media streaming platform renders a 300-tile catalog grid where each tile auto-previews on visibility and logs an impression. Initially, 300 custom `useEffect` observers caused noticeable memory overhead on low-end mobile devices. Switching `shared/dom-hooks/useElementInView` to wrap `react-intersection-observer` v11.0.1 pooled all 300 tiles into **2** shared observers (one for `threshold: 0.5` impressions, one for `rootMargin: '200px'` image preloading), cutting observer allocations by 99% while keeping `ui/` components unchanged.

---

## 12. Interview Q&A

<details>
<summary>1. What is the main advantage of `react-intersection-observer` over a basic custom `useEffect` hook?</summary>

Observer pooling and callback-ref handling. It shares a single `IntersectionObserver` across all elements with matching options and attaches cleanly even if the target element mounts conditionally.

</details>

<details>
<summary>2. Why wrap `useInView` inside `shared/dom-hooks/` instead of importing it everywhere?</summary>

Wrapping behind a neutral hook (`useElementInView`) keeps `ui/` decoupled from the third-party package, making upgrades, mocks, or replacement trivial without touching feature components.

</details>

<details>
<summary>3. How does `useInView`'s `onChange` option improve performance?</summary>

If you only need to trigger a side-effect callback (like analytics) and don't read `inView` in JSX, `onChange` lets you react to visibility changes without triggering an extra React re-render.

</details>

<details>
<summary>4. What does `triggerOnce: true` do?</summary>

Once `inView` becomes `true`, the library unobserves the element and keeps `inView` as `true` for the rest of the component's lifetime.

</details>

<details>
<summary>5. When should you set `fallbackInView: true` vs `false`?</summary>

Set `true` for above-the-fold lazy content that must still appear if `IntersectionObserver` is unavailable. Set `false` for infinite-scroll sentinels so SSR or unsupported environments don't loop infinitely.

</details>

<details>
<summary>6. How do you test `useInView` in Vitest without writing your own `IntersectionObserver` mock?</summary>

Use `setupIntersectionMocking(vi.fn)`, `mockAllIsIntersecting(true/false)`, and `resetIntersectionMocking()` from `react-intersection-observer/test-utils`.

</details>

<details>
<summary>7. Why did `react-intersection-observer` v11.0.1 rewrite its observer lifecycle?</summary>

To cleanly handle React 18/19 StrictMode double-mount/unmount cycles and Concurrent React callback-ref semantics without leaking pooled observers.

</details>

<details>
<summary>8. How do you combine `useInView`'s `ref` with another `ref` (e.g. for focus management) in React 19?</summary>

Write a small `mergeRefs` callback that forwards the DOM `node` to both your local `RefObject` and `useInView`'s callback `ref`.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Render a lazy-loaded video poster with `useElementInView`</summary>

Use `triggerOnce: true` and `rootMargin: '150px'` to mount a `<video>` element only when near the viewport.

```tsx
import { useElementInView } from '../../../shared/dom-hooks/useElementInView';

export function LazyVideo({ src, poster }: { src: string; poster: string }) {
  const { ref, inView } = useElementInView({ rootMargin: '150px', triggerOnce: true });
  return (
    <div ref={ref} className="aspect-video bg-slate-900">
      {inView ? <video src={src} poster={poster} controls className="h-full w-full" /> : null}
    </div>
  );
}
```

</details>

<details>
<summary>Exercise 2 (Easy): Build a pure `ui/` component using `onChange` for analytics</summary>

Create an `AdSlot` component that calls `onViewable(slotId)` once when 50% visible.

```tsx
import { useInView } from 'react-intersection-observer';

export function AdSlot({ slotId, onViewable }: { slotId: string; onViewable: (id: string) => void }) {
  const { ref } = useInView({
    threshold: 0.5,
    triggerOnce: true,
    onChange: (inView) => {
      if (inView) onViewable(slotId);
    },
  });
  return <aside ref={ref} aria-label="Sponsored" className="h-32 border p-4">Ad {slotId}</aside>;
}
```

</details>

<details>
<summary>Exercise 3 (Medium): Merge `useInView` ref with a focusable `RefObject`</summary>

Build a `FocusableSection` that exposes a `ref` prop (React 19 style) while also tracking `inView`.

```tsx
import { useInView } from 'react-intersection-observer';

export function FocusableSection({
  ref,
  children,
}: {
  ref?: React.Ref<HTMLElement>;
  children: React.ReactNode;
}) {
  const { ref: inViewRef, inView } = useInView({ threshold: 0.2 });

  const setRefs = (node: HTMLElement | null) => {
    inViewRef(node);
    if (typeof ref === 'function') ref(node);
    else if (ref) ref.current = node;
  };

  return (
    <section ref={setRefs} tabIndex={-1} data-visible={inView}>
      {children}
    </section>
  );
}
```

</details>

<details>
<summary>Exercise 4 (Medium): Test `TrackedProductCard` with `mockIsIntersecting`</summary>

Write a Vitest test asserting `onImpression` fires once even if `mockAllIsIntersecting(true)` is called twice.

```tsx
import { render, screen } from '@testing-library/react';
import { mockAllIsIntersecting, resetIntersectionMocking, setupIntersectionMocking } from 'react-intersection-observer/test-utils';
import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest';
import { TrackedProductCard } from '../TrackedProductCard';

beforeEach(() => setupIntersectionMocking(vi.fn));
afterEach(() => resetIntersectionMocking());

describe('TrackedProductCard', () => {
  it('fires onImpression only once', () => {
    const onImpression = vi.fn();
    render(<TrackedProductCard id="p1" title="Keyboard" priceFormatted="$99" onImpression={onImpression} />);
    mockAllIsIntersecting(true);
    mockAllIsIntersecting(false);
    mockAllIsIntersecting(true);
    expect(onImpression).toHaveBeenCalledTimes(1);
    expect(screen.getByText('Keyboard')).toBeInTheDocument();
  });
});
```

</details>

<details>
<summary>Exercise 5 (Hard): Pause a `skip`-controlled sentinel when an error occurs</summary>

Extend `FeedSentinel` with an `hasError: boolean` prop so `skip` disables observation when an error banner is shown, and resumes when the user clicks "Retry".

```tsx
export function ResilientSentinel({
  hasMore,
  isLoading,
  hasError,
  onReachEnd,
}: {
  hasMore: boolean;
  isLoading: boolean;
  hasError: boolean;
  onReachEnd: () => void;
}) {
  const { ref, inView } = useElementInView({ skip: !hasMore || isLoading || hasError });
  // When hasError is true, observer pauses; clicking Retry resets hasError in model/
  return (
    <div ref={ref} data-in-view={inView}>
      {hasError ? <button type="button" onClick={onReachEnd}>Retry</button> : null}
    </div>
  );
}
```

</details>

<details>
<summary>Exercise 6 (Hard): Design a layered infinite feed (`domain/` -> `model/` -> `ui/`)</summary>

Show how `model/useCatalogFeedViewModel.ts` connects a `CatalogApi` to `FeedSentinel` without `ui/` knowing about pagination cursors.

```tsx
// model/useCatalogFeedViewModel.ts
export function useCatalogFeedViewModel(queryResult: {
  items: Array<{ id: string; title: string }>;
  hasNextPage: boolean;
  isFetchingNextPage: boolean;
  fetchNextPage: () => void;
}) {
  return {
    items: queryResult.items,
    sentinelProps: {
      hasMore: queryResult.hasNextPage,
      isLoading: queryResult.isFetchingNextPage,
      onReachEnd: queryResult.fetchNextPage,
    },
  };
}
```

</details>

---

**Navigation:** [← Previous: Intersection Observer](./01-intersection-observer.md) | [Module Index](./README.md) | [Next: Resize Observer →](./03-resize-observer.md)
