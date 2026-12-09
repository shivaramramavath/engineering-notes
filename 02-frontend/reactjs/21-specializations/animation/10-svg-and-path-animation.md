# SVG & Path Animation (`pathLength`, `pathOffset`, `strokeDasharray`)

- **Topic**: `21-specializations/animation`
- **React version**: React 19.3+ (Motion v15 `motion/react`)
- **Tested with**: React 19.3, Motion 15.0, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: `motion.svg`, `motion.path`, and `motion.circle` are tree-shaken when using `LazyMotion` + `domAnimation`; React Compiler 1.0 memoizes SVG style/prop objects automatically without manual `useMemo`.

---

## 1. Concept Overview

Animating SVG strokes—signatures, loading rings, checkmarks, and route-map lines—traditionally required measuring `svgPath.getTotalLength()` in a `useEffect`, setting `strokeDasharray`, and animating `strokeDashoffset` in pixels. **Motion v15** abstracts this measurement away with normalized `0` to `1` props: **`pathLength`**, **`pathOffset`**, and **`pathSpacing`**.

```text
domain/ (pure TS)        ──▶ Computes normalized progress [0..1] & status rules
   │
model/ (View-Model hook) ──▶ Combines upload/step state into { progress, isDone }
   │
ui/ (motion.svg / path)  ──▶ Renders <motion.circle pathLength={progress} /> (props only)
```

In our layered architecture:
- **`domain/`** computes clamping, percentage-to-ratio (`0..1`), and completion states—zero React or SVG APIs.
- **`model/`** subscribes to progress/scroll/async state and exposes clean numeric/boolean props.
- **`ui/`** owns `<motion.svg>`, `<motion.path>`, `pathLength`, `transition`, and `useReducedMotion`.

---

## 2. Key Mechanics & Architecture

When you pass `pathLength={0.75}` to `<motion.path>` or `<motion.circle>`, Motion measures `getTotalLength()` once on mount, sets `stroke-dasharray` and `stroke-dashoffset` internally, and interpolates along the `0..1` normalized range:

- **`pathLength`** (`0` to `1`): Fraction of the path drawn from the start.
- **`pathOffset`** (`0` to `1`): Shifts where the visible segment begins along the path (useful for spinner arcs).
- **`pathSpacing`** (`0` to `1`): Gap between repeated dashes when combined with `pathLength < 1`.
- **Morphing SVG shapes**: `d` attribute strings can only be interpolated natively if both paths have the **exact same number and types of commands** (e.g., two 4-point cubic Beziers). For arbitrary shapes, use `flubber` inside a `useTransform` in `ui/` or cross-fade two `<motion.path>` elements.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | `getTotalLength()` runs after DOM commit (layout/mount); interpolation runs in Motion's `frameloop` (`requestAnimationFrame`). |
| **Batching Semantics** | React 19 batches state updates driving target `pathLength`; Motion interpolates smoothly between targets without React re-renders per frame. |
| **StrictMode Behavior** | Double-mount in dev re-measures `getTotalLength()` cleanly; avoid mutating `strokeDashoffset` manually alongside Motion. |
| **React Compiler Impact** | Compiler memoizes `initial`/`animate`/`transition` object literals passed to `<motion.path>`, preventing redundant prop-diffing. |

---

## 3. Real-World Code Examples

### 3.1 Basic: Animated Checkmark Stroke

```tsx
// ui/AnimatedCheckmark.tsx
import { motion, useReducedMotion } from 'motion/react';

export interface AnimatedCheckmarkProps {
  isComplete: boolean;
}

export function AnimatedCheckmark({ isComplete }: AnimatedCheckmarkProps) {
  const prefersReduced = useReducedMotion();

  return (
    <motion.svg viewBox="0 0 24 24" className="h-6 w-6 text-emerald-600" fill="none">
      <motion.path
        d="M5 13l4 4L19 7"
        stroke="currentColor"
        strokeWidth={2.5}
        strokeLinecap="round"
        strokeLinejoin="round"
        initial={{ pathLength: 0, opacity: 0 }}
        animate={
          isComplete
            ? { pathLength: 1, opacity: 1 }
            : { pathLength: 0, opacity: 0 }
        }
        transition={prefersReduced ? { duration: 0.01 } : { duration: 0.35, ease: 'easeOut' }}
      />
    </motion.svg>
  );
}
```

