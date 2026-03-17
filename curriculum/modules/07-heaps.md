# Module: Heaps / Priority Queues

Goal: Use heaps for top-k, scheduling, and streaming median problems.

Key concepts:

- Min-heap vs max-heap (language-specific implementations)
- Heaps for streaming top-k, merge k sorted lists, and selection problems
- Using heaps with custom comparator or storing pairs (value, index)

Patterns (as an array):

- `patterns = ["K-way merge (heap)", "Top-K with heap", "Sliding window median (two heaps)"]`

Example problems (assessed arrays):

- `examples = [
  {"name":"Kth Largest Element", "difficulty":"Easy/Medium"},
  {"name":"Merge k Sorted Lists", "difficulty":"Medium"},
  {"name":"Sliding Window Median", "difficulty":"Hard"},
  {"name":"Top K Frequent Elements", "difficulty":"Medium"}
]
`

Checklist:

- Use heap size bound to O(k) where possible.
- Prefer built-in heaps (heapq in Python) and invert sign for max-heap in languages where only min-heap exists by default.

Practice tips:

- Implement merge k-sorted lists using heap; implement sliding window median using two heaps to solidify concept.
