# Graph Representation in C++

## 1. Introduction

A graph consists of:
- **V (Vertices):** Number of nodes.
- **E (Edges):** Number of connections between nodes.

Before applying graph algorithms such as BFS, DFS and shortest-path algorithms, we need to store the graph in memory.

There are two primary ways to represent a graph:

1. Adjacency Matrix
2. Adjacency List

---

## 2. Understanding Graph Input

In most graph problems, the input is provided in the following format:

- First line: Number of vertices (N) and number of edges (M).
- Next M lines: Each line contains two vertices representing an edge.

Example:

```text
5 6
1 2
1 3
2 4
2 5
3 4
4 5
```

Here:
- N = 5 vertices.
- M = 6 edges.
- Each pair represents a connection between two vertices.

**Important:** The input does not necessarily follow any particular order.

### Example Graph

```text
        1
       / \
      2   3
     / \ /
    5---4
```

The graph is undirected and unweighted.

---

# 3. Adjacency Matrix

## Concept

An adjacency matrix is a 2D array used to represent connections between vertices.

For a graph containing N vertices, we create a matrix of size:

\[
N \times N
\]

The value at `adj[i][j]` represents whether an edge exists between vertex i and vertex j.

- `1` → Edge exists.
- `0` → Edge does not exist.

### Example

Consider the graph:

```text
1 --- 2
|     |
3 --- 4
```

Edges:
- 1 — 2
- 1 — 3
- 2 — 4
- 3 — 4

Adjacency Matrix:

| Node | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| 1 | 0 | 1 | 1 | 0 |
| 2 | 1 | 0 | 0 | 1 |
| 3 | 1 | 0 | 0 | 1 |
| 4 | 0 | 1 | 1 | 0 |

### How to Build an Adjacency Matrix

For every edge `(u, v)`:

```cpp
adj[u][v] = 1;
adj[v][u] = 1;
```

The second statement is necessary because the graph is undirected.

### C++ Implementation

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    int n, m;
    cin >> n >> m;

    vector<vector<int>> adj(n + 1, vector<int>(n + 1, 0));

    for (int i = 0; i < m; i++) {
        int u, v;
        cin >> u >> v;

        adj[u][v] = 1;
        adj[v][u] = 1;
    }

    // Print adjacency matrix
    for (int i = 1; i <= n; i++) {
        for (int j = 1; j <= n; j++) {
            cout << adj[i][j] << " ";
        }
        cout << endl;
    }

    return 0;
}
```

### Directed Graph Using Adjacency Matrix

For a directed edge:

\[
u \rightarrow v
\]

Only update:

```cpp
adj[u][v] = 1;
```

Do not update `adj[v][u]` unless the reverse edge also exists.

### Weighted Graph Using Adjacency Matrix

Instead of storing `1`, store the edge weight.

For an undirected weighted graph:

```cpp
adj[u][v] = wt;
adj[v][u] = wt;
```

For a directed weighted graph:

```cpp
adj[u][v] = wt;
```

### Complexity Analysis

| Operation | Complexity |
|---|---|
| Space | O(N²) |
| Building matrix | O(N² + M) |
| Checking whether an edge exists | O(1) |
| Finding all neighbours of a vertex | O(N) |

**Advantages**
- Easy to implement.
- Checking whether an edge exists takes O(1).
- Useful for dense graphs.

**Disadvantages**
- Requires O(N²) space.
- Wastes memory when the graph has very few edges.
- Finding all neighbours requires scanning an entire row.

---

# 4. Adjacency List

## Concept

An adjacency list stores the neighbours of every vertex.

It is generally implemented using:

```cpp
vector<vector<int>> adj;
```

Here:
- The outer vector represents all vertices.
- Each inner vector stores the neighbours of a particular vertex.

### Example

Consider the same graph:

```text
1 --- 2
|     |
3 --- 4
```

Adjacency List:

```text
1 -> 2, 3
2 -> 1, 4
3 -> 1, 4
4 -> 2, 3
```

Each vertex stores only the vertices directly connected to it.

### How to Build an Adjacency List

For every undirected edge `(u, v)`:

```cpp
adj[u].push_back(v);
adj[v].push_back(u);
```

Both statements are required because the graph is undirected.

### C++ Implementation

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    int n, m;
    cin >> n >> m;

    vector<vector<int>> adj(n + 1);

    for (int i = 0; i < m; i++) {
        int u, v;
        cin >> u >> v;

        adj[u].push_back(v);
        adj[v].push_back(u);
    }

    // Print adjacency list
    for (int i = 1; i <= n; i++) {
        cout << i << " -> ";

        for (auto it : adj[i]) {
            cout << it << " ";
        }

        cout << endl;
    }

    return 0;
}
```

### Directed Graph Using Adjacency List

For a directed edge:

\[
u \rightarrow v
\]

Only add:

```cpp
adj[u].push_back(v);
```

Do not add the reverse connection.

### Weighted Graph Using Adjacency List

For weighted graphs, we need to store both:
- Neighbour vertex.
- Weight of the edge.

We can use `pair<int, int>`.

Representation:

```cpp
vector<vector<pair<int, int>>> adj(n + 1);
```

For every weighted undirected edge `(u, v, wt)`:

```cpp
adj[u].push_back({v, wt});
adj[v].push_back({u, wt});
```

For a directed weighted edge:

```cpp
adj[u].push_back({v, wt});
```

Here:
- `first` represents the neighbouring vertex.
- `second` represents the edge weight.

### C++ Implementation: Weighted Graph

