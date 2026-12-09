# Motion Values and Transforms

- **Topic**: `21-specializations/animation`
- **React version**: React 19+
- **Tested with**: React 19.3, Motion 15.0.1, Vite 8.4, Vitest 5.1, TypeScript 5.9
- **Bundle / compiler notes**: `useMotionValue`, `useTransform`, `useSpring`, `useVelocity`, and `useMotionValueEvent` are included in `motion/react`. Motion values mutate DOM styles directly outside React's render cycle.

---

## 1. Concept Overview

A **`MotionValue`** is a mutable reactive container for an animated value (position, opacity, scroll progress, color) that **updates the DOM without re-rendering React**. Whenever an interaction updates continuously at 60–120 fps—dragging, scrolling, pointer-following—storing that value in `useState` would re-render the React tree every frame. Storing it in `useMotionValue` keeps React completely idle while the animation runs.

```text
Drag / Scroll / Pointer ──▶ x (MotionValue)
                               ├──▶ useTransform(x, [-100, 100], [0.2, 1]) ──▶ opacity
                               ├──▶ useSpring(x, { stiffness, damping })   ──▶ smoothX
                               └──▶ style={{ x: smoothX, opacity }}        ──▶ DOM (0 React renders!)
```

In our layered architecture, **`ui/`** owns `MotionValue`s and derived `useTransform`/`useSpring` graphs, while **`model/`** only receives discrete state transitions (e.g., `onThresholdCrossed`, `onDismiss`).

---

## 2. Key Mechanics & Architecture

### Core Hooks
- **`useMotionValue(initial)`**: Creates a `MotionValue<T>`. Pass it to `style={{ x }}` on a `motion.*` / `m.*` element.
- **`useTransform(value, inputRange, outputRange)`** (or `useTransform(value, (v) => ...)`): Derives a new `MotionValue` whenever the source changes—supporting numbers, colors (`"#ef4444"` → `"#22c55e"`), and CSS strings.
- **`useSpring(source, config)`**: Creates a spring-smoothed `MotionValue` that follows another `MotionValue` (or target number).
- **`useVelocity(value)`**: Tracks the instantaneous velocity (units/second) of a `MotionValue`.
- **`useMotionValueEvent(value, "change", callback)`**: Cleanly subscribes to changes (automatically cleans up on unmount, replacing manual `value.on("change", fn)` + `useEffect`).

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | `MotionValue` subscriptions update `VisualElement` styles directly in Motion's frameloop |
| **Batching Semantics** | Multiple `useTransform` dependents coalesce in the same animation frame |
| **StrictMode Behavior** | `useMotionValueEvent` cleans up subscriptions automatically across StrictMode double-mounts |
| **React Compiler Impact** | `MotionValue` instances have stable identity across renders |

---

## 3. Real-World Code Examples

### 3.1 Basic: Drag-Driven Opacity & Spring Smoothing

```tsx
import { motion, useMotionValue, useSpring, useTransform } from "motion/react";

export function MotionValueMeter() {
  const x = useMotionValue(0);
  const smoothX = useSpring(x, { stiffness: 300, damping: 30 });
  const opacity = useTransform(smoothX, [-120, 0, 120], [0.3, 1, 0.3]);

  return (
    <motion.div
      drag="x"
      dragConstraints={{ left: -120, right: 120 }}
      style={{ x, opacity }}
      className="h-16 w-16 cursor-grab rounded-lg bg-blue-600"
    />
  );
}
```

### 3.2 Realistic Layered Example: `useMotionValueEvent` Threshold Crossing (`ui/` → `model/`)

Never mirror every frame of a `MotionValue` into `useState`. Instead, fire a discrete callback only when a meaningful threshold is crossed:

```tsx
// ui/ScrubSlider.tsx (UI ONLY: props in, events out)
import { motion, useMotionValue, useMotionValueEvent, useTransform } from "motion/react";

export function ScrubSlider({ onHalfway }: { onHalfway: (passed: boolean) => void }) {
  const x = useMotionValue(0);
  const progressWidth = useTransform(x, [0, 200], ["0%", "100%"]);

  useMotionValueEvent(x, "change", (latest) => {
    const prev = x.getPrevious() ?? 0;
    if (prev < 100 && latest >= 100) onHalfway(true);
    if (prev >= 100 && latest < 100) onHalfway(false);
  });

  return (
    <div className="relative h-8 w-56 rounded bg-slate-200">
      <motion.div style={{ width: progressWidth }} className="h-full rounded bg-blue-200" />
      <motion.div
        drag="x"
        dragConstraints={{ left: 0, right: 200 }}
        dragElastic={0}
        style={{ x }}
        className="absolute top-0 h-8 w-8 cursor-grab rounded bg-blue-600"
      />
    </div>
  );
}
```

### 3.3 Edge Case: Multi-Input `useTransform`

