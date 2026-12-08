# useImperativeHandle: Customizing Exposed Ref Handles (React 19 `ref` Prop)

- **Topic**: `03-hooks`
- **React version**: React 16.8+ (React 19+ native `ref` prop; `forwardRef` deprecated)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Core React hook; React 19 eliminates `forwardRef` wrappers, and React Compiler 1.0 auto-memoizes handle methods and objects when dependencies are stable.

---

## 1. Concept Overview

React is declarative by default: parents pass props down, and children invoke callbacks up. Occasionally, a parent must trigger an **imperative command** on a child—focusing an input, scrolling a virtualized list, controlling `<video>` playback, or calling `.showModal()` on a `<dialog>`.

Passing a `ref` directly to a child's DOM node exposes the entire `HTMLElement` (over 100 mutable properties like `innerHTML` and `style`). `useImperativeHandle` lets a `ui/` component expose a **strict, minimal command contract** (`{ focus, clear }`) while keeping its internal DOM structure encapsulated.

In **React 19**, `forwardRef` is **deprecated**: `ref` is a regular prop on function components (`{ label, ref }: Props`), making `useImperativeHandle` clean and boilerplate-free.

```mermaid
flowchart LR
    P["Parent / model/ Container (ref)"] -->|"calls handle.focus()"| H["useImperativeHandle ({ focus, clear })"]
    H -->|"encapsulates"| DOM["Internal <input ref={innerRef} />"]
```

In our layered architecture:
- **`ui/`** components may use `useImperativeHandle` to expose purely visual/DOM imperative commands (`focus()`, `scrollToTop()`, `play()`) via React 19's `ref` prop.
- **Never** expose business state getters (`getCartTotal()`) or domain mutations via `useImperativeHandle`—those belong in `domain/` and `model/`.

---

## 2. Key Mechanics & Architecture

```ts
useImperativeHandle(
  ref: Ref<THandle> | undefined,
  createHandle: () => THandle,
  dependencies?: readonly unknown[]
): void;
```

1. **`ref`**: Received directly as a prop in React 19 (`ref?: Ref<FormInputHandle>`). If `undefined` or `null`, `useImperativeHandle` is a safe no-op.
2. **`createHandle`**: Returns the restricted handle object assigned to `ref.current` (or passed to a callback ref).
3. **`dependencies`**: Optional dependency list controlling when `createHandle` re-runs (React Compiler 1.0 optimizes this automatically).

### Technical Characteristics Table

| Property | Behavior / Specification |
| :--- | :--- |
| **Execution Phase** | Layout phase (`useLayoutEffect` timing) after DOM mutations, before paint |
| **Batching Semantics** | Handle methods calling `setState` batch normally inside event handlers |
| **StrictMode Behavior** | Setup -> Cleanup (`ref.current = null`) -> Setup in dev |
| **React Compiler Impact** | Auto-memoizes `createHandle` dependencies and handle object stability |

---

## 3. Real-World Code Examples

### Example 1: React 19 Native `ref` Prop in `ui/FocusInputView.tsx` (No `forwardRef`)

```tsx
// ui/FocusInputView.tsx (Purely presentational — props in, events out, encapsulated DOM handle)
import { useImperativeHandle, useRef, type Ref } from 'react';

export interface FocusInputHandle {
  focus: () => void;
  selectAll: () => void;
}

interface FocusInputViewProps {
  label: string;
  value: string;
  onChange: (next: string) => void;
  ref?: Ref<FocusInputHandle>;
}

export function FocusInputView({ label, value, onChange, ref }: FocusInputViewProps) {
  const inputRef = useRef<HTMLInputElement>(null);

  useImperativeHandle(
    ref,
    () => ({
      focus: () => inputRef.current?.focus(),
      selectAll: () => inputRef.current?.select(),
    }),
    []
  );

  return (
    <label className="flex flex-col gap-1 text-sm">
      <span>{label}</span>
      <input
        ref={inputRef}
        value={value}
        onChange={(e) => onChange(e.target.value)}
        className="rounded border px-3 py-1.5"
      />
    </label>
  );
}
```

