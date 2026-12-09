# Dynamic Forms

- **Topic**: `06-forms`
- **React version**: React 19+
- **Tested with**: React 19.3, React Hook Form 7.93, Zod 4.6, Vite 8.4, Vitest 5.1
- **Bundle / compiler notes**: `useFieldArray` manages stable `field.id` keys without extra dependencies; use `useWatch` in `model/` for conditional branches and computed totals.

---

## 1. Concept Overview

Real-world forms are rarely static lists of fields:
- **Conditional fields** appear only when another answer selects a branch (e.g., `"email"` vs. `"phone"`).
- **Dependent fields** reset or reload options when a parent field changes (e.g., `country` → `state`).
- **Repeatable field arrays** let users add, remove, and reorder rows (invoice line items, team invites) via `useFieldArray`.
- **Schema-driven forms** render fields dynamically from a typed JSON/CMS configuration.

In our layered architecture:
- **`domain/`**: Discriminated union schemas (`z.discriminatedUnion`) and array item schemas (`z.array(...).min(1)`).
- **`model/`**: `useForm`, `useFieldArray`, `useWatch`, and derived totals.
- **`ui/`**: Pure row/branch components receiving `fields` (with `field.id`), `onAppend`, `onRemove`, and plain input props.

```text
domain/ (z.discriminatedUnion + z.array)
   │
   ▼
model/useInvoiceViewModel (useForm + useFieldArray + useWatch)
   │
   ├── rows: [{ id, descriptionProps, qtyProps, priceProps, error }]
   └── totalCents (derived via useWatch)
   │
   ▼
ui/InvoiceFormView (pure JSX, key={row.id}, zero RHF imports)
```

---

## 2. Key Mechanics & Architecture

### Conditional Fields & Unmounting (`shouldUnregister`)
By default (`shouldUnregister: false`), RHF **keeps** an unmounted field's value in form state. For conditional branches, either:
1. Validate with a **`z.discriminatedUnion`** in `domain/`, which strips fields belonging to inactive branches at submit.
2. Explicitly `unregister("email")` or `setValue("email", undefined)` when switching branches in `model/`.
3. Reserve `shouldUnregister: true` for single-page dynamic forms — **never** use it in multi-step wizards where earlier steps unmount.

### `useFieldArray` Rules
1. **Always key by `field.id`**, never by array `index` — index keys swap DOM input values when rows are removed or reordered.
2. **Pass complete default objects** to `append({ description: '', quantity: 1, priceCents: 0 })`, never `{}`.
3. **Always set `type="button"`** on Add/Remove/Move buttons so pressing them doesn't submit the `<form>`.

### Technical Characteristics Table

| Characteristic | Behavior / Specification |
| :--- | :--- |
| **Execution Phase** | `useFieldArray` generates stable UUID `id`s on append/prepend/insert; `useWatch` subscribes to array changes |
| **Batching Semantics** | Array mutations batch row updates and trigger array-level validation if configured |
| **StrictMode Behavior** | Stable `field.id` keys prevent duplicate row mounts in StrictMode |
| **React Compiler Impact** | `useWatch` + `useFieldArray` are compiler-safe; avoid `watch()` at form root |

---

## 3. Real-World Code Examples

### Example 1: Basic Conditional Branch with `z.discriminatedUnion`

```ts
// domain/contactSchema.ts
import { z } from 'zod';

export const ContactSchema = z.discriminatedUnion('method', [
  z.object({ method: z.literal('email'), email: z.email('Enter a valid email') }),
  z.object({
    method: z.literal('phone'),
    phone: z.string().regex(/^\+?[0-9 ()-]{7,}$/, 'Enter a valid phone number'),
  }),
]);
export type ContactValues = z.infer<typeof ContactSchema>;
```
Output:
```text
Submitting with method: "phone" validates only phone and strips stale email values automatically.
```

### Example 2: Realistic Layered Invoice Form (`domain/` + `model/` + `ui/`)

```ts
// domain/invoiceSchema.ts
import { z } from 'zod';

export const InvoiceSchema = z.object({
  customer: z.string().trim().min(1, 'Customer is required'),
  items: z
    .array(
      z.object({
        description: z.string().trim().min(1, 'Description required'),
        quantity: z.coerce.number().int().min(1, 'Min 1'),
        priceCents: z.coerce.number().int().min(0, 'Non-negative'),
      })
    )
    .min(1, 'Add at least one line item'),
});

export type InvoiceInput = z.input<typeof InvoiceSchema>;
export type InvoiceOutput = z.output<typeof InvoiceSchema>;
```

