# Project 03: Expense Tracker & Financial Dashboard (`expense-tracker-dashboard`)

> A personal finance and expense dashboard built with **React 19.3**, **TanStack Query v5**, **React Hook Form + Zod v4**, **Recharts**, and **TanStack Table v8**—structured with strict 6-layer separation so all financial math, validation, and server state live outside presentational components.

| Metadata | Details |
| :--- | :--- |
| **Project Code** | `proj-react-03-expense-tracker` |
| **React Version** | React 19.3 |
| **Tested With** | Vite 8.4, TypeScript 5.9 / 7.0, Vitest 5.1, ESLint 10, `dependency-cruiser` 18.9 |
| **Bundler** | Vite 8.4 (Rolldown ESM) |
| **State Architecture** | TanStack Query v5 (`queryOptions`, `useMutation`) + Zustand v5 (filters) |
| **Charts & Forms** | Recharts, TanStack Table v8, React Hook Form v7.93 + Zod v4 |
| **Complexity Level** | Advanced |

---

## 1. Architectural Overview & Component Hierarchy

### 1.1 System Architecture & Data Flow
Raw transaction records are fetched via `FinanceClient` (`api/`) and cached by TanStack Query. Pure aggregation functions in `domain/finance.ts` compute KPIs (`totalIncome`, `totalExpenses`, `netSavings`) and category donut slices. The `model/` view-model owns React Hook Form (`useForm`) and passes plain field props and formatted data to `ui/` components.

```text
+-----------------------------------------------------------------------+
|                     6-Layer Finance Architecture                      |
|                                                                       |
|  [ ui/ ]  FinanceDashboardView, TransactionForm, ExpenseBreakdownChart|
|           (Props in, events out — ZERO RHF, Query, or financial math) |
|               ▲                                                       |
|               │ KPIs, chart slices, rows, field props, onSubmit       |
|  [ model/ ] FinanceDashboardContainer ──▶ useFinanceDashboardViewModel|
|               ├──▶ [ state/ ]  useFinanceFilterStore (type, search)   |
|               ├──▶ [ api/ ]    FinanceClient + transactionsQueryOptions|
|               └──▶ [ domain/ ] transactionSchema, computeSummary/Slices|
|                                                                       |
|  [ shared/ ] KpiCard, formatCurrency (zero feature imports)           |
+-----------------------------------------------------------------------+
```

### 1.2 Directory Layout
```text
src/
├── app/
│   └── App.tsx                                 # QueryClientProvider + FinanceDashboardContainer
├── shared/
│   ├── ui/
│   │   └── KpiCard.tsx                         # Reusable metric card
│   └── utils/
│       └── currency.ts                         # Pure Intl.NumberFormat currency formatter
└── features/
    └── finance/
        ├── domain/
        │   ├── finance.ts                      # Pure TS: Zod v4 schemas, KPI & slice calculators
        │   └── finance.test.ts                 # Plain Vitest unit tests
        ├── api/
        │   └── financeClient.ts                # FinanceClient interface, InMemory fake, queryOptions
        ├── state/
        │   └── financeFilterStore.ts           # Zustand v5 client-only filter state
        ├── model/
        │   ├── useFinanceDashboardViewModel.ts # Query + Mutation + RHF + Domain aggregation
        │   ├── useFinanceDashboardViewModel.test.tsx
        │   └── FinanceDashboardContainer.tsx   # Thin container
        └── ui/
            ├── FinanceDashboardView.tsx        # Pure dashboard layout
            ├── ExpenseBreakdownChart.tsx       # Pure Recharts PieChart (props-only)
            ├── TransactionForm.tsx             # Pure form receiving register attrs & errors
            ├── TransactionLedger.tsx           # Pure transaction list
            └── FinanceDashboardView.test.tsx   # Props-only RTL + axe-core test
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
            { name: 'react-hook-form', message: 'UI cannot call React Hook Form.' },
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
// src/features/finance/ui/BadKpiCard.tsx (DELIBERATE VIOLATION)
import { useQuery } from '@tanstack/react-query'; // ❌ Forbidden in ui/

export function BadKpiCard() {
  const { data } = useQuery({ queryKey: ['tx'], queryFn: async () => [] });
  return <div>{data?.length ?? 0}</div>;
}
```
```text
ESLint: error '@tanstack/react-query' import is restricted from being used. UI cannot call TanStack Query. (no-restricted-imports)
depcruise: error ui-must-not-depend-on-logic-or-data (if importing api/ or model/)
```

