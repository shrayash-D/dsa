# DSA Curriculum — Master Index

Welcome to the **Zero → Hero DSA Curriculum** for TCS NQT preparation!

This is a complete, self-paced learning path covering **14 modules, 12 patterns, 56+ practice problems, and comprehensive C++ STL reference**.

---

## 📚 Quick Navigation

### Start Here

1. **Read**: [`COMPLETE_COVERAGE.md`](COMPLETE_COVERAGE.md) — Overview of all topics
2. **Track**: [`PROGRESS_CHECKLIST.md`](PROGRESS_CHECKLIST.md) — Mark your progress
3. **Plan**: [`curriculum/study_plan/12-week-plan.md`](curriculum/study_plan/12-week-plan.md) — Follow the schedule

---

## 📖 Learning Path (14 Modules)

### **Part A: Foundations** (Weeks 1–2)

Start here if you're new to DSA.

| Module     | File                                                | Topics                                   | Problems |
| ---------- | --------------------------------------------------- | ---------------------------------------- | -------- |
| 1. Arrays  | [`01-arrays.md`](curriculum/modules/01-arrays.md)   | Two pointers, sliding window, prefix sum | 4        |
| 2. Strings | [`02-strings.md`](curriculum/modules/02-strings.md) | Palindrome, substring, hashing           | 4        |

**Checkpoints**: Complete 8 problems, 1 mock test.

---

### **Part B: Core Data Structures** (Weeks 3–5)

Build strong fundamentals.

| Module             | File                                                            | Topics                                | STL Ref                                                                    | Problems |
| ------------------ | --------------------------------------------------------------- | ------------------------------------- | -------------------------------------------------------------------------- | -------- |
| 3. Linked Lists    | [`03-linked_lists.md`](curriculum/modules/03-linked_lists.md)   | Reversal, cycle detection, slow/fast  | Custom                                                                     | 4        |
| 4. Stacks & Queues | [`04-stacks_queues.md`](curriculum/modules/04-stacks_queues.md) | Monotonic structures, expression eval | [`04_stack_queue.md`](curriculum/cpp_stl_reference/04_stack_queue.md)      | 4        |
| 5. Hashing         | [`05-hashing.md`](curriculum/modules/05-hashing.md)             | Frequency maps, grouping, memoization | [`03_maps_sets.md`](curriculum/cpp_stl_reference/03_maps_sets.md)          | 4        |
| 6. Trees           | [`06-trees.md`](curriculum/modules/06-trees.md)                 | Traversals, recursion, BST, LCA       | Custom + vectors                                                           | 4        |
| 7. Heaps           | [`07-heaps.md`](curriculum/modules/07-heaps.md)                 | Top-K, merge, priority queue          | [`04_stack_queue.md`](curriculum/cpp_stl_reference/04_stack_queue.md) (pq) | 4        |
| 8. Graphs (Intro)  | [`08-graphs.md`](curriculum/modules/08-graphs.md)               | BFS, DFS, shortest path, cycles       | Custom + STL                                                               | 4        |

**Checkpoints**: Complete 24 problems, 2 mock tests.

---

### **Part C: Algorithms & Advanced** (Weeks 6–10)

Master algorithms and advanced concepts.

| Module                  | File                                                                        | Topics                                | STL Ref                                                                    | Problems |
| ----------------------- | --------------------------------------------------------------------------- | ------------------------------------- | -------------------------------------------------------------------------- | -------- |
| 9. Sorting & Searching  | [`09-sorting_searching.md`](curriculum/modules/09-sorting_searching.md)     | Binary search, quickselect, on-answer | [`05_algorithms.md`](curriculum/cpp_stl_reference/05_algorithms.md)        | 4        |
| 10. Dynamic Programming | [`10-dynamic_programming.md`](curriculum/modules/10-dynamic_programming.md) | Memo, tabulation, knapsack, LIS       | [`01_vectors.md`](curriculum/cpp_stl_reference/01_vectors.md)              | 4        |
| 11. Greedy              | [`11-greedy.md`](curriculum/modules/11-greedy.md)                           | Interval scheduling, sorting + choose | [`05_algorithms.md`](curriculum/cpp_stl_reference/05_algorithms.md)        | 4        |
| 12. Graphs (Advanced)   | [`12-graph_advanced.md`](curriculum/modules/12-graph_advanced.md)           | Dijkstra, Bellman-Ford, MST           | [`04_stack_queue.md`](curriculum/cpp_stl_reference/04_stack_queue.md) (pq) | 4        |
| 13. Advanced DS         | [`13-advanced_ds.md`](curriculum/modules/13-advanced_ds.md)                 | Segment tree, BIT, DSU                | Custom                                                                     | 4        |
| 14. Strings Advanced    | [`14-strings_advanced.md`](curriculum/modules/14-strings_advanced.md)       | KMP, rolling hash, trie               | Custom + maps                                                              | 4        |

**Checkpoints**: Complete 24 problems, 2 mock tests.

---

## 🎯 Pattern Mastery

### 12 Core Patterns Cheat Sheet

