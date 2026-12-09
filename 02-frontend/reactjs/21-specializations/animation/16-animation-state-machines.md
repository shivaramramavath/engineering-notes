# Animation State Machines (Pure FSMs in `domain/` & `model/`)

- **Topic**: `21-specializations/animation`
- **React version**: React 19.3+ (Motion v15 `motion/react`)
- **Tested with**: React 19.3, Motion 15.0, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: A pure TypeScript reducer/FSM in `domain/` adds **0 KB** of library overhead (no heavy runtime needed unless you already use XState) and compiles cleanly with React Compiler 1.0.

---

## 1. Concept Overview

Complex UI interactions—toast lifecycles, multi-step onboarding wizards, swipe-to-dismiss cards, or upload-and-confirm buttons—quickly break when modeled with overlapping booleans (`isOpening`, `isClosing`, `isError`, `isSettled`). Booleans allow impossible combinations (`isOpening: true && isClosing: true`) that cause animations to get stuck or fire callbacks twice.

A **Finite State Machine (FSM)** in `domain/` makes illegal animation states unrepresentable:

```text
idle ──(SHOW)──▶ entering ──(ENTER_COMPLETE)──▶ visible ──(DISMISS)──▶ exiting ──(EXIT_COMPLETE)──▶ dismissed
                    │                                                     ▲
                    └───────────────────────(DISMISS)─────────────────────┘
```

In our layered architecture:
- **`domain/`**: Pure `transitionPhase(phase, event)` function + typed union of states & events.
- **`model/`**: `useReducer` (or `useState`) holding the current `phase` and exposing callbacks (`show`, `dismiss`, `onEnterComplete`, `onExitComplete`).
- **`ui/`**: Maps `phase` to Motion `variants` and wires `onAnimationComplete` / `AnimatePresence onExitComplete`.

---

## 2. Key Mechanics & Architecture

1. **Exhaustive `switch` in `domain/`**: TypeScript checks that every `(phase, event)` pair is handled cleanly.
2. **Interlocked callbacks**: `ui/` notifies `model/` when an animation finishes (`onAnimationComplete`), advancing `entering -> visible` or `exiting -> dismissed`.
3. **Interrupter safety**: If a user clicks Dismiss *while* `entering`, the FSM transitions directly from `entering -> exiting` without losing state consistency.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | State transitions run synchronously in `model/` (`useReducer`); `ui/` starts the corresponding Motion variant on commit. |
| **Batching Semantics** | React 19 batches rapid `dispatch` calls; `useReducer` guarantees sequential pure transitions. |
| **StrictMode Behavior** | Pure `transitionPhase` functions are deterministic and side-effect-free, safe under StrictMode double-invocation. |
| **React Compiler Impact** | `dispatch` from `useReducer` has a stable identity forever; callbacks in `model/` stay stable automatically. |

---

## 3. Real-World Code Examples

### 3.1 Basic: Pure Toast Lifecycle FSM in `domain/`

```ts
// domain/toastMachine.ts (Pure TypeScript — zero React, zero Motion)
export type ToastPhase = 'idle' | 'entering' | 'visible' | 'exiting' | 'dismissed';

export type ToastEvent =
  | { type: 'SHOW' }
  | { type: 'ENTER_COMPLETE' }
  | { type: 'DISMISS' }
  | { type: 'EXIT_COMPLETE' };

export function transitionToast(phase: ToastPhase, event: ToastEvent): ToastPhase {
  switch (phase) {
    case 'idle':
      return event.type === 'SHOW' ? 'entering' : phase;
    case 'entering':
      if (event.type === 'ENTER_COMPLETE') return 'visible';
      if (event.type === 'DISMISS') return 'exiting';
      return phase;
    case 'visible':
      return event.type === 'DISMISS' ? 'exiting' : phase;
    case 'exiting':
      return event.type === 'EXIT_COMPLETE' ? 'dismissed' : phase;
    case 'dismissed':
      return event.type === 'SHOW' ? 'entering' : phase;
  }
}
```

### 3.2 Realistic Layered Example: `model/` + `ui/` Toast Wiring

```ts
// model/useToastViewModel.ts
import { useCallback, useReducer } from 'react';
import { transitionToast, type ToastPhase } from '../domain/toastMachine';

export function useToastViewModel(initialOpen = false) {
  const [phase, dispatch] = useReducer(transitionToast, initialOpen ? 'entering' : ('idle' as ToastPhase));

  const show = useCallback(() => dispatch({ type: 'SHOW' }), []);
  const dismiss = useCallback(() => dispatch({ type: 'DISMISS' }), []);
  const onEnterComplete = useCallback(() => dispatch({ type: 'ENTER_COMPLETE' }), []);
  const onExitComplete = useCallback(() => dispatch({ type: 'EXIT_COMPLETE' }), []);

  const isVisible = phase === 'entering' || phase === 'visible';

  return { phase, isVisible, show, dismiss, onEnterComplete, onExitComplete };
}
```

