# React `useFormStatus`: Contextual Form Status in `ui/` Without Prop Drilling

- **Topic**: `03-hooks`
- **React version**: React 19+ (Standard in React 19.3)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Exported from `'react-dom'` (not `'react'`); reads implicit Context from the nearest ancestor `<form>`. React Compiler 1.0 preserves context subscriptions while auto-memoizing sibling static JSX.

---

## 1. Concept Overview

Submit buttons, fieldsets, and progress indicators inside a `<form>` need to know when the form is actively submitting so they can disable controls, show spinners, and set `aria-busy="true"`. Before React 19, sharing `isSubmitting` with deeply nested design-system buttons required prop drilling through every intermediate layout wrapper.

`useFormStatus` (from `'react-dom'`) eliminates prop drilling by letting any descendant component of a `<form>` subscribe directly to that form's submission status:

```text
<form action={formAction}>           ◄── model/ provides formAction
  <Card>
    <Fieldset>
      <SubmitButton />               ◄── shared/ui/ calls useFormStatus() -> { pending, data, method, action }
    </Fieldset>
  </Card>
</form>
```

- **Architecture Layer Fit**: Because `useFormStatus` is a pure DOM-rendering primitive with zero business logic or network coupling, it belongs in **`shared/ui/`** (e.g., `SubmitButton`, `FormFieldset`) or feature **`ui/`** components. Meanwhile, the `<form action={formAction}>` logic stays in **`model/`** (`useActionState`) + **`api/`** + **`domain/`**.

---

## 2. Key Mechanics & Architecture

```ts
import { useFormStatus } from 'react-dom';

const { pending, data, method, action } = useFormStatus();
```

| Returned Field | Type | Description |
| :--- | :--- | :--- |
| **`pending`** | `boolean` | `true` while the ancestor `<form>` action is in flight; `false` otherwise |
| **`data`** | `FormData \| null` | Snapshot of the submitted `FormData` while pending; `null` when idle |
| **`method`** | `'get' \| 'post' \| null` | HTTP method of the ancestor `<form>` (defaults to `'get'`) |
| **`action`** | `((fd: FormData) => void \| Promise<void>) \| string \| null` | Reference to the action passed to `<form action={...}>` |

### Technical Characteristics Table

| Property | Behavior / Specification |
| :--- | :--- |
| **Execution Phase** | Synchronous render-phase subscription to React DOM's internal `FormContext` |
| **Batching Semantics** | Updates in the Transition Lane when the parent form's Action starts and settles |
| **StrictMode Behavior** | Pure context read; no side effects on double-render |
| **React Compiler Impact** | Only components calling `useFormStatus` re-render on `pending` transitions |
| **Ancestor Requirement** | Must be called in a **child** component rendered inside `<form>`, never in the `<form>` owner itself |

---

## 3. Real-World Code Examples

### Example 1: Basic Pattern — Design System `SubmitButton` in `shared/ui/`

```tsx
// shared/ui/SubmitButton.tsx (Pure UI primitive)
import { useFormStatus } from 'react-dom';

export interface SubmitButtonProps {
  label?: string;
  pendingLabel?: string;
}

export function SubmitButton({ label = 'Submit', pendingLabel = 'Saving...' }: SubmitButtonProps) {
  const { pending } = useFormStatus();

  return (
    <button
      type="submit"
      disabled={pending}
      aria-busy={pending}
      className="px-4 py-2 rounded text-sm font-medium bg-indigo-600 text-white disabled:opacity-50"
    >
      {pending ? pendingLabel : label}
    </button>
  );
}
```

### Example 2: Realistic Layered Form (`api/` + `model/` + `ui/`)

```tsx
// features/contact/api/contactApi.ts
export interface ContactApi {
  sendMessage(message: string): Promise<void>;
}

// features/contact/model/useContactViewModel.ts
import { useActionState } from 'react';
import type { ContactApi } from '../api/contactApi';

export function useContactViewModel(api: ContactApi) {
  const [state, formAction] = useActionState(
    async (_prev: { sent: boolean; error: string | null }, fd: FormData) => {
      const msg = String(fd.get('message') ?? '').trim();
      if (msg.length < 5) return { sent: false, error: 'Message must be at least 5 characters.' };
      await api.sendMessage(msg);
      return { sent: true, error: null };
    },
    { sent: false, error: null }
  );

  return { state, formAction };
}

// features/contact/ui/ContactForm.tsx (Pure UI — zero api/ or model/ imports)
import { SubmitButton } from '../../../shared/ui/SubmitButton';

export interface ContactFormProps {
  sent: boolean;
  error: string | null;
  formAction: (fd: FormData) => void;
}

export function ContactForm({ sent, error, formAction }: ContactFormProps) {
  return (
    <form action={formAction} className="space-y-3 max-w-sm">
      <textarea name="message" aria-label="Message" required className="w-full border p-2 rounded" />
      <SubmitButton label="Send Message" pendingLabel="Sending..." />
      {error && <p role="alert" className="text-xs text-red-600">{error}</p>}
      {sent && <p className="text-xs text-emerald-700">Message delivered.</p>}
    </form>
  );
}
```

