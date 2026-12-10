# Testing & Debugging — Senior Interview Questions & Deep Dives

- **Topic**: `23-interview`
- **React version**: React 19.3
- **Tested with**: React 19.3, Vitest 5.1, `@testing-library/react` v16, Playwright, `vitest-axe`
- **Bundle / compiler notes**: Vitest 5.1 integrates natively with Vite 8 and enforces strict un-awaited async assertion checks.

> Testing pyramid strategies across `domain/`, `api/`, `state/`, `model/`, and `ui/`, Vitest 5.1 Browser Mode vs jsdom, testing React 19 Transitions/Actions, MSW, and automated `axe` auditing.

---

## Question 1: Why does React Testing Library emphasize testing "user behavior" rather than "implementation details"?

### The Guiding Principle
> *"The more your tests resemble the way your software is used, the more confidence they can give you."* — Kent C. Dodds

### Pitfalls of Testing Implementation Details
1. **Refactoring Fragility**: Asserting internal state or spying on private methods breaks whenever you refactor `useState` to `useReducer`, Zustand, or React Compiler memoization—even when user behavior is unchanged.
2. **False Confidence**: A test asserting `mockFn` was called can pass while the `<button>` is hidden behind `pointer-events: none` or missing an accessible label.

### Resilient Query Priority
1. `getByRole('button', { name: /submit/i })` (verifies semantic role + accessible name)
2. `getByLabelText(/email/i)` (verifies `<label htmlFor>` association)
3. `getByText(/order confirmed/i)`
4. `getByTestId(...)` (last resort only)

---

## Question 2: How does Vitest 5.1 Browser Mode differ fundamentally from `jsdom`?

| Dimension | `jsdom` (Node.js) | Vitest 5.1 Browser Mode (Playwright / Chromium) |
| :--- | :--- | :--- |
| **Execution** | Simulated DOM in Node.js | Real browser engine (Blink / WebKit / Gecko) |
| **Layout & Geometry** | No layout engine; `getBoundingClientRect()` returns `0`s | Real CSS layout, `ResizeObserver`, `IntersectionObserver`, `scrollIntoView` |
| **Focus & Events** | Synthetic focus; `:focus-visible` and real Tab order not fully modeled | Native browser focus traversal, pointer events, and clipboard APIs |
| **Speed & Cost** | Ultra-fast for pure `ui/` & `model/` tests | Slightly heavier; ideal for DOM-heavy hooks, focus traps, and visual regression |

---

## Question 3: How does a layered architecture (`domain/` / `api/` / `state/` / `model/` / `ui/`) simplify your test suite?

### Per-Layer Testing Matrix
| Layer | Tooling | Setup Needed | What It Proves |
| :--- | :--- | :--- | :--- |
| **`domain/`** | Vitest | Zero React, zero DOM, zero mocks | Pure business rules, Zod schemas, price/date math |
| **`api/`** | Vitest + MSW / fake | Contract tests against `ApiClient` | DTO parsing, error mapping, query keys |
| **`state/`** | Vitest | `store.getState()` / `createStore()` | Client store transitions & invariants |
| **`model/`** | Vitest + `renderHook` | Inject fake `ApiClient` / `Clock` | View-model orchestration, optimistic rollback |
| **`ui/`** | Vitest + RTL + `axe` | **Props only — zero QueryClient, zero Router, zero Zustand** | Rendering, user events, ARIA & a11y |
| **Container** | RTL or Playwright | One integration smoke test with providers | End-to-end wiring |

```tsx
// ui/CheckoutSummary.test.tsx — Zero providers! Props in, callbacks out.
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { describe, expect, it, vi } from 'vitest';
import { CheckoutSummary } from './CheckoutSummary';

describe('CheckoutSummary', () => {
  it('calls onConfirm when the user clicks Pay Now', async () => {
    const user = userEvent.setup();
    const onConfirm = vi.fn();

    render(<CheckoutSummary formattedTotal="$49.00" isSubmitting={false} onConfirm={onConfirm} />);

    await user.click(screen.getByRole('button', { name: /pay now/i }));
    expect(onConfirm).toHaveBeenCalledTimes(1);
  });
});
```

---

## Question 4: How do you test React 19 async Transitions, `useActionState`, and Suspense without flaky timers?

### Rules for Deterministic Async Tests
1. **Use `@testing-library/react` v16+**: Supports React 19 async `act()` out of the box.
2. **Use `userEvent.setup()`** (not `fireEvent`) so pointer, focus, and keyboard sequences match real browser timing.
3. **Await UI states with `findBy*` or `waitFor`** rather than arbitrary `setTimeout` sleeps.
4. **In `model/` `renderHook` tests**, inject a controllable deferred promise into the fake `ApiClient` so you can assert `isPending === true` *before* resolving the promise and `isPending === false` *after*.

---

## Question 5: How do you catch accessibility regressions automatically in Vitest?

Integrate `vitest-axe` (or `@axe-core/playwright` in Browser Mode / E2E) on every interactive `ui/` component:

```tsx
import { axe } from 'vitest-axe';

it('has no detectable accessibility violations', async () => {
  const { container } = render(
    <CheckoutSummary formattedTotal="$49.00" isSubmitting={false} onConfirm={() => {}} />,
  );
  const results = await axe(container);
  expect(results.violations).toHaveLength(0);
});
```

> **Caveat**: Automated `axe` catches ~30–40% of WCAG issues (missing labels, invalid roles, contrast). You still need keyboard-only tests (`user.tab()`, `user.keyboard('{ArrowDown}')`) for focus order and composite widgets.

---

## Quick-Check Interview Traps

<details>
<summary>Trap 1: Why does Vitest 5.1 fail tests that forget `await` on `expect(...).rejects` or `waitFor`?</summary>

Vitest 5.1 enables strict checks for un-awaited async assertions/expectations so silent false-positive tests (where an assertion resolves *after* the test already passed) are caught immediately.

</details>

<details>
<summary>Trap 2: Should you mock `useQuery` directly with `vi.mock('@tanstack/react-query')`?</summary>

No. Mocking TanStack Query internals hides cache key bugs, `staleTime` behavior, and loading/error transitions. Instead, inject a fake `ApiClient` into your `model/` hook wrapped with a fresh `new QueryClient({ defaultOptions: { queries: { retry: false } } })`.

</details>

---

**Navigation:** [← Previous: TanStack Query](./07-tanstack-query.md) | [Module Index](./README.md) | [Next: Accessibility (a11y) →](./09-accessibility.md)
