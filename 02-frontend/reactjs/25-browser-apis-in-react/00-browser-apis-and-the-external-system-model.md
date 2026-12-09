# Browser APIs and the External System Model

- **Topic**: `25-browser-apis-in-react`
- **React version**: React 19+ (React 19.2+ for `useEffectEvent`, React 18+ for `useSyncExternalStore`)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, Playwright
- **Bundle / compiler notes**: Zero extra runtime dependencies; React Compiler 1.0 auto-memoizes derived snapshots, while `subscribe` callbacks passed to `useSyncExternalStore` must still maintain stable module-level or memoized references to avoid re-subscribing on every render.

---

## 1. Concept Overview

React owns the **Virtual DOM** and schedules updates inside its Fiber tree, but the browser is full of **external systems** that change independently of React: viewport intersections, element dimensions, OS color schemes, `localStorage`, network status, and tab visibility.

In plain words: a Browser API is any capability provided by `window`, `document`, or `navigator` that lives **outside** React's state model. To use one safely in React, you never mutate or read live browser state ad-hoc during render; instead, you **synchronize** React with that external system through two primary primitives:

1. **`useSyncExternalStore`** — when the Browser API represents a readable, subscribable value (e.g., `matchMedia`, `navigator.onLine`, `document.visibilityState`, `localStorage`).
2. **`useEffect` (or callback `ref`)** — when the Browser API attaches to a specific DOM node imperatively (e.g., `IntersectionObserver`, `ResizeObserver`, `MutationObserver`) or triggers a one-shot side effect.

```mermaid
flowchart LR
    subgraph External["Browser External System"]
        API["window / document / navigator / Observer"]
    end
    subgraph Shared["shared/dom-hooks/ (Neutral Layer)"]
        SES["useSyncExternalStore(subscribe, getSnapshot, getServerSnapshot)"]
        EFF["useEffect / callback ref + cleanup"]
    end
    subgraph Model["features/*/model/"]
        VM["useFeatureViewModel()"]
    end
    subgraph UI["features/*/ui/ (Pure Presentational)"]
        COMP["<PureComponent /> (props in, events out)"]
    end

    API -->|"events / callbacks"| SES
    API -->|"DOM node observations"| EFF
    SES --> VM
    EFF --> COMP
    VM -->|"typed props"| COMP
```

In our layered architecture:
- **`shared/dom-hooks/`** hosts neutral, framework-agnostic, SSR-safe, and StrictMode-safe hooks wrapping Browser APIs with zero business logic.
- **`ui/`** consumes either plain props from `model/` or neutral hooks from `shared/dom-hooks/`. It never imports `api/`, `state/`, `model/`, or `domain/`.

---

## 2. Key Mechanics & Architecture

### Choosing Between `useSyncExternalStore` and `useEffect`

| Browser API Shape | Recommended Primitive | Why |
| :--- | :--- | :--- |
| Global/singleton readable state with change events (`matchMedia`, `online`, `visibilityState`, `storage`) | `useSyncExternalStore` | Prevents **concurrent tearing** when React pauses/resumes renders; handles SSR via `getServerSnapshot` natively. |
| Element-scoped observer (`IntersectionObserver`, `ResizeObserver`, `MutationObserver`) | `useEffect` + `RefObject` (or callback `ref`) | Needs a mounted DOM node (`el`) from the commit phase; cleanup calls `observer.disconnect()`. |
| Imperative one-shot action (`navigator.clipboard.writeText`, `requestFullscreen`) | Event handler / `model/` action | Triggered directly by user gesture; no subscription needed. |

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | `getSnapshot` runs during **Render Phase** (must be pure and return cached/primitive values); `subscribe` and `useEffect` run during **Commit Phase**. |
| **Batching Semantics** | React 18+/19 batches state updates triggered inside native DOM event listeners and observer callbacks automatically. |
| **StrictMode Behavior** | React 19 StrictMode double-invokes `useEffect` setup/cleanup and `subscribe`/`unsubscribe` in development to verify zero leaked listeners or observers. |
| **React Compiler Impact** | React Compiler 1.0 memoizes JSX and derived values automatically, but `subscribe` passed to `useSyncExternalStore` must still be referentially stable (defined at module scope or stabilized) so React does not re-subscribe every render. |

---

## 3. Real-World Code Examples

