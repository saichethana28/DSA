# LeetCode 547 – Number of Provinces

**Topic:** Graphs | DFS | Connected Components | Adjacency Matrix

**Difficulty:** Medium

**Problem Link:** https://leetcode.com/problems/number-of-provinces/

---

## 1. Problem Statement

We are given an `n x n` matrix called `isConnected`, where:

- `isConnected[i][j] = 1` means city `i` and city `j` are directly connected.
- `isConnected[i][j] = 0` means they are not directly connected.

A province is a group of directly or indirectly connected cities, with no connection to cities outside that group.

Return the total number of provinces.

### Example 1

**Input:**

```cpp
isConnected = {
    {1, 1, 0},
    {1, 1, 0},
    {0, 0, 1}
};
```

**Graph representation:**

```text
    0 -------- 1

    2
```

**Output:**

```text
2
```

**Explanation:**

- City 0 and City 1 are connected, forming one province.
- City 2 is isolated, forming another province.

Therefore, the total number of provinces is `2`.

### Example 2

**Input:**

```cpp
isConnected = {
    {1, 0, 0},
    {0, 1, 0},
    {0, 0, 1}
};
```

**Output:**

```text
3
```

Each city is isolated, so there are three provinces.

---

## 2. Interview Approach – Understand Before Coding

Before writing code, clarify the problem with the interviewer.

### Questions to ask

1. Is the graph undirected?

   Yes. The adjacency matrix is symmetric.

2. Can a city be connected indirectly through another city?

   Yes. If city A is connected to B and B is connected to C, all three belong to the same province.

3. Can there be isolated cities?

   Yes. An isolated city itself forms a province.

4. Are the cities represented using 0-based indexing?

   Yes. The matrix indices range from `0` to `n-1`.

5. Do we need to return the actual groups or just the count?

   Only the total number of provinces.

### Restating the problem

"We are given an adjacency matrix representing an undirected graph. We need to count the number of connected components in that graph. Each connected component represents one province."

This is the key observation.

---

## 3. Important Graph Concepts

### What is a province?

A province is a connected component of an undirected graph.

A connected component is a maximal group of vertices where every vertex is reachable from every other vertex in that group.

### What is an adjacency matrix?

An adjacency matrix represents graph connections using a 2D array.

For example:

```text
    0  1  2

0   1  1  0
1   1  1  0
2   0  0  1
```

Interpretation:

- Row 0: City 0 is connected to cities 0 and 1.
- Row 1: City 1 is connected to cities 0 and 1.
- Row 2: City 2 is connected only to itself.

Since this is an undirected graph:

```cpp
isConnected[i][j] == isConnected[j][i]
```

### Core observation

Every time we find an unvisited city, it belongs to a new connected component.

We:
1. Increment the province count.
2. Run DFS or BFS from that city.
3. Mark all reachable cities as visited.
4. Continue checking the remaining cities.

---

# 4. Approach 1 – Brute Force

### Intuition

We can consider every possible pair of cities and determine which cities are directly connected.

However, simply checking direct connections is not sufficient because provinces can contain indirectly connected cities.

A brute-force way to solve the problem is to explore every possible path or repeatedly check reachability between cities. This is unnecessary because graph traversal already handles the connectivity efficiently.

**Interview note:** There is no need to enumerate all possible paths. We should use DFS or BFS to explore each connected component.

---

# 5. Approach 2 – Optimal DFS Using Adjacency Matrix

<badge color="success">Recommended solution</badge>

### Intuition

The input itself is an adjacency matrix, so we do not need to construct another graph.

We can directly use DFS on the matrix.

For every city:

- If it is already visited, it belongs to a previously discovered province.
- If it is not visited, we have discovered a new province.
- Increment the count and perform DFS to visit all cities connected to it.

### Algorithm

1. Get the number of cities `n`.
2. Create a visited array of size `n`, initially filled with zeroes.
3. Initialise `count = 0`.
4. Iterate through all cities from `0` to `n-1`.
5. If the current city is unvisited:
   - Increment `count`.
   - Call DFS on the current city.
