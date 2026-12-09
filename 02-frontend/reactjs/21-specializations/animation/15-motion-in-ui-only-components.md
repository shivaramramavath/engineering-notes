# Motion in `ui/`-Only Components (Strict Layer Separation)

- **Topic**: `21-specializations/animation`
- **React version**: React 19.3+ (Motion v15 `motion/react`)
- **Tested with**: React 19.3, Motion 15.0, Vite 8.4, TypeScript 7.0, Vitest 5.1, ESLint 10.16
- **Bundle / compiler notes**: Keeping `motion/react` strictly in `ui/` lets you test `domain/` and `model/` with zero DOM or animation runtime, and lets React Compiler 1.0 optimize `ui/` props cleanly.

---

## 1. Concept Overview

Animation libraries are seductive: once `<motion.div>` is in a component, it's tempting to drop `useQuery`, `useZustandStore`, or business thresholds right next to `animate={{ ... }}`. That creates **fat, untestable components** where you cannot test business rules without mocking `matchMedia` and `requestAnimationFrame`.

The architecture rule is absolute:
- **Animation props (`motion.div`, `initial`, `animate`, `exit`, `variants`, `transition`, `layoutId`, `whileHover`) live ONLY in `ui/`.**
- **Animation state (`isExpanded`, `shouldShake`, `progressRatio`, `activeTab`) is derived in `model/` (and pure rules in `domain/`).**

```text
domain/ (pure TS)       ──▶ Business rules: "is quota exceeded? -> shake"
   │
api/ + state/           ──▶ Server data + client UI state (Zustand / URL)
   │
model/ (ViewModel hook) ──▶ Derives { isOpen, isAlerting, progress }
   │
ui/ (motion/react)      ──▶ Pure JSX: <motion.div animate={isAlerting ? 'shake' : 'idle'} />
```

---

## 2. Key Mechanics & Architecture

Why does this boundary pay off immediately?
1. **Replaceability**: You can swap CSS transitions for Motion v15 (or vice versa) inside `ui/` without touching a single line of `domain/`, `api/`, `state/`, or `model/`.
2. **Testability**: `domain/` tests run in 1ms in Node; `model/` tests run via `renderHook` with fake APIs; `ui/` tests pass plain boolean/string props with zero providers!
3. **ESLint enforcement**: `no-restricted-imports` forbids `ui/` from importing `api/`, `state/`, `model/`, `domain/`, TanStack Query, Zustand, RHF, or Router hooks.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | `model/` derives semantic state during render; `ui/` maps semantic props to `motion/react` targets. |
| **Batching Semantics** | React 19 batches `model/` state updates so `ui/` receives a single consistent animation state snapshot. |
| **StrictMode Behavior** | Pure `ui/` components with props-only inputs remain idempotent under StrictMode double-renders. |
| **React Compiler Impact** | Compiler memoizes `variants` and callbacks across `model/` -> `ui/` boundaries automatically. |

---

## 3. Real-World Code Examples

### 3.1 Before: Fat Component Mixing Data, Business Rules, and Motion

```tsx
// ❌ ANTI-PATTERN: ui/FatQuotaBanner.tsx (Violates ESLint & architecture boundaries)
import { useQuery } from '@tanstack/react-query';
import { motion } from 'motion/react';
import { usePrefsStore } from '../state/prefsStore';

export function FatQuotaBanner() {
  const { data } = useQuery({ queryKey: ['quota'], queryFn: () => fetch('/api/quota').then((r) => r.json()) });
  const dismissed = usePrefsStore((s) => s.bannerDismissed);

  if (!data || dismissed) return null;
  const isCritical = data.used / data.limit >= 0.9; // Business rule leaked into UI!

  return (
    <motion.div animate={isCritical ? { x: [0, -6, 6, 0] } : { x: 0 }}>
      {data.used} / {data.limit}
    </motion.div>
  );
}
```

### 3.2 After: Clean Layered Separation (`domain/` -> `api/` -> `state/` -> `model/` -> `ui/`)

