# RHF with TanStack Query Mutations in a View-Model

- **Topic**: `06-forms`
- **React version**: React 19.3 (with RHF 7.93 + TanStack Query 5.108)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, React Hook Form 7.93, TanStack Query 5.108, Zod 4.6
- **Bundle / compiler notes**: Both `useForm` and `useMutation` live strictly inside `model/`; `ui/` receives only `isSubmitting`, `submitError`, and `onSubmit`.

---

## 1. Concept Overview

In real applications, submitting a form triggers a server mutation: loading states, retries, cache invalidation (`queryClient.invalidateQueries`), and server-side validation errors. Keeping `useForm` and `useMutation` together inside `model/useEditProfileViewModel.ts` creates a single cohesive coordinator:
- `domain/` defines the Zod schema and types.
- `api/` defines the `ProfileApiClient` interface and fake/real implementations.
- `model/` composes `useForm` + `useMutation` and exposes plain props to `ui/`.
- `ui/` renders `<ProfileFormView {...vm} />` with **zero** imports from RHF or TanStack Query.

```mermaid
flowchart LR
  UI[ui/ProfileFormView] -->|onSubmit| VM[model/useEditProfileViewModel]
  VM -->|validates via| DOM[domain/profileSchema]
  VM -->|calls| TQ[useMutation]
  TQ -->|delegates to| API[api/ProfileApiClient]
```

---

## 2. Key Mechanics & Architecture

1. **Single source of pending state**: Prefer `mutation.isPending` (from TanStack Query v5) over RHF's `formState.isSubmitting` when `handleSubmit` calls `mutation.mutate(values)` synchronously, or return `await mutation.mutateAsync(values)` if you want RHF's `isSubmitting` to track the promise. Using `mutation.mutate` + `mutation.isPending` avoids unhandled promise rejections in `handleSubmit`.
2. **Resetting dirty state on success**: Call `form.reset(result.profile)` inside `useMutation`'s `onSuccess` so `formState.isDirty` returns to `false` with the newly saved server values.
3. **Mapping server errors**: Surface `mutation.error` as `submitError?: string`, or map field-level 422 errors back into RHF via `form.setError('email', { message })`.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | `handleSubmit` validates in event handler; `mutation.mutate` runs async `mutationFn` |
| **Batching Semantics** | TanStack Query v5 batches `isPending`/`error`/`data` transitions with React 19 |
| **StrictMode Behavior** | Mutations are event-driven, so StrictMode double-render does not duplicate requests |
| **React Compiler Impact** | `useEditProfileViewModel` coordinates hooks in `model/`; `ui/` stays pure and memoizable |

---

## 3. Real-World Code Examples

### `api/`: `ProfileApiClient` Interface & Fake

```ts
// api/profileApi.ts
import type { ProfileFormValues } from '../domain/profileSchema';

export interface ProfileUpdateResult {
  updatedAt: string;
  profile: ProfileFormValues;
}

export interface ProfileApiClient {
  updateProfile(values: ProfileFormValues): Promise<ProfileUpdateResult>;
}

export class FakeProfileApiClient implements ProfileApiClient {
  private readonly shouldFail: boolean;
  public calls: ProfileFormValues[] = [];

  constructor(options?: { shouldFail?: boolean }) {
    this.shouldFail = options?.shouldFail ?? false;
  }

  async updateProfile(values: ProfileFormValues): Promise<ProfileUpdateResult> {
    this.calls.push(values);
    if (this.shouldFail) {
      throw new Error('Server rejected profile update');
    }
    return { updatedAt: '2026-12-08T16:30:00.000Z', profile: values };
  }
}
```

### `model/`: Composing RHF + `useMutation`

```ts
// model/useEditProfileViewModel.ts
export function useEditProfileViewModel({
  api,
  storage,
  draftKey = 'profile-draft-v1',
  initialValues,
}: UseEditProfileDeps): ProfileFormViewProps {
  const restored = parseDraft(storage.getItem(draftKey));
  const form = useForm<ProfileFormValues>({
    resolver: zodResolver(profileSchema),
    defaultValues: restored ? { ...initialValues, ...restored } : initialValues,
  });

  const mutation = useMutation({
    mutationFn: (values: ProfileFormValues) => api.updateProfile(values),
    onSuccess: (result) => {
      storage.removeItem(draftKey);
      form.reset(result.profile);
    },
  });

  return {
    fullNameProps: form.register('fullName'),
    emailProps: form.register('email'),
    roleProps: form.register('role'),
    bioProps: form.register('bio'),
    // ...
    isSubmitting: mutation.isPending,
    submitError: mutation.error instanceof Error ? mutation.error.message : undefined,
    onSubmit: form.handleSubmit((values) => mutation.mutate(values)),
  };
}
```

