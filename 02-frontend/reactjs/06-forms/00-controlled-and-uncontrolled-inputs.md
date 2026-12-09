# Controlled and Uncontrolled Inputs

- **Topic**: `06-forms`
- **React version**: React 19+
- **Tested with**: React 19.3, React Hook Form 7.93, Zod 4.6, Vite 8.4, Vitest 5.1
- **Bundle / compiler notes**: Native `<input>` + `FormData` adds 0 B; React Hook Form adds ~9 kB gzipped and uses uncontrolled refs with Proxy-based `formState` subscriptions. `watch()` triggers `react-hooks/incompatible-library` under React Compiler 1.0 (prefer `useWatch`).

---

## 1. Concept Overview

React gives you two mental models for form inputs:
- **Controlled**: React state is the single source of truth (`value` + `onChange`). Every keystroke updates React state and re-renders the owning component.
- **Uncontrolled**: The DOM element owns its current value (`defaultValue` / `defaultChecked`). You read values on demand via `FormData` or a `ref`.

Form libraries such as **React Hook Form (RHF)** are built on the **uncontrolled** model: inputs register via `ref` so typing never re-renders the whole form, while targeted subscriptions (`useWatch`, `formState` Proxy) re-render only the tiny slices that actually care.

```text
Controlled:    User types -> onChange -> setState -> Re-render tree -> DOM value updated
Uncontrolled:  User types -> DOM mutates internally (0 React renders) -> Read on submit via FormData/ref
RHF Hybrid:    User types -> DOM mutates via ref -> Proxy/useWatch notifies ONLY subscribed readers
```

In our layered architecture:
- **`domain/`**: Pure TypeScript types & Zod schemas (zero React).
- **`model/`**: View-model hooks (`useForm`, `useWatch`, or controlled `useState`) returning plain input props and event handlers.
- **`ui/`**: Presentational `<TextField />` and `<form>` components receiving `{ value, onChange }` or `{ defaultValue, ref, name }` as plain props — never importing `react-hook-form` or `zod`.

---

## 2. Key Mechanics & Architecture

### Controlled vs. Uncontrolled vs. RHF Subscriptions

1. **Controlled inputs** pass `value` + `onChange`. Omitting `onChange` creates a read-only input; starting with `value={undefined}` and switching to a string triggers React's controlled/uncontrolled mode-switch warning.
2. **Uncontrolled inputs** pass `defaultValue` (or `defaultChecked` for checkboxes/radios) and a `name` attribute. Resetting uses `form.reset()` or changing a `key` prop; React 19 `<form action={fn}>` resets uncontrolled inputs automatically on action success.
3. **File inputs (`<input type="file">`)** are **always uncontrolled** for browser security reasons — JavaScript can clear `input.value = ""` but cannot set a file path.
4. **RHF uncontrolled mental model**: `register("email")` returns `{ name, ref, onChange, onBlur }`. RHF attaches the DOM `ref`, reads values directly from the DOM, and tracks `formState` through an ES6 `Proxy` so only accessed properties (`errors`, `isSubmitting`) trigger re-renders.

### Technical Characteristics Table

| Characteristic | Controlled (`useState`) | Uncontrolled (`FormData` / `ref`) | RHF (`register` + `useWatch`) |
| :--- | :--- | :--- | :--- |
| **Execution Phase** | Render + commit on every keystroke | DOM mutation; read in submit/event | DOM mutation; commit only on subscribed `formState`/`useWatch` |
| **Batching Semantics** | `setState` batched per event tick | No React state updates while typing | Subscriptions batched per validation/dirty change |
| **StrictMode Behavior** | Double-invokes render/updater | Double-mounts DOM; `defaultValue` preserved | Ref callback re-runs cleanly; `defaultValues` kept |
| **React Compiler Impact** | Auto-memoizes sibling JSX | Zero re-renders to memoize | `watch()` warns (`incompatible-library`); `useWatch` is safe |

---

## 3. Real-World Code Examples

### Example 1: Basic Controlled Input (Live Masking)

