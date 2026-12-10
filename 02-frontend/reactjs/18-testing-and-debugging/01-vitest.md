# Vitest

- **Topic**: `18-testing-and-debugging`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, Testing Library 16.3
- **Bundle / compiler notes**: Vitest 5.1 shares `vite.config.ts` (Rolldown bundler, `tsconfigPaths`, React Compiler plugin) so test transforms match production builds with zero duplicate config.

---

## 1. Concept Overview

**Vitest** is the Vite-native test runner. Instead of maintaining a separate Babel or Jest pipeline, Vitest reuses your `vite.config.ts`—TypeScript 7, JSX, path aliases, CSS, and React Compiler transforms—while exposing a familiar `describe` / `it` / `expect` / `vi` API.

In a layered React architecture, Vitest powers **every fast feedback layer**:

```mermaid
flowchart LR
    Config["vite.config.ts (Vite 8 + React Compiler)"] --> NodeEnv["node env: domain/ & state/"]
    Config --> JsdomEnv["jsdom env: ui/, model/, containers"]
    Config --> BrowserEnv["Browser Mode: real layout & CSS"]
```

---

## 2. Key Mechanics & Architecture

Vitest 5.1 runs test files in isolated worker threads/processes, re-running only affected tests in watch mode via Vite's module graph.

### Setup & Configuration

```bash
npm install -D vitest jsdom @testing-library/react @testing-library/dom @testing-library/jest-dom @testing-library/user-event
```

```ts
/// <reference types="vitest/config" />
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";

export default defineConfig({
  plugins: [react()],
  test: {
    environment: "jsdom",
    globals: true,
    setupFiles: ["./src/test/setup.ts"],
    css: true,
    restoreMocks: true,
  },
});
```

```ts
// src/test/setup.ts
import "@testing-library/jest-dom/vitest";
```

### Technical Characteristics Table

| Characteristic | Details in Vitest 5.1 + React 19.3 |
| :--- | :--- |
| **Execution Phase** | Worker-isolated execution; `node` environment skips DOM initialization for `domain/` tests; `jsdom` simulates browser globals for React. |
| **Batching Semantics** | Vitest 5.1 enforces strict un-awaited async assertion checks (`await expect(...).resolves`) so dangling promises fail loudly. |
| **StrictMode Behavior** | `restoreMocks: true` resets `vi.spyOn` implementations between tests; RTL auto-cleans up DOM when `globals: true`. |
| **React Compiler Impact** | Runs the exact same `@vitejs/plugin-react` + Compiler transform configured in `vite.config.ts`. |

---

## 3. Real-World Code Examples

### Basic: `domain/` Pure Logic & `state/` Store Testing in `node`

Add `// @vitest-environment node` at the top of pure logic files to skip `jsdom` startup completely:

```ts
// @vitest-environment node
// features/filters/state/filterStore.test.ts
import { beforeEach, describe, expect, it } from "vitest";
import { useFilterStore } from "./filterStore";

describe("useFilterStore", () => {
  beforeEach(() => {
    useFilterStore.setState({ query: "", status: "all" });
  });

  it("updates query and resets status", () => {
    useFilterStore.getState().setQuery("invoice");
    expect(useFilterStore.getState().query).toBe("invoice");

    useFilterStore.getState().reset();
    expect(useFilterStore.getState()).toMatchObject({ query: "", status: "all" });
  });
});
```

```text
Output:
 ✓ features/filters/state/filterStore.test.ts (1 test) 3ms
```

### Realistic: `vi.fn()`, `vi.spyOn()`, and `vi.mock()` at Boundaries

```ts
// features/billing/ui/UpgradeButton.test.tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { expect, it, vi } from "vitest";
import { UpgradeButton } from "./UpgradeButton";

it("emits onUpgrade with selected plan", async () => {
  const user = userEvent.setup();
  const onUpgrade = vi.fn<(plan: "pro" | "team") => void>();

  render(<UpgradeButton plan="pro" onUpgrade={onUpgrade} />);
  await user.click(screen.getByRole("button", { name: /upgrade to pro/i }));

  expect(onUpgrade).toHaveBeenCalledTimes(1);
  expect(onUpgrade).toHaveBeenCalledWith("pro");
});
```

