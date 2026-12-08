# React `useOptimistic`: Instant Optimistic UI in React 19

- **Topic**: `03-hooks`
- **React version**: React 19+ (Standard in React 19.3)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Built into `react`; ties into Transitions and Async Actions. React Compiler 1.0 validates that `updateFn` is pure and auto-memoizes downstream `ui/` props.

---

## 1. Concept Overview

Waiting 500–1500 ms for a network round-trip before updating a "Like" counter, chat thread, or Kanban card makes an interface feel sluggish. **Optimistic UI** renders the expected next state immediately on interaction and reconciles with the server once the request settles—rolling back automatically if the request fails.

`useOptimistic` is React 19's built-in hook for optimistic state overlays. It renders an optimistic projection **only while an enclosing Transition or Action is pending**, then automatically reverts to the authoritative source-of-truth state when the Transition completes or rejects.

```text
User Clicks Action
       │
       ├──► startTransition / <form action>
       │         ├──► addOptimistic(payload) ──► UI renders optimisticState immediately
       │         └──► await apiClient.mutate()
       │                   ├── Success ──► setAuthoritativeState(saved) ──► overlay clears
       │                   └── Failure ──► setError(msg) ──► overlay drops (auto rollback!)
```

- **Architecture Layer Fit**: `useOptimistic` belongs in **`model/`** (`use*ViewModel` hooks). `domain/` defines pure entity types and immutable reducer helpers; `api/` exposes an `ApiClient` interface; `ui/` receives `optimisticItems`, `isPending`, `error`, and callbacks as plain props—never importing `useOptimistic`, `api/`, or `state/`.

---

## 2. Key Mechanics & Architecture

```ts
const [optimisticState, addOptimistic] = useOptimistic<State, Payload>(
  passthroughState: State,
  updateFn: (currentState: State, optimisticValue: Payload) => State
);
```

### Technical Characteristics Table

| Property | Behavior / Specification |
| :--- | :--- |
| **Execution Phase** | Synchronous render update queued in the Transition Lane |
| **Batching Semantics** | Multiple `addOptimistic` calls in one Transition reduce sequentially over `passthroughState` |
| **StrictMode Behavior** | Double-invokes `updateFn` in dev to verify purity (no in-place mutation) |
| **React Compiler Impact** | `updateFn` must be pure; Compiler 1.0 memoizes derived view-model outputs |
| **Rollback Semantics** | Automatic: React discards the optimistic queue as soon as the Transition settles |

---

## 3. Real-World Code Examples

### Example 1: Basic Pattern (Before vs. Layered After)

**Before (Anti-pattern: fat component mixing `fetch`, `useOptimistic`, and JSX):**

```tsx
function FatLikeButton() {
  const [likes, setLikes] = useState(42);
  const [optLikes, addOptLike] = useOptimistic(likes, (c, d: number) => c + d);
  // ❌ Coupled directly to fetch + transition inside UI component
  return <button onClick={() => startTransition(async () => { addOptLike(1); await fetch('/api/like', { method: 'POST' }); setLikes((n) => n + 1); })}>{optLikes}</button>;
}
```

**After (Layered: `api/` interface + `model/` view-model + pure `ui/`):**

```tsx
// features/likes/api/likesApi.ts
export interface LikesApi {
  incrementLike(postId: string): Promise<number>;
}

// features/likes/model/useLikeViewModel.ts
import { startTransition, useOptimistic, useState } from 'react';
import type { LikesApi } from '../api/likesApi';

export function useLikeViewModel(postId: string, initialLikes: number, api: LikesApi) {
  const [likes, setLikes] = useState(initialLikes);
  const [error, setError] = useState<string | null>(null);
  const [optimisticLikes, addOptimisticLike] = useOptimistic(
    likes,
    (current, delta: number) => current + delta
  );

  function toggleLike() {
    setError(null);
    startTransition(async () => {
      addOptimisticLike(1);
      try {
        const confirmed = await api.incrementLike(postId);
        setLikes(confirmed);
      } catch (err) {
        setError(err instanceof Error ? err.message : 'Failed to update like');
      }
    });
  }

  return { likes: optimisticLikes, error, onLike: toggleLike };
}

// features/likes/ui/LikeButton.tsx (Pure UI — props in, events out)
export interface LikeButtonProps {
  likes: number;
  error: string | null;
  onLike: () => void;
}

export function LikeButton({ likes, error, onLike }: LikeButtonProps) {
  return (
    <div>
      <button type="button" onClick={onLike} className="px-3 py-1.5 border rounded-full">
        Likes: {likes}
      </button>
      {error && <p role="alert" className="text-xs text-red-600 mt-1">{error}</p>}
    </div>
  );
}
```

