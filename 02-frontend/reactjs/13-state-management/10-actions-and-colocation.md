# Actions & Colocation in Zustand v5

- **Topic**: `13-state-management`
- **React version**: React 19.3 (Zustand v5.1)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, Zustand 5.1
- **Bundle / compiler notes**: Grouping actions under an `actions` namespace keeps a single stable object reference across state updates. External module-level actions allow Vite 8 to code-split rarely used mutation handlers.

---

## 1. Concept Overview

Zustand does not force a separate `dispatch` + `reducer` boilerplate. You can update a store in two idiomatic ways:
1. **Colocated actions inside `create()`**: Functions defined alongside state using `set` and `get`, optionally grouped under `state.actions`.
2. **External (module-level) actions**: Standalone functions calling `useStore.setState(...)` and `useStore.getState()` outside `create()`.

Grouping colocated actions inside an `actions` object (`useCartStore((s) => s.actions)`) is a widely adopted pattern because **action references never change**—selecting `s.actions` subscribes your `model/` hook to zero data mutations and never triggers re-renders.

```mermaid
flowchart LR
    subgraph Colocated["Option A: Colocated actions namespace"]
        StoreA["state/ Store { items, actions: { add, remove } }"] -->|Stable reference| ModelA["model/ useViewModel"]
    end
    subgraph External["Option B: External module-level actions"]
        StoreB["state/ Store { items }"] --> ActionsB["state/cartActions.ts (useCartStore.setState)"]
        ActionsB -->|Tree-shakeable imports| ModelB["model/ useViewModel"]
    end
    ModelA --> UI["ui/ Pure Props & Callbacks"]
    ModelB --> UI
```

In our layered architecture:
- **`domain/`** holds pure state transition helpers (e.g., `addCartItem(items, item)`).
- **`state/`** defines the store and its colocated or external actions.
- **`model/`** selects `actions` (or imports external actions) and passes event callbacks to `ui/`.
- **`ui/`** invokes callback props like `onAddItem()`—never `store.actions` or `setState`.

---

## 2. Key Mechanics & Architecture

### Colocated `actions` Object vs. External Actions

| Dimension | Colocated `actions: { ... }` | External `useStore.setState` Actions |
| :--- | :--- | :--- |
| **Bundle / Code Splitting** | All actions bundled with the store chunk | Unused actions can be tree-shaken or lazy-loaded |
| **Resetting State** | `set(initialData)` preserves `actions` automatically | `set(initialData, true)` is safe if store holds data only |
| **Subscription Stability** | `useStore((s) => s.actions)` never re-renders | Direct function import—zero hook subscription needed |
| **SSR / Factory Stores** | Works naturally inside `createStore()` factories | Requires passing `storeApi` as a parameter |

### Technical Characteristics Table

