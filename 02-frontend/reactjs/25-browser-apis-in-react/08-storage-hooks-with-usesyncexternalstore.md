# Storage Hooks with `useSyncExternalStore`

- **Topic**: `25-browser-apis-in-react`
- **React version**: React 19+ (React 18+ `useSyncExternalStore`)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, Playwright
- **Bundle / compiler notes**: Zero external dependencies; raw-string `getSnapshot` + custom same-tab event dispatch avoids `JSON.parse` snapshot loops and keeps SSR hydration deterministic.

---

## 1. Concept Overview

`localStorage` and `sessionStorage` let web apps persist user preferences (theme, sidebar collapsed state, draft filters) across page reloads. However, `localStorage` is an **external mutable key-value store** with two classic React traps:
1. The browser's native `window` `'storage'` event **only fires in *other* tabs**, not in the tab that called `localStorage.setItem()`.
2. Calling `JSON.parse(localStorage.getItem(key))` inside `useSyncExternalStore`'s `getSnapshot` returns a **new object/array reference** on every render, causing an infinite loop!

In plain words: to make `localStorage` reactive across **both the current tab and other tabs**, you pair `useSyncExternalStore` with a small custom event (or listener set) whenever your setter writes to `localStorage`, and you keep `getSnapshot` returning the **raw string** (a primitive), parsing JSON safely outside `getSnapshot`.

```mermaid
flowchart LR
    WRITE["setStoredValue(next)"] -->|"localStorage.setItem + emit local event"| STORE["localStorage"]
    OTHER["Other Tab Writes"] -->|"window 'storage' event"| STORE
    STORE -->|"raw string snapshot"| HOOK["shared/dom-hooks/useLocalStorage"]
    HOOK -->|"parsed value + setter"| VM["model/ or state/"]
    VM -->|"plain props"| UI["ui/ Pure Component"]
```

---

## 2. Key Mechanics & Architecture

### Why Raw String Snapshots Win

In `useSyncExternalStore(subscribe, getSnapshot, getServerSnapshot)`:
- `localStorage.getItem(key)` returns `string | null`—a **primitive** compared cleanly by `Object.is`.
- Parsing JSON (`JSON.parse`) happens **after** `useSyncExternalStore` returns the raw string (e.g., via `useMemo` or React Compiler 1.0), wrapped in `try/catch` (or a `domain/` Zod schema) so corrupted storage never crashes the app.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | `getSnapshot` reads `localStorage.getItem(key)` during **Render Phase**; `subscribe` attaches `'storage'` and local emitter listeners during **Commit Phase**. |
| **Batching Semantics** | Updates from `setValue` and cross-tab `'storage'` events batch automatically in React 19. |
| **StrictMode Behavior** | Double subscribe/unsubscribe in dev verifies zero leaked listeners. |
| **React Compiler Impact** | React Compiler 1.0 memoizes the `JSON.parse` step derived from the raw string automatically. |

---

## 3. Real-World Code Examples

### 3.1 SSR-Safe & StrictMode-Safe `useLocalStorage` (`shared/dom-hooks/useLocalStorage.ts`)

```ts
// src/shared/dom-hooks/useLocalStorage.ts
import { useCallback, useMemo, useSyncExternalStore } from 'react';

const localListeners = new Map<string, Set<() => void>>();

function emitLocalChange(key: string) {
  localListeners.get(key)?.forEach((cb) => cb());
}

export function useLocalStorage<T>(
  key: string,
  fallbackValue: T,
): [T, (next: T | ((prev: T) => T)) => void, () => void] {
  const subscribe = useCallback(
    (onStoreChange: () => void) => {
      if (typeof window === 'undefined') return () => {};

      let set = localListeners.get(key);
      if (!set) {
        set = new Set();
        localListeners.set(key, set);
      }
      set.add(onStoreChange);

      const onStorage = (e: StorageEvent) => {
        if (e.key === key || e.key === null) onStoreChange();
      };
      window.addEventListener('storage', onStorage);

      return () => {
        set?.delete(onStoreChange);
        if (set?.size === 0) localListeners.delete(key);
        window.removeEventListener('storage', onStorage);
      };
    },
    [key],
  );

  const rawValue = useSyncExternalStore(
    subscribe,
    () => {
      if (typeof window === 'undefined') return null;
      try {
        return window.localStorage.getItem(key);
      } catch {
        return null;
      }
    },
    () => null,
  );

  const value = useMemo<T>(() => {
    if (rawValue === null) return fallbackValue;
    try {
      return JSON.parse(rawValue) as T;
    } catch {
      return fallbackValue;
    }
  }, [rawValue, fallbackValue]);

  const setValue = useCallback(
    (next: T | ((prev: T) => T)) => {
      if (typeof window === 'undefined') return;
      const resolved = typeof next === 'function' ? (next as (prev: T) => T)(value) : next;
      try {
        window.localStorage.setItem(key, JSON.stringify(resolved));
        emitLocalChange(key);
      } catch {
        // Ignore QuotaExceededError or private-browsing storage blocks
      }
    },
    [key, value],
  );

  const removeValue = useCallback(() => {
    if (typeof window === 'undefined') return;
    try {
      window.localStorage.removeItem(key);
      emitLocalChange(key);
    } catch {
      // Ignore storage access errors
    }
  }, [key]);

  return [value, setValue, removeValue];
}
```

