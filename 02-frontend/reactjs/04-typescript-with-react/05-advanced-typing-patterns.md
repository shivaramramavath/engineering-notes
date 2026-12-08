# Advanced Typing Patterns

- **Topic**: `04-typescript-with-react`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Discriminated unions, `never` constraints, and template literal types are erased at compile time; Zod v4 boundary validation runs in `domain/`/`api/`.

---

## 1. Concept Overview

Advanced TypeScript patterns aim for one goal: **making invalid states unrepresentable**. Instead of relying on boolean flag soup (`isLoading`, `isError`, `data` all optional) or trusting `as User` casts at API boundaries, you encode legal state transitions and prop combinations directly in the type system.

```text
api/ (Zod parse at boundary) ──▶ model/ (Discriminated ViewModel union) ──▶ ui/ (Exhaustive switch + assertNever)
```

---

## 2. Key Mechanics & Architecture

### Discriminated Unions & `never` Exclusions

A **discriminant** is a shared literal property (`status`, `variant`, `kind`) that TypeScript uses to narrow a union inside `switch` or `if` blocks. When no natural discriminant exists (e.g., controlled vs uncontrolled inputs), `never` forbids mutually exclusive props from appearing together.

### Exhaustiveness Checking (`assertNever`)

```ts
export function assertNever(value: never): never {
  throw new Error(`Unhandled discriminated union member: ${JSON.stringify(value)}`);
}
```

Adding a new union variant without updating every `switch` immediately fails `tsc --noEmit`.

### Technical Characteristics Table

| Characteristic | Behavior / Specification |
| :--- | :--- |
| **Execution Phase** | Compile-time narrowing (`tsgo`); `assertNever` acts as a runtime safety net if untyped JS calls in |
| **Batching Semantics** | N/A |
| **StrictMode Behavior** | Pure `switch` rendering over discriminated props is idempotent across StrictMode double-renders |
| **React Compiler Impact** | React Compiler 1.0 narrows and memoizes branches cleanly when `props.status` is checked before destructuring |

---

## 3. Real-World Code Examples

### 3.1 Basic: Discriminated Union Props & `never` Variant Exclusion

```tsx
type ActionButtonProps =
  | { variant: "link"; href: string; label: string; onClick?: never }
  | { variant: "button"; onClick: () => void; label: string; href?: never };

export function ActionButton(props: ActionButtonProps) {
  if (props.variant === "link") {
    return <a href={props.href}>{props.label}</a>;
  }
  return (
    <button type="button" onClick={props.onClick}>
      {props.label}
    </button>
  );
}
```

### 3.2 Realistic (Layered): Zod Boundary + Discriminated View-Model + Exhaustive `ui/`

```ts
// domain/invoice.ts (Pure TS + Zod v4)
import { z } from "zod";

export const invoiceSchema = z.object({
  id: z.string(),
  amountCents: z.number().int().nonnegative(),
  status: z.enum(["pending", "paid", "overdue"]),
});

export type Invoice = z.infer<typeof invoiceSchema>;

export function assertNever(x: never): never {
  throw new Error(`Unexpected state: ${JSON.stringify(x)}`);
}
```

```ts
// api/invoiceApi.ts (Validates untrusted JSON at runtime — never `as Invoice`)
import { invoiceSchema, type Invoice } from "../domain/invoice";

export interface InvoiceApiClient {
  getInvoice(id: string): Promise<Invoice>;
}

export function createHttpInvoiceApi(baseUrl: string): InvoiceApiClient {
  return {
    async getInvoice(id) {
      const res = await fetch(`${baseUrl}/invoices/${id}`);
      if (!res.ok) throw new Error(`HTTP ${res.status}`);
      return invoiceSchema.parse(await res.json());
    },
  };
}
```

