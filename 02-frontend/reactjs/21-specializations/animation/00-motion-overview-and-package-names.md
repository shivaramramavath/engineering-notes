# Motion Overview and Package Names

- **Topic**: `21-specializations/animation`
- **React version**: React 19+
- **Tested with**: React 19.3, Motion 15.0.1, Vite 8.4, Vitest 5.1, TypeScript 5.9
- **Bundle / compiler notes**: `motion/react` ships the full `motion.*` proxy (~34 kB+ gzipped with all features); `motion/react-m` paired with `<LazyMotion features={domAnimation}>` trims initial bundle size by deferring or excluding drag/layout engines. React Compiler 1.0 auto-memoizes JSX and callbacks passed to `motion.*` props, while Motion's frame loop runs outside React's reconciler.

---

## 1. Concept Overview

**Motion** (formerly Framer Motion) is a declarative animation library for React that animates DOM and SVG elements **outside React's render cycle**. Instead of calling `setState` 60 times per second, React renders a target state once and Motion's internal engine interpolates styles directly on the DOM via `requestAnimationFrame` and the Web Animations API (WAAPI) where supported.

Before installing Motion, check whether **CSS transitions or `@keyframes`** already solve the problem. Simple hover colors, focus rings, and opacity toggles cost zero JavaScript when written in CSS/Tailwind. Reach for **Motion** when you need:
- **Exit animations** on unmounting React elements (`AnimatePresence`)
- **Spring physics** and velocity-preserving interruption
- **Layout animations** (`layout`, `layoutId`) using automated FLIP transforms
- **Gesture-driven** interactions (`drag`, `whileTap`, `Reorder`)
- **Scroll-linked** and **orchestrated** sequences (`useScroll`, `variants`, `useAnimate`)

```text
React Render (once)          Motion Engine (60/120 fps)         Browser Compositor
┌───────────────────┐       ┌───────────────────────────┐       ┌─────────────────┐
│ model/ derives    │──────▶│ ui/ <motion.div           │──────▶│ transform /     │
│ isOpen, items     │ props │   animate={{ x, opacity}} │  DOM  │ opacity layers  │
└───────────────────┘       └───────────────────────────┘       └─────────────────┘
```

In our layered architecture:
- **`domain/`** holds pure TypeScript rules (e.g., swipe thresholds, toast ordering).
- **`api/`** holds typed `ApiClient` interfaces and fakes.
- **`state/`** holds client UI state (Zustand/URL).
- **`model/`** (`use*ViewModel`) derives boolean/enum states (`isOpen`, `activeTabId`, `items`).
- **`ui/`** owns `motion/react` / `motion/react-m` components, `AnimatePresence`, and `MotionConfig`.

---

## 2. Key Mechanics & Architecture

### Package Naming: `motion` vs Legacy `framer-motion`

The library was renamed from `framer-motion` to **`motion`** to reflect its framework-agnostic core (`motion/mini`, `motion/three`, `motion/react`).

```bash
npm install motion
```

- **Standard React import**: `import { motion, AnimatePresence } from "motion/react"`
- **Slim `<m.*>` import (with `LazyMotion`)**: `import * as m from "motion/react-m"` and `import { LazyMotion, domAnimation } from "motion/react"`
- **Legacy alias**: `framer-motion` still exists for backwards compatibility, but **never mix `framer-motion` and `motion/react` imports** in the same app—doing so can duplicate the animation runtime in your bundle.

### `motion.*` vs `m.*` + `LazyMotion`

| Feature | `motion.*` (`motion/react`) | `m.*` (`motion/react-m`) + `LazyMotion` |
| :--- | :--- | :--- |
| **Included features** | Animation, variants, exit, gestures, drag, layout | Only what you pass to `features={...}` (`domAnimation` or `domMax`) |
| **Initial bundle impact** | Eagerly includes all feature code | Defers or excludes unused features (e.g., omits drag/layout with `domAnimation`) |
| **Strict enforcement** | N/A | `<LazyMotion features={domAnimation} strict>` throws if `motion.*` is used inside |

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Props read during React render; DOM mutations & WAAPI/rAF ticks run post-commit outside React |
| **Batching Semantics** | React 19 batches state updates in `model/`; Motion receives the final target prop once per commit |
| **StrictMode Behavior** | Double-render in dev is safe because animation targets are declarative; imperative `useAnimate` cleans up on unmount |
| **React Compiler Impact** | React Compiler 1.0 memoizes inline `animate={{ ... }}` / `transition={{ ... }}` object identities automatically when pure |

