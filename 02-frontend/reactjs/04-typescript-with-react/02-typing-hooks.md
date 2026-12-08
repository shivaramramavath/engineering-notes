# Typing Hooks

- **Topic**: `04-typescript-with-react`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Hook type arguments are erased at compile time; React Compiler 1.0 reduces manual `useMemo`/`useCallback` annotations while preserving custom hook return contracts.

---

## 1. Concept Overview

Most built-in React hooks infer their types automatically from the arguments you pass. You only add explicit generic parameters (`useState<User | null>(null)`) when the initial value is narrower than the full set of values the hook will hold over time.

In a layered architecture, hooks are strictly partitioned by responsibility:

```text
domain/ (pure reducer & rules) ──▶ model/ (use*ViewModel, useReducer, useContext)
                                         │
shared/dom-hooks/ (useMediaQuery) ───────┴──▶ ui/ (local visual useState/useRef only)
```

- **`ui/`**: May use local purely-visual hooks (`useState(false)` for dropdown open state, `useRef<HTMLInputElement>(null)` for focus) and neutral `shared/dom-hooks`.
- **`model/`**: Composes `api/`, `state/`, and `domain/` inside `use*ViewModel` hooks returning a typed view-model contract.
- **`domain/`**: Pure TypeScript reducers and state-machine transitions—zero React imports.

---

## 2. Key Mechanics & Architecture

### Built-in Hook Type Signatures

| Hook | Inference Behavior | When to Annotate Explicitly |
| :--- | :--- | :--- |
| `useState(init)` | Inferred from `init` | `useState<User \| null>(null)`, `useState<string[]>([])`, discriminated unions |
| `useReducer(fn, init)` | Inferred from `fn(state, action): State` | Annotate `state` and `action` (discriminated union) on the reducer function |
| `useRef<T>(init)` | Requires initial argument in React 19 | `useRef<HTMLInputElement>(null)` -> `RefObject<HTMLInputElement \| null>` |
| `useContext(Ctx)` | Inferred from `createContext<T \| null>(null)` | Wrap in a custom hook that throws if `null` to narrow to `T` |
| `useMemo` / `useCallback` | `useMemo` infers return; `useCallback` needs param types | `(id: string) => void` inside `useCallback` |
| `useEffect` | No generic parameter; expects `void \| (() => void)` | Never pass `async () => {}` directly (returns `Promise<void>`) |

### Technical Characteristics Table

| Characteristic | Behavior / Specification |
| :--- | :--- |
| **Execution Phase** | Hook calls execute synchronously during render in fixed call-order; effect cleanups run post-commit |
| **Batching Semantics** | Multiple `setState` / `dispatch` calls in events, timeouts, or promises batch into one render |
| **StrictMode Behavior** | Double-invokes state initializer functions, reducer functions, and `useEffect` setup/cleanup in dev |
| **React Compiler Impact** | Auto-memoizes hook dependencies and derived values; `as const` tuple returns remain intact |

---

## 3. Real-World Code Examples

### 3.1 Basic: `useState` Narrowing & `useRef` in React 19

```tsx
import { useRef, useState } from "react";

type LoadState =
  | { status: "idle" }
  | { status: "loading" }
  | { status: "error"; message: string };

export function QuickNote() {
  const [notes, setNotes] = useState<string[]>([]);
  const [loadState, setLoadState] = useState<LoadState>({ status: "idle" });
  const inputRef = useRef<HTMLInputElement>(null);

  function handleAdd() {
    const value = inputRef.current?.value.trim() ?? "";
    if (!value) {
      setLoadState({ status: "error", message: "Note cannot be empty" });
      inputRef.current?.focus();
      return;
    }
    setNotes((prev) => [...prev, value]);
    setLoadState({ status: "idle" });
  }

  return (
    <div>
      <input ref={inputRef} aria-label="New note" />
      <button type="button" onClick={handleAdd}>Add ({notes.length})</button>
      {loadState.status === "error" && <p role="alert">{loadState.message}</p>}
    </div>
  );
}
```

### 3.2 Realistic (Layered): Pure `domain/` Reducer + `model/` View-Model + `ui/` View

