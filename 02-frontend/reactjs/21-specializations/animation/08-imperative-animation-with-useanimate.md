# Imperative Animation with `useAnimate`

- **Topic**: `21-specializations/animation`
- **React version**: React 19+
- **Tested with**: React 19.3, Motion 15.0.1, Vite 8.4, Vitest 5.1, TypeScript 5.9
- **Bundle / compiler notes**: `useAnimate` and standalone `animate` are lightweight and work on plain HTML/SVG elements—no `motion.*` wrapper required! React Compiler 1.0 preserves `scope` and `animate` stability automatically.

---

## 1. Concept Overview

Declarative `animate` props shine when animation is driven by **state** (`isOpen`, `activeTab`). But some animations are **event-driven sequences**: "when the user clicks Save, shrink the button, await the API call, then pulse green and shake if it failed."

**`useAnimate()`** returns `[scope, animate]`:
- **`scope`**: A React `ref` attached to the container element. Selectors passed to `animate(".badge", ...)` are automatically scoped to `scope.current` (never leaking across other component instances).
- **`animate`**: An async function returning `AnimationPlaybackControls` (`await animate(...)`, `.stop()`, `.pause()`, `.play()`). All active animations started through `useAnimate` are **automatically cleaned up on unmount**.

```text
Event (onClick) ──▶ ui/ handleSave()
                       ├─ await animate(scope.current, { scale: 0.96 })
                       ├─ await onSave()  (delegated to model/ / api/)
                       └─ await animate(scope.current, { scale: [0.96, 1.04, 1] })
```

In our layered architecture, **`model/`** owns the async `onSave()` business workflow, while **`ui/`** owns `useAnimate()` and visual sequencing.

---

## 2. Key Mechanics & Architecture

### `useAnimate()` vs Standalone `animate()`
- **`useAnimate()`** (inside React `ui/` components): Scopes CSS selectors to `scope.current` and cancels all in-flight animations when the component unmounts.
- **Standalone `import { animate } from "motion/react"`** (or `"motion/mini"`): Animates numbers, `MotionValue`s, or DOM elements outside React—you must call `controls.stop()` manually on cleanup.

### Scoped Selectors & Keyframes
- `await animate("li", { opacity: 1, y: 0 }, { delay: stagger(0.05) })` animates all `<li>` descendants inside `scope` without needing `motion.li`!
- Keyframe arrays like `{ x: [0, -6, 6, -4, 4, 0] }` let you trigger a one-shot shake without storing extra React state.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Triggered imperatively in event handlers or `useEffect`; mutates DOM directly outside React |
| **Batching Semantics** | `await animate(...)` resolves a Promise when the animation finishes (or is stopped) |
| **StrictMode Behavior** | `useAnimate` cleans up any animations started in dev `useEffect` double-invocations on unmount |
| **React Compiler Impact** | `scope` and `animate` have stable identity across renders |

---

## 3. Real-World Code Examples

### 3.1 Basic: Async Button Sequence (`ImperativeSaveButton`)

```tsx
import { useAnimate } from "motion/react";

export function ImperativeSaveButton({ onSave }: { onSave: () => Promise<void> }) {
  const [scope, animate] = useAnimate();

  async function handleClick() {
    await animate(scope.current, { scale: 0.96 }, { duration: 0.08 });
    await onSave();
    await animate(scope.current, { scale: [0.96, 1.04, 1] }, { duration: 0.22 });
  }

  return (
    <button ref={scope} type="button" onClick={() => void handleClick()} className="rounded bg-blue-600 px-4 py-2 text-white">
      Save
    </button>
  );
}
```

### 3.2 Realistic Layered Example: Scoped Stagger & Error Shake (`model/` + `ui/`)

```ts
// model/useFormSubmitViewModel.ts
import { useCallback, useState } from "react";

export function useFormSubmitViewModel(submitFn: () => Promise<boolean>) {
  const [status, setStatus] = useState<"idle" | "saving" | "error" | "saved">("idle");

  const submit = useCallback(async () => {
    setStatus("saving");
    const ok = await submitFn();
    setStatus(ok ? "saved" : "error");
    return ok;
  }, [submitFn]);

  return { state: { status }, actions: { submit } };
}
```

```tsx
// ui/SubmitFormCard.tsx (UI ONLY: props in, events out)
import { useAnimate, useReducedMotion } from "motion/react";

export function SubmitFormCard({
  status,
  onSubmit,
  children,
}: {
  status: "idle" | "saving" | "error" | "saved";
  onSubmit: () => Promise<boolean>;
  children: React.ReactNode;
}) {
  const [scope, animate] = useAnimate();
  const reduce = useReducedMotion();

  async function handleSubmit(e: React.FormEvent) {
    e.preventDefault();
    const ok = await onSubmit();
    if (!ok && !reduce && scope.current) {
      await animate(scope.current, { x: [0, -6, 6, -4, 4, 0] }, { duration: 0.3 });
    }
  }

  return (
    <form ref={scope} onSubmit={(e) => void handleSubmit(e)} className="rounded border p-4">
      {children}
      <button type="submit" disabled={status === "saving"}>
        {status === "saving" ? "Saving..." : "Submit"}
      </button>
      {status === "error" && <p role="alert">Please check your inputs.</p>}
    </form>
  );
}
```

