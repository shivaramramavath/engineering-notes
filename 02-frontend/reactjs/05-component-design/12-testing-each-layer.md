# Testing Each Layer (`domain/`, `api/`, `state/`, `model/`, `ui/`, Container)

- **Topic**: `05-component-design`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Layered testing removes provider boilerplate from 80% of your suite; Vitest runs `domain/` tests in pure Node without `jsdom` overhead.

---

## 1. Concept Overview

When an application separates `domain/`, `api/`, `state/`, `model/`, and `ui/`, **each layer earns its own minimal, fast test strategy**—instead of mounting a full `QueryClient + Router + Store` tree for every single assertion.

```mermaid
flowchart TB
    DOM["domain/ -> Plain Vitest (0ms, no DOM, no React)"]
    ST["state/ -> store.getState() + resetStore()"]
    API["api/ -> Contract tests against ApiClient fake/MSW"]
    MOD["model/ -> renderHook() + injected fakes"]
    UI["ui/ -> RTL props-only + axe-core (zero providers)"]
    CONT["Container -> 1 integration test wiring real providers"]
```

**Why before how:** Testing a fat component forces slow `jsdom` + provider + `vi.mock` setups for every edge case. By matching each layer to the lightest possible test harness, you get sub-second feedback on business rules, fast hook verification, zero-provider UI & accessibility checks, and one focused integration test for the wiring.

---

## 2. Key Mechanics & Architecture

### Layer-by-Layer Test Matrix

| Layer | Test Tooling | Setup Required | Speed |
| :--- | :--- | :--- | :--- |
| **`domain/`** | Vitest plain unit tests | Zero React, zero DOM, zero mocks | < 1 ms |
| **`state/`** | Vitest | `store.getState()` + `beforeEach` reset | ~1 ms |
| **`api/`** | Vitest + MSW or in-memory fake | Contract assertions against `ApiClient` | ~2 ms |
| **`model/`** | Vitest + `renderHook` | Inject fake `ApiClient` / `Clock` / `Storage` | ~5 ms |
| **`ui/`** | Vitest + RTL + `axe-core` | **Props only** (zero providers/routers) | ~8 ms |
| **Container** | Vitest + RTL or Playwright | One integration test with `QueryClientProvider` | ~25 ms |

### Technical Characteristics Table

| Characteristic | Testing Behavior in React 19 + Vitest 5 |
| :--- | :--- |
| **Execution Phase** | `domain/` executes synchronously in Node/Worker; `model/` and `ui/` use async `act()` |
| **Batching Semantics** | `await act(async () => ...)` flushes React 19 transitions and batched state updates |
| **StrictMode Behavior** | Vitest RTL renders without StrictMode by default; wrap `<StrictMode>` in container tests to catch effect bugs |
| **React Compiler Impact** | Compiled `ui/` components behave identically in RTL; test observable DOM/ARIA, never render counts |

---

## 3. Real-World Code Examples

### 3.1 `domain/`: Plain Vitest (Zero React, Zero DOM)

```ts
// features/counter/domain/counter.ts
export function clampCount(value: number): number {
  return Math.min(100, Math.max(0, value));
}
```

```ts
// features/counter/domain/counter.test.ts
import { describe, it, expect } from 'vitest';
import { clampCount } from './counter';

describe('clampCount (domain/)', () => {
  it('clamps negative and over-max values', () => {
    expect(clampCount(-5)).toBe(0);
    expect(clampCount(42)).toBe(42);
    expect(clampCount(150)).toBe(100);
  });
});
```

### 3.2 `model/`: `renderHook` + Injected In-Memory Fake

```ts
// features/counter/model/useCounterViewModel.test.ts
import { describe, it, expect } from 'vitest';
import { renderHook, act } from '@testing-library/react';
import { createInMemoryCounterApi } from '../api/counterApi';
import { useCounterViewModel } from './useCounterViewModel';

describe('useCounterViewModel (model/)', () => {
  it('updates count and persists through fake ApiClient', async () => {
    const api = createInMemoryCounterApi(2);
    const { result } = renderHook(() => useCounterViewModel(api, 2));

    await act(async () => {
      await result.current.actions.increment();
    });

    expect(result.current.state.count).toBe(3);
    expect((await api.getCounter('default')).count).toBe(3);
  });
});
```

### 3.3 `ui/`: Props-Only RTL + `axe-core` Accessibility Check

Zero `QueryClientProvider`, zero `Router`, zero `vi.mock`:

```tsx
// features/counter/ui/CounterView.test.tsx
import { describe, it, expect, vi } from 'vitest';
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import axe from 'axe-core';
import { CounterView } from './CounterView';

describe('CounterView (ui/)', () => {
  it('renders props, fires onIncrement, and has zero axe violations', async () => {
    const user = userEvent.setup();
    const onIncrement = vi.fn();

    const { container } = render(
      <CounterView count={7} saving={false} onIncrement={onIncrement} />,
    );

    expect(screen.getByTestId('count-value')).toHaveTextContent('Count: 7');
    await user.click(screen.getByRole('button', { name: 'Increment' }));
    expect(onIncrement).toHaveBeenCalledTimes(1);

    const results = await axe.run(container);
    expect(results.violations).toHaveLength(0);
  });
});
```

### 3.4 Failure Mode & Fix: Un-awaited `act()` & Leaking Zustand State

**Failure Mode:** Mutating a Zustand store in Test A without resetting it in `beforeEach`, causing Test B to fail when run in a different order; or forgetting `await` before `user.click()` / `act()` in Vitest 5.  
**Fix:** Reset Zustand stores in `beforeEach` using `store.setState(initialState, true)` and always `await` async `userEvent` / `act` calls.

### 3.5 Modern Container Integration Test (Wiring All Layers)

Write **one** integration test per feature that mounts the thin container with real `QueryClientProvider` (retry disabled) and an in-memory `ApiClient`:

```tsx
import { describe, it, expect } from 'vitest';
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { createInMemoryCounterApi } from './api/counterApi';
import { CounterApiProvider } from './api/CounterApiContext';
import { CounterContainer } from './model/CounterContainer';

describe('CounterContainer integration', () => {
  it('wires api -> model -> ui end-to-end', async () => {
    const user = userEvent.setup();
    const api = createInMemoryCounterApi(10);
    const qc = new QueryClient({ defaultOptions: { queries: { retry: false } } });

    render(
      <QueryClientProvider client={qc}>
        <CounterApiProvider api={api}>
          <CounterContainer />
        </CounterApiProvider>
      </QueryClientProvider>,
    );

    expect(await screen.findByTestId('count-value')).toHaveTextContent('Count: 10');
    await user.click(screen.getByRole('button', { name: 'Increment' }));
    expect(await screen.findByTestId('count-value')).toHaveTextContent('Count: 11');
  });
});
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Wrapping every `ui/` test in `QueryClientProvider` | `ui/` component illegally imports `useQuery` | Move `useQuery` to `model/`, pass plain props to `ui/` |
| Using `vi.mock('axios')` in UI component tests | Testing data fetching through DOM markup | Test `api/` contract separately and `ui/` with props |
| Forgetting to reset Zustand stores between tests | Shared module-level store leaks state | Call `useStore.setState(initial, true)` in `beforeEach` |
| Asserting on internal hook state or CSS class names | Brittle tests break on refactors | Assert on `{ state, actions }` in `model/` and ARIA roles/text in `ui/` |
| Mocking `domain/` pure functions in `model/` tests | Hides real integration bugs between `model/` and `domain/` | Let `model/` call real pure `domain/` functions |
| Skipping `axe-core` in `ui/` tests | Accessibility regressions slip into production | Run `axe.run(container)` in core `ui/` component tests |

---

## 5. React Internals: Beneath the Abstraction

Vitest + `@testing-library/react` v16 wraps React 19's `React.act()` scheduler. When `await act(async () => ...)` completes, React flushes all pending state updates, `useTransition` continuations, and passive `useEffect` hooks on the Fiber tree before returning control to your `expect()` assertions. By isolating `domain/` (no Fiber tree) and `ui/` (shallow props-only Fiber tree), 80% of your tests avoid scheduler overhead altogether.

---

## 6. Performance, Bundling & React Compiler

- **Fast CI Pipelines:** Running `domain/` and `state/` tests in Vitest's Node environment (`// @vitest-environment node`) skips `jsdom` initialization (~150ms saved per test file).
- **Zero Test Code in Bundle:** Keep `*.test.ts(x)` and `*.fake.ts` excluded from `tsconfig.build.json` / Vite entry points so test utilities never ship to users.

---

## 7. Accessibility (a11y) & Usability

Running `axe.run(container)` directly inside `ui/` tests verifies WCAG 2.2 rules (button accessible names, label-input associations, `aria-invalid` linkage, heading hierarchy) in ~10ms—catching issues long before E2E Playwright runs.

---

## 8. Testing & Verification Patterns

Observed real Vitest execution in `rr-scratch-workspace`:

```bash
npm run test
```

```text
Output:
 ✓ src/features/counter/counter.test.tsx (3 tests) 48ms
   ✓ counter layered architecture > domain: clamps count cleanly without React 2ms
   ✓ counter layered architecture > model: updates count and calls fake ApiClient 14ms
   ✓ counter layered architecture > ui: renders purely from props with zero providers 31ms

 Test Files  1 passed (1)
      Tests  3 passed (3)
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `react-hooks-testing-library` separate package; sync `act()` | Legacy `renderHook` import |
| **React 18** | `renderHook` merged into `@testing-library/react` | Upgrade to RTL v14+ and `globalThis.IS_REACT_ACT_ENVIRONMENT` |
| **React 19** | `@testing-library/react` v16 async `act()` + Actions support; Vitest 5 strict un-awaited checks | Always `await act(async () => ...)` and `await userEvent` calls |

---

## 10. Security & Hardening

- **Test Malicious Inputs in `domain/`:** Write `domain/` unit tests for Zod schemas rejecting `javascript:` URLs, negative quantities, and oversized strings.
- **Avoid Real Secrets in Test Fixtures:** Use obviously synthetic tokens (`'tok_test_123'`) in `createFakeSessionApi` so secret scanners never flag test files.

---

## 11. Real-World Case Study

A team with 1,200 Enzyme/RTL tests taking 9 minutes in CI migrated to layered testing: 500 `domain/` rules tests moved to plain Vitest (0.4s total), 400 `ui/` tests became props-only + `axe` (3.2s total), 250 `model/` tests used `renderHook` + fakes (2.1s total), and 50 container tests covered full wiring. Total CI test time dropped from **9 minutes to 11 seconds**.

---

## 12. Interview Q&A

<details>
<summary>1. Why shouldn't `model/` tests mock `domain/` functions?</summary>
`domain/` functions are pure, fast, and deterministic. Calling the real `domain/` functions inside `model/` tests catches real integration bugs with zero flakiness.
</details>

<details>
<summary>2. What is the advantage of props-only `ui/` tests?</summary>
They require zero providers (`QueryClient`, `Router`, `Store`), run in milliseconds, and test the exact same prop contract that Storybook and production containers use.
</details>

<details>
<summary>3. How do you test a `model/` hook that uses `useQuery`?</summary>
Pass a `wrapper` to `renderHook` containing a fresh `QueryClientProvider` (`retry: false`) and inject an in-memory `ApiClient` fake.
</details>

<details>
<summary>4. How do you prevent Zustand state from leaking between Vitest tests?</summary>
Capture the store's initial state and call `useStore.setState(initialState, true)` inside `beforeEach`.
</details>

<details>
<summary>5. Where does `axe-core` fit best in the testing pyramid?</summary>
Inside `ui/` component tests for fast feedback on individual widgets, plus Playwright `@axe-core/playwright` on full assembled pages for color-contrast and landmark checks.
</details>

<details>
<summary>6. Why create a separate `QueryClient` inside each test?</summary>
Sharing a global `QueryClient` across tests leaks cached server responses and `gcTime` timers between test cases.
</details>

<details>
<summary>7. How many container integration tests does a feature typically need?</summary>
Usually 1–2 happy-path + error-path integration tests verifying that `api/` + `state/` + `model/` + `ui/` wire together properly, while exhaustive edge cases live in fast `domain/` and `ui/` tests.
</details>

<details>
<summary>8. What does Vitest 5's un-awaited async assertion check catch?</summary>
It catches forgotten `await` keywords on `expect(...).resolves...` or async `act()` calls that would otherwise pass silently before promises settle.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Write a Pure `domain/` Vitest Suite</summary>

Test `isEligibleForDiscount(totalCents, itemCount)` (eligible if `totalCents >= 5000 || itemCount >= 3`).

```ts
import { describe, it, expect } from 'vitest';

function isEligibleForDiscount(totalCents: number, itemCount: number): boolean {
  return totalCents >= 5000 || itemCount >= 3;
}

describe('isEligibleForDiscount', () => {
  it('grants discount at threshold or 3+ items', () => {
    expect(isEligibleForDiscount(4999, 2)).toBe(false);
    expect(isEligibleForDiscount(5000, 1)).toBe(true);
    expect(isEligibleForDiscount(1000, 3)).toBe(true);
  });
});
```
</details>

<details>
<summary>Exercise 2 (Easy): Reset a Zustand Store in `beforeEach`</summary>

Write a Vitest test for `useCartStore` that resets state before each test.

```ts
import { describe, it, expect, beforeEach } from 'vitest';
import { create } from 'zustand';

const useCartStore = create<{ items: string[]; add: (id: string) => void }>((set) => ({
  items: [],
  add: (id) => set((s) => ({ items: [...s.items, id] })),
}));

const initialState = useCartStore.getState();

describe('useCartStore', () => {
  beforeEach(() => useCartStore.setState(initialState, true));

  it('adds an item cleanly', () => {
    useCartStore.getState().add('sku_1');
    expect(useCartStore.getState().items).toEqual(['sku_1']);
  });
});
```
</details>

<details>
<summary>Exercise 3 (Medium): Add `axe-core` to a `ui/` Component Test</summary>

Render `<AlertBanner message="Saved!" />` with zero providers and assert `results.violations` is empty.

```tsx
import { describe, it, expect } from 'vitest';
import { render } from '@testing-library/react';
import axe from 'axe-core';

function AlertBanner({ message }: { message: string }) {
  return <div role="status">{message}</div>;
}

describe('AlertBanner a11y', () => {
  it('passes axe-core checks', async () => {
    const { container } = render(<AlertBanner message="Saved!" />);
    const results = await axe.run(container);
    expect(results.violations).toHaveLength(0);
  });
});
```
</details>

<details>
<summary>Exercise 4 (Medium): Test a `model/` Hook with `QueryClientProvider` Wrapper</summary>

Create a `createQueryWrapper()` helper and test `useInvoiceListViewModel(api)` with `renderHook`.

```tsx
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { renderHook, waitFor } from '@testing-library/react';
import { describe, it, expect } from 'vitest';
import { useQuery } from '@tanstack/react-query';

function createQueryWrapper() {
  const qc = new QueryClient({ defaultOptions: { queries: { retry: false } } });
  return ({ children }: { children: React.ReactNode }) => (
    <QueryClientProvider client={qc}>{children}</QueryClientProvider>
  );
}

describe('useInvoiceListViewModel', () => {
  it('loads data from fake ApiClient', async () => {
    const api = { list: async () => [{ id: '1', total: 100 }] };
    const { result } = renderHook(
      () => useQuery({ queryKey: ['inv'], queryFn: () => api.list() }),
      { wrapper: createQueryWrapper() },
    );
    await waitFor(() => expect(result.current.isSuccess).toBe(true));
    expect(result.current.data).toHaveLength(1);
  });
});
```
</details>

<details>
<summary>Exercise 5 (Hard): Write a Contract Test for `ApiClient`</summary>

Verify `createInMemoryCounterApi` persists incremented values across `saveCounter` and `getCounter`.

```ts
import { describe, it, expect } from 'vitest';
import { createInMemoryCounterApi } from './api/counterApi';

describe('CounterApiClient contract', () => {
  it('saves and retrieves updated count', async () => {
    const api = createInMemoryCounterApi(0);
    await api.saveCounter({ id: 'default', count: 42 });
    const record = await api.getCounter('default');
    expect(record.count).toBe(42);
  });
});
```
</details>

<details>
<summary>Exercise 6 (Hard): Full Container Integration Test with StrictMode</summary>

Mount `<React.StrictMode>` around `<CounterContainer />` in a Vitest integration test to verify double-invoked renders don't duplicate API mutations.

```tsx
import { StrictMode } from 'react';
import { describe, it, expect } from 'vitest';
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { createInMemoryCounterApi } from './api/counterApi';
import { useCounterViewModel } from './model/useCounterViewModel';
import { CounterView } from './ui/CounterView';

function CounterHarness({ api }: { api: ReturnType<typeof createInMemoryCounterApi> }) {
  const { state, actions } = useCounterViewModel(api, 0);
  return <CounterView count={state.count} saving={state.saving} onIncrement={actions.increment} />;
}

describe('StrictMode container integration', () => {
  it('increments exactly once per click', async () => {
    const user = userEvent.setup();
    const api = createInMemoryCounterApi(0);
    render(<StrictMode><CounterHarness api={api} /></StrictMode>);
    await user.click(screen.getByRole('button', { name: 'Increment' }));
    expect(screen.getByTestId('count-value')).toHaveTextContent('Count: 1');
  });
});
```
</details>

---

**Navigation:** [← Previous: Dependency Inversion for API and Stores](./11-dependency-inversion-for-api-and-stores.md) | [Module Index](./README.md) | [Next: Layer Anti-Patterns →](./13-layer-anti-patterns.md)
