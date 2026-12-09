# Dirty, Touched, and the Unsaved-Changes Guard

- **Topic**: `06-forms`
- **React version**: React 19.3 (React Hook Form 7.93, React Router 8.5)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, React Hook Form 7.93, Zod 4.6
- **Bundle / compiler notes**: Both `beforeunload` and router navigation blockers (`useBlocker`) belong in `model/`; `ui/` only renders a pure confirmation dialog (`isOpen`, `onConfirm`, `onCancel`).

---

## 1. Concept Overview

Users editing a long profile or settings form often click a sidebar link or close the browser tab by mistake. Protecting against accidental data loss requires understanding RHF's interaction flags (`isDirty`, `dirtyFields`, `touchedFields`, `isSubmitted`) and wiring two complementary guards in `model/`:
1. **Browser tab/reload guard (`beforeunload`)**: Triggers the browser's native `"Leave site?"` prompt when `isDirty` is `true`.
2. **In-app SPA navigation guard (`useBlocker`)**: Intercepts client-side route transitions (React Router v8 / TanStack Router) and drives a pure `ui/` confirmation modal.

```text
formState.isDirty === true
  ├── Browser tab close / reload ──▶ window 'beforeunload' (preventDefault)
  └── In-app route link click    ──▶ useBlocker({ when: isDirty }) in model/
                                       └─▶ ui/PureUnsavedDialog (isOpen, onStay, onLeave)
```

### When to Use
- Edit screens, multi-section settings, and long drafts where losing unsaved edits is costly.

### When NOT to Use
- Search bars, filter forms, or instant-auto-save editors (where every change is already persisted).

---

## 2. Key Mechanics & Architecture

| Flag | Meaning | Common Pitfall |
| :--- | :--- | :--- |
| **`isDirty`** | `true` if **any** field differs from `defaultValues` | Requires `defaultValues` to be defined for all fields! |
| **`dirtyFields`** | Deep map `{ email: true, items: [{ sku: true }] }` of modified fields | Ideal for `PATCH` payloads—send only changed fields! |
| **`touchedFields`** | Deep map of fields the user has focused and **blurred** | Useful for showing errors only after blur (`touchedFields.email && errors.email`). |
| **`isSubmitted` / `isSubmitSuccessful`** | Tracks whether `handleSubmit` has been invoked / resolved without error | Disable the unsaved-changes guard while `isSubmitSuccessful` or navigating right after save. |

### Technical Characteristics Table

| Characteristic | Behavior in React Hook Form 7.93 + React 19.3 |
| :--- | :--- |
| **Execution Phase** | `isDirty` updates synchronously on `onChange` when a value diverges from `_defaultValues`; `touchedFields` updates on `onBlur`. |
| **Batching Semantics** | `formState` Proxy emits `isDirty` only if `isDirty` was read during render. |
| **StrictMode Behavior** | `useEffect` registering `window.addEventListener('beforeunload', ...)` cleans up on unmount/remount in dev. |
| **React Compiler Impact** | Keep `useBlocker` and `useFormState` in `model/`; pass plain booleans (`isPromptOpen`) and callbacks (`onConfirmLeave`, `onCancelLeave`) to `ui/`. |

---

## 3. Real-World Code Examples

### Layered Unsaved-Changes Guard (`model/` + Pure `ui/` Modal)

```tsx
// ui/PureUnsavedChangesDialog.tsx (UI only: props in, events out)
export interface PureUnsavedChangesDialogProps {
  isOpen: boolean;
  onStay: () => void;
  onLeave: () => void;
}

export function PureUnsavedChangesDialog({ isOpen, onStay, onLeave }: PureUnsavedChangesDialogProps) {
  if (!isOpen) return null;
  return (
    <div role="alertdialog" aria-modal="true" aria-labelledby="unsaved-title">
      <h2 id="unsaved-title">Unsaved changes</h2>
      <p>You have unsaved edits. Leave without saving?</p>
      <button type="button" onClick={onStay}>
        Stay on page
      </button>
      <button type="button" onClick={onLeave}>
        Leave without saving
      </button>
    </div>
  );
}
```

