# Form Controls

- **Topic**: `09-ui-components`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Radix form primitives (`Checkbox`, `RadioGroup`, `Switch`, `Select`, `Slider`) render accessible `<button>`/`<span>` controls rather than native `<input>` elements; React 19 passes `ref` as a regular prop without `forwardRef`.

---

## 1. Concept Overview

Design-system form controls fall into two categories:
1. **Native-backed controls** (`Input`, `Textarea`): wrap `<input>` / `<textarea>` and accept React 19 `ref` + `name` + `onChange` + `onBlur`.
2. **Custom headless controls** (`Checkbox`, `Switch`, `RadioGroup`, `Select`, `Slider`): render ARIA-compliant `<button role="checkbox">` or `role="combobox"` elements with custom value/callback pairs (`checked`/`onCheckedChange`, `value`/`onValueChange`).

In our layered architecture, **Zod v4 schemas live in `domain/`**, **React Hook Form (`useForm`, `useController`) lives in `model/`**, and **`ui/` form components remain strictly presentational** (receiving plain `{ value, onChange, error }` or spreadable field attributes—never importing `react-hook-form` or `zod`).

```text
  domain/ (InviteSchema via Zod v4)
     │
     ▼
  model/ (useInviteFormViewModel: useForm + useController)
     │  passes plain field props { value, onChange, error }
     ▼
  ui/ (InviteFormView) ──▶ shared/ui/ (Input, Select, Switch, Checkbox)
```

---

## 2. Key Mechanics & Architecture

### Control Prop & Value Contract

| Control | Backing Element | Value Prop | Change Callback | Emitted Type |
| :--- | :--- | :--- | :--- | :--- |
| **`Input` / `Textarea`** | Native `<input>` / `<textarea>` | `value` / `defaultValue` | `onChange` | `ChangeEvent<HTMLInputElement>` |
| **`Checkbox`** | `<button role="checkbox">` | `checked` | `onCheckedChange` | `boolean \| "indeterminate"` |
| **`Switch`** | `<button role="switch">` | `checked` | `onCheckedChange` | `boolean` |
| **`RadioGroup`** | `role="radiogroup"` | `value` | `onValueChange` | `string` |
| **`Select`** | `role="combobox"` + `listbox` | `value` | `onValueChange` | `string` |
| **`Slider`** | `role="slider"` | `value` | `onValueChange` | `number[]` (always array) |

### Technical Characteristics Table

| Characteristic | Behavior in Form Controls + React 19 |
| :--- | :--- |
| **Execution Phase** | Uncontrolled `register()` attaches `ref` in commit phase; controlled Radix controls update via render props. |
| **Batching Semantics** | RHF `formState` Proxy notifies only subscribed fields; React 19 batches validation + error renders. |
| **StrictMode Behavior** | Safe under double-invocation; controlled `defaultValues` prevent uncontrolled-to-controlled warnings. |
| **React Compiler Impact** | Compiler 1.0 memoizes field wrappers when `value`, `error`, and `onChange` references are stable. |

---

## 3. Real-World Code Examples

### Basic: Native-Backed `Input` with React 19 `ref` Prop (`shared/ui/`)

```tsx
// src/shared/ui/Input.tsx
import type { ComponentProps } from "react";
import { cn } from "../utils/cn";

export function Input({ className, type = "text", ref, ...props }: ComponentProps<"input">) {
  return (
    <input
      ref={ref}
      type={type}
      className={cn(
        "flex h-9 w-full rounded-md border border-input bg-transparent px-3 py-1 text-sm shadow-xs transition-colors aria-invalid:border-destructive focus-visible:outline-2",
        className,
      )}
      {...props}
    />
  );
}
```

### Realistic: Layered Form (`domain/` + `model/` + `ui/`)

Keep Zod v4 in `domain/`, RHF `useForm` + `useController` in `model/`, and pure props in `ui/`:

```ts
// src/features/invites/domain/inviteSchema.ts
import { z } from "zod";

export const InviteSchema = z.object({
  email: z.email({ error: "Enter a valid email address" }),
  role: z.enum(["admin", "editor", "viewer"], { error: "Choose a role" }),
  notifications: z.boolean(),
  termsAccepted: z.boolean().refine((v) => v, { error: "You must accept the terms" }),
});

export type InviteInput = z.infer<typeof InviteSchema>;
```