### Example 3: Edge Case — Reading `data` for Live Optimistic Preview & Locking a `<fieldset>`

```tsx
import type { ReactNode } from 'react';
import { useFormStatus } from 'react-dom';

export function FormFieldset({ legend, children }: { legend: string; children: ReactNode }) {
  const { pending } = useFormStatus();
  return (
    <fieldset disabled={pending} className="border p-4 rounded disabled:opacity-60">
      <legend className="text-xs font-semibold px-1">{legend}</legend>
      {children}
    </fieldset>
  );
}

export function PendingUploadBanner() {
  const { pending, data } = useFormStatus();
  if (!pending || !data) return null;

  const fileName = (data.get('document') as File | null)?.name ?? 'Document';
  return (
    <p role="status" className="text-xs text-amber-800 bg-amber-50 p-2 rounded mt-2">
      Uploading {fileName}...
    </p>
  );
}
```

### Example 4: Failure Mode & Fix — Calling `useFormStatus` in the `<form>` Owner Component

```tsx
// ❌ WRONG: Calling useFormStatus in the component that renders <form>
function BrokenForm({ onSubmit }: { onSubmit: (fd: FormData) => Promise<void> }) {
  const { pending } = useFormStatus(); // ALWAYS false! No ancestor <form> above this component!
  return (
    <form action={onSubmit}>
      <button type="submit" disabled={pending}>{pending ? 'Saving...' : 'Save'}</button>
    </form>
  );
}

// ✅ FIXED: Move useFormStatus into a child component rendered inside <form>
function ChildSubmitButton() {
  const { pending } = useFormStatus();
  return <button type="submit" disabled={pending}>{pending ? 'Saving...' : 'Save'}</button>;
}

function FixedForm({ onSubmit }: { onSubmit: (fd: FormData) => Promise<void> }) {
  return (
    <form action={onSubmit}>
      <ChildSubmitButton />
    </form>
  );
}
```

Output:

```text
1. Initial: button text="Save", enabled=true
2. During submit: button text="Saving...", disabled=true, aria-busy="true"
3. After resolve: button text="Save", enabled=true
```

### Example 5: Modern React 19 Pattern — Polymorphic `<Button>` with Optional Form Awareness

```tsx
import type { ButtonHTMLAttributes, ReactNode } from 'react';
import { useFormStatus } from 'react-dom';

export interface ButtonProps extends ButtonHTMLAttributes<HTMLButtonElement> {
  children: ReactNode;
  pendingText?: string;
}

export function Button({ type = 'button', disabled, children, pendingText = 'Processing...', ...rest }: ButtonProps) {
  const { pending } = useFormStatus();
  const isFormPending = type === 'submit' && pending;

  return (
    <button
      {...rest}
      type={type}
      disabled={disabled || isFormPending}
      aria-busy={isFormPending}
    >
      {isFormPending ? pendingText : children}
    </button>
  );
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Calling `useFormStatus` in the `<form>` owner component** | Reads *ancestor* `<form>` context; cannot see the `<form>` in its own JSX | Extract `<SubmitButton />` into a child component |
| **Importing `useFormStatus` from `'react'`** | Form DOM context lives in `'react-dom'` | `import { useFormStatus } from 'react-dom'` |
| **Using `onSubmit={(e) => e.preventDefault()}`** | Bypasses React 19 Action pipeline, so `pending` stays `false` | Use `<form action={...}>` without `e.preventDefault()` |
| **Calling `useFormStatus` outside any `<form>`** | Always returns idle defaults `{ pending: false, data: null, method: null, action: null }` | Use `useTransition` or `useActionState`'s `isPending` for non-form triggers |
| **Rendering `data.get(...)` via `dangerouslySetInnerHTML`** | Raw user input in `FormData` creates an XSS vector | Render `FormData` strings as plain JSX text nodes |
| **Omitting `aria-busy={pending}` on submit buttons** | Screen readers do not announce background submission state | Always pair `disabled={pending}` with `aria-busy={pending}` |

---

## 5. React Internals: Beneath the Abstraction

Inside `react-dom`:
1. Every `<form action={fn}>` renders an internal `FormContext` provider around its children.
2. On submission, React intercepts the DOM submit event, prevents full-page navigation, constructs `new FormData(form)`, and starts an Action Transition.
3. `FormContext` updates to `{ pending: true, data, method, action }`, re-rendering only descendants that subscribe via `useFormStatus()`.
4. When the Action Promise settles, `FormContext` resets to `{ pending: false, data: null, method: null, action: null }`.

---

## 6. Performance, Bundling & React Compiler

- **Zero Extra Bundle Cost**: Built into `react-dom`.
- **Targeted Re-renders**: Static form labels and inputs that do not call `useFormStatus` do not re-render when `pending` toggles.
- **React Compiler 1.0**: Preserves `FormContext` subscriptions while auto-memoizing sibling JSX elements.

---

## 7. Accessibility (a11y) & Usability

- Pair `disabled={pending}` with `aria-busy={pending}` so assistive technologies announce submission progress.
- For keyboard-heavy flows where disabling a button abruptly shifts focus, consider `aria-disabled={pending}` paired with an early return in click/submit handling, plus an `aria-live="polite"` status message.

---

## 8. Testing & Verification Patterns

```tsx
import { render, screen, act, waitFor } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { describe, it, expect } from 'vitest';
import { SubmitButton } from './SubmitButton';

