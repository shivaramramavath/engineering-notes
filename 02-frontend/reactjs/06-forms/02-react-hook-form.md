# React Hook Form

- **Topic**: `06-forms`
- **React version**: React 19+
- **Tested with**: React 19.3, React Hook Form 7.93, `@hookform/resolvers` 7.0, Zod 4.6, Vite 8.4, Vitest 5.1
- **Bundle / compiler notes**: ~9 kB gzipped; uncontrolled DOM refs + `formState` ES6 `Proxy` subscriptions. Note: `watch()` triggers `react-hooks/incompatible-library` under React Compiler 1.0 — prefer `useWatch` in `model/` hooks.

---

## 1. Concept Overview

**React Hook Form (RHF)** eliminates the two main pain points of hand-rolled React forms: boilerplate state/validation plumbing and whole-form re-renders on every keystroke. Inputs register via DOM `ref`s (uncontrolled by default), while `formState` uses a `Proxy` so your component re-renders only when a property you actually read changes.

In our layered architecture:
- **`domain/`**: Pure Zod schemas and `z.input` / `z.output` types.
- **`api/`**: `ApiClient` interface and fake/real implementations.
- **`model/`**: `useForm<T>` + `zodResolver` + `useController` inside a `use*ViewModel` hook that returns plain props and callbacks.
- **`ui/`**: Pure presentational components receiving `{ ...emailProps }` (`ComponentProps<'input'>`), `error?: string`, and `onSubmit` — **never** importing `react-hook-form`.

```text
domain/ (Zod schema) ──▶ model/useLoginViewModel (useForm + zodResolver)
                                │
                                ├── register('email') ──▶ ui/TextField (pure props + ref)
                                ├── formState.errors  ──▶ ui/TextField (error?: string)
                                └── handleSubmit(api) ──▶ api/AuthApiClient
```

---

## 2. Key Mechanics & Architecture

### `useForm<TFieldValues, TContext, TTransformedValues>` Generics
- When your schema has no coercion/transforms (`z.infer<typeof Schema>`), `useForm<FormValues>()` takes one generic.
- When your schema uses `z.coerce` or `.transform()`, input and output types differ. Pass all three generics: `useForm<FormInput, unknown, FormOutput>({ resolver: zodResolver(Schema) })` so `defaultValues` accepts `FormInput` while `handleSubmit(onValid)` receives `FormOutput`.

### `defaultValues` vs. `values`
- Always define `defaultValues` for **every** field. Omitting them leaves fields `undefined`, breaking `isDirty`, `reset()`, and controlled `Controller` bindings.
- Pass `values` (reactive prop) when syncing server-fetched data into an edit form, or call `reset(serverData)` in `model/`.

### Technical Characteristics Table

| Characteristic | Behavior / Specification |
| :--- | :--- |
| **Execution Phase** | DOM `ref` registration on mount; validation in event handlers |
| **Batching Semantics** | `formState` Proxy notifies only subscribed properties (`errors`, `isSubmitting`, `isDirty`) |
| **StrictMode Behavior** | Double-invokes ref callbacks cleanly; `defaultValues` remain intact |
| **React Compiler Impact** | `watch()` triggers `react-hooks/incompatible-library`; `useWatch` and `register` are safe |

---

## 3. Real-World Code Examples

### Example 1: Basic `useForm<T>` with `defaultValues`

```tsx
import { useForm } from 'react-hook-form';

type LoginValues = { email: string; password: string };

export function useBasicLogin() {
  const {
    register,
    handleSubmit,
    formState: { errors, isSubmitting },
  } = useForm<LoginValues>({
    defaultValues: { email: '', password: '' },
  });

  return { register, handleSubmit, errors, isSubmitting };
}
```
Output:
```text
register('email') returns { name: 'email', ref, onChange, onBlur } typed to keyof LoginValues.
```

### Example 2: Realistic Layered View-Model Integration (`domain/` + `api/` + `model/` + `ui/`)

```ts
// domain/profileSchema.ts
import { z } from 'zod';

export const ProfileSchema = z.object({
  displayName: z.string().trim().min(2, 'At least 2 characters'),
  seats: z.coerce.number().int().min(1, 'At least 1 seat'),
});

export type ProfileInput = z.input<typeof ProfileSchema>;
export type ProfileOutput = z.output<typeof ProfileSchema>;
```

