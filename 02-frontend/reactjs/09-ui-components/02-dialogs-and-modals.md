# Dialogs and Modals

- **Topic**: `09-ui-components`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Radix `Dialog` / `AlertDialog` and `vaul` (`Drawer`) mount content lazily into a portal only while `open` is `true`, keeping closed dialogs nearly zero-cost; React Compiler 1.0 memoizes dialog trigger and action callbacks.

---

## 1. Concept Overview

A modal dialog interrupts the current workflow to capture focused input or confirmation. A raw centered `<div>` fails accessibility and usability in six critical ways: it does not trap focus, restore focus on close, handle `Esc`, lock background scroll, mark the background `inert` for screen readers, or escape parent `overflow: hidden` stacking contexts.

**Radix UI `Dialog`** (and `AlertDialog` / `Sheet` / `vaul` `Drawer`) handles all of these WAI-ARIA mechanics automatically. In our layered architecture, **dialog open state that coordinates with async mutations, row selection, or URL/Zustand state lives in `model/` or `state/`**, while the dialog markup itself remains a purely presentational `ui/` component receiving `{ open, onOpenChange, isSubmitting, onConfirm }`.

```text
  model/ (useDeleteProjectViewModel)
    ├── state: selectedProject, isConfirmOpen, isDeleting
    └── actions: requestDelete(id), cancel(), confirmDelete()
          │
          ▼ (props in, events out)
  ui/ (DeleteProjectDialog) ──▶ Radix AlertDialog (Portal + Focus Trap + Inert Background)
```

---

## 2. Key Mechanics & Architecture

### Lifecycle When a Dialog Opens and Closes

1. Trigger activates (or `open` prop becomes `true`).
2. `DialogContent` mounts into a `ReactDOM.createPortal` at `document.body`.
3. Background scroll is locked and sibling DOM nodes are marked `aria-hidden="true"` / `inert`.
4. Focus moves into `DialogContent` (first focusable element, or Cancel in `AlertDialog`).
5. `Tab` / `Shift+Tab` cycle strictly inside the dialog.
6. `Esc`, overlay click (for `Dialog`), or `DialogClose` invokes `onOpenChange(false)`.
7. Content unmounts and focus returns to the trigger element.

### `Dialog` vs. `AlertDialog` vs. `Sheet` / `Drawer`

| Primitive | Use Case | Overlay Click Closes? | Initial Focus | ARIA Role |
| :--- | :--- | :--- | :--- | :--- |
| **`Dialog`** | Forms, settings, detail editors | Yes | First focusable | `dialog` |
| **`AlertDialog`** | Irreversible / destructive confirmations | **No** | Cancel button | `alertdialog` |
| **`Sheet` / `Drawer`** | Side filter panels, mobile bottom sheets (`vaul`) | Yes | First focusable | `dialog` |

### Technical Characteristics Table

| Characteristic | Behavior in Radix Dialog + React 19 |
| :--- | :--- |
| **Execution Phase** | Portal target attaches in commit phase; focus-trap & `aria-hidden` side effects run in layout/effect phases. |
| **Batching Semantics** | `onOpenChange(false)` and parent state resets batch into a single React 19 commit. |
| **StrictMode Behavior** | Radix effect cleanups restore `body` scroll lock and `aria-hidden` safely under double-mount. |
| **React Compiler Impact** | Compiler 1.0 memoizes `DialogContent` children when parent props (`open`, `isSubmitting`) do not change. |

---

## 3. Real-World Code Examples

### Basic: Presentational Confirmation Dialog (`ui/`)

Accept `open`, `onOpenChange`, `projectName`, `isDeleting`, and `onConfirm` as props—zero `useMutation` or store imports inside `ui/`.

