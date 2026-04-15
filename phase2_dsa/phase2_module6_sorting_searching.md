# Module 2.6 — Sorting & Searching

## Overview
Sorting and searching are the bread-and-butter algorithms you'll be asked to analyse and implement. Beyond knowing the names, you need to understand which to use when, how to write binary search without off-by-one errors, and when sorting enables O(n log n) solutions to otherwise O(n²) problems.

**Estimated time:** 5–6 hours

---

## Prerequisites
- Module 2.1 — Arrays & Strings ✅

---

## Learning Objectives
By the end of this module, you will be able to:
- Implement merge sort and quick sort in Java
- Write binary search for any monotonic predicate
- Apply binary search on answer (search space reduction)
- Choose the right sorting algorithm for the right problem

---

## Pattern Recognition

| Problem Clue | Pattern |
|-------------|---------|
| "Find in sorted array" | Binary search |
| "Minimum/maximum possible value satisfying condition" | Binary search on answer |
| "Closest element / floor / ceiling" | Binary search variant |
| "Sort and then two-pointer" | Sort + two-pointer |
| "K-th largest" | Quickselect / Min-heap |
| "Merge sorted arrays" | Merge sort merge step |

---

## Core Concepts

### Concept 1 — Binary Search (The Template)

⚠️ Off-by-one errors in binary search are the most common interview bug. Use this template exactly:

```java
// Standard binary search — find EXACT target
public int binarySearch(int[] nums, int target) {
    int left = 0, right = nums.length - 1;
    while (left <= right) {                    // ← <= (inclusive both ends)
        int mid = left + (right - left) / 2;  // ← avoid overflow (not (left+right)/2)
        if (nums[mid] == target) return mid;
        else if (nums[mid] < target) left  = mid + 1;
        else                        right  = mid - 1;
    }
    return -1; // not found
}

// Find LEFTMOST position where nums[i] >= target (lower bound)
public int lowerBound(int[] nums, int target) {
    int left = 0, right = nums.length; // right = length (not length-1)
    while (left < right) {             // ← strict < (open right)
        int mid = left + (right - left) / 2;
        if (nums[mid] < target) left  = mid + 1;
        else                    right  = mid;  // move right to mid, not mid-1
    }
    return left; // insertion point
}

// Binary search on ANSWER — find minimum speed to eat all bananas in H hours
public int minEatingSpeed(int[] piles, int h) {
    int left = 1, right = Arrays.stream(piles).max().getAsInt();
    while (left < right) {
        int mid = left + (right - left) / 2;
        if (canEat(piles, mid, h)) right  = mid;     // valid speed, try slower
        else                       left   = mid + 1; // too slow, go faster
    }
    return left;
}
private boolean canEat(int[] piles, int speed, int h) {
    int hours = 0;
    for (int pile : piles) hours += Math.ceil((double) pile / speed);
    return hours <= h;
}
```

---

### Concept 2 — Merge Sort

```java
public class MergeSort {
    public static void sort(int[] arr) { mergeSort(arr, 0, arr.length - 1); }

    private static void mergeSort(int[] arr, int left, int right) {
        if (left >= right) return; // base case: single element
        int mid = left + (right - left) / 2;
        mergeSort(arr, left, mid);
        mergeSort(arr, mid + 1, right);
        merge(arr, left, mid, right);
    }

    private static void merge(int[] arr, int left, int mid, int right) {
        int[] temp = Arrays.copyOfRange(arr, left, right + 1);
        int i = 0, j = mid - left + 1, k = left;

        while (i <= mid - left && j <= right - left) {
            if (temp[i] <= temp[j]) arr[k++] = temp[i++];
            else                    arr[k++] = temp[j++];
        }
        while (i <= mid - left) arr[k++] = temp[i++];
        while (j <= right - left) arr[k++] = temp[j++];
    }
}
// Time: O(n log n) always | Space: O(n) for temp array
```

---

### Concept 3 — Quick Sort & Quickselect

```java
public class QuickSort {
    public static void sort(int[] arr) { quickSort(arr, 0, arr.length - 1); }

    private static void quickSort(int[] arr, int low, int high) {
        if (low >= high) return;
        int pivotIdx = partition(arr, low, high);
        quickSort(arr, low, pivotIdx - 1);
        quickSort(arr, pivotIdx + 1, high);
    }

    private static int partition(int[] arr, int low, int high) {
        int pivot = arr[high]; // last element as pivot
        int i = low - 1;
        for (int j = low; j < high; j++) {
            if (arr[j] <= pivot) {
                i++;
                int temp = arr[i]; arr[i] = arr[j]; arr[j] = temp;
            }
        }
        int temp = arr[i+1]; arr[i+1] = arr[high]; arr[high] = temp;
        return i + 1;
    }
}
// Time: O(n log n) average, O(n²) worst | Space: O(log n) stack

// Quickselect — find k-th largest in O(n) average
public int findKthLargest(int[] nums, int k) {
    return quickSelect(nums, 0, nums.length - 1, nums.length - k);
}
private int quickSelect(int[] arr, int low, int high, int k) {
    int pivot = partition(arr, low, high);
    if (pivot == k) return arr[pivot];
    else if (pivot < k) return quickSelect(arr, pivot + 1, high, k);
    else return quickSelect(arr, low, pivot - 1, k);
}
```

