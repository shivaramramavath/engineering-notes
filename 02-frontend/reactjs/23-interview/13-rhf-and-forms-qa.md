# React Hook Form & Forms Architecture — Senior Interview Questions & Deep Dives

- **Topic**: `23-interview`
- **React version**: React 19.3
- **Tested with**: React 19.3, `react-hook-form` v7.93, Zod v4.6, TanStack Query v5.108, TypeScript 7.0
- **Bundle / compiler notes**: RHF lives strictly in `model/`; Zod schemas live in `domain/`; `ui/` inputs receive plain `{ value, onChange, onBlur, ref, error }` or spreadable field props with zero `react-hook-form` imports.

> Deep-dive interview guide on React Hook Form v7.93: `register` vs `Controller`, `formState` Proxy subscriptions, `useFieldArray` stable keys, Zod v4 `domain/` validation, RHF + TanStack Query v5 view-models, and React 19 `useActionState` vs RHF.

---

## Question 1: How does React Hook Form achieve near-zero re-renders compared to naive `useState` controlled forms, and when do you use `register` vs `Controller`?

### Uncontrolled Refs (`register`) vs Controlled (`Controller`)
- **`register('email')`**: Attaches a `ref` directly to the native `<input>` / `<select>` / `<textarea>`. Keystrokes mutate the DOM input directly without calling `setState`, so **zero React re-renders** occur while typing.
- **`Controller` / `useController`**: Used when wrapping third-party or custom design-system components (e.g., Radix `<Select>`, date pickers) that do not expose a native DOM `ref` and instead require `{ value, onChange, onBlur }`. `useController` isolates re-renders to that single controlled field rather than the whole form.

```text
Native <input>  ──▶ register()      ──▶ DOM ref (0 React re-renders per keystroke)
Custom <Select> ──▶ useController() ──▶ Isolated field subscription (only that field re-renders)
```

---

## Question 2: How does RHF's `formState` Proxy work, and what common destructuring mistake breaks it?

### Lazy Proxy Subscription
`formState` is wrapped in a JavaScript `Proxy`. RHF tracks **which properties you actually read** during render (e.g., `errors`, `isDirty`, `isSubmitting`) and only subscribes the component to updates for those exact slices.

### The Destructuring & Whole-Object Trap
```ts
// ❌ Subscribes to EVERYTHING or breaks Proxy tracking if passed around before read
const { formState } = useForm();
console.log(formState); // Reads/inspects whole proxy

// ✅ Destructure specific properties at the top of your model/ hook
const {
  formState: { errors, isSubmitting, isDirty },
} = useForm();
```

If you never read `isDirty`, RHF skips computing dirty diffs on every keystroke!

---

## Question 3: What are the rules and pitfalls of `useFieldArray`?

### Never Use Array `index` as the React `key`
When using `useFieldArray({ control, name: 'lineItems' })`:
1. **Always use `key={field.id}`** (auto-generated UUID by RHF), **never `key={index}`**. Using `index` causes deleted or reordered rows to retain stale DOM input values and validation errors.
2. **Pass `register(\`lineItems.\${index}.qty\`)`** for field registration, while `key` uses `field.id`.
3. **Avoid mutating `fields` directly**: Use `append`, `prepend`, `remove`, `move`, or `replace` so RHF keeps internal dirty/touched maps synchronized.

---

## Question 4: How do you separate Zod v4 schemas (`domain/`), RHF (`model/`), and pure inputs (`ui/`)?

### `domain/signupSchema.ts` (Pure TS + Zod v4 — Zero React)
```ts
import { z } from 'zod';

export const SignupSchema = z.object({
  email: z.string().email('Enter a valid email address'),
  password: z.string().min(10, 'Password must be at least 10 characters'),
});

export type SignupInput = z.infer<typeof SignupSchema>;
```

