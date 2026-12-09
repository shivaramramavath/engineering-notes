# Context Patterns and Performance

- **Topic**: `13-state-management`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Zero extra bundle bytes. React Compiler 1.0 auto-memoizes Context `value` objects, but Context still triggers re-renders for every consumer when the value reference changes.

---

## 1. Concept Overview

React Context is the most misunderstood tool in React state management. **Context is not a state management library—it is a dependency-injection and value-delivery mechanism.** Whatever state you pass through Context still comes from `useState`, `useReducer`, or an external store.

Context solves *prop drilling*, not *selective subscription*. In React 19, `<ThemeContext value={theme}>` replaces `<ThemeContext.Provider value={theme}>`, and `use(ThemeContext)` can read Context conditionally inside `if` blocks or loops.

```mermaid
flowchart TD
    P["ThemeProvider (state/)"] -->|"value changes (Object.is)"| Mid["Layout (skips if children prop)"]
    Mid --> C1["Header (reads ThemeContext -> RE-RENDERS)"]
    Mid --> C2["Sidebar (no context read -> SKIPS)"]
    Mid --> C3["Footer (reads ThemeContext + memo -> STILL RE-RENDERS!)"]
```

In our layered architecture:
- Context definitions and Providers live in **`state/`** (e.g., `state/themeContext.tsx`).
- Custom consumer hooks (`useThemeViewModel`) live in **`model/`**.
- **`ui/`** components receive plain props from `model/` containers—never raw `useContext` calls to business stores.

---

## 2. Key Mechanics & Architecture

### The Context Re-render Rule

> When a Provider's `value` prop changes (compared via `Object.is`), **every component that calls `useContext(Ctx)` or `use(Ctx)` re-renders**, even if it only reads one unchanged property of `value`, and **even if the component is wrapped in `React.memo`**.

There is no built-in selector API for React Context (`useContextSelector` is not part of React 19). You control Context performance through **structure**:
1. **Memoize the `value` object** (or rely on React Compiler 1.0).
2. **Split Contexts by domain** (Theme vs Auth vs Cart) and **by update rate** (State vs Actions/Dispatch).
3. **Pass `children` into the Provider** so state updates inside the Provider do not re-create child React elements.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Context values are pushed/popped on React's Context stack during the **Render Phase**; consumers register dependencies during render. |
| **Batching Semantics** | Updating state inside a Provider is batched identically to `useState`/`useReducer` across events, promises, and timeouts. |
| **StrictMode Behavior** | Double-invokes Provider render functions and state initializers in dev to expose impure `value` construction. |
| **React Compiler Impact** | Automatically memoizes inline `{ state, actions }` objects passed to `value={...}`, preventing accidental reference churn. |

---

## 3. Real-World Code Examples

### Example 1 (Basic): React 19 `<Context value={...}>` and `use(Context)`

React 19 lets you render `<ThemeContext value={...}>` directly without `.Provider`, and read it with `use(ThemeContext)`:

```tsx
// features/theme/state/themeContext.tsx
import { createContext, use, useState } from "react";

type Theme = "light" | "dark";
type ThemeContextValue = { theme: Theme; toggle: () => void };

const ThemeContext = createContext<ThemeContextValue | null>(null);

export function ThemeProvider({ children }: { children: React.ReactNode }) {
  const [theme, setTheme] = useState<Theme>("light");
  const toggle = () => setTheme((prev) => (prev === "light" ? "dark" : "light"));

  return <ThemeContext value={{ theme, toggle }}>{children}</ThemeContext>;
}

export function useThemeContext() {
  const ctx = use(ThemeContext);
  if (!ctx) throw new Error("useThemeContext must be used within <ThemeProvider>");
  return ctx;
}
```

Notice `null` as the default value + throwing when missing: this avoids silent bugs where a component reads a stale fallback outside the Provider.

### Example 2 (Realistic): Splitting State & Actions + `model/` / `ui/` Separation

Splitting `StateContext` from `ActionsContext` ensures action-only buttons **never re-render** when state changes:

