# LeetCode 542 – 01 Matrix

**Topic:** Graphs | Multi-Source BFS | Shortest Distance in a Grid

**Difficulty:** Medium

---

## 1. Problem Statement

Given an `m x n` binary matrix `mat`, return a matrix of the same size where each cell contains the distance to its nearest cell containing `0`.

The distance between two adjacent cells is `1`.

Only four directions are allowed:

- Up
- Down
- Left
- Right

### Example 1

**Input:**

```cpp
mat = {
    {0, 0, 0},
    {0, 1, 0},
    {1, 1, 1}
};
```

**Output:**

```cpp
{
    {0, 0, 0},
    {0, 1, 0},
    {1, 2, 1}
};
```

**Explanation:**

- Every cell containing `0` has distance `0`.
- The centre cell is one step away from the nearest zero.
- The bottom-middle cell is two steps away from the nearest zero.

### Example 2

**Input:**

```cpp
mat = {
    {0, 1, 1},
    {1, 1, 1},
    {1, 1, 1}
};
```

**Output:**

```cpp
{
    {0, 1, 2},
    {1, 2, 3},
    {2, 3, 4}
};
```

---

# 2. Interview Clarification Questions

Before approaching the problem, clarify:

1. Are only four-directional movements allowed?
2. Can the matrix contain multiple zeroes?
3. Can the matrix contain only zeroes?
4. Is there a guarantee that at least one zero exists?
5. Should the original matrix be modified, or should we return a separate matrix?

**Important observations:**

- Every zero cell has distance `0`.
- Every one cell needs its shortest distance to any zero cell.
- All movements have equal cost (`1`).
- We need the shortest distance, not just any path.

---

# 3. Understanding the Problem as a Graph

We can represent the matrix as an unweighted graph.

- Every cell is a vertex.
- An edge exists between horizontally or vertically adjacent cells.
- Every edge has weight `1`.

We need the shortest distance from every cell containing `1` to its nearest cell containing `0`.

Since the graph is unweighted, BFS is suitable for finding shortest distances.

But performing BFS independently from every cell containing `1` would be inefficient.

We need a better approach.

---

# 4. Brute Force Approach – BFS From Every 1

### Intuition

For every cell containing `1`:

1. Start BFS from that cell.
2. Explore its neighbouring cells level by level.
3. Stop when we encounter a cell containing `0`.
4. Store the distance.
5. Repeat for every cell containing `1`.

### C++ Implementation

```cpp
class Solution {
public:
    int bfs(int sr, int sc, vector<vector<int>>& mat) {

        int n = mat.size();
        int m = mat[0].size();

        queue<pair<pair<int, int>, int>> q;

        vector<vector<int>> visited(n, vector<int>(m, 0));

        q.push({{sr, sc}, 0});
        visited[sr][sc] = 1;

        vector<int> dr = {-1, 0, 1, 0};
        vector<int> dc = {0, 1, 0, -1};

        while (!q.empty()) {

            auto p = q.front();
            q.pop();

            int row = p.first.first;
            int col = p.first.second;
            int dist = p.second;

            if (mat[row][col] == 0) {
                return dist;
            }

            for (int i = 0; i < 4; i++) {

                int nr = row + dr[i];
                int nc = col + dc[i];

                if (nr >= 0 && nr < n &&
                    nc >= 0 && nc < m &&
                    !visited[nr][nc]) {

                    visited[nr][nc] = 1;
                    q.push({{nr, nc}, dist + 1});
                }
            }
        }

        return -1;
    }

    vector<vector<int>> updateMatrix(vector<vector<int>>& mat) {

        int n = mat.size();
        int m = mat[0].size();

        vector<vector<int>> ans(n, vector<int>(m, 0));

        for (int i = 0; i < n; i++) {
            for (int j = 0; j < m; j++) {

                if (mat[i][j] == 1) {
                    ans[i][j] = bfs(i, j, mat);
                }
            }
        }

        return ans;
    }
};
```

### Complexity Analysis

Let:

