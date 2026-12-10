# Zustand (`zustand`)

- **Category**: State Management
- **Package**: `zustand`
- **Version tested**: `5.1.x` (verified late 2026)
- **Maintenance status**: Active
- **Architecture layer**: `state/` (store definition) + `model/` (selectors/actions in `use*ViewModel`) — NEVER in `ui/`

---

## 1. Purpose & When to Use (and Not Use)

Zustand v5 is a minimal, provider-less client state library built natively on React's `useSyncExternalStore` for Concurrent React 19 safety. Components subscribe to granular state slices via selectors and re-render only when the selected value changes. Stores can also be read/updated outside React via `store.getState()` / `store.setState()`.

**Use `zustand` when:**
- Managing **client-only** global or cross-feature UI/session state (sidebar collapse, active workspace ID, multi-step wizard drafts, audio player state, toast queue).
- You want minimal boilerplate, easy unit testing via `getState()` / `setState()`, and optional `devtools` / `persist` / `immer` middleware.

**Do NOT use `zustand` when:**
- Caching remote API responses — use **TanStack Query** (`@tanstack/react-query`) instead of copying server data into Zustand.
- Storing shareable filter/tab/pagination state that belongs in the URL — use **`nuqs`** or router search params.
- You are tempted to call `useSomeStore(...)` directly inside a `ui/` component — keep store subscriptions in `model/` and pass plain props to `ui/`.

---

## 2. Installation & Setup

```bash
npm install zustand
```

Zustand v5 dropped React `<18` support and uses `useSyncExternalStore` natively. When selecting an object or array slice (`(s) => ({ a: s.a, b: s.b })`), wrap the selector with `useShallow` from `zustand/react/shallow` to prevent infinite re-render loops.

---

## 3. Minimal Layered Example

Keep the store in `state/`, selector + `useShallow` wiring in `model/`, and `ui/` 100% Zustand-free:

```ts
// features/workspace/state/workspaceStore.ts
import { create } from 'zustand';
import { devtools, persist } from 'zustand/middleware';

export interface WorkspaceState {
  sidebarOpen: boolean;
  activeProjectId: string | null;
  toggleSidebar: () => void;
  setActiveProjectId: (id: string | null) => void;
  reset: () => void;
}

const initialState = {
  sidebarOpen: true,
  activeProjectId: null as string | null,
};

export const useWorkspaceStore = create<WorkspaceState>()(
  devtools(
    persist(
      (set) => ({
        ...initialState,
        toggleSidebar: () => set((s) => ({ sidebarOpen: !s.sidebarOpen }), false, 'workspace/toggleSidebar'),
        setActiveProjectId: (id) => set({ activeProjectId: id }, false, 'workspace/setActiveProjectId'),
        reset: () => set(initialState, false, 'workspace/reset'),
      }),
      { name: 'workspace-ui-storage' },
    ),
  ),
);
```

```ts
// features/workspace/model/useWorkspaceHeaderViewModel.ts
import { useShallow } from 'zustand/react/shallow';
import { useWorkspaceStore } from '../state/workspaceStore';

export function useWorkspaceHeaderViewModel() {
  return useWorkspaceStore(
    useShallow((s) => ({
      sidebarOpen: s.sidebarOpen,
      activeProjectId: s.activeProjectId,
      onToggleSidebar: s.toggleSidebar,
    })),
  );
}
```

```tsx
// features/workspace/ui/WorkspaceHeader.tsx
// Presentational UI ONLY — zero zustand imports
export interface WorkspaceHeaderProps {
  sidebarOpen: boolean;
  activeProjectId: string | null;
  onToggleSidebar: () => void;
}

export function WorkspaceHeader({
  sidebarOpen,
  activeProjectId,
  onToggleSidebar,
}: WorkspaceHeaderProps) {
  return (
    <header className="flex items-center justify-between border-b px-4 py-3">
      <button type="button" onClick={onToggleSidebar} className="rounded border px-3 py-1 text-sm">
        {sidebarOpen ? 'Hide Sidebar' : 'Show Sidebar'}
      </button>
      <span className="text-sm text-slate-600">
        Project: {activeProjectId ?? 'None selected'}
      </span>
    </header>
  );
}
```

---

## 4. Key API Reference

| Export / Hook / Utility | Role | Layer | Notes |
| :--- | :--- | :--- | :--- |
| `create<T>()(...)` | Creates React hook + vanilla store API | `state/` | Use double parentheses `create<T>()(...)` when using TypeScript middleware |
| `useShallow(selector)` | Shallow-compares returned object/array | `model/` | Import from `zustand/react/shallow`; prevents v5 infinite-loop errors |
| `devtools` / `persist` | Redux DevTools & `localStorage` middleware | `state/` | Import from `zustand/middleware` |
| `store.getState()` / `store.setState()` | Imperative read/write outside React | `state/` / tests | Ideal for Vitest `beforeEach(() => useStore.getState().reset())` |
| `createStore` (`zustand/vanilla`) | Framework-free store for DI/Context | `state/` | Wrap in React Context when store must be scoped per-instance or SSR request |

---

## 5. Gotchas & Common Mistakes

- **Returning a new object/array from a selector without `useShallow` in v5:** Because `useSyncExternalStore` checks `Object.is`, `(s) => ({ a: s.a, b: s.b })` creates a new reference every render and triggers an infinite loop (`Maximum update depth exceeded`). Always wrap object/array selectors in `useShallow(...)`.
- **Subscribing to the entire store (`const state = useWorkspaceStore()`):** Re-renders the component on every unrelated store update. Always pass a granular selector.
- **Storing TanStack Query server data in Zustand:** Duplicates cache state, breaks background refetching, and creates stale UI bugs.
- **Calling `useWorkspaceStore` directly in `ui/`:** Couples presentational components to global singleton state; keep store hooks in `model/`.

---

## 6. Layer Fit & Replaceability

Zustand stores live in **`state/`**, and selector hooks (`useShallow`) live in **`model/`**. `ui/` components only receive primitive values and event callbacks as props. Because `ui/` and `domain/` never import `zustand`, you can test `state/` with plain Vitest (`useWorkspaceStore.getState()`), test `ui/` with plain props, and swap Zustand for Redux Toolkit or React Context at the `state/` + `model/` boundary without touching `ui/` or `domain/`.

---

## 7. Official Links & Further Reading

- [Official Docs (zustand.docs.pmnd.rs)](https://zustand.docs.pmnd.rs/)
- Deep dive in this track: [State Management](../13-state-management/README.md) & [Frontend Architecture](../20-frontend-architecture/README.md)
