# Job Sequencing Problem

## Problem Statement

Given two arrays:
- `deadline[]`: Deadline of each job.
- `profit[]`: Profit earned by completing each job before or on its deadline.

Each job takes exactly one unit of time, and only one job can be performed at a time.

The objective is to maximise the number of jobs completed and the total profit.

---

## Approach 1: Greedy (Basic)

### Algorithm

1. Create pairs of `{profit, deadline}` for every job.
2. Find the maximum deadline.
3. Sort jobs in descending order of profit.
4. Create a slots array to track occupied time slots.
5. Iterate through the sorted jobs:
   - Start from the job's deadline and move backwards towards slot 1.
   - Find the latest available slot.
   - If a slot is available, schedule the job.
   - Increment the job count and add its profit.
6. Return the number of scheduled jobs and total profit.

### Code

```cpp
class Solution {
public:
    vector<int> jobSequencing(vector<int>& deadline, vector<int>& profit) {
        int n = deadline.size();

        vector<pair<int,int>> jobs;
        int maxDeadline = 0;

        for (int i = 0; i < n; i++) {
            jobs.push_back({profit[i], deadline[i]});
            maxDeadline = max(maxDeadline, deadline[i]);
        }

        sort(jobs.begin(), jobs.end(), greater<pair<int,int>>());

        vector<int> slots(maxDeadline + 1, -1);

        int count = 0, totalProfit = 0;

        for (auto &job : jobs) {
            int p = job.first;
            int d = job.second;

            for (int j = min(d, maxDeadline); j >= 1; j--) {
                if (slots[j] == -1) {
                    slots[j] = p;
                    count++;
                    totalProfit += p;
                    break;
                }
            }
        }

        return {count, totalProfit};
    }
};
```

### Complexity Analysis

- Sorting: `O(N log N)`
- Slot allocation: `O(N × D)`
- Space: `O(N + D)`

Where `N` is the number of jobs and `D` is the maximum deadline.

**Limitation:** The inner loop repeatedly checks occupied slots, which can cause TLE for large deadlines.

---

## Approach 2: Greedy + DSU (Optimised)

### Intuition

The basic greedy approach repeatedly searches backwards for an available slot.

Instead of checking every slot, we use **Disjoint Set Union (DSU)** to find the latest available slot efficiently.

`findParent(d)` returns the latest available slot at or before deadline `d`.

When a slot gets occupied, connect it to the previous available slot.

### Algorithm

1. Create pairs of `{profit, deadline}`.
2. Find the maximum deadline.
3. Sort jobs in descending order of profit.
4. Initialise the DSU parent array where every slot is initially its own parent.
5. For every job:
   - Find the latest available slot using `findParent(deadline)`.
   - If the returned slot is greater than 0:
     - Schedule the job.
     - Update the job count and total profit.
     - Mark the slot occupied by connecting it to the previous available slot.
6. Return the job count and total profit.

### Code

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

### Complexity Analysis

- Sorting: `O(N log N)`
- DSU initialisation: `O(D)`
- DSU operations: `O(N × α(D))`
- Space: `O(N + D)`

Overall Time Complexity:

`O(N log N + D + N × α(D))`

---

## Key Takeaways

| Basic Greedy | Greedy + DSU |
|---|---|
| Checks slots backwards using an inner loop | Finds slots using DSU |
| `O(N × D)` slot allocation | Approximately `O(N × α(D))` DSU operations |
| Simple to implement | More efficient |
| Can cause TLE | Optimised slot allocation |

### Important Concepts to Revise

- Greedy Algorithms
- Sorting by Profit
- Job Scheduling
- Disjoint Set Union
- Path Compression
- Time Slot Allocation