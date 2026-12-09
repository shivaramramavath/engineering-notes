# React 19 Form Actions

- **Topic**: `06-forms`
- **React version**: React 19+
- **Tested with**: React 19.3, Zod 4.6, Vite 8.4, Vitest 5.1
- **Bundle / compiler notes**: Built-in `react` / `react-dom` capability (0 B external dependency); `<form action={fn}>` runs inside an async Transition, auto-resets uncontrolled inputs on success, and pairs with `useActionState` and `useFormStatus`.

---

## 1. Concept Overview

**React 19 Form Actions** let `<form action={fn}>` and `<button formAction={fn}>` accept async JavaScript functions directly — eliminating `e.preventDefault()`, manual `isSubmitting` flags, and imperative `form.reset()` calls for standard forms.

```text
User submits <form action={formAction}>
   │
   ▼
React starts async Transition
   ├── useFormStatus() -> pending = true
   ├── Constructs new FormData(form, submitter)
   └── Invokes action(prevState, formData)
          │
          ├── Success ──▶ Auto-resets uncontrolled inputs; updates state
          └── Error   ──▶ Preserves user input (return { errors } or Error Boundary)
```

In our layered architecture:
- **`domain/`**: Pure Zod schemas validating `FormData` via `z.coerce` and `z.flattenError()`.
- **`api/`**: `ApiClient` interface (or Server Action adapter).
- **`model/`**: `useActionState` view-model hook returning `{ formAction, isPending, fieldErrors, success }`.
- **`ui/`**: Pure `<form action={formAction}>` and `<SubmitButton />` (using `useFormStatus` or `isPending` prop) — zero Zod/API imports.

---

## 2. Key Mechanics & Architecture

### Core APIs
1. **`<form action={fn}>`**: Receives `FormData` automatically. Do **not** attach `onSubmit={(e) => e.preventDefault()}` — that cancels the browser submit event and prevents React from invoking `action`.
2. **`<button formAction={fn}>`**: Overrides the form's `action` for a specific button (e.g., `"Save Draft"` vs. `"Publish"`).
3. **`useActionState(actionFn, initialState)`** *(replaces Canary `useFormState`)*: Returns `[state, formAction, isPending]`.
4. **`useFormStatus()`** (from `react-dom`): Reads `{ pending, data, method, action }` from the **parent** `<form>` — must be called in a **child** component rendered *inside* `<form>`, never in the component that renders `<form>`.

### Technical Characteristics Table

| Characteristic | Behavior / Specification |
| :--- | :--- |
| **Execution Phase** | Async Transition Lane (non-blocking) |
| **Batching Semantics** | State updates inside `useActionState` commit atomically when the action resolves |
| **StrictMode Behavior** | Transitions are interruptible; keep action functions idempotent |
| **React Compiler Impact** | `useActionState` and `useFormStatus` are fully Compiler-compatible |

---

## 3. Real-World Code Examples

### Example 1: Basic `<form action>` with Automatic Reset

```tsx
export function QuickFeedbackForm({ onSend }: { onSend: (msg: string) => Promise<void> }) {
  async function sendAction(formData: FormData) {
    const msg = formData.get('message');
    if (typeof msg === 'string' && msg.trim()) {
      await onSend(msg.trim());
    }
  }

  return (
    <form action={sendAction}>
      <input name="message" defaultValue="" placeholder="Your feedback..." required />
      <button type="submit">Send</button>
    </form>
  );
}
```
Output:
```text
When sendAction resolves, React 19 automatically resets the uncontrolled "message" input to "".
```

### Example 2: Realistic Layered Form (`domain/` + `api/` + `model/` + `ui/`)

```ts
// domain/reviewSchema.ts
import { z } from 'zod';

export const ReviewSchema = z.object({
  rating: z.coerce.number().int().min(1, 'Min 1').max(5, 'Max 5'),
  comment: z.string().trim().min(5, 'At least 5 characters'),
});
export type ReviewPayload = z.output<typeof ReviewSchema>;
```

