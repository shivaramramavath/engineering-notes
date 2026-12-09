# Stores Behind Interfaces (Dependency Inversion)

- **Topic**: `13-state-management`
- **React version**: React 19.3 (`useSyncExternalStore`, `<Context value={...}>`, `use()`)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, Zustand 5.1
- **Bundle / compiler notes**: TypeScript interfaces erase completely at build time (0 bytes bundle cost); `useSyncExternalStore` in `model/` works identically with Zustand or an in-memory fake port.

---

## 1. Concept Overview

When `model/useCheckoutViewModel.ts` directly imports `useAuthStore` from `state/authStore.ts`, your view-model is **tightly coupled** to Zustand and to that concrete singleton. If you later want to:
- Test `useCheckoutViewModel` with a deterministic in-memory auth state without touching global Zustand stores,
- Swap Zustand for Jotai, Redux Toolkit, or a server-backed session adapter, or
- Enforce strict **Dependency Inversion (DIP)** in a modular monorepo,

you put the store behind a **typed interface (Port)**—for example, `AuthStorePort`:

```text
  model/useCheckoutViewModel.ts
    └── depends on ──▶ domain/authPort.ts (AuthStorePort interface)
                              ▲
                              │ implements (Adapter)
            ┌─────────────────┴─────────────────┐
            │                                   │
   state/zustandAuthAdapter.ts         test/fakeAuthPort.ts
   (wraps Zustand createStore)         (in-memory test double)
```

In our layered architecture:
- **`domain/`** (or `state/` contract file) defines the pure TypeScript `AuthStorePort` interface—zero Zustand, zero React.
- **`state/`** implements `createZustandAuthPort()` adapting a Zustand `createStore` to `AuthStorePort`.
- **`model/`** accepts `AuthStorePort` via function parameter or React 19 `<Context value={port}>`, subscribing with `useSyncExternalStore`.
- **`ui/`** remains 100% pure—props in, events out.

---

## 2. Key Mechanics & Architecture

1. **The Store Port Shape (`SubscribablePort<TSnapshot, TActions>`)**:
   - `getSnapshot: () => TSnapshot` — synchronous read of immutable snapshot.
   - `subscribe: (listener: () => void) => () => void` — compatible directly with React's `useSyncExternalStore`.
   - `actions` (or methods directly on the port): `signIn`, `signOut`, etc.
2. **Connecting a Port to React (`useSyncExternalStore`)**:
   - Inside `model/`, `usePortSelector(port, selector)` calls `useSyncExternalStore(port.subscribe, () => selector(port.getSnapshot()), () => selector(port.getInitialSnapshot()))`.
   - Notice `model/` doesn't even need to import `zustand` if it consumes the port via `useSyncExternalStore`!
3. **Injection via React 19 `<Context value={port}>` or Hook Parameter**:
   - Passing `port` as a `deps` parameter (`useCheckoutViewModel(deps = defaultDeps)`) or via `<AuthPortContext value={port}>` makes every view-model trivially testable with a fake port.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | `getSnapshot()` and `subscribe()` are wired by `useSyncExternalStore` during render/commit; zero extra render passes. |
| **Batching Semantics** | Updates triggered by `port.signOut()` batch identically to direct Zustand calls. |
| **StrictMode Behavior** | `subscribe` / `unsubscribe` pairs are clean and idempotent across StrictMode double-mounts. |
| **React Compiler Impact** | TypeScript interfaces have zero runtime footprint; React Compiler 1.0 memoizes `model/` selectors and `ui/` JSX normally. |

---

## 3. Real-World Code Examples

### Example 1: Pure `AuthStorePort` Interface (`domain/authPort.ts`)

```ts
// domain/authPort.ts — Zero React, zero Zustand
export interface AuthSnapshot {
  userId: string | null;
  role: "guest" | "member" | "admin";
}

export interface AuthStorePort {
  getSnapshot: () => AuthSnapshot;
  getInitialSnapshot: () => AuthSnapshot;
  subscribe: (listener: () => void) => () => void;
  signIn: (userId: string, role: AuthSnapshot["role"]) => void;
  signOut: () => void;
}
```

### Example 2: Zustand Adapter Implementing `AuthStorePort` (`state/zustandAuthPort.ts`)

