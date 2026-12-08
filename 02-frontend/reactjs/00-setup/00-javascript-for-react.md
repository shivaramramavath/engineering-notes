# JavaScript for React

- **Topic**: `00-setup`
- **React version**: React 19+ (19.3)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: React Compiler 1.0 relies on JavaScript immutability and pure-expression semantics; ES module (`import`/`export`) syntax enables Vite 8.4 (Rolldown) tree-shaking.

---

## 1. Concept Overview

React is "just JavaScript" (plus JSX syntax that compiles to JavaScript function calls). Most early friction in React is not React's API—it is JavaScript semantics that React relies on in nearly every line: **immutability**, **closures**, **destructuring**, **ES modules**, and **async Promises**.

```mermaid
flowchart LR
    A["JavaScript Core"] --> B["domain/ (Pure TS/JS)"]
    A --> C["api/ (async/await + fetch)"]
    A --> D["model/ (Closures + Hooks)"]
    A --> E["ui/ (Destructuring + JSX + map)"]
```

In our [layered architecture](./03-project-structure.md):
- **`domain/`** uses pure JS/TS (`map`, `filter`, `reduce`, object spread, `??`) with zero React imports.
- **`api/`** uses `async`/`await`, `fetch`, and `res.ok` error handling.
- **`model/`** uses closures and destructuring to compose hooks and view-models.
- **`ui/`** uses destructured props, rest/spread, and `.map()` to render declarative JSX.

---

## 2. Key Mechanics & Architecture

### Core Language Primitives in React

1. **`const`, `let`, and Arrow Functions**: Default to `const`; use `let` only for reassignment; never `var`. Arrow functions without braces implicitly return expressions (`(n) => n * 2`); braces require an explicit `return`.
2. **Destructuring (Object & Array)**: Object destructuring matches **by key** (used for component props and hook/query return objects, with optional renaming `{ data: users }` and defaults `{ subtitle = "No subtitle" }`). Array destructuring is **positional** (used for `[count, setCount] = useState(0)`).
3. **Spread & Rest (`...`)**: Spread creates shallow copies without mutating originals (`{ ...user, role: "owner" }`, `[...items, 4]`). Rest collects remaining props (`function Button({ children, ...rest })`).
4. **Optional Chaining (`?.`) & Nullish Coalescing (`??`)**: `user.address?.city` returns `undefined` instead of throwing. `score ?? 100` falls back **only** on `null` or `undefined`, whereas `score || 100` replaces `0`, `""`, and `false`.
5. **Non-Mutating Array Methods**: `map`, `filter`, `find`, and `reduce` return new values. Avoid `push`, `splice`, and in-place `sort` on state arrays; copy first (`[...arr].sort()` or `arr.toSorted()`).
6. **Closures**: Every React render creates new functions that close over **that render's** props and state snapshot.
7. **Promises & `async`/`await`**: `fetch()` only rejects on network failure—it does **not** reject on HTTP `404` or `500`, so you must check `res.ok`.
8. **Truthiness**: Falsy values are `false`, `0`, `-0`, `0n`, `""`, `null`, `undefined`, `NaN`. Everything else—including `"0"`, `[]`, and `{}`—is truthy.

### Technical Characteristics Table

| Dimension | JavaScript / React Behavior |
| :--- | :--- |
| **Execution Phase** | Component functions execute during the **Render Phase**; event handlers and `useEffect` callbacks execute during/after the **Commit Phase**. |
| **Batching Semantics** | Multiple state updates inside an event handler, `Promise`, or `setTimeout` are automatically batched into a single re-render in React 18/19. |
| **StrictMode Behavior** | In development, `StrictMode` double-invokes render functions and pure initializers to expose accidental mutations and impure closures. |
| **React Compiler Impact** | React Compiler 1.0 statically analyzes data flow and mutability; mutating props or state in place violates its assumptions and breaks auto-memoization. |

---

## 3. Real-World Code Examples

### 3.1 Basic: Non-Mutating Array & Nullish Coalescing

```js
const users = [
  { id: 1, name: "Ada", active: true, score: 0 },
  { id: 2, name: "Linus", active: false, score: 42 },
];

console.log("names:", users.map((u) => u.name));
console.log("or vs nullish:", users[0].score || 100, users[0].score ?? 100);
```

Output:

```text
names: [ 'Ada', 'Linus' ]
or vs nullish: 100 0
```

