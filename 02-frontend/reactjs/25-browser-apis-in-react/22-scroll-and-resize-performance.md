# Scroll and Resize Performance

- **Topic**: `25-browser-apis-in-react`
- **React version**: React 19+ (19.3)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, Playwright
- **Bundle / compiler notes**: Native `{ passive: true }` listeners, `requestAnimationFrame` (`rAF`), and `ResizeObserver` require 0 KB of external throttle/lodash packages. React Compiler 1.0 auto-memoizes derived props.

---

## 1. Concept Overview

`scroll`, `wheel`, `touchmove`, and `resize` events fire **dozens to hundreds of times per second**. Binding a naive React listener—calling `setState(window.scrollY)` on every `scroll` tick or omitting `{ passive: true }`—causes two major performance regressions:
1. **Scroll jank (main-thread blocking)**: Without `{ passive: true }`, the browser's compositor must wait for your JavaScript listener to finish before scrolling a single pixel (in case you call `e.preventDefault()`).
2. **React re-render storms**: Updating React state 60–120 times per second forces full subtree reconciliation on every frame, dropping frames and draining battery.

The production pattern combines three browser primitives:
- **`{ passive: true }`** on `scroll`, `wheel`, and `touchstart`/`touchmove` listeners so the browser scrolls immediately on the compositor thread.
- **`requestAnimationFrame` (`rAF`) coalescing** (cancelling pending frames on cleanup!) so at most one measurement/update runs per display vsync—and only updating React state when a **boolean threshold** crosses (e.g., `isScrolledPastHeader`) or mutating a `ref` directly for continuous progress bars.
- **`ResizeObserver`** for element-level sizing instead of polling `window.resize`.

```text
High-frequency scroll/resize (120Hz)
   │  { passive: true } (compositor never waits)
   ▼
rAF Gate (rafIdRef !== null -> skip)
   │  fires once per frame (~16.6ms)
   ▼
Threshold check (isSticky !== prev) ──▶ setState ONLY when threshold flips!
   (or mutate ref.style.transform directly for continuous progress)
```

In our layered architecture, `useScrolledPast` and `useRafScrollProgress` live in `shared/dom-hooks/`, `model/` consumes them, and `ui/` components receive pure boolean/style props (`isSticky`, `barRef`).

---

## 2. Key Mechanics & Architecture

- **Passive Event Listeners**: Always pass `{ passive: true }` to `window.addEventListener('scroll', onScroll, { passive: true })` (and `wheel`/`touchmove`) when you never call `e.preventDefault()`.
- **`rAF` Scheduling & StrictMode Cleanup**: Store the pending `rafId` in a `useRef<number | null>(null)`. When a scroll event arrives and `rafIdRef.current === null`, schedule `requestAnimationFrame(flush)`. In `useEffect` cleanup, always remove the listener **and** call `cancelAnimationFrame(rafIdRef.current)` so unmounted components never flush!
- **Discrete vs Continuous Updates**:
  - **Discrete** (sticky header `y > 64`): Store `boolean` in `useState` (or `useSyncExternalStore`); React only re-renders twice during an entire page scroll (crossing `64px` down and back up).
  - **Continuous** (reading progress bar `0% -> 100%`): Write `el.style.transform = scaleX(...)` inside `rAF` via `ref`—zero React re-renders!

### Technical Characteristics Table

| Property / Feature | Behavior / Specification |
| :--- | :--- |
| **Execution Phase** | Listener attached in `useEffect`; `rAF` callback runs right before browser style/layout/paint |
| **Batching Semantics** | `rAF` batches all reads/writes per frame; React 19 batches `setState` inside `rAF` |
| **StrictMode Behavior** | Double-mount removes passive listener and calls `cancelAnimationFrame` on cleanup |
| **React Compiler Impact** | Auto-memoizes threshold callbacks; `rAF` ref gating stays imperative |

---

## 3. Real-World Code Examples

### Example 1: Basic / Foundational Pattern (`shared/dom-hooks/useScrolledPast.ts`)

