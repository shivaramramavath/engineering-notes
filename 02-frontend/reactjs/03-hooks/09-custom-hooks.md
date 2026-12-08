# Custom Hooks

- **Topic**: `03-hooks`
- **React version**: React 16.8+ (Standard in React 19 + React Compiler 1.0)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Zero extra runtime; custom hooks are plain JS functions following the `use*` naming convention so `eslint-plugin-react-hooks` v7+ and React Compiler 1.0 can analyze hook call sites statically.

---

## 1. Concept Overview

A **custom hook** is a JavaScript function whose name starts with `use` (followed by a capital letter) and that calls other React hooks. Custom hooks let you extract and reuse **stateful or effectful logic** without changing the component tree (replacing legacy render props and Higher-Order Components).

Crucially, **custom hooks share logic, not state**: every component calling `useToggle()` gets its own independent `useState` slot.

In our layered architecture, custom hooks fall into two strictly separated categories:
1. **`shared/dom-hooks/`** — Neutral browser-API and DOM-behavior hooks (`useOnlineStatus`, `useMediaQuery`, `useElementHeight`) with **zero business logic** and **zero feature imports**. Presentational `ui/` components may call these directly.
2. **`model/`** — Feature view-model hooks (`useOrderViewModel(deps)`) that compose `api/`, `state/`, and `domain/` into `{ state, actions }` props for `ui/`. Presentational `ui/` components **never** import `model/` hooks; a thin container in `model/` wires them together.

```mermaid
flowchart TB
    SD["shared/dom-hooks/ (neutral DOM/browser hooks)"] --> UI["ui/ (Presentational: props in, events out)"]
    SD --> VM["model/ useFeatureViewModel()"]
    D["domain/ (pure TS rules)"] --> VM
    A["api/ (ApiClient interface + queryOptions)"] --> VM
    S["state/ (Zustand / nuqs)"] --> VM
    VM -->|"passes plain props"| C["model/ FeatureContainer (3-line glue)"]
    C --> UI
```

---

## 2. Key Mechanics & Architecture

1. **Naming Contract**: Must start with `use` + uppercase letter (`useAuth`, `useDebouncedValue`). If a helper calls **zero** hooks, do **not** prefix it with `use`—place it in `domain/` or `shared/utils/` as a plain function.
2. **Rules of Hooks Apply Inside**: Call hooks only at the top level of the custom hook—never inside `if`, loops, or nested callbacks ([`00-hook-rules.md`](./00-hook-rules.md)).
3. **Return Shape Conventions**:
   - Single value: `const isOnline = useOnlineStatus()`
   - Value + updater (renameable tuple): `const [isOpen, toggle] = useToggle()`
   - Multiple related fields/actions (view-models): `const { items, isLoading, onAdd } = useCartViewModel(deps)`

### Technical Characteristics Table

