# Coding Challenges — Senior Interview Questions & Deep Dives

- **Topic**: `23-interview`
- **React version**: React 19.3
- **Tested with**: React 19.3, TypeScript 7.0, Vitest 5.1
- **Bundle / compiler notes**: Every machine-coding solution separates pure `domain/` logic, `model/` hook state, and pure `ui/` presentation.

> Live machine-coding challenges: Accessible Combobox (layered `model/` + `ui/`), `useUndoRedo` history stack (functional updates, no stale closures), Concurrency-Limited `AsyncQueue`, and Virtual Window Math.

---

## Challenge 1: Accessible Autocomplete (Combobox) — Layered `model/` + `ui/`

### Requirements
1. Keyboard navigation (<kbd>ArrowDown</kbd>, <kbd>ArrowUp</kbd>, <kbd>Enter</kbd>, <kbd>Escape</kbd>) with wrap-around.
2. WAI-ARIA `role="combobox"`, `aria-expanded`, `aria-controls`, `aria-activedescendant`, and `role="listbox"` / `role="option"`.
3. Stable item keys (never `idx`) and strict separation between `model/` state and pure `ui/` rendering.

### `model/useComboboxViewModel.ts`
```ts
import { useId, useState } from 'react';

export interface UseComboboxOptions<T> {
  items: readonly T[];
  filterFn: (query: string, item: T) => boolean;
  getItemKey: (item: T) => string;
  getItemLabel: (item: T) => string;
  onSelect: (item: T) => void;
}

export function useComboboxViewModel<T>({
  items,
  filterFn,
  getItemKey,
  getItemLabel,
  onSelect,
}: UseComboboxOptions<T>) {
  const [query, setQuery] = useState('');
  const [isOpen, setIsOpen] = useState(false);
  const [highlightedIndex, setHighlightedIndex] = useState(-1);
  const listboxId = useId();

  const filteredItems = items.filter((item) => filterFn(query, item));

  const handleQueryChange = (nextQuery: string) => {
    setQuery(nextQuery);
    setIsOpen(true);
    setHighlightedIndex(0);
  };

  const handleSelectItem = (item: T) => {
    setQuery(getItemLabel(item));
    setIsOpen(false);
    setHighlightedIndex(-1);
    onSelect(item);
  };

  const handleKeyDown = (e: React.KeyboardEvent<HTMLInputElement>) => {
    if (!isOpen) {
      if (e.key === 'ArrowDown' || e.key === 'ArrowUp') {
        e.preventDefault();
        setIsOpen(true);
        setHighlightedIndex(filteredItems.length > 0 ? 0 : -1);
      }
      return;
    }

    if (filteredItems.length === 0 && e.key !== 'Escape') return;

    switch (e.key) {
      case 'ArrowDown':
        e.preventDefault();
        setHighlightedIndex((prev) => (prev + 1) % filteredItems.length);
        break;
      case 'ArrowUp':
        e.preventDefault();
        setHighlightedIndex((prev) => (prev - 1 + filteredItems.length) % filteredItems.length);
        break;
      case 'Enter':
        e.preventDefault();
        if (highlightedIndex >= 0 && filteredItems[highlightedIndex]) {
          handleSelectItem(filteredItems[highlightedIndex]);
        }
        break;
      case 'Escape':
        e.preventDefault();
        setIsOpen(false);
        break;
    }
  };

  return {
    query,
    isOpen,
    highlightedIndex,
    listboxId,
    filteredItems,
    getItemKey,
    getItemLabel,
    onOpen: () => setIsOpen(true),
    onQueryChange: handleQueryChange,
    onKeyDown: handleKeyDown,
    onSelectItem: handleSelectItem,
  };
}
```

### `ui/ComboboxView.tsx` (Pure Presentational — Props In, Events Out)
```tsx
export interface ComboboxViewProps<T> {
  label: string;
  query: string;
  isOpen: boolean;
  highlightedIndex: number;
  listboxId: string;
  filteredItems: readonly T[];
  getItemKey: (item: T) => string;
  getItemLabel: (item: T) => string;
  onOpen: () => void;
  onQueryChange: (value: string) => void;
  onKeyDown: (e: React.KeyboardEvent<HTMLInputElement>) => void;
  onSelectItem: (item: T) => void;
}

export function ComboboxView<T>({
  label,
  query,
  isOpen,
  highlightedIndex,
  listboxId,
  filteredItems,
  getItemKey,
  getItemLabel,
  onOpen,
  onQueryChange,
  onKeyDown,
  onSelectItem,
}: ComboboxViewProps<T>) {
  const activeItem = highlightedIndex >= 0 ? filteredItems[highlightedIndex] : undefined;
  const activeDescendantId = activeItem ? `${listboxId}-${getItemKey(activeItem)}` : undefined;

  return (
    <div className="relative w-72">
      <label className="mb-1 block text-sm font-medium">{label}</label>
      <input
        type="text"
        role="combobox"
        aria-expanded={isOpen}
        aria-controls={listboxId}
        aria-autocomplete="list"
        aria-activedescendant={activeDescendantId}
        value={query}
        onChange={(e) => onQueryChange(e.target.value)}
        onFocus={onOpen}
        onKeyDown={onKeyDown}
        placeholder="Type to search..."
      />

      {isOpen && filteredItems.length > 0 ? (
        <ul id={listboxId} role="listbox" className="absolute z-10 mt-1 max-h-60 w-full overflow-y-auto border bg-white shadow">
          {filteredItems.map((item, idx) => {
            const key = getItemKey(item);
            const isHighlighted = highlightedIndex === idx;
            return (
              <li
                key={key}
                id={`${listboxId}-${key}`}
                role="option"
                aria-selected={isHighlighted}
                onMouseDown={(e) => e.preventDefault()}
                onClick={() => onSelectItem(item)}
                className={isHighlighted ? 'bg-blue-600 text-white' : 'text-slate-800'}
              >
                {getItemLabel(item)}
              </li>
            );
          })}
        </ul>
      ) : null}
    </div>
  );
}
```

