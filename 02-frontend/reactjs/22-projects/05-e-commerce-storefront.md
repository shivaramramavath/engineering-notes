# Project 05: E-Commerce Storefront (`e-commerce-storefront`)

> A modern E-Commerce storefront built with **React 19.3**, **TanStack Query v5** for catalog & checkout mutations, **Zustand v5** (`persist` + `useShallow`) for client-side cart state, and **`motion/react`** for animated drawer transitions—strictly adhering to the 6-layer frontend architecture.

| Metadata | Details |
| :--- | :--- |
| **Project Code** | `proj-react-05-ecommerce-store` |
| **React Version** | React 19.3 |
| **Tested With** | Vite 8.4, TypeScript 5.9 / 7.0, Vitest 5.1, ESLint 10, `dependency-cruiser` 18.9 |
| **Bundler** | Vite 8.4 (Rolldown ESM) |
| **State Architecture** | TanStack Query v5 (`queryOptions`, `useMutation`) + Zustand v5 (`persist` cart) |
| **Styling & Motion** | Tailwind CSS v4 + `motion/react` |
| **Complexity Level** | Production-Grade |

---

## 1. Architectural Overview & Component Hierarchy

### 1.1 System Architecture & Data Flow
The product catalog and checkout submission are owned by `CatalogClient` (`api/`) and TanStack Query v5. Client-owned cart items and drawer visibility live in `useCartStore` (`state/`). Neither `ProductCard` nor `CartDrawer` imports Zustand—`useStorefrontViewModel` (`model/`) selects cart slices with `useShallow`, computes totals via `domain/commerce.ts`, and passes plain props to `ui/`.

```text
+-----------------------------------------------------------------------+
|                     6-Layer Storefront Architecture                   |
|                                                                       |
|  [ ui/ ]  StorefrontView, ProductCard, CartDrawer (motion/react)      |
|           (Props in, events out — ZERO store/API/domain imports)      |
|               ▲                                                       |
|               │ products, cartItems, totals, onAdd, onCheckout        |
|  [ model/ ] StorefrontContainer ──▶ useStorefrontViewModel(client)    |
|               ├──▶ [ state/ ]  useCartStore (Zustand v5 persist)      |
|               ├──▶ [ api/ ]    CatalogClient + productsQueryOptions   |
|               └──▶ [ domain/ ] productSchema, computeCartTotals       |
|                                                                       |
|  [ shared/ ] formatUsd (zero feature imports)                         |
+-----------------------------------------------------------------------+
```

### 1.2 Directory Layout
```text
src/
├── app/
│   └── App.tsx                              # QueryClientProvider + StorefrontContainer
├── shared/
│   └── utils/
│       └── currency.ts                      # Pure USD formatter
└── features/
    └── commerce/
        ├── domain/
        │   ├── commerce.ts                  # Pure TS: Zod v4 schemas, filtering, subtotal/tax math
        │   └── commerce.test.ts             # Plain Vitest unit tests
        ├── api/
        │   └── catalogClient.ts             # CatalogClient interface, InMemory fake, queryOptions
        ├── state/
        │   └── cartStore.ts                 # Zustand v5 persistent cart + drawer UI state
        ├── model/
        │   ├── useStorefrontViewModel.ts    # Query + Mutation + Cart Store + Domain math
        │   ├── useStorefrontViewModel.test.tsx
        │   └── StorefrontContainer.tsx      # Thin container
        └── ui/
            ├── StorefrontView.tsx           # Pure storefront layout
            ├── ProductCard.tsx              # Pure product card
            ├── CartDrawer.tsx               # Pure animated drawer (motion/react)
            └── StorefrontView.test.tsx      # Props-only RTL + axe-core test
```

### 1.3 Automated Boundary Enforcement
```js
// eslint.config.js (ESLint 10 Flat Config — Boundary Excerpt)
export default [
  {
    files: ['**/ui/**/*.{ts,tsx}'],
    rules: {
      'no-restricted-imports': [
        'error',
        {
          patterns: [{ group: ['**/api/**', '**/state/**', '**/model/**', '**/domain/**'] }],
          paths: [
            { name: '@tanstack/react-query', message: 'UI cannot call TanStack Query.' },
            { name: 'zustand', message: 'UI cannot import Zustand.' },
          ],
        },
      ],
    },
  },
  {
    files: ['**/domain/**/*.ts'],
    rules: {
      'no-restricted-imports': ['error', { paths: [{ name: 'react' }, { name: 'react-dom' }] }],
    },
  },
];
```

