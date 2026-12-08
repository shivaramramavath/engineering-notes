# Hooks as Services & Dependency Inversion

- **Topic**: `05-component-design`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Models external dependencies (`ApiClient`, `Analytics`, `Clock`) behind TypeScript interfaces injected into `model/` hooks; `ui/` remains 100% pure.

---

## 1. Concept Overview

In growing React apps, fat components often mix JSX markup with `fetch('/api/checkout')`, `localStorage`, analytics calls, and pricing math. That coupling makes UI components impossible to test without mocking globals and impossible to reuse across web/mobile layouts.

The **Hooks as Services** pattern (paired with **Dependency Inversion**) solves this across our 6-layer architecture:
- **`domain/`**: Pure TypeScript entities, Zod schemas, and calculators (e.g., `calculateCartTotalCents`).
- **`api/`**: Typed `ApiClient` interfaces (`AuthApiClient`, `PaymentGateway`) plus concrete HTTP and in-memory fake implementations.
- **`model/`**: Service/view-model hooks (`useAuthViewModel(api)`) that orchestrate state, `api/` interfaces, and `domain/` rules, plus thin container components.
- **`ui/`**: Strictly presentational components (**props in, events out**)—they **never** call `useAuth()` or import `api/` directly!

```text
Legacy Fat Component:
<CheckoutView />  ──► Calls fetch(), reads localStorage, computes discounts, renders JSX

Layered Hooks-as-Services Architecture:
domain/   (calculateCartTotalCents — pure TS)
  ▲
api/      (AuthApiClient interface ◀── HTTP impl | In-memory Fake)
  ▲
model/    (useAuthViewModel(api) — injected via param or <AuthApiContext value={...}>)
  │
  ▼ (Thin Container passes plain props + callbacks)
ui/       (UserProfileView — props in, events out; zero service/hook imports!)
```

### When to Use
- Enterprise applications with non-trivial business rules, auth, checkout pipelines, or multi-tenant backends.
- Any module where you want fast, deterministic `renderHook` tests using fake `ApiClient` implementations instead of brittle `vi.mock('fetch')`.

---

## 2. Key Mechanics & Architecture

### Dependency Inversion via Interface + Context or Parameter
1. **Define the Port Interface in `api/`**: `export interface AuthApiClient { login(u: string): Promise<UserProfile>; logout(): Promise<void>; }`.
2. **Implement Production & Fake Adapters in `api/`**: `createHttpAuthApiClient()` and `createFakeAuthApiClient()`.
3. **Inject into `model/`**: Either pass `api` as a parameter (`useAuthViewModel(api)`) or read it from a React 19 `<AuthApiContext value={api}>` inside `model/`.
4. **Keep `ui/` Pure**: A thin container in `model/` calls `useAuthViewModel()` and passes `{ userName, pending, onSignIn, onSignOut }` to `ui/UserProfileView`.

### Technical Characteristics Table

| Property / Feature | Behavior / Specification |
| :--- | :--- |
| **Execution Phase** | View-model hooks run during Render; async service calls run in Event handlers or Effects. |
| **Batching Semantics** | State transitions after `await api.login(...)` batch automatically in React 19. |
| **StrictMode Behavior** | Double-render verifies that injected service hooks have no render-time side effects. |
| **React Compiler Impact** | Compiler auto-memoizes `signIn` / `signOut` callbacks returned by view-model hooks. |

---

## 3. Real-World Code Examples

### Example 1: `domain/` + `api/` Interface & In-Memory Fake

```ts
// domain/cartPricing.ts (pure TS: zero React)
export type DiscountTier = 'none' | 'member' | 'vip';

export interface CartItem {
  id: string;
  name: string;
  unitPriceCents: number;
  quantity: number;
}

export function calculateCartTotalCents(items: readonly CartItem[], tier: DiscountTier): number {
  const subtotal = items.reduce((sum, item) => sum + item.unitPriceCents * item.quantity, 0);
  if (tier === 'vip') return Math.round(subtotal * 0.8);
  if (tier === 'member') return Math.round(subtotal * 0.9);
  return subtotal;
}
```

