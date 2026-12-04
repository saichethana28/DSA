# N Meetings in One Room

## Problem Statement

You are given two arrays:
- `start[]`: Starting time of each meeting.
- `end[]`: Ending time of each meeting.

Only one meeting can be conducted in the room at a time.

The objective is to select the maximum number of meetings that can be accommodated in the room without overlapping.

A meeting can be selected only if its starting time is strictly greater than the ending time of the previously selected meeting.

## Approach: Greedy Algorithm + Sorting

### Algorithm

1. Create pairs of `{start, end}` for every meeting.
2. Sort the meetings in ascending order of ending time.
3. If two meetings have the same ending time, sort them by ascending starting time.
4. Initialise:
   - `ans = 0` to count selected meetings.
   - `prev = -1` to track the ending time of the previously selected meeting.
5. Iterate through the sorted meetings:
   - If the current meeting's starting time is greater than `prev`, select it.
   - Increment `ans`.
   - Update `prev` to the current meeting's ending time.
6. Return `ans`.

## Code

```cpp
class Solution {
public:
    int maxMeetings(vector<int>& start, vector<int>& end) {
        int n = start.size();

        vector<pair<int,int>> v;

        for (int i = 0; i < n; i++) {
            v.push_back({start[i], end[i]});
        }

        sort(v.begin(), v.end(),
            [](const pair<int,int>& a, const pair<int,int>& b) {
                if (a.second == b.second) {
                    return a.first < b.first;
                }

                return a.second < b.second;
            });

        int ans = 0, prev = -1;

        for (int i = 0; i < n; i++) {
            if (v[i].first > prev) {
                ans++;
                prev = v[i].second;
            }
        }

        return ans;
    }
};
```

## Greedy Intuition

**Always select the meeting that finishes earliest.**

Why?

- Selecting the earliest finishing meeting leaves maximum time for the remaining meetings.
- This increases the possibility of accommodating more meetings.
- After selecting a meeting, only consider meetings that start strictly after its ending time.

### Example

Consider these meetings:

| Meeting | Start | End |
|---|---:|---:|
| A | 1 | 3 |
| B | 2 | 3 |
| C | 4 | 5 |
| D | 6 | 7 |

Selection:

1. Select A (1, 3).
2. Reject B (2, 3), because it overlaps with A.
3. Select C (4, 5).
4. Select D (6, 7).

Maximum meetings = **3**.

## Complexity Analysis

Let `N` be the number of meetings.

**Time Complexity:**
- Creating meeting pairs: `O(N)`
- Sorting: `O(N log N)`
- Traversal: `O(N)`

Overall: `O(N log N)`

**Space Complexity:** `O(N)` for storing meeting pairs.

## Key Takeaways

- Greedy strategy: Choose the meeting with the earliest finishing time.
- Sorting by ending time helps maximise the number of meetings.
- Use two values to track the answer and the previous meeting's ending time.
- Meetings with the same ending time cannot both be selected if they overlap.
- The compatibility condition is `current_start > previous_end` for this problem.

## Important Concepts to Revise

- Greedy Algorithms
- Activity Selection Problem
- Sorting with Custom Comparators
- Interval Scheduling