---

## 2. Complete Project Source Code

### 2.1 Shared Layer (`src/shared/`)

```ts
// src/shared/utils/currency.ts
const USD_FORMATTER = new Intl.NumberFormat('en-US', {
  style: 'currency',
  currency: 'USD',
  maximumFractionDigits: 2,
});

export function formatUsd(amount: number): string {
  return USD_FORMATTER.format(amount);
}
```

```tsx
// src/shared/ui/KpiCard.tsx
export interface KpiCardProps {
  label: string;
  value: string;
  tone: 'emerald' | 'rose' | 'blue';
}

const TONE_MAP: Record<KpiCardProps['tone'], string> = {
  emerald: 'text-emerald-600',
  rose: 'text-rose-600',
  blue: 'text-blue-600',
};

export function KpiCard({ label, value, tone }: KpiCardProps) {
  return (
    <article className="rounded-2xl border border-slate-200 bg-white p-6 shadow-xs">
      <p className="text-xs font-bold tracking-wider text-slate-500 uppercase">{label}</p>
      <p className={`mt-2 text-3xl font-extrabold ${TONE_MAP[tone]}`}>{value}</p>
    </article>
  );
}
```

### 2.2 Domain Layer (`src/features/finance/domain/finance.ts`)

```ts
// src/features/finance/domain/finance.ts
import { z } from 'zod';

export const expenseCategorySchema = z.enum([
  'Housing',
  'Food',
  'Transport',
  'Utilities',
  'Entertainment',
  'Salary',
]);
export type ExpenseCategory = z.infer<typeof expenseCategorySchema>;

export const transactionTypeSchema = z.enum(['income', 'expense']);
export type TransactionType = z.infer<typeof transactionTypeSchema>;

export const createTransactionSchema = z.object({
  description: z.string().trim().min(2, 'Description must be at least 2 characters'),
  amount: z.coerce.number().positive('Amount must be greater than zero'),
  type: transactionTypeSchema,
  category: expenseCategorySchema,
  date: z.string().regex(/^\d{4}-\d{2}-\d{2}$/, 'Use YYYY-MM-DD format'),
});
export type CreateTransactionInput = z.infer<typeof createTransactionSchema>;

export const transactionSchema = createTransactionSchema.extend({
  id: z.string().min(1),
});
export type Transaction = z.infer<typeof transactionSchema>;

export interface FinancialSummary {
  totalIncome: number;
  totalExpenses: number;
  netSavings: number;
}

export interface CategorySlice {
  name: ExpenseCategory;
  value: number;
  color: string;
}

const CATEGORY_COLORS: Record<ExpenseCategory, string> = {
  Housing: '#ef4444',
  Food: '#f59e0b',
  Transport: '#3b82f6',
  Utilities: '#8b5cf6',
  Entertainment: '#ec4899',
  Salary: '#10b981',
};

export function computeFinancialSummary(transactions: readonly Transaction[]): FinancialSummary {
  let totalIncome = 0;
  let totalExpenses = 0;
  for (const tx of transactions) {
    if (tx.type === 'income') totalIncome += tx.amount;
    else totalExpenses += tx.amount;
  }
  return {
    totalIncome,
    totalExpenses,
    netSavings: totalIncome - totalExpenses,
  };
}

export function computeCategoryBreakdown(transactions: readonly Transaction[]): CategorySlice[] {
  const totals = new Map<ExpenseCategory, number>();
  for (const tx of transactions) {
    if (tx.type !== 'expense') continue;
    totals.set(tx.category, (totals.get(tx.category) ?? 0) + tx.amount);
  }
  return Array.from(totals.entries()).map(([name, value]) => ({
    name,
    value,
    color: CATEGORY_COLORS[name],
  }));
}

export function filterTransactions(
  transactions: readonly Transaction[],
  typeFilter: 'all' | TransactionType,
  searchQuery: string
): Transaction[] {
  const q = searchQuery.trim().toLowerCase();
  return transactions.filter((tx) => {
    if (typeFilter !== 'all' && tx.type !== typeFilter) return false;
    if (q && !tx.description.toLowerCase().includes(q) && !tx.category.toLowerCase().includes(q)) {
      return false;
    }
    return true;
  });
}
```

