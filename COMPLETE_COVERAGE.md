# DSA Curriculum — Complete Coverage Summary

## Overview
This document outlines **all topics, patterns, algorithms, and STL coverage** included in this comprehensive DSA curriculum for TCS NQT preparation.

---

## Part A: Foundations (Modules 1–2)

### Module 1: Arrays
- **Patterns**: Two Pointers, Sliding Window, Prefix Sum, Frequency Map, Binary Search on Answer, Sorting + Two Pointer
- **Key Methods**: Traversal, slicing, indexing, insertion, deletion, resizing
- **Operations**: O(1) access, O(n) search, O(n log n) sort
- **Practice**: 4 example problems (Easy to Hard)

### Module 2: Strings
- **Patterns**: Two Pointers (palindrome), Sliding Window (substring), Rolling Hash, KMP, Trie, Frequency Map
- **Key Methods**: substr, find, insert, erase, replace, stoi/to_string
- **Operations**: Character frequency, canonical forms (anagrams), substring checks
- **Practice**: 4 example problems (Easy to Hard)

---

## Part B: Core Data Structures (Modules 3–9)

### Module 3: Linked Lists
- **Patterns**: Dummy Node, Slow & Fast Pointers, In-place Reversal, Two-pointer on lists
- **Operations**: Reverse O(n), Cycle detection O(n), Merge O(n+m), k-th from end O(n)
- **STL**: No STL container; implement from scratch
- **Practice**: 4 example problems (Easy to Hard)

### Module 4: Stacks & Queues
- **Patterns**: Monotonic Stack, Monotonic Queue, Stack for DFS, Queue for BFS
- **Key Methods**: push, pop, top/front, empty, size
- **Special**: Monotonic structures reduce many problems to O(n)
- **STL**: `stack<T>`, `queue<T>`, `deque<T>` (for both ends)
- **Practice**: 4 example problems (Easy to Hard)

### Module 5: Hashing / Maps / Sets
- **Patterns**: Frequency Map, Index Map, Canonical Signature, Memoization
- **Key Methods**: insert, find, count, erase, [] operator, at()
- **Operations**: O(1) average lookup (hash), O(log n) ordered lookup (tree-based)
- **STL**: `unordered_map`, `map`, `unordered_set`, `set`
- **Practice**: 4 example problems (Easy to Hard)

### Module 6: Trees & Binary Trees
- **Patterns**: DFS recursion, BFS level-order, Divide & conquer, Tree DP
- **Key Methods**: Traversals (in/pre/post/level), height, balance, LCA
- **Operations**: Tree traversal O(n), tree DP O(n or n²)
- **STL**: Can use `queue<TreeNode*>` for BFS, recursion for DFS
- **Practice**: 4 example problems (Easy to Hard)

### Module 7: Heaps / Priority Queues
- **Patterns**: K-way merge, Top-K, Streaming median (two heaps)
- **Key Methods**: push, pop, top, empty, size
- **Operations**: Extract-min/max O(log n), Merge k-sorted O(nk log k)
- **STL**: `priority_queue<T>`, custom comparator, min/max heap
- **Practice**: 4 example problems (Easy to Hard)

### Module 8: Graphs (Intro)
- **Patterns**: BFS for shortest path, DFS for ordering, Visited & parent tracking, Topo sort
- **Key Methods**: Adjacency list (preferred), edge traversal, visited marking
- **Operations**: BFS O(V+E), DFS O(V+E), cycle detect O(V+E)
- **STL**: `vector<vector<int>>` for adjacency list, `queue` for BFS, `stack` or recursion for DFS
- **Practice**: 4 example problems (Easy to Hard)

---

## Part C: Algorithms & Advanced Structures (Modules 9–14)

### Module 9: Sorting & Searching
- **Patterns**: Binary Search (index), Binary Search on Answer, Two-pointer after sorting
- **Key Algorithms**: Quicksort, Mergesort, Heapsort, Binary search, lower_bound, upper_bound
- **Operations**: sort O(n log n), binary_search O(log n), nth_element O(n)
- **STL**: `sort()`, `stable_sort()`, `binary_search()`, `lower_bound()`, `upper_bound()`, `nth_element()`
- **Practice**: 4 example problems (Easy to Hard)

