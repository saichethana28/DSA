# LeetCode 130 – Surrounded Regions

**Topic:** Graphs | DFS | BFS | Boundary Traversal | Connected Components

**Difficulty:** Medium

---

## 1. Problem Statement

You are given an `m x n` matrix `board` containing characters `'X'` and `'O'`.

- `'X'` represents a blocked cell.
- `'O'` represents an empty cell.

A region is formed by connecting adjacent `'O'` cells horizontally or vertically.

A region is considered surrounded if it is completely surrounded by `'X'` and is not connected to the boundary of the board.

Your task is to capture all surrounded regions by replacing their `'O'` cells with `'X'`.

**Important:** Any `'O'` connected to a boundary `'O'` cannot be captured.

---

## 2. Examples

### Example 1

**Input:**

```cpp
board = {
    {'X', 'X', 'X', 'X'},
    {'X', 'O', 'O', 'X'},
    {'X', 'X', 'O', 'X'},
    {'X', 'O', 'X', 'X'}
};
```

**Output:**

```cpp
{
    {'X', 'X', 'X', 'X'},
    {'X', 'X', 'X', 'X'},
    {'X', 'X', 'X', 'X'},
    {'X', 'O', 'X', 'X'}
};
```

**Explanation:**

The region containing the three middle `'O'` cells is completely surrounded by `'X'`, so it gets captured.

The `'O'` at the bottom boundary cannot be captured because it is connected to the boundary.

### Example 2

**Input:**

```cpp
board = {
    {'X'}
};
```

**Output:**

```cpp
{
    {'X'}
};
```

---

# 3. Interview Clarification Questions

Before solving, clarify:

1. Are diagonal connections allowed?
2. Can an `'O'` on the boundary ever be captured?
3. Should the original board be modified in-place?
4. Can the board contain only `'X'` or only `'O'`?
5. What happens if the board has only one row or one column?

**Important observations:**

- Only four-directional connections are allowed.
- Boundary-connected `'O'` cells are always safe.
- Only completely surrounded regions should be converted.
- We can modify the original board instead of maintaining a separate visited matrix.

---

# 4. Understanding the Problem

Consider:

```text
X X X X
X O O X
X X O X
X O X X
```

There are two separate regions of `'O'`.

1. The middle region is completely surrounded.
2. The bottom `'O'` touches the boundary.

The middle region must become `'X'`, but the bottom `'O'` must remain unchanged.

The key observation is:

**An `'O'` region can be captured only if it is not connected to any boundary cell.**

Instead of directly searching for surrounded regions, we can reverse the problem.

We find all the `'O'` cells that are connected to the boundary.

Everything else must be surrounded.

This is the central idea of the optimal solution.

---

# 5. Brute Force Approach – DFS From Every O

### Intuition

For every cell containing `'O'`:

1. Start DFS to explore its entire connected component.
2. Maintain a temporary visited matrix.
3. Check whether any cell in that component touches the boundary.
4. If the component touches the boundary, preserve it.
5. Otherwise, convert all cells in that component into `'X'`.

### Algorithm

1. Traverse the entire board.
2. Whenever an unvisited `'O'` is found, start DFS.
3. Collect all cells belonging to that connected component.
4. Check whether any cell in the component belongs to the boundary.
5. If it touches the boundary, leave the component unchanged.
6. Otherwise, convert the entire component into `'X'`.

### Complexity Analysis

Let:

- N = number of rows.
- M = number of columns.

In a straightforward implementation, each component is explored once and its cells are collected.

**Time Complexity:** O(N × M)

**Space Complexity:** O(N × M) for the visited matrix, recursion stack and component storage.

This approach works, but it requires extra bookkeeping.

We can simplify the solution by starting DFS directly from the boundary.

---

# 6. Optimal Approach – Boundary DFS

## Core Intuition

Instead of finding surrounded regions, find all regions that cannot be surrounded.

An `'O'` connected to any boundary `'O'` is safe.

