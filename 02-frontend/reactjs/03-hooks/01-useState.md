# useState

- **Topic**: `03-hooks`
- **React version**: React 19+ (introduced in React 16.8; React 18/19 automatic batching applies everywhere)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: React Compiler 1.0 tracks state getters and setter identity (`setState` is guaranteed stable, so Compiler omits it from auto-memoized dependency lists).

---

## 1. Concept Overview

`useState` attaches a **snapshot-scoped state slot** to a component's Fiber node and returns `[state, setState]`. Calling `setState` does **not** mutate `state` in the currently executing render; it enqueues a state update and schedules a re-render with a new snapshot.

```mermaid
flowchart LR
  S["Current Render Snapshot: count = 0"] -->|Click: setCount(c => c + 1)| Q["Update Queue on Fiber"]
  Q -->|Batched Commit| N["Next Render Snapshot: count = 1"]
```

In our layered architecture:
- **`ui/`**: Uses `useState` **only** for purely local visual state (`isOpen`, `activeTab`, `isHovered`).
- **`model/`**: Owns feature state, multi-field form drafts, or coordinates `useState` with `domain/` pure helpers and `api/` calls.
- **`domain/`**: Pure state transition functions and derived calculations (zero `useState`).

---

## 2. Key Mechanics & Architecture

1. **Snapshot Semantics:** `state` is a constant for the duration of a render pass. Logging `count` immediately after `setCount(count + 1)` prints the **old** value.
2. **Direct vs. Updater Form:** `setCount(5)` replaces state directly; `setCount((prev) => prev + 1)` queues an updater function that receives the latest pending state in the batch.
3. **Lazy Initialization:** Passing `useState(createInitial())` executes `createInitial()` on **every** render (discarding the result after mount). Passing `useState(createInitial)` or `useState(() => parseSaved())` runs the initializer **once** on mount.
4. **Bailout (`Object.is`):** If `Object.is(nextState, prevState)` is `true`, React bails out of re-rendering children and running effects. Mutating an object in place and passing the same reference back fails to trigger a re-render.
5. **Resetting via `key`:** Changing a component's `key` (`<Profile key={userId} />`) discards the Fiber and resets all `useState` slots cleanly.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Render phase reads current slot; setter enqueues update for next render |
| **Batching Semantics** | Automatic batching in React 18/19 across events, `setTimeout`, Promises, and native listeners |
| **StrictMode Behavior** | Double-invokes lazy initializer and updater functions in dev to catch side effects/mutations |
| **React Compiler Impact** | `setState` is treated as stable; Compiler auto-memoizes derived values without manual `useMemo` |

---

## 3. Real-World Code Examples

### Basic: Updater Queueing vs. Stale Snapshot

```tsx
function MultiIncrement() {
  const [count, setCount] = useState(0);

  function handleTriple() {
    // ❌ Each reads count = 0 from the same snapshot -> ends at 1
    // setCount(count + 1); setCount(count + 1); setCount(count + 1);

    // ✅ Updater form chains pending values -> ends at 3
    setCount((c) => c + 1);
    setCount((c) => c + 1);
    setCount((c) => c + 1);
  }

  return <button type="button" onClick={handleTriple}>Count: {count}</button>;
}
```

### Realistic: Layered Checkout Quantity (`domain/` + `model/` + `ui/`)

```ts
// features/cart/domain/quantityRules.ts (pure TS — zero React)
export type QuantityStatus = 'idle' | 'saving' | 'error';

export function clampQuantity(next: number, maxStock: number): number {
  return Math.max(1, Math.min(maxStock, next));
}
```

```ts
// features/cart/model/useCartItemViewModel.ts
import { useState } from 'react';
import { clampQuantity, type QuantityStatus } from '../domain/quantityRules';

export function useCartItemViewModel(initialQty: number, maxStock: number) {
  const [qty, setQty] = useState(() => clampQuantity(initialQty, maxStock));
  const [status, setStatus] = useState<QuantityStatus>('idle');

  function increment() {
    setQty((prev) => clampQuantity(prev + 1, maxStock));
  }

  function decrement() {
    setQty((prev) => clampQuantity(prev - 1, maxStock));
  }

  return { qty, status, setStatus, increment, decrement, canDecrement: qty > 1 };
}
```

