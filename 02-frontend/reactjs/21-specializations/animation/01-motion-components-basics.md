# Motion Components Basics

- **Topic**: `21-specializations/animation`
- **React version**: React 19+
- **Tested with**: React 19.3, Motion 15.0.1, Vite 8.4, Vitest 5.1, TypeScript 5.9
- **Bundle / compiler notes**: Every HTML/SVG tag has a `motion.*` (or `m.*` with `LazyMotion`) counterpart. React Compiler 1.0 auto-memoizes inline `initial`, `animate`, and `transition` objects when their dependencies are pure.

---

## 1. Concept Overview

A `motion.*` component (`motion.div`, `motion.button`, `motion.svg`, etc.) is a standard React element enhanced with declarative animation props: **`initial`**, **`animate`**, **`exit`**, and **`transition`**.

You describe **what state the element should be in**, not how to step through frames. When `animate` changes, Motion interrupts any in-flight animation and smoothly retargets from the element's **current visual position** to the new target.

```text
Mount:   initial ──(transition)──▶ animate
Update:  current visual value ──(transition)──▶ new animate
Unmount: current visual value ──(transition, inside AnimatePresence)──▶ exit
```

In our layered architecture, **`model/`** computes the boolean or state enum (`isExpanded`, `isVisible`, `status`), and **`ui/`** maps that state onto `initial`, `animate`, and `transition` props.

---

## 2. Key Mechanics & Architecture

### Core Props
- **`initial`**: Starting values on mount. Pass `initial={false}` to skip the mount animation and start immediately at the `animate` values (crucial for SSR or already-visible panels).
- **`animate`**: Target values. Supports CSS properties, transform shorthands (`x`, `y`, `z`, `scale`, `scaleX`, `scaleY`, `rotate`, `skewX`), SVG attributes, and `"auto"` for `height`/`width`.
- **`exit`**: Target values when unmounting inside `<AnimatePresence>` (covered in depth in [05](./05-animatepresence-and-exit-animations.md)).
- **`transition`**: Timing configuration (tween duration/ease, spring physics, delay, repeat).

### Transform Shorthands
Shorthands like `x`, `y`, `scale`, and `rotate` compile into a single CSS `transform` string (`translate3d(...) scale(...) rotate(...)`), keeping animations on the browser's **compositor thread**.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | `initial` renders inline styles on first paint / SSR; `animate` updates run post-commit via `VisualElement` |
| **Batching Semantics** | Multiple `setState` calls in React 19 batch into one commit; Motion retargets once |
| **StrictMode Behavior** | Double-render in dev does not replay mount animations unexpectedly once mounted |
| **React Compiler Impact** | Auto-memoizes `animate={{ x: isOpen ? 0 : -240 }}` without manual `useMemo` |

---

## 3. Real-World Code Examples

### 3.1 Basic: Mount Entrance & State-Driven Toggle

```tsx
import { motion } from "motion/react";

export function SlideDrawer({ isOpen, children }: { isOpen: boolean; children: React.ReactNode }) {
  return (
    <motion.aside
      initial={false}
      animate={{ x: isOpen ? 0 : -280, opacity: isOpen ? 1 : 0 }}
      transition={{ duration: 0.25, ease: "easeOut" }}
      aria-hidden={!isOpen}
      inert={!isOpen}
      className="fixed inset-y-0 left-0 w-70 bg-white shadow-lg"
    >
      {children}
    </motion.aside>
  );
}
```

### 3.2 Realistic Layered Example (`model/` derives state, `ui/` animates)

```ts
// model/useAccordionViewModel.ts
import { useCallback, useState } from "react";

export function useAccordionViewModel(defaultOpen = false) {
  const [isExpanded, setIsExpanded] = useState(defaultOpen);
  const toggle = useCallback(() => setIsExpanded((prev) => !prev), []);
  return { state: { isExpanded }, actions: { toggle } };
}
```

