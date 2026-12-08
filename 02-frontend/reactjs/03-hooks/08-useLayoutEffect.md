# useLayoutEffect

- **Topic**: `03-hooks`
- **React version**: React 16.8+ (Standard in React 19)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Core React dispatcher hook; executes synchronously after DOM commit and before browser paint; React Compiler preserves `useLayoutEffect` dependency boundaries.

---

## 1. Concept Overview

`useLayoutEffect` is a synchronous variant of `useEffect` that fires **after React mutates the DOM, but before the browser paints the screen**. It exists for one specific job: reading DOM layout (dimensions, scroll offsets, bounding boxes) and applying a synchronous state or DOM adjustment so the user never sees an intermediate, flickering frame.

Because `useLayoutEffect` **blocks the browser from painting** until it (and any synchronous re-render it triggers) finishes, it should be used sparingly. Always start with `useEffect`—only switch to `useLayoutEffect` when `useEffect` produces visible layout flicker.

```mermaid
flowchart LR
    R["1. Render (Virtual DOM)"] --> C["2. Commit (DOM Updated)"]
    C --> L["3. useLayoutEffect (Sync Measure + Re-render)"]
    L --> P["4. Browser Paint"]
    P --> E["5. useEffect (Async Passive Effects)"]
```

In our layered architecture:
- Neutral DOM measurement hooks (`useElementRect`, `useScrollLock`) live in **`shared/dom-hooks/`** with zero business logic.
- **`ui/`** components may call a neutral `shared/dom-hooks/` hook for visual positioning (such as flipping a tooltip above or below a trigger), or receive coordinates via props.
- Data fetching, subscriptions, and analytics never belong in `useLayoutEffect`.

---

## 2. Key Mechanics & Architecture

`useLayoutEffect` shares the exact same signature as `useEffect`:

```ts
useLayoutEffect(setup: () => void | (() => void), dependencies?: readonly unknown[]): void;
```

1. **Setup**: Runs synchronously after DOM mutations are committed, before paint.
2. **Synchronous Re-render**: Calling `setState` inside `useLayoutEffect` forces React to flush the re-render synchronously **before** the browser paints, so the user only sees the final frame.
3. **Cleanup**: Runs synchronously before the next `useLayoutEffect` re-runs or before the component unmounts.

### Technical Characteristics Table

| Property | `useEffect` | `useLayoutEffect` |
| :--- | :--- | :--- |
| **Execution Phase** | Passive commit phase (**after** browser paint) | Layout commit phase (**before** browser paint) |
| **Batching Semantics** | Asynchronous; state updates schedule a normal re-render | Synchronous; state updates flush immediately before paint |
| **StrictMode Behavior** | Mount -> Cleanup -> Remount (dev) | Mount -> Cleanup -> Remount synchronously before paint (dev) |
| **React Compiler Impact** | Compiler preserves effect & dependency array | Compiler preserves effect & dependency array; auto-memoizes values read inside |

---

## 3. Real-World Code Examples

### Example 1: Layered `shared/dom-hooks/` + `ui/` Tooltip Positioning

Extracting DOM measurement into `shared/dom-hooks/useElementHeight.ts` keeps `ui/TooltipView.tsx` clean and reusable.

```ts
// shared/dom-hooks/useElementHeight.ts
import { useLayoutEffect, useState, type RefObject } from 'react';

export function useElementHeight(ref: RefObject<HTMLElement | null>): number {
  const [height, setHeight] = useState(0);

  useLayoutEffect(() => {
    if (!ref.current) return;
    setHeight(ref.current.getBoundingClientRect().height);
  }, [ref]);

  return height;
}
```

```tsx
// ui/TooltipView.tsx (Purely presentational + neutral shared/dom-hooks)
import { useRef, type ReactNode } from 'react';
import { useElementHeight } from '../shared/dom-hooks/useElementHeight';

interface TooltipViewProps {
  targetTop: number;
  targetBottom: number;
  children: ReactNode;
}

export function TooltipView({ targetTop, targetBottom, children }: TooltipViewProps) {
  const tooltipRef = useRef<HTMLDivElement>(null);
  const tooltipHeight = useElementHeight(tooltipRef);

  // Flip below the target if placing it above would clip the top viewport edge
  const top = targetTop - tooltipHeight < 0 ? targetBottom + 8 : targetTop - tooltipHeight - 8;

  return (
    <div
      ref={tooltipRef}
      role="tooltip"
      style={{ position: 'fixed', top, left: 16 }}
      className="rounded bg-zinc-900 px-3 py-1.5 text-xs text-white shadow-lg"
    >
      {children}
    </div>
  );
}
```

### Example 2: Failure Mode — `useLayoutEffect` in Server-Side Rendering (SSR)

