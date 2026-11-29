# Graphs

> **[← Back to Overview](../README.md)**

---

## Overview

Graphs consist of **vertices (nodes)** connected by **edges**. Different algorithms solve specific graph problems efficiently.

This topic is split into focused sections:

1. **[Topological Sort](topological-sort.md)** - Order nodes respecting dependencies (DAG)
2. **[Union Find](union-find.md)** - Track connected components with near-constant operations
3. **[Shortest Path Algorithms](shortest-path.md)** - Find minimum distance/cost paths (Dijkstra, Bellman-Ford, Floyd-Warshall)
4. **[Minimum Spanning Tree](minimum-spanning-tree.md)** - Connect all nodes with minimum total weight (Kruskal's, Prim's)
5. **[Tarjan's Algorithm](tarjan.md)** - Find bridges and articulation points in undirected graphs
6. **[Hierholzer's Algorithm](hierholzer.md)** - Find Eulerian path/circuit (visit every edge exactly once)

---

## Sub-Topics & Revision Tracker

> 22 problems across 6 sub-topics — too many for one day. Revise **one sub-topic per session**; log the date (DD-MM-YYYY) and revise the row with the **oldest / empty** date next.

| # | Sub-Topic | Focus | Solved | Last Revision |
|---|-----------|-------|--------|---------------|
| 1 | [Topological Sort](topological-sort.md) | Kahn's BFS on in-degrees (DAG) | 5/5 ✅ | 29-11-2026 |
| 2 | [Union Find](union-find.md) | path compression + union by rank | 8/8 ✅ | 28-11-2026 |
| 3 | [Shortest Path](shortest-path.md) | Dijkstra · Bellman-Ford · Floyd-Warshall | 5/5 ✅ | 28-11-2026 |
| 4 | [Minimum Spanning Tree](minimum-spanning-tree.md) | Kruskal's (sort edges + DSU) · Prim's | 1/1 ✅ | 29-11-2026 |
| 5 | [Tarjan's Algorithm](tarjan.md) | bridges via `low[v] > disc[u]` | 1/1 ✅ |  |
| 6 | [Hierholzer's Algorithm](hierholzer.md) | Eulerian path, post-order DFS | 2/2 ✅ |  |

**Total: 22/22 (100%) ✅** · append dates comma-separated after each revision.

---

## Quick Reference

### When to Use Each Algorithm

| Problem Type | Algorithm | Time | Section |
|-------------|-----------|------|---------|
| **Order tasks with dependencies** | Topological Sort | O(V + E) | [→](topological-sort.md) |
| **Detect cycle (undirected)** | Union Find | O(α(n)) | [→](union-find.md) |
| **Track connected components** | Union Find | O(α(n)) | [→](union-find.md) |
| **Shortest path (non-negative)** | Dijkstra | O((V+E) log V) | [→](shortest-path.md) |
| **Shortest path (negative weights)** | Bellman-Ford | O(V × E) | [→](shortest-path.md) |
| **All-pairs shortest paths** | Floyd-Warshall | O(V³) | [→](shortest-path.md) |
| **Connect all nodes (min cost)** | Kruskal's MST | O(E log E) | [→](minimum-spanning-tree.md) |
| **Find bridges / critical edges** | Tarjan's Algorithm | O(V + E) | [→](tarjan.md) |
| **Visit every edge exactly once** | Hierholzer's Algorithm | O(E log E) | [→](hierholzer.md) |

### Keywords to Algorithm Mapping

**"prerequisites", "dependencies", "order", "course schedule"**
→ [Topological Sort](topological-sort.md)

**"connected components", "disjoint sets", "cycle detection", "merge groups"**
→ [Union Find](union-find.md)

**"shortest path", "minimum cost", "minimum distance", "network delay"**
→ [Shortest Path Algorithms](shortest-path.md)

**"minimum cost to connect", "connect all points", "spanning tree"**
→ [Minimum Spanning Tree](minimum-spanning-tree.md)

**"critical connections", "bridges", "articulation points", "single point of failure"**
→ [Tarjan's Algorithm](tarjan.md)

**"visit every edge exactly once", "reconstruct itinerary", "Eulerian path/circuit"**
→ [Hierholzer's Algorithm](hierholzer.md)

---

## Core Concepts

### Graph Properties

**Directed vs Undirected**
- Directed: One-way edges (A → B)
- Undirected: Two-way edges (A ↔ B)

**Weighted vs Unweighted**
- Weighted: Edges have costs/distances
- Unweighted: All edges equal weight

**Cyclic vs Acyclic (DAG)**
- Cyclic: Contains cycles
- DAG (Directed Acyclic Graph): No cycles (required for topological sort)

**Connected vs Disconnected**
- Connected: Path exists between all vertex pairs
- Disconnected: Some vertices unreachable

### Graph Representation

**Adjacency List** (Most common)
```java
List<Integer>[] graph = new ArrayList[n];
for (int i = 0; i < n; i++) {
    graph[i] = new ArrayList<>();
}
// Add edge u → v
graph[u].add(v);
```

**Adjacency Matrix** (Dense graphs)
```java
boolean[][] graph = new boolean[n][n];
// Add edge u → v
graph[u][v] = true;
```

**Edge List** (For sorting edges)
```java
int[][] edges = new int[m][3];  // {u, v, weight}
```

---

## Algorithm Summaries

### 1. Topological Sort
**[→ Detailed Notes](topological-sort.md)**

Order nodes respecting dependencies (prerequisite → course).

**Kahn's Algorithm** (BFS-based):
- Calculate in-degrees
- Process nodes with in-degree 0
- Decrease neighbors' in-degrees
- O(V + E) time

**Use Cases**: Course scheduling, build systems, task ordering

---

### 2. Union Find (Disjoint Set Union)
**[→ Detailed Notes](union-find.md)**

Track and merge disjoint sets with near-constant operations.

**Operations**:
- Find(x): Get root with path compression
- Union(x, y): Merge sets with union by rank
- O(α(n)) ≈ O(1) per operation

**Use Cases**: Connected components, cycle detection, Kruskal's MST

---

### 3. Shortest Path Algorithms
**[→ Detailed Notes](shortest-path.md)**

Find minimum distance/cost paths between nodes.

**Dijkstra's Algorithm**:
- Single-source, non-negative weights
- Priority queue (greedy)
- O((V + E) log V) time

**Bellman-Ford Algorithm**:
- Single-source, handles negative weights
- Relax edges V-1 times
- O(V × E) time

**Floyd-Warshall Algorithm**:
- All-pairs shortest paths
- Dynamic programming
- O(V³) time

**Use Cases**: Navigation, network routing, flight booking

---

### 4. Minimum Spanning Tree (MST)
**[→ Detailed Notes](minimum-spanning-tree.md)**

Connect all nodes with minimum total edge weight.

**Kruskal's Algorithm**:
- Sort edges + Union Find
- O(E log E) time
- Best for sparse graphs

**Prim's Algorithm**:
- Grow tree + Priority Queue
- O((V + E) log V) time
- Best for dense graphs

**Use Cases**: Network design, clustering, circuit design

---

### 5. Tarjan's Algorithm
**[→ Detailed Notes](tarjan.md)**

Find bridges (critical edges) and articulation points in undirected graphs.

**Bridge Finding**:
- DFS with `disc` (discovery time) and `low` (lowest reachable ancestor)
- Edge `(u, v)` is a bridge if `low[v] > disc[u]`
- O(V + E) time

**Use Cases**: Critical network connections, single points of failure, infrastructure vulnerability

---

### 6. Hierholzer's Algorithm
**[→ Detailed Notes](hierholzer.md)**

Find an Eulerian path/circuit — a path that visits every edge exactly once.

**DFS with Post-order Insertion**:
- Use `PriorityQueue` for lexicographic ordering
- When stuck (no more outgoing edges), `addFirst` to result
- O(E log E) time

**Use Cases**: Reconstruct itinerary, valid arrangement of pairs, Eulerian circuit problems

---

## Decision Tree

```
Need to solve a graph problem?
│
├─ Order tasks with dependencies?
│  └─ Topological Sort (Kahn's or DFS)
│
├─ Track/merge groups dynamically?
│  └─ Union Find
│
├─ Find shortest/cheapest path?
│  ├─ Single source, non-negative weights → Dijkstra
│  ├─ Single source, negative weights → Bellman-Ford
│  └─ All pairs → Floyd-Warshall
│
├─ Connect all nodes with min cost?
│  ├─ Sparse graph → Kruskal's MST
│  └─ Dense graph → Prim's MST
│
├─ Find critical edges / bridges?
│  └─ Tarjan's Algorithm
│
└─ Visit every edge exactly once?
   └─ Hierholzer's Algorithm (Eulerian path/circuit)
```

---

## Key Takeaways

1. **Topological Sort**: O(V + E), DAG only, Kahn's algorithm preferred
2. **Union Find**: O(α(n)) ≈ O(1), path compression + union by rank essential
3. **Dijkstra**: O((V+E) log V), non-negative weights only, greedy
4. **Bellman-Ford**: O(V × E), handles negative weights, detects cycles
5. **Floyd-Warshall**: O(V³), all-pairs, dynamic programming
6. **Kruskal's MST**: O(E log E), sort edges + Union Find
7. **Tarjan's**: O(V + E), bridges via `low[v] > disc[u]`, single DFS pass
8. **Hierholzer's**: O(E log E), post-order DFS, `addFirst` when stuck
9. **Choose wisely**: Match algorithm to graph properties and requirements

---

## Next Steps

Choose a section to study in detail:

- **[Topological Sort →](topological-sort.md)** - Dependency ordering with Kahn's algorithm
- **[Union Find →](union-find.md)** - Disjoint sets with path compression
- **[Shortest Path →](shortest-path.md)** - Dijkstra, Bellman-Ford, Floyd-Warshall
- **[Minimum Spanning Tree →](minimum-spanning-tree.md)** - Kruskal's and Prim's algorithms
- **[Tarjan's Algorithm →](tarjan.md)** - Bridges and articulation points
- **[Hierholzer's Algorithm →](hierholzer.md)** - Eulerian path and circuit

---

> **[← Back to Overview](../README.md)**
