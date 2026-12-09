# Form Validation

- **Topic**: `06-forms`
- **React version**: React 19+
- **Tested with**: React 19.3, React Hook Form 7.93, Zod 4.6, Vite 8.4, Vitest 5.1
- **Bundle / compiler notes**: Client validation is UX-only; share Zod schemas in `domain/` for zero-drift server enforcement. RHF's `mode` and `reValidateMode` control validation timing without extra renders.

---

## 1. Concept Overview

Form validation answers two questions: **is this input valid?** and **when should the user see feedback?**
Validating too early (showing a red error on the first keystroke of an email) feels hostile; validating too late (only after submitting a 20-field form) feels frustrating.

In our layered architecture:
- **`domain/`**: Owns Zod schemas, cross-field `.refine()` rules, and pure validation helpers (zero React).
- **`api/`**: Normalizes server 422 validation responses; the server is always the final security authority.
- **`model/`**: Configures RHF `mode` / `reValidateMode` and debounced async checks.
- **`ui/`**: Displays `error` strings with `aria-invalid`, `aria-describedby`, and `role="alert"`.

```text
Validation Timing ("Reward early, punish late"):
Idle field ──(blur)──▶ Validate (mode: "onTouched")
                          ├── Valid   ──▶ No error
                          └── Invalid ──▶ Show error ──(onChange)──▶ Re-validate immediately on fix!
```

---

## 2. Key Mechanics & Architecture

### Validation Modes (`mode` & `reValidateMode`)

| `mode` | First Validation Trigger | Best For |
| :--- | :--- | :--- |
| **`onSubmit`** (default) | When the user submits the form | Short forms; minimal noise while typing |
| **`onBlur`** | When a field loses focus | Feedback after the user finishes a field |
| **`onChange`** | Every keystroke | Password strength meters, live character limits |
| **`onTouched`** | First `blur`, then `onChange` thereafter | **"Reward early, punish late"** — ideal general default |
| **`all`** | Both `blur` and `change` from the start | Strict real-time forms (higher render frequency) |

After the first submit attempt, RHF switches to `reValidateMode` (default `"onChange"`), clearing fixed errors immediately.

### Three Validation Layers
1. **Native HTML**: `required`, `type="email"`, `minLength`, `pattern`. Always add `noValidate` on `<form>` when using custom/Zod UI so browser popups don't clash with accessible inline messages.
2. **Schema-based (`domain/` Zod)**: Declarative rules, `z.coerce` for `FormData`/numeric strings, `.refine()` for cross-field rules, and `z.infer` for single-source TypeScript types.
3. **Async validation**: Server-backed checks (e.g., username availability) that must be debounced, cancelled with `AbortController`, and treated as UX hints because of race conditions.

### Technical Characteristics Table

| Characteristic | Behavior / Specification |
| :--- | :--- |
| **Execution Phase** | Synchronous schema checks run in event handlers; async checks resolve asynchronously |
| **Batching Semantics** | RHF batches `errors` updates per validation pass |
| **StrictMode Behavior** | Pure `domain/` schemas are idempotent; async checks must support `AbortController` |
| **React Compiler Impact** | `domain/` validators and `ui/` error props memoize cleanly |

---

## 3. Real-World Code Examples

### Example 1: Basic `domain/` Zod Schema with Cross-Field Rule

```ts
// domain/signupSchema.ts — Pure TS + Zod 4.6
import { z } from 'zod';

export const SignupSchema = z
  .object({
    email: z.email('Enter a valid email'),
    password: z.string().min(8, 'Use at least 8 characters'),
    confirmPassword: z.string(),
    age: z.coerce.number().int().min(18, 'You must be 18 or older'),
  })
  .refine((d) => d.password === d.confirmPassword, {
    message: 'Passwords do not match',
    path: ['confirmPassword'],
  });

export type SignupInput = z.input<typeof SignupSchema>;
export type SignupOutput = z.output<typeof SignupSchema>;
```
Output:
```text
Invalid confirmPassword produces issue at path: ["confirmPassword"] with message "Passwords do not match".
```

