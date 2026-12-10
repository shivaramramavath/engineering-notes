# Command Palette

- **Topic**: `09-ui-components`
- **React version**: React 19+
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: `cmdk` is mature, lightweight, and unstyled; pair with `use-debounce` (in `model/`) for server-side search and `Popover` for searchable comboboxes. React Compiler 1.0 memoizes filtered command lists.

---

## 1. Concept Overview

A **command palette** (`Ctrl/Cmd + K`) lets power users navigate routes, trigger actions, and search records without touching the mouse. The same engine also powers **searchable selects (comboboxes)** when a dropdown has too many items to scan visually.

shadcn/ui's `Command` wraps **`cmdk`**, which handles fuzzy scoring, keyboard navigation (`ArrowUp`/`ArrowDown`/`Enter`), `aria-activedescendant` focus management, and group visibility. In our layered architecture:
- **Command registry, global shortcut listener, debounced server search, and router navigation** live in `model/` (and `domain/`/`api/`).
- **The palette modal and list rendering** live in `ui/` as a purely presentational component (`CommandPaletteView`).

```text
  model/ (useCommandPaletteViewModel)
    ├── state: open, query, results, isSearching
    ├── shortcut: Ctrl/Cmd+K listener + useNavigate + api.searchUsers
    └── actions: onOpenChange, onQueryChange, onSelectItem
          │
          ▼ (props in, events out)
  ui/ (CommandPaletteView) ──▶ CommandDialog + cmdk (aria-activedescendant + filtering)
```

---

## 2. Key Mechanics & Architecture

### Client Filtering vs. Server-Side Search

1. **Client-side filtering (default)**: `cmdk` scores each `CommandItem`'s text + `keywords` against `CommandInput` and automatically hides empty groups.
2. **Server-side search (`shouldFilter={false}`)**: When results come from an API (TanStack Query), **disable `cmdk` filtering**; otherwise `cmdk` will re-filter your already-filtered server hits and may hide valid matches (e.g., searching by email when only name is rendered).

### Technical Characteristics Table

| Characteristic | Behavior in `cmdk` + React 19 |
| :--- | :--- |
| **Execution Phase** | `cmdk` maintains internal subscription store for search score & active value; updates commit cleanly. |
| **Batching Semantics** | `setOpen(false)` + action execution in `onSelect` batch cleanly in React 19. |
| **StrictMode Behavior** | Global `keydown` listener in `model/` must return a cleanup function to avoid duplicate listeners. |
| **React Compiler Impact** | Compiler 1.0 memoizes `CommandGroup` and `CommandItem` trees when command arrays are stable. |

---

## 3. Real-World Code Examples

### Basic: Presentational Command Palette (`ui/`)

Zero `useNavigate`, `useQuery`, or `keydown` listeners inside `ui/`:

```tsx
// src/features/command/ui/CommandPaletteView.tsx
import {
  CommandDialog,
  CommandEmpty,
  CommandGroup,
  CommandInput,
  CommandItem,
  CommandList,
  CommandShortcut,
} from "../../../shared/ui/Command";

export interface PaletteCommand {
  id: string;
  label: string;
  group: "Navigate" | "Actions";
  keywords?: string[];
  shortcut?: string;
}

export interface CommandPaletteViewProps {
  open: boolean;
  commands: readonly PaletteCommand[];
  onOpenChange: (open: boolean) => void;
  onSelectCommand: (id: string) => void;
}

export function CommandPaletteView({
  open,
  commands,
  onOpenChange,
  onSelectCommand,
}: CommandPaletteViewProps) {
  const navCommands = commands.filter((c) => c.group === "Navigate");
  const actionCommands = commands.filter((c) => c.group === "Actions");

  return (
    <CommandDialog open={open} onOpenChange={onOpenChange}>
      <CommandInput placeholder="Type a command or search..." />
      <CommandList>
        <CommandEmpty>No results found.</CommandEmpty>
        <CommandGroup heading="Navigate">
          {navCommands.map((cmd) => (
            <CommandItem
              key={cmd.id}
              value={cmd.id}
              keywords={cmd.keywords}
              onSelect={() => onSelectCommand(cmd.id)}
            >
              {cmd.label}
              {cmd.shortcut && <CommandShortcut>{cmd.shortcut}</CommandShortcut>}
            </CommandItem>
          ))}
        </CommandGroup>
        <CommandGroup heading="Actions">
          {actionCommands.map((cmd) => (
            <CommandItem
              key={cmd.id}
              value={cmd.id}
              keywords={cmd.keywords}
              onSelect={() => onSelectCommand(cmd.id)}
            >
              {cmd.label}
            </CommandItem>
          ))}
        </CommandGroup>
      </CommandList>
    </CommandDialog>
  );
}
```

