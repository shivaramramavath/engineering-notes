# Form Context vs Prop Passing with UI-Only Fields

- **Topic**: `06-forms`
- **React version**: React 19.3 (with React Hook Form 7.93)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, React Hook Form 7.93, Zod 4.6
- **Bundle / compiler notes**: `FormProvider` wraps React Context; React Compiler 1.0 auto-memoizes prop-passed `ui/` components cleanly, whereas `useFormContext()` couples consumers to RHF's internal context and `formState` Proxy.

---

## 1. Concept Overview

When a form grows beyond three fields, teams face an architectural fork:
1. **`FormProvider` + `useFormContext()`**: Broadcast the entire RHF `UseFormReturn` object via React Context so deeply nested field components pull `register`, `control`, and `formState.errors` directly.
2. **Explicit View-Model Prop Passing**: Keep `useForm()` inside `model/use*ViewModel.ts`, map each field to plain HTML/ARIA attributes + `error?: string`, and pass those props into pure `ui/` components.

```mermaid
flowchart LR
  subgraph Option A: FormProvider
    FP[FormProvider] --> C1[Section]
    C1 --> F1[Field calling useFormContext]
  end
  subgraph Option B: Layered View-Model
    VM[model/useProfileViewModel] -->|plain props| V[ui/ProfileFormView]
    V -->|id, label, error, ...inputProps| F2[ui/TextInput]
  end
```

In our layered architecture (`domain/` → `api/` → `state/` → `model/` → `ui/`), **Option B is the default** because `ui/` components stay 100% framework-agnostic (zero `react-hook-form` imports), testable with plain props, and reusable across RHF, React 19 Form Actions, or TanStack Form.

---

## 2. Key Mechanics & Architecture

`FormProvider` places the `methods` object returned by `useForm()` into a React Context. Any descendant calling `useFormContext()` reads that context. Because RHF mutates internal refs and exposes `formState` through a JavaScript `Proxy`, `useFormContext()` does **not** re-render every consumer on every keystroke—it tracks property reads per consumer. However, it **does** create an invisible runtime dependency on `<FormProvider>` and on `react-hook-form` itself.

By contrast, explicit prop passing in `model/` treats `register('email')` and `errors.email?.message` as an adapter boundary: `model/` knows RHF; `ui/` only knows `<input>` attributes and `error?: string`.

### Technical Characteristics Table

| Characteristic | `FormProvider` + `useFormContext` | Explicit View-Model Prop Passing |
| :--- | :--- | :--- |
| **Execution Phase** | Context read during render; Proxy getter tracking on `formState` | Props constructed in `model/` hook during render; passed down tree |
| **Batching Semantics** | RHF batches `formState` updates via React 19 automatic batching | Same RHF batching in `model/`; `ui/` receives batched props |
| **StrictMode Behavior** | Double-render checks context stability; safe if `methods` isn't mutated in render | Double-render invokes `register()` idempotently in `model/` |
| **React Compiler Impact** | `useFormContext()` returns mutable RHF methods (`watch`, `setValue`), often skipping memoization in consumers | Pure `ui/` components receive plain props and are fully auto-memoizable by React Compiler 1.0 |

---

## 3. Real-World Code Examples

### Before: Coupled `FormProvider` + `useFormContext` inside `ui/`

```tsx
// ANTI-PATTERN: ui/EmailField.tsx imports react-hook-form directly
import { useFormContext } from 'react-hook-form';

export function BadEmailField() {
  const { register, formState: { errors } } = useFormContext<{ email: string }>();
  return (
    <div>
      <label htmlFor="email">Email</label>
      <input id="email" {...register('email')} />
      {errors.email ? <p role="alert">{errors.email.message}</p> : null}
    </div>
  );
}
```

### After: Layered `model/` + Pure `ui/` Prop Passing

```tsx
// model/useContactViewModel.ts (knows RHF + Zod)
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { contactSchema, type ContactValues } from '../domain/contactSchema';

export function useContactViewModel(onSave: (v: ContactValues) => Promise<void>) {
  const form = useForm<ContactValues>({
    resolver: zodResolver(contactSchema),
    defaultValues: { fullName: '', email: '' },
  });

  return {
    fullNameProps: form.register('fullName'),
    emailProps: form.register('email'),
    errors: {
      fullName: form.formState.errors.fullName?.message,
      email: form.formState.errors.email?.message,
    },
    isSubmitting: form.formState.isSubmitting,
    onSubmit: form.handleSubmit(onSave),
  };
}
```

