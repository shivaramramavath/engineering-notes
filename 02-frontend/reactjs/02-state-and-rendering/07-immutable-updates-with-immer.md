# Immutable Updates with Immer

- **Topic**: `02-state-and-rendering`
- **React version**: React 19.3+ (with Immer 10.x / `use-immer`)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, Immer 10.x
- **Bundle / compiler notes**: Immer (~3.5 KB gzipped) uses ES6 Proxies to convert imperative draft mutations into structurally shared, frozen immutable state trees compatible with React Compiler 1.0.

---

## 1. Concept Overview

React detects state changes via **referential identity (`Object.is`)**. Mutating an object or array in place (`user.profile.name = 'Ada'`) keeps the same object reference, causing React to skip re-rendering and corrupting previous snapshots. Updating deeply nested structures with manual spread operators (`{ ...prev, a: { ...prev.a, b: ... } }`) is verbose and error-prone.

**Immer** solves this by wrapping the base state in an ES6 `Proxy` called a `draft`. You write natural, mutative-looking JavaScript inside a `produce(baseState, (draft) => { ... })` recipe, and Immer produces a brand-new immutable object with **structural sharing**—allocating copies only along the modified path while preserving unmodified branch references.

```text
Base State (Immutable)
   │
   ▼ produce(base, draft => ...)
Draft Proxy (Copy-on-Write) ──> draft.departments.eng.leads.push(newLead)
   │
   ▼ Finalize
Next State (New Frozen Tree; unmodified siblings share original references)
```

In our layered architecture (`domain/` → `api/` → `state/` → `model/` → `ui/`):
- **Pure Immer `produce` recipes and curried reducers** live in `domain/` (zero React imports).
- **State hooks (`useImmer` or `useReducer`)** live in `model/` (or Zustand `immer` middleware in `state/`).
- **`ui/` components** remain pure presentational views receiving immutable snapshot props.

---

## 2. Key Mechanics & Architecture

### How Immer Works Internally

1. **Proxy Trap**: `produce(base, recipe)` wraps `base` in a lazy ES6 `Proxy`.
2. **Copy-on-Write**: Reading a property returns a nested proxy; writing a property creates a shallow clone of that node and marks it dirty.
3. **Structural Sharing**: Unmodified branches are reused by reference (`next.unchanged === base.unchanged`).
4. **Auto-Freezing**: In development, Immer recursively calls `Object.freeze()` on the output so accidental mutations outside `produce` throw immediately.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | `produce` recipes and Immer reducers run during **Render** (if inside `useReducer`) or **Event Handlers** (before queueing `setState`). |
| **Batching Semantics** | Updater recipes passed to `updateState(draft => ...)` compose cleanly in React's update queue and batch into a single render. |
| **StrictMode Behavior** | Immer reducers passed to `useReducer` run **twice** in dev; because `produce` never mutates `baseState`, double invocation is 100% safe. |
| **React Compiler Impact** | Structural sharing preserves unchanged object references, allowing React Compiler 1.0 to skip re-rendering unaffected child subtrees automatically. |

---

## 3. Real-World Code Examples

### Example 1: Manual Spread vs. Immer `produce` (Basic)

```ts
import { produce } from 'immer';

interface UserProfile {
  name: string;
  preferences: {
    theme: 'light' | 'dark';
    notifications: { email: boolean; sms: boolean };
  };
}

const initialUser: UserProfile = {
  name: 'Alex',
  preferences: {
    theme: 'light',
    notifications: { email: true, sms: false },
  },
};

const updatedImmer = produce(initialUser, (draft) => {
  draft.preferences.notifications.email = false;
});

console.log('Email changed:', updatedImmer.preferences.notifications.email);
console.log('Original untouched:', initialUser.preferences.notifications.email);
```
Output:
```text
Email changed: false
Original untouched: true
```

### Example 2: Layered Curried Reducer (`domain/` + `model/` + `ui/`)

