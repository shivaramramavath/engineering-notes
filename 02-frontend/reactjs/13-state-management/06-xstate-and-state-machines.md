# State Machines & Statecharts with XState v5

- **Topic**: `13-state-management`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, XState v5
- **Bundle / compiler notes**: ~15 KB min+gzip (`xstate` + `@xstate/react`). React Compiler 1.0 auto-memoizes `ui/` and `model/` wrappers; XState's `useSelector(actorRef, selector)` handles fine-grained snapshot subscriptions.

---

## 1. Concept Overview

Most UI bugs in complex workflows (checkout, authentication, file uploaders, multi-step wizards) are not rendering errors—they are **impossible states**. Combining three booleans (`isLoading`, `isSuccess`, `isError`) creates $2^3 = 8$ combinations, allowing `{ isLoading: true, isError: true }`.

A **Finite State Machine (FSM)** mathematically forbids impossible states:
1. **Finite States**: The system is in **exactly one** active state at any time (`"idle"`, `"submitting"`, `"authenticated"`, `"error"`).
2. **Explicit Events**: Transitions occur only in response to typed events (`SUBMIT`, `RETRY`, `LOGOUT`).
3. **Guards**: Boolean conditions prevent invalid transitions at the machine boundary.
4. **Actor Model (XState v5)**: Machines run as autonomous actors that invoke async services (`fromPromise`) and cancel stale work automatically on state exit.

```mermaid
stateDiagram-v2
    [*] --> idle
    idle --> submitting : SUBMIT [hasCredentials]
    submitting --> authenticated : xstate.done.actor.login
    submitting --> error : xstate.error.actor.login
    error --> submitting : RETRY
    authenticated --> idle : LOGOUT
```

In our layered architecture:
- **`api/`**: Defines `AuthApiClient` interface + real/fake implementations.
- **`state/`**: Defines the XState v5 machine (`setup({...}).createMachine(...)`) with injected actors.
- **`model/`**: Runs `useMachine` or `useActorRef` + `useSelector` inside `useAuthViewModel`.
- **`ui/`**: Pure presentational components receiving `status`, `errorMessage`, and `onSubmit`—**never** importing `xstate` or `@xstate/react`.

---

## 2. Key Mechanics & Architecture

### `useReducer` vs XState v5

| Dimension | `useReducer` + Context | XState v5 |
| :--- | :--- | :--- |
| **State Modeling** | Implicit (you enforce valid combos manually) | Explicit finite states + hierarchical/parallel statecharts |
| **Side Effects / Cancellation** | Manual `AbortController` in `useEffect` / handlers | Built-in `invoke` actors auto-aborted on state exit |
| **Visualizability** | Code-only | Bidirectional statechart visualization (Stately Studio) |
| **Best For** | Carts, filters, medium workflows | Auth flows, checkout, media players, WebRTC, wizards |

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | `actorRef.send(event)` executes transitions synchronously; `@xstate/react` reads snapshots via `useSyncExternalStore` during **Render Phase**. |
| **Batching Semantics** | Multiple React state updates triggered by actor notifications batch in React 19; machine transitions themselves are atomic. |
| **StrictMode Behavior** | `useActorRef` / `useMachine` manages actor lifecycle across StrictMode mount/unmount/remount; ensure `fromPromise` actors honor `signal` for cleanup. |
| **React Compiler Impact** | Auto-memoizes `ui/` components; use `useSelector(actorRef, ...)` in `model/` to avoid re-rendering on unrelated `context` updates. |

---

## 3. Real-World Code Examples

### Example 1 (Basic): Type-Safe `setup()` Machine with `assign` in `state/`

XState v5 introduces `setup({ types, actions, guards, actors })` for full TypeScript inference without typegen scripts:

```ts
// features/toggle/state/toggleMachine.ts
import { assign, setup } from "xstate";

export const toggleMachine = setup({
  types: {
    context: {} as { count: number },
    events: {} as { type: "TOGGLE" } | { type: "RESET" },
  },
  actions: {
    incrementCount: assign({
      count: ({ context }) => context.count + 1,
    }),
    resetCount: assign({ count: 0 }),
  },
}).createMachine({
  id: "toggle",
  initial: "inactive",
  context: { count: 0 },
  states: {
    inactive: {
      on: {
        TOGGLE: { target: "active", actions: "incrementCount" },
      },
    },
    active: {
      on: {
        TOGGLE: { target: "inactive" },
        RESET: { target: "inactive", actions: "resetCount" },
      },
    },
  },
});
```