### Example 2: Encapsulated `<dialog>` Modal Handle (`ui/ConfirmDialogView.tsx`)

```tsx
import { useImperativeHandle, useRef, type ReactNode, type Ref } from 'react';

export interface DialogHandle {
  open: () => void;
  close: () => void;
}

interface ConfirmDialogViewProps {
  title: string;
  children: ReactNode;
  ref?: Ref<DialogHandle>;
}

export function ConfirmDialogView({ title, children, ref }: ConfirmDialogViewProps) {
  const dialogRef = useRef<HTMLDialogElement>(null);

  useImperativeHandle(
    ref,
    () => ({
      open: () => dialogRef.current?.showModal(),
      close: () => dialogRef.current?.close(),
    }),
    []
  );

  return (
    <dialog ref={dialogRef} className="rounded-xl p-6 shadow-xl backdrop:bg-black/50">
      <h2 className="text-lg font-semibold">{title}</h2>
      <div className="mt-2 text-sm">{children}</div>
      <button type="button" onClick={() => dialogRef.current?.close()}>Dismiss</button>
    </dialog>
  );
}
```

### Example 3: Failure Mode — Stale Closure in `createHandle`

```tsx
// ❌ BAD: Empty [] deps captures initial `count = 0` forever!
function BadHandle({ ref, count }: { ref?: Ref<{ log: () => void }>; count: number }) {
  useImperativeHandle(ref, () => ({
    log: () => console.log(count), // Always logs 0
  }), []);
  return <span>{count}</span>;
}

// ✅ GOOD: Include `count` in deps (or read from a latest-value ref)
function GoodHandle({ ref, count }: { ref?: Ref<{ log: () => void }>; count: number }) {
  useImperativeHandle(ref, () => ({
    log: () => console.log(count),
  }), [count]);
  return <span>{count}</span>;
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Wrapping components in `React.forwardRef` in React 19** | `forwardRef` is deprecated in React 19 and adds unnecessary wrapper overhead. | Accept `ref?: Ref<THandle>` directly in component props. |
| **Exposing state getters (`getValue()`) via `useImperativeHandle`** | Reads state outside React's reactive cycle; parent UI won't re-render on change. | Lift state to `model/` and pass `value` + `onChange` props to `ui/`. |
| **Using imperative `.open()` when a declarative `isOpen` prop works** | Breaks declarative data flow and makes state harder to serialize/test. | Reserve handles for focus, scroll, media, and native `<dialog>` commands. |
| **Mutating `ref.current = { ... }` directly during render** | Bypasses React's layout timing, callback-ref support, and unmount cleanup. | Always use `useImperativeHandle(ref, createHandle, deps)`. |
| **Calling `ref.current.focus()` during the render phase** | `ref.current` is not yet attached on mount and causes side effects in render. | Call handle methods inside event handlers or `useEffect`/`useLayoutEffect`. |
| **Exposing raw `domNode: innerRef.current` on the handle** | Leaks internal DOM structure and allows arbitrary parent mutations. | Expose only explicit, minimal methods (`focus`, `scrollToTop`). |

---

## 5. React Internals: Beneath the Abstraction

Inside `ReactFiberHooks`, `useImperativeHandle` is implemented on top of the **layout effect** queue (`HookLayout`):
1. During the commit phase (after DOM mutations, before paint), React invokes `createHandle()`.
2. If `ref` is a callback ref (`typeof ref === 'function'`), React calls `ref(handle)` (and in React 19, supports cleanup functions returned from callback refs).
3. If `ref` is a `RefObject` (`{ current }`), React sets `ref.current = handle`.
4. On unmount or dependency change, React runs cleanup (`ref.current = null` or `ref(null)`), guaranteeing no dangling references to unmounted components.

---

## 6. Performance, Bundling & React Compiler

- **Minimal Allocation**: When `deps` are stable (e.g., `[]`), the handle object is created once per mount.
- **No Render-Phase Blocking**: `createHandle` runs in the layout commit phase, not during Virtual DOM reconciliation.
- **React Compiler 1.0**: Automatically memoizes the `createHandle` factory and its dependencies, preventing unnecessary handle recreation on parent re-renders.

---

## 7. Accessibility (a11y) & Usability

`useImperativeHandle` is a key tool for WCAG 2.2 focus management:
- **Validation Error Focus**: When a `model/` form view-model detects invalid submission, the container can call `firstInvalidRef.current?.focus()` so keyboard and screen-reader users land directly on the offending field.
- **Focus Restoration**: When closing a custom modal or drawer, calling `triggerRef.current?.focus()` restores keyboard focus to the element that opened it.

---

## 8. Testing & Verification Patterns

Test `ui/` components with `useImperativeHandle` using Vitest and `@testing-library/react` by passing a `ref` from a small test host:

```tsx
import { render, screen, fireEvent } from '@testing-library/react';
import { describe, it, expect } from 'vitest';
import { useRef } from 'react';
import { FocusInputView, type FocusInputHandle } from './FocusInputView';

