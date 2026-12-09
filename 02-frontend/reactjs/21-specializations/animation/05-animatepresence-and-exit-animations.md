# AnimatePresence and Exit Animations

- **Topic**: `21-specializations/animation`
- **React version**: React 19+
- **Tested with**: React 19.3, Motion 15.0.1, Vite 8.4, Vitest 5.1, TypeScript 5.9
- **Bundle / compiler notes**: `AnimatePresence` is included in both `domAnimation` and `domMax`. Direct children must be `motion.*` / `m.*` components (or forward `ref` in React 19) with a unique `key`.

---

## 1. Concept Overview

React unmounts removed elements immediately—there is no DOM node left for a CSS transition to animate. **`<AnimatePresence>`** solves this by intercepting child removals, keeping the exiting child mounted in the React tree until its `exit` animation finishes, and then allowing React to unmount it.

```text
State removes child
       │
       ▼
<AnimatePresence> holds child in DOM ──▶ runs exit={{ opacity: 0 }} ──▶ unmounts on complete
```

In our layered architecture, **`model/`** manages the list or visibility state (`items`, `activeToast`), and **`ui/`** wraps the conditional or `.map(...)` inside `<AnimatePresence>`.

---

## 2. Key Mechanics & Architecture

### The Three Golden Rules of `AnimatePresence`
1. **`<AnimatePresence>` must stay mounted**: Put the `{isOpen && <motion.div />}` conditional **inside** `<AnimatePresence>`, never outside it.
2. **Direct children need a unique, stable `key`**: Motion tracks entering/exiting children by `key`. Never use array indexes for dynamic lists.
3. **Direct children must contain `motion.*` / `m.*` with `exit`**: Or a custom React 19 component that passes `ref` down.

### Presence Modes
- **`mode="sync"`** (default): Entering and exiting children animate simultaneously.
- **`mode="wait"`**: Exiting child finishes completely before the entering child mounts (ideal for route/step swaps).
- **`mode="popLayout"`**: Exiting child is popped out of document flow (`position: absolute`) immediately so siblings with `layout` glide into place without waiting. (Requires a non-`static` positioned parent or direct `motion.*` child.)

### `initial={false}` & `useIsPresent` / `usePresence`
- `initial={false}` on `<AnimatePresence>` skips entrance animations on initial page load while still animating later additions/removals.
- Inside a nested child, `const isPresent = useIsPresent()` returns `false` while the component is exiting—useful for setting `inert={!isPresent}` so exiting elements cannot be focused.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Clones/retains exiting React children during render until `safeToRemove()` callback fires post-animation |
| **Batching Semantics** | Rapidly toggling `open` reverses the exit back to `animate` without unmounting |
| **StrictMode Behavior** | Safe when `AnimatePresence` remains mounted outside the conditional |
| **React Compiler Impact** | React Compiler 1.0 memoizes children cleanly; `key` identity drives presence diffing |

---

## 3. Real-World Code Examples

### 3.1 Basic: Conditional Banner with `AnimatePresence`

```tsx
import { AnimatePresence, motion } from "motion/react";

export function AlertBanner({ message, onDismiss }: { message: string | null; onDismiss: () => void }) {
  return (
    <AnimatePresence>
      {message && (
        <motion.div
          key={message}
          role="status"
          initial={{ opacity: 0, y: -8 }}
          animate={{ opacity: 1, y: 0 }}
          exit={{ opacity: 0, y: -8 }}
          transition={{ duration: 0.18 }}
        >
          <span>{message}</span>
          <button type="button" onClick={onDismiss}>Dismiss</button>
        </motion.div>
      )}
    </AnimatePresence>
  );
}
```

### 3.2 Realistic Layered Example: `mode="popLayout"` List + `useIsPresent` Focus Guard

```tsx
// ui/ToastItem.tsx (UI ONLY: props in, events out)
import { useIsPresent } from "motion/react";
import * as m from "motion/react-m";

export function ToastItem({
  id,
  title,
  onDismiss,
}: {
  id: string;
  title: string;
  onDismiss: (id: string) => void;
}) {
  const isPresent = useIsPresent();

  return (
    <m.li
      layout
      initial={{ opacity: 0, scale: 0.95 }}
      animate={{ opacity: 1, scale: 1 }}
      exit={{ opacity: 0, scale: 0.95 }}
      transition={{ duration: 0.18 }}
      inert={!isPresent}
      aria-hidden={!isPresent}
    >
      <span>{title}</span>
      <button type="button" onClick={() => onDismiss(id)}>
        Dismiss
      </button>
    </m.li>
  );
}
```

### 3.3 Edge Case: `mode="wait"` Route/View Swapper