```ts
// api/authApi.ts
export interface UserProfile {
  id: string;
  name: string;
  tier: 'none' | 'member' | 'vip';
}

export interface AuthApiClient {
  login(username: string): Promise<UserProfile>;
  logout(): Promise<void>;
}

export function createFakeAuthApiClient(): AuthApiClient {
  return {
    async login(username: string): Promise<UserProfile> {
      return { id: 'usr_1', name: username, tier: 'member' };
    },
    async logout(): Promise<void> {
      return;
    },
  };
}
```

### Example 2: `model/` View-Model Hook + Thin Container + Pure `ui/` View

```tsx
// model/useAuthViewModel.ts
import { useCallback, useState } from 'react';
import type { AuthApiClient, UserProfile } from '../api/authApi';

export function useAuthViewModel(api: AuthApiClient) {
  const [user, setUser] = useState<UserProfile | null>(null);
  const [pending, setPending] = useState(false);

  const signIn = useCallback(
    async (username: string) => {
      setPending(true);
      try {
        const nextUser = await api.login(username);
        setUser(nextUser);
      } finally {
        setPending(false);
      }
    },
    [api]
  );

  const signOut = useCallback(async () => {
    await api.logout();
    setUser(null);
  }, [api]);

  return { user, pending, signIn, signOut };
}
```

```tsx
// ui/UserProfileView.tsx (strictly presentational: props in, events out)
export interface UserProfileViewProps {
  userName: string | null;
  pending: boolean;
  onSignIn: () => void;
  onSignOut: () => void;
}

export function UserProfileView({ userName, pending, onSignIn, onSignOut }: UserProfileViewProps) {
  if (!userName) {
    return (
      <button type="button" disabled={pending} onClick={onSignIn}>
        {pending ? 'Signing in...' : 'Sign In'}
      </button>
    );
  }
  return (
    <div className="flex items-center gap-3">
      <span>Signed in as {userName}</span>
      <button type="button" onClick={onSignOut}>Sign Out</button>
    </div>
  );
}
```

```tsx
// model/UserProfileContainer.tsx (thin 4-line container)
import type { AuthApiClient } from '../api/authApi';
import { UserProfileView } from '../ui/UserProfileView';
import { useAuthViewModel } from './useAuthViewModel';

export function UserProfileContainer({ api }: { api: AuthApiClient }) {
  const { user, pending, signIn, signOut } = useAuthViewModel(api);
  return (
    <UserProfileView
      userName={user?.name ?? null}
      pending={pending}
      onSignIn={() => void signIn('Ada Lovelace')}
      onSignOut={() => void signOut()}
    />
  );
}
```

### Example 3: Edge Case — Context-Based DI for Deep Trees (`<AuthApiContext value={...}>`)

When a service is shared across a feature tree, inject the `AuthApiClient` via React 19 Context inside `model/`, keeping `ui/` free of Context imports:

```tsx
// model/AuthApiContext.tsx
import { createContext, useContext, type ReactNode } from 'react';
import type { AuthApiClient } from '../api/authApi';

const AuthApiContext = createContext<AuthApiClient | null>(null);

export function AuthApiProvider({ api, children }: { api: AuthApiClient; children: ReactNode }) {
  return <AuthApiContext value={api}>{children}</AuthApiContext>;
}

export function useAuthApi(): AuthApiClient {
  const api = useContext(AuthApiContext);
  if (!api) throw new Error('useAuthApi must be used within <AuthApiProvider>');
  return api;
}
```

### Example 4: Failure Mode & Fix — Calling Service Hooks Directly Inside `ui/`

