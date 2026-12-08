# Forms Basics

- **Topic**: `01-fundamentals`
- **React version**: React 19+ (`<form action>`, `useActionState`, `useFormStatus` introduced in React 19.0)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: React 19 Form Actions integrate natively with Transitions and automatically reset uncontrolled inputs on successful action completion.

---

## 1. Concept Overview

Forms are where user input, validation, state, and async submission meet. React supports two complementary mental models:
1. **Controlled inputs**: React state (`value` + `onChange`) is the single source of truth on every keystroke—ideal for live character counts, conditional fields, or instant formatting.
2. **React 19 Form Actions (`<form action={...}>`)**: Uncontrolled inputs (`name` + `defaultValue`) paired with `FormData`, `useActionState`, and `useFormStatus`—ideal for async mutations with built-in pending states and zero per-keystroke re-renders.

```mermaid
flowchart LR
  D["domain/ (Zod schema & pure validation)"] --> M["model/ (useSignupViewModel / useActionState)"]
  M -- "values, errors, pending, action/onSubmit" --> U["ui/ (SignupFormView — props in, events out)"]
  M --> A["api/ (AuthApi interface + fake)"]
```

In our layered architecture:
- **`domain/`** defines pure validation rules and types (e.g. Zod schemas or `validateSignup()`).
- **`model/`** manages form state (`useState`, `useActionState`, or React Hook Form) and calls `api/` on submit.
- **`ui/`** renders labeled `<input>`, `<select>`, `<textarea>`, and error messages strictly from props.

---

## 2. Key Mechanics & Architecture

### Input Control Matrix

| Element | Controlled Prop | Event Value | Notes |
| :--- | :--- | :--- | :--- |
| `<input type="text" />` | `value={text}` | `e.target.value` | Initialize with `""`, never `undefined` |
| `<input type="number" />` | `value={numStr}` | `e.target.value` | Always a `string`; convert with `Number()` in `domain/` |
| `<textarea />` | `value={bio}` | `e.target.value` | Never use children inside `<textarea>` in React |
| `<select />` | `value={role}` | `e.target.value` | Put `value` on `<select>`, not `selected` on `<option>` |
| `<input type="checkbox" />` | `checked={agreed}` | `e.target.checked` | Uses `checked`, not `value` |
| `<input type="radio" />` | `checked={plan === 'pro'}` | `e.target.value` | Compare each radio's `value` to current state |

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | `onChange` / `onSubmit` run in event phase; `<form action={fn}>` wraps `fn` in an async **Transition** |
| **Batching Semantics** | Multiple field updates or `useActionState` transitions batch into a single commit |
| **StrictMode Behavior** | Double-renders controlled form JSX in dev; detects switching between `undefined` and string `value` |
| **React Compiler Impact** | Compiler 1.0 auto-memoizes field `onChange` callbacks, reducing re-renders across sibling inputs |

---

## 3. Real-World Code Examples

### Example 1: Controlled Input & Multi-Field State (`ui/` + `model/`)
```tsx
// ui/NameFieldView.tsx (Pure UI — props in, events out)
import { useId } from 'react';

interface NameFieldViewProps {
  name: string;
  onNameChange: (next: string) => void;
}

export function NameFieldView({ name, onNameChange }: NameFieldViewProps) {
  const inputId = useId();

  return (
    <div>
      <label htmlFor={inputId}>Name</label>
      <input
        id={inputId}
        type="text"
        value={name}
        onChange={(e) => onNameChange(e.target.value)}
      />
      <p>Hello, {name || 'stranger'}</p>
    </div>
  );
}
```
Output when typing `"Ada"`:
```text
Hello, stranger  ->  Hello, Ada
```

### Example 2: Multi-Field Object Update & Reset (`model/`)
```ts
import { useState } from 'react';

export interface ProfileDraft {
  name: string;
  email: string;
  role: 'user' | 'admin';
  agreed: boolean;
}

const INITIAL_DRAFT: ProfileDraft = {
  name: '',
  email: '',
  role: 'user',
  agreed: false,
};

export function useProfileDraft() {
  const [draft, setDraft] = useState<ProfileDraft>(INITIAL_DRAFT);

  function updateField<K extends keyof ProfileDraft>(key: K, value: ProfileDraft[K]) {
    setDraft((prev) => ({ ...prev, [key]: value }));
  }

  function reset() {
    setDraft(INITIAL_DRAFT);
  }

  return { draft, updateField, reset };
}
```

### Example 3: React 19 `<form action>` + `useActionState` + `useFormStatus` (Layered!)
This example keeps validation in `domain/`, the `ApiClient` in `api/`, `useActionState` in `model/`, and pure markup + `useFormStatus` in `ui/`.

