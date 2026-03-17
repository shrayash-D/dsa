# Module: Sorting & Searching

Goal: Understand common sorts conceptually and master binary search and its variants (including binary-search-on-answer).

Key concepts:

- Sorting algorithms (conceptual): quicksort, mergesort, heapsort — complexity & stability
- Binary search on sorted arrays and modifications (first/last occurrence, lower_bound/upper_bound)
- Binary search on answer space — when to apply

Patterns (as an array):

- `patterns = ["Binary Search (index)", "Binary Search on Answer", "Two-pointer after sorting"]`

Example problems (assessed arrays):

- `examples = [
  {"name":"Binary Search in Rotated Array", "difficulty":"Medium"},
  {"name":"Search Insert Position / lower_bound", "difficulty":"Easy"},
  {"name":"Find kth smallest via quickselect", "difficulty":"Medium"},
  {"name":"Split array largest sum (binary search on answer)", "difficulty":"Medium/Hard"}
]
`

Checklist:

- Carefully manage low/high and mid to avoid infinite loops.
- For binary-search-on-answer, always write a monotonic feasibility check function.

Practice tips:

- Implement lower_bound/upper_bound variants in your language as reusable helpers.``
