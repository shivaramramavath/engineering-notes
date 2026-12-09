# Multi-Step Forms

- **Topic**: `06-forms`
- **React version**: React 19+
- **Tested with**: React 19.3, React Hook Form 7.93, Zustand 5.1, Zod 4.6, Vite 8.4, Vitest 5.1
- **Bundle / compiler notes**: One RHF `useForm` instance in `model/` + Zustand `state/` store for wizard step navigation (`useShallow` for object selectors in Zustand v5). Keep `shouldUnregister: false` (default) so unmounted step values persist.

---

## 1. Concept Overview

Multi-step wizards split long forms (details → address → review) into manageable steps. The core challenge is **keeping one unified dataset across steps, validating only the current step before advancing, and preserving values when the user navigates back**.

In our layered architecture:
- **`domain/`**: Per-step Zod schemas merged into a combined `CheckoutSchema` + typed `STEPS` metadata.
- **`state/`**: Zustand v5 wizard store holding client-only navigation state (`stepId`, `completedSteps`, `goNext`, `goBack`, `reset`).
- **`model/`**: A single `useCheckoutWizardViewModel` owning one `useForm` instance, calling `trigger(step.fields)` on Next, and submitting the combined schema on the final step.
- **`ui/`**: Pure step views (`DetailsStepView`, `AddressStepView`, `ReviewStepView`) and wizard shell receiving props only.

```text
domain/ (detailsSchema + addressSchema -> CheckoutSchema)
   │
   ├──▶ state/useWizardStore (Zustand: stepId, setStep, reset)
   │
   └──▶ model/useCheckoutWizardViewModel (1 RHF useForm + trigger(step.fields))
              │
              ▼
        ui/CheckoutWizardView (renders active step + Back/Next/Submit)
```

---

## 2. Key Mechanics & Architecture

### One Form Instance vs. Separate Forms per Step
- **One `useForm` instance (recommended)**: All fields live in one RHF store; `trigger(step.fields)` validates only the active step; final `handleSubmit` validates the entire combined schema.
- **Keep `shouldUnregister: false` (the default)**: When Step 1 unmounts as the user moves to Step 2, RHF keeps Step 1's values in memory. Setting `shouldUnregister: true` would wipe earlier steps!

### Why Zustand in `state/`?
Separating wizard navigation (`stepId`, `visitedSteps`) into a Zustand store in `state/` keeps step state cleanly testable without mounting React, allows any header progress bar or deep-link guard to read `stepId`, and avoids mixing UI navigation state into `domain/` form data. In Zustand v5, always wrap multi-property selectors with `useShallow` from `zustand/react/shallow`.

### Technical Characteristics Table

| Characteristic | Behavior / Specification |
| :--- | :--- |
| **Execution Phase** | `trigger(fields)` runs async Zod resolver on subset; Zustand updates synchronously |
| **Batching Semantics** | Zustand `set()` + React 19 event batching commit step transition in one render |
| **StrictMode Behavior** | Single RHF store + Zustand external store survive StrictMode double-mount |
| **React Compiler Impact** | `useShallow` selectors and pure `ui/` step components memoize cleanly |

---

## 3. Real-World Code Examples

### Example 1: `domain/` Per-Step & Combined Schemas

```ts
// domain/checkoutSchema.ts
import { z } from 'zod';

export const DetailsSchema = z.object({
  firstName: z.string().trim().min(1, 'First name is required'),
  email: z.email('Enter a valid email'),
});

export const AddressSchema = z.object({
  street: z.string().trim().min(1, 'Street is required'),
  city: z.string().trim().min(1, 'City is required'),
});

export const CheckoutSchema = DetailsSchema.extend(AddressSchema.shape);
export type CheckoutValues = z.infer<typeof CheckoutSchema>;

export const WIZARD_STEPS = [
  { id: 'details', title: 'Your details', fields: ['firstName', 'email'] },
  { id: 'address', title: 'Address', fields: ['street', 'city'] },
  { id: 'review', title: 'Review', fields: [] },
] as const satisfies readonly {
  id: 'details' | 'address' | 'review';
  title: string;
  fields: readonly (keyof CheckoutValues)[];
}[];

export type WizardStepId = (typeof WIZARD_STEPS)[number]['id'];
```
Output:
```text
satisfies guarantees every step field name is a valid keyof CheckoutValues at compile time.
```

