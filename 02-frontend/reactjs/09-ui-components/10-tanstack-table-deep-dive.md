# TanStack Table v8: Deep Dive into Headless Data Grids

- **Topic**: `09-ui-components`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: `@tanstack/react-table` v8 (~15 KB gzipped) is 100% headless and modular; pair with `@tanstack/react-virtual` (`v3.14.x`) for 10,000+ row grids. React Compiler 1.0 memoizes cell/row outputs when `columns` and `data` references stay stable.

---

## 1. Concept Overview

Enterprise data grids demand multi-column sorting, faceted filtering, column pinning, row selection, server-side pagination, and DOM virtualization. Rigid grid suites ship 100 KB+ bundles and fight your design system. **TanStack Table v8** solves this as a **headless state-and-pipeline engine**: you import only the row models you need, while your `ui/` layer renders semantic `<table>` or virtualized `<div>` markup.

In our layered architecture:
- **`domain/`**: Pure row types, formatters, and CSV/export sanitization rules.
- **`api/`**: `ApiClient` interface + `queryOptions` for server-driven sorting/pagination.
- **`state/`**: URL (`nuqs`) or Zustand filter/column-visibility preferences.
- **`model/`**: `createColumnHelper<T>()`, `useReactTable(...)`, and `use*GridViewModel` hook.
- **`ui/`**: Purely presentational grid component (`DataGridView`) receiving `{ table, isPlaceholderData }` (or row/header view props) and rendering `flexRender(...)`—zero `useQuery` or `fetch` inside `ui/`.

```text
  api/ + state/ ──▶ model/ (useTransactionsGridViewModel: useQuery + useReactTable)
                          │
                          ├── Core -> Filtered -> Sorted -> Paginated Row Models
                          ▼
                    ui/ (TransactionsGridView) ──▶ flexRender() + Virtualizer
```

---

## 2. Key Mechanics & Architecture

### Pipeline Architecture

1. **`createColumnHelper<TData>()`**: Strongly typed column factory (`accessor`, `display`, `group`).
2. **Modular Row Models**:
   - `getCoreRowModel()` (mandatory base)
   - `getFilteredRowModel()` + `getFacetedUniqueValues()` (global + column facet filters)
   - `getSortedRowModel()` (single & multi-column sorting)
   - `getPaginationRowModel()` (client slicing; omit when `manualPagination: true`)
3. **Column Pinning (`columnPinning`)**: Freeze key columns (`left: ["select", "id"]`) using `column.getIsPinned()` and `column.getStart("left")`.

### Technical Characteristics Table

| Characteristic | Behavior in TanStack Table v8 + React 19 |
| :--- | :--- |
| **Execution Phase** | Row models compute lazily during render; `table.getRowModel()` caches per pipeline stage. |
| **Batching Semantics** | `onSortingChange`, `onColumnFiltersChange`, and `onPaginationChange` batch cleanly in React 19. |
| **StrictMode Behavior** | Idempotent under double-renders when `columns` and `data` are referentially stable. |
| **React Compiler Impact** | Compiler 1.0 memoizes `flexRender` cells and header groups automatically. |

---

## 3. Real-World Code Examples

### Basic: Strongly Typed `createColumnHelper` & Column Pinning (`model/`)

```tsx
// src/features/transactions/model/transactionColumns.tsx
import { createColumnHelper } from "@tanstack/react-table";
import { Badge } from "../../../shared/ui/Badge";

export interface Transaction {
  id: string;
  customer: string;
  status: "COMPLETED" | "PENDING" | "FAILED";
  amountCents: number;
}

const helper = createColumnHelper<Transaction>();
export const EMPTY_TRANSACTIONS: Transaction[] = [];

export const transactionColumns = [
  helper.accessor("id", {
    header: "Txn ID",
    size: 110,
  }),
  helper.accessor("customer", {
    header: "Customer",
    cell: (info) => <span className="font-medium">{info.getValue()}</span>,
  }),
  helper.accessor("status", {
    header: "Status",
    filterFn: "equals",
    cell: (info) => {
      const status = info.getValue();
      const variant = status === "FAILED" ? "destructive" : status === "COMPLETED" ? "default" : "outline";
      return <Badge variant={variant}>{status}</Badge>;
    },
  }),
  helper.accessor("amountCents", {
    header: "Amount",
    cell: (info) => `$${(info.getValue() / 100).toFixed(2)}`,
  }),
];
```

### Realistic: Virtualized 10,000-Row Grid (`model/` + `ui/`)

Combine TanStack Table v8 in `model/` with `@tanstack/react-virtual` in `ui/` so only ~20 visible rows exist in the DOM at any instant:

```tsx
// src/features/telemetry/ui/VirtualizedGridView.tsx (Presentational UI only)
import { useRef } from "react";
import { flexRender, type Table } from "@tanstack/react-table";
import { useVirtualizer } from "@tanstack/react-virtual";

export function VirtualizedGridView<TData>({ table }: { table: Table<TData> }) {
  const scrollRef = useRef<HTMLDivElement>(null);
  const { rows } = table.getRowModel();

  const virtualizer = useVirtualizer({
    count: rows.length,
    getScrollElement: () => scrollRef.current,
    estimateSize: () => 40,
    overscan: 8,
  });

  return (
    <div ref={scrollRef} className="h-96 overflow-y-auto rounded-lg border">
      <div className="sticky top-0 z-10 flex border-b bg-muted px-3 py-2 text-xs font-semibold">
        {table.getHeaderGroups()[0]?.headers.map((header) => (
          <div key={header.id} className="flex-1">
            {flexRender(header.column.columnDef.header, header.getContext())}
          </div>
        ))}
      </div>
      <div style={{ height: `${virtualizer.getTotalSize()}px`, position: "relative" }}>
        {virtualizer.getVirtualItems().map((vRow) => {
          const row = rows[vRow.index];
          return (
            <div
              key={row.id}
              style={{
                position: "absolute",
                top: 0,
                left: 0,
                width: "100%",
                height: `${vRow.size}px`,
                transform: `translateY(${vRow.start}px)`,
              }}
              className="flex items-center border-b px-3 text-xs"
            >
              {row.getVisibleCells().map((cell) => (
                <div key={cell.id} className="flex-1 truncate">
                  {flexRender(cell.column.columnDef.cell, cell.getContext())}
                </div>
              ))}
            </div>
          );
        })}
      </div>
    </div>
  );
}
```

### Edge Case: Sticky Pinned Columns (`columnPinning`)

```ts
// Inside model/ useReactTable options:
state: { columnPinning: { left: ["select", "id"] } }
```

```tsx
// Inside ui/ cell or header style helper:
const isPinned = header.column.getIsPinned();
const pinStyle = isPinned
  ? {
      position: "sticky" as const,
      left: isPinned === "left" ? `${header.column.getStart("left")}px` : undefined,
      zIndex: 10,
    }
  : undefined;
```

### Failure Mode & Fix: Inline `columns` Inside Component Render

```tsx
// Failure: Creating columns inside render allocates a new array every render,
// forcing TanStack Table to reset internal column/sort state.
function BadGrid({ data }: { data: Transaction[] }) {
  const cols = [{ accessorKey: "id", header: "ID" }];
  const table = useReactTable({ data, columns: cols, getCoreRowModel: getCoreRowModel() });
  return <div />;
}

// Fix: Hoist static columns to module scope (transactionColumns).
```

```text
Failure: Parent re-renders -> new cols reference -> table column cache invalidated every render
Fixed:   Module-scope transactionColumns -> stable reference -> row models stay memoized
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Defining `columns` inline inside the component body | New array reference every render resets column/sort state | Define `columns` at module scope or memoize with `useMemo` |
| Mixing `manualPagination: true` with `getPaginationRowModel()` | Client model slices already-paginated server rows | Omit `getPaginationRowModel()` when server owns pagination |
| Calling `fetch()` inside `onPaginationChange` in `ui/` | Couples presentation to network calls and races on fast clicks | Use TanStack Query `queryKey` + `keepPreviousData` in `model/` |
| Using array index as React `key` instead of `row.id` | Focus and row selection break when sorting or filtering | Set `getRowId: (r) => r.id` and render `key={row.id}` |
| Hiding sensitive fields only via `columnVisibility: { ssn: false }` | Data is still present in browser memory and network JSON | Exclude sensitive fields in the API DTO/query |
| Rendering 20,000 rows without virtualization or pagination | Browser DOM layout stalls at 1,000ms+ | Paginate server-side or pair with `@tanstack/react-virtual` |

---

## 5. React Internals: Beneath the Abstraction

Each row model in TanStack Table (`getFilteredRowModel`, `getSortedRowModel`, `getPaginationRowModel`) is a memoized selector chain over `table.options.data` and `table.getState()`. If only `sorting` changes, `getFilteredRowModel()` returns its cached output untouched, and only `getSortedRowModel()` recomputes. With `@tanstack/react-virtual`, React only reconciles ~20 visible row Fiber subtrees instead of 50,000.

---

## 6. Performance, Bundling & React Compiler

- **Tree-shaking**: Only imported row-model factories are bundled; unused features (grouping, expanding, pivoting) add 0 bytes.
- **Virtualized throughput**: Scrolling 50,000 rows stays at 60fps because DOM node count remains constant (~20–30 rows).
- **React Compiler 1.0**: Automatically memoizes cell renderers and toolbar props.

---

## 7. Accessibility (a11y) & Usability

- Use semantic `<table>` elements for standard paginated tables; when virtualizing with `<div>` containers, apply `role="grid"`, `role="row"`, `role="columnheader"`, and `role="gridcell"` with `aria-rowcount` / `aria-rowindex`.
- Set `aria-sort` on sorted headers and provide keyboard-accessible `<button>` sort triggers.

---

## 8. Testing & Verification Patterns

Test sorting/filtering pipelines in `model/` and empty/error/row rendering in `ui/`:

```tsx
// src/features/transactions/model/transactionSort.test.ts
import { getCoreRowModel, getSortedRowModel, useReactTable } from "@tanstack/react-table";
import { renderHook, act } from "@testing-library/react";
import { describe, expect, it } from "vitest";
import { transactionColumns, type Transaction } from "./transactionColumns";

