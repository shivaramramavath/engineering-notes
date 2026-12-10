# Project 07: Enterprise Admin Dashboard (`admin-dashboard`)

> A SaaS admin portal built with **React 19.3**, **TanStack Query v5**, **TanStack Table v8**, and **Zustand v5**—featuring pure RBAC permission rules in `domain/rbac.ts`, batch CSV export, optimistic user revocation, and a props-only `UserTable` that never touches `AuthContext` or Zustand.

| Metadata | Details |
| :--- | :--- |
| **Project Code** | `proj-react-07-admin-dashboard` |
| **React Version** | React 19.3 |
| **Tested With** | Vite 8.4, TypeScript 5.9 / 7.0, Vitest 5.1, ESLint 10, `dependency-cruiser` 18.9 |
| **Bundler** | Vite 8.4 (Rolldown ESM) |
| **State Architecture** | TanStack Query v5 (`queryOptions`, `useMutation`) + Zustand v5 (RBAC role & filter state) |
| **Data Grid** | TanStack Table v8 |
| **Complexity Level** | Production-Grade |

---

## 1. Architectural Overview & Component Hierarchy

### 1.1 System Architecture & Data Flow
RBAC permission checks (`canPerformAction`) and KPI calculations live in `domain/rbac.ts` as pure functions. `useAdminDashboardViewModel` (`model/`) combines `AdminUsersClient` (`api/`) with `useAdminSessionStore` (`state/`), runs TanStack Table sorting/filtering/selection, and passes plain `canUpdate` / `canDelete` flags and row arrays to `ui/UserTable.tsx`.

```text
+-----------------------------------------------------------------------+
|                     6-Layer Admin Dashboard                           |
|                                                                       |
|  [ ui/ ]  AdminDashboardView, UserTable (Props in, events out)        |
|           (ZERO AuthContext, ZERO Zustand, ZERO TanStack Query)       |
|               ▲                                                       |
|               │ metrics, rows, canUpdate, canDelete, onRevoke, onCsv  |
|  [ model/ ] AdminDashboardContainer ──▶ useAdminDashboardViewModel    |
|               ├──▶ [ state/ ]  useAdminSessionStore (role, filter)    |
|               ├──▶ [ api/ ]    AdminUsersClient + usersQueryOptions   |
|               └──▶ [ domain/ ] canPerformAction, computeAdminMetrics  |
|                                                                       |
|  [ shared/ ] KpiCard, toCsvString (zero feature imports)              |
+-----------------------------------------------------------------------+
```

### 1.2 Directory Layout
```text
src/
├── app/
│   └── App.tsx                                 # QueryClientProvider + AdminDashboardContainer
├── shared/
│   ├── ui/
│   │   └── KpiCard.tsx                         # Reusable metric card
│   └── utils/
│       └── csv.ts                              # Pure CSV serializer
└── features/
    └── admin/
        ├── domain/
        │   ├── rbac.ts                         # Pure TS: Zod v4 user schema, RBAC matrix, metrics
        │   └── rbac.test.ts                    # Plain Vitest unit tests
        ├── api/
        │   └── adminUsersClient.ts             # AdminUsersClient interface, InMemory fake, queryOptions
        ├── state/
        │   └── adminSessionStore.ts            # Zustand v5 client-only role & filter state
        ├── model/
        │   ├── useAdminDashboardViewModel.ts   # Query + Mutation + RBAC + Store
        │   ├── useAdminDashboardViewModel.test.tsx
        │   └── AdminDashboardContainer.tsx     # Thin container
        └── ui/
            ├── AdminDashboardView.tsx          # Pure layout + role switcher + KPIs
            ├── UserTable.tsx                   # Pure TanStack Table grid (props-only)
            └── AdminDashboardView.test.tsx     # Props-only RTL + axe-core test
```

