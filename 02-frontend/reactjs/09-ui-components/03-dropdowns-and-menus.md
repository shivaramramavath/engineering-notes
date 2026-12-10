# Dropdowns and Menus

- **Topic**: `09-ui-components`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Radix `DropdownMenu`, `Select`, `Popover`, and `ContextMenu` share `@radix-ui/react-popper` / `@floating-ui/react-dom` collision logic; React Compiler 1.0 auto-memoizes `onSelect` and `onValueChange` callbacks.

---

## 1. Concept Overview

"Dropdown" is an umbrella term for four distinct interaction patterns with different WAI-ARIA roles, keyboard models, and state requirements:

| Component | Purpose | Holds a Value? | Keyboard Model |
| :--- | :--- | :--- | :--- |
| **`DropdownMenu`** | List of **actions** (Edit, Duplicate, Export) | No — items run callbacks | Arrow keys + typeahead + `Esc` |
| **`Select`** | Choosing **one value** from a fixed list | Yes (`value` / `onValueChange`) | Arrow keys + typeahead |
| **`Popover`** | Arbitrary floating content (filters, date picker) | Whatever you place inside | `Tab` cycles through controls |
| **`ContextMenu`** | Actions on right-click / long-press | No — mirrors `DropdownMenu` | Arrow keys + `Esc` |

The decision rule: **Does picking an option change a value, or trigger an action?** Value → `Select`. Action → `DropdownMenu`. Free-form controls → `Popover`.

In our layered architecture, **selected values, filter state, and navigation/mutation callbacks live in `model/` or `state/`**, while `ui/` renders purely presentational menu/select components (props in, events out).

```text
  model/ (useToolbarViewModel)
    ├── state: sortOrder, showArchived
    └── actions: onSortChange, onToggleArchived, onExport
          │
          ▼ (props in, events out)
  ui/ (ToolbarMenu) ──▶ Radix DropdownMenu / Select (Roving Focus + Typeahead + Popper)
```

---

## 2. Key Mechanics & Architecture

### Action vs. Value Semantics

- **`DropdownMenuItem` uses `onSelect`, not `onClick`**: `onSelect` fires consistently for pointer clicks, `Enter`, and `Space`, and automatically closes the menu unless `e.preventDefault()` is called (useful for `DropdownMenuCheckboxItem`).
- **`Select` uses `onValueChange(value: string)`**: Unlike native `<select>`, Radix `Select` does not emit a DOM `ChangeEvent`. Convert numeric/enum values in `model/` or `domain/`.
- **`asChild` for links and triggers**: Wrap router `<Link>` in `<DropdownMenuItem asChild>` so middle-click and "Open in new tab" work natively.

### Technical Characteristics Table

| Characteristic | Behavior in Radix Menus & Selects + React 19 |
| :--- | :--- |
| **Execution Phase** | Popper positioning runs in layout/effect phase after portal mount; menu items render only when open. |
| **Batching Semantics** | `onSelect` / `onValueChange` updates in `model/` batch with menu close transitions in React 19. |
| **StrictMode Behavior** | Safe under double-invocation; Radix cleans up document pointer/key listeners on unmount. |
| **React Compiler Impact** | Compiler 1.0 memoizes `DropdownMenuItem` and `SelectItem` subtrees when props are unchanged. |

---

## 3. Real-World Code Examples

### Basic: Presentational Action Menu (`ui/`)

Zero router hooks or store imports inside `ui/`: pass `onExport`, `onToggleArchived`, and `sortOrder` as props.

