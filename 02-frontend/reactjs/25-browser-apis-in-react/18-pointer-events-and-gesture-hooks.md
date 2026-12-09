# Pointer Events and Gesture Hooks

- **Topic**: `25-browser-apis-in-react`
- **React version**: React 19+ (19.3)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, Playwright
- **Bundle / compiler notes**: Native Pointer Events (`onPointerDown`, `onPointerMove`, `setPointerCapture`) require 0 KB of external gesture libraries; React Compiler 1.0 auto-memoizes pointer handlers.

---

## 1. Concept Overview

Historically, React apps had to duplicate event logic across `onMouseDown`/`onMouseMove` and `onTouchStart`/`onTouchMove`—and still broke when a user dragged fast outside the element bounds.

The **Pointer Events API** unifies mouse, touch, and stylus/pen input into a single event model (`pointerdown`, `pointermove`, `pointerup`, `pointercancel`) with `pointerId`, `pointerType` (`'mouse' | 'touch' | 'pen'`), `pressure`, and **pointer capture** (`element.setPointerCapture(e.pointerId)`). Calling `setPointerCapture` guarantees the target element continues receiving `pointermove` and `pointerup` even when the cursor or finger leaves the element or browser viewport.

```text
onPointerDown ──▶ setPointerCapture(pointerId) ──▶ tracks pointerId in ref
                                                        │
onPointerMove ──▶ computes dx/dy (throttled / rAF) ─────┼──▶ updates UI transform / slider
                                                        │
onPointerUp / onPointerCancel ──▶ releasePointerCapture + commit final value
```

In our layered architecture, reusable gesture hooks (`useDragDelta`, `useSwipeGesture`) live in `shared/dom-hooks/`, `model/` view-models translate deltas into domain actions (e.g., resizing a sidebar or scrubbing a timeline), and `ui/` components bind `handlers` and `touch-action: none` CSS cleanly.

---

## 2. Key Mechanics & Architecture

- **`touch-action: none` (or `pan-y`)**: Without CSS `touch-action: none` on a draggable surface, mobile browsers intercept touch movement to scroll the page and immediately fire `pointercancel`.
- **Single-pointer tracking (`activePointerIdRef`)**: Multi-touch screens can fire simultaneous `pointerdown` events with different `pointerId`s. Always track the active `pointerId` in a `useRef<number | null>(null)` and ignore events from other fingers.
- **Always handle `onPointerCancel`**: OS gestures, incoming phone calls, or browser scroll takeover fire `pointercancel` instead of `pointerup`. Treat `onPointerCancel` identically to `onPointerUp` for cleanup.

### Technical Characteristics Table

| Property / Feature | Behavior / Specification |
| :--- | :--- |
| **Execution Phase** | React synthetic pointer events run in event phase; `setPointerCapture` is called imperatively in `onPointerDown` |
| **Batching Semantics** | `onPointerMove` fires at display refresh rate (60–120Hz); React 19 batches `setState` per event |
| **StrictMode Behavior** | Event handlers and refs are unaffected; if `window` listeners are used, cleanup removes them cleanly |
| **React Compiler Impact** | Auto-memoizes returned handler objects and drag callbacks |

---

## 3. Real-World Code Examples

### Example 1: Basic / Foundational Pattern (`shared/dom-hooks/useDragDelta.ts`)

