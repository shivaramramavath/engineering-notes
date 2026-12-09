# Creating & Typing Stores in Zustand v5

- **Topic**: `13-state-management`
- **React version**: React 19.3 (Zustand v5.1)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, Zustand 5.1
- **Bundle / compiler notes**: `zustand` is ~1.1 kB min+gzip with zero external runtime dependencies. React Compiler 1.0 preserves selector stability when selectors are pure top-level functions.

---

## 1. Concept Overview

Zustand v5 models client state as an external, framework-agnostic store (`createStore` from `zustand/vanilla`) paired with a thin React hook (`create` from `zustand`) built on React's `useSyncExternalStore`. Unlike React Context, a Zustand store lives **outside** the React component tree by default—or inside a Ref-backed Context provider when per-request/per-subtree isolation is required.

In TypeScript, creating a typed store uses **curried invocation**: `create<MyState>()((set, get) => ({ ... }))`. That extra `()` is not a quirk; it solves a fundamental TypeScript limitation where partial type-parameter inference does not allow specifying `TState` explicitly while letting middleware (`devtools`, `persist`, `immer`) infer their mutator types automatically.

```mermaid
flowchart LR
    Domain["domain/ (Pure TS Types & Rules)"] --> State["state/ (Zustand Store via create<State>()(...))"]
    State --> Model["model/ (useViewModel subscribes via selectors)"]
    Model -->|Plain props & callbacks| UI["ui/ (Presentational Components ONLY)"]
```

In our layered architecture:
- **`domain/`** defines pure TypeScript entities, invariants, and validation schemas.
- **`state/`** instantiates the typed Zustand store (`create<StoreState>()(...)` or `createStore<StoreState>()(...)`).
- **`model/`** subscribes to slices of the store via selectors and maps them into props for `ui/`.
- **`ui/`** receives plain props and event callbacks—it **never** imports Zustand or the store.

---

## 2. Key Mechanics & Architecture

### Why Currying `create<State>()(...)` Is Mandatory in TypeScript

When you call `create((set) => ({ count: 0 }))` without explicit generics, TypeScript infers the state type from the return value. That breaks as soon as:
1. State includes union types (`status: 'idle' | 'loading' | 'error'`), nullable fields (`user: User | null`), or empty arrays (`items: CartItem[]`).
2. You wrap the initializer in middleware like `devtools` or `persist`, which transform `set` and `get` signatures via mutator tuples.

Currying splits the type parameter list into two stages:
1. `create<WorkspaceState>()` fixes `T` (your store interface).
2. `((set, get) => ...)` lets TypeScript infer the middleware mutators (`Mos`) without requiring you to manually annotate `set` and `get`.

### `create` vs. `createStore` (Singleton vs. Factory)

| API | Package | Returns | Best Used For |
| :--- | :--- | :--- | :--- |
| `create<T>()(...)` | `zustand` | React hook (`UseBoundStore<StoreApi<T>>`) | Client-only SPA global UI state (theme, sidebar, modals) |
| `createStore<T>()(...)` | `zustand/vanilla` | Vanilla `StoreApi<T>` (`getState`, `setState`, `subscribe`) | SSR-safe per-request stores, dependency-injected stores, unit tests |

### Technical Characteristics Table

| Characteristic | Behavior in Zustand v5 + React 19.3 |
| :--- | :--- |
| **Execution Phase** | Store updates (`set`) execute synchronously in event handlers/effects; React schedules re-renders via `useSyncExternalStore`. |
| **Batching Semantics** | Multiple `set()` calls inside a React 19 event handler or async microtask are batched by React's [Automatic Batching](../GLOSSARY.md#a). |
| **StrictMode Behavior** | Double-invocation of render/effects does not duplicate stores if factory stores are held in `useRef` or created at module scope. |
| **React Compiler Impact** | Pure selectors and `ui/` components receiving primitive props are auto-memoized by React Compiler 1.0 without manual `React.memo`. |

---

## 3. Real-World Code Examples

### 3.1 Basic: Curried Store Creation with Separated State & Actions

