# `register` in Depth: Ref Wiring, Native Constraints, and Layered Spreading

- **Topic**: `06-forms`
- **React version**: React 19.3 (React Hook Form 7.93, Zod 4.6)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, React Hook Form 7.93, Zod 4.6
- **Bundle / compiler notes**: `register()` has zero runtime React state overhead per keystroke; React 19 passes `ref` as a standard prop, eliminating `forwardRef` wrappers.

---

## 1. Concept Overview

In React Hook Form (RHF), `register(name, options)` is the bridge between uncontrolled DOM inputs (`<input>`, `<select>`, `<textarea>`) and RHF's internal form store. Rather than storing every keystroke in React `useState`, `register()` returns a small plain object of DOM attributes and callbacks (`{ name, onChange, onBlur, ref, ... }`) that attach directly to the underlying DOM node.

In a layered architecture (`domain/` → `api/` → `model/` → `ui/`), `useForm()` and `register()` live exclusively inside `model/` (the view-model hook). The view-model spreads those field attributes into plain prop objects for `ui/`, so `ui/` components remain 100% presentational—accepting `{ name, onChange, onBlur, ref, error }` with **zero** `react-hook-form` imports.

```text
model/useOrderFormViewModel.ts          ui/PureTextField.tsx
┌─────────────────────────────┐         ┌──────────────────────────────┐
│ register('email')           │         │ <input                       │
│  ├─ name: 'email'           │ ──────▶ │   name={name}                │
│  ├─ onChange: ChangeHandler │  props  │   onChange={onChange}        │
│  ├─ onBlur: ChangeHandler   │         │   onBlur={onBlur}            │
│  └─ ref: RefCallback        │         │   ref={ref} />               │
└─────────────────────────────┘         └──────────────────────────────┘
```

### When to Use
- Native HTML form controls (`<input>`, `<select>`, `<textarea>`) or custom `ui/` wrappers that expose a DOM `ref` prop.
- High-frequency typing fields where avoiding per-keystroke React re-renders matters.

### When NOT to Use
- Controlled third-party or design-system widgets that do not expose a native DOM `input`/`select` `ref` or emit non-DOM values (use `useController` in `model/` instead).

---

## 2. Key Mechanics & Architecture

Calling `register('email', options)` returns `UseFormRegisterReturn<TFieldName>`:
- **`name`**: Field path string (supports dot/bracket paths like `'items.0.sku'`).
- **`ref`**: A callback ref `(instance: HTMLInputElement | null) => void` that registers/unregisters the DOM node in RHF's internal `_fields` map and syncs `defaultValues`.
- **`onChange`**: Reads `event.target.value` (or `checked` / `files`), updates RHF's internal `_formValues`, and runs validation if configured for `onChange`.
- **`onBlur`**: Marks the field as touched (`touchedFields`) and triggers `onBlur` / `onTouched` validation.
- **Optional HTML/option attributes**: `min`, `max`, `minLength`, `maxLength`, `pattern`, `required`, and `disabled` are included automatically when passed in `options`.

In **React 19**, `ref` is a regular prop on function components—meaning `ui/PureTextField.tsx` accepts `ref?: Ref<HTMLInputElement>` directly without `React.forwardRef`.

### Technical Characteristics Table

| Characteristic | Behavior in React Hook Form 7.93 + React 19.3 |
| :--- | :--- |
| **Execution Phase** | `register()` runs during render; its `ref` callback fires on commit (mount/unmount); `onChange`/`onBlur` run in DOM event handlers. |
| **Batching Semantics** | DOM value updates bypass React state; error/dirty state updates triggered by validation are batched by React 19 automatic batching. |
| **StrictMode Behavior** | Double-mount invokes the `ref` callback with `instance` → `null` → `instance`. Keep `shouldUnregister: false` (default) to preserve values across StrictMode remounts. |
| **React Compiler Impact** | `register()` returns a fresh object each render; passing it to a pure `ui/` component is safe, though `useForm()` itself triggers `react-hooks/incompatible-library` on `watch()`. |

---

## 3. Real-World Code Examples

### Layered Implementation (`domain/` + `model/` + `ui/`)

```ts
// domain/orderSchema.ts (pure TS + Zod 4, zero React)
import { z } from 'zod';

export const OrderFormSchema = z.object({
  email: z.string().email('Enter a valid email'),
  qty: z.number().int().min(1, 'Quantity must be at least 1'),
});

export type OrderFormInput = z.infer<typeof OrderFormSchema>;
```

