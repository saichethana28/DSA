# Non-overlapping Intervals (LeetCode 435)

## Problem Statement

Given an array of intervals where `intervals[i] = [start, end]`, return the minimum number of intervals you need to remove to make the remaining intervals non-overlapping.

Two intervals that only touch at their boundaries are considered non-overlapping.

## Approach: Greedy Algorithm + Sorting

### Algorithm

1. Sort intervals in ascending order of ending time.
2. If two intervals have the same ending time, sort them by ascending starting time.
3. Initialise:
   - `ans = 0` to count the number of non-overlapping intervals.
   - `prev = -50001` to track the ending time of the previously selected interval.
4. Iterate through the sorted intervals:
   - If the current interval's starting time is greater than or equal to `prev`:
     - Select the interval.
     - Increment `ans`.
     - Update `prev` to its ending time.
   - Otherwise, skip the interval because it overlaps with the previously selected interval.
5. Return `n - ans`, representing the minimum number of intervals to remove.

## Code

```cpp
class Solution {
public:
    int eraseOverlapIntervals(vector<vector<int>>& intervals) {
        sort(intervals.begin(), intervals.end(),
            [](const vector<int>& a, const vector<int>& b) {
                if (a[1] == b[1]) {
                    return a[0] < b[0];
                }
                return a[1] < b[1];
            });

        int n = intervals.size();
        int ans = 0, prev = -50001;

        for (int i = 0; i < n; i++) {
            if (prev <= intervals[i][0]) {
                ans++;
                prev = intervals[i][1];
            }
        }

        return n - ans;
    }
};
```

## Greedy Intuition

**Always select the interval that finishes earliest.**

Why?
- An interval that finishes earlier leaves more room for subsequent intervals.
- This helps maximise the number of non-overlapping intervals.
- Instead of directly finding the minimum removals, we maximise the number of intervals we can keep.

Therefore:

`Minimum removals = Total intervals - Maximum non-overlapping intervals`

### Important Condition

```cpp
if (prev <= intervals[i][0])
```

We use `<=` because intervals that touch at their boundaries are considered non-overlapping.

For example:
- `[1, 2]` and `[2, 3]` → Non-overlapping.
- `[1, 3]` and `[2, 4]` → Overlapping.

## Complexity Analysis

Let `N` be the number of intervals.

**Time Complexity:**
- Sorting: `O(N log N)`
- Traversal: `O(N)`

Overall: `O(N log N)`

**Space Complexity:** `O(1)` auxiliary space, excluding sorting stack space.

## Key Takeaways

- Greedy strategy: Sort by earliest ending time.
- Keep the maximum number of non-overlapping intervals.
- Remove the remaining intervals.
- Prefer intervals that finish earlier because they leave more room for future intervals.
- Boundary-touching intervals are allowed in this problem.

## Important Concepts to Revise

- Greedy Algorithms
- Interval Scheduling
- Sorting with Custom Comparators
- Activity Selection Problem
- Non-overlapping Intervals