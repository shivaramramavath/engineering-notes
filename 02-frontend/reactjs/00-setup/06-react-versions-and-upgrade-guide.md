# React Versions and Upgrade Guide: 17 -> 18 -> 19.3

- **Topic**: `00-setup`
- **React version**: React 19.3 (19.0 GA -> 19.1 -> 19.2 -> 19.3)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: React 19 removes legacy `propTypes`, `defaultProps` on function components, and `ReactDOM.render`, trimming runtime overhead and pairing cleanly with React Compiler 1.0 auto-memoization.

---

## 1. Concept Overview

Upgrading React from 17 through 18 to **React 19.3** is a transition from synchronous client-side rendering to a concurrent, compiler-friendly UI runtime with built-in async primitives:

- **React 17 (Stepping Stone)**: Introduced the automatic JSX runtime (`react/jsx-runtime`) and moved event delegation from `document` to the root container so multiple React trees could coexist.
- **React 18 (Concurrency Foundation)**: Introduced `createRoot`, automatic batching across promises/timeouts, Transitions (`startTransition`, `useTransition`), `useDeferredValue`, and client-side `<Suspense>`.
- **React 19.0–19.3 (Actions, Ergonomics & Offscreen Primitives)**:
  - **19.0**: Actions (`<form action={fn}>`, `useActionState`, `useFormStatus`, `useOptimistic`), `use(Promise | Context)`, `ref` as a regular prop (deprecating `forwardRef`), `<Context value={...}>`, and native `<title>`/`<meta>`/`<link>` hoisting.
  - **19.1**: `captureOwnerStack` for richer development stack traces.
  - **19.2**: `<Activity mode="visible" | "hidden">` (preserves hidden subtree state while cleaning up effects), `useEffectEvent` (non-reactive effect callbacks), and Performance Tracks.
  - **19.3**: Stable `<ViewTransition>` and Fragment Refs.

```mermaid
flowchart LR
  R17["React 17\nAutomatic JSX + Root Events"] --> R18["React 18\ncreateRoot + Transitions + Batching"]
  R18 --> R19["React 19.0\nActions + use() + ref prop"]
  R19 --> R192["React 19.2\nActivity + useEffectEvent"]
  R192 --> R193["React 19.3\nViewTransition + Fragment Refs"]
```

In our layered architecture (`ui/` -> `shared/`, `model/` -> `state/api/domain`), `ref` props, `<Activity>`, and `<ViewTransition>` live in `ui/` components, while `useActionState` and `useEffectEvent` coordinate state and side effects inside `model/` view-model hooks.

---

## 2. Key Mechanics & Architecture

### Complete Migration Matrix (17 -> 18 -> 19.3)

| Feature / Area | React 17 | React 18 | React 19.3 (Current Baseline) |
| :--- | :--- | :--- | :--- |
| **Root Rendering** | `ReactDOM.render(<App />, root)` | `createRoot(root).render(<App />)` | `createRoot` required; `ReactDOM.render` removed |
| **Passing Refs** | `forwardRef((props, ref) => ...)` | `forwardRef` required | **`ref` is a regular prop** (`function Input({ ref, ...props })`) |
| **Form Mutations** | Manual `onSubmit` + `useState` flags | `useTransition` + manual async state | **Actions**: `<form action={fn}>`, `useActionState`, `useFormStatus` |
| **Optimistic UI** | Manual rollback state | Custom reducer / query cache | **`useOptimistic(state, updateFn)`** |
| **Reading Context** | `useContext(Ctx)` | `useContext(Ctx)` | `use(Ctx)` (callable conditionally after early returns) |
| **Rendering Context** | `<Ctx.Provider value={v}>` | `<Ctx.Provider value={v}>` | `<Ctx value={v}>` directly |
| **Hidden Subtrees** | Conditional unmount or CSS `display: none` | Conditional unmount | **`<Activity mode="hidden">`** (keeps state, cleans up effects) |
| **Effect Callbacks** | `useRef` workarounds or stale closures | `useRef` workarounds | **`useEffectEvent(fn)`** (reads latest props without re-running effect) |
| **Animations** | Manual CSS / FLIP / external libs | Manual / external libs | **`<ViewTransition>`** (native View Transitions API integration) |
| **`defaultProps` / `propTypes`** | Supported on functions | Deprecated | **Removed**; use JS default params and TypeScript |

