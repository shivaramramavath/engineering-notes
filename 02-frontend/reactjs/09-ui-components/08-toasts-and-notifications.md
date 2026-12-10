# Toasts and Notifications

- **Topic**: `09-ui-components`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: `sonner` (`v2.0.8`) is shadcn/ui's recommended toast engine (~5 KB gzipped) with stacked animations and live-region ARIA support; hide `toast.*` behind a `Notifier` interface in `shared/` so `model/` stays testable without DOM side effects.

---

## 1. Concept Overview

A **toast** is a non-blocking, temporary announcement that confirms a completed action (`"Profile saved"`), offers an **Undo** path (`"Message archived — Undo"`), or surfaces a transient async status (`toast.promise`). **Sonner** (`v2.0.8`) replaced shadcn's older Radix-based toast component because it requires zero hook/context boilerplate and animates smoothly without layout shifts.

In our layered architecture:
- **`shared/ui/Toaster.tsx`** mounts a single `<Toaster />` at the application root.
- **`shared/notifications/Notifier.ts`** defines a replaceable `Notifier` interface (`success`, `error`, `promise`) with a Sonner adapter.
- **`model/`** (view-models and TanStack Query `MutationCache`) triggers notifications via the injected `Notifier`—`ui/` components never import `sonner` directly for business feedback.

```text
  app/ (AppShell) ──▶ shared/ui/Toaster (<Toaster theme={...} />)
  model/ (useSaveProfileViewModel) ──▶ Notifier interface ──▶ sonnerNotifier (toast.success / error)
```

---

## 2. Key Mechanics & Architecture

### Choosing the Right Feedback Pattern

| Scenario | Recommended UI Pattern | Why |
| :--- | :--- | :--- |
| Quick confirmation (`"Saved"`, `"Copied"`) | **Toast** | Non-blocking, auto-dismisses |
| Reversible action (`"Archived"`) | **Toast with `action` ("Undo")** | Faster than a modal confirmation |
| Form field validation error | **Inline error** (`aria-describedby`) | Persists next to the broken field |
| Persistent system banner (offline, trial) | **Inline `Alert` banner** | Must not auto-dismiss |
| Irreversible destructive confirmation | **`AlertDialog`** | Requires explicit user decision |
| Durable history (mentions, export ready) | **Notification Center** (`Popover` / `Sheet`) | Survives page reloads |

### Technical Characteristics Table

| Characteristic | Behavior in Sonner 2.0.8 + React 19 |
| :--- | :--- |
| **Execution Phase** | `toast(...)` pushes into an external observer store; `<Toaster />` subscribes and commits to a portal. |
| **Batching Semantics** | Multiple synchronous `toast()` calls stack cleanly in one `<Toaster />` render pass. |
| **StrictMode Behavior** | Safe; `<Toaster />` unsubscribes cleanly on StrictMode unmount/remount. |
| **React Compiler Impact** | Presentational `<Toaster />` wrapper in `shared/ui/` is static and memoized automatically. |

---

## 3. Real-World Code Examples

### Basic: Vite-Friendly `<Toaster />` Wrapper (`shared/ui/`)

shadcn's default `sonner.tsx` imports `useTheme` from `next-themes`. In a Vite + React 19 app, accept `theme` as a prop (`"light" | "dark" | "system"`) so `shared/ui/` stays framework-agnostic.

```tsx
// src/shared/ui/Toaster.tsx
import { Toaster as SonnerToaster, type ToasterProps } from "sonner";

export function Toaster({ theme = "system", ...props }: ToasterProps) {
  return (
    <SonnerToaster
      theme={theme}
      position="bottom-right"
      richColors
      closeButton
      {...props}
    />
  );
}
```

### Realistic: `Notifier` Port Interface + Adapter (`shared/` + `model/`)

Hiding `sonner` behind a `Notifier` interface lets `model/` tests assert notifications with a plain spy instead of querying toast DOM portals.

```ts
// src/shared/notifications/notifier.ts
export interface Notifier {
  success: (message: string, description?: string) => void;
  error: (message: string, description?: string) => void;
  withUndo: (message: string, onUndo: () => void) => void;
}
```

