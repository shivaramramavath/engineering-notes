# Design-System Field Components (UI-Only)

- **Topic**: `06-forms`
- **React version**: React 19.3 (native `ref` prop, zero `forwardRef`)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, React Hook Form 7.93, axe-core
- **Bundle / compiler notes**: Pure `ui/` primitives have 0 KB form-library overhead and are 100% auto-memoizable by React Compiler 1.0.

---

## 1. Concept Overview

Design-system form primitives—`<Field>`, `<TextInput>`, and `<Select>`—belong in `shared/ui/` or `features/<feature>/ui/`. Their job is strictly visual and semantic: render `<label>`, hint text, native control, and error message with correct `id`, `htmlFor`, `aria-invalid`, and `aria-describedby` wiring.

```text
model/ (useForm, register, zodResolver)
   │  passes { name, ref, onChange, onBlur } + error?: string
   ▼
ui/ProfileFormView
   ├── ui/TextInput  ──▶ ui/Field (label + hint + <input> + error)
   └── ui/Select     ──▶ ui/Field (label + hint + <select> + error)
```

Because they **never** import `react-hook-form`, `@tanstack/react-query`, `zustand`, or `zod`, the exact same `<TextInput>` works with RHF `register()`, RHF `Controller`, React 19 `<form action>`, or plain `useState`.

---

## 2. Key Mechanics & Architecture

1. **React 19 `ref` as a regular prop**: In React 19, function components accept `ref?: Ref<HTMLInputElement>` directly in props—no `forwardRef` wrapper needed. Spreading `{...form.register('email')}` from `model/` attaches RHF's `ref` callback directly to the underlying `<input>`.
2. **Deterministic ARIA IDs**: Using a required `id` (or `useId()` fallback) lets `<Field>` link `<label htmlFor={id}>`, `${id}-hint`, and `${id}-error` without runtime collisions.
3. **`aria-describedby` composition**: Combine hint ID and error ID cleanly (`[hint ? `${id}-hint` : null, error ? `${id}-error` : null].filter(Boolean).join(' ') || undefined`).

### Technical Characteristics Table

| Characteristic | Behavior in React 19.3 |
| :--- | :--- |
| **Execution Phase** | Pure render; `ref` callback from RHF attaches during commit phase |
| **Batching Semantics** | Renders synchronously with parent props; no internal async state |
| **StrictMode Behavior** | React 19 runs `ref` cleanup/re-attach in StrictMode; native DOM `ref` handles this safely |
| **React Compiler Impact** | Fully auto-memoized; only re-renders when `error`, `hint`, or input props change |

---

## 3. Real-World Code Examples

### Basic: Accessible `<Field>` + `<TextInput>` (Verified in Workspace)

```tsx
// ui/TextInput.tsx
import type { InputHTMLAttributes, Ref } from 'react';

export interface FieldProps {
  id: string;
  label: string;
  error?: string;
  hint?: string;
  required?: boolean;
  children: React.ReactNode;
}

export function Field({ id, label, error, hint, required, children }: FieldProps) {
  return (
    <div data-field={id}>
      <label htmlFor={id}>
        {label}
        {required ? <span aria-hidden="true"> *</span> : null}
      </label>
      {hint ? <p id={`${id}-hint`}>{hint}</p> : null}
      {children}
      {error ? (
        <p id={`${id}-error`} role="alert">
          {error}
        </p>
      ) : null}
    </div>
  );
}

export interface TextInputProps extends Omit<InputHTMLAttributes<HTMLInputElement>, 'id'> {
  id: string;
  label: string;
  error?: string;
  hint?: string;
  ref?: Ref<HTMLInputElement>;
}

export function TextInput({
  id,
  label,
  error,
  hint,
  required,
  ref,
  ...inputProps
}: TextInputProps) {
  const describedBy =
    [hint ? `${id}-hint` : null, error ? `${id}-error` : null]
      .filter(Boolean)
      .join(' ') || undefined;

  return (
    <Field id={id} label={label} error={error} hint={hint} required={required}>
      <input
        {...inputProps}
        ref={ref}
        id={id}
        required={required}
        aria-invalid={error ? 'true' : undefined}
        aria-describedby={describedBy}
      />
    </Field>
  );
}
```

### Realistic: `<Select>` Reusing `<Field>`

