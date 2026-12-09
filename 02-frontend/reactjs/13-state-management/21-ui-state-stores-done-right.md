# UI State Stores Done Right

- **Topic**: `13-state-management`
- **React version**: React 19.3 (Actions, `use()`, `<Activity>` for hidden tab preservation)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1, Zustand 5.1
- **Bundle / compiler notes**: Keeping server data out of Zustand keeps client store bundles tiny and eliminates manual cache-sync code; React Compiler 1.0 memoizes `ui/` modal/toast hosts automatically.

---

## 1. Concept Overview

The #1 mistake teams make with Zustand is treating it as a **second database** by copying server responses from TanStack Query (`useQuery`) into Zustand stores. That creates two competing sources of truth, stale data bugs, and manual cache-invalidation headaches.

**Zustand is for shared *client-only* UI state**:
- **Toast / Notification Queues** (imperatively triggered from `model/` mutations or `api/` error handlers).
- **Modal / Confirmation Dialog Stacks** (discriminated union payloads with Promise/callback resolution).
- **Multi-Step Wizard Drafts** (transient client workflow state before final submission).
- **Workspace Layout & Selection** (collapsed sidebar, active split-pane, multi-select checkboxes).

```text
What goes where?
┌─────────────────────────────────────────────────────────────────────┐
│ Server Data (users, invoices, orders)  ──▶ TanStack Query (api/)    │
│ URL State (page, ?sort=asc, ?tab=2)    ──▶ Router / nuqs (model/)   │
│ Single-Component Visual Toggle         ──▶ useState (ui/)           │
│ Shared Client UI (modals, toasts,      ──▶ Zustand (state/)         │
│   wizards, sidebar, multi-select)          + model/ View-Models     │
│                                            + ui/ Pure Hosts         │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 2. Key Mechanics & Architecture

1. **Discriminated Unions for Impossible-State-Free Modals & Wizards**:
   - Instead of `{ isDeleteOpen: boolean; isRenameOpen: boolean; targetId: string | null }` (which allows both booleans to be `true` simultaneously), model modals as a discriminated union in `domain/uiTypes.ts`.
2. **Imperative Toast & Modal Triggers**:
   - Because `toastStore` and `modalStore` use `createStore` (`zustand/vanilla`), `model/` mutation `onError` / `onSuccess` handlers can call `toastStore.getState().push(...)` cleanly without prop-drilling callbacks everywhere.
3. **Strict `ui/` Separation**:
   - `ui/ToastViewport.tsx` and `ui/ModalHost.tsx` receive `{ toasts, onDismiss }` and `{ activeModal, onClose }` as props from `model/`—they **never** import `toastStore` or `modalStore`.

### Technical Characteristics Table

| Characteristic | Behavior |
| :--- | :--- |
| **Execution Phase** | Store actions (`openModal`, `pushToast`) execute synchronously; `ui/` hosts render during the committed React update. |
| **Batching Semantics** | Opening a modal and pushing a toast in the same handler batch into a single React 19 render. |
| **StrictMode Behavior** | Toast auto-dismiss timers must live in `model/` `useEffect` with `clearTimeout` cleanup so StrictMode doesn't double-schedule. |
| **React Compiler Impact** | React Compiler 1.0 memoizes `ui/ToastViewport` list items when `toasts` array items are immutable. |

---

## 3. Real-World Code Examples

### Example 1: Discriminated Union Modal & Toast Types (`domain/uiTypes.ts`)

```ts
// domain/uiTypes.ts — Pure TypeScript, zero React, zero Zustand
export type ActiveModal =
  | { type: "none" }
  | { type: "confirm-delete"; itemId: string; itemName: string }
  | { type: "rename-project"; projectId: string; currentName: string };

export interface ToastItem {
  id: string;
  tone: "info" | "success" | "error";
  message: string;
}
```

### Example 2: `state/uiStore.ts` (Client-Only UI State)

```ts
// state/uiStore.ts
import { createStore } from "zustand/vanilla";
import type { ActiveModal, ToastItem } from "../domain/uiTypes";

