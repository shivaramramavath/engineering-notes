# Selectors & Re-render Control in Zustand v5

- **Topic**: `13-state-management`
- **React version**: React 19.3 (Zustand v5.1)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, Zustand 5.1
- **Bundle / compiler notes**: `useShallow` is imported from `zustand/react/shallow` (~200 bytes). React Compiler 1.0 auto-memoizes downstream JSX, but it cannot prevent a parent `model/` hook from re-running if a Zustand selector returns a fresh object reference.

---

## 1. Concept Overview

Calling `useMyStore()` with **no selector** subscribes your component to **every field** in the store. Whenever *any* slice changes, the subscriber re-renders. Selectors fix this by subscribing only to the exact slice a view model needs: `useMyStore((s) => s.count)`.

In Zustand v5, selector equality relies strictly on `Object.is` by default—because Zustand v5 delegates directly to React's `useSyncExternalStore`. If a selector returns a new object or array literal (`(s) => ({ a: s.a, b: s.b })` or `Object.keys(s.items)`), `Object.is` sees a new reference on every call, triggering React 19's infinite-loop error (`The result of getSnapshot should be cached`). Zustand v5 solves this with **`useShallow`** from `zustand/react/shallow`.

```mermaid
flowchart TD
    Store["state/ Zustand Store"] -->|Selector + Object.is / useShallow| Model["model/ useViewModel()"]
    Model -->|Changed primitive or shallow-equal tuple| UI["ui/ Presentational Component"]
    Store -.->|Unselected field mutates| Skip["No re-render triggered in model/ or ui/"]
```

In our layered architecture:
- **`state/`** owns the store and optional pure selector functions.
- **`model/`** subscribes via atomic selectors or `useShallow` and passes plain props to `ui/`.
- **`ui/`** never subscribes to the store; it only re-renders when `model/` passes changed props.

---

## 2. Key Mechanics & Architecture

### Atomic Selectors vs. `useShallow`

| Pattern | Equality Check | Re-renders When |
| :--- | :--- | :--- |
| `useStore()` (no selector) | `Object.is` on entire store | **Any** property in the store changes |
| `useStore((s) => s.count)` (atomic) | `Object.is` on primitive | Only when `count` changes |
| `useStore(useShallow((s) => ({ a: s.a, b: s.b })))` | Shallow compare of keys/items | Only when `s.a` or `s.b` changes by `Object.is` |
| `useStore((s) => ({ a: s.a, b: s.b }))` (no `useShallow`) | `Object.is` on fresh object | **Infinite loop** in React 19 / Zustand v5 |

### Technical Characteristics Table

