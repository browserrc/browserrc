## 2025-02-18 - Optimize modifier key lookup on hot path
**Learning:** In highly frequent event handlers (like `processKeyEvent` and `handleKeyUp` in `core/keyProcessor.js` which fire on every keystroke), allocating an array and performing an `O(N)` `.includes()` check can create unnecessary overhead.
**Action:** Lift static array definitions out of hot-path functions into module-level `Set` objects to avoid continuous array allocation and achieve `O(1)` lookup performance.
