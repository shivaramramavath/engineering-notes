# React Hooks — Senior Interview Questions & Deep Dives

- **Topic**: `23-interview`
- **React version**: React 19.3
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: `eslint-plugin-react-hooks` v7 enforces Rules of Hooks and React Compiler 1.0 diagnostics in a single preset.

> Deep architectural exploration of Fiber hook linked lists, stale closures, `useEffectEvent`, React 19 hooks (`use`, `useActionState`, `useOptimistic`, `useFormStatus`), `<Activity>`, and layered custom hook design (`shared/dom-hooks` vs `model/`).

---

## Question 1: How does React internally store and track Hooks without argument keys? Why does call order strictly matter?

### The Core Answer
Inside a component's Fiber node, hooks are stored as a **singly linked list** on `Fiber.memoizedState`. Each hook object (`{ memoizedState, baseState, baseQueue, queue, next }`) points to the next hook via `.next`:

```text
Fiber.memoizedState
  └──▶ [Hook 1: useState] ──.next──▶ [Hook 2: useEffect] ──.next──▶ [Hook 3: useRef] ──▶ null
```

During rendering:
1. `currentlyRenderingFiber` points to the active `workInProgress` Fiber.
2. On mount (`mountWorkInProgressHook`), React appends each hook node in call order.
3. On update (`updateWorkInProgressHook`), React walks `currentHook = currentHook.next` node-by-node.

### Why Conditional Calls Crash React
If a hook is inside `if (condition)` or after an early `return`, the linked list traversal desynchronizes on the next render:
- A `useState` call might read a `useEffect` node's `memoizedState`.
- React detects a hook count/type mismatch between `current` and `workInProgress` and throws: *"Rendered fewer hooks than expected"* or *"React has detected a change in the order of Hooks"*.

---

## Question 2: What is the "Stale Closure" problem in `useEffect`, and how does `useEffectEvent` (React 19.2+) solve it?

### The Stale Closure Mechanism
JavaScript closures capture lexical bindings from the render in which they were created. An effect with `[]` captures the initial render's values forever:

```tsx
// ❌ Bug: `count` is locked at 0 inside the interval callback
function BrokenTimer() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    const id = setInterval(() => {
      console.log('Count is:', count); // Always logs 0
    }, 1000);
    return () => clearInterval(id);
  }, []);

  return <button onClick={() => setCount((c) => c + 1)}>{count}</button>;
}
```

### The Solutions
1. **State Updates**: Use functional updaters (`setCount((prev) => prev + 1)`) so you don't need `count` in the dependency array.
2. **Non-Reactive Logic in Effects (`useEffectEvent`)**: Stable since React 19.2, `useEffectEvent` extracts non-reactive reads out of an Effect so the Effect doesn't re-subscribe when those values change:

```tsx
// model/useRoomConnection.ts
import { useEffect, useEffectEvent } from 'react';

export function useRoomConnection(roomId: string, theme: 'light' | 'dark', onNotify: (msg: string) => void) {
  const onConnected = useEffectEvent(() => {
    // Reads latest `theme` and `onNotify` without reconnecting the socket!
    onNotify(`Connected to ${roomId} (${theme})`);
  });

  useEffect(() => {
    const connection = createConnection(roomId);
    connection.on('connected', () => onConnected());
    connection.connect();
    return () => connection.disconnect();
  }, [roomId]); // Only reconnects when `roomId` changes
}
```

> **Constraint**: Never pass an `EffectEvent` function to child components or store it in state—it must only be called inside `useEffect` / `useLayoutEffect` in the same hook/component.

---

## Question 3: How does React 19's `use()` API differ fundamentally from all previous hooks?

### The Core Answer
`use(resource)` is a React API (not a traditional `use*` hook) that **can be called conditionally** inside `if` blocks, loops, and after early returns:

1. **Unwraps Promises**: `const user = use(userPromise)` suspends the component until `userPromise` resolves, delegating loading UI to the nearest `<Suspense>` boundary and errors to the nearest `<ErrorBoundary>`.
2. **Reads Context Conditionally**: `use(ThemeContext)` works inside branches where `useContext(ThemeContext)` would violate Rules of Hooks.

```tsx
// model/UserDetailsContainer.tsx (thin container in model/ layer)
import { use } from 'react';
import type { User } from '../domain/user';
import { UserDetailsView } from '../ui/UserDetailsView';

interface UserDetailsContainerProps {
  userPromise: Promise<User>;
  showDetails: boolean;
}

export function UserDetailsContainer({
  userPromise,
  showDetails,
}: UserDetailsContainerProps) {
  if (!showDetails) {
    return <UserDetailsView user={null} />;
  }

  // Conditional `use()` is valid in React 19!
  const user = use(userPromise);
  return <UserDetailsView user={user} />;
}
```

