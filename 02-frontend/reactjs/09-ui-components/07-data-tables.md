# Data Tables

- **Topic**: `09-ui-components`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: `@tanstack/react-table` v8 is headless (~15 KB gzipped) with zero markup; keep `columns` and fallback `EMPTY` arrays referentially stable. React Compiler 1.0 memoizes cell/row props when table state is managed cleanly in `model/`.

---

## 1. Concept Overview

Enterprise data tables quickly outgrow simple `.map()` loops once you add multi-column sorting, filtering, pagination, row selection, column visibility, and server-side queries. **TanStack Table v8** provides a headless state and row-model pipeline (`useReactTable`), while shadcn/ui's `<Table>` primitives render semantic HTML (`<table>`, `<thead>`, `<th>`, `<td>`).

In our layered architecture, **table state (`sorting`, `pagination`, `columnFilters`, `rowSelection`), `useQuery`, and `useReactTable` live in `model/` (and `state/` if URL/Zustand-backed)**, while `ui/` renders a purely presentational table view receiving prepared row/header structures and event callbacks.

```text
  api/ (usersQueryOptions) + state/ (URL pagination/sort)
          │
          ▼
  model/ (useUsersTableViewModel: useQuery + useReactTable)
          │  passes { table, isLoading, isPlaceholderData, emptyMessage }
          ▼
  ui/ (UsersTableView) ──▶ shared/ui/Table + flexRender(...)
```

---

## 2. Key Mechanics & Architecture

### Client-Side vs. Server-Side Pipeline

1. **Client-side (up to ~2,000 rows)**: Provide `getCoreRowModel()`, `getSortedRowModel()`, `getFilteredRowModel()`, and `getPaginationRowModel()`. TanStack Table sorts, filters, and slices rows in memory.
2. **Server-side (large datasets)**: Set `manualPagination: true`, `manualSorting: true`, `manualFiltering: true`, pass `rowCount: data?.total`, and include `{ pagination, sorting, filters }` in the TanStack Query `queryKey` with `placeholderData: keepPreviousData`.

### Technical Characteristics Table

| Characteristic | Behavior in TanStack Table v8 + React 19 |
| :--- | :--- |
| **Execution Phase** | `useReactTable` computes memoized row models during render; `table.getRowModel()` returns active rows. |
| **Batching Semantics** | `onSortingChange` / `onPaginationChange` batch cleanly in React 19; `autoResetPageIndex` resets page on filter changes. |
| **StrictMode Behavior** | Safe under double-renders as long as `data` and `columns` are referentially stable. |
| **React Compiler Impact** | Compiler 1.0 stabilizes column/data memos; still define static `columns` at module scope. |

---

## 3. Real-World Code Examples

### Basic: Referentially Stable Columns & `getRowId` (`model/`)

Never allocate `data ?? []` or inline `columns` inside render—unstable references can trigger infinite re-render loops or reset selection.

```ts
// src/features/users/model/userColumns.tsx
import type { ColumnDef } from "@tanstack/react-table";
import { Badge } from "../../../shared/ui/Badge";

export interface UserRow {
  id: string;
  name: string;
  email: string;
  role: "admin" | "member";
}

export const EMPTY_USERS: UserRow[] = [];

export const userColumns: ColumnDef<UserRow>[] = [
  { accessorKey: "name", header: "Name" },
  { accessorKey: "email", header: "Email" },
  {
    accessorKey: "role",
    header: "Role",
    cell: ({ row }) => <Badge variant="secondary">{row.getValue<string>("role")}</Badge>,
  },
];
```

### Realistic: Server-Side View-Model (`model/`) + Presentational Table (`ui/`)