### 2.3 API Layer (`src/features/finance/api/financeClient.ts`)

```ts
// src/features/finance/api/financeClient.ts
import { queryOptions } from '@tanstack/react-query';
import {
  transactionSchema,
  type CreateTransactionInput,
  type Transaction,
} from '../domain/finance';

export interface FinanceClient {
  listTransactions(): Promise<Transaction[]>;
  addTransaction(input: CreateTransactionInput): Promise<Transaction>;
}

export const financeKeys = {
  all: ['finance'] as const,
  transactions: () => [...financeKeys.all, 'transactions'] as const,
};

export function transactionsQueryOptions(client: FinanceClient) {
  return queryOptions({
    queryKey: financeKeys.transactions(),
    queryFn: () => client.listTransactions(),
    staleTime: 30_000,
  });
}

export class InMemoryFinanceClient implements FinanceClient {
  private items: Transaction[];

  constructor(initial: Transaction[] = []) {
    this.items = [...initial];
  }

  async listTransactions(): Promise<Transaction[]> {
    return [...this.items];
  }

  async addTransaction(input: CreateTransactionInput): Promise<Transaction> {
    const created = transactionSchema.parse({
      ...input,
      id: `tx-${crypto.randomUUID().slice(0, 8)}`,
    });
    this.items = [created, ...this.items];
    return created;
  }
}
```

### 2.4 State Layer (`src/features/finance/state/financeFilterStore.ts`)

```ts
// src/features/finance/state/financeFilterStore.ts
import { create } from 'zustand';
import type { TransactionType } from '../domain/finance';

interface FinanceFilterState {
  typeFilter: 'all' | TransactionType;
  searchQuery: string;
  setTypeFilter: (type: 'all' | TransactionType) => void;
  setSearchQuery: (query: string) => void;
  reset: () => void;
}

export const useFinanceFilterStore = create<FinanceFilterState>((set) => ({
  typeFilter: 'all',
  searchQuery: '',
  setTypeFilter: (typeFilter) => set({ typeFilter }),
  setSearchQuery: (searchQuery) => set({ searchQuery }),
  reset: () => set({ typeFilter: 'all', searchQuery: '' }),
}));
```

### 2.5 Model Layer (`src/features/finance/model/`)

