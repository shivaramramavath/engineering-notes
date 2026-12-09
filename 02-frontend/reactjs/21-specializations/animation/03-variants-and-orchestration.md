# Variants and Orchestration

- **Topic**: `21-specializations/animation`
- **React version**: React 19+
- **Tested with**: React 19.3, Motion 15.0.1, Vite 8.4, Vitest 5.1, TypeScript 5.9
- **Bundle / compiler notes**: Variants are supported in both `domAnimation` and `domMax`. Defining variant objects at module scope avoids per-render allocations and works seamlessly with React Compiler 1.0.

---

## 1. Concept Overview

**Variants** are named animation states (`hidden`, `visible`, `hover`, `exit`) stored in plain objects and passed via the `variants` prop. Their superpower is **propagation and orchestration**: when a parent `motion` component switches `animate="visible"`, every descendant `motion` component automatically inherits `"visible"` unless it overrides `animate` itself.

This lets a parent coordinate **staggered** entrances, **sequenced** parent-then-child timing (`when: "beforeChildren"`), and **coordinated hover/tap** states across nested elements.

```text
<motion.ul variants={listVariants} initial="hidden" animate="show">
  │  (propagates "hidden" -> "show" down the motion tree)
  ├── <motion.li variants={itemVariants} />  (delay: 0ms)
  ├── <motion.li variants={itemVariants} />  (delay: 60ms)
  └── <motion.li variants={itemVariants} />  (delay: 120ms)
```

In our layered architecture, **`model/`** only decides high-level state (`isOpen`, `items`), while **`ui/`** defines the variant maps and orchestration rules.

---

## 2. Key Mechanics & Architecture

### Orchestration Properties (on Parent Variant `transition`)
- **`staggerChildren`**: Delay in seconds between each child's animation start (e.g., `0.05`).
- **`staggerDirection`**: `1` (first-to-last, default) or `-1` (last-to-first, useful for exit).
- **`delayChildren`**: Initial delay before the first child starts.
- **`when`**: `"beforeChildren"` (parent finishes first) or `"afterChildren"` (children finish first).

### Dynamic Variants with `custom`
A variant value can be a function `(custom) => TargetAndTransition`, receiving whatever value is passed to the `custom` prop on that `motion` element (useful for per-item index or direction).

### Gesture Variant Propagation
Setting `whileHover="hover"` or `whileTap="tap"` on a parent `motion.button` propagates `"hover"` / `"tap"` to child `motion.span` icons that define matching keys in their `variants`.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Variant label resolution happens during render/commit; orchestration delays are scheduled in Motion's frameloop |
| **Batching Semantics** | Switching a single parent label (`"closed"` → `"open"`) coordinates all children in one React commit |
| **StrictMode Behavior** | Safe; module-scoped `Variants` objects are immutable |
| **React Compiler Impact** | Module-scoped `Variants` objects have stable identity; dynamic `custom` props are memoized by React Compiler 1.0 |

---

## 3. Real-World Code Examples

### 3.1 Basic: Staggered List Entrance

```tsx
import { motion, type Variants } from "motion/react";

const listVariants: Variants = {
  hidden: { opacity: 0 },
  show: {
    opacity: 1,
    transition: { staggerChildren: 0.05, delayChildren: 0.08 },
  },
};

const itemVariants: Variants = {
  hidden: { opacity: 0, y: 10 },
  show: { opacity: 1, y: 0, transition: { duration: 0.2, ease: "easeOut" } },
};

export function StaggeredMenu({ items }: { items: ReadonlyArray<{ id: string; label: string }> }) {
  return (
    <motion.ul variants={listVariants} initial="hidden" animate="show" className="space-y-2">
      {items.map((item) => (
        <motion.li key={item.id} variants={itemVariants}>
          {item.label}
        </motion.li>
      ))}
    </motion.ul>
  );
}
```

### 3.2 Realistic Layered Example: Parent Hover Propagating to Icon + `custom` Direction

```tsx
// ui/ActionTile.tsx (props in, events out)
import { motion, type Variants } from "motion/react";

const tileVariants: Variants = {
  rest: { scale: 1 },
  hover: { scale: 1.02 },
  tap: { scale: 0.98 },
};

const arrowVariants: Variants = {
  rest: { x: 0 },
  hover: { x: 4 },
};

export function ActionTile({ label, onSelect }: { label: string; onSelect: () => void }) {
  return (
    <motion.button
      type="button"
      onClick={onSelect}
      variants={tileVariants}
      initial="rest"
      whileHover="hover"
      whileTap="tap"
      className="flex items-center gap-2 rounded border px-4 py-2"
    >
      <span>{label}</span>
      <motion.span variants={arrowVariants} aria-hidden="true">
        →
      </motion.span>
    </motion.button>
  );
}
```