### Example 2: `state/` Zustand v5 Wizard Store

```ts
// state/wizardStore.ts
import { create } from 'zustand';
import type { WizardStepId } from '../domain/checkoutSchema';

interface WizardState {
  stepId: WizardStepId;
  setStep: (id: WizardStepId) => void;
  resetWizard: () => void;
}

export const useWizardStore = create<WizardState>((set) => ({
  stepId: 'details',
  setStep: (stepId) => set({ stepId }),
  resetWizard: () => set({ stepId: 'details' }),
}));
```
Output:
```text
Zustand store can be tested directly with useWizardStore.getState().setStep('address') without DOM.
```

### Example 3: `model/` View-Model Combining RHF + Zustand + `trigger`

```ts
// model/useCheckoutWizardViewModel.ts
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { useShallow } from 'zustand/react/shallow';
import {
  CheckoutSchema,
  WIZARD_STEPS,
  type CheckoutValues,
} from '../domain/checkoutSchema';
import { useWizardStore } from '../state/wizardStore';

export function useCheckoutWizardViewModel(submitOrder: (v: CheckoutValues) => Promise<void>) {
  const { stepId, setStep, resetWizard } = useWizardStore(
    useShallow((s) => ({ stepId: s.stepId, setStep: s.setStep, resetWizard: s.resetWizard }))
  );

  const {
    register,
    trigger,
    getValues,
    setFocus,
    handleSubmit,
    reset,
    formState: { errors, isSubmitting },
  } = useForm<CheckoutValues>({
    resolver: zodResolver(CheckoutSchema),
    mode: 'onTouched',
    defaultValues: { firstName: '', email: '', street: '', city: '' },
  });

  const stepIndex = WIZARD_STEPS.findIndex((s) => s.id === stepId);
  const currentStep = WIZARD_STEPS[stepIndex] ?? WIZARD_STEPS[0];
  const isLast = stepIndex === WIZARD_STEPS.length - 1;

  async function goNext() {
    const valid = await trigger([...currentStep.fields]);
    if (!valid) {
      const firstInvalid = currentStep.fields.find((f) => Boolean(errors[f]));
      if (firstInvalid) setFocus(firstInvalid);
      return;
    }
    const nextStep = WIZARD_STEPS[stepIndex + 1];
    if (nextStep) setStep(nextStep.id);
  }

  function goBack() {
    const prevStep = WIZARD_STEPS[stepIndex - 1];
    if (prevStep) setStep(prevStep.id);
  }

  const onSubmit = handleSubmit(async (values) => {
    await submitOrder(values);
    reset();
    resetWizard();
  });

  return {
    stepId: currentStep.id,
    stepTitle: currentStep.title,
    stepIndex,
    isLast,
    isSubmitting,
    register,
    errors,
    reviewValues: currentStep.id === 'review' ? getValues() : null,
    goNext,
    goBack,
    onSubmit,
  };
}
```
Output:
```text
Clicking Next validates only ["firstName", "email"]; Back preserves all entered values; final submit validates all fields.
```

### Example 4: Failure Mode & Fix — Pressing Enter or Setting `shouldUnregister: true`

```tsx
// ❌ BAD: "Next" without type="button" submits the whole form on Step 1;
// and shouldUnregister: true wipes Step 1 data when Step 2 mounts!
useForm({ shouldUnregister: true });
<button onClick={goNext}>Next</button>

// ✅ FIX: Keep shouldUnregister: false (default) and explicitly set type="button"
<button type="button" onClick={goNext}>Next</button>
```
Output:
```text
Clicking Next runs trigger(step.fields) instead of prematurely firing handleSubmit.
```

