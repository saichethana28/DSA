# LeetCode 200 – Number of Islands

**Topic:** Graphs | DFS | BFS | Connected Components | Grid Traversal

**Difficulty:** Medium

**Problem Link:** https://leetcode.com/problems/number-of-islands/

---

# 1. Problem Statement

Given an `m x n` 2D binary grid consisting of:

- `'1'` represents land.
- `'0'` represents water.

An island is formed by connecting adjacent land cells horizontally or vertically.

An island is surrounded by water and is formed by connecting adjacent land cells in four directions:

1. Up
2. Down
3. Left
4. Right

Return the number of islands.

**Important:** Diagonal connections do not count.

## Example 1

**Input:**

```cpp
grid = {
    {'1','1','1','1','0'},
    {'1','1','0','1','0'},
    {'1','1','0','0','0'},
    {'0','0','0','0','0'}
};
```

**Output:**

```text
1
```

**Explanation:**

All the land cells are connected, forming one island.

## Example 2

**Input:**

```cpp
grid = {
    {'1','1','0','0','0'},
    {'1','1','0','0','0'},
    {'0','0','1','0','0'},
    {'0','0','0','1','1'}
};
```

**Output:**

```text
3
```

**Explanation:**

There are three separate groups of connected land cells.

---

# 2. Interview Approach – Understand Before Coding

Before writing code, clarify the problem.

## Questions to ask

1. Are diagonal connections allowed?

   No. Only horizontal and vertical connections are considered.

2. Can the grid contain only water?

   Yes. In that case, the answer is `0`.

3. Can the grid contain only land?

   Yes. If all land cells are connected, the answer is `1`.

4. Can the grid be empty?

   The given constraints may guarantee a non-empty grid, but we can handle an empty grid defensively.

5. Should we modify the original grid?

   We can ask whether modifying the input is allowed. If not, we can maintain a separate visited matrix.

## Restating the problem

"We are given a 2D grid where land cells are represented by 1 and water cells by 0. We need to find the number of connected groups of land cells, considering only four-directional movement."

## Key observation

This is a **connected components problem on a grid**.

We can use DFS or BFS to explore every connected group of land cells.

---

# 3. Understanding Grid Traversal

Consider:

```text
1 1 0
0 1 0
1 0 1
```

For any cell `(i, j)`, its four possible neighbours are:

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
| Up | -1 | 0 |
| Left | 0 | -1 |

In code:

```cpp
dfs(i, j + 1, grid, visited); // Right
dfs(i + 1, j, grid, visited); // Down
dfs(i - 1, j, grid, visited); // Up
dfs(i, j - 1, grid, visited); // Left
```

---

# 4. Approach 1 – Brute Force

### Intuition

A straightforward approach would be to identify every land cell and check which other land cells are reachable from it.

However, checking connectivity independently for every land cell would repeatedly explore the same regions.

This leads to unnecessary repeated work.

Instead, we can use DFS or BFS to explore an entire island once and mark all its cells as visited.

**Interview note:** We do not need to enumerate all possible paths. A single DFS traversal can identify one complete island.

---

# 5. Approach 2 – Optimal DFS Using a Visited Matrix

<badge color="success">Recommended learning approach</badge>

## Intuition

We scan the entire grid.

Whenever we encounter an unvisited land cell:

1. We have discovered a new island.
2. Increment the island count.
3. Start DFS from that cell.
4. Visit all connected land cells.
5. Mark them as visited so they are not counted again.

When DFS finishes, the entire island has been explored.

We continue scanning the remaining grid.

## Algorithm

1. Get the number of rows `n` and columns `m`.
2. Create an `n x m` visited matrix initialized to zero.
3. Initialise `count = 0`.
4. Iterate through every cell `(i, j)`.
5. If:
   - `grid[i][j] == '1'`
   - `visited[i][j] == 0`

   Then:
   - Increment `count`.
   - Call DFS on `(i, j)`.
6. Inside DFS:
   - Check whether the current cell is out of bounds.
   - Check whether it is water.
   - Check whether it is already visited.
   - Mark it as visited.
   - Explore all four directions.
7. Return the island count.

## C++ Implementation

