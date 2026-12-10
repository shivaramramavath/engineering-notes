# Micro-Frontends & Module Federation

- **Topic**: `16-advanced-react`
- **React version**: React 19.3 (strict singleton sharing across federated remotes)
- **Tested with**: React 19.3, Vite 8.4 (`@module-federation/vite` / Rspack `@module-federation/enhanced`), TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: `react` and `react-dom` MUST be configured with `singleton: true`; otherwise duplicate React copies break hook dispatchers with Error #321.

---

## 1. Concept Overview

As organizations scale to multiple autonomous frontend teams, a single monolithic SPA creates CI bottlenecks and deployment coupling. **Micro-Frontends** split the UI into independently built and deployed applications composed at runtime inside a **Host Shell**.

**Module Federation** (supported in Rspack, Webpack 5, and Vite via `@module-federation/vite`) lets a Host load exposed modules from a Remote's `remoteEntry.js` over HTTP at runtime while negotiating a **Shared Scope** so `react` and `react-dom` exist as a single instance in browser memory.

```mermaid
flowchart TD
    Host["Host Shell (Nav + Auth + Shared Scope: react@19.3 singleton)"]
    Host -->|lazy import + ErrorBoundary + Suspense| RemoteA["Remote: Billing (remoteEntry.js)"]
    Host -->|lazy import + ErrorBoundary + Suspense| RemoteB["Remote: Analytics (remoteEntry.js)"]
```

**Where it sits in the 6-layer architecture:** Put remote module loading and cross-MFE messaging behind interfaces (**`RemoteLoaderPort`**, **`EventBusPort`**) in `api/` or `shared/`. Federated `model/` containers wrap remote components in `<ErrorBoundary>` + `<Suspense>`, while `ui/` fallback views stay strictly presentational.

---

## 2. Key Mechanics & Architecture

1. **Remote (Producer)**: Exposes specific entrypoints (`exposes: { "./CheckoutWidget": "./src/CheckoutContainer.tsx" }`) and emits `remoteEntry.js`.
2. **Host (Consumer)**: Declares `remotes` (static URLs or runtime-registered URLs) and loads them via `lazy(() => import("billing/CheckoutWidget"))`.
3. **Shared Scope Negotiation**: Both Host and Remotes register `react` and `react-dom` with `singleton: true, requiredVersion: "^19.0.0"` so only one React runtime executes.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Remote manifest fetched asynchronously during **render (`lazy` Suspense)**; shared scope negotiated before module evaluation |
| **Batching Semantics** | Because `react` is a singleton, Host and Remotes share the same Fiber work loop and automatic batching |
| **StrictMode Behavior** | Host's `<StrictMode>` wraps mounted Remote subtrees in development |
| **React Compiler Impact** | Each Remote is compiled independently with React Compiler 1.0 at build time; `_c()` slots work seamlessly across the shared React 19.3 runtime |

---

## 3. Real-World Code Examples

### 3.1 Basic: Remote & Host Configuration (Vite / Rspack Module Federation)

```ts
// remote-billing/module-federation.config.ts
export const remoteConfig = {
  name: "remoteBilling",
  filename: "remoteEntry.js",
  exposes: {
    "./CheckoutWidget": "./src/features/checkout/model/CheckoutContainer.tsx",
  },
  shared: {
    react: { singleton: true, requiredVersion: "^19.0.0" },
    "react-dom": { singleton: true, requiredVersion: "^19.0.0" },
  },
};
```

### 3.2 Realistic: Resilient Remote Boundary (`api/` port + `ui/` fallback + `model/` container)

```ts
// features/billing-embed/api/remotePort.ts — replaceable remote loader port
import type { ComponentType } from "react";

export interface RemoteLoaderPort<P> {
  load: () => Promise<{ default: ComponentType<P> }>;
}
```

```tsx
// features/billing-embed/ui/RemoteErrorView.tsx — pure UI fallback
export interface RemoteErrorViewProps {
  serviceName: string;
  onRetry: () => void;
}

export function RemoteErrorView({ serviceName, onRetry }: RemoteErrorViewProps) {
  return (
    <div role="alert" className="rounded border border-amber-300 bg-amber-50 p-4">
      <p className="font-semibold">{serviceName} is temporarily unavailable.</p>
      <button type="button" onClick={onRetry} className="mt-2 rounded bg-amber-700 px-3 py-1 text-white">
        Retry
      </button>
    </div>
  );
}
```

