## 2024-06-24 - Optimize modifier key lookups
**Learning:** High-frequency event handlers (`processKeyEvent`, `handleKeyUp`) were allocating inline arrays (`["Shift", "Control", "Alt", "Meta"]`) and performing O(n) `.includes()` lookups for every single keypress.
**Action:** Move static array allocations to module-level `Set`s and use `.has()` for O(1) lookups on hot paths to prevent memory churn and improve execution time.
