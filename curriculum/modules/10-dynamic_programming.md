# Module: Dynamic Programming (DP)

Goal: Learn to recognize DP problems, create states, and convert recursion to memo/tabulation.

Key concepts:

- Top-down (memoization) vs bottom-up (tabulation)
- Common DP families: linear DP, knapsack (0/1), DP on strings, DP on trees, DP on intervals
- Optimization techniques: space optimization, monotonic queue for some DPs, bitmask DP for small n

Patterns (as an array):

- `patterns = ["Memoization template", "Tabulation pattern", "Knapsack / subset DP", "LIS (patience sorting for n log n)"]`

Example problems (assessed arrays):

- `examples = [
  {"name":"Climbing Stairs / Fibonacci", "difficulty":"Easy"},
  {"name":"Coin Change (min coins)", "difficulty":"Medium"},
  {"name":"Longest Increasing Subsequence", "difficulty":"Medium"},
  {"name":"Edit Distance", "difficulty":"Hard"}
]
`

Checklist:

- Define the DP state clearly (indexes and constraints) and write recurrence.
- Start with recursive memo to ensure correctness, then convert to tabulation for speed/space improvements.

Practice tips:

- Solve a DP problem by hand for small n and write the recurrence from the hand-solution.
