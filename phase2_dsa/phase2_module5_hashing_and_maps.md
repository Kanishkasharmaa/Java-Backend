# Module 2.5 — Hashing & Maps

## Overview
HashMap (and HashSet) is the most-used data structure in coding interviews. When you need O(1) lookup, think hash map first. This module drills the hash map patterns: frequency counting, two-sum variants, grouping, and designing hash-based structures from scratch.

**Estimated time:** 4–5 hours

---

## Prerequisites
- Module 1.3 — Collections & Generics ✅
- Module 2.1 — Arrays & Strings ✅

---

## Learning Objectives
By the end of this module, you will be able to:
- Apply frequency counting to solve character/element occurrence problems
- Use HashMap for two-pass and one-pass two-sum patterns
- Group elements by computed keys using groupingBy / HashMap
- Design and implement a HashMap from scratch

---

## Pattern Recognition

| Problem Clue | Pattern |
|-------------|---------|
| "Count occurrences" | Frequency HashMap |
| "Find pair with sum X" | HashMap: store complements |
| "Group anagrams" | Group by sorted key |
| "First non-repeating" | LinkedHashMap (insertion order) |
| "LRU cache" | LinkedHashMap with access order |
| "Subarray with sum K" | Prefix sum + HashMap |
| "Longest consecutive sequence" | HashSet for O(1) lookup |

---

## Core Concepts

### Concept 1 — Frequency Counting Patterns

```java
// Count character frequency
public Map<Character, Integer> charFrequency(String s) {
    Map<Character, Integer> freq = new HashMap<>();
    for (char c : s.toCharArray())
        freq.merge(c, 1, Integer::sum);
    return freq;
}

// Top K frequent elements
public int[] topKFrequent(int[] nums, int k) {
    Map<Integer, Integer> freq = new HashMap<>();
    for (int n : nums) freq.merge(n, 1, Integer::sum);

    // Bucket sort — index = frequency, value = list of elements
    List<Integer>[] bucket = new List[nums.length + 1];
    for (Map.Entry<Integer, Integer> e : freq.entrySet()) {
        int f = e.getValue();
        if (bucket[f] == null) bucket[f] = new ArrayList<>();
        bucket[f].add(e.getKey());
    }

    int[] result = new int[k];
    int idx = 0;
    for (int i = bucket.length - 1; i >= 0 && idx < k; i--) {
        if (bucket[i] != null)
            for (int n : bucket[i])
                if (idx < k) result[idx++] = n;
    }
    return result;
}
```

---

### Concept 2 — Two Sum Variants

```java
// Two Sum — one pass HashMap
public int[] twoSum(int[] nums, int target) {
    Map<Integer, Integer> seen = new HashMap<>(); // value → index
    for (int i = 0; i < nums.length; i++) {
        int complement = target - nums[i];
        if (seen.containsKey(complement))
            return new int[]{seen.get(complement), i};
        seen.put(nums[i], i);
    }
    return new int[]{-1, -1};
}
```

---

### Concept 3 — Group Anagrams

```java
// Group strings that are anagrams of each other
public List<List<String>> groupAnagrams(String[] strs) {
    Map<String, List<String>> groups = new HashMap<>();
    for (String s : strs) {
        char[] chars = s.toCharArray();
        Arrays.sort(chars); // sort → canonical key for all anagrams
        String key = new String(chars);
        groups.computeIfAbsent(key, k -> new ArrayList<>()).add(s);
    }
    return new ArrayList<>(groups.values());
}
```

---

### Concept 4 — Design HashMap from Scratch

