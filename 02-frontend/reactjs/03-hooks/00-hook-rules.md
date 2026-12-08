# Rules of Hooks

- **Topic**: `03-hooks`
- **React version**: React 19+ (Hooks introduced in React 16.8; React 19 adds `use(Promise | Context)`, `useActionState`, and React 19.2 `useEffectEvent`)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: React Compiler 1.0 relies on the Rules of Hooks to statically analyze component data-flow and mutability; `eslint-plugin-react-hooks` v7.1.1 enforces both Rules of Hooks and Compiler diagnostics.

---

## 1. Concept Overview

Hooks are functions prefixed with `use` (`useState`, `useEffect`, `useContext`, or custom hooks like `useProfileViewModel`) that let function components and custom hooks tap into React's Fiber state, effects, refs, and context. Unlike class lifecycle methods, hooks have **no named keys** in React's runtime: React identifies each hook purely by **its call index during render**.

```mermaid
flowchart LR
  R["Render 1: Profile()"] --> H0["Slot 0: useState(name)"]
  H0 --> H1["Slot 1: useState(age)"]
  H1 --> H2["Slot 2: useEffect(...)"]
  style R fill:#1e293b,color:#fff
```

In our layered architecture:
- **`ui/`**: Calls only local purely-visual hooks (`useState` for `isOpen`), `useId`, or neutral `shared/dom-hooks/` (`useInView`). Never calls `api/` or `state/` store hooks.
- **`model/`**: Calls view-model hooks (`useFeatureViewModel`), TanStack Query, Zustand selectors, and RHF.
- **`domain/`**: Pure TypeScript — **zero hooks**, zero React imports.

---

## 2. Key Mechanics & Architecture

1. **Rule 1 — Only Call Hooks at the Top Level:** Call hooks unconditionally, in the exact same order, on every render. Never call them inside `if`/`else`, loops, `try`/`catch`, nested functions, event handlers, or after an early `return`.
2. **Rule 2 — Only Call Hooks from React Functions:** Call hooks only from React function components or custom `use*` hooks. Never from plain utility functions or class components.
3. **The `use(Promise | Context)` Exception (React 19+):** `use()` is a special React API (not a traditional hook) that **can** be called conditionally or inside loops, though it must still run inside a component or custom hook.
4. **Independent Per-Instance State:** Calling `useCounter()` in two components creates two completely isolated hook linked lists on their respective Fiber nodes.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Render phase (hook slots read/created synchronously during component invocation) |
| **Batching Semantics** | Hook state setters returned from slots are batched automatically in React 18/19 |
| **StrictMode Behavior** | Double-invokes component render in dev to verify hook call order & render purity |
| **React Compiler Impact** | Violating Rules of Hooks causes Compiler 1.0 to bail out or emit lint errors |

---

## 3. Real-World Code Examples

### Basic: Moving Early Returns Below Hooks

```tsx
// ❌ Broken: age hook is skipped when user is null, shifting slots on login
function ProfileBad({ user }: { user: { name: string } | null }) {
  const [name] = useState(user?.name ?? '');
  if (!user) return null;
  const [age] = useState(0); // ESLint error: conditional hook
  return <p>{name} ({age})</p>;
}

// ✅ Fixed: all hooks at top level, early return afterward
function ProfileGood({ user }: { user: { name: string } | null }) {
  const [name] = useState(user?.name ?? '');
  const [age] = useState(0);
  if (!user) return null;
  return <p>{name} ({age})</p>;
}
```

### Realistic: Layered Hook Placement (`domain/` → `model/` → `ui/`)

Instead of putting conditional hooks inside a component, keep pure logic in `domain/`, orchestrate hooks at the top level of `model/`, and keep `ui/` purely presentational.

```ts
// features/alerts/domain/alertRules.ts (pure TS — zero hooks)
export interface AlertItem {
  id: string;
  severity: 'info' | 'critical';
  message: string;
}

export function shouldAutoConnect(enabled: boolean, hasCritical: boolean): boolean {
  return enabled && hasCritical;
}
```

```ts
// features/alerts/model/useAlertStreamViewModel.ts
import { useEffect, useState } from 'react';
import { shouldAutoConnect, type AlertItem } from '../domain/alertRules';

export function useAlertStreamViewModel(enabled: boolean, initialAlerts: AlertItem[]) {
  const [alerts] = useState<AlertItem[]>(initialAlerts);
  const [connected, setConnected] = useState(false);

  const hasCritical = alerts.some((a) => a.severity === 'critical');
  const active = shouldAutoConnect(enabled, hasCritical);

  // ✅ Condition lives INSIDE the hook, never wrapping the hook call
  useEffect(() => {
    if (!active) {
      setConnected(false);
      return;
    }
    setConnected(true);
    return () => setConnected(false);
  }, [active]);

  return { alerts, connected };
}
```

