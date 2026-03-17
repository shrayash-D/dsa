# Module: Advanced Data Structures — Segment Tree, Fenwick Tree (BIT), DSU

Goal: Understand range queries and dynamic connectivity using advanced data structures.

Key concepts:

- Segment Tree: range queries and point/range updates (concepts & lazy propagation)
- Fenwick Tree (BIT): prefix queries and point updates (simpler than segment tree)
- Disjoint Set Union (Union-Find): path compression & union by rank/size
- Coordinate compression for large value ranges

Patterns (as an array):

- `patterns = ["Fenwick Tree (BIT)", "Segment Tree (with lazy)", "DSU (connectivity)", "Coordinate compression"]`

Example problems (assessed arrays):

- `examples = [
  {"name":"Range Sum Query (BIT / Segment Tree)", "difficulty":"Medium"},
  {"name":"Range update + range query (Segment Tree with lazy)", "difficulty":"Hard"},
  {"name":"Number of connected components (DSU)", "difficulty":"Medium"},
  {"name":"Dynamic connectivity / offline queries (DSU rollbacks / Mo's algorithm variants)", "difficulty":"Hard"}
]
`

Checklist:

- Implement BIT first — easier and fast for point update + prefix sum.
- Use segment tree when needing complex range updates or custom operations.

Practice tips:

- Implement a basic segment tree and a BIT; practice coordinate compression for value-based queries.
