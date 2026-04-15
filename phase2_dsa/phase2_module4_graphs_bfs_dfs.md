# Module 2.4 — Graphs: BFS & DFS

## Overview
Graphs model relationships between entities — bank accounts linked by transfers, network nodes, social connections, route maps. BFS and DFS are the two fundamental traversal strategies. You'll use them to find paths, detect cycles, solve island problems, and model real-world connected systems.

**Why it matters:** Graph problems are extremely common at mid-to-senior level interviews. They're also directly relevant to system design: dependency resolution, network topology, transaction flow analysis.

**Estimated time:** 7–9 hours

---

## Prerequisites
- Module 2.2 — Stack & Queue ✅
- Module 2.3 — Trees (trees are specialised graphs) ✅

---

## Learning Objectives
By the end of this module, you will be able to:
- Represent graphs as adjacency list and adjacency matrix
- Implement BFS and DFS from scratch
- Solve island-counting problems with DFS/BFS
- Detect cycles in directed and undirected graphs
- Apply topological sort for dependency ordering

---

## Pattern Recognition

| Problem Clue | Pattern |
|-------------|---------|
| "Shortest path (unweighted)" | BFS |
| "All paths / explore all" | DFS |
| "Number of islands / connected components" | DFS/BFS with visited set |
| "Cycle detection (directed)" | DFS with colour marking |
| "Task ordering / prerequisites" | Topological sort (Kahn's BFS) |
| "Shortest path (weighted)" | Dijkstra (beyond this module) |
| "Bipartite / two-colour" | BFS with alternating colours |

---

## Core Concepts

### Concept 1 — Graph Representation

```java
import java.util.*;

// Adjacency List — most common for sparse graphs (most interview problems)
int n = 6; // number of vertices
List<List<Integer>> adjList = new ArrayList<>();
for (int i = 0; i < n; i++) adjList.add(new ArrayList<>());

// Add edge 0→1 and 0→2
adjList.get(0).add(1);
adjList.get(0).add(2);
adjList.get(1).add(3);

// Adjacency Matrix — for dense graphs or when O(1) edge lookup needed
int[][] adjMatrix = new int[n][n];
adjMatrix[0][1] = 1; // edge from 0 to 1
adjMatrix[1][0] = 1; // undirected: add both directions

// Edge list — for Kruskal MST etc.
int[][] edges = {{0,1}, {0,2}, {1,3}, {2,4}};
```

---

### Concept 2 — BFS (Breadth-First Search)

```java
public class GraphBFS {

    // BFS: explores layer by layer (shortest path in unweighted graph)
    public static List<Integer> bfs(List<List<Integer>> graph, int start) {
        List<Integer> visited = new ArrayList<>();
        Set<Integer> seen = new HashSet<>();
        Queue<Integer> queue = new ArrayDeque<>();

        queue.offer(start);
        seen.add(start);

        while (!queue.isEmpty()) {
            int node = queue.poll();
            visited.add(node);

            for (int neighbor : graph.get(node)) {
                if (!seen.contains(neighbor)) {
                    seen.add(neighbor);
                    queue.offer(neighbor);
                }
            }
        }
        return visited;
    }

    // Shortest path length (unweighted) from src to dst
    public static int shortestPath(List<List<Integer>> graph, int src, int dst) {
        if (src == dst) return 0;
        Set<Integer> seen = new HashSet<>();
        Queue<Integer> queue = new ArrayDeque<>();
        queue.offer(src);
        seen.add(src);
        int distance = 0;

        while (!queue.isEmpty()) {
            int size = queue.size(); // current level
            distance++;
            for (int i = 0; i < size; i++) {
                int node = queue.poll();
                for (int neighbor : graph.get(node)) {
                    if (neighbor == dst) return distance;
                    if (seen.add(neighbor)) queue.offer(neighbor);
                }
            }
        }
        return -1; // unreachable
    }
}
```

---

### Concept 3 — DFS (Depth-First Search)

```java
public class GraphDFS {

    // Iterative DFS (stack)
    public static List<Integer> dfsIterative(List<List<Integer>> graph, int start) {
        List<Integer> visited = new ArrayList<>();
        Set<Integer> seen = new HashSet<>();
        Deque<Integer> stack = new ArrayDeque<>();

        stack.push(start);
        while (!stack.isEmpty()) {
            int node = stack.pop();
            if (seen.contains(node)) continue;
            seen.add(node);
            visited.add(node);
            for (int neighbor : graph.get(node)) {
                if (!seen.contains(neighbor)) stack.push(neighbor);
            }
        }
        return visited;
    }

    // Recursive DFS
    public static void dfsRecursive(List<List<Integer>> graph, int node,
                                     Set<Integer> seen, List<Integer> result) {
        seen.add(node);
        result.add(node);
        for (int neighbor : graph.get(node)) {
            if (!seen.contains(neighbor)) {
                dfsRecursive(graph, neighbor, seen, result);
            }
        }
    }
}
```

---

### Concept 4 — Island Problems (Grid as Graph)

```java
// Number of Islands — treat grid as implicit graph
public int numIslands(char[][] grid) {
    int count = 0;
    for (int r = 0; r < grid.length; r++) {
        for (int c = 0; c < grid[0].length; c++) {
            if (grid[r][c] == '1') {
                dfs(grid, r, c); // flood fill the island
                count++;
            }
        }
    }
    return count;
}

private void dfs(char[][] grid, int r, int c) {
    // Check bounds + water
    if (r < 0 || r >= grid.length || c < 0 || c >= grid[0].length || grid[r][c] != '1') return;
    grid[r][c] = '0'; // mark visited (modify in-place)
    dfs(grid, r+1, c);
    dfs(grid, r-1, c);
    dfs(grid, r, c+1);
    dfs(grid, r, c-1);
}
```

---

### Concept 5 — Topological Sort (Kahn's BFS Algorithm)

```java
// Course Schedule — can you finish all courses given prerequisites?
public boolean canFinish(int numCourses, int[][] prerequisites) {
    List<List<Integer>> graph = new ArrayList<>();
    int[] inDegree = new int[numCourses];

    for (int i = 0; i < numCourses; i++) graph.add(new ArrayList<>());
    for (int[] pre : prerequisites) {
        graph.get(pre[1]).add(pre[0]);
        inDegree[pre[0]]++;
    }

    Queue<Integer> queue = new ArrayDeque<>();
    for (int i = 0; i < numCourses; i++) {
        if (inDegree[i] == 0) queue.offer(i); // start with nodes that have no dependencies
    }

    int processed = 0;
    while (!queue.isEmpty()) {
        int course = queue.poll();
        processed++;
        for (int next : graph.get(course)) {
            if (--inDegree[next] == 0) queue.offer(next);
        }
    }
    return processed == numCourses; // if cycle: some nodes never hit inDegree 0
}
```

---

## Java Template — Graph BFS

```java
// BFS Template (reuse for most grid/graph BFS problems)
Set<Integer> seen = new HashSet<>();
Queue<Integer> queue = new ArrayDeque<>();
queue.offer(start);
seen.add(start);

while (!queue.isEmpty()) {
    int node = queue.poll();
    // Process node

    for (int neighbor : graph.get(node)) {
        if (seen.add(neighbor)) { // add returns false if already present
            queue.offer(neighbor);
        }
    }
}
```

---

## LeetCode Problems

1. **[Medium]** [Number of Islands](https://leetcode.com/problems/number-of-islands/) — DFS on grid
2. **[Medium]** [Course Schedule](https://leetcode.com/problems/course-schedule/) — cycle detection / topo sort
3. **[Medium]** [Rotting Oranges](https://leetcode.com/problems/rotting-oranges/) — multi-source BFS

---

## Hands-On Exercises

### Exercise 1 — Count Connected Components (Medium)
**Problem:** Given n nodes and edges list, count connected components.

### Exercise 2 — Pacific Atlantic Water Flow (Medium)
**Problem:** Cells with water that can flow to both Pacific and Atlantic edges.

### Exercise 3 — Clone Graph (Medium)
**Problem:** Deep clone a graph where each node has a list of neighbors.
**Hint:** BFS + HashMap of original → clone.

### Exercise 4 — Word Ladder (Hard)
**Problem:** Minimum transformations from `beginWord` to `endWord`, changing one letter at a time.
**Hint:** BFS where each state is a word.

### Exercise 5 — Alien Dictionary (Hard)
**Problem:** Given sorted list of alien words, determine the order of alphabet.
**Hint:** Build graph from adjacent word comparisons, topological sort.

---

## Common Mistakes to Avoid
1. **Not marking as visited before adding to queue** — leads to visiting the same node multiple times.
2. **Modifying the graph during traversal without backup** — mutating in-place (flood fill) is fine but make sure you know you're modifying the input.
3. **Forgetting that grids are implicit graphs** — the four neighbors are the adjacency list.
4. **Not detecting disconnected components** — loop over all nodes and run BFS/DFS if not already visited.
5. **Stack overflow for deep DFS on large graphs** — switch to iterative DFS with explicit stack.

---

## Interview Questions

**Q1:** When do you use BFS vs DFS?
- BFS: shortest path (unweighted), level-by-level processing
- DFS: exploring all paths, cycle detection, topological sort, when memory is constrained

**Q2:** How do you detect a cycle in a directed graph?
- DFS with three states: unvisited (0), in-progress (1), done (2)
- If you reach a node in state 1 (in the current DFS path), there's a cycle

**Q3:** What is topological sort? When can't you do it?
- Linear ordering of nodes such that for every edge u→v, u comes before v
- Only possible for DAGs (Directed Acyclic Graphs) — if there's a cycle, no topological order exists
- Algorithms: Kahn's (BFS with in-degree), DFS with stack (reverse post-order)

**Q4:** What is the time/space complexity of BFS?
- Time: O(V + E) — visit each vertex and edge once
- Space: O(V) — queue can hold all vertices in worst case

**Q5:** How do you handle disconnected graphs?
- Loop over all vertices; start BFS/DFS from any unvisited vertex; repeat until all visited

---

## Checklist — Before Moving On
- [ ] I can implement BFS and DFS from memory
- [ ] I can solve island-counting problems confidently
- [ ] I understand topological sort and when it fails (cycles)
- [ ] I've solved all 3 LeetCode problems
- [ ] I can explain BFS vs DFS tradeoffs
