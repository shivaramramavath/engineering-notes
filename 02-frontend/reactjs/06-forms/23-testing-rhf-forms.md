# Testing RHF Forms

- **Topic**: `06-forms`
- **React version**: React 19.3 (with Vitest 5.1 + Testing Library 16)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, React Hook Form 7.93, TanStack Query 5.108, Zod 4.6, axe-core
- **Bundle / compiler notes**: Layer separation makes 90% of form tests run without providers, routers, or network mocks.

---

## 1. Concept Overview

Testing monolithic form components is painful: every test has to mount `QueryClientProvider`, `MemoryRouter`, `FormProvider`, and MSW handlers just to check an error message. Our layered architecture splits form testing into three fast, focused tiers:

| Layer | Test Tool | Setup Required |
| :--- | :--- | :--- |
| **`domain/`** | Vitest pure unit tests | Zero React, zero DOM, zero mocks |
| **`model/`** | Vitest + `renderHook` | Inject `FakeProfileApiClient` + `MemoryStorage` + `QueryClientProvider` |
| **`ui/`** | Vitest + `@testing-library/react` + `axe-core` | **Props only — zero providers, zero RHF, zero QueryClient** |

---

## 2. Key Mechanics & Architecture

1. **`domain/` tests** verify Zod validation rules, trimming/coercion, cross-field `.refine()`, and `parseDraft()` resilience against malformed JSON.
2. **`model/` tests** use `renderHook` to test RHF + Zod + `useMutation` + `DraftStorage` together using in-memory fakes (`FakeProfileApiClient`, `MemoryStorage`)—deterministic and millisecond-fast.
3. **`ui/` tests** pass plain props to `<ProfileFormView />` and `<TextInput />`, assert ARIA attributes (`aria-invalid`, `aria-describedby`), user events (`userEvent`), and run `axe.run(container)`.

### Technical Characteristics Table

| Characteristic | Behavior in Vitest 5.1 + React 19.3 |
| :--- | :--- |
| **Execution Phase** | `domain/` runs in pure Node; `model/` & `ui/` run in JSDOM or Vitest Browser Mode |
| **Batching Semantics** | `@testing-library/react` v16 async `act()` awaits React 19 microtasks/transitions |
| **StrictMode Behavior** | Optional wrapper in `renderHook`; verifies cleanup of `watch` subscriptions |
| **React Compiler Impact** | Tests run against compiled or uncompiled output identically |

---

## 3. Real-World Code Examples

### 1. `domain/` Pure Unit Test (Zero React)

```ts
// domain/profileSchema.test.ts
import { describe, expect, it } from 'vitest';
import { parseDraft, profileSchema } from './profileSchema';

describe('profileSchema (domain)', () => {
  it('accepts valid profile data and trims whitespace', () => {
    const result = profileSchema.safeParse({
      fullName: '  Ada Lovelace  ',
      email: 'ada@example.com',
      role: 'engineer',
      bio: 'Analytical Engine pioneer',
    });
    expect(result.success).toBe(true);
    if (result.success) {
      expect(result.data.fullName).toBe('Ada Lovelace');
    }
  });

  it('safely parses corrupted draft JSON as null', () => {
    expect(parseDraft('{bad-json')).toBeNull();
  });
});
```

### 2. `model/` View-Model `renderHook` Test (Fake `ApiClient` + `MemoryStorage`)

```tsx
// model/useEditProfileViewModel.test.tsx
const api = new FakeProfileApiClient();
const storage = new MemoryStorage();
storage.setItem('profile-draft-v1', JSON.stringify({ bio: 'Draft bio' }));

const { result } = renderHook(
  () => useEditProfileViewModel({ api, storage, initialValues, autosaveMs: 20 }),
  { wrapper: createWrapper() }
);

await act(async () => {
  await result.current.onSubmit({ preventDefault: () => {} } as React.FormEvent<HTMLFormElement>);
});

await waitFor(() => expect(api.calls).toHaveLength(1));
expect(api.calls[0].bio).toBe('Draft bio');
expect(storage.getItem('profile-draft-v1')).toBeNull();
```

### 3. `ui/` Props-Only Test (Zero Providers + `axe-core`)

```tsx
// ui/ProfileFormView.test.tsx
const { container } = render(<ProfileFormView {...baseProps} />);
const results = await axe.run(container);
expect(results.violations).toHaveLength(0);
expect(screen.getByLabelText(/Full name/i)).toHaveValue('Ada Lovelace');
```

