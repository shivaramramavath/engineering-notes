# React Hook Form (`react-hook-form`)

- **Category**: Forms
- **Package**: `react-hook-form` (with `@hookform/resolvers`)
- **Version tested**: `7.93.x` (verified late 2026)
- **Maintenance status**: Active
- **Architecture layer**: `model/` (schemas in `domain/`, pure field props passed to `ui/`)

---

## 1. Purpose & When to Use (and Not Use)

React Hook Form (RHF) manages complex client-side form state, validation, dirty/touched tracking, dynamic field arrays, and submission lifecycles using **uncontrolled inputs by default** and Proxy-based `formState` subscriptions. Keystrokes mutate DOM inputs via refs without re-rendering the entire form tree.

**Use `react-hook-form` when:**
- You have multi-field forms, cross-field validation (password confirmation, conditional fields), dynamic arrays (`useFieldArray`), or custom controlled design-system inputs (`useController`).
- You want shared Zod schemas in `domain/` driving both runtime validation and TypeScript form types via `zodResolver`.

**Do NOT use `react-hook-form` when:**
- A single-field search box or simple server-backed `<form action={formAction}>` with React 19 `useActionState` + `useFormStatus` is sufficient — avoid adding RHF overhead for 1–2 simple inputs.
- You are tempted to call `useForm()` inside a `ui/` component — keep `useForm` in `model/` and pass plain props (`fieldProps`, `error`, `isSubmitting`, `onSubmit`) to `ui/`.

---

## 2. Installation & Setup

```bash
npm install react-hook-form @hookform/resolvers zod
```

Configure `defaultValues` explicitly on every `useForm` call so inputs never flip between uncontrolled and controlled, and so `reset()` restores a clean baseline.

---

## 3. Minimal Layered Example

Validation schemas live in `domain/`, `useForm` + submission orchestration live in `model/`, and `ui/` stays 100% RHF-free:

```ts
// features/auth/domain/signupSchema.ts
// Pure TypeScript + Zod — ZERO React or RHF imports
import { z } from 'zod';

export const signupSchema = z
  .object({
    email: z.email({ error: 'Enter a valid email address' }),
    password: z.string().min(8, { error: 'Password must be at least 8 characters' }),
    confirmPassword: z.string(),
  })
  .refine((data) => data.password === data.confirmPassword, {
    error: 'Passwords do not match',
    path: ['confirmPassword'],
  });

export type SignupFormValues = z.infer<typeof signupSchema>;
```

```ts
// features/auth/model/useSignupViewModel.ts
import { zodResolver } from '@hookform/resolvers/zod';
import { useForm } from 'react-hook-form';
import { signupSchema, type SignupFormValues } from '../domain/signupSchema';

export interface SignupDeps {
  submitSignup: (values: SignupFormValues) => Promise<void>;
}

export function useSignupViewModel({ submitSignup }: SignupDeps) {
  const {
    register,
    handleSubmit,
    formState: { errors, isSubmitting },
  } = useForm<SignupFormValues>({
    resolver: zodResolver(signupSchema),
    defaultValues: { email: '', password: '', confirmPassword: '' },
  });

  return {
    emailField: register('email'),
    passwordField: register('password'),
    confirmPasswordField: register('confirmPassword'),
    errors: {
      email: errors.email?.message,
      password: errors.password?.message,
      confirmPassword: errors.confirmPassword?.message,
    },
    isSubmitting,
    onSubmit: handleSubmit(submitSignup),
  };
}
```

