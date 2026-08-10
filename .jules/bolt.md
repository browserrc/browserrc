## 2026-08-10 - [Avoid unnecessary object allocations in key events]
 **Learning:** The processKeyEvent and processKeyParsed methods in core/keyProcessor.js are hot paths. Building a new context object inside `processKeyInternal` indiscriminately on every keypress creates significant memory and CPU overhead.
 **Action:** We should wrap the invocation of `buildContextWithState()` inside a check like `this.onKey.count > 0` and reuse the conditional logic where possible to avoid object instantiation on simple key-presses when there are no listeners registered.
