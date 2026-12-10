# Event System

- **Topic**: `17-react-internals`
- **React version**: React 17+ (React 19.3 baseline)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Event delegation plugins live in `react-dom`; event handlers are stored on `fiber.memoizedProps` rather than attached to individual DOM nodes, and React Compiler 1.0 auto-memoizes inline event handlers passed to `ui/` components.

---

## 1. Concept Overview

When you write `<button onClick={onSave}>`, React does **not** call `button.addEventListener('click', onSave)`. Instead, React attaches a single set of native listeners onto your **root container** (`#root` passed to `createRoot`) and simulates capture and bubble propagation by walking up the **Fiber tree**.

```mermaid
flowchart TB
    Btn["User clicks &lt;button&gt;"] -->|1. Native DOM bubble| Root["#root container listener\n(React 17+ root delegation)"]
    Root -->|2. Lookup target Fiber| FiberTarget["button Fiber"]
    FiberTarget -->|3. Walk fiber.return up\ncollecting Capture + Bubble| Dispatch["Run onClickCapture (top-down)\nthen onClick (bottom-up)\nwith SyntheticEvent"]
    Dispatch -->|4. Assign Lane| Sched["Discrete -> SyncLane\nContinuous -> InputContinuousLane"]
```

Why delegate at the root?
- **Zero DOM listener churn**: Updating `onClick` only swaps a reference on `fiber.memoizedProps`, never calling `addEventListener`/`removeEventListener` per render.
- **Cross-browser normalization**: Every handler receives a `SyntheticEvent` with consistent `target`, `currentTarget`, `preventDefault()`, and `stopPropagation()`.
- **Priority tagging**: React knows whether an event is discrete (`click`, `keydown`) or continuous (`scroll`, `pointermove`) and assigns the matching [Priority Lane](./03-scheduler-and-lanes.md) before running your handler.

In our layered architecture (`domain/` → `api/` → `state/` → `model/` → `ui/`):
- **`ui/` attaches JSX event props**: `onClick`, `onChange`, `onKeyDown` live on semantic HTML elements (`<button>`, `<input>`) in `ui/`, forwarding clean domain actions up to `model/`.
- **`shared/dom-hooks` handles native listeners**: Escape hatches like `document` click-outside or non-passive `wheel` listeners live in neutral `shared/dom-hooks/` hooks, never ad-hoc inside `ui/` business logic.

---

## 2. Key Mechanics & Architecture

### Root Delegation & Fiber Tree Propagation

1. **Registration at `createRoot(container)`**: `listenToAllSupportedEvents(container)` attaches capture and bubble listeners on `#root` for all delegable DOM events (exceptions like `scroll`, `load`, `error`, and `toggle` do not bubble or are attached directly to the element).
2. **Target lookup**: When a native event reaches `#root`, React reads the internal pointer on `nativeEvent.target` to locate the matching `HostComponent` Fiber.
3. **Two-phase collection**: React walks `fiber.return` up to `HostRoot`, collecting `on*Capture` listeners (executed top-down) and `on*` bubble listeners (executed bottom-up).
4. **Portal bubbling**: Because propagation walks `fiber.return` rather than `element.parentNode`, events inside a React `<Portal>` bubble up to their **React parent**, even though the DOM node lives under `document.body`.

### Native vs. React Listener Order

```text
1. Native listener on the target element itself       (runs FIRST)
2. Native listener on an ancestor inside #root        (runs SECOND)
3. React's #root capture & bubble handlers            (runs THIRD)
4. Native listener on document / window               (runs LAST — blocked if React calls e.stopPropagation())
```

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Runs **outside** Render and Commit phases (triggered by browser events). Safe for side effects, API calls, and ref mutations. |
| **Batching Semantics** | All `setState` calls inside a React event handler (and across `await` continuations in React 18+) batch into one render. |
| **StrictMode Behavior** | Event handlers are **not** double-invoked by StrictMode (unlike render functions and effects). |
| **React Compiler Impact** | React Compiler 1.0 caches inline arrow handlers (`onClick={() => onSelect(id)}`) in `_c()`, preserving reference identity for child bailouts. |

---

## 3. Real-World Code Examples

### Example 1: Layered `ui/` Button + `model/` Handler + `shared/dom-hooks` Click-Outside