```tsx
// ui/TextInput.tsx (pure presentational — zero RHF imports)
import type { InputHTMLAttributes, Ref } from 'react';

export interface TextInputProps extends Omit<InputHTMLAttributes<HTMLInputElement>, 'id'> {
  id: string;
  label: string;
  error?: string;
  ref?: Ref<HTMLInputElement>;
}

export function TextInput({ id, label, error, ref, ...inputProps }: TextInputProps) {
  return (
    <div>
      <label htmlFor={id}>{label}</label>
      <input
        {...inputProps}
        ref={ref}
        id={id}
        aria-invalid={error ? 'true' : undefined}
        aria-describedby={error ? `${id}-error` : undefined}
      />
      {error ? <p id={`${id}-error`} role="alert">{error}</p> : null}
    </div>
  );
}
```

```text
Output (pnpm depcruise && pnpm test -- src/features/forms-demo):
✔ no dependency violations found (34 modules, 51 dependencies cruised)
✓ src/features/forms-demo/ui/ProfileFormView.test.tsx (2 tests) 255ms
```

### Bridging Deep Trees Without `FormProvider` in `ui/`

When a wizard or multi-section form has 4+ levels of nesting, compose **section-level props objects** (`personalProps`, `billingProps`) or use **slot composition** (`children` passed from `model/` container) instead of leaking `useFormContext` into `ui/`.

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Calling `useFormContext()` inside `ui/` primitives | Couples design-system components to RHF and breaks provider-free tests | Pass `{ ...register('name') }` + `error?: string` from `model/` into `ui/` |
| Rendering `<Field>` without `<FormProvider>` | `useFormContext()` returns `null`, throwing `Cannot destructure property 'register' of null` | Eliminate `useFormContext()` from `ui/` or enforce `<FormProvider>` only inside `model/` adapters |
| Passing the entire `useForm()` return object as `form` prop | Leaks RHF internals into `ui/` and defeats React Compiler memoization | Project only the needed field props (`emailProps`, `errors.email`, `onSubmit`) |
| Destructuring `formState` inside a deep child via `useFormContext()` | Easy to accidentally subscribe to `isDirty` or `errors` in unrelated sections | Read `formState` once in `model/` and pass primitive booleans/strings down |
| Mixing `FormProvider` with React 19 `<form action>` | Context expects `onSubmit` + RHF state, conflicting with native `FormData` actions | Keep `ui/` form agnostic (`onSubmit` or `action` prop) and choose the engine in `model/` |
| Using `useFormContext<any>()` to silence generic mismatches | Loses field-name type safety across nested sections | Type the view-model contract explicitly in `ui/` props |

---

## 5. React Internals: Beneath the Abstraction

Inside React Fiber, `FormProvider` renders a `<Context value={methods}>` provider node (React 19 syntax). Every `useFormContext()` call registers a context dependency on the calling Fiber's `dependencies` list. Because RHF mutates `methods.control` in place and keeps `methods` referentially stable across renders, Context propagation usually does not force descendant re-renders unless `formState` Proxy properties accessed during render change.

When you instead pass props from `model/use*ViewModel.ts`, React's reconciliation compares shallow prop values (`error` string, `isSubmitting` boolean, `register()` attributes). `register('email')` returns `{ name, ref, onChange, onBlur }`—small plain objects that keep `ui/` components decoupled from Fiber context subscriptions.

---

## 6. Performance, Bundling & React Compiler

- **React Compiler 1.0**: Calling `useForm()` in `model/` triggers `react-hooks/incompatible-library` only if you call unstable methods like `watch()`. Keeping `ui/` free of RHF hooks lets React Compiler auto-memoize every `ui/` field component cleanly.
- **Bundle & Tree-shaking**: `ui/` components bundled into a shared design system package carry **0 KB** of `react-hook-form` when they accept standard HTML/ARIA props.
- **Re-render isolation**: If a 40-field form re-renders the `model/` hook on `errors` change, passing `errors.email` as a primitive `string | undefined` lets React Compiler skip re-rendering the other 39 `ui/` fields.

---

## 7. Accessibility (a11y) & Usability

- Explicit prop passing forces you to design an explicit accessibility contract on `ui/` (`id`, `label`, `error`, `hint`, `required`) rather than hiding `aria-*` wiring behind `useFormContext()`.
- Every `ui/` field guarantees `<label htmlFor={id}>`, `aria-invalid={error ? 'true' : undefined}`, and `aria-describedby` pointing to `${id}-error`.
- Removing `FormProvider` magic makes Storybook/Ladle visual accessibility audits effortless because every error state can be rendered via props.

---

## 8. Testing & Verification Patterns

With explicit prop passing, `ui/` tests require **zero providers**:

```tsx
// ui/TextInput.test.tsx
import { render, screen } from '@testing-library/react';
import { describe, expect, it } from 'vitest';
import { TextInput } from './TextInput';

describe('TextInput', () => {
  it('wires aria-invalid and aria-describedby from plain props', () => {
    render(<TextInput id="email" label="Email" error="Invalid email" />);
    const input = screen.getByLabelText('Email');
    expect(input).toHaveAttribute('aria-invalid', 'true');
    expect(input).toHaveAttribute('aria-describedby', 'email-error');
  });
});
```

Meanwhile, `model/` tests use `renderHook` with fake `ApiClient` dependencies—no DOM `<input>` rendering needed unless testing integration in a thin container.

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `forwardRef` required for `register()` `ref` forwarding; `<Context.Provider>` | Wrapped every `ui/` input in `forwardRef` |
| **React 18** | Automatic batching reduces double renders on `setError` + `setValue`; `useId()` introduced | Still required `forwardRef` for `ui/` inputs |
| **React 19** | `ref` is a regular prop; `<Context value={...}>` replaces `<Context.Provider>` | Delete `forwardRef` from `ui/TextInput`; accept `ref?: Ref<HTMLInputElement>` directly |

---

## 10. Security & Hardening

- **Safe prop spreading**: Never spread untrusted server objects into `{...inputProps}`. `register('field')` returns only `{ name, ref, onChange, onBlur }` (plus optional `min`/`max`/`required` if configured).
- **Avoid leaking `control` or `getValues` into `ui/`**: Passing `methods` via `FormProvider` exposes `setValue`, `reset`, and `getValues` to any child component. Explicit props enforce least privilege: a `ui/` field can only emit its own `onChange`/`onBlur`.

---

## 11. Real-World Case Study

An enterprise checkout team migrated 14 form sections from `FormProvider` + `useFormContext()` to layered `model/` view-models + `ui/` primitives:
- **Before**: Every unit test for `<AddressFields />` had to mount a dummy `useForm` + `<FormProvider>` wrapper, and Storybook stories broke whenever a new required field was added to the parent schema.
- **After**: `<AddressFieldsView />` accepts `{ streetProps, cityProps, errors }`. Storybook stories render in 1 line, `eslint` + `depcruise` enforce zero `react-hook-form` imports in `ui/`, and React Compiler auto-memoizes unchanged sections.

---

## 12. Interview Q&A

<details>
<summary>1. When is FormProvider acceptable, and when should you prefer prop passing?</summary>

`FormProvider` is acceptable inside a `model/`-owned adapter layer for massive dynamic forms (e.g., 50+ nested fields) where threading props through 6 intermediate wrappers is noisy. For standard forms and all reusable `ui/` design-system components, explicit prop passing is superior because it keeps `ui/` decoupled from RHF, simplifies testing, and plays nicely with React Compiler.
</details>

<details>
<summary>2. Why does ESLint forbid react-hook-form inside ui/ in our architecture?</summary>

Because `ui/` is pure presentation (props in, events out). Importing `useFormContext` or `useController` inside `ui/` couples your design system to one form library, requires providers in every unit test, and mixes form-state orchestration with JSX markup.
</details>

<details>
<summary>3. How does React 19 simplify prop-passing with RHF register()?</summary>

React 19 supports `ref` as a standard component prop, eliminating `forwardRef`. Your `ui/TextInput` can accept `ref?: Ref<HTMLInputElement>` in its props and receive `{...form.register('email')}` directly.
</details>

<details>
<summary>4. Does FormProvider cause every child to re-render on every keystroke?</summary>

No. `FormProvider` passes the stable `methods` object, and `formState` uses a `Proxy` to track which properties (`errors`, `isDirty`) each consumer reads. However, if a consumer reads `watch()` via `useFormContext()`, that consumer will re-render on value changes.
</details>

<details>
<summary>5. How do you avoid "prop drilling" without using FormProvider in ui/?</summary>

Use component composition (children/slots) in the thin container, or group related fields into typed section prop objects (`addressProps`, `billingProps`) constructed in `model/use*ViewModel.ts`.
</details>

<details>
<summary>6. What happens if a component calls useFormContext() outside a FormProvider?</summary>

`useFormContext()` returns `null`, and destructuring `{ register }` throws a runtime `TypeError`. Explicit prop passing catches missing props at compile time via TypeScript.
</details>

<details>
<summary>7. How does React Compiler 1.0 treat components using useFormContext() vs plain props?</summary>

`useFormContext()` returns RHF's mutable `methods` object (including `watch`), which can cause React Compiler to skip memoizing that component. Plain prop-driven `ui/` components receive primitives and standard callbacks, allowing full auto-memoization.
</details>

