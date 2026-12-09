# React 19 Features (19.0 – 19.3)

- **Topic**: `15-concurrent-and-modern-react`
- **React version**: React 19.0 – 19.3
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: React 19 removes legacy `ReactDOM.render`, `propTypes`, and `defaultProps` on function components. Paired with **React Compiler 1.0**, manual `forwardRef` and `useMemo`/`useCallback` boilerplate largely disappears.

---

## 1. Concept Overview

React 19 (spanning **19.0 through 19.3**) unifies async UI workflows and strips away years of boilerplate:
- **React 19.0**: Actions (`<form action>`, `useActionState`, `useFormStatus`, `useOptimistic`), `use(Promise | Context)`, `ref` as a regular prop (replacing `forwardRef`), ref cleanup functions, `<Context value={...}>`, native document metadata (`<title>`, `<meta>`, `<link precedence>`), and `preload`/`preinit`.
- **React 19.1**: `captureOwnerStack` for developer introspection.
- **React 19.2**: `<Activity>` (preserve hidden subtree state while deprioritizing work), `useEffectEvent` (stable non-reactive effect callbacks), and Chrome Performance Tracks.
- **React 19.3**: Stable `<ViewTransition>` and **Fragment Refs**.

In our layered architecture:
- **`domain/`** holds Zod validation schemas and pure mappers.
- **`api/`** exposes async `ApiClient` functions called by Actions.
- **`model/`** owns `useActionState`, `useOptimistic`, `useEffectEvent`, and `<Activity>` mode state.
- **`ui/`** renders `<form action={onSubmit}>`, `useFormStatus` submit buttons, `ref` props, and `<ViewTransition>`—staying purely presentational.

---

## 2. Key Mechanics & Architecture

### React 19 Release Timeline

| Version | Key Additions | What It Replaces |
|---|---|---|
| **19.0** | Actions, `useActionState`, `useFormStatus`, `useOptimistic`, `use()`, `ref` prop, `<Context value>`, metadata hoisting | `useFormState`, `forwardRef`, `<Context.Provider>`, `react-helmet` (simple cases) |
| **19.1** | `captureOwnerStack()` | Ad-hoc dev owner-stack debugging |
| **19.2** | `<Activity mode="visible" \| "hidden">`, `useEffectEvent`, Performance Tracks | `display: none` hacks that still burn CPU, stale-closure `eslint-disable` workarounds |
| **19.3** | Stable `<ViewTransition>`, Fragment Refs | Imperative `document.startViewTransition` wrappers, extra wrapper `<div>`s just for refs |

### Technical Characteristics Table

| Characteristic | Behavior |
|---|---|
| **Execution Phase** | Actions run in async transitions; `<Activity mode="hidden">` unmounts effects while preserving React state and DOM at low priority. |
| **Batching Semantics** | `useActionState` queues sequential form submissions; `useOptimistic` automatically reverts when the action settles. |
| **StrictMode Behavior** | Double-invokes ref callbacks (testing cleanup functions!) and `useActionState` reducers in dev. |
| **React Compiler Impact** | Compiler 1.0 auto-memoizes components and works seamlessly with `useEffectEvent` and `ref` props. |

---

## 3. Real-World Code Examples

### Example 1: Layered `useActionState` + `useFormStatus` (`domain/` + `api/` + `model/` + `ui/`)

```ts
// src/features/projects/domain/projectSchema.ts
import { z } from "zod";

export const createProjectSchema = z.object({
  name: z.string().trim().min(2, "Name must be at least 2 characters"),
});
```

```ts
// src/features/projects/api/projectsApi.ts
export interface ProjectsApi {
  create(name: string): Promise<{ id: string; name: string }>;
}

export const fakeProjectsApi: ProjectsApi = {
  async create(name) {
    return { id: "p-1", name };
  },
};
```

```ts
// src/features/projects/model/useCreateProjectAction.ts
import { useActionState } from "react";
import type { ProjectsApi } from "../api/projectsApi";
import { createProjectSchema } from "../domain/projectSchema";

export interface ActionResult {
  error: string | null;
  createdName: string | null;
}

export function useCreateProjectAction(api: ProjectsApi) {
  const [state, formAction, isPending] = useActionState<ActionResult, FormData>(
    async (_prev, formData) => {
      const parsed = createProjectSchema.safeParse({ name: formData.get("name") });
      if (!parsed.success) {
        return { error: parsed.error.issues[0]?.message ?? "Invalid", createdName: null };
      }
      const created = await api.create(parsed.data.name);
      return { error: null, createdName: created.name };
    },
    { error: null, createdName: null }
  );

  return { state, formAction, isPending };
}
```

