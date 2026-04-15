# Module 2.2 — LinkedList, Stack & Queue

## Overview
LinkedLists, stacks, and queues are everywhere in interviews and in real systems. Knowing how to implement them from scratch shows you understand pointers and data structure foundations. In Java, `LinkedList` is in the standard library — but interviewers still ask you to implement operations manually. Stacks and queues pop up in tree traversal (Module 2.3), graph BFS/DFS (Module 2.4), and expression parsing.

**Why it matters:** These data structures underpin many algorithm problems. `ArrayDeque` is used as both a stack and a queue in all efficient Java solutions. You must be able to code linked list operations without IDE support.

**Estimated time:** 5–6 hours

---

## Prerequisites
- Module 2.1 — Arrays & Strings ✅
- Basic Java classes and references ✅

---

## Learning Objectives
By the end of this module, you will be able to:
- Implement a singly linked list and its common operations
- Reverse a linked list iteratively and recursively
- Detect and find cycles in a linked list
- Use `ArrayDeque` as both a stack and a queue
- Implement a monotonic stack/queue

---

## Pattern Recognition

| Problem Clue | Pattern |
|-------------|---------|
| "Reverse/reorder linked list" | Iterative reversal (3 pointers) |
| "Detect cycle" | Floyd's fast/slow pointers |
| "Find middle" | Fast/slow pointer |
| "Merge two sorted lists" | Two-pointer merge |
| "Evaluate expression" | Stack |
| "Next greater element" | Monotonic stack |
| "Sliding window max" | Monotonic deque |
| "Level order traversal" | Queue (BFS — see Module 2.3) |

---

## Core Concepts

### Concept 1 — LinkedList Node and Basic Operations

```java
public class ListNode {
    int val;
    ListNode next;

    ListNode(int val) { this.val = val; }
    ListNode(int val, ListNode next) { this.val = val; this.next = next; }

    // Helper to build from array
    public static ListNode from(int... vals) {
        ListNode dummy = new ListNode(0);
        ListNode cur = dummy;
        for (int v : vals) { cur.next = new ListNode(v); cur = cur.next; }
        return dummy.next;
    }

    // Helper to print
    @Override public String toString() {
        StringBuilder sb = new StringBuilder();
        ListNode cur = this;
        while (cur != null) {
            sb.append(cur.val);
            if (cur.next != null) sb.append(" -> ");
            cur = cur.next;
        }
        return sb.toString();
    }
}

// Common operations
public class LinkedListOps {

    // Reverse iteratively — O(n) time, O(1) space
    public static ListNode reverse(ListNode head) {
        ListNode prev = null, curr = head;
        while (curr != null) {
            ListNode next = curr.next; // save next
            curr.next = prev;          // reverse pointer
            prev = curr;               // advance prev
            curr = next;               // advance curr
        }
        return prev; // new head
    }

    // Reverse recursively — O(n) time, O(n) space (stack)
    public static ListNode reverseRecursive(ListNode head) {
        if (head == null || head.next == null) return head; // base case
        ListNode newHead = reverseRecursive(head.next);
        head.next.next = head; // make the next node point back
        head.next = null;      // cut the forward link
        return newHead;
    }

    // Find middle — slow/fast pointer
    public static ListNode findMiddle(ListNode head) {
        ListNode slow = head, fast = head;
        while (fast != null && fast.next != null) {
            slow = slow.next;       // moves 1 step
            fast = fast.next.next;  // moves 2 steps
        }
        return slow; // slow is at the middle
    }
}
```

---

### Concept 2 — Floyd's Cycle Detection

```java
public class CycleDetection {

    // Detect if cycle exists — O(n) time, O(1) space
    public static boolean hasCycle(ListNode head) {
        ListNode slow = head, fast = head;
        while (fast != null && fast.next != null) {
            slow = slow.next;
            fast = fast.next.next;
            if (slow == fast) return true; // cycle detected!
        }
        return false;
    }

    // Find the start of the cycle
    public static ListNode detectCycleStart(ListNode head) {
        ListNode slow = head, fast = head;
        while (fast != null && fast.next != null) {
            slow = slow.next;
            fast = fast.next.next;
            if (slow == fast) break; // meeting point inside cycle
        }
        if (fast == null || fast.next == null) return null; // no cycle

        // Reset one pointer to head — advance both at same speed
        // They will meet exactly at the cycle start (mathematical proof)
        slow = head;
        while (slow != fast) {
            slow = slow.next;
            fast = fast.next;
        }
        return slow;
    }
}
```

---

### Concept 3 — Stack with ArrayDeque

```java
import java.util.*;

// Use ArrayDeque — faster than Stack (which is synchronised, legacy)
Deque<Integer> stack = new ArrayDeque<>();
stack.push(1);    // addFirst — O(1)
stack.push(2);
stack.push(3);
stack.peek();     // 3 — look at top without removing
stack.pop();      // 3 — remove top
stack.isEmpty();  // false

// Classic stack pattern: Valid Parentheses
public boolean isValid(String s) {
    Deque<Character> stack = new ArrayDeque<>();
    for (char c : s.toCharArray()) {
        if (c == '(' || c == '{' || c == '[') {
            stack.push(c);
        } else {
            if (stack.isEmpty()) return false;
            char top = stack.pop();
            if (c == ')' && top != '(') return false;
            if (c == '}' && top != '{') return false;
            if (c == ']' && top != '[') return false;
        }
    }
    return stack.isEmpty();
}
```