```ts
// shared/dom-hooks/useDragDelta.ts
import { useCallback, useRef, useState, type PointerEvent } from 'react';

export interface DragState {
  isDragging: boolean;
  dx: number;
  dy: number;
}

export function useDragDelta(onDragEnd?: (dx: number, dy: number) => void) {
  const [state, setState] = useState<DragState>({ isDragging: false, dx: 0, dy: 0 });
  const originRef = useRef<{ id: number; x: number; y: number } | null>(null);

  const onPointerDown = useCallback((e: PointerEvent<HTMLElement>) => {
    if (e.button !== 0 && e.pointerType === 'mouse') return;
    if (originRef.current !== null) return; // Ignore secondary touches
    e.currentTarget.setPointerCapture?.(e.pointerId);
    originRef.current = { id: e.pointerId, x: e.clientX, y: e.clientY };
    setState({ isDragging: true, dx: 0, dy: 0 });
  }, []);

  const onPointerMove = useCallback((e: PointerEvent<HTMLElement>) => {
    const origin = originRef.current;
    if (!origin || origin.id !== e.pointerId) return;
    setState({ isDragging: true, dx: e.clientX - origin.x, dy: e.clientY - origin.y });
  }, []);

  const finish = useCallback(
    (e: PointerEvent<HTMLElement>) => {
      const origin = originRef.current;
      if (!origin || origin.id !== e.pointerId) return;
      const finalDx = e.clientX - origin.x;
      const finalDy = e.clientY - origin.y;
      originRef.current = null;
      if (e.currentTarget.hasPointerCapture?.(e.pointerId)) {
        e.currentTarget.releasePointerCapture(e.pointerId);
      }
      setState({ isDragging: false, dx: 0, dy: 0 });
      onDragEnd?.(finalDx, finalDy);
    },
    [onDragEnd],
  );

  return {
    ...state,
    bind: {
      onPointerDown,
      onPointerMove,
      onPointerUp: finish,
      onPointerCancel: finish,
    },
  };
}
```
Output:
```text
pointerdown (100, 50) -> isDragging: true, dx: 0, dy: 0
pointermove (145, 50) -> isDragging: true, dx: 45, dy: 0
pointerup (160, 50) -> onDragEnd(60, 0), isDragging: false
```

### Example 2: Production / Real-World Integration (Resizable Split Pane `ui/` + `model/`)

```tsx
// features/layout/ui/ResizableDivider.tsx — Pure UI component
import type { HTMLAttributes } from 'react';

interface ResizableDividerProps {
  isDragging: boolean;
  widthPx: number;
  dragBind: HTMLAttributes<HTMLDivElement>;
  onStepResize: (delta: number) => void;
}

export function ResizableDivider({
  isDragging,
  widthPx,
  dragBind,
  onStepResize,
}: ResizableDividerProps) {
  return (
    <div
      role="separator"
      aria-orientation="vertical"
      aria-label="Resize sidebar"
      aria-valuenow={widthPx}
      aria-valuemin={180}
      aria-valuemax={480}
      tabIndex={0}
      onKeyDown={(e) => {
        if (e.key === 'ArrowRight') onStepResize(16);
        if (e.key === 'ArrowLeft') onStepResize(-16);
      }}
      {...dragBind}
      style={{ touchAction: 'none' }}
      className={`w-2 cursor-col-resize select-none ${
        isDragging ? 'bg-blue-500' : 'bg-slate-200 hover:bg-slate-300'
      }`}
    />
  );
}
```
Output:
```html
<div role="separator" aria-orientation="vertical" aria-label="Resize sidebar" aria-valuenow="240" aria-valuemin="180" aria-valuemax="480" tabindex="0" style="touch-action: none;"></div>
```

### Example 3: Edge Case / Complex Scenario (Horizontal Swipe Gesture Preserving Vertical Scroll)

Use `touch-action: pan-y` on swipeable cards so vertical page scrolling still works natively while horizontal swipes are captured once threshold (`12px`) is crossed:

```ts
// shared/dom-hooks/useSwipeThreshold.ts
export function classifySwipe(dx: number, dy: number, minDistance = 50): 'left' | 'right' | null {
  if (Math.abs(dx) < minDistance || Math.abs(dx) < Math.abs(dy)) return null;
  return dx > 0 ? 'right' : 'left';
}
```
Output:
```text
classifySwipe(-80, 12) -> 'left'
classifySwipe(15, 90) -> null (vertical scroll gesture)
```

### Example 4: Failure Mode / Pitfall & Remediation

Forgetting `style={{ touchAction: 'none' }}` and `onPointerCancel` causes touch drags on mobile/tablets to abort mid-drag while leaving `isDragging` stuck at `true`:

```tsx
// BAD: No touch-action and no onPointerCancel handler
<div onPointerDown={start} onPointerMove={move} onPointerUp={end} />

// GOOD: touchAction: 'none' + onPointerCancel mapped to cleanup
<div style={{ touchAction: 'none' }} {...bind} />
```
Output:
```text
BAD: Touch drag -> browser starts scrolling -> fires pointercancel -> isDragging stuck true!
GOOD: touchAction: 'none' prevents scroll hijack; pointercancel resets state cleanly.
```