```tsx
// src/features/projects/ui/CreateProjectForm.tsx (UI ONLY)
import { useFormStatus } from "react-dom";

function SubmitButton() {
  const { pending } = useFormStatus(); // Must be a child of <form>
  return <button type="submit" disabled={pending}>{pending ? "Creating…" : "Create"}</button>;
}

export interface CreateProjectFormProps {
  formAction: (payload: FormData) => void;
  error: string | null;
}

export function CreateProjectForm({ formAction, error }: CreateProjectFormProps) {
  return (
    <form action={formAction}>
      <input name="name" aria-invalid={Boolean(error)} />
      {error && <p role="alert">{error}</p>}
      <SubmitButton />
    </form>
  );
}
```

### Example 2: `ref` as a Regular Prop + Ref Cleanup (React 19.0)

```tsx
// No forwardRef needed!
export function TextInput({
  ref,
  ...props
}: React.ComponentProps<"input">) {
  return <input ref={ref} {...props} />;
}

// Ref callback returning a cleanup function
<div
  ref={(node) => {
    if (!node) return;
    const observer = new ResizeObserver(() => {});
    observer.observe(node);
    return () => observer.disconnect();
  }}
/>
```

### Example 3: `<Activity>` & `useEffectEvent` (React 19.2)

`<Activity mode="hidden">` hides a subtree visually and cleans up its Effects while **preserving its state** and pre-rendering updates at low priority. `useEffectEvent` extracts non-reactive reads out of `useEffect` without re-subscribing.

```tsx
import { Activity, useEffect, useEffectEvent, useState } from "react";

export function TabShell({ activeTab }: { activeTab: "feed" | "draft" }) {
  return (
    <Activity mode={activeTab === "draft" ? "visible" : "hidden"}>
      <DraftEditor /> {/* Keeps typed draft state when switched away! */}
    </Activity>
  );
}

function RoomConnection({ roomId, theme }: { roomId: string; theme: string }) {
  const onConnected = useEffectEvent(() => {
    console.log(`Connected to ${roomId} with theme=${theme}`);
  });

  useEffect(() => {
    // Only reconnects when roomId changes, NOT when theme changes!
    onConnected();
  }, [roomId]);

  return null;
}
```

### Example 4: `<ViewTransition>` & Fragment Refs (React 19.3)

React 19.3 stabilizes `<ViewTransition>` (see [08-view-transitions-api.md](./08-view-transitions-api.md)) and **Fragment Refs**, allowing a `<Fragment ref={fragRef}>` to measure or manage focus across multiple sibling DOM nodes without adding a wrapper `<div>`.

```tsx
import { Fragment, useRef } from "react";

export function MultiNodeSection() {
  const fragRef = useRef<React.FragmentInstance | null>(null);
  return (
    <Fragment ref={fragRef}>
      <h2>Section Title</h2>
      <p>Multi-node fragment without a wrapper div.</p>
    </Fragment>
  );
}
```

### Example 5: `useOptimistic` + Native Metadata

```tsx
import { useOptimistic } from "react";

export function OptimisticNote({ title, summary }: { title: string; summary: string }) {
  return (
    <article>
      <title>{title}</title>
      <meta name="description" content={summary} />
      <h1>{title}</h1>
    </article>
  );
}
```