### Module 10: Dynamic Programming
- **Patterns**: Memoization template, Tabulation pattern, Knapsack/subset DP, LIS (patience sort O(n log n))
- **Key DP Families**: Linear DP, knapsack, DP on strings, DP on trees, DP on intervals, bitmask DP
- **Operations**: State identification, recurrence writing, space optimization
- **STL**: `vector<vector<int>>` for DP tables, `unordered_map` for memoization
- **Practice**: 4 example problems (Easy to Hard)

### Module 11: Greedy Algorithms
- **Patterns**: Sort + Choose, Interval scheduling, Local optimal choice proof
- **Key Concepts**: Greedy choice property, exchange argument, interval problems
- **Operations**: Activity selection O(n log n), fractional knapsack O(n log n)
- **STL**: `sort()` with custom comparators
- **Practice**: 4 example problems (Easy to Hard)

### Module 12: Graphs (Advanced) — Weighted Graphs
- **Patterns**: Dijkstra template, Bellman-Ford, Kruskal (MST), Prim's algorithm
- **Key Algorithms**: Single-source shortest path, all-pairs (Floyd-Warshall), negative cycle detection
- **Operations**: Dijkstra O(E log V), Bellman-Ford O(VE), Kruskal O(E log E)
- **STL**: `priority_queue` for Dijkstra, `sort()` for Kruskal edges
- **Practice**: 4 example problems (Easy to Hard)

### Module 13: Advanced Data Structures
- **Structures**: Segment Tree (range queries + updates), Fenwick Tree (BIT), Disjoint Set Union (DSU)
- **Key Methods**: Point update, range query, union/find with path compression
- **Operations**: BIT O(log n), Segment tree O(log n) with lazy, DSU O(α(n)) ≈ O(1)
- **STL**: Custom implementations (no STL for these)
- **Practice**: 4 example problems (Easy to Hard)

### Module 14: Strings Advanced & Tries
- **Patterns**: KMP (prefix function), Rabin-Karp rolling hash, Trie for prefixes, suffix array basics
- **Key Methods**: KMP O(n), rolling hash O(n), Trie insert/search O(m) where m=word length
- **STL**: Custom Trie implementation, rolling hash with maps
- **Practice**: 4 example problems (Easy to Hard)

---

## Part D: Patterns & Tricks (Compiled Cheat Sheet)

### Core Patterns Covered
1. **Two Pointers** — sorted arrays, palindromes, pair sums
2. **Sliding Window** — subarray problems, max/min conditions
3. **Fast & Slow Pointers** — cycle detection, middle finding, linked lists
4. **Binary Search on Answer** — feasibility + search space
5. **Monotonic Stack/Queue** — next greater, histogram, sliding window max
6. **DFS/BFS Templates** — graph traversal, shortest path unweighted
7. **DP Memoization & Tabulation** — state mapping, transition rules
8. **Greedy** — sorting + one-pass logic
9. **Union-Find (DSU)** — connectivity, component counting
10. **BIT / Segment Tree** — range queries, updates
11. **Bitmask DP** — small subset problems (n ≤ 20)
12. **Rolling Hash & KMP** — string pattern matching

---

## C++ STL Reference (Comprehensive Coverage)

### 1. Vectors (Dynamic Arrays)
- Methods: `push_back()`, `pop_back()`, `insert()`, `erase()`, `[]`, `at()`, `size()`, `capacity()`, `clear()`
- Time: O(1) amortized push/pop, O(n) insert/erase
- Common: 2D vectors, sorting with pairs, erase-remove idiom

### 2. Strings
- Methods: `+=`, `append()`, `substr()`, `find()`, `find_first_of()`, `find_last_of()`, `insert()`, `erase()`, `replace()`
- Conversion: `stoi()`, `stol()`, `to_string()`
- Patterns: Two-pointer palindrome, frequency map, sliding window, reverse, anagram check