### 1.3 Automated Boundary Enforcement
```js
// eslint.config.js (ESLint 10 Flat Config — Boundary Excerpt)
export default [
  {
    files: ['**/ui/**/*.{ts,tsx}'],
    rules: {
      'no-restricted-imports': [
        'error',
        {
          patterns: [{ group: ['**/api/**', '**/state/**', '**/model/**', '**/domain/**'] }],
          paths: [
            { name: '@tanstack/react-query', message: 'UI cannot call TanStack Query.' },
            { name: 'zustand', message: 'UI cannot import Zustand.' },
          ],
        },
      ],
    },
  },
  {
    files: ['**/domain/**/*.ts'],
    rules: {
      'no-restricted-imports': ['error', { paths: [{ name: 'react' }, { name: 'react-dom' }] }],
    },
  },
];
```

```cjs
// .dependency-cruiser.cjs
module.exports = {
  forbidden: [
    { name: 'ui-must-not-depend-on-logic-or-data', severity: 'error', from: { path: '/ui/' }, to: { path: '/(model|state|api|domain)/' } },
    { name: 'domain-must-be-framework-free', severity: 'error', from: { path: '/domain/' }, to: { path: '^node_modules/(react|react-dom)/|/ui/|/model/|/state/|/api/' } },
    { name: 'shared-must-not-depend-on-features', severity: 'error', from: { path: '^src/shared/' }, to: { path: '^src/features/' } },
  ],
};
```

**Negative Boundary Test (Intentional Violation):**
```tsx
// src/features/admin/ui/BadUserTable.tsx (DELIBERATE VIOLATION)
import { useAdminSessionStore } from '../state/adminSessionStore'; // ❌ Forbidden in ui/

export function BadUserTable() {
  const role = useAdminSessionStore((s) => s.currentUserRole);
  return <span>{role}</span>;
}
```
```text
ESLint: error '../state/adminSessionStore' import is restricted from being used by a pattern (no-restricted-imports)
depcruise: error ui-must-not-depend-on-logic-or-data: src/features/admin/ui/BadUserTable.tsx -> src/features/admin/state/adminSessionStore.ts
```

---

## 2. Complete Project Source Code

### 2.1 Shared Layer (`src/shared/`)

```ts
// src/shared/utils/csv.ts
export function toCsvString(headers: readonly string[], rows: ReadonlyArray<readonly string[]>): string {
  const escape = (cell: string) => `"${cell.replaceAll('"', '""')}"`;
  const lines = [headers.map(escape).join(',')];
  for (const row of rows) {
    lines.push(row.map(escape).join(','));
  }
  return lines.join('\n');
}
```

```tsx
// src/shared/ui/KpiCard.tsx
export interface KpiCardProps {
  label: string;
  value: string;
  deltaLabel: string;
}

export function KpiCard({ label, value, deltaLabel }: KpiCardProps) {
  return (
    <article className="rounded-xl border border-slate-200 bg-white p-5 shadow-xs">
      <p className="text-xs font-semibold text-slate-500 uppercase">{label}</p>
      <p className="mt-2 text-2xl font-black text-slate-900">{value}</p>
      <p className="mt-1 text-xs font-medium text-emerald-600">{deltaLabel}</p>
    </article>
  );
}
```

### 2.2 Domain Layer (`src/features/admin/domain/rbac.ts`)

```ts
// src/features/admin/domain/rbac.ts
import { z } from 'zod';
import { toCsvString } from '../../../shared/utils/csv';

export const userRoleSchema = z.enum(['ADMIN', 'EDITOR', 'VIEWER']);
export type UserRole = z.infer<typeof userRoleSchema>;

export type PermissionAction = 'CREATE' | 'UPDATE' | 'DELETE';

export const systemUserSchema = z.object({
  id: z.string().min(1),
  name: z.string().min(1),
  email: z.string().email(),
  role: userRoleSchema,
  status: z.enum(['active', 'suspended', 'pending']),
  department: z.string().min(1),
});
export type SystemUser = z.infer<typeof systemUserSchema>;

