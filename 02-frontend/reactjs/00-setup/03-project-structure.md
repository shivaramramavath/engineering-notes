# Project Structure

- **Topic**: `00-setup`
- **React version**: React 19+ (19.3)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Strict feature-based layering (`domain/`, `api/`, `state/`, `model/`, `ui/`) enables Vite 8.4 tree-shaking, ESLint boundary enforcement, and isolated Vitest testing.

---

## 1. Concept Overview

A fresh Vite + React + TypeScript project gives you `index.html`, `src/main.tsx`, and `src/App.tsx`. While small demos dump everything into `components/`, production apps quickly become unmaintainable if business rules, `fetch` calls, Zustand stores, and JSX live in the same files.

We solve this with a **6-layer feature-based architecture**: **UI, logic, state, and data access are strictly separated.** Components in `ui/` contain **UI only** (props in, events out).

```mermaid
flowchart TD
    UI["ui/ (Presentational Components)"] --> SHARED["shared/ (ui, dom-hooks, utils)"]
    MODEL["model/ (use*ViewModel + Thin Container)"] --> STATE["state/ (Zustand / URL state)"]
    MODEL --> API["api/ (ApiClient + queryOptions)"]
    MODEL --> DOMAIN["domain/ (Pure TS + Zod)"]
    MODEL --> SHARED
    STATE --> DOMAIN
    API --> DOMAIN
```

---

## 2. Key Mechanics & Architecture

### Entry Path: `index.html` → `src/main.tsx` → `src/App.tsx`

- **`index.html`** (project root): Contains `<div id="root"></div>` and `<script type="module" src="/src/main.tsx"></script>`.
- **`src/main.tsx`**: Calls `createRoot(document.getElementById("root")!).render(<StrictMode><App /></StrictMode>)`.
- **`public/` vs `src/assets/`**: Files in `public/` are served verbatim at `/` (favicons, `robots.txt`); files in `src/assets/` are `import`ed in code so Vite hashes and optimizes them.

### Feature-Based 6-Layer Layout

```text
src/
├── shared/
│   ├── ui/            # Design-system primitives (Button, Input, Dialog) — UI only
│   ├── dom-hooks/     # Neutral browser-API hooks (useInView, useMediaQuery)
│   └── utils/         # Pure generic helpers (invariant, formatters)
└── features/
    └── <feature>/
        ├── domain/    # Pure TypeScript: types, Zod schemas, business rules (NO React)
        ├── api/       # ApiClient interface, HTTP & fake adapters, queryOptions
        ├── state/     # Client-only state: Zustand stores, URL state (nuqs)
        ├── model/     # View-model hooks (useXViewModel) + thin container components
        └── ui/        # Presentational components ONLY (props in, events out)
```

### Technical Characteristics Table

| Layer / File | Execution Phase & Architectural Rules |
| :--- | :--- |
| **`domain/`** | Pure TS; zero `react`, `react-dom`, or DOM globals. Tested in plain Vitest. |
| **`api/`** | Defines `ApiClient` interfaces, fake/MSW adapters, and TanStack Query `queryOptions`. |
| **`state/`** | Client UI/wizard state (Zustand / `nuqs`). Never duplicates server cache. |
| **`model/`** | `use*ViewModel(deps)` composes `state/` + `api/` + `domain/`; thin container wires VM to `ui/`. |
| **`ui/`** | **Render Phase** pure JSX + ARIA + `motion/react`. **Forbidden:** `api/`, `state/`, `model/`, `domain/`, `useQuery`, `zustand`, `useForm`, router hooks, `fetch`. |
| **`StrictMode`** | Dev-only wrapper in `main.tsx` that double-invokes renders and effects to catch impure code. |
| **React Compiler** | Auto-memoizes `ui/` components and `model/` hooks cleanly because side effects are isolated from render. |

---

## 3. Real-World Code Examples

### 3.1 Basic: Clean `src/main.tsx` Entry Point

```tsx
// src/main.tsx
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import { App } from "./App";
import "./index.css";

createRoot(document.getElementById("root")!).render(
  <StrictMode>
    <App />
  </StrictMode>,
);
```

### 3.2 Realistic: Complete Layered Feature (`features/counter/`)

```ts
// src/features/counter/domain/counterRules.ts — Pure TS (NO React)
export const clampStep = (step: number): number =>
  Math.min(10, Math.max(1, Math.trunc(step)));
```

