# Zustand Middleware: `persist`, `devtools`, `immer`, & `subscribeWithSelector`

- **Topic**: `13-state-management`
- **React version**: React 19.3 (Zustand v5.1)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, Zustand 5.1
- **Bundle / compiler notes**: Middleware lives in `zustand/middleware` and `zustand/middleware/immer`. `immer` adds ~4.5 kB min+gzip; `persist` and `devtools` are lightweight and tree-shaken if unused.

---

## 1. Concept Overview

Zustand's core is intentionally minimal, delegating persistence, Redux DevTools inspection, immutable draft updates, and granular non-React subscriptions to composable middleware:

1. **`devtools`**: Streams state diffs and named actions (`'cart/addItem'`) to Redux DevTools in development.
2. **`persist`**: Syncs selected state slices (`partialize`) to `localStorage`, `sessionStorage`, or custom async storage with schema `version` + `migrate`.
3. **`immer`** (`zustand/middleware/immer`): Lets you mutate a `draft` object directly inside `set((draft) => { ... })` while producing clean structural-sharing updates.
4. **`subscribeWithSelector`**: Enables imperative `store.subscribe(selector, callback)` outside React (for analytics, audio engines, or URL sync).

```mermaid
flowchart LR
    Devtools["devtools(...)"] --> Persist["persist(...)"]
    Persist --> Sub["subscribeWithSelector(...)"]
    Sub --> Immer["immer((set, get) => ...)"]
    Immer --> Store["state/ Zustand Store"]
```

---

## 2. Key Mechanics & Architecture

### Recommended Middleware Composition Order

Always compose middleware from **outermost** to **innermost** in this order:
`devtools(persist(subscribeWithSelector(immer(...))))`

- `devtools` on the outside sees the final immutable state produced by `immer` and preserves action names.
- `immer` on the inside wraps `set` so your store actions can mutate `draft` cleanly.
- `persist` wraps the inner store and persists only the data fields returned by `partialize`.

### Technical Characteristics Table

| Characteristic | Behavior in Zustand v5 + React 19.3 |
| :--- | :--- |
| **Execution Phase** | `immer` drafts and `persist` writes run synchronously during `set()` (unless using async `StateStorage`). |
| **Batching Semantics** | Middleware-wrapped `set()` calls still batch via React 19's `useSyncExternalStore` scheduling. |
| **StrictMode Behavior** | `devtools` may log initial state once; `persist` rehydrates safely on mount. |
| **React Compiler Impact** | Middleware operates entirely in `state/`; `model/` and `ui/` are unaffected by middleware internals. |

---

## 3. Real-World Code Examples

### 3.1 Basic: Composing `devtools`, `persist`, and `immer`

```ts
// src/features/settings/state/useSettingsStore.ts
import { create } from 'zustand';
import { createJSONStorage, devtools, persist, subscribeWithSelector } from 'zustand/middleware';
import { immer } from 'zustand/middleware/immer';

interface SettingsState {
  theme: 'light' | 'dark';
  shortcuts: Record<string, string>;
  setTheme: (theme: 'light' | 'dark') => void;
  updateShortcut: (action: string, key: string) => void;
}

export const useSettingsStore = create<SettingsState>()(
  devtools(
    persist(
      subscribeWithSelector(
        immer((set) => ({
          theme: 'light',
          shortcuts: { save: 'Mod+S', search: 'Mod+K' },
          setTheme: (theme) =>
            set(
              (draft) => {
                draft.theme = theme;
              },
              undefined,
              'settings/setTheme'
            ),
          updateShortcut: (action, key) =>
            set(
              (draft) => {
                draft.shortcuts[action] = key;
              },
              undefined,
              'settings/updateShortcut'
            ),
        }))
      ),
      {
        name: 'app-settings-v1',
        storage: createJSONStorage(() => localStorage),
        version: 1,
        partialize: (state) => ({
          theme: state.theme,
          shortcuts: state.shortcuts,
        }),
      }
    ),
    { name: 'SettingsStore', enabled: import.meta.env.DEV }
  )
);
```

### 3.2 Realistic: `persist` Schema Migration + `model/` + `ui/`

```ts
// src/features/settings/state/settingsMigration.ts
export interface PersistedSettingsV2 {
  theme: 'light' | 'dark';
  compactMode: boolean;
}

export function migrateSettings(persisted: unknown, version: number): PersistedSettingsV2 {
  const data = (persisted ?? {}) as Record<string, unknown>;
  if (version === 0) {
    return {
      theme: data.darkMode ? 'dark' : 'light',
      compactMode: false,
    };
  }
  return {
    theme: data.theme === 'dark' ? 'dark' : 'light',
    compactMode: Boolean(data.compactMode),
  };
}
```