```ts
// src/features/workspace/state/useLayoutStore.ts
import { create } from 'zustand';

interface LayoutData {
  sidebarOpen: boolean;
  activePanel: 'files' | 'search' | 'git';
}

interface LayoutActions {
  toggleSidebar: () => void;
  setActivePanel: (panel: LayoutData['activePanel']) => void;
  reset: () => void;
}

export type LayoutState = LayoutData & LayoutActions;

const initialData: LayoutData = {
  sidebarOpen: true,
  activePanel: 'files',
};

export const useLayoutStore = create<LayoutState>()((set) => ({
  ...initialData,
  toggleSidebar: () =>
    set((state) => ({ sidebarOpen: !state.sidebarOpen })),
  setActivePanel: (activePanel) => set({ activePanel }),
  reset: () => set(initialData),
}));
```

### 3.2 Realistic: Layered `domain/` + `state/` + `model/` + `ui/`

```ts
// src/features/filter/domain/filterRules.ts
export type SortDirection = 'asc' | 'desc';

export interface FilterCriteria {
  query: string;
  onlyActive: boolean;
  sortDir: SortDirection;
}

export function normalizeQuery(raw: string): string {
  return raw.trim().toLowerCase();
}
```

```ts
// src/features/filter/state/useFilterStore.ts
import { create } from 'zustand';
import { normalizeQuery, type FilterCriteria, type SortDirection } from '../domain/filterRules';

interface FilterStore extends FilterCriteria {
  setQuery: (raw: string) => void;
  toggleOnlyActive: () => void;
  setSortDir: (dir: SortDirection) => void;
}

export const useFilterStore = create<FilterStore>()((set) => ({
  query: '',
  onlyActive: false,
  sortDir: 'asc',
  setQuery: (raw) => set({ query: normalizeQuery(raw) }),
  toggleOnlyActive: () => set((s) => ({ onlyActive: !s.onlyActive })),
  setSortDir: (sortDir) => set({ sortDir }),
}));
```

```tsx
// src/features/filter/model/useFilterViewModel.ts
import { useFilterStore } from '../state/useFilterStore';

export function useFilterViewModel() {
  const query = useFilterStore((s) => s.query);
  const onlyActive = useFilterStore((s) => s.onlyActive);
  const setQuery = useFilterStore((s) => s.setQuery);
  const toggleOnlyActive = useFilterStore((s) => s.toggleOnlyActive);

  return {
    query,
    onlyActive,
    onQueryChange: setQuery,
    onToggleOnlyActive: toggleOnlyActive,
  };
}
```

```tsx
// src/features/filter/ui/FilterBar.tsx
// Zero Zustand imports: pure props in, events out.
interface FilterBarProps {
  query: string;
  onlyActive: boolean;
  onQueryChange: (value: string) => void;
  onToggleOnlyActive: () => void;
}

export function FilterBar({
  query,
  onlyActive,
  onQueryChange,
  onToggleOnlyActive,
}: FilterBarProps) {
  return (
    <div role="search" aria-label="Item filters">
      <input
        type="search"
        value={query}
        onChange={(e) => onQueryChange(e.target.value)}
        placeholder="Filter items..."
      />
      <label>
        <input
          type="checkbox"
          checked={onlyActive}
          onChange={onToggleOnlyActive}
        />
        Active only
      </label>
    </div>
  );
}
```

### 3.3 Edge Case: SSR-Safe Store Factory with React 19 `<Context value={...}>`

Module-level singletons leak state across concurrent SSR requests. Use `createStore` (`zustand/vanilla`) + React 19 `<Context value={...}>` in `model/`:

```tsx
// src/features/wizard/state/createWizardStore.ts
import { createStore } from 'zustand/vanilla';

export interface WizardState {
  step: number;
  nextStep: () => void;
  prevStep: () => void;
}

export type WizardStoreApi = ReturnType<typeof createWizardStore>;

export function createWizardStore(initialStep = 1) {
  return createStore<WizardState>()((set) => ({
    step: initialStep,
    nextStep: () => set((s) => ({ step: Math.min(3, s.step + 1) })),
    prevStep: () => set((s) => ({ step: Math.max(1, s.step - 1) })),
  }));
}
```

```tsx
// src/features/wizard/model/WizardProvider.tsx
import { createContext, useContext, useRef, type ReactNode } from 'react';
import { useStore } from 'zustand';
import { createWizardStore, type WizardState, type WizardStoreApi } from '../state/createWizardStore';

const WizardStoreContext = createContext<WizardStoreApi | null>(null);

export function WizardProvider({
  initialStep = 1,
  children,
}: {
  initialStep?: number;
  children: ReactNode;
}) {
  const storeRef = useRef<WizardStoreApi | null>(null);
  if (storeRef.current === null) {
    storeRef.current = createWizardStore(initialStep);
  }
  return <WizardStoreContext value={storeRef.current}>{children}</WizardStoreContext>;
}

export function useWizardStore<T>(selector: (state: WizardState) => T): T {
  const store = useContext(WizardStoreContext);
  if (!store) {
    throw new Error('useWizardStore must be used inside <WizardProvider>');
  }
  return useStore(store, selector);
}
```