```ts
// shared/dom-hooks/useClickOutside.ts — Neutral DOM hook (no business logic)
import { useEffect, type RefObject } from 'react';

export function useClickOutside(
  ref: RefObject<HTMLElement | null>,
  onOutside: () => void,
  enabled: boolean,
) {
  useEffect(() => {
    if (!enabled) return;
    const handlePointerDown = (e: PointerEvent) => {
      if (ref.current && !ref.current.contains(e.target as Node)) {
        onOutside();
      }
    };
    document.addEventListener('pointerdown', handlePointerDown);
    return () => document.removeEventListener('pointerdown', handlePointerDown);
  }, [ref, onOutside, enabled]);
}
```

```tsx
// ui/DropdownMenu.tsx — Strictly presentational (React 19 ref prop, semantic <button>)
import type { Ref } from 'react';

export interface DropdownMenuProps {
  isOpen: boolean;
  onToggle: () => void;
  onSelectItem: (id: string) => void;
  items: readonly { id: string; label: string }[];
  menuRef?: Ref<HTMLDivElement>;
}

export function DropdownMenu({
  isOpen,
  onToggle,
  onSelectItem,
  items,
  menuRef,
}: DropdownMenuProps) {
  return (
    <div ref={menuRef} className="relative inline-block">
      <button type="button" aria-expanded={isOpen} aria-haspopup="menu" onClick={onToggle}>
        Actions
      </button>
      {isOpen && (
        <ul role="menu">
          {items.map((item) => (
            <li key={item.id} role="none">
              <button type="button" role="menuitem" onClick={() => onSelectItem(item.id)}>
                {item.label}
              </button>
            </li>
          ))}
        </ul>
      )}
    </div>
  );
}
```

### Example 2: `target` vs. `currentTarget` and Portal Bubbling

```tsx
// Demonstrates fiber-tree bubbling across a Portal and target vs currentTarget
import { createPortal } from 'react-dom';

export function PortalEventDemo({ onLog }: { onLog: (msg: string) => void }) {
  return (
    <div
      onClickCapture={() => onLog('1. Parent Capture')}
      onClick={(e) => {
        onLog(`3. Parent Bubble (target=${(e.target as HTMLElement).tagName}, currentTarget=${e.currentTarget.tagName})`);
      }}
    >
      {createPortal(
        <button type="button" onClick={() => onLog('2. Portaled Button Bubble')}>
          Click Portal
        </button>,
        document.body,
      )}
    </div>
  );
}
```

`Output:`
```text
1. Parent Capture
2. Portaled Button Bubble
3. Parent Bubble (target=BUTTON, currentTarget=DIV)
```

### Example 3: Failure Mode & Fix — Passive `onWheel` `preventDefault()` Warning

Browsers treat `wheel`, `touchstart`, and `touchmove` listeners on root/document/window as **passive** by default, so calling `e.preventDefault()` inside React's `onWheel` fails silently with a console warning:

```tsx
// BAD: React registers onWheel passively at #root -> preventDefault() is ignored!
export function BrokenZoomBox() {
  return <div onWheel={(e) => e.preventDefault()}>Scrollable</div>;
}

// GOOD: Attach a non-passive native listener to the element via shared/dom-hooks
import { useEffect, useRef } from 'react';

export function FixedZoomBox() {
  const boxRef = useRef<HTMLDivElement | null>(null);

  useEffect(() => {
    const el = boxRef.current;
    if (!el) return;
    const onWheel = (e: WheelEvent) => e.preventDefault();
    el.addEventListener('wheel', onWheel, { passive: false });
    return () => el.removeEventListener('wheel', onWheel);
  }, []);

  return <div ref={boxRef}>Zoomable Canvas</div>;
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Putting `onClick` on a `<div>` instead of `<button>`** | Loses keyboard (`Enter`/`Space`), focusability, and screen-reader button semantics. | Always use `<button type="button">` or `<a>` in `ui/` components. |
| **Confusing `e.target` and `e.currentTarget`** | `target` is the deepest clicked child (e.g., `<svg>` icon); `currentTarget` is the element holding the handler. | Use `e.currentTarget` when reading `dataset` or element attributes from the handler's element. |
| **Expecting `e.stopPropagation()` to block child native listeners** | React's listener sits at `#root`, so native listeners on child elements have *already* executed. | Only use `stopPropagation()` to stop React ancestor fibers or `document`/`window` listeners. |
| **Calling `e.persist()` or worrying about pooled events** | Event pooling was removed in React 17; `SyntheticEvent` objects are safe across `await`. | Remove `e.persist()` calls—it is a legacy no-op. |
| **Relying on Error Boundaries to catch thrown errors in `onClick`** | Error Boundaries only catch errors during Render, Lifecycle/Effects, and Constructors—never event handlers. | Wrap async/throwable handler logic in `try/catch` inside `model/` and update error state. |
| **Calling `e.preventDefault()` inside `onWheel` / `onTouchMove`** | Root-delegated wheel/touch listeners are passive by default in modern browsers. | Use CSS (`touch-action: none`, `overscroll-behavior`) or attach `{ passive: false }` natively via `useEffect`. |