Why?

Because it has a path to the outside of the board, so it cannot be completely enclosed by `'X'`.

Therefore:

1. Start DFS from every boundary cell containing `'O'`.
2. Mark every connected `'O'` as temporarily visited.
3. After all boundary DFS calls:
   - Remaining `'O'` cells are surrounded, so convert them into `'X'`.
   - Temporarily marked cells are safe, so restore them to `'O'`.

We can use the original board itself as the visited structure.

## Why do we need boundary traversal?

Consider:

```text
X X X X X
X O O X X
X X O X X
O X X X X
```

The bottom-left `'O'` is on the boundary.

The other `'O'` cells are not connected to it.

Therefore, only the bottom-left `'O'` is safe.

Boundary DFS helps identify all such safe cells.

---

# 7. Algorithm

### Step 1: Handle the boundary

Traverse the first and last columns:

```cpp
for (int i = 0; i < n; i++) {
    dfs(i, 0, board);
    dfs(i, m - 1, board);
}
```

Then traverse the first and last rows:

```cpp
for (int j = 0; j < m; j++) {
    dfs(0, j, board);
    dfs(n - 1, j, board);
}
```

Whenever a boundary cell contains `'O'`, start DFS.

### Step 2: Perform DFS

For every valid `'O'`:

- Mark it temporarily as `'b'`.
- Explore all four directions.

### Step 3: Convert the remaining cells

Traverse the complete board:

- If a cell contains `'b'`, restore it to `'O'`.
- If a cell contains `'O'`, convert it to `'X'`.
- Leave existing `'X'` cells unchanged.

---

# 8. Optimal C++ Implementation – DFS

This is the implementation based on my approach.

```cpp
class Solution {
public:
    void dfs(int i, int j, vector<vector<char>>& board) {

        // Base case
        if (i < 0 || i >= board.size() ||
            j < 0 || j >= board[0].size() ||
            board[i][j] != 'O') {
            return;
        }

        // Mark boundary-connected O as safe
        board[i][j] = 'b';

        // Explore four directions
        dfs(i, j + 1, board);
        dfs(i + 1, j, board);
        dfs(i, j - 1, board);
        dfs(i - 1, j, board);
    }

    void solve(vector<vector<char>>& board) {

        if (board.empty() || board[0].empty()) {
            return;
        }

        int n = board.size();
        int m = board[0].size();

        // Step 1: Traverse left and right boundaries
        for (int i = 0; i < n; i++) {
            dfs(i, 0, board);
            dfs(i, m - 1, board);
        }

        // Step 2: Traverse top and bottom boundaries
        for (int j = 0; j < m; j++) {
            dfs(0, j, board);
            dfs(n - 1, j, board);
        }

        // Step 3: Convert the remaining cells
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < m; j++) {

                if (board[i][j] == 'b') {
                    board[i][j] = 'O';
                }
                else if (board[i][j] == 'O') {
                    board[i][j] = 'X';
                }
            }
        }
    }
};
```

---

# 9. Detailed Dry Run

Consider:

```cpp
board = {
    {'X', 'X', 'X', 'X'},
    {'X', 'O', 'O', 'X'},
    {'X', 'X', 'O', 'X'},
    {'X', 'O', 'X', 'X'}
};
```

### Initial Board

```text
X X X X
X O O X
X X O X
X O X X
```

We start DFS from every boundary cell.

### Step 1: Boundary DFS

The boundary `'O'` at `(3,1)` is found.

DFS explores its neighbours.

All neighbouring cells are either outside the board or contain `'X'`.

Therefore, it is marked as `'b'`.

No other boundary `'O'` exists.

Board after boundary DFS:

```text
X X X X
X O O X
X X O X
X b X X
```

### Step 2: Final Conversion

Now traverse every cell.

- `'b'` means safe, so restore it to `'O'`.
- Remaining `'O'` means surrounded, so convert it to `'X'`.

Final board:

```text
X X X X
X X X X
X X X X
X O X X
```