```tsx
// src/features/tasks/ui/TaskViewMenu.tsx
import { Button } from "../../../shared/ui/Button";
import {
  DropdownMenu,
  DropdownMenuCheckboxItem,
  DropdownMenuContent,
  DropdownMenuItem,
  DropdownMenuLabel,
  DropdownMenuRadioGroup,
  DropdownMenuRadioItem,
  DropdownMenuSeparator,
  DropdownMenuTrigger,
} from "../../../shared/ui/DropdownMenu";

export type SortOrder = "newest" | "oldest";

export interface TaskViewMenuProps {
  sortOrder: SortOrder;
  showArchived: boolean;
  onSortOrderChange: (next: SortOrder) => void;
  onShowArchivedChange: (next: boolean) => void;
  onExportCsv: () => void;
}

export function TaskViewMenu({
  sortOrder,
  showArchived,
  onSortOrderChange,
  onShowArchivedChange,
  onExportCsv,
}: TaskViewMenuProps) {
  return (
    <DropdownMenu>
      <DropdownMenuTrigger asChild>
        <Button variant="outline" size="sm">View Options</Button>
      </DropdownMenuTrigger>
      <DropdownMenuContent align="end" sideOffset={4}>
        <DropdownMenuLabel>Sort By</DropdownMenuLabel>
        <DropdownMenuRadioGroup
          value={sortOrder}
          onValueChange={(v) => onSortOrderChange(v as SortOrder)}
        >
          <DropdownMenuRadioItem value="newest">Newest</DropdownMenuRadioItem>
          <DropdownMenuRadioItem value="oldest">Oldest</DropdownMenuRadioItem>
        </DropdownMenuRadioGroup>
        <DropdownMenuSeparator />
        <DropdownMenuCheckboxItem
          checked={showArchived}
          onCheckedChange={onShowArchivedChange}
          onSelect={(e) => e.preventDefault()}
        >
          Show archived
        </DropdownMenuCheckboxItem>
        <DropdownMenuSeparator />
        <DropdownMenuItem onSelect={onExportCsv}>Export CSV</DropdownMenuItem>
      </DropdownMenuContent>
    </DropdownMenu>
  );
}
```

### Realistic: View-Model Wiring Zustand Preferences + Select (`state/` + `model/` + `ui/`)

Store UI preferences in `state/` (Zustand v5) and expose props via `model/`:

```ts
// src/features/tasks/state/useTaskPrefsStore.ts
import { create } from "zustand";

interface TaskPrefsState {
  sortOrder: "newest" | "oldest";
  showArchived: boolean;
  setSortOrder: (sortOrder: "newest" | "oldest") => void;
  setShowArchived: (showArchived: boolean) => void;
}

export const useTaskPrefsStore = create<TaskPrefsState>((set) => ({
  sortOrder: "newest",
  showArchived: false,
  setSortOrder: (sortOrder) => set({ sortOrder }),
  setShowArchived: (showArchived) => set({ showArchived }),
}));
```

```tsx
// src/features/tasks/ui/RoleSelect.tsx (Presentational Select, React 19 ref prop)
import type { Ref } from "react";
import {
  Select,
  SelectContent,
  SelectItem,
  SelectTrigger,
  SelectValue,
} from "../../../shared/ui/Select";

export interface RoleOption {
  value: string;
  label: string;
}

export interface RoleSelectProps {
  value: string;
  options: readonly RoleOption[];
  onValueChange: (value: string) => void;
  triggerRef?: Ref<HTMLButtonElement>;
}

export function RoleSelect({ value, options, onValueChange, triggerRef }: RoleSelectProps) {
  return (
    <Select value={value} onValueChange={onValueChange}>
      <SelectTrigger ref={triggerRef} className="w-48" aria-label="Member role">
        <SelectValue placeholder="Choose a role" />
      </SelectTrigger>
      <SelectContent>
        {options.map((opt) => (
          <SelectItem key={opt.value} value={opt.value}>
            {opt.label}
          </SelectItem>
        ))}
      </SelectContent>
    </Select>
  );
}
```

### Edge Case: `ContextMenu` Must Mirror Visible Actions

Right-click `ContextMenu` is undiscoverable on touch and keyboard-only setups. Always expose the exact same callbacks in a visible `DropdownMenu` trigger button.

### Failure Mode & Fix: Missing `asChild` on Custom Trigger

```tsx
// Failure: Renders <button><button>Actions</button></button> — invalid HTML & broken click/focus!
<DropdownMenuTrigger>
  <Button variant="ghost">Actions</Button>
</DropdownMenuTrigger>

// Fix: asChild merges trigger ARIA props and ref directly onto <Button>.
<DropdownMenuTrigger asChild>
  <Button variant="ghost">Actions</Button>
</DropdownMenuTrigger>
```

