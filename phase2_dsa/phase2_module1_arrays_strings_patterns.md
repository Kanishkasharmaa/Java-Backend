# Module 2.1 — Arrays & Strings Patterns

## Overview
Arrays and strings are the foundation of every DSA interview. Almost every "easy" problem and most "mediums" at top tech companies boils down to knowing 4–5 core patterns: two pointers, prefix sums, sliding window (see Module 2.8), frequency maps, and the art of in-place manipulation. This module drills those patterns specifically in Java.

**Why it matters:** Arrays and strings come up in 60–70% of first-round coding interviews. You must be able to recognise the pattern within 2 minutes of reading the problem.

**Estimated time:** 6–8 hours

---

## Prerequisites
- Java basics, collections ✅
- Module 1.3 — Collections (for HashMap usage) ✅

---

## Learning Objectives
By the end of this module, you will be able to:
- Apply the two-pointer technique to solve array problems
- Use prefix sums to answer range query problems in O(1)
- Manipulate strings efficiently using `StringBuilder`
- Use frequency arrays and `HashMap` for character counting
- Recognise the pattern a problem is asking for within 2 minutes

---

## Pattern Recognition

**When you see these clues → use these patterns:**

| Problem Clue | Pattern |
|-------------|---------|
| "Find pair with sum X" | Two pointers (sorted) or HashMap |
| "Subarray with max sum" | Kadane's / prefix sum |
| "Anagram / permutation check" | Frequency array or HashMap |
| "In-place reversal" | Two pointers from both ends |
| "Majority element" | Boyer-Moore or HashMap count |
| "Remove duplicates in-place" | Two pointers slow/fast |
| "Rotate array" | Reverse trick |

---

## Core Concepts

### Concept 1 — Two Pointers

```java
public class TwoPointers {

    // Classic: Two Sum in sorted array
    public static int[] twoSumSorted(int[] nums, int target) {
        int left = 0, right = nums.length - 1;
        while (left < right) {
            int sum = nums[left] + nums[right];
            if (sum == target) return new int[]{left, right};
            else if (sum < target) left++;
            else right--;
        }
        return new int[]{-1, -1};
    }

    // Remove duplicates from sorted array in-place
    public static int removeDuplicates(int[] nums) {
        if (nums.length == 0) return 0;
        int slow = 0; // points to last unique element placed
        for (int fast = 1; fast < nums.length; fast++) {
            if (nums[fast] != nums[slow]) {
                slow++;
                nums[slow] = nums[fast];
            }
        }
        return slow + 1; // length of unique section
    }

    // Reverse an array in-place
    public static void reverse(int[] arr) {
        int left = 0, right = arr.length - 1;
        while (left < right) {
            int temp = arr[left];
            arr[left++] = arr[right];
            arr[right--] = temp;
        }
    }

    // Container with most water (LeetCode 11)
    public static int maxArea(int[] height) {
        int left = 0, right = height.length - 1, max = 0;
        while (left < right) {
            max = Math.max(max, Math.min(height[left], height[right]) * (right - left));
            if (height[left] < height[right]) left++;
            else right--;
        }
        return max;
    }
}
```

---

### Concept 2 — Prefix Sums

```java
public class PrefixSum {

    // Build prefix sum array in O(n), then answer range queries in O(1)
    public static int[] buildPrefix(int[] nums) {
        int[] prefix = new int[nums.length + 1];
        for (int i = 0; i < nums.length; i++) {
            prefix[i + 1] = prefix[i] + nums[i];
        }
        return prefix;
    }

    // Range sum [left, right] inclusive
    public static int rangeSum(int[] prefix, int left, int right) {
        return prefix[right + 1] - prefix[left];
    }

    // Subarray sum equals K — LeetCode 560 (prefix sum + HashMap)
    public static int subarraySum(int[] nums, int k) {
        Map<Integer, Integer> counts = new HashMap<>();
        counts.put(0, 1); // empty prefix has sum 0
        int count = 0, sum = 0;
        for (int num : nums) {
            sum += num;
            // If sum-k exists as a prefix, then the subarray between has sum k
            count += counts.getOrDefault(sum - k, 0);
            counts.merge(sum, 1, Integer::sum);
        }
        return count;
    }
}
```

---

### Concept 3 — String Manipulation

```java
public class StringPatterns {

    // ✅ ALWAYS use StringBuilder for string building in loops
    // String concatenation in a loop is O(n²) — StringBuilder is O(n)
    public static String reverseWords(String sentence) {
        String[] words = sentence.split(" ");
        StringBuilder sb = new StringBuilder();
        for (int i = words.length - 1; i >= 0; i--) {
            sb.append(words[i]);
            if (i > 0) sb.append(" ");
        }
        return sb.toString();
    }

    // Check if two strings are anagrams
    public static boolean isAnagram(String s, String t) {
        if (s.length() != t.length()) return false;
        int[] freq = new int[26]; // for lowercase a-z
        for (char c : s.toCharArray()) freq[c - 'a']++;
        for (char c : t.toCharArray()) {
            if (--freq[c - 'a'] < 0) return false;
        }
        return true;
    }

    // Reverse only the characters between brackets (simplified)
    public static String reverseString(char[] s) {
        int left = 0, right = s.length - 1;
        while (left < right) {
            char temp = s[left];
            s[left++] = s[right];
            s[right--] = temp;
        }
        return new String(s);
    }

    // Find first non-repeating character
    public static char firstUnique(String s) {
        Map<Character, Integer> freq = new LinkedHashMap<>();
        for (char c : s.toCharArray())
            freq.merge(c, 1, Integer::sum);
        for (Map.Entry<Character, Integer> e : freq.entrySet())
            if (e.getValue() == 1) return e.getKey();
        return '\0';
    }
}
```

