# Debugging

- **Topic**: `18-testing-and-debugging`
- **React version**: React 19+ (`captureOwnerStack` in 19.1+, root error hooks in 19.0+, Performance Tracks in 19.2+)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, React Developer Tools
- **Bundle / compiler notes**: `captureOwnerStack()` is stripped in production builds (`null` in prod); React Compiler 1.0 marks auto-memoized components with a **Memo ✨** badge in React DevTools.

---

## 1. Concept Overview

Debugging is the disciplined process of turning *"it's broken"* into *"here is the exact line, state, and cause."* Tools accelerate observation, but the **scientific method** prevents thrashing:

```mermaid
flowchart LR
    R["1. Reproduce"] --> O["2. Observe"]
    O --> I["3. Isolate"]
    I --> H["4. Hypothesize"]
    H --> T["5. Test One Change"]
    T --> F["6. Fix Cause"]
    F --> G["7. Regression Test"]
```

In a layered architecture (`domain/` → `api/` → `state/` → `model/` → `ui/`), debugging becomes **backwards hop tracing**:
1. **UI (`ui/`)**: Did the presentational component receive the wrong prop?
2. **View-Model (`model/`)**: Did `use*ViewModel` compute or select the wrong value?
3. **State / Server (`state/` / `api/`)**: Is the Zustand store or TanStack Query cache stale?
4. **Domain (`domain/`)**: Did a pure rule or Zod parser reject or transform the data?

---

## 2. Key Mechanics & Architecture

### Browser & React Debugging Surface
- **Browser DevTools (Sources + Network + Elements)**: Conditional breakpoints, logpoints, pause-on-exception, blackboxing `node_modules`, and Network throttling/replay isolate timing and API bugs faster than `console.log`.
- **React DevTools**: Live props/state/hooks inspection, *"Highlight updates when components render"*, Profiler *"Record why each component rendered"*, and the **Memo ✨** badge for React Compiler 1.0.
- **React 19.1 `captureOwnerStack()`**: Returns the **Owner Stack** (which component rendered the current component) in development—invaluable inside custom error boundaries, telemetry, or design-system warnings where a normal JS call stack only shows React internals.
- **React 19 Root Error Hooks**: `createRoot(el, { onCaughtError, onUncaughtError, onRecoverableError })` centralizes error reporting with `errorInfo.componentStack`.

### Technical Characteristics Table

| Characteristic | Behavior in React 19.3 + Vite 8.4 |
| :--- | :--- |
| **Execution Phase** | `captureOwnerStack()` runs synchronously during render/error handling in development; returns `null` in production builds. |
| **Batching Semantics** | Profiler groups batched React 19 state updates and Transitions into single commit bars. |
| **StrictMode Behavior** | Double-invokes renders, effects, and initializers in dev to surface impure renders and missing cleanups immediately. |
| **React Compiler Impact** | Compiled components display **Memo ✨** in React DevTools; compiler diagnostics surface in `eslint-plugin-react-hooks` v7. |

---

## 3. Real-World Code Examples

### 1. Basic: Structured Console & `useDebugValue` in `model/`

```ts
// features/cart/model/useCartDebug.ts
import { useDebugValue } from "react";

export function useCartSummary(items: readonly { price: number; qty: number }[]) {
  const total = items.reduce((sum, item) => sum + item.price * item.qty, 0);
  useDebugValue({ count: items.length, total }, (v) => `${v.count} items ($${v.total})`);
  return { count: items.length, total };
}
```

### 2. Realistic: React 19.1 `captureOwnerStack` in a Dev Warning Helper

When a `ui/` primitive detects an invalid prop combination (e.g., an icon-only button missing `aria-label`), `captureOwnerStack()` tells you *which parent component* rendered it.

```tsx
// shared/ui/IconButton.tsx
import { captureOwnerStack, type ButtonHTMLAttributes } from "react";

interface IconButtonProps extends ButtonHTMLAttributes<HTMLButtonElement> {
  icon: React.ReactNode;
}

export function IconButton({ icon, ...props }: IconButtonProps) {
  if (import.meta.env.DEV && !props["aria-label"] && !props["aria-labelledby"]) {
    const ownerStack = captureOwnerStack();
    console.warn("IconButton requires aria-label for accessibility.", ownerStack);
  }

  return <button type="button" {...props}>{icon}</button>;
}
```