```tsx
// features/notifications/state/notificationContext.tsx
import { createContext, use, useMemo, useState } from "react";

export type ToastItem = { id: string; message: string };
type NotificationActions = {
  notify: (message: string) => void;
  dismiss: (id: string) => void;
};

const NotificationStateContext = createContext<readonly ToastItem[] | null>(null);
const NotificationActionsContext = createContext<NotificationActions | null>(null);

export function NotificationProvider({ children }: { children: React.ReactNode }) {
  const [toasts, setToasts] = useState<ToastItem[]>([]);

  const actions = useMemo<NotificationActions>(
    () => ({
      notify: (message) =>
        setToasts((prev) => [...prev, { id: crypto.randomUUID(), message }]),
      dismiss: (id) =>
        setToasts((prev) => prev.filter((t) => t.id !== id)),
    }),
    []
  );

  return (
    <NotificationActionsContext value={actions}>
      <NotificationStateContext value={toasts}>{children}</NotificationStateContext>
    </NotificationActionsContext>
  );
}

export function useNotificationState() {
  const state = use(NotificationStateContext);
  if (!state) throw new Error("Missing <NotificationProvider>");
  return state;
}

export function useNotificationActions() {
  const actions = use(NotificationActionsContext);
  if (!actions) throw new Error("Missing <NotificationProvider>");
  return actions;
}
```

```ts
// features/notifications/model/useNotificationViewModel.ts
import { useNotificationActions, useNotificationState } from "../state/notificationContext";

export function useNotificationViewModel() {
  const toasts = useNotificationState();
  const { dismiss } = useNotificationActions();
  return { toasts, onDismiss: dismiss };
}
```

```tsx
// features/notifications/ui/ToastList.tsx — pure UI, zero Context imports
import type { ToastItem } from "../state/notificationContext";

type ToastListProps = {
  toasts: readonly ToastItem[];
  onDismiss: (id: string) => void;
};

export function ToastList({ toasts, onDismiss }: ToastListProps) {
  return (
    <ul aria-live="polite">
      {toasts.map((t) => (
        <li key={t.id}>
          <span>{t.message}</span>
          <button type="button" onClick={() => onDismiss(t.id)}>Dismiss</button>
        </li>
      ))}
    </ul>
  );
}
```

### Example 3 (Edge Case): Conditional `use(Context)` in React 19

Unlike `useContext`, React 19's `use()` can be called after an early return:

```tsx
import { use } from "react";
import { ThemeContext } from "../state/themeContext";

export function useOptionalTheme(enabled: boolean) {
  if (!enabled) return "light" as const;
  const ctx = use(ThemeContext);
  return ctx?.theme ?? "light";
}
```

### Example 4 (Failure Mode & Fix): Inline Provider State in `App` vs `children` Composition

```tsx
// FAILURE MODE: state lives in App directly, re-rendering <ExpensiveTree /> on every tick
function BadApp() {
  const [count, setCount] = useState(0);
  return (
    <CountContext value={count}>
      <button onClick={() => setCount((c) => c + 1)}>Inc</button>
      <ExpensiveTree /> {/* Re-renders every click because BadApp re-executes! */}
    </CountContext>
  );
}

// FIX: encapsulate state inside Provider taking `children`
function CountProvider({ children }: { children: React.ReactNode }) {
  const [count, setCount] = useState(0);
  return <CountContext value={count}>{children}</CountContext>;
}
// <CountProvider><ExpensiveTree /></CountProvider> -> ExpensiveTree reference is unchanged!
```