```ts
// src/features/users/model/useUsersTableViewModel.ts
import { useState } from "react";
import { keepPreviousData, useQuery } from "@tanstack/react-query";
import {
  getCoreRowModel,
  useReactTable,
  type PaginationState,
  type SortingState,
} from "@tanstack/react-table";
import type { UsersApiClient } from "../api/usersApi";
import { EMPTY_USERS, userColumns } from "./userColumns";

export function useUsersTableViewModel(api: UsersApiClient) {
  const [pagination, setPagination] = useState<PaginationState>({ pageIndex: 0, pageSize: 20 });
  const [sorting, setSorting] = useState<SortingState>([]);

  const { data, isLoading, isPlaceholderData, isError, refetch } = useQuery({
    queryKey: ["users", pagination, sorting],
    queryFn: () => api.listUsers({ ...pagination, sorting }),
    placeholderData: keepPreviousData,
  });

  const table = useReactTable({
    data: data?.rows ?? EMPTY_USERS,
    columns: userColumns,
    rowCount: data?.total ?? 0,
    state: { pagination, sorting },
    onPaginationChange: setPagination,
    onSortingChange: setSorting,
    manualPagination: true,
    manualSorting: true,
    getRowId: (row) => row.id,
    getCoreRowModel: getCoreRowModel(),
  });

  return {
    table,
    isLoading,
    isPlaceholderData,
    isError,
    onRetry: () => void refetch(),
  };
}
```

```tsx
// src/features/users/ui/UsersTableView.tsx (Presentational UI only)
import { flexRender, type Table as TanStackTable } from "@tanstack/react-table";
import { Button } from "../../../shared/ui/Button";
import {
  Table,
  TableBody,
  TableCell,
  TableHead,
  TableHeader,
  TableRow,
} from "../../../shared/ui/Table";
import type { UserRow } from "../model/userColumns";

export interface UsersTableViewProps {
  table: TanStackTable<UserRow>;
  isLoading: boolean;
  isPlaceholderData: boolean;
  isError: boolean;
  onRetry: () => void;
}

export function UsersTableView({
  table,
  isLoading,
  isPlaceholderData,
  isError,
  onRetry,
}: UsersTableViewProps) {
  if (isError) {
    return (
      <div className="rounded border p-4 text-sm">
        <p className="text-destructive">Failed to load users.</p>
        <Button variant="outline" size="sm" onClick={onRetry} className="mt-2">
          Retry
        </Button>
      </div>
    );
  }

  const rows = table.getRowModel().rows;
  const colSpan = table.getAllColumns().length;

  return (
    <div className="space-y-4">
      <div className={isPlaceholderData ? "opacity-60 transition-opacity" : undefined}>
        <Table>
          <TableHeader>
            {table.getHeaderGroups().map((hg) => (
              <TableRow key={hg.id}>
                {hg.headers.map((header) => (
                  <TableHead
                    key={header.id}
                    aria-sort={
                      header.column.getIsSorted() === "asc"
                        ? "ascending"
                        : header.column.getIsSorted() === "desc"
                          ? "descending"
                          : "none"
                    }
                  >
                    {header.isPlaceholder
                      ? null
                      : flexRender(header.column.columnDef.header, header.getContext())}
                  </TableHead>
                ))}
              </TableRow>
            ))}
          </TableHeader>
          <TableBody>
            {isLoading ? (
              <TableRow>
                <TableCell colSpan={colSpan} className="h-24 text-center">Loading...</TableCell>
              </TableRow>
            ) : rows.length > 0 ? (
              rows.map((row) => (
                <TableRow key={row.id}>
                  {row.getVisibleCells().map((cell) => (
                    <TableCell key={cell.id}>
                      {flexRender(cell.column.columnDef.cell, cell.getContext())}
                    </TableCell>
                  ))}
                </TableRow>
              ))
            ) : (
              <TableRow>
                <TableCell colSpan={colSpan} className="h-24 text-center">No results.</TableCell>
              </TableRow>
            )}
          </TableBody>
        </Table>
      </div>

      <div className="flex items-center justify-between text-sm">
        <span>
          Page {table.getState().pagination.pageIndex + 1} of {Math.max(1, table.getPageCount())}
        </span>
        <div className="flex gap-2">
          <Button
            variant="outline"
            size="sm"
            onClick={() => table.previousPage()}
            disabled={!table.getCanPreviousPage()}
          >
            Previous
          </Button>
          <Button
            variant="outline"
            size="sm"
            onClick={() => table.nextPage()}
            disabled={!table.getCanNextPage()}
          >
            Next
          </Button>
        </div>
      </div>
    </div>
  );
}
```

