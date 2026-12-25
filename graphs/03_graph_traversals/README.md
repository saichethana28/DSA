# Graph Traversals – BFS and DFS

## 1. Introduction

Graph traversal is the process of visiting vertices (nodes) of a graph in a systematic manner.

The two fundamental graph traversal algorithms are:

1. **Breadth-First Search (BFS)** – explores vertices level by level.
2. **Depth-First Search (DFS)** – explores as far as possible along a path before backtracking.

Both algorithms are used to explore graphs, find connected components, and solve several graph-related problems.

---

## 2. Breadth-First Search (BFS)

### 2.1 Concept

BFS explores a graph level by level.

It visits:
- First, the starting vertex.
- Then, all its immediate neighbours.
- Next, the neighbours of those vertices.
- Continues until all reachable vertices are visited.

**Data structure used:** Queue (FIFO – First In, First Out).

### 2.2 Algorithm

1. Create a `visited` array to track visited vertices.
2. Create an empty queue.
3. Mark the starting vertex as visited.
4. Push the starting vertex into the queue.
5. While the queue is not empty:
   - Remove the front element.
   - Add it to the traversal result.
   - Visit all its unvisited neighbours.
   - Mark each neighbour as visited and push it into the queue.
6. Return the traversal result.

### 2.3 C++ Implementation

```cpp
#include <bits/stdc++.h>
using namespace std;

vector<int> bfs(int V, vector<int> adj[]) {
    vector<int> visited(V, 0);
    vector<int> result;

    queue<int> q;

    // Start BFS from vertex 0
    visited[0] = 1;
    q.push(0);

    while (!q.empty()) {
        int node = q.front();
        q.pop();

        result.push_back(node);

        for (int neighbour : adj[node]) {
            if (!visited[neighbour]) {
                visited[neighbour] = 1;
                q.push(neighbour);
            }
        }
    }

    return result;
}
```

**Important:** This implementation traverses only the component reachable from vertex `0`.

### 2.4 Dry Run

Consider the following graph:

```text
        0
       / \
      1   2
     / \   \
    3   4   5
```

Assume the adjacency order is:

```text
0 -> 1, 2
1 -> 0, 3, 4
2 -> 0, 5
3 -> 1
4 -> 1
5 -> 2
```

Start BFS from vertex `0`.

| Step | Queue | Visited / Output |
|---|---|---|
| Initial | [0] | 0 |
| 1 | [1, 2] | 0 |
| 2 | [2, 3, 4] | 0, 1 |
| 3 | [3, 4, 5] | 0, 1, 2 |
| 4 | [4, 5] | 0, 1, 2, 3 |
| 5 | [5] | 0, 1, 2, 3, 4 |
| 6 | [] | 0, 1, 2, 3, 4, 5 |

**BFS Traversal:** `0 1 2 3 4 5`

The exact traversal order can change depending on the order of neighbours in the adjacency list.

### 2.5 Complexity Analysis

Let:
- V = number of vertices
- E = number of edges

| Operation | Complexity |
|---|---|
| Initialize visited array | O(V) |
| Visit each vertex | O(V) |
| Explore adjacency lists | O(E) |
| Total time | **O(V + E)** |
| Auxiliary space | **O(V)** |

The queue and visited array together require O(V) space.

---

## 3. Depth-First Search (DFS)

### 3.1 Concept

DFS explores a graph by going as deep as possible along one path before backtracking.

It visits:
- The starting vertex.
- One unvisited neighbour.
- Continues exploring that neighbour's unvisited neighbours.
- Backtracks when no unvisited neighbour remains.
- Repeats until all reachable vertices are visited.

**Data structure used:** Stack (LIFO – Last In, First Out).

DFS can be implemented using:
1. Recursion (implicit call stack).
2. An explicit stack (iterative DFS).

### 3.2 Algorithm – Recursive DFS

1. Create a `visited` array.
2. Start DFS from the required starting vertex.
3. Mark the current vertex as visited.
4. Add it to the traversal result.
5. Iterate through all its neighbours.
6. If a neighbour is not visited, recursively call DFS on it.
7. Continue until all reachable vertices are explored.

### 3.3 C++ Implementation – Recursive DFS

```cpp
#include <bits/stdc++.h>
using namespace std;

void dfsHelper(int node, vector<int> adj[],
               vector<int>& visited,
               vector<int>& result) {

    visited[node] = 1;
    result.push_back(node);

    for (int neighbour : adj[node]) {
        if (!visited[neighbour]) {
            dfsHelper(neighbour, adj, visited, result);
        }
    }
}

vector<int> dfs(int V, vector<int> adj[]) {
    vector<int> visited(V, 0);
    vector<int> result;

    // Start DFS from vertex 0
    dfsHelper(0, adj, visited, result);

    return result;
}
```