### 3.4 Failure Mode & Fix: Missing Curried `()` With Middleware

```ts
// BAD: TypeScript fails to infer `set` and `get` or loses union types
// TS2558 / implicit any on `set` when mixing explicit generic with middleware
import { create } from 'zustand';
import { devtools } from 'zustand/middleware';

interface CounterState {
  count: number;
  inc: () => void;
}

// ❌ Non-curried call with explicit generic + middleware causes type errors
// export const useBadStore = create<CounterState>(devtools((set) => ({ ... })));

// ✅ Curried call preserves both CounterState and devtools mutator types
export const useCounterStore = create<CounterState>()(
  devtools(
    (set) => ({
      count: 0,
      inc: () => set((s) => ({ count: s.count + 1 }), undefined, 'counter/inc'),
    }),
    { name: 'CounterStore' }
  )
);
```

**Observed TypeScript check output (`tsc --noEmit`):**

```text
src/features/counter/state/useBadStore.ts:8:47 - error TS2345: Argument of type 'StateCreator<CounterState, [], [["zustand/devtools", never]]>' is not assignable to parameter of type 'StateCreator<CounterState, [], []>'.
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Importing `useLayoutStore` directly inside `ui/` | Couples presentational JSX to global state and breaks props-only testing | Subscribe in `model/` (`useViewModel`) and pass plain props + callbacks to `ui/` |
| Writing `create<State>((set) => ...)` without curried `()` | TypeScript cannot infer middleware mutator tuples alongside explicit `State` | Always use curried `create<State>()(...)` |
| Storing server/API cache inside Zustand | Duplicates TanStack Query caching, stale-while-revalidate, and deduplication | Keep server data in `api/` + TanStack Query; keep UI/session state in `state/` |
| Creating `createStore()` inside render without `useRef` | Re-creates a fresh store on every re-render, wiping all state | Store the `StoreApi` instance in `useRef` or at module scope |
| Calling `set(newState, true)` (replace flag) accidentally | Passing `true` as second arg wipes all actions from the store | Omit second arg (`false` default) or spread `actions` when replacing |
| Typing `state` and `actions` in one unseparated interface without reset baseline | `reset()` becomes verbose and error-prone as fields grow | Separate `Data` and `Actions` interfaces and spread `initialData` in `reset` |

---

## 5. React Internals: Beneath the Abstraction

Inside `zustand`, `create` delegates to `createStore` (`zustand/vanilla`) to build a closure holding `state` and a `Set<Listener>` of subscribers. React integration is a ~15-line wrapper around `React.useSyncExternalStore`:

1. **Snapshot Phase ([Render Phase](../GLOSSARY.md#r))**: `useSyncExternalStore(api.subscribe, () => selector(api.getState()), () => selector(api.getInitialState()))` reads the current slice during render.
2. **Tearing Protection**: In [Concurrent React](../GLOSSARY.md#c), if a store mutates mid-render between fiber yields, `useSyncExternalStore` detects the snapshot mismatch before commit and restarts the render synchronously so all components see a consistent store version.
3. **Hook Dispatcher**: Because `useStore` calls `useSyncExternalStore` unconditionally, it obeys the [Hook Dispatcher](../GLOSSARY.md#h) rules—never call `useMyStore` conditionally inside `ui/` or `model/`.

---

## 6. Performance, Bundling & React Compiler

- **Zero Provider Overhead**: Module-level `create<T>()(...)` stores require no `<Provider>` wrapper, avoiding tree-wide Context propagation.
- **Tree-Shaking**: Importing `create` from `'zustand'` and `createStore` from `'zustand/vanilla'` allows Vite 8 (Rolldown) to tree-shake unused middleware (`zustand/middleware`).
- **React Compiler 1.0**: React Compiler automatically memoizes callback props constructed in `model/` and JSX in `ui/`. Keep `ui/` pure so the compiler can skip re-rendering unchanged subtrees.

---

## 7. Accessibility (a11y) & Usability

- State stores should model semantic UI states (e.g., `status: 'idle' | 'submitting' | 'error'`, `announcement: string`) so `model/` can map them to `aria-busy`, `aria-invalid`, and `aria-live="polite"` attributes in `ui/`.
- Avoid storing DOM focus refs inside Zustand; manage focus imperatively inside `ui/` or `shared/dom-hooks` using React 19 `ref` props.

---

## 8. Testing & Verification Patterns

### 8.1 `state/` Unit Test (No React, No DOM)

```ts
// src/features/filter/state/useFilterStore.test.ts
import { beforeEach, describe, expect, it } from 'vitest';
import { useFilterStore } from './useFilterStore';

