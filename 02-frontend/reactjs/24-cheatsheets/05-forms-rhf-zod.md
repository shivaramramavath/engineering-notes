# Forms with React Hook Form v7.93 & Zod v4 Cheatsheet

> **Version baseline:** `react-hook-form` v7.93.x | `zod` v4.6.7 | `@hookform/resolvers/zod` | **Layer:** `domain/` (schemas) + `model/` (`useForm`) + `ui/` (pure inputs)

---

## 1. Zod v4 Schema (`domain/` Layer)

Zod v4 introduces a unified `error` option (replacing `errorMap` / `invalid_type_error`), faster string parsing, and `zod/mini` for smaller bundles.

```ts
// features/auth/domain/registrationSchema.ts (pure TS — zero React imports)
import { z } from 'zod';

export const registrationSchema = z
  .object({
    username: z.string().min(3, 'Username must be at least 3 characters').max(20),
    email: z.email('Invalid email address'),
    password: z.string().min(8, 'Password must be at least 8 characters'),
    confirmPassword: z.string(),
    age: z.coerce.number().min(18, 'Must be at least 18'),
    acceptTerms: z.literal(true, { error: 'You must accept the terms' }),
  })
  .refine((data) => data.password === data.confirmPassword, {
    error: "Passwords don't match",
    path: ['confirmPassword'],
  });

export type RegistrationInput = z.infer<typeof registrationSchema>;
```

---

## 2. View-Model Form Hook (`model/` Layer)

`useForm` lives in `model/`. The view-model exposes `register`, `errors`, `isSubmitting`, and `onSubmit` to `ui/` so the presentational form stays framework-agnostic.

```tsx
// features/auth/model/useRegistrationViewModel.ts
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { registrationSchema, type RegistrationInput } from '../domain/registrationSchema';

export function useRegistrationViewModel(onRegister: (data: RegistrationInput) => Promise<void>) {
  const form = useForm<RegistrationInput>({
    resolver: zodResolver(registrationSchema),
    defaultValues: { username: '', email: '', password: '', confirmPassword: '', age: 18 },
  });

  const submitHandler = form.handleSubmit(async (data) => {
    await onRegister(data);
    form.reset();
  });

  return {
    usernameProps: form.register('username'),
    emailProps: form.register('email'),
    errors: {
      username: form.formState.errors.username?.message,
      email: form.formState.errors.email?.message,
    },
    isSubmitting: form.formState.isSubmitting,
    onSubmit: submitHandler,
  };
}
```

---

## 3. Pure Presentational Form (`ui/` Layer — Zero RHF/Zod Imports)

```tsx
// features/auth/ui/RegistrationFormView.tsx
import type { ComponentProps } from 'react';

interface RegistrationFormViewProps {
  usernameProps: ComponentProps<'input'>;
  emailProps: ComponentProps<'input'>;
  errors: { username?: string; email?: string };
  isSubmitting: boolean;
  onSubmit: (e: React.FormEvent<HTMLFormElement>) => void;
}

export function RegistrationFormView({
  usernameProps,
  emailProps,
  errors,
  isSubmitting,
  onSubmit,
}: RegistrationFormViewProps) {
  return (
    <form onSubmit={onSubmit} className="space-y-4">
      <div>
        <label htmlFor="username">Username</label>
        <input id="username" aria-invalid={Boolean(errors.username)} {...usernameProps} />
        {errors.username && <p role="alert">{errors.username}</p>}
      </div>
      <div>
        <label htmlFor="email">Email</label>
        <input id="email" type="email" aria-invalid={Boolean(errors.email)} {...emailProps} />
        {errors.email && <p role="alert">{errors.email}</p>}
      </div>
      <button type="submit" disabled={isSubmitting}>
        {isSubmitting ? 'Registering...' : 'Register'}
      </button>
    </form>
  );
}
```

---

## 4. Controlled Design-System Inputs (`useController` in `model/`)

Keep `useController` / `Controller` in `model/` field adapters and pass plain `{ value, onChange, error }` props to `ui/` `<Switch>` or `<Select>`:

```tsx
// model/useTermsField.ts
import { useController, type Control } from 'react-hook-form';
import type { RegistrationInput } from '../domain/registrationSchema';

export function useTermsField(control: Control<RegistrationInput>) {
  const { field, fieldState } = useController({ name: 'acceptTerms', control });
  return {
    checked: Boolean(field.value),
    onCheckedChange: (checked: boolean) => field.onChange(checked),
    error: fieldState.error?.message,
  };
}
```

---

## 5. RHF + Zod vs React 19 `useActionState`

| Use Case | Recommended Tool |
| :--- | :--- |
| Complex multi-field forms, live field validation, dirty/touched tracking, arrays | **RHF v7.93 + Zod v4** (`model/` + `domain/`) |
| Simple 1–2 field mutations or progressive-enhancement `<form action>` | **React 19 `useActionState`** |

---

**Navigation:** [← Previous: TanStack Query v5](./04-tanstack-query.md) | [Module Index](./README.md) | [Next: Zustand v5 →](./06-zustand.md)