### 3.2 Pure `ui/` Component Receiving Stored Preference via Props

Following `RR_ARCHITECTURE_RULES.md`, `ui/` never imports `localStorage` directly; `model/` or `state/` owns persistence and passes props to `ui/`:

```tsx
// src/features/workspace/ui/SidebarToggle.tsx
export interface SidebarToggleProps {
  isCollapsed: boolean;
  onToggle: () => void;
}

export function SidebarToggle({ isCollapsed, onToggle }: SidebarToggleProps) {
  return (
    <button
      type="button"
      aria-expanded={!isCollapsed}
      onClick={onToggle}
      className="rounded border px-3 py-1.5 text-sm font-medium"
    >
      {isCollapsed ? 'Expand sidebar' : 'Collapse sidebar'}
    </button>
  );
}
```

### 3.3 Failure Mode & Fix: `JSON.parse` Inside `getSnapshot`

```ts
// BAD: Creates a new object on every call -> React infinite loop!
useSyncExternalStore(subscribe, () => JSON.parse(localStorage.getItem(key) ?? '{}'), () => ({}));
```

**Fix:** Return the raw `string | null` from `getSnapshot`, and parse it inside `useMemo` (as shown in `3.1`).

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Calling `JSON.parse` inside `getSnapshot` | Allocates a new object/array reference every render -> infinite re-render loop. | Return raw `string \| null` from `getSnapshot` and parse in `useMemo`. |
| Reading `localStorage.getItem` in `useState` initializer | Causes SSR hydration mismatch if server renders fallback and client renders stored value. | Use `useSyncExternalStore` with `getServerSnapshot: () => null`. |
| Ignoring `try/catch` around `localStorage` | Safari private mode, embedded iframes, or full storage (`QuotaExceededError`) throw synchronously. | Wrap `getItem`, `setItem`, `removeItem`, and `JSON.parse` in `try/catch`. |
| Storing JWTs or sensitive secrets in `localStorage` | Any XSS script on the origin can read `localStorage`. | Keep auth tokens in `HttpOnly` cookies; use `localStorage` only for non-sensitive UI preferences. |
| Calling `localStorage` directly inside `ui/` | Violates `RR_ARCHITECTURE_RULES.md` (`ui/` must stay pure). | Use `shared/dom-hooks/useLocalStorage` in `model/`/`state/` and pass props to `ui/`. |
| Relying only on `window.addEventListener('storage')` | `'storage'` only fires in *other* tabs, never in the tab that called `setItem`. | Emit an in-tab listener notification alongside `localStorage.setItem`. |

---

## 5. React Internals: Beneath the Abstraction

Because `getSnapshot` returns a primitive `string | null`, `Object.is` comparison inside `useSyncExternalStore` is $O(1)$ and never falsely triggers a re-render. When `emitLocalChange(key)` runs after `setItem`, every mounted component subscribed to `key` re-evaluates `getSnapshot()`, sees the new string, and updates in a single batched React 19 commit.

---

## 6. Performance, Bundling & React Compiler

- **Avoid large payloads**: `localStorage` is synchronous disk-backed I/O (capped at ~5–10 MB per origin). Never store large API caches there—use TanStack Query in memory or IndexedDB for large offline datasets.
- **Per-key listener map**: `localListeners` keyed by `key` ensures updating `'sidebar-collapsed'` does not re-notify components subscribed to `'table-density'`.

