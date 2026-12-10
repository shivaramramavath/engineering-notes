# TypeScript with React — Senior Interview Questions & Deep Dives

- **Topic**: `23-interview`
- **React version**: React 19.3
- **Tested with**: React 19.3, TypeScript 7.0, Zod v4.6, `@radix-ui/react-slot`
- **Bundle / compiler notes**: TypeScript 7.0 (`tsgo`) enforces strict mode by default; React 19 `ref` prop eliminates `forwardRef` generic boilerplate.

> Advanced typing patterns: Radix `asChild` Slot polymorphism, discriminated unions for `ui/` props, generic `ui/` components, typing React 19 hooks (`useActionState`, `use`), and `domain/` Zod v4 schema inference.

---

## Question 1: How do you build a type-safe polymorphic component in React 19 without slow generic `as` prop gymnastics?

### The Problem with `as="a"` Generics
Generic `PolymorphicProps<E extends React.ElementType>` types bloat TypeScript's type-checker, break easily with `ref`, and produce unreadable compiler errors.

### The Modern Standard: Radix UI `asChild` Slot Pattern + React 19 `ref` Prop
```tsx
// ui/Button.tsx (pure presentational ui/ component)
import type { ComponentProps } from 'react';
import { Slot } from '@radix-ui/react-slot';

export interface ButtonProps extends ComponentProps<'button'> {
  asChild?: boolean;
  variant?: 'primary' | 'ghost';
}

export function Button({
  asChild = false,
  variant = 'primary',
  className,
  ref,
  ...props
}: ButtonProps) {
  const Comp = asChild ? Slot : 'button';
  return <Comp ref={ref} data-variant={variant} className={className} {...props} />;
}
```

### Usage
```tsx
// Renders <button> with HTMLButtonElement typings
<Button type="button" onClick={handleSave}>Save</Button>

// Merges props & ref onto <a> with HTMLAnchorElement typings
<Button asChild variant="ghost">
  <a href="/settings">Settings</a>
</Button>
```

---

## Question 2: Why should you prefer Discriminated Unions over optional props in `ui/` component interfaces?

### The Optional-Props Anti-Pattern
```tsx
// ❌ Allows impossible states at compile time
interface AlertProps {
  status: 'success' | 'error' | 'loading';
  errorMessage?: string;
  progressPercentage?: number;
}
```

### The Discriminated Union Solution
```tsx
// ui/AlertBanner.tsx (pure ui/ component)
export type AlertBannerProps =
  | { status: 'success'; message: string }
  | { status: 'error'; errorMessage: string; onRetry: () => void }
  | { status: 'loading'; progressPercentage: number };

export function AlertBanner(props: AlertBannerProps) {
  switch (props.status) {
    case 'success':
      return <div role="status">Success: {props.message}</div>;
    case 'error':
      return (
        <div role="alert">
          Error: {props.errorMessage}{' '}
          <button type="button" onClick={props.onRetry}>
            Retry
          </button>
        </div>
      );
    case 'loading':
      return <div aria-busy="true">Loading... {props.progressPercentage}%</div>;
  }
}
```

TypeScript narrows each branch exhaustively and rejects invalid prop combinations like `<AlertBanner status="loading" errorMessage="Timeout" />`.

---

## Question 3: How do you type generic `ui/` components (e.g., `<DataTable<T>>`) cleanly in TypeScript 7 + React 19?

### Generic Presentational Component
```tsx
// ui/DataTable.tsx (pure ui/ — zero domain/api imports)
import type { Key, ReactNode } from 'react';

export interface ColumnDef<T> {
  id: string;
  header: string;
  renderCell: (row: T) => ReactNode;
}

export interface DataTableProps<T> {
  rows: readonly T[];
  columns: readonly ColumnDef<T>[];
  getRowKey: (row: T) => Key;
  onRowClick?: (row: T) => void;
}

export function DataTable<T>({
  rows,
  columns,
  getRowKey,
  onRowClick,
}: DataTableProps<T>) {
  return (
    <table>
      <thead>
        <tr>
          {columns.map((col) => (
            <th key={col.id}>{col.header}</th>
          ))}
        </tr>
      </thead>
      <tbody>
        {rows.map((row) => (
          <tr key={getRowKey(row)} onClick={() => onRowClick?.(row)}>
            {columns.map((col) => (
              <td key={col.id}>{col.renderCell(row)}</td>
            ))}
          </tr>
        ))}
      </tbody>
    </table>
  );
}
```

> **Note**: In `.tsx` files, arrow functions require a trailing comma `<T,>(props: ...)` so the parser doesn't confuse `<T>` with JSX. Named `function DataTable<T>(...)` avoids that ambiguity.

---

## Question 4: What changed in `@types/react` for React 19 (`useRef`, `ReactNode`, `useActionState`)?

### Key React 19 Type Breaking Changes
1. **`useRef<T>(initialValue)` requires an argument**: `useRef<HTMLDivElement>(null)` is required (or `useRef<number | undefined>(undefined)`). Bare `useRef<number>()` is a compile error.
2. **`ReactElement` props default to `unknown`** instead of `any`: Safer introspection when cloning elements.
3. **`JSX.Element` moved to `React.JSX.Element`**: Global `JSX` namespace was removed in React 19 types.
4. **Typing `useActionState`**: Provide explicit `<State, Payload>` generics: `useActionState<FormState, FormData>(actionFn, initialState)`.

---

## Question 5: How do Zod v4 types in `domain/` flow into `model/` and `ui/` without coupling `ui/` to Zod?

### Single Source of Truth in `domain/`
```ts
// domain/invoice.ts (pure TS + Zod v4 — NO React)
import { z } from 'zod';

export const InvoiceSchema = z.object({
  id: z.string(),
  amountCents: z.number().int().nonnegative(),
  currency: z.enum(['USD', 'EUR']),
});

export type Invoice = z.infer<typeof InvoiceSchema>;
```

- `model/` validates DTOs with `InvoiceSchema.parse(raw)` and maps `Invoice` into plain display strings (`formattedAmount: "$42.00"`).
- `ui/` accepts `{ formattedAmount: string; currencyLabel: string }`—**never importing `zod` or `domain/` schemas**.

---

## Quick-Check Interview Traps

<details>
<summary>Trap 1: What is the difference between `React.ComponentProps<'button'>` and `React.ComponentPropsWithRef<'button'>` in React 19?</summary>

In React 19, `ref` is a regular prop, so `ComponentProps<'button'>` already includes `ref?: React.Ref<HTMLButtonElement>`. You no longer need `ComponentPropsWithoutRef` or `ComponentPropsWithRef` for function components.

</details>

<details>
<summary>Trap 2: Why should event handler props in `ui/` use `(value: string) => void` instead of exposing `React.Dispatch<React.SetStateAction<string>>`?</summary>

`Dispatch<SetStateAction<T>>` leaks the parent's `useState` implementation detail into `ui/`. Plain callbacks like `onChange: (value: string) => void` allow `model/` to swap `useState` for Zustand, RHF, or a URL param without changing `ui/`.

</details>

---

**Navigation:** [← Previous: Performance & Profiling](./04-performance.md) | [Module Index](./README.md) | [Next: React Router →](./06-react-router.md)