- N = number of rows.
- M = number of columns.

For every cell containing `1`, we may perform a BFS over the entire matrix.

There can be O(N × M) such cells.

Each BFS takes O(N × M).

**Time Complexity:**

O((N × M)²)

**Space Complexity:**

O(N × M) for the visited matrix and queue used by one BFS.

### Why is this inefficient?

We repeatedly traverse the same cells from different starting points.

Instead of finding the nearest zero separately for every one, we can calculate all distances together.

---

# 5. Optimal Approach – Multi-Source BFS

<badge>Optimal solution</badge>

## Core Intuition

Instead of starting BFS from every `1`, start BFS from **all cells containing `0` simultaneously**.

Why?

Because we need the distance of every cell to its nearest zero.

If all zeroes are inserted into the queue initially, BFS expands outward from all of them simultaneously.

The first time we reach a particular cell, we have found its shortest distance to the nearest zero.

This is called **Multi-Source BFS**.

## How does it work?

Consider:

```cpp
mat = {
    {0, 0, 0},
    {0, 1, 0},
    {1, 1, 1}
};
```

### Initialisation

Insert every zero cell into the queue with distance `0`.

```text
Queue:
(0,0,0)
(0,1,0)
(0,2,0)
(1,0,0)
(1,2,0)
```

The queue stores:

```cpp
{{row, col}, distance}
```

### BFS Expansion

**Level 0:**

All zero cells have distance `0`.

**Level 1:**

Their unvisited neighbours containing `1` receive distance `1`.

**Level 2:**

The remaining reachable cells receive distance `2`.

Final matrix:

```text
0 0 0
0 1 0
1 2 1
```

---

# 6. Algorithm

1. Find the dimensions of the matrix.
2. Create an answer matrix initialized with zeroes.
3. Create a queue to store coordinates and distances.
4. Traverse the entire matrix:
   - If the cell contains `0`, insert its coordinates into the queue with distance `0`.
5. Define four direction arrays for up, right, down and left.
6. Perform BFS:
   - Remove the front element.
   - Extract its row, column and distance.
   - Store the distance in the answer matrix.
   - Explore its four neighbours.
   - If a neighbour is inside the matrix and has not been visited:
     - Mark it visited.
     - Insert it into the queue with distance `dist + 1`.
7. Return the answer matrix.

**Important:** We can use the original matrix itself as the visited structure by changing visited `1`s into `0`s.

---

# 7. Optimal C++ Implementation – Your Approach

```cpp
class Solution {
public:
    vector<vector<int>> updateMatrix(vector<vector<int>>& mat) {

        int n = mat.size();
        int m = mat[0].size();

        vector<vector<int>> ans(n, vector<int>(m, 0));

        queue<pair<pair<int, int>, int>> q;

        // Step 1: Insert all zero cells into the queue
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < m; j++) {

                if (mat[i][j] == 0) {
                    q.push({{i, j}, 0});
                }
            }
        }

        // Four directions: Up, Right, Down, Left
        vector<int> dr = {-1, 0, 1, 0};
        vector<int> dc = {0, 1, 0, -1};

        // Step 2: Multi-Source BFS
        while (!q.empty()) {

            auto p = q.front();
            q.pop();

            auto [row, col] = p.first;
            int dist = p.second;

            ans[row][col] = dist;

            // Explore all four neighbours
            for (int i = 0; i < 4; i++) {

                int nr = row + dr[i];
                int nc = col + dc[i];

                if (nr >= 0 && nr < n &&
                    nc >= 0 && nc < m &&
                    mat[nr][nc] == 1) {

                    // Mark as visited
                    mat[nr][nc] = 0;

                    // Add with incremented distance
                    q.push({{nr, nc}, dist + 1});
                }
            }
        }

        return ans;
    }
};
```

---

# 8. A Cleaner Interview Implementation

We can simplify the queue by storing only coordinates.

Instead of maintaining the distance inside every queue element, we can maintain distances directly in the answer matrix.

We initialise all answer cells to `-1`.