### 3.1 SSR-Safe & StrictMode-Safe External Store Helper (`shared/dom-hooks/`)

```ts
// src/shared/dom-hooks/useBrowserEventValue.ts
import { useSyncExternalStore } from 'react';

/**
 * Subscribes to a global browser value that notifies via DOM events.
 * SSR-safe via explicit getServerSnapshot; StrictMode-safe via paired cleanup.
 */
export function useBrowserEventValue<T>(
  subscribe: (onStoreChange: () => void) => () => void,
  getSnapshot: () => T,
  getServerSnapshot: () => T,
): T {
  return useSyncExternalStore(subscribe, getSnapshot, getServerSnapshot);
}
```

### 3.2 Feature-Flagged / Neutral Hook Example: `useWindowWidth`

```ts
// src/shared/dom-hooks/useWindowWidth.ts
import { useSyncExternalStore } from 'react';

function subscribe(callback: () => void): () => void {
  if (typeof window === 'undefined') return () => {};
  window.addEventListener('resize', callback, { passive: true });
  return () => window.removeEventListener('resize', callback);
}

function getSnapshot(): number {
  return typeof window === 'undefined' ? 1024 : window.innerWidth;
}

function getServerSnapshot(): number {
  // Deterministic fallback avoids React hydration mismatches
  return 1024;
}

export function useWindowWidth(): number {
  return useSyncExternalStore(subscribe, getSnapshot, getServerSnapshot);
}
```

### 3.3 Pure `ui/` Component Consuming Props Only

```tsx
// src/features/layout/ui/ViewportBanner.tsx
export interface ViewportBannerProps {
  viewportWidth: number;
  isCompact: boolean;
}

export function ViewportBanner({ viewportWidth, isCompact }: ViewportBannerProps) {
  return (
    <aside
      aria-label="Viewport summary"
      className={isCompact ? 'rounded border p-2 text-xs' : 'rounded border p-4 text-sm'}
    >
      <span>Active width: {viewportWidth}px</span>
      <span> ({isCompact ? 'Compact' : 'Expanded'})</span>
    </aside>
  );
}
```

### 3.4 Failure Mode & Fix: Uncached Object Snapshots in `useSyncExternalStore`

```tsx
// BAD: getSnapshot returns a new object literal on every call -> infinite re-render loop!
function useBadViewport() {
  return useSyncExternalStore(
    subscribe,
    () => ({ width: window.innerWidth, height: window.innerHeight }),
    () => ({ width: 1024, height: 768 }),
  );
}
```

```text
Output (React dev console):
Warning: The result of getSnapshot should be cached to avoid an infinite loop
```

**Fix:** Return a primitive (`number`, `boolean`, `string`) or cache the snapshot object in module/closure state and only replace its reference when a field actually changes.

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Reading `window.innerWidth` directly in render without `useSyncExternalStore` | Causes hydration mismatch between SSR HTML and client render, plus tearing during concurrent transitions. | Use `useSyncExternalStore` with a deterministic `getServerSnapshot`. |
| Returning a fresh `{}` or `[]` from `getSnapshot` | React compares snapshots with `Object.is`; new references trigger an infinite re-render loop. | Return primitives or a cached immutable snapshot reference. |
| Calling `window.*` or `navigator.*` directly inside `domain/` | Violates `RR_ARCHITECTURE_RULES.md`; `domain/` must be pure TypeScript testable without DOM. | Pass measured values or capability interfaces into `domain/` functions. |
| Importing `useQuery` or Zustand inside `shared/dom-hooks/` | Couples neutral DOM hooks to app state or server caches. | Keep `shared/dom-hooks/` 100% framework- and feature-agnostic. |
| Forgetting cleanup in `useEffect` / `subscribe` | StrictMode double-invocation leaks duplicate listeners and stale callbacks. | Always return `() => observer.disconnect()` or `() => target.removeEventListener(...)`. |
| Using `useLayoutEffect` for SSR components without a guard | Triggers React SSR warning (`useLayoutEffect does nothing on the server`). | Prefer `useSyncExternalStore` (handles SSR via `getServerSnapshot`) or `useEffect`. |

---

## 5. React Internals: Beneath the Abstraction

