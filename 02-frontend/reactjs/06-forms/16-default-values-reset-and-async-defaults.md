# Default Values, `reset()`, and Async Server Defaults

- **Topic**: `06-forms`
- **React version**: React 19.3 (React Hook Form 7.93, Zod 4.6)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, React Hook Form 7.93, Zod 4.6
- **Bundle / compiler notes**: `defaultValues` is cached on mount; use `values` for reactive TanStack Query synchronization or `reset(data, options)` for explicit imperatively-loaded snapshots.

---

## 1. Concept Overview

Loading an edit form with existing server data is one of the most common sources of subtle RHF bugs. Developers pass `defaultValues: data` from an async `useQuery` hook—only to find the inputs stay blank because `data` was `undefined` on the first render and `defaultValues` is **only read once on mount**.

RHF provides three distinct mechanisms for initializing and updating form baselines:
1. **`defaultValues`** (object or `async () => T`): Cached once on initial mount (or awaited once if async); sets the baseline for `isDirty` and `reset()`.
2. **`values`** (reactive prop): Syncs external state (e.g., TanStack Query `data`) into the form whenever `values` changes, without needing `useEffect(() => reset(data))`.
3. **`reset(nextValues?, options?)`**: Imperatively updates form values and/or baseline, with fine-grained flags (`keepDirty`, `keepErrors`, `keepDefaultValues`).

```text
Data arrives from api/ / TanStack Query
  ├── Option A: useForm({ values: query.data, resetOptions: { keepDirtyValues: true } })
  ├── Option B: useForm({ defaultValues: async () => api.fetchProfile() })
  └── Option C: reset(serverData) in model/ after mutation save
```

### When to Use
- **`defaultValues` (object)**: Static initial values known synchronously on mount.
- **`defaultValues: async () => ...`**: One-shot async load when not using TanStack Query.
- **`values` + `resetOptions`**: Reactive sync with TanStack Query `useQuery` / `useSuspenseQuery`.
- **`reset(savedData)`**: Resetting `isDirty` to `false` after a successful `PUT`/`PATCH` mutation.

### When NOT to Use
- Passing `values={...}` and calling `reset()` in a `useEffect` simultaneously (redundant and causes double resets).

---

## 2. Key Mechanics & Architecture

1. **`defaultValues` is cached**: Changing the object passed to `defaultValues` on subsequent renders has **no effect** until `reset()` is called.
2. **Async `defaultValues`**: `useForm({ defaultValues: async () => api.fetchProfile() })` populates the form once the Promise resolves and sets `formState.isLoading = true` while pending (different from `isSubmitting`).
3. **Reactive `values`**: Passing `values: query.data` (with `defaultValues` as fallback) automatically updates the form whenever `query.data` refetches. Add `resetOptions: { keepDirtyValues: true }` so background refetches don't clobber fields the user is actively editing!
4. **`reset(nextValues, options)`**:
   - `reset()` (no args): Restores `defaultValues` and clears `isDirty`, `dirtyFields`, `touchedFields`, and `errors`.
   - `reset(newData)`: Updates both current values **and** `defaultValues` to `newData`, setting `isDirty: false`.
   - `reset(newData, { keepDirtyValues: true })`: Preserves user-edited fields while updating untouched fields.

### Technical Characteristics Table

| Characteristic | Behavior in React Hook Form 7.93 + React 19.3 |
| :--- | :--- |
| **Execution Phase** | `defaultValues` (sync) initializes `_defaultValues` on first render; async `defaultValues` resolves in an internal effect and updates `isLoading`; `values` syncs on prop change. |
| **Batching Semantics** | `reset()` updates DOM refs + `_formValues` + `formState` in a single batched notification. |
| **StrictMode Behavior** | Async `defaultValues` may invoke the loader twice in dev StrictMode; keep `api.fetchProfile()` idempotent. |
| **React Compiler Impact** | Pass stable fallback `defaultValues` (e.g. module-level `EMPTY_PROFILE` constant) so `values ?? EMPTY_PROFILE` doesn't churn references. |

---

## 3. Real-World Code Examples

### Layered `api/` + `model/` Sync with `values` & `reset`

```ts
// domain/profileSchema.ts
import { z } from 'zod';

export const ProfileSchema = z.object({
  displayName: z.string().min(2, 'Display name is required'),
  email: z.string().email('Invalid email'),
});

export type ProfileInput = z.infer<typeof ProfileSchema>;
export const EMPTY_PROFILE: ProfileInput = { displayName: '', email: '' };
```