```text
Output:
- Action-only consumer calling useNotificationActions(): 0 re-renders when a toast is added
- ExpensiveTree passed as children to CountProvider: 0 re-renders on count increment
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Believing `React.memo` blocks Context updates** | Context propagation notifies subscribed Fibers directly, bypassing prop shallow-equality checks. | Split Contexts by update rate or switch to Zustand/Jotai with selectors. |
| **Calling `useContext` inside `ui/` components** | Couples presentational UI to a tree Provider, preventing isolated rendering in tests/Storybook. | Read Context in `model/` view-model hooks and pass plain props to `ui/`. |
| **Putting one giant `{ user, theme, cart }` Context at root** | Any cart update re-renders every theme and user consumer across the entire app. | Split into `AuthContext`, `ThemeContext`, and `CartContext` scoped to features. |
| **Inline `{ state, setState }` without `children` isolation** | New object reference every parent render triggers all consumers even when values didn't change. | Isolate state in a `Provider({ children })` component and memoize `value` (or enable React Compiler). |
| **Using Context for 60fps values (scroll, drag, timers)** | Every animation frame re-renders every consumer subtree. | Use refs, `motion/react` `MotionValue`, or an external store/signal. |
| **Exporting raw `MyContext` with a fake default** | Consumers forget `<MyProvider>` and silently read stale default values. | Keep `MyContext` private; export `<MyProvider>` and a throwing `useMyContext()` hook. |

---

## 5. React Internals: Beneath the Abstraction

During the **Render Phase**, React maintains a `valueStack` for every `Context` object:
- When `<MyContext value={next}>` renders, React compares `Object.is(prevValue, nextValue)`.
- If they differ, React calls `propagateContextChange`, walking down the Fiber subtree (`child` / `sibling` pointers).
- Every Fiber whose `dependencies` linked list contains `MyContext` gets `lanes` merged with the current render lane—**even if an ancestor `React.memo` bailed out**.
- In React 19, `use(Context)` reads the same `readContext(Context)` internal primitive as `useContext`, but without the `HookDispatcher` sequential-order constraint.

---

## 6. Performance, Bundling & React Compiler

- **React Compiler 1.0**: Automatically memoizes the `value` object in `<MyContext value={{ theme, toggle }}>` so you rarely need manual `useMemo`/`useCallback` in Providers.
- **When Context is still too slow**: If 50+ components subscribe to a single Context and only 2 need a changing field, Compiler cannot help—split the Context or migrate to Zustand/Jotai.
- **Profiling**: Use React DevTools Profiler → *"Record why each component rendered"*. Look for `"Context changed"` on components that didn't visually change.

---

## 7. Accessibility (a11y) & Usability

- **Theme Context & `prefers-color-scheme`**: Respect OS-level reduced-motion and color-scheme preferences on initial load, and sync `document.documentElement.dataset.theme` in an effect inside `state/`—never inside `ui/`.
- **Live Regions for Shared Notifications**: Pair `NotificationProvider` with a single `aria-live="polite"` region in `ui/ToastList.tsx` so screen readers announce updates without stealing focus.

---

## 8. Testing & Verification Patterns

Test `ui/` with plain props (no Provider), and test `model/` hooks with a minimal Provider wrapper:

```tsx
// features/notifications/model/useNotificationViewModel.test.tsx
import { act, renderHook } from "@testing-library/react";
import { describe, expect, it } from "vitest";
import { NotificationProvider, useNotificationActions } from "../state/notificationContext";
import { useNotificationViewModel } from "./useNotificationViewModel";

