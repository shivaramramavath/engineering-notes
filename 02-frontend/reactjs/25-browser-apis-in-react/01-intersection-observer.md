# Intersection Observer in React

- **Topic**: `25-browser-apis-in-react`
- **React version**: React 19+ (React 19.2+ for `useEffectEvent`, React 19 `ref` prop)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, Playwright
- **Bundle / compiler notes**: Zero external dependencies; native `IntersectionObserver` runs off the main scroll thread. React Compiler 1.0 memoizes callbacks, while `threshold` arrays should be stabilized or passed as primitives to avoid observer recreation.

---

## 1. Concept Overview

In plain words, `IntersectionObserver` is a browser API that **watches a DOM element and notifies you asynchronously when it enters or leaves the viewport** (or a scrollable container). Before `IntersectionObserver`, developers attached `scroll` event listeners and called `getBoundingClientRect()` on every frame, causing **layout thrashing** and janky scrolling.

With `IntersectionObserver`, the browser's compositor computes intersections off the main UI thread and invokes your callback only when visibility crosses your configured `threshold`.

```mermaid
flowchart LR
    VP["Viewport / Scroll Root (+ rootMargin)"] -->|intersects| OBS["IntersectionObserver"]
    EL["Target DOM Element (ref)"] --> OBS
    OBS -->|"isIntersecting, intersectionRatio"| HOOK["shared/dom-hooks/useIntersectionObserver"]
    HOOK -->|"lazy / infinite / scroll-spy / reveal / analytics"| UI["ui/ Presentational Components"]
```

In our architecture:
- **`shared/dom-hooks/useIntersectionObserver.ts`** provides a neutral, SSR-safe, StrictMode-safe hook returning `{ ref, isIntersecting, entry }`.
- **`ui/`** components use it for purely visual behaviors (reveal-on-scroll, lazy image loading, infinite-scroll sentinel) or receive `onIntersect` / `onVisible` callbacks via props from `model/`.

---

## 2. Key Mechanics & Architecture

### Core Configuration Options

- **`root`**: Scrollable ancestor element (`null` = browser viewport).
- **`rootMargin`**: CSS-like margin around the root (e.g., `'200px 0px'` to pre-load images 200px *before* they enter the screen).
- **`threshold`**: Number or array from `0` to `1` (e.g., `0.5` fires when 50% of the element is visible; `[0, 0.5, 1]` fires at each crossing).
- **`freezeOnceVisible`**: Custom hook flag that disconnects the observer after the first `isIntersecting === true` (ideal for lazy loading and reveal-on-scroll).

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Observer creation and `.observe(node)` run in `useEffect` (**Commit Phase**). Initial callback fires asynchronously when layout is ready. |
| **Batching Semantics** | State updates inside the `IntersectionObserver` callback are automatically batched in React 18+/19. |
| **StrictMode Behavior** | StrictMode runs `useEffect` setup -> `observer.disconnect()` -> setup again in dev; keeping `disconnect()` in cleanup guarantees zero leaked observers. |
| **React Compiler Impact** | Stabilizing `threshold` (e.g., `JSON.stringify(threshold)` or module-level constants) prevents `useEffect` from tearing down and recreating the observer when an inline array `[0, 0.5]` is passed. |

---

## 3. Real-World Code Examples

### 3.1 Neutral SSR-Safe Hook (`shared/dom-hooks/useIntersectionObserver.ts`)