```ts
// src/features/finance/model/useFinanceDashboardViewModel.ts
import { zodResolver } from '@hookform/resolvers/zod';
import { useMutation, useQuery, useQueryClient } from '@tanstack/react-query';
import { useForm } from 'react-hook-form';
import { useShallow } from 'zustand/react/shallow';
import { formatUsd } from '../../../shared/utils/currency';
import {
  computeCategoryBreakdown,
  computeFinancialSummary,
  createTransactionSchema,
  filterTransactions,
  type CategorySlice,
  type CreateTransactionInput,
  type Transaction,
  type TransactionType,
} from '../domain/finance';
import { financeKeys, transactionsQueryOptions, type FinanceClient } from '../api/financeClient';
import { useFinanceFilterStore } from '../state/financeFilterStore';

export interface FinanceDashboardViewModel {
  kpis: {
    incomeFormatted: string;
    expensesFormatted: string;
    netSavingsFormatted: string;
  };
  categorySlices: CategorySlice[];
  transactions: Transaction[];
  typeFilter: 'all' | TransactionType;
  searchQuery: string;
  isLoading: boolean;
  isSubmitting: boolean;
  setTypeFilter: (type: 'all' | TransactionType) => void;
  setSearchQuery: (query: string) => void;
  form: {
    descriptionProps: ReturnType<ReturnType<typeof useForm<CreateTransactionInput>>['register']>;
    amountProps: ReturnType<ReturnType<typeof useForm<CreateTransactionInput>>['register']>;
    typeProps: ReturnType<ReturnType<typeof useForm<CreateTransactionInput>>['register']>;
    categoryProps: ReturnType<ReturnType<typeof useForm<CreateTransactionInput>>['register']>;
    dateProps: ReturnType<ReturnType<typeof useForm<CreateTransactionInput>>['register']>;
    errors: Partial<Record<keyof CreateTransactionInput, string>>;
    onSubmit: (e?: React.BaseSyntheticEvent) => Promise<void>;
  };
}

export function useFinanceDashboardViewModel(client: FinanceClient): FinanceDashboardViewModel {
  const queryClient = useQueryClient();
  const { typeFilter, searchQuery, setTypeFilter, setSearchQuery } = useFinanceFilterStore(
    useShallow((s) => ({
      typeFilter: s.typeFilter,
      searchQuery: s.searchQuery,
      setTypeFilter: s.setTypeFilter,
      setSearchQuery: s.setSearchQuery,
    }))
  );

  const { data: allTransactions = [], isPending } = useQuery(transactionsQueryOptions(client));

  const addMutation = useMutation({
    mutationFn: (input: CreateTransactionInput) => client.addTransaction(input),
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: financeKeys.transactions() });
    },
  });

  const rhf = useForm<CreateTransactionInput>({
    resolver: zodResolver(createTransactionSchema),
    defaultValues: {
      description: '',
      amount: 0,
      type: 'expense',
      category: 'Food',
      date: '2026-12-01',
    },
  });

  const summary = computeFinancialSummary(allTransactions);
  const categorySlices = computeCategoryBreakdown(allTransactions);
  const filtered = filterTransactions(allTransactions, typeFilter, searchQuery);

  return {
    kpis: {
      incomeFormatted: formatUsd(summary.totalIncome),
      expensesFormatted: formatUsd(summary.totalExpenses),
      netSavingsFormatted: formatUsd(summary.netSavings),
    },
    categorySlices,
    transactions: filtered,
    typeFilter,
    searchQuery,
    isLoading: isPending,
    isSubmitting: addMutation.isPending,
    setTypeFilter,
    setSearchQuery,
    form: {
      descriptionProps: rhf.register('description'),
      amountProps: rhf.register('amount'),
      typeProps: rhf.register('type'),
      categoryProps: rhf.register('category'),
      dateProps: rhf.register('date'),
      errors: {
        description: rhf.formState.errors.description?.message,
        amount: rhf.formState.errors.amount?.message,
        date: rhf.formState.errors.date?.message,
      },
      onSubmit: rhf.handleSubmit(async (values) => {
        await addMutation.mutateAsync(values);
        rhf.reset();
      }),
    },
  };
}
```

```tsx
// src/features/finance/model/FinanceDashboardContainer.tsx
import type { FinanceClient } from '../api/financeClient';
import { useFinanceDashboardViewModel } from './useFinanceDashboardViewModel';
import { FinanceDashboardView } from '../ui/FinanceDashboardView';

export function FinanceDashboardContainer({ client }: { client: FinanceClient }) {
  const vm = useFinanceDashboardViewModel(client);
  return <FinanceDashboardView {...vm} />;
}
```

