# Springs, Tweens, and Physics

- **Topic**: `21-specializations/animation`
- **React version**: React 19+
- **Tested with**: React 19.3, Motion 15.0.1, Vite 8.4, Vitest 5.1, TypeScript 5.9
- **Bundle / compiler notes**: Both `domAnimation` and `domMax` include spring and tween solvers. React Compiler 1.0 memoizes static `transition` objects automatically; hoisting shared transition tokens to constants avoids object allocation altogether.

---

## 1. Concept Overview

The `transition` prop controls **how** Motion moves from the current value to the target `animate` value. Motion offers two primary timing models:

1. **Springs (`type: "spring"`)**: Physics-driven curves governed by stiffness, damping, and mass (or designer-friendly `bounce` + `duration`). Springs have **no fixed end time** until velocity settles, and they **preserve velocity** when interrupted or released from a drag.
2. **Tweens (`type: "tween"` or `duration` + `ease`)**: Time-based curves (`easeOut`, `easeInOut`, `cubic-bezier`, `linear`) that finish in an exact duration.

```text
Tween (time-based)                Spring (physics-based)
value                             value
 1.0 ┤         ╭───────            1.0 ┤      ╭──╮╭──
     │       ╭─╯                       │     ╭╯  ╰╯
 0.0 ┼───────┴─────────▶ t         0.0 ┼────╯──────────▶ t
     0ms     250ms                     preserves velocity on interrupt
```

In our layered architecture, **`ui/`** owns `transition` curves and physics tokens (often imported from `shared/ui/motionTokens.ts`), while **`model/`** only supplies state (`isOpen`, `step`, `isSaving`).

---

## 2. Key Mechanics & Architecture

### Spring Parameters: Physics vs Designer
- **Physics mode**: `stiffness` (higher = snappier), `damping` (higher = less bounce), `mass` (higher = heavier inertia).
- **Duration/Bounce mode**: `type: "spring", duration: 0.45, bounce: 0.2` (easier to tune visually; `bounce: 0` is critically damped).
- **Routine UI rule**: Prefer **stiff, well-damped springs** (`stiffness: 400, damping: 30` or `bounce: 0.1`) so controls feel responsive without distracting oscillation.

### Tween Parameters & Per-Property Transitions
- `duration` (seconds, e.g., `0.2` for 200 ms), `ease` (`"easeOut"`, `"easeIn"`, `"easeInOut"`, `"linear"`, or `[0.16, 1, 0.3, 1]`), `delay`, `repeat` (`Infinity`), `repeatType` (`"loop" | "reverse" | "mirror"`).
- **Per-property overrides**: `transition={{ opacity: { duration: 0.15 }, x: { type: "spring", stiffness: 420, damping: 32 } }}`.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Evaluated when `animate` or `while*` targets change; solver runs in Motion's rAF frameloop |
| **Batching Semantics** | Interruption mid-spring passes current velocity into the new spring calculation |
| **StrictMode Behavior** | Declarative `transition` configs are pure and idempotent across dev double-renders |
| **React Compiler Impact** | Static `transition` objects are hoisted/memoized automatically by React Compiler 1.0 |

---

## 3. Real-World Code Examples

### 3.1 Basic: Spring vs Tween vs Per-Property

```tsx
import { motion } from "motion/react";

export function TransitionShowcase({ active }: { active: boolean }) {
  return (
    <div className="space-y-4">
      {/* Snappy UI spring */}
      <motion.div
        animate={{ x: active ? 120 : 0 }}
        transition={{ type: "spring", stiffness: 450, damping: 32 }}
      />

      {/* Predictable tween */}
      <motion.div
        animate={{ opacity: active ? 1 : 0.4 }}
        transition={{ duration: 0.2, ease: [0.16, 1, 0.3, 1] }}
      />

      {/* Per-property transition */}
      <motion.div
        animate={{ x: active ? 80 : 0, opacity: active ? 1 : 0 }}
        transition={{
          x: { type: "spring", bounce: 0.2, duration: 0.4 },
          opacity: { duration: 0.15, ease: "easeOut" },
        }}
      />
    </div>
  );
}
```

### 3.2 Realistic Layered Example: Design-System Motion Tokens in `ui/`

```ts
// shared/ui/motionTokens.ts (UI-layer design tokens, zero business logic)
import type { Transition } from "motion/react";

export const SPRING_SNAPPY: Transition = {
  type: "spring",
  stiffness: 460,
  damping: 34,
};

export const TWEEN_FAST_OUT: Transition = {
  duration: 0.18,
  ease: [0.16, 1, 0.3, 1],
};
```

```tsx
// ui/PopoverSurface.tsx (props in, events out)
import { motion } from "motion/react";
import { SPRING_SNAPPY, TWEEN_FAST_OUT } from "../../../shared/ui/motionTokens";

export function PopoverSurface({ open, children }: { open: boolean; children: React.ReactNode }) {
  return (
    <motion.div
      initial={false}
      animate={{ opacity: open ? 1 : 0, scale: open ? 1 : 0.96 }}
      transition={{
        scale: SPRING_SNAPPY,
        opacity: TWEEN_FAST_OUT,
      }}
      inert={!open}
      className="rounded-lg border bg-white p-3 shadow-md"
    >
      {children}
    </motion.div>
  );
}
```