`useLayoutEffect` cannot run on the server because there is no DOM. In SSR frameworks, React logs a warning if `useLayoutEffect` is called unconditionally on initial server render:

```text
Warning: useLayoutEffect does nothing on the server, because its effect cannot be encoded into the server renderer's output format.
```

**Remediation**:
1. Only mount the measured component after client mount (e.g., `isOpen && <TooltipView />`), or
2. Use `useEffect` when an initial default layout is acceptable without flicker, or
3. Guard with a client-only portal/flag when SSR HTML must match hydration identically.

### Example 3: Synchronous Scroll Restoration on Tab Switch

```tsx
// shared/dom-hooks/usePreservedScroll.ts
import { useLayoutEffect, type RefObject } from 'react';

export function usePreservedScroll(ref: RefObject<HTMLElement | null>, scrollTop: number) {
  useLayoutEffect(() => {
    if (ref.current) {
      ref.current.scrollTop = scrollTop;
    }
  }, [ref, scrollTop]);
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Using `useLayoutEffect` for data fetching** | Blocks browser paint unnecessarily; network requests are asynchronous anyway. | Use TanStack Query in `api/`+`model/` or `useEffect` for non-query effects. |
| **Heavy loops or DOM thrashing inside `useLayoutEffect`** | Reading then writing layout repeatedly forces synchronous reflows, dropping frames. | Batch DOM reads first, compute once, then update state or styles. |
| **Placing business/store logic in `useLayoutEffect` inside `ui/`** | Violates layer boundaries and mixes layout timing with domain state. | Keep `shared/dom-hooks/` neutral; put business logic in `domain/`/`model/`. |
| **Calling `useLayoutEffect` unconditionally during SSR** | Server has no DOM, causing warnings or hydration layout jumps. | Defer measurement until client mount or render a sensible SSR fallback. |
| **Using `useLayoutEffect` when `useEffect` has no flicker** | Adds synchronous paint-blocking overhead for zero visual benefit. | Always try `useEffect` first; profile with CPU throttling to confirm flicker. |
| **Omitting dependencies from `useLayoutEffect`** | Causes stale measurements when props or content change size. | Include all reactive values (or observe resize via `ResizeObserver`). |

---

## 5. React Internals: Beneath the Abstraction

During React's commit phase (`commitRootImpl` in `ReactFiberWorkLoop`), React processes effects in three distinct sub-phases:
1. **Before Mutation** (`getSnapshotBeforeUpdate` for class components).
2. **Mutation**: React applies DOM insertions, updates, and deletions, and detaches old refs.
3. **Layout**: React attaches new refs and synchronously executes all `useLayoutEffect` cleanups and setup callbacks (`HookLayout` flag). If a `useLayoutEffect` calls `setState`, React marks a synchronous lane (`SyncLane`) and flushes the update **before** yielding control back to the browser's compositor to paint.
4. **Passive** (scheduled via Scheduler): After the browser paints, React runs `useEffect` cleanups and setups (`HookPassive` flag).

---

## 6. Performance, Bundling & React Compiler

- **Paint Blocking**: Every millisecond spent in `useLayoutEffect` directly delays First Contentful Paint / Interaction to Next Paint (INP). Keep layout callbacks under 1–2 ms.
- **Double Render Cost**: Calling `setState` inside `useLayoutEffect` triggers a second synchronous render before paint. For purely responsive sizing, prefer CSS (`position-anchor`, Flexbox, Grid, container queries) over JavaScript measurement.
- **React Compiler 1.0**: Automatically memoizes values used inside `useLayoutEffect` and stabilizes dependency comparisons, but does not convert `useLayoutEffect` into `useEffect`—timing semantics remain identical.

---

## 7. Accessibility (a11y) & Usability

- **Zero Visual Jitter**: Users with vestibular disorders or cognitive sensitivities benefit from tooltips, popovers, and focus rings appearing in their final position on the first painted frame instead of jumping.
- **Focus & Scroll Positioning**: Restoring scroll position or moving focus to a newly revealed element in `useLayoutEffect` ensures screen readers and keyboard users land on the exact visible region without a jarring jump.

---

## 8. Testing & Verification Patterns

Test `shared/dom-hooks/` and `ui/` layout components in Vitest + JSDOM by mocking `getBoundingClientRect` (since JSDOM does not perform real CSS layout):

```tsx
import { render, screen } from '@testing-library/react';
import { describe, it, expect, vi } from 'vitest';
import { TooltipView } from './TooltipView';

