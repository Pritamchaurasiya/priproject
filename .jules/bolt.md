## 2024-10-27 - Python Loop Micro-optimization
**Learning:** Function calls (like `max()`) and indexing in Python loops are expensive. Replacing them with explicit checks and iterators yielded a ~4.6x speedup.
**Action:** Check for tight loops with built-in function calls as a prime target for optimization.
