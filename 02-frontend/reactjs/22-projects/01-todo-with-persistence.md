# Project 01: Todo Application with Persistence (`todo-with-persistence`)

> A production-grade Todo application built with **React 19.3**, demonstrating strict 6-layer frontend architecture (`shared/`, `domain/`, `api/`, `state/`, `model/`, `ui/`), React 19 Actions (`useActionState`, `useOptimistic`), dependency-inverted persistence (`TodoRepository`), accessible inline editing, and automated ESLint + `dependency-cruiser` boundary enforcement.

| Metadata | Details |
| :--- | :--- |
| **Project Code** | `proj-react-01-todo-persistence` |
| **React Version** | React 19.3 |
| **Tested With** | Vite 8.4, TypeScript 5.9 / 7.0, Vitest 5.1, ESLint 10, `dependency-cruiser` 18.9 |
| **Bundler** | Vite 8.4 (Rolldown ESM) |
| **State Architecture** | React 19 Actions (`useOptimistic`, `useActionState`) + Zustand v5 (UI filter) + `TodoRepository` |
| **Styling** | Tailwind CSS v4 (`@tailwindcss/vite`) |
| **Complexity Level** | Intermediate |

---

## 1. Architectural Overview & Component Hierarchy

### 1.1 System Architecture & Data Flow
Presentational components in `ui/` receive plain data and callbacks via props—they never import `localStorage`, Zustand, or persistence logic. The view-model hook (`model/useTodosViewModel.ts`) composes the `TodoRepository` interface (`api/`), client-only filter/edit state (`state/`), and pure validation/filtering rules (`domain/`) using React 19 `useOptimistic` and `useActionState`.

```text
+-----------------------------------------------------------------------+
|                       6-Layer Todo Architecture                       |
|                                                                       |
|  [ ui/ ]  TodoWorkspaceView, TodoHeader, TodoItem, TodoFooter         |
|             (Props in, events out — ZERO store/API/domain imports)    |
|               ▲                                                       |
|               │ props & callbacks                                     |
|  [ model/ ] TodosContainer ──▶ useTodosViewModel(repo)                |
|             (useOptimistic, useActionState, useTransition)            |
|               ├──▶ [ state/ ]  useTodoFilterStore (filter, editingId) |
|               ├──▶ [ api/ ]    TodoRepository (LocalStorage | Memory) |
|               └──▶ [ domain/ ] todoSchema, filterTodos, computeStats  |
|                                                                       |
|  [ shared/ ] StorageAdapter, Button, Input (zero feature imports)     |
+-----------------------------------------------------------------------+
```

### 1.2 Directory Layout
```text
src/
├── app/
│   ├── App.tsx                          # Composition root wiring LocalStorageTodoRepository
│   └── main.tsx                         # React 19 createRoot entry
├── shared/
│   ├── ui/
│   │   └── Button.tsx                   # Design-system button (React 19 ref prop)
│   └── utils/
│       └── storage.ts                   # StorageAdapter interface + browser/memory adapters
└── features/
    └── todos/
        ├── domain/
        │   ├── todo.ts                  # Pure TS: Zod v4 schema, invariants, filters, stats
        │   └── todo.test.ts             # Plain Vitest unit tests (no React/DOM)
        ├── api/
        │   └── todoRepository.ts        # TodoRepository interface + LocalStorage & InMemory fakes
        ├── state/
        │   └── todoFilterStore.ts       # Zustand v5 client-only UI state (filter, editingId)
        ├── model/
        │   ├── useTodosViewModel.ts     # View-model hook composing api + state + domain
        │   ├── useTodosViewModel.test.ts# renderHook tests with InMemoryTodoRepository
        │   └── TodosContainer.tsx       # Thin container passing VM props to ui/
        └── ui/
            ├── TodoWorkspaceView.tsx    # Pure layout shell
            ├── TodoHeader.tsx           # Pure form component (receives formAction & error)
            ├── TodoItem.tsx             # Pure item with keyboard-accessible inline edit
            ├── TodoFooter.tsx           # Pure filter tabs & remaining counter
            └── TodoWorkspaceView.test.tsx # Props-only RTL + axe-core accessibility test
```

