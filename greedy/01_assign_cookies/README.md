# Assign Cookies

## Problem Statement
You are given two integer arrays:
- `g[]`: Greed factor of each child.
- `s[]`: Size of each cookie.

A child is content if they receive a cookie whose size is greater than or equal to their greed factor.

Each child can receive at most one cookie, and each cookie can be assigned to at most one child.

Return the maximum number of content children.

## Approach: Greedy + Two Pointers

1. Sort both arrays in ascending order.
2. Use two pointers:
   - `i` → current cookie.
   - `j` → current child.
3. If the current cookie can satisfy the current child (`s[i] >= g[j]`):
   - Assign the cookie.
   - Move to the next child (`j++`).
4. Always move to the next cookie (`i++`).
5. Return `j`, which represents the number of content children.

## Code

```cpp
class Solution {
public:
    int findContentChildren(vector<int>& g, vector<int>& s) {
        int i = 0, j = 0;

        sort(g.begin(), g.end());
        sort(s.begin(), s.end());

        while (i < s.size() && j < g.size()) {
            if (s[i] >= g[j]) {
                j++;
            }
            i++;
        }

        return j;
    }
};
```

## Complexity Analysis

Let:
- `N` = number of children.
- `M` = number of cookies.

**Time Complexity:**
- Sorting greed factors: `O(N log N)`
- Sorting cookie sizes: `O(M log M)`
- Two-pointer traversal: `O(N + M)`

Overall: `O(N log N + M log M)`

**Space Complexity:**
- `O(1)` auxiliary space, excluding the sorting implementation's stack space.

## Key Takeaways

- Greedy strategy: Give the smallest sufficient cookie to the least greedy child.
- Sorting helps make optimal assignments efficiently.
- Two pointers avoid unnecessary nested loops.
- Always move the cookie pointer; move the child pointer only when the child is satisfied.