```tsx
// features/billing-embed/model/FederatedWidgetSlot.tsx — thin container
import { lazy, Suspense, useMemo, type ComponentType } from "react";
import { ErrorBoundary } from "react-error-boundary";
import type { RemoteLoaderPort } from "../api/remotePort";
import { RemoteErrorView } from "../ui/RemoteErrorView";

export function FederatedWidgetSlot<P extends object>({
  loader,
  widgetProps,
  serviceName,
}: {
  loader: RemoteLoaderPort<P>;
  widgetProps: P;
  serviceName: string;
}) {
  const RemoteComponent = useMemo(
    () => lazy(() => loader.load()) as ComponentType<P>,
    [loader]
  );

  return (
    <ErrorBoundary fallbackRender={({ resetErrorBoundary }) => (
      <RemoteErrorView serviceName={serviceName} onRetry={resetErrorBoundary} />
    )}>
      <Suspense fallback={<div aria-busy="true">Loading {serviceName}...</div>}>
        <RemoteComponent {...widgetProps} />
      </Suspense>
    </ErrorBoundary>
  );
}
```

### 3.3 Edge Case: Cross-MFE Messaging Behind an `EventBusPort` Interface

```ts
// shared/mfe/eventBusPort.ts — decouples Host & Remotes without shared Zustand stores
export interface CheckoutCompletedPayload {
  readonly orderId: string;
  readonly totalCents: number;
}

export interface MfeEventBusPort {
  emitCheckoutCompleted: (payload: CheckoutCompletedPayload) => void;
  onCheckoutCompleted: (handler: (payload: CheckoutCompletedPayload) => void) => () => void;
}

export const browserMfeEventBus: MfeEventBusPort = {
  emitCheckoutCompleted(payload) {
    window.dispatchEvent(new CustomEvent("mfe:checkout_completed", { detail: payload }));
  },
  onCheckoutCompleted(handler) {
    const listener = (e: Event) => handler((e as CustomEvent<CheckoutCompletedPayload>).detail);
    window.addEventListener("mfe:checkout_completed", listener);
    return () => window.removeEventListener("mfe:checkout_completed", listener);
  },
};
```

### 3.4 Failure Mode & Fix: Missing `singleton: true` on `react`

```text
Output (Browser Console when Host & Remote bundle separate React copies):
Error: Invalid hook call. Hooks can only be called inside of the body of a function component.
This could happen for one of the following reasons:
1. You might have mismatching versions of React and the renderer (such as React DOM)
2. You might have breaking changes in the Rules of Hooks
3. You might have more than one copy of React in the same app
```

**Fix:** Always set `singleton: true` and `requiredVersion: "^19.0.0"` on `react`, `react-dom`, and shared Context providers (like `@tanstack/react-query`) in every Host and Remote config.

### 3.5 Modern React 19: Module Federation 2.0 (`@module-federation/enhanced`) + Type Hints

Module Federation 2.0 generates `.d.ts` type definitions automatically for exposed remote modules across builds, eliminating manual `declare module "remoteBilling/*"` drift.

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Omitting `singleton: true` for `react` / `react-dom`** | Loads two React runtimes, causing fatal hook dispatcher Error #321 | Enforce `singleton: true` + aligned `requiredVersion` |
| **Sharing a giant Redux/Zustand store across MFEs** | Couples team deployments and recreates a distributed monolith | Communicate via URL params, `MfeEventBusPort`, or minimal shared auth port |
| **Importing a remote synchronously at top level** | Evaluates remote before shared scope negotiates | Always use `lazy(() => import(...))` |
| **Omitting `<ErrorBoundary>` around remote slots** | A 404 or 500 on `remoteEntry.js` crashes the entire Host shell | Wrap every remote boundary in `<ErrorBoundary>` + `<Suspense>` |
| **Unscoped global CSS across Host & Remotes** | Remote A's `.btn` or Tailwind reset overrides Host styles | Use CSS `@scope`, CSS Modules, or Tailwind prefixing per remote |
| **Calling `window.dispatchEvent` directly inside `ui/`** | Couples presentational components to browser MFE transport | Inject `MfeEventBusPort` into `model/` and pass plain callbacks to `ui/` |

---

## 5. React Internals: Beneath the Abstraction

At runtime, Module Federation initializes a shared scope object (`__webpack_share_scopes__.default` / `__FEDERATION__`). When the Host loads `remoteEntry.js`, the Remote registers its exposed factory map and shared dependency semvers. When a Remote calls `import { useState } from "react"`, the federation runtime intercepts the import, checks the shared scope, and returns the Host's already-loaded React 19.3 module instance—ensuring `ReactSharedInternals` (the Fiber hook dispatcher) is identical across Host and Remote Fibers.