6. Inside DFS:
   - Mark the current city as visited.
   - Iterate through all possible neighbours.
   - If a neighbour is connected and unvisited, recursively call DFS.
7. Return `count`.

### C++ Code

```cpp
class Solution {
public:
    void dfs(int node, vector<int>& visited,
             vector<vector<int>>& isConnected) {

        visited[node] = 1;

        for (int j = 0; j < isConnected.size(); j++) {

            if (isConnected[node][j] && !visited[j]) {
                dfs(j, visited, isConnected);
            }
        }
    }

    int findCircleNum(vector<vector<int>>& isConnected) {

        int n = isConnected.size();

        vector<int> visited(n, 0);

        int count = 0;

        for (int i = 0; i < n; i++) {

            if (!visited[i]) {

                count++;

                dfs(i, visited, isConnected);
            }
        }

        return count;
    }
};
```

### Dry Run

Consider:

```cpp
isConnected = {
    {1, 1, 0, 0, 0},
    {1, 1, 0, 0, 0},
    {0, 0, 1, 1, 0},
    {0, 0, 1, 1, 0},
    {0, 0, 0, 0, 1}
};
```

Graph representation:

```text
Component 1:

    0 -------- 1


Component 2:

    2 -------- 3


Component 3:

    4
```

Initial state:

```text
visited = [0, 0, 0, 0, 0]
count = 0
```

**Step 1: Start from city 0**

City 0 is unvisited.

```text
count = 1
```

Call `dfs(0)`.

- Mark city 0 visited.
- Check its neighbours.
- City 1 is connected and unvisited.
- Call `dfs(1)`.
- Mark city 1 visited.
- No more unvisited neighbours.

```text
visited = [1, 1, 0, 0, 0]
count = 1
```

**Step 2: Check city 1**

City 1 is already visited.

Skip it.

**Step 3: Check city 2**

City 2 is unvisited.

```text
count = 2
```

Call `dfs(2)`.

- Mark city 2 visited.
- City 3 is connected and unvisited.
- Call `dfs(3)`.
- Mark city 3 visited.

```text
visited = [1, 1, 1, 1, 0]
count = 2
```

**Step 4: Check city 3**

Already visited. Skip it.

**Step 5: Check city 4**

City 4 is unvisited.

```text
count = 3
```

Call `dfs(4)`.

- Mark city 4 visited.
- No other city is connected to it.

```text
visited = [1, 1, 1, 1, 1]
count = 3
```

All cities have been visited.

**Final Answer:**

```text
3
```

### Complexity Analysis

Let `N` be the number of cities.

| Operation | Complexity |
|---|---|
| Create visited array | O(N) |
| Outer loop | O(N) |
| Scan adjacency matrix during DFS | O(N²) overall |
| Total time complexity | **O(N²)** |
| Visited array | O(N) |
| Recursive call stack | O(N) |
| Total auxiliary space | **O(N)** |

Why is DFS O(N²)?

- Every city is visited exactly once.
- For every visited city, we scan its entire adjacency-matrix row.
- Each row contains N entries.

Therefore:

\[
O(N \times N) = O(N^2)
\]

---

# 6. Approach 3 – DFS Using Adjacency List

### Intuition

Another way is to convert the adjacency matrix into an adjacency list.

For every connection between two cities, add an edge in both directions because the graph is undirected.

Then perform DFS to count connected components.

### Algorithm

1. Create an adjacency list.
2. Convert the adjacency matrix into an adjacency list.
3. Create a visited array.
4. Iterate through every city.
5. If a city is unvisited:
   - Increment the province count.
   - Start DFS from that city.
6. During DFS, visit all unvisited neighbours.
7. Return the province count.

### C++ Code

