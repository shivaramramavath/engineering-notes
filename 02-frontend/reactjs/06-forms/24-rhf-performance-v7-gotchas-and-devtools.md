# RHF Performance, v7 Gotchas, and DevTools

- **Topic**: `06-forms`
- **React version**: React 19.3 (with React Hook Form 7.93 + React Compiler 1.0)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, React Hook Form 7.93, ESLint 10.16 (`eslint-plugin-react-hooks` 7.1.1)
- **Bundle / compiler notes**: RHF core is ~9 KB gzipped; React Compiler 1.0 flags `watch()` with `react-hooks/incompatible-library` and skips memoizing that hook—prefer `useWatch` or `watch(callback)` + isolated `model/` hooks.

---

## 1. Concept Overview

React Hook Form v7 is fast by default because inputs are **uncontrolled** (DOM-ref backed) and `formState` uses a **Proxy** to track only the properties your component reads. Yet real-world codebases still hit subtle performance cliffs and v7 gotchas:
- Calling `watch()` at the top of a large form re-renders the entire tree on every keystroke.
- Passing `register()` options that create/read refs during render triggers `react-hooks/refs` in React 19's compiler lint.
- Mixing `value` + `register()` turns an uncontrolled input into a broken hybrid.
- `@hookform/devtools` (`<DevTool control={control} />`) inspects live RHF state in dev without polluting production bundles.

```text
Keystroke ──▶ DOM <input> (uncontrolled)
                 ├── Normal: 0 React re-renders
                 ├── useWatch({ name, control }): re-renders ONLY subscribed adapter/field
                 └── top-level watch(): re-renders ENTIRE form component!
```

---

## 2. Key Mechanics & Architecture

1. **`formState` Proxy**: Reading `formState.errors` subscribes to `errors`; reading `formState.isDirty` subscribes to `isDirty`. Always destructure or read only what you need *during render* (or read `formState.isDirty` inside `model/`).
2. **`watch()` vs `useWatch()` vs `getValues()`**:
   - `getValues()`: Reads current values imperatively (event handlers/effects) with **zero** re-renders.
   - `watch(callback)` in `useEffect`: Subscribes to changes with **zero** re-renders (ideal for autosave).
   - `useWatch({ control, name })`: Subscribes reactively to a *single* field or subset, isolating re-renders.
3. **React Compiler 1.0 + `eslint-plugin-react-hooks` 7.1.1**: The compiler analyzes data flow and flags RHF's `watch()` with `react-hooks/incompatible-library` because `watch` returns mutable/un-memoizable results.

### Technical Characteristics Table

| Characteristic | Behavior in RHF 7.93 + React 19.3 |
| :--- | :--- |
| **Execution Phase** | `register` attaches DOM refs in commit; `formState` Proxy tracks reads during render |
| **Batching Semantics** | Validation/submit state updates batch automatically in React 19 |
| **StrictMode Behavior** | `useEffect` double-invocation requires `subscription.unsubscribe()` for `watch(cb)` |
| **React Compiler Impact** | `watch()` triggers `react-hooks/incompatible-library` warning; `ui/` remains memoizable |

---

## 3. Real-World Code Examples

### Real Observed React Compiler Lint Diagnostics (from `rr-scratch-workspace`)

Running `pnpm lint` (`eslint src` with `eslint-plugin-react-hooks` 7.1.1) on RHF hooks produces two concrete diagnostics:

```text
Output (pnpm lint):
model/useEditProfileViewModel.ts
  58:26  warning  Compilation Skipped: Use of incompatible library
  > 58 | const subscription = form.watch((values) => {
       |                      ^^^^ React Hook Form's `useForm()` API returns a `watch()` function which cannot be memoized safely.
  react-hooks/incompatible-library
```

And if a `register(..., { validate })` callback closes over a ref in a way the compiler flags:

```text
  50:46  error  Error: Cannot access refs during render
  react-hooks/refs
```

**Fix**: Keep `validate` pure (or validate async in `zodResolver` / `onSubmit` / `useEffect`), and isolate `form.watch(callback)` inside `model/` while keeping `ui/` 100% RHF-free so React Compiler optimizes all `ui/` components.

### `@hookform/devtools` in Development Only (Inside `model/` Container)

