# The State Reducer Pattern

- **Topic**: `05-component-design`
- **React version**: React 19+ (Pattern popularized by Kent C. Dodds / Downshift)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Replaces dozens of boolean override props with a single pure `stateReducer` callback; React Compiler 1.0 expects reducers to be pure functions.

---

## 1. Concept Overview

When building reusable widgets (dropdowns, accordions, multi-step wizards, toggles), consumers inevitably ask for edge-case overrides:
- *"Keep the dropdown open when selecting with Shift held."*
- *"Prevent toggling after 4 clicks unless reset."*
- *"Skip Step 3 in the checkout wizard for enterprise accounts."*

Adding a boolean prop for every request (`closeOnSelect`, `preventCloseOnShift`, `maxClicks`) causes **prop explosion**. The **State Reducer Pattern** solves this via **Inversion of Control (IoC)**: the hook computes its proposed next state (`changes`) using a default reducer, then passes `(currentState, { ...action, changes })` to an optional consumer-supplied `stateReducer`, committing whatever state the consumer returns.

```text
User Event ──► dispatch(action)
                    │
                    ▼
           defaultReducer(state, action) ──► proposed `changes`
                    │
                    ▼
           consumer stateReducer(state, { ...action, changes })
                    │  (Inspect, modify, or return `state` to veto!)
                    ▼
           Final Next State ──► Passed as props to pure ui/
```

### When to Use
- Reusable component libraries and complex widgets (`Combobox`, `Stepper`, `Toggle`, `Wizard`) with diverse consumer rules.
- Business workflows in `model/` where domain invariants (`domain/`) may veto or alter transitions.

### When NOT to Use
- Simple application components with fixed transitions—standard `useState` or props suffice.

---

## 2. Key Mechanics & Architecture

### The State Reducer Contract
1. **Action Types**: Exported as a `const` object (`ToggleActionTypes`) so consumers can switch on `action.type` safely.
2. **Default Reducer**: Pure function computing the baseline `changes` state.
3. **Consumer `stateReducer` Prop**: `(state, actionAndChanges) => State`. Defaults to `(_, { changes }) => changes`.
4. **Layering**: The reducer hook lives in `model/` (or `shared/dom-hooks/` for neutral UI widgets), calling pure rules from `domain/`, while `ui/` receives only resolved props (`on`, `clicks`, `onToggle`).

### Technical Characteristics Table

| Property / Feature | Behavior / Specification |
| :--- | :--- |
| **Execution Phase** | The reducer runs during the next Render (or eagerly during dispatch if React can bail out) and MUST be pure. |
| **Batching Semantics** | Multiple `dispatch` calls inside one event handler batch into a single commit in React 19. |
| **StrictMode Behavior** | React StrictMode **double-invokes** reducer functions in dev to catch impure mutations or side effects. |
| **React Compiler Impact** | Compiler optimizes hook outputs cleanly when `stateReducer` is a pure function. |

---

## 3. Real-World Code Examples

### Example 1: Domain Rule + State Reducer Hook (`domain/` + `model/`)

```ts
// domain/toggleRules.ts (pure TS: zero React)
export function canToggleWithCap(clickCount: number, maxClicks: number): boolean {
  return clickCount < maxClicks;
}
```

```tsx
// model/useToggleWithReducer.ts
import { useReducer } from 'react';
import { canToggleWithCap } from '../domain/toggleRules';

export const ToggleActionTypes = {
  toggle: 'TOGGLE',
  reset: 'RESET',
} as const;

export type ToggleAction =
  | { type: typeof ToggleActionTypes.toggle }
  | { type: typeof ToggleActionTypes.reset; initial: boolean };

export interface ToggleState {
  on: boolean;
  clicks: number;
}

export type ToggleStateReducer = (
  state: ToggleState,
  actionAndChanges: ToggleAction & { changes: ToggleState }
) => ToggleState;

function defaultToggleReducer(state: ToggleState, action: ToggleAction): ToggleState {
  switch (action.type) {
    case ToggleActionTypes.toggle:
      return { on: !state.on, clicks: state.clicks + 1 };
    case ToggleActionTypes.reset:
      return { on: action.initial, clicks: 0 };
  }
}

export function useToggleWithReducer({
  initial = false,
  stateReducer = (_state, { changes }) => changes,
}: {
  initial?: boolean;
  stateReducer?: ToggleStateReducer;
} = {}) {
  const [state, dispatch] = useReducer(
    (prev: ToggleState, action: ToggleAction) => {
      const changes = defaultToggleReducer(prev, action);
      return stateReducer(prev, { ...action, changes });
    },
    { on: initial, clicks: 0 }
  );

  return {
    on: state.on,
    clicks: state.clicks,
    toggle: () => dispatch({ type: ToggleActionTypes.toggle }),
    reset: () => dispatch({ type: ToggleActionTypes.reset, initial }),
  };
}
```

