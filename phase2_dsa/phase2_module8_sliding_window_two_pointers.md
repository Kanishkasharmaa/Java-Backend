# Module 2.8 — Sliding Window & Two Pointers

## Overview
Sliding window transforms O(n²) brute-force solutions into O(n) by maintaining a "window" that expands and contracts as it traverses the array. Two pointers is a related technique where two indices move independently to process arrays efficiently. Together, these are two of the most important interview patterns to recognise.

**Estimated time:** 5–6 hours

---

## Prerequisites
- Module 2.1 — Arrays & Strings ✅

---

## Learning Objectives
By the end of this module, you will be able to:
- Identify when a problem can be solved with a sliding window
- Implement fixed-window and variable-window patterns
- Solve string and array problems with two pointers
- Handle the "at most K distinct elements" family of problems

---

## Pattern Recognition

| Problem Clue | Pattern |
|-------------|---------|
| "Longest/shortest subarray/substring with condition" | Variable sliding window |
| "Maximum/minimum of all subarrays of size K" | Fixed sliding window |
| "Pair/triplet with sum X" | Two pointers (sorted) |
| "Remove duplicates in-place" | Slow/fast pointers |
| "At most K distinct characters" | Variable window + HashMap |
| "Find all permutations of pattern in string" | Fixed window + frequency check |

---

## Core Concepts

### Concept 1 — Fixed Window

```java
// Maximum sum of any subarray of size k
public int maxSumSubarray(int[] nums, int k) {
    int windowSum = 0;
    // Build first window
    for (int i = 0; i < k; i++) windowSum += nums[i];

    int maxSum = windowSum;
    // Slide: add new element, remove oldest
    for (int i = k; i < nums.length; i++) {
        windowSum += nums[i] - nums[i - k];
        maxSum = Math.max(maxSum, windowSum);
    }
    return maxSum;
}
```

---

### Concept 2 — Variable Window

```java
// Longest substring without repeating characters
public int lengthOfLongestSubstring(String s) {
    Map<Character, Integer> lastSeen = new HashMap<>();
    int maxLen = 0, left = 0;

    for (int right = 0; right < s.length(); right++) {
        char c = s.charAt(right);
        // If char was seen and is inside our window, shrink window from left
        if (lastSeen.containsKey(c) && lastSeen.get(c) >= left) {
            left = lastSeen.get(c) + 1;
        }
        lastSeen.put(c, right);
        maxLen = Math.max(maxLen, right - left + 1);
    }
    return maxLen;
}

// Minimum window substring — smallest window in s containing all chars of t
public String minWindow(String s, String t) {
    Map<Character, Integer> need = new HashMap<>();
    for (char c : t.toCharArray()) need.merge(c, 1, Integer::sum);

    int left = 0, formed = 0, required = need.size();
    int minLen = Integer.MAX_VALUE, minLeft = 0;
    Map<Character, Integer> window = new HashMap<>();

    for (int right = 0; right < s.length(); right++) {
        char c = s.charAt(right);
        window.merge(c, 1, Integer::sum);
        if (need.containsKey(c) && window.get(c).equals(need.get(c))) formed++;

        // Shrink window from left while all chars are covered
        while (formed == required) {
            if (right - left + 1 < minLen) {
                minLen = right - left + 1;
                minLeft = left;
            }
            char lc = s.charAt(left++);
            window.merge(lc, -1, Integer::sum);
            if (need.containsKey(lc) && window.get(lc) < need.get(lc)) formed--;
        }
    }
    return minLen == Integer.MAX_VALUE ? "" : s.substring(minLeft, minLeft + minLen);
}
```

---

### Concept 3 — Two Pointers (Sorted Array)

