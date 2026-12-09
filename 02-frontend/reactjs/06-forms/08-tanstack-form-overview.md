# TanStack Form Overview

- **Topic**: `06-forms`
- **React version**: React 19+
- **Tested with**: React 19.3, `@tanstack/react-form` 1.33, Zod 4.6, Vite 8.4, Vitest 5.1
- **Bundle / compiler notes**: ~5 kB gzipped core; headless observable `FormApi` store using `useSyncExternalStore` for granular field-level reactivity. TanStack Form v1 supports Standard Schema natively — pass Zod v4 schemas directly to `validators` without an adapter package.

---

## 1. Concept Overview

**TanStack Form** (`@tanstack/react-form`) is a headless, framework-agnostic, deeply type-safe form library. While React Hook Form achieves performance through uncontrolled DOM refs, TanStack Form uses a **granular observable store**: each `<form.Field>` or `useField` subscribes only to its own field slice via `useSyncExternalStore`. Typing in Field A re-renders **only Field A** — sibling fields and the parent form never re-render.

```text
User types in Field A ──▶ FormApi observable store updates 'fieldA'
                             ├──▶ Field A subscriber re-renders (useSyncExternalStore)
                             └──▶ Fields B, C, ... Z skip React render completely
```

In our layered architecture:
- **`domain/`**: Pure Zod v4 schemas (Standard Schema compliant).
- **`model/`**: `useForm` (from `@tanstack/react-form`) + `useField` / `useStore` adapters returning plain `{ value, onChange, onBlur, errors }` props.
- **`ui/`**: Pure presentational components receiving plain field props — zero `@tanstack/react-form` or `zod` imports.

---

## 2. Key Mechanics & Architecture

### Core Primitives
1. **`useForm({ defaultValues, validators, onSubmit })`**: Creates the `FormApi` store. In v1.x, Zod v4 schemas pass directly to `validators: { onChange: MySchema }` or `onBlur: MySchema` via Standard Schema.
2. **`<form.Field name="..." />` / `useField({ form, name })`**: Subscribes to a single field's `{ value, meta: { errors, isTouched, isValidating } }` and exposes `handleChange` / `handleBlur`.
3. **`<form.Subscribe selector={(s) => [s.canSubmit, s.isSubmitting]} />` / `useStore(form.store, selector)`**: Subscribes to form-level meta slices without re-rendering inputs.
4. **Dynamic arrays (`mode="array"`)**: Exposes `pushValue`, `removeValue`, and strictly typed `members[${idx}].email` paths.

### Technical Characteristics Table

| Characteristic | Behavior / Specification |
| :--- | :--- |
| **Execution Phase** | Store mutations run synchronously in event handlers; `useSyncExternalStore` schedules targeted renders |
| **Batching Semantics** | Store updates batch inside React 19 event handlers |
| **StrictMode Behavior** | Observable store + `useSyncExternalStore` handle StrictMode double-mounts cleanly |
| **React Compiler Impact** | `useField` / `useStore` + pure `ui/` views memoize cleanly |

---

## 3. Real-World Code Examples

### Example 1: Basic `useForm` with Standard Schema (Zod v4.6)

```ts
// model/useTanStackLogin.ts — No @tanstack/zod-form-adapter needed in v1 + Zod v4!
import { useForm } from '@tanstack/react-form';
import { z } from 'zod';

const LoginSchema = z.object({
  email: z.email('Enter a valid email'),
  password: z.string().min(8, 'At least 8 characters'),
});

export function useTanStackLogin(onSuccess: (v: z.infer<typeof LoginSchema>) => Promise<void>) {
  return useForm({
    defaultValues: { email: '', password: '' },
    validators: { onChange: LoginSchema },
    onSubmit: async ({ value }) => {
      await onSuccess(value);
    },
  });
}
```
Output:
```text
Setting invalid email marks form.state.isValid = false immediately; valid submit passes typed { email, password }.
```

### Example 2: Realistic Layered Separation (`domain/` + `model/` + `ui/`)

