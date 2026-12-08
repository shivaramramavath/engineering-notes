# Dependency Inversion for API Clients, Storage, Clock, and Stores

- **Topic**: `05-component-design`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Interfaces are erased completely at compile time by TypeScript; tree-shaking eliminates unused test/fake implementations from production Vite bundles.

---

## 1. Concept Overview

**Dependency Inversion (DIP)** states that high-level policy (`model/` view-models and `domain/` rules) should **not** depend on low-level concrete details (`fetch`, `localStorage`, `Date.now()`, or a concrete auth SDK singleton). Instead, both depend on **TypeScript interfaces** (ports).

```mermaid
flowchart TB
    VM["model/ (useSessionViewModel)"] -->|"Depends on interfaces"| PORT["Ports: ApiClient, StoragePort, Clock, AuthStorePort"]
    REAL["api/ & state/ (HttpApiClient, BrowserStorage, SystemClock)"] -.->|"Implements"| PORT
    FAKE["tests/ (InMemoryApiClient, MemoryStorage, FakeClock)"] -.->|"Implements"| PORT
```

**Why before how:** When `useCheckoutViewModel` calls `window.localStorage.getItem(...)`, `Date.now()`, or `axios.post(...)` directly, unit testing requires brittle `vi.spyOn(window, 'localStorage')` or global `vi.useFakeTimers()` hacks, and swapping backends or storage engines forces edits inside business orchestration. Modeling external side effects as interfaces makes every dependency swappable in one line.

---

## 2. Key Mechanics & Architecture

### The 4 Core Infrastructure Ports

| Port Interface | Production Adapter | In-Memory Test Fake |
| :--- | :--- | :--- |
| **`ApiClient`** | `createHttpApiClient(baseUrl)` using `fetch` | `createInMemoryApiClient(seed)` |
| **`StoragePort`** | `browserLocalStorage` wrapping `window.localStorage` | `createMemoryStorage()` (`Map<string, string>`) |
| **`Clock`** | `{ now: () => Date.now() }` | `createFakeClock(initialMs)` with `advanceBy(ms)` |
| **`AuthStore`** | Zustand / OAuth SDK adapter | `createFakeAuthStore(user)` |

### Technical Characteristics Table

| Characteristic | Behavior with Dependency Inversion |
| :--- | :--- |
| **Execution Phase** | Interfaces vanish at compile time; adapters execute during `actions` / `useEffect` / `queryFn` |
| **Batching Semantics** | Fake adapters resolve synchronously or via microtasks, keeping React 19 `act()` deterministic |
| **StrictMode Behavior** | Injected `Clock` and `StoragePort` prevent non-deterministic `Date.now()` diffs across dev double-renders |
| **React Compiler Impact** | Passing stable adapter instances via React 19 `<Context value={deps}>` preserves Compiler memoization |

---

## 3. Real-World Code Examples

### 3.1 Basic: `ApiClient` & `Clock` Interfaces + Real/Fake Implementations

```ts
// shared/ports/clock.ts
export interface Clock {
  now: () => number;
}

export const systemClock: Clock = {
  now: () => Date.now(),
};

export function createFakeClock(initialMs = 1_700_000_000_000) {
  let current = initialMs;
  return {
    now: () => current,
    advanceBy: (ms: number) => {
      current += ms;
    },
  };
}
```

```ts
// features/session/api/sessionApi.ts
export interface Session {
  token: string;
  expiresAtMs: number;
}

export interface SessionApiClient {
  refresh: () => Promise<Session>;
}

export function createHttpSessionApi(baseUrl: string): SessionApiClient {
  return {
    async refresh() {
      const res = await fetch(`${baseUrl}/auth/refresh`, { method: 'POST' });
      if (!res.ok) throw new Error(`HTTP ${res.status}`);
      return res.json() as Promise<Session>;
    },
  };
}

export function createFakeSessionApi(session: Session): SessionApiClient {
  return {
    refresh: async () => session,
  };
}
```

### 3.2 Realistic: `StoragePort` + `AuthStore` Port with React 19 Context

```tsx
// shared/ports/storage.ts
export interface StoragePort {
  getItem: (key: string) => string | null;
  setItem: (key: string, value: string) => void;
  removeItem: (key: string) => void;
}

export const browserLocalStorage: StoragePort = {
  getItem: (key) => window.localStorage.getItem(key),
  setItem: (key, value) => window.localStorage.setItem(key, value),
  removeItem: (key) => window.localStorage.removeItem(key),
};

export function createMemoryStorage(initial: Record<string, string> = {}): StoragePort {
  const map = new Map(Object.entries(initial));
  return {
    getItem: (key) => map.get(key) ?? null,
    setItem: (key, value) => { map.set(key, value); },
    removeItem: (key) => { map.delete(key); },
  };
}
```