const ROWS: Transaction[] = [
  { id: "1", customer: "Beta", status: "COMPLETED", amountCents: 5000 },
  { id: "2", customer: "Alpha", status: "PENDING", amountCents: 12000 },
];

describe("transaction table sorting", () => {
  it("sorts rows by amountCents descending", () => {
    const { result } = renderHook(() =>
      useReactTable({
        data: ROWS,
        columns: transactionColumns,
        initialState: { sorting: [{ id: "amountCents", desc: true }] },
        getCoreRowModel: getCoreRowModel(),
        getSortedRowModel: getSortedRowModel(),
      }),
    );

    const orderedIds = result.current.getRowModel().rows.map((r) => r.original.id);
    expect(orderedIds).toEqual(["2", "1"]);
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `react-table` v7 plugin hooks (`useTable`, `useSortBy`) | Deprecated; weak TypeScript inference |
| **React 18** | TanStack Table v8 (`useReactTable` + `createColumnHelper`) | Modular row models + `getRowId` |
| **React 19** | TanStack Table v8 + `@tanstack/react-virtual` v3.14 + React Compiler 1.0 | Keep `columns` stable; `ui/` remains props-only |

---

## 10. Security & Hardening

- **CSV formula injection**: Escape leading `=`, `+`, `-`, `@` characters in `domain/` before exporting filtered rows to CSV.
- **Server-side authorization**: Never rely on `columnVisibility` to hide restricted columns—omit them on the backend.

---

## 11. Real-World Case Study

An observability console displayed 12,000 live metric series in a client-sorted grid. Replacing the monolithic table component with a layered `useMetricsGridViewModel` (`model/`) + `VirtualizedGridView` (`ui/` using `@tanstack/react-virtual`) cut DOM node count from 96,000 to 240 and reduced sorting + scroll frame times below 8ms.

---

## 12. Interview Q&A

<details>
<summary>1. What does "headless" mean in TanStack Table v8?</summary>
TanStack Table owns state, sorting, filtering, pagination, and column sizing logic without rendering any HTML or CSS. Your `ui/` layer renders semantic `<table>` or virtualized `<div>` markup via `flexRender`.
</details>

<details>
<summary>2. How does TanStack Table's row-model pipeline optimize updates?</summary>
Each stage (`core -> filtered -> sorted -> paginated`) is memoized independently. Changing pagination only re-slices the already-sorted array without re-running filtering or sorting.
</details>

<details>
<summary>3. Why use `createColumnHelper<T>()` instead of untyped column objects?</summary>
`createColumnHelper<T>()` infers the exact `TValue` type inside `cell: (info) => info.getValue()`, catching property renames and formatting bugs at compile time.
</details>

<details>
<summary>4. How do you implement sticky pinned columns?</summary>
Set `columnPinning: { left: [...] }` in table state and apply `position: sticky` with `left: ${column.getStart("left")}px` on pinned header and body cells.
</details>

<details>
<summary>5. What is `getFacetedUniqueValues()` used for?</summary>
It computes distinct values and counts per column from the core/filtered rows so you can populate faceted filter dropdowns (e.g., `COMPLETED (18)`, `PENDING (4)`) automatically.
</details>

<details>
<summary>6. How do you combine TanStack Table v8 with `@tanstack/react-virtual`?</summary>
Pass `table.getRowModel().rows.length` to `useVirtualizer({ count, estimateSize, getScrollElement })` and render only `virtualizer.getVirtualItems()` positioned with `translateY(virtualRow.start)`.
</details>

<details>
<summary>7. Why must `rowCount` (or `pageCount`) be passed in `manualPagination` mode?</summary>
When the server only returns 1 page (e.g., 20 rows), TanStack Table needs `rowCount` from the API response to compute total pages and `getCanNextPage()`.
</details>

<details>
<summary>8. Where should `useReactTable` live in a feature-sliced architecture?</summary>
In `model/` (e.g., `useTransactionsGridViewModel`), keeping `ui/` purely presentational and `domain/` free of React/TanStack imports.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Define Typed Columns with `createColumnHelper`</summary>
Create a 3-column definition for `Order { id: string; customer: string; totalCents: number }`.

```ts
import { createColumnHelper } from "@tanstack/react-table";

interface Order { id: string; customer: string; totalCents: number }
const helper = createColumnHelper<Order>();

export const orderColumns = [
  helper.accessor("id", { header: "Order" }),
  helper.accessor("customer", { header: "Customer" }),
  helper.accessor("totalCents", {
    header: "Total",
    cell: (info) => `$${(info.getValue() / 100).toFixed(2)}`,
  }),
];
```
</details>

<details>
<summary>Exercise 2 (Easy): Enable Multi-Column Sorting</summary>
Allow Shift+Click multi-column sorting with `enableMultiSort: true`.

```ts
const table = useReactTable({
  data,
  columns,
  enableMultiSort: true,
  state: { sorting },
  onSortingChange: setSorting,
  getCoreRowModel: getCoreRowModel(),
  getSortedRowModel: getSortedRowModel(),
});
```
</details>

<details>
<summary>Exercise 3 (Medium): Add Faceted Unique Values for a Status Filter</summary>
Enable `getFacetedUniqueValues()` to list unique statuses and counts.

```ts
import { getCoreRowModel, getFacetedRowModel, getFacetedUniqueValues, getFilteredRowModel, useReactTable } from "@tanstack/react-table";

const table = useReactTable({
  data,
  columns,
  getCoreRowModel: getCoreRowModel(),
  getFilteredRowModel: getFilteredRowModel(),
  getFacetedRowModel: getFacetedRowModel(),
  getFacetedUniqueValues: getFacetedUniqueValues(),
});

const statusCounts = Array.from(table.getColumn("status")?.getFacetedUniqueValues().entries() ?? []);
```
</details>

<details>
<summary>Exercise 4 (Medium): Compute Sticky Left Offset for Pinned Columns</summary>
Write a helper returning inline `CSSProperties` for pinned columns.

```ts
import type { CSSProperties } from "react";
import type { Column } from "@tanstack/react-table";

export function getPinnedStyle<TData>(column: Column<TData, unknown>): CSSProperties {
  const pinned = column.getIsPinned();
  if (!pinned) return {};
  return {
    position: "sticky",
    left: pinned === "left" ? `${column.getStart("left")}px` : undefined,
    right: pinned === "right" ? `${column.getAfter("right")}px` : undefined,
    zIndex: 10,
  };
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Sanitize CSV Cells Against Formula Injection in `domain/`</summary>
Prefix dangerous leading characters (`=`, `+`, `-`, `@`) before exporting table data.

```ts
export function escapeCsvCell(raw: string | number): string {
  const str = String(raw);
  const safe = /^[=+\-@]/.test(str) ? `'${str}` : str;
  return `"${safe.replace(/"/g, '""')}"`;
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Test Client-Side Filtering + Pagination Pipeline in Vitest</summary>
Verify filtering narrows `getFilteredRowModel().rows` and resets pagination.

```ts
import { getCoreRowModel, getFilteredRowModel, getPaginationRowModel, useReactTable } from "@tanstack/react-table";
import { renderHook } from "@testing-library/react";
import { describe, expect, it } from "vitest";
import { transactionColumns, type Transaction } from "./transactionColumns";

describe("transaction filtering", () => {
  it("filters by globalFilter string", () => {
    const rows: Transaction[] = [
      { id: "1", customer: "Acme Corp", status: "COMPLETED", amountCents: 100 },
      { id: "2", customer: "Stark Labs", status: "FAILED", amountCents: 200 },
    ];
    const { result } = renderHook(() =>
      useReactTable({
        data: rows,
        columns: transactionColumns,
        state: { globalFilter: "Stark" },
        getCoreRowModel: getCoreRowModel(),
        getFilteredRowModel: getFilteredRowModel(),
        getPaginationRowModel: getPaginationRowModel(),
      }),
    );

    expect(result.current.getFilteredRowModel().rows).toHaveLength(1);
    expect(result.current.getFilteredRowModel().rows[0].original.id).toBe("2");
  });
});
```
</details>

---

**Navigation:** [← Previous: Design System](./09-design-system.md) | [Module Index](./README.md) | [Next: Drag and Drop (dnd-kit) →](./11-drag-and-drop-dnd-kit.md)
