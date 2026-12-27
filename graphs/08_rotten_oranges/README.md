# LeetCode 994 – Rotting Oranges

## Problem Statement

You are given an `m x n` grid where each cell can have one of three values:

- `0` – Empty cell.
- `1` – Fresh orange.
- `2` – Rotten orange.

Every minute, any fresh orange that is 4-directionally adjacent to a rotten orange becomes rotten.

Return the minimum number of minutes that must pass until no cell has a fresh orange.

If this is impossible, return `-1`.

---

## Example

**Input:**

```cpp
grid = {
    {2, 1, 1},
    {1, 1, 0},
    {0, 1, 1}
};
```

**Output:**

```cpp
4
```

**Explanation:**

- Minute 0: Initial rotten orange.
- Minute 1: Adjacent fresh oranges become rotten.
- Minute 2: Rot spreads further.
- Minute 3: Rot spreads to the next orange.
- Minute 4: The final fresh orange becomes rotten.

All oranges are rotten after 4 minutes.

---

## 1. Interview Clarification Questions

Before solving, clarify:

1. Can the grid be empty?
2. Can there be no fresh oranges initially?
3. Can there be multiple rotten oranges initially?
4. Can some fresh oranges be unreachable by rotten oranges?
5. Are diagonal neighbours considered?

**Important:** Only four directions are considered: up, down, left and right.

---

## 2. Understanding the Problem

The important observation is that all initially rotten oranges spread rot simultaneously.

For example:

```text
2 1 1
1 1 0
0 1 1
```

We cannot start from one rotten orange, finish its entire DFS, and then move to another rotten orange.

Why?

Because all rotten oranges spread simultaneously, minute by minute.

Therefore, we need **Multi-Source BFS**.

### Why BFS?

BFS explores nodes level by level.

In this problem:

- Level 0 → Initially rotten oranges.
- Level 1 → Oranges that become rotten after 1 minute.
- Level 2 → Oranges that become rotten after 2 minutes.
- Level 3 → Oranges that become rotten after 3 minutes.

Each BFS level represents one minute.

---

## 3. Brute Force Approach

One possible approach is to repeatedly scan the entire grid.

For every minute:

1. Traverse the grid.
2. Find all rotten oranges.
3. Check their four neighbours.
4. Convert adjacent fresh oranges into rotten oranges.
5. Repeat until no more oranges can rot.

We must be careful not to let an orange that becomes rotten during the current minute spread rot until the next minute.

### Why is this inefficient?

Every minute requires another complete grid traversal.

In the worst case, rot may spread across O(N × M) levels, and each level scans O(N × M) cells.

**Time Complexity:** O((N × M)²)

**Space Complexity:** O(N × M) if a temporary grid is used to preserve simultaneous spreading.

We can do better using Multi-Source BFS.

---

## 4. Optimal Approach – Multi-Source BFS

### Intuition

Instead of repeatedly scanning the entire grid, put all initially rotten oranges into a queue.

Then process them level by level.

Each level represents one minute.

### Algorithm

1. Get the number of rows `n` and columns `m`.
2. Create a queue of pairs to store rotten orange coordinates.
3. Count the total number of fresh oranges.
4. Insert every initially rotten orange into the queue.
5. Define four direction arrays:
   - Up: `(-1, 0)`
   - Right: `(0, 1)`
   - Down: `(1, 0)`
   - Left: `(0, -1)`
6. While the queue is not empty and fresh oranges remain:
   - Store the current queue size in `level`.
   - Process exactly `level` oranges.
   - Check all four neighbours of each orange.
   - If a neighbour is fresh:
     - Mark it rotten.
     - Push it into the queue.
     - Decrement the fresh orange count.
   - After processing the entire level, increment minutes.
7. If fresh oranges remain, return `-1`.
8. Otherwise, return the number of minutes.

---

## 5. C++ Implementation

