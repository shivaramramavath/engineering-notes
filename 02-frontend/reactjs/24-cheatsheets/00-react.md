# React 19.3 Cheatsheet

> **Version baseline:** React 19.3 | React Compiler 1.0 | TypeScript 7.0 | **Layer:** `ui/` (presentational) & `app/` (shell)

---

## 1. Component Structure & `ref` as a Regular Prop

In React 19+, `forwardRef` is no longer needed—accept `ref` directly in props. Function components also support Fragment Refs in React 19.3.

```tsx
import { type ComponentProps } from 'react';

interface CardProps extends ComponentProps<'article'> {
  title: string;
  badge?: string;
  variant?: 'default' | 'highlight';
}

// React 19: `ref` is a standard prop (no forwardRef wrapper)
export function Card({
  title,
  badge,
  variant = 'default',
  ref,
  children,
  ...props
}: CardProps) {
  return (
    <article ref={ref} className={`card ${variant}`} {...props}>
      <header>
        <h3>{title}</h3>
        {badge && <span className="badge">{badge}</span>}
      </header>
      <div>{children}</div>
    </article>
  );
}
```

---

## 2. `<Context value={...}>` & Native Document Metadata

React 19 lets you render `<ThemeContext value={...}>` directly (replacing `<ThemeContext.Provider>`) and hoist `<title>`, `<meta>`, and `<link precedence="default">` into `<head>` from any component.

```tsx
import { createContext, use } from 'react';

type Theme = 'light' | 'dark';
const ThemeContext = createContext<Theme>('light');

export function AppShell({ children }: { children: React.ReactNode }) {
  return (
    <ThemeContext value="dark">
      <title>Dashboard — Acme App</title>
      <meta name="description" content="Workspace overview" />
      {children}
    </ThemeContext>
  );
}

export function ThemeBadge() {
  const theme = use(ThemeContext);
  return <span>Theme: {theme}</span>;
}
```

---

## 3. `<Activity>` (19.2+) & `<ViewTransition>` (19.3)

| Primitive | Purpose | Key Behavior |
| :--- | :--- | :--- |
| `<Activity mode="visible" \| "hidden">` | Pre-render or hide subtrees without losing state | Preserves DOM/component state when `"hidden"`, cleans up effects, deprioritizes updates |
| `<ViewTransition>` | Declarative View Transitions API wrapper | Coordinates animated layout/route transitions inside `startTransition` |

```tsx
import { Activity, ViewTransition } from 'react';

export function TabPanel({ activeTab }: { activeTab: 'overview' | 'logs' }) {
  return (
    <ViewTransition>
      <Activity mode={activeTab === 'overview' ? 'visible' : 'hidden'}>
        <OverviewPanel />
      </Activity>
      <Activity mode={activeTab === 'logs' ? 'visible' : 'hidden'}>
        <LogsPanel />
      </Activity>
    </ViewTransition>
  );
}
```

---

## 4. Common JSX, Conditional & List Patterns

```tsx
// 1. Ternary for A/B branches
{isLoggedIn ? <UserAvatar name={user.name} /> : <LoginButton onClick={onLogin} />}

// 2. Boolean guard — NEVER `{items.length && <List />}` (renders `0`!)
{items.length > 0 && <ItemList items={items} />}

// 3. Early returns for loading / error states in ui/
if (isLoading) return <Spinner label="Loading items" />;
if (errorMessage) return <ErrorBanner message={errorMessage} onRetry={onRetry} />;

// 4. Stable unique keys — NEVER array index when list can reorder/filter
<ul>
  {users.map((user) => (
    <li key={user.id}>{user.name}</li>
  ))}
</ul>
```

---

## 5. Portals, Error Boundaries & Resource Preloading

```tsx
import { createPortal, preload, preinit } from 'react-dom';
import { ErrorBoundary } from 'react-error-boundary';

// Preload critical assets ahead of render
preload('/fonts/inter.woff2', { as: 'font', type: 'font/woff2', crossOrigin: 'anonymous' });
preinit('/styles/critical.css', { as: 'style', precedence: 'high' });

export function ModalPortal({ children }: { children: React.ReactNode }) {
  const mount = document.getElementById('modal-root') ?? document.body;
  return createPortal(children, mount);
}

export function SafePanel({ children }: { children: React.ReactNode }) {
  return (
    <ErrorBoundary fallback={<p role="alert">Something went wrong.</p>}>
      {children}
    </ErrorBoundary>
  );
}
```

---

## 6. React Compiler 1.0 & `ui/` Layer Rules

- **React Compiler 1.0:** Automatically memoizes JSX, derived values, and callbacks at build time. Do not clutter components with manual `useMemo`/`useCallback` unless profiling proves a specific escape hatch is needed.
- **`ui/` Layer Rule (`RR_ARCHITECTURE_RULES.md`):** Presentational components receive **props in, events out**. They NEVER import `api/`, `state/`, `model/`, `domain/` business logic, `useQuery`, Zustand stores, `useForm`, or router hooks.

---

## 7. React 17/18 -> 19.3 Deprecations Quick-Table

| Legacy Pattern | React 19.3 Replacement |
| :--- | :--- |
| `forwardRef((props, ref) => ...)` | Accept `ref` as a regular prop |
| `<MyContext.Provider value={v}>` | `<MyContext value={v}>` |
| `Component.defaultProps = { ... }` | ES6 parameter defaults (`size = 'md'`) |
| `Component.propTypes = { ... }` | TypeScript interfaces |
| `useFormState` (`react-dom`) | `useActionState` (`react`) |
| `ReactDOM.render` / `hydrate` | `createRoot` / `hydrateRoot` |

---

**Navigation:** [Module Index](./README.md) | [Next: React Hooks →](./01-hooks.md)