```tsx
// src/features/projects/ui/DeleteProjectDialog.tsx
import {
  AlertDialog,
  AlertDialogAction,
  AlertDialogCancel,
  AlertDialogContent,
  AlertDialogDescription,
  AlertDialogFooter,
  AlertDialogHeader,
  AlertDialogTitle,
} from "../../../shared/ui/AlertDialog";

export interface DeleteProjectDialogProps {
  open: boolean;
  projectName: string;
  isDeleting: boolean;
  onOpenChange: (open: boolean) => void;
  onConfirm: () => void;
}

export function DeleteProjectDialog({
  open,
  projectName,
  isDeleting,
  onOpenChange,
  onConfirm,
}: DeleteProjectDialogProps) {
  return (
    <AlertDialog open={open} onOpenChange={onOpenChange}>
      <AlertDialogContent>
        <AlertDialogHeader>
          <AlertDialogTitle>Delete {projectName}?</AlertDialogTitle>
          <AlertDialogDescription>
            This action permanently removes the project and cannot be undone.
          </AlertDialogDescription>
        </AlertDialogHeader>
        <AlertDialogFooter>
          <AlertDialogCancel disabled={isDeleting}>Cancel</AlertDialogCancel>
          <AlertDialogAction disabled={isDeleting} onClick={onConfirm}>
            {isDeleting ? "Deleting..." : "Delete"}
          </AlertDialogAction>
        </AlertDialogFooter>
      </AlertDialogContent>
    </AlertDialog>
  );
}
```

### Realistic: View-Model Coordinating Row Menu + Async Delete (`model/`)

Lifting `targetProject` state into `model/` avoids mounting one dialog per table row and prevents the menu-unmount trap.

```ts
// src/features/projects/model/useDeleteProjectViewModel.ts
import { useState } from "react";
import { useMutation, useQueryClient } from "@tanstack/react-query";
import type { ProjectsApiClient } from "../api/projectsApi";

export interface ProjectSummary {
  id: string;
  name: string;
}

export function useDeleteProjectViewModel(api: ProjectsApiClient) {
  const queryClient = useQueryClient();
  const [target, setTarget] = useState<ProjectSummary | null>(null);

  const mutation = useMutation({
    mutationFn: (id: string) => api.deleteProject(id),
    onSuccess: async () => {
      await queryClient.invalidateQueries({ queryKey: ["projects"] });
      setTarget(null); // Close only after async deletion succeeds
    },
  });

  return {
    dialogProps: {
      open: target !== null,
      projectName: target?.name ?? "",
      isDeleting: mutation.isPending,
      onOpenChange: (open: boolean) => {
        if (!open && !mutation.isPending) setTarget(null);
      },
      onConfirm: () => {
        if (target) mutation.mutate(target.id);
      },
    },
    requestDelete: (project: ProjectSummary) => setTarget(project),
  };
}
```

### Edge Case: Mobile Bottom Sheet with `vaul` (`shared/ui/`)

`vaul` provides gesture-driven swipe-to-dismiss drawers on touch devices while preserving Radix-grade focus trapping and ARIA dialog semantics.

```tsx
// src/shared/ui/MobileDrawer.tsx
import type { ReactNode } from "react";
import { Drawer } from "vaul";

export interface MobileDrawerProps {
  open: boolean;
  onOpenChange: (open: boolean) => void;
  title: string;
  children: ReactNode;
}

export function MobileDrawer({ open, onOpenChange, title, children }: MobileDrawerProps) {
  return (
    <Drawer.Root open={open} onOpenChange={onOpenChange}>
      <Drawer.Portal>
        <Drawer.Overlay className="fixed inset-0 bg-black/40" />
        <Drawer.Content className="fixed inset-x-0 bottom-0 rounded-t-2xl bg-background p-6">
          <Drawer.Title className="text-base font-semibold">{title}</Drawer.Title>
          <div className="mt-4">{children}</div>
        </Drawer.Content>
      </Drawer.Portal>
    </Drawer.Root>
  );
}
```

### Failure Mode & Fix: Nesting `<Dialog>` Inside `<DropdownMenuItem>`

```tsx
// Failure: When DropdownMenuItem is selected, the menu closes and unmounts,
// immediately destroying the nested AlertDialog before the user can confirm!
<DropdownMenuContent>
  <AlertDialog>
    <AlertDialogTrigger asChild>
      <DropdownMenuItem>Delete</DropdownMenuItem>
    </AlertDialogTrigger>
    <AlertDialogContent>{/* unmounts immediately! */}</AlertDialogContent>
  </AlertDialog>
</DropdownMenuContent>

// Fix: Keep AlertDialog as a sibling outside DropdownMenu;
// menu item calls onRequestDelete(project) in model/.
```

