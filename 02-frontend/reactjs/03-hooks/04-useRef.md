# useRef

- **Topic**: `03-hooks`
- **React version**: React 19+ (`ref` is a regular prop on function components, and ref callbacks support cleanup functions!)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: React Compiler 1.0 forbids reading or writing `ref.current` during render (enforced by `eslint-plugin-react-hooks` v7.1.1) to guarantee safe auto-memoization.

---

## 1. Concept Overview

`useRef(initialValue)` returns a persistent, mutable `{ current: initialValue }` container that **survives re-renders without triggering a re-render when mutated**. It serves two distinct roles:
1. **Escape hatch for non-visual bookkeeping:** Timer IDs, `AbortController` instances, previous values, or WebSocket handles.
2. **Imperative DOM access:** Focusing an input, scrolling, measuring `getBoundingClientRect()`, or mounting third-party canvas/map widgets.

```mermaid
flowchart LR
  R["useRef(null) -> { current: null }"] -->|Commit| D["DOM Node Attached: ref.current = input"]
  D -->|Handler / Effect| F["ref.current.focus()"]
  D -->|Unmount (React 19)| C["Ref Cleanup Callback Runs"]
```

In our layered architecture:
- **`ui/`**: Passes `ref` props to DOM elements (`<input ref={ref} />`) or `shared/dom-hooks/` observers (`useInView`, `useResizeObserver`). In React 19, `ui/` components accept `ref` directly as a regular prop (no `forwardRef`).
- **`model/`**: Holds non-visual bookkeeping refs (`timerRef`, `abortRef`).
- **`domain/`**: Pure TypeScript — zero refs.

---

## 2. Key Mechanics & Architecture

1. **Identity Stability:** React returns the **exact same** `{ current }` object on every render of that component instance.
2. **No Re-Renders on Mutation:** Assigning `ref.current = 123` never schedules a render. If the UI depends on it, use `useState`.
3. **Render Purity Rule:** Never read or write `ref.current` during render (except lazy one-time initialization `if (ref.current === null) ref.current = createExpensive()`). Read/write refs in **event handlers** or **effects**.
4. **React 19 `ref` as a Regular Prop:** Function components receive `{ ref, ...props }` directly — `forwardRef` is legacy/unnecessary in React 19+.
5. **React 19 Ref Cleanup Callbacks:** A callback passed to `ref={(node) => { ...; return () => cleanup(); }}` can return a cleanup function that runs automatically when the element unmounts or the ref changes (just like `useEffect`).

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Ref object created in Render; DOM `ref.current` & ref callbacks run in Commit phase |
| **Batching Semantics** | Not applicable — mutating `ref.current` is synchronous and does not queue renders |
| **StrictMode Behavior** | Ref callbacks (and React 19 ref cleanups) run `attach -> cleanup -> attach` in dev |
| **React Compiler Impact** | Reading/writing `ref.current` in render causes Compiler lint errors & memoization bailout |

---

## 3. Real-World Code Examples

### Basic: Bookkeeping Timer ID Without Re-Renders

```tsx
function Stopwatch() {
  const [elapsedMs, setElapsedMs] = useState(0);
  const intervalRef = useRef<ReturnType<typeof setInterval> | null>(null);

  function handleStart() {
    if (intervalRef.current !== null) clearInterval(intervalRef.current);
    const start = Date.now() - elapsedMs;
    intervalRef.current = setInterval(() => setElapsedMs(Date.now() - start), 50);
  }

  function handleStop() {
    if (intervalRef.current !== null) {
      clearInterval(intervalRef.current);
      intervalRef.current = null;
    }
  }

  return (
    <div>
      <output>{(elapsedMs / 1000).toFixed(2)}s</output>
      <button type="button" onClick={handleStart}>Start</button>
      <button type="button" onClick={handleStop}>Stop</button>
    </div>
  );
}
```

### Realistic: React 19 `ref` Prop in `ui/` + Ref Cleanup Callback

