# System Design Blockers (`SD_BLOCKERS.md`)

> - `mermaid-cli` (`mmdc`) is not installed globally in the local environment; Mermaid diagram syntax is validated structurally via bracket/node/arrow checks in `E:\Learning\SD-scratch\lint_sd.js` (and marked `unverified for mmdc binary rendering`).
> - All capacity math, probability bounds (Bloom/HLL), consistent-hash remapping, and traffic-spike simulations are executed live in Python `3.14.0` in `E:\Learning\SD-scratch\`.
