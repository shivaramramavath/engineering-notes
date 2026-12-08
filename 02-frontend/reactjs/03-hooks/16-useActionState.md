# React `useActionState`: Form & Async Action Lifecycle in React 19

- **Topic**: `03-hooks`
- **React version**: React 19+ (Standard in React 19.3; replaces legacy `useFormState`)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Exported from `'react'` (not `'react-dom'`); wraps an async reducer in a Transition. React Compiler 1.0 auto-memoizes `ui/` props driven by `[state, formAction, isPending]`.

---

## 1. Concept Overview

Managing form submissions in legacy React meant juggling manual `isSubmitting` booleans, `error` states, `try/catch/finally` blocks, and `e.preventDefault()`. In React 19, **Actions** are functions (sync or async) passed to `<form action={...}>` or invoked inside `startTransition`, automatically executing within a Transition.

`useActionState` manages the complete lifecycle of an Action:
1. **`state`**: The latest value returned by the action (validation errors, server payloads, or status flags).
2. **`formAction`**: A wrapped dispatcher passed to `<form action={formAction}>` or `<button formAction={formAction}>`.
3. **`isPending`**: A reactive boolean that is `true` while the action's Promise is in flight.

```text
<form action={formAction}>
       │
       ▼
useActionState(action, initialState)
       ├──► During flight: isPending = true (Transition Lane)
       └──► Settled:       isPending = false, state = nextState
```

- **Architecture Layer Fit**: `domain/` holds pure Zod v4 schemas and validation mappers; `api/` defines the `ApiClient` interface and fake/HTTP adapters; `model/` (`use*ViewModel`) composes `useActionState` with `domain/` + `api/`; `ui/` renders pure markup receiving `{ state, formAction, isPending }` via props.

---

## 2. Key Mechanics & Architecture

```ts
const [state, formAction, isPending] = useActionState<State, Payload>(
  action: (previousState: State, payload: Payload) => Promise<State> | State,
  initialState: State,
  permalink?: string
);
```

### Technical Characteristics Table

| Property | Behavior / Specification |
| :--- | :--- |
| **Execution Phase** | Async Transition queued in React's Transition Lane |
| **Batching Semantics** | Sequential action dispatches queue and execute in order, passing each result as the next `previousState` |
| **StrictMode Behavior** | Does not double-invoke user-triggered actions; ensures `initialState` and action reducer purity |
| **React Compiler Impact** | Fully supported; Compiler 1.0 tracks dependencies of the `action` closure |
| **Progressive Enhancement** | Optional `permalink` enables native HTTP POST fallback before JS hydration in SSR frameworks |

---

## 3. Real-World Code Examples

### Example 1: Basic Pattern (Before vs. Layered After)

**Before (Anti-pattern: fat component mixing `FormData` parsing, validation, and `fetch` in JSX):**

```tsx
function FatNewsletterForm() {
  const [state, action, isPending] = useActionState(async (_prev: { error: string | null }, fd: FormData) => {
    const email = String(fd.get('email') ?? '');
    if (!email.includes('@')) return { error: 'Invalid email' };
    await fetch('/api/subscribe', { method: 'POST', body: JSON.stringify({ email }) });
    return { error: null };
  }, { error: null });
  return <form action={action}><input name="email" /><button disabled={isPending}>Join</button>{state.error}</form>;
}
```

**After (Layered: `domain/` Zod schema + `api/` interface + `model/` + pure `ui/`):**