```tsx
import { useState } from 'react';

export function CouponInput() {
  const [code, setCode] = useState('');

  return (
    <label>
      Promo Code
      <input
        value={code}
        onChange={(e) => setCode(e.target.value.toUpperCase().replace(/[^A-Z0-9]/g, ''))}
        maxLength={8}
      />
      <span>{code.length}/8</span>
    </label>
  );
}
```
Output:
```text
Typing "ab-12" renders "AB12" immediately and updates the counter "4/8" on every keystroke.
```

### Example 2: Realistic Layered Form (`domain/` + `model/` + `ui/`) with Uncontrolled `FormData`

```ts
// domain/signup.ts — Pure TS + Zod (no React)
import { z } from 'zod';

export const SignupSchema = z.object({
  email: z.email('Enter a valid email'),
  plan: z.enum(['free', 'pro']),
});
export type SignupPayload = z.infer<typeof SignupSchema>;
```

```tsx
// ui/SignupFormView.tsx — Pure presentational UI (zero RHF/Zod imports)
import type { FormEvent } from 'react';

export interface SignupFormViewProps {
  error?: string;
  onSubmit: (e: FormEvent<HTMLFormElement>) => void;
}

export function SignupFormView({ error, onSubmit }: SignupFormViewProps) {
  return (
    <form onSubmit={onSubmit} noValidate>
      <label htmlFor="signup-email">Email</label>
      <input id="signup-email" name="email" type="email" defaultValue="" required />
      <label htmlFor="signup-plan">Plan</label>
      <select id="signup-plan" name="plan" defaultValue="free">
        <option value="free">Free</option>
        <option value="pro">Pro</option>
      </select>
      {error && <p role="alert">{error}</p>}
      <button type="submit">Sign up</button>
    </form>
  );
}
```

```ts
// model/useSignupViewModel.ts — Bridges FormData + domain validation
import { useState, type FormEvent } from 'react';
import { SignupSchema, type SignupPayload } from '../domain/signup';

export function useSignupViewModel(onSave: (payload: SignupPayload) => void) {
  const [error, setError] = useState<string | undefined>();

  function onSubmit(e: FormEvent<HTMLFormElement>) {
    e.preventDefault();
    const raw = Object.fromEntries(new FormData(e.currentTarget).entries());
    const parsed = SignupSchema.safeParse(raw);
    if (!parsed.success) {
      setError(parsed.error.issues[0]?.message ?? 'Invalid input');
      return;
    }
    setError(undefined);
    onSave(parsed.data);
  }

  return { error, onSubmit };
}
```
Output:
```text
Zero re-renders while typing email or changing plan; validation runs once on submit via FormData.
```

### Example 3: Edge Case — RHF Uncontrolled Refs + Isolated `useWatch` Subscription

```tsx
// model/useProfileModel.ts — RHF owns DOM refs; only BioLength subscribes to 'bio'
import { useForm, useWatch, type Control } from 'react-hook-form';

export type ProfileValues = { name: string; bio: string };

export function useProfileModel() {
  const { register, control, handleSubmit } = useForm<ProfileValues>({
    defaultValues: { name: '', bio: '' },
  });
  return { nameProps: register('name'), bioProps: register('bio'), control, handleSubmit };
}

export function useBioCount(control: Control<ProfileValues>) {
  const bio = useWatch({ control, name: 'bio' });
  return bio.length;
}
```
Output:
```text
Typing in "name" triggers 0 React renders. Typing in "bio" re-renders only the character counter consumer.
```

### Example 4: Failure Mode & Fix — Switching from Uncontrolled to Controlled

```tsx
// ❌ BAD: Starts undefined (uncontrolled), then switches to string (controlled)
function BrokenField() {
  const [name, setName] = useState<string>();
  return <input value={name} onChange={(e) => setName(e.target.value)} />;
}

// ✅ FIX: Always initialize controlled state to ""
function SafeField() {
  const [name, setName] = useState('');
  return <input value={name} onChange={(e) => setName(e.target.value)} />;
}
```
Output:
```text
BrokenField logs: "A component is changing an uncontrolled input to be controlled." SafeField logs 0 warnings.
```

### Example 5: Modern React 19 — Uncontrolled `<form action>` Auto-Reset