| Property | Behavior / Specification |
| :--- | :--- |
| **Execution Phase** | Render phase (executes inline as part of the calling component's render) |
| **Batching Semantics** | State updates inside a custom hook batch identically to inline `useState`/`useReducer` |
| **StrictMode Behavior** | Double-invoked in dev alongside the host component; effects mount -> cleanup -> remount |
| **React Compiler Impact** | Compiler 1.0 analyzes custom hooks independently and auto-memoizes their return values/callbacks |

---

## 3. Real-World Code Examples

### Example 1: `shared/dom-hooks/` vs `model/` View-Model Hook (Before & After)

**Before (Fat Component — mixes DOM listeners, API fetching, and JSX):**

```tsx
// ❌ ANTI-PATTERN: Everything coupled in one component
function BadSaveToolbar() {
  const [isOnline, setIsOnline] = useState(navigator.onLine);
  const [saving, setSaving] = useState(false);

  useEffect(() => {
    const sync = () => setIsOnline(navigator.onLine);
    window.addEventListener('online', sync);
    window.addEventListener('offline', sync);
    return () => { window.removeEventListener('online', sync); window.removeEventListener('offline', sync); };
  }, []);

  async function handleSave() {
    setSaving(true);
    await fetch('/api/draft', { method: 'POST' });
    setSaving(false);
  }

  return <button disabled={!isOnline || saving} onClick={handleSave}>Save</button>;
}
```

**After (Layered — `shared/dom-hooks/` + `api/` + `model/` + `ui/`):**

```ts
// shared/dom-hooks/useOnlineStatus.ts (Neutral browser hook — zero business logic)
import { useSyncExternalStore } from 'react';

function subscribe(onStoreChange: () => void) {
  window.addEventListener('online', onStoreChange);
  window.addEventListener('offline', onStoreChange);
  return () => {
    window.removeEventListener('online', onStoreChange);
    window.removeEventListener('offline', onStoreChange);
  };
}

export function useOnlineStatus(): boolean {
  return useSyncExternalStore(subscribe, () => navigator.onLine, () => true);
}
```

```ts
// model/useDraftViewModel.ts (Composes api/ + shared/dom-hooks/)
import { useState, useCallback } from 'react';
import { useOnlineStatus } from '../shared/dom-hooks/useOnlineStatus';

export interface DraftApiClient {
  saveDraft: () => Promise<void>;
}

export function useDraftViewModel(api: DraftApiClient) {
  const isOnline = useOnlineStatus();
  const [isSaving, setIsSaving] = useState(false);

  const onSave = useCallback(async () => {
    setIsSaving(true);
    try {
      await api.saveDraft();
    } finally {
      setIsSaving(false);
    }
  }, [api]);

  return { canSave: isOnline && !isSaving, isSaving, onSave };
}
```

```tsx
// ui/SaveDraftButtonView.tsx (Purely presentational — props in, events out)
interface SaveDraftButtonViewProps {
  canSave: boolean;
  isSaving: boolean;
  onSave: () => void;
}

export function SaveDraftButtonView({ canSave, isSaving, onSave }: SaveDraftButtonViewProps) {
  return (
    <button type="button" disabled={!canSave} onClick={onSave}>
      {isSaving ? 'Saving...' : 'Save Draft'}
    </button>
  );
}
```

### Example 2: Failure Mode — Generic Lifecycle Wrappers (`useMount`, `useEffectOnce`)

```ts
// ❌ ANTI-PATTERN: Hides dependencies from eslint-plugin-react-hooks!
export function useMount(fn: () => void) {
  // eslint-disable-next-line react-hooks/exhaustive-deps
  useEffect(() => { fn(); }, []); // Captures stale props/state silently
}
```

**Clean Solution**: Write purpose-named hooks (`useChatSubscription({ serverUrl, roomId })`) that declare honest dependencies or use `useEffectEvent` ([`19-useEffectEvent.md`](./19-useEffectEvent.md)) for non-reactive callbacks.

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Calling `model/` hooks directly inside `ui/`** | Couples presentational JSX to stores, queries, and API clients. | Wire `useFeatureViewModel` in a thin container (`model/`) and pass props to `ui/`. |
| **Naming a hookless utility `useFormatPrice`** | Misleads readers and triggers unnecessary Rules of Hooks checks. | Name pure helpers `formatPrice` and place them in `domain/` or `shared/utils/`. |
| **Expecting two callers of `useCounter()` to share state** | Each hook call allocates independent Fiber hook state. | Lift state up, use Context, or use a `state/` store (Zustand). |
| **Writing `useMount` / `useUpdateEffect` wrappers** | Bypasses `exhaustive-deps` lint checks and creates stale-closure bugs. | Model effects around synchronization with explicit dependencies. |
| **Returning JSX from a custom hook** | Blurs the boundary between logic (`model/`) and presentation (`ui/`). | Hooks return data + callbacks; components return JSX. |
| **Forgetting cleanup inside subscription hooks** | Leaks timers, event listeners, and WebSockets on every unmount/re-run. | Always return a cleanup function from `useEffect` / `useSyncExternalStore`. |

---

## 5. React Internals: Beneath the Abstraction

React has **no special runtime awareness** of custom hooks. When a component `StatusBar` calls `useOnlineStatus()`, which in turn calls `useSyncExternalStore()`, React simply advances the same `currentlyRenderingFiber.memoizedState` hook linked list pointer for `StatusBar`:

```text
StatusBar Fiber.memoizedState:
  Hook 0 (from useOnlineStatus -> useSyncExternalStore) ──▶ Hook 1 (StatusBar's own useState)
```

Because React tracks hooks strictly by **call order** on the host Fiber, conditional calls inside *any* custom hook shift every subsequent hook index and corrupt state.

---

## 6. Performance, Bundling & React Compiler

- **Tree-Shaking**: Keep one hook per file (`shared/dom-hooks/useOnlineStatus.ts`) so Vite 8 / Rolldown tree-shakes unused hooks cleanly.
- **Unstable Object Returns**: Returning `{ a, b, fn }` from a custom hook creates a new wrapper object each render—fine when consumed directly, but if passed as a prop to a memoized child, React Compiler 1.0 memoizes the returned object automatically when dependencies are unchanged.
- **Avoid Over-Extraction**: Extracting a 3-line one-off `useState` into a separate file adds indirection without reuse or clarity.

---

## 7. Accessibility (a11y) & Usability

- **Shared Focus & Keyboard Hooks**: `shared/dom-hooks/` is the ideal home for reusable accessibility primitives like `useFocusTrap(ref, isOpen)` or `useEscapeKey(onClose)`.
- **Offline / Reduced-Motion Awareness**: Hooks like `useOnlineStatus` and `usePrefersReducedMotion` let `ui/` disable destructive actions gracefully or simplify motion (`motion/react`) for vestibular comfort.

---

## 8. Testing & Verification Patterns

Test `shared/dom-hooks/` and `model/` hooks with Vitest `renderHook`, injecting fake `ApiClient` dependencies rather than mocking `fetch` globals:

```tsx
import { renderHook, act } from '@testing-library/react';
import { describe, it, expect, vi } from 'vitest';
import { useDraftViewModel } from './useDraftViewModel';

describe('useDraftViewModel', () => {
  it('calls injected ApiClient.saveDraft and tracks isSaving state', async () => {
    const fakeApi = { saveDraft: vi.fn().mockResolvedValue(undefined) };
    const { result } = renderHook(() => useDraftViewModel(fakeApi));

    expect(result.current.canSave).toBe(true);
    await act(async () => {
      await result.current.onSave();
    });
    expect(fakeApi.saveDraft).toHaveBeenCalledTimes(1);
    expect(result.current.isSaving).toBe(false);
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Custom hooks replaced most HOCs and render props. | Enforce `eslint-plugin-react-hooks` rules. |
| **React 18** | Added `useSyncExternalStore` and `useId` for building SSR-safe custom hooks. | Migrate `useEffect`+`useState` browser subscriptions to `useSyncExternalStore`. |
| **React 19** | Added `useActionState`, `useOptimistic`, `useEffectEvent` (19.2), and Compiler 1.0 auto-memoization. | Replace ref-callback hacks inside custom hooks with `useEffectEvent` where appropriate. |

---

## 10. Security & Hardening

- **Validate Browser Storage in Hooks**: Any custom hook reading `localStorage` or `URLSearchParams` must validate/parse data through a `domain/` Zod schema before returning it to `model/` or `ui/`.
- **Inject Interfaces, Not Global Singletons**: Passing `ApiClient` or `StoragePort` as a parameter to `useFeatureViewModel(deps)` prevents accidental leakage of production credentials or cross-test state pollution.

---

## 11. Real-World Case Study

**Scenario**: A SaaS billing portal had 4 pages duplicating `window.matchMedia('(max-width: 768px)')` listeners alongside invoice-filtering API calls.
- **After Refactoring**:
  1. `shared/dom-hooks/useMediaQuery.ts` encapsulates `matchMedia` via `useSyncExternalStore`.
  2. `features/invoices/model/useInvoiceListViewModel.ts` composes `InvoiceApiClient` + `domain/invoiceRules.ts`.
  3. `features/invoices/ui/InvoiceListView.tsx` stays 100% presentational, testable with plain props and zero providers.

---

## 12. Interview Q&A

<details>
<summary>1. Do two components calling the same custom hook share state?</summary>

No. Custom hooks share **stateful logic**, not state. Each call site allocates its own independent hook slots on the calling component's Fiber node. To share state across components, lift state up, use Context, or subscribe to a `state/` store.
</details>

<details>
<summary>2. Why must custom hook names start with `use` followed by a capital letter?</summary>

`eslint-plugin-react-hooks` and React Compiler 1.0 rely on the `use[A-Z]*` naming convention to statically verify that hooks are never called conditionally or inside loops. Without the `use` prefix, rule violations go undetected.
</details>

<details>
<summary>3. When should a function NOT be a custom hook?</summary>

If a function does not call any React hooks (`useState`, `useEffect`, `useRef`, etc.), it should be a plain utility function in `domain/` or `shared/utils/` without the `use` prefix—making it usable outside React (e.g., in Node tests, route loaders, or Web Workers).
</details>

<details>
<summary>4. How do `shared/dom-hooks/` differ from `model/` view-model hooks?</summary>

`shared/dom-hooks/` are neutral browser/DOM primitives (`useMediaQuery`, `useElementHeight`) with zero domain rules or feature imports; `ui/` components may use them. `model/` hooks (`useCartViewModel`) compose `api/`, `state/`, and `domain/` and are only wired by thin containers—never imported inside `ui/`.
</details>

<details>
<summary>5. Why are generic `useMount` or `useEffectOnce` hooks considered an anti-pattern?</summary>

They hide the effect's real dependencies from `exhaustive-deps`, encouraging lifecycle thinking instead of synchronization and creating subtle stale-closure bugs when props or state change.
</details>

<details>
<summary>6. How do you handle an inline callback passed into a custom hook without re-running an effect every render?</summary>

In React 19.2+, wrap the callback in `useEffectEvent`. In earlier versions, store the latest callback in a `useRef` updated during render or an effect, and invoke `callbackRef.current()` inside the timer/listener effect.
</details>

<details>
<summary>7. Should a custom hook return an array `[val, setVal]` or an object `{ val, setVal }`?</summary>

Return a tuple `[val, setVal]` when there are 2–3 items and callers benefit from renaming (like `useToggle`). Return an object `{ items, isLoading, onSelect }` for view-models or hooks with 3+ fields so callers can destructure selectively without positional coupling.
</details>

<details>
<summary>8. How do you unit test a custom hook that depends on an API client?</summary>

Accept the `ApiClient` interface as a parameter (dependency injection) or via React Context, then test the hook with `renderHook` from `@testing-library/react` by passing an in-memory fake `ApiClient`—no global `fetch` mocking required.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Build `useToggle` in `shared/dom-hooks/`</summary>

Implement `useToggle(initial = false)` returning `[value, toggle, setValue] as const` with a stable `toggle` callback.

```tsx
import { useCallback, useState } from 'react';

export function useToggle(initial = false) {
  const [value, setValue] = useState(initial);
  const toggle = useCallback(() => setValue((v) => !v), []);
  return [value, toggle, setValue] as const;
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Build `useDocumentTitle` with Cleanup</summary>

Write a custom hook that sets `document.title` and restores the previous title on unmount.

```tsx
import { useEffect } from 'react';

export function useDocumentTitle(title: string) {
  useEffect(() => {
    const prev = document.title;
    document.title = title;
    return () => { document.title = prev; };
  }, [title]);
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Build a Dependency-Injected `useSearchViewModel`</summary>

Create a `model/` hook accepting `{ search: (q: string, signal: AbortSignal) => Promise<string[]> }` that manages `query`, `results`, `isLoading`, and request cancellation.

```tsx
import { useEffect, useState } from 'react';

export interface SearchPort {
  search: (query: string, signal: AbortSignal) => Promise<string[]>;
}

export function useSearchViewModel(api: SearchPort) {
  const [query, setQuery] = useState('');
  const [results, setResults] = useState<string[]>([]);
  const [isLoading, setIsLoading] = useState(false);

  useEffect(() => {
    if (!query.trim()) { setResults([]); return; }
    const controller = new AbortController();
    setIsLoading(true);
    api.search(query, controller.signal)
      .then(setResults)
      .catch((err) => { if (err.name !== 'AbortError') throw err; })
      .finally(() => setIsLoading(false));
    return () => controller.abort();
  }, [api, query]);

  return { query, setQuery, results, isLoading };
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Build `useEscapeKey` in `shared/dom-hooks/`</summary>

Create a neutral hook that listens for the `Escape` key only while `isActive` is `true`, keeping the latest `onEscape` callback without re-attaching the listener.

```tsx
import { useEffect, useRef } from 'react';

export function useEscapeKey(isActive: boolean, onEscape: () => void) {
  const handlerRef = useRef(onEscape);
  handlerRef.current = onEscape;

  useEffect(() => {
    if (!isActive) return;
    const onKeyDown = (e: KeyboardEvent) => {
      if (e.key === 'Escape') handlerRef.current();
    };
    window.addEventListener('keydown', onKeyDown);
    return () => window.removeEventListener('keydown', onKeyDown);
  }, [isActive]);
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Compose `usePaginationViewModel` from `domain/` + `api/`</summary>

Build a `model/` pagination hook that clamps page numbers using a pure `domain/` helper and exposes `{ page, totalPages, nextPage, prevPage }` to a pure `ui/` pager.

```tsx
import { useState, useCallback } from 'react';

function clampPage(page: number, totalPages: number): number {
  return Math.max(1, Math.min(page, Math.max(1, totalPages)));
}

export function usePaginationViewModel(totalItems: number, pageSize: number) {
  const totalPages = Math.max(1, Math.ceil(totalItems / pageSize));
  const [page, setPage] = useState(1);

  const goTo = useCallback((next: number) => setPage(clampPage(next, totalPages)), [totalPages]);
  const nextPage = useCallback(() => setPage((p) => clampPage(p + 1, totalPages)), [totalPages]);
  const prevPage = useCallback(() => setPage((p) => clampPage(p - 1, totalPages)), [totalPages]);

  return { page: clampPage(page, totalPages), totalPages, goTo, nextPage, prevPage };
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Refactor a Fat Component into `shared/dom-hooks/` + `model/` + `ui/`</summary>

Split a component that tracks `window.innerWidth < 768` and manages drawer open/close state into a neutral `useIsMobile` hook, a `useNavViewModel` hook, and a props-only `NavView`.

```tsx
// ui/NavView.tsx (props-only)
export function NavView({ isMobile, isOpen, onToggle }: { isMobile: boolean; isOpen: boolean; onToggle: () => void }) {
  return (
    <nav aria-label="Primary">
      {isMobile && <button type="button" aria-expanded={isOpen} onClick={onToggle}>Menu</button>}
      {(!isMobile || isOpen) && <ul><li>Dashboard</li><li>Settings</li></ul>}
    </nav>
  );
}
```
</details>

---

**Navigation:** [← Previous: useLayoutEffect](./08-useLayoutEffect.md) | [Module Index](./README.md) | [Next: Hook Recipes →](./10-hook-recipes.md)
