# Testing Fundamentals

- **Topic**: `18-testing-and-debugging`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, Testing Library 16.3
- **Bundle / compiler notes**: Test files (`*.test.ts(x)`, `*.spec.ts(x)`) are excluded from production Vite/Rolldown bundles; React Compiler 1.0 memoizes components identically in test and production builds.

---

## 1. Concept Overview

A test is executable specification that verifies behavior automatically and repeatably. Its real value appears on the thousandth run—during a React upgrade, a state refactor, or a dependency bump—when it catches regressions before users do.

In layered React architectures, testing is **not** one monolithic strategy. Each architectural layer (`domain/`, `api/`, `state/`, `model/`, `ui/`, and thin containers) has a distinct responsibility and therefore a cheapest, highest-confidence test tool:

```mermaid
flowchart TB
    E2E["E2E (Playwright) — Critical journeys in a real browser"]
    Container["Container Integration (RTL + MSW) — Feature seams & providers"]
    UI["ui/ (RTL + axe-core) — Props-only, ZERO providers"]
    Model["model/ (renderHook + Fake ApiClient) — View-model orchestration"]
    Domain["domain/ & state/ (Pure Vitest) — Zero React, zero DOM"]
    Static["Static (TypeScript 7 + ESLint 10) — Always-on type & boundary checks"]

    Static --> Domain --> Model --> UI --> Container --> E2E
```

Why the **Testing Trophy** beats the classic unit-heavy pyramid for UI: bugs in React apps rarely live inside a single `formatCurrency` helper—they live in the **seams** (a container passing the wrong callback, a view-model failing to invalidate a query, or a `ui/` component missing an accessible label).

---

## 2. Key Mechanics & Architecture

Testing layers map directly to the dependency direction (`ui -> shared`, `model -> state + api + domain`, `domain -> nothing`). Because `ui/` components accept plain props and emit callbacks, they never need a `QueryClientProvider` or router in unit tests.

### Technical Characteristics Table

| Characteristic | Details in React 19 + Vitest 5.1 |
| :--- | :--- |
| **Execution Phase** | `domain/` runs in Node (`vitest` `node` env); `ui/`, `model/`, and containers run in `jsdom` or Vitest Browser Mode; E2E runs in real Chromium/WebKit. |
| **Batching Semantics** | React 19 automatically batches state updates inside promises, `setTimeout`, and native events; RTL `userEvent` and `act()` flush batches before assertions. |
| **StrictMode Behavior** | Double-invokes render functions and effects in dev/test when wrapped in `<StrictMode>`, exposing impure renders and missing cleanup early. |
| **React Compiler Impact** | Compiler 1.0 preserves observable behavior while auto-memoizing JSX and callbacks; behavior-focused tests remain 100% valid across compiler adoption. |

### Test Doubles: Stub, Spy, Mock, Fake

| Double | Definition | Layered Example |
| :--- | :--- | :--- |
| **Stub** | Returns canned values with no verification | `() => ({ id: "1", total: 100 })` |
| **Spy** | Wraps a real method and records calls | `vi.spyOn(console, "error")` |
| **Mock** | Replaces a dependency and asserts call args | `const onSave = vi.fn()` passed to `ui/` |
| **Fake** | Working simplified implementation of an interface | `InMemoryProjectApi implements ProjectApiClient` or MSW |

---

## 3. Real-World Code Examples

### Basic: Pure `domain/` Unit Test (Zero React, Zero DOM)

```ts
// features/cart/domain/pricing.ts
export interface CartItem {
  readonly priceCents: number;
  readonly qty: number;
}

export function calculateDiscountedTotal(items: readonly CartItem[], percentOff: number): number {
  if (percentOff < 0 || percentOff > 100) {
    throw new RangeError("Discount must be between 0 and 100");
  }
  const subtotal = items.reduce((sum, item) => sum + item.priceCents * item.qty, 0);
  return Math.round(subtotal * (1 - percentOff / 100));
}

// features/cart/domain/pricing.test.ts
import { describe, expect, it } from "vitest";
import { calculateDiscountedTotal } from "./pricing";

describe("calculateDiscountedTotal", () => {
  it.each([
    { items: [{ priceCents: 1000, qty: 2 }], percentOff: 10, expected: 1800 },
    { items: [], percentOff: 50, expected: 0 },
  ])("computes $expected cents for $percentOff% off", ({ items, percentOff, expected }) => {
    expect(calculateDiscountedTotal(items, percentOff)).toBe(expected);
  });

  it("rejects out-of-range discounts", () => {
    expect(() => calculateDiscountedTotal([], 120)).toThrow(RangeError);
  });
});
```