### 3.2 Realistic Layered Example: Upload Progress Ring

```ts
// domain/uploadProgress.ts (Pure TypeScript — zero React)
export type UploadStatus = 'idle' | 'uploading' | 'complete' | 'error';

export interface UploadProgressState {
  ratio: number; // clamped 0..1
  percentLabel: string;
  isComplete: boolean;
}

export function deriveUploadProgress(bytesSent: number, totalBytes: number, status: UploadStatus): UploadProgressState {
  if (status === 'complete') {
    return { ratio: 1, percentLabel: '100%', isComplete: true };
  }
  const safeTotal = totalBytes > 0 ? totalBytes : 1;
  const ratio = Math.min(1, Math.max(0, bytesSent / safeTotal));
  return {
    ratio,
    percentLabel: `${Math.round(ratio * 100)}%`,
    isComplete: false,
  };
}
```

```ts
// model/useUploadRingViewModel.ts
import { useState } from 'react';
import { deriveUploadProgress, type UploadStatus } from '../domain/uploadProgress';

export function useUploadRingViewModel(totalBytes: number) {
  const [bytesSent, setBytesSent] = useState(0);
  const [status, setStatus] = useState<UploadStatus>('idle');

  const progress = deriveUploadProgress(bytesSent, totalBytes, status);

  const simulateStep = (nextBytes: number) => {
    setStatus(nextBytes >= totalBytes ? 'complete' : 'uploading');
    setBytesSent(nextBytes);
  };

  return { ...progress, status, simulateStep };
}
```

```tsx
// ui/UploadProgressRing.tsx (UI only — props in, no domain/model imports)
import { motion, useReducedMotion } from 'motion/react';

export interface UploadProgressRingProps {
  ratio: number;
  percentLabel: string;
  isComplete: boolean;
}

export function UploadProgressRing({ ratio, percentLabel, isComplete }: UploadProgressRingProps) {
  const prefersReduced = useReducedMotion();

  return (
    <div className="relative inline-flex items-center justify-center" role="progressbar" aria-valuenow={Math.round(ratio * 100)} aria-valuemin={0} aria-valuemax={100}>
      <svg viewBox="0 0 48 48" className="h-12 w-12 -rotate-90">
        <circle cx="24" cy="24" r="20" stroke="#e5e7eb" strokeWidth="4" fill="none" />
        <motion.circle
          cx="24"
          cy="24"
          r="20"
          stroke={isComplete ? '#10b981' : '#3b82f6'}
          strokeWidth="4"
          strokeLinecap="round"
          fill="none"
          initial={{ pathLength: 0 }}
          animate={{ pathLength: ratio }}
          transition={prefersReduced ? { duration: 0 } : { type: 'spring', stiffness: 180, damping: 24 }}
        />
      </svg>
      <span className="absolute text-xs font-medium">{percentLabel}</span>
    </div>
  );
}
```

### 3.3 Edge Case: `MotionValue`-Driven Scroll SVG Line (Zero Re-renders)

```tsx
// ui/ScrollSignaturePath.tsx
import { useRef } from 'react';
import { motion, useScroll, useTransform, useReducedMotion } from 'motion/react';

export function ScrollSignaturePath() {
  const containerRef = useRef<HTMLDivElement>(null);
  const prefersReduced = useReducedMotion();
  const { scrollYProgress } = useScroll({ target: containerRef, offset: ['start end', 'end start'] });
  const pathLength = useTransform(scrollYProgress, [0, 1], [0, 1]);

  return (
    <div ref={containerRef} className="h-64">
      <svg viewBox="0 0 200 60" className="w-48">
        <motion.path
          d="M10 45 Q 60 5, 110 45 T 190 20"
          fill="none"
          stroke="currentColor"
          strokeWidth={3}
          style={{ pathLength: prefersReduced ? 1 : pathLength }}
        />
      </svg>
    </div>
  );
}
```

