# LeetCode 733 – Flood Fill

**Topic:** Graphs | DFS | BFS | Grid Traversal

**Difficulty:** Easy

**Problem Link:** https://leetcode.com/problems/flood-fill/

---

# 1. Problem Statement

You are given an image represented by an `m x n` integer grid, where:

- `image[i][j]` represents the colour of a pixel.
- `sr` represents the starting row.
- `sc` represents the starting column.
- `color` represents the new colour to apply.

Perform a flood fill starting from the pixel `(sr, sc)`.

To perform a flood fill:

1. Identify the original colour of the starting pixel.
2. Change the starting pixel to the new colour.
3. Change all four-directionally connected pixels having the same original colour.
4. Stop when you encounter a pixel with a different colour or reach the image boundary.

Return the modified image.

**Important:** Only horizontal and vertical connections are considered. Diagonal connections are not allowed.

## Example 1

**Input:**

```cpp
image = {
    {1, 1, 1},
    {1, 1, 0},
    {1, 0, 1}
};

sr = 1;
sc = 1;
color = 2;
```

**Output:**

```cpp
{
    {2, 2, 2},
    {2, 2, 0},
    {2, 0, 1}
}
```

**Explanation:**

The starting pixel `(1,1)` has colour `1`.

All four-directionally connected pixels with colour `1` are changed to colour `2`.

The bottom-right pixel remains unchanged because it is not connected to the starting region.

## Example 2

**Input:**

```cpp
image = {
    {0, 0, 0},
    {0, 0, 0}
};

sr = 0;
sc = 0;
color = 0;
```

**Output:**

```cpp
{
    {0, 0, 0},
    {0, 0, 0}
}
```

**Explanation:**

The original colour and target colour are both `0`. Therefore, the image remains unchanged.

---

# 2. Interview Approach – Understand Before Coding

Before writing code, clarify the problem.

## Questions to ask

1. Are diagonal connections allowed?

   No. Only four-directional connections are allowed.

2. Should we change all pixels in the image having the same colour?

   No. We only change pixels connected to the starting pixel.

3. What happens when a neighbouring pixel has a different colour?

   We stop exploring in that direction.

4. What if the original colour is already equal to the target colour?

   Return the original image without performing DFS or BFS.

5. Can we modify the original image?

   Yes. The problem expects the modified image to be returned.

## Restating the problem

"We are given a 2D grid representing pixel colours and a starting position. We need to recolour the entire connected region containing the starting pixel, where all pixels in that region have the same original colour."

## Key observation

This is a **connected component traversal problem on a 2D grid**.

We can use DFS or BFS to explore all connected pixels having the same original colour.

---

# 3. Understanding Grid Traversal

For a cell `(i, j)`, its four possible neighbours are:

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
dfs(i - 1, j, color, pixel, image); // Up
dfs(i + 1, j, color, pixel, image); // Down
dfs(i, j + 1, color, pixel, image); // Right
dfs(i, j - 1, color, pixel, image); // Left
```

---

# 4. Approach 1 – Brute Force

### Intuition

A straightforward approach would be to scan the entire image and identify pixels having the same colour as the starting pixel.

However, this is not sufficient.

We must change only the pixels connected to the starting position, not every pixel with the same colour.

For example:

```text
1 1 0 0
0 0 0 1
1 1 0 1
```

If we start at `(0,0)`, only the first two connected pixels should be recoloured.

The disconnected pixels with colour `1` must remain unchanged.

Therefore, we need a traversal algorithm to identify the connected region.

**Interview note:** DFS or BFS is the natural solution because it explores the entire connected region without repeatedly checking unrelated pixels.

---

# 5. Approach 2 – Optimal DFS by Modifying the Image

<badge color="success">Recommended solution</badge>

## Intuition

We can use DFS to explore all connected pixels having the same original colour.

Instead of maintaining a separate visited matrix, we can directly modify the image.

Whenever we visit a pixel:

1. Change its colour to the target colour.
2. Explore its four neighbours.
3. Continue only if a neighbour has the original colour.

Once a pixel is recoloured, it no longer matches the original colour. Therefore, it will not be visited again.

### Important observation

We must store the original colour before starting DFS.

```cpp
int pixel = image[sr][sc];
```

Why?

Because we modify the image during DFS. We need the original colour to determine which neighbouring pixels belong to the same connected region.

## Algorithm

1. Get the original colour of the starting pixel.
2. If the original colour equals the target colour, return the image.
3. Call DFS from `(sr, sc)`.
4. Inside DFS:
   - Check whether the current coordinates are out of bounds.
   - Check whether the current pixel has a different colour from the original colour.
   - If either condition is true, return.
   - Change the current pixel to the target colour.
   - Explore all four directions.
5. Return the modified image.

## C++ Implementation

```cpp
class Solution {
public:
    void dfs(int i, int j, int color, int pixel,
             vector<vector<int>>& image) {

        // Base conditions
        if (i < 0 || i >= image.size() ||
            j < 0 || j >= image[0].size() ||
            image[i][j] != pixel) {

            return;
        }

        // Recolour current pixel
        image[i][j] = color;

        // Explore all four directions
        dfs(i - 1, j, color, pixel, image); // Up
        dfs(i + 1, j, color, pixel, image); // Down
        dfs(i, j + 1, color, pixel, image); // Right
        dfs(i, j - 1, color, pixel, image); // Left
    }