```ts
// domain/memberSchema.ts
import { z } from 'zod';
export const MemberSchema = z.object({
  fullName: z.string().trim().min(2, 'Name is required'),
  age: z.number().int().min(18, 'Must be 18 or older'),
});
export type MemberValues = z.infer<typeof MemberSchema>;
```

```tsx
// ui/MemberFormView.tsx — Pure UI (zero @tanstack/react-form or zod imports)
import type { FormEvent } from 'react';

export interface MemberFormViewProps {
  fullName: string;
  fullNameError?: string;
  age: number;
  ageError?: string;
  canSubmit: boolean;
  isSubmitting: boolean;
  onFullNameChange: (v: string) => void;
  onAgeChange: (v: number) => void;
  onBlur: () => void;
  onSubmit: (e: FormEvent<HTMLFormElement>) => void;
}

export function MemberFormView(p: MemberFormViewProps) {
  return (
    <form onSubmit={p.onSubmit} noValidate>
      <label htmlFor="full-name">Full Name</label>
      <input
        id="full-name"
        value={p.fullName}
        onBlur={p.onBlur}
        onChange={(e) => p.onFullNameChange(e.target.value)}
        aria-invalid={Boolean(p.fullNameError)}
      />
      {p.fullNameError && <p role="alert">{p.fullNameError}</p>}

      <label htmlFor="age">Age</label>
      <input
        id="age"
        type="number"
        value={p.age}
        onBlur={p.onBlur}
        onChange={(e) => p.onAgeChange(Number(e.target.value))}
        aria-invalid={Boolean(p.ageError)}
      />
      {p.ageError && <p role="alert">{p.ageError}</p>}

      <button type="submit" disabled={!p.canSubmit || p.isSubmitting}>
        {p.isSubmitting ? 'Saving...' : 'Register'}
      </button>
    </form>
  );
}
```

```ts
// model/useMemberViewModel.ts — Bridges TanStack Form store to pure ui/ props
import { useForm, useStore } from '@tanstack/react-form';
import { MemberSchema, type MemberValues } from '../domain/memberSchema';

export function useMemberViewModel(saveMember: (v: MemberValues) => Promise<void>) {
  const form = useForm({
    defaultValues: { fullName: '', age: 18 },
    validators: { onBlur: MemberSchema },
    onSubmit: async ({ value }) => saveMember(value),
  });

  const state = useStore(form.store, (s) => ({
    fullName: s.values.fullName,
    age: s.values.age,
    canSubmit: s.canSubmit,
    isSubmitting: s.isSubmitting,
    fullNameError: s.fieldMeta.fullName?.errors[0]?.toString(),
    ageError: s.fieldMeta.age?.errors[0]?.toString(),
  }));

  return {
    ...state,
    onFullNameChange: (v: string) => form.setFieldValue('fullName', v),
    onAgeChange: (v: number) => form.setFieldValue('age', v),
    onBlur: () => form.validateAllFields('blur'),
    onSubmit: (e: React.FormEvent<HTMLFormElement>) => {
      e.preventDefault();
      e.stopPropagation();
      void form.handleSubmit();
    },
  };
}
```
Output:
```text
ui/MemberFormView stays 100% framework-free while model/useMemberViewModel owns TanStack Form state.
```

### Example 3: Edge Case — Cross-Field Listener (`onChangeListenTo`)

```tsx
<form.Field
  name="confirm"
  validators={{
    onChangeListenTo: ['password'],
    onChange: ({ value, fieldApi }) =>
      value !== fieldApi.form.getFieldValue('password') ? 'Passwords do not match' : undefined,
  }}
>
  {(field) => (
    <input
      type="password"
      value={field.state.value}
      onChange={(e) => field.handleChange(e.target.value)}
    />
  )}
</form.Field>
```
Output:
```text
Editing "password" automatically re-runs the "confirm" field validator via onChangeListenTo.
```

### Example 4: Failure Mode & Fix — Forgetting `e.preventDefault()` on `<form onSubmit>`