```java
// Three Sum — all triplets that sum to zero
public List<List<Integer>> threeSum(int[] nums) {
    Arrays.sort(nums);
    List<List<Integer>> result = new ArrayList<>();

    for (int i = 0; i < nums.length - 2; i++) {
        if (i > 0 && nums[i] == nums[i-1]) continue; // skip duplicates

        int left = i + 1, right = nums.length - 1;
        while (left < right) {
            int sum = nums[i] + nums[left] + nums[right];
            if (sum == 0) {
                result.add(List.of(nums[i], nums[left], nums[right]));
                while (left < right && nums[left] == nums[left+1]) left++;
                while (left < right && nums[right] == nums[right-1]) right--;
                left++; right--;
            } else if (sum < 0) left++;
            else right--;
        }
    }
    return result;
}
```

---

## Java Template — Variable Sliding Window

```java
// Template: longest/minimum window satisfying some condition
int left = 0, maxLen = 0; // or minLen = Integer.MAX_VALUE
// Some state (Map, counter, etc.)

for (int right = 0; right < n; right++) {
    // 1. Expand: add nums[right] to window state

    // 2. Shrink: while window is invalid (or optimise for minimum)
    while (!isValid(window)) {
        // Remove nums[left] from window state
        left++;
    }

    // 3. Update answer
    maxLen = Math.max(maxLen, right - left + 1);
}
return maxLen;
```

---

## LeetCode Problems

1. **[Medium]** [Longest Substring Without Repeating Characters](https://leetcode.com/problems/longest-substring-without-repeating-characters/)
2. **[Medium]** [3Sum](https://leetcode.com/problems/3sum/)
3. **[Hard]** [Minimum Window Substring](https://leetcode.com/problems/minimum-window-substring/)

---

## Hands-On Exercises

### Exercise 1 — Max Consecutive Ones III (Medium)
**Problem:** Given binary array, max consecutive 1s if you can flip at most K zeros.

### Exercise 2 — Fruit Into Baskets (Medium)
**Problem:** Pick fruits from row with only 2 baskets (2 distinct types). Max fruits you can pick.

### Exercise 3 — Longest Repeating Character Replacement (Medium)
**Problem:** Length of longest substring where you can replace at most K chars to make all same.

### Exercise 4 — Subarray Product Less Than K (Medium)
**Problem:** Count subarrays with product less than K.

### Exercise 5 — Sliding Window Maximum (Hard)
**Problem:** Maximum in every window of size k. O(n) solution.
**Hint:** Monotonic deque.

---

## Common Mistakes to Avoid
1. **Not shrinking the window when invalid** — the while loop must run until window is valid again.
2. **Using wrong window size formula** — window size is `right - left + 1` (inclusive both ends).
3. **Not handling duplicate skipping in three-sum** — leads to duplicate triplets in results.
4. **Comparing Integer objects with `==`** (from HashMap) — use `.equals()` or `intValue()`.
5. **Overcomplicating fixed window** — fixed window only needs `sum += new - old` without inner loop.

---

## Interview Questions

**Q1:** How do you decide between fixed vs variable sliding window?
- Fixed: the window size is given in the problem ("subarrays of size K")
- Variable: the window size changes based on a condition ("longest/shortest subarray where...")

**Q2:** What is the time complexity of sliding window algorithms?
- O(n) — each element enters and leaves the window at most once, even with the inner while loop

**Q3:** How does the two-pointer technique differ from sliding window?
- Both use two indices, but "two pointers" typically refers to arrays processed from two ends (opposite directions), while sliding window moves both pointers from left to right

**Q4:** When do you use a HashMap vs a frequency array in sliding window?
- Frequency array (int[26]): when the character set is small and known (lowercase letters)
- HashMap: when character set is large or unknown (all Unicode chars)

**Q5:** Explain the "at most K distinct characters" pattern.
- Variable window; use HashMap to track char frequencies; shrink from left when `map.size() > K`

---

## Checklist — Before Moving On
- [ ] I can implement fixed and variable window patterns from memory
- [ ] I can solve three-sum with duplicate handling
- [ ] I understand the sliding window template and when to apply it
- [ ] I've solved all 3 LeetCode problems
- [ ] I've implemented the sliding window maximum using monotonic deque