- Zero cells get distance `0`.
- Unvisited cells remain `-1`.
- When a cell is visited, its distance is calculated from its parent.

This eliminates the need for a separate distance variable in the queue.

### C++ Code

```cpp
class Solution {
public:
    vector<vector<int>> updateMatrix(vector<vector<int>>& mat) {

        int n = mat.size();
        int m = mat[0].size();

        vector<vector<int>> dist(n, vector<int>(m, -1));

        queue<pair<int, int>> q;

        // Insert all zero cells as BFS sources
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < m; j++) {

                if (mat[i][j] == 0) {
                    dist[i][j] = 0;
                    q.push({i, j});
                }
            }
        }

        vector<int> dr = {-1, 0, 1, 0};
        vector<int> dc = {0, 1, 0, -1};

        while (!q.empty()) {

            auto [row, col] = q.front();
            q.pop();

            for (int i = 0; i < 4; i++) {

                int nr = row + dr[i];
                int nc = col + dc[i];

                if (nr >= 0 && nr < n &&
                    nc >= 0 && nc < m &&
                    dist[nr][nc] == -1) {

                    dist[nr][nc] = dist[row][col] + 1;

                    q.push({nr, nc});
                }
            }
        }

        return dist;
    }
};
```

**This is the implementation I would recommend presenting in an interview.**

It is cleaner because:

- The queue stores only coordinates.
- The answer matrix also acts as the visited matrix.
- No separate distance variable is needed.
- The distance of a neighbour is always the parent's distance plus one.

---

# 9. Detailed Dry Run

Input:

```cpp
mat = {
    {0, 0, 0},
    {0, 1, 0},
    {1, 1, 1}
};
```

Initial distance matrix:

```text
0 0 0
0 -1 0
-1 -1 -1
```

Initial queue contains all zero coordinates:

```text
(0,0), (0,1), (0,2), (1,0), (1,2)
```

### Processing Level 0

All source cells have distance `0`.

Their unvisited neighbours are assigned distance `1`.

Updated distance matrix:

```text
0 0 0
0  1 0
1 -1 1
```

### Processing Level 1

Process the newly discovered cells:

- `(1,1)` has distance `1`.
- `(2,0)` has distance `1`.
- `(2,2)` has distance `1`.

The unvisited neighbour `(2,1)` is discovered from `(1,1)`.

Its distance becomes:

```cpp
dist[2][1] = dist[1][1] + 1;
           = 1 + 1;
           = 2;
```

Final distance matrix:

```text
0 0 0
0 1 0
1 2 1
```

**Output:**

```cpp
{
    {0, 0, 0},
    {0, 1, 0},
    {1, 2, 1}
}
```

---

# 10. Why Does Multi-Source BFS Guarantee the Shortest Distance?

This is an important MAANG-level question.

BFS explores an unweighted graph in increasing order of distance.

When all zero cells are inserted initially:

- All zero cells have distance `0`.
- Their neighbours are discovered at distance `1`.
- The next layer is discovered at distance `2`.
- The following layer is discovered at distance `3`.

Therefore, cells are discovered in non-decreasing order of their distance from the nearest zero.

Suppose a cell is first discovered at distance `d`.

Could another zero reach it with a smaller distance?

No.

If a shorter path existed, BFS would have discovered it at an earlier level.

Therefore, the first assigned distance is the minimum possible distance.

This is why we mark a cell visited when inserting it into the queue.

---

# 11. Complexity Analysis

Let:

- N = number of rows.
- M = number of columns.

### Time Complexity

**Initial traversal:**

We visit every cell once to identify all zero cells.

O(N × M)

**BFS traversal:**

Every cell is inserted into the queue at most once.

For every cell, we check four neighbours.

Therefore:

O(4 × N × M) = O(N × M)

Combining:

O(N × M) + O(N × M)

**Final Time Complexity: O(N × M)**

### Space Complexity

- Answer/visited matrix: O(N × M)
- Queue: O(N × M) in the worst case.

**Auxiliary Space Complexity: O(N × M)**

