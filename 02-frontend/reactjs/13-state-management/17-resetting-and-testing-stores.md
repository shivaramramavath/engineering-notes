# Resetting and Testing Zustand Stores

- **Topic**: `13-state-management`
- **React version**: React 19.3 (`@testing-library/react` v16 async `act()`)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, Zustand 5.1
- **Bundle / compiler notes**: `store.getInitialState()` is built into Zustand v5.1 with zero extra bundle cost; test-only reset registries live in `vitest.setup.ts` and are never bundled into production.

---

## 1. Concept Overview

Because Zustand stores live outside React's component tree, unmounting a component **does not** reset a singleton store. That creates two distinct problems:
1. **Production Logout / Workspace Switch**: When a user signs out, any leftover filters, drafts, or selection state in client stores must be cleanly wiped.
2. **Test Isolation**: If Test A adds items to a store and Test B expects an empty store, Test B will fail intermittently unless stores reset between tests.

In Zustand v5, every store exposes **`store.getInitialState()`**, which returns the exact initial state object produced when the store was created (including actions!). Combining `getInitialState()` with `store.setState(store.getInitialState(), true)` (the `replace: true` flag) restores the store cleanly—without accidentally deleting action functions or keeping stale keys.

```text
Test / Layer Testing Pyramid for Zustand Features:
┌─────────────────────────────────────────────────────────────┐
│ ui/       -> Props-only RTL + axe tests (ZERO store/context)│
├─────────────────────────────────────────────────────────────┤
│ model/    -> renderHook() tests (fresh store or reset hook) │
├─────────────────────────────────────────────────────────────┤
│ state/    -> Direct store.getState() + getInitialState()    │
├─────────────────────────────────────────────────────────────┤
│ domain/   -> Pure TS unit tests (ZERO React, ZERO Zustand)  │
└─────────────────────────────────────────────────────────────┘
```

---

## 2. Key Mechanics & Architecture

1. **Why `replace: true` Matters**:
   - `store.setState(partial)` shallow-merges `partial` into the existing state. If Test A added an optional property `{ errorMessage: "Boom" }` that wasn't present in `initialState` (or was `undefined`), a shallow merge might leave extra keys behind unless `replace: true` is passed: `store.setState(store.getInitialState(), true)`.
2. **Separating `initialData` for In-App `reset()` Actions**:
   - Inside a store's own `reset()` action, calling `set(initialData)` (without `replace: true`) resets all data fields while preserving the action functions, or `set(store.getInitialState(), true)` restores both data and actions.
3. **Automatic Global Reset in Vitest (`vi.mock("zustand")`)**:
   - Zustand's official testing pattern wraps `create` / `createStore` in a Vitest setup file (`__mocks__/zustand.ts` or `vi.mock`), recording every created store's `getInitialState()` in a `Set` and resetting all of them in `afterEach`.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | `store.setState(store.getInitialState(), true)` runs synchronously outside React's render phase. |
| **Batching Semantics** | Multiple resets in `afterEach` happen outside React events; wrap UI-mounted resets in `act()` if a component is still mounted. |
| **StrictMode Behavior** | `getInitialState()` is immutable/idempotent; double-invoking effects in StrictMode does not alter it. |
| **React Compiler Impact** | `ui/` tests require zero Zustand mocks because `ui/` only takes props; React Compiler memoization does not affect store reset mechanics. |

---

## 3. Real-World Code Examples

### Example 1: Clean `reset()` Action Using `getInitialState()`

```ts
// state/filterStore.ts
import { createStore } from "zustand/vanilla";

export interface FilterState {
  search: string;
  status: "all" | "active" | "archived";
  selectedIds: string[];
  setSearch: (search: string) => void;
  setStatus: (status: FilterState["status"]) => void;
  toggleId: (id: string) => void;
  reset: () => void;
}

export const filterStore = createStore<FilterState>()((set, _get, store) => ({
  search: "",
  status: "all",
  selectedIds: [],
  setSearch: (search) => set({ search }),
  setStatus: (status) => set({ status }),
  toggleId: (id) =>
    set((s) => ({
      selectedIds: s.selectedIds.includes(id)
        ? s.selectedIds.filter((x) => x !== id)
        : [...s.selectedIds, id],
    })),
  reset: () => set(store.getInitialState(), true),
}));
```