```tsx
// ui/AccordionSection.tsx (UI ONLY: props in, events out)
import { motion } from "motion/react";

export interface AccordionSectionProps {
  title: string;
  isExpanded: boolean;
  onToggle: () => void;
  children: React.ReactNode;
}

export function AccordionSection({ title, isExpanded, onToggle, children }: AccordionSectionProps) {
  return (
    <section className="rounded border">
      <button
        type="button"
        aria-expanded={isExpanded}
        onClick={onToggle}
        className="flex w-full items-center justify-between p-3 font-medium"
      >
        <span>{title}</span>
        <motion.span
          animate={{ rotate: isExpanded ? 180 : 0 }}
          transition={{ duration: 0.2 }}
          aria-hidden="true"
        >
          ▾
        </motion.span>
      </button>
      <motion.div
        initial={false}
        animate={{ height: isExpanded ? "auto" : 0, opacity: isExpanded ? 1 : 0 }}
        transition={{ duration: 0.22, ease: "easeOut" }}
        style={{ overflow: "hidden" }}
        inert={!isExpanded}
      >
        <div className="p-3 pt-0">{children}</div>
      </motion.div>
    </section>
  );
}
```

### 3.3 Edge Case: React 19 `ref` Prop on Custom `motion.create()` Components

In React 19, `forwardRef` is no longer needed—`ref` is a regular prop. Wrap custom components with `motion.create(Component)`:

```tsx
import { motion } from "motion/react";
import type { ComponentProps } from "react";

function CardBase({ ref, className, children, ...rest }: ComponentProps<"div">) {
  return (
    <div ref={ref} className={className} {...rest}>
      {children}
    </div>
  );
}

const MotionCard = motion.create(CardBase);

export function AnimatedCard({ label }: { label: string }) {
  return (
    <MotionCard initial={{ opacity: 0, y: 8 }} animate={{ opacity: 1, y: 0 }}>
      {label}
    </MotionCard>
  );
}
```

### 3.4 Failure Mode & Fix: Missing `overflow: "hidden"` on `height: "auto"`

- **Failure**: Animating `height: isExpanded ? "auto" : 0` without `overflow: "hidden"` leaves child text spilling outside the collapsed box.
- **Fix**: Always pair `height: "auto"` animations with `style={{ overflow: "hidden" }}` and `inert={!isExpanded}` so collapsed content is neither visible nor focusable.

### 3.5 Verification Output (Scratch Workspace)