```ts
// src/features/counter/api/counterApi.ts — Interface + in-memory fake
export interface CounterApiClient {
  loadInitialCount(): Promise<number>;
}

export const createFakeCounterApi = (initial = 0): CounterApiClient => ({
  async loadInitialCount() {
    return initial;
  },
});
```

```ts
// src/features/counter/state/counterStore.ts — Client state (Zustand)
import { create } from "zustand";

interface CounterState {
  count: number;
  incrementBy: (delta: number) => void;
}

export const useCounterStore = create<CounterState>((set) => ({
  count: 0,
  incrementBy: (delta) => set((s) => ({ count: s.count + delta })),
}));
```

```tsx
// src/features/counter/ui/CounterView.tsx — Pure UI (props in, events out)
interface CounterViewProps {
  count: number;
  onIncrement: () => void;
}

export function CounterView({ count, onIncrement }: CounterViewProps) {
  return (
    <section aria-label="Counter">
      <p>Count: {count}</p>
      <button type="button" onClick={onIncrement}>
        Increment
      </button>
    </section>
  );
}
```

```tsx
// src/features/counter/model/useCounterViewModel.ts + CounterContainer.tsx
import { clampStep } from "../domain/counterRules";
import { useCounterStore } from "../state/counterStore";
import { CounterView } from "../ui/CounterView";

export function useCounterViewModel(step = 1) {
  const count = useCounterStore((s) => s.count);
  const incrementBy = useCounterStore((s) => s.incrementBy);
  const safeStep = clampStep(step);

  return {
    count,
    onIncrement: () => incrementBy(safeStep),
  };
}

export function CounterContainer() {
  const vm = useCounterViewModel(1);
  return <CounterView {...vm} />;
}
```

### 3.3 Failure Mode & Fix: Fat Component Violating Layer Boundaries

```tsx
// BAD: ui/FatCounter.tsx — imports Zustand, api, and domain directly in UI
import { useCounterStore } from "../state/counterStore"; // ESLint error!
import { clampStep } from "../domain/counterRules";    // ESLint error!
```

Fix: Move store subscriptions and domain calls into `model/useCounterViewModel.ts`, and pass `{ count, onIncrement }` as plain props to `ui/CounterView.tsx`.

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Importing `useQuery`, Zustand, or `fetch` inside `ui/` | Couples presentation to transport/state; impossible to test with props alone | Move data/store calls to `model/use*ViewModel.ts` |
| Importing `react` inside `domain/` | Couples business rules to React's lifecycle | Keep `domain/` pure TypeScript |
| Putting imported images in `public/` | Skips Vite hashing, inlining, and optimization | Put imported assets in `src/assets/`; keep `public/` for static URLs |
| Deleting `tsconfig.node.json` | Breaks TypeScript checking for `vite.config.ts` | Keep `tsconfig.json` referencing both `tsconfig.app.json` and `tsconfig.node.json` |
| Leaving Vite starter `App.css` in place | Starter styles center `#root` with `max-width`, breaking app layouts | Delete starter demo CSS/SVGs immediately |
| Organizing large apps by technical folder (`components/`, `hooks/`) | Changes to one feature scatter across 5 top-level directories | Group by `features/<feature>/{domain,api,state,model,ui}` |

---

## 5. React Internals: Beneath the Abstraction

- **Root Mounting (`createRoot`)**: `createRoot` creates a FiberRootNode attached to `#root`, enabling React 19 concurrent features (transitions, Suspense, automatic batching).
- **StrictMode Double-Invocation**: In dev, `<StrictMode>` renders components twice and re-runs `useEffect` setup/cleanup once extra on mount. Because `domain/` is pure and `ui/` has no side effects, `StrictMode` verifies your architecture is resilient.

---

## 6. Performance, Bundling & React Compiler

- **Code Splitting by Feature**: Because each feature is self-contained under `features/<feature>/`, lazy-loading `model/FeatureContainer` splits the entire feature's `ui/`, `model/`, and `domain/` into its own chunk.
- **No Circular Dependencies**: Strict downward dependency direction (`model -> state/api/domain`, `ui -> shared`) eliminates circular import graphs that confuse bundlers and React Compiler.

---

## 7. Accessibility (a11y) & Usability

- Ensure `index.html` includes `<html lang="en">` and a `<meta name="viewport" content="width=device-width, initial-scale=1.0">` tag.
- Use semantic landmarks (`<main>`, `<nav>`, `<section aria-label="...">`) inside `App.tsx` and `ui/` shells so keyboard and screen-reader users can navigate regions directly.