```tsx
// shared/ui/SearchInput.tsx (React 19: ref is a normal prop — NO forwardRef)
import type { ComponentPropsWithRef } from 'react';

export interface SearchInputProps extends ComponentPropsWithRef<'input'> {
  label: string;
}

export function SearchInput({ label, ref, ...rest }: SearchInputProps) {
  return (
    <label>
      <span>{label}</span>
      <input ref={ref} {...rest} />
    </label>
  );
}
```

```tsx
// Ref callback with React 19 cleanup (e.g., ResizeObserver in shared/dom-hooks/)
function MeasuredPanel({ onResize }: { onResize: (width: number) => void }) {
  const refCallback = (node: HTMLDivElement | null) => {
    if (!node) return;
    const observer = new ResizeObserver(([entry]) => {
      onResize(entry.contentRect.width);
    });
    observer.observe(node);
    // React 19 cleanup callback runs automatically on unmount!
    return () => observer.disconnect();
  };

  return <div ref={refCallback}>Resizable content</div>;
}
```

### Edge Case: Dynamic List Refs via `Map`

Since you cannot call `useRef` inside `.map()`, store a `Map<string, HTMLElement>` in a single ref:

```tsx
function ScrollableList({ items }: { items: Array<{ id: string; label: string }> }) {
  const itemNodesRef = useRef(new Map<string, HTMLLIElement>());

  return (
    <ul>
      {items.map((item) => (
        <li
          key={item.id}
          ref={(node) => {
            const map = itemNodesRef.current;
            if (node) map.set(item.id, node);
            return () => {
              map.delete(item.id);
            };
          }}
        >
          {item.label}
        </li>
      ))}
    </ul>
  );
}
```

### Failure Mode & Fix: Reading `ref.current` During Render

```tsx
// ❌ Broken: render output depends on mutable ref.current (impure + stale on first render)
function BadCounter() {
  const countRef = useRef(0);
  return <button onClick={() => { countRef.current += 1; }}>{countRef.current}</button>;
}

// ✅ Fixed: anything displayed on screen belongs in useState
function GoodCounter() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount((c) => c + 1)}>{count}</button>;
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Using `useRef` for data shown in JSX | Mutating `ref.current` never triggers a re-render | Use `useState` for all rendered UI state |
| Reading/writing `ref.current` during render | Breaks render purity & React Compiler memoization | Read/write refs only in event handlers or Effects |
| Wrapping new components in `forwardRef` | Legacy React 18 boilerplate | Accept `ref` directly as a prop in React 19+ |
| Assuming `ref.current` is populated on mount render | DOM refs are `null` until Commit phase | Access `ref.current?.focus()` inside `useEffect` or handlers |
| Mutating React-managed DOM children via `ref.current.innerHTML` | Desynchronizes React's Fiber tree from the real DOM | Keep DOM mutations to focus, scroll, media, or isolated portals |
| Ignoring `null` on `inputRef.current.focus()` | Throws `TypeError` if element unmounted | Use optional chaining: `inputRef.current?.focus()` |

---

## 5. React Internals: Beneath the Abstraction

`useRef` is the simplest hook on a Fiber:

```text
hook.memoizedState = { current: initialValue }
```

On update renders, `updateRef()` simply returns `hook.memoizedState` untouched. For DOM elements, during the **Commit** phase (`commitAttachRef` / `commitDetachRef`), React assigns `ref.current = instance` (or invokes the ref callback and stores its returned cleanup function on `fiber.refCleanup` in React 19).

---

## 6. Performance, Bundling & React Compiler

- **Zero Re-Render Overhead:** Updating `ref.current` (e.g., tracking scroll position or timer IDs) bypasses React's scheduler and reconciliation completely.
- **React Compiler 1.0:** Compiler validates that `ref.current` is not read/written during render; keeping refs in handlers/effects allows Compiler to memoize JSX around them safely.
- **No `forwardRef` Wrapper:** Accepting `ref` as a regular prop in React 19 eliminates wrapper closures and reduces component tree depth in DevTools.

---

## 7. Accessibility (a11y) & Usability

- **Programmatic Focus Management:** Use `ref` + `.focus()` to move focus to an error summary (`role="alert"`) on invalid form submission or into a newly opened dialog, and restore focus to the trigger button on close.
- **Never Steal Focus Unexpectedly:** Only call `.focus()` in direct response to a user action or explicit modal/route transition.

---

## 8. Testing & Verification Patterns

Verify React 19 `ref` prop forwarding and ref cleanup callbacks in Vitest:

```tsx
// Verified in rr-scratch-workspace (Vitest 5.1 + RTL 16)
test('calls ref cleanup callback on unmount', () => {
  const { rerender } = render(<Host show={true} />);
  rerender(<Host show={false} />);
  expect(log).toEqual(['attach:INPUT', 'cleanup:ref']);
});
```

```text
Output:
 ✓ 04-useRef React 19 ref prop & cleanup callback > calls ref cleanup callback on unmount
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `forwardRef` required for function components; ref callbacks called with `null` on unmount | Legacy string refs deprecated |
| **React 18** | StrictMode double-invokes ref callbacks in dev; `useRef<T>(null)` vs `MutableRefObject<T>` TS split | Ensure ref callbacks handle `null` |
| **React 19 (19.0–19.3)** | `ref` is a normal prop (`forwardRef` deprecated); ref callbacks support cleanup functions; Fragment Refs in 19.3; `useRef()` requires 1 arg in TS (`useRef<T>(null)`) | Remove `forwardRef`; return cleanup from ref callbacks |

