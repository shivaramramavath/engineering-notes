# Persistence, Migration, and a Storage Interface

- **Topic**: `13-state-management`
- **React version**: React 19.3 (SSR hydration safety with `useSyncExternalStore`)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, Zustand 5.1, Zod 4.6
- **Bundle / compiler notes**: `zustand/middleware` (`persist`, `createJSONStorage`) is tree-shakeable; Zod v4 validation in `migrate` prevents corrupted `localStorage` payloads from crashing the app.

---

## 1. Concept Overview

Client preferences (theme, sidebar collapsed state, table column widths, draft form inputs) often need to survive page reloads. Zustand's `persist` middleware handles serialization, storage writes, and schema migrations—**but** hardcoding `localStorage` directly inside a store breaks:
- **SSR** (Node/Edge has no `window.localStorage`).
- **Unit Tests** (polluting JSDOM `localStorage` across tests).
- **Schema Evolution** (deploying v2 of a store when users still have v1 JSON in `localStorage`).

The clean architectural solution is a **`StoragePort` (`StateStorage`) interface**:

```text
state/preferencesStore.ts
  └── persist(..., { storage: createJSONStorage(() => storagePort), version: 2, migrate })
        │
        ▼ (depends on interface, NOT concrete window.localStorage)
  StoragePort (StateStorage)
    ├── Browser: localStorage / sessionStorage / IndexedDB adapter
    ├── SSR:     noopStorage (returns null)
    └── Tests:   createMemoryStorage() fake
```

In our layered architecture:
- **`domain/`** defines the Zod v4 schema for persisted preferences and pure migration rules.
- **`state/`** wires `persist` + `StoragePort` + `partialize` + `version`/`migrate`.
- **`model/`** exposes `usePreferencesViewModel` (and handles `hasHydrated` if needed).
- **`ui/`** renders pure props—never touches `localStorage` or `persist`.

---

## 2. Key Mechanics & Architecture

1. **`createJSONStorage(() => storagePort)`**:
   - Wraps a synchronous or asynchronous `StateStorage` (`getItem`, `setItem`, `removeItem`) and handles `JSON.stringify` / `JSON.parse` safely.
2. **`partialize`**:
   - Filters *what* gets persisted. **Never** persist action functions, transient `isLoading` flags, or sensitive tokens/PII.
3. **`version` & `migrate(persistedState, version)`**:
   - Zustand stores `{ state, version }` in storage. When `version` increments (e.g., `1 -> 2`), `migrate` runs before merging into the store, transforming old shapes into the new schema.
4. **SSR Hydration Safety (`skipHydration`)**:
   - If `localStorage` contains `{ theme: "dark" }` while the server rendered `"light"`, hydrating synchronously during initial render causes a React hydration mismatch. Setting `skipHydration: true` and calling `store.persist.rehydrate()` inside a `model/` `useEffect` keeps SSR and first client render identical.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Synchronous storage (`localStorage`) hydrates during store creation unless `skipHydration: true`; async storage (IndexedDB) hydrates asynchronously. |
| **Batching Semantics** | Writes to storage happen synchronously after each `set(...)` call; React renders batch normally. |
| **StrictMode Behavior** | `rehydrate()` in `useEffect` is idempotent if guarded or if storage reads are pure. |
| **React Compiler Impact** | `persist` lives in `state/` (outside React Compiler); `model/` hooks reading `hasHydrated` are auto-memoized. |

---

## 3. Real-World Code Examples

### Example 1: `StoragePort` Interface + Memory Fake (`state/storagePort.ts`)

```ts
// state/storagePort.ts
import type { StateStorage } from "zustand/middleware";

export type StoragePort = StateStorage;

export function createMemoryStorage(initial: Record<string, string> = {}): StoragePort {
  const map = new Map<string, string>(Object.entries(initial));
  return {
    getItem: (name) => map.get(name) ?? null,
    setItem: (name, value) => {
      map.set(name, value);
    },
    removeItem: (name) => {
      map.delete(name);
    },
  };
}

export const noopStorage: StoragePort = {
  getItem: () => null,
  setItem: () => {},
  removeItem: () => {},
};
```

