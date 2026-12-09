# Gestures: Hover, Tap, and Drag

- **Topic**: `21-specializations/animation`
- **React version**: React 19+
- **Tested with**: React 19.3, Motion 15.0.1, Vite 8.4, Vitest 5.1, TypeScript 5.9
- **Bundle / compiler notes**: `whileHover`, `whileTap`, and `whileFocus` are included in `domAnimation`; `drag`, `dragControls`, and `Reorder` require `motion` or `domMax` inside `<LazyMotion>`.

---

## 1. Concept Overview

Direct manipulation—hovering, pressing, dragging, and swiping—turns animation into **tactile feedback**. Motion bundles pointer gesture recognition with spring physics so an element tracks a finger or cursor and settles with natural momentum on release.

In our layered architecture:
- **`domain/`** holds pure gesture decision rules (e.g., `shouldDismissSwipe({ offsetX, velocityX })`, `reorderItems(items, from, to)`).
- **`model/`** manages list state and persistence callbacks (`onDismiss`, `onReorder`).
- **`ui/`** declares `whileHover`, `whileTap`, `whileFocus`, `drag`, `useDragControls`, and `Reorder`, plus **keyboard/button alternatives** for accessibility.

```text
Pointer / Touch ──▶ ui/ <motion.div drag onDragEnd>
                       │ passes (offset, velocity)
                       ▼
                    domain/ shouldDismissSwipe() ──▶ true? ──▶ model/ dismiss()
```

---

## 2. Key Mechanics & Architecture

### Hover, Tap, and Focus
- **`whileHover`**: Applied only on true hover-capable pointers (mouse/pen); Motion ignores false touch hover.
- **`whileTap`**: Applied while pressed (pointer down or keyboard activation on buttons).
- **`whileFocus`**: Applied on `:focus-visible` / focus. Always use **in addition to** a visible focus ring, never instead of one.
- Keep hover/tap scales subtle (2–5%, 100–150 ms). Prefer `onClick` on `<button>` over `onTap` for real actions so keyboard/screen-reader activation works natively.

### Drag & Handles
- **`drag`**: `true`, `"x"`, or `"y"`.
- **`dragConstraints`**: Pixel bounds (`{ left: -100, right: 100 }`) or a `ref` to a container element.
- **`dragElastic`**: `0` (hard wall) to `1` (rubber-band past constraints).
- **`dragMomentum`** (default `true`) and **`dragSnapToOrigin`** (springs back to origin on release).
- **Drag handle**: Set `dragListener={false}` on the draggable element and call `controls.start(e)` from `useDragControls()` on a handle's `onPointerDown` (with `touch-action: none` on the handle).

### `touch-action` & Scroll Conflicts
On touch devices, full-card `drag` with `touch-action: none` traps vertical page scrolling. Use `drag="x"` (which sets `touch-action: pan-y`) or a dedicated drag handle with `className="touch-none"`.

### `Reorder` & When to Switch
`<Reorder.Group axis="y" values={items} onReorder={setItems}>` + `<Reorder.Item>` handles simple single-axis sortable lists. For multi-column Kanban boards, grids, or full keyboard DnD, use a dedicated DnD library like `dnd-kit` paired with Motion visuals.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Pointer listeners attach post-commit; drag coordinates write directly to internal `MotionValue`s without React re-renders |
| **Batching Semantics** | `onDragEnd` / `onReorder` fires once per gesture completion or threshold crossing |
| **StrictMode Behavior** | Safe; gesture listeners clean up on unmount |
| **React Compiler Impact** | `onDragEnd` callbacks are auto-memoized by React Compiler 1.0 |

---

## 3. Real-World Code Examples

### 3.1 Basic: Hover, Tap, and Focus Button

```tsx
import { motion } from "motion/react";

export function InteractiveButton({ label, onClick }: { label: string; onClick: () => void }) {
  return (
    <motion.button
      type="button"
      onClick={onClick}
      whileHover={{ scale: 1.03 }}
      whileTap={{ scale: 0.97 }}
      whileFocus={{ boxShadow: "0 0 0 3px rgba(59, 130, 246, 0.5)" }}
      transition={{ type: "spring", stiffness: 500, damping: 30 }}
      className="rounded bg-blue-600 px-4 py-2 text-white focus-visible:outline-2"
    >
      {label}
    </motion.button>
  );
}
```

