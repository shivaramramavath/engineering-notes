# Zod Schemas Shared With Forms

- **Topic**: `06-forms`
- **React version**: React 19+
- **Tested with**: React 19.3, Zod 4.6, React Hook Form 7.93, `@hookform/resolvers` 7.0, Vite 8.4, Vitest 5.1
- **Bundle / compiler notes**: Zod v4.6 (`domain/` only) brings ~14x faster string parsing, `z.email()`, `z.flattenError()`, `z.compile()`, and `zod/mini` for minimal client bundles. Never import `zod` inside `ui/`.

---

## 1. Concept Overview

When client forms and backend APIs maintain separate validation rules, they inevitably drift apart — the client accepts data the server rejects, or TypeScript interfaces fall out of sync.

Placing **Zod v4 schemas** in `domain/` establishes a **Single Source of Truth**:
1. **Runtime validation**: Both client forms (`zodResolver` / `useActionState` / TanStack Form) and server handlers run the exact same schema.
2. **Static types**: `z.input<typeof Schema>` and `z.output<typeof Schema>` (or `z.infer`) eliminate duplicate interfaces.
3. **Coercion**: `z.coerce` bridges browser string/FormData values to typed numbers and dates.

```text
domain/bookingSchema.ts (Pure TypeScript + Zod v4.6 — zero React)
   │
   ├──▶ model/useBookingViewModel (RHF zodResolver / React 19 useActionState)
   │
   └──▶ Server API / Server Action (BookingSchema.safeParse + z.flattenError)
```

---

## 2. Key Mechanics & Architecture

### Zod v4.6 Highlights
- **Top-level format validators**: `z.email('...')`, `z.url('...')`, `z.uuid()` replace verbose `z.string().email()`.
- **Unified `error` option**: Pass `{ error: 'Custom message' }` instead of `errorMap` / `invalid_type_error`.
- **Error flattening**: `z.flattenError(result.error)` (replacing deprecated instance `.flatten()`) produces `{ formErrors, fieldErrors }`.
- **Performance & bundle**: `z.compile(Schema)` optimizes hot-path schemas, and `zod/mini` offers a tree-shakable functional API for tight client bundles.

### Technical Characteristics Table

| Characteristic | Behavior / Specification |
| :--- | :--- |
| **Execution Phase** | Synchronous `safeParse` (or `safeParseAsync`) in `model/` or server handlers |
| **Batching Semantics** | Single pass collects all field & cross-field issues |
| **StrictMode Behavior** | Pure functions in `domain/` — 100% deterministic |
| **React Compiler Impact** | Zero React coupling in `domain/`; `ui/` receives plain `string \| undefined` errors |

---

## 3. Real-World Code Examples

### Example 1: Basic `domain/` Schema with `z.input` & `z.output`

```ts
// domain/loginSchema.ts — Pure TS (no React)
import { z } from 'zod';

export const LoginSchema = z.object({
  email: z.email('Enter a valid email'),
  password: z.string().min(8, 'Password must be at least 8 characters'),
  rememberMe: z.coerce.boolean().optional(),
});

export type LoginInput = z.input<typeof LoginSchema>;
export type LoginOutput = z.output<typeof LoginSchema>;
```
Output:
```text
LoginSchema.safeParse({ email: 'ada@example.com', password: 'password123', rememberMe: 'true' })
-> { success: true, data: { email: 'ada@example.com', password: 'password123', rememberMe: true } }
```

### Example 2: Realistic Layered Form (`domain/` + `model/` + `ui/`) with `zodResolver`

```ts
// domain/bookingSchema.ts
import { z } from 'zod';

export const BookingSchema = z
  .object({
    guestName: z.string().trim().min(2, 'Guest name is required'),
    rooms: z.coerce.number().int().min(1, 'At least 1 room').max(5, 'Max 5 rooms'),
    checkIn: z.coerce.date(),
    checkOut: z.coerce.date(),
  })
  .refine((d) => d.checkOut > d.checkIn, {
    message: 'Check-out must be after check-in',
    path: ['checkOut'],
  });

export type BookingInput = z.input<typeof BookingSchema>;
export type BookingOutput = z.output<typeof BookingSchema>;
```

