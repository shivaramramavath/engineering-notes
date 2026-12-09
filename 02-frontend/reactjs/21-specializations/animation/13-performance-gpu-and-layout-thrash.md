# Performance, GPU Compositing & Layout Thrash

- **Topic**: `21-specializations/animation`
- **React version**: React 19.3+ (Motion v15 `motion/react`)
- **Tested with**: React 19.3, Motion 15.0, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: `<LazyMotion features={domAnimation} strict>` + `<m.div>` cuts Motion's initial bundle from ~34 KB to ~16 KB gzipped; React Compiler 1.0 eliminates manual `useMemo` around `variants` and `transition` props.

---

## 1. Concept Overview

Smooth 60–120 fps animation is less about CPU speed and more about **avoiding unnecessary pipeline stages**. Every browser frame flows through four stages:

```text
JavaScript / Style ──▶ Layout (Geometry) ──▶ Paint (Pixels) ──▶ Composite (GPU Layers)
     (React)           (width, top)          (color, shadow)     (transform, opacity)
```

Animating **`transform`** (`x`, `y`, `scale`, `rotate`) and **`opacity`** skips Layout and Paint entirely, running on the **GPU compositor thread**. Animating `width`, `height`, `top`, `left`, or `margin` forces **Layout + Paint** on every frame, causing jank and battery drain.

In our layered architecture:
- **`domain/`** and **`model/`** stay out of per-frame loops (zero `requestAnimationFrame` state updates).
- **`ui/`** uses GPU-friendly `motion/react` props, `MotionValue`s, and `<LazyMotion>` for minimal bundle size.

---

## 2. Key Mechanics & Architecture

- **Compositor-only properties**: `x`, `y`, `scale`, `rotate`, `opacity`. Motion maps `x`/`y`/`scale`/`rotate` to CSS `transform` (hardware-accelerated).
- **Layout thrash**: Interleaving DOM reads (`getBoundingClientRect()`, `offsetHeight`) with DOM writes (`element.style.height = ...`) inside a loop forces synchronous layout recalculations ("forced reflow"). Motion's `layout` engine batches all reads before writes inside its `frameloop`.
- **`will-change` discipline**: `will-change: transform` promotes an element to its own GPU texture layer. Leaving it on hundreds of idle elements consumes massive GPU memory and can crash mobile tabs. Motion automatically applies `will-change` only while an animation is active and cleans it up afterward.
- **`LazyMotion` + `m`**: Import `m` instead of `motion` in `ui/` and wrap the app root in `<LazyMotion features={domAnimation} strict>` (or `domMax` if using `layout` or `drag`). `strict` throws in dev if someone accidentally imports full `motion`.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Motion's `frameloop` batches DOM reads (`measure`) before writes (`render`) inside `requestAnimationFrame`. |
| **Batching Semantics** | `MotionValue` updates mutate `style.transform` directly without triggering React state updates or re-renders. |
| **StrictMode Behavior** | Double-effect invocation in dev does not leak `frameloop` subscriptions when using `motion/react` hooks. |
| **React Compiler Impact** | Auto-memoizes `variants`, `transition`, and `style` objects so parent re-renders don't re-trigger Motion prop diffs. |

---

## 3. Real-World Code Examples

### 3.1 Basic: `<LazyMotion>` + `<m.div>` Bundle-Optimized Card

```tsx
// ui/OptimizedDrawer.tsx
import { LazyMotion, domAnimation, m } from 'motion/react';

export interface OptimizedDrawerProps {
  isOpen: boolean;
  onClose: () => void;
}

export function OptimizedDrawer({ isOpen, onClose }: OptimizedDrawerProps) {
  return (
    <LazyMotion features={domAnimation} strict>
      <m.aside
        initial={false}
        animate={{ x: isOpen ? 0 : '100%', opacity: isOpen ? 1 : 0 }}
        transition={{ type: 'spring', stiffness: 320, damping: 32 }}
        className="fixed inset-y-0 right-0 w-80 bg-white shadow-xl"
      >
        <button type="button" onClick={onClose}>Close</button>
      </m.aside>
    </LazyMotion>
  );
}
```

### 3.2 Realistic Layered Example: High-Frequency Progress Bar via `MotionValue`

```ts
// domain/scrollMetrics.ts (Pure TypeScript)
export function formatScrollPercent(ratio: number): string {
  const clamped = Math.min(1, Math.max(0, ratio));
  return `${Math.round(clamped * 100)}%`;
}
```