```ts
// src/shared/dom-hooks/useIntersectionObserver.ts
import { useEffect, useRef, useState } from 'react';

export interface UseIntersectionObserverOptions {
  root?: Element | null;
  rootMargin?: string;
  threshold?: number | number[];
  freezeOnceVisible?: boolean;
  disabled?: boolean;
}

export function useIntersectionObserver<T extends Element = HTMLDivElement>({
  root = null,
  rootMargin = '0px',
  threshold = 0,
  freezeOnceVisible = false,
  disabled = false,
}: UseIntersectionObserverOptions = {}) {
  const ref = useRef<T | null>(null);
  const [entry, setEntry] = useState<IntersectionObserverEntry | null>(null);

  const frozen = freezeOnceVisible && entry?.isIntersecting === true;
  const thresholdKey = Array.isArray(threshold) ? threshold.join(',') : String(threshold);

  useEffect(() => {
    const node = ref.current;
    if (disabled || frozen || !node || typeof IntersectionObserver === 'undefined') {
      return;
    }

    const observer = new IntersectionObserver(
      ([nextEntry]) => {
        if (nextEntry) setEntry(nextEntry);
      },
      { root, rootMargin, threshold },
    );

    observer.observe(node);
    return () => observer.disconnect();
    // eslint-disable-next-line react-hooks/exhaustive-deps
  }, [root, rootMargin, thresholdKey, frozen, disabled]);

  return {
    ref,
    entry,
    isIntersecting: entry?.isIntersecting ?? false,
  };
}
```

### 3.2 Five Classic Use Cases in Pure `ui/` Components

#### (1) Lazy Loading Media + (2) Reveal on Scroll

```tsx
// src/shared/ui/RevealLazyImage.tsx
import { useIntersectionObserver } from '../dom-hooks/useIntersectionObserver';

export interface RevealLazyImageProps {
  src: string;
  alt: string;
  width: number;
  height: number;
}

export function RevealLazyImage({ src, alt, width, height }: RevealLazyImageProps) {
  const { ref, isIntersecting } = useIntersectionObserver<HTMLDivElement>({
    rootMargin: '150px 0px',
    freezeOnceVisible: true,
  });

  return (
    <div
      ref={ref}
      className={`transition-opacity duration-500 ${isIntersecting ? 'opacity-100' : 'opacity-0'}`}
    >
      {isIntersecting ? (
        <img src={src} alt={alt} width={width} height={height} />
      ) : (
        <div style={{ width, height }} aria-hidden="true" className="bg-slate-200" />
      )}
    </div>
  );
}
```

#### (3) Infinite-Scroll Sentinel

```tsx
// src/shared/ui/InfiniteScrollSentinel.tsx
import { useEffect, useEffectEvent } from 'react';
import { useIntersectionObserver } from '../dom-hooks/useIntersectionObserver';

export interface InfiniteScrollSentinelProps {
  hasNextPage: boolean;
  isFetchingNextPage: boolean;
  onLoadMore: () => void;
}

export function InfiniteScrollSentinel({
  hasNextPage,
  isFetchingNextPage,
  onLoadMore,
}: InfiniteScrollSentinelProps) {
  const { ref, isIntersecting } = useIntersectionObserver<HTMLDivElement>({
    rootMargin: '250px 0px',
    disabled: !hasNextPage || isFetchingNextPage,
  });

  const handleLoadMore = useEffectEvent(onLoadMore);

  useEffect(() => {
    if (isIntersecting && hasNextPage && !isFetchingNextPage) {
      handleLoadMore();
    }
  }, [isIntersecting, hasNextPage, isFetchingNextPage]);

  if (!hasNextPage) return null;

  return (
    <div ref={ref} role="status" aria-live="polite" className="py-4 text-center text-sm text-slate-500">
      {isFetchingNextPage ? 'Loading more items...' : 'Scroll to load more'}
    </div>
  );
}
```

#### (4) Scroll-Spy Section + (5) Viewability Analytics