    vector<vector<int>> floodFill(vector<vector<int>>& image,
                                  int sr, int sc, int color) {

        int pixel = image[sr][sc];

        // Avoid unnecessary traversal
        if (pixel == color) {
            return image;
        }

        dfs(sr, sc, color, pixel, image);

        return image;
    }
};
```

## Dry Run

Consider:

```cpp
image = {
    {1, 1, 1},
    {1, 1, 0},
    {1, 0, 1}
};

sr = 1;
sc = 1;
color = 2;
```

### Step 1: Identify original colour

```cpp
int pixel = image[1][1];
```

Therefore:

```text
pixel = 1
color = 2
```

Initial image:

```text
1 1 1
1 1 0
1 0 1
```

### Step 2: Start DFS from (1,1)

Change:

```text
image[1][1] = 2
```

Image:

```text
1 1 1
1 2 0
1 0 1
```

### Step 3: Explore neighbouring pixels

DFS explores four directions.

**Up: (0,1)**

Original colour is `1`.

Change `1 → 2`.

**Down: (2,1)**

Pixel is `0`.

Stop this direction.

**Right: (1,2)**

Pixel is `0`.

Stop this direction.

**Left: (1,0)**

Original colour is `1`.

Change `1 → 2`.

Continue exploring its neighbours.

**From (1,0):**

- Up `(0,0)` has colour `1`, so recolour it.
- Left and down are either out of bounds or already recoloured.

**From (0,0):**

- Right `(0,1)` has already been recoloured.
- Other directions are invalid or already visited.

**From (0,1):**

- Right `(0,2)` has colour `1`, so recolour it.

**From (0,2):**

- Down `(1,2)` is water.
- Other neighbours are already recoloured or outside the grid.

**From (1,0):**

- Down `(2,0)` has colour `1`, so recolour it.

The DFS is now complete.

### Final image

```text
2 2 2
2 2 0
2 0 1
```

**Output:**

```cpp
{
    {2, 2, 2},
    {2, 2, 0},
    {2, 0, 1}
}
```

---

# 6. Important Edge Case – Original Colour Equals Target Colour

Consider:

```cpp
image = {
    {1, 1, 1},
    {1, 1, 0},
    {1, 0, 1}
};

sr = 0;
sc = 0;
color = 1;
```

Here:

```cpp
pixel = image[0][0]; // 1
color = 1;
```

The original colour and target colour are equal.

If we start DFS without handling this case, recoloured pixels will still have the original colour.

This means DFS cannot distinguish between visited and unvisited pixels, potentially causing infinite recursion.

Therefore, we must write:

```cpp
if (pixel == color) {
    return image;
}
```

**Remember:** This condition is essential when using in-place recolouring as the visited mechanism.

---

# 7. Approach 3 – DFS Using a Visited Matrix

### Intuition

Instead of modifying the image to track visited pixels, we can create a separate visited matrix.

This preserves the original pixel values while DFS explores the connected region.

### Algorithm

1. Store the original colour.
2. Create a visited matrix.
3. If the original colour equals the target colour, return the image.
4. Start DFS from `(sr, sc)`.
5. In DFS:
   - Check boundaries.
   - Check whether the pixel matches the original colour.
   - Check whether it is already visited.
   - Mark it visited.
   - Recolour it.
   - Explore all four directions.
6. Return the modified image.

### C++ Implementation

```cpp
class Solution {
public:
    void dfs(int i, int j, int color, int pixel,
             vector<vector<int>>& image,
             vector<vector<int>>& visited) {

        if (i < 0 || i >= image.size() ||
            j < 0 || j >= image[0].size() ||
            image[i][j] != pixel ||
            visited[i][j]) {

            return;
        }

        visited[i][j] = 1;

        image[i][j] = color;

        dfs(i - 1, j, color, pixel, image, visited);
        dfs(i + 1, j, color, pixel, image, visited);
        dfs(i, j + 1, color, pixel, image, visited);
        dfs(i, j - 1, color, pixel, image, visited);
    }