```ts
// shared/dom-hooks/useScrolledPast.ts
import { useEffect, useRef, useState } from 'react';

export function useScrolledPast(thresholdPx = 64): boolean {
  const [isPast, setIsPast] = useState(false);
  const rafIdRef = useRef<number | null>(null);

  useEffect(() => {
    if (typeof window === 'undefined') return;

    const update = () => {
      rafIdRef.current = null;
      const next = window.scrollY > thresholdPx;
      setIsPast((prev) => (prev === next ? prev : next));
    };

    const onScroll = () => {
      if (rafIdRef.current === null) {
        rafIdRef.current = window.requestAnimationFrame(update);
      }
    };

    // Initial check + passive listener
    update();
    window.addEventListener('scroll', onScroll, { passive: true });

    return () => {
      window.removeEventListener('scroll', onScroll);
      if (rafIdRef.current !== null) {
        window.cancelAnimationFrame(rafIdRef.current);
        rafIdRef.current = null;
      }
    };
  }, [thresholdPx]);

  return isPast;
}
```
Output:
```text
scrollY: 0 -> 20 -> 45 -> 60: 0 React re-renders!
scrollY: 70 (> 64): 1 React re-render (isPast: true)
scrollY: 120 -> 500 -> 900: 0 React re-renders!
```

### Example 2: Production / Real-World Integration (Zero-Re-Render `rAF` Progress Bar + Pure `ui/`)

```ts
// shared/dom-hooks/useScrollProgressRef.ts
import { useEffect, useRef, type RefObject } from 'react';

export function useScrollProgressRef(barRef: RefObject<HTMLDivElement | null>): void {
  const rafIdRef = useRef<number | null>(null);

  useEffect(() => {
    if (typeof window === 'undefined' || typeof document === 'undefined') return;

    const update = () => {
      rafIdRef.current = null;
      const el = barRef.current;
      if (!el) return;
      const maxScroll = document.documentElement.scrollHeight - window.innerHeight;
      const progress = maxScroll > 0 ? Math.min(1, Math.max(0, window.scrollY / maxScroll)) : 0;
      el.style.transform = `scaleX(${progress})`;
    };

    const onScroll = () => {
      if (rafIdRef.current === null) {
        rafIdRef.current = window.requestAnimationFrame(update);
      }
    };

    update();
    window.addEventListener('scroll', onScroll, { passive: true });
    window.addEventListener('resize', onScroll, { passive: true });

    return () => {
      window.removeEventListener('scroll', onScroll);
      window.removeEventListener('resize', onScroll);
      if (rafIdRef.current !== null) {
        window.cancelAnimationFrame(rafIdRef.current);
        rafIdRef.current = null;
      }
    };
  }, [barRef]);
}
```

```tsx
// features/reader/ui/StickyHeader.tsx — Pure UI component (props in, zero scroll hooks)
import type { RefObject } from 'react';

interface StickyHeaderProps {
  isElevated: boolean;
  progressBarRef: RefObject<HTMLDivElement | null>;
  title: string;
}

export function StickyHeader({ isElevated, progressBarRef, title }: StickyHeaderProps) {
  return (
    <header
      className={`sticky top-0 z-10 bg-white transition-shadow ${
        isElevated ? 'shadow-md' : 'shadow-none'
      }`}
    >
      <div className="px-4 py-3 font-semibold">{title}</div>
      <div
        ref={progressBarRef}
        aria-hidden="true"
        className="h-1 origin-left bg-blue-600"
        style={{ transform: 'scaleX(0)' }}
      />
    </header>
  );
}
```
Output:
```html
<header class="sticky top-0 z-10 bg-white transition-shadow shadow-md">
  <div class="px-4 py-3 font-semibold">Article</div>
  <div aria-hidden="true" class="h-1 origin-left bg-blue-600" style="transform: scaleX(0.42);"></div>
</header>
```

### Example 3: Edge Case / Complex Scenario (`ResizeObserver` Coalesced with `rAF`)

Measuring an element's width without `rAF` or equality guards can trigger `ResizeObserver loop completed with undelivered notifications`:

```ts
// shared/dom-hooks/useElementWidth.ts
import { useEffect, useRef, useState, type RefObject } from 'react';

export function useElementWidth(targetRef: RefObject<HTMLElement | null>): number {
  const [width, setWidth] = useState(0);
  const rafIdRef = useRef<number | null>(null);

  useEffect(() => {
    const el = targetRef.current;
    if (!el || typeof ResizeObserver === 'undefined') return;

    const observer = new ResizeObserver((entries) => {
      const nextWidth = Math.round(entries[0]?.contentRect.width ?? 0);
      if (rafIdRef.current !== null) window.cancelAnimationFrame(rafIdRef.current);
      rafIdRef.current = window.requestAnimationFrame(() => {
        rafIdRef.current = null;
        setWidth((prev) => (prev === nextWidth ? prev : nextWidth));
      });
    });

    observer.observe(el);
    return () => {
      observer.disconnect();
      if (rafIdRef.current !== null) window.cancelAnimationFrame(rafIdRef.current);
    };
  }, [targetRef]);

  return width;
}
```
Output:
```text
Container resizes smoothly -> rAF coalesces to 1 state update per frame; zero ResizeObserver loop warnings.
```

### Example 4: Failure Mode / Pitfall & Remediation

Calling `setScrollY(window.scrollY)` directly inside a non-passive `scroll` listener re-renders the entire page on every wheel tick and blocks compositor scrolling:

```tsx
// BAD: Non-passive listener + raw pixel scrollY in React state!
useEffect(() => {
  const onScroll = () => setScrollY(window.scrollY);
  window.addEventListener('scroll', onScroll); // missing { passive: true } and rAF!
  return () => window.removeEventListener('scroll', onScroll);
}, []);

// GOOD: Passive listener + rAF coalescing + boolean threshold (or ref transform)
const isElevated = useScrolledPast(64);
```
Output:
```text
BAD: 120 React re-renders/sec + Chrome DevTools "[Violation] Added non-passive event listener to a scroll-blocking event".
GOOD: 0 violations, 0 continuous re-renders, 60/120fps compositor scrolling.
```

### Example 5: Idiomatic Modern React 19 Pattern (CSS `scroll-timeline` + `useScrolledPast` Progressive Enhancement)

For modern Chromium/Firefox/Safari, pure CSS `animation-timeline: scroll()` can drive the progress bar on the compositor with zero JS, while `useScrollProgressRef` serves as a clean fallback when `CSS.supports('animation-timeline', 'scroll()')` is `false`.

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Storing continuous `window.scrollY` in `useState` | Triggers full React re-renders 60–120 times per second | Store only boolean thresholds in state, or mutate `style.transform` via `ref` in `rAF` |
| Omitting `{ passive: true }` on `scroll` / `wheel` / `touchmove` | Forces compositor to wait for JS before scrolling | Always pass `{ passive: true }` when not calling `preventDefault()` |
| Scheduling `requestAnimationFrame` without `cancelAnimationFrame` on unmount | Callback runs after unmount, updating detached refs/state | Store `rafIdRef` and call `cancelAnimationFrame` in `useEffect` cleanup |
| Reading `getBoundingClientRect()` then writing `style.width` in a loop | Causes layout thrashing (forced synchronous reflow) | Batch all DOM reads first, then all DOM writes inside a single `rAF` |
| Using `window.resize` to detect sidebar/panel width changes | Misses CSS grid/flexbox/sidebar-collapse resizes that don't resize the window | Use `ResizeObserver` on the specific container element |
| Attaching `window` scroll listeners inside `ui/` components | Couples presentational components to global `window` | Put `useScrolledPast` in `shared/dom-hooks/`, wire in `model/`, pass props to `ui/` |

---

## 5. React Internals: Beneath the Abstraction

`requestAnimationFrame` executes right before the browser's Style -> Layout -> Paint pipeline for the next frame. When `setIsPast` runs inside `rAF`, React 19 schedules a synchronous/default lane update that commits cleanly before or on the next frame. When `useScrollProgressRef` mutates `el.style.transform = scaleX(...)` (a compositor-only property), the browser skips Style and Layout recalculation completely and composites on the GPU.

---

## 6. Performance, Bundling & React Compiler

- **Compositor-only properties**: Animate `transform` (`scaleX`, `translate3d`) and `opacity` inside `rAF`—never `width`, `height`, `top`, or `left` (which trigger layout recalculation).
- **Zero dependencies**: Replaces `lodash.throttle` (~2–4 KB) with native `rAF` frame-aligned coalescing.

---

## 7. Accessibility (a11y) & Usability

- **`prefers-reduced-motion`**: When driving parallax or scroll-linked animations in `rAF`, check `window.matchMedia('(prefers-reduced-motion: reduce)').matches` and disable motion transforms while keeping functional sticky headers intact.
- **Sticky header height**: Ensure sticky headers don't obscure focused elements when tabbing (`scroll-padding-top` in CSS).