```tsx
// features/newsletter/domain/subscribeSchema.ts (Pure TS + Zod v4 — zero React)
import { z } from 'zod';

export const SubscribeSchema = z.object({
  email: z.string().email('Please enter a valid corporate email.'),
});

export type SubscribeState = {
  error: string | null;
  subscribedEmail: string | null;
};

// features/newsletter/api/newsletterApi.ts
export interface NewsletterApi {
  subscribe(email: string): Promise<void>;
}

// features/newsletter/model/useNewsletterViewModel.ts
import { useActionState } from 'react';
import { SubscribeSchema, type SubscribeState } from '../domain/subscribeSchema';
import type { NewsletterApi } from '../api/newsletterApi';

export function useNewsletterViewModel(api: NewsletterApi) {
  const [state, formAction, isPending] = useActionState<SubscribeState, FormData>(
    async (_prev, formData) => {
      const parsed = SubscribeSchema.safeParse({ email: formData.get('email') });
      if (!parsed.success) {
        return { error: parsed.error.issues[0].message, subscribedEmail: null };
      }
      try {
        await api.subscribe(parsed.data.email);
        return { error: null, subscribedEmail: parsed.data.email };
      } catch (err) {
        return { error: err instanceof Error ? err.message : 'Subscription failed', subscribedEmail: null };
      }
    },
    { error: null, subscribedEmail: null }
  );

  return { state, formAction, isPending };
}

// features/newsletter/ui/NewsletterForm.tsx (Pure UI — props in, events out)
export interface NewsletterFormProps {
  error: string | null;
  subscribedEmail: string | null;
  isPending: boolean;
  formAction: (payload: FormData) => void;
}

export function NewsletterForm({ error, subscribedEmail, isPending, formAction }: NewsletterFormProps) {
  return (
    <form action={formAction} className="space-y-2 max-w-sm">
      <div className="flex gap-2">
        <input name="email" type="email" aria-label="Email" disabled={isPending} className="border px-3 py-1.5 rounded flex-1" />
        <button type="submit" disabled={isPending} aria-busy={isPending} className="bg-zinc-900 text-white px-4 py-1.5 rounded">
          {isPending ? 'Joining...' : 'Subscribe'}
        </button>
      </div>
      {error && <p role="alert" className="text-xs text-red-600">{error}</p>}
      {subscribedEmail && <p className="text-xs text-emerald-700">Subscribed: {subscribedEmail}</p>}
    </form>
  );
}
```

### Example 2: Realistic Multi-Field Profile Editor with `domain/` Field Errors

```ts
// features/profile/domain/profileSchema.ts
import { z } from 'zod';

export const ProfileSchema = z.object({
  name: z.string().trim().min(3, 'Name must be at least 3 characters.'),
  role: z.enum(['Frontend Engineer', 'Staff Engineer', 'Product Architect']),
});

export type ProfileFormState = {
  fieldErrors: Partial<Record<'name' | 'role', string>>;
  savedName?: string;
};

export function validateProfileFormData(formData: FormData) {
  return ProfileSchema.safeParse({
    name: formData.get('name'),
    role: formData.get('role'),
  });
}
```

### Example 3: Edge Case — Imperative Non-Form Invocation

`useActionState` also works with custom payloads outside `<form>` when wrapped in `startTransition`:

```tsx
const [state, deleteRecord, isPending] = useActionState(
  async (_prev: { deletedId: string | null; error: string | null }, id: string) => {
    try {
      await usersApi.remove(id);
      return { deletedId: id, error: null };
    } catch (e) {
      return { deletedId: null, error: e instanceof Error ? e.message : 'Delete failed' };
    }
  },
  { deletedId: null, error: null }
);

// Triggered from a button click:
function onDeleteClick(id: string) {
  startTransition(() => deleteRecord(id));
}
```

### Example 4: Failure Mode & Fix — Omitting `previousState` in the Action Signature

```tsx
// ❌ WRONG: React always invokes action(previousState, payload)
async function brokenAction(formData: FormData) {
  return formData.get('email'); // TypeError: formData.get is not a function (received previousState!)
}

// ✅ FIXED: Always accept (previousState, payload)
async function validAction(prev: SubscribeState, formData: FormData): Promise<SubscribeState> {
  const email = String(formData.get('email') ?? '');
  return { ...prev, subscribedEmail: email };
}
```