```ts
// features/auth/state/authStorePort.ts
export interface AuthUser {
  id: string;
  role: 'admin' | 'member';
}

export interface AuthStorePort {
  getUser: () => AuthUser | null;
  signOut: () => Promise<void>;
}
```

In React 19, provide production dependencies at the app root using `<Context value={...}>` (no `.Provider` needed):

```tsx
// app/DepsContext.tsx
import { createContext, use } from 'react';
import type { Clock } from '../shared/ports/clock';
import type { StoragePort } from '../shared/ports/storage';
import type { SessionApiClient } from '../features/session/api/sessionApi';

export interface AppDeps {
  clock: Clock;
  storage: StoragePort;
  sessionApi: SessionApiClient;
}

const DepsContext = createContext<AppDeps | null>(null);

export function AppDepsProvider({ deps, children }: { deps: AppDeps; children: React.ReactNode }) {
  return <DepsContext value={deps}>{children}</DepsContext>;
}

export function useAppDeps(): AppDeps {
  const ctx = use(DepsContext);
  if (!ctx) throw new Error('useAppDeps must be used inside AppDepsProvider');
  return ctx;
}
```

### 3.3 Edge Case: Swapping Real `localStorage` When Safari Private Mode Throws

`window.localStorage.setItem` throws `QuotaExceededError` in restricted environments. Because `StoragePort` is an interface, you can wrap `browserLocalStorage` with a safe fallback adapter without touching any `model/` or `ui/` code:

```ts
export function createSafeStorage(primary: StoragePort, fallback: StoragePort): StoragePort {
  return {
    getItem: (k) => {
      try { return primary.getItem(k); } catch { return fallback.getItem(k); }
    },
    setItem: (k, v) => {
      try { primary.setItem(k, v); } catch { fallback.setItem(k, v); }
    },
    removeItem: (k) => {
      try { primary.removeItem(k); } catch { fallback.removeItem(k); }
    },
  };
}
```

### 3.4 Failure Mode & Fix: Direct `Date.now()` & `localStorage` Breaking Determinism

**Failure Mode:** Calling `Date.now()` directly inside `useSessionViewModel` makes expiry checks flaky in CI and forces global `vi.setSystemTime` mutations that bleed across parallel tests.  
**Fix:** Inject `clock: Clock` and `storage: StoragePort` into `useSessionViewModel({ clock, storage, sessionApi })`:

```ts
export function isSessionExpired(expiresAtMs: number, clock: Clock): boolean {
  return clock.now() >= expiresAtMs;
}
```

### 3.5 Modern React 19: Overriding `AppDepsProvider` in Integration Tests

```tsx
<AppDepsProvider
  deps={{
    clock: createFakeClock(1_700_000_000_000),
    storage: createMemoryStorage({ theme: 'dark' }),
    sessionApi: createFakeSessionApi({ token: 'tok_test', expiresAtMs: 1_700_000_060_000 }),
  }}
>
  <SessionContainer />
</AppDepsProvider>
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Calling `localStorage` directly inside `ui/` or `model/` | Couples code to browser globals and breaks SSR/tests | Inject `StoragePort` interface with memory fake |
| Using `vi.mock('../api/client')` in every test file | Fragile module-path coupling and slow test startup | Pass fake `ApiClient` via parameter or `AppDepsProvider` |
| Calling `Date.now()` or `new Date()` in `domain/` rules | Non-deterministic pure functions | Pass `nowMs: number` or `Clock` into `domain/` |
| Exposing raw `AxiosResponse` on `ApiClient` | Leaks HTTP library types into `model/` | Return clean `domain/` types from `ApiClient` |
| Over-abstracting pure utilities (`Math`, `JSON.parse`) | Unnecessary boilerplate for stateless stdlib | Only invert **side-effectful / replaceable** I/O ports |
| Creating unstable `deps={{ ... }}` inline in `App.tsx` | Re-creates context value every root render | Define `prodDeps` once at module scope or memoize |

---

## 5. React Internals: Beneath the Abstraction

React 19's `use(DepsContext)` reads the nearest `<DepsContext value={...}>` provider Fiber during render and registers a context dependency on the consuming `model/` Container Fiber. If `prodDeps` is instantiated once outside the component (or stabilized by React Compiler 1.0), the `value` reference never changes across renders—meaning `AppDepsProvider` incurs **zero** extra context propagation re-renders.

---

## 6. Performance, Bundling & React Compiler

- **Tree-Shaking:** Because `createFakeSessionApi` and `createMemoryStorage` live in separate factory functions (or `*.fake.ts` files) and are only imported in tests/Storybook, Vite's Rolldown bundler completely tree-shakes them out of production builds.
- **Zero Runtime Cost:** TypeScript `interface` definitions compile to zero bytes of JavaScript.

---

## 7. Accessibility (a11y) & Usability

Dependency inversion also improves accessibility testing: injecting a `Notifier` port (`{ announce: (msg: string) => void }`) or `FocusManager` port lets `model/` tests assert that errors trigger screen-reader announcements without needing real toast DOM portals in every hook test.

---

## 8. Testing & Verification Patterns

```ts
import { describe, it, expect } from 'vitest';
import { createFakeClock } from '../shared/ports/clock';
import { createMemoryStorage } from '../shared/ports/storage';
import { isSessionExpired } from './sessionRules';