```cpp
class Solution {
public:
    int orangesRotting(vector<vector<int>>& grid) {

        if (grid.empty() || grid[0].empty()) {
            return 0;
        }

        int n = grid.size();
        int m = grid[0].size();

        queue<pair<int, int>> q;

        int minutes = 0;
        int fresh = 0;

        // Step 1: Find all initially rotten oranges
        // and count fresh oranges.
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < m; j++) {

                if (grid[i][j] == 2) {
                    q.push({i, j});
                }
                else if (grid[i][j] == 1) {
                    fresh++;
                }
            }
        }

        // Four possible directions
        vector<int> drow = {-1, 0, 1, 0};
        vector<int> dcol = {0, 1, 0, -1};

        // Step 2: Multi-source BFS
        while (!q.empty() && fresh > 0) {

            // Number of oranges rotten at the
            // beginning of the current minute.
            int level = q.size();

            for (int i = 0; i < level; i++) {

                auto [row, col] = q.front();
                q.pop();

                // Explore four directions
                for (int j = 0; j < 4; j++) {

                    int nextrow = row + drow[j];
                    int nextcol = col + dcol[j];

                    // Check boundaries and whether
                    // the neighbouring orange is fresh.
                    if (nextrow >= 0 && nextrow < n &&
                        nextcol >= 0 && nextcol < m &&
                        grid[nextrow][nextcol] == 1) {

                        // Make it rotten immediately
                        grid[nextrow][nextcol] = 2;

                        // Add it to the queue
                        q.push({nextrow, nextcol});

                        // Decrease fresh orange count
                        fresh--;
                    }
                }
            }

            // One complete BFS level = one minute
            minutes++;
        }

        // Some fresh oranges could not be reached
        if (fresh > 0) {
            return -1;
        }

        return minutes;
    }
};
```

---

## 6. Dry Run

Consider:

```cpp
grid = {
    {2, 1, 1},
    {1, 1, 0},
    {0, 1, 1}
};
```

Initially:

```cpp
q = {(0, 0)};
fresh = 6;
minutes = 0;
```

### Minute 1

Process `(0, 0)`.

Its fresh neighbours:

- `(0, 1)`
- `(1, 0)`

Both become rotten.

```text
2 2 1
2 1 0
0 1 1
```

Queue:

```cpp
q = {(0, 1), (1, 0)};
```

Fresh oranges remaining: 4.

### Minute 2

Process `(0, 1)` and `(1, 0)`.

Newly rotten oranges:

- `(0, 2)`
- `(1, 1)`

Grid:

```text
2 2 2
2 2 0
0 1 1
```

Fresh oranges remaining: 2.

### Minute 3

Process `(0, 2)` and `(1, 1)`.

Newly rotten orange:

- `(2, 1)`

Grid:

```text
2 2 2
2 2 0
0 2 1
```

Fresh oranges remaining: 1.

### Minute 4

Process `(2, 1)`.

Newly rotten orange:

- `(2, 2)`

Grid:

```text
2 2 2
2 2 0
0 2 2
```

Fresh oranges remaining: 0.

**Final Answer:**

```cpp
4
```

---

## 7. Understanding the Most Important Code

### A. Why do we insert all rotten oranges initially?

```cpp
if (grid[i][j] == 2) {
    q.push({i, j});
}
```

Because all rotten oranges spread simultaneously.

If we insert only one rotten orange, we won't correctly simulate simultaneous spreading.

This is called **Multi-Source BFS**.

### B. Why do we write `int level = q.size()`?

```cpp
int level = q.size();

for (int i = 0; i < level; i++) {
    // Process current level
}
```

This is the most important part of the solution.

Suppose:

```cpp
q = {(0, 1), (1, 0)};
```

Both oranges were rotten at the beginning of the current minute.

We must process both before moving to the next minute.

Newly rotten oranges are inserted into the queue, but they must not spread rot during the same minute.

By storing the queue size in `level`, we process only the oranges belonging to the current minute.

### C. Why mark an orange rotten immediately?

```cpp
grid[nextrow][nextcol] = 2;
q.push({nextrow, nextcol});
```

We mark the orange rotten before inserting it into the queue.

This acts as our visited mechanism.

Otherwise, two different rotten oranges could discover the same fresh orange and insert it multiple times.

### D. Why maintain a `fresh` counter?

```cpp
fresh--;
```

We need to know whether all fresh oranges have become rotten.

If `fresh > 0` after BFS finishes, some fresh oranges were unreachable.

Therefore, return `-1`.

### E. Why do we increment minutes after the inner loop?

```cpp
minutes++;
```

The inner loop processes every orange that was rotten at the beginning of the current minute.

Only after completing that entire level has one minute passed.

---

## 8. Complexity Analysis

Let:

- N = number of rows.
- M = number of columns.

### Time Complexity

**Initial traversal:**

We visit every grid cell once.

O(N × M)

**BFS traversal:**

Each orange enters the queue at most once.

For every orange, we check four directions.

Therefore:

O(4 × N × M) = O(N × M)

Combining both:

O(N × M) + O(N × M)

**Final Time Complexity: O(N × M)**

### Space Complexity

The queue can contain O(N × M) coordinates in the worst case.

We don't use a separate visited matrix because we modify the grid itself.

**Auxiliary Space Complexity: O(N × M)**

