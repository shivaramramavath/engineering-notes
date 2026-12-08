# Typing Refs and Props in React 19

- **Topic**: `04-typescript-with-react`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: `React.forwardRef` is deprecated in React 19; native `ref` props eliminate wrapper closures and let React Compiler 1.0 optimize components directly.

---

## 1. Concept Overview

React 19 treats `ref` as a **standard component prop**. Function components no longer need `React.forwardRef<RefType, PropsType>` to receive a `ref` from a parent, and `ComponentProps<"input">` already includes `ref?: Ref<HTMLInputElement>`.

In addition, React 19 introduces:
1. **Ref callback cleanup functions**: `(node) => () => cleanup()` mirrors `useEffect` teardown semantics.
2. **Typed Form Actions**: `useActionState<State, Payload>` (replacing `useFormState`) and `<form action={fn}>` natively type `FormData` submissions.

```text
React 18 Legacy:  forwardRef<HTMLInputElement, Props>((props, ref) => <input ref={ref} {...props} />)
                  ❌ Breaks generic <T> inference, adds wrapper noise

React 19 Modern:  function TextInput({ ref, ...props }: ComponentProps<"input">) { return <input ref={ref} {...props} />; }
                  ✅ ref is just a prop, generics work natively, zero wrapper
```

---

## 2. Key Mechanics & Architecture

### `@types/react` 19 Ref Types

- **`Ref<T>`**: `RefCallback<T> | RefObject<T | null> | null`
- **`RefCallback<T>`**: `(instance: T | null) => void | (() => void)` (supports returning a cleanup function)
- **`ComponentProps<"input">`**: Includes all native `<input>` attributes **and** `ref?: Ref<HTMLInputElement>`.
- **Layer Boundary**: DOM refs (`useRef<HTMLInputElement>(null)`) and `ref` forwarding live in `ui/` and `shared/dom-hooks/`; Form Action state (`useActionState`) and `ApiClient` calls live in `model/`, passing `formAction`, `state`, and `isPending` down to pure `ui/` forms.

### Technical Characteristics Table

| Characteristic | Behavior / Specification |
| :--- | :--- |
| **Execution Phase** | Ref callbacks & cleanups run during the **commit phase** (after DOM mutations); `ref` prop is passed during render |
| **Batching Semantics** | State updates inside `useActionState` transitions batch automatically with `isPending` |
| **StrictMode Behavior** | Dev StrictMode double-invokes ref callbacks and their cleanup functions (`attach -> cleanup -> attach`) to verify teardown |
| **React Compiler Impact** | Eliminating `forwardRef` lets React Compiler 1.0 memoize the component function directly |

---

## 3. Real-World Code Examples

### 3.1 Basic: `ComponentProps<"input">` with Native React 19 `ref`

```tsx
import type { ComponentProps } from "react";

export type LabeledInputProps = ComponentProps<"input"> & {
  label: string;
};

export function LabeledInput({ label, id, ref, ...rest }: LabeledInputProps) {
  return (
    <div>
      <label htmlFor={id}>{label}</label>
      <input ref={ref} id={id} {...rest} />
    </div>
  );
}
```

### 3.2 Realistic (Layered): `useActionState` in `model/` + Pure `ui/` Form

```ts
// domain/profile.ts (Pure TS + Zod v4)
import { z } from "zod";

export const profileUpdateSchema = z.object({
  displayName: z.string().min(2, "Name must be at least 2 characters"),
});

export type ProfileUpdateInput = z.infer<typeof profileUpdateSchema>;

export type ProfileActionState =
  | { status: "idle" }
  | { status: "error"; fieldError: string }
  | { status: "saved"; savedName: string };
```

```ts
// api/profileApi.ts
import type { ProfileUpdateInput } from "../domain/profile";

export interface ProfileApiClient {
  updateDisplayName(input: ProfileUpdateInput): Promise<{ displayName: string }>;
}

export const fakeProfileApi: ProfileApiClient = {
  async updateDisplayName(input) {
    return { displayName: input.displayName };
  },
};
```

```ts
// model/useProfileFormViewModel.ts
import { useActionState } from "react";
import type { ProfileApiClient } from "../api/profileApi";
import { profileUpdateSchema, type ProfileActionState } from "../domain/profile";

export type ProfileFormViewModel = {
  state: ProfileActionState;
  formAction: (formData: FormData) => void;
  isPending: boolean;
};

export function useProfileFormViewModel(
  api: ProfileApiClient
): ProfileFormViewModel {
  const [state, formAction, isPending] = useActionState<ProfileActionState, FormData>(
    async (_prev, formData) => {
      const parsed = profileUpdateSchema.safeParse({
        displayName: formData.get("displayName"),
      });
      if (!parsed.success) {
        return {
          status: "error",
          fieldError: parsed.error.issues[0]?.message ?? "Invalid name",
        };
      }
      const saved = await api.updateDisplayName(parsed.data);
      return { status: "saved", savedName: saved.displayName };
    },
    { status: "idle" }
  );

  return { state, formAction, isPending };
}
```