```ts
// domain/quotaRules.ts (Pure TypeScript — zero React, zero Motion)
export interface QuotaDto {
  used: number;
  limit: number;
}

export type QuotaSeverity = 'normal' | 'warning' | 'critical';

export function evaluateQuotaSeverity(quota: QuotaDto): QuotaSeverity {
  if (quota.limit <= 0) return 'critical';
  const ratio = quota.used / quota.limit;
  if (ratio >= 0.9) return 'critical';
  if (ratio >= 0.75) return 'warning';
  return 'normal';
}
```

```ts
// api/quotaApi.ts
import type { QuotaDto } from '../domain/quotaRules';

export interface QuotaApi {
  getQuota(): Promise<QuotaDto>;
}

export function createFakeQuotaApi(initial: QuotaDto): QuotaApi {
  return { async getQuota() { return initial; } };
}
```

```ts
// state/bannerState.ts (Client-only Zustand UI state)
import { create } from 'zustand';

export const useBannerState = create<{
  dismissed: boolean;
  dismiss: () => void;
}>((set) => ({
  dismissed: false,
  dismiss: () => set({ dismissed: true }),
}));
```

```ts
// model/useQuotaBannerViewModel.ts
import { useQuery } from '@tanstack/react-query';
import { evaluateQuotaSeverity } from '../domain/quotaRules';
import type { QuotaApi } from '../api/quotaApi';
import { useBannerState } from '../state/bannerState';

export function useQuotaBannerViewModel(api: QuotaApi) {
  const dismissed = useBannerState((s) => s.dismissed);
  const dismiss = useBannerState((s) => s.dismiss);
  const { data } = useQuery({ queryKey: ['quota'], queryFn: () => api.getQuota() });

  const severity = data ? evaluateQuotaSeverity(data) : 'normal';
  const isVisible = Boolean(data) && !dismissed;

  return {
    isVisible,
    shouldShake: severity === 'critical',
    label: data ? `${data.used} / ${data.limit}` : '',
    onDismiss: dismiss,
  };
}
```

```tsx
// ui/QuotaBanner.tsx (UI ONLY — props in, events out, zero forbidden imports)
import { AnimatePresence, motion, useReducedMotion } from 'motion/react';

export interface QuotaBannerProps {
  isVisible: boolean;
  shouldShake: boolean;
  label: string;
  onDismiss: () => void;
}

export function QuotaBanner({ isVisible, shouldShake, label, onDismiss }: QuotaBannerProps) {
  const reduced = useReducedMotion();

  return (
    <AnimatePresence>
      {isVisible ? (
        <motion.div
          role="status"
          initial={{ opacity: 0, y: -8 }}
          animate={{ opacity: 1, y: 0, x: shouldShake && !reduced ? [0, -6, 6, 0] : 0 }}
          exit={{ opacity: 0, y: -8 }}
          className="flex items-center justify-between rounded border bg-amber-50 p-3"
        >
          <span>{label}</span>
          <button type="button" onClick={onDismiss}>Dismiss</button>
        </motion.div>
      ) : null}
    </AnimatePresence>
  );
}
```

### 3.3 Thin Container Wiring (`model/QuotaBannerContainer.tsx`)

```tsx
// model/QuotaBannerContainer.tsx
import type { QuotaApi } from '../api/quotaApi';
import { useQuotaBannerViewModel } from './useQuotaBannerViewModel';
import { QuotaBanner } from '../ui/QuotaBanner';

export function QuotaBannerContainer({ api }: { api: QuotaApi }) {
  const vm = useQuotaBannerViewModel(api);
  return <QuotaBanner {...vm} />;
}
```

### 3.4 Edge Case: Local Purely-Visual State in `ui/`

Is `useState` *ever* allowed in `ui/`? Yes—for **purely visual ephemeral state** that has zero business meaning, such as `isHovered` or a local tooltip open state, while business-meaningful animation triggers (`shouldShake`, `isSubmitted`, `stepIndex`) come from `model/`.

### 3.5 Failure Mode & Fix: Passing Motion `variants` from `domain/`