### Example 5: Modern Pattern — Pure `ui/` Wizard Shell & Step Views

```tsx
// ui/CheckoutWizardView.tsx — Pure presentational UI (zero RHF/Zustand/Zod imports)
import type { ComponentProps, FormEvent } from 'react';

export interface CheckoutWizardViewProps {
  stepId: 'details' | 'address' | 'review';
  stepTitle: string;
  isLast: boolean;
  isSubmitting: boolean;
  firstNameProps: ComponentProps<'input'>;
  emailProps: ComponentProps<'input'>;
  streetProps: ComponentProps<'input'>;
  cityProps: ComponentProps<'input'>;
  firstNameError?: string;
  emailError?: string;
  streetError?: string;
  cityError?: string;
  summary?: { firstName: string; email: string; street: string; city: string } | null;
  onNext: () => void;
  onBack: () => void;
  onSubmit: (e: FormEvent<HTMLFormElement>) => void;
}

export function CheckoutWizardView(p: CheckoutWizardViewProps) {
  return (
    <form onSubmit={p.onSubmit} noValidate>
      <h2 tabIndex={-1}>{p.stepTitle}</h2>

      {p.stepId === 'details' && (
        <fieldset>
          <input aria-label="First name" {...p.firstNameProps} />
          {p.firstNameError && <p role="alert">{p.firstNameError}</p>}
          <input aria-label="Email" type="email" {...p.emailProps} />
          {p.emailError && <p role="alert">{p.emailError}</p>}
        </fieldset>
      )}

      {p.stepId === 'address' && (
        <fieldset>
          <input aria-label="Street" {...p.streetProps} />
          {p.streetError && <p role="alert">{p.streetError}</p>}
          <input aria-label="City" {...p.cityProps} />
          {p.cityError && <p role="alert">{p.cityError}</p>}
        </fieldset>
      )}

      {p.stepId === 'review' && p.summary && (
        <dl>
          <dt>Name</dt><dd>{p.summary.firstName}</dd>
          <dt>Email</dt><dd>{p.summary.email}</dd>
          <dt>Address</dt><dd>{p.summary.street}, {p.summary.city}</dd>
        </dl>
      )}

      <div>
        {p.stepId !== 'details' && <button type="button" onClick={p.onBack}>Back</button>}
        {p.isLast ? (
          <button type="submit" disabled={p.isSubmitting}>Place order</button>
        ) : (
          <button type="button" onClick={p.onNext}>Next</button>
        )}
      </div>
    </form>
  );
}
```
Output:
```text
Each step renders only its own fields while preserving earlier step values in the single RHF store.
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Setting `shouldUnregister: true` on a wizard** | Unmounting Step 1 deletes its values from RHF state. | Keep `shouldUnregister: false` (default). |
| **Validating the entire schema on "Next"** | Surfaces errors for future steps the user hasn't seen yet. | Call `await trigger([...step.fields])` for the active step only. |
| **Using `type="submit"` on "Next"** | Triggers final submission on Step 1. | Use `type="button"` on Next and Back; only the final step uses `type="submit"`. |
| **Importing Zustand `useWizardStore` in `ui/`** | Violates layer rules and forces store mocking in UI tests. | Read Zustand in `model/` with `useShallow` and pass `stepId` + `onNext`/`onBack` props to `ui/`. |
| **Skipping combined schema validation on submit** | Users deep-linking to `?step=review` could bypass earlier steps. | Always validate the full `CheckoutSchema` in `handleSubmit`. |
| **Using numeric step indices when steps are conditional** | Adding/removing a conditional step shifts all indices. | Store stable string `stepId`s in `state/` and filter active steps. |

---

## 5. React Internals: Beneath the Abstraction

Because RHF stores field values in a ref-backed internal object rather than React component state, unmounting `<DetailsStep />` when `stepId` changes to `'address'` removes the DOM `<input>` nodes without erasing their keys from RHF's `_formValues`. When the user clicks **Back** and `<DetailsStep />` remounts, `register('firstName')` attaches to the new DOM `<input>` and immediately hydrates its `value` from `_formValues.firstName`.

---

## 6. Performance, Bundling & React Compiler

- **Zustand v5**: Uses `useSyncExternalStore` natively; always wrap multi-field selectors in `useShallow` to avoid infinite re-render loops.
- **Step code splitting**: Heavy steps (e.g., Stripe payment) can be lazy-loaded with `React.lazy` while `model/` holds the lightweight form state.
- **React Compiler**: Pure `ui/` step components memoize cleanly between step transitions.

---

## 7. Accessibility (a11y) & Usability

- Move focus to the new step's heading (`tabIndex={-1}` + `headingRef.current?.focus()`) when `stepId` changes so keyboard/screen-reader users aren't stranded on a removed "Next" button.
- Mark the active step in the progress list with `aria-current="step"`.
- On failed `trigger()`, call `setFocus(firstInvalidField)` so keyboard users land directly on the problem field.

---

## 8. Testing & Verification Patterns

```ts
import { describe, it, expect, beforeEach } from 'vitest';
import { useWizardStore } from './state/wizardStore';

