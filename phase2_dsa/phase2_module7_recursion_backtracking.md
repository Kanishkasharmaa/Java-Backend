# Module 2.7 — Recursion & Backtracking

## Overview
Recursion is the foundation of tree traversal, divide-and-conquer, and dynamic programming. Backtracking is systematic trial-and-error — explore a path, backtrack when stuck, try the next option. These patterns appear constantly in combinatorics problems (permutations, subsets, combinations) and constraint satisfaction (N-Queens, Sudoku).

**Estimated time:** 7–8 hours

---

## Prerequisites
- Module 2.3 — Trees (practised recursion) ✅
- Module 2.4 — Graphs (DFS is recursive backtracking) ✅

---

## Learning Objectives
By the end of this module, you will be able to:
- Write recursive solutions with proper base cases
- Identify when a problem needs backtracking
- Implement permutations, combinations, and subsets
- Prune search trees to optimise backtracking performance
- Convert between recursive and iterative solutions

---

## Pattern Recognition

| Problem Clue | Pattern |
|-------------|---------|
| "All permutations / arrangements" | Backtracking with `used[]` array |
| "All subsets / power set" | Backtracking: include or exclude |
| "All combinations that sum to" | Backtracking with pruning |
| "Word search in grid" | Backtracking on 2D grid |
| "Generate parentheses" | Backtracking: track open/close count |
| "Divide and conquer" | Recursion splitting problem in half |

---

## Core Concepts

### Concept 1 — Recursion Mindset

```java
// Trust the recursion — define base case and recursive case
// Don't try to trace through the entire execution

// Factorial
int factorial(int n) {
    if (n <= 1) return 1;    // base case
    return n * factorial(n - 1); // recursive case: trust that f(n-1) is correct
}

// Fibonacci with memoisation (top-down DP)
int fib(int n, int[] memo) {
    if (n <= 1) return n;                   // base case
    if (memo[n] != 0) return memo[n];      // cached
    return memo[n] = fib(n-1, memo) + fib(n-2, memo); // compute and cache
}
```

---

### Concept 2 — Backtracking Template

```java
// THE backtracking template — memorise this
void backtrack(List<List<Integer>> results, List<Integer> current, /* other params */) {
    // Base case: solution complete
    if (isSolutionComplete(current)) {
        results.add(new ArrayList<>(current)); // ALWAYS copy — not reference!
        return;
    }

    for (/* each choice */) {
        if (!isValid(choice)) continue; // pruning

        current.add(choice);     // make choice
        backtrack(results, current, /* updated params */);
        current.remove(current.size() - 1); // undo choice (backtrack)
    }
}
```

---

### Concept 3 — Subsets (Power Set)

```java
public List<List<Integer>> subsets(int[] nums) {
    List<List<Integer>> result = new ArrayList<>();
    backtrackSubsets(result, new ArrayList<>(), nums, 0);
    return result;
}

private void backtrackSubsets(List<List<Integer>> result, List<Integer> current,
                               int[] nums, int start) {
    result.add(new ArrayList<>(current)); // add current subset (including empty)

    for (int i = start; i < nums.length; i++) {
        current.add(nums[i]);
        backtrackSubsets(result, current, nums, i + 1); // start+1 avoids reuse
        current.remove(current.size() - 1); // backtrack
    }
}
// Input: [1,2,3] → [[],[1],[1,2],[1,2,3],[1,3],[2],[2,3],[3]]
```

---

### Concept 4 — Permutations

```java
public List<List<Integer>> permute(int[] nums) {
    List<List<Integer>> result = new ArrayList<>();
    boolean[] used = new boolean[nums.length];
    backtrackPermute(result, new ArrayList<>(), nums, used);
    return result;
}

private void backtrackPermute(List<List<Integer>> result, List<Integer> current,
                               int[] nums, boolean[] used) {
    if (current.size() == nums.length) {
        result.add(new ArrayList<>(current));
        return;
    }
    for (int i = 0; i < nums.length; i++) {
        if (used[i]) continue;
        used[i] = true;
        current.add(nums[i]);
        backtrackPermute(result, current, nums, used);
        current.remove(current.size() - 1);
        used[i] = false;
    }
}
```

---

### Concept 5 — Combination Sum (with Pruning)