**Final Answer:**

```cpp
{
    {'X', 'X', 'X', 'X'},
    {'X', 'X', 'X', 'X'},
    {'X', 'X', 'X', 'X'},
    {'X', 'O', 'X', 'X'}
}
```

---

# 10. Understanding the Most Important Code

## A. Why do we mark cells as 'b'?

```cpp
board[i][j] = 'b';
```

This is a temporary marker.

It means:

- This cell originally contained `'O'`.
- It is connected to a boundary `'O'`.
- It must not be converted into `'X'`.

It also acts as our visited mechanism.

Once marked, DFS will not visit that cell again because our base condition accepts only `'O'`.

## B. Why do we explore four directions?

```cpp
dfs(i, j + 1, board);
dfs(i + 1, j, board);
dfs(i, j - 1, board);
dfs(i - 1, j, board);
```

The problem defines connections only horizontally and vertically.

Therefore, we explore:

| Direction | Row change | Column change |
|---|---:|---:|
| Right | 0 | +1 |
| Down | +1 | 0 |
| Left | 0 | -1 |
| Up | -1 | 0 |

Diagonal connections are not considered.

## C. Why do we traverse all four boundaries?

```cpp
for (int i = 0; i < n; i++) {
    dfs(i, 0, board);
    dfs(i, m - 1, board);
}

for (int j = 0; j < m; j++) {
    dfs(0, j, board);
    dfs(n - 1, j, board);
}
```

An `'O'` can be connected to any side of the board.

We must check:

- Left boundary.
- Right boundary.
- Top boundary.
- Bottom boundary.

Duplicate corner DFS calls are harmless because already marked cells are no longer `'O'`.

## D. Why do we restore 'b' to 'O'?

```cpp
if (board[i][j] == 'b') {
    board[i][j] = 'O';
}
```

These cells are connected to the boundary and must remain unchanged.

## E. Why do we convert remaining 'O' to 'X'?

```cpp
else if (board[i][j] == 'O') {
    board[i][j] = 'X';
}
```

After boundary DFS finishes, any remaining `'O'` is not connected to the boundary.

Therefore, its region is surrounded and must be captured.

---

# 11. Complexity Analysis

Let:

- N = number of rows.
- M = number of columns.

### Time Complexity

**Boundary traversal:**

We initiate DFS from O(N + M) boundary positions.

**DFS traversal:**

Every cell containing `'O'` can be visited at most once because we immediately mark it as `'b'`.

Therefore, the total DFS work is O(N × M).

**Final conversion:**

We traverse the complete board once.

O(N × M)

Combining:

O(N × M) + O(N × M)

**Final Time Complexity: O(N × M)**

### Space Complexity

We do not create a separate visited matrix.

However, recursive DFS uses a call stack.

In the worst case, the entire board may contain connected `'O'` cells.

Therefore:

**Auxiliary Space Complexity: O(N × M)**

The board is modified in-place, so no separate O(N × M) visited matrix is required.

---

# 12. Alternative Approach – Boundary BFS

The same idea can be implemented using BFS instead of DFS.

### C++ Implementation