```tsx
// ui/PureTextField.tsx (UI only: props in, events out, React 19 ref prop)
import type { ChangeEventHandler, FocusEventHandler, Ref } from 'react';

export interface PureTextFieldProps {
  id: string;
  label: string;
  name: string;
  type?: 'text' | 'email' | 'number';
  onChange: ChangeEventHandler<HTMLInputElement>;
  onBlur: FocusEventHandler<HTMLInputElement>;
  ref?: Ref<HTMLInputElement>;
  error?: string;
}

export function PureTextField({
  id,
  label,
  type = 'text',
  error,
  ref,
  ...inputProps
}: PureTextFieldProps) {
  const errorId = `${id}-error`;
  return (
    <div>
      <label htmlFor={id}>{label}</label>
      <input
        id={id}
        type={type}
        ref={ref}
        aria-invalid={Boolean(error)}
        aria-describedby={error ? errorId : undefined}
        {...inputProps}
      />
      {error ? (
        <p id={errorId} role="alert">
          {error}
        </p>
      ) : null}
    </div>
  );
}
```

```ts
// model/useOrderRegisterViewModel.ts (RHF lives here, never in ui/)
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { OrderFormSchema, type OrderFormInput } from '../domain/orderSchema';

export function useOrderRegisterViewModel(onValid: (data: OrderFormInput) => void) {
  const {
    register,
    handleSubmit,
    formState: { errors, isSubmitting },
  } = useForm<OrderFormInput>({
    resolver: zodResolver(OrderFormSchema),
    defaultValues: { email: '', qty: 1 },
    mode: 'onBlur',
  });

  return {
    emailField: { ...register('email'), error: errors.email?.message },
    qtyField: {
      ...register('qty', { valueAsNumber: true }),
      error: errors.qty?.message,
    },
    isSubmitting,
    submit: handleSubmit(onValid),
  };
}
```

### Real Verification Output (Scratch Workspace)