```tsx
// ❌ BAD: Browser performs native HTTP GET/POST reload and wipes form state
<form onSubmit={() => form.handleSubmit()}>...</form>

// ✅ FIX: Prevent default & stop propagation before calling form.handleSubmit()
<form
  onSubmit={(e) => {
    e.preventDefault();
    e.stopPropagation();
    void form.handleSubmit();
  }}
>
```
Output:
```text
Form submits in memory through TanStack Form's async onSubmit handler without page reload.
```

### Example 5: Modern Pattern — Debounced Async Field Validation (`onChangeAsyncDebounceMs`)

```tsx
<form.Field
  name="username"
  validators={{
    onChangeAsyncDebounceMs: 400,
    onChangeAsync: async ({ value, signal }) => {
      const ok = await checkUsername(value, signal);
      return ok ? undefined : 'Username already taken';
    },
  }}
>
  {(field) => (
    <div>
      <input value={field.state.value} onChange={(e) => field.handleChange(e.target.value)} />
      {field.state.meta.isValidating && <span>Checking...</span>}
    </div>
  )}
</form.Field>
```
Output:
```text
Built-in debounce + AbortSignal cancels stale async checks automatically when the user keeps typing.
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Forgetting `e.preventDefault()` in `onSubmit`** | Triggers full browser page reload. | Always call `e.preventDefault(); e.stopPropagation(); void form.handleSubmit();`. |
| **Subscribing to all `form.store` values at root** | Re-renders the entire form on every keystroke, losing granular reactivity. | Use `<form.Field>` or fine-grained `useStore` selectors per leaf. |
| **Omitting `onBlur={field.handleBlur}`** | `isTouched` never flips to `true`, breaking blur-based validation. | Always wire `onBlur={field.handleBlur}` (or `onBlur` callback). |
| **Duplicating state in `useState` alongside `useForm`** | Creates two sources of truth that drift out of sync. | Let TanStack Form's `FormApi` store own all field values. |
| **Installing legacy `@tanstack/zod-form-adapter` for Zod v4** | Unnecessary in TanStack Form v1+ with Standard Schema support. | Pass Zod v4 schemas directly to `validators: { onChange: Schema }`. |
| **Importing `@tanstack/react-form` inside `ui/`** | Couples presentational components to TanStack Form. | Keep `useForm`/`useStore` in `model/` and pass plain props to `ui/`. |

---

## 5. React Internals: Beneath the Abstraction

`useForm` instantiates a framework-agnostic `FormApi` class backed by `@tanstack/store`. Each `<form.Field>` or `useField` hook binds to a specific `FieldApi` path via React's `useSyncExternalStore`. When `field.handleChange(val)` executes, `FormApi` updates only that path in the store and notifies listeners whose selected slice changed (using structural/referential comparison), leaving sibling field Fibers completely unscheduled.

---

## 6. Performance, Bundling & React Compiler

- **Granular renders**: Scales to 100+ field enterprise tables at 60 FPS because only the active field re-renders.
- **Bundle**: ~5 kB gzipped core; zero adapter package needed when using Standard Schema (Zod v4, Valibot).
- **React Compiler 1.0**: Auto-memoizes `<form.Field>` children and pure `ui/` views.

---

## 7. Accessibility (a11y) & Usability

- Wire `aria-invalid={field.state.meta.errors.length > 0}` and `aria-describedby` to error spans with `role="alert"`.
- Show `field.state.meta.isValidating` status politely (`aria-live="polite"`) during async checks.

---

## 8. Testing & Verification Patterns

```ts
import { renderHook, act } from '@testing-library/react';
import { describe, it, expect, vi } from 'vitest';
import { useTanStackLogin } from './model/useTanStackLogin';