### 3.4 Failure Mode & Fix: SVG `transformOrigin` & `vectorEffect`

- **Failure**: Rotating `<motion.rect>` inside an `<svg>` spins around the SVG canvas `(0, 0)` top-left corner instead of its own center, and scaling distorts stroke thickness.
- **Fix**: Apply `style={{ transformBox: 'fill-box', transformOrigin: 'center' }}` and `vectorEffect="non-scaling-stroke"`.

### 3.5 Modern React 19: Ref as Prop on SVG Wrapper

React 19 passes `ref` directly to function components without `forwardRef`, simplifying custom `<SvgIcon ref={ref} />` wrappers passed into `motion.create(SvgIcon)`.

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Mixing `strokeDasharray` CSS with Motion `pathLength` | Motion overwrites `stroke-dasharray` / `stroke-dashoffset` internally | Use `pathLength`, `pathOffset`, and `pathSpacing` exclusively |
| Calling `getTotalLength()` in `domain/` | `domain/` must remain pure TS without DOM/SVG nodes | Pass `0..1` ratios from `domain/` and let `motion.path` measure |
| Animating `d` between mismatched path commands | Browser/Motion cannot interpolate `M L` to `M C Q` | Match command count/types or cross-fade two `<motion.path>` elements |
| Rotating child SVG elements without `transformBox` | SVG defaults `transform-origin` to viewport `(0,0)` | Set `transformBox: 'fill-box'` and `transformOrigin: 'center'` |
| Animating 500+ complex `<motion.path>` nodes simultaneously | `getTotalLength()` + per-frame attribute writes tax main thread | Animate a single `<motion.g>` group or use Canvas/WebGL |
| Ignoring `prefers-reduced-motion` on drawing animations | Long continuous stroke sweeps can trigger distraction/fatigue | Gate `duration: 0` or show static `pathLength: 1` via `useReducedMotion()` |

---

## 5. React Internals: Beneath the Abstraction

Motion's SVG projection node reads `element.getTotalLength()` once during the **commit phase** (`componentDidMount` / ref attachment) when `pathLength` is present in `initial`, `animate`, or `style`. It stores the measured length on the visual element instance and converts normalized `0..1` updates into `stroke-dasharray` and `stroke-dashoffset` DOM attribute mutations inside `frameloop.render`—completely bypassing React's Fiber reconciliation on intermediate frames.

---

## 6. Performance, Bundling & React Compiler

- **Main-thread attribute cost**: Unlike CSS `transform` and `opacity` (compositor-only), `stroke-dashoffset` triggers **paint** (not layout) on the SVG layer. Keep animated SVG viewboxes reasonably sized and avoid heavy `filter="url(#blur)"` on animated paths.
- **Bundle size**: `motion.svg` and `motion.path` work with `<LazyMotion features={domAnimation}>` (~16 KB gzipped) when no `layout` or `drag` is needed.
- **React Compiler 1.0**: Automatically memoizes `{ pathLength: ratio }` and `transition` objects, avoiding unnecessary Motion prop comparisons when sibling props change.

---

## 7. Accessibility (a11y) & Usability

- Decorative animated SVGs (sparkles, dividers) MUST carry `aria-hidden="true"` and `focusable="false"`.
- Semantic SVGs (progress rings, status checkmarks) MUST expose `role="progressbar"` with `aria-valuenow` or `role="img"` with `<title>` / `aria-label`.
- Honor `useReducedMotion()` so users with vestibular sensitivity see instant state transitions rather than sweeping path draws.

