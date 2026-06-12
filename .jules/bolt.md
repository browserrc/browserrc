## 2024-03-24 - [Optimize KeyProcessor Modifier Checks]
**Learning:** Checking against an inline array via `.includes()` on every keystroke (`processKeyEvent` and `handleKeyUp`) creates unnecessary garbage and results in O(N) lookup.
**Action:** Extract static modifier key arrays into a module-level `Set` (`MODIFIER_KEYS`) for O(1) performance on hot paths without sacrificing code readability.