### Realistic: View-Model with `Ctrl/Cmd+K` Shortcut & Navigation (`model/`)

Close the palette *before* running the action so two dialogs never fight over focus.

```ts
// src/features/command/model/useCommandPaletteViewModel.ts
import { useEffect, useState } from "react";
import { useNavigate } from "react-router";
import type { PaletteCommand } from "../ui/CommandPaletteView";

const COMMANDS: PaletteCommand[] = [
  { id: "nav-dashboard", label: "Dashboard", group: "Navigate", keywords: ["home"] },
  { id: "nav-settings", label: "Settings", group: "Navigate", keywords: ["prefs"], shortcut: "⌘," },
  { id: "act-new-project", label: "New project", group: "Actions" },
];

export function useCommandPaletteViewModel(onOpenCreateProject: () => void) {
  const [open, setOpen] = useState(false);
  const navigate = useNavigate();

  useEffect(() => {
    const onKeyDown = (e: KeyboardEvent) => {
      if (e.key.toLowerCase() === "k" && (e.metaKey || e.ctrlKey)) {
        e.preventDefault();
        setOpen((prev) => !prev);
      }
    };
    document.addEventListener("keydown", onKeyDown);
    return () => document.removeEventListener("keydown", onKeyDown);
  }, []);

  const onSelectCommand = (id: string) => {
    setOpen(false);
    if (id === "nav-dashboard") navigate("/dashboard");
    if (id === "nav-settings") navigate("/settings");
    if (id === "act-new-project") onOpenCreateProject();
  };

  return { open, commands: COMMANDS, onOpenChange: setOpen, onSelectCommand };
}
```

### Edge Case: Searchable Combobox (`Popover` + `Command` in `ui/`)

Note that `cmdk` may lowercase the string passed to `onSelect(value)`. Always close over the original item (`onSelect={() => onChange(opt.value)}`) rather than trusting the callback parameter for case-sensitive IDs.

```tsx
// src/shared/ui/Combobox.tsx
import { useState } from "react";
import { Button } from "./Button";
import {
  Command, CommandEmpty, CommandGroup, CommandInput, CommandItem, CommandList,
} from "./Command";
import { Popover, PopoverContent, PopoverTrigger } from "./Popover";

export interface ComboboxOption {
  value: string;
  label: string;
}

export function Combobox({
  value,
  options,
  placeholder = "Select option...",
  onChange,
}: {
  value: string;
  options: readonly ComboboxOption[];
  placeholder?: string;
  onChange: (nextValue: string) => void;
}) {
  const [open, setOpen] = useState(false);
  const selectedLabel = options.find((o) => o.value === value)?.label;

  return (
    <Popover open={open} onOpenChange={setOpen}>
      <PopoverTrigger asChild>
        <Button
          variant="outline"
          role="combobox"
          aria-expanded={open}
          className="w-56 justify-between"
        >
          {selectedLabel ?? placeholder}
        </Button>
      </PopoverTrigger>
      <PopoverContent className="w-56 p-0">
        <Command>
          <CommandInput placeholder="Search..." />
          <CommandList>
            <CommandEmpty>No match found.</CommandEmpty>
            <CommandGroup>
              {options.map((opt) => (
                <CommandItem
                  key={opt.value}
                  value={opt.label}
                  onSelect={() => {
                    onChange(opt.value === value ? "" : opt.value);
                    setOpen(false);
                  }}
                >
                  {opt.label}
                </CommandItem>
              ))}
            </CommandGroup>
          </CommandList>
        </Command>
      </PopoverContent>
    </Popover>
  );
}
```