---

## 8. Testing & Verification Patterns

Test `domain/uploadProgress.ts` as pure TypeScript, `model/useUploadRingViewModel.ts` with `renderHook`, and `ui/UploadProgressRing.tsx` with props only (`MotionGlobalConfig.skipAnimations = true` in Vitest):

```ts
// domain/uploadProgress.test.ts
import { describe, expect, it } from 'vitest';
import { deriveUploadProgress } from './uploadProgress';

describe('deriveUploadProgress', () => {
  it('clamps ratio between 0 and 1', () => {
    expect(deriveUploadProgress(150, 100, 'uploading')).toEqual({
      ratio: 1,
      percentLabel: '100%',
      isComplete: false,
    });
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React / Motion Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17 + Framer Motion 4–6** | `import { motion } from 'framer-motion'`; `forwardRef` required for custom SVG components | Upgrade imports to `motion/react` |
| **React 18 + Framer Motion 10–11** | Concurrent rendering safe; `useScroll` + `pathLength` stabilized | Prefer `MotionValue` in `style` over `useState` for scroll paths |
| **React 19.3 + Motion v15** | `import { motion } from 'motion/react'`; `ref` as regular prop; React Compiler 1.0 auto-memoizes SVG props | Remove `forwardRef` wrappers around SVG primitives |

---

## 10. Security & Hardening

- **Never inject untrusted `d` path strings or SVG markup** via `dangerouslySetInnerHTML`: raw `<svg>` can contain `<script>`, `onload`, or `javascript:` `<use href>` payloads.
- Validate any dynamic chart/shape coordinates in `domain/` with finite number checks (`Number.isFinite`) before rendering `<path d={...} />` so `NaN` never corrupts the SVG DOM.

---

## 11. Real-World Case Study

An e-signature onboarding flow renders a 3-step contract verification badge:
1. `domain/signatureRules.ts` validates stroke count and computes normalized completion (`0..1`).
2. `model/useSignatureBadgeViewModel.ts` coordinates API submission and returns `{ isSigned, progressRatio, label }`.
3. `ui/SignatureBadge.tsx` renders `<motion.path pathLength={progressRatio} />` with `useReducedMotion()`, keeping zero business logic in JSX and running at 60 fps.

---

## 12. Interview Q&A

<details>
<summary>1. Why does Motion use normalized <code>pathLength</code> (0 to 1) instead of pixel <code>strokeDashoffset</code>?</summary>

Different SVG paths and responsive viewBoxes have different pixel lengths. Motion measures `getTotalLength()` automatically and maps `0..1` to `stroke-dasharray` / `stroke-dashoffset`, making animations resolution-independent and declarative.

</details>

<details>
<summary>2. Does animating <code>pathLength</code> run on the GPU compositor thread?</summary>

No. `stroke-dashoffset` triggers a **paint** step on the SVG's layer rather than pure compositor-only `transform`/`opacity`. It does not trigger layout reflow, so it is fast for icons and rings, but you should avoid animating hundreds of large paths at once.

</details>

<details>
<summary>3. Why did my <code>motion.rect</code> rotate around the top-left of the SVG instead of its center?</summary>

SVG elements default `transform-origin` to `(0, 0)` of the SVG viewport. Set `style={{ transformBox: 'fill-box', transformOrigin: 'center' }}` so transformations anchor to the element's own bounding box.

</details>

<details>
<summary>4. How do you tie an SVG path drawing animation to scroll without re-rendering React?</summary>

Use `const { scrollYProgress } = useScroll({ target })` and pass the resulting `MotionValue` directly into `style={{ pathLength: scrollYProgress }}` on `<motion.path>`. Motion updates the DOM attribute in `requestAnimationFrame` without React state updates.

</details>

<details>
<summary>5. Can Motion morph any two SVG <code>d</code> strings automatically?</summary>

No. Native string interpolation only works when both `d` strings have identical command counts and types. For arbitrary shape morphing, interpolate with a geometry library (like `flubber`) inside `useTransform`, or cross-fade two `<motion.path>` elements.

</details>

<details>
<summary>6. Where should <code>deriveUploadProgress</code> live vs <code>motion.circle</code>?</summary>

`deriveUploadProgress` lives in `domain/` as pure TypeScript (easy to unit-test with zero DOM). `motion.circle` and `pathLength` live strictly in `ui/`, receiving only primitive props.

</details>

<details>
<summary>7. What happens if you set CSS <code>stroke-dasharray</code> on a <code>motion.path</code> that also animates <code>pathLength</code>?</summary>

They conflict because Motion computes and writes `stroke-dasharray` and `stroke-dashoffset` to implement `pathLength`, `pathOffset`, and `pathSpacing`. Use Motion's props instead of manual CSS dash rules.

</details>

<details>
<summary>8. How should SVG path animations behave under <code>prefers-reduced-motion</code>?</summary>

Check `useReducedMotion()` in `ui/` (or wrap the app in `<MotionConfig reducedMotion="user">`) and set `duration: 0` or render the final static `pathLength` immediately, preserving state clarity without sweeping motion.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Build a Reduced-Motion-Aware Animated Checkmark</summary>

Create `ui/StatusCheck.tsx` that takes `{ checked: boolean }` and draws a checkmark using `motion.path` `pathLength` when `checked` is true, snapping instantly when `useReducedMotion()` returns `true`.

```tsx
import { motion, useReducedMotion } from 'motion/react';