### Example 2 (Realistic): Layered Auth Machine (`api/` + `state/` + `model/` + `ui/`)

```ts
// features/auth/api/authClient.ts
export interface AuthApiClient {
  login: (input: { email: string; password: string }, signal: AbortSignal) => Promise<{ userId: string }>;
}
```

```ts
// features/auth/state/authMachine.ts
import { assign, fromPromise, setup } from "xstate";
import type { AuthApiClient } from "../api/authClient";

type LoginInput = { email: string; password: string };

export function createAuthMachine(authApi: AuthApiClient) {
  return setup({
    types: {
      context: {} as { userId: string | null; errorMessage: string | null },
      events: {} as
        | { type: "SUBMIT"; email: string; password: string }
        | { type: "LOGOUT" },
    },
    guards: {
      hasCredentials: ({ event }) =>
        event.type === "SUBMIT" && event.email.includes("@") && event.password.length >= 6,
    },
    actors: {
      loginActor: fromPromise(({ input, signal }: { input: LoginInput; signal: AbortSignal }) =>
        authApi.login(input, signal)
      ),
    },
  }).createMachine({
    id: "auth",
    initial: "idle",
    context: { userId: null, errorMessage: null },
    states: {
      idle: {
        on: {
          SUBMIT: { target: "submitting", guard: "hasCredentials" },
        },
      },
      submitting: {
        invoke: {
          src: "loginActor",
          input: ({ event }) =>
            event.type === "SUBMIT"
              ? { email: event.email, password: event.password }
              : { email: "", password: "" },
          onDone: {
            target: "authenticated",
            actions: assign({
              userId: ({ event }) => event.output.userId,
              errorMessage: null,
            }),
          },
          onError: {
            target: "error",
            actions: assign({
              errorMessage: ({ event }) =>
                event.error instanceof Error ? event.error.message : "Login failed",
            }),
          },
        },
      },
      authenticated: {
        on: {
          LOGOUT: {
            target: "idle",
            actions: assign({ userId: null, errorMessage: null }),
          },
        },
      },
      error: {
        on: {
          SUBMIT: { target: "submitting", guard: "hasCredentials" },
        },
      },
    },
  });
}
```

```ts
// features/auth/model/useAuthViewModel.ts
import { useMachine } from "@xstate/react";
import { useMemo } from "react";
import type { AuthApiClient } from "../api/authClient";
import { createAuthMachine } from "../state/authMachine";

export function useAuthViewModel(authApi: AuthApiClient) {
  const machine = useMemo(() => createAuthMachine(authApi), [authApi]);
  const [snapshot, send] = useMachine(machine);

  return {
    status: snapshot.value as "idle" | "submitting" | "authenticated" | "error",
    userId: snapshot.context.userId,
    errorMessage: snapshot.context.errorMessage,
    onSubmit: (email: string, password: string) => send({ type: "SUBMIT", email, password }),
    onLogout: () => send({ type: "LOGOUT" }),
  };
}
```

```tsx
// features/auth/ui/LoginStatusPanel.tsx — pure UI, zero XState imports
type LoginStatusPanelProps = {
  status: "idle" | "submitting" | "authenticated" | "error";
  userId: string | null;
  errorMessage: string | null;
  onLogout: () => void;
};

export function LoginStatusPanel({
  status,
  userId,
  errorMessage,
  onLogout,
}: LoginStatusPanelProps) {
  if (status === "authenticated") {
    return (
      <div>
        <p>Signed in as {userId}</p>
        <button type="button" onClick={onLogout}>Log out</button>
      </div>
    );
  }
  return (
    <div>
      {status === "submitting" && <p aria-live="polite">Signing in...</p>}
      {status === "error" && <p role="alert">{errorMessage}</p>}
    </div>
  );
}
```

### Example 3 (Edge Case & Failure Mode): Ignoring `assign()` vs Returning New Context

```ts
// FAILURE MODE: mutating context directly in an action does not update snapshot!
// actions: { badInc: ({ context }) => { context.count += 1; } }

// FIX: always wrap context updates in assign(...)
import { assign } from "xstate";
const goodInc = assign({ count: ({ context }) => context.count + 1 });
```