### 3.3 Edge Case: Dynamic `custom` Variants for Directional Slide

```tsx
import { AnimatePresence, motion, type Variants } from "motion/react";

const slideVariants: Variants = {
  enter: (direction: number) => ({ x: direction > 0 ? 40 : -40, opacity: 0 }),
  center: { x: 0, opacity: 1 },
  exit: (direction: number) => ({ x: direction > 0 ? -40 : 40, opacity: 0 }),
};

export function StepWizardBody({ stepKey, direction, children }: { stepKey: string; direction: number; children: React.ReactNode }) {
  return (
    <AnimatePresence mode="wait" custom={direction}>
      <motion.div
        key={stepKey}
        custom={direction}
        variants={slideVariants}
        initial="enter"
        animate="center"
        exit="exit"
        transition={{ duration: 0.2 }}
      >
        {children}
      </motion.div>
    </AnimatePresence>
  );
}
```

### 3.4 Failure Mode & Fix: Child Overrides `animate` and Breaks Parent Propagation

- **Failure**: A child `<motion.li variants={itemVariants} animate="show">` hardcodes `animate="show"`, so when the parent switches to `"hidden"`, the child stays `"show"`.
- **Fix**: Omit `initial` and `animate` on children that should inherit from the parent—only pass `variants={itemVariants}`.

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
| Setting `initial`/`animate` on child items when using parent orchestration | Explicit `animate` breaks variant label inheritance | Put `initial`/`animate` on the parent; pass only `variants` to children |
| Staggering 100+ items with `staggerChildren: 0.05` | Last item waits 5+ seconds to appear | Cap stagger delay or animate only the first ~8 visible items |
| Forgetting `custom={direction}` on `<AnimatePresence>` | Exiting child reads stale `direction` on direction reversal | Pass `custom={direction}` to both `<AnimatePresence>` and `<motion.div>` |
| Defining `variants` inside render when using dynamic values | Allocates new objects every render | Use module-level `Variants` + `custom` prop |
| Using `when: "afterChildren"` on huge trees | Delays parent exit until every descendant finishes | Keep exit staggers fast (`0.02s`) or omit `afterChildren` |
| Exporting `Variants` from `domain/` | Couples pure domain layer to `motion/react` types | Keep `Variants` inside `ui/` |

---

## 5. React Internals: Beneath the Abstraction

Motion establishes a **VisualElement hierarchy** via React Context (`MotionContext`). A parent `motion` component provides its active variant labels (`initial`, `animate`, `exit`, `whileHover`) through context. Child `motion` components subscribe to that context and look up matching keys in their own `variants` object without extra React state updates.

---

## 6. Performance, Bundling & React Compiler

- **Cap stagger counts**: For long lists, compute a capped delay in `custom` (e.g., `Math.min(index, 8) * 0.04`) so below-the-fold items don't wait seconds to animate.
- **Module-scope `Variants`**: Zero allocation per render, even without React Compiler.

---

## 7. Accessibility (a11y) & Usability

- Never delay interactive content behind long `delayChildren` / `staggerChildren` sequences—users should be able to read and click immediately.
- Under `MotionConfig reducedMotion="user"`, spatial `y`/`x` offsets in variants are automatically suppressed while opacity fades remain.

---

## 8. Testing & Verification Patterns

- Render `StaggeredMenu` or `ActionTile` with props only in Vitest + RTL (`MotionGlobalConfig.skipAnimations = true`) and verify all items render and `onSelect` fires.

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React / Library Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17/18 + `framer-motion` v10** | `Variants` type imported from `"framer-motion"` | Switch import to `"motion/react"` |
| **React 19.3 + `motion` v15** | `type { Variants } from "motion/react"`; React Compiler 1.0 compatible | Keep `Variants` at module scope in `ui/` |

---

## 10. Security & Hardening

- Validate `direction` or step indices in `domain/` before passing as `custom` to avoid `NaN` delays or offsets.

---

## 11. Real-World Case Study

A multi-step onboarding wizard initially kept each step's slide direction in a local `useEffect`, causing stale direction animations when users clicked "Back" quickly. Moving `stepIndex` and `direction` derivation into `model/useWizardViewModel.ts` and passing `custom={direction}` to both `<AnimatePresence mode="wait">` and `<motion.div variants={slideVariants}>` made forward/back transitions deterministic.

---

## 12. Interview Q&A

<details><summary>1. How do variants propagate from parent to child in Motion?</summary>
Through Motion's internal React Context (`MotionContext`): when a parent `motion` component sets `animate="open"`, descendant `motion` components with `variants` automatically transition to their own `"open"` key.
</details>

<details><summary>2. What stops variant propagation to a child?</summary>
Setting an explicit `animate` prop on the child overrides inheritance from the parent.
</details>