export function StatusCheck({ checked }: { checked: boolean }) {
  const reduced = useReducedMotion();
  return (
    <svg viewBox="0 0 24 24" className="h-5 w-5" fill="none" aria-hidden="true">
      <motion.path
        d="M5 13l4 4L19 7"
        stroke="currentColor"
        strokeWidth={2}
        initial={{ pathLength: 0 }}
        animate={{ pathLength: checked ? 1 : 0 }}
        transition={reduced ? { duration: 0 } : { duration: 0.25 }}
      />
    </svg>
  );
}
```

</details>

<details>
<summary>Exercise 2 (Easy): Add <code>transformBox</code> Centering to an SVG Gear</summary>

Fix a `<motion.g>` icon so it rotates 360° around its own center rather than `(0, 0)`.

```tsx
import { motion } from 'motion/react';

export function SpinningGear() {
  return (
    <svg viewBox="0 0 32 32" className="h-8 w-8" aria-label="Loading">
      <motion.rect
        x="10"
        y="10"
        width="12"
        height="12"
        rx="2"
        fill="currentColor"
        style={{ transformBox: 'fill-box', transformOrigin: 'center' }}
        animate={{ rotate: 360 }}
        transition={{ repeat: Infinity, duration: 1.2, ease: 'linear' }}
      />
    </svg>
  );
}
```

</details>

<details>
<summary>Exercise 3 (Medium): Separate Domain Ratio Logic from SVG Ring UI</summary>

Write `domain/stepRatio.ts` (`computeStepRatio(current, total)`) and `ui/StepRing.tsx` that accepts `{ ratio: number; label: string }` with zero `domain/` imports in `ui/`.

```ts
// domain/stepRatio.ts
export function computeStepRatio(current: number, total: number): number {
  if (total <= 0) return 0;
  return Math.min(1, Math.max(0, current / total));
}
```

```tsx
// ui/StepRing.tsx
import { motion } from 'motion/react';