```tsx
// src/features/docs/ui/ObservedSection.tsx
import { useEffect, useEffectEvent } from 'react';
import { useIntersectionObserver } from '../../../shared/dom-hooks/useIntersectionObserver';

export interface ObservedSectionProps {
  id: string;
  title: string;
  onActiveChange?: (id: string) => void;
  onViewed?: (id: string) => void;
  children: React.ReactNode;
}

export function ObservedSection({
  id,
  title,
  onActiveChange,
  onViewed,
  children,
}: ObservedSectionProps) {
  // Scroll-spy: center band of viewport (-40% top and bottom)
  const { ref: spyRef, isIntersecting: isCentered } = useIntersectionObserver<HTMLElement>({
    rootMargin: '-40% 0px -40% 0px',
    threshold: 0,
  });

  // Viewability analytics: at least 50% visible, fire once
  const { ref: viewRef, isIntersecting: isViewed } = useIntersectionObserver<HTMLDivElement>({
    threshold: 0.5,
    freezeOnceVisible: true,
  });

  const notifyActive = useEffectEvent(() => onActiveChange?.(id));
  const notifyViewed = useEffectEvent(() => onViewed?.(id));

  useEffect(() => {
    if (isCentered) notifyActive();
  }, [isCentered]);

  useEffect(() => {
    if (isViewed) notifyViewed();
  }, [isViewed]);

  return (
    <section ref={spyRef} id={id} aria-labelledby={`${id}-heading`} className="py-8">
      <div ref={viewRef}>
        <h2 id={`${id}-heading`} className="text-xl font-semibold">{title}</h2>
        {children}
      </div>
    </section>
  );
}
```

### 3.3 Failure Mode & Fix: Infinite Observer Recreation

Passing an inline array literal `threshold: [0, 0.25, 0.5]` directly in `useEffect` dependencies causes React to see a new array reference every render, disconnecting and re-observing on every render. Normalizing `thresholdKey = Array.isArray(threshold) ? threshold.join(',') : String(threshold)` eliminates this thrashing.

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Passing inline `threshold: [0, 0.5]` directly into `useEffect` deps | New array reference every render recreates `IntersectionObserver` continuously. | Normalize `threshold` to a string key or define `const THRESHOLDS = [0, 0.5]` at module scope. |
| Calling `fetchNextPage()` directly inside `ui/` sentinel | Violates `RR_ARCHITECTURE_RULES.md`; `ui/` must not import TanStack Query. | Pass `onLoadMore` callback prop from `model/` view-model to `ui/` sentinel. |
| Firing viewability analytics inside render when `isIntersecting` is true | Render can run multiple times in Concurrent React / StrictMode. | Trigger `onViewed` inside `useEffect` guarded by `freezeOnceVisible: true`. |
| Using `IntersectionObserver` without checking `typeof IntersectionObserver !== 'undefined'` | Crashes during SSR (Node.js) or older test environments. | Guard inside `useEffect` and default `isIntersecting` to `false`. |
| Setting `threshold: 1.0` on a tall element | An element taller than the viewport can *never* be 100% visible, so the callback never fires. | Use `threshold: 0.1` or `rootMargin` for tall sections. |
| Animating `display: none` targets | Elements with `display: none` have zero geometry and never intersect. | Use `opacity: 0` or a placeholder container with explicit dimensions. |

---

## 5. React Internals: Beneath the Abstraction

`IntersectionObserver` callbacks execute asynchronously in the browser's task queue after layout/paint. When `setEntry(nextEntry)` runs, React schedules a `DefaultLane` re-render on the Fiber hosting `useIntersectionObserver`. Using React 19.2's `useEffectEvent` inside `InfiniteScrollSentinel` ensures that `onLoadMore` always reads the latest `model/` closure without forcing the `useEffect` to re-run when `onLoadMore` identity changes.

---

## 6. Performance, Bundling & React Compiler

- **Scroll performance**: Zero main-thread `scroll` listeners; compositor handles bounding checks.
- **Observer pooling**: If you render 500 list items each with its own `IntersectionObserver`, consider sharing one observer instance per `{ root, rootMargin, threshold }` tuple (or using `react-intersection-observer` v11, covered in the next note).
- **Bundle impact**: 0 KB external library cost for the custom hook.

---

## 7. Accessibility (a11y) & Usability

- **Reduced motion**: When using `RevealLazyImage` or reveal-on-scroll, pair CSS transitions with `motion-reduce:transition-none` so users with `prefers-reduced-motion: reduce` do not experience disorienting fades or slides.
- **Infinite scroll fallback**: Always provide a keyboard-accessible "Load more" button or polite `aria-live="polite"` status region alongside the sentinel so keyboard and screen-reader users can reach footer content and know new items loaded.
- **Explicit dimensions**: Reserve `width` and `height` on lazy placeholders to prevent Cumulative Layout Shift (CLS).