```tsx
// features/auth/ui/SignupFormView.tsx
// Presentational UI ONLY — zero react-hook-form or zod imports
import type { FormEventHandler, InputHTMLAttributes } from 'react';

export interface SignupFormViewProps {
  emailField: InputHTMLAttributes<HTMLInputElement>;
  passwordField: InputHTMLAttributes<HTMLInputElement>;
  confirmPasswordField: InputHTMLAttributes<HTMLInputElement>;
  errors: { email?: string; password?: string; confirmPassword?: string };
  isSubmitting: boolean;
  onSubmit: FormEventHandler<HTMLFormElement>;
}

export function SignupFormView({
  emailField,
  passwordField,
  confirmPasswordField,
  errors,
  isSubmitting,
  onSubmit,
}: SignupFormViewProps) {
  return (
    <form onSubmit={onSubmit} noValidate className="max-w-sm space-y-4">
      <div>
        <label htmlFor="signup-email" className="block text-sm font-medium">Email</label>
        <input id="signup-email" type="email" {...emailField} className="w-full rounded border p-2" />
        {errors.email && <p role="alert" className="text-xs text-red-600">{errors.email}</p>}
      </div>

      <div>
        <label htmlFor="signup-password" className="block text-sm font-medium">Password</label>
        <input id="signup-password" type="password" {...passwordField} className="w-full rounded border p-2" />
        {errors.password && <p role="alert" className="text-xs text-red-600">{errors.password}</p>}
      </div>

      <div>
        <label htmlFor="signup-confirm" className="block text-sm font-medium">Confirm Password</label>
        <input id="signup-confirm" type="password" {...confirmPasswordField} className="w-full rounded border p-2" />
        {errors.confirmPassword && (
          <p role="alert" className="text-xs text-red-600">{errors.confirmPassword}</p>
        )}
      </div>

      <button
        type="submit"
        disabled={isSubmitting}
        className="rounded bg-blue-600 px-4 py-2 text-sm font-medium text-white disabled:opacity-50"
      >
        {isSubmitting ? 'Creating account...' : 'Create Account'}
      </button>
    </form>
  );
}
```

---

## 4. Key API Reference

| Export / Hook / Component | Role | Layer | Notes |
| :--- | :--- | :--- | :--- |
| `useForm({ resolver, defaultValues })` | Initializes form state & validation | `model/` | Always provide complete `defaultValues` |
| `register(name, options)` | Returns `{ name, ref, onChange, onBlur }` | `model/` -> `ui/` | Spread onto native inputs in `ui/` (React 19 `ref` prop works directly) |
| `useController({ name, control })` | Binds controlled custom UI components | `model/` | Pass `{ value, onChange, onBlur, error }` to `ui/` `<Select>` / `<Switch>` |
| `useWatch({ control, name })` | Isolated reactive field subscription | `model/` | Prefer over `watch()` to avoid root re-renders |
| `useFieldArray({ control, name })` | Dynamic add/remove/reorder array fields | `model/` | Key items by `field.id`, never array index |
| `handleSubmit(onValid, onInvalid)` | Runs resolver then invokes `onValid` | `model/` | Sets `formState.isSubmitting` automatically for async handlers |
| `setError(name, { message })` | Maps server 422 field errors to inputs | `model/` | Call inside `catch` block of `submit` |

---

## 5. Gotchas & Common Mistakes

- **Calling `watch()` at the root of a form hook:** Re-renders the entire form on every keystroke. Use `useWatch({ control, name })` scoped to the exact dependent field.
- **Passing `register()` strings for number inputs without `valueAsNumber: true`:** HTML `<input type="number">` emits strings; Zod `z.number()` rejects them unless you pass `{ valueAsNumber: true }` or use `z.coerce.number()`.
- **Using array index as `key` with `useFieldArray`:** Breaks field state on delete/reorder. Always use `field.id` generated by `useFieldArray`.
- **Importing `useForm` or `zodResolver` inside `ui/`:** Couples presentational components to RHF and Zod, making `ui/` Storybook stories and RTL tests require form-context setup.

---

## 6. Layer Fit & Replaceability

React Hook Form belongs strictly in **`model/`** (`use*ViewModel` or field-adapter hooks). `domain/` owns the Zod validation schemas, `api/` owns the submission HTTP call, and `ui/` receives plain HTML input attributes (`emailField`) or controlled `{ value, onChange, error }` props. Because `ui/` never imports `react-hook-form`, you can migrate from RHF to `@tanstack/react-form` or React 19 `useActionState` inside `model/` with zero changes to `ui/` or `domain/`.

---

## 7. Official Links & Further Reading

- [Official Docs (react-hook-form.com)](https://react-hook-form.com/)
- Deep dive in this track: [Forms in React](../06-forms/README.md) & [Zod (`zod`)](./zod.md)