```text
Output (pnpm test -- src/features/forms-demo/model/useEditProfileViewModel.test.tsx):
 ✓ src/features/forms-demo/model/useEditProfileViewModel.test.tsx (2 tests) 116ms
   - restores draft from Storage and submits via ApiClient
   - surfaces server error when ApiClient rejects
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Calling `useMutation` inside `ui/ProfileForm.tsx` | Violates `ui/` layer boundary and forces QueryClient in UI tests | Compose `useMutation` inside `model/use*ViewModel.ts` |
| Using `mutateAsync` without `try/catch` inside `handleSubmit` | Causes unhandled promise rejection if the server returns 500 | Use `mutation.mutate(values)` and read `mutation.error` |
| Reading `mutation.isLoading` in TanStack Query v5 | Renamed to `isPending` in TanStack Query v5 | Use `mutation.isPending` |
| Copying server response into a separate `useState` | Creates stale duplicate state out of sync with Query cache | Call `form.reset(result.profile)` and invalidate queries |
| Calling `fetch('/api/profile')` directly in `model/` | Hardcodes transport and makes unit testing require network mocks | Depend on `ProfileApiClient` interface from `api/` |
| Forgetting to disable submit button while `isPending` | Double-clicks fire duplicate POST/PATCH requests | Pass `isSubmitting: mutation.isPending` to disable the submit button |

---

## 5. React Internals: Beneath the Abstraction

`useMutation` maintains an internal `MutationObserver` subscribed to TanStack Query's `MutationCache` via `useSyncExternalStore`. When `mutation.mutate(values)` runs, the observer transitions `status` from `'idle'` → `'pending'` → `'success' | 'error'`, notifying `useEditProfileViewModel` to re-render with updated `isSubmitting` and `submitError` props for `ui/`.

---

## 6. Performance, Bundling & React Compiler

- **Zero QueryClient in `ui/`**: `ui/ProfileFormView` never imports `@tanstack/react-query`, keeping component tests fast and bundle dependencies clean.
- **Query invalidation**: When invalidating a profile query in `onSuccess`, pass `queryClient.invalidateQueries({ queryKey: profileKeys.detail(id) })` (single-object v5 API).

---

## 7. Accessibility (a11y) & Usability

- Render `submitError` inside `<p role="alert">{submitError}</p>` so screen readers announce server failures immediately.
- Keep the submit button in the DOM with `disabled={isSubmitting}` and clear text (`"Saving…"` vs `"Save profile"`) instead of unmounting it, preserving keyboard focus stability.

---

## 8. Testing & Verification Patterns

Test `model/` with `renderHook` + `QueryClientProvider` (`retry: false`) + `FakeProfileApiClient`:

```tsx
const api = new FakeProfileApiClient({ shouldFail: true });
const { result } = renderHook(
  () => useEditProfileViewModel({ api, storage: new MemoryStorage(), initialValues }),
  { wrapper: createWrapper() }
);
await act(async () => {
  await result.current.onSubmit({ preventDefault: () => {} } as React.FormEvent<HTMLFormElement>);
});
await waitFor(() => expect(result.current.submitError).toBe('Server rejected profile update'));
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React / Library Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17 + RQ v3** | `mutation.isLoading` | Upgrade to TanStack Query v5 `isPending` |
| **React 18 + TQ v5** | `useSyncExternalStore` backing `useMutation` | Single-object `{ mutationFn, onSuccess }` API required |
| **React 19 + TQ v5.108** | Full React 19 compatibility alongside React 19 Actions | Use RHF + `useMutation` in `model/` for rich client-validated SPA forms |

---

## 10. Security & Hardening

- **Validate before mutating**: `zodResolver(profileSchema)` blocks malformed payloads before `mutation.mutate` fires, while the backend re-validates independently.
- **Sanitize server error messages**: Map raw HTTP 500s or stack traces inside `api/` to safe user-facing messages before exposing `submitError`.

---

## 11. Real-World Case Study

A fintech dashboard consolidated 12 forms that previously mixed `fetch()`, `useState(loading)`, and `useForm()` inside components into `model/use*ViewModel.ts` + `api/*ApiClient`. Swapping REST for GraphQL on 3 endpoints required editing only the concrete `api/` adapters, with zero changes to `model/` or `ui/`.

---

## 12. Interview Q&A

<details>
<summary>1. Why prefer mutation.mutate() over mutation.mutateAsync() inside RHF handleSubmit?</summary>

`mutation.mutate()` handles errors internally via `onError` and `mutation.error`, preventing unhandled promise rejections. Use `mutateAsync()` only if you explicitly wrap it in `try/catch` to coordinate multiple sequential promises.
</details>

<details>
<summary>2. How do you reset RHF's isDirty flag after a successful TanStack Query mutation?</summary>

Call `form.reset(result.profile)` inside `useMutation`'s `onSuccess` callback. This updates RHF's baseline `defaultValues` to match the saved server record and clears `isDirty`.
</details>

<details>
<summary>3. How do you map a server-side 422 field error onto a specific RHF field?</summary>

Inside `onError` (or `catch`), call `form.setError('email', { type: 'server', message: 'Email already taken' })`. Because `model/` reads `errors.email?.message`, `ui/` displays it automatically.
</details>

<details>
<summary>4. Why inject ProfileApiClient into useEditProfileViewModel instead of importing axios directly?</summary>

Dependency inversion lets `model/` unit tests inject `FakeProfileApiClient` synchronously without MSW or network mocking, and keeps transport details replaceable.
</details>

<details>
<summary>5. What changed in TanStack Query v5 for mutations?</summary>

`isLoading` was renamed to `isPending`, `cacheTime` became `gcTime`, and `useMutation` requires a single options object `{ mutationFn, onSuccess, onError }`.
</details>

<details>
<summary>6. Should queryClient.invalidateQueries be awaited inside onSuccess?</summary>

Usually yes (`return queryClient.invalidateQueries(...)`) if you want `mutation.isPending` to remain `true` until the refetched query settles, preventing a flash of stale data.
</details>

<details>
<summary>7. Can ui/ components import useMutationState from TanStack Query?</summary>

No. In our architecture, `ui/` never imports `@tanstack/react-query`. Expose any needed pending/error state from `model/`.
</details>

<details>
<summary>8. When would you choose React 19 useActionState over RHF + useMutation?</summary>

For simple server-first forms (login, contact, feedback) without complex client-side field arrays or debounced autosave, React 19 `<form action>` + `useActionState` needs zero extra libraries. For rich client-interactive forms, RHF + `useMutation` shines.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Wire isPending and submitError to ui/ props</summary>

Return `isSubmitting: mutation.isPending` and `submitError` from a `model/` hook.

```ts
return {
  isSubmitting: mutation.isPending,
  submitError: mutation.error instanceof Error ? mutation.error.message : undefined,
};
```
</details>

<details>
<summary>Exercise 2 (Easy): Invalidate profile query on mutation success</summary>

Use `useQueryClient()` in `model/` to invalidate `['profile', userId]`.

```ts
const queryClient = useQueryClient();
const mutation = useMutation({
  mutationFn: (v: ProfileFormValues) => api.updateProfile(v),
  onSuccess: () => queryClient.invalidateQueries({ queryKey: ['profile', userId] }),
});
```
</details>

<details>
<summary>Exercise 3 (Medium): Map server 422 field errors with form.setError</summary>

Handle a typed `ValidationApiError` in `onError` and attach errors to matching fields.

```ts
onError: (err) => {
  if (err instanceof ValidationApiError) {
    for (const [field, message] of Object.entries(err.fieldErrors)) {
      form.setError(field as keyof ProfileFormValues, { type: 'server', message });
    }
  }
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Prevent double-submission on slow networks</summary>

Guard `onSubmit` and disable the button while `mutation.isPending` is `true`.

```tsx
<button type="submit" disabled={isSubmitting}>
  {isSubmitting ? 'Saving…' : 'Save profile'}
</button>
```
</details>

<details>
<summary>Exercise 5 (Hard): Test optimistic UI rollback in useEditProfileViewModel</summary>

Write a `renderHook` test verifying `FakeProfileApiClient({ shouldFail: true })` preserves user input and exposes `submitError`.

```tsx
const api = new FakeProfileApiClient({ shouldFail: true });
// Submit via result.current.onSubmit(...) and assert:
await waitFor(() => expect(result.current.submitError).toBe('Server rejected profile update'));
expect(api.calls).toHaveLength(1);
```
</details>

<details>
<summary>Exercise 6 (Hard): Build a thin container connecting model/ to ui/</summary>

Create `model/EditProfileContainer.tsx` in 6 lines with zero business logic.

```tsx
// model/EditProfileContainer.tsx
export function EditProfileContainer(deps: UseEditProfileDeps) {
  const vm = useEditProfileViewModel(deps);
  return <ProfileFormView {...vm} />;
}
```
</details>

---

**Navigation:** [← Previous: Autosave and Drafts](./20-autosave-and-drafts.md) | [Module Index](./README.md) | [Next: Accessible RHF Forms →](./22-accessible-rhf-forms.md)