```tsx
// model/EditProfileContainer.tsx
import { DevTool } from '@hookform/devtools';
import { useEditProfileViewModel, type UseEditProfileDeps } from './useEditProfileViewModel';
import { ProfileFormView } from '../ui/ProfileFormView';

export function EditProfileContainer(deps: UseEditProfileDeps) {
  const { control, ...viewProps } = useEditProfileViewModel(deps);
  return (
    <>
      <ProfileFormView {...viewProps} />
      {import.meta.env.DEV ? <DevTool control={control} /> : null}
    </>
  );
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Calling `const all = watch()` at the top of a 50-field form | Subscribes the whole form to every keystroke | Use `useWatch({ control, name })` in a small `model/` adapter or `getValues()` in handlers |
| Passing `defaultValues` without all fields initialized | RHF tracks `isDirty` and `reset` against `defaultValues`; `undefined` causes uncontrolled-to-controlled warnings | Always provide explicit `defaultValues` for every field |
| Calling `reset(data)` synchronously inside render | Triggers infinite re-render loop | Call `reset(data)` in `useEffect` (when async data arrives) or `useMutation` `onSuccess` |
| Setting `value={...}` alongside `{...register('x')}` | Conflicts with RHF's uncontrolled `ref` management | Use `defaultValues` for uncontrolled inputs, or `useController` in `model/` for controlled ones |
| Shipping `<DevTool />` unconditionally in production | Adds dev UI and bundle weight for end users | Guard with `import.meta.env.DEV` so Vite tree-shakes it in production builds |
| Putting `useForm` inside `ui/` components | Breaks layer boundaries and prevents React Compiler from memoizing `ui/` | Keep `useForm` in `model/`; pass plain props to `ui/` |

---

## 5. React Internals: Beneath the Abstraction

RHF creates a `FormControl` object stored in a `useRef` inside `useForm()`, so `control` identity never changes across renders. `formState` is wrapped in a `Proxy` (`createFormControl` → `getProxyFormState`) that records which keys (`errors`, `isDirty`, `isSubmitting`) were accessed during render. Only state transitions on those accessed keys trigger `setFormState` re-renders.

---

## 6. Performance, Bundling & React Compiler

- **Bundle size**: `react-hook-form` is ~9 KB gzipped with zero runtime dependencies. Guarding `@hookform/devtools` with `import.meta.env.DEV` lets Vite 8 / Rolldown dead-code-eliminate DevTools from production bundles.
- **React Compiler 1.0**: Even when `useEditProfileViewModel` is skipped by the compiler due to `watch()`, every `ui/` component (`ProfileFormView`, `TextInput`, `Select`) is still compiled and auto-memoized because `ui/` has zero RHF imports.

---

## 7. Accessibility (a11y) & Usability

- Avoid `mode: 'onChange'` on complex async validators—rapidly toggling error messages on every keystroke floods screen readers with `role="alert"` announcements. Prefer `mode: 'onBlur'` or `mode: 'onTouched'` for inline feedback.
- Ensure `<DevTool />` is strictly `import.meta.env.DEV` so its floating dev panel never appears in production or interferes with keyboard navigation for real users.

---

## 8. Testing & Verification Patterns

Run ESLint (`eslint-plugin-react-hooks` 7.1.1) + `depcruise` + `vitest` in CI to catch both React Compiler ref violations and architecture boundary leaks:

```bash
pnpm typecheck && pnpm lint && pnpm depcruise && pnpm test
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **RHF v7 + React 17** | `forwardRef` required for custom inputs | Wrap `ui/` inputs in `forwardRef` |
| **RHF v7 + React 18** | Automatic batching + StrictMode double-effects | Ensure `watch(cb)` unsubscribes on cleanup |
| **RHF v7.93 + React 19.3** | Native `ref` prop + React Compiler 1.0 diagnostics | Remove `forwardRef`; isolate `watch()` in `model/` |

---

## 10. Security & Hardening

- Never expose `@hookform/devtools` in production builds (`import.meta.env.DEV` guard), as it displays live form values including PII.
- Always re-validate submitted payloads on the server—client-side `zodResolver` is a UX optimization, not a security boundary.

---

## 11. Real-World Case Study

A logistics platform profiled a 60-field shipment form suffering 80ms keystroke lag. The culprit was a single `const values = watch()` at the top of the form used only to compute a total weight badge. Moving `useWatch({ control, name: 'items' })` into a dedicated `model/useTotalWeight` hook cut keystroke render time from 80ms to <2ms.

---

## 12. Interview Q&A

<details>
<summary>1. How does RHF avoid re-rendering the entire form on every keystroke?</summary>

Registered inputs are uncontrolled (managed via DOM `ref`s), and `formState` is a `Proxy` that only triggers re-renders when a property your component actually read (like `errors` or `isDirty`) changes.
</details>

