## 2024-03-24 - [Avoid hook context allocation overhead on hot paths]
**Learning:** In Javascript frameworks containing frequent hook calls (such as on every keystroke), constructing complex context objects unconditionally inside the hot path causes substantial allocation overhead and GC pressure.
**Action:** When working with trigger-based hooks on hot paths (like `processKeyInternal`), check if any hooks are actually registered (e.g., `this.onKey.count > 0`) before constructing the context object via `buildContextWithState()` or similar heavy operations.