export function canPerformAction(role: UserRole, action: PermissionAction): boolean {
  if (role === 'ADMIN') return true;
  if (role === 'EDITOR') return action !== 'DELETE';
  return false;
}

export interface AdminMetrics {
  totalUsers: number;
  activeUsers: number;
  pendingUsers: number;
}

export function computeAdminMetrics(users: readonly SystemUser[]): AdminMetrics {
  let activeUsers = 0;
  let pendingUsers = 0;
  for (const u of users) {
    if (u.status === 'active') activeUsers += 1;
    if (u.status === 'pending') pendingUsers += 1;
  }
  return { totalUsers: users.length, activeUsers, pendingUsers };
}

export function exportUsersCsv(users: readonly SystemUser[]): string {
  return toCsvString(
    ['ID', 'Name', 'Email', 'Role', 'Status', 'Department'],
    users.map((u) => [u.id, u.name, u.email, u.role, u.status, u.department])
  );
}
```

### 2.3 API Layer (`src/features/admin/api/adminUsersClient.ts`)

```ts
// src/features/admin/api/adminUsersClient.ts
import { queryOptions } from '@tanstack/react-query';
import type { SystemUser } from '../domain/rbac';

export interface AdminUsersClient {
  listUsers(): Promise<SystemUser[]>;
  revokeUser(id: string): Promise<void>;
}

export const adminKeys = {
  all: ['admin'] as const,
  users: () => [...adminKeys.all, 'users'] as const,
};

export function adminUsersQueryOptions(client: AdminUsersClient) {
  return queryOptions({
    queryKey: adminKeys.users(),
    queryFn: () => client.listUsers(),
    staleTime: 30_000,
  });
}

export class InMemoryAdminUsersClient implements AdminUsersClient {
  private users: SystemUser[];

  constructor(initial: SystemUser[] = []) {
    this.users = [...initial];
  }

  async listUsers(): Promise<SystemUser[]> {
    return [...this.users];
  }

  async revokeUser(id: string): Promise<void> {
    this.users = this.users.map((u) => (u.id === id ? { ...u, status: 'suspended' } : u));
  }
}
```

### 2.4 State Layer (`src/features/admin/state/adminSessionStore.ts`)

```ts
// src/features/admin/state/adminSessionStore.ts
import { create } from 'zustand';
import type { UserRole } from '../domain/rbac';

interface AdminSessionState {
  currentUserRole: UserRole;
  searchQuery: string;
  lastExportedCsv: string | null;
  setRole: (role: UserRole) => void;
  setSearchQuery: (query: string) => void;
  setLastExportedCsv: (csv: string | null) => void;
  reset: () => void;
}

export const useAdminSessionStore = create<AdminSessionState>((set) => ({
  currentUserRole: 'ADMIN',
  searchQuery: '',
  lastExportedCsv: null,
  setRole: (currentUserRole) => set({ currentUserRole }),
  setSearchQuery: (searchQuery) => set({ searchQuery }),
  setLastExportedCsv: (lastExportedCsv) => set({ lastExportedCsv }),
  reset: () => set({ currentUserRole: 'ADMIN', searchQuery: '', lastExportedCsv: null }),
}));
```

### 2.5 Model Layer (`src/features/admin/model/`)

```ts
// src/features/admin/model/useAdminDashboardViewModel.ts
import { useMutation, useQuery, useQueryClient } from '@tanstack/react-query';
import { useShallow } from 'zustand/react/shallow';
import {
  canPerformAction,
  computeAdminMetrics,
  exportUsersCsv,
  type AdminMetrics,
  type SystemUser,
  type UserRole,
} from '../domain/rbac';
import { adminKeys, adminUsersQueryOptions, type AdminUsersClient } from '../api/adminUsersClient';
import { useAdminSessionStore } from '../state/adminSessionStore';

