# Iterators and Advanced Iteration

## Iterator Types

```cpp
// Random Access Iterators (vector, deque, array)
vector<int> v = {1, 2, 3, 4, 5};
auto it = v.begin();
it++;                      // Move forward
it--;                      // Move backward
it += 3;                   // Jump forward by 3
int x = it[2];             // Random access (offset)
int dist = it - v.begin(); // Distance between iterators

// Bidirectional Iterators (list, set, map)
list<int> lst = {1, 2, 3};
auto it = lst.begin();
it++;                      // Move forward
it--;                      // Move backward
// it += 3;  // NOT supported on bidirectional iterators

// Forward Iterators (unordered_set, unordered_map, forward_list)
// Only move forward (it++)

// Input/Output Iterators (streams)
// istream_iterator, ostream_iterator

// Reverse Iterators
vector<int> v = {1, 2, 3, 4, 5};
for (auto it = v.rbegin(); it != v.rend(); ++it) {
    cout << *it;  // Prints 5, 4, 3, 2, 1
}
```

## Iterator Operations

```cpp
#include <iterator>

vector<int> v = {1, 2, 3, 4, 5};
auto it = v.begin() + 2;  // Pointer to 3

// Advance
advance(it, 2);            // Move it forward by 2 (now points to 5)
// Works with all iterators (but O(n) for non-random-access)

// Distance
int dist = distance(v.begin(), it);  // O(1) for random-access, O(n) for others

// Next / Previous
auto nextIt = next(it);    // Returns iterator to next element (it unchanged)
auto prevIt = prev(it);    // Returns iterator to previous element

// Prev/next with offset
auto it2 = next(it, 3);    // 3 steps forward
auto it3 = prev(it, 2);    // 2 steps backward
```

## Common Iterator Patterns

### Iterate and Modify

```cpp
// Using iterators
for (auto it = v.begin(); it != v.end(); ++it) {
    *it *= 2;  // Modify element
}

// Using range-based loop (C++11)
for (int& x : v) {
    x *= 2;  // Modify element (use reference &)
}

// Const iterator (read-only)
for (const int& x : v) {
    // x *= 2;  // Error — cannot modify
}
```

### Erase While Iterating

```cpp
// Erase all even numbers
for (auto it = v.begin(); it != v.end(); ) {
    if (*it % 2 == 0) {
        it = v.erase(it);  // erase returns iterator to next element
    } else {
        ++it;
    }
}

// Or use erase-remove idiom
v.erase(remove_if(v.begin(), v.end(), [](int x) { return x % 2 == 0; }), v.end());
```

### Map/Set Iteration with Structured Bindings

```cpp
map<string, int> m = {{"a", 1}, {"b", 2}};

// C++17 structured bindings
for (auto& [key, value] : m) {
    cout << key << ": " << value << endl;
}

// Without structured bindings (C++11)
for (auto& p : m) {
    cout << p.first << ": " << p.second << endl;
}

// Const iteration
for (const auto& [key, value] : m) {
    // Cannot modify
}
```

### Custom Iterator Loop (useful for complex traversals)

```cpp
// BFS with custom iterator pattern
queue<int> q;
q.push(start);
unordered_set<int> visited;
visited.insert(start);

while (!q.empty()) {
    int u = q.front(); q.pop();
    for (int v : adj[u]) {
        if (visited.find(v) == visited.end()) {
            visited.insert(v);
            q.push(v);
        }
    }
}
```

## Iterator Conversion

```cpp
// Vector to iterator
vector<int> v = {1, 2, 3};
auto it = v.begin() + 1;  // Points to 2

// Back to index
int idx = it - v.begin();  // 1

// Reverse iterator to forward iterator
auto revIt = v.rbegin();
auto fwdIt = --revIt.base();  // Convert reverse to forward

// Get value from iterator
int val = *it;  // Dereference iterator
```

## Iterator Invalidation

```cpp
vector<int> v = {1, 2, 3, 4, 5};
auto it = v.begin() + 2;  // Points to 3

v.push_back(10);  // Might invalidate iterators if reallocation occurs
// Safe: iterators still valid in this case (just added to end)

v.insert(it, 99);  // Invalidates it and all iterators after it
// If you need it, get it again: it = v.begin() + 2;

v.erase(it);       // Invalidates it
// Use: it = v.erase(it);  to get next iterator

// For list, insert/erase only invalidate erased iterators
list<int> lst = {1, 2, 3};
auto it = lst.begin();
++it;  // Points to 2
lst.erase(it);  // Only it is invalidated
// Other iterators remain valid

// For map/set/unordered_map/unordered_set:
// insert/erase only invalidates iterators to erased elements
map<int, int> m;
auto it = m.begin();
m.insert({5, 10});  // it still valid (insertion doesn't affect existing iterators)
m.erase(it);        // Only it is invalidated
```

## Time Complexity Summary

| Operation          | Vector | List | Set/Map | Unordered |
| ------------------ | ------ | ---- | ------- | --------- |
| begin()/end()      | O(1)   | O(1) | O(1)    | O(1)      |
| advance(it, n)     | O(1)   | O(n) | O(n)    | O(n)      |
| distance           | O(1)   | O(n) | O(n)    | O(n)      |
| \*it (dereference) | O(1)   | O(1) | O(1)    | O(1)      |
| it++               | O(1)   | O(1) | O(1)    | O(1)      |
| next/prev          | O(1)   | O(n) | O(n)    | O(n)      |

## Pitfalls

- After erase(), iterators to erased element and beyond are invalid (except for map/set which only invalidates erased).
- advance() is O(n) for non-random-access containers; prefer ++it or iter.base() where possible.
- Range-based loops (for...in) are preferred over manual iterator loops for clarity.
- Const iterators (const_iterator) prevent modification; use when you don't intend to change elements.
