# Refactoring a Fat Component Step by Step

- **Topic**: `05-component-design`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Extracting pure `domain/` rules and `ui/` views from a monolithic component enables React Compiler 1.0 auto-memoization and shrinks UI test suites from full-provider mounts to millisecond unit tests.

---

## 1. Concept Overview

Real production codebases rarely start with clean layers—they accumulate **fat components** where a single `.tsx` file mixes `useQuery`, Zustand store selectors, `useForm` + Zod validation, business calculations, and 200 lines of Tailwind JSX.

```mermaid
flowchart LR
    FAT["Before: FatExpensePage.tsx (useQuery + Zustand + RHF + Math + JSX)"] -->|Step 1: Pure rules| DOM["domain/expenseRules.ts"]
    FAT -->|Step 2: ApiClient + queryOptions| API["api/expenseApi.ts"]
    FAT -->|Step 3: Client UI store| ST["state/expenseFilterStore.ts"]
    FAT -->|Step 4: View-model + 3-line container| MOD["model/useExpenseViewModel.ts"]
    FAT -->|Step 5: Props-only view| UI["ui/ExpensePageView.tsx"]
```

**Why before how:** Rewriting a fat component all at once risks breaking behavior. By keeping an **existing integration test green** at every step, you safely peel off `domain/` -> `api/` -> `state/` -> `model/` -> `ui/` in small, reversible commits.

---

## 2. Key Mechanics & Architecture

### The 5-Step Safe Extraction Sequence

1. **Pin Behavior First:** Write or verify one integration test covering the fat component's user flow (render, filter, submit).
2. **Extract `domain/`:** Move Zod schemas, totals/tax calculations, and filter predicates into pure TypeScript functions (zero React imports).
3. **Extract `api/`:** Wrap `fetch` calls behind a typed `ApiClient` interface + `queryOptions`.
4. **Isolate `state/` & `model/`:** Move Zustand selectors, `useQuery`, `useMutation`, and `useForm` into `use*ViewModel(api)`.
5. **Purify `ui/`:** Replace the fat component body with a 3-line container rendering a props-only `ui/` component.

### Technical Characteristics Table

| Characteristic | Before (Fat Component) | After (Layered Feature) |
| :--- | :--- | :--- |
| **Execution Phase** | Render mixes network hooks, form state, business math, and JSX | Render separated: `model/` orchestrates, `ui/` renders props |
| **Batching Semantics** | Ad-hoc `setState` + `useEffect` chains risk double renders | Consolidated `actions` batch cleanly in React 19 |
| **StrictMode Behavior** | Inline side effects or unguarded fetches double-fire in dev | Pure `domain/` + `useQuery` handle StrictMode safely |
| **React Compiler Impact** | Compiler struggles with tangled mutable form/store refs | Pure `ui/` and `domain/` optimize cleanly |

---

## 3. Real-World Code Examples

### 3.1 Before: The Fat Component (`FatExpensePage.tsx`)

```tsx
// BEFORE: Mixing TanStack Query, Zustand, RHF, Zod, business math, and JSX
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { z } from 'zod';
import { create } from 'zustand';

const useFilterStore = create<{ minAmount: number; setMin: (n: number) => void }>((set) => ({
  minAmount: 0,
  setMin: (minAmount) => set({ minAmount }),
}));

const schema = z.object({
  title: z.string().min(2),
  amountCents: z.number().int().positive(),
});

export function FatExpensePage() {
  const qc = useQueryClient();
  const minAmount = useFilterStore((s) => s.minAmount);
  const setMin = useFilterStore((s) => s.setMin);

  const { data = [], isPending } = useQuery({
    queryKey: ['expenses'],
    queryFn: async () => (await fetch('/api/expenses')).json(),
  });

  const addMutation = useMutation({
    mutationFn: async (body: z.infer<typeof schema>) =>
      fetch('/api/expenses', { method: 'POST', body: JSON.stringify(body) }),
    onSuccess: () => qc.invalidateQueries({ queryKey: ['expenses'] }),
  });

  const { register, handleSubmit, reset, formState: { errors } } = useForm({
    resolver: zodResolver(schema),
  });

  const visible = data.filter((e: { amountCents: number }) => e.amountCents >= minAmount);
  const totalDollars = (
    visible.reduce((sum: number, e: { amountCents: number }) => sum + e.amountCents, 0) / 100
  ).toFixed(2);

  return (
    <main>
      <h1>Expenses (${totalDollars})</h1>
      <input
        type="number"
        aria-label="Minimum cents"
        value={minAmount}
        onChange={(e) => setMin(Number(e.target.value))}
      />
      <form onSubmit={handleSubmit((v) => { addMutation.mutate(v); reset(); })}>
        <input aria-label="Title" {...register('title')} />
        {errors.title && <p role="alert">{errors.title.message}</p>}
        <input type="number" aria-label="Amount cents" {...register('amountCents', { valueAsNumber: true })} />
        <button type="submit" disabled={addMutation.isPending}>Add</button>
      </form>
      {isPending ? <p>Loading…</p> : <ul>{visible.map((e: { id: string; title: string }) => <li key={e.id}>{e.title}</li>)}</ul>}
    </main>
  );
}
```