### 3.3 Edge Case: Guarding `scope.current` After an `await`

If the component unmounts while `await onSave()` is pending, `scope.current` becomes `null`. Guard before calling `animate(scope.current, ...)` after an async gap:

```tsx
async function handleClick() {
  if (!scope.current) return;
  await animate(scope.current, { opacity: 0.7 }, { duration: 0.1 });
  await onSave();
  if (!scope.current) return; // component may have unmounted during onSave()
  await animate(scope.current, { opacity: 1 }, { duration: 0.15 });
}
```

### 3.4 Failure Mode & Fix: Using Global Selectors Without `scope`

- **Failure**: Calling standalone `animate(".card", { opacity: 0 })` animates **every** `.card` on the entire page.
- **Fix**: Use `const [scope, animate] = useAnimate()` and attach `ref={scope}` so `animate(".card", ...)` only targets descendants inside `scope.current`.

### 3.5 Verification Output (Scratch Workspace)

```text
> npx tsc --noEmit && npx eslint src/features/animation-lab

(0 errors, 0 warnings; ImperativeSaveButton compiled cleanly under strict TS 5.9 + React 19.3)
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Calling `animate(scope.current, ...)` after `await` without null-checking | Component may unmount during the async call, making `scope.current` null | Check `if (!scope.current) return;` after every `await` |
| Using `useAnimate` for simple state toggles (`isOpen`) | Imperative code drifts out of sync with React state on rapid toggles | Use declarative `<motion.div animate={{ ... }} />` for state-driven UI |
| Running `animate` without checking `useReducedMotion()` | `MotionConfig reducedMotion="user"` may not suppress every imperative keyframe | Check `useReducedMotion()` before spatial shakes/slides |
| Using standalone `animate()` in `useEffect` without `.stop()` | Leaks animations after component unmounts | Use `useAnimate()` (auto-cleanup) or return `() => controls.stop()` |
| Relying on a shake animation alone for form errors | Fails WCAG 1.4.1 / 4.1.3 for screen-reader and motion-sensitive users | Always pair with a visible `role="alert"` error message |
| Putting `useAnimate` inside `model/` | Couples view-model to DOM refs and Motion runtime | Keep `useAnimate` strictly in `ui/` |

---

## 5. React Internals: Beneath the Abstraction

`useAnimate()` creates a `scope` ref and an animation registry bound to the component's lifecycle. Every `animate(...)` call registers its `AnimationPlaybackControls` in that registry; a `useEffect` cleanup function iterates the registry on unmount and calls `.stop()` on every active animation, preventing memory leaks or detached DOM mutations.

---

## 6. Performance, Bundling & React Compiler

- `useAnimate` does **not** require `motion.*` elements—you can animate plain `<button>`, `<div>`, or `<svg>` elements, avoiding `VisualElement` wrapper overhead on static markup.
- Works seamlessly with React Compiler 1.0.

---

## 7. Accessibility (a11y) & Usability

- Always guard imperative spatial shakes/bounces with `useReducedMotion()`.
- Never use an imperative animation as the sole indicator of success or error—pair with `role="status"` or `role="alert"` text.

---

## 8. Testing & Verification Patterns

- In Vitest + jsdom (`MotionGlobalConfig.skipAnimations = true`), `await animate(...)` resolves cleanly; test that `onSave` is called and `role="alert"` renders on failure.

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React / Library Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17/18 + `framer-motion` v6–v9** | Used `useAnimationControls` / `useAnimation` | `useAnimate` introduced in v10+ for scoped DOM selectors + async sequencing |
| **React 19.3 + `motion` v15** | `useAnimate()` + standalone `animate()` from `"motion/react"` | Prefer `useAnimate()` for DOM sequences; `ref={scope}` works directly |

---

## 10. Security & Hardening

- Never pass user-controlled strings as CSS selectors to `animate(userSelector, ...)`—selector injection can target unintended DOM nodes or throw `SyntaxError`.

---

## 11. Real-World Case Study

A checkout form used `useAnimationControls` with a `motion.form` wrapper and triggered `controls.start("shake")` inside a `try/catch`, occasionally throwing when users navigated away mid-request. Migrating to `useAnimate()` on a plain `<form ref={scope}>` with `if (!scope.current) return;` after `await onSubmit()` eliminated unmount warnings and trimmed `motion.form` wrapper overhead.

---

## 12. Interview Q&A

<details><summary>1. When should you use `useAnimate` instead of declarative `animate` props?</summary>
Use `useAnimate` for event-driven, multi-step async sequences ("animate A, await API call, then animate B") or animating plain DOM elements via scoped selectors. Use declarative `animate` for state-driven UI.
</details>

<details><summary>2. How does `useAnimate` prevent selector collisions across multiple component instances?</summary>
The `animate` function returned by `useAnimate()` scopes any CSS selector string (e.g., `".item"`) to descendants of `scope.current`.
</details>

<details><summary>3. What happens to active `useAnimate` animations if the component unmounts mid-sequence?</summary>
`useAnimate` automatically stops all registered animations on unmount. However, your async handler should still check `if (!scope.current) return;` after `await` before starting new animations.
</details>

<details><summary>4. What is the difference between `useAnimate()` and standalone `animate()`?</summary>
`useAnimate()` scopes selectors to `scope` and auto-cleans up on unmount. Standalone `animate()` works outside React (e.g., animating raw numbers or `MotionValue`s) and requires manual `controls.stop()` cleanup.
</details>

<details><summary>5. Can `useAnimate` animate elements that are NOT `motion.*` components?</summary>
Yes—`scope` can attach to any standard HTML or SVG element (`<form>`, `<button>`, `<div>`).
</details>

<details><summary>6. How do you stagger multiple plain DOM children with `useAnimate`?</summary>
Import `stagger` from `"motion/react"` and pass `delay: stagger(0.05)` in the options: `animate("li", { opacity: 1 }, { delay: stagger(0.05) })`.
</details>

<details><summary>7. How does `MotionConfig reducedMotion="user"` interact with `useAnimate`?</summary>
Always check `useReducedMotion()` explicitly around imperative spatial keyframes (like shakes) to guarantee they are skipped for reduced-motion users.
</details>

<details><summary>8. Why shouldn't `useAnimate` be called inside `model/`?</summary>
`useAnimate` is bound to a DOM `ref` and visual styling; keeping it in `ui/` preserves clean separation from `model/` business logic.
</details>

---

## 13. Practical Challenges & Exercises

<details><summary>Exercise 1 (Easy): Build a button that pulses on click using `useAnimate`</summary>

```tsx
import { useAnimate } from "motion/react";