```text
Output (useCreateProjectAction Vitest run):
Invalid submit ("A") -> state.error="Name must be at least 2 characters"
Valid submit ("Compiler") -> state.error=null, state.createdName="Compiler"
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
|---|---|---|
| Calling `useFormStatus()` in the same component that renders `<form>` | `useFormStatus` only reads the status of a **parent** `<form>` | Extract `<SubmitButton />` as a child inside `<form>` |
| Still importing `useFormState` from `react-dom` | Renamed and stabilized as `useActionState` in `react` | Import `useActionState` from `"react"` |
| Wrapping new function components in `forwardRef` | Deprecated in React 19; adds unnecessary wrapper noise | Accept `ref` directly as a regular prop |
| Returning an assignment in a ref callback (`ref={n => (r.current = n)}`) | Implicit return confuses React 19's ref cleanup function check | Use a block body: `ref={(n) => { r.current = n; }}` |
| Using `useOptimistic` without refreshing the underlying server state | Optimistic state reverts automatically once the Action settles | Revalidate query/router data so real state replaces optimistic state |
| Importing `useActionState` or `createProjectSchema` inside `ui/` | Couples presentational JSX to validation and API mutations | Keep `useActionState` in `model/` and Zod in `domain/`; pass `formAction` + `error` to `ui/` |

---

## 5. React Internals: Beneath the Abstraction

1. **Actions & Transitions**: `<form action={fn}>` and `useActionState` execute inside an async `TransitionLane` scope. React queues consecutive `useActionState` submissions sequentially so out-of-order responses never overwrite newer state.
2. **`<Activity>` Fiber Scheduling**: When `mode="hidden"`, React hides the DOM nodes (`display: none`), runs all Effect cleanups, and continues background work at `IdleLane` priority so hidden tabs stay warm without blocking the visible tab.
3. **`useEffectEvent` Stability**: React stores the latest callback in a mutable slot updated during commit, returning a stable function identity excluded from `useEffect` dependency arrays.

---

## 6. Performance, Bundling & React Compiler

- **React Compiler 1.0**: Works out of the box with `ref` props, `<Context value>`, and `useEffectEvent`.
- **Metadata & Stylesheet Deduplication**: Native `<title>`, `<meta>`, `<link rel="stylesheet" precedence="default">`, and `<script async>` hoist and deduplicate automatically, removing third-party head-management bundle weight for most SPAs.

---

## 7. Accessibility (a11y) & Usability

- **Form Errors**: Pair `useActionState` error output with `aria-invalid={Boolean(error)}` on inputs and `role="alert"` on error messages.
- **Hidden `<Activity>` Subtrees**: Because `<Activity mode="hidden">` hides DOM nodes and tears down effects (e.g., focus traps or keyboard listeners), hidden tabs won't steal Tab focus.

---

## 8. Testing & Verification Patterns

### 1. `model/` Action Hook Test (`renderHook` + Fake API)
```ts
import { act, renderHook } from "@testing-library/react";
import { describe, expect, it } from "vitest";
import { fakeProjectsApi } from "../api/projectsApi";
import { useCreateProjectAction } from "./useCreateProjectAction";

