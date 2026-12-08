# Utility Types

- **Topic**: `04-typescript-with-react`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Utility types, `as const` assertions, and `satisfies` checks are purely compile-time constructs (except `as const` runtime objects); Zod v4 schemas live in `domain/` for boundary validation.

---

## 1. Concept Overview

Utility types derive **new types from a single source of truth** instead of duplicating object definitions across files. When a `domain/` entity changes, every derived `api/` payload, `model/` view-model, and `ui/` prop contract updates automatically—or fails `tsc --noEmit` immediately if a consumer is out of sync.

```text
domain/ (User + userSchema)
   ├──▶ Pick / Omit ──────────▶ api/ (CreateUserDto, UpdateUserDto)
   ├──▶ ReturnType / Awaited ─▶ model/ (useUserViewModel return contract)
   └──▶ ComponentProps / Omit ▶ ui/ (ButtonProps, TextFieldProps)
```

---

## 2. Key Mechanics & Architecture

### Core TypeScript & React Utility Types

| Utility | Effect | Primary Layer & Use Case |
| :--- | :--- | :--- |
| `Pick<T, K>` / `Omit<T, K>` | Selects or removes keys `K` | `domain/` DTOs; `Omit<ComponentProps<"input">, "size">` in `ui/` |
| `Partial<T>` / `Required<T>` | Makes all keys optional / required | `api/` PATCH payloads (`Partial<Omit<User, "id">>`) |
| `Record<K, V>` | Exhaustive key-value map | `ui/` variant-to-class lookup tables (`Record<Variant, string>`) |
| `Exclude<T, U>` / `Extract<T, U>` | Filters union members | Narrowing `"idle" \| "loading" \| "error"` states |
| `NonNullable<T>` | Strips `null` and `undefined` | Narrowing optional `domain/` fields |
| `Awaited<ReturnType<typeof fn>>` | Resolved return type of async fn | Deriving types from `api/` client methods |
| `ComponentProps<T>` | Props of a tag or component (with React 19 `ref`) | Wrapping native elements or third-party components in `ui/` |

### Technical Characteristics Table

| Characteristic | Behavior / Specification |
| :--- | :--- |
| **Execution Phase** | Compile-time type transformation (`tsgo`); zero runtime execution |
| **Batching Semantics** | N/A |
| **StrictMode Behavior** | N/A |
| **React Compiler Impact** | `as const` and `satisfies` give React Compiler 1.0 immutable literal shapes for better constant propagation |

---

## 3. Real-World Code Examples

### 3.1 Basic: Deriving DTOs & Variant Maps

```tsx
const VARIANT_CLASSES = {
  primary: "bg-blue-600 text-white",
  secondary: "bg-zinc-200 text-zinc-900",
  danger: "bg-red-600 text-white",
} as const;

type Variant = keyof typeof VARIANT_CLASSES; // "primary" | "secondary" | "danger"

export function ActionButton({
  variant = "primary",
  label,
}: {
  variant?: Variant;
  label: string;
}) {
  return (
    <button type="button" className={VARIANT_CLASSES[variant]}>
      {label}
    </button>
  );
}
```

### 3.2 Realistic (Layered): Zod Schema + `Omit`/`Pick` + `ApiClient` + `ComponentProps`

```ts
// domain/member.ts (Pure TS + Zod v4 — single source of truth)
import { z } from "zod";

export const memberSchema = z.object({
  id: z.string(),
  name: z.string().min(1),
  email: z.string().email(),
  role: z.enum(["member", "admin"]),
});

export type Member = z.infer<typeof memberSchema>;
export type CreateMemberInput = Omit<Member, "id">;
export type UpdateMemberPatch = Partial<Omit<Member, "id">>;
```

```ts
// api/memberApi.ts
import type { CreateMemberInput, Member, UpdateMemberPatch } from "../domain/member";

export interface MemberApiClient {
  create(input: CreateMemberInput): Promise<Member>;
  update(id: string, patch: UpdateMemberPatch): Promise<Member>;
}

export type CreateMemberResult = Awaited<ReturnType<MemberApiClient["create"]>>;
```

