# Generics

- **Topic**: `04-typescript-with-react`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Generic type parameters `<T>` are completely erased at compile time; React Compiler 1.0 auto-memoizes generic components without `React.memo` type erasure.

---

## 1. Concept Overview

Generics allow a component, hook, or API port to work across **arbitrary data shapes** while preserving strict type checking between inputs and outputs. Instead of falling back to `any` or `unknown`, a type parameter `T` links two or more positions—for example, `items: T[]` and `renderItem: (item: T) => ReactNode`.

In a layered architecture, generics flow cleanly from `domain/` and `api/` through `model/` into reusable `shared/ui/` or `ui/` primitives:

```text
api/PagedResult<T> ──▶ model/usePagedListViewModel<T> ──▶ ui/DataTable<T>
(generic DTO port)     (binds T = Product | Invoice)       (infers T from rows)
```

---

## 2. Key Mechanics & Architecture

### Generic Components in `.tsx`

Prefer standard `function` declarations for generic components—they require no JSX disambiguation tricks:

```tsx
function Select<T extends { id: string }>(props: SelectProps<T>) {
  /* ... */
}
```

If using arrow functions in `.tsx`, add a trailing comma `<T,>` or constraint `<T extends unknown>` so the parser does not treat `<T>` as a JSX tag:

```tsx
const Select = <T,>(props: SelectProps<T>) => {
  /* ... */
};
```

### Constraints (`extends`) and `keyof`

Unconstrained `T` allows zero property access. Constrain `T` to the minimum required contract (e.g., `T extends { id: string }`) and use `keyof T` to reference valid property names safely.

### Technical Characteristics Table

| Characteristic | Behavior / Specification |
| :--- | :--- |
| **Execution Phase** | Compile-time type inference (`tsgo` / `tsc --noEmit`); erased in emitted JS |
| **Batching Semantics** | N/A (generic parameters do not alter React 19 runtime batching) |
| **StrictMode Behavior** | No effect; generic components follow standard render purity rules |
| **React Compiler Impact** | React Compiler 1.0 auto-memoizes generic components directly, avoiding `React.memo` generic-erasure workarounds |

---

## 3. Real-World Code Examples

### 3.1 Basic: Type-Safe Generic `<List<T>>`

```tsx
import type { ReactNode } from "react";

export type ListProps<T> = {
  items: T[];
  getKey: (item: T) => string | number;
  renderItem: (item: T) => ReactNode;
};

export function List<T>({ items, getKey, renderItem }: ListProps<T>) {
  return (
    <ul>
      {items.map((item) => (
        <li key={getKey(item)}>{renderItem(item)}</li>
      ))}
    </ul>
  );
}
```

### 3.2 Realistic (Layered): Generic `api/` Port + `model/` Hook + `ui/DataTable<T>`

```ts
// domain/order.ts
export interface OrderSummary {
  id: string;
  customer: string;
  totalLabel: string;
}
```

```ts
// api/pagedApi.ts
export interface PagedResponse<T> {
  items: T[];
  total: number;
}

export interface PagedApiClient<T> {
  list(page: number): Promise<PagedResponse<T>>;
}
```

```ts
// model/usePagedTableViewModel.ts
import { useEffect, useState } from "react";
import type { PagedApiClient } from "../api/pagedApi";

export type PagedTableViewModel<T> = {
  rows: T[];
  total: number;
  page: number;
  onNextPage: () => void;
};

export function usePagedTableViewModel<T>(
  api: PagedApiClient<T>
): PagedTableViewModel<T> {
  const [page, setPage] = useState(1);
  const [rows, setRows] = useState<T[]>([]);
  const [total, setTotal] = useState(0);

  useEffect(() => {
    let active = true;
    api.list(page).then((res) => {
      if (!active) return;
      setRows(res.items);
      setTotal(res.total);
    });
    return () => {
      active = false;
    };
  }, [api, page]);

  return { rows, total, page, onNextPage: () => setPage((p) => p + 1) };
}
```

