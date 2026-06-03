## 2026-06-03 - [O(1) Set lookup in hot paths]
**Learning:** Inline arrays on hot paths like key event handlers cause garbage collection churn and O(N) lookups.
**Action:** Use module-level Set constants for O(1) lookup and zero allocation on frequently invoked handlers.