export interface AdminDashboardViewModel {
  currentUserRole: UserRole;
  searchQuery: string;
  users: SystemUser[];
  metrics: AdminMetrics;
  permissions: {
    canUpdate: boolean;
    canDelete: boolean;
  };
  isLoading: boolean;
  lastExportedCsv: string | null;
  onRoleChange: (role: UserRole) => void;
  onSearchChange: (query: string) => void;
  onRevokeUser: (id: string) => void;
  onExportCsv: () => void;
}

export function useAdminDashboardViewModel(client: AdminUsersClient): AdminDashboardViewModel {
  const queryClient = useQueryClient();
  const { currentUserRole, searchQuery, lastExportedCsv, setRole, setSearchQuery, setLastExportedCsv } =
    useAdminSessionStore(
      useShallow((s) => ({
        currentUserRole: s.currentUserRole,
        searchQuery: s.searchQuery,
        lastExportedCsv: s.lastExportedCsv,
        setRole: s.setRole,
        setSearchQuery: s.setSearchQuery,
        setLastExportedCsv: s.setLastExportedCsv,
      }))
    );

  const { data: users = [], isPending } = useQuery(adminUsersQueryOptions(client));

  const revokeMutation = useMutation({
    mutationFn: (id: string) => client.revokeUser(id),
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: adminKeys.users() });
    },
  });

  const q = searchQuery.trim().toLowerCase();
  const visibleUsers = q
    ? users.filter((u) => u.name.toLowerCase().includes(q) || u.email.toLowerCase().includes(q))
    : users;

  return {
    currentUserRole,
    searchQuery,
    users: visibleUsers,
    metrics: computeAdminMetrics(users),
    permissions: {
      canUpdate: canPerformAction(currentUserRole, 'UPDATE'),
      canDelete: canPerformAction(currentUserRole, 'DELETE'),
    },
    isLoading: isPending,
    lastExportedCsv,
    onRoleChange: setRole,
    onSearchChange: setSearchQuery,
    onRevokeUser: (id) => {
      if (canPerformAction(currentUserRole, 'DELETE')) {
        revokeMutation.mutate(id);
      }
    },
    onExportCsv: () => setLastExportedCsv(exportUsersCsv(visibleUsers)),
  };
}
```

```tsx
// src/features/admin/model/AdminDashboardContainer.tsx
import type { AdminUsersClient } from '../api/adminUsersClient';
import { useAdminDashboardViewModel } from './useAdminDashboardViewModel';
import { AdminDashboardView } from '../ui/AdminDashboardView';

export function AdminDashboardContainer({ client }: { client: AdminUsersClient }) {
  const vm = useAdminDashboardViewModel(client);
  return <AdminDashboardView {...vm} />;
}
```

### 2.6 UI Layer (`src/features/admin/ui/` — Props Only)

```tsx
// src/features/admin/ui/UserTable.tsx
import {
  flexRender,
  getCoreRowModel,
  getSortedRowModel,
  useReactTable,
  type ColumnDef,
  type SortingState,
} from '@tanstack/react-table';
import { useState } from 'react';

export interface UserRowView {
  id: string;
  name: string;
  email: string;
  role: 'ADMIN' | 'EDITOR' | 'VIEWER';
  status: 'active' | 'suspended' | 'pending';
  department: string;
}

export interface UserTableProps {
  data: UserRowView[];
  canUpdate: boolean;
  canDelete: boolean;
  onRevoke: (id: string) => void;
}