```ts
// model/useReviewActionViewModel.ts
import { useActionState } from 'react';
import { z } from 'zod';
import { ReviewSchema, type ReviewPayload } from '../domain/reviewSchema';

export interface ReviewActionState {
  fieldErrors?: Record<string, string[] | undefined>;
  values?: { rating: string; comment: string };
  success?: boolean;
}

export function useReviewActionViewModel(submitReview: (p: ReviewPayload) => Promise<void>) {
  const [state, formAction, isPending] = useActionState(
    async (_prev: ReviewActionState, formData: FormData): Promise<ReviewActionState> => {
      const raw = {
        rating: String(formData.get('rating') ?? '5'),
        comment: String(formData.get('comment') ?? ''),
      };
      const parsed = ReviewSchema.safeParse(raw);
      if (!parsed.success) {
        return { fieldErrors: z.flattenError(parsed.error).fieldErrors, values: raw };
      }
      await submitReview(parsed.data);
      return { success: true };
    },
    {}
  );

  return { state, formAction, isPending };
}
```

```tsx
// ui/ReviewFormView.tsx — Pure UI (zero Zod/API imports)
import { useFormStatus } from 'react-dom';

function SubmitBtn() {
  const { pending } = useFormStatus();
  return (
    <button type="submit" disabled={pending} aria-busy={pending}>
      {pending ? 'Submitting...' : 'Post Review'}
    </button>
  );
}

export interface ReviewFormViewProps {
  formAction: (payload: FormData) => void;
  ratingError?: string;
  commentError?: string;
  defaultRating?: string;
  defaultComment?: string;
  success?: boolean;
}

export function ReviewFormView(p: ReviewFormViewProps) {
  if (p.success) return <p role="status">Review submitted!</p>;

  return (
    <form action={p.formAction} noValidate>
      <label htmlFor="rating">Rating</label>
      <input id="rating" name="rating" type="number" defaultValue={p.defaultRating ?? '5'} />
      {p.ratingError && <p role="alert">{p.ratingError}</p>}

      <label htmlFor="comment">Comment</label>
      <textarea id="comment" name="comment" defaultValue={p.defaultComment ?? ''} />
      {p.commentError && <p role="alert">{p.commentError}</p>}

      <SubmitBtn />
    </form>
  );
}
```
Output:
```text
Invalid submission returns fieldErrors and echoes raw values in defaultValue so typed text isn't lost on reset.
```

### Example 3: Edge Case — Multi-Button `formAction` Overrides

```tsx
export function PostEditorView({
  saveDraftAction,
  publishAction,
}: {
  saveDraftAction: (fd: FormData) => Promise<void>;
  publishAction: (fd: FormData) => Promise<void>;
}) {
  return (
    <form action={saveDraftAction}>
      <input name="title" required />
      <button type="submit">Save Draft</button>
      <button type="submit" formAction={publishAction}>Publish</button>
    </form>
  );
}
```
Output:
```text
Clicking "Publish" invokes publishAction while still serializing all fields inside the parent <form>.
```

### Example 4: Failure Mode & Fix — Calling `e.preventDefault()` or `useFormStatus()` in Same Component

```tsx
// ❌ BAD: 1) e.preventDefault() blocks action; 2) useFormStatus() here is always pending: false
function BrokenForm({ action }: { action: (fd: FormData) => Promise<void> }) {
  const { pending } = useFormStatus(); // ❌ Not inside a child of <form>!
  return (
    <form action={action} onSubmit={(e) => e.preventDefault()}>
      <button disabled={pending}>Go</button>
    </form>
  );
}

// ✅ FIX: Remove onSubmit/preventDefault and call useFormStatus() inside a child component
function ChildSubmit() {
  const { pending } = useFormStatus();
  return <button type="submit" disabled={pending}>Go</button>;
}
```
Output:
```text
ChildSubmit accurately reads pending=true from the parent <form> context during the transition.
```