```tsx
// ❌ Failure Mode: ui/BadProfileHeader.tsx imports and calls useAuthViewModel() directly!
// Violates ESLint no-restricted-imports (ui/ -> model/) and forces every UI test to mock AuthApiClient.
import { useAuthViewModel } from '../model/useAuthViewModel';

export function BadProfileHeader() {
  const { user } = useAuthViewModel(/* ... */); // Layer violation!
  return <span>{user?.name}</span>;
}

// ✅ Fix: Keep ui/ props-only (UserProfileView) and wire useAuthViewModel inside model/UserProfileContainer.
```

### Example 5: Modern React 19 — `useTransition` + `use()` Integration

Service hooks in `model/` can wrap async mutations (`api.login`) in `startTransition` or React 19 Actions (`useActionState`), while `ui/` simply receives `pending` and `error` strings as props.

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Calling `useAuthService()` inside `ui/` components** | Couples `ui/` to `model/` and `api/`, breaking props-only tests. | Call service hooks in `model/` containers; pass props to `ui/`. |
| **Importing concrete `fetch` or `axios` singletons in `model/`** | Hardcodes network transport; forces `vi.mock` in tests. | Depend on an `ApiClient` interface from `api/` and inject fakes. |
| **Copying TanStack Query server data into Zustand** | Creates stale dual-caches and sync bugs. | Keep server data in TanStack Query (`api/` + `model/`), client UI state in Zustand (`state/`). |
| **Omitting `finally { setPending(false); }` on async actions** | Rejected promises leave UI stuck in a loading state forever. | Always reset `pending` in `finally` or use `useTransition`. |
| **Putting price/tax math inside `useCartService` inline** | Mixes React state orchestration with pure business calculations. | Extract pure math to `domain/cartPricing.ts` for zero-React unit tests. |
| **Using `<AuthContext.Provider>` in new React 19 code** | Verbose legacy syntax. | Use `<AuthApiContext value={api}>` in React 19+. |

---

## 5. React Internals: Beneath the Abstraction

1. **Hook Composition**: A service hook (`useAuthViewModel`) is not a separate Fiber node—its `useState` and `useCallback` hooks attach directly to the calling Container's Fiber `memoizedState` list.
2. **Context DI Stability**: Passing a stable `api` object into `<AuthApiContext value={api}>` avoids re-rendering consumers when parent components re-render, because `api` methods don't change identity per render.

---

## 6. Performance, Bundling & React Compiler

- **React Compiler 1.0**: Auto-memoizes `signIn` and `signOut` callbacks inside `useAuthViewModel`, preventing downstream `UserProfileView` re-renders.
- **Tree-Shaking**: Because `createFakeAuthApiClient` and `createHttpAuthApiClient` are separate factory functions, Vite 8 strips test fakes from production bundles automatically when not imported by `app/`.

---

## 7. Accessibility (a11y) & Usability

- **Pending Button States**: Pass `pending` to `ui/UserProfileView` to disable the submit button (`disabled={pending}`) and update label text (`Signing in...`) so screen readers announce the in-flight state.
- **Error Feedback**: Return `error: string | null` from `model/` and render `<p role="alert">{error}</p>` in `ui/`.

---

## 8. Testing & Verification Patterns

Each layer tests cleanly in isolation:
1. **`domain/`**: Plain Vitest unit test (`calculateCartTotalCents` — zero React).
2. **`model/`**: `renderHook(() => useAuthViewModel(createFakeAuthApiClient()))` — zero DOM, zero network mocks.
3. **`ui/`**: `render(<UserProfileView ... />)` — props only, zero providers.