<details>
<summary>2. What is the difference between watch(), useWatch(), and getValues()?</summary>

`getValues()` reads values imperatively without subscribing. `watch()` subscribes the calling component/hook (or runs a callback without re-rendering when passed a function). `useWatch()` isolates reactive subscriptions to a specific child/adapter hook.
</details>

<details>
<summary>3. Why does React Compiler 1.0 warn on form.watch()?</summary>

`eslint-plugin-react-hooks` 7.1.1 includes `react-hooks/incompatible-library`, which detects that RHF's `watch()` returns mutable state that cannot be safely memoized. The compiler skips memoizing that hook while still optimizing downstream `ui/` components.
</details>

<details>
<summary>4. Why must defaultValues include every field in the form?</summary>

RHF computes `isDirty`, `dirtyFields`, and `reset()` diffs against `defaultValues`. Missing keys can leave `isDirty` inaccurate or cause `undefined` → string transitions.
</details>

<details>
<summary>5. How do you safely include @hookform/devtools in a Vite app?</summary>

Render `{import.meta.env.DEV ? <DevTool control={control} /> : null}` inside the `model/` container so Vite tree-shakes DevTools out of production builds.
</details>

<details>
<summary>6. Why is mode: 'onTouched' often better than mode: 'onChange'?</summary>

`onTouched` validates after the user leaves a field for the first time, then re-validates on change as they fix it—avoiding premature error messages and excessive screen-reader alerts while typing.
</details>

<details>
<summary>7. What happens if you call form.reset(data) during render?</summary>

`reset()` updates `formState` and triggers a re-render, creating an infinite render loop. Always call `reset()` inside `useEffect` or an event/mutation callback.
</details>

<details>
<summary>8. How does our layered architecture protect React Compiler optimization?</summary>

By keeping `useForm()` inside `model/` and passing plain props to `ui/`, React Compiler can still auto-memoize 100% of `ui/` components even when a `model/` hook uses `watch()`.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Replace top-level watch() with getValues() in a submit handler</summary>

Avoid unnecessary re-renders by reading values imperatively on button click.

```ts
function onPreviewClick() {
  const snapshot = form.getValues();
  console.log(snapshot);
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Guard DevTool with import.meta.env.DEV</summary>

Render `<DevTool control={control} />` only in development mode.

```tsx
{import.meta.env.DEV ? <DevTool control={control} /> : null}
```
</details>

<details>
<summary>Exercise 3 (Medium): Isolate a computed total with useWatch in model/</summary>

Create `useOrderTotal(control)` using `useWatch` so the main form doesn't re-render when `items` change.

```ts
import { useWatch, type Control } from 'react-hook-form';

export function useOrderTotal(control: Control<{ items: { qty: number }[] }>) {
  const items = useWatch({ control, name: 'items' });
  return (items ?? []).reduce((sum, item) => sum + (Number(item?.qty) || 0), 0);
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Reset form safely when async server data loads</summary>

Use `values` option in `useForm` (RHF v7.41+) or `useEffect` with `reset(serverData)`.

```ts
useForm<ProfileFormValues>({
  values: serverProfile, // RHF automatically syncs when serverProfile updates
  resetOptions: { keepDirtyValues: true },
});
```
</details>

<details>
<summary>Exercise 5 (Hard): Profile re-renders with React Profiler</summary>

Wrap `ProfileFormView` in `<Profiler id="ProfileForm" onRender={...}>` in a dev test to verify typing in `fullName` produces 0 re-renders when `watch()` is not called at top level.

```tsx
<Profiler id="ProfileForm" onRender={(id, phase, actualDuration) => {
  console.log({ id, phase, actualDuration });
}}>
  <ProfileFormView {...vm} />
</Profiler>
```
</details>

<details>
<summary>Exercise 6 (Hard): Fix a react-hooks/refs lint error in register() validate</summary>

Move an async validation helper out of inline `register()` options if it references a ref, or handle it in `onSubmit` / `zodResolver`.

```ts
// Clean: validate in zodResolver or async submit handler without touching refs during render
const onSubmit = form.handleSubmit(async (values) => {
  const available = await api.checkUsername(values.username);
  if (!available) {
    form.setError('username', { message: 'Username already taken' });
    return;
  }
  mutation.mutate(values);
});
```
</details>

---

**Navigation:** [← Previous: Testing RHF Forms](./23-testing-rhf-forms.md) | [Module Index](./README.md) | Next: —
