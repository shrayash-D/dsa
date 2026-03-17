# Module: Stacks & Queues

Goal: Learn stack and queue behaviors, monotonic stacks/queues, and common problems like expression evaluation and next greater element.

Key concepts:
- LIFO (stack) and FIFO (queue) semantics
- Monotonic stack and monotonic queue (for next greater / sliding window max)
- Use-cases: expression parsing, DFS iterative, backtracking helpers

Patterns (as an array):
- `patterns = ["Monotonic Stack", "Monotonic Queue", "Stack for DFS (iterative)", "Queue for BFS"]`

Example problems (assessed arrays):
- `examples = [
  {"name":"Valid Parentheses", "difficulty":"Easy"},
  {"name":"Next Greater Element", "difficulty":"Medium"},
  {"name":"Sliding Window Maximum", "difficulty":"Hard"},
  {"name":"Evaluate Reverse Polish Notation (postfix)", "difficulty":"Easy/Medium"}
]
`

Checklist:
- For monotonic structures, maintain invariant (strict/ non-strict) while pushing.
- Use deque for both stack-like and queue-like operations when needed.

Practice tips:
- Implement monotonic stack once (array of indices) and reuse pattern for histograms and next-greater problems.