# Slots and the `asChild` Pattern

- **Topic**: `05-component-design`
- **React version**: React 19+ (Standard in Radix UI / shadcn/ui)
- **Tested with**: React 19.3, Vite 8.4, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Replaces complex `as` TypeScript generics with a lightweight `<Slot>` primitive; works cleanly with React 19 native `ref` props.

---

## 1. Concept Overview

Design-system components often need to render as a different underlying element—for example, a `<Button>` styled as a primary CTA that must render as an `<a>` or a React Router `<Link>` for navigation.

Historically, libraries used an `as` prop (`<Button as={Link} to="/pricing">`), which requires complex polymorphic TypeScript generics. Modern libraries (**Radix UI**, **shadcn/ui**) use **`asChild`** powered by a **`<Slot>`** primitive:
- When `asChild` is `false` (default), `<Button>` renders `<button>`.
- When `asChild` is `true`, `<Button>` renders **no `<button>` wrapper at all**—it merges its `className`, `style`, event handlers, and `ref` directly onto its single child element.

```text
Standard:  <Button className="btn">Save</Button>
           ──► DOM: <button class="btn">Save</button>

asChild:   <Button asChild className="btn"><a href="/docs">Docs</a></Button>
           ──► DOM: <a href="/docs" class="btn">Docs</a>
```

### When to Use
- Design-system primitives (`Button`, `DialogTrigger`, `TooltipTrigger`) that must merge behavior/styles onto `<Link>`, `<a>`, or custom triggers without extra DOM wrappers.
- Preserving semantic HTML (`<a>` for navigation, `<button>` for actions) while sharing visual variants.

### When NOT to Use
- When a component renders multiple sibling children without a single root target.
- When simple CSS or composition (`children`) already achieves the layout.

---

## 2. Key Mechanics & Architecture

### How `<Slot>` Works
1. **Validates a single React element**: Uses `isValidElement(children)` (returns `null` or throws in strict mode if invalid).
2. **Merges props deterministically**:
   - `className`: Concatenates parent and child classes (`[parentClass, childClass].filter(Boolean).join(' ')`).
   - `style`: Merges `{ ...parentStyle, ...childStyle }` (child wins on conflicts).
   - **Event handlers (`onClick`, `onKeyDown`)**: Composes both so child fires first, then parent (unless `e.defaultPrevented`).
   - **`ref` (React 19)**: Composes parent `ref` and `child.props.ref` into a single callback ref so both receive the DOM node.
3. **Clones once**: `cloneElement(child, mergedProps)`.

### Technical Characteristics Table

| Property / Feature | Behavior / Specification |
| :--- | :--- |
| **Execution Phase** | `isValidElement`, prop merging, and `cloneElement` execute during Render. |
| **Batching Semantics** | Composed `onClick` handlers execute inside the same React 19 batched event tick. |
| **StrictMode Behavior** | Double-render is safe; callback `ref`s in React 19 support cleanup return functions. |
| **React Compiler Impact** | Keep `<Slot>` in `shared/ui/`; in production apps, prefer `@radix-ui/react-slot`. |

---

## 3. Real-World Code Examples

### Example 1: Minimal `<Slot>` with React 19 `ref` Composition (`shared/ui/Slot.tsx`)

```tsx
import {
  cloneElement,
  isValidElement,
  type ComponentProps,
  type ReactElement,
  type ReactNode,
  type Ref,
  type SyntheticEvent,
} from 'react';

function composeHandlers<E extends SyntheticEvent>(
  childHandler?: (event: E) => void,
  parentHandler?: (event: E) => void
) {
  return (event: E) => {
    childHandler?.(event);
    if (!event.defaultPrevented) {
      parentHandler?.(event);
    }
  };
}

function mergeRefs<T>(...refs: Array<Ref<T> | undefined>) {
  return (node: T | null) => {
    for (const ref of refs) {
      if (typeof ref === 'function') ref(node);
      else if (ref && typeof ref === 'object') ref.current = node;
    }
  };
}

export function Slot({
  children,
  className,
  style,
  ref,
  ...props
}: ComponentProps<'span'> & { children?: ReactNode }) {
  if (!isValidElement(children)) return null;

  const child = children as ReactElement<Record<string, unknown>>;
  const childClass = typeof child.props.className === 'string' ? child.props.className : '';
  const childRef = child.props.ref as Ref<HTMLElement> | undefined;

  return cloneElement(child, {
    ...props,
    ...child.props,
    className: [className, childClass].filter(Boolean).join(' ') || undefined,
    style: { ...style, ...(child.props.style as object | undefined) },
    ref: mergeRefs(ref as Ref<HTMLElement> | undefined, childRef),
    onClick: composeHandlers(
      child.props.onClick as ((e: SyntheticEvent) => void) | undefined,
      props.onClick as ((e: SyntheticEvent) => void) | undefined
    ),
  });
}
```