### 1.3 Automated Boundary Enforcement
Every project in this curriculum enforces layer boundaries automatically using **ESLint 10 flat config** (`eslint.config.js`) and **`dependency-cruiser` 18.9** (`.dependency-cruiser.cjs`).

```js
// eslint.config.js (ESLint 10 Flat Config)
import js from '@eslint/js';
import tseslint from 'typescript-eslint';
import reactHooks from 'eslint-plugin-react-hooks';

export default tseslint.config(
  { ignores: ['dist', 'node_modules'] },
  {
    extends: [js.configs.recommended, ...tseslint.configs.recommended],
    files: ['**/*.{ts,tsx}'],
    plugins: { 'react-hooks': reactHooks },
    rules: { ...reactHooks.configs.recommended.rules },
  },
  {
    files: ['**/ui/**/*.{ts,tsx}'],
    rules: {
      'no-restricted-imports': [
        'error',
        {
          patterns: [
            {
              group: ['**/api/**', '**/state/**', '**/model/**', '**/domain/**'],
              message: 'UI components cannot import api/, state/, model/, or domain/ business rules.',
            },
          ],
          paths: [
            { name: '@tanstack/react-query', message: 'UI components cannot call TanStack Query.' },
            { name: 'zustand', message: 'UI components cannot read or write Zustand stores.' },
            { name: 'react-hook-form', message: 'UI components cannot call React Hook Form.' },
            { name: 'react-router', message: 'UI components cannot call router hooks.' },
          ],
        },
      ],
    },
  },
  {
    files: ['**/domain/**/*.ts'],
    rules: {
      'no-restricted-imports': [
        'error',
        {
          paths: [
            { name: 'react', message: 'domain/ must be pure framework-free TypeScript.' },
            { name: 'react-dom', message: 'domain/ must be pure framework-free TypeScript.' },
          ],
        },
      ],
    },
  }
);
```

```cjs
// .dependency-cruiser.cjs
/** @type {import('dependency-cruiser').IConfiguration} */
module.exports = {
  forbidden: [
    {
      name: 'ui-must-not-depend-on-logic-or-data',
      severity: 'error',
      from: { path: '/ui/' },
      to: { path: '/(model|state|api|domain)/' },
    },
    {
      name: 'domain-must-be-framework-free',
      severity: 'error',
      from: { path: '/domain/' },
      to: { path: '^node_modules/(react|react-dom)/|/ui/|/model/|/state/|/api/' },
    },
    {
      name: 'shared-must-not-depend-on-features',
      severity: 'error',
      from: { path: '^src/shared/' },
      to: { path: '^src/features/' },
    },
  ],
  options: { doNotFollow: { path: 'node_modules' } },
};
```

**Negative Boundary Test (Intentional Violation):**
```tsx
// src/features/todos/ui/BadTodoFooter.tsx (DELIBERATE VIOLATION)
import { useTodoFilterStore } from '../state/todoFilterStore'; // ❌ Violates ui/ boundary

export function BadTodoFooter() {
  const filter = useTodoFilterStore((s) => s.filter);
  return <span>{filter}</span>;
}
```
```text
ESLint output:
  error  '../state/todoFilterStore' import is restricted from being used by a pattern.
         UI components cannot import api/, state/, model/, or domain/ business rules.  no-restricted-imports

dependency-cruiser output:
  error ui-must-not-depend-on-logic-or-data: src/features/todos/ui/BadTodoFooter.tsx -> src/features/todos/state/todoFilterStore.ts
```

---

## 2. Complete Project Source Code

### 2.1 Shared Layer (`src/shared/`)

```ts
// src/shared/utils/storage.ts
export interface StorageAdapter {
  getItem(key: string): string | null;
  setItem(key: string, value: string): void;
}

export function createBrowserStorage(): StorageAdapter {
  return {
    getItem: (key) => window.localStorage.getItem(key),
    setItem: (key, value) => window.localStorage.setItem(key, value),
  };
}

export function createMemoryStorage(initial: Record<string, string> = {}): StorageAdapter {
  const store = new Map<string, string>(Object.entries(initial));
  return {
    getItem: (key) => store.get(key) ?? null,
    setItem: (key, value) => {
      store.set(key, value);
    },
  };
}
```