### Example 2: Realistic Layered Chat Thread (`domain/` + `api/` + `model/` + `ui/`)

```tsx
// features/chat/domain/message.ts (Pure TS — zero React)
export interface ChatMessage {
  id: string;
  text: string;
  isSending?: boolean;
}

export function appendOptimisticMessage(list: ChatMessage[], text: string): ChatMessage[] {
  return [...list, { id: `temp-${list.length + 1}`, text, isSending: true }];
}

// features/chat/api/chatApi.ts
import type { ChatMessage } from '../domain/message';

export interface ChatApi {
  sendMessage(text: string): Promise<ChatMessage>;
}

// features/chat/model/useChatViewModel.ts
import { useOptimistic, useState, useTransition } from 'react';
import { appendOptimisticMessage, type ChatMessage } from '../domain/message';
import type { ChatApi } from '../api/chatApi';

export function useChatViewModel(initial: ChatMessage[], api: ChatApi) {
  const [messages, setMessages] = useState<ChatMessage[]>(initial);
  const [error, setError] = useState<string | null>(null);
  const [isPending, startTransition] = useTransition();
  const [optimisticMessages, addOptimistic] = useOptimistic(messages, appendOptimisticMessage);

  function send(text: string) {
    const trimmed = text.trim();
    if (!trimmed) return;
    setError(null);

    startTransition(async () => {
      addOptimistic(trimmed);
      try {
        const saved = await api.sendMessage(trimmed);
        setMessages((prev) => [...prev, saved]);
      } catch (err) {
        setError(err instanceof Error ? err.message : 'Delivery failed');
      }
    });
  }

  return { messages: optimisticMessages, isPending, error, send };
}

// features/chat/ui/ChatView.tsx (Pure UI)
export function ChatView({
  messages,
  isPending,
  error,
  onSend,
}: {
  messages: { id: string; text: string; isSending?: boolean }[];
  isPending: boolean;
  error: string | null;
  onSend: (text: string) => void;
}) {
  return (
    <div className="space-y-3">
      <ul aria-live="polite" className="space-y-1">
        {messages.map((m) => (
          <li key={m.id} className={m.isSending ? 'opacity-60' : ''}>
            {m.text} {m.isSending && <span>(Sending...)</span>}
          </li>
        ))}
      </ul>
      {error && <p role="alert" className="text-red-600 text-xs">{error}</p>}
      <form
        action={(fd) => onSend(String(fd.get('message') ?? ''))}
        className="flex gap-2"
      >
        <input name="message" aria-label="Message" required disabled={isPending} className="border px-2 py-1" />
        <button type="submit" disabled={isPending}>Send</button>
      </form>
    </div>
  );
}
```

### Example 3: Edge Case — Concurrent Multi-Item Updates

When two optimistic actions overlap in separate Transitions, React chains `updateFn` over the queue like `Array.prototype.reduce`:

```ts
const [optimisticTasks, moveTask] = useOptimistic(
  tasks,
  (current, { id, status }: { id: string; status: 'PENDING' | 'DONE' }) =>
    current.map((t) => (t.id === id ? { ...t, status } : t))
);
```

### Example 4: Failure Mode & Fix — Calling `addOptimistic` Outside a Transition