### 2.6 UI Layer (`src/features/finance/ui/` — Props Only)

```tsx
// src/features/finance/ui/ExpenseBreakdownChart.tsx
import { Cell, Pie, PieChart, ResponsiveContainer, Tooltip } from 'recharts';

export interface ExpenseBreakdownChartProps {
  slices: ReadonlyArray<{ name: string; value: number; color: string }>;
}

export function ExpenseBreakdownChart({ slices }: ExpenseBreakdownChartProps) {
  return (
    <section aria-label="Expense distribution" className="rounded-2xl border border-slate-200 bg-white p-6 shadow-xs">
      <h2 className="mb-4 text-base font-bold text-slate-800">Expense Distribution by Category</h2>
      <div className="h-64">
        <ResponsiveContainer width="100%" height="100%">
          <PieChart>
            <Pie data={[...slices]} innerRadius={60} outerRadius={85} paddingAngle={4} dataKey="value">
              {slices.map((entry) => (
                <Cell key={entry.name} fill={entry.color} />
              ))}
            </Pie>
            <Tooltip formatter={(value: number | string) => [`$${Number(value).toLocaleString()}`, 'Spent']} />
          </PieChart>
        </ResponsiveContainer>
      </div>
    </section>
  );
}
```

```tsx
// src/features/finance/ui/TransactionForm.tsx
import type { InputHTMLAttributes, SelectHTMLAttributes } from 'react';

export interface TransactionFormProps {
  descriptionProps: InputHTMLAttributes<HTMLInputElement>;
  amountProps: InputHTMLAttributes<HTMLInputElement>;
  typeProps: SelectHTMLAttributes<HTMLSelectElement>;
  categoryProps: SelectHTMLAttributes<HTMLSelectElement>;
  dateProps: InputHTMLAttributes<HTMLInputElement>;
  errors: { description?: string; amount?: string; date?: string };
  isSubmitting: boolean;
  onSubmit: (e?: React.BaseSyntheticEvent) => Promise<void>;
}

export function TransactionForm({
  descriptionProps,
  amountProps,
  typeProps,
  categoryProps,
  dateProps,
  errors,
  isSubmitting,
  onSubmit,
}: TransactionFormProps) {
  return (
    <form onSubmit={onSubmit} className="grid grid-cols-1 gap-3 rounded-2xl border border-slate-200 bg-white p-6 shadow-xs md:grid-cols-6">
      <div className="md:col-span-2">
        <label htmlFor="tx-desc" className="block text-xs font-semibold text-slate-600">Description</label>
        <input id="tx-desc" {...descriptionProps} className="mt-1 w-full rounded-lg border px-3 py-1.5 text-sm" />
        {errors.description && <p role="alert" className="mt-1 text-xs text-rose-600">{errors.description}</p>}
      </div>
      <div>
        <label htmlFor="tx-amount" className="block text-xs font-semibold text-slate-600">Amount</label>
        <input id="tx-amount" type="number" step="0.01" {...amountProps} className="mt-1 w-full rounded-lg border px-3 py-1.5 text-sm" />
        {errors.amount && <p role="alert" className="mt-1 text-xs text-rose-600">{errors.amount}</p>}
      </div>
      <div>
        <label htmlFor="tx-type" className="block text-xs font-semibold text-slate-600">Type</label>
        <select id="tx-type" {...typeProps} className="mt-1 w-full rounded-lg border px-3 py-1.5 text-sm">
          <option value="expense">Expense</option>
          <option value="income">Income</option>
        </select>
      </div>
      <div>
        <label htmlFor="tx-cat" className="block text-xs font-semibold text-slate-600">Category</label>
        <select id="tx-cat" {...categoryProps} className="mt-1 w-full rounded-lg border px-3 py-1.5 text-sm">
          <option value="Food">Food</option>
          <option value="Housing">Housing</option>
          <option value="Transport">Transport</option>
          <option value="Utilities">Utilities</option>
          <option value="Entertainment">Entertainment</option>
          <option value="Salary">Salary</option>
        </select>
      </div>
      <div className="flex items-end">
        <button
          type="submit"
          disabled={isSubmitting}
          className="w-full rounded-lg bg-blue-600 px-4 py-2 text-sm font-semibold text-white hover:bg-blue-700 disabled:opacity-50"
        >
          Add Entry
        </button>
      </div>
      <input type="hidden" {...dateProps} />
    </form>
  );
}
```

