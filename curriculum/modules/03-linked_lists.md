# Module: Linked Lists

Goal: Understand singly & doubly linked lists, common manipulations, and patterns (slow/fast, dummy nodes).

Key concepts:

- Node structure, head/tail manipulation
- Reversal (iterative & recursive)
- Slow/fast pointers for middle and cycle detection
- Merge sorted lists and splitting lists
- Kth from end and in-place transformations

Patterns (as an array):

- `patterns = ["Dummy Node", "Slow & Fast Pointers", "In-place Reversal", "Two-pointer on lists"]`

Example problems (assessed arrays):

- `examples = [
  {"name":"Reverse a linked list", "difficulty":"Easy"},
  {"name":"Detect cycle (Floyd)", "difficulty":"Medium"},
  {"name":"Merge two sorted lists", "difficulty":"Easy"},
  {"name":"Reverse nodes in k-group", "difficulty":"Hard"}
]
`

Checklist when solving linked-list problems:

- Draw nodes and pointers for small examples
- Use dummy node to simplify head changes
- Consider O(1) extra-space in-place solutions

Practice tips:

- Implement add/remove at head/tail, reverse, and cycle detection from scratch once.
- When asked for k-th from end, prefer two-pointer (gap k) for O(n) time and O(1) space.
