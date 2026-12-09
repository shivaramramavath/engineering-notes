# `formState` Subscriptions, the Proxy Trap, and Re-Render Control

- **Topic**: `06-forms`
- **React version**: React 19.3 (React Hook Form 7.93, Zod 4.6)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, React Hook Form 7.93, Zod 4.6
- **Bundle / compiler notes**: `formState` uses a JavaScript `Proxy` to subscribe lazily only to properties read during render; `useFormState` isolates subscriptions to child `model/` containers.

---

## 1. Concept Overview

React Hook Form tracks rich metadata about a form: `errors`, `isDirty`, `dirtyFields`, `touchedFields`, `isValid`, `isSubmitting`, `isSubmitted`, `isValidating`, and `submitCount`. Updating React state on *every* internal change to all of those properties would cause constant re-renders on every keystroke or blur.

To avoid unnecessary renders, RHF wraps `formState` in an ES6 **`Proxy`**. When your `model/` hook reads `formState.errors` or destructures `const { errors, isSubmitting } = formState` **during render**, the Proxy's `get` trap records that your component cares *only* about `errors` and `isSubmitting`. Changes to `touchedFields` or `isDirty` will **not** trigger a re-render unless you also read them during render.

```text
model/useOrderFormViewModel.ts
  const { formState: { errors, isSubmitting } } = useForm(...)
            │
            ▼  Proxy get() trap records: _proxyFormState = { errors: true, isSubmitting: true }
  User blurs field (updates touchedFields) ──▶ NO re-render (touchedFields not subscribed)
  Validation fails (updates errors)        ──▶ Re-renders view-model with new errors
```

### When to Use
- Destructuring `formState` slices in `model/` view-models (`errors`, `isDirty`, `isSubmitting`).
- Using `useFormState({ control, name })` in child `model/` containers to isolate error/dirty re-renders to a single section (e.g., a sticky Submit bar).

