# ResizeObserver & Container-Size Hooks

- **Topic**: `25-browser-apis-in-react`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, Playwright
- **Bundle / compiler notes**: Zero external dependencies for custom `useResizeObserver` (or use `react-resize-detector` when bundled heuristics are desired). React Compiler 1.0 memoizes derived layout flags (`isCompact`) automatically.

---

## 1. Concept Overview

Media queries (`@media`) only react to the **browser viewport** width, not the width of an individual card or sidebar. In modern component-driven apps, a `<MetricCard />` might sit inside a narrow 280px sidebar on one page and a 900px main column on another.

In plain words: **`ResizeObserver`** is a browser API that watches **any specific DOM element** and notifies you whenever its width or height changes—whether caused by window resizing, sidebar toggling, font loading, or dynamic content.

```mermaid
flowchart LR
    EL["Observed Container (ref)"] -->|"borderBoxSize / contentRect"| RO["ResizeObserver"]
    RO -->|"rAF-throttled width & height"| HOOK["shared/dom-hooks/useResizeObserver"]
    HOOK -->|"width, height"| UI["ui/ Responsive Component"]
```

When CSS Container Queries (`@container`) handle pure styling, prefer CSS! Use `ResizeObserver` when **React logic or markup** depends on element dimensions—for example, switching chart types, virtualizing rows, or truncating breadcrumb items.

---

## 2. Key Mechanics & Architecture

### `borderBoxSize` vs `contentRect`

- **`entry.contentRect`**: Legacy `DOMRectReadOnly` excluding padding and borders.
- **`entry.borderBoxSize[0]`**: Modern array returning `{ inlineSize, blockSize }` (width & height in horizontal writing modes) including padding and borders—matching CSS `box-sizing: border-box`.

### Avoiding the `ResizeObserver loop completed` Warning

If a `ResizeObserver` callback synchronously updates React state in a way that changes the observed element's size again in the same animation frame, browsers emit `"ResizeObserver loop completed with undelivered notifications"`. Deferring state updates via `requestAnimationFrame` (and cancelling the frame on cleanup) prevents this error cleanly.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | `observer.observe(node)` runs in `useEffect` (**Commit Phase**); initial size callback fires shortly after layout. |
| **Batching Semantics** | State updates inside `requestAnimationFrame` batch in React 19 automatically. |
| **StrictMode Behavior** | Double-mount in dev creates, disconnects, and re-creates the observer; cancelling pending `rAF` in cleanup prevents updates on unmounted fibers. |
| **React Compiler Impact** | Compiler memoizes derived booleans (`const isCompact = width < 360`) without manual `useMemo`. |

---

## 3. Real-World Code Examples

### 3.1 SSR-Safe & StrictMode-Safe `useResizeObserver` (`shared/dom-hooks/`)

```ts
// src/shared/dom-hooks/useResizeObserver.ts
import { useEffect, useRef, useState } from 'react';

export interface ElementSize {
  width: number;
  height: number;
}

export function useResizeObserver<T extends Element = HTMLDivElement>(
  initialSize: ElementSize = { width: 0, height: 0 },
) {
  const ref = useRef<T | null>(null);
  const [size, setSize] = useState<ElementSize>(initialSize);

  useEffect(() => {
    const node = ref.current;
    if (!node || typeof ResizeObserver === 'undefined') return;

    let frameId = 0;

    const observer = new ResizeObserver((entries) => {
      const entry = entries[0];
      if (!entry) return;

      const box = entry.borderBoxSize?.[0];
      const nextWidth = Math.round(box ? box.inlineSize : entry.contentRect.width);
      const nextHeight = Math.round(box ? box.blockSize : entry.contentRect.height);

      cancelAnimationFrame(frameId);
      frameId = requestAnimationFrame(() => {
        setSize((prev) =>
          prev.width === nextWidth && prev.height === nextHeight
            ? prev
            : { width: nextWidth, height: nextHeight },
        );
      });
    });

    observer.observe(node);

    return () => {
      cancelAnimationFrame(frameId);
      observer.disconnect();
    };
  }, []);

  return { ref, size };
}
```

### 3.2 Pure `ui/` Container-Aware Component

