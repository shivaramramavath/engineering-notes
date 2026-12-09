# Scroll-Linked Animation and `useInView`

- **Topic**: `21-specializations/animation`
- **React version**: React 19+
- **Tested with**: React 19.3, Motion 15.0.1, Vite 8.4, Vitest 5.1, TypeScript 5.9
- **Bundle / compiler notes**: `useScroll`, `useInView`, and `whileInView` are included in `motion/react` (`domAnimation` supports `whileInView`). Scroll-linked `MotionValue`s update DOM styles without triggering React re-renders.

---

## 1. Concept Overview

Scroll animations fall into two distinct categories:
1. **Scroll-triggered (reveal on entry)**: An element animates once (or each time) it enters the viewport, using **`whileInView`** or **`useInView(ref)`** (backed by `IntersectionObserver`).
2. **Scroll-linked (continuous scrub)**: A property (reading progress bar, parallax offset) is continuously driven by scroll position using **`useScroll()`**, which returns `MotionValue`s (`scrollYProgress`, `scrollY`, `scrollXProgress`, `scrollX`) that update directly on the DOM **without re-rendering React**.

```text
Scroll-Triggered (IntersectionObserver)     Scroll-Linked (useScroll MotionValue)
Element enters viewport ──▶ animate once    scrollYProgress (0..1) ──▶ useTransform ──▶ style={{ scaleX }}
```

In our layered architecture, **`ui/`** owns `useScroll`, `useInView`, and `whileInView` (or neutral `shared/dom-hooks` for generic intersection observers), while **`model/`** never subscribes to raw scroll pixel events.

---

## 2. Key Mechanics & Architecture

### `whileInView` & `viewport`
- `<motion.div initial={{ opacity: 0, y: 20 }} whileInView={{ opacity: 1, y: 0 }} viewport={{ once: true, amount: 0.25 }} />`
- `once: true` prevents elements from hiding and re-animating every time the user scrolls up and down.
- `amount`: `"some"`, `"all"`, or a fraction `0..1` of the element that must be visible before triggering.

### `useInView(ref, options)`
Returns a `boolean` (`true` when in view) for custom logic—such as triggering a stagger variant on a parent or pausing an off-screen animation.

### `useScroll(options)`
- **Page scroll**: `const { scrollYProgress } = useScroll()` (0 at top, 1 at bottom).
- **Target element scroll**: `useScroll({ target: ref, offset: ["start end", "end start"] })` tracks an element as it travels through the viewport.
- **Container scroll**: Pass `container: scrollContainerRef` when scrolling inside an `overflow: auto` box.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | `useInView` uses `IntersectionObserver` post-commit; `useScroll` attaches scroll/ScrollTimeline listeners in `useEffect` |
| **Batching Semantics** | `useScroll` writes to `MotionValue`s directly (zero React state updates per scroll tick) |
| **StrictMode Behavior** | Observer and scroll listeners clean up cleanly on unmount/remount |
| **React Compiler Impact** | `useScroll` / `useInView` options objects are memoized when pure |

---

## 3. Real-World Code Examples

### 3.1 Basic: Page Reading Progress Bar

```tsx
import { motion, useScroll } from "motion/react";

export function ReadingProgressBar() {
  const { scrollYProgress } = useScroll();

  return (
    <motion.div
      style={{ scaleX: scrollYProgress, transformOrigin: "0 50%" }}
      aria-hidden="true"
      className="fixed inset-x-0 top-0 z-50 h-1 bg-blue-600"
    />
  );
}
```

### 3.2 Realistic Layered Example: Reveal-on-Scroll Section with Reduced-Motion Guard

```tsx
// ui/RevealSection.tsx (UI ONLY: props in, events out)
import { motion, useReducedMotion } from "motion/react";

export function RevealSection({ title, children }: { title: string; children: React.ReactNode }) {
  const reduce = useReducedMotion();

  return (
    <motion.section
      initial={reduce ? { opacity: 0 } : { opacity: 0, y: 20 }}
      whileInView={{ opacity: 1, y: 0 }}
      viewport={{ once: true, amount: 0.2 }}
      transition={{ duration: 0.3, ease: "easeOut" }}
      className="py-8"
    >
      <h2 className="text-xl font-semibold">{title}</h2>
      {children}
    </motion.section>
  );
}
```

### 3.3 Edge Case: Element-Relative Parallax with `useScroll({ target })` + `useReducedMotion`