### Example 5: Modern React 19 — Optimistic List Add with `useOptimistic`

```tsx
import { useOptimistic } from 'react';

export function CommentThread({
  comments,
  addComment,
}: {
  comments: string[];
  addComment: (text: string) => Promise<void>;
}) {
  const [optimistic, pushOptimistic] = useOptimistic(comments, (prev, next: string) => [...prev, next]);

  async function action(fd: FormData) {
    const text = String(fd.get('text') ?? '').trim();
    if (!text) return;
    pushOptimistic(text);
    await addComment(text);
  }

  return (
    <div>
      <ul>{optimistic.map((c, i) => <li key={i}>{c}</li>)}</ul>
      <form action={action}>
        <input name="text" required />
        <button type="submit">Reply</button>
      </form>
    </div>
  );
}
```
Output:
```text
New comment renders instantaneously while addComment resolves in the transition, then settles with server state.
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Adding `onSubmit={e => e.preventDefault()}` with `action`** | Cancels the submit event before React dispatches the action. | Remove `onSubmit` and let `<form action={fn}>` handle it. |
| **Calling `useFormStatus()` in the same component as `<form>`** | `useFormStatus` reads Context from an ancestor `<form>`, not the current component's JSX. | Extract `<SubmitButton />` as a child component inside `<form>`. |
| **Using controlled `value` inputs with `<form action>`** | Bypasses automatic form reset and forces per-keystroke renders. | Use uncontrolled inputs (`defaultValue`, `name`). |
| **Forgetting `name` attributes** | `FormData` ignores unnamed inputs. | Always set unique `name` attributes on every field. |
| **Expecting `formData.get()` to return numbers/booleans** | `FormData` yields `string \| File \| null`. | Coerce in `domain/` with `z.coerce.number()` or `z.preprocess`. |
| **Throwing validation errors instead of returning state** | Unhandled rejections trigger Error Boundaries and lose form context. | Use `safeParse()` and return `{ fieldErrors }` from `useActionState`. |

---

## 5. React Internals: Beneath the Abstraction

`react-dom` attaches a delegated `submit` listener at the React root. When a `<form>` submits and either `form.action` or `event.submitter.formAction` is a JS function, React calls `event.preventDefault()`, constructs `new FormData(form, event.submitter)`, marks the `FormStatus` context `pending = true`, and executes the function inside an async Transition (`startTransition`). When the Transition settles without throwing, React calls `form.reset()` on uncontrolled elements.

---

## 6. Performance, Bundling & React Compiler

- **0 B form library**: Relies on native DOM `FormData` + React 19 Transitions.
- **Non-blocking UI**: Async actions run in the Transition Lane, keeping animations and typing responsive.
- **React Compiler**: Memoizes static form fields cleanly; `useActionState` state values are standard React state.

---

## 7. Accessibility (a11y) & Usability

- Preserves native `<form>` Enter-key submission and HTML semantics.
- Wire returned `fieldErrors` to `aria-invalid` and `aria-describedby` + `role="alert"`.
- Bind `disabled={pending}` and `aria-busy={pending}` on submit buttons to prevent double submits.

---

## 8. Testing & Verification Patterns

```tsx
import { render, screen, waitFor } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { describe, it, expect, vi } from 'vitest';
import { QuickFeedbackForm } from './QuickFeedbackForm';

