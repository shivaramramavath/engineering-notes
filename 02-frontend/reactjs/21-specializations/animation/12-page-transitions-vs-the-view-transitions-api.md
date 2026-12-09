# Page Transitions vs. the View Transitions API

- **Topic**: `21-specializations/animation`
- **React version**: React 19.3+ (stable `<ViewTransition>` + Motion v15 `motion/react`)
- **Tested with**: React 19.3, Motion 15.0, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: React 19.3 `<ViewTransition>` and browser `document.startViewTransition()` add **0 KB** of third-party JS; Motion `<AnimatePresence>` adds spring/gesture physics at ~16 KB gzipped (`domAnimation`).

---

## 1. Concept Overview

When transitioning between views or routes, React developers have two fundamentally different tools:
1. **Motion `<AnimatePresence>`**: Keeps the outgoing React tree mounted while animating it out, then mounts or reveals the incoming tree using JS-driven springs and `layoutId`.
2. **The View Transitions API + React 19.3 `<ViewTransition>`**: The browser takes a **raster snapshot** of the old DOM, swaps the DOM synchronously inside a Transition, takes a snapshot of the new DOM, and cross-fades/morphs the two snapshots via CSS `::view-transition-*` pseudo-elements.

```text
Motion (<AnimatePresence>)               React 19.3 (<ViewTransition>)
──────────────────────────               ──────────────────────────────
Old Tree stays mounted during exit       Old DOM snapshotted -> replaced
JS springs, interruptible mid-flight     CSS pseudo-element cross-fade/morph
Works on all browsers                    Progressive enhancement (modern browsers)
```

In our layered architecture, **route/tab selection** lives in `model/` (or router), while `<AnimatePresence>` or `<ViewTransition>` lives strictly in `ui/`.

---

## 2. Key Mechanics & Architecture

### Motion `<AnimatePresence>`
- `mode="wait"`: Outgoing page finishes `exit` before incoming page mounts. Clean, but doubles perceived navigation latency if `exit` is slow.
- `mode="popLayout"`: Outgoing page pops out of flow immediately so incoming page enters concurrently.
- **Keying**: `<motion.div key={routeId}>` forces unmount/remount on route change.

### React 19.3 `<ViewTransition>` & Browser API
- React 19.3 ships stable `import { ViewTransition } from 'react'`.
- `<ViewTransition>` activates **only** when state updates inside `startTransition` (or Suspense/Actions), automatically calling `document.startViewTransition` and assigning unique `view-transition-name`s.
- Shared-element morphing across views works by giving both old and new `<ViewTransition name="hero-card">` the same `name`.

### Technical Characteristics Table

| Characteristic | Motion (`<AnimatePresence>`) | React `<ViewTransition>` |
| :--- | :--- | :--- |
| **Execution Phase** | React unmount delayed until JS `frameloop` exit completes | Browser snapshots old/new DOM around `startTransition` commit |
| **Batching Semantics** | Driven by React state or router `location.pathname` | Requires `startTransition()` / Suspense / Action update |
| **StrictMode Behavior** | Double-mount runs `initial` -> `animate` cleanly | Double-render skips duplicate browser transitions gracefully |
| **React Compiler Impact** | Auto-memoizes route wrapper `variants` and `transition` | Zero extra JS hooks; CSS handles interpolation |

---

## 3. Real-World Code Examples

### 3.1 Basic: React 19.3 `<ViewTransition>` Tab Switch

```tsx
// ui/NativeViewTransitionTabs.tsx
import { ViewTransition } from 'react';

export interface NativeViewTransitionTabsProps {
  activeTab: 'overview' | 'metrics';
  onSelectTab: (tab: 'overview' | 'metrics') => void;
}

export function NativeViewTransitionTabs({ activeTab, onSelectTab }: NativeViewTransitionTabsProps) {
  return (
    <div>
      <div role="tablist" className="flex gap-2">
        <button type="button" role="tab" aria-selected={activeTab === 'overview'} onClick={() => onSelectTab('overview')}>
          Overview
        </button>
        <button type="button" role="tab" aria-selected={activeTab === 'metrics'} onClick={() => onSelectTab('metrics')}>
          Metrics
        </button>
      </div>
      <ViewTransition>
        {activeTab === 'overview' ? (
          <section key="overview" className="p-4">Overview content</section>
        ) : (
          <section key="metrics" className="p-4">Metrics content</section>
        )}
      </ViewTransition>
    </div>
  );
}
```