```tsx
import { useRef } from "react";
import { motion, useReducedMotion, useScroll, useTransform } from "motion/react";

export function ParallaxMedia({ src, alt }: { src: string; alt: string }) {
  const containerRef = useRef<HTMLDivElement>(null);
  const reduce = useReducedMotion();

  const { scrollYProgress } = useScroll({
    target: containerRef,
    offset: ["start end", "end start"],
  });

  const y = useTransform(scrollYProgress, [0, 1], [-32, 32]);

  return (
    <div ref={containerRef} className="overflow-hidden rounded-lg">
      <motion.img
        src={src}
        alt={alt}
        style={reduce ? undefined : { y }}
        className="w-full object-cover"
      />
    </div>
  );
}
```

### 3.4 Failure Mode & Fix: Forgetting `transformOrigin` on `scaleX` Progress Bars

- **Failure**: `<motion.div style={{ scaleX: scrollYProgress }} />` scales outward from the **center** (50%) instead of growing from the left edge.
- **Fix**: Always set `style={{ scaleX: scrollYProgress, transformOrigin: "0 50%" }}`.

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
| Subscribing to `scrollY` and calling `setState` on every tick | Re-renders the entire React component tree during scroll | Pass `scrollYProgress` or `useTransform(...)` directly to `style` |
| Omitting `viewport={{ once: true }}` on content reveals | Text repeatedly fades out/in while user scrolls, hurting readability | Set `viewport={{ once: true, amount: 0.2 }}` |
| Leaving parallax active under `prefers-reduced-motion` | Parallax is a top vestibular trigger (nausea/dizziness) | Disable `y`/`scale` transforms when `useReducedMotion()` is `true` |
| Forgetting `transformOrigin: "0 50%"` on `scaleX` progress bars | Bar expands from center instead of left-to-right | Set `transformOrigin: "0 50%"` (or `"100% 50%"` for RTL) |
| Using `position: sticky` inside an `overflow: hidden` parallax wrapper | `overflow: hidden` breaks `position: sticky` ancestors | Use `overflow-x: clip` or separate sticky and parallax wrappers |
| Calling `useScroll` inside `model/` | Couples view-model to DOM refs and Motion runtime | Keep `useScroll` and `useInView` in `ui/` |

---

## 5. React Internals: Beneath the Abstraction

`useInView` registers a `ref` with a shared `IntersectionObserver` instance inside a `useEffect`, updating a React boolean only when visibility crosses the threshold. `useScroll`, by contrast, attaches a scroll listener (or browser `ScrollTimeline` when hardware-accelerated) and pushes normalized `0..1` numbers directly into `MotionValue`s—never calling React's `setState`.

---

## 6. Performance, Bundling & React Compiler

- **Hardware-accelerated scroll**: Motion leverages native `ScrollTimeline` when animating compositor properties (`opacity`, `transform`) directly from `useScroll` in supported browsers.
- **Native CSS alternative**: For simple progress bars, CSS `animation-timeline: scroll()` requires zero JS where browser support meets your matrix.

---

## 7. Accessibility (a11y) & Usability

- **Parallax & scroll-jacking**: Never hijack native scroll speed. Always disable parallax movement under `useReducedMotion()` or `<MotionConfig reducedMotion="user">`.
- **Reveal timing**: Don't use high `amount` (like `0.9`) on tall mobile sections—if a section is taller than the viewport, `0.9` may never be reached, leaving content permanently invisible (`opacity: 0`)! Use `amount: "some"` or `0.15`–`0.25`.

---

## 8. Testing & Verification Patterns

- In Vitest + jsdom, `IntersectionObserver` is not implemented by default; mock `IntersectionObserver` in test setup or test `RevealSection` content visibility with `MotionGlobalConfig.skipAnimations = true`.
- Test real scroll-linked transforms in Playwright by scrolling `window.scrollTo` and asserting computed `transform` / `scaleX`.

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React / Library Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17/18 + `framer-motion` v6** | `useViewportScroll` | Renamed to `useScroll` in v7+ |
| **React 19.3 + `motion` v15** | `useScroll`, `useInView`, `whileInView`, `viewport` | Import from `"motion/react"`; `ref` works cleanly without `forwardRef` |

---

## 10. Security & Hardening

- Ensure `useScroll` target refs point only to trusted DOM elements inside your React tree; never attach scroll-driven CSS transforms to untrusted third-party iframes.

---

## 11. Real-World Case Study

A marketing landing page used `viewport={{ once: true, amount: 0.8 }}` on a tall pricing comparison table. On 667px mobile screens, the table was taller than the viewport, so 80% of it could never be visible at once—leaving the entire pricing section stuck at `opacity: 0`. Switching to `amount: "some"` and adding `useReducedMotion()` fixed mobile visibility immediately.

---

## 12. Interview Q&A

<details><summary>1. Why doesn't `useScroll` cause React re-renders on every scroll event?</summary>
`useScroll` returns `MotionValue`s (`scrollYProgress`, `scrollY`) that update DOM styles directly through Motion's frameloop, bypassing React's `setState` and reconciler.
</details>