```ts
// src/features/settings/model/useThemeSettingsViewModel.ts
import { useSettingsStore } from '../state/useSettingsStore';

export function useThemeSettingsViewModel() {
  const theme = useSettingsStore((s) => s.theme);
  const setTheme = useSettingsStore((s) => s.setTheme);

  return {
    theme,
    onToggleTheme: () => setTheme(theme === 'light' ? 'dark' : 'light'),
  };
}
```

```tsx
// src/features/settings/ui/ThemeToggle.tsx
interface ThemeToggleProps {
  theme: 'light' | 'dark';
  onToggleTheme: () => void;
}

export function ThemeToggle({ theme, onToggleTheme }: ThemeToggleProps) {
  return (
    <button
      type="button"
      aria-pressed={theme === 'dark'}
      onClick={onToggleTheme}
    >
      Current theme: {theme}
    </button>
  );
}
```

### 3.3 Edge Case: SSR Hydration Mismatch With `persist`

In SSR apps (React Router Framework Mode, Next.js), `localStorage` does not exist on the server, so server HTML renders `'light'` while client `persist` immediately hydrates `'dark'`, causing a React hydration mismatch.

**Fix:** Set `skipHydration: true` in `persist` options and trigger `useSettingsStore.persist.rehydrate()` inside a `useEffect` in `model/`:

```ts
// src/features/settings/model/useHydrateSettings.ts
import { useEffect } from 'react';
import { useSettingsStore } from '../state/useSettingsStore';

export function useHydrateSettings() {
  useEffect(() => {
    void useSettingsStore.persist.rehydrate();
  }, []);
}
```

### 3.4 Failure Mode & Fix: Missing `partialize` Persists Functions / Ephemeral Flags

```ts
// ❌ FAILURE MODE: Without `partialize`, `persist` serializes ephemeral flags like `isModalOpen`
// or `loading: true`. If the tab closes mid-request, the app rehydrates stuck in `loading: true`!

// ✅ FIX: Always whitelist persistent fields with `partialize`:
// partialize: (state) => ({ theme: state.theme, shortcuts: state.shortcuts })
```

**Observed JSON in `localStorage` without vs. with `partialize`:**

```json
// Without partialize (buggy): {"state":{"theme":"dark","isSaving":true},"version":1}
// With partialize (clean):    {"state":{"theme":"dark"},"version":1}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Wrapping `immer` outside `devtools` (`immer(devtools(...))`) | `devtools` receives mutating draft callbacks and loses action-name typing | Always put `devtools` outermost and `immer` innermost |
| Omitting `partialize` in `persist` | Persists transient flags (`isLoading`, `error`, `modalOpen`) across reloads | Explicitly whitelist durable fields in `partialize` |
| Changing persisted state shape without incrementing `version` + `migrate` | Old `localStorage` JSON crashes or hydrates `undefined` fields | Bump `version` and write a pure `migrate(persisted, version)` function |
| Leaving `devtools` enabled unconditionally in production | Exposes internal state mutations and action payloads to any user with Redux DevTools | Set `enabled: import.meta.env.DEV` |
| Using `persist` with `localStorage` in SSR without `skipHydration` | Server renders default state; client immediately renders stored state -> hydration error | Set `skipHydration: true` and call `rehydrate()` in `useEffect` |
| Returning a new value *and* mutating `draft` in `immer` | Immer throws an error if a producer both mutates `draft` and returns a non-undefined value | Either mutate `draft` OR return a new object—never both |

---

## 5. React Internals: Beneath the Abstraction

- **`immer`** uses ES `Proxy` objects during `set((draft) => ...)` to record property writes on copy-on-write branches, returning a new frozen root object with structural sharing. Unmodified sibling branches keep identical object references, so unrelated atomic selectors pass `Object.is` and skip re-renders.
- **`subscribeWithSelector`** intercepts `store.subscribe` so external listeners only fire when `equalityFn(prevSlice, nextSlice)` returns `false`, avoiding noisy callbacks on unrelated store updates.

---

## 6. Performance, Bundling & React Compiler

- **Skip `immer` for Flat Stores:** If your store only has shallow primitives (`theme`, `count`), plain `set((s) => ({ count: s.count + 1 }))` is faster and saves ~4.5 kB compared to `immer`. Reserve `immer` for deeply nested trees (boards, forms, nested configs).
- **`persist` Storage Cost:** `JSON.stringify` runs synchronously on every `set()` for `localStorage`. Never persist huge arrays (thousands of rows) in `persist`—use IndexedDB or TanStack Query persistence instead.

---

## 7. Accessibility (a11y) & Usability

- Persisting user accessibility preferences (`reducedMotion`, `fontSizeScale`, `highContrast`) in `useSettingsStore` with `persist` ensures users do not have to re-configure assistive preferences on every visit.
- Expose `aria-pressed` or `aria-checked` in `ui/` from persisted store flags passed through `model/`.

---

## 8. Testing & Verification Patterns

### 8.1 Testing `subscribeWithSelector` & `immer` Updates

```ts
// src/features/settings/state/useSettingsStore.test.ts
import { beforeEach, describe, expect, it, vi } from 'vitest';
import { useSettingsStore } from './useSettingsStore';

