# LeetCode 237 - Delete Node in a Linked List

## Problem Statement
Given a node in a singly linked list, delete that node.

- You are **not given access to the head** of the list.
- The node to be deleted will **not be the last node** in the list.
- Delete the node in-place.

### Example 1
Input:
head = [4,5,1,9], node = 5

Output:
[4,1,9]

### Example 2
Input:
head = [4,5,1,9], node = 1

Output:
[4,5,9]

---

## Approach

Since we do not have access to the previous node or the head of the linked list, we cannot remove the node directly.

Instead:

1. Copy the value of the next node into the current node.
2. Skip the next node by updating the current node's `next` pointer.

This effectively removes the next node while making the current node appear deleted.

---

## Algorithm

1. Set `node.val = node.next.val`.
2. Set `node.next = node.next.next`.
3. The node is now deleted from the linked list.

---

## Java Solution

```java
class Solution {
    public void deleteNode(ListNode node) {
        node.val = node.next.val;
        node.next = node.next.next;
    }
}
```

---

## Complexity Analysis

- **Time Complexity:** O(1)
- **Space Complexity:** O(1)

---

## Key Insight

The actual node cannot be removed because we do not have access to its previous node. By copying the next node's value and bypassing it, we achieve the same result in constant time.
