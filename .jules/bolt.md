## 2024-06-25 - Context Object Allocation on Keypress Hot Path
**Learning:** The `processKeyInternal` method in `core/keyProcessor.js` creates a large context object via `buildContextWithState()` on every keypress, even when there are no hooks to consume it. This object allocation adds significant overhead on the hot path.
**Action:** Always check `this.onKey.count > 0` before building the context object in `processKeyInternal` to avoid unnecessary allocations, as avoiding object allocations on hot paths yields measurable performance gains.
