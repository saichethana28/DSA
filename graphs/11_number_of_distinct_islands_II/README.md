# Distinct Islands – DFS + Coordinate Normalisation

**Topic:** Graphs | DFS | Grid Traversal | Connected Components | Hashing / Set

**Difficulty:** Medium

---

## 1. Problem Statement

You are given an `N × M` grid containing:

- `'L'` representing land.
- `'W'` representing water.

An island is a group of connected land cells. Cells are connected horizontally or vertically.

Two islands are considered identical if they have the same shape, regardless of their positions in the grid.

Return the number of distinct island shapes.

**Important:** In the standard Distinct Islands problem, only translation is ignored. Rotation and reflection are not considered identical.

---

## 2. Example

**Input:**

```cpp
grid = {
    {'L', 'L', 'W', 'W', 'W'},
    {'L', 'W', 'W', 'L', 'L'},
    {'W', 'W', 'W', 'L', 'W'}
};
```

**Output:**

```cpp
1
```

**Explanation:**

There are two islands.

First island coordinates:

```text
(0,0), (0,1), (1,0)
```

Second island coordinates:

```text
(1,3), (1,4), (2,3)
```

Although they are located at different positions, their shapes are identical.

Therefore, the number of distinct islands is `1`.

---

## 3. Understanding the Problem

Consider two islands:

```text
L L W W W
L W W L L
W W W L W
```

The first island is located near the top-left corner.

The second island is located near the right side.

Their absolute coordinates are different, but their relative arrangements are identical.

The key question is:

**How can we represent an island independently of its position?**

The answer is coordinate normalisation.

Instead of storing the original coordinates, subtract the starting cell's coordinates from every cell in the island.

This gives us a position-independent representation.

---

## 4. Interview Clarification Questions

Before solving, clarify:

1. Are diagonal connections allowed?
2. Should rotated islands be considered identical?
3. Should reflected islands be considered identical?
4. Can the grid contain no land cells?
5. Can we modify the original grid?

For the standard problem:

- Only four-directional connections are allowed.
- Translation is ignored.
- Rotation and reflection are not ignored.
- The grid can be modified to mark visited cells.

---

# 5. Brute Force Approach – Compare Island Shapes Directly

### Intuition

We can find every island using DFS and store its absolute coordinates.

Then compare every island with previously discovered islands by checking whether one can be translated to match another.

For example:

```text
Island 1: (0,0), (0,1), (1,0)

Island 2: (1,3), (1,4), (2,3)
```

We check whether subtracting a common offset from the second island produces the first island's coordinates.

### Algorithm

1. Traverse the grid.
2. Whenever an unvisited land cell is found, perform DFS.
3. Collect all absolute coordinates belonging to that island.
4. Compare the island with previously stored islands.
5. If an equivalent shape exists, do not count it again.
6. Otherwise, store it as a new distinct shape.

### Complexity

Let:

- N = number of rows.
- M = number of columns.
- K = number of islands.

Finding all islands takes O(N × M).

Comparing each new island with previously stored islands can require additional work proportional to the number and sizes of the islands.

A straightforward comparison-based implementation can take O(K × N × M) in the worst case.

This approach works, but we can simplify shape comparison using coordinate normalisation and a set.

---

# 6. Optimal Approach – DFS + Coordinate Normalisation + Set

## Core Intuition

Two islands are identical if their relative coordinates are identical.

Suppose an island contains these cells:

```text
(2,3), (2,4), (3,3)
```

Its starting cell is `(2,3)`.

Subtract the starting coordinates from every cell:

```text
(2-2, 3-3) = (0,0)
(2-2, 4-3) = (0,1)
(3-2, 3-3) = (1,0)
```

Normalised representation:

```text
(0,0), (0,1), (1,0)
```

Now consider another identical island:

```text
(7,8), (7,9), (8,8)
```

Its starting cell is `(7,8)`.

Normalised representation:

```text
(0,0), (0,1), (1,0)
```

Both islands have the same representation.

Therefore, we can use a `set` to store unique island shapes.

---

## 7. Algorithm

### Step 1: Traverse the grid

Use two nested loops to visit every cell.

Whenever we find an unvisited land cell `'L'`, we have discovered a new island.