### Example 2: Realistic Layered Form with `mode: "onTouched"`

```tsx
// ui/EmailField.tsx — Pure presentational UI (no RHF/Zod imports)
import { useId, type ComponentProps } from 'react';

export type FieldProps = ComponentProps<'input'> & { label: string; error?: string };

export function Field({ label, error, id, ref, ...rest }: FieldProps) {
  const autoId = useId();
  const inputId = id ?? autoId;
  const errId = `${inputId}-error`;
  return (
    <div>
      <label htmlFor={inputId}>{label}</label>
      <input
        ref={ref}
        id={inputId}
        aria-invalid={Boolean(error)}
        aria-describedby={error ? errId : undefined}
        {...rest}
      />
      {error && <p id={errId} role="alert">{error}</p>}
    </div>
  );
}
```

```ts
// model/useSignupForm.ts — Configures validation timing in model/
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { SignupSchema, type SignupInput, type SignupOutput } from '../domain/signupSchema';

export function useSignupForm(onSubmitValid: (data: SignupOutput) => Promise<void>) {
  const {
    register,
    handleSubmit,
    formState: { errors, isSubmitting },
  } = useForm<SignupInput, unknown, SignupOutput>({
    resolver: zodResolver(SignupSchema),
    mode: 'onTouched',
    reValidateMode: 'onChange',
    defaultValues: { email: '', password: '', confirmPassword: '', age: '18' },
  });

  return {
    emailProps: register('email'),
    passwordProps: register('password'),
    confirmProps: register('confirmPassword'),
    ageProps: register('age'),
    errors,
    isSubmitting,
    onSubmit: handleSubmit(onSubmitValid),
  };
}
```
Output:
```text
Blurring an empty email shows "Enter a valid email"; typing a valid email clears it on the next keystroke.
```

### Example 3: Edge Case — Debounced Async Validation with `AbortController`

```ts
// api/usernameApi.ts
export interface UsernameChecker {
  isAvailable(name: string, signal?: AbortSignal): Promise<boolean>;
}

// model/useUsernameCheck.ts
import { useEffect, useState } from 'react';
import type { UsernameChecker } from '../api/usernameApi';

export function useUsernameCheck(username: string, checker: UsernameChecker) {
  const [status, setStatus] = useState<'idle' | 'checking' | 'available' | 'taken'>('idle');

  useEffect(() => {
    const trimmed = username.trim();
    if (trimmed.length < 3) {
      setStatus('idle');
      return;
    }
    const controller = new AbortController();
    setStatus('checking');
    const timer = setTimeout(async () => {
      try {
        const ok = await checker.isAvailable(trimmed, controller.signal);
        setStatus(ok ? 'available' : 'taken');
      } catch (err) {
        if ((err as Error).name !== 'AbortError') setStatus('idle');
      }
    }, 350);

    return () => {
      clearTimeout(timer);
      controller.abort();
    };
  }, [username, checker]);

  return status;
}
```
Output:
```text
Rapid typing aborts in-flight requests so stale network responses never overwrite newer username checks.
```

### Example 4: Failure Mode & Fix — Forgetting `noValidate` with Custom Validation

```tsx
// ❌ BAD: Browser intercepts submit with unstyled native tooltip before Zod runs
<form onSubmit={onSubmit}>
  <input type="email" required {...emailProps} />
</form>

// ✅ FIX: Add noValidate so RHF + Zod render consistent, accessible error messages
<form onSubmit={onSubmit} noValidate>
  <Field label="Email" type="email" error={errors.email?.message} {...emailProps} />
</form>
```
Output:
```text
With noValidate, custom role="alert" messages appear consistently across Chrome, Firefox, and Safari.
```

### Example 5: Modern React 19 — `useActionState` + `domain/` Zod `z.flattenError`

```tsx
// domain/contactSchema.ts
import { z } from 'zod';
export const ContactSchema = z.object({
  email: z.email('Enter a valid email'),
  message: z.string().trim().min(10, 'Write at least 10 characters'),
});
```