```cpp
#include <bits/stdc++.h>
using namespace std;

int main() {
    int n, m;
    cin >> n >> m;

    vector<vector<pair<int, int>>> adj(n + 1);

    for (int i = 0; i < m; i++) {
        int u, v, wt;
        cin >> u >> v >> wt;

        adj[u].push_back({v, wt});
        adj[v].push_back({u, wt});
    }

    // Print weighted adjacency list
    for (int i = 1; i <= n; i++) {
        cout << i << " -> ";

        for (auto it : adj[i]) {
            cout << "(" << it.first << ", " << it.second << ") ";
        }

        cout << endl;
    }

    return 0;
}
```

### Complexity Analysis

| Operation | Complexity |
|---|---|
| Space | O(N + M) |
| Building adjacency list | O(N + M) |
| Checking whether an edge exists | O(degree of vertex) |
| Finding all neighbours of a vertex | O(degree of vertex) |

**Advantages**
- Space efficient for sparse graphs.
- Stores only existing edges.
- Traversing the neighbours of a vertex is efficient.
- Commonly used in graph algorithms.

**Disadvantages**
- Checking whether a particular edge exists can take O(degree of vertex).
- Slightly more involved to implement than an adjacency matrix.

---

# 5. Difference Between Adjacency Matrix and Adjacency List

| Parameter | Adjacency Matrix | Adjacency List |
|---|---|---|
| Representation | 2D array | Array of vectors |
| Space | O(N²) | O(N + M) |
| Edge lookup | O(1) | O(degree of vertex) |
| Find neighbours | O(N) | O(degree of vertex) |
| Best suited for | Dense graphs | Sparse graphs |
| Memory usage | Higher for sparse graphs | Generally lower |
| Implementation | Simple | Simple |

### Which One Should We Use?

**Adjacency Matrix:**
- When the graph is dense.
- When frequent edge-existence checks are required.
- When the number of vertices is small.

**Adjacency List:**
- When the graph is sparse.
- When memory efficiency is important.
- When implementing BFS, DFS and most graph algorithms.

**Interview takeaway:** Adjacency lists are commonly preferred for graph problems because they avoid storing unnecessary connections.

---

# 6. Important Concepts to Remember

### 1. Undirected Graph

Every edge is stored in both directions.

```cpp
adj[u].push_back(v);
adj[v].push_back(u);
```

### 2. Directed Graph

Every edge is stored only in its given direction.

```cpp
adj[u].push_back(v);
```

### 3. Unweighted Graph

Store only the neighbouring vertex.

```cpp
vector<vector<int>> adj(n + 1);
```

### 4. Weighted Graph

Store the neighbouring vertex along with its weight.

```cpp
vector<vector<pair<int, int>>> adj(n + 1);
```

### 5. Zero-Based vs One-Based Indexing

If vertices are numbered from `0` to `N-1`:

```cpp
vector<vector<int>> adj(n);
```

If vertices are numbered from `1` to `N`:

```cpp
vector<vector<int>> adj(n + 1);
```

The extra position in one-based indexing is unused.

### 6. Self-Loops

A self-loop is an edge connecting a vertex to itself.

Example:

```text
1 → 1
```

In an adjacency matrix, it is represented by:

```cpp
adj[1][1] = 1;
```

### 7. Parallel Edges

Parallel edges are multiple edges connecting the same pair of vertices.

An adjacency list can store multiple entries for the same neighbour. A simple binary adjacency matrix only records whether a connection exists, unless a different representation is used to track multiplicity.

---

# 7. Common Interview Questions

**Q1. What are the two ways to represent a graph?**

Adjacency Matrix and Adjacency List.

**Q2. What is an adjacency matrix?**

A 2D matrix where `adj[i][j]` indicates whether an edge exists between vertices i and j.

**Q3. What is an adjacency list?**

A collection of lists where each vertex stores its neighbouring vertices.

**Q4. What is the space complexity of an adjacency matrix?**

O(N²).

**Q5. What is the space complexity of an adjacency list?**

O(N + M).

**Q6. Which representation is better for sparse graphs?**

Adjacency List, because it stores only existing edges.

**Q7. How do you represent an undirected graph?**

Store both directions of every edge.

**Q8. How do you represent a directed graph?**

Store only the given direction of every edge.

**Q9. How do you represent a weighted graph?**

Store the neighbour and its corresponding edge weight, commonly using `pair<int, int>` in C++.

**Q10. Why is adjacency list preferred in BFS and DFS?**

It allows us to visit only the actual neighbours of a vertex instead of scanning all possible vertices.

---

# 8. Revision Checklist

- [ ] Understand graph input format (N and M).
- [ ] Implement an adjacency matrix.
- [ ] Implement an adjacency list.
- [ ] Represent an undirected graph using a matrix.
- [ ] Represent a directed graph using a matrix.
- [ ] Represent an undirected graph using a list.
- [ ] Represent a directed graph using a list.
- [ ] Implement a weighted graph using an adjacency list.
- [ ] Understand zero-based and one-based indexing.
- [ ] Compare matrix and list complexities.
- [ ] Explain sparse and dense graphs.
- [ ] Explain why adjacency lists are commonly used in graph traversal.

---

# 9. Key Takeaways

1. Every graph contains vertices and edges.
2. Graphs can be represented using an adjacency matrix or adjacency list.
3. An adjacency matrix requires O(N²) space.
4. An adjacency list requires O(N + M) space.
5. Undirected graphs require storing both directions.
6. Directed graphs require storing only the given direction.
7. Weighted graphs require storing edge weights.
8. Adjacency lists are commonly used for BFS, DFS and other graph algorithms.

**Next Topic:** Graph Traversals – Breadth First Search (BFS) and Depth First Search (DFS).