---

## 9. Common Mistakes

### Mistake 1: Using DFS

DFS explores one path deeply before exploring other paths.

But this problem requires simultaneous spreading, minute by minute.

Use Multi-Source BFS.

### Mistake 2: Forgetting to process level by level

If we don't store:

```cpp
int level = q.size();
```

we may process newly rotten oranges in the same minute.

That would produce an incorrect answer.

### Mistake 3: Marking an orange rotten too late

Mark it rotten when inserting it into the queue, not when removing it.

Otherwise, duplicate queue entries may occur.

### Mistake 4: Forgetting the empty/fresh cases

If there are no fresh oranges initially, the answer is `0`.

If fresh oranges remain after BFS, return `-1`.

### Mistake 5: Incrementing minutes unnecessarily

If there are no fresh oranges, the BFS loop should not execute.

Our condition:

```cpp
while (!q.empty() && fresh > 0)
```

handles this correctly.

---

## 10. Interview Questions and Answers

**Q1. Why is this called Multi-Source BFS?**

Because we insert all initially rotten oranges into the queue as starting points, instead of starting BFS from only one cell.

**Q2. Why not use DFS?**

We need to simulate simultaneous spreading in minimum time. BFS naturally explores all oranges at the same distance/level before moving to the next level.

**Q3. Why does each level represent one minute?**

All oranges rotten at the beginning of a minute spread to their fresh neighbours during that minute. Newly rotten oranges spread only in the following minute.

**Q4. Why do we need a fresh counter?**

It helps us determine whether all fresh oranges have become rotten without traversing the entire grid again.

**Q5. What if there are no rotten oranges initially?**

If fresh oranges exist, the queue is empty and BFS cannot start. We return `-1`.

If there are no fresh oranges either, we return `0`.

**Q6. What if all oranges are initially rotten?**

The `fresh` count is zero, so the BFS loop is skipped and we return `0`.

**Q7. Can we solve this without a visited matrix?**

Yes. We modify the original grid by changing fresh oranges from `1` to `2`. This prevents revisiting them.

**Q8. Why is the time complexity O(N × M), even though BFS is inside a while loop?**

Because every cell is processed at most once. Each orange checks only four neighbours. The combined work across all BFS levels is O(N × M), not O(N × M) per level.

---

## 11. How to Explain This in an Interview

"I would solve this problem using Multi-Source BFS.

First, I traverse the grid and insert all initially rotten oranges into a queue. At the same time, I count the number of fresh oranges.

Then I perform BFS level by level. Each level represents one minute. For every rotten orange, I check its four adjacent cells. If a neighbouring cell contains a fresh orange, I mark it rotten, insert its coordinates into the queue and decrement the fresh counter.

I process exactly the queue size captured at the beginning of each level so that newly rotten oranges spread only in the next minute.

Finally, if fresh oranges remain, I return -1. Otherwise, I return the total number of minutes.

The time complexity is O(N × M), because every cell is processed at most once. The auxiliary space complexity is O(N × M) for the queue."

---

## 12. What I Learned ⭐

- Multi-Source BFS starts from multiple source nodes simultaneously.
- BFS level-order traversal can represent time-based processes.
- Each BFS level can represent one unit of time.
- Capturing `q.size()` before processing a level is essential.
- Marking nodes when pushing them into the queue prevents duplicate visits.
- We can use the original grid as the visited structure.
- A counter can help determine whether all target cells have been processed.
- BFS is useful for minimum-time and minimum-distance problems in unweighted grids.

---

## 13. Related Problems to Practise

| Problem | Concept |
|---|---|
| Number of Islands | DFS / BFS |
| Flood Fill | DFS / BFS |
| Number of Enclaves | Boundary DFS / BFS |
| 01 Matrix | Multi-Source BFS |
| As Far from Land as Possible | Multi-Source BFS |
| Walls and Gates | Multi-Source BFS |
| Shortest Path in Binary Matrix | BFS shortest path |

---

## 14. Quick Revision

**Problem:** Find minimum minutes required to rot all fresh oranges.

**Approach:** Multi-Source BFS.

**Starting points:** All initially rotten oranges.

**Queue:** Stores coordinates `(row, col)`.

**Directions:** Up, right, down, left.

**Each BFS level:** One minute.

**Visited mechanism:** Change `1` to `2`.

**Unreachable fresh oranges:** Return `-1`.

**Time Complexity:** O(N × M).

**Space Complexity:** O(N × M).

**Most important line:**

```cpp
int level = q.size();
```

It ensures that all oranges spreading during one minute are processed together.