For third-party side-effect modules (e.g., analytics SDKs), hoist mocks with `vi.mock`:

```ts
import { analytics } from "@/shared/analytics";
vi.mock("@/shared/analytics", () => ({ analytics: { track: vi.fn() } }));

it("tracks checkout started", () => {
  analytics.track("checkout_started");
  expect(vi.mocked(analytics.track)).toHaveBeenCalledWith("checkout_started");
});
```

### Edge Case: Fake Timers with Debounce & System Time

```ts
import { afterEach, beforeEach, expect, it, vi } from "vitest";

function debounce<T extends (...args: string[]) => void>(fn: T, ms: number) {
  let id: ReturnType<typeof setTimeout> | undefined;
  return (...args: Parameters<T>) => {
    clearTimeout(id);
    id = setTimeout(() => fn(...args), ms);
  };
}

describe("debounce", () => {
  beforeEach(() => { vi.useFakeTimers(); });
  afterEach(() => { vi.useRealTimers(); });

  it("invokes callback once after delay", () => {
    const spy = vi.fn();
    const run = debounce(spy, 300);

    run("a");
    run("ab");
    vi.advanceTimersByTime(299);
    expect(spy).not.toHaveBeenCalled();

    vi.advanceTimersByTime(1);
    expect(spy).toHaveBeenCalledWith("ab");
  });
});
```

### Failure Mode & Fix: Un-awaited Async Assertions

```ts
// Bad: missing await — test finishes before rejection is checked
// expect(fetchUser("missing")).rejects.toThrow("Not found");

// Good: Vitest 5.1 requires awaiting .resolves / .rejects
await expect(fetchUser("missing")).rejects.toThrow("Not found");
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Using `vi.mock()` to mock your own `domain/` or `model/` modules | Hides real integration bugs between layers | Mock only external boundaries (`ApiClient` fakes, analytics SDKs) |
| Forgetting `vi.useRealTimers()` in `afterEach` | Subsequent async tests or `waitFor` hang indefinitely | Always pair `vi.useFakeTimers()` with `afterEach(() => vi.useRealTimers())` |
| Referencing top-level `const` inside `vi.mock()` factory | `vi.mock` is hoisted above `import` statements | Use `vi.hoisted(() => ...)` for shared mock variables |
| Leaving `it.only` committed in test files | Silently skips the rest of the CI suite | Enable `allowOnly: !process.env.CI` in Vitest config |
| Running pure `domain/` tests in `jsdom` | Unnecessary DOM boot overhead per file | Add `// @vitest-environment node` at top of pure TS tests |
| Missing `await` on `expect(p).resolves` / `.rejects` | False-positive green tests | Always `await` async matchers (Vitest 5.1 flags un-awaited chains) |

---

## 5. React Internals: Beneath the Abstraction

Vitest's module runner transforms ESM imports on the fly using Vite 8's Rolldown pipeline. When `vi.mock()` is present, Vitest's AST transform hoists the factory registration before any module evaluation so that even static ES imports in tested files receive the mocked bindings. When testing React 19 components in `jsdom`, `setup.ts` loads `@testing-library/jest-dom/vitest`, extending Vitest's `expect` prototype with DOM-aware matchers (`toBeInTheDocument`, `toBeDisabled`, `toHaveAccessibleName`).

---

## 6. Performance, Bundling & React Compiler

- **Per-file environment**: Marking `domain/` and `state/` tests with `// @vitest-environment node` cuts worker memory and boot time.
- **Watch mode**: `vitest` tracks the Vite module graph and re-runs only tests importing changed files.
- **Coverage**: Run `vitest run --coverage` with `@vitest/coverage-v8` for fast native V8 bytecode coverage without Babel instrumentation.

---

## 7. Accessibility (a11y) & Usability