### Example 2: Testing `state/` Directly in Vitest (Zero React)

```ts
// state/filterStore.test.ts
import { describe, it, expect, beforeEach } from "vitest";
import { filterStore } from "./filterStore";

describe("filterStore", () => {
  beforeEach(() => {
    filterStore.getState().reset();
  });

  it("toggles selected IDs and resets cleanly", () => {
    filterStore.getState().toggleId("item-1");
    filterStore.getState().setSearch("react");

    expect(filterStore.getState().selectedIds).toEqual(["item-1"]);
    expect(filterStore.getState().search).toBe("react");

    filterStore.getState().reset();
    expect(filterStore.getState().selectedIds).toEqual([]);
    expect(filterStore.getState().search).toBe("");
  });
});
```

```text
Output:
 ✓ state/filterStore.test.ts (1 test) 2ms
```

### Example 3: Testing `model/` View-Model with `renderHook` + Pure `ui/` Test

```ts
// model/useFilterViewModel.ts
import { useStore } from "zustand";
import { filterStore } from "../state/filterStore";

export function useFilterViewModel() {
  const search = useStore(filterStore, (s) => s.search);
  const selectedCount = useStore(filterStore, (s) => s.selectedIds.length);
  const setSearch = useStore(filterStore, (s) => s.setSearch);
  const reset = useStore(filterStore, (s) => s.reset);

  return { search, selectedCount, onSearchChange: setSearch, onReset: reset };
}
```

```ts
// model/useFilterViewModel.test.ts
import { renderHook, act } from "@testing-library/react";
import { describe, it, expect, beforeEach } from "vitest";
import { filterStore } from "../state/filterStore";
import { useFilterViewModel } from "./useFilterViewModel";

describe("useFilterViewModel", () => {
  beforeEach(() => {
    filterStore.setState(filterStore.getInitialState(), true);
  });

  it("exposes reactive search and reset handlers", () => {
    const { result } = renderHook(() => useFilterViewModel());

    act(() => {
      result.current.onSearchChange("zustand");
    });
    expect(result.current.search).toBe("zustand");

    act(() => {
      result.current.onReset();
    });
    expect(result.current.search).toBe("");
  });
});
```

### Example 4: Failure Mode — Calling `setState({}, true)` Without Actions

```ts
// ✗ BAD: Passing replace=true with only data wipes out action functions!
filterStore.setState({ search: "", status: "all", selectedIds: [] } as never, true);
filterStore.getState().setSearch("hello"); // TypeError: setSearch is not a function!
```

```ts
// ✓ GOOD: Always pass store.getInitialState() when using replace=true
filterStore.setState(filterStore.getInitialState(), true);
filterStore.getState().setSearch("hello"); // Works!
```

### Example 5: Automatic Store Reset Registry in Vitest Setup

