# DSA Patterns & Tricks Cheat Sheet

This file lists major problem patterns and a short template / hint for each.

1) Two Pointers
- Use when array/string sorted or you can sort; maintain left and right indices; move based on condition.

2) Sliding Window
- Use for contiguous-subarray substring problems. Expand right until condition met, then shrink left while updating answer.

3) Fast & Slow (Floyd style)
- Use for cycle detection, finding middle, or linked list splitting.

4) Binary Search on Answer
- When the answer is numeric and monotonic over a parameter, binary-search the parameter and check feasibility.

5) Monotonic Stack/Queue
- Next greater element, histogram problems, sliding window max — maintain stack/queue of candidates in monotonic order.

6) DFS / BFS Templates
- DFS (recursion) for tree/backtracking; BFS for shortest path on unweighted graphs.

7) DP memoization & Tabulation
- Identify state (index, remaining, lastChoice) and transitions; try memoization first for clarity.

8) Greedy
- Sort by key and take local optimal choice; prove choice or test counterexamples.

9) Union-Find (DSU)
- For connectivity, components, and merging sets; use path compression and union by size/rank.

10) BIT / Segment Tree
- For range queries + updates. Use coordinate compression when values large.

11) Bitmask DP
- For small n (n ≤ 20), use bitmask to represent chosen subset (traveling-salesman type problems).

12) Rolling Hash & KMP
- For substring search and pattern detection where naive is too slow.

Quick tip: keep a one-line invariant for every loop — what is true at the top of each iteration? It prevents off-by-one bugs.