### Step 2: Select a base coordinate

```cpp
pair<int,int> base = {i, j};
```

The first land cell found during traversal becomes the reference point for that island.

### Step 3: Perform DFS

Explore all four directions:

- Right
- Down
- Up
- Left

For every land cell:

1. Mark it as visited by changing `'L'` to `'W'`.
2. Calculate its relative coordinates.
3. Store those coordinates in a vector.
4. Continue DFS.

### Step 4: Normalise coordinates

```cpp
v.push_back({
    i - base.first,
    j - base.second
});
```

This makes the representation independent of the island's position.

### Step 5: Insert the shape into a set

```cpp
st.insert(v);
```

The set stores only unique coordinate vectors.

### Step 6: Return the number of distinct shapes

```cpp
return st.size();
```

---

# 8. Optimal C++ Implementation – DFS

This is my implementation.

```cpp
class Solution {
public:

    void dfs(int i, int j,
             pair<int,int>& base,
             vector<vector<char>>& grid,
             vector<pair<int,int>>& v) {

        // Base condition
        if (i < 0 || i >= grid.size() ||
            j < 0 || j >= grid[0].size() ||
            grid[i][j] != 'L') {
            return;
        }

        // Mark as visited
        grid[i][j] = 'W';

        // Store relative coordinates
        v.push_back({
            i - base.first,
            j - base.second
        });

        // Explore four directions
        dfs(i, j + 1, base, grid, v);
        dfs(i + 1, j, base, grid, v);
        dfs(i - 1, j, base, grid, v);
        dfs(i, j - 1, base, grid, v);
    }

    int distinctIslands(vector<vector<char>>& grid) {

        if (grid.empty() || grid[0].empty()) {
            return 0;
        }

        int n = grid.size();
        int m = grid[0].size();

        set<vector<pair<int,int>>> st;

        for (int i = 0; i < n; i++) {
            for (int j = 0; j < m; j++) {

                if (grid[i][j] == 'L') {

                    vector<pair<int,int>> v;

                    pair<int,int> base = {i, j};

                    dfs(i, j, base, grid, v);

                    st.insert(v);
                }
            }
        }

        return st.size();
    }
};
```

---

# 9. Detailed Dry Run

Consider:

```cpp
grid = {
    {'L', 'L', 'W', 'W', 'W'},
    {'L', 'W', 'W', 'L', 'L'},
    {'W', 'W', 'W', 'L', 'W'}
};
```

### Step 1: Find the first island

The first land cell is `(0,0)`.

Therefore:

```cpp
base = {0,0};
```

DFS explores:

```text
(0,0)
(0,1)
(1,0)
```

For every cell, calculate relative coordinates.

| Original coordinate | Relative coordinate |
|---|---|
| (0,0) | (0,0) |
| (0,1) | (0,1) |
| (1,0) | (1,0) |

First island representation:

```cpp
{
    {0,0},
    {0,1},
    {1,0}
}
```

Insert it into the set.

### Step 2: Find the second island

Continue traversing the grid.

The next unvisited land cell is `(1,3)`.

Therefore:

```cpp
base = {1,3};
```

DFS explores:

```text
(1,3)
(1,4)
(2,3)
```

Calculate relative coordinates.

| Original coordinate | Relative coordinate |
|---|---|
| (1,3) | (0,0) |
| (1,4) | (0,1) |
| (2,3) | (1,0) |

Second island representation:

```cpp
{
    {0,0},
    {0,1},
    {1,0}
}
```

### Step 3: Insert into the set

The set already contains:

```cpp
{
    {0,0},
    {0,1},
    {1,0}
}
```

The second island has the same representation.

Therefore, the set does not insert a duplicate.

### Step 4: Return the answer

```cpp
return st.size();
```

The set contains only one unique shape.

**Final Answer:**

```cpp
1
```

---

# 10. Understanding the Most Important Code

## A. Why do we use a base coordinate?

```cpp
pair<int,int> base = {i, j};
```

The base coordinate is the starting cell of the current island.

It acts as the reference point for normalising all other coordinates.

Without it, identical islands at different positions would have different representations.

## B. Why do we subtract the base coordinates?

