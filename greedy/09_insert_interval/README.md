# Insert Interval (LeetCode 57)

## Problem Statement

You are given a sorted array of non-overlapping intervals and a new interval.

Insert the new interval into the existing intervals and merge any overlapping intervals.

Return the resulting array of non-overlapping intervals in sorted order.

---

## Approach 1: Brute Force

### Intuition

Insert the new interval into the existing array, sort all intervals based on their starting times, and merge overlapping intervals.

### Algorithm

1. Add `newInterval` to the existing intervals.
2. Sort all intervals by starting time.
3. Traverse the sorted intervals.
4. If the current interval overlaps with the last interval in the answer:
   - Merge them by updating the ending time.
5. Otherwise, add the current interval to the answer.
6. Return the merged intervals.

### Code

```cpp
class Solution {
public:
    vector<vector<int>> insert(vector<vector<int>>& intervals, vector<int>& newInterval) {
        intervals.push_back(newInterval);

        sort(intervals.begin(), intervals.end());

        vector<vector<int>> ans;

        for (auto &interval : intervals) {
            if (ans.empty() || ans.back()[1] < interval[0]) {
                ans.push_back(interval);
            }
            else {
                ans.back()[1] = max(ans.back()[1], interval[1]);
            }
        }

        return ans;
    }
};
```

### Complexity Analysis

- Sorting: `O(N log N)`
- Merging: `O(N)`
- **Time Complexity:** `O(N log N)`
- **Space Complexity:** `O(N)` for the answer array, excluding sorting space.

---

## Approach 2: Optimal — Greedy + Three Phases

### Intuition

Since the given intervals are already sorted and non-overlapping, there is no need to sort them again.

We can process the intervals in three phases:

1. Intervals before the new interval.
2. Overlapping intervals.
3. Intervals after the new interval.

### Algorithm

**Phase 1: Add intervals before the new interval**

- Traverse while the current interval's ending time is smaller than the new interval's starting time.
- Add these intervals directly to the answer.

**Phase 2: Merge overlapping intervals**

- Traverse while the current interval's starting time is less than or equal to the new interval's ending time.
- Update the new interval:
  - Start = `min(newInterval[0], intervals[i][0])`
  - End = `max(newInterval[1], intervals[i][1])`
- Continue until all overlapping intervals are merged.

**Phase 3: Add remaining intervals**

- Add the merged new interval to the answer.
- Add all remaining intervals directly because they do not overlap.

### Code

```cpp
class Solution {
public:
    vector<vector<int>> insert(vector<vector<int>>& intervals, vector<int>& newInterval) {
        int n = intervals.size();

        vector<vector<int>> ans;

        int i = 0;

        // Phase 1: Add intervals before newInterval
        while (i < n && intervals[i][1] < newInterval[0]) {
            ans.push_back(intervals[i]);
            i++;
        }

        // Phase 2: Merge overlapping intervals
        while (i < n && intervals[i][0] <= newInterval[1]) {
            newInterval[0] = min(newInterval[0], intervals[i][0]);
            newInterval[1] = max(newInterval[1], intervals[i][1]);
            i++;
        }

        // Add the merged interval
        ans.push_back(newInterval);

        // Phase 3: Add remaining intervals
        while (i < n) {
            ans.push_back(intervals[i]);
            i++;
        }

        return ans;
    }
};
```

### Complexity Analysis

- Each existing interval is visited at most once.
- No additional sorting is required.

**Time Complexity:** `O(N)`

**Space Complexity:** `O(N)` for the answer array.

---

## Approach Comparison

| Parameter | Brute Force | Optimal |
|---|---|---|
| Strategy | Insert + Sort + Merge | Three-phase traversal |
| Sorting | Required | Not required |
| Time Complexity | `O(N log N)` | `O(N)` |
| Auxiliary Space | `O(N)` | `O(1)` excluding output |

## Key Takeaways

- Always check whether the input is already sorted before applying sorting.
- Intervals can be categorised into before, overlapping and after.
- Use `min()` and `max()` to merge overlapping intervals.
- The condition `intervals[i][0] <= newInterval[1]` also handles touching intervals.
- A single traversal is sufficient for the optimal approach.

## Important Concepts to Revise

- Greedy Algorithms
- Interval Merging
- Sorting
- Two Pointers
- Boundary Conditions