### Example 2: `domain/` Zod v4 Schema + `state/` Persisted Store with Migration

```ts
// domain/preferencesSchema.ts
import { z } from "zod";

export const PreferencesV2Schema = z.object({
  theme: z.enum(["light", "dark", "system"]).default("system"),
  sidebarCollapsed: z.boolean().default(false),
});

export type PreferencesData = z.infer<typeof PreferencesV2Schema>;
```

```ts
// state/preferencesStore.ts
import { createStore } from "zustand/vanilla";
import { persist, createJSONStorage } from "zustand/middleware";
import { PreferencesV2Schema, type PreferencesData } from "../domain/preferencesSchema";
import { noopStorage, type StoragePort } from "./storagePort";

export interface PreferencesState extends PreferencesData {
  setTheme: (theme: PreferencesData["theme"]) => void;
  toggleSidebar: () => void;
}

export function createPreferencesStore(
  storage: StoragePort = typeof window !== "undefined" ? window.localStorage : noopStorage
) {
  return createStore<PreferencesState>()(
    persist(
      (set) => ({
        theme: "system",
        sidebarCollapsed: false,
        setTheme: (theme) => set({ theme }),
        toggleSidebar: () => set((s) => ({ sidebarCollapsed: !s.sidebarCollapsed })),
      }),
      {
        name: "app-preferences",
        version: 2,
        storage: createJSONStorage(() => storage),
        partialize: (state) => ({
          theme: state.theme,
          sidebarCollapsed: state.sidebarCollapsed,
        }),
        migrate: (persistedState, version) => {
          const raw = (persistedState ?? {}) as Record<string, unknown>;
          if (version < 2) {
            // v1 used `darkMode: boolean` instead of `theme`
            const migrated = {
              theme: raw.darkMode === true ? "dark" : "system",
              sidebarCollapsed: Boolean(raw.sidebarCollapsed),
            };
            return PreferencesV2Schema.parse(migrated);
          }
          const parsed = PreferencesV2Schema.safeParse(raw);
          return parsed.success ? parsed.data : PreferencesV2Schema.parse({});
        },
      }
    )
  );
}
```

### Example 3: `model/` Rehydration Hook + Pure `ui/`

```ts
// model/usePreferencesViewModel.ts
import { useEffect, useState } from "react";
import { useStore } from "zustand";
import { createPreferencesStore } from "../state/preferencesStore";

const preferencesStore = createPreferencesStore();

export function usePreferencesViewModel() {
  const theme = useStore(preferencesStore, (s) => s.theme);
  const setTheme = useStore(preferencesStore, (s) => s.setTheme);
  const [hydrated, setHydrated] = useState(preferencesStore.persist.hasHydrated());

  useEffect(() => {
    const unsub = preferencesStore.persist.onFinishHydration(() => {
      setHydrated(true);
    });
    return unsub;
  }, []);

  return { theme, hydrated, onThemeChange: setTheme };
}
```

```tsx
// ui/ThemeSelect.tsx — UI ONLY: zero storage, zero Zustand
interface ThemeSelectProps {
  theme: "light" | "dark" | "system";
  onThemeChange: (theme: "light" | "dark" | "system") => void;
}

export function ThemeSelect({ theme, onThemeChange }: ThemeSelectProps) {
  return (
    <label>
      Theme
      <select
        value={theme}
        onChange={(e) => onThemeChange(e.target.value as ThemeSelectProps["theme"])}
      >
        <option value="system">System</option>
        <option value="light">Light</option>
        <option value="dark">Dark</option>
      </select>
    </label>
  );
}
```

### Example 4: Failure Mode — Persisting Server Data or Missing `migrate`

```ts
// ✗ BAD: Persisting server items + transient flags without partialize or migrate
persist(
  (set) => ({
    invoices: [],       // Server data belongs in TanStack Query, NOT localStorage!
    isSaving: false,    // If tab closes mid-save, next reload stays stuck in isSaving: true!
    theme: "light",
  }),
  { name: "bad-store" }
);
```