```ts
// state/zustandAuthPort.ts
import { createStore } from "zustand/vanilla";
import type { AuthSnapshot, AuthStorePort } from "../domain/authPort";

export function createZustandAuthPort(
  initial: AuthSnapshot = { userId: null, role: "guest" }
): AuthStorePort {
  const store = createStore<AuthSnapshot>()(() => initial);

  return {
    getSnapshot: store.getState,
    getInitialSnapshot: store.getInitialState,
    subscribe: store.subscribe,
    signIn: (userId, role) => store.setState({ userId, role }),
    signOut: () => store.setState({ userId: null, role: "guest" }),
  };
}
```

### Example 3: React 19 Port Context + `model/` View-Model + Pure `ui/`

```tsx
// model/authPortContext.tsx
import { createContext, use, useSyncExternalStore, type ReactNode } from "react";
import type { AuthSnapshot, AuthStorePort } from "../domain/authPort";

const AuthPortContext = createContext<AuthStorePort | null>(null);

export function AuthPortProvider({
  port,
  children,
}: {
  port: AuthStorePort;
  children: ReactNode;
}) {
  return <AuthPortContext value={port}>{children}</AuthPortContext>;
}

export function useAuthPort(): AuthStorePort {
  const port = use(AuthPortContext);
  if (!port) throw new Error("useAuthPort must be used within <AuthPortProvider>");
  return port;
}

export function useAuthSelector<T>(selector: (snap: AuthSnapshot) => T): T {
  const port = useAuthPort();
  return useSyncExternalStore(
    port.subscribe,
    () => selector(port.getSnapshot()),
    () => selector(port.getInitialSnapshot())
  );
}
```

```ts
// model/useAccountBadgeViewModel.ts — Depends ONLY on AuthStorePort, NOT Zustand!
import { useAuthPort, useAuthSelector } from "./authPortContext";

export function useAccountBadgeViewModel() {
  const port = useAuthPort();
  const userId = useAuthSelector((s) => s.userId);
  const role = useAuthSelector((s) => s.role);

  return {
    label: userId ? `${userId} (${role})` : "Sign in",
    isSignedIn: userId !== null,
    onSignOut: port.signOut,
  };
}
```

```tsx
// ui/AccountBadge.tsx — UI ONLY: zero ports, zero Context, zero Zustand
interface AccountBadgeProps {
  label: string;
  isSignedIn: boolean;
  onSignOut: () => void;
}

export function AccountBadge({ label, isSignedIn, onSignOut }: AccountBadgeProps) {
  return (
    <div>
      <span>{label}</span>
      {isSignedIn && (
        <button type="button" onClick={onSignOut}>
          Sign out
        </button>
      )}
    </div>
  );
}
```

### Example 4: Failure Mode — Leaking Zustand Types Into `domain/` or `model/`

```ts
// ✗ BAD: Putting Zustand's StoreApi<T> inside domain/authPort.ts
import type { StoreApi } from "zustand"; // Framework leak into domain/!
export type AuthStorePort = StoreApi<AuthSnapshot>;
```

