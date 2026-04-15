# Module 2.3 — Trees, BST & Traversal

## Overview
Trees — especially Binary Trees and Binary Search Trees — are the single most-asked topic in SDE interviews at product companies. If you're not fluent in tree traversal and BST operations, you will not pass coding rounds at tech teams. This module drills DFS (in/pre/post-order), BFS (level-order), BST search/insert/validate, and common tree patterns.

**Why it matters:** Trees model hierarchical data (org charts, file systems, account hierarchies). BSTs power database indices. Mastering tree recursion builds the foundation for graph problems.

**Estimated time:** 8–10 hours

---

## Prerequisites
- Module 2.2 — LinkedList, Stack & Queue ✅ (queue used for BFS)
- Recursion basics

---

## Learning Objectives
By the end of this module, you will be able to:
- Implement all four tree traversals (in/pre/post-order, level-order)
- Solve tree problems using recursion with the "trust the recursion" mindset
- Validate, search, and insert in a BST
- Find height, diameter, and LCA of a binary tree
- Convert between iterative and recursive traversal

---

## Pattern Recognition

| Problem Clue | Pattern |
|-------------|---------|
| "Process level by level" | BFS with Queue |
| "Left-to-right sorted processing" | In-order traversal |
| "Check BST validity" | In-order + check ascending |
| "Mirror / symmetric" | Recursive comparison left↔right |
| "Lowest common ancestor" | Post-order DFS |
| "Max depth / path sum" | Post-order, return from leaves |
| "Construct tree from traversal" | Pre-order + In-order |
| "Serialize / deserialize" | Pre-order with null markers |

---

## Core Concepts

### Concept 1 — TreeNode

```java
public class TreeNode {
    int val;
    TreeNode left, right;
    TreeNode(int val) { this.val = val; }

    // Build from level-order array (null = missing node)
    public static TreeNode from(Integer... vals) {
        if (vals.length == 0 || vals[0] == null) return null;
        TreeNode root = new TreeNode(vals[0]);
        Queue<TreeNode> queue = new ArrayDeque<>();
        queue.offer(root);
        int i = 1;
        while (!queue.isEmpty() && i < vals.length) {
            TreeNode node = queue.poll();
            if (i < vals.length && vals[i] != null) {
                node.left = new TreeNode(vals[i]);
                queue.offer(node.left);
            }
            i++;
            if (i < vals.length && vals[i] != null) {
                node.right = new TreeNode(vals[i]);
                queue.offer(node.right);
            }
            i++;
        }
        return root;
    }
}
```

---

### Concept 2 — DFS Traversals (Recursive + Iterative)

```java
import java.util.*;

public class TreeTraversal {

    // In-order: Left → Root → Right (gives SORTED output for BST)
    public static List<Integer> inorder(TreeNode root) {
        List<Integer> result = new ArrayList<>();
        inorderHelper(root, result);
        return result;
    }
    private static void inorderHelper(TreeNode node, List<Integer> result) {
        if (node == null) return;
        inorderHelper(node.left, result);
        result.add(node.val);
        inorderHelper(node.right, result);
    }

    // Pre-order: Root → Left → Right (useful for copying/serialising tree)
    public static List<Integer> preorder(TreeNode root) {
        List<Integer> result = new ArrayList<>();
        preorderHelper(root, result);
        return result;
    }
    private static void preorderHelper(TreeNode node, List<Integer> result) {
        if (node == null) return;
        result.add(node.val);
        preorderHelper(node.left, result);
        preorderHelper(node.right, result);
    }

    // Post-order: Left → Right → Root (useful for deletion, computing subtree values)
    public static List<Integer> postorder(TreeNode root) {
        List<Integer> res = new ArrayList<>();
        postorderHelper(root, res);
        return res;
    }
    private static void postorderHelper(TreeNode n, List<Integer> res) {
        if (n == null) return;
        postorderHelper(n.left, res);
        postorderHelper(n.right, res);
        res.add(n.val);
    }

    // Iterative in-order — using explicit stack
    public static List<Integer> inorderIterative(TreeNode root) {
        List<Integer> result = new ArrayList<>();
        Deque<TreeNode> stack = new ArrayDeque<>();
        TreeNode curr = root;
        while (curr != null || !stack.isEmpty()) {
            while (curr != null) { // go as far left as possible
                stack.push(curr);
                curr = curr.left;
            }
            curr = stack.pop();
            result.add(curr.val); // process node
            curr = curr.right;    // then go right
        }
        return result;
    }
}
```

---

### Concept 3 — BFS / Level-Order Traversal

```java
public static List<List<Integer>> levelOrder(TreeNode root) {
    List<List<Integer>> result = new ArrayList<>();
    if (root == null) return result;

    Queue<TreeNode> queue = new ArrayDeque<>();
    queue.offer(root);

    while (!queue.isEmpty()) {
        int levelSize = queue.size(); // snapshot of current level
        List<Integer> level = new ArrayList<>();

        for (int i = 0; i < levelSize; i++) {
            TreeNode node = queue.poll();
            level.add(node.val);
            if (node.left  != null) queue.offer(node.left);
            if (node.right != null) queue.offer(node.right);
        }
        result.add(level);
    }
    return result;
}
```

