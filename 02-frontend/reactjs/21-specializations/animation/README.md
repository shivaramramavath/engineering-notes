# 21.1 — Animation & Gesture Systems (Motion v15 + React 19.3)

Animation is how a user interface communicates causality, spatial orientation, and state changes. When done well, animation makes an application feel responsive, physical, and alive; when done poorly, it causes dizziness, layout thrashing, and battery drain.

This sub-module covers the complete modern React animation stack—from **Motion v15 (`import { motion } from "motion/react"`)** fundamentals, springs, variants, `layoutId`, gestures, scroll-linked `MotionValue`s, SVG paths, and `Reorder` lists to **React 19.3 `<ViewTransition>`**, GPU performance, `<MotionConfig reducedMotion="user">`, strict **`ui/`-only** layer separation, animation state machines, Vitest/Playwright testing, and native CSS/Auto-Animate/GSAP trade-offs.

---

## Architecture Rule for Animation

- **Animation props stay in `ui/`**: `<motion.*>`, `initial`, `animate`, `exit`, `variants`, `transition`, `layoutId`, `whileHover`, and `useReducedMotion()` belong strictly inside presentational `ui/` components.
- **Animation state is derived in `model/` (from `domain/` rules)**: `isExpanded`, `toastPhase`, `shouldShake`, `progressRatio`, and `activeTab` are computed in `domain/` and `model/`—never inside JSX.

---

## Sub-Module Syllabus (`00`–`18`)

| # | Note | Description | Key Library / Concept |
| :---: | :--- | :--- | :--- |
| 00 | [00-motion-overview-and-package-names.md](./00-motion-overview-and-package-names.md) | `motion/react` vs legacy `framer-motion`, `LazyMotion`, package overview | Motion v15 (`motion/react`) |
| 01 | [01-motion-components-basics.md](./01-motion-components-basics.md) | `motion.div`, `initial`, `animate`, `transition`, `motion.create` | Core Primitives |
| 02 | [02-springs-tweens-and-physics.md](./02-springs-tweens-and-physics.md) | Spring physics (`stiffness`, `damping`, `mass`), tweens, keyframes | Physics & Easing |
| 03 | [03-variants-and-orchestration.md](./03-variants-and-orchestration.md) | `variants`, `staggerChildren`, `delayChildren`, parent-child propagation | Orchestration |
| 04 | [04-layout-animations-and-shared-layout.md](./04-layout-animations-and-shared-layout.md) | `layout`, `layoutId`, `LayoutGroup`, FLIP projection | Layout Morphing |
| 05 | [05-animatepresence-and-exit-animations.md](./05-animatepresence-and-exit-animations.md) | `AnimatePresence`, `exit`, `mode="wait" \| "popLayout"`, keyed mounts | Exit Presence |
| 06 | [06-gestures-hover-tap-drag.md](./06-gestures-hover-tap-drag.md) | `whileHover`, `whileTap`, `drag`, `dragConstraints`, `useDragControls` | Gestures |
| 07 | [07-scroll-linked-animation-and-useinview.md](./07-scroll-linked-animation-and-useinview.md) | `useScroll`, `whileInView`, `useInView`, viewport triggers | Scroll & Viewport |
| 08 | [08-imperative-animation-with-useanimate.md](./08-imperative-animation-with-useanimate.md) | `useAnimate()`, scoped selectors, imperative keyframes & cleanup | Imperative Sequences |
| 09 | [09-motion-values-and-transforms.md](./09-motion-values-and-transforms.md) | `useMotionValue`, `useTransform`, `useSpring`, `useMotionValueEvent` | Zero-Render Values |
| 10 | [10-svg-and-path-animation.md](./10-svg-and-path-animation.md) | `motion.path`, `pathLength`, `pathOffset`, `transformBox: fill-box` | SVG Path Drawing |
| 11 | [11-reorder-and-lists.md](./11-reorder-and-lists.md) | `Reorder.Group`, `Reorder.Item`, drag handles, keyboard reordering | List Reordering |
| 12 | [12-page-transitions-vs-the-view-transitions-api.md](./12-page-transitions-vs-the-view-transitions-api.md) | `AnimatePresence` vs React 19.3 `<ViewTransition>` + `startTransition` | Route Transitions |
| 13 | [13-performance-gpu-and-layout-thrash.md](./13-performance-gpu-and-layout-thrash.md) | Compositor properties, layout thrash, `will-change`, `LazyMotion` | 60–120 fps & Bundle |
| 14 | [14-accessibility-and-reduced-motion.md](./14-accessibility-and-reduced-motion.md) | `<MotionConfig reducedMotion="user">`, `useReducedMotion`, WCAG 2.2, `inert` | Accessibility (a11y) |
| 15 | [15-motion-in-ui-only-components.md](./15-motion-in-ui-only-components.md) | Separating `domain/` + `model/` state from `ui/` Motion props | Layered Architecture |
| 16 | [16-animation-state-machines.md](./16-animation-state-machines.md) | Pure TS finite state machines (`idle -> entering -> visible -> exiting`) | State Machines |
| 17 | [17-testing-animations.md](./17-testing-animations.md) | `MotionGlobalConfig.skipAnimations`, `matchMedia` stubs, Playwright | Testing & QA |
| 18 | [18-css-vs-motion-vs-auto-animate-vs-gsap.md](./18-css-vs-motion-vs-auto-animate-vs-gsap.md) | Native CSS (`@starting-style`, grid `0fr->1fr`) vs Motion vs Auto-Animate vs GSAP | Decision Matrix |

---

## Boundary with Other Modules

- **View Transitions**: Read [`15-concurrent-and-modern-react/08-view-transitions-api.md`](../../15-concurrent-and-modern-react/08-view-transitions-api.md) for React 19.3 concurrent `<ViewTransition>` internals.
- **UI Drag and Drop**: Read [`09-ui-components/11-drag-and-drop-dnd-kit.md`](../../09-ui-components/11-drag-and-drop-dnd-kit.md) for multi-container enterprise drag-and-drop with `@dnd-kit`.
- **Accessibility**: Read [`08-accessibility/`](../../08-accessibility/README.md) for WCAG 2.2 compliance.