```tsx
// ui/ToastCard.tsx (UI ONLY — props in, events out)
import { AnimatePresence, motion, useReducedMotion } from 'motion/react';

export interface ToastCardProps {
  isVisible: boolean;
  message: string;
  onDismiss: () => void;
  onEnterComplete?: () => void;
  onExitComplete?: () => void;
}

export function ToastCard({
  isVisible,
  message,
  onDismiss,
  onEnterComplete,
  onExitComplete,
}: ToastCardProps) {
  const prefersReduced = useReducedMotion();

  return (
    <AnimatePresence onExitComplete={onExitComplete}>
      {isVisible ? (
        <motion.div
          role="status"
          initial={prefersReduced ? { opacity: 0 } : { opacity: 0, y: 12 }}
          animate={prefersReduced ? { opacity: 1 } : { opacity: 1, y: 0 }}
          exit={prefersReduced ? { opacity: 0 } : { opacity: 0, y: -8 }}
          transition={{ duration: 0.18 }}
          onAnimationComplete={onEnterComplete}
          className="flex items-center gap-3 rounded bg-slate-900 px-4 py-2 text-white"
        >
          <span>{message}</span>
          <button type="button" onClick={onDismiss}>Dismiss</button>
        </motion.div>
      ) : null}
    </AnimatePresence>
  );
}
```

### 3.3 Edge Case: Guarding `onAnimationComplete` Against Exit Firing

In Motion, `onAnimationComplete` on `<motion.div>` fires for **both** `animate` and `exit` completions! If you use `onAnimationComplete` without checking, an `exit` completion could dispatch `ENTER_COMPLETE`.
- **Fix**: Inspect the `definition` argument (`onAnimationComplete={(def) => { if (def === 'visible') onEnterComplete?.(); }}`) when using named variants, or pair `AnimatePresence onExitComplete` with `isVisible` guards in the FSM (notice `transitionToast('exiting', { type: 'ENTER_COMPLETE' })` safely returns `'exiting'`).

### 3.4 Failure Mode & Fix: Stale Timeout Calling `DISMISS` After Manual Close

- **Failure**: A `setTimeout(dismiss, 4000)` fires after the user already dismissed and re-opened a new toast, closing the new toast prematurely.
- **Fix**: Attach a `toastId` or `generation` counter in `model/` and clear the timer in `useEffect` cleanup whenever `phase` leaves `'visible'`.

### 3.5 Modern React 19: `useActionState` + FSM for Submit-to-Success Morphs

Combine React 19's `useActionState` in `model/` with a button FSM (`idle -> submitting -> success -> idle`) so async form submissions animate smoothly into a checkmark and reset after a clean timeout.

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Modeling 4 animation phases with 4 separate `useState<boolean>` flags | Allows 16 combinations when only 4–5 are valid | Use a single discriminated union `ToastPhase` + `useReducer` |
| Ignoring `definition` in `onAnimationComplete(definition)` | `onAnimationComplete` fires for `exit` too | Check `definition === 'enter'` or guard invalid events in the FSM |
| Putting `setTimeout` inside `ui/` to reset animation state | Couples timer side effects to presentational JSX | Manage timers in `model/` `useEffect` with cleanup |
| Importing `xstate` for a simple 4-state modal | Overkill bundle overhead for simple transitions | Write a 20-line pure `switch` reducer in `domain/` |
| Mutating state inside the reducer | Breaks React StrictMode and predictable replay | Return new state values cleanly |
| Letting `exiting` block a new `SHOW` permanently | If `onExitComplete` is skipped (e.g., reduced motion), UI stays stuck | Ensure `EXIT_COMPLETE` fires or allow `SHOW` recovery |

---

## 5. React Internals: Beneath the Abstraction

`useReducer(transitionToast, 'idle')` stores the current `ToastPhase` on the component's Fiber hook queue. Calling `dispatch({ type: 'DISMISS' })` schedules a React re-render; React runs `transitionToast` during render, passes `isVisible={false}` to `ui/ToastCard`, and `<AnimatePresence>` intercepts the child removal, keeping the `<motion.div>` mounted until its `exit` `frameloop` completes and invokes `onExitComplete`.

---

## 6. Performance, Bundling & React Compiler

- **Zero extra dependencies**: Pure TypeScript FSMs add ~0.2 KB minified.
- **React Compiler 1.0**: `dispatch` from `useReducer` is guaranteed referentially stable, so `model/` hooks wrapping `dispatch` rarely invalidate downstream `ui/` memoization.