```tsx
// features/alerts/ui/AlertBannerView.tsx (UI only — props in, events out)
export interface AlertBannerViewProps {
  connected: boolean;
  count: number;
}

export function AlertBannerView({ connected, count }: AlertBannerViewProps) {
  return (
    <div role="status" aria-live="polite">
      {connected ? `Live stream active (${count} alerts)` : `Stream paused (${count} alerts)`}
    </div>
  );
}
```

### Edge Case: Hooks in Loops → Extract Child Component

```tsx
// ❌ Broken: hook inside .map()
// items.map((item) => { const [open, setOpen] = useState(false); ... })

// ✅ Fixed: each row is its own component with its own Fiber hook list
function AccordionRow({ title, body }: { title: string; body: string }) {
  const [open, setOpen] = useState(false);
  return (
    <div>
      <button type="button" aria-expanded={open} onClick={() => setOpen((o) => !o)}>
        {title}
      </button>
      {open && <p>{body}</p>}
    </div>
  );
}
```

### Failure Mode & Fix: Plain Helper Calling a Hook

Calling `useContext` or `useState` inside a utility not prefixed with `use` bypasses ESLint's hook-call tracking and breaks when called conditionally. Always prefix custom hooks with `use` + CapitalLetter (e.g., `useTheme()`), and keep non-hook helpers free of `use*` names.

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Calling `useState` after `if (!data) return null` | Changes hook call count between renders | Place all hooks before any early `return` |
| Wrapping `useEffect` in `if (isReady)` | Skips hook slot when `isReady` is `false` | Put `if (!isReady) return;` inside `useEffect` |
| Calling `useState` inside `items.map(...)` | Dynamic array length mutates hook slot count | Extract `<ItemRow key={item.id} />` component |
| Calling hooks in `onClick` handlers | Handlers run outside React's render dispatcher | Call hook at top level; use its setter/value in handler |
| Naming a non-hook helper `useFormatDate` | Confuses `eslint-plugin-react-hooks` & developers | Name pure utilities `formatDate` in `domain/` or `shared/utils/` |
| Calling `api/` or Zustand hooks directly inside `ui/` | Violates layer boundaries; couples UI to data/store | Move data/store hooks to `model/`; pass props to `ui/` |
| Disabling `react-hooks/rules-of-hooks` | Masks slot-corruption bugs that crash at runtime | Restructure with child components or internal guards |

---

## 5. React Internals: Beneath the Abstraction

Each Fiber node holds a `memoizedState` pointer to a **singly-linked list of hook objects**:

```text
Fiber.memoizedState ──▶ Hook0 (useState) ──▶ Hook1 (useState) ──▶ Hook2 (useEffect) ──▶ null
```

During the **mount** phase, React uses `HooksDispatcherOnMount`, appending a new hook node for each call. During **re-renders**, React switches to `HooksDispatcherOnUpdate`, walking `workInProgressHook = currentHook.next`. If a conditional `if` skips `Hook1`, the `useEffect` call reads `Hook1`'s `memoizedState` instead of `Hook2`'s, throwing `"Rendered fewer hooks than expected"` or silently corrupting state. See [`../17-react-internals/02-how-hooks-work.md`](../17-react-internals/02-how-hooks-work.md).

---

## 6. Performance, Bundling & React Compiler

- **React Compiler 1.0:** Statically models hook inputs/outputs in its High-level Intermediate Representation (HIR). Breaking Rules of Hooks prevents safe auto-memoization of the component.
- **Zero Bundle Overhead:** Hook rules are compile-time / lint-time constraints enforced by `eslint-plugin-react-hooks` (`^7.1.1`) in ESLint 10 flat config (`eslint.config.js`), adding **0 bytes** to production bundles.
- **Component Splitting:** Splitting conditional hook branches into child components also creates natural memoization and code-splitting boundaries.

---

## 7. Accessibility (a11y) & Usability

- Conditional rendering after hooks (e.g., `if (!user) return <LoginPrompt />`) ensures ARIA live regions (`role="status"`, `aria-live="polite"`) or focus-management hooks in `shared/dom-hooks/` remain deterministic across renders.
- Extracting list items into `<AccordionRow />` keeps per-row `aria-expanded` state isolated so toggling one row never shifts focus or state in sibling rows.

---

## 8. Testing & Verification Patterns

Test `domain/` without React, `model/` with `renderHook`, and `ui/` with props-only rendering:

```tsx
// Verified in rr-scratch-workspace (Vitest 5.1 + RTL 16)
import { render, screen } from '@testing-library/react';
import { AlertBannerView } from './AlertBannerView';

test('renders paused status from props only', () => {
  render(<AlertBannerView connected={false} count={2} />);
  expect(screen.getByRole('status')).toHaveTextContent('Stream paused (2 alerts)');
});
```

```text
Output:
 ✓ AlertBannerView renders paused status from props only
```

ESLint 10 flat config check:
```js
// eslint.config.js
import reactHooks from 'eslint-plugin-react-hooks';
export default [reactHooks.configs.flat.recommended];
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Strict Rules of Hooks for all `use*` calls | Class components still common; `eslint-plugin-react-hooks` v4 |
| **React 18** | StrictMode double-invokes render + mount/unmount effects in dev | Exposes impure renders and missing cleanups |
| **React 19 (19.0–19.3)** | `use(Promise \| Context)` allowed in conditionals/loops; Compiler 1.0 diagnostics merged into `eslint-plugin-react-hooks` v7 | Keep `use*` hooks top-level; use `use()` only for Context/Promises |

---

## 10. Security & Hardening

- **No Silent State Cross-Contamination:** Enforcing hook call order prevents one user's hook slot (e.g., auth/permission state) from accidentally reading another slot's value after a conditional render.
- **Layer Boundary Hardening:** Restricting `ui/` components from calling `api/` or `localStorage` hooks prevents accidental credential or token leakage into presentational components.

---

## 11. Real-World Case Study

In a multi-step checkout wizard, a developer placed `const [coupon, setCoupon] = useState('')` *after* `if (cart.isEmpty) return <EmptyCart />`. When a user added an item to an empty cart, the component transitioned from 2 hooks to 3 hooks, crashing React in production with `Rendered more hooks than during the previous render`. Moving the empty check into a thin container (`CartContainer`) that renders `<EmptyCartView />` vs `<CheckoutStepView />` isolated each branch's hooks and eliminated the crash permanently.

---

## 12. Interview Q&A

<details>
<summary>1. Why can't React hooks be called inside `if` statements or loops?</summary>

React stores hook state in a singly-linked list on the component's Fiber node and matches each hook call to its node by **call index**. A conditional or loop changes the number or order of hook calls between renders, shifting subsequent hooks onto the wrong state slots.

</details>

<details>
<summary>2. What is the one React 19 API that can be called conditionally, and why?</summary>

`use(Context)` and `use(Promise)` can be called inside `if` blocks and loops because `use` reads an external Context or suspends on a Promise rather than allocating a persistent positional slot on the Fiber's hook list.

</details>

<details>
<summary>3. How do you handle a hook that only needs to run when a condition is true?</summary>

Always call the hook unconditionally at the top level, and place the condition **inside** the hook (e.g., `if (!isEnabled) return;` inside `useEffect`), or split the conditional branch into a separate child component.

</details>

<details>
<summary>4. Do two components calling the same custom hook share state?</summary>

No. Each component instance has its own Fiber node and its own hook linked list. Custom hooks share **stateful logic**, not state values.

</details>

<details>
<summary>5. Why must custom hooks start with `use` followed by a capital letter?</summary>

`eslint-plugin-react-hooks` and React Compiler 1.0 use the `use[A-Z]` naming convention to identify functions that can call other hooks and enforce Rules of Hooks on them.

</details>

<details>
<summary>6. Can you call a hook inside an event handler like `onClick`?</summary>

No. Event handlers execute asynchronously outside React's render phase, when no hook dispatcher is active. Call the hook at the top level of the component and reference its returned state/setter inside the handler.

</details>

<details>
<summary>7. How does StrictMode help catch Rules of Hooks and purity issues?</summary>

In development, StrictMode double-invokes component render functions and runs `setup -> cleanup -> setup` for effects, surfacing impure renders or hook-order mismatches immediately.

</details>

<details>
<summary>8. In a layered React architecture, which layers are allowed to call hooks?</summary>

`model/` (view-model hooks, TanStack Query, Zustand selectors), `shared/dom-hooks/` (neutral DOM observers), and `ui/` (only purely visual local state like `isOpen` or `useId`). `domain/` and `api/` client interfaces must remain pure TypeScript with zero React hooks.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Fix the Conditional Hook After Early Return</summary>

Refactor this component so it obeys Rules of Hooks:
```tsx
function Greeting({ user }: { user: { name: string } | null }) {
  if (!user) return <p>Guest</p>;
  const [excited, setExcited] = useState(false);
  return <button onClick={() => setExcited((e) => !e)}>{user.name}{excited ? '!' : ''}</button>;
}
```

**Solution:**
```tsx
function Greeting({ user }: { user: { name: string } | null }) {
  const [excited, setExcited] = useState(false);
  if (!user) return <p>Guest</p>;
  return (
    <button type="button" onClick={() => setExcited((e) => !e)}>
      {user.name}{excited ? '!' : ''}
    </button>
  );
}
```

</details>

<details>
<summary>Exercise 2 (Easy): Extract a List Item Component for Per-Row State</summary>

Move `useState` out of a `.map()` loop into `<TaskRow />`:
```tsx
function TaskRow({ label }: { label: string }) {
  const [expanded, setExpanded] = useState(false);
  return (
    <li>
      <button type="button" aria-expanded={expanded} onClick={() => setExpanded((v) => !v)}>
        {label}
      </button>
    </li>
  );
}