```text
Failure sequence: Click "Delete" -> DropdownMenu closes -> MenuContent unmounts -> Nested Dialog unmounts
Fixed sequence:   Click "Delete" -> DropdownMenu closes -> onRequestDelete() sets target -> Sibling AlertDialog opens
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Nesting `<Dialog>` inside `<DropdownMenuItem>` | Closing the menu unmounts `DropdownMenuContent` and its children | Render a single sibling `<Dialog>` controlled by `model/` state |
| Calling `useMutation` or `fetch` inside `DeleteDialog.tsx` | Violates `ui/` layer boundary; makes dialog impossible to unit-test without providers | Inject `isDeleting` and `onConfirm` from `use*ViewModel` |
| Omitting `DialogTitle` | Fails WAI-ARIA `aria-labelledby` requirement; Radix logs a dev warning | Always render `<DialogTitle>` (use `className="sr-only"` if visually hidden) |
| Closing the dialog *before* `await api.save()` completes | Hides validation/network errors from the user | Close inside `onSuccess` after the async mutation resolves |
| Rendering 500 controlled `<Dialog>` instances inside a table | Duplicates state/event wiring per row | Lift one dialog above the table and store `selectedItem` in `model/` |
| Allowing long dialog bodies without scroll constraints | Clips footer action buttons on small viewports | Constrain `DialogContent` with `max-h-[85vh] overflow-y-auto` |

---

## 5. React Internals: Beneath the Abstraction

Even though `DialogContent` portals to `document.body` via `ReactDOM.createPortal`, **React events still bubble through the React Fiber tree, not the DOM tree**. That means clicking a `<button>` inside a portaled dialog inside a `<form>` will bubble `onClick` and `onSubmit` to ancestor React components! Always place `<form>` *inside* `DialogContent` (or call `e.stopPropagation()` if a dialog is intentionally rendered inside a parent form) to prevent accidental outer form submissions.

---

## 6. Performance, Bundling & React Compiler

- **Lazy mounting**: Radix `DialogContent` does not mount its children until `open` is `true`, so closed dialogs have minimal memory footprint.
- **Unmounting resets local state**: Because content unmounts on close, ephemeral form inputs reset automatically. If you must preserve expensive child state while hidden, consider React 19.2's `<Activity mode={open ? "visible" : "hidden"}>` inside `forceMount` rather than keeping invisible DOM nodes active.
- **React Compiler 1.0**: Automatically stabilizes `onOpenChange` and `onConfirm` callbacks passed from `model/` to `ui/`.

---

## 7. Accessibility (a11y) & Usability

- **Required labels**: `DialogTitle` binds `aria-labelledby`; `DialogDescription` binds `aria-describedby`.
- **Focus restoration**: When `open` transitions from `true` to `false`, Radix restores focus to the trigger element. When opening from a `DropdownMenuItem`, verify focus returns to the menu trigger button rather than `document.body` (WCAG 2.2 SC 2.4.3 Focus Order).
- **Cancel-first focus**: `AlertDialog` intentionally focuses `AlertDialogCancel` first so an accidental `Enter` keystroke does not execute a destructive action.

---

## 8. Testing & Verification Patterns

Test `ui/` dialogs with props only—zero query clients or routers required:

```tsx
// src/features/projects/ui/DeleteProjectDialog.test.tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { describe, expect, it, vi } from "vitest";
import { DeleteProjectDialog } from "./DeleteProjectDialog";