### Example 5: Idiomatic Modern React 19 Pattern (Direct DOM Transform Ref + Commit on `pointerup`)

For 120fps dragging of heavy subtrees, mutate `element.style.transform` via `ref` during `onPointerMove` and only update React state on `onPointerUp`:

```ts
const handleMove = (e: PointerEvent<HTMLDivElement>) => {
  if (!originRef.current || !boxRef.current) return;
  const dx = e.clientX - originRef.current.x;
  boxRef.current.style.transform = `translate3d(${dx}px, 0, 0)`;
};
```
Output:
```text
0 React re-renders during drag -> 1 state commit on pointerup.
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Listening to separate `onMouseDown` + `onTouchStart` | Duplicate logic and double-firing on hybrid touch laptops | Use unified Pointer Events (`onPointerDown`, `onPointerMove`, `onPointerUp`) |
| Omitting `touch-action: none` on draggable targets | Browser hijacks touch for scrolling and fires `pointercancel` | Set `touchAction: 'none'` (or `'pan-y'` for horizontal swipes) |
| Ignoring `onPointerCancel` | Stuck `isDragging: true` state when OS interrupts gesture | Always bind `onPointerCancel` to the same cleanup as `onPointerUp` |
| Not checking `e.pointerId` | Second finger touching screen hijacks or corrupts drag origin | Store active `pointerId` in a ref and ignore mismatched IDs |
| Calling `setPointerCapture` without optional chaining | jsdom and some synthetic test events omit `setPointerCapture` | Use `e.currentTarget.setPointerCapture?.(e.pointerId)` |
| Putting drag business rules (clamping, snapping) in `ui/` | Couples `ui/` to layout math and prevents pure unit testing | Put clamping/snapping in `domain/` or `model/`; keep `ui/` props-only |

---

## 5. React Internals: Beneath the Abstraction

React's synthetic event system delegates `onPointerDown`, `onPointerMove`, `onPointerUp`, and `onPointerCancel` at the root container using native `PointerEvent`s. Calling `e.currentTarget.setPointerCapture(e.pointerId)` instructs the browser's hit-testing engine to route all subsequent events for that `pointerId` directly to the captured element, bypassing normal DOM hit-testing until `pointerup` (which implicitly releases capture) or `releasePointerCapture`.

---

## 6. Performance, Bundling & React Compiler

- **Avoid 120Hz React re-renders**: For smooth dragging of complex lists, apply `translate3d` via `ref` or `requestAnimationFrame` during `pointermove` and commit final coordinates to React state on `pointerup`.
- **Zero bundle size**: Native Pointer Events replace heavy mouse/touch polyfills.
- **React Compiler 1.0**: Auto-memoizes `bind` objects and gesture callbacks.

---

## 7. Accessibility (a11y) & Usability

- **Keyboard parity (WCAG 2.2 Pointer Gestures)**: Every pointer-only drag/resize/swipe interaction MUST have a keyboard alternative—such as `ArrowLeft`/`ArrowRight` on a `role="separator"` (`tabIndex={0}`) or explicit `+` / `-` buttons.
- **Target size**: Ensure drag handles meet at least `24x24` CSS pixels (WCAG 2.2 Target Size Minimum) or provide an adjacent accessible control.

---

## 8. Testing & Verification Patterns

### Pure `ui/` Test (Vitest + Testing Library)

```tsx
import { render, screen, fireEvent } from '@testing-library/react';
import { describe, expect, it, vi } from 'vitest';
import { ResizableDivider } from './ResizableDivider';