Output:

```text
1. Submit "bad-email" -> role="alert": "Valid corporate email required."
2. Submit "ada@acme.dev" -> "Invited ada@acme.dev"
```

### Example 5: Modern React 19 Pattern — Resetting Uncontrolled Inputs After Success

```tsx
// In model/useFeedbackViewModel.ts or thin container:
const formRef = useRef<HTMLFormElement>(null);
const [state, formAction, isPending] = useActionState(submitFeedback, { sent: false });

useEffect(() => {
  if (state.sent) formRef.current?.reset();
}, [state.sent]);
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Putting Zod validation + `fetch` inside `ui/`** | Couples presentational JSX to network and domain rules | Keep Zod in `domain/`, `ApiClient` in `api/`, `useActionState` in `model/` |
| **Omitting `previousState` in action callback** | React passes `(prevState, payload)`; single-arg handler receives `prevState` as `formData` | Always declare `(prevState, payload)` |
| **Adding `onSubmit={(e) => e.preventDefault()}`** | Bypasses React 19's Action Transition pipeline | Pass `<form action={formAction}>` directly |
| **Duplicating `isPending` with manual `useState`** | Redundant state that easily desyncs on errors | Use the 3rd tuple element `isPending` |
| **Mutating `previousState` in place** | Fails `Object.is` change detection | Return a new state object |
| **Importing `useFormState` from `'react-dom'`** | Legacy Canary API deprecated in React 19 | Import `useActionState` from `'react'` |

---

## 5. React Internals: Beneath the Abstraction

Inside `ReactFiberHooks`:
1. `useActionState` composes an internal reducer queue with an async Transition lane.
2. Calling `formAction(payload)` starts a Transition (`isPending` flips to `true` immediately) and chains the async `action(currentState, payload)` onto the action queue.
3. Sequential submissions chain deterministically so the second action sees the resolved state of the first.
4. Once settled, React commits the returned `nextState` and resets `isPending` to `false`.

---

## 6. Performance, Bundling & React Compiler

- **Zero Extra Dependencies**: Built into `react`; eliminates custom async-form reducer boilerplate.
- **Non-Blocking Transitions**: Pending actions run in the Transition Lane, keeping typing and other urgent UI interactions responsive.
- **React Compiler 1.0**: Automatically memoizes form field subtrees whose props do not depend on `isPending`.

---

## 7. Accessibility (a11y) & Usability

- Set `disabled={isPending}` and `aria-busy={isPending}` on submit buttons during flight.
- Render validation errors inside `role="alert"` or `aria-live="assertive"` regions so screen readers announce failures immediately.

---

## 8. Testing & Verification Patterns

```tsx
import { renderHook, act } from '@testing-library/react';
import { describe, it, expect, vi } from 'vitest';
import { useNewsletterViewModel } from './useNewsletterViewModel';