describe('useFilterStore', () => {
  beforeEach(() => {
    useFilterStore.setState({ query: '', onlyActive: false, sortDir: 'asc' });
  });

  it('normalizes query strings using domain rules', () => {
    useFilterStore.getState().setQuery('  React 19  ');
    expect(useFilterStore.getState().query).toBe('react 19');
  });
});
```

### 8.2 `ui/` Props-Only Test (Zero Store, Zero Providers)

```tsx
// src/features/filter/ui/FilterBar.test.tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { describe, expect, it, vi } from 'vitest';
import { FilterBar } from './FilterBar';

describe('FilterBar', () => {
  it('emits query changes via callback prop', async () => {
    const user = userEvent.setup();
    const onQueryChange = vi.fn();

    render(
      <FilterBar
        query=""
        onlyActive={false}
        onQueryChange={onQueryChange}
        onToggleOnlyActive={vi.fn()}
      />
    );

    await user.type(screen.getByPlaceholderText('Filter items...'), 'a');
    expect(onQueryChange).toHaveBeenCalledWith('a');
  });
});
```

**Observed Vitest output (`vitest run`):**

```text
 ✓ src/features/filter/state/useFilterStore.test.ts (1 test) 4ms
 ✓ src/features/filter/ui/FilterBar.test.tsx (1 test) 24ms

 Test Files  2 passed (2)
      Tests  2 passed (2)
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React / Zustand Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17 + Zustand v3/v4** | Used custom `use-sync-external-store/shim` for React 17 compatibility | Upgrade to React 18/19 to drop shim overhead |
| **React 18 + Zustand v4** | `create(fn)` accepted optional `equalityFn` as 2nd arg | Deprecated in v5; move equality checks to `useShallow` |
| **React 19.3 + Zustand v5.1** | Native `useSyncExternalStore`; dropped React <18; `create<T>()(...)` standard | Replace `createWithEqualityFn` or 2nd-arg equality with `useShallow` from `zustand/react/shallow` |

---

## 10. Security & Hardening

- **SSR Cross-Request Isolation**: Never store authenticated user tokens or request-scoped data in a module-level `create()` singleton during SSR; always use a per-request `createStore()` factory inside `<Context value={...}>`.
- **Safe `setState` Replacement**: Never pass untrusted JSON payloads directly to `store.setState(payload, true)`, as it can overwrite action functions and break store invariants. Validate external inputs with Zod in `domain/` first.

---

## 11. Real-World Case Study

In a multi-tenant SaaS dashboard running React 19.3 with SSR streaming, a team initially created `useTenantStore = create<TenantState>()(...)` at module scope. During load testing, concurrent SSR requests leaked Tenant A's theme and active workspace ID into Tenant B's HTML response.

**Fix:** They converted `useTenantStore` into a `createTenantStore(initialTenant)` factory in `state/`, instantiated it per request inside `useRef` in `model/TenantStoreProvider.tsx` using React 19 `<TenantContext value={storeRef.current}>`, and kept all `ui/` components strictly prop-driven. Cross-request leakage dropped to zero, and `ui/` tests remained provider-free.

---

## 12. Interview Q&A

<details>
<summary>1. Why does Zustand require the curried <code>create&lt;State&gt;()(...)</code> syntax in TypeScript?</summary>

TypeScript does not support partial type argument inference on a single call. Currying separates the explicit state type `T` (first call) from the inferred middleware mutator tuple `Mos` (second call), allowing `devtools`, `persist`, and `immer` to type `set` and `get` automatically.
</details>

<details>
<summary>2. What is the difference between <code>create</code> from <code>zustand</code> and <code>createStore</code> from <code>zustand/vanilla</code>?</summary>

