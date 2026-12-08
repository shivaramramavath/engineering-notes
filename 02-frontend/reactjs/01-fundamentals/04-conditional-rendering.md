# Conditional Rendering

- **Topic**: `01-fundamentals`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: React 19.2+ introduces `<Activity mode="visible" | "hidden">` to hide subtrees while preserving state; React Compiler 1.0 optimizes conditional JSX branches automatically.

> **Prerequisites:** [`02-components-and-props.md`](./02-components-and-props.md)

---

## 1. Concept Overview

**Conditional rendering** lets a component return different JSX depending on its current props or state—loading skeletons, error alerts, empty states, or role-based controls. Because JSX is plain JavaScript, you use standard language constructs (`if` early returns, ternaries `? :`, boolean `&&`, and lookup maps) rather than custom template directives.

In our layered architecture, `domain/` and `model/` compute the state flags or discriminated status (`'loading' | 'error' | 'empty' | 'ready'`), and `ui/` renders the matching branch cleanly:

```text
model/ (status, errorMessage, items) ──▶ ui/ (early return / ternary / lookup map)
```

---

## 2. Key Mechanics & Architecture

1. **`if` + early return**: Best for whole-component states (loading, error, empty) so the happy path stays flat. Returning `null` renders nothing.
2. **Ternary (`condition ? A : B`)**: Best for inline either/or choices inside JSX. Avoid nesting ternaries.
3. **Logical AND (`condition && <X />`)**: Best for show-or-nothing. **Always** ensure the left side is an actual boolean (`count > 0`, `Boolean(val)`)—never a raw number like `count`, because `0` renders `"0"`.
4. **Lookup objects (`Record<Status, ReactNode>`)**: Best when branching on 3+ discrete enum/union values.
5. **Unmounting vs. hiding**: Omitting a component (`{show && <Panel />}`) **unmounts** it and destroys its state. Use CSS `hidden` or React 19.2+ `<Activity mode="hidden">` when you need to preserve state while hidden.

### Technical Characteristics Table

| Characteristic | Behavior in React 19 |
| :--- | :--- |
| **Execution Phase** | Conditional branches evaluate during the **Render Phase**; unmounted branches run effect cleanups in the **Commit Phase**. |
| **Batching Semantics** | Switching from `isLoading: true` to `items: [...]` in one state batch swaps the DOM in a single commit. |
| **StrictMode Behavior** | Double-renders active branches and double-runs mount/unmount cycles in dev to verify cleanup symmetry. |
| **React Compiler Impact** | React Compiler 1.0 memoizes individual conditional branches independently when inputs are stable. |

---

## 3. Real-World Code Examples

### Basic: Early Returns for Loading, Error, and Empty States

```tsx
// ui/OrdersPanelView.tsx — pure presentational component
export interface OrderItem {
  readonly id: string;
  readonly label: string;
}

export interface OrdersPanelViewProps {
  isLoading: boolean;
  errorMessage: string | null;
  items: readonly OrderItem[];
}

export function OrdersPanelView({
  isLoading,
  errorMessage,
  items,
}: OrdersPanelViewProps) {
  if (isLoading) return <p role="status">Loading orders...</p>;
  if (errorMessage) return <p role="alert">{errorMessage}</p>;
  if (items.length === 0) return <p>No orders yet.</p>;

  return (
    <ul>
      {items.map((item) => (
        <li key={item.id}>{item.label}</li>
      ))}
    </ul>
  );
}
```

### Realistic: Lookup Map + Safe Boolean `&&`

```tsx
// domain/orderStatus.ts (pure TS type)
export type OrderStatus = 'pending' | 'shipped' | 'failed';
```