```ts
// ✓ GOOD: domain/ defines its own minimal interface; state/ adapts Zustand to it
export interface AuthStorePort {
  getSnapshot: () => AuthSnapshot;
  getInitialSnapshot: () => AuthSnapshot;
  subscribe: (listener: () => void) => () => void;
  signOut: () => void;
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Importing `StoreApi` from `zustand` in `domain/` | Couples pure domain contracts to a specific state library. | Define `getSnapshot` + `subscribe` + `actions` in `domain/` with zero external imports. |
| Exposing `setState` on the public Port interface | Lets `model/` or `api/` write arbitrary partial state, bypassing invariants. | Expose only semantic domain actions (`signIn`, `signOut`), never raw `setState`. |
| Returning a new object from `useAuthSelector((s) => ({ ... }))` | Triggers infinite re-renders in `useSyncExternalStore` (no memoized snapshot). | Select primitive fields individually (`useAuthSelector((s) => s.userId)`) or memoize. |
| Passing `AuthStorePort` directly as a prop to `ui/` | Violates `ui/` boundary; `ui/` should never call `subscribe` or `getSnapshot`. | Call `useAuthSelector` in `model/` and pass plain strings/callbacks to `ui/`. |
| Creating a brand-new adapter inside render without `useState` | Resets state and re-subscribes on every parent render. | Instantiate the port once at app composition root or with `useState(() => createZustandAuthPort())`. |
| Over-abstracting trivial local UI state behind a Port | Unnecessary boilerplate for a single-component `isOpen` boolean. | Reserve Ports for cross-cutting/replaceable state (auth, feature flags, telemetry, cart). |

---

## 5. React Internals: Beneath the Abstraction

Notice how `AuthStorePort` mirrors the exact 3-argument contract of React's `useSyncExternalStore(subscribe, getSnapshot, getServerSnapshot)`:
- Whether the backing implementation is Zustand's `createStore`, a `Map` + `Set<() => void>` in a Vitest fake, or `BroadcastChannel` + `localStorage`, React's fiber scheduler treats them identically.
- During concurrent rendering, `useSyncExternalStore` detects tearing if `getSnapshot()` changes between render and commit and automatically forces a synchronous re-render to keep the UI consistent.

---

## 6. Performance, Bundling & React Compiler

- **Zero Runtime Cost for Interfaces**: TypeScript interfaces vanish at compile time.
- **Swap Without Rewriting `model/` or `ui/`**: Replacing Zustand with another external store only requires writing a new ~20-line adapter in `state/`.
- **Selector Granularity**: Keep selectors in `useAuthSelector` returning primitives (`string | null`, `boolean`) so `Object.is` prevents unnecessary re-renders.

---

## 7. Accessibility (a11y) & Usability

- When `port.signOut()` transitions `isSignedIn` from `true` to `false`, `ui/AccountBadge` unmounts the "Sign out" button. Ensure the parent header in `ui/` moves focus to the "Sign in" trigger or announces the status change via an `aria-live="polite"` region so keyboard users don't lose focus.

---

## 8. Testing & Verification Patterns

```ts
// test/fakeAuthPort.ts — Zero Zustand, zero React!
import type { AuthSnapshot, AuthStorePort } from "../domain/authPort";

export function createFakeAuthPort(
  initial: AuthSnapshot = { userId: null, role: "guest" }
): AuthStorePort {
  let state = initial;
  const listeners = new Set<() => void>();
  const notify = () => listeners.forEach((l) => l());

  return {
    getSnapshot: () => state,
    getInitialSnapshot: () => initial,
    subscribe: (listener) => {
      listeners.add(listener);
      return () => listeners.delete(listener);
    },
    signIn: (userId, role) => {
      state = { userId, role };
      notify();
    },
    signOut: () => {
      state = { userId: null, role: "guest" };
      notify();
    },
  };
}
```

```tsx
// model/useAccountBadgeViewModel.test.tsx
import { renderHook, act } from "@testing-library/react";
import { describe, it, expect } from "vitest";
import type { ReactNode } from "react";
import { AuthPortProvider } from "./authPortContext";
import { useAccountBadgeViewModel } from "./useAccountBadgeViewModel";
import { createFakeAuthPort } from "../test/fakeAuthPort";

describe("useAccountBadgeViewModel with FakeAuthPort", () => {
  it("renders signed-in label and signs out via port", () => {
    const fakePort = createFakeAuthPort({ userId: "ada", role: "admin" });
    const wrapper = ({ children }: { children: ReactNode }) => (
      <AuthPortProvider port={fakePort}>{children}</AuthPortProvider>
    );

    const { result } = renderHook(() => useAccountBadgeViewModel(), { wrapper });
    expect(result.current.label).toBe("ada (admin)");

    act(() => result.current.onSignOut());
    expect(result.current.isSignedIn).toBe(false);
    expect(result.current.label).toBe("Sign in");
  });
});
```

```text
Output:
 ✓ model/useAccountBadgeViewModel.test.tsx (1 test) 6ms
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React / Zustand Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Required `use-sync-external-store/shim` for external store ports. | Upgrade to React 18+ to use native `useSyncExternalStore`. |
| **React 18** | Native `useSyncExternalStore` enabled framework-agnostic store ports. | Pair with `<Context.Provider value={port}>`. |
| **React 19.3 + Zustand v5.1** | `<AuthPortContext value={port}>` + `use(AuthPortContext)` + `getInitialSnapshot()`. | Drop `.Provider`, use `use()`, and include `getInitialSnapshot` for SSR safety. |