describe('QuickFeedbackForm (React 19 action)', () => {
  it('submits FormData and auto-resets uncontrolled input', async () => {
    const user = userEvent.setup();
    const onSend = vi.fn(async () => {});
    render(<QuickFeedbackForm onSend={onSend} />);

    const input = screen.getByPlaceholderText('Your feedback...');
    await user.type(input, 'Great UX!');
    await user.click(screen.getByRole('button', { name: 'Send' }));

    await waitFor(() => expect(onSend).toHaveBeenCalledWith('Great UX!'));
    expect(input).toHaveValue('');
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17 / 18** | `<form action>` accepted URL strings only. | Required `onSubmit` + `e.preventDefault()` + manual `isSubmitting`. |
| **React Canary** | Introduced `useFormState` in `react-dom`. | Renamed to `useActionState` in `react` for React 19. |
| **React 19** | Stable `<form action={fn}>`, `formAction`, `useActionState`, `useFormStatus`, `useOptimistic`. | Replace `useFormState` with `useActionState` from `'react'`. |

---

## 10. Security & Hardening

- **Progressive enhancement**: In SSR frameworks (Next.js, React Router v8 Framework Mode), Server Actions fall back to native HTTP POST before JS hydrates.
- **Always re-validate on the server**: Client-side `useActionState` validation is UX only; the server must run the shared `domain/` Zod schema too.

---

## 11. Real-World Case Study

A content platform replaced 14 simple contact, comment, and feedback forms (previously built with manual `useState` + `fetch` + `e.preventDefault()`) with React 19 `useActionState` + `useFormStatus` and shared `domain/` Zod schemas. They removed 600+ lines of boilerplate state management and eliminated duplicate-submit race conditions on slow 3G connections.

---

## 12. Interview Q&A

<details>
<summary>1. How do React 19 Form Actions differ from `onSubmit` handlers?</summary>

`<form action={fn}>` automatically prevents full-page reload, builds `FormData`, runs `fn` inside an async Transition, exposes pending state via `useFormStatus` / `useActionState`, and auto-resets uncontrolled inputs upon success.
</details>

<details>
<summary>2. Why must `useFormStatus()` be called inside a child component of `<form>`?</summary>

`useFormStatus()` reads React's internal Form Context from the nearest **ancestor** `<form>`. Calling it in the same component that renders `<form>` looks above that `<form>` and always returns `pending: false`.
</details>

<details>
<summary>3. What is the difference between `useFormState` and `useActionState`?</summary>

`useFormState` was the experimental React Canary hook in `react-dom`. In React 19 GA, it was finalized as `useActionState` imported from `'react'` and also returns `isPending` as its third tuple element.
</details>

<details>
<summary>4. What happens if you put `onSubmit={(e) => e.preventDefault()}` on a `<form action={fn}>`?</summary>

Calling `e.preventDefault()` cancels the submit event before React's action dispatcher runs, so `fn` is never invoked.
</details>

<details>
<summary>5. How do you preserve user-typed values if `useActionState` returns validation errors?</summary>

Because React may reset uncontrolled inputs on action completion, return the raw submitted values alongside `fieldErrors` from `useActionState` and pass them as `defaultValue={state.values?.comment}` (or pair with `key` only when resetting).
</details>

<details>
<summary>6. When should you use React 19 Form Actions vs. React Hook Form?</summary>

Use React 19 Form Actions for standard, server-centric forms and progressive enhancement. Use React Hook Form (or TanStack Form) for complex client-heavy forms with `useFieldArray`, `mode: "onTouched"` blur validation, or multi-step client wizards.
</details>

<details>
<summary>7. How do you extract multi-select checkboxes or multiple files from `FormData`?</summary>

Use `formData.getAll('fieldName')`, which returns `FormDataEntryValue[]` instead of just the first entry returned by `formData.get()`.
</details>

<details>
<summary>8. How does `<button formAction={fn}>` work?</summary>

It overrides the parent `<form action>` for that specific submit button, letting one form support distinct actions like "Save Draft" and "Publish" while serializing the same inputs.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Native Action Bug Report Form</summary>

Create an uncontrolled bug report `<form action={fn}>` with `title` and `severity`.

```tsx
export function BugReportForm({ onReport }: { onReport: (title: string, sev: string) => Promise<void> }) {
  async function action(fd: FormData) {
    await onReport(String(fd.get('title') ?? ''), String(fd.get('severity') ?? 'low'));
  }

  return (
    <form action={action}>
      <input name="title" required placeholder="Bug title" />
      <select name="severity" defaultValue="low">
        <option value="low">Low</option>
        <option value="high">High</option>
      </select>
      <button type="submit">Submit Bug</button>
    </form>
  );
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Child `SubmitButton` with `useFormStatus`</summary>

Build a reusable `ui/ActionSubmitButton.tsx` that disables itself while its parent `<form>` is pending.

```tsx
import { useFormStatus } from 'react-dom';

export function ActionSubmitButton({ idleLabel, pendingLabel }: { idleLabel: string; pendingLabel: string }) {
  const { pending } = useFormStatus();
  return (
    <button type="submit" disabled={pending} aria-busy={pending}>
      {pending ? pendingLabel : idleLabel}
    </button>
  );
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Dual `formAction` Draft/Publish Form</summary>

Wire two submit buttons on one form using `action` and `formAction`.

```tsx
export function ArticleForm({
  onDraft,
  onPublish,
}: {
  onDraft: (title: string) => Promise<void>;
  onPublish: (title: string) => Promise<void>;
}) {
  return (
    <form action={async (fd) => onDraft(String(fd.get('title') ?? ''))}>
      <input name="title" required />
      <button type="submit">Save Draft</button>
      <button type="submit" formAction={async (fd) => onPublish(String(fd.get('title') ?? ''))}>
        Publish
      </button>
    </form>
  );
}
```
</details>

<details>
<summary>Exercise 4 (Medium): `useActionState` with `domain/` Zod Validation</summary>

Validate `email` with Zod `safeParse` and return `z.flattenError(err).fieldErrors`.

```ts
import { useActionState } from 'react';
import { z } from 'zod';

const SubscribeSchema = z.object({ email: z.email('Invalid email') });

export function useSubscribeAction(subscribe: (email: string) => Promise<void>) {
  return useActionState(
    async (_prev: { error?: string; ok?: boolean }, fd: FormData) => {
      const parsed = SubscribeSchema.safeParse({ email: fd.get('email') });
      if (!parsed.success) {
        return { error: z.flattenError(parsed.error).fieldErrors.email?.[0] };
      }
      await subscribe(parsed.data.email);
      return { ok: true };
    },
    {}
  );
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Extracting Multi-Checkbox Permissions with `getAll`</summary>

Handle multiple checkboxes sharing `name="perms"` inside a Form Action.

```tsx
export function PermissionsForm({ onSave }: { onSave: (perms: string[]) => Promise<void> }) {
  async function action(fd: FormData) {
    const perms = fd.getAll('perms').filter((v): v is string => typeof v === 'string');
    await onSave(perms);
  }

  return (
    <form action={action}>
      <label><input type="checkbox" name="perms" value="READ" /> Read</label>
      <label><input type="checkbox" name="perms" value="WRITE" /> Write</label>
      <button type="submit">Save</button>
    </form>
  );
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Optimistic Todo Add with `useOptimistic`</summary>

Combine `<form action>` with `useOptimistic` so new items appear instantly.

```tsx
import { useOptimistic } from 'react';

export function OptimisticTodos({
  todos,
  createTodo,
}: {
  todos: string[];
  createTodo: (text: string) => Promise<void>;
}) {
  const [list, addOptimistic] = useOptimistic(todos, (state, item: string) => [...state, item]);

  return (
    <>
      <ul>{list.map((t, i) => <li key={i}>{t}</li>)}</ul>
      <form
        action={async (fd) => {
          const text = String(fd.get('todo') ?? '').trim();
          if (!text) return;
          addOptimistic(text);
          await createTodo(text);
        }}
      >
        <input name="todo" required />
        <button type="submit">Add</button>
      </form>
    </>
  );
}
```
</details>

---

**Navigation:** [← Previous: File Upload and Custom Inputs](./06-file-upload.md) | [Module Index](./README.md) | [Next: TanStack Form Overview →](./08-tanstack-form-overview.md)