### 3.3 Edge Case: `repeat: Infinity` Pulse with Reduced-Motion Fallback

```tsx
import { motion, useReducedMotion } from "motion/react";

export function SyncIndicator({ syncing }: { syncing: boolean }) {
  const reduce = useReducedMotion();

  return (
    <motion.span
      animate={syncing && !reduce ? { opacity: [0.4, 1, 0.4] } : { opacity: 1 }}
      transition={syncing && !reduce ? { repeat: Infinity, duration: 1.4, ease: "easeInOut" } : { duration: 0.15 }}
      aria-label={syncing ? "Syncing" : "Synced"}
    >
      ●
    </motion.span>
  );
}
```

### 3.4 Failure Mode & Fix: Mixing `duration` with `stiffness`/`damping`

- **Failure**: Passing `{ type: "spring", duration: 0.3, stiffness: 500, damping: 20 }`—Motion ignores `stiffness`/`damping` when `duration` or `bounce` is specified, leading to unexpected motion.
- **Fix**: Choose **either** physics (`stiffness`, `damping`, `mass`) **or** duration-based (`duration`, `bounce`), never both on the same spring.

### 3.5 Verification Output (Scratch Workspace)

```text
> npx tsc --noEmit && npx eslint src/features/animation-lab && npx vitest run src/features/animation-lab

 Test Files  3 passed (3)
      Tests  4 passed (4)
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Low-damping bouncy springs (`damping: 8`) on every button | Feels cartoonish and slows down repeated clicks | Use stiff, well-damped springs (`stiffness: 400–500, damping: 30–36`) |
| Mixing `duration` and `stiffness`/`damping` in one spring | Duration/bounce mode overrides physics parameters | Use one spring parametrization style consistently |
| Passing `delay` on a shared `transition` for interactive hover | Delays immediate user feedback | Keep interactive `whileHover`/`whileTap` delays at `0` |
| Infinite looping animations with no pause/reduced-motion guard | Violates WCAG 2.2.2 (>5s auto motion) and distracts users | Guard with `useReducedMotion()` and bound or pause loops |
| Hardcoding different easing curves in every file | Inconsistent product feel | Centralize tokens in `shared/ui/motionTokens.ts` |
| Computing spring physics configs inside `domain/` | Pollutes pure business logic with UI animation details | Keep `transition` objects in `ui/` / `shared/ui/` |

---

## 5. React Internals: Beneath the Abstraction

Motion's spring solver integrates velocity and displacement using RK4 / semi-implicit Euler steps on each animation frame until both displacement and velocity fall below rest thresholds (`restDelta`, `restSpeed`). When a React re-render supplies a new `animate` target mid-flight, `VisualElement` preserves the current velocity on the underlying `MotionValue` so the spring redirects smoothly without losing momentum.

---

## 6. Performance, Bundling & React Compiler

- **WAAPI acceleration**: Simple tweens on `opacity` and `transform` can be offloaded by Motion to the browser's Web Animations API when no spring physics or interruption callbacks are active.
- **Hoisted tokens**: Exporting `SPRING_SNAPPY` as a module constant ensures zero per-render object creation even when React Compiler is disabled.

---

## 7. Accessibility (a11y) & Usability

- **Durations**: Micro-interactions 100–200 ms, small menus 150–250 ms, modals/drawers 250–400 ms.
- **WCAG 2.2.2**: Any `repeat: Infinity` animation visible for more than 5 seconds (except essential loading indicators) must offer a pause/stop control and respect `prefers-reduced-motion`.

---

## 8. Testing & Verification Patterns

- Assert on final DOM state and attributes after `MotionGlobalConfig.skipAnimations = true` rather than asserting on spring duration or intermediate frames.
- Test reduced-motion branches (`useReducedMotion()`) by mocking `window.matchMedia('(prefers-reduced-motion: reduce)')`.

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React / Library Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17/18 + `framer-motion` v10** | `spring` / `tween` APIs stable; `ease: "easeOut"` | Type `transition` with `Transition` from `"motion/react"` |
| **React 19.3 + `motion` v15** | Improved WAAPI & `linear()` easing support; `Transition` type in `"motion/react"` | Import `type { Transition } from "motion/react"` |

---

## 10. Security & Hardening

- Clamp any numeric `duration` or `delay` derived from external config in `domain/` (e.g., `clamp(duration, 0, 1)`) so malformed config cannot freeze UI interactions with a 60-second transition.

---

## 11. Real-World Case Study

A checkout drawer felt sluggish because its `transition` used `duration: 0.65` with `ease: "easeInOut"`. Switching to a snappy spring (`stiffness: 480, damping: 36`) for the drawer slide and a 150 ms `easeOut` tween for the backdrop opacity cut perceived latency in half while keeping interruptions smooth when users rapidly toggled the cart.

---

## 12. Interview Q&A

<details><summary>1. When should you choose a spring over a tween?</summary>
Use a spring for interactive, interruptible motion (drawers, cards, drag release) where velocity preservation feels natural. Use a tween when you need exact, predictable timing (opacity fades, sequenced timelines, progress).
</details>

<details><summary>2. What do `stiffness` and `damping` control in a spring?</summary>
`stiffness` controls how fast the spring pulls toward the target; `damping` controls friction/oscillation. Higher damping reduces bounce.
</details>

<details><summary>3. What happens if you pass both `duration` and `stiffness` to a spring?</summary>
Motion switches to duration/bounce mode and ignores `stiffness` and `damping`. Pick one mode per spring.
</details>

<details><summary>4. How do you configure different transitions for `opacity` and `x`?</summary>
Pass per-property keys inside `transition`: `transition={{ opacity: { duration: 0.15 }, x: { type: "spring", stiffness: 400, damping: 30 } }}`.
</details>

<details><summary>5. Why does `ease: "easeOut"` work well for entrances?</summary>
`easeOut` starts fast and decelerates gently, giving immediate visual response to a user action while settling smoothly.
</details>

<details><summary>6. How do springs handle mid-animation state reversals?</summary>
They preserve the current velocity and redirect toward the new target, avoiding the sudden stop-and-reverse of fixed-curve tweens.
</details>

<details><summary>7. What is `restDelta` / `restSpeed`?</summary>
Thresholds that tell Motion's physics solver when a spring is close enough to its target and slow enough to snap to rest and stop ticking frames.
</details>

<details><summary>8. How should looping `repeat: Infinity` animations handle reduced motion?</summary>
Check `useReducedMotion()` (or `MotionConfig reducedMotion="user"`) and disable or replace continuous looping motion with a static state.
</details>

---

## 13. Practical Challenges & Exercises

<details><summary>Exercise 1 (Easy): Create a snappy spring button press</summary>

```tsx
import { motion } from "motion/react";

