# Module 2.9 — Dynamic Programming Intro

## Overview
Dynamic Programming (DP) is the most intimidating topic in DSA — but it's really just recognising that a problem has overlapping subproblems and an optimal substructure, then solving each subproblem exactly once. This module focuses on the most common DP patterns that appear in interviews: 1D DP (Fibonacci variants), 2D DP (grid/string comparison), and the 0/1 knapsack family.

**Estimated time:** 10–12 hours (DP takes time — invest it)

---

## Prerequisites
- Module 2.7 — Recursion & Backtracking ✅ (DP = memoised recursion)

---

## Learning Objectives
By the end of this module, you will be able to:
- Identify if a problem is solvable with DP (overlapping subproblems + optimal substructure)
- Convert a recursive solution to memoised top-down DP
- Convert memoised DP to bottom-up tabulation
- Solve classic 1D and 2D DP problems
- Optimise space from O(n²) to O(n) for certain DP problems

---

## Pattern Recognition

| Problem Clue | Pattern |
|-------------|---------|
| "Max/min ways to do X" | 1D DP (Fibonacci family) |
| "Can we achieve X?" | Boolean DP |
| "Count ways to do X" | Count DP |
| "Two sequences — LCS/Edit" | 2D DP |
| "0/1 include or exclude" | 0/1 Knapsack |
| "Unbounded items" | Unbounded Knapsack |
| "Partition into two equal subsets" | Subset Sum DP |

---

## Core Concepts

### Concept 1 — The DP Mindset

Three steps to every DP problem:
1. **Identify subproblem** — what is `dp[i]` representing?
2. **Write the recurrence** — how does `dp[i]` relate to smaller subproblems?
3. **Identify base cases** — what are the smallest inputs you can answer directly?

```java
// Fibonacci — the simplest DP to build intuition

// Step 1: Naive recursion — O(2^n)
int fib(int n) {
    if (n <= 1) return n;
    return fib(n-1) + fib(n-2);
}

// Step 2: Top-down (memoisation) — O(n) time, O(n) space
int fib(int n, int[] memo) {
    if (n <= 1) return n;
    if (memo[n] != -1) return memo[n];
    return memo[n] = fib(n-1, memo) + fib(n-2, memo);
}

// Step 3: Bottom-up (tabulation) — O(n) time, O(n) space
int fib(int n) {
    if (n <= 1) return n;
    int[] dp = new int[n + 1];
    dp[0] = 0; dp[1] = 1;
    for (int i = 2; i <= n; i++) dp[i] = dp[i-1] + dp[i-2];
    return dp[n];
}

// Step 4: Space optimised — O(1) space (only need last 2 values)
int fib(int n) {
    if (n <= 1) return n;
    int prev2 = 0, prev1 = 1;
    for (int i = 2; i <= n; i++) {
        int curr = prev1 + prev2;
        prev2 = prev1; prev1 = curr;
    }
    return prev1;
}
```

---

### Concept 2 — Climbing Stairs / House Robber (1D DP)

```java
// Climbing stairs — how many ways to reach the top (1 or 2 steps)
// dp[i] = ways to reach step i
// dp[i] = dp[i-1] + dp[i-2] (come from step i-1 or i-2)
public int climbStairs(int n) {
    if (n <= 2) return n;
    int[] dp = new int[n + 1];
    dp[1] = 1; dp[2] = 2;
    for (int i = 3; i <= n; i++) dp[i] = dp[i-1] + dp[i-2];
    return dp[n];
}

// House Robber — max money without robbing adjacent houses
// dp[i] = max money robbing houses 0..i
// dp[i] = max(dp[i-1], dp[i-2] + nums[i])
public int rob(int[] nums) {
    if (nums.length == 1) return nums[0];
    int prev2 = nums[0], prev1 = Math.max(nums[0], nums[1]);
    for (int i = 2; i < nums.length; i++) {
        int curr = Math.max(prev1, prev2 + nums[i]);
        prev2 = prev1; prev1 = curr;
    }
    return prev1;
}
```

---

### Concept 3 — Longest Common Subsequence (2D DP)

```java
// LCS — classic 2D DP
// dp[i][j] = LCS length of s1[0..i-1] and s2[0..j-1]
public int longestCommonSubsequence(String s1, String s2) {
    int m = s1.length(), n = s2.length();
    int[][] dp = new int[m + 1][n + 1]; // extra row/col for empty string base case

    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            if (s1.charAt(i-1) == s2.charAt(j-1))
                dp[i][j] = 1 + dp[i-1][j-1]; // chars match: extend LCS
            else
                dp[i][j] = Math.max(dp[i-1][j], dp[i][j-1]); // take best of excluding either
        }
    }
    return dp[m][n];
}
```

---

### Concept 4 — 0/1 Knapsack

```java
// 0/1 Knapsack: pick items with weights/values to maximise value within capacity W
// dp[i][w] = max value using first i items with capacity w
public int knapsack(int[] weights, int[] values, int W) {
    int n = weights.length;
    int[][] dp = new int[n + 1][W + 1];

    for (int i = 1; i <= n; i++) {
        for (int w = 0; w <= W; w++) {
            dp[i][w] = dp[i-1][w]; // don't take item i
            if (weights[i-1] <= w)
                dp[i][w] = Math.max(dp[i][w], dp[i-1][w - weights[i-1]] + values[i-1]);
        }
    }
    return dp[n][W];
}

// Coin Change — minimum coins to make amount (unbounded knapsack variant)
public int coinChange(int[] coins, int amount) {
    int[] dp = new int[amount + 1];
    Arrays.fill(dp, amount + 1); // fill with "impossible" sentinel
    dp[0] = 0; // base case: 0 coins for 0 amount

    for (int i = 1; i <= amount; i++) {
        for (int coin : coins) {
            if (coin <= i) dp[i] = Math.min(dp[i], dp[i - coin] + 1);
        }
    }
    return dp[amount] > amount ? -1 : dp[amount];
}
```

