## 2026-02-06 - Python Tight Loop Optimization
**Learning:** In tight loops (like Kadane's algorithm), replacing `max()` function calls with explicit `if/else` checks and using `iter(arr)` instead of `range(len(arr))` + indexing yielded a ~5.5x speedup. Function call overhead in Python is significant in inner loops.
**Action:** Always check for function call overhead in O(n) or greater loops. Prefer iterator traversal over indexing when index is not needed.