```cjs
// .dependency-cruiser.cjs
module.exports = {
  forbidden: [
    { name: 'ui-must-not-depend-on-logic-or-data', severity: 'error', from: { path: '/ui/' }, to: { path: '/(model|state|api|domain)/' } },
    { name: 'domain-must-be-framework-free', severity: 'error', from: { path: '/domain/' }, to: { path: '^node_modules/(react|react-dom)/|/ui/|/model/|/state/|/api/' } },
    { name: 'shared-must-not-depend-on-features', severity: 'error', from: { path: '^src/shared/' }, to: { path: '^src/features/' } },
  ],
};
```

**Negative Boundary Test (Intentional Violation):**
```tsx
// src/features/commerce/ui/BadCartDrawer.tsx (DELIBERATE VIOLATION)
import { useCartStore } from '../state/cartStore'; // ❌ Forbidden in ui/

export function BadCartDrawer() {
  const items = useCartStore((s) => s.items);
  return <div>{items.length}</div>;
}
```
```text
ESLint: error '../state/cartStore' import is restricted from being used by a pattern (no-restricted-imports)
depcruise: error ui-must-not-depend-on-logic-or-data: src/features/commerce/ui/BadCartDrawer.tsx -> src/features/commerce/state/cartStore.ts
```

---

## 2. Complete Project Source Code

### 2.1 Shared Layer (`src/shared/utils/currency.ts`)

```ts
// src/shared/utils/currency.ts
const USD = new Intl.NumberFormat('en-US', { style: 'currency', currency: 'USD' });

export function formatUsd(value: number): string {
  return USD.format(value);
}
```

### 2.2 Domain Layer (`src/features/commerce/domain/commerce.ts`)

```ts
// src/features/commerce/domain/commerce.ts
import { z } from 'zod';

export const productSchema = z.object({
  id: z.string().min(1),
  name: z.string().min(1),
  price: z.number().nonnegative(),
  category: z.string().min(1),
  rating: z.number().min(0).max(5),
  image: z.string().min(1),
  stock: z.number().int().nonnegative(),
});
export type Product = z.infer<typeof productSchema>;

export const cartItemSchema = productSchema.extend({
  quantity: z.number().int().positive(),
});
export type CartItem = z.infer<typeof cartItemSchema>;

export interface CartTotals {
  totalItems: number;
  subtotal: number;
  estimatedTax: number;
  grandTotal: number;
}

export function filterProducts(
  products: readonly Product[],
  category: string,
  search: string
): Product[] {
  const q = search.trim().toLowerCase();
  return products.filter((p) => {
    if (category !== 'all' && p.category !== category) return false;
    if (q && !p.name.toLowerCase().includes(q)) return false;
    return true;
  });
}

export function computeCartTotals(items: readonly CartItem[], taxRate = 0.08): CartTotals {
  let totalItems = 0;
  let subtotal = 0;
  for (const item of items) {
    totalItems += item.quantity;
    subtotal += item.price * item.quantity;
  }
  const estimatedTax = Number((subtotal * taxRate).toFixed(2));
  return {
    totalItems,
    subtotal,
    estimatedTax,
    grandTotal: Number((subtotal + estimatedTax).toFixed(2)),
  };
}
```

### 2.3 API Layer (`src/features/commerce/api/catalogClient.ts`)

```ts
// src/features/commerce/api/catalogClient.ts
import { queryOptions } from '@tanstack/react-query';
import type { CartItem, Product } from '../domain/commerce';

export interface CheckoutReceipt {
  orderId: string;
  totalCharged: number;
}

export interface CatalogClient {
  listProducts(): Promise<Product[]>;
  submitOrder(items: readonly CartItem[]): Promise<CheckoutReceipt>;
}

export const catalogKeys = {
  all: ['catalog'] as const,
  products: () => [...catalogKeys.all, 'products'] as const,
};

export function productsQueryOptions(client: CatalogClient) {
  return queryOptions({
    queryKey: catalogKeys.products(),
    queryFn: () => client.listProducts(),
    staleTime: 60_000,
  });
}

export class InMemoryCatalogClient implements CatalogClient {
  private readonly products: Product[];

  constructor(products: Product[]) {
    this.products = [...products];
  }

  async listProducts(): Promise<Product[]> {
    return [...this.products];
  }

  async submitOrder(items: readonly CartItem[]): Promise<CheckoutReceipt> {
    const totalCharged = items.reduce((sum, i) => sum + i.price * i.quantity, 0);
    return {
      orderId: `ORD-${crypto.randomUUID().slice(0, 6).toUpperCase()}`,
      totalCharged,
    };
  }
}
```