```cpp
v.push_back({
    i - base.first,
    j - base.second
});
```

This converts absolute coordinates into relative coordinates.

For example:

```text
Absolute coordinates:
(5,7), (5,8), (6,7)

Base:
(5,7)

Relative coordinates:
(0,0), (0,1), (1,0)
```

The position of the island no longer matters.

## C. Why do we mark land as water?

```cpp
grid[i][j] = 'W';
```

This marks the current cell as visited.

It prevents DFS from visiting the same cell repeatedly.

It also eliminates the need for a separate visited matrix.

## D. Why do we use a vector?

```cpp
vector<pair<int,int>> v;
```

The vector stores the relative coordinates of all cells belonging to one island.

The complete vector represents that island's shape.

## E. Why do we use a set?

```cpp
set<vector<pair<int,int>>> st;
```

A set stores unique elements.

If two islands produce identical coordinate vectors, only one copy is stored.

The set uses lexicographical comparison to compare vectors.

---

# 11. Complexity Analysis

Let:

- N = number of rows.
- M = number of columns.
- K = number of islands.

### Time Complexity

**Grid traversal:**

Every cell is checked once.

O(N × M)

**DFS traversal:**

Every land cell is visited exactly once because we mark it as water immediately.

O(N × M)

**Set insertion:**

Each island contributes a vector containing its relative coordinates.

Comparing two vectors can take time proportional to their lengths.

In the worst case, there can be O(N × M) islands, each containing one cell. Set operations can therefore introduce an additional logarithmic factor.

A safe worst-case upper bound for this implementation is:

**O(N × M × log(N × M))**

The DFS and grid traversal themselves take O(N × M).

### Space Complexity

The coordinate vectors collectively store at most N × M coordinates.

The set also stores the unique island representations.

The recursive DFS stack can reach O(N × M) in the worst case.

**Auxiliary Space Complexity: O(N × M)**

---

# 12. Common Mistakes

### Mistake 1: Storing absolute coordinates

Incorrect approach:

```cpp
v.push_back({i, j});
```

Identical islands at different positions would have different representations.

Correct approach:

```cpp
v.push_back({
    i - base.first,
    j - base.second
});
```

### Mistake 2: Forgetting to mark visited cells

Without marking visited cells, DFS can repeatedly visit the same land cells.

Correct approach:

```cpp
grid[i][j] = 'W';
```

### Mistake 3: Using the wrong base coordinate

Every island must have its own base coordinate.

Do not reuse the base coordinate from the previous island.

### Mistake 4: Forgetting to clear the vector

Every newly discovered island needs a fresh vector.

Correct approach:

```cpp
vector<pair<int,int>> v;
```

Declare it inside the condition where a new island is discovered.

### Mistake 5: Assuming rotation and reflection are ignored

Coordinate normalisation by translation alone does not make rotated or reflected islands identical.

The standard problem considers only translation.

### Mistake 6: Not handling an empty grid

Before accessing `grid[0]`, check:

```cpp
if (grid.empty() || grid[0].empty()) {
    return 0;
}
```

---

# 13. Interview Questions and Answers

**Q1. What is the main idea behind this problem?**

Represent each island using coordinates relative to its starting cell. Identical shapes produce identical relative coordinate vectors.

**Q2. Why do we subtract the base coordinates?**

To eliminate the effect of the island's absolute position.

**Q3. Why do we use a set?**

To automatically maintain only unique island representations.

**Q4. Why do we use DFS?**

DFS helps explore every cell belonging to one connected island.

**Q5. Can BFS solve this problem?**

Yes. BFS can collect all island coordinates. We apply the same coordinate normalisation before inserting the shape into the set.

**Q6. Does this solution consider rotated islands identical?**

No. Only translation is normalised. Rotation and reflection are treated as different shapes.

**Q7. Can we use a separate visited matrix?**

Yes. Instead of changing `'L'` to `'W'`, we can maintain a separate visited matrix.

**Q8. Why is the DFS traversal O(N × M)?**

Every land cell is visited exactly once. Water cells are checked during traversal but are never recursively explored.

**Q9. What is the purpose of `vector<pair<int,int>>`?**

It stores the relative coordinates of all cells belonging to one island.