```text
Output:
 ✓ features/cart/domain/pricing.test.ts (3 tests) 4ms
```

### Realistic: Props-Only `ui/` Component Test (Zero Providers)

```tsx
// features/cart/ui/CartSummary.tsx
interface CartSummaryProps {
  totalFormatted: string;
  isSubmitting: boolean;
  onCheckout: () => void;
}

export function CartSummary({ totalFormatted, isSubmitting, onCheckout }: CartSummaryProps) {
  return (
    <section aria-label="Order summary">
      <p>Total: {totalFormatted}</p>
      <button type="button" disabled={isSubmitting} onClick={onCheckout}>
        {isSubmitting ? "Processing..." : "Checkout"}
      </button>
    </section>
  );
}

// features/cart/ui/CartSummary.test.tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { expect, it, vi } from "vitest";
import { CartSummary } from "./CartSummary";

it("disables checkout while submitting and emits onCheckout when clicked", async () => {
  const user = userEvent.setup();
  const onCheckout = vi.fn();

  const { rerender } = render(
    <CartSummary totalFormatted="$18.00" isSubmitting={false} onCheckout={onCheckout} />,
  );

  await user.click(screen.getByRole("button", { name: /checkout/i }));
  expect(onCheckout).toHaveBeenCalledTimes(1);

  rerender(<CartSummary totalFormatted="$18.00" isSubmitting={true} onCheckout={onCheckout} />);
  expect(screen.getByRole("button", { name: /processing/i })).toBeDisabled();
});
```

### Edge Case & Failure Mode: Testing Implementation Details vs Behavior