---

## 3. Real-World Code Examples

### 3.1 Basic: Standard `motion/react` vs Slim `LazyMotion` + `motion/react-m`

```tsx
import { LazyMotion, MotionConfig, domAnimation } from "motion/react";
import * as m from "motion/react-m";

export function FadeBanner({ visible, message }: { visible: boolean; message: string }) {
  return (
    <MotionConfig reducedMotion="user">
      <LazyMotion features={domAnimation} strict>
        <m.div
          initial={false}
          animate={{ opacity: visible ? 1 : 0, y: visible ? 0 : -6 }}
          transition={{ duration: 0.2, ease: "easeOut" }}
          className="rounded border px-3 py-2 text-sm"
        >
          {message}
        </m.div>
      </LazyMotion>
    </MotionConfig>
  );
}
```

### 3.2 Realistic Layered Example (`domain/` + `api/` + `model/` + `ui/`)

Notice how `ui/` imports **only** `motion/react`, `motion/react-m`, and React—never `api/`, `model/`, or `domain/`.

```ts
// domain/motionRules.ts (pure TS, zero React)
export interface NotificationItem {
  id: string;
  title: string;
  tone: "info" | "success" | "warning";
}
```

```ts
// api/taskApi.ts
import type { NotificationItem } from "../domain/motionRules";

export interface NotificationApiClient {
  list(): Promise<NotificationItem[]>;
  dismiss(id: string): Promise<void>;
}

export function createFakeNotificationApi(initial: NotificationItem[]): NotificationApiClient {
  let store = [...initial];
  return {
    async list() {
      return [...store];
    },
    async dismiss(id: string) {
      store = store.filter((item) => item.id !== id);
    },
  };
}
```

```ts
// model/useNotificationViewModel.ts
import { useCallback, useState } from "react";
import type { NotificationApiClient } from "../api/taskApi";
import type { NotificationItem } from "../domain/motionRules";

export function useNotificationViewModel(api: NotificationApiClient, initialItems: NotificationItem[]) {
  const [items, setItems] = useState<NotificationItem[]>(initialItems);
  const dismiss = useCallback(
    async (id: string) => {
      setItems((prev) => prev.filter((item) => item.id !== id));
      await api.dismiss(id);
    },
    [api],
  );
  return { state: { items }, actions: { dismiss } };
}
```

```tsx
// ui/AnimatedToastList.tsx (UI ONLY: props in, events out)
import { AnimatePresence, LazyMotion, MotionConfig, domAnimation } from "motion/react";
import * as m from "motion/react-m";

export interface ToastListProps {
  items: ReadonlyArray<{ id: string; title: string }>;
  onDismiss: (id: string) => void;
}

export function AnimatedToastList({ items, onDismiss }: ToastListProps) {
  return (
    <MotionConfig reducedMotion="user">
      <LazyMotion features={domAnimation} strict>
        <ul aria-label="Notifications">
          <AnimatePresence mode="popLayout" initial={false}>
            {items.map((item) => (
              <m.li
                key={item.id}
                initial={{ opacity: 0, y: 12 }}
                animate={{ opacity: 1, y: 0 }}
                exit={{ opacity: 0, y: -8 }}
                transition={{ type: "spring", stiffness: 420, damping: 32 }}
              >
                <span>{item.title}</span>
                <button type="button" onClick={() => onDismiss(item.id)}>
                  Dismiss
                </button>
              </m.li>
            ))}
          </AnimatePresence>
        </ul>
      </LazyMotion>
    </MotionConfig>
  );
}
```

### 3.3 Verification Output (Scratch Workspace)