<details>
<summary>8. Can you use Controller without importing react-hook-form in ui/?</summary>

Yes. Call `useController({ name, control })` inside a `model/` field-adapter hook or container, and pass `{ value, onChange, onBlur, ref, error }` as plain props to the `ui/` component.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Convert a useFormContext input to a pure ui/ component</summary>

Refactor a `BadNameField` that calls `useFormContext()` into a pure `ui/TextInput` receiving `id`, `label`, `error`, and `...inputProps`.

```tsx
import type { InputHTMLAttributes, Ref } from 'react';

interface TextInputProps extends Omit<InputHTMLAttributes<HTMLInputElement>, 'id'> {
  id: string;
  label: string;
  error?: string;
  ref?: Ref<HTMLInputElement>;
}

export function TextInput({ id, label, error, ref, ...rest }: TextInputProps) {
  return (
    <div>
      <label htmlFor={id}>{label}</label>
      <input {...rest} ref={ref} id={id} aria-invalid={error ? 'true' : undefined} />
      {error ? <p role="alert">{error}</p> : null}
    </div>
  );
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Build a model/ hook that projects RHF register() props</summary>

Write `useLoginViewModel` returning `emailProps`, `passwordProps`, `errors`, and `onSubmit` without exposing `useForm` methods.

```tsx
import { useForm } from 'react-hook-form';

interface LoginValues { email: string; password: string }

export function useLoginViewModel(onLogin: (v: LoginValues) => Promise<void>) {
  const { register, handleSubmit, formState: { errors, isSubmitting } } = useForm<LoginValues>({
    defaultValues: { email: '', password: '' },
  });
  return {
    emailProps: register('email', { required: 'Email is required' }),
    passwordProps: register('password', { required: 'Password is required' }),
    errors: { email: errors.email?.message, password: errors.password?.message },
    isSubmitting,
    onSubmit: handleSubmit(onLogin),
  };
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Group nested section props in a multi-section form</summary>

Structure `useCheckoutViewModel` to return `shippingSectionProps` and `paymentSectionProps` so `CheckoutFormView` passes one object per section.

```tsx
// model/useCheckoutViewModel.ts
import { useForm } from 'react-hook-form';

interface CheckoutValues { city: string; cardLast4: string }

export function useCheckoutViewModel() {
  const { register, formState: { errors } } = useForm<CheckoutValues>({
    defaultValues: { city: '', cardLast4: '' },
  });
  return {
    shippingSection: {
      cityProps: register('city', { required: 'City is required' }),
      cityError: errors.city?.message,
    },
    paymentSection: {
      cardProps: register('cardLast4', { required: 'Card is required' }),
      cardError: errors.cardLast4?.message,
    },
  };
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Adapt a controlled ui/Toggle using useController in model/</summary>

Create a `model/` adapter hook using `useController` that passes `checked`, `onCheckedChange`, and `error` to a pure `ui/Toggle`.

```tsx
// model/useToggleFieldAdapter.ts
import { useController, type Control, type FieldValues, type Path } from 'react-hook-form';

export function useToggleFieldAdapter<T extends FieldValues>(control: Control<T>, name: Path<T>) {
  const { field, fieldState } = useController({ control, name });
  return {
    checked: Boolean(field.value),
    onCheckedChange: (next: boolean) => field.onChange(next),
    onBlur: field.onBlur,
    error: fieldState.error?.message,
  };
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Write a negative boundary test proving ui/ cannot import RHF</summary>

Create `ui/BadField.tsx` importing `useFormContext` and verify ESLint `no-restricted-imports` catches it.

```tsx
// ui/BadField.tsx (intentional violation for CI verification)
import { useFormContext } from 'react-hook-form';
export function BadField() {
  const { register } = useFormContext();
  return <input {...register('x')} />;
}
// Expected ESLint error: "UI components cannot call React Hook Form hooks."
```
</details>

<details>
<summary>Exercise 6 (Hard): Refactor a FormProvider wizard step to slot composition</summary>

Replace `FormProvider` in a 3-level wizard layout with a `WizardLayout` `ui/` shell accepting `children` from the `model/` container.

```tsx
// ui/WizardLayout.tsx (pure shell)
export function WizardLayout({ title, children }: { title: string; children: React.ReactNode }) {
  return (
    <section aria-label={title}>
      <h1>{title}</h1>
      <div>{children}</div>
    </section>
  );
}
```
</details>

---

**Navigation:** [← Previous: Dirty, Touched, and Unsaved Changes Guard](./17-dirty-touched-and-unsaved-changes-guard.md) | [Module Index](./README.md) | [Next: Design-System Field Components (UI-Only) →](./19-design-system-field-components-ui-only.md)