Output (in development console):
```text
IconButton requires aria-label for accessibility.
    at ToolbarActions (src/features/projects/ui/ToolbarActions.tsx:14:7)
    at ProjectsPageView (src/features/projects/ui/ProjectsPageView.tsx:22:5)
```

### 3. Edge Case: React 19 Root Error Hooks for Observability

```tsx
// app/main.tsx
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import { App } from "./App";

createRoot(document.getElementById("root")!, {
  onCaughtError(error, errorInfo) {
    reportError({ kind: "caught", error, componentStack: errorInfo.componentStack });
  },
  onUncaughtError(error, errorInfo) {
    reportError({ kind: "uncaught", error, componentStack: errorInfo.componentStack });
  },
  onRecoverableError(error, errorInfo) {
    reportError({ kind: "recoverable", error, componentStack: errorInfo.componentStack });
  },
}).render(
  <StrictMode>
    <App />
  </StrictMode>
);
```

### 4. Failure Mode & Fix: Stale Closure in Interval / Async Handler

```tsx
// BAD: `count` is captured once at mount; logs 0 forever
useEffect(() => {
  const id = setInterval(() => console.log("count:", count), 1000);
  return () => clearInterval(id);
}, []);

// GOOD: Functional update or React 19.2 `useEffectEvent` reads latest state
const onTick = useEffectEvent(() => {
  console.log("count:", count);
});

useEffect(() => {
  const id = setInterval(() => onTick(), 1000);
  return () => clearInterval(id);
}, []);
```

### 5. Modern React 19: Debugging a Test Failure with `screen.debug` & Isolation

```bash
npx vitest run -t "submits project form"
```