### 3.2 Realistic Layered Example: Swipe-to-Dismiss (`domain/` rule + `ui/` gesture + button alternative)

```ts
// domain/motionRules.ts (pure TS, zero React)
export interface SwipeMetrics {
  offsetX: number;
  velocityX: number;
}

export const SWIPE_DISTANCE_PX = 120;
export const SWIPE_VELOCITY_PX_S = 500;

export function shouldDismissSwipe(metrics: SwipeMetrics): boolean {
  return (
    Math.abs(metrics.offsetX) > SWIPE_DISTANCE_PX ||
    Math.abs(metrics.velocityX) > SWIPE_VELOCITY_PX_S
  );
}
```

```tsx
// ui/SwipeCard.tsx (UI ONLY: props in, events out; decision callback passed from model/)
import { motion } from "motion/react";

export interface SwipeCardProps {
  id: string;
  title: string;
  onSwipeEnd: (id: string, offsetX: number, velocityX: number) => void;
  onDismiss: (id: string) => void;
}

export function SwipeCard({ id, title, onSwipeEnd, onDismiss }: SwipeCardProps) {
  return (
    <motion.div
      drag="x"
      dragConstraints={{ left: 0, right: 0 }}
      dragElastic={0.5}
      onDragEnd={(_, info) => onSwipeEnd(id, info.offset.x, info.velocity.x)}
      exit={{ opacity: 0, x: 260 }}
      className="flex items-center justify-between rounded border bg-white p-3"
    >
      <span>{title}</span>
      {/* WCAG 2.5.1 / 2.5.7 non-gesture alternative */}
      <button type="button" onClick={() => onDismiss(id)} aria-label={`Dismiss ${title}`}>
        Dismiss
      </button>
    </motion.div>
  );
}
```

### 3.3 Edge Case: Drag Handle with `useDragControls` + `Reorder`

```tsx
import { Reorder, useDragControls } from "motion/react";

export function SortableRow({ item }: { item: { id: string; label: string } }) {
  const controls = useDragControls();

  return (
    <Reorder.Item
      value={item}
      dragListener={false}
      dragControls={controls}
      whileDrag={{ scale: 1.02 }}
      className="flex items-center gap-3 rounded border bg-white p-3"
    >
      <button
        type="button"
        aria-label={`Reorder ${item.label}`}
        onPointerDown={(e) => controls.start(e)}
        className="cursor-grab touch-none px-1"
      >
        ⠿
      </button>
      <span>{item.label}</span>
    </Reorder.Item>
  );
}
```

### 3.4 Failure Mode & Fix: Missing `touch-none` on a Drag Handle

- **Failure**: On mobile touchscreens, dragging the handle scrolls the page instead of moving the item because the browser claims the touch gesture.
- **Fix**: Add `touch-action: none` (`touch-none` in Tailwind) to the handle element.

### 3.5 Verification Output (Scratch Workspace)

