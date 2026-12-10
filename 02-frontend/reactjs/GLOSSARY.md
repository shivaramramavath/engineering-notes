# ReactJS Technical Glossary (`GLOSSARY.md`)

> Exhaustive index of core definitions, architectural acronyms, ecosystem APIs, and internal runtime terms in React 19.3+.

---

## A
- **Actions (React 19)**: Async functions passed directly to form or event handlers that run inside transitions, managing pending states and form resets automatically.
- **`<Activity>` (React 19.2+)**: Built-in boundary component (`<Activity mode="visible" | "hidden">`) that preserves component state and DOM elements of hidden subtrees without unmounting them, while deprioritizing updates and cleaning up effects when hidden.
- **`asChild` (Slot Pattern)**: A pattern popularized by Radix UI where a component delegates rendering and prop merging to its direct child element without injecting an extra DOM wrapper.
- **Automatic Batching**: React grouping multiple state updates into a single re-render pass to prevent intermediate flickering (expanded to promises, timeouts, and native events in React 18+).

## B
- **Boundary Lint**: Automated static analysis (via ESLint `no-restricted-imports` and `dependency-cruiser`) that enforces architectural layer rules—for example, failing CI if `ui/` imports `api/`, `state/`, `model/`, `domain/` business rules, TanStack Query, Zustand, React Hook Form, or router hooks.

## C
- **Commit Phase**: The synchronous second phase of React's rendering pipeline where DOM mutations, layout effects (`useLayoutEffect`), and passive effects (`useEffect`) are applied.
- **Compound Components**: A component design pattern where a parent component manages shared state via Context, coordinating multiple child components (e.g. `<Select>`, `<Select.Option>`).
- **Concurrent React**: The internal architecture allowing React to interrupt, pause, or abandon in-progress renders to prioritize urgent user interactions (e.g. typing or clicking).

## D
- **Dependency Inversion**: An architectural principle where high-level modules (`model/` view-models) depend on TypeScript interfaces (`ApiClient`, `Storage`, `Clock`, `Notifier`) rather than concrete implementations, enabling dependency injection and zero-network unit testing.

## F
- **Fiber**: Internal execution unit representing a component instance, holding its DOM node, memoized state, hooks linked list, and child/sibling pointers.
- **FLIP / `LayoutGroup` (Motion v15)**: First-Last-Invert-Play animation technique used by Motion's `layout` prop and `<LayoutGroup>` to smoothly animate elements between layout positions using GPU-accelerated CSS transforms without layout thrashing.
- **Flight Protocol (RSC)**: The streaming binary/JSON data format used by React Server Components to serialize virtual DOM trees and server functions over the network.
- **`forwardRef`**: Legacy higher-order component previously required to pass refs to functional components; deprecated in React 19 in favor of passing `ref` as a regular prop.

## G
- **`gcTime` (TanStack Query v5)**: Garbage-collection time (replaces v4 `cacheTime`) specifying how long unused/inactive query cache entries remain in memory before being garbage-collected.

## H
- **Hook Dispatcher**: The internal function pointer table swapped by React during render (`HooksDispatcherOnMount` vs `HooksDispatcherOnUpdate`) enforcing the Rules of Hooks.
- **Hydration**: The client-side process where React attaches event listeners and initializes state onto server-rendered HTML markup sent from the server.

## L
- **Lanes (Scheduler)**: Bitmask integers used by the React Reconciler to prioritize fiber work (e.g. `SyncLane`, `InputContinuousLane`, `DefaultLane`, `TransitionLane`).

## M
- **Micro-Frontends**: Architectural pattern decomposing a monolithic frontend application into independently deployable feature apps, often connected via Module Federation.
- **`MotionConfig` (Motion v15)**: Context provider (`import { MotionConfig } from "motion/react"`) that configures default transition physics and accessibility behavior (such as `reducedMotion="user"`) for a React subtree.

## O
- **Optimistic Updates**: Immediately updating the UI with expected mutation results before the network response completes, rolling back automatically if the request fails (powered by `useOptimistic` or TanStack Query `onMutate`).

## P
- **Presentational UI Component (`ui/` layer)**: A pure view component that receives data via props and emits user events via callbacks. It contains only JSX, styling, ARIA attributes, `motion/react` animation props, and purely visual local state—never importing `api/`, `state/`, `model/`, `domain/` business rules, TanStack Query, Zustand, RHF, or router hooks.

## Q
- **`queryOptions` (TanStack Query v5)**: Type-safe helper that co-locates `queryKey` and `queryFn` in `api/`, enabling seamless reuse across `useQuery`, `useSuspenseQuery`, `prefetchQuery`, and `getQueryData` with full TypeScript inference.

## R
- **React Compiler 1.0**: Stable build-time compiler (formerly React Forget) that performs static data-flow and mutability analysis to automatically memoize JSX, values, and callbacks, with diagnostics integrated into `eslint-plugin-react-hooks`.
- **Reconciliation**: The $O(n)$ heuristic diffing algorithm React uses to compare work-in-progress Fiber trees with current trees to determine minimal DOM mutations.
- **Render Phase**: The pure, side-effect-free first phase of React rendering where components are invoked to generate virtual DOM elements. Can be paused or restarted by React.

## S
- **StrictMode**: A development-only wrapper that intentionally double-invokes components, initial state functions, and effects to detect impure side-effects and cleanup bugs.
- **Suspense**: A boundary component allowing children to suspend rendering while asynchronous operations (promises, lazy imports, server state) resolve.

## T
- **Transition (`useTransition`, `startTransition`)**: Marking a state update as non-urgent, allowing the browser to remain responsive to higher-priority user events.

## U
- **`use` Hook (React 19)**: Built-in function (`use(Promise | Context)`) to read Promises or Context values directly in render, uniquely callable conditionally inside `if` statements or loops.
- **`useActionState` (React 19)**: Built-in hook (replaces `useFormState`) managing async action state, pending status (`isPending`), and action dispatchers.
- **`useEffectEvent` (React 19.2+)**: Built-in hook that extracts non-reactive logic from `useEffect` into a stable event function that always reads the latest props and state without triggering effect re-runs.
- **`useFormStatus` (React 19)**: Hook from `react-dom` reading parent `<form>` submission status (`pending`, `data`, `method`, `action`) without prop drilling.
- **`useOptimistic` (React 19)**: Hook for creating optimistic state representations during async transitions that automatically revert if the transition settles without committing.
- **`useShallow` (Zustand v5)**: Selector wrapper (`import { useShallow } from "zustand/react/shallow"`) required in Zustand v5 when returning new objects or arrays from selectors to prevent infinite re-render loops.
- **`useSyncExternalStore`**: Built-in hook for subscribing to non-React external stores (Zustand, browser APIs like `localStorage`, `matchMedia`, `navigator.onLine`) without encountering concurrent tearing.

## V
- **View-Model Hook (`use*ViewModel`, `model/` layer)**: A custom hook that composes `domain/` rules, `api/` queries/mutations, `state/` stores, and `react-hook-form` into a clean `{ state, actions }` or prop-bag interface for a thin container to pass into a presentational `ui/` component.
- **`<ViewTransition>` (React 19.3+)**: Built-in React component integrating the browser's View Transitions API with React Transitions and Suspense to animate DOM state changes declaratively.
- **Virtual DOM**: In-memory representation of real DOM elements used by React to compute diffs prior to committing changes to the real browser DOM.