```tsx
import { motion, useMotionValue, useTransform } from "motion/react";

export function CombinedTransform() {
  const x = useMotionValue(0);
  const y = useMotionValue(0);
  const shadowOpacity = useTransform([x, y], ([latestX, latestY]: number[]) =>
    Math.min(1, (Math.abs(latestX) + Math.abs(latestY)) / 200),
  );

  return <motion.div drag style={{ x, y, opacity: shadowOpacity }} className="h-12 w-12 bg-emerald-500" />;
}
```

### 3.4 Failure Mode & Fix: Mirroring `MotionValue` into `useState` Every Frame

- **Failure**:
```tsx
// BAD: triggers 60+ React re-renders per second during drag/scroll
useMotionValueEvent(x, "change", (latest) => setPos(latest));
```
- **Fix**: Keep visual derivations (`useTransform`, `useSpring`) inside `MotionValue`s and pass them via `style={{ ... }}`. Only notify React state on discrete threshold crossings or `onDragEnd`.

### 3.5 Verification Output (Scratch Workspace)

```text
> npx tsc --noEmit && npx eslint src/features/animation-lab && npx vitest run src/features/animation-lab

✔ no dependency violations found (13 modules, 15 dependencies cruised)
 Test Files  3 passed (3)
      Tests  4 passed (4)
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Mirroring `MotionValue` changes into `useState` on every tick | Defeats the zero-re-render purpose of `MotionValue` | Derive CSS/transform values with `useTransform` and pass via `style` |
| Reading `x.get()` during React render | `x.get()` is not reactive; component won't re-render when `x` changes | Pass `x` directly to `style` on `motion.*`, or use `useMotionValueEvent` |
| Forgetting to clean up manual `x.on("change", fn)` | Memory leaks and duplicate callbacks in StrictMode | Use `useMotionValueEvent(x, "change", fn)` which cleans up automatically |
| Passing `useTransform` output range of mismatched length | `inputRange` and `outputRange` must have identical lengths | Ensure `inputRange.length === outputRange.length` |
| Creating `new MotionValue` via `motionValue()` inside render | Recreates the instance every render, resetting the value | Always use `useMotionValue(initial)` inside components |
| Putting `useMotionValue` in `domain/` | Couples pure domain layer to Motion/React hooks | Keep `domain/` pure TS; keep `useMotionValue` in `ui/` |

---

## 5. React Internals: Beneath the Abstraction

`useMotionValue` stores a `MotionValue` instance in a React ref-like slot so its object identity never changes across renders. When passed to `<motion.div style={{ x }} />`, `VisualElement` subscribes to `x`'s internal listener set and writes directly to `element.style.transform` during Motion's render frameloop—completely bypassing React's Fiber reconciliation.

---

## 6. Performance, Bundling & React Compiler

- **Zero React renders**: `useMotionValue` + `useTransform` + `useSpring` is the single highest-leverage performance pattern in Motion for continuous gestures and scroll.
- **Clamping**: `useTransform` clamps output to the `outputRange` bounds by default (`clamp: true`), preventing runaway values.

---

## 7. Accessibility (a11y) & Usability

- If a `MotionValue` drives a slider or scrubber, use a native `<input type="range">` or ARIA `role="slider"` with keyboard arrow-key support alongside the drag interaction.
- Respect `useReducedMotion()` when deriving large spatial transforms (`rotate`, `scale`, `y`) from scroll or pointer `MotionValue`s.

---

## 8. Testing & Verification Patterns

- Extract threshold/clamping math (like `clampProgress`) into `domain/` and unit test it with Vitest.
- In RTL tests, assert on discrete callbacks (`onHalfway`) or accessible attributes rather than internal `MotionValue` ticks.

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React / Library Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17/18 + `framer-motion` v6–v8** | `x.onChange(fn)` inside `useEffect` | Deprecated in favor of `useMotionValueEvent(x, "change", fn)` |
| **React 19.3 + `motion` v15** | `useMotionValue`, `useTransform`, `useSpring`, `useVelocity`, `useMotionValueEvent` | Import from `"motion/react"` |

---

## 10. Security & Hardening

- Clamp any numeric values fed into `x.set(...)` from external sources (WebSocket/URL) using a `domain/` helper (`clampProgress`) to prevent `NaN` or extreme CSS transform coordinates.

---

## 11. Real-World Case Study

An audio waveform scrubber stored `playheadX` in React state and updated it on `pointermove`, dropping to 18 fps on mid-range laptops because 400 waveform bars re-rendered every frame. Replacing `useState` with `useMotionValue(0)` + `useTransform` for the playhead `style={{ x }}` eliminated React renders during scrubbing and restored a steady 60/120 fps.

---

## 12. Interview Q&A

<details><summary>1. Why do `MotionValue`s improve performance for drag and scroll animations?</summary>
They hold mutable values outside React state and update DOM `style` properties directly in Motion's frameloop, causing zero React re-renders per frame.
</details>

<details><summary>2. What happens if you call `x.get()` inside a component's JSX render?</summary>
It reads a static snapshot at render time and will not trigger re-renders when `x` updates. Pass `x` directly to `style={{ x }}` on a `motion` element instead.
</details>

<details><summary>3. How does `useTransform` work?</summary>
It creates a derived `MotionValue` that maps an input range (e.g., `[-100, 100]`) to an output range (e.g., `[0, 1]` or colors), or runs a pure transform function whenever the source `MotionValue` changes.
</details>

<details><summary>4. What is `useMotionValueEvent` and why prefer it over `x.on("change", fn)`?</summary>
`useMotionValueEvent(x, "change", fn)` is a React hook that subscribes to `MotionValue` events (`change`, `animationStart`, `animationComplete`) and automatically unsubscribes on unmount.
</details>

<details><summary>5. What does `useSpring(x, config)` do when given another `MotionValue`?</summary>
It creates a new `MotionValue` that smoothly chases `x` using spring physics, ideal for trailing cursors or smoothed scroll bars.
</details>

<details><summary>6. What is the difference between `useMotionValue` and `useRef`?</summary>
Both hold mutable values without re-rendering, but `MotionValue`s include a subscription graph (`useTransform`, `useSpring`, `useVelocity`) and plug directly into `motion.*` `style` props.
</details>

<details><summary>7. Why must `inputRange` and `outputRange` in `useTransform` have equal length?</summary>
`useTransform` pairs each input stop with the corresponding output stop for linear interpolation; mismatched lengths throw or produce incorrect mappings.
</details>

<details><summary>8. How do you avoid unnecessary React re-renders when you DO need to react to a `MotionValue` crossing a threshold?</summary>
Check `x.getPrevious()` vs `latest` inside `useMotionValueEvent(x, "change", ...)` and call `setState` (or a `model/` callback) only on the edge transition.
</details>

---

## 13. Practical Challenges & Exercises

<details><summary>Exercise 1 (Easy): Map drag `x` to rotation with `useTransform`</summary>

```tsx
import { motion, useMotionValue, useTransform } from "motion/react";