```cpp
class Solution {
public:
    void solve(vector<vector<char>>& board) {

        if (board.empty() || board[0].empty()) {
            return;
        }

        int n = board.size();
        int m = board[0].size();

        queue<pair<int, int>> q;

        vector<int> dr = {-1, 0, 1, 0};
        vector<int> dc = {0, 1, 0, -1};

        // Insert boundary O cells
        for (int i = 0; i < n; i++) {

            if (board[i][0] == 'O') {
                board[i][0] = 'b';
                q.push({i, 0});
            }

            if (board[i][m - 1] == 'O') {
                board[i][m - 1] = 'b';
                q.push({i, m - 1});
            }
        }

        for (int j = 0; j < m; j++) {

            if (board[0][j] == 'O') {
                board[0][j] = 'b';
                q.push({0, j});
            }

            if (board[n - 1][j] == 'O') {
                board[n - 1][j] = 'b';
                q.push({n - 1, j});
            }
        }

        // Multi-source BFS
        while (!q.empty()) {

            auto [row, col] = q.front();
            q.pop();

            for (int i = 0; i < 4; i++) {

                int nr = row + dr[i];
                int nc = col + dc[i];

                if (nr >= 0 && nr < n &&
                    nc >= 0 && nc < m &&
                    board[nr][nc] == 'O') {

                    board[nr][nc] = 'b';
                    q.push({nr, nc});
                }
            }
        }

        // Restore safe cells and capture surrounded cells
        for (int i = 0; i < n; i++) {
            for (int j = 0; j < m; j++) {

                if (board[i][j] == 'b') {
                    board[i][j] = 'O';
                }
                else if (board[i][j] == 'O') {
                    board[i][j] = 'X';
                }
            }
        }
    }
};
```

**DFS vs BFS:**

| DFS | BFS |
|---|---|
| Uses recursion or stack | Uses queue |
| Explores deeply first | Explores level by level |
| Same reachability result | Same reachability result |
| Recursive stack can overflow on large grids | Avoids recursive stack overflow |

Both have O(N × M) time and O(N × M) worst-case auxiliary space.

---

# 13. Common Mistakes

### Mistake 1: Starting DFS from every O

We don't need to explore every region independently.

Instead, start from boundary `'O'` cells.

### Mistake 2: Converting boundary O cells directly into X

Boundary-connected regions are safe and must remain unchanged.

### Mistake 3: Forgetting to restore temporary markers

If we mark safe cells as `'b'`, we must restore them to `'O'` at the end.

### Mistake 4: Using diagonal directions

Only horizontal and vertical connections are allowed.

### Mistake 5: Forgetting to mark visited

If we don't mark a cell before exploring its neighbours, DFS can repeatedly visit the same cells and cause infinite recursion.

### Mistake 6: Checking only one boundary

A safe region may connect to any of the four boundaries.

We must explore all four.

---

# 14. Interview Questions and Answers

**Q1. Why do we start DFS from the boundary instead of every cell?**

Because every region connected to the boundary is guaranteed to be safe. We only need to preserve those regions. All remaining `'O'` cells are surrounded.

**Q2. Why can't a boundary-connected region be surrounded?**

Because at least one cell in that region has a path to the outside of the board through the boundary.

**Q3. Why do we use a temporary character?**

To distinguish safe boundary-connected `'O'` cells from surrounded `'O'` cells. It also acts as a visited marker.

**Q4. Can we use a visited matrix instead?**

Yes. We can maintain a separate visited matrix, but modifying the original board saves extra memory.

**Q5. Why is the time complexity O(N × M)?**

Each cell is visited at most once during DFS. The final conversion also visits each cell once.

**Q6. What if the board contains only one row?**

Every cell is on the boundary, so all `'O'` cells remain unchanged.

**Q7. What if the board contains only one column?**

Every cell is on the boundary, so all `'O'` cells remain unchanged.

**Q8. Can we use BFS instead of DFS?**

Yes. Both algorithms find all cells reachable from the boundary. The complexity is the same.

**Q9. Why is this problem related to connected components?**

Each group of connected `'O'` cells forms a connected component. We need to determine whether each component touches the boundary.

**Q10. What is the main optimisation?**

Reverse the problem: identify safe cells instead of directly searching for surrounded cells.

---

# 15. MAANG-Level Follow-Up Questions

### Follow-up 1: What if diagonal connections are also allowed?

Add the four diagonal directions to DFS.

```cpp
vector<int> dr = {-1, -1, -1, 0, 0, 1, 1, 1};
vector<int> dc = {-1, 0, 1, -1, 1, -1, 0, 1};
```

The algorithm remains unchanged.

Time complexity remains O(N × M), because each cell explores a constant number of directions.

### Follow-up 2: What if the board is extremely large and recursion causes stack overflow?

