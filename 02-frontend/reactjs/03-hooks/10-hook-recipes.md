# Hook Recipes

- **Topic**: `03-hooks`
- **React version**: React 18+ / React 19+ (Typed TypeScript 7.0 recipes)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Tree-shakable single-hook files; place neutral DOM/browser recipes in `shared/dom-hooks/` and feature-specific recipes in `model/`. React Compiler 1.0 auto-memoizes returned helpers.

---

## 1. Concept Overview

Most React applications repeatedly solve the same small stateful problems: toggling booleans, debouncing search inputs, reading `localStorage`, detecting clicks outside a popover, and running pauseable intervals. Writing these typed recipes once—with proper cleanup, SSR guards, and layer placement—prevents subtle timer leaks and stale-closure bugs.

```mermaid
flowchart LR
    SD["shared/dom-hooks/ (useToggle, useMediaQuery, useOnClickOutside)"] --> UI["ui/ (Presentational)"]
    SD --> VM["model/ (useDebounce, useInterval, useSearchViewModel)"]
    DOM["domain/ (Zod schema for storage validation)"] --> VM
```

In our layered architecture:
- **`shared/dom-hooks/`** hosts neutral recipes (`useToggle`, `useMediaQuery`, `useOnClickOutside`, `useInterval`).
- **`model/`** composes recipes with `api/` and `domain/` (e.g., `useDebounce` feeding a TanStack Query key, or `useLocalStorage` validating payloads with a `domain/` Zod schema).
- **Prefer platform/library primitives** when a recipe grows complex: CSS media queries for pure styling, `useDeferredValue` for render priority, and TanStack Query instead of a hand-rolled `useFetch`.

---

## 2. Key Mechanics & Architecture

Every production-ready hook recipe shares four invariants:
1. **Functional state updaters** (`setValue((v) => !v)`) eliminate stale closures and empty dependency issues.
2. **Cleanup functions** (`clearTimeout`, `clearInterval`, `removeEventListener`, `AbortController.abort()`) prevent memory leaks on unmount or dependency changes.
3. **Latest-callback ref pattern** (or `useEffectEvent` in React 19.2+) keeps timers and listeners stable when callers pass inline arrow functions.
4. **SSR guards** (`typeof window !== 'undefined'` or `useSyncExternalStore` `getServerSnapshot`) prevent server crashes.

### Technical Characteristics Table

| Recipe | Execution Phase | Batching Semantics | StrictMode Behavior | React Compiler Impact |
| :--- | :--- | :--- | :--- | :--- |
| **`useToggle`** | Render + Event | Standard `useState` batching | Double-renders safely | Auto-memoizes `toggle` |
| **`useDebounce`** | Passive (`useEffect`) | Batches delayed `setState` | Clears & restarts timer on dev remount | Preserves effect boundary |
| **`useMediaQuery`** | Render (`useSyncExternalStore`) | Synchronous snapshot check | Extra `getSnapshot` check in dev | Recognizes external store read |
| **`useInterval`** | Passive (`useEffect`) | Batches tick updates | Clears & restarts interval cleanly | Preserves ref + effect |

---

## 3. Real-World Code Examples

### Example 1: `useToggle` and `useDebounce` (`shared/dom-hooks/` & `model/`)

```ts
// shared/dom-hooks/useToggle.ts
import { useCallback, useState } from 'react';

export function useToggle(initial = false) {
  const [value, setValue] = useState(initial);
  const toggle = useCallback(() => setValue((v) => !v), []);
  return [value, toggle, setValue] as const;
}
```

```ts
// shared/dom-hooks/useDebounce.ts
import { useEffect, useState } from 'react';

export function useDebounce<T>(value: T, delayMs = 300): T {
  const [debounced, setDebounced] = useState(value);

  useEffect(() => {
    const id = setTimeout(() => setDebounced(value), delayMs);
    return () => clearTimeout(id);
  }, [value, delayMs]);

  return debounced;
}
```

### Example 2: `useInterval` with Latest-Callback Ref (Zero Timer Resets)

```ts
// shared/dom-hooks/useInterval.ts
import { useEffect, useRef } from 'react';

export function useInterval(callback: () => void, delayMs: number | null) {
  const savedCallback = useRef(callback);

  useEffect(() => {
    savedCallback.current = callback;
  }, [callback]);

  useEffect(() => {
    if (delayMs === null) return;
    const id = setInterval(() => savedCallback.current(), delayMs);
    return () => clearInterval(id);
  }, [delayMs]);
}
```

### Example 3: `useOnClickOutside` (`shared/dom-hooks/`)