```tsx
// Bad: coupled to internal CSS class and state variable name
// expect(container.querySelector(".cart-total")?.textContent).toBe("$18.00");

// Good: coupled only to user-visible accessible text and roles
expect(screen.getByRole("region", { name: /order summary/i })).toHaveTextContent("$18.00");
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Testing internal state or private hook calls | Couples tests to implementation; breaks on harmless refactors | Assert on rendered DOM roles/text (`ui/`) or public return values (`model/`) |
| Wrapping every `ui/` test in `QueryClientProvider` + `Router` | `ui/` component violates layer boundaries by importing server/router hooks | Keep `ui/` props-only; test providers only in container integration tests |
| Mocking `domain/` helpers inside `model/` tests | Over-mocking hides real integration bugs between layers | Mock only I/O boundaries (`ApiClient`, clock, network via MSW) |
| Chasing 100% line coverage with trivial assertions | Inflates suite size without verifying behavior | Use coverage as a flashlight for untested branches and critical paths |
| Using fixed `sleep(500)` in async tests | Slow when too long, flaky on busy CI machines when too short | Use `findBy*`, `waitFor`, or Playwright web-first assertions |
| Sharing mutable test data across `it()` blocks | Causes order-dependent failures when running with `it.only` | Create fresh factories, `QueryClient`, and fake stores per test |

---

## 5. React Internals: Beneath the Abstraction

When RTL renders a component, React 19 constructs a **Fiber tree** inside the test environment's host container (`jsdom` `div` or real browser DOM). State updates scheduled inside event handlers or async callbacks enter React's **lane-based scheduler**.

Vitest + RTL wrap interactions in `act()`, which sets React's internal `IS_REACT_ACT_ENVIRONMENT` flag, flushes pending microtasks, commits the work-in-progress Fiber tree synchronously, and executes `useEffect` cleanups and setups before returning control to your `expect(...)` line. If an async promise resolves *after* the test exits, React logs an `act(...)` warning because work occurred outside a tracked commit boundary.

---

## 6. Performance, Bundling & React Compiler

- **Fastest feedback loop**: `domain/` tests run in pure Node without `jsdom` startup overhead (~2–5 ms per file).
- **Zero production bundle cost**: Vite excludes `*.test.*` and `src/test/` from `vite build` output.
- **React Compiler 1.0**: Automatically memoizes JSX elements and callbacks. Because your tests assert on user-visible DOM and emitted callbacks rather than render counts or `useCallback` identities, enabling React Compiler requires zero test rewrites.

---

## 7. Accessibility (a11y) & Usability

Querying by `getByRole` and `getByLabelText` turns every component test into a baseline accessibility check: if Testing Library cannot find a button by its accessible role and name, a screen reader cannot announce it either. Pair `ui/` props-only tests with `vitest-axe` (`axe-core`) to catch missing labels, invalid ARIA attributes, and heading hierarchy violations early.

---

## 8. Testing & Verification Patterns

| Layer | Target | Tooling |
| :--- | :--- | :--- |
| `domain/` | Business rules, Zod schemas, mappers | Vitest (`node` environment) |
| `api/` | `ApiClient` contract & error mapping | Vitest + MSW v2 |
| `state/` | Zustand store actions & selectors | Vitest (`store.getState()`) |
| `model/` | `use*ViewModel` hooks | `renderHook` + fake `ApiClient` |
| `ui/` | Presentational components | RTL (props-only, zero providers) + `axe-core` |
| Container | Full feature wiring | RTL + `MemoryRouter` + `QueryClientProvider` + MSW |
| E2E | Critical user journeys | Playwright in real Chromium/WebKit |

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Enzyme shallow rendering common; manual `ReactDOM.render` | Migrate away from Enzyme (no React 18/19 support) to RTL |
| **React 18** | `createRoot`, automatic batching, `globalThis.IS_REACT_ACT_ENVIRONMENT` | Upgrade to `@testing-library/react` 13+ and `react-dom/client` |
| **React 19** | `act` exported from `react`; async Transitions & Actions (`useActionState`) | Use `@testing-library/react` 16.3+, `vitest` 5.1+, remove `react-dom/test-utils` |

---

## 10. Security & Hardening

- **Never commit secrets in test fixtures**: Use synthetic tokens (`"test-token-not-real"`) and environment variables in CI.
- **Sanitize snapshot outputs**: Avoid snapshotting objects containing auth headers or PII.
- **Strict unhandled requests**: Configure MSW with `onUnhandledRequest: "error"` so tests never accidentally hit real external endpoints.

---

## 11. Real-World Case Study

A checkout team suffered from 12-minute flaky CI runs because every component test mounted the entire Redux/Query/Router tree and mocked `global.fetch` inline. By adopting layered testing:
1. Pricing & coupon math moved to `domain/pricing.ts` (40+ pure Vitest tests running in 15 ms).
2. `useCheckoutViewModel` in `model/` was tested with `renderHook` + an in-memory `FakeCheckoutApi`.
3. `CheckoutForm` in `ui/` was tested props-only with zero providers and `axe-core`.
4. Two container integration tests with MSW verified the full seam, and one Playwright test verified real Stripe redirect flow. Suite runtime dropped from 12 minutes to 18 seconds with zero flaky failures.

---

## 12. Interview Q&A

<details>
<summary>1. Why does the Testing Trophy favor integration tests over unit tests for React UIs?</summary>

Most UI bugs occur at the seams between components, hooks, state, and network layers. Isolated unit tests with heavy mocking often pass while the real feature is broken. Integration tests exercise those seams together.
</details>

<details>
<summary>2. How does layered architecture make React testing faster and simpler?</summary>

By isolating pure rules in `domain/`, orchestration in `model/`, and rendering in `ui/`, you test math without a DOM, test view-models with an in-memory fake `ApiClient`, and test `ui/` with plain props and zero providers.
</details>

<details>
<summary>3. What is the difference between a mock and a fake?</summary>

A mock replaces a dependency and asserts on *how* it was called (e.g., `expect(fn).toHaveBeenCalledWith(...)`). A fake is a working simplified implementation of an interface (e.g., an in-memory repository or MSW server) that behaves like the real dependency.
</details>

<details>
<summary>4. Why is 100% code coverage often a harmful goal?</summary>

Coverage measures execution, not assertion quality. Chasing 100% leads to testing trivial getters and implementation details, which slows down refactoring without increasing confidence.
</details>

<details>
<summary>5. What causes flaky tests in frontend suites, and how do you fix them?</summary>

Common causes are race conditions (missing `await findBy*`), fixed `sleep` delays, shared mutable state (`QueryClient`, Zustand stores, `localStorage`), and unreset timers. Fix them by awaiting observable UI states and resetting all state per test.
</details>

<details>
<summary>6. When are snapshot tests actually appropriate?</summary>

Only for small, deterministic outputs like serialized error shapes, AST transforms, or configuration objects—never for large JSX trees where diffs are blindly updated.
</details>

<details>
<summary>7. Why should you test behavior instead of component state?</summary>

Users interact with accessible roles, text, and outcomes—not `useState` variables. Testing behavior ensures your test survives internal refactors like migrating `useState` to `useReducer` or enabling React Compiler.
</details>

<details>
<summary>8. Where does static analysis (TypeScript + ESLint) fit in the testing strategy?</summary>

Static analysis is the base of the Testing Trophy. TypeScript 7 and ESLint 10 catch type mismatches, hook rule violations, and architectural layer boundary violations before a single test runs.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Write a table-driven domain unit test for shipping fee rules</summary>

Create `calculateShippingCents(subtotalCents: number, isVip: boolean): number` where VIPs always pay `0`, orders `>= 5000` cents pay `0`, and others pay `599`. Test all cases with `it.each`.

```ts
// shipping.ts
export function calculateShippingCents(subtotalCents: number, isVip: boolean): number {
  if (isVip || subtotalCents >= 5000) return 0;
  return 599;
}

