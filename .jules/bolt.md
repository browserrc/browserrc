## 2024-06-20 - [Optimize Key Modifier Lookups]
**Learning:** In highly repetitive key event handlers (e.g., `processKeyEvent`, `handleKeyUp`), allocating arrays inline for constant values like modifier keys (`['Shift', 'Control', 'Alt', 'Meta']`) causes unnecessary memory allocations and O(n) lookups.
**Action:** Extract static sets of keys into module-level `Set`s to provide O(1) lookups and eliminate per-event array allocations on keypress hot paths.