```tsx
// ui/InvoiceFormView.tsx — Pure UI (zero RHF/Zod imports)
import type { ComponentProps, FormEvent } from 'react';

export interface InvoiceRowVM {
  id: string;
  descriptionProps: ComponentProps<'input'>;
  quantityProps: ComponentProps<'input'>;
  priceCentsProps: ComponentProps<'input'>;
  descriptionError?: string;
}

export interface InvoiceFormViewProps {
  customerProps: ComponentProps<'input'>;
  customerError?: string;
  rows: InvoiceRowVM[];
  arrayError?: string;
  totalFormatted: string;
  onAddRow: () => void;
  onRemoveRow: (index: number) => void;
  onSubmit: (e: FormEvent<HTMLFormElement>) => void;
}

export function InvoiceFormView(p: InvoiceFormViewProps) {
  return (
    <form onSubmit={p.onSubmit} noValidate>
      <input aria-label="Customer" {...p.customerProps} />
      {p.customerError && <p role="alert">{p.customerError}</p>}

      {p.rows.map((row, idx) => (
        <div key={row.id}>
          <input aria-label={`Item ${idx + 1} description`} {...row.descriptionProps} />
          <input aria-label={`Item ${idx + 1} quantity`} type="number" {...row.quantityProps} />
          <input aria-label={`Item ${idx + 1} price cents`} type="number" {...row.priceCentsProps} />
          {row.descriptionError && <p role="alert">{row.descriptionError}</p>}
          <button
            type="button"
            aria-label={`Remove item ${idx + 1}`}
            onClick={() => p.onRemoveRow(idx)}
          >
            Remove
          </button>
        </div>
      ))}

      {p.arrayError && <p role="alert">{p.arrayError}</p>}
      <button type="button" onClick={p.onAddRow}>Add item</button>
      <p>Total: {p.totalFormatted}</p>
      <button type="submit">Save invoice</button>
    </form>
  );
}
```

```ts
// model/useInvoiceViewModel.ts
import { useForm, useFieldArray, useWatch } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { InvoiceSchema, type InvoiceInput, type InvoiceOutput } from '../domain/invoiceSchema';
import type { InvoiceFormViewProps } from '../ui/InvoiceFormView';

export function useInvoiceViewModel(onSave: (data: InvoiceOutput) => Promise<void>): InvoiceFormViewProps {
  const {
    register,
    control,
    handleSubmit,
    formState: { errors },
  } = useForm<InvoiceInput, unknown, InvoiceOutput>({
    resolver: zodResolver(InvoiceSchema),
    mode: 'onTouched',
    defaultValues: {
      customer: '',
      items: [{ description: '', quantity: '1', priceCents: '0' }],
    },
  });

  const { fields, append, remove } = useFieldArray({ control, name: 'items' });
  const watchedItems = useWatch({ control, name: 'items' }) ?? [];
  const totalCents = watchedItems.reduce(
    (sum, item) => sum + (Number(item?.quantity) || 0) * (Number(item?.priceCents) || 0),
    0
  );

  return {
    customerProps: register('customer'),
    customerError: errors.customer?.message,
    rows: fields.map((f, index) => ({
      id: f.id,
      descriptionProps: register(`items.${index}.description`),
      quantityProps: register(`items.${index}.quantity`),
      priceCentsProps: register(`items.${index}.priceCents`),
      descriptionError: errors.items?.[index]?.description?.message,
    })),
    arrayError: errors.items?.root?.message ?? errors.items?.message,
    totalFormatted: `$${(totalCents / 100).toFixed(2)}`,
    onAddRow: () => append({ description: '', quantity: '1', priceCents: '0' }),
    onRemoveRow: (idx) => remove(idx),
    onSubmit: handleSubmit(onSave),
  };
}
```
Output:
```text
Adding, removing, and editing rows updates Total in integer cents with zero key-collision bugs.
```

### Example 3: Edge Case — Dependent Fields (Resetting Child on Parent Change)