describe('SubmitButton (useFormStatus)', () => {
  it('disables and shows pending label while ancestor form action runs', async () => {
    const user = userEvent.setup();
    let resolve!: () => void;

    render(
      <form action={() => new Promise<void>((r) => { resolve = r; })}>
        <SubmitButton label="Save" pendingLabel="Saving..." />
      </form>
    );

    await user.click(screen.getByRole('button', { name: 'Save' }));
    expect(screen.getByRole('button')).toHaveTextContent('Saving...');
    expect(screen.getByRole('button')).toBeDisabled();

    await act(async () => resolve());
    await waitFor(() => expect(screen.getByRole('button')).toBeEnabled());
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17 / 18** | Did not exist; required `isSubmitting` props or custom Form Context | Replace prop-drilled `isLoading` props on submit buttons with `useFormStatus` |
| **React Canary** | Previewed in `'react-dom'` | Stabilized with identical API in React 19 |
| **React 19** | Standard stable hook in `'react-dom'` | Pair with `useActionState` in `model/` and pure `SubmitButton` in `ui/` |

---

## 10. Security & Hardening

1. **Prevent Duplicate Submissions**: Disable submit buttons (`disabled={pending}`) during flight to reduce accidental double-charges or duplicate writes.
2. **Safe Preview Rendering**: Render `data.get(...)` values as escaped JSX text—never inject into HTML or URLs without validation.

---

## 11. Real-World Case Study

A design-system team supporting 30+ product squads eliminated `isSubmitting` prop drilling across nested `<Card>` and `<FormSection>` wrappers by embedding `useFormStatus()` inside `shared/ui/SubmitButton.tsx` (`type="submit"`). Product teams kept all Zod schemas in `domain/` and `useActionState` in `model/`, while `ui/` forms dropped 3–4 boilerplate props per screen.

---

## 12. Interview Q&A

<details>
<summary>1. Why does calling `useFormStatus` in the component that renders `<form>` always return `pending: false`?</summary>

`useFormStatus` reads an internal React Context provided by `<form>` to its **descendants**. The component rendering `<form>` sits *above* that provider in the tree, so it cannot read its own form's status.
</details>

<details>
<summary>2. Which package exports `useFormStatus` and why?</summary>

`'react-dom'`, because `<form>` elements and `FormData` submission semantics belong to the DOM renderer rather than core `'react'`.
</details>

<details>
<summary>3. What 4 fields does `useFormStatus()` return?</summary>

`{ pending, data, method, action }`—where `data` is the submitted `FormData` while `pending` is `true`, and `null` otherwise.
</details>

<details>
<summary>4. How does `useFormStatus` behave when multiple `<form>` elements exist on a page?</summary>

Each call binds to its **nearest ancestor `<form>`** in the React tree, isolating sibling or nested forms cleanly.
</details>

<details>
<summary>5. Does `useFormStatus` work with `<button formAction={...}>`?</summary>

Yes. When a button overrides the form's action via `formAction`, `useFormStatus` tracks that action's pending state and exposes it to all descendants of the `<form>`.
</details>

<details>
<summary>6. How do `useActionState`'s `isPending` and `useFormStatus`'s `pending` complement each other?</summary>

`useActionState` exposes `isPending` at the `model/` hook level where the action is defined, while `useFormStatus` exposes `pending` to deeply nested `ui/` controls without prop drilling.
</details>

<details>
<summary>7. Can `useFormStatus` be used in React Server Components (RSC)?</summary>

No. It reads client-side form submission state, so components calling `useFormStatus` must be Client Components (`'use client'`).
</details>

<details>
<summary>8. Why doesn't `useFormStatus` update if you use `onSubmit={(e) => e.preventDefault()}`?</summary>

Manual `onSubmit` handlers bypass React 19's `<form action={...}>` Transition pipeline, so `FormContext` is never transitioned into the pending state.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Form-Level Indeterminate Progress Bar</summary>

```tsx
import { useFormStatus } from 'react-dom';

export function FormProgressBar() {
  const { pending } = useFormStatus();
  if (!pending) return null;

  return (
    <div role="progressbar" aria-label="Submitting form" className="w-full h-1 bg-zinc-200 overflow-hidden rounded">
      <div className="h-full w-1/3 bg-indigo-600 animate-pulse" />
    </div>
  );
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Auto-Disabling Input Primitive</summary>

```tsx
import type { InputHTMLAttributes } from 'react';
import { useFormStatus } from 'react-dom';

export function FormInput({ disabled, ...props }: InputHTMLAttributes<HTMLInputElement>) {
  const { pending } = useFormStatus();
  return <input {...props} disabled={disabled || pending} className="border p-2 rounded text-sm w-full" />;
}
```
</details>

<details>
<summary>Exercise 3 (Medium): In-Flight Payload Previewer</summary>

```tsx
import { useFormStatus } from 'react-dom';

export function PendingPayloadSummary() {
  const { pending, data } = useFormStatus();
  if (!pending || !data) return null;

  const entries = Array.from(data.entries()).map(([k, v]) => [k, typeof v === 'string' ? v : v.name] as const);
  return (
    <div className="p-2 bg-zinc-100 rounded text-xs font-mono">
      {entries.map(([k, v]) => <div key={k}>{k}: {v}</div>)}
    </div>
  );
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Multi-Button `formAction` Aware Control</summary>

```tsx
import { useFormStatus } from 'react-dom';

export function DualActionSubmit({ draftAction }: { draftAction: (fd: FormData) => void | Promise<void> }) {
  const { pending, action } = useFormStatus();
  const savingDraft = pending && action === draftAction;

  return (
    <div className="flex gap-2">
      <button type="submit" disabled={pending}>Publish</button>
      <button type="submit" formAction={draftAction} disabled={pending}>
        {savingDraft ? 'Saving Draft...' : 'Save Draft'}
      </button>
    </div>
  );
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Isolated Sibling Forms Dashboard</summary>

```tsx
import { useFormStatus } from 'react-dom';

function StatusButton({ name }: { name: string }) {
  const { pending } = useFormStatus();
  return <button type="submit" disabled={pending}>{name}: {pending ? 'Busy' : 'Idle'}</button>;
}

export function DualForms({ onAlpha, onBeta }: { onAlpha: () => Promise<void>; onBeta: () => Promise<void> }) {
  return (
    <div className="flex gap-4">
      <form action={onAlpha}><StatusButton name="Alpha" /></form>
      <form action={onBeta}><StatusButton name="Beta" /></form>
    </div>
  );
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Accessible Live Submission Announcer</summary>

```tsx
import { useEffect, useRef, useState } from 'react';
import { useFormStatus } from 'react-dom';

export function FormStatusAnnouncer() {
  const { pending } = useFormStatus();
  const wasPending = useRef(false);
  const [message, setMessage] = useState('');

  useEffect(() => {
    if (pending) {
      wasPending.current = true;
      setMessage('Submitting form, please wait.');
    } else if (wasPending.current) {
      wasPending.current = false;
      setMessage('Form submission finished.');
    }
  }, [pending]);

  return <div role="status" aria-live="polite" className="sr-only">{message}</div>;
}
```
</details>

---

**Navigation:** [← Previous: `useActionState`](./16-useActionState.md) | [Module Index](./README.md) | [Next: `use()` →](./18-use-hook.md)