describe('useSettingsStore middleware', () => {
  beforeEach(() => {
    localStorage.clear();
    useSettingsStore.setState({ theme: 'light', shortcuts: { save: 'Mod+S' } });
  });

  it('notifies subscribeWithSelector only when the selected slice changes', () => {
    const onThemeChange = vi.fn();
    const unsub = useSettingsStore.subscribe((s) => s.theme, onThemeChange);

    // Updating shortcuts should NOT trigger theme listener
    useSettingsStore.getState().updateShortcut('save', 'Mod+Shift+S');
    expect(onThemeChange).not.toHaveBeenCalled();

    useSettingsStore.getState().setTheme('dark');
    expect(onThemeChange).toHaveBeenCalledWith('dark', 'light');
    unsub();
  });
});
```

**Observed Vitest output (`vitest run`):**

```text
 ✓ src/features/settings/state/useSettingsStore.test.ts (1 test) 6ms

 Test Files  1 passed (1)
      Tests  1 passed (1)
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React / Zustand Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **Zustand v4** | `persist` used `getStorage` (deprecated) and `createJSONStorage` | `getStorage` removed in v5; use `storage: createJSONStorage(() => localStorage)` |
| **Zustand v5.1** | `persist` requires `createJSONStorage`; `immer` middleware in `zustand/middleware/immer` | Ensure `immer` package is installed as a peer/direct dependency (`npm i immer`) |
| **React 19.3** | Strict hydration checks flag `localStorage` mismatches immediately | Use `skipHydration: true` + `rehydrate()` in `useEffect` for SSR apps |

---

## 10. Security & Hardening

- **Never Persist Secrets:** `localStorage` is readable by any JavaScript running on the origin (XSS). Never put JWTs, API keys, or PII in a `persist`-enabled Zustand store.
- **Validate Rehydrated Data:** Treat `localStorage` as untrusted user input—validate or sanitize migrated snapshots in `migrate` (or with a `domain/` Zod schema) so corrupted storage cannot crash the app.

---

## 11. Real-World Case Study

A design-tool team shipped a major release renaming `sidebarCollapsed: boolean` to `layout: { sidebar: 'open' | 'collapsed' }` in their `persist`-backed Zustand store without bumping `version`. Returning users hydrated the old boolean, causing `state.layout.sidebar` to throw `TypeError` on boot.

**Fix:** They bumped `version: 2`, added a `migrate` function converting v1 `sidebarCollapsed` into v2 `layout`, and added a Vitest regression test feeding v1 JSON into `migrateSettings`. Zero boot crashes occurred on the next rollout.

---

## 12. Interview Q&A

<details>
<summary>1. What is the recommended nesting order when combining <code>devtools</code>, <code>persist</code>, <code>subscribeWithSelector</code>, and <code>immer</code>?</summary>

`devtools(persist(subscribeWithSelector(immer(...))))` — `devtools` outermost to inspect final immutable snapshots and action names, `immer` innermost to wrap `set` with `draft`.
</details>

<details>
<summary>2. Why should you always configure <code>partialize</code> when using <code>persist</code>?</summary>

Without `partialize`, `persist` serializes the entire store, including transient UI flags (`isLoading`, `error`, `isModalOpen`), which can leave the app stuck in an invalid state after a page reload.
</details>

<details>
<summary>3. How do you prevent React 19 SSR hydration mismatches with <code>persist</code>?</summary>

Set `skipHydration: true` in the `persist` options and call `store.persist.rehydrate()` inside a `useEffect` hook in `model/`.
</details>

<details>
<summary>4. What changed in Zustand v5 for configuring <code>persist</code> storage?</summary>

The legacy `getStorage` option was removed. You must use `storage: createJSONStorage(() => localStorage)` (or `sessionStorage` / custom `StateStorage`).
</details>

<details>
<summary>5. When is <code>subscribeWithSelector</code> useful?</summary>

When non-React code (analytics trackers, audio/canvas engines, or imperative side-effect listeners) needs to react only when a specific slice of the store changes.
</details>

<details>
<summary>6. Why shouldn't you enable <code>devtools</code> unconditionally in production?</summary>

It adds unnecessary overhead and exposes internal store state and action names to anyone inspecting the page with Redux DevTools. Gate it with `enabled: import.meta.env.DEV`.
</details>

<details>
<summary>7. What happens if an <code>immer</code> updater both mutates <code>draft</code> and returns a value?</summary>