```tsx
// features/cart/ui/CartItemView.tsx (UI only — props in, events out)
export interface CartItemViewProps {
  title: string;
  qty: number;
  canDecrement: boolean;
  onIncrement: () => void;
  onDecrement: () => void;
}

export function CartItemView({ title, qty, canDecrement, onIncrement, onDecrement }: CartItemViewProps) {
  return (
    <div>
      <span>{title}</span>
      <button type="button" disabled={!canDecrement} onClick={onDecrement} aria-label="Decrease quantity">-</button>
      <output aria-live="polite">{qty}</output>
      <button type="button" onClick={onIncrement} aria-label="Increase quantity">+</button>
    </div>
  );
}
```

### Edge Case: Storing a Function in State

Because React treats a function passed to `useState(fn)` or `setState(fn)` as an initializer or updater, wrap a stored function in an outer arrow function:

```tsx
const [formatter, setFormatter] = useState<() => (n: number) => string>(() => (n) => `$${n}`);
// Updating:
setFormatter(() => (n) => `€${n}`);
```

### Failure Mode & Fix: Mutating Object/Array State

```tsx
// ❌ Mutates in place; Object.is(prev, prev) is true -> React skips render
user.role = 'admin';
setUser(user);

// ✅ Shallow copy creates a new reference
setUser((prev) => ({ ...prev, role: 'admin' }));
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| `useState(parseHeavyJson())` | Runs `parseHeavyJson()` on **every** render | Pass lazy initializer: `useState(() => parseHeavyJson())` |
| Multiple booleans (`isLoading`, `isError`, `isSuccess`) | Allows impossible states (`isLoading && isError`) | Use a single discriminated union `status: 'idle' \| 'loading' \| 'error' \| 'success'` |
| Storing derived values (`fullName`) in `useState` | Duplicates source of truth; causes sync bugs | Compute `const fullName = `${first} ${last}`` during render |
| Copying `props.initialValue` without `key` | State ignores subsequent prop updates | Derive from prop or pass `key={item.id}` to reset |
| Calling `setState` unconditionally in render body | Triggers infinite re-render loop | Trigger `setState` in event handlers or guarded `model/` effects |
| Initializing controlled `<input>` with `undefined` | Switches uncontrolled → controlled later, warning in dev | Initialize string inputs with `""` |
| Putting server cache or business state in `ui/` `useState` | Couples presentational UI to domain/API state | Keep `ui/` `useState` to visual state only; move feature state to `model/` |

---

## 5. React Internals: Beneath the Abstraction

Internally, `useState` is implemented as a specialized `useReducer` with a built-in `basicStateReducer(state, action)`:

```text
hook.memoizedState = currentState
hook.queue = { pending: UpdateNode | null, dispatch: boundSetState }
```

When `setState(arg)` is called, React creates an `Update` object `{ action: arg, lane, next }`, appends it to a circular linked list (`queue.pending`), and schedules work on the Fiber's lane. During the next render, React replays the queued updates in order (`typeof action === 'function' ? action(prev) : action`) and compares the final value with `Object.is` for bailout. See [`../02-state-and-rendering/01-state-updates-and-batching.md`](../02-state-and-rendering/01-state-updates-and-batching.md).

---

## 6. Performance, Bundling & React Compiler

- **Automatic Batching:** React 19 batches all `setState` calls within the same tick (events, Promises, `setTimeout`), producing a single DOM commit.
- **React Compiler 1.0:** Recognizes `setState` as stable and excludes it from generated memoization dependency arrays. Derived values computed directly from `useState` in render are automatically memoized when needed.
- **Co-locating Visual State:** Keeping local UI state (`isOpen`) inside a leaf `ui/` component prevents parent re-renders when toggling a dropdown or tooltip.

---

## 7. Accessibility (a11y) & Usability

- Use `<output aria-live="polite">{qty}</output>` or `role="status"` when `useState` updates counters or validation summaries dynamically so screen readers announce changes without stealing focus.
- Pair boolean visual state (`isOpen`) with `aria-expanded={isOpen}` and `aria-controls={panelId}` on toggle buttons.

---

## 8. Testing & Verification Patterns

Test `domain/` rules with plain Vitest, `model/` with `renderHook`, and `ui/` with props-only `@testing-library/react`:

```tsx
// Verified in rr-scratch-workspace (Vitest 5.1 + RTL 16)
test('batches updater functions cleanly', async () => {
  const user = userEvent.setup();
  render(<MultiIncrement />);
  await user.click(screen.getByRole('button'));
  expect(screen.getByRole('button')).toHaveTextContent('Count: 3');
});
```

```text
Output:
 ✓ 01-useState patterns > batches updater functions cleanly
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Batched only inside React synthetic event handlers | `setTimeout` / Promise callbacks triggered separate renders per `setState` |
| **React 18** | Automatic batching everywhere; StrictMode double-invokes initializers/updaters | Remove manual `unstable_batchedUpdates`; ensure updaters are pure |
| **React 19 (19.0–19.3)** | Automatic batching + Transitions/Actions (`useActionState`) for async mutations | Prefer `useActionState` for form submissions; keep `useState` for synchronous state |