**Important:** This implementation traverses only the component reachable from vertex `0`.

### 3.4 Dry Run

Consider the same graph:

```text
        0
       / \
      1   2
     / \   \
    3   4   5
```

Assume neighbours are processed in the given adjacency-list order.

Start DFS from vertex `0`.

Traversal process:

1. Visit `0`.
2. Move to neighbour `1`.
3. Move to neighbour `3`.
4. Vertex `3` has no unvisited neighbour. Backtrack to `1`.
5. Move to neighbour `4`.
6. Vertex `4` has no unvisited neighbour. Backtrack to `0`.
7. Move to neighbour `2`.
8. Move to neighbour `5`.
9. Finish traversal.

**DFS Traversal:** `0 1 3 4 2 5`

The exact DFS order depends on the adjacency-list order.

### 3.5 Complexity Analysis

Let:
- V = number of vertices
- E = number of edges

| Operation | Complexity |
|---|---|
| Initialize visited array | O(V) |
| Visit each vertex | O(V) |
| Explore adjacency lists | O(E) |
| Total time | **O(V + E)** |
| Auxiliary space | **O(V)** |

The recursive call stack can go up to O(V) in the worst case.

---

## 4. BFS vs DFS

| Parameter | BFS | DFS |
|---|---|---|
| Full form | Breadth-First Search | Depth-First Search |
| Traversal | Level by level | Depth-wise |
| Data structure | Queue | Stack / Recursion |
| Order | Explores nearest vertices first | Explores one path deeply |
| Shortest path | Finds shortest path in an unweighted graph | Does not guarantee shortest path |
| Backtracking | Not explicitly required | Required |
| Time complexity | O(V + E) | O(V + E) |
| Space complexity | O(V) | O(V) |
| Common applications | Shortest path, level order traversal | Cycle detection, connected components, topological sorting |

---

## 5. Traversing a Disconnected Graph

### Why is this important?

A graph may contain multiple disconnected components.

For example:

```text
Component 1:       Component 2:

    0                  3
   / \                  \
  1   2                  4

Component 3:

    5
```

If BFS or DFS starts from vertex `0`, it will visit only vertices `0, 1, 2`.

To traverse the entire graph, iterate through every vertex and start a traversal whenever an unvisited vertex is found.

### 5.1 BFS – Entire Graph

```cpp
vector<int> bfsOfGraph(int V, vector<int> adj[]) {
    vector<int> visited(V, 0);
    vector<int> result;

    for (int i = 0; i < V; i++) {
        if (!visited[i]) {
            queue<int> q;

            visited[i] = 1;
            q.push(i);

            while (!q.empty()) {
                int node = q.front();
                q.pop();

                result.push_back(node);

                for (int neighbour : adj[node]) {
                    if (!visited[neighbour]) {
                        visited[neighbour] = 1;
                        q.push(neighbour);
                    }
                }
            }
        }
    }

    return result;
}
```

### 5.2 DFS – Entire Graph

```cpp
void dfsHelper(int node, vector<int> adj[],
               vector<int>& visited,
               vector<int>& result) {

    visited[node] = 1;
    result.push_back(node);

    for (int neighbour : adj[node]) {
        if (!visited[neighbour]) {
            dfsHelper(neighbour, adj, visited, result);
        }
    }
}

vector<int> dfsOfGraph(int V, vector<int> adj[]) {
    vector<int> visited(V, 0);
    vector<int> result;

    for (int i = 0; i < V; i++) {
        if (!visited[i]) {
            dfsHelper(i, adj, visited, result);
        }
    }

    return result;
}
```

**Complexity for both:** O(V + E) time and O(V) auxiliary space.

The outer loop ensures every connected component is visited exactly once.

---

## 6. Important Concepts to Remember

### 6.1 Why do we mark a vertex as visited before inserting it into the queue?

In BFS, marking a vertex as visited immediately when it is inserted prevents the same vertex from being inserted multiple times through different neighbours.

### 6.2 Why do we need a visited array?

Graphs can contain cycles.

Without a visited array, traversal may repeatedly visit the same vertices and potentially run forever.

### 6.3 Why does BFS find the shortest path in an unweighted graph?

BFS explores vertices in increasing order of their distance (number of edges) from the source.

Therefore, the first time a vertex is reached, it is reached using the minimum number of edges.