Use iterative DFS with an explicit stack or use BFS with a queue.

This avoids depending on the system recursion stack.

### Follow-up 3: What if the board is streamed or too large to fit in memory?

The normal algorithm assumes the complete board is available.

For a distributed or streamed board, we would need a different approach involving partition boundaries, connectivity information and merging connected components.

### Follow-up 4: Can we solve this using Disjoint Set Union (DSU)?

Yes.

We can:

1. Create a DSU node for every cell.
2. Union adjacent `'O'` cells.
3. Connect boundary `'O'` cells to a virtual boundary node.
4. Convert an `'O'` into `'X'` if it does not belong to the virtual boundary component.

This is an alternative connected-components approach.

### Follow-up 5: What if we need to answer multiple queries about whether regions are boundary-connected?

DSU can be useful when the board is static and we need repeated connectivity queries.

For a single board transformation, DFS or BFS is simpler.

---

# 16. Related Problems to Practise

| Problem | Concept |
|---|---|
| Number of Islands (200) | Connected Components |
| Number of Enclaves (1020) | Boundary DFS / BFS |
| Flood Fill (733) | DFS / BFS |
| Max Area of Island (695) | Grid DFS |
| Closed Islands (1254) | Boundary Connectivity |
| Rotting Oranges (994) | Multi-Source BFS |
| 01 Matrix (542) | Multi-Source BFS |
| Pacific Atlantic Water Flow (417) | Reverse DFS / BFS |

---

# 17. Interview Explanation Script

"I would solve this problem using boundary-based DFS.

The key observation is that any region of O cells connected to the boundary cannot be surrounded. Therefore, instead of searching for surrounded regions directly, I identify all the safe regions first.

I traverse all four boundaries of the board. Whenever I find an O, I start DFS and mark every connected O as a temporary character.

After processing all boundaries, I traverse the entire board again. Any remaining O is not connected to the boundary, so it must be surrounded and I convert it to X. Finally, I restore all temporarily marked cells back to O.

I modify the board itself to maintain visited information, so I don't need a separate visited matrix.

Every cell is processed at most a constant number of times. Therefore, the time complexity is O(N × M), and the auxiliary space complexity is O(N × M) in the worst case due to the DFS recursion stack."

---

# 18. What I Learned ⭐

- A grid can be treated as a graph.
- Connected `'O'` cells form connected components.
- Boundary-connected components cannot be surrounded.
- Reverse thinking can simplify grid problems.
- Boundary DFS helps identify safe cells.
- The original board can be used as a visited structure.
- Temporary marking allows us to distinguish safe and unsafe cells.
- DFS and BFS can both solve reachability problems.
- Recursive DFS may require O(N × M) stack space in the worst case.

---

# 19. Practice Checklist

- [ ] Understand why boundary-connected O cells are safe.
- [ ] Explain why we start DFS from all four boundaries.
- [ ] Dry-run the solution on a 4 × 4 board.
- [ ] Implement the recursive DFS solution without looking at notes.
- [ ] Implement the iterative BFS alternative.
- [ ] Explain how temporary marking works.
- [ ] Explain why every cell is processed at most once.
- [ ] Compare this problem with Number of Enclaves.
- [ ] Practise the related connected-component problems.

---

# 20. Quick Revision

| Item | Answer |
|---|---|
| Problem | LeetCode 130 – Surrounded Regions |
| Pattern | Boundary DFS |
| Graph type | Undirected grid graph |
| Starting points | All boundary cells containing O |
| Safe cells | O cells connected to the boundary |
| Surrounded cells | O cells not connected to the boundary |
| Visited mechanism | Temporary marker `'b'` |
| Final conversion | `b → O`, remaining `O → X` |
| Time Complexity | O(N × M) |
| Auxiliary Space | O(N × M) |

**Most important insight:**

Instead of finding the regions that are surrounded, find the regions that are connected to the boundary.

Everything else must be surrounded.