describe("useNotificationViewModel", () => {
  it("adds and dismisses notifications", () => {
    const wrapper = ({ children }: { children: React.ReactNode }) => (
      <NotificationProvider>{children}</NotificationProvider>
    );

    const { result } = renderHook(
      () => ({ vm: useNotificationViewModel(), actions: useNotificationActions() }),
      { wrapper }
    );

    act(() => result.current.actions.notify("Saved!"));
    expect(result.current.vm.toasts).toHaveLength(1);

    const id = result.current.vm.toasts[0].id;
    act(() => result.current.vm.onDismiss(id));
    expect(result.current.vm.toasts).toHaveLength(0);
  });
});
```

---

## 9. Version History & Migration (React 17 → 18 → 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `<Ctx.Provider value={...}>` + `useContext(Ctx)` | Legacy `contextTypes` / `childContextTypes` deprecated. |
| **React 18** | Automatic batching on Context state updates | StrictMode double-renders Providers in dev; ensure `value` creation is pure. |
| **React 19** | `<Ctx value={...}>` replaces `.Provider`; `use(Ctx)` allows conditional reads | Replace `<Ctx.Provider>` with `<Ctx>` in new code; `.Provider` remains supported for compatibility. |

---

## 10. Security & Hardening

- **Never put sensitive secrets in a root Context** that wraps untrusted third-party widget subtrees—any descendant component can read any Context above it if exported. Keep Context objects module-private.
- **Guard SSR hydration**: If `ThemeProvider` reads `localStorage` or `matchMedia`, initialize with a safe server default and sync in `useEffect` (or an inline head script) to avoid hydration mismatches.

---

## 11. Real-World Case Study

**Scenario**: A SaaS settings page wrapped the entire workspace in `<WorkspaceContext value={{ user, org, permissions, sidebarOpen, activeModal, setSidebarOpen }}>`. Typing in a search input inside `Sidebar` triggered a `setSidebarOpen` parent render, causing the 200-row billing table to re-render on every interaction.

**Fix**:
1. Split into `AuthContext` (static session), `SidebarActionsContext` (stable callbacks), and `SidebarStateContext` (boolean).
2. Moved `WorkspaceProvider` state inside a `children`-accepting wrapper.
3. Exposed `useSidebarViewModel()` in `model/` and passed plain props to `ui/Sidebar.tsx`.
4. Billing table re-renders dropped to **0** during sidebar interactions.

---

## 12. Interview Q&A

<details>
<summary>1. Why is React Context not considered a full state management solution?</summary>
Context only solves value delivery (avoiding prop drilling). It does not store state itself (you still use `useState`/`useReducer`), has no selector mechanism for partial subscriptions, and cannot be read outside the React component tree.
</details>

<details>
<summary>2. Does wrapping a consumer in React.memo prevent Context re-renders?</summary>
No. `React.memo` only skips re-renders when props are shallowly equal. When a Context value changes (`Object.is`), React's `propagateContextChange` marks every consumer Fiber dirty regardless of `React.memo`.
</details>

<details>
<summary>3. What is new for Context in React 19?</summary>
React 19 lets you render `<MyContext value={...}>` directly instead of `<MyContext.Provider value={...}>`, and introduces `use(MyContext)`, which can be called conditionally inside `if` statements or loops unlike `useContext`.
</details>

<details>
<summary>4. How does splitting StateContext and ActionsContext improve performance?</summary>
Because `actions` (wrapping `setState` functional updaters or `useReducer`'s `dispatch`) never change identity, components that only trigger actions subscribe solely to `ActionsContext` and never re-render when state updates.
</details>

<details>
<summary>5. How does the children prop pattern prevent unnecessary re-renders in a Provider?</summary>
When a Provider component accepts `children` and holds `useState` internally, the `children` React elements were created by the Provider's parent. When the Provider's state updates, `children` keeps the exact same element reference, so React bails out of re-rendering non-consuming subtrees.
</details>

<details>
<summary>6. Why should createContext use null as default with a throwing custom hook?</summary>
Using `null` with a runtime check (`if (!ctx) throw new Error(...)`) catches missing-Provider bugs immediately with a clear message and narrows the TypeScript type without requiring consumers to handle `null` everywhere.
</details>

<details>
<summary>7. When should you migrate away from Context to Zustand or Jotai?</summary>
When state updates frequently (drag, live telemetry), when many components read different slices of a large state object, or when non-React code (API interceptors, WebSocket handlers) needs to read or write state.
</details>

<details>
<summary>8. How do you keep React Context compliant with strict ui/ layer boundaries?</summary>
Define the Context and Provider in `state/`, read it inside a `model/` view-model hook (`useFeatureViewModel`), and pass plain props and callbacks down to presentational `ui/` components.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Convert a React 18 Context Provider to React 19 syntax</summary>

Update `<AuthContext.Provider value={auth}>` and `useContext(AuthContext)` to React 19 idioms.

**Solution:**
```tsx
import { createContext, use } from "react";

const AuthContext = createContext<{ userId: string } | null>(null);

export function AuthProvider({ userId, children }: { userId: string; children: React.ReactNode }) {
  return <AuthContext value={{ userId }}>{children}</AuthContext>;
}