```ts
// model/useEditProfileViewModel.ts (RHF + TanStack Query in model/, never in ui/)
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { EMPTY_PROFILE, ProfileSchema, type ProfileInput } from '../domain/profileSchema';

export function useEditProfileViewModel(
  serverProfile: ProfileInput | undefined,
  isQueryLoading: boolean,
  onSave: (data: ProfileInput) => Promise<ProfileInput>
) {
  const {
    register,
    handleSubmit,
    reset,
    formState: { errors, isDirty, isSubmitting },
  } = useForm<ProfileInput>({
    resolver: zodResolver(ProfileSchema),
    defaultValues: EMPTY_PROFILE,
    values: serverProfile,
    resetOptions: { keepDirtyValues: true },
  });

  const submit = handleSubmit(async (data) => {
    const saved = await onSave(data);
    reset(saved); // New baseline -> isDirty becomes false
  });

  return {
    isLoading: isQueryLoading,
    isDirty,
    isSubmitting,
    displayNameField: { ...register('displayName'), error: errors.displayName?.message },
    emailField: { ...register('email'), error: errors.email?.message },
    discardChanges: () => reset(serverProfile ?? EMPTY_PROFILE),
    submit,
  };
}
```

### Real Verification Output (Scratch Workspace)

```text
$ vitest run src/features/rhf-deep-dive/rhfDeepDive.test.tsx
 ✓ src/features/rhf-deep-dive/rhfDeepDive.test.tsx (3 tests) 370ms
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Passing `defaultValues: query.data` when `query.data` starts `undefined` | `defaultValues` is cached on mount and ignores later `query.data` updates | Pass `defaultValues: EMPTY_PROFILE` + `values: query.data` |
| Calling `reset()` *inside* `onSubmit` synchronously while `isSubmitting` is active | RHF warns/races if `reset` runs before `handleSubmit` finishes | `await onSave(data)` first, then call `reset(saved)` (or reset in `useEffect` on `isSubmitSuccessful`) |
| Omitting `keepDirtyValues: true` with `values` + TanStack Query | Background `refetchOnWindowFocus` wipes out the user's unsaved edits! | Pass `resetOptions: { keepDirtyValues: true }` |
| Passing `defaultValues: { email: undefined }` | Controlled inputs (`useController`) warn about `undefined` → `string` transition | Always initialize every field with a defined default (`''`, `false`, `[]`) |
| Calling `reset()` without arguments expecting it to clear to empty strings after `reset(serverData)` | `reset(serverData)` updated `defaultValues` to `serverData` | Pass `reset(EMPTY_PROFILE)` explicitly if you want blank fields |
| Fetching default values inside `ui/` with `useEffect` | Violates `ui/` layer boundary | Fetch via `api/` + `useQuery` (or async `defaultValues`) inside `model/` |

---

## 5. React Internals: Beneath the Abstraction

When `values` changes by reference (`Object.is(prevValues, nextValues)` is `false`), RHF runs an internal effect that compares `values` against `_defaultValues` and invokes `reset(values, resetOptions)`.
- With `keepDirtyValues: true`, RHF checks `dirtyFields` before overwriting each field: untouched fields receive the new server value, while dirty fields keep the user's in-progress input.
- `resetField('email')` resets only a single field path to its `defaultValues.email` without touching sibling fields.

---

## 6. Performance, Bundling & React Compiler

- **Stable `values` reference**: Passing an inline object literal `values={{ name: user?.name ?? '' }}` creates a new object every render, triggering RHF's internal `values` comparison on every render! Memoize or pass `query.data` directly (TanStack Query returns a referentially stable object between renders).

---

## 7. Accessibility (a11y) & Usability

- **Loading skeleton vs disabled inputs**: While `formState.isLoading` (from async `defaultValues`) or `isQueryLoading` is `true`, render a pure `ui/` loading skeleton rather than flashing empty inputs that suddenly jump with text.
- **Announcing Discard**: After `discardChanges()`, announce `"Changes discarded"` via a polite live region if triggered from a toolbar button.

---

## 8. Testing & Verification Patterns

Test `useEditProfileViewModel` with `renderHook` + `rerender`: start with `serverProfile = undefined`, rerender with `{ displayName: 'Alex', email: 'alex@example.com' }`, and assert `isDirty === false` and field values sync.

---

## 9. Version History & Migration (React 17 → 18 → 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Manual `useEffect(() => { if (data) reset(data); }, [data, reset])` required | Still works, but verbose. |
| **React 18** | RHF v7.41+ added `values` & async `defaultValues` + `formState.isLoading` | Replace manual `useEffect` + `reset` with `values` + `resetOptions`. |
| **React 19.3** | Same RHF 7.93 APIs; pairs cleanly with `useSuspenseQuery` | With `useSuspenseQuery`, `data` is guaranteed defined on mount so `defaultValues: data` works directly. |

---

## 10. Security & Hardening

- **Never prefill sensitive secrets in `defaultValues`**: Fields like `password` or `apiSecret` should always default to `''`—never load hashed or masked secrets into form state where they could be re-submitted.

---

## 11. Real-World Case Study

An admin user-editor page suffered from a bug where switching tabs and returning triggered TanStack Query's `refetchOnWindowFocus`, silently erasing unsaved form edits via `useEffect(() => reset(data))`. Replacing the `useEffect` with `values: data` and `resetOptions: { keepDirtyValues: true }` in `model/` preserved in-progress edits while still updating untouched fields.

---

## 12. Interview Q&A

<details>
<summary>1. Why does `defaultValues: query.data` leave inputs blank when `query.data` loads asynchronously?</summary>

`defaultValues` is only read and cached on the first render. If `query.data` is `undefined` on mount, later updates to `query.data` are ignored by `defaultValues`. Use `values: query.data` (with a static fallback `defaultValues`) or `reset(query.data)`.
</details>

<details>
<summary>2. What is the difference between `defaultValues` and `values` in `useForm`?</summary>

`defaultValues` initializes the form once on mount. `values` is reactive: whenever the `values` reference changes, RHF automatically syncs the form to the new data.
</details>

<details>
<summary>3. Why should you pair `values` with `resetOptions: { keepDirtyValues: true }`?</summary>

It prevents background refetches (like TanStack Query's `refetchOnWindowFocus`) from overwriting fields the user has already edited, while still updating untouched fields.
</details>

<details>
<summary>4. What does `reset(savedData)` do after a successful form submission?</summary>

It sets both the current form values and the new `defaultValues` baseline to `savedData`, resetting `isDirty` back to `false` so the Save button and unsaved-changes guard clear.
</details>

<details>
<summary>5. What happens if you pass an inline object literal to `values={{ ... }}`?</summary>

A new object reference is created on every render, causing RHF to re-evaluate `values` on every render. Pass a referentially stable object (such as `query.data`).
</details>

<details>
<summary>6. How does `formState.isLoading` differ from `formState.isSubmitting`?</summary>

`isLoading` is `true` while an async `defaultValues` function is resolving on mount; `isSubmitting` is `true` while `handleSubmit` is executing.
</details>

<details>
<summary>7. How do you reset only one field without clearing the rest of the form?</summary>

Call `resetField('email')` (optionally with `{ defaultValue, keepDirty, keepError, keepTouched }`).
</details>

<details>
<summary>8. When is `defaultValues: data` safe to use directly with TanStack Query?</summary>

When using `useSuspenseQuery`, because Suspense guarantees `data` is already resolved before the form component mounts for the first time.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Stable Fallback `defaultValues`</summary>

Fix `useForm({ defaultValues: asyncData })` by adding a module-level `EMPTY_PROFILE` fallback and `values: asyncData`.

```ts
const EMPTY_PROFILE = { displayName: '', email: '' };
const form = useForm({ defaultValues: EMPTY_PROFILE, values: asyncData });
```
</details>

<details>
<summary>Exercise 2 (Easy): Resetting Only One Field</summary>

Reset `couponCode` back to its default without losing `email` or `items`.

```ts
resetField('couponCode');
```
</details>

<details>
<summary>Exercise 3 (Medium): Async `defaultValues` Loader with `isLoading`</summary>

Load profile defaults via `api.fetchProfile()` directly in `useForm` and expose `isLoading` to `ui/`.

```ts
const { formState: { isLoading } } = useForm({
  defaultValues: () => api.fetchProfile(),
});
```
</details>

<details>
<summary>Exercise 4 (Medium): Preserving Dirty Edits During Background Refetch</summary>

Configure `resetOptions` so a background query refetch updates untouched fields without erasing user edits.

```ts
useForm({
  defaultValues: EMPTY_PROFILE,
  values: query.data,
  resetOptions: { keepDirtyValues: true },
});
```
</details>

<details>
<summary>Exercise 5 (Hard): Post-Save Baseline Reset</summary>

In `model/`, save the form via `api.updateProfile(data)` and reset the baseline to the returned server entity.

```ts
const submit = handleSubmit(async (data) => {
  const updated = await api.updateProfile(data);
  reset(updated);
});
```
</details>

<details>
<summary>Exercise 6 (Hard): `renderHook` Test for Async `values` Sync</summary>

Verify `useEditProfileViewModel` updates when `serverProfile` transitions from `undefined` to `{ displayName: 'Sam', email: 'sam@acme.io' }`.

```ts
const { result, rerender } = renderHook(
  ({ profile }) => useEditProfileViewModel(profile, false, async (d) => d),
  { initialProps: { profile: undefined as ProfileInput | undefined } }
);
rerender({ profile: { displayName: 'Sam', email: 'sam@acme.io' } });
expect(result.current.isDirty).toBe(false);
```
</details>

---

**Navigation:** [← Previous: Async Validation and Debouncing](./15-async-validation-and-debouncing.md) | [Module Index](./README.md) | [Next: Dirty, Touched, and Unsaved-Changes Guard →](./17-dirty-touched-and-unsaved-changes-guard.md)