```ts
// src/features/signup/domain/signupSchema.ts (Pure TS — zero React)
export interface SignupInput {
  email: string;
  agreed: boolean;
}

export interface SignupResult {
  status: 'idle' | 'error' | 'success';
  message: string;
}

export function validateSignup(input: SignupInput): string | null {
  if (!input.email.includes('@')) return 'Please enter a valid email address.';
  if (!input.agreed) return 'You must accept the terms to continue.';
  return null;
}
```

```ts
// src/features/signup/api/signupApi.ts (Interface + Fake)
export interface SignupApi {
  register(email: string): Promise<void>;
}

export const fakeSignupApi: SignupApi = {
  async register(email) {
    if (email === 'taken@example.com') {
      throw new Error('Email is already registered.');
    }
  },
};
```

```ts
// src/features/signup/model/useSignupActionModel.ts
import { useActionState } from 'react';
import { validateSignup, type SignupResult } from '../domain/signupSchema';
import type { SignupApi } from '../api/signupApi';

const INITIAL_STATE: SignupResult = { status: 'idle', message: '' };

export function useSignupActionModel(api: SignupApi) {
  const [state, formAction, isPending] = useActionState<SignupResult, FormData>(
    async (_prev, formData) => {
      const email = String(formData.get('email') ?? '').trim();
      const agreed = formData.get('agreed') === 'on';

      const validationError = validateSignup({ email, agreed });
      if (validationError) {
        return { status: 'error', message: validationError };
      }

      try {
        await api.register(email);
        return { status: 'success', message: `Welcome, ${email}!` };
      } catch (err) {
        return {
          status: 'error',
          message: err instanceof Error ? err.message : 'Signup failed.',
        };
      }
    },
    INITIAL_STATE,
  );

  return { state, formAction, isPending };
}
```

```tsx
// src/features/signup/ui/SignupFormView.tsx (Pure UI — zero domain/api/state imports)
import { useId } from 'react';
import { useFormStatus } from 'react-dom';

function SubmitButton({ label }: { label: string }) {
  // useFormStatus reads pending state from the nearest parent <form>
  const { pending } = useFormStatus();
  return (
    <button type="submit" disabled={pending}>
      {pending ? 'Submitting...' : label}
    </button>
  );
}

interface SignupFormViewProps {
  status: 'idle' | 'error' | 'success';
  message: string;
  formAction: (payload: FormData) => void;
}

export function SignupFormView({ status, message, formAction }: SignupFormViewProps) {
  const emailId = useId();

  return (
    <form action={formAction} noValidate>
      <div>
        <label htmlFor={emailId}>Email</label>
        <input id={emailId} name="email" type="email" defaultValue="" required />
      </div>

      <label>
        <input name="agreed" type="checkbox" />I agree to the terms
      </label>

      <SubmitButton label="Sign up" />

      {status !== 'idle' && (
        <p role={status === 'error' ? 'alert' : 'status'}>{message}</p>
      )}
    </form>
  );
}
```
Output on invalid submit (`email: "bad"`):
```text
<p role="alert">Please enter a valid email address.</p>
```

### Example 4: Failure Mode & Fix — Uncontrolled-to-Controlled Warning
```tsx
// BAD: `initialName` is undefined on first render, then becomes a string later!
function BadInput({ initialName }: { initialName?: string }) {
  const [name, setName] = useState(initialName); // undefined -> uncontrolled!
  return <input value={name} onChange={(e) => setName(e.target.value)} />;
}

// GOOD: Always default to "" so the input is controlled from render #1
function GoodInput({ initialName = '' }: { initialName?: string }) {
  const [name, setName] = useState(initialName);
  return <input value={name} onChange={(e) => setName(e.target.value)} />;
}
```

### Example 5: Classic `onSubmit` When You Need Custom Client-Side Control
For multi-step wizards or third-party schemas (e.g. React Hook Form + Zod), use `<form onSubmit={handleSubmit}>` with `e.preventDefault()`. See [`../06-forms/07-react-19-form-actions.md`](../06-forms/07-react-19-form-actions.md) and [`../06-forms/README.md`](../06-forms/README.md).

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Setting `value={x}` without `onChange` | Makes the input read-only and triggers a React dev warning | Pair `value` with `onChange`, or use `defaultValue` + `readOnly` |
| Initializing controlled state with `undefined` | Switching from `undefined` to a string flips uncontrolled -> controlled | Always initialize controlled inputs with `""` (or `false` for checkboxes) |
| Using `value` on `<input type="checkbox">` | Checkboxes track boolean `checked`, not `value` | Bind `checked={agreed}` and read `e.target.checked` |
| Handling submit on `<button onClick>` instead of `<form onSubmit>` or `action` | Pressing `Enter` inside a text input skips `button.onClick` | Always use `<form action={...}>` or `<form onSubmit={...}>` |
| Using `placeholder` instead of `<label>` | Placeholders vanish on typing and fail screen reader accessibility | Always pair inputs with `<label htmlFor={id}>` via `useId()` |
| Importing Zod schemas or `fetch()` directly inside `ui/` form components | Layer violation: couples UI markup to validation/network details | Validate in `domain/`, orchestrate in `model/`, render props in `ui/` |