Inside React's reconciler, `useSyncExternalStore` stores the last read snapshot on the Fiber's `memoizedState` hook node. During a concurrent render (e.g., inside `startTransition`), React may yield to higher-priority user input. Before committing the work-in-progress tree, React re-checks `Object.is(prevSnapshot, getSnapshot())`. If the external browser store mutated mid-render, React **synchronously restarts** the render at `SyncLane` priority so two components in the same commit never display conflicting values (no tearing).

For DOM observers wired via `useEffect`, React attaches the DOM node to `ref.current` during the **Commit Phase** (`commitMutationEffects`), then schedules `useEffect` callbacks asynchronously after paint (passive effects).

---

## 6. Performance, Bundling & React Compiler

- **Bundle size**: Wrapping Browser APIs in `shared/dom-hooks/` costs 0 KB of third-party dependencies and tree-shakes per hook.
- **Event listener overhead**: Always pass `{ passive: true }` for `scroll`, `touchstart`, and `wheel` listeners so the browser compositor does not block scrolling.
- **React Compiler 1.0**: Automatically memoizes JSX trees consuming hook return values. However, if you build a dynamic `subscribe` function inside a hook body (e.g., depending on a `query` string), wrap it or keep the dependency minimal so `useSyncExternalStore` does not tear down and re-attach listeners unnecessarily.

---

## 7. Accessibility (a11y) & Usability

- **Never trap or disorient users**: Browser API hooks (e.g., resize, visibility, scroll) should adapt layout smoothly without stealing keyboard focus (`element.focus()`) unexpectedly.
- **Respect OS preferences**: Pair layout/animation hooks with `prefers-reduced-motion` and `prefers-color-scheme` so assistive and motion-sensitive users have a comfortable experience (WCAG 2.2 SC 2.3.3).
- **Hydration stability**: Ensure `getServerSnapshot` renders meaningful, accessible markup before client hydration completes.

---

## 8. Testing & Verification Patterns

### 8.1 Unit Testing a Neutral Hook (`Vitest` + `jsdom`)

```tsx
// src/shared/dom-hooks/__tests__/useWindowWidth.test.tsx
import { act, renderHook } from '@testing-library/react';
import { describe, expect, it } from 'vitest';
import { useWindowWidth } from '../useWindowWidth';

describe('useWindowWidth', () => {
  it('updates when window resize fires', () => {
    Object.defineProperty(window, 'innerWidth', { writable: true, configurable: true, value: 1200 });
    const { result } = renderHook(() => useWindowWidth());
    expect(result.current).toBe(1200);

    act(() => {
      window.innerWidth = 640;
      window.dispatchEvent(new Event('resize'));
    });

    expect(result.current).toBe(640);
  });
});
```

### 8.2 Pure `ui/` Component Test (Props Only)

```tsx
// src/features/layout/ui/__tests__/ViewportBanner.test.tsx
import { render, screen } from '@testing-library/react';
import { describe, expect, it } from 'vitest';
import { ViewportBanner } from '../ViewportBanner';

describe('ViewportBanner', () => {
  it('renders compact label when isCompact is true', () => {
    render(<ViewportBanner viewportWidth={480} isCompact />);
    expect(screen.getByText(/480px/)).toBeInTheDocument();
    expect(screen.getByText(/Compact/)).toBeInTheDocument();
  });
});
```

### 8.3 Playwright Real-Browser Verification Notes

`jsdom` does not perform real CSS layout, paint, or media-query evaluation. For real-browser confidence, verify in Playwright (`@playwright/test`):
- `await page.setViewportSize({ width: 480, height: 800 })` and assert the rendered banner switches to `Compact`.
- Verify zero console hydration warnings when rendering SSR HTML.

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Manual `useEffect` + `useState` subscriptions | Susceptible to tearing in async rendering; required manual `isMounted` / SSR guards. |
| **React 18** | `useSyncExternalStore` introduced | Standardizes external store subscriptions, eliminates tearing, adds `getServerSnapshot`. |
| **React 19 (19.2–19.3)** | `useSyncExternalStore` + `ref` prop + `useEffectEvent` | `forwardRef` no longer needed when passing `ref` to custom `ui/` wrappers; `useEffectEvent` keeps non-reactive callbacks inside observer effects clean. |

---

## 10. Security & Hardening