`create` returns a React hook bound to a store instance, whereas `createStore` returns a framework-agnostic `StoreApi<T>` (`getState`, `setState`, `subscribe`). Use `createStore` for SSR-safe Context factories, dependency injection, or non-React modules.
</details>

<details>
<summary>3. Why shouldn't <code>ui/</code> components import Zustand stores directly?</summary>

Importing stores inside `ui/` couples presentation to global state, forces every unit test to mock or reset global stores, and violates layer boundaries. Subscribing in `model/` and passing props to `ui/` keeps `ui/` pure and trivially testable.
</details>

<details>
<summary>4. How does Zustand v5 integrate with React 19's concurrent rendering?</summary>

Zustand v5 uses React's native `useSyncExternalStore` hook. If a store mutates during an interrupted concurrent render, `useSyncExternalStore` detects the snapshot change and forces a synchronous re-render to prevent UI tearing.
</details>

<details>
<summary>5. How do you reset a typed Zustand store cleanly without erasing its actions?</summary>

Split the store type into `Data` and `Actions`, define `const initialData: Data = { ... }`, and implement `reset: () => set(initialData)`. Calling `set(initialData)` merges only data keys and leaves action functions intact.
</details>

<details>
<summary>6. What happens if you call <code>createStore()</code> directly inside a React component body without <code>useRef</code>?</summary>

A brand-new store instance is created on every render, resetting all state and breaking subscriptions. Always wrap factory creation in `useRef` (initializing lazily when `ref.current === null`) or `useState(() => createStore())`.
</details>

<details>
<summary>7. Should TanStack Query server data be copied into a typed Zustand store?</summary>

No. TanStack Query already manages caching, background refetching, deduplication, and `gcTime`. Copying server responses into Zustand creates stale-data synchronization bugs. Keep server state in `api/` + `model/` via TanStack Query, and client UI state in Zustand.
</details>

<details>
<summary>8. How do you pass a vanilla store through React 19 Context without legacy <code>.Provider</code>?</summary>

Create `const StoreContext = createContext<StoreApi<T> | null>(null)` and render `<StoreContext value={storeRef.current}>{children}</StoreContext>`. React 19 supports rendering `<Context>` directly as a provider.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Split Data & Actions in a Notification Preferences Store</summary>

Create `useNotificationPrefsStore` with `emailEnabled: boolean`, `pushEnabled: boolean`, `toggleEmail()`, `togglePush()`, and `reset()`. Ensure `reset()` restores initial booleans without overwriting actions.

**Solution:**
```ts
import { create } from 'zustand';

interface NotificationPrefsData {
  emailEnabled: boolean;
  pushEnabled: boolean;
}

interface NotificationPrefsActions {
  toggleEmail: () => void;
  togglePush: () => void;
  reset: () => void;
}

type NotificationPrefsState = NotificationPrefsData & NotificationPrefsActions;

const initialData: NotificationPrefsData = {
  emailEnabled: true,
  pushEnabled: false,
};

export const useNotificationPrefsStore = create<NotificationPrefsState>()((set) => ({
  ...initialData,
  toggleEmail: () => set((s) => ({ emailEnabled: !s.emailEnabled })),
  togglePush: () => set((s) => ({ pushEnabled: !s.pushEnabled })),
  reset: () => set(initialData),
}));
```
</details>

<details>
<summary>Exercise 2 (Easy): Build a Pure <code>ui/</code> Toggle Panel From Store Props</summary>

Write a `NotificationPrefsPanel` component in `ui/` that accepts `emailEnabled`, `pushEnabled`, `onToggleEmail`, and `onTogglePush` with zero Zustand imports.

**Solution:**
```tsx
interface NotificationPrefsPanelProps {
  emailEnabled: boolean;
  pushEnabled: boolean;
  onToggleEmail: () => void;
  onTogglePush: () => void;
}

export function NotificationPrefsPanel({
  emailEnabled,
  pushEnabled,
  onToggleEmail,
  onTogglePush,
}: NotificationPrefsPanelProps) {
  return (
    <fieldset>
      <legend>Notification Preferences</legend>
      <label>
        <input type="checkbox" checked={emailEnabled} onChange={onToggleEmail} />
        Email alerts
      </label>
      <label>
        <input type="checkbox" checked={pushEnabled} onChange={onTogglePush} />
        Push notifications
      </label>
    </fieldset>
  );
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Convert a Module Singleton to an SSR-Safe Store Factory</summary>

Refactor a global `useTabsStore` into `createTabsStore(defaultTab)` using `zustand/vanilla` and a React 19 `<TabsContext value={...}>` provider in `model/`.

**Solution:**
```tsx
import { createContext, useContext, useRef, type ReactNode } from 'react';
import { createStore } from 'zustand/vanilla';
import { useStore } from 'zustand';