    vector<vector<int>> floodFill(vector<vector<int>>& image,
                                  int sr, int sc, int color) {

        int pixel = image[sr][sc];

        if (pixel == color) {
            return image;
        }

        int n = image.size();
        int m = image[0].size();

        vector<vector<int>> visited(n, vector<int>(m, 0));

        dfs(sr, sc, color, pixel, image, visited);

        return image;
    }
};
```

### Complexity Analysis

Let:

- `N` = number of rows.
- `M` = number of columns.

| Complexity | Value |
|---|---|
| Time | O(N × M) |
| Visited matrix | O(N × M) |
| Recursive stack | O(N × M) worst case |
| Total auxiliary space | O(N × M) |

---

# 8. Approach 4 – BFS Using a Queue

### Intuition

We can also perform flood fill using BFS.

Instead of exploring pixels recursively, we use a queue to process connected pixels level by level.

### Algorithm

1. Store the original colour.
2. If original colour equals target colour, return the image.
3. Create a queue and insert the starting pixel.
4. Recolour the starting pixel immediately.
5. While the queue is not empty:
   - Remove the front pixel.
   - Check all four neighbours.
   - If a neighbour has the original colour:
     - Recolour it.
     - Insert it into the queue.
6. Return the modified image.

### C++ Implementation

```cpp
class Solution {
public:
    vector<vector<int>> floodFill(vector<vector<int>>& image,
                                  int sr, int sc, int color) {

        int n = image.size();
        int m = image[0].size();

        int pixel = image[sr][sc];

        if (pixel == color) {
            return image;
        }

        queue<pair<int, int>> q;

        q.push({sr, sc});

        // Mark visited immediately
        image[sr][sc] = color;

        int dr[] = {-1, 1, 0, 0};
        int dc[] = {0, 0, -1, 1};

        while (!q.empty()) {

            auto [row, col] = q.front();
            q.pop();

            for (int k = 0; k < 4; k++) {

                int nr = row + dr[k];
                int nc = col + dc[k];

                if (nr >= 0 && nr < n &&
                    nc >= 0 && nc < m &&
                    image[nr][nc] == pixel) {

                    image[nr][nc] = color;

                    q.push({nr, nc});
                }
            }
        }

        return image;
    }
};
```

### Complexity Analysis

- Time: O(N × M)
- Auxiliary space: O(N × M) worst case

The queue can contain up to O(N × M) pixels in the worst case.

---

# 9. Approach Comparison

| Parameter | DFS + Grid Modification | DFS + Visited Matrix | BFS |
|---|---|---|---|
| Traversal | Recursion | Recursion | Queue |
| Visited tracking | Recolour pixel | Separate matrix | Recolour pixel |
| Time | O(N × M) | O(N × M) | O(N × M) |
| Auxiliary space | O(N × M) worst case | O(N × M) | O(N × M) |
| Modifies input | Yes | Yes, for output | Yes |
| Main advantage | Simple, no visited matrix | Explicit visited tracking | No recursive call stack |
| Main disadvantage | Recursive stack | Extra matrix | Queue memory |

**Recommended:** DFS with in-place modification is a clean solution for this problem.

---

# 10. Common Mistakes

### Mistake 1: Forgetting to store the original colour

Incorrect:

```cpp
image[i][j] = color;