export interface UiState {
  activeModal: ActiveModal;
  toasts: ToastItem[];
  openModal: (modal: Exclude<ActiveModal, { type: "none" }>) => void;
  closeModal: () => void;
  pushToast: (toast: Omit<ToastItem, "id">) => string;
  dismissToast: (id: string) => void;
}

export const uiStore = createStore<UiState>()((set) => ({
  activeModal: { type: "none" },
  toasts: [],
  openModal: (activeModal) => set({ activeModal }),
  closeModal: () => set({ activeModal: { type: "none" } }),
  pushToast: (toast) => {
    const id = crypto.randomUUID();
    set((s) => ({ toasts: [...s.toasts, { ...toast, id }] }));
    return id;
  },
  dismissToast: (id) =>
    set((s) => ({ toasts: s.toasts.filter((t) => t.id !== id) })),
}));
```

### Example 3: `model/useToastViewportViewModel.ts` + Accessible `ui/ToastViewport.tsx`

```ts
// model/useToastViewportViewModel.ts
import { useEffect } from "react";
import { useStore } from "zustand";
import { uiStore } from "../state/uiStore";

export function useToastViewportViewModel(autoDismissMs = 4000) {
  const toasts = useStore(uiStore, (s) => s.toasts);
  const dismissToast = useStore(uiStore, (s) => s.dismissToast);

  useEffect(() => {
    if (toasts.length === 0) return;
    const oldest = toasts[0];
    const timer = window.setTimeout(() => dismissToast(oldest.id), autoDismissMs);
    return () => window.clearTimeout(timer);
  }, [toasts, autoDismissMs, dismissToast]);

  return { toasts, onDismiss: dismissToast };
}
```

```tsx
// ui/ToastViewport.tsx — UI ONLY: zero Zustand, accessible live region
import type { ToastItem } from "../domain/uiTypes";

interface ToastViewportProps {
  toasts: ToastItem[];
  onDismiss: (id: string) => void;
}

export function ToastViewport({ toasts, onDismiss }: ToastViewportProps) {
  return (
    <div aria-live="polite" aria-relevant="additions removals" role="region" aria-label="Notifications">
      {toasts.map((toast) => (
        <div key={toast.id} role={toast.tone === "error" ? "alert" : "status"}>
          <span>{toast.message}</span>
          <button
            type="button"
            aria-label={`Dismiss notification: ${toast.message}`}
            onClick={() => onDismiss(toast.id)}
          >
            Dismiss
          </button>
        </div>
      ))}
    </div>
  );
}
```

### Example 4: Failure Mode — Copying TanStack Query Data Into Zustand

```ts
// ✗ BAD: Copying server data from useQuery into Zustand
function useBrokenUsersModel() {
  const { data } = useQuery({ queryKey: ["users"], queryFn: fetchUsers });
  const setUsers = useStore(badUserStore, (s) => s.setUsers);

  useEffect(() => {
    if (data) setUsers(data); // Creates a stale duplicate of server state!
  }, [data, setUsers]);
}
```

```ts
// ✓ GOOD: Keep server data in TanStack Query; store only client selection IDs in Zustand
function useUsersPageViewModel() {
  const { data: users = [] } = useQuery({ queryKey: ["users"], queryFn: fetchUsers });
  const selectedIds = useStore(selectionStore, (s) => s.selectedIds);
  const toggleId = useStore(selectionStore, (s) => s.toggleId);

  return { users, selectedIds, onToggleUser: toggleId };
}
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Copying `useQuery` `data` into Zustand via `useEffect` | Creates two sources of truth; background refetches and optimistic rollbacks desync. | Keep server entities in TanStack Query; store only client-only `selectedIds` or UI flags in Zustand. |
| Modeling 5 modals with 5 separate booleans (`isAOpen`, `isBOpen`, ...) | Allows impossible states (two modals open at once) and leftover `targetId` bugs. | Use a single discriminated union `ActiveModal` (`{ type: "none" } \| { type: ... }`). |
| Storing URL-worthy filters (`?page=2&sort=asc`) in Zustand | Breaks browser Back button, deep linking, and shareable URLs. | Put shareable navigation/filter state in URL search params (`nuqs` or Router). |
| Putting a single dropdown's `isOpen` boolean in a global Zustand store | Unnecessary global coupling; breaks when two dropdowns render on the same page. | Keep single-component visual state in local `useState` inside `ui/`. |
| Importing `uiStore` inside `ui/ModalHost.tsx` | Violates `ui/` boundary; makes `ModalHost` untestable without store setup. | Read `uiStore` in `model/useModalViewModel.ts` and pass `{ activeModal, onClose }` props to `ui/`. |
| Firing `setTimeout` inside `pushToast` without cleanup | Orphaned timers fire in tests after unmount or double-fire in dev. | Manage auto-dismiss timers in `model/` `useEffect` with `clearTimeout` cleanup. |

