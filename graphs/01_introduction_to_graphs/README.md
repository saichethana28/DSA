# Introduction to Graphs

## 1. What is a Graph?

A **Graph** is a non-linear data structure used to represent relationships or connections between different entities.

A graph consists of:
- **Vertices (Nodes):** Represent entities.
- **Edges:** Represent relationships or connections between vertices.

For example, in a social network:
- People are represented as vertices.
- Friendships between people are represented as edges.

If a graph contains `V` vertices, they are commonly numbered from `0` to `V - 1`.

### Why Are Graphs Used?

Graphs are useful whenever relationships between objects are as important as the objects themselves.

**Real-world applications:**

| Application | Vertices | Edges |
|---|---|---|
| Social Networks | Users | Friendships / Follows |
| Maps and Navigation | Locations | Roads |
| Computer Networks | Devices | Connections |
| Web Pages | Web Pages | Hyperlinks |
| Flight Networks | Airports | Flights |
| Course Prerequisites | Courses | Prerequisite Relationships |
| Recommendation Systems | Users / Products | Relationships |
| Dependency Management | Tasks / Packages | Dependencies |

**Key Idea:** Graphs allow us to model relationships between multiple entities instead of storing elements independently.

---

## 2. Graph Terminology

### 2.1 Vertex (Node)

A **vertex**, also called a node, represents an individual entity in a graph.

For example, if a graph contains vertices `0, 1, 2, 3`, then it has four nodes.

If a graph contains `V` vertices, they are commonly numbered:

\[
0 \text{ to } V-1
\]

### 2.2 Edge

An **edge** represents a connection between two vertices.

For example, an edge connecting vertex `1` and vertex `2` can be represented as:

`(1, 2)`

In an undirected graph, this connection works in both directions.

### 2.3 Adjacent Vertices

Two vertices are called **adjacent** if an edge directly connects them.

For example, if an edge exists between vertices `1` and `2`, they are adjacent.

### 2.4 Degree of a Vertex

The **degree** of a vertex in an undirected graph is the number of edges connected to that vertex.

For example, if vertex `2` has three connected edges:

\[
degree(2) = 3
\]

Degree is useful in problems involving connectivity, traversal and graph properties.

---

## 3. Types of Graphs

Graphs can be classified based on how their edges behave.

### 3.1 Undirected Graph

In an **undirected graph**, an edge represents a two-way connection.

If vertex `1` is connected to vertex `2`, then vertex `2` is also connected to vertex `1`.

Representation:

`1 — 2`

**Examples:**
- Friendship relationships
- Two-way roads
- Network connections

### 3.2 Directed Graph

In a **directed graph**, every edge has a specific direction.

A directed edge can be represented as:

`1 → 2`

This means we can move from vertex `1` to vertex `2`, but the edge does not automatically allow movement from vertex `2` to vertex `1`.

**Examples:**
- Following relationships on social media
- One-way roads
- Web page links

### 3.3 Weighted Graph

In a **weighted graph**, every edge has an associated value called a weight.

For example:

`1 —(4)— 2`

The edge between vertices `1` and `2` has weight `4`.

A weight can represent different quantities depending on the problem.

**Example:** In a road network, the weight can represent the distance between two cities.

### 3.4 Unweighted Graph

In an **unweighted graph**, edges do not have associated weights.

The graph only represents whether a connection exists between two vertices.

Unweighted graphs are commonly used when the relationship itself matters, without any additional cost or distance.

---

## 4. Why Are Graphs Important in DSA?

Many algorithmic problems can be expressed as relationships between objects.

Once a problem can be represented as:

- **Entities → Vertices**
- **Relationships → Edges**

Graph algorithms can be applied to solve it.

### Example 1: Shortest Route

- Cities → Vertices
- Roads → Edges

A problem asking for the shortest route between two cities can be transformed into a graph problem.

### Example 2: Course Scheduling

- Courses → Vertices
- Prerequisites → Directed Edges

This representation can be used to identify valid course ordering or detect circular dependencies.

---

## 5. Quick Revision Table

| Term | Meaning |
|---|---|
| Graph | Non-linear data structure representing relationships |
| Vertex / Node | Individual entity |
| Edge | Connection between two vertices |
| Adjacent Vertices | Vertices directly connected by an edge |
| Degree | Number of edges connected to a vertex in an undirected graph |
| Undirected Graph | Edges allow connections in both directions |
| Directed Graph | Edges have a specific direction |
| Weighted Graph | Edges have associated weights |
| Unweighted Graph | Edges have no associated weights |

---

## 6. Interview Questions

**Q1. What is a graph?**

A graph is a non-linear data structure consisting of vertices and edges, used to represent relationships between entities.

**Q2. What is the difference between a vertex and an edge?**

A vertex represents an entity, whereas an edge represents a connection between two vertices.

**Q3. What is an adjacent vertex?**

Two vertices are adjacent if an edge directly connects them.

**Q4. What is the degree of a vertex?**

The number of edges connected to a vertex in an undirected graph.

**Q5. What is the difference between directed and undirected graphs?**

An undirected graph has two-way connections, whereas a directed graph has edges with specific directions.

**Q6. What is the difference between weighted and unweighted graphs?**

A weighted graph assigns values to edges, whereas an unweighted graph only represents the existence of connections.

**Q7. Give some real-world applications of graphs.**

Social networks, maps, computer networks, flight networks, course prerequisites and dependency management.

---

## 7. Key Takeaways

- A graph consists of vertices and edges.
- Vertices represent entities; edges represent relationships.
- Graphs are used to model connected data.
- Edges can be directed or undirected.
- Edges can be weighted or unweighted.
- The degree of a vertex counts its connected edges in an undirected graph.
- Graphs are fundamental to solving connectivity, shortest-path and dependency-related problems.

---

## 8. Revision Checklist

- [ ] Explain what a graph is.
- [ ] Differentiate between vertices and edges.
- [ ] Explain adjacent vertices.
- [ ] Define degree of a vertex.
- [ ] Differentiate between directed and undirected graphs.
- [ ] Differentiate between weighted and unweighted graphs.
- [ ] Identify real-world graph applications.
- [ ] Explain how real-world problems can be modelled using graphs.