export function TaskList({ tasks }: { tasks: Array<{ id: string; label: string }> }) {
  return <ul>{tasks.map((t) => <TaskRow key={t.id} label={t.label} />)}</ul>;
}
```

</details>

<details>
<summary>Exercise 3 (Medium): Guard Inside `useEffect` Instead of Wrapping the Hook</summary>

**Solution:**
```tsx
import { useEffect } from 'react';

export function useDocumentTitle(title: string, enabled: boolean) {
  useEffect(() => {
    if (!enabled) return;
    const prev = document.title;
    document.title = title;
    return () => {
      document.title = prev;
    };
  }, [title, enabled]);
}
```

</details>

<details>
<summary>Exercise 4 (Medium): Separate `domain/` Rule from `model/` Hook</summary>

Create a pure `domain/` helper `canPoll(isVisible: boolean, isPaused: boolean)` and call it before `useEffect` in `model/usePollingViewModel.ts` while keeping the `useEffect` call unconditional.

**Solution:**
```ts
// domain/pollingRules.ts
export const canPoll = (isVisible: boolean, isPaused: boolean) => isVisible && !isPaused;

// model/usePollingViewModel.ts
import { useEffect, useState } from 'react';
import { canPoll } from '../domain/pollingRules';

export function usePollingViewModel(isVisible: boolean) {
  const [isPaused, setIsPaused] = useState(false);
  const [ticks, setTicks] = useState(0);
  const active = canPoll(isVisible, isPaused);

  useEffect(() => {
    if (!active) return;
    const id = setInterval(() => setTicks((t) => t + 1), 1000);
    return () => clearInterval(id);
  }, [active]);

  return { ticks, isPaused, togglePause: () => setIsPaused((p) => !p) };
}
```

</details>

<details>
<summary>Exercise 5 (Hard): Split Conditional Subtrees into Dedicated Components</summary>

When `mode === 'edit'`, a form needs 4 hooks; when `mode === 'view'`, it needs 0. Refactor the container to split into `<EditorView />` and `<ReadOnlyView />` so neither violates Rules of Hooks.

**Solution:**
```tsx
function ReadOnlyView({ text, onEdit }: { text: string; onEdit: () => void }) {
  return (
    <div>
      <p>{text}</p>
      <button type="button" onClick={onEdit}>Edit</button>
    </div>
  );
}

function EditorView({ initialText, onSave }: { initialText: string; onSave: (v: string) => void }) {
  const [draft, setDraft] = useState(initialText);
  return (
    <form onSubmit={(e) => { e.preventDefault(); onSave(draft); }}>
      <input value={draft} onChange={(e) => setDraft(e.target.value)} />
      <button type="submit">Save</button>
    </form>
  );
}

export function NotePanel({ mode, text, onEdit, onSave }: {
  mode: 'view' | 'edit'; text: string; onEdit: () => void; onSave: (v: string) => void;
}) {
  return mode === 'edit'
    ? <EditorView initialText={text} onSave={onSave} />
    : <ReadOnlyView text={text} onEdit={onEdit} />;
}
```

</details>

<details>
<summary>Exercise 6 (Hard): Replace Conditional `useContext` with React 19 `use(Context)`</summary>

Demonstrate how React 19's `use(Context)` safely reads a context inside a conditional branch while `useState` remains top-level.

**Solution:**
```tsx
import { createContext, use, useState } from 'react';

const FeatureFlagContext = createContext({ betaBadge: false });

export function HeaderBadge({ showFlags }: { showFlags: boolean }) {
  const [dismissed, setDismissed] = useState(false);
  if (dismissed) return null;

  const isBeta = showFlags ? use(FeatureFlagContext).betaBadge : false;
  return (
    <div>
      {isBeta && <span>Beta</span>}
      <button type="button" onClick={() => setDismissed(true)}>Dismiss</button>
    </div>
  );
}
```

</details>

---

**Navigation:** ← Previous: — | [Module Index](./README.md) | [Next: useState →](./01-useState.md)