```cpp
class Solution {
public:
    void dfs(int node, vector<int>& visited,
             vector<vector<int>>& adj) {

        if (visited[node]) {
            return;
        }

        visited[node] = 1;

        for (int neighbour : adj[node]) {
            dfs(neighbour, visited, adj);
        }
    }

    int findCircleNum(vector<vector<int>>& isConnected) {

        int n = isConnected.size();

        vector<vector<int>> adj(n);

        // Convert adjacency matrix into adjacency list
        for (int i = 0; i < n; i++) {

            for (int j = i + 1; j < n; j++) {

                if (isConnected[i][j]) {

                    adj[i].push_back(j);
                    adj[j].push_back(i);
                }
            }
        }

        vector<int> visited(n, 0);

        int count = 0;

        for (int i = 0; i < n; i++) {

            if (!visited[i]) {

                count++;

                dfs(i, visited, adj);
            }
        }

        return count;
    }
};
```

### Why do we use `j = i + 1`?

The adjacency matrix is symmetric.

For example:

```text
isConnected[0][1] = 1
isConnected[1][0] = 1
```

If we iterate over the entire matrix and add both directions, we insert duplicate edges.

Using:

```cpp
for (int j = i + 1; j < n; j++)
```

ensures that each undirected connection is processed only once.

### Complexity Analysis

Let:
- N = number of cities.
- E = number of undirected edges.

| Operation | Complexity |
|---|---|
| Build adjacency list | O(N²) |
| DFS traversal | O(N + E) |
| Total time | **O(N²)** |
| Adjacency list | O(N + E) |
| Visited array and recursion stack | O(N) |

Total auxiliary space:

\[
O(N + E)
\]

The adjacency list requires additional memory, so for this particular problem, directly using the adjacency matrix is simpler.

---

# 7. Approach Comparison

| Parameter | DFS with Matrix | DFS with List |
|---|---|---|
| Graph representation | Adjacency matrix | Adjacency list |
| Extra graph construction | Not required | Required |
| Traversal | DFS | DFS |
| Time complexity | O(N²) | O(N²) overall |
| Auxiliary space | O(N) | O(N + E) |
| Code simplicity | Simpler | Slightly longer |
| Recommended here | Yes | Alternative |

**Best choice:** DFS directly on the adjacency matrix.

The input is already in matrix form, so converting it into an adjacency list does not improve the overall time complexity.

---

# 8. BFS Alternative

The same problem can also be solved using BFS.

### Intuition

Instead of recursively exploring connected cities, use a queue to explore them level by level.

### C++ Code

```cpp
class Solution {
public:
    int findCircleNum(vector<vector<int>>& isConnected) {

        int n = isConnected.size();

        vector<int> visited(n, 0);

        int count = 0;

        for (int i = 0; i < n; i++) {

            if (!visited[i]) {

                count++;

                queue<int> q;

                q.push(i);
                visited[i] = 1;

                while (!q.empty()) {

                    int node = q.front();
                    q.pop();

                    for (int j = 0; j < n; j++) {

                        if (isConnected[node][j] && !visited[j]) {

                            visited[j] = 1;
                            q.push(j);
                        }
                    }
                }
            }
        }

        return count;
    }
};
```

### Complexity

- Time: O(N²)
- Auxiliary space: O(N)

Both BFS and DFS solve the problem efficiently.

---

# 9. Common Mistakes

### Mistake 1: Treating an adjacency matrix like a grid

Incorrect approach:

```cpp
dfs(i + 1, j);
dfs(i, j + 1);
```

This is grid traversal, not graph traversal.

Correct approach:

```cpp
for (int j = 0; j < n; j++) {
    if (isConnected[node][j] && !visited[j]) {
        dfs(j, visited, isConnected);
    }
}
```

### Mistake 2: Using a 2D visited array

Incorrect:

```cpp
vector<vector<int>> visited(n, vector<int>(n, 0));
```

We are visiting cities, not matrix cells.

Correct:

```cpp
vector<int> visited(n, 0);
```

### Mistake 3: Counting every connected pair as a province

For example:

```text
0 ---- 1 ---- 2
```

There are two edges but only one province.

We must count connected components, not edges.

### Mistake 4: Starting DFS from only city 0

If the graph is disconnected, starting from city 0 will not visit every city.

Always use an outer loop:

```cpp
for (int i = 0; i < n; i++) {
    if (!visited[i]) {
        count++;
        dfs(i, visited, isConnected);
    }
}
```

### Mistake 5: Incorrectly adding undirected edges twice