```tsx
import { AnimatePresence, motion } from "motion/react";

export function ViewSwitcher({ viewKey, children }: { viewKey: string; children: React.ReactNode }) {
  return (
    <AnimatePresence mode="wait" initial={false}>
      <motion.div
        key={viewKey}
        initial={{ opacity: 0, y: 6 }}
        animate={{ opacity: 1, y: 0 }}
        exit={{ opacity: 0, y: -6 }}
        transition={{ duration: 0.16 }}
      >
        {children}
      </motion.div>
    </AnimatePresence>
  );
}
```

### 3.4 Failure Mode & Fix: Putting `AnimatePresence` Inside the Conditional

- **Failure**:
```tsx
// BAD: AnimatePresence unmounts with the child, so exit never runs!
{isOpen && (
  <AnimatePresence>
    <motion.div exit={{ opacity: 0 }} />
  </AnimatePresence>
)}
```
- **Fix**: Keep `<AnimatePresence>` outside `{isOpen && (...)}`.

### 3.5 Verification Output (Scratch Workspace)

```text
> npx vitest run src/features/animation-lab/ui/__tests__/animationLab.test.tsx

 ✓ src/features/animation-lab/ui/__tests__/animationLab.test.tsx (2 tests) 640ms
   ✓ MotionPrimitives (ui/ props-only) (2)
     ✓ renders AnimatedToastList with props only and removes exiting item 504ms
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Wrapping `<AnimatePresence>` inside `{open && ...}` | `<AnimatePresence>` unmounts immediately with the child | Always keep `<AnimatePresence>` mounted outside the conditional |
| Using array `index` as `key` in animated lists | React reuses the DOM node for the next item; Motion never sees an exit | Use stable entity IDs (`key={item.id}`) |
| Leaving exiting elements interactive in the DOM | Exiting buttons remain tabbable and clickable during exit duration | Set `inert={!isPresent}` via `useIsPresent()` |
| Using `mode="wait"` with multiple simultaneous children | `mode="wait"` only supports one child at a time | Use `mode="sync"` or `mode="popLayout"` for lists |
| Putting a plain `<div>` directly inside `<AnimatePresence>` | Plain `<div>` has no `exit` prop; Motion removes it immediately | Make the direct child a `motion.*` / `m.*` component |
| Tracking `isExiting` timers manually in `model/` | Duplicates `AnimatePresence` bookkeeping and causes race conditions | Let `<AnimatePresence>` in `ui/` own exit lifecycle |

---

## 5. React Internals: Beneath the Abstraction

`AnimatePresence` maintains a `Map` of child `key`s across renders. When a key present in the previous render is missing in the next render, `AnimatePresence` retains the old React element in its rendered output and injects a `PresenceContext` with `isPresent: false` and an `onExitComplete` callback. Once all exiting `VisualElement`s under that key finish their `exit` animations, `AnimatePresence` triggers a state update to drop the retained child.

---

## 6. Performance, Bundling & React Compiler

- Keep exit durations short (120–200 ms) so users don't perceive UI sluggishness—especially with `mode="wait"`, which blocks the next view from mounting until exit completes.
- `AnimatePresence` works with `LazyMotion` (`domAnimation` and `domMax`).

---

## 7. Accessibility (a11y) & Usability

- Exiting elements remain in the DOM until `exit` completes. Always apply `inert={!isPresent}` (and `aria-hidden={!isPresent}`) via `useIsPresent()` so keyboard focus and screen readers cannot interact with departing UI.

---

## 8. Testing & Verification Patterns

- With `MotionGlobalConfig.skipAnimations = true`, exiting elements still unmount asynchronously on the next microtask/frame; use `await waitForElementToBeRemoved(() => screen.queryByText("..."))` in RTL tests.

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React / Library Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17/18 + `framer-motion` v6** | `exitBeforeEnter` prop | Replaced by `mode="wait"` in v7+ |
| **React 19.3 + `motion` v15** | `mode="sync" \| "wait" \| "popLayout"`, `useIsPresent()`, `usePresence()` | Import from `"motion/react"`; no `forwardRef` needed on React 19 custom children |

---

## 10. Security & Hardening

- Never allow user-controlled strings to collide as duplicate `key`s in `AnimatePresence` lists; always prefix or use canonical database IDs (`item.id`).

---

## 11. Real-World Case Study

A notification center had a bug where clicking "Dismiss" twice rapidly triggered duplicate API calls because the toast stayed clickable during its 250 ms exit animation. Adding `const isPresent = useIsPresent()` and `inert={!isPresent}` on the toast `<li>` prevented double-clicks and removed departing toasts from the tab order immediately.

---

## 12. Interview Q&A

<details><summary>1. Why must `AnimatePresence` be mounted outside the conditional expression?</summary>
If `AnimatePresence` is inside `{open && ...}`, it unmounts at the exact same time as its child and cannot retain the child to run `exit`.
</details>

<details><summary>2. What is the difference between `mode="wait"`, `mode="sync"`, and `mode="popLayout"`?</summary>
`sync` animates entering and exiting elements together; `wait` finishes the exit before mounting the next child; `popLayout` pops exiting elements out of flow so `layout` siblings can reflow immediately.
</details>

<details><summary>3. Why do index keys break `AnimatePresence` lists?</summary>
When item 0 is removed, item 1 shifts to index 0. React reuses key `0` for the new item and removes the last key, animating the wrong item out.
</details>

<details><summary>4. How do you prevent keyboard users from tabbing into an exiting modal or toast?</summary>
Read `const isPresent = useIsPresent()` inside the child and pass `inert={!isPresent}` and `aria-hidden={!isPresent}`.
</details>

<details><summary>5. What does `usePresence()` return compared to `useIsPresent()`?</summary>
`usePresence()` returns `[isPresent, safeToRemove]`, allowing a child to run a manual/custom cleanup before calling `safeToRemove()` to unmount.
</details>

<details><summary>6. Why use `initial={false}` on `AnimatePresence`?</summary>
It suppresses entrance animations for children present on the very first render, while still animating subsequent additions and exits.
</details>

<details><summary>7. Why does `waitForElementToBeRemoved` help in Vitest/RTL tests?</summary>
Because `AnimatePresence` removes the DOM node after the exit lifecycle resolves, `waitForElementToBeRemoved` reliably waits for the unmount.
</details>

<details><summary>8. What happens if a user re-opens a modal mid-exit?</summary>
`AnimatePresence` flips `isPresent` back to `true` and Motion smoothly reverses the `exit` animation back to `animate`.
</details>

---

## 13. Practical Challenges & Exercises

<details><summary>Exercise 1 (Easy): Fix a broken `AnimatePresence` conditional</summary>

```tsx
import { AnimatePresence, motion } from "motion/react";