```tsx
export function QuickNoteForm({ onSave }: { onSave: (note: string) => Promise<void> }) {
  async function submitAction(formData: FormData) {
    const note = formData.get('note');
    if (typeof note === 'string' && note.trim()) {
      await onSave(note.trim());
    }
  }

  return (
    <form action={submitAction}>
      <input name="note" defaultValue="" placeholder="Add note..." required />
      <button type="submit">Add</button>
    </form>
  );
}
```
Output:
```text
After submitAction resolves, React 19 automatically resets the uncontrolled input back to "".
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Initializing controlled state as `undefined`** | React treats `value={undefined}` as uncontrolled, then warns when a string arrives. | Initialize state with `""` (or `false` for checkboxes). |
| **Passing `value` without `onChange`** | React locks the input as read-only and logs a warning. | Pass `onChange`, use `readOnly`, or switch to `defaultValue`. |
| **Storing numeric input state as `number`** | Cannot represent `""` or partial decimals like `"1."` while typing. | Keep the raw string in state or use `valueAsNumber` / `z.coerce.number()` on parse. |
| **Importing `useForm` or `zod` inside `ui/`** | Couples presentational JSX to form/validation libraries, breaking layer tests. | Keep `useForm` in `model/` and pass `{ ...register('field') }` props to `ui/`. |
| **Using `watch()` at the form root** | Subscribes the entire form tree and warns under React Compiler (`incompatible-library`). | Use `useWatch({ control, name })` inside a small leaf consumer. |
| **Forgetting `name` attributes with `FormData`** | `new FormData(form)` skips any control lacking a `name` attribute. | Always assign a unique `name` to every uncontrolled input. |

---

## 5. React Internals: Beneath the Abstraction

Inside `react-dom`, controlled `<input>` elements store an internal **value tracker** (`_valueTracker`) on the DOM node. During commit, React compares `node.value` against the `value` prop: if they differ, React overwrites `node.value` and updates the tracker so the browser's native `input` event doesn't fire redundantly. For uncontrolled inputs (`defaultValue`), React writes `node.defaultValue` once on mount and leaves `node.value` untouched. RHF hooks into this by attaching a `ref` callback that reads `node.value` directly and wraps `formState` in an ES6 `Proxy` whose `get` trap records which flags (`errors`, `isDirty`) your render actually touched.

---

## 6. Performance, Bundling & React Compiler

- **Re-render isolation**: Uncontrolled inputs + RHF `register` perform **0 React renders** per keystroke. Controlled inputs re-render the state-owning component on every keystroke.
- **Bundle size**: Native `FormData` is 0 B; `react-hook-form` is ~9 kB gzipped.
- **React Compiler 1.0**: Automatically memoizes JSX children of controlled forms, reducing child re-render cost, but flags RHF's `watch()` with `react-hooks/incompatible-library` — prefer `useWatch` for compiler compatibility.

---

## 7. Accessibility (a11y) & Usability

- Always pair `<label htmlFor={id}>` with `<input id={id} />` (generate stable IDs with `useId()`).
- Use `aria-invalid={Boolean(error)}` and `aria-describedby={error ? errorId : undefined}` regardless of controlled/uncontrolled mode.
- Never disable pasting or typing via `onChange` without clear inline feedback; prefer non-destructive formatting on blur when possible.

---

## 8. Testing & Verification Patterns

```tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { describe, it, expect, vi } from 'vitest';
import { SignupFormView } from './ui/SignupFormView';