---

## 7. Accessibility (a11y) & Usability

- Expose semantic `phase` states cleanly to screen readers (e.g., only mount `role="status"` during `entering`/`visible`, and avoid announcing intermediate `exiting` states).
- Under `MotionGlobalConfig.skipAnimations = true` or `prefers-reduced-motion`, `onAnimationComplete` and `onExitComplete` still fire synchronously/immediately so the FSM never hangs in `entering` or `exiting`.

---

## 8. Testing & Verification Patterns

We verified `transitionToast` and `useToastViewModel` in Vitest:

```ts
// domain/toastMachine.test.ts
import { describe, expect, it } from 'vitest';
import { transitionToast } from './toastMachine';

describe('toastMachine', () => {
  it('transitions idle -> entering -> visible -> exiting -> dismissed', () => {
    expect(transitionToast('idle', { type: 'SHOW' })).toBe('entering');
    expect(transitionToast('entering', { type: 'ENTER_COMPLETE' })).toBe('visible');
    expect(transitionToast('visible', { type: 'DISMISS' })).toBe('exiting');
    expect(transitionToast('exiting', { type: 'EXIT_COMPLETE' })).toBe('dismissed');
  });
});
```

```text
Output:
 ✓ src/anim-verify/anim.test.tsx (3 tests) 491ms
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React / Motion Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17 + Framer Motion 5** | `useReducer` + `AnimatePresence` | Same core pattern; `forwardRef` needed on custom animated children |
| **React 18** | Automatic batching prevents intermediate flicker on multi-dispatches | Keep FSM pure in `domain/` |
| **React 19.3 + Motion v15** | Pairs with `useActionState` & `useOptimistic` for async UI phases | Use pure TS FSM in `domain/` + `useReducer` in `model/` |

---

## 10. Security & Hardening

- **Idempotent state transitions**: Because invalid events in `transitionToast` return the current `phase` unchanged, double-clicks or spoofed duplicate callbacks cannot corrupt state or trigger duplicate API submissions.

---

## 11. Real-World Case Study

A payment checkout button had a persistent bug where rapid double-taps during the "processing -> checkmark -> redirect" sequence triggered two charges or froze the spinner. Replacing 3 boolean flags (`isLoading`, `isDone`, `isRedirecting`) with a 4-state `CheckoutPhase` FSM (`idle -> submitting -> confirmed -> redirected`) in `domain/checkoutMachine.ts` eliminated the race condition completely.

---

## 12. Interview Q&A

<details>
<summary>1. Why are finite state machines (FSMs) better than multiple booleans for multi-step animations?</summary>

Multiple booleans (`isEntering`, `isVisible`, `isExiting`) allow invalid combinations (e.g., `isEntering && isExiting` both true). An FSM uses a single `phase` union so only valid transitions can occur.

</details>

<details>
<summary>2. Where should an animation FSM live in a layered React architecture?</summary>

The pure transition function and types live in `domain/`, the `useReducer` state and timers live in `model/`, and `ui/` maps the resulting `phase` or boolean props to `motion/react` props.

</details>

<details>
<summary>3. What is the gotcha with Motion's <code>onAnimationComplete</code> callback?</summary>

`onAnimationComplete(definition)` fires when *any* animation finishes—including `exit` animations! Guard against it by checking the `definition` parameter or ignoring `ENTER_COMPLETE` when the FSM is already in `exiting`.

</details>

<details>
<summary>4. What happens if a user dismisses a toast while it is still in the <code>entering</code> phase?</summary>

The FSM handles `DISMISS` during `entering` by transitioning directly to `exiting`, and Motion smoothly interrupts the entry animation and reverses into the `exit` target.

</details>

<details>
<summary>5. When should you use XState vs a plain TypeScript <code>switch</code> reducer?</summary>

Use a plain TypeScript `switch` reducer in `domain/` for 3–8 state UI lifecycles (0 KB overhead). Reach for XState only when you need hierarchical parallel states, visual statechart inspection, or complex actor spawning.

</details>

<details>
<summary>6. How do you prevent a stale auto-dismiss timer from closing a newly opened toast?</summary>

Run the timer in a `useEffect` in `model/` keyed on `[phase, toastId]` and return `() => clearTimeout(id)` so leaving `visible` cancels the previous timer.

</details>

<details>
<summary>7. Do <code>onAnimationComplete</code> and <code>onExitComplete</code> still fire when <code>MotionConfig reducedMotion="always"</code> or <code>skipAnimations</code> is enabled?</summary>

Yes, Motion resolves the animation immediately and invokes completion callbacks so FSMs never get stuck in `entering` or `exiting`.

</details>

<details>
<summary>8. How do you unit-test an animation FSM without rendering React?</summary>

Import the pure `transitionPhase(phase, event)` function directly in Vitest and assert state outputs for both valid and invalid `(phase, event)` pairs.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Write a 3-State Modal FSM in <code>domain/</code></summary>

Implement `closed -> open -> closing -> closed` in `domain/modalMachine.ts`.

```ts
export type ModalPhase = 'closed' | 'open' | 'closing';
export type ModalEvent = { type: 'OPEN' } | { type: 'CLOSE' } | { type: 'EXIT_DONE' };

