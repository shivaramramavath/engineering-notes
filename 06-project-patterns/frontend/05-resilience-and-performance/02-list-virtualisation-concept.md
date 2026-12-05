# List Virtualisation Concept

- Rendering 10,000 DOM rows freezes scrolling and bloats memory.
- **Virtualisation (Windowing):** Render only the ~20–40 items visible in the scroll viewport (+ small overscan buffer), positioning them via container height + `translateY` offset.