---

### Concept 4 — Kadane's Algorithm (Maximum Subarray)

```java
// Find the subarray with the maximum sum — LeetCode 53
public static int maxSubArray(int[] nums) {
    int maxSum = nums[0], currentSum = nums[0];
    for (int i = 1; i < nums.length; i++) {
        // Either extend the current subarray or start fresh
        currentSum = Math.max(nums[i], currentSum + nums[i]);
        maxSum = Math.max(maxSum, currentSum);
    }
    return maxSum;
}
```

---

## Java Template — Two Pointer

```java
// Template to reuse for most two-pointer problems
int left = 0, right = nums.length - 1;
while (left < right) {
    // Check condition
    if (condition) {
        // process or record answer
        left++;
        right--;
    } else if (needToMoveLeft) {
        left++;
    } else {
        right--;
    }
}
```

---

## LeetCode Problems (Easy → Medium)

1. **[Easy]** [Two Sum](https://leetcode.com/problems/two-sum/) — HashMap pattern
2. **[Easy]** [Valid Anagram](https://leetcode.com/problems/valid-anagram/) — frequency array
3. **[Medium]** [Subarray Sum Equals K](https://leetcode.com/problems/subarray-sum-equals-k/) — prefix sum + HashMap

---

## Hands-On Exercises

### Exercise 1 — Rotate Array (Easy)
**Problem:** Rotate array `[1,2,3,4,5,6,7]` by `k=3` to get `[5,6,7,1,2,3,4]`.
**Hint:** Reverse whole array → reverse first k → reverse rest.

### Exercise 2 — Majority Element (Medium)
**Problem:** Given array with n elements, find the element appearing > n/2 times.
**Hint:** Boyer-Moore Voting Algorithm — O(1) space.

### Exercise 3 — Subarray Sum (Medium)
**Problem:** Count subarrays with sum equal to k.
**Starter:**
```java
public int subarraySum(int[] nums, int k) { /* prefix sum + HashMap */ }
```

### Exercise 4 — Valid Parentheses Extension (Medium)
**Problem:** Given a string with `[`, `]`, `{`, `}`, `(`, `)`, determine if it's valid. All characters that are not brackets should be ignored.
**Hint:** Stack + HashMap for matching pairs.

### Exercise 5 — Longest Common Prefix (Medium)
**Problem:** Find the longest common prefix string among an array of strings.
**Input:** `["flower","flow","flight"]` → `"fl"`

---

## Common Mistakes to Avoid
1. **Off-by-one errors in two pointers** — carefully define whether your pointers are inclusive or exclusive bounds.
2. **String + in a loop** — creates a new String object each iteration. Always use `StringBuilder`.
3. **Integer overflow** — when summing array elements, use `long sum` instead of `int sum`.
4. **Not checking null/empty input** — interviews grade on edge case handling.
5. **Using `==` to compare Strings** — use `.equals()`.

---

## Interview Questions

**Q1:** Explain the two-pointer technique and when to use it.
- Two indices approaching each other from opposite ends (or moving in the same direction at different speeds)
- Use on sorted arrays for pair-finding, on strings for reversal/palindrome, on arrays for in-place ops

**Q2:** What is a prefix sum array and what problem does it solve?
- Precomputed cumulative sums so range queries are O(1)
- `prefix[i+1] = prefix[i] + nums[i]`; `rangeSum(l,r) = prefix[r+1] - prefix[l]`

**Q3:** What is Kadane's algorithm?
- Finds max subarray sum in O(n) by tracking current + global max
- Key insight: restart subarray whenever extending it would make it worse

**Q4:** How do you check if two strings are anagrams without sorting?
- Frequency array (O(n + 26) = O(n)); or HashMap; increment for s, decrement for t

**Q5:** How do you reverse words in a string in-place?
- Reverse the entire string, then reverse each word individually

---

## Further Reading
1. [NeetCode Array & Hashing playlist](https://www.youtube.com/watch?v=1UlL9dBvSI8) — highly recommended
2. [Striver SDE Sheet](https://takeuforward.org/interviews/strivers-sde-sheet-top-coding-interview-problems/) — Arrays section
3. [Blind 75 list](https://leetcode.com/discuss/general-discussion/460599/blind-75-leetcode-questions) — bookmark this

---

## Checklist — Before Moving On
- [ ] I can implement two-pointer approach from memory
- [ ] I can build and query a prefix sum array
- [ ] I use StringBuilder always for string building
- [ ] I've solved all 3 LeetCode problems
- [ ] I've completed all exercises and pushed to GitHub