### Example 2: Thin Container + Pure `ui/` View

```tsx
// ui/RateLimitedToggleView.tsx (strictly presentational: props in, events out)
export interface RateLimitedToggleViewProps {
  on: boolean;
  clicks: number;
  locked: boolean;
  onToggle: () => void;
  onReset: () => void;
}

export function RateLimitedToggleView({
  on,
  clicks,
  locked,
  onToggle,
  onReset,
}: RateLimitedToggleViewProps) {
  return (
    <div>
      <button type="button" aria-pressed={on} onClick={onToggle}>
        {on ? 'ON' : 'OFF'} (Clicks: {clicks})
      </button>
      {locked && (
        <button type="button" onClick={onReset}>
          Reset Limit
        </button>
      )}
    </div>
  );
}
```

```tsx
// model/RateLimitedToggleContainer.tsx
import { canToggleWithCap } from '../domain/toggleRules';
import { RateLimitedToggleView } from '../ui/RateLimitedToggleView';
import { ToggleActionTypes, useToggleWithReducer } from './useToggleWithReducer';

export function RateLimitedToggleContainer({ maxClicks = 4 }: { maxClicks?: number }) {
  const { on, clicks, toggle, reset } = useToggleWithReducer({
    stateReducer: (state, actionAndChanges) => {
      if (actionAndChanges.type === ToggleActionTypes.toggle && !canToggleWithCap(state.clicks, maxClicks)) {
        return state; // Veto transition!
      }
      return actionAndChanges.changes;
    },
  });

  return (
    <RateLimitedToggleView
      on={on}
      clicks={clicks}
      locked={!canToggleWithCap(clicks, maxClicks)}
      onToggle={toggle}
      onReset={reset}
    />
  );
}
```

### Example 3: Edge Case — Modifying Proposed `changes` Instead of Vetoing

Consumers don't have to choose all-or-nothing. In a multi-select dropdown, a consumer can accept the newly selected item (`changes.selectedItems`) while forcing `isOpen: true` (`return { ...changes, isOpen: true }`) when Shift is held.

### Example 4: Failure Mode & Fix — Impure Side Effects Inside `stateReducer`

```tsx
// ❌ Failure Mode: Calling fetch() or mutating external state inside stateReducer
// React StrictMode invokes reducers TWICE in development, firing duplicate API calls!
const badReducer: ToggleStateReducer = (state, { changes }) => {
  fetch('/api/track-click'); // BUG: Impure side effect inside reducer!
  return changes;
};

// ✅ Fix: Keep stateReducer 100% pure; trigger side effects in event handlers or mutations in model/
```

### Example 5: Modern React 19 — Combining `useActionState` vs. `useReducer`

Use `useReducer` (with `stateReducer`) for synchronous, deterministic UI/workflow state machines. Use React 19's `useActionState` when transitions are asynchronous `<form>` submissions backed by server or API actions.

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Side effects (`fetch`, `toast`, `analytics`) inside `stateReducer`** | StrictMode double-invokes reducers, duplicating side effects. | Keep `stateReducer` pure; run side effects in event callbacks. |
| **Mutating `state` or `changes` in place** | Breaks React's `Object.is` bailout check and time-travel debugging. | Return a new object (`{ ...changes, isOpen: true }`). |
| **Forgetting the default `changes` fallback** | Returning `undefined` on unhandled action types crashes the widget. | Always end `stateReducer` with `return actionAndChanges.changes;`. |
| **Putting `useToggleWithReducer` directly inside `ui/`** | Couples presentational view to domain cap/veto rules. | Run the hook in `model/` and pass plain props to `ui/`. |
| **Using string literals instead of exported `ActionTypes`** | Typos (`'TOGLE'`) silently fall through to default behavior. | Export `as const` action type constants and discriminated unions. |
| **Overusing State Reducer for simple 2-state modals** | Adds unnecessary reducer boilerplate. | Use `useControllableState` or `useDisclosure`. |

---

## 5. React Internals: Beneath the Abstraction

1. **Reducer Execution Timing**: When `dispatch(action)` is called, React queues an update on the Fiber's hook queue. During the next Render pass, React runs `(prev, action) => stateReducer(prev, { ...action, changes: defaultReducer(prev, action) })`.
2. **Veto Bailout**: If `stateReducer` returns the exact `prev` reference (`Object.is(nextState, prevState) === true`) on a vetoed transition, React skips re-rendering child components—zero wasted DOM work!

---

## 6. Performance, Bundling & React Compiler