When converting a symmetric adjacency matrix into an adjacency list, use `j = i + 1` to process each connection once.

---

# 10. Interview Questions and Answers

### Q1. What is a province?

A province is a connected component of an undirected graph. Every city in a province is reachable from every other city in that province.

### Q2. Why do we use DFS?

DFS helps us visit all cities connected to a starting city. Once all reachable cities are visited, we know that we have completely explored one province.

### Q3. Why do we need a visited array?

To avoid visiting the same city repeatedly and to prevent infinite traversal when cycles exist.

### Q4. Why do we increment the count before calling DFS?

Because encountering an unvisited city means we have discovered a new connected component. DFS then visits all other cities belonging to that component.

### Q5. Why is the time complexity O(N²)?

The graph is represented by an N x N adjacency matrix. Each city we visit requires scanning its entire row, which contains N entries. Across all N cities, this gives O(N²).

### Q6. Can we solve this using BFS?

Yes. BFS also explores all cities belonging to one connected component. The overall time complexity remains O(N²).

### Q7. Can we solve this using Disjoint Set Union (DSU)?

Yes. Initially, each city belongs to its own set. For every direct connection, union the two cities. Finally, count the distinct connected components.

### Q8. What if all cities are connected?

The answer is `1`.

### Q9. What if no two different cities are connected?

The answer is `N`, because every city forms its own province.

### Q10. What is the difference between a connected component and a direct connection?

A direct connection is an edge between two vertices. A connected component is a group of vertices that are reachable from one another through one or more edges.

---

# 11. Important Edge Cases

| Input condition | Expected answer |
|---|---:|
| One city | 1 |
| All cities connected | 1 |
| Every city isolated | N |
| Multiple disconnected groups | Number of groups |
| Empty matrix | 0 |

---

# 12. How to Explain This in an Interview

### Step 1 – Identify the graph

"The given matrix represents an undirected graph where each city is a vertex and a connection between two cities is an edge."

### Step 2 – Identify the actual problem

"We need to find the number of connected components in this graph. Each connected component represents one province."

### Step 3 – Explain the approach

"I will use DFS with a visited array. I iterate through all cities. Whenever I encounter an unvisited city, I increment the province count and start DFS from it. DFS marks every city reachable from that city as visited."

### Step 4 – Explain complexity

"Since the graph is represented using an adjacency matrix, for every visited city, I scan its entire row. Therefore, the time complexity is O(N²). The visited array and recursive stack require O(N) auxiliary space."

### Step 5 – Conclude

"After processing all cities, the count gives us the total number of connected components, which is the number of provinces."

---

# 13. Key Takeaways

1. Number of Provinces is a connected-components problem.
2. A province is a connected component of an undirected graph.
3. The input is already an adjacency matrix.
4. DFS and BFS can both solve this problem.
5. Every unvisited city encountered in the outer loop represents a new province.
6. Use a 1D visited array because we are visiting vertices, not matrix cells.
7. Matrix-based DFS takes O(N²) time and O(N) auxiliary space.
8. Converting the matrix into an adjacency list is optional and unnecessary for this problem.

---

# 14. Practice Checklist

- [ ] Understand adjacency matrix representation.
- [ ] Explain connected components.
- [ ] Implement DFS using an adjacency matrix.
- [ ] Implement DFS using an adjacency list.
- [ ] Implement BFS using an adjacency matrix.
- [ ] Handle disconnected graphs.
- [ ] Explain why the outer loop is necessary.
- [ ] Explain O(N²) time complexity.
- [ ] Solve Number of Provinces independently.
- [ ] Try solving the same problem using DSU.

---

## Final Revision in 30 Seconds

**Problem:** Count the number of provinces.

**Observation:** Number of provinces = Number of connected components.

**Algorithm:**
1. Create a visited array.
2. Iterate through every city.
3. If unvisited, increment the count.
4. Run DFS to visit all reachable cities.
5. Return the count.

**Optimal solution:**

- Time: O(N²)
- Auxiliary space: O(N)

**One-line intuition:**

Every time we find an unvisited city, we have discovered a new province. DFS visits all cities belonging to that province.