```tsx
// src/features/analytics/ui/ResponsiveMetricCard.tsx
import { useResizeObserver } from '../../../shared/dom-hooks/useResizeObserver';

export interface ResponsiveMetricCardProps {
  label: string;
  value: string;
  delta: string;
}

export function ResponsiveMetricCard({ label, value, delta }: ResponsiveMetricCardProps) {
  const { ref, size } = useResizeObserver<HTMLDivElement>({ width: 400, height: 120 });
  const isCompact = size.width > 0 && size.width < 320;

  return (
    <article
      ref={ref}
      data-layout={isCompact ? 'compact' : 'expanded'}
      className="rounded-lg border bg-white p-4"
    >
      <div className={isCompact ? 'flex flex-col gap-1' : 'flex items-baseline justify-between'}>
        <h3 className="text-sm font-medium text-slate-600">{label}</h3>
        <span className="text-xs font-semibold text-emerald-700">{delta}</span>
      </div>
      <p className={isCompact ? 'mt-2 text-xl font-bold' : 'mt-3 text-3xl font-bold'}>{value}</p>
    </article>
  );
}
```

### 3.3 Failure Mode & Fix: Unbounded Resize Loops

If an observed container renders a taller layout when `width < 320` and a wider layout when `height > 200`, synchronous state updates can ping-pong infinitely. Rounding dimensions (`Math.round`), checking equality before `setSize`, and deferring with `requestAnimationFrame` breaks the loop.

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Using `ResizeObserver` for simple CSS background/padding changes | Overkill JS overhead when native CSS `@container` queries run in the style engine. | Use CSS `@container` for styling; reserve `ResizeObserver` for JS/JSX structural changes. |
| Updating state on sub-pixel `0.001px` changes | Zooming or fractional DPR triggers rapid re-renders. | Round to integer pixels (`Math.round`) and skip `setSize` if unchanged. |
| Updating state synchronously inside `ResizeObserver` callback | Causes `"ResizeObserver loop completed with undelivered notifications"` warnings. | Schedule `setSize` inside `requestAnimationFrame` and cancel it on cleanup. |
| Observing `window` with `ResizeObserver` | `ResizeObserver` only observes `Element` nodes, not `window`. | Use `window.addEventListener('resize')` (or `document.documentElement`). |
| Forgetting SSR initial size fallback | `size.width === 0` on first render can flash compact layout before mount. | Pass a sensible `initialSize` (e.g., `{ width: 400, height: 120 }`) or use CSS `@container` for initial paint. |
| Putting business threshold logic inside `shared/dom-hooks/` | Couples neutral hook to feature rules. | Keep `useResizeObserver` returning raw `{ width, height }`; compute feature flags in `model/` or `domain/`. |

---

## 5. React Internals: Beneath the Abstraction

`ResizeObserver` callbacks fire **after** layout and **before** paint in the browser's rendering pipeline. Because `requestAnimationFrame` schedules `setSize` for the next frame, React's Fiber reconciler processes the state update cleanly without triggering same-frame layout thrashing. Returning a new object `{ width, height }` only when `nextWidth !== prev.width || nextHeight !== prev.height` ensures `Object.is` bails out of unnecessary renders.

---

## 6. Performance, Bundling & React Compiler

- **Custom hook vs `react-resize-detector`**: Our custom `useResizeObserver` is ~35 lines (0 KB dependency). If you need built-in debounce/throttle or `handleWidth`/`handleHeight` toggles, `react-resize-detector` (which ships bundled TypeScript types—never install `@types/react-resize-detector`) is a solid alternative.
- **Observer sharing**: For dozens of identical cells, you can share one `ResizeObserver` instance via a `WeakMap<Element, (entry: ResizeObserverEntry) => void>`.

---

## 7. Accessibility (a11y) & Usability

- **Reflow & Zoom (WCAG 2.2 SC 1.4.10)**: Container-aware components ensure cards remain readable at 400% browser zoom without horizontal scrolling.
- **No focus loss**: Switching between `compact` and `expanded` markup must keep the same DOM element structure where interactive controls (`<button>`, `<a>`) live, so keyboard focus is not lost during resize.

---

## 8. Testing & Verification Patterns

### 8.1 Mocking `ResizeObserver` in Vitest / `jsdom`

```tsx
// src/shared/dom-hooks/__tests__/useResizeObserver.test.tsx
import { act, render, screen } from '@testing-library/react';
import { afterEach, beforeEach, describe, expect, it, vi } from 'vitest';
import { ResponsiveMetricCard } from '../../../features/analytics/ui/ResponsiveMetricCard';

let resizeCb: ResizeObserverCallback;

beforeEach(() => {
  vi.stubGlobal('requestAnimationFrame', (fn: FrameRequestCallback) => {
    fn(0);
    return 1;
  });
  vi.stubGlobal('cancelAnimationFrame', vi.fn());
  vi.stubGlobal(
    'ResizeObserver',
    vi.fn((cb: ResizeObserverCallback) => {
      resizeCb = cb;
      return { observe: vi.fn(), unobserve: vi.fn(), disconnect: vi.fn() };
    }),
  );
});

afterEach(() => {
  vi.unstubAllGlobals();
});

describe('ResponsiveMetricCard', () => {
  it('switches to compact layout below 320px', () => {
    render(<ResponsiveMetricCard label="MRR" value="$42k" delta="+12%" />);

    act(() => {
      resizeCb(
        [{ borderBoxSize: [{ inlineSize: 260, blockSize: 100 }] } as unknown as ResizeObserverEntry],
        {} as ResizeObserver,
      );
    });

    expect(screen.getByRole('article')).toHaveAttribute('data-layout', 'compact');
  });
});
```