```text
Output:
- toggleMachine starts in "inactive" with context { count: 0 }
- send({ type: "TOGGLE" }) => state "active", context { count: 1 }
- send({ type: "SUBMIT" }) while in "submitting" => ignored (prevents double-submit race!)
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Calling `useMachine` / `useActorRef` inside `ui/`** | Couples presentational JSX to XState actor lifecycles. | Run `useMachine` in `model/use*ViewModel.ts` and pass plain `status` + callbacks to `ui/`. |
| **Ignoring `signal` in `fromPromise` actors** | Cancelled transitions still finish network requests in the background. | Pass `signal` from `fromPromise(({ input, signal }) => ...)` to `fetch` / `ApiClient`. |
| **Using XState for simple booleans or server lists** | Over-engineers trivial toggles or duplicates TanStack Query caching. | Reserve XState for multi-state workflows with guards, timers, or cancellation. |
| **Mutating `context` inside `actions` without `assign()`** | XState treats `context` as immutable; direct mutation breaks snapshots. | Always use `assign({ field: ({ context }) => ... })`. |
| **Hardcoding `fetch()` inside `state/authMachine.ts`** | Prevents injecting fake `ApiClient` adapters in unit tests. | Pass `AuthApiClient` into `createAuthMachine(authApi)` or `.provide({ actors })`. |
| **Reading `snapshot.value` via brittle string checks in `ui/`** | Leaks machine state-tree nesting into presentation components. | Map `snapshot.matches(...)` to clean UI props inside `model/`. |

---

## 5. React Internals: Beneath the Abstraction

`@xstate/react` v4/v5 bridges XState actors to React 19 via **`useSyncExternalStore`**:
1. `useActorRef(machine)` creates and starts an `Actor` instance (`createActor(machine).start()`), keeping it alive across StrictMode's simulated unmount/remount.
2. `useSelector(actorRef, selector)` subscribes to `actorRef.subscribe(...)` and feeds `() => selector(actorRef.getSnapshot())` to React's `useSyncExternalStore`.
3. When an actor exits a state with an active `invoke` (e.g., user cancels or navigates away), XState automatically invokes the `AbortController` `signal` passed to `fromPromise`, eliminating race conditions without manual `useEffect` cleanup.

---

## 6. Performance, Bundling & React Compiler

- **Prefer `useActorRef` + `useSelector` over `useMachine` in large views**: `useMachine` re-renders on *every* state or context change. `useActorRef` never re-renders the caller; `useSelector(actorRef, s => s.value)` re-renders only when the selected slice changes.
- **Bundle Size**: `xstate` + `@xstate/react` is ~15 KB min+gzip. Code-split heavy wizard routes with `React.lazy` so users only download the machine when entering the workflow.

---

## 7. Accessibility (a11y) & Usability

- **Single-Source Status Announcements**: Because finite states (`"idle" | "submitting" | "error" | "authenticated"`) are mutually exclusive, `ui/` can render `aria-busy={status === "submitting"}` and `role="alert"` on `"error"` without conflicting banners.
- **Preventing Double Submissions**: In `"submitting"`, ignoring `SUBMIT` events in the machine guarantees keyboard `Enter` mashing cannot trigger duplicate API calls.

---

## 8. Testing & Verification Patterns

Test XState machines **without React** using `createActor` + `waitFor` and a fake `AuthApiClient`:

```ts
// features/auth/state/authMachine.test.ts
import { describe, expect, it } from "vitest";
import { createActor, waitFor } from "xstate";
import type { AuthApiClient } from "../api/authClient";
import { createAuthMachine } from "./authMachine";

