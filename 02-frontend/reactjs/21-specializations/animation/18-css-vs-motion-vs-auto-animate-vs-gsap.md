# CSS vs. Motion vs. Auto-Animate vs. GSAP (Choosing the Right Tool)

- **Topic**: `21-specializations/animation`
- **React version**: React 19.3+ (Native CSS, `<ViewTransition>`, Motion v15 `motion/react`, `@formkit/auto-animate`, GSAP)
- **Tested with**: React 19.3, Motion 15.0, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Native CSS & React `<ViewTransition>` add **0 KB** JS; `@formkit/auto-animate` adds ~3 KB; Motion `LazyMotion` (`domAnimation`) adds ~16 KB; GSAP core adds ~23 KB+.

---

## 1. Concept Overview

Before reaching for a JavaScript animation library, check what the browser can do natively. **Native CSS transitions and `@keyframes`** run on the compositor, cost 0 KB of JS, never re-render React, and are interruptible by default. Yet CSS hits real limits with unmount (`AnimatePresence`), spring physics, shared-element `layoutId`, gestures, and complex multi-track timelines.

This note consolidates native CSS fundamentals with a practical **decision matrix** across the five modern React animation tools:

```text
Simple hover/focus/fade?           ──▶ Native CSS / Tailwind (0 KB)
Simple list add/remove/sort?       ──▶ @formkit/auto-animate (~3 KB) or Motion layout
Route/hero snapshot cross-fade?    ──▶ React 19.3 <ViewTransition> (0 KB)
Springs, gestures, exit, layoutId? ──▶ Motion v15 (motion/react, ~16–34 KB)
Complex marketing/SVG timelines?   ──▶ GSAP (~23 KB+ with ScrollTrigger)
```

Regardless of which engine you pick, **all animation code stays strictly in `ui/`** so `domain/`, `api/`, `state/`, and `model/` remain 100% engine-agnostic.

---

## 2. Key Mechanics & Architecture

### Native CSS & Modern CSS (`@starting-style`, `grid-template-rows`)
- **Transitions**: `transition: transform 150ms ease-out, opacity 150ms ease-out;` — avoid `transition: all`, which animates unintended layout properties. Transitions are naturally **interruptible**.
- **`@keyframes`**: Great for spinners or staggered entrances (`fill-mode: both`). Keyframes run on element mount or class addition; to replay on data change, change `key`.
- **Animating `height: auto` in CSS**: Use the grid-row trick (`grid-template-rows: 0fr` -> `1fr` on `data-open="true"` with `.inner { overflow: hidden }`).
- **Modern CSS `@starting-style` + `allow-discrete`**: Allows plain CSS transitions on mount and `display: none` exits (always provide graceful fallbacks for older browsers).

### Tool Comparison Matrix

| Tool | Bundle (gzip) | Strengths | Weaknesses | Best Fit |
| :--- | :---: | :--- | :--- | :--- |
| **CSS / Tailwind** | **0 KB** | Compositor-fast, interruptible transitions, zero JS | Unmount (`exit`) is manual; no real springs or gestures | Buttons, hover/focus, `data-state` Radix/shadcn panels |
| **React `<ViewTransition>`** | **0 KB** | Native browser snapshot cross-fades & hero morphs | Not interruptible mid-flight; requires `startTransition` | Route transitions, tab switches, grid-to-detail morphs |
| **`@formkit/auto-animate`** | **~3 KB** | Single `useAutoAnimate()` ref for automatic list/accordion FLIP | Limited customization; no gesture/scroll/spring control | Quick admin tables, simple todo lists, accordions |
| **Motion v15 (`motion/react`)** | **16–34 KB** | Declarative React API, `AnimatePresence`, springs, `layoutId`, `drag`, `Reorder` | Larger bundle than CSS/Auto-Animate (mitigate with `LazyMotion`) | Interactive product UI, drawers, gestures, SaaS apps |
| **GSAP** | **23 KB+** | Imperative precision timelines, `ScrollTrigger`, `MorphSVG`, Flip | Imperative ref-heavy (`useGSAP` cleanup needed in React) | Award-site hero storytelling, complex scrubbed timelines |

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | CSS runs in browser compositor/style engine; Motion & GSAP run in `requestAnimationFrame`. |
| **Batching Semantics** | CSS reacts to class/attribute commits; Motion & GSAP batch DOM writes outside React renders. |
| **StrictMode Behavior** | CSS is stateless; Motion handles StrictMode natively; GSAP requires `gsap.context()` / `useGSAP()` cleanup. |
| **React Compiler Impact** | Compiler optimizes React prop passing into `ui/` regardless of which animation engine `ui/` uses. |

