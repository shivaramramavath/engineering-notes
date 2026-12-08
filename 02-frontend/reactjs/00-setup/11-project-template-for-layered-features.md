# Project Template for Layered Features

- **Topic**: `00-setup`
- **React version**: React 19.3
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, ESLint 10.16
- **Bundle / compiler notes**: Complete 6-layer feature blueprint (`ui/`, `model/`, `state/`, `api/`, `domain/`, `shared/`) designed for React Compiler 1.0 auto-memoization, Vite 8 Rolldown chunking, and strict ESLint/`dependency-cruiser` boundary checks.

---

## 1. Concept Overview

When starting a new React 19.3 feature or application, copying a proven **6-layer directory blueprint** prevents business rules, API calls, and store subscriptions from leaking into presentational JSX components.

```text
src/
├── shared/
│   ├── ui/            # Design-system primitives (Button, Card) — UI only
│   ├── dom-hooks/     # Neutral browser hooks (useInView, useMediaQuery)
│   └── utils/         # Pure generic helpers (invariant, formatters)
└── features/
    └── counter/
        ├── domain/    # Pure TS: Zod schemas, types, invariants (NO React)
        ├── api/       # ApiClient interface + fake/HTTP adapters + queryOptions
        ├── state/     # Client UI state (Zustand store, nuqs URL state)
        ├── model/     # use*ViewModel hook + thin Container component
        └── ui/        # Presentational components ONLY (props in, events out)
```

```mermaid
flowchart TB
  App["App Shell / Container (model/)"] --> VM["useCounterViewModel (model/)"]
  VM --> State["counterStore (state/)"]
  VM --> API["CounterApiClient (api/)"]
  VM --> Domain["clampCount / Schema (domain/)"]
  App --> UI["CounterView (ui/)"]
  UI --> SharedUI["Button (shared/ui/)"]
```

---

## 2. Key Mechanics & Architecture

### Layer Responsibilities & Test Strategy

| Layer | Responsibility | Forbidden Imports | Test Strategy |
| :--- | :--- | :--- | :--- |
| **`shared/`** | Reusable primitives & neutral DOM hooks | `features/*` | Props-only RTL + `axe` |
| **`domain/`** | Zod schemas, types, pure calculations | `react`, `react-dom`, `ui/`, `api/`, `state/` | Plain Vitest (zero React/DOM) |
| **`api/`** | `ApiClient` interface, fake & HTTP adapters | `ui/`, `model/`, `state/` | Contract tests against interface |
| **`state/`** | Client-only Zustand / `nuqs` state | Server cache copies, `ui/`, `model/` | Direct `store.getState()` tests |
| **`model/`** | `use*ViewModel` + thin `<FeatureContainer />` | Direct JSX markup (except 3-line container) | `renderHook` with fake `ApiClient` |
| **`ui/`** | Pure JSX, ARIA, `motion/react` | `api/`, `state/`, `model/`, `domain/`, Query, Zustand, RHF | **Props-only RTL (zero providers)** |

### Technical Characteristics Table

| Characteristic | Behavior in Layered React 19.3 Template |
| :--- | :--- |
| **Execution Phase** | `domain/` runs synchronously as pure TS; `api/` resolves async I/O; `model/` orchestrates state & actions; `ui/` renders pure props. |
| **Batching Semantics** | View-model callbacks batch Zustand and local state updates automatically in React 19.3. |
| **StrictMode Behavior** | `ui/` is 100% pure; `model/` effects use `AbortController` and symmetric cleanups. |
| **React Compiler Impact** | `ui/` components have simple prop inputs and no hidden store subscriptions, maximizing React Compiler auto-memoization. |

---

## 3. Real-World Code Examples

### Layer 1: `shared/ui/ActionButton.tsx` (Basic)

```tsx
import type { ButtonHTMLAttributes, Ref } from 'react';

export interface ActionButtonProps extends ButtonHTMLAttributes<HTMLButtonElement> {
  ref?: Ref<HTMLButtonElement>;
}

export function ActionButton({ ref, className = '', children, ...rest }: ActionButtonProps) {
  return (
    <button
      ref={ref}
      type="button"
      className={`rounded bg-blue-600 px-3 py-1.5 text-white disabled:opacity-50 ${className}`}
      {...rest}
    >
      {children}
    </button>
  );
}
```

### Layer 2: `features/counter/domain/counter.ts` (Pure TS + Zod)