describe('TooltipView', () => {
  it('positions above target using synchronous layout measurement', () => {
    vi.spyOn(HTMLElement.prototype, 'getBoundingClientRect').mockReturnValue({
      height: 40, width: 120, top: 0, left: 0, bottom: 40, right: 120, x: 0, y: 0, toJSON: () => ({}),
    });

    render(<TooltipView targetTop={100} targetBottom={120}>Save changes</TooltipView>);
    expect(screen.getByRole('tooltip').style.top).toBe('52px'); // 100 - 40 - 8
  });
});
```

Expected DOM style: `tooltip.style.top === "52px"` on initial paint without an intermediate frame at `0px`.

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `useLayoutEffect` ran synchronously after DOM commit. | Same core signature. |
| **React 18** | StrictMode double-invokes `useLayoutEffect` in dev; SSR warns when used on server. | Ensure cleanup resets any DOM mutations made in setup. |
| **React 19** | Standard hook; pairs cleanly with `ref` as a regular prop (no `forwardRef` needed for measured children). | Pass `ref` directly to child components when measuring child DOM nodes. |

---

## 10. Security & Hardening

- **Sanitize measured content**: Never inject raw HTML strings into a measured container via `innerHTML` to compute height; render safe React JSX nodes and measure the committed DOM node.
- **Clamp computed coordinates**: When positioning popovers or modals from `getBoundingClientRect()`, clamp `top`/`left` within `window.innerWidth`/`window.innerHeight` so maliciously long labels cannot push interactive controls off-screen (clickjacking/UI redressing mitigation).

---

## 11. Real-World Case Study

**Scenario**: A rich data-grid row action menu occasionally clipped off the bottom of the viewport when opened near the footer.
- **Before**: Using `useEffect` caused the menu to flash below the button for 1 frame before jumping above it.
- **After (Layered)**:
  1. `shared/dom-hooks/useFlipPosition.ts` measures trigger and menu `DOMRect` in `useLayoutEffect` and returns `{ top, placement: 'top' | 'bottom' }`.
  2. `ui/RowActionMenuView.tsx` consumes `useFlipPosition` and renders the menu cleanly in a single painted frame.
  - Result: Zero visible jump even under 4x CPU throttling in Chrome DevTools.

---

## 12. Interview Q&A

<details>
<summary>1. What is the exact execution order between `useLayoutEffect`, browser paint, and `useEffect`?</summary>

1. React renders components (Virtual DOM).
2. React commits DOM mutations.
3. React runs `useLayoutEffect` synchronously (and flushes any state updates triggered inside it).
4. The browser paints the screen.
5. React runs `useEffect` asynchronously after paint.
</details>

<details>
<summary>2. Why shouldn't you use `useLayoutEffect` everywhere instead of `useEffect`?</summary>

`useLayoutEffect` is synchronous and blocks the browser from painting until it finishes. Using it for data fetching, logging, or non-visual subscriptions delays frame rendering and degrades perceived performance and INP.
</details>

<details>
<summary>3. When is `useLayoutEffect` genuinely required?</summary>

Only when you must read DOM layout (`getBoundingClientRect()`, `scrollHeight`, `offsetWidth`) and synchronously update state or DOM styles before the user sees the frame—such as positioning tooltips/popovers, restoring scroll position, or measuring elements for FLIP animations.
</details>

<details>
<summary>4. What happens if you call `setState` inside `useLayoutEffect`?</summary>

React processes the state update and re-renders the component **synchronously before the browser paints**. The user never sees the initial intermediate render; only the updated render is painted.
</details>

<details>
<summary>5. Why does `useLayoutEffect` cause warnings in Server-Side Rendering (SSR)?</summary>

There is no DOM on the server, so `useLayoutEffect` cannot run during SSR. If the component's initial client layout depends on `useLayoutEffect`, the server-rendered HTML won't match the adjusted client layout. Fixes include mounting measured overlays only after client interaction or using CSS/default fallbacks.
</details>

<details>
<summary>6. How does `useLayoutEffect` differ from `useInsertionEffect`?</summary>

`useInsertionEffect` runs **before** React mutates the DOM (and cannot access refs or schedule state updates reliably) so CSS-in-JS libraries can inject `<style>` tags before layout is calculated. `useLayoutEffect` runs **after** DOM mutations so you can read layout via refs.
</details>

<details>
<summary>7. How do you test a component using `useLayoutEffect` in Vitest + JSDOM?</summary>

JSDOM has no real layout engine (`getBoundingClientRect()` returns all zeros by default). Spy on `HTMLElement.prototype.getBoundingClientRect` (or `offsetHeight`) in your test to return realistic dimensions and assert the resulting styles or attributes.
</details>

<details>
<summary>8. Can React Compiler 1.0 remove or skip `useLayoutEffect`?</summary>

No. React Compiler 1.0 only auto-memoizes pure computations and JSX; it never removes or alters the execution timing of `useEffect` or `useLayoutEffect`.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Extract a `useElementSize` Hook into `shared/dom-hooks/`</summary>

Create a reusable `useElementSize` hook using `useLayoutEffect` that returns `{ width, height }` for a given `RefObject<HTMLElement | null>`.

```tsx
import { useLayoutEffect, useState, type RefObject } from 'react';