```tsx
// ui/ProfileFormView.tsx — Pure UI (React 19 ref prop, zero RHF/Zod imports)
import { useId, type ComponentProps, type FormEvent } from 'react';

type InputProps = ComponentProps<'input'>;

export interface ProfileFormViewProps {
  displayNameProps: InputProps;
  seatsProps: InputProps;
  displayNameError?: string;
  seatsError?: string;
  isSubmitting: boolean;
  isDirty: boolean;
  onSubmit: (e: FormEvent<HTMLFormElement>) => void;
}

function Field({ label, error, ref, ...rest }: InputProps & { label: string; error?: string }) {
  const id = useId();
  const errId = `${id}-err`;
  return (
    <div>
      <label htmlFor={id}>{label}</label>
      <input ref={ref} id={id} aria-invalid={Boolean(error)} aria-describedby={error ? errId : undefined} {...rest} />
      {error && <p id={errId} role="alert">{error}</p>}
    </div>
  );
}

export function ProfileFormView(p: ProfileFormViewProps) {
  return (
    <form onSubmit={p.onSubmit} noValidate>
      <Field label="Display Name" error={p.displayNameError} {...p.displayNameProps} />
      <Field label="Seats" type="number" error={p.seatsError} {...p.seatsProps} />
      <button type="submit" disabled={p.isSubmitting || !p.isDirty}>
        {p.isSubmitting ? 'Saving...' : 'Save'}
      </button>
    </form>
  );
}
```

```ts
// model/useProfileViewModel.ts
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { ProfileSchema, type ProfileInput, type ProfileOutput } from '../domain/profileSchema';
import type { ProfileFormViewProps } from '../ui/ProfileFormView';

export function useProfileViewModel(
  initial: ProfileInput,
  saveProfile: (data: ProfileOutput) => Promise<void>
): ProfileFormViewProps {
  const {
    register,
    handleSubmit,
    reset,
    formState: { errors, isSubmitting, isDirty },
  } = useForm<ProfileInput, unknown, ProfileOutput>({
    resolver: zodResolver(ProfileSchema),
    mode: 'onTouched',
    defaultValues: initial,
  });

  return {
    displayNameProps: register('displayName'),
    seatsProps: register('seats'),
    displayNameError: errors.displayName?.message,
    seatsError: errors.seats?.message,
    isSubmitting,
    isDirty,
    onSubmit: handleSubmit(async (data) => {
      await saveProfile(data);
      reset({ displayName: data.displayName, seats: String(data.seats) });
    }),
  };
}
```
Output:
```text
Submitting valid data passes coerced { displayName: string, seats: number } to saveProfile and resets isDirty to false.
```

### Example 3: Edge Case — Controlled Design-System Input via `useController` in `model/`

```ts
// model/useCountryField.ts — Bridges custom Select without leaking RHF into ui/
import { useController, type Control, type FieldPath, type FieldValues } from 'react-hook-form';

export function useSelectAdapter<T extends FieldValues>(control: Control<T>, name: FieldPath<T>) {
  const { field, fieldState } = useController({ control, name });
  return {
    value: (field.value as string) ?? '',
    onChange: field.onChange,
    onBlur: field.onBlur,
    error: fieldState.error?.message,
  };
}
```
Output:
```text
Custom ui/Select receives plain { value, onChange, onBlur, error } props with zero react-hook-form import.
```

### Example 4: Failure Mode & Fix — Spreading `register()` and Overwriting `onChange`

```tsx
// ❌ BAD: Your custom onChange overwrites register's onChange, breaking RHF tracking
<input {...register('email')} onChange={(e) => log(e.target.value)} />

// ✅ FIX: Pass onChange inside register options so RHF runs both
<input
  {...register('email', {
    onChange: (e) => log(e.target.value),
  })}
/>
```
Output:
```text
Passing onChange in register options preserves RHF value tracking, dirty state, and validation.
```

### Example 5: Modern React 19 — `ref` Prop Without `forwardRef` + `useWatch`