| Characteristic | Behavior in Zustand v5 + React 19.3 |
| :--- | :--- |
| **Execution Phase** | Selectors run synchronously during the [Render Phase](../GLOSSARY.md#r) and whenever the store notifies subscribers. |
| **Batching Semantics** | Multiple subscribers reading the same updated store commit in a single batched render pass. |
| **StrictMode Behavior** | React StrictMode invokes selectors twice in dev; selectors must be pure (no mutations, no side effects). |
| **React Compiler Impact** | React Compiler 1.0 cannot stabilize an inline object returned *inside* `useSyncExternalStore`'s `getSnapshot`; `useShallow` is still mandatory. |

---

## 3. Real-World Code Examples

### 3.1 Basic: Atomic Selectors in `model/`

```ts
// src/features/player/state/usePlayerStore.ts
import { create } from 'zustand';

interface PlayerState {
  isPlaying: boolean;
  volume: number;
  trackTitle: string;
  togglePlay: () => void;
  setVolume: (v: number) => void;
}

export const usePlayerStore = create<PlayerState>()((set) => ({
  isPlaying: false,
  volume: 80,
  trackTitle: 'Midnight Train',
  togglePlay: () => set((s) => ({ isPlaying: !s.isPlaying })),
  setVolume: (volume) => set({ volume }),
}));
```

```ts
// src/features/player/model/useTransportViewModel.ts
import { usePlayerStore } from '../state/usePlayerStore';

export function useTransportViewModel() {
  // Atomic selectors: volume changes will NOT re-render TransportBar
  const isPlaying = usePlayerStore((s) => s.isPlaying);
  const trackTitle = usePlayerStore((s) => s.trackTitle);
  const togglePlay = usePlayerStore((s) => s.togglePlay);

  return { isPlaying, trackTitle, onTogglePlay: togglePlay };
}
```

### 3.2 Realistic: Selecting Multiple Fields With `useShallow`

```ts
// src/features/player/model/useVolumeViewModel.ts
import { useShallow } from 'zustand/react/shallow';
import { usePlayerStore } from '../state/usePlayerStore';

export function useVolumeViewModel() {
  const { volume, setVolume } = usePlayerStore(
    useShallow((s) => ({
      volume: s.volume,
      setVolume: s.setVolume,
    }))
  );

  return {
    volume,
    isMuted: volume === 0,
    onVolumeChange: setVolume,
  };
}
```

```tsx
// src/features/player/ui/VolumeSlider.tsx
interface VolumeSliderProps {
  volume: number;
  isMuted: boolean;
  onVolumeChange: (value: number) => void;
}

export function VolumeSlider({ volume, isMuted, onVolumeChange }: VolumeSliderProps) {
  return (
    <div>
      <label htmlFor="volume-range">Volume ({isMuted ? 'Muted' : `${volume}%`})</label>
      <input
        id="volume-range"
        type="range"
        min={0}
        max={100}
        value={volume}
        onChange={(e) => onVolumeChange(Number(e.target.value))}
      />
    </div>
  );
}
```

### 3.3 Edge Case: Array Transformation (`Object.keys`, `.filter`, `.map`)

Returning a newly allocated array from a selector (like `Object.keys(s.byId)`) fails `Object.is` even when keys haven't changed. Wrap it in `useShallow`:

```ts
// src/features/board/model/useColumnIdsViewModel.ts
import { useShallow } from 'zustand/react/shallow';
import { useBoardStore } from '../state/useBoardStore';

export function useColumnIdsViewModel() {
  // Re-renders only if the array of IDs changes shallowly (length or item order)
  return useBoardStore(useShallow((s) => Object.keys(s.columnsById)));
}
```

### 3.4 Failure Mode & Fix: Uncached Object Selector Infinite Loop in Zustand v5

```ts
// ❌ FAILURE MODE: returns a new object reference on every getSnapshot call
export function useBrokenSelector() {
  return usePlayerStore((s) => ({
    isPlaying: s.isPlaying,
    volume: s.volume,
  }));
}

// ✅ FIX: wrap with useShallow from 'zustand/react/shallow'
import { useShallow } from 'zustand/react/shallow';

export function useSafeSelector() {
  return usePlayerStore(
    useShallow((s) => ({
      isPlaying: s.isPlaying,
      volume: s.volume,
    }))
  );
}
```

**Observed React 19 / Vitest console error for `useBrokenSelector`:**

```text
Warning: The result of getSnapshot should be cached to avoid an infinite loop
Error: Maximum update depth exceeded. This can happen when a component repeatedly calls setState inside componentWillUpdate or componentDidUpdate.
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Calling `useStore()` without a selector | Subscribes to the entire state object; any mutation triggers a re-render | Always pass a selector: `useStore((s) => s.field)` |
| Returning `{ a: s.a, b: s.b }` or `s.list.filter(...)` without `useShallow` | `Object.is` fails on newly allocated objects/arrays in Zustand v5 | Wrap selector in `useShallow(...)` or use separate atomic selectors |
| Using `create(fn, shallow)` (v4 2nd-arg equality) | Zustand v5 removed the 2nd equality argument from `create` | Use `useShallow` or `createWithEqualityFn` from `zustand/traditional` |
| Deep-nesting objects inside `useShallow` | `useShallow` only compares 1 level deep (`Object.is` on each key/element) | Select primitive leaves or flatten the returned object |
| Putting selector hooks directly inside `ui/` components | Violates layer boundaries and forces store mocking in `ui/` tests | Keep selectors in `model/` view-models; pass primitives/callbacks to `ui/` |
| Creating unstable inline selectors that depend on props without memoizing or currying cleanly | Works for primitives, but can hide stale closures if mixed with external mutable refs | Keep selectors pure functions of `(state)` or `(state, id)` |

---

## 5. React Internals: Beneath the Abstraction

Zustand v5's `useStore(api, selector)` passes `() => selector(api.getState())` directly as `getSnapshot` to `React.useSyncExternalStore`.

1. **Why `Object.is` loops in v5:** During render, React calls `getSnapshot()` twice in development to verify idempotency. If `selector` returns `{ a, b }`, the two calls produce two distinct object references (`Object.is(snap1, snap2) === false`), causing React to immediately warn and retry until hitting the update depth limit.
2. **How `useShallow` works:** `useShallow(selector)` caches the previous output in a `useRef`. On each `getSnapshot` call, it runs `selector(state)`, compares top-level keys/elements with `shallow(prev, next)` (`Object.is` per property), and returns the **previous reference** if all top-level entries match. Thus `Object.is(snap1, snap2)` evaluates to `true`!

---

## 6. Performance, Bundling & React Compiler

- **Atomic vs. `useShallow`:** Two atomic `useStore((s) => s.a)` calls cost almost zero memory and avoid shallow-comparison loops altogether. Prefer atomic selectors for 1–3 fields; use `useShallow` for arrays/objects or 4+ related fields.
- **Custom Deep Equality:** If you genuinely need custom deep equality (e.g., `fast-deep-equal`), Zustand v5 provides `createWithEqualityFn` / `useStoreWithEqualityFn` in `zustand/traditional` (which adds a small wrapper around `useSyncExternalStoreWithSelector`).
- **React Compiler 1.0:** Even with React Compiler enabled, `model/` hooks re-run when their subscribed Zustand slice changes. Keep `model/` selectors tight so `ui/` receives stable props.

---

## 7. Accessibility (a11y) & Usability

- Excessive re-renders caused by missing selectors can drop frames during keyboard navigation or slider dragging (`<input type="range">`), causing sluggish screen-reader announcements.
- Isolating high-frequency updates (like audio playback `currentTime` or drag coordinates) to their own atomic selector prevents unrelated `ui/` controls (buttons, menus) from re-rendering and losing focus states.

---

## 8. Testing & Verification Patterns

### 8.1 Testing Re-render Isolation in `model/`

```ts
// src/features/player/model/useTransportViewModel.test.ts
import { renderHook, act } from '@testing-library/react';
import { beforeEach, describe, expect, it } from 'vitest';
import { usePlayerStore } from '../state/usePlayerStore';
import { useTransportViewModel } from './useTransportViewModel';

describe('useTransportViewModel', () => {
  beforeEach(() => {
    usePlayerStore.setState({ isPlaying: false, volume: 80, trackTitle: 'Midnight Train' });
  });

  it('does not re-render when unrelated volume state changes', () => {
    let renderCount = 0;
    const { result } = renderHook(() => {
      renderCount += 1;
      return useTransportViewModel();
    });

    expect(renderCount).toBe(1);
    expect(result.current.isPlaying).toBe(false);

    act(() => {
      usePlayerStore.getState().setVolume(25);
    });

    // Transport view-model did NOT re-render on volume change
    expect(renderCount).toBe(1);

    act(() => {
      usePlayerStore.getState().togglePlay();
    });

    expect(renderCount).toBe(2);
    expect(result.current.isPlaying).toBe(true);
  });
});
```

**Observed Vitest output (`vitest run`):**

```text
 ✓ src/features/player/model/useTransportViewModel.test.ts (1 test) 16ms

 Test Files  1 passed (1)
      Tests  1 passed (1)
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React / Zustand Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **Zustand v4** | `useStore(selector, shallow)` accepted `shallow` directly as 2nd arg | Removed from default `create` in v5 |
| **Zustand v5.0+** | Strict `Object.is` via native `useSyncExternalStore`; `useShallow` added to `zustand/react/shallow` | Wrap multi-value selectors in `useShallow(...)` or migrate to `zustand/traditional` |
| **React 19.3 + Zustand v5.1** | React 19 enforces strict `getSnapshot` caching warnings in dev/StrictMode | Never return uncached object/array literals from selectors without `useShallow` |

---

## 10. Security & Hardening

- **Sensitive Field Exposure:** Selectors act as a natural data-minimization boundary—`model/` only selects the exact fields `ui/` needs rather than passing an entire session or user store object down as props.
- **Pure Selectors:** Never mutate store state or trigger network calls inside a selector; React may invoke `getSnapshot` multiple times during concurrent rendering.

---

## 11. Real-World Case Study

An enterprise audio-editing workspace experienced 120ms input lag whenever a user scrubbed the timeline. Profiling showed that `Toolbar` and `Sidebar` re-rendered at 60fps because their view-models called `useStudioStore()` without selectors, subscribing to `playheadMs`.

**Fix:** The team replaced `useStudioStore()` in `model/` with atomic selectors (`useStudioStore((s) => s.activeTool)`) and `useShallow` for multi-field panel props. Scrubbing frame times dropped from 120ms to 3ms with zero `ui/` file changes.

---

## 12. Interview Q&A

<details>
<summary>1. What happens in Zustand v5 if you write <code>useStore((s) =&gt; ({ a: s.a, b: s.b }))</code> without <code>useShallow</code>?</summary>

It throws a `getSnapshot should be cached` warning and causes an infinite re-render loop in React 19, because Zustand v5 uses `Object.is` via `useSyncExternalStore` and each call returns a brand-new object reference.
</details>

<details>
<summary>2. Where do you import <code>useShallow</code> from in Zustand v5?</summary>

Import `useShallow` from `'zustand/react/shallow'`.
</details>

<details>
<summary>3. When should you prefer multiple atomic selectors over <code>useShallow</code>?</summary>

When selecting 1–3 independent primitives or action functions, atomic selectors (`useStore((s) => s.a)`) avoid shallow-comparison overhead and are simpler to read. Use `useShallow` when returning a computed array (like `Object.keys(...)`) or grouping 4+ fields.
</details>

<details>
<summary>4. Does <code>useShallow</code> perform deep equality on nested objects?</summary>

No. `useShallow` only compares one level deep using `Object.is` on each property or array element. If a nested object reference changes, `useShallow` considers the snapshot changed.
</details>

<details>
<summary>5. How can you use a custom deep-equality function like <code>fast-deep-equal</code> in Zustand v5?</summary>

Use `createWithEqualityFn` or `useStoreWithEqualityFn` from `'zustand/traditional'`, which wraps `use-sync-external-store/shim/with-selector` and restores the second-argument equality function.
</details>

<details>
<summary>6. Does React Compiler 1.0 eliminate the need for <code>useShallow</code>?</summary>

No. React Compiler memoizes component bodies and JSX, but `useSyncExternalStore` calls your selector *inside* the hook to decide whether to schedule a render. `useShallow` is still required to stabilize the snapshot reference.
</details>

<details>
<summary>7. Why should selectors be pure functions?</summary>

React's `useSyncExternalStore` and StrictMode invoke `getSnapshot` multiple times per render. Any side effect or state mutation inside a selector causes non-deterministic behavior and infinite loops.
</details>

<details>
<summary>8. How do you verify in Vitest that an unrelated store update does not re-render a view-model?</summary>

Use `renderHook` with a local `renderCount` counter inside the callback, mutate the unrelated field via `store.getState().setOther(...)` inside `act()`, and assert `renderCount` remains `1`.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Replace Whole-Store Subscription With Atomic Selectors</summary>

Refactor `const { count, title } = useCounterStore()` into atomic selectors inside a `model/` hook.

**Solution:**
```ts
import { useCounterStore } from '../state/useCounterStore';

export function useCounterViewModel() {
  const count = useCounterStore((s) => s.count);
  const title = useCounterStore((s) => s.title);
  return { count, title };
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Fix an Infinite-Loop Object Selector</summary>

Fix `useCartStore((s) => ({ items: s.items, coupon: s.coupon }))` for Zustand v5.

**Solution:**
```ts
import { useShallow } from 'zustand/react/shallow';
import { useCartStore } from '../state/useCartStore';

export function useCartSummary() {
  return useCartStore(
    useShallow((s) => ({
      items: s.items,
      coupon: s.coupon,
    }))
  );
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Select Filtered Array IDs Without Re-render Churn</summary>

Given `tasks: Record<string, { id: string; done: boolean }>`, write a selector returning the IDs of incomplete tasks safely with `useShallow`.

**Solution:**
```ts
import { useShallow } from 'zustand/react/shallow';
import { useTaskStore } from '../state/useTaskStore';

export function usePendingTaskIds() {
  return useTaskStore(
    useShallow((s) =>
      Object.values(s.tasks)
        .filter((t) => !t.done)
        .map((t) => t.id)
    )
  );
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Parameterized Item Selector for a List Row</summary>

Write a `useTaskRowViewModel(taskId: string)` hook that only re-renders when that specific task changes.

**Solution:**
```ts
import { useTaskStore } from '../state/useTaskStore';

export function useTaskRowViewModel(taskId: string) {
  const task = useTaskStore((s) => s.tasks[taskId]);
  const toggleTask = useTaskStore((s) => s.toggleTask);

  return {
    title: task?.title ?? '',
    done: task?.done ?? false,
    onToggle: () => toggleTask(taskId),
  };
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Custom Equality via <code>zustand/traditional</code></summary>

Create a store using `createWithEqualityFn` from `zustand/traditional` that supports a custom comparator for coordinate tuples `[number, number]`.

**Solution:**
```ts
import { createWithEqualityFn } from 'zustand/traditional';

interface CursorState {
  coords: [number, number];
  move: (x: number, y: number) => void;
}

export const useCursorStore = createWithEqualityFn<CursorState>()((set) => ({
  coords: [0, 0],
  move: (x, y) => set({ coords: [x, y] }),
}));

// Usage in model/:
export const areCoordsEqual = (a: [number, number], b: [number, number]) =>
  Math.abs(a[0] - b[0]) < 1 && Math.abs(a[1] - b[1]) < 1;
```
</details>

<details>
<summary>Exercise 6 (Hard): Write a Re-render Regression Test for <code>useShallow</code></summary>

Write a Vitest test proving that updating `theme` in a store does not re-render a `useShallow` hook selecting `{ username, role }`.

**Solution:**
```ts
import { renderHook, act } from '@testing-library/react';
import { describe, expect, it } from 'vitest';
import { create } from 'zustand';
import { useShallow } from 'zustand/react/shallow';

const useAppStore = create<{
  username: string;
  role: string;
  theme: 'light' | 'dark';
  setTheme: (t: 'light' | 'dark') => void;
}>()((set) => ({
  username: 'ada',
  role: 'admin',
  theme: 'light',
  setTheme: (theme) => set({ theme }),
}));

describe('useShallow re-render guard', () => {
  it('ignores unrelated theme updates', () => {
    let renders = 0;
    renderHook(() => {
      renders += 1;
      return useAppStore(useShallow((s) => ({ username: s.username, role: s.role })));
    });

    act(() => useAppStore.getState().setTheme('dark'));
    expect(renders).toBe(1);
  });
});
```
</details>

---

**Navigation:** [← Previous: Creating & Typing Stores](./08-creating-and-typing-stores.md) | [Module Index](./README.md) | [Next: Actions & Colocation →](./10-actions-and-colocation.md)