```ts
// src/shared/notifications/sonnerNotifier.ts
import { toast } from "sonner";
import type { Notifier } from "./notifier";

export const sonnerNotifier: Notifier = {
  success: (message, description) => toast.success(message, { description }),
  error: (message, description) => toast.error(message, { description }),
  withUndo: (message, onUndo) =>
    toast(message, {
      action: { label: "Undo", onClick: onUndo },
    }),
};
```

```ts
// src/features/profile/model/useUpdateProfileViewModel.ts
import { useMutation } from "@tanstack/react-query";
import type { Notifier } from "../../../shared/notifications/notifier";
import type { ProfileApiClient } from "../api/profileApi";

export function useUpdateProfileViewModel(api: ProfileApiClient, notifier: Notifier) {
  return useMutation({
    mutationFn: (name: string) => api.updateDisplayName(name),
    onSuccess: () => notifier.success("Profile updated"),
    onError: (err: Error) => notifier.error("Could not update profile", err.message),
  });
}
```

### Edge Case: Updating an Existing Loading Toast by ID

```ts
import { toast } from "sonner";

export async function uploadWithProgressToast(uploadFn: () => Promise<void>) {
  const id = toast.loading("Uploading file...");
  try {
    await uploadFn();
    toast.success("Upload complete", { id });
  } catch {
    toast.error("Upload failed", { id });
  }
}
```

### Failure Mode & Fix: Double-Reporting Errors (Global `MutationCache` + Local `onError`)

```ts
// Failure: Global MutationCache toasts every error AND local mutation onError also toasts -> 2 toasts!
const queryClient = new QueryClient({
  mutationCache: new MutationCache({
    onError: (err) => toast.error(err.message),
  }),
});

// Fix: Either skip global toast when mutation.meta?.suppressGlobalError === true,
// or let MutationCache handle unexpected errors while forms handle 422 field errors inline.
const safeQueryClient = new QueryClient({
  mutationCache: new MutationCache({
    onError: (err, _vars, _ctx, mutation) => {
      if (mutation.meta?.suppressGlobalError) return;
      toast.error(err.message);
    },
  }),
});
```

```text
Failure: 1 failed mutation -> MutationCache toast + local onError toast = 2 duplicate toasts
Fixed:   meta: { suppressGlobalError: true } -> 1 inline or custom error only
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Rendering `<Toaster />` inside a route component | Remounting routes drops active toasts or renders duplicate stacks | Render `<Toaster />` once at the app root |
| Using `toast.error()` for form field validation errors | Disappears after a few seconds and isn't linked to the invalid input | Render inline field errors with `aria-describedby` |
| Firing one toast per item in a bulk delete (`20` toasts) | Floods the screen and live region | Summarize into one toast (`"20 items deleted"`) |
| Leaving `useTheme` from `next-themes` in a Vite app | Fails or breaks dark mode syncing when `next-themes` isn't used | Pass `theme` from your app's theme store/hook to `<Toaster />` |
| Calling `toast.loading()` without `try/catch` settlement | Leaves an infinite spinner toast stuck on screen | Always settle with `{ id }` in `try/catch` or use `toast.promise()` |
| Putting critical instructions only in an auto-dismissing toast | Screen-reader or slow-reading users miss ephemeral messages | Use an inline `Alert` or notification center for durable info |

---

## 5. React Internals: Beneath the Abstraction

Sonner maintains a lightweight module-level observer list outside React's component tree. Calling `toast.success(...)` pushes a toast object into that store and notifies the mounted `<Toaster />` subscriber, which renders inside an `aria-live="polite"` region. Because the store lives outside React Context, `toast()` can be called from TanStack Query `MutationCache`, API interceptors, or `model/` hooks without wrapping your tree in a ToastProvider.

---

## 6. Performance, Bundling & React Compiler

- **Zero provider re-renders**: Triggering a toast only updates `<Toaster />` itself—your application tree never re-renders.
- **Toast limit**: Set `visibleToasts={3}` on `<Toaster />` to cap DOM nodes during bursts.
- **React Compiler 1.0**: Memoizes `<Toaster />` props cleanly at the root.

---

## 7. Accessibility (a11y) & Usability

- **Never steal focus**: Sonner announces toasts via ARIA live regions without moving keyboard focus away from the user's current input (WCAG 2.2 SC 4.1.3 Status Messages).
- **Optional actions**: Keep toast action buttons (like `Undo`) optional with an alternative path in the UI, since screen-reader users may not easily navigate to an auto-dismissing toast before it closes.
- **Clear copy**: Always include text explaining what happened and why—never rely on green/red color alone.

---

## 8. Testing & Verification Patterns

With the `Notifier` port pattern, `model/` tests need zero DOM or `<Toaster />`:

```ts
// src/features/profile/model/useUpdateProfileViewModel.test.ts
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { renderHook, waitFor } from "@testing-library/react";
import { createElement, type ReactNode } from "react";
import { describe, expect, it, vi } from "vitest";
import type { Notifier } from "../../../shared/notifications/notifier";
import { useUpdateProfileViewModel } from "./useUpdateProfileViewModel";