```text
> npx tsc --noEmit && npx eslint src/features/animation-lab && npx depcruise src/features/animation-lab --config .dependency-cruiser.cjs && npx vitest run src/features/animation-lab

✔ no dependency violations found (13 modules, 15 dependencies cruised)

 RUN  v5.1.2 E:/Learning/rr-scratch-workspace

 ✓ src/features/animation-lab/domain/__tests__/motionRules.test.ts (1 test) 4ms
 ✓ src/features/animation-lab/model/__tests__/useNotificationViewModel.test.ts (1 test) 20ms
 ✓ src/features/animation-lab/ui/__tests__/animationLab.test.tsx (2 tests) 640ms

 Test Files  3 passed (3)
      Tests  4 passed (4)
```

### 3.4 Edge Case: Async Feature Loading with `LazyMotion`

```tsx
import { LazyMotion } from "motion/react";
import * as m from "motion/react-m";

// Code-split domMax (includes drag + layout) out of the main chunk
const loadFeatures = () => import("motion/react").then((mod) => mod.domMax);

export function DeferredPanel({ children }: { children: React.ReactNode }) {
  return (
    <LazyMotion features={loadFeatures} strict>
      <m.section initial={{ opacity: 0 }} animate={{ opacity: 1 }}>
        {children}
      </m.section>
    </LazyMotion>
  );
}
```

### 3.5 Failure Mode & Fix: Mixing `framer-motion` and `motion/react`

- **Failure**: One component imports `{ motion } from "framer-motion"` and another imports `{ AnimatePresence } from "motion/react"`. Bundle size inflates and `AnimatePresence` context may fail to coordinate with the child.
- **Fix**: Standardize every import on `"motion/react"` (or `"motion/react-m"` inside `LazyMotion`).

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Mixing `framer-motion` and `motion/react` imports | Pulls duplicate runtimes and splits React Context (`AnimatePresence`, `MotionConfig`) | Import exclusively from `"motion/react"` and `"motion/react-m"` |
| Using `motion.div` inside `<LazyMotion strict>` | `motion.*` bundles all features eagerly and violates `strict` check | Import `* as m from "motion/react-m"` and use `<m.div>` |
| Importing `useQuery` or Zustand inside animated `ui/` component | Violates layer boundaries; couples presentation to data fetching | Derive `isOpen`/`items` in `model/use*ViewModel.ts`, pass plain props to `ui/` |
| Using `motion.*` for static elements or simple hover color | Adds wrapper overhead when CSS `transition-colors` has zero JS cost | Use plain HTML + CSS/Tailwind for simple transitions |
| Animating via `requestAnimationFrame` + `useState` | Re-renders React subtree 60+ times per second | Use `motion.*` props or `useMotionValue` |
| Ignoring `prefers-reduced-motion` | Vestibular triggers for motion-sensitive users | Wrap app root in `<MotionConfig reducedMotion="user">` |

---

## 5. React Internals: Beneath the Abstraction

Each `motion.div` renders a React component that attaches a **ref** to the underlying DOM node and creates a `VisualElement` instance. When React commits a render, `VisualElement` compares the previous and next `animate` targets and schedules interpolation on Motion's **frameloop** (`read` → `update` → `render` phases to avoid layout thrashing). Because style writes happen directly on `element.style.transform` and `element.style.opacity` (or WAAPI animations), React Fiber nodes are **not** re-traversed per frame.

---

## 6. Performance, Bundling & React Compiler

- **Use `LazyMotion` + `motion/react-m`** when animation is not needed on the critical path, or when you only need `domAnimation` (no drag/layout).
- **Avoid `transition: all` in CSS** and avoid animating layout properties (`width`, `height`, `top`, `left`); stick to `transform` shorthands (`x`, `y`, `scale`, `rotate`) and `opacity`.
- **React Compiler 1.0** automatically memoizes object literals like `animate={{ opacity: 1 }}`, preventing unnecessary prop-identity churn without manual `useMemo`.

---

## 7. Accessibility (a11y) & Usability

- Wrap your app root in `<MotionConfig reducedMotion="user">` so OS-level `prefers-reduced-motion: reduce` automatically disables transform/layout motion while preserving gentler opacity/color feedback.
- Never convey meaning (like validation errors) via animation alone (WCAG 1.4.1 / 4.1.3).
- Keep UI feedback short (100–300 ms) so users are never forced to wait for decorative motion.