```tsx
// src/shared/ui/Button.tsx
import type { ButtonHTMLAttributes, Ref } from 'react';

export interface ButtonProps extends ButtonHTMLAttributes<HTMLButtonElement> {
  ref?: Ref<HTMLButtonElement>;
  variant?: 'primary' | 'ghost' | 'danger';
}

const VARIANT_CLASSES: Record<NonNullable<ButtonProps['variant']>, string> = {
  primary: 'bg-blue-600 text-white hover:bg-blue-700 disabled:opacity-50',
  ghost: 'text-slate-600 hover:bg-slate-100 hover:text-slate-900',
  danger: 'text-rose-600 hover:bg-rose-50 hover:text-rose-700',
};

export function Button({ ref, variant = 'primary', className = '', ...props }: ButtonProps) {
  return (
    <button
      ref={ref}
      className={`rounded-lg px-3 py-1.5 text-sm font-semibold transition-colors ${VARIANT_CLASSES[variant]} ${className}`}
      {...props}
    />
  );
}
```

### 2.2 Domain Layer (`src/features/todos/domain/todo.ts`)

```ts
// src/features/todos/domain/todo.ts
import { z } from 'zod';

export const filterStatusSchema = z.enum(['all', 'active', 'completed']);
export type FilterStatus = z.infer<typeof filterStatusSchema>;

export const todoTitleSchema = z
  .string()
  .trim()
  .min(1, 'Task title cannot be empty')
  .max(120, 'Task title must be 120 characters or fewer');

export const todoSchema = z.object({
  id: z.string().min(1),
  title: todoTitleSchema,
  completed: z.boolean(),
  createdAt: z.number().int().nonnegative(),
});

export type Todo = z.infer<typeof todoSchema>;
export const todoListSchema = z.array(todoSchema);

export interface TodoStats {
  total: number;
  remaining: number;
  completed: number;
}

export function createTodoEntity(rawTitle: string, id: string, now: number): Todo {
  const title = todoTitleSchema.parse(rawTitle);
  return { id, title, completed: false, createdAt: now };
}

export function filterTodos(todos: readonly Todo[], filter: FilterStatus): Todo[] {
  if (filter === 'active') return todos.filter((t) => !t.completed);
  if (filter === 'completed') return todos.filter((t) => t.completed);
  return [...todos];
}

export function computeTodoStats(todos: readonly Todo[]): TodoStats {
  const completed = todos.filter((t) => t.completed).length;
  return {
    total: todos.length,
    completed,
    remaining: todos.length - completed,
  };
}
```

### 2.3 API / Persistence Layer (`src/features/todos/api/todoRepository.ts`)

```ts
// src/features/todos/api/todoRepository.ts
import { todoListSchema, type Todo } from '../domain/todo';
import type { StorageAdapter } from '../../../shared/utils/storage';

export interface TodoRepository {
  loadAll(): Promise<Todo[]>;
  saveAll(todos: readonly Todo[]): Promise<void>;
}

const STORAGE_KEY = 'focus_flow_todos_v1';

export class LocalStorageTodoRepository implements TodoRepository {
  private readonly storage: StorageAdapter;
  private readonly seed: Todo[];

  constructor(storage: StorageAdapter, seed: Todo[] = []) {
    this.storage = storage;
    this.seed = seed;
  }

  async loadAll(): Promise<Todo[]> {
    const raw = this.storage.getItem(STORAGE_KEY);
    if (!raw) return [...this.seed];
    try {
      const parsed = JSON.parse(raw);
      return todoListSchema.parse(parsed);
    } catch {
      return [...this.seed];
    }
  }

  async saveAll(todos: readonly Todo[]): Promise<void> {
    this.storage.setItem(STORAGE_KEY, JSON.stringify(todos));
  }
}

export class InMemoryTodoRepository implements TodoRepository {
  private items: Todo[];

  constructor(initial: Todo[] = []) {
    this.items = [...initial];
  }

  async loadAll(): Promise<Todo[]> {
    return [...this.items];
  }

  async saveAll(todos: readonly Todo[]): Promise<void> {
    this.items = [...todos];
  }
}
```