```ts
// model/useInvoiceViewModel.ts
import { useEffect, useState } from "react";
import type { InvoiceApiClient } from "../api/invoiceApi";
import type { Invoice } from "../domain/invoice";

export type InvoiceViewModel =
  | { status: "loading" }
  | { status: "error"; message: string }
  | { status: "ready"; invoiceId: string; amountLabel: string };

export function useInvoiceViewModel(
  id: string,
  api: InvoiceApiClient
): InvoiceViewModel {
  const [vm, setVm] = useState<InvoiceViewModel>({ status: "loading" });

  useEffect(() => {
    let active = true;
    api
      .getInvoice(id)
      .then((inv: Invoice) => {
        if (!active) return;
        setVm({
          status: "ready",
          invoiceId: inv.id,
          amountLabel: `$${(inv.amountCents / 100).toFixed(2)}`,
        });
      })
      .catch((err: unknown) => {
        if (!active) return;
        setVm({
          status: "error",
          message: err instanceof Error ? err.message : "Failed to load invoice",
        });
      });
    return () => {
      active = false;
    };
  }, [id, api]);

  return vm;
}
```

```tsx
// ui/InvoiceStatusView.tsx (Pure presentational exhaustive switch)
export type InvoiceStatusViewProps =
  | { status: "loading" }
  | { status: "error"; message: string }
  | { status: "ready"; invoiceId: string; amountLabel: string };

export function InvoiceStatusView(props: InvoiceStatusViewProps) {
  switch (props.status) {
    case "loading":
      return <p aria-busy="true">Loading invoice...</p>;
    case "error":
      return <p role="alert">{props.message}</p>;
    case "ready":
      return (
        <article>
          <h2>Invoice {props.invoiceId}</h2>
          <p>{props.amountLabel}</p>
        </article>
      );
  }
}
```

### 3.3 Edge Case: Compound Components with Typed Context

```tsx
import { createContext, useContext, useState, type ReactNode } from "react";

type TabsContextValue = { activeId: string; setActiveId: (id: string) => void };
const TabsContext = createContext<TabsContextValue | null>(null);

function useTabsContext(): TabsContextValue {
  const ctx = useContext(TabsContext);
  if (!ctx) throw new Error("Tabs subcomponents must be used inside <Tabs>");
  return ctx;
}

export function Tabs({ defaultId, children }: { defaultId: string; children: ReactNode }) {
  const [activeId, setActiveId] = useState(defaultId);
  return <TabsContext value={{ activeId, setActiveId }}>{children}</TabsContext>;
}

Tabs.Tab = function Tab({ id, children }: { id: string; children: ReactNode }) {
  const { activeId, setActiveId } = useTabsContext();
  return (
    <button type="button" aria-selected={activeId === id} onClick={() => setActiveId(id)}>
      {children}
    </button>
  );
};
```

### 3.4 Failure Mode & Fix: Destructuring Before Narrowing

```tsx
// ❌ BAD: Destructuring `props` before checking `props.status` can break narrowing in TS
// function Broken({ status, message }: InvoiceStatusViewProps) { ... }

// ✅ GOOD: Check `props.status` first, then read branch-specific fields
export function SafeView(props: InvoiceStatusViewProps) {
  if (props.status === "error") {
    return <p role="alert">{props.message}</p>;
  }
  return null;
}
```

### 3.5 Modern React 19: Template Literal Tokens & Typed Render Props