### Failure Mode & Fix: Client Filtering Enabled on Server Search

```tsx
// Failure: Server returns { name: "Ada Lovelace", email: "ada@example.com" } for query "ada@".
// cmdk client filter checks item text "Ada Lovelace" against "ada@" -> 0 match -> hidden!
<Command>
  <CommandInput value={query} onValueChange={onQueryChange} />
  {/* ... */}
</Command>

// Fix: Disable cmdk client filtering when TanStack Query filters on the server.
<Command shouldFilter={false}>
  <CommandInput value={query} onValueChange={onQueryChange} />
  {/* ... */}
</Command>
```

```text
Failure (shouldFilter=true):  query="ada@" -> server returns 1 user -> cmdk hides it -> "No results found"
Fixed   (shouldFilter=false): query="ada@" -> server returns 1 user -> rendered directly
```

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| Leaving `shouldFilter={true}` on server-side search | `cmdk` re-filters API results against rendered text and hides matches | Pass `shouldFilter={false}` when results come from `api/` |
| Firing API search on every keystroke without debounce | Floods backend and causes out-of-order responses | Debounce `query` in `model/` (e.g., `useDebounce` 250ms) + TanStack Query |
| Mounting `<CommandPalette />` in multiple pages | Registers duplicate `Ctrl/Cmd+K` listeners | Mount one instance at the app shell |
| Using `onSelect={(val) => onChange(val)}` for case-sensitive IDs | `cmdk` normalizes/lowercases `value` internally in some versions | Close over the original `item.id` in `onSelect={() => onSelectCommand(item.id)}` |
| Opening a second modal before closing the palette | Two Radix `Dialog`s fight over focus trap and scroll lock | Call `setOpen(false)` before invoking the action |
| Using array index as `CommandItem` `value` | Selection highlight jumps unpredictably when results filter | Use a stable unique `id` as `value` |

---

## 5. React Internals: Beneath the Abstraction

Unlike `DropdownMenu`, `cmdk` keeps DOM focus **inside `<CommandInput />`** at all times and updates `aria-activedescendant` on the input to point to the currently highlighted `CommandItem`. This lets users continue typing seamlessly while pressing `ArrowDown` or `ArrowUp` to move the selection.

---

## 6. Performance, Bundling & React Compiler

- **Debounced server search**: Keeping `useDebounce(query, 250)` in `model/` prevents redundant network calls while keeping `CommandInput` responsive at 60fps.
- **Large static lists**: `cmdk` renders all `CommandItem` nodes in the list; if you have >1,000 items, switch to server-side search (`shouldFilter={false}`) or virtualize the list with `@tanstack/react-virtual`.
- **React Compiler 1.0**: Automatically memoizes `navCommands` and `actionCommands` filtering in `ui/`.

---

## 7. Accessibility (a11y) & Usability

- **Discoverable trigger**: Always provide a visible "Search… (`⌘K`)" button in the header alongside the keyboard shortcut; keyboard shortcuts alone are undiscoverable for mouse and assistive-tech users.
- **Dialog title**: `CommandDialog` wraps Radix `Dialog`—ensure it includes a `<DialogTitle className="sr-only">Command Palette</DialogTitle>` so screen readers announce the dialog name.
- **`preventDefault()` on `Ctrl/Cmd+K`**: Prevents browsers (such as Firefox/Edge) from focusing the browser address bar when the shortcut is pressed.

---

## 8. Testing & Verification Patterns

Test `ui/` command palette rendering and selection with props only:

```tsx
// src/features/command/ui/CommandPaletteView.test.tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { describe, expect, it, vi } from "vitest";
import { CommandPaletteView } from "./CommandPaletteView";

describe("CommandPaletteView", () => {
  it("filters commands by keyword and emits selected id", async () => {
    const user = userEvent.setup();
    const onSelectCommand = vi.fn();

    render(
      <CommandPaletteView
        open={true}
        commands={[
          { id: "nav-settings", label: "Settings", group: "Navigate", keywords: ["prefs"] },
          { id: "act-new", label: "New project", group: "Actions" },
        ]}
        onOpenChange={vi.fn()}
        onSelectCommand={onSelectCommand}
      />,
    );

    await user.type(screen.getByPlaceholderText(/Type a command/i), "prefs");
    expect(screen.queryByText("New project")).not.toBeInTheDocument();

    await user.click(screen.getByText("Settings"));
    expect(onSelectCommand).toHaveBeenCalledWith("nav-settings");
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `cmdk` required `forwardRef` on all `Command*` wrappers | Manual `useEffect` scroll-into-view quirks |
| **React 18** | `useId()` stabilized `aria-activedescendant` IDs | Automatic batching smoothed rapid typing updates |
| **React 19** | `ref` prop replaces `forwardRef` in `shared/ui/Command.tsx`; `useTransition` for heavy filtering | Remove `forwardRef` wrappers around `cmdk` primitives |

---

## 10. Security & Hardening

- **Authorization-filtered commands**: Never register admin-only commands in the palette and rely solely on route guards; filter `commands` in `model/`/`domain/` based on user permissions and enforce authorization on the backend API.
- **Query sanitization**: Encode search queries via `URLSearchParams` in `api/` when fetching server-side results.

---

## 11. Real-World Case Study

A developer platform added a `⌘K` palette that searched 15,000 documentation pages and repositories. Initially, all 15,000 items were rendered statically into `cmdk`, causing a 900ms freeze on open. Switching to `shouldFilter={false}`, debouncing the query in `model/` (250ms), and fetching top-15 server hits via TanStack Query dropped open latency under 16ms.

---

## 12. Interview Q&A

<details>
<summary>1. How does `cmdk` manage focus while the user types and presses arrow keys?</summary>
`cmdk` keeps DOM focus inside `<CommandInput>` and updates `aria-activedescendant` to point to the highlighted `<CommandItem>`, so typing and arrow navigation work simultaneously without losing input focus.
</details>

<details>
<summary>2. Why must `shouldFilter={false}` be set when using server-side search?</summary>
Otherwise `cmdk` applies its own client-side text filter to the server's already-filtered results, hiding valid matches that matched on non-rendered fields like email or ID.
</details>

<details>
<summary>3. How do you build a searchable Combobox in shadcn/ui?</summary>
Compose `Popover` (`role="combobox"` trigger) with `Command` inside `PopoverContent`, closing the popover and updating the selected value inside `onSelect`.
</details>

<details>
<summary>4. Why should you close over the item's `id` in `onSelect` instead of using `onSelect`'s string argument?</summary>
`cmdk` normalizes/lowercases `value` internally in some versions, which corrupts case-sensitive IDs or UUIDs if read from the `onSelect(value)` parameter.
</details>

<details>
<summary>5. Why should `setOpen(false)` run before executing a command's action?</summary>
If the command opens another dialog (e.g., "Create Project"), closing the palette first prevents two Radix `Dialog`s from competing over focus traps and `body` scroll locks.
</details>

<details>
<summary>6. How do `keywords` improve command palette UX?</summary>
`keywords={["prefs", "config"]}` lets `cmdk` match aliases and synonyms without cluttering the visible `CommandItem` label.
</details>

<details>
<summary>7. Where should the `Ctrl/Cmd+K` listener and `useNavigate` live?</summary>
In `model/` (e.g., `useCommandPaletteViewModel`) mounted once at the app shell, keeping the `ui/` palette component purely presentational.
</details>

<details>
<summary>8. How do you handle `CommandDialog` accessibility requirements?</summary>
Since `CommandDialog` wraps Radix `Dialog`, include a `<DialogTitle className="sr-only">` so screen readers announce the dialog's accessible name.
</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Add Hidden Search Keywords to `CommandItem`</summary>
Allow users typing `"theme"` or `"dark"` to match a `"Switch Appearance"` command.

```tsx
<CommandItem value="toggle-theme" keywords={["theme", "dark", "light", "appearance"]}>
  Switch Appearance
