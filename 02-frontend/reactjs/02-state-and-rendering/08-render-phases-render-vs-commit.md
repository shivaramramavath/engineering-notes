# Render Phases: Render vs Commit

- **Topic**: `02-state-and-rendering`
- **React version**: React 19.3+ (Concurrent Fiber pipeline + React Compiler 1.0)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Understanding Render vs. Commit is essential for concurrent transitions (`useTransition`), DOM layout measurements (`useLayoutEffect`), and React Compiler purity guarantees.

---

## 1. Concept Overview

Updating the UI in React is never a single monolithic step. React splits every update into two distinct sequential phases:

1. **The Render (Reconciliation) Phase**:
   - React invokes your component functions to compute JSX and constructs a **Work-in-Progress (WIP)** Fiber tree, diffing it against the **Current** Fiber tree.
   - **Asynchronous, concurrent, and interruptible**: React can pause, yield to urgent user input, abandon, or restart a render pass.
   - **Golden Rule**: Must be **100% pure with zero side effects**.
2. **The Commit Phase**:
   - React applies the computed diff to the real browser DOM synchronously.
   - Executes `useInsertionEffect` (before DOM mutations), mutates DOM nodes, runs `useLayoutEffect` synchronously (pre-paint), lets the browser paint pixels, and schedules `useEffect` asynchronously (post-paint).
   - **Synchronous and non-interruptible**: Runs atomically to completion so users never see half-updated UI.

```text
1. RENDER PHASE (Interruptible, Pure, Zero DOM Writes)
   Component(props) ──> WIP Fiber Tree ──> Diff against Current Tree

2. COMMIT PHASE (Synchronous, Atomic)
   useInsertionEffect ──> DOM Mutations ──> useLayoutEffect ──> Browser Paint ──> useEffect (Async)
```

In our layered architecture (`domain/` → `api/` → `state/` → `model/` → `ui/`):
- `domain/` calculations and `ui/` JSX rendering execute in the **Render** phase and must stay pure.
- `useLayoutEffect` DOM measurements live in neutral `shared/dom-hooks/` (e.g., `useElementHeight`), and `useEffect` external sync lives in `model/`.

---

## 2. Key Mechanics & Architecture

### Double-Buffering (`current` vs. `workInProgress`)

React maintains two Fiber trees in memory:
- **`current` tree**: Represents what is currently committed on screen.
- **`workInProgress` (WIP) tree**: Constructed in memory during the Render phase.

Once DOM mutations finish in the Commit phase, React flips a single pointer (`root.current = workInProgress`), atomically promoting the WIP tree.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Component bodies, `useMemo`, and reducers run in **Render**; `useInsertionEffect`, DOM writes, and `useLayoutEffect` run synchronously in **Commit**; `useEffect` runs post-paint. |
| **Batching Semantics** | Automatic batching coalesces multiple state updates into one Render pass followed by one atomic Commit pass. |
| **StrictMode Behavior** | Dev StrictMode double-invokes Render-phase functions and runs `setup -> cleanup -> setup` on Commit effects. |
| **React Compiler Impact** | React Compiler 1.0 hoists/memoizes pure Render-phase expressions; impure side effects during Render violate Compiler rules. |

---

## 3. Real-World Code Examples

### Example 1: Observing Render vs. Layout Commit vs. Passive Post-Paint Order

```tsx
import { useEffect, useLayoutEffect, useState } from 'react';

export function PhaseTracer() {
  const [count, setCount] = useState(0);

  console.log(`[1. Render] count=${count}`);

  useLayoutEffect(() => {
    console.log(`[2. Commit - useLayoutEffect (pre-paint)] count=${count}`);
  }, [count]);

  useEffect(() => {
    console.log(`[3. Passive - useEffect (post-paint)] count=${count}`);
  }, [count]);

  return (
    <button type="button" onClick={() => setCount((c) => c + 1)}>
      Count: {count}
    </button>
  );
}
```
Console Output on Initial Mount (production mode):
```text
[1. Render] count=0
[2. Commit - useLayoutEffect (pre-paint)] count=0
[3. Passive - useEffect (post-paint)] count=0
```

### Example 2: Pre-Paint DOM Measurement (`shared/dom-hooks/` + `ui/`)

