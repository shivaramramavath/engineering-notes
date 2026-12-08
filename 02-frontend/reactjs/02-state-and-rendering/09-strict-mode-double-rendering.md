# StrictMode Double-Rendering Explained

- **Topic**: `02-state-and-rendering`
- **React version**: React 19.3+ (StrictMode double-render + effect remount stress test)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: `<StrictMode>` checks are strictly development-only (`__DEV__`) and are completely stripped by Vite/Rolldown dead-code elimination in production builds.

---

## 1. Concept Overview

A common question from developers using React 18 and 19 is:
> *"Why does my `console.log()` run twice, and why does my `useEffect` fire two times on mount in development?"*

This is intentional behavior from **`<StrictMode>`**. In development mode, React deliberately double-invokes component render bodies, state initializers, reducers, and `useEffect` mount/cleanup cycles to verify two core invariants:
1. **Render Purity**: Calling a component twice with the same props and state must yield identical output without mutating external variables.
2. **Effect Cleanup Resilience**: In modern React (Fast Refresh, `<Activity mode="hidden">`, offscreen tabs), React hides and restores subtrees without destroying state. StrictMode runs `Mount -> Cleanup -> Remount` immediately on mount so missing cleanups (leaked listeners, unclosed sockets, un-aborted fetches) fail loudly in dev.

```text
Production:
  [Render] ──> [Commit] ──> [Effect Setup]

Development (<StrictMode>):
  [Render 1 (discarded)] ──> [Render 2] ──> [Commit]
  ──> [Effect Setup] ──> [Effect Cleanup] ──> [Effect Setup]
```

In our layered architecture (`domain/` → `api/` → `state/` → `model/` → `ui/`):
- **Pure `domain/` & `ui/`** functions pass double-rendering effortlessly because they have zero side effects.
- **External sync in `model/` & `api/`** passes StrictMode when every `useEffect` returns a symmetric cleanup (`controller.abort()`, `connection.disconnect()`).

---

## 2. Key Mechanics & Architecture

### What StrictMode Double-Invokes in Development

| Area | Double-Invoked in Dev? | Purpose |
| :--- | :--- | :--- |
| **Component Function Body** | **Yes** | Catches mutations to external variables during Render |
| **`useState(() => init)`** | **Yes** | Catches side effects inside lazy state initializers |
| **`useReducer(reducer)`** | **Yes** | Verifies reducer transitions are pure and non-mutating |
| **`useMemo(() => fn)`** | **Yes** | Verifies memoized derivations are deterministic |
| **`useEffect` / `useLayoutEffect`** | **`Mount -> Cleanup -> Remount`** | Verifies cleanup functions truly undo setup |
| **Event Handlers (`onClick`)** | **No (1x)** | User interactions execute once |
| **Production Builds** | **No (1x)** | Stripped completely by bundler dead-code elimination |

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Render-phase functions double-execute during `beginWork`; Commit-phase effects run `setup -> cleanup -> setup` once on initial mount. |
| **Batching Semantics** | Both dev render passes are part of the same mount cycle; user event handlers remain batched 1x. |
| **StrictMode Behavior** | Enabled by wrapping `<App />` (or a feature subtree) in `<StrictMode>` from `'react'`. |
| **React Compiler Impact** | React Compiler 1.0 requires pure render bodies; code that fails StrictMode purity checks also breaks Compiler memoization assumptions. |

---

## 3. Real-World Code Examples

### Example 1: Impure Render Mutation Exposed by StrictMode (Failure Mode)

```tsx
// ❌ BAD: Mutating external array during render
const globalLog: string[] = [];

export function ImpureTracker({ label }: { label: string }) {
  globalLog.push(label); // Mutates external state during Render!
  return <div>Entries: {globalLog.length}</div>;
}
```
Output in Development (`<StrictMode>`) vs. Production:
```text
Production: Entries: 1
StrictMode Dev: Entries: 2   (immediately exposes the impure mutation!)
```

### Example 2: Leaking Event Listener vs. Symmetric Cleanup (`shared/dom-hooks/`)

