# Algorithms (Sorting, Searching, Transformations)

## Sorting

```cpp
#include <algorithm>

vector<int> v = {3, 1, 4, 1, 5, 9, 2, 6};

// Sort in ascending order (O(n log n) — typically introsort)
sort(v.begin(), v.end());

// Sort in descending order
sort(v.begin(), v.end(), greater<int>());

// Sort with custom comparator
sort(v.begin(), v.end(), [](int a, int b) {
    return a > b;  // descending
});

// Sort pairs by first, then second
vector<pair<int, int>> vp = {{3, 2}, {1, 5}, {1, 2}};
sort(vp.begin(), vp.end());  // Sorts by first, then second by default

// Stable sort (relative order of equal elements preserved)
stable_sort(v.begin(), v.end());  // O(n log n) time, O(n) space

// Partial sort (only first k elements sorted)
partial_sort(v.begin(), v.begin() + 3, v.end());  // O(n log k)

// Nth element (partition, not full sort)
nth_element(v.begin(), v.begin() + k, v.end());  // O(n) average
// After this, v[k] is at its sorted position, left <= v[k] <= right (but not fully sorted)
```

## Searching

```cpp
// Binary search on sorted array
bool found = binary_search(v.begin(), v.end(), 5);  // O(log n)

// Find first element >= target (lower_bound)
auto it = lower_bound(v.begin(), v.end(), 5);  // O(log n)

// Find first element > target (upper_bound)
auto it = upper_bound(v.begin(), v.end(), 5);  // O(log n)

// Example: count occurrences in sorted array
int count = upper_bound(v.begin(), v.end(), 5) - lower_bound(v.begin(), v.end(), 5);

// Linear search
auto it = find(v.begin(), v.end(), 5);  // O(n)
if (it != v.end()) { /* found */ }

// Find if any element satisfies condition
auto it = find_if(v.begin(), v.end(), [](int x) { return x > 10; });  // O(n)

// Count elements satisfying condition
int cnt = count_if(v.begin(), v.end(), [](int x) { return x % 2 == 0; });  // O(n)
```

## Transformations & Modifications

```cpp
// Reverse
reverse(v.begin(), v.end());  // O(n)

// Rotate left by k positions
rotate(v.begin(), v.begin() + k, v.end());  // O(n)

// Fill with value
fill(v.begin(), v.end(), 0);  // O(n)

// Transform (apply function to each element)
transform(v.begin(), v.end(), v.begin(), [](int x) { return x * 2; });  // O(n)

// Copy
vector<int> v2;
copy(v.begin(), v.end(), back_inserter(v2));  // O(n)

// Remove duplicates (for set behavior)
sort(v.begin(), v.end());
v.erase(unique(v.begin(), v.end()), v.end());  // O(n log n) overall

// Permutation
sort(v.begin(), v.end());
do {
    // Process permutation
} while (next_permutation(v.begin(), v.end()));  // All permutations
```

## Numeric Operations

```cpp
#include <numeric>

// Sum of all elements
int sum = accumulate(v.begin(), v.end(), 0);  // O(n)

// Sum with operation
int prod = accumulate(v.begin(), v.end(), 1, [](int a, int b) { return a * b; });  // O(n)

// Prefix sums (cumulative sum in-place)
vector<int> prefix(n);
partial_sum(v.begin(), v.end(), prefix.begin());  // O(n)

// Differences (differences between consecutive elements)
vector<int> diff(n);
adjacent_difference(v.begin(), v.end(), diff.begin());  // O(n)

// GCD (C++17)
int g = gcd(a, b);  // O(log(min(a,b)))

// LCM (C++17)
int l = lcm(a, b);  // O(log(min(a,b)))
```

## Min/Max Operations

```cpp
// Find min/max element
int minVal = *min_element(v.begin(), v.end());  // O(n)
int maxVal = *max_element(v.begin(), v.end());  // O(n)

// Min/max with custom comparator
int minVal = *min_element(v.begin(), v.end(), [](int a, int b) { return a > b; });

// Pair of min and max
auto [minV, maxV] = minmax_element(v.begin(), v.end());  // O(n)

// Clamp value (C++17)
int clamped = clamp(x, 1, 10);  // Restricts x to [1, 10]
```

## Set Operations (on sorted ranges)

```cpp
// Requires both ranges to be sorted
vector<int> a = {1, 2, 3, 5};
vector<int> b = {2, 3, 4, 5};
vector<int> result;

// Set union
set_union(a.begin(), a.end(), b.begin(), b.end(), back_inserter(result));  // O(n + m)
// result: {1, 2, 3, 4, 5}

// Set intersection
set_intersection(a.begin(), a.end(), b.begin(), b.end(), back_inserter(result));  // O(n + m)
// result: {2, 3, 5}

// Set difference (a - b)
set_difference(a.begin(), a.end(), b.begin(), b.end(), back_inserter(result));  // O(n + m)
// result: {1}

// Set symmetric difference ((a-b) ∪ (b-a))
set_symmetric_difference(a.begin(), a.end(), b.begin(), b.end(), back_inserter(result));
// result: {1, 4}
```

## Common DSA Patterns

### Sorting Custom Objects

```cpp
struct Student {
    string name;
    int marks;
    bool operator<(const Student& other) const {
        return marks > other.marks;  // Descending by marks
    }
};

vector<Student> students = {...};
sort(students.begin(), students.end());
```

### Binary Search on Answer

```cpp
// Find minimum value such that predicate is true
int left = 1, right = 1e9;
while (left < right) {
    int mid = left + (right - left) / 2;
    if (isPossible(mid)) {
        right = mid;
    } else {
        left = mid + 1;
    }
}
// left is the answer
```

## Time Complexity Summary

| Algorithm               | Time       | Notes                                        |
| ----------------------- | ---------- | -------------------------------------------- |
| sort                    | O(n log n) | Introsort (quicksort + heapsort + insertion) |
| stable_sort             | O(n log n) | Guaranteed stable                            |
| partial_sort            | O(n log k) | Sort first k elements                        |
| nth_element             | O(n)       | Partition only                               |
| binary_search           | O(log n)   | Requires sorted array                        |
| lower_bound/upper_bound | O(log n)   | Requires sorted array                        |
| find                    | O(n)       | Linear search                                |
| find_if                 | O(n)       | Linear search with predicate                 |
| reverse                 | O(n)       | In-place                                     |
| unique                  | O(n)       | Requires sorted array                        |
| accumulate              | O(n)       | Sum/product reduction                        |

## Pitfalls

- Algorithms work on iterators; they don't know container size (use begin/end).
- Sorting modifies the container in-place.
- Binary search requires a sorted array; always sort before using binary_search/lower_bound.
- unique() doesn't actually remove duplicates; it returns an iterator to the end of unique elements (use erase()).
- set_operations require sorted input ranges.