```ts
// src/features/invites/model/useInviteFormViewModel.ts
import { zodResolver } from "@hookform/resolvers/zod";
import { useController, useForm } from "react-hook-form";
import { InviteSchema, type InviteInput } from "../domain/inviteSchema";

export function useInviteFormViewModel(onInvite: (data: InviteInput) => Promise<void>) {
  const {
    register,
    control,
    handleSubmit,
    formState: { errors, isSubmitting },
  } = useForm<InviteInput>({
    resolver: zodResolver(InviteSchema),
    defaultValues: {
      email: "",
      role: "viewer",
      notifications: true,
      termsAccepted: false,
    },
  });

  const roleCtrl = useController({ name: "role", control });
  const notifyCtrl = useController({ name: "notifications", control });
  const termsCtrl = useController({ name: "termsAccepted", control });

  return {
    emailProps: register("email"),
    roleProps: {
      value: roleCtrl.field.value,
      onValueChange: roleCtrl.field.onChange,
      onBlur: roleCtrl.field.onBlur,
    },
    notifyProps: {
      checked: notifyCtrl.field.value,
      onCheckedChange: notifyCtrl.field.onChange,
    },
    termsProps: {
      checked: termsCtrl.field.value,
      onCheckedChange: (checked: boolean | "indeterminate") =>
        termsCtrl.field.onChange(checked === true),
    },
    errors: {
      email: errors.email?.message,
      role: errors.role?.message,
      termsAccepted: errors.termsAccepted?.message,
    },
    isSubmitting,
    onSubmit: handleSubmit(onInvite),
  };
}
```

```tsx
// src/features/invites/ui/InviteFormView.tsx (Presentational UI only)
import type { ComponentProps, FormEventHandler } from "react";
import { Button } from "../../../shared/ui/Button";
import { Checkbox } from "../../../shared/ui/Checkbox";
import { Input } from "../../../shared/ui/Input";
import { Label } from "../../../shared/ui/Label";
import { Select, SelectContent, SelectItem, SelectTrigger, SelectValue } from "../../../shared/ui/Select";
import { Switch } from "../../../shared/ui/Switch";

export interface InviteFormViewProps {
  emailProps: ComponentProps<"input">;
  roleProps: { value: string; onValueChange: (v: string) => void; onBlur: () => void };
  notifyProps: { checked: boolean; onCheckedChange: (v: boolean) => void };
  termsProps: { checked: boolean; onCheckedChange: (v: boolean | "indeterminate") => void };
  errors: { email?: string; role?: string; termsAccepted?: string };
  isSubmitting: boolean;
  onSubmit: FormEventHandler<HTMLFormElement>;
}

export function InviteFormView({
  emailProps,
  roleProps,
  notifyProps,
  termsProps,
  errors,
  isSubmitting,
  onSubmit,
}: InviteFormViewProps) {
  return (
    <form onSubmit={onSubmit} className="space-y-5" noValidate>
      <div className="space-y-1.5">
        <Label htmlFor="invite-email">Email</Label>
        <Input
          id="invite-email"
          type="email"
          aria-invalid={!!errors.email}
          aria-describedby={errors.email ? "invite-email-err" : undefined}
          {...emailProps}
        />
        {errors.email && (
          <p id="invite-email-err" role="alert" className="text-sm text-destructive">
            {errors.email}
          </p>
        )}
      </div>

      <div className="space-y-1.5">
        <Label htmlFor="invite-role">Role</Label>
        <Select value={roleProps.value} onValueChange={roleProps.onValueChange}>
          <SelectTrigger id="invite-role" aria-invalid={!!errors.role} onBlur={roleProps.onBlur}>
            <SelectValue placeholder="Choose a role" />
          </SelectTrigger>
          <SelectContent>
            <SelectItem value="admin">Admin</SelectItem>
            <SelectItem value="editor">Editor</SelectItem>
            <SelectItem value="viewer">Viewer</SelectItem>
          </SelectContent>
        </Select>
      </div>

      <div className="flex items-center gap-2">
        <Switch id="invite-notify" {...notifyProps} />
        <Label htmlFor="invite-notify">Email notifications</Label>
      </div>

      <div className="space-y-1">
        <div className="flex items-center gap-2">
          <Checkbox id="invite-terms" {...termsProps} />
          <Label htmlFor="invite-terms">I accept the terms</Label>
        </div>
        {errors.termsAccepted && (
          <p role="alert" className="text-sm text-destructive">{errors.termsAccepted}</p>
        )}
      </div>

      <Button type="submit" disabled={isSubmitting}>
        {isSubmitting ? "Sending..." : "Send invite"}
      </Button>
    </form>
  );
}
```

