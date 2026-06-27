## 2024-06-11 - [Optimize Keypress Hot Path modifier lookup]
**Learning:** In the `KeyProcessor` class, an array of modifier keys was being instantiated and searched sequentially (`includes`) on every single keystroke event, leading to unnecessary allocations and slow lookup time on an extremely hot path.
**Action:** When handling frequent, repetitive events (like a keypress or mouse movement listener), extract static configuration structures (like lookup arrays) to the module level and use `Set` for O(1) lookups to avoid allocation and iteration overhead per event.
