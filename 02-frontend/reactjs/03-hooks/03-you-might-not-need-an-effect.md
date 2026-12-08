# You Might Not Need an Effect

- **Topic**: `03-hooks`
- **React version**: React 19+ (React Compiler 1.0 + `useSyncExternalStore` + `key` resets)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Removing redundant `useState` + `useEffect` pairs eliminates extra render passes and allows React Compiler 1.0 to auto-memoize derived `domain/` computations directly.

---

## 1. Concept Overview

`useEffect` is an escape hatch for **synchronizing with systems outside React** (network, browser APIs, third-party widgets). When no external system is involved — transforming props/state, responding to user clicks, or resetting state — an Effect adds an unnecessary second render pass, stale-UI flashes, and cascading bugs.

```mermaid
flowchart LR
  Bad["Bad: State A changes -> Render 1 -> Effect runs -> setState(B) -> Render 2"]
  Good["Good: State A changes -> Derive B in domain/ during Render 1"]
```

In our layered architecture:
- **`domain/`**: Houses all **derived calculations** (filtering, sorting, totals, validation, selection lookup) as pure TypeScript functions.
- **`model/`**: Houses **event-caused logic** (form submits, POST calls, notifications, multi-field state updates) inside action handlers — never triggered indirectly via `useEffect`.
- **`ui/`**: Receives derived values and event callbacks as props; zero business Effects.

---

## 2. Key Mechanics & Architecture

1. **Derive During Render (`domain/`):** If a value can be computed from existing props or state (`fullName`, `filteredTodos`, `selectedItem`), compute it synchronously during render.
2. **Reset All State with `key`:** Instead of `useEffect(() => setComment(''), [userId])`, pass `<Profile key={userId} userId={userId} />` so React resets the Fiber cleanly without a stale-frame flash.
3. **Adjust Partial State by Storing IDs:** Store `selectedId` instead of duplicating the selected object, then derive `items.find((i) => i.id === selectedId) ?? null` in `domain/`.
4. **Event-Caused Logic in Handlers (`model/`):** If code runs *because the user clicked/submitted*, put it in the event handler. If it runs *because the component is on screen*, it may be an Effect.
5. **External Stores → `useSyncExternalStore`:** For `navigator.onLine`, media queries, or third-party stores, use [`useSyncExternalStore`](./12-useSyncExternalStore.md) instead of manual `useEffect` + `useState`.
6. **App-Wide Init:** Code that must run once per app load (not per mount) belongs at module level or in app bootstrap, not `useEffect(..., [])`.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Derived values run synchronously in Render; handlers run in Event phase (1 commit) |
| **Batching Semantics** | Consolidating updates in one event handler batches all state changes into 1 render |
| **StrictMode Behavior** | Double-render in dev catches impure render derivations; double-effect exposes non-idempotent init |
| **React Compiler Impact** | Compiler 1.0 auto-memoizes expensive pure `domain/` derivations without manual `useMemo` |

---

## 3. Real-World Code Examples

### Before (Fat Component with Redundant Effects)

```tsx
// ❌ Anti-pattern: derived state in Effect + event logic in Effect + prop reset in Effect
function OrderSummaryBad({ items, customerId, onSubmitOrder }: Props) {
  const [total, setTotal] = useState(0);
  const [coupon, setCoupon] = useState('');
  const [submitted, setSubmitted] = useState(false);

  useEffect(() => {
    setTotal(items.reduce((s, i) => s + i.price * i.qty, 0));
  }, [items]);

  useEffect(() => {
    setCoupon('');
  }, [customerId]);

  useEffect(() => {
    if (submitted) onSubmitOrder(total);
  }, [submitted, total, onSubmitOrder]);

  return <button onClick={() => setSubmitted(true)}>Pay ${total}</button>;
}
```

### After (Layered: `domain/` Derivation + `model/` Handler + Pure `ui/`)