---

## 5. React Internals: Beneath the Abstraction

- **Controlled Input Reconciliation**: During commit, React compares `input.value` in the DOM against the `value` prop. If `e.preventDefault()` or state logic rejects a keystroke, React immediately restores the DOM property to match state.
- **`useActionState` & Transitions**: In React 19, passing a function to `<form action={formAction}>` wraps the invocation in `startTransition`. React tracks `isPending` automatically, keeps the UI interactive while async work runs, and resets uncontrolled DOM inputs (`defaultValue`) once the action resolves.
- **`useFormStatus`**: Reads internal React Form Context provided by the nearest ancestor `<form>` element—so it **must** be called in a child component rendered inside `<form>`, not in the same component that renders `<form>`.

---

## 6. Performance, Bundling & React Compiler

- **Controlled vs Uncontrolled**: Controlled forms re-render on every keystroke; for 50+ field forms, prefer React 19 `<form action>` or React Hook Form in `model/` (see [`../06-forms/00-controlled-and-uncontrolled-inputs.md`](../06-forms/00-controlled-and-uncontrolled-inputs.md)).
- **Zero-bundle native `FormData`**: `<form action>` + `FormData` requires zero external form libraries for simple/medium forms.
- **React Compiler 1.0**: Automatically memoizes individual field components when only one field's props change.

---

## 7. Accessibility (a11y) & Usability

- **Programmatic labels**: Every input needs an accessible name via `<label htmlFor={id}>` (using `useId()` for collision-free IDs) or wrapping `<label>`.
- **Error announcements**: Link field errors with `aria-invalid={Boolean(error)}` and `aria-describedby={errorId}`, and use `role="alert"` for submission-level errors.
- **Keep submit buttons focusable**: With `useFormStatus`, prefer `aria-disabled={pending}` or clear `"Submitting..."` text rather than hiding the button, preserving keyboard focus. See [`../08-accessibility/04-accessibility-checklist.md`](../08-accessibility/04-accessibility-checklist.md).

---

## 8. Testing & Verification Patterns

```tsx
// domain/signupSchema.test.ts (Pure unit test)
import { describe, it, expect } from 'vitest';
import { validateSignup } from './signupSchema';

describe('validateSignup', () => {
  it('rejects invalid email and unchecked terms', () => {
    expect(validateSignup({ email: 'invalid', agreed: true })).toBe(
      'Please enter a valid email address.',
    );
    expect(validateSignup({ email: 'a@b.com', agreed: false })).toBe(
      'You must accept the terms to continue.',
    );
    expect(validateSignup({ email: 'a@b.com', agreed: true })).toBeNull();
  });
});
```

