# Module 6.5 — Interview Prep: Coding Rounds

## Overview
Coding rounds test your DSA knowledge from Phase 2 under time pressure. This module structures your final 4-week preparation: what to practice, in what order, at what level, and how to perform in the actual interview.

**Estimated time:** 4 weeks of practice (this module is a guide, not content)

---

## The Reality of SDE Coding Interviews

```
Round structure (typical):
- Phone screen:    1 Easy to 1 Medium (30–45 minutes, often on HackerRank)
- Technical Round 1: 1–2 Medium (45–60 minutes, live coding on screen share)
- Technical Round 2: 1 Medium + 1 Hard OR 1 Medium + system design discussion
- Bar Raiser (FAANG): 2 Mediums in 45 minutes

What interviewers evaluate:
1. Did you understand the problem? (Ask clarifying questions first)
2. Did you think aloud? (Verbalize your approach)
3. Is the code correct? (All test cases pass)
4. Is it efficient? (Discuss Big-O, optimise from brute force)
5. Did you handle edge cases? (null, empty, single element, overflow)
```

---

## 4-Week Preparation Plan

### Week 1 — Warm Up (Recall Phase 2)

**Goal:** Get back into problem-solving mode. Solve 10–12 problems.

**Focus areas:** Arrays, Strings, HashMap (the most common topics)

| Day | Topic | LeetCode Problems |
|-----|-------|------------------|
| Mon | Arrays + Two Pointers | 1, 167, 15, 11 |
| Tue | HashMap | 1, 49, 128, 242 |
| Wed | Strings | 3, 76, 424, 567 |
| Thu | Prefix Sum | 560, 325, 974 |
| Fri | Stack | 20, 739, 84, 42 |
| Sat | Review + redo any you got wrong | |
| Sun | Mock interview (Pramp or peer) | |

---

### Week 2 — Core Patterns

**Goal:** Solidify tree, graph, binary search, backtracking.

| Day | Topic | LeetCode Problems |
|-----|-------|------------------|
| Mon | Binary Trees | 104, 226, 102, 236 |
| Tue | BST | 98, 230, 450, 701 |
| Wed | BFS/Graphs | 200, 994, 207, 133 |
| Thu | Binary Search | 704, 33, 875, 153 |
| Fri | Backtracking | 46, 78, 39, 22 |
| Sat | Sliding window | 121, 3, 424, 76 |
| Sun | Mock interview | |

---

### Week 3 — Dynamic Programming

**Goal:** Recognize DP patterns, write bottom-up solutions.

| Day | Topic | LeetCode Problems |
|-----|-------|------------------|
| Mon | 1D DP | 70, 198, 322, 91 |
| Tue | Grid DP | 62, 63, 64, 120 |
| Wed | Subsequences | 1143, 516, 300, 1035 |
| Thu | Knapsack variants | 416, 494, 518, 474 |
| Fri | Intervals | 435, 452, 56 |
| Sat | Redo all DP problems you got wrong | |
| Sun | Mock interview + review week | |

---

### Week 4 — Mock Interviews + Company-Specific Prep

**Goal:** Simulate real interview conditions.

**Schedule:**
- Days 1–3: 2 mock interviews per day (alone or with peer)
- Days 4–5: Review "Blind 75" list — any problem you can't solve in 20 min → re-study
- Days 6–7: Rest + mental preparation

---

## The Interview Performance Framework

### Before Writing Any Code

```
1. Read the entire problem (don't start before you read all constraints)
2. Ask clarifying questions:
   - "Should I handle null input?"
   - "Are there duplicates in the input?"
   - "What are the size constraints?"
   - "Is the array sorted?"
3. State your understanding: "So I need to find X given Y, returning Z"
4. Think out loud: "My first thought is a brute force O(n²)..."
5. Get agreement on approach BEFORE coding: "Does a HashMap approach make sense here?"
```

---

### While Coding

```java
// Template — how to write clean interview code fast

// Step 1: Handle edge cases first
if (nums == null || nums.length == 0) return result;

// Step 2: Initialise data structures with meaningful names
Map<Integer, Integer> indexMap = new HashMap<>();  // value -> index
int maxLen = 0;

// Step 3: Write the main loop with clear variable names
for (int right = 0; right < nums.length; right++) {
    // Comment: explain WHAT you're doing, not HOW
    // "Check if complement exists in map"
    int complement = target - nums[right];
    if (indexMap.containsKey(complement)) {
        maxLen = Math.max(maxLen, right - indexMap.get(complement));
    }
    indexMap.put(nums[right], right);
}

// Step 4: Return result
return maxLen;
```

---

### After Writing Code

```
1. Trace through your example: "Let me trace this with [1,2,3]..."
2. Test edge cases: "What if input is empty? What if all elements are same?"
3. State complexity: "This is O(n) time and O(n) space"
4. Discuss optimisation: "If memory is constrained, I could..."
```