---

## 3. Real-World Code Examples

### 3.1 Basic: Native CSS Grid Accordion (0 KB JS)

```css
/* ui/collapsible.css */
.collapsible {
  display: grid;
  grid-template-rows: 0fr;
  transition: grid-template-rows 220ms cubic-bezier(0.16, 1, 0.3, 1);
}
.collapsible[data-open='true'] {
  grid-template-rows: 1fr;
}
.collapsible-inner {
  overflow: hidden;
}
@media (prefers-reduced-motion: reduce) {
  .collapsible {
    transition: none;
  }
}
```

```tsx
// ui/CssAccordion.tsx
export function CssAccordion({ isOpen, title, onToggle, children }: {
  isOpen: boolean;
  title: string;
  onToggle: () => void;
  children: React.ReactNode;
}) {
  return (
    <div className="border rounded">
      <button type="button" aria-expanded={isOpen} onClick={onToggle} className="w-full p-3 text-left">
        {title}
      </button>
      <div className="collapsible" data-open={isOpen} inert={!isOpen}>
        <div className="collapsible-inner px-3 pb-3">{children}</div>
      </div>
    </div>
  );
}
```

### 3.2 Realistic: Swapping Engines Behind a Pure `ui/` Boundary

Because `model/` only outputs `{ isOpen, items, onRemove }`, you can start with CSS or `@formkit/auto-animate` and upgrade `ui/` to Motion v15 later without touching `domain/`, `api/`, or `model/`:

```tsx
// ui/MotionItemList.tsx (Swappable UI layer)
import { AnimatePresence, motion } from 'motion/react';

export function MotionItemList({ items, onRemove }: {
  items: readonly { id: string; label: string }[];
  onRemove: (id: string) => void;
}) {
  return (
    <ul className="space-y-2">
      <AnimatePresence mode="popLayout">
        {items.map((item) => (
          <motion.li
            key={item.id}
            layout
            initial={{ opacity: 0, y: 8 }}
            animate={{ opacity: 1, y: 0 }}
            exit={{ opacity: 0, scale: 0.95 }}
            className="flex justify-between rounded border p-2"
          >
            <span>{item.label}</span>
            <button type="button" onClick={() => onRemove(item.id)}>Remove</button>
          </motion.li>
        ))}
      </AnimatePresence>
    </ul>
  );
}
```

### 3.3 Edge Case: Modern CSS `@starting-style` + `allow-discrete`

```css
.popover {
  opacity: 1;
  transform: scale(1);
  transition: opacity 180ms ease, transform 180ms ease, display 180ms allow-discrete;
}
@starting-style {
  .popover {
    opacity: 0;
    transform: scale(0.96);
  }
}
.popover[hidden] {
  opacity: 0;
  transform: scale(0.96);
  display: none;
}
```

### 3.4 Failure Mode & Fix: GSAP Memory Leaks in React StrictMode