### 6.4 Why does DFS use recursion?

Each recursive call explores one neighbour before returning to the previous vertex. The function call stack naturally handles backtracking.

### 6.5 Can BFS and DFS work on directed graphs?

Yes.

For directed graphs, traversal follows only outgoing edges represented in the adjacency list.

---

## 7. Common Mistakes

- Forgetting to mark a vertex as visited.
- Marking a BFS vertex visited only after removing it from the queue.
- Using a stack instead of a queue for BFS.
- Using a queue instead of a stack/recursion for DFS.
- Assuming traversal order is always fixed.
- Forgetting to handle disconnected components when the problem asks for the entire graph.
- Confusing shortest path in an unweighted graph with shortest path in a weighted graph.
- Forgetting to initialise the visited array.
- Accessing an invalid vertex index due to incorrect 0-based or 1-based indexing.

---

## 8. Applications of BFS and DFS

| Application | Preferred Algorithm |
|---|---|
| Shortest path in an unweighted graph | BFS |
| Level order traversal | BFS |
| Connected components | BFS / DFS |
| Cycle detection in an undirected graph | BFS / DFS |
| Cycle detection in a directed graph | DFS (using recursion stack or colours) |
| Topological sorting | DFS / BFS (Kahn's algorithm) |
| Bipartite graph checking | BFS / DFS |
| Flood fill | BFS / DFS |
| Number of islands | BFS / DFS |
| Path existence | BFS / DFS |

---

## 9. Interview Questions

### Basic Questions

1. What is graph traversal?
2. What is the difference between BFS and DFS?
3. Which data structure is used in BFS?
4. Which data structure is used in DFS?
5. What is the time complexity of BFS and DFS?
6. Why do we use a visited array?
7. Can BFS and DFS work on directed graphs?
8. What happens if the graph contains a cycle?

### Intermediate Questions

1. Why does BFS find the shortest path in an unweighted graph?
2. How do you traverse a disconnected graph?
3. How can you detect a cycle in an undirected graph?
4. How can you detect a cycle in a directed graph?
5. How do you check whether a graph is bipartite?
6. What is the difference between recursive DFS and iterative DFS?
7. Can DFS find the shortest path?
8. Why can recursive DFS cause stack overflow?

### Advanced Questions

1. Explain Kahn's algorithm.
2. How is topological sorting performed using DFS?
3. Explain the difference between BFS and Dijkstra's algorithm.
4. How can you find the number of connected components?
5. How can you solve the Number of Islands problem?
6. How can you find the shortest path in a binary matrix?

---

## 10. Quick Revision

| Concept | Remember |
|---|---|
| BFS | Breadth-first, level by level |
| DFS | Depth-first, backtracking |
| BFS data structure | Queue |
| DFS data structure | Stack / Recursion |
| Visited array | Prevents repeated traversal |
| BFS shortest path | Unweighted graphs |
| BFS time | O(V + E) |
| DFS time | O(V + E) |
| BFS space | O(V) |
| DFS space | O(V) |
| Disconnected graph | Run traversal from every unvisited vertex |

### Interview Explanation

**BFS:**

"I use a queue to process vertices level by level. I mark each vertex as visited when inserting it into the queue, then explore all its unvisited neighbours. With an adjacency-list representation, the time complexity is O(V + E)."

**DFS:**

"I use recursion or an explicit stack to explore a vertex's unvisited neighbours as deeply as possible before backtracking. I maintain a visited array to avoid revisiting vertices. Its time complexity is O(V + E)."

---

## 11. Practice Checklist

- [ ] Implement BFS using an adjacency list.
- [ ] Implement recursive DFS.
- [ ] Implement iterative DFS using a stack.
- [ ] Perform BFS and DFS on a graph manually.
- [ ] Handle disconnected components.
- [ ] Understand traversal of directed graphs.
- [ ] Solve connected components problems.
- [ ] Solve Number of Provinces.
- [ ] Solve Number of Islands.
- [ ] Solve Flood Fill.
- [ ] Solve Rotten Oranges.
- [ ] Practise cycle detection using BFS and DFS.

---

## 12. Key Takeaways

1. BFS uses a queue and explores level by level.
2. DFS uses recursion or a stack and explores deeply before backtracking.
3. Both have O(V + E) time complexity with an adjacency list.
4. A visited array is essential to avoid repeated traversal.
5. BFS gives the shortest path in an unweighted graph.
6. Always check whether the graph is connected or disconnected.
7. BFS and DFS are foundational algorithms for solving advanced graph problems.