```tsx
// model/useContactAction.ts
import { useActionState } from 'react';
import { z } from 'zod';
import { ContactSchema } from '../domain/contactSchema';

type ContactState = { fieldErrors?: Record<string, string[] | undefined>; ok?: boolean };

export function useContactAction(send: (d: z.infer<typeof ContactSchema>) => Promise<void>) {
  return useActionState(async (_prev: ContactState, fd: FormData): Promise<ContactState> => {
    const parsed = ContactSchema.safeParse(Object.fromEntries(fd.entries()));
    if (!parsed.success) {
      return { fieldErrors: z.flattenError(parsed.error).fieldErrors };
    }
    await send(parsed.data);
    return { ok: true };
  }, {});
}
```
Output:
```text
Submitting invalid FormData returns flattened fieldErrors keyed by input name without throwing.
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Trusting client validation alone** | Any user can bypass client JS via DevTools or `curl`. | Re-validate every payload on the server using the shared `domain/` schema. |
| **Using `mode: "onChange"` for required fields** | Marks empty or partially typed fields invalid before the user finishes. | Use `mode: "onTouched"` with `reValidateMode: "onChange"`. |
| **Storing derived `errors` in `useState`** | Duplicates truth and drifts out of sync with form values. | Derive errors via Zod/RHF; store only touched/submitted metadata. |
| **Omitting `path` in `.refine()`** | Attaches cross-field errors to `root` instead of the target input. | Pass `path: ['confirmPassword']` in `.refine()`. |
| **Async validation without debounce/`AbortController`** | Floods APIs and lets slower earlier responses overwrite newer results. | Debounce 300–500 ms and abort previous requests on cleanup. |
| **Importing Zod schemas directly in `ui/`** | Violates layer boundaries and couples presentational tests to Zod. | Keep Zod in `domain/`, run validation in `model/`, pass `error?: string` to `ui/`. |

---

## 5. React Internals: Beneath the Abstraction

When `zodResolver` runs, RHF invokes `schema.safeParseAsync(values)` inside its internal validation pipeline, transforms Zod's `issues` array into RHF's `FieldErrors` tree, and schedules a state update only if the serialized error messages differ from the previous render. Under `mode: "onTouched"`, RHF tracks a `touchedFields` map; `onBlur` marks the field touched and triggers field-level validation, after which RHF's internal `onChange` handler checks `isTouched` or `isSubmitted` before re-running the resolver.

---

## 6. Performance, Bundling & React Compiler

- **Zod v4.6**: Features ~14x faster string parsing and `z.compile()` for hot-path schemas; `zod/mini` reduces client bundle footprint when tree-shaking matters.
- **Cheap sync before async**: Always short-circuit async checks when synchronous length/format rules fail.
- **React Compiler**: Memoizes `Field` error wrappers automatically when `error` is passed as a primitive `string | undefined`.

---

## 7. Accessibility (a11y) & Usability

- Pair `aria-invalid={Boolean(error)}` with `aria-describedby={error ? errorId : undefined}`.
- Announce new inline errors via `role="alert"` (or `aria-live="polite"` for async availability hints).
- Write actionable messages ("Use at least 8 characters") rather than generic ones ("Invalid").
- On failed submit, focus the first invalid field (RHF `shouldFocusError: true` does this by default).

---

## 8. Testing & Verification Patterns

```ts
import { describe, it, expect } from 'vitest';
import { SignupSchema } from './domain/signupSchema';