---

## 5. React Internals: Beneath the Abstraction

1. **No Event Pooling (React 17+)**: In React 16, `SyntheticEvent` instances were reused from a pool and nullified after the handler returned. React 17+ creates a fresh `SyntheticEvent` per dispatch, making async reads (`await api(); console.log(e.type);`) completely safe.
2. **Normalized Events**:
   - `onChange` on `<input>`/`<textarea>`/`<select>` listens to native `input` (plus `change`/`keydown` polyfills) so it fires on **every keystroke**, unlike native DOM `change` which fires on blur.
   - `onFocus` and `onBlur` are implemented via native `focusin` and `focusout`, which **bubble** through the Fiber tree.
   - `onScroll` does **not** bubble in React 17+ (matching native DOM behavior).
3. **Priority Dispatch Wrapper (`dispatchEventForPluginEventSystem`)**: Before invoking collected handlers, React inspects the event name and wraps execution in `DiscreteEventPriority` (`SyncLane`) or `ContinuousEventPriority` (`InputContinuousLane`).

---

## 6. Performance, Bundling & React Compiler

- **React Compiler 1.0**: Inline handlers like `onClick={() => onSelect(item.id)}` inside `.map()` used to break `React.memo` on child rows. React Compiler 1.0 automatically caches closures in `_c()`, preserving callback identity whenever `onSelect` and `item.id` are unchanged.
- **Delegation memory savings**: A 10,000-cell data grid with `onClick` on every cell registers **0** extra DOM listeners—only the single `#root` listener handles all cells.

---

## 7. Accessibility (a11y) & Usability

- **Keyboard activation parity**: Native `<button>` fires `onClick` for mouse clicks, touch taps, `Enter`, and `Space` automatically. Never reimplement button clicks on `<span>` or `<div>`.
- **Escape key dismissal**: Pair `useClickOutside` with a `keydown` (`Escape`) listener in `shared/dom-hooks` for accessible modals, popovers, and dropdown menus (WCAG 2.2).

---

## 8. Testing & Verification Patterns

Prefer `@testing-library/user-event` over `fireEvent` so tests exercise real pointer, focus, and keyboard event sequences through `#root`:

```tsx
// ui/DropdownMenu.test.tsx — Props-only test with userEvent
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { describe, expect, it, vi } from 'vitest';
import { DropdownMenu } from './DropdownMenu';

describe('DropdownMenu', () => {
  it('emits onToggle and onSelectItem via keyboard and pointer', async () => {
    const user = userEvent.setup();
    const onToggle = vi.fn();
    const onSelectItem = vi.fn();

    render(
      <DropdownMenu
        isOpen
        onToggle={onToggle}
        onSelectItem={onSelectItem}
        items={[{ id: 'edit', label: 'Edit' }]}
      />,
    );

    await user.click(screen.getByRole('button', { name: 'Actions' }));
    expect(onToggle).toHaveBeenCalledTimes(1);

    await user.click(screen.getByRole('menuitem', { name: 'Edit' }));
    expect(onSelectItem).toHaveBeenCalledWith('edit');
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Moved delegation from `document` to `#root`; removed `SyntheticEvent` pooling; `onScroll` stopped bubbling. | Remove `e.persist()`; test micro-frontends / click-outside listeners against `#root`. |
| **React 18** | Automatic batching across all events and async promises; discrete vs continuous event priorities mapped to Lanes. | No manual `unstable_batchedUpdates` needed in async handlers. |
| **React 19 (19.3)** | Native `<form action={fn}>` & `<button formAction={fn}>` integrate with `useActionState`/`useFormStatus`; Compiler 1.0 caches inline handlers. | Prefer `<form action={...}>` over `onSubmit` + `e.preventDefault()` for async form mutations. |

