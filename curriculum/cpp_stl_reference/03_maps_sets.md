# Maps, Sets, and Unordered Variants

## Map (Ordered, Red-Black Tree)

```cpp
map<int, string> m;

// Insertion & Access
m[5] = "five";            // O(log n) — insert or update
m.insert({5, "five"});    // O(log n) — insert (fails silently if key exists)
m.insert_or_assign(5, "FIVE");  // O(log n) — insert or replace

// Deletion
m.erase(5);               // O(log n) — erase by key
m.erase(m.find(5));       // O(log n) — erase by iterator

// Search & Access
m.find(5);                // O(log n) — returns iterator or m.end()
m.count(5);               // O(log n) — returns 0 or 1
m[5];                     // O(log n) — access (creates entry if missing!)
m.at(5);                  // O(log n) — access with bounds check, throws

// Iteration (in sorted key order)
for (auto& [key, val] : m) { }  // C++17 structured bindings
for (auto it = m.begin(); it != m.end(); ++it) {
    int key = it->first;
    string val = it->second;
}

// Range queries
auto it = m.lower_bound(5);     // O(log n) — first key >= 5
auto it = m.upper_bound(5);     // O(log n) — first key > 5
```

## Unordered_map (Hash Table)

```cpp
unordered_map<int, string> um;

// Same methods as map, but:
// - O(1) average case, O(n) worst case
// - No ordering guarantee
// - Useful for frequency counting, memoization

// Example: frequency map
unordered_map<char, int> freq;
for (char c : s) {
    freq[c]++;  // O(1) average
}
```

## Set (Ordered, Red-Black Tree)

```cpp
set<int> s;

// Insertion
s.insert(5);              // O(log n)
s.insert({1, 2, 3});      // O(k log n) for k elements

// Deletion
s.erase(5);               // O(log n)

// Search
s.find(5);                // O(log n)
s.count(5);               // O(log n) — 0 or 1

// Iteration (in sorted order)
for (int x : s) { }       // Ascending order
for (auto it = s.rbegin(); it != s.rend(); ++it) { }  // Descending

// Range
auto it = s.lower_bound(5);  // O(log n)
auto it = s.upper_bound(5);  // O(log n)
```

## Unordered_set (Hash Set)

```cpp
unordered_set<int> us;

// Same as set, but O(1) average, O(n) worst case
// No order guarantee

// Example: detect duplicates
unordered_set<int> seen;
for (int x : arr) {
    if (seen.count(x)) { /* duplicate */ }
    seen.insert(x);  // O(1) average
}
```

## Multimap and Multiset

```cpp
multimap<int, string> mm;
mm.insert({1, "a"});
mm.insert({1, "b"});  // Allowed — same key multiple times

multiset<int> ms;
ms.insert(5);
ms.insert(5);  // Allowed — duplicates
ms.count(5);   // Returns 2

// Erase all with key 5
ms.erase(5);   // O(log n + count of element 5)
```

## Common DSA Patterns

### Frequency Counting (use unordered_map)

```cpp
unordered_map<int, int> freq;
for (int x : arr) freq[x]++;
for (auto& [key, cnt] : freq) {
    // process key with count cnt
}
```

### Group Elements (use map for order, unordered_map for speed)

```cpp
map<vector<int>, vector<int>> groups;  // signature -> elements
for (int x : arr) {
    vector<int> sig = getSignature(x);
    groups[sig].push_back(x);
}
```

### Intersection / Union

```cpp
unordered_set<int> s1(arr1.begin(), arr1.end());
unordered_set<int> s2(arr2.begin(), arr2.end());

// Intersection
unordered_set<int> result;
for (int x : s1) {
    if (s2.count(x)) result.insert(x);
}

// Union
unordered_set<int> unionSet = s1;
for (int x : s2) unionSet.insert(x);
```

### Sorted Unique Elements

```cpp
set<int> uniqueSorted(arr.begin(), arr.end());
vector<int> result(uniqueSorted.begin(), uniqueSorted.end());
```

## Time Complexity Summary

| Container     | Find                 | Insert               | Erase                | Iterate     |
| ------------- | -------------------- | -------------------- | -------------------- | ----------- |
| map           | O(log n)             | O(log n)             | O(log n)             | O(n)        |
| unordered_map | O(1) avg, O(n) worst | O(1) avg, O(n) worst | O(1) avg, O(n) worst | O(n)        |
| set           | O(log n)             | O(log n)             | O(log n)             | O(n) sorted |
| unordered_set | O(1) avg, O(n) worst | O(1) avg, O(n) worst | O(1) avg, O(n) worst | O(n)        |

## Pitfalls

- Using m[key] on a map will create an entry if it doesn't exist; use find() or count() to check first.
- unordered_map/set have O(n) worst-case performance; for guaranteed speed, prefer map/set in interviews.
- Iteration over map/set is in key-sorted order; unordered containers have no order.
- Multimap/multiset allow duplicates; use lower_bound/upper_bound to process all values with same key.
