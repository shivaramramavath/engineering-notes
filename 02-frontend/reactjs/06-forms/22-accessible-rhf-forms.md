# Accessible RHF Forms

- **Topic**: `06-forms`
- **React version**: React 19.3 (with React Hook Form 7.93)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, React Hook Form 7.93, axe-core
- **Bundle / compiler notes**: Accessibility attributes live in pure `ui/` components; error-summary focus management lives in `model/` via `errorSummaryRef` and `handleSubmit(..., onInvalid)`.

---

## 1. Concept Overview

Accessible forms ensure keyboard-only and screen-reader users can discover every requirement, understand validation errors, and jump directly to broken fields. Four pillars make an RHF form WCAG 2.2 AA compliant:
1. **Programmatic labels & descriptions**: `<label htmlFor={id}>`, `aria-invalid`, and `aria-describedby` linking hints and errors.
2. **Error summary with focus management**: On invalid submit, render a top-of-form error summary with `tabIndex={-1}` and move focus to it (or to the first invalid field).
3. **Skip links to fields**: Each summary item is an `<a href="#fieldId">` that moves focus straight to the broken input.
4. **Polite live regions**: `role="status" aria-live="polite"` for autosave/progress, `role="alert"` for urgent submission or field errors.

```text
Invalid Submit ──▶ RHF onInvalid ──▶ queueMicrotask(errorSummaryRef.current?.focus())
                                           │
                                           ▼
                       <div role="region" tabIndex={-1}>
                         <h2>Please fix 2 errors</h2>
                         <a href="#email">Email: Enter a valid email</a>
                       </div>
```

---

## 2. Key Mechanics & Architecture

- **`shouldFocusError` vs Error Summary**: RHF defaults to `shouldFocusError: true` (focuses the first invalid input). When you display a multi-error summary banner at the top of the form, pass `errorSummaryRef` from `model/` and focus it in `handleSubmit(onValid, onInvalid)` via `queueMicrotask(() => errorSummaryRef.current?.focus())` so the summary mounts *before* `.focus()` runs.
- **Keep `ui/` declarative**: `ui/ProfileFormView` renders the summary when `errorSummary.length > 0` and attaches `ref={errorSummaryRef}`—zero RHF imports in `ui/`.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | `onInvalid` callback runs after Zod validation fails; `queueMicrotask` focuses post-commit |
| **Batching Semantics** | RHF updates `formState.errors` in one batch; summary + inline errors render together |
| **StrictMode Behavior** | Double-render does not trigger `onInvalid`; focus runs only on user submit |
| **React Compiler Impact** | `ui/` components receive `errorSummary` array + `errorSummaryRef` prop cleanly |

---

## 3. Real-World Code Examples

### `model/`: Triggering Error Summary Focus on Invalid Submit

```ts
// model/useEditProfileViewModel.ts (excerpt)
const errorSummaryRef = useRef<HTMLDivElement>(null);

const errorSummary: ProfileErrorItem[] = (
  Object.keys(FIELD_LABELS) as Array<keyof ProfileFormValues>
)
  .filter((key) => Boolean(errors[key]))
  .map((key) => ({
    fieldId: key,
    label: FIELD_LABELS[key],
    message: errors[key]!,
  }));

const onSubmit = form.handleSubmit(
  (values) => mutation.mutate(values),
  () => {
    queueMicrotask(() => errorSummaryRef.current?.focus());
  }
);
```

### `ui/`: Accessible Error Summary + Live Region

```tsx
// ui/ProfileFormView.tsx (excerpt)
{errorSummary.length > 0 ? (
  <div
    ref={errorSummaryRef}
    tabIndex={-1}
    role="region"
    aria-labelledby="profile-error-summary-heading"
  >
    <h2 id="profile-error-summary-heading">
      Please fix {errorSummary.length} error{errorSummary.length === 1 ? '' : 's'}
    </h2>
    <ul>
      {errorSummary.map((item) => (
        <li key={item.fieldId}>
          <a href={`#${item.fieldId}`}>{item.label}: {item.message}</a>
        </li>
      ))}
    </ul>
  </div>
) : null}
```

```text
Output (pnpm test -- src/features/forms-demo/ui/ProfileFormView.test.tsx):
 ✓ src/features/forms-demo/ui/ProfileFormView.test.tsx (2 tests) 255ms
   - renders accessible inputs and has zero axe violations
   - links aria-invalid, aria-describedby, and error summary on validation failure
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Relying on browser native HTML5 validation bubbles | Native tooltips aren't styleable, vanish quickly, and fail screen-reader consistency | Set `noValidate` on `<form>` and render accessible inline + summary errors |
| Calling `errorSummaryRef.current?.focus()` synchronously before React commits | The summary `<div>` isn't in the DOM yet on first invalid submit | Schedule `.focus()` in `queueMicrotask` (or `useEffect` on submit count) |
| Making every inline field error `aria-live="assertive"` | Screen readers interrupt themselves if 5 fields fail at once | Focus the error summary region once; keep `role="alert"` for single-field blur or submit errors |
| Omitting `tabIndex={-1}` on the error summary `<div>` | Non-interactive `<div>` elements cannot receive programmatic `.focus()` | Add `tabIndex={-1}` + `role="region"` + `aria-labelledby` |
| Using color alone (red border) to indicate an invalid input | Fails WCAG 1.4.1 Use of Color for color-blind users | Pair visual styling with text error message, `aria-invalid="true"`, and `aria-describedby` |
| Removing focus outlines (`outline: none`) without a `:focus-visible` ring | Keyboard users lose track of where focus landed | Always provide high-contrast `:focus-visible` outlines |

