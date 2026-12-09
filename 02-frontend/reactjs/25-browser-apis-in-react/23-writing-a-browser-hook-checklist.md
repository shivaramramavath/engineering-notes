# Writing a Browser Hook Checklist

- **Topic**: `25-browser-apis-in-react`
- **React version**: React 19+ (19.3)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, Playwright
- **Bundle / compiler notes**: Neutral `shared/dom-hooks/` hooks tree-shake cleanly, avoid coupling to `features/*`, and remain compatible with React Compiler 1.0 rules of React.

---

## 1. Concept Overview

Every browser API hook in `shared/dom-hooks/`—whether wrapping `matchMedia`, `IntersectionObserver`, `Clipboard`, `Fullscreen`, or `Navigator`—faces the exact same production hazards: **SSR crashes**, **hydration mismatches**, **React 19 StrictMode double-mounts**, **concurrent tearing**, **memory/listener leaks**, and **feature-boundary violations**.

Rather than re-inventing safety guards on each hook, this note establishes a **10-point production checklist** so every custom browser hook you author is SSR-safe, StrictMode-safe, tear-free, and cleanly decoupled from `ui/` and `domain/`.

```text
Browser API Request
   ├── 1. Is it an external store/event? ──▶ YES: useSyncExternalStore (with getServerSnapshot!)
   │                                       └── NO (imperative ref/effect): useEffect + cleanup
   ├── 2. SSR & Hydration safe? ──▶ typeof window/document !== 'undefined', deterministic initial snapshot
   ├── 3. StrictMode idempotent? ──▶ exact listener/observer/rAF/AbortController cleanup
   └── 4. Layer placement? ──▶ shared/dom-hooks/ (neutral) -> model/ -> ui/ (props only)
```

---

## 2. Key Mechanics & Architecture

### The 10-Point Browser Hook Checklist

1. **Layer Neutrality (`shared/dom-hooks/`)**: Zero imports from `features/*`, `api/`, `state/`, or `domain/` business rules.
2. **SSR Guard**: Never touch `window`, `document`, `navigator`, or `localStorage` at module evaluation or unguarded in render.
3. **Hydration Determinism**: `getServerSnapshot` (or initial `useState`) MUST match the first client render before `useEffect` syncs—avoiding React hydration mismatch warnings.
4. **Choose `useSyncExternalStore` for External Subscriptions**: If browser state can change outside React (`online`, `matchMedia`, `fullscreenElement`, `visibilityState`), use `useSyncExternalStore(subscribe, getSnapshot, getServerSnapshot)`.
5. **Snapshot Reference Stability**: `getSnapshot` MUST return a primitive or cached/same-reference object when nothing changed—returning a fresh `{ width, height }` literal on every call causes an infinite loop in `useSyncExternalStore`!
6. **Feature Detection & Graceful Degradation**: Check `'IntersectionObserver' in window` or `navigator.clipboard?.writeText` and expose `isSupported: boolean` or a clean fallback.
7. **StrictMode Idempotency**: Every `addEventListener`, `observe()`, `requestAnimationFrame`, `setTimeout`, `Worker`, or `transferControlToOffscreen()` must be cleanly reversed or guarded on unmount/remount.
8. **Abort & Race Guards**: Cancel in-flight async browser calls (`Permissions`, `Clipboard`, `Geolocation`, `fetch`) via `AbortController` or a `cancelled` flag.
9. **Stable Callback Handling (`useEffectEvent`)**: Use React 19.2+ `useEffectEvent` for event callbacks so inline parent lambdas don't tear down and re-attach DOM listeners.
10. **Performance Discipline**: Pass `{ passive: true }` for scroll/wheel/touch, coalesce with `rAF`, and keep high-frequency values out of React state.

### Technical Characteristics Table

| Property / Feature | Behavior / Specification |
| :--- | :--- |
| **Execution Phase** | `useSyncExternalStore` reads snapshot in Render; `useEffect` attaches imperative observers in Passive Effect |
| **Batching Semantics** | External DOM callbacks run as browser tasks; React 19 batches `setState` inside them |
| **StrictMode Behavior** | Double-mount in dev verifies cleanup symmetry (`add` + `remove`, `observe` + `disconnect`) |
| **React Compiler Impact** | Compiler requires hooks to obey Rules of React; keep `subscribe`/`getSnapshot` pure & module-scoped |

