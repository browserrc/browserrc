## 2024-05-19 - Optimize `getFinalCode` intermediate allocations
**Learning:** In string-generation paths during build-time scripts (e.g. `core/buildtime/code.js`), relying on `Array.from(...).map(...).join('\n')` introduces unnecessary memory allocations which can be easily avoided by direct string concatenation in a `for...of` loop.
**Action:** Prefer direct iteration (`for...of`) and string concatenation over `Array.from().map().join()` in hot paths or build scripts to minimize intermediate array allocations.