```tsx
// ui/ProfileForm.tsx (Presentational ONLY — zero api/ or domain/ imports)
import type { ComponentProps } from "react";

export type ProfileFormProps = {
  status: "idle" | "error" | "saved";
  message?: string;
  formAction: (formData: FormData) => void;
  isPending: boolean;
  inputRef?: ComponentProps<"input">["ref"];
};

export function ProfileForm({
  status,
  message,
  formAction,
  isPending,
  inputRef,
}: ProfileFormProps) {
  return (
    <form action={formAction}>
      <label htmlFor="displayName">Display Name</label>
      <input ref={inputRef} id="displayName" name="displayName" required />
      <button type="submit" disabled={isPending}>
        {isPending ? "Saving..." : "Save"}
      </button>
      {status === "error" && message && <p role="alert">{message}</p>}
      {status === "saved" && message && <p role="status">{message}</p>}
    </form>
  );
}
```

### 3.3 Edge Case: React 19 Ref Callback with Cleanup Function

```tsx
import { useState } from "react";

export function MeasuredPanel() {
  const [width, setWidth] = useState(0);

  const measureRef = (node: HTMLDivElement | null) => {
    if (!node) return;
    const observer = new ResizeObserver(([entry]) => {
      if (entry) setWidth(Math.round(entry.contentRect.width));
    });
    observer.observe(node);

    // React 19 invokes this cleanup on unmount or before re-attaching
    return () => observer.disconnect();
  };

  return <div ref={measureRef}>Width: {width}px</div>;
}
```

### 3.4 Failure Mode & Fix: `forwardRef` Breaking Generics

```tsx
import type { Ref } from "react";

// ❌ LEGACY (React 18): `forwardRef` erases generic `<T>` parameter inference
// const GenericSelect = forwardRef(<T,>(props: Props<T>, ref: Ref<HTMLSelectElement>) => ...)

// ✅ MODERN (React 19): `ref` is a normal prop, so generics work out of the box
export function GenericSelect<T extends string>({
  options,
  onSelect,
  ref,
}: {
  options: T[];
  onSelect: (val: T) => void;
  ref?: Ref<HTMLSelectElement>;
}) {
  return (
    <select ref={ref} onChange={(e) => onSelect(e.target.value as T)}>
      {options.map((opt) => (
        <option key={opt} value={opt}>{opt}</option>
      ))}
    </select>
  );
}
```

### 3.5 Modern React 19: `useImperativeHandle` Without `forwardRef`

```tsx
import { useImperativeHandle, useRef, type Ref } from "react";

export type SearchInputHandle = { focusAndClear: () => void };

export function SearchInput({ ref }: { ref?: Ref<SearchInputHandle> }) {
  const innerRef = useRef<HTMLInputElement>(null);

  useImperativeHandle(ref, () => ({
    focusAndClear() {
      if (!innerRef.current) return;
      innerRef.current.value = "";
      innerRef.current.focus();
    },
  }));

  return <input ref={innerRef} type="search" aria-label="Search" />;
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Writing `React.forwardRef` in new React 19 code | Deprecated; breaks generic inference and adds wrapper noise | Accept `ref` directly in props or via `ComponentProps<"input">` |
| Typing `ref` prop as `MutableRefObject<T>` | Rejects callback refs `(el) => ...` and `RefObject<T \| null>` | Use `Ref<T>` (or `ComponentProps<"tag">["ref"]`) |
| Calling `useFormState` | Renamed and deprecated in React 19 | Use `useActionState<State, FormData>` from `"react"` |
| Casting `formData.get("name") as string` | Can be `File \| null` at runtime | Validate with Zod (`schema.safeParse`) in `domain/`/`model/` |
| Returning `undefined` vs cleanup inconsistently | Returning a non-function truthy value from a ref callback fails TS | Return only `void` or `() => void` from ref callbacks |
| Running `useActionState` inside `ui/` | Couples `ui/` to `api/` mutations | Keep `useActionState` in `model/` and pass `formAction` + `isPending` to `ui/` |

---

## 5. React Internals: Beneath the Abstraction

- **No More `ref` Prop Stripping**: Before React 19, `ref` was a reserved JSX key stripped before passing `props` to a function component. React 19 passes `ref` inside the `props` object like any other prop (while `key` remains special).
- **Ref Cleanup Execution**: On Fiber commit (`commitAttachRef` / `commitDetachRef`), React stores the cleanup function returned by a `RefCallback` and invokes it before detaching or re-attaching the ref.
- **React 19.3 Fragment Refs**: React 19.3 extends ref support to `<Fragment ref={...}>` for coordinating focus/measurement across sibling DOM nodes without wrapper `<div>`s.

---

## 6. Performance, Bundling & React Compiler

- **Smaller Bundle & Faster Mounts**: Dropping `forwardRef` removes wrapper objects (`$$typeof: REACT_FORWARD_REF_TYPE`) and extra Fiber nodes per component.
- **React Compiler 1.0**: Ref callbacks that return cleanups are not memoized away improperly; React Compiler preserves ref identity rules while memoizing surrounding JSX.

---

## 7. Accessibility (a11y) & Usability

- **Focus Restoration**: Passing `ref` cleanly through `ComponentProps<"button">` or `ComponentProps<"input">` lets parent dialogs/modals restore keyboard focus when closing (WCAG 2.2 Focus Order).
- **Pending State Announcements**: Expose `isPending` from `useActionState` to disable submit buttons and render `role="alert"` / `role="status"` messages for screen readers.

---

## 8. Testing & Verification Patterns

```tsx
import { render, screen } from "@testing-library/react";
import { createRef } from "react";
import { describe, expect, it } from "vitest";
import { LabeledInput } from "./LabeledInput";