```text
> npx vitest run src/features/animation-lab/domain/__tests__/motionRules.test.ts

 ✓ src/features/animation-lab/domain/__tests__/motionRules.test.ts (1 test) 4ms
   ✓ motionRules (domain/) > evaluates swipe dismiss thresholds
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Gesture-only swipe or drag with no button/keyboard control | Excludes keyboard, switch, and motor-impaired users (WCAG 2.5.1 / 2.5.7) | Always provide a visible button or Up/Down keyboard controls |
| Putting `touch-action: none` on a large scrollable card | Traps vertical page scrolling on touchscreens | Use a small drag handle with `touch-none` and `dragListener={false}` |
| Checking only `offset` (not `velocity`) in swipe-to-dismiss | Fast flicks fail to dismiss | Combine `Math.abs(offset) > 120 \|\| Math.abs(velocity) > 500` in `domain/` |
| Writing `onDrag` deltas into React `useState` | Re-renders component 60+ times per second during drag | Write continuous drag values to `useMotionValue` + `useTransform` |
| Using `whileHover` to reveal essential info | Touch devices have no hover state | Keep essential actions visible or accessible via tap/click |
| Using `onTap` instead of `onClick` on action buttons | Misses standard button semantics in some assistive tech | Use `onClick` on `<button>` for actions; reserve `whileTap` for visual press |

---

## 5. React Internals: Beneath the Abstraction

Motion's gesture recognizers attach pointer event listeners directly to the `VisualElement`'s DOM node. During a drag, Motion updates the element's internal `x` and `y` `MotionValue`s on every `pointermove` / animation frame—bypassing React's reconciler completely. React only re-renders if your `onDragEnd` or `onReorder` callback updates state in `model/`.

---

## 6. Performance, Bundling & React Compiler

- **LazyMotion**: `drag` and `Reorder` require `domMax`. If you only need `whileHover`/`whileTap`, `domAnimation` keeps the bundle smaller.
- **Pan without moving**: Use `onPan` + `useMotionValue` for scrubbers or pull-to-refresh instead of `useState`.

---

## 7. Accessibility (a11y) & Usability

- **WCAG 2.5.1 (Pointer Gestures) & 2.5.7 (Dragging Movements)**: Every drag or swipe interaction **must** have a single-pointer (click/tap) or keyboard alternative.
- **Live announcements**: Pair `Reorder` or keyboard move buttons with an `aria-live="polite"` region announcing the new position (e.g., `"Moved item to position 2 of 4"`).

---

## 8. Testing & Verification Patterns

- **jsdom** lacks pointer geometry, so test **pure decision logic** (`shouldDismissSwipe`, `reorderItems`) in `domain/` unit tests, test **non-gesture button alternatives** in RTL, and test **real pointer drags** in Playwright (`mouse.move` with `{ steps: 10 }`).

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React / Library Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17/18 + `framer-motion` v10** | `drag`, `useDragControls`, `Reorder` | Import from `"motion/react"` |
| **React 19.3 + `motion` v15** | Same declarative gesture APIs; `domMax` required for `LazyMotion` drag | Keep `domain/` swipe math separate from `ui/` drag props |

---

## 10. Security & Hardening

- Validate reordered item IDs against the canonical list in `domain/` before persisting to `api/` so tampered client order arrays cannot inject unknown IDs.

---

## 11. Real-World Case Study

A mobile inbox app used `drag="x"` on full email rows with `onDragEnd` checking only `offset.x > 150`. Users complained that quick flicks bounced back and vertical scrolling felt sticky. Moving the threshold rule (`offset > 120 || velocity > 500`) into `domain/motionRules.ts`, switching to `touch-pan-y`, and adding a visible "Archive" button resolved both UX and WCAG 2.5.7 compliance issues.

---

## 12. Interview Q&A

<details><summary>1. Why does Motion ignore `whileHover` on touch devices?</summary>
Touchscreens emit simulated mouse events that would leave hover states stuck after a tap. Motion filters pointer types so `whileHover` applies only to mouse/pen pointers.
</details>

<details><summary>2. How do you restrict dragging to a specific handle?</summary>
Set `dragListener={false}` on the draggable `motion` element, create `const controls = useDragControls()`, and call `controls.start(e)` in the handle's `onPointerDown` (with `touch-action: none`).
</details>

<details><summary>3. Why should swipe-to-dismiss check both `offset` and `velocity`?</summary>
A fast flick travels a short distance at high speed, while a slow drag travels a long distance at low speed. Checking both makes the gesture feel natural.
</details>

<details><summary>4. How do you prevent `drag` from breaking vertical scrolling on touchscreens?</summary>
Use `drag="x"` (which applies `touch-action: pan-y`) or restrict dragging to a small handle with `touch-none`.
</details>

<details><summary>5. What accessibility requirement applies to every drag or swipe UI?</summary>
WCAG 2.5.1 and 2.5.7 require a single-pointer (button/menu) or keyboard alternative for every drag or path-based gesture.
</details>

<details><summary>6. When should you replace `Reorder` with a library like `dnd-kit`?</summary>
When you need multi-container Kanban boards, 2D grids, virtualized lists, or built-in keyboard/screen-reader drag announcements.
</details>

<details><summary>7. Why can't Vitest + jsdom test real `drag` physics?</summary>
jsdom does not perform layout or pointer geometry calculations. Test decision logic in `domain/` unit tests, button alternatives in RTL, and real drags in Playwright.
</details>

<details><summary>8. What is the difference between `onPan` and `drag`?</summary>
`drag` moves the element automatically; `onPan` reports pointer delta/offset/velocity without moving the element, useful for custom scrubbers or pull-to-refresh.
</details>

---

## 13. Practical Challenges & Exercises

<details><summary>Exercise 1 (Easy): Add subtle hover/tap feedback to a button</summary>
See Section 3.1 (`InteractiveButton`)—use `whileHover={{ scale: 1.03 }}`, `whileTap={{ scale: 0.97 }}`, and a visible `focus-visible` ring.
</details>

<details><summary>Exercise 2 (Easy): Constrain a draggable box inside a parent `ref`</summary>

```tsx
import { useRef } from "react";
import { motion } from "motion/react";