---

## 10. Security & Hardening

- **Never Store Secrets in Client State:** Avoid keeping raw JWTs or API keys in `useState` where XSS or React DevTools inspection can read them; prefer `HttpOnly` cookies.
- **Validate Before Setting State:** Parse untrusted `localStorage` or URL inputs with Zod in `domain/` inside a lazy initializer (`try/catch` + `schema.safeParse`) rather than `JSON.parse` directly into state.

---

## 11. Real-World Case Study

A pricing calculator stored `subtotal`, `tax`, and `total` in three separate `useState` hooks and updated them across four handlers. Rapidly toggling a discount coupon left `tax` stale by one render. Refactoring to store only `items` and `couponCode` in `model/usePricingViewModel.ts` and computing `{ subtotal, tax, total }` via a pure `domain/calculateTotals.ts` function eliminated all stale-state bugs and cut component code by 40%.

---

## 12. Interview Q&A

<details>
<summary>1. Why doesn't `console.log(count)` show the new value right after `setCount(count + 1)`?</summary>

`count` is a `const` snapshot for the current render. `setCount` schedules a future render with the next snapshot; the variable in the current closure never mutates.

</details>

<details>
<summary>2. When should you pass an updater function `setState(prev => ...)` instead of a value?</summary>

Whenever the next state depends on the previous state—especially when multiple updates are queued in the same event or inside async callbacks where the closure may hold a stale snapshot.

</details>

<details>
<summary>3. What is the difference between `useState(init())` and `useState(init)`?</summary>

`useState(init())` invokes `init()` on every single render and discards the return value after mount. `useState(init)` passes the function reference so React invokes it only once on initial mount.

</details>

<details>
<summary>4. Why does React bail out if you mutate an object in state and call `setObj(obj)`?</summary>

React compares the previous and next state using `Object.is`. Mutating in place preserves the exact same object reference, so `Object.is(prev, next)` returns `true` and React skips re-rendering.

</details>

<details>
<summary>5. How do you reset all `useState` hooks inside a child component when an ID changes?</summary>

Pass `key={id}` on the child component (`<Editor key={docId} docId={docId} />`). When `docId` changes, React unmounts the old Fiber and mounts a fresh one with initial state.

</details>

<details>
<summary>6. Why is a single `status` union better than `isLoading` + `isError` booleans?</summary>

Independent booleans permit impossible combinations (`isLoading: true, isError: true`). A discriminated union (`'idle' | 'loading' | 'success' | 'error'`) makes invalid states unrepresentable.

</details>

<details>
<summary>7. Does StrictMode affect `useState` in development?</summary>