---

## 8. Testing & Verification Patterns

### 8.1 Mocking `IntersectionObserver` in Vitest / `jsdom`

`jsdom` does not implement `IntersectionObserver`. Mock it cleanly in your test file or setup:

```tsx
// src/shared/dom-hooks/__tests__/useIntersectionObserver.test.tsx
import { act, render, screen } from '@testing-library/react';
import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest';
import { useIntersectionObserver } from '../useIntersectionObserver';

let observerCallback: IntersectionObserverCallback;
const disconnectMock = vi.fn();
const observeMock = vi.fn();

beforeEach(() => {
  vi.stubGlobal(
    'IntersectionObserver',
    vi.fn((cb: IntersectionObserverCallback) => {
      observerCallback = cb;
      return { observe: observeMock, disconnect: disconnectMock, unobserve: vi.fn(), takeRecords: () => [] };
    }),
  );
});

afterEach(() => {
  vi.unstubAllGlobals();
  vi.clearAllMocks();
});

function TestHarness() {
  const { ref, isIntersecting } = useIntersectionObserver({ freezeOnceVisible: true });
  return <div ref={ref}>{isIntersecting ? 'visible' : 'hidden'}</div>;
}

describe('useIntersectionObserver', () => {
  it('updates when intersection changes and freezes when freezeOnceVisible is true', () => {
    render(<TestHarness />);
    expect(screen.getByText('hidden')).toBeInTheDocument();
    expect(observeMock).toHaveBeenCalledTimes(1);

    act(() => {
      observerCallback([{ isIntersecting: true } as IntersectionObserverEntry], {} as IntersectionObserver);
    });

    expect(screen.getByText('visible')).toBeInTheDocument();
    expect(disconnectMock).toHaveBeenCalled();
  });
});
```

### 8.2 Playwright Real-Browser Verification Notes

In Playwright (`@playwright/test`), test real scroll geometry:
- Render a page with a tall spacer (`height: 2000px`) above `<InfiniteScrollSentinel />`.
- Assert `onLoadMore` has **not** fired initially.
- Call `await page.getByRole('status').scrollIntoViewIfNeeded()` and assert new items render.

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `useEffect` + `forwardRef` for custom ref components | Required `forwardRef` boilerplate when exposing DOM refs from `ui/` primitives. |
| **React 18** | Automatic batching in observer callbacks | Multiple `setState` calls inside `IntersectionObserver` callback batch into one render. |
| **React 19 (19.2–19.3)** | `ref` as regular prop + `useEffectEvent` | Pass `ref` directly as a prop to `ui/` components; use `useEffectEvent` for `onLoadMore` / `onViewed` callbacks. |

---

## 10. Security & Hardening

- **Analytics spoofing / duplicate impressions**: `freezeOnceVisible: true` prevents accidental duplicate impression beacons on scroll jitter; server endpoints should still deduplicate by session/item ID.
- **Lazy `src` validation**: When lazy-loading user-supplied image URLs, validate protocols (`https:` only, rejecting `javascript:` or `data:`) in `domain/` before passing `src` to `ui/`.

---

## 11. Real-World Case Study

An e-commerce product feed with 200+ cards initially suffered from janky scrolling due to a `scroll` listener computing card positions for impression tracking and infinite pagination. Moving to `shared/dom-hooks/useIntersectionObserver`:
- `InfiniteScrollSentinel` triggers `model/`'s `fetchNextPage` 250px before the bottom.
- `ProductCard` passes `onImpression(productId)` from `model/`, fired once at 50% visibility (`threshold: 0.5, freezeOnceVisible: true`).
- Main-thread scroll scripting time dropped to near zero, and `ui/` cards remained 100% testable with plain props.

---

## 12. Interview Q&A

<details>
<summary>1. Why is `IntersectionObserver` faster than a `scroll` event listener?</summary>