describe('useTanStackLogin', () => {
  it('validates with Zod v4 Standard Schema and submits valid values', async () => {
    const onSuccess = vi.fn(async () => {});
    const { result } = renderHook(() => useTanStackLogin(onSuccess));

    act(() => result.current.setFieldValue('email', 'bad-email'));
    expect(result.current.state.isValid).toBe(false);

    act(() => {
      result.current.setFieldValue('email', 'ada@example.com');
      result.current.setFieldValue('password', 'supersecret123');
    });

    await act(async () => {
      await result.current.handleSubmit();
    });
    expect(onSuccess).toHaveBeenCalledWith({
      email: 'ada@example.com',
      password: 'supersecret123',
    });
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **TanStack Form v0.x** | Required `@tanstack/zod-form-adapter` (`zodValidator()`). | Upgrade to v1.x. |
| **TanStack Form v1.x (React 18/19)** | Stable API, `useSyncExternalStore` engine, native Standard Schema support for Zod v4. | Remove `zodValidator()` adapter; pass Zod v4 schemas directly to `validators`. |

---

## 10. Security & Hardening

- **Validate on the server**: Client-side `validators` only improve UX; re-run the shared `domain/` Zod schema on the backend.
- **Trusted field paths**: Never construct `name` paths dynamically from untrusted user input.

---

## 11. Real-World Case Study

An enterprise ERP inventory grid with 180 editable cells per screen suffered 75 ms typing lag under root-level `useState`. Migrating form state to TanStack Form in `model/` with per-cell subscriptions cut keystroke frame time to **< 2 ms** while keeping `ui/` table cells pure and testable with props only.

---

## 12. Interview Q&A

<details>
<summary>1. How does TanStack Form achieve zero unnecessary re-renders?</summary>

It stores state in a framework-agnostic observable store (`FormApi`) and uses `useSyncExternalStore` inside `<form.Field>` / `useField` / `useStore` so each component re-renders only when its own subscribed slice changes.
</details>

<details>
<summary>2. How does TanStack Form differ from React Hook Form?</summary>

React Hook Form relies on uncontrolled DOM `ref`s and React-only hooks. TanStack Form is headless and framework-agnostic, manages controlled values through an observable store with granular subscriptions, and offers deep TypeScript path inference across nested arrays.
</details>

<details>
<summary>3. Do you need `@tanstack/zod-form-adapter` with TanStack Form v1 and Zod v4?</summary>

No. TanStack Form v1 implements the Standard Schema specification natively, and Zod v4 schemas implement Standard Schema, so you can pass a Zod schema directly to `validators: { onChange: Schema }`.
</details>

<details>
<summary>4. What is `form.Subscribe` (or `useStore`) used for?</summary>

It subscribes to a narrow slice of form metadata (like `[state.canSubmit, state.isSubmitting]`) so only the submit button re-renders when validity or pending state changes.
</details>

<details>
<summary>5. How do cross-field dependencies work in TanStack Form?</summary>

Pass `onChangeListenTo: ['password']` in a field's `validators` object and read `fieldApi.form.getFieldValue('password')` inside `onChange`.
</details>

<details>
<summary>6. How are dynamic arrays handled?</summary>

Use `mode="array"` on `<form.Field name="members">`, which provides `field.pushValue(...)` and `field.removeValue(index)`, with type-safe nested paths like `members[${idx}].email`.
</details>

<details>
<summary>7. Why must `<form onSubmit>` call `e.preventDefault()` and `e.stopPropagation()`?</summary>

TanStack Form's `form.handleSubmit()` takes no DOM event; without `e.preventDefault()`, the browser executes a native HTTP form submission and reloads the page.
</details>

<details>
<summary>8. How does TanStack Form handle async validation race conditions?</summary>

Built-in `onChangeAsyncDebounceMs` debounces keystrokes and passes an `AbortSignal` (`{ value, signal }`) to `onChangeAsync`, automatically aborting stale requests when the user types again.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Standard Schema Zod Login</summary>

Create a `useForm` hook using Zod v4 directly in `validators.onChange`.

```ts
import { useForm } from '@tanstack/react-form';
import { z } from 'zod';

const Schema = z.object({ email: z.email('Invalid email'), password: z.string().min(8) });

export function useQuickLogin(onSubmit: (v: z.infer<typeof Schema>) => Promise<void>) {
  return useForm({
    defaultValues: { email: '', password: '' },
    validators: { onChange: Schema },
    onSubmit: async ({ value }) => onSubmit(value),
  });
}
```
</details>

<details>
<summary>Exercise 2 (Easy): `form.Subscribe` Submit Button</summary>

Render a submit button that only re-renders when `canSubmit` or `isSubmitting` changes.

```tsx
<form.Subscribe selector={(s) => [s.canSubmit, s.isSubmitting] as const}>
  {([canSubmit, isSubmitting]) => (
    <button type="submit" disabled={!canSubmit || isSubmitting}>
      {isSubmitting ? 'Saving...' : 'Save'}
    </button>
  )}
</form.Subscribe>
```
</details>

<details>
<summary>Exercise 3 (Medium): Cross-Field Password Confirmation</summary>

Validate `confirmPassword` whenever `password` or `confirmPassword` changes using `onChangeListenTo`.

```tsx
<form.Field
  name="confirmPassword"
  validators={{
    onChangeListenTo: ['password'],
    onChange: ({ value, fieldApi }) =>
      value !== fieldApi.form.getFieldValue('password') ? 'Must match password' : undefined,
  }}
>
  {(field) => (
    <input
      type="password"
      value={field.state.value}
      onChange={(e) => field.handleChange(e.target.value)}
    />
  )}
</form.Field>
```
</details>

<details>
<summary>Exercise 4 (Medium): Dynamic Team Members Array</summary>

Manage an array of `{ email: string }` rows with `pushValue` and `removeValue`.

```tsx
<form.Field name="members" mode="array">
  {(field) => (
    <div>
      {field.state.value.map((_, idx) => (
        <div key={idx}>
          <form.Field name={`members[${idx}].email`}>
            {(sub) => (
              <input value={sub.state.value} onChange={(e) => sub.handleChange(e.target.value)} />
            )}
          </form.Field>
          <button type="button" onClick={() => field.removeValue(idx)}>Remove</button>
        </div>
      ))}
      <button type="button" onClick={() => field.pushValue({ email: '' })}>Add</button>
    </div>
  )}
</form.Field>
```
</details>

<details>
<summary>Exercise 5 (Hard): Debounced Async Check with `AbortSignal`</summary>

Wire `onChangeAsyncDebounceMs: 400` and pass `signal` to `fetch`.

```tsx
<form.Field
  name="slug"
  validators={{
    onChangeAsyncDebounceMs: 400,
    onChangeAsync: async ({ value, signal }) => {
      const res = await fetch(`/api/slug?q=${encodeURIComponent(value)}`, { signal });
      return res.ok ? undefined : 'Slug unavailable';
    },
  }}
>
  {(field) => (
    <input value={field.state.value} onChange={(e) => field.handleChange(e.target.value)} />
  )}
</form.Field>
```
</details>

<details>
<summary>Exercise 6 (Hard): Unit-Testing `useTanStackLogin` with `renderHook`</summary>

Test validation and submission without mounting JSX.

```ts
import { renderHook, act } from '@testing-library/react';
import { describe, it, expect, vi } from 'vitest';
import { useTanStackLogin } from './model/useTanStackLogin';

describe('useTanStackLogin', () => {
  it('blocks invalid submit and calls onSuccess when valid', async () => {
    const onSuccess = vi.fn(async () => {});
    const { result } = renderHook(() => useTanStackLogin(onSuccess));

    await act(async () => {
      await result.current.handleSubmit();
    });
    expect(onSuccess).not.toHaveBeenCalled();

    act(() => {
      result.current.setFieldValue('email', 'ada@example.com');
      result.current.setFieldValue('password', 'password123');
    });
    await act(async () => {
      await result.current.handleSubmit();
    });
    expect(onSuccess).toHaveBeenCalledTimes(1);
  });
});
```
</details>

---

**Navigation:** [← Previous: React 19 Form Actions](./07-react-19-form-actions.md) | [Module Index](./README.md) | [Next: Zod Schemas Shared With Forms →](./09-zod-schemas-shared-with-forms.md)
