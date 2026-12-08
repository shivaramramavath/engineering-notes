# Legacy Component Patterns

- **Topic**: `05-component-design`
- **React version**: React 19+ (Migration from React 16.x–17.x patterns)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Custom hooks and layered `ui/` + `model/` + `domain/` modules eliminate HOC wrapper trees and render-prop pyramids, enabling clean React Compiler 1.0 optimization.

---

## 1. Concept Overview

Before React Hooks (React 16.8), sharing stateful logic across components required three patterns:
1. **Render Props**: Passing a function (`children` or `render`) that receives state and returns JSX.
2. **Higher-Order Components (HOCs)**: Functions `withAuth(Component)` returning an enhanced wrapper component.
3. **Rigid Container / Presentational Split**: A `UserListContainer` class/component fetching data via `useEffect` and rendering `UserListView`.

Modern React replaces most HOCs and logic-sharing render props with **custom hooks in `model/`**, while keeping the *spirit* of Container/Presentational in our **strict `ui/` vs. `model/` + `domain/`** architecture.

```text
Legacy Fat / HOC / Render-Prop Pyramid:
withRouter(withAuth(withTheme(Component)))  ──► Wrapper hell, prop collisions, lost refs

Modern Layered Architecture:
domain/   (pure TS business rules)
  ▲
model/    (useAuthViewModel, useUsersQuery — custom hooks)
  ▲
Container (thin 3-line wiring: const vm = useFeatureViewModel(); return <FeatureView {...vm} />)
  │
  ▼
ui/       (strictly presentational: props in, events out)
```

### When Legacy Patterns Still Appear
- **Render props** remain idiomatic for **per-item UI rendering** (`renderItem` in TanStack Virtual, React Hook Form `<Controller render={...}>`).
- **HOCs** remain in `React.memo` and legacy library wrappers (`withErrorBoundary`), though Error Boundaries themselves can use `react-error-boundary`.

---

## 2. Key Mechanics & Architecture

### Why HOCs Fell Out of Favor
- **Wrapper hell**: Deep DevTools trees (`WithAuth(WithTheme(WithData(Page)))`).
- **Prop collisions**: Two HOCs injecting the same prop name silently overwrite each other.
- **Implicit dependencies**: Components receive "magic" props from nowhere, complicating TypeScript types.
- **Ref & static loss**: Before React 19, HOCs needed `forwardRef` and `hoist-non-react-statics`.
- **Creating a HOC inside render**: Generates a new component identity every render, destroying child state.

### Technical Characteristics Table

| Property / Feature | Behavior / Specification |
| :--- | :--- |
| **Execution Phase** | Custom hooks execute directly inside the caller's Render phase; HOCs add extra Fiber layers. |
| **Batching Semantics** | Hook state updates batch identically to component state in React 19. |
| **StrictMode Behavior** | Double-invokes hook bodies and effects to surface impure subscriptions. |
| **React Compiler Impact** | Compiler optimizes flat custom hooks easily; dynamic HOCs and `cloneElement` resist static analysis. |

---

## 3. Real-World Code Examples

### Example 1: Migrating a Render Prop to a Custom Hook (`model/`)

```tsx
// ❌ Legacy Render Prop: nesting pyramids when combining multiple behaviors
function MouseTracker({ children }: { children: (pos: { x: number; y: number }) => React.ReactNode }) {
  const [pos, setPos] = useState({ x: 0, y: 0 });
  useEffect(() => {
    const onMove = (e: MouseEvent) => setPos({ x: e.clientX, y: e.clientY });
    window.addEventListener('mousemove', onMove);
    return () => window.removeEventListener('mousemove', onMove);
  }, []);
  return <>{children(pos)}</>;
}
```

```tsx
// ✅ Modern: Neutral DOM hook in shared/dom-hooks/ + pure ui/ component
// shared/dom-hooks/useMousePosition.ts
import { useEffect, useState } from 'react';

export function useMousePosition() {
  const [pos, setPos] = useState({ x: 0, y: 0 });
  useEffect(() => {
    const onMove = (e: MouseEvent) => setPos({ x: e.clientX, y: e.clientY });
    window.addEventListener('mousemove', onMove);
    return () => window.removeEventListener('mousemove', onMove);
  }, []);
  return pos;
}

// ui/CursorBadgeView.tsx (props in, events out)
export function CursorBadgeView({ x, y }: { x: number; y: number }) {
  return <p>Mouse at {x}, {y}</p>;
}
```

### Example 2: Migrating a HOC (`withLoading`) to Layered `model/` + `ui/`