`scroll` listeners run on the main thread and often call `getBoundingClientRect()`, forcing synchronous layout recalculation (reflow). `IntersectionObserver` calculates intersections asynchronously off the main scroll path and only notifies when thresholds are crossed.

</details>

<details>
<summary>2. What does `rootMargin: '200px 0px'` do?</summary>

It expands the bounding box of the root viewport by 200px vertically (top and bottom), causing intersections to fire 200px *before* the target enters the visible screen—ideal for pre-fetching images or next-page data.

</details>

<details>
<summary>3. Why can `threshold: 1.0` fail on large sections?</summary>

If a section is taller than the viewport, 100% of it can never fit inside the viewport simultaneously, so `intersectionRatio` never reaches `1.0`.

</details>

<details>
<summary>4. How do you make `useIntersectionObserver` StrictMode-safe?</summary>

Return `() => observer.disconnect()` from `useEffect` cleanup so the first development mount's observer is cleanly torn down before the second mount creates a fresh observer.

</details>

<details>
<summary>5. Why normalize `threshold` when it's an array?</summary>

Inline arrays like `[0, 0.5]` create a new reference on every render. Using a string key (`threshold.join(',')`) in the `useEffect` dependency array avoids disconnecting and re-observing on every render.

</details>

<details>
<summary>6. How do you implement scroll-spy with `IntersectionObserver`?</summary>

Use `rootMargin: '-40% 0px -40% 0px'` and `threshold: 0`. That shrinks the detection band to the middle 20% of the viewport, firing cleanly as each heading/section crosses the center.

</details>

<details>
<summary>7. Why should `onLoadMore` be wrapped in `useEffectEvent` (React 19.2+)?</summary>

`useEffectEvent` lets the effect call the latest `onLoadMore` without adding `onLoadMore` to the effect's dependency array, preventing unnecessary effect re-runs if the parent passes an unmemoized callback.

</details>

<details>
<summary>8. How do you test `IntersectionObserver` hooks in Vitest/jsdom?</summary>

Stub `globalThis.IntersectionObserver` with `vi.stubGlobal`, capture the callback passed to its constructor, and invoke it inside `act(() => ...)` with mock `IntersectionObserverEntry` objects.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Build a `RevealBox` pure `ui/` wrapper</summary>

Create a `RevealBox` component using `useIntersectionObserver` with `freezeOnceVisible: true` and `motion-reduce:transition-none`.

```tsx
import { useIntersectionObserver } from '../../../shared/dom-hooks/useIntersectionObserver';

export function RevealBox({ children }: { children: React.ReactNode }) {
  const { ref, isIntersecting } = useIntersectionObserver<HTMLDivElement>({
    threshold: 0.1,
    freezeOnceVisible: true,
  });

  return (
    <div
      ref={ref}
      className={`transition-all duration-500 motion-reduce:transition-none ${
        isIntersecting ? 'translate-y-0 opacity-100' : 'translate-y-4 opacity-0'
      }`}
    >
      {children}
    </div>
  );
}
```

</details>

<details>
<summary>Exercise 2 (Easy): Add a keyboard-accessible fallback to `InfiniteScrollSentinel`</summary>

Extend `InfiniteScrollSentinel` so users can also click a "Load more" button when `hasNextPage` is true.

```tsx
export function AccessibleSentinel({
  hasNextPage,
  isFetchingNextPage,
  onLoadMore,
}: {
  hasNextPage: boolean;
  isFetchingNextPage: boolean;
  onLoadMore: () => void;
}) {
  if (!hasNextPage) return null;
  return (
    <div className="py-4 text-center">
      <button type="button" disabled={isFetchingNextPage} onClick={onLoadMore}>
        {isFetchingNextPage ? 'Loading...' : 'Load more'}
      </button>
    </div>
  );
}
```

</details>

<details>
<summary>Exercise 3 (Medium): Build a `useViewabilityTimer` hook</summary>

Trigger `onViewed` only if the element stays at least 50% visible for 1,000ms continuously (standard IAB ad/card viewability).

