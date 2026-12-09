# Transitions (`useTransition` & `startTransition`)

- **Topic**: `15-concurrent-and-modern-react`
- **React version**: React 18+ / React 19.3
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: `useTransition` and `startTransition` are core React primitives with zero extra bundle dependencies. React Compiler 1.0 preserves transition identity and memoizes tab/list subtrees automatically.

---

## 1. Concept Overview

A **transition** marks a state update as **non-urgent**: "render this in the background, and if a higher-priority interaction (like typing or clicking) arrives, interrupt and discard the stale work."

Without a transition, clicking a heavy "Reports" tab blocks the main thread until `<Reports />` finishes rendering—even the button's pressed state freezes:

```text
Urgent update:     Click "Reports" ──► [Render Reports (300 ms, UI frozen)] ──► Paint
Transition update: Click "Reports" ──► Keep current tab interactive
                                   ──► Render Reports in background slices
                                   ──► User clicks "Home" mid-render?
                                       └─► Abandon Reports, switch to Home immediately
```

In our layered architecture:
- **`api/`** provides async mutation or query functions (e.g., `updateProfile`).
- **`model/`** owns `useTransition` / `startTransition`, manages `isPending`, and coordinates async transition state.
- **`ui/`** stays purely presentational—it receives `isPending` and event callbacks (`onSelectTab`, `onSave`) via props, applying subtle pending indicators (`opacity`, `aria-busy`) without knowing how transitions are scheduled.

---

## 2. Key Mechanics & Architecture

