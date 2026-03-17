# Module: Graphs (Intro)

Goal: Represent graphs, run BFS/DFS, detect cycles, and find connected components.

Key concepts:

- Graph representations: adjacency list (preferred), adjacency matrix
- Traversals: DFS (recursion/stack), BFS (queue)
- Directed vs undirected graphs, cycle detection, topological sort (DAG)
- Shortest path in unweighted graphs via BFS

Patterns (as an array):

- `patterns = ["BFS for shortest path", "DFS for component/ordering", "Visited & parent tracking", "Topological sort (Kahn & DFS)"]`

Example problems (assessed arrays):

- `examples = [
  {"name":"Number of Islands", "difficulty":"Medium"},
  {"name":"Course Schedule (topo)", "difficulty":"Medium"},
  {"name":"Graph BFS shortest path (unweighted)", "difficulty":"Medium"},
  {"name":"Detect cycle in directed graph", "difficulty":"Medium"}
]
`

Checklist:

- Keep visited set/array to avoid repeats.
- Convert grid problems to graph nodes by mapping (i,j) → id.

Practice tips:

- Implement BFS and DFS many times; convert grid problems to graph form for practice (islands, shortest path).