```ts
// model/useUnsavedChangesGuard.ts (browser + router guard in model/)
import { useEffect } from 'react';
import { useBlocker } from 'react-router';

export function useUnsavedChangesGuard(shouldBlock: boolean) {
  useEffect(() => {
    if (!shouldBlock) return;
    const handleBeforeUnload = (event: BeforeUnloadEvent) => {
      event.preventDefault();
    };
    window.addEventListener('beforeunload', handleBeforeUnload);
    return () => window.removeEventListener('beforeunload', handleBeforeUnload);
  }, [shouldBlock]);

  const blocker = useBlocker(shouldBlock);

  return {
    isPromptOpen: blocker.state === 'blocked',
    onStay: () => blocker.reset?.(),
    onLeave: () => blocker.proceed?.(),
  };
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
| Checking `Object.keys(dirtyFields).length > 0` instead of `isDirty` | If a user edits a field and reverts it back to its `defaultValue`, `isDirty` is `false` (or `dirtyFields` may have nested `false` keys) | Always use `formState.isDirty` for the unsaved-changes guard |
| Calling `useBlocker` or `window.addEventListener('beforeunload')` inside `ui/` | Violates `ui/` layer boundary (`no-restricted-imports` forbids `react-router` in `ui/`) | Put `useUnsavedChangesGuard` in `model/` and pass `{ isOpen, onStay, onLeave }` to `ui/` |
| Navigating immediately after `await onSave()` while `isDirty` is still `true` | `blocker` intercepts the post-save redirect! | Call `reset(savedData)` *before* `navigate(...)`, or pass `shouldBlock = isDirty && !isSubmitSuccessful` |
| Omitting `defaultValues` on `useForm` | RHF cannot compare current values against `undefined` reliably, breaking `isDirty` | Define every field in `defaultValues` |
| Setting a custom text string on `event.returnValue` expecting browsers to display it | Modern browsers ignore custom `beforeunload` strings for security and show a standard prompt | Simply call `event.preventDefault()` |
| Confusing `touchedFields` with `dirtyFields` | Focusing and blurring an input without typing sets `touchedFields` to `true`, even though `dirtyFields` is `false` | Use `touchedFields` for blur-based error visibility, and `dirtyFields`/`isDirty` for unsaved-changes detection |

---

## 5. React Internals: Beneath the Abstraction

- **`isDirty` computation**: RHF performs a deep equality check between `_formValues` and `_defaultValues` whenever a registered or controlled field changes. If a user changes `'A'` → `'B'` → `'A'`, `isDirty` returns to `false`.
- **`touchedFields`**: Updated on `onBlur` (or `setValue(name, val, { shouldTouch: true })`). Never reverts to `false` until `reset()`.

---

## 6. Performance, Bundling & React Compiler

- **Isolate `isDirty` if needed**: If only the guard and Save bar need `isDirty`, read `useFormState({ control })` inside a small `model/` guard container rather than the root form hook.
- **Partial `PATCH` payloads**: Using `dirtyFields` to extract only modified keys reduces JSON payload size on large forms.

---

## 7. Accessibility (a11y) & Usability

- **Modal semantics**: `PureUnsavedChangesDialog` uses `role="alertdialog"`, `aria-modal="true"`, and `aria-labelledby="unsaved-title"`.
- **Focus management**: Focus the `"Stay on page"` button when the dialog opens and restore focus to the trigger if the user cancels navigation.

---

## 8. Testing & Verification Patterns

Test `PureUnsavedChangesDialog` with `isOpen={true}` and `vi.fn()` handlers (`onStay`, `onLeave`). Test `useUnsavedChangesGuard` in `model/` with `renderHook` + a MemoryRouter/data router stub or mocked `beforeunload` event.

---

## 9. Version History & Migration (React 17 → 18 → 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | React Router v5 `<Prompt>` / v6 unstable `useBlocker` | Required custom history wrappers. |
| **React 18** | React Router v6.19+ / v7 stabilized `useBlocker` with Data Routers | Pass boolean or predicate `(tx) => ...` to `useBlocker`. |
| **React 19.3** | React Router v8.5 `useBlocker` + RHF 7.93 `isDirty` | Keep `useBlocker` in `model/`, `PureUnsavedChangesDialog` in `ui/`. |

---

## 10. Security & Hardening

- **Browser `beforeunload` restriction**: Browsers only show the `beforeunload` confirmation if the user has interacted with the page (sticky user activation) and never allow custom text (preventing phishing prompts).
- **Avoid leaking form data in URL params**: Keep unsaved edits in RHF memory (or encrypted/scoped session drafts), not query strings.

---

## 11. Real-World Case Study

In a medical intake form, users frequently clicked the app's top-bar `"Dashboard"` link after filling out 15 fields, losing all progress. Adding `useUnsavedChangesGuard(isDirty && !isSubmitSuccessful)` in `model/` wired to `PureUnsavedChangesDialog` in `ui/` prevented accidental exits—and calling `reset(saved)` before `navigate('/dashboard')` ensured legitimate saves redirected without a false-positive prompt.

---

## 12. Interview Q&A

<details>
<summary>1. What is the difference between `dirtyFields` and `touchedFields`?</summary>

`dirtyFields` tracks fields whose current value differs from `defaultValues`. `touchedFields` tracks fields the user has focused and blurred, regardless of whether the value changed.
</details>

<details>
<summary>2. What happens to `isDirty` if a user types `"abc"` and then deletes back to the original `defaultValue`?</summary>

`isDirty` returns to `false` because RHF compares current values against `_defaultValues`.
</details>

<details>
<summary>3. Why does `isDirty` fail to update if `defaultValues` is omitted from `useForm()`?</summary>

Without `defaultValues`, RHF has no baseline to compare against (`_defaultValues` is `{}`), causing `isDirty` comparisons to be unreliable.
</details>

<details>
<summary>4. Why does `useBlocker` trigger a false-positive modal right after a successful form submit?</summary>

If you call `navigate('/next')` before `reset(savedData)` runs, `isDirty` is still `true`. Either `reset(savedData)` before navigating or pass `isDirty && !isSubmitSuccessful` to the guard.
</details>

<details>
<summary>5. Why do modern browsers ignore custom messages in `beforeunload`?</summary>

To prevent malicious sites from spoofing system dialogs. Calling `event.preventDefault()` triggers the browser's standardized confirmation dialog.
</details>

<details>
<summary>6. How do you build a `PATCH` payload containing only modified fields?</summary>

Iterate over `Object.keys(dirtyFields)` in `model/` (filtering where `dirtyFields[key]` is truthy) and pick only those keys from the submitted `data` object.
</details>

<details>
<summary>7. Where should `useBlocker` and `window.addEventListener('beforeunload')` live in our layered architecture?</summary>

In `model/` (e.g., `useUnsavedChangesGuard.ts`). `ui/` must never import `react-router` or attach global window listeners.
</details>

<details>
<summary>8. How can you mark a field dirty programmatically via `setValue`?</summary>

Pass `{ shouldDirty: true }` (and optionally `{ shouldTouch: true, shouldValidate: true }`) as the third argument to `setValue(name, value, options)`.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Pure `UnsavedChangesDialog` Component</summary>

Render `PureUnsavedChangesDialog` only when `isOpen` is `true`, using `role="alertdialog"`.

```tsx
export function PureUnsavedChangesDialog({
  isOpen,
  onStay,
  onLeave,
}: {
  isOpen: boolean;
  onStay: () => void;
  onLeave: () => void;
}) {
  if (!isOpen) return null;
  return (
    <div role="alertdialog" aria-modal="true">
      <p>Discard unsaved changes?</p>
      <button type="button" onClick={onStay}>Stay</button>
      <button type="button" onClick={onLeave}>Leave</button>
    </div>
  );
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Marking a Field Dirty and Touched Programmatically</summary>

Update `email` via `setValue` while updating `isDirty` and `touchedFields`.

```ts
setValue('email', 'alex@example.com', {
  shouldDirty: true,
  shouldTouch: true,
  shouldValidate: true,
});
```
</details>

<details>
<summary>Exercise 3 (Medium): Extracting Dirty-Only `PATCH` Payload in `domain/`</summary>

Write a pure helper in `domain/` that extracts only changed top-level fields.

```ts
export function pickDirtyFields<T extends Record<string, unknown>>(
  data: T,
  dirtyFields: Partial<Record<keyof T, boolean>>
): Partial<T> {
  const patch: Partial<T> = {};
  for (const key of Object.keys(dirtyFields) as Array<keyof T>) {
    if (dirtyFields[key]) {
      patch[key] = data[key];
    }
  }
  return patch;
}
```
</details>

<details>
<summary>Exercise 4 (Medium): `beforeunload` Guard Hook in `model/`</summary>

Implement `useBeforeUnload(isDirty)` with proper cleanup.

```ts
useEffect(() => {
  if (!isDirty) return;
  const onBeforeUnload = (e: BeforeUnloadEvent) => e.preventDefault();
  window.addEventListener('beforeunload', onBeforeUnload);
  return () => window.removeEventListener('beforeunload', onBeforeUnload);
}, [isDirty]);
```
</details>

<details>
<summary>Exercise 5 (Hard): Post-Submit Redirect Without False-Positive Blocker</summary>

Ensure saving and redirecting to `/profile` does not trigger the unsaved-changes dialog.

```ts
const guard = useUnsavedChangesGuard(isDirty && !isSubmitSuccessful);
const submit = handleSubmit(async (data) => {
  const saved = await api.save(data);
  reset(saved);
  navigate('/profile');
});
```
</details>

<details>
<summary>Exercise 6 (Hard): Unit Testing `PureUnsavedChangesDialog`</summary>

Verify `onStay` and `onLeave` callbacks fire when buttons are clicked.

```tsx
const onStay = vi.fn();
const onLeave = vi.fn();
render(<PureUnsavedChangesDialog isOpen onStay={onStay} onLeave={onLeave} />);
await userEvent.click(screen.getByRole('button', { name: /leave/i }));
expect(onLeave).toHaveBeenCalledTimes(1);
```
</details>

---

**Navigation:** [← Previous: Default Values, reset(), and Async Defaults](./16-default-values-reset-and-async-defaults.md) | [Module Index](./README.md) | [Next: FormContext vs Prop Passing with UI-Only Fields →](./18-form-context-vs-prop-passing-with-ui-only-fields.md)