### 8.2 Playwright Real-Browser Verification Notes

In Playwright:
- Render `<ResponsiveMetricCard />` inside a resizable grid or collapsible sidebar.
- Collapse the sidebar or resize viewport (`page.setViewportSize`) and assert `data-layout` transitions from `expanded` to `compact` with zero `ResizeObserver loop` console errors.

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `ResizeObserver` polyfill sometimes needed for older Safari | Modern browsers (2020+) all support `ResizeObserver` and `borderBoxSize` natively. |
| **React 18** | Automatic batching in `rAF` | `setSize` inside `requestAnimationFrame` batches with other updates. |
| **React 19** | `ref` as regular prop | Wrapping `ResponsiveMetricCard` to forward `ref` no longer requires `forwardRef`. |

---

## 10. Security & Hardening

- **DoS via layout thrashing**: Never compute expensive synchronous DOM reads (`offsetHeight`) inside `ResizeObserver` callbacks; read only `entry.borderBoxSize` or `entry.contentRect`.
- **Untrusted width values**: Clamp or validate numeric dimensions in `domain/` if used for SVG/canvas coordinate calculations.

---

## 11. Real-World Case Study

A collaborative whiteboard app places a `<Toolbar />` inside a resizable split pane. When the pane narrows below 420px, secondary buttons collapse into a `"More"` overflow menu. Using `shared/dom-hooks/useResizeObserver` with `requestAnimationFrame` debouncing and `borderBoxSize` kept the split-pane drag at a steady 60fps while preserving keyboard focus on the overflow trigger.

---

## 12. Interview Q&A

<details>
<summary>1. When should you prefer CSS `@container` queries over `ResizeObserver`?</summary>

Use CSS `@container` whenever only visual styling (grid columns, font size, hiding badges) changes. Use `ResizeObserver` when JavaScript logic, virtualized row counts, or SVG/Canvas dimensions depend on element size.

</details>

<details>
<summary>2. What causes `"ResizeObserver loop completed with undelivered notifications"`?</summary>

Changing an element's size synchronously inside its own `ResizeObserver` callback so it triggers another resize within the same frame. Scheduling updates via `requestAnimationFrame` resolves it.

</details>

<details>
<summary>3. Why prefer `entry.borderBoxSize` over `entry.contentRect`?</summary>

`borderBoxSize` includes padding and borders (matching `box-sizing: border-box`) and supports logical writing modes (`inlineSize` / `blockSize`), whereas `contentRect` is legacy.

</details>

<details>
<summary>4. Why round dimensions to integers before calling `setSize`?</summary>

Sub-pixel layout shifts during browser zoom or fractional DPI scaling cause noisy re-renders. Rounding with `Math.round` and checking equality prevents redundant renders.

</details>

<details>
<summary>5. How do you make `useResizeObserver` StrictMode-safe?</summary>

Cancel any queued `requestAnimationFrame` (`cancelAnimationFrame(frameId)`) and call `observer.disconnect()` in the `useEffect` cleanup function.

</details>

<details>
<summary>6. How do you test `ResizeObserver` in Vitest/jsdom?</summary>

`jsdom` lacks `ResizeObserver`. Stub `ResizeObserver` and `requestAnimationFrame` with `vi.stubGlobal`, then invoke the captured callback inside `act()`.

</details>

<details>
<summary>7. Should you install `@types/react-resize-detector` if using `react-resize-detector`?</summary>

No—`react-resize-detector` ships its own bundled TypeScript definitions; installing `@types/react-resize-detector` causes type conflicts.

</details>

<details>
<summary>8. How do you avoid layout flash on SSR with `useResizeObserver`?</summary>

Provide a realistic `initialSize` prop or use CSS `@container` for the initial server-rendered layout before hydration completes.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Build a `SizeBadge` pure `ui/` debug overlay</summary>

Create a component that displays the current `width x height` of its container using `useResizeObserver`.

```tsx
import { useResizeObserver } from '../../../shared/dom-hooks/useResizeObserver';

export function SizeBadge({ children }: { children: React.ReactNode }) {
  const { ref, size } = useResizeObserver<HTMLDivElement>();
  return (
    <div ref={ref} className="relative border p-4">
      <span className="absolute right-2 top-2 text-xs text-slate-500">
        {size.width} × {size.height}
      </span>
      {children}
    </div>
  );
}
```