```ts
// shared/dom-hooks/useOnClickOutside.ts
import { useEffect, useRef, type RefObject } from 'react';

export function useOnClickOutside(
  ref: RefObject<HTMLElement | null>,
  handler: (event: PointerEvent) => void
) {
  const handlerRef = useRef(handler);
  handlerRef.current = handler;

  useEffect(() => {
    const listener = (event: PointerEvent) => {
      const el = ref.current;
      if (!el || el.contains(event.target as Node)) return;
      handlerRef.current(event);
    };
    document.addEventListener('pointerdown', listener);
    return () => document.removeEventListener('pointerdown', listener);
  }, [ref]);
}
```

### Example 4: Failure Mode — Hand-Rolled `useFetch` vs `api/` + TanStack Query

```tsx
// ❌ ANTI-PATTERN: Minimal useFetch lacks caching, deduplication, retries, and stale-while-revalidate
// ✅ CLEAN: Put typed fetchers in api/ and consume via useQuery in model/
// api/productApi.ts -> queryOptions({ queryKey: ['products', debouncedQuery], queryFn: ... })
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Putting `useDebounce` + `fetch` directly inside `ui/`** | Couples presentational JSX to network calls and timers. | Keep `useDebounce` + `useQuery` in `model/`, pass results to `ui/`. |
| **Putting `callback` in `useInterval`'s timer `useEffect` deps** | Inline arrow functions reset the interval on every render, starving the timer. | Store `callback` in a ref (or use `useEffectEvent`) and depend only on `[delayMs]`. |
| **Reading `window.localStorage` unguarded during SSR** | `window` is undefined on the server; throws `ReferenceError` or hydration mismatch. | Guard with `typeof window !== 'undefined'` or `useSyncExternalStore` `getServerSnapshot`. |
| **Trusting raw `JSON.parse(localStorage.getItem(key))`** | Corrupted or tampered storage values crash components at runtime. | Parse through a `domain/` Zod schema with a safe fallback. |
| **Using `useOnClickOutside` without `Escape` key handling** | Mouse/touch-only dismissal locks out keyboard and screen-reader users. | Pair `useOnClickOutside` with `useEscapeKey` and focus restoration. |
| **Using `usePrevious` to react to prop changes in an effect** | Adds an extra render cycle and effect synchronization bugs. | Derive state during render or adjust state when the event occurs. |

---

## 5. React Internals: Beneath the Abstraction

Recipes compose React's primitive hook nodes on the host Fiber:
- `useToggle` allocates a single `useState` queue + memoized `useCallback` slot.
- `useDebounce` allocates a `useState` slot plus a `HookPassive` effect node; each `value` change schedules a cleanup (`clearTimeout`) before scheduling the next timer.
- `useInterval` separates the mutable ref update (or layout/passive sync) from the timer effect so the underlying `setInterval` handle remains undisturbed across re-renders.

---

## 6. Performance, Bundling & React Compiler

- **Tree-Shaking**: Export each recipe from its own module (`shared/dom-hooks/useDebounce.ts`) rather than a giant barrel file with side effects, or use `usehooks-ts` which is ESM tree-shakable.
- **`useDebounce` vs `useDeferredValue`**: `useDebounce` delays *network requests* (e.g., API search); `useDeferredValue` keeps *local CPU rendering* responsive without artificial timer delays ([`../15-concurrent-and-modern-react/02-useDeferredValue.md`](../15-concurrent-and-modern-react/02-useDeferredValue.md)).
- **React Compiler 1.0**: Auto-memoizes callbacks passed into recipes, reducing the need for callers to wrap handlers in `useCallback`.

---

## 7. Accessibility (a11y) & Usability

- **Dismissible Overlays**: `useOnClickOutside` only covers pointer users. Always pair it with `Escape` key handling and return focus to the trigger button on close.
- **Reduced Motion**: Combine `useMediaQuery('(prefers-reduced-motion: reduce)')` with `motion/react` (`<MotionConfig reducedMotion="user">`) so animations respect OS preferences.
- **Live Search Announcements**: When `useDebounce` updates search results, announce result counts via an `aria-live="polite"` status region in `ui/`.

---

## 8. Testing & Verification Patterns

Test timer-based recipes (`useDebounce`, `useInterval`) deterministically with Vitest fake timers (`vi.useFakeTimers()`):

```tsx
import { renderHook, act } from '@testing-library/react';
import { describe, it, expect, vi, beforeEach, afterEach } from 'vitest';
import { useDebounce } from './useDebounce';