| Characteristic | Behavior in Zustand v5 + React 19.3 |
| :--- | :--- |
| **Execution Phase** | Actions run in event handlers or effects, never during the [Render Phase](../GLOSSARY.md#r). |
| **Batching Semantics** | Sequential `set()` calls inside a single event handler batch into one React commit. |
| **StrictMode Behavior** | Action definitions are created once per store instance; StrictMode double-renders do not re-create `actions`. |
| **React Compiler Impact** | Because `s.actions` has a constant object identity, React Compiler 1.0 treats `actions.add` as a stable dependency automatically. |

---

## 3. Real-World Code Examples

### 3.1 Basic: Colocated `actions` Namespace

```ts
// src/features/counter/state/useStepStore.ts
import { create } from 'zustand';

interface StepData {
  step: number;
  maxStep: number;
}

interface StepActions {
  next: () => void;
  prev: () => void;
  reset: () => void;
}

interface StepStore extends StepData {
  actions: StepActions;
}

const initialData: StepData = { step: 1, maxStep: 4 };

export const useStepStore = create<StepStore>()((set) => ({
  ...initialData,
  actions: {
    next: () => set((s) => ({ step: Math.min(s.maxStep, s.step + 1) })),
    prev: () => set((s) => ({ step: Math.max(1, s.step - 1) })),
    reset: () => set(initialData),
  },
}));

// Convenience hook in state/ or model/
export const useStepActions = () => useStepStore((s) => s.actions);
```

### 3.2 Realistic: `domain/` Transition Rules + `state/` Actions + `model/` + `ui/`

```ts
// src/features/cart/domain/cartTransitions.ts
export interface CartItem {
  sku: string;
  name: string;
  qty: number;
}

export function addOrIncrementItem(items: CartItem[], next: Omit<CartItem, 'qty'>): CartItem[] {
  const existing = items.find((i) => i.sku === next.sku);
  if (existing) {
    return items.map((i) => (i.sku === next.sku ? { ...i, qty: i.qty + 1 } : i));
  }
  return [...items, { ...next, qty: 1 }];
}
```

```ts
// src/features/cart/state/useCartStore.ts
import { create } from 'zustand';
import { addOrIncrementItem, type CartItem } from '../domain/cartTransitions';

interface CartStore {
  items: CartItem[];
  actions: {
    addItem: (item: Omit<CartItem, 'qty'>) => void;
    clear: () => void;
  };
}

export const useCartStore = create<CartStore>()((set) => ({
  items: [],
  actions: {
    addItem: (item) =>
      set((state) => ({ items: addOrIncrementItem(state.items, item) })),
    clear: () => set({ items: [] }),
  },
}));
```

```ts
// src/features/cart/model/useCartToolbarViewModel.ts
import { useCartStore } from '../state/useCartStore';

export function useCartToolbarViewModel() {
  const itemCount = useCartStore((s) => s.items.reduce((sum, i) => sum + i.qty, 0));
  const { addItem, clear } = useCartStore((s) => s.actions);

  return {
    itemCount,
    onQuickAddSample: () => addItem({ sku: 'SKU-1', name: 'Mechanical Keycap' }),
    onClearCart: clear,
  };
}
```

```tsx
// src/features/cart/ui/CartToolbar.tsx
interface CartToolbarProps {
  itemCount: number;
  onQuickAddSample: () => void;
  onClearCart: () => void;
}

export function CartToolbar({ itemCount, onQuickAddSample, onClearCart }: CartToolbarProps) {
  return (
    <div role="toolbar" aria-label="Cart actions">
      <span>Items: {itemCount}</span>
      <button type="button" onClick={onQuickAddSample}>Add Keycap</button>
      <button type="button" onClick={onClearCart} disabled={itemCount === 0}>
        Clear
      </button>
    </div>
  );
}
```

### 3.3 Edge Case: External Actions for Tree-Shaking & Code Splitting

When an admin action (e.g., `exportAuditLog`) pulls in a heavy library, keep it outside `create()` so normal users never download it:

```ts
// src/features/audit/state/useAuditStore.ts
import { create } from 'zustand';

export interface AuditEntry {
  id: string;
  message: string;
}

export const useAuditStore = create<{ entries: AuditEntry[] }>()(() => ({
  entries: [],
}));
```

```ts
// src/features/audit/state/auditExternalActions.ts
import { useAuditStore, type AuditEntry } from './useAuditStore';

export function appendAuditEntry(entry: AuditEntry): void {
  useAuditStore.setState((s) => ({ entries: [...s.entries, entry] }));
}

export function clearAuditEntries(): void {
  useAuditStore.setState({ entries: [] });
}
```

### 3.4 Failure Mode & Fix: Replacing State Wipes Colocated Actions

```ts
// ❌ FAILURE MODE: passing `true` as 2nd arg replaces the entire store object,
// deleting `actions`! Subsequent `useStepStore.getState().actions.next()` throws TypeError.
const brokenReset = () => useStepStore.setState({ step: 1, maxStep: 4 } as never, true);

// ✅ FIX: omit the replace flag (defaults to false, shallow-merging data keys only)
const safeReset = () => useStepStore.setState({ step: 1, maxStep: 4 });
```

**Observed Vitest error when `replace = true` wipes `actions`:**

```text
TypeError: Cannot read properties of undefined (reading 'next')
 ❯ src/features/counter/state/useStepStore.test.ts:14:38
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Destructuring `actions` inside `ui/` (`useCartStore((s) => s.actions)`) | Leaks Zustand dependency into presentational components | Extract `actions` in `model/` and pass plain callbacks (`onClear`) to `ui/` |
| Returning `useStore((s) => ({ inc: s.inc, dec: s.dec }))` without `useShallow` | Creates a fresh object every snapshot, triggering Zustand v5 infinite loop | Group them once in `actions: { inc, dec }` inside `create()` and select `s.actions` |
| Calling `set(initialState, true)` on a store with colocated actions | Full replacement deletes all action functions from the store | Use `set(initialData)` (shallow merge) or separate external actions |
| Writing complex domain math directly inside `set((s) => ...)` | Mixes business rules with store plumbing, making pure unit testing harder | Put pure transition functions in `domain/` and call them from `state/` actions |
| Calling actions during component render | Mutates external store mid-render, causing React 19 tearing/infinite loops | Trigger actions only in event handlers, effects, or async callbacks |
| Using external singleton actions (`useStore.setState`) with SSR factory stores | External actions bind to a global singleton instead of the per-request store | Colocate actions inside `createStore()` for SSR-safe factory stores |

---

## 5. React Internals: Beneath the Abstraction

When you select `useCartStore((s) => s.actions)`, Zustand's `useSyncExternalStore` calls `selector(api.getState())` whenever `set()` runs:
1. `set({ items: [...] })` shallow-merges `{ items }` into the store object: `nextState = Object.assign({}, state, partial)`.
2. Because `actions` was not overwritten, `Object.is(prevState.actions, nextState.actions)` is **`true`**.
3. `useSyncExternalStore` sees an identical snapshot reference and **bails out** of scheduling a re-render for any component that only subscribed to `s.actions`.

---

## 6. Performance, Bundling & React Compiler

- **Zero Re-render Cost for Action Subscribers:** A `model/` hook that only needs `actions` (`useStepActions()`) never re-renders when `step` changes.
- **Bundle Splitting:** External actions (`state/auditActions.ts`) can be dynamically imported (`const { exportCsv } = await import('./auditActions')`) in `model/` event handlers, keeping initial bundle size minimal.
- **React Compiler 1.0:** Stable function references inside `s.actions` mean callbacks passed from `model/` to `ui/` do not churn, maximizing React Compiler's automatic memoization.

---

## 7. Accessibility (a11y) & Usability

- Disabled states (e.g., `disabled={itemCount === 0}`) should be computed in `model/` or `ui/` from store data, while actions guard against invalid state transitions in `state/`/`domain/` (so keyboard/assistive-tech double-activations cannot corrupt state).
- Expose clear action names in `model/` (`onClearCart`, `onAddItem`) that pair naturally with `aria-label` descriptions in `ui/`.

---

## 8. Testing & Verification Patterns

### 8.1 Testing `domain/` Transitions + `state/` Actions

```ts
// src/features/cart/state/useCartStore.test.ts
import { beforeEach, describe, expect, it } from 'vitest';
import { useCartStore } from './useCartStore';

describe('useCartStore actions', () => {
  beforeEach(() => {
    useCartStore.getState().actions.clear();
  });

  it('increments quantity when adding an existing SKU', () => {
    const { addItem } = useCartStore.getState().actions;
    addItem({ sku: 'A1', name: 'Cable' });
    addItem({ sku: 'A1', name: 'Cable' });

    expect(useCartStore.getState().items).toEqual([
      { sku: 'A1', name: 'Cable', qty: 2 },
    ]);
  });
});
```

**Observed Vitest output (`vitest run`):**

```text
 ✓ src/features/cart/state/useCartStore.test.ts (1 test) 5ms

 Test Files  1 passed (1)
      Tests  1 passed (1)
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React / Zustand Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **Zustand v3/v4** | Both colocated actions and `useStore.setState` external actions supported | No breaking changes to action syntax in v5 |
| **Zustand v5.1** | `setState(partial, true)` TypeScript overload strictly types full-state replacement | Keep `actions` safe by avoiding `replace: true` on mixed data+action stores |
| **React 19.3** | Actions inside `<form action={...}>` or `useTransition` batch cleanly with Zustand `set` | Dispatch Zustand actions from `model/` callbacks or React 19 `onClick`/`action` handlers |

---

## 10. Security & Hardening

- **Idempotency & Bounds Checking:** Validate action arguments (e.g., positive quantities, allowed enum values) in `domain/` helpers before `set()` commits them to the store.
- **No Unbounded Payloads:** Avoid passing raw DOM events (`e`) into Zustand actions; extract only the needed primitive (`e.target.value`) in `ui/` or `model/`.

---

## 11. Real-World Case Study

A collaborative whiteboard app had 40+ store actions (`drawShape`, `exportPdf`, `importSvg`, `undo`, `redo`) colocated inside a single `create()` call. Even read-only viewer users downloaded 180 kB of PDF/SVG serialization code on initial load.

**Fix:** The team kept lightweight state mutations (`undo`, `redo`, `selectTool`) in `s.actions`, and extracted heavy import/export workflows into external action modules (`state/exportActions.ts`) dynamically imported from `model/` only when the user clicked "Export". Initial JS payload shrank by 180 kB.

---

## 12. Interview Q&A

<details>
<summary>1. Why is grouping actions into an <code>actions</code> object inside Zustand recommended?</summary>

The `actions` object reference never changes across state updates. Selecting `useStore((s) => s.actions)` gives `model/` all actions in one call without `useShallow` and without ever triggering re-renders when data changes.
</details>

<details>
<summary>2. What is the main advantage of external module-level actions (<code>useStore.setState</code>) over colocated actions?</summary>

External actions can be tree-shaken or dynamically imported (`import('./heavyAction')`) for code splitting, whereas colocated actions are always bundled with the store.
</details>

<details>
<summary>3. When are external module-level actions a bad fit?</summary>

When using per-request SSR store factories (`createStore` inside Context), because external actions reference a module-level singleton rather than the request-scoped `StoreApi`.
</details>

<details>
<summary>4. What happens if you call <code>set(newState, true)</code> on a store that has colocated actions?</summary>

Passing `true` (replace mode) overwrites the entire store object, deleting all colocated action functions unless you explicitly include them in `newState`.
</details>

<details>
<summary>5. Where should business logic for a state transition live?</summary>

In pure TypeScript functions inside `domain/`. The Zustand action in `state/` should simply call `set((s) => ({ items: domainFn(s.items, arg) }))`.
</details>

<details>
<summary>6. Does calling <code>useStore((s) =&gt; s.actions)</code> re-render a component when state data updates?</summary>

No. Because `set()` shallow-merges updated data keys and preserves `state.actions`, `Object.is(prev.actions, next.actions)` is `true`, so React skips re-rendering.
</details>

<details>
<summary>7. Can a colocated action read the latest state after an <code>await</code>?</summary>

Yes. Always call `get()` (e.g., `const current = get().items`) rather than closing over stale `state` from before the `await`.
</details>

<details>
<summary>8. How do you expose actions to <code>ui/</code> components without violating layer boundaries?</summary>

Subscribe to `actions` in `model/` (`useViewModel`) and pass plain callback props (`onSave`, `onReset`) down to `ui/`.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Refactor Flat Actions Into an <code>actions</code> Namespace</summary>

Move `increment`, `decrement`, and `reset` into `actions` on a `useZoomStore` and export `useZoomActions`.

**Solution:**
```ts
import { create } from 'zustand';

interface ZoomStore {
  zoom: number;
  actions: {
    zoomIn: () => void;
    zoomOut: () => void;
    reset: () => void;
  };
}

export const useZoomStore = create<ZoomStore>()((set) => ({
  zoom: 1,
  actions: {
    zoomIn: () => set((s) => ({ zoom: Math.min(3, s.zoom + 0.25) })),
    zoomOut: () => set((s) => ({ zoom: Math.max(0.5, s.zoom - 0.25) })),
    reset: () => set({ zoom: 1 }),
  },
}));

export const useZoomActions = () => useZoomStore((s) => s.actions);
```
</details>

<details>
<summary>Exercise 2 (Easy): Extract a Pure Transition Function to <code>domain/</code></summary>

Extract tag-toggling logic (`toggleTag(tags, tag)`) into `domain/` and call it from a Zustand action.

**Solution:**
```ts
// domain/tagRules.ts
export function toggleTag(tags: string[], tag: string): string[] {
  return tags.includes(tag) ? tags.filter((t) => t !== tag) : [...tags, tag];
}

// state/useTagStore.ts
import { create } from 'zustand';
import { toggleTag } from '../domain/tagRules';

export const useTagStore = create<{
  tags: string[];
  actions: { toggle: (tag: string) => void };
}>()((set) => ({
  tags: [],
  actions: {
    toggle: (tag) => set((s) => ({ tags: toggleTag(s.tags, tag) })),
  },
}));
```
</details>

<details>
<summary>Exercise 3 (Medium): Create an External Action Module for Heavy Operations</summary>

Create a `useDocStore` with `{ content: string }` and an external `replaceAllText(search, replace)` action in a separate file.

**Solution:**
```ts
// state/useDocStore.ts
import { create } from 'zustand';
export const useDocStore = create<{ content: string }>()(() => ({ content: '' }));

// state/docExternalActions.ts
import { useDocStore } from './useDocStore';
export function replaceAllText(search: string, replace: string): void {
  useDocStore.setState((s) => ({ content: s.content.replaceAll(search, replace) }));
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Verify Zero Re-renders for Action-Only Subscribers</summary>

Write a Vitest `renderHook` test confirming `useZoomActions()` does not re-render when `zoomIn()` is called.

**Solution:**
```ts
import { renderHook, act } from '@testing-library/react';
import { describe, expect, it } from 'vitest';
import { useZoomActions, useZoomStore } from './useZoomStore';

describe('useZoomActions', () => {
  it('never triggers re-renders on zoom changes', () => {
    let renders = 0;
    const { result } = renderHook(() => {
      renders += 1;
      return useZoomActions();
    });

    act(() => result.current.zoomIn());
    expect(useZoomStore.getState().zoom).toBe(1.25);
    expect(renders).toBe(1);
  });
});
```
</details>

<details>
<summary>Exercise 5 (Hard): Wire <code>actions</code> Through <code>model/</code> to a Pure <code>ui/</code> Component</summary>

Build `useZoomViewModel()` and `<ZoomControls />` following strict layer separation.

**Solution:**
```tsx
// model/useZoomViewModel.ts
import { useZoomActions, useZoomStore } from '../state/useZoomStore';

export function useZoomViewModel() {
  const zoom = useZoomStore((s) => s.zoom);
  const { zoomIn, zoomOut, reset } = useZoomActions();
  return { zoomPercent: Math.round(zoom * 100), onZoomIn: zoomIn, onZoomOut: zoomOut, onReset: reset };
}

// ui/ZoomControls.tsx
export function ZoomControls({
  zoomPercent,
  onZoomIn,
  onZoomOut,
  onReset,
}: {
  zoomPercent: number;
  onZoomIn: () => void;
  onZoomOut: () => void;
  onReset: () => void;
}) {
  return (
    <div>
      <button type="button" onClick={onZoomOut}>-</button>
      <span>{zoomPercent}%</span>
      <button type="button" onClick={onZoomIn}>+</button>
      <button type="button" onClick={onReset}>Reset</button>
    </div>
  );
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Safely Reset Store Data While Preserving Colocated Actions</summary>

Write a `resetStore()` helper that restores `initialData` without accidentally wiping `actions`.

**Solution:**
```ts
import { create } from 'zustand';

interface FormData {
  title: string;
  dirty: boolean;
}

const initialData: FormData = { title: '', dirty: false };

export const useDraftStore = create<FormData & { actions: { setTitle: (t: string) => void; reset: () => void } }>()(
  (set) => ({
    ...initialData,
    actions: {
      setTitle: (title) => set({ title, dirty: true }),
      reset: () => set(initialData), // shallow merge keeps `actions` intact
    },
  })
);
```
</details>

---

**Navigation:** [← Previous: Selectors & Re-render Control](./09-selectors-and-rerender-control.md) | [Module Index](./README.md) | [Next: Derived State in Zustand →](./11-derived-state-in-zustand.md)