Yes. StrictMode calls lazy initializer functions and updater functions twice in development to expose impure side effects or in-place mutations.

</details>

<details>
<summary>8. What `useState` usage is allowed in a `ui/` component under our layered architecture?</summary>

Only purely visual, ephemeral UI state such as `isOpen`, `isHovered`, or `activeTabIndex`. Domain, form, and server-derived state belong in `model/` or `state/`.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Fix the Stale Triple-Increment Bug</summary>

**Solution:**
```tsx
function TripleCounter() {
  const [count, setCount] = useState(0);
  return (
    <button
      type="button"
      onClick={() => {
        setCount((c) => c + 1);
        setCount((c) => c + 1);
        setCount((c) => c + 1);
      }}
    >
      Count: {count}
    </button>
  );
}
```

</details>

<details>
<summary>Exercise 2 (Easy): Lazy-Initialize Preferences Safely with Fallback</summary>

**Solution:**
```tsx
function useDensityPreference() {
  const [density, setDensity] = useState<'compact' | 'comfortable'>(() => {
    const raw = typeof window !== 'undefined' ? window.localStorage.getItem('density') : null;
    return raw === 'compact' ? 'compact' : 'comfortable';
  });
  return { density, setDensity };
}
```

</details>

<details>
<summary>Exercise 3 (Medium): Replace Three Booleans with a Discriminated Union</summary>

**Solution:**
```tsx
type LoadState<T> =
  | { status: 'idle' }
  | { status: 'loading' }
  | { status: 'error'; message: string }
  | { status: 'success'; data: T };

function useProfileState() {
  const [state, setState] = useState<LoadState<{ name: string }>>({ status: 'idle' });
  return { state, setState };
}
```

</details>

<details>
<summary>Exercise 4 (Medium): Immutable Nested Object Update</summary>

Update `user.preferences.notifications.email` without mutating `user`:
```tsx
interface User {
  name: string;
  preferences: { notifications: { email: boolean; sms: boolean } };
}

function toggleEmail(setUser: React.Dispatch<React.SetStateAction<User>>) {
  setUser((prev) => ({
    ...prev,
    preferences: {
      ...prev.preferences,
      notifications: {
        ...prev.preferences.notifications,
        email: !prev.preferences.notifications.email,
      },
    },
  }));
}
```

</details>

<details>
<summary>Exercise 5 (Hard): Layered Tag-List (`domain/` + `model/` + `ui/`)</summary>

**Solution:**
```ts
// domain/tagRules.ts
export function addUniqueTag(tags: string[], raw: string): string[] {
  const clean = raw.trim().toLowerCase();
  if (!clean || tags.includes(clean)) return tags;
  return [...tags, clean];
}

// model/useTagInputViewModel.ts
import { useState } from 'react';
import { addUniqueTag } from '../domain/tagRules';

export function useTagInputViewModel(initial: string[] = []) {
  const [tags, setTags] = useState(initial);
  const [draft, setDraft] = useState('');
  const submitTag = () => {
    setTags((prev) => addUniqueTag(prev, draft));
    setDraft('');
  };
  return { tags, draft, setDraft, submitTag };
}
```

</details>

<details>
<summary>Exercise 6 (Hard): Reset Child Draft State Using `key`</summary>

**Solution:**
```tsx
function DraftEditor({ initialBody, onSave }: { initialBody: string; onSave: (b: string) => void }) {
  const [body, setBody] = useState(initialBody);
  return (
    <div>
      <textarea value={body} onChange={(e) => setBody(e.target.value)} />
      <button type="button" onClick={() => onSave(body)}>Save</button>
    </div>
  );
}

export function DocumentShell({ doc }: { doc: { id: string; body: string } }) {
  return <DraftEditor key={doc.id} initialBody={doc.body} onSave={console.log} />;
}
```

</details>

---

**Navigation:** [← Previous: Rules of Hooks](./00-hook-rules.md) | [Module Index](./README.md) | [Next: useEffect →](./02-useEffect.md)
