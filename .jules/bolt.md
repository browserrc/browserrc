## 2024-08-15 - Unnecessary object allocation on keypress hot path
**Learning:** In `core/keyProcessor.js`, unconditional object allocation via `buildContextWithState()` in `processKeyInternal` creates an unnecessary performance bottleneck on the keypress hot path when there are no active `onKey` hooks.
**Action:** Defer object creation (context building) until it is actually required by conditional logic, such as active hooks, to reduce garbage collection overhead and significantly improve throughput on hot paths.
