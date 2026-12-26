# LeetCode 1020 – Number of Enclaves

**Topic:** Graphs | DFS | BFS | Grid Traversal

**Difficulty:** Medium

**Problem Link:** https://leetcode.com/problems/number-of-enclaves/

---

# 1. Problem Statement

You are given an `m x n` binary matrix `grid`, where:

- `0` represents water.
- `1` represents land.

A move consists of walking from one land cell to another land cell that shares a common side.

An enclave is a land cell from which you cannot walk off the boundary of the grid.

Return the number of land cells in all enclaves.

**Important:** We need to count the number of land cells that cannot reach the boundary, not the number of enclosed regions.

## Example 1

**Input:**

```cpp
grid = {
    {0, 0, 0, 0},
    {1, 0, 1, 0},
    {0, 1, 1, 0},
    {0, 0, 0, 0}
};
```

**Output:**

```cpp
3
```

**Explanation:**

The three connected land cells in the middle cannot reach the boundary.

Therefore, the answer is `3`.

## Example 2

**Input:**

```cpp
grid = {
    {0, 1, 1, 0},
    {0, 0, 1, 0},
    {0, 0, 1, 0},
    {0, 0, 0, 0}
};
```

**Output:**

```cpp
0
```

**Explanation:**

All land cells are connected to the boundary through a path of adjacent land cells.

Therefore, there are no enclaves.

---

# 2. Interview Approach – Understand Before Coding

Before writing code, clarify the problem.

## Questions to ask

1. Are diagonal movements allowed?

   No. Only four-directional movements are allowed.

2. Should we count the number of enclosed regions or the number of land cells?

   We must count the total number of enclosed land cells.

3. Can a boundary land cell be an enclave?

   No. It can directly walk off the grid.

4. What about an interior land cell connected to a boundary land cell?

   It is not an enclave because it can eventually reach the boundary.

5. Can we modify the original grid?

   Yes. We can use in-place modification to track visited cells.

## Restating the problem

"We are given a binary grid containing land and water. We need to count all land cells that cannot reach the boundary by moving through horizontally or vertically adjacent land cells."

## Key observation

Instead of finding enclosed land cells directly, we can reverse the problem.

**Find all land cells connected to the boundary and eliminate them.**

After removing them, every remaining land cell is an enclave.

---

# 3. Understanding the Graph Concept

This is a connected-component problem on a 2D grid.

Each cell can be considered a vertex.

An edge exists between two cells if they are adjacent horizontally or vertically.

For a cell `(i, j)`, its four neighbours are:

```text
             (i-1, j)
                 UP

(i, j-1) LEFT  (i,j)  RIGHT (i, j+1)

                 DOWN
             (i+1, j)
```

The four directions are:

| Direction | Row change | Column change |
|---|---:|---:|
| Right | 0 | +1 |
| Down | +1 | 0 |
| Left | 0 | -1 |
| Up | -1 | 0 |

We use DFS or BFS to explore connected land cells.

---

# 4. Approach 1 – Brute Force

## Intuition

A straightforward approach would be to consider each land cell and check whether it can reach the boundary.

For every land cell:

1. Start DFS from that cell.
2. Check whether any reachable land cell touches the boundary.
3. If the boundary is reachable, the starting cell is not an enclave.
4. Otherwise, it belongs to an enclave.

However, doing a separate DFS from every land cell can repeatedly explore the same connected components.

This can lead to O((N × M)²) time complexity in the worst case.

## Why is this inefficient?

Consider a large connected region containing many land cells.

Starting DFS independently from each land cell repeatedly explores the same region.

We can avoid this repeated work by starting DFS only from boundary land cells.

**Interview observation:** Rather than checking every land cell individually, reverse the traversal and identify all cells that can escape.

---

# 5. Approach 2 – Optimal DFS Using Boundary Traversal

<badge color="success">Recommended solution</badge>

## Intuition

An enclave is a land cell that cannot reach the boundary.

Instead of searching for enclaves directly, we find all land cells that can reach the boundary.

These cells are not enclaves.

Therefore:

1. Start DFS from every boundary cell.
2. If a boundary cell contains `1`, perform DFS.
3. Mark every connected land cell as `0`.
4. After processing all boundaries, count the remaining `1`s.

The remaining land cells cannot reach the boundary.

Therefore, they are enclaves.

## Algorithm