### Example 2: Production `Button` with `asChild` (`shared/ui/Button.tsx`)

```tsx
import type { ComponentProps } from 'react';
import { Slot } from './Slot';

export interface ButtonProps extends ComponentProps<'button'> {
  asChild?: boolean;
  variant?: 'primary' | 'secondary' | 'danger';
}

export function Button({
  asChild = false,
  variant = 'primary',
  className,
  type = 'button',
  ...rest
}: ButtonProps) {
  const classes = ['btn', `btn-${variant}`, className].filter(Boolean).join(' ');
  if (asChild) {
    return <Slot className={classes} {...(rest as ComponentProps<'span'>)} />;
  }
  return <button type={type} className={classes} {...rest} />;
}
```

### Example 3: Edge Case — Preserving Router `<Link>` Type Safety

```tsx
// Caller keeps 100% of <a href> or router <Link to> TypeScript props without generic `as` noise
<Button asChild variant="danger" onClick={() => trackClick('pricing')}>
  <a href="/pricing" className="underline">
    View Pricing
  </a>
</Button>
// Output DOM: <a href="/pricing" class="btn btn-danger underline">View Pricing</a>
```

### Example 4: Failure Mode & Fix — Passing Multiple Children or Text to `asChild`

```tsx
// ❌ Failure Mode: Fragment or multiple children breaks Slot (isValidElement is false for arrays, or clones Fragment!)
<Button asChild>
  <span>Icon</span>
  <span>Text</span>
</Button>

// ✅ Fix: Wrap in a single element, or use @radix-ui/react-slot with <Slottable> for leading/trailing icons
<Button asChild>
  <a href="/home">
    <span>Icon</span>
    <span>Home</span>
  </a>
</Button>
```

### Example 5: Modern React 19 — `ref` Prop Simplification

Before React 19, `child.ref` lived on the ReactElement rather than `child.props.ref`, requiring version-specific workarounds. In React 19, `ref` is an ordinary prop inside `child.props.ref`, making `mergeRefs(ref, child.props.ref)` clean and uniform.

---

## 4. Common Anti-Patterns & Gotchas

| Bad Practice | Root Cause | Clean Solution |
| :--- | :--- | :--- |
| **Passing multiple siblings to `asChild`** | `Slot` can only clone a single ReactElement child. | Wrap in one element or use `<Slottable>`. |
| **Using `asChild` with a Fragment (`<>...</>`)** | Fragments cannot accept `className`, `ref`, or `onClick`. | Pass a real DOM element or ref-accepting component. |
| **Forgetting to merge `className` and `onClick`** | `{...child.props}` alone overwrites parent styles/handlers. | Concatenate `className` and compose handlers. |
| **Dropping `child.props.ref`** | Overwriting `ref` breaks either the parent tooltip/trigger or the child. | Compose both refs with `mergeRefs`. |
| **Hand-rolling `Slot` for complex primitives in prod** | Subtle edge cases (`Slottable`, `data-*` attributes, React 18/19 compat). | Use `@radix-ui/react-slot` in production design systems. |
| **Leaking `type="button"` onto an `<a>` via `asChild`** | `<a type="button">` is invalid HTML semantics. | Only apply `type={type}` in the non-`asChild` `<button>` branch. |

---

## 5. React Internals: Beneath the Abstraction

1. **Zero Extra Fiber Nodes**: When `asChild` is `true`, `<Button>` returns `<Slot>` which returns the cloned `<a>` element directly—React's reconciler mounts an `<a>` host Fiber with zero intermediate `<button>` DOM node.
2. **Ref Cleanup in React 19**: React 19 callback refs can return a cleanup function; `mergeRefs` ensures both parent and child refs are updated synchronously during the Commit phase when the host DOM node mounts or unmounts.

---

## 6. Performance, Bundling & React Compiler

- **Smaller DOM Trees**: Eliminating wrapper `<div>`/`<button>` nodes reduces layout recalculations in large lists and menus.
- **Bundle Size**: `@radix-ui/react-slot` is ~1–2 KB minified; zero generic TypeScript bloat in caller bundles.
- **React Compiler 1.0**: Handles `Slot` cleanly, though `mergeRefs` creates a fresh callback ref per render unless memoized by the compiler.