---

## 3. Real-World Code Examples

### Example 1: Basic / Foundational Pattern (Checklist-Compliant `useDocumentVisibility.ts`)

```ts
// shared/dom-hooks/useDocumentVisibility.ts
import { useSyncExternalStore } from 'react';

function subscribe(callback: () => void): () => void {
  if (typeof document === 'undefined') return () => {};
  document.addEventListener('visibilitychange', callback);
  return () => document.removeEventListener('visibilitychange', callback);
}

function getSnapshot(): DocumentVisibilityState {
  if (typeof document === 'undefined') return 'visible';
  return document.visibilityState;
}

function getServerSnapshot(): DocumentVisibilityState {
  return 'visible';
}

export function useDocumentVisibility(): DocumentVisibilityState {
  return useSyncExternalStore(subscribe, getSnapshot, getServerSnapshot);
}
```
Output:
```text
SSR: 'visible' -> Hydration: 'visible' (zero mismatch)
User switches tab -> visibilitychange -> 'hidden'
User returns -> visibilitychange -> 'visible'
```

### Example 2: Production / Real-World Integration (Before/After Fat Component Refactoring)

**Before (Fat component violating layers, SSR, StrictMode, and snapshot stability):**
```tsx
// BAD: Browser API + business logic + UI all mixed together
export function NetworkBannerBad() {
  const [online, setOnline] = useState(navigator.onLine); // Crashes SSR!
  useEffect(() => {
    window.addEventListener('online', () => setOnline(true)); // Anonymous fn never removed!
  }, []);
  return <div>{online ? 'Online' : 'Offline — retrying queue...'}</div>;
}
```

**After (Layered: `shared/dom-hooks/` + `model/` + pure `ui/`):**
```ts
// shared/dom-hooks/useOnlineStatus.ts
import { useSyncExternalStore } from 'react';

function subscribe(cb: () => void): () => void {
  if (typeof window === 'undefined') return () => {};
  window.addEventListener('online', cb);
  window.addEventListener('offline', cb);
  return () => {
    window.removeEventListener('online', cb);
    window.removeEventListener('offline', cb);
  };
}

export function useOnlineStatus(): boolean {
  return useSyncExternalStore(
    subscribe,
    () => (typeof navigator === 'undefined' ? true : navigator.onLine),
    () => true,
  );
}
```

```tsx
// features/network/ui/NetworkStatusBanner.tsx — Pure UI (props in, zero DOM hooks)
export function NetworkStatusBanner({ isOnline }: { isOnline: boolean }) {
  if (isOnline) return null;
  return (
    <div role="status" className="bg-amber-100 px-4 py-2 text-sm text-amber-900">
      You are offline. Changes will sync when reconnected.
    </div>
  );
}
```
Output:
```html
<div role="status" class="bg-amber-100 px-4 py-2 text-sm text-amber-900">
  You are offline. Changes will sync when reconnected.
</div>
```

### Example 3: Edge Case / Complex Scenario (Caching Object Snapshots in `useSyncExternalStore`)

If `getSnapshot` returns an object (`{ width, height }`), cache the last snapshot and only replace it when values actually change:

```ts
// shared/dom-hooks/useViewportSize.ts
import { useSyncExternalStore } from 'react';

interface ViewportSize {
  width: number;
  height: number;
}

const SERVER_SNAPSHOT: ViewportSize = { width: 0, height: 0 };
let cached: ViewportSize = SERVER_SNAPSHOT;

function getSnapshot(): ViewportSize {
  if (typeof window === 'undefined') return SERVER_SNAPSHOT;
  const width = window.innerWidth;
  const height = window.innerHeight;
  if (cached.width === width && cached.height === height) return cached;
  cached = { width, height };
  return cached;
}

function subscribe(cb: () => void): () => void {
  if (typeof window === 'undefined') return () => {};
  window.addEventListener('resize', cb, { passive: true });
  return () => window.removeEventListener('resize', cb);
}

export function useViewportSize(): ViewportSize {
  return useSyncExternalStore(subscribe, getSnapshot, () => SERVER_SNAPSHOT);
}
```
Output:
```text
Subsequent renders with unchanged window size return the exact same `cached` reference -> 0 infinite loops.
```