```ts
// domain/cartReducer.ts (Pure TypeScript — zero React)
export interface CartItem {
  id: string;
  title: string;
  qty: number;
}

export type CartAction =
  | { type: "added"; item: CartItem }
  | { type: "incremented"; id: string }
  | { type: "removed"; id: string };

export function cartReducer(items: CartItem[], action: CartAction): CartItem[] {
  switch (action.type) {
    case "added":
      return [...items, action.item];
    case "incremented":
      return items.map((i) => (i.id === action.id ? { ...i, qty: i.qty + 1 } : i));
    case "removed":
      return items.filter((i) => i.id !== action.id);
  }
}
```

```ts
// api/cartApi.ts
import type { CartItem } from "../domain/cartReducer";

export interface CartApiClient {
  fetchInitialCart(): Promise<CartItem[]>;
}

export const fakeCartApi: CartApiClient = {
  async fetchInitialCart() {
    return [{ id: "sku-1", title: "TypeScript Handbook", qty: 1 }];
  },
};
```

```ts
// model/useCartViewModel.ts
import { useEffect, useReducer } from "react";
import type { CartApiClient } from "../api/cartApi";
import { cartReducer, type CartItem } from "../domain/cartReducer";

export type CartViewModel = {
  items: CartItem[];
  totalCount: number;
  onIncrement: (id: string) => void;
  onRemove: (id: string) => void;
};

export function useCartViewModel(api: CartApiClient): CartViewModel {
  const [items, dispatch] = useReducer(cartReducer, []);

  useEffect(() => {
    let active = true;
    api.fetchInitialCart().then((loaded) => {
      if (!active) return;
      loaded.forEach((item) => dispatch({ type: "added", item }));
    });
    return () => {
      active = false;
    };
  }, [api]);

  return {
    items,
    totalCount: items.reduce((sum, i) => sum + i.qty, 0),
    onIncrement: (id) => dispatch({ type: "incremented", id }),
    onRemove: (id) => dispatch({ type: "removed", id }),
  };
}
```

```tsx
// ui/CartList.tsx (Presentational ONLY)
export type CartListRow = {
  id: string;
  title: string;
  qty: number;
};

export type CartListProps = {
  items: CartListRow[];
  totalCount: number;
  onIncrement: (id: string) => void;
  onRemove: (id: string) => void;
};

export function CartList({
  items,
  totalCount,
  onIncrement,
  onRemove,
}: CartListProps) {
  return (
    <section>
      <h2>Cart ({totalCount})</h2>
      <ul>
        {items.map((item) => (
          <li key={item.id}>
            <span>{item.title} × {item.qty}</span>
            <button type="button" onClick={() => onIncrement(item.id)}>+</button>
            <button type="button" onClick={() => onRemove(item.id)}>Remove</button>
          </li>
        ))}
      </ul>
    </section>
  );
}
```

### 3.3 Edge Case: Tuple Return Types (`as const`) vs Object Returns

```tsx
import { useState } from "react";

// Without `as const`, TypeScript infers (boolean | (() => void))[]
export function useToggle(initial = false) {
  const [open, setOpen] = useState(initial);
  const toggle = () => setOpen((prev) => !prev);
  return [open, toggle] as const; // readonly [boolean, () => void]
}
```

### 3.4 Failure Mode & Fix: Context Default & Async `useEffect`

```tsx
import { createContext, useContext, useEffect, useState, type ReactNode } from "react";

// ❌ BAD: `createContext({} as AuthCtx)` hides missing providers at runtime
// ❌ BAD: `useEffect(async () => { ... }, [])` returns Promise instead of void | cleanup

// ✅ GOOD: `null` default + narrowing hook
type AuthContextValue = { userId: string };
const AuthContext = createContext<AuthContextValue | null>(null);

export function AuthProvider({ children }: { children: ReactNode }) {
  const [userId, setUserId] = useState("usr_1");

  useEffect(() => {
    let cancelled = false;
    Promise.resolve("usr_1").then((id) => {
      if (!cancelled) setUserId(id);
    });
    return () => {
      cancelled = true;
    };
  }, []);

  return <AuthContext value={{ userId }}>{children}</AuthContext>;
}

export function useAuth(): AuthContextValue {
  const ctx = useContext(AuthContext);
  if (ctx === null) throw new Error("useAuth must be used inside AuthProvider");
  return ctx;
}
```

