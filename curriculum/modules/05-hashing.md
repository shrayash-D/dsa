# Module: Hashing / Maps / Sets

Goal: Use hash maps/sets for counting, grouping, memoization, and index lookups.

Key concepts:

- Hash table basics: average O(1) lookup/insert
- Frequency counting, index mapping, canonical forms (for grouping)
- When hash collisions and unordered containers matter (worst-case)

Patterns (as an array):

- `patterns = ["Frequency Map", "Index Map (value→index)", "Canonical Signature (anagrams)", "Memoization using map"]`

Example problems (assessed arrays):

- `examples = [
  {"name":"Two Sum (hash map)", "difficulty":"Easy"},
  {"name":"Group Anagrams", "difficulty":"Easy"},
  {"name":"Longest Consecutive Sequence", "difficulty":"Medium"},
  {"name":"Subarray sum equals k (prefix map)", "difficulty":"Medium"}
]
`

Checklist:

- Use tuple/signature for composite keys (like char counts).
- For prefix-sum maps, be careful to use long types if sums can overflow.

Practice tips:

- Practice converting naive O(n^2) approaches to O(n) using maps for index lookups or counts.
