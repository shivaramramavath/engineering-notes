# UI-Only Components (Presentational Layer)

- **Topic**: `05-component-design`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: React Compiler 1.0 auto-memoizes pure UI components and JSX elements; zero data/store imports enable effortless tree-shaking and zero-provider Storybook isolation.

---

## 1. Concept Overview

A **UI-Only Component** (living in `features/<feature>/ui/` or `shared/ui/`) is a strict **props-in, events-out** rendering function. Its sole responsibility is translating typed data into semantic JSX, styling, accessibility attributes, and purely visual micro-interactions.

```mermaid
flowchart LR
    VM["model/ (useInvoiceViewModel)"] -->|Plain props & callbacks| UI["ui/ (InvoiceCard)"]
    UI -->|User events| VM
    SH["shared/ui & shared/dom-hooks"] -->|Primitives & neutral DOM hooks| UI
    API["api/ & state/ & domain/"] -.->|"FORBIDDEN (ESLint + depcruise error)"| UI
```

**Why before how:** When a component in `ui/` imports `useQuery`, a Zustand store, `useNavigate`, or a Zod schema, it becomes impossible to render in isolation. Testing requires mocking providers, Storybook requires MSW + QueryClient decorators, and swapping a state library forces edits across dozens of JSX files. Keeping `ui/` pure turns every visual component into a deterministic function of its props.

---

## 2. Key Mechanics & Architecture

### What Belongs in `ui/` vs. What Is Forbidden

| Allowed in `ui/` | Forbidden in `ui/` |
| :--- | :--- |
| JSX markup, Tailwind/CSS classes, `motion/react` animation props | `api/`, `state/`, `model/`, `domain/` business rules |
| Props interfaces (`InvoiceCardProps`) and `ref` prop (React 19) | `useQuery`, `useMutation`, `useSuspenseQuery` |
| Purely visual local state (`isHovered`, `isTooltipOpen`, `activeTabIndex`) | Zustand stores, Redux selectors, `localStorage` |
| Neutral `shared/dom-hooks` (`useMediaQuery`, `useInView`) | `useForm`, `useController`, `useNavigate`, `useParams`, `fetch` |

### Technical Characteristics Table

| Characteristic | Behavior in `ui/` Layer |
| :--- | :--- |
| **Execution Phase** | Pure render phase + DOM commit for `ref` and visual `useEffect` (e.g., focus/scroll) |
| **Batching Semantics** | React 19 automatic batching groups local visual `setState` calls inside event handlers and async callbacks |
| **StrictMode Behavior** | Double-invokes component render and local visual state initializers in dev; pure props-in/events-out components are naturally idempotent |
| **React Compiler Impact** | React Compiler 1.0 automatically memoizes JSX output and inline event wrappers when props are referentially stable, eliminating manual `React.memo` |

---

## 3. Real-World Code Examples

### 3.1 Basic: Props-In, Events-Out Card (`ui/InvoiceRow.tsx`)

```tsx
export interface InvoiceRowProps {
  id: string;
  customerName: string;
  formattedTotal: string;
  status: 'paid' | 'pending' | 'overdue';
  isArchiving: boolean;
  onArchive: (id: string) => void;
  ref?: React.Ref<HTMLLIElement>;
}

const STATUS_BADGE: Record<InvoiceRowProps['status'], string> = {
  paid: 'bg-emerald-100 text-emerald-800',
  pending: 'bg-amber-100 text-amber-800',
  overdue: 'bg-rose-100 text-rose-800',
};

export function InvoiceRow({
  id,
  customerName,
  formattedTotal,
  status,
  isArchiving,
  onArchive,
  ref,
}: InvoiceRowProps) {
  return (
    <li ref={ref} className="flex items-center justify-between rounded-lg border p-3">
      <div>
        <p className="font-medium text-slate-900">{customerName}</p>
        <p className="text-sm text-slate-600">{formattedTotal}</p>
      </div>
      <div className="flex items-center gap-3">
        <span className={`rounded px-2 py-0.5 text-xs font-semibold ${STATUS_BADGE[status]}`}>
          {status}
        </span>
        <button
          type="button"
          disabled={isArchiving}
          onClick={() => onArchive(id)}
          aria-busy={isArchiving}
        >
          {isArchiving ? 'Archiving…' : 'Archive'}
        </button>
      </div>
    </li>
  );
}
```