### 3.5 Modern React 19: `useImperativeHandle` with Native `ref` Prop

```tsx
import { useImperativeHandle, useRef, type Ref } from "react";

export type FocusableHandle = {
  focusAndSelect: () => void;
};

export function CodeInput({ ref }: { ref?: Ref<FocusableHandle> }) {
  const inputRef = useRef<HTMLInputElement>(null);

  useImperativeHandle(ref, () => ({
    focusAndSelect() {
      inputRef.current?.focus();
      inputRef.current?.select();
    },
  }));

  return <input ref={inputRef} aria-label="Verification code" />;
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| `useState([])` without generic | Inferred as `never[]`; `.push` or `setItems(["a"])` fails | Use `useState<string[]>([])` |
| `useRef()` with no arguments | React 19 `@types/react` requires an initial value argument | Pass `useRef<number \| undefined>(undefined)` or `useRef<HTMLDivElement>(null)` |
| `createContext({} as Ctx)` | Silences compiler when provider is missing, causing runtime crashes | Use `createContext<Ctx \| null>(null)` + throwing `useCtx()` hook |
| Returning `[val, fn]` without `as const` | Inferred as union array `(T \| Fn)[]`, breaking destructuring | Add `as const` or explicit tuple return type `[T, () => void]` |
| Passing `async` callback to `useEffect` | Returns `Promise<void>` instead of `void \| (() => void)` | Define an inner `async` function and call it inside `useEffect` |
| Importing `useQuery` in `ui/` hooks | Violates layer boundaries; `ui/` should only hold visual hooks | Keep server/data hooks in `model/` view-models |

---

## 5. React Internals: Beneath the Abstraction

- **Hook Linked List on Fiber**: React stores hooks in a singly linked list on `fiber.memoizedState`. Each `useState`, `useReducer`, or `useRef` node holds its own `memoizedState` and `next` pointer. TypeScript's type parameters do not exist in this linked list—they validate call-site usage at compile time.
- **React 19 `RefObject<T>`**: In `@types/react` 19, `useRef<HTMLInputElement>(null)` returns `RefObject<HTMLInputElement | null>` (unified with `RefObject` and no longer needing `MutableRefObject` for nullable DOM refs).
- **React 19 `<Context value={...}>`**: Context objects themselves can be rendered as JSX elements (`<AuthContext value={...}>`), typed via `Context<T>`'s `ProviderProps<T>`.

---

## 6. Performance, Bundling & React Compiler

- **React Compiler 1.0**: Automatically memoizes values inside custom view-model hooks (`useCartViewModel`) and callbacks passed to `ui/` components, removing the need for defensive `useMemo`/`useCallback` wrappers in most hooks.
- **Stable Object vs Tuple Returns**: Object returns (`{ items, onRemove }`) scale cleanly as `model/` view-models grow without positional destructuring churn; React Compiler tracks individual property dependencies.
- **Zero Bundle Cost**: `type CartAction` and `interface CartApiClient` are stripped completely during Vite 8.4 builds.

---

## 7. Accessibility (a11y) & Usability

- **Focus Management Refs**: Typing `useRef<HTMLButtonElement>(null)` or `useRef<HTMLDialogElement>(null)` ensures `.focus()` and `.showModal()` are valid when restoring focus after modal close or validation errors (WCAG 2.2 Focus Appearance & Keyboard Navigation).
- **Live Regions**: Model toast/error hook states as discriminated unions (`{ status: "error"; message: string }`) so `ui/` reliably renders `role="alert"` when an error state is active.

---

## 8. Testing & Verification Patterns

Test `domain/` reducers directly with zero React, and test `model/` view-models with `renderHook` + fake `ApiClient`:

```tsx
import { renderHook, waitFor, act } from "@testing-library/react";
import { describe, expect, it } from "vitest";
import { fakeCartApi } from "../api/cartApi";
import { useCartViewModel } from "./useCartViewModel";