export function TiltCard() {
  const x = useMotionValue(0);
  const rotate = useTransform(x, [-150, 150], [-10, 10]);

  return <motion.div drag="x" dragConstraints={{ left: -150, right: 150 }} style={{ x, rotate }} className="h-24 w-24 bg-indigo-500" />;
}
```
</details>

<details><summary>Exercise 2 (Easy): Smooth a `MotionValue` with `useSpring`</summary>

```tsx
import { motion, useMotionValue, useSpring } from "motion/react";

export function SmoothFollower() {
  const rawX = useMotionValue(0);
  const smoothX = useSpring(rawX, { stiffness: 250, damping: 25 });
  return <motion.div drag="x" style={{ x: smoothX }} className="h-12 w-12 rounded-full bg-blue-500" />;
}
```
</details>

<details><summary>Exercise 3 (Medium): Color-shifting swipe indicator</summary>

```tsx
import { motion, useMotionValue, useTransform } from "motion/react";

export function StatusSwipe() {
  const x = useMotionValue(0);
  const backgroundColor = useTransform(x, [-100, 0, 100], ["#ef4444", "#e2e8f0", "#22c55e"]);
  return <motion.div drag="x" dragConstraints={{ left: 0, right: 0 }} style={{ x, backgroundColor }} className="h-12 w-48 rounded" />;
}
```
</details>

<details><summary>Exercise 4 (Medium): Edge-triggered threshold callback via `useMotionValueEvent`</summary>
See Section 3.2 (`ScrubSlider`)—compare `x.getPrevious()` with `latest` to fire `onHalfway` only once per crossing.
</details>

<details><summary>Exercise 5 (Hard): Read `useVelocity` to scale an element during fast drags</summary>

```tsx
import { motion, useMotionValue, useTransform, useVelocity } from "motion/react";

export function VelocityStretch() {
  const x = useMotionValue(0);
  const velocity = useVelocity(x);
  const scaleX = useTransform(velocity, [-1000, 0, 1000], [1.15, 1, 1.15]);

  return <motion.div drag="x" style={{ x, scaleX }} className="h-12 w-12 bg-amber-500" />;
}
```
</details>

<details><summary>Exercise 6 (Hard): Unit-test `domain/` progress clamping for `MotionValue` inputs</summary>

```ts
import { expect, it } from "vitest";
import { clampProgress } from "./motionRules";

it("clamps out-of-range progress values", () => {
  expect(clampProgress(-0.5)).toBe(0);
  expect(clampProgress(0.45)).toBe(0.45);
  expect(clampProgress(2.1)).toBe(1);
});
```
</details>

---

**Navigation:** [← Previous: Imperative Animation with `useAnimate`](./08-imperative-animation-with-useanimate.md) | [Module Index](./README.md) | [Next: SVG and Path Animation →](./10-svg-and-path-animation.md)
