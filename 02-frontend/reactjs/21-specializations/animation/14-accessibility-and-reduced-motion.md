# Accessibility & Reduced Motion (`<MotionConfig>`, `useReducedMotion`)

- **Topic**: `21-specializations/animation`
- **React version**: React 19.3+ (Motion v15 `motion/react`)
- **Tested with**: React 19.3, Motion 15.0, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: `<MotionConfig reducedMotion="user">` and `useReducedMotion()` add negligible overhead (~0.3 KB) and work with both `domAnimation` and `domMax`.

---

## 1. Concept Overview

For users with vestibular disorders, migraines, ADHD, or motion sensitivity, sweeping slides, parallax scrolling, and bouncing zooms can trigger nausea or disorientation. **WCAG 2.2 Success Criterion 2.3.3 (Animation from Interactions)** and **2.2.2 (Pause, Stop, Hide)** require respecting the OS-level `prefers-reduced-motion: reduce` setting.

```text
App Root: <MotionConfig reducedMotion="user">
   │
   ├── Automatic: Transform & layout animations disabled; opacity/color preserved
   └── Custom:    useReducedMotion() in ui/ swaps slide/zoom for gentle fade
```

Crucially, **"reduced motion" does NOT mean "zero visual feedback."** Users still need clear state changes (opacity fades, color highlights, instant position updates) so the UI remains understandable.

---

## 2. Key Mechanics & Architecture

Motion v15 gives you two complementary tools in `ui/` / `app/`:
1. **`<MotionConfig reducedMotion="user">`**: Wrap your application root (or feature shell). When the user's OS prefers reduced motion, Motion automatically disables `transform` (`x`, `y`, `scale`, `rotate`) and `layout` animations while **preserving `opacity` and `backgroundColor` transitions**.
   - Other valid values: `"always"` (great for Storybook/visual regression) and `"never"` (default).
2. **`useReducedMotion()`**: Returns `boolean | null` (`true` when `prefers-reduced-motion: reduce` matches). Use it inside `ui/` components to:
   - Stop infinite decorative loops (pulsing badges, floating illustrations).
   - Swap spatial `y: 16` slides for pure `opacity` fades.
   - Disable `useScroll`-driven parallax movement.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | `MotionConfig` subscribes to `window.matchMedia('(prefers-reduced-motion: reduce)')` in `useEffect` / `useSyncExternalStore`. |
| **Batching Semantics** | OS preference changes mid-session update React context synchronously and immediately apply to active `motion` nodes. |
| **StrictMode Behavior** | MediaQueryList listeners attach and clean up cleanly across double-invoked effects. |
| **React Compiler Impact** | `useReducedMotion()` returns a primitive `boolean \| null`, safe for Compiler dependency tracking. |

---

## 3. Real-World Code Examples

### 3.1 Basic: App-Wide `<MotionConfig reducedMotion="user">`

```tsx
// app/MotionProvider.tsx
import type { ReactNode } from 'react';
import { MotionConfig } from 'motion/react';

export function MotionProvider({ children }: { children: ReactNode }) {
  return <MotionConfig reducedMotion="user">{children}</MotionConfig>;
}
```

### 3.2 Realistic Layered Example: Accessible Toast Notification

```ts
// domain/toastPolicy.ts (Pure TypeScript)
export interface ToastMessage {
  id: string;
  text: string;
  tone: 'info' | 'success' | 'error';
}

export function getToastRole(tone: ToastMessage['tone']): 'alert' | 'status' {
  return tone === 'error' ? 'alert' : 'status';
}
```

```tsx
// ui/AccessibleToast.tsx (UI only — props in, events out)
import { AnimatePresence, motion, useReducedMotion } from 'motion/react';

export interface AccessibleToastProps {
  isOpen: boolean;
  text: string;
  role: 'alert' | 'status';
  onDismiss: () => void;
}

export function AccessibleToast({ isOpen, text, role, onDismiss }: AccessibleToastProps) {
  const prefersReduced = useReducedMotion();

  return (
    <AnimatePresence>
      {isOpen ? (
        <motion.div
          role={role}
          aria-live={role === 'alert' ? 'assertive' : 'polite'}
          initial={prefersReduced ? { opacity: 0 } : { opacity: 0, y: 16, scale: 0.98 }}
          animate={prefersReduced ? { opacity: 1 } : { opacity: 1, y: 0, scale: 1 }}
          exit={prefersReduced ? { opacity: 0 } : { opacity: 0, y: -8, scale: 0.98 }}
          transition={{ duration: 0.18 }}
          className="flex items-center gap-3 rounded-md bg-slate-900 px-4 py-3 text-white shadow-lg"
        >
          <span>{text}</span>
          <button type="button" onClick={onDismiss} aria-label="Dismiss notification">
            ✕
          </button>
        </motion.div>
      ) : null}
    </AnimatePresence>
  );
}
```