Output:
```text
TestingLibraryElementError: Unable to find an accessible element with the role "button" and name "Create"

Here are the accessible roles:
  button:
  Name "Saving...":
  <button disabled type="submit">Saving...</button>
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Guessing & editing five files at once | Cannot isolate which change affected the symptom. | Change one variable at a time; use `git bisect` for regressions. |
| Only using `console.log` | Misses closures, async stacks, and exact throw sites. | Use conditional breakpoints, logpoints, and *Pause on exceptions*. |
| Ignoring the first console error | Cascading errors mask the real root exception. | Always fix the earliest error in the console and read its component stack. |
| Silencing `exhaustive-deps` or TypeScript with `any` | Hides stale closures and shape mismatches. | Fix the dependency (`useEffectEvent`, functional updater) or narrow the type. |
| Debugging against cached/stale bundles | Service workers or browser cache serve old code. | Enable *Disable cache* in Network panel and test `vite build && vite preview`. |
| Logging tokens, passwords, or PII | Leaks secrets into browser consoles and error trackers. | Redact sensitive fields before logging or reporting to Sentry. |
| Fixing a bug without a regression test | The same bug silently returns in a future refactor. | Write a failing Vitest/Playwright test first, then apply the fix. |

---

## 5. React Internals: Beneath the Abstraction

- **JS Call Stack vs. React Owner Stack**: A JavaScript call stack shows *which function called which* inside `react-dom` during reconciliation. An **Owner Stack** (`captureOwnerStack()`) walks the Fiber `._debugOwner` pointers in development to show *which component's JSX created* the failing element—even across Suspense boundaries and async renders.
- **Common Fiber Error Signals**:
  - *Too many re-renders*: `setState` called unconditionally during render (`onClick={fn()}` instead of `onClick={fn}`).
  - *Rendered fewer/more hooks*: Hook call order changed between renders due to an early `return` or `if` block.
  - *Invalid hook call*: Hook invoked outside a component, conditionally, or with duplicate `react` copies in `node_modules`.

---

## 6. Performance, Bundling & React Compiler

- **Dev-Only Overhead**: `captureOwnerStack()` and React DevTools `_debugOwner` metadata are automatically stripped in production builds.
- **Profiler & Performance Tracks**: React 19.2+ exposes **Performance Tracks** in Chrome DevTools Performance recordings, showing Scheduler lanes, Transitions, and Suspense waits alongside browser frames.
- **Library DevTools**: Use **TanStack Query Devtools** for cache keys/stale states and **Redux DevTools** (via Zustand's `devtools` middleware) for client-state diffs.

---

## 7. Accessibility (a11y) & Usability

- **Role Inspection in Tests**: `logRoles(container)` from `@testing-library/react` prints every ARIA role and accessible name in the DOM, immediately revealing missing labels or broken `aria-labelledby` links.
- **Focus Debugging**: In Chrome DevTools Console, run `document.activeElement` (or create a Live Expression for it) while tabbing to spot lost focus or broken focus traps.

---

## 8. Testing & Verification Patterns

- **Passing Alone, Failing in Suite**: Indicates leaked global state—TanStack Query cache, Zustand store, MSW handlers, `localStorage`, or fake timers. Reset all of them in `afterEach` ([integration testing](./05-integration-testing.md)).
- **Debugging Vitest**: Use `npx vitest --ui` or VS Code's *JavaScript Debug Terminal* with breakpoints directly in `.tsx` files.
- **Debugging E2E**: Use Playwright's Trace Viewer (`npx playwright show-trace trace.zip`) to inspect DOM snapshots and network timing.

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `console.error` patched during StrictMode double-render; basic component stacks. | Upgrade to React 18/19 for clearer hydration diffs and root error hooks. |
| **React 18** | `onRecoverableError` added to `createRoot`; StrictMode double-mounts effects. | Fix missing effect cleanups surfaced by StrictMode instead of removing `<StrictMode>`. |
| **React 19** | `onCaughtError` / `onUncaughtError` on `createRoot` (19.0); **`captureOwnerStack()`** (19.1); Performance Tracks (19.2). | Replace custom dev stack hacks with `captureOwnerStack()`; wire root error hooks to Sentry/logging. |

---

## 10. Security & Hardening

- **Source Maps**: Upload `.map` files privately to your error-monitoring service (Sentry/Datadog) during CI rather than serving public source maps in production if proprietary source exposure is a concern.
- **Sanitized Telemetry**: Strip `Authorization` headers, cookies, and form values from breadcrumbs and `onCaughtError` payloads.

---

## 11. Real-World Case Study

Users reported intermittent *"wrong project details"* when switching tabs quickly. Tracing backwards through the layers:
1. `ui/` rendered whatever `ProjectDetailView` received—no UI bug.
2. `model/` passed `projectId` to a `useEffect` fetch without cancellation, so an older slow response overwrote the newer fast response.
3. Reproducing with Chrome DevTools **Network Throttling (Slow 3G)** confirmed out-of-order responses.
4. Fix: Migrated the fetch to `api/projectQueries.ts` (`queryOptions` keyed by `["projects", projectId]`) consumed via TanStack Query in `model/`, plus an MSW-delayed integration test to prevent regression.

---

## 12. Interview Q&A

<details>
<summary>1. What is React 19.1's `captureOwnerStack()`, and how does it differ from a standard Error stack?</summary>

A standard JavaScript `Error().stack` records the runtime call stack (which often points deep inside React's reconciler). `captureOwnerStack()` (dev-only, returns `null` in production) returns the React **Owner Stack**—the chain of components whose JSX rendered the current component—making library warnings and error logs immediately actionable.
</details>

<details>
<summary>2. How do you debug a "works in isolation, fails in the full test suite" bug?</summary>

That symptom almost always means shared mutable state leaking between tests: an unreset Zustand store, a shared `QueryClient` cache, uncleaned `localStorage`, leftover MSW handlers, or active `vi.useFakeTimers()`. Reset all stores, caches, and mocks in `afterEach`.
</details>

<details>
<summary>3. What is a stale closure in React, and how do you diagnose and fix it?</summary>

A stale closure occurs when a callback, interval, or effect captures state/props from an earlier render and never updates. Diagnose it by inspecting the closure scope in DevTools or checking `react-hooks/exhaustive-deps`. Fix it by adding missing dependencies, using a functional state updater (`setCount(c => c + 1)`), or using React 19.2's `useEffectEvent`.
</details>

<details>
<summary>4. Why does `useEffect` run twice on mount in development, and what should you do?</summary>

`<StrictMode>` intentionally mounts, runs cleanup, and remounts components in development to expose missing cleanups (unclosed WebSockets, uncancelled timers, non-idempotent subscriptions). Never remove `<StrictMode>` to hide it—fix the cleanup function.
</details>

<details>
<summary>5. How do React 19's root error hooks improve production debugging?</summary>

`createRoot` accepts `onCaughtError` (errors caught by an Error Boundary), `onUncaughtError` (errors that escaped boundaries), and `onRecoverableError` (hydration mismatches/recovered errors). Each receives `(error, errorInfo)` with `errorInfo.componentStack`, giving a single centralized place to report to Sentry.
</details>

<details>
<summary>6. How do you debug a "Maximum update depth exceeded" error?</summary>

It means `setState` is running unconditionally on every render—either directly in the component body, via an immediately invoked handler (`onClick={save()}`), or inside a `useEffect` that updates one of its own dependencies. Inspect the component stack on the error to locate the offending component.
</details>

<details>
<summary>7. When should you use conditional breakpoints or logpoints instead of `console.log`?</summary>

Inside loops, virtualized lists, or high-frequency render/drag handlers where `console.log` floods the console or requires editing and rebuilding code. Conditional breakpoints pause only when a predicate holds (e.g., `node.id === "n-42"`), and logpoints print without modifying source files.
</details>

<details>
<summary>8. How do you trace a "wrong value on screen" bug in a layered React app?</summary>

Trace backwards one layer at a time: inspect `ui/` props in React DevTools → check `model/` view-model derivation → inspect `state/` (Zustand DevTools) or `api/` cache (TanStack Query Devtools) → inspect the raw HTTP payload in the Network panel.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Add `useDebugValue` to a custom hook</summary>

Add a formatted `useDebugValue` label to `usePagination(page, pageSize)` so React DevTools displays `"Page 2 (20/page)"`.

```ts
import { useDebugValue } from "react";