Read: [`curriculum/cheat_sheets/patterns.md`](curriculum/cheat_sheets/patterns.md)

1. **Two Pointers** — Sorted arrays, pair sums
2. **Sliding Window** — Subarray/substring constraints
3. **Fast & Slow Pointers** — Cycle detection, middle finding
4. **Binary Search on Answer** — Feasibility + search
5. **Monotonic Stack/Queue** — Next greater, histogram
6. **DFS/BFS Templates** — Graph traversal
7. **DP Memoization** — Top-down approach
8. **DP Tabulation** — Bottom-up approach
9. **Greedy + Sorting** — Local optimal choice
10. **Union-Find (DSU)** — Connectivity
11. **Segment Tree / BIT** — Range queries
12. **Rolling Hash & KMP** — Pattern matching

---

## 💻 C++ STL Complete Reference

### 8 Comprehensive Guides + 10 Examples

| Guide             | File                                                                              | Topics                                        |
| ----------------- | --------------------------------------------------------------------------------- | --------------------------------------------- |
| Vectors           | [`01_vectors.md`](curriculum/cpp_stl_reference/01_vectors.md)                     | Dynamic arrays, methods, patterns             |
| Strings           | [`02_strings.md`](curriculum/cpp_stl_reference/02_strings.md)                     | String ops, conversion, patterns              |
| Maps & Sets       | [`03_maps_sets.md`](curriculum/cpp_stl_reference/03_maps_sets.md)                 | map, unordered_map, set, multimap             |
| Stack & Queue     | [`04_stack_queue.md`](curriculum/cpp_stl_reference/04_stack_queue.md)             | stack, queue, deque, priority_queue           |
| Algorithms        | [`05_algorithms.md`](curriculum/cpp_stl_reference/05_algorithms.md)               | sort, binary_search, transformations, numeric |
| Pairs & Tuples    | [`06_pairs_tuples.md`](curriculum/cpp_stl_reference/06_pairs_tuples.md)           | pair, tuple, structured bindings              |
| Iterators         | [`07_iterators.md`](curriculum/cpp_stl_reference/07_iterators.md)                 | Iterator types, operations, invalidation      |
| Complete Examples | [`08_complete_examples.md`](curriculum/cpp_stl_reference/08_complete_examples.md) | 10 solved DSA problems with STL               |

### Example Problems (10 Full Solutions)

1. Two Sum (hash map)
2. Longest Substring Without Repeating (sliding window)
3. Group Anagrams (map + sorting)
4. Number of Islands (BFS)
5. Merge K Sorted Lists (heap)
6. Kth Largest Element (min-heap)
7. Dijkstra Shortest Path (priority queue)
8. Coin Change (DP)
9. Sliding Window Maximum (deque)
10. LIS (patience sort)

---

## 🗂️ Supporting Materials

### Study Plan & Assessment

- **12-Week Schedule**: [`curriculum/study_plan/12-week-plan.md`](curriculum/study_plan/12-week-plan.md)
- **Mock Strategy**: [`curriculum/study_plan/assessment_mock_strategy.md`](curriculum/study_plan/assessment_mock_strategy.md)
- **GitHub Instructions**: [`curriculum/GITHUB_PUSH_INSTRUCTIONS.md`](curriculum/GITHUB_PUSH_INSTRUCTIONS.md)

### Language Templates (Ready to Use)

- **Python**: [`curriculum/templates/python_template.py`](curriculum/templates/python_template.py)
- **Java**: [`curriculum/templates/java_template.java`](curriculum/templates/java_template.java)
- **C++**: [`curriculum/templates/cpp_template.cpp`](curriculum/templates/cpp_template.cpp)

### Practice Problem Lists (JSON)

- Arrays, Strings, Linked Lists, Stacks & Queues, Hashing, Trees, Heaps, Graphs, Sorting & Searching, DP, Greedy, Graph Advanced, Advanced DS, Strings Advanced
- All under: `curriculum/practice_lists/`

---

## 📅 12-Week Study Timeline

| Week      | Phase            | Focus                              | Problems         | Mocks        |
| --------- | ---------------- | ---------------------------------- | ---------------- | ------------ |
| 1–2       | Foundations      | Arrays, Strings                    | 20               | 1            |
| 3–5       | Core DS          | LL, Stack, Queue, Hash, Tree, Heap | 24               | 2            |
| 6–8       | Algorithms       | Sort, Search, DP, Greedy, Graph    | 20               | 2            |
| 9–10      | Advanced         | Advanced DS, String patterns       | 10               | 1            |
| 11–12     | Revision & Mocks | Pattern drills, TCS-style mocks    | 10               | 4            |
| **TOTAL** |                  |                                    | **84+ problems** | **10 mocks** |

---

## ✅ What You Have

- ✅ **14 complete modules** with theory, patterns, and 4 problems each
- ✅ **12 major patterns** with templates and explanations
- ✅ **56+ curated practice problems** (easy to hard)
- ✅ **Comprehensive C++ STL reference** (8 guides + 10 examples)
- ✅ **12-week structured plan** with daily targets
- ✅ **Language templates** (Python, Java, C++)
- ✅ **Assessment & mock strategy**
- ✅ **Progress checklist** to track learning