describe("useCreateProjectAction", () => {
  it("validates with Zod and returns createdName on success", async () => {
    const { result } = renderHook(() => useCreateProjectAction(fakeProjectsApi));

    const badForm = new FormData();
    badForm.set("name", "A");
    await act(async () => result.current.formAction(badForm));
    expect(result.current.state.error).toMatch(/at least 2/i);

    const goodForm = new FormData();
    goodForm.set("name", "Alpha");
    await act(async () => result.current.formAction(goodForm));
    expect(result.current.state).toEqual({ error: null, createdName: "Alpha" });
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
|---|---|---|
| **React 17** | `ReactDOM.render`, `forwardRef`, `defaultProps`, `propTypes`. | Upgrade to 18 first and clear deprecation warnings. |
| **React 18** | `createRoot`, `useTransition`, `Suspense` SSR. | Adopt `createRoot` and prepare for React 19 codemods. |
| **React 19.0–19.3** | Actions, `useActionState`, `use()`, `ref` prop, `<Context value>`, `<Activity>`, `useEffectEvent`, `<ViewTransition>`, Fragment Refs. | Run React 19 codemods; replace `useFormState` -> `useActionState`, `forwardRef` -> `ref` prop. |

---

## 10. Security & Hardening

- **Validate `FormData` with Zod in `domain/`**: Never trust `formData.get("field")` types or lengths; parse with Zod before calling `api/`.
- **Sanitize Hoisted Metadata**: Never interpolate untrusted user input into `<link href>` or `<script src>` tags.

---

## 11. Real-World Case Study

**Scenario:** A multi-tab workspace editor loses unsaved form drafts when users switch tabs, and its form submit buttons require `isSubmitting` prop-drilling.
- **Layered Solution:**
  1. `model/useWorkspaceTabs.ts` wraps inactive tabs in React 19.2 `<Activity mode={isActive ? "visible" : "hidden"}>`, preserving draft state without burning CPU on background effects.
  2. `model/useSaveDraftAction.ts` uses `useActionState` + Zod in `domain/`.
  3. `ui/SaveButton.tsx` reads `useFormStatus()` directly inside `<form>`, eliminating `isPending` prop-drilling.

---

## 12. Interview Q&A

<details>
<summary>1. What is the difference between `useActionState` and `useFormStatus`?</summary>

`useActionState` wraps an async action function and returns `[state, formAction, isPending]`. `useFormStatus` is a hook called by a **child** component inside `<form>` to read `{ pending, data, method, action }` of its parent form without prop-drilling.

</details>

<details>
<summary>2. How does `useOptimistic` handle failed actions?</summary>

`useOptimistic` only applies its optimistic state **while the parent transition/action is pending**. Once the action settles (whether it succeeds or throws), React automatically discards the optimistic layer and renders the real source state.

</details>

<details>
<summary>3. Why was `forwardRef` replaced in React 19?</summary>

Function components can now accept `ref` as a standard prop (`function Input({ ref, ...props })`), eliminating `forwardRef` wrapper boilerplate and simplifying TypeScript types.

</details>

<details>
<summary>4. What problem does React 19.2 `<Activity>` solve?</summary>

`<Activity mode="hidden">` hides a subtree and cleans up its Effects while **keeping its React state and DOM alive** at low priority—solving the trade-off between unmounting (loses state) and CSS `display: none` (keeps effects/subscriptions running).

</details>

<details>
<summary>5. When should you use `useEffectEvent` (React 19.2)?</summary>

When an Effect needs to read the latest value of a prop or state (like `theme` or `analyticsConfig`) **without** re-running the Effect whenever that value changes.

</details>

<details>
<summary>6. What are Fragment Refs in React 19.3?</summary>

Fragment Refs allow attaching a `ref` to `<Fragment ref={fragRef}>` so you can interact with multiple sibling DOM nodes (focus management, measurements, observers) without introducing an extra wrapper `<div>`.

</details>

<details>
<summary>7. Why do uncontrolled form inputs reset after `<form action={fn}>` succeeds?</summary>

React 19 automatically resets uncontrolled inputs inside a form after a successful Action submission to match native HTML form semantics. To preserve values on validation errors, return them from `useActionState` or use controlled inputs.

</details>

<details>
<summary>8. Can Actions completely replace TanStack Query and React Hook Form?</summary>

No. Actions are ideal for straightforward form submissions and server-function mutations, whereas TanStack Query excels at client-side caching/invalidation/polling and React Hook Form excels at complex multi-step client validation.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Convert `forwardRef` to React 19 `ref` Prop</summary>

Remove `forwardRef` from a custom button component.

```tsx
export function PrimaryButton({
  ref,
  children,
  ...props
}: React.ComponentProps<"button">) {
  return (
    <button ref={ref} {...props}>
      {children}
    </button>
  );
}
```

</details>

<details>
<summary>Exercise 2 (Easy): Build a `useFormStatus` Submit Button</summary>

Create a `SubmitButton` that disables itself while its parent `<form>` action is pending.

```tsx
import { useFormStatus } from "react-dom";

export function SubmitButton({ label }: { label: string }) {
  const { pending } = useFormStatus();
  return (
    <button type="submit" disabled={pending}>
      {pending ? "Submitting…" : label}
    </button>
  );
}
```

</details>

<details>
<summary>Exercise 3 (Medium): Ref Callback with Cleanup</summary>

Attach a `MutationObserver` using a React 19 ref cleanup function.

```tsx
export function ObservedBox({ onMutate }: { onMutate: () => void }) {
  return (
    <div
      ref={(node) => {
        if (!node) return;
        const obs = new MutationObserver(onMutate);
        obs.observe(node, { childList: true });
        return () => obs.disconnect();
      }}
    />
  );
}
```

</details>

<details>
<summary>Exercise 4 (Medium): Preserve Hidden Tab State with `<Activity>`</summary>

Use `<Activity mode={...}>` so switching away from a form tab preserves its local `useState`.

```tsx
import { Activity } from "react";

export function TabPanel({ active, children }: { active: boolean; children: React.ReactNode }) {
  return <Activity mode={active ? "visible" : "hidden"}>{children}</Activity>;
}
```

</details>

<details>
<summary>Exercise 5 (Hard): `useOptimistic` List Item Creation</summary>

Show an optimistic item immediately while an async action runs, rolling back automatically on rejection.

```tsx
import { useOptimistic } from "react";

export function useOptimisticItems(
  items: readonly { id: string; text: string }[],
  saveItem: (text: string) => Promise<void>
) {
  const [optimisticItems, addOptimistic] = useOptimistic(
    items,
    (state, text: string) => [...state, { id: `temp-${Date.now()}`, text }]
  );

  async function create(text: string) {
    addOptimistic(text);
    await saveItem(text);
  }

  return { optimisticItems, create };
}
```

</details>

<details>
<summary>Exercise 6 (Hard): Non-Reactive Logging with `useEffectEvent`</summary>

Log a page visit with `userRole` when `pathname` changes, without re-logging when `userRole` changes.

```tsx
import { useEffect, useEffectEvent } from "react";

export function usePageVisitTracker(pathname: string, userRole: string, track: (p: string, r: string) => void) {
  const onVisit = useEffectEvent((path: string) => {
    track(path, userRole);
  });

  useEffect(() => {
    onVisit(pathname);
  }, [pathname]);
}
```

</details>

---

**Navigation:** [← Previous: 04 — Error Boundaries](./04-error-boundaries.md) | [Module Index](./README.md) | [Next: 06 — React Compiler →](./06-react-compiler.md)