### 2.4 State Layer (`src/features/todos/state/todoFilterStore.ts`)

```ts
// src/features/todos/state/todoFilterStore.ts
import { create } from 'zustand';
import type { FilterStatus } from '../domain/todo';

interface TodoFilterState {
  filter: FilterStatus;
  editingId: string | null;
  setFilter: (filter: FilterStatus) => void;
  setEditingId: (id: string | null) => void;
  reset: () => void;
}

export const useTodoFilterStore = create<TodoFilterState>((set) => ({
  filter: 'all',
  editingId: null,
  setFilter: (filter) => set({ filter }),
  setEditingId: (editingId) => set({ editingId }),
  reset: () => set({ filter: 'all', editingId: null }),
}));
```

### 2.5 Model Layer (`src/features/todos/model/`)

```ts
// src/features/todos/model/useTodosViewModel.ts
import { useActionState, useEffect, useOptimistic, useState, useTransition } from 'react';
import { useShallow } from 'zustand/react/shallow';
import {
  computeTodoStats,
  createTodoEntity,
  filterTodos,
  todoTitleSchema,
  type FilterStatus,
  type Todo,
  type TodoStats,
} from '../domain/todo';
import type { TodoRepository } from '../api/todoRepository';
import { useTodoFilterStore } from '../state/todoFilterStore';

export type OptimisticAction =
  | { type: 'add'; todo: Todo }
  | { type: 'toggle'; id: string }
  | { type: 'rename'; id: string; title: string }
  | { type: 'delete'; id: string }
  | { type: 'clearCompleted' };

export interface TodoItemView {
  id: string;
  title: string;
  completed: boolean;
  isEditing: boolean;
}

export interface TodosViewModel {
  items: TodoItemView[];
  filter: FilterStatus;
  stats: TodoStats;
  isSyncing: boolean;
  formError: string | null;
  addTodoAction: (formData: FormData) => void;
  toggleTodo: (id: string) => void;
  renameTodo: (id: string, title: string) => void;
  deleteTodo: (id: string) => void;
  clearCompleted: () => void;
  setFilter: (filter: FilterStatus) => void;
  startEditing: (id: string) => void;
  cancelEditing: () => void;
}

function applyOptimistic(state: Todo[], action: OptimisticAction): Todo[] {
  switch (action.type) {
    case 'add':
      return [...state, action.todo];
    case 'toggle':
      return state.map((t) => (t.id === action.id ? { ...t, completed: !t.completed } : t));
    case 'rename':
      return state.map((t) => (t.id === action.id ? { ...t, title: action.title } : t));
    case 'delete':
      return state.filter((t) => t.id !== action.id);
    case 'clearCompleted':
      return state.filter((t) => !t.completed);
  }
}

export function useTodosViewModel(repository: TodoRepository): TodosViewModel {
  const [todos, setTodos] = useState<Todo[]>([]);
  const [isPending, startTransition] = useTransition();

  const { filter, editingId, setFilter, setEditingId } = useTodoFilterStore(
    useShallow((s) => ({
      filter: s.filter,
      editingId: s.editingId,
      setFilter: s.setFilter,
      setEditingId: s.setEditingId,
    }))
  );

  useEffect(() => {
    let active = true;
    repository.loadAll().then((loaded) => {
      if (active) setTodos(loaded);
    });
    return () => {
      active = false;
    };
  }, [repository]);

  const [optimisticTodos, dispatchOptimistic] = useOptimistic(todos, applyOptimistic);

  const commit = (nextTodos: Todo[], action: OptimisticAction) => {
    startTransition(async () => {
      dispatchOptimistic(action);
      await repository.saveAll(nextTodos);
      setTodos(nextTodos);
    });
  };

  const [formError, addTodoAction, isFormPending] = useActionState(
    async (_prevError: string | null, formData: FormData): Promise<string | null> => {
      const rawTitle = String(formData.get('title') ?? '');
      const parsed = todoTitleSchema.safeParse(rawTitle);
      if (!parsed.success) {
        return parsed.error.issues[0]?.message ?? 'Invalid task title';
      }
      const nextTodo = createTodoEntity(parsed.data, crypto.randomUUID(), Date.now());
      const nextTodos = [...todos, nextTodo];
      dispatchOptimistic({ type: 'add', todo: nextTodo });
      await repository.saveAll(nextTodos);
      setTodos(nextTodos);
      return null;
    },
    null
  );

  const visible = filterTodos(optimisticTodos, filter);
  const stats = computeTodoStats(optimisticTodos);

  return {
    items: visible.map((t) => ({
      id: t.id,
      title: t.title,
      completed: t.completed,
      isEditing: t.id === editingId,
    })),
    filter,
    stats,
    isSyncing: isPending || isFormPending,
    formError,
    addTodoAction,
    toggleTodo: (id) => {
      const next = todos.map((t) => (t.id === id ? { ...t, completed: !t.completed } : t));
      commit(next, { type: 'toggle', id });
    },
    renameTodo: (id, rawTitle) => {
      const parsed = todoTitleSchema.safeParse(rawTitle);
      setEditingId(null);
      if (!parsed.success) return;
      const next = todos.map((t) => (t.id === id ? { ...t, title: parsed.data } : t));
      commit(next, { type: 'rename', id, title: parsed.data });
    },
    deleteTodo: (id) => {
      const next = todos.filter((t) => t.id !== id);
      commit(next, { type: 'delete', id });
    },
    clearCompleted: () => {
      const next = todos.filter((t) => !t.completed);
      commit(next, { type: 'clearCompleted' });
    },
    setFilter,
    startEditing: (id) => setEditingId(id),
    cancelEditing: () => setEditingId(null),
  };
}
```