---

## 6. Performance, Bundling & React Compiler

- **Preload critical remote manifests**: Add `<link rel="preload" href=".../remoteEntry.js" as="script" />` for primary tabs to avoid sequential waterfalls.
- **Avoid over-federating**: Splitting every tiny button into a separate remote adds network latency and duplicate shared-chunk overhead. Federate at **coarse business-domain boundaries** (Billing, Analytics, Admin).

---

## 7. Accessibility (a11y) & Usability

- **Landmark & heading hierarchy**: Remotes should not render duplicate `<h1>` tags or `<main>` landmarks inside a Host shell that already owns `<main>` (WCAG 2.2 SC 1.3.1).
- **Focus on remote load**: When a federated route resolves from `<Suspense>`, move focus to the remote region's heading so screen readers announce the loaded view.

---

## 8. Testing & Verification Patterns

Test `FederatedWidgetSlot` without a live remote server by injecting a fake `RemoteLoaderPort`:

```tsx
// features/billing-embed/model/FederatedWidgetSlot.test.tsx
import { render, screen } from "@testing-library/react";
import { describe, it, expect } from "vitest";
import { FederatedWidgetSlot } from "./FederatedWidgetSlot";

describe("FederatedWidgetSlot", () => {
  it("renders fallback when remote fails to load", async () => {
    const failingLoader = {
      load: () => Promise.reject(new Error("503 Service Unavailable")),
    };

    render(
      <FederatedWidgetSlot
        loader={failingLoader}
        widgetProps={{}}
        serviceName="Billing"
      />
    );

    expect(await screen.findByRole("alert")).toHaveTextContent("Billing is temporarily unavailable.");
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Webpack 5 Module Federation introduced; `eager: true` bootstrap pattern | Required async `import("./bootstrap")` entrypoint |
| **React 18** | Concurrent `createRoot` + `<Suspense>` for federated `lazy()` | Align `react` + `react-dom` singletons across all remotes |
| **React 19.3** | MF 2.0 (`@module-federation/enhanced`, `@module-federation/vite`) + React Compiler 1.0 | Upgrade all remotes to `^19.0.0` together; React 18 remotes cannot share hooks with React 19 Host |

---

## 10. Security & Hardening

- **Subresource Integrity (SRI) & HTTPS**: Load `remoteEntry.js` only over HTTPS from trusted CDN origins with strict Content Security Policy (`script-src`) allowlists—a compromised remote executes in the Host's origin with full cookie/DOM access.
- **Validate cross-MFE events**: Parse `CustomEvent.detail` payloads with a Zod schema in `domain/` before acting on them.

---

## 11. Real-World Case Study

A fintech portal split Checkout (Team A) and Portfolio Analytics (Team B) into federated remotes under a persistent Host Shell. During a billing outage, `remoteBilling/remoteEntry.js` returned HTTP 502. Because `FederatedWidgetSlot` wrapped the remote in `<ErrorBoundary>` + `RemoteErrorView`, users continued trading and viewing Analytics with zero interruption.

---

## 12. Interview Q&A

<details>
<summary>1. Why must react and react-dom be marked singleton: true in Module Federation?</summary>

React stores the active Fiber hook dispatcher and Context state in module-level internals. If Host and Remote load two separate copies of `react`, hooks called inside the Remote cannot read the Host's dispatcher, crashing with "Invalid hook call" (Error #321).
</details>

<details>
<summary>2. Why do Module Federation apps often use an async bootstrap.ts entrypoint?</summary>

Module Federation needs to negotiate shared scopes asynchronously before `import React from "react"` executes. Importing `./bootstrap` dynamically (`import("./bootstrap")`) in `main.ts` gives the federation runtime a tick to populate the shared scope.
</details>

<details>
<summary>3. How do you prevent a down Remote from crashing the Host shell?</summary>

Load remotes with `React.lazy()` wrapped in both `<ErrorBoundary>` (to catch network/500 load failures and offer a Retry button) and `<Suspense>` (to show a loading skeleton).
</details>

<details>
<summary>4. How should Micro-Frontends communicate without creating tight coupling?</summary>

Prefer URL search parameters, lightweight `CustomEvent` buses behind an interface (`MfeEventBusPort`), or a tiny shared session/auth context—never share a complex domain Redux/Zustand store across team boundaries.
</details>

<details>
<summary>5. How do you isolate CSS between Host and Remotes?</summary>

Use CSS Modules, CSS `@scope`, Shadow DOM (with care for portals), or distinct Tailwind class prefixes per remote so styles never collide.
</details>

<details>
<summary>6. Can a Host on React 19 share a React singleton with a Remote on React 18?</summary>

No. Major React versions have incompatible internal Fiber and dispatcher formats. Either upgrade all federated remotes to React 19 together, or isolate legacy React 17/18 apps via `<iframe>` or Web Components until upgraded.
</details>

<details>
<summary>7. What is dynamic remote loading and when is it used?</summary>

Instead of hardcoding `remoteUser@http://localhost:3002/remoteEntry.js` at build time, runtime APIs (`@module-federation/runtime`'s `loadRemote`) resolve remote CDN URLs from environment config or feature flags at runtime.
</details>