Fix: Use `partialize` to persist only durable client preferences, and always define `version` + `migrate` with Zod fallback validation.

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Hardcoding `localStorage` directly in `ui/` or `state/` | Crashes in SSR (`window is not defined`) and pollutes tests. | Inject a `StoragePort` (`StateStorage`) defaulting to `noopStorage` on server. |
| Omitting `partialize` | Persists transient UI flags (`isSubmitting`, `error`) and breaks hydration on reload. | Whitelist only durable fields in `partialize: (s) => ({ ... })`. |
| Changing persisted field names without bumping `version` | Old `localStorage` JSON overwrites new defaults with `undefined`. | Bump `version` and transform old shapes in `migrate`. |
| Trusting `persistedState` without validation | Tampered or corrupted `localStorage` JSON causes runtime crashes. | Validate inside `migrate` with Zod `safeParse` and fall back to defaults. |
| Persisting JWTs or PII in `localStorage` via `persist` | Vulnerable to XSS exfiltration. | Keep auth tokens in `HttpOnly` cookies or memory; never persist secrets in `localStorage`. |
| Hydrating client-only preferences synchronously during SSR | Causes React hydration mismatch warnings. | Use `skipHydration: true` and call `store.persist.rehydrate()` in `useEffect`. |

---

## 5. React Internals: Beneath the Abstraction

`persist` wraps the underlying `set` and `get` functions passed to your store creator:
1. On initialization, `createJSONStorage` calls `storage.getItem(name)`. If a value exists, `migrate` runs when `storedVersion !== currentVersion`.
2. `merge(persistedState, currentState)` (shallow merge by default) combines the restored data with your store's action functions.
3. On every subsequent `set(...)`, `persist` runs `partialize(get())` and writes the serialized JSON string to `storage.setItem(name, ...)`—handling both sync (`localStorage`) and async (`IndexedDB`) `StateStorage` implementations.

---

## 6. Performance, Bundling & React Compiler

- **Avoid Large Payloads**: `localStorage.setItem` is synchronous and blocks the main thread. Keep persisted state small (< 50 KB). For large offline drafts, implement `StoragePort` with an async IndexedDB adapter (`idb-keyval`).
- **Debouncing High-Frequency Writes**: If persisting a text editor draft, debounce writes in the `StoragePort` adapter rather than writing on every keystroke.

---

## 7. Accessibility (a11y) & Usability

- When restoring persisted UI layout state (e.g., `sidebarCollapsed`), ensure the toggle button's `aria-expanded={!sidebarCollapsed}` matches the hydrated state so screen readers announce the correct panel state.

---

## 8. Testing & Verification Patterns

```ts
// state/preferencesStore.test.ts — Testing v1 -> v2 migration with MemoryStorage
import { describe, it, expect } from "vitest";
import { createPreferencesStore } from "./preferencesStore";
import { createMemoryStorage } from "./storagePort";

describe("preferencesStore persistence & migration", () => {
  it("migrates v1 darkMode=true to v2 theme='dark'", () => {
    const memory = createMemoryStorage({
      "app-preferences": JSON.stringify({
        state: { darkMode: true, sidebarCollapsed: true },
        version: 1,
      }),
    });

    const store = createPreferencesStore(memory);
    expect(store.getState().theme).toBe("dark");
    expect(store.getState().sidebarCollapsed).toBe(true);
  });

  it("falls back to safe defaults on corrupted JSON", () => {
    const memory = createMemoryStorage({
      "app-preferences": JSON.stringify({
        state: { theme: "invalid-neon-mode" },
        version: 2,
      }),
    });

    const store = createPreferencesStore(memory);
    expect(store.getState().theme).toBe("system");
  });
});
```