---

## 8. Testing & Verification Patterns

Each layer has a dedicated, minimal test setup:

| Layer | Test Tooling | Setup Required |
| :--- | :--- | :--- |
| **`domain/`** | Vitest unit test | Zero React, zero DOM |
| **`model/`** | Vitest `renderHook` | Inject fake `ApiClient` |
| **`ui/`** | Vitest + `@testing-library/react` | **Props only — zero providers/stores** |

```tsx
// src/features/counter/ui/CounterView.test.tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { describe, expect, it, vi } from "vitest";
import { CounterView } from "./CounterView";

describe("CounterView", () => {
  it("renders count and calls onIncrement", async () => {
    const onIncrement = vi.fn();
    render(<CounterView count={5} onIncrement={onIncrement} />);
    expect(screen.getByText("Count: 5")).toBeInTheDocument();
    await userEvent.click(screen.getByRole("button", { name: /increment/i }));
    expect(onIncrement).toHaveBeenCalledOnce();
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `ReactDOM.render(<App />, root)` | Legacy synchronous root API |
| **React 18** | `createRoot(root).render(<App />)` | Required for concurrent rendering and automatic batching |
| **React 19 (19.3)** | `createRoot` + `onCaughtError` / `onUncaughtError` options | Use `createRoot` error hooks for centralized telemetry; see [Feature-Based Architecture](../20-frontend-architecture/00-feature-based-architecture.md) |

---

## 10. Security & Hardening

- **Validate `document.getElementById("root")`**: Guarding or asserting `#root` in `main.tsx` prevents silent mount failures.
- **Automated Boundary Enforcement**: Configure ESLint `no-restricted-imports` and `dependency-cruiser` (see [TypeScript and Linting Setup](./05-typescript-and-linting-setup.md)) so `ui/` can never accidentally import `api/` or `state/`.

---

## 11. Real-World Case Study

A growing fintech app started with flat `components/`, `hooks/`, and `services/` folders. Within six months, 90+ components imported TanStack Query and Zustand directly, making unit tests require 6 nested context providers. Migrating to `features/<feature>/{domain,api,state,model,ui}` let the team test all `ui/` components with plain props in <5 ms per test and run `domain/` pricing rules in pure Node Vitest with zero DOM overhead.

---

## 12. Interview Q&A

<details>
<summary>1. What is the difference between `public/` and `src/assets/` in a Vite React app?</summary>

Files in `public/` are copied verbatim to the root of `dist/` and referenced by absolute URL (`/logo.svg`). Files in `src/assets/` are imported in JS/TS (`import logo from "./assets/logo.svg"`), so Vite hashes filenames for cache busting and optimizes/inlines small assets.

</details>

<details>
<summary>2. Why do we separate `ui/` from `model/` in feature folders?</summary>

Separating `ui/` (pure JSX, props in, events out) from `model/` (hooks composing `state/`, `api/`, and `domain/`) makes UI components trivial to preview, reuse, and test without mocking APIs, routers, or stores.

</details>

<details>
<summary>3. What is allowed inside `domain/` and what is forbidden?</summary>

`domain/` holds pure TypeScript types, Zod schemas, calculators, and mappers. It is forbidden from importing `react`, `react-dom`, DOM globals (`window`, `document`), `api/`, `state/`, `model/`, or `ui/`.

</details>

<details>
<summary>4. Why does Vite split TypeScript config into `tsconfig.app.json` and `tsconfig.node.json`?</summary>

App code in `src/` runs in the browser (`DOM` libs, `react-jsx`), while build configs like `vite.config.ts` run in Node.js (`node` types). Splitting them prevents browser globals from leaking into Node configs and vice versa.

</details>

<details>
<summary>5. What does `<StrictMode>` in `src/main.tsx` do?</summary>

In development only, `<StrictMode>` double-invokes component renders, state initializers, and effect setup/cleanup cycles to surface impure renders and missing effect cleanups. It has zero effect in production builds.

</details>

<details>
<summary>6. Can `shared/` import from `features/`?</summary>

No. Dependency direction flows inward toward `shared/` and `domain/`. Allowing `shared/` to import `features/*` creates circular dependencies and couples design-system primitives to business features.

</details>

<details>
<summary>7. What is a "thin container" in `model/`?</summary>

