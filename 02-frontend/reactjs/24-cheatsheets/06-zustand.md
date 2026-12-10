# Zustand v5 Cheatsheet

> **Version baseline:** `zustand` v5.1.x | **Layer:** `state/` (store definition) & `model/` (selectors) — NEVER `ui/`, NEVER duplicate TanStack Query server cache

---

## 1. Creating a Typed Store (`state/` Layer)

```ts
// features/workspace/state/useUiPrefsStore.ts
import { create } from 'zustand';

export interface UiPrefsState {
  sidebarOpen: boolean;
  density: 'compact' | 'comfortable';
  toggleSidebar: () => void;
  setDensity: (density: UiPrefsState['density']) => void;
  reset: () => void;
}

export const useUiPrefsStore = create<UiPrefsState>()((set) => ({
  sidebarOpen: true,
  density: 'comfortable',
  toggleSidebar: () => set((s) => ({ sidebarOpen: !s.sidebarOpen })),
  setDensity: (density) => set({ density }),
  reset: () => set({ sidebarOpen: true, density: 'comfortable' }),
}));
```

---

## 2. Selectors & `useShallow` (Zustand v5 Requirement)

Zustand v5 uses React's native `useSyncExternalStore`. Returning a new object/array from a selector without `useShallow` causes an **infinite re-render loop**.

```tsx
import { useShallow } from 'zustand/react/shallow';
import { useUiPrefsStore } from '../state/useUiPrefsStore';

// 1. Atomic primitive selector (only re-renders when `sidebarOpen` changes)
const sidebarOpen = useUiPrefsStore((s) => s.sidebarOpen);

// 2. Action selector (stable reference — never triggers re-renders)
const toggleSidebar = useUiPrefsStore((s) => s.toggleSidebar);

// 3. Multi-property object selector — MUST wrap with `useShallow` in v5!
const { density, setDensity } = useUiPrefsStore(
  useShallow((s) => ({ density: s.density, setDensity: s.setDensity }))
);
```

---

## 3. Middleware: `persist`, `devtools`, `immer`

```ts
import { create } from 'zustand';
import { createJSONStorage, devtools, persist } from 'zustand/middleware';

interface SessionPrefs {
  lastProjectId: string | null;
  setLastProjectId: (id: string | null) => void;
}

export const useSessionPrefsStore = create<SessionPrefs>()(
  devtools(
    persist(
      (set) => ({
        lastProjectId: null,
        setLastProjectId: (lastProjectId) => set({ lastProjectId }),
      }),
      {
        name: 'workspace-session-prefs',
        storage: createJSONStorage(() => sessionStorage),
        partialize: (state) => ({ lastProjectId: state.lastProjectId }),
      }
    ),
    { name: 'SessionPrefsStore' }
  )
);
```

---

## 4. Direct Testing Without React (`state/` Tests)

```ts
import { beforeEach, describe, expect, it } from 'vitest';
import { useUiPrefsStore } from '../state/useUiPrefsStore';

describe('useUiPrefsStore', () => {
  beforeEach(() => useUiPrefsStore.getState().reset());

  it('toggles sidebarOpen', () => {
    expect(useUiPrefsStore.getState().sidebarOpen).toBe(true);
    useUiPrefsStore.getState().toggleSidebar();
    expect(useUiPrefsStore.getState().sidebarOpen).toBe(false);
  });
});
```

---

## 5. Client State vs Server State Boundary

| Data Category | Correct Tool | Layer |
| :--- | :--- | :--- |
| Server entities (users, orders, todos) | **TanStack Query v5** | `api/` + `model/` |
| Shareable filters, pagination, tabs | **`nuqs` / Router search params** | `state/` + `model/` |
| Client-only UI/session/wizard drafts | **Zustand v5** | `state/` + `model/` |
| Ephemeral single-component toggle (`isHovered`) | **`useState`** | `ui/` |

---

**Navigation:** [← Previous: Forms with RHF & Zod](./05-forms-rhf-zod.md) | [Module Index](./README.md) | [Next: Tailwind CSS v4 →](./07-tailwind.md)
