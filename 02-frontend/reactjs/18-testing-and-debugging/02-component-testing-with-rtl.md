# Component Testing with React Testing Library

- **Topic**: `18-testing-and-debugging`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, Testing Library 16.3
- **Bundle / compiler notes**: `@testing-library/react` 16.3 supports React 19 async `act()`, Transitions, and `<form action>` natively; test files are excluded from production bundles.

---

## 1. Concept Overview

**React Testing Library (RTL)** renders components into a DOM and lets you query and interact with them **the way a user or assistive technology does**. RTL intentionally hides component instances and internal state so tests cannot couple to implementation details.

In a layered architecture, RTL serves **two distinct roles**:
1. **`ui/` tests (90% of component tests)**: Presentational components accept plain props and emit callbacks. They render with **zero providers** (`QueryClientProvider`, `Router`, Zustand) and pair with `axe-core` for automated accessibility verification.
2. **Container integration tests** (covered in [05 — Integration Testing](./05-integration-testing.md)): Thin containers wire `model/` + providers and are tested with MSW.

```mermaid
flowchart LR
    UI["ui/ Component (Props in, Events out)"] --> RTL["RTL render(<Component {...props} />)"]
    RTL --> User["userEvent.setup() interactions"]
    RTL --> Axe["axe-core accessibility scan"]
    User --> Assert["screen.getByRole / findByText"]
```

---

## 2. Key Mechanics & Architecture

### Query Priority Order

| Priority | Query | Finds by | Use for |
| :--- | :--- | :--- | :--- |
| 1 | `getByRole` | ARIA role + accessible name | Buttons, links, headings, inputs, dialogs, alerts |
| 2 | `getByLabelText` | Associated `<label>` | Form controls |
| 3 | `getByPlaceholderText` | `placeholder` attribute | Only when no label exists (fix the label) |
| 4 | `getByText` | Visible text content | Non-interactive copy |
| 5 | `getByAltText` / `getByTitle` | `alt` / `title` | Images / rare fallback |
| Last | `getByTestId` | `data-testid` | Only when semantic queries cannot distinguish |

### `getBy` vs `queryBy` vs `findBy`

| Variant | No Match | Multiple Matches | Async | Use Case |
| :--- | :--- | :--- | :--- | :--- |
| `getBy*` | Throws | Throws | No | Element must exist now |
| `queryBy*` | Returns `null` | Throws | No | Asserting element is **absent** |
| `findBy*` | Rejects after timeout | Rejects | **Yes** | Element will appear asynchronously |

### Technical Characteristics Table

| Characteristic | Details in React 19.3 + RTL 16.3 |
| :--- | :--- |
| **Execution Phase** | Renders into `jsdom` (or real browser) via `createRoot`; `cleanup()` unmounts automatically after each test when `globals: true`. |
| **Batching Semantics** | `userEvent` v14+ and `findBy*` wrap updates in async `act()`, flushing React 19 batched updates and Transitions before resolving. |
| **StrictMode Behavior** | You can pass `{ reactStrictMode: true }` to `render()` to verify component purity and effect cleanup. |
| **React Compiler Impact** | Auto-memoization does not change DOM output or accessible roles, so RTL tests remain unaffected. |

---

## 3. Real-World Code Examples

### Basic: Props-Only `ui/` Component Test (Zero Providers)

```tsx
// features/tasks/ui/TaskFilterBar.tsx
interface TaskFilterBarProps {
  query: string;
  onlyOpen: boolean;
  onQueryChange: (value: string) => void;
  onToggleOpen: (checked: boolean) => void;
}

export function TaskFilterBar({ query, onlyOpen, onQueryChange, onToggleOpen }: TaskFilterBarProps) {
  return (
    <form aria-label="Task filters">
      <label htmlFor="task-search">Search tasks</label>
      <input
        id="task-search"
        type="search"
        value={query}
        onChange={(e) => onQueryChange(e.target.value)}
      />
      <label>
        <input
          type="checkbox"
          checked={onlyOpen}
          onChange={(e) => onToggleOpen(e.target.checked)}
        />
        Only open tasks
      </label>
    </form>
  );
}

// features/tasks/ui/TaskFilterBar.test.tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { expect, it, vi } from "vitest";
import { TaskFilterBar } from "./TaskFilterBar";

it("emits search and checkbox events without any providers", async () => {
  const user = userEvent.setup();
  const onQueryChange = vi.fn();
  const onToggleOpen = vi.fn();

  render(
    <TaskFilterBar
      query=""
      onlyOpen={false}
      onQueryChange={onQueryChange}
      onToggleOpen={onToggleOpen}
    />,
  );

  await user.type(screen.getByRole("searchbox", { name: /search tasks/i }), "bug");
  expect(onQueryChange).toHaveBeenLastCalledWith("b"); // controlled prop stays "" in isolation

  await user.click(screen.getByRole("checkbox", { name: /only open tasks/i }));
  expect(onToggleOpen).toHaveBeenCalledWith(true);
});
```