</details>

<details>
<summary>Exercise 2 (Easy): Compute column count in `domain/` from container width</summary>

Write a pure `domain/` helper `computeGridColumns(width: number): 1 | 2 | 3` and pass its result to a pure `ui/` grid.

```tsx
// domain/grid.ts
export const computeGridColumns = (width: number): 1 | 2 | 3 =>
  width < 480 ? 1 : width < 900 ? 2 : 3;

// ui/AdaptiveGrid.tsx
export function AdaptiveGrid({ columns, children }: { columns: 1 | 2 | 3; children: React.ReactNode }) {
  return <div style={{ display: 'grid', gridTemplateColumns: `repeat(${columns}, minmax(0, 1fr))` }}>{children}</div>;
}
```

</details>

<details>
<summary>Exercise 3 (Medium): Add an optional `disabled` flag to `useResizeObserver`</summary>

Extend `useResizeObserver` so callers can pause observation when a panel is hidden (e.g., inside `<Activity mode="hidden">`).

```tsx
export function useConditionalResizeObserver<T extends Element = HTMLDivElement>(disabled: boolean) {
  const ref = useRef<T | null>(null);
  const [width, setWidth] = useState(0);

  useEffect(() => {
    const node = ref.current;
    if (disabled || !node || typeof ResizeObserver === 'undefined') return;
    const obs = new ResizeObserver(([e]) => e && setWidth(Math.round(e.contentRect.width)));
    obs.observe(node);
    return () => obs.disconnect();
  }, [disabled]);

  return { ref, width };
}
```

</details>

<details>
<summary>Exercise 4 (Medium): Auto-fit `<canvas>` resolution to container DPR</summary>

Use `useResizeObserver` to keep a `<canvas>` element's internal `width`/`height` attributes sharp on HiDPI screens.

```tsx
import { useEffect } from 'react';
import { useResizeObserver } from '../../../shared/dom-hooks/useResizeObserver';

export function SharpCanvas() {
  const { ref, size } = useResizeObserver<HTMLCanvasElement>();

  useEffect(() => {
    const canvas = ref.current;
    if (!canvas || size.width === 0) return;
    const dpr = window.devicePixelRatio || 1;
    canvas.width = size.width * dpr;
    canvas.height = size.height * dpr;
  }, [ref, size.width, size.height]);

  return <canvas ref={ref} className="h-48 w-full" />;
}
```

</details>

<details>
<summary>Exercise 5 (Hard): Share a single `ResizeObserver` across multiple components</summary>

Implement a module-level `WeakMap<Element, (entry: ResizeObserverEntry) => void>` pool so 100 observed elements share one `ResizeObserver`.

```ts
const callbacks = new WeakMap<Element, (entry: ResizeObserverEntry) => void>();
let sharedObserver: ResizeObserver | null = null;

function getSharedObserver(): ResizeObserver {
  if (!sharedObserver) {
    sharedObserver = new ResizeObserver((entries) => {
      for (const entry of entries) callbacks.get(entry.target)?.(entry);
    });
  }
  return sharedObserver;
}

export function observeElement(el: Element, cb: (entry: ResizeObserverEntry) => void): () => void {
  callbacks.set(el, cb);
  const obs = getSharedObserver();
  obs.observe(el);
  return () => {
    callbacks.delete(el);
    obs.unobserve(el);
  };
}
```

</details>

<details>
<summary>Exercise 6 (Hard): Write a Playwright test verifying zero `ResizeObserver loop` errors</summary>

Attach a `page.on('pageerror')` and `page.on('console')` listener in Playwright, resize the viewport from `1280px` to `300px`, and assert zero loop errors and `data-layout="compact"`.

```ts
import { expect, test } from '@playwright/test';

test('resizes cleanly without ResizeObserver loop errors', async ({ page }) => {
  const errors: string[] = [];
  page.on('console', (msg) => {
    if (msg.type() === 'error') errors.push(msg.text());
  });
  await page.goto('/analytics');
  await page.setViewportSize({ width: 300, height: 800 });
  await expect(page.getByRole('article')).toHaveAttribute('data-layout', 'compact');
  expect(errors.filter((e) => e.includes('ResizeObserver'))).toHaveLength(0);
});
```

</details>

---

**Navigation:** [← Previous: `react-intersection-observer` Library](./02-react-intersection-observer-library.md) | [Module Index](./README.md) | [Next: MutationObserver Use Cases →](./04-mutation-observer-use-cases.md)