```ts
// model/useMemberEditorViewModel.ts
import { useState } from "react";
import type { MemberApiClient } from "../api/memberApi";
import type { Member } from "../domain/member";

export type MemberEditorViewModel = {
  name: string;
  role: Member["role"];
  isSaving: boolean;
  onNameChange: (name: string) => void;
  onSave: () => Promise<void>;
};

export function useMemberEditorViewModel(
  initial: Pick<Member, "id" | "name" | "role">,
  api: MemberApiClient
): MemberEditorViewModel {
  const [name, setName] = useState(initial.name);
  const [isSaving, setIsSaving] = useState(false);

  return {
    name,
    role: initial.role,
    isSaving,
    onNameChange: setName,
    onSave: async () => {
      setIsSaving(true);
      try {
        await api.update(initial.id, { name });
      } finally {
        setIsSaving(false);
      }
    },
  };
}
```

```tsx
// ui/MemberNameField.tsx (Uses Omit<ComponentProps<"input">, "size"> — zero domain/ imports)
import type { ComponentProps } from "react";

export type MemberNameFieldProps = Omit<ComponentProps<"input">, "size" | "onChange"> & {
  label: string;
  size?: "sm" | "md";
  onValueChange: (value: string) => void;
};

export function MemberNameField({
  label,
  size = "md",
  onValueChange,
  id,
  ...rest
}: MemberNameFieldProps) {
  return (
    <label htmlFor={id}>
      <span>{label}</span>
      <input
        id={id}
        data-size={size}
        onChange={(e) => onValueChange(e.target.value)}
        {...rest}
      />
    </label>
  );
}
```

### 3.3 Edge Case: `satisfies` for Configs & Arrays-to-Unions

```ts
const ROLES = ["viewer", "editor", "admin"] as const;
export type Role = (typeof ROLES)[number]; // "viewer" | "editor" | "admin"

export const ROLE_ROUTES = {
  viewer: "/dashboard",
  editor: "/studio",
  admin: "/admin",
} satisfies Record<Role, `/${string}`>;

// ROLE_ROUTES.admin has exact literal type "/admin", not widened to string!
```

### 3.4 Failure Mode & Fix: `Omit` on Union Types

```ts
// ❌ BAD: `Omit` distributes over unions and flattens discriminated branches
type BadModal = Omit<
  { mode: "create"; draft: string } | { mode: "edit"; id: string; draft: string },
  "draft"
>; // Result loses discriminated structure in some compositions

// ✅ GOOD: Distributive Omit preserves union branches
type DistributiveOmit<T, K extends PropertyKey> = T extends unknown ? Omit<T, K> : never;
type GoodModal = DistributiveOmit<
  { mode: "create"; draft: string } | { mode: "edit"; id: string; draft: string },
  "draft"
>;
```

### 3.5 Modern React 19: Extracting Props with `ComponentProps<typeof Comp>`

```tsx
import type { ComponentProps } from "react";
import { MemberNameField } from "./MemberNameField";

// Automatically inherits React 19 `ref` and all custom props without re-exporting
type RequiredNameFieldProps = Omit<ComponentProps<typeof MemberNameField>, "required">;

export function RequiredNameField(props: RequiredNameFieldProps) {
  return <MemberNameField required {...props} />;
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Copy-pasting `CreateUser` and `User` types | Types drift apart when fields are added or renamed | Derive with `Omit<User, "id">` or `Pick<User, ...>` |
| `ComponentProps<"input"> & { size: "sm" }` | Native `size?: number` collides with `"sm"` -> `never` | Use `Omit<ComponentProps<"input">, "size"> & { size?: "sm" }` |
| Forgetting `as const` on lookup objects | Values widen to `string`, preventing literal union derivation | Add `as const` or `satisfies Record<...>` |
| Overusing `Partial<T>` for component props | Makes required props optional and hides missing-data bugs | Use `Pick<T, K>` or explicit optional keys |
| Maintaining separate TS type & Zod schema | Runtime validation and compile-time types diverge | Define Zod schema in `domain/` and derive `z.infer<typeof schema>` |
| Deeply nested custom mapped types | Slows IDE type-checking and produces unreadable errors | Keep custom helpers (`WithOptional<T, K>`) small and named |

---

## 5. React Internals: Beneath the Abstraction

- **How `ComponentProps<T>` Works in `@types/react` 19**: `ComponentProps<T extends ElementType>` checks if `T` is a JSX intrinsic tag (`keyof JSX.IntrinsicElements`) or a component function `(props: infer P) => any`. In React 19, `JSX.IntrinsicElements["input"]` includes `ref?: Ref<HTMLInputElement>`, so `ComponentProps<"input">` automatically carries `ref`.
- **Zod v4 + TypeScript 7.0**: `z.infer<typeof schema>` extracts the TypeScript output type from Zod v4's compiled validator without duplicating interfaces.

---

## 6. Performance, Bundling & React Compiler

- **Tree-Shaking**: `import type` and TS utility types emit zero bytes in Vite 8.4.
- **Runtime `as const` Objects**: `VARIANT_CLASSES` is a tiny static object; React Compiler 1.0 treats module-level `as const` records as constant values that never trigger re-renders.

---

## 7. Accessibility (a11y) & Usability

- Using `Record<Severity, { role: "status" | "alert"; label: string }>` guarantees every severity variant has a valid ARIA live-region role (`status` vs `alert`) at compile time (WCAG 2.2 Status Messages).
- Extending `ComponentProps<"button">` preserves native `aria-*` and `disabled` attributes.

---

## 8. Testing & Verification Patterns

```ts
import { describe, expect, it } from "vitest";
import { memberSchema } from "../domain/member";