---

## 10. Security & Hardening

- **Avoid `ref.current.innerHTML = ...`:** Direct DOM HTML injection via refs bypasses React's automatic XSS escaping. Render JSX or sanitize with DOMPurify if unavoidable.
- **Iframe / Third-Party Widget Refs:** Always dispose third-party widget instances in React 19 ref cleanup callbacks to prevent detached DOM nodes from retaining event listeners or memory.

---

## 11. Real-World Case Study

A dashboard embedded a charting library inside 12 cards using `useEffect` + `useRef` without cleanup, leaving orphaned `ResizeObserver` instances on route changes and leaking ~80 MB per navigation. Switching to a React 19 ref cleanup callback inside `shared/dom-hooks/useChartMount.ts` guaranteed deterministic `chart.destroy()` and `observer.disconnect()` on unmount, eliminating the memory leak completely.

---

## 12. Interview Q&A

<details>
<summary>1. What is the fundamental difference between `useRef` and `useState`?</summary>

Both persist values across renders, but updating `useState` schedules a re-render with a new snapshot, whereas mutating `ref.current` is synchronous and does **not** trigger a re-render.

</details>

<details>
<summary>2. Why shouldn't you read or write `ref.current` during render?</summary>

Rendering must be pure. Reading/writing `ref.current` during render makes JSX depend on mutable external state that React doesn't track, breaking Concurrent Rendering and React Compiler 1.0 memoization.

</details>

<details>
<summary>3. How did `ref` passing to custom components change in React 19?</summary>

In React 19, `ref` is passed as an ordinary prop (`function MyInput({ ref, ...props })`), making `forwardRef` unnecessary for new code.

</details>

<details>
<summary>4. What do React 19 ref cleanup callbacks do?</summary>

When a ref callback returns a cleanup function `() => void`, React invokes that cleanup automatically when the element unmounts or the ref callback changes — replacing the old `if (node === null)` branch.

</details>

<details>
<summary>5. How do you store refs for a dynamic list of items without breaking Rules of Hooks?</summary>

Store a `Map<string, HTMLElement>` inside a single `useRef(new Map())` and use a ref callback on each list item to `map.set(id, node)` on attach and `map.delete(id)` in cleanup.

</details>

<details>
<summary>6. When is writing `ref.current` during render acceptable?</summary>

Only for lazy one-time initialization of an expensive non-DOM object: `if (ref.current === null) ref.current = new HeavyParser();` (and never read it to alter JSX output conditionally).

</details>

<details>
<summary>7. Why is `inputRef.current` `null` right after `useRef(null)` on initial render?</summary>

DOM nodes are not created until the Commit phase, which happens after the Render function finishes. Therefore `ref.current` is populated only inside `useEffect`, `useLayoutEffect`, ref callbacks, or event handlers.

</details>

<details>
<summary>8. How does TypeScript 7 + `@types/react` 19 change `useRef()`?</summary>