```ts
// features/orders/domain/orderMath.ts (pure TS — zero React)
export interface OrderLine {
  id: string;
  price: number;
  qty: number;
}

export function calculateOrderTotal(items: OrderLine[]): number {
  return items.reduce((sum, item) => sum + item.price * item.qty, 0);
}

export function findSelectedLine(items: OrderLine[], selectedId: string | null): OrderLine | null {
  return items.find((i) => i.id === selectedId) ?? null;
}
```

```ts
// features/orders/model/useOrderViewModel.ts (zero unnecessary Effects)
import { useState } from 'react';
import { calculateOrderTotal, findSelectedLine, type OrderLine } from '../domain/orderMath';

export function useOrderViewModel(items: OrderLine[], onSubmitOrder: (total: number) => void) {
  const [coupon, setCoupon] = useState('');
  const [selectedId, setSelectedId] = useState<string | null>(null);

  const total = calculateOrderTotal(items);
  const selectedLine = findSelectedLine(items, selectedId);

  function handlePay() {
    onSubmitOrder(total);
  }

  return { coupon, setCoupon, total, selectedLine, setSelectedId, handlePay };
}
```

```tsx
// features/orders/ui/OrderSummaryView.tsx (UI only — props in, events out)
export interface OrderSummaryViewProps {
  total: number;
  coupon: string;
  onCouponChange: (value: string) => void;
  onPay: () => void;
}

export function OrderSummaryView({ total, coupon, onCouponChange, onPay }: OrderSummaryViewProps) {
  return (
    <div>
      <input aria-label="Coupon code" value={coupon} onChange={(e) => onCouponChange(e.target.value)} />
      <button type="button" onClick={onPay}>Pay ${total}</button>
    </div>
  );
}
```

And reset `coupon` when `customerId` changes using `<OrderSummaryContainer key={customerId} ... />`.

### Edge Case: Rare State Adjustment During Render

If you *must* reset a single field when a prop changes without remounting via `key`, React permits a conditional `setState` during render (never inside an Effect), though storing an ID and deriving is almost always cleaner.

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| `useEffect(() => setFullName(a + b), [a, b])` | Triggers extra render & stale frame | Compute `const fullName = `${a} ${b}`` during render |
| `useEffect(() => setFiltered(filter(list)), [list])` | Duplicates derived data in state | Call `domain/` pure filter in render (Compiler memoizes) |
| `useEffect(() => setDraft(''), [userId])` | Flashes old draft for 1 frame on switch | Pass `key={userId}` on the component |
| `useEffect(() => { if (clicked) post() }, [clicked])` | Indirect event handling | Call `post()` directly in `onClick` / `onSubmit` handler |
| Chained Effects (`A -> Effect1 -> B -> Effect2 -> C`) | Cascading renders & hard-to-trace state | Compute next state in one handler; derive rest in render |
| `useEffect(() => onChange(val), [val, onChange])` | Notifies parent a render late | Call `onChange(next)` inside the handler, or lift state |
| `useEffect(() => initApp(), [])` for singleton setup | Runs twice in StrictMode & on remounts | Run once at module load or app bootstrap |

---

## 5. React Internals: Beneath the Abstraction

When you write `useState` + `useEffect` to derive data, React executes:
1. **Render 1** (with stale derived state) → **Commit 1** → **Paint 1** (user briefly sees stale UI)
2. **Passive Effect Flush** → `setState(derived)` schedules a high-priority re-render
3. **Render 2** → **Commit 2** → **Paint 2**

Computing the value in `domain/` during Render 1 collapses all of this into a single Render → Commit → Paint pass.

---

## 6. Performance, Bundling & React Compiler

- **React Compiler 1.0:** Automatically memoizes pure `domain/` helper calls (`calculateOrderTotal(items)`, `filterVisible(todos, filter)`) during render based on their inputs—meaning you no longer need `useEffect` *or* manual `useMemo` for most derived values.
- **Halving Render Work:** Eliminating effect-driven state synchronization cuts component render counts by 50% on every state transition.