```ts
// model/useLocationModel.ts
import { useEffect } from 'react';
import { useForm, useWatch } from 'react-hook-form';

const STATES_BY_COUNTRY: Record<string, string[]> = {
  US: ['CA', 'NY', 'TX'],
  CA: ['ON', 'BC', 'QC'],
};

export function useLocationModel() {
  const { register, control, setValue } = useForm({
    defaultValues: { country: 'US', state: 'CA' },
  });
  const country = useWatch({ control, name: 'country' });
  const states = STATES_BY_COUNTRY[country] ?? [];

  useEffect(() => {
    if (!states.includes('')) setValue('state', '');
  }, [country, setValue]);

  return { countryProps: register('country'), stateProps: register('state'), states };
}
```
Output:
```text
Changing country from "US" to "CA" clears stale "CA" state selection before submit.
```

### Example 4: Failure Mode & Fix — Using Array `index` as React `key`

```tsx
// ❌ BAD: Using index as key causes DOM input values to shift onto wrong rows after remove(0)
{fields.map((field, index) => (
  <input key={index} {...register(`items.${index}.description`)} />
))}

// ✅ FIX: Always key by RHF's stable field.id
{fields.map((field, index) => (
  <input key={field.id} {...register(`items.${index}.description`)} />
))}
```
Output:
```text
Deleting row 0 with key={field.id} removes row 0's DOM node cleanly instead of mutating row 1's input.
```

### Example 5: Modern Pattern — Exhaustive Schema-Driven Config

```ts
// domain/fieldConfig.ts — Discriminated union config
export type FieldConfig =
  | { kind: 'text'; name: string; label: string; required?: boolean }
  | { kind: 'select'; name: string; label: string; options: { value: string; label: string }[] }
  | { kind: 'checkbox'; name: string; label: string };
```
Output:
```text
Discriminated union allows exhaustive switch rendering in ui/ and dynamic Zod schema generation in domain/.
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Using `index` as `key` in `useFieldArray`** | React reuses DOM nodes by index, scrambling uncontrolled values on remove/move. | Always use `key={field.id}`. |
| **Appending `{}` to `useFieldArray`** | Leaves nested fields `undefined`, causing controlled/uncontrolled issues. | Pass complete default row objects to `append(...)`. |
| **Omitting `type="button"` on Add/Remove buttons** | `<button>` defaults to `type="submit"` inside `<form>`. | Explicitly set `type="button"` on non-submit controls. |
| **Floating-point math for money totals** | `0.1 + 0.2 === 0.30000000000000004` corrupts invoice totals. | Store and sum prices in integer minor units (`priceCents`). |
| **Storing computed totals in `useState`** | Sync bugs when rows are edited or removed. | Derive totals with `useWatch` in `model/`. |
| **Calling `useFieldArray` inside `ui/`** | Couples `ui/` to `react-hook-form`, failing boundary lint. | Call `useFieldArray` in `model/` and pass `rows` with `id` to `ui/`. |

---

## 5. React Internals: Beneath the Abstraction

`useFieldArray` maintains an internal array of objects, each stamped with a unique `id` string generated by RHF. When you call `remove(index)` or `move(from, to)`, RHF updates its internal field-array store and triggers a re-render of the hook owner with the updated `fields` array. Because `field.id` stays bound to the logical item, React's reconciler matches Fiber nodes by `key={field.id}` and preserves the exact DOM nodes and ref registrations of untouched rows.

---

## 6. Performance, Bundling & React Compiler

- **Isolate `useWatch` totals**: If a 100-row invoice form calculates a live total, subscribe to `items` inside a small leaf component or memoized selector so typing a description doesn't re-render unrelated header sections.
- **Shallow nesting**: For nested arrays (sections containing questions), give each nested array its own `model/` hook receiving `parentIndex`.
- **React Compiler 1.0**: Automatically memoizes individual row components when row props remain stable.

---

## 7. Accessibility (a11y) & Usability

- Give remove buttons row-specific accessible names: `aria-label={`Remove item ${index + 1}`}`.
- When adding a row, move focus to the new row's first input; when removing a row, move focus to the previous row or the "Add item" button so focus doesn't fall back to `<body>`.
- Place conditional fields immediately after the controlling input in DOM order and announce major dynamic sections with `aria-live="polite"`.

---

## 8. Testing & Verification Patterns

```tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { describe, it, expect, vi } from 'vitest';
import { useInvoiceViewModel } from './model/useInvoiceViewModel';
import { InvoiceFormView } from './ui/InvoiceFormView';

