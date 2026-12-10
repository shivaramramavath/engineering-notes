# Motion (`motion` / `motion/react`)

- **Category**: Animation
- **Package**: `motion`
- **Version tested**: `15.0.1` (verified late 2026)
- **Maintenance status**: Active
- **Architecture layer**: `ui/`

---

## 1. Purpose & When to Use (and Not Use)

Motion (formerly Framer Motion) is a production-grade declarative animation library for React. In `v15.x`, the canonical import path is `motion/react` (with `motion/react-m` + `LazyMotion` for strict bundle budgets). It handles spring physics, layout animations (`layout` / `layoutId`), exit animations (`AnimatePresence`), and gesture-driven interactions.

**Use it when:**
- Animating elements on mount/unmount (`AnimatePresence`) where CSS alone cannot wait for exit transitions before unmounting.
- Building shared-element transitions (`layoutId`), spring-based drawers/sheets, or drag/pan gestures.
- Orchestrating staggered list reveals or scroll-linked transforms (`useScroll` + `useTransform`).

**Do NOT use it when:**
- A simple CSS transition or `@starting-style` / Tailwind `transition-*` suffices (hover states, opacity fades, accordion chevrons).
- You are using React 19.3's native `<ViewTransition>` for route/state cross-fades that don't require spring physics or gesture interruption.

---

## 2. Installation & Setup

```bash
npm install motion
```

- Always import from `motion/react` (or `motion/react-client` in Next.js App Router client components), not `framer-motion`.
- Wrap your app root in `<MotionConfig reducedMotion="user">` so all animations respect the user's `prefers-reduced-motion` OS setting automatically.

---

## 3. Minimal Layered Example

Motion belongs exclusively in `ui/` and `shared/ui/`. State transitions (`isOpen`) come from `model/` or local visual state; `ui/` only animates props.

```tsx
// src/shared/ui/AnimatedDialogPanel.tsx — UI only (no api/, state/, or model/ imports)
import { AnimatePresence, motion } from 'motion/react';
import type { ReactNode } from 'react';

export interface AnimatedDialogPanelProps {
  isOpen: boolean;
  title: string;
  onClose: () => void;
  children: ReactNode;
}

export function AnimatedDialogPanel({
  isOpen,
  title,
  onClose,
  children,
}: AnimatedDialogPanelProps) {
  return (
    <AnimatePresence>
      {isOpen && (
        <motion.div
          key="dialog-backdrop"
          initial={{ opacity: 0 }}
          animate={{ opacity: 1 }}
          exit={{ opacity: 0 }}
          className="fixed inset-0 z-50 flex items-center justify-center bg-black/50 p-4"
          onClick={onClose}
        >
          <motion.div
            key="dialog-card"
            role="dialog"
            aria-modal="true"
            aria-label={title}
            initial={{ opacity: 0, scale: 0.96, y: 8 }}
            animate={{ opacity: 1, scale: 1, y: 0 }}
            exit={{ opacity: 0, scale: 0.96, y: 8 }}
            transition={{ type: 'spring', duration: 0.28, bounce: 0.15 }}
            className="w-full max-w-md rounded-xl bg-white p-6 shadow-xl"
            onClick={(e) => e.stopPropagation()}
          >
            {children}
          </motion.div>
        </motion.div>
      )}
    </AnimatePresence>
  );
}
```

---

## 4. Key API Reference

| Export / Hook / Component | Role | Layer | Notes |
| :--- | :--- | :--- | :--- |
| `motion.<tag>` | Animated HTML/SVG primitive | `ui/` | Runs GPU-composited transforms outside React re-renders |
| `AnimatePresence` | Enables `exit` animations before unmount | `ui/` | Direct children must have stable, unique `key` props |
| `MotionConfig` | Global reduced-motion and transition defaults | `app/` / `ui/` | Set `reducedMotion="user"` at app root |
| `LazyMotion` + `m` | Tree-shakeable animation subset (~4.6 kB) | `ui/` | Pair with `domAnimation` or `domMax` feature bundle |
| `useReducedMotion()` | Returns boolean for `prefers-reduced-motion` | `ui/` | Use to disable non-essential parallax/scale motion |
| `useScroll` / `useTransform` | Scroll-linked `MotionValue` pipelines | `ui/` | Updates DOM styles directly without triggering React renders |

---

## 5. Gotchas & Common Mistakes

- **Importing from `framer-motion` instead of `motion/react`:** Legacy imports still alias in many setups, but `motion/react` is the canonical v15 entrypoint with cleaner tree-shaking.
- **Putting `AnimatePresence` inside the conditional block:** `{isOpen && <AnimatePresence><motion.div ... /></AnimatePresence>}` unmounts `AnimatePresence` immediately, so `exit` never runs. `AnimatePresence` must always stay mounted *around* the conditional.
- **Animating layout properties (`width`, `height`, `top`, `left`) directly:** Prefer `transform` (`x`, `y`, `scale`), `opacity`, or `layout` prop (FLIP) to avoid main-thread layout thrashing.
- **Missing `reducedMotion="user"`:** Ignoring `prefers-reduced-motion` causes accessibility failures for users with vestibular disorders.

---

## 6. Layer Fit & Replaceability

Motion is strictly a `ui/` / `shared/ui/` concern. Neither `domain/`, `api/`, `state/`, nor `model/` should ever import `motion/react`. Because animation wrappers live in `shared/ui/` (e.g., `AnimatedDialogPanel`, `FadeInSection`), you can swap Motion for CSS `@starting-style` or React 19 `<ViewTransition>` in one file without altering any feature's view-model or business logic.

---

## 7. Official Links & Further Reading

- [Official Docs (Motion for React)](https://motion.dev/docs/react-quick-start)
- Deep dive in this track: [React 19 Features](../15-concurrent-and-modern-react/05-react-19-features.md) and [View Transitions API](../15-concurrent-and-modern-react/08-view-transitions-api.md)