### Example 4: Failure Mode / Pitfall & Remediation

Returning a fresh object literal `() => ({ width: window.innerWidth })` from `getSnapshot` triggers React's `"The result of getSnapshot should be cached to avoid an infinite loop"` error:

```ts
// BAD: Fresh object on every call fails Object.is(prev, next)!
useSyncExternalStore(subscribe, () => ({ w: window.innerWidth }), () => ({ w: 0 }));

// GOOD: Return primitive OR cached object reference (see Example 3)
useSyncExternalStore(subscribe, () => window.innerWidth, () => 0);
```
Output:
```text
BAD: Warning: The result of getSnapshot should be cached to avoid an infinite loop -> Maximum update depth exceeded.
GOOD: Stable reference; renders only when innerWidth actually changes.
```

### Example 5: Idiomatic Modern React 19 Pattern (`useEffectEvent` + `AbortController` Template)

Combine `useEffectEvent` with `AbortController` for any async browser permission/API hook so callbacks never cause re-subscriptions and unmounts abort pending work cleanly.

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Returning a new `{}` or `[]` from `getSnapshot` | `useSyncExternalStore` uses `Object.is` and loops infinitely | Return primitives or a module-level cached object |
| Reading `window.innerWidth` in `useState` initializer in SSR | Server renders `0` or crashes; client renders `1440` -> hydration mismatch | Use deterministic `getServerSnapshot` or sync in `useEffect` |
| Passing anonymous `() => setX(...)` to `addEventListener` | `removeEventListener` needs the exact function reference | Store named `const onChange = ...` and remove it in cleanup |
| Omitting `getServerSnapshot` in `useSyncExternalStore` | React throws during SSR / `renderToString` | Always provide the 3rd argument `getServerSnapshot` |
| Putting feature business logic inside `shared/dom-hooks/` | Breaks reusability and creates circular feature dependencies | Keep `shared/dom-hooks/` 100% domain-agnostic |
| Importing `shared/dom-hooks/` directly inside `shared/ui/` primitives | Couples design-system primitives to browser globals | Pass state & callbacks as props from `model/` containers |

---

## 5. React Internals: Beneath the Abstraction

During render, `useSyncExternalStore` calls `getSnapshot()` (on client) or `getServerSnapshot()` (during SSR/hydration) and stores `{ value, getSnapshot }` on the Fiber's hook node. After commit, React runs a layout/passive consistency check and attaches `subscribe(handleStoreChange)`. If an external event mutates the store between render and commit, React detects `Object.is(prev, next) === false` and forces a synchronous re-render to prevent **tearing**.

---

## 6. Performance, Bundling & React Compiler

- **Module-level `subscribe` / `getSnapshot`**: Defining them outside the hook body guarantees referential stability, preventing `useSyncExternalStore` from unsubscribing and resubscribing on every render.
- **React Compiler 1.0**: Compiler automatically memoizes hook return values and downstream props in `model/`.

---

## 7. Accessibility (a11y) & Usability

- **Graceful degradation**: When `isSupported === false` (e.g., older browser or restricted iframe), `ui/` should hide the unsupported control or show a clear non-blocking message rather than a broken button.
- **Reduced motion & contrast**: Always respect OS media preferences (`prefers-reduced-motion`, `prefers-color-scheme`) via `useSyncExternalStore`-backed media query hooks.

---

## 8. Testing & Verification Patterns

