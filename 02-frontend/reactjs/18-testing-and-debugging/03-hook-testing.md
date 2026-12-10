# Hook Testing

- **Topic**: `18-testing-and-debugging`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, Testing Library 16.3
- **Bundle / compiler notes**: Hooks are compiled by React Compiler 1.0 just like components; `renderHook` mounts a real host component so Compiler memoization and Effect lifecycles execute identically to production.

---

## 1. Concept Overview

Custom hooks cannot be called outside a React render cycle. `@testing-library/react`'s **`renderHook`** mounts an invisible host component that calls your hook, giving you a live `result.current` reference, `rerender(props)` for argument changes, and `unmount()` for cleanup checks.

In our layered architecture, you test hooks directly in two places:
1. **`model/` view-model hooks (`useFeatureViewModel(deps)`)**: Inject an in-memory fake `ApiClient` (or `Clock`/`Storage`) and verify orchestration, loading/error states, and derived view data.
2. **`shared/dom-hooks/` reusable hooks**: Hooks like `useDebouncedValue` or `useOnlineStatus` that wrap timers, subscriptions, or browser APIs.

```mermaid
flowchart LR
    Test["Vitest + renderHook"] --> VM["model/ useProjectsViewModel(fakeApi)"]
    VM --> Fake["In-Memory FakeApiClient (implements ApiClient)"]
    Test --> DomHook["shared/dom-hooks/ useDebouncedValue"]
    DomHook --> Timers["vi.useFakeTimers() + act()"]
```

---

## 2. Key Mechanics & Architecture

### When to Test a Hook Directly vs Through UI

- **Test directly**: `model/` view-models with injected `ApiClient` fakes, or reusable `shared/dom-hooks/` with timers, event listeners, or `useSyncExternalStore`.
- **Test through UI / container**: Trivial one-off `useState` wrappers or thin wiring that has no branching logic.

### Technical Characteristics Table

| Characteristic | Details in React 19.3 + RTL 16.3 |
| :--- | :--- |
| **Execution Phase** | `renderHook` mounts a host component in `jsdom`; `result.current` updates on every committed render. |
| **Batching Semantics** | Wrap synchronous state-triggering calls and timer advances in `act(() => ...)` so React 19 flushes batched updates before assertions. |
| **StrictMode Behavior** | Passing `{ reactStrictMode: true }` to `renderHook` double-invokes effects, catching missing `removeEventListener` or `clearTimeout` cleanups. |
| **React Compiler Impact** | Compiler 1.0 memoizes returned objects/callbacks automatically when safe; test observable return values rather than `useCallback` reference stability unless stability is an explicit contract. |

---

## 3. Real-World Code Examples

### Basic: Testing a `model/` View-Model with a Fake `ApiClient`

```ts
// features/projects/api/types.ts
export interface Project { id: string; name: string }
export interface ProjectApiClient {
  list(): Promise<Project[]>;
  create(name: string): Promise<Project>;
}
```

```ts
// features/projects/model/useProjectsViewModel.ts
import { useCallback, useEffect, useState } from "react";
import type { Project, ProjectApiClient } from "../api/types";

export function useProjectsViewModel(api: ProjectApiClient) {
  const [projects, setProjects] = useState<Project[]>([]);
  const [status, setStatus] = useState<"loading" | "ready" | "error">("loading");

  useEffect(() => {
    let active = true;
    api.list()
      .then((data) => { if (active) { setProjects(data); setStatus("ready"); } })
      .catch(() => { if (active) setStatus("error"); });
    return () => { active = false; };
  }, [api]);

  const addProject = useCallback(async (name: string) => {
    const created = await api.create(name);
    setProjects((prev) => [...prev, created]);
  }, [api]);

  return { projects, status, addProject };
}
```