### `model/useSignupFormViewModel.ts` (`model/` Layer — Owns RHF + TanStack Query)
```ts
import { zodResolver } from '@hookform/resolvers/zod';
import { useMutation } from '@tanstack/react-query';
import { useForm } from 'react-hook-form';
import type { AuthApi } from '../api/authApi';
import { SignupSchema, type SignupInput } from '../domain/signupSchema';

export function useSignupFormViewModel(api: AuthApi) {
  const form = useForm<SignupInput>({
    resolver: zodResolver(SignupSchema),
    defaultValues: { email: '', password: '' },
  });

  const mutation = useMutation({
    mutationFn: (data: SignupInput) => api.signup(data),
    onError: (err: unknown) => {
      // Map 422 server field errors back into RHF without leaking API types to ui/
      if (err instanceof Error && err.message.includes('email')) {
        form.setError('email', { type: 'server', message: 'Email is already registered' });
      }
    },
  });

  const onSubmit = form.handleSubmit(async (values) => {
    await mutation.mutateAsync(values);
  });

  return {
    emailField: form.register('email'),
    passwordField: form.register('password'),
    emailError: form.formState.errors.email?.message,
    passwordError: form.formState.errors.password?.message,
    isSubmitting: form.formState.isSubmitting || mutation.isPending,
    onSubmit,
  };
}
```

### `ui/SignupFormView.tsx` (Pure `ui/` — Zero RHF, Zero Zod, Zero Query)
```tsx
import type { ComponentProps, FormEventHandler } from 'react';

export interface SignupFormViewProps {
  emailField: ComponentProps<'input'>;
  passwordField: ComponentProps<'input'>;
  emailError?: string;
  passwordError?: string;
  isSubmitting: boolean;
  onSubmit: FormEventHandler<HTMLFormElement>;
}

export function SignupFormView({
  emailField,
  passwordField,
  emailError,
  passwordError,
  isSubmitting,
  onSubmit,
}: SignupFormViewProps) {
  return (
    <form onSubmit={onSubmit} noValidate className="flex flex-col gap-4">
      <div>
        <label htmlFor="signup-email">Email</label>
        <input id="signup-email" type="email" aria-invalid={Boolean(emailError)} {...emailField} />
        {emailError ? <p role="alert">{emailError}</p> : null}
      </div>
      <div>
        <label htmlFor="signup-password">Password</label>
        <input
          id="signup-password"
          type="password"
          aria-invalid={Boolean(passwordError)}
          {...passwordField}
        />
        {passwordError ? <p role="alert">{passwordError}</p> : null}
      </div>
      <button type="submit" disabled={isSubmitting}>
        {isSubmitting ? 'Creating account...' : 'Create account'}
      </button>
    </form>
  );
}
```

---

## Question 5: How do you sync server-loaded data into RHF without `useEffect` race conditions?

### Prefer `values` Option Over `useEffect(() => reset(data))`
In RHF v7.93, pass `values: serverProfile` directly into `useForm({ values })` (with `resetOptions: { keepDirtyValues: true }`):
- RHF automatically updates form inputs when `serverProfile` arrives from `useQuery`.
- `keepDirtyValues: true` ensures background refetches do **not** overwrite fields the user is actively editing.

---

## Question 6: When should you choose React 19 `<form action>` + `useActionState` vs React Hook Form?

| Scenario | Recommended Tool | Why |
| :--- | :--- | :--- |
| **Simple login / search / single-step Server Action** | React 19 `<form action>` + `useActionState` + `useFormStatus` | Zero extra bundle weight, progressive enhancement, native Transition pending state |
| **Complex multi-step wizards, dynamic `useFieldArray`, cross-field Zod rules, dirty tracking** | React Hook Form v7.93 (or TanStack Form) | Fine-grained `formState` Proxy, field arrays, `keepDirtyValues`, rich client validation |

---

## Quick-Check Interview Traps

<details>
<summary>Trap 1: Why does `watch('field')` cause the whole form component to re-render while `useWatch({ control, name: 'field' })` does not?</summary>

`watch()` subscribes at the `useForm()` root level, triggering a re-render of the entire form/view-model on change. `useWatch({ control, name })` scopes the subscription to the child hook/component calling it.

</details>

<details>
<summary>Trap 2: Why should forms with Zod validation include `noValidate` on `&lt;form&gt;`?</summary>

Without `noValidate`, native HTML5 browser tooltips (`type="email"`, `required`) intercept submission before RHF runs, creating inconsistent UI across browsers and bypassing custom `role="alert"` accessible error messages.

</details>

---

**Navigation:** [← Previous: Coding Challenges](./12-coding-challenges.md) | [Module Index](./README.md) | [Next: Browser APIs & Motion Q&A →](./14-browser-apis-and-motion-qa.md)