describe("useUpdateProfileViewModel", () => {
  it("notifies success when profile update resolves", async () => {
    const notifier: Notifier = {
      success: vi.fn(),
      error: vi.fn(),
      withUndo: vi.fn(),
    };
    const fakeApi = { updateDisplayName: vi.fn().mockResolvedValue(undefined) };
    const qc = new QueryClient();
    const wrapper = ({ children }: { children: ReactNode }) =>
      createElement(QueryClientProvider, { client: qc }, children);

    const { result } = renderHook(() => useUpdateProfileViewModel(fakeApi, notifier), {
      wrapper,
    });

    result.current.mutate("Ada");
    await waitFor(() => expect(notifier.success).toHaveBeenCalledWith("Profile updated"));
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | Radix `Toast` + custom `useToast` hook + Context provider common | Verbose state reducer in every repo |
| **React 18** | Sonner v1 adopted by shadcn/ui as default replacement for Radix Toast | Replaced `ToastProvider` + `useToast` with `<Toaster />` + `toast()` |
| **React 19** | Sonner `v2.0.8` fully compatible with React 19; zero `forwardRef` needed | Wrap `sonner` behind `Notifier` interface in `shared/` for clean tests |

---

## 10. Security & Hardening

- **No raw HTML or sensitive tokens in toasts**: Pass plain strings (`err.message`) to `toast.error()`, never raw stack traces, SQL errors, or auth tokens.
- **Sanitized backend error messages**: Map HTTP status codes (`500`, `403`) to safe user-facing copy in `api/`/`domain/` before passing to `Notifier`.

---

## 11. Real-World Case Study

A SaaS billing app had 30+ components importing `toast` directly from `sonner`, and tests frequently failed with leaked timers or missing `<Toaster />` assertions. Introducing a `Notifier` interface in `shared/notifications/` and injecting `sonnerNotifier` from the app root made every `model/` mutation test deterministic and eliminated duplicate error toasts via `MutationCache` metadata.

---

## 12. Interview Q&A

<details>
<summary>1. Why did shadcn/ui replace its older Radix Toast with Sonner?</summary>
Sonner requires no Context provider or `useToast()` hook, supports `toast.promise()` and stacked animations out of the box, and lets you trigger toasts from anywhere (including `MutationCache` and `api/` callbacks).
</details>

<details>
<summary>2. Why should `<Toaster />` be mounted once at the app root?</summary>
Mounting `<Toaster />` inside a page or layout that unmounts drops active toasts on navigation, and mounting multiple instances renders duplicate toast stacks.
</details>

<details>
<summary>3. When is a toast the wrong UI pattern?</summary>
For form validation errors (use inline field errors), critical persistent warnings (use inline `Alert` banners), or irreversible destructive confirmations (use `AlertDialog`).
</details>

<details>
<summary>4. How do you avoid double-reporting errors when using a global `MutationCache`?</summary>
Check `mutation.meta?.suppressGlobalError` inside `MutationCache.onError` so mutations that handle errors inline (such as 422 validation errors) opt out of the global toast.
</details>

<details>
<summary>5. Why wrap `sonner` behind a `Notifier` interface in `shared/`?</summary>
It decouples `model/` from a concrete toast library and allows `renderHook` tests to verify notifications with a simple `vi.fn()` spy instead of rendering DOM portals.
</details>

<details>
<summary>6. How do toasts remain accessible to screen readers without interrupting typing?</summary>
Sonner renders toasts inside an ARIA live region (`aria-live="polite"`), announcing messages without stealing DOM focus from the user's active control.
</details>

<details>
<summary>7. How do you update a loading toast after an async operation settles?</summary>
Capture the ID returned by `const id = toast.loading("...")` and pass `{ id }` to `toast.success(..., { id })` or `toast.error(..., { id })`, or use `toast.promise()`.
</details>

<details>
<summary>8. What must you change in shadcn's generated `sonner.tsx` for a Vite SPA?</summary>
Replace `useTheme()` from `next-themes` with your own theme prop or theme store selector so toasts respect dark mode in Vite.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Configure a Root `<Toaster />` for Vite Dark Mode</summary>
Pass `theme` from props into `SonnerToaster` without `next-themes`.

```tsx
import { Toaster as SonnerToaster } from "sonner";

export function AppToaster({ isDark }: { isDark: boolean }) {
  return <SonnerToaster theme={isDark ? "dark" : "light"} position="bottom-right" richColors />;
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Create an Undo Toast for Reversible Archive Actions</summary>
Archive immediately and offer a one-click `Undo` callback.

```ts
import { toast } from "sonner";

export function notifyArchived(itemTitle: string, onUndo: () => void) {
  toast(`${itemTitle} archived`, {
    description: "Moved to trash for 30 days.",
    action: { label: "Undo", onClick: onUndo },
  });
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Implement `toast.promise()` for Async Export</summary>
Show loading, success, and error states automatically from a single promise.

```ts
import { toast } from "sonner";

export function exportReportWithToast(runExport: () => Promise<{ count: number }>) {
  return toast.promise(runExport(), {
    loading: "Generating CSV...",
    success: (res) => `Exported ${res.count} rows`,
    error: "Export failed. Please try again.",
  });
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Summarize Bulk Actions Instead of Spamming Toasts</summary>
Emit one summary toast for batch operations.

```ts
import type { Notifier } from "../shared/notifications/notifier";

export function notifyBulkDelete(count: number, notifier: Notifier) {
  if (count <= 0) return;
  notifier.success(count === 1 ? "1 item deleted" : `${count} items deleted`);
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Centralize Error Toasts in `MutationCache` with Opt-Out `meta`</summary>
Prevent double-toasting when a form mutation handles errors inline.

```ts
import { MutationCache, QueryClient } from "@tanstack/react-query";
import type { Notifier } from "../shared/notifications/notifier";

export function createAppQueryClient(notifier: Notifier) {
  return new QueryClient({
    mutationCache: new MutationCache({
      onError: (error, _vars, _ctx, mutation) => {
        if (mutation.meta?.suppressGlobalError) return;
        notifier.error("Request failed", error.message);
      },
    }),
  });
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Unit-Test `Notifier` Calls Without Mounting `<Toaster />`</summary>
Verify `useUpdateProfileViewModel` calls `notifier.error` on rejection.

```ts
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { renderHook, waitFor } from "@testing-library/react";
import { createElement, type ReactNode } from "react";
import { describe, expect, it, vi } from "vitest";
import type { Notifier } from "../../../shared/notifications/notifier";
import { useUpdateProfileViewModel } from "./useUpdateProfileViewModel";

describe("useUpdateProfileViewModel error", () => {
  it("calls notifier.error on failure", async () => {
    const notifier: Notifier = { success: vi.fn(), error: vi.fn(), withUndo: vi.fn() };
    const fakeApi = { updateDisplayName: vi.fn().mockRejectedValue(new Error("Network down")) };
    const qc = new QueryClient({ defaultOptions: { mutations: { retry: false } } });
    const wrapper = ({ children }: { children: ReactNode }) =>
      createElement(QueryClientProvider, { client: qc }, children);

    const { result } = renderHook(() => useUpdateProfileViewModel(fakeApi, notifier), { wrapper });
    result.current.mutate("Ada");

    await waitFor(() =>
      expect(notifier.error).toHaveBeenCalledWith("Could not update profile", "Network down"),
    );
  });
});
```
</details>

---

**Navigation:** [← Previous: Data Tables](./07-data-tables.md) | [Module Index](./README.md) | [Next: Design System →](./09-design-system.md)