```text
> npx tsc --noEmit && npx eslint src/features/animation-lab && npx vitest run src/features/animation-lab

 ✓ src/features/animation-lab/ui/__tests__/animationLab.test.tsx (2 tests) 640ms
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Animating `top`/`left` instead of `x`/`y` | Triggers browser layout reflow on every frame | Use `x` and `y` shorthands (compiled to `transform`) |
| Wrapping static elements in `motion.div` | Adds unnecessary `VisualElement` overhead | Use plain `<div>` for non-animated elements |
| Omitting `initial={false}` on SSR drawers | Causes flash or unwanted mount animation on hydration | Pass `initial={false}` when initial state should render immediately |
| Calling `motion.create()` inside a render function | Creates a new component type on every render, remounting the DOM node | Define `const MotionCard = motion.create(CardBase)` at module scope |
| Using `forwardRef` in new React 19 code | Deprecated pattern in React 19 | Accept `ref` directly as a prop on `CardBase` |
| Storing `animate` target objects in `domain/` | Couples framework-free domain rules to CSS/Motion property names | Keep `domain/` pure (`status: "open" \| "closed"`); map to `animate` in `ui/` |

---

## 5. React Internals: Beneath the Abstraction

During render, `motion.div` returns a React element whose ref callback registers the DOM node with a `HTMLVisualElement`. On mount, `initial` styles are written synchronously so there is no unstyled flash. On subsequent renders, `VisualElement.setProps` diffs `animate` against the previous target and starts a Motion animation only for changed keys—leaving unchanged properties untouched.

---

## 6. Performance, Bundling & React Compiler

- **Compositor-first**: Stick to `x`, `y`, `scale`, `rotate`, and `opacity`. Use `height: "auto"` sparingly on small accordions, never on 100+ list rows simultaneously.
- **React Compiler 1.0**: Inline `animate={{ opacity: isOpen ? 1 : 0 }}` objects are safe; the compiler memoizes them when inputs haven't changed.

---

## 7. Accessibility (a11y) & Usability

- Collapsed or off-screen `motion.div` elements that remain mounted MUST set `inert={!isOpen}` (or `aria-hidden={!isOpen}` + `visibility: hidden`) so keyboard users cannot tab into invisible controls.
- Keep `MotionConfig reducedMotion="user"` at the app root so spatial `x`/`y` entrances gracefully fall back to `opacity` fades.

---

## 8. Testing & Verification Patterns

- Render `ui/` components directly with props (`isExpanded={true}` / `isExpanded={false}`), asserting `aria-expanded` and `inert` attributes rather than intermediate pixel values.
- Use `MotionGlobalConfig.skipAnimations = true` in Vitest setup.

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React / Library Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17/18 + `framer-motion` v10** | Used `motion(Component)` with `forwardRef` | Rename `motion(Component)` to `motion.create(Component)` |
| **React 19.3 + `motion` v15** | `motion.create(Component)` works with regular `ref` prop; no `forwardRef` needed | Remove `forwardRef` wrappers and pass `ref` directly |

---

## 10. Security & Hardening

- Never pass unsanitized user strings into `style` or `animate` properties like `backgroundImage: url(...)`.
- Keep `motion.create()` outside render so React doesn't destroy and recreate DOM nodes (which can also reset focus or form state).

---

## 11. Real-World Case Study

A settings page had an accordion where `motion(Panel)` was called inside the parent component's body. Every keystroke in a nearby input re-created the component type, wiping focus and replaying the mount animation. Moving `const MotionPanel = motion.create(Panel)` to module scope and keeping `isExpanded` in `model/useSettingsViewModel.ts` fixed the focus loss immediately.

---

## 12. Interview Q&A

<details><summary>1. What happens when `animate` changes mid-animation?</summary>
Motion interrupts the active animation and smoothly interpolates from the element's current visual value to the new target—preventing jumps or snaps.
</details>

<details><summary>2. What does `initial={false}` do on a `motion` component?</summary>
It skips the mount entrance animation and renders the element immediately in its `animate` state on first mount, while still animating future changes to `animate`.
</details>

<details><summary>3. Why should `x` and `y` be used instead of `left` and `top`?</summary>
`x` and `y` compile to CSS `transform: translate3d(...)`, which runs on the compositor thread without triggering browser layout reflow.
</details>

<details><summary>4. How do you animate a custom React component in React 19 + Motion v15?</summary>
Accept `ref` as a regular prop in the custom component and wrap it at module scope with `motion.create(MyComponent)`.
</details>

<details><summary>5. Why must `motion.create()` never be called inside a component render?</summary>
Calling it during render generates a new component reference each render, forcing React to unmount and remount the entire DOM subtree.
</details>

<details><summary>6. How does Motion animate `height: "auto"` when CSS cannot?</summary>
Motion temporarily measures the element's natural height in pixels, animates from `0` to the measured pixel height, and restores `height: "auto"` when the animation completes.
</details>

<details><summary>7. What accessibility attribute should pair with a collapsed `height: 0` `motion.div`?</summary>
`inert={!isExpanded}` (and `overflow: "hidden"`) so hidden interactive children cannot receive keyboard focus or be announced by screen readers.
</details>

<details><summary>8. How does SSR interact with `initial`?</summary>
Motion renders the `initial` styles into the server-rendered HTML so there is no flash of unstyled content before hydration.
</details>

---

## 13. Practical Challenges & Exercises

<details><summary>Exercise 1 (Easy): Build a fade-and-slide card on mount</summary>

```tsx
import { motion } from "motion/react";

