## 2024-05-14 - [KeyProcessor Hot Path Allocation Optimization]
**Learning:** In highly trafficked hot paths (like keypress handlers), unconditionally calling functions that allocate new context objects (`buildContextWithState`) before triggering hooks can introduce unnecessary memory allocation overhead.
**Action:** When working on generic event processing loops, dynamically check if there are actual listeners registered to a given event/hook (e.g., `this.onKey.count > 0`) prior to generating and passing context payloads to optimize hot paths.