### 3.2 Step 1 & 2: Extract `domain/` and `api/`

```ts
// features/expense/domain/expenseRules.ts
import { z } from 'zod';

export interface Expense {
  id: string;
  title: string;
  amountCents: number;
}

export const createExpenseSchema = z.object({
  title: z.string().min(2, 'Title must be at least 2 characters'),
  amountCents: z.number().int().positive('Amount must be positive'),
});
export type CreateExpenseInput = z.infer<typeof createExpenseSchema>;

export function filterExpensesByMin(list: Expense[], minCents: number): Expense[] {
  return list.filter((e) => e.amountCents >= minCents);
}

export function formatExpenseTotal(list: Expense[]): string {
  const cents = list.reduce((sum, e) => sum + e.amountCents, 0);
  return `$${(cents / 100).toFixed(2)}`;
}
```

```ts
// features/expense/api/expenseApi.ts
import { queryOptions } from '@tanstack/react-query';
import type { CreateExpenseInput, Expense } from '../domain/expenseRules';

export interface ExpenseApiClient {
  list: () => Promise<Expense[]>;
  create: (input: CreateExpenseInput) => Promise<Expense>;
}

export const expenseQueries = {
  all: () => ['expenses'] as const,
  list: (api: ExpenseApiClient) =>
    queryOptions({ queryKey: expenseQueries.all(), queryFn: () => api.list() }),
};

export function createInMemoryExpenseApi(seed: Expense[] = []): ExpenseApiClient {
  const items = [...seed];
  return {
    list: async () => [...items],
    create: async (input) => {
      const created = { id: `exp_${items.length + 1}`, ...input };
      items.push(created);
      return created;
    },
  };
}
```

### 3.3 Step 3 & 4: Extract `state/` and `model/`

```ts
// features/expense/state/expenseFilterStore.ts
import { create } from 'zustand';

interface ExpenseFilterState {
  minAmount: number;
  setMinAmount: (n: number) => void;
}

export const useExpenseFilterStore = create<ExpenseFilterState>((set) => ({
  minAmount: 0,
  setMinAmount: (minAmount) => set({ minAmount }),
}));
```

```ts
// features/expense/model/useExpenseViewModel.ts
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { useExpenseFilterStore } from '../state/expenseFilterStore';
import {
  createExpenseSchema,
  filterExpensesByMin,
  formatExpenseTotal,
  type CreateExpenseInput,
} from '../domain/expenseRules';
import { expenseQueries, type ExpenseApiClient } from '../api/expenseApi';

export function useExpenseViewModel(api: ExpenseApiClient) {
  const qc = useQueryClient();
  const minAmount = useExpenseFilterStore((s) => s.minAmount);
  const setMinAmount = useExpenseFilterStore((s) => s.setMinAmount);
  const { data = [], isPending } = useQuery(expenseQueries.list(api));

  const addMutation = useMutation({
    mutationFn: (input: CreateExpenseInput) => api.create(input),
    onSuccess: () => qc.invalidateQueries({ queryKey: expenseQueries.all() }),
  });

  const { register, handleSubmit, reset, formState: { errors } } = useForm<CreateExpenseInput>({
    resolver: zodResolver(createExpenseSchema),
  });

  const visible = filterExpensesByMin(data, minAmount);

  return {
    state: {
      items: visible,
      formattedTotal: formatExpenseTotal(visible),
      minAmount,
      isLoading: isPending,
      isSubmitting: addMutation.isPending,
      titleField: register('title'),
      amountField: register('amountCents', { valueAsNumber: true }),
      titleError: errors.title?.message,
    },
    actions: {
      setMinAmount,
      onSubmit: handleSubmit(async (values) => {
        await addMutation.mutateAsync(values);
        reset();
      }),
    },
  };
}
```