```java
public List<List<Integer>> combinationSum(int[] candidates, int target) {
    Arrays.sort(candidates); // sort enables pruning
    List<List<Integer>> result = new ArrayList<>();
    backtrackCombo(result, new ArrayList<>(), candidates, target, 0);
    return result;
}

private void backtrackCombo(List<List<Integer>> result, List<Integer> current,
                             int[] candidates, int remaining, int start) {
    if (remaining == 0) { result.add(new ArrayList<>(current)); return; }

    for (int i = start; i < candidates.length; i++) {
        if (candidates[i] > remaining) break; // PRUNING: sorted array, no point going further
        current.add(candidates[i]);
        backtrackCombo(result, current, candidates, remaining - candidates[i], i); // i (not i+1): allow reuse
        current.remove(current.size() - 1);
    }
}
```

---

### Concept 6 — Generate Parentheses

```java
public List<String> generateParenthesis(int n) {
    List<String> result = new ArrayList<>();
    backtrackParens(result, new StringBuilder(), 0, 0, n);
    return result;
}

private void backtrackParens(List<String> result, StringBuilder current,
                              int open, int close, int n) {
    if (current.length() == 2 * n) {
        result.add(current.toString());
        return;
    }
    if (open < n) {
        current.append('(');
        backtrackParens(result, current, open + 1, close, n);
        current.deleteCharAt(current.length() - 1); // backtrack
    }
    if (close < open) {
        current.append(')');
        backtrackParens(result, current, open, close + 1, n);
        current.deleteCharAt(current.length() - 1); // backtrack
    }
}
```

---

## LeetCode Problems

1. **[Medium]** [Subsets](https://leetcode.com/problems/subsets/) — power set
2. **[Medium]** [Combination Sum](https://leetcode.com/problems/combination-sum/) — with repetition
3. **[Medium]** [Generate Parentheses](https://leetcode.com/problems/generate-parentheses/)

---

## Hands-On Exercises

### Exercise 1 — Permutations II (Medium)
**Problem:** Return all unique permutations of an array that may contain duplicates.
**Hint:** Sort, then skip duplicate choices at same level.

### Exercise 2 — Word Search (Medium)
**Problem:** Find if word exists in a 2D board via adjacent cells.
**Hint:** DFS + backtracking (mark visited, unmark on backtrack).

### Exercise 3 — N-Queens (Hard)
**Problem:** Place N queens on N×N board so no two attack each other.
**Hint:** Backtrack row by row, prune if column/diagonal conflicts.

### Exercise 4 — Letter Combinations (Medium)
**Problem:** All possible letter combinations from phone digits.
**Input:** "23" → ["ad","ae","af","bd","be","bf","cd","ce","cf"]

### Exercise 5 — Palindrome Partitioning (Medium)
**Problem:** Partition string such that every substring is a palindrome. Return all partitions.

---

## Common Mistakes to Avoid
1. **Forgetting to copy the current list** when adding to results — `results.add(current)` adds a reference; use `results.add(new ArrayList<>(current))`.
2. **Not backtracking** — if you add a choice, you must remove it before the loop moves to the next choice.
3. **Exponential without pruning** — sort input and add `break` when choice exceeds remaining target.
4. **Stack overflow** — for very large inputs, consider iterative approaches or increase stack size.
5. **Wrong start index in combinations** — passing `i` allows reuse; passing `i+1` prevents reuse.

---

## Interview Questions

**Q1:** What is the difference between recursion and backtracking?
- Recursion: divide-and-conquer, assuming sub-problems are correct
- Backtracking: exhaustive search with pruning — explore all choices, undo when path fails

**Q2:** How do you handle duplicate elements in permutation/combination problems?
- Sort the array first; skip `if (i > start && nums[i] == nums[i-1])` at each recursion level

**Q3:** How do you balance between recursion depth and stack limits?
- Java default stack is ~512k (configurable with `-Xss`). For deep recursion (>10k levels), convert to iterative with explicit stack.

**Q4:** Explain the time complexity of generating all subsets?
- 2^n subsets, each takes O(n) to copy → O(n * 2^n) total

**Q5:** How do you prune a backtracking search tree?
- Stop early: `if (remaining < 0) return` or `if (candidates[i] > remaining) break` (with sorting)
- Constraint checking: only add to current if valid (N-Queens)

---

## Checklist — Before Moving On
- [ ] I can implement the backtracking template from memory
- [ ] I understand the difference between subsets (no reuse) and combination sum (with reuse)
- [ ] I always copy the current list before adding to results
- [ ] I've solved all 3 LeetCode problems
- [ ] I can explain time complexity of permutation/subset generation