export function useAuth() {
  const ctx = use(AuthContext);
  if (!ctx) throw new Error("useAuth must be used inside <AuthProvider>");
  return ctx;
}
```

</details>

<details>
<summary>Exercise 2 (Easy): Fix a missing-Provider silent bug</summary>

Replace `createContext({ count: 0, inc: () => {} })` with a safe throwing pattern.

**Solution:**
```tsx
const CounterContext = createContext<{ count: number; inc: () => void } | null>(null);

export function useCounter() {
  const ctx = use(CounterContext);
  if (!ctx) throw new Error("useCounter must be used within <CounterProvider>");
  return ctx;
}
```

</details>

<details>
<summary>Exercise 3 (Medium): Split a single ModalContext into State and Actions</summary>

Refactor a `ModalContext` holding `{ isOpen, open, close }` so `<OpenModalButton />` never re-renders when `isOpen` toggles.

**Solution:**
```tsx
const ModalOpenContext = createContext<boolean | null>(null);
const ModalActionsContext = createContext<{ open: () => void; close: () => void } | null>(null);

export function ModalProvider({ children }: { children: React.ReactNode }) {
  const [isOpen, setIsOpen] = useState(false);
  const actions = useMemo(() => ({ open: () => setIsOpen(true), close: () => setIsOpen(false) }), []);
  return (
    <ModalActionsContext value={actions}>
      <ModalOpenContext value={isOpen}>{children}</ModalOpenContext>
    </ModalActionsContext>
  );
}
```

</details>

<details>
<summary>Exercise 4 (Medium): Conditionally read Context with React 19 use()</summary>

Write `useThemeOverride(override?: "light" | "dark")` that returns `override` immediately if provided, otherwise reads `ThemeContext` via `use()`.

**Solution:**
```tsx
import { use } from "react";
import { ThemeContext } from "./themeContext";

export function useThemeOverride(override?: "light" | "dark") {
  if (override) return override;
  const ctx = use(ThemeContext);
  if (!ctx) throw new Error("ThemeProvider required when no override is passed");
  return ctx.theme;
}
```

</details>

<details>
<summary>Exercise 5 (Hard): Fix a Provider that re-renders an expensive chart on every state tick</summary>

Move `useState` out of `DashboardPage` into a `FilterProvider({ children })` so `<HeavyChart />` does not re-render when `filter` changes.

**Solution:**
```tsx
function FilterProvider({ children }: { children: React.ReactNode }) {
  const [filter, setFilter] = useState("");
  const value = useMemo(() => ({ filter, setFilter }), [filter]);
  return <FilterContext value={value}>{children}</FilterContext>;
}

export function DashboardPage() {
  return (
    <FilterProvider>
      <FilterInputContainer />
      <HeavyChart /> {/* Not a consumer of FilterContext -> 0 re-renders */}
    </FilterProvider>
  );
}
```

</details>

<details>
<summary>Exercise 6 (Hard): Write a Vitest render-count assertion verifying ActionsContext stability</summary>

Verify that a component reading only `useNotificationActions()` renders only once even after `notify()` is called twice.

**Solution:**
```tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { describe, expect, it } from "vitest";
import { NotificationProvider, useNotificationActions } from "./notificationContext";

describe("NotificationActionsContext stability", () => {
  it("does not re-render action-only consumers", async () => {
    let renders = 0;
    function Trigger() {
      renders += 1;
      const { notify } = useNotificationActions();
      return <button onClick={() => notify("hi")}>Notify</button>;
    }
    render(<NotificationProvider><Trigger /></NotificationProvider>);
    await userEvent.click(screen.getByRole("button"));
    await userEvent.click(screen.getByRole("button"));
    expect(renders).toBe(1);
  });
});
```

</details>

---

**Navigation:** [← Previous: 00 — Choosing State Management](./00-choosing-state-management.md) | [Module Index](./README.md) | [Next: 02 — Reducer and Context Pattern →](./02-reducer-and-context-pattern.md)
