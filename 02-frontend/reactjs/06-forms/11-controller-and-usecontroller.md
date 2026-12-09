# `Controller` and `useController` for Design-System Inputs

- **Topic**: `06-forms`
- **React version**: React 19.3 (React Hook Form 7.93, Zod 4.6)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, React Hook Form 7.93, Zod 4.6
- **Bundle / compiler notes**: `useController` isolates re-renders to the hook consumer rather than the parent `useForm` root; ideal for `model/` field adapters.

---

## 1. Concept Overview

Native `<input>` elements work seamlessly with `register()` because they expose a DOM `value` and emit standard `ChangeEvent`s. Design-system components—such as a custom `<Select>`, `<DatePicker>`, `<Slider>`, or Radix/React Aria `<Switch>`—often expose a **controlled API** (`value: T`, `onChange: (next: T) => void`) rather than a native `<input>` `ref`.

RHF bridges this gap with `useController` (hook) and `<Controller>` (render-prop component). In our layered architecture, **`useController` lives in `model/`**, never in `ui/`. The `model/` view-model or field-adapter hook extracts `{ value, onChange, onBlur, ref, error }` and passes them as plain controlled props to a pure `ui/` component.

```text
model/useOrderFormViewModel.ts               ui/PureSelectField.tsx
┌──────────────────────────────────┐         ┌──────────────────────────────┐
│ useController({ name, control }) │ ──────▶ │ value={value}                │
│  ├─ field.value                  │  plain  │ onChange={onChange}          │
│  ├─ field.onChange(next)         │  props  │ onBlur={onBlur}              │
│  └─ fieldState.error?.message    │         │ error={error}                │
└──────────────────────────────────┘         └──────────────────────────────┘
```

### When to Use
- Design-system or third-party components that require `value` + `onChange(nextValue)` instead of a native DOM `ref`.
- Custom widgets where values are non-strings (objects, `Date`, `boolean`, enums) and you want isolated re-renders per field.

### When NOT to Use
- Plain `<input>`, `<textarea>`, or native `<select>` elements where `register()` works without extra React re-renders.

---

## 2. Key Mechanics & Architecture

Calling `useController({ name, control, defaultValue, rules, shouldUnregister })` returns three objects:
1. **`field`**: `{ name, value, onChange, onBlur, ref, disabled }`.
   - `onChange` accepts either a `ChangeEvent` **or** a raw value (`onChange('express')`, `onChange(true)`).
   - `ref` should be attached to the focusable element so RHF can auto-focus on validation failure.
2. **`fieldState`**: `{ invalid, isDirty, isTouched, isValidating, error }`—lazily subscribed just for this field.
3. **`formState`**: `{ isSubmitting, isSubmitted, ... }`—scoped form state.

### `useController` vs `<Controller>` in Layered Apps
- **`useController` in `model/`**: Keeps `ui/` 100% free of `react-hook-form` imports and makes the field adapter testable with `renderHook`.
- **`<Controller>` in a thin container**: Acceptable only inside `model/` (e.g., `OrderFormContainer.tsx`) when wrapping a `ui/` component without adding extra props to the main view-model, though `useController` is cleaner.

### Technical Characteristics Table

| Characteristic | Behavior in React Hook Form 7.93 + React 19.3 |
| :--- | :--- |
| **Execution Phase** | `useController` subscribes via RHF's internal subject during render/effect and triggers a local `useState` update only for the hook's owner when that field changes. |
| **Batching Semantics** | Calling `field.onChange(next)` updates RHF's store and schedules a React 19 batched re-render for the `useController` subscriber. |
| **StrictMode Behavior** | Double-mount re-subscribes cleanly; pass `defaultValue` at `useForm` level to avoid `undefined` initial `value` warnings. |
| **React Compiler Impact** | Returning plain `{ value, onChange, onBlur, ref, error }` props from `model/` allows React Compiler to memoize the downstream `ui/` component cleanly. |

---

## 3. Real-World Code Examples

### Pure `ui/` Controlled Select + `model/` `useController` Adapter