```tsx
// ui/DataTable.tsx (Pure presentational generic table)
export type ColumnDef<T> = {
  key: keyof T;
  header: string;
};

export type DataTableProps<T extends { id: string }> = {
  rows: T[];
  columns: ColumnDef<T>[];
};

export function DataTable<T extends { id: string }>({
  rows,
  columns,
}: DataTableProps<T>) {
  return (
    <table>
      <thead>
        <tr>
          {columns.map((col) => (
            <th key={String(col.key)}>{col.header}</th>
          ))}
        </tr>
      </thead>
      <tbody>
        {rows.map((row) => (
          <tr key={row.id}>
            {columns.map((col) => (
              <td key={String(col.key)}>{String(row[col.key])}</td>
            ))}
          </tr>
        ))}
      </tbody>
    </table>
  );
}
```

### 3.3 Edge Case: Generic Context Factory (`createStrictContext<T>`)

Module-level contexts cannot take a type parameter directly; wrap `createContext` in a generic factory:

```tsx
import { createContext, useContext } from "react";

export function createStrictContext<T>(displayName: string) {
  const Ctx = createContext<T | null>(null);
  Ctx.displayName = displayName;

  function useStrictContext(): T {
    const value = useContext(Ctx);
    if (value === null) {
      throw new Error(`${displayName} must be used inside its Provider`);
    }
    return value;
  }

  return [Ctx, useStrictContext] as const;
}
```

### 3.4 Failure Mode & Fix: `React.memo` Erasing Generics

```tsx
import { memo } from "react";
import { List } from "./List";

// ❌ BAD: `memo(List)` collapses `T` to `unknown`
// const BrokenMemoList = memo(List);

// ✅ GOOD: React Compiler 1.0 auto-memoizes `List` directly without `memo()`.
// If you must wrap manually (Compiler disabled), preserve the generic signature:
export const MemoList = memo(List) as typeof List;
```

### 3.5 Modern React 19: Generic Component with Native `ref` Prop

In React 19, generic components accept `ref` directly without `forwardRef` breaking type inference:

```tsx
import type { Ref } from "react";

type GenericSelectProps<T extends { id: string }> = {
  options: T[];
  valueId: string;
  getLabel: (item: T) => string;
  onSelect: (item: T) => void;
  ref?: Ref<HTMLSelectElement>;
};

export function GenericSelect<T extends { id: string }>({
  options,
  valueId,
  getLabel,
  onSelect,
  ref,
}: GenericSelectProps<T>) {
  return (
    <select
      ref={ref}
      value={valueId}
      onChange={(e) => {
        const match = options.find((o) => o.id === e.target.value);
        if (match) onSelect(match);
      }}
    >
      {options.map((opt) => (
        <option key={opt.id} value={opt.id}>
          {getLabel(opt)}
        </option>
      ))}
    </select>
  );
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Using `any[]` in reusable lists | Breaks type link between `items` and `renderItem` | Parameterize `<T>` on `ListProps<T>` |
| Arrow `<T>(props)` in `.tsx` | Parser treats `<T>` as an unclosed JSX element | Use `function Comp<T>` or `<T,>` |
| Unconstrained `T` with `item.id` | `T` could be `number` or `{}` without `id` | Constrain with `T extends { id: string }` |
| `JSON.parse(str) as T` in generic hooks | Compiler trust only; invalid runtime JSON crashes UI | Validate external data with Zod schema in `domain/` |
| Adding `<T>` when only 1 position uses it | Unnecessary complexity; equivalent to `unknown` | Only add `<T>` when 2+ positions share the type |
| Wrapping generic components in `forwardRef` | Erases generic inference in React <= 18 | Pass `ref?: Ref<El>` as a regular React 19 prop |

---

## 5. React Internals: Beneath the Abstraction

- **Type Inference Direction**: TypeScript resolves `<List items={users} renderItem={(u) => u.name} />` from `items` (`User[]`) first, binds `T = User`, and then contextually types `u` in `renderItem` as `User`.
- **No Runtime Reflection**: `typeof T` does not exist at runtime. When `DataTable<T>` iterates `columns`, it relies on runtime `col.key` strings and `row.id` keys constrained at compile time by `keyof T`.

---

## 6. Performance, Bundling & React Compiler

- **React Compiler 1.0**: Eliminates the classic `React.memo(GenericComp)` headache because the compiler transforms the function body directly without wrapping it in a non-generic HOC.
- **Type-Checking Speed**: TypeScript 7.0 (`tsgo`) resolves generic instantiations dramatically faster, though deeply nested conditional generics can still slow IDE autocomplete—keep generic constraints flat.

---

## 7. Accessibility (a11y) & Usability

- **Semantic Table Headers**: Generic `<DataTable<T>>` should render `<table>`, `<thead>`, `<th scope="col">`, and `<tbody>` so screen readers navigate rows and columns reliably (WCAG 2.2 Info and Relationships).
- **Accessible Option Labels**: Require `getLabel: (item: T) => string` on generic `<Select<T>>` so `<option>` elements always receive readable text.

---

## 8. Testing & Verification Patterns

```tsx
import { render, screen } from "@testing-library/react";
import { describe, expect, it } from "vitest";
import { DataTable } from "./DataTable";

