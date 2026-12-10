# cmdk (`cmdk`)

- **Category**: UI Primitives
- **Package**: `cmdk`
- **Version tested**: `1.1.x` (verified late 2026)
- **Maintenance status**: Stable / Low-Activity (Mature, feature-complete; core of shadcn/ui `<Command>`)
- **Architecture layer**: `ui/` | `shared/ui/`

---

## 1. Purpose & When to Use (and Not Use)

`cmdk` is an unstyled, accessible command-palette (`⌘K` / `Ctrl+K`) and combobox primitive. It handles fuzzy filtering/scoring, keyboard arrow navigation, ARIA `combobox`/`listbox` roles, grouped items, and dialog integration (`<Command.Dialog>`).

> **Maintenance Note:** `cmdk` is **Stable / Low-Activity**—it is mature and feature-complete rather than rapidly evolving, and remains the standard command-palette primitive used by shadcn/ui.

**Use it when:**
- Building a global `⌘K` command menu, quick-switcher, or searchable combobox dropdown.

**Do NOT use it when:**
- You only need a static `<select>` or simple radio group — use native `<select>` or Radix/React Aria Select.
- Performing server-side search without disabling client filtering — set `shouldFilter={false}` on `<Command>` when `model/` fetches filtered results from `api/`.

---

## 2. Installation & Setup

```bash
npm install cmdk
```

- Built on `@radix-ui/react-dialog` for `<Command.Dialog>`.
- Style via `[cmdk-*]` data/attribute selectors or Tailwind classes.

---

## 3. Minimal Layered Example

Keep `<Command>` inside `ui/` receiving items and callbacks from `model/` (and `⌘K` hotkey binding in `model/` or `shared/dom-hooks/`).

```tsx
// src/features/command-palette/ui/CommandPaletteView.tsx — UI only
import { Command } from 'cmdk';

export interface CommandActionItem {
  id: string;
  label: string;
  group: string;
}

export interface CommandPaletteViewProps {
  open: boolean;
  search: string;
  items: CommandActionItem[];
  onOpenChange: (open: boolean) => void;
  onSearchChange: (value: string) => void;
  onSelectItem: (id: string) => void;
}

export function CommandPaletteView({
  open,
  search,
  items,
  onOpenChange,
  onSearchChange,
  onSelectItem,
}: CommandPaletteViewProps) {
  return (
    <Command.Dialog
      open={open}
      onOpenChange={onOpenChange}
      label="Global Command Menu"
      className="fixed left-1/2 top-24 z-50 w-full max-w-lg -translate-x-1/2 rounded-xl border bg-white p-2 shadow-2xl"
    >
      <Command.Input
        value={search}
        onValueChange={onSearchChange}
        placeholder="Type a command or search…"
        className="w-full border-b px-3 py-2 text-sm outline-none"
      />
      <Command.List className="max-h-72 overflow-y-auto py-2">
        <Command.Empty className="px-3 py-6 text-center text-sm text-slate-500">
          No results found.
        </Command.Empty>
        {items.map((item) => (
          <Command.Item
            key={item.id}
            value={item.label}
            onSelect={() => onSelectItem(item.id)}
            className="cursor-pointer rounded px-3 py-2 text-sm aria-selected:bg-slate-100"
          >
            {item.label}
          </Command.Item>
        ))}
      </Command.List>
    </Command.Dialog>
  );
}
```

---

## 4. Key API Reference

| Export / Hook / Component | Role | Layer | Notes |
| :--- | :--- | :--- | :--- |
| `<Command>` / `<Command.Dialog>` | Root combobox / modal wrapper | `ui/` | Set `shouldFilter={false}` for async server search |
| `<Command.Input>` | Search input with ARIA combobox wiring | `ui/` | Controlled via `value` + `onValueChange` |
| `<Command.List>` | Scrollable listbox container | `ui/` | Manages active descendant keyboard state |
| `<Command.Item>` | Selectable option | `ui/` | Fires `onSelect`; style active state with `aria-selected:` |
| `<Command.Empty>` | Rendered when zero items match | `ui/` | Automatically hidden when matches exist |
| `useCommandState(selector)` | Reads internal search/filtered state | `ui/` | Useful for result count badges |

---

## 5. Gotchas & Common Mistakes

- **Leaving `shouldFilter={true}` (default) with server-side search:** `cmdk` will client-filter the already server-filtered items by `value`, sometimes hiding valid fuzzy matches returned by your backend. Set `shouldFilter={false}` for server search.
- **Duplicate `value` strings on `<Command.Item>`:** `cmdk` identifies and highlights items by `value` (defaulting to text content). Include a unique `id` or `keywords` if two items share a label.
- **Hardcoding router `navigate()` inside `onSelect` in `ui/`:** Pass `onSelectItem(id)` up to `model/` so `ui/` stays router-free.

---

## 6. Layer Fit & Replaceability

`cmdk` belongs in `shared/ui/` or feature `ui/`. Navigation side effects and async search queries live in `model/` and `api/`. Because `CommandPaletteView` accepts plain `items` and callbacks, it can be replaced with React Aria `<ComboBox>` or a custom listbox without changing `model/`.

---

## 7. Official Links & Further Reading

- [Official Docs (`cmdk.paco.me`)](https://cmdk.paco.me/)
- Deep dive in this track: [Command Palette](../09-ui-components/05-command-palette.md) and [Keyboard Shortcuts & Hotkeys](../25-browser-apis-in-react/19-keyboard-shortcuts-and-hotkeys.md)