```ts
// shared/dom-hooks/useLastKeyPressed.ts
import { useEffect, useState } from 'react';

export function useLastKeyPressed() {
  const [lastKey, setLastKey] = useState('');

  useEffect(() => {
    const handleKey = (e: KeyboardEvent) => setLastKey(e.key);
    window.addEventListener('keydown', handleKey);
    // Symmetric cleanup ensures StrictMode remount leaves exactly 1 listener
    return () => {
      window.removeEventListener('keydown', handleKey);
    };
  }, []);

  return lastKey;
}
```

### Example 3: Layered `AbortController` Fetch (`api/` + `model/` + `ui/`)

```ts
// features/profile/api/profileApi.ts
export interface ProfileApiClient {
  fetchBio: (userId: string, signal: AbortSignal) => Promise<string>;
}

export const fakeProfileApi: ProfileApiClient = {
  async fetchBio(userId, signal) {
    if (signal.aborted) throw new DOMException('Aborted', 'AbortError');
    return `Bio for ${userId}`;
  },
};
```

```ts
// features/profile/model/useUserBioViewModel.ts
import { useEffect, useState } from 'react';
import type { ProfileApiClient } from '../api/profileApi';

export function useUserBioViewModel(userId: string, api: ProfileApiClient) {
  const [bio, setBio] = useState('Loading...');

  useEffect(() => {
    const controller = new AbortController();

    api
      .fetchBio(userId, controller.signal)
      .then(setBio)
      .catch((err) => {
        if (err instanceof Error && err.name !== 'AbortError') {
          setBio('Error loading bio');
        }
      });

    // StrictMode dev remount aborts the first request cleanly
    return () => controller.abort();
  }, [userId, api]);

  return { bio };
}
```

```tsx
// features/profile/ui/UserBioView.tsx (Presentational ONLY: props in, events out)
export function UserBioView({ bio }: { bio: string }) {
  return <p>{bio}</p>;
}
```

### Example 4: Why `useRef(false)` Effect Guards Are Anti-Patterns

```tsx
import { useEffect, useRef } from 'react';

// ❌ ANTI-PATTERN: Blocking StrictMode with a ref guard
export function BrokenGuard() {
  const didRun = useRef(false);

  useEffect(() => {
    if (didRun.current) return; // Breaks when React 19.2 <Activity> hides & restores!
    didRun.current = true;
    // Connect...
  }, []);

  return <div>Broken Guard</div>;
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Deleting `<StrictMode>` from `main.tsx` to "fix" double logs | Hides memory leaks, race conditions, and impurity bugs until production | Keep `<StrictMode>` enabled; write pure renders and symmetric cleanups |
| Using `const hasRun = useRef(false)` to skip the second effect | Breaks real remounts (`<Activity>`, Fast Refresh, route back-navigation) | Implement genuine cleanup (`abort()`, `disconnect()`, `clearInterval()`) |
| Mutating state inside a reducer (`state.items.push(x)`) | Reducer runs twice in StrictMode, duplicating items | Return immutable copies (`[...state.items, x]`) or use Immer `produce` |
| Triggering non-idempotent POST/analytics calls in `useEffect` | StrictMode fires the effect twice on mount in dev | Trigger mutations and analytics in user event handlers or React 19 Actions |
| Confusing StrictMode double-rendering with an infinite loop | StrictMode stops after 2 passes; infinite loops throw `Too many re-renders` | Check if state setters are being called unconditionally during render |
| Calling `fetch` inside `ui/` components and blaming StrictMode | Violates layer boundaries and lacks request deduplication | Move data fetching to `api/` + `model/` (TanStack Query deduplicates automatically) |

---

## 5. React Internals: Beneath the Abstraction

In React's Fiber reconciler (`ReactFiberBeginWork.js`), during development builds (`__DEV__`), if `workInProgress.mode & StrictLegacyMode` is set:
- `renderWithHooks` invokes `Component(props)` once, discards the result, and invokes `Component(props)` a second time before reconciling child Fibers.
- On initial mount in `ReactFiberCommitWork.js`, after committing passive effects (`create`), React immediately invokes `destroy` (cleanup) and re-invokes `create` (setup) on the newly mounted Fiber subtree.

---

## 6. Performance, Bundling & React Compiler

- **Zero production cost**: Vite 8 / Rolldown strips `__DEV__` branches during production builds, so `<StrictMode>` adds 0ms runtime overhead and 0 extra renders in production.
- **DevTools console dimming**: React DevTools dims `console.log` output from the second StrictMode render pass so you can distinguish it from the primary pass.

---

## 7. Accessibility (a11y) & Usability

- **Modal focus traps & keyboard listeners**: StrictMode's `Mount -> Cleanup -> Remount` cycle verifies that focus traps, `aria-hidden` background toggles, and `Escape` key listeners clean up properly on unmount so keyboard navigation never gets trapped.

---

## 8. Testing & Verification Patterns

### Testing Component & View-Model Resilience Under `<StrictMode>`

```tsx
import { StrictMode } from 'react';
import { render, screen } from '@testing-library/react';
import { describe, it, expect, vi } from 'vitest';
import { useUserBioViewModel } from './useUserBioViewModel';
import { UserBioView } from '../ui/UserBioView';
import type { ProfileApiClient } from '../api/profileApi';