### 3.2 Realistic Layered Example: View-Model Calling `startTransition`

```ts
// model/useTabNavigationViewModel.ts
import { useState, useTransition } from 'react';

export type DashboardTab = 'overview' | 'metrics';

export function useTabNavigationViewModel(initial: DashboardTab = 'overview') {
  const [activeTab, setActiveTab] = useState<DashboardTab>(initial);
  const [isPending, startTransition] = useTransition();

  const selectTab = (next: DashboardTab) => {
    startTransition(() => {
      setActiveTab(next);
    });
  };

  return { activeTab, isPending, selectTab };
}
```

### 3.3 Motion `<AnimatePresence mode="wait">` Route Frame

```tsx
// ui/MotionPageFrame.tsx
import type { ReactNode } from 'react';
import { AnimatePresence, motion, useReducedMotion } from 'motion/react';

export interface MotionPageFrameProps {
  routeKey: string;
  children: ReactNode;
}

export function MotionPageFrame({ routeKey, children }: MotionPageFrameProps) {
  const reduced = useReducedMotion();

  return (
    <AnimatePresence mode="wait">
      <motion.main
        key={routeKey}
        initial={reduced ? { opacity: 0 } : { opacity: 0, y: 8 }}
        animate={reduced ? { opacity: 1 } : { opacity: 1, y: 0 }}
        exit={reduced ? { opacity: 0 } : { opacity: 0, y: -8 }}
        transition={{ duration: 0.18, ease: 'easeOut' }}
      >
        {children}
      </motion.main>
    </AnimatePresence>
  );
}
```

### 3.4 Edge Case: Shared Element Hero Morph with `<ViewTransition name="hero">`

```tsx
// ui/HeroDetailView.tsx
import { ViewTransition } from 'react';

export function HeroCard({ id, title, expanded }: { id: string; title: string; expanded: boolean }) {
  return (
    <ViewTransition name={`card-${id}`}>
      <article className={expanded ? 'p-8 bg-slate-900 text-white' : 'p-4 bg-slate-100'}>
        <h2>{title}</h2>
      </article>
    </ViewTransition>
  );
}
```

### 3.5 Failure Mode & Fix: Updating State Without `startTransition`

- **Failure**: Calling `setActiveTab('metrics')` synchronously outside `startTransition` with `<ViewTransition>`—no browser view transition runs!
- **Fix**: Wrap the state update in `startTransition(() => setActiveTab('metrics'))` in `model/`, or use a router (React Router v8 `viewTransition` prop / TanStack Router) that wraps navigation in `startTransition`.

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Updating state outside `startTransition` for `<ViewTransition>` | React only triggers View Transitions for Transition updates | Wrap navigation state updates in `startTransition` in `model/` |
| Duplicate `view-transition-name`s visible simultaneously | Browser aborts the entire view transition if two elements share a name | Use unique names like `` `card-${id}` `` |
| Long `AnimatePresence mode="wait"` exits (500ms+) | Blocks incoming route from mounting, making navigation feel sluggish | Keep page exits ≤ 150ms or use `mode="popLayout"` |
| Mixing `<ViewTransition>` and Motion `layoutId` on the same element | Both fight over transform/opacity snapshots | Pick one mechanism per transition boundary |
| Calling `document.startViewTransition` inside `ui/` event handlers | Leaks imperative DOM APIs into presentational components | Use `<ViewTransition>` in `ui/` + `startTransition` in `model/` |
| Blocking user clicks during `::view-transition` | Default pseudo-elements can intercept pointer events | Set `pointer-events: none` on `::view-transition` in CSS |

---

## 5. React Internals: Beneath the Abstraction

When a Transition commits inside `<ViewTransition>`, React pauses before mutating the DOM, calls `document.startViewTransition()`, captures the old screenshot, applies the Fiber DOM mutations inside the callback, and lets the browser's compositor cross-fade `::view-transition-old(name)` and `::view-transition-new(name)`. By contrast, Motion `<AnimatePresence>` intercepts child removal during reconciliation, clones or retains the outgoing Fiber subtree in state until its JS `frameloop` resolves, and only then lets React unmount it.

---

## 6. Performance, Bundling & React Compiler