// shipping.test.ts
import { expect, it } from "vitest";
import { calculateShippingCents } from "./shipping";

it.each([
  [2000, false, 599],
  [5000, false, 0],
  [1000, true, 0],
])("calculateShippingCents(%i, %s) -> %i", (subtotal, vip, expected) => {
  expect(calculateShippingCents(subtotal, vip)).toBe(expected);
});
```
</details>

<details>
<summary>Exercise 2 (Easy): Refactor an implementation-coupled test to query by role</summary>

Replace `container.querySelector(".submit-btn")` and `.click()` with `userEvent` and `getByRole`.

```tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { expect, it, vi } from "vitest";
import { SaveBar } from "./SaveBar";

it("calls onSave when clicked", async () => {
  const user = userEvent.setup();
  const onSave = vi.fn();
  render(<SaveBar onSave={onSave} />);
  await user.click(screen.getByRole("button", { name: /save/i }));
  expect(onSave).toHaveBeenCalledTimes(1);
});
```
</details>

<details>
<summary>Exercise 3 (Medium): Design an in-memory fake for a TodoApiClient interface</summary>

Implement `TodoApiClient` in memory so `model/` tests can add and list todos without MSW or `fetch`.

```ts
export interface Todo { id: string; title: string; done: boolean }
export interface TodoApiClient {
  list(): Promise<Todo[]>;
  create(title: string): Promise<Todo>;
}

export class FakeTodoApiClient implements TodoApiClient {
  private items: Todo[] = [];
  async list(): Promise<Todo[]> { return [...this.items]; }
  async create(title: string): Promise<Todo> {
    const todo = { id: String(this.items.length + 1), title, done: false };
    this.items.push(todo);
    return todo;
  }
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Write a props-only ui/ test covering loading, empty, and populated states</summary>

```tsx
import { render, screen } from "@testing-library/react";
import { expect, it } from "vitest";
import { ProjectListView } from "./ProjectListView";

it("renders loading, empty, and item states from props", () => {
  const { rerender } = render(<ProjectListView isLoading={true} items={[]} />);
  expect(screen.getByRole("status")).toHaveTextContent(/loading/i);

  rerender(<ProjectListView isLoading={false} items={[]} />);
  expect(screen.getByText(/no projects/i)).toBeInTheDocument();

  rerender(<ProjectListView isLoading={false} items={[{ id: "1", name: "Alpha" }]} />);
  expect(screen.getByRole("listitem")).toHaveTextContent("Alpha");
});
```
</details>

<details>
<summary>Exercise 5 (Hard): Reproduce a bug with a failing regression test first</summary>

Given `applyCoupon(total, percent)` that accidentally adds `percent` instead of subtracting it, write a failing test first, verify it fails, then fix `applyCoupon`.

```ts
import { expect, it } from "vitest";

function applyCoupon(total: number, percent: number) {
  return total - (total * percent) / 100;
}

it("reduces total by coupon percentage", () => {
  expect(applyCoupon(200, 25)).toBe(150);
});
```
</details>

<details>
<summary>Exercise 6 (Hard): Classify 4 tests into the correct architectural layer</summary>

1. Validating a Zod `InvoiceSchema` -> `domain/` (pure Vitest, `node` env).
2. Verifying `InvoiceTable` keyboard focus and ARIA roles -> `ui/` (RTL props-only + `axe-core`).
3. Testing `useInvoiceViewModel` error banner state on `FakeInvoiceApi` failure -> `model/` (`renderHook`).
4. Verifying `/invoices/new` redirects to `/invoices/:id` after submit -> Container integration (RTL + `MemoryRouter` + MSW) or Playwright E2E.
</details>

---

**Navigation:** ← Previous: — | [Module Index](./README.md) | [Next: 01 — Vitest →](./01-vitest.md)
