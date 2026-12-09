# `watch`, `useWatch`, and `getValues` Compared

- **Topic**: `06-forms`
- **React version**: React 19.3 (React Hook Form 7.93, Zod 4.6)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, React Hook Form 7.93, Zod 4.6
- **Bundle / compiler notes**: `watch()` triggers `react-hooks/incompatible-library` in React Compiler 1.0 because its return value cannot be memoized safely; prefer `useWatch` for reactive slices and `getValues` for imperative reads.

---

## 1. Concept Overview

Because React Hook Form stores values in an uncontrolled ref-backed store, reading field values requires choosing *when* and *where* you want React to re-render:

1. **`watch(name?)`**: Subscribes at the **`useForm()` root**. Every change to the watched field re-renders the entire component/hook that called `useForm()`.
2. **`useWatch({ control, name })`**: Subscribes at the **caller's level** (typically a small child `model/` container or derived-value hook), isolating re-renders away from the root form.
3. **`getValues(name?)`**: Performs a **zero-subscription imperative read**. Never triggers a re-render; ideal inside event handlers, submit callbacks, or conditional checks.

```text
User types in "items.0.qty"
  ├── watch('items') in root useForm ──▶ Re-renders ENTIRE form + all 20 fields
  ├── useWatch({ control, name: 'items' }) in <TotalBadgeContainer /> ──▶ Re-renders ONLY TotalBadge
  └── getValues('items') inside onClick ──▶ 0 re-renders (reads snapshot on demand)
```

### When to Use
- **`useWatch`**: Reactive UI derived from field values (e.g., live order total, conditional section visibility) isolated to a child `model/` container.
- **`getValues`**: Reading values inside `onClick`, `onBlur`, or `useEffect` without subscribing to keystrokes.
- **`watch(callback)`**: Imperative side-effect subscription (e.g., debounced auto-save to `localStorage` or `api/`) inside `useEffect`—note it does not trigger re-renders when used with a callback!

### When NOT to Use
- Calling `watch()` with no arguments at the root of a large form (re-renders the entire tree on every single keystroke).

---

## 2. Key Mechanics & Architecture

| API | Subscription Scope | Triggers Re-Render? | React Compiler 1.0 Compatibility |
| :--- | :--- | :--- | :--- |
| **`watch('email')`** | Root `useForm` caller | Yes (on change) | **Warning** (`react-hooks/incompatible-library`: `watch()` cannot be memoized safely) |
| **`watch((values) => ...)`** | Imperative callback in `useEffect` | No | Same `watch()` compiler warning if called on `form.watch` |
| **`useWatch({ control, name })`** | Local hook caller | Yes (isolated) | Clean when passing derived primitives to `ui/` |
| **`getValues('email')`** | None (one-time snapshot) | **Never** | Clean |

### Technical Characteristics Table

| Characteristic | Behavior in React Hook Form 7.93 + React 19.3 |
| :--- | :--- |
| **Execution Phase** | `watch` / `useWatch` read initial values during render and update via `_subjects.watch` on input change; `getValues` reads `_formValues` synchronously on call. |
| **Batching Semantics** | `useWatch` batches rapid updates within the same tick; `getValues` always returns the latest synchronous DOM/store state. |
| **StrictMode Behavior** | `useWatch` re-subscribes cleanly on double-mount; `watch(callback)` inside `useEffect` MUST return `subscription.unsubscribe()`. |
| **React Compiler Impact** | `eslint-plugin-react-hooks` v7 flags `form.watch()` with `react-hooks/incompatible-library` because React Compiler skips memoizing components calling it. |

---

## 3. Real-World Code Examples

### Isolated `useWatch` in `model/` + Imperative `getValues`

```tsx
// ui/PureOrderTotal.tsx (pure UI: props only)
export function PureOrderTotal({ totalUnits }: { totalUnits: number }) {
  return <output aria-live="polite">Total units: {totalUnits}</output>;
}
```

```tsx
// model/OrderTotalContainer.tsx (isolated useWatch — parent form never re-renders)
import { useWatch, type Control } from 'react-hook-form';
import type { OrderFormInput } from '../domain/orderSchema';
import { PureOrderTotal } from '../ui/PureOrderTotal';

export function OrderTotalContainer({ control }: { control: Control<OrderFormInput> }) {
  const items = useWatch({ control, name: 'items' });
  const totalUnits = (items ?? []).reduce((sum, item) => sum + (Number(item?.qty) || 0), 0);
  return <PureOrderTotal totalUnits={totalUnits} />;
}
```

```ts
// model/useOrderActions.ts (getValues for imperative read — zero re-renders)
import type { UseFormGetValues } from 'react-hook-form';
import type { OrderFormInput } from '../domain/orderSchema';

export function createDraftPreviewAction(getValues: UseFormGetValues<OrderFormInput>) {
  return () => {
    const snapshot = getValues();
    return `${snapshot.email} (${snapshot.items.length} items)`;
  };
}
```

