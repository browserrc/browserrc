## 2024-08-08 - [Key Processing Allocations]
**Learning:** `processKeyInternal` creates object allocations via `buildContextWithState()` for every processed keystroke, even if no hooks are registered to consume that state. This is an unnecessary cost on a critical hot path.
**Action:** When implementing hook triggers in hot paths, conditionally evaluate state/context allocations based on hook count (e.g. `this.onKey.count > 0`) to avoid unnecessary overhead.