```tsx
// ui/SignupFormView.test.tsx (Props-only UI test)
import { render, screen } from '@testing-library/react';
import { describe, it, expect, vi } from 'vitest';
import { SignupFormView } from './SignupFormView';

describe('SignupFormView', () => {
  it('displays error message with alert role', () => {
    render(
      <SignupFormView
        status="error"
        message="Please enter a valid email address."
        formAction={vi.fn()}
      />,
    );
    expect(screen.getByRole('alert')).toHaveTextContent(
      'Please enter a valid email address.',
    );
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17–18** | Controlled inputs (`value`/`onChange`) and `onSubmit` with `e.preventDefault()` | Standard pattern; manual `isSubmitting` boolean state required |
| **React 19 (Canary `useFormState`)** | Experimental `useFormState` in `react-dom` | Deprecated/renamed before 19.0 GA |
| **React 19.0+** | `<form action={fn}>`, `useActionState` (in `react`), `useFormStatus` (in `react-dom`) | Replace `useFormState` with `useActionState`; use `action` for async mutations |

---

## 10. Security & Hardening

- **Client validation is UX, not security**: Always re-validate `FormData` on the server; never trust `required` or `type="email"` HTML attributes alone.
- **Avoid `action="javascript:..."`**: React 19 blocks `javascript:` URLs in `<form action>` strings; only pass trusted function references or safe relative/HTTPS endpoints.

---

## 11. Real-World Case Study

### Migrating a 12-Field Onboarding Form to Layered React 19 Actions
A SaaS onboarding flow had a 400-line `SignupForm.tsx` mixing `fetch()`, `useState` for 12 fields, `isLoading` flags, and inline regex validation.
- **Refactor**: Extracted Zod/pure rules into `domain/onboardingRules.ts`, wrapped `fetch` behind `OnboardingApi` in `api/`, moved `useActionState` into `model/useOnboardingModel.ts`, and left `ui/OnboardingFormView.tsx` as pure JSX + `useFormStatus`.
- **Outcome**: Eliminated manual `isLoading` race conditions, enabled instant unit testing of `domain/` in <5ms, and cut UI re-renders per keystroke to zero.

---

## 12. Interview Q&A

<details>
<summary>1. What is the difference between a controlled and an uncontrolled input?</summary>
A <strong>controlled input</strong> gets its <code>value</code> (or <code>checked</code>) from React state and updates it via <code>onChange</code> on every keystroke. An <strong>uncontrolled input</strong> stores its value in the DOM (initialized with <code>defaultValue</code> or <code>defaultChecked</code>) and is read via <code>FormData</code> or a <code>ref</code> on submit.
</details>

<details>
<summary>2. Why does React warn when an input switches from undefined to a string?</summary>
Passing <code>value={undefined}</code> makes React treat the input as uncontrolled. Later updating state to a string switches it to controlled, which violates React's invariant. Always initialize controlled string state to <code>""</code>.
</details>

<details>
<summary>3. How do React 19 Form Actions (&lt;form action={fn}&gt;) differ from onSubmit?</summary>
<code>&lt;form action={fn}&gt;</code> automatically prevents full-page reload, passes a <code>FormData</code> instance directly to <code>fn</code>, runs <code>fn</code> inside an async Transition, and resets uncontrolled form fields upon completion.
</details>

<details>
<summary>4. What does useActionState return and what replaced useFormState?</summary>
<code>useActionState(actionFn, initialState)</code> (from <code>'react'</code>) replaces the earlier canary <code>useFormState</code>. It returns <code>[state, formAction, isPending]</code>.
</details>

<details>
<summary>5. Why must useFormStatus be called in a child component of &lt;form&gt;?</summary>
<code>useFormStatus()</code> (from <code>'react-dom'</code>) reads context from the nearest parent <code>&lt;form&gt;</code>. Calling it in the same component that renders <code>&lt;form&gt;</code> will always return <code>{ pending: false }</code> because it looks upward in the tree.
</details>

<details>
<summary>6. How do you control &lt;select&gt; and &lt;input type="checkbox"&gt; in React?</summary>
Bind <code>value</code> and <code>onChange={(e) => setRole(e.target.value)}</code> on the <code>&lt;select&gt;</code> element itself. For checkboxes, bind <code>checked={agreed}</code> and read <code>e.target.checked</code>.
</details>

<details>
<summary>7. Why shouldn't placeholders replace &lt;label&gt; elements?</summary>
Placeholders disappear as soon as the user starts typing, have poor contrast by default, and are not reliably exposed as accessible names by all assistive technologies. Always pair inputs with <code>&lt;label htmlFor={id}&gt;</code>.
</details>

<details>
<summary>8. Where should form validation schemas live in a layered React architecture?</summary>
Pure validation functions and Zod schemas belong in <code>domain/</code> so they can be unit-tested without React or DOM, while <code>model/</code> invokes them and passes plain error strings/objects to <code>ui/</code>.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Accessible Controlled Email Field</summary>

Build a pure `ui/` `EmailField` using `useId()` and controlled `value`/`onChange`.

```tsx
import { useId } from 'react';