### Technical Characteristics Table

| Characteristic | Behavior in React 19.3 |
| :--- | :--- |
| **Execution Phase** | `use()` and `ref` prop resolution occur during render; `useActionState` transitions schedule async work; `<Activity>` defers hidden renders at low priority. |
| **Batching Semantics** | All state updates (events, promises, timeouts, Actions) are automatically batched into a single commit. |
| **StrictMode Behavior** | Double-invokes render, initializers, and `useEffect` (`mount -> cleanup -> remount`), plus verifies Action and `<Activity>` cleanup idempotency. |
| **React Compiler Impact** | Eliminates manual `useMemo`/`useCallback` around props and `useEffectEvent` wrappers; `ref` as a regular prop compiles without `forwardRef` wrapper overhead. |

---

## 3. Real-World Code Examples

### Example 1: Root Initialization (Basic)

```tsx
// src/main.tsx
import { StrictMode } from 'react';
import { createRoot } from 'react-dom/client';
import { App } from './App';

const container = document.getElementById('root');
if (!container) throw new Error('Root container #root is missing');

createRoot(container).render(
  <StrictMode>
    <App />
  </StrictMode>
);
```

Output:

```text
Mounts <App /> using concurrent createRoot without React 17 ReactDOM.render errors.
```

### Example 2: `ref` as a Regular Prop in `ui/` (Realistic)

```tsx
// src/shared/ui/TextField.tsx (UI layer: props in, events out)
import type { InputHTMLAttributes, Ref } from 'react';

export interface TextFieldProps extends InputHTMLAttributes<HTMLInputElement> {
  label: string;
  error?: string | null;
  ref?: Ref<HTMLInputElement>;
}

export function TextField({ label, error, ref, id, ...rest }: TextFieldProps) {
  const inputId = id ?? label.toLowerCase().replace(/\s+/g, '-');
  return (
    <div className="flex flex-col gap-1">
      <label htmlFor={inputId} className="text-sm font-medium">
        {label}
      </label>
      <input
        id={inputId}
        ref={ref}
        aria-invalid={Boolean(error)}
        className="rounded border px-3 py-2"
        {...rest}
      />
      {error && (
        <p role="alert" className="text-xs text-red-600">
          {error}
        </p>
      )}
    </div>
  );
}
```

Output:

```text
TextField accepts ref directly in props without React.forwardRef wrapper overhead.
```

### Example 3: Layered Form Action (`domain/` + `api/` + `model/` + `ui/`)

```ts
// src/features/profile/domain/profileSchema.ts (pure TS, no React)
import { z } from 'zod';

export const UsernameSchema = z
  .string()
  .trim()
  .min(3, 'Username must be at least 3 characters');

export interface ProfileActionState {
  error: string | null;
  savedUsername: string | null;
}
```

```ts
// src/features/profile/api/profileApi.ts (interface + fake)
export interface ProfileApiClient {
  updateUsername(username: string): Promise<{ username: string }>;
}

export const fakeProfileApi: ProfileApiClient = {
  async updateUsername(username) {
    await new Promise((r) => setTimeout(r, 50));
    return { username };
  },
};
```

```ts
// src/features/profile/model/useProfileFormViewModel.ts (model layer)
import { useActionState } from 'react';
import { UsernameSchema, type ProfileActionState } from '../domain/profileSchema';
import type { ProfileApiClient } from '../api/profileApi';

export function useProfileFormViewModel(api: ProfileApiClient) {
  const [state, formAction, isPending] = useActionState<ProfileActionState, FormData>(
    async (_prev, formData) => {
      const parsed = UsernameSchema.safeParse(formData.get('username'));
      if (!parsed.success) {
        return { error: parsed.error.issues[0].message, savedUsername: null };
      }
      const res = await api.updateUsername(parsed.data);
      return { error: null, savedUsername: res.username };
    },
    { error: null, savedUsername: null }
  );

  return { state, formAction, isPending };
}
```