### 3.2 Realistic (Layered): `domain/`, `api/`, `model/`, and `ui/`

```ts
// features/users/domain/userRules.ts — Pure TS (no React)
export interface User {
  readonly id: number;
  readonly name: string;
  readonly active: boolean;
  readonly score: number;
}

export const getActiveUserNames = (users: readonly User[]): string[] =>
  users.filter((u) => u.active).map((u) => u.name);
```

```ts
// features/users/api/userApi.ts — async/await with res.ok guard
import type { User } from "../domain/userRules";

export interface UserApiClient {
  fetchUser(id: number): Promise<User>;
}

export const createHttpUserApi = (): UserApiClient => ({
  async fetchUser(id) {
    const res = await fetch(`/api/users/${id}`);
    if (!res.ok) throw new Error(`HTTP ${res.status}`);
    return res.json() as Promise<User>;
  },
});
```

```tsx
// features/users/ui/UserBadge.tsx — Presentational UI only (props in, events out)
interface UserBadgeProps {
  name: string;
  score?: number;
  onSelect: () => void;
}

export function UserBadge({ name, score, onSelect }: UserBadgeProps) {
  const displayScore = score ?? 0; // preserves 0!
  return (
    <button type="button" onClick={onSelect}>
      {name} — Score: {displayScore}
    </button>
  );
}
```

### 3.3 Edge Case: Truthiness in JSX (`0` Leaking into the DOM)

```tsx
// Failure mode: when count is 0, JSX renders the literal text "0"
function BadInbox({ count }: { count: number }) {
  return <div>{count && <span>{count} unread</span>}</div>;
}

// Fix: coerce to a strict boolean
function GoodInbox({ count }: { count: number }) {
  return <div>{count > 0 && <span>{count} unread</span>}</div>;
}
```

See [Conditional Rendering](../01-fundamentals/04-conditional-rendering.md) for more patterns.

### 3.4 Modern React 19: `ref` as a Regular Prop & Rest/Spread

In React 19, `forwardRef` is no longer needed—`ref` is destructured directly like any other prop:

```tsx
import type { ComponentPropsWithRef } from "react";

export function TextInput({ ref, ...rest }: ComponentPropsWithRef<"input">) {
  return <input ref={ref} {...rest} />;
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| `state.push(item)` or `arr.sort()` directly on state | Mutates the existing reference; React `Object.is` check sees no change and skips re-rendering | Use `[...state, item]` or `[...arr].sort()` / `arr.toSorted()` |
| `count \|\| 20` for numeric defaults | `\|\|` treats `0` and `""` as falsy and overwrites them | Use nullish coalescing: `count ?? 20` |
| `{items.length && <List />}` | `0 && <List />` evaluates to `0`, which React renders as text `"0"` | Use `items.length > 0 && <List />` or a ternary |
| Omitting `res.ok` check on `fetch` | `fetch` only rejects on network errors, not HTTP 4xx/5xx responses | Check `if (!res.ok) throw new Error(...)` before `res.json()` |
| Mixing default and named imports (`import Button` vs `import { Button }`) | Results in `undefined` component at runtime | Standardize on named exports across `ui/` and `domain/` |
| Importing `api/` or `fetch` inside `ui/` components | Violates layer boundaries; couples rendering to network I/O | Keep `fetch` in `api/`, compose in `model/`, pass data as props to `ui/` |

---

## 5. React Internals: Beneath the Abstraction

React's reconciliation and state model depend directly on JavaScript **reference equality** (`Object.is`) and **lexical closures**:
- When `setState(next)` is called, React compares the previous and next values with `Object.is`. If you mutate an object in place (`user.name = "Grace"; setUser(user)`), `Object.is(prev, next)` is `true` and React bails out of rendering.
- Every render invocation creates a fresh lexical scope. Functions defined inside that render capture a **snapshot** of props and state for that commit (explained in [State as a Snapshot](../02-state-and-rendering/00-state-and-snapshots.md)).
- React Compiler 1.0 lowers component JavaScript into a High-level Intermediate Representation (HIR) and tracks **mutability** and **aliasing**. Code that follows JS immutability rules compiles cleanly to fine-grained memoized blocks.

---

## 6. Performance, Bundling & React Compiler

- **ES Modules & Tree-Shaking**: Static `import { formatDate } from "./utils"` allows Vite 8.4 (powered by Rolldown) to drop unused exports from production bundles. Dynamic `require()` or namespace `import *` can hinder tree-shaking.
- **Avoid Object Spread Abuse in Hot Loops**: Creating new objects via `{ ...obj }` in `O(n²)` loops allocates unnecessary garbage; prefer single-pass `map`/`reduce` in `domain/`.
- **React Compiler 1.0**: Auto-memoizes inline arrow callbacks (`onClick={() => onSelect(id)}`) and derived arrays inside components when rules of React are followed.

---

## 7. Accessibility (a11y) & Usability

- When using rest/spread (`{...rest}`) on `ui/` primitives like `<button {...rest}>`, always default `type="button"` unless explicitly overridden (`type = "button"`), preventing accidental form submissions inside `<form>` elements.
- Preserve `aria-*` and `id` attributes through `...rest` so screen-reader bindings (`aria-describedby`, `aria-labelledby`) are never silently dropped.

---

## 8. Testing & Verification Patterns

```ts
// features/users/domain/userRules.test.ts — Pure domain unit test (zero React/DOM)
import { describe, expect, it } from "vitest";
import { getActiveUserNames } from "./userRules";