### 3.3 Edge Case: Stopping Infinite Loops & Parallax

```tsx
// ui/LivePulseDot.tsx
import { motion, useReducedMotion } from 'motion/react';

export function LivePulseDot({ label }: { label: string }) {
  const prefersReduced = useReducedMotion();

  return (
    <span className="inline-flex items-center gap-2">
      <motion.span
        aria-hidden="true"
        className="h-2.5 w-2.5 rounded-full bg-emerald-500"
        animate={prefersReduced ? { opacity: 1 } : { opacity: [1, 0.4, 1], scale: [1, 1.2, 1] }}
        transition={prefersReduced ? { duration: 0 } : { duration: 1.8, repeat: Infinity }}
      />
      <span>{label}</span>
    </span>
  );
}
```

### 3.4 Failure Mode & Fix: Hidden Animated Drawers Remaining Focusable

- **Failure**: Keeping a closed drawer mounted in the DOM (`opacity: 0`, `x: 320`) allows keyboard `Tab` to focus invisible links inside it, violating WCAG 2.4.3 (Focus Order).
- **Fix**: Either unmount closed drawers with `<AnimatePresence>` or set `inert={!isOpen}` and `aria-hidden={!isOpen}` on the drawer element in `ui/`.

### 3.5 Modern React 19: Native `inert` Boolean Prop

React 19 natively supports boolean `inert={true}` on DOM elements (previously required string `inert=""` hacks in React 18), making keep-mounted animated panels cleanly non-interactive while closed.

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Relying on `<MotionConfig reducedMotion="user">` for `useScroll` parallax | `MotionConfig` doesn't automatically disable custom `MotionValue` `style` transforms | Check `useReducedMotion()` explicitly and pass static values |
| Keeping `repeat: Infinity` pulsing/bouncing under reduced motion | Violates WCAG 2.2.2 (Pause, Stop, Hide) | Gate `repeat: Infinity` on `!prefersReduced` |
| Removing *all* visual feedback (instant `display` pop without opacity) | Users lose spatial/state causality | Keep gentle `opacity` fades (150ms) when dropping movement |
| Leaving closed animated drawers focusable in tab order | `opacity: 0` does not remove elements from tab order | Unmount via `AnimatePresence` or apply `inert={!isOpen}` |
| Checking `window.matchMedia` inside `domain/` | `domain/` must remain pure TS with zero DOM globals | Keep `useReducedMotion()` and `<MotionConfig>` strictly in `ui/` |
| Mixing Tailwind `animate-bounce` with Motion without `motion-reduce:` | CSS keyframes ignore `<MotionConfig>` | Add `motion-reduce:animate-none` to any CSS/Tailwind animation |

---

## 5. React Internals: Beneath the Abstraction

`<MotionConfig>` provides a `MotionConfigContext` consumed by every `motion.*` component. When `reducedMotion="user"` is set, Motion listens to `matchMedia('(prefers-reduced-motion: reduce)')` and strips transform/layout keys from `animate` targets before passing them to the visual element's animation controller, while leaving `opacity` and color targets intact.

---

## 6. Performance, Bundling & React Compiler

- **Lower CPU/GPU usage**: Disabling transforms and infinite loops under `reducedMotion` saves battery on low-power mode devices (many OSes link Battery Saver with reduced motion).
- **React Compiler 1.0**: Automatically memoizes conditional `initial`/`animate` objects based on `prefersReduced` without extra `useMemo`.

---

## 7. Accessibility (a11y) & Usability

- **WCAG 2.2 Checklist for Animations**:
  - **2.3.3 (Animation from Interactions)**: Disable non-essential motion triggered by interaction when `prefers-reduced-motion: reduce` is set.
  - **2.2.2 (Pause, Stop, Hide)**: Any auto-playing animation lasting > 5 seconds (carousels, tickers, ambient loops) must have a Pause button or stop under reduced motion.
  - **2.3.1 (Three Flashes or Below Threshold)**: Never flash content > 3 times per second.
- **In-app toggle**: Some users prefer reduced motion in a busy web app even if their OS setting is off. Model an optional `motionPreference: 'system' | 'reduced'` in `state/` (Zustand) and pass `reducedMotion={preference === 'reduced' ? 'always' : 'user'}` to `<MotionConfig>`.

---

## 8. Testing & Verification Patterns

Test `ui/AccessibleToast.tsx` with `axe-core` and mocked `matchMedia`:

```ts
// domain/toastPolicy.test.ts
import { describe, expect, it } from 'vitest';
import { getToastRole } from './toastPolicy';

describe('getToastRole', () => {
  it('maps error tone to alert role', () => {
    expect(getToastRole('error')).toBe('alert');
    expect(getToastRole('info')).toBe('status');
  });
});
```

```text
Output:
 ✓ domain/toastPolicy.test.ts (1 test) 2ms
```

In Playwright, test reduced motion directly using `await page.emulateMedia({ reducedMotion: 'reduce' })` and assert computed `transform` stays `'none'`.

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React / Motion Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17 + Framer Motion 5** | `useReducedMotion()` hook; `MotionConfig` added in v6 | Wrap app root in `<MotionConfig reducedMotion="user">` |
| **React 18 + Framer Motion 10–11** | `inert` required `inert={isOpen ? undefined : ''}` workaround | Keep `AnimatePresence` or CSS `visibility` |
| **React 19.3 + Motion v15** | Native boolean `inert={!isOpen}` works cleanly in JSX | Use `<MotionConfig reducedMotion="user">` + `useReducedMotion()` |

---

## 10. Security & Hardening

- **Clickjacking / obscured focus traps**: Never leave an invisible (`opacity: 0`) animated overlay covering clickable controls without `pointer-events: none` and `inert`, or users may accidentally trigger hidden buttons.

---

## 11. Real-World Case Study

An enterprise analytics portal added a user-level "Reduce animations" toggle alongside OS `prefers-reduced-motion`:
1. `state/usePreferencesStore.ts` persists `reducedMotionOverride: 'system' | 'always'`.
2. `ui/AppMotionShell.tsx` reads the preference from a thin container and renders `<MotionConfig reducedMotion={mode}>`.
3. Every chart, toast, and drawer respects both OS and in-app settings automatically, passing WCAG 2.2 AA audit with zero findings.

---

## 12. Interview Q&A

<details>
<summary>1. What does <code>&lt;MotionConfig reducedMotion="user"&gt;</code> actually disable?</summary>

When the user's OS has `prefers-reduced-motion: reduce` enabled, it automatically disables `transform` (`x`, `y`, `scale`, `rotate`) and `layout` animations across all child `motion` components while preserving `opacity` and color transitions.

</details>

<details>
<summary>2. Does <code>MotionConfig</code> automatically disable CSS animations or <code>useScroll</code> transforms?</summary>

No. CSS/Tailwind animations require `@media (prefers-reduced-motion: reduce)` or `motion-reduce:`, and `MotionValue` styles driven by `useScroll` / `useTransform` require checking `useReducedMotion()` explicitly.

</details>

<details>
<summary>3. Why shouldn't reduced motion mean removing <code>opacity</code> fades too?</summary>

Opacity fades do not cause spatial disorientation or vestibular triggers. Keeping a short 150ms opacity transition preserves visual continuity so users can still see what appeared or disappeared.

</details>

<details>
<summary>4. What does WCAG 2.2.2 require for looping animations?</summary>

Any moving, blinking, or scrolling content that starts automatically and lasts more than 5 seconds must allow the user to pause, stop, or hide it (and should be stopped when `useReducedMotion()` is true).

</details>

<details>
<summary>5. How did React 19 improve accessibility for keep-mounted animated drawers?</summary>

React 19 added native boolean support for the HTML `inert` attribute (`inert={!isOpen}`), preventing keyboard focus, pointer events, and screen-reader traversal on hidden drawers without `''`/`undefined` string hacks.

</details>

<details>
<summary>6. How do you test reduced-motion behavior in Playwright?</summary>

Call `await page.emulateMedia({ reducedMotion: 'reduce' })` before navigating or triggering the interaction, then assert that transform animations are skipped or reduced.

</details>

<details>
<summary>7. Why does <code>useReducedMotion()</code> return <code>boolean | null</code>?</summary>

During Server-Side Rendering (SSR), `window.matchMedia` is unavailable, so it returns `null` initially and resolves to `true` or `false` on the client after hydration.

</details>

<details>
<summary>8. Can an app offer an in-app "Reduce Motion" toggle in addition to OS settings?</summary>

Yes. Store the preference in `state/` (Zustand) and pass `reducedMotion={userPref === 'reduced' ? 'always' : 'user'}` into `<MotionConfig>`.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Wrap an App Shell in <code>&lt;MotionConfig reducedMotion="user"&gt;</code></summary>

Create `ui/MotionShell.tsx` that configures user-respecting reduced motion for all descendants.

```tsx
import type { ReactNode } from 'react';
import { MotionConfig } from 'motion/react';

export function MotionShell({ children }: { children: ReactNode }) {
  return <MotionConfig reducedMotion="user">{children}</MotionConfig>;
}
```