```ts
// model/useBookingViewModel.ts — Wires domain/ schema to RHF zodResolver
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { BookingSchema, type BookingInput, type BookingOutput } from '../domain/bookingSchema';

export function useBookingViewModel(reserve: (data: BookingOutput) => Promise<void>) {
  const {
    register,
    handleSubmit,
    formState: { errors, isSubmitting },
  } = useForm<BookingInput, unknown, BookingOutput>({
    resolver: zodResolver(BookingSchema),
    mode: 'onTouched',
    defaultValues: { guestName: '', rooms: '1', checkIn: '', checkOut: '' },
  });

  return {
    guestNameProps: register('guestName'),
    roomsProps: register('rooms'),
    checkInProps: register('checkIn'),
    checkOutProps: register('checkOut'),
    errors,
    isSubmitting,
    onSubmit: handleSubmit(reserve),
  };
}
```
Output:
```text
Invalid checkOut <= checkIn attaches "Check-out must be after check-in" directly to errors.checkOut.
```

### Example 3: Edge Case — Unchecked Checkboxes in `FormData`

HTML omits unchecked checkboxes from `FormData` (`undefined`), whereas `z.coerce.boolean()` treats `"false"` as `true` (non-empty string!). Handle `FormData` checkboxes explicitly:

```ts
// domain/checkboxField.ts
import { z } from 'zod';

export const FormDataCheckbox = z
  .unknown()
  .transform((val) => val === 'on' || val === 'true' || val === true);
```
Output:
```text
FormDataCheckbox.parse(undefined) -> false; FormDataCheckbox.parse('on') -> true; FormDataCheckbox.parse('false') -> false.
```

### Example 4: Failure Mode & Fix — Using `z.number()` on `FormData`

```ts
// ❌ BAD: FormData.get('qty') returns "5" (string), failing z.number()
const BadSchema = z.object({ qty: z.number() });

// ✅ FIX: Use z.coerce.number() for string-encoded inputs
const GoodSchema = z.object({ qty: z.coerce.number().int().min(1) });
```
Output:
```text
GoodSchema.safeParse({ qty: '5' }) -> { success: true, data: { qty: 5 } }
```

### Example 5: Modern Zod v4 — `z.flattenError()` in React 19 Actions & Server Endpoints

```ts
// domain/validateFormData.ts
import { z } from 'zod';

export function validateFormData<T extends z.ZodType>(schema: T, formData: FormData) {
  const raw = Object.fromEntries(formData.entries());
  const parsed = schema.safeParse(raw);
  if (!parsed.success) {
    return { ok: false as const, fieldErrors: z.flattenError(parsed.error).fieldErrors };
  }
  return { ok: true as const, data: parsed.data };
}
```
Output:
```text
Returns { ok: false, fieldErrors: { checkOut: ['Check-out must be after check-in'] } } with zero exceptions thrown.
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Using `z.coerce.boolean()` on string `"false"` or `FormData`** | `Boolean("false") === true` in JavaScript. | Transform explicitly: `val === 'on' \|\| val === 'true' \|\| val === true`. |
| **Calling `.parse()` inside form actions** | Throws `ZodError` and triggers Error Boundaries instead of field errors. | Use `safeParse()` + `z.flattenError(err)`. |
| **Duplicating TypeScript interfaces alongside schemas** | Types and runtime rules drift apart over time. | Derive types via `z.input<typeof S>` and `z.output<typeof S>`. |
| **Omitting `path` in `.refine()`** | Cross-field errors land in `formErrors` instead of `fieldErrors`. | Always specify `path: ['targetField']`. |
| **Importing React or DOM types in `domain/`** | Breaks server/worker reuse of shared schemas. | Keep `domain/` 100% pure TypeScript + Zod. |
| **Importing Zod schemas inside `ui/`** | Violates layer boundaries and couples UI unit tests to Zod. | Run Zod in `model/` / `domain/`; pass `error?: string` to `ui/`. |

---

## 5. React Internals: Beneath the Abstraction

`zodResolver(Schema)` wraps `Schema.safeParseAsync(values)` for React Hook Form. Because `domain/` schemas are pure synchronous/async functions with zero React hooks or DOM references, the exact same compiled validator runs in the browser's `model/` hook, in a Vitest Node unit test, and in a server endpoint.

---

## 6. Performance, Bundling & React Compiler

- **Zod v4.6 speed**: ~14x faster string parsing than v3; `z.compile(Schema)` pre-compiles schemas for high-throughput validation.
- **Bundle size**: Use `zod/mini` when minimizing client bundle bytes matters.
- **React Compiler**: Pure `domain/` functions never interfere with React Compiler memoization.

---

## 7. Accessibility (a11y) & Usability

- Pairing `path: ['field']` in `.refine()` with `z.flattenError()` maps cross-field errors directly to the target `<input>`'s `aria-describedby` and `role="alert"` element.

---

## 8. Testing & Verification Patterns

```ts
import { describe, it, expect } from 'vitest';
import { z } from 'zod';
import { BookingSchema } from './domain/bookingSchema';

