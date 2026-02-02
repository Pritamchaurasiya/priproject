## 2026-02-02 - Python Loop Optimization
**Learning:** In tight Python loops (like Kadane's algorithm), replacing `range(len(arr))` with `iter(arr)` and replacing function calls like `max()` with explicit `if/else` checks yields ~4.7x speedup.
**Action:** Always check for repeated function calls and indexing inside tight O(n) loops in Python.
