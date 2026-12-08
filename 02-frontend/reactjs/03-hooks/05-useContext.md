# useContext

- **Topic**: `03-hooks`
- **React version**: React 19+ (`<Context value={...}>` replaces `<Context.Provider>`, and `use(Context)` supports conditional consumption)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: React Compiler 1.0 auto-memoizes provider `value` objects (`useMemo` no longer needed just to stabilize `{ theme, toggleTheme }`), preventing accidental consumer re-renders.

---

## 1. Concept Overview

Context lets a parent component broadcast data to **any descendant in its subtree** without prop drilling through intermediate components. `useContext(SomeContext)` (or React 19's `use(SomeContext)`) subscribes a component to the nearest `<SomeContext value={...}>` above it.

```mermaid
flowchart TD
  P["<ThemeContext value={theme}>"] --> L["Layout (does not read context -> skipped!)"]
  L --> S["Sidebar"]
  S --> B["ButtonContainer: useContext(ThemeContext)"]
```

In our layered architecture:
- **`model/` / `app/`**: Owns Context Providers for **low-frequency, tree-wide dependencies** (auth session, theme, locale, or injected `ApiClient` / `Notifier` interfaces). Wraps `useContext` in a typed custom hook (`useTheme()`, `useApiClient()`).
- **`ui/`**: Receives theme/user/action props from `model/` containers — **never** imports feature-level `api/` or `state/` Context hooks directly. (Design-system primitives in `shared/ui/` may share internal compound-component Context like `<Tabs>` / `<TabPanel>`.)

---

## 2. Key Mechanics & Architecture

1. **Create → Provide → Consume:**
   - `const ThemeContext = createContext<ThemeValue | null>(null)` at module scope.
   - Provide with React 19 `<ThemeContext value={...}>` (legacy `<ThemeContext.Provider value={...}>` still works).
   - Consume with `useContext(ThemeContext)` or conditionally with `use(ThemeContext)`.
2. **Default Value Fallback:** The argument to `createContext(defaultValue)` is **only** used when no matching provider exists above the consumer.
3. **Custom Hook Guard:** Wrap `useContext` in a custom hook that throws a clear error if `ctx === null`, giving TypeScript non-null narrowing and catching missing providers immediately.
4. **Context Re-Render Myths Debunked:**
   - *Myth 1: "When a Context Provider re-renders, every component inside it re-renders."* **False.** If the Provider wraps `{children}` passed from above, intermediate components that don't call `useContext` are **not** re-rendered by the context change—only components that actually consume that Context re-render when `Object.is(prevValue, nextValue)` is `false`.
   - *Myth 2: "Context replaces Zustand or TanStack Query."* **False.** Context has no selector mechanism; every consumer re-renders on any `value` change, making it poor for high-frequency state.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Render phase reads nearest ancestor Fiber's context value |
| **Batching Semantics** | State updates in the Provider batch normally and propagate to all subscribed consumers in one commit |
| **StrictMode Behavior** | Double-renders Provider and consumers in dev; context reads must remain pure |
| **React Compiler Impact** | Compiler 1.0 auto-memoizes `value={{ state, actions }}` in Providers, avoiding manual `useMemo` |

---

## 3. Real-World Code Examples

### Basic: React 19 `<Context value={...}>` + Guarded Custom Hook

```tsx
import { createContext, useContext, useState, type ReactNode } from 'react';

interface ThemeContextValue {
  theme: 'light' | 'dark';
  toggleTheme: () => void;
}

const ThemeContext = createContext<ThemeContextValue | null>(null);

export function ThemeProvider({ children }: { children: ReactNode }) {
  const [theme, setTheme] = useState<'light' | 'dark'>('light');
  const toggleTheme = () => setTheme((t) => (t === 'light' ? 'dark' : 'light'));

  return <ThemeContext value={{ theme, toggleTheme }}>{children}</ThemeContext>;
}

export function useTheme(): ThemeContextValue {
  const ctx = useContext(ThemeContext);
  if (!ctx) throw new Error('useTheme must be used within ThemeProvider');
  return ctx;
}
```

### Realistic: Dependency Injection of `ApiClient` (`api/` + `model/` + `ui/`)

Using Context to inject an `ApiClient` interface lets `model/` hooks swap real HTTP clients for in-memory fakes in Vitest without `ui/` knowing anything about `api/`.

```ts
// features/billing/api/billingClient.ts
export interface BillingClient {
  getBalance(): Promise<number>;
}
```

```tsx
// features/billing/model/BillingClientContext.tsx
import { createContext, useContext, type ReactNode } from 'react';
import type { BillingClient } from '../api/billingClient';

const BillingClientContext = createContext<BillingClient | null>(null);

export function BillingClientProvider({ client, children }: { client: BillingClient; children: ReactNode }) {
  return <BillingClientContext value={client}>{children}</BillingClientContext>;
}

export function useBillingClient(): BillingClient {
  const client = useContext(BillingClientContext);
  if (!client) throw new Error('BillingClientProvider is missing');
  return client;
}
```

```tsx
// features/billing/ui/BalanceCardView.tsx (UI only — props in, zero Context imports)
export function BalanceCardView({ balance }: { balance: number }) {
  return <section aria-label="Account balance">${balance.toFixed(2)}</section>;
}
```

### Edge Case: Conditional Consumption with React 19 `use(Context)`

Unlike `useContext`, React 19's `use(Context)` can be called inside `if` blocks or after early returns:

```tsx
import { createContext, use } from 'react';

const DebugContext = createContext({ showDiagnostics: false });

export function DiagnosticBadge({ isAdmin }: { isAdmin: boolean }) {
  if (!isAdmin) return null;
  const { showDiagnostics } = use(DebugContext); // ✅ Valid in React 19+
  return showDiagnostics ? <span>Debug Mode</span> : null;
}
```

### Failure Mode & Fix: High-Frequency State in Context

Putting rapidly changing values (mouse coordinates, scroll offsets, keystroke-level form inputs) in Context forces every consumer in the tree to re-render at 60fps. Keep fast-changing state local (`useState` / `useRef`) or in a selector-based store (Zustand `useShallow`).

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Using Context before trying `children` composition | Adds unnecessary indirection for 1–2 levels | Pass `<Button />` as `children` or a prop first |
| Passing inline `value={{ a, b }}` without React Compiler | New object identity re-renders all consumers on every Provider render | Enable React Compiler 1.0, memoize with `useMemo`, or split contexts |
| Exporting raw `MyContext` instead of `useMyContext()` | Missing provider silently returns `null`/`undefined` | Export a custom hook that throws when `ctx === null` |
| Putting fast-changing values (scroll/input) in Context | Broadcasts updates to every consumer without selectors | Use local state or Zustand with selectors in `state/`/`model/` |
| Creating `createContext()` inside a component body | Recreates a brand-new Context identity every render | Always call `createContext()` at module top level |
| Calling `useContext(AuthContext)` inside `ui/` components | Couples presentational UI to app providers | Read in `model/` container; pass `userName`/`onLogout` props to `ui/` |

---

## 5. React Internals: Beneath the Abstraction

React propagates Context changes through Fiber's `dependencies` list:
1. When `<SomeContext value={next}>` renders and `!Object.is(prev, next)`, React calls `propagateContextChange`, walking the Fiber subtree.
2. Intermediate Fibers that do **not** have `SomeContext` in their `fiber.dependencies` linked list are skipped (if their props/children didn't change).
3. Any Fiber that called `useContext(SomeContext)` or `use(SomeContext)` gets marked with the update lane so it re-renders even through `React.memo`.

---

## 6. Performance, Bundling & React Compiler

- **Splitting Read vs. Dispatch Contexts:** When combining `useReducer` + Context, place `StateContext` and `DispatchContext` in separate contexts so components that only dispatch actions never re-render when state changes.
- **React Compiler 1.0:** Automatically memoizes `value={{ state, actions }}` inside Providers and skips re-rendering intermediate JSX.
- **Zero External Bundle Cost:** Context is built into `react` (`0` extra dependencies).

---

## 7. Accessibility (a11y) & Usability

- **Locale / Direction (`dir`) Context:** Propagate `locale` and `dir="ltr" | "rtl"` via Context to root layout wrappers so assistive technologies and keyboard navigation adapt consistently.
- **Reduced Motion / High Contrast:** Expose accessibility preferences via Context in `app/` and pass boolean flags (`prefersReducedMotion`) down to `ui/` components.

---

## 8. Testing & Verification Patterns

- **`ui/` components:** Test with **zero Providers** — pass plain props (`<BalanceCardView balance={42} />`).
- **`model/` hooks:** Wrap `renderHook` with `<BillingClientProvider client={fakeClient}>` to inject in-memory fakes cleanly.
- **Guard test:** Verify `useTheme()` throws a descriptive error when rendered outside `<ThemeProvider>`.

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `<Context.Provider value={...}>` + `useContext(Context)` | Legacy `contextTypes` deprecated |
| **React 18** | Same API; StrictMode double-renders Provider & consumers | Ensure Provider `value` creation is pure |
| **React 19 (19.0–19.3)** | `<Context value={...}>` shorthand; `use(Context)` works conditionally; `<Context.Provider>` marked legacy | Migrate `<Ctx.Provider>` to `<Ctx>` and use `use(Ctx)` for conditional reads |

---

## 10. Security & Hardening

- **Never Expose Secrets in Public Contexts:** Keep auth tokens in `HttpOnly` cookies or behind an `api/` client interface rather than storing raw tokens in a React Context readable via DevTools.
- **Validate Context Defaults:** Throw in custom hooks when a security-critical Context (`AuthContext`, `PermissionContext`) is missing instead of falling back to permissive defaults.

---

## 11. Real-World Case Study

An enterprise SaaS app stored `{ user, notifications, sidebarOpen, searchQuery }` in a single `AppContext`. Every keystroke in the global search bar re-rendered 45 components across the page, causing 120ms input lag. Splitting `searchQuery` into local `model/` state, moving `sidebarOpen` to a Zustand UI store, and keeping only `{ user }` + `ApiClient` in React 19 `<Context value={...}>` providers dropped keystroke latency from 120ms to under 4ms.

---

## 12. Interview Q&A

<details>
<summary>1. What changed for Context in React 19?</summary>

You can render `<MyContext value={...}>` directly without `.Provider`, and you can read Context conditionally or inside loops using `use(MyContext)`.

</details>

<details>
<summary>2. Does a Context update re-render every component inside the Provider?</summary>

No. If the Provider renders `{children}`, intermediate components that don't consume the Context and whose props didn't change are skipped. Only components calling `useContext`/`use` on that Context re-render.

</details>

<details>
<summary>3. Why should you wrap `useContext` in a custom hook like `useTheme()`?</summary>

It hides the raw Context object, provides a single place to enforce a non-null check (throwing a clear error if the Provider is missing), and narrows the TypeScript return type.

</details>

<details>
<summary>4. When is component composition better than Context?</summary>

When you only need to avoid passing props through 1–3 intermediate layout components. Passing `<UserBadge user={user} />` as `children` or a slot prop solves prop drilling without creating a Provider.

</details>

<details>
<summary>5. Why is Context a poor fit for high-frequency state like mouse position or form keystrokes?</summary>

Context lacks fine-grained selectors: any change to the Provider's `value` re-renders **every** consumer, even those that only read an unchanged property.

</details>

<details>
<summary>6. How do you prevent `value={{ state, dispatch }}` from re-rendering all consumers?</summary>

Split into two contexts (`StateContext` and `DispatchContext`), or let React Compiler 1.0 / `useMemo` stabilize the `value` object and keep `dispatch` stable.

</details>

<details>
<summary>7. What happens if a component calls `useContext(MyContext)` with no Provider above it?</summary>

It receives the `defaultValue` passed to `createContext(defaultValue)`.

</details>

<details>
<summary>8. How does Context support Dependency Inversion in our layered architecture?</summary>

`model/` defines a Context holding an `ApiClient` or `Notifier` **interface**. Production `app/` provides the real HTTP adapter, while Vitest `renderHook` tests provide an in-memory fake—leaving `ui/` completely decoupled.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Convert `<ThemeContext.Provider>` to React 19 Syntax</summary>

**Solution:**
```tsx
import { createContext } from 'react';

const ThemeContext = createContext<'light' | 'dark'>('light');

export function AppShell({ children }: { children: React.ReactNode }) {
  return <ThemeContext value="dark">{children}</ThemeContext>;
}
```

</details>

<details>
<summary>Exercise 2 (Easy): Add a Missing-Provider Guard Hook</summary>

**Solution:**
```tsx
import { createContext, useContext } from 'react';

const LocaleContext = createContext<string | null>(null);

export function useLocale(): string {
  const locale = useContext(LocaleContext);
  if (locale === null) {
    throw new Error('useLocale must be used inside LocaleProvider');
  }
  return locale;
}
```

</details>

<details>
<summary>Exercise 3 (Medium): Solve Prop Drilling with Composition Instead of Context</summary>

**Solution:**
```tsx
function PageLayout({ header, content }: { header: React.ReactNode; content: React.ReactNode }) {
  return (
    <div>
      <header>{header}</header>
      <main>{content}</main>
    </div>
  );
}

export function Dashboard({ userName }: { userName: string }) {
  return <PageLayout header={<span>{userName}</span>} content={<p>Overview</p>} />;
}
```

</details>

<details>
<summary>Exercise 4 (Medium): Conditionally Read Context with React 19 `use()`</summary>

**Solution:**
```tsx
import { createContext, use } from 'react';

const FeatureContext = createContext({ betaToolbar: false });

export function Toolbar({ isEnabled }: { isEnabled: boolean }) {
  if (!isEnabled) return null;
  const { betaToolbar } = use(FeatureContext);
  return <div>{betaToolbar ? 'Beta Toolbar' : 'Standard Toolbar'}</div>;
}
```

</details>

<details>
<summary>Exercise 5 (Hard): Split State and Dispatch Contexts to Avoid Unnecessary Re-Renders</summary>

**Solution:**
```tsx
import { createContext, useContext, useReducer, type Dispatch, type ReactNode } from 'react';

type Action = { type: 'inc' } | { type: 'reset' };
const CountStateContext = createContext<number | null>(null);
const CountDispatchContext = createContext<Dispatch<Action> | null>(null);

function reducer(state: number, action: Action): number {
  return action.type === 'inc' ? state + 1 : 0;
}

export function CountProvider({ children }: { children: ReactNode }) {
  const [count, dispatch] = useReducer(reducer, 0);
  return (
    <CountStateContext value={count}>
      <CountDispatchContext value={dispatch}>{children}</CountDispatchContext>
    </CountStateContext>
  );
}

export function useCountDispatch() {
  const d = useContext(CountDispatchContext);
  if (!d) throw new Error('Missing CountProvider');
  return d;
}
```

</details>

<details>
<summary>Exercise 6 (Hard): Inject a Fake `Notifier` via Context for `model/` Testing</summary>

**Solution:**
```tsx
import { createContext, useContext, type ReactNode } from 'react';

export interface Notifier {
  notify(message: string): void;
}

const NotifierContext = createContext<Notifier | null>(null);

export function NotifierProvider({ notifier, children }: { notifier: Notifier; children: ReactNode }) {
  return <NotifierContext value={notifier}>{children}</NotifierContext>;
}

export function useNotifier(): Notifier {
  const n = useContext(NotifierContext);
  if (!n) throw new Error('NotifierProvider missing');
  return n;
}
```

</details>

---

**Navigation:** [← Previous: useRef](./04-useRef.md) | [Module Index](./README.md) | [Next: useReducer →](./06-useReducer.md)