```ts
// shared/dom-hooks/useMeasuredHeight.ts (Neutral DOM hook — zero business logic)
import { useLayoutEffect, useRef, useState } from 'react';

export function useMeasuredHeight<T extends HTMLElement>() {
  const ref = useRef<T>(null);
  const [height, setHeight] = useState(0);

  useLayoutEffect(() => {
    if (ref.current) {
      setHeight(ref.current.getBoundingClientRect().height);
    }
  });

  return { ref, height };
}
```

```tsx
// features/tooltip/ui/TooltipView.tsx (Presentational ONLY)
import { useMeasuredHeight } from '../../../shared/dom-hooks/useMeasuredHeight';

export function TooltipView({ text }: { text: string }) {
  const { ref, height } = useMeasuredHeight<HTMLDivElement>();

  return (
    <div ref={ref} role="tooltip">
      <p>{text}</p>
      <span>Height: {Math.round(height)}px</span>
    </div>
  );
}
```
Because `useLayoutEffect` runs synchronously before browser paint, the measured height updates without any visible flicker.

### Example 3: Interruptible Concurrent Render with `useTransition` (`model/` + `ui/`)

```ts
// features/filter/model/useConcurrentFilterViewModel.ts
import { useState, useTransition } from 'react';

export function useConcurrentFilterViewModel(items: readonly string[]) {
  const [query, setQuery] = useState('');
  const [deferredQuery, setDeferredQuery] = useState('');
  const [isPending, startTransition] = useTransition();

  const onQueryChange = (next: string) => {
    // Urgent Render: input stays responsive immediately
    setQuery(next);
    // Low-priority Render: interruptible if user types another character
    startTransition(() => {
      setDeferredQuery(next);
    });
  };

  const filtered = items.filter((item) =>
    item.toLowerCase().includes(deferredQuery.toLowerCase())
  );

  return { query, filtered, isPending, onQueryChange };
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Reading `ref.current.getBoundingClientRect()` during Render | DOM nodes are not created or updated until Commit | Measure DOM geometry inside `useLayoutEffect` (in `shared/dom-hooks/`) |
| Using `useLayoutEffect` for network requests or analytics | Blocks browser paint synchronously until callback finishes | Use `useEffect` (post-paint) or event handlers |
| Calling `setState` unconditionally inside Render | Triggers an infinite Render loop (`Too many re-renders`) | Update state only in event handlers, effects, or guarded derived patterns |
| Mutating external variables during Render | Interruptible concurrent renders can pause and restart, duplicating mutations | Keep Render strictly pure |
| Expecting `useEffect` to run before the user sees pixels | `useEffect` intentionally runs *after* browser paint | Use `useLayoutEffect` only when pre-paint layout adjustment is required |
| Putting `useLayoutEffect` or `useEffect` data-fetching inside `ui/` | Violates layer boundaries | Keep DOM measurement in `shared/dom-hooks/` and data sync in `model/` |

---

## 5. React Internals: Beneath the Abstraction

1. **Work Loop (`workLoopConcurrent`)**:
   - `performUnitOfWork(wip)` runs `beginWork()` down the Fiber tree.
   - Under concurrent lanes (`useTransition`), React checks `shouldYield()` every ~5ms and yields to high-priority browser events if needed.
   - `completeWork()` bubbles up, collecting Fiber effect flags (`Placement`, `Update`, `Deletion`, `Passive`, `Layout`).
2. **Commit Root (`commitRootImpl`)**:
   - **Before Mutation**: Snapshots pre-mutation DOM state (`getSnapshotBeforeUpdate`).
   - **Mutation**: Runs `useInsertionEffect` cleanups/setups, then mutates the DOM (`appendChild`, `removeChild`, attribute updates).
   - **Layout**: Flips `root.current = finishedWork` and runs `useLayoutEffect` synchronously before yielding to browser paint.
   - **Passive**: Schedules `useEffect` cleanups and setups asynchronously after paint.

---

## 6. Performance, Bundling & React Compiler

- **Time slicing**: Because Render is pure and interruptible, `startTransition` lets React slice heavy list renders into ~5ms frames while keeping typing and clicks responsive.
- **Avoid unnecessary `useLayoutEffect`**: Overusing `useLayoutEffect` forces synchronous layout recalculations (reflows) before paint; default to `useEffect` unless measuring/positioning DOM.
- **React Compiler 1.0**: Reduces Render-phase work by caching unchanged subtrees so `beginWork()` skips them.

---

## 7. Accessibility (a11y) & Usability

- **Zero CLS / visual jumping**: Positioning popovers or tooltips in `useLayoutEffect` prevents elements from flashing at `(0, 0)` before jumping into place, avoiding disorientation for low-vision and motion-sensitive users.
- **Pending indicators**: Expose `isPending` from `useTransition` to `ui/` (e.g., `aria-busy={isPending}`) so screen readers know background filtering is in progress.

---

## 8. Testing & Verification Patterns

### Testing Render & Commit Ordering

```tsx
import { render, screen } from '@testing-library/react';
import { useEffect, useLayoutEffect } from 'react';
import { describe, it, expect } from 'vitest';