```tsx
import type { ReactNode } from "react";

type SpaceScale = "sm" | "md" | "lg";
type PaddingClass = `p-${SpaceScale}`; // "p-sm" | "p-md" | "p-lg"

type DisclosureProps = {
  padding?: PaddingClass;
  children: (state: { open: boolean; toggle: () => void }) => ReactNode;
};
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Optional flag soup (`isLoading?`, `error?`, `data?`) | Allows contradictory states (`isLoading: true` + `error`) | Model as a discriminated union (`status: "loading" \| "error" \| "ready"`) |
| Casting `await res.json() as User` | Types vanish at runtime; malformed payloads crash UI | Validate with Zod in `api/`/`domain/` and derive `z.infer` |
| Catching `catch (err: any)` | Disables type checking on error objects | Use `catch (err: unknown)` and narrow with `err instanceof Error` |
| Destructuring union props in parameter list | Loses correlation between discriminant and payload fields | Accept `props: UnionProps` and narrow via `props.status` |
| Omitting `assertNever` in `switch` | New union members silently fall through | Add `default: return assertNever(x)` |
| Massive combinatorial template literals | Exponentially expands union size and slows `tsc` | Keep template literal combinations small and bounded |

---

## 5. React Internals: Beneath the Abstraction

- **Structural vs Discriminated Narrowing**: TypeScript's control-flow analyzer tracks `props.status` across `switch` and `if` statements. When `props` is kept intact (`props: Props`), TypeScript narrows the entire object type per branch.
- **Runtime Boundary Safety**: React's reconciliation trusts that props passed to `ui/` match their runtime types; Zod v4 `schema.parse()` in `api/` guarantees that promise holds at runtime.

---

## 6. Performance, Bundling & React Compiler

- **Compiler Check**: Keep template literal unions under ~100 members so TypeScript 7.0 (`tsgo`) stays instantaneous.
- **Zod v4**: `zod/v4` `z.compile()` and faster parsing reduce runtime validation overhead in `api/` adapters, while tree-shaking cleanly in Vite 8.4.

---

## 7. Accessibility (a11y) & Usability

- Discriminated unions enforce accessible pairings—for example, `ActionButton` guarantees `variant="link"` renders `<a href>` (preserving native link navigation and right-click "Open in new tab") while `variant="button"` renders `<button type="button">` (WCAG 2.2 Name, Role, Value).
- Exhaustive `status` views ensure `"loading"` renders `aria-busy="true"` and `"error"` renders `role="alert"`.

---

## 8. Testing & Verification Patterns

```tsx
import { render, screen } from "@testing-library/react";
import { describe, expect, it } from "vitest";
import { InvoiceStatusView } from "./InvoiceStatusView";

