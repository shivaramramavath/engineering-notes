# React DevTools

- **Topic**: `00-setup`
- **React version**: React 19+ (19.1 `captureOwnerStack`, 19.2 Performance Tracks, 19.3)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: DevTools shows `Memo ✨` badges on components auto-memoized by React Compiler 1.0; `captureOwnerStack()` is dev-only and tree-shaken in production builds.

---

## 1. Concept Overview

The browser's built-in Elements panel shows raw DOM nodes (`<div>`, `<button>`), not React's component hierarchy, hook state, or render causes. **React Developer Tools** bridges that gap with two dedicated tabs—**Components** and **Profiler**—while React 19.1+ adds `captureOwnerStack()` and React 19.2+ adds **Performance Tracks** in browser DevTools timelines.

```mermaid
flowchart LR
    A["Running React 19 Dev App"] --> B["Components Tab (Props, Hooks, Owner Stack, Memo ✨)"]
    A --> C["Profiler Tab (Flamegraph, Ranked, Why Rendered)"]
    A --> D["captureOwnerStack() + 19.2 Performance Tracks"]
```

In a layered architecture (`model/` containers + `ui/` presentational components), DevTools lets you immediately distinguish whether a re-render originated in a `model/` view-model hook (state/query change) or cascaded needlessly into `ui/` leaf components.

---

## 2. Key Mechanics & Architecture

### Installing & Activating

- Install **React Developer Tools** for Chrome, Edge, or Firefox (or `react-devtools` standalone for React Native / custom hosts).
- Open your Vite dev server (`npm run dev`), open browser DevTools, and reload the page so the **Components** and **Profiler** tabs attach.
- The extension icon turns bright on development builds and muted on production builds.

### Components Tab Capabilities

1. **Props & Hooks Inspection**: Inspect exact props passed to `ui/` components and hook values (`State`, `Ref`, `Context`, `Effect`, `Memo`) inside `model/` containers.
2. **Live Editing**: Double-click props or state values to test edge cases (e.g., `count = 0`, empty lists, long strings) without editing source files.
3. **Rendered By (Owner Stack) & Source Jump**: Trace which parent container rendered a `ui/` component and jump directly to the source line via Vite source maps.
4. **React Compiler `Memo ✨` Badge**: Components and hooks automatically memoized by React Compiler 1.0 display a `Memo ✨` badge in the component tree.
5. **Console Inspection (`$r`)**: Right-click any component (or select it) and inspect `$r` in the browser console.

### Profiler Tab & React 19.1–19.2 Diagnostics

- **Highlight Updates**: Settings → *Highlight updates when components render* flashes components on screen whenever they re-render.
- **Why Did This Render?**: Enable *Record why each component rendered while profiling* in Profiler settings to see whether props, hooks, or a parent caused the render.
- **`captureOwnerStack()` (React 19.1+)**: Returns the current React component owner stack string during development—ideal inside `ErrorBoundary` or `createRoot` error handlers (`onCaughtError` / `onUncaughtError`) to log *which* component rendered the failing tree.
- **Performance Tracks (React 19.2+)**: Emits custom React scheduler and component render tracks directly inside Chrome DevTools' Performance panel.

### Technical Characteristics Table

| Dimension | React DevTools & Diagnostics Behavior |
| :--- | :--- |
| **Execution Phase** | Inspects committed Fiber trees; Profiler hooks into React's **Commit Phase** (`onRender` timings). |
| **Batching Semantics** | Profiler groups batched state updates from a single event/async tick into one **Commit** bar. |
| **StrictMode Behavior** | In dev, `<StrictMode>` renders twice; DevTools dims or labels the second dev-only render in React 19. |
| **React Compiler Impact** | Auto-memoized components show `Memo ✨` in Components tab and skip parent-cascaded renders in Profiler. |

---

## 3. Real-World Code Examples

### 3.1 Basic: Using `<Profiler>` Programmatically in `model/` or App Shell

```tsx
import { Profiler, type ProfilerOnRenderCallback } from "react";

const handleRender: ProfilerOnRenderCallback = (
  id,
  phase,
  actualDuration,
  baseDuration,
) => {
  if (import.meta.env.DEV) {
    console.debug(`[Profiler:${id}] ${phase} actual=${actualDuration.toFixed(2)}ms base=${baseDuration.toFixed(2)}ms`);
  }
};

export function ProfiledSection({ children }: { children: React.ReactNode }) {
  return (
    <Profiler id="OrdersTable" onRender={handleRender}>
      {children}
    </Profiler>
  );
}
```