```tsx
// ❌ Legacy HOC: wrapper hell + generic type gymnastics
function withLoading<P extends object>(Component: React.ComponentType<P>) {
  return function WithLoading({ isLoading, ...props }: P & { isLoading: boolean }) {
    if (isLoading) return <span>Loading...</span>;
    return <Component {...(props as P)} />;
  };
}
```

```tsx
// ✅ Modern: Guard/loading state handled cleanly in model/ + pure ui/
// ui/UserListView.tsx
export interface UserSummary {
  id: string;
  name: string;
}

export function UserListView({
  users,
  isLoading,
  onSelect,
}: {
  users: readonly UserSummary[];
  isLoading: boolean;
  onSelect: (id: string) => void;
}) {
  if (isLoading) return <p role="status">Loading users...</p>;
  return (
    <ul>
      {users.map((u) => (
        <li key={u.id}>
          <button type="button" onClick={() => onSelect(u.id)}>{u.name}</button>
        </li>
      ))}
    </ul>
  );
}
```

### Example 3: Edge Case — Where Render Props Are Still Idiomatic

Per-item rendering in virtualized lists or form controllers still uses render props because the parent owns per-row state/layout:

```tsx
// ui/VirtualRowList.tsx (generic list shell accepting renderItem)
import type { ReactNode } from 'react';

export function SimpleList<T extends { id: string }>({
  items,
  renderItem,
}: {
  items: readonly T[];
  renderItem: (item: T) => ReactNode;
}) {
  return <ul>{items.map((item) => <li key={item.id}>{renderItem(item)}</li>)}</ul>;
}
```

### Example 4: Failure Mode & Fix — Defining a HOC Inside Render

```tsx
// ❌ Failure Mode: Calling withBorder(Input) inside render creates a brand-new component type every render!
function BadForm() {
  const EnhancedInput = withLoading(UserListView); // State resets on every parent re-render!
  return <EnhancedInput isLoading={false} users={[]} onSelect={() => {}} />;
}

// ✅ Fix: Never create components/HOCs inside render; compose hooks in model/ and pass props to ui/
```

### Example 5: Modern React 19 — Thin Container Replacing Legacy `Container` Classes

```tsx
// model/UserListContainer.tsx
import { useUsersViewModel } from './useUsersViewModel';
import { UserListView } from '../ui/UserListView';

export function UserListContainer() {
  const vm = useUsersViewModel();
  return <UserListView users={vm.users} isLoading={vm.isLoading} onSelect={vm.selectUser} />;
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Writing new HOCs for data/auth injection** | Creates wrapper hell, prop collisions, and opaque types. | Extract a custom hook in `model/` or a route guard. |
| **Calling a HOC inside a component body** | Generates a new component function reference every render, unmounting state. | Define components at module scope; better yet, use hooks. |
| **Nesting 3+ render-prop components** | Callback pyramid obscures control flow. | Flatten with custom hooks (`const a = useA(); const b = useB()`). |
| **Rewriting working legacy code for fun** | Introduces regressions without business value. | Migrate leaf-first only when modifying that feature. |
| **Legacy Container fetching via raw `useEffect` + `fetch`** | Lacks caching, cancellation, and layer separation. | Use `api/` `ApiClient` + TanStack Query in `model/`. |
| **Putting `useAuth()` directly inside `ui/` after removing a HOC** | Trades HOC coupling for direct `ui/` layer violation. | Call `useAuth()` in `model/` and pass `user` props to `ui/`. |

---

## 5. React Internals: Beneath the Abstraction

1. **Fiber Tree Depth**: Each HOC adds an extra function-component Fiber node (`WithAuth` → `WithTheme` → `UserList`). Custom hooks flatten this into a single Fiber node with a linked list of `memoizedState` hook cells, reducing reconciliation overhead.
2. **Component Identity & Reconciliation**: React compares `element.type` by reference (`===`). A HOC invoked inside render produces a new function reference each pass, forcing React to unmount the old Fiber subtree and mount a fresh one.

---

## 6. Performance, Bundling & React Compiler

- **Flatter Trees**: Replacing 4 stacked HOCs with 4 hooks removes 4 Fiber allocations per instance.
- **React Compiler 1.0**: Analyzes hook calls inside `model/` and `ui/` statically; dynamic HOC factories with `props as P` casts are harder for static analysis to optimize.
- **Bundle Size**: Removing `hoist-non-react-statics` and legacy `recompose`-style HOC utilities trims runtime bundle weight.

---

## 7. Accessibility (a11y) & Usability

- **Loading & Status Announcements**: When migrating `withLoading` to `UserListView`, render `<p role="status">Loading users...</p>` so screen readers announce async transitions politely.
- **Ref Preservation**: Legacy HOCs frequently dropped `ref`s, breaking focus management (e.g., auto-focusing an input on modal open). Passing `ref` as a regular prop in React 19 `ui/` components restores reliable focus control.

---

## 8. Testing & Verification Patterns

Migrating from a HOC to `model/` + `ui/` lets you test business logic with `renderHook` and UI with plain props:

```tsx
import { render, screen } from '@testing-library/react';
import { describe, expect, it, vi } from 'vitest';
import { UserListView } from './UserListView';

