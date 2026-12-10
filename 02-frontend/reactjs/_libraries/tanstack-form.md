# TanStack Form (`@tanstack/react-form`)

- **Category**: Forms
- **Package**: `@tanstack/react-form`
- **Version tested**: `1.x` (verified late 2026)
- **Maintenance status**: Active
- **Architecture layer**: `model/`

---

## 1. Purpose & When to Use (and Not Use)

`@tanstack/react-form` (v1 stable) is a headless, framework-agnostic, end-to-end type-safe form state manager. It provides fine-grained field subscriptions (`<form.Subscribe>`), Standard Schema validation support (works directly with Zod v4 without a separate resolver package), async debounced validation, and deep TypeScript path inference (`name="items[0].qty"`).

**Use it when:**
- Building complex, dynamic, or deeply nested forms where strict TypeScript field-path inference and fine-grained re-render subscriptions matter.
- Sharing form architecture across frameworks or adopting TanStack's Standard Schema integration (`validators: { onChange: zodSchema }`).

**Do NOT use it when:**
- A simple 2-field form only needs React 19's native `<form action={...}>` + `useActionState`.
- Your team is already standardized on `react-hook-form` v7 with no pain points.

---

## 2. Installation & Setup

```bash
npm install @tanstack/react-form zod
```

- `@tanstack/react-form` v1 supports Standard Schema (`zod`, `valibot`, `arktype`) out of the box—no adapter package required.

---

## 3. Minimal Layered Example

Keep Zod schemas in `domain/`, `useForm` in `model/`, and pass plain field props (`value`, `onChange`, `onBlur`, `error`) to pure `ui/` inputs.

```ts
// src/features/auth/domain/loginSchema.ts — Pure TS (no React)
import { z } from 'zod';

export const loginSchema = z.object({
  email: z.string().email('Enter a valid email'),
  password: z.string().min(8, 'Minimum 8 characters'),
});

export type LoginInput = z.infer<typeof loginSchema>;
```

```tsx
// src/features/auth/ui/LoginFormView.tsx — UI only (no api/, state/, model/, or @tanstack/react-form)
export interface FieldViewProps {
  label: string;
  name: string;
  type?: string;
  value: string;
  error?: string;
  onChange: (value: string) => void;
  onBlur: () => void;
}

export function TextField({
  label,
  name,
  type = 'text',
  value,
  error,
  onChange,
  onBlur,
}: FieldViewProps) {
  return (
    <label className="block space-y-1">
      <span className="text-sm font-medium">{label}</span>
      <input
        name={name}
        type={type}
        value={value}
        onChange={(e) => onChange(e.target.value)}
        onBlur={onBlur}
        aria-invalid={Boolean(error)}
        className="w-full rounded border px-3 py-2 text-sm"
      />
      {error && <span className="text-xs text-red-600">{error}</span>}
    </label>
  );
}
```

```tsx
// src/features/auth/model/LoginContainer.tsx — model/ composes form + api/ + ui/
import { useForm } from '@tanstack/react-form';
import { loginSchema, type LoginInput } from '../domain/loginSchema';
import { TextField } from '../ui/LoginFormView';

export function LoginContainer({ onSubmit }: { onSubmit: (v: LoginInput) => Promise<void> }) {
  const form = useForm({
    defaultValues: { email: '', password: '' },
    validators: { onSubmit: loginSchema },
    onSubmit: async ({ value }) => onSubmit(value),
  });

  return (
    <form
      onSubmit={(e) => {
        e.preventDefault();
        void form.handleSubmit();
      }}
      className="space-y-4"
    >
      <form.Field name="email">
        {(field) => (
          <TextField
            label="Email"
            name={field.name}
            type="email"
            value={field.state.value}
            error={field.state.meta.errors[0]?.message}
            onChange={field.handleChange}
            onBlur={field.handleBlur}
          />
        )}
      </form.Field>
      <form.Subscribe selector={(s) => s.isSubmitting}>
        {(isSubmitting) => (
          <button type="submit" disabled={isSubmitting} className="rounded bg-blue-600 px-4 py-2 text-white">
            {isSubmitting ? 'Signing in…' : 'Sign in'}
          </button>
        )}
      </form.Subscribe>
    </form>
  );
}
```

---

## 4. Key API Reference

| Export / Hook / Component | Role | Layer | Notes |
| :--- | :--- | :--- | :--- |
| `useForm(options)` | Creates typed form instance | `model/` | Accepts `defaultValues`, `validators`, `onSubmit` |
| `<form.Field name="...">` | Subscribes a single field without parent re-renders | `model/` | Renders pure `ui/` field components via render prop |
| `<form.Subscribe selector={...}>` | Selective subscription for submit button / dirty banner | `model/` | Avoids re-rendering entire form on keystrokes |
| `validators` (`onChange`, `onBlur`, `onSubmit`) | Sync/async/schema validation hooks | `model/` | Accepts Zod/Valibot Standard Schema directly |
| `createFormHook` | Creates typed reusable form & field contexts | `model/` | Reduces boilerplate in large multi-form apps |

---

## 5. Gotchas & Common Mistakes

- **Importing `useForm` or `useFieldContext` inside `ui/` primitives:** Keep `shared/ui/` inputs pure (`value`, `onChange`, `onBlur`, `error`). Bind `form.Field` inside `model/` containers or adapters.
- **Calling `form.handleSubmit()` without `e.preventDefault()`:** Causes a full browser page reload on form submission.
- **Reading `form.state.values` directly at the top of a large container:** Subscribes the entire component to every keystroke; use `<form.Subscribe selector={...}>` instead.

---

## 6. Layer Fit & Replaceability

`@tanstack/react-form` belongs strictly in `model/`. Validation schemas stay in `domain/`, HTTP submission stays in `api/`, and `ui/` receives only plain field props. This separation lets you test `domain/` schemas without React and test `ui/` fields without a form provider.

---

## 7. Official Links & Further Reading

- [Official Docs (TanStack Form)](https://tanstack.com/form/latest)
- Deep dive in this track: [TanStack Form Overview](../06-forms/08-tanstack-form-overview.md) and [Zod Schemas Shared with Forms](../06-forms/09-zod-schemas-shared-with-forms.md)