---

### Concept 4 — Java's Built-in Sorting

```java
// Primitive arrays — uses dual-pivot quicksort, O(n log n)
int[] arr = {5, 2, 8, 1, 9};
Arrays.sort(arr);

// Object arrays — uses TimSort (merge sort variant)
Integer[] arr2 = {5, 2, 8, 1, 9};
Arrays.sort(arr2, Comparator.reverseOrder());

// Partial sort
Arrays.sort(arr, 2, 5); // sort only indices 2 to 4

// Sort list
List<Integer> list = new ArrayList<>(List.of(5, 2, 8, 1, 9));
Collections.sort(list);
list.sort(Comparator.naturalOrder());
```

---

## Java Template — Binary Search on Answer

```java
// Template: find minimum value satisfying a condition
int left = MIN_POSSIBLE_ANSWER;
int right = MAX_POSSIBLE_ANSWER;
while (left < right) {
    int mid = left + (right - left) / 2;
    if (isPossible(mid)) right = mid;     // try smaller
    else                 left  = mid + 1; // too small, go up
}
return left; // minimum value where isPossible returns true
```

---

## LeetCode Problems

1. **[Easy]** [Binary Search](https://leetcode.com/problems/binary-search/)
2. **[Medium]** [Find Minimum in Rotated Sorted Array](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/)
3. **[Medium]** [Koko Eating Bananas](https://leetcode.com/problems/koko-eating-bananas/) — binary search on answer

---

## Hands-On Exercises

### Exercise 1 — Search in Rotated Array (Medium)
**Problem:** Search a target in a rotated sorted array. O(log n) required.

### Exercise 2 — Merge Intervals (Medium)
**Problem:** Sort by start time, then merge overlapping intervals.
**Input:** `[[1,3],[2,6],[8,10],[15,18]]` → `[[1,6],[8,10],[15,18]]`

### Exercise 3 — K-th Largest Element (Medium)
**Problem:** Find the kth largest element without fully sorting.
**Hint:** Min-heap of size k OR quickselect.

### Exercise 4 — Count of Smaller Numbers After Self (Hard)
**Problem:** For each element, count smaller elements to its right.
**Hint:** Merge sort — count during merge step.

### Exercise 5 — Median of Two Sorted Arrays (Hard)
**Problem:** Find median in O(log(m+n)) — binary search on one array.

---

## Common Mistakes to Avoid
1. **Overflow in mid calculation** — use `left + (right - left) / 2`, not `(left + right) / 2`.
2. **Wrong loop condition** — `left <= right` for exact target search; `left < right` for lower bound.
3. **Not updating left/right correctly** — if `nums[mid] == target` but you need leftmost, set `right = mid`, not `mid - 1`.
4. **Using `Arrays.sort()` on primitives when you need stable sort** — primitive array sort uses quicksort which is unstable; box to wrapper type for stable TimSort.
5. **Forgetting to sort before two-pointer** — two-pointer on arrays usually requires sorted input.

---

## Interview Questions

**Q1:** What is the time complexity of binary search and why?
- O(log n) — each iteration halves the search space. After k iterations, n/2^k ≈ 1, so k ≈ log₂n.

**Q2:** When would you use merge sort over quicksort?
- When stability is required (equal elements maintain relative order)
- When worst-case O(n²) of quicksort is unacceptable (sorted/reverse sorted input)
- For linked lists (merge sort naturally O(1) extra space for linked list)

**Q3:** How do you apply binary search to non-array problems?
- Binary search on answer: if the answer space is monotonic (more to the right is always better/worse), apply binary search on the answer range and check feasibility

**Q4:** What is quickselect and what is its time complexity?
- Partition-based algorithm (like quicksort's partition) to find k-th smallest/largest
- O(n) average, O(n²) worst case

**Q5:** What are Java's sorting algorithm implementations?
- `Arrays.sort(primitives)` → Dual-pivot QuickSort (unstable, fast)
- `Arrays.sort(objects)` → TimSort (stable, merge sort + insertion sort hybrid)

---

## Checklist — Before Moving On
- [ ] I can write binary search from memory without off-by-one errors
- [ ] I understand the "binary search on answer" pattern
- [ ] I've implemented merge sort from scratch
- [ ] I've solved all 3 LeetCode problems
- [ ] I can explain when to use merge sort vs quicksort
