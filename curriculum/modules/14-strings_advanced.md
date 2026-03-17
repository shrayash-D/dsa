# Module: Strings Advanced & Tries

Goal: Advanced string algorithms — KMP, rolling hash, trie, and suffix concepts.

Key concepts:

- KMP algorithm for linear-time pattern matching (prefix-function / lps table)
- Rolling hash (Rabin-Karp) with mod and base; beware collisions
- Trie (prefix tree) for prefix queries, autocomplete, and dictionary problems
- Suffix array / suffix automaton (conceptual for advanced tasks)

Patterns (as an array):

- `patterns = ["KMP (prefix function)", "Rabin-Karp rolling hash", "Trie for prefixes", "Suffix-array basics"]`

Example problems (assessed arrays):

- `examples = [
  {"name":"Implement Trie (insert/search)", "difficulty":"Medium"},
  {"name":"KMP pattern search", "difficulty":"Medium"},
  {"name":"Rabin-Karp substring search", "difficulty":"Medium"},
  {"name":"Autocomplete / longest common prefix via trie", "difficulty":"Medium"}
]
`

Checklist:

- For rolling hash, choose mod large (near 1e9+7) and double-hash if collisions are a concern.
- Implement trie with children maps if alphabet large; use arrays for fixed small alphabets.

Practice tips:

- Implement KMP and trie once; they solve a class of string problems effectively.