export function StepRing({ ratio, label }: { ratio: number; label: string }) {
  return (
    <div className="inline-flex items-center gap-2">
      <svg viewBox="0 0 36 36" className="h-9 w-9 -rotate-90" aria-hidden="true">
        <motion.circle
          cx="18"
          cy="18"
          r="15"
          fill="none"
          stroke="currentColor"
          strokeWidth={3}
          animate={{ pathLength: ratio }}
        />
      </svg>
      <span>{label}</span>
    </div>
  );
}
```

</details>

<details>
<summary>Exercise 4 (Medium): Indeterminate Spinner Using <code>pathLength</code> + <code>pathOffset</code></summary>

Create an indeterminate loading ring that animates `pathLength: [0.15, 0.7, 0.15]` and `pathOffset: [0, 0.3, 1]`.

```tsx
import { motion, useReducedMotion } from 'motion/react';

export function IndeterminateRing() {
  const reduced = useReducedMotion();
  return (
    <svg viewBox="0 0 40 40" className="h-10 w-10" role="status" aria-label="Loading">
      <motion.circle
        cx="20"
        cy="20"
        r="16"
        fill="none"
        stroke="currentColor"
        strokeWidth={3}
        strokeLinecap="round"
        animate={
          reduced
            ? { pathLength: 0.75, pathOffset: 0 }
            : { pathLength: [0.15, 0.7, 0.15], pathOffset: [0, 0.3, 1] }
        }
        transition={reduced ? { duration: 0 } : { duration: 1.4, repeat: Infinity, ease: 'easeInOut' }}
      />
    </svg>
  );
}
```

</details>

<details>
<summary>Exercise 5 (Hard): Scroll-Linked Reading Progress Bar with Reduced Motion Fallback</summary>

Build a `ui/ReadingArc.tsx` using `useScroll` + `useTransform` driving `pathLength` on a `<motion.path>`, falling back to a static full arc when `useReducedMotion()` is true.

```tsx
import { motion, useReducedMotion, useScroll, useTransform } from 'motion/react';

export function ReadingArc() {
  const reduced = useReducedMotion();
  const { scrollYProgress } = useScroll();
  const pathLength = useTransform(scrollYProgress, [0, 1], [0, 1]);

  return (
    <svg viewBox="0 0 100 10" className="fixed top-0 left-0 w-full h-2" aria-hidden="true">
      <motion.path
        d="M0 5 H100"
        stroke="#2563eb"
        strokeWidth={4}
        style={{ pathLength: reduced ? 1 : pathLength }}
      />
    </svg>
  );
}
```

</details>

<details>
<summary>Exercise 6 (Hard): Safe Coordinate Validator + Dynamic Sparkline Path</summary>

Write a pure `domain/sparkline.ts` that validates numeric points with `Number.isFinite`, normalizes them to an SVG `viewBox="0 0 100 40"`, and passes the resulting `d` string to `ui/Sparkline.tsx`.

```ts
// domain/sparkline.ts
export function buildSparklinePath(values: readonly number[]): string {
  const clean = values.filter(Number.isFinite);
  if (clean.length === 0) return '';
  const min = Math.min(...clean);
  const max = Math.max(...clean);
  const span = max - min || 1;
  return clean
    .map((v, i) => {
      const x = clean.length === 1 ? 50 : (i / (clean.length - 1)) * 100;
      const y = 36 - ((v - min) / span) * 32;
      return `${i === 0 ? 'M' : 'L'}${x.toFixed(2)} ${y.toFixed(2)}`;
    })
    .join(' ');
}
```

```tsx
// ui/Sparkline.tsx
import { motion } from 'motion/react';

export function Sparkline({ d }: { d: string }) {
  if (!d) return null;
  return (
    <svg viewBox="0 0 100 40" className="h-10 w-24" aria-hidden="true">
      <motion.path d={d} fill="none" stroke="currentColor" strokeWidth={2} initial={{ pathLength: 0 }} animate={{ pathLength: 1 }} />
    </svg>
  );
}
```

</details>

---

**Navigation:** [← Previous: 09 Motion Values & Transforms](./09-motion-values-and-transforms.md) | [Module Index](./README.md) | [Next: 11 Reorder & Lists →](./11-reorder-and-lists.md)