```tsx
// src/features/profile/ui/ProfileFormView.tsx (ui layer: pure props, zero api/domain imports)
export interface ProfileFormViewProps {
  formAction: (payload: FormData) => void;
  isPending: boolean;
  error: string | null;
  savedUsername: string | null;
}

export function ProfileFormView({
  formAction,
  isPending,
  error,
  savedUsername,
}: ProfileFormViewProps) {
  return (
    <form action={formAction} className="flex flex-col gap-3">
      <input name="username" placeholder="Enter username" className="rounded border p-2" />
      <button type="submit" disabled={isPending} aria-busy={isPending}>
        {isPending ? 'Saving...' : 'Save Profile'}
      </button>
      {error && <p role="alert">{error}</p>}
      {savedUsername && <p>Saved: {savedUsername}</p>}
    </form>
  );
}
```

Output:

```text
Submitting "ab" returns validation error without network call; "alice" sets isPending=true then displays "Saved: alice".
```

### Example 4: Failure Mode & Fix — `useFormStatus` Called in Same Component

```tsx
// BAD: useFormStatus() reads the PARENT <form>, not a <form> rendered in the same component.
// GOOD: Extract SubmitButton into a child component inside <form>.
import { useFormStatus } from 'react-dom';

export function SubmitButton({ label = 'Save' }: { label?: string }) {
  const { pending } = useFormStatus();
  return (
    <button type="submit" disabled={pending} aria-busy={pending}>
      {pending ? 'Saving...' : label}
    </button>
  );
}
```

Output:

```text
Inside a child of <form action={...}>, pending toggles true during transition and false on settle.
```

### Example 5: React 19.2 `<Activity>`, `useEffectEvent`, and 19.3 `<ViewTransition>`

```tsx
import { Activity, ViewTransition, useEffect, useEffectEvent, useState } from 'react';

export function TabbedWorkspace({ activeTab, onLog }: { activeTab: 'edit' | 'preview'; onLog: (msg: string) => void }) {
  const [draft, setDraft] = useState('');
  const logSwitch = useEffectEvent((tab: string) => onLog(`Viewed ${tab}`));

  useEffect(() => {
    logSwitch(activeTab); // Reads latest onLog without adding onLog to dependency array
  }, [activeTab]);

  return (
    <ViewTransition>
      <Activity mode={activeTab === 'edit' ? 'visible' : 'hidden'}>
        <textarea value={draft} onChange={(e) => setDraft(e.target.value)} aria-label="Draft editor" />
      </Activity>
    </ViewTransition>
  );
}
```

Output:

```text
Switching activeTab to "preview" hides the textarea while preserving draft text and cleaning up effects; <ViewTransition> animates the switch.
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Wrapping new components in `React.forwardRef` | Deprecated in React 19; adds extra wrapper fiber | Accept `ref` directly in props (`{ ref, ...props }`) |
| Calling `e.preventDefault()` on `<form action={fn}>` | Bypasses React 19 Action transition lifecycle | Pass async handler directly to `action` or `useActionState` |
| Calling `useFormStatus()` in the component rendering `<form>` | `useFormStatus` only reads ancestor form context | Move `<SubmitButton />` into a child component |
| Importing `useActionState` or `api/` directly inside `ui/` | Couples presentational markup to data mutations and schemas | Keep `useActionState` in `model/` and pass `{ formAction, isPending }` props to `ui/` |
| Using `defaultProps` on function components | Removed in React 19; defaults are silently ignored | Use ES parameter defaults (`{ size = 'md' }`) |
| Putting non-reactive callbacks in `useEffect` deps | Triggers unnecessary effect teardown/re-run | Wrap non-reactive callback logic in `useEffectEvent` |

---

## 5. React Internals: Beneath the Abstraction

- **Dispatcher & `use()`**: Standard hooks (`useState`, `useEffect`) append to a positional linked list (`fiber.memoizedState`), so they cannot be conditional. `use()` is a runtime reader: for Context it walks `fiber.return` without allocating a hook slot; for Promises it attaches a wake-up listener and unwinds to the nearest `<Suspense>` boundary.
- **`<Activity mode="hidden">`**: React unmounts effects (running cleanups) while retaining the Fiber subtree and its `memoizedState` in memory, pre-rendering updates at Idle priority.
- **`<ViewTransition>`**: Coordinates with the browser `document.startViewTransition()` API around React's commit phase so DOM mutations animate smoothly without tearing.

---

## 6. Performance, Bundling & React Compiler

- **React Compiler 1.0**: Auto-memoizes components and hooks at build time. Removing `forwardRef` and manual `useCallback` wrappers makes compiler HIR analysis cleaner and reduces bundle size.
- **Native Metadata Hoisting**: Rendering `<title>` and `<meta>` natively in components removes third-party head-manager runtime weight for most SPAs.

---

## 7. Accessibility (a11y) & Usability

- Pair `useActionState` / `useFormStatus` `pending` state with `aria-busy={isPending}` and `disabled={isPending}` so screen readers announce in-flight submissions.
- Render validation errors in `<p role="alert">` and link inputs with `aria-invalid={Boolean(error)}`.
- Respect `prefers-reduced-motion` when pairing `<ViewTransition>` with CSS `::view-transition-*` rules.

---

## 8. Testing & Verification Patterns

```tsx
// Layered verification: UI props-only test + model renderHook test with fake ApiClient
import { render, screen } from '@testing-library/react';
import { renderHook, act } from '@testing-library/react';
import { describe, it, expect, vi } from 'vitest';
import { ProfileFormView } from './ui/ProfileFormView';
import { useProfileFormViewModel } from './model/useProfileFormViewModel';