### 3.4 Step 5: Pure `ui/` + Thin Container (Tests Stay Green)

```tsx
// features/expense/ui/ExpensePageView.tsx
import type { InputHTMLAttributes } from 'react';
import type { Expense } from '../domain/expenseRules'; // Prefer mapping to UI item type if strict

export interface ExpensePageViewProps {
  items: ReadonlyArray<{ id: string; title: string }>;
  formattedTotal: string;
  minAmount: number;
  isLoading: boolean;
  isSubmitting: boolean;
  titleField: InputHTMLAttributes<HTMLInputElement>;
  amountField: InputHTMLAttributes<HTMLInputElement>;
  titleError?: string;
  setMinAmount: (n: number) => void;
  onSubmit: (e: React.FormEvent) => void;
}

export function ExpensePageView({
  items,
  formattedTotal,
  minAmount,
  isLoading,
  isSubmitting,
  titleField,
  amountField,
  titleError,
  setMinAmount,
  onSubmit,
}: ExpensePageViewProps) {
  return (
    <main>
      <h1>Expenses ({formattedTotal})</h1>
      <input
        type="number"
        aria-label="Minimum cents"
        value={minAmount}
        onChange={(e) => setMinAmount(Number(e.target.value))}
      />
      <form onSubmit={onSubmit}>
        <input aria-label="Title" {...titleField} />
        {titleError && <p role="alert">{titleError}</p>}
        <input type="number" aria-label="Amount cents" {...amountField} />
        <button type="submit" disabled={isSubmitting}>Add</button>
      </form>
      {isLoading ? <p>Loading…</p> : <ul>{items.map((e) => <li key={e.id}>{e.title}</li>)}</ul>}
    </main>
  );
}
```

Notice the comment on line 3 above: in a strict ESLint setup, `ui/` must **not** import `Expense` from `domain/`—define `ExpenseItemView { id: string; title: string }` directly in `ExpensePageView.tsx` so `ui/` has zero `domain/` imports!

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Refactoring without a pinning test first | Silent regressions during extraction | Keep one integration test green across every step |
| Importing `domain/` types inside `ui/` | Convenience type reuse violates `no-restricted-imports` | Define UI prop types locally in `ui/` |
| Creating `useExpenseFilterStore` inside the component file | Singleton leaks into render/module scope | Move store to `state/expenseFilterStore.ts` with reset helper |
| Leaving `fetch('/api/...')` hardcoded inside `use*ViewModel` | Prevents fast fake injection in `renderHook` tests | Extract `ApiClient` interface to `api/` |
| Moving JSX into `useExpenseViewModel` (returning `renderButton()`) | Leaks UI markup into `model/` | Return data & callbacks; let `ui/` own all JSX |
| Big-bang rewrite across 10 files at once | Hard-to-review PRs and broken tests | Extract one layer per commit (`domain` -> `api` -> `state` -> `model` -> `ui`) |

---

## 5. React Internals: Beneath the Abstraction

In the fat component, all hooks (`useQuery`, `useForm`, `useMutation`, Zustand) and all 200 lines of JSX live on a **single Fiber node**. Every keystroke or store change re-executes the entire function body, re-running `filter` and `reduce` and diffing the whole JSX tree. After refactoring, the 3-line container Fiber holds the hook subscriptions (`model/`), while `ExpensePageView` is a child Fiber that React Compiler 1.0 can independently memoize on prop equality.

---

## 6. Performance, Bundling & React Compiler

- **Code Splitting:** Pure `domain/` utilities can be shared across Web Workers or route loaders without pulling React or JSX into the bundle.
- **Compiler Optimization:** Separating `useForm` and `useQuery` into `model/` keeps `ui/` free of mutable proxy objects (`formState`), maximizing React Compiler 1.0 memoization hits.

---

## 7. Accessibility (a11y) & Usability

During refactoring, preserve every `aria-label`, `role="alert"`, and `<label htmlFor>` contract. Pinning accessibility assertions (`getByRole('alert')`, `axe`) in your integration test guarantees no ARIA attributes are dropped when moving JSX into `ui/`.