describe("useCartViewModel", () => {
  it("loads initial items and increments quantity", async () => {
    const { result } = renderHook(() => useCartViewModel(fakeCartApi));

    await waitFor(() => expect(result.current.totalCount).toBe(1));
    act(() => result.current.onIncrement("sku-1"));
    expect(result.current.totalCount).toBe(2);
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `useRef<T>(null)` returned `RefObject<T>` (readonly `.current`) | Separate `MutableRefObject<T>` needed for mutable values |
| **React 18** | StrictMode double-invoked effects; `useSyncExternalStore` introduced | Ensure `useEffect` cleanups are typed `() => void` |
| **React 19** | `useRef()` requires an initial argument; `useActionState` replaces `useFormState`; `<Context value>` | Pass `useRef<T \| undefined>(undefined)`; use `ref` prop with `useImperativeHandle` |

---

## 10. Security & Hardening

- **Validate Persisted Hook State**: Hooks reading `localStorage` or `URLSearchParams` must parse with Zod in `domain/` rather than trusting `JSON.parse(...) as T`.
- **Prevent Unhandled Promise Rejections in `useEffect`**: Always handle `.catch()` or `try/catch` inside async effect helpers and set typed error state (`{ status: "error"; message: string }`).
- **Context Isolation**: Never put sensitive tokens in unguarded global contexts where third-party UI plugins can read them; inject narrow capability interfaces (`AuthApiClient`) into `model/`.

---

## 11. Real-World Case Study

A notification center previously stored `isLoading`, `error`, and `items` in three separate `useState` calls inside a `NotificationBell` component, causing impossible UI states (`isLoading: true` while `error` remained visible). Refactoring:
1. **`domain/notification.ts`**: Defined `NotificationState` as a discriminated union (`idle` | `loading` | `ready` | `error`) and a pure reducer.
2. **`api/notificationApi.ts`**: Defined `NotificationApiClient` interface + in-memory fake.
3. **`model/useNotificationsViewModel.ts`**: Exposed `NotificationViewModel` using `useReducer` + `useEffect` with `cancelled` cleanup.
4. **`ui/NotificationPanel.tsx`**: Rendered purely from `NotificationViewModel` props.

---

## 12. Interview Q&A

<details>
<summary>1. Why does useState([]) cause TypeScript errors when you later add items?</summary>

Without a type argument, `useState([])` infers `never[]`. Calling `setItems(["a"])` fails because `string` is not assignable to `never`. Always annotate empty arrays: `useState<string[]>([])`.
</details>

<details>
<summary>2. What changed about useRef typing in React 19 (@types/react 19)?</summary>

In React 19 types, `useRef` requires an initial argument (`useRef<number | undefined>(undefined)` instead of `useRef()`), and `useRef<HTMLInputElement>(null)` returns `RefObject<HTMLInputElement | null>`, making `null` handling explicit.
</details>

<details>
<summary>3. How do you type a Context so consumers never have to check for null?</summary>

Initialize `createContext<ThemeValue | null>(null)` and export a custom hook `useTheme(): ThemeValue` that checks `if (ctx === null) throw new Error(...)` and returns the narrowed non-null value.
</details>

<details>
<summary>4. Why do custom hooks returning arrays need `as const`?</summary>

TypeScript infers `[value, setValue]` as `(boolean | Dispatch<SetStateAction<boolean>>)[]` (an array of a union). Adding `as const` preserves positional types as a `readonly [boolean, ...]` tuple.
</details>

<details>
<summary>5. Why does TypeScript reject useEffect(async () => { ... }, [])?</summary>

`useEffect` expects a setup function returning `void` or a cleanup function `() => void`. An `async` function always returns a `Promise`, which React cannot invoke as a cleanup function.
</details>

<details>
<summary>6. How do you get exhaustive checking in a useReducer switch statement?</summary>

Type `action` as a discriminated union, specify the reducer's return type (`: State`), and add a `default: return assertNever(action)` helper where `assertNever(x: never): never`.
</details>

<details>
<summary>7. Do useCallback parameters get inferred automatically?</summary>

No, unless `useCallback` is passed directly to a contextually typed prop. When assigning `const fn = useCallback((id: string) => ..., [])`, annotate parameter types explicitly.
</details>

<details>
<summary>8. How does useImperativeHandle work with React 19 ref props?</summary>

Accept `ref?: Ref<MyHandle>` directly in the component's props and pass it as the first argument to `useImperativeHandle(ref, () => ({ ... }))`—no `forwardRef` wrapper needed.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Nullable User State</summary>

Write a `useState` declaration for `user` that starts as `null` and later holds `{ id: string; email: string }`, plus a narrow guard before rendering `user.email`.

```tsx
import { useState } from "react";

type User = { id: string; email: string };

export function UserGreeting() {
  const [user, setUser] = useState<User | null>(null);
  if (user === null) {
    return <button type="button" onClick={() => setUser({ id: "1", email: "a@b.com" })}>Load</button>;
  }
  return <p>{user.email}</p>;
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Tuple Hook with `as const`</summary>

Create `useCounter(initial = 0)` returning `[count, increment, reset] as const`.

```ts
import { useState } from "react";

export function useCounter(initial = 0) {
  const [count, setCount] = useState(initial);
  const increment = () => setCount((c) => c + 1);
  const reset = () => setCount(initial);
  return [count, increment, reset] as const;
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Discriminated Union Reducer</summary>

Implement a `domain/modalReducer.ts` with `"open"` (payload `itemId: string`) and `"close"` actions.

```ts
export type ModalState = { status: "closed" } | { status: "open"; itemId: string };
export type ModalAction = { type: "open"; itemId: string } | { type: "close" };

export function modalReducer(_state: ModalState, action: ModalAction): ModalState {
  switch (action.type) {
    case "open":
      return { status: "open", itemId: action.itemId };
    case "close":
      return { status: "closed" };
  }
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Safe Context Factory Hook</summary>

Create a `LocaleContext` with `null` default, React 19 `<LocaleContext value={...}>`, and a throwing `useLocale()` hook.

```tsx
import { createContext, useContext, type ReactNode } from "react";

type LocaleContextValue = { locale: "en" | "fr" };
const LocaleContext = createContext<LocaleContextValue | null>(null);

export function LocaleProvider({ locale, children }: LocaleContextValue & { children: ReactNode }) {
  return <LocaleContext value={{ locale }}>{children}</LocaleContext>;
}

export function useLocale(): LocaleContextValue {
  const ctx = useContext(LocaleContext);
  if (!ctx) throw new Error("useLocale must be used inside LocaleProvider");
  return ctx;
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Async Effect with Cancellation Guard</summary>

Write a `useSearchResults(query: string, api: { search(q: string): Promise<string[]> })` hook using a discriminated `FetchState` union and cancellation flag.

```ts
import { useEffect, useState } from "react";

type FetchState =
  | { status: "loading" }
  | { status: "success"; items: string[] }
  | { status: "error"; message: string };

export function useSearchResults(
  query: string,
  api: { search(q: string): Promise<string[]> }
): FetchState {
  const [state, setState] = useState<FetchState>({ status: "loading" });

  useEffect(() => {
    let active = true;
    api.search(query)
      .then((items) => active && setState({ status: "success", items }))
      .catch((err: unknown) =>
        active && setState({ status: "error", message: err instanceof Error ? err.message : "Error" })
      );
    return () => {
      active = false;
    };
  }, [query, api]);

  return state;
}
```
</details>

<details>
<summary>Exercise 6 (Hard): View-Model Hook Test with Fake ApiClient</summary>

Write a Vitest `renderHook` test for `useSearchResults` using an in-memory fake API.

```ts
import { renderHook, waitFor } from "@testing-library/react";
import { describe, expect, it } from "vitest";
import { useSearchResults } from "./useSearchResults";

describe("useSearchResults", () => {
  it("transitions to success with results", async () => {
    const fakeApi = { search: async (q: string) => [`result:${q}`] };
    const { result } = renderHook(() => useSearchResults("hooks", fakeApi));
    await waitFor(() => expect(result.current.status).toBe("success"));
    if (result.current.status === "success") {
      expect(result.current.items).toEqual(["result:hooks"]);
    }
  });
});
```
</details>

---

**Navigation:** [← Previous: Typing Events](./01-typing-events.md) | [Module Index](./README.md) | [Next: Generics →](./03-generics.md)