### Edge Case: Row Selection with Indeterminate Header Checkbox

With `getRowId: (row) => row.id`, `rowSelection` keys are record IDs rather than array indexes, so selection survives sorting and refetching:

```tsx
checked={table.getIsAllPageRowsSelected() || (table.getIsSomePageRowsSelected() && "indeterminate")}
```

### Failure Mode & Fix: Unstable Inline `data ?? []`

```tsx
// Failure: data ?? [] allocates a fresh [] reference on every render while loading,
// causing useReactTable's internal memoization to recompute endlessly.
const table = useReactTable({ data: data?.rows ?? [], columns, getCoreRowModel: getCoreRowModel() });

// Fix: Share a module-level constant EMPTY_USERS = [].
const table = useReactTable({ data: data?.rows ?? EMPTY_USERS, columns, getCoreRowModel: getCoreRowModel() });
```

```text
Failure: Render 1 ([] #1) -> Render 2 ([] #2) !== #1 -> row model recomputes every render
Fixed:   Render 1 (EMPTY_USERS) -> Render 2 (EMPTY_USERS) === -> row model stays memoized
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Inline `data ?? []` or inline `columns` array inside component | New array reference every render breaks TanStack Table memoization | Define `columns` and `EMPTY_DATA` at module scope (or memoize) |
| Calling `useQuery` directly inside `UsersTableView.tsx` | Violates `ui/` layer boundary | Fetch and configure `useReactTable` in `model/` |
| Omitting `getRowId` when using row selection | Keys default to row index (`"0"`, `"1"`), selecting wrong records after sort | Set `getRowId: (row) => row.id` |
| Combining `manualPagination: true` with `getPaginationRowModel()` | Client model slices already-paginated server pages, showing empty pages 2+ | Omit `getPaginationRowModel()` when `manualPagination: true` |
| Omitting `sorting`/`pagination` from TanStack Query `queryKey` | Changing page or sort never triggers a refetch | Include `{ pagination, sorting, filters }` in `queryKey` |
| Rendering 5,000+ DOM `<tr>` rows without pagination or virtualization | Severe layout/paint jank | Paginate server-side or virtualize with `@tanstack/react-virtual` ([virtualization](../14-performance/04-virtualization.md)) |

---

## 5. React Internals: Beneath the Abstraction

TanStack Table creates a single mutable table instance whose `getRowModel()` pipeline caches derived row arrays per feature stage (`core -> filtered -> sorted -> paged`). When `state` (`sorting`, `pagination`) updates, `useReactTable` runs only the affected downstream row-model stages. Calling `flexRender` invokes either a static string or a cell/header function with the column/row context.

---

## 6. Performance, Bundling & React Compiler

- **`keepPreviousData`**: In TanStack Query v5 (`placeholderData: keepPreviousData`), previous rows stay visible while the next page loads, preventing jarring table collapse.
- **Modular row models**: Import only the row models you actually use (`getSortedRowModel`, `getPaginationRowModel`) so Vite 8 tree-shakes unused features.
- **React Compiler 1.0**: Automatically memoizes row/cell subtrees when row data objects are immutable.

---

## 7. Accessibility (a11y) & Usability

- **Semantic HTML**: Use real `<table>`, `<thead>`, `<tbody>`, `<th>`, and `<td>` elements so screen readers support table-cell navigation shortcuts.
- **Sortable headers**: Render a `<button>` inside `<th>` and set `aria-sort="ascending" | "descending" | "none"` on `<TableHead>`.
- **Accessible selection labels**: Give row checkboxes specific labels (`aria-label={`Select ${row.original.name}`}`).

---

## 8. Testing & Verification Patterns

Test `UsersTableView` with a minimal table instance or mock table props, and test `useUsersTableViewModel` with `renderHook` + an in-memory fake `UsersApiClient`:

```tsx
// src/features/users/ui/UsersTableView.test.tsx
import { getCoreRowModel, useReactTable } from "@tanstack/react-table";
import { render, screen } from "@testing-library/react";
import { describe, expect, it, vi } from "vitest";
import { userColumns, type UserRow } from "../model/userColumns";
import { UsersTableView } from "./UsersTableView";