```text
Failure DOM: <button aria-haspopup="menu"><button>Actions</button></button>
Fixed DOM:   <button aria-haspopup="menu" class="...">Actions</button>
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Using `Select` for actions like "Delete" or "Duplicate" | `role="listbox"` expects value selection, confusing assistive tech | Use `DropdownMenu` for actions and `Select` for values |
| Using `DropdownMenu` for 300+ searchable countries | No text filter input; renders all items eagerly | Use a `Popover` + `cmdk` Combobox ([05-command-palette](./05-command-palette.md)) |
| Importing `useTaskPrefsStore` inside `TaskViewMenu.tsx` | Violates `ui/` layer boundary | Subscribe in `model/` with `useShallow` and pass props to `ui/` |
| Using `onClick` instead of `onSelect` on `DropdownMenuItem` | Inconsistent keyboard `Enter`/`Space` handling and menu close timing | Always bind `onSelect` (use `e.preventDefault()` to keep open) |
| Calling RHF `register()` on Radix `Select` | `Select` is controlled via `value` + `onValueChange`, not native `ref.value` | Wire `useController` in `model/` and pass `value`/`onValueChange` to `ui/` |
| Icon-only trigger without `aria-label` | Screen readers announce only "button" | Add `aria-label="Open row actions"` on the trigger `<Button>` |

---

## 5. React Internals: Beneath the Abstraction

Radix `DropdownMenu` uses a **roving tabindex** pattern inside `DropdownMenuContent`: only one `DropdownMenuItem` has `tabIndex={0}` at a time, while arrow keys (`ArrowDown` / `ArrowUp`) update the active item and move DOM focus without triggering React re-renders of the entire list. Typing characters triggers an internal **typeahead buffer** that jumps focus to the first matching item text.

---

## 6. Performance, Bundling & React Compiler

- **Lazy portal mounting**: Closed `DropdownMenuContent` and `SelectContent` do not mount their items into the DOM until opened.
- **Large option lists**: For >100 options, `Select` renders every `<SelectItem>` on open; switch to a virtualized combobox or native `<select>` for mobile/large lists.
- **React Compiler 1.0**: Automatically memoizes `(v) => onSortOrderChange(v as SortOrder)` wrappers so `DropdownMenuRadioGroup` does not re-render unnecessarily.

---

## 7. Accessibility (a11y) & Usability

- **`DropdownMenu`** implements the WAI-ARIA Menu Button pattern (`role="menu"`, `role="menuitem"`, `aria-haspopup="menu"`, `aria-expanded`).
- **`Select`** implements the WAI-ARIA Listbox pattern (`role="combobox"` trigger + `role="listbox"` popup).
- **`Popover`** uses `role="dialog"` (non-modal) so `Tab` moves naturally through form controls inside the popover and `Esc` returns focus to the trigger.
- Never omit `aria-label` on icon-only menu buttons (WCAG 2.2 SC 4.1.2 Name, Role, Value).

---

## 8. Testing & Verification Patterns

Test `ui/` menus with `@testing-library/user-event` and zero stores or query clients:

```tsx
// src/features/tasks/ui/TaskViewMenu.test.tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { describe, expect, it, vi } from "vitest";
import { TaskViewMenu } from "./TaskViewMenu";