describe("memberSchema", () => {
  it("validates member payload and rejects invalid email", () => {
    const valid = memberSchema.safeParse({
      id: "m1",
      name: "Grace",
      email: "grace@example.com",
      role: "admin",
    });
    expect(valid.success).toBe(true);

    const invalid = memberSchema.safeParse({
      id: "m2",
      name: "Grace",
      email: "not-an-email",
      role: "admin",
    });
    expect(invalid.success).toBe(false);
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `ComponentPropsWithoutRef` vs `ComponentPropsWithRef` split | `PropsWithChildren` included implicit `children` |
| **React 18** | `PropsWithChildren<P>` still adds `children?: ReactNode`; `ElementRef` used for refs | Explicit `children: ReactNode` preferred |
| **React 19** | `ComponentProps<"tag">` includes `ref`; `ElementRef` deprecated in favor of `ComponentRef` | Prefer `ComponentProps<"button">` and `ComponentRef<"button">` |

---

## 10. Security & Hardening

- **Zod `domain/` Schemas vs `Partial` Casts**: Never cast partial user input `as Member`; use `memberSchema.partial().parse(patch)` in `domain/`/`api/` to reject unexpected keys or malformed strings.
- **Route Map `satisfies`**: Typing route tables with ``satisfies Record<Role, `/${string}`>`` prevents accidental `javascript:` or external open-redirect strings in navigation configs.

---

## 11. Real-World Case Study

A SaaS user-management module had 5 hand-written interfaces (`User`, `UserSummary`, `CreateUserBody`, `EditUserBody`, `UserRowProps`) that repeatedly drifted out of sync during API updates. Refactoring:
1. Made `userSchema` in `domain/user.ts` the single source of truth (`type User = z.infer<typeof userSchema>`).
2. Derived `CreateUserDto = Omit<User, "id">` and `UpdateUserDto = Partial<CreateUserDto>` for `UserApiClient`.
3. Derived `UserRowProps = Pick<User, "id" | "name" | "role"> & { onEdit: (id: string) => void }` for `ui/UserRow.tsx`.

---

## 12. Interview Q&A

<details>
<summary>1. When should you use `Pick` vs `Omit`?</summary>

Use `Pick<T, K>` when you want a small, explicit subset of fields (e.g., `Pick<User, "id" | "name">` for an avatar) so newly added sensitive fields on `User` don't leak in. Use `Omit<T, K>` when removing a few known keys like `"id"` for creation payloads or overriding a native HTML prop.
</details>

<details>
<summary>2. What is the difference between `as const` and `satisfies`?</summary>

`as const` narrows an object or array to deep `readonly` literal types without checking it against a target type. `satisfies Type` validates that a value conforms to `Type` **while preserving** its narrowest inferred literal types.
</details>

<details>
<summary>3. Why did React 19 deprecate `ElementRef` in favor of `ComponentRef`?</summary>

`ElementRef<T>` was an older helper tied to `forwardRef` and class/host element extraction. `ComponentRef<T>` (e.g., `ComponentRef<"input">`) is the modern, consistent counterpart to `ComponentProps<T>` in `@types/react` 19.
</details>

<details>
<summary>4. How do you derive a union type from a runtime array of options?</summary>

Declare the array with `as const` and index it with `[number]`: `const TABS = ["all", "active"] as const; type Tab = (typeof TABS)[number];`.
</details>

<details>
<summary>5. How does `Awaited&lt;ReturnType&lt;typeof fn&gt;&gt;` help in the `api/` layer?</summary>

If an API function returns `Promise<User[]>`, `ReturnType<typeof fn>` is `Promise<User[]>`, and `Awaited<...>` unwraps the promise to `User[]`, keeping callers in sync with the function's return type.
</details>

<details>
<summary>6. Why is `Omit&lt;UnionType, K&gt;` a common pitfall?</summary>

Standard `Omit` is not distributive over unions, so it merges keys across union members and erases the discriminant structure. Use a distributive helper `T extends unknown ? Omit<T, K> : never` when omitting from a union.
</details>

<details>
<summary>7. Why should `z.infer` live in `domain/` instead of `ui/`?</summary>

Zod schemas encode business validation rules and DTO contracts. Keeping them in `domain/` ensures `ui/` stays framework- and validation-library-free while `model/` and `api/` share the validated types.
</details>

<details>
<summary>8. How do you make only specific keys of an interface optional?</summary>

Combine `Omit` and `Partial<Pick>`: `type WithOptional<T, K extends keyof T> = Omit<T, K> & Partial<Pick<T, K>>;`.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Derive Create & Patch DTOs</summary>

Given `type Product = { id: string; title: string; priceCents: number; inStock: boolean }`, derive `CreateProduct` (no `id`) and `PatchProduct` (partial without `id`).

```ts
type Product = { id: string; title: string; priceCents: number; inStock: boolean };
type CreateProduct = Omit<Product, "id">;
type PatchProduct = Partial<CreateProduct>;
```
</details>

<details>
<summary>Exercise 2 (Easy): Exhaustive `Record` Lookup</summary>

Create a `Record<Status, string>` mapping `"idle" | "saving" | "saved"` to button labels.

```ts
type Status = "idle" | "saving" | "saved";
const STATUS_LABELS: Record<Status, string> = {
  idle: "Save",
  saving: "Saving...",
  saved: "Saved",
};
```
</details>

<details>
<summary>Exercise 3 (Medium): Array `as const` + `satisfies`</summary>

Define `const SIZES = ["sm", "md", "lg"] as const`, derive `Size`, and build `SIZE_PX` using `satisfies Record<Size, number>`.

```ts
const SIZES = ["sm", "md", "lg"] as const;
type Size = (typeof SIZES)[number];
const SIZE_PX = { sm: 12, md: 16, lg: 20 } satisfies Record<Size, number>;
```
</details>

<details>
<summary>Exercise 4 (Medium): Override Native `color` Prop on `ComponentProps&lt;"button"&gt;`</summary>

Create `ToneButtonProps` overriding any conflicting `color` prop with `"neutral" | "accent"`.

```tsx
import type { ComponentProps } from "react";

type ToneButtonProps = Omit<ComponentProps<"button">, "color"> & {
  color?: "neutral" | "accent";
};
```
</details>

<details>
<summary>Exercise 5 (Hard): `WithOptional&lt;T, K&gt;` Helper</summary>

Implement `WithOptional<T, K extends keyof T>` and apply it to `Product` so `inStock` becomes optional.

```ts
type WithOptional<T, K extends keyof T> = Omit<T, K> & Partial<Pick<T, K>>;
type DraftProduct = WithOptional<{ id: string; title: string; inStock: boolean }, "inStock">;
```
</details>

<details>
<summary>Exercise 6 (Hard): Zod Schema -> `ApiClient` Return Type</summary>

Define a Zod `invoiceSchema`, derive `Invoice`, and extract `FetchedInvoice` via `Awaited<ReturnType<InvoiceApi["get"]>>`.

```ts
import { z } from "zod";

const invoiceSchema = z.object({ id: z.string(), totalCents: z.number().int() });
type Invoice = z.infer<typeof invoiceSchema>;

interface InvoiceApi {
  get(id: string): Promise<Invoice>;
}

type FetchedInvoice = Awaited<ReturnType<InvoiceApi["get"]>>;
```
</details>

---

**Navigation:** [← Previous: Generics](./03-generics.md) | [Module Index](./README.md) | [Next: Advanced Typing Patterns →](./05-advanced-typing-patterns.md)