function Harness({ rows }: { rows: UserRow[] }) {
  const table = useReactTable({
    data: rows,
    columns: userColumns,
    getRowId: (r) => r.id,
    getCoreRowModel: getCoreRowModel(),
  });
  return (
    <UsersTableView
      table={table}
      isLoading={false}
      isPlaceholderData={false}
      isError={false}
      onRetry={vi.fn()}
    />
  );
}

describe("UsersTableView", () => {
  it("renders empty state when rows are empty", () => {
    render(<Harness rows={[]} />);
    expect(screen.getByText("No results.")).toBeInTheDocument();
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `react-table` v7 used plugin hooks (`useTable`, `useSortBy`) | Legacy v7; superseded by TanStack Table v8 |
| **React 18** | TanStack Table v8 + TanStack Query v5 (`keepPreviousData`, `rowCount`) | `cacheTime` renamed to `gcTime`; `pageCount` optional with `rowCount` |
| **React 19** | Full compatibility with TanStack Table v8; React Compiler 1.0 reduces manual `useMemo` | Remove `forwardRef` from `shared/ui/Table.tsx` primitives |

---

## 10. Security & Hardening

- **CSV / Excel export injection**: When exporting table cells to CSV, prefix values starting with `=`, `+`, `-`, or `@` with a single quote (`'`) in `domain/` to prevent spreadsheet formula injection.
- **Safe cell rendering**: Never pass raw API HTML into `dangerouslySetInnerHTML` inside `cell` renderers.

---

## 11. Real-World Case Study

An operations dashboard initially fetched 8,000 support tickets into browser memory and re-created `columns` inside the component body, causing 1.2s freezes on every filter keystroke. Moving pagination/sorting to server-side `manualPagination` + `manualSorting` in `model/`, adding `placeholderData: keepPreviousData`, and hoisting `columns` to module scope reduced interaction latency to <16ms.

---

## 12. Interview Q&A

<details>
<summary>1. Why must `data` and `columns` be referentially stable in `useReactTable`?</summary>
TanStack Table uses reference equality to memoize its row-model pipeline. Inline `columns` or `data ?? []` creates new references every render, forcing unnecessary recalculations or infinite loops.
</details>

<details>
<summary>2. Why is `getRowId` critical when row selection is enabled?</summary>
Without `getRowId`, TanStack Table keys `rowSelection` by numeric array index (`"0"`, `"1"`). When data is sorted or refetched, the wrong records appear selected.
</details>

<details>
<summary>3. What changes when switching from client-side to server-side pagination?</summary>
Set `manualPagination: true`, omit `getPaginationRowModel()`, pass `rowCount` from the server response, and include `pagination` in your TanStack Query `queryKey` with `placeholderData: keepPreviousData`.
</details>

<details>
<summary>4. What does `flexRender` do?</summary>
`flexRender(def, context)` renders a column `header` or `cell` whether it is defined as a plain string, a number, or a React component/function receiving `{ row, column, getValue }`.
</details>

<details>
<summary>5. How do you make sortable table headers accessible?</summary>
Place a real `<button>` inside `<th>` for the click/keyboard trigger and set `aria-sort="ascending" | "descending" | "none"` on the `<th>` (`TableHead`) element.
</details>

<details>
<summary>6. How do you handle loading and refetching states without layout shift?</summary>
Show skeleton rows during initial `isLoading`, and dim existing rows (`opacity-60`) while `isPlaceholderData` is true during page transitions.
</details>

<details>
<summary>7. Where should `useQuery` and `useReactTable` live in a layered feature?</summary>
In `model/` (e.g., `useUsersTableViewModel`), passing the prepared `table` and status flags to a presentational `ui/` table component.
</details>

<details>
<summary>8. When should you add `@tanstack/react-virtual` to a table?</summary>
When you must display thousands of rows simultaneously in a single scrollable viewport without pagination, so only visible `<tr>` rows are mounted in the DOM.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Define Module-Scope `columns` and `EMPTY_ROWS` Constant</summary>
Ensure stable references for a `Product` table.

```ts
import type { ColumnDef } from "@tanstack/react-table";

export interface Product { id: string; sku: string; priceCents: number }
export const EMPTY_PRODUCTS: Product[] = [];
export const productColumns: ColumnDef<Product>[] = [
  { accessorKey: "sku", header: "SKU" },
  {
    accessorKey: "priceCents",
    header: "Price",
    cell: ({ row }) => `$${(row.original.priceCents / 100).toFixed(2)}`,
  },
];
```
</details>

<details>
<summary>Exercise 2 (Easy): Add `aria-sort` to `<TableHead>`</summary>
Reflect the current column sort direction on `<th>`.

```tsx
<TableHead
  aria-sort={
    header.column.getIsSorted() === "asc"
      ? "ascending"
      : header.column.getIsSorted() === "desc"
        ? "descending"
        : "none"
  }
/>
```
</details>

<details>
<summary>Exercise 3 (Medium): Build a Sortable Header Button Helper</summary>
Render an accessible `<button>` inside a column `header` definition.

```tsx
import type { Column } from "@tanstack/react-table";
import { Button } from "../shared/ui/Button";

export function SortableHeader<TData>({
  column,
  label,
}: {
  column: Column<TData, unknown>;
  label: string;
}) {
  return (
    <Button
      variant="ghost"
      size="sm"
      onClick={() => column.toggleSorting(column.getIsSorted() === "asc")}
    >
      {label}
    </Button>
  );
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Reset Page Index When Filter Changes in Server-Side Mode</summary>
Reset `pageIndex` to `0` whenever `search` updates so users don't land on an empty page 5.

```ts
function handleSearchChange(nextSearch: string) {
  setSearch(nextSearch);
  setPagination((prev) => ({ ...prev, pageIndex: 0 }));
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Create a Row Selection Column with Indeterminate Select-All</summary>
Support selecting individual rows and toggling the current page.

```tsx
import type { ColumnDef } from "@tanstack/react-table";
import { Checkbox } from "../shared/ui/Checkbox";

export function createSelectColumn<T extends { id: string }>(): ColumnDef<T> {
  return {
    id: "select",
    header: ({ table }) => (
      <Checkbox
        checked={
          table.getIsAllPageRowsSelected() ||
          (table.getIsSomePageRowsSelected() && "indeterminate")
        }
        onCheckedChange={(v) => table.toggleAllPageRowsSelected(!!v)}
        aria-label="Select all rows"
      />
    ),
    cell: ({ row }) => (
      <Checkbox
        checked={row.getIsSelected()}
        onCheckedChange={(v) => row.toggleSelected(!!v)}
        aria-label={`Select row ${row.id}`}
      />
    ),
  };
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Test `UsersTableView` Error & Retry State in Vitest</summary>
Verify `onRetry` fires when `isError` is true.

```tsx
import { getCoreRowModel, useReactTable } from "@tanstack/react-table";
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { describe, expect, it, vi } from "vitest";
import { EMPTY_USERS, userColumns } from "./userColumns";
import { UsersTableView } from "./UsersTableView";

function ErrorHarness({ onRetry }: { onRetry: () => void }) {
  const table = useReactTable({
    data: EMPTY_USERS,
    columns: userColumns,
    getCoreRowModel: getCoreRowModel(),
  });
  return (
    <UsersTableView
      table={table}
      isLoading={false}
      isPlaceholderData={false}
      isError={true}
      onRetry={onRetry}
    />
  );
}

describe("UsersTableView error state", () => {
  it("calls onRetry when Retry button is clicked", async () => {
    const user = userEvent.setup();
    const onRetry = vi.fn();
    render(<ErrorHarness onRetry={onRetry} />);
    await user.click(screen.getByRole("button", { name: "Retry" }));
    expect(onRetry).toHaveBeenCalledTimes(1);
  });
});
```
</details>

---

**Navigation:** [← Previous: Form Controls](./06-form-controls.md) | [Module Index](./README.md) | [Next: Toasts and Notifications →](./08-toasts-and-notifications.md)
