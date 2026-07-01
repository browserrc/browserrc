## 2024-05-24 - [Optimize Modifier Key Lookup]
 **Learning:** The key processing hot path creates a lot of unnecessary garbage collection due to arrays allocating on each event tick.
 **Action:** Optimize by keeping a single map/set for lookups.