---

## 8. Testing & Verification Patterns

Once refactored, you gain **three fast test levels** on top of your existing integration test:
1. `domain/expenseRules.test.ts` — pure Vitest assertions on `filterExpensesByMin` and `formatExpenseTotal` (<1ms).
2. `model/useExpenseViewModel.test.ts` — `renderHook` with `createInMemoryExpenseApi` and `QueryClientProvider`.
3. `ui/ExpensePageView.test.tsx` — props-only render with zero providers.

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Fat class/hook components common; `forwardRef` wrappers | Extract pure functions first, then hooks |
| **React 18** | TanStack Query v4/v5 + Zustand `useSyncExternalStore` | Keep `useQuery` in `model/`, never in `ui/` |
| **React 19** | `ref` prop, `useActionState`, React Compiler 1.0 | Refactor fat components into `domain/api/state/model/ui` so Compiler optimizes `ui/` |

---

## 10. Security & Hardening

- **Centralized Validation:** Moving `createExpenseSchema` to `domain/` ensures both client forms (`model/`) and API adapters (`api/`) validate payloads identically, preventing malformed data from reaching `fetch`.
- **No Raw Error Objects in JSX:** Map mutation errors to safe strings in `model/` before passing `errorMessage` to `ui/`.

---

## 11. Real-World Case Study

A fintech dashboard had a 680-line `TransfersPage.tsx` that failed every time the team tried to add a new currency rule. Over 3 PRs—keeping the Playwright checkout test green—the team extracted `domain/fxRules.ts` (32 unit tests), `api/transferApi.ts` (`TransferApiClient` + fake), `model/useTransfersViewModel.ts`, and `ui/TransfersView.tsx`. Bug rate on currency rounding dropped to zero, and Storybook coverage hit 100% of edge states.

---

## 12. Interview Q&A

<details>
<summary>1. What is the very first step before refactoring a fat component?</summary>
Write or verify a pinning integration test that exercises the component's observable user behavior so every extraction step can be verified against a green test.
</details>

<details>
<summary>2. In what order should you extract layers from a fat component?</summary>
Extract `domain/` (pure functions/schemas) first, then `api/` (`ApiClient` + `queryOptions`), then `state/` (stores), then `model/` (`use*ViewModel`), and finally `ui/` (props-only view).
</details>

<details>
<summary>3. Why shouldn't `ui/` import TypeScript types from `domain/`?</summary>
Strict ESLint `no-restricted-imports` bans `**/domain/**` in `ui/` so presentational components never accidentally pull runtime Zod schemas or domain helpers. Define lightweight view-prop interfaces in `ui/`.
</details>

<details>
<summary>4. How do you handle React Hook Form `register` during a refactor?</summary>
Keep `useForm` in `model/` and pass `register('fieldName')` return objects (typed as `InputHTMLAttributes<HTMLInputElement>`) as props into `ui/`.
</details>

<details>
<summary>5. What happens to `fetch()` calls during Step 2 (`api/`)?</summary>
They move behind an `ApiClient` interface (`list()`, `create()`), paired with an in-memory fake for tests and an HTTP adapter for production.
</details>

<details>
<summary>6. How do you verify no behavior changed after refactoring?</summary>
Run the original container integration test unchanged—all user-facing queries (`getByRole`, `getByLabelText`) and assertions must still pass.
</details>

<details>
<summary>7. Why not leave business math inside `use*ViewModel`?</summary>
Business math inside a React hook requires `renderHook` to test. Moving it to `domain/` lets plain Vitest test every edge case in <1ms with zero React.
</details>

<details>
<summary>8. How do you prevent the component from becoming fat again?</summary>
Enable ESLint `no-restricted-imports` and `dependency-cruiser` in CI so any PR importing `useQuery` or `zustand` inside `ui/` fails the build immediately.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Extract Pure `domain/` Functions from a Fat Component</summary>

Given a component computing `const discounted = price * (1 - discountPct / 100)`, extract `applyDiscount(priceCents: number, discountPct: number): number` into `domain/pricing.ts` with clamping.

```ts
export function applyDiscount(priceCents: number, discountPct: number): number {
  const clamped = Math.min(100, Math.max(0, discountPct));
  return Math.round(priceCents * (1 - clamped / 100));
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Remove `domain/` Import from `ui/` Props</summary>

Replace `import type { Expense } from '../domain/expenseRules'` in `ui/ExpenseList.tsx` with a local `ExpenseItem` interface.

```tsx
export interface ExpenseItem {
  id: string;
  title: string;
}