describe('BookingSchema (domain/ unit test)', () => {
  it('coerces rooms and dates and flattens checkOut error', () => {
    const res = BookingSchema.safeParse({
      guestName: 'Ada',
      rooms: '2',
      checkIn: '2026-06-10',
      checkOut: '2026-06-05',
    });
    expect(res.success).toBe(false);
    if (!res.success) {
      expect(z.flattenError(res.error).fieldErrors.checkOut).toContain(
        'Check-out must be after check-in'
      );
    }
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **Zod v3** | `z.string().email()`, `errorMap`, `err.flatten()`. | Classic RHF `zodResolver` setup. |
| **Zod v4.6 (React 19)** | `z.email()`, `{ error }`, `z.flattenError(err)`, `z.compile()`, `zod/mini`, Standard Schema. | Prefer `z.email()` and `z.flattenError(err)` in new `domain/` modules. |

---

## 10. Security & Hardening

- **Default key stripping**: `z.object(...)` strips unknown keys by default, preventing mass-assignment attacks (e.g., injected `role: 'ADMIN'`).
- **Server re-validation**: Always run the shared `domain/` schema on the server; client execution is convenience only.

---

## 11. Real-World Case Study

A fintech KYC platform previously maintained separate Joi rules on the backend and hand-written checks on the frontend, causing a 4.2% submission rejection mismatch. Consolidating all KYC schemas into a shared `domain/` Zod package used by both RHF `zodResolver` on the client and API route handlers on the server reduced schema-drift failures to **0%**.

---

## 12. Interview Q&A

<details>
<summary>1. Why should Zod schemas live in `domain/` and be shared with the server?</summary>

Keeping schemas in pure TypeScript `domain/` establishes a Single Source of Truth for runtime validation and static types (`z.input`/`z.output`), preventing client/server validation drift and keeping `ui/` decoupled.
</details>

<details>
<summary>2. What changed in Zod v4 for email validation and error flattening?</summary>

Zod v4 introduces top-level `z.email()` (replacing `z.string().email()`) and `z.flattenError(error)` (replacing `error.flatten()`), alongside ~14x faster string parsing and `zod/mini`.
</details>

<details>
<summary>3. Why is `z.coerce.boolean()` dangerous for `FormData` checkboxes?</summary>

`z.coerce.boolean()` uses JavaScript's `Boolean(val)`, so the string `"false"` coerces to `true`, while an unchecked HTML checkbox is omitted (`undefined` -> `false`). Explicitly check `val === 'on' || val === 'true' || val === true`.
</details>

<details>
<summary>4. How do `z.input<typeof S>` and `z.output<typeof S>` help with `zodResolver`?</summary>

When using `z.coerce.number()`, the raw input can be `string | number` while the parsed output is `number`. Passing `useForm<z.input<S>, unknown, z.output<S>>` keeps `defaultValues` and `handleSubmit` strictly typed.
</details>

<details>
<summary>5. Why prefer `safeParse()` over `parse()` in form handlers?</summary>

`parse()` throws a `ZodError` exception, which can trip React Error Boundaries if uncaught. `safeParse()` returns a `{ success, data | error }` discriminated union.
</details>

<details>
<summary>6. How does Zod prevent mass-assignment / extra-property injection?</summary>

`z.object()` strips any unrecognized keys by default during parsing, ensuring fields like `isAdmin: true` injected by an attacker are discarded before reaching your API/DB layer.
</details>

<details>
<summary>7. How do you target a cross-field `.refine()` error to a specific input?</summary>

Pass `path: ['fieldName']` in the `.refine()` options so `z.flattenError()` and `zodResolver` attach the message to `fieldErrors.fieldName`.
</details>

<details>
<summary>8. Can `domain/` Zod schemas be used in both React Hook Form and TanStack Form?</summary>

Yes. RHF uses `zodResolver(Schema)` from `@hookform/resolvers/zod`, while TanStack Form v1 accepts Zod v4 schemas directly via Standard Schema (`validators: { onChange: Schema }`).
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Signup Schema with `z.email()` and `z.output`</summary>

Define a `domain/` signup schema using Zod v4's `z.email()`.

```ts
import { z } from 'zod';

export const SignupSchema = z.object({
  username: z.string().trim().min(3, 'At least 3 characters'),
  email: z.email('Invalid email'),
  password: z.string().min(8, 'At least 8 characters'),
});
export type SignupPayload = z.output<typeof SignupSchema>;
```
</details>

<details>
<summary>Exercise 2 (Easy): Coerced Inventory Schema</summary>

Coerce `price` from string input and validate positive numbers.

```ts
import { z } from 'zod';

export const ProductSchema = z.object({
  title: z.string().trim().min(1, 'Required'),
  price: z.coerce.number().positive('Price must be > 0'),
});
```
</details>

<details>
<summary>Exercise 3 (Medium): Country-Specific Postal Code with `superRefine`</summary>

Validate 5-digit US ZIPs or UK postcodes with `path: ['postalCode']`.

```ts
import { z } from 'zod';

export const AddressSchema = z
  .object({ country: z.enum(['US', 'UK']), postalCode: z.string().trim() })
  .superRefine((data, ctx) => {
    if (data.country === 'US' && !/^\d{5}$/.test(data.postalCode)) {
      ctx.addIssue({ code: 'custom', message: 'US ZIP must be 5 digits', path: ['postalCode'] });
    }
    if (data.country === 'UK' && !/^[A-Z]{1,2}\d[A-Z\d]? ?\d[A-Z]{2}$/i.test(data.postalCode)) {
      ctx.addIssue({ code: 'custom', message: 'Invalid UK postcode', path: ['postalCode'] });
    }
  });
```
</details>

<details>
<summary>Exercise 4 (Medium): Safe `FormData` Checkbox Schema</summary>

Parse `'on'`, `'true'`, `true`, `'false'`, and `undefined` accurately.

```ts
import { z } from 'zod';

export const TermsSchema = z.object({
  accepted: z
    .unknown()
    .transform((v) => v === 'on' || v === 'true' || v === true)
    .refine((v) => v === true, 'You must accept the terms'),
});
```
</details>

<details>
<summary>Exercise 5 (Hard): Discriminated Union Payment Schema</summary>

Require `cardNumber` for `'card'` and `paypalEmail` for `'paypal'`.

```ts
import { z } from 'zod';

export const PaymentSchema = z.discriminatedUnion('method', [
  z.object({ method: z.literal('card'), cardNumber: z.string().regex(/^\d{16}$/, '16 digits') }),
  z.object({ method: z.literal('paypal'), paypalEmail: z.email('Invalid PayPal email') }),
]);
```
</details>

<details>
<summary>Exercise 6 (Hard): Generic `validateFormData` Helper</summary>

Build a reusable `domain/` helper returning `{ ok: true, data }` or `{ ok: false, fieldErrors }` using `z.flattenError`.

```ts
import { z } from 'zod';

export function validateFormData<T extends z.ZodType>(schema: T, fd: FormData) {
  const res = schema.safeParse(Object.fromEntries(fd.entries()));
  if (!res.success) {
    return { ok: false as const, fieldErrors: z.flattenError(res.error).fieldErrors };
  }
  return { ok: true as const, data: res.data };
}
```
</details>

---

**Navigation:** [← Previous: TanStack Form Overview](./08-tanstack-form-overview.md) | [Module Index](./README.md) | Next: —