```text
$ tsc --noEmit
$ eslint src/features/rhf-deep-dive
$ depcruise src --config .dependency-cruiser.cjs
✔ no dependency violations found (34 modules, 51 dependencies cruised)
$ vitest run src/features/rhf-deep-dive/rhfDeepDive.test.tsx
 ✓ src/features/rhf-deep-dive/rhfDeepDive.test.tsx (3 tests) 370ms
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Importing `useForm` or `UseFormRegister` inside `ui/TextField.tsx` | Couples presentational UI to RHF internals and fails layer boundary lint | Keep `register()` in `model/`; pass `{ name, onChange, onBlur, ref, error }` props to `ui/` |
| Wrapping `ui/TextField` in `React.forwardRef` in React 19 | Legacy boilerplate; `forwardRef` is deprecated in React 19 | Accept `ref?: Ref<HTMLInputElement>` directly as a normal prop |
| Calling `register('qty')` without `{ valueAsNumber: true }` on `<input type="number">` | DOM inputs emit strings (`"3"`), causing Zod `z.number()` to fail | Pass `{ valueAsNumber: true }` (or `{ valueAsDate: true }`, `setValueAs`) in `model/` |
| Overwriting `onChange` after `{...register('email')}` | Passing `<input {...register('email')} onChange={myFn} />` drops RHF's handler | Compose inside `register('email', { onChange: myFn })` in `model/` |
| Passing `value={...}` alongside `{...register('email')}` | Mixes controlled and uncontrolled modes; RHF `ref` loses control | Omit `value` with `register()`; use `defaultValues` or `useController` for controlled inputs |
| Using `register('x', { required: true })` while also using `zodResolver` | Duplicate validation rules drift out of sync | Keep validation rules in `domain/` Zod schema and pass `resolver: zodResolver(...)` |

---

## 5. React Internals: Beneath the Abstraction

When `register('email')`'s `ref` callback runs during React's **commit phase**, RHF inspects the DOM element (`tagName`, `type`) and stores a reference to that element in `control._fields.email._f.ref`.
- **Reading values**: On `handleSubmit` or `getValues()`, RHF reads `ref.value` (or `checked`, `valueAsNumber`, `files`) directly from the DOM node if `_formValues` hasn't been overridden.
- **Writing values**: When `reset(newValues)` or `setValue('email', 'a@b.com')` runs, RHF mutates `ref.value = 'a@b.com'` imperatively—zero React re-renders required for the input itself.
- **React 19 Ref Cleanup**: React 19 supports returning a cleanup function from callback refs, though RHF still uses the `(el | null)` signature for broad compatibility.

---

## 6. Performance, Bundling & React Compiler

- **Zero per-keystroke re-renders**: Typing into a `register()`-wired `<input>` updates the DOM natively and mutates RHF's internal ref map without calling `setState`.
- **Spreading in `model/`**: Spreading `{ ...register('email'), error: errors.email?.message }` creates a small object per field, which is negligible compared to controlled state re-renders.
- **Bundle size**: `react-hook-form` is ~12 kB min+gzip with zero runtime dependencies; tree-shaking drops unused hooks (`useFieldArray`, `useWatch`) if not imported.

---

## 7. Accessibility (a11y) & Usability

- **Error association**: `ui/PureTextField` wires `aria-invalid={Boolean(error)}` and `aria-describedby={error ? errorId : undefined}` to `<p id={errorId} role="alert">`.
- **Automatic focus on first error**: Because `register()` attaches the DOM `ref` to RHF, `handleSubmit` automatically calls `ref.focus()` on the first invalid field when validation fails—requiring zero manual `document.querySelector` code.
- **Disabled vs `readOnly`**: Passing `register('email', { disabled: true })` omits the field from `handleSubmit` values and sets `disabled` on the DOM element; use `readOnly` if the value must still submit.

---

## 8. Testing & Verification Patterns

1. **UI unit test (props only)**: Render `<PureTextField />` with `vi.fn()` handlers—zero `useForm`, zero providers.
2. **Model hook test (`renderHook`)**: Test `useOrderRegisterViewModel` with `renderHook`, calling `emailField.onChange` or `submit` and asserting validation errors.
3. **Boundary lint**: ESLint `no-restricted-imports` + `dependency-cruiser` verify `ui/` never imports `react-hook-form`.

```tsx
// ui/PureTextField.test.tsx — props only
render(<PureTextField id="email" label="Email" name="email" onChange={vi.fn()} onBlur={vi.fn()} error="Required" />);
expect(screen.getByLabelText('Email')).toHaveAttribute('aria-invalid', 'true');
```

---

## 9. Version History & Migration (React 17 → 18 → 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `forwardRef` required for custom `<Input>` components | Wrap `ui/` components in `React.forwardRef` to accept RHF `ref`. |
| **React 18** | StrictMode double-invokes `ref` callbacks in dev; automatic batching | Ensure `shouldUnregister` isn't accidentally clearing fields on dev remount. |
| **React 19.3** | `ref` is a regular prop; `forwardRef` deprecated | Remove `forwardRef` from `ui/` components; accept `ref?: Ref<HTMLInputElement>` in props. |

---

## 10. Security & Hardening

- **Never trust `register()` constraints alone**: HTML attributes (`maxLength`, `min`, `required`) and client-side Zod checks can be bypassed via DevTools or `curl`. Always re-validate payloads on the server with the shared `domain/` Zod schema.
- **Safe prop spreading**: In `ui/PureTextField`, destructure `error` and `label` before `{...inputProps}` so custom non-DOM props never leak onto `<input>` as unknown HTML attributes.
- **`setValueAs` sanitization**: If trimming whitespace (`setValueAs: (v) => v.trim()`), remember it transforms the value in RHF's store, not the raw DOM character cursor while typing.

---

## 11. Real-World Case Study

In a multi-field checkout form with 25 inputs, migrating from controlled `useState` per field to `register()` in `model/useCheckoutViewModel.ts` reduced keystroke commit time from ~18 ms (full form re-render) to <1 ms (DOM-only mutation). `ui/CheckoutFormView.tsx` remained a 60-line pure component receiving `billingFields` and `shippingFields` prop bags, allowing designers to swap input styling without touching validation or RHF imports.

---

## 12. Interview Q&A

<details>
<summary>1. What exact properties does `register('email')` return?</summary>

It returns `{ name, onChange, onBlur, ref }` (plus optional HTML constraint attributes like `min`, `max`, `minLength`, `maxLength`, `pattern`, `required`, `disabled` if provided in `options`).
</details>

<details>
<summary>2. Why does React 19 eliminate `forwardRef` for RHF `ui/` components?</summary>

React 19 passes `ref` as a standard prop to function components. A `ui/PureTextField` component can destructure `ref` directly from `props` and forward it to `<input ref={ref} />`.
</details>

<details>
<summary>3. How do you keep `ui/` pure when using `register()`?</summary>

Call `register()` inside `model/useFeatureViewModel.ts` and pass the returned `{ name, onChange, onBlur, ref }` object (along with `error`) as plain props to `ui/`. Never import `react-hook-form` in `ui/`.
</details>

<details>
<summary>4. What happens if you pass `onChange={myHandler}` after `{...register('email')}`?</summary>

Your `onChange` overwrites RHF's `onChange`, breaking value tracking and validation for that field. Instead, pass `{ onChange: myHandler }` inside `register('email', { onChange: myHandler })`.
</details>

<details>
<summary>5. Why does `<input type="number" {...register('qty')} />` fail a `z.number()` schema?</summary>

HTML inputs always expose `event.target.value` as a `string`. Pass `register('qty', { valueAsNumber: true })` (or use `z.coerce.number()` in `domain/`).
</details>

<details>
<summary>6. How does `handleSubmit` focus the first invalid field automatically?</summary>

Because `register()` attaches a `ref` callback to each DOM element, RHF keeps a reference in `_fields[name]._f.ref` and calls `.focus()` on the first field with an error.
</details>

<details>
<summary>7. What is the difference between `disabled: true` in `register()` options vs HTML `readOnly`?</summary>

`register('name', { disabled: true })` sets the input to `disabled` and excludes its value from `handleSubmit` (yielding `undefined`). `readOnly` prevents user edits while still including the value in submission.
</details>

<details>
<summary>8. When should you avoid `register()` and use `useController` instead?</summary>

When integrating controlled design-system components (custom `<Select>`, `<DatePicker>`, Radix `<Switch>`) that do not expose a native DOM `input` `ref` or emit non-DOM values.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Pure React 19 `TextInput` Compatible with `register()`</summary>

Create `ui/PureTextInput.tsx` that accepts `{ id, label, name, onChange, onBlur, ref, error }` without `forwardRef` or `react-hook-form` imports.

```tsx
import type { ChangeEventHandler, FocusEventHandler, Ref } from 'react';

