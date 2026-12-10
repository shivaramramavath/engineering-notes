# Framer Motion -> Motion (`framer-motion` / `motion`)

- **Category**: Animation
- **Package**: `motion` (canonical; `framer-motion` is a legacy alias)
- **Version tested**: `15.0.x` (verified late 2026)
- **Maintenance status**: **Transitioned -> Use `motion` (`motion/react`)**
- **Architecture layer**: `ui/`

---

## 1. Purpose & When to Use (and Not Use)

`framer-motion` was rebranded to **`motion`** (`motion/react` v15 is the canonical package). It provides declarative, interruptible spring-physics animations, exit transitions (`<AnimatePresence>`), gesture handlers (`whileHover`, `whileTap`), and shared-element FLIP layout morphs (`layoutId`) for React 19.

> **Migration Note:** New projects should install `motion` and import from `"motion/react"`. See the canonical [Motion (`motion/react`)](./motion.md) card for full v15 details.

**Use `motion/react` when:**
- You need interruptible spring physics, mount/unmount exit animations (`AnimatePresence`), or shared-element `layoutId` transitions.
- You need scroll-linked motion values (`useScroll`, `useTransform`) that bypass React re-renders.

**Do NOT use `motion/react` when:**
- Simple CSS transitions, `@starting-style`, or React 19.3's native `<ViewTransition>` already handle the effect with zero extra JS bundle.
- You are tempted to put business logic or data fetching inside animation callbacks — keep `motion` strictly in `ui/`.

---

## 2. Installation & Setup

Prefer `motion` over `framer-motion`:

```bash
npm install motion
```

If migrating an existing codebase from `framer-motion`, replace imports:

```tsx
// Before (legacy)
// import { motion, AnimatePresence } from 'framer-motion';

// After (canonical v15)
import { motion, AnimatePresence } from 'motion/react';
```

Wrap your app root (or feature shell) in `<MotionConfig reducedMotion="user">` so OS-level `prefers-reduced-motion` is respected automatically.

---

## 3. Minimal Layered Example

Keep state/visibility logic in `model/` and `motion/react` animation props strictly inside `ui/`:

```ts
// features/alerts/model/useAlertBannerViewModel.ts
import { useState } from 'react';

export function useAlertBannerViewModel(initialVisible = true) {
  const [isVisible, setIsVisible] = useState(initialVisible);

  return {
    isVisible,
    onDismiss: () => setIsVisible(false),
    onShow: () => setIsVisible(true),
  };
}
```

```tsx
// features/alerts/ui/AnimatedAlertBanner.tsx
// Presentational UI ONLY — receives plain props, renders motion/react primitives
import { AnimatePresence, motion } from 'motion/react';

export interface AnimatedAlertBannerProps {
  isVisible: boolean;
  message: string;
  onDismiss: () => void;
}

export function AnimatedAlertBanner({ isVisible, message, onDismiss }: AnimatedAlertBannerProps) {
  return (
    <AnimatePresence>
      {isVisible && (
        <motion.div
          key="alert-banner"
          role="status"
          initial={{ opacity: 0, y: -8 }}
          animate={{ opacity: 1, y: 0 }}
          exit={{ opacity: 0, y: -8 }}
          transition={{ type: 'spring', stiffness: 360, damping: 28 }}
          className="flex items-center justify-between rounded-lg border border-emerald-300 bg-emerald-50 p-3 text-emerald-900"
        >
          <span>{message}</span>
          <button type="button" onClick={onDismiss} className="text-sm font-medium underline">
            Dismiss
          </button>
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
| `motion.<tag>` | Animated DOM/SVG element | `ui/` | Supports `initial`, `animate`, `exit`, `whileHover`, `whileTap` |
| `<AnimatePresence>` | Enables exit animations on unmount | `ui/` | Direct children must have stable `key` props |
| `layout` / `layoutId` | Automatic FLIP layout morphing | `ui/` | Avoid `layout` on huge virtualized tables |
| `<MotionConfig reducedMotion="user">` | Global accessibility motion policy | `ui/` / `app/` | Respects OS `prefers-reduced-motion` |
| `useReducedMotion()` | Reads user's reduced-motion preference | `ui/` | Use to swap transform animations for subtle opacity fades |
| `useScroll()` / `useTransform()` | Scroll-linked `MotionValue` pipeline | `ui/` | Updates GPU styles directly without React re-renders |

---

## 5. Gotchas & Common Mistakes

- **Importing from `framer-motion` in new code:** `motion/react` (v15) is the canonical package; `framer-motion` is only kept for backwards compatibility.
- **Animating layout properties (`width`, `height`, `top`, `left`):** Triggers browser layout reflows and jank. Animate GPU-composited properties (`x`, `y`, `scale`, `opacity`).
- **Missing `key` inside `<AnimatePresence>`:** Exit animations silently fail if conditional children lack unique, stable `key`s.
- **Forgetting `prefers-reduced-motion`:** Vestibular motion triggers discomfort; wrap with `<MotionConfig reducedMotion="user">` or check `useReducedMotion()`.

---

## 6. Layer Fit & Replaceability

`motion/react` belongs exclusively in **`ui/`** (and `shared/ui/`). Presentational components accept plain state/event props (`isVisible`, `onDismiss`) and encapsulate all animation details internally. Because `model/`, `state/`, `api/`, and `domain/` never import `motion/react`, you can swap it for CSS animations, `@starting-style`, or React 19.3 `<ViewTransition>` without touching any business logic.

---

## 7. Official Links & Further Reading

- Canonical card in this track: [Motion (`motion/react`)](./motion.md)
- [Official Docs (motion.dev)](https://motion.dev/docs/react-quick-start)
- Deep dive in this track: [Styling](../07-styling/README.md) & [UI Components](../09-ui-components/README.md)
