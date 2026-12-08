# Typing Components and Props

- **Topic**: `04-typescript-with-react`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: TypeScript types are erased at build time (zero runtime bundle overhead); React Compiler 1.0 auto-memoizes pure props-driven components without `React.FC` wrappers.

---

## 1. Concept Overview

A component's props type is its **public API contract**. When props are strictly typed, TypeScript 7.0 (`tsgo`) verifies every call site at compile time, provides instant editor autocomplete, and prevents invalid states from ever reaching the DOM.

In a layered React architecture, props also act as the **architectural boundary** between logic and presentation:

```text
┌───────────────────┐     typed DTOs      ┌──────────────────────────┐
│ domain/ + api/    │ ──────────────────▶ │ model/ (use*ViewModel)   │
│ User, ApiClient   │                     │ Maps domain -> UI props  │
└───────────────────┘                     └────────────┬─────────────┘
                                                       │ plain props
                                                       ▼
                                          ┌──────────────────────────┐
                                          │ ui/ (Presentational)     │
                                          │ Props in, events out     │
                                          └──────────────────────────┘
```

- **`domain/`**: Pure TypeScript entity types and business rules (no React imports).
- **`api/`**: Typed `ApiClient` ports and fake/HTTP adapters.
- **`model/`**: View-model hooks (`use*ViewModel`) returning typed `{ state, actions }` or UI prop contracts.
- **`ui/`**: Pure presentational components accepting plain primitive/callback props and native HTML attributes—never importing `api/`, `state/`, `model/`, or `domain/`.

---

## 2. Key Mechanics & Architecture

### `type` vs `interface` for Props

Both `type` and `interface` work for component props. Many teams standardize on `type` because component props frequently use unions, intersections, and `Omit<ComponentProps<'button'>, ...>`, which `interface` cannot express directly.

### Why Plain Functions Beat `React.FC`

Write components as standard functions with a typed props parameter and an inferred return type:

```tsx
type BadgeProps = {
  label: string;
  tone?: "neutral" | "success" | "danger";
};

export function Badge({ label, tone = "neutral" }: BadgeProps) {
  return <span className={`badge-${tone}`}>{label}</span>;
}
```

- `React.FC` is unnecessary: in React 18+ it no longer adds implicit `children`, it blocks generic component syntax, and it adds noise without extra safety.
- Let TypeScript infer the return type (`JSX.Element | null`) rather than hardcoding `JSX.Element`.

### Typing `children` and Native Attributes

| Prop Type | Accepts | Typical Use |
| :--- | :--- | :--- |
| `ReactNode` | Elements, strings, numbers, arrays, `null`, `undefined`, booleans | Default choice for `children` |
| `ReactElement` | Single JSX element only | Strict slot props (e.g., `icon?: ReactElement`) |
| `ComponentProps<"button">` | All native `<button>` attributes **plus React 19 `ref`** | Reusable UI primitives |
| `ComponentPropsWithoutRef<"button">` | Native `<button>` attributes without `ref` | Wrappers that intentionally block `ref` |

### Technical Characteristics Table

| Characteristic | Behavior / Specification |
| :--- | :--- |
| **Execution Phase** | Compile-time only (`tsc --noEmit` / `tsgo`); completely stripped in Vite 8.4 production bundles |
| **Batching Semantics** | N/A (static types do not affect React 19 automatic batching) |
| **StrictMode Behavior** | Double-rendering in dev verifies that `ui/` components treat props as immutable (`readonly` semantics) |
| **React Compiler Impact** | React Compiler 1.0 analyzes prop reads and callback stability to auto-memoize JSX subtrees |

---

## 3. Real-World Code Examples

### 3.1 Basic: Optional Props, Defaults, and Literal Unions

```tsx
type StatusPillProps = {
  label: string;
  status?: "active" | "paused" | "archived";
  compact?: boolean;
};

export function StatusPill({
  label,
  status = "active",
  compact = false,
}: StatusPillProps) {
  return (
    <span data-status={status} data-compact={compact}>
      {label}
    </span>
  );
}
```

### 3.2 Realistic (Layered): `domain/` -> `api/` -> `model/` -> `ui/`

Notice how `ui/AccountBanner.tsx` defines its own self-contained prop contract and has **zero** imports from `domain/`, `api/`, or `model/`:

```ts
// domain/account.ts (Pure TypeScript — zero React)
export interface Account {
  id: string;
  displayName: string;
  plan: "free" | "pro";
}
```

```ts
// api/accountApi.ts (Typed port + in-memory fake)
import type { Account } from "../domain/account";

export interface AccountApiClient {
  getAccount(id: string): Promise<Account>;
}

export const fakeAccountApi: AccountApiClient = {
  async getAccount(id) {
    return { id, displayName: "Ada Lovelace", plan: "pro" };
  },
};
```

```ts
// model/useAccountBannerViewModel.ts
import { useEffect, useState } from "react";
import type { AccountApiClient } from "../api/accountApi";
import type { Account } from "../domain/account";

export type AccountBannerViewModel = {
  title: string;
  badgeText: string;
  isLoading: boolean;
  onUpgrade: () => void;
};

export function useAccountBannerViewModel(
  accountId: string,
  api: AccountApiClient,
  onUpgradeClick: (id: string) => void
): AccountBannerViewModel {
  const [account, setAccount] = useState<Account | null>(null);

  useEffect(() => {
    let active = true;
    api.getAccount(accountId).then((data) => {
      if (active) setAccount(data);
    });
    return () => {
      active = false;
    };
  }, [accountId, api]);

  return {
    title: account?.displayName ?? "Loading account...",
    badgeText: account?.plan === "pro" ? "PRO" : "FREE",
    isLoading: account === null,
    onUpgrade: () => onUpgradeClick(accountId),
  };
}
```

```tsx
// ui/AccountBanner.tsx (Presentational ONLY — props in, events out)
export type AccountBannerProps = {
  title: string;
  badgeText: string;
  isLoading: boolean;
  onUpgrade: () => void;
};

export function AccountBanner({
  title,
  badgeText,
  isLoading,
  onUpgrade,
}: AccountBannerProps) {
  return (
    <section aria-busy={isLoading}>
      <h2>{title}</h2>
      <span>{badgeText}</span>
      <button type="button" onClick={onUpgrade} disabled={isLoading}>
        Upgrade
      </button>
    </section>
  );
}
```

### 3.3 Edge Case: Overriding a Native Prop with `Omit`

Native `<input>` already has `size?: number`. Intersecting `{ size?: "sm" | "lg" }` without `Omit` collapses `size` to `never`:

```tsx
import type { ComponentProps } from "react";

type TextFieldProps = Omit<ComponentProps<"input">, "size"> & {
  label: string;
  size?: "sm" | "lg";
};

export function TextField({ label, size = "sm", id, ...rest }: TextFieldProps) {
  return (
    <label htmlFor={id}>
      <span>{label}</span>
      <input id={id} data-size={size} {...rest} />
    </label>
  );
}
```

### 3.4 Failure Mode & Fix: Fat Component vs Layered Props

```tsx
// ❌ BAD: ui/ProfileCard.tsx imports api/ and domain/ directly (violates ESLint boundary)
// import { fakeAccountApi } from "../api/accountApi";

// ✅ GOOD: Thin container in model/ connects VM to pure ui/ component
import type { AccountApiClient } from "../api/accountApi";
import { useAccountBannerViewModel } from "./useAccountBannerViewModel";
import { AccountBanner } from "../ui/AccountBanner";

export function AccountBannerContainer({
  accountId,
  api,
  onUpgrade,
}: {
  accountId: string;
  api: AccountApiClient;
  onUpgrade: (id: string) => void;
}) {
  const vm = useAccountBannerViewModel(accountId, api, onUpgrade);
  return <AccountBanner {...vm} />;
}
```

### 3.5 Modern React 19: `ref` as a Standard Prop

In React 19, `ComponentProps<"button">` includes `ref?: Ref<HTMLButtonElement>`—no `forwardRef` required:

```tsx
import type { ComponentProps } from "react";

type PrimaryButtonProps = ComponentProps<"button"> & {
  loading?: boolean;
};

export function PrimaryButton({
  loading = false,
  disabled,
  children,
  ref,
  ...rest
}: PrimaryButtonProps) {
  return (
    <button ref={ref} disabled={disabled || loading} {...rest}>
      {loading ? "Saving..." : children}
    </button>
  );
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Using `React.FC<Props>` | Legacy habit; breaks generic components and adds zero type safety | Use `function MyComponent(props: MyProps)` |
| Importing `api/` or `domain/` in `ui/` | Couples presentation to business rules and triggers ESLint boundary errors | Pass primitive/callback props from `model/` view-models |
| Typing `children` as `JSX.Element` | Rejects strings, numbers, arrays, and `null` | Use `ReactNode` from `"react"` |
| Intersecting native props without `Omit` | Conflicting types (e.g., `size: number & "sm"`) collapse to `never` | Use `Omit<ComponentProps<"input">, "size"> & { size?: "sm" \| "lg" }` |
| Using `string` instead of literal unions | Loses editor autocomplete and allows invalid variants | Use `"primary" \| "secondary"` |
| Spreading raw `unknown` objects onto DOM | Risks invalid HTML attributes and React warnings | Destructure explicit props and type `...rest` via `ComponentProps` |

---

## 5. React Internals: Beneath the Abstraction

- **JSX Transform (`react-jsx`)**: TypeScript compiles `<Badge label="Pro" />` into `_jsx(Badge, { label: "Pro" })`. The type checker validates the second argument against `Badge`'s parameter type (`BadgeProps`) using `React.JSX.IntrinsicElements` for host tags (`"button"`, `"div"`) and component function signatures for custom components.
- **Fiber `pendingProps` & `memoizedProps`**: At runtime, React stores the props object on the Fiber node (`fiber.pendingProps` during render, committed to `fiber.memoizedProps`). TypeScript's type annotations are completely absent at runtime.
- **TypeScript 7.0 (`tsgo`)**: The Go-based compiler parses and checks large prop intersections and `ComponentProps<T>` lookups significantly faster while preserving identical strictness (`strict: true`).

---

## 6. Performance, Bundling & React Compiler

- **Zero Runtime Overhead**: `type` aliases, `interface`s, and `import type` statements are stripped by Vite 8.4 (Rolldown) during bundling.
- **Prefer Unions over `enum`**: TypeScript `enum`s emit runtime JavaScript objects that resist tree-shaking; string-literal unions (`"sm" | "md"`) emit zero bytes.
- **React Compiler 1.0**: Pure `ui/` components that receive flat, immutable props and callbacks are ideal targets for React Compiler's automatic memoization—avoiding manual `React.memo` boilerplate.

---

## 7. Accessibility (a11y) & Usability

- Extending `ComponentProps<"button">` or `ComponentProps<"input">` automatically includes all `aria-*` attributes, `role`, `tabIndex`, and keyboard handlers (`onKeyDown`), ensuring accessible props are never stripped by overly narrow custom types.
- Require `aria-label` or visible text when building icon-only buttons using a discriminated union (`{ icon: ReactElement; "aria-label": string }`).
- Use `aria-busy={isLoading}` on async regions and preserve native `disabled` semantics on `<button>` rather than clickable `<div>` elements (WCAG 2.2).

---

## 8. Testing & Verification Patterns

Test `ui/` components with **props only** (zero providers, zero `ApiClient` mocks), and test `model/` view-models with `renderHook` + fake `ApiClient`:

```tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { describe, expect, it, vi } from "vitest";
import { AccountBanner } from "./AccountBanner";