---

## 7. Accessibility (a11y) & Usability

- **Never Nest Interactive Elements**: `asChild` prevents illegal `<button><a href="...">...</a></button>` nesting—one of the most common WCAG 4.1.2 violations.
- **Semantic Tag Preservation**: Links stay `<a>` (preserving right-click "Open in new tab", Ctrl/Cmd+Click, and screen-reader link lists), while actions stay `<button>`.

---

## 8. Testing & Verification Patterns

Test `asChild` with **props only** in Vitest:

```tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { describe, expect, it, vi } from 'vitest';
import { Button } from './Button';

describe('Button asChild (props-only)', () => {
  it('merges classes and composes onClick onto the child anchor', async () => {
    const user = userEvent.setup();
    const parentClick = vi.fn();
    const childClick = vi.fn();

    render(
      <Button asChild variant="danger" onClick={parentClick}>
        <a href="/pricing" className="custom-link" onClick={childClick}>
          Pricing
        </a>
      </Button>
    );

    const link = screen.getByRole('link', { name: 'Pricing' });
    expect(screen.queryByRole('button')).not.toBeInTheDocument();
    expect(link.className).toContain('btn-danger');
    expect(link.className).toContain('custom-link');

    await user.click(link);
    expect(childClick).toHaveBeenCalledTimes(1);
    expect(parentClick).toHaveBeenCalledTimes(1);
  });
});
```

---

## 9. Version History & Migration (React 17 -> 18 -> 19)

| React Version | Behavior / API Status | Migration Notes |
| :--- | :--- | :--- |
| **React 17** | `as` prop generics dominant; `forwardRef` required for custom slot targets. | Complex TS types slowed IDE autocomplete. |
| **React 18** | Radix UI `asChild` + `@radix-ui/react-slot` became standard via shadcn/ui. | Custom child components still needed `forwardRef`. |
| **React 19** | `ref` is a regular prop (`child.props.ref`), removing `forwardRef` requirement on custom `asChild` targets. | Drop `forwardRef` from custom components passed into `asChild`. |

---

## 10. Security & Hardening

- **Safe Anchor Targets**: When `asChild` wraps `<a href={url} target="_blank">`, ensure `url` is validated in `domain/` (no `javascript:` URIs) and `rel="noopener noreferrer"` is preserved.
- **Preventing `type="button"` Leak**: Keep `type` out of the `asChild` spread so an `<a>` never receives unexpected attributes.

---

## 11. Real-World Case Study

A marketing site had `<CardButton>` components that sometimes navigated to `/signup` and sometimes opened a `<SignupModal>`. Developers previously nested `<Link><Button>Sign Up</Button></Link>`, failing automated axe-core accessibility audits (`nested-interactive`).
Switching `shared/ui/Button.tsx` to `asChild`:
- Navigation CTAs use `<Button asChild><Link to="/signup">Sign Up</Link></Button>` (renders `<a>` only).
- Modal triggers use `<Button onClick={openModal}>Sign Up</Button>` (renders `<button>` only).

Result: 100% axe-core compliance and identical visual styling across both.

---

## 12. Interview Q&A

<details>
<summary>1. What problem does the `asChild` pattern solve?</summary>

It lets a component render as any caller-supplied element or router `<Link>` without extra DOM wrappers and without the complex TypeScript generics required by the `as` prop.

</details>

<details>
<summary>2. How does `<Slot>` merge `className`, `style`, and `onClick`?</summary>

It concatenates `className` strings, shallow-merges `style` objects, and composes event handlers so the child's handler runs first and the parent's runs if `!event.defaultPrevented`.

</details>

<details>
<summary>3. Why does `asChild` prevent a major accessibility bug?</summary>

Without `asChild`, developers often wrap `<Link><Button>...</Button></Link>`, creating illegal nested interactive elements (`<a><button>`). `asChild` merges the button's styles onto the single `<a>` element.

</details>

<details>
<summary>4. What happens if you pass a React Fragment (`<>...</>`) or two children to `asChild`?</summary>

It fails because `Slot` needs a single valid element that accepts DOM props and `ref`. Always pass one concrete element or component.

</details>

<details>
<summary>5. How does React 19 simplify `Slot` ref merging?</summary>

In React 19, `ref` is a normal prop inside `child.props.ref` rather than a special property on the element object, and custom child components no longer need `forwardRef` to receive it.

</details>

<details>
<summary>6. Why shouldn't `Button` pass `type="button"` when `asChild` is `true`?</summary>