### 3. Maps & Sets
- **map** (ordered, red-black tree): O(log n) operations, `lower_bound()`, `upper_bound()`
- **unordered_map** (hash): O(1) average, O(n) worst
- **set** (ordered): O(log n) insert/find, unique elements
- **unordered_set** (hash): O(1) average
- **multimap/multiset**: Allows duplicates
- Methods: `insert()`, `erase()`, `find()`, `count()`, `[]`, `at()`

### 4. Stack & Queue
- **stack**: `push()`, `pop()`, `top()`, LIFO, O(1) operations
- **queue**: `push()`, `pop()`, `front()`, `back()`, FIFO, O(1) operations
- **deque**: Both ends O(1), random access O(1), supports `push_back()`, `push_front()`, `[]`
- **priority_queue**: Min/max heap, `push()` O(log n), `pop()` O(log n), `top()` O(1)
- Comparators: `greater<T>` for min-heap, lambda functions for custom order

### 5. Algorithms (STL)
- **Sorting**: `sort()`, `stable_sort()`, `partial_sort()`, `nth_element()`
- **Searching**: `binary_search()`, `lower_bound()`, `upper_bound()`, `find()`, `find_if()`
- **Transformations**: `reverse()`, `rotate()`, `transform()`, `copy()`, `fill()`, `unique()`
- **Numeric**: `accumulate()`, `partial_sum()`, `adjacent_difference()`, `gcd()`, `lcm()`
- **Min/Max**: `min_element()`, `max_element()`, `minmax_element()`, `clamp()`
- **Set Operations**: `set_union()`, `set_intersection()`, `set_difference()`, `set_symmetric_difference()`

### 6. Pairs & Tuples
- **pair**: Two-element struct, lexicographic comparison, `make_pair()`, `.first`, `.second`
- **tuple**: N-element struct, `get<i>()`, `make_tuple()`, structured bindings (C++17)
- Common: Value-index pairs, multi-key sorting, custom comparators

### 7. Iterators
- **Random Access**: vector, deque, array
- **Bidirectional**: list, set, map
- **Forward**: unordered_set, unordered_map
- Methods: `begin()`, `end()`, `rbegin()`, `rend()`, `advance()`, `distance()`, `next()`, `prev()`
- Range-based loops (C++11): `for (auto& x : container)`

### 8. Complete Examples (10 DSA Problems)
1. Two Sum (hash map)
2. Longest Substring Without Repeating (sliding window)
3. Group Anagrams (map + sorting)
4. Number of Islands (BFS on grid)
5. Merge K Sorted Lists (heap)
6. Kth Largest Element (min-heap of size k)
7. Dijkstra Shortest Path (priority queue)
8. Coin Change (DP with vector)
9. Sliding Window Maximum (monotonic deque)
10. LIS - Longest Increasing Subsequence (patience sort O(n log n))

---

## TCS NQT-Specific Preparation

### Coding Round Format
- Typically 1–2 coding questions, 60–90 minutes total
- Must handle fast I/O and clean code structure
- Language flexibility: Python, Java, C++ (choose one and master it)

### Assessment & Mock Strategy
- Mock cadence: Weekly (Weeks 1–12), increasing difficulty
- Mistake logging: Root cause analysis (misread, edge-case, time management, pattern gap)
- Time management: 10 min/problem (reading + edge-case testing)

### Study Plan (12 Weeks)
- **Weeks 1–2**: Arrays, Strings fundamentals (30 problems)
- **Weeks 3–5**: Core DS (linked lists, stacks, trees) (40 problems)
- **Weeks 6–8**: Algorithms (DP, greedy, graphs) (50 problems)
- **Weeks 9–10**: Advanced DS (heaps, DSU, segment tree) (30 problems)
- **Weeks 11–12**: Pattern revision & 4 full timed mocks (20 problems + mocks)
- **Total Practice**: ~170 problems over 12 weeks

### Language Templates Provided
- Python: Fast I/O with `sys.stdin.readline`, collections (Counter, deque, heapq)
- Java: BufferedReader, StringBuilder, generic containers
- C++: Fast I/O with `ios::sync_with_stdio(false)`, `#include <bits/stdc++.h>`, STL containers

---

## File Structure in Workspace