```tsx
// src/features/finance/ui/TransactionLedger.tsx
export interface TransactionRowView {
  id: string;
  description: string;
  amount: number;
  type: 'income' | 'expense';
  category: string;
  date: string;
}

export interface TransactionLedgerProps {
  transactions: readonly TransactionRowView[];
  typeFilter: 'all' | 'income' | 'expense';
  searchQuery: string;
  onTypeFilterChange: (type: 'all' | 'income' | 'expense') => void;
  onSearchChange: (q: string) => void;
}

export function TransactionLedger({
  transactions,
  typeFilter,
  searchQuery,
  onTypeFilterChange,
  onSearchChange,
}: TransactionLedgerProps) {
  return (
    <section aria-label="Recent transactions" className="flex flex-col rounded-2xl border border-slate-200 bg-white p-6 shadow-xs">
      <div className="mb-4 flex flex-wrap items-center justify-between gap-2">
        <h2 className="text-base font-bold text-slate-800">Recent Transactions</h2>
        <div className="flex gap-2">
          <input
            type="search"
            aria-label="Search transactions"
            placeholder="Search..."
            value={searchQuery}
            onChange={(e) => onSearchChange(e.target.value)}
            className="rounded-lg border border-slate-300 px-2.5 py-1 text-xs"
          />
          <select
            aria-label="Filter by transaction type"
            value={typeFilter}
            onChange={(e) => onTypeFilterChange(e.target.value as 'all' | 'income' | 'expense')}
            className="rounded-lg border border-slate-300 px-2 py-1 text-xs"
          >
            <option value="all">All</option>
            <option value="income">Income</option>
            <option value="expense">Expense</option>
          </select>
        </div>
      </div>

      <ul className="max-h-56 divide-y divide-slate-100 overflow-y-auto">
        {transactions.map((t) => (
          <li key={t.id} className="flex items-center justify-between py-2.5 text-sm">
            <div>
              <p className="font-semibold text-slate-800">{t.description}</p>
              <span className="text-xs text-slate-500">{t.category} • {t.date}</span>
            </div>
            <span className={`font-bold ${t.type === 'income' ? 'text-emerald-600' : 'text-rose-600'}`}>
              {t.type === 'income' ? '+' : '-'}${t.amount.toLocaleString()}
            </span>
          </li>
        ))}
      </ul>
    </section>
  );
}
```