### 3.2 Realistic (React 19.1+): `captureOwnerStack` in `main.tsx` Error Logging

```tsx
// src/main.tsx
import { StrictMode, captureOwnerStack } from "react";
import { createRoot } from "react-dom/client";
import { App } from "./App";

createRoot(document.getElementById("root")!, {
  onCaughtError(error, errorInfo) {
    const ownerStack = import.meta.env.DEV ? captureOwnerStack() : null;
    console.error("Caught by ErrorBoundary:", error, {
      componentStack: errorInfo.componentStack,
      ownerStack,
    });
  },
}).render(
  <StrictMode>
    <App />
  </StrictMode>,
);
```

### 3.3 Edge Case: Filtering Library Noise in DevTools

In **Components → Settings → Components Filters**, add hide rules for host nodes or wrapper libraries (e.g., `motion`, Radix primitives) so your tree focuses on `model/` containers and `ui/` components.

### 3.4 Failure Mode & Fix: Trusting Dev-Mode Profiler Timings

```text
# Failure: Measuring 18ms in dev Profiler and optimizing prematurely.
# Dev mode includes StrictMode double-renders, DevTools hook overhead, and unminified checks.
# Fix: Use dev Profiler for RELATIVE comparison (e.g. 500 rows rendering vs 10),
# then verify absolute timings on `npm run build && npm run preview` (or profiling build).
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Profiling in dev mode and trusting absolute milliseconds | Dev builds include `StrictMode` double-renders and dev-only invariant checks | Compare relative render counts in dev; measure real timings in production/profiling builds |
| Profiling without enabling "Why did this render?" | You see slow bars without knowing if props, hooks, or parent triggered them | Enable *Record why each component rendered* in Profiler settings |
| Inspecting the DOM Elements tab to debug props/state | DOM nodes do not expose React props, hooks, or Fiber ownership | Use React DevTools **Components** tab and target picker |
| Calling `captureOwnerStack()` expecting it in production | `captureOwnerStack` returns `null` in production builds for bundle/perf reasons | Guard with `import.meta.env.DEV` or use `errorInfo.componentStack` in prod |
| Anonymous arrow functions (`export default () => ...`) | Show up as `<Anonymous>` in DevTools and `captureOwnerStack` | Always use named function declarations (`export function OrderRow()`) |
| Putting `<Profiler>` inside every `ui/` leaf component | Pollutes pure presentational `ui/` with telemetry concerns | Wrap feature boundaries in `app/` or `model/` containers only |

---

## 5. React Internals: Beneath the Abstraction

- **Global Hook (`__REACT_DEVTOOLS_GLOBAL_HOOK__`)**: When a page loads, React DevTools injects a global hook before React mounts. `react-dom` registers its FiberRoots with this hook, allowing DevTools to walk the `current` Fiber tree (`child`, `sibling`, `return` pointers) without modifying your app code.
- **Owner Stack vs Component Stack**: `componentStack` traces the parent-child Fiber tree (`App > Layout > Card > Button`), while `captureOwnerStack()` traces **who created the JSX element** (which is crucial when `children` are passed through layout wrappers).

---

## 6. Performance, Bundling & React Compiler

- **Verifying React Compiler 1.0**: Open the Components tab after enabling `babel-plugin-react-compiler`. Components optimized by the compiler show a `Memo ✨` badge. If a component is missing the badge, check ESLint's `eslint-plugin-react-hooks` Compiler diagnostics for a rule-of-React violation (e.g., mutating a prop or reading `ref.current` during render).
- **Zero Production Cost**: DevTools inspection hooks are stripped or dormant in production builds unless you explicitly use the `react-dom/profiling` entry point.

---

## 7. Accessibility (a11y) & Usability

- Use the DevTools **Target Picker** (top-left of Components tab) to click an interactive element on screen, verify its `ui/` component props (`aria-expanded`, `aria-label`, `disabled`), and live-toggle states like `isOpen` or `error` to inspect focus rings and screen-reader attributes.

---

## 8. Testing & Verification Patterns

While DevTools is interactive, you can assert render counts and owner-stack error handling deterministically in Vitest:

```tsx
import { Profiler } from "react";
import { render } from "@testing-library/react";
import { describe, expect, it, vi } from "vitest";