### When NOT to Use
- Reading `formState.isValid` or `formState.isDirty` inside an async `onClick` callback without reading it during render (the Proxy won't have subscribed!).

---

## 2. Key Mechanics & Architecture

1. **Lazy Proxy Subscription**: `useForm` initializes `_proxyFormState` flags as `false`. Accessing `formState.isDirty` during render flips `_proxyFormState.isDirty = true`.
2. **Why Destructuring During Render Matters**:
   - **Correct**: `const { formState: { errors, isDirty } } = useForm();`
   - **Broken**: `const { formState } = useForm();` followed by reading `formState.isDirty` only inside `onSubmit` or `useEffect` without reading it during render—RHF never knew you needed `isDirty` updates!
   - **Over-subscribing**: Spreading `{...formState}` or `JSON.stringify(formState)` touches *every* property on the Proxy, subscribing to all form state changes.
3. **Isolating with `useFormState`**:
   If only a bottom `<SaveBarContainer control={control} />` needs `isDirty` and `isSubmitting`, reading `isDirty` in the root `useOrderFormViewModel` re-renders the entire form on the first keystroke. Moving `useFormState({ control })` into `SaveBarContainer` in `model/` keeps the root form completely static.

### Technical Characteristics Table

| Characteristic | Behavior in React Hook Form 7.93 + React 19.3 |
| :--- | :--- |
| **Execution Phase** | Proxy `get` trap runs synchronously during render; subscription notifications fire asynchronously/batched when RHF mutates tracked state. |
| **Batching Semantics** | Multiple `formState` updates in a single validation pass (e.g., `errors` + `isValid` + `isDirty`) are emitted in one RHF state notification and batched by React 19. |
| **StrictMode Behavior** | Double-render in dev reads the same Proxy properties idempotently; `_proxyFormState` flags remain consistent. |
| **React Compiler Impact** | Reading `errors.email?.message` in `model/` and passing a plain `string | undefined` to `ui/` lets React Compiler memoize `ui/` fields cleanly. |

---

## 3. Real-World Code Examples

### Isolated `useFormState` Container in `model/` + Pure `ui/` Bar

```tsx
// ui/PureSaveBar.tsx (UI only: props in, events out)
export interface PureSaveBarProps {
  isDirty: boolean;
  isSubmitting: boolean;
  onReset: () => void;
}

export function PureSaveBar({ isDirty, isSubmitting, onReset }: PureSaveBarProps) {
  return (
    <div>
      <span>{isDirty ? 'Unsaved changes' : 'All changes saved'}</span>
      <button type="button" onClick={onReset} disabled={!isDirty || isSubmitting}>
        Discard
      </button>
      <button type="submit" disabled={isSubmitting}>
        {isSubmitting ? 'Saving...' : 'Save'}
      </button>
    </div>
  );
}
```

```tsx
// model/SaveBarContainer.tsx (thin container with isolated useFormState subscription)
import { useFormState, type Control } from 'react-hook-form';
import type { OrderFormInput } from '../domain/orderSchema';
import { PureSaveBar } from '../ui/PureSaveBar';

export interface SaveBarContainerProps {
  control: Control<OrderFormInput>;
  onReset: () => void;
}

export function SaveBarContainer({ control, onReset }: SaveBarContainerProps) {
  const { isDirty, isSubmitting } = useFormState({ control });
  return <PureSaveBar isDirty={isDirty} isSubmitting={isSubmitting} onReset={onReset} />;
}
```

### Real Verification Output (Scratch Workspace)

```text
$ eslint src/features/rhf-deep-dive
$ tsc --noEmit
$ depcruise src --config .dependency-cruiser.cjs
✔ no dependency violations found (34 modules, 51 dependencies cruised)
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Passing `formState` directly to `ui/` | Couples `ui/` to RHF types and triggers Proxy reads inside `ui/` | Destructure needed flags in `model/` and pass plain booleans/strings to `ui/` |
| Reading `formState.isDirty` only inside `useEffect` or `onClick` | Proxy `get` trap wasn't triggered during render, so RHF never subscribed | Destructure `const { isDirty } = formState` at the top of the `model/` hook |
| Spreading `{...formState}` or logging `console.log(formState)` | Touches every Proxy getter, forcing re-renders on every keystroke/blur | Log specific destructured primitives (`errors`, `isDirty`) |
| Subscribing to `isValid` on a huge form with `mode: 'onChange'` | Runs full Zod schema validation on every keystroke | Use `mode: 'onBlur'` or `mode: 'onSubmit'` and only read `isValid` if truly needed |
| Reading `isDirty` in root `useForm` when only a footer button needs it | Re-renders the whole form tree when the first field becomes dirty | Isolate `useFormState({ control })` inside `model/SaveBarContainer.tsx` |
| Expecting `errors` object reference to mutate in place | RHF replaces `errors` on state emission; React compares by reference | Pass `errors.email?.message` (primitive `string`) to `ui/` props |

---

## 5. React Internals: Beneath the Abstraction

Inside RHF's `createFormControl`, `formState` is backed by a `Proxy(formState, { get(target, prop) { ... } })`.
- When `prop` is accessed during render, RHF sets `_proxyFormState[prop] = true` (or `'all'` if `useFormState({ exact: false })`).
- Whenever an input changes, blurs, or submits, RHF checks `_subjects.state.next(...)` and only calls `updateFormState()` in React if at least one changed property has its `_proxyFormState` flag set to `true`.
- `useFormState` creates a *separate* subscription on `_subjects.state` with its own local `_mounted` / `_proxyFormState` map, leaving the parent `useForm` untouched.

---

## 6. Performance, Bundling & React Compiler

- **Targeted subscriptions**: Passing `name: 'email'` to `useFormState({ control, name: 'email' })` restricts error/dirty updates to just `'email'`.
- **Primitive props for React Compiler**: Extracting `error: errors.email?.message` in `model/` passes a `string | undefined` to `ui/PureTextField`, enabling React Compiler 1.0 to skip re-rendering unaffected fields.

---

## 7. Accessibility (a11y) & Usability

- **Disable vs `aria-disabled` on Submit**: Disabling the submit button with `disabled={isSubmitting}` prevents duplicate submissions; pair with a live status label (`"Saving..."`) for screen readers.
- **Error summary**: When `isSubmitted && !isValid`, read `Object.values(errors)` in `model/` to pass a plain `errorSummary: string[]` prop to a `ui/` `<ErrorSummary role="alert" />`.

---

## 8. Testing & Verification Patterns

Test `ui/PureSaveBar` with plain booleans (`isDirty={true}`, `isSubmitting={false}`)—zero `useForm` needed. Test `model/` hooks with `renderHook` asserting `isDirty` transitions from `false` to `true`.

---

## 9. Version History & Migration (React 17 → 18 → 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | RHF v7 introduced `Proxy`-based `formState` & `useFormState` | Replaced v6 `errors` top-level export with `formState.errors`. |
| **React 18** | Concurrent rendering requires consistent state snapshots | RHF v7.40+ aligned `useFormState` updates with React 18 batching. |
| **React 19.3** | React Compiler auto-memoizes `ui/` receiving primitive `formState` props | Extract primitive strings/booleans from `formState` in `model/`. |

---

## 10. Security & Hardening

- **Never rely on `disabled={!isValid}` as a security gate**: A user can enable a disabled `<button>` in DevTools and submit invalid data. Always enforce validation in `api/` / server handlers.
- **Prevent double-charge submissions**: Use `isSubmitting` to guard submit buttons in `ui/` and idempotency keys in `api/`.

---

## 11. Real-World Case Study

An enterprise settings form with 40 inputs experienced a noticeable stutter on the first keystroke because the root view-model read `formState.isDirty` and `formState.dirtyFields` to render a small `"Unsaved"` badge in the header. Moving `useFormState({ control })` into `model/HeaderDirtyBadgeContainer.tsx` eliminated the root re-render completely—only the 20-byte badge component re-rendered when the form became dirty.

---

## 12. Interview Q&A

<details>
<summary>1. How does `formState` avoid re-rendering on every form metadata change?</summary>

RHF wraps `formState` in an ES6 `Proxy`. Its `get` trap tracks which properties (`errors`, `isDirty`, `touchedFields`, etc.) your component reads during render and only triggers re-renders when those specific properties change.
</details>

<details>
<summary>2. Why does reading `formState.isDirty` inside `onClick` fail to update if you never read it during render?</summary>

Because the `Proxy` getter was never invoked during render, RHF's `_proxyFormState.isDirty` remains `false`, so RHF skips notifying the component when `isDirty` changes.
</details>

<details>
<summary>3. What happens if you spread `{...formState}`?</summary>

Spreading enumerates and reads every property on the Proxy, subscribing your component to all `formState` updates and defeating lazy subscription optimization.
</details>

<details>
<summary>4. When should you use `useFormState` instead of `useForm().formState`?</summary>

When a specific child section (like a Submit bar or Error summary) needs `isDirty`, `isSubmitting`, or `errors` without re-rendering the entire parent form.
</details>

<details>
<summary>5. Can `useFormState` subscribe to a single field?</summary>

Yes: `useFormState({ control, name: 'email' })` (or an array of names) scopes notifications to just those field paths.
</details>

<details>
<summary>6. Why should `model/` pass `errors.email?.message` rather than the `errors` object to `ui/`?</summary>

Passing a primitive `string | undefined` keeps `ui/` decoupled from RHF's `FieldErrors` type and makes React Compiler / `React.memo` prop comparisons trivial.
</details>

<details>
<summary>7. Why does `formState.isValid` sometimes stay `false` initially?</summary>

With `mode: 'onSubmit'` (default), RHF does not run full validation on mount unless `reValidateMode` or `mode: 'onChange' | 'onBlur' | 'onTouched'` is used, or `trigger()` is called.
</details>

<details>
<summary>8. How does `isValidating` differ from `isSubmitting`?</summary>

`isValidating` is `true` while async field/schema validation is in flight; `isSubmitting` is `true` while the `handleSubmit` callback Promise is pending.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Proper `formState` Destructuring in `model/`</summary>

Fix a hook that reads `formState.isDirty` only inside a callback so it subscribes properly.

```ts
const {
  register,
  formState: { isDirty, errors },
} = useForm<{ title: string }>({ defaultValues: { title: '' } });
```
</details>

<details>
<summary>Exercise 2 (Easy): Pure `ErrorSummary` UI Component</summary>

Create `ui/PureErrorSummary.tsx` accepting `messages: string[]` with zero RHF imports.

```tsx
export function PureErrorSummary({ messages }: { messages: string[] }) {
  if (messages.length === 0) return null;
  return (
    <div role="alert" aria-live="polite">
      <ul>
        {messages.map((msg) => (
          <li key={msg}>{msg}</li>
        ))}
      </ul>
    </div>
  );
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Isolated `SubmitBarContainer` with `useFormState`</summary>

Create a `model/` container that subscribes only to `isSubmitting` and `submitCount`.

```tsx
import { useFormState, type Control } from 'react-hook-form';

export function SubmitBarContainer<T extends Record<string, unknown>>({
  control,
}: {
  control: Control<T>;
}) {
  const { isSubmitting, submitCount } = useFormState({ control });
  return (
    <button type="submit" disabled={isSubmitting}>
      {isSubmitting ? 'Submitting...' : `Submit (${submitCount})`}
    </button>
  );
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Scoped Field Error Badge with `useFormState({ name })`</summary>

Subscribe only to `'email'` errors in a dedicated container.

```tsx
import { useFormState, type Control } from 'react-hook-form';

export function EmailErrorContainer({ control }: { control: Control<{ email: string }> }) {
  const { errors } = useFormState({ control, name: 'email' });
  const message = errors.email?.message;
  return message ? <p role="alert">{message}</p> : null;
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Mapping `FieldErrors` to a Flat `string[]` in `model/`</summary>

Write a pure helper that flattens nested `errors` messages for `PureErrorSummary`.

```ts
export function collectErrorMessages(errors: Record<string, unknown>): string[] {
  const messages: string[] = [];
  for (const val of Object.values(errors)) {
    if (!val || typeof val !== 'object') continue;
    if ('message' in val && typeof (val as { message?: unknown }).message === 'string') {
      messages.push((val as { message: string }).message);
    } else {
      messages.push(...collectErrorMessages(val as Record<string, unknown>));
    }
  }
  return messages;
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Detecting Proxy Over-Subscription in Code Review</summary>

Identify why `const { formState } = useForm(); return <Debug data={{ ...formState }} />;` hurts performance and fix it to read only `isDirty` and `isValid`.

```ts
const {
  formState: { isDirty, isValid },
} = useForm({ mode: 'onChange' });
return { isDirty, isValid };
```
</details>

---

**Navigation:** [← Previous: Controller and useController](./11-controller-and-usecontroller.md) | [Module Index](./README.md) | [Next: watch, useWatch, and getValues Compared →](./13-watch-usewatch-getvalues-compared.md)