describe("InvoiceStatusView", () => {
  it("renders alert on error and amount when ready", () => {
    const { rerender } = render(<InvoiceStatusView status="error" message="Network timeout" />);
    expect(screen.getByRole("alert")).toHaveTextContent("Network timeout");

    rerender(<InvoiceStatusView status="ready" invoiceId="INV-9" amountLabel="$42.00" />);
    expect(screen.getByText("$42.00")).toBeInTheDocument();
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Compound components used `<Ctx.Provider value={...}>` | Standardize on `null` context default + throwing hook |
| **React 18** | `useSyncExternalStore` added for external state narrowing | Discriminated unions remain the standard for async UI state |
| **React 19** | `<Ctx value={...}>` shorthand; `useActionState` returns typed state unions | Model action responses as discriminated unions (`{ ok: true } \| { ok: false; error: string }`) |

---

## 10. Security & Hardening

- **Never trust `as` casts on external JSON, URL params, or `localStorage`**: Always parse with Zod in `domain/`/`api/` before entering `model/`.
- **Safe `unknown` Error Handling**: Never render raw `err` objects; narrow `err instanceof Error` and map internal errors to safe user-facing messages in `model/`.

---

## 11. Real-World Case Study

A checkout payment widget suffered from race conditions where both `errorBanner` and `confirmationReceipt` appeared simultaneously due to independent boolean flags (`isPaid`, `hasError`). Refactoring:
1. Replaced flags with `PaymentViewModel = { status: "idle" } | { status: "processing" } | { status: "failed"; reason: string } | { status: "succeeded"; receiptId: string }`.
2. Validated gateway responses with Zod in `api/paymentApi.ts`.
3. Rendered `ui/PaymentWidget.tsx` via an exhaustive `switch (props.status)` with `assertNever`.

---

## 12. Interview Q&A

<details>
<summary>1. Why are discriminated unions better than optional boolean flags for component state?</summary>

Optional flags (`isLoading?`, `error?`, `data?`) allow impossible combinations like `isLoading: true` with `error` set. A discriminated union (`status: "loading" | "error" | "success"`) makes invalid combinations unrepresentable at compile time.
</details>

<details>
<summary>2. How do you forbid two props from being passed together without a discriminant?</summary>

Use a union with `never` on the conflicting keys: `{ value: string; onChange: (v: string) => void; defaultValue?: never } | { defaultValue?: string; value?: never; onChange?: never }`.
</details>

<details>
<summary>3. Why can destructuring a discriminated union prop in the function parameter break narrowing?</summary>

Once destructured into standalone variables (`const { status, data } = props`), TypeScript may not correlate `status === "success"` with `data` being defined in older/complex patterns. Keep `props` intact and check `props.status` first.
</details>

<details>
<summary>4. How does `assertNever` provide compile-time exhaustiveness checking?</summary>

`assertNever` accepts `never`. In a `switch` over a union, if every member is handled, the `default` branch narrows the value to `never`. If a new union member is added later, `default` receives that member instead of `never`, triggering a compile error.
</details>

<details>
<summary>5. Why is `as User` on `res.json()` dangerous, and what is the fix?</summary>

TypeScript types are erased at runtime, so `as User` performs zero runtime checks. Parse the JSON with a Zod schema (`userSchema.parse(data)`) in `api/`/`domain/` and derive `type User = z.infer<typeof userSchema>`.
</details>

<details>
<summary>6. Why should caught errors be typed as `unknown` instead of `any`?</summary>

Any value can be thrown in JavaScript (not just `Error` instances). Typing `catch (err: unknown)` forces you to narrow with `err instanceof Error` before reading `err.message`.
</details>

<details>
<summary>7. How do you type compound components like `Tabs` and `Tabs.Tab`?</summary>

Create a strict context (`createContext<TabsContext | null>(null)`), attach subcomponents as properties on the parent function (`Tabs.Tab = Tab`), and throw in a custom hook if a subcomponent is rendered outside `<Tabs>`.
</details>

<details>
<summary>8. When should you stop adding type-level complexity?</summary>

When compiler errors become unreadable, teammates need long explanations, or you find yourself adding `as` casts to satisfy your own types. Split into two focused components instead.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Discriminated Alert Card</summary>

Create `AlertCard` where `actionLabel` and `onAction` are required only when `variant="actionable"`.

```tsx
type AlertCardProps =
  | { variant: "info"; message: string }
  | { variant: "actionable"; message: string; actionLabel: string; onAction: () => void };

export function AlertCard(props: AlertCardProps) {
  return (
    <div>
      <p>{props.message}</p>
      {props.variant === "actionable" && (
        <button type="button" onClick={props.onAction}>{props.actionLabel}</button>
      )}
    </div>
  );
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Safe `unknown` Error Formatter</summary>

Write `toErrorMessage(err: unknown): string` without using `any`.

```ts
export function toErrorMessage(err: unknown): string {
  if (err instanceof Error) return err.message;
  if (typeof err === "string") return err;
  return "Unknown error";
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Exhaustive `switch` with `assertNever`</summary>

Implement `getBadgeText(state: { kind: "draft" } | { kind: "published"; date: string }): string` using `assertNever`.

```ts
function assertNever(x: never): never {
  throw new Error(`Unhandled: ${JSON.stringify(x)}`);
}

export function getBadgeText(
  state: { kind: "draft" } | { kind: "published"; date: string }
): string {
  switch (state.kind) {
    case "draft":
      return "Draft";
    case "published":
      return `Published ${state.date}`;
    default:
      return assertNever(state);
  }
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Controlled vs Uncontrolled `never` Union</summary>

Type `ToggleInputProps` so callers pass either `{ checked: boolean; onChange: (v: boolean) => void }` or `{ defaultChecked?: boolean }`, never both.

```tsx
type ToggleInputProps =
  | { checked: boolean; onChange: (v: boolean) => void; defaultChecked?: never }
  | { defaultChecked?: boolean; checked?: never; onChange?: never };
```
</details>

<details>
<summary>Exercise 5 (Hard): Template Literal Event Prop Map</summary>

Use template literals to generate `"onOpen" | "onClose"` from `"open" | "close"`.

```ts
type ModalEvent = "open" | "close";
type ModalHandlerProp = `on${Capitalize<ModalEvent>}`;
type ModalCallbacks = Partial<Record<ModalHandlerProp, () => void>>;
```
</details>

<details>
<summary>Exercise 6 (Hard): Zod Boundary Parser in `api/`</summary>

Write a `fetchConfig` function that parses `unknown` JSON with Zod and rejects malformed payloads.

```ts
import { z } from "zod";

const configSchema = z.object({ featureEnabled: z.boolean(), maxRetries: z.number().int() });
export type AppConfig = z.infer<typeof configSchema>;

export function parseAppConfig(raw: unknown): AppConfig {
  return configSchema.parse(raw);
}
```
</details>

---

**Navigation:** [← Previous: Utility Types](./04-utility-types.md) | [Module Index](./README.md) | [Next: Typing Refs and Props in React 19 →](./06-typing-refs-and-props-in-19.md)
