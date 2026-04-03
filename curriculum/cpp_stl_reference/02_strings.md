# String Operations

## Key Methods

```cpp
string s = "hello";

// Modification
s += "world";              // O(k) where k = length of "world" (amortized)
s.append("!");             // O(k) — append substring
s.push_back('x');          // O(1) amortized
s.pop_back();              // O(1)
s.insert(2, "XX");         // O(n) — insert at position
s.erase(1, 3);             // O(n) — erase 3 chars starting at position 1
s.replace(0, 2, "HE");     // O(n) — replace substring

// Access & Search
s[i];                      // O(1) — no bounds check
s.at(i);                   // O(1) — with bounds check
s.substr(1, 3);            // O(k) — create substring "ell"
s.find("ll");              // O(n*m) — find substring, returns npos if not found
s.find_first_of("aeiou");  // O(n) — find first vowel
s.find_last_of("aeiou");   // O(n) — find last vowel

// Conversion
int num = stoi(s);         // O(n) — string to int
long num = stol(s);        // O(n) — string to long
string num_str = to_string(42);  // O(log n) — int to string

// Size & Capacity
s.length();                // O(1)
s.size();                  // O(1)
s.capacity();              // O(1)
s.empty();                 // O(1)

// Iteration
for (char c : s) { }       // O(n) — range-based
for (auto it = s.begin(); it != s.end(); ++it) { }
```

## Common DSA Patterns

### Two-Pointer Palindrome Check

```cpp
bool isPalindrome(string s) {
    int left = 0, right = s.size() - 1;
    while (left < right) {
        if (s[left] != s[right]) return false;
        left++;
        right--;
    }
    return true;
}
```

### Frequency Map

```cpp
unordered_map<char, int> freq;
for (char c : s) {
    freq[c]++;
}
```

### Reverse String

```cpp
reverse(s.begin(), s.end());  // O(n) — in-place
```

### Check Anagram (sort)

```cpp
string s1 = "listen", s2 = "silent";
sort(s1.begin(), s1.end());
sort(s2.begin(), s2.end());
if (s1 == s2) { /* anagrams */ }
```

### Sliding Window Substring

```cpp
// Find longest substring without repeating characters
int maxLen = 0;
unordered_map<char, int> lastSeen;
for (int r = 0, l = 0; r < s.size(); r++) {
    if (lastSeen.count(s[r]) && lastSeen[s[r]] >= l) {
        l = lastSeen[s[r]] + 1;
    }
    lastSeen[s[r]] = r;
    maxLen = max(maxLen, r - l + 1);
}
```

## Time Complexity Summary

| Operation | Time           |
| --------- | -------------- |
| +=        | O(k) amortized |
| []        | O(1)           |
| find      | O(n\*m)        |
| substr    | O(k)           |
| stoi      | O(n)           |
| reverse   | O(n)           |

## Pitfalls

- string::npos is the largest possible size_t value; use it to check find() result.
- string concatenation with += is O(k); avoid loops of += (use stringstream instead).
- substr() creates a copy; use iterators/indices when possible for performance.