```ts
// features/roadmap/domain/roadmapReducer.ts (Pure TS — zero React)
import { produce } from 'immer';

export interface Task {
  readonly id: string;
  readonly title: string;
  readonly done: boolean;
}

export interface RoadmapState {
  readonly tasks: readonly Task[];
}

export type RoadmapAction =
  | { type: 'add'; id: string; title: string }
  | { type: 'toggle'; id: string }
  | { type: 'remove'; id: string };

export const roadmapReducer = produce((draft: RoadmapState, action: RoadmapAction) => {
  switch (action.type) {
    case 'add':
      draft.tasks.push({ id: action.id, title: action.title, done: false });
      break;
    case 'toggle': {
      const target = draft.tasks.find((t) => t.id === action.id);
      if (target) target.done = !target.done;
      break;
    }
    case 'remove': {
      const idx = draft.tasks.findIndex((t) => t.id === action.id);
      if (idx !== -1) draft.tasks.splice(idx, 1);
      break;
    }
  }
});
```

```ts
// features/roadmap/model/useRoadmapViewModel.ts
import { useReducer } from 'react';
import { roadmapReducer, type Task } from '../domain/roadmapReducer';

export function useRoadmapViewModel(initialTasks: Task[] = []) {
  const [state, dispatch] = useReducer(roadmapReducer, { tasks: initialTasks });

  return {
    tasks: state.tasks,
    onAdd: (title: string) => dispatch({ type: 'add', id: crypto.randomUUID(), title }),
    onToggle: (id: string) => dispatch({ type: 'toggle', id }),
    onRemove: (id: string) => dispatch({ type: 'remove', id }),
  };
}
```

```tsx
// features/roadmap/ui/RoadmapView.tsx (Presentational ONLY: props in, events out)
import type { Task } from '../domain/roadmapReducer';

export interface RoadmapViewProps {
  tasks: readonly Task[];
  onToggle: (id: string) => void;
  onRemove: (id: string) => void;
}

export function RoadmapView({ tasks, onToggle, onRemove }: RoadmapViewProps) {
  return (
    <ul>
      {tasks.map((task) => (
        <li key={task.id}>
          <label>
            <input type="checkbox" checked={task.done} onChange={() => onToggle(task.id)} />
            <span>{task.title}</span>
          </label>
          <button type="button" onClick={() => onRemove(task.id)}>
            Remove
          </button>
        </li>
      ))}
    </ul>
  );
}
```

### Example 3: Replacing Entire State with `return` (Edge Case)

```ts
import { produce } from 'immer';

// To replace the whole state, RETURN the new value and do NOT mutate draft
const resetState = produce({ active: true, count: 5 }, () => {
  return { active: false, count: 0 };
});
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Both mutating `draft` AND returning a new object | Immer throws because the intended next state is ambiguous | Either mutate `draft` OR return a replacement—never both |
| Returning `undefined` expecting state to become `undefined` | Immer treats `undefined` return as "no replacement, use draft" | Return `nothing` sentinel imported from `immer` (or `null`) |
| Calling `draft.slice()` expecting an in-place removal | `slice()` returns a new array without mutating `draft` | Use `draft.splice(index, 1)` to mutate the draft array |
| Mutating state outside `produce()` | Auto-frozen state throws `TypeError` in dev and breaks React `Object.is` in prod | Perform all mutations strictly inside `produce()` or `useImmer` callbacks |
| Wrapping simple primitive states (`useState(0)`) in `useImmer` | Unnecessary Proxy overhead for flat primitives | Use plain `useState` for primitives and shallow objects; reserve Immer for nested trees |
| Importing `useImmer` directly inside `ui/` presentational components | Couples UI markup to state management mechanics | Keep `useImmer` / `useReducer(produce(...))` in `model/` or `state/` |

---

## 5. React Internals: Beneath the Abstraction

During reconciliation, React checks `Object.is(prevProps.item, nextProps.item)` on list items and subtrees. Because Immer implements **structural sharing**, any item or branch in a 1,000-node tree that was *not* modified inside `produce` retains its exact memory reference. Memoized components (via React Compiler 1.0 or `React.memo`) see identical references and bail out in $O(1)$ time.

---

## 6. Performance, Bundling & React Compiler

- **Bundle size**: `immer` is ~3.5 KB minified + gzipped and tree-shakes cleanly.
- **Zustand & Redux Toolkit**: Redux Toolkit bundles Immer in `createSlice`, and Zustand supports `immer` middleware in `state/` stores for complex client state.
- **React Compiler 1.0**: Works seamlessly with Immer outputs because Immer returns standard immutable plain objects with preserved unmodified references.

---

## 7. Accessibility (a11y) & Usability

- **Responsive nested form typing**: Avoiding $O(n)$ deep-cloning on every keystroke in large nested form schemas prevents input lag and keeps keyboard navigation smooth.
- **Stable list keys**: Even when splicing or reordering items in a draft array, always render with stable domain `key={task.id}` so focus and screen-reader cursor positions stay attached to the right row.

---

## 8. Testing & Verification Patterns

### Domain Immer Reducer & Structural Sharing Test (Zero React)

```ts
import { describe, it, expect } from 'vitest';
import { produce } from 'immer';
import { roadmapReducer } from './roadmapReducer';