```ts
// test/zustandResetRegistry.ts
import { afterEach, vi } from "vitest";
import type * as ZustandExport from "zustand";
import { act } from "@testing-library/react";

const storeResetFns = new Set<() => void>();

vi.mock("zustand", async () => {
  const actual = await vi.importActual<typeof ZustandExport>("zustand");
  const createUncurried = <T>(stateCreator: ZustandExport.StateCreator<T>) => {
    const store = actual.create(stateCreator);
    const initialState = store.getInitialState();
    storeResetFns.add(() => store.setState(initialState, true));
    return store;
  };
  const create = (<T>(stateCreator?: ZustandExport.StateCreator<T>) =>
    stateCreator ? createUncurried(stateCreator) : createUncurried) as typeof actual.create;

  return { ...actual, create };
});

afterEach(() => {
  act(() => {
    storeResetFns.forEach((resetFn) => resetFn());
  });
});
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Calling `setState(dataOnly, true)` to reset | `replace: true` deletes all action methods from the store. | Use `set(store.getInitialState(), true)` or shallow-merge `set(initialData)` without `true`. |
| Leaving singleton stores dirty between Vitest tests | State from Test A leaks into Test B, causing order-dependent failures. | Reset in `beforeEach`/`afterEach` via `getInitialState()` or use a store-per-test Provider. |
| Mocking Zustand inside `ui/` component tests | Indicates `ui/` is wrongly importing a Zustand store directly. | Keep `ui/` props-only so `ui/` tests need zero Zustand mocks. |
| Mutating nested arrays/objects in `initialData` | If `initialData` is shared by reference and mutated, `getInitialState()` reflects the mutation. | Never mutate state in place; always use immutable updates in `set(...)`. |
| Forgetting `act()` when resetting a store while a component is mounted | React 19 + Vitest warns about state updates outside `act()`. | Unmount in `afterEach` first, or wrap the reset in `act(() => reset())`. |
| Calling `reset()` on 10 stores manually in every logout handler | Easy to miss a newly added store, leaving stale user data. | Register feature stores in a central `resetAllClientStores()` array invoked on sign-out. |

---

## 5. React Internals: Beneath the Abstraction

When `store.setState(store.getInitialState(), true)` runs:
1. Zustand replaces its internal `state` reference directly with `initialState` (no `Object.assign` merge because `replace` is `true`).
2. It notifies all `subscribe` listeners.
3. For any mounted React component using `useStore`, `useSyncExternalStore` runs `selector(api.getState())`, detects the change back to the initial value, and schedules a re-render.
4. Note: `getInitialState()` returns the *exact* object captured once at `createStore` initialization—actions retain their original closure references (`set`, `get`, `store`), so all methods continue working seamlessly.

---

## 6. Performance, Bundling & React Compiler

- **Zero Production Overhead for Test Registries**: Keep `zustandResetRegistry.ts` in `vitest.setup.ts` (`vite.config.ts` `test.setupFiles`), never imported by `src/`.
- **Fast Test Execution**: Testing `state/` stores directly without `renderHook` or JSDOM runs in <1ms per test. Reserve `renderHook` for `model/` integration and `@testing-library/react` for `ui/` props tests.

---

## 7. Accessibility (a11y) & Usability

- When a user clicks a "Reset filters" button in `ui/`, ensure `ui/` announces the reset politely (e.g., `<span role="status" aria-live="polite">` or updating visible filter chips) and keeps focus on the Reset button or moves focus predictably—never leave focus on a removed filter chip!

---

## 8. Testing & Verification Patterns

```tsx
// ui/FilterBar.test.tsx — Props-only UI test + accessibility check
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { describe, it, expect, vi } from "vitest";

interface FilterBarProps {
  search: string;
  selectedCount: number;
  onSearchChange: (value: string) => void;
  onReset: () => void;
}

function FilterBar({ search, selectedCount, onSearchChange, onReset }: FilterBarProps) {
  return (
    <section aria-label="Filters">
      <input
        aria-label="Search items"
        value={search}
        onChange={(e) => onSearchChange(e.target.value)}
      />
      <span>{selectedCount} selected</span>
      <button type="button" onClick={onReset}>
        Reset
      </button>
    </section>
  );
}