```cpp
class Solution {
public:
    void dfs(int i, int j, vector<vector<char>>& grid,
             vector<vector<int>>& visited) {

        // Base conditions
        if (i < 0 || i >= grid.size() ||
            j < 0 || j >= grid[0].size() ||
            grid[i][j] == '0' ||
            visited[i][j] == 1) {

            return;
        }

        // Mark current cell as visited
        visited[i][j] = 1;

        // Explore all four directions
        dfs(i, j + 1, grid, visited); // Right
        dfs(i + 1, j, grid, visited); // Down
        dfs(i - 1, j, grid, visited); // Up
        dfs(i, j - 1, grid, visited); // Left
    }

    int numIslands(vector<vector<char>>& grid) {

        if (grid.empty() || grid[0].empty()) {
            return 0;
        }

        int n = grid.size();
        int m = grid[0].size();

        vector<vector<int>> visited(n, vector<int>(m, 0));

        int count = 0;

        for (int i = 0; i < n; i++) {

            for (int j = 0; j < m; j++) {

                if (grid[i][j] == '1' && !visited[i][j]) {

                    count++;

                    dfs(i, j, grid, visited);
                }
            }
        }

        return count;
    }
};
```

## Dry Run

Consider:

```cpp
grid = {
    {'1','1','0','0','0'},
    {'1','1','0','0','0'},
    {'0','0','1','0','0'},
    {'0','0','0','1','1'}
};
```

Grid representation:

```text
1 1 0 0 0
1 1 0 0 0
0 0 1 0 0
0 0 0 1 1
```

Initial state:

```text
count = 0

visited =
0 0 0 0 0
0 0 0 0 0
0 0 0 0 0
0 0 0 0 0
```

### Step 1: Encounter cell (0,0)

It is land and unvisited.

Therefore:

```text
count = 1
```

Call:

```cpp
dfs(0, 0, grid, visited);
```

DFS explores:

```text
(0,0) -> (0,1)
   |
 (1,0) -> (1,1)
```

All four connected land cells are marked visited.

Visited matrix:

```text
1 1 0 0 0
1 1 0 0 0
0 0 0 0 0
0 0 0 0 0
```

### Step 2: Continue scanning

Cells `(0,1)`, `(1,0)` and `(1,1)` are already visited.

Skip them.

### Step 3: Encounter cell (2,2)

It is land and unvisited.

Therefore:

```text
count = 2
```

Call:

```cpp
dfs(2, 2, grid, visited);
```

It has no horizontally or vertically connected land neighbours.

Visited matrix:

```text
1 1 0 0 0
1 1 0 0 0
0 0 1 0 0
0 0 0 0 0
```

### Step 4: Encounter cell (3,3)

It is land and unvisited.

Therefore:

```text
count = 3
```

DFS explores:

```text
(3,3) -- (3,4)
```

Both cells are marked visited.

Final visited matrix:

```text
1 1 0 0 0
1 1 0 0 0
0 0 1 0 0
0 0 0 1 1
```

All land cells have been visited.

**Final Answer:**

```text
3
```

## Complexity Analysis

Let:

- `N` = number of rows.
- `M` = number of columns.

| Operation | Complexity |
|---|---|
| Create visited matrix | O(N × M) |
| Scan the grid | O(N × M) |
| DFS traversal | O(N × M) |
| Total time | **O(N × M)** |
| Visited matrix | O(N × M) |
| Recursive call stack | O(N × M) worst case |
| Total auxiliary space | **O(N × M)** |

### Why is the time complexity O(N × M)?

- Every cell is checked during the outer grid traversal.
- Every land cell is visited at most once by DFS.
- Each DFS call checks four directions, which is constant work.

Therefore:

\[
O(N \times M)
\]

---

# 6. Approach 3 – DFS by Modifying the Original Grid

### Intuition

In the previous approach, we maintained a separate visited matrix.

But do we really need it?

No.

We can directly modify the grid to mark visited land cells.

Whenever we visit a land cell, change it from `'1'` to `'0'`.

This ensures that the same cell will not be visited again.

### Algorithm

1. Iterate through every grid cell.
2. If the current cell contains `'1'`:
   - Increment the island count.
   - Start DFS.
3. Inside DFS:
   - Check boundaries.
   - Return if the cell contains water.
   - Change the current cell to `'0'`.
   - Explore all four directions.
4. Return the island count.

### C++ Implementation

```cpp
class Solution {
public:
    void dfs(int i, int j, vector<vector<char>>& grid) {

        if (i < 0 || i >= grid.size() ||
            j < 0 || j >= grid[0].size() ||
            grid[i][j] == '0') {

            return;
        }

        // Mark visited by converting land into water
        grid[i][j] = '0';

        dfs(i, j + 1, grid); // Right
        dfs(i + 1, j, grid); // Down
        dfs(i - 1, j, grid); // Up
        dfs(i, j - 1, grid); // Left
    }

    int numIslands(vector<vector<char>>& grid) {

        if (grid.empty() || grid[0].empty()) {
            return 0;
        }

        int n = grid.size();
        int m = grid[0].size();

        int count = 0;

        for (int i = 0; i < n; i++) {

            for (int j = 0; j < m; j++) {

                if (grid[i][j] == '1') {

                    count++;

                    dfs(i, j, grid);
                }
            }
        }

        return count;
    }
};
```