```tsx
// ui/Select.tsx
import type { Ref, SelectHTMLAttributes } from 'react';
import { Field } from './TextInput';

export interface SelectOption {
  value: string;
  label: string;
}

export interface SelectProps extends Omit<SelectHTMLAttributes<HTMLSelectElement>, 'id'> {
  id: string;
  label: string;
  options: readonly SelectOption[];
  error?: string;
  hint?: string;
  ref?: Ref<HTMLSelectElement>;
}

export function Select({
  id,
  label,
  options,
  error,
  hint,
  required,
  ref,
  ...selectProps
}: SelectProps) {
  const describedBy =
    [hint ? `${id}-hint` : null, error ? `${id}-error` : null]
      .filter(Boolean)
      .join(' ') || undefined;

  return (
    <Field id={id} label={label} error={error} hint={hint} required={required}>
      <select
        {...selectProps}
        ref={ref}
        id={id}
        required={required}
        aria-invalid={error ? 'true' : undefined}
        aria-describedby={describedBy}
      >
        {options.map((opt) => (
          <option key={opt.value} value={opt.value}>
            {opt.label}
          </option>
        ))}
      </select>
    </Field>
  );
}
```

### Edge Case: Avoiding `Omit` Pitfalls & Preserving `type="email"`

Notice `Omit<InputHTMLAttributes<HTMLInputElement>, 'id'>` prevents duplicate `id` conflicts while preserving `type`, `autoComplete`, `placeholder`, and RHF's `{ name, ref, onChange, onBlur }`.

```text
Output (pnpm test -- src/features/forms-demo/ui/ProfileFormView.test.tsx):
 ✓ src/features/forms-demo/ui/ProfileFormView.test.tsx (2 tests) 255ms
   - renders accessible inputs and has zero axe violations
   - links aria-invalid, aria-describedby, and error summary on validation failure
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Wrapping `TextInput` in `forwardRef` in React 19 | Legacy boilerplate; `forwardRef` is deprecated in React 19 | Accept `ref?: Ref<HTMLInputElement>` directly as a prop |
| Importing `useFormContext` or `FieldError` type from RHF in `ui/` | Couples `ui/` to `react-hook-form` and fails ESLint boundary checks | Accept `error?: string` in `ui/` and map `errors.x?.message` in `model/` |
| Putting `placeholder` instead of `<label>` | Screen readers and sighted users lose context once typing starts | Always render `<label htmlFor={id}>` |
| Setting `aria-invalid="false"` or `aria-describedby=""` | Empty `aria-describedby=""` can confuse assistive tech | Use `undefined` when there is no error or hint so the attribute is omitted |
| Spreading `{...props}` *after* `id` or `aria-invalid` | Caller props accidentally overwrite internal `id` or ARIA wiring | Spread `{...inputProps}` first, then set `ref`, `id`, `aria-invalid`, `aria-describedby` |
| Hardcoding `role="alert"` on empty `<p>` elements | Empty live regions can trigger noisy announcements | Conditionally render `{error ? <p id={...} role="alert">{error}</p> : null}` |

---

## 5. React Internals: Beneath the Abstraction

In React 19, `ref` is passed inside the `props` object of `<TextInput>` just like `id` or `label`. When `<TextInput>` renders `<input ref={ref} ... />`, React attaches RHF's callback ref (`(el) => { ... }`) to the HostComponent Fiber (`input`). When the component unmounts or re-binds, React 19 invokes any returned ref cleanup function automatically.

---

## 6. Performance, Bundling & React Compiler

- Because `<Field>`, `<TextInput>`, and `<Select>` are pure functions of their props, React Compiler 1.0 memoizes their JSX output automatically.
- `select` options arrays should be stable references (e.g., module-level `const` or memoized in `model/`) so `<Select>` doesn't re-render unnecessarily when another field changes.

---

## 7. Accessibility (a11y) & Usability

- **Required indicator**: Render `<span aria-hidden="true"> *</span>` visually while keeping `required` (or `aria-required="true"`) on the native control so screen readers don't announce "star".
- **Hint + Error**: Joining `${id}-hint` and `${id}-error` in `aria-describedby` ensures screen readers read both the constraint ("Max 160 characters") and the validation error.
- **Automated audit**: Verified with `axe-core` in `ProfileFormView.test.tsx` with 0 violations.

---

## 8. Testing & Verification Patterns

Test `ui/` primitives with **props only**—zero providers, zero RHF, zero TanStack Query:

```tsx
// ui/TextInput.test.tsx
import { render, screen } from '@testing-library/react';
import axe from 'axe-core';
import { describe, expect, it } from 'vitest';
import { TextInput } from './TextInput';