Because `setup.ts` loads `@testing-library/jest-dom/vitest`, every test automatically gains semantic accessibility matchers: `toHaveAccessibleName()`, `toHaveAccessibleDescription()`, `toBeInvalid()`, and `toBeVisible()` (when `css: true` is enabled in `vite.config.ts`).

---

## 8. Testing & Verification Patterns

```json
{
  "scripts": {
    "test": "vitest",
    "test:run": "vitest run",
    "test:coverage": "vitest run --coverage"
  }
}
```

- **Local dev**: `npx vitest` (watch mode) or `npx vitest --ui` (visual test explorer).
- **CI**: `npx vitest run` with `allowOnly: false` so `it.only` fails CI.
- **Environment matrix**: `node` for `domain/` & `state/`, `jsdom` for `ui/` & `model/`, and [Vitest Browser Mode](./08-vitest-browser-mode.md) for layout/CSS tests.

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React / Vitest Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **Vitest 1.x / 2.x** | Vite 5/6, `poolMatchGlobs` | Replaced by `test.projects` in Vitest 3+ |
| **Vitest 3.x / 4.x** | Browser Mode graduated; workspace configs unified | Use `test.projects` for multi-env (`node` + `jsdom` + `browser`) |
| **Vitest 5.1 (Vite 8.4)** | Rolldown-powered transforms, strict un-awaited async checks | Upgrade `@vitest/coverage-v8` to 5.1; `await` all `resolves`/`rejects` |

---

## 10. Security & Hardening

- **Env isolation**: Use `vi.stubEnv("VITE_API_URL", "https://api.test")` + `vi.unstubAllEnvs()` in `afterEach` so test env overrides never leak.
- **Global stubs**: Clean up `vi.stubGlobal(...)` with `vi.unstubAllGlobals()` in `afterEach`.
- **CI safety**: Never pass real API keys in `.env.test`; use dummy credentials and MSW.

---

## 11. Real-World Case Study

A 400-test monorepo migrated from Jest + Babel to Vitest 5.1 + Vite 8.4. By sharing `vite.config.ts`, removing duplicate `babel.config.js` transforms, and tagging 140 `domain/` tests with `// @vitest-environment node`, full CI test execution dropped from 64 seconds to 7.2 seconds.

---

## 12. Interview Q&A

<details>
<summary>1. Why does Vitest run faster than Jest in Vite projects?</summary>

Vitest reuses Vite's native ESM module graph and Rolldown/esbuild transforms instead of running a separate Babel pipeline, and in watch mode it re-runs only tests affected by the edited module.
</details>

<details>
<summary>2. What is the difference between clearMocks, resetMocks, and restoreMocks?</summary>

`clearMocks` clears call history (`mock.calls`); `resetMocks` also resets custom implementations to empty functions; `restoreMocks` restores original implementations on `vi.spyOn` spies.
</details>

<details>
<summary>3. Why does vi.mock() fail if its factory references a local variable?</summary>

`vi.mock()` is hoisted to the top of the file before `import` and `const` declarations. Use `vi.hoisted(() => ...)` to declare variables accessible inside the factory.
</details>

<details>
<summary>4. When should you use // @vitest-environment node instead of jsdom?</summary>

Use `node` for pure TypeScript `domain/` logic, Zod schemas, and `state/` stores that do not touch `window` or `document`. It avoids `jsdom` initialization overhead.
</details>

<details>
<summary>5. How do fake timers interact with userEvent and waitFor?</summary>

If `vi.useFakeTimers()` is active without `shouldAdvanceTime: true`, `waitFor` and `userEvent` delays can stall. Pass `{ shouldAdvanceTime: true }` or `userEvent.setup({ advanceTimers: vi.advanceTimersByTime })`.
</details>

<details>
<summary>6. What is the difference between toBe, toEqual, and toStrictEqual?</summary>

`toBe` checks `Object.is` reference/primitive identity. `toEqual` checks deep structural equality. `toStrictEqual` also checks `undefined` properties, array sparseness, and class prototypes.
</details>

<details>
<summary>7. Why should you enable restoreMocks: true in vite.config.ts?</summary>

