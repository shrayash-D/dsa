# Module: Greedy Algorithms

Goal: Identify when greedy works, common sorting+one-pass strategies, and interval scheduling problems.

Key concepts:

- Greedy choice property and proof sketch ideas
- Interval scheduling and activity selection
- Greedy for coin-change (only for canonical coin systems) and scheduling

Patterns (as an array):

- `patterns = ["Sort + Choose", "Interval scheduling", "Local optimal choice test"]`

Example problems (assessed arrays):

- `examples = [
  {"name":"Activity Selection / Meeting Rooms (interval scheduling)", "difficulty":"Easy/Medium"},
  {"name":"Fractional Knapsack (greedy)", "difficulty":"Easy"},
  {"name":"Jump Game (greedy)", "difficulty":"Medium"},
  {"name":"Minimum number of arrows to burst balloons", "difficulty":"Medium"}
]
`

Checklist:

- Try greedy after small examples; if counterexample exists, greedy is not correct.
- Sort by the correct key (end-time for intervals, ratio for fractional knapsack).

Practice tip:

- For interval problems, draw timelines and simulate greedy picks.