The output matrix itself also occupies O(N × M) space.

---

# 12. Common Mistakes

### Mistake 1: Starting BFS from cells containing 1

Incorrect:

```cpp
if (mat[i][j] == 1) {
    q.push({{i, j}, 0});
}
```

Correct:

```cpp
if (mat[i][j] == 0) {
    q.push({{i, j}, 0});
}
```

We need the distance from every cell to its nearest zero.

Therefore, zeroes are our BFS sources.

### Mistake 2: Running BFS separately for every 1

This repeats the same traversal many times.

Instead, use Multi-Source BFS to calculate all distances in one traversal.

### Mistake 3: Not marking cells visited when inserting them

If we mark a cell only when removing it from the queue, multiple neighbouring cells may insert the same cell.

Mark it immediately when inserting it.

### Mistake 4: Confusing source and destination

The zero cells are sources.

The one cells are the cells whose distances we calculate.

### Mistake 5: Forgetting that the graph is unweighted

Since every movement costs exactly one unit, BFS is appropriate.

For weighted graphs, ordinary BFS does not necessarily give shortest paths. Depending on the weights, we may need 0-1 BFS or Dijkstra's algorithm.

---

# 13. Important Interview Questions and Answers

### Q1. Why do we use Multi-Source BFS?

Because we need the shortest distance from every cell to the nearest zero.

Starting BFS from all zero cells simultaneously allows us to calculate all distances in one traversal.

### Q2. Why not use DFS?

DFS does not guarantee that the first path discovered is the shortest path.

BFS explores in increasing order of distance, so it guarantees shortest paths in unweighted graphs.

### Q3. Why do we start from zeroes instead of ones?

Zeroes are the source cells.

We need to calculate the distance of every one to its nearest zero.

### Q4. Why is the first discovered distance always optimal?

BFS processes cells level by level.

A cell discovered at distance `d` cannot have a shorter path that has not already been explored.

### Q5. Why mark visited when pushing into the queue?

To ensure that every cell enters the queue at most once.

This avoids duplicate processing.

### Q6. Can we solve this using a separate visited matrix?

Yes.

Alternatively, we can initialise the distance matrix with `-1` and use it as the visited structure.

### Q7. What is the difference between normal BFS and Multi-Source BFS?

| Normal BFS | Multi-Source BFS |
|---|---|
| Starts from one source | Starts from multiple sources |
| One initial queue element | Multiple initial queue elements |
| Finds distances from one source | Finds distances from the nearest source |
| Same BFS traversal principle | Same BFS traversal principle |

### Q8. What happens if the matrix contains only zeroes?

Every cell already has distance zero.

The answer is the same as the input matrix.

### Q9. What if there are no zeroes?

The standard LeetCode constraints guarantee at least one zero.

If a variant allows no zeroes, the nearest-zero distance is undefined. We would need the problem to specify how to represent that case.

### Q10. Why is the time complexity not O((N × M)²)?

Because we do not run a complete BFS for every cell.

All zeroes are inserted initially, and each cell is visited at most once across the entire BFS.

Therefore, the total work is O(N × M).

---

# 14. MAANG-Level Follow-Up Questions

These are useful extensions of the same BFS concept.

### Follow-up 1: What if movement is allowed in eight directions?

Add four diagonal directions:

```cpp
vector<int> dr = {-1, -1, -1, 0, 0, 1, 1, 1};
vector<int> dc = {-1, 0, 1, -1, 1, -1, 0, 1};
```

The algorithm remains Multi-Source BFS.

Time complexity remains O(N × M), because each cell checks a constant number of directions.

### Follow-up 2: What if moving in different directions has different costs?

Ordinary BFS is no longer sufficient.

Depending on the edge weights:

- All equal positive weights → BFS.
- Weights only 0 and 1 → 0-1 BFS.
- Arbitrary non-negative weights → Dijkstra's algorithm.

### Follow-up 3: What if we need the nearest zero's coordinates as well?

Along with the distance matrix, maintain a source matrix.

When a cell is discovered, copy the source coordinate from its parent.