---

### Concept 5 — Edit Distance

```java
// Minimum operations (insert, delete, replace) to convert word1 to word2
// dp[i][j] = min ops to convert word1[0..i-1] to word2[0..j-1]
public int minDistance(String word1, String word2) {
    int m = word1.length(), n = word2.length();
    int[][] dp = new int[m + 1][n + 1];

    for (int i = 0; i <= m; i++) dp[i][0] = i; // delete all chars of word1
    for (int j = 0; j <= n; j++) dp[0][j] = j; // insert all chars of word2

    for (int i = 1; i <= m; i++) {
        for (int j = 1; j <= n; j++) {
            if (word1.charAt(i-1) == word2.charAt(j-1))
                dp[i][j] = dp[i-1][j-1]; // chars match: free
            else
                dp[i][j] = 1 + Math.min(dp[i-1][j-1],  // replace
                                Math.min(dp[i-1][j],     // delete
                                         dp[i][j-1]));   // insert
        }
    }
    return dp[m][n];
}
```

---

## Java Template — DP Problem Solving

```java
// Step 1: Define dp[i] or dp[i][j] semantics in English
// Step 2: Write base cases
// Step 3: Write recurrence relation
// Step 4: Fill table bottom-up (avoid recursion overhead)
// Step 5: Return dp[n] or dp[m][n]

// Always think: "What information do I need from smaller subproblems?"
```

---

## LeetCode Problems

1. **[Easy]** [Climbing Stairs](https://leetcode.com/problems/climbing-stairs/) — 1D DP
2. **[Medium]** [House Robber](https://leetcode.com/problems/house-robber/) — 1D DP
3. **[Medium]** [Coin Change](https://leetcode.com/problems/coin-change/) — unbounded knapsack

---

## Hands-On Exercises

### Exercise 1 — Unique Paths (Medium)
**Problem:** Robot in m×n grid moves only right or down. Count unique paths to bottom-right.
**dp[i][j]** = paths to cell (i, j).

### Exercise 2 — Longest Palindromic Subsequence (Medium)
**Problem:** Find length of longest palindromic subsequence.
**Hint:** dp[i][j] = longest palindromic subsequence in s[i..j].

### Exercise 3 — Partition Equal Subset Sum (Medium)
**Problem:** Can you partition array into two subsets with equal sum?
**Hint:** Subset Sum DP — can we form target = sum/2?

### Exercise 4 — Word Break (Medium)
**Problem:** Given string and word dictionary, can the string be segmented into dictionary words?
**Hint:** dp[i] = can s[0..i-1] be segmented?

### Exercise 5 — Longest Increasing Subsequence (Medium)
**Problem:** Find length of LIS in array.
**Hint 1:** O(n²) DP: dp[i] = LIS ending at index i.
**Hint 2:** O(n log n): patience sorting with binary search.

---

## Common Mistakes to Avoid
1. **Not defining dp semantics clearly** — if you can't state in plain English what `dp[i]` means, you can't write the recurrence.
2. **Wrong base case** — off by one in initialiation is the most common bug. Draw the table for small inputs.
3. **Forgetting to initialise with sentinel values** — for minimum problems, fill with `Integer.MAX_VALUE` or a large number (not 0!).
4. **Starting loop from wrong index** — bottom-up usually starts at 1 (with 0 as base case).
5. **Not optmising space when possible** — 2D dp often reduces to 1D if you process row by row.

---

## Interview Questions

**Q1:** What are the two conditions for a problem to be solvable with DP?
- Overlapping subproblems: same sub-problems solved many times in naive recursion
- Optimal substructure: optimal solution to the problem contains optimal solutions to subproblems

**Q2:** Explain top-down vs bottom-up DP
- Top-down (memoisation): recursive + cache; natural to thought process; stack overhead; only computes needed states
- Bottom-up (tabulation): iterative; no stack; requires figuring out the right order; usually faster and preferred

**Q3:** How do you identify the DP recurrence?
- Ask: "For dp[i], which previously computed values contribute to it?"
- Often: dp[i] relates to dp[i-1], dp[i-2], or dp[i][j] relates to dp[i-1][j-1], dp[i-1][j], dp[i][j-1]

**Q4:** What is the time and space complexity of LCS?
- Time: O(m * n) — filling an m+1 by n+1 table
- Space: O(m * n) for the table, or O(n) if optimised to keep only two rows

**Q5:** How is coin change different from 0/1 knapsack?
- 0/1 knapsack: each item can be used at most once → iterate items in outer loop, stay at dp[i-1] for previous items
- Coin change (unbounded): each coin can be used multiple times → for each amount, check all coins (inner loop over all coins, not items)

---

## Checklist — Before Moving On
- [ ] I can convert a naive recursive solution to memoised DP
- [ ] I can write bottom-up DP for 1D and 2D problems
- [ ] I understand 0/1 knapsack vs unbounded knapsack
- [ ] I've solved all 3 LeetCode problems
- [ ] I can write LCS and edit distance from memory
- [ ] I know how to optimise 2D DP to 1D space