---

## 5. React Internals: Beneath the Abstraction

When `handleSubmit(onValid, onInvalid)` detects Zod validation failures, RHF updates `formState.errors` and triggers a re-render of `useEditProfileViewModel`. React commits the newly mounted `<div ref={errorSummaryRef} tabIndex={-1}>` to the DOM, attaching the ref synchronously during commit. `queueMicrotask` runs immediately after the current synchronous stack/commit completes, guaranteeing `errorSummaryRef.current` points to the live DOM node.

---

## 6. Performance, Bundling & React Compiler

- Native HTML `<a href="#fieldId">` links inside the error summary require **0 bytes** of custom scroll/focus JavaScript when `id` matches the `<input id={fieldId}>`.
- `axe-core` runs in ~250ms in Vitest JSDOM for `ui/` components, catching missing labels or invalid ARIA attributes on every CI run.

---

## 7. Accessibility (a11y) & Usability

- **WCAG 3.3.1 (Error Identification)** & **3.3.3 (Error Suggestion)**: Every error message states *which* field failed and *how* to fix it (`"Full name must be at least 2 characters"`).
- **WCAG 2.4.3 (Focus Order)**: Focusing the error summary places the user at the top of the list of fixes, and each `<a href="#fieldId">` moves focus directly into the corresponding `<input>`.
- **Live Regions**: Use `role="status" aria-live="polite"` for `"Saving draft…"` / `"Draft saved"` so typing is never interrupted.

---

## 8. Testing & Verification Patterns

Verify both ARIA wiring and `axe-core` compliance in `ui/ProfileFormView.test.tsx`:

```tsx
const emailInput = screen.getByLabelText(/Email/i);
expect(emailInput).toHaveAttribute('aria-invalid', 'true');
expect(emailInput).toHaveAttribute('aria-describedby', 'email-error');
expect(screen.getByRole('heading', { name: /Please fix 1 error/i })).toBeInTheDocument();
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Manual `id` strings or third-party `useId` polyfills | Required `forwardRef` for focusable custom inputs |
| **React 18** | Built-in `useId()` for SSR-safe `aria-describedby` IDs | Safe concurrent rendering for live regions |
| **React 19** | `ref` as regular prop + `useActionState` pending states | Pass `errorSummaryRef` and field `ref`s directly as props to `ui/` |

---

## 10. Security & Hardening

- Never inject raw HTML into error messages; render plain strings (`{item.message}`) so React escapes any server-supplied text.
- Ensure `<a href={`#${item.fieldId}`}>` only uses allowlisted field keys from `FIELD_LABELS`, never arbitrary user input.

---

## 11. Real-World Case Study

An insurance quote portal failed an external WCAG 2.2 AA audit because invalid submits scrolled silently or focused the 8th field off-screen without announcing why submission failed. Adding a `tabIndex={-1}` error summary with `<a href="#fieldId">` links and `aria-describedby` brought `axe-core` violations to 0 and cut form abandonment by 18%.

---

## 12. Interview Q&A

<details>
<summary>1. Why set noValidate on an accessible RHF form?</summary>

Native HTML5 validation popups are inconsistent across browsers, cannot be styled to match your design system, and disappear after a few seconds. `noValidate` delegates validation to RHF + Zod so you can render persistent, accessible error summaries and `aria-describedby` messages.
</details>

<details>
<summary>2. Why does the error summary div need tabIndex={-1}?</summary>

A `<div>` is not focusable by default. `tabIndex={-1}` allows programmatic `.focus()` via `errorSummaryRef.current?.focus()` without inserting the `<div>` into the Tab key order.
</details>

<details>
<summary>3. What is the difference between role="status" and role="alert"?</summary>

`role="status"` (`aria-live="polite"`) waits for the screen reader to finish speaking before announcing (ideal for `"Draft saved"`). `role="alert"` (`aria-live="assertive"`) interrupts immediately (ideal for urgent server or validation errors).
</details>

<details>
<summary>4. Why use aria-invalid="true" only when an error exists?</summary>

Setting `aria-invalid={error ? 'true' : undefined}` omits the attribute on valid/untouched fields, keeping DOM output clean and avoiding confusing announcements on initial load.
</details>

<details>
<summary>5. How does RHF's shouldFocusError interact with an error summary?</summary>

If you focus an error summary banner in `onInvalid`, set `shouldFocusError: false` in `useForm` (or schedule your summary focus after) so RHF doesn't steal focus away from the summary to the first invalid input.
</details>

<details>
<summary>6. Why link summary items with &lt;a href="#fieldId"&gt;?</summary>

Native anchor links to matching `id` attributes on `<input>`/`<select>` move keyboard focus directly to the broken control without extra event handlers.
</details>

<details>
<summary>7. How do you test form accessibility in Vitest?</summary>

Combine `@testing-library/react` queries (`getByLabelText`, `getByRole`, `toHaveAttribute('aria-invalid', 'true')`) with `axe-core` (`await axe.run(container)`) in `ui/` tests, plus Playwright `@axe-core/playwright` for real-browser contrast/focus checks.
</details>

<details>
<summary>8. What happens if an input has both a hint and an error message?</summary>

Concatenate both IDs in `aria-describedby` (`"${id}-hint ${id}-error"`) so screen readers announce both the formatting hint and the validation error.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Add noValidate and aria-label to a form</summary>

Update `<form>` in `ui/ProfileFormView.tsx` to include `noValidate` and `aria-label="Edit profile"`.

```tsx
<form onSubmit={onSubmit} noValidate aria-label="Edit profile">
  {/* fields */}