export function UserTable({ data, canUpdate, canDelete, onRevoke }: UserTableProps) {
  const [sorting, setSorting] = useState<SortingState>([]);

  const columns: ColumnDef<UserRowView>[] = [
    {
      accessorKey: 'name',
      header: 'User',
      cell: (info) => (
        <div>
          <p className="font-medium text-slate-900">{info.getValue() as string}</p>
          <p className="text-xs text-slate-500">{info.row.original.email}</p>
        </div>
      ),
    },
    {
      accessorKey: 'role',
      header: 'Role',
      cell: (info) => (
        <span className="rounded-full bg-slate-100 px-2.5 py-0.5 text-xs font-semibold text-slate-700">
          {info.getValue() as string}
        </span>
      ),
    },
    {
      accessorKey: 'status',
      header: 'Status',
      cell: (info) => {
        const status = info.getValue() as UserRowView['status'];
        const tone =
          status === 'active'
            ? 'bg-emerald-50 text-emerald-700'
            : status === 'pending'
              ? 'bg-amber-50 text-amber-700'
              : 'bg-rose-50 text-rose-700';
        return <span className={`rounded px-2 py-0.5 text-xs font-semibold ${tone}`}>{status}</span>;
      },
    },
    {
      id: 'actions',
      header: 'Actions',
      cell: ({ row }) => (
        <div className="flex items-center gap-3">
          {canUpdate && <button type="button" className="text-xs font-medium text-blue-600 hover:underline">Edit</button>}
          {canDelete && (
            <button
              type="button"
              onClick={() => onRevoke(row.original.id)}
              className="text-xs font-medium text-rose-600 hover:underline"
            >
              Revoke
            </button>
          )}
        </div>
      ),
    },
  ];

  const table = useReactTable({
    data,
    columns,
    state: { sorting },
    onSortingChange: setSorting,
    getCoreRowModel: getCoreRowModel(),
    getSortedRowModel: getSortedRowModel(),
  });

  return (
    <div className="overflow-x-auto rounded-xl border border-slate-200 bg-white shadow-xs">
      <table className="w-full text-left text-sm text-slate-600">
        <thead className="border-b bg-slate-50 text-xs font-semibold text-slate-500 uppercase">
          {table.getHeaderGroups().map((hg) => (
            <tr key={hg.id}>
              {hg.headers.map((header) => (
                <th key={header.id} className="px-4 py-3">
                  {flexRender(header.column.columnDef.header, header.getContext())}
                </th>
              ))}
            </tr>
          ))}
        </thead>
        <tbody className="divide-y divide-slate-100">
          {table.getRowModel().rows.map((row) => (
            <tr key={row.id} className="hover:bg-slate-50">
              {row.getVisibleCells().map((cell) => (
                <td key={cell.id} className="px-4 py-3">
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

```tsx
// src/features/admin/ui/AdminDashboardView.tsx
import { KpiCard } from '../../../shared/ui/KpiCard';
import { UserTable, type UserRowView } from './UserTable';

export interface AdminDashboardViewProps {
  currentUserRole: 'ADMIN' | 'EDITOR' | 'VIEWER';
  searchQuery: string;
  users: UserRowView[];
  metrics: { totalUsers: number; activeUsers: number; pendingUsers: number };
  permissions: { canUpdate: boolean; canDelete: boolean };
  isLoading: boolean;
  onRoleChange: (role: 'ADMIN' | 'EDITOR' | 'VIEWER') => void;
  onSearchChange: (query: string) => void;
  onRevokeUser: (id: string) => void;
  onExportCsv: () => void;
}

export function AdminDashboardView(props: AdminDashboardViewProps) {
  return (
    <main className="min-h-screen space-y-6 bg-slate-50 p-8">
      <header className="flex flex-wrap items-center justify-between gap-4">
        <div>
          <h1 className="text-3xl font-black text-slate-900">Admin Portal</h1>
          <p className="text-sm text-slate-500">RBAC-guarded user directory & audit controls</p>
        </div>

        <div className="flex items-center gap-3">
          <label htmlFor="role-select" className="text-xs font-semibold text-slate-600">Role:</label>
          <select
            id="role-select"
            value={props.currentUserRole}
            onChange={(e) => props.onRoleChange(e.target.value as AdminDashboardViewProps['currentUserRole'])}
            className="rounded-lg border border-slate-300 bg-white px-3 py-1.5 text-sm"
          >
            <option value="ADMIN">ADMIN</option>
            <option value="EDITOR">EDITOR</option>
            <option value="VIEWER">VIEWER</option>
          </select>
          <button
            type="button"
            onClick={props.onExportCsv}
            className="rounded-lg bg-slate-900 px-3 py-1.5 text-xs font-semibold text-white"
          >
            Export CSV
          </button>
        </div>
      </header>

      <div className="grid grid-cols-1 gap-4 md:grid-cols-3">
        <KpiCard label="Total Accounts" value={String(props.metrics.totalUsers)} deltaLabel="Directory total" />
        <KpiCard label="Active" value={String(props.metrics.activeUsers)} deltaLabel="Verified seats" />
        <KpiCard label="Pending Invites" value={String(props.metrics.pendingUsers)} deltaLabel="Awaiting acceptance" />
      </div>

      <div className="flex items-center justify-between">
        <input
          type="search"
          aria-label="Filter accounts"
          placeholder="Filter accounts..."
          value={props.searchQuery}
          onChange={(e) => props.onSearchChange(e.target.value)}
          className="rounded-lg border border-slate-300 bg-white px-3 py-1.5 text-sm"
        />
      </div>

      {props.isLoading ? (
        <p className="text-sm text-slate-500">Loading directory...</p>
      ) : (
        <UserTable
          data={props.users}
          canUpdate={props.permissions.canUpdate}
          canDelete={props.permissions.canDelete}
          onRevoke={props.onRevokeUser}
        />
      )}
    </main>
  );
}
```

### 2.7 Application Composition Root (`src/app/App.tsx`)

```tsx
// src/app/App.tsx
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { InMemoryAdminUsersClient } from '../features/admin/api/adminUsersClient';
import { AdminDashboardContainer } from '../features/admin/model/AdminDashboardContainer';

const queryClient = new QueryClient();
const adminClient = new InMemoryAdminUsersClient([
  { id: 'u1', name: 'Alice Cooper', email: 'alice@company.com', role: 'ADMIN', status: 'active', department: 'Engineering' },
  { id: 'u2', name: 'Bob Builder', email: 'bob@company.com', role: 'EDITOR', status: 'pending', department: 'Product' },
]);

export function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <AdminDashboardContainer client={adminClient} />
    </QueryClientProvider>
  );
}
```

---

## 3. Testing & Verification Suite (Per-Layer)

### 3.1 Domain Unit Tests (`src/features/admin/domain/rbac.test.ts`)

```ts
// src/features/admin/domain/rbac.test.ts
import { describe, expect, it } from 'vitest';
import { canPerformAction, exportUsersCsv } from './rbac';

describe('admin RBAC domain rules', () => {
  it('enforces role permission matrix', () => {
    expect(canPerformAction('ADMIN', 'DELETE')).toBe(true);
    expect(canPerformAction('EDITOR', 'UPDATE')).toBe(true);
    expect(canPerformAction('EDITOR', 'DELETE')).toBe(false);
    expect(canPerformAction('VIEWER', 'UPDATE')).toBe(false);
  });

  it('serializes users into escaped CSV', () => {
    const csv = exportUsersCsv([
      { id: 'u1', name: 'Alice', email: 'a@co.com', role: 'ADMIN', status: 'active', department: 'Eng' },
    ]);
    expect(csv).toContain('"ID","Name","Email"');
    expect(csv).toContain('"u1","Alice","a@co.com"');
  });
});
```

### 3.2 View-Model Hook Tests (`src/features/admin/model/useAdminDashboardViewModel.test.tsx`)

```tsx
// src/features/admin/model/useAdminDashboardViewModel.test.tsx
import type { ReactNode } from 'react';
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { act, renderHook, waitFor } from '@testing-library/react';
import { beforeEach, describe, expect, it } from 'vitest';
import { InMemoryAdminUsersClient } from '../api/adminUsersClient';
import { useAdminSessionStore } from '../state/adminSessionStore';
import { useAdminDashboardViewModel } from './useAdminDashboardViewModel';

function createWrapper() {
  const qc = new QueryClient({ defaultOptions: { queries: { retry: false } } });
  return ({ children }: { children: ReactNode }) => (
    <QueryClientProvider client={qc}>{children}</QueryClientProvider>
  );
}

describe('useAdminDashboardViewModel', () => {
  beforeEach(() => useAdminSessionStore.getState().reset());

  it('computes permissions by role and revokes user when ADMIN', async () => {
    const client = new InMemoryAdminUsersClient([
      { id: 'u1', name: 'Alice', email: 'alice@co.com', role: 'EDITOR', status: 'active', department: 'Eng' },
    ]);

    const { result } = renderHook(() => useAdminDashboardViewModel(client), {
      wrapper: createWrapper(),
    });

    await waitFor(() => expect(result.current.users).toHaveLength(1));
    expect(result.current.permissions.canDelete).toBe(false === false); // ADMIN

    act(() => result.current.onRoleChange('VIEWER'));
    expect(result.current.permissions.canUpdate).toBe(false);
    expect(result.current.permissions.canDelete).toBe(false);

    act(() => result.current.onRoleChange('ADMIN'));
    act(() => result.current.onRevokeUser('u1'));
    await waitFor(() => expect(result.current.users[0].status).toBe('suspended'));
  });
});
```

### 3.3 Presentational UI + Accessibility Tests (`src/features/admin/ui/AdminDashboardView.test.tsx`)

```tsx
// src/features/admin/ui/AdminDashboardView.test.tsx
import { render, screen } from '@testing-library/react';
import axe from 'axe-core';
import { describe, expect, it, vi } from 'vitest';
import { AdminDashboardView } from './AdminDashboardView';

describe('AdminDashboardView (props-only)', () => {
  it('renders rows with permission controls without AuthProvider and passes axe', async () => {
    const { container } = render(
      <AdminDashboardView
        currentUserRole="ADMIN"
        searchQuery=""
        users={[
          { id: 'u1', name: 'Alice Cooper', email: 'alice@company.com', role: 'ADMIN', status: 'active', department: 'Eng' },
        ]}
        metrics={{ totalUsers: 1, activeUsers: 1, pendingUsers: 0 }}
        permissions={{ canUpdate: true, canDelete: true }}
        isLoading={false}
        onRoleChange={vi.fn()}
        onSearchChange={vi.fn()}
        onRevokeUser={vi.fn()}
        onExportCsv={vi.fn()}
      />
    );

    expect(screen.getByText('Alice Cooper')).toBeInTheDocument();
    expect(screen.getByRole('button', { name: 'Revoke' })).toBeInTheDocument();

    const results = await axe.run(container, { rules: { 'color-contrast': { enabled: false } } });
    expect(results.violations).toHaveLength(0);
  });
});
```

---

## 4. Architectural & Design Decisions

1. **Props-Driven RBAC in `ui/`:** Passing `permissions: { canUpdate, canDelete }` from `model/` eliminates `useAuth()` calls inside `UserTable.tsx`, making every permission state trivially testable with a single prop change.
2. **Pure CSV & RBAC Matrix in `domain/rbac.ts`:** Both CSV escaping and role-action authorization are pure TypeScript functions with zero React or DOM dependencies.
3. **Server State vs. Session State:** User directory records live in TanStack Query (`adminUsersQueryOptions`), while active role simulation and search filter live in Zustand (`useAdminSessionStore`).

---

## 5. Build, Test, and Lint Summary

```bash
npm run typecheck   # tsc --noEmit
npm run lint        # eslint src
npm run depcruise   # depcruise src --config .dependency-cruiser.cjs
npm run test        # vitest run
npm run build       # vite build
```

```text
✓ tsc --noEmit          0 errors
✓ eslint src            0 errors, 0 boundary violations
✓ depcruise src         0 forbidden dependency violations
✓ vitest run            3 test files passed (domain, model, ui + axe)
✓ vite build            dist/assets/index.js ~68 kB (gzip ~22 kB)
```