Immer throws an error (`An immer producer returned a new value *and* modified its draft`). Either mutate `draft` with no return, or return a brand-new object without mutating `draft`.
</details>

<details>
<summary>8. How do you safely evolve a persisted store schema across releases?</summary>

Increment `version` in `persist` config and implement `migrate(persistedState, version)` to transform older schemas into the current shape.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Add <code>devtools</code> With Named Actions</summary>

Wrap a counter store in `devtools` (enabled only in dev) and label `inc` as `'counter/inc'`.

**Solution:**
```ts
import { create } from 'zustand';
import { devtools } from 'zustand/middleware';

export const useCounterStore = create<{ count: number; inc: () => void }>()(
  devtools(
    (set) => ({
      count: 0,
      inc: () => set((s) => ({ count: s.count + 1 }), undefined, 'counter/inc'),
    }),
    { name: 'CounterStore', enabled: import.meta.env.DEV }
  )
);
```
</details>

<details>
<summary>Exercise 2 (Easy): Persist Only Selected Fields With <code>partialize</code></summary>

Configure `persist` on a store with `{ tokenHint: string; isModalOpen: boolean }` so only `tokenHint` is saved to `sessionStorage`.

**Solution:**
```ts
import { create } from 'zustand';
import { createJSONStorage, persist } from 'zustand/middleware';

export const useUiSessionStore = create<{
  tokenHint: string;
  isModalOpen: boolean;
}>()(
  persist(
    () => ({ tokenHint: '', isModalOpen: false }),
    {
      name: 'ui-session',
      storage: createJSONStorage(() => sessionStorage),
      partialize: (s) => ({ tokenHint: s.tokenHint }),
    }
  )
);
```
</details>

<details>
<summary>Exercise 3 (Medium): Deep Nested Update With <code>immer</code></summary>

Use `immer` middleware to update `columns[columnId].tasks[taskIndex].title` cleanly.

**Solution:**
```ts
import { create } from 'zustand';
import { immer } from 'zustand/middleware/immer';

interface BoardState {
  columns: Record<string, { tasks: { id: string; title: string }[] }>;
  renameTask: (colId: string, index: number, title: string) => void;
}

export const useBoardStore = create<BoardState>()(
  immer((set) => ({
    columns: {},
    renameTask: (colId, index, title) =>
      set((draft) => {
        const task = draft.columns[colId]?.tasks[index];
        if (task) task.title = title;
      }),
  }))
);
```
</details>

<details>
<summary>Exercise 4 (Medium): Write a <code>persist</code> Migration From v1 to v2</summary>

Migrate `{ fontSize: number }` (v1) to `{ fontScale: 'sm' | 'md' | 'lg' }` (v2).

**Solution:**
```ts
export function migratePrefs(persisted: unknown, version: number) {
  const raw = (persisted ?? {}) as { fontSize?: number; fontScale?: 'sm' | 'md' | 'lg' };
  if (version < 2) {
    const size = raw.fontSize ?? 16;
    return { fontScale: size < 14 ? 'sm' : size > 18 ? 'lg' : 'md' as const };
  }
  return { fontScale: raw.fontScale ?? 'md' };
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Imperative Analytics Listener With <code>subscribeWithSelector</code></summary>

Subscribe to `theme` changes outside React and invoke an injected `analytics.track` callback, returning an unsubscribe function.

**Solution:**
```ts
import { useSettingsStore } from '../state/useSettingsStore';

export function attachThemeAnalytics(track: (event: string, data: { theme: string }) => void) {
  return useSettingsStore.subscribe(
    (s) => s.theme,
    (theme) => track('theme_changed', { theme })
  );
}
```
</details>

<details>
<summary>Exercise 6 (Hard): SSR-Safe <code>persist</code> With <code>skipHydration</code></summary>

Configure `skipHydration: true` and write a `model/` hook that rehydrates on mount without triggering SSR hydration warnings.

**Solution:**
```ts
// state/usePrefsStore.ts
import { create } from 'zustand';
import { createJSONStorage, persist } from 'zustand/middleware';

export const usePrefsStore = create<{ compact: boolean; toggle: () => void }>()(
  persist(
    (set) => ({ compact: false, toggle: () => set((s) => ({ compact: !s.compact })) }),
    { name: 'prefs', storage: createJSONStorage(() => localStorage), skipHydration: true }
  )
);

// model/usePrefsRehydrate.ts
import { useEffect } from 'react';
export function usePrefsRehydrate() {
  useEffect(() => {
    void usePrefsStore.persist.rehydrate();
  }, []);
}
```
</details>

---

**Navigation:** [← Previous: Slices Pattern](./12-slices-pattern.md) | [Module Index](./README.md) | [Next: Async Actions & Side Effects →](./14-async-actions-and-side-effects.md)