describe("AccountBanner", () => {
  it("renders title, badge, and fires onUpgrade", async () => {
    const onUpgrade = vi.fn();
    render(
      <AccountBanner
        title="Ada Lovelace"
        badgeText="PRO"
        isLoading={false}
        onUpgrade={onUpgrade}
      />
    );

    expect(screen.getByRole("heading", { name: "Ada Lovelace" })).toBeInTheDocument();
    await userEvent.click(screen.getByRole("button", { name: "Upgrade" }));
    expect(onUpgrade).toHaveBeenCalledTimes(1);
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `React.FC` included implicit `children?: ReactNode`; global `JSX` namespace | Migrate away from `React.FC` to explicit `children: ReactNode` |
| **React 18** | Removed implicit `children` from `React.FC`; `forwardRef` still required for `ref` | Add `children?: ReactNode` explicitly where needed |
| **React 19** | `ref` is a regular prop; `forwardRef` deprecated; `JSX` moved to `React.JSX` | Include `ref` in `ComponentProps<"tag">` or `ref?: Ref<El>`; drop `forwardRef` |

---

## 10. Security & Hardening

- **Never spread untrusted API objects into DOM props**: Spreading raw server JSON (`<div {...apiData} />`) can inject unintended attributes or `dangerouslySetInnerHTML`. Always map `domain/` entities to explicit `ui/` props in `model/`.
- **Avoid `as` casts on external props**: Validate external data at the `api/` or `domain/` boundary with Zod before passing typed values down to `ui/`.
- **Constrain URLs**: If a component accepts `href`, validate protocols (`https://`, `/`) in `domain/` before passing to `<a href={safeHref}>` to prevent `javascript:` XSS.

---

## 11. Real-World Case Study

In a multi-tenant billing dashboard, a `PlanCard` component previously fetched data with `useQuery` and imported pricing rules directly inside `ui/`. Refactoring into layers separated:
1. **`domain/plan.ts`**: Pure `Plan` interface + `formatMonthlyPrice(cents: number): string`.
2. **`api/planApi.ts`**: `PlanApiClient` interface + `fakePlanApi` for deterministic tests.
3. **`model/usePlanCardViewModel.ts`**: Composes `PlanApiClient` and `formatMonthlyPrice` into `PlanCardViewModel` (`{ name, priceLabel, isCurrent, onSelect }`).
4. **`ui/PlanCard.tsx`**: Accepts `PlanCardProps` (primitives + callback) and spreads `ComponentProps<"article">` for layout/ARIA attributes.

Result: `PlanCard.tsx` passes `eslint` boundary rules, renders in Storybook/Vitest with zero providers, and `tsc --noEmit` catches any missing prop across all containers.

---

## 12. Interview Q&A

<details>
<summary>1. Why do modern React 19 codebases avoid React.FC?</summary>

`React.FC` adds no type safety beyond annotating the props parameter directly, cannot represent generic components (`function List<T>`), and historically caused bugs by implicitly adding `children` (removed in React 18). Plain function declarations with typed props are simpler and work seamlessly with generics and React 19 `ref` props.
</details>

<details>
<summary>2. What is the difference between ReactNode and ReactElement?</summary>

`ReactNode` represents anything React can render (JSX elements, strings, numbers, arrays, fragments, booleans, `null`, `undefined`). `ReactElement` represents only a JSX element object created by `createElement` / `_jsx`. Always use `ReactNode` for `children` unless you specifically need to restrict a slot to a single element.
</details>

<details>
<summary>3. What is the difference between ComponentProps&lt;'button'&gt; and ComponentPropsWithoutRef&lt;'button'&gt; in React 19?</summary>

In React 19, `ref` is a regular prop, so `ComponentProps<'button'>` includes all native `<button>` attributes **plus** `ref?: Ref<HTMLButtonElement>`. `ComponentPropsWithoutRef<'button'>` excludes `ref` and is used only when a wrapper intentionally does not accept or forward a `ref`.
</details>

<details>
<summary>4. Why does intersecting ComponentProps&lt;'input'&gt; &amp; { size?: 'sm' | 'lg' } fail?</summary>

Native `<input>` already defines `size?: number`. Intersecting `number & ("sm" | "lg")` produces `never` (an impossible type). You must omit the native property first: `Omit<ComponentProps<'input'>, 'size'> & { size?: 'sm' | 'lg' }`.
</details>

<details>
<summary>5. Why should ui/ components define their own prop types instead of importing domain/ entities directly?</summary>

Importing `domain/` or `api/` inside `ui/` couples presentation to business logic and violates layer boundaries (`no-restricted-imports`). Defining flat prop types on `ui/` components keeps them reusable, testable with plain props, and independent of domain refactors.
</details>

<details>
<summary>6. Should you annotate the return type of a React component?</summary>

Usually no. TypeScript infers the exact return type (`JSX.Element | null`) from the JSX returned. Hardcoding `JSX.Element` can cause unnecessary errors when a component conditionally returns `null` or a `ReactNode`.
</details>

<details>
<summary>7. Why are string-literal unions preferred over TypeScript enums for component props?</summary>

String-literal unions (`"sm" | "md" | "lg"`) erase completely at compile time, tree-shake cleanly, and allow callers to pass plain strings without importing an enum object. `enum`s emit runtime JavaScript objects and use nominal typing.
</details>

<details>
<summary>8. How do you extract props from an existing component whose props type wasn't exported?</summary>

Use `ComponentProps<typeof ExistingComponent>` from `"react"`. It extracts the exact props type (including `ref` in React 19) directly from the component's signature.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Typed Alert Banner with Literal Union</summary>

Create a `ui/AlertBanner.tsx` component accepting `message: string`, `severity?: "info" | "warning" | "error"` (default `"info"`), and optional `onDismiss?: () => void`.

```tsx
type AlertBannerProps = {
  message: string;
  severity?: "info" | "warning" | "error";
  onDismiss?: () => void;
};

export function AlertBanner({
  message,
  severity = "info",
  onDismiss,
}: AlertBannerProps) {
  return (
    <div role="status" data-severity={severity}>
      <span>{message}</span>
      {onDismiss && (
        <button type="button" onClick={onDismiss} aria-label="Dismiss alert">
          ×
        </button>
      )}
    </div>
  );
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Extending Native Button Props with Ref</summary>

Build an `IconButton` wrapping `<button>` using `ComponentProps<"button">` that requires `aria-label: string` and `icon: ReactElement`.

```tsx
import type { ComponentProps, ReactElement } from "react";

type IconButtonProps = ComponentProps<"button"> & {
  icon: ReactElement;
  "aria-label": string;
};

export function IconButton({ icon, type = "button", ref, ...rest }: IconButtonProps) {
  return (
    <button ref={ref} type={type} {...rest}>
      {icon}
    </button>
  );
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Overriding Native Input Size</summary>

Create a `CompactInput` component extending `ComponentProps<"input">` while overriding `size` to `"compact" | "comfortable"`.

```tsx
import type { ComponentProps } from "react";

type CompactInputProps = Omit<ComponentProps<"input">, "size"> & {
  size?: "compact" | "comfortable";
};

export function CompactInput({ size = "comfortable", ref, ...rest }: CompactInputProps) {
  return <input ref={ref} data-density={size} {...rest} />;
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Layered View-Model Return Contract</summary>

Define a `domain/task.ts` entity, a `TaskApiClient` port, and a `useTaskSummaryViewModel` return type that maps `Task[]` into `{ totalCount: number; completedCount: number }` for a pure `ui/TaskSummary` component.

```ts
// domain/task.ts
export interface Task {
  id: string;
  title: string;
  done: boolean;
}

// model/useTaskSummaryViewModel.ts
import type { Task } from "../domain/task";

export type TaskSummaryViewModel = {
  totalCount: number;
  completedCount: number;
};

export function toTaskSummaryViewModel(tasks: Task[]): TaskSummaryViewModel {
  return {
    totalCount: tasks.length,
    completedCount: tasks.filter((t) => t.done).length,
  };
}
```
</details>

<details>
<summary>Exercise 5 (Hard): ComponentProps Extraction Wrapper</summary>

Wrap `AlertBanner` in a `TimedAlert` component using `ComponentProps<typeof AlertBanner>` plus `autoHideMs?: number`, without importing `AlertBannerProps` directly.

```tsx
import { useEffect, type ComponentProps } from "react";
import { AlertBanner } from "./AlertBanner";

type TimedAlertProps = ComponentProps<typeof AlertBanner> & {
  autoHideMs?: number;
};

export function TimedAlert({ autoHideMs = 3000, onDismiss, ...rest }: TimedAlertProps) {
  useEffect(() => {
    if (!onDismiss) return;
    const id = window.setTimeout(onDismiss, autoHideMs);
    return () => window.clearTimeout(id);
  }, [autoHideMs, onDismiss]);

  return <AlertBanner onDismiss={onDismiss} {...rest} />;
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Props-Only Vitest Test for UI Contract</summary>

Write a Vitest + Testing Library test verifying that `AlertBanner` hides the dismiss button when `onDismiss` is omitted and calls `onDismiss` when clicked.

```tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { describe, expect, it, vi } from "vitest";
import { AlertBanner } from "./AlertBanner";

describe("AlertBanner", () => {
  it("omits dismiss button when onDismiss is undefined", () => {
    render(<AlertBanner message="Saved" />);
    expect(screen.queryByRole("button", { name: "Dismiss alert" })).toBeNull();
  });

  it("calls onDismiss when clicked", async () => {
    const onDismiss = vi.fn();
    render(<AlertBanner message="Failed" severity="error" onDismiss={onDismiss} />);
    await userEvent.click(screen.getByRole("button", { name: "Dismiss alert" }));
    expect(onDismiss).toHaveBeenCalledOnce();
  });
});
```
</details>

---

**Navigation:** — | [Module Index](./README.md) | [Next: Typing Events →](./01-typing-events.md)