---

## 5. React Internals: Beneath the Abstraction

When `uiStore` stores only `selectedIds: string[]` while TanStack Query owns `users: User[]`:
- Background refetches update TanStack Query's cache without touching `uiStore`.
- Selecting/deselecting a checkbox updates `uiStore` without refetching or cloning the `users` array.
- In React 19, `<Activity mode={isTabVisible ? "visible" : "hidden"}>` can also preserve local DOM/scroll state of hidden tabs without needing to hoist everything into Zustand.

---

## 6. Performance, Bundling & React Compiler

- **Toast Queue Cap**: Cap `toasts` length (e.g., `.slice(-5)`) in `pushToast` so an error storm cannot render 500 DOM nodes.
- **Minimal Re-renders**: Separate `activeModal` and `toasts` selectors in `model/` (`useStore(uiStore, s => s.activeModal)`) so pushing a toast never re-renders `<ModalHost>`.

---

## 7. Accessibility (a11y) & Usability

- **Toasts**: Use `aria-live="polite"` with `role="status"` for info/success, and `role="alert"` for urgent errors. Never steal keyboard focus for a toast!
- **Modals**: Render `ui/ModalHost` with `role="dialog"`, `aria-modal="true"`, `aria-labelledby`, Escape-key dismissal, and **restore focus** to the trigger element when `activeModal.type` returns to `"none"`.

---

## 8. Testing & Verification Patterns