export function WelcomeCard({ title }: { title: string }) {
  return (
    <motion.div
      initial={{ opacity: 0, y: 12 }}
      animate={{ opacity: 1, y: 0 }}
      transition={{ duration: 0.25, ease: "easeOut" }}
    >
      {title}
    </motion.div>
  );
}
```
</details>

<details><summary>Exercise 2 (Easy): Skip initial animation on a mounted sidebar</summary>

```tsx
import { motion } from "motion/react";

export function Sidebar({ open }: { open: boolean }) {
  return (
    <motion.nav initial={false} animate={{ x: open ? 0 : -240 }} transition={{ duration: 0.2 }}>
      Menu
    </motion.nav>
  );
}
```
</details>

<details><summary>Exercise 3 (Medium): Wrap a custom React 19 button with `motion.create`</summary>

```tsx
import { motion } from "motion/react";
import type { ComponentProps } from "react";

function PillButton({ ref, children, ...props }: ComponentProps<"button">) {
  return (
    <button ref={ref} type="button" {...props}>
      {children}
    </button>
  );
}

const MotionPillButton = motion.create(PillButton);

export function ActionPill({ active }: { active: boolean }) {
  return <MotionPillButton animate={{ scale: active ? 1.04 : 1 }}>Apply</MotionPillButton>;
}
```
</details>

<details><summary>Exercise 4 (Medium): Accessible `height: "auto"` collapsible panel</summary>

```tsx
import { motion } from "motion/react";

export function DetailsBox({ open, text }: { open: boolean; text: string }) {
  return (
    <motion.div
      initial={false}
      animate={{ height: open ? "auto" : 0, opacity: open ? 1 : 0 }}
      style={{ overflow: "hidden" }}
      inert={!open}
    >
      <p>{text}</p>
    </motion.div>
  );
}
```
</details>

<details><summary>Exercise 5 (Hard): Layered badge pulse controlled by `model/`</summary>

```tsx
// model/useUnreadBadgeModel.ts
import { useState } from "react";

export function useUnreadBadgeModel(initialCount: number) {
  const [count, setCount] = useState(initialCount);
  return {
    state: { count, hasUnread: count > 0 },
    actions: { clear: () => setCount(0) },
  };
}

// ui/UnreadBadge.tsx
import { motion } from "motion/react";

export function UnreadBadge({ count, hasUnread, onClear }: { count: number; hasUnread: boolean; onClear: () => void }) {
  return (
    <motion.button
      type="button"
      onClick={onClear}
      animate={{ scale: hasUnread ? 1 : 0.85, opacity: hasUnread ? 1 : 0.5 }}
      transition={{ duration: 0.15 }}
    >
      {count}
    </motion.button>
  );
}
```
</details>

<details><summary>Exercise 6 (Hard): Test `AccordionSection` props and `inert` state</summary>

```tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { MotionGlobalConfig } from "motion/react";
import { expect, it, vi } from "vitest";
import { AccordionSection } from "./AccordionSection";

MotionGlobalConfig.skipAnimations = true;

it("toggles aria-expanded and calls onToggle", async () => {
  const user = userEvent.setup();
  const onToggle = vi.fn();
  render(
    <AccordionSection title="Billing" isExpanded={false} onToggle={onToggle}>
      Invoice details
    </AccordionSection>,
  );
  const btn = screen.getByRole("button", { name: /Billing/i });
  expect(btn).toHaveAttribute("aria-expanded", "false");
  await user.click(btn);
  expect(onToggle).toHaveBeenCalledOnce();
});
```
</details>

---

**Navigation:** [← Previous: Motion Overview and Package Names](./00-motion-overview-and-package-names.md) | [Module Index](./README.md) | [Next: Springs, Tweens, and Physics →](./02-springs-tweens-and-physics.md)