In React 19 types, `useRef` requires an initial argument (e.g., `useRef<HTMLInputElement | null>(null)`). Calling `useRef()` with zero arguments is a TypeScript error.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Focus an Input via a Button Click</summary>

**Solution:**
```tsx
import { useRef } from 'react';

export function QuickFocus() {
  const inputRef = useRef<HTMLInputElement | null>(null);
  return (
    <div>
      <input ref={inputRef} aria-label="Search query" />
      <button type="button" onClick={() => inputRef.current?.focus()}>Focus</button>
    </div>
  );
}
```

</details>

<details>
<summary>Exercise 2 (Easy): Build a React 19 `ui/` Input Accepting `ref` as a Prop</summary>

**Solution:**
```tsx
import type { ComponentPropsWithRef } from 'react';

export function TextField({ label, ref, ...props }: ComponentPropsWithRef<'input'> & { label: string }) {
  return (
    <label>
      {label}
      <input ref={ref} {...props} />
    </label>
  );
}
```

</details>

<details>
<summary>Exercise 3 (Medium): Track Previous Prop Value Using a Ref in an Effect</summary>

**Solution:**
```tsx
import { useEffect, useRef, useState } from 'react';

export function usePrevious<T>(value: T): T | undefined {
  const prevRef = useRef<T | undefined>(undefined);
  useEffect(() => {
    prevRef.current = value;
  }, [value]);
  return prevRef.current; // Note: only safe if caller doesn't mutate; prefer deriving in state when possible
}
```

</details>

<details>
<summary>Exercise 4 (Medium): Implement a React 19 Ref Cleanup Callback for Event Listeners</summary>

**Solution:**
```tsx
function HoverTracker({ onHover }: { onHover: (hovering: boolean) => void }) {
  const refCallback = (node: HTMLDivElement | null) => {
    if (!node) return;
    const enter = () => onHover(true);
    const leave = () => onHover(false);
    node.addEventListener('mouseenter', enter);
    node.addEventListener('mouseleave', leave);
    return () => {
      node.removeEventListener('mouseenter', enter);
      node.removeEventListener('mouseleave', leave);
    };
  };

  return <div ref={refCallback}>Hover me</div>;
}
```

</details>

<details>
<summary>Exercise 5 (Hard): Dynamic List Scroll-Into-View via `Map` Ref + Cleanup</summary>

**Solution:**
```tsx
import { useRef } from 'react';

export function SectionNav({ sections }: { sections: Array<{ id: string; title: string }> }) {
  const nodesRef = useRef(new Map<string, HTMLElement>());

  function scrollTo(id: string) {
    nodesRef.current.get(id)?.scrollIntoView({ behavior: 'smooth' });
  }

  return (
    <div>
      <nav>
        {sections.map((s) => (
          <button key={s.id} type="button" onClick={() => scrollTo(s.id)}>{s.title}</button>
        ))}
      </nav>
      {sections.map((s) => (
        <section
          key={s.id}
          ref={(el) => {
            const map = nodesRef.current;
            if (el) map.set(s.id, el);
            return () => { map.delete(s.id); };
          }}
        >
          <h2>{s.title}</h2>
        </section>
      ))}
    </div>
  );
}
```

</details>

<details>
<summary>Exercise 6 (Hard): Abort In-Flight Imperative Action Using `useRef` in `model/`</summary>

**Solution:**
```ts
import { useRef, useState } from 'react';

export function useManualSearchViewModel(searchApi: (q: string, signal: AbortSignal) => Promise<string[]>) {
  const abortRef = useRef<AbortController | null>(null);
  const [results, setResults] = useState<string[]>([]);

  async function runSearch(query: string) {
    abortRef.current?.abort();
    const controller = new AbortController();
    abortRef.current = controller;
    try {
      const data = await searchApi(query, controller.signal);
      setResults(data);
    } catch (err) {
      if ((err as Error).name !== 'AbortError') throw err;
    }
  }

  return { results, runSearch };
}
```

</details>

---

**Navigation:** [← Previous: You Might Not Need an Effect](./03-you-might-not-need-an-effect.md) | [Module Index](./README.md) | [Next: useContext →](./05-useContext.md)