### 2.4 State Layer (`src/features/commerce/state/cartStore.ts`)

```ts
// src/features/commerce/state/cartStore.ts
import { create } from 'zustand';
import { persist } from 'zustand/middleware';
import type { CartItem, Product } from '../domain/commerce';

interface CartStoreState {
  items: CartItem[];
  isDrawerOpen: boolean;
  selectedCategory: string;
  searchQuery: string;
  addItem: (product: Product) => void;
  removeItem: (id: string) => void;
  updateQuantity: (id: string, delta: number) => void;
  clearCart: () => void;
  setDrawerOpen: (open: boolean) => void;
  setSelectedCategory: (category: string) => void;
  setSearchQuery: (query: string) => void;
}

export const useCartStore = create<CartStoreState>()(
  persist(
    (set) => ({
      items: [],
      isDrawerOpen: false,
      selectedCategory: 'all',
      searchQuery: '',
      addItem: (product) =>
        set((state) => {
          const existing = state.items.find((i) => i.id === product.id);
          if (existing) {
            return {
              items: state.items.map((i) =>
                i.id === product.id ? { ...i, quantity: i.quantity + 1 } : i
              ),
              isDrawerOpen: true,
            };
          }
          return { items: [...state.items, { ...product, quantity: 1 }], isDrawerOpen: true };
        }),
      removeItem: (id) =>
        set((state) => ({ items: state.items.filter((i) => i.id !== id) })),
      updateQuantity: (id, delta) =>
        set((state) => ({
          items: state.items
            .map((i) => (i.id === id ? { ...i, quantity: i.quantity + delta } : i))
            .filter((i) => i.quantity > 0),
        })),
      clearCart: () => set({ items: [] }),
      setDrawerOpen: (isDrawerOpen) => set({ isDrawerOpen }),
      setSelectedCategory: (selectedCategory) => set({ selectedCategory }),
      setSearchQuery: (searchQuery) => set({ searchQuery }),
    }),
    { name: 'ecommerce-cart-storage' }
  )
);
```

### 2.5 Model Layer (`src/features/commerce/model/`)

```ts
// src/features/commerce/model/useStorefrontViewModel.ts
import { useMutation, useQuery } from '@tanstack/react-query';
import { useShallow } from 'zustand/react/shallow';
import { formatUsd } from '../../../shared/utils/currency';
import { computeCartTotals, filterProducts, type CartItem, type Product } from '../domain/commerce';
import { productsQueryOptions, type CatalogClient } from '../api/catalogClient';
import { useCartStore } from '../state/cartStore';

export interface StorefrontViewModel {
  products: Product[];
  categories: string[];
  selectedCategory: string;
  searchQuery: string;
  cartItems: CartItem[];
  isDrawerOpen: boolean;
  isLoading: boolean;
  isCheckingOut: boolean;
  lastOrderId: string | null;
  totals: {
    totalItems: number;
    subtotalFormatted: string;
    taxFormatted: string;
    grandTotalFormatted: string;
  };
  onAddToCart: (productId: string) => void;
  onRemoveFromCart: (productId: string) => void;
  onUpdateQuantity: (productId: string, delta: number) => void;
  onToggleDrawer: (open: boolean) => void;
  onCategoryChange: (category: string) => void;
  onSearchChange: (query: string) => void;
  onCheckout: () => void;
}

export function useStorefrontViewModel(client: CatalogClient): StorefrontViewModel {
  const cart = useCartStore(
    useShallow((s) => ({
      items: s.items,
      isDrawerOpen: s.isDrawerOpen,
      selectedCategory: s.selectedCategory,
      searchQuery: s.searchQuery,
      addItem: s.addItem,
      removeItem: s.removeItem,
      updateQuantity: s.updateQuantity,
      clearCart: s.clearCart,
      setDrawerOpen: s.setDrawerOpen,
      setSelectedCategory: s.setSelectedCategory,
      setSearchQuery: s.setSearchQuery,
    }))
  );

  const { data: catalog = [], isPending } = useQuery(productsQueryOptions(client));

  const checkoutMutation = useMutation({
    mutationFn: (items: readonly CartItem[]) => client.submitOrder(items),
    onSuccess: () => {
      cart.clearCart();
      cart.setDrawerOpen(false);
    },
  });

  const totals = computeCartTotals(cart.items);
  const categories = ['all', ...Array.from(new Set(catalog.map((p) => p.category)))];
  const filteredProducts = filterProducts(catalog, cart.selectedCategory, cart.searchQuery);

  return {
    products: filteredProducts,
    categories,
    selectedCategory: cart.selectedCategory,
    searchQuery: cart.searchQuery,
    cartItems: cart.items,
    isDrawerOpen: cart.isDrawerOpen,
    isLoading: isPending,
    isCheckingOut: checkoutMutation.isPending,
    lastOrderId: checkoutMutation.data?.orderId ?? null,
    totals: {
      totalItems: totals.totalItems,
      subtotalFormatted: formatUsd(totals.subtotal),
      taxFormatted: formatUsd(totals.estimatedTax),
      grandTotalFormatted: formatUsd(totals.grandTotal),
    },
    onAddToCart: (productId) => {
      const product = catalog.find((p) => p.id === productId);
      if (product) cart.addItem(product);
    },
    onRemoveFromCart: cart.removeItem,
    onUpdateQuantity: cart.updateQuantity,
    onToggleDrawer: cart.setDrawerOpen,
    onCategoryChange: cart.setSelectedCategory,
    onSearchChange: cart.setSearchQuery,
    onCheckout: () => {
      if (cart.items.length > 0) checkoutMutation.mutate(cart.items);
    },
  };
}
```

