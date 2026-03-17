# Module: Strings

Goal: Be fluent at string traversal, pattern matching, hashing, and typical transformations.

Key concepts:

- Character indexing, immutability (language specifics)
- Two-pointer for palindromes & rearrangement
- Sliding window for substring problems
- Rolling hash (Rabin-Karp) for substring search
- KMP for linear-time pattern matching
- Tries for prefix/autocomplete problems

Patterns (as an array):

- `patterns = ["Two Pointers (palindrome)", "Sliding Window (substring)", "Rolling Hash", "KMP", "Trie", "Frequency Map"]`

Example problems (assessed arrays):

- `examples = [
  {"name":"Valid Palindrome", "difficulty":"Easy"},
  {"name":"Anagram grouping", "difficulty":"Easy"},
  {"name":"Minimum window substring", "difficulty":"Hard"},
  {"name":"Longest substring without repeating chars", "difficulty":"Medium"}
]
`

Checklist:

- For substring containment, try sliding window or rolling hash
- For many pattern-match problems, sorted canonical form (for anagrams) helps
- Watch out for unicode vs ascii and case/whitespace handling when parsing input

Practice tip: Implement KMP and rolling-hash once — they'll appear rarely but are valuable for certain hard problems.