```
curriculum/
├── DSA-CURRICULUM.md                    # Main overview
├── modules/
│   ├── 01-arrays.md
│   ├── 02-strings.md
│   ├── 03-linked_lists.md
│   ├── 04-stacks_queues.md
│   ├── 05-hashing.md
│   ├── 06-trees.md
│   ├── 07-heaps.md
│   ├── 08-graphs.md
│   ├── 09-sorting_searching.md
│   ├── 10-dynamic_programming.md
│   ├── 11-greedy.md
│   ├── 12-graph_advanced.md
│   ├── 13-advanced_ds.md
│   └── 14-strings_advanced.md
├── practice_lists/
│   ├── arrays.json
│   ├── strings.json
│   ├── linked_lists.json
│   ├── stacks_queues.json
│   ├── hashing.json
│   ├── trees.json
│   ├── heaps.json
│   ├── graphs.json
│   ├── sorting_searching.json
│   ├── dynamic_programming.json
│   ├── greedy.json
│   ├── graph_advanced.json
│   ├── advanced_ds.json
│   └── strings_advanced.json
├── cheat_sheets/
│   └── patterns.md                      # 12 core patterns with templates
├── study_plan/
│   ├── 12-week-plan.md
│   └── assessment_mock_strategy.md
├── templates/
│   ├── python_template.py
│   ├── java_template.java
│   └── cpp_template.cpp
├── cpp_stl_reference/
│   ├── README.md
│   ├── 01_vectors.md
│   ├── 02_strings.md
│   ├── 03_maps_sets.md
│   ├── 04_stack_queue.md
│   ├── 05_algorithms.md
│   ├── 06_pairs_tuples.md
│   ├── 07_iterators.md
│   └── 08_complete_examples.md
└── GITHUB_PUSH_INSTRUCTIONS.md
```

---

## Key Algorithms Covered (Complexity Summary)

| Algorithm | Time | Space | Category |
|-----------|------|-------|----------|
| Sorting (sort/stable_sort) | O(n log n) | O(n) | Fundamentals |
| Binary Search | O(log n) | O(1) | Searching |
| Merge K Sorted | O(nk log k) | O(nk) | Heap |
| Dijkstra | O(E log V) | O(V) | Graph |
| Bellman-Ford | O(VE) | O(V) | Graph |
| LIS (patient sort) | O(n log n) | O(n) | DP |
| Coin Change | O(n * m) | O(n) | DP |
| Segment Tree | O(log n) per op | O(n) | Advanced DS |
| Fenwick Tree (BIT) | O(log n) per op | O(n) | Advanced DS |
| Union-Find (DSU) | O(α(n)) ≈ O(1) | O(n) | Advanced DS |

---

## What You've Got

✅ **14 complete modules** covering arrays to advanced strings
✅ **12 major patterns** with templates and canonical problems
✅ **56+ example problems** (4 per module, easy to hard)
✅ **Comprehensive C++ STL reference** with 8 guides and 10 complete examples
✅ **12-week structured study plan** with daily targets
✅ **Cheat sheets** for patterns, complexity, and common pitfalls
✅ **Language templates** (Python, Java, C++) for fast coding
✅ **Assessment strategy** with mistake logging and mock structure

---

## Next Steps

1. **Clone or download** this curriculum folder to your machine.
2. **Follow the 12-week plan** from `curriculum/study_plan/12-week-plan.md`.
3. **For each module**: Read theory → Implement STL examples → Solve 4 practice problems.
4. **Use C++ STL reference** when implementing solutions in C++.
5. **Track progress** using a mistake log (template provided).
6. **Do 4 full mocks** in weeks 11–12 to simulate the real TCS NQT exam.

---

## Quick Start Command

To push to GitHub after setting up your remote:

```powershell
cd "c:\Users\2460715\OneDrive - Cognizant\Desktop\dsa"
git init
git add .
git commit -m "Add complete DSA curriculum with C++ STL reference"
git remote add origin https://github.com/<your-username>/<repo-name>.git
git branch -M main
git push -u origin main
```

---

**Good luck with your TCS NQT preparation! 🚀**