<details>
<summary>8. When are Micro-Frontends overkill?</summary>

For small-to-medium teams (< 15 frontend engineers) or tightly coupled UIs. A modular monorepo (Turborepo/Nx) with strict feature boundaries gives clean separation without runtime network waterfalls or version-skew complexity.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Configure Shared Singletons for React 19 & TanStack Query</summary>

Write the `shared` object for a Module Federation config sharing React 19 and TanStack Query v5.

```ts
export const sharedDeps = {
  react: { singleton: true, requiredVersion: "^19.0.0" },
  "react-dom": { singleton: true, requiredVersion: "^19.0.0" },
  "@tanstack/react-query": { singleton: true, requiredVersion: "^5.0.0" },
};
```
</details>

<details>
<summary>Exercise 2 (Easy): TypeScript Module Declaration for a Remote Widget</summary>

Declare types for `remoteAnalytics/MetricsCard` so TypeScript checks props in the Host.

```ts
declare module "remoteAnalytics/MetricsCard" {
  import type { ComponentType } from "react";
  export interface MetricsCardProps {
    accountId: string;
  }
  const MetricsCard: ComponentType<MetricsCardProps>;
  export default MetricsCard;
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Async Bootstrap Entrypoint</summary>

Create `main.ts` and `bootstrap.tsx` so Module Federation negotiates shared scopes before React mounts.

```ts
// src/main.ts
import("./bootstrap");
```

```tsx
// src/bootstrap.tsx
import { createRoot } from "react-dom/client";
import { App } from "./App";

createRoot(document.getElementById("root")!).render(<App />);
```
</details>

<details>
<summary>Exercise 4 (Medium): Zod-Validated Cross-MFE CustomEvent Listener</summary>

Validate incoming `mfe:checkout_completed` event payloads in `domain/` before updating Host state.

```ts
import { z } from "zod";

const CheckoutEventSchema = z.object({
  orderId: z.string().min(1),
  totalCents: z.number().int().nonnegative(),
});

export function parseCheckoutEvent(raw: unknown) {
  return CheckoutEventSchema.safeParse(raw);
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Retryable Remote Loader with Cache Busting</summary>

Wrap a dynamic remote loader with a retry counter so clicking "Retry" in `RemoteErrorView` re-attempts loading.

```tsx
import { useState } from "react";
import { FederatedWidgetSlot } from "./FederatedWidgetSlot";
import type { RemoteLoaderPort } from "../api/remotePort";

export function RetryableRemoteSlot<P extends object>({
  loader,
  widgetProps,
  serviceName,
}: {
  loader: RemoteLoaderPort<P>;
  widgetProps: P;
  serviceName: string;
}) {
  const [attempt, setAttempt] = useState(0);
  return (
    <div key={attempt} onClickCapture={(e) => {
      if ((e.target as HTMLElement).textContent === "Retry") setAttempt((a) => a + 1);
    }}>
      <FederatedWidgetSlot loader={loader} widgetProps={widgetProps} serviceName={serviceName} />
    </div>
  );
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Runtime Remote URL Registry Port</summary>

Define a `RemoteRegistryPort` interface that resolves environment-specific `remoteEntry.js` URLs at runtime without rebuilding the Host.

```ts
export interface RemoteRegistryPort {
  getRemoteUrl: (remoteName: string) => Promise<string>;
}

export function createStaticRemoteRegistry(urls: Record<string, string>): RemoteRegistryPort {
  return {
    async getRemoteUrl(remoteName) {
      const url = urls[remoteName];
      if (!url) throw new Error(`Unknown remote: ${remoteName}`);
      return url;
    },
  };
}
```
</details>

---

**Navigation:** [← Previous: 05 — Flight Protocol & Server DOM](./05-flight-protocol-server-dom.md) | [Module Index](./README.md) | [Next: — →](./README.md)
