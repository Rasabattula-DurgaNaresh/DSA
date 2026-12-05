<style>
  code {
    color: #d73a49 !important;
    background-color: #f6f8fa !important;
    padding: 2px 4px;
    border-radius: 4px;
  }
  pre code {
    color: inherit !important;
    background-color: transparent !important;
    padding: 0;
  }
</style>

# Section 1: Tree Patterns

## Table of Contents

* **SLIDE 1:** Section Intro, Tree Patterns
* **SLIDE 2:** Tree Terminology and Mental Model
* **SLIDE 3:** Recursive DFS — Preorder, Inorder, Postorder
* **SLIDE 4:** Problem Walkthrough — Maximum Depth of Binary Tree
* **SLIDE 5:** Returning Values Upward in Recursion

---

## SLIDE 1: Section Intro, Tree Patterns

Trees are one of the most heavily tested data structures in coding interviews. A tree is a linked list that branches:
instead of one <mark>`.next`</mark> pointer, each node has `.left` and `.right`. This branching structure means that
iteration alone is not enough. You need recursion (or an explicit stack/queue) to traverse the tree, and you need to
reason about what information flows down from parent to child and what information returns upward from child to parent.
i need to add color for `.left` and `.right`.  but it should not interept the data for reading

Most tree problems reduce to a single question: **should I use DFS (go deep first) or BFS (go level by level)?** And for
DFS: **what do I pass down, and what do I return up?** Once you can answer these two questions for any tree problem, the
code follows naturally.

### What We’ll Cover

* Tree terminology and mental model
* Recursive DFS: preorder, inorder, postorder
* Returning values upward in recursion
* Iterative DFS with explicit stack
* BFS and level order traversal
* BST invariants and validation
* Tree path problems and lowest common ancestor

### Where This Appears in Interviews

* **Core Traversals & Views:** Level-order, zigzag, right-side view, vertical order
* **Tree Properties:** Maximum depth, diameter, balanced binary tree, symmetric tree
* **Path & Ancestor Problems:** Path sum, maximum path sum, Lowest Common Ancestor (LCA)
* **Binary Search Trees (BST):** Validate BST, kth smallest element, insert/delete node
* **Serialization & Construction:** Build tree from preorder & inorder, serialize/deserialize

---

## SLIDE 2: Tree Terminology and Mental Model

To reason about recursion without getting lost, treat every node as the **root of its own smaller subtree**.

```text
        1        <-- Root (Depth 0, Height 2)
       / \
      2   3      <-- Internal Nodes (Depth 1, Height 1)
     / \
    4   5        <-- Leaf Nodes (Depth 2, Height 0)
```

### Key Terms

* **Root:** The topmost node with no parent (`1`).
* **Leaf Node:** A node with no children (`node.left == null && node.right == null`, e.g., `4`, `5`, `3`).
* **Depth:** Number of edges from the **root down** to the node (Root has depth `0`).
* **Height:** Number of edges on the longest path from the **node down to a leaf** (Leaf has height `0`, `null` has
  height `-1`).
* **Subtree:** Any node along with all of its descendants.

### The Recursive Mental Model ("Leap of Faith")

1. **Base Case:** What should happen when `node == null`? (Usually return `0`, `true`, or `null`).
2. **Trust the Recursive Calls:** Assume `dfs(node.left)` and `dfs(node.right)` magically return the exact answer for
   the left and right subtrees.
3. **Combine at Current Node:** Use the left and right answers to compute the answer for the current `node`.

---

## SLIDE 3: Recursive DFS — Preorder, Inorder, Postorder

Every recursive DFS visits each node three times: **before** children, **between** children, and **after** children.

```java
void dfs(TreeNode node) {
    if (node == null) return;

    // 1. PREORDER: Process node BEFORE visiting children (Top-Down)
    dfs(node.left);
    // 2. INORDER: Process node BETWEEN left and right (Sorted order in BST)
    dfs(node.right);
    // 3. POSTORDER: Process node AFTER visiting children (Bottom-Up)
}
```

| Traversal     | Order                   | Primary Use Case                                                                 |
|:--------------|:------------------------|:---------------------------------------------------------------------------------|
| **Preorder**  | `Root -> Left -> Right` | Copying/serializing a tree, passing state **down** from parent to child.         |
| **Inorder**   | `Left -> Root -> Right` | Retrieving values in **sorted order** from a Binary Search Tree (BST).           |
| **Postorder** | `Left -> Right -> Root` | Deleting a tree, calculating height/depth, bubbling values **up** from children. |

* **Time Complexity:** $O(N)$ — Every node is visited once.
* **Space Complexity:** $O(H)$ — Call stack height ($O(\log N)$ for balanced trees, $O(N)$ for skewed trees).

---

## SLIDE 4: Problem Walkthrough — Maximum Depth of Binary Tree

**Problem:** Given the `root` of a binary tree, return its maximum depth (number of nodes along the longest path from
the root down to the farthest leaf).

### Step-by-Step Reasoning

1. **DFS or BFS?** DFS (Postorder) is cleanest because a node's depth depends on the depth of its children.
2. **Base Case:** If `root == null`, depth is `0`.
3. **Recurrence:** `1 + Math.max(maxDepth(root.left), maxDepth(root.right))`.

### Java Implementation

```java
class Solution {
    public int maxDepth(TreeNode root) {
        if (root == null) {
            return 0;
        }

        int leftDepth = maxDepth(root.left);
        int rightDepth = maxDepth(root.right);

        return 1 + Math.max(leftDepth, rightDepth);
    }
}
```

---

## SLIDE 5: Returning Values Upward in Recursion

Bottom-up recursion (Postorder) is the most common pattern in tree interviews. Instead of maintaining a global variable,
each recursive call **returns a computed value upward** to its parent.

### Pattern Template

```java
ReturnType dfs(TreeNode node) {
    // 1. Base case for null node
    if (node == null) return baseValue;

    // 2. Ask left and right children for their results
    ReturnType left = dfs(node.left);
    ReturnType right = dfs(node.right);

    // 3. Combine child results + current node and return upward
    return combine(left, right, node.val);
}
```

### Common Examples of What Flows Upward

* **Count Total Nodes:** `return 1 + left + right;` (Base case: `0`)
* **Sum of All Nodes:** `return node.val + left + right;` (Base case: `0`)
* **Check if Same Tree:** `return p.val == q.val && isSame(p.left, q.left) && isSame(p.right, q.right);`
* **Diameter / Balanced Tree:** Child returns `height` upward, while updating a global `maxDiameter` or checking
  `Math.abs(left - right) <= 1`.