function OrderProbe({ log }: { log: string[] }) {
  log.push('render');
  useLayoutEffect(() => {
    log.push('layout');
  }, []);
  useEffect(() => {
    log.push('passive');
  }, []);
  return <span>Ready</span>;
}

describe('Render vs Commit order', () => {
  it('executes render -> layout -> passive in order', () => {
    const log: string[] = [];
    render(<OrderProbe log={log} />);
    expect(screen.getByText('Ready')).toBeInTheDocument();
    expect(log).toEqual(['render', 'layout', 'passive']);
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Legacy synchronous Stack/Fiber rendering by default | Render phase blocked main thread until Commit finished |
| **React 18** | Concurrent rendering (`createRoot`), `useTransition`, `useInsertionEffect` | Render phase became interruptible; `useLayoutEffect` warned on SSR |
| **React 19.0–19.3** | Async Transitions & Actions (`useActionState`), React 19.2 Performance Tracks | Chrome DevTools Performance Tracks visualize Render vs. Commit lanes directly |

---

## 10. Security & Hardening

- **Atomic Commit prevents partial UI exposure**: Because Commit is synchronous and non-interruptible, React never leaves half-rendered authenticated and unauthenticated DOM nodes mixed on screen during a transition.
- **Sanitize before Commit**: Validate/sanitize any untrusted URLs or text in `domain/` during or before Render so unsafe attributes never reach DOM mutations in Commit.

---

## 11. Real-World Case Study

A dashboard navigation bar animated an underline beneath the active tab by measuring `tabEl.getBoundingClientRect()` inside `useEffect`. On every route change, the underline briefly rendered at the *old* tab's position for 1 frame before jumping to the new tab. Moving the measurement into a neutral `shared/dom-hooks/useTabIndicator.ts` hook backed by `useLayoutEffect` moved the measurement into the pre-paint Commit phase, eliminating the 1-frame flicker completely.

---

## 12. Interview Q&A

<details>
<summary>1. What are the core differences between the Render phase and the Commit phase?</summary>

The Render phase calls component functions, produces React elements, and builds/diffs the WIP Fiber tree—it is pure, asynchronous, and interruptible. The Commit phase applies DOM mutations, runs `useLayoutEffect`, allows browser paint, and schedules `useEffect`—it is synchronous and non-interruptible.

</details>

<details>
<summary>2. Why must the Render phase be free of side effects?</summary>

In Concurrent React, a render pass can be paused, interrupted by a higher-priority event, and restarted. Side effects during render would execute multiple times or for abandoned renders, causing leaks and corrupted state.

</details>

<details>
<summary>3. When does `useLayoutEffect` run compared to `useEffect`?</summary>

`useLayoutEffect` runs synchronously in the Commit phase immediately after DOM mutations and *before* the browser paints. `useEffect` runs asynchronously *after* the browser paints.

</details>

<details>
<summary>4. What is Fiber double-buffering?</summary>

React keeps a `current` tree (what is on screen) and builds a `workInProgress` tree during Render. Once Commit finishes mutating the DOM, React swaps `root.current = workInProgress` in one atomic pointer assignment.

</details>

<details>
<summary>5. What is `useInsertionEffect` used for?</summary>

Introduced in React 18, `useInsertionEffect` runs synchronously *before* DOM mutations in Commit. It is meant specifically for CSS-in-JS libraries to inject `<style>` tags before `useLayoutEffect` reads layout geometry.

</details>

<details>
<summary>6. Why can't the Commit phase be interrupted?</summary>

If Commit yielded mid-update, the user would see a partially mutated DOM (visual tearing, broken layout, mismatched text and controls).

</details>

<details>
<summary>7. How does `useTransition` leverage the two-phase pipeline?</summary>

`startTransition` marks updates as low-priority in the Render phase, allowing React to yield to urgent user inputs (typing, clicking) and restart the transition render with newer inputs before committing.

</details>

<details>
<summary>8. Where should `useLayoutEffect` live in a layered architecture?</summary>

Inside neutral DOM behavior hooks in `shared/dom-hooks/` (like `useMeasuredHeight`), keeping `ui/` components declarative and `domain/` framework-free.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Fix Flickering Box Width Measurement</summary>

Move a `useEffect` width measurement to `useLayoutEffect` so the width is known before first paint.

```tsx
// Solution
import { useLayoutEffect, useRef, useState } from 'react';

export function NonFlickeringBox() {
  const [width, setWidth] = useState(0);
  const ref = useRef<HTMLDivElement>(null);

  useLayoutEffect(() => {
    if (ref.current) setWidth(ref.current.offsetWidth);
  }, []);

  return <div ref={ref}>Width: {width}px</div>;
}
```

</details>

<details>
<summary>Exercise 2 (Easy): Identify the Phase of Each Hook</summary>

Classify `useState` body execution, `useLayoutEffect`, and `useEffect` into Render, Pre-Paint Commit, or Post-Paint Passive.

**Answer:** `useState` body = Render; `useLayoutEffect` = Pre-Paint Commit; `useEffect` = Post-Paint Passive.

</details>

<details>
<summary>Exercise 3 (Medium): Scroll Restoration Before Paint</summary>

Restore `containerRef.current.scrollTop = savedOffset` before the browser paints when `viewId` changes.

```tsx
// Solution
import { useLayoutEffect, useRef } from 'react';

export function ScrollRestorer({ viewId, savedOffset }: { viewId: string; savedOffset: number }) {
  const ref = useRef<HTMLDivElement>(null);

  useLayoutEffect(() => {
    if (ref.current) ref.current.scrollTop = savedOffset;
  }, [viewId, savedOffset]);

  return <div ref={ref}>Content for {viewId}</div>;
}
```

</details>

<details>
<summary>Exercise 4 (Medium): Concurrent Search with `useTransition`</summary>

Keep an input responsive while filtering 5,000 items in a transition.

```tsx
// Solution
import { useState, useTransition } from 'react';

export function BigFilter({ items }: { items: readonly string[] }) {
  const [input, setInput] = useState('');
  const [filter, setFilter] = useState('');
  const [isPending, startTransition] = useTransition();

  return (
    <div>
      <input
        value={input}
        onChange={(e) => {
          setInput(e.target.value);
          startTransition(() => setFilter(e.target.value));
        }}
      />
      {isPending && <span>Updating...</span>}
      <p>Matches: {items.filter((i) => i.includes(filter)).length}</p>
    </div>
  );
}
```

</details>

<details>
<summary>Exercise 5 (Hard): Fix Infinite Render Loop</summary>

Why does `if (count < 3) setCount(count + 1);` inside the component body crash, and how do you fix it?

**Answer:** Calling `setCount` unconditionally during Render queues a new render on every pass, causing an infinite loop (`Too many re-renders`). Move the update into an event handler or a guarded `useEffect` if synchronizing with an external system.

</details>

<details>
<summary>Exercise 6 (Hard): Verify `useLayoutEffect` Runs Before `useEffect` in Vitest</summary>

Write a Vitest test confirming cleanup & setup execution order between `useLayoutEffect` and `useEffect`.

```tsx
import { render } from '@testing-library/react';
import { useEffect, useLayoutEffect } from 'react';
import { describe, it, expect } from 'vitest';

function Probe({ events }: { events: string[] }) {
  useLayoutEffect(() => {
    events.push('layout-setup');
    return () => events.push('layout-cleanup');
  }, []);
  useEffect(() => {
    events.push('effect-setup');
    return () => events.push('effect-cleanup');
  }, []);
  return null;
}

describe('Commit phase hook ordering', () => {
  it('runs layout before passive on mount and unmount', () => {
    const events: string[] = [];
    const { unmount } = render(<Probe events={events} />);
    unmount();
    expect(events).toEqual(['layout-setup', 'effect-setup', 'layout-cleanup', 'effect-cleanup']);
  });
});
```

</details>

---

**Navigation:** [← Previous: Immutable Updates with Immer](./07-immutable-updates-with-immer.md) | [Module Index](./README.md) | [Next: StrictMode Double-Rendering →](./09-strict-mode-double-rendering.md)
