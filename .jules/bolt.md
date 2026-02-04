## 2026-02-04 - Python Tight Loop Optimizations
**Learning:** In tight Python loops, function call overhead (like `max()`) and indexing (like `arr[i]`) can be significant bottlenecks.
**Action:** Replace `max()` with inline `if` checks and use `iter(arr)` to avoid repeated indexing in performance-critical sections.