```tsx
// ui/PureSelectField.tsx (zero react-hook-form imports)
import type { Ref } from 'react';

export interface SelectOption<T extends string> {
  value: T;
  label: string;
}

export interface PureSelectFieldProps<T extends string> {
  id: string;
  label: string;
  name: string;
  value: T;
  options: readonly SelectOption<T>[];
  onChange: (next: T) => void;
  onBlur: () => void;
  ref?: Ref<HTMLSelectElement>;
  error?: string;
}

export function PureSelectField<T extends string>({
  id,
  label,
  name,
  value,
  options,
  onChange,
  onBlur,
  ref,
  error,
}: PureSelectFieldProps<T>) {
  return (
    <div>
      <label htmlFor={id}>{label}</label>
      <select
        id={id}
        name={name}
        ref={ref}
        value={value}
        onChange={(e) => onChange(e.target.value as T)}
        onBlur={onBlur}
        aria-invalid={Boolean(error)}
      >
        {options.map((opt) => (
          <option key={opt.value} value={opt.value}>
            {opt.label}
          </option>
        ))}
      </select>
      {error ? <p role="alert">{error}</p> : null}
    </div>
  );
}
```

```ts
// model/useOrderFormViewModel.ts (useController lives in model/)
import { useController, useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { OrderFormSchema, type OrderFormInput } from '../domain/orderSchema';

export function useOrderFormViewModel(onValid: (data: OrderFormInput) => void) {
  const { control, handleSubmit } = useForm<OrderFormInput>({
    resolver: zodResolver(OrderFormSchema),
    defaultValues: { email: '', username: '', priority: 'standard', items: [{ sku: 'A1', qty: 1 }] },
  });

  const priorityController = useController({ name: 'priority', control });

  return {
    priorityField: {
      name: priorityController.field.name,
      value: priorityController.field.value,
      onChange: priorityController.field.onChange,
      onBlur: priorityController.field.onBlur,
      ref: priorityController.field.ref,
      error: priorityController.fieldState.error?.message,
    },
    submit: handleSubmit(onValid),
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
| Importing `Controller` or `useController` in `ui/` | Leaks RHF dependency into `ui/`, making design-system components untestable without `FormProvider` | Put `useController` in `model/` and pass `{ value, onChange, onBlur, error }` to `ui/` |
| Omitting `defaultValues` for a `useController` field | `field.value` starts as `undefined`, switching a React `<input>` from uncontrolled to controlled | Always initialize every controlled field in `useForm({ defaultValues })` |
| Mixing `register('priority')` and `useController({ name: 'priority' })` | Two subscriptions fight over the same field path | Use one or the other per field path, never both |
| Spreading `field` onto a component that expects `onValueChange` | Radix/React Aria components use `onValueChange` or `onCheckedChange`, not `onChange` | Map `onValueChange: field.onChange` explicitly in `model/` |
| Ignoring `field.ref` on custom components | `handleSubmit` cannot focus the invalid control on submit error | Accept `ref` prop in React 19 `ui/` component and attach to the focusable trigger |
| Calling `useController` inside a loop with dynamic array length | Violates React's Rules of Hooks if items are added/removed | Wrap each row in a child `model/` hook/container or use `register` with `useFieldArray` |

---

## 5. React Internals: Beneath the Abstraction

Under the hood, `useController` registers a field-level subscription on `control._subjects.state` filtered to `name`.
- When `field.onChange(nextValue)` is called, RHF updates `_formValues` synchronously, runs field validation if configured, and emits an event on `_subjects.state` **only for subscribers matching `name`**.
- Only the component calling `useController` re-renders—the parent form component holding `useForm()` does **not** re-render unless it separately subscribed to `formState.errors` or `watch()`.

---

## 6. Performance, Bundling & React Compiler

- **Isolating re-renders**: Putting `useController` inside a dedicated `model/` field-container (e.g., `<PriorityFieldContainer control={control} />`) ensures changing `priority` never re-renders sibling fields.
- **Controlled overhead**: Unlike `register()`, `useController` triggers a React re-render on every `field.onChange` call. Avoid `useController` for rapid-typing `<input type="text">` fields unless you need live controlled formatting.

---

## 7. Accessibility (a11y) & Usability

- **Focus management**: Passing `field.ref` to the custom control's trigger (e.g., `<button ref={ref}>` for a custom Select) lets RHF move keyboard focus to the failing widget on submit.
- **Error state**: Pass `fieldState.invalid` or `Boolean(error)` to `aria-invalid` and connect `aria-describedby` to the error `<p role="alert">`.

---

## 8. Testing & Verification Patterns

Test `ui/PureSelectField` with plain props (`value`, `onChange: vi.fn()`) and test `useOrderFormViewModel` with `renderHook`:

```tsx
await user.selectOptions(screen.getByLabelText('Priority'), 'express');
expect(handleChange).toHaveBeenCalledWith('express');
```

---

## 9. Version History & Migration (React 17 → 18 → 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `Controller` render-prop common; `forwardRef` needed for `field.ref` | Wrap custom UI components in `forwardRef`. |
| **React 18** | RHF v7 `useController` stabilized with isolated `fieldState` | Prefer `useController` over `Controller` for custom hooks. |
| **React 19.3** | `ref` is a regular prop; React Compiler memoizes pure `ui/` views | Pass `field.ref` to `ui/` `ref` prop directly without `forwardRef`. |

---

## 10. Security & Hardening

- **Validate enum/union values in `domain/`**: Never assume a controlled `<Select>` can only emit UI options—malicious clients can submit arbitrary strings. Keep `z.enum([...])` in `domain/` and validate on the server.
- **Avoid `dangerouslySetInnerHTML` in custom option labels**: Render option labels as plain JSX text nodes.

---

## 11. Real-World Case Study

A SaaS billing settings page used a Radix `<Switch>` and a custom `<CurrencySelect>` inside `ui/BillingFormView.tsx`. Initially, developers imported `<Controller>` directly in `ui/`, which broke unit tests and failed `eslint` boundary checks. Moving `useController` into `model/useBillingViewModel.ts` and mapping `checked: field.value, onCheckedChange: field.onChange` reduced `ui/BillingFormView.test.tsx` setup from 40 lines of `FormProvider` boilerplate to 5 lines of plain props.

---

## 12. Interview Q&A

<details>
<summary>1. When should you choose `useController` over `register`?</summary>

Use `useController` for controlled design-system components (custom `<Select>`, `<DatePicker>`, `<Switch>`) that accept `value`/`onChange(nextValue)` instead of a native DOM `input` `ref`.
</details>

<details>
<summary>2. How do you use `useController` without violating `ui/` layer boundaries?</summary>

Call `useController` inside `model/` (a view-model or field-adapter hook) and pass `{ value, onChange, onBlur, ref, error }` as plain props to the `ui/` component.
</details>

<details>
<summary>3. Why must `defaultValues` be provided when using `useController`?</summary>

If `defaultValues` is omitted, `field.value` starts as `undefined`, which causes React to warn when a controlled input transitions from uncontrolled (`undefined`) to controlled (`string`).
</details>

<details>
<summary>4. Does `useController` re-render the entire form on every change?</summary>

No. `useController` subscribes only to its own field path and re-renders only the component/hook calling `useController`, unless the parent `useForm` also subscribed to `watch()` or `formState`.
</details>

<details>
<summary>5. How does `field.onChange` handle non-event values?</summary>

RHF's `useController` `field.onChange` accepts either a synthetic `ChangeEvent` or any raw JavaScript value (e.g., `boolean`, `Date`, `number`, or object).
</details>

<details>
<summary>6. Why is `field.ref` still important for controlled components?</summary>

RHF calls `field.ref.focus()` to move keyboard focus to the first invalid field when `handleSubmit` detects a validation error.
</details>

<details>
<summary>7. What is the difference between `fieldState.isDirty` and `formState.isDirty`?</summary>

`fieldState.isDirty` tracks whether that specific controlled field differs from its `defaultValue`; `formState.isDirty` tracks whether any field in the entire form differs.
</details>

<details>
<summary>8. Can you use `useController` inside `fields.map(...)` for a dynamic list?</summary>

No—calling hooks conditionally or in a dynamic loop violates Rules of Hooks. Instead, render a dedicated child component/container per `field.id` that calls `useController`.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Pure `Switch` Component</summary>

Build `ui/PureSwitch.tsx` accepting `{ id, label, checked, onCheckedChange, onBlur, ref }` with zero RHF imports.

```tsx
import type { Ref } from 'react';

