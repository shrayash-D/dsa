# Module: Graphs (Advanced) — Weighted Graphs & Algorithms

Goal: Learn weighted shortest paths, MSTs, and advanced graph algorithms.

Key concepts:

- Dijkstra's algorithm (non-negative weights) using priority queue
- Bellman-Ford for negative weights and negative cycle detection
- Minimum Spanning Tree: Kruskal (DSU) and Prim
- Topological sort and DAG shortest paths

Patterns (as an array):

- `patterns = ["Dijkstra template", "Bellman-Ford", "Kruskal + DSU", "Prim's algorithm"]`

Example problems (assessed arrays):

- `examples = [
  {"name":"Dijkstra shortest path", "difficulty":"Medium"},
  {"name":"Bellman-Ford detection of negative cycle", "difficulty":"Medium"},
  {"name":"Minimum Spanning Tree (Kruskal)", "difficulty":"Medium"},
  {"name":"Network Delay Time (single-source weighted)", "difficulty":"Medium"}
]
`

Checklist:

- For Dijkstra, always push (dist,node) to PQ and skip outdated entries.
- For Kruskal, sort edges and use DSU with path compression.

Practice tips:

- Implement Dijkstra and Kruskal at least once; these templates recur in many contest problems.