---

## Common Patterns Frequency (Banking/Fintech interviews)

```
Pattern                    Frequency at Fintech/Banking
─────────────────────────────────────────────────────
HashMap / Two Sum           ████████████████████  (Very High)
Sliding Window              ████████████████████  (Very High)
Binary Search               ███████████████       (High)
BFS / Graph traversal       ████████████████      (High)
Tree DFS                    ████████████████      (High)
Dynamic Programming         ████████████          (Medium-High)
Stack / Monotonic           ████████              (Medium)
Backtracking                ██████                (Medium)
Heap / Priority Queue       ██████                (Medium)
Trie                        ████                  (Lower)
Segment Tree                ██                    (Rare)
```

---

## Time Management During Interview

```
45-minute interview:
- 0–5 min:   Read + clarify + discuss approach (DON'T START CODING YET)
- 5–30 min:  Code the solution
- 30–35 min: Test with provided examples + your own edge cases
- 35–40 min: Discuss complexity (Big-O time and space)
- 40–45 min: Discuss follow-up questions (optimisations, extensions)

If you're stuck:
- Start with brute force (even O(n²)) and iterate
- "Let me start with a simpler approach and optimise"
- Draw the problem on whiteboard/notepad
- Ask for a hint: "I'm thinking prefix sum might apply here — does that sound right?"
```

---

## Top 30 Problems to Master (The "Must-Solve" List)

| # | Problem | Pattern | Difficulty |
|---|---------|---------|------------|
| 1 | Two Sum | HashMap | Easy |
| 2 | Valid Parentheses | Stack | Easy |
| 3 | Best Time to Buy/Sell Stock | Sliding Window | Easy |
| 4 | Binary Search | Binary Search | Easy |
| 5 | Maximum Subarray | Kadane's | Easy |
| 6 | Longest Substring Without Repeating | Sliding Window | Medium |
| 7 | 3Sum | Sorting + Two Pointers | Medium |
| 8 | Product of Array Except Self | Prefix Sum | Medium |
| 9 | Group Anagrams | HashMap | Medium |
| 10 | Top K Frequent Elements | Heap / Bucket Sort | Medium |
| 11 | Binary Tree Level Order | BFS | Medium |
| 12 | Number of Islands | DFS/BFS | Medium |
| 13 | Clone Graph | BFS + HashMap | Medium |
| 14 | Course Schedule | Topological Sort | Medium |
| 15 | Maximum Depth of Tree | DFS | Easy |
| 16 | Validate BST | DFS + bounds | Medium |
| 17 | LCA of Binary Tree | DFS | Medium |
| 18 | Find Minimum in Rotated Array | Binary Search | Medium |
| 19 | Search in Rotated Array | Binary Search | Medium |
| 20 | Container With Most Water | Two Pointers | Medium |
| 21 | Coin Change | DP | Medium |
| 22 | Climbing Stairs | DP | Easy |
| 23 | House Robber | DP | Medium |
| 24 | Longest Common Subsequence | 2D DP | Medium |
| 25 | Word Break | DP | Medium |
| 26 | Permutations | Backtracking | Medium |
| 27 | Subsets | Backtracking | Medium |
| 28 | Combination Sum | Backtracking | Medium |
| 29 | Merge Intervals | Sorting | Medium |
| 30 | Minimum Window Substring | Sliding Window | Hard |

---

## Mindset Reminders

```
❗ Think aloud always — silence is your enemy. Interviewers can't help or guide silence.
❗ NEVER say "I don't know" without following with "...but let me think through it"
❗ Brute force first, then optimise — a working O(n²) is worth more than a broken O(n)
❗ Use examples to verify — trace through at least one example before claiming done
❗ Be honest — "I'm not 100% sure about this edge case, let me verify..."
❗ Time complexity matters — always state it at the end even if not asked
```

---

## Resources

| Resource | What for | Link |
|----------|----------|------|
| LeetCode | Problem practice | leetcode.com |
| NeetCode | Video solutions + roadmap | neetcode.io |
| Blind 75 | Essential problem list | See GitHub, NeetCode |
| Pramp | Free peer mock interviews | pramp.com |
| AlgoExpert | Structured course (paid) | algoexpert.io |
| Striver SDE Sheet | Comprehensive problem list | takeuforward.org |
| ByteByteGo | System design | bytebytego.com |

---

## Checklist — Before Your First Interview
- [ ] I can solve all 30 "must-solve" problems without hints in < 20 minutes each
- [ ] I can state time and space complexity confidently
- [ ] I practiced at least 5 mock interviews under real conditions
- [ ] I handle null/empty input in every solution
- [ ] I talk throughout my thinking process (I've practiced this out loud)