---

## 7. Accessibility (a11y) & Usability

- **Accessible state**: When persisting UI toggles (like `isCollapsed`), bind `aria-expanded={!isCollapsed}` on the trigger button so screen readers announce the restored state accurately after reload.
- **Reset option**: Provide a clear way to reset corrupted or unwanted saved preferences (`removeValue`).

---

## 8. Testing & Verification Patterns

### 8.1 Testing `useLocalStorage` in Vitest / `jsdom`

```tsx
// src/shared/dom-hooks/__tests__/useLocalStorage.test.tsx
import { act, renderHook } from '@testing-library/react';
import { beforeEach, describe, expect, it } from 'vitest';
import { useLocalStorage } from '../useLocalStorage';

beforeEach(() => {
  window.localStorage.clear();
});

describe('useLocalStorage', () => {
  it('syncs writes within the same tab and across storage events', () => {
    const { result: hookA } = renderHook(() => useLocalStorage('density', 'comfortable'));
    const { result: hookB } = renderHook(() => useLocalStorage('density', 'comfortable'));

    expect(hookA.current[0]).toBe('comfortable');

    act(() => {
      hookA.current[1]('compact');
    });

    expect(hookA.current[0]).toBe('compact');
    expect(hookB.current[0]).toBe('compact');

    act(() => {
      window.localStorage.setItem('density', JSON.stringify('spacious'));
      window.dispatchEvent(new StorageEvent('storage', { key: 'density' }));
    });

    expect(hookA.current[0]).toBe('spacious');
  });
});
```

### 8.2 Playwright Real-Browser Verification Notes

In Playwright:
- Open two pages (`page1`, `page2`) in the same `BrowserContext`.
- Click the toggle on `page1`, assert `page2` updates immediately via the real browser `'storage'` event, and reload `page1` to confirm persistence.

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `useState` + `useEffect` sync | Suffered from SSR hydration mismatches and stale cross-hook state in the same tab. |
| **React 18** | `useSyncExternalStore` | Eliminates tearing and SSR mismatches cleanly. |
| **React 19** | `useSyncExternalStore` + React Compiler 1.0 | Compiler auto-memoizes derived parsed values cleanly. |

---

## 10. Security & Hardening

- **Validate parsed data with Zod**: Storage can be edited by users in DevTools or browser extensions. Parse untrusted structures with a `domain/` Zod schema (`schema.safeParse(raw)`), falling back to `fallbackValue` on failure.
- **No PII / Auth tokens**: Never store access tokens, passwords, or PII in `localStorage`.

---

## 11. Real-World Case Study

A multi-panel IDE web app stored panel widths and theme settings in `localStorage` via ad-hoc `useState` hooks. Users reported that toggling dark mode in one panel left other components out of sync until reload, and SSR threw hydration warnings. Migrating to `shared/dom-hooks/useLocalStorage` powered by `useSyncExternalStore` unified all subscribers across tabs and eliminated hydration errors.

---

## 12. Interview Q&A

<details>
<summary>1. Why doesn't `window.addEventListener('storage', ...)` fire in the tab that calls `localStorage.setItem()`?</summary>

By browser specification, the `'storage'` event only dispatches to *other* windows/tabs on the same origin. To update multiple hooks in the *same* tab, you must emit an in-memory notification alongside `setItem`.

</details>

<details>
<summary>2. Why must `getSnapshot` return the raw string instead of `JSON.parse(...)`?</summary>

`JSON.parse` returns a new object/array reference on every call, failing `Object.is` in `useSyncExternalStore` and causing an infinite re-render loop.

</details>

<details>
<summary>3. How do you make `useLocalStorage` SSR-safe?</summary>

Guard `typeof window === 'undefined'` and return `null` (or a deterministic fallback) from `getServerSnapshot` in `useSyncExternalStore`.

</details>

<details>
<summary>4. Why wrap `localStorage` calls in `try/catch`?</summary>

Private browsing modes, sandboxed iframes (`SecurityError`), and full storage (`QuotaExceededError`) can throw synchronously on `getItem` or `setItem`.

</details>

<details>
<summary>5. What security risk comes with storing tokens in `localStorage`?</summary>

`localStorage` is accessible to any JavaScript running on the origin, making stored tokens vulnerable to XSS attacks. Prefer `HttpOnly` cookies for session credentials.

</details>