---

## 8. Testing & Verification Patterns

### Pure `ui/` Test (Vitest + Testing Library)

```tsx
import { render, screen } from '@testing-library/react';
import { describe, expect, it } from 'vitest';
import { StickyHeader } from './StickyHeader';

describe('StickyHeader', () => {
  it('applies elevation shadow when isElevated is true', () => {
    render(<StickyHeader isElevated={true} progressBarRef={{ current: null }} title="Guide" />);
    expect(screen.getByRole('banner')).toHaveClass('shadow-md');
  });
});
```

### Hook Test in Vitest (`useScrolledPast` with `{ passive: true }` & `rAF`)

Spy on `window.addEventListener` to assert `{ passive: true }` was passed, mock `requestAnimationFrame` / `cancelAnimationFrame`, scroll `window.scrollY` to `100`, dispatch `'scroll'`, flush `rAF`, and assert `result.current === true`. Also verify `cancelAnimationFrame` runs on unmount if a frame is pending.

### Playwright Chromium Verification

In Playwright, set a tall scrollable page, `await page.evaluate(() => window.scrollTo(0, 500))`, and assert both the sticky header shadow class and the progress bar's computed `transform` (`matrix(...)` with `scaleX > 0`) update smoothly.

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `setState` inside `rAF` was unbatched | Wrapped multiple updates in `unstable_batchedUpdates` |
| **React 18** | Automatic batching inside `rAF` and native `scroll` listeners | Removed `unstable_batchedUpdates`; StrictMode exposed uncancelled `rAF`s |
| **React 19 (19.3)** | Native `ref` props + React Compiler auto-memoization | Pass `progressBarRef` directly as a prop to `ui/` components |

---

## 10. Security & Hardening

- **Infinite scroll & DoS**: When combining scroll thresholds with API pagination, always debounce/lock in-flight fetches in `model/`/`api/` so rapid scrolling cannot fire duplicate requests.

---

## 11. Real-World Case Study

A long-form documentation reader had choppy 25fps scrolling on mobile devices because a `<Header />` component stored `window.scrollY` in `useState` inside a non-passive `scroll` listener. Refactoring to `useScrolledPast(64)` (`{ passive: true }` + `rAF`) and `useScrollProgressRef` (`scaleX` transform via `ref`) eliminated 99% of React re-renders during scroll and restored locked 60/120fps scrolling.

---

## 12. Interview Q&A

<details>
<summary>1. Why does passing <code>{ passive: true }</code> to a <code>scroll</code> or <code>touchmove</code> listener improve scroll performance?</summary>
Without <code>{ passive: true }</code>, the browser's compositor thread must wait for your JavaScript listener to finish before scrolling, in case it calls <code>e.preventDefault()</code>. <code>{ passive: true }</code> promises you won't cancel the scroll, allowing immediate GPU compositing.
</details>

<details>
<summary>2. Why is <code>requestAnimationFrame</code> better than <code>setTimeout</code> throttling for scroll/resize handlers?</summary>
<code>requestAnimationFrame</code> aligns execution with the monitor's exact refresh rate (60Hz/120Hz) right before paint, whereas fixed <code>setTimeout</code> intervals drift out of phase with frames and can cause skipped or doubled work per frame.
</details>

<details>
<summary>3. Why should you store a boolean threshold instead of raw <code>scrollY</code> in React state?</summary>
Storing raw <code>scrollY</code> forces React to re-render on every scrolled frame. Checking <code>window.scrollY &gt; 64</code> with an equality guard re-renders React only when the threshold is crossed.
</details>

<details>
<summary>4. How do you build a smooth 60fps scroll progress bar without React re-renders?</summary>
Attach a <code>ref</code> to the bar element and update <code>el.style.transform = `scaleX(${progress})`</code> inside a <code>rAF</code>-coalesced passive scroll listener.
</details>

<details>
<summary>5. What happens if you forget <code>cancelAnimationFrame</code> in <code>useEffect</code> cleanup?</summary>
If the component unmounts (or StrictMode remounts) between <code>scroll</code> and the next frame, the queued <code>rAF</code> callback still executes on stale refs or unmounted state.
</details>

<details>
<summary>6. Why prefer <code>ResizeObserver</code> over <code>window.addEventListener('resize')</code> for component sizing?</summary>
<code>window.resize</code> only fires when the browser viewport changes, missing container resizes caused by collapsible sidebars, CSS Grid transitions, or dynamic content.
</details>