interface TabsState {
  activeTab: string;
  setActiveTab: (tab: string) => void;
}

const createTabsStore = (defaultTab: string) =>
  createStore<TabsState>()((set) => ({
    activeTab: defaultTab,
    setActiveTab: (activeTab) => set({ activeTab }),
  }));

type TabsStoreApi = ReturnType<typeof createTabsStore>;
const TabsContext = createContext<TabsStoreApi | null>(null);

export function TabsProvider({ defaultTab, children }: { defaultTab: string; children: ReactNode }) {
  const ref = useRef<TabsStoreApi | null>(null);
  if (!ref.current) ref.current = createTabsStore(defaultTab);
  return <TabsContext value={ref.current}>{children}</TabsContext>;
}

export function useTabsStore<T>(selector: (s: TabsState) => T): T {
  const api = useContext(TabsContext);
  if (!api) throw new Error('Missing TabsProvider');
  return useStore(api, selector);
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Write a View-Model Hook Connecting Store & UI</summary>

Create `useNotificationPrefsViewModel()` in `model/` that subscribes to `useNotificationPrefsStore` and returns props matching `NotificationPrefsPanelProps`.

**Solution:**
```ts
import { useNotificationPrefsStore } from '../state/useNotificationPrefsStore';

export function useNotificationPrefsViewModel() {
  const emailEnabled = useNotificationPrefsStore((s) => s.emailEnabled);
  const pushEnabled = useNotificationPrefsStore((s) => s.pushEnabled);
  const toggleEmail = useNotificationPrefsStore((s) => s.toggleEmail);
  const togglePush = useNotificationPrefsStore((s) => s.togglePush);

  return {
    emailEnabled,
    pushEnabled,
    onToggleEmail: toggleEmail,
    onTogglePush: togglePush,
  };
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Enforcing Domain Validation Inside a Typed Store</summary>

Create a `domain/` validator for a pagination store (`page >= 1`, `pageSize` in `[10, 25, 50]`) and wire it into `create<PaginationState>()(...)` so invalid inputs clamp safely.

**Solution:**
```ts
// domain/pagination.ts
export type PageSize = 10 | 25 | 50;

export function clampPage(page: number): number {
  return Number.isFinite(page) && page >= 1 ? Math.floor(page) : 1;
}

// state/usePaginationStore.ts
import { create } from 'zustand';
import { clampPage, type PageSize } from '../domain/pagination';

interface PaginationState {
  page: number;
  pageSize: PageSize;
  setPage: (page: number) => void;
  setPageSize: (size: PageSize) => void;
}

export const usePaginationStore = create<PaginationState>()((set) => ({
  page: 1,
  pageSize: 25,
  setPage: (page) => set({ page: clampPage(page) }),
  setPageSize: (pageSize) => set({ pageSize, page: 1 }),
}));
```
</details>

<details>
<summary>Exercise 6 (Hard): Unit-Testing a Store Factory Without React</summary>

Write a Vitest suite verifying that two `createTabsStore` instances created in parallel remain completely isolated.

**Solution:**
```ts
import { describe, expect, it } from 'vitest';
import { createStore } from 'zustand/vanilla';

const createTabsStore = (defaultTab: string) =>
  createStore<{ activeTab: string; setActiveTab: (t: string) => void }>()((set) => ({
    activeTab: defaultTab,
    setActiveTab: (activeTab) => set({ activeTab }),
  }));

describe('createTabsStore isolation', () => {
  it('keeps independent state per factory instance', () => {
    const reqA = createTabsStore('overview');
    const reqB = createTabsStore('billing');

    reqA.getState().setActiveTab('settings');

    expect(reqA.getState().activeTab).toBe('settings');
    expect(reqB.getState().activeTab).toBe('billing');
  });
});
```
</details>

---

**Navigation:** [← Previous: Signals vs. React State](./07-signals-vs-react-state.md) | [Module Index](./README.md) | [Next: Selectors & Re-render Control →](./09-selectors-and-rerender-control.md)