```tsx
// ui/OrderStatusBadgeView.tsx
import type { OrderStatus } from '../domain/orderStatus';

const STATUS_CONFIG: Record<OrderStatus, { label: string; className: string }> = {
  pending: { label: 'Pending', className: 'badge-gray' },
  shipped: { label: 'Shipped', className: 'badge-green' },
  failed: { label: 'Failed', className: 'badge-red' },
};

export function OrderStatusBadgeView({
  status,
  unreadCount,
}: {
  status: OrderStatus;
  unreadCount: number;
}) {
  const { label, className } = STATUS_CONFIG[status];

  return (
    <div className="status-row">
      <span className={className}>{label}</span>
      {/* ✅ Boolean on left prevents rendering "0" */}
      {unreadCount > 0 && <span className="pill">{unreadCount} new</span>}
    </div>
  );
}
```

### Failure Mode & Fix: The `0` Pitfall & Hook Ordering

```tsx
// ❌ Failure Mode 1: renders literal "0" when `count` is 0
// <div>{count && <Badge count={count} />}</div>

// ✅ Fix 1: explicit boolean comparison
// <div>{count > 0 && <Badge count={count} />}</div>

// ❌ Failure Mode 2: calling a hook AFTER an early return crashes React
// function BadProfile({ isLoading }: { isLoading: boolean }) {
//   if (isLoading) return <p>Loading...</p>;
//   const [note, setNote] = useState(''); // violates Rules of Hooks!
//   return <input value={note} onChange={(e) => setNote(e.target.value)} />;
// }

// ✅ Fix 2: hooks ALWAYS come before any conditional return (or live in model/)
```

### Modern React 19.2+: Preserving State with `<Activity>` vs. Unmounting

```tsx
// React 19.2+ <Activity> hides a subtree visually & pauses effects while keeping state alive
import { Activity } from 'react';

export function TabShellView({
  activeTab,
  draftPanel,
}: {
  activeTab: 'draft' | 'preview';
  draftPanel: React.ReactNode;
}) {
  return (
    <div>
      <Activity mode={activeTab === 'draft' ? 'visible' : 'hidden'}>
        {draftPanel}
      </Activity>
      {activeTab === 'preview' ? <p>Preview mode</p> : null}
    </div>
  );
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **`{count && <Badge />}`** | `0` is falsy in JS, so `0 && <Badge />` evaluates to `0`, which React renders as `"0"`. | Use `{count > 0 && <Badge />}` or ternary `{count > 0 ? <Badge /> : null}`. |
| **Deeply nested ternaries** | `a ? b ? c : d : e` is unreadable and error-prone. | Extract to `if` early returns or a `Record` lookup map. |
| **Hooks after early `return`** | Skipped hooks shift React's hook linked list and throw a runtime error. | Place all hooks at the top of `model/` hooks before any `if` return. |
| **Assuming CSS `display: none` unmounts** | CSS-hidden components stay mounted, keeping state and timers active. | Omit from JSX to unmount, or use `<Activity mode="hidden">` deliberately. |
| **Checking `authStore` inside `ui/`** | Couples `ui/` components to global store/permissions logic. | Compute `canDelete: boolean` in `model/` and pass it as a prop to `ui/`. |
| **Blank screen on empty arrays** | Returning `.map()` on `[]` renders nothing with no user feedback. | Handle `items.length === 0` with an explicit empty state. |

---

## 5. React Internals: Beneath the Abstraction

During reconciliation, React compares the element returned at each tree position against the previous Fiber. When `{isOpen && <Modal />}` flips from `false` to `true`, React sees `null` → `Modal`, creates a new Fiber subtree, and mounts DOM nodes. When it flips back to `false`, React schedules deletion of the `Modal` Fiber, runs its `useEffect` cleanups, and discards its state. In contrast, React 19.2's `<Activity mode="hidden">` keeps the Fiber subtree mounted in memory while hiding its DOM nodes and pausing effects.

---

## 6. Performance, Bundling & React Compiler

- **Lazy mounting**: Conditional rendering (`{isOpen && <HeavyDialog />}`) avoids executing or mounting hidden subtrees until needed.
- **Compiler branch memoization**: React Compiler 1.0 caches each branch of an `if` or ternary independently, so toggling between branches doesn't force unrelated siblings to re-render.

---

## 7. Accessibility (a11y) & Usability

- Use `role="status"` (polite live region) for loading indicators and `role="alert"` (assertive live region) for error messages so screen readers announce state transitions.
- Avoid removing a focused button from the DOM without moving focus to a sensible target (e.g., when switching from "Edit" to "Save" mode).

---

## 8. Testing & Verification Patterns

```tsx
import { render, screen } from '@testing-library/react';
import { describe, expect, it } from 'vitest';
import { OrderStatusBadgeView } from './ui/OrderStatusBadgeView';
import { OrdersPanelView } from './ui/OrdersPanelView';