---

## 8. Testing & Verification Patterns

- **jsdom / Vitest**: Set `MotionGlobalConfig.skipAnimations = true` in test setup so animations resolve immediately without flaky timers.
- **UI tests**: Test `ui/` components with props only—zero query clients or stores.
- **Boundary checks**: Enforce `no-restricted-imports` in ESLint and `dependency-cruiser` so `ui/` never imports `model/`, `state/`, `api/`, or `domain/`.

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React / Library Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17 + `framer-motion` v6–v10** | Required `forwardRef` for custom components inside `AnimatePresence`; imported from `"framer-motion"` | Upgrade package to `motion` v15 and switch imports to `"motion/react"` |
| **React 18 + `framer-motion` v11** | Concurrent rendering safe; `LazyMotion` tree-shaking improvements | Replace `framer-motion` imports with `motion/react` |
| **React 19.3 + `motion` v15** | `ref` is a regular prop (no `forwardRef` needed on custom wrappers); React Compiler 1.0 compatible | Pass `ref` directly as a prop; use `motion/react` and `motion/react-m` |

---

## 10. Security & Hardening

- **Untrusted dynamic styles**: Never spread arbitrary user-supplied JSON directly into `animate={userInput}` or `style={userInput}`; validate allowed keys/ranges in `domain/` with Zod if user-configurable themes exist.
- **Dependency hygiene**: Avoid mixing `framer-motion` and `motion` in `package.json` to reduce supply-chain surface and bundle duplication.

---

## 11. Real-World Case Study

An enterprise SaaS dashboard initially imported `motion` from `framer-motion` in 40 components and rendered `motion.tr` on 200-row tables. By migrating imports to `motion/react-m` inside `<LazyMotion features={domAnimation} strict>`, moving row state into `model/useTableViewModel.ts`, and replacing table-row `motion.tr` hover effects with CSS `transition-colors`, initial JS bundle size dropped and table re-render latency disappeared.

---

## 12. Interview Q&A

<details><summary>1. What is the difference between `motion` and `framer-motion`?</summary>
`motion` is the current package name (v15+) with entry points like `motion/react` and `motion/react-m`. `framer-motion` is the legacy package name kept as an alias; new React code should install `motion` and import from `motion/react`.
</details>

<details><summary>2. How does Motion animate at 60/120 fps without re-rendering React?</summary>
React renders only when the target prop changes. Motion's `VisualElement` attaches a ref to the DOM node and mutates `transform`/`opacity` (or runs WAAPI) directly inside its frameloop outside React's reconciler.
</details>

<details><summary>3. When should you use `LazyMotion` and `motion/react-m`?</summary>
Use `LazyMotion` with `m.*` from `motion/react-m` when you want to trim initial bundle size—either by using the smaller `domAnimation` feature set or by dynamically importing `domMax` after initial paint.
</details>

<details><summary>4. What does the `strict` prop on `LazyMotion` do?</summary>
It throws a runtime error in development if any descendant renders a full `motion.*` component instead of `m.*`, preventing accidental bundle bloat.
</details>

<details><summary>5. When is CSS better than Motion?</summary>
For simple hover/focus transitions, spinners, and opacity toggles where no exit unmount coordination, spring velocity preservation, or FLIP layout animation is needed—CSS has zero JS bundle cost.
</details>

<details><summary>6. How does `MotionConfig reducedMotion="user"` work?</summary>
It reads the OS `prefers-reduced-motion` media query and automatically disables transform and layout animations for all descendant `motion`/`m` components while keeping opacity and color transitions intact.
</details>

<details><summary>7. Where do Motion imports belong in a layered React architecture?</summary>
Strictly in `ui/` (and `shared/ui/`). Business rules, API calls, and state derivation belong in `domain/`, `api/`, `state/`, and `model/`, which pass plain props and callbacks down to `ui/`.
</details>

<details><summary>8. How do you make Motion tests deterministic in Vitest + jsdom?</summary>
Set `MotionGlobalConfig.skipAnimations = true` in test setup so transitions complete immediately and assertions can verify end states and DOM removal cleanly.
</details>

---

## 13. Practical Challenges & Exercises