<details>
<summary>6. How do you protect against corrupted JSON in `localStorage`?</summary>

Wrap `JSON.parse` in `try/catch` and validate the parsed shape with a `domain/` Zod schema (`safeParse`), returning `fallbackValue` if invalid.

</details>

<details>
<summary>7. When should you use Zustand `persist` middleware instead of `useLocalStorage`?</summary>

Use `useLocalStorage` for simple single-key preferences in `shared/dom-hooks/` or `model/`. Use Zustand + `persist` in `state/` when managing a multi-field client store with actions and selectors.

</details>

<details>
<summary>8. How do you test cross-tab `localStorage` sync in Playwright?</summary>

Open two `Page` instances in the same `BrowserContext`, mutate state in `page1`, and assert `page2` updates automatically without reloading.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Build `useSessionStorage`</summary>

Adapt `useLocalStorage` to use `window.sessionStorage` for per-tab wizard draft persistence.

```ts
// Pass storageType: 'local' | 'session' to a shared helper
export function getStorage(type: 'local' | 'session'): Storage | null {
  if (typeof window === 'undefined') return null;
  try {
    return type === 'local' ? window.localStorage : window.sessionStorage;
  } catch {
    return null;
  }
}
```

</details>

<details>
<summary>Exercise 2 (Easy): Add a corrupted-JSON fallback test</summary>

Write a Vitest test putting `"{bad-json"` in `localStorage` and asserting `useLocalStorage` returns `fallbackValue` without throwing.

```tsx
import { renderHook } from '@testing-library/react';
import { describe, expect, it } from 'vitest';
import { useLocalStorage } from '../useLocalStorage';

describe('useLocalStorage resilience', () => {
  it('returns fallbackValue on corrupted JSON', () => {
    window.localStorage.setItem('prefs', '{bad-json');
    const { result } = renderHook(() => useLocalStorage('prefs', { theme: 'light' }));
    expect(result.current[0]).toEqual({ theme: 'light' });
  });
});
```

</details>

<details>
<summary>Exercise 3 (Medium): Validate stored values with a Zod schema</summary>

Add an optional `parse: (raw: unknown) => T` validator so invalid shapes from DevTools edits safely fall back.

```ts
import { z } from 'zod';

const DensitySchema = z.enum(['compact', 'comfortable', 'spacious']).catch('comfortable');

export function parseDensity(raw: unknown) {
  return DensitySchema.parse(raw);
}
```

</details>

<details>
<summary>Exercise 4 (Medium): Handle `StorageEvent` when `localStorage.clear()` is called (`e.key === null`)</summary>

Verify in Vitest that dispatching `new StorageEvent('storage', { key: null })` resets the hook back to `fallbackValue`.

```tsx
// In subscribe: if (e.key === key || e.key === null) onStoreChange();
// When another tab calls localStorage.clear(), e.key is null!
```

</details>

<details>
<summary>Exercise 5 (Hard): Avoid `fallbackValue` object identity churn</summary>

If a caller passes an inline object `useLocalStorage('filters', { sort: 'asc' })`, `useMemo` with `[rawValue, fallbackValue]` would return a new object when `rawValue === null`. Stabilize `fallbackValue` with a ref or `JSON.stringify` when `rawValue === null`.

```ts
import { useRef } from 'react';

export function useStableFallback<T>(fallback: T): T {
  const ref = useRef(fallback);
  return ref.current;
}
```

</details>

<details>
<summary>Exercise 6 (Hard): Write a Playwright cross-tab sync test</summary>

Open two tabs in the same `BrowserContext`, toggle sidebar collapse in tab 1, and assert tab 2's `aria-expanded` updates immediately.

```ts
import { expect, test } from '@playwright/test';

test('syncs sidebar state across tabs', async ({ context }) => {
  const tab1 = await context.newPage();
  const tab2 = await context.newPage();
  await tab1.goto('/workspace');
  await tab2.goto('/workspace');

  await tab1.getByRole('button', { name: /collapse sidebar/i }).click();
  await expect(tab2.getByRole('button', { name: /expand sidebar/i })).toBeVisible();
});
```

</details>

---

**Navigation:** [← Previous: Online/Offline & Network Information](./07-online-offline-and-network-information.md) | [Module Index](./README.md) | [Next: BroadcastChannel & Multi-Tab Sync →](./09-broadcastchannel-and-multi-tab-sync.md)