export function useElementSize(ref: RefObject<HTMLElement | null>) {
  const [size, setSize] = useState({ width: 0, height: 0 });
  useLayoutEffect(() => {
    if (!ref.current) return;
    const { width, height } = ref.current.getBoundingClientRect();
    setSize({ width, height });
  }, [ref]);
  return size;
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Auto-Expanding Textarea Without Flicker</summary>

Build a `AutoResizeTextarea` component that adjusts its `height` in `useLayoutEffect` whenever `value` changes so it never flashes at the wrong height.

```tsx
import { useLayoutEffect, useRef } from 'react';

export function AutoResizeTextarea({ value, onChange }: { value: string; onChange: (v: string) => void }) {
  const ref = useRef<HTMLTextAreaElement>(null);
  useLayoutEffect(() => {
    const el = ref.current;
    if (!el) return;
    el.style.height = 'auto';
    el.style.height = `${el.scrollHeight}px`;
  }, [value]);
  return <textarea ref={ref} value={value} onChange={(e) => onChange(e.target.value)} rows={1} />;
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Viewport-Clamped Popover Positioning</summary>

Write a `useClampedPosition` hook that flips a popover horizontally if `triggerRect.left + menuWidth > window.innerWidth`.

```tsx
import { useLayoutEffect, useState, type RefObject } from 'react';

export function useClampedLeft(menuRef: RefObject<HTMLElement | null>, triggerLeft: number) {
  const [left, setLeft] = useState(triggerLeft);
  useLayoutEffect(() => {
    const width = menuRef.current?.getBoundingClientRect().width ?? 0;
    const maxLeft = Math.max(8, window.innerWidth - width - 8);
    setLeft(Math.min(triggerLeft, maxLeft));
  }, [menuRef, triggerLeft]);
  return left;
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Pin Chat Feed to Bottom on New Messages</summary>

Implement a `useAutoScrollBottom` hook that keeps a scroll container pinned to the bottom only if the user was already near the bottom before the new message arrived.

```tsx
import { useLayoutEffect, useRef, type RefObject } from 'react';

export function useAutoScrollBottom(ref: RefObject<HTMLElement | null>, itemCount: number) {
  const wasAtBottom = useRef(true);
  useLayoutEffect(() => {
    const el = ref.current;
    if (!el) return;
    if (wasAtBottom.current) {
      el.scrollTop = el.scrollHeight;
    }
    const onScroll = () => {
      wasAtBottom.current = el.scrollHeight - el.scrollTop - el.clientHeight < 24;
    };
    el.addEventListener('scroll', onScroll);
    return () => el.removeEventListener('scroll', onScroll);
  }, [ref, itemCount]);
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Combine `useLayoutEffect` with `ResizeObserver`</summary>

Build `useObservedRect` that measures initial dimensions synchronously in `useLayoutEffect` and stays updated on container resize using `ResizeObserver` with proper cleanup.

```tsx
import { useLayoutEffect, useState, type RefObject } from 'react';

export function useObservedRect(ref: RefObject<HTMLElement | null>) {
  const [rect, setRect] = useState({ width: 0, height: 0 });
  useLayoutEffect(() => {
    const el = ref.current;
    if (!el) return;
    const update = () => {
      const r = el.getBoundingClientRect();
      setRect({ width: r.width, height: r.height });
    };
    update();
    const ro = new ResizeObserver(update);
    ro.observe(el);
    return () => ro.disconnect();
  }, [ref]);
  return rect;
}
```
</details>

<details>
<summary>Exercise 6 (Hard): SSR-Safe Layout Measurement Wrapper</summary>

Create an `SSRSafeMeasuredBox` that renders a fallback layout on the server and switches to `useLayoutEffect`-measured positioning only after hydration without triggering SSR warnings.

```tsx
import { useEffect, useLayoutEffect, useRef, useState } from 'react';

export function SSRSafeMeasuredBox({ children }: { children: React.ReactNode }) {
  const [mounted, setMounted] = useState(false);
  useEffect(() => { setMounted(true); }, []);
  return mounted ? <MeasuredInner>{children}</MeasuredInner> : <div>{children}</div>;
}

function MeasuredInner({ children }: { children: React.ReactNode }) {
  const ref = useRef<HTMLDivElement>(null);
  const [width, setWidth] = useState(0);
  useLayoutEffect(() => {
    if (ref.current) setWidth(ref.current.getBoundingClientRect().width);
  }, []);
  return <div ref={ref} data-width={width}>{children}</div>;
}
```
</details>

---

**Navigation:** [← Previous: useMemo and useCallback](./07-useMemo-and-useCallback.md) | [Module Index](./README.md) | [Next: Custom Hooks →](./09-custom-hooks.md)