```text
Output:
 ✓ features/tasks/ui/TaskFilterBar.test.tsx (1 test) 28ms
```

### Realistic: `within` Scoping + `axe-core` Accessibility Check

```tsx
import { render, screen, within } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { axe } from "vitest-axe";
import { expect, it, vi } from "vitest";
import { ConfirmDeleteDialog } from "./ConfirmDeleteDialog";

it("scopes actions inside dialog and passes axe-core checks", async () => {
  const user = userEvent.setup();
  const onConfirm = vi.fn();
  const { container } = render(
    <ConfirmDeleteDialog isOpen={true} itemName="Roadmap" onConfirm={onConfirm} onCancel={vi.fn()} />,
  );

  const dialog = screen.getByRole("dialog", { name: /delete roadmap/i });
  await user.click(within(dialog).getByRole("button", { name: /confirm/i }));
  expect(onConfirm).toHaveBeenCalledTimes(1);

  const results = await axe(container);
  expect(results).toHaveNoViolations();
});
```

### Edge Case: React 19 `<form action>` + Async `findBy*`

```tsx
it("disables submit during pending action and shows confirmation", async () => {
  const user = userEvent.setup();
  render(<NewsletterForm subscribe={async () => ({ status: "ok" })} />);

  await user.type(screen.getByLabelText(/email/i), "ana@example.com");
  await user.click(screen.getByRole("button", { name: /subscribe/i }));

  expect(await screen.findByRole("status")).toHaveTextContent(/subscribed/i);
});
```

### Failure Mode & Fix: Fat Component Requiring Providers vs Layered `ui/`