describe('Dependency Inversion Ports', () => {
  it('evaluates session expiry deterministically with FakeClock', () => {
    const clock = createFakeClock(1000);
    expect(isSessionExpired(2000, clock)).toBe(false);
    clock.advanceBy(1000);
    expect(isSessionExpired(2000, clock)).toBe(true);
  });

  it('persists preferences in MemoryStorage without window', () => {
    const storage = createMemoryStorage();
    storage.setItem('locale', 'en-US');
    expect(storage.getItem('locale')).toBe('en-US');
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `<Context.Provider value={...}>` + `useContext` | Verbose provider nesting |
| **React 18** | StrictMode double-mounts effects, exposing un-inverted global singletons | Inject `ApiClient`/`Clock` to keep effects deterministic |
| **React 19** | `<Context value={...}>` + `use(Context)` (works conditionally too) | Replace `<DepsContext.Provider>` with `<DepsContext value={...}>` |

---

## 10. Security & Hardening

- **Token Isolation:** Never store sensitive JWTs in `browserLocalStorage` if XSS is a threat; because `AuthStorePort` abstracts token retrieval, you can migrate from `localStorage` to `HttpOnly` cookies by swapping one adapter in `api/` without touching `model/` or `ui/`.
- **Adapter-Level Validation:** Validate external `ApiClient` JSON responses with `domain/` Zod schemas inside the HTTP adapter so malformed server payloads fail at the boundary.

---

## 11. Real-World Case Study

A multi-tenant analytics app needed to migrate from `localStorage` + REST `fetch` to IndexedDB + GraphQL while keeping offline Playwright tests fast. Because all 18 features depended on `StoragePort` and `AnalyticsApiClient` interfaces, the team built the new adapters in parallel, swapped them in `AppDepsProvider`, and ran the entire 400-test Vitest suite against the in-memory fakes with zero test rewrites.

---

## 12. Interview Q&A

<details>
<summary>1. What is Dependency Inversion in a React frontend?</summary>
High-level feature orchestration (`model/`) depends on TypeScript interfaces (`ApiClient`, `StoragePort`, `Clock`, `AuthStorePort`) rather than concrete implementations (`fetch`, `window.localStorage`, `Date.now()`, or a Zustand singleton).
</details>

<details>
<summary>2. Why prefer passing fakes via interfaces over `vi.mock()`?</summary>
`vi.mock()` couples tests to internal file paths and breaks refactoring. Passing an in-memory fake that implements `ApiClient` is type-checked by TypeScript, faster, and works identically in Vitest, Storybook, and browser previews.
</details>

<details>
<summary>3. Should every function in the app have an interface?</summary>
No. Pure functions (`domain/` math, string formatters) need no interface. Invert **boundaries with side effects or external I/O**: network (`ApiClient`), persistence (`StoragePort`), time (`Clock`), auth (`AuthStorePort`), and telemetry (`Analytics`).
</details>

<details>
<summary>4. How does React 19 improve dependency injection via Context?</summary>
React 19 allows `<DepsContext value={deps}>` directly without `.Provider` and introduces `use(DepsContext)` which can be called conditionally.
</details>

<details>
<summary>5. Where should `ApiClient` interfaces live?</summary>
Feature-specific `ApiClient` interfaces live in `features/<feature>/api/`, while cross-cutting ports (`Clock`, `StoragePort`, `Notifier`) live in `shared/ports/`.
</details>

<details>
<summary>6. How do you prevent test fakes from bloating the production bundle?</summary>
Export factory functions (`createInMemoryApi`) from separate test/fake modules or rely on tree-shaking—since `App.tsx` only imports `createHttpApi`, Vite drops unused fakes.
</details>

<details>
<summary>7. Why invert `Clock` (`() => number`)?</summary>
Time-dependent logic (token expiry, countdowns, relative timestamps) becomes 100% deterministic in unit tests without mutating global `Date` via `vi.useFakeTimers()`.
</details>

<details>
<summary>8. How do you invert a Zustand store when a feature might swap auth providers?</summary>
Define an `AuthStorePort` interface (`getUser`, `signOut`, `subscribe`) and wrap the Zustand store (or Auth0/Clerk SDK) in an adapter implementing that port.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Create a `Clock` Port and Fake</summary>

Write `Clock` (`now(): number`) and `createFakeClock(startMs)` with `advanceBy(ms)`.

```ts
export interface Clock {
  now: () => number;
}

export function createFakeClock(startMs: number) {
  let time = startMs;
  return {
    now: () => time,
    advanceBy: (ms: number) => { time += ms; },
  };
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Implement `MemoryStorage` for `StoragePort`</summary>

Build `createMemoryStorage()` implementing `getItem`, `setItem`, and `removeItem`.

```ts
export interface StoragePort {
  getItem: (key: string) => string | null;
  setItem: (key: string, value: string) => void;
  removeItem: (key: string) => void;
}

export function createMemoryStorage(): StoragePort {
  const store = new Map<string, string>();
  return {
    getItem: (k) => store.get(k) ?? null,
    setItem: (k, v) => { store.set(k, v); },
    removeItem: (k) => { store.delete(k); },
  };
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Build a Safe `StoragePort` Decorator</summary>

Wrap a `StoragePort` so `QuotaExceededError` falls back silently to an in-memory store.

```ts
export function withMemoryFallback(primary: StoragePort, fallback: StoragePort): StoragePort {
  return {
    getItem: (k) => { try { return primary.getItem(k); } catch { return fallback.getItem(k); } },
    setItem: (k, v) => { try { primary.setItem(k, v); } catch { fallback.setItem(k, v); } },
    removeItem: (k) => { try { primary.removeItem(k); } catch { fallback.removeItem(k); } },
  };
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Create a React 19 `DepsProvider`</summary>

Use `<DepsContext value={deps}>` and `use(DepsContext)` to inject `{ clock, storage }`.

```tsx
import { createContext, use } from 'react';
import type { Clock } from './clock';
import type { StoragePort } from './storage';

const DepsContext = createContext<{ clock: Clock; storage: StoragePort } | null>(null);

export function DepsProvider({
  deps,
  children,
}: {
  deps: { clock: Clock; storage: StoragePort };
  children: React.ReactNode;
}) {
  return <DepsContext value={deps}>{children}</DepsContext>;
}

export function useDeps() {
  const ctx = use(DepsContext);
  if (!ctx) throw new Error('Missing DepsProvider');
  return ctx;
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Invert `AuthStorePort` Over Zustand</summary>

Define `AuthStorePort` and write both a Zustand adapter and an in-memory test fake.

```ts
import { createStore } from 'zustand/vanilla';

export interface AuthStorePort {
  getToken: () => string | null;
  setToken: (token: string | null) => void;
}

export function createZustandAuthAdapter(): AuthStorePort {
  const store = createStore<{ token: string | null; setToken: (t: string | null) => void }>((set) => ({
    token: null,
    setToken: (token) => set({ token }),
  }));
  return {
    getToken: () => store.getState().token,
    setToken: (t) => store.getState().setToken(t),
  };
}

export function createFakeAuthStore(initialToken: string | null = null): AuthStorePort {
  let token = initialToken;
  return {
    getToken: () => token,
    setToken: (t) => { token = t; },
  };
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Contract Test Real vs. Fake `ApiClient`</summary>

Write a shared Vitest contract suite that runs the same assertions against `createInMemoryTodoApi` (and any future HTTP/MSW adapter).

```ts
import { describe, it, expect } from 'vitest';

export interface TodoApiClient {
  list: () => Promise<Array<{ id: string; text: string }>>;
  add: (text: string) => Promise<{ id: string; text: string }>;
}

function runTodoApiContract(name: string, makeApi: () => TodoApiClient) {
  describe(`${name} contract`, () => {
    it('creates and lists a todo', async () => {
      const api = makeApi();
      await api.add('Write tests');
      const items = await api.list();
      expect(items.some((t) => t.text === 'Write tests')).toBe(true);
    });
  });
}

runTodoApiContract('InMemoryTodoApi', () => {
  const items: Array<{ id: string; text: string }> = [];
  return {
    list: async () => [...items],
    add: async (text) => {
      const next = { id: String(items.length + 1), text };
      items.push(next);
      return next;
    },
  };
});
```
</details>

---

**Navigation:** [← Previous: Refactoring a Fat Component Step by Step](./10-refactoring-a-fat-component-step-by-step.md) | [Module Index](./README.md) | [Next: Testing Each Layer →](./12-testing-each-layer.md)
