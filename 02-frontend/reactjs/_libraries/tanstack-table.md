# TanStack Table (`@tanstack/react-table`)

- **Category**: UI Primitives (Headless Data Grid)
- **Package**: `@tanstack/react-table`
- **Version tested**: `8.21+` (verified late 2026)
- **Maintenance status**: Active
- **Architecture layer**: `ui/` (table rendering & column presentation) + `model/` (server-side sorting/pagination state)

---

## 1. Purpose & When to Use (and Not Use)

TanStack Table v8 is a 100% headless table engine: it outputs zero HTML or CSS and instead computes column definitions, row models (`getCoreRowModel`, `getSortedRowModel`, `getPaginationRowModel`), sorting indices, and selection state for you to render with Tailwind CSS or `shadcn/ui`.

**Use `@tanstack/react-table` when:**
- You need sortable, filterable, paginated, or row-selectable tables with full control over markup and styling.
- You want server-driven tables (`manualSorting: true`, `manualPagination: true`) wired to URL search params or TanStack Query.

**Do NOT use `@tanstack/react-table` when:**
- You only display a static 3-column summary list — plain `<table>` JSX is simpler and smaller.
- You have 50,000+ rows without virtualization — pair TanStack Table with `@tanstack/react-virtual` or push pagination/filtering to the server.

---

## 2. Installation & Setup

```bash
npm install @tanstack/react-table
```

Define static `columns` at module scope (outside the React component) so column definitions maintain referential stability across renders.

---

## 3. Minimal Layered Example

Keep data fetching and sorting/pagination state in `model/` (or `state/`), and keep `useReactTable` + `flexRender` strictly inside `ui/`:

```ts
// features/members/domain/member.ts
// Pure TypeScript — zero React or TanStack Table imports
export interface MemberRow {
  id: string;
  name: string;
  email: string;
  role: 'admin' | 'member' | 'guest';
}
```

```tsx
// features/members/ui/MembersTable.tsx
// Presentational UI ONLY — receives rows & sorting callbacks via props
import {
  createColumnHelper,
  flexRender,
  getCoreRowModel,
  getSortedRowModel,
  useReactTable,
  type SortingState,
} from '@tanstack/react-table';
import { useState } from 'react';
import type { MemberRow } from '../domain/member';

const columnHelper = createColumnHelper<MemberRow>();

const MEMBER_COLUMNS = [
  columnHelper.accessor('name', {
    header: 'Name',
    cell: (info) => <span className="font-medium text-slate-900">{info.getValue()}</span>,
  }),
  columnHelper.accessor('email', {
    header: 'Email',
  }),
  columnHelper.accessor('role', {
    header: 'Role',
    cell: (info) => (
      <span className="rounded bg-slate-100 px-2 py-0.5 text-xs uppercase">{info.getValue()}</span>
    ),
  }),
];

export interface MembersTableProps {
  rows: MemberRow[];
}

export function MembersTable({ rows }: MembersTableProps) {
  const [sorting, setSorting] = useState<SortingState>([]);

  const table = useReactTable({
    data: rows,
    columns: MEMBER_COLUMNS,
    state: { sorting },
    onSortingChange: setSorting,
    getCoreRowModel: getCoreRowModel(),
    getSortedRowModel: getSortedRowModel(),
  });

  return (
    <div className="overflow-x-auto rounded-lg border">
      <table className="w-full text-left text-sm">
        <thead className="border-b bg-slate-50 text-slate-700">
          {table.getHeaderGroups().map((headerGroup) => (
            <tr key={headerGroup.id}>
              {headerGroup.headers.map((header) => (
                <th key={header.id} className="p-3">
                  <button
                    type="button"
                    onClick={header.column.getToggleSortingHandler()}
                    className="font-semibold hover:underline"
                  >
                    {flexRender(header.column.columnDef.header, header.getContext())}
                  </button>
                </th>
              ))}
            </tr>
          ))}
        </thead>
        <tbody className="divide-y">
          {table.getRowModel().rows.map((row) => (
            <tr key={row.id} className="hover:bg-slate-50">
              {row.getVisibleCells().map((cell) => (
                <td key={cell.id} className="p-3">
                  {flexRender(cell.column.columnDef.cell, cell.getContext())}
                </td>
              ))}
            </tr>
          ))}
        </tbody>
      </table>
    </div>
  );
}
```

---

## 4. Key API Reference

| Export / Hook / Component | Role | Layer | Notes |
| :--- | :--- | :--- | :--- |
| `useReactTable(options)` | Creates headless table instance | `ui/` | Requires `data`, `columns`, `getCoreRowModel()` |
| `createColumnHelper<T>()` | Type-safe column definition builder | `ui/` | Infers `info.getValue()` return types per accessor |
| `flexRender(comp, ctx)` | Renders string or component cells/headers | `ui/` | Always use instead of calling `cell()` directly |
| `getCoreRowModel()` / `getSortedRowModel()` | Modular row processing pipeline | `ui/` | Add `getPaginationRowModel()` for client pagination |
| `manualSorting` / `manualPagination` | Delegates sorting/paging to backend | `ui/` + `model/` | Pair with `onSortingChange` prop from `model/` |

---

## 5. Gotchas & Common Mistakes

- **Defining `columns` inline inside the component body:** Recreates column references every render, resetting column sizing and causing unnecessary table recalculations. Declare `columns` outside the component.
- **Unstable `data` reference on every render:** Passing `data={items.filter(...)}` inline without memoization (when React Compiler is off) causes infinite re-render loops with controlled table state.
- **Client-side sorting/filtering on 100k+ rows:** Blocks the main thread. Enable `manualSorting: true` and `manualPagination: true` and pass query parameters from `model/` -> `api/`.
- **Using array index as `<tr key>`:** Breaks row selection and animations when sorting; always use `key={row.id}`.

---

## 6. Layer Fit & Replaceability

TanStack Table belongs in **`ui/`** (for rendering `<table>` markup and local client-side column/sort UI state). For server-driven grids, `model/` owns `sorting` / `pagination` state (often synced with URL via `nuqs` and fetched via TanStack Query) and passes `{ rows, sorting, onSortingChange }` down into the `ui/` table. Because `domain/` and `api/` never import `@tanstack/react-table`, you can swap it for AG Grid or a simple `<table>` inside `ui/` without touching other layers.

---

## 7. Official Links & Further Reading

- [Official Docs (tanstack.com/table)](https://tanstack.com/table/latest)
- Deep dive in this track: [UI Components](../09-ui-components/README.md) & [Performance](../14-performance/README.md)
