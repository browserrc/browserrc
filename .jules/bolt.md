## 2024-05-17 - Optimize hot path modifier key lookups
**Learning:** Found repetitive array initialization inside `processKeyEvent` and `handleKeyUp` methods within `KeyProcessor`. These run on every key event. Using an array `includes` lookup is O(N) and allocates memory each time.
**Action:** Lift static array of allowed strings (`["Shift", "Control", "Alt", "Meta"]`) to a module-scoped `Set` (`MODIFIER_KEYS`). This provides O(1) lookups and eliminates per-keystroke allocations without sacrificing readability.