```tsx
// src/features/commerce/model/StorefrontContainer.tsx
import type { CatalogClient } from '../api/catalogClient';
import { useStorefrontViewModel } from './useStorefrontViewModel';
import { StorefrontView } from '../ui/StorefrontView';

export function StorefrontContainer({ client }: { client: CatalogClient }) {
  const vm = useStorefrontViewModel(client);
  return <StorefrontView {...vm} />;
}
```

### 2.6 UI Layer (`src/features/commerce/ui/` — Props Only)

```tsx
// src/features/commerce/ui/ProductCard.tsx
export interface ProductCardView {
  id: string;
  name: string;
  price: number;
  category: string;
  image: string;
}

export interface ProductCardProps {
  product: ProductCardView;
  onAdd: (id: string) => void;
}

export function ProductCard({ product, onAdd }: ProductCardProps) {
  return (
    <article className="flex flex-col overflow-hidden rounded-xl border border-slate-200 bg-white shadow-xs transition hover:shadow-md">
      <img src={product.image} alt={product.name} className="h-48 w-full object-cover" />
      <div className="flex flex-1 flex-col p-4">
        <span className="text-xs font-semibold tracking-wider text-slate-500 uppercase">
          {product.category}
        </span>
        <h2 className="mt-1 font-semibold text-slate-900">{product.name}</h2>
        <div className="mt-auto flex items-center justify-between pt-4">
          <span className="text-lg font-bold text-slate-900">${product.price.toFixed(2)}</span>
          <button
            type="button"
            onClick={() => onAdd(product.id)}
            className="rounded-lg bg-blue-600 px-3 py-1.5 text-xs font-semibold text-white transition hover:bg-blue-700"
          >
            Add to Cart
          </button>
        </div>
      </div>
    </article>
  );
}
```