describe("FilterBar (UI only)", () => {
  it("invokes callbacks without any store or provider", async () => {
    const onReset = vi.fn();
    render(
      <FilterBar search="abc" selectedCount={2} onSearchChange={vi.fn()} onReset={onReset} />
    );
    await userEvent.click(screen.getByRole("button", { name: "Reset" }));
    expect(onReset).toHaveBeenCalledOnce();
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React / Zustand Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17 + Zustand v3/v4** | No `getInitialState()`; devs had to manually clone an `initialState` object. | Upgrade to Zustand v4.5+/v5.1 to use built-in `store.getInitialState()`. |
| **React 18 + Zustand v4.5** | `store.getInitialState()` introduced primarily for SSR `useSyncExternalStore`. | Safe to reuse `getInitialState()` for `reset()` actions and test cleanup. |
| **React 19.3 + Zustand v5.1** | Async `act()` in `@testing-library/react` v16 + `getInitialState()` standard. | Always `await act(...)` when resetting stores with async effects attached. |

---

## 10. Security & Hardening

- **Logout Store Wipe**: On user sign-out or session expiration, always invoke `reset()` on all user-scoped client stores (cart drafts, saved filter presets, recently viewed items) so a subsequent user on a shared kiosk/browser cannot see the previous user's UI state.

---

## 11. Real-World Case Study

A SaaS analytics app had 14 Zustand stores for chart filters, saved layouts, and notification banners. After adding a "Switch Workspace" feature, users reported seeing Workspace A's selected date range inside Workspace B. The team added a lightweight `registerResettableStore(store)` helper in `state/resetRegistry.ts`. Every feature store registers itself on creation, and `model/useWorkspaceSwitch.ts` calls `resetAllStores()` on workspace change—and Vitest's `afterEach` calls the exact same function.

---

## 12. Interview Q&A

<details>
<summary>1. How do you reset a Zustand v5 store back to its initial state?</summary>

Call `store.setState(store.getInitialState(), true)`. Passing `true` replaces the entire state rather than shallow-merging, while `getInitialState()` preserves all action functions.

</details>

<details>
<summary>2. What happens if you pass `true` as the second argument to `setState` with only data fields?</summary>

It deletes every action function from the store, causing `TypeError: ... is not a function` on the next action call.

</details>

<details>
<summary>3. Why do `ui/` component tests not need Zustand mocks in a layered architecture?</summary>

Because `ui/` components are strictly presentational (props in, events out) and never import Zustand stores. You test `ui/` with plain props and `vi.fn()` callbacks.

</details>

<details>
<summary>4. When should you test a store directly vs via `renderHook`?</summary>

Test `state/` stores directly with `store.getState()` for action logic, invariants, and reset behavior (fastest, zero React). Use `renderHook` on `model/` view-models to verify selector wiring and integration with `api/` fakes.

</details>

<details>
<summary>5. How does the `vi.mock("zustand")` auto-reset pattern work?</summary>

It wraps `create` in `vitest.setup.ts`, captures `store.getInitialState()` in a `Set` whenever a store is created, and calls `store.setState(initialState, true)` for every registered store in `afterEach`.

</details>

<details>
<summary>6. What is the alternative to resetting global stores in tests?</summary>

Using a store factory (`createStore`) + React 19 `<Context value={store}>` provider per test (covered in Note 16), which gives each test its own isolated store instance.

</details>

<details>
<summary>7. Why should `afterEach` store resets be wrapped in `act()` if components are still mounted?</summary>

Resetting a store notifies `useSyncExternalStore` listeners on mounted components, triggering React state updates. Wrapping in `act()` ensures React flushes those updates cleanly before the test finishes.

</details>

<details>
<summary>8. How do you handle resetting multiple stores on user logout in production?</summary>

Maintain a `resettableStores` `Set<() => void>` in `state/resetRegistry.ts`, register each user-scoped store's `() => store.setState(store.getInitialState(), true)`, and call `resetAllStores()` during logout.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Add a `reset()` Action Using `getInitialState()`</summary>

Add a `reset()` method to a `WizardState` store (`step: number`, `title: string`, `next: () => void`, `reset: () => void`).

**Solution:**
```ts
// state/wizardStore.ts
import { createStore } from "zustand/vanilla";

export interface WizardState {
  step: number;
  title: string;
  next: () => void;
  reset: () => void;
}

export const wizardStore = createStore<WizardState>()((set, _get, store) => ({
  step: 1,
  title: "",
  next: () => set((s) => ({ step: s.step + 1 })),
  reset: () => set(store.getInitialState(), true),
}));
```

</details>

<details>
<summary>Exercise 2 (Easy): Write a `beforeEach` Test Reset for `wizardStore`</summary>

Write two Vitest tests verifying `wizardStore` starts at `step: 1` in both tests even after the first test advances `step`.

**Solution:**
```ts
// state/wizardStore.test.ts
import { describe, it, expect, beforeEach } from "vitest";
import { wizardStore } from "./wizardStore";

describe("wizardStore reset", () => {
  beforeEach(() => {
    wizardStore.setState(wizardStore.getInitialState(), true);
  });

  it("advances step", () => {
    wizardStore.getState().next();
    expect(wizardStore.getState().step).toBe(2);
  });

  it("starts fresh at step 1", () => {
    expect(wizardStore.getState().step).toBe(1);
  });
});
```

</details>

<details>
<summary>Exercise 3 (Medium): Build a Production `resetRegistry.ts` for Logout</summary>

Implement `registerStoreReset(fn)` and `resetAllStores()` in `state/resetRegistry.ts`, and wire two stores to it.

**Solution:**
```ts
// state/resetRegistry.ts
const resetters = new Set<() => void>();

export function registerStoreReset(resetFn: () => void): void {
  resetters.add(resetFn);
}

export function resetAllStores(): void {
  resetters.forEach((fn) => fn());
}
```

```ts
// Usage in a store file
import { wizardStore } from "./wizardStore";
import { registerStoreReset } from "./resetRegistry";

registerStoreReset(() => wizardStore.setState(wizardStore.getInitialState(), true));
```

</details>

<details>
<summary>Exercise 4 (Medium): Verify `reset()` Preserves Store Actions</summary>

Write a Vitest test asserting that calling `reset()` restores data fields *and* that calling `next()` afterward still increments `step` to `2`.

**Solution:**
```ts
// state/wizardActions.test.ts
import { describe, it, expect } from "vitest";
import { wizardStore } from "./wizardStore";

describe("wizardStore action preservation", () => {
  it("preserves actions after replace=true reset", () => {
    wizardStore.getState().next();
    wizardStore.getState().reset();
    expect(wizardStore.getState().step).toBe(1);

    wizardStore.getState().next();
    expect(wizardStore.getState().step).toBe(2);
  });
});
```

</details>

<details>
<summary>Exercise 5 (Hard): Factory-Based `createResettableStore` Helper</summary>

Write a helper `createResettableStore(initializer)` that creates a vanilla store, registers it in `resetAllStores()`, and returns it.

**Solution:**
```ts
// state/createResettableStore.ts
import { createStore, type StateCreator } from "zustand/vanilla";
import { registerStoreReset } from "./resetRegistry";

export function createResettableStore<T>(initializer: StateCreator<T>) {
  const store = createStore<T>()(initializer);
  registerStoreReset(() => store.setState(store.getInitialState(), true));
  return store;
}
```

</details>

<details>
<summary>Exercise 6 (Hard): Test a `model/` Hook with `renderHook` and `resetAllStores()`</summary>

Write a `renderHook` test for `useWizardViewModel` that advances the wizard, calls `resetAllStores()` inside `act()`, and asserts the view-model reflects `step === 1`.

**Solution:**
```ts
// model/useWizardViewModel.test.ts
import { renderHook, act } from "@testing-library/react";
import { describe, it, expect } from "vitest";
import { useStore } from "zustand";
import { wizardStore } from "../state/wizardStore";
import { registerStoreReset, resetAllStores } from "../state/resetRegistry";

registerStoreReset(() => wizardStore.setState(wizardStore.getInitialState(), true));

function useWizardViewModel() {
  const step = useStore(wizardStore, (s) => s.step);
  const next = useStore(wizardStore, (s) => s.next);
  return { step, next };
}

describe("useWizardViewModel with resetAllStores", () => {
  it("resets mounted view-model state cleanly", () => {
    const { result } = renderHook(() => useWizardViewModel());
    act(() => result.current.next());
    expect(result.current.step).toBe(2);

    act(() => resetAllStores());
    expect(result.current.step).toBe(1);
  });
});
```

</details>

---

**Navigation:** [← Previous: Store Per Request and Context for SSR and Tests](./16-store-per-request-and-context-for-ssr-and-tests.md) | [Module Index](./README.md) | [Next: Persistence, Migration, and a Storage Interface →](./18-persistence-migration-and-a-storage-interface.md)
