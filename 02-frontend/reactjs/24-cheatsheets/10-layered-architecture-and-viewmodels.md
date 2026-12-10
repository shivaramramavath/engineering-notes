# Layered Architecture & ViewModels Cheatsheet

> **Version baseline:** `RR_ARCHITECTURE_RULES.md` | ESLint 10 Flat Config | `dependency-cruiser` | **Layer:** Full 6-layer system (`ui`, `model`, `state`, `api`, `domain`, `shared`)

---

## 1. Feature-Based 6-Layer Directory Layout

```text
src/
├── shared/
│   ├── ui/            # Design-system primitives (Button, Input, Dialog) — UI only
│   ├── dom-hooks/     # Neutral browser-API hooks (useInView, useResizeObserver)
│   └── utils/         # Pure generic helpers (cn, invariant, formatters)
└── features/
    └── <feature>/
        ├── domain/    # Pure TypeScript: types, Zod schemas, business rules, mappers (NO React)
        ├── api/       # ApiClient interface, HTTP & fake/MSW adapters, queryKey factories, queryOptions
        ├── state/     # Client-only state: Zustand stores, URL state (nuqs)
        ├── model/     # View-model hooks (use*ViewModel) + thin container components
        └── ui/        # Presentational components ONLY (props in, events out)
```

---

## 2. Layer Responsibilities & Forbidden Imports

```text
ui     ──▶ shared (only)
model  ──▶ state, api, domain, shared
state  ──▶ domain, shared/utils
api    ──▶ domain, shared/utils
domain ──▶ (nothing — pure TS)
```

| Layer | Allowed | Forbidden (MUST NOT import) |
| :--- | :--- | :--- |
| **`ui/`** | JSX, Tailwind, ARIA, `motion/react`, purely-visual local state (`isOpen`), `shared/ui`, `shared/dom-hooks` | `api/`, `state/`, `model/`, `domain/` rules, `useQuery`, `useMutation`, Zustand, `useForm`, `useNavigate`, `fetch`, `localStorage` |
| **`model/`** | `use*ViewModel(deps)` hooks, thin containers, RHF, TanStack Query, Zustand selectors, router hooks | Direct JSX markup (except 3-line container wrapper), raw `fetch` bypassing `api/` |
| **`state/`** | Client UI/session/wizard Zustand stores, `nuqs` URL params | Server data caches (never mirror TanStack Query), `ui/`, `model/` |
| **`api/`** | `ApiClient` interfaces, HTTP & fake/MSW adapters, `queryOptions`, mutation fns | `ui/`, `state/`, `model/`, React components |
| **`domain/`** | Pure TS types, Zod schemas, calculators, DTO -> ViewModel mappers | `react`, `react-dom`, `window`, `document`, `api/`, `state/`, `model/`, `ui/` |
| **`shared/`** | Design-system primitives, neutral DOM hooks, pure utils | Any `features/*` module |

---

## 3. Dependency Inversion: `ApiClient` & `Storage` Interfaces

Never import concrete singletons (`fetch`, `localStorage`) inside `ui/` or hardcode them inside `model/`. Define interfaces in `api/` or `shared/` and inject them:

```ts
// features/tasks/api/taskApi.ts
import type { Task } from '../domain/task';

export interface TaskApiClient {
  listTasks(signal?: AbortSignal): Promise<Task[]>;
  toggleTask(id: string): Promise<Task>;
}

// features/tasks/api/fakeTaskApi.ts (used in Storybook, tests, offline dev)
export function createFakeTaskApi(seed: Task[] = []): TaskApiClient {
  let items = [...seed];
  return {
    async listTasks() {
      return [...items];
    },
    async toggleTask(id) {
      items = items.map((t) => (t.id === id ? { ...t, completed: !t.completed } : t));
      const updated = items.find((t) => t.id === id);
      if (!updated) throw new Error(`Task ${id} not found`);
      return updated;
    },
  };
}
```

---

## 4. View-Model Hook + Thin Container Pattern