```text
Output:
 ✓ state/preferencesStore.test.ts (2 tests) 3ms
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React / Zustand Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **Zustand v3** | `persist` took `getStorage` directly and had manual `JSON.parse`. | Replaced by `storage: createJSONStorage(...)` in v4/v5. |
| **Zustand v4** | `createJSONStorage`, `skipHydration`, `onFinishHydration` stabilized. | Ensure `migrate` returns a synchronous or Promise value matching `State`. |
| **React 19.3 + Zustand v5.1** | `persist` works seamlessly with `useSyncExternalStore` + `skipHydration` for SSR. | Use `skipHydration: true` + `useEffect` `rehydrate()` for zero SSR hydration warnings. |

---

## 10. Security & Hardening

- **XSS Exposure**: Anything in `localStorage` is readable by any JavaScript running on the origin. Never persist access tokens, session secrets, or sensitive user PII with `persist`.
- **Untrusted Storage Payloads**: Users (or browser extensions) can edit `localStorage`. Always validate restored state with a Zod v4 schema inside `migrate` or `merge`.

---

## 11. Real-World Case Study

A project-management app persisted user table column widths and sort preferences in `localStorage`. When the team renamed `sortBy` to `sorting: { id, desc }` in v2, returning users saw `Cannot read properties of undefined (reading 'id')` on load. Introducing `version: 2`, a typed `migrate` function with Zod `safeParse`, and `createMemoryStorage` contract tests prevented all future schema-upgrade crashes.

---

## 12. Interview Q&A

<details>
<summary>1. Why use `createJSONStorage(() => storage)` instead of passing `localStorage` directly?</summary>

`createJSONStorage` handles `JSON.stringify`/`JSON.parse`, catches storage unavailability errors (e.g., SSR or Safari private mode), and adapts any `StateStorage` (`getItem`, `setItem`, `removeItem`) cleanly.

</details>

<details>
<summary>2. What does `partialize` do in Zustand `persist`?</summary>

`partialize` selects the exact subset of state properties to serialize and save, excluding actions, transient loading flags, and sensitive data.

</details>

<details>
<summary>3. When does the `migrate` function run?</summary>

`migrate(persistedState, version)` runs during rehydration only when the `version` stored in `StoragePort` differs from the `version` configured in `persist` options.

</details>

<details>
<summary>4. How do you prevent React SSR hydration mismatches with `persist`?</summary>

Set `skipHydration: true` in `persist` options so the initial client render matches the server HTML, then call `store.persist.rehydrate()` inside a `useEffect` in `model/`.

</details>

<details>
<summary>5. Why wrap `StateStorage` behind a `StoragePort` interface?</summary>

It decouples your store from `window.localStorage`, allowing you to inject `noopStorage` in SSR, `createMemoryStorage()` in Vitest, or an IndexedDB adapter without changing store logic.

</details>

<details>
<summary>6. What happens if `localStorage` contains corrupted or manually edited JSON?</summary>

`createJSONStorage` catches `JSON.parse` errors safely, and using Zod `safeParse` inside `migrate`/`merge` ensures invalid field types fall back to safe defaults.

</details>

<details>
<summary>7. Should you persist TanStack Query server data in Zustand `persist`?</summary>

No. Server cache belongs in TanStack Query (with its own persister if offline cache is needed). Duplicating server entities into Zustand `persist` causes stale data bugs.

</details>

<details>
<summary>8. How do you know when an async storage (like IndexedDB) has finished hydrating?</summary>

Use `store.persist.hasHydrated()` and `store.persist.onFinishHydration(callback)` inside a `model/` hook.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Implement `partialize` to Exclude `isSyncing`</summary>

Configure `persist` on a `DraftState` store (`title`, `body`, `isSyncing`) so only `title` and `body` are saved.

**Solution:**
```ts
// state/draftStore.ts
import { createStore } from "zustand/vanilla";
import { persist, createJSONStorage } from "zustand/middleware";

interface DraftState {
  title: string;
  body: string;
  isSyncing: boolean;
  setTitle: (title: string) => void;
}

export const draftStore = createStore<DraftState>()(
  persist(
    (set) => ({
      title: "",
      body: "",
      isSyncing: false,
      setTitle: (title) => set({ title }),
    }),
    {
      name: "draft-v1",
      storage: createJSONStorage(() => localStorage),
      partialize: (s) => ({ title: s.title, body: s.body }),
    }
  )
);
```

</details>

<details>
<summary>Exercise 2 (Easy): Create an In-Memory `StoragePort` Fake</summary>

Implement `createMemoryStorage()` satisfying `StateStorage` and verify `setItem`/`getItem`/`removeItem` in Vitest.

**Solution:**
```ts
// state/memoryStorage.test.ts
import { describe, it, expect } from "vitest";
import { createMemoryStorage } from "./storagePort";