describe('SignupFormView (props-only UI test)', () => {
  it('submits native FormData without RHF or Zod providers', async () => {
    const user = userEvent.setup();
    const onSubmit = vi.fn((e: React.FormEvent<HTMLFormElement>) => e.preventDefault());
    render(<SignupFormView onSubmit={onSubmit} />);

    await user.type(screen.getByLabelText('Email'), 'ada@example.com');
    await user.click(screen.getByRole('button', { name: 'Sign up' }));
    expect(onSubmit).toHaveBeenCalledTimes(1);
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Synthetic event pooling removed; controlled/uncontrolled warnings unchanged. | Standard `onSubmit` + `e.preventDefault()`. |
| **React 18** | StrictMode double-mounts refs; `useId()` introduced for SSR-safe labels. | Ensure ref callbacks clean up properly; use `useId()`. |
| **React 19** | `ref` is a regular prop (no `forwardRef` needed); `<form action>` auto-resets uncontrolled inputs. | Remove `forwardRef` from custom `ui/` inputs; pass `ref` directly. |

---

## 10. Security & Hardening

- **File inputs** cannot be controlled via `value` to prevent scripts from silently exfiltrating local files.
- **Never trust `FormData.get()` types**: it returns `FormDataEntryValue | null` (`string | File | null`); always narrow or parse through a `domain/` Zod schema before use.

---

## 11. Real-World Case Study

A SaaS analytics workspace had a 45-field filter-and-settings drawer built with controlled `useState` at the drawer root. Typing in any text input triggered a 42 ms frame drop because all 45 rows re-rendered. Moving form ownership to an RHF view-model in `model/` with `register` (uncontrolled refs) and a single `useWatch` leaf for live preview cut typing frame time to **< 1.5 ms** while keeping `ui/` components 100% presentational.

---

## 12. Interview Q&A

<details>
<summary>1. What is the fundamental difference between controlled and uncontrolled inputs?</summary>

In a controlled input, React state owns the value (`value` + `onChange`). In an uncontrolled input, the DOM element owns the value (`defaultValue` / `defaultChecked`), and React reads it on demand via `FormData` or a `ref`.
</details>

<details>
<summary>2. Why does React Hook Form default to uncontrolled inputs?</summary>

By attaching a `ref` to the DOM node via `register()`, RHF avoids calling `setState` on every keystroke. The browser updates the DOM natively with zero React re-renders, and RHF only notifies components that explicitly subscribe via `useWatch` or `formState`.
</details>

<details>
<summary>3. Why does switching `value` from `undefined` to a string cause a warning?</summary>

React determines whether an input is controlled on mount by checking `props.value !== undefined`. Starting as `undefined` mounts it as uncontrolled; later passing `"abc"` switches it to controlled, which React warns against because state ownership changed mid-lifecycle.
</details>

<details>
<summary>4. How does RHF's `formState` Proxy avoid unnecessary re-renders?</summary>

`formState` is wrapped in an ES6 `Proxy`. When your component destructures `errors` and `isSubmitting`, the Proxy records those two keys as subscribed. Changes to unaccessed keys like `isDirty` or `touchedFields` do not trigger a re-render.
</details>

<details>
<summary>5. Why are `<input type="file">` elements always uncontrolled?</summary>

For security, browsers forbid JavaScript from setting a file input's value programmatically (only clearing via `input.value = ""` is allowed). Therefore, React does not allow a `value` prop on file inputs.
</details>

<details>
<summary>6. How do you reset an uncontrolled form in React 19?</summary>

You can call `formElement.reset()`, change the `key` prop on the `<form>` to remount it, or use a React 19 `<form action={fn}>` which automatically resets uncontrolled inputs when the action resolves successfully.
</details>

<details>
<summary>7. Why should `ui/` input components never import `react-hook-form`?</summary>

Importing `react-hook-form` in `ui/` couples presentational components to a specific form library and requires `FormProvider` in unit tests. Passing plain `{ ...register('email') }` props from `model/` keeps `ui/` pure and testable with props alone.
</details>

<details>
<summary>8. Why does React Compiler warn about RHF's `watch()`, and what is the fix?</summary>

`watch()` returns values by mutating internal subscriptions in ways React Compiler cannot safely memoize (`react-hooks/incompatible-library`). Use `useWatch({ control, name })` instead, which is hook-based and compiler-friendly.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Controlled Character-Limited Input</summary>

Build a `BioInput` component that limits input to 120 characters and displays the remaining count.

```tsx
import { useState } from 'react';

export function BioInput() {
  const [bio, setBio] = useState('');
  const remaining = 120 - bio.length;

  return (
    <div>
      <label htmlFor="bio">Bio</label>
      <textarea
        id="bio"
        value={bio}
        maxLength={120}
        onChange={(e) => setBio(e.target.value)}
      />
      <p>{remaining} characters left</p>
    </div>
  );
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Uncontrolled Login Form with `FormData`</summary>

Create an uncontrolled login form that reads `email` and `password` from `FormData` without `useState`.

```tsx
import type { FormEvent } from 'react';

export function NativeLoginForm({ onLogin }: { onLogin: (email: string, pw: string) => void }) {
  function handleSubmit(e: FormEvent<HTMLFormElement>) {
    e.preventDefault();
    const data = new FormData(e.currentTarget);
    const email = data.get('email');
    const password = data.get('password');
    if (typeof email === 'string' && typeof password === 'string') {
      onLogin(email, password);
    }
  }

  return (
    <form onSubmit={handleSubmit}>
      <input name="email" type="email" defaultValue="" required />
      <input name="password" type="password" defaultValue="" required />
      <button type="submit">Log in</button>
    </form>
  );
}
```
</details>

<details>
<summary>Exercise 3 (Medium): React 19 Ref-Prop Reusable `TextField`</summary>

Build a pure `ui/TextField.tsx` that accepts `ref` as a standard React 19 prop (no `forwardRef`) and works with both controlled props and RHF `register()`.

```tsx
import { useId, type ComponentProps } from 'react';

export type TextFieldProps = ComponentProps<'input'> & {
  label: string;
  error?: string;
};

export function TextField({ label, error, id, ref, ...rest }: TextFieldProps) {
  const autoId = useId();
  const inputId = id ?? autoId;
  const errId = `${inputId}-err`;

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
</details>

<details>
<summary>Exercise 4 (Medium): Dual-Mode Controlled/Uncontrolled Input</summary>

Implement a `SearchInput` that works uncontrolled when `value` is omitted and controlled when `value` is provided.

```tsx
import { useState } from 'react';

export interface SearchInputProps {
  value?: string;
  defaultValue?: string;
  onChange?: (next: string) => void;
}

export function SearchInput({ value, defaultValue = '', onChange }: SearchInputProps) {
  const [internal, setInternal] = useState(defaultValue);
  const isControlled = value !== undefined;
  const current = isControlled ? value : internal;

  return (
    <input
      type="search"
      value={current}
      onChange={(e) => {
        const next = e.target.value;
        if (!isControlled) setInternal(next);
        onChange?.(next);
      }}
    />
  );
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Isolated `useWatch` Live Preview</summary>

Separate a form's `useForm` view-model from a leaf `PreviewBadge` so typing in `email` never re-renders the `PreviewBadge` and typing in `displayName` re-renders only `PreviewBadge`.

```tsx
import { useForm, useWatch, type Control } from 'react-hook-form';

type Profile = { email: string; displayName: string };

function PreviewBadge({ control }: { control: Control<Profile> }) {
  const displayName = useWatch({ control, name: 'displayName' });
  return <span>Preview: {displayName || 'Anonymous'}</span>;
}

export function ProfileEditor() {
  const { register, control, handleSubmit } = useForm<Profile>({
    defaultValues: { email: '', displayName: '' },
  });

  return (
    <form onSubmit={handleSubmit((v) => console.log(v))}>
      <input {...register('email')} placeholder="Email" />
      <input {...register('displayName')} placeholder="Display name" />
      <PreviewBadge control={control} />
      <button type="submit">Save</button>
    </form>
  );
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Key-Based Reset for Uncontrolled Edit Form</summary>

Wrap an uncontrolled edit form so switching the selected `user` resets all DOM inputs cleanly without `useEffect`.

```tsx
import type { FormEvent } from 'react';

interface User { id: string; name: string; role: string }

function UserFormInner({ user, onSave }: { user: User; onSave: (name: string) => void }) {
  function handleSubmit(e: FormEvent<HTMLFormElement>) {
    e.preventDefault();
    const name = new FormData(e.currentTarget).get('name');
    if (typeof name === 'string') onSave(name);
  }

  return (
    <form onSubmit={handleSubmit}>
      <input name="name" defaultValue={user.name} />
      <button type="submit">Update {user.role}</button>
    </form>
  );
}

export function UserEditor({ user, onSave }: { user: User; onSave: (name: string) => void }) {
  return <UserFormInner key={user.id} user={user} onSave={onSave} />;
}
```
</details>

---

**Navigation:** ← Previous: — | [Module Index](./README.md) | [Next: Form Validation →](./01-form-validation.md)