Notice that `InvoiceRow` does **not** format currency (already `formattedTotal` from `domain/`/`model/`), does **not** call `useMutation`, and accepts `ref` directly as a React 19 prop without `forwardRef`.

### 3.2 Realistic: Local Visual State + `motion/react`

Purely visual state—like an accordion expansion or copy-confirmation badge—belongs in `ui/` because no other feature or server cache cares about it:

```tsx
import { useState } from 'react';
import { motion, AnimatePresence } from 'motion/react';

export interface DetailsDrawerProps {
  title: string;
  summary: string;
  children: React.ReactNode;
}

export function DetailsDrawer({ title, summary, children }: DetailsDrawerProps) {
  const [isOpen, setIsOpen] = useState(false);

  return (
    <section className="rounded-lg border border-slate-200 p-4">
      <button
        type="button"
        aria-expanded={isOpen}
        onClick={() => setIsOpen((prev) => !prev)}
        className="flex w-full items-center justify-between text-left font-medium"
      >
        <span>{title}</span>
        <span className="text-sm text-slate-500">{isOpen ? 'Hide' : summary}</span>
      </button>
      <AnimatePresence initial={false}>
        {isOpen && (
          <motion.div
            initial={{ opacity: 0, height: 0 }}
            animate={{ opacity: 1, height: 'auto' }}
            exit={{ opacity: 0, height: 0 }}
            className="overflow-hidden pt-3"
          >
            {children}
          </motion.div>
        )}
      </AnimatePresence>
    </section>
  );
}
```

### 3.3 Edge Case: Automated Boundary Enforcement (`eslint.config.js`)

Enforce UI purity at lint time using ESLint 10 flat config `no-restricted-imports`:

```js
// eslint.config.js (excerpt)
{
  files: ['**/ui/**/*.{ts,tsx}'],
  rules: {
    'no-restricted-imports': [
      'error',
      {
        patterns: [
          {
            group: ['**/api/**', '**/state/**', '**/model/**', '**/domain/**'],
            message: 'UI components cannot import api/, state/, model/, or domain/. Pass props from model/.',
          },
        ],
        paths: [
          { name: '@tanstack/react-query', message: 'UI components cannot call TanStack Query.' },
          { name: 'zustand', message: 'UI components cannot read or write Zustand stores.' },
          { name: 'react-hook-form', message: 'UI components cannot call React Hook Form hooks.' },
          { name: 'react-router', message: 'UI components cannot call router hooks.' },
          { name: '@tanstack/react-router', message: 'UI components cannot call router hooks.' },
        ],
      },
    ],
  },
}
```

### 3.4 Failure Mode & Fix: Negative Test Proving the Lint Rule Fires

Deliberately importing `useQuery` inside `src/features/counter/ui/BadCounter.tsx`:

```tsx
import { useQuery } from '@tanstack/react-query';

export function BadCounter() {
  const { data } = useQuery({ queryKey: ['c'], queryFn: async () => 1 });
  return <div>{data}</div>;
}
```

Running ESLint immediately blocks the build:

```text
Output:
E:\Learning\rr-scratch-workspace\src\features\counter\ui\BadCounter.tsx
  1:1  error  '@tanstack/react-query' import is restricted from being used. UI components cannot call TanStack Query.  no-restricted-imports

✖ 1 problem (1 error, 0 warnings)
```

**Fix:** Move `useQuery` into `model/useCounterViewModel.ts` and pass `count` as a plain number prop to `ui/CounterView.tsx`.

### 3.5 Modern React 19: Storybook with Plain Props (Zero Decorators)

Because `ui/` components have zero external dependencies, Storybook stories require **zero** `QueryClientProvider`, `MemoryRouter`, or Zustand mock setup:

```tsx
import type { Meta, StoryObj } from '@storybook/react';
import { InvoiceRow } from './InvoiceRow';

const meta: Meta<typeof InvoiceRow> = {
  component: InvoiceRow,
  args: {
    id: 'inv_101',
    customerName: 'Acme Corp',
    formattedTotal: '$1,240.00',
    status: 'pending',
    isArchiving: false,
    onArchive: () => {},
  },
};

export default meta;
type Story = StoryObj<typeof InvoiceRow>;

export const Pending: Story = {};
export const OverdueArchiving: Story = {
  args: { status: 'overdue', isArchiving: true },
};
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Importing `useAuthStore` in a leaf `<HeaderAvatar />` | Convenience shortcut to avoid passing 2 props | Pass `avatarUrl` and `onSignOut` from `model/` container |
| Formatting dates/currencies with business rules inside JSX | Mixing `domain/` formatting logic into `ui/` | Compute `formattedTotal` in `domain/` or `model/`, pass string prop |
| Calling `useNavigate()` inside `<BackButton />` | Coupling a reusable UI primitive to a specific router | Accept `onClick` or render via `<Link>` slot / `asChild` |
| Passing raw API DTOs (`invoiceDto`) directly to `ui/` | Leaking backend snake_case fields into presentation | Map DTOs to UI-friendly props in `domain/` / `model/` |
| Using `forwardRef` in new React 19 UI components | Legacy React 18 Habit | Accept `ref?: React.Ref<HTMLElement>` directly in props |
| Disabling `no-restricted-imports` via `eslint-disable-next-line` | Bypassing architecture guardrails under deadline | Extract a `use*ViewModel` hook in `model/` instead |

---

## 5. React Internals: Beneath the Abstraction

During reconciliation, React builds a **Fiber node** for each `ui/` component and compares its `memoizedProps` against `pendingProps`. When `ui/` components receive flat primitive props (`count: number`, `status: 'paid' | 'pending'`) and stable callbacks, React's bailout check (`Object.is` on props) and **React Compiler 1.0**'s fine-grained HIR memoization cache skip re-evaluating JSX subtrees whenever unrelated parent state changes. Conversely, a `ui/` component that subscribes directly to a Context or Zustand store registers a fiber dependency (`dependencies` linked list or `useSyncExternalStore` hook), forcing re-renders on every store tick even if visual output is unchanged.

---

## 6. Performance, Bundling & React Compiler

- **React Compiler 1.0:** Pure `ui/` components are the ideal target for React Compiler. Because they avoid mutating external singletons or calling opaque store selectors, the compiler safely memoizes both the returned JSX tree and inline arrow handlers like `onClick={() => onArchive(id)}`.
- **Bundle Splitting & Tree-Shaking:** Keeping `api/`, `zod`, and `@tanstack/react-query` out of `ui/` ensures design-system packages and Storybook builds never pull server/validation code into pure UI chunks.

---

## 7. Accessibility (a11y) & Usability

Because `ui/` owns all JSX, accessibility contracts live here:
- Use semantic elements (`<button type="button">`, `<nav>`, `<main>`) instead of `<div onClick>`.
- Bind dynamic states to ARIA attributes: `aria-expanded={isOpen}`, `aria-busy={isArchiving}`, `aria-invalid={Boolean(error)}`, and `aria-describedby` for inline error messages.
- Forward `ref` cleanly so parent `model/` containers or focus managers can move focus to a button or input on validation failure.

---

## 8. Testing & Verification Patterns

Test `ui/` components with **props only**—zero `QueryClientProvider`, zero `MemoryRouter`, zero store mocks:

```tsx
import { describe, it, expect, vi } from 'vitest';
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { InvoiceRow } from './InvoiceRow';

describe('InvoiceRow (ui/)', () => {
  it('renders props and fires onArchive with invoice id', async () => {
    const user = userEvent.setup();
    const onArchive = vi.fn();

    render(
      <InvoiceRow
        id="inv_42"
        customerName="Globex"
        formattedTotal="$450.00"
        status="overdue"
        isArchiving={false}
        onArchive={onArchive}
      />,
    );

    expect(screen.getByText('Globex')).toBeInTheDocument();
    expect(screen.getByText('$450.00')).toBeInTheDocument();
    await user.click(screen.getByRole('button', { name: 'Archive' }));
    expect(onArchive).toHaveBeenCalledWith('inv_42');
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `forwardRef` required; `defaultProps` common; manual `React.memo` | Legacy pattern; requires wrapper boilerplate for ref forwarding |
| **React 18** | Automatic batching; `useId` for accessible form/label linkage | Replace hardcoded `id` strings with `useId()` in `ui/` inputs |
| **React 19** | `ref` as a regular prop; React Compiler 1.0 auto-memoization; `propTypes` & `defaultProps` removed | Delete `forwardRef` wrappers; use ES6 default parameter values and TypeScript types |

---

## 10. Security & Hardening

- **Safe Prop Spreading:** Never blindly spread untrusted external objects (`<div {...apiPayload} />`), which can inject `dangerouslySetInnerHTML` or unintended event handlers. Destructure explicit props in `ui/`.
- **URL & Link Safety:** Validate external `href` props in `domain/`/`model/` (allow only `https:`/`http:`/`mailto:`) before passing them to `ui/` `<a>` tags to prevent `javascript:` XSS execution.

---

## 11. Real-World Case Study

**Before:** A SaaS billing table `<BillingTable />` imported `useQuery`, `useMutation`, `useAuthStore`, and `useNavigate`. Every Storybook story broke unless wrapped in 4 providers, and unit tests took 120ms per render due to MSW + QueryClient setup.  
**After:** Splitting `<BillingTableView />` into `ui/` (pure props + callbacks) and `useBillingTableViewModel()` into `model/` reduced `<BillingTableView />` test execution to ~8ms per test, enabled 14 zero-provider Storybook states, and caught two accidental `zustand` imports in PR review via `eslint-plugin` `no-restricted-imports`.

---

## 12. Interview Q&A

<details>
<summary>1. What is the single strict rule defining a UI-only component?</summary>
It follows **props-in, events-out**: it renders JSX from props and invokes callback props on user interaction, with zero imports from `api/`, `state/`, `model/`, or `domain/` business rules.
</details>

<details>
<summary>2. Can a UI-only component use `useState`?</summary>
Yes, **only** for ephemeral, purely visual state that no other layer cares about—such as `isDropdownOpen`, `isHovered`, or `copiedTooltipVisible`. Business/wizard/server state belongs in `state/` or `model/`.
</details>

<details>
<summary>3. Why ban `react-hook-form` imports inside `ui/`?</summary>
If `ui/` calls `useForm` or `useController`, it cannot be rendered in isolation without a form context. Instead, `model/` calls `useForm` and passes plain `{ value, onChange, onBlur, ref, error }` or `register` attributes into `ui/`.
</details>

<details>
<summary>4. How do you enforce UI-only boundaries automatically in CI?</summary>
Use ESLint's `no-restricted-imports` targeting `**/ui/**/*.{ts,tsx}` to ban `@tanstack/react-query`, `zustand`, `react-hook-form`, router packages, and `**/api/**`, `**/state/**`, `**/model/**`, `**/domain/**`, paired with `dependency-cruiser` rules.
</details>

<details>
<summary>5. How does React 19 simplify `ui/` component signatures?</summary>
React 19 passes `ref` as a regular prop, removing `forwardRef` boilerplate, and React Compiler 1.0 auto-memoizes pure UI components without manual `React.memo`.
</details>

<details>
<summary>6. Why shouldn't `ui/` components accept raw API DTOs?</summary>
Passing raw DTOs couples `ui/` to backend field names and forces formatting/mapping logic into JSX. Map DTOs to UI view props in `domain/` or `model/`.
</details>

<details>
<summary>7. What happens to Storybook when `ui/` is kept pure?</summary>
Every story renders with plain TypeScript `args` and zero global decorators (`QueryClientProvider`, `Router`, or store mocks), making visual regression testing fast and deterministic.
</details>

<details>
<summary>8. When is it acceptable to break the "no store in leaf UI" rule?</summary>
Only when React DevTools Profiler proves a deep list item suffers measurable parent re-render bottlenecks—and even then, wrap the leaf in a thin `model/` container slot rather than importing the store inside `ui/`.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Convert a Store-Coupled Badge to UI-Only</summary>

Refactor a `<NotificationBadge />` that calls `useNotificationStore(s => s.unreadCount)` into a pure `ui/NotificationBadge.tsx` accepting `unreadCount: number` and `onOpen: () => void`.

```tsx
export interface NotificationBadgeProps {
  unreadCount: number;
  onOpen: () => void;
}

export function NotificationBadge({ unreadCount, onOpen }: NotificationBadgeProps) {
  return (
    <button type="button" onClick={onOpen} aria-label={`Notifications (${unreadCount} unread)`}>
      <span>Inbox</span>
      {unreadCount > 0 && <span className="ml-1 rounded-full px-1.5 text-xs">{unreadCount}</span>}
    </button>
  );
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Add React 19 `ref` Prop Without `forwardRef`</summary>

Update `<SearchInput />` to accept `ref?: React.Ref<HTMLInputElement>` and `error?: string` with proper `aria-invalid`.

```tsx
import { useId } from 'react';

export interface SearchInputProps {
  label: string;
  value: string;
  onChange: (value: string) => void;
  error?: string;
  ref?: React.Ref<HTMLInputElement>;
}

export function SearchInput({ label, value, onChange, error, ref }: SearchInputProps) {
  const id = useId();
  const errorId = `${id}-error`;

  return (
    <div>
      <label htmlFor={id}>{label}</label>
      <input
        id={id}
        ref={ref}
        value={value}
        onChange={(e) => onChange(e.target.value)}
        aria-invalid={Boolean(error)}
        aria-describedby={error ? errorId : undefined}
      />
      {error && <p id={errorId} role="alert">{error}</p>}
    </div>
  );
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Write a Props-Only Vitest Suite</summary>

Write a Vitest + RTL test for `NotificationBadge` verifying that `unreadCount={0}` hides the counter badge and clicking fires `onOpen` once.

```tsx
import { describe, it, expect, vi } from 'vitest';
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { NotificationBadge } from './NotificationBadge';

describe('NotificationBadge', () => {
  it('hides count when 0 and fires onOpen on click', async () => {
    const user = userEvent.setup();
    const onOpen = vi.fn();
    render(<NotificationBadge unreadCount={0} onOpen={onOpen} />);
    const btn = screen.getByRole('button', { name: 'Notifications (0 unread)' });
    expect(btn.textContent).toBe('Inbox');
    await user.click(btn);
    expect(onOpen).toHaveBeenCalledTimes(1);
  });
});
```
</details>

<details>
<summary>Exercise 4 (Medium): Configure ESLint `no-restricted-imports` for `ui/`</summary>

Add a flat-config block in `eslint.config.js` that blocks `zustand`, `@tanstack/react-query`, and `**/domain/**` inside `**/ui/**/*.{ts,tsx}`, and verify with a negative test file.

```js
{
  files: ['**/ui/**/*.{ts,tsx}'],
  rules: {
    'no-restricted-imports': [
      'error',
      {
        patterns: [{ group: ['**/domain/**'], message: 'Keep domain rules out of ui/.' }],
        paths: [
          { name: 'zustand', message: 'No Zustand in ui/.' },
          { name: '@tanstack/react-query', message: 'No TanStack Query in ui/.' },
        ],
      },
    ],
  },
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Extract `asChild` / Slot Trigger Keeping `ui/` Pure</summary>

Design a `<ConfirmDialogView />` in `ui/` that accepts `trigger: React.ReactNode`, `isOpen: boolean`, `onConfirm: () => void`, and `onClose: () => void` with zero router or API coupling.

```tsx
export interface ConfirmDialogViewProps {
  title: string;
  isOpen: boolean;
  isSubmitting: boolean;
  onConfirm: () => void;
  onClose: () => void;
}

export function ConfirmDialogView({
  title,
  isOpen,
  isSubmitting,
  onConfirm,
  onClose,
}: ConfirmDialogViewProps) {
  if (!isOpen) return null;
  return (
    <div role="dialog" aria-modal="true" aria-label={title}>
      <h2>{title}</h2>
      <button type="button" onClick={onClose} disabled={isSubmitting}>Cancel</button>
      <button type="button" onClick={onConfirm} disabled={isSubmitting}>
        {isSubmitting ? 'Working…' : 'Confirm'}
      </button>
    </div>
  );
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Storybook CSF3 Story with Interactive Play Function</summary>

Write a Storybook CSF3 story for `InvoiceRow` using plain `args` and a `play` function verifying the `onArchive` callback fires when the button is clicked.

```tsx
import type { Meta, StoryObj } from '@storybook/react';
import { expect, fn, userEvent, within } from '@storybook/test';
import { InvoiceRow } from './InvoiceRow';

const meta: Meta<typeof InvoiceRow> = {
  component: InvoiceRow,
  args: {
    id: 'inv_9',
    customerName: 'Initech',
    formattedTotal: '$890.00',
    status: 'paid',
    isArchiving: false,
    onArchive: fn(),
  },
};

export default meta;
export const ClickArchive: StoryObj<typeof InvoiceRow> = {
  play: async ({ canvasElement, args }) => {
    const canvas = within(canvasElement);
    await userEvent.click(canvas.getByRole('button', { name: 'Archive' }));
    await expect(args.onArchive).toHaveBeenCalledWith('inv_9');
  },
};
```
</details>

---

**Navigation:** [← Previous: Hooks as Services](./07-hooks-as-services.md) | [Module Index](./README.md) | [Next: View-Model Hooks →](./09-view-model-hooks.md)