---

## 10. Security & Hardening

- **Validate `e.target` in global listeners**: When writing `document` listeners in `shared/dom-hooks`, never assume `e.target` is an `HTMLElement` (it could be `SVGElement`, `Document`, or `Text` node); guard with `e.target instanceof Node`.
- **Prevent reverse-tabnabbing / open redirects in `onClick`**: Validate external URLs against an allowlist (`https:`) in `domain/` before navigating programmatically (`window.open` with `noopener,noreferrer`).

---

## 11. Real-World Case Study

**Scenario**: A SaaS app's `<Modal>` rendered via `createPortal(..., document.body)` closed unexpectedly whenever users clicked inside the modal's date picker.

**Root Cause & Fix**:
1. Clicking inside the portaled date picker bubbled up the **Fiber tree** to the parent `<Card onClick={closeModal}>`, AND a `document` click-outside listener checked `!modalRef.current.contains(e.target)`—which returned `true` because the date picker was portaled into a separate `document.body` container.
2. Adding `onClick={(e) => e.stopPropagation()}` on the modal's React boundary stopped Fiber bubbling, while passing an array of container refs (`[modalRef, portalRef]`) to `useClickOutside` fixed the DOM containment check.

---

## 12. Interview Q&A

<details>
<summary>1. Where does React attach event listeners, and why?</summary>

Since React 17, React attaches native listeners for delegable events once onto the **root container** (`#root` passed to `createRoot`). This avoids per-node `addEventListener` churn, reduces memory overhead in large trees, normalizes browser quirks via `SyntheticEvent`, and lets React tag events with scheduling priorities.
</details>

<details>
<summary>2. Why did React 17 move event delegation from `document` to `#root`?</summary>

Attaching to `document` caused conflicts when multiple React versions or non-React widgets lived on the same page: `e.stopPropagation()` in React 16 couldn't stop another `document` listener from firing. Moving delegation to `#root` isolates each React tree and lets `e.stopPropagation()` prevent events from reaching `document`.
</details>

<details>
<summary>3. Why do events inside a React Portal bubble to their React parent?</summary>

React's event system walks up `fiber.return` (the React Fiber tree), not `element.parentNode` (the DOM tree). Since a Portal's Fiber still has its React parent as `return`, `onClick` bubbles to the React parent even though the DOM node is mounted under `document.body`.
</details>

<details>
<summary>4. What is the difference between `e.target` and `e.currentTarget`?</summary>

`e.target` is the deepest DOM element where the event originated (e.g., an `<span>` or `<svg>` inside a `<button>`). `e.currentTarget` is the DOM element whose React fiber owns the currently executing event handler (the `<button>`).
</details>

<details>
<summary>5. What happened to `SyntheticEvent` pooling and `e.persist()`?</summary>

Event pooling was removed in React 17. `SyntheticEvent` objects are no longer recycled after a handler finishes, so reading `e.target` or `e.type` after an `await` works out of the box, and `e.persist()` is a no-op.
</details>

<details>
<summary>6. Why does `e.preventDefault()` fail inside `onWheel` or `onTouchMove`?</summary>

Modern browsers mark `wheel`, `touchstart`, and `touchmove` listeners on root/document containers as `passive: true` by default to keep scrolling smooth. Since React attaches listeners at `#root`, `e.preventDefault()` is ignored. Attach a native `{ passive: false }` listener directly to the element in `useEffect` if needed.
</details>

<details>
<summary>7. How does React's `onChange` differ from the native DOM `change` event?</summary>

Native DOM `change` on text inputs fires only when the element loses focus (blur). React's `onChange` is wired to native `input` (and normalized across browsers) so it fires on **every keystroke** or value change.
</details>

<details>
<summary>8. Do Error Boundaries catch errors thrown inside `onClick` handlers?</summary>

No. Error Boundaries only catch errors thrown during rendering, lifecycle methods, and effects. Errors in event handlers must be caught with `try/catch` inside the handler (or `model/` action) and stored in state.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Fix `e.target` Bug on a Button with an Icon</summary>

Fix this handler so clicking the nested `<span>` still reads `data-action="delete"`:
```tsx
<button type="button" data-action="delete" onClick={(e) => log((e.target as HTMLElement).dataset.action)}>
  <span>Trash</span>
</button>
```