A 3–5 line component in `model/` (e.g., `CounterContainer`) that calls `useCounterViewModel()` and spreads the returned state/handlers into the pure `ui/` component (`return <CounterView {...vm} />`).

</details>

<details>
<summary>8. How do you enforce layer boundaries automatically so developers don't break them?</summary>

Use ESLint `no-restricted-imports` rules in `eslint.config.js` and `dependency-cruiser` rules in CI to fail builds if `ui/` imports `api/`, `state/`, `model/`, or `domain/`.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Classify Files into the 6-Layer Structure</summary>

Map `InvoiceSchema.ts`, `useInvoiceVM.ts`, `InvoiceTable.tsx`, `invoiceApi.ts`, `filterStore.ts`, `Button.tsx` to their directories:

```text
# Solution
shared/ui/Button.tsx
features/invoices/domain/InvoiceSchema.ts
features/invoices/api/invoiceApi.ts
features/invoices/state/filterStore.ts
features/invoices/model/useInvoiceVM.ts
features/invoices/ui/InvoiceTable.tsx
```

</details>

<details>
<summary>Exercise 2 (Easy): Add `onUncaughtError` to `createRoot`</summary>

Update `src/main.tsx` to log uncaught React 19 errors to a telemetry callback:

```tsx
// Solution
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import { App } from "./App";

createRoot(document.getElementById("root")!, {
  onUncaughtError(error, errorInfo) {
    console.error("Uncaught React error:", error, errorInfo.componentStack);
  },
}).render(
  <StrictMode>
    <App />
  </StrictMode>,
);
```

</details>

<details>
<summary>Exercise 3 (Medium): Extract a Pure `domain/` Rule from a Fat Component</summary>

Extract discount calculation from JSX into `features/checkout/domain/discountRules.ts`:

```ts
// Solution: features/checkout/domain/discountRules.ts
export const applyPercentDiscount = (
  subtotalCents: number,
  percent: number,
): number => {
  const clamped = Math.min(100, Math.max(0, percent));
  return Math.round(subtotalCents * (1 - clamped / 100));
};
```

</details>

<details>
<summary>Exercise 4 (Medium): Build a Thin Container in `model/`</summary>

Write `ProfileContainer.tsx` in `model/` connecting `useProfileViewModel` to `ui/ProfileCard`:

```tsx
// Solution: features/profile/model/ProfileContainer.tsx
import { useProfileViewModel } from "./useProfileViewModel";
import { ProfileCard } from "../ui/ProfileCard";

export function ProfileContainer({ userId }: { userId: string }) {
  const vm = useProfileViewModel(userId);
  return <ProfileCard {...vm} />;
}
```

</details>

<details>
<summary>Exercise 5 (Hard): Write a Props-Only Test for `ui/CounterView.tsx`</summary>

Test `CounterView` in Vitest with zero Zustand or provider wrappers:

```tsx
// Solution
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { describe, expect, it, vi } from "vitest";
import { CounterView } from "./CounterView";

describe("CounterView", () => {
  it("displays count and triggers onIncrement", async () => {
    const spy = vi.fn();
    render(<CounterView count={10} onIncrement={spy} />);
    await userEvent.click(screen.getByRole("button", { name: /increment/i }));
    expect(screen.getByText("Count: 10")).toBeInTheDocument();
    expect(spy).toHaveBeenCalledTimes(1);
  });
});
```

</details>

<details>
<summary>Exercise 6 (Hard): Refactor a Fat Component into 3 Layers</summary>

Split a component that fetches `/api/todos`, formats remaining count, and renders JSX into `api/`, `domain/`, `model/`, and `ui/`:

```ts
// domain/todoRules.ts
export interface Todo {
  readonly id: string;
  readonly title: string;
  readonly done: boolean;
}
export const countRemaining = (todos: readonly Todo[]): number =>
  todos.filter((t) => !t.done).length;
```

```tsx
// ui/TodoSummary.tsx
interface TodoSummaryProps {
  remaining: number;
  onRefresh: () => void;
}
export function TodoSummary({ remaining, onRefresh }: TodoSummaryProps) {
  return (
    <div>
      <span>{remaining} left</span>
      <button type="button" onClick={onRefresh}>
        Refresh
      </button>
    </div>
  );
}
```

</details>

---

**Navigation:** [← Previous: Vite](./02-vite.md) | [Module Index](./README.md) | [Next: React DevTools →](./04-react-devtools.md)