```text
Output (pnpm test -- src/features/forms-demo):
 ✓ src/features/forms-demo/domain/profileSchema.test.ts (3 tests) 11ms
 ✓ src/features/forms-demo/model/useEditProfileViewModel.test.tsx (2 tests) 116ms
 ✓ src/features/forms-demo/ui/ProfileFormView.test.tsx (2 tests) 255ms

 Test Files  3 passed (3)
      Tests  7 passed (7)
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Wrapping `ui/` tests in `<QueryClientProvider>` + `<FormProvider>` | Indicates `ui/` is coupled to `model/`/`api/` | Keep `ui/` props-only; test with plain props |
| Mocking `useForm` with `vi.mock('react-hook-form')` | Tests mock behavior instead of real validation and breaks on upgrades | Test the real `useForm` + `zodResolver` inside `model/` `renderHook` tests |
| Using `fireEvent.change` instead of `userEvent.type` | `fireEvent` skips focus/blur/keyboard events that RHF `mode: 'onBlur'` relies on | Use `@testing-library/user-event` for realistic interactions |
| Forgetting to await `waitFor` after RHF `handleSubmit` | RHF validation (`zodResolver`) is asynchronous | Always `await` `onSubmit` / `waitFor(() => expect(...))` |
| Setting `retry: true` in test `QueryClient` | Failed mutation tests hang for several seconds before failing | Configure `defaultOptions: { mutations: { retry: false } }` in test wrapper |
| Testing CSS or `data-testid` instead of accessible roles/labels | Misses broken `<label htmlFor>` associations | Query with `getByLabelText`, `getByRole`, and run `axe.run` |

---

## 5. React Internals: Beneath the Abstraction

Because `zodResolver` runs asynchronously, RHF's `handleSubmit` returns a `Promise<void>`. Inside Vitest + Testing Library v16, `await act(async () => { ... })` flushes both the resolver microtask and React 19's state commit so `errors` and `mutation.isPending` are settled before assertions run.

---

## 6. Performance, Bundling & React Compiler

- **Fast feedback loop**: Notice the real timings above—`domain/` ran 3 tests in **11ms**, `model/` ran 2 tests in **116ms**, and `ui/` ran 2 tests (including `axe-core`) in **255ms**.
- **One container integration test**: Reserve full DOM + `userEvent` + `EditProfileContainer` tests for a single happy-path + error-path integration test (or Playwright E2E) to avoid slow test suites.

---

## 7. Accessibility (a11y) & Usability

- Testing `ui/` with `getByLabelText(/Full name/i)` simultaneously verifies that `<label htmlFor="fullName">` is wired to `<input id="fullName">`.
- Running `axe.run(container)` in JSDOM catches ARIA and label errors early (note: color-contrast checks require a real browser via Playwright + `@axe-core/playwright`).

---

## 8. Testing & Verification Patterns

Keep a **negative boundary test** in CI via `eslint` + `dependency-cruiser` so no developer accidentally imports `react-hook-form` or `@tanstack/react-query` into `ui/`.

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| Toolchain Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **RTL v12 + React 17** | Sync `act()` warnings on async RHF resolvers | Upgrade to `@testing-library/react` v16+ |
| **Vitest 2–3 + React 18** | JSDOM environment; manual `cleanup()` in some setups | Vitest 5 auto-handles Vite 8 transforms |
| **Vitest 5.1 + RTL 16 + React 19.3** | Strict un-awaited async checks; native async `act()` | Always `await` `userEvent` and `waitFor` assertions |

---

## 10. Security & Hardening

- Test **malformed/XSS-like strings** in `domain/` (`parseDraft('<script>alert(1)</script>')`) and verify `profileSchema` rejects or treats them safely as plain text.
- Test `FakeProfileApiClient({ shouldFail: true })` to confirm server errors never crash the component tree.

---

## 11. Real-World Case Study

A payments team replaced 80 slow, flaky enzyme/RTL full-provider form tests (taking 45s) with layered `domain/` + `model/` (`renderHook`) + `ui/` (props-only) tests. Total suite runtime dropped to **1.8 seconds**, and test flakiness from async Query timers disappeared.

---

## 12. Interview Q&A

<details>
<summary>1. Why avoid mocking react-hook-form in model/ tests?</summary>

Mocking `useForm` hides real bugs in `zodResolver`, `defaultValues`, `reset()`, and `formState.errors`. Running the real `useForm` inside `renderHook` with a fake `ApiClient` is fast and tests actual validation behavior.
</details>

<details>
<summary>2. Why does a ui/ test need zero providers?</summary>

Because `ui/` components only accept plain props (`errors`, `isSubmitting`, `onSubmit`, field props) and never import `useForm`, `useMutation`, or `useNavigate`.
</details>

<details>
<summary>3. Why is RHF validation assertion async even for synchronous Zod rules?</summary>

`zodResolver` returns a Promise to RHF's `handleSubmit`, so `errors` and `onSubmit` callbacks resolve on a microtask. Wrap assertions in `waitFor` or `await act(async () => ...)`.
</details>

<details>
<summary>4. What is the difference between fireEvent and userEvent for form tests?</summary>

`userEvent` simulates full browser interaction sequences (focus, keydown, input, keyup, blur), which is essential for testing `mode: 'onBlur'` or `onTouched` validation.
</details>

<details>
<summary>5. Why disable retries in the test QueryClient?</summary>

TanStack Query retries failed requests 3 times with exponential backoff by default, which causes error-path tests to hang or time out. Set `retry: false` in test wrappers.
</details>

<details>
<summary>6. What can axe-core in JSDOM NOT test?</summary>

JSDOM has no layout engine or `<canvas>` rendering, so `axe-core` cannot compute real CSS `color-contrast` or focus-visibility bounding boxes. Use Playwright + `@axe-core/playwright` for those checks.
</details>

<details>
<summary>7. How do you test debounced autosave in model/ without slowing down CI?</summary>

Pass a short `autosaveMs` (e.g., `20` ms) via hook dependencies or use `vi.useFakeTimers()` + `vi.advanceTimersByTime(300)`.
</details>

<details>
<summary>8. Where should integration tests live?</summary>

Keep one thin integration test (mounting `<EditProfileContainer />` with `QueryClientProvider` + `FakeProfileApiClient`) to verify `model/` and `ui/` wire together cleanly.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Write a domain/ test for Zod .trim() and .email()</summary>

Verify `profileSchema.safeParse` trims `fullName` and rejects invalid emails.

```ts
import { expect, it } from 'vitest';
import { profileSchema } from './profileSchema';