### Before (Fat Component — Violates Boundaries)
```tsx
// BAD: ui/TaskPage.tsx mixes fetch, query, router, and JSX
export function BadTaskPage() {
  const { projectId } = useParams();
  const { data } = useQuery({ queryKey: ['tasks', projectId], queryFn: () => fetch(`/api/${projectId}`).then(r => r.json()) });
  return <ul>{data?.map((t: any) => <li key={t.id}>{t.title}</li>)}</ul>;
}
```

### After (Layered `model/` + Pure `ui/`)
```tsx
// model/useTasksViewModel.ts
export function useTasksViewModel(deps: { client: TaskApiClient; projectId: string }) {
  const query = useQuery({ queryKey: ['tasks', deps.projectId], queryFn: ({ signal }) => deps.client.listTasks(signal) });
  return {
    tasks: query.data ?? [],
    isLoading: query.isPending,
    errorMessage: query.error ? 'Failed to load tasks' : null,
  };
}

// model/TasksContainer.tsx (thin 4-line container)
export function TasksContainer({ client }: { client: TaskApiClient }) {
  const { projectId = 'default' } = useParams();
  const vm = useTasksViewModel({ client, projectId });
  return <TasksView {...vm} />;
}

// ui/TasksView.tsx (100% pure — props in, events out)
export function TasksView({ tasks, isLoading, errorMessage }: TasksViewProps) {
  if (isLoading) return <p>Loading...</p>;
  if (errorMessage) return <p role="alert">{errorMessage}</p>;
  return <ul>{tasks.map((t) => <li key={t.id}>{t.title}</li>)}</ul>;
}
```

---

## 5. Automated Enforcement (ESLint 10 + `dependency-cruiser`)

### ESLint 10 Flat Config (`eslint.config.js`)
```js
export default [
  {
    files: ['src/**/ui/**/*.{ts,tsx}'],
    rules: {
      'no-restricted-imports': ['error', {
        patterns: ['**/api/**', '**/state/**', '**/model/**', '**/domain/**'],
        paths: [
          { name: '@tanstack/react-query', message: 'ui/ must not call TanStack Query.' },
          { name: 'zustand', message: 'ui/ must not import Zustand.' },
          { name: 'react-hook-form', message: 'ui/ must not import React Hook Form.' },
          { name: 'react-router', message: 'ui/ must not import Router hooks.' },
        ],
      }],
    },
  },
  {
    files: ['src/**/domain/**/*.ts'],
    rules: {
      'no-restricted-imports': ['error', {
        paths: ['react', 'react-dom'],
        patterns: ['**/api/**', '**/state/**', '**/model/**', '**/ui/**'],
      }],
    },
  },
];
```

### `.dependency-cruiser.cjs`
```js
module.exports = {
  forbidden: [
    { name: 'ui-no-logic-layers', from: { path: '/ui/' }, to: { path: '/(model|state|api|domain)/' } },
    { name: 'domain-pure-ts', from: { path: '/domain/' }, to: { path: '(react|react-dom|/ui/|/model/|/state/|/api/)' } },
  ],
};
```

> **Negative Test Requirement:** Always verify your rules catch a deliberate violation (e.g., `ui/BadCard.tsx` importing `useQuery`) failing both `eslint` and `depcruise`.

---

## 6. Pragmatic Escape Hatches

- **RHF `register` spreading:** `model/` calls `useForm()`, spreads `{ ...register('email') }` into `emailProps`, and `ui/` renders `<input {...emailProps} />` with zero `react-hook-form` import.
- **Controlled inputs:** `useController` lives in a `model/` field adapter passing `{ value, onChange, error }` to `ui/` `<Select>`.
- **Deep list-item perf:** Only if React Profiler proves a bottleneck, wrap a specific list-item slot with a dedicated container—document the profiler evidence.

---

**Navigation:** [← Previous: Testing (Vitest + RTL)](./09-testing.md) | [Module Index](./README.md) | [Next: Browser APIs & Motion →](./11-browser-apis-and-motion.md)