### Step 1: Traverse the left and right boundaries

For every row:

```cpp
for (int i = 0; i < n; i++) {
    dfs(i, 0, grid);
    dfs(i, m - 1, grid);
}
```

This checks the first and last columns.

### Step 2: Traverse the top and bottom boundaries

For every column:

```cpp
for (int j = 0; j < m; j++) {
    dfs(0, j, grid);
    dfs(n - 1, j, grid);
}
```

This checks the first and last rows.

### Step 3: Remove boundary-connected land

Inside DFS:

- Check whether the coordinates are valid.
- Check whether the current cell contains land (`1`).
- Change the current cell to water (`0`).
- Explore all four directions.

### Step 4: Count remaining land cells

Traverse the complete grid and count all cells that still contain `1`.

These are the enclaves.

---

## C++ Implementation

```cpp
class Solution {
public:
    void dfs(int i, int j, vector<vector<int>>& grid) {

        // Base conditions
        if (i < 0 || i >= grid.size() ||
            j < 0 || j >= grid[0].size() ||
            grid[i][j] != 1) {

            return;
        }

        // Mark visited by converting land into water
        grid[i][j] = 0;

        // Explore all four directions
        dfs(i, j + 1, grid); // Right
        dfs(i + 1, j, grid); // Down
        dfs(i, j - 1, grid); // Left
        dfs(i - 1, j, grid); // Up
    }

    int numEnclaves(vector<vector<int>>& grid) {

        if (grid.empty() || grid[0].empty()) {
            return 0;
        }

        int n = grid.size();
        int m = grid[0].size();

        // Traverse left and right boundaries
        for (int i = 0; i < n; i++) {
            dfs(i, 0, grid);
            dfs(i, m - 1, grid);
        }

        // Traverse top and bottom boundaries
        for (int j = 0; j < m; j++) {
            dfs(0, j, grid);
            dfs(n - 1, j, grid);
        }

        // Count remaining land cells
        int count = 0;

        for (int i = 0; i < n; i++) {
            for (int j = 0; j < m; j++) {

                if (grid[i][j] == 1) {
                    count++;
                }
            }
        }

        return count;
    }
};
```

---

# 6. Dry Run

Consider:

```cpp
grid = {
    {0, 0, 0, 0},
    {1, 0, 1, 0},
    {0, 1, 1, 0},
    {0, 0, 0, 0}
};
```

Initial grid:

```text
0 0 0 0
1 0 1 0
0 1 1 0
0 0 0 0
```

## Step 1: Traverse boundary cells

We check:

- First column.
- Last column.
- First row.
- Last row.

The boundary cell `(1,0)` contains `1`.

Therefore, we start DFS from `(1,0)`.

## Step 2: Perform DFS

The DFS explores all four directions.

However, all its neighbours are either water or outside the grid.

So `(1,0)` is converted to `0`.

Updated grid:

```text
0 0 0 0
0 0 1 0
0 1 1 0
0 0 0 0
```

The other land cells are not connected to any boundary land cell.

Therefore, they remain unchanged.

## Step 3: Count remaining land cells

We traverse the entire grid.

Remaining land cells:

```text
0 0 0 0
0 0 1 0
0 1 1 0
0 0 0 0
```

Total remaining land cells:

```text
3
```

**Output:**

```cpp
3
```

These three cells are enclaves.

---

# 7. Understanding Why Boundary DFS Works

Consider two types of land regions.

## Case 1: Boundary-connected land

```text
0 0 0 0 0
1 1 0 0 0
0 1 1 0 0
0 0 0 0 0
```

The land region touches the boundary.

A person can walk from the land region to the boundary.

Therefore, all connected land cells are not enclaves.

DFS removes them.

## Case 2: Completely enclosed land

```text
0 0 0 0 0
0 1 1 0 0
0 1 1 0 0
0 0 0 0 0
```

The land region does not touch the boundary and cannot reach any boundary land cell.

Therefore, DFS from the boundaries cannot reach it.

All four land cells remain.

These four cells are enclaves.

**Key observation:**

If a land cell can reach the boundary through adjacent land cells, it is not an enclave.

---

# 8. Approach 3 – BFS Using a Queue

## Intuition

We can solve the same problem using BFS instead of recursive DFS.

The idea remains exactly the same:

1. Insert all boundary land cells into a queue.
2. Mark them as visited by converting `1` to `0`.
3. Process the queue.
4. Explore all four neighbouring cells.
5. If a neighbour contains `1`, convert it to `0` and push it into the queue.
6. After BFS completes, count the remaining land cells.

## C++ Implementation

```cpp
class Solution {
public:
    int numEnclaves(vector<vector<int>>& grid) {

        if (grid.empty() || grid[0].empty()) {
            return 0;
        }

        int n = grid.size();
        int m = grid[0].size();

        queue<pair<int, int>> q;

        // Insert boundary land cells
        for (int i = 0; i < n; i++) {

            if (grid[i][0] == 1) {
                q.push({i, 0});
                grid[i][0] = 0;
            }

            if (grid[i][m - 1] == 1) {
                q.push({i, m - 1});
                grid[i][m - 1] = 0;
            }
        }

        for (int j = 0; j < m; j++) {

            if (grid[0][j] == 1) {
                q.push({0, j});
                grid[0][j] = 0;
            }

            if (grid[n - 1][j] == 1) {
                q.push({n - 1, j});
                grid[n - 1][j] = 0;
            }
        }

        int dr[] = {-1, 1, 0, 0};
        int dc[] = {0, 0, -1, 1};

        // BFS
        while (!q.empty()) {

            auto [row, col] = q.front();
            q.pop();

            for (int k = 0; k < 4; k++) {

                int nr = row + dr[k];
                int nc = col + dc[k];

                if (nr >= 0 && nr < n &&
                    nc >= 0 && nc < m &&
                    grid[nr][nc] == 1) {

                    grid[nr][nc] = 0;

                    q.push({nr, nc});
                }
            }
        }

        // Count remaining land cells
        int count = 0;

        for (int i = 0; i < n; i++) {
            for (int j = 0; j < m; j++) {

                if (grid[i][j] == 1) {
                    count++;
                }
            }
        }

        return count;
    }
};
```

**Important:** We mark a cell as visited when inserting it into the queue, not when removing it. This prevents duplicate insertions.

---

# 9. Complexity Analysis

Let:

- `N` = number of rows.
- `M` = number of columns.

| Approach | Time Complexity | Auxiliary Space |
|---|---|---|
| Repeated DFS from every land cell | O((N × M)²) worst case | O(N × M) |
| Boundary DFS | O(N × M) | O(N × M) worst case |
| Boundary BFS | O(N × M) | O(N × M) worst case |

### Why is optimal DFS O(N × M)?

Every cell is visited at most once because we change visited land cells from `1` to `0`.

For each visited cell, we check four directions.

Therefore:

\[
T(N,M)=O(N\times M)
\]

### Why is auxiliary space O(N × M)?

The grid itself is modified, so no separate visited matrix is needed.

However, recursive DFS can have up to O(N × M) recursive calls in the worst case.

BFS can also store up to O(N × M) cells in its queue.

---

# 10. Common Mistakes

### Mistake 1: Starting DFS from every land cell

This can repeatedly explore the same connected component.

Instead, start DFS only from boundary land cells.

### Mistake 2: Counting boundary-connected land cells

Boundary-connected land cells are not enclaves.

They must be removed before counting.

### Mistake 3: Counting connected components instead of land cells

The question asks for the total number of enclave cells.

For example:

```text
0 0 0 0
0 1 1 0
0 1 1 0
0 0 0 0
```

There is one connected enclave region, but the answer is `4`, not `1`.

### Mistake 4: Forgetting to mark visited cells

If you do not mark a cell as visited, DFS may repeatedly visit the same cells.

Correct:

```cpp
grid[i][j] = 0;
```

Do this before exploring neighbours.

### Mistake 5: Forgetting corners or boundaries

Make sure you process all four boundaries:

- First row.
- Last row.
- First column.
- Last column.

Processing corners more than once is harmless because already visited land cells have been changed to `0`.

### Mistake 6: Using diagonal movement

Only four directions are allowed.

Do not explore diagonal neighbours.

---

# 11. Important Interview Questions

### Q1. Why do we start DFS from boundary cells?

Because every land cell connected to a boundary land cell can reach the boundary. Such cells cannot be enclaves.

### Q2. Why do we count the remaining land cells?

After removing all boundary-connected land, every remaining land cell is unable to reach the boundary.

Therefore, every remaining `1` is an enclave.