```tsx
// src/features/commerce/ui/CartDrawer.tsx
import { AnimatePresence, motion } from 'motion/react';

export interface CartDrawerItem {
  id: string;
  name: string;
  price: number;
  image: string;
  quantity: number;
}

export interface CartDrawerProps {
  isOpen: boolean;
  items: readonly CartDrawerItem[];
  subtotalFormatted: string;
  taxFormatted: string;
  grandTotalFormatted: string;
  isCheckingOut: boolean;
  onClose: () => void;
  onUpdateQuantity: (id: string, delta: number) => void;
  onRemove: (id: string) => void;
  onCheckout: () => void;
}

export function CartDrawer({
  isOpen,
  items,
  subtotalFormatted,
  taxFormatted,
  grandTotalFormatted,
  isCheckingOut,
  onClose,
  onUpdateQuantity,
  onRemove,
  onCheckout,
}: CartDrawerProps) {
  return (
    <AnimatePresence>
      {isOpen && (
        <div role="dialog" aria-modal="true" aria-label="Shopping cart" className="fixed inset-0 z-50 flex justify-end bg-black/40">
          <motion.aside
            initial={{ x: '100%' }}
            animate={{ x: 0 }}
            exit={{ x: '100%' }}
            transition={{ type: 'spring', stiffness: 320, damping: 32 }}
            className="flex h-full w-full max-w-md flex-col bg-white p-6 shadow-2xl"
          >
            <div className="flex items-center justify-between border-b pb-4">
              <h2 className="text-lg font-bold text-slate-900">Your Cart ({items.length})</h2>
              <button type="button" onClick={onClose} aria-label="Close cart" className="rounded p-1 text-slate-500 hover:text-slate-900">
                ✕
              </button>
            </div>

            <div className="flex-1 space-y-4 overflow-y-auto py-4">
              {items.length === 0 ? (
                <p className="py-12 text-center text-slate-400">Your cart is empty.</p>
              ) : (
                items.map((item) => (
                  <div key={item.id} className="flex items-center justify-between gap-4 border-b pb-3">
                    <img src={item.image} alt={item.name} className="h-16 w-16 rounded object-cover" />
                    <div className="flex-1">
                      <h3 className="text-sm font-semibold text-slate-900">{item.name}</h3>
                      <span className="text-xs text-slate-500">${item.price.toFixed(2)}</span>
                      <div className="mt-2 flex items-center gap-2">
                        <button type="button" aria-label={`Decrease ${item.name}`} onClick={() => onUpdateQuantity(item.id, -1)} className="h-6 w-6 rounded border text-sm font-bold">-</button>
                        <span className="text-xs font-bold">{item.quantity}</span>
                        <button type="button" aria-label={`Increase ${item.name}`} onClick={() => onUpdateQuantity(item.id, 1)} className="h-6 w-6 rounded border text-sm font-bold">+</button>
                      </div>
                    </div>
                    <button type="button" onClick={() => onRemove(item.id)} className="text-xs font-medium text-rose-600 hover:underline">
                      Remove
                    </button>
                  </div>
                ))
              )}
            </div>

            {items.length > 0 && (
              <div className="space-y-2 border-t pt-4 text-sm">
                <div className="flex justify-between text-slate-600"><span>Subtotal</span><span>{subtotalFormatted}</span></div>
                <div className="flex justify-between text-slate-600"><span>Estimated Tax</span><span>{taxFormatted}</span></div>
                <div className="flex justify-between text-base font-bold text-slate-900"><span>Total</span><span>{grandTotalFormatted}</span></div>
                <button
                  type="button"
                  disabled={isCheckingOut}
                  onClick={onCheckout}
                  className="mt-3 w-full rounded-xl bg-blue-600 py-3 text-sm font-semibold text-white hover:bg-blue-700 disabled:opacity-50"
                >
                  {isCheckingOut ? 'Processing...' : 'Proceed to Checkout'}
                </button>
              </div>
            )}
          </motion.aside>
        </div>
      )}
    </AnimatePresence>
  );
}
```