- **Failure**: Calling `gsap.to('.box', { x: 100 })` inside a raw `useEffect` without cleanup leaves orphaned tweens running in React 19 StrictMode.
- **Fix**: Always wrap GSAP calls in `gsap.context(() => { ... }, containerRef)` and return `() => ctx.revert()` (or use `@gsap/react`'s `useGSAP()` hook) inside `ui/`.

### 3.5 Modern React 19: `motion/react` + CSS Tokens Together

Use CSS custom properties (`--duration-fast: 150ms`) and Tailwind `motion-reduce:transition-none` for micro-interactions (hover, focus rings), and reserve `motion/react` for presence, springs, and gestures.

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Using `transition: all` in CSS | Animates unintended layout properties (`width`, `padding`) | Name properties explicitly: `transition: transform 150ms, opacity 150ms` |
| Installing Motion or GSAP just for button hover colors | Unnecessary JS bundle weight | Use CSS transitions or Tailwind `transition-colors` |
| Mixing GSAP imperative tweens and Motion on the same DOM node | Both fight over inline `style.transform` | Pick one engine per element |
| Leaving closed CSS `data-open="false"` panels focusable | `opacity: 0` or `0fr` doesn't block keyboard Tab | Add `inert={!isOpen}` in React 19 |
| Missing `fill-mode: both` on `@keyframes` entrances | Element flashes visible before delay or snaps back after end | Use `animation: fade-in 250ms ease-out both` |
| Expecting a CSS `@keyframes` animation to replay on re-render | Keyframes only trigger on mount or class change | Change `key` or toggle a class |

---

## 5. React Internals: Beneath the Abstraction

- **CSS**: React commits a class/attribute change (`data-open="true"`), and the browser's style/compositor engine handles 100% of interpolation off the main thread.
- **Motion**: Declarative React components attach visual elements to `frameloop`.
- **GSAP**: Imperative timeline engine attached via `ref` in `useLayoutEffect`/`useGSAP`, requiring explicit `.revert()` on unmount.

---

## 6. Performance, Bundling & React Compiler

- **Layered bundle budget**: Start every component with 0 KB CSS/Tailwind. Add `<LazyMotion features={domAnimation}>` (~16 KB) when you need `AnimatePresence` or springs, and `domMax` (~28 KB) only for `layout`/`drag`.
- **GSAP licensing & plugins**: Core GSAP is free; verify commercial licensing terms if using Club GSAP plugins (`MorphSVG`, `SplitText`).

---

## 7. Accessibility (a11y) & Usability

- **CSS**: `@media (prefers-reduced-motion: reduce)` and Tailwind `motion-safe:` / `motion-reduce:`.
- **Motion**: `<MotionConfig reducedMotion="user">` + `useReducedMotion()`.
- **GSAP**: `gsap.matchMedia().add('(prefers-reduced-motion: reduce)', () => { ... })`.

---

## 8. Testing & Verification Patterns

Because all engines stay inside `ui/`, your `domain/` and `model/` Vitest suites never change when you swap CSS for Motion or Auto-Animate. Test `ui/` with `@testing-library/react` using semantic queries (`getByRole`, `aria-expanded`, `toHaveAttribute('data-open', 'true')`).

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| Era | Dominant Pattern | Modern 2026 Baseline |
| :--- | :--- | :--- |
| **React 17** | `framer-motion` v4–6, `react-transition-group` | Replaced by `motion/react` v15 & native CSS `@starting-style` |
| **React 18** | `framer-motion` v10–11, manual `document.startViewTransition` | `motion/react` v15 + React 19.3 `<ViewTransition>` |
| **React 19.3** | Native `inert`, `<ViewTransition>`, `motion/react` v15, Tailwind v4 | Use CSS for micro-UI, `<ViewTransition>` for routes, Motion for interactive UI |

---

## 10. Security & Hardening

- **Avoid CSS injection via untrusted inline styles**: Never pass raw user strings into `style={{ animationName: userInput }}` or `dangerouslySetInnerHTML` `<style>` tags.

---

## 11. Real-World Case Study

A SaaS product team audited their bundle and found GSAP + Framer Motion both installed for overlapping tasks:
1. Replaced simple hover/accordion CSS with Tailwind `transition-transform` and `grid-template-rows: 0fr -> 1fr` (0 KB).
2. Standardized interactive modals, toasts, and `Reorder` lists on `motion/react` v15 (`LazyMotion`).
3. Used React 19.3 `<ViewTransition>` for route cross-fades.
Result: **-38 KB gzipped** removed from the main bundle with cleaner, consistent motion tokens.

---

## 12. Interview Q&A

<details>
<summary>1. When should you choose plain CSS over Motion v15?</summary>

Choose CSS for hover/focus micro-interactions, simple state transitions (`data-state="open"`), and spinners where you don't need unmount exit orchestration, spring physics, or drag gestures.

</details>

<details>
<summary>2. Why is <code>transition: all</code> considered an anti-pattern?</summary>

It tells the browser to animate *every* animatable CSS property that changes—including expensive layout properties like `width`, `padding`, or `font-size`—instead of only `transform` and `opacity`.

</details>

<details>
<summary>3. How do you animate <code>height: auto</code> in pure CSS without JavaScript?</summary>

Use CSS Grid: transition `grid-template-rows` from `0fr` to `1fr` on the wrapper and set `overflow: hidden` on the inner child.

</details>

<details>
<summary>4. When is <code>@formkit/auto-animate</code> a good fit?</summary>

When you want a ~3 KB zero-config drop-in (`useAutoAnimate()`) for simple list additions, removals, or sorting without needing custom springs, gestures, or exit orchestration control.

</details>

<details>
<summary>5. When does GSAP outperform Motion v15?</summary>

For complex, multi-track imperative timelines, precision scroll-scrubbed storytelling (`ScrollTrigger`), or SVG shape morphing sequences on marketing/editorial pages.

</details>

<details>
<summary>6. What problem does CSS <code>@starting-style</code> solve?</summary>

Historically, CSS transitions could not run on initial element mount or when toggling `display: none`. `@starting-style` defines the initial "from" state on insertion, and `transition-behavior: allow-discrete` delays `display: none` until exit finishes.

</details>

<details>
<summary>7. Why should GSAP always use <code>gsap.context()</code> or <code>useGSAP()</code> in React?</summary>

React 19 StrictMode mounts, unmounts, and remounts effects in development. `gsap.context().revert()` cleanly kills and reverts all tweens and ScrollTriggers on unmount.

</details>

<details>
<summary>8. How does our layered architecture make switching animation libraries painless?</summary>

`domain/`, `api/`, `state/`, and `model/` never import CSS classes, Motion, or GSAP—only semantic state (`isOpen`, `phase`). Swapping CSS for Motion happens strictly inside `ui/`.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Replace <code>transition: all</code> with Explicit Properties</summary>

Fix `.btn { transition: all 200ms ease; }` to only transition `transform` and `background-color`.

```css
.btn {
  transition: transform 150ms ease-out, background-color 150ms ease-out;
}
```

</details>

<details>
<summary>Exercise 2 (Easy): Add <code>motion-reduce:</code> to a Tailwind Spinner</summary>

Ensure a Tailwind `animate-spin` icon stops spinning for reduced-motion users.

```tsx
export function SafeSpinner() {
  return <span className="inline-block h-4 w-4 rounded-full border-2 border-current border-t-transparent animate-spin motion-reduce:animate-none" role="status" aria-label="Loading" />;
}
```

</details>

<details>
<summary>Exercise 3 (Medium): CSS Grid <code>0fr</code> to <code>1fr</code> Collapsible</summary>

Build a pure CSS collapsible component with `inert={!isOpen}` and `aria-expanded={isOpen}`.

```tsx
export function GridCollapse({ isOpen, children }: { isOpen: boolean; children: React.ReactNode }) {
  return (
    <div
      data-open={isOpen}
      inert={!isOpen}
      className="grid transition-[grid-template-rows] duration-200 data-[open=true]:grid-rows-[1fr] grid-rows-[0fr] motion-reduce:transition-none"
    >
      <div className="overflow-hidden">{children}</div>
    </div>
  );
}
```

</details>

<details>
<summary>Exercise 4 (Medium): Replay a CSS Keyframe Animation on Data Change</summary>

Force a CSS `@keyframes` pulse to replay whenever `notificationId` changes without extra JS state.

```tsx
export function PulseBadge({ notificationId, count }: { notificationId: string; count: number }) {
  return (
    <span key={notificationId} className="inline-block animate-pulse rounded bg-red-600 px-2 text-white">
      {count}
    </span>
  );
}
```

</details>

<details>
<summary>Exercise 5 (Hard): Safe GSAP Cleanup Pattern in <code>ui/</code></summary>

Write a `ui/` component using `gsap.context()` inside `useLayoutEffect` with proper `ctx.revert()` cleanup.

```tsx
import { useLayoutEffect, useRef } from 'react';
import gsap from 'gsap';

export function GsapBanner({ title }: { title: string }) {
  const rootRef = useRef<HTMLDivElement>(null);

  useLayoutEffect(() => {
    const ctx = gsap.context(() => {
      gsap.from('.banner-title', { y: 16, opacity: 0, duration: 0.35 });
    }, rootRef);
    return () => ctx.revert();
  }, []);

  return (
    <div ref={rootRef}>
      <h2 className="banner-title">{title}</h2>
    </div>
  );
}
```

</details>

<details>
<summary>Exercise 6 (Hard): Architecture Decision Justification</summary>

Given a dashboard with: (1) hover tooltips, (2) a drag-to-reorder priority list, and (3) route cross-fades, assign the optimal tool for each and explain why.

```text
1. Hover tooltips: Native CSS / Tailwind (0 KB, compositor opacity/transform, interruptible).
2. Drag-to-reorder priority list: Motion v15 Reorder + keyboard controls (spring sibling displacement + presence).
3. Route cross-fades: React 19.3 <ViewTransition> + startTransition (0 KB browser snapshot cross-fade).
```

</details>

---

**Navigation:** [← Previous: 17 Testing Animations](./17-testing-animations.md) | [Module Index](./README.md) | [Next: —](./README.md)