---

## 10. Security & Hardening

- **Narrow Capabilities (Least Privilege)**: Expose only the exact actions a feature needs (e.g., a read-only `AuthReaderPort` with only `getSnapshot` and `subscribe` for analytics/UI features that should never mutate auth state).
- **No Raw `setState` Escape Hatch**: Keeping `setState` private inside `state/zustandAuthPort.ts` prevents accidental or malicious state corruption from `model/` or `api/`.

---

## 11. Real-World Case Study

A fintech platform needed to share an `AuthStorePort` across a React 19 web app, a legacy micro-frontend, and a Vitest suite. By defining `AuthStorePort` in `domain/`, adapting Zustand v5 in `state/zustandAuthPort.ts`, and injecting it via `<AuthPortProvider>`, the team tested 100% of `model/` view-models with `createFakeAuthPort()` in <50ms—and later added an OAuth token-refresh wrapper around the port without touching a single `model/` or `ui/` file.

---

## 12. Interview Q&A

<details>
<summary>1. What is Dependency Inversion (DIP) for Zustand stores?</summary>

Instead of `model/` importing a concrete Zustand store directly, `model/` depends on an abstract TypeScript interface (e.g., `AuthStorePort`) defined in `domain/`, and `state/` provides the Zustand implementation at the composition root.

</details>

<details>
<summary>2. Why shouldn't `AuthStorePort` expose Zustand's `setState` method?</summary>

Exposing `setState` leaks Zustand's API and lets consumers bypass domain invariants. Expose explicit semantic actions (`signIn`, `signOut`) instead.

</details>

<details>
<summary>3. How does `model/` subscribe to a Port without importing `zustand`?</summary>

Using React's built-in `useSyncExternalStore(port.subscribe, () => selector(port.getSnapshot()), () => selector(port.getInitialSnapshot()))`.

</details>

<details>
<summary>4. When is putting a store behind an interface worth the extra file?</summary>

When the store is cross-cutting (auth, feature flags, notifications), needs to be swapped/mocked in `model/` tests, or sits at a package boundary in a monorepo. Skip it for simple local UI stores.

</details>

<details>
<summary>5. How does `createFakeAuthPort()` make `model/` tests faster and cleaner?</summary>

It's a ~15-line plain JS object with a `Set<() => void>` of listeners—no Zustand middleware, no `localStorage`, and each test gets a fresh isolated instance.

</details>

<details>
<summary>6. Can an `api/` HTTP client also consume `AuthStorePort`?</summary>

Yes! `createHttpClient(authPort)` can read `authPort.getSnapshot()` in request headers and call `authPort.signOut()` on `401`, keeping `api/` decoupled from Zustand too.

</details>

<details>
<summary>7. Why include `getInitialSnapshot()` on the Port interface?</summary>

React's `useSyncExternalStore` takes a third `getServerSnapshot` argument for SSR and hydration. Including `getInitialSnapshot()` guarantees consistent server/client hydration.

</details>

<details>
<summary>8. How do you enforce that `ui/` never imports `AuthStorePort` or `useAuthPort`?</summary>

With ESLint `no-restricted-imports` and `dependency-cruiser` rules blocking `**/ui/**` from importing `**/domain/**`, `**/model/**`, `**/state/**`, or `zustand`.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Define a `FeatureFlagPort` Interface in `domain/`</summary>

Write a `FeatureFlagPort` interface with `getSnapshot(): Record<string, boolean>`, `getInitialSnapshot()`, `subscribe`, and `isEnabled(flag: string): boolean`.

**Solution:**
```ts
// domain/featureFlagPort.ts
export interface FeatureFlagPort {
  getSnapshot: () => Record<string, boolean>;
  getInitialSnapshot: () => Record<string, boolean>;
  subscribe: (listener: () => void) => () => void;
  isEnabled: (flag: string) => boolean;
}
```

</details>

<details>
<summary>Exercise 2 (Easy): Implement `createZustandFlagPort` in `state/`</summary>

Adapt a Zustand `createStore` to `FeatureFlagPort`.

