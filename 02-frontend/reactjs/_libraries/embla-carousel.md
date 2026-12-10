# Embla Carousel (`embla-carousel-react`)

- **Category**: UI Primitives
- **Package**: `embla-carousel-react`
- **Version tested**: `8.x` (verified late 2026)
- **Maintenance status**: Active
- **Architecture layer**: `ui/` | `shared/ui/`

---

## 1. Purpose & When to Use (and Not Use)

`embla-carousel-react` is a lightweight, dependency-free, headless carousel engine with physics-based touch/pointer dragging, snap points, loop support, and official plugins (Autoplay, ClassNames, AutoHeight). You own 100% of the HTML, Tailwind styles, and ARIA attributes.

**Use it when:**
- Building product image galleries, media carousels, or horizontal card sliders that need smooth touch physics and keyboard/button controls.

**Do NOT use it when:**
- A simple horizontal CSS `overflow-x: auto; scroll-snap-type: x mandatory` strip already satisfies the UX — CSS scroll snap needs zero JavaScript.
- Hiding critical primary content inside auto-advancing hero carousels (poor accessibility and conversion).

---

## 2. Installation & Setup

```bash
npm install embla-carousel-react
```

- Optional plugins (`embla-carousel-autoplay`, `embla-carousel-auto-height`) are separate tree-shakeable packages.
- Requires `overflow-hidden` on the viewport element and `flex` on the track container.

---

## 3. Minimal Layered Example

Embla lives strictly in `ui/` or `shared/ui/` receiving slide view items via props.

```tsx
// src/shared/ui/Carousel.tsx — UI only (no api/, state/, or model/ imports)
import useEmblaCarousel from 'embla-carousel-react';
import { useCallback, useEffect, useState, type ReactNode } from 'react';

export interface CarouselProps {
  label: string;
  slides: { id: string; content: ReactNode }[];
}

export function Carousel({ label, slides }: CarouselProps) {
  const [emblaRef, emblaApi] = useEmblaCarousel({ loop: false, align: 'start' });
  const [canPrev, setCanPrev] = useState(false);
  const [canNext, setCanNext] = useState(false);

  const syncButtons = useCallback(() => {
    if (!emblaApi) return;
    setCanPrev(emblaApi.canScrollPrev());
    setCanNext(emblaApi.canScrollNext());
  }, [emblaApi]);

  useEffect(() => {
    if (!emblaApi) return;
    syncButtons();
    emblaApi.on('select', syncButtons);
    emblaApi.on('reInit', syncButtons);
    return () => {
      emblaApi.off('select', syncButtons);
      emblaApi.off('reInit', syncButtons);
    };
  }, [emblaApi, syncButtons]);

  return (
    <section aria-roledescription="carousel" aria-label={label} className="space-y-3">
      <div ref={emblaRef} className="overflow-hidden rounded-lg border">
        <div className="flex">
          {slides.map((slide) => (
            <div key={slide.id} className="min-w-0 flex-[0_0_100%] p-4">
              {slide.content}
            </div>
          ))}
        </div>
      </div>

      <div className="flex gap-2">
        <button
          type="button"
          onClick={() => emblaApi?.scrollPrev()}
          disabled={!canPrev}
          className="rounded border px-3 py-1 text-sm disabled:opacity-40"
        >
          Prev
        </button>
        <button
          type="button"
          onClick={() => emblaApi?.scrollNext()}
          disabled={!canNext}
          className="rounded border px-3 py-1 text-sm disabled:opacity-40"
        >
          Next
        </button>
      </div>
    </section>
  );
}
```

---

## 4. Key API Reference

| Export / Hook / Component | Role | Layer | Notes |
| :--- | :--- | :--- | :--- |
| `useEmblaCarousel(opts?, plugins?)` | Returns `[viewportRef, emblaApi]` | `ui/` | Attach `viewportRef` to the `overflow-hidden` element |
| `emblaApi.scrollPrev()` / `scrollNext()` | Navigates one snap point | `ui/` | Guard with `?.` before mount |
| `emblaApi.canScrollPrev()` / `canScrollNext()` | Computes button disabled state | `ui/` | Update on `'select'` and `'reInit'` events |
| `emblaApi.selectedScrollSnap()` | Active slide index | `ui/` | Use for pagination dots |
| `emblaApi.on(event, cb)` | Subscribes to `'select'`, `'scroll'`, `'reInit'` | `ui/` | Always clean up with `emblaApi.off(...)` |

---

## 5. Gotchas & Common Mistakes

- **Missing `min-w-0` on flex slide items:** Without `min-w-0` and `flex-[0_0_100%]` (or `shrink-0`), flex children refuse to shrink or measure correctly inside the carousel track.
- **Attaching `emblaRef` to the flex track instead of the outer `overflow-hidden` viewport:** Embla expects `viewportRef` on the scrollable frame whose *first child* is the flex container.
- **Forgetting `aria-roledescription="carousel"` and Prev/Next button labels:** Headless means you must provide accessible controls for keyboard and screen-reader users.

---

## 6. Layer Fit & Replaceability

`embla-carousel-react` is strictly a `shared/ui/` or `ui/` component concern. Wrapping it inside `shared/ui/Carousel.tsx` lets feature components pass declarative `slides` without ever importing `embla-carousel-react`, making it easy to swap for CSS scroll-snap or another carousel engine later.

---

## 7. Official Links & Further Reading

- [Official Docs (`embla-carousel.com`)](https://www.embla-carousel.com/get-started/react/)
- Deep dive in this track: [Pointer Events & Gesture Hooks](../25-browser-apis-in-react/18-pointer-events-and-gesture-hooks.md)