describe("getActiveUserNames", () => {
  it("returns names of active users without mutating input", () => {
    const input = [
      { id: 1, name: "Ada", active: true, score: 0 },
      { id: 2, name: "Linus", active: false, score: 42 },
    ];
    expect(getActiveUserNames(input)).toEqual(["Ada"]);
    expect(input).toHaveLength(2);
  });
});
```

For `ui/` components, test strictly via props and callbacks using `@testing-library/react` with zero network mocks or providers.

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | New JSX Transform (`react-jsx`) | No longer required to `import React from "react"` in every file |
| **React 18** | Automatic batching for Promises/timeouts | Multiple `setState` calls inside `async` functions batch into one render |
| **React 19** | `ref` as regular prop; `forwardRef` deprecated | Destructure `ref` directly in function props instead of wrapping in `forwardRef` |

---

## 10. Security & Hardening

- **Never spread untrusted server objects onto DOM elements**: `<div {...serverData} />` can inject unexpected event handlers or `dangerouslySetInnerHTML`. Explicitly pick allowed props in `ui/`.
- **Avoid `eval()` and `new Function()`**: They break Content Security Policy (CSP) and open XSS vectors.
- **Validate API JSON at the boundary**: Use Zod in `domain/` or `api/` rather than trusting `await res.json()` shapes blindly.

---

## 11. Real-World Case Study

In a production e-commerce cart, an engineer initially wrote `cart.items.push(newItem); setCart(cart);` inside a UI button handler. Because the array reference did not change, React skipped re-rendering, and `cart.total || "Free"` displayed `"Free"` when a `$0` promotional item was miscalculated. Refactoring moved cart calculation into pure `domain/cartRules.ts` (`[...cart.items, newItem]` and `total ?? 0`), moved `fetch` into `api/cartApi.ts` with `res.ok` checks, and left `ui/CartSummary.tsx` as a pure props-in/events-out component.

---

## 12. Interview Q&A

<details>
<summary>1. Why does mutating an array or object in React state prevent a re-render?</summary>

React compares the previous and next state references using `Object.is`. Mutating in place keeps the same object reference, so `Object.is(prevState, nextState)` returns `true` and React bails out of re-rendering.

</details>

<details>
<summary>2. What is the difference between `||` and `??` in React props and defaults?</summary>

`||` falls back on any falsy value (`0`, `""`, `false`, `null`, `undefined`, `NaN`). `??` (nullish coalescing) falls back **only** on `null` or `undefined`, preserving valid `0`, `""`, and `false` values.

</details>

<details>
<summary>3. Why does `{count && <Badge />}` render `0` on screen when `count` is `0`?</summary>

In JavaScript, `0 && <Badge />` short-circuits and evaluates to `0`. React ignores `false`, `null`, and `undefined` in JSX, but renders numbers (`0`) as text nodes. Fix it with `count > 0 && <Badge />`.

</details>

<details>
<summary>4. How do closures cause "stale state" in React event handlers or effects?</summary>

Each render creates a new function that closes over that render's state and props snapshot. If an async callback or effect reads a closed-over variable from an older render without updating dependencies or using a functional updater (`setCount(c => c + 1)`), it sees the stale value.

</details>

<details>
<summary>5. Why must you check `res.ok` when using `fetch` with `async/await`?</summary>

`fetch()` only rejects its Promise on network failures or aborted requests. HTTP error statuses like `404` or `500` still resolve normally with `res.ok === false`.

</details>

<details>
<summary>6. What is the difference between named exports and default exports in a layered codebase?</summary>

Named exports (`export function Button`) enforce exact symbol names across imports and refactor cleanly in IDEs. Default exports (`export default function Button`) allow arbitrary import names, which can cause confusion; most layered React codebases prefer named exports.

</details>

<details>
<summary>7. Why is `Array.prototype.sort()` dangerous on React state or props?</summary>

`sort()` mutates the array in place. Calling `items.sort(...)` on props or state mutates data owned by a parent or React's state store. Copy first (`[...items].sort(...)`) or use `items.toSorted(...)`.

</details>

<details>
<summary>8. How does React 19 change forwarding `ref` in custom input components?</summary>

In React 19, `ref` is passed as a standard prop, so you can destructure `({ ref, ...rest })` directly instead of wrapping the component with `React.forwardRef`.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Fix a Mutating State Update</summary>

Rewrite `addTag` so it returns a new array without mutating `tags`:

```ts
// Solution
export const addTag = (tags: readonly string[], nextTag: string): string[] =>
  tags.includes(nextTag) ? [...tags] : [...tags, nextTag];
