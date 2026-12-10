# Hookform Resolvers (`@hookform/resolvers`)

- **Category**: Forms / Validation
- **Package**: `@hookform/resolvers`
- **Version tested**: `5.x` (for `react-hook-form` `v7.x`, verified late 2026)
- **Maintenance status**: Active
- **Architecture layer**: `model/`

---

## 1. Purpose & When to Use (and Not Use)

`@hookform/resolvers` bridges external schema validation libraries—primarily `zod` (including Zod v4), `valibot`, `yup`, and `arktype`—with `react-hook-form` v7's `resolver` option. It translates schema validation failures into RHF's `FieldErrors` structure so your `domain/` Zod schemas serve as the single source of truth for both runtime parsing and form error messages.

**Use it when:**
- Using `react-hook-form` (`v7.x`) with `zod` (`v4.x`) schemas defined in `domain/`.

**Do NOT use it when:**
- Using `@tanstack/react-form` v1 (which supports Standard Schema natively without a resolver package).
- Using React 19 native `<form action>` without RHF — call `schema.safeParse(Object.fromEntries(formData))` directly in your action/model.

---

## 2. Installation & Setup

```bash
npm install react-hook-form @hookform/resolvers zod
```

- Import `zodResolver` from `@hookform/resolvers/zod` (tree-shakeable per-library subpath).
- `@hookform/resolvers` v5+ supports both Zod v3 and Zod v4.

---

## 3. Minimal Layered Example

Keep the Zod schema in `domain/`, wire `zodResolver` in `model/`, and pass plain props (`register` attrs or `{ value, onChange, error }`) to `ui/`.

```ts
// src/features/billing/domain/invoiceSchema.ts — Pure TS (no React, no RHF)
import { z } from 'zod';

export const invoiceSchema = z.object({
  customerEmail: z.string().email('Valid email required'),
  amountCents: z.number().int().positive('Amount must be positive'),
});

export type InvoiceInput = z.infer<typeof invoiceSchema>;
```

```ts
// src/features/billing/model/useInvoiceFormViewModel.ts — model/ only
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { invoiceSchema, type InvoiceInput } from '../domain/invoiceSchema';

export function useInvoiceFormViewModel(onSave: (data: InvoiceInput) => Promise<void>) {
  const form = useForm<InvoiceInput>({
    resolver: zodResolver(invoiceSchema),
    defaultValues: { customerEmail: '', amountCents: 1000 },
  });

  return {
    emailProps: form.register('customerEmail'),
    amountProps: form.register('amountCents', { valueAsNumber: true }),
    errors: {
      customerEmail: form.formState.errors.customerEmail?.message,
      amountCents: form.formState.errors.amountCents?.message,
    },
    isSubmitting: form.formState.isSubmitting,
    onSubmit: form.handleSubmit(onSave),
  };
}
```

---

## 4. Key API Reference

| Export / Hook / Component | Role | Layer | Notes |
| :--- | :--- | :--- | :--- |
| `zodResolver(schema, schemaOpts?, resolverOpts?)` | Adapts Zod schema to RHF `Resolver` | `model/` | Subpath: `@hookform/resolvers/zod` |
| `standardSchemaResolver(schema)` | Generic Standard Schema adapter | `model/` | Subpath: `@hookform/resolvers/standard-schema` |
| `valibotResolver(schema)` | Adapts Valibot schema to RHF | `model/` | Subpath: `@hookform/resolvers/valibot` |

---

## 5. Gotchas & Common Mistakes

- **Importing `@hookform/resolvers/zod` inside `domain/` or `ui/`:** `domain/` must stay framework-free (exporting only `invoiceSchema`), and `ui/` must stay RHF-free. Only `model/` imports `zodResolver`.
- **Type mismatch when using `z.coerce` or `.default()` with `useForm<T>`:** If a Zod schema's input type differs from its output type (e.g., `z.coerce.number()`), pass `z.input<typeof schema>` vs `z.output<typeof schema>` to `useForm` or prefer explicit `{ valueAsNumber: true }` in `register`.
- **Missing `defaultValues`:** Without `defaultValues`, `reset()` and `isDirty` behave unpredictably.

---

## 6. Layer Fit & Replaceability

`@hookform/resolvers` is a `model/`-only adapter connecting `domain/` schemas to `react-hook-form`. Because `domain/` only exports pure Zod schemas and `ui/` only receives plain props, you can replace RHF + `@hookform/resolvers` with `@tanstack/react-form` in `model/` without touching `domain/` or `ui/`.

---

## 7. Official Links & Further Reading

- [Official Docs (`@hookform/resolvers` on GitHub)](https://github.com/react-hook-form/resolvers)
- Deep dive in this track: [React Hook Form](../06-forms/02-react-hook-form.md) and [Zod Schemas Shared with Forms](../06-forms/09-zod-schemas-shared-with-forms.md)