### Edge Case: `Slider` Array Value & `type="number"` Strings

- **Slider**: Radix `Slider` always expects and emits `number[]` (e.g., `[50]`). Adapt in `model/` (`value={[field.value]}`, `onValueChange={([v]) => field.onChange(v)}`).
- **Number inputs**: `<input type="number">` emits strings unless `register("age", { valueAsNumber: true })` is used.

### Failure Mode & Fix: `"indeterminate"` Stored in Boolean State

```tsx
// Failure: Checkbox onCheckedChange can pass "indeterminate", breaking boolean Zod validation!
onCheckedChange={field.onChange}

// Fix: Narrow to strict boolean before forwarding to RHF field state.
onCheckedChange={(checked) => field.onChange(checked === true)}
```

```text
Failure: checked = "indeterminate" -> Zod z.boolean() throws type error
Fixed:   checked === true          -> strict boolean (true | false)
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Calling `register()` on Radix `Checkbox`, `Switch`, or `Select` | They render `<button>` with custom `onCheckedChange`/`onValueChange`, not native `<input>` | Wire `useController` in `model/` and pass `{ value/checked, on*Change }` to `ui/` |
| Importing `useForm` or `zod` inside `ui/InviteFormView.tsx` | Violates `ui/` layer boundary; forces RHF setup in UI tests | Keep `useForm` in `model/` and `Zod` in `domain/` |
| Using `placeholder` instead of `<Label htmlFor="...">` | Placeholders vanish on typing and fail WCAG 2.2 SC 3.3.2 | Always associate a `<Label>` via `htmlFor` + `id` |
| Omitting `defaultValues` for controlled Radix inputs | Transitions from `undefined` (uncontrolled) to `"viewer"` (controlled) | Initialize every field in `useForm({ defaultValues })` |
| Passing `Slider` `number[]` directly into a `number` schema | Radix Slider always emits `[number]` | Unwrap `[v] => v` in the `model/` adapter |
| Communicating validation errors by red border only | Fails WCAG 2.2 SC 1.4.1 & screen-reader users | Render descriptive error text linked via `aria-describedby` + `aria-invalid` |

---

## 5. React Internals: Beneath the Abstraction

Radix custom controls render a visible `<button role="checkbox">` (for styling and ARIA) plus a **visually hidden native `<input>`** synchronized via `bubbles` events so native `<form>` `FormData` submissions still work when needed. In React 19, native `<input>` and `<button>` elements accept `ref` directly as a prop, and `useForm` / `useController` subscriptions isolate re-renders to only the fields whose `error` or `value` changed.

---

## 6. Performance, Bundling & React Compiler

- **Uncontrolled `Input` via `register()`**: Keystrokes do not re-render the parent form component on every character.
- **`useController` isolation**: Calling `useController` per field (or in small `model/` field adapters) ensures changing `Select` does not re-render unrelated form sections.
- **Zod v4**: `zod@4.x` (`z.email()`) compiles schemas up to ~14x faster than Zod v3 with smaller bundle footprint.

---

## 7. Accessibility (a11y) & Usability

- **Programmatic labels**: Pair `Label` (`htmlFor`) with control `id`; clicking the label focuses the control and screen readers announce its name.
- **Error association**: Set `aria-invalid={!!error}` and `aria-describedby={error ? "field-err" : undefined}` on the input/trigger, and `role="alert"` on the error message.
- **Switch vs. Checkbox**: Use `Switch` for immediate settings (e.g., "Dark mode") and `Checkbox` for choices submitted with a form (e.g., "Accept terms"). See [06-forms/02-react-hook-form](../06-forms/02-react-hook-form.md) and [06-forms/01-form-validation](../06-forms/01-form-validation.md).

---

## 8. Testing & Verification Patterns

Test `ui/` form views with props only—no `FormProvider` or Zod needed:

```tsx
// src/features/invites/ui/InviteFormView.test.tsx
import { render, screen } from "@testing-library/react";
import { describe, expect, it, vi } from "vitest";
import { InviteFormView } from "./InviteFormView";