export function SnappyButton({ label, onClick }: { label: string; onClick: () => void }) {
  return (
    <motion.button
      type="button"
      onClick={onClick}
      whileTap={{ scale: 0.96 }}
      transition={{ type: "spring", stiffness: 500, damping: 30 }}
    >
      {label}
    </motion.button>
  );
}
```
</details>

<details><summary>Exercise 2 (Easy): Configure per-property `opacity` tween and `y` spring</summary>

```tsx
import { motion } from "motion/react";

export function ToastItem({ visible, text }: { visible: boolean; text: string }) {
  return (
    <motion.div
      animate={{ opacity: visible ? 1 : 0, y: visible ? 0 : 16 }}
      transition={{
        opacity: { duration: 0.15, ease: "easeOut" },
        y: { type: "spring", bounce: 0.15, duration: 0.35 },
      }}
    >
      {text}
    </motion.div>
  );
}
```
</details>

<details><summary>Exercise 3 (Medium): Centralize `Transition` tokens in `shared/ui/`</summary>

```ts
import type { Transition } from "motion/react";

export const MODAL_SPRING: Transition = { type: "spring", stiffness: 420, damping: 34 };
export const BACKDROP_TWEEN: Transition = { duration: 0.18, ease: "easeOut" };
```
</details>

<details><summary>Exercise 4 (Medium): Build a reduced-motion-safe infinite pulse</summary>

```tsx
import { motion, useReducedMotion } from "motion/react";

export function LiveDot({ active }: { active: boolean }) {
  const reduce = useReducedMotion();
  return (
    <motion.span
      animate={active && !reduce ? { scale: [1, 1.25, 1] } : { scale: 1 }}
      transition={active && !reduce ? { repeat: Infinity, duration: 1.5 } : { duration: 0.1 }}
    >
      ●
    </motion.span>
  );
}
```
</details>

<details><summary>Exercise 5 (Hard): Clamp untrusted duration config in `domain/`</summary>

```ts
// domain/motionConfig.ts
export function sanitizeDurationMs(ms: number): number {
  if (!Number.isFinite(ms)) return 200;
  return Math.min(400, Math.max(80, ms));
}
```
</details>

<details><summary>Exercise 6 (Hard): Interruptible drawer with `model/` state</summary>

```tsx
import { motion } from "motion/react";

export function InterruptibleDrawer({ open, onClose }: { open: boolean; onClose: () => void }) {
  return (
    <motion.aside
      initial={false}
      animate={{ x: open ? 0 : "100%" }}
      transition={{ type: "spring", stiffness: 440, damping: 36 }}
      inert={!open}
    >
      <button type="button" onClick={onClose}>Close</button>
    </motion.aside>
  );
}
```
</details>

---

**Navigation:** [← Previous: Motion Components Basics](./01-motion-components-basics.md) | [Module Index](./README.md) | [Next: Variants and Orchestration →](./03-variants-and-orchestration.md)