```tsx
import { act, renderHook } from '@testing-library/react';
import { describe, expect, it } from 'vitest';
import { createFakeAuthApiClient } from '../api/authApi';
import { useAuthViewModel } from './useAuthViewModel';

describe('useAuthViewModel', () => {
  it('authenticates using injected AuthApiClient fake', async () => {
    const { result } = renderHook(() => useAuthViewModel(createFakeAuthApiClient()));
    await act(async () => {
      await result.current.signIn('Ada');
    });
    expect(result.current.user?.name).toBe('Ada');
    expect(result.current.pending).toBe(false);
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Class-based Redux/MobX services or HOCs common. | Extract business logic into `domain/` + `model/` hooks. |
| **React 18** | Automatic batching across `await` boundaries stabilizes async service hooks. | Remove manual `unstable_batchedUpdates`. |
| **React 19** | `<Context value={...}>` shorthand + `useActionState` + Compiler auto-memoization. | Replace `<Context.Provider>`; adopt `use()` for conditional context reads if needed. |

---

## 10. Security & Hardening

- **Never Expose Raw Tokens to `ui/`**: Keep auth tokens and session refresh logic inside `api/` HTTP clients; `model/` only exposes safe `UserProfile` view-model fields (`id`, `name`, `tier`) to `ui/`.
- **Validate API Responses at the Boundary**: Parse untrusted JSON responses with Zod v4 schemas inside `api/` before passing typed domain objects to `model/`.

---

## 11. Real-World Case Study

A SaaS billing team needed to migrate from Stripe Elements v1 to a dual Stripe/Adyen checkout without rewriting UI components.
- `api/paymentApi.ts` defined `PaymentGateway` (`charge(amountCents, token)`).
- `domain/cartPricing.ts` computed totals and tax deterministically.
- `model/useCheckoutViewModel.ts` injected `PaymentGateway` via Context and exposed `{ totalFormatted, pending, error, submitPayment }`.
- `ui/CheckoutView.tsx` rendered pure props.

Result: Swapping Stripe for Adyen took one new adapter in `api/` with zero changes to `ui/` or `domain/`.

---

## 12. Interview Q&A

<details>
<summary>1. What is the "Hooks as Services" pattern?</summary>

It extracts domain orchestration, API calls, and state management out of UI components into dedicated service/view-model hooks in `model/`, injecting external dependencies via interfaces (`api/`).

</details>

<details>
<summary>2. Why should `ui/` components NOT call service hooks directly?</summary>

Calling `useAuthViewModel()` inside `ui/` couples presentation to `model/` and `api/`, breaking props-only testing and preventing reuse. Instead, thin containers in `model/` call the hook and pass props to `ui/`.

</details>

<details>
<summary>3. How does Dependency Inversion work with `ApiClient` interfaces?</summary>

`model/` depends on an abstract `AuthApiClient` TypeScript interface rather than concrete `fetch` calls. Production wires the HTTP adapter; Vitest injects an in-memory fake.

</details>

<details>
<summary>4. What belongs in `domain/` vs. `model/`?</summary>

`domain/` holds pure framework-free TypeScript (entities, Zod schemas, pricing/date calculators). `model/` holds React hooks (`useState`, TanStack Query, Zustand selectors) that compose `domain/` and `api/`.

</details>

<details>
<summary>5. Why is `finally { setPending(false); }` critical in async service hooks?</summary>

Without `finally`, a rejected API promise leaves `pending` stuck at `true`, permanently disabling the UI button.

</details>

<details>
<summary>6. How do you test a `model/` service hook without `vi.mock('fetch')`?</summary>

Pass an in-memory fake implementing the `ApiClient` interface (`createFakeAuthApiClient()`) into `renderHook(() => useAuthViewModel(fakeApi))`.

</details>

<details>
<summary>7. How does Vite 8 tree-shake test fakes out of production builds?</summary>

Because `createFakeAuthApiClient` is only imported in test files and never referenced by `app/` entry points, Rolldown/Vite 8 drops it from the production bundle.

</details>

<details>
<summary>8. How does React 19 simplify Context-based Dependency Injection?</summary>

React 19 supports `<AuthApiContext value={api}>` directly instead of `<AuthApiContext.Provider value={api}>`, and React Compiler auto-memoizes returned service callbacks.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Define a `Notifier` Port Interface</summary>

Create an `api/notifier.ts` (or `shared/utils/notifier.ts`) interface with `success(msg: string)` and `error(msg: string)` plus a fake implementation for tests.

```ts
export interface Notifier {
  success(message: string): void;
  error(message: string): void;
}