export interface PureSwitchProps {
  id: string;
  label: string;
  checked: boolean;
  onCheckedChange: (next: boolean) => void;
  onBlur: () => void;
  ref?: Ref<HTMLButtonElement>;
}

export function PureSwitch({ id, label, checked, onCheckedChange, onBlur, ref }: PureSwitchProps) {
  return (
    <button
      id={id}
      ref={ref}
      type="button"
      role="switch"
      aria-checked={checked}
      onClick={() => onCheckedChange(!checked)}
      onBlur={onBlur}
    >
      {label}: {checked ? 'On' : 'Off'}
    </button>
  );
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Adapting `useController` to `PureSwitch` in `model/`</summary>

Map `useController` output to `PureSwitchProps` inside `model/`.

```ts
const { field } = useController({ name: 'marketingOptIn', control });
const switchProps = {
  checked: Boolean(field.value),
  onCheckedChange: field.onChange,
  onBlur: field.onBlur,
  ref: field.ref,
};
```
</details>

<details>
<summary>Exercise 3 (Medium): Transforming Output Values Before RHF Stores Them</summary>

Ensure a controlled numeric slider always stores an integer even if the widget emits floats.

```ts
const { field } = useController({ name: 'discount', control });
const sliderProps = {
  value: field.value,
  onChange: (raw: number) => field.onChange(Math.round(raw)),
};
```
</details>

<details>
<summary>Exercise 4 (Medium): Isolated Field Container</summary>

Create a thin `model/` container `<PriorityFieldContainer control={control} />` so changing `priority` never re-renders sibling inputs.

```tsx
import { useController, type Control } from 'react-hook-form';
import { PureSelectField } from '../ui/PureSelectField';
import type { OrderFormInput } from '../domain/orderSchema';

export function PriorityFieldContainer({ control }: { control: Control<OrderFormInput> }) {
  const { field, fieldState } = useController({ name: 'priority', control });
  return (
    <PureSelectField
      id="priority"
      label="Priority"
      name={field.name}
      value={field.value}
      options={[
        { value: 'standard', label: 'Standard' },
        { value: 'express', label: 'Express' },
      ]}
      onChange={field.onChange}
      onBlur={field.onBlur}
      ref={field.ref}
      error={fieldState.error?.message}
    />
  );
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Testing `PureSelectField` Without Providers</summary>

Write a Vitest + RTL test verifying `onChange` receives `'express'` when selected.

```tsx
render(
  <PureSelectField
    id="priority"
    label="Priority"
    name="priority"
    value="standard"
    options={[
      { value: 'standard', label: 'Standard' },
      { value: 'express', label: 'Express' },
    ]}
    onChange={handleChange}
    onBlur={vi.fn()}
  />
);
await user.selectOptions(screen.getByLabelText('Priority'), 'express');
expect(handleChange).toHaveBeenCalledWith('express');
```
</details>

<details>
<summary>Exercise 6 (Hard): Multi-Select Tag Adapter</summary>

Adapt `useController` for a `string[]` tag picker where `ui/` emits `{ tags: string[], onAddTag, onRemoveTag }`.

```ts
const { field, fieldState } = useController({ name: 'tags', control });
const tags: string[] = field.value ?? [];
const tagPickerProps = {
  tags,
  onAddTag: (tag: string) => {
    if (!tags.includes(tag)) field.onChange([...tags, tag]);
  },
  onRemoveTag: (tag: string) => field.onChange(tags.filter((t) => t !== tag)),
  error: fieldState.error?.message,
};
```
</details>

---

**Navigation:** [← Previous: register in Depth](./10-register-in-depth.md) | [Module Index](./README.md) | [Next: formState Subscriptions and Re-Renders →](./12-formstate-subscriptions-and-rerenders.md)