describe('wizardStore (state/ unit test)', () => {
  beforeEach(() => useWizardStore.getState().resetWizard());

  it('transitions steps and resets cleanly', () => {
    expect(useWizardStore.getState().stepId).toBe('details');
    useWizardStore.getState().setStep('address');
    expect(useWizardStore.getState().stepId).toBe('address');
    useWizardStore.getState().resetWizard();
    expect(useWizardStore.getState().stepId).toBe('details');
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **Zustand v4 -> v5** | Object selectors without `useShallow` can trigger infinite loops in v5. | Import `useShallow` from `'zustand/react/shallow'`. |
| **React 18 -> 19 / Zod v4** | `DetailsSchema.extend(AddressSchema.shape)` replaces deprecated `.merge()` patterns. | Use `.extend(other.shape)` in Zod v4 schemas. |

---

## 10. Security & Hardening

- **Never persist sensitive fields** (passwords, CVVs, SSNs) in `localStorage`/`sessionStorage` draft auto-saves.
- **Validate persisted drafts** with `CheckoutSchema.partial().safeParse(JSON.parse(raw))` before passing to `defaultValues` in case stored JSON is stale or tampered with.

---

## 11. Real-World Case Study

A fintech KYC onboarding flow originally used 4 separate `useForm` hooks merged manually into a React Context. Users who clicked "Back" to fix a typo lost uploaded documents or saw stale validation states. Consolidating into **one `useForm` in `model/`**, storing active `stepId` in a **Zustand `state/` store**, and validating per-step with `trigger(step.fields)` eliminated data-loss bug reports completely.

---

## 12. Interview Q&A

<details>
<summary>1. Why is one `useForm` instance usually better than one `useForm` per wizard step?</summary>

A single `useForm` keeps all values in one store, makes Back/Forward navigation lossless, supports cross-step validation on final submit, and avoids manual merging logic.
</details>

<details>
<summary>2. How do you validate only the active step before advancing?</summary>

Call `await trigger([...currentStep.fields])`. RHF runs validation exclusively for those field names and returns `true` only if all of them pass.
</details>

<details>
<summary>3. What happens if `shouldUnregister: true` is enabled on a multi-step form?</summary>

When Step 1 unmounts as Step 2 renders, RHF deletes Step 1's values from form state, causing data loss when the user reaches the Review step or clicks Back.
</details>

<details>
<summary>4. Why store `stepId` in Zustand (`state/`) instead of inside `domain/`?</summary>

`stepId` is transient client UI navigation state, not a business domain entity. Keeping it in `state/` separates navigation concerns from form payload schemas in `domain/`.
</details>

<details>
<summary>5. Why is `useShallow` required for multi-key Zustand v5 selectors?</summary>

Zustand v5 uses `useSyncExternalStore` directly; returning a fresh object literal `{ stepId, setStep }` on every snapshot check without `useShallow` fails reference equality and causes infinite re-renders.
</details>

<details>
<summary>6. How do you prevent users from skipping steps via URL query params like `?step=review`?</summary>

Validate prior steps' fields on mount (or route loader) and redirect `stepId` back to the earliest step that fails validation.
</details>

<details>
<summary>7. What accessibility step is critical whenever a wizard advances to the next step?</summary>

Move focus to the new step's heading (`tabIndex={-1}`) or first input, and mark the current progress item with `aria-current="step"`.
</details>

<details>
<summary>8. How do you handle variable/conditional steps (e.g., Business vs. Personal)?</summary>

Filter an ordered `STEPS` array by the watched account type using `useWatch`, and store stable string `stepId`s instead of numeric array indices.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Merge Two Step Schemas in `domain/`</summary>

Combine `AccountStepSchema` and `BillingStepSchema` using Zod v4 `.extend()`.

```ts
import { z } from 'zod';

export const AccountStepSchema = z.object({ username: z.string().min(3) });
export const BillingStepSchema = z.object({ plan: z.enum(['free', 'pro']) });
export const FullSchema = AccountStepSchema.extend(BillingStepSchema.shape);
```
</details>

<details>
<summary>Exercise 2 (Easy): Zustand Wizard Navigation Store</summary>

Create a `state/useStepStore.ts` with `stepId`, `next`, `back`, and `reset`.

```ts
import { create } from 'zustand';

const ORDER = ['account', 'billing', 'confirm'] as const;
type Step = (typeof ORDER)[number];

export const useStepStore = create<{
  step: Step;
  next: () => void;
  back: () => void;
}>((set) => ({
  step: 'account',
  next: () => set((s) => ({ step: ORDER[Math.min(ORDER.length - 1, ORDER.indexOf(s.step) + 1)] })),
  back: () => set((s) => ({ step: ORDER[Math.max(0, ORDER.indexOf(s.step) - 1)] })),
}));
```
</details>

<details>
<summary>Exercise 3 (Medium): Step-Scoped Validation Gate</summary>

Write a `handleNext` function that validates `['username']` before calling `store.next()`.

```ts
async function handleNext(
  trigger: (fields: ('username' | 'plan')[]) => Promise<boolean>,
  advance: () => void
) {
  const ok = await trigger(['username']);
  if (ok) advance();
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Focus Heading on Step Transition</summary>

Move focus to the step heading whenever `stepId` changes.

```tsx
import { useEffect, useRef } from 'react';

export function StepHeading({ stepId, title }: { stepId: string; title: string }) {
  const ref = useRef<HTMLHeadingElement>(null);
  useEffect(() => {
    ref.current?.focus();
  }, [stepId]);
  return <h2 ref={ref} tabIndex={-1}>{title}</h2>;
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Safe `sessionStorage` Draft Persistence</summary>

Persist non-sensitive wizard values to `sessionStorage` and validate on restore.

```ts
import { z } from 'zod';

const DraftSchema = z.object({ firstName: z.string(), email: z.string() }).partial();

export function loadDraft(key: string) {
  try {
    const raw = sessionStorage.getItem(key);
    if (!raw) return {};
    const parsed = DraftSchema.safeParse(JSON.parse(raw));
    return parsed.success ? parsed.data : {};
  } catch {
    return {};
  }
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Conditional Step Filtering</summary>

Derive active steps when `accountType === 'business'` adds a `'company'` step.

```ts
export function getActiveSteps(accountType: 'personal' | 'business') {
  const all = [
    { id: 'details', when: () => true },
    { id: 'company', when: () => accountType === 'business' },
    { id: 'review', when: () => true },
  ] as const;
  return all.filter((s) => s.when());
}
```
</details>

---

**Navigation:** [← Previous: Dynamic Forms](./03-dynamic-forms.md) | [Module Index](./README.md) | [Next: Form Submission and Errors →](./05-form-submission-and-errors.md)