function PureLabel({ text }: { text: string }) {
  return <span>{text}</span>;
}

describe("Profiler verification", () => {
  it("records mount phase on initial render", () => {
    const onRender = vi.fn();
    render(
      <Profiler id="PureLabel" onRender={onRender}>
        <PureLabel text="Ready" />
      </Profiler>,
    );
    expect(onRender).toHaveBeenCalledTimes(1);
    expect(onRender.mock.calls[0][1]).toBe("mount");
  });
});
```

See [Profiling and Measuring](../14-performance/00-profiling-and-measuring.md) and [Debugging](../18-testing-and-debugging/07-debugging.md) for deeper workflows.

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Components + Profiler tabs | Legacy string/context inspection |
| **React 18** | Concurrent Transitions & Suspense timeline | Profiler tracks lane-based concurrent commits |
| **React 19 (19.1–19.3)** | `captureOwnerStack` (19.1), Performance Tracks (19.2), `Memo ✨` Compiler badge | Replace custom dev stack hacks with `captureOwnerStack()`; use Chrome Performance Tracks |

---

## 10. Security & Hardening

- **Disable DevTools in Sensitive Production Environments**: Never ship source maps publicly if proprietary client logic must stay private (or restrict source map access to internal error trackers).
- **Do Not Log Sensitive Props**: When forwarding `onCaughtError` + `captureOwnerStack()` to telemetry, scrub PII/tokens before sending payloads to external logging services.

---

## 11. Real-World Case Study

A team noticed sluggish typing in a 200-row data grid. Enabling **Highlight Updates** in React DevTools showed all 200 `<GridRow>` `ui/` components flashing on every keystroke in a filter input. Checking the **Profiler ("Why did this render?")** revealed the `model/` container was creating a new `onSelect` callback and `filters` object each render, and one `<GridRow>` lacked the `Memo ✨` badge because it mutated a local array during render. Fixing the mutation allowed React Compiler 1.0 to memoize `<GridRow>`, dropping commit duration by >80%.

---

## 12. Interview Q&A

<details>
<summary>1. What are the two main tabs added by React DevTools, and what does each do?</summary>

**Components** inspects and live-edits the React component tree, props, hooks, and owner chain. **Profiler** records commits, flamegraphs, ranked render durations, and why each component rendered.

</details>

<details>
<summary>2. What does the `Memo ✨` badge in React DevTools indicate?</summary>

It indicates that React Compiler 1.0 successfully analyzed and auto-memoized that component (or hook) at build time.

</details>

<details>
<summary>3. Why should you not trust absolute millisecond timings from a dev-mode Profiler recording?</summary>

Development builds run extra invariant checks, `StrictMode` double-invocations, and DevTools instrumentation, inflating render times. Use dev Profiler for relative comparisons and verify absolute timings on a production/profiling build.

</details>

<details>
<summary>4. What is `captureOwnerStack()` introduced in React 19.1?</summary>

It is a development-only API (`import { captureOwnerStack } from "react"`) that returns the component owner stack string for the currently rendering or throwing element, useful in `ErrorBoundary` and `createRoot` error handlers.

</details>

<details>
<summary>5. What is the difference between a component stack and an owner stack?</summary>

A component stack shows the rendered parent-child tree (`Layout > Card > Button`), whereas an owner stack shows which component actually created the JSX element (helpful when `children` are passed through layout wrappers).

</details>

<details>
<summary>6. Why do components sometimes appear as `<Anonymous>` in DevTools?</summary>

Exporting an unnamed arrow function (`export default () => <div />`) gives React no `name` property to display. Named function declarations (`export function UserCard()`) always display cleanly.

</details>

<details>
<summary>7. How do you find out *why* a component re-rendered in React DevTools?</summary>

Open Profiler settings and enable **Record why each component rendered while profiling**, then record an interaction and click any bar in the flamegraph.

</details>

<details>
<summary>8. How do React 19.2 Performance Tracks help with debugging?</summary>

They integrate React's internal scheduler, transitions, and component render phases directly into the browser's native Performance timeline alongside network, layout, and paint events.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Name an Anonymous Component for DevTools</summary>

Fix this component so it appears as `StatusBadge` in React DevTools:

```tsx
// Solution
export function StatusBadge({ label }: { label: string }) {
  return <span>{label}</span>;
}
```

</details>

<details>
<summary>Exercise 2 (Easy): Add a Dev-Only `<Profiler>` Wrapper</summary>

Wrap `<DashboardView />` in `<Profiler id="Dashboard" onRender={...}>` that logs only in `import.meta.env.DEV`:

```tsx
// Solution
import { Profiler } from "react";