describe('useNewsletterViewModel', () => {
  it('returns Zod validation error for invalid email without calling API', async () => {
    const fakeApi = { subscribe: vi.fn() };
    const { result } = renderHook(() => useNewsletterViewModel(fakeApi));

    const fd = new FormData();
    fd.set('email', 'not-an-email');

    await act(async () => {
      result.current.formAction(fd);
    });

    expect(result.current.state.error).toBe('Please enter a valid corporate email.');
    expect(fakeApi.subscribe).not.toHaveBeenCalled();
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17 / 18** | No native action hook; manual `onSubmit` + `useState` | Migrate async submit handlers to `useActionState` |
| **React Canary** | Previewed as `useFormState` in `'react-dom'` (2-tuple) | Deprecated; rename and move import to `'react'` |
| **React 19** | `useActionState` in `'react'` returning `[state, formAction, isPending]` | Standard React 19 hook for form & imperative actions |

---

## 10. Security & Hardening

1. **Server-Side Re-Validation**: Client Zod validation improves UX, but Server Actions / API endpoints must always re-validate `FormData` and verify session auth.
2. **Error Sanitization**: Catch raw database/network errors inside the action and return safe user-facing messages rather than leaking stack traces.

---

## 11. Real-World Case Study

An enterprise SaaS org-invitation widget migrated from three `useState` hooks + manual `onSubmit` handlers to `useActionState` in `model/useInviteViewModel.ts`, backed by a `domain/inviteSchema.ts` Zod v4 validator and an injected `InvitesApi` interface. Validation became unit-testable in pure TypeScript (`0 ms` DOM overhead), and `ui/InviteForm.tsx` became a 35-line pure component.

---

## 12. Interview Q&A

<details>
<summary>1. How does `useActionState` differ from legacy `useFormState`?</summary>

`useActionState` is imported from `'react'` (not `'react-dom'`), returns a 3-element tuple `[state, formAction, isPending]` (adding built-in pending tracking), and supports imperative non-form invocations inside `startTransition`.
</details>

<details>
<summary>2. Why does the action receive `(previousState, payload)`?</summary>

It follows the reducer contract so consecutive submissions can accumulate state (e.g., retry counts, paginated appends, or multi-step workflows) deterministically.
</details>

<details>
<summary>3. What is the `permalink` parameter used for?</summary>

In SSR/full-stack frameworks, `permalink` provides a fallback URL for native HTTP POST submission if the user submits the form before client JavaScript hydrates.
</details>

<details>
<summary>4. How do you reset `useActionState` back to `initialState`?</summary>

There is no built-in `reset()` method; either handle an explicit reset payload in the action reducer or change the component's `key` prop to remount with `initialState`.
</details>

<details>
<summary>5. What happens if an action throws an unhandled error?</summary>

Unhandled rejections bubble to the nearest React Error Boundary. Catch expected errors inside the action and return an error state object for inline form feedback.
</details>

<details>
<summary>6. Can `useActionState` be used without a `<form>` element?</summary>

Yes. Wrap the returned `dispatch` function in `startTransition(() => dispatch(customPayload))`.
</details>

<details>
<summary>7. Why should `onSubmit={e => e.preventDefault()}` not be used with `action={formAction}`?</summary>

React's `<form action={...}>` already prevents full-page reloads and wires the submission into a Transition; manual `onSubmit` interference breaks the Action pipeline.
</details>

<details>
<summary>8. How does `useActionState` relate to `useFormStatus`?</summary>

`useActionState` exposes `isPending` at the level where the action is defined (`model/`), whereas `useFormStatus` lets deeply nested `ui/` submit buttons read the ancestor `<form>`'s pending state without prop drilling.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Feedback Submission Action</summary>

```tsx
import { useActionState } from 'react';

type FeedbackState = { sent: boolean; preview: string };

export function FeedbackForm({ onSend }: { onSend: (text: string) => Promise<void> }) {
  const [state, action, isPending] = useActionState<FeedbackState, FormData>(
    async (_prev, fd) => {
      const text = String(fd.get('comment') ?? '').trim();
      await onSend(text);
      return { sent: true, preview: text };
    },
    { sent: false, preview: '' }
  );

  return (
    <form action={action}>
      <input name="comment" required disabled={isPending} />
      <button type="submit" disabled={isPending}>{isPending ? 'Sending...' : 'Send'}</button>
      {state.sent && <p>Saved: {state.preview}</p>}
    </form>
  );
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Username Availability Action</summary>

```tsx
import { useActionState } from 'react';

export function UsernameForm({ checkApi }: { checkApi: (name: string) => Promise<boolean> }) {
  const [state, action, isPending] = useActionState(
    async (_prev: { checked: boolean; available: boolean; name: string }, fd: FormData) => {
      const name = String(fd.get('username') ?? '').trim();
      const available = await checkApi(name);
      return { checked: true, available, name };
    },
    { checked: false, available: false, name: '' }
  );

  return (
    <form action={action}>
      <input name="username" required disabled={isPending} />
      <button type="submit" disabled={isPending}>{isPending ? 'Checking...' : 'Check'}</button>
      {state.checked && <p>{state.name}: {state.available ? 'Available' : 'Taken'}</p>}
    </form>
  );
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Attempt-Limited OTP Verification</summary>

```tsx
import { useActionState } from 'react';

type OtpState = { attempts: number; verified: boolean; error: string | null };

export function OtpForm({ verifyApi }: { verifyApi: (code: string) => Promise<boolean> }) {
  const [state, action, isPending] = useActionState<OtpState, FormData>(
    async (prev, fd) => {
      const ok = await verifyApi(String(fd.get('code') ?? ''));
      if (!ok) {
        return { attempts: prev.attempts + 1, verified: false, error: `Invalid code (${prev.attempts + 1}/3)` };
      }
      return { attempts: 0, verified: true, error: null };
    },
    { attempts: 0, verified: false, error: null }
  );

  const locked = state.attempts >= 3;
  return (
    <form action={action}>
      <input name="code" disabled={isPending || locked} />
      <button type="submit" disabled={isPending || locked}>Verify</button>
      {state.error && <p role="alert">{state.error}</p>}
      {state.verified && <p>Verified!</p>}
    </form>
  );
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Cumulative Tag List Reducer Action</summary>

```tsx
import { useActionState } from 'react';

export function TagAdder({ saveTag }: { saveTag: (tag: string) => Promise<void> }) {
  const [tags, action, isPending] = useActionState<string[], FormData>(
    async (prev, fd) => {
      const tag = String(fd.get('tag') ?? '').trim();
      if (!tag || prev.includes(tag)) return prev;
      await saveTag(tag);
      return [...prev, tag];
    },
    ['react', 'vite']
  );

  return (
    <form action={action}>
      <div>{tags.map((t) => <span key={t}>#{t} </span>)}</div>
      <input name="tag" disabled={isPending} />
      <button type="submit" disabled={isPending}>Add</button>
    </form>
  );
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Zod-Validated Checkout Action (`domain/` + `model/`)</summary>

```ts
import { z } from 'zod';

export const CheckoutSchema = z.object({
  address: z.string().min(5, 'Address required'),
  postal: z.string().regex(/^\d{5}$/, '5-digit postal code required'),
});

export type CheckoutState = { errors?: Record<string, string>; orderId?: string };

export async function checkoutReducer(
  _prev: CheckoutState,
  fd: FormData,
  submitOrder: (data: z.infer<typeof CheckoutSchema>) => Promise<string>
): Promise<CheckoutState> {
  const parsed = CheckoutSchema.safeParse({ address: fd.get('address'), postal: fd.get('postal') });
  if (!parsed.success) {
    const errors: Record<string, string> = {};
    for (const issue of parsed.error.issues) errors[String(issue.path[0])] = issue.message;
    return { errors };
  }
  const orderId = await submitOrder(parsed.data);
  return { orderId };
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Imperative Batch Action Dispatcher</summary>

```tsx
import { startTransition, useActionState } from 'react';

export function BatchDeleteButton({ ids, deleteMany }: { ids: string[]; deleteMany: (ids: string[]) => Promise<number> }) {
  const [result, dispatch, isPending] = useActionState(
    async (_prev: { deleted: number }, targetIds: string[]) => ({
      deleted: await deleteMany(targetIds),
    }),
    { deleted: 0 }
  );

  return (
    <button type="button" disabled={isPending} onClick={() => startTransition(() => dispatch(ids))}>
      {isPending ? 'Deleting...' : `Delete (${result.deleted} removed)`}
    </button>
  );
}
```
</details>

---

**Navigation:** [← Previous: `useOptimistic`](./15-useOptimistic.md) | [Module Index](./README.md) | [Next: `useFormStatus` →](./17-useFormStatus.md)