```tsx
// In React 19, ref is a regular prop — custom ui/ inputs no longer need forwardRef.
// Meanwhile, model/ uses useWatch instead of watch() to stay React Compiler 1.0 clean:
import { useWatch, type Control } from 'react-hook-form';

export function useWatchedField<T extends Record<string, unknown>>(
  control: Control<T>,
  name: keyof T & string
) {
  return useWatch({ control, name: name as never });
}
```
Output:
```text
ESLint (eslint-plugin-react-hooks 7.1) reports 0 warnings; React Compiler memoizes surrounding components.
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Omitting `defaultValues`** | Fields start `undefined`, breaking `isDirty`, `reset()`, and `Controller`. | Provide complete `defaultValues` for every field. |
| **Importing `useForm` / `useFormContext` in `ui/`** | Couples presentational JSX to RHF, requiring providers in unit tests. | Call `useForm` in `model/` view-models and pass plain props to `ui/`. |
| **Using `watch()` in React Compiler codebases** | Triggers `react-hooks/incompatible-library` and disables memoization. | Use `useWatch({ control, name })` in a dedicated hook or leaf component. |
| **Wrapping plain inputs in `Controller`** | Forces controlled re-renders where uncontrolled `register` would be 0-render. | Use `register` for native inputs; reserve `useController` for custom widgets. |
| **Destructuring unused `formState` keys** | Subscribes to extra Proxy traps (e.g. `touchedFields`), causing extra renders. | Destructure only the `formState` flags your UI renders. |
| **Not awaiting async work in `handleSubmit`** | `isSubmitting` flips back to `false` before the API request finishes. | Always `return await apiCall(data)` inside `onValid`. |

---

## 5. React Internals: Beneath the Abstraction

RHF stores form values in a mutable JavaScript object outside React's Fiber tree. `register(name)` returns a ref callback that attaches native `input` and `blur` listeners directly to the DOM element. When you type, RHF updates its internal store without calling `setState`. Only when a validation error changes, `isSubmitting` flips, or a `useWatch` subscriber's watched path mutates does RHF invoke a targeted `useState` / `useSyncExternalStore` update on the subscribed Fiber node.

---

## 6. Performance, Bundling & React Compiler

- **Zero keystroke renders**: `register` updates DOM nodes directly; only `useWatch` leaves or `formState` subscribers re-render.
- **Bundle**: `react-hook-form` is ~9 kB gzipped with zero runtime dependencies.
- **React Compiler 1.0**: `register` props and `errors.*.message` strings memoize cleanly; avoid `form.watch()` inside rendered hooks/components because ESLint flags it as `incompatible-library`.

---

## 7. Accessibility (a11y) & Usability

- RHF enables `shouldFocusError: true` by default, automatically calling `.focus()` on the first invalid registered input on failed submit.
- Always pass `noValidate` on `<form>` and wire `aria-invalid` + `aria-describedby` + `role="alert"` in `ui/` field primitives.
- Keep submit buttons enabled or clearly labeled with `aria-busy={isSubmitting}` during submission.

---

## 8. Testing & Verification Patterns

```tsx
import { render, screen, waitFor } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { describe, it, expect, vi } from 'vitest';
import { useProfileViewModel } from './model/useProfileViewModel';
import { ProfileFormView } from './ui/ProfileFormView';

