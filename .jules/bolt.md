## 2024-05-19 - [Optimize modifier key lookups on keypress hot path]
 **Learning:** Replacing inline array allocations with module-level `Set`s for O(1) lookups is a generic performance tip and must not be logged as a critical codebase-specific learning. However, recognizing the high frequency of keypress events makes this a valuable optimization.
 **Action:** Prioritize moving static array allocations out of high-frequency execution paths (like event handlers) into module-level constants or Sets to eliminate repetitive memory allocation and improve lookup times.