describe("authMachine", () => {
  it("transitions from idle -> submitting -> authenticated", async () => {
    const fakeApi: AuthApiClient = {
      login: async () => ({ userId: "usr_42" }),
    };

    const actor = createActor(createAuthMachine(fakeApi)).start();
    expect(actor.getSnapshot().value).toBe("idle");

    actor.send({ type: "SUBMIT", email: "dev@example.com", password: "secret" });
    expect(actor.getSnapshot().value).toBe("submitting");

    const done = await waitFor(actor, (s) => s.matches("authenticated"));
    expect(done.context.userId).toBe("usr_42");
  });
});
```

---

## 9. Version History & Migration (XState v4 → XState v5 / React 19)

| Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **XState v4** | `Machine` / `createMachine` with generic typegen; `interpret()`; `services` | Required TypeScript typegen CLI for complex `assign` inference. |
| **XState v5 (React 18–19)** | `setup({...}).createMachine(...)`; `createActor()`; `actors` replaces `services`; `fromPromise` | Replace `interpret(m)` with `createActor(m)`; replace `services` with `actors`; use `setup()` for native TS inference. |

---

## 10. Security & Hardening

- **Validate external events & persisted snapshots**: If restoring a machine snapshot (`actor.getPersistedSnapshot()`) from `sessionStorage`, validate `context` with Zod v4 before passing `{ snapshot }` to `createActor(machine, { snapshot })`.
- **Guard transitions server-side too**: Machine guards (`hasCredentials`, `isAdmin`) prevent invalid UI transitions, but never replace backend authorization checks.

---

## 11. Real-World Case Study

**Scenario**: A fintech KYC verification flow suffered from race conditions when users clicked "Back" while an ID-upload request was in flight, causing stale responses to overwrite the next step.

**Solution**:
1. Replaced 6 `useState` flags with an XState v5 machine in `state/kycMachine.ts`.
2. Injected `KycApiClient` via `fromPromise(({ input, signal }) => api.upload(input, signal))`.
3. Clicking "Back" transitions out of `uploading`, which automatically triggers `signal.abort()`, cancelling the in-flight HTTP request.
4. `model/useKycViewModel.ts` exposes `{ step, progress, error, onNext, onBack }` to pure `ui/` step components.

---

## 12. Interview Q&A

<details>
<summary>1. How do Finite State Machines eliminate "impossible states" in React?</summary>
Instead of independent booleans (`isLoading`, `isSuccess`, `isError`) that allow $2^n$ combinations, an FSM enforces that the system is in **one** explicit state at a time, and only transitions on declared events that pass guard conditions.
</details>

<details>
<summary>2. What is the difference between finite state and context in XState v5?</summary>
Finite `state` (`"idle"`, `"submitting"`, `"error"`) represents the qualitative mode of the workflow. `context` holds quantitative extended data (e.g., `retryCount`, `errorMessage`, `userId`).
</details>

<details>
<summary>3. Why did XState v5 introduce setup({...}).createMachine({...})?</summary>
`setup()` allows TypeScript to infer `context`, `events`, `actions`, `guards`, and `actors` types natively without code-generation tools, catching misspelled action names or invalid event payloads at compile time.
</details>

<details>
<summary>4. How does XState v5 handle async cancellation automatically?</summary>
When an async service is invoked via `invoke: { src: "myActor" }` using `fromPromise`, XState passes an `AbortSignal` (`signal`). If the machine transitions out of that state before the promise resolves, XState automatically aborts the signal and ignores stale results.
</details>

<details>
<summary>5. When should you prefer useActorRef + useSelector over useMachine?</summary>
`useMachine` re-renders the component on every state or context change. `useActorRef` creates the actor without subscribing, letting `model/` hooks use `useSelector(actorRef, s => s.context.progress)` so only components reading `progress` re-render.
</details>

<details>
<summary>6. How do you inject dependencies (like an ApiClient) into an XState v5 machine for testing?</summary>
Wrap `setup(...).createMachine(...)` in a factory function `createAuthMachine(apiClient)` or override actors at runtime with `machine.provide({ actors: { loginActor: fakeActor } })`.
</details>

<details>
<summary>7. Should you use XState for every piece of state in a React app?</summary>
No. XState is overkill for simple toggles (use `useState`), server data caching (use TanStack Query), or simple shared client state (use Zustand/Context). Reserve it for complex, event-driven workflows where invalid transitions cause bugs.
</details>

<details>
<summary>8. How do you keep XState out of your ui/ components?</summary>
Keep machines in `state/`, run `useMachine` / `useActorRef` + `useSelector` inside `model/use*ViewModel.ts`, and pass plain strings/booleans and event callbacks (`onSubmit`, `onRetry`) to `ui/` components.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Model a traffic light machine with setup()</summary>

Create `trafficMachine` cycling `green -> yellow -> red -> green` on `NEXT` event.

**Solution:**
```ts
import { setup } from "xstate";

export const trafficMachine = setup({
  types: { events: {} as { type: "NEXT" } },
}).createMachine({
  id: "traffic",
  initial: "green",
  states: {
    green: { on: { NEXT: "yellow" } },
    yellow: { on: { NEXT: "red" } },
    red: { on: { NEXT: "green" } },
  },
});
```

</details>

<details>
<summary>Exercise 2 (Easy): Add a guard preventing submission when retryCount >= 3</summary>

Add `guard: ({ context }) => context.retryCount < 3` on a `RETRY` transition.

**Solution:**
```ts
import { assign, setup } from "xstate";