```tsx
import { useEffect, useEffectEvent } from 'react';
import { useIntersectionObserver } from './useIntersectionObserver';

export function useViewabilityTimer(onViewed: () => void, durationMs = 1000) {
  const { ref, isIntersecting } = useIntersectionObserver<HTMLDivElement>({ threshold: 0.5 });
  const fireViewed = useEffectEvent(onViewed);

  useEffect(() => {
    if (!isIntersecting) return;
    const id = setTimeout(() => fireViewed(), durationMs);
    return () => clearTimeout(id);
  }, [isIntersecting, durationMs]);

  return ref;
}
```

</details>

<details>
<summary>Exercise 4 (Medium): Test `useViewabilityTimer` with fake timers in Vitest</summary>

Combine `vi.useFakeTimers()` with a mocked `IntersectionObserver` to prove `onViewed` does *not* fire if the element leaves the viewport before 1,000ms.

```tsx
import { act, render } from '@testing-library/react';
import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest';
import { useViewabilityTimer } from '../useViewabilityTimer';

let cb: IntersectionObserverCallback;

beforeEach(() => {
  vi.useFakeTimers();
  vi.stubGlobal(
    'IntersectionObserver',
    vi.fn((fn: IntersectionObserverCallback) => {
      cb = fn;
      return { observe: vi.fn(), disconnect: vi.fn(), unobserve: vi.fn(), takeRecords: () => [] };
    }),
  );
});

afterEach(() => {
  vi.useRealTimers();
  vi.unstubAllGlobals();
});

describe('useViewabilityTimer', () => {
  it('cancels if element exits before durationMs', () => {
    const onViewed = vi.fn();
    function Demo() {
      const ref = useViewabilityTimer(onViewed, 1000);
      return <div ref={ref} />;
    }
    render(<Demo />);

    act(() => cb([{ isIntersecting: true } as IntersectionObserverEntry], {} as IntersectionObserver));
    act(() => vi.advanceTimersByTime(500));
    act(() => cb([{ isIntersecting: false } as IntersectionObserverEntry], {} as IntersectionObserver));
    act(() => vi.advanceTimersByTime(1000));

    expect(onViewed).not.toHaveBeenCalled();
  });
});
```

</details>

<details>
<summary>Exercise 5 (Hard): Implement a sticky header detector using a 1px sentinel</summary>

Place an invisible 1px sentinel above a header; when the sentinel scrolls out of the top of the viewport, apply a shadow to the sticky header.

```tsx
import { useIntersectionObserver } from '../../../shared/dom-hooks/useIntersectionObserver';

export function StickyHeader({ title }: { title: string }) {
  const { ref, isIntersecting } = useIntersectionObserver<HTMLDivElement>({ threshold: 0 });
  const isPinned = !isIntersecting;

  return (
    <>
      <div ref={ref} aria-hidden="true" className="h-px w-full" />
      <header className={`sticky top-0 bg-white transition-shadow ${isPinned ? 'shadow-md' : ''}`}>
        <h1>{title}</h1>
      </header>
    </>
  );
}
```

</details>

<details>
<summary>Exercise 6 (Hard): Build a layered Scroll-Spy Table of Contents</summary>

Separate `domain/` (active heading ID state), `model/` (`useTocViewModel`), and `ui/` (`TocSidebar` pure props).

```tsx
// domain/toc.ts
export interface TocItem { id: string; label: string; }

// ui/TocSidebar.tsx (pure presentational)
export function TocSidebar({ items, activeId }: { items: TocItem[]; activeId: string | null }) {
  return (
    <nav aria-label="Table of contents">
      <ul>
        {items.map((item) => (
          <li key={item.id}>
            <a href={`#${item.id}`} aria-current={activeId === item.id ? 'location' : undefined}>
              {item.label}
            </a>
          </li>
        ))}
      </ul>
    </nav>
  );
}
```

</details>

---

**Navigation:** [← Previous: Browser APIs & External System Model](./00-browser-apis-and-the-external-system-model.md) | [Module Index](./README.md) | [Next: `react-intersection-observer` Library →](./02-react-intersection-observer-library.md)