export function PulseButton({ label, onClick }: { label: string; onClick: () => void }) {
  const [scope, animate] = useAnimate();
  return (
    <button
      ref={scope}
      type="button"
      onClick={() => {
        void animate(scope.current, { scale: [1, 0.94, 1] }, { duration: 0.2 });
        onClick();
      }}
    >
      {label}
    </button>
  );
}
```
</details>

<details><summary>Exercise 2 (Easy): Stagger plain `<li>` elements with `stagger`</summary>

```tsx
import { useEffect } from "react";
import { stagger, useAnimate } from "motion/react";

export function ScopedList({ items }: { items: string[] }) {
  const [scope, animate] = useAnimate();

  useEffect(() => {
    void animate("li", { opacity: [0, 1], y: [8, 0] }, { delay: stagger(0.05) });
  }, [animate, items.length]);

  return (
    <ul ref={scope}>
      {items.map((item) => <li key={item} style={{ opacity: 0 }}>{item}</li>)}
    </ul>
  );
}
```
</details>

<details><summary>Exercise 3 (Medium): Safe async sequence with unmount guard</summary>
See Section 3.3—check `if (!scope.current) return;` both before and after `await onSave()`.
</details>

<details><summary>Exercise 4 (Medium): Standalone `animate()` for a number counter</summary>

```tsx
import { useEffect, useState } from "react";
import { animate } from "motion/react";

export function CounterText({ target }: { target: number }) {
  const [display, setDisplay] = useState(0);

  useEffect(() => {
    const controls = animate(0, target, {
      duration: 0.6,
      onUpdate: (latest) => setDisplay(Math.round(latest)),
    });
    return () => controls.stop();
  }, [target]);

  return <span>{display}</span>;
}
```
</details>

<details><summary>Exercise 5 (Hard): Reduced-motion-safe error shake paired with `role="alert"`</summary>
See Section 3.2 (`SubmitFormCard`)—check `!ok && !reduce && scope.current` before shaking.
</details>

<details><summary>Exercise 6 (Hard): Cancellable animation playback controls</summary>

```tsx
import { useRef } from "react";
import { type AnimationPlaybackControls, useAnimate } from "motion/react";

export function ControllableBar() {
  const [scope, animate] = useAnimate();
  const controlsRef = useRef<AnimationPlaybackControls | null>(null);

  return (
    <div>
      <div ref={scope} className="h-4 w-24 bg-blue-500" />
      <button type="button" onClick={() => { controlsRef.current = animate(scope.current, { x: 200 }, { duration: 2 }); }}>Play</button>
      <button type="button" onClick={() => controlsRef.current?.pause()}>Pause</button>
      <button type="button" onClick={() => controlsRef.current?.stop()}>Stop</button>
    </div>
  );
}
```
</details>

---

**Navigation:** [← Previous: Scroll-Linked Animation and `useInView`](./07-scroll-linked-animation-and-useinview.md) | [Module Index](./README.md) | [Next: Motion Values and Transforms →](./09-motion-values-and-transforms.md)
