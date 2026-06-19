## 2026-06-19 - [Optimize modifier key lookups]
**Learning:** Checking modifier keys inline as `["Shift", "Control", "Alt", "Meta"].includes(event.key)` is inefficient on the hot path (like keypress). Creating the array allocates memory, and `.includes` checks are O(N).
**Action:** Use a module-level `Set` like `MODIFIER_KEYS = new Set(['Shift', ...])` and `MODIFIER_KEYS.has()` for O(1) checking to improve performance, avoiding array allocations and O(N) linear scans.