</CommandItem>
```
</details>

<details>
<summary>Exercise 2 (Easy): Add a Visible Header Button to Open the Palette</summary>
Provide an accessible trigger button alongside `⌘K` so mouse and screen-reader users can discover the palette.

```tsx
import { Button } from "../shared/ui/Button";

export function CommandTriggerButton({ onOpen }: { onOpen: () => void }) {
  return (
    <Button variant="outline" size="sm" onClick={onOpen} className="gap-2">
      <span>Search...</span>
      <kbd className="rounded bg-muted px-1.5 text-xs">⌘K</kbd>
    </Button>
  );
}
```
</details>

<details>
<summary>Exercise 3 (Medium): Build a Presentational Server-Search Results View (`ui/`)</summary>
Render `isLoading`, `hasQuery`, and `users` props with `shouldFilter={false}`.

```tsx
import {
  Command, CommandEmpty, CommandInput, CommandItem, CommandList,
} from "../shared/ui/Command";

export function UserSearchCommand({
  query,
  users,
  isLoading,
  onQueryChange,
  onSelectUser,
}: {
  query: string;
  users: readonly { id: string; name: string }[];
  isLoading: boolean;
  onQueryChange: (q: string) => void;
  onSelectUser: (id: string) => void;
}) {
  return (
    <Command shouldFilter={false}>
      <CommandInput value={query} onValueChange={onQueryChange} placeholder="Search users..." />
      <CommandList>
        {isLoading && <div className="p-3 text-sm text-muted-foreground">Searching...</div>}
        {!isLoading && query.length > 1 && users.length === 0 && (
          <CommandEmpty>No users found.</CommandEmpty>
        )}
        {users.map((u) => (
          <CommandItem key={u.id} value={u.id} onSelect={() => onSelectUser(u.id)}>
            {u.name}
          </CommandItem>
        ))}
      </CommandList>
    </Command>
  );
}
```
</details>

<details>
<summary>Exercise 4 (Medium): Filter Commands by User Role in `domain/`</summary>
Write a pure function filtering `PaletteCommand[]` by `isAdmin` before passing to `ui/`.

```ts
export interface RoleCommand {
  id: string;
  label: string;
  adminOnly?: boolean;
}

export function getVisibleCommands(commands: readonly RoleCommand[], isAdmin: boolean) {
  return commands.filter((cmd) => !cmd.adminOnly || isAdmin);
}
```
</details>

<details>
<summary>Exercise 5 (Hard): Wire Debounced Search in `model/` with `use-debounce`</summary>
Combine `useDebounce` with TanStack Query in `model/` so `UserSearchCommand` stays props-only.

```ts
import { useState } from "react";
import { useDebounce } from "use-debounce";
import { useQuery } from "@tanstack/react-query";

export function useUserSearchViewModel(searchUsers: (q: string) => Promise<{ id: string; name: string }[]>) {
  const [query, setQuery] = useState("");
  const [debounced] = useDebounce(query, 250);

  const { data = [], isFetching } = useQuery({
    queryKey: ["users", "search", debounced],
    queryFn: () => searchUsers(debounced),
    enabled: debounced.trim().length > 1,
  });

  return { query, users: data, isLoading: isFetching, onQueryChange: setQuery };
}
```
</details>

<details>
<summary>Exercise 6 (Hard): Test `Combobox` Selection and Close Behavior in Vitest</summary>
Verify selecting an option emits the original case-sensitive `value` and closes the popover.

```tsx
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { describe, expect, it, vi } from "vitest";
import { Combobox } from "./Combobox";

describe("Combobox", () => {
  it("emits case-sensitive value on select", async () => {
    const user = userEvent.setup();
    const onChange = vi.fn();
    render(
      <Combobox
        value=""
        options={[{ value: "React19", label: "React 19" }]}
        onChange={onChange}
      />,
    );

    await user.click(screen.getByRole("combobox"));
    await user.click(screen.getByText("React 19"));
    expect(onChange).toHaveBeenCalledWith("React19");
  });
});
```
</details>

---

**Navigation:** [← Previous: Tabs](./04-tabs.md) | [Module Index](./README.md) | [Next: Form Controls →](./06-form-controls.md)