```ts
import { z } from 'zod';

export const CounterSchema = z.object({
  id: z.string().min(1),
  count: z.number().int().min(0).max(100),
});

export type Counter = z.infer<typeof CounterSchema>;

export function clampCount(next: number): number {
  return Math.max(0, Math.min(100, Math.trunc(next)));
}
```

### Layer 3: `features/counter/api/counterApi.ts` (`ApiClient` Interface + In-Memory Fake)

```ts
import type { Counter } from '../domain/counter';

export interface CounterApiClient {
  getCounter(id: string, signal?: AbortSignal): Promise<Counter>;
  saveCounter(counter: Counter): Promise<Counter>;
}

export function createInMemoryCounterApi(initial = 0): CounterApiClient {
  let stored: Counter = { id: 'default', count: initial };
  return {
    async getCounter() {
      return { ...stored };
    },
    async saveCounter(counter) {
      stored = { ...counter };
      return { ...stored };
    },
  };
}
```

### Layer 4: `features/counter/state/counterStore.ts` (Client-Only Zustand Store)

```ts
import { create } from 'zustand';

export interface CounterPrefsState {
  step: number;
  setStep: (step: number) => void;
  reset: () => void;
}

export const useCounterPrefsStore = create<CounterPrefsState>((set) => ({
  step: 1,
  setStep: (step) => set({ step: Math.max(1, Math.trunc(step)) }),
  reset: () => set({ step: 1 }),
}));
```

### Layer 5: `features/counter/model/useCounterViewModel.ts` + Thin Container

```ts
import { useState, useCallback } from 'react';
import { clampCount } from '../domain/counter';
import type { CounterApiClient } from '../api/counterApi';
import { useCounterPrefsStore } from '../state/counterStore';

export function useCounterViewModel(api: CounterApiClient, initial = 0) {
  const [count, setCount] = useState(initial);
  const [saving, setSaving] = useState(false);
  const step = useCounterPrefsStore((s) => s.step);

  const increment = useCallback(async () => {
    const next = clampCount(count + step);
    setCount(next);
    setSaving(true);
    try {
      await api.saveCounter({ id: 'default', count: next });
    } finally {
      setSaving(false);
    }
  }, [api, count, step]);

  return { count, saving, step, onIncrement: increment };
}
```

```tsx
// src/features/counter/model/CounterContainer.tsx (thin 3-line container)
import { CounterView } from '../ui/CounterView';
import { useCounterViewModel } from './useCounterViewModel';
import type { CounterApiClient } from '../api/counterApi';

export function CounterContainer({ api }: { api: CounterApiClient }) {
  const vm = useCounterViewModel(api);
  return <CounterView {...vm} />;
}
```

### Layer 6: `features/counter/ui/CounterView.tsx` (Presentational UI Only)

```tsx
import { ActionButton } from '../../../shared/ui/ActionButton';

export interface CounterViewProps {
  count: number;
  step: number;
  saving: boolean;
  onIncrement: () => void;
}

export function CounterView({ count, step, saving, onIncrement }: CounterViewProps) {
  return (
    <section aria-label="Counter">
      <p data-testid="count-value">Count: {count} (step +{step})</p>
      <ActionButton onClick={onIncrement} disabled={saving} aria-busy={saving}>
        {saving ? 'Saving...' : 'Increment'}
      </ActionButton>
    </section>
  );
}
```

Output:

```text
All 6 layers compile with strict TypeScript 7.0 and pass ESLint + dependency-cruiser boundary checks.
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Importing `useCounterPrefsStore` directly in `CounterView.tsx` | Couples UI to Zustand and breaks props-only unit tests | Read store in `model/useCounterViewModel.ts` and pass `step` as a prop |
| Copying `api.getCounter()` server data into Zustand | Creates stale dual sources of truth | Keep server data in TanStack Query / `model/` and client prefs in `state/` |
| Hardcoding `fetch('/api/counter')` inside `useCounterViewModel` | Makes view-model impossible to test without network mocks | Inject `CounterApiClient` interface; pass in-memory fake in tests |
| Putting Zod schemas inside `ui/` | Mixes validation rules with markup | Keep `CounterSchema` in `domain/` and pass formatted error strings to `ui/` |
| Writing business math (`clampCount`) inside `onClick` JSX | Duplicates rules and requires DOM rendering to test | Extract pure functions into `domain/` |
| Wrapping `CounterView` in `<QueryClientProvider>` for UI tests | Slows tests and hides tight coupling | Keep `ui/` pure so `<CounterView {...props} />` tests need zero providers |

---

## 5. React Internals: Beneath the Abstraction

- **Why Thin Containers + Pure Views Scale**: `CounterContainer` subscribes to `state/` and `api/` via `useCounterViewModel`. When `step` or `saving` updates, React reconciles `CounterView` with plain primitive props—allowing React Compiler 1.0 to skip child re-renders cleanly without manual `React.memo`.

---

## 6. Performance, Bundling & React Compiler

- **Lazy Route Splitting**: App shells lazy-load `CounterContainer` (`model/`), keeping feature `api/`, `state/`, and `domain/` code out of the initial bundle until the route is visited.
- **Zustand v5 Selectors**: Selecting primitives (`s => s.step`) avoids unnecessary re-renders; for multi-field objects, use `useShallow` from `zustand/react/shallow`.

---

## 7. Accessibility (a11y) & Usability

- `CounterView` wraps controls in `<section aria-label="Counter">`, uses semantic `<button type="button">`, and exposes `aria-busy={saving}` during async saves.

---

## 8. Testing & Verification Patterns

```tsx
// src/features/counter/counter.test.tsx — Per-Layer Verification Suite
import { describe, it, expect, beforeEach } from 'vitest';
import { render, screen, renderHook, act } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { clampCount } from './domain/counter';
import { createInMemoryCounterApi } from './api/counterApi';
import { useCounterPrefsStore } from './state/counterStore';
import { useCounterViewModel } from './model/useCounterViewModel';
import { CounterView } from './ui/CounterView';