```tsx
// ui/ToastViewport.test.tsx — Pure props-only UI test, zero Zustand
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { describe, it, expect, vi } from "vitest";
import { ToastViewport } from "./ToastViewport";

describe("ToastViewport (UI only)", () => {
  it("renders notifications and calls onDismiss", async () => {
    const onDismiss = vi.fn();
    render(
      <ToastViewport
        toasts={[{ id: "t1", tone: "success", message: "Saved draft" }]}
        onDismiss={onDismiss}
      />
    );

    expect(screen.getByRole("status")).toHaveTextContent("Saved draft");
    await userEvent.click(screen.getByRole("button", { name: /dismiss/i }));
    expect(onDismiss).toHaveBeenCalledWith("t1");
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React / Zustand Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17/18** | Teams often stored wizard/tab state in Zustand to survive tab unmounts. | Still valid for multi-step drafts; React 19.2 `<Activity>` also handles hidden tab state. |
| **React 19.3 + Zustand v5.1** | TanStack Query v5 owns server state; `nuqs` v2 owns URL state; Zustand v5 owns pure client UI state. | Audit existing stores and delete any server-data mirrors (`setUsers`, `setOrders`). |

---

## 10. Security & Hardening

- **Sanitized Toast Messages**: Never interpolate raw HTML or unsanitized server stack traces into `pushToast({ message })`—render plain text in JSX (`<span>{toast.message}</span>`) and map internal error codes to safe user-facing copy in `model/`.

---

## 11. Real-World Case Study

A B2B billing dashboard had a 1,400-line `appStore.ts` containing fetched invoices, pagination page numbers, modal booleans, and toast arrays. Users constantly saw stale invoice totals after mutations, and the Back button didn't work on filtered tables. Splitting state by ownership—moving invoices to TanStack Query (`api/` + `model/`), pagination/filters to URL search params (`nuqs`), and reducing Zustand strictly to a 60-line `uiStore` (modals + toasts + row selection)—cut state-related bugs by over 80%.

---

## 12. Interview Q&A

<details>
<summary>1. Why should you never copy TanStack Query server data into a Zustand store?</summary>

TanStack Query already manages caching, background refetching, deduplication, and stale-while-revalidate lifecycles. Copying that data into Zustand creates a second source of truth that goes stale and requires manual synchronization.

</details>

<details>
<summary>2. What state *does* belong in a Zustand UI store?</summary>

Shared client-only state that isn't URL-worthy and isn't owned by a single component: modal queues, toast notifications, multi-step wizard drafts, sidebar/panel layout, and client-side multi-select IDs.

</details>

<details>
<summary>3. Why model modal state as a discriminated union instead of multiple booleans?</summary>

A discriminated union (`{ type: "none" } | { type: "confirm-delete"; itemId: string }`) makes impossible states (two modals open at once, or `isOpen: true` with `itemId: null`) unrepresentable in TypeScript.

</details>

<details>
<summary>4. Should a single `<Dropdown>`'s `isOpen` state live in Zustand?</summary>

No. Local visual state used by one component belongs in React's `useState` inside that `ui/` component.

</details>

<details>
<summary>5. Where should URL-shareable table filters and pagination live?</summary>

In URL search params (e.g., via `nuqs` or Router search params) so browser Back/Forward navigation and link sharing work automatically.

</details>

<details>
<summary>6. How do you trigger a toast from a TanStack Query mutation without prop-drilling?</summary>

Call `uiStore.getState().pushToast(...)` inside the mutation's `onSuccess` / `onError` callback in `model/`, while `ui/ToastViewport` receives `toasts` via `useToastViewportViewModel()`.

</details>

<details>
<summary>7. What ARIA attributes should a Toast viewport use?</summary>

Wrap the viewport in `aria-live="polite"`, use `role="status"` for informational/success toasts, and `role="alert"` for urgent errors—without stealing keyboard focus.

</details>

<details>
<summary>8. How do you prevent a toast `setTimeout` from leaking in tests or StrictMode?</summary>

Manage the auto-dismiss timer inside a `model/` `useEffect` that returns `() => clearTimeout(timer)` on cleanup.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Model a Discriminated Union Wizard State in `domain/`</summary>

Define a 3-step checkout wizard union (`"shipping" | "payment" | "review"`) where each step carries only its valid data.

**Solution:**
```ts
// domain/checkoutWizard.ts
export type CheckoutWizardStep =
  | { step: "shipping"; address: string }
  | { step: "payment"; address: string; cardLast4: string }
  | { step: "review"; address: string; cardLast4: string; agreed: boolean };
```

</details>

<details>
<summary>Exercise 2 (Easy): Cap Toast Queue Length at 5 in `uiStore`</summary>

Update `pushToast` so only the 5 most recent toasts are kept in state.

**Solution:**
```ts
// state/cappedToast.ts
import type { ToastItem } from "../domain/uiTypes";

export function appendCappedToast(toasts: ToastItem[], next: ToastItem, max = 5): ToastItem[] {
  const updated = [...toasts, next];
  return updated.length > max ? updated.slice(updated.length - max) : updated;
}
```

</details>

<details>
<summary>Exercise 3 (Medium): Build a `model/useModalViewModel.ts` and Pure `ui/ConfirmDeleteDialog.tsx`</summary>

Wire `activeModal` from `uiStore` to a pure dialog component that renders only when `activeModal.type === "confirm-delete"`.

**Solution:**
```ts
// model/useConfirmDeleteViewModel.ts
import { useStore } from "zustand";
import { uiStore } from "../state/uiStore";

export function useConfirmDeleteViewModel(onConfirmDelete: (id: string) => void) {
  const activeModal = useStore(uiStore, (s) => s.activeModal);
  const closeModal = useStore(uiStore, (s) => s.closeModal);

  if (activeModal.type !== "confirm-delete") {
    return { isOpen: false as const, itemName: "", onCancel: closeModal, onConfirm: () => {} };
  }

  return {
    isOpen: true as const,
    itemName: activeModal.itemName,
    onCancel: closeModal,
    onConfirm: () => {
      onConfirmDelete(activeModal.itemId);
      closeModal();
    },
  };
}
```

```tsx
// ui/ConfirmDeleteDialog.tsx
interface ConfirmDeleteDialogProps {
  isOpen: boolean;
  itemName: string;
  onCancel: () => void;
  onConfirm: () => void;
}