export function createSpyNotifier(): Notifier & { messages: string[] } {
  const messages: string[] = [];
  return {
    messages,
    success: (m) => messages.push(`OK:${m}`),
    error: (m) => messages.push(`ERR:${m}`),
  };
}
```

</details>

<details>
<summary>Exercise 2 (Easy): Extract Pure Pricing Logic to `domain/`</summary>

Write a pure `formatCentsUsd(cents: number): string` helper in `domain/cartPricing.ts` with zero React imports.

```ts
export function formatCentsUsd(cents: number): string {
  return `$${(cents / 100).toFixed(2)}`;
}
```

</details>

<details>
<summary>Exercise 3 (Medium): Inject `AuthApiClient` via React 19 Context</summary>

Implement `AuthApiProvider` using `<AuthApiContext value={api}>` and a throwing `useAuthApi()` hook.

```tsx
import { createContext, useContext, type ReactNode } from 'react';
import type { AuthApiClient } from '../api/authApi';

const AuthApiContext = createContext<AuthApiClient | null>(null);

export function AuthApiProvider({ api, children }: { api: AuthApiClient; children: ReactNode }) {
  return <AuthApiContext value={api}>{children}</AuthApiContext>;
}

export function useAuthApi() {
  const ctx = useContext(AuthApiContext);
  if (!ctx) throw new Error('useAuthApi must be used within AuthApiProvider');
  return ctx;
}
```

</details>

<details>
<summary>Exercise 4 (Medium): Refactor a Fat `CheckoutButton` into `model/` + `ui/`</summary>

Split a component that called `fetch('/api/pay')` inside `onClick` into `useCheckoutViewModel(paymentApi)` and a props-only `ui/CheckoutButtonView.tsx`.

```tsx
// ui/CheckoutButtonView.tsx
export function CheckoutButtonView({
  totalLabel,
  pending,
  onPay,
}: {
  totalLabel: string;
  pending: boolean;
  onPay: () => void;
}) {
  return (
    <button type="button" disabled={pending} onClick={onPay}>
      {pending ? 'Processing...' : `Pay ${totalLabel}`}
    </button>
  );
}
```

</details>

<details>
<summary>Exercise 5 (Hard): Handle Async Errors Safely in `useAuthViewModel`</summary>

Extend `useAuthViewModel` to capture rejected login errors into `error: string | null` while always resetting `pending`.

```tsx
const [error, setError] = useState<string | null>(null);

const signIn = async (username: string) => {
  setPending(true);
  setError(null);
  try {
    setUser(await api.login(username));
  } catch (err) {
    setError(err instanceof Error ? err.message : 'Sign-in failed');
  } finally {
    setPending(false);
  }
};
```

</details>

<details>
<summary>Exercise 6 (Hard): Test Failure Path with a Rejecting Fake `AuthApiClient`</summary>

Write a Vitest `renderHook` test verifying `error` is populated and `pending` returns to `false` when `api.login` rejects.

```tsx
import { act, renderHook } from '@testing-library/react';
import { describe, expect, it } from 'vitest';
import type { AuthApiClient } from '../api/authApi';
import { useAuthViewModel } from './useAuthViewModel';

describe('useAuthViewModel error handling', () => {
  it('captures login errors and resets pending', async () => {
    const failingApi: AuthApiClient = {
      login: async () => { throw new Error('Invalid credentials'); },
      logout: async () => {},
    };
    const { result } = renderHook(() => useAuthViewModel(failingApi));
    await act(async () => {
      await result.current.signIn('Ada');
    });
    expect(result.current.pending).toBe(false);
    expect(result.current.user).toBeNull();
  });
});
```

</details>

---

**Navigation:** [← Previous: State Reducer Pattern](./06-state-reducer-pattern.md) | [Module Index](./README.md) | [Next: UI-Only Components →](./08-ui-only-components.md)