describe('useDebounce', () => {
  beforeEach(() => vi.useFakeTimers());
  afterEach(() => vi.useRealTimers());

  it('updates debounced value only after delay elapses', () => {
    const { result, rerender } = renderHook(({ val }) => useDebounce(val, 300), {
      initialProps: { val: 'a' },
    });

    rerender({ val: 'ab' });
    expect(result.current).toBe('a');

    act(() => vi.advanceTimersByTime(300));
    expect(result.current).toBe('ab');
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Recipes relied on `useEffect` + `useState` for `useMediaQuery` and `useLocalStorage`. | Manual `useCallback` required for stable return functions. |
| **React 18** | `useSyncExternalStore` enabled tear-free, SSR-safe `useMediaQuery` and `useLocalStorage`. | Migrate `matchMedia` and `storage` event listeners to `useSyncExternalStore`. |
| **React 19** | `useEffectEvent` (19.2+) simplifies `useInterval`/`useOnClickOutside` without ref boilerplate; Compiler 1.0 memoizes `useToggle`. | Prefer `useEffectEvent` over manual `savedCallback` refs in new React 19.2+ codebases. |

---

## 10. Security & Hardening

- **Never store tokens/secrets in `useLocalStorage`**: `localStorage` is readable by any JavaScript running on the origin (XSS risk). Keep auth tokens in `HttpOnly` cookies.
- **Validate storage payloads**: Always validate `JSON.parse` output with Zod (`schema.safeParse(...)`) before using persisted preferences.
- **Prevent Prototype Pollution**: Never merge parsed `localStorage` objects directly into state with `Object.assign` without schema validation.

---

## 11. Real-World Case Study

**Scenario**: An e-commerce search bar fired an API request on every keystroke, causing out-of-order responses and 429 rate-limit errors.
- **Layered Solution**:
  1. `shared/dom-hooks/useDebounce.ts` debounces `query` by 300 ms.
  2. `model/useCatalogSearchViewModel.ts` passes `debouncedQuery` into TanStack Query's `queryOptions` (`api/catalogApi.ts`).
  3. `ui/SearchBarView.tsx` binds the input immediately to `query` (zero typing lag) and renders `results`.
  - Result: API traffic dropped by ~78% while input latency stayed instant.

---

## 12. Interview Q&A

<details>
<summary>1. Why does `useToggle` use `setValue((v) => !v)` instead of `setValue(!value)`?</summary>

Using the functional updater `(v) => !v` avoids capturing `value` in a closure. That lets `toggle` have an empty dependency array `[]`, keeping its function reference 100% stable across all renders and immune to stale-closure bugs.
</details>

<details>
<summary>2. How does `useDebounce` prevent race conditions in search-as-you-type?</summary>

`useDebounce` itself prevents excessive requests by waiting until typing pauses for `delayMs`. To also prevent out-of-order responses when two debounced requests overlap, pair it with `AbortController` or TanStack Query's automatic cancellation/keyed caching.
</details>

<details>
<summary>3. When should you use `useDeferredValue` instead of `useDebounce`?</summary>

Use `useDebounce` to delay **side effects** like network requests. Use `useDeferredValue` to keep **synchronous React rendering** responsive when filtering or charting large local datasets without adding an artificial fixed timer delay.
</details>

<details>
<summary>4. Why does `useInterval` store `callback` in a `useRef`?</summary>

If `callback` were in the timer effect's dependency array, passing an inline arrow function would clear and restart `setInterval` on every render. If `callback` were omitted without a ref, the interval would call a stale closure from mount. Storing `callback` in a ref (or using `useEffectEvent`) solves both problems.
</details>

<details>
<summary>5. How do you make `useLocalStorage` sync across multiple browser tabs?</summary>

Subscribe to the browser's `window` `'storage'` event using `useSyncExternalStore` (which fires in other tabs of the same origin when `localStorage` changes), and validate the parsed JSON with a Zod schema.
</details>

<details>
<summary>6. Why is `pointerdown` often preferred over `mousedown` + `touchstart` in `useOnClickOutside`?</summary>

`pointerdown` unifies mouse, touch, and pen input into a single event listener, avoiding double-firing on hybrid touch/mouse devices and reducing listener overhead.
</details>

<details>
<summary>7. Why shouldn't a minimal `useFetch` hook be used in large production apps?</summary>

A basic `useFetch` lacks request deduplication across components, shared caching, background refetching, retries, pagination, and optimistic updates—all of which TanStack Query (`api/` + `model/`) provides out of the box.
</details>

<details>
<summary>8. How do you test `useInterval` or `useDebounce` without slow real-time waits?</summary>

Call `vi.useFakeTimers()` in `beforeEach` and `vi.useRealTimers()` in `afterEach`, then advance time deterministically inside `act(() => vi.advanceTimersByTime(ms))`.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Implement `usePrevious<T>`</summary>

Write a generic `usePrevious<T>(value: T): T | undefined` hook that returns the value from the previous committed render.

```tsx
import { useEffect, useRef } from 'react';

export function usePrevious<T>(value: T): T | undefined {
  const ref = useRef<T | undefined>(undefined);
  useEffect(() => {
    ref.current = value;
  }, [value]);
  return ref.current;
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Implement `useTimeout` with Pause Support</summary>

Create `useTimeout(callback: () => void, delayMs: number | null)` that clears automatically on unmount or when `delayMs` becomes `null`.

```tsx
import { useEffect, useRef } from 'react';

export function useTimeout(callback: () => void, delayMs: number | null) {
  const cbRef = useRef(callback);
  cbRef.current = callback;

  useEffect(() => {
    if (delayMs === null) return;
    const id = setTimeout(() => cbRef.current(), delayMs);
    return () => clearTimeout(id);
  }, [delayMs]);
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Zod-Validated `useLocalStorage<T>`</summary>

Build a type-safe `useLocalStorage` hook that accepts a Zod schema to safely parse stored JSON and falls back to `initialValue` on corruption.

```tsx
import { useEffect, useState } from 'react';
import { type ZodType } from 'zod';

export function useValidatedStorage<T>(key: string, schema: ZodType<T>, initialValue: T) {
  const [value, setValue] = useState<T>(() => {
    if (typeof window === 'undefined') return initialValue;
    try {
      const raw = window.localStorage.getItem(key);
      if (!raw) return initialValue;
      const parsed = schema.safeParse(JSON.parse(raw));
      return parsed.success ? parsed.data : initialValue;
    } catch {
      return initialValue;
    }
  });

  useEffect(() => {
    try { window.localStorage.setItem(key, JSON.stringify(value)); } catch { /* quota */ }
  }, [key, value]);

  return [value, setValue] as const;
}
```
</details>

<details>
<summary>Exercise 4 (Medium): `useDebouncedCallback` with Cancel</summary>

Implement a `useDebouncedCallback` hook returning `{ run, cancel }` so a form can flush or cancel a pending debounced save on submit.

```tsx
import { useCallback, useEffect, useRef } from 'react';

export function useDebouncedCallback<Args extends unknown[]>(fn: (...args: Args) => void, delayMs: number) {
  const fnRef = useRef(fn);
  fnRef.current = fn;
  const timerRef = useRef<ReturnType<typeof setTimeout> | null>(null);

  const cancel = useCallback(() => {
    if (timerRef.current) clearTimeout(timerRef.current);
  }, []);

  const run = useCallback((...args: Args) => {
    cancel();
    timerRef.current = setTimeout(() => fnRef.current(...args), delayMs);
  }, [cancel, delayMs]);

  useEffect(() => cancel, [cancel]);
  return { run, cancel };
}
```
</details>

<details>
<summary>Exercise 5 (Hard): `useCopyToClipboard` with Auto-Reset Status</summary>

Build a `shared/dom-hooks/useCopyToClipboard.ts` hook returning `{ copied, copy, error }` that resets `copied` to `false` after 2 seconds and handles clipboard permission errors cleanly.

```tsx
import { useCallback, useEffect, useRef, useState } from 'react';

export function useCopyToClipboard(resetMs = 2000) {
  const [copied, setCopied] = useState(false);
  const [error, setError] = useState<Error | null>(null);
  const timerRef = useRef<ReturnType<typeof setTimeout> | null>(null);

  useEffect(() => () => { if (timerRef.current) clearTimeout(timerRef.current); }, []);

  const copy = useCallback(async (text: string) => {
    try {
      await navigator.clipboard.writeText(text);
      setCopied(true);
      setError(null);
      if (timerRef.current) clearTimeout(timerRef.current);
      timerRef.current = setTimeout(() => setCopied(false), resetMs);
    } catch (err) {
      setCopied(false);
      setError(err instanceof Error ? err : new Error('Copy failed'));
    }
  }, [resetMs]);

  return { copied, copy, error };
}
```
</details>

<details>
<summary>Exercise 6 (Hard): `useIdle` Activity Detector</summary>

Implement `useIdle(timeoutMs: number): boolean` in `shared/dom-hooks/` that tracks `pointermove`, `keydown`, and `scroll` events and switches to `true` after `timeoutMs` of inactivity.

```tsx
import { useEffect, useState } from 'react';

export function useIdle(timeoutMs: number): boolean {
  const [isIdle, setIsIdle] = useState(false);

  useEffect(() => {
    let timer: ReturnType<typeof setTimeout>;
    const reset = () => {
      setIsIdle(false);
      clearTimeout(timer);
      timer = setTimeout(() => setIsIdle(true), timeoutMs);
    };
    const events = ['pointermove', 'keydown', 'scroll'] as const;
    events.forEach((ev) => window.addEventListener(ev, reset, { passive: true }));
    reset();
    return () => {
      clearTimeout(timer);
      events.forEach((ev) => window.removeEventListener(ev, reset));
    };
  }, [timeoutMs]);

  return isIdle;
}
```
</details>

---

**Navigation:** [← Previous: Custom Hooks](./09-custom-hooks.md) | [Module Index](./README.md) | [Next: useId →](./11-useId.md)