describe('Conditional rendering views', () => {
  it('does not render "0" when unreadCount is 0', () => {
    render(<OrderStatusBadgeView status="shipped" unreadCount={0} />);
    expect(screen.getByText('Shipped')).toBeInTheDocument();
    expect(screen.queryByText('0')).not.toBeInTheDocument();
  });

  it('renders loading, error, empty, and ready states', () => {
    const { rerender } = render(
      <OrdersPanelView isLoading={true} errorMessage={null} items={[]} />,
    );
    expect(screen.getByRole('status')).toHaveTextContent('Loading orders...');

    rerender(<OrdersPanelView isLoading={false} errorMessage="Network down" items={[]} />);
    expect(screen.getByRole('alert')).toHaveTextContent('Network down');

    rerender(<OrdersPanelView isLoading={false} errorMessage={null} items={[]} />);
    expect(screen.getByText('No orders yet.')).toBeInTheDocument();
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Standard JS conditionals (`if`, `? :`, `&&`). | Components returning `undefined` threw an error (must return `null`). |
| **React 18** | Returning `undefined` no longer throws (treated like `null`); `<Suspense>` stabilized. | Prefer `null` explicitly for clarity. |
| **React 19** | React 19.2+ adds `<Activity>` for state-preserving hidden UI; Compiler optimizes branches. | Replace CSS `display: none` hacks with `<Activity mode="hidden">` when preserving state + pausing effects. |

---

## 10. Security & Hardening

- **Conditional rendering is NOT authorization**: Hiding an `<AdminButton />` in the client UI does not secure the action—always enforce permissions on the server API as well.
- **Keep permission rules in `domain/`/`model/`**: Compute `canEdit` in `domain/`/`model/` rather than scattering role string checks across `ui/` JSX.

---

## 11. Real-World Case Study

**Fixing State Loss in a Multi-Tab Form:** A checkout wizard unmounted Step 1 (`{step === 1 && <AddressForm />}`) when the user clicked "Next", wiping unsaved shipping notes if they clicked "Back". Moving form state up into `model/useCheckoutViewModel.ts` (and using `<Activity mode={step === 1 ? 'visible' : 'hidden'}>` for heavy map widgets) preserved user input cleanly without keeping raw DOM hacks in `ui/`.

---

## 12. Interview Q&A

<details>
<summary>1. Why does `{count && <Badge />}` render `"0"` when `count` is `0`?</summary>
In JavaScript, `0 && <Badge />` short-circuits and evaluates to `0`. React skips `false`, `null`, and `undefined`, but it renders numbers—including `0`. Always use `{count > 0 && <Badge />}`.
</details>

<details>
<summary>2. What is the difference between returning `null` and hiding with CSS `display: none`?</summary>
Returning `null` unmounts the component, removing its DOM nodes and discarding its state/effects. CSS `display: none` keeps the component mounted and its state intact.
</details>

<details>
<summary>3. Why can't you call hooks after an early `return`?</summary>
React tracks hooks by call order on every render. If an early return skips a hook on one render, subsequent hooks shift indices and corrupt React's internal hook list. See [`../03-hooks/00-hook-rules.md`](../03-hooks/00-hook-rules.md).
</details>

<details>
<summary>4. When should you prefer a lookup object over `if/else` or ternaries?</summary>
When mapping a discrete union/enum (like `'pending' | 'shipped' | 'failed'`) to UI badges, icons, or labels—it avoids nested ternaries and is easy to exhaustively type-check in TypeScript.
</details>

<details>
<summary>5. What four UI states should every async data view handle?</summary>
Loading (`isLoading`), error (`errorMessage`), empty (`items.length === 0`), and ready (rendering the data). See [`../12-server-state/02-loading-and-error-states.md`](../12-server-state/02-loading-and-error-states.md).
</details>

<details>
<summary>6. What problem does React 19.2's `<Activity>` solve?</summary>
`<Activity mode="hidden">` hides a subtree visually and pauses its effects while preserving its internal component state, avoiding the state loss of unmounting and the stale-effect overhead of CSS `display: none`.
</details>

<details>
<summary>7. Why is client-side conditional rendering insufficient for access control?</summary>
Anyone can inspect or modify client JavaScript in the browser. Conditional UI improves UX, but authorization must be enforced on the backend API.
</details>

<details>
<summary>8. How do you conditionally apply CSS classes cleanly in React?</summary>
Use a ternary for simple toggles (`className={isActive ? 'tab active' : 'tab'}`) or a helper like `clsx` for multiple conditions. See [`../07-styling/05-styling-approaches-compared.md`](../07-styling/05-styling-approaches-compared.md).
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Fix the `0` Render Bug</summary>
Fix `{notifications.length && <BellCount count={notifications.length} />}` so nothing renders when empty.

```tsx
export function NotificationsView({ count }: { count: number }) {
  return <div>{count > 0 && <span>{count} unread</span>}</div>;
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Early Return for Auth Gate</summary>
Render `<LoginPromptView />` when `userName` is `null`, otherwise render a greeting.

```tsx
export function WelcomeView({ userName }: { userName: string | null }) {
  if (!userName) return <p>Please sign in.</p>;
  return <p>Welcome back, {userName}</p>;
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Exhaustive Lookup Map for Status</summary>
Replace a 4-branch `if/else` chain with a `Record<TicketStatus, string>` map.

```tsx
type TicketStatus = 'open' | 'triaged' | 'resolved' | 'closed';

const LABELS: Record<TicketStatus, string> = {
  open: 'Open',
  triaged: 'Triaged',
  resolved: 'Resolved',
  closed: 'Closed',
};

export function TicketStatusView({ status }: { status: TicketStatus }) {
  return <span>{LABELS[status]}</span>;
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Handle Loading, Error, and Empty States</summary>
Implement a `UsersListView` handling all four async states with accessible `role="status"` and `role="alert"`.

```tsx
export function UsersListView({
  isLoading,
  error,
  users,
}: {
  isLoading: boolean;
  error: string | null;
  users: readonly { id: string; name: string }[];
}) {
  if (isLoading) return <p role="status">Loading users...</p>;
  if (error) return <p role="alert">{error}</p>;
  if (users.length === 0) return <p>No users found.</p>;
  return (
    <ul>
      {users.map((u) => (
        <li key={u.id}>{u.name}</li>
      ))}
    </ul>
  );
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Fix Conditional Hook Execution</summary>
Fix a component that calls `useState` after an early `if (!isOpen) return null`.

```tsx
import { useState } from 'react';

export function NoteDrawerView({ isOpen }: { isOpen: boolean }) {
  const [note, setNote] = useState('');
  if (!isOpen) return null;

  return <textarea value={note} onChange={(e) => setNote(e.target.value)} />;
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Preserve Draft State Across Tab Switches</summary>
Use `<Activity>` (React 19.2+) to keep a draft editor mounted while hidden on the preview tab.

```tsx
import { Activity, type ReactNode } from 'react';

export function EditorTabsView({
  tab,
  editor,
  preview,
}: {
  tab: 'write' | 'preview';
  editor: ReactNode;
  preview: ReactNode;
}) {
  return (
    <>
      <Activity mode={tab === 'write' ? 'visible' : 'hidden'}>{editor}</Activity>
      {tab === 'preview' ? preview : null}
    </>
  );
}
```
</details>

---

**Navigation:** [← Previous: Children and Composition](./03-children-and-composition.md) | [Module Index](./README.md) | [Next: Lists and Keys →](./05-lists-and-keys.md)
