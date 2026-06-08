## 2024-03-24 - [Optimize KeyProcessor Hot Path]
**Learning:** High-frequency event listeners like `processKeyEvent` and `handleKeyUp` in `core/keyProcessor.js` were allocating new arrays and doing O(N) lookups via `includes()` on every keystroke, which causes unnecessary garbage collection and CPU overhead.
**Action:** When working on input-heavy browser extension frameworks, always use module-level `Set` constants for static lookup lists on hot paths to guarantee O(1) performance and eliminate GC churn per event.