Every hook in `shared/dom-hooks/` should pass a 4-part verification suite:
1. **SSR check**: Call `renderToString(<ComponentUsingHook />)` in Node/Vitest without `window` and verify zero crashes and deterministic markup.
2. **StrictMode check**: Wrap `renderHook` in `<React.StrictMode>` and assert listeners/observers attach and clean up symmetrically.
3. **Unmounted cleanup check**: Spy on `removeEventListener` / `disconnect` / `cancelAnimationFrame` / `terminate` on `unmount()`.
4. **Playwright real-browser check**: Verify the real browser API (permissions, Top Layer, clipboard, scroll) in Chromium.

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `useEffect` + `useState` for external subscriptions | Prone to tearing if concurrent features were enabled |
| **React 18** | `useSyncExternalStore` + `getServerSnapshot` introduced | Migrate all external browser event subscriptions to `useSyncExternalStore` |
| **React 19 (19.3)** | `useEffectEvent` (19.2+) + React Compiler 1.0 + native `ref` props | Use `useEffectEvent` in imperative effect hooks; keep `subscribe` module-scoped |

---

## 10. Security & Hardening

- **Sanitize external browser inputs**: Data read from `localStorage`, `URLSearchParams`, `Clipboard`, `BroadcastChannel`, or `postMessage` is untrusted external input—validate with Zod (`domain/`) before using in state or API calls.
- **Permissions & user gestures**: Never spam permission prompts (`Notification`, `Geolocation`, `Camera`) on mount; trigger only from explicit user intent.

---

## 11. Real-World Case Study

Standardizing 14 ad-hoc browser hooks across a monorepo onto this 10-point checklist caught 3 SSR hydration mismatches (`window.matchMedia` in `useState`), 2 StrictMode listener leaks (anonymous `addEventListener` callbacks), and 1 `useSyncExternalStore` infinite loop (uncached object snapshot).

---

## 12. Interview Q&A

<details>
<summary>1. When should a browser hook use <code>useSyncExternalStore</code> vs <code>useEffect</code> + <code>useState</code>?</summary>
Use <code>useSyncExternalStore</code> whenever reading a synchronous external browser state that changes via events (<code>online</code>, <code>matchMedia</code>, <code>visibilityState</code>, <code>fullscreenElement</code>). Use <code>useEffect</code> for imperative lifecycle resources (Workers, Observers with callbacks, <code>rAF</code> animations, object URLs).
</details>

<details>
<summary>2. Why does returning a new object literal from <code>getSnapshot</code> cause an infinite loop?</summary>
<code>useSyncExternalStore</code> compares snapshots with <code>Object.is</code>. A new <code>{}</code> on every call is never <code>Object.is</code>-equal to the previous one, causing React to assume the store mutated and re-render endlessly.
</details>

<details>
<summary>3. Why is <code>getServerSnapshot</code> mandatory for SSR-compatible <code>useSyncExternalStore</code> hooks?</summary>
During server rendering and hydration, React invokes <code>getServerSnapshot</code> instead of <code>getSnapshot</code>. Without it, React throws an error during SSR, and if it differs from the initial client snapshot, hydration mismatches occur.
</details>

<details>
<summary>4. What does wrapping a hook test in <code>&lt;StrictMode&gt;</code> catch?</summary>
It catches missing <code>removeEventListener</code> calls, non-idempotent <code>transferControlToOffscreen()</code> or <code>showModal()</code> calls, and uncancelled timers/<code>rAF</code> handles.
</details>

<details>
<summary>5. Why should <code>subscribe</code> and <code>getSnapshot</code> be defined outside the hook body when possible?</summary>
Module-level functions have stable references across renders, so <code>useSyncExternalStore</code> won't unnecessarily unsubscribe and re-subscribe on every re-render.
</details>

<details>
<summary>6. How does React 19's <code>useEffectEvent</code> help imperative browser hooks?</summary>
It lets an effect listener call the latest user-provided callback without listing that callback in the <code>useEffect</code> dependency array, avoiding listener churn.
</details>