### Complexity Analysis

| Complexity | Value |
|---|---|
| Time | O(N × M) |
| Auxiliary space | O(N × M) worst case |

**Important:** Although we removed the visited matrix, recursive DFS still uses call-stack memory.

The grid is modified, so the original input is not preserved.

---

# 7. Approach 4 – BFS Using a Queue

### Intuition

We can solve the same problem using BFS.

Instead of recursively exploring neighbouring land cells, BFS uses a queue to explore them level by level.

Whenever we discover an unvisited land cell:

1. Increment the island count.
2. Push the cell into the queue.
3. Mark it visited.
4. Process all connected land cells using BFS.

### C++ Implementation

```cpp
class Solution {
public:
    int numIslands(vector<vector<char>>& grid) {

        if (grid.empty() || grid[0].empty()) {
            return 0;
        }

        int n = grid.size();
        int m = grid[0].size();

        vector<vector<int>> visited(n, vector<int>(m, 0));

        int count = 0;

        int dr[] = {-1, 1, 0, 0};
        int dc[] = {0, 0, -1, 1};

        for (int i = 0; i < n; i++) {

            for (int j = 0; j < m; j++) {

                if (grid[i][j] == '1' && !visited[i][j]) {

                    count++;

                    queue<pair<int, int>> q;

                    q.push({i, j});
                    visited[i][j] = 1;

                    while (!q.empty()) {

                        auto [row, col] = q.front();
                        q.pop();

                        for (int k = 0; k < 4; k++) {

                            int nr = row + dr[k];
                            int nc = col + dc[k];

                            if (nr >= 0 && nr < n &&
                                nc >= 0 && nc < m &&
                                grid[nr][nc] == '1' &&
                                !visited[nr][nc]) {

                                visited[nr][nc] = 1;
                                q.push({nr, nc});
                            }
                        }
                    }
                }
            }
        }

        return count;
    }
};
```

### Complexity Analysis

- Time: O(N × M)
- Auxiliary space: O(N × M)

The visited matrix and queue together can require O(N × M) space in the worst case.

---

# 8. Approach Comparison

| Parameter | DFS + Visited | DFS + Grid Modification | BFS + Visited |
|---|---|---|---|
| Traversal | Recursive DFS | Recursive DFS | Queue |
| Visited tracking | Separate matrix | Change `'1'` to `'0'` | Separate matrix |
| Time | O(N × M) | O(N × M) | O(N × M) |
| Auxiliary space | O(N × M) | O(N × M) | O(N × M) |
| Modifies input | No | Yes | No |
| Main advantage | Preserves input | No visited matrix | Avoids recursion |
| Main disadvantage | Extra matrix | Changes input | Extra matrix |

**Recommended:** Learn the visited-matrix DFS first. Then practise the in-place DFS and BFS versions.

---

# 9. Common Mistakes

### Mistake 1: Forgetting boundary conditions

Incorrect:

```cpp
if (i < 0 || i > grid.size())
```

Correct:

```cpp
if (i < 0 || i >= grid.size())
```

Valid indices range from `0` to `size() - 1`.

### Mistake 2: Exploring only two directions

Incorrect:

```cpp
dfs(i + 1, j, grid, visited);
dfs(i, j + 1, grid, visited);
```

Correct: Explore all four directions.

```cpp
dfs(i, j + 1, grid, visited);
dfs(i + 1, j, grid, visited);
dfs(i - 1, j, grid, visited);
dfs(i, j - 1, grid, visited);
```

### Mistake 3: Forgetting to mark cells as visited

Without marking visited cells, DFS can repeatedly visit the same cells and get stuck in cycles.

### Mistake 4: Incrementing count for every land cell

Incorrect:

```cpp
if (grid[i][j] == '1') {
    count++;
}
```

This counts land cells, not islands.

Correct:

```cpp
if (grid[i][j] == '1' && !visited[i][j]) {
    count++;
    dfs(i, j, grid, visited);
}
```

### Mistake 5: Confusing character and integer values

The grid contains characters:

```cpp
grid[i][j] == '1'
grid[i][j] == '0'
```

Not:

```cpp
grid[i][j] == 1
grid[i][j] == 0
```

### Mistake 6: Assuming diagonal connections count

For this problem, diagonal connections are not allowed.

For example:

```text
1 0
0 1
```

The answer is `2`, not `1`.

---

# 10. Important Interview Questions

### Q1. Why is this a graph problem?

Each land cell can be considered a vertex. An edge exists between two land cells if they are adjacent horizontally or vertically.

Therefore, finding islands is equivalent to finding connected components in a graph.

### Q2. Why do we use DFS?

DFS explores all connected land cells starting from one cell. Once DFS finishes, we have visited the entire island.