**Q10. What does `set<vector<pair<int,int>>>` store?**

It stores unique island shapes, where each shape is represented by a vector of relative coordinates.

---

# 14. MAANG-Level Follow-Up Questions

## Follow-up 1: What if rotated islands should also be considered identical?

We need to generate normalised representations for all rotations of an island.

For each cell `(x,y)`, possible transformations include:

```text
(x, y)
(x, -y)
(-x, y)
(-x, -y)
(y, x)
(y, -x)
(-y, x)
(-y, -x)
```

For each transformation:

1. Transform all coordinates.
2. Shift the minimum row and column coordinates to zero.
3. Sort the coordinates.
4. Compare the resulting canonical representations.

Choose the lexicographically smallest representation as the canonical shape.

## Follow-up 2: What if reflection should also be considered identical?

Generate reflected coordinate representations in addition to rotations.

Then select a canonical representation among all valid transformations.

## Follow-up 3: Can we use hashing instead of a set?

Yes.

We can use `unordered_set` with a custom hash function for the coordinate vector.

This can provide average O(1) set lookup, but we must implement hashing carefully and still handle hash collisions through equality comparison.

## Follow-up 4: Can we use BFS instead of DFS?

Yes.

The island representation does not depend on whether DFS or BFS is used, provided the traversal order is consistent.

If using BFS, collect the relative coordinates in the order cells are discovered.

## Follow-up 5: Why does traversal order matter?

Suppose two islands have identical shapes.

If we traverse both using the same direction order, their relative coordinate vectors will be generated in the same order.

If traversal order differs, identical sets of coordinates could produce different vectors.

An alternative is to sort each coordinate vector before inserting it into the set.

---

# 15. Interview Explanation Script

"I would solve this problem using DFS and coordinate normalisation.

First, I traverse the grid. Whenever I find an unvisited land cell, I start DFS to explore the complete island.

For every cell visited during DFS, I subtract the starting cell's coordinates from its absolute coordinates. This gives me relative coordinates, which represent the island's shape independently of its position.

I store all relative coordinates in a vector. Once DFS finishes, I insert that vector into a set.

Since a set stores only unique elements, identical islands are automatically counted once.

I also mark visited land cells by changing them to water, so I don't need a separate visited matrix.

The grid traversal and DFS take O(N × M) time. Set insertion adds comparison overhead, and the auxiliary space is O(N × M) in the worst case."

---

# 16. What I Learned ⭐

- A grid can be represented as an undirected graph.
- DFS can identify connected components.
- Every island is a connected component of land cells.
- Absolute coordinates depend on the island's position.
- Relative coordinates make island representations position-independent.
- Coordinate normalisation is useful for shape-comparison problems.
- A set can automatically eliminate duplicate representations.
- A fixed DFS direction order gives consistent coordinate sequences.
- Translation, rotation and reflection are different types of geometric transformations.

---

# 17. Practice Checklist

- [ ] Explain why absolute coordinates cannot identify island shapes.
- [ ] Understand coordinate normalisation.
- [ ] Dry-run two identical islands at different positions.
- [ ] Implement DFS without looking at notes.
- [ ] Implement the BFS alternative.
- [ ] Explain why a fixed traversal order matters.
- [ ] Explain the purpose of the set.
- [ ] Understand how to extend the solution for rotations and reflections.
- [ ] Compare this problem with Number of Islands.

---

# 18. Quick Revision

| Item | Answer |
|---|---|
| Problem | Distinct Islands |
| Pattern | DFS + Coordinate Normalisation |
| Graph type | Undirected Grid Graph |
| Traversal | DFS |
| Starting point | First unvisited land cell |
| Visited mechanism | Change `'L'` to `'W'` |
| Shape representation | Relative coordinates |
| Base coordinate | First cell of the island |
| Duplicate removal | Set |
| Time for traversal | O(N × M) |
| Worst-case time including set comparisons | O(N × M × log(N × M)) |
| Auxiliary Space | O(N × M) |

**Most important insight:**

Two islands can be at different positions but still have the same shape.

Subtract the starting coordinates from every cell to get a position-independent representation.

**Remember:**

`Absolute Coordinates → Relative Coordinates → Set → Distinct Shapes`