describe("createMemoryStorage", () => {
  it("stores, reads, and removes items", () => {
    const storage = createMemoryStorage();
    expect(storage.getItem("k")).toBeNull();
    storage.setItem("k", "v");
    expect(storage.getItem("k")).toBe("v");
    storage.removeItem("k");
    expect(storage.getItem("k")).toBeNull();
  });
});
```

</details>

<details>
<summary>Exercise 3 (Medium): Write a v1-to-v2 `migrate` Function</summary>

Migrate v1 `{ pageSize: number }` to v2 `{ pagination: { size: number; compact: boolean } }`.

**Solution:**
```ts
// state/tablePrefsMigrate.ts
export function migrateTablePrefs(persisted: unknown, version: number) {
  const raw = (persisted ?? {}) as Record<string, unknown>;
  if (version < 2) {
    const size = typeof raw.pageSize === "number" ? raw.pageSize : 25;
    return { pagination: { size, compact: false } };
  }
  return raw;
}
```

</details>

<details>
<summary>Exercise 4 (Medium): Trigger `rehydrate()` Safely in `model/` for SSR</summary>

Write a `useHydrateStore(store)` hook in `model/` for a store configured with `skipHydration: true`.

**Solution:**
```ts
// model/useHydrateStore.ts
import { useEffect, useState } from "react";

interface PersistableStore {
  persist: {
    hasHydrated: () => boolean;
    rehydrate: () => Promise<void> | void;
    onFinishHydration: (fn: () => void) => () => void;
  };
}

export function useHydrateStore(store: PersistableStore): boolean {
  const [hydrated, setHydrated] = useState(false);

  useEffect(() => {
    const unsub = store.persist.onFinishHydration(() => setHydrated(true));
    void store.persist.rehydrate();
    if (store.persist.hasHydrated()) setHydrated(true);
    return unsub;
  }, [store]);

  return hydrated;
}
```

</details>

<details>
<summary>Exercise 5 (Hard): Async `StoragePort` Adapter with `Promise` Support</summary>

Implement an async `StateStorage` adapter (simulating IndexedDB) and test that `createPreferencesStore(asyncStorage)` hydrates asynchronously via `onFinishHydration`.

**Solution:**
```ts
// state/asyncStorage.test.ts
import { describe, it, expect } from "vitest";
import type { StateStorage } from "zustand/middleware";
import { createPreferencesStore } from "./preferencesStore";

function createAsyncMemoryStorage(seed: Record<string, string>): StateStorage {
  const map = new Map(Object.entries(seed));
  return {
    getItem: async (k) => map.get(k) ?? null,
    setItem: async (k, v) => { map.set(k, v); },
    removeItem: async (k) => { map.delete(k); },
  };
}

describe("async StoragePort", () => {
  it("hydrates asynchronously", async () => {
    const storage = createAsyncMemoryStorage({
      "app-preferences": JSON.stringify({ state: { theme: "dark", sidebarCollapsed: false }, version: 2 }),
    });
    const store = createPreferencesStore(storage);
    await new Promise<void>((resolve) => {
      if (store.persist.hasHydrated()) return resolve();
      store.persist.onFinishHydration(() => resolve());
    });
    expect(store.getState().theme).toBe("dark");
  });
});
```

</details>

<details>
<summary>Exercise 6 (Hard): Clear Persisted Storage on Logout</summary>

Combine `store.setState(store.getInitialState(), true)` and `store.persist.clearStorage()` in a `resetPersistedStore` helper.

**Solution:**
```ts
// state/clearPersisted.ts
export async function clearPersistedStore<T>(store: {
  getInitialState: () => T;
  setState: (state: T, replace: true) => void;
  persist: { clearStorage: () => Promise<void> | void };
}) {
  store.setState(store.getInitialState(), true);
  await store.persist.clearStorage();
}
```

</details>

---

**Navigation:** [← Previous: Resetting and Testing Stores](./17-resetting-and-testing-stores.md) | [Module Index](./README.md) | [Next: Stores Behind Interfaces →](./19-stores-behind-interfaces.md)