```tsx
// ❌ WRONG: Calling addOptimistic synchronously in an onClick without startTransition
function BrokenClick() {
  const [count] = useState(0);
  const [opt, addOpt] = useOptimistic(count, (c, v: number) => c + v);
  return <button onClick={() => addOpt(1)}>{opt}</button>;
  // Warning: An optimistic state update occurred outside a Transition or Action.
}

// ✅ FIXED: Always wrap in startTransition (or a <form action={...}>)
function FixedClick({ onSave }: { onSave: () => Promise<void> }) {
  const [count, setCount] = useState(0);
  const [opt, addOpt] = useOptimistic(count, (c, v: number) => c + v);
  return (
    <button
      onClick={() =>
        startTransition(async () => {
          addOpt(1);
          await onSave();
          setCount((c) => c + 1);
        })
      }
    >
      {opt}
    </button>
  );
}
```

Output:

```text
1. Initial render: "Likes: 42"
2. On click (pending): "Likes: 43"
3. On promise reject: "Likes: 42" + role="alert" "Network offline"
```

### Example 5: Modern React 19 Pattern — Pairing `useOptimistic` + `useActionState`

Inside `model/useCartViewModel.ts`, `useActionState` manages the authoritative cart state and `useOptimistic` overlays instant quantity deltas:

```ts
const [cart, dispatchCartAction, isPending] = useActionState(cartReducerAction, initialCart);
const [optimisticCart, addQtyDelta] = useOptimistic(cart, applyQtyDelta);
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Calling `useOptimistic` + `fetch` directly inside `ui/`** | Violates layer separation; makes UI impossible to test without mocking network | Put `useOptimistic` in `model/use*ViewModel.ts` and inject `ApiClient` |
| **Calling `addOptimistic` after `await`** | Optimistic UI must render *before* network latency begins | Call `addOptimistic` synchronously before the first `await` |
| **Calling `addOptimistic` outside a Transition/Action** | React only tracks optimistic lifetimes inside Transitions/Actions | Wrap in `startTransition` or `<form action={...}>` |
| **Mutating `currentState` inside `updateFn`** | In-place mutation breaks React reconciliation and StrictMode purity checks | Always return a new array/object copy |
| **Forgetting to commit real state on success** | Optimistic overlay drops when Transition finishes, causing a UI flash-back | Update authoritative state (`setState` or Action return) on success |
| **Using optimistic UI for irreversible payments** | Users see "Paid" even if card authorization declines | Reserve `useOptimistic` for low-risk, reversible interactions |

---

## 5. React Internals: Beneath the Abstraction

Inside `ReactFiberHooks`:
1. `useOptimistic` maintains a base `passthroughState` and an optimistic update queue on the fiber's `memoizedState`.
2. When `addOptimistic(payload)` runs inside a Transition, React schedules an urgent render that applies `updateFn(passthroughState, payload)` while keeping the Transition's async promise tracked.
3. While the promise is pending, subsequent renders replay queued optimistic payloads on top of the latest `passthroughState`.
4. Once all associated Transitions settle (resolve or reject), React clears the optimistic queue and renders the authoritative `passthroughState`.

---

## 6. Performance, Bundling & React Compiler

- **Zero Bundle Cost**: Built into `react`; replaces manual rollback refs and Redux optimistic middleware.
- **0 ms Perceived Latency**: Optimistic renders commit synchronously in the Transition's urgent pass without blocking concurrent background work.
- **React Compiler 1.0**: Automatically memoizes `ui/` components receiving `optimisticState` when `updateFn` is pure.

---

## 7. Accessibility (a11y) & Usability

- Announce optimistic additions with `aria-live="polite"` so screen reader users hear confirmation.
- On rollback, render a `role="alert"` message explaining why the item reverted so users are not confused by disappearing UI.

---

## 8. Testing & Verification Patterns

Test `domain/` helpers with zero React, `ui/` with props only, and `model/` with `renderHook` + an in-memory fake `ApiClient`:

```tsx
import { renderHook, act, waitFor } from '@testing-library/react';
import { describe, it, expect } from 'vitest';
import { useLikeViewModel } from './useLikeViewModel';