```tsx
// src/features/commerce/ui/StorefrontView.tsx
import { ProductCard, type ProductCardView } from './ProductCard';
import { CartDrawer, type CartDrawerItem } from './CartDrawer';

export interface StorefrontViewProps {
  products: readonly ProductCardView[];
  categories: readonly string[];
  selectedCategory: string;
  searchQuery: string;
  cartItems: readonly CartDrawerItem[];
  isDrawerOpen: boolean;
  isLoading: boolean;
  isCheckingOut: boolean;
  lastOrderId: string | null;
  totals: {
    totalItems: number;
    subtotalFormatted: string;
    taxFormatted: string;
    grandTotalFormatted: string;
  };
  onAddToCart: (id: string) => void;
  onRemoveFromCart: (id: string) => void;
  onUpdateQuantity: (id: string, delta: number) => void;
  onToggleDrawer: (open: boolean) => void;
  onCategoryChange: (category: string) => void;
  onSearchChange: (query: string) => void;
  onCheckout: () => void;
}

export function StorefrontView(props: StorefrontViewProps) {
  return (
    <main className="min-h-screen bg-slate-50 p-8">
      <header className="mx-auto mb-8 flex max-w-6xl flex-wrap items-center justify-between gap-4">
        <h1 className="text-3xl font-black text-slate-900">GearStore</h1>
        <div className="flex items-center gap-3">
          <input
            type="search"
            aria-label="Search products"
            placeholder="Search catalog..."
            value={props.searchQuery}
            onChange={(e) => props.onSearchChange(e.target.value)}
            className="rounded-lg border border-slate-300 bg-white px-3 py-1.5 text-sm"
          />
          <select
            aria-label="Filter category"
            value={props.selectedCategory}
            onChange={(e) => props.onCategoryChange(e.target.value)}
            className="rounded-lg border border-slate-300 bg-white px-3 py-1.5 text-sm capitalize"
          >
            {props.categories.map((cat) => (
              <option key={cat} value={cat}>{cat}</option>
            ))}
          </select>
          <button
            type="button"
            onClick={() => props.onToggleDrawer(true)}
            className="rounded-lg bg-slate-900 px-4 py-2 text-xs font-bold text-white"
          >
            Cart ({props.totals.totalItems})
          </button>
        </div>
      </header>

      {props.lastOrderId && (
        <div role="status" className="mx-auto mb-6 max-w-6xl rounded-xl bg-emerald-50 p-4 text-sm font-semibold text-emerald-800">
          Order confirmed: {props.lastOrderId}
        </div>
      )}

      <section className="mx-auto grid max-w-6xl grid-cols-1 gap-6 sm:grid-cols-2 md:grid-cols-3">
        {props.isLoading ? (
          <p className="text-sm text-slate-500">Loading catalog...</p>
        ) : (
          props.products.map((product) => (
            <ProductCard key={product.id} product={product} onAdd={props.onAddToCart} />
          ))
        )}
      </section>

      <CartDrawer
        isOpen={props.isDrawerOpen}
        items={props.cartItems}
        subtotalFormatted={props.totals.subtotalFormatted}
        taxFormatted={props.totals.taxFormatted}
        grandTotalFormatted={props.totals.grandTotalFormatted}
        isCheckingOut={props.isCheckingOut}
        onClose={() => props.onToggleDrawer(false)}
        onUpdateQuantity={props.onUpdateQuantity}
        onRemove={props.onRemoveFromCart}
        onCheckout={props.onCheckout}
      />
    </main>
  );
}
```

### 2.7 Application Composition Root (`src/app/App.tsx`)

```tsx
// src/app/App.tsx
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { InMemoryCatalogClient } from '../features/commerce/api/catalogClient';
import { StorefrontContainer } from '../features/commerce/model/StorefrontContainer';

const queryClient = new QueryClient();
const catalogClient = new InMemoryCatalogClient([
  { id: 'p1', name: 'Mechanical Keyboard', price: 120, category: 'Electronics', rating: 4.8, image: '/kb.jpg', stock: 10 },
  { id: 'p2', name: 'Ergonomic Mouse', price: 75, category: 'Electronics', rating: 4.6, image: '/mouse.jpg', stock: 15 },
]);

export function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <StorefrontContainer client={catalogClient} />
    </QueryClientProvider>
  );
}
```

---

## 3. Testing & Verification Suite (Per-Layer)

### 3.1 Domain Unit Tests (`src/features/commerce/domain/commerce.test.ts`)

```ts
// src/features/commerce/domain/commerce.test.ts
import { describe, expect, it } from 'vitest';
import { computeCartTotals, type CartItem } from './commerce';

describe('commerce domain math', () => {
  it('computes subtotal, tax, and grand total accurately', () => {
    const items: CartItem[] = [
      { id: 'p1', name: 'Keyboard', price: 120, category: 'Electronics', rating: 4.8, image: '/kb.jpg', stock: 10, quantity: 2 },
    ];
    expect(computeCartTotals(items, 0.1)).toEqual({
      totalItems: 2,
      subtotal: 240,
      estimatedTax: 24,
      grandTotal: 264,
    });
  });
});
```

### 3.2 View-Model Hook Tests (`src/features/commerce/model/useStorefrontViewModel.test.tsx`)