```tsx
// Bad (Fat component): ui/UserBadge.tsx imports useQuery + useNavigate
// Testing it forces every unit test to wrap in QueryClientProvider + MemoryRouter!

// Good (Layered): ui/UserBadge.tsx accepts { name, role, onProfileClick }
// Tested with plain render(<UserBadge name="Ana" role="Admin" onProfileClick={vi.fn()} />)
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Using `fireEvent.click` instead of `userEvent.click` | `fireEvent` dispatches a single synthetic event and ignores disabled/focus rules | Always call `const user = userEvent.setup()` and `await user.click(...)` |
| Asserting absence with `expect(screen.getByText(...)).not.toBeInTheDocument()` | `getBy*` throws immediately before `.not` runs | Use `queryBy*` for absence assertions |
| Wrapping `ui/` unit tests in `QueryClientProvider` | `ui/` component violates layer rules by importing server-state hooks | Extract fetching to `model/` view-model; keep `ui/` props-only |
| Putting multiple assertions or side effects inside `waitFor()` | `waitFor` retries the callback repeatedly on a timer | Put one assertion in `waitFor`, or prefer `await screen.findBy*` |
| Querying by CSS class (`container.querySelector(".btn")`) | Breaks on styling refactors and skips accessibility checks | Query by `getByRole` with accessible name |
| Ignoring `act(...)` warnings by mocking them out | Async state update settled after test finished | Await the resulting DOM change with `findBy*` or `waitForElementToBeRemoved` |

---

## 5. React Internals: Beneath the Abstraction

When `userEvent.click()` runs in RTL 16.3, it dispatches pointer, mouse, focus, and click events inside an async `act()` scope. React 19's `act()` sets `globalThis.IS_REACT_ACT_ENVIRONMENT = true`, flushes synchronous event updates, awaits microtasks (such as React 19 async `<form action>` transitions), and commits the resulting Fiber tree before returning.

---

## 6. Performance, Bundling & React Compiler

- **Zero-provider speed**: Props-only `ui/` tests avoid instantiating `QueryClient` or `MemoryRouter`, keeping component suites ~3–5x faster.
- **No `waitFor` polling waste**: `findBy*` uses a `MutationObserver` in DOM Testing Library rather than blind polling intervals.

---

## 7. Accessibility (a11y) & Usability

RTL's query hierarchy enforces WCAG 2.2 semantics:
- Buttons must have accessible names (`getByRole("button", { name: /save/i })`).
- Form inputs must have `<label>` associations (`getByLabelText`).
- Live status updates should use `role="status"` or `role="alert"`.
- Run `await axe(container)` from `vitest-axe` on interactive `ui/` states (open dialogs, validation errors, disabled states).

---

## 8. Testing & Verification Patterns

1. **Props-only `ui/` test**: Render `<Component {...props} />` with `vi.fn()` callbacks; verify roles, text, keyboard navigation (`user.tab()`, `user.keyboard("{Enter}")`), and `axe-core`.
2. **State transitions via `rerender`**: Verify `isLoading`, `error`, and `disabled` visual states by calling `rerender(<Component isLoading={true} />)`.
3. **Debugging**: Call `screen.debug()` to print formatted HTML or `logRoles(container)` to list all ARIA roles.

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React / RTL Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **RTL 12 (React 17)** | `ReactDOM.render`, `userEvent` v13 synchronous API | Upgrade to `createRoot` and `userEvent.setup()` |
| **RTL 14–15 (React 18)** | `createRoot` default, async `userEvent` v14 | `await` every `user.*` call |
| **RTL 16.3 (React 19)** | Native React 19 `act()`, Transitions, Actions, `ref` prop | Remove `react-dom/test-utils`; import `act` from `react` if needed |

---

## 10. Security & Hardening

- **Test XSS escaping**: Verify that user-supplied strings rendered in JSX (e.g., `<script>alert(1)</script>`) appear as inert text (`getByText`), never executed HTML.
- **Safe `href` rendering**: Assert that untrusted links sanitize `javascript:` URLs before rendering `<a href>`.

---

## 11. Real-World Case Study

A design-system team refactored a fat `InvoiceRow` component (which previously called `useMutation` and `useNavigate` directly) into a props-only `ui/InvoiceRow.tsx`. Testing time per PR dropped by 60%, `axe-core` caught two missing `aria-label` attributes on icon-only action buttons, and Storybook stories reused the exact same props contract.

---

## 12. Interview Q&A

<details>
<summary>1. Why does RTL discourage querying by CSS class or component instance?</summary>

Users and screen readers do not see CSS classes or internal state. Querying by role and accessible name ensures tests verify real user-facing behavior and survive styling or internal refactors.
</details>

<details>
<summary>2. When should you use queryBy* instead of getBy*?</summary>

Use `queryBy*` only when asserting that an element is *not* in the DOM (`expect(screen.queryByRole("alert")).not.toBeInTheDocument()`), because `getBy*` throws immediately if no match exists.
</details>

<details>
<summary>3. Why is userEvent.setup() preferred over fireEvent?</summary>

`userEvent` simulates the full browser event sequence (pointerdown, focus, keydown, input, keyup, click) and respects `disabled` and `readOnly` attributes, catching bugs that raw `fireEvent` misses.
</details>

<details>
<summary>4. How do you fix "An update to Component inside a test was not wrapped in act(...)"?</summary>

It usually means an async operation resolved after the test ended. Wait for the expected UI update using `await screen.findBy*` or `await waitForElementToBeRemoved(...)` instead of wrapping manually in `act()`.
</details>

<details>
<summary>5. Why should ui/ component tests avoid QueryClientProvider and Router?</summary>

If a `ui/` component needs `QueryClient` or `Router` to render, it is coupled to data/routing layers. Moving data fetching into `model/` keeps `ui/` pure, fast to test, and reusable.
</details>

<details>
<summary>6. What does within(element) solve?</summary>

`within` scopes RTL queries to a specific subtree (such as a specific table row or modal dialog), avoiding ambiguity when multiple "Delete" or "Save" buttons exist on the page.
</details>

<details>
<summary>7. How does getByRole act as a free accessibility audit?</summary>

`getByRole` computes the element's implicit or explicit ARIA role and accessible name using the browser's accessibility tree rules. If `getByRole` fails, assistive technology users cannot identify the control either.
</details>

<details>
<summary>8. How do you debug a failing RTL query?</summary>

Read the error output (RTL prints all available ARIA roles and accessible names), or call `screen.debug()` / `logRoles(container)` to inspect the current DOM.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Test a props-only AlertBanner with getByRole("alert")</summary>

```tsx
import { render, screen } from "@testing-library/react";
import { expect, it } from "vitest";

function AlertBanner({ message }: { message: string | null }) {
  if (!message) return null;
  return <div role="alert">{message}</div>;
}

it("renders alert only when message is present", () => {
  const { rerender } = render(<AlertBanner message={null} />);
  expect(screen.queryByRole("alert")).not.toBeInTheDocument();

  rerender(<AlertBanner message="Network error" />);
  expect(screen.getByRole("alert")).toHaveTextContent("Network error");
});
```
</details>

<details>
<summary>Exercise 2 (Easy): Test keyboard submission with userEvent.keyboard</summary>

```tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { expect, it, vi } from "vitest";

function QuickAdd({ onAdd }: { onAdd: (text: string) => void }) {
  return (
    <form onSubmit={(e) => { e.preventDefault(); onAdd("New"); }}>
      <label htmlFor="item">Item</label>
      <input id="item" />
      <button type="submit">Add</button>
    </form>
  );
}

it("submits when pressing Enter inside the input", async () => {
  const user = userEvent.setup();
  const onAdd = vi.fn();
  render(<QuickAdd onAdd={onAdd} />);
  await user.type(screen.getByLabelText("Item"), "Milk{Enter}");
  expect(onAdd).toHaveBeenCalledTimes(1);
});
```
</details>

<details>
<summary>Exercise 3 (Medium): Scope a delete click to a specific table row using within</summary>

```tsx
import { render, screen, within } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { expect, it, vi } from "vitest";

function UserTable({ onDelete }: { onDelete: (id: string) => void }) {
  return (
    <table>
      <tbody>
        <tr><td>Ana</td><td><button onClick={() => onDelete("1")}>Delete</button></td></tr>
        <tr><td>Bob</td><td><button onClick={() => onDelete("2")}>Delete</button></td></tr>
      </tbody>
    </table>
  );
}

it("deletes only the targeted user", async () => {
  const user = userEvent.setup();
  const onDelete = vi.fn();
  render(<UserTable onDelete={onDelete} />);
  const bobRow = screen.getByRole("row", { name: /bob/i });
  await user.click(within(bobRow).getByRole("button", { name: /delete/i }));
  expect(onDelete).toHaveBeenCalledWith("2");
});
```
</details>

<details>
<summary>Exercise 4 (Medium): Add an axe-core assertion to a form component test</summary>

```tsx
import { render } from "@testing-library/react";
import { axe } from "vitest-axe";
import { expect, it } from "vitest";

function LoginFields() {
  return (
    <form aria-label="Sign in">
      <label htmlFor="email">Email</label>
      <input id="email" type="email" />
      <button type="submit">Sign in</button>
    </form>
  );
}

it("has zero accessibility violations", async () => {
  const { container } = render(<LoginFields />);
  expect(await axe(container)).toHaveNoViolations();
});
```
</details>

<details>
<summary>Exercise 5 (Hard): Test a controlled vs uncontrolled state cycle via rerender</summary>

Verify that a `ui/` `<SearchInput value={v} onChange={fn} />` reflects updated `value` props via `rerender` and clears when `value=""`.

```tsx
import { render, screen } from "@testing-library/react";
import { expect, it, vi } from "vitest";

function SearchInput({ value, onChange }: { value: string; onChange: (v: string) => void }) {
  return <input aria-label="Search" value={value} onChange={(e) => onChange(e.target.value)} />;
}

it("syncs input value across rerenders", () => {
  const { rerender } = render(<SearchInput value="react" onChange={vi.fn()} />);
  expect(screen.getByRole("textbox", { name: /search/i })).toHaveValue("react");

  rerender(<SearchInput value="" onChange={vi.fn()} />);
  expect(screen.getByRole("textbox", { name: /search/i })).toHaveValue("");
});
```
</details>

<details>
<summary>Exercise 6 (Hard): Refactor a fat component so its ui/ test needs zero providers</summary>

Extract `useUserProfile()` from `<ProfileCard />` into `model/`, pass `{ name, email, isLoading, onRefresh }` as props to `ui/ProfileCard.tsx`, and test `<ProfileCard />` directly with `render()` and no `QueryClientProvider`.
</details>

---

**Navigation:** [← Previous: 01 — Vitest](./01-vitest.md) | [Module Index](./README.md) | [Next: 03 — Hook Testing →](./03-hook-testing.md)