describe('FocusInputView', () => {
  it('focuses the inner input via React 19 ref prop without exposing the DOM node', () => {
    function Host() {
      const ref = useRef<FocusInputHandle>(null);
      return (
        <>
          <FocusInputView ref={ref} label="Code" value="abc" onChange={() => {}} />
          <button type="button" onClick={() => ref.current?.focus()}>Focus</button>
        </>
      );
    }

    render(<Host />);
    fireEvent.click(screen.getByRole('button', { name: 'Focus' }));
    expect(document.activeElement).toBe(screen.getByLabelText('Code'));
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17 / 18** | Required `React.forwardRef((props, ref) => ...)` to receive `ref` on function components. | Run React's `forwardRef` codemod when upgrading. |
| **React 19** | `ref` is a standard prop on function components; `forwardRef` is deprecated. | Declare `ref?: Ref<THandle>` in props and pass directly to `useImperativeHandle`. |

---

## 10. Security & Hardening

- **Encapsulation Boundary**: Hiding the raw `HTMLElement` prevents callers or third-party plugins from reading/writing `.innerHTML`, `.outerHTML`, or arbitrary attributes.
- **Validate Handle Arguments**: Any parameterized handle method (such as `seekTo(seconds)` or `scrollToIndex(i)`) should clamp/validate inputs (`Number.isFinite(seconds) && seconds >= 0`) before mutating DOM properties.

---

## 11. Real-World Case Study

**Scenario**: A multi-step checkout form needed to focus the first invalid input on submit and scroll a terms box to the bottom—without leaking `<input>` DOM nodes into `model/`.
- **Layered Solution**:
  1. `ui/FocusInputView.tsx` accepts `ref?: Ref<FocusInputHandle>` (React 19 `ref` prop) and exposes only `{ focus, selectAll }`.
  2. `domain/checkoutValidation.ts` returns `{ firstInvalidFieldId }`.
  3. `model/CheckoutContainer.tsx` maps `firstInvalidFieldId` to the corresponding `FocusInputHandle` ref and invokes `.focus()` on failed submit.
  - Result: Clean accessibility focus management with zero `forwardRef` boilerplate and strict `ui/` encapsulation.

---

## 12. Interview Q&A

<details>
<summary>1. How does React 19 change `useImperativeHandle` compared to React 18?</summary>

In React 18, function components had to be wrapped in `React.forwardRef((props, ref) => ...)` to accept a `ref`. In React 19, `ref` is passed as a regular prop (`{ ref }: Props`), and `forwardRef` is deprecated—simplifying both component definitions and TypeScript types.
</details>

<details>
<summary>2. Why use `useImperativeHandle` instead of forwarding the raw DOM `ref`?</summary>

Forwarding a raw DOM `ref` exposes the entire `HTMLElement` API (`innerHTML`, `style`, `remove()`), coupling parents to internal markup. `useImperativeHandle` restricts the contract to explicit, safe methods like `{ focus, clear }`.
</details>

<details>
<summary>3. When does `useImperativeHandle` execute and clean up?</summary>

It runs during the **layout phase** (same timing as `useLayoutEffect`), after DOM updates and before browser paint. On unmount or dependency changes, React sets `ref.current = null` (or calls callback refs with `null`) before re-creating the handle.
</details>

<details>
<summary>4. What happens if a parent does not pass a `ref` prop?</summary>

If `ref` is `undefined` or `null`, `useImperativeHandle` safely does nothing and does not throw.
</details>

<details>
<summary>5. Why is exposing `getState()` via `useImperativeHandle` an anti-pattern?</summary>

Reading child state imperatively via a ref bypasses React's reactive rendering cycle—parents won't re-render when that state changes. Lift state up to `model/` and pass it down via props instead.
</details>

<details>
<summary>6. How does `useImperativeHandle` support callback refs?</summary>

React checks whether `ref` is a function or a `{ current }` object. For callback refs, React invokes `ref(handle)` on mount/update and `ref(null)` (or the React 19 cleanup function) on unmount.
</details>

<details>
<summary>7. How do you avoid stale closures inside `useImperativeHandle`?</summary>

Include every reactive prop/state value used inside `createHandle` in the dependency array `[dep1, dep2]`, or store the latest value in a `useRef` if the handle reference itself must never change.
</details>

<details>
<summary>8. Can `useImperativeHandle` be used in React Server Components (RSC)?</summary>

No. Refs and imperative DOM handles only exist in Client Components (`'use client'`), never in Server Components.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): `SearchInputView` with `clearAndFocus()`</summary>

Build a React 19 `SearchInputView` (no `forwardRef`) exposing `{ clearAndFocus: () => void }` via `useImperativeHandle`.

```tsx
import { useImperativeHandle, useRef, type Ref } from 'react';

export interface SearchInputHandle { clearAndFocus: () => void }

export function SearchInputView({
  value,
  onChange,
  onClear,
  ref,
}: {
  value: string;
  onChange: (v: string) => void;
  onClear: () => void;
  ref?: Ref<SearchInputHandle>;
}) {
  const inputRef = useRef<HTMLInputElement>(null);
  useImperativeHandle(ref, () => ({
    clearAndFocus: () => {
      onClear();
      inputRef.current?.focus();
    },
  }), [onClear]);

  return <input ref={inputRef} value={value} onChange={(e) => onChange(e.target.value)} aria-label="Search" />;
}
```
</details>

<details>
<summary>Exercise 2 (Easy): `AudioClipView` Media Handle</summary>

Create an `AudioClipView` exposing `{ play: () => Promise<void> | undefined; pause: () => void }` without leaking `<audio>`.

```tsx
import { useImperativeHandle, useRef, type Ref } from 'react';

export interface AudioHandle { play: () => Promise<void> | undefined; pause: () => void }

export function AudioClipView({ src, ref }: { src: string; ref?: Ref<AudioHandle> }) {
  const audioRef = useRef<HTMLAudioElement>(null);
  useImperativeHandle(ref, () => ({
    play: () => audioRef.current?.play(),
    pause: () => audioRef.current?.pause(),
  }), []);
  return <audio ref={audioRef} src={src} />;
}
```
</details>

<details>
<summary>Exercise 3 (Medium): `ScrollBoxView` with `scrollToTop()` and `scrollToIndex(i)`</summary>

Implement a scrollable list container exposing `scrollToTop()` and `scrollToIndex(index)` with bounds validation.

```tsx
import { useImperativeHandle, useRef, type Ref } from 'react';

export interface ScrollBoxHandle {
  scrollToTop: () => void;
  scrollToIndex: (index: number) => void;
}

export function ScrollBoxView({ items, ref }: { items: string[]; ref?: Ref<ScrollBoxHandle> }) {
  const boxRef = useRef<HTMLDivElement>(null);
  useImperativeHandle(ref, () => ({
    scrollToTop: () => boxRef.current?.scrollTo({ top: 0, behavior: 'smooth' }),
    scrollToIndex: (index: number) => {
      if (!Number.isInteger(index) || index < 0) return;
      const target = boxRef.current?.children[index] as HTMLElement | undefined;
      target?.scrollIntoView({ block: 'nearest', behavior: 'smooth' });
    },
  }), []);

  return (
    <div ref={boxRef} className="h-48 overflow-y-auto">
      {items.map((item, i) => <div key={i}>{item}</div>)}
    </div>
  );
}
```
</details>

<details>
<summary>Exercise 4 (Medium): `CanvasPadView` with `clear()` and `toDataURL()`</summary>

Wrap an HTML5 `<canvas>` in a `ui/` component exposing `clear()` and `toDataURL()`.

```tsx
import { useImperativeHandle, useRef, type Ref } from 'react';

export interface CanvasPadHandle { clear: () => void; toDataURL: () => string }

export function CanvasPadView({ ref }: { ref?: Ref<CanvasPadHandle> }) {
  const canvasRef = useRef<HTMLCanvasElement>(null);
  useImperativeHandle(ref, () => ({
    clear: () => {
      const c = canvasRef.current;
      c?.getContext('2d')?.clearRect(0, 0, c.width, c.height);
    },
    toDataURL: () => canvasRef.current?.toDataURL() ?? '',
  }), []);
  return <canvas ref={canvasRef} width={320} height={200} className="border" />;
}
```
</details>

<details>
<summary>Exercise 5 (Hard): 6-Digit `OtpInputView` with `focusFirstEmpty()`</summary>

Build an OTP input component exposing `focusFirstEmpty()` using an array of input refs and React 19 `ref` prop.

```tsx
import { useImperativeHandle, useRef, type Ref } from 'react';

export interface OtpHandle { focusFirstEmpty: () => void }

export function OtpInputView({
  digits,
  onDigitChange,
  ref,
}: {
  digits: string[];
  onDigitChange: (index: number, val: string) => void;
  ref?: Ref<OtpHandle>;
}) {
  const inputsRef = useRef<(HTMLInputElement | null)[]>([]);
  useImperativeHandle(ref, () => ({
    focusFirstEmpty: () => {
      const idx = digits.findIndex((d) => d === '');
      inputsRef.current[idx === -1 ? 0 : idx]?.focus();
    },
  }), [digits]);

  return (
    <div className="flex gap-2">
      {digits.map((d, i) => (
        <input
          key={i}
          ref={(el) => { inputsRef.current[i] = el; }}
          value={d}
          maxLength={1}
          aria-label={`Digit ${i + 1}`}
          onChange={(e) => {
            onDigitChange(i, e.target.value.slice(-1));
            if (e.target.value && i < digits.length - 1) inputsRef.current[i + 1]?.focus();
          }}
        />
      ))}
    </div>
  );
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Validated `VideoPlayerView` Handle with Bounds Checking</summary>

Implement a `VideoPlayerView` exposing `play()`, `pause()`, and `seekTo(seconds)` that validates finite non-negative timestamps before mutating `currentTime`.

```tsx
import { useImperativeHandle, useRef, type Ref } from 'react';

export interface VideoPlayerHandle {
  play: () => Promise<void> | undefined;
  pause: () => void;
  seekTo: (seconds: number) => void;
}

export function VideoPlayerView({ src, ref }: { src: string; ref?: Ref<VideoPlayerHandle> }) {
  const videoRef = useRef<HTMLVideoElement>(null);
  useImperativeHandle(ref, () => ({
    play: () => videoRef.current?.play(),
    pause: () => videoRef.current?.pause(),
    seekTo: (seconds: number) => {
      if (!videoRef.current || !Number.isFinite(seconds) || seconds < 0) return;
      videoRef.current.currentTime = Math.min(seconds, videoRef.current.duration || seconds);
    },
  }), []);
  return <video ref={videoRef} src={src} />;
}
```
</details>

---

**Navigation:** [← Previous: useSyncExternalStore](./12-useSyncExternalStore.md) | [Module Index](./README.md) | [Next: useInsertionEffect →](./14-useInsertionEffect.md)
