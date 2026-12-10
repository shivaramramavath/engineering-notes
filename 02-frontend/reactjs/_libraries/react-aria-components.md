# React Aria Components (`react-aria-components`)

- **Category**: UI Primitives / Accessibility
- **Package**: `react-aria-components`
- **Version tested**: `1.14.x` (verified late 2026)
- **Maintenance status**: Active
- **Architecture layer**: `shared/ui/` | `ui/`

---

## 1. Purpose & When to Use (and Not Use)

`react-aria-components` (by Adobe) is a library of unstyled, WAI-ARIA-compliant, composable UI components (`Button`, `Dialog`, `Modal`, `Select`, `ComboBox`, `DatePicker`, `Table`, `Tabs`, `Menu`). Unlike lower-level `react-aria` hooks, `react-aria-components` ships ready-to-style components with render-prop state (`isPressed`, `isFocusVisible`, `isSelected`), `data-*` state attributes, and built-in cross-device pointer/keyboard/screen-reader handling.

**Use it when:**
- Building an accessible design system in `shared/ui/` that needs complex widgets (DatePicker, ComboBox, GridList, Table) with top-tier keyboard, touch, and screen-reader behavior.

**Do NOT use it when:**
- Your design system is already built on `@radix-ui/*` / shadcn/ui (mixing two headless primitive ecosystems in one app adds bundle weight and inconsistent styling conventions).

---

## 2. Installation & Setup

```bash
npm install react-aria-components
```

- Bundled TypeScript types included.
- Style via Tailwind `data-[pressed]:`, `data-[focus-visible]:`, `data-[selected]:` selectors or render-prop `className={({ isSelected }) => ...}`.

---

## 3. Minimal Layered Example

Wrap `react-aria-components` in `shared/ui/` primitives so feature `ui/` and `model/` layers see clean props.

```tsx
// src/shared/ui/SelectField.tsx — UI only (no api/, state/, or model/ imports)
import {
  Button,
  Label,
  ListBox,
  ListBoxItem,
  Popover,
  Select,
  SelectValue,
} from 'react-aria-components';

export interface SelectOption {
  id: string;
  label: string;
}

export interface SelectFieldProps {
  label: string;
  options: SelectOption[];
  value: string | null;
  onChange: (id: string) => void;
}

export function SelectField({ label, options, value, onChange }: SelectFieldProps) {
  return (
    <Select
      selectedKey={value}
      onSelectionChange={(key) => {
        if (key !== null) onChange(String(key));
      }}
      className="flex flex-col gap-1"
    >
      <Label className="text-sm font-medium text-slate-800">{label}</Label>
      <Button className="flex items-center justify-between rounded-md border bg-white px-3 py-2 text-sm data-[focus-visible]:outline-2">
        <SelectValue />
        <span aria-hidden="true">▾</span>
      </Button>
      <Popover className="w-(--trigger-width) rounded-md border bg-white p-1 shadow-lg">
        <ListBox items={options} className="outline-none">
          {(item) => (
            <ListBoxItem
              id={item.id}
              className="cursor-pointer rounded px-2.5 py-1.5 text-sm outline-none data-[focused]:bg-slate-100 data-[selected]:font-semibold"
            >
              {item.label}
            </ListBoxItem>
          )}
        </ListBox>
      </Popover>
    </Select>
  );
}
```

---

## 4. Key API Reference

| Export / Hook / Component | Role | Layer | Notes |
| :--- | :--- | :--- | :--- |
| `<Button>` | Accessible pressable button | `shared/ui/` | Handles touch/mouse/keyboard uniformly (`onPress`, not `onClick`) |
| `<Select>` + `<ListBox>` | Accessible custom select | `shared/ui/` | Supports typeahead, keyboard nav, and form submission |
| `<ComboBox>` | Filterable autocomplete input + listbox | `shared/ui/` | Controlled via `inputValue` + `selectedKey` |
| `<DialogTrigger>` + `<Modal>` + `<Dialog>` | Focus-trapped modal dialog | `shared/ui/` | Manages `aria-modal`, Escape, and focus restoration |
| `RouterProvider` | Integrates `<Link>` with React/TanStack Router | `app/` | Configure once at root so React Aria `<Link>` uses client routing |

---

## 5. Gotchas & Common Mistakes

- **Using `onClick` instead of `onPress` on React Aria `<Button>`:** React Aria normalizes pointer, touch, and keyboard activation via `onPress`; `onClick` bypasses some of those guarantees.
- **Forgetting `<RouterProvider navigate={navigate}>` when using React Aria `<Link>`:** Without it, `<Link href="/...">` performs full-page browser navigations instead of SPA transitions.
- **Putting `useQuery` inside `ListBox` item loaders in `ui/`:** Fetch options in `model/`/`api/` and pass `options` as plain props to `shared/ui/SelectField`.

---

## 6. Layer Fit & Replaceability

`react-aria-components` belongs strictly in `shared/ui/`. Feature components import `SelectField` or `Dialog` from `shared/ui/` without coupling to React Aria's compound subcomponents, making design-system upgrades or primitive swaps localized to `shared/ui/`.

---

## 7. Official Links & Further Reading

- [Official Docs (`react-spectrum.adobe.com/react-aria`)](https://react-spectrum.adobe.com/react-aria/react-aria-components.html)
- Deep dive in this track: [Accessible Radix & React Aria](../08-accessibility/05-accessible-radix-and-react-aria.md)