### Real ESLint React Compiler Output (Observed in Scratch Workspace)

```text
E:\Learning\rr-scratch-workspace\src\features\forms-demo\model\useEditProfileViewModel.ts
  58:26  warning  Compilation Skipped: Use of incompatible library
  > 58 | const subscription = form.watch((values) => {
       |                      ^^^^ React Hook Form's `useForm()` API returns a `watch()` function which cannot be memoized safely.  react-hooks/incompatible-library
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Calling `watch()` with no args at the top of `useForm` | Subscribes root component to *every* field change | Use `useWatch({ control, name })` in a child `model/` container |
| Importing `useWatch` inside `ui/OrderTotal.tsx` | Violates `ui/` layer boundary (`no-restricted-imports`) | Put `useWatch` in `model/OrderTotalContainer.tsx` and pass `totalUnits` to `ui/` |
| Calling `watch('email')` inside `onClick` instead of `getValues('email')` | `watch` registers a render subscription even when you only wanted a snapshot | Use `getValues('email')` inside event handlers |
| Forgetting `subscription.unsubscribe()` in `useEffect(() => watch(...))` | Leaks watch listener across unmounts and StrictMode remounts | Always `return () => subscription.unsubscribe();` |
| Assuming `useWatch` returns `defaultValues` if `defaultValue` prop is omitted before mount | `useWatch` can return `undefined` on first pass if not in `defaultValues` | Provide `defaultValues` in `useForm` or `defaultValue` in `useWatch` |
| Mutating the object returned by `useWatch` or `getValues` | Corrupts RHF's internal `_formValues` reference | Treat watched values as immutable; derive new values with `.map`/`.reduce` |

---

## 5. React Internals: Beneath the Abstraction

RHF maintains an internal RxJS-like subject `_subjects.watch`.
- Calling `watch('items')` registers the root `useForm` hook as a listener on `_subjects.watch` and triggers `setState` in the root hook whenever `'items'` changes.
- Calling `useWatch({ control, name: 'items' })` registers a listener in the *child* hook's `useEffect` and updates a local `useState` inside `useWatch`—only that child re-renders.
- `getValues()` bypasses `_subjects.watch` completely and reads directly from `control._formValues` (syncing any unregistered/DOM refs first).

---

## 6. Performance, Bundling & React Compiler

- **React Compiler 1.0**: `form.watch()` triggers `react-hooks/incompatible-library` because `watch` mutates internal subscription state during render. Replacing `watch('field')` with `useWatch({ control, name: 'field' })` avoids calling `watch()` during render.
- **Debouncing watched values**: When auto-saving drafts, combine `useWatch` (or `watch` callback) with a debounce timer in `model/` so `api.saveDraft()` isn't called on every keystroke.

---

## 7. Accessibility (a11y) & Usability

- **Live regions for derived totals**: Wrap live-computed totals (`PureOrderTotal`) in `<output aria-live="polite">` so screen readers announce updated totals without stealing focus.
- **Conditional fields**: When `useWatch` toggles a conditional section (e.g., `hasVatNumber`), manage focus predictably and never unmount focused elements mid-typing.

---

## 8. Testing & Verification Patterns

Test `useWatch`-driven derived state via `renderHook` or a thin container integration test, and test `PureOrderTotal` with plain numeric props (`totalUnits={3}`).

---

## 9. Version History & Migration (React 17 → 18 → 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `useWatch` introduced in RHF v7 for isolated re-renders | Prefer `useWatch` over `watch` for child sections. |
| **React 18** | `useWatch` batched with React 18 automatic batching | Ensure `defaultValues` are defined to avoid `undefined` flashes. |
| **React 19.3** | React Compiler flags `form.watch()` with `incompatible-library` | Migrate render-time `watch()` calls to `useWatch({ control, name })`. |

---

## 10. Security & Hardening

- **Never trust derived client totals**: A live `totalUnits` or `totalPrice` computed via `useWatch` in `model/` is for UX only. The server must recompute prices and totals from authoritative `domain/`/`api/` data.
- **Draft auto-save PII**: If persisting `watch` snapshots to `sessionStorage` or `localStorage`, never store passwords, tokens, or payment card numbers.

---

## 11. Real-World Case Study

In an invoice builder with 50 line items, calling `watch('items')` in the root `useInvoiceViewModel` caused all 50 rows (150 inputs) to re-render on every quantity keystroke (~45 ms per keystroke). Moving `useWatch({ control, name: 'items' })` into `model/InvoiceSummaryContainer.tsx` isolated re-renders to the 1-line summary footer, dropping keystroke frame time to <2 ms.

---

## 12. Interview Q&A

<details>
<summary>1. What is the primary performance difference between `watch('a')` and `useWatch({ control, name: 'a' })`?</summary>

`watch('a')` subscribes at the `useForm()` root, re-rendering the entire parent form on changes to `'a'`. `useWatch` subscribes locally in the component/hook that calls it, isolating re-renders.
</details>

<details>
<summary>2. When should you use `getValues()` instead of `watch()` or `useWatch()`?</summary>

Inside event handlers (`onClick`, `onBlur`), submit handlers, or imperative checks where you need the current value snapshot without subscribing to future re-renders.
</details>

<details>
<summary>3. Why does React Compiler 1.0 warn on `form.watch()`?</summary>

`eslint-plugin-react-hooks` v7 emits `react-hooks/incompatible-library` because `useForm().watch()` returns a function with interior mutability that cannot be safely memoized by React Compiler.
</details>

<details>
<summary>4. Does `watch((values) => ...)` inside `useEffect` trigger re-renders?</summary>

No. Passing a callback to `watch` sets up an imperative subscription without calling `setState`. Remember to return `() => subscription.unsubscribe()` on cleanup.
</details>

<details>
<summary>5. What does `useWatch({ control })` return if you omit `name`?</summary>

It subscribes to the entire form and returns all form values, re-rendering the caller on every field change—use `name` to narrow the subscription.
</details>

<details>
<summary>6. How do you test a `ui/` component that displays a `useWatch`-computed total?</summary>

Keep `useWatch` in `model/` (e.g., `OrderTotalContainer`) and pass `totalUnits: number` to `ui/PureOrderTotal`. Test `PureOrderTotal` with plain props—no RHF setup required.
</details>

<details>
<summary>7. Why can `useWatch` return `undefined` on the initial render?</summary>

If the field is not initialized in `useForm({ defaultValues })` and no `defaultValue` is passed to `useWatch`, the DOM input hasn't mounted yet during the first render.
</details>

<details>
<summary>8. Can `getValues(['email', 'username'])` read multiple fields at once?</summary>

Yes, passing an array of field names returns a tuple `[email, username]` synchronously with zero re-renders.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Imperative Snapshot with `getValues`</summary>

Read `email` inside a `"Copy Email"` button handler without subscribing to `email` changes.

```ts
const handleCopyEmail = async () => {
  const email = getValues('email');
  await navigator.clipboard.writeText(email);
};
```
</details>

<details>
<summary>Exercise 2 (Easy): Pure `CharacterCounter` UI Component</summary>

Build `ui/PureCharCount.tsx` accepting `current: number` and `max: number`.

```tsx
export function PureCharCount({ current, max }: { current: number; max: number }) {
  return (
    <span aria-live="polite">
      {current}/{max} characters
    </span>
  );
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Isolated `CharCountContainer` Using `useWatch`</summary>

Connect `PureCharCount` to a `'bio'` field in `model/` without re-rendering the parent form.

```tsx
import { useWatch, type Control } from 'react-hook-form';
import { PureCharCount } from '../ui/PureCharCount';

export function CharCountContainer({ control }: { control: Control<{ bio: string }> }) {
  const bio = useWatch({ control, name: 'bio', defaultValue: '' });
  return <PureCharCount current={bio.length} max={280} />;
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Conditional Section Container with `useWatch`</summary>

Render a shipping address section only when `sameAsBilling` is `false`.

```tsx
import { useWatch, type Control } from 'react-hook-form';

export function ShippingSectionContainer({
  control,
  renderFields,
}: {
  control: Control<{ sameAsBilling: boolean }>;
  renderFields: () => React.ReactNode;
}) {
  const sameAsBilling = useWatch({ control, name: 'sameAsBilling', defaultValue: true });
  return sameAsBilling ? null : <>{renderFields()}</>;
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Debounced Auto-Save Subscription with Cleanup</summary>

Subscribe to form changes in `model/` using `watch` callback inside `useEffect` and clean up both timer and subscription.

```ts
useEffect(() => {
  let timer: ReturnType<typeof setTimeout> | undefined;
  const sub = watch((values) => {
    if (timer) clearTimeout(timer);
    timer = setTimeout(() => {
      onSaveDraft(values);
    }, 500);
  });
  return () => {
    if (timer) clearTimeout(timer);
    sub.unsubscribe();
  };
}, [watch, onSaveDraft]);
```
</details>

<details>
<summary>Exercise 6 (Hard): Refactoring Root `watch()` to `useWatch`</summary>

Refactor a root `const items = watch('items')` in `useOrderViewModel` by moving the derived `totalUnits` calculation into `model/OrderTotalContainer.tsx` using `useWatch({ control, name: 'items' })`.

```tsx
// Before: const items = watch('items'); inside root useForm hook
// After:
export function OrderTotalContainer({ control }: { control: Control<{ items: { qty: number }[] }> }) {
  const items = useWatch({ control, name: 'items' });
  const total = (items ?? []).reduce((acc, item) => acc + (Number(item?.qty) || 0), 0);
  return <output>{total}</output>;
}
```
</details>

---

**Navigation:** [← Previous: formState Subscriptions and Re-Renders](./12-formstate-subscriptions-and-rerenders.md) | [Module Index](./README.md) | [Next: Field Arrays with useFieldArray →](./14-field-arrays-usefieldarray.md)