**Solution:**
Use `e.currentTarget` instead of `e.target`:
```tsx
<button type="button" data-action="delete" onClick={(e) => log(e.currentTarget.dataset.action)}>
  <span>Trash</span>
</button>
```
</details>

<details>
<summary>Exercise 2 (Easy): Remove Legacy `e.persist()`</summary>

Modernize this React 16 handler for React 19:
```tsx
function handleChange(e: React.ChangeEvent<HTMLInputElement>) {
  e.persist();
  setTimeout(() => console.log(e.target.value), 100);
}
```

**Solution:**
```tsx
function handleChange(e: React.ChangeEvent<HTMLInputElement>) {
  const value = e.target.value; // Or read e.target directly; pooling is gone in React 17+
  setTimeout(() => console.log(value), 100);
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Predict Capture & Bubble Execution Order</summary>

What is logged when clicking `<button>`?
```tsx
<section onClickCapture={() => log('A')} onClick={() => log('B')}>
  <div onClickCapture={(e) => { log('C'); e.stopPropagation(); }} onClick={() => log('D')}>
    <button onClick={() => log('E')}>Tap</button>
  </div>
</section>
```

**Solution:**
Only `A` and `C` are logged. Calling `e.stopPropagation()` during the capture phase on `<div>` stops propagation before reaching `<button>` or any bubble handlers.
</details>

<details>
<summary>Exercise 4 (Medium): Multi-Container `useClickOutside` Hook</summary>

Extend `useClickOutside` in `shared/dom-hooks/` to accept `refs: readonly RefObject<HTMLElement | null>[]` so portaled popovers don't falsely trigger outside clicks.

**Solution:**
```ts
import { useEffect, type RefObject } from 'react';

export function useMultiClickOutside(
  refs: readonly RefObject<HTMLElement | null>[],
  onOutside: () => void,
  enabled: boolean,
) {
  useEffect(() => {
    if (!enabled) return;
    const onPointerDown = (e: PointerEvent) => {
      const target = e.target;
      if (!(target instanceof Node)) return;
      const isInsideAny = refs.some((r) => r.current?.contains(target));
      if (!isInsideAny) onOutside();
    };
    document.addEventListener('pointerdown', onPointerDown);
    return () => document.removeEventListener('pointerdown', onPointerDown);
  }, [refs, onOutside, enabled]);
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Non-Passive Wheel Hook in `shared/dom-hooks`</summary>

Write a reusable `useNonPassiveWheel(ref, onWheel)` hook and test with Vitest + `@testing-library/react` that `preventDefault()` succeeds without passive errors.

**Solution:**
```ts
// shared/dom-hooks/useNonPassiveWheel.ts
import { useEffect, type RefObject } from 'react';

export function useNonPassiveWheel(
  ref: RefObject<HTMLElement | null>,
  onWheel: (e: WheelEvent) => void,
) {
  useEffect(() => {
    const el = ref.current;
    if (!el) return;
    el.addEventListener('wheel', onWheel, { passive: false });
    return () => el.removeEventListener('wheel', onWheel);
  }, [ref, onWheel]);
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Verify Portal Event Bubbling in Vitest</summary>

Write a Vitest test rendering `PortalEventDemo` and asserting that clicking the portaled `<button>` triggers the parent `<div>`'s `onClick` handler.

**Solution:**
```tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { describe, expect, it, vi } from 'vitest';
import { PortalEventDemo } from './PortalEventDemo';

describe('PortalEventDemo', () => {
  it('bubbles React events through portal to React parent', async () => {
    const user = userEvent.setup();
    const onLog = vi.fn();
    render(<PortalEventDemo onLog={onLog} />);

    await user.click(screen.getByRole('button', { name: 'Click Portal' }));
    expect(onLog).toHaveBeenNthCalledWith(1, '1. Parent Capture');
    expect(onLog).toHaveBeenNthCalledWith(2, '2. Portaled Button Bubble');
    expect(onLog.mock.calls[2][0]).toContain('3. Parent Bubble');
  });
});
```
</details>

---

**Navigation:** [← Previous: 03 — Scheduler and Lanes](./03-scheduler-and-lanes.md) | [Module Index](./README.md) | [Next: 05 — React Compiler Transforms & HIR Internals →](./05-compiler-transforms-internals.md)