describe('ProfileForm layers', () => {
  it('renders UI with props only (no providers)', () => {
    render(<ProfileFormView formAction={vi.fn()} isPending={true} error={null} savedUsername={null} />);
    expect(screen.getByRole('button')).toHaveAttribute('aria-busy', 'true');
  });

  it('validates in model hook using fake ApiClient', async () => {
    const fakeApi = { updateUsername: vi.fn(async (u: string) => ({ username: u })) };
    const { result } = renderHook(() => useProfileFormViewModel(fakeApi));
    const fd = new FormData();
    fd.set('username', 'ab');
    await act(async () => {
      result.current.formAction(fd);
    });
    expect(result.current.state.error).toMatch(/at least 3/);
    expect(fakeApi.updateUsername).not.toHaveBeenCalled();
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Automatic JSX transform, root event delegation | Upgrade tooling to emit `react/jsx-runtime`; remove unused `import React`. |
| **React 18** | `createRoot`, automatic batching, `useTransition` | Replace `ReactDOM.render` with `createRoot`; wrap slow updates in `startTransition`. |
| **React 19.0–19.3** | Actions, `use()`, `ref` prop, `<Activity>`, `useEffectEvent`, `<ViewTransition>` | Run `npx codemod react/19/migration-recipe`; replace `forwardRef`, `useFormState`, and `defaultProps`. |

---

## 10. Security & Hardening

- **Validate `FormData` at the boundary**: Treat all `FormData` entries in Actions as untrusted strings; validate with Zod in `domain/` before calling `api/`.
- **Metadata injection**: Never pass raw unsanitized HTML or unvalidated URLs into `<meta>` or `<link>` props hoisted by React 19.

---

## 11. Real-World Case Study

An internal admin console migrating from React 17 to React 19.3 replaced 40+ `forwardRef` wrappers in `shared/ui/` with direct `ref` props, converted 12 multi-`useState` forms to `useActionState` in `model/` hooks, and wrapped multi-step drawer tabs in `<Activity mode={isActive ? 'visible' : 'hidden'}>` so form inputs stayed intact across tab switches while background polling effects cleanly paused.

---

## 12. Interview Q&A

<details>
<summary>1. Why can use() be called conditionally when standard hooks cannot?</summary>
Standard hooks store state in a positional linked list on the Fiber node, so their call order must never change. <code>use()</code> reads Context dynamically or attaches a Suspense listener to a Promise without allocating a positional hook slot.
</details>

<details>
<summary>2. How does ref handling change in React 19?</summary>
<code>ref</code> is passed as a normal prop (<code>function Input({ ref, ...props })</code>). <code>React.forwardRef</code> is deprecated and no longer needed for function components.
</details>

<details>
<summary>3. What problem does &lt;Activity&gt; (React 19.2) solve?</summary>
<code>&lt;Activity mode="hidden"&gt;</code> hides a subtree visually and runs its effect cleanups (preventing background timers/subscriptions) while preserving its React state and DOM state for instant restoration.
</details>

<details>
<summary>4. Why was useEffectEvent added in React 19.2?</summary>
<code>useEffectEvent</code> extracts non-reactive logic from an Effect so it always sees the latest props/state without forcing the Effect itself to re-run when those values change.
</details>

<details>
<summary>5. What is the difference between useActionState and useFormStatus?</summary>
<code>useActionState</code> manages an Action's returned state, dispatch function, and pending flag in the parent/model hook. <code>useFormStatus</code> is read by child UI components inside a <code>&lt;form&gt;</code> to inspect the ancestor form's <code>pending</code> state.
</details>

<details>
<summary>6. What breaking removals shipped in React 19?</summary>
<code>ReactDOM.render</code>, <code>ReactDOM.hydrate</code>, string refs, legacy Context, <code>propTypes</code>, and <code>defaultProps</code> on function components were removed.
</details>

<details>
<summary>7. What did React 19.3 stabilize?</summary>
React 19.3 stabilized <code>&lt;ViewTransition&gt;</code> for declarative View Transitions API animations and Fragment Refs.
</details>

<details>
<summary>8. How do you migrate a React 17 app safely to React 19.3?</summary>
Upgrade to React 18.3 first to surface deprecation warnings, switch to <code>createRoot</code>, run the official React 19 codemods (<code>forwardRef</code>, <code>defaultProps</code>, TypeScript types), and then upgrade to React 19.3.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Modernize a forwardRef Button to React 19</summary>

```tsx
import type { ButtonHTMLAttributes, Ref } from 'react';

interface ButtonProps extends ButtonHTMLAttributes<HTMLButtonElement> {
  ref?: Ref<HTMLButtonElement>;
  variant?: 'primary' | 'ghost';
}

export function Button({ ref, variant = 'primary', children, ...props }: ButtonProps) {
  return (
    <button ref={ref} data-variant={variant} {...props}>
      {children}
    </button>
  );
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Direct Context Provider Syntax</summary>

```tsx
import { createContext } from 'react';

export const ThemeContext = createContext<'light' | 'dark'>('light');

export function ThemeProvider({ theme, children }: { theme: 'light' | 'dark'; children: React.ReactNode }) {
  return <ThemeContext value={theme}>{children}</ThemeContext>;
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Child SubmitButton with useFormStatus</summary>

```tsx
import { useFormStatus } from 'react-dom';

export function SubmitButton({ label = 'Submit' }: { label?: string }) {
  const { pending } = useFormStatus();
  return (
    <button type="submit" disabled={pending} aria-busy={pending}>
      {pending ? 'Submitting...' : label}
    </button>
  );
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Optimistic Like Button with useOptimistic</summary>

```tsx
import { useOptimistic, useTransition } from 'react';

export function LikeButton({ count, onLike }: { count: number; onLike: () => Promise<void> }) {
  const [isPending, startTransition] = useTransition();
  const [optimisticCount, addOptimistic] = useOptimistic(count, (curr, delta: number) => curr + delta);

  return (
    <button
      disabled={isPending}
      onClick={() =>
        startTransition(async () => {
          addOptimistic(1);
          await onLike();
        })
      }
    >
      Likes: {optimisticCount}
    </button>
  );
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Layered useActionState with Zod Validation</summary>

```tsx
import { useActionState } from 'react';
import { z } from 'zod';

const EmailSchema = z.string().email('Invalid email');
type State = { error: string | null; ok: boolean };

export function useNewsletterModel(subscribe: (email: string) => Promise<void>) {
  return useActionState<State, FormData>(
    async (_prev, formData) => {
      const parsed = EmailSchema.safeParse(formData.get('email'));
      if (!parsed.success) return { error: parsed.error.issues[0].message, ok: false };
      await subscribe(parsed.data);
      return { error: null, ok: true };
    },
    { error: null, ok: false }
  );
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Preserving Tab State with &lt;Activity&gt;</summary>

```tsx
import { Activity, useState } from 'react';

export function NotesTabs() {
  const [tab, setTab] = useState<'notes' | 'settings'>('notes');
  return (
    <div>
      <button onClick={() => setTab('notes')}>Notes</button>
      <button onClick={() => setTab('settings')}>Settings</button>
      <Activity mode={tab === 'notes' ? 'visible' : 'hidden'}>
        <textarea placeholder="Draft stays intact when switching tabs" />
      </Activity>
    </div>
  );
}
```
</details>

---

**Navigation:** [← Previous: TypeScript and Linting Setup](./05-typescript-and-linting-setup.md) | [Module Index](./README.md) | [Next: Bundlers Compared: Vite, Rspack, Turbopack →](./07-bundlers-compared-vite-rspack-turbopack.md)