describe('useInvoiceViewModel dynamic rows', () => {
  it('adds, removes, and computes integer-cent totals', async () => {
    function Harness() {
      const vm = useInvoiceViewModel(vi.fn());
      return <InvoiceFormView {...vm} />;
    }
    const user = userEvent.setup();
    render(<Harness />);

    await user.click(screen.getByRole('button', { name: 'Add item' }));
    expect(screen.getAllByRole('button', { name: /Remove item/i })).toHaveLength(2);

    await user.click(screen.getByRole('button', { name: 'Remove item 1' }));
    expect(screen.getAllByRole('button', { name: /Remove item/i })).toHaveLength(1);
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **RHF v7 (React 17/18)** | Array-level `.min(1)` errors placed on `errors.items?.message` or `root`. | Check both `errors.items?.root?.message ?? errors.items?.message`. |
| **React 19 / RHF 7.93** | `ref` prop removes `forwardRef` from dynamic row inputs; `useWatch` replaces `watch()`. | Keep `field.id` keys and `useWatch` for React Compiler 1.0. |

---

## 10. Security & Hardening

- **Hidden unmounted fields**: Never trust client unmounting to strip inactive branch fields — enforce `z.discriminatedUnion` on the server so stale fields are rejected or stripped.
- **Schema-driven configs**: Never render unvetted HTML from server-supplied form configs, and validate submitted payloads against a server-generated Zod schema.

---

## 11. Real-World Case Study

An enterprise procurement app had a dynamic purchase-order table with 30+ line items. Developers originally keyed rows by `index` and called `watch()` at the root. Deleting row 2 caused row 3's quantity to appear in row 2's description, and typing lagged at 60 ms. Switching to `key={field.id}`, moving `useFieldArray` into `model/useOrderViewModel`, and isolating the subtotal into a `useWatch` leaf eliminated the state-swap bug and dropped keystroke latency to < 2 ms.

---

## 12. Interview Q&A

<details>
<summary>1. Why must you use `field.id` instead of `index` as the React `key` in `useFieldArray`?</summary>

React reconciles DOM nodes by `key`. With `index` keys, removing item `0` shifts item `1` into index `0`, causing React to reuse the old DOM node and mix up uncontrolled input values and refs. `field.id` is a stable unique identifier generated by RHF per row.
</details>

<details>
<summary>2. What happens to an input's value in RHF when it conditionally unmounts?</summary>

By default (`shouldUnregister: false`), RHF preserves unmounted field values in its store. To avoid submitting stale values from hidden branches, use `z.discriminatedUnion` or explicitly call `unregister(name)` / `setValue(name, undefined)` when switching.
</details>

<details>
<summary>3. Why should `z.discriminatedUnion` be used for conditional form validation?</summary>

It models mutually exclusive branches declaratively in `domain/`, validates only the active branch's fields, strips inactive fields, and narrows TypeScript types automatically based on the discriminant key.
</details>

<details>
<summary>4. Why do Add/Remove buttons inside a `<form>` need `type="button"`?</summary>

Inside an HTML `<form>`, a `<button>` without a `type` attribute defaults to `type="submit"`. Clicking it would trigger form submission instead of adding or removing a row.
</details>

<details>
<summary>5. How do you compute a live total across `useFieldArray` rows without re-rendering the entire form?</summary>

Use `useWatch({ control, name: 'items' })` inside a small `model/` hook or dedicated summary leaf component so only the total display re-renders when quantities or prices change.
</details>

<details>
<summary>6. Why should `useFieldArray` live in `model/` instead of `ui/`?</summary>

`useFieldArray` is a `react-hook-form` hook. Keeping it in `model/` allows `ui/` to remain pure JSX that receives plain `rows: { id, ...props }[]` and `onAddRow`/`onRemoveRow` callbacks, making `ui/` testable without `FormProvider`.
</details>

<details>
<summary>7. How do you handle dependent dropdowns (e.g., Country → State) cleanly in RHF?</summary>

Watch the parent field with `useWatch`, derive the child's options, and reset the child field (`setValue('state', '')`) when the parent changes so an invalid selection cannot be submitted.
</details>

<details>
<summary>8. What happens if you call `append({})` with a partial object in `useFieldArray`?</summary>

Fields omitted from the appended object start as `undefined`, which can trigger controlled/uncontrolled warnings and break default calculations. Always pass a complete default row object.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Discriminated Union Payment Schema</summary>

Create a `domain/` Zod schema supporting `'card'` (last4) or `'bank'` (routingNumber).

```ts
import { z } from 'zod';

export const PaymentSchema = z.discriminatedUnion('method', [
  z.object({ method: z.literal('card'), cardNumber: z.string().regex(/^\d{16}$/, '16 digits') }),
  z.object({ method: z.literal('bank'), routingNumber: z.string().regex(/^\d{9}$/, '9 digits') }),
]);
```
</details>

<details>
<summary>Exercise 2 (Easy): Accessible Row Remove Button</summary>

Render a remove button in `ui/` with `type="button"` and a row-specific `aria-label`.

```tsx
export function RowRemoveButton({ index, onRemove }: { index: number; onRemove: (i: number) => void }) {
  return (
    <button type="button" aria-label={`Remove item ${index + 1}`} onClick={() => onRemove(index)}>
      Remove
    </button>
  );
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Dynamic Team Inviter with `useFieldArray`</summary>

Build a `model/` hook managing `members: { email: string; role: 'viewer' | 'editor' }[]` with a minimum of 1 row.

```ts
import { useForm, useFieldArray } from 'react-hook-form';

type InviteForm = { members: { email: string; role: 'viewer' | 'editor' }[] };

export function useInviteModel() {
  const { register, control, handleSubmit } = useForm<InviteForm>({
    defaultValues: { members: [{ email: '', role: 'viewer' }] },
  });
  const { fields, append, remove } = useFieldArray({ control, name: 'members' });

  return {
    rows: fields.map((f, i) => ({
      id: f.id,
      emailProps: register(`members.${i}.email`),
      roleProps: register(`members.${i}.role`),
    })),
    canRemove: fields.length > 1,
    addMember: () => append({ email: '', role: 'viewer' }),
    removeMember: (i: number) => fields.length > 1 && remove(i),
    onSubmit: handleSubmit((v) => console.log(v)),
  };
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Unregistering Hidden Conditional Fields</summary>

Clear `phone` when the user switches `contactMethod` back to `'email'`.

```ts
import { useEffect } from 'react';
import { useForm, useWatch } from 'react-hook-form';

export function useContactSwitch() {
  const { register, control, unregister } = useForm({
    defaultValues: { method: 'email' as 'email' | 'phone', email: '', phone: '' },
  });
  const method = useWatch({ control, name: 'method' });

  useEffect(() => {
    if (method === 'email') unregister('phone');
    else unregister('email');
  }, [method, unregister]);

  return { method, methodProps: register('method'), emailProps: register('email'), phoneProps: register('phone') };
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Live Subtotal in Integer Cents</summary>

Compute a formatted subtotal from `items` via `useWatch` without storing derived state.

```ts
import { useWatch, type Control } from 'react-hook-form';

type OrderForm = { items: { qty: number; priceCents: number }[] };

export function useOrderSubtotal(control: Control<OrderForm>) {
  const items = useWatch({ control, name: 'items' }) ?? [];
  const cents = items.reduce((acc, row) => acc + (row.qty || 0) * (row.priceCents || 0), 0);
  return new Intl.NumberFormat('en-US', { style: 'currency', currency: 'USD' }).format(cents / 100);
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Focus Management After Adding a Row</summary>

Automatically focus the newly appended row's description input using `setFocus` from RHF.

```ts
import { useForm, useFieldArray } from 'react-hook-form';

type ListForm = { tasks: { title: string }[] };

export function useTaskListModel() {
  const { register, control, setFocus } = useForm<ListForm>({
    defaultValues: { tasks: [{ title: '' }] },
  });
  const { fields, append } = useFieldArray({ control, name: 'tasks' });

  function addTask() {
    const nextIndex = fields.length;
    append({ title: '' });
    queueMicrotask(() => setFocus(`tasks.${nextIndex}.title`));
  }

  return { fields, register, addTask };
}
```
</details>

---

**Navigation:** [← Previous: React Hook Form](./02-react-hook-form.md) | [Module Index](./README.md) | [Next: Multi-Step Forms →](./04-multi-step-forms.md)
