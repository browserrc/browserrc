## 2024-05-18 - Set vs Array for Hot Path Lookups
**Learning:** In the `KeyProcessor` class, modifier keys are checked on every key event. Using an inline array (`['Shift', 'Control', ...].includes(event.key)`) reallocates the array on every keystroke and performs an O(N) lookup.
**Action:** Lift static lookup lists into module-level `Set` objects for O(1) lookups (`MODIFIER_KEYS.has()`) to reduce garbage collection pressure on high-frequency event handlers.