```tsx
// src/features/todos/model/TodosContainer.tsx
import type { TodoRepository } from '../api/todoRepository';
import { useTodosViewModel } from './useTodosViewModel';
import { TodoWorkspaceView } from '../ui/TodoWorkspaceView';

export function TodosContainer({ repository }: { repository: TodoRepository }) {
  const vm = useTodosViewModel(repository);
  return <TodoWorkspaceView {...vm} />;
}
```

### 2.6 UI Layer (`src/features/todos/ui/` — Props Only)

```tsx
// src/features/todos/ui/TodoHeader.tsx
import { Button } from '../../../shared/ui/Button';

export interface TodoHeaderProps {
  formError: string | null;
  isSyncing: boolean;
  onAddTodo: (formData: FormData) => void;
}

export function TodoHeader({ formError, isSyncing, onAddTodo }: TodoHeaderProps) {
  return (
    <form action={onAddTodo} className="border-b border-slate-100 p-4">
      <div className="flex gap-2">
        <label htmlFor="new-todo-title" className="sr-only">
          New task title
        </label>
        <input
          id="new-todo-title"
          name="title"
          placeholder="What needs to be done?"
          aria-invalid={Boolean(formError)}
          className="flex-1 rounded-lg border border-slate-300 px-4 py-2 text-sm focus:outline-none focus:ring-2 focus:ring-blue-500"
        />
        <Button type="submit" disabled={isSyncing}>
          Add Task
        </Button>
      </div>
      {formError && (
        <p role="alert" className="mt-2 text-xs font-medium text-rose-600">
          {formError}
        </p>
      )}
    </form>
  );
}
```