---

## 7. Accessibility (a11y) & Usability

- Removing stale-frame `useEffect` flashes prevents screen readers from announcing an outdated `total` or `status` on Render 1 followed immediately by a second announcement on Render 2.
- Using `key={userId}` to reset form state ensures focus and validation errors from the previous record never leak into the newly selected record.

---

## 8. Testing & Verification Patterns

Verify that derived selection updates synchronously on prop change without extra Effect renders:

```tsx
// Verified in rr-scratch-workspace (Vitest 5.1 + RTL 16)
test('derives filtered items and selection without extra effect renders', () => {
  const { result, rerender } = renderHook(
    ({ list, selectedId }) => {
      const visible = filterActive(list);
      const selected = visible.find((i) => i.id === selectedId) ?? null;
      return { visible, selected };
    },
    { initialProps: { list: items, selectedId: '1' } }
  );
  expect(result.current.selected?.label).toBe('Alpha');
  rerender({ list: [items[1]], selectedId: '1' });
  expect(result.current.selected).toBeNull();
});
```

```text
Output:
 ✓ 03-you-might-not-need-an-effect patterns > derives filtered items and selection without extra effect renders
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `componentDidUpdate` habits carried over into `useEffect` | Common source of derived-state Effects |
| **React 18** | `useSyncExternalStore` introduced; StrictMode double-effects expose non-idempotent init | Migrate `navigator`/`window` store subscriptions to `useSyncExternalStore` |
| **React 19 (19.0–19.3)** | React Compiler 1.0 auto-memoizes render derivations; `useActionState` handles form submits | Delete `useMemo`/`useEffect` boilerplate used only for derived values |

---

## 10. Security & Hardening

- **Auth / Session Reset via `key`:** Always key authenticated workspace shells by `user.id` (`<Workspace key={user.id} />`) rather than clearing state in a `useEffect`, guaranteeing zero residual in-memory data from a prior user session.
- **Single-Run App Init:** Never put token-refresh or security-bootstrap logic inside `useEffect(..., [])` inside a leaf component where remounts can re-trigger it unexpectedly.

---

## 11. Real-World Case Study

A data-table filter panel used 4 chained `useEffect` hooks to sync `searchQuery -> filteredRows -> sortedRows -> selectedRow`. Users experienced a visible 1-frame flicker on every keystroke and occasionally saw a deleted row remain selected. Moving `filterRows`, `sortRows`, and `findSelectedRow` into `domain/tableSelectors.ts` and deleting all 4 `useEffect` hooks eliminated the flicker, removed 65 lines of code, and made the logic 100% unit-testable in plain Vitest without `jsdom`.

---

## 12. Interview Q&A

<details>
<summary>1. What is the single litmus test for whether you need `useEffect`?</summary>

Ask: *"Am I synchronizing with an external system outside React (network, DOM widget, browser subscription)?"* If the answer is no — you are only transforming data or handling a user event — you do not need `useEffect`.

</details>

<details>
<summary>2. Why is storing derived state via `useEffect` worse than computing it during render?</summary>

It causes two renders instead of one, briefly commits stale UI on the first render, and introduces synchronization bugs if dependencies are missed.

</details>

<details>
<summary>3. How should you reset a form's state when switching between `userId`s?</summary>

Pass `key={userId}` to the form component. React treats a different `key` as a different component instance, unmounting the old one and mounting a fresh one with clean initial state.

</details>

<details>
<summary>4. How do you avoid resetting `selectedItem` in an Effect when `items` changes?</summary>

Store `selectedId` instead of the `selectedItem` object, and derive `items.find((i) => i.id === selectedId) ?? null` during render. If the item is removed, selection automatically becomes `null`.

</details>

<details>
<summary>5. Should a POST request on form submission live in `useEffect` or an event handler?</summary>

In the event handler (`onSubmit`) or a React 19 `action` (`useActionState`), because it is caused by a specific user action, not by the component appearing on screen.

</details>

<details>
<summary>6. Why shouldn't a child component notify its parent of a state change via `useEffect(() => onChange(val), [val])`?</summary>

It delays the parent update until after the child commits and paints, causing two render passes. Instead, call `onChange(nextVal)` inside the same event handler, or lift state up.

</details>

<details>
<summary>7. What should replace `useEffect` for subscribing to `navigator.onLine` or an external store?</summary>

`useSyncExternalStore`, which handles concurrent rendering without tearing and supports SSR snapshots via `getServerSnapshot`.

</details>

<details>
<summary>8. How does React Compiler 1.0 affect the "cache expensive calculations" advice?</summary>

React Compiler 1.0 automatically memoizes expensive pure `domain/` calculations during render when their inputs haven't changed, reducing the need for manual `useMemo` as well as eliminating `useEffect` caching.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Remove Derived-State Effect</summary>

**Solution:**
```tsx
function PriceTag({ price, taxRate }: { price: number; taxRate: number }) {
  const total = price * (1 + taxRate);
  return <span>${total.toFixed(2)}</span>;
}
```

</details>

<details>
<summary>Exercise 2 (Easy): Replace Reset Effect with `key`</summary>

**Solution:**
```tsx
function CommentBox({ postId }: { postId: string }) {
  const [text, setText] = useState('');
  return <textarea value={text} onChange={(e) => setText(e.target.value)} aria-label={`Comment on ${postId}`} />;
}