describe('useProfileViewModel + ProfileFormView', () => {
  it('validates and coerces seats on submit', async () => {
    const save = vi.fn(async () => {});
    function Harness() {
      const vm = useProfileViewModel({ displayName: '', seats: '1' }, save);
      return <ProfileFormView {...vm} />;
    }

    const user = userEvent.setup();
    render(<Harness />);
    await user.type(screen.getByLabelText('Display Name'), 'Ada');
    await user.clear(screen.getByLabelText('Seats'));
    await user.type(screen.getByLabelText('Seats'), '3');
    await user.click(screen.getByRole('button', { name: 'Save' }));

    await waitFor(() => expect(save).toHaveBeenCalledWith({ displayName: 'Ada', seats: 3 }));
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17 / RHF v7** | Custom inputs needed `React.forwardRef` to receive `register`'s `ref`. | Wrap `ui/` inputs in `forwardRef`. |
| **React 18 / RHF v7.40+** | Added `values` prop for reactive server sync; `useId` for label IDs. | Use `values` or `reset(data)` for async defaults. |
| **React 19 / RHF v7.93** | `ref` is a standard prop; 3-generic `useForm<In, Ctx, Out>` pairs with Zod v4. | Drop `forwardRef`; prefer `useWatch` over `watch()` for React Compiler 1.0. |

---

## 10. Security & Hardening

- **Never rely on client `disabled` buttons** to prevent double-submits; `handleSubmit` guards in-flight async calls, and the server should enforce idempotency.
- **Validate `reset(serverData)` inputs** at the `api/` boundary so unexpected fields aren't silently stored in form state.

---

## 11. Real-World Case Study

A B2B billing portal refactored 12 fat form components (which mixed `useForm`, `fetch`, and Tailwind JSX in single 400-line files) into `domain/` Zod schemas, `api/` interfaces, `model/use*ViewModel` hooks, and pure `ui/` views. UI unit tests dropped from requiring `QueryClientProvider` + `FormProvider` wrappers to simple prop assertions, cutting test setup time by 65%.

---

## 12. Interview Q&A

<details>
<summary>1. When should you pass three type generics to `useForm<TIn, TContext, TOut>`?</summary>

Whenever your Zod schema transforms or coerces types (e.g., `z.coerce.number()`), `z.input<typeof Schema>` differs from `z.output<typeof Schema>`. Passing all three ensures `defaultValues` accepts raw input types while `handleSubmit` receives parsed output types.
</details>

<details>
<summary>2. What is the difference between `defaultValues` and `values` in `useForm`?</summary>

`defaultValues` is read once on mount (and used as the baseline for `reset()` and `isDirty`). `values` is reactive: whenever `values` changes (such as when TanStack Query finishes loading a record), RHF updates the form fields automatically.
</details>

<details>
<summary>3. How do you pass `register()` props into a `ui/` component without importing `react-hook-form` in `ui/`?</summary>

`register('email')` returns standard DOM attributes (`name`, `ref`, `onChange`, `onBlur`) typed as `ComponentProps<'input'>`. Your `model/` view-model calls `register` and passes those plain props to `ui/`.
</details>

<details>
<summary>4. Why does `watch()` trigger a React Compiler warning, and what replaces it?</summary>

`watch()` mutates internal subscription tracking in a way React Compiler cannot safely memoize (`react-hooks/incompatible-library`). Replace it with `useWatch({ control, name })`.
</details>

<details>
<summary>5. When is `useController` / `Controller` preferred over `register`?</summary>

Use `useController` for custom design-system components (rich selects, date pickers, sliders) that expose `{ value, onChange }` rather than a native `<input>` DOM `ref`.
</details>

<details>
<summary>6. Why must `onValid` inside `handleSubmit(onValid)` await async operations?</summary>

RHF sets `formState.isSubmitting = true` before calling `onValid` and resets it to `false` when the returned Promise settles. If you forget `await` or `return`, `isSubmitting` resets immediately.
</details>

<details>
<summary>7. How does React 19 simplify custom `ui/` input wrappers used with `register()`?</summary>

React 19 passes `ref` as a regular prop to function components, eliminating the need for `React.forwardRef` boilerplate.
</details>

<details>
<summary>8. What happens if you destructure `formState.isValid` when `mode` is `"onSubmit"`?</summary>

RHF subscribes to `isValid` and runs full-form validation on every change to compute it, even in `onSubmit` mode—only read `isValid` if your UI actually uses it (and pair it with `mode: "onTouched"` or `"onChange"`).
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Typed `useForm` with `defaultValues`</summary>

Create a `model/useNewsletterModel.ts` hook for `{ email: string; frequency: 'weekly' | 'monthly' }` with `mode: 'onTouched'`.

```ts
import { useForm } from 'react-hook-form';

type NewsletterValues = { email: string; frequency: 'weekly' | 'monthly' };

export function useNewsletterModel(onSubscribe: (v: NewsletterValues) => Promise<void>) {
  const { register, handleSubmit, formState: { errors, isSubmitting } } = useForm<NewsletterValues>({
    mode: 'onTouched',
    defaultValues: { email: '', frequency: 'weekly' },
  });

  return {
    emailProps: register('email', { required: 'Email is required' }),
    frequencyProps: register('frequency'),
    emailError: errors.email?.message,
    isSubmitting,
    onSubmit: handleSubmit(onSubscribe),
  };
}
```
</details>

<details>
<summary>Exercise 2 (Easy): React 19 `Field` Without `forwardRef`</summary>

Build a `ui/FormField.tsx` accepting `label`, `error`, and `ComponentProps<'input'>` (including `ref`).

```tsx
import { useId, type ComponentProps } from 'react';

export function FormField({
  label,
  error,
  ref,
  ...props
}: ComponentProps<'input'> & { label: string; error?: string }) {
  const id = useId();
  const errId = `${id}-err`;
  return (
    <div>
      <label htmlFor={id}>{label}</label>
      <input ref={ref} id={id} aria-invalid={Boolean(error)} aria-describedby={error ? errId : undefined} {...props} />
      {error && <p id={errId} role="alert">{error}</p>}
    </div>
  );
}
```
</details>

<details>
<summary>Exercise 3 (Medium): `zodResolver` with `z.coerce.number()` Generics</summary>

Connect a coerced Zod schema to `useForm<Input, unknown, Output>` so TypeScript is 100% strict.

```ts
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { z } from 'zod';

const BudgetSchema = z.object({
  title: z.string().min(1, 'Title required'),
  amount: z.coerce.number().positive('Must be > 0'),
});

type BudgetIn = z.input<typeof BudgetSchema>;
type BudgetOut = z.output<typeof BudgetSchema>;

export function useBudgetModel(onSave: (v: BudgetOut) => Promise<void>) {
  const { register, handleSubmit, formState: { errors } } = useForm<BudgetIn, unknown, BudgetOut>({
    resolver: zodResolver(BudgetSchema),
    defaultValues: { title: '', amount: '100' },
  });
  return { register, errors, onSubmit: handleSubmit(onSave) };
}
```
</details>

<details>
<summary>Exercise 4 (Medium): `useController` Adapter for Custom Toggle</summary>

Wrap a boolean field using `useController` in `model/` and pass `{ checked, onToggle }` to a pure `ui/Switch`.

```tsx
import { useController, type Control, type FieldPath, type FieldValues } from 'react-hook-form';

export function useToggleField<T extends FieldValues>(control: Control<T>, name: FieldPath<T>) {
  const { field } = useController({ control, name });
  return {
    checked: Boolean(field.value),
    onToggle: () => field.onChange(!field.value),
    onBlur: field.onBlur,
  };
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Resetting `isDirty` After Edit Save</summary>

Build an edit view-model that loads `initialUser`, submits updates, and calls `reset(saved)` so `isDirty` returns to `false`.

```ts
import { useForm } from 'react-hook-form';

type UserForm = { name: string; role: string };

export function useEditUserModel(
  initial: UserForm,
  updateUser: (v: UserForm) => Promise<UserForm>
) {
  const { register, handleSubmit, reset, formState: { isDirty, isSubmitting } } = useForm<UserForm>({
    values: initial,
  });

  const onSubmit = handleSubmit(async (values) => {
    const saved = await updateUser(values);
    reset(saved);
  });

  return { nameProps: register('name'), roleProps: register('role'), isDirty, isSubmitting, onSubmit };
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Props-Only UI Test for `ProfileFormView`</summary>

Write a Vitest test for `ProfileFormView` without importing `react-hook-form` or `zod`.

```tsx
import { render, screen } from '@testing-library/react';
import { describe, it, expect, vi } from 'vitest';
import { ProfileFormView } from './ui/ProfileFormView';

describe('ProfileFormView', () => {
  it('disables submit when form is clean and renders field errors', () => {
    render(
      <ProfileFormView
        displayNameProps={{ name: 'displayName' }}
        seatsProps={{ name: 'seats' }}
        displayNameError="At least 2 characters"
        isSubmitting={false}
        isDirty={false}
        onSubmit={vi.fn()}
      />
    );
    expect(screen.getByRole('button', { name: 'Save' })).toBeDisabled();
    expect(screen.getByRole('alert')).toHaveTextContent('At least 2 characters');
  });
});
```
</details>

---

**Navigation:** [← Previous: Form Validation](./01-form-validation.md) | [Module Index](./README.md) | [Next: Dynamic Forms →](./03-dynamic-forms.md)