### Q3. Why don't we need a visited matrix?

We modify the grid itself.

When a land cell is visited, we change it from `1` to `0`. This prevents revisiting it.

### Q4. What is the difference between the number of enclaves and the number of enclave regions?

The number of enclaves counts individual land cells.

The number of enclave regions counts connected groups of land cells.

This problem asks for the number of land cells.

### Q5. Can we use BFS instead of DFS?

Yes. Both explore the same connected components and have the same asymptotic time and auxiliary space complexity.

### Q6. Why is the time complexity O(N × M)?

Every cell can be visited at most once, and each visited cell checks four directions.

### Q7. What happens if the grid contains no land?

The DFS calls do nothing, and the final count is `0`.

### Q8. What happens if every land cell is connected to the boundary?

All land cells are removed, so the answer is `0`.

### Q9. Can we solve this problem without modifying the original grid?

Yes. We can use a separate visited matrix to mark boundary-connected land cells and count land cells that remain unvisited.

---

# 12. Related Problems – Important Pattern

These problems use a similar boundary traversal or connected-component idea.

| Problem | Core idea |
|---|---|
| Number of Islands | Count connected land components |
| Flood Fill | Recolour a connected region |
| Number of Enclaves | Remove boundary-connected land and count remaining land |
| Surrounded Regions | Remove boundary-connected `O`, then flip remaining `O` |
| Max Area of Island | Find the largest connected land component |
| Number of Closed Islands | Count land regions completely surrounded by water |

## Number of Enclaves vs Surrounded Regions

These two problems are particularly important to compare.

**Number of Enclaves:**

1. Remove boundary-connected land.
2. Count the remaining land cells.

**Surrounded Regions:**

1. Identify boundary-connected `O` cells.
2. Temporarily preserve them.
3. Flip all remaining `O` cells to `X`.
4. Restore the preserved boundary-connected cells to `O`.

The underlying traversal pattern is almost identical.

---

# 13. How to Explain This in an Interview

### Step 1 – Identify the problem

"We need to count land cells that cannot reach the boundary."

### Step 2 – Explain the observation

"Instead of finding enclosed cells individually, I can identify all land cells that are connected to the boundary."

### Step 3 – Explain the algorithm

"I will start DFS from every boundary cell. Whenever I encounter land, I mark it as water and recursively explore all four directions."

### Step 4 – Explain the final count

"After processing all boundaries, the remaining land cells cannot reach the boundary. Therefore, I count all remaining cells containing `1`."

### Step 5 – Explain complexity

"Every cell is visited at most once, and each visited cell checks four directions. Hence, the time complexity is O(N × M). The recursive DFS stack takes O(N × M) space in the worst case."

### Step 6 – Conclude

"This approach avoids repeated DFS calls from every land cell and solves the problem in linear time with respect to the grid size."

---

# 14. Key Takeaways

1. Number of Enclaves is a connected-component problem.
2. An enclave is a land cell that cannot reach the grid boundary.
3. Start DFS/BFS from all four boundaries.
4. Remove all boundary-connected land cells.
5. Count the remaining land cells.
6. In-place modification can replace a separate visited matrix.
7. Every cell is visited at most once.
8. Time complexity is O(N × M).
9. Recursive DFS and BFS both use O(N × M) worst-case auxiliary space.
10. This boundary traversal pattern is also useful for Surrounded Regions and Closed Islands.

---

# 15. Practice Checklist

- [ ] Implement recursive DFS.
- [ ] Implement BFS using a queue.
- [ ] Understand why boundary traversal works.
- [ ] Explain why we count cells instead of components.
- [ ] Solve Number of Islands.
- [ ] Solve Flood Fill.
- [ ] Solve Surrounded Regions.
- [ ] Solve Max Area of Island.
- [ ] Solve Number of Closed Islands.

---

# 16. Final Revision – 30 Seconds

**Problem:** Count land cells that cannot reach the boundary.

**Observation:** Boundary-connected land cells are not enclaves.

**Algorithm:**

1. Start DFS from all boundary cells.
2. Remove every connected land cell by changing `1` to `0`.
3. Count all remaining `1`s.

**Complexity:**

- Time: O(N × M)
- Auxiliary space: O(N × M) worst case

**One-line intuition:**

Instead of searching for enclosed land directly, eliminate all land connected to the boundary; whatever remains is an enclave.