describe('TextInput', () => {
  it('links hint and error in aria-describedby with zero axe violations', async () => {
    const { container } = render(
      <TextInput id="bio" label="Bio" hint="Max 160 chars" error="Too long" />
    );
    const input = screen.getByLabelText('Bio');
    expect(input).toHaveAttribute('aria-describedby', 'bio-hint bio-error');
    expect(input).toHaveAttribute('aria-invalid', 'true');
    const results = await axe.run(container);
    expect(results.violations).toHaveLength(0);
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `forwardRef` mandatory for custom input wrappers | Required `React.forwardRef<HTMLInputElement, TextInputProps>(...)` |
| **React 18** | `useId()` added for SSR-safe field IDs | Still needed `forwardRef` |
| **React 19** | `ref` is a normal prop; ref callbacks support cleanup functions | Remove `forwardRef`; accept `ref?: Ref<HTMLInputElement>` directly |

---

## 10. Security & Hardening

- Never pass raw HTML into `label`, `hint`, or `error` via `dangerouslySetInnerHTML`; render them as React text children so React escapes any server-returned error strings.
- Avoid spreading unknown `data` objects from API responses directly onto `<input {...props} />`; type `TextInputProps` with `InputHTMLAttributes<HTMLInputElement>`.

---

## 11. Real-World Case Study

A SaaS platform standardized 30+ forms on three `shared/ui/` primitives (`Field`, `TextInput`, `Select`). When they later migrated two high-traffic settings forms from RHF to React 19 `<form action>` and kept 28 forms on RHF, **zero `ui/` field components had to change**—only the `model/` layer swapped `register()` for `name` + `defaultValue`.

---

## 12. Interview Q&A

<details>
<summary>1. Why keep Field, TextInput, and Select completely free of react-hook-form?</summary>

It decouples your design system from form-state libraries, enables zero-provider unit tests, allows React Compiler auto-memoization, and lets you reuse the same inputs with RHF, TanStack Form, or native React 19 Form Actions.
</details>

<details>
<summary>2. How does React 19 change ref forwarding in design-system inputs?</summary>

React 19 passes `ref` as a standard prop to function components, so `forwardRef` is no longer needed. You simply type `ref?: Ref<HTMLInputElement>` and forward it to `<input ref={ref} />`.
</details>

<details>
<summary>3. Why should error be string | undefined instead of RHF's FieldError?</summary>

Passing `error?: string` keeps `ui/` independent of RHF's `FieldError` type and forces `model/` to resolve the display message (including i18n or fallback strings) before rendering.
</details>

<details>
<summary>4. How should aria-describedby handle both a hint and an error message?</summary>

Render both IDs (`${id}-hint` and `${id}-error`) when present and join them with a space. When neither is present, pass `undefined` so React omits the attribute.
</details>

<details>
<summary>5. Why spread {...inputProps} before id and aria-invalid?</summary>

Spreading `{...inputProps}` first ensures the component's own `id`, `ref`, `aria-invalid`, and `aria-describedby` cannot be accidentally clobbered by caller props.
</details>

<details>
<summary>6. Should required fields use HTML required or aria-required?</summary>

Using native `required` with `noValidate` on `<form>` gives assistive technologies semantic required state while letting your `model/` validation (e.g., Zod + RHF) handle custom error messages instead of browser native popups.
</details>

<details>
<summary>7. How do you make an icon or asterisk in a label accessible?</summary>

Wrap the decorative `*` in `<span aria-hidden="true"> *</span>` so screen readers rely on the input's `required` / `aria-required` attribute instead of reading "star".
</details>

<details>
<summary>8. Can you test these components with axe-core without mounting a full app?</summary>

Yes. Render `<TextInput ... />` with plain props in Vitest + Testing Library and run `axe.run(container)` with zero providers.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Build a UI-only Checkbox component</summary>

Create `ui/Checkbox.tsx` with `id`, `label`, `error`, and React 19 `ref?: Ref<HTMLInputElement>`.

```tsx
import type { InputHTMLAttributes, Ref } from 'react';

interface CheckboxProps extends Omit<InputHTMLAttributes<HTMLInputElement>, 'id' | 'type'> {
  id: string;
  label: string;
  error?: string;
  ref?: Ref<HTMLInputElement>;
}

export function Checkbox({ id, label, error, ref, ...rest }: CheckboxProps) {
  return (
    <div>
      <label htmlFor={id}>
        <input
          {...rest}
          ref={ref}
          id={id}
          type="checkbox"
          aria-invalid={error ? 'true' : undefined}
          aria-describedby={error ? `${id}-error` : undefined}
        />
        {label}
      </label>
      {error ? <p id={`${id}-error`} role="alert">{error}</p> : null}
    </div>
  );
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Add a character counter slot to Field</summary>

Extend `TextInput` to accept an optional `charCountText?: string` linked via `aria-describedby`.

```tsx
// Add `${id}-count` to describedBy when charCountText is provided
const describedBy = [
  hint ? `${id}-hint` : null,
  charCountText ? `${id}-count` : null,
  error ? `${id}-error` : null,
].filter(Boolean).join(' ') || undefined;
```
</details>

<details>
<summary>Exercise 3 (Medium): Build a UI-only Textarea component with auto-ID fallback</summary>

Use React's `useId()` when `id` is omitted so `<Textarea label="Notes" />` always has a valid `htmlFor`.

```tsx
import { useId, type Ref, type TextareaHTMLAttributes } from 'react';
import { Field } from './TextInput';

interface TextareaProps extends TextareaHTMLAttributes<HTMLTextAreaElement> {
  label: string;
  error?: string;
  ref?: Ref<HTMLTextAreaElement>;
}

export function Textarea({ id, label, error, ref, ...rest }: TextareaProps) {
  const autoId = useId();
  const resolvedId = id ?? autoId;
  return (
    <Field id={resolvedId} label={label} error={error}>
      <textarea
        {...rest}
        ref={ref}
        id={resolvedId}
        aria-invalid={error ? 'true' : undefined}
        aria-describedby={error ? `${resolvedId}-error` : undefined}
      />
    </Field>
  );
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Write an axe-core test for Select with error state</summary>

Verify `<Select>` passes `axe.run(container)` and sets `aria-invalid="true"`.

```tsx
import { render, screen } from '@testing-library/react';
import axe from 'axe-core';
import { expect, it } from 'vitest';
import { Select } from './Select';

it('Select has zero axe violations in error state', async () => {
  const { container } = render(
    <Select
      id="role"
      label="Role"
      options={[{ value: 'engineer', label: 'Engineer' }]}
      error="Role is required"
    />
  );
  expect(screen.getByLabelText('Role')).toHaveAttribute('aria-invalid', 'true');
  expect((await axe.run(container)).violations).toHaveLength(0);
});
```
</details>

<details>
<summary>Exercise 5 (Hard): Create a RadioGroup UI-only component using fieldset/legend</summary>

Render a `<fieldset>` with `<legend>` and individual radio inputs without importing RHF.

```tsx
import type { ChangeEventHandler, Ref } from 'react';

interface RadioGroupProps {
  name: string;
  legend: string;
  options: readonly { value: string; label: string }[];
  value?: string;
  error?: string;
  onChange?: ChangeEventHandler<HTMLInputElement>;
  ref?: Ref<HTMLInputElement>;
}

export function RadioGroup({ name, legend, options, error, onChange, ref }: RadioGroupProps) {
  return (
    <fieldset aria-describedby={error ? `${name}-error` : undefined}>
      <legend>{legend}</legend>
      {options.map((opt, idx) => (
        <label key={opt.value}>
          <input
            ref={idx === 0 ? ref : undefined}
            type="radio"
            name={name}
            value={opt.value}
            onChange={onChange}
          />
          {opt.label}
        </label>
      ))}
      {error ? <p id={`${name}-error`} role="alert">{error}</p> : null}
    </fieldset>
  );
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Wire TextInput and Select into a RHF view-model</summary>

Connect `TextInput` and `Select` to `useForm` in `model/useProfileViewModel.ts` while keeping `ui/` 100% pure.

```tsx
// model/useProfileViewModel.ts
import { useForm } from 'react-hook-form';

export function useProfileViewModel() {
  const { register, formState: { errors } } = useForm({
    defaultValues: { fullName: '', role: 'engineer' },
  });
  return {
    fullNameProps: register('fullName', { required: 'Required' }),
    roleProps: register('role'),
    errors: {
      fullName: errors.fullName?.message,
      role: errors.role?.message,
    },
  };
}
```
</details>

---

**Navigation:** [← Previous: Form Context vs Prop Passing with UI-Only Fields](./18-form-context-vs-prop-passing-with-ui-only-fields.md) | [Module Index](./README.md) | [Next: Autosave and Drafts →](./20-autosave-and-drafts.md)