describe("DeleteProjectDialog", () => {
  it("renders accessible alertdialog and triggers onConfirm", async () => {
    const user = userEvent.setup();
    const onConfirm = vi.fn();

    render(
      <DeleteProjectDialog
        open={true}
        projectName="Billing API"
        isDeleting={false}
        onOpenChange={vi.fn()}
        onConfirm={onConfirm}
      />,
    );

    expect(screen.getByRole("alertdialog", { name: /Delete Billing API/i })).toBeInTheDocument();
    await user.click(screen.getByRole("button", { name: "Delete" }));
    expect(onConfirm).toHaveBeenCalledTimes(1);
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `forwardRef` required on `DialogContent` / `DialogOverlay` wrappers | Required `Modal` portal workarounds for SSR |
| **React 18** | `useId()` enabled deterministic `aria-labelledby` / `aria-describedby` across SSR | Compatible with Radix Dialog v1 |
| **React 19** | `ref` passed as regular prop to `DialogContent`; `<Activity>` (19.2) aids state preservation | Remove `forwardRef` from `shared/ui/Dialog.tsx` wrappers |

---

## 10. Security & Hardening

- **Backdrop clickjacking / UI redressing**: Never render sensitive confirmation dialogs inside third-party iframes; use `X-Frame-Options: DENY` or CSP `frame-ancestors 'none'`.
- **Sanitized dynamic titles**: Render `projectName` as React JSX text (`{projectName}`), never via `dangerouslySetInnerHTML`, to prevent XSS when displaying user-created entity names inside `DialogTitle`.

---

## 11. Real-World Case Study

In a multi-tenant cloud console, every row in a 200-item resource table originally rendered its own `<DeleteResourceModal>` with an embedded `useDeleteResourceMutation()` hook. Moving the mutation and `targetResource` state into `useResourceListViewModel` (`model/`) and rendering a single `<DeleteResourceDialog>` (`ui/`) cut row mount time by 35% and eliminated a bug where closing the row menu unmounted the confirmation modal.

---

## 12. Interview Q&A

<details>
<summary>1. Why does Radix `Dialog` portal into `document.body`?</summary>
Portaling escapes ancestor `overflow: hidden`, `transform`, and `z-index` stacking contexts so the backdrop and dialog reliably cover the entire viewport.
</details>

<details>
<summary>2. What happens to React synthetic events inside a portaled dialog?</summary>
React events bubble through the **React component tree**, not the DOM tree. A `<form>` inside a dialog nested under an outer `<form>` in React will still bubble `onSubmit` to the outer form unless stopped or separated.
</details>

<details>
<summary>3. When should you choose `AlertDialog` over `Dialog`?</summary>
Use `AlertDialog` for irreversible or destructive confirmations where overlay clicks must not dismiss the modal and initial focus should land on `Cancel` rather than the primary action.
</details>

<details>
<summary>4. Why does nesting a `<Dialog>` inside a `<DropdownMenuItem>` fail?</summary>
Selecting a menu item closes the menu and unmounts `DropdownMenuContent`, which immediately unmounts the nested dialog. Lift the dialog outside the menu as a sibling controlled by `model/` state.
</details>

<details>
<summary>5. How should async mutations interact with `open` state?</summary>
Keep `open` controlled in `model/` and close the dialog in `onSuccess` after the mutation resolves. Disable close/submit controls while `isPending` is true so errors remain visible if the request fails.
</details>

<details>
<summary>6. Why is `DialogTitle` mandatory even if the visual design omits a header?</summary>
Screen readers rely on `aria-labelledby` pointing to `DialogTitle` to announce the dialog's purpose. Use `className="sr-only"` to hide it visually while keeping it accessible.
</details>

<details>
<summary>7. How does `vaul` differ from standard `Dialog`?</summary>
`vaul` builds on Radix Dialog primitives to add touch-friendly drag-to-dismiss gestures and snap points for mobile bottom sheets.
</details>

<details>
<summary>8. How do you prevent rendering 100 dialog instances in a data table?</summary>
Store `selectedRowId` in `model/` (or `state/`) and render a single `<Dialog>` sibling outside the table rows.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Build a Presentational `ConfirmModal` Component</summary>
Create a props-only `ConfirmModal` in `shared/ui/` with `title`, `description`, `open`, `onOpenChange`, and `onConfirm`.

```tsx
import {
  AlertDialog, AlertDialogAction, AlertDialogCancel, AlertDialogContent,
  AlertDialogDescription, AlertDialogFooter, AlertDialogHeader, AlertDialogTitle,
} from "./AlertDialog";

export function ConfirmModal({
  open,
  title,
  description,
  onOpenChange,
  onConfirm,
}: {
  open: boolean;
  title: string;
  description: string;
  onOpenChange: (open: boolean) => void;
  onConfirm: () => void;
}) {
  return (
    <AlertDialog open={open} onOpenChange={onOpenChange}>
      <AlertDialogContent>
        <AlertDialogHeader>
          <AlertDialogTitle>{title}</AlertDialogTitle>
          <AlertDialogDescription>{description}</AlertDialogDescription>
        </AlertDialogHeader>
        <AlertDialogFooter>
          <AlertDialogCancel>Cancel</AlertDialogCancel>
          <AlertDialogAction onClick={onConfirm}>Confirm</AlertDialogAction>
        </AlertDialogFooter>
      </AlertDialogContent>
    </AlertDialog>
  );
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Add a Visually Hidden `DialogTitle` for an Image Lightbox</summary>
Ensure an image preview modal remains WCAG-compliant without a visible header.

```tsx
import { Dialog, DialogContent, DialogTitle } from "../shared/ui/Dialog";

export function ImageLightbox({
  open,
  src,
  alt,
  onOpenChange,
}: {
  open: boolean;
  src: string;
  alt: string;
  onOpenChange: (open: boolean) => void;
}) {
  return (
    <Dialog open={open} onOpenChange={onOpenChange}>
      <DialogContent className="max-w-3xl p-2">
        <DialogTitle className="sr-only">{alt}</DialogTitle>
        <img src={src} alt={alt} className="max-h-[80vh] w-full object-contain" />
      </DialogContent>
    </Dialog>
  );
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Lift Dialog State Out of a Row Action Menu</summary>
Implement a `RowActions` presentational component that delegates `onEdit` and `onDelete` instead of nesting dialogs.

```tsx
import { Button } from "../../../shared/ui/Button";
import {
  DropdownMenu, DropdownMenuContent, DropdownMenuItem, DropdownMenuTrigger,
} from "../../../shared/ui/DropdownMenu";

export function RowActions({
  onEdit,
  onDelete,
}: {
  onEdit: () => void;
  onDelete: () => void;
}) {
  return (
    <DropdownMenu>
      <DropdownMenuTrigger asChild>
        <Button variant="ghost" size="icon" aria-label="Row actions">...</Button>
      </DropdownMenuTrigger>
      <DropdownMenuContent align="end">
        <DropdownMenuItem onSelect={onEdit}>Edit</DropdownMenuItem>
        <DropdownMenuItem onSelect={onDelete}>Delete</DropdownMenuItem>
      </DropdownMenuContent>
    </DropdownMenu>
  );
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Prevent Closing During an Active Mutation</summary>
Guard `onOpenChange` in `model/` so `Esc` or overlay clicks do not dismiss a form dialog while `isPending` is true.

```ts
export function createGuardedOpenChange(
  isPending: boolean,
  setOpen: (open: boolean) => void,
) {
  return (nextOpen: boolean) => {
    if (!nextOpen && isPending) return;
    setOpen(nextOpen);
  };
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Build a View-Model Managing Multiple Modal Modes</summary>
Model `"create" | "edit" | "delete" | null` using a single discriminated union in `model/` instead of three separate booleans.

```ts
import { useState } from "react";

export type ModalState =
  | { kind: "closed" }
  | { kind: "create" }
  | { kind: "edit"; itemId: string }
  | { kind: "delete"; itemId: string };

export function useItemModalViewModel() {
  const [modal, setModal] = useState<ModalState>({ kind: "closed" });
  return {
    modal,
    openCreate: () => setModal({ kind: "create" }),
    openEdit: (itemId: string) => setModal({ kind: "edit", itemId }),
    openDelete: (itemId: string) => setModal({ kind: "delete", itemId }),
    close: () => setModal({ kind: "closed" }),
  };
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Test Focus Restoration and `Esc` Dismissal</summary>
Verify in Vitest + Testing Library that pressing `Escape` calls `onOpenChange(false)`.

```tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { describe, expect, it, vi } from "vitest";
import { Dialog, DialogContent, DialogTitle } from "./Dialog";

describe("Dialog keyboard dismissal", () => {
  it("calls onOpenChange(false) when Escape is pressed", async () => {
    const user = userEvent.setup();
    const onOpenChange = vi.fn();
    render(
      <Dialog open={true} onOpenChange={onOpenChange}>
        <DialogContent>
          <DialogTitle>Settings</DialogTitle>
        </DialogContent>
      </Dialog>,
    );
    expect(screen.getByRole("dialog", { name: "Settings" })).toBeInTheDocument();
    await user.keyboard("{Escape}");
    expect(onOpenChange).toHaveBeenCalledWith(false);
  });
});
```
</details>

---

**Navigation:** [← Previous: Component Variants](./01-component-variants.md) | [Module Index](./README.md) | [Next: Dropdowns and Menus →](./03-dropdowns-and-menus.md)