```tsx
// features/projects/model/useProjectsViewModel.test.ts
import { act, renderHook, waitFor } from "@testing-library/react";
import { expect, it } from "vitest";
import type { Project, ProjectApiClient } from "../api/types";
import { useProjectsViewModel } from "./useProjectsViewModel";

class FakeProjectApi implements ProjectApiClient {
  constructor(private items: Project[] = [{ id: "1", name: "Roadmap" }]) {}
  async list() { return [...this.items]; }
  async create(name: string) {
    const next = { id: String(this.items.length + 1), name };
    this.items.push(next);
    return next;
  }
}

it("loads projects and appends newly created items", async () => {
  const api = new FakeProjectApi();
  const { result } = renderHook(() => useProjectsViewModel(api));

  expect(result.current.status).toBe("loading");
  await waitFor(() => expect(result.current.status).toBe("ready"));
  expect(result.current.projects).toHaveLength(1);

  await act(async () => {
    await result.current.addProject("Launch");
  });
  expect(result.current.projects.map((p) => p.name)).toEqual(["Roadmap", "Launch"]);
});
```

```text
Output:
 ✓ features/projects/model/useProjectsViewModel.test.ts (1 test) 14ms
```

### Realistic: `rerender` & Fake Timers on a `shared/dom-hooks/` Hook

```tsx
import { act, renderHook } from "@testing-library/react";
import { afterEach, beforeEach, describe, expect, it, vi } from "vitest";
import { useEffect, useState } from "react";

function useDebouncedValue<T>(value: T, delayMs = 300) {
  const [debounced, setDebounced] = useState(value);
  useEffect(() => {
    const id = setTimeout(() => setDebounced(value), delayMs);
    return () => clearTimeout(id);
  }, [value, delayMs]);
  return debounced;
}

describe("useDebouncedValue", () => {
  beforeEach(() => vi.useFakeTimers());
  afterEach(() => vi.useRealTimers());

  it("emits the latest value only after the full delay", () => {
    const { result, rerender } = renderHook(
      ({ val }) => useDebouncedValue(val, 300),
      { initialProps: { val: "a" } },
    );

    rerender({ val: "ab" });
    rerender({ val: "abc" });
    act(() => vi.advanceTimersByTime(299));
    expect(result.current).toBe("a");

    act(() => vi.advanceTimersByTime(1));
    expect(result.current).toBe("abc");
  });
});
```

### Edge Case: Cleanup Verification with `unmount` & `wrapper` Context

```tsx
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { renderHook } from "@testing-library/react";
import { expect, it, vi } from "vitest";

function createQueryWrapper() {
  const client = new QueryClient({
    defaultOptions: { queries: { retry: false, gcTime: Infinity } },
  });
  return function Wrapper({ children }: { children: React.ReactNode }) {
    return <QueryClientProvider client={client}>{children}</QueryClientProvider>;
  };
}

it("removes window listener on unmount", () => {
  const removeSpy = vi.spyOn(window, "removeEventListener");
  const { unmount } = renderHook(() => useWindowSize(), { wrapper: createQueryWrapper() });
  unmount();
  expect(removeSpy).toHaveBeenCalledWith("resize", expect.any(Function));
});
```

### Failure Mode & Fix: Stale Destructured `result.current`