---

## 🚀 How to Use This Curriculum

### Week-by-Week (Recommended)

1. Pick the module for the week (e.g., Arrays)
2. Read the module file (`01-arrays.md`)
3. Review C++ STL reference if needed
4. Solve 4 problems from practice list
5. Review patterns cheat sheet
6. Log mistakes in a file
7. Take weekly mock test

### Self-Paced (Alternative)

1. Go through modules in order (14 modules)
2. For each module: read → implement → solve 4 problems
3. After each module pair (2 modules), take a mock
4. Revisit weak patterns using cheat sheet
5. Do 4 full mocks in the final 2 weeks

### Focused Study (If short on time)

1. Focus on high-frequency patterns: **Two Pointers, Sliding Window, DP, BFS/DFS, Greedy**
2. Do 2–3 problems per pattern instead of 4
3. Compress 12 weeks to 6–8 weeks
4. Do at least 2 full mocks

---

## 📝 Tracking Progress

Use **`PROGRESS_CHECKLIST.md`** to:

- Mark modules as complete ✓
- Check off problems as solved
- Log mistakes with root causes
- Track mock test scores
- Identify weak topics

---

## 🎓 TCS NQT Exam Tips

1. **Choose ONE language** (Python or C++) and master it
2. **Practice fast I/O** — read problem once, understand, code cleanly
3. **Test on sample input** — always verify before submitting
4. **Manage time** — allocate 10 min/problem (read, code, test, submit)
5. **Handle edge cases** — empty inputs, single elements, duplicates, overflows
6. **Keep code clean** — variable names, comments, no unnecessary lines

---

## 📞 Quick Reference

### Complexity Cheat Sheet

- Sorting: **O(n log n)**
- Binary Search: **O(log n)**
- Hash operations: **O(1) avg, O(n) worst**
- Graph BFS/DFS: **O(V + E)**
- DP: **O(states × transitions)**
- Heap ops: **O(log n)**

### Common Time Limits

- 1 sec → Up to 10^8 operations
- 2 sec → Up to 2×10^8 operations

### When to Use Each Data Structure

- **Array/Vector**: Direct indexing, sorting
- **Map**: Counting, grouping, range queries (ordered)
- **Hash Map**: Counting, grouping, O(1) lookup
- **Set**: Uniqueness, sorted distinct elements
- **Heap**: Top-K, priority, merging
- **Tree**: Hierarchical data, DFS/BFS
- **Graph**: Nodes & edges, shortest path
- **DSU**: Connectivity, components
- **Segment Tree/BIT**: Range queries + updates

---

## 🔗 File Structure

```
dsa/
├── README.md                           (Root overview)
├── COMPLETE_COVERAGE.md                (This file — master reference)
├── PROGRESS_CHECKLIST.md               (Track your learning)
├── INDEX.md                            (This file)
│
├── curriculum/
│   ├── DSA-CURRICULUM.md
│   ├── GITHUB_PUSH_INSTRUCTIONS.md
│   │
│   ├── modules/                        (14 theory files)
│   │   ├── 01-arrays.md
│   │   ├── 02-strings.md
│   │   └── ... (14 total)
│   │
│   ├── practice_lists/                 (14 JSON files)
│   │   ├── arrays.json
│   │   └── ... (14 total)
│   │
│   ├── cheat_sheets/
│   │   └── patterns.md                 (12 core patterns)
│   │
│   ├── study_plan/
│   │   ├── 12-week-plan.md
│   │   └── assessment_mock_strategy.md
│   │
│   ├── templates/
│   │   ├── python_template.py
│   │   ├── java_template.java
│   │   └── cpp_template.cpp
│   │
│   └── cpp_stl_reference/              (8 guides + examples)
│       ├── README.md
│       ├── 01_vectors.md
│       ├── 02_strings.md
│       ├── 03_maps_sets.md
│       ├── 04_stack_queue.md
│       ├── 05_algorithms.md
│       ├── 06_pairs_tuples.md
│       ├── 07_iterators.md
│       └── 08_complete_examples.md
```

---

## 🎯 Next Steps

1. **Start Week 1**: Read `curriculum/modules/01-arrays.md`
2. **Use C++ STL**: Reference `curriculum/cpp_stl_reference/01_vectors.md`
3. **Solve Problems**: Practice from `curriculum/practice_lists/arrays.json`
4. **Track Progress**: Mark done in `PROGRESS_CHECKLIST.md`
5. **Push to GitHub**: Follow `curriculum/GITHUB_PUSH_INSTRUCTIONS.md`

---

**Last Updated**: March 17, 2026

**Total Content**: 14 modules + 12 patterns + 56+ problems + 8 STL guides + 10 examples + 12-week plan

**Estimated Time**: 12 weeks intensive, 10–15 hours/week

**Difficulty Progression**: Beginner → Intermediate → Advanced → Interview-Ready

---

**Good luck with TCS NQT! 🚀 You've got this!**