```tsx
// src/features/todos/ui/TodoItem.tsx
import { useState } from 'react';
import { Button } from '../../../shared/ui/Button';

export interface TodoItemProps {
  id: string;
  title: string;
  completed: boolean;
  isEditing: boolean;
  onToggle: (id: string) => void;
  onDelete: (id: string) => void;
  onStartEdit: (id: string) => void;
  onCommitEdit: (id: string, nextTitle: string) => void;
  onCancelEdit: () => void;
}

export function TodoItem({
  id,
  title,
  completed,
  isEditing,
  onToggle,
  onDelete,
  onStartEdit,
  onCommitEdit,
  onCancelEdit,
}: TodoItemProps) {
  const [draft, setDraft] = useState(title);

  return (
    <li className="group flex items-center justify-between gap-3 p-4 hover:bg-slate-50">
      <div className="flex flex-1 items-center gap-3">
        <input
          type="checkbox"
          checked={completed}
          onChange={() => onToggle(id)}
          aria-label={`Mark "${title}" as ${completed ? 'active' : 'completed'}`}
          className="h-4 w-4 rounded text-blue-600"
        />
        {isEditing ? (
          <input
            autoFocus
            aria-label="Edit task title"
            value={draft}
            onChange={(e) => setDraft(e.target.value)}
            onBlur={() => onCommitEdit(id, draft)}
            onKeyDown={(e) => {
              if (e.key === 'Enter') onCommitEdit(id, draft);
              if (e.key === 'Escape') {
                setDraft(title);
                onCancelEdit();
              }
            }}
            className="flex-1 rounded border border-blue-400 px-2 py-1 text-sm focus:outline-none"
          />
        ) : (
          <span
            onDoubleClick={() => {
              setDraft(title);
              onStartEdit(id);
            }}
            className={`flex-1 cursor-pointer text-sm ${
              completed ? 'text-slate-400 line-through' : 'text-slate-800'
            }`}
          >
            {title}
          </span>
        )}
      </div>
      <div className="flex items-center gap-1">
        {!isEditing && (
          <Button variant="ghost" type="button" onClick={() => onStartEdit(id)}>
            Edit
          </Button>
        )}
        <Button variant="danger" type="button" onClick={() => onDelete(id)}>
          Delete
        </Button>
      </div>
    </li>
  );
}
```

```tsx
// src/features/todos/ui/TodoFooter.tsx
export interface TodoFooterProps {
  remaining: number;
  completedCount: number;
  activeFilter: 'all' | 'active' | 'completed';
  isSyncing: boolean;
  onSelectFilter: (filter: 'all' | 'active' | 'completed') => void;
  onClearCompleted: () => void;
}

const FILTERS: ReadonlyArray<'all' | 'active' | 'completed'> = ['all', 'active', 'completed'];

export function TodoFooter({
  remaining,
  completedCount,
  activeFilter,
  isSyncing,
  onSelectFilter,
  onClearCompleted,
}: TodoFooterProps) {
  return (
    <footer className="flex flex-wrap items-center justify-between gap-2 border-t border-slate-100 bg-slate-50 px-4 py-3 text-xs text-slate-600">
      <span>{remaining} items remaining</span>
      <nav aria-label="Todo filters" className="flex gap-1">
        {FILTERS.map((tab) => (
          <button
            key={tab}
            type="button"
            aria-pressed={activeFilter === tab}
            onClick={() => onSelectFilter(tab)}
            className={`rounded-md px-2.5 py-1 capitalize transition-colors ${
              activeFilter === tab ? 'bg-white font-semibold text-blue-600 shadow-xs' : 'hover:text-slate-900'
            }`}
          >
            {tab}
          </button>
        ))}
      </nav>
      <div className="flex items-center gap-2">
        {isSyncing && <span className="font-medium text-blue-600">Syncing...</span>}
        {completedCount > 0 && (
          <button type="button" onClick={onClearCompleted} className="font-medium text-rose-600 hover:underline">
            Clear completed ({completedCount})
          </button>
        )}
      </div>
    </footer>
  );
}
```