- **Failure**: Returning `{ x: [0, -6, 6, 0] }` or `{ transition: { type: 'spring' } }` from `domain/` couples pure business logic to Motion's prop schema.
- **Fix**: Return semantic enums (`severity: 'critical' | 'normal'`, `shouldShake: boolean`) from `domain/`/`model/` and let `ui/` map semantics to Motion `variants`.

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Importing `useQuery` or Zustand inside `ui/` | Couples animation presentation to network/store lifecycles | Move hooks to `model/` and pass plain props to `ui/` |
| Returning `motion` keyframe arrays from `domain/` | Leaks presentation library details into pure domain TS | Return semantic booleans/enums (`shouldShake`, `phase`) |
| Computing business thresholds inside `animate={...}` JSX | Untestable without rendering DOM + Motion | Compute thresholds in `domain/` pure functions |
| Importing `framer-motion` alongside `motion/react` | Duplicates or confuses bundle imports | Standardize on `motion/react` in `ui/` |
| Skipping `eslint` `no-restricted-imports` rules | Architecture boundaries erode over time | Enforce `**/ui/**` import bans in `eslint.config.js` |
| Putting `fetch()` inside `onAnimationComplete` in `ui/` | Mixes side-effect networking with visual callbacks | Pass `onEnterComplete` callback prop from `model/` |

---

## 5. React Internals: Beneath the Abstraction

By keeping `ui/` components pure functions of props (`QuotaBannerProps`), React's reconciler and React Compiler 1.0 see deterministic inputs. When `model/` updates `shouldShake` from `false` to `true`, only the props diff reaches `QuotaBanner`, which passes the updated `animate` target to `motion.div` without re-running queries or store subscriptions inside the animated subtree.

---

## 6. Performance, Bundling & React Compiler

- **Tree-shaking**: Non-UI test suites (`domain/` and `model/`) never import `motion/react`, keeping unit test startup under a few milliseconds.
- **React Compiler 1.0**: Automatically memoizes `QuotaBanner` and its inline `initial`/`animate`/`exit` objects.

---

## 7. Accessibility (a11y) & Usability

- `ui/` components remain responsible for ARIA roles (`role="status"`, `aria-expanded`), keyboard focus, and `useReducedMotion()`, while `model/` supplies semantic text and callbacks.

---

## 8. Testing & Verification Patterns

```tsx
// ui/QuotaBanner.test.tsx (Props only — zero QueryClient, zero Zustand!)
import { describe, expect, it, vi } from 'vitest';
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { MotionGlobalConfig } from 'motion/react';
import { QuotaBanner } from './QuotaBanner';

describe('QuotaBanner', () => {
  it('renders label and calls onDismiss', async () => {
    MotionGlobalConfig.skipAnimations = true;
    const onDismiss = vi.fn();
    render(<QuotaBanner isVisible={true} shouldShake={true} label="95 / 100" onDismiss={onDismiss} />);
    expect(screen.getByRole('status')).toHaveTextContent('95 / 100');
    await userEvent.click(screen.getByRole('button', { name: 'Dismiss' }));
    expect(onDismiss).toHaveBeenCalledTimes(1);
    MotionGlobalConfig.skipAnimations = false;
  });
});
```

Running ESLint on `ui/FatQuotaBanner.tsx` (the anti-pattern above) fails immediately:

```text
Output:
error  UI components cannot call TanStack Query  no-restricted-imports
error  UI components cannot import api/, state/, model/, or domain/ business rules  no-restricted-imports
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React / Architecture Era | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17 (Container/Presentational)** | `forwardRef` boilerplate around animated `ui/` components | Keep props-only UI; drop `forwardRef` in React 19 |
| **React 18 (Hooks era)** | Custom hooks often leaked into `ui/` components | Move `useQuery`/Zustand hooks into `model/` view-models |
| **React 19.3 + ESLint 10 Flat Config** | Automated `no-restricted-imports` + React Compiler 1.0 | Enforce `ui/` purity in CI; `motion/react` lives strictly in `ui/` |

---

## 10. Security & Hardening

- **Sanitized props**: `ui/` never reads `window.location` or `localStorage` directly; `model/` validates URL/storage inputs via `domain/` Zod schemas before passing safe strings to animated `ui/` components.

---

## 11. Real-World Case Study

A SaaS billing team migrated a 400-line `PricingModal.tsx` (which mixed Stripe checkout mutations, promo-code Zod validation, Zustand currency state, and 6 `<motion.div>` spring transitions) into `domain/pricingRules.ts`, `api/billingApi.ts`, `model/usePricingModalViewModel.ts`, and `ui/PricingModal.tsx`. Unit test time dropped from 4.2s (with mocked QueryClient + MSW) to 180ms for `ui/` props-only tests + 4ms for `domain/` rules.

---

## 12. Interview Q&A

<details>
<summary>1. Why should <code>motion/react</code> live strictly in <code>ui/</code> and never in <code>domain/</code> or <code>model/</code>?</summary>

`motion/react` is a DOM presentation detail. Keeping it in `ui/` ensures `domain/` stays pure TypeScript, `model/` stays testable with `renderHook` without DOM animation mocks, and you can swap animation engines without rewriting business logic.

</details>

<details>
<summary>2. Where should animation state (like <code>shouldShake</code> or <code>isExpanded</code>) be derived?</summary>

In `model/` (using pure rules from `domain/`). `ui/` simply receives boolean/enum props and maps them to `initial`, `animate`, `exit`, and `variants`.

</details>

<details>
<summary>3. Is <code>useState</code> ever allowed inside a <code>ui/</code> component?</summary>

Yes, only for purely visual ephemeral UI state (e.g., `isTooltipHovered`) that has zero business rules, API calls, or store persistence.

</details>

<details>
<summary>4. How do you enforce that <code>ui/</code> components never import Zustand or TanStack Query?</summary>

Use ESLint 10's `no-restricted-imports` rule targeting `**/ui/**/*.{ts,tsx}` and `dependency-cruiser` in CI to fail builds on forbidden imports.

</details>

<details>
<summary>5. Why shouldn't <code>domain/</code> return Motion transition objects like <code>{ stiffness: 300 }</code>?</summary>

Spring stiffness and durations are visual design-system choices, not domain invariants. Return semantic states (`'critical' | 'normal'`) from `domain/` and keep spring configs in `ui/`.

</details>

<details>
<summary>6. How do you test an animated <code>ui/</code> component without setting up QueryClient or Router?</summary>

Because `ui/` accepts plain props only, render `<QuotaBanner isVisible={true} shouldShake={true} label="95 / 100" onDismiss={vi.fn()} />` directly in `@testing-library/react` with `MotionGlobalConfig.skipAnimations = true`.

</details>

<details>
<summary>7. What is a "thin container" in <code>model/</code>?</summary>

A 3-line wrapper component (e.g., `QuotaBannerContainer`) that calls `const vm = useQuotaBannerViewModel(api)` and returns `<QuotaBanner {...vm} />`, keeping all JSX markup in `ui/`.

</details>

<details>
<summary>8. How do <code>onAnimationComplete</code> callbacks respect layer boundaries?</summary>

`model/` passes an `onExitComplete` or `onEnterComplete` callback prop into `ui/`, and `ui/` wires it directly to `<AnimatePresence onExitComplete={onExitComplete}>` without knowing what side effect runs.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Spot the Layer Violation in a Motion Component</summary>

Identify the two forbidden imports in a `ui/CartBadge.tsx` that imports `useCartStore` and `evaluateDiscount` from `domain/`, and fix the signature to accept `{ count: number; hasDiscount: boolean }`.

```tsx
// ui/CartBadge.tsx (Fixed)
import { motion } from 'motion/react';