<details>
<summary>7. Why should <code>shared/dom-hooks/</code> never import from <code>features/*</code>?</summary>
<code>shared/dom-hooks/</code> is a neutral infrastructure layer. Importing feature business rules creates circular dependencies and prevents reuse across features.
</details>

<details>
<summary>8. What is the difference between SSR safety and Hydration safety?</summary>
SSR safety means not crashing when <code>window</code>/<code>document</code> are undefined on the server. Hydration safety means the initial client render produces the exact same output as the server before effects run.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Audit and Fix a Broken <code>useOnline</code> Hook</summary>

Identify the 3 bugs in `useState(navigator.onLine)` + anonymous `addEventListener` and rewrite it with `useSyncExternalStore`.

```ts
// Fix: useSyncExternalStore with module-level subscribe, SSR guard, and getServerSnapshot: () => true
```
</details>

<details>
<summary>Exercise 2 (Easy): Add <code>getServerSnapshot</code> to a Media Query Hook</summary>

Write `usePrefersDark()` using `useSyncExternalStore` that defaults to `false` on the server.

```ts
const QUERY = '(prefers-color-scheme: dark)';
const subscribe = (cb: () => void) => {
  if (typeof window === 'undefined') return () => {};
  const mql = window.matchMedia(QUERY);
  mql.addEventListener('change', cb);
  return () => mql.removeEventListener('change', cb);
};
export const usePrefersDark = () =>
  useSyncExternalStore(
    subscribe,
    () => (typeof window === 'undefined' ? false : window.matchMedia(QUERY).matches),
    () => false,
  );
```
</details>

<details>
<summary>Exercise 3 (Medium): Cache an Object Snapshot for <code>useSyncExternalStore</code></summary>

Write a generic `createCachedSnapshot<T>(read: () => T, equals: (a: T, b: T) => boolean)` helper so object snapshots never trigger infinite loops.

```ts
export function createCachedSnapshot<T>(read: () => T, equals: (a: T, b: T) => boolean, initial: T) {
  let prev = initial;
  return () => {
    const next = read();
    if (equals(prev, next)) return prev;
    prev = next;
    return next;
  };
}
```
</details>

<details>
<summary>Exercise 4 (Medium): SSR <code>renderToString</code> Smoke Test in Vitest</summary>

Write a Vitest test using `renderToString` (with `window` temporarily undefined or in a node-env test) to verify `useDocumentVisibility` renders `'visible'` without throwing.

```ts
import { renderToString } from 'react-dom/server';
// Render component using useDocumentVisibility() and assert html contains 'visible'
```
</details>

<details>
<summary>Exercise 5 (Hard): StrictMode Listener Leak Detector Test</summary>

Write a Vitest test that wraps `renderHook` in `StrictMode`, spies on `addEventListener` and `removeEventListener`, and asserts `addCount === removeCount` after unmount.

```ts
it('cleans up all listeners after StrictMode mount + unmount', () => {
  const addSpy = vi.spyOn(document, 'addEventListener');
  const remSpy = vi.spyOn(document, 'removeEventListener');
  const { unmount } = renderHook(() => useDocumentVisibility(), { wrapper: StrictMode });
  unmount();
  expect(addSpy.mock.calls.length).toBe(remSpy.mock.calls.length);
});
```
</details>

<details>
<summary>Exercise 6 (Hard): Build a Checklist-Compliant <code>useWindowFocus</code> Hook</summary>

Create `useWindowFocus()` tracking `document.hasFocus()` via `useSyncExternalStore` subscribed to `window` `'focus'` and `'blur'` events, SSR-safe and StrictMode-safe.

```ts
function subscribeFocus(cb: () => void) {
  if (typeof window === 'undefined') return () => {};
  window.addEventListener('focus', cb);
  window.addEventListener('blur', cb);
  return () => {
    window.removeEventListener('focus', cb);
    window.removeEventListener('blur', cb);
  };
}
export function useWindowFocus(): boolean {
  return useSyncExternalStore(
    subscribeFocus,
    () => (typeof document === 'undefined' ? true : document.hasFocus()),
    () => true,
  );
}
```
</details>

---

**Navigation:** [← Previous: Scroll and Resize Performance](./22-scroll-and-resize-performance.md) | [Module Index](./README.md) | [Next: Testing Browser API Hooks →](./24-testing-browser-api-hooks.md)