function UserBioContainer({ userId, api }: { userId: string; api: ProfileApiClient }) {
  const vm = useUserBioViewModel(userId, api);
  return <UserBioView bio={vm.bio} />;
}

describe('StrictMode resilience', () => {
  it('aborts first request and renders resolved bio under StrictMode', async () => {
    const api: ProfileApiClient = {
      fetchBio: vi.fn(async (id, signal) => {
        if (signal.aborted) throw new DOMException('Aborted', 'AbortError');
        return `Bio for ${id}`;
      }),
    };

    render(
      <StrictMode>
        <UserBioContainer userId="u1" api={api} />
      </StrictMode>
    );

    expect(await screen.findByText('Bio for u1')).toBeInTheDocument();
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Double-invoked render, reducers, and initializers; did *not* double-run effects | Missing effect cleanups often slipped into production |
| **React 18** | Added `Mount -> Cleanup -> Remount` for effects in dev StrictMode | Exposed missing `AbortController` and WebSocket cleanups |
| **React 19.0–19.3** | StrictMode also verifies `<Activity>` effect teardown/restore and Transition purity | Use `AbortController`, TanStack Query, or React 19 Actions for async work |

---

## 10. Security & Hardening

- **No zombie polling after logout**: StrictMode's unmount/remount check catches polling intervals or authenticated WebSockets that forget to clear on unmount, preventing background token usage after a user logs out.

---

## 11. Real-World Case Study

A team's local WebSocket server kept hitting its max-connection limit during development. Investigation showed a `useSocket` hook in `model/` opened a `WebSocket` inside `useEffect` without returning `() => ws.close()`. Every hot reload and StrictMode remount leaked a live socket. Adding `return () => ws.close()` fixed the leak immediately, and StrictMode confirmed active connections stayed at exactly 1.

---

## 12. Interview Q&A

<details>
<summary>1. Why does React 18/19 StrictMode run `useEffect` twice on mount in development?</summary>

To simulate hiding and restoring a component subtree (as happens with React 19.2 `<Activity>`, Fast Refresh, or offscreen tabs) and verify that your effect's cleanup function properly undoes its setup.

</details>

<details>
<summary>2. Does `<StrictMode>` affect production performance or bundle behavior?</summary>

No. Double-rendering and double-effect checks are guarded by `__DEV__` and are completely stripped out in production builds.

</details>

<details>
<summary>3. Why is `const mounted = useRef(false); if (mounted.current) return;` an anti-pattern?</summary>

It suppresses the StrictMode check instead of fixing the missing cleanup. When the component genuinely hides and remounts in production (e.g., via `<Activity>`), the ref remains `true` and the effect fails to reconnect.

</details>

<details>
<summary>4. How should you handle a `fetch` inside `useEffect` under StrictMode?</summary>

Pass an `AbortController.signal` to `fetch` and call `controller.abort()` in the cleanup function (or use TanStack Query in `api/` + `model/`, which handles request deduplication and caching automatically).

</details>

<details>
<summary>5. Are event handlers like `onClick` invoked twice in StrictMode?</summary>

No. StrictMode only double-invokes pure render-phase functions (component body, `useState` initializer, `useReducer`, `useMemo`) and initial effect mount/cleanup cycles. Event handlers run once per user interaction.

</details>

<details>
<summary>6. What happens if a `useReducer` mutates `state` in place under StrictMode?</summary>

Because StrictMode calls the reducer twice per dispatch in development, mutating `state` in place applies the mutation twice (e.g., pushing an item twice or incrementing by 2), exposing the impurity immediately.

</details>

<details>
<summary>7. What should you do if an API mutation (like `POST /checkout`) fires twice in StrictMode?</summary>

Data mutations should never live in `useEffect`—they belong in user event handlers (`onClick`, `onSubmit`) or React 19 Actions, which are not double-invoked on mount.

</details>

<details>
<summary>8. Can you enable `<StrictMode>` for only part of an application?</summary>

Yes. `<StrictMode>` can wrap any subtree rather than the root `<App />`, allowing teams to opt modern features into StrictMode checks while isolating legacy third-party widgets.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Fix Leaking `keydown` Listener</summary>

Add symmetric cleanup so StrictMode leaves only one active listener.

```tsx
// Solution
useEffect(() => {
  const onKey = (e: KeyboardEvent) => {
    if (e.key === 'Escape') onClose();
  };
  window.addEventListener('keydown', onKey);
  return () => window.removeEventListener('keydown', onKey);
}, [onClose]);
```

</details>

<details>
<summary>Exercise 2 (Easy): Fix Impure Lazy Initializer</summary>

Remove the side effect from `useState(() => { log('init'); items.push('x'); return items; })`.

```tsx
// Solution: keep lazy initializer pure
const [items] = useState(() => [...initialItems, 'x']);
```

</details>

<details>
<summary>Exercise 3 (Medium): StrictMode-Safe Web Worker Hook</summary>

Instantiate a Web Worker in `useEffect` and terminate it in cleanup.

```ts
// Solution
useEffect(() => {
  const worker = new Worker(new URL('./worker.ts', import.meta.url), { type: 'module' });
  worker.onmessage = (e) => setResult(e.data);
  worker.postMessage('start');
  return () => worker.terminate();
}, []);
```

</details>

<details>
<summary>Exercise 4 (Medium): Fix Impure Reducer Caught by StrictMode</summary>

Fix `function reducer(state, action) { state.items.push(action.item); return state; }`.

```ts
// Solution
function reducer(state: { items: string[] }, action: { item: string }) {
  return { ...state, items: [...state.items, action.item] };
}
```

</details>

<details>
<summary>Exercise 5 (Hard): Replace `useRef` Guard with Real Cleanup</summary>

Refactor a `hasConnected = useRef(false)` WebSocket effect into a clean symmetric effect.

```ts
// Solution
useEffect(() => {
  const ws = new WebSocket(url);
  ws.addEventListener('message', onMessage);
  return () => {
    ws.removeEventListener('message', onMessage);
    ws.close();
  };
}, [url, onMessage]);
```

</details>

<details>
<summary>Exercise 6 (Hard): Verify Zero Duplicate Listeners Under `<StrictMode>`</summary>

Write a Vitest test proving `Escape` triggers `onClose` exactly once when mounted inside `<StrictMode>`.

```tsx
import { StrictMode, useEffect } from 'react';
import { render } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { describe, it, expect, vi } from 'vitest';

function EscapeModal({ onClose }: { onClose: () => void }) {
  useEffect(() => {
    const handler = (e: KeyboardEvent) => {
      if (e.key === 'Escape') onClose();
    };
    window.addEventListener('keydown', handler);
    return () => window.removeEventListener('keydown', handler);
  }, [onClose]);
  return <div>Modal</div>;
}

describe('StrictMode cleanup verification', () => {
  it('fires Escape handler exactly once', async () => {
    const onClose = vi.fn();
    render(
      <StrictMode>
        <EscapeModal onClose={onClose} />
      </StrictMode>
    );
    await userEvent.keyboard('{Escape}');
    expect(onClose).toHaveBeenCalledTimes(1);
  });
});
```

</details>

---

**Navigation:** [← Previous: Render Phases: Render vs Commit](./08-render-phases-render-vs-commit.md) | [Module Index](./README.md) | Next: — →