describe('useLikeViewModel', () => {
  it('increments optimistically and rolls back on rejection', async () => {
    let reject!: (err: Error) => void;
    const fakeApi = {
      incrementLike: () => new Promise<number>((_, r) => { reject = r; }),
    };

    const { result } = renderHook(() => useLikeViewModel('p1', 42, fakeApi));
    expect(result.current.likes).toBe(42);

    act(() => result.current.onLike());
    expect(result.current.likes).toBe(43);

    await act(async () => reject(new Error('Network offline')));
    await waitFor(() => {
      expect(result.current.likes).toBe(42);
      expect(result.current.error).toBe('Network offline');
    });
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17 / 18** | No built-in optimistic hook; required manual `useState` + `useRef` rollback snapshots | Replace manual rollback plumbing with `useOptimistic` |
| **React 19** | `useOptimistic` stabilized in `'react'` alongside Actions & Transitions | Standard primitive for optimistic UI in `model/` hooks |

---

## 10. Security & Hardening

1. **Server Authorization**: Optimistic UI only previews client intent; backend endpoints must always re-verify auth and permissions.
2. **Idempotency / Double-Submit Guards**: Disable or debounce triggers while `isPending` is true to prevent duplicate server mutations.

---

## 11. Real-World Case Study

A SaaS Kanban board replaced 400+ lines of manual Redux optimistic-rollback reducers with a `useBoardViewModel(boardId, boardApi)` hook in `model/` using `useOptimistic` and `domain/` pure move helpers. Drag-and-drop card moves became instantaneous (`0 ms` perceived latency), out-of-order network responses stopped corrupting column state, and `ui/BoardColumn.tsx` remained a pure props-only component tested without any store or network mocks.

---

## 12. Interview Q&A

<details>
<summary>1. How does `useOptimistic` roll back automatically when a request fails?</summary>

`useOptimistic` ties its optimistic queue to the enclosing Transition or Action lifetime. When the async promise rejects and the Transition ends without updating `passthroughState`, React discards the optimistic queue and re-renders the authoritative `passthroughState`.
</details>

<details>
<summary>2. Why must `addOptimistic` be called before `await`?</summary>

Calling it after `await` delays the UI update until after the network call finishes, defeating instant optimistic feedback.
</details>

<details>
<summary>3. What happens if `addOptimistic` is called outside `startTransition` or a form Action?</summary>

React logs a warning ("An optimistic state update occurred outside a Transition or Action") and the optimistic state does not persist across the async lifecycle.
</details>

<details>
<summary>4. How are concurrent `useOptimistic` updates reconciled?</summary>

React queues optimistic payloads on the fiber and applies `updateFn` sequentially like `Array.prototype.reduce`. Once all Transitions finish, the queue clears and the confirmed `passthroughState` is shown.
</details>

<details>
<summary>5. Where should `useOptimistic` live in a layered React architecture?</summary>

Inside `model/` (`use*ViewModel` hooks), paired with pure `domain/` state transitions and an injected `api/` interface. `ui/` components stay pure (props in, events out).
</details>

<details>
<summary>6. What happens if you forget to update `passthroughState` on success?</summary>

When the Transition completes, React drops the optimistic overlay; if `passthroughState` was not updated, the UI will snap back to the old value.
</details>

<details>
<summary>7. Can `useOptimistic` be used in React Server Components?</summary>

No. It relies on client Transitions and browser events, so it must run in Client Components (`'use client'`).
</details>

<details>
<summary>8. How does `useOptimistic` pair with `useActionState`?</summary>

`useActionState` holds the confirmed server state and action lifecycle, while `useOptimistic` wraps that state to provide immediate feedback before the action resolves.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Optimistic Star Rating</summary>

```tsx
import { startTransition, useOptimistic, useState } from 'react';

export function StarRating({ initial, onSave }: { initial: number; onSave: (n: number) => Promise<void> }) {
  const [rating, setRating] = useState(initial);
  const [optRating, setOptRating] = useOptimistic(rating, (_, next: number) => next);

  function rate(stars: number) {
    startTransition(async () => {
      setOptRating(stars);
      await onSave(stars);
      setRating(stars);
    });
  }

  return (
    <div role="radiogroup" aria-label="Rating" className="flex gap-1">
      {[1, 2, 3, 4, 5].map((s) => (
        <button key={s} type="button" onClick={() => rate(s)} aria-checked={s <= optRating}>
          {s <= optRating ? '★' : '☆'}
        </button>
      ))}
    </div>
  );
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Optimistic Bookmark Toggle</summary>

```tsx
import { startTransition, useOptimistic, useState } from 'react';

export function BookmarkButton({ initialSaved, onToggle }: { initialSaved: boolean; onToggle: (v: boolean) => Promise<void> }) {
  const [saved, setSaved] = useState(initialSaved);
  const [optSaved, setOptSaved] = useOptimistic(saved, (_, next: boolean) => next);

  return (
    <button
      type="button"
      aria-pressed={optSaved}
      onClick={() =>
        startTransition(async () => {
          const next = !optSaved;
          setOptSaved(next);
          await onToggle(next);
          setSaved(next);
        })
      }
    >
      {optSaved ? 'Bookmarked' : 'Bookmark'}
    </button>
  );
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Optimistic List Deletion with Error Alert</summary>

```tsx
import { startTransition, useOptimistic, useState } from 'react';

export function useDeletableList(initial: string[], removeApi: (item: string) => Promise<void>) {
  const [items, setItems] = useState(initial);
  const [error, setError] = useState<string | null>(null);
  const [optItems, removeOpt] = useOptimistic(items, (curr, target: string) =>
    curr.filter((i) => i !== target)
  );

  function remove(target: string) {
    setError(null);
    startTransition(async () => {
      removeOpt(target);
      try {
        await removeApi(target);
        setItems((prev) => prev.filter((i) => i !== target));
      } catch (e) {
        setError(e instanceof Error ? e.message : 'Delete failed');
      }
    });
  }

  return { items: optItems, error, remove };
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Optimistic Cart Quantity Stepper</summary>

```tsx
import { startTransition, useOptimistic, useState } from 'react';

export function useCartQty(initialQty: number, syncQty: (q: number) => Promise<number>) {
  const [qty, setQty] = useState(initialQty);
  const [optQty, addDelta] = useOptimistic(qty, (c, delta: number) => Math.max(1, c + delta));

  function step(delta: number) {
    startTransition(async () => {
      addDelta(delta);
      const next = await syncQty(Math.max(1, qty + delta));
      setQty(next);
    });
  }

  return { qty: optQty, step };
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Optimistic Nested Reply Helper (`domain/` + `model/`)</summary>

```ts
export interface CommentNode {
  id: string;
  parentId: string | null;
  text: string;
  pending?: boolean;
}

export function addOptimisticReply(
  comments: CommentNode[],
  payload: { parentId: string | null; text: string }
): CommentNode[] {
  return [...comments, { id: `temp-${comments.length + 1}`, ...payload, pending: true }];
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Optimistic Filterable Tag Editor with `useActionState`</summary>

```tsx
import { useActionState, useOptimistic } from 'react';

export function useTagEditor(initialTags: string[], addTagApi: (tag: string) => Promise<string[]>) {
  const [tags, formAction, isPending] = useActionState(
    async (prev: string[], fd: FormData) => {
      const tag = String(fd.get('tag') ?? '').trim();
      if (!tag || prev.includes(tag)) return prev;
      return addTagApi(tag);
    },
    initialTags
  );

  const [optTags, addOptTag] = useOptimistic(tags, (curr, tag: string) =>
    curr.includes(tag) ? curr : [...curr, tag]
  );

  function submitTag(fd: FormData) {
    const tag = String(fd.get('tag') ?? '').trim();
    if (tag) addOptTag(tag);
    formAction(fd);
  }

  return { tags: optTags, isPending, submitTag };
}
```
</details>

---

**Navigation:** [← Previous: `useInsertionEffect`](./14-useInsertionEffect.md) | [Module Index](./README.md) | [Next: `useActionState` →](./16-useActionState.md)