- **Zero-JS Overhead**: `<ViewTransition>` uses native browser compositor layers, ideal for MPA/SPA route cross-fades on low-end mobile devices.
- **Interruptibility**: Motion `<AnimatePresence>` wins when users rapidly tap back/forward mid-transition or drag-to-dismiss a page—springs reverse velocity smoothly, whereas browser view transitions cancel or snap.
- **Router integration**: React Router v8 (`<Link viewTransition>`) and TanStack Router expose declarative flags that wrap route transitions automatically.

---

## 7. Accessibility (a11y) & Usability

- Always include a `@media (prefers-reduced-motion: reduce)` CSS rule for `::view-transition-group(*)`, `::view-transition-old(*)`, and `::view-transition-new(*)` setting `animation: none !important` (or a gentle short opacity fade).
- Manage focus on route changes in `model/` / router (moving focus to the main heading or skip-link target) because neither `<AnimatePresence>` nor `<ViewTransition>` moves keyboard focus automatically.

---

## 8. Testing & Verification Patterns

Test `useTabNavigationViewModel` with `renderHook` (verifying `activeTab` updates inside `startTransition`), and test `ui/MotionPageFrame.tsx` with `MotionGlobalConfig.skipAnimations = true`:

```tsx
// ui/MotionPageFrame.test.tsx
import { describe, expect, it } from 'vitest';
import { render, screen } from '@testing-library/react';
import { MotionGlobalConfig } from 'motion/react';
import { MotionPageFrame } from './MotionPageFrame';

describe('MotionPageFrame', () => {
  it('renders current route children', () => {
    MotionGlobalConfig.skipAnimations = true;
    render(<MotionPageFrame routeKey="/home">Home</MotionPageFrame>);
    expect(screen.getByRole('main')).toHaveTextContent('Home');
    MotionGlobalConfig.skipAnimations = false;
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Motion `<AnimatePresence>` only; no `startTransition` | Wrap routes in `AnimatePresence` keyed by `location.pathname` |
| **React 18** | `startTransition` introduced; manual `document.startViewTransition` wrappers | Needed `flushSync` workarounds inside `startViewTransition` |
| **React 19.3** | Stable `<ViewTransition>` built into `react` | Replace manual `flushSync` + `document.startViewTransition` with `<ViewTransition>` + `startTransition` |

---

## 10. Security & Hardening

- **No untrusted `view-transition-name` injection**: Derive `name` strictly from sanitized IDs (`card-${safeId}`)—never from raw URL query strings.
- **Route guards**: Ensure auth/permission redirects happen in `model/` or router loaders **before** rendering sensitive route content inside `<AnimatePresence>` so outgoing/incoming snapshots never flash unauthorized data.

---

## 11. Real-World Case Study

An e-commerce storefront uses **both** tools in harmony:
- **Route & PDP hero morphs**: React 19.3 `<ViewTransition name={\`product-${id}\`}>` with React Router v8 `viewTransition` gives 0 KB native cross-fades from grid to product detail page.
- **Cart drawer & swipeable filter sheets**: Motion `<AnimatePresence>` + spring physics handles interruptible, gesture-driven overlays where native view transitions cannot track finger velocity.

---

## 12. Interview Q&A

<details>
<summary>1. What is the fundamental difference between Motion <code>AnimatePresence</code> and the View Transitions API?</summary>

`AnimatePresence` keeps the actual outgoing React DOM mounted while JS animates it out; the View Transitions API takes a raster screenshot of the old DOM, swaps the DOM immediately, and animates CSS pseudo-element snapshots on the compositor.

</details>

<details>
<summary>2. Why does React 19.3 <code>&lt;ViewTransition&gt;</code> require <code>startTransition</code>?</summary>

Synchronous state updates must paint immediately, whereas `startTransition` gives React a concurrent scheduling boundary where it can coordinate snapshotting the old DOM, committing the new DOM, and starting the browser transition.

</details>

<details>
<summary>3. When should you prefer Motion over <code>&lt;ViewTransition&gt;</code>?</summary>

When you need spring physics, gesture-driven interruptibility (drag-to-dismiss), or interactive animations that respond to pointer velocity mid-flight.

</details>

<details>
<summary>4. What happens if two visible elements share the same <code>view-transition-name</code>?</summary>

The browser detects a duplicate transition name and immediately aborts the entire view transition, falling back to an instant swap.

</details>

<details>
<summary>5. What is the trade-off of <code>AnimatePresence mode="wait"</code> for page transitions?</summary>

It prevents layout overlap by waiting for the old page to finish exiting before mounting the new page, but it adds the exit duration to navigation latency. Keep exits short (100–150 ms) or use `popLayout`.

</details>

<details>
<summary>6. How do you make <code>&lt;ViewTransition&gt;</code> respect <code>prefers-reduced-motion</code>?</summary>

Add a `@media (prefers-reduced-motion: reduce)` CSS rule targeting `::view-transition-group(*)`, `::view-transition-old(*)`, and `::view-transition-new(*)` to disable or shorten animations.

</details>

<details>
<summary>7. Can you test <code>&lt;ViewTransition&gt;</code> in jsdom?</summary>

`jsdom` does not implement `document.startViewTransition` or CSS `::view-transition` pseudo-elements. React gracefully renders the children without crashing in jsdom, and you verify the actual visual transition in Playwright (Chromium).

</details>

<details>
<summary>8. Where should <code>startTransition</code> live in our layered architecture?</summary>

Inside `model/` (e.g., `useTabNavigationViewModel`), never inside `ui/`. `ui/` simply calls `onSelectTab('metrics')` and renders `<ViewTransition>`.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Wrap a Tab Switcher in React 19.3 <code>&lt;ViewTransition&gt;</code></summary>

Create `ui/TabPanel.tsx` using `<ViewTransition>` and a `model/` hook calling `startTransition`.

```tsx
import { ViewTransition } from 'react';

export function TabPanel({ tab }: { tab: 'a' | 'b' }) {
  return (
    <ViewTransition>
      {tab === 'a' ? <div key="a">Tab A</div> : <div key="b">Tab B</div>}
    </ViewTransition>
  );
}
```

</details>

<details>
<summary>Exercise 2 (Easy): Add Reduced-Motion CSS for View Transitions</summary>

Write the global CSS snippet that disables view transition animations when `prefers-reduced-motion: reduce` is active.

```css
@media (prefers-reduced-motion: reduce) {
  ::view-transition-group(*),
  ::view-transition-old(*),
  ::view-transition-new(*) {
    animation: none !important;
  }
}
```

</details>

<details>
<summary>Exercise 3 (Medium): Build a Fast <code>AnimatePresence mode="wait"</code> Route Wrapper</summary>

Create `ui/RouteFrame.tsx` with a 150ms fade/slide and `useReducedMotion()` support.

```tsx
import type { ReactNode } from 'react';
import { AnimatePresence, motion, useReducedMotion } from 'motion/react';

export function RouteFrame({ path, children }: { path: string; children: ReactNode }) {
  const reduced = useReducedMotion();
  return (
    <AnimatePresence mode="wait">
      <motion.div
        key={path}
        initial={{ opacity: 0 }}
        animate={{ opacity: 1 }}
        exit={{ opacity: 0 }}
        transition={{ duration: reduced ? 0 : 0.15 }}
      >
        {children}
      </motion.div>
    </AnimatePresence>
  );
}
```

</details>

<details>
<summary>Exercise 4 (Medium): Unique <code>view-transition-name</code> Helper in <code>domain/</code></summary>

Write a pure helper `toTransitionName(prefix: string, id: string): string` that strips unsafe characters so CSS `view-transition-name` is always valid.

```ts
export function toTransitionName(prefix: string, id: string): string {
  const safeId = id.replace(/[^a-zA-Z0-9_-]/g, '-');
  return `${prefix}-${safeId}`;
}
```

</details>

<details>
<summary>Exercise 5 (Hard): Combine <code>useTransition</code> Pending Indicator with <code>&lt;ViewTransition&gt;</code></summary>

Expose `isPending` from `model/useViewModel.ts` so `ui/` dims the current tab slightly while an async route/tab transition prepares, then morphs via `<ViewTransition>`.

```ts
import { useState, useTransition } from 'react';

export function usePendingTab(initial: string) {
  const [tab, setTab] = useState(initial);
  const [isPending, startTransition] = useTransition();
  const navigate = (next: string) => startTransition(() => setTab(next));
  return { tab, isPending, navigate };
}
```

</details>

<details>
<summary>Exercise 6 (Hard): Avoid Pointer Blocking During View Transitions</summary>

Write the CSS rule that prevents `::view-transition` pseudo-elements from swallowing rapid clicks during a transition.

```css
::view-transition {
  pointer-events: none;
}
```

</details>

---

**Navigation:** [← Previous: 11 Reorder & Lists](./11-reorder-and-lists.md) | [Module Index](./README.md) | [Next: 13 Performance, GPU & Layout Thrash →](./13-performance-gpu-and-layout-thrash.md)