- **Referential Stability on Veto**: Returning `state` directly on a vetoed action preserves object identity, allowing React to bail out of re-rendering.
- **React Compiler 1.0**: Automatically memoizes the `toggle` and `reset` dispatch wrappers; consumers do not need manual `useCallback` around `dispatch` helpers.
- **Zero Dependencies**: Pure React `useReducer` + TypeScript discriminated unions add 0 KB of third-party bundle weight.

---

## 7. Accessibility (a11y) & Usability

- **Communicating Vetoed States**: If a `stateReducer` vetoes a toggle (e.g., max clicks reached), expose `locked` / `aria-disabled` or a visible `role="status"` message in `ui/` so keyboard and screen-reader users understand why clicking no longer changes state.
- **Keyboard Parity**: Always render a real `<button type="button">` for reset/toggle controls so Enter and Space work identically.

---

## 8. Testing & Verification Patterns

Test `domain/` rules, `model/` reducer hook (`renderHook`), and `ui/` (`props-only`) independently:

```tsx
import { act, renderHook } from '@testing-library/react';
import { describe, expect, it } from 'vitest';
import { ToggleActionTypes, useToggleWithReducer } from './useToggleWithReducer';

describe('useToggleWithReducer', () => {
  it('allows consumer stateReducer to veto toggle after 2 clicks', () => {
    const { result } = renderHook(() =>
      useToggleWithReducer({
        stateReducer: (state, action) => {
          if (action.type === ToggleActionTypes.toggle && state.clicks >= 2) {
            return state;
          }
          return action.changes;
        },
      })
    );

    act(() => result.current.toggle()); // clicks: 1, on: true
    act(() => result.current.toggle()); // clicks: 2, on: false
    act(() => result.current.toggle()); // vetoed!

    expect(result.current.clicks).toBe(2);
    expect(result.current.on).toBe(false);
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `useReducer` + State Reducer popularized in Downshift & Kent C. Dodds patterns. | Fully supported; TypeScript unions required manual `as const` boilerplate. |
| **React 18** | StrictMode double-invokes reducers in dev; automatic batching for all dispatches. | Audit existing `stateReducer` functions for accidental side effects. |
| **React 19** | `useReducer` type inference improved; `useActionState` added for async form actions. | Keep `stateReducer` for sync UI/workflow IoC; use `useActionState` for forms. |

---

## 10. Security & Hardening

- **Never Trust Client-Only Vetoes for Authorization**: A `stateReducer` vetoing an admin action in the browser is a UX convenience only—always enforce rate limits, permissions, and state transitions on the server.
- **Exhaustive Action Handling**: Use TypeScript discriminated unions so unexpected actions cannot inject arbitrary state keys.

---

## 11. Real-World Case Study

An enterprise onboarding wizard needed 4 regional variants: US accounts required tax-ID verification (Step 3), while EU accounts skipped Step 3 and required GDPR consent.
Instead of adding `skipTaxStep`, `requireGdpr`, and `isEuEnterprise` booleans to `<Wizard>`, the team exposed `stateReducer` on `useWizardModel`:
- `domain/wizardRules.ts` defines `getNextWizardStep(current, region)`.
- `model/useWizardViewModel.ts` accepts `stateReducer` and passes `{ step, canBack, canNext, goNext, goBack }` to `ui/WizardShellView.tsx`.

Result: Adding a new APAC workflow required 10 lines in a regional container with zero changes to `WizardShellView` or `useWizardModel`.

---

## 12. Interview Q&A

<details>
<summary>1. What problem does the State Reducer Pattern solve?</summary>

It prevents boolean prop explosion in reusable components by inverting control: the component computes its proposed `changes` and lets the consumer's `stateReducer` inspect, modify, or veto the transition.

</details>

<details>
<summary>2. How does a consumer veto a state transition in a `stateReducer`?</summary>

By returning the current `state` argument unchanged instead of `actionAndChanges.changes`.

</details>

<details>
<summary>3. Why must `stateReducer` be a pure function?</summary>

React StrictMode intentionally invokes reducers twice in development to detect side effects, and impure mutations break React's `Object.is` change detection.

</details>

<details>
<summary>4. What happens in React's reconciler when `stateReducer` returns `state` unchanged?</summary>

`Object.is(prevState, nextState)` is `true`, so React bails out of re-rendering the component and its children.

</details>

<details>
<summary>5. How do you type `actionAndChanges` safely in TypeScript?</summary>

Use a discriminated union of action objects intersected with `{ changes: State }`, and export `ActionTypes` as a `const` object.

</details>

<details>
<summary>6. When is `stateReducer` overkill compared to `useControllableState`?</summary>

If the parent just wants to own a single value (`open` or `value`), `useControllableState` is simpler. Use `stateReducer` when the component owns complex internal transitions that callers occasionally need to intercept.

</details>

<details>
<summary>7. How does `stateReducer` work alongside our `ui/` + `model/` + `domain/` layers?</summary>

`domain/` holds pure business rules (e.g., `canToggleWithCap`), `model/` runs `useToggleWithReducer` and applies the `stateReducer`, and `ui/` receives only resolved boolean/number props and callbacks.

</details>

<details>
<summary>8. When should you use `useActionState` (React 19) instead of `useReducer` with `stateReducer`?</summary>

Use `useActionState` for asynchronous `<form>` submissions and server/API mutations; use `useReducer` + `stateReducer` for synchronous, client-side interactive state machines.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Default Pass-Through `stateReducer`</summary>

Write the default fallback reducer signature for `useCounter({ stateReducer })` that returns `changes` when no custom reducer is passed.

```ts
export type CounterReducer = (
  state: { count: number },
  action: { type: 'INC' | 'DEC'; changes: { count: number } }
) => { count: number };