describe('UserListView (migrated from withLoading HOC)', () => {
  it('renders loading status without any HOC wrapper', () => {
    render(<UserListView users={[]} isLoading={true} onSelect={vi.fn()} />);
    expect(screen.getByRole('status')).toHaveTextContent('Loading users...');
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Class components, HOCs (`connect`), and render props widespread in legacy apps. | Introduce custom hooks leaf-first when touching files. |
| **React 18** | StrictMode double-invokes effects, exposing unsafe legacy lifecycle/HOC side effects. | Move subscriptions into clean `useEffect` hooks in `model/`. |
| **React 19** | `ref` prop eliminates `forwardRef` in remaining wrappers; `use()` simplifies context/promises. | Strip `forwardRef` from legacy wrappers; prefer `ui/` + `model/`. |

---

## 10. Security & Hardening

- **Prop Injection via HOCs**: Legacy HOCs that blindly spread `{...props}` can accidentally forward sensitive internal props (`apiKey`, `rawToken`) down to DOM elements or untrusted children. Explicit view-model return shapes in `model/` prevent accidental prop leakage.
- **Auth Guards**: When replacing `withAuth` HOCs, enforce authorization in `model/` / route loaders AND on the backend—never rely on hiding a `ui/` button alone.

---

## 11. Real-World Case Study

A legacy enterprise portal wrapped its `<InvoiceTable>` in `withRouter(withPermissions(withToast(withLoading(InvoiceTable))))`. Debugging prop collisions (`isLoading` vs `loading`) took hours.
The team migrated leaf-first:
1. Extracted `useInvoiceTableViewModel` in `model/` (combining router params, permissions, and TanStack Query).
2. Left a thin temporary `InvoiceTable` container for legacy callers.
3. Simplified `ui/InvoiceTableView.tsx` to pure props (`rows`, `isLoading`, `canExport`, `onExport`).

Result: 4 HOC wrappers deleted, `ref` forwarding bugs vanished, and UI unit tests ran in <5ms with zero router/auth providers.

---

## 12. Interview Q&A

<details>
<summary>1. What are the main drawbacks of Higher-Order Components (HOCs)?</summary>

Wrapper hell in DevTools, silent prop-name collisions, implicit "magic" props, lost `ref`s/static properties without extra boilerplate, and painful TypeScript generics.

</details>

<details>
<summary>2. Why does defining a HOC inside a component's render function cause bugs?</summary>

It creates a new component function reference on every render. React sees a different `element.type`, unmounts the entire subtree, and destroys all child state and DOM focus.

</details>

<details>
<summary>3. When are render props still the right tool in modern React?</summary>

When a component must delegate **per-item UI rendering** while supplying per-item data—such as virtualized list rows (`renderItem`), table cells, or React Hook Form's `<Controller render={...}>`.

</details>

<details>
<summary>4. How do custom hooks replace logic-sharing render props?</summary>

A custom hook returns values directly inside the caller's render scope (`const pos = useMousePosition()`), eliminating JSX nesting pyramids and extra wrapper Fibers.

</details>

<details>
<summary>5. How does the legacy Container/Presentational pattern map to our modern 6-layer architecture?</summary>

The core insight—separating data/behavior from display—survives: `model/` view-model hooks + thin containers replace fat smart containers, while `ui/` remains strictly presentational (props in, events out).

</details>

<details>
<summary>6. What is the safest way to migrate a large legacy HOC codebase?</summary>

Migrate **leaf-first** when you are already modifying a feature: extract logic into a `model/` hook, keep a thin compatibility wrapper if needed, and update callers incrementally.

</details>

<details>
<summary>7. Which HOCs are still idiomatic today?</summary>

`React.memo` (when React Compiler isn't enabled) and Error Boundary wrappers (`withErrorBoundary` from `react-error-boundary`) because Error Boundaries still require class lifecycle methods internally.

</details>

<details>
<summary>8. How does React 19 improve any remaining wrapper components?</summary>

React 19 treats `ref` as a regular prop, so wrapper components no longer lose `ref`s or require `React.forwardRef` boilerplate.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Convert a `WindowWidth` Render Prop to a Hook</summary>

Rewrite `<WindowWidth>{(w) => <p>{w}</p>}</WindowWidth>` as a `shared/dom-hooks/useWindowWidth.ts` hook + `ui/` view.

```tsx
import { useEffect, useState } from 'react';

export function useWindowWidth() {
  const [width, setWidth] = useState(() => (typeof window !== 'undefined' ? window.innerWidth : 0));
  useEffect(() => {
    const onResize = () => setWidth(window.innerWidth);
    window.addEventListener('resize', onResize);
    return () => window.removeEventListener('resize', onResize);
  }, []);
  return width;
}
```

</details>

<details>
<summary>Exercise 2 (Easy): Replace `withTimestamp` HOC with a Pure Helper</summary>

Instead of a `withTimestamp(Component)` HOC, inject `formattedDate` from `domain/` / `model/` as a plain prop to `ui/`.

```ts
// domain/dateFormat.ts
export function formatIsoDay(date: Date): string {
  return date.toISOString().slice(0, 10);
}
```

</details>

<details>
<summary>Exercise 3 (Medium): Flatten a 3-Level Render Prop Pyramid</summary>

Refactor nested `<Auth>{(u) => <Theme>{(t) => <Cart>{(c) => ...}</Cart>}</Theme>}</Auth>` into a flat `model/` view-model hook.

```tsx
// model/useCheckoutSummaryViewModel.ts
export function useCheckoutSummaryViewModel(
  useAuth: () => { userName: string },
  useTheme: () => { dark: boolean },
  useCart: () => { count: number }
) {
  const { userName } = useAuth();
  const { dark } = useTheme();
  const { count } = useCart();
  return { userName, dark, count };
}
```

</details>

<details>
<summary>Exercise 4 (Medium): Migrate `withAuth` HOC to a `RequireAuth` Guard</summary>

Replace `withAuth(Dashboard)` with a composable `<RequireAuth>` guard component.

```tsx
import type { ReactNode } from 'react';

export function RequireAuth({
  isAuthenticated,
  fallback,
  children,
}: {
  isAuthenticated: boolean;
  fallback: ReactNode;
  children: ReactNode;
}) {
  return isAuthenticated ? <>{children}</> : <>{fallback}</>;
}
```

</details>

<details>
<summary>Exercise 5 (Hard): Incremental Leaf-First Migration Wrapper</summary>

Create a `useDocumentTitle(title)` hook and keep a thin deprecated `withDocumentTitle` wrapper for legacy class components.

```tsx
import { useEffect, type ComponentType } from 'react';

export function useDocumentTitle(title: string) {
  useEffect(() => {
    document.title = title;
  }, [title]);
}

/** @deprecated Use useDocumentTitle hook in function components. */
export function withDocumentTitle<P extends object>(Component: ComponentType<P>, title: string) {
  function WithDocumentTitle(props: P) {
    useDocumentTitle(title);
    return <Component {...props} />;
  }
  WithDocumentTitle.displayName = `withDocumentTitle(${Component.displayName ?? Component.name ?? 'Component'})`;
  return WithDocumentTitle;
}
```

</details>

<details>
<summary>Exercise 6 (Hard): Verify State Preservation When Avoiding Inline HOCs</summary>

Write a Vitest test showing that module-level components preserve input state across parent re-renders.

```tsx
import { useState } from 'react';
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { describe, expect, it } from 'vitest';

function StableChild() {
  const [text, setText] = useState('');
  return <input aria-label="note" value={text} onChange={(e) => setText(e.target.value)} />;
}

function Parent() {
  const [tick, setTick] = useState(0);
  return (
    <div>
      <button type="button" onClick={() => setTick((t) => t + 1)}>Tick {tick}</button>
      <StableChild />
    </div>
  );
}

describe('Stable component identity', () => {
  it('preserves child input value across parent re-renders', async () => {
    const user = userEvent.setup();
    render(<Parent />);
    await user.type(screen.getByLabelText('note'), 'hello');
    await user.click(screen.getByRole('button', { name: /Tick/ }));
    expect(screen.getByLabelText('note')).toHaveValue('hello');
  });
});
```

</details>

---

**Navigation:** [← Previous: Compound Components](./02-compound-components.md) | [Module Index](./README.md) | [Next: Headless Architecture & Render Props →](./04-headless-and-render-props.md)
