# Vector (Dynamic Array)

## Key Methods

```cpp
vector<int> v;

// Insertion & Modification
v.push_back(5);           // O(1) amortized — add to end
v.pop_back();             // O(1) — remove from end
v.insert(v.begin() + 2, 10);  // O(n) — insert at position
v.erase(v.begin() + 2);   // O(n) — remove at position
v.clear();                // O(n) — remove all elements

// Access
v[i];                     // O(1) — no bounds check
v.at(i);                  // O(1) — with bounds check, throws exception
v.front();                // O(1) — first element
v.back();                 // O(1) — last element

// Size & Capacity
v.size();                 // O(1) — number of elements
v.capacity();             // O(1) — allocated space
v.empty();                // O(1) — check if empty
v.resize(10);             // O(n) if shrinking, O(1) amortized if growing
v.reserve(20);            // O(n) — pre-allocate capacity without adding elements

// Iteration
for (int x : v) { }       // Range-based loop
for (auto it = v.begin(); it != v.end(); ++it) { }  // Iterator loop

// Search
find(v.begin(), v.end(), 5);  // O(n) — returns iterator or v.end()
```

## Common Patterns

### Pair with Index

```cpp
vector<pair<int, int>> vp;
vp.push_back({5, 0});  // value, index
sort(vp.begin(), vp.end());  // sorts by first, then second
```

### 2D Vector (Matrix)

```cpp
vector<vector<int>> matrix(n, vector<int>(m, 0));  // n×m matrix initialized to 0
```

### Erase and Remove Idiom

```cpp
// Remove all occurrences of value x
v.erase(remove(v.begin(), v.end(), x), v.end());  // O(n)
```

## Time Complexity Summary

| Operation | Time           |
| --------- | -------------- |
| push_back | O(1) amortized |
| pop_back  | O(1)           |
| insert    | O(n)           |
| erase     | O(n)           |
| access    | O(1)           |
| find      | O(n)           |

## Pitfalls

- Don't rely on capacity() for correctness (only for performance).
- After erase(), iterators after the erased element are invalidated.
- Accessing v[i] when i >= size() is undefined behavior (use at() for safety in debug).