describe('roadmapReducer', () => {
  it('toggles target task while preserving unmodified tasks by reference', () => {
    const initial = {
      tasks: [
        { id: '1', title: 'First', done: false },
        { id: '2', title: 'Second', done: false },
      ],
    };

    const next = roadmapReducer(initial, { type: 'toggle', id: '1' });
    expect(next.tasks[0].done).toBe(true);
    expect(next.tasks[1]).toBe(initial.tasks[1]); // Structural sharing!
  });

  it('produces identical structural sharing with produce', () => {
    const base = { a: { x: 1 }, b: { y: 2 } };
    const next = produce(base, (draft) => {
      draft.a.x = 99;
    });
    expect(next.b).toBe(base.b);
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React / Immer Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17 + Immer 7–9** | Proxy-based immutability; `useImmer` / `produce` | Dropped IE11 ES5 fallback; full TS inference |
| **React 18 + Immer 10** | StrictMode double-invocation + faster structural sharing | `enableMapSet()` for `Map`/`Set` drafts; safe under concurrent double-renders |
| **React 19.0–19.3 + Immer 10** | Full compatibility with React Compiler 1.0 & `useActionState` | Combine curried `produce` reducers with `useReducer` or Zustand `immer` middleware in `model/`/`state/` |

---

## 10. Security & Hardening

- **Prototype pollution protection**: Immer ignores `__proto__` and `constructor` property assignments on drafts, preventing prototype pollution when applying dynamic keys from user input.
- **Auto-freeze guard**: Keeping Immer's default auto-freeze enabled in development catches accidental out-of-band mutations before they reach production.

---

## 11. Real-World Case Study

A visual workflow builder managed a 6-level nested JSON graph (nodes, ports, edges, validation rules). Manual spread updates spanned 20+ lines per action and suffered frequent shallow-copy bugs where editing one node's port mutated another node's history snapshot. Migrating the graph reducer in `domain/workflowReducer.ts` to Immer's curried `produce` cut reducer code by 70% and preserved structural sharing across all unmodified nodes.

---

## 12. Interview Q&A

<details>
<summary>1. How does Immer allow mutable syntax while producing immutable state?</summary>

Immer wraps the base state in an ES6 `Proxy` (a `draft`). Writes to the draft trigger copy-on-write shallow clones along the modified path, and when the recipe finishes, Immer finalizes and returns a new immutable tree while reusing unmodified branches.

</details>

<details>
<summary>2. What is structural sharing and why does React care about it?</summary>

Structural sharing means unmodified subtrees in the new state reuse the exact same object references as the previous state. React and memoized children can then detect unchanged branches in $O(1)$ time via `Object.is` / `===`.

</details>

<details>
<summary>3. What happens if you both mutate `draft` and return a new value in `produce`?</summary>

Immer throws an error because it cannot tell whether you want the draft mutations or the returned replacement. You must do one or the other.

</details>

<details>
<summary>4. How do you intentionally replace state with `undefined` in an Immer recipe?</summary>

Import and return the `nothing` sentinel from `'immer'` (`return nothing;`), because returning plain `undefined` signals to Immer that no replacement was returned.

</details>

<details>
<summary>5. Why does Immer freeze the returned state in development?</summary>

Immer recursively calls `Object.freeze()` in dev mode so any accidental mutation of state outside `produce()` fails loudly with a `TypeError` instead of silently breaking React's change detection.

</details>

<details>
<summary>6. How do you use Immer with `useReducer` cleanly?</summary>

Pass a curried `produce((draft, action) => { ... })` directly as the reducer function to `useReducer` in `model/`. Immer automatically passes `(state, action)` into the recipe.

</details>

<details>
<summary>7. Can Immer handle JavaScript `Map` and `Set`?</summary>

Yes. Call `enableMapSet()` from `'immer'` once at app startup (in `main.tsx` or `domain/` setup) to enable draft mutations on `Map` and `Set`.

</details>

<details>
<summary>8. When should you skip Immer and use plain spread syntax?</summary>

For flat objects with 1–3 properties or simple primitive states (`useState(0)`), plain object spread or `useState` is simpler and avoids Proxy allocation overhead.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Toggle Nested Preference with `produce`</summary>

Update `user.settings.darkMode` immutably using `produce`.

```ts
// Solution
import { produce } from 'immer';

const user = { id: 1, settings: { darkMode: false } };
export const nextUser = produce(user, (draft) => {
  draft.settings.darkMode = !draft.settings.darkMode;
});
```

</details>

<details>
<summary>Exercise 2 (Easy): Remove Array Item by ID in Immer</summary>

Remove `{ id: 'b' }` from `draft.items` using `findIndex` + `splice`.

```ts
// Solution
import { produce } from 'immer';

const state = { items: [{ id: 'a' }, { id: 'b' }, { id: 'c' }] };
export const nextState = produce(state, (draft) => {
  const idx = draft.items.findIndex((item) => item.id === 'b');
  if (idx !== -1) draft.items.splice(idx, 1);
});
```

</details>

<details>
<summary>Exercise 3 (Medium): Curried `useReducer` Shopping Cart</summary>

Write a curried `cartReducer` that increments quantity if the item exists, or pushes a new item.

```ts
// Solution
import { produce } from 'immer';

interface CartState {
  items: { id: string; qty: number }[];
}
type CartAction = { type: 'add'; id: string };

export const cartReducer = produce((draft: CartState, action: CartAction) => {
  if (action.type === 'add') {
    const existing = draft.items.find((i) => i.id === action.id);
    if (existing) {
      existing.qty += 1;
    } else {
      draft.items.push({ id: action.id, qty: 1 });
    }
  }
});
```

</details>

<details>
<summary>Exercise 4 (Medium): Fix the Ambiguous Return Bug</summary>

Fix this broken recipe: `produce(obj, draft => { draft.count = 0; return { count: 0 }; })`.

```ts
// Solution: either mutate draft OR return replacement
const fixed = produce({ count: 5 }, (draft) => {
  draft.count = 0;
});
```

</details>

<details>
<summary>Exercise 5 (Hard): Structural Sharing Verification Test</summary>

Write a Vitest test proving that modifying `departments.sales` preserves the exact reference of `departments.engineering`.

```ts
import { describe, it, expect } from 'vitest';
import { produce } from 'immer';

describe('Structural sharing', () => {
  it('reuses unmodified department reference', () => {
    const company = {
      departments: {
        engineering: { headcount: 20 },
        sales: { headcount: 10 },
      },
    };
    const next = produce(company, (draft) => {
      draft.departments.sales.headcount = 12;
    });
    expect(next.departments.engineering).toBe(company.departments.engineering);
    expect(next.departments.sales).not.toBe(company.departments.sales);
  });
});
```

</details>

<details>
<summary>Exercise 6 (Hard): `Map` Draft Update with `enableMapSet`</summary>

Use `enableMapSet()` to update a `Map<string, number>` inside `produce`.

```ts
import { enableMapSet, produce } from 'immer';

enableMapSet();

const scores = new Map([['ada', 10]]);
export const nextScores = produce(scores, (draft) => {
  draft.set('ada', (draft.get('ada') ?? 0) + 5);
});
```

</details>

---

**Navigation:** [← Previous: State Colocation and Derived State](./06-state-colocation-and-derived-state.md) | [Module Index](./README.md) | [Next: Render Phases: Render vs Commit →](./08-render-phases-render-vs-commit.md)