---

### Concept 4 — Key Tree Algorithms

```java
public class TreeAlgorithms {

    // Max depth / height
    public int maxDepth(TreeNode root) {
        if (root == null) return 0;
        return 1 + Math.max(maxDepth(root.left), maxDepth(root.right));
    }

    // Diameter — longest path between any two nodes
    private int diameter = 0;
    public int diameterOfBinaryTree(TreeNode root) {
        height(root);
        return diameter;
    }
    private int height(TreeNode node) {
        if (node == null) return 0;
        int left  = height(node.left);
        int right = height(node.right);
        diameter = Math.max(diameter, left + right); // update global max
        return 1 + Math.max(left, right);
    }

    // Validate BST
    public boolean isValidBST(TreeNode root) {
        return validate(root, Long.MIN_VALUE, Long.MAX_VALUE);
    }
    private boolean validate(TreeNode node, long min, long max) {
        if (node == null) return true;
        if (node.val <= min || node.val >= max) return false;
        return validate(node.left, min, node.val) &&
               validate(node.right, node.val, max);
    }

    // Lowest Common Ancestor
    public TreeNode lowestCommonAncestor(TreeNode root, TreeNode p, TreeNode q) {
        if (root == null || root == p || root == q) return root;
        TreeNode left  = lowestCommonAncestor(root.left, p, q);
        TreeNode right = lowestCommonAncestor(root.right, p, q);
        // If both sides found something — current node is LCA
        if (left != null && right != null) return root;
        return left != null ? left : right;
    }
}
```

---

## Java Template — Tree DFS (most problems follow this)

```java
// "Trust the recursion" template
ReturnType dfs(TreeNode node) {
    if (node == null) return BASE_CASE;

    ReturnType leftResult  = dfs(node.left);
    ReturnType rightResult = dfs(node.right);

    // Compute current node's contribution from children's results
    return compute(node, leftResult, rightResult);
}
```

---

## LeetCode Problems

1. **[Easy]** [Maximum Depth of Binary Tree](https://leetcode.com/problems/maximum-depth-of-binary-tree/)
2. **[Easy]** [Invert Binary Tree](https://leetcode.com/problems/invert-binary-tree/)
3. **[Medium]** [Binary Tree Level Order Traversal](https://leetcode.com/problems/binary-tree-level-order-traversal/)

---

## Hands-On Exercises

### Exercise 1 — Symmetric Tree (Easy)
**Problem:** Check if a tree is a mirror of itself.

### Exercise 2 — Path Sum (Easy/Medium)
**Problem:** Given a tree and target sum, check if any root-to-leaf path has that sum.

### Exercise 3 — Binary Tree Right Side View (Medium)
**Problem:** Return the values visible from the right side (rightmost node of each level).
**Hint:** BFS — take last element of each level.

### Exercise 4 — Flatten Binary Tree to Linked List (Medium)
**Problem:** Flatten in-place to a linked list in pre-order.

### Exercise 5 — BST Iterator (Medium)
**Problem:** Implement in-order iterator with `next()` and `hasNext()` methods using O(h) extra space.

---

## Common Mistakes to Avoid
1. **Not handling null nodes first** — every recursive function must check `if (node == null)` before accessing `node.left` or `node.right`.
2. **Mutation in global state during recursion** — if you update a global variable (like `diameter`), make sure the recursive calls still return the correct local value.
3. **Using wrong comparison for BST validation** — you need `< min` and `> max` bounds, not just comparing with parent.
4. **Queue vs Stack confusion for BFS/DFS** — BFS uses Queue, DFS uses Stack (or recursion).
5. **Forgetting to add children to the queue in BFS** — the most common BFS bug.

---

## Interview Questions

**Q1:** What are the four types of tree traversal and their use cases?
- In-order: sorted output for BST
- Pre-order: copying tree, serialization
- Post-order: deletion, subtree computations
- Level-order (BFS): level-by-level processing

**Q2:** How do you find the LCA of two nodes in a binary tree?
- Post-order DFS. If current node is p or q, return it. If both children return non-null, current is LCA. Otherwise return whichever is non-null.

**Q3:** What is the time/space complexity of tree traversal?
- Time: O(n) for all traversals (visit each node once)
- Space: O(h) for DFS (h = height, worst O(n) for skewed tree, best O(log n) balanced); O(n) for BFS

**Q4:** How do you validate a BST?
- Pass min/max bounds through recursion. Left subtree: max = parent.val. Right subtree: min = parent.val. Use Long.MIN/MAX to handle extreme int values at root.

**Q5:** How would you serialize and deserialize a binary tree?
- Pre-order traversal with null markers as strings; split string to array on deserialization; use a queue to reconstruct

---

## Checklist — Before Moving On
- [ ] I can implement all four traversals from memory
- [ ] I can write "trust the recursion" solutions without hesitation
- [ ] I've validated a BST with the min/max bounds approach
- [ ] I've solved all 3 LeetCode problems
- [ ] I can explain time/space complexity for any traversal