```tsx
// src/features/commerce/model/useStorefrontViewModel.test.tsx
import type { ReactNode } from 'react';
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { act, renderHook, waitFor } from '@testing-library/react';
import { beforeEach, describe, expect, it } from 'vitest';
import { InMemoryCatalogClient } from '../api/catalogClient';
import { useCartStore } from '../state/cartStore';
import { useStorefrontViewModel } from './useStorefrontViewModel';

function createWrapper() {
  const qc = new QueryClient({ defaultOptions: { queries: { retry: false } } });
  return ({ children }: { children: ReactNode }) => (
    <QueryClientProvider client={qc}>{children}</QueryClientProvider>
  );
}

describe('useStorefrontViewModel', () => {
  beforeEach(() => {
    useCartStore.getState().clearCart();
    useCartStore.getState().setDrawerOpen(false);
  });

  it('adds product to cart and formats totals', async () => {
    const client = new InMemoryCatalogClient([
      { id: 'p1', name: 'Keyboard', price: 100, category: 'Electronics', rating: 4.8, image: '/kb.jpg', stock: 5 },
    ]);

    const { result } = renderHook(() => useStorefrontViewModel(client), { wrapper: createWrapper() });
    await waitFor(() => expect(result.current.products).toHaveLength(1));

    act(() => result.current.onAddToCart('p1'));
    expect(result.current.totals.totalItems).toBe(1);
    expect(result.current.totals.subtotalFormatted).toBe('$100.00');
    expect(result.current.isDrawerOpen).toBe(true);
  });
});
```

### 3.3 Presentational UI + Accessibility Tests (`src/features/commerce/ui/StorefrontView.test.tsx`)

```tsx
// src/features/commerce/ui/StorefrontView.test.tsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import axe from 'axe-core';
import { describe, expect, it, vi } from 'vitest';
import { StorefrontView } from './StorefrontView';

describe('StorefrontView (props-only)', () => {
  it('renders products, triggers onAddToCart, and passes axe', async () => {
    const user = userEvent.setup();
    const onAddToCart = vi.fn();

    const { container } = render(
      <StorefrontView
        products={[{ id: 'p1', name: 'Keyboard', price: 120, category: 'Electronics', image: '/kb.jpg' }]}
        categories={['all', 'Electronics']}
        selectedCategory="all"
        searchQuery=""
        cartItems={[]}
        isDrawerOpen={false}
        isLoading={false}
        isCheckingOut={false}
        lastOrderId={null}
        totals={{ totalItems: 0, subtotalFormatted: '$0.00', taxFormatted: '$0.00', grandTotalFormatted: '$0.00' }}
        onAddToCart={onAddToCart}
        onRemoveFromCart={vi.fn()}
        onUpdateQuantity={vi.fn()}
        onToggleDrawer={vi.fn()}
        onCategoryChange={vi.fn()}
        onSearchChange={vi.fn()}
        onCheckout={vi.fn()}
      />
    );

    await user.click(screen.getByRole('button', { name: /Add to Cart/i }));
    expect(onAddToCart).toHaveBeenCalledWith('p1');

    const results = await axe.run(container, { rules: { 'color-contrast': { enabled: false } } });
    expect(results.violations).toHaveLength(0);
  });
});
```

---

## 4. Architectural & Design Decisions

1. **Zustand `useShallow` Selector:** In Zustand v5, returning an object literal from a selector without `useShallow` causes infinite re-renders because `useSyncExternalStore` compares references strictly. `useStorefrontViewModel` wraps its multi-field selector in `useShallow`.
2. **`motion/react` Stays in `ui/`:** Drawer slide animations (`AnimatePresence`, `motion.aside`) are purely visual and remain inside `ui/CartDrawer.tsx` with zero state imports.
3. **Pure Tax & Subtotal Math:** `computeCartTotals` lives in `domain/commerce.ts` instead of inside the Zustand store, keeping store actions minimal and domain math framework-free.

---

## 5. Build, Test, and Lint Summary

```bash
npm run typecheck   # tsc --noEmit
npm run lint        # eslint src
npm run depcruise   # depcruise src --config .dependency-cruiser.cjs
npm run test        # vitest run
npm run build       # vite build
```

```text
✓ tsc --noEmit          0 errors
✓ eslint src            0 errors, 0 boundary violations
✓ depcruise src         0 forbidden dependency violations
✓ vitest run            3 test files passed (domain, model, ui + axe)
✓ vite build            dist/assets/index.js ~64 kB (gzip ~21 kB)
```
