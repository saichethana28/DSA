# LeetCode 56: Merge Intervals

## Problem Statement

Given an array of intervals where `intervals[i] = [starti, endi]`, merge all overlapping intervals and return an array of the non-overlapping intervals that cover all the intervals in the input.

## Approach 1: Brute Force – Check All Merged Intervals

### Intuition

For every interval, check whether it overlaps with any interval already present in the answer.

- If an overlap exists, merge the intervals by updating the start and end points.
- Otherwise, add the current interval to the answer.

Sorting the intervals first makes processing easier, but we still compare each interval against the existing merged intervals.

### Algorithm

1. Sort the intervals based on their starting points.
2. Traverse each interval.
3. For the current interval, check every interval already present in the answer.
4. If an overlap is found:
   - Update the starting point using `min()`.
   - Update the ending point using `max()`.
5. If no overlap is found, add the current interval to the answer.
6. Return the answer.

### Code

```cpp
class Solution {
public:
    vector<vector<int>> merge(vector<vector<int>>& intervals) {
        sort(intervals.begin(), intervals.end());

        vector<vector<int>> ans;

        for (auto& interval : intervals) {
            bool merged = false;

            for (auto& res : ans) {
                if (interval[0] <= res[1] &&
                    interval[1] >= res[0]) {

                    res[0] = min(res[0], interval[0]);
                    res[1] = max(res[1], interval[1]);

                    merged = true;
                    break;
                }
            }

            if (!merged) {
                ans.push_back(interval);
            }
        }

        return ans;
    }
};
```

### Complexity Analysis

- **Time Complexity:** `O(N²)` in the worst case, as every interval may be compared with multiple intervals in the answer.
- **Space Complexity:** `O(N)` for the answer array, excluding sorting space.

---

## Approach 2: Optimal – Merge Using Current Interval (Inner While Loop)

### Intuition

After sorting the intervals by their starting points, overlapping intervals will appear consecutively.

We maintain two variables:
- `l`: Starting point of the current merged interval.
- `r`: Ending point of the current merged interval.

Keep merging subsequent intervals as long as the next interval's starting point is less than or equal to the current ending point.

Once no more overlapping intervals exist, add the merged interval to the answer.

### Algorithm

1. Sort intervals by starting point.
2. Initialise `i = 0`.
3. Traverse using a `while` loop:
   - Initialise `l` and `r` with the current interval.
   - Move to the next interval.
   - While the next interval overlaps with the current interval:
     - Update `l = min(l, intervals[i][0])`.
     - Update `r = max(r, intervals[i][1])`.
     - Increment `i`.
   - Add `{l, r}` to the answer.
4. Return the answer.

### Code

```cpp
class Solution {
public:
    vector<vector<int>> merge(vector<vector<int>>& intervals) {
        int n = intervals.size();
        vector<vector<int>> ans;

        sort(intervals.begin(), intervals.end(),
            [](const vector<int>& a, const vector<int>& b) {
                if (a[0] == b[0])
                    return a[1] < b[1];

                return a[0] < b[0];
            }
        );

        int i = 0;

        while (i < n) {
            int l = intervals[i][0];
            int r = intervals[i][1];
            i++;

            while (i < n && intervals[i][0] <= r) {
                l = min(l, intervals[i][0]);
                r = max(r, intervals[i][1]);
                i++;
            }

            ans.push_back({l, r});
        }

        return ans;
    }
};
```

### Complexity Analysis

- **Time Complexity:** `O(N log N)` – Sorting takes `O(N log N)` and traversal takes `O(N)`.
- **Space Complexity:** `O(N)` for the answer array, excluding sorting space.

---

## Approach 3: Optimal – Compare With the Last Merged Interval (For Loop)

### Intuition

Instead of explicitly using an inner `while` loop to merge overlapping intervals, maintain the answer array as the collection of merged intervals.

For every interval, compare it with the last interval in the answer using `ans.back()`.

There are two possibilities:

1. **No overlap:** If the current interval starts after the last merged interval ends, add it to the answer.
2. **Overlap:** Otherwise, merge it by updating the ending point of the last interval.

Since the intervals are already sorted by starting point, we only need to compare with the last merged interval.

### Algorithm

1. Sort the intervals based on their starting points.
2. Traverse each interval using a `for` loop.
3. Check whether:
   - The answer is empty, or
   - The current interval's starting point is greater than the ending point of the last merged interval.
4. If either condition is true, add the current interval to the answer.
5. Otherwise, merge the current interval with the last interval:
   - Update `ans.back()[1]` using `max()`.
6. Return the answer.

### Code

```cpp
class Solution {
public:
    vector<vector<int>> merge(vector<vector<int>>& intervals) {
        vector<vector<int>> ans;

        sort(intervals.begin(), intervals.end());

        for (auto& interval : intervals) {

            if (ans.empty() ||
                interval[0] > ans.back()[1]) {

                ans.push_back(interval);
            }
            else {
                ans.back()[1] =
                    max(ans.back()[1], interval[1]);
            }
        }

        return ans;
    }
};
```

### Complexity Analysis

- **Time Complexity:** `O(N log N)` – Sorting takes `O(N log N)` and traversal takes `O(N)`.
- **Space Complexity:** `O(N)` for the answer array, excluding sorting space.

---

## Comparison of Approaches

| Feature | Brute Force | Optimal – Inner While | Optimal – For Loop |
|---|---|---|---|
| Sorting | Yes | Yes | Yes |
| Traversal | Nested loops | Nested while loops | Single for loop |
| Merging | Check all answer intervals | Maintain `l` and `r` | Update `ans.back()` |
| Time Complexity | `O(N²)` | `O(N log N)` | `O(N log N)` |
| Space Complexity | `O(N)` | `O(N)` | `O(N)` |

## Key Takeaways

1. **Sorting is the key:** Sorting intervals by starting point ensures that overlapping intervals appear consecutively.
2. **Overlap condition:**

   ```cpp
   currentStart <= previousEnd
   ```

3. **Non-overlap condition:**

   ```cpp
   currentStart > previousEnd
   ```

4. **Always update the ending point using `max()`:** The next interval may extend beyond the current merged interval.
5. **Use `ans.back()`:** It gives direct access to the last merged interval, allowing efficient merging in a single traversal.
6. Both optimal approaches have the same time complexity, but the `for` loop approach is shorter and commonly used in editorial solutions.

## Important Concepts

- Sorting with custom comparators.
- Greedy algorithm.
- Interval merging.
- Nested loops versus single-pass traversal.
- `vector<vector<int>>`.
- `ans.back()` in C++.
- `min()` and `max()` functions.