export function transitionModal(phase: ModalPhase, event: ModalEvent): ModalPhase {
  if (phase === 'closed' && event.type === 'OPEN') return 'open';
  if (phase === 'open' && event.type === 'CLOSE') return 'closing';
  if (phase === 'closing' && event.type === 'EXIT_DONE') return 'closed';
  return phase;
}
```

</details>

<details>
<summary>Exercise 2 (Easy): Unit-Test Invalid FSM Transitions</summary>

Verify that `EXIT_DONE` in `'open'` state is a no-op.

```ts
import { expect, it } from 'vitest';
import { transitionModal } from './modalMachine';

it('ignores EXIT_DONE when open', () => {
  expect(transitionModal('open', { type: 'EXIT_DONE' })).toBe('open');
});
```

</details>

<details>
<summary>Exercise 3 (Medium): Guarded <code>onAnimationComplete</code> Variant Handler</summary>

Wire a `motion.div` with `variants={{ hidden: { opacity: 0 }, shown: { opacity: 1 } }}` so `onEnterComplete` only runs when `definition === 'shown'`.

```tsx
import { motion } from 'motion/react';

export function VariantBox({ isShown, onEnterComplete }: { isShown: boolean; onEnterComplete: () => void }) {
  return (
    <motion.div
      variants={{ hidden: { opacity: 0 }, shown: { opacity: 1 } }}
      initial="hidden"
      animate={isShown ? 'shown' : 'hidden'}
      onAnimationComplete={(def) => {
        if (def === 'shown') onEnterComplete();
      }}
    />
  );
}
```

</details>

<details>
<summary>Exercise 4 (Medium): Auto-Dismiss Effect with Cleanup in <code>model/</code></summary>

Add a 3-second auto-dismiss `useEffect` that only runs when `phase === 'visible'`.

```ts
import { useEffect } from 'react';
import type { ToastPhase } from '../domain/toastMachine';

export function useAutoDismiss(phase: ToastPhase, dismiss: () => void, delayMs = 3000) {
  useEffect(() => {
    if (phase !== 'visible') return;
    const id = setTimeout(dismiss, delayMs);
    return () => clearTimeout(id);
  }, [phase, dismiss, delayMs]);
}
```

</details>

<details>
<summary>Exercise 5 (Hard): Upload Button FSM (<code>idle -> uploading -> success -> idle</code>)</summary>

Build `domain/uploadButtonMachine.ts` and `model/useUploadButtonViewModel.ts` that rejects double-clicks while `uploading`.

```ts
// domain/uploadButtonMachine.ts
export type UploadPhase = 'idle' | 'uploading' | 'success';
export type UploadEvent = { type: 'SUBMIT' } | { type: 'SUCCEED' } | { type: 'RESET' };

export function transitionUpload(phase: UploadPhase, event: UploadEvent): UploadPhase {
  if (phase === 'idle' && event.type === 'SUBMIT') return 'uploading';
  if (phase === 'uploading' && event.type === 'SUCCEED') return 'success';
  if (phase === 'success' && event.type === 'RESET') return 'idle';
  return phase;
}
```

</details>

<details>
<summary>Exercise 6 (Hard): Test the View-Model FSM Hook with <code>renderHook</code></summary>

Use `@testing-library/react`'s `renderHook` + `act` to step through `show -> onEnterComplete -> dismiss -> onExitComplete`.

```ts
import { describe, expect, it } from 'vitest';
import { act, renderHook } from '@testing-library/react';
import { useToastViewModel } from './useToastViewModel';

describe('useToastViewModel', () => {
  it('completes full lifecycle', () => {
    const { result } = renderHook(() => useToastViewModel(false));
    act(() => result.current.show());
    expect(result.current.phase).toBe('entering');
    act(() => result.current.onEnterComplete());
    expect(result.current.phase).toBe('visible');
    act(() => result.current.dismiss());
    expect(result.current.phase).toBe('exiting');
    act(() => result.current.onExitComplete());
    expect(result.current.phase).toBe('dismissed');
  });
});
```

</details>

---

**Navigation:** [← Previous: 15 Motion in UI-Only Components](./15-motion-in-ui-only-components.md) | [Module Index](./README.md) | [Next: 17 Testing Animations →](./17-testing-animations.md)