const defaultPassThrough: CounterReducer = (_state, { changes }) => changes;
```

</details>

<details>
<summary>Exercise 2 (Easy): Veto Negative Counts</summary>

Pass a `stateReducer` to `useCounter` that prevents `count` from going below `0`.

```ts
const nonNegativeReducer: CounterReducer = (state, action) => {
  if (action.changes.count < 0) return state;
  return action.changes;
};
```

</details>

<details>
<summary>Exercise 3 (Medium): Keep Dropdown Open on Item Select</summary>

Write a `stateReducer` for a `Dropdown` (`TOGGLE`, `SELECT_ITEM`) that keeps `isOpen: true` when `SELECT_ITEM` is dispatched.

```ts
type DropdownState = { isOpen: boolean; selectedId: string | null };
type DropdownAction =
  | { type: 'TOGGLE' }
  | { type: 'SELECT_ITEM'; id: string };

function multiSelectReducer(
  _state: DropdownState,
  action: DropdownAction & { changes: DropdownState }
): DropdownState {
  if (action.type === 'SELECT_ITEM') {
    return { ...action.changes, isOpen: true };
  }
  return action.changes;
}
```

</details>

<details>
<summary>Exercise 4 (Medium): Pure `domain/` Rule + `ui/` Locked Indicator</summary>

Extract a `canAdvanceStep(step, hasErrors)` rule into `domain/` and render a pure `ui/WizardFooterView.tsx` that disables "Next" when vetoed.

```tsx
// ui/WizardFooterView.tsx
export function WizardFooterView({
  canAdvance,
  onNext,
}: {
  canAdvance: boolean;
  onNext: () => void;
}) {
  return (
    <button type="button" disabled={!canAdvance} onClick={onNext}>
      Next Step
    </button>
  );
}
```

</details>

<details>
<summary>Exercise 5 (Hard): Two-Way Composition of Multiple `stateReducer`s</summary>

Write a `composeReducers(...reducers)` helper that chains multiple `stateReducer` functions in sequence.

```ts
export function composeReducers<S, A extends { changes: S }>(
  ...reducers: Array<(state: S, action: A) => S>
) {
  return (state: S, action: A): S =>
    reducers.reduce((acc, reducer) => reducer(state, { ...action, changes: acc }), action.changes);
}
```

</details>

<details>
<summary>Exercise 6 (Hard): Verify StrictMode Purity in Vitest</summary>

Wrap a `stateReducer` hook test in `<StrictMode>` to verify that double-invoking the reducer produces the exact same final state.

```tsx
import { StrictMode, type ReactNode } from 'react';
import { act, renderHook } from '@testing-library/react';
import { describe, expect, it } from 'vitest';
import { ToggleActionTypes, useToggleWithReducer } from './useToggleWithReducer';

describe('useToggleWithReducer in StrictMode', () => {
  it('stays deterministic under StrictMode double-invocation', () => {
    const wrapper = ({ children }: { children: ReactNode }) => <StrictMode>{children}</StrictMode>;
    const { result } = renderHook(
      () =>
        useToggleWithReducer({
          stateReducer: (s, a) => (a.type === ToggleActionTypes.toggle && s.clicks >= 1 ? s : a.changes),
        }),
      { wrapper }
    );
    act(() => result.current.toggle());
    act(() => result.current.toggle());
    expect(result.current.clicks).toBe(1);
    expect(result.current.on).toBe(true);
  });
});
```

</details>

---

**Navigation:** [← Previous: Slots & asChild Pattern](./05-slots-and-asChild-pattern.md) | [Module Index](./README.md) | [Next: Hooks as Services →](./07-hooks-as-services.md)