export function CartBadge({ count, hasDiscount }: { count: number; hasDiscount: boolean }) {
  return (
    <motion.span animate={{ scale: hasDiscount ? 1.1 : 1 }} className="rounded-full bg-blue-600 px-2 text-white">
      {count}
    </motion.span>
  );
}
```

</details>

<details>
<summary>Exercise 2 (Easy): Extract Pure Domain Rule from Animated Form Error</summary>

Move `attempts >= 3` out of `<motion.div animate={attempts >= 3 ? ...}>` into `domain/loginRules.ts`.

```ts
// domain/loginRules.ts
export function shouldLockForm(attempts: number): boolean {
  return attempts >= 3;
}
```

</details>

<details>
<summary>Exercise 3 (Medium): Build a Props-Only Animated Accordion in <code>ui/</code></summary>

Create `ui/AccordionPanel.tsx` accepting `{ isOpen: boolean; title: string; onToggle: () => void; children: ReactNode }` using `AnimatePresence` and `motion.div`.

```tsx
import type { ReactNode } from 'react';
import { AnimatePresence, motion } from 'motion/react';

export function AccordionPanel({
  isOpen,
  title,
  onToggle,
  children,
}: {
  isOpen: boolean;
  title: string;
  onToggle: () => void;
  children: ReactNode;
}) {
  return (
    <div className="border rounded">
      <button type="button" aria-expanded={isOpen} onClick={onToggle} className="w-full p-3 text-left font-medium">
        {title}
      </button>
      <AnimatePresence initial={false}>
        {isOpen ? (
          <motion.div
            initial={{ height: 0, opacity: 0 }}
            animate={{ height: 'auto', opacity: 1 }}
            exit={{ height: 0, opacity: 0 }}
            className="overflow-hidden px-3 pb-3"
          >
            {children}
          </motion.div>
        ) : null}
      </AnimatePresence>
    </div>
  );
}
```

</details>

<details>
<summary>Exercise 4 (Medium): Write a View-Model Hook Deriving Animation Props</summary>

Write `model/useSaveButtonViewModel.ts` that tracks `'idle' | 'saving' | 'saved'` and returns `{ label, isPulseActive, onSave }`.

```ts
import { useState } from 'react';

export function useSaveButtonViewModel(saveFn: () => Promise<void>) {
  const [status, setStatus] = useState<'idle' | 'saving' | 'saved'>('idle');
  const onSave = async () => {
    setStatus('saving');
    await saveFn();
    setStatus('saved');
  };
  return {
    label: status === 'saving' ? 'Saving...' : status === 'saved' ? 'Saved' : 'Save',
    isPulseActive: status === 'saving',
    onSave,
  };
}
```

</details>

<details>
<summary>Exercise 5 (Hard): Write a Props-Only Vitest Test for <code>ui/QuotaBanner.tsx</code></summary>

Test `QuotaBanner` without any providers, asserting `onDismiss` fires when clicked.

```tsx
import { describe, expect, it, vi } from 'vitest';
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { MotionGlobalConfig } from 'motion/react';
import { QuotaBanner } from './QuotaBanner';

it('renders and dismisses cleanly', async () => {
  MotionGlobalConfig.skipAnimations = true;
  const onDismiss = vi.fn();
  render(<QuotaBanner isVisible={true} shouldShake={false} label="50 / 100" onDismiss={onDismiss} />);
  await userEvent.click(screen.getByRole('button', { name: 'Dismiss' }));
  expect(onDismiss).toHaveBeenCalledOnce();
  MotionGlobalConfig.skipAnimations = false;
});
```

</details>

<details>
<summary>Exercise 6 (Hard): Write an ESLint Flat Config Rule Blocking <code>model/</code> Imports in <code>ui/</code></summary>

Configure `eslint.config.js` to forbid `**/ui/**/*.{ts,tsx}` from importing `**/model/**` or `@tanstack/react-query`.

```js
export default [
  {
    files: ['**/ui/**/*.{ts,tsx}'],
    rules: {
      'no-restricted-imports': [
        'error',
        {
          patterns: [{ group: ['**/model/**', '**/domain/**', '**/api/**', '**/state/**'] }],
          paths: [{ name: '@tanstack/react-query' }, { name: 'zustand' }],
        },
      ],
    },
  },
];
```

</details>

---

**Navigation:** [← Previous: 14 Accessibility & Reduced Motion](./14-accessibility-and-reduced-motion.md) | [Module Index](./README.md) | [Next: 16 Animation State Machines →](./16-animation-state-machines.md)