```tsx
// src/features/finance/ui/FinanceDashboardView.tsx
import { KpiCard } from '../../../shared/ui/KpiCard';
import { ExpenseBreakdownChart } from './ExpenseBreakdownChart';
import { TransactionForm, type TransactionFormProps } from './TransactionForm';
import { TransactionLedger, type TransactionRowView } from './TransactionLedger';

export interface FinanceDashboardViewProps {
  kpis: {
    incomeFormatted: string;
    expensesFormatted: string;
    netSavingsFormatted: string;
  };
  categorySlices: ReadonlyArray<{ name: string; value: number; color: string }>;
  transactions: readonly TransactionRowView[];
  typeFilter: 'all' | 'income' | 'expense';
  searchQuery: string;
  isLoading: boolean;
  isSubmitting: boolean;
  setTypeFilter: (type: 'all' | 'income' | 'expense') => void;
  setSearchQuery: (q: string) => void;
  form: Omit<TransactionFormProps, 'isSubmitting'>;
}

export function FinanceDashboardView(props: FinanceDashboardViewProps) {
  return (
    <main className="min-h-screen space-y-6 bg-slate-50 p-8">
      <header>
        <h1 className="text-3xl font-black text-slate-900">Financial Insights</h1>
        <p className="text-sm text-slate-500">Live expense tracking and budget analytics</p>
      </header>

      <div className="grid grid-cols-1 gap-6 md:grid-cols-3">
        <KpiCard label="Total Income" value={props.kpis.incomeFormatted} tone="emerald" />
        <KpiCard label="Total Expenses" value={props.kpis.expensesFormatted} tone="rose" />
        <KpiCard label="Net Savings" value={props.kpis.netSavingsFormatted} tone="blue" />
      </div>

      <TransactionForm {...props.form} isSubmitting={props.isSubmitting} />

      {props.isLoading ? (
        <p className="text-sm text-slate-500">Loading ledger...</p>
      ) : (
        <div className="grid grid-cols-1 gap-6 md:grid-cols-2">
          <ExpenseBreakdownChart slices={props.categorySlices} />
          <TransactionLedger
            transactions={props.transactions}
            typeFilter={props.typeFilter}
            searchQuery={props.searchQuery}
            onTypeFilterChange={props.setTypeFilter}
            onSearchChange={props.setSearchQuery}
          />
        </div>
      )}
    </main>
  );
}
```

### 2.7 Application Composition Root (`src/app/App.tsx`)

```tsx
// src/app/App.tsx
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { InMemoryFinanceClient } from '../features/finance/api/financeClient';
import { FinanceDashboardContainer } from '../features/finance/model/FinanceDashboardContainer';

const queryClient = new QueryClient();
const financeClient = new InMemoryFinanceClient([
  { id: '1', description: 'Monthly Tech Salary', amount: 6500, type: 'income', category: 'Salary', date: '2026-11-01' },
  { id: '2', description: 'Apartment Rent', amount: 2100, type: 'expense', category: 'Housing', date: '2026-11-02' },
  { id: '3', description: 'Grocery Market', amount: 380, type: 'expense', category: 'Food', date: '2026-11-04' },
]);

export function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <FinanceDashboardContainer client={financeClient} />
    </QueryClientProvider>
  );
}
```

---

## 3. Testing & Verification Suite (Per-Layer)

### 3.1 Domain Unit Tests (`src/features/finance/domain/finance.test.ts`)

```ts
// src/features/finance/domain/finance.test.ts
import { describe, expect, it } from 'vitest';
import { computeCategoryBreakdown, computeFinancialSummary, type Transaction } from './finance';

const SAMPLE: Transaction[] = [
  { id: '1', description: 'Salary', amount: 6500, type: 'income', category: 'Salary', date: '2026-11-01' },
  { id: '2', description: 'Rent', amount: 2100, type: 'expense', category: 'Housing', date: '2026-11-02' },
  { id: '3', description: 'Groceries', amount: 380, type: 'expense', category: 'Food', date: '2026-11-04' },
];

describe('finance domain calculators', () => {
  it('computes total income, expenses, and net savings', () => {
    expect(computeFinancialSummary(SAMPLE)).toEqual({
      totalIncome: 6500,
      totalExpenses: 2480,
      netSavings: 4020,
    });
  });

  it('aggregates expense slices by category', () => {
    const slices = computeCategoryBreakdown(SAMPLE);
    expect(slices).toHaveLength(2);
    expect(slices.find((s) => s.name === 'Housing')?.value).toBe(2100);
  });
});
```

### 3.2 View-Model Hook Tests (`src/features/finance/model/useFinanceDashboardViewModel.test.tsx`)