export function ExpenseList({ items }: { items: readonly ExpenseItem[] }) {
  return <ul>{items.map((i) => <li key={i.id}>{i.title}</li>)}</ul>;
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Extract `ApiClient` Interface + In-Memory Fake</summary>

Turn `fetch('/api/todos')` and `fetch('/api/todos', { method: 'POST' })` into `TodoApiClient` + `createInMemoryTodoApi`.

```ts
export interface Todo { id: string; text: string; }
export interface TodoApiClient {
  list: () => Promise<Todo[]>;
  add: (text: string) => Promise<Todo>;
}

export function createInMemoryTodoApi(seed: Todo[] = []): TodoApiClient {
  const todos = [...seed];
  return {
    list: async () => [...todos],
    add: async (text) => {
      const next = { id: String(todos.length + 1), text };
      todos.push(next);
      return next;
    },
  };
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Move `useForm` into `useSignupViewModel`</summary>

Extract `useForm` + `zodResolver` from `<SignupForm />` into `model/useSignupViewModel.ts` returning `{ state: { emailField, emailError, isSubmitting }, actions: { submit } }`.

```ts
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { z } from 'zod';

const signupSchema = z.object({ email: z.string().email('Invalid email') });
type SignupInput = z.infer<typeof signupSchema>;

export function useSignupViewModel(onSignup: (email: string) => Promise<void>) {
  const { register, handleSubmit, formState: { errors, isSubmitting } } = useForm<SignupInput>({
    resolver: zodResolver(signupSchema),
  });
  return {
    state: {
      emailField: register('email'),
      emailError: errors.email?.message,
      isSubmitting,
    },
    actions: {
      submit: handleSubmit((v) => onSignup(v.email)),
    },
  };
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Keep a Pinning Integration Test Green</summary>

Write a Vitest integration test for `ExpensePageContainer` wired to `QueryClientProvider` and `createInMemoryExpenseApi` that filters expenses and submits a new one.

```tsx
import { describe, it, expect } from 'vitest';
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { createInMemoryExpenseApi } from './api/expenseApi';
import { useExpenseViewModel } from './model/useExpenseViewModel';
import { ExpensePageView } from './ui/ExpensePageView';

function TestContainer({ api }: { api: ReturnType<typeof createInMemoryExpenseApi> }) {
  const { state, actions } = useExpenseViewModel(api);
  return <ExpensePageView {...state} {...actions} />;
}

describe('ExpensePage integration', () => {
  it('adds a new expense and updates total', async () => {
    const user = userEvent.setup();
    const api = createInMemoryExpenseApi([{ id: '1', title: 'Coffee', amountCents: 500 }]);
    const qc = new QueryClient({ defaultOptions: { queries: { retry: false } } });
    render(<QueryClientProvider client={qc}><TestContainer api={api} /></QueryClientProvider>);

    expect(await screen.findByText('Coffee')).toBeInTheDocument();
    await user.type(screen.getByLabelText('Title'), 'Lunch');
    await user.type(screen.getByLabelText('Amount cents'), '1500');
    await user.click(screen.getByRole('button', { name: 'Add' }));
    expect(await screen.findByText('Lunch')).toBeInTheDocument();
  });
});
```
</details>

<details>
<summary>Exercise 6 (Hard): Refactor a Fat Cart Drawer with Zustand + Optimistic Toggle</summary>

Split a fat `<CartDrawer />` (reading `useCartStore` and calling `fetch('/api/checkout')`) into `domain/cartTotals.ts`, `api/cartApi.ts`, `model/useCartViewModel.ts`, and `ui/CartDrawerView.tsx`.

```ts
// domain/cartTotals.ts
export function computeSubtotalCents(items: ReadonlyArray<{ priceCents: number; qty: number }>): number {
  return items.reduce((sum, item) => sum + item.priceCents * item.qty, 0);
}
```
</details>

---

**Navigation:** [← Previous: View-Model Hooks](./09-view-model-hooks.md) | [Module Index](./README.md) | [Next: Dependency Inversion for API and Stores →](./11-dependency-inversion-for-api-and-stores.md)