If the child is an `<a>` or custom component, `type="button"` is invalid HTML for an anchor (`type` on `<a>` expects a MIME type). Only default `type="button"` on the native `<button>` branch.

</details>

<details>
<summary>7. When should you use `@radix-ui/react-slot` instead of a custom 20-line `Slot`?</summary>

In production design systems, especially when you need `<Slottable>` (to render icons/spinners alongside the slotted child) and edge-case ref/prop merging.

</details>

<details>
<summary>8. Where does `<Slot>` live in our 6-layer architecture?</summary>

In `shared/ui/Slot.tsx`—it is a pure presentational composition utility with zero `domain/`, `api/`, or `state/` dependencies.

</details>

---

## 13. Practical Challenges & Exercises

<details>
<summary>Exercise 1 (Easy): Implement `composeHandlers`</summary>

Write `composeHandlers` so the child handler runs first and the parent handler runs only if `defaultPrevented` is false.

```ts
import type { SyntheticEvent } from 'react';

export function composeHandlers<E extends SyntheticEvent>(
  childHandler?: (e: E) => void,
  parentHandler?: (e: E) => void
) {
  return (e: E) => {
    childHandler?.(e);
    if (!e.defaultPrevented) parentHandler?.(e);
  };
}
```

</details>

<details>
<summary>Exercise 2 (Easy): Add `asChild` to a `Badge` Component</summary>

Update `Badge` so `<Badge asChild><a href="/new">New</a></Badge>` renders an `<a>` with `.badge`.

```tsx
import type { ComponentProps } from 'react';
import { Slot } from './Slot';

export function Badge({ asChild = false, className, ...rest }: ComponentProps<'span'> & { asChild?: boolean }) {
  const classes = ['badge', className].filter(Boolean).join(' ');
  const Comp = asChild ? Slot : 'span';
  return <Comp className={classes} {...rest} />;
}
```

</details>

<details>
<summary>Exercise 3 (Medium): Implement `mergeRefs` for Function and Object Refs</summary>

Write a `mergeRefs` utility supporting both `RefObject` and callback refs.

```ts
import type { Ref } from 'react';

export function mergeRefs<T>(...refs: Array<Ref<T> | undefined>) {
  return (node: T | null) => {
    for (const ref of refs) {
      if (typeof ref === 'function') ref(node);
      else if (ref && typeof ref === 'object') ref.current = node;
    }
  };
}
```

</details>

<details>
<summary>Exercise 4 (Medium): Development Guard for Invalid `asChild` Children</summary>

Throw a helpful error in `Slot` if `children` is not a single valid React element.

```tsx
if (!isValidElement(children)) {
  throw new Error('<Slot> expects a single valid React element as its child.');
}
```

</details>

<details>
<summary>Exercise 5 (Hard): Combine `useDisclosure` + `asChild` Trigger</summary>

Build a `DialogTrigger` that uses `asChild` to attach `aria-expanded` and `onClick` onto any custom `<Button>`.

```tsx
export function DialogTrigger({
  asChild = false,
  onOpen,
  children,
}: {
  asChild?: boolean;
  onOpen: () => void;
  children: React.ReactNode;
}) {
  const Comp = asChild ? Slot : 'button';
  return <Comp onClick={onOpen}>{children}</Comp>;
}
```

</details>

<details>
<summary>Exercise 6 (Hard): Verify `ref` Merging in Vitest</summary>

Test that both a parent `ref` on `<Button asChild ref={parentRef}>` and a child `ref` on `<a ref={childRef}>` point to the exact same `HTMLAnchorElement`.

```tsx
import { createRef } from 'react';
import { render, screen } from '@testing-library/react';
import { describe, expect, it } from 'vitest';
import { Button } from './Button';

describe('Button asChild ref merging', () => {
  it('assigns both parent and child refs to the rendered anchor', () => {
    const parentRef = createRef<HTMLButtonElement>();
    const childRef = createRef<HTMLAnchorElement>();
    render(
      <Button asChild ref={parentRef}>
        <a href="/about" ref={childRef}>About</a>
      </Button>
    );
    const link = screen.getByRole('link', { name: 'About' });
    expect(parentRef.current).toBe(link);
    expect(childRef.current).toBe(link);
  });
});
```

</details>

---

**Navigation:** [← Previous: Headless Architecture & Render Props](./04-headless-and-render-props.md) | [Module Index](./README.md) | [Next: State Reducer Pattern →](./06-state-reducer-pattern.md)
