# Pairs and Tuples

## Pair

```cpp
#include <utility>

// Create and access
pair<int, string> p = {5, "five"};
pair<int, string> p = make_pair(5, "five");  // Alternative

int first = p.first;       // O(1)
string second = p.second;  // O(1)

// Comparison (lexicographic)
pair<int, int> a = {1, 5};
pair<int, int> b = {1, 3};
if (a > b) { }  // True because (1==1) and (5>3)

// Sorting pairs (by default, sorts by first, then second)
vector<pair<int, int>> vp = {{3, 5}, {1, 10}, {1, 2}};
sort(vp.begin(), vp.end());  // {{1, 2}, {1, 10}, {3, 5}}

// Reverse sorting pairs
sort(vp.begin(), vp.end(), [](auto& a, auto& b) {
    return a > b;  // Descending
});

// Structured bindings (C++17)
auto [x, y] = p;  // x = 5, y = "five"

// Tuple unpacking (C++17)
for (auto& [key, val] : map) {
    // Use key and val directly
}
```

## Tuple (N-ary extension of pair)

```cpp
#include <tuple>

// Create
tuple<int, string, double> t = {5, "five", 5.5};
auto t = make_tuple(5, "five", 5.5);

// Access by index
int x = get<0>(t);      // 5
string s = get<1>(t);   // "five"
double d = get<2>(t);   // 5.5

// Tuple size
constexpr int sz = tuple_size<decltype(t)>::value;  // 3

// Structured bindings (C++17, preferred)
auto [x, s, d] = t;  // Cleaner

// Comparison
tuple<int, int> a = {1, 5};
tuple<int, int> b = {1, 3};
if (a > b) { }  // True (lexicographic)

// Sorting tuples
vector<tuple<int, string, double>> data = {...};
sort(data.begin(), data.end());  // Sorts by first elem, then second, then third

// Tie (for assignment without structured bindings, C++11)
int x;
string s;
tie(x, s) = t;  // Extract first two elements (ignored with std::ignore)
```

## Common DSA Patterns

### Value-Index Pair

```cpp
vector<pair<int, int>> vp;
for (int i = 0; i < arr.size(); i++) {
    vp.push_back({arr[i], i});
}
sort(vp.begin(), vp.end());  // Sort by value, maintain original indices
```

### Multi-Key Sorting

```cpp
// Sort by first component ascending, second descending
vector<pair<int, int>> vp = {...};
sort(vp.begin(), vp.end(), [](auto& a, auto& b) {
    if (a.first != b.first) return a.first < b.first;
    return a.second > b.second;
});
```

### Group by Key (Map of Pairs)

```cpp
map<int, vector<int>> groups;  // key -> list of values
for (auto& [key, val] : data) {
    groups[key].push_back(val);
}
```

### Priority by Multiple Criteria

```cpp
auto cmp = [](const pair<int, int>& a, const pair<int, int>& b) {
    if (a.first != b.first) return a.first > b.first;  // Descending by first
    return a.second < b.second;  // Ascending by second
};
priority_queue<pair<int, int>, vector<pair<int, int>>, decltype(cmp)> pq(cmp);
```

## Time Complexity Summary

| Operation         | Time       |
| ----------------- | ---------- |
| Create pair/tuple | O(1)       |
| Access (get/[])   | O(1)       |
| Compare pairs     | O(1)       |
| Sort pairs        | O(n log n) |
| Tuple unpacking   | O(1)       |

## Pitfalls

- Lexicographic comparison: use custom comparators for non-default orderings.
- Structured bindings (C++17) are cleaner than tie() and get<>.
- Pairs and tuples are value types; they're copied when passed without references.