export function usePagination(page: number, pageSize: number) {
  useDebugValue({ page, pageSize }, (v) => `Page ${v.page} (${v.pageSize}/page)`);
  return { offset: (page - 1) * pageSize, limit: pageSize };
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Fix an infinite re-render caused by an inline call</summary>

Fix `<button onClick={resetFilters()}>Reset</button>` so it only runs on click.

```tsx
<button type="button" onClick={resetFilters}>Reset</button>
```
</details>

<details>
<summary>Exercise 3 (Medium): Use `captureOwnerStack()` in a dev-only invariant</summary>

Write a `useDevPropWarning(condition, message)` helper that logs `message` plus `captureOwnerStack()` only in `import.meta.env.DEV`.

```ts
import { captureOwnerStack } from "react";

export function warnInvalidPropInDev(isInvalid: boolean, message: string) {
  if (import.meta.env.DEV && isInvalid) {
    console.warn(message, captureOwnerStack() ?? "");
  }
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Wire React 19 root error hooks</summary>

Configure `createRoot` with `onCaughtError` and `onUncaughtError` forwarding `error.message` and `errorInfo.componentStack` to a `Notifier` / telemetry function.

```tsx
createRoot(rootEl, {
  onCaughtError: (err, info) => telemetry.capture(err, info.componentStack),
  onUncaughtError: (err, info) => telemetry.captureFatal(err, info.componentStack),
}).render(<App />);
```
</details>

<details>
<summary>Exercise 5 (Hard): Fix a race condition with `AbortController`</summary>

Update a search effect so rapid typing cancels the previous in-flight `fetch` and never commits stale results.

```tsx
useEffect(() => {
  const controller = new AbortController();
  fetch(`/api/search?q=${encodeURIComponent(query)}`, { signal: controller.signal })
    .then((r) => r.json())
    .then(setResults)
    .catch((err) => {
      if (err.name !== "AbortError") setError(err);
    });
  return () => controller.abort();
}, [query]);
```
</details>

<details>
<summary>Exercise 6 (Hard): Write a regression test before fixing a stale-index key bug</summary>

Write a Vitest + RTL test that renders two items, deletes the first, and asserts the second item's uncontrolled input keeps its value (failing with `key={index}`, passing with `key={item.id}`).

```tsx
test("preserves item input state when earlier row is deleted", async () => {
  const user = userEvent.setup();
  render(<EditableList initialItems={[{ id: "a", label: "First" }, { id: "b", label: "Second" }]} />);
  await user.type(screen.getAllByRole("textbox")[1], " kept");
  await user.click(screen.getAllByRole("button", { name: /delete/i })[0]);
  expect(screen.getByRole("textbox")).toHaveValue(" kept");
});
```
</details>

---

**Navigation:** [← Previous: 06 — E2E Testing with Playwright](./06-e2e-testing-playwright.md) | [Module Index](./README.md) | [Next: 08 — Vitest Browser Mode →](./08-vitest-browser-mode.md)