export function EmailField({
  value,
  error,
  onChange,
}: {
  value: string;
  error?: string;
  onChange: (next: string) => void;
}) {
  const id = useId();
  const errorId = `${id}-error`;

  return (
    <div>
      <label htmlFor={id}>Email</label>
      <input
        id={id}
        type="email"
        value={value}
        aria-invalid={Boolean(error)}
        aria-describedby={error ? errorId : undefined}
        onChange={(e) => onChange(e.target.value)}
      />
      {error && (
        <p id={errorId} role="alert">
          {error}
        </p>
      )}
    </div>
  );
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Checkbox & Select Controlled Controls</summary>

Create a `PlanSelectorView` with a `<select>` for `plan` (`"free" | "pro"`) and a checkbox for `annualBilling`.

```tsx
export function PlanSelectorView({
  plan,
  annualBilling,
  onPlanChange,
  onAnnualChange,
}: {
  plan: 'free' | 'pro';
  annualBilling: boolean;
  onPlanChange: (next: 'free' | 'pro') => void;
  onAnnualChange: (next: boolean) => void;
}) {
  return (
    <fieldset>
      <legend>Subscription</legend>
      <select
        aria-label="Plan"
        value={plan}
        onChange={(e) => onPlanChange(e.target.value as 'free' | 'pro')}
      >
        <option value="free">Free</option>
        <option value="pro">Pro</option>
      </select>
      <label>
        <input
          type="checkbox"
          checked={annualBilling}
          onChange={(e) => onAnnualChange(e.target.checked)}
        />
        Annual billing
      </label>
    </fieldset>
  );
}
```
</details>

<details>
<summary>Exercise 3 (Medium): React 19 `useFormStatus` Submit Button</summary>

Write a reusable `PendingSubmitButton` that disables itself and updates its label while its parent `<form action>` is pending.

```tsx
import { useFormStatus } from 'react-dom';

export function PendingSubmitButton({
  idleText,
  pendingText = 'Saving...',
}: {
  idleText: string;
  pendingText?: string;
}) {
  const { pending } = useFormStatus();
  return (
    <button type="submit" disabled={pending}>
      {pending ? pendingText : idleText}
    </button>
  );
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Multi-Field Form Reset</summary>

Implement a controlled `FeedbackFormView` with a Reset button that restores initial values via props.

```tsx
export function FeedbackFormView({
  subject,
  message,
  onSubjectChange,
  onMessageChange,
  onSubmit,
  onReset,
}: {
  subject: string;
  message: string;
  onSubjectChange: (v: string) => void;
  onMessageChange: (v: string) => void;
  onSubmit: () => void;
  onReset: () => void;
}) {
  return (
    <form
      onSubmit={(e) => {
        e.preventDefault();
        onSubmit();
      }}
    >
      <input
        aria-label="Subject"
        value={subject}
        onChange={(e) => onSubjectChange(e.target.value)}
      />
      <textarea
        aria-label="Message"
        value={message}
        onChange={(e) => onMessageChange(e.target.value)}
      />
      <button type="submit">Send</button>
      <button type="button" onClick={onReset}>
        Reset
      </button>
    </form>
  );
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Layered `domain/` + `model/` Comment Action</summary>

Build pure `domain/` validation and a `useActionState` view-model for posting a comment.

```ts
// domain/commentRules.ts
export function validateComment(body: string): string | null {
  const trimmed = body.trim();
  if (trimmed.length < 3) return 'Comment must be at least 3 characters.';
  if (trimmed.length > 500) return 'Comment cannot exceed 500 characters.';
  return null;
}
```

```ts
// model/useCommentFormModel.ts
import { useActionState } from 'react';
import { validateComment } from '../domain/commentRules';

export function useCommentFormModel(postComment: (text: string) => Promise<void>) {
  const [error, formAction, isPending] = useActionState<string | null, FormData>(
    async (_prev, formData) => {
      const body = String(formData.get('body') ?? '');
      const validationError = validateComment(body);
      if (validationError) return validationError;
      await postComment(body.trim());
      return null;
    },
    null,
  );

  return { error, formAction, isPending };
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Numeric Input Conversion in `domain/`</summary>

Convert a controlled string input for quantity into a safe integer in `domain/`, keeping `ui/` string-based so typing remains smooth.

```ts
// domain/quantityParser.ts
export function parseQuantity(raw: string): { valid: boolean; value: number } {
  if (!/^\d+$/.test(raw.trim())) return { valid: false, value: 0 };
  const num = Number(raw);
  return { valid: num >= 1 && num <= 99, value: num };
}
```

```tsx
// ui/QuantityInputView.tsx
export function QuantityInputView({
  rawValue,
  isValid,
  onChange,
}: {
  rawValue: string;
  isValid: boolean;
  onChange: (next: string) => void;
}) {
  return (
    <div>
      <input
        type="number"
        aria-label="Quantity"
        aria-invalid={!isValid}
        value={rawValue}
        onChange={(e) => onChange(e.target.value)}
      />
      {!isValid && <span role="alert">Enter 1–99</span>}
    </div>
  );
}
```
</details>

---

**Navigation:** [← Previous: Events](./06-events.md) | [Module Index](./README.md) | [Next: JSX Transform and Compilation →](./08-jsx-transform-and-compilation.md)