**Solution:**
```ts
// state/zustandFlagPort.ts
import { createStore } from "zustand/vanilla";
import type { FeatureFlagPort } from "../domain/featureFlagPort";

export function createZustandFlagPort(initial: Record<string, boolean>): FeatureFlagPort {
  const store = createStore<Record<string, boolean>>()(() => initial);
  return {
    getSnapshot: store.getState,
    getInitialSnapshot: store.getInitialState,
    subscribe: store.subscribe,
    isEnabled: (flag) => Boolean(store.getState()[flag]),
  };
}
```

</details>

<details>
<summary>Exercise 3 (Medium): Build a Read-Only `AuthReaderPort` for Analytics</summary>

Use TypeScript `Omit<AuthStorePort, "signIn" | "signOut">` (or a narrower interface) so an analytics service can read/subscribe to auth state without mutating it.

**Solution:**
```ts
// domain/authReaderPort.ts
import type { AuthStorePort } from "./authPort";

export type AuthReaderPort = Pick<
  AuthStorePort,
  "getSnapshot" | "getInitialSnapshot" | "subscribe"
>;
```

</details>

<details>
<summary>Exercise 4 (Medium): Write a `useFeatureFlag(flag)` Hook Using `useSyncExternalStore`</summary>

Consume `FeatureFlagPort` in `model/` without importing `zustand`.

**Solution:**
```ts
// model/useFeatureFlag.ts
import { useSyncExternalStore } from "react";
import type { FeatureFlagPort } from "../domain/featureFlagPort";

export function useFeatureFlag(port: FeatureFlagPort, flag: string): boolean {
  return useSyncExternalStore(
    port.subscribe,
    () => Boolean(port.getSnapshot()[flag]),
    () => Boolean(port.getInitialSnapshot()[flag])
  );
}
```

</details>

<details>
<summary>Exercise 5 (Hard): Write a Contract Test Suite Shared by Both Zustand and Fake Ports</summary>

Write a `runAuthPortContractTests(createPort)` function in Vitest and run it against both `createZustandAuthPort` and `createFakeAuthPort`.

**Solution:**
```ts
// state/authPortContract.test.ts
import { describe, it, expect, vi } from "vitest";
import type { AuthStorePort } from "../domain/authPort";
import { createZustandAuthPort } from "./zustandAuthPort";
import { createFakeAuthPort } from "../test/fakeAuthPort";

function runAuthPortContract(name: string, factory: () => AuthStorePort) {
  describe(`AuthStorePort contract: ${name}`, () => {
    it("notifies subscribers on signIn and signOut", () => {
      const port = factory();
      const listener = vi.fn();
      const unsub = port.subscribe(listener);

      port.signIn("u1", "member");
      expect(port.getSnapshot().userId).toBe("u1");
      expect(listener).toHaveBeenCalledTimes(1);

      port.signOut();
      expect(port.getSnapshot().userId).toBeNull();
      expect(listener).toHaveBeenCalledTimes(2);
      unsub();
    });
  });
}

runAuthPortContract("Zustand adapter", () => createZustandAuthPort());
runAuthPortContract("Fake in-memory", () => createFakeAuthPort());
```

</details>

<details>
<summary>Exercise 6 (Hard): Inject `AuthStorePort` Into an `api/httpClient.ts` Wrapper</summary>

Create `createAuthorizedFetch(authPort, fetchImpl)` that attaches `X-User-Id` from `authPort.getSnapshot()` and calls `authPort.signOut()` on HTTP 401.

**Solution:**
```ts
// api/httpClient.ts
import type { AuthStorePort } from "../domain/authPort";

export function createAuthorizedFetch(authPort: AuthStorePort, fetchImpl = fetch) {
  return async (url: string, init?: RequestInit): Promise<Response> => {
    const { userId } = authPort.getSnapshot();
    const headers = new Headers(init?.headers);
    if (userId) headers.set("X-User-Id", userId);

    const res = await fetchImpl(url, { ...init, headers });
    if (res.status === 401) {
      authPort.signOut();
    }
    return res;
  };
}
```

</details>

---

**Navigation:** [← Previous: Persistence, Migration, and a Storage Interface](./18-persistence-migration-and-a-storage-interface.md) | [Module Index](./README.md) | [Next: Selector Pitfalls and Cross-Tab Sync →](./20-selector-pitfalls-and-cross-tab-sync.md)