</details>

<details>
<summary>Exercise 2 (Easy): Replace Slide with Opacity Fade via <code>useReducedMotion</code></summary>

Build a modal card that slides up `y: 20 -> 0` normally, but only fades `opacity: 0 -> 1` when reduced motion is enabled.

```tsx
import { motion, useReducedMotion } from 'motion/react';

export function AccessibleModal({ title }: { title: string }) {
  const reduced = useReducedMotion();
  return (
    <motion.div
      role="dialog"
      aria-label={title}
      initial={reduced ? { opacity: 0 } : { opacity: 0, y: 20 }}
      animate={reduced ? { opacity: 1 } : { opacity: 1, y: 0 }}
      transition={{ duration: 0.2 }}
    >
      <h2>{title}</h2>
    </motion.div>
  );
}
```

</details>

<details>
<summary>Exercise 3 (Medium): Keep-Mounted Drawer with React 19 <code>inert</code></summary>

Animate a keep-mounted drawer with `x` and `opacity`, setting `inert={!isOpen}` and `aria-hidden={!isOpen}` when closed.

```tsx
import { motion } from 'motion/react';

export function InertDrawer({ isOpen }: { isOpen: boolean }) {
  return (
    <motion.aside
      inert={!isOpen}
      aria-hidden={!isOpen}
      animate={{ x: isOpen ? 0 : 320, opacity: isOpen ? 1 : 0 }}
      className="fixed right-0 top-0 h-full w-80 bg-white p-4"
    >
      <a href="#settings">Settings</a>
    </motion.aside>
  );
}
```

</details>

<details>
<summary>Exercise 4 (Medium): Pause/Stop Control for a Looping Banner</summary>

Add a Pause/Play button to an animated banner so users can stop continuous motion regardless of OS settings (WCAG 2.2.2).

```tsx
import { useState } from 'react';
import { motion, useReducedMotion } from 'motion/react';

export function PausableTicker({ text }: { text: string }) {
  const reduced = useReducedMotion();
  const [paused, setPaused] = useState(false);
  const shouldAnimate = !reduced && !paused;

  return (
    <div className="flex items-center gap-4 overflow-hidden border p-2">
      <button type="button" onClick={() => setPaused((p) => !p)}>
        {paused ? 'Play' : 'Pause'}
      </button>
      <motion.span animate={shouldAnimate ? { x: [0, 40, 0] } : { x: 0 }} transition={shouldAnimate ? { repeat: Infinity, duration: 4 } : { duration: 0 }}>
        {text}
      </motion.span>
    </div>
  );
}
```

</details>

<details>
<summary>Exercise 5 (Hard): Combine OS Preference + Zustand User Override</summary>

Write a `state/` store with `motionMode: 'system' | 'always' | 'never'` and pass it to `<MotionConfig reducedMotion={motionMode}>` via a thin container.

```ts
// state/motionPrefsStore.ts
import { create } from 'zustand';

export type MotionMode = 'system' | 'always' | 'never';

export const useMotionPrefsStore = create<{
  mode: MotionMode;
  setMode: (mode: MotionMode) => void;
}>((set) => ({
  mode: 'system',
  setMode: (mode) => set({ mode }),
}));
```

```tsx
// model/MotionRootContainer.tsx
import type { ReactNode } from 'react';
import { MotionConfig } from 'motion/react';
import { useMotionPrefsStore } from '../state/motionPrefsStore';

export function MotionRootContainer({ children }: { children: ReactNode }) {
  const mode = useMotionPrefsStore((s) => s.mode);
  return <MotionConfig reducedMotion={mode === 'system' ? 'user' : mode}>{children}</MotionConfig>;
}
```

</details>

<details>
<summary>Exercise 6 (Hard): Playwright Reduced-Motion Verification Test</summary>

Write a Playwright test that enables `reducedMotion: 'reduce'` and verifies an animated element does not apply a translate transform.

```ts
import { expect, test } from '@playwright/test';

test('respects prefers-reduced-motion', async ({ page }) => {
  await page.emulateMedia({ reducedMotion: 'reduce' });
  await page.goto('/notifications');
  const toast = page.getByRole('status');
  await expect(toast).toBeVisible();
  const transform = await toast.evaluate((el) => getComputedStyle(el).transform);
  expect(transform).toBe('none');
});
```

</details>

---

**Navigation:** [← Previous: 13 Performance, GPU & Layout Thrash](./13-performance-gpu-and-layout-thrash.md) | [Module Index](./README.md) | [Next: 15 Motion in UI-Only Components →](./15-motion-in-ui-only-components.md)
