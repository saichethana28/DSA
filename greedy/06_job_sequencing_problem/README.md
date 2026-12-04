# Job Sequencing Problem

## Problem Statement

Given two arrays:
- `deadline[]`: Deadline of each job.
- `profit[]`: Profit earned by completing each job before or on its deadline.

Each job takes exactly one unit of time, and only one job can be performed at a time.

The objective is to:
1. Maximise the number of jobs completed.
2. Maximise the total profit.

Return the maximum number of jobs and the maximum total profit.

## Approach: Greedy + Disjoint Set Union (DSU)

A simple greedy approach of checking every available time slot can result in TLE.

We optimise slot allocation using **Disjoint Set Union (DSU)**.

### Algorithm

1. Create pairs of `{profit, deadline}` for every job.
2. Find the maximum deadline.
3. Sort jobs in descending order of profit.
4. Initialise a parent array where each index represents an available time slot.
5. For every job:
   - Find the latest available slot at or before its deadline using `findParent()`.
   - If the returned slot is greater than `0`, schedule the job.
   - Add its profit to the total profit.
   - Mark the occupied slot as unavailable by connecting it to the previous available slot.
6. Return the number of scheduled jobs and total profit.

### DSU Intuition

`findParent(d)` finds the latest available time slot at or before deadline `d`.

When a slot is occupied:

```cpp
parent[slot] = findParent(slot - 1, parent);
```

This makes the occupied slot point to the previous available slot.

Path compression helps make future slot lookups efficient.

## Code

```cpp
class Solution {
public:
    int findParent(int x, vector<int>& parent) {
        if (parent[x] == x)
            return x;

        return parent[x] = findParent(parent[x], parent);
    }

    vector<int> jobSequencing(vector<int>& deadline, vector<int>& profit) {
        int n = deadline.size();

        vector<pair<int,int>> jobs;
        int maxDeadline = 0;

        for (int i = 0; i < n; i++) {
            jobs.push_back({profit[i], deadline[i]});
            maxDeadline = max(maxDeadline, deadline[i]);
        }

        sort(jobs.begin(), jobs.end(), greater<pair<int,int>>());

        vector<int> parent(maxDeadline + 1);

        for (int i = 0; i <= maxDeadline; i++)
            parent[i] = i;

        int count = 0, totalProfit = 0;

        for (auto &job : jobs) {
            int p = job.first;
            int d = job.second;

            int slot = findParent(min(d, maxDeadline), parent);

            if (slot > 0) {
                count++;
                totalProfit += p;

                parent[slot] = findParent(slot - 1, parent);
            }
        }

        return {count, totalProfit};
    }
};
```

## Complexity Analysis

Let:
- `N` = Number of jobs.
- `D` = Maximum deadline.

| Operation | Complexity |
|---|---|
| Creating job pairs | `O(N)` |
| Finding maximum deadline | `O(N)` |
| Sorting jobs | `O(N log N)` |
| DSU initialisation | `O(D)` |
| DSU operations | `O(N α(D))` |

**Overall Time Complexity:**

`O(N log N + D + N α(D))`

**Space Complexity:**

`O(N + D)` for the jobs array and parent array.

## Key Takeaways

- Greedy strategy: Prioritise jobs with higher profits.
- Schedule each job in the latest available slot before its deadline.
- DSU optimises finding available time slots.
- Path compression makes repeated parent lookups efficient.
- Avoid nested loops for slot allocation when deadlines are large.

## Important Concepts to Revise

- Greedy Algorithms
- Sorting with Custom Comparators
- Disjoint Set Union (DSU)
- Path Compression
- Job Scheduling and Time Slot Allocation