<details>
<summary>7. What causes "ResizeObserver loop completed with undelivered notifications"?</summary>
Mutating layout inside a <code>ResizeObserver</code> callback in a way that synchronously changes the observed element's size in the same frame. Deferring state updates to <code>requestAnimationFrame</code> avoids the loop warning.
</details>

<details>
<summary>8. Why animate <code>scaleX</code> instead of <code>width</code> on a scroll progress bar?</summary>
<code>width</code> triggers Layout + Paint on every frame, whereas <code>transform: scaleX(...)</code> runs exclusively on the GPU compositor thread.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Verify <code>{ passive: true }</code> in a Vitest Test</summary>

Write a Vitest test spying on `window.addEventListener` to confirm `'scroll'` is registered with `{ passive: true }`.

```ts
it('registers passive scroll listener', () => {
  const spy = vi.spyOn(window, 'addEventListener');
  const { unmount } = renderHook(() => useScrolledPast(50));
  expect(spy).toHaveBeenCalledWith('scroll', expect.any(Function), { passive: true });
  unmount();
  spy.mockRestore();
});
```
</details>

<details>
<summary>Exercise 2 (Easy): Add <code>prefers-reduced-motion</code> Guard to Scroll Progress</summary>

Update `useScrollProgressRef` to skip `transform` updates when the user prefers reduced motion.

```ts
const reduced = window.matchMedia?.('(prefers-reduced-motion: reduce)').matches;
if (reduced) return;
```
</details>

<details>
<summary>Exercise 3 (Medium): Build a <code>useScrollDirection</code> Hook (<code>'up' | 'down'</code>)</summary>

Track `lastYRef` inside a `rAF`-coalesced passive scroll listener and update state only when direction flips after a `10px` jitter deadzone.

```ts
// Inside rAF update():
const y = window.scrollY;
const delta = y - lastYRef.current;
if (Math.abs(delta) >= 10) {
  setDir(delta > 0 ? 'down' : 'up');
  lastYRef.current = y;
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Coalesce <code>window.resize</code> for Responsive Breakpoints</summary>

Write `useViewportWidth()` using `{ passive: true }` + `rAF` + `cancelAnimationFrame` cleanup.

```ts
export function useViewportWidth(): number {
  const [width, setWidth] = useState(() => (typeof window === 'undefined' ? 0 : window.innerWidth));
  const rafRef = useRef<number | null>(null);
  useEffect(() => {
    const onResize = () => {
      if (rafRef.current !== null) return;
      rafRef.current = window.requestAnimationFrame(() => {
        rafRef.current = null;
        setWidth(window.innerWidth);
      });
    };
    window.addEventListener('resize', onResize, { passive: true });
    return () => {
      window.removeEventListener('resize', onResize);
      if (rafRef.current !== null) window.cancelAnimationFrame(rafRef.current);
    };
  }, []);
  return width;
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Virtualized Read-Write Batching Helper</summary>

Create a `scheduleFrameTask` utility that batches multiple DOM reads before DOM writes in a single `rAF` frame to prevent layout thrashing.

```ts
export function batchReadWrite(read: () => void, write: () => void): () => void {
  const id = window.requestAnimationFrame(() => {
    read();
    write();
  });
  return () => window.cancelAnimationFrame(id);
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Playwright Scroll Elevation & Progress Test</summary>

Write a Playwright test that scrolls down 600px, asserts `header` gains `shadow-md`, and verifies the progress bar's `style.transform` is no longer `scaleX(0)`.

```ts
test('updates sticky header and progress bar on scroll', async ({ page }) => {
  await page.goto('/article');
  await page.evaluate(() => window.scrollTo(0, 600));
  await expect(page.getByRole('banner')).toHaveClass(/shadow-md/);
  const transform = await page.locator('header > div').nth(1).evaluate((el) => el.style.transform);
  expect(transform).not.toBe('scaleX(0)');
});
```
</details>

---

**Navigation:** [← Previous: Popover API, `<dialog>`, and Anchor Positioning](./21-popover-dialog-and-anchor-positioning.md) | [Module Index](./README.md) | [Next: Writing a Browser Hook Checklist →](./23-writing-a-browser-hook-checklist.md)