</form>
```
</details>

<details>
<summary>Exercise 2 (Easy): Render a polite live region for draft status</summary>

Add `<div role="status" aria-live="polite">` that announces `'Saving draft…'` and `'Draft saved'`.

```tsx
<div role="status" aria-live="polite">
  {draftStatus === 'saving' ? 'Saving draft…' : null}
  {draftStatus === 'saved' ? 'Draft saved' : null}
</div>
```
</details>

<details>
<summary>Exercise 3 (Medium): Focus the error summary on invalid submit</summary>

Configure `useForm({ shouldFocusError: false })` and focus `errorSummaryRef` inside `handleSubmit`'s `onInvalid` callback.

```ts
const onSubmit = form.handleSubmit(
  (values) => mutation.mutate(values),
  () => queueMicrotask(() => errorSummaryRef.current?.focus())
);
```
</details>

<details>
<summary>Exercise 4 (Medium): Build a reusable ErrorSummary UI component</summary>

Extract `ui/ErrorSummary.tsx` accepting `items: { fieldId: string; label: string; message: string }[]` and `ref?: Ref<HTMLDivElement>`.

```tsx
import type { Ref } from 'react';

export function ErrorSummary({
  items,
  ref,
}: {
  items: { fieldId: string; label: string; message: string }[];
  ref?: Ref<HTMLDivElement>;
}) {
  if (items.length === 0) return null;
  return (
    <div ref={ref} tabIndex={-1} role="region" aria-labelledby="err-sum-heading">
      <h2 id="err-sum-heading">Please fix {items.length} error(s)</h2>
      <ul>
        {items.map((i) => (
          <li key={i.fieldId}><a href={`#${i.fieldId}`}>{i.label}: {i.message}</a></li>
        ))}
      </ul>
    </div>
  );
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Write an axe-core test asserting zero violations in error state</summary>

Render `ProfileFormView` with `errors` and `errorSummary` populated and assert `results.violations` is empty.

```tsx
const { container } = render(
  <ProfileFormView {...baseProps} errors={{ email: 'Invalid' }} errorSummary={[{ fieldId: 'email', label: 'Email', message: 'Invalid' }]} />
);
expect((await axe.run(container)).violations).toHaveLength(0);
```
</details>

<details>
<summary>Exercise 6 (Hard): Announce dynamic field array add/remove to screen readers</summary>

Maintain a `liveAnnouncement` string in `model/` when a row is added or removed and render it in `role="status" aria-live="polite"`.

```tsx
// model/
const [announcement, setAnnouncement] = useState('');
const onAddRow = () => {
  append({ name: '' });
  setAnnouncement('Added team member row');
};
```
</details>

---

**Navigation:** [← Previous: RHF with TanStack Query Mutations in a View-Model](./21-rhf-with-tanstack-query-mutations-in-a-view-model.md) | [Module Index](./README.md) | [Next: Testing RHF Forms →](./23-testing-rhf-forms.md)