```tsx
// Bad: destructuring captures the initial snapshot before act()
// const { count, increment } = result.current;
// act(() => increment());
// expect(count).toBe(1); // FAILS: count is still 0!

// Good: always read result.current.* after act()
act(() => result.current.increment());
expect(result.current.count).toBe(1);
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Destructuring `result.current` before `act()` | Holds a stale reference to the previous render's return object | Always read `result.current.prop` after `act()` or `waitFor()` |
| Calling `useMyHook()` directly inside `it()` | Hooks throw `Invalid hook call` outside a rendering component | Always mount via `renderHook(() => useMyHook())` |
| Mocking `useQuery` or `useState` inside hook tests | Replaces React/TanStack Query behavior with fake stubs | Inject a fake `ApiClient` or use MSW with a fresh `QueryClient` |
| Sharing a `QueryClient` across tests in `wrapper` | Cached queries leak between tests | Create a new `QueryClient` inside `createQueryWrapper()` per test |
| Advancing fake timers without `act()` | Triggers state updates outside React's test batching boundary | Wrap `vi.advanceTimersByTime(...)` inside `act(() => ...)` |
| Skipping `unmount()` tests on subscription hooks | Event listeners or intervals leak silently in production | Call `unmount()` and spy on `removeEventListener` / `clearInterval` |

---

## 5. React Internals: Beneath the Abstraction

Inside React's Fiber architecture, hooks are stored as a linked list on `fiber.memoizedState`. `renderHook` creates a real Fiber node (`TestComponent`) and reads `result` from a mutable `{ current }` ref updated during the commit phase. Because `useEffect` cleanups run asynchronously after paint (or synchronously during `unmount()`), `renderHook` guarantees the exact same hook dispatcher, closure semantics, and effect ordering as production components.

---

## 6. Performance, Bundling & React Compiler

- **Fast `model/` tests**: Injecting a `FakeApiClient` avoids HTTP serialization and MSW startup for pure view-model state-machine tests, running in ~5–15 ms.
- **React Compiler 1.0**: Automatically memoizes hook return objects when dependencies are unchanged, preventing unnecessary downstream `ui/` re-renders without manual `useMemo`.

---

## 7. Accessibility (a11y) & Usability

Hooks themselves have no DOM, but `model/` view-models frequently compute accessibility state: `ariaExpanded`, `ariaLiveMessage`, `errorSummary`, or `isSubmitDisabled`. Assert on these derived accessibility fields in `renderHook` tests, and verify their DOM binding in `ui/` tests.

---

## 8. Testing & Verification Patterns

Checklist for every `model/` or `shared/dom-hooks/` test file:
1. Initial return state (`status: "loading"`, initial counts).
2. Action callbacks (`await act(async () => ...)`).
3. Argument updates via `rerender(newProps)`.
4. Async success and error paths (`waitFor`).
5. Cleanup on `unmount()` (listeners, timers, `AbortController`).

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React / RTL Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Separate `@testing-library/react-hooks` package | Deprecated; merged into `@testing-library/react` 13.1+ |
| **React 18** | `renderHook` built into `@testing-library/react` | Uninstall `@testing-library/react-hooks`; import from `@testing-library/react` |
| **React 19** | `act` exported from `react`; async Actions & `useOptimistic` | Use RTL 16.3+; `await act(async () => ...)` for async transitions |

---

## 10. Security & Hardening

- **Validate untrusted inputs in `model/`**: When a view-model receives URL search params or form values, test malformed inputs (e.g., negative page numbers, XSS strings) against `domain/` Zod schemas before calling `ApiClient`.
- **Abort in-flight requests on unmount**: Test that `unmount()` cancels pending `AbortSignal` requests so stale user data cannot overwrite state after logout.

---

## 11. Real-World Case Study

A dashboard feature had intermittent race-condition bugs when users typed rapidly in a filter bar. Extracting `useSearchViewModel(api)` into `model/` allowed engineers to write a deterministic `renderHook` test with a controllable `FakeSearchApi` (resolving request #1 *after* request #2). The test reproduced the stale-overwrite bug immediately and verified the `AbortController` fix in 12 ms.

---

## 12. Interview Q&A

<details>
<summary>1. Why was @testing-library/react-hooks merged into @testing-library/react?</summary>

React 18's `createRoot` and concurrent rendering changed how `act` and host containers work. Merging `renderHook` into `@testing-library/react` ensured a single maintained implementation compatible with React 18 and 19.
</details>

<details>
<summary>2. Why should you avoid destructuring result.current at the start of a test?</summary>

`result.current` is reassigned on every render. Destructuring `const { count } = result.current` copies the primitive value from the first render, so it will not reflect updates after `act()`.
</details>

<details>
<summary>3. When is testing a hook directly better than testing through a component?</summary>

When the hook is a `model/` view-model with complex async state/race conditions, or a reusable `shared/dom-hooks/` utility (debouncing, subscriptions, media queries) used across many features.
</details>

<details>
<summary>4. How do you test a hook that depends on TanStack Query or Context?</summary>

Pass a `wrapper` function to `renderHook(fn, { wrapper })` that provides a fresh `QueryClientProvider` (with `retry: false` and `gcTime: Infinity`) or Context value per test.
</details>

<details>
<summary>5. Why must fake timer advances be wrapped in act()?</summary>

Timer callbacks often call `setState`. Wrapping `vi.advanceTimersByTime` in `act()` tells React to flush the resulting state updates and effects before the next assertion runs.
</details>

<details>
<summary>6. How do you test that a hook cleans up event listeners or subscriptions?</summary>

Spy on `window.removeEventListener` (or the subscription's `unsubscribe`), call `unmount()` returned by `renderHook`, and assert the cleanup spy was called.
</details>

<details>
<summary>7. What is the advantage of injecting a FakeApiClient into useFeatureViewModel vs mocking fetch?</summary>

Injecting a typed `ApiClient` fake tests the view-model's orchestration in pure memory (~10 ms) with full TypeScript safety, without touching global `fetch` or HTTP serialization.
</details>

<details>
<summary>8. How does rerender() work in renderHook?</summary>

Calling `rerender(newProps)` re-renders the same mounted Fiber node with new arguments passed to your callback, allowing you to test `useEffect` dependency changes without unmounting.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Test a useToggle hook with act() and rerender()</summary>

```tsx
import { act, renderHook } from "@testing-library/react";
import { expect, it } from "vitest";
import { useCallback, useState } from "react";