export function ConfirmDeleteDialog({ isOpen, itemName, onCancel, onConfirm }: ConfirmDeleteDialogProps) {
  if (!isOpen) return null;
  return (
    <div role="dialog" aria-modal="true" aria-labelledby="confirm-del-title">
      <h2 id="confirm-del-title">Delete {itemName}?</h2>
      <button type="button" onClick={onCancel}>Cancel</button>
      <button type="button" onClick={onConfirm}>Delete</button>
    </div>
  );
}
```

</details>

<details>
<summary>Exercise 4 (Medium): Multi-Select Client Store Paired with Server Items</summary>

Create `selectionStore` (`selectedIds: Set<string>` or `string[]`, `toggle`, `clear`) and a `model/` helper computing `selectedItems` from TanStack Query `items`.

**Solution:**
```ts
// state/selectionStore.ts
import { createStore } from "zustand/vanilla";

export const selectionStore = createStore<{
  selectedIds: string[];
  toggle: (id: string) => void;
  clear: () => void;
}>()((set) => ({
  selectedIds: [],
  toggle: (id) =>
    set((s) => ({
      selectedIds: s.selectedIds.includes(id)
        ? s.selectedIds.filter((x) => x !== id)
        : [...s.selectedIds, id],
    })),
  clear: () => set({ selectedIds: [] }),
}));
```

</details>

<details>
<summary>Exercise 5 (Hard): Promise-Based `confirmAction()` Helper Using `uiStore`</summary>

Implement `requestConfirmation(itemId, itemName): Promise<boolean>` that opens the confirm modal and resolves `true`/`false` when the user confirms or cancels.

**Solution:**
```ts
// model/confirmHelper.ts
import { uiStore } from "../state/uiStore";

let pendingResolve: ((confirmed: boolean) => void) | null = null;

export function requestDeleteConfirmation(itemId: string, itemName: string): Promise<boolean> {
  if (pendingResolve) pendingResolve(false);
  uiStore.getState().openModal({ type: "confirm-delete", itemId, itemName });
  return new Promise((resolve) => {
    pendingResolve = resolve;
  });
}

export function resolveDeleteConfirmation(confirmed: boolean): void {
  uiStore.getState().closeModal();
  pendingResolve?.(confirmed);
  pendingResolve = null;
}
```

</details>

<details>
<summary>Exercise 6 (Hard): Test `useToastViewportViewModel` Auto-Dismiss Timer with Vitest Fake Timers</summary>

Use `vi.useFakeTimers()` to verify the oldest toast is dismissed after `4000ms`.

**Solution:**
```ts
// model/useToastViewportViewModel.test.ts
import { renderHook, act } from "@testing-library/react";
import { describe, it, expect, vi, beforeEach, afterEach } from "vitest";
import { uiStore } from "../state/uiStore";
import { useToastViewportViewModel } from "./useToastViewportViewModel";

describe("useToastViewportViewModel auto-dismiss", () => {
  beforeEach(() => {
    vi.useFakeTimers();
    uiStore.setState(uiStore.getInitialState(), true);
  });
  afterEach(() => {
    vi.useRealTimers();
  });

  it("dismisses toast after 4000ms", () => {
    const { result } = renderHook(() => useToastViewportViewModel(4000));
    act(() => {
      uiStore.getState().pushToast({ tone: "info", message: "Hello" });
    });
    expect(result.current.toasts).toHaveLength(1);

    act(() => {
      vi.advanceTimersByTime(4000);
    });
    expect(result.current.toasts).toHaveLength(0);
  });
});
```

</details>

---

**Navigation:** [← Previous: Selector Pitfalls and Cross-Tab Sync](./20-selector-pitfalls-and-cross-tab-sync.md) | [Module Index](./README.md) | Next: —