### Q3. Why do we increment the count before calling DFS?

When we encounter an unvisited land cell, we have discovered a new island. DFS then visits all other cells belonging to that island.

### Q4. Why do we need a visited matrix?

To ensure that the same land cell is not explored repeatedly.

### Q5. Can we solve this without a visited matrix?

Yes. We can modify the original grid by changing visited land cells from `'1'` to `'0'`.

### Q6. What is the difference between Number of Provinces and Number of Islands?

| Number of Provinces | Number of Islands |
|---|---|
| Graph represented using adjacency matrix | Graph represented using a 2D grid |
| Vertex represents a city | Vertex represents a land cell |
| Iterate through all possible neighbours | Explore four directions |
| 1D visited array | 2D visited array |
| O(N²) time | O(N × M) time |

Both problems use the same fundamental concept: connected components.

### Q7. Can BFS solve this problem?

Yes. BFS uses a queue to explore all connected land cells level by level.

### Q8. What if the grid contains only water?

The answer is `0`.

### Q9. What if the entire grid is land?

All cells are connected, so the answer is `1`.

### Q10. What happens if diagonal movement is allowed?

The problem changes. We would need to explore eight directions instead of four.

### Q11. Can recursive DFS cause stack overflow?

Yes. If a large island contains many connected cells, recursive DFS may create a deep call stack. Iterative DFS or BFS can avoid recursive call-stack limitations.

---

# 11. Edge Cases

| Scenario | Example | Expected Answer |
|---|---|---:|
| Single land cell | `[['1']]` | 1 |
| Single water cell | `[['0']]` | 0 |
| Entire grid is land | `[['1','1'],['1','1']]` | 1 |
| Entire grid is water | `[['0','0'],['0','0']]` | 0 |
| Diagonal land cells | `[['1','0'],['0','1']]` | 2 |
| Multiple islands | `[['1','0','1']]` | 2 |
| Empty grid | `{}` | 0 |

---

# 12. How to Explain This in an Interview

### Step 1 – Identify the problem

"The grid contains land and water cells. We need to find the number of connected groups of land cells."

### Step 2 – Convert it into a graph problem

"I can treat every land cell as a vertex. Two vertices are connected if their cells are adjacent horizontally or vertically. So the problem becomes finding the number of connected components."

### Step 3 – Explain DFS

"I will iterate through every cell. Whenever I find an unvisited land cell, I increment the island count and start DFS from that cell. DFS visits all connected land cells and marks them as visited."

### Step 4 – Explain the base condition

"In DFS, I stop if the current coordinates are outside the grid, if the cell contains water, or if the cell has already been visited."

### Step 5 – Explain complexity

"Every cell is processed at most once, and each DFS call checks four directions. Therefore, the time complexity is O(N × M). The visited matrix requires O(N × M) space, and the recursive stack can also require O(N × M) space in the worst case."

### Step 6 – Conclude

"After scanning the entire grid, the count represents the total number of connected components, which is the number of islands."

---

# 13. Key Takeaways

1. Number of Islands is a connected-components problem.
2. Each land cell represents a vertex.
3. Only four-directional movement is allowed.
4. DFS and BFS can both solve the problem.
5. Every unvisited land cell encountered during the outer loop represents a new island.
6. A visited matrix prevents repeated traversal.
7. We can alternatively mark visited cells by changing `'1'` to `'0'`.
8. Time complexity is O(N × M).
9. Recursive DFS can require O(N × M) stack space in the worst case.

---

# 14. Practice Checklist

- [ ] Implement DFS using a visited matrix.
- [ ] Implement DFS by modifying the grid.
- [ ] Implement BFS using a queue.
- [ ] Understand four-directional traversal.
- [ ] Handle boundary conditions correctly.
- [ ] Understand why we increment the count before DFS.
- [ ] Solve Number of Provinces.
- [ ] Solve Flood Fill.
- [ ] Solve Max Area of Island.
- [ ] Solve Island Perimeter.
- [ ] Solve Number of Closed Islands.
- [ ] Solve Rotten Oranges.

---

# 15. Final Revision – 30 Seconds

**Problem:** Count the number of islands in a 2D grid.

**Observation:** Every island is a connected component of land cells.

**Algorithm:**

1. Traverse the entire grid.
2. Find an unvisited land cell.
3. Increment the island count.
4. Run DFS in all four directions.
5. Mark all connected land cells as visited.
6. Continue until the entire grid is scanned.
7. Return the count.

**Complexity:**

- Time: O(N × M)
- Auxiliary space: O(N × M)

**One-line intuition:**

Whenever we encounter an unvisited land cell, we have discovered a new island. DFS explores and marks the entire island so it is counted only once.