This allows us to reconstruct which zero is nearest to each cell.

### Follow-up 4: What if we need the actual shortest path?

Maintain a parent matrix.

Whenever a cell is visited, store the previous cell from which it was reached.

After reaching the target, follow parent pointers backwards to reconstruct the path.

### Follow-up 5: Can we solve it using Dynamic Programming?

Yes.

A two-pass DP solution is possible:

1. Top-left to bottom-right: consider top and left neighbours.
2. Bottom-right to top-left: consider bottom and right neighbours.

However, Multi-Source BFS is a more direct graph-based solution.

---

# 15. Related Problems to Practise

| Problem | Concept |
|---|---|
| Rotting Oranges (994) | Multi-Source BFS |
| As Far from Land as Possible (1162) | Multi-Source BFS |
| Walls and Gates | Multi-Source BFS |
| Shortest Path in Binary Matrix (1091) | BFS shortest path |
| Number of Islands (200) | DFS / BFS |
| Flood Fill (733) | DFS / BFS |
| Number of Enclaves (1020) | Boundary DFS / BFS |
| Shortest Bridge (934) | DFS + Multi-Source BFS |

---

# 16. Interview Explanation Script

"I would model the matrix as an unweighted graph where each cell represents a node and its four adjacent cells represent its neighbours.

We need the shortest distance from every cell containing one to its nearest zero.

A straightforward approach would be to run BFS separately from every one cell, but that would take O((N × M)²) time in the worst case.

Instead, I use Multi-Source BFS.

First, I traverse the matrix and insert all zero cells into the queue with distance zero.

Then I perform BFS. For every cell removed from the queue, I explore its four neighbours. If a neighbour has not been visited, I assign its distance as the current cell's distance plus one and insert it into the queue.

I use the distance matrix itself as the visited structure by initialising it with minus one. Once a cell is assigned a distance, it will not be processed again.

Since BFS explores an unweighted graph in increasing order of distance, the first distance assigned to each cell is guaranteed to be the shortest distance to its nearest zero.

Every cell is visited at most once, and we check four directions per cell.

Therefore, the time complexity is O(N × M), and the auxiliary space complexity is O(N × M)."

---

# 17. What I Learned ⭐

- A grid can be modelled as an unweighted graph.
- BFS finds shortest paths in unweighted graphs.
- Multi-Source BFS starts from multiple source nodes simultaneously.
- Starting from all zeroes helps calculate the nearest-zero distance for every cell.
- The first BFS discovery gives the shortest distance.
- Marking visited during insertion prevents duplicate queue entries.
- The distance matrix can also act as the visited matrix.
- We should avoid running independent BFS for every cell when multiple sources can be processed together.

---

# 18. Practice Checklist

- [ ] Understand why BFS is used instead of DFS.
- [ ] Understand why all zeroes are inserted initially.
- [ ] Explain Multi-Source BFS without looking at notes.
- [ ] Dry-run the algorithm on a 3 × 3 matrix.
- [ ] Implement using a queue storing `{row, col, distance}`.
- [ ] Implement using a queue storing only `{row, col}`.
- [ ] Explain why the first discovered distance is optimal.
- [ ] Explain why the complexity is O(N × M), not O((N × M)²).
- [ ] Practise the related Multi-Source BFS problems.

---

# 19. Quick Revision

| Item | Answer |
|---|---|
| Problem | LeetCode 542 – 01 Matrix |
| Pattern | Multi-Source BFS |
| Graph type | Unweighted grid graph |
| BFS sources | All cells containing `0` |
| Target | Find nearest-zero distance for every cell |
| Directions | Up, Down, Left, Right |
| Visited mechanism | Distance matrix initialized with `-1` |
| Shortest path guarantee | BFS level-order traversal |
| Time Complexity | O(N × M) |
| Auxiliary Space | O(N × M) |

**Most important insight:**

Instead of asking every `1` to search for its nearest `0`, let all `0`s expand simultaneously.

That is the central idea behind Multi-Source BFS.