describe("InviteFormView", () => {
  it("links email error via aria-describedby", () => {
    render(
      <InviteFormView
        emailProps={{ name: "email" }}
        roleProps={{ value: "viewer", onValueChange: vi.fn(), onBlur: vi.fn() }}
        notifyProps={{ checked: true, onCheckedChange: vi.fn() }}
        termsProps={{ checked: false, onCheckedChange: vi.fn() }}
        errors={{ email: "Enter a valid email address" }}
        isSubmitting={false}
        onSubmit={vi.fn()}
      />,
    );

    const input = screen.getByLabelText("Email");
    expect(input).toHaveAttribute("aria-invalid", "true");
    expect(input).toHaveAccessibleDescription("Enter a valid email address");
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `forwardRef` mandatory on `Input`/`Textarea` for `register()` | Legacy ref forwarding boilerplate |
| **React 18** | `useId()` simplified unique `htmlFor` / `aria-describedby` IDs | RHF v7 + Radix worked with `forwardRef` |
| **React 19** | `ref` is a normal prop; `<form action>` + `useActionState` available for native forms | Remove `forwardRef` from `shared/ui/Input.tsx` and `Textarea.tsx` |

---

## 10. Security & Hardening

- **Client validation is UX only**: Always re-validate submitted payloads on the backend; `noValidate` on `<form>` delegates UX validation to Zod in `domain/`, never security enforcement.
- **Autocomplete hygiene**: Set `autoComplete="current-password"`, `autoComplete="email"`, or `autoComplete="one-time-code"` intentionally; use `type="password"` for secrets.

---

## 11. Real-World Case Study

A SaaS onboarding form originally mixed `useForm`, `zodResolver`, and `fetch()` inside a 420-line `OnboardingForm.tsx` component, making UI tests require complex form-context mocks. Extracting `OnboardingSchema` to `domain/`, `useOnboardingFormViewModel` to `model/`, and keeping `OnboardingFormView` props-only in `ui/` allowed unit testing every validation rule in 5ms without DOM rendering and testing `ui/` error states with plain props.

---

## 12. Interview Q&A

<details>
<summary>1. Why does React Hook Form's `register()` work on `Input` but fail on Radix `Select` or `Switch`?</summary>
`register()` attaches a `ref` and native DOM `onChange` listener to an `<input>` or `<select>`. Radix `Select` and `Switch` render `<button>` elements with custom `onValueChange`/`onCheckedChange` callbacks, so they require `useController`.
</details>

<details>
<summary>2. How do you keep `ui/` form components decoupled from React Hook Form?</summary>
Call `useForm` and `useController` inside a `model/` view-model hook, and pass plain `{ value, onChange, onBlur, error }` or `register()` attribute objects as props to the presentational `ui/` component.
</details>

<details>
<summary>3. Why must `Checkbox`'s `onCheckedChange` be narrowed before storing in boolean state?</summary>
Radix `Checkbox` emits `boolean | "indeterminate"`. Narrowing with `checked === true` prevents `"indeterminate"` from leaking into boolean form fields.
</details>

<details>
<summary>4. What is the difference between `Switch` and `Checkbox` from a UX perspective?</summary>
`Switch` represents an immediate binary setting (auto-saved or instant toggle), whereas `Checkbox` represents a selection submitted later as part of a form.
</details>

<details>
<summary>5. Why is a `placeholder` never a substitute for a `<Label>`?</summary>
Placeholders disappear as soon as the user types, have low contrast by default, and are not reliably announced as accessible names by all screen readers.
</details>

<details>
<summary>6. How do `aria-invalid` and `aria-describedby` improve form accessibility?</summary>
`aria-invalid="true"` informs assistive tech that the field has an error, and `aria-describedby` pointing to the error `<p id="...">` causes screen readers to read the exact error message when the field is focused.
</details>

<details>
<summary>7. Why does Radix `Slider` use `number[]` for `value` and `onValueChange`?</summary>
Because `Slider` supports multi-thumb range sliders (`[min, max]`) with the same API as single-thumb sliders (`[value]`).
</details>

<details>
<summary>8. How does React 19 simplify `shared/ui/Input.tsx`?</summary>
`Input` accepts `ref` directly in `ComponentProps<"input">` without `React.forwardRef`, so `register("email")` attaches its ref cleanly.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Build a Presentational `FieldWrapper` Component (`shared/ui/`)</summary>
Render a `Label`, child control slot, and accessible error message linked by `id`.

```tsx
import type { ReactNode } from "react";
import { Label } from "./Label";

export function FieldWrapper({
  id,
  label,
  error,
  children,
}: {
  id: string;
  label: string;
  error?: string;
  children: ReactNode;
}) {
  return (
    <div className="space-y-1.5">
      <Label htmlFor={id}>{label}</Label>
      {children}
      {error && (
        <p id={`${id}-error`} role="alert" className="text-sm text-destructive">
          {error}
        </p>
      )}
    </div>
  );
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Add `valueAsNumber` for an Age Input in `model/`</summary>
Ensure RHF emits a `number` instead of a `string` for `<input type="number">`.

```ts
const ageFieldProps = register("age", { valueAsNumber: true });
```
</details>

<details>
<summary>Exercise 3 (Medium): Adapt Radix `Slider` (`number[]`) to a Single `number` in `model/`</summary>
Convert `number` ↔ `[number]` in `model/` so `ui/` remains clean.

```ts
export function toSliderProps(value: number, onChange: (next: number) => void) {
  return {
    value: [value] as number[],
    onValueChange: ([next]: number[]) => onChange(next ?? 0),
  };
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Write a Zod v4 Schema in `domain/` with Custom Errors</summary>
Validate a profile form using Zod v4's unified `error` option.

```ts
import { z } from "zod";

export const ProfileSchema = z.object({
  displayName: z.string().min(2, { error: "Name must be at least 2 characters" }),
  plan: z.enum(["free", "pro"], { error: "Select a valid plan" }),
});
```
</details>

<details>
<summary>Exercise 5 (Hard): Wire `useController` for a Presentational `RadioGroup` (`model/` + `ui/`)</summary>
Pass `value` and `onValueChange` from `model/` to a props-only `BillingCycleRadios` in `ui/`.

```tsx
import { Label } from "../shared/ui/Label";
import { RadioGroup, RadioGroupItem } from "../shared/ui/RadioGroup";

export function BillingCycleRadios({
  value,
  onValueChange,
}: {
  value: "monthly" | "yearly";
  onValueChange: (next: "monthly" | "yearly") => void;
}) {
  return (
    <RadioGroup
      value={value}
      onValueChange={(v) => onValueChange(v as "monthly" | "yearly")}
      aria-label="Billing cycle"
    >
      <div className="flex items-center gap-2">
        <RadioGroupItem value="monthly" id="cycle-monthly" />
        <Label htmlFor="cycle-monthly">Monthly</Label>
      </div>
      <div className="flex items-center gap-2">
        <RadioGroupItem value="yearly" id="cycle-yearly" />
        <Label htmlFor="cycle-yearly">Yearly</Label>
      </div>
    </RadioGroup>
  );
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Test `InviteFormView` Submission & Error Rendering in Vitest</summary>
Verify `onSubmit` is called when submitting the presentational form with valid props.

```tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { describe, expect, it, vi } from "vitest";
import { InviteFormView } from "./InviteFormView";

describe("InviteFormView submit", () => {
  it("invokes onSubmit when Send invite is clicked", async () => {
    const user = userEvent.setup();
    const onSubmit = vi.fn((e) => e.preventDefault());
    render(
      <InviteFormView
        emailProps={{ name: "email", defaultValue: "ada@acme.dev" }}
        roleProps={{ value: "viewer", onValueChange: vi.fn(), onBlur: vi.fn() }}
        notifyProps={{ checked: true, onCheckedChange: vi.fn() }}
        termsProps={{ checked: true, onCheckedChange: vi.fn() }}
        errors={{}}
        isSubmitting={false}
        onSubmit={onSubmit}
      />,
    );
    await user.click(screen.getByRole("button", { name: "Send invite" }));
    expect(onSubmit).toHaveBeenCalledTimes(1);
  });
});
```
</details>

---

**Navigation:** [← Previous: Command Palette](./05-command-palette.md) | [Module Index](./README.md) | [Next: Data Tables →](./07-data-tables.md)
