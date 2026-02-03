## 2026-02-03 - Python Hot Loop Optimization
**Learning:** In tight Python loops (like Kadane's algorithm), replacing `range(len(arr))` + indexing with `iter(arr)` and replacing built-in `max()` calls with explicit conditional checks can yield massive performance gains (~4.7x speedup). The overhead of function calls and indexing in Python is significant in O(N) loops.
**Action:** When optimizing hot paths in Python, prefer iterators over indexing and inline comparison logic over built-in functions for simple arithmetic comparisons.