function useToggle(initial = false) {
  const [on, setOn] = useState(initial);
  const toggle = useCallback(() => setOn((v) => !v), []);
  return { on, toggle };
}

it("toggles boolean state", () => {
  const { result } = renderHook(() => useToggle(false));
  expect(result.current.on).toBe(false);
  act(() => result.current.toggle());
  expect(result.current.on).toBe(true);
});
```
</details>

<details>
<summary>Exercise 2 (Easy): Test a model/ view-model error state using a failing FakeApiClient</summary>

```tsx
import { renderHook, waitFor } from "@testing-library/react";
import { expect, it } from "vitest";
import { useProjectsViewModel } from "./useProjectsViewModel";

it("sets status to error when api.list rejects", async () => {
  const failingApi = {
    list: async () => { throw new Error("500"); },
    create: async () => { throw new Error("500"); },
  };
  const { result } = renderHook(() => useProjectsViewModel(failingApi));
  await waitFor(() => expect(result.current.status).toBe("error"));
});
```
</details>

<details>
<summary>Exercise 3 (Medium): Test useOnlineStatus with window offline/online events</summary>

```tsx
import { act, renderHook } from "@testing-library/react";
import { expect, it, vi } from "vitest";
import { useSyncExternalStore } from "react";

function useOnlineStatus() {
  return useSyncExternalStore(
    (cb) => {
      window.addEventListener("online", cb);
      window.addEventListener("offline", cb);
      return () => { window.removeEventListener("online", cb); window.removeEventListener("offline", cb); };
    },
    () => navigator.onLine,
  );
}

it("reacts to offline event", () => {
  const spy = vi.spyOn(navigator, "onLine", "get").mockReturnValue(true);
  const { result } = renderHook(() => useOnlineStatus());
  expect(result.current).toBe(true);

  act(() => {
    spy.mockReturnValue(false);
    window.dispatchEvent(new Event("offline"));
  });
  expect(result.current).toBe(false);
});
```
</details>

<details>
<summary>Exercise 4 (Medium): Verify AbortController cancellation on unmount</summary>

Write a hook that passes `controller.signal` to `api.search(query, signal)` and aborts in `useEffect` cleanup; assert `signal.aborted === true` after `unmount()`.
</details>

<details>
<summary>Exercise 5 (Hard): Test race-condition ordering with deferred promises in a FakeApiClient</summary>

Create two deferred promises in `FakeSearchApi`: resolve the *second* query `"react"` before the *first* query `"re"`, and assert `result.current.results` stays `"react"`.
</details>

<details>
<summary>Exercise 6 (Hard): Test a hook wrapped in React 19 StrictMode</summary>

Pass `{ reactStrictMode: true }` to `renderHook` for a subscription hook and verify that after `mount -> cleanup -> remount`, only **one** active listener remains registered.
</details>

---

**Navigation:** [← Previous: 02 — Component Testing with RTL](./02-component-testing-with-rtl.md) | [Module Index](./README.md) | [Next: 04 — Mocking and MSW →](./04-mocking-and-msw.md)