```java
public class MyHashMap {
    private static final int SIZE = 1024;
    private LinkedList<int[]>[] buckets;

    @SuppressWarnings("unchecked")
    public MyHashMap() {
        buckets = new LinkedList[SIZE];
    }

    private int hash(int key) { return key % SIZE; }

    public void put(int key, int value) {
        int h = hash(key);
        if (buckets[h] == null) buckets[h] = new LinkedList<>();
        for (int[] pair : buckets[h]) {
            if (pair[0] == key) { pair[1] = value; return; }
        }
        buckets[h].add(new int[]{key, value});
    }

    public int get(int key) {
        int h = hash(key);
        if (buckets[h] == null) return -1;
        for (int[] pair : buckets[h])
            if (pair[0] == key) return pair[1];
        return -1;
    }

    public void remove(int key) {
        int h = hash(key);
        if (buckets[h] == null) return;
        buckets[h].removeIf(pair -> pair[0] == key);
    }
}
```

---

## Java Template — Frequency Map

```java
Map<T, Integer> freq = new HashMap<>();
for (T item : collection) freq.merge(item, 1, Integer::sum);
// Find max frequency
int max = Collections.max(freq.values());
// Find elements with max freq
List<T> result = freq.entrySet().stream()
    .filter(e -> e.getValue() == max)
    .map(Map.Entry::getKey)
    .collect(Collectors.toList());
```

---

## LeetCode Problems

1. **[Easy]** [Two Sum](https://leetcode.com/problems/two-sum/) — HashMap
2. **[Medium]** [Group Anagrams](https://leetcode.com/problems/group-anagrams/)
3. **[Medium]** [Longest Consecutive Sequence](https://leetcode.com/problems/longest-consecutive-sequence/) — HashSet O(n)

---

## Hands-On Exercises

### Exercise 1 — Valid Sudoku (Medium)
**Problem:** Use HashSets to validate a 9x9 sudoku board.

### Exercise 2 — Ransom Note (Easy)
**Problem:** Can you build "ransomNote" using letters from "magazine"? Use frequency map.

### Exercise 3 — Isomorphic Strings (Easy/Medium)
**Problem:** Are two strings isomorphic (can map chars of s to chars of t consistently)?

### Exercise 4 — Word Pattern (Medium)
**Problem:** Check if string s follows pattern p (like "aabb" → "dog dog cat cat").

### Exercise 5 — Design LRU Cache (Medium)
**Problem:** Design LRU Cache with O(1) get and put.
**Hint:** LinkedHashMap with access order, override `removeEldestEntry`.

---

## Common Mistakes to Avoid
1. **Using `==` to compare Integer objects from HashMap** — values from `get()` are boxed; use `.equals()` or `int` primitives.
2. **Not handling absent keys with `getOrDefault`** — `get()` returns null for missing keys; null + int causes NullPointerException.
3. **Forgetting that HashMap is unordered** — use `LinkedHashMap` for insertion order, `TreeMap` for sorted order.
4. **Assuming HashMap is thread-safe** — use `ConcurrentHashMap` in multi-threaded code.
5. **Hash collision in custom objects** — if you use objects as keys, you MUST override both `hashCode()` AND `equals()`.

---

## Interview Questions

**Q1:** How does HashMap resolve hash collisions?
- Each bucket is a linked list (or red-black tree when bucket size > 8 in Java 8+)
- On `put`, if hash matches, walk the list checking `equals()`; add if not found
- This is why you must override both `hashCode` and `equals` for keys

**Q2:** What is the time complexity of HashMap operations?
- Average: O(1) for get, put, remove
- Worst case: O(n) when all keys hash to same bucket (degenerate)

**Q3:** How do you find the most frequent element in an array in O(n)?
- Frequency HashMap: one pass to count, one pass to find max

**Q4:** When would you prefer TreeMap over HashMap?
- When you need sorted key order, range queries (headMap, tailMap), or ceiling/floor operations
- Tradeoff: O(log n) for all ops vs O(1) average for HashMap

**Q5:** Explain the two-sum HashMap solution
- Store each number as key, its index as value. For each num, check if (target - num) is already in the map.

---

## Checklist — Before Moving On
- [ ] I can solve two-sum in one pass without looking it up
- [ ] I can group anagrams using sorted-string key approach
- [ ] I understand how HashMap works internally (hashCode, equals, buckets)
- [ ] I've solved all 3 LeetCode problems
- [ ] I've implemented an LRU cache with LinkedHashMap