> **Critical Gotcha**: Never create a new Promise *inside* render (`use(fetch('/api/user'))`) without caching it externally (e.g., via TanStack Query or a router loader). Creating a new Promise every render causes an infinite Suspense loop.

---

## Question 4: How do `useActionState`, `useFormStatus`, and `useOptimistic` work together in React 19?

### The Core Answer
- **`useActionState(fn, initialState)`** (replaces legacy `useFormState`): Wraps an async action in a Transition, returns `[state, formAction, isPending]`, and passes `(prevState, payload)` to `fn`.
- **`useFormStatus()`** (from `react-dom`): Reads `{ pending, data, method, action }` from the nearest parent `<form>` without prop drilling. Must be called in a *child* component of `<form>`, not the component rendering `<form>`.
- **`useOptimistic(passthroughState, updateFn)`**: Shows an immediate optimistic UI value while an async Transition/Action is in flight, then automatically reconciles or rolls back when the Transition settles.

```tsx
// model/useCommentThreadViewModel.ts (model/ layer)
import { useActionState, useOptimistic } from 'react';
import type { CommentApi } from '../api/commentApi';
import type { CommentItem } from '../domain/comment';

interface ActionResult {
  error: string | null;
}

export function useCommentThreadViewModel(
  comments: CommentItem[],
  api: CommentApi,
) {
  const [optimisticComments, addOptimistic] = useOptimistic(
    comments,
    (current: CommentItem[], text: string) => [
      ...current,
      { id: `temp-${Date.now()}`, text, pending: true },
    ],
  );

  const [actionState, submitAction, isPending] = useActionState<ActionResult, FormData>(
    async (_prev, formData) => {
      const text = String(formData.get('text') ?? '').trim();
      if (!text) return { error: 'Comment cannot be empty' };

      addOptimistic(text);
      try {
        await api.postComment(text);
        return { error: null };
      } catch (err) {
        return { error: err instanceof Error ? err.message : 'Failed to post' };
      }
    },
    { error: null },
  );

  return {
    comments: optimisticComments,
    error: actionState.error,
    isPending,
    submitAction,
  };
}
```

---

## Question 5: What is `<Activity>` (React 19.2+), and how does it differ from conditional rendering or CSS `display: none`?

### The Core Answer
`<Activity mode="visible" | "hidden">` lets you hide a subtree while **preserving its React state and DOM** (scroll position, uncontrolled input drafts):

- **Conditional rendering (`isOpen && <Panel />`)**: Destroys state and DOM on hide.
- **CSS `display: none`**: Keeps state, but effects/subscriptions keep running at full priority.
- **`<Activity mode="hidden">`**:
  1. Visually hides the DOM (`display: none`).
  2. **Cleans up Effects** (`useEffect` / `useLayoutEffect` cleanups run when hidden, and re-run when `"visible"`).
  3. **Deprioritizes updates**: Pre-renders hidden tabs at idle priority without blocking visible interactions.

---

## Question 6: How should custom hooks be split across `shared/dom-hooks/` and `model/`?

### Layer Boundary Rule
Not all custom hooks belong in the same layer:
- **`shared/dom-hooks/`** (allowed in `ui/`): Pure browser/DOM mechanics with zero business logic—e.g. `useMediaQuery`, `useResizeObserver`, `useInView`, `useLockBodyScroll`.
- **`model/`** (forbidden in `ui/`): View-model hooks (`useCheckoutViewModel`) that compose TanStack Query (`api/`), Zustand (`state/`), RHF, router hooks, and `domain/` rules, returning plain data + callbacks to `ui/`.

```text
ui/Component.tsx       ──▶ imports shared/dom-hooks/useInView (✅ Allowed)
ui/Component.tsx       ──▶ imports model/useCheckoutViewModel (❌ Forbidden!)
model/Container.tsx    ──▶ calls useCheckoutViewModel(deps) → renders <CheckoutView {...vm} /> (✅)
```

---

## Quick-Check Interview Traps

<details>
<summary>Trap 1: Why does `useEffect` run twice in development under `&lt;StrictMode&gt;` in React 19?</summary>

React intentionally mounts → runs effects → **runs effect cleanups** → re-runs effects in development to expose missing cleanups (e.g., unclosed WebSockets, unremoved listeners, or non-idempotent fetches without `AbortController`). Production builds run the effect once.

</details>

<details>
<summary>Trap 2: With React Compiler 1.0 enabled, when do you still need `useCallback` or `useMemo`?</summary>

Rarely—only as an escape hatch when: (1) profiling reveals a third-party library relies on strict referential stability across compiler bailout boundaries, or (2) a file opts out via `'use no memo'`. Even then, prefer fixing the mutation/rule violation so the compiler can optimize the component.

</details>

---

**Navigation:** [← Previous: React Fundamentals](./00-react-fundamentals.md) | [Module Index](./README.md) | [Next: Rendering & Internals →](./02-rendering-and-internals.md)