describe("TaskViewMenu", () => {
  it("opens menu and triggers onExportCsv on item selection", async () => {
    const user = userEvent.setup();
    const onExportCsv = vi.fn();

    render(
      <TaskViewMenu
        sortOrder="newest"
        showArchived={false}
        onSortOrderChange={vi.fn()}
        onShowArchivedChange={vi.fn()}
        onExportCsv={onExportCsv}
      />,
    );

    await user.click(screen.getByRole("button", { name: "View Options" }));
    await user.click(screen.getByRole("menuitem", { name: "Export CSV" }));
    expect(onExportCsv).toHaveBeenCalledTimes(1);
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `forwardRef` required on `DropdownMenuTrigger` / `SelectTrigger` wrappers | `asChild` failed if custom child didn't use `forwardRef` |
| **React 18** | `useId()` stabilized SSR ARIA IDs for menu triggers and popups | Automatic batching improved multi-state `onSelect` handlers |
| **React 19** | `ref` is a normal prop; custom triggers work without `forwardRef` | Update `shared/ui/DropdownMenu.tsx` and `Select.tsx` to accept `ref` prop |

---

## 10. Security & Hardening

- **Validated enum outputs**: In `Select`, `onValueChange` emits a `string`. Validate against an allowed `domain/` enum or Zod schema before persisting to URL params or sending to an API.
- **Safe menu links**: When rendering `<DropdownMenuItem asChild><a href={url}>`, sanitize URLs in `domain/` to block `javascript:` payloads.

---

## 11. Real-World Case Study

An admin portal originally used `DropdownMenu` for both row actions and a 50-item "Assign Owner" picker, leading to awkward keyboard behavior and missing value indicators. Splitting actions into `DropdownMenu`, fixed role choices into `Select`, and the searchable owner picker into `Popover` + `cmdk` cut keyboard task-completion time in half and passed an external WCAG 2.2 AA audit on the first run.

---

## 12. Interview Q&A

<details>
<summary>1. How do you decide between `DropdownMenu`, `Select`, and `Popover`?</summary>
Use `DropdownMenu` when items trigger actions, `Select` when choosing one value from a fixed list, and `Popover` when rendering arbitrary interactive content like date pickers or multi-field filter forms.
</details>

<details>
<summary>2. Why does Radix `DropdownMenuItem` use `onSelect` instead of `onClick`?</summary>
`onSelect` normalizes mouse clicks and keyboard (`Enter`/`Space`) activations and coordinates the menu's automatic close lifecycle, which `e.preventDefault()` can cancel.
</details>

<details>
<summary>3. How do you keep a `DropdownMenu` open after toggling a checkbox item?</summary>
Call `e.preventDefault()` inside `onSelect={(e) => e.preventDefault()}` on `<DropdownMenuCheckboxItem>`.
</details>

<details>
<summary>4. Why is `asChild` critical on `DropdownMenuTrigger` when wrapping a `Button`?</summary>
Without `asChild`, `DropdownMenuTrigger` renders its own `<button>`, creating an invalid nested `<button><button /></button>` structure that breaks accessibility and click handling.
</details>

<details>
<summary>5. Why can't you use React Hook Form's `register()` directly on Radix `Select`?</summary>
Radix `Select` is not a native `<select>` element; it exposes `value` and `onValueChange(string)` rather than a native DOM `onChange` event. Wire `useController` in `model/` instead.
</details>

<details>
<summary>6. What accessibility issue arises if an action is only available in a `ContextMenu`?</summary>
Right-click context menus are hidden from keyboard-only users and awkward on touch devices. Always mirror context menu actions in a visible button or `DropdownMenu`.
</details>

<details>
<summary>7. How does `Popover` keyboard navigation differ from `DropdownMenu`?</summary>
`DropdownMenu` captures `ArrowUp`/`ArrowDown` for roving item focus. `Popover` behaves like a non-modal dialog where `Tab` moves focus through its internal inputs and buttons.
</details>

<details>
<summary>8. Where should `sortOrder` or `selectedRole` state live in a layered feature?</summary>
In `state/` (Zustand or URL state via `nuqs`) or `model/` (`use*ViewModel`), passed down as plain props to the presentational `ui/` menu or select component.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Build a Presentational `StatusSelect` Component</summary>
Create a props-only `StatusSelect` in `ui/` accepting `value`, `onValueChange`, and `disabled`.

```tsx
import {
  Select, SelectContent, SelectItem, SelectTrigger, SelectValue,
} from "../shared/ui/Select";

export function StatusSelect({
  value,
  disabled,
  onValueChange,
}: {
  value: "open" | "closed";
  disabled?: boolean;
  onValueChange: (next: "open" | "closed") => void;
}) {
  return (
    <Select
      value={value}
      disabled={disabled}
      onValueChange={(v) => onValueChange(v as "open" | "closed")}
    >
      <SelectTrigger className="w-40" aria-label="Issue status">
        <SelectValue />
      </SelectTrigger>
      <SelectContent>
        <SelectItem value="open">Open</SelectItem>
        <SelectItem value="closed">Closed</SelectItem>
      </SelectContent>
    </Select>
  );
}
```
</details>

<details>
<summary>Exercise 2 (Easy): Add a Router Link Inside `DropdownMenuItem`</summary>
Use `asChild` so the menu item renders a real `<a>` via React Router's `<Link>`.

```tsx
import { Link } from "react-router";
import { DropdownMenuItem } from "../shared/ui/DropdownMenu";

export function SettingsMenuLink() {
  return (
    <DropdownMenuItem asChild>
      <Link to="/settings">Workspace Settings</Link>
    </DropdownMenuItem>
  );
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Build a Filter `Popover` Receiving Props from `model/`</summary>
Keep filter state in `model/` and pass `minAmount` / `onMinAmountChange` into a presentational `FilterPopover`.

```tsx
import { Button } from "../shared/ui/Button";
import { Popover, PopoverContent, PopoverTrigger } from "../shared/ui/Popover";

export function FilterPopover({
  minAmount,
  onMinAmountChange,
}: {
  minAmount: string;
  onMinAmountChange: (val: string) => void;
}) {
  return (
    <Popover>
      <PopoverTrigger asChild>
        <Button variant="outline" size="sm">Filters</Button>
      </PopoverTrigger>
      <PopoverContent align="start" className="w-64 space-y-2">
        <label htmlFor="min-amount" className="text-xs font-medium">Min Amount ($)</label>
        <input
          id="min-amount"
          type="number"
          value={minAmount}
          onChange={(e) => onMinAmountChange(e.target.value)}
          className="w-full rounded border px-2 py-1 text-sm"
        />
      </PopoverContent>
    </Popover>
  );
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Keep a Multi-Select Checkbox Menu Open</summary>
Toggle column visibility items in a `DropdownMenu` without closing the menu on each click.

```tsx
import {
  DropdownMenu, DropdownMenuCheckboxItem, DropdownMenuContent, DropdownMenuTrigger,
} from "../shared/ui/DropdownMenu";
import { Button } from "../shared/ui/Button";

export function ColumnToggleMenu({
  columns,
  onToggle,
}: {
  columns: { id: string; label: string; visible: boolean }[];
  onToggle: (id: string) => void;
}) {
  return (
    <DropdownMenu>
      <DropdownMenuTrigger asChild>
        <Button variant="outline" size="sm">Columns</Button>
      </DropdownMenuTrigger>
      <DropdownMenuContent>
        {columns.map((col) => (
          <DropdownMenuCheckboxItem
            key={col.id}
            checked={col.visible}
            onCheckedChange={() => onToggle(col.id)}
            onSelect={(e) => e.preventDefault()}
          >
            {col.label}
          </DropdownMenuCheckboxItem>
        ))}
      </DropdownMenuContent>
    </DropdownMenu>
  );
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Validate `Select` Output in `domain/` with Zod</summary>
Guard `onValueChange` in `model/` so arbitrary strings cannot corrupt `state/`.

```ts
import { z } from "zod";

export const SortOrderSchema = z.enum(["newest", "oldest"]);
export type SortOrder = z.infer<typeof SortOrderSchema>;

export function parseSortOrder(raw: string): SortOrder {
  const parsed = SortOrderSchema.safeParse(raw);
  return parsed.success ? parsed.data : "newest";
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Test `RoleSelect` Value Selection with Vitest</summary>
Verify `onValueChange` fires with `"admin"` when the user selects Admin.

```tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { describe, expect, it, vi } from "vitest";
import { RoleSelect } from "./RoleSelect";

describe("RoleSelect", () => {
  it("emits selected role value", async () => {
    const user = userEvent.setup();
    const onValueChange = vi.fn();
    render(
      <RoleSelect
        value="viewer"
        options={[
          { value: "admin", label: "Admin" },
          { value: "viewer", label: "Viewer" },
        ]}
        onValueChange={onValueChange}
      />,
    );

    await user.click(screen.getByRole("combobox", { name: "Member role" }));
    await user.click(screen.getByRole("option", { name: "Admin" }));
    expect(onValueChange).toHaveBeenCalledWith("admin");
  });
});
```
</details>

---

**Navigation:** [← Previous: Dialogs and Modals](./02-dialogs-and-modals.md) | [Module Index](./README.md) | [Next: Tabs →](./04-tabs.md)