<details><summary>3. How do `staggerChildren` and `delayChildren` work?</summary>
Placed inside the parent variant's `transition`, `delayChildren` waits before starting the first child, and `staggerChildren` adds an incremental delay between each subsequent child.
</details>

<details><summary>4. Why pass `custom` to both `AnimatePresence` and its child?</summary>
When a child unmounts, its props are frozen unless `AnimatePresence` forwards the latest `custom` value to the exiting child—crucial for directional carousels/wizards.
</details>

<details><summary>5. How can a parent's hover animate a child icon?</summary>
Put `initial="rest" whileHover="hover"` on the parent `motion.button` and `variants={iconVariants}` (with `rest` and `hover` keys) on the child `motion.span`.
</details>

<details><summary>6. What does `when: "beforeChildren"` do?</summary>
It waits for the parent's own animation to complete before starting any child variant animations.
</details>

<details><summary>7. Why should you cap stagger delays on long lists?</summary>
Unbounded staggers on 50+ items force later items to wait seconds before becoming visible, hurting perceived performance.
</details>

<details><summary>8. Where should `Variants` objects be defined?</summary>
At module scope in `ui/` files, typed with `type { Variants } from "motion/react"`.
</details>

---

## 13. Practical Challenges & Exercises

<details><summary>Exercise 1 (Easy): Build a staggered badge list</summary>

```tsx
import { motion, type Variants } from "motion/react";

const parent: Variants = { hidden: { opacity: 0 }, show: { opacity: 1, transition: { staggerChildren: 0.05 } } };
const child: Variants = { hidden: { opacity: 0, scale: 0.9 }, show: { opacity: 1, scale: 1 } };

export function BadgeRow({ tags }: { tags: string[] }) {
  return (
    <motion.div variants={parent} initial="hidden" animate="show" className="flex gap-2">
      {tags.map((t) => <motion.span key={t} variants={child}>{t}</motion.span>)}
    </motion.div>
  );
}
```
</details>

<details><summary>Exercise 2 (Easy): Parent hover animates child label</summary>

```tsx
import { motion, type Variants } from "motion/react";

const labelVars: Variants = { rest: { y: 0 }, hover: { y: -2 } };

export function HoverCard({ title }: { title: string }) {
  return (
    <motion.div initial="rest" whileHover="hover" className="rounded border p-4">
      <motion.h3 variants={labelVars}>{title}</motion.h3>
    </motion.div>
  );
}
```
</details>

<details><summary>Exercise 3 (Medium): Use `custom` with capped stagger index</summary>

```tsx
import { motion, type Variants } from "motion/react";

const rowVariants: Variants = {
  hidden: { opacity: 0, y: 8 },
  show: (index: number) => ({
    opacity: 1,
    y: 0,
    transition: { delay: Math.min(index, 8) * 0.04 },
  }),
};

export function CappedList({ items }: { items: string[] }) {
  return (
    <ul>
      {items.map((item, i) => (
        <motion.li key={item} custom={i} variants={rowVariants} initial="hidden" animate="show">
          {item}
        </motion.li>
      ))}
    </ul>
  );
}
```
</details>

<details><summary>Exercise 4 (Medium): Sequence container fade before children with `when`</summary>

```tsx
import { motion, type Variants } from "motion/react";

const panel: Variants = {
  closed: { opacity: 0 },
  open: { opacity: 1, transition: { when: "beforeChildren", staggerChildren: 0.06 } },
};
const row: Variants = { closed: { opacity: 0 }, open: { opacity: 1 } };

export function SequencedPanel({ open, rows }: { open: boolean; rows: string[] }) {
  return (
    <motion.div variants={panel} initial="closed" animate={open ? "open" : "closed"}>
      {rows.map((r) => <motion.div key={r} variants={row}>{r}</motion.div>)}
    </motion.div>
  );
}
```
</details>

<details><summary>Exercise 5 (Hard): Directional slide with `AnimatePresence` + `custom`</summary>
See Section 3.3 (`StepWizardBody`)—derive `direction` (`1` or `-1`) in `model/useWizardModel.ts` by comparing `nextStep - prevStep`.
</details>

<details><summary>Exercise 6 (Hard): Reverse-stagger exit with `staggerDirection: -1`</summary>

```tsx
const menuVars: Variants = {
  open: { opacity: 1, transition: { staggerChildren: 0.04 } },
  closed: { opacity: 0, transition: { staggerChildren: 0.03, staggerDirection: -1, when: "afterChildren" } },
};
```
</details>

---

**Navigation:** [← Previous: Springs, Tweens, and Physics](./02-springs-tweens-and-physics.md) | [Module Index](./README.md) | [Next: Layout Animations and Shared Layout →](./04-layout-animations-and-shared-layout.md)