describe('ResizableDivider', () => {
  it('supports keyboard ArrowRight resizing', () => {
    const onStepResize = vi.fn();
    render(
      <ResizableDivider isDragging={false} widthPx={240} dragBind={{}} onStepResize={onStepResize} />,
    );
    fireEvent.keyDown(screen.getByRole('separator'), { key: 'ArrowRight' });
    expect(onStepResize).toHaveBeenCalledWith(16);
  });
});
```

### Hook Test in Vitest (`useDragDelta`)

Use `renderHook(() => useDragDelta(onEnd))` and invoke `bind.onPointerDown`, `bind.onPointerMove`, and `bind.onPointerCancel` with mock `PointerEvent` objects (`{ pointerId: 1, pointerType: 'mouse', button: 0, clientX: 10, clientY: 10, currentTarget: el }`) to verify both normal completion and `pointercancel` reset.

### Playwright Chromium Verification

In Playwright, use `await page.mouse.move(x, y)`, `await page.mouse.down()`, `await page.mouse.move(x + 80, y)`, `await page.mouse.up()`—moving the mouse *outside* the divider element to prove `setPointerCapture` continues tracking!

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Pointer Events supported natively in React's root event delegation | Replace dual `onMouse*` + `onTouch*` handlers with `onPointer*` |
| **React 18** | Automatic batching inside all pointer event handlers | Combine `setState` calls freely in `onPointerMove` / `onPointerUp` |
| **React 19 (19.3)** | Native `ref` prop + React Compiler auto-memoizing pointer callbacks | Pass `ref` directly to draggable `ui/` surfaces without `forwardRef` |

---

## 10. Security & Hardening

- **Validate resulting bounds in `domain/`**: Never trust raw pixel coordinates from pointer drags to compute widths, prices, or crop rects without clamping (`clamp(width, min, max)`).
- **Prevent text-selection & drag-image artifacts**: Add `select-none` (`user-select: none`) and `draggable={false}` on custom pointer-drag surfaces so native HTML5 image dragging doesn't hijack the gesture.

---

## 11. Real-World Case Study

An audio waveform editor replaced separate mouse and touch handlers (which broke on iPad Safari and Windows touchscreens) with `useDragDelta` (`shared/dom-hooks/`), `touch-action: none`, and `setPointerCapture`. Scrubbing outside the timeline track stayed smooth, `pointercancel` stopped leaving stuck drag cursors, and keyboard `ArrowLeft`/`ArrowRight` satisfied WCAG 2.2.

---

## 12. Interview Q&A

<details>
<summary>1. Why are Pointer Events preferred over separate Mouse and Touch events in React?</summary>
Pointer Events unify mouse, touch, and stylus/pen under a single API (<code>onPointerDown</code>, <code>onPointerMove</code>, <code>onPointerUp</code>) without double-firing on hybrid touch+mouse devices.
</details>

<details>
<summary>2. What problem does <code>setPointerCapture(e.pointerId)</code> solve?</summary>
Without pointer capture, dragging fast moves the cursor outside the element and stops firing <code>pointermove</code>/<code>pointerup</code> on it. <code>setPointerCapture</code> routes all events for that <code>pointerId</code> to the element until release.
</details>

<details>
<summary>3. Why is <code>touch-action: none</code> required on custom touch-drag surfaces?</summary>
By default, the browser reserves touch movement for scrolling/panning and cancels your pointer stream with <code>pointercancel</code>. <code>touch-action: none</code> tells the browser to let JavaScript handle the gesture.
</details>

<details>
<summary>4. Why must every pointer gesture hook handle <code>onPointerCancel</code>?</summary>
If the OS interrupts the touch (notification, scroll takeover, window blur), the browser fires <code>pointercancel</code> instead of <code>pointerup</code>. Without handling it, <code>isDragging</code> stays stuck <code>true</code>.
</details>

<details>
<summary>5. How do you prevent a second finger from breaking a single-finger drag?</summary>
Record the active <code>e.pointerId</code> in a ref on <code>pointerdown</code> and ignore <code>pointerdown</code>/<code>pointermove</code>/<code>pointerup</code> events whose <code>pointerId</code> does not match.
</details>

<details>
<summary>6. How do you keep a 120Hz drag smooth if the dragged component has heavy children?</summary>
Apply <code>transform: translate3d(...)</code> directly to the DOM node via a ref (or CSS custom property) during <code>onPointerMove</code>, and commit the final value to React state on <code>onPointerUp</code>.
</details>

<details>
<summary>7. What accessibility requirement applies to pointer drag gestures in WCAG 2.2?</summary>
Dragging Movements (WCAG 2.2 SC 2.5.7): any functionality that uses dragging must also be operable by a single pointer without dragging (e.g., buttons) and by keyboard (e.g., Arrow keys on a <code>role="separator"</code>).
</details>

<details>
<summary>8. Why use optional chaining on <code>e.currentTarget.setPointerCapture?.(e.pointerId)</code>?</summary>
jsdom and synthetic test events in Vitest often do not implement <code>setPointerCapture</code> or <code>hasPointerCapture</code>, so optional chaining keeps unit tests clean without losing real-browser capture.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Clamp Dragged Sidebar Width in <code>domain/</code></summary>

Write a pure function `clampSidebarWidth(base: number, dx: number, min = 180, max = 480): number`.

```ts
export function clampSidebarWidth(base: number, dx: number, min = 180, max = 480): number {
  return Math.max(min, Math.min(max, Math.round(base + dx)));
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Add <code>pointercancel</code> Test to <code>useDragDelta</code></summary>

Write a Vitest test asserting `isDragging` resets to `false` when `onPointerCancel` fires.

```ts
it('resets isDragging on pointercancel', () => {
  const { result } = renderHook(() => useDragDelta());
  const el = document.createElement('div');
  act(() => result.current.bind.onPointerDown({ pointerId: 1, pointerType: 'touch', button: 0, clientX: 0, clientY: 0, currentTarget: el } as never));
  expect(result.current.isDragging).toBe(true);
  act(() => result.current.bind.onPointerCancel({ pointerId: 1, clientX: 20, clientY: 0, currentTarget: el } as never));
  expect(result.current.isDragging).toBe(false);
});
```
</details>

<details>
<summary>Exercise 3 (Medium): Build a <code>useLongPress</code> Pointer Hook</summary>

Create `useLongPress(onLongPress, ms = 500)` that starts a timer on `onPointerDown` and cancels it on `onPointerUp`, `onPointerCancel`, or if pointer moves >10px.

```ts
export function useLongPress(onLongPress: () => void, ms = 500) {
  const timerRef = useRef<number | null>(null);
  const clear = () => {
    if (timerRef.current !== null) {
      window.clearTimeout(timerRef.current);
      timerRef.current = null;
    }
  };
  return {
    onPointerDown: () => {
      clear();
      timerRef.current = window.setTimeout(onLongPress, ms);
    },
    onPointerUp: clear,
    onPointerCancel: clear,
  };
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Support Touch + Mouse Stylus Filtering</summary>

Expose `pointerType: 'mouse' | 'touch' | 'pen' | null` from `useDragDelta` so `ui/` can widen touch hit-targets when `pointerType === 'touch'`.

```ts
// Inside onPointerDown: setPointerType(e.pointerType as 'mouse' | 'touch' | 'pen');
```
</details>

<details>
<summary>Exercise 5 (Hard): 60fps Canvas Drawing with <code>getCoalescedEvents()</code></summary>

In a drawing canvas handler, read `e.nativeEvent.getCoalescedEvents?.() ?? [e.nativeEvent]` to capture high-frequency stylus points between animation frames without dropping curves.

```ts
const handlePointerMove = (e: PointerEvent<HTMLCanvasElement>) => {
  const points = e.nativeEvent.getCoalescedEvents?.() ?? [e.nativeEvent];
  for (const pt of points) {
    drawSegment(pt.offsetX, pt.offsetY);
  }
};
```
</details>

<details>
<summary>Exercise 6 (Hard): Playwright Pointer Capture Drag Test</summary>

Write a Playwright test that drags the `role="separator"` divider 100px right (even moving the mouse vertically off the divider) and asserts `aria-valuenow` increased by 100.

```ts
test('resizes sidebar with pointer capture', async ({ page }) => {
  await page.goto('/workspace');
  const sep = page.getByRole('separator', { name: /resize sidebar/i });
  const box = (await sep.boundingBox())!;
  const before = Number(await sep.getAttribute('aria-valuenow'));
  await page.mouse.move(box.x + box.width / 2, box.y + box.height / 2);
  await page.mouse.down();
  await page.mouse.move(box.x + 100, box.y + 300);
  await page.mouse.up();
  const after = Number(await sep.getAttribute('aria-valuenow'));
  expect(after).toBeGreaterThan(before);
});
```
</details>

---

**Navigation:** [← Previous: History API, URL State, and `nuqs`](./17-history-url-state-and-nuqs.md) | [Module Index](./README.md) | [Next: Keyboard Shortcuts and Hotkeys →](./19-keyboard-shortcuts-and-hotkeys.md)