<details><summary>2. What is the difference between `whileInView` and `useInView`?</summary>
`whileInView` is a declarative prop on `motion.*` elements for reveal animations. `useInView(ref)` returns a reactive boolean so you can trigger imperative logic or parent variants.
</details>

<details><summary>3. Why can `viewport={{ amount: 0.8 }}` hide content permanently on mobile?</summary>
If an element is taller than the mobile viewport, 80% of its height may never fit on screen simultaneously, so `whileInView` never triggers. Use `amount: "some"` or a small fraction (`0.15`).
</details>

<details><summary>4. What does `offset: ["start end", "end start"]` mean in `useScroll({ target })`?</summary>
It defines when progress is `0` (when the target's `start` meets the viewport's `end`—just entering the bottom) and `1` (when the target's `end` meets the viewport's `start`—just leaving the top).
</details>

<details><summary>5. Why is `transformOrigin: "0 50%"` needed on a `scaleX` progress bar?</summary>
CSS `scaleX` defaults to `50% 50%` (center), which shrinks/grows from the middle instead of anchoring to the left edge.
</details>

<details><summary>6. How should parallax handle `prefers-reduced-motion`?</summary>
Check `useReducedMotion()` and omit spatial `y`/`x` scroll transforms when `true`, because parallax is a common vestibular trigger.
</details>

<details><summary>7. What replaced the old `useViewportScroll` hook?</summary>
`useScroll()` replaced `useViewportScroll()` and added `target` and `container` options.
</details>

<details><summary>8. How do you scope `useScroll` to a scrollable `<div>` instead of `window`?</summary>
Pass `container: scrollRef` to `useScroll({ container: scrollRef })`.
</details>

---

## 13. Practical Challenges & Exercises

<details><summary>Exercise 1 (Easy): Build a fixed top reading progress bar</summary>
See Section 3.1 (`ReadingProgressBar`)—use `useScroll()` and `style={{ scaleX: scrollYProgress, transformOrigin: "0 50%" }}`.
</details>

<details><summary>Exercise 2 (Easy): Reveal cards once when scrolled into view</summary>

```tsx
import { motion } from "motion/react";

export function FeatureCard({ title }: { title: string }) {
  return (
    <motion.article
      initial={{ opacity: 0, y: 16 }}
      whileInView={{ opacity: 1, y: 0 }}
      viewport={{ once: true, amount: "some" }}
      transition={{ duration: 0.25 }}
    >
      {title}
    </motion.article>
  );
}
```
</details>

<details><summary>Exercise 3 (Medium): Trigger a sound/analytics callback once with `useInView`</summary>

```tsx
import { useEffect, useRef } from "react";
import { useInView } from "motion/react";

export function TrackedSection({ onVisible, children }: { onVisible: () => void; children: React.ReactNode }) {
  const ref = useRef<HTMLDivElement>(null);
  const inView = useInView(ref, { once: true, amount: 0.3 });

  useEffect(() => {
    if (inView) onVisible();
  }, [inView, onVisible]);

  return <section ref={ref}>{children}</section>;
}
```
</details>

<details><summary>Exercise 4 (Medium): Track scroll inside an `overflow-auto` container</summary>

```tsx
import { useRef } from "react";
import { motion, useScroll } from "motion/react";

export function ScrolledBox({ children }: { children: React.ReactNode }) {
  const containerRef = useRef<HTMLDivElement>(null);
  const { scrollYProgress } = useScroll({ container: containerRef });

  return (
    <div>
      <motion.div style={{ scaleX: scrollYProgress, transformOrigin: "0 50%" }} className="h-1 bg-emerald-500" />
      <div ref={containerRef} className="h-48 overflow-auto">
        {children}
      </div>
    </div>
  );
}
```
</details>

<details><summary>Exercise 5 (Hard): Reduced-motion-safe parallax header</summary>
See Section 3.3 (`ParallaxMedia`)—pass `style={reduce ? undefined : { y }}`.
</details>

<details><summary>Exercise 6 (Hard): Mock `IntersectionObserver` in Vitest for `useInView`</summary>

```ts
import { vi } from "vitest";

export function installMockIntersectionObserver(isIntersecting = true) {
  class MockObserver {
    constructor(private cb: IntersectionObserverCallback) {}
    observe(target: Element) {
      this.cb([{ isIntersecting, target } as IntersectionObserverEntry], this as unknown as IntersectionObserver);
    }
    unobserve() {}
    disconnect() {}
  }
  vi.stubGlobal("IntersectionObserver", MockObserver);
}
```
</details>

---

**Navigation:** [← Previous: Gestures: Hover, Tap, and Drag](./06-gestures-hover-tap-drag.md) | [Module Index](./README.md) | [Next: Imperative Animation with `useAnimate` →](./08-imperative-animation-with-useanimate.md)