```tsx
// ui/CompositorProgressBar.tsx (Zero React re-renders per scroll frame)
import { m, useScroll, useSpring } from 'motion/react';

export function CompositorProgressBar() {
  const { scrollYProgress } = useScroll();
  const scaleX = useSpring(scrollYProgress, { stiffness: 200, damping: 30 });

  return (
    <m.div
      style={{ scaleX, transformOrigin: '0% 50%' }}
      className="fixed top-0 left-0 right-0 h-1 bg-blue-600"
      aria-hidden="true"
    />
  );
}
```

### 3.3 Edge Case: Avoiding `box-shadow` Paint Storms

Animating `boxShadow` directly forces **Paint** on every frame. Instead, render a pseudo-element or overlay `<m.div>` with the elevated shadow already painted and animate its **`opacity`** (`0 -> 1`) on hover.

### 3.4 Failure Mode & Fix: Animating `height` / `width` in a 50-Item Grid

- **Failure**: Animating `animate={{ height: expanded ? 240 : 60 }}` on 50 cards triggers 50 layout reflows per frame, dropping to <20 fps on mobile.
- **Fix**: Use `layout` (Motion's FLIP transform projection) or animate `scaleY` / `clipPath` on a compositor layer, and keep `height: "auto"` only for isolated single accordions.

### 3.5 Modern React 19: Performance Tracks & `React.Activity`

In React 19.2+, **Performance Tracks** in Chrome DevTools show exact React render vs browser layout/paint timings on the same timeline. Pair heavy offscreen animated panels with `<Activity mode={isOpen ? 'visible' : 'hidden'}>` so React preserves state while deprioritizing hidden renders.

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Calling `setState` on `onScroll` / `mousemove` for animations | Re-renders entire React subtree 60–120 times/sec | Use `useMotionValue` + `useTransform` in `ui/` |
| Animating `top`, `left`, `width`, `height`, `margin` | Forces browser **Layout + Paint** every frame | Animate `x`, `y`, `scale`, `rotate`, `opacity` |
| Leaving `will-change: transform` on 200+ list items | Exhausts GPU VRAM and causes layer explosion | Let Motion apply/remove `will-change` dynamically |
| Importing `motion` everywhere when only using basic fades | Pulls full `domMax` (~34 KB) into initial bundle | Use `<LazyMotion features={domAnimation} strict>` + `m` |
| Animating `backdrop-filter: blur()` over large scrolling areas | Heavy GPU shader pass on every frame | Limit blur radius/area or cross-fade static blurred layer |
| Reading `el.offsetHeight` inside `requestAnimationFrame` after writing `style` | Causes forced synchronous layout thrash | Batch all DOM reads before writes (or use Motion `layout`) |

---

## 5. React Internals: Beneath the Abstraction

Motion's `frameloop` is a four-step pipeline (`read -> update -> preRender -> render`) synchronized to `requestAnimationFrame`. When a `MotionValue` changes, it schedules a `render` step that writes `element.style.transform = "translateX(...) translateY(...)"` directly on the DOM node. React's Fiber scheduler, reconciler, and commit phase are **not invoked at all** during the animation's frames.

---

## 6. Performance, Bundling & React Compiler

- **Async feature loading**: `<LazyMotion features={() => import('./motionFeatures').then(r => r.default)}>` defers even the ~16 KB `domAnimation` runtime until after initial hydration.
- **React Compiler 1.0**: Automatically memoizes inline `animate={{ opacity: isOpen ? 1 : 0 }}` and `transition` objects, preventing React from allocating fresh objects on unrelated parent renders.
- **Verification**: Profile with Chrome DevTools Performance panel (enable **Paint flashing** and **Layout Shift Regions**) to confirm zero green paint flashes during `x`/`y`/`opacity` animations.

---

## 7. Accessibility (a11y) & Usability

- High-refresh-rate (`120Hz`) large-area parallax or zoom animations increase vestibular discomfort. Always pair `useScroll` transforms with `useReducedMotion()` to disable spatial movement when requested.
- Avoid `will-change` or `transform: translateZ(0)` hacks on text blocks that cause blurry subpixel font rendering on Windows/Linux displays.

---

## 8. Testing & Verification Patterns

```ts
// domain/scrollMetrics.test.ts
import { describe, expect, it } from 'vitest';
import { formatScrollPercent } from './scrollMetrics';

describe('formatScrollPercent', () => {
  it('clamps out-of-range scroll ratios', () => {
    expect(formatScrollPercent(-0.2)).toBe('0%');
    expect(formatScrollPercent(1.4)).toBe('100%');
  });
});
```

```text
Output:
 ✓ domain/scrollMetrics.test.ts (1 test) 2ms
```

For real frame-rate and layout-shift (CLS) verification, run Playwright with Chromium CDP `Performance.getMetrics` or trace recording on production builds (`vite build && vite preview`).

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React / Motion Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17 + Framer Motion 5** | `LazyMotion` introduced; manual `useMemo` needed for `variants` | Switch to `motion/react` `LazyMotion` |
| **React 18 + Framer Motion 11** | Concurrent `useTransition` keeps UI responsive during heavy mounts | Combine `useMotionValue` with `domAnimation` |
| **React 19.3 + Motion v15** | React Compiler 1.0 auto-memoizes animation objects; Performance Tracks in DevTools | Remove redundant `useMemo` around `variants`/`transition` |

---

## 10. Security & Hardening

- **DoS via unbounded staggered lists**: Rendering 5,000 `<motion.li>` items with `staggerChildren` can freeze the main thread. Cap animated list slices in `domain/` (e.g., animate only the first 20 visible items).
- **Resource exhaustion**: Never dynamically generate unbounded GPU layers (`will-change` or huge `filter: blur(...)`) from user-controlled counts.

---

## 11. Real-World Case Study

A financial dashboard suffered from 18 fps jank when opening its sidebar over a live data table:
1. Profiling revealed the sidebar animated `width: 0 -> 320px`, forcing the data table to reflow 60 times/sec.
2. Refactoring `ui/Sidebar.tsx` to animate `x: -320 -> 0` (compositor-only `transform`) with `<LazyMotion features={domAnimation}>` and keeping the table static lifted frame rate to a locked **60 fps** and trimmed initial JS by 18 KB gzipped.

---

## 12. Interview Q&A

<details>
<summary>1. Which CSS properties are compositor-only, and why do they matter?</summary>

`transform` (`translate`, `scale`, `rotate`) and `opacity` can be animated on the GPU compositor thread without triggering **Layout** (geometry recalculation) or **Paint** (rasterization), keeping animations smooth even when the main thread is busy.

</details>

<details>
<summary>2. What is layout thrashing, and how does Motion avoid it?</summary>

Layout thrashing happens when code alternates between reading layout properties (`offsetHeight`, `getBoundingClientRect`) and writing styles in the same frame, forcing synchronous reflows. Motion's `frameloop` batches all DOM reads in `read` before applying writes in `render`.

</details>

<details>
<summary>3. Why is <code>will-change: transform</code> dangerous when overused?</summary>

Each `will-change` element gets its own GPU texture buffer. Applying it permanently to hundreds of elements wastes GPU memory and can cause stuttering or tab crashes on mobile devices. Motion adds and removes `will-change` automatically only during active animations.

</details>

<details>
<summary>4. How does <code>&lt;LazyMotion features={domAnimation} strict&gt;</code> reduce bundle size?</summary>

It strips out heavy features like `layout` projection and `drag` gestures (~16 KB vs ~34 KB gzipped) when using `<m.div>`, and `strict` throws if any component accidentally imports the full `motion` object.

</details>

<details>
<summary>5. Why shouldn't you drive 60 fps scroll animations with React <code>useState</code>?</summary>

Updating React state on every scroll event triggers React reconciliation and virtual DOM diffing 60–120 times per second. Using `useScroll()` + `useTransform()` mutates `style.transform` via `MotionValue` with zero React re-renders.

</details>

<details>
<summary>6. How can you animate a card shadow smoothly without triggering Paint every frame?</summary>

Render a pseudo-element or child `<m.div>` with the final `box-shadow` already applied, and animate its `opacity` from `0` to `1` on hover.

</details>

<details>
<summary>7. How does React Compiler 1.0 help Motion performance?</summary>

React Compiler automatically memoizes object literals like `animate={{ opacity: 1 }}` and `transition={{ duration: 0.2 }}`, so parent re-renders pass stable references into `<motion.div>` without manual `useMemo`.

</details>

<details>
<summary>8. When should you use <code>domMax</code> instead of <code>domAnimation</code>?</summary>

Use `domMax` only when your feature tree uses `layout` / `layoutId` animations, `drag` gestures, or `Reorder`. Otherwise, `domAnimation` covers variants, `AnimatePresence`, hover/tap, and SVG paths at roughly half the bundle size.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Convert a Layout-Thrashing Width Animation to <code>scaleX</code></summary>

Rewrite a progress bar from `animate={{ width: `${pct}%` }}` to compositor-only `scaleX` with `transformOrigin: 'left'`.

```tsx
import { m } from 'motion/react';

export function FastProgress({ ratio }: { ratio: number }) {
  return (
    <div className="h-2 w-full overflow-hidden bg-slate-200">
      <m.div
        className="h-full w-full bg-blue-600"
        style={{ transformOrigin: 'left' }}
        animate={{ scaleX: ratio }}
        transition={{ duration: 0.2 }}
      />
    </div>
  );
}
```

</details>

<details>
<summary>Exercise 2 (Easy): Enable <code>LazyMotion</code> with <code>strict</code> Mode</summary>

Wrap a component tree in `<LazyMotion features={domAnimation} strict>` and use `<m.button>` for a tap scale effect.

```tsx
import { LazyMotion, domAnimation, m } from 'motion/react';

export function StrictTapButton({ label, onClick }: { label: string; onClick: () => void }) {
  return (
    <LazyMotion features={domAnimation} strict>
      <m.button type="button" whileTap={{ scale: 0.96 }} onClick={onClick} className="rounded bg-slate-900 px-4 py-2 text-white">
        {label}
      </m.button>
    </LazyMotion>
  );
}
```

</details>

<details>
<summary>Exercise 3 (Medium): Zero-Paint Hover Shadow Using Overlay Opacity</summary>

Build a card that reveals an elevated shadow on hover by animating `opacity` of an overlay layer instead of `boxShadow`.

```tsx
import { m } from 'motion/react';

export function ShadowCard({ title }: { title: string }) {
  return (
    <m.div initial="rest" whileHover="hover" className="relative rounded-lg border bg-white p-4">
      <m.div
        variants={{ rest: { opacity: 0 }, hover: { opacity: 1 } }}
        transition={{ duration: 0.15 }}
        className="pointer-events-none absolute inset-0 rounded-lg shadow-xl"
        aria-hidden="true"
      />
      <span className="relative">{title}</span>
    </m.div>
  );
}
```

</details>

<details>
<summary>Exercise 4 (Medium): Cap Staggered List Animations in <code>domain/</code></summary>

Write a pure helper `shouldAnimateIndex(index: number, maxAnimated?: number): boolean` so lists over 20 items don't stagger thousands of nodes.

```ts
export function shouldAnimateIndex(index: number, maxAnimated = 20): boolean {
  return index >= 0 && index < maxAnimated;
}
```

</details>

<details>
<summary>Exercise 5 (Hard): Async-Loaded <code>LazyMotion</code> Feature Bundle</summary>

Configure `<LazyMotion>` to lazy-load `domAnimation` asynchronously so initial hydration does not block on animation JS.

```tsx
import type { ReactNode } from 'react';
import { LazyMotion } from 'motion/react';

const loadFeatures = () => import('motion/react').then((mod) => mod.domAnimation);

export function AsyncMotionProvider({ children }: { children: ReactNode }) {
  return (
    <LazyMotion features={loadFeatures} strict>
      {children}
    </LazyMotion>
  );
}
```

</details>

<details>
<summary>Exercise 6 (Hard): Scroll-Linked Parallax Header with Zero React Re-Renders</summary>

Use `useScroll` + `useTransform` on `y` and `opacity` to fade and shift a hero header without `useState`.

```tsx
import { m, useScroll, useTransform } from 'motion/react';

export function ParallaxHero({ title }: { title: string }) {
  const { scrollY } = useScroll();
  const y = useTransform(scrollY, [0, 300], [0, 60]);
  const opacity = useTransform(scrollY, [0, 250], [1, 0]);

  return (
    <m.header style={{ y, opacity }} className="py-16 text-center">
      <h1 className="text-4xl font-bold">{title}</h1>
    </m.header>
  );
}
```

</details>

---

**Navigation:** [← Previous: 12 Page Transitions vs. the View Transitions API](./12-page-transitions-vs-the-view-transitions-api.md) | [Module Index](./README.md) | [Next: 14 Accessibility & Reduced Motion →](./14-accessibility-and-reduced-motion.md)