describe('SignupSchema (pure domain unit test)', () => {
  it('attaches password mismatch error to confirmPassword', () => {
    const res = SignupSchema.safeParse({
      email: 'ada@example.com',
      password: 'password123',
      confirmPassword: 'different',
      age: '21',
    });
    expect(res.success).toBe(false);
    if (!res.success) {
      expect(res.error.issues[0]?.path).toEqual(['confirmPassword']);
    }
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React / Ecosystem Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17 / Zod v3** | Manual `onSubmit` + `z.string().email()` + `error.flatten()`. | Standard SPA validation via `zodResolver`. |
| **React 18 / RHF v7** | `mode: "onTouched"` + `useId()` for SSR-safe `aria-describedby`. | Replace hardcoded IDs with `useId()`. |
| **React 19 / Zod v4.6** | `useActionState` native validation + Zod v4 `z.email()` & `z.flattenError()`. | Prefer `z.email()` and `z.flattenError(err)` in new `domain/` schemas. |

---

## 10. Security & Hardening

- **Server authority**: Client validation prevents accidental mistakes; server validation prevents malicious payloads.
- **Whitespace & empty strings**: Trim strings in `domain/` (`z.string().trim().min(1)`) so `"   "` does not bypass required checks.
- **Enumerate safely**: On auth forms, avoid leaking whether an email exists if account privacy is required.

---

## 11. Real-World Case Study

An enterprise onboarding form originally used `mode: "onChange"` across 14 fields. Users saw red "Required" and "Invalid email" errors after typing a single character, causing a 19% drop-off on mobile. Switching the RHF view-model to `mode: "onTouched"` with `reValidateMode: "onChange"` and moving cross-field rules into `domain/` Zod schemas cut abandonment by 11% while keeping instant error-clearing once a user fixed a typo.

---

## 12. Interview Q&A

<details>
<summary>1. What does "reward early, punish late" mean in form validation?</summary>

Wait until the user finishes interacting with a field (`onBlur`) or submits before showing an error ("punish late"), but once an error is visible, re-validate on every keystroke (`onChange`) so the error disappears the moment they fix it ("reward early"). RHF implements this with `mode: "onTouched"` and `reValidateMode: "onChange"`.
</details>

<details>
<summary>2. Why should you add `noValidate` to `<form>` when using RHF or Zod?</summary>

Without `noValidate`, the browser intercepts submission and renders inconsistent native validation popups before JavaScript runs. `noValidate` delegates validation display to your accessible `role="alert"` UI while keeping semantic input types (`type="email"`).
</details>

<details>
<summary>3. Why must async validation always be backed by server-side validation on submit?</summary>

Two users can check availability for the same username simultaneously and both see "Available" (TOCTOU race condition), or a user can bypass client JS entirely. The server must enforce uniqueness atomically on submit.
</details>

<details>
<summary>4. How do you attach a cross-field Zod error to a specific input?</summary>

Pass `path: ['targetField']` in `.refine()` or `ctx.addIssue({ ..., path: ['targetField'] })` in `.superRefine()`. Otherwise, the error attaches to the root object.
</details>

<details>
<summary>5. What is the difference between `z.input<typeof S>` and `z.output<typeof S>`?</summary>

When a schema uses `z.coerce.number()` or `.transform()`, the raw input type (`string | number`) differs from the parsed output type (`number`). `useForm<TInput, unknown, TOutput>` in RHF 7.93+ models both cleanly.
</details>

<details>
<summary>6. Why shouldn't you store validation errors in `useState` for hand-written forms?</summary>

Errors are derived from the current form values. Storing them separately creates synchronization bugs; instead, compute them from values and only store `touched` and `submitted` flags.
</details>

<details>
<summary>7. How do you prevent race conditions in debounced async field validation?</summary>

Pass an `AbortController.signal` to the API call and call `controller.abort()` in the effect cleanup (or cancel the previous timer), ensuring stale responses are discarded.
</details>

<details>
<summary>8. How do `aria-invalid` and `aria-describedby` work together?</summary>

`aria-invalid="true"` announces to screen readers that the input has an error, while `aria-describedby={errorId}` links the input to the error message element so the user hears *why* it is invalid when focusing the field.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Date Range Cross-Field Schema</summary>

Write a `domain/` Zod schema ensuring `endDate` is on or after `startDate`, attaching the error to `endDate`.

```ts
import { z } from 'zod';

export const DateRangeSchema = z
  .object({
    startDate: z.coerce.date(),
    endDate: z.coerce.date(),
  })
  .refine((d) => d.endDate >= d.startDate, {
    message: 'End date must be on or after start date',
    path: ['endDate'],
  });
```
</details>

<details>
<summary>Exercise 2 (Easy): Accessible Error Field Wrapper</summary>

Create a pure `ui/` `ValidatedInput` component that wires `aria-invalid` and `aria-describedby` using `useId()`.

```tsx
import { useId, type ComponentProps } from 'react';

export function ValidatedInput({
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
      <input
        ref={ref}
        id={id}
        aria-invalid={Boolean(error)}
        aria-describedby={error ? errId : undefined}
        {...props}
      />
      {error && <p id={errId} role="alert">{error}</p>}
    </div>
  );
}
```
</details>

<details>
<summary>Exercise 3 (Medium): RHF `onTouched` Mode with Password Confirmation</summary>

Wire `SignupSchema` into a `model/` hook using `mode: "onTouched"`.

```ts
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { z } from 'zod';

const PasswordSchema = z
  .object({ password: z.string().min(8, 'Min 8 chars'), confirm: z.string() })
  .refine((d) => d.password === d.confirm, { message: 'Must match', path: ['confirm'] });

export function usePasswordModel(onSave: (pw: string) => Promise<void>) {
  const form = useForm({
    resolver: zodResolver(PasswordSchema),
    mode: 'onTouched',
    defaultValues: { password: '', confirm: '' },
  });
  return {
    ...form,
    onSubmit: form.handleSubmit((data) => onSave(data.password)),
  };
}
```
</details>

<details>
<summary>Exercise 4 (Medium): `z.coerce.number()` with RHF Generics</summary>

Fix TypeScript mismatches when using `z.coerce.number()` with `zodResolver` by specifying `TInput` and `TOutput` generics on `useForm`.

```ts
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { z } from 'zod';

const QtySchema = z.object({ qty: z.coerce.number().int().min(1, 'At least 1') });
type QtyIn = z.input<typeof QtySchema>;
type QtyOut = z.output<typeof QtySchema>;

export function useQtyModel(onSubmit: (v: QtyOut) => void) {
  const { register, handleSubmit, formState: { errors } } = useForm<QtyIn, unknown, QtyOut>({
    resolver: zodResolver(QtySchema),
    defaultValues: { qty: '1' },
  });
  return { qtyProps: register('qty'), error: errors.qty?.message, onSubmit: handleSubmit(onSubmit) };
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Debounced Availability Check with Cancellation</summary>

Implement a `model/` hook that checks email availability after 400 ms and aborts stale requests.

```ts
import { useEffect, useState } from 'react';

export function useEmailAvailable(
  email: string,
  checkApi: (email: string, signal: AbortSignal) => Promise<boolean>
) {
  const [state, setState] = useState<'idle' | 'checking' | 'ok' | 'taken'>('idle');

  useEffect(() => {
    if (!email.includes('@')) {
      setState('idle');
      return;
    }
    const ac = new AbortController();
    setState('checking');
    const id = setTimeout(async () => {
      try {
        const free = await checkApi(email, ac.signal);
        setState(free ? 'ok' : 'taken');
      } catch (e) {
        if ((e as Error).name !== 'AbortError') setState('idle');
      }
    }, 400);
    return () => {
      clearTimeout(id);
      ac.abort();
    };
  }, [email, checkApi]);

  return state;
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Unit-Testing a Pure `domain/` Validation Rule</summary>

Write a Vitest suite verifying whitespace trimming and cross-field rules without rendering React.

```ts
import { describe, it, expect } from 'vitest';
import { z } from 'zod';

const InviteSchema = z.object({
  email: z.string().trim().pipe(z.email('Invalid email')),
  role: z.enum(['member', 'admin']),
});

describe('InviteSchema', () => {
  it('trims surrounding spaces before validating email', () => {
    const res = InviteSchema.safeParse({ email: '  ada@example.com  ', role: 'admin' });
    expect(res.success).toBe(true);
    if (res.success) expect(res.data.email).toBe('ada@example.com');
  });
});
```
</details>

---

**Navigation:** [← Previous: Controlled and Uncontrolled Inputs](./00-controlled-and-uncontrolled-inputs.md) | [Module Index](./README.md) | [Next: React Hook Form →](./02-react-hook-form.md)