describe("LabeledInput", () => {
  it("forwards native React 19 ref directly to the <input>", () => {
    const ref = createRef<HTMLInputElement>();
    render(<LabeledInput ref={ref} id="email" label="Email" />);
    expect(ref.current).toBe(screen.getByLabelText("Email"));
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `forwardRef` required; ref callbacks received `null` on unmount | No cleanup return value on ref callbacks |
| **React 18** | `forwardRef` still required; experimental `useFormState` in canary | `RefObject<T>` vs `MutableRefObject<T>` split |
| **React 19** | `ref` as regular prop; `forwardRef` deprecated; ref cleanup callbacks; `useActionState`; **19.3** Fragment Refs | Run React 19 codemod or remove `forwardRef`; use `ComponentProps<"input">` |

---

## 10. Security & Hardening

- **Validate `FormData` with Zod**: Never pass unvalidated `FormData` entries directly to `ApiClient` methods; parse with `schema.safeParse()` first.
- **Avoid Exposing Raw DOM Nodes When Unnecessary**: When a parent only needs `.focus()`, use `useImperativeHandle(ref, () => ({ focus }))` to limit the surface area.

---

## 11. Real-World Case Study

A design-system migration from React 18 to React 19.3 removed `forwardRef` across 34 form primitives (`Input`, `Select`, `Textarea`, `Checkbox`):
1. Switched all prop types to `ComponentProps<"input">` (or `Omit<ComponentProps<"input">, ...>`).
2. Removed `forwardRef` wrappers, fixing 6 generic `<Select<T>>` components that previously required `as` type casts.
3. Replaced manual `ResizeObserver` `useEffect` + `useRef` boilerplate in 3 layout components with React 19 ref cleanup callbacks.

---

## 12. Interview Q&A

<details>
<summary>1. How do you type a component that accepts a `ref` in React 19?</summary>

Declare `ref?: React.Ref<HTMLInputElement>` in the component's props type, or extend `ComponentProps<"input">` which already includes `ref` in `@types/react` 19. No `forwardRef` is needed.
</details>

<details>
<summary>2. Why was `React.forwardRef` deprecated in React 19?</summary>

`forwardRef` added wrapper boilerplate, broke generic component type inference, obscured `displayName` in DevTools, and was only needed because `ref` used to be stripped from `props`. Treating `ref` as a normal prop solves all of these.
</details>

<details>
<summary>3. How do React 19 ref callback cleanup functions work in TypeScript?</summary>

`RefCallback<T>` allows returning `void | (() => void)`. When a ref callback returns a function `(node) => () => observer.disconnect()`, React calls that cleanup on unmount or before re-invoking the ref callback.
</details>

<details>
<summary>4. What is the difference between `ComponentProps&lt;"input"&gt;` and `ComponentPropsWithoutRef&lt;"input"&gt;` in React 19?</summary>

`ComponentProps<"input">` includes `ref?: Ref<HTMLInputElement>`, whereas `ComponentPropsWithoutRef<"input">` omits `ref`. Prefer `ComponentProps<"input">` unless you intentionally want to forbid callers from passing `ref`.
</details>

<details>
<summary>5. How do you type `useActionState` in React 19?</summary>

Pass `<State, Payload>` generics: `useActionState<ActionState, FormData>(async (prevState, formData) => nextState, initialState)`. It returns `[state, formAction, isPending]`.
</details>

<details>
<summary>6. What happens in StrictMode when using a ref callback with a cleanup function?</summary>

In development StrictMode, React calls the ref callback, runs its cleanup function, and calls the ref callback again (`attach -> cleanup -> attach`) to verify that your cleanup properly tears down observers or listeners.
</details>

<details>
<summary>7. Should you type a `ref` prop as `MutableRefObject&lt;HTMLInputElement&gt;`?</summary>

No. `MutableRefObject` excludes callback refs and `null` refs. Always use `React.Ref<HTMLInputElement>` in component props.
</details>

<details>
<summary>8. How does `useImperativeHandle` work without `forwardRef`?</summary>

Accept `ref?: Ref<CustomHandle>` in your component props and pass it directly as the first argument to `useImperativeHandle(ref, () => ({ ... }))`.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Native `ComponentProps&lt;"textarea"&gt;` Wrapper</summary>

Create a `TextArea` component using `ComponentProps<"textarea">` that passes `ref` directly to `<textarea>`.

```tsx
import type { ComponentProps } from "react";

export function TextArea({ ref, ...rest }: ComponentProps<"textarea">) {
  return <textarea ref={ref} {...rest} />;
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Typed Ref Cleanup Observer</summary>

Write a `FocusTracker` component with a ref callback that attaches a `focusin` listener and returns a cleanup function.

```tsx
export function FocusTracker() {
  const trackRef = (node: HTMLDivElement | null) => {
    if (!node) return;
    const onFocus = () => console.log("Focused inside");
    node.addEventListener("focusin", onFocus);
    return () => node.removeEventListener("focusin", onFocus);
  };

  return <div ref={trackRef}><input aria-label="Tracked" /></div>;
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Generic Component with `ref` Prop</summary>

Build a generic `OptionPicker<T extends { id: string; label: string }>` that accepts `ref?: Ref<HTMLSelectElement>`.

```tsx
import type { Ref } from "react";

export function OptionPicker<T extends { id: string; label: string }>({
  items,
  onPick,
  ref,
}: {
  items: T[];
  onPick: (item: T) => void;
  ref?: Ref<HTMLSelectElement>;
}) {
  return (
    <select
      ref={ref}
      onChange={(e) => {
        const found = items.find((i) => i.id === e.target.value);
        if (found) onPick(found);
      }}
    >
      {items.map((i) => (
        <option key={i.id} value={i.id}>{i.label}</option>
      ))}
    </select>
  );
}
```
</details>

<details>
<summary>Exercise 4 (Medium): `useImperativeHandle` Without `forwardRef`</summary>

Expose `{ reset: () => void }` on a `CounterBox` component via React 19 `ref` prop.

```tsx
import { useImperativeHandle, useState, type Ref } from "react";

export type CounterHandle = { reset: () => void };

export function CounterBox({ ref }: { ref?: Ref<CounterHandle> }) {
  const [count, setCount] = useState(0);
  useImperativeHandle(ref, () => ({ reset: () => setCount(0) }));
  return <button type="button" onClick={() => setCount((c) => c + 1)}>{count}</button>;
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Typed `useActionState` with Zod</summary>

Implement a `SubscribeAction` using `useActionState` and Zod email validation returning `{ ok: true; email: string } | { ok: false; error: string }`.

```tsx
import { useActionState } from "react";
import { z } from "zod";

const emailSchema = z.string().email();
type SubscribeState = { ok: true; email: string } | { ok: false; error: string } | null;

export function SubscribeForm() {
  const [state, action, isPending] = useActionState<SubscribeState, FormData>(
    async (_prev, formData) => {
      const res = emailSchema.safeParse(formData.get("email"));
      return res.success ? { ok: true, email: res.data } : { ok: false, error: "Invalid email" };
    },
    null
  );

  return (
    <form action={action}>
      <input name="email" type="email" />
      <button type="submit" disabled={isPending}>Subscribe</button>
      {state && !state.ok && <p role="alert">{state.error}</p>}
    </form>
  );
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Verifying React 19 `ref` Forwarding in Vitest</summary>

Write a Vitest test asserting that `TextArea` binds a `createRef<HTMLTextAreaElement>()` to the rendered `<textarea>`.

```tsx
import { render } from "@testing-library/react";
import { createRef } from "react";
import { describe, expect, it } from "vitest";
import { TextArea } from "./TextArea";

describe("TextArea", () => {
  it("binds React 19 ref prop to textarea element", () => {
    const ref = createRef<HTMLTextAreaElement>();
    render(<TextArea ref={ref} aria-label="Notes" />);
    expect(ref.current).toBeInstanceOf(HTMLTextAreaElement);
  });
});
```
</details>

---

**Navigation:** [← Previous: Advanced Typing Patterns](./05-advanced-typing-patterns.md) | [Module Index](./README.md) | [Next: Polymorphic Components →](./07-polymorphic-components.md)
