# Module: Arrays

Goal: Master array traversal, indexing, two-pointer, prefix sums, frequency counting, and transform problems to standard patterns.

Key concepts:

- Traversal and indexing, sentinel values
- Prefix sums and difference arrays
- Two pointers (sorted & unsorted variants)
- Sliding window (for contiguous subarrays)
- Frequency/counting via hashing
- Sorting and mapping to index-based logic

Patterns (as an array):

- `patterns = ["Two Pointers", "Sliding Window", "Prefix Sum", "Frequency Map", "Binary Search on Answer", "Sorting + Two Pointer"]`

Example problems (assessed arrays):

- `examples = [
  {"name":"Two Sum (unsorted)", "difficulty":"Easy"},
  {"name":"Sort and two-pointer (pair with sum)", "difficulty":"Easy"},
  {"name":"Longest subarray with sum k (sliding window)", "difficulty":"Medium"},
  {"name":"Minimum window subarray (min length with sum ≥ k)", "difficulty":"Hard"}
]
`

Checklist when solving arrays:

- Read constraints; pick O(n) or O(n log n) accordingly
- Check edge cases: empty, single element, negatives, repeated values
- Write helper invariants (like prefix sum arrays)

Practice tips:

- Convert problems to sliding window or two-pointer when they ask contiguous subarray or pair sums
- Use maps for frequency and index storage for non-contiguous problems

Suggested practice order: Easy → Medium → 1 Hard per week until mastered.