if (image[i][j] == pixel) {
    // Explore
}
```

Once the pixel is recoloured, its original value is lost.

Correct:

```cpp
int pixel = image[sr][sc];
```

Store the original colour before starting DFS.

### Mistake 2: Forgetting the same-colour edge case

Incorrect:

```cpp
dfs(sr, sc, color, pixel, image);
```

If `pixel == color`, in-place recolouring cannot mark a pixel as visited.

Correct:

```cpp
if (pixel == color) {
    return image;
}
```

### Mistake 3: Exploring only two directions

Incorrect:

```cpp
dfs(i + 1, j, color, pixel, image);
dfs(i, j + 1, color, pixel, image);
```

Correct: Explore all four directions.

### Mistake 4: Incorrect boundary conditions

Correct conditions:

```cpp
i < 0 || i >= image.size()
j < 0 || j >= image[0].size()
```

Valid indices range from `0` to `size() - 1`.

### Mistake 5: Recolouring every pixel with the same colour

We only recolour pixels connected to the starting position.

Disconnected regions with the same original colour must remain unchanged.

### Mistake 6: Forgetting to mark BFS cells when inserting them into the queue

Always recolour a pixel before pushing it into the queue. Otherwise, the same pixel could be inserted multiple times.

---

# 11. Important Interview Questions

### Q1. Why is Flood Fill a graph problem?

Each pixel can be considered a vertex. An edge exists between two pixels if they are adjacent horizontally or vertically.

Therefore, flood fill is a connected-component traversal problem.

### Q2. Why do we use DFS?

DFS explores all connected pixels that have the same original colour, starting from the given coordinates.

### Q3. Why do we store the original pixel colour?

Because the image is modified during traversal. We need the original colour to determine whether a neighbouring pixel belongs to the same connected region.

### Q4. Why do we check `pixel == color`?

If both colours are equal, recolouring does not change the pixel. In an in-place DFS, this means we cannot use recolouring to mark visited cells. The early return prevents unnecessary traversal and infinite recursion.

### Q5. Can we solve Flood Fill without a visited matrix?

Yes. We can recolour each visited pixel immediately. Its new colour ensures it will no longer match the original colour.

### Q6. Can BFS solve this problem?

Yes. BFS uses a queue to explore all connected pixels level by level.

### Q7. What is the difference between Number of Islands and Flood Fill?

| Number of Islands | Flood Fill |
|---|---|
| Counts connected land regions | Recolours a connected pixel region |
| Land is represented by `'1'` | Original pixel has a given colour |
| Water is represented by `'0'` | Different colours stop traversal |
| Returns island count | Returns modified image |
| DFS/BFS | DFS/BFS |

### Q8. What if diagonal connections are allowed?

We would need to explore eight directions instead of four.

### Q9. Can recursive DFS cause stack overflow?

Yes. A large connected region can create a deep recursive call stack. Iterative DFS or BFS can be used to avoid recursion-depth limitations.

---

# 12. Edge Cases

| Scenario | Expected behaviour |
|---|---|
| Single pixel | Recolour that pixel |
| Entire image has same colour | Recolour entire image |
| Original colour equals target colour | Return unchanged image |
| Starting pixel is surrounded by different colours | Recolour only starting pixel |
| Multiple disconnected regions have same colour | Recolour only the starting region |
| Starting pixel is at a corner | Check boundaries correctly |
| Starting pixel is at an edge | Explore only valid neighbours |

---

# 13. How to Explain This in an Interview

### Step 1 – Identify the problem

"We need to recolour all pixels connected to a given starting pixel, provided they have the same original colour."

### Step 2 – Identify the graph concept

"I can treat each pixel as a vertex, with edges connecting its four adjacent pixels. Therefore, I need to explore one connected component."

### Step 3 – Explain DFS

"I will store the original colour of the starting pixel and perform DFS. Whenever I visit a pixel with that original colour, I recolour it and recursively explore its four neighbours."

### Step 4 – Explain the edge case

"If the original colour is already equal to the target colour, I return immediately. Otherwise, recolouring cannot serve as a visited marker and may cause repeated traversal."

### Step 5 – Explain complexity

"Each connected pixel is processed once, and each DFS call checks four directions. Therefore, the time complexity is O(N × M). The recursive call stack can require O(N × M) space in the worst case."

### Step 6 – Conclude

"Once DFS completes, every pixel belonging to the starting connected region has been recoloured, and the modified image is returned."

---

# 14. Key Takeaways

1. Flood Fill is a connected-component traversal problem on a 2D grid.
2. Each pixel represents a vertex.
3. Only four-directional movement is allowed.
4. DFS and BFS can both solve the problem.
5. Store the original colour before starting DFS.
6. Recolouring can be used as a visited mechanism.
7. If original colour equals target colour, return immediately.
8. Disconnected pixels with the same original colour must remain unchanged.
9. Time complexity is O(N × M).
10. Recursive DFS can require O(N × M) stack space in the worst case.

---

# 15. Practice Checklist

- [ ] Implement recursive DFS.
- [ ] Implement iterative DFS using a stack.
- [ ] Implement BFS using a queue.
- [ ] Understand four-directional traversal.
- [ ] Handle the original-colour-equals-target-colour case.
- [ ] Solve Number of Islands.
- [ ] Solve Number of Provinces.
- [ ] Solve Max Area of Island.
- [ ] Solve Island Perimeter.
- [ ] Solve Number of Closed Islands.

---

# 16. Final Revision – 30 Seconds

**Problem:** Recolour all connected pixels having the same original colour.

**Observation:** Flood Fill is a connected-component problem.

**Algorithm:**

1. Store the original colour.
2. If original colour equals target colour, return.
3. Start DFS from the given coordinates.
4. Check boundaries and original colour.
5. Recolour the current pixel.
6. Explore all four directions.
7. Return the modified image.

**Complexity:**

- Time: O(N × M)
- Auxiliary space: O(N × M) worst case

**One-line intuition:**

Starting from the given pixel, DFS explores and recolours every four-directionally connected pixel having the same original colour.