It prevents `vi.spyOn` mocks from leaking across tests when a test forgets to call `spy.mockRestore()`, keeping tests independent.
</details>

<details>
<summary>8. What does Vitest 5.1's strict async assertion check catch?</summary>

It catches forgotten `await` keywords on `expect(promise).resolves` or `.rejects`, which would otherwise silently pass without verifying the promise outcome.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Configure a pure node test for a domain/ formatter</summary>

```ts
// @vitest-environment node
import { expect, it } from "vitest";

const formatUsd = (cents: number) => `$${(cents / 100).toFixed(2)}`;

it("formats cents as USD", () => {
  expect(formatUsd(1250)).toBe("$12.50");
});
```
</details>

<details>
<summary>Exercise 2 (Easy): Spy on console.warn and verify cleanup with restoreMocks</summary>

```ts
import { expect, it, vi } from "vitest";

function warnDeprecated() {
  console.warn("Deprecated API");
}

it("logs a deprecation warning", () => {
  const spy = vi.spyOn(console, "warn").mockImplementation(() => {});
  warnDeprecated();
  expect(spy).toHaveBeenCalledWith("Deprecated API");
  spy.mockRestore();
});
```
</details>

<details>
<summary>Exercise 3 (Medium): Test a polling interval with fake timers</summary>

```ts
import { afterEach, beforeEach, expect, it, vi } from "vitest";

function startPoller(tick: () => void, intervalMs: number) {
  const id = setInterval(tick, intervalMs);
  return () => clearInterval(id);
}

describe("startPoller", () => {
  beforeEach(() => vi.useFakeTimers());
  afterEach(() => vi.useRealTimers());

  it("ticks every 5s and stops on cleanup", () => {
    const tick = vi.fn();
    const stop = startPoller(tick, 5000);
    vi.advanceTimersByTime(15000);
    expect(tick).toHaveBeenCalledTimes(3);
    stop();
    vi.advanceTimersByTime(10000);
    expect(tick).toHaveBeenCalledTimes(3);
  });
});
```
</details>

<details>
<summary>Exercise 4 (Medium): Use vi.hoisted with vi.mock for a third-party logger</summary>

```ts
import { expect, it, vi } from "vitest";

const { mockLog } = vi.hoisted(() => ({ mockLog: vi.fn() }));
vi.mock("./logger", () => ({ logEvent: mockLog }));

it("records analytics event", async () => {
  const { logEvent } = await import("./logger");
  logEvent("signup");
  expect(mockLog).toHaveBeenCalledWith("signup");
});
```
</details>

<details>
<summary>Exercise 5 (Hard): Stub environment variables and globals safely</summary>

```ts
import { afterEach, expect, it, vi } from "vitest";

afterEach(() => {
  vi.unstubAllEnvs();
  vi.unstubAllGlobals();
});

it("reads stubbed env and matchMedia", () => {
  vi.stubEnv("VITE_FEATURE_X", "true");
  vi.stubGlobal("matchMedia", (q: string) => ({ matches: q.includes("dark") }));
  expect(import.meta.env.VITE_FEATURE_X).toBe("true");
  expect(window.matchMedia("(prefers-color-scheme: dark)").matches).toBe(true);
});
```
</details>

<details>
<summary>Exercise 6 (Hard): Test a Zustand store in node environment with per-test reset</summary>

```ts
// @vitest-environment node
import { create } from "zustand";
import { beforeEach, expect, it } from "vitest";

const useCounterStore = create<{ count: number; inc: () => void }>((set) => ({
  count: 0,
  inc: () => set((s) => ({ count: s.count + 1 })),
}));

beforeEach(() => useCounterStore.setState({ count: 0 }));

it("increments count", () => {
  useCounterStore.getState().inc();
  expect(useCounterStore.getState().count).toBe(1);
});
```
</details>

---

**Navigation:** [← Previous: 00 — Testing Fundamentals](./00-testing-fundamentals.md) | [Module Index](./README.md) | [Next: 02 — Component Testing with RTL →](./02-component-testing-with-rtl.md)