export const retryMachine = setup({
  types: { context: {} as { retryCount: number }, events: {} as { type: "RETRY" } },
  guards: { canRetry: ({ context }) => context.retryCount < 3 },
}).createMachine({
  initial: "failed",
  context: { retryCount: 0 },
  states: {
    failed: {
      on: {
        RETRY: {
          guard: "canRetry",
          actions: assign({ retryCount: ({ context }) => context.retryCount + 1 }),
        },
      },
    },
  },
});
```

</details>

<details>
<summary>Exercise 3 (Medium): Test a guarded machine transition with createActor in Vitest</summary>

Verify that sending `RETRY` 4 times stops incrementing `retryCount` at 3.

**Solution:**
```ts
import { expect, it } from "vitest";
import { createActor } from "xstate";
import { retryMachine } from "./retryMachine";

it("caps retries at 3", () => {
  const actor = createActor(retryMachine).start();
  for (let i = 0; i < 4; i++) actor.send({ type: "RETRY" });
  expect(actor.getSnapshot().context.retryCount).toBe(3);
});
```

</details>

<details>
<summary>Exercise 4 (Medium): Refactor a boolean-flag component into model/ + pure ui/</summary>

Wrap `useActorRef` + `useSelector` in `model/useUploadViewModel.ts` and pass `{ status, onUpload }` to `ui/UploadButton.tsx`.

**Solution:**
```ts
// model/useUploadViewModel.ts
import { useActorRef, useSelector } from "@xstate/react";
import { uploadMachine } from "../state/uploadMachine";

export function useUploadViewModel() {
  const actorRef = useActorRef(uploadMachine);
  const status = useSelector(actorRef, (s) => s.value as "idle" | "uploading" | "done");
  return { status, onUpload: () => actorRef.send({ type: "START" }) };
}
```
```tsx
// ui/UploadButton.tsx
export function UploadButton({ status, onUpload }: { status: "idle" | "uploading" | "done"; onUpload: () => void }) {
  return (
    <button type="button" disabled={status === "uploading"} onClick={onUpload}>
      {status === "uploading" ? "Uploading..." : "Upload"}
    </button>
  );
}
```

</details>

<details>
<summary>Exercise 5 (Hard): Abort an in-flight fromPromise actor on CANCEL</summary>

Build a search machine that invokes `fromPromise` and aborts when `CANCEL` is sent.

**Solution:**
```ts
import { fromPromise, setup } from "xstate";

export const searchMachine = setup({
  types: { events: {} as { type: "SEARCH"; q: string } | { type: "CANCEL" } },
  actors: {
    fetchResults: fromPromise(async ({ input, signal }: { input: { q: string }; signal: AbortSignal }) => {
      const res = await fetch(`/api/search?q=${encodeURIComponent(input.q)}`, { signal });
      return res.json();
    }),
  },
}).createMachine({
  initial: "idle",
  states: {
    idle: { on: { SEARCH: "searching" } },
    searching: {
      invoke: {
        src: "fetchResults",
        input: ({ event }) => ({ q: event.type === "SEARCH" ? event.q : "" }),
        onDone: "idle",
        onError: "idle",
      },
      on: { CANCEL: "idle" }, // Exiting "searching" automatically aborts `signal`!
    },
  },
});
```

</details>

<details>
<summary>Exercise 6 (Hard): Override an actor in a test using machine.provide()</summary>

Use `authMachine.provide({ actors: { loginActor: ... } })` to test the error state without touching the network.

**Solution:**
```ts
import { expect, it } from "vitest";
import { createActor, fromPromise, waitFor } from "xstate";
import { createAuthMachine } from "./authMachine";

it("enters error state when loginActor rejects", async () => {
  const base = createAuthMachine({ login: async () => ({ userId: "1" }) });
  const failing = base.provide({
    actors: {
      loginActor: fromPromise(async () => {
        throw new Error("Invalid credentials");
      }),
    },
  });
  const actor = createActor(failing).start();
  actor.send({ type: "SUBMIT", email: "a@b.com", password: "wrongpw" });
  const snap = await waitFor(actor, (s) => s.matches("error"));
  expect(snap.context.errorMessage).toBe("Invalid credentials");
});
```

</details>

---

**Navigation:** [← Previous: 05 — Jotai & Atomic State](./05-jotai-atomic-state.md) | [Module Index](./README.md) | [Next: 07 — Signals vs React State →](./07-signals-vs-react-state.md)