describe("DataTable<T>", () => {
  it("renders typed columns and rows", () => {
    const rows = [{ id: "1", name: "Ada", role: "Admin" }];
    render(
      <DataTable
        rows={rows}
        columns={[
          { key: "name", header: "Name" },
          { key: "role", header: "Role" },
        ]}
      />
    );
    expect(screen.getByRole("cell", { name: "Ada" })).toBeInTheDocument();
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `React.FC` could not be generic; `forwardRef` broke generics | Use plain `function Comp<T>` |
| **React 18** | Same `forwardRef` generic erasure limitation; `memo` erased `<T>` | Cast `memo(Comp) as typeof Comp` when profiling required `memo` |
| **React 19** | `ref` is a normal prop; React Compiler 1.0 removes most `memo()` usage | Generic components accept `ref?: Ref<El>` natively with full inference |

---

## 10. Security & Hardening

- **Never cast untrusted API responses as `T`**: In a generic `PagedApiClient<T>`, validate payloads inside the concrete `api/` adapter using a Zod `z.ZodType<T>` schema before returning `PagedResponse<T>`.
- **Safe Property Rendering**: In `DataTable<T>`, render `String(row[col.key])` as text children (escaped by React) rather than passing arbitrary values to `dangerouslySetInnerHTML`.

---

## 11. Real-World Case Study

An admin portal had four separate table components (`UsersTable`, `InvoicesTable`, `OrdersTable`, `LogsTable`), each duplicating pagination and sorting markup. Refactoring:
1. Built `shared/ui/DataTable.tsx` as `DataTable<T extends { id: string }>` with `ColumnDef<T>[]` and an optional `renderCell` callback.
2. Created `api/PagedApiClient<T>` and `model/usePagedTableViewModel<T>`.
3. Each feature (`users`, `invoices`) only provides a `domain/` entity, an `api/` client with Zod validation, and column definitions—eliminating ~800 lines of duplicated UI while keeping full `keyof` compile-time safety.

---

## 12. Interview Q&A

<details>
<summary>1. Why does TypeScript fail on `const Comp = &lt;T&gt;(props: Props&lt;T&gt;) =&gt; ...` in a `.tsx` file?</summary>

In `.tsx` files, `<T>` is parsed as an opening JSX tag. Use a `function Comp<T>(props: Props<T>)` declaration, or add a trailing comma `<T,>` / constraint `<T extends unknown>` on arrow functions.
</details>

<details>
<summary>2. When should you introduce a generic type parameter `&lt;T&gt;` in a React component?</summary>

Only when **two or more positions** must share the same type—for example, `items: T[]` and `renderItem: (item: T) => ReactNode`, or `options: T[]` and `onSelect: (option: T) => void`.
</details>

<details>
<summary>3. Why did `forwardRef` cause problems for generic components before React 19?</summary>

`React.forwardRef` returns a `ForwardRefExoticComponent` whose type signature is not generic over the wrapped function's type parameters, erasing `<T>` inference. React 19's native `ref` prop solves this completely.
</details>

<details>
<summary>4. How do you constrain a generic component so it can safely read `item.id`?</summary>

Add an `extends` constraint: `function List<T extends { id: string }>({ items }: ListProps<T>)`. Any object with `id: string` is accepted while preserving all other fields on `T`.
</details>

<details>
<summary>5. What is the `createStrictContext&lt;T&gt;` pattern and why is it useful?</summary>

Because `createContext` is called at module scope, it cannot be parameterized per render. A generic factory `createStrictContext<T>(name)` returns `[Context, useStrictContext]` with `null` checking built in, eliminating boilerplate across features.
</details>

<details>
<summary>6. How do you preserve generics if you wrap a component in `React.memo`?</summary>

Cast the result back to the original function signature: `const MemoList = memo(List) as typeof List`. With React Compiler 1.0 enabled, manual `memo()` is usually unnecessary.
</details>

<details>
<summary>7. Why is `JSON.parse(raw) as T` dangerous in a generic `useLocalStorage&lt;T&gt;` hook?</summary>

`as T` is a compile-time assertion only; stale or corrupted `localStorage` data can have a completely different shape at runtime. Accept a Zod `z.ZodType<T>` validator or parser function to verify the runtime shape.
</details>

<details>
<summary>8. How do default generic type parameters work in React components?</summary>

You can provide a default like `type ListProps<T, K extends string | number = string>` or `function Box<E extends ElementType = "div">`. Callers get the default unless they specify or infer another type.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Generic Key-Value Pair Renderer</summary>

Build a `KeyValueList<T>` component accepting `items: T[]`, `getKey: (item: T) => string`, and `format: (item: T) => string`.

```tsx
type KeyValueListProps<T> = {
  items: T[];
  getKey: (item: T) => string;
  format: (item: T) => string;
};

export function KeyValueList<T>({ items, getKey, format }: KeyValueListProps<T>) {
  return (
    <ul>
      {items.map((item) => (
        <li key={getKey(item)}>{format(item)}</li>
      ))}
    </ul>
  );
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Generic Arrow Component in TSX</summary>

Rewrite `KeyValueList` as an arrow function using `<T,>` syntax.

```tsx
export const KeyValueListArrow = <T,>({
  items,
  getKey,
  format,
}: {
  items: T[];
  getKey: (item: T) => string;
  format: (item: T) => string;
}) => (
  <ul>
    {items.map((item) => (
      <li key={getKey(item)}>{format(item)}</li>
    ))}
  </ul>
);
```
</details>

<details>
<summary>Exercise 3 (Medium): Generic Selection Hook</summary>

Create `useSelection<T extends { id: string }>(items: T[])` returning `{ selectedId, selectedItem, select }`.

```ts
import { useState } from "react";

export function useSelection<T extends { id: string }>(items: T[]) {
  const [selectedId, setSelectedId] = useState<string | null>(null);
  const selectedItem = items.find((item) => item.id === selectedId) ?? null;
  return { selectedId, selectedItem, select: setSelectedId };
}
```
</details>

<details>
<summary>Exercise 4 (Medium): `keyof T` Field Picker</summary>

Write a `FieldBadge<T>` component accepting `item: T` and `field: keyof T`.

```tsx
export function FieldBadge<T>({ item, field }: { item: T; field: keyof T }) {
  return <span>{String(item[field])}</span>;
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Schema-Validated Generic Storage Hook</summary>

Write `useValidatedStorage<T>(key: string, schema: { parse: (v: unknown) => T }, fallback: T)` that safely parses `localStorage` without `as T`.

```ts
import { useState } from "react";

export function useValidatedStorage<T>(
  key: string,
  schema: { parse: (v: unknown) => T },
  fallback: T
) {
  const [value, setValue] = useState<T>(() => {
    try {
      const raw = localStorage.getItem(key);
      return raw ? schema.parse(JSON.parse(raw)) : fallback;
    } catch {
      return fallback;
    }
  });
  return [value, setValue] as const;
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Generic Component with React 19 `ref` Prop</summary>

Create a generic `FocusableList<T extends { id: string }>` that accepts `ref?: Ref<HTMLUListElement>` directly in props and renders items with `renderItem`.

```tsx
import type { ReactNode, Ref } from "react";

type FocusableListProps<T extends { id: string }> = {
  items: T[];
  renderItem: (item: T) => ReactNode;
  ref?: Ref<HTMLUListElement>;
};

export function FocusableList<T extends { id: string }>({
  items,
  renderItem,
  ref,
}: FocusableListProps<T>) {
  return (
    <ul ref={ref} tabIndex={-1}>
      {items.map((item) => (
        <li key={item.id}>{renderItem(item)}</li>
      ))}
    </ul>
  );
}
```
</details>

---

**Navigation:** [← Previous: Typing Hooks](./02-typing-hooks.md) | [Module Index](./README.md) | [Next: Utility Types →](./04-utility-types.md)