---

### Concept 4 — Monotonic Stack

```java
// Next Greater Element — for each element, find the next one that's greater
public int[] nextGreaterElement(int[] nums) {
    int n = nums.length;
    int[] result = new int[n];
    Arrays.fill(result, -1);
    Deque<Integer> stack = new ArrayDeque<>(); // stores INDICES

    for (int i = 0; i < n; i++) {
        // Pop elements that found their next greater
        while (!stack.isEmpty() && nums[stack.peek()] < nums[i]) {
            result[stack.pop()] = nums[i];
        }
        stack.push(i);
    }
    return result;
}
// Input: [2,1,2,4,3] → Output: [4,2,4,-1,-1]
```

---

### Concept 5 — Queue with ArrayDeque

```java
Deque<String> queue = new ArrayDeque<>();
queue.offer("first");  // addLast — O(1)
queue.offer("second");
queue.offer("third");
queue.peek();           // "first" — front of queue
queue.poll();           // "first" — remove from front
```

---

## Java Template — Linked List Reversal

```java
// Template: iterative reversal
ListNode prev = null, curr = head;
while (curr != null) {
    ListNode next = curr.next;  // save
    curr.next = prev;           // reverse
    prev = curr;                // advance prev
    curr = next;                // advance curr
}
return prev; // new head
```

---

## LeetCode Problems

1. **[Easy]** [Reverse Linked List](https://leetcode.com/problems/reverse-linked-list/) — core pattern
2. **[Easy]** [Valid Parentheses](https://leetcode.com/problems/valid-parentheses/) — stack
3. **[Medium]** [Linked List Cycle II](https://leetcode.com/problems/linked-list-cycle-ii/) — Floyd's

---

## Hands-On Exercises

### Exercise 1 — Merge Two Sorted Lists (Easy)
**Problem:** Merge `1->2->4` and `1->3->4` into `1->1->2->3->4->4`.
**Hint:** Use a dummy head node.

### Exercise 2 — Remove Nth from End (Medium)
**Problem:** Remove the Nth node from the end in one pass.
**Hint:** Two pointers, N apart.

### Exercise 3 — Reorder List (Medium)
**Problem:** Reorder `L0→L1→…→Ln-1→Ln` to `L0→Ln→L1→Ln-1→…`
**Hint:** Find middle → reverse second half → merge.

### Exercise 4 — Evaluate Reverse Polish Notation (Medium)
```java
// Input: ["2","1","+","3","*"] → Output: 9 ((2+1)*3)
// Use stack: push numbers, pop two on operator, push result
```

### Exercise 5 — Daily Temperatures (Medium)
**Problem:** For each day, how many days until a warmer temperature?
**Input:** `[73,74,75,71,69,72,76,73]` → `[1,1,4,2,1,1,0,0]`
**Hint:** Monotonic stack of indices.

---

## Common Mistakes to Avoid
1. **Not using a dummy head node** — makes edge cases (empty list, single node) much harder.
2. **Losing `next` before reversing** — save `curr.next` before setting `curr.next = prev`.
3. **Stack class instead of ArrayDeque** — `Stack` is synchronized and thread-safe; use `ArrayDeque` in single-threaded contexts.
4. **Infinite loops when cycle pointer manipulation is wrong** — draw pointers on paper first.
5. **Off-by-one in N-from-end** — advance fast pointer `N+1` times (not N) to get the node BEFORE the one to remove.

---

## Interview Questions

**Q1:** How do you reverse a linked list iteratively?
- Three pointers: prev, curr, next. Iterate: save next, reverse curr.next to prev, advance both.

**Q2:** How does Floyd's cycle detection work?
- Slow moves 1 step, fast moves 2 steps. If they meet, cycle exists. Reset slow to head, advance both at 1 step — they meet at cycle start.

**Q3:** Why use ArrayDeque over Stack?
- Stack is synchronised (thread-safe overhead), extends Vector (legacy). ArrayDeque is faster, not thread-safe (which is fine for single-threaded use), and implements both Deque and Queue interfaces.

**Q4:** What is a monotonic stack? Give an example.
- A stack that maintains elements in monotonically increasing (or decreasing) order by popping elements that violate the order. Used for "next greater/smaller element" problems.

**Q5:** How do you find the middle of a linked list in one pass?
- Slow/fast pointers. Fast moves 2x the speed of slow. When fast reaches end, slow is at middle.

---

## Checklist — Before Moving On
- [ ] I can implement linked list reversal from memory without reference
- [ ] I understand Floyd's cycle detection algorithm
- [ ] I always use ArrayDeque, never Stack class
- [ ] I've solved all 3 LeetCode problems
- [ ] I've pushed all exercise code to GitHub