export function ProfiledDashboard({ children }: { children: React.ReactNode }) {
  return (
    <Profiler
      id="Dashboard"
      onRender={(id, phase, actualDuration) => {
        if (import.meta.env.DEV) {
          console.log(`${id} (${phase}): ${actualDuration.toFixed(1)}ms`);
        }
      }}
    >
      {children}
    </Profiler>
  );
}
```

</details>

<details>
<summary>Exercise 3 (Medium): Log `captureOwnerStack()` in `createRoot`</summary>

Add `onUncaughtError` to `createRoot` using React 19.1 `captureOwnerStack()`:

```tsx
// Solution
import { StrictMode, captureOwnerStack } from "react";
import { createRoot } from "react-dom/client";
import { App } from "./App";

createRoot(document.getElementById("root")!, {
  onUncaughtError(error, info) {
    console.error("Uncaught:", error, {
      componentStack: info.componentStack,
      ownerStack: import.meta.env.DEV ? captureOwnerStack() : null,
    });
  },
}).render(
  <StrictMode>
    <App />
  </StrictMode>,
);
```

</details>

<details>
<summary>Exercise 4 (Medium): Diagnose a Missing `Memo ✨` Badge</summary>

Why does React Compiler skip memoizing this component, and how do you fix it?

```tsx
// Before (mutates prop array during render)
function BadTags({ tags }: { tags: string[] }) {
  tags.sort();
  return <div>{tags.join(", ")}</div>;
}

// Solution: copy before sorting
function GoodTags({ tags }: { tags: readonly string[] }) {
  const sorted = tags.toSorted();
  return <div>{sorted.join(", ")}</div>;
}
```

</details>

<details>
<summary>Exercise 5 (Hard): Write a Vitest Assertion Using `<Profiler>`</summary>

Verify that updating an unrelated parent state does not re-render a memoized child:

```tsx
// Solution
import { Profiler, memo, useState } from "react";
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { describe, expect, it, vi } from "vitest";

const Child = memo(function Child({ label }: { label: string }) {
  return <span>{label}</span>;
});

function Parent({ onChildRender }: { onChildRender: () => void }) {
  const [count, setCount] = useState(0);
  return (
    <div>
      <button type="button" onClick={() => setCount((c) => c + 1)}>
        Count: {count}
      </button>
      <Profiler id="Child" onRender={onChildRender}>
        <Child label="Static" />
      </Profiler>
    </div>
  );
}

describe("Child render isolation", () => {
  it("does not re-render Child when Parent count changes", async () => {
    const spy = vi.fn();
    render(<Parent onChildRender={spy} />);
    await userEvent.click(screen.getByRole("button"));
    expect(spy).toHaveBeenCalledTimes(1); // mount only
  });
});
```

</details>

<details>
<summary>Exercise 6 (Hard): Redact PII in `onCaughtError` Telemetry</summary>

Write a helper that formats an error report with `captureOwnerStack()` while stripping email addresses from the error message:

```ts
// Solution
export function formatSafeErrorReport(
  error: unknown,
  componentStack?: string | null,
  ownerStack?: string | null,
) {
  const rawMessage = error instanceof Error ? error.message : String(error);
  const redactedMessage = rawMessage.replace(
    /[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}/g,
    "[REDACTED_EMAIL]",
  );
  return { message: redactedMessage, componentStack, ownerStack };
}
```

</details>

---

**Navigation:** [← Previous: Project Structure](./03-project-structure.md) | [Module Index](./README.md) | [Next: TypeScript and Linting Setup →](./05-typescript-and-linting-setup.md)