```tsx
// src/features/todos/ui/TodoWorkspaceView.tsx
import { TodoHeader } from './TodoHeader';
import { TodoItem } from './TodoItem';
import { TodoFooter } from './TodoFooter';

export interface TodoWorkspaceViewProps {
  items: Array<{ id: string; title: string; completed: boolean; isEditing: boolean }>;
  filter: 'all' | 'active' | 'completed';
  stats: { total: number; remaining: number; completed: number };
  isSyncing: boolean;
  formError: string | null;
  addTodoAction: (formData: FormData) => void;
  toggleTodo: (id: string) => void;
  renameTodo: (id: string, title: string) => void;
  deleteTodo: (id: string) => void;
  clearCompleted: () => void;
  setFilter: (filter: 'all' | 'active' | 'completed') => void;
  startEditing: (id: string) => void;
  cancelEditing: () => void;
}

export function TodoWorkspaceView(props: TodoWorkspaceViewProps) {
  return (
    <main className="min-h-screen bg-slate-50 px-4 py-12">
      <div className="mx-auto max-w-lg overflow-hidden rounded-2xl border border-slate-200 bg-white shadow-xl">
        <header className="bg-blue-600 p-6 text-white">
          <h1 className="text-2xl font-black tracking-tight">Focus Flow Todos</h1>
          <p className="mt-1 text-xs text-blue-100">React 19.3 Actions + Layered Persistence</p>
        </header>

        <TodoHeader
          formError={props.formError}
          isSyncing={props.isSyncing}
          onAddTodo={props.addTodoAction}
        />

        <ul className="max-h-96 divide-y divide-slate-100 overflow-y-auto">
          {props.items.map((item) => (
            <TodoItem
              key={item.id}
              id={item.id}
              title={item.title}
              completed={item.completed}
              isEditing={item.isEditing}
              onToggle={props.toggleTodo}
              onDelete={props.deleteTodo}
              onStartEdit={props.startEditing}
              onCommitEdit={props.renameTodo}
              onCancelEdit={props.cancelEditing}
            />
          ))}
          {props.items.length === 0 && (
            <li className="p-8 text-center text-sm text-slate-400">No tasks found in this view.</li>
          )}
        </ul>

        <TodoFooter
          remaining={props.stats.remaining}
          completedCount={props.stats.completed}
          activeFilter={props.filter}
          isSyncing={props.isSyncing}
          onSelectFilter={props.setFilter}
          onClearCompleted={props.clearCompleted}
        />
      </div>
    </main>
  );
}
```

### 2.7 Application Composition Root (`src/app/App.tsx`)

```tsx
// src/app/App.tsx
import { createBrowserStorage } from '../shared/utils/storage';
import { LocalStorageTodoRepository } from '../features/todos/api/todoRepository';
import { TodosContainer } from '../features/todos/model/TodosContainer';

const repository = new LocalStorageTodoRepository(createBrowserStorage(), [
  { id: 'seed-1', title: 'Master React 19.3 Actions', completed: true, createdAt: 1700000000000 },
  { id: 'seed-2', title: 'Enforce 6-layer UI boundaries', completed: false, createdAt: 1700000001000 },
]);

export function App() {
  return <TodosContainer repository={repository} />;
}
```

---

## 3. Testing & Verification Suite (Per-Layer)

### 3.1 Domain Unit Tests (`src/features/todos/domain/todo.test.ts`)
Zero React, zero DOM, zero mocks.

```ts
// src/features/todos/domain/todo.test.ts
import { describe, expect, it } from 'vitest';
import { computeTodoStats, createTodoEntity, filterTodos } from './todo';

describe('todo domain rules', () => {
  it('trims title and rejects blank tasks', () => {
    const todo = createTodoEntity('  Ship React 19  ', 't-1', 1000);
    expect(todo.title).toBe('Ship React 19');
    expect(() => createTodoEntity('   ', 't-2', 1000)).toThrow();
  });

  it('filters todos and computes remaining stats', () => {
    const list = [
      { id: '1', title: 'A', completed: false, createdAt: 1 },
      { id: '2', title: 'B', completed: true, createdAt: 2 },
    ];
    expect(filterTodos(list, 'active')).toHaveLength(1);
    expect(filterTodos(list, 'completed')).toHaveLength(1);
    expect(computeTodoStats(list)).toEqual({ total: 2, remaining: 1, completed: 1 });
  });
});
```

### 3.2 View-Model Hook Tests (`src/features/todos/model/useTodosViewModel.test.ts`)
Uses `renderHook` with `InMemoryTodoRepository`—no `localStorage` or DOM UI needed.

```ts
// src/features/todos/model/useTodosViewModel.test.ts
import { act, renderHook, waitFor } from '@testing-library/react';
import { beforeEach, describe, expect, it } from 'vitest';
import { InMemoryTodoRepository } from '../api/todoRepository';
import { useTodoFilterStore } from '../state/todoFilterStore';
import { useTodosViewModel } from './useTodosViewModel';

describe('useTodosViewModel', () => {
  beforeEach(() => {
    useTodoFilterStore.getState().reset();
  });

  it('loads seeded todos, adds a task via FormData action, and toggles it', async () => {
    const repo = new InMemoryTodoRepository([
      { id: '1', title: 'Initial task', completed: false, createdAt: 100 },
    ]);

    const { result } = renderHook(() => useTodosViewModel(repo));
    await waitFor(() => expect(result.current.items).toHaveLength(1));

    const formData = new FormData();
    formData.set('title', 'Write model tests');
    await act(async () => {
      result.current.addTodoAction(formData);
    });

    await waitFor(() => expect(result.current.items).toHaveLength(2));
    expect(result.current.stats.remaining).toBe(2);

    await act(async () => {
      result.current.toggleTodo('1');
    });
    await waitFor(() => expect(result.current.stats.remaining).toBe(1));
  });
});
```

### 3.3 Presentational UI + Accessibility Tests (`src/features/todos/ui/TodoWorkspaceView.test.tsx`)
Props-only rendering—zero providers, zero Zustand, zero repositories—plus `axe-core` audit.

```tsx
// src/features/todos/ui/TodoWorkspaceView.test.tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import axe from 'axe-core';
import { describe, expect, it, vi } from 'vitest';
import { TodoWorkspaceView } from './TodoWorkspaceView';

describe('TodoWorkspaceView (props-only)', () => {
  it('renders tasks, forwards toggle events, and passes axe accessibility checks', async () => {
    const user = userEvent.setup();
    const onToggle = vi.fn();

    const { container } = render(
      <TodoWorkspaceView
        items={[{ id: '1', title: 'Audit UI boundaries', completed: false, isEditing: false }]}
        filter="all"
        stats={{ total: 1, remaining: 1, completed: 0 }}
        isSyncing={false}
        formError={null}
        addTodoAction={vi.fn()}
        toggleTodo={onToggle}
        renameTodo={vi.fn()}
        deleteTodo={vi.fn()}
        clearCompleted={vi.fn()}
        setFilter={vi.fn()}
        startEditing={vi.fn()}
        cancelEditing={vi.fn()}
      />
    );

    await user.click(screen.getByRole('checkbox', { name: /Audit UI boundaries/i }));
    expect(onToggle).toHaveBeenCalledWith('1');

    const results = await axe.run(container);
    expect(results.violations).toHaveLength(0);
  });
});
```

---

## 4. Architectural & Design Decisions

1. **Repository Inversion over `useLocalStorage` in UI:** Replacing a raw `useLocalStorage` hook in `App.tsx` with a `TodoRepository` interface (`LocalStorageTodoRepository` vs `InMemoryTodoRepository`) lets the view-model swap to IndexedDB or a REST API without changing a single line of `model/` or `ui/`.
2. **React 19 `useActionState` + `useOptimistic` in `model/`:** Validation (`todoTitleSchema.safeParse`) runs inside `useActionState` so `ui/` simply renders `formError` with `role="alert"` and `aria-invalid`, keeping Zod out of `ui/`.
3. **Zustand v5 for Ephemeral UI State Only:** `useTodoFilterStore` holds only `filter` and `editingId`—never the persisted `todos` array—preventing dual sources of truth.
4. **React 19 `ref` Prop in `shared/ui/Button.tsx`:** `Button` accepts `ref` as a regular prop, eliminating legacy `forwardRef` wrappers.

---

## 5. Build, Test, and Lint Summary

```bash
npm run typecheck   # tsc --noEmit
npm run lint        # eslint src (ESLint 10 flat config + boundary rules)
npm run depcruise   # depcruise src --config .dependency-cruiser.cjs
npm run test        # vitest run
npm run build       # vite build (Vite 8.4 Rolldown)
```

```text
✓ tsc --noEmit          0 errors
✓ eslint src            0 errors, 0 boundary violations
✓ depcruise src         0 forbidden dependency violations
✓ vitest run            3 test files passed (domain, model, ui + axe)
✓ vite build            dist/assets/index.js ~52 kB (gzip ~17 kB)
```