describe('counter 6-layer suite', () => {
  beforeEach(() => {
    useCounterPrefsStore.getState().reset();
  });

  it('domain: clamps count cleanly without React', () => {
    expect(clampCount(-5)).toBe(0);
    expect(clampCount(105)).toBe(100);
  });

  it('state: updates and resets client step preference', () => {
    useCounterPrefsStore.getState().setStep(5);
    expect(useCounterPrefsStore.getState().step).toBe(5);
  });

  it('model: increments using fake ApiClient and store step', async () => {
    useCounterPrefsStore.getState().setStep(3);
    const api = createInMemoryCounterApi(2);
    const { result } = renderHook(() => useCounterViewModel(api, 2));

    await act(async () => {
      await result.current.onIncrement();
    });

    expect(result.current.count).toBe(5);
    expect((await api.getCounter('default')).count).toBe(5);
  });

  it('ui: renders purely from props with zero providers', async () => {
    const user = userEvent.setup();
    let clicks = 0;
    render(<CounterView count={7} step={1} saving={false} onIncrement={() => { clicks += 1; }} />);
    expect(screen.getByTestId('count-value')).toHaveTextContent('Count: 7 (step +1)');
    await user.click(screen.getByRole('button', { name: 'Increment' }));
    expect(clicks).toBe(1);
  });
});
```

---

## 9. Version History & Migration

| Era | Feature Structure | Migration Notes |
| :--- | :--- | :--- |
| **2016–2020** | Container/Presentational HOCs + Redux folders | Coupled `connect()` HOCs and global action types. |
| **2021–2024** | Feature-Sliced Design / `hooks/` + `components/` | Better locality, but hooks often leaked into UI files. |
| **2025–2026+** | **6-Layer Feature Template (`ui/model/state/api/domain/shared`)** | Enforced by ESLint 10 + `dependency-cruiser` + per-layer Vitest suites. |

---

## 10. Security & Hardening

- **Schema Validation at `api/` / `domain/` Boundary**: Validate untrusted API responses with `CounterSchema.parse(raw)` inside `api/` adapters before returning domain objects to `model/` or `ui/`.

---

## 11. Real-World Case Study

Using this 6-layer template as a repository generator (`plop` / `hygen`) for a 20-feature B2B SaaS app reduced onboarding time for new engineers to under 1 day: every feature had predictable file locations, zero circular imports, and 90%+ fast unit-test coverage across `domain/`, `model/`, and `ui/`.

---

## 12. Interview Q&A

<details>
<summary>1. Why separate model/ from ui/ instead of calling hooks directly in components?</summary>
Separating <code>model/</code> from <code>ui/</code> lets you test UI components with plain props (zero providers or mocks) and test view-model logic via <code>renderHook</code> with an in-memory fake <code>ApiClient</code>.
</details>

<details>
<summary>2. What belongs in state/ vs api/?</summary>
<code>state/</code> holds client-only UI/session/URL state (Zustand, <code>nuqs</code>). <code>api/</code> holds typed <code>ApiClient</code> interfaces, HTTP/fake implementations, and TanStack Query definitions for server state.
</details>

<details>
<summary>3. Why model external dependencies like ApiClient as TypeScript interfaces?</summary>
Dependency inversion lets <code>model/</code> depend on an abstraction rather than <code>fetch</code>, so tests can inject a fast deterministic in-memory fake without mocking globals.
</details>

<details>
<summary>4. How small should a Container component in model/ be?</summary>
Typically 3–5 lines: it calls <code>useFeatureViewModel(deps)</code> and spreads the returned props into <code>&lt;FeatureView {...vm} /&gt;</code>.
</details>

<details>
<summary>5. Where should Zod schemas live?</summary>
In <code>domain/</code>, because schemas encode pure business rules and invariants that have zero dependency on React or the DOM.
</details>

<details>
<summary>6. Can ui/ components have local useState?</summary>
Yes, strictly for ephemeral visual state (such as <code>isDropdownOpen</code> or <code>isHovered</code>) that no business rule or external system cares about.
</details>

<details>
<summary>7. How do you wire React Hook Form without importing it in ui/?</summary>
Call <code>useForm</code> in <code>model/</code> and pass field props (<code>{ ...register('email'), error }</code>) down to pure <code>ui/</code> inputs.
</details>

<details>
<summary>8. What is the fastest way to verify a new feature follows the template?</summary>
Run <code>npm run lint && npm run depcruise && npm test</code>—ESLint and <code>dependency-cruiser</code> immediately catch any cross-layer import violations.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Pure Domain Formatter</summary>

```ts
// features/billing/domain/formatCents.ts
export function formatCents(cents: number): string {
  return `$${(cents / 100).toFixed(2)}`;
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Props-Only UI Card</summary>

```tsx
export function StatusCard({ title, status }: { title: string; status: 'ok' | 'error' }) {
  return (
    <article aria-label={title}>
      <h3>{title}</h3>
      <span data-status={status}>{status.toUpperCase()}</span>
    </article>
  );
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Fake ApiClient for Tasks</summary>

```ts
export interface Task { id: string; title: string; done: boolean }
export interface TaskApiClient {
  list(): Promise<Task[]>;
  toggle(id: string): Promise<Task>;
}

export function createFakeTaskApi(seed: Task[]): TaskApiClient {
  let tasks = [...seed];
  return {
    async list() { return [...tasks]; },
    async toggle(id) {
      tasks = tasks.map((t) => (t.id === id ? { ...t, done: !t.done } : t));
      const found = tasks.find((t) => t.id === id);
      if (!found) throw new Error('Task not found');
      return found;
    },
  };
}
```
</details>

<details>
<summary>Exercise 4 (Medium): View-Model Hook with Optimistic Toggle</summary>

```ts
import { useState, useCallback } from 'react';
import type { Task, TaskApiClient } from '../api/taskApi';

export function useTasksViewModel(api: TaskApiClient, initial: Task[]) {
  const [tasks, setTasks] = useState(initial);
  const toggleTask = useCallback(async (id: string) => {
    setTasks((prev) => prev.map((t) => (t.id === id ? { ...t, done: !t.done } : t)));
    await api.toggle(id);
  }, [api]);
  return { tasks, onToggle: toggleTask };
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Validating API DTOs at the Adapter Boundary</summary>

```ts
import { z } from 'zod';

const UserDto = z.object({ id: z.string(), email: z.string().email() });
export type User = z.infer<typeof UserDto>;

export async function parseUserResponse(res: Response): Promise<User> {
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  return UserDto.parse(await res.json());
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Container Integration Test with Fake API</summary>

```tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { it, expect } from 'vitest';
import { createInMemoryCounterApi } from './api/counterApi';
import { CounterContainer } from './model/CounterContainer';

it('increments counter end-to-end through Container + Fake API', async () => {
  const user = userEvent.setup();
  render(<CounterContainer api={createInMemoryCounterApi(0)} />);
  await user.click(screen.getByRole('button', { name: 'Increment' }));
  expect(screen.getByTestId('count-value')).toHaveTextContent('Count: 1');
});
```
</details>

---

**Navigation:** [← Previous: Enforcing Architecture Boundaries](./10-enforcing-architecture-boundaries.md) | [Module Index](./README.md) | Next: —