- **Validate external payloads**: Browser APIs like `localStorage`, `BroadcastChannel`, and `window.name` can be tampered with by extensions or other tabs. Always parse untrusted data with a `domain/` Zod schema before using it.
- **No `innerHTML` from browser observers**: Never inject observed DOM text or storage strings via `dangerouslySetInnerHTML`.
- **Feature detection over User-Agent sniffing**: Always check `'IntersectionObserver' in window` rather than parsing `navigator.userAgent`.

---

## 11. Real-World Case Study

A SaaS analytics dashboard needs to adapt its chart density to viewport width, pause polling when the tab is hidden, and sync theme preferences across tabs. Instead of scattering `window.addEventListener` calls inside 14 chart components, the team places `useWindowWidth`, `usePageVisibility`, and `useMediaQuery` in `shared/dom-hooks/`. Feature view-models (`model/useDashboardViewModel.ts`) combine those signals with TanStack Query's `refetchInterval` and pass plain boolean/number props down to pure `ui/` chart cards. Unit tests run in milliseconds without mocking `fetch` inside UI tests.

---

## 12. Interview Q&A

<details>
<summary>1. Why does React distinguish between internal state and external systems?</summary>

React controls internal state (`useState`, `useReducer`) and can pause, replay, or batch renders safely. External systems (DOM observers, `window`, `localStorage`) mutate outside React's scheduler, so React needs explicit synchronization (`useSyncExternalStore` or `useEffect`) to stay consistent.

</details>

<details>
<summary>2. When should you use `useSyncExternalStore` instead of `useEffect`?</summary>

Use `useSyncExternalStore` when subscribing to an external value that can be read synchronously (`getSnapshot`) and emits change notifications (`subscribe`). Use `useEffect` when you need a mounted DOM `ref` to attach an observer (`IntersectionObserver`, `ResizeObserver`) or run imperative side effects.

</details>

<details>
<summary>3. What is "tearing" and how does `useSyncExternalStore` prevent it?</summary>

Tearing happens when two components in the same render pass read different values from a mutable external store because React yielded between rendering them. `useSyncExternalStore` detects snapshot changes before commit and forces a synchronous re-render.

</details>

<details>
<summary>4. Why is `getServerSnapshot` mandatory for SSR apps?</summary>

During SSR, `window` and `document` do not exist. `getServerSnapshot` provides a deterministic server-side value that matches the client's initial hydration pass, preventing hydration mismatch errors.

</details>

<details>
<summary>5. Why must `getSnapshot` return a cached value or primitive?</summary>

React compares the previous and current snapshots with `Object.is`. Returning a newly allocated `{}` or `[]` on every call makes `Object.is` return `false` every time, causing an infinite render loop.

</details>

<details>
<summary>6. How does React 19 StrictMode test Browser API hooks?</summary>

In development, StrictMode mounts, runs cleanup, and re-mounts effects (and re-subscribes stores). If a hook forgets to call `removeEventListener` or `observer.disconnect()`, duplicate listeners fire and bugs surface immediately.

</details>

<details>
<summary>7. Where do Browser API hooks live in our layered architecture?</summary>

Neutral, reusable hooks live in `shared/dom-hooks/` with zero business logic. Feature-specific orchestration lives in `features/<name>/model/`, and `ui/` components stay pure presentational.

</details>

<details>
<summary>8. Why is `jsdom` insufficient on its own for testing Browser APIs?</summary>

`jsdom` does not run a real layout engine, CSS media-query evaluator, or intersection/resize geometry. You mock the API in Vitest for fast unit tests and use Playwright in a real Chromium browser for geometry and visual verification.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Build an SSR-safe `useHasMounted` hook</summary>

Write a `useHasMounted` hook in `shared/dom-hooks/` using `useSyncExternalStore` that returns `false` on the server/hydration pass and `true` on the client without triggering `setState` inside `useEffect`.

```tsx
import { useSyncExternalStore } from 'react';

const emptySubscribe = () => () => {};

export function useHasMounted(): boolean {
  return useSyncExternalStore(
    emptySubscribe,
    () => true,
    () => false,
  );
}
```

</details>

<details>
<summary>Exercise 2 (Easy): Create a pure `ui/` `ClientOnlyBadge` component</summary>

Create a presentational component that accepts `isMounted: boolean` and `label: string` props and renders a fallback skeleton until mounted.

