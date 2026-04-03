# Stack, Queue, Deque, Priority Queue

## Stack (LIFO)

```cpp
stack<int> st;

st.push(5);               // O(1) — add to top
st.pop();                 // O(1) — remove from top (no return value!)
st.top();                 // O(1) — access top element
st.empty();               // O(1)
st.size();                // O(1)

// Example: Balanced Parentheses
stack<char> st;
for (char c : s) {
    if (c == '(' || c == '{' || c == '[') {
        st.push(c);
    } else {
        if (st.empty()) return false;
        char open = st.top(); st.pop();
        if (!matches(open, c)) return false;
    }
}
return st.empty();
```

## Queue (FIFO)

```cpp
queue<int> q;

q.push(5);                // O(1) — add to back
q.pop();                  // O(1) — remove from front (no return value!)
q.front();                // O(1) — access front element
q.back();                 // O(1) — access back element
q.empty();                // O(1)
q.size();                 // O(1)

// Example: BFS
queue<int> q;
vector<bool> visited(n, false);
q.push(start);
visited[start] = true;

while (!q.empty()) {
    int u = q.front(); q.pop();
    for (int v : adj[u]) {
        if (!visited[v]) {
            visited[v] = true;
            q.push(v);
        }
    }
}
```

## Deque (Double-ended Queue)

```cpp
deque<int> dq;

dq.push_back(5);          // O(1)
dq.push_front(3);         // O(1)
dq.pop_back();            // O(1)
dq.pop_front();           // O(1)
dq.front();               // O(1)
dq.back();                // O(1)
dq[i];                    // O(1) — random access
dq.at(i);                 // O(1) with bounds check

// Example: Sliding Window Maximum
deque<int> dq;  // stores indices, not values
for (int i = 0; i < arr.size(); i++) {
    // Remove elements outside the window
    while (!dq.empty() && dq.front() < i - k + 1) {
        dq.pop_front();
    }
    // Remove smaller elements from back
    while (!dq.empty() && arr[dq.back()] <= arr[i]) {
        dq.pop_back();
    }
    dq.push_back(i);
    if (i >= k - 1) {
        result.push_back(arr[dq.front()]);
    }
}
```

## Priority Queue (Max-Heap by default)

```cpp
priority_queue<int> pq;  // Max-heap

pq.push(5);               // O(log n)
pq.push(3);
pq.push(7);
pq.top();                 // O(1) — returns 7
pq.pop();                 // O(log n) — removes 7
pq.empty();               // O(1)
pq.size();                // O(1)

// Min-Heap (priority_queue with custom comparator)
priority_queue<int, vector<int>, greater<int>> minHeap;
minHeap.push(5);
minHeap.push(3);
minHeap.top();            // Returns 3

// Custom comparator for pairs
auto cmp = [](pair<int,int> a, pair<int,int> b) {
    return a.first > b.first;  // Min-heap by first
};
priority_queue<pair<int,int>, vector<pair<int,int>>, decltype(cmp)> pq(cmp);

// Example: Kth Largest Element
priority_queue<int, vector<int>, greater<int>> minHeap;  // min-heap
for (int x : arr) {
    minHeap.push(x);
    if (minHeap.size() > k) {
        minHeap.pop();
    }
}
return minHeap.top();  // kth largest

// Example: Dijkstra (min-heap of (distance, node))
priority_queue<pair<int,int>, vector<pair<int,int>>, greater<pair<int,int>>> pq;
pq.push({0, start});
while (!pq.empty()) {
    auto [dist, u] = pq.top(); pq.pop();
    if (dist > distance[u]) continue;  // Skip outdated entries
    for (auto [v, w] : adj[u]) {
        if (distance[u] + w < distance[v]) {
            distance[v] = distance[u] + w;
            pq.push({distance[v], v});
        }
    }
}
```

## Monotonic Stack Pattern (for Next Greater Element)

```cpp
// Find next greater element for each element
vector<int> nextGreater(vector<int>& arr) {
    int n = arr.size();
    vector<int> result(n, -1);
    stack<int> st;  // stores indices

    for (int i = n - 1; i >= 0; i--) {
        while (!st.empty() && arr[st.top()] <= arr[i]) {
            st.pop();  // Remove smaller elements
        }
        if (!st.empty()) {
            result[i] = arr[st.top()];
        }
        st.push(i);
    }
    return result;
}
```

## Time Complexity Summary

| Container      | Push     | Pop      | Top/Front | Size |
| -------------- | -------- | -------- | --------- | ---- |
| stack          | O(1)     | O(1)     | O(1)      | O(1) |
| queue          | O(1)     | O(1)     | O(1)      | O(1) |
| deque          | O(1)     | O(1)     | O(1)      | O(1) |
| priority_queue | O(log n) | O(log n) | O(1)      | O(1) |

## Pitfalls

- pop() does NOT return a value; always call top() first.
- priority_queue doesn't support random access (use array or vector if needed).
- Deque is more efficient than vector for push_front operations.
- For min-heap in priority_queue, use greater<T> comparator or negate values.