it('rejects invalid email', () => {
  const res = profileSchema.safeParse({ fullName: 'Ada', email: 'bad', role: 'engineer', bio: '' });
  expect(res.success).toBe(false);
});
```
</details>

<details>
<summary>Exercise 2 (Easy): Write a props-only ui/ test for submit button disabled state</summary>

Render `<ProfileFormView {...baseProps} isSubmitting />` and assert the button is disabled with text `'Saving…'`.

```tsx
render(<ProfileFormView {...baseProps} isSubmitting />);
expect(screen.getByRole('button', { name: 'Saving…' })).toBeDisabled();
```
</details>

<details>
<summary>Exercise 3 (Medium): Test onDiscardDraft clears MemoryStorage</summary>

In `useEditProfileViewModel.test.tsx`, call `result.current.onDiscardDraft()` inside `act()` and assert `storage.getItem('profile-draft-v1')` is `null`.

```tsx
act(() => {
  result.current.onDiscardDraft();
});
expect(storage.getItem('profile-draft-v1')).toBeNull();
```
</details>

<details>
<summary>Exercise 4 (Medium): Test userEvent form interaction in a container integration test</summary>

Mount `<EditProfileContainer />` with `QueryClientProvider` and `FakeProfileApiClient`, type into `Full name`, click `Save profile`, and assert `api.calls[0]`.

```tsx
const user = userEvent.setup();
await user.clear(screen.getByLabelText(/Full name/i));
await user.type(screen.getByLabelText(/Full name/i), 'Grace Hopper');
await user.click(screen.getByRole('button', { name: /Save profile/i }));
await waitFor(() => expect(api.calls[0].fullName).toBe('Grace Hopper'));
```
</details>

<details>
<summary>Exercise 5 (Hard): Test errorSummary population on invalid submit</summary>

In `useEditProfileViewModel.test.tsx`, initialize with an invalid email and call `onSubmit`, then assert `result.current.errorSummary` contains `{ fieldId: 'email', ... }`.

```tsx
await act(async () => {
  await result.current.onSubmit({ preventDefault: () => {} } as React.FormEvent<HTMLFormElement>);
});
await waitFor(() => {
  expect(result.current.errorSummary[0]?.fieldId).toBe('email');
});
```
</details>

<details>
<summary>Exercise 6 (Hard): Add a Vitest test for corrupted localStorage draft</summary>

Verify `parseDraft` returns `null` for `"{corrupt"` and for `{ role: 'unknown-role' }`.

```ts
expect(parseDraft('{corrupt')).toBeNull();
expect(parseDraft(JSON.stringify({ role: 'unknown-role' }))).toBeNull();
```
</details>

---

**Navigation:** [← Previous: Accessible RHF Forms](./22-accessible-rhf-forms.md) | [Module Index](./README.md) | [Next: RHF Performance, v7 Gotchas, and DevTools →](./24-rhf-performance-v7-gotchas-and-devtools.md)