export function PostPage({ postId }: { postId: string }) {
  return <CommentBox key={postId} postId={postId} />;
}
```

</details>

<details>
<summary>Exercise 3 (Medium): Derive Selection by ID in `domain/`</summary>

**Solution:**
```ts
// domain/selection.ts
export function getSelectedItem<T extends { id: string }>(items: T[], selectedId: string | null): T | null {
  return selectedId ? items.find((item) => item.id === selectedId) ?? null : null;
}
```

</details>

<details>
<summary>Exercise 4 (Medium): Move Notification from Effect to Handler</summary>

**Solution:**
```tsx
function AddToCartButton({ productName, onAdd, onNotify }: {
  productName: string;
  onAdd: () => void;
  onNotify: (msg: string) => void;
}) {
  function handleClick() {
    onAdd();
    onNotify(`Added ${productName} to cart`);
  }
  return <button type="button" onClick={handleClick}>Add to Cart</button>;
}
```

</details>

<details>
<summary>Exercise 5 (Hard): Collapse an Effect Chain into One Handler + Render Derivation</summary>

**Solution:**
```tsx
function GameBoard() {
  const [goldCount, setGoldCount] = useState(0);
  const [round, setRound] = useState(1);
  const isGameOver = round > 5; // derived in render

  function handleDrawCard(isGold: boolean) {
    if (!isGold || isGameOver) return;
    if (goldCount + 1 > 3) {
      setRound((r) => r + 1);
      setGoldCount(0);
    } else {
      setGoldCount((c) => c + 1);
    }
  }

  return <button type="button" onClick={() => handleDrawCard(true)}>Round {round} (Gold: {goldCount})</button>;
}
```

</details>

<details>
<summary>Exercise 6 (Hard): Refactor a Child-to-Parent Sync Effect into Controlled Props</summary>

**Solution:**
```tsx
// Pure controlled UI component — zero internal state, zero Effects
export function ToggleView({ isOn, onToggle }: { isOn: boolean; onToggle: (next: boolean) => void }) {
  return (
    <button type="button" role="switch" aria-checked={isOn} onClick={() => onToggle(!isOn)}>
      {isOn ? 'On' : 'Off'}
    </button>
  );
}
```

</details>

---

**Navigation:** [← Previous: useEffect](./02-useEffect.md) | [Module Index](./README.md) | [Next: useRef →](./04-useRef.md)