<details><summary>Exercise 1 (Easy): Migrate a legacy `framer-motion` component to `motion/react`</summary>
Update an import from `framer-motion` to `motion/react` and wrap it in `MotionConfig reducedMotion="user"`.

```tsx
import { MotionConfig, motion } from "motion/react";

export function StatusPill({ active, label }: { active: boolean; label: string }) {
  return (
    <MotionConfig reducedMotion="user">
      <motion.span
        animate={{ opacity: active ? 1 : 0.6, scale: active ? 1 : 0.96 }}
        transition={{ duration: 0.15 }}
      >
        {label}
      </motion.span>
    </MotionConfig>
  );
}
```
</details>

<details><summary>Exercise 2 (Easy): Convert `motion.div` to `LazyMotion` + `m.div` with `strict`</summary>

```tsx
import { LazyMotion, domAnimation } from "motion/react";
import * as m from "motion/react-m";

export function SlimCard({ title }: { title: string }) {
  return (
    <LazyMotion features={domAnimation} strict>
      <m.article initial={{ opacity: 0 }} animate={{ opacity: 1 }}>
        {title}
      </m.article>
    </LazyMotion>
  );
}
```
</details>

<details><summary>Exercise 3 (Medium): Async-load `domMax` in `LazyMotion`</summary>

```tsx
import { LazyMotion } from "motion/react";
import * as m from "motion/react-m";

const loadMax = () => import("motion/react").then((mod) => mod.domMax);

export function DraggableNote({ text }: { text: string }) {
  return (
    <LazyMotion features={loadMax} strict>
      <m.div drag="x" dragConstraints={{ left: -80, right: 80 }}>
        {text}
      </m.div>
    </LazyMotion>
  );
}
```
</details>

<details><summary>Exercise 4 (Medium): Separate `model/` state from `ui/` Motion presentation</summary>

```tsx
// model/useDrawerModel.ts
import { useState } from "react";

export function useDrawerModel() {
  const [isOpen, setIsOpen] = useState(false);
  return {
    state: { isOpen },
    actions: { open: () => setIsOpen(true), close: () => setIsOpen(false) },
  };
}

// ui/DrawerView.tsx
import { AnimatePresence, motion } from "motion/react";

export function DrawerView({ isOpen, onClose }: { isOpen: boolean; onClose: () => void }) {
  return (
    <AnimatePresence>
      {isOpen && (
        <motion.aside
          initial={{ x: "100%" }}
          animate={{ x: 0 }}
          exit={{ x: "100%" }}
          transition={{ duration: 0.25 }}
        >
          <button type="button" onClick={onClose}>Close</button>
        </motion.aside>
      )}
    </AnimatePresence>
  );
}
```
</details>

<details><summary>Exercise 5 (Hard): Write a props-only Vitest test for an `m.li` list</summary>

```tsx
import { render, screen, waitForElementToBeRemoved } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { MotionGlobalConfig } from "motion/react";
import { expect, it, vi } from "vitest";
import { AnimatedToastList } from "./AnimatedToastList";

MotionGlobalConfig.skipAnimations = true;

it("calls onDismiss and removes item when props update", async () => {
  const user = userEvent.setup();
  const onDismiss = vi.fn();
  const { rerender } = render(
    <AnimatedToastList items={[{ id: "1", title: "Hello" }]} onDismiss={onDismiss} />,
  );
  await user.click(screen.getByRole("button", { name: "Dismiss" }));
  expect(onDismiss).toHaveBeenCalledWith("1");

  rerender(<AnimatedToastList items={[]} onDismiss={onDismiss} />);
  await waitForElementToBeRemoved(() => screen.queryByText("Hello"));
});
```
</details>

<details><summary>Exercise 6 (Hard): Decide CSS vs Motion for a design-system button</summary>
Use CSS (`transition: transform 150ms ease, background-color 150ms ease`) for a standard button hover/active state so it adds 0 kB JS. Upgrade to `motion.button` only if the button participates in a shared `layoutId` or `AnimatePresence` exit sequence.
</details>

---

**Navigation:** ← Previous: — | [Module Index](./README.md) | [Next: Motion Components Basics →](./01-motion-components-basics.md)