---

## Challenge 2: Implement a Stale-Closure-Safe `useUndoRedo` History Hook

### Why Functional `setHistory((prev) => ...)` Matters
Storing `{ past, present, future }` in a single state object guarantees atomic updates and prevents stale closures when `undo()`, `redo()`, or `set()` are called in rapid succession.

```ts
// model/useUndoRedo.ts
import { useCallback, useState } from 'react';

interface HistoryState<T> {
  past: T[];
  present: T;
  future: T[];
}

export function useUndoRedo<T>(initialPresent: T) {
  const [history, setHistory] = useState<HistoryState<T>>({
    past: [],
    present: initialPresent,
    future: [],
  });

  const set = useCallback((nextPresent: T) => {
    setHistory((curr) => {
      if (Object.is(curr.present, nextPresent)) return curr;
      return {
        past: [...curr.past, curr.present],
        present: nextPresent,
        future: [],
      };
    });
  }, []);

  const undo = useCallback(() => {
    setHistory((curr) => {
      if (curr.past.length === 0) return curr;
      const previous = curr.past[curr.past.length - 1];
      return {
        past: curr.past.slice(0, -1),
        present: previous,
        future: [curr.present, ...curr.future],
      };
    });
  }, []);

  const redo = useCallback(() => {
    setHistory((curr) => {
      if (curr.future.length === 0) return curr;
      const [next, ...restFuture] = curr.future;
      return {
        past: [...curr.past, curr.present],
        present: next,
        future: restFuture,
      };
    });
  }, []);

  return {
    state: history.present,
    canUndo: history.past.length > 0,
    canRedo: history.future.length > 0,
    set,
    undo,
    redo,
  };
}
```

---

## Challenge 3: Implement a Concurrency-Limited `AsyncQueue` (Upload / API Throttling)

```ts
// shared/utils/asyncQueue.ts (pure TS utility — zero React)
export class AsyncQueue {
  private activeCount = 0;
  private readonly queue: Array<() => void> = [];

  constructor(private readonly concurrency: number) {
    if (concurrency < 1) throw new Error('Concurrency must be >= 1');
  }

  enqueue<T>(task: () => Promise<T>): Promise<T> {
    return new Promise<T>((resolve, reject) => {
      const run = () => {
        this.activeCount += 1;
        task()
          .then(resolve, reject)
          .finally(() => {
            this.activeCount -= 1;
            const next = this.queue.shift();
            if (next) next();
          });
      };

      if (this.activeCount < this.concurrency) {
        run();
      } else {
        this.queue.push(run);
      }
    });
  }
}
```

---

## Challenge 4: Implement Pure Virtual Window Range Math (`domain/` Utility)

Interviewers love asking for the core math behind virtualized lists before reaching for `@tanstack/react-virtual`:

```ts
// domain/virtualWindow.ts (pure TS — testable in Vitest with zero DOM)
export interface VirtualRange {
  startIndex: number;
  endIndex: number;
  offsetTop: number;
  totalHeight: number;
}

export function computeVirtualRange(params: {
  scrollTop: number;
  viewportHeight: number;
  itemHeight: number;
  itemCount: number;
  overscan?: number;
}): VirtualRange {
  const { scrollTop, viewportHeight, itemHeight, itemCount, overscan = 3 } = params;
  if (itemCount === 0 || itemHeight <= 0) {
    return { startIndex: 0, endIndex: -1, offsetTop: 0, totalHeight: 0 };
  }

  const rawStart = Math.floor(scrollTop / itemHeight);
  const visibleCount = Math.ceil(viewportHeight / itemHeight);
  const startIndex = Math.max(0, rawStart - overscan);
  const endIndex = Math.min(itemCount - 1, rawStart + visibleCount + overscan);

  return {
    startIndex,
    endIndex,
    offsetTop: startIndex * itemHeight,
    totalHeight: itemCount * itemHeight,
  };
}
```

---

**Navigation:** [← Previous: Frontend System Design](./11-frontend-system-design.md) | [Module Index](./README.md) | [Next: RHF & Forms Q&A →](./13-rhf-and-forms-qa.md)