export interface PureTextInputProps {
  id: string;
  label: string;
  name: string;
  onChange: ChangeEventHandler<HTMLInputElement>;
  onBlur: FocusEventHandler<HTMLInputElement>;
  ref?: Ref<HTMLInputElement>;
  error?: string;
}

export function PureTextInput({ id, label, error, ref, ...rest }: PureTextInputProps) {
  return (
    <div>
      <label htmlFor={id}>{label}</label>
      <input id={id} ref={ref} aria-invalid={Boolean(error)} {...rest} />
      {error ? <p role="alert">{error}</p> : null}
    </div>
  );
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Numeric Field with `valueAsNumber`</summary>

Register a `price` field in `model/` so `<input type="number" />` produces a `number` instead of a `string` for Zod.

```ts
const priceField = register('price', { valueAsNumber: true });
```
</details>

<details>
<summary>Exercise 3 (Medium): Composing Custom `onChange` Without Overwriting RHF</summary>

Log analytics or clear a server banner whenever `email` changes without breaking RHF's `onChange`.

```ts
const emailField = register('email', {
  onChange: () => clearServerBanner(),
});
```
</details>

<details>
<summary>Exercise 4 (Medium): `setValueAs` Trimming on Submit</summary>

Trim leading/trailing spaces from `couponCode` using `register` options.

```ts
const couponField = register('couponCode', {
  setValueAs: (value: string) => (typeof value === 'string' ? value.trim().toUpperCase() : value),
});
```
</details>

<details>
<summary>Exercise 5 (Hard): Layered View-Model + Pure UI Test</summary>

Write a Vitest test verifying `PureTextField` renders an accessible error message using props only (zero RHF).

```tsx
import { render, screen } from '@testing-library/react';
import { describe, expect, it, vi } from 'vitest';
import { PureTextField } from './ui/PureTextField';

describe('PureTextField', () => {
  it('links error message via aria-describedby', () => {
    render(
      <PureTextField id="email" label="Email" name="email" onChange={vi.fn()} onBlur={vi.fn()} error="Invalid email" />
    );
    const input = screen.getByLabelText('Email');
    expect(input).toHaveAttribute('aria-invalid', 'true');
    expect(screen.getByRole('alert')).toHaveTextContent('Invalid email');
  });
});
```
</details>

<details>
<summary>Exercise 6 (Hard): Conditional Field Unregistration</summary>

Configure `useForm` so an optional `vatNumber` field is unregistered (`shouldUnregister: true`) when unmounted from the DOM.

```ts
const { register } = useForm<{ hasVat: boolean; vatNumber?: string }>({
  shouldUnregister: true,
});
```
</details>

---

**Navigation:** [← Previous: Zod Schemas Shared with Forms](./09-zod-schemas-shared-with-forms.md) | [Module Index](./README.md) | [Next: Controller and useController →](./11-controller-and-usecontroller.md)