```tsx
export interface ClientOnlyBadgeProps {
  isMounted: boolean;
  label: string;
}

export function ClientOnlyBadge({ isMounted, label }: ClientOnlyBadgeProps) {
  if (!isMounted) {
    return <span aria-busy="true" className="inline-block h-5 w-20 animate-pulse rounded bg-slate-200" />;
  }
  return <span className="rounded bg-emerald-100 px-2 py-0.5 text-xs font-medium">{label}</span>;
}
```

</details>

<details>
<summary>Exercise 3 (Medium): Build `useBrowserEventValue` for `navigator.language`</summary>

Subscribe to the `languagechange` event on `window` using `useSyncExternalStore` with an SSR fallback of `'en-US'`.

```tsx
import { useSyncExternalStore } from 'react';

function subscribe(cb: () => void): () => void {
  if (typeof window === 'undefined') return () => {};
  window.addEventListener('languagechange', cb);
  return () => window.removeEventListener('languagechange', cb);
}

export function useBrowserLanguage(): string {
  return useSyncExternalStore(
    subscribe,
    () => (typeof navigator === 'undefined' ? 'en-US' : navigator.language),
    () => 'en-US',
  );
}
```

</details>

<details>
<summary>Exercise 4 (Medium): Write a Vitest test for `useBrowserLanguage`</summary>

Mock `navigator.language` with `Object.defineProperty`, render the hook with `renderHook`, dispatch `new Event('languagechange')`, and assert the updated value.

```tsx
import { act, renderHook } from '@testing-library/react';
import { describe, expect, it } from 'vitest';
import { useBrowserLanguage } from '../useBrowserLanguage';

describe('useBrowserLanguage', () => {
  it('updates on languagechange event', () => {
    Object.defineProperty(navigator, 'language', { configurable: true, value: 'en-US' });
    const { result } = renderHook(() => useBrowserLanguage());
    expect(result.current).toBe('en-US');

    act(() => {
      Object.defineProperty(navigator, 'language', { configurable: true, value: 'fr-FR' });
      window.dispatchEvent(new Event('languagechange'));
    });

    expect(result.current).toBe('fr-FR');
  });
});
```

</details>

<details>
<summary>Exercise 5 (Hard): Fix a tearing-prone external clock reader</summary>

Refactor a component that reads `Date.now()` directly during render into a subscribable external store in `shared/dom-hooks/` with a cached snapshot.

```tsx
import { useSyncExternalStore } from 'react';

let currentSecond = Math.floor(Date.now() / 1000);
const listeners = new Set<() => void>();
let timer: ReturnType<typeof setInterval> | null = null;

function subscribe(cb: () => void): () => void {
  listeners.add(cb);
  if (!timer && typeof window !== 'undefined') {
    timer = setInterval(() => {
      const next = Math.floor(Date.now() / 1000);
      if (next !== currentSecond) {
        currentSecond = next;
        listeners.forEach((l) => l());
      }
    }, 250);
  }
  return () => {
    listeners.delete(cb);
    if (listeners.size === 0 && timer) {
      clearInterval(timer);
      timer = null;
    }
  };
}

export function useUnixSecond(ssrFallback = 0): number {
  return useSyncExternalStore(subscribe, () => currentSecond, () => ssrFallback);
}
```

</details>

<details>
<summary>Exercise 6 (Hard): Refactor a fat component reading `window` directly into layered architecture</summary>

Separate a component that reads `window.innerWidth`, formats a breakpoint in `domain/`, and renders UI into `shared/dom-hooks/`, `domain/`, `model/`, and `ui/`.

```tsx
// domain/breakpoint.ts
export type Breakpoint = 'mobile' | 'desktop';
export const classifyWidth = (width: number): Breakpoint => (width < 768 ? 'mobile' : 'desktop');

// model/useResponsiveContainer.ts
import { useWindowWidth } from '../../../shared/dom-hooks/useWindowWidth';
import { classifyWidth } from '../domain/breakpoint';

export function useResponsiveModel() {
  const width = useWindowWidth();
  return { width, breakpoint: classifyWidth(width) };
}

// ui/ResponsiveBadge.tsx
export function ResponsiveBadge({ width, breakpoint }: { width: number; breakpoint: 'mobile' | 'desktop' }) {
  return <span data-breakpoint={breakpoint}>{width}px — {breakpoint}</span>;
}
```

</details>

---

**Navigation:** ← Previous: — | [Module Index](./README.md) | [Next: Intersection Observer →](./01-intersection-observer.md)