export function FixedModal({ open }: { open: boolean }) {
  return (
    <AnimatePresence>
      {open && (
        <motion.div initial={{ opacity: 0 }} animate={{ opacity: 1 }} exit={{ opacity: 0 }}>
          Modal Content
        </motion.div>
      )}
    </AnimatePresence>
  );
}
```
</details>

<details><summary>Exercise 2 (Easy): Suppress mount animation on initial render</summary>

```tsx
<AnimatePresence initial={false}>
  {items.map((item) => (
    <motion.div key={item.id} initial={{ opacity: 0 }} animate={{ opacity: 1 }} exit={{ opacity: 0 }}>
      {item.label}
    </motion.div>
  ))}
</AnimatePresence>
```
</details>

<details><summary>Exercise 3 (Medium): Make an exiting toast `inert` with `useIsPresent`</summary>
See Section 3.2 (`ToastItem`)—call `useIsPresent()` and set `inert={!isPresent}`.
</details>

<details><summary>Exercise 4 (Medium): Build a `mode="popLayout"` removable tag list</summary>

```tsx
import { AnimatePresence, motion } from "motion/react";

export function TagList({ tags, onRemove }: { tags: string[]; onRemove: (t: string) => void }) {
  return (
    <div className="relative flex flex-wrap gap-2">
      <AnimatePresence mode="popLayout">
        {tags.map((tag) => (
          <motion.button
            key={tag}
            layout
            type="button"
            onClick={() => onRemove(tag)}
            initial={{ opacity: 0, scale: 0.85 }}
            animate={{ opacity: 1, scale: 1 }}
            exit={{ opacity: 0, scale: 0.85 }}
          >
            {tag} ×
          </motion.button>
        ))}
      </AnimatePresence>
    </div>
  );
}
```
</details>

<details><summary>Exercise 5 (Hard): Custom exit delay using `usePresence()`</summary>

```tsx
import { useEffect } from "react";
import { usePresence } from "motion/react";

export function CustomExitChild({ label }: { label: string }) {
  const [isPresent, safeToRemove] = usePresence();

  useEffect(() => {
    if (!isPresent) {
      const id = setTimeout(safeToRemove, 150);
      return () => clearTimeout(id);
    }
  }, [isPresent, safeToRemove]);

  return <div style={{ opacity: isPresent ? 1 : 0.3 }}>{label}</div>;
}
```
</details>

<details><summary>Exercise 6 (Hard): Write an RTL test waiting for exit removal</summary>
See Section 3.5 (`animationLab.test.tsx`)—rerender with `items={[]}` and `await waitForElementToBeRemoved(() => screen.queryByText("Saved draft"))`.
</details>

---

**Navigation:** [← Previous: Layout Animations and Shared Layout](./04-layout-animations-and-shared-layout.md) | [Module Index](./README.md) | [Next: Gestures: Hover, Tap, and Drag →](./06-gestures-hover-tap-drag.md)