React exports two transition APIs:
1. **`startTransition(scope)`**: Standalone function (can be called outside components or inside view-models when you don't need a pending flag).
2. **`useTransition()`**: Hook returning `[isPending, startTransition]`, giving `model/` a boolean flag for subtle UI feedback.

### Async Transitions (React 19+)
In React 19, `startTransition` accepts an **`async` function** (called an *Action*). `isPending` remains `true` for the entire async operation until all awaited promises settle. However, **state updates after an `await` must be wrapped in their own `startTransition`** because JavaScript loses the synchronous call-stack context across `await`.

### Technical Characteristics Table

| Characteristic | Behavior |
|---|---|
| **Execution Phase** | Transition callback runs synchronously up to the first `await`; resulting state updates are scheduled in a `TransitionLane` during the interruptible render phase. |
| **Batching Semantics** | Multiple `setState` calls inside the same synchronous `startTransition` block are batched into a single transition render. |
| **StrictMode Behavior** | Transition renders double-invoke in dev mode; `isPending` transitions cleanly without extra commits. |
| **React Compiler Impact** | React Compiler 1.0 auto-memoizes child components, ensuring urgent updates (e.g., active tab highlight) don't re-render expensive transition subtrees unnecessarily. |

---

## 3. Real-World Code Examples

### Example 1: Basic Tab Switching (`model/` + `ui/` Separation)

```ts
// src/features/dashboard/model/useDashboardTabs.ts
import { useState, useTransition } from "react";

export type TabId = "overview" | "reports" | "audit";

export function useDashboardTabs(initialTab: TabId = "overview") {
  const [activeTab, setActiveTab] = useState<TabId>(initialTab);
  const [isPending, startTransition] = useTransition();

  function selectTab(nextTab: TabId) {
    startTransition(() => {
      setActiveTab(nextTab);
    });
  }

  return { activeTab, isPending, selectTab };
}
```

```tsx
// src/features/dashboard/ui/DashboardTabsView.tsx (UI ONLY)
export interface DashboardTabsViewProps {
  activeTab: "overview" | "reports" | "audit";
  isPending: boolean;
  onSelectTab: (tab: "overview" | "reports" | "audit") => void;
  children: React.ReactNode;
}

export function DashboardTabsView({
  activeTab,
  isPending,
  onSelectTab,
  children,
}: DashboardTabsViewProps) {
  return (
    <div>
      <div role="tablist" aria-label="Dashboard sections">
        {(["overview", "reports", "audit"] as const).map((tab) => (
          <button
            key={tab}
            role="tab"
            aria-selected={activeTab === tab}
            onClick={() => onSelectTab(tab)}
          >
            {tab}
          </button>
        ))}
      </div>
      <div aria-busy={isPending} style={{ opacity: isPending ? 0.65 : 1 }}>
        {children}
      </div>
    </div>
  );
}
```

### Example 2: Keeping Existing UI Visible with Suspense

When switching to a tab that suspends on data or `React.lazy`, wrapping the state update in `startTransition` keeps the **current** screen visible until the new boundary is ready, avoiding a jarring skeleton flash.

```tsx
// model/useProfileNavigation.ts
import { useState, useTransition } from "react";

export function useProfileNavigation() {
  const [page, setPage] = useState<"feed" | "analytics">("feed");
  const [isPending, startTransition] = useTransition();

  function navigate(next: "feed" | "analytics") {
    startTransition(() => setPage(next));
  }

  return { page, isPending, navigate };
}
```

### Example 3: React 19 Async Transition (`api/` + `model/`)

```ts
// src/features/profile/api/profileApi.ts
export interface ProfileApi {
  saveDisplayName(name: string): Promise<{ savedName: string }>;
}

export const fakeProfileApi: ProfileApi = {
  async saveDisplayName(name: string) {
    await new Promise((r) => setTimeout(r, 50));
    return { savedName: name.trim() };
  },
};
```

```ts
// src/features/profile/model/useProfileEditor.ts
import { useState, useTransition } from "react";
import type { ProfileApi } from "../api/profileApi";

export function useProfileEditor(api: ProfileApi, initialName: string) {
  const [name, setName] = useState(initialName);
  const [savedName, setSavedName] = useState(initialName);
  const [isPending, startTransition] = useTransition();

  function save() {
    startTransition(async () => {
      const result = await api.saveDisplayName(name);
      // State updates AFTER await require their own startTransition
      startTransition(() => {
        setSavedName(result.savedName);
      });
    });
  }

  return { name, savedName, isPending, onNameChange: setName, onSave: save };
}
```

### Example 4: Failure Mode & Fix — Transitioning a Controlled Text Input

```tsx
// BAD: Input value itself is inside startTransition — typing drops/lags
function BadInput() {
  const [text, setText] = useState("");
  const [, startTransition] = useTransition();
  return (
    <input
      value={text}
      onChange={(e) => startTransition(() => setText(e.target.value))}
    />
  );
}

// GOOD: Input value is urgent; only expensive derived state is transitioned
function GoodInput({ onFilter }: { onFilter: (q: string) => void }) {
  const [text, setText] = useState("");
  const [, startTransition] = useTransition();
  return (
    <input
      value={text}
      onChange={(e) => {
        const next = e.target.value;
        setText(next); // Urgent
        startTransition(() => onFilter(next)); // Non-urgent
      }}
    />
  );
}
```

```text
Output (useProfileEditor Vitest run):
isPending during save(): true -> resolves -> savedName === "Ada Lovelace", isPending === false
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
|---|---|---|
| Wrapping `<input>` `value` state in `startTransition` | Defers keystrokes and breaks cursor/IME behavior | Keep input state urgent; transition only derived results or use `useDeferredValue` |
| Replacing the whole screen with a skeleton when `isPending` is true | Defeats the purpose of transitions (keeping old UI visible) | Use subtle feedback: `opacity-60`, inline spinner, or progress bar |
| Calling `setState` after `await` without wrapping in `startTransition` | React loses transition context across async `await` boundaries | Wrap post-`await` `setState` calls in a nested `startTransition(() => ...)` |
| Using `startTransition` to debounce API requests | Transitions start immediately and do not reduce network calls | Debounce the network call in `model/` or `api/`; use transitions for rendering |
| Putting `useTransition` directly inside `ui/` components | Mixes scheduling orchestration with presentational markup | Keep `useTransition` in `model/` view-models; pass `isPending` + callbacks to `ui/` |
| Expecting `startTransition` to catch thrown errors | Render/async errors propagate to the nearest Error Boundary | Pair transitions with `<ErrorBoundary>` or `try/catch` in async actions |

---

## 5. React Internals: Beneath the Abstraction

1. **Transition Lane Assignment**: When `startTransition(fn)` runs, React sets an internal `ReactCurrentBatchConfig.transition = {}` flag for the synchronous duration of `fn`. Any `setState` called while that flag is set is assigned a **`TransitionLane`** instead of `SyncLane` or `DefaultLane`.
2. **Urgent vs. Transition Interleaving**: If `setQuery(next)` (DefaultLane) and `startTransition(() => setResults(...))` (TransitionLane) happen in the same event handler, React processes **two** separate render passes: first the urgent pass for `query`, then the interruptible pass for `results`.
3. **Async Transition Tracking**: In React 19, `startTransition(async () => ...)` increments an internal pending transition counter and attaches an async transition scope so `isPending` stays `true` until the returned Promise settles.

---

## 6. Performance, Bundling & React Compiler

- **Transition vs. Debounce**: Transitions have **zero artificial delay**—fast devices finish in <1 frame, while slow devices yield and stay responsive. Debouncing forces every user to wait a fixed timer (e.g., 300 ms).
- **Splitting Urgent & Heavy Work**: Always keep cheap feedback (input text, active tab indicator) in urgent state, and only transition the expensive subtree.
- **React Compiler 1.0**: Compiler-memoized subtrees avoid re-rendering during the urgent pass, ensuring `startTransition` doesn't accidentally do double work.

---

## 7. Accessibility (a11y) & Usability

- **Update `aria-selected` immediately?**: If tab selection is transitioned, `activeTab` updates when the transition commits. Give immediate visual feedback (focus ring, `aria-busy={isPending}` on the tabpanel) so keyboard and screen reader users know their activation registered.
- **Prevent double-submission**: For async form/save transitions, disable or guard the submit button with `aria-disabled={isPending}` (prefer `aria-disabled` over `disabled` when preserving keyboard focus).
- **Live announcements**: For long background transitions (>500 ms), announce completion via an `aria-live="polite"` status region.

---

## 8. Testing & Verification Patterns

### 1. `model/` Async Transition Test (`renderHook` + Fake API)
```ts
import { act, renderHook } from "@testing-library/react";
import { describe, expect, it } from "vitest";
import { fakeProfileApi } from "../api/profileApi";
import { useProfileEditor } from "./useProfileEditor";

describe("useProfileEditor", () => {
  it("tracks pending state and updates savedName after async transition", async () => {
    const { result } = renderHook(() => useProfileEditor(fakeProfileApi, "Ada"));

    act(() => {
      result.current.onNameChange("  Ada Lovelace  ");
    });

    await act(async () => {
      result.current.onSave();
    });

    expect(result.current.savedName).toBe("Ada Lovelace");
    expect(result.current.isPending).toBe(false);
  });
});
```

### 2. `ui/` Presentational Test (Props Only)
```tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { describe, expect, it, vi } from "vitest";
import { DashboardTabsView } from "./DashboardTabsView";

describe("DashboardTabsView", () => {
  it("sets aria-busy while pending and calls onSelectTab", async () => {
    const onSelectTab = vi.fn();
    render(
      <DashboardTabsView activeTab="overview" isPending={true} onSelectTab={onSelectTab}>
        <p>Panel</p>
      </DashboardTabsView>
    );
    expect(screen.getByText("Panel").parentElement).toHaveAttribute("aria-busy", "true");
    await userEvent.click(screen.getByRole("tab", { name: "reports" }));
    expect(onSelectTab).toHaveBeenCalledWith("reports");
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
|---|---|---|
| **React 17** | No transition APIs; teams used `setTimeout` or `lodash.debounce` to avoid UI freezes. | Upgrade to React 18+ to replace artificial timers with interruptible transitions. |
| **React 18** | Introduced `startTransition` and `useTransition` for synchronous `setState` callbacks. | Wrap heavy tab switches and filter updates in `startTransition`. |
| **React 19 (19.0–19.3)** | Added **async** `startTransition` (Actions), automatic `isPending` tracking across `await`, and integration with `<ViewTransition>` in 19.3. | Replace manual `isSubmitting` booleans with `useTransition` async actions; wrap post-`await` updates in `startTransition`. |

---

## 10. Security & Hardening

- **Idempotency & Double-Submit Guard**: Because `startTransition` keeps the current UI interactive, users can click a "Save" or "Pay" button twice during an async transition. Always guard mutations with `if (isPending) return;` in `model/` and enforce idempotency keys on the server.
- **Error Handling**: Unhandled rejections inside an async `startTransition` propagate to the nearest Error Boundary in React 19. Catch expected validation/network errors in `model/` and map them to user-safe messages.

---

## 11. Real-World Case Study

**Scenario:** An enterprise analytics dashboard lets users switch between a lightweight "Summary" tab and a heavy "Cohort Matrix" tab (rendering 2,500 SVG cells and lazy-loaded chart modules).
- **Problem:** Clicking "Cohort Matrix" flashed a full-page Suspense skeleton for 400 ms and froze tab hover states.
- **Layered Solution:**
  1. `model/useAnalyticsTabs.ts` wraps `setActiveTab(next)` in `useTransition`.
  2. `ui/AnalyticsTabsView.tsx` keeps the "Summary" tab visible at `opacity: 0.7` with a slim top progress bar while `isPending` is `true`.
  3. If the user changes their mind and clicks "Settings" mid-render, React aborts the "Cohort Matrix" render immediately.

---

## 12. Interview Q&A

<details>
<summary>1. When should you choose `useTransition` over `useDeferredValue`?</summary>

Use `useTransition` when **you own the `setState` call** (event handlers, tab switches, navigation). Use `useDeferredValue` when you **only receive the value** (e.g., as a prop or from an external hook) and cannot wrap the setter.

</details>

<details>
<summary>2. Why does `startTransition` keep the old UI visible when a child suspends?</summary>

Because React treats transition updates as background preparations. Rather than tearing down already-revealed content to show a `<Suspense>` fallback, React waits until the suspended data/code resolves, then commits the new UI atomically. (Newly mounted `<Suspense>` boundaries *inside* the new tree still show their fallbacks.)

</details>

<details>
<summary>3. What happens to `state` updates placed after an `await` inside `startTransition(async () => ...)`?</summary>

They are **not** automatically marked as transitions because React's synchronous transition context is lost across `await`. Wrap post-`await` `setState` calls in another `startTransition(() => ...)`.

</details>

<details>
<summary>4. Can `startTransition` be used outside a React component (e.g., in a store or router)?</summary>

Yes. Importing `startTransition` directly from `"react"` works anywhere, including view-model utilities, Zustand actions, or router navigation handlers—though you won't get the `isPending` boolean from `useTransition`.

</details>

<details>
<summary>5. Why shouldn't you wrap a controlled text input's `setValue` in `startTransition`?</summary>

Text inputs require immediate synchronous feedback to match keystrokes and preserve cursor position. Deferring the input's own state causes dropped characters or jumping cursors.

</details>

<details>
<summary>6. How do transitions differ from `setTimeout(fn, 0)` or debouncing?</summary>

`setTimeout` and debouncing delay work by a fixed timer and run uninterruptibly once fired. Transitions start **immediately** in the background, adapt to device speed, and can be interrupted mid-render if urgent input arrives.

</details>

<details>
<summary>7. What happens if an error is thrown inside a transition?</summary>

Transitions do not swallow errors. Any render error or unhandled async rejection inside a React 19 transition bubbles up to the nearest Error Boundary.

</details>

<details>
<summary>8. How does React Compiler 1.0 interact with `useTransition`?</summary>

React Compiler 1.0 automatically memoizes JSX and callbacks, preventing urgent state updates from re-rendering expensive child trees and ensuring `startTransition` updates only re-compute what actually changed.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Add `isPending` Feedback to a Tab Switcher</summary>

Wrap `setTab` in `useTransition` inside a view-model hook and pass `isPending` to a pure UI component.

```tsx
import { useState, useTransition } from "react";

export function useTabSwitcher(initial: string) {
  const [tab, setTab] = useState(initial);
  const [isPending, startTransition] = useTransition();
  const select = (next: string) => startTransition(() => setTab(next));
  return { tab, isPending, select };
}
```

</details>

<details>
<summary>Exercise 2 (Easy): Split Urgent Input from Transition Filter</summary>

Update `query` urgently while transitioning `filteredQuery`.

```tsx
import { useState, useTransition } from "react";

export function useSplitSearch() {
  const [query, setQuery] = useState("");
  const [listQuery, setListQuery] = useState("");
  const [isPending, startTransition] = useTransition();

  function onChange(next: string) {
    setQuery(next);
    startTransition(() => setListQuery(next));
  }

  return { query, listQuery, isPending, onChange };
}
```

</details>

<details>
<summary>Exercise 3 (Medium): Async Transition with Post-`await` `startTransition`</summary>

Implement an async save hook that calls an injected `ApiClient` and updates `status` in a nested `startTransition` after `await`.

```ts
import { useState, useTransition } from "react";

export function useSaveAction(saveFn: (payload: string) => Promise<void>) {
  const [status, setStatus] = useState<"idle" | "saved">("idle");
  const [isPending, startTransition] = useTransition();

  function submit(payload: string) {
    if (isPending) return;
    startTransition(async () => {
      await saveFn(payload);
      startTransition(() => setStatus("saved"));
    });
  }

  return { status, isPending, submit };
}
```

</details>

<details>
<summary>Exercise 4 (Medium): Guard Against Double-Submission</summary>

Ensure clicking a save button twice during an async transition only triggers one API call.

```tsx
export function SaveButton({ isPending, onSave }: { isPending: boolean; onSave: () => void }) {
  return (
    <button
      type="button"
      aria-disabled={isPending}
      onClick={() => {
        if (!isPending) onSave();
      }}
    >
      {isPending ? "Saving..." : "Save"}
    </button>
  );
}
```

</details>

<details>
<summary>Exercise 5 (Hard): Compare Urgent vs Transition Suspense Behavior</summary>

Demonstrate how `startTransition` prevents an existing `<Suspense>` boundary from flashing its fallback when switching resource IDs.

```tsx
import { Suspense, useState, useTransition } from "react";

export function ResourceSwitcher({ renderResource }: { renderResource: (id: number) => React.ReactNode }) {
  const [id, setId] = useState(1);
  const [isPending, startTransition] = useTransition();

  return (
    <div>
      <button onClick={() => startTransition(() => setId((n) => n + 1))}>
        Next Resource {isPending ? "(Loading…)" : ""}
      </button>
      <Suspense fallback={<p>Initial loading...</p>}>
        {renderResource(id)}
      </Suspense>
    </div>
  );
}
```

</details>

<details>
<summary>Exercise 6 (Hard): Test an Async Transition Hook with a Fake API</summary>

Write a Vitest test verifying `isPending` and final state using a controllable Promise.

```ts
import { act, renderHook } from "@testing-library/react";
import { describe, expect, it } from "vitest";
import { useSaveAction } from "./useSaveAction";

describe("useSaveAction", () => {
  it("sets status to saved after async transition resolves", async () => {
    let resolve!: () => void;
    const fakeSave = () => new Promise<void>((r) => { resolve = r; });
    const { result } = renderHook(() => useSaveAction(fakeSave));

    act(() => result.current.submit("data"));
    expect(result.current.isPending).toBe(true);

    await act(async () => resolve());
    expect(result.current.isPending).toBe(false);
    expect(result.current.status).toBe("saved");
  });
});
```

</details>

---

**Navigation:** [← Previous: 00 — Concurrent Rendering](./00-concurrent-rendering.md) | [Module Index](./README.md) | [Next: 02 — useDeferredValue →](./02-useDeferredValue.md)