export function BoundedBox() {
  const boxRef = useRef<HTMLDivElement>(null);
  return (
    <div ref={boxRef} className="relative h-48 w-full border">
      <motion.div drag dragConstraints={boxRef} dragElastic={0.1} className="h-12 w-12 bg-blue-500" />
    </div>
  );
}
```
</details>

<details><summary>Exercise 3 (Medium): Build a `domain/` swipe evaluator and unit test it</summary>
See Section 3.2 (`shouldDismissSwipe`) and Section 3.5 (`motionRules.test.ts`).
</details>

<details><summary>Exercise 4 (Medium): Add `useDragControls` to a draggable sheet</summary>

```tsx
import { motion, useDragControls } from "motion/react";

export function BottomSheet({ children }: { children: React.ReactNode }) {
  const controls = useDragControls();
  return (
    <motion.div drag="y" dragListener={false} dragControls={controls} dragConstraints={{ top: 0, bottom: 200 }}>
      <div onPointerDown={(e) => controls.start(e)} className="cursor-grab touch-none py-2 text-center">
        ───
      </div>
      {children}
    </motion.div>
  );
}
```
</details>

<details><summary>Exercise 5 (Hard): Accessible `Reorder.Group` with keyboard Move Up/Down buttons</summary>

```tsx
import { Reorder } from "motion/react";

export function AccessibleReorderList({
  items,
  onReorder,
  onMove,
}: {
  items: string[];
  onReorder: (next: string[]) => void;
  onMove: (index: number, delta: -1 | 1) => void;
}) {
  return (
    <Reorder.Group axis="y" values={items} onReorder={onReorder} className="space-y-2">
      {items.map((item, i) => (
        <Reorder.Item key={item} value={item} className="flex items-center justify-between rounded border p-2">
          <span>{item}</span>
          <div className="flex gap-1">
            <button type="button" disabled={i === 0} onClick={() => onMove(i, -1)} aria-label={`Move ${item} up`}>↑</button>
            <button type="button" disabled={i === items.length - 1} onClick={() => onMove(i, 1)} aria-label={`Move ${item} down`}>↓</button>
          </div>
        </Reorder.Item>
      ))}
    </Reorder.Group>
  );
}
```
</details>

<details><summary>Exercise 6 (Hard): Combine `drag="x"` with `useTransform` for tint feedback</summary>

```tsx
import { motion, useMotionValue, useTransform } from "motion/react";

export function TintedSwipe() {
  const x = useMotionValue(0);
  const backgroundColor = useTransform(x, [-120, 0, 120], ["#fee2e2", "#ffffff", "#dcfce7"]);
  return <motion.div drag="x" dragConstraints={{ left: 0, right: 0 }} style={{ x, backgroundColor }} className="p-4" />;
}
```
</details>

---

**Navigation:** [← Previous: AnimatePresence and Exit Animations](./05-animatepresence-and-exit-animations.md) | [Module Index](./README.md) | [Next: Scroll-Linked Animation and `useInView` →](./07-scroll-linked-animation-and-useinview.md)