```

</details>

<details>
<summary>Exercise 2 (Easy): Preserve Zero with Nullish Coalescing</summary>

Fix `formatBadgeCount` so `0` displays `"0"` and `undefined` displays `"—"`:

```ts
// Solution
export const formatBadgeCount = (count?: number | null): string =>
  String(count ?? "—");
```

</details>

<details>
<summary>Exercise 3 (Medium): Safe `fetch` Wrapper in `api/`</summary>

Write a typed `fetchJson<T>` helper that rejects on non-2xx HTTP responses:

```ts
// Solution
export async function fetchJson<T>(url: string, init?: RequestInit): Promise<T> {
  const res = await fetch(url, init);
  if (!res.ok) {
    throw new Error(`Request failed (${res.status} ${res.statusText})`);
  }
  return res.json() as Promise<T>;
}
```

</details>

<details>
<summary>Exercise 4 (Medium): Fix JSX `0` Leak in a Presentational Component</summary>

Refactor `NotificationBell` so `unreadCount === 0` renders no badge:

```tsx
// Solution
interface NotificationBellProps {
  unreadCount: number;
  onOpen: () => void;
}

export function NotificationBell({ unreadCount, onOpen }: NotificationBellProps) {
  return (
    <button type="button" onClick={onOpen} aria-label="Notifications">
      Bell {unreadCount > 0 ? <span>({unreadCount})</span> : null}
    </button>
  );
}
```

</details>

<details>
<summary>Exercise 5 (Hard): Non-Mutating Sort & Filter in `domain/`</summary>

Write a pure function `getTopActiveUsers` that filters active users, sorts by `score` descending without mutating the input, and returns the top `limit` names:

```ts
// Solution
export interface ScoredUser {
  readonly id: string;
  readonly name: string;
  readonly active: boolean;
  readonly score: number;
}

export const getTopActiveUsers = (
  users: readonly ScoredUser[],
  limit: number,
): string[] =>
  users
    .filter((u) => u.active)
    .toSorted((a, b) => b.score - a.score)
    .slice(0, Math.max(0, limit))
    .map((u) => u.name);
```

</details>

<details>
<summary>Exercise 6 (Hard): React 19 Ref-Prop Input with Safe Rest Spreading</summary>

Build a `ui/LabeledInput.tsx` component using React 19 `ref` prop that defaults `type="text"` and omits dangerous overrides:

```tsx
// Solution
import type { ComponentPropsWithRef } from "react";

interface LabeledInputProps
  extends Omit<ComponentPropsWithRef<"input">, "dangerouslySetInnerHTML"> {
  id: string;
  label: string;
}

export function LabeledInput({
  id,
  label,
  type = "text",
  ref,
  ...rest
}: LabeledInputProps) {
  return (
    <div>
      <label htmlFor={id}>{label}</label>
      <input id={id} ref={ref} type={type} {...rest} />
    </div>
  );
}
```

</details>

---

**Navigation:** ← Previous: — | [Module Index](./README.md) | [Next: Node.js and npm →](./01-node-and-npm.md)
