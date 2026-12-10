# Immer (`immer`)

- **Category**: State Management / Immutability
- **Package**: `immer`
- **Version tested**: `11.x` (verified late 2026)
- **Maintenance status**: Active
- **Architecture layer**: `domain/` | `state/`

---

## 1. Purpose & When to Use (and Not Use)

Immer lets you write immutable state updates using mutable-looking draft syntax (`produce(state, draft => { draft.items.push(item); })`). Under the hood, it tracks changes via ES `Proxy` and produces a structurally shared immutable next state—preserving unchanged object references for React reconciliation and selectors.

**Use it when:**
- Updating deeply nested immutable structures (tree/graph editors, multi-step wizard drafts, complex Zustand/Reducer transitions) where nested `{ ...state, a: { ...state.a, b: ... } }` spreads become error-prone.

**Do NOT use it when:**
- Updating flat 1–2 level objects — plain object spread `{ ...state, count: state.count + 1 }` is faster and has zero bundle cost.
- Using Redux Toolkit (`createSlice`) — RTK already bundles Immer internally.

---

## 2. Installation & Setup

```bash
npm install immer
```

- For Zustand v5 integration, import `immer` middleware from `zustand/middleware/immer`.

---

## 3. Minimal Layered Example

Immer works cleanly in pure `domain/` reducers/updaters and `state/` Zustand stores—never inside `ui/`.

```ts
// src/features/board/domain/boardTransitions.ts — Pure TS (no React)
import { produce } from 'immer';

export interface TaskItem {
  id: string;
  title: string;
  done: boolean;
}

export interface BoardState {
  columns: Record<string, TaskItem[]>;
}

export function toggleTaskInColumn(
  state: BoardState,
  columnId: string,
  taskId: string,
): BoardState {
  return produce(state, (draft) => {
    const task = draft.columns[columnId]?.find((t) => t.id === taskId);
    if (task) {
      task.done = !task.done;
    }
  });
}
```

---

## 4. Key API Reference

| Export / Hook / Component | Role | Layer | Notes |
| :--- | :--- | :--- | :--- |
| `produce(base, recipe)` | Returns next immutable state | `domain/` / `state/` | Also supports curried `produce(recipe)` |
| `createDraft` / `finishDraft` | Imperative multi-step draft lifecycle | `domain/` / `state/` | Useful outside single callback scope |
| `current(draft)` | Snapshot of draft for `console.log`/debugging | `domain/` / `state/` | Logging a raw `Proxy` draft shows `Proxy(Object)` |
| `original(draft)` | Reads pre-mutation value inside `produce` | `domain/` / `state/` | Useful for diffing |
| `enableMapSet()` | Opt-in support for `Map` and `Set` drafts | `app/` / `state/` | Call once at app startup if drafting `Map`/`Set` |

---

## 5. Gotchas & Common Mistakes

- **Both mutating `draft` AND returning a new value:** Inside `produce(state, draft => { ... })`, either mutate `draft` and return `undefined`, OR return a brand-new value—never both (Immer throws an error).
- **Expecting `Map` and `Set` to work without `enableMapSet()`:** Immer excludes `Map`/`Set` plugins by default for smaller bundles; call `enableMapSet()` once at entry if needed.
- **Replacing the `draft` parameter (`draft = newObj`):** Reassigning the local parameter does nothing; mutate properties (`draft.x = ...`) or `return newObj`.

---

## 6. Layer Fit & Replaceability

Immer belongs in `domain/` (pure state transitions) and `state/` (Zustand `immer` middleware). `ui/` receives plain immutable props and never imports `immer`. Because `produce` is just a pure function wrapper, any `domain/` transition can be replaced with plain object spreads without changing callers.

---

## 7. Official Links & Further Reading

- [Official Docs (`immerjs.github.io/immer`)](https://immerjs.github.io/immer/)
- Deep dive in this track: [Zustand Middleware (`persist`, `devtools`, `immer`)](../13-state-management/13-zustand-middleware-persist-devtools-immer.md)