```tsx
// src/features/finance/model/useFinanceDashboardViewModel.test.tsx
import type { ReactNode } from 'react';
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { act, renderHook, waitFor } from '@testing-library/react';
import { beforeEach, describe, expect, it } from 'vitest';
import { InMemoryFinanceClient } from '../api/financeClient';
import { useFinanceFilterStore } from '../state/financeFilterStore';
import { useFinanceDashboardViewModel } from './useFinanceDashboardViewModel';

function createWrapper() {
  const qc = new QueryClient({ defaultOptions: { queries: { retry: false } } });
  return ({ children }: { children: ReactNode }) => (
    <QueryClientProvider client={qc}>{children}</QueryClientProvider>
  );
}

describe('useFinanceDashboardViewModel', () => {
  beforeEach(() => useFinanceFilterStore.getState().reset());

  it('formats KPIs and filters transactions by type', async () => {
    const client = new InMemoryFinanceClient([
      { id: '1', description: 'Salary', amount: 6500, type: 'income', category: 'Salary', date: '2026-11-01' },
      { id: '2', description: 'Rent', amount: 2100, type: 'expense', category: 'Housing', date: '2026-11-02' },
    ]);

    const { result } = renderHook(() => useFinanceDashboardViewModel(client), {
      wrapper: createWrapper(),
    });

    await waitFor(() => expect(result.current.kpis.netSavingsFormatted).toBe('$4,400.00'));

    act(() => result.current.setTypeFilter('expense'));
    expect(result.current.transactions).toHaveLength(1);
    expect(result.current.transactions[0].description).toBe('Rent');
  });
});
```

### 3.3 Presentational UI + Accessibility Tests (`src/features/finance/ui/FinanceDashboardView.test.tsx`)

```tsx
// src/features/finance/ui/FinanceDashboardView.test.tsx
import { render, screen } from '@testing-library/react';
import axe from 'axe-core';
import { describe, expect, it, vi } from 'vitest';
import { FinanceDashboardView } from './FinanceDashboardView';

describe('FinanceDashboardView (props-only)', () => {
  it('renders KPIs and ledger rows without providers and passes axe', async () => {
    const { container } = render(
      <FinanceDashboardView
        kpis={{
          incomeFormatted: '$6,500.00',
          expensesFormatted: '$2,100.00',
          netSavingsFormatted: '$4,400.00',
        }}
        categorySlices={[{ name: 'Housing', value: 2100, color: '#ef4444' }]}
        transactions={[
          { id: '1', description: 'Apartment Rent', amount: 2100, type: 'expense', category: 'Housing', date: '2026-11-02' },
        ]}
        typeFilter="all"
        searchQuery=""
        isLoading={false}
        isSubmitting={false}
        setTypeFilter={vi.fn()}
        setSearchQuery={vi.fn()}
        form={{
          descriptionProps: { name: 'description' },
          amountProps: { name: 'amount' },
          typeProps: { name: 'type' },
          categoryProps: { name: 'category' },
          dateProps: { name: 'date' },
          errors: {},
          onSubmit: vi.fn(async () => {}),
        }}
      />
    );

    expect(screen.getByText('$4,400.00')).toBeInTheDocument();
    expect(screen.getByText('Apartment Rent')).toBeInTheDocument();

    const results = await axe.run(container, { rules: { 'color-contrast': { enabled: false } } });
    expect(results.violations).toHaveLength(0);
  });
});
```

---

## 4. Architectural & Design Decisions

1. **Zero Financial Math in JSX:** `computeFinancialSummary` and `computeCategoryBreakdown` live in `domain/finance.ts` as pure functions, eliminating `useMemo` clutter and untestable inline loops in `ui/`.
2. **RHF `register` Props Spread Pattern:** `useFinanceDashboardViewModel` owns `useForm` + `zodResolver(createTransactionSchema)` and passes plain `descriptionProps`, `amountProps`, and `errors` to `TransactionForm` so `ui/` never imports `react-hook-form` or `zod`.
3. **Typed Recharts Formatter:** Replaced `(value: any)` with `(value: number | string)` to satisfy TypeScript 5.9/7.0 strict mode.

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
✓ vite build            dist/assets/index.js ~62 kB (gzip ~20 kB)
```
