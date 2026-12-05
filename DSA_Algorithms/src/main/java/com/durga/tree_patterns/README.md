<a id="top"></a>

# Section 1: Tree Patterns

## Table of Contents

* **Section 1:** [SECTION 1: Section Intro, Tree Patterns](#section-1-section-intro-tree-patterns)

* **Section 2:** [SECTION 2: Tree Terminology and Mental Model](#section-2-tree-terminology-and-mental-model)

* **Section
  3:** [SECTION 3: Recursive DFS — Preorder, Inorder, Postorder](#section-3-recursive-dfs--preorder-inorder-postorder)

* **Section
  4:** [SECTION 4: Problem Walkthrough, Maximum Depth of Binary Tree](#section-4-problem-walkthrough-maximum-depth-of-binary-tree)

* **Section 5:** [SECTION 5: Returning Values Upward in Recursion](#section-5-returning-values-upward-in-recursion)

* **Section
  6:** [SECTION 6: Problem Walkthrough, Diameter of Binary Tree](#section-6-problem-walkthrough-diameter-of-binary-tree)

* **Section
  6B:** [SECTION 6B: Diameter, How Information Flows Up the Tree](#section-6b-diameter-how-information-flows-up-the-tree)

* **Section 7:** [SECTION 7: Interview Practice, DFS Tree Patterns](#section-7-interview-practice-dfs-tree-patterns)

* **Section 8:** [SECTION 8: Iterative DFS with Explicit Stack](#section-8-iterative-dfs-with-explicit-stack)

* **Section 9:** [SECTION 9: BFS and Level Order Traversal](#section-9-bfs-and-level-order-traversal)

* **Section 10:** [SECTION 10: BFS Template](#section-10-bfs-template)

* **Section
  11:** [SECTION 11: Problem Walkthrough, Binary Tree Level Order Traversal](#section-11-problem-walkthrough-binary-tree-level-order-traversal)

* **Section 12:** [SECTION 12: BST Invariants and Properties](#section-12-bst-invariants-and-properties)

* **Section
  13:** [SECTION 13: Problem Walkthrough, Validate Binary Search Tree](#section-13-problem-walkthrough-validate-binary-search-tree)

* **Section 13B:** [SECTION 13B: BST Validation, Range-Based Approach](#section-13b-bst-validation-range-based-approach)

* **Section
  14:** [SECTION 14: Interview Practice, BFS and BST Patterns](#section-14-interview-practice-bfs-and-bst-patterns)

* **Section 15:** [SECTION 15: Tree Path Problems](#section-15-tree-path-problems)

* **Section 16:** [SECTION 16: Problem Walkthrough, Path Sum](#section-16-problem-walkthrough-path-sum)

* **Section
  17:** [SECTION 17: Problem Walkthrough, Lowest Common Ancestor](#section-17-problem-walkthrough-lowest-common-ancestor)

* **Section
  17B:** [SECTION 17B: Lowest Common Ancestor, Tracing Paths Through the Tree](#section-17b-lowest-common-ancestor-tracing-paths-through-the-tree)

* **Section
  18:** [SECTION 18: DFS vs BFS Decision Framework for Trees](#section-18-dfs-vs-bfs-decision-framework-for-trees)

* **Section 19:** [SECTION 19: Common Mistakes and Interview Tips](#section-19-common-mistakes-and-interview-tips)

* **Section 20:** [SECTION 20: Section Cheat Sheet](#section-20-section-cheat-sheet)

* **Section
  21:** [SECTION 21: Section Summary and Pattern Recognition Signals](#section-21-section-summary-and-pattern-recognition-signals)

---

## SECTION 1: Section Intro, Tree Patterns

**Section 1: Tree Patterns**

Trees are one of the most heavily tested data structures in coding interviews. A tree is a linked list that branches:
instead of one `.next` pointer, each node has `.left` and `.right`. This branching structure means that iteration alone
is not enough. You need recursion (or an explicit stack/queue) to traverse the tree, and you need to reason about what
information flows down from parent to child and what information returns upward from child to parent.

Most tree problems reduce to a single question: should I use DFS (go deep first) or BFS (go level by level)? And for
DFS: what do I pass down, and what do I return up? Once you can answer these two questions for any tree problem, the
code follows naturally.

**What We’ll Cover:**

1. Tree terminology and mental model
2. Recursive DFS: preorder, inorder, postorder
3. Returning values upward in recursion
4. Iterative DFS with explicit stack
5. BFS and level order traversal
6. BST invariants and validation
7. Tree path problems and lowest common ancestor

**Where This Appears in Interviews:**

| Company Type       | How This Section Appears                                                                |
|:-------------------|:----------------------------------------------------------------------------------------|
| FAANG / Big Tech   | Diameter of Binary Tree, Validate BST, and Lowest Common Ancestor are top-20 most-asked |
| Mid-size companies | Maximum Depth, Level Order Traversal, and Path Sum are common phone screen questions    |
| Startups           | Tree problems are less frequent but appear when testing recursive thinking              |
| Online assessments | Tree traversal and BST problems are common timed questions                              |

**Core Idea for This Section:**
Most tree problems are DFS or BFS plus a decision about what information flows down (parameters) and what information
returns upward (return values).

### Where This Appears in Interviews

* **Core Traversals & Views:** Level-order, zigzag, right-side view, vertical order
* **Tree Properties:** Maximum depth, diameter, balanced binary tree, symmetric tree
* **Path & Ancestor Problems:** Path sum, maximum path sum, Lowest Common Ancestor (LCA)
* **Binary Search Trees (BST):** Validate BST, kth smallest element, insert/delete node
* **Serialization & Construction:** Build tree from preorder & inorder, serialize/deserialize

<p align="right"><a href="#top">↑ Back to Top</a></p>

---

## SECTION 2: Tree Terminology and Mental Model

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

**Key Terms:**

| Term                         | Definition                                                                |
|:-----------------------------|:--------------------------------------------------------------------------|
| **Root**                     | The topmost node, has no parent                                           |
| **Leaf**                     | A node with no children (both `.left` and `.right` are `null`)            |
| **Edge**                     | A connection between a parent and a child                                 |
| **Depth**                    | Distance from the root to a node (root has depth `0`)                     |
| **Height**                   | Distance from a node to its deepest leaf descendant (leaf has height `0`) |
| **Subtree**                  | A node plus all of its descendants                                        |
| **Binary tree**              | Each node has at most two children                                        |
| **Binary search tree (BST)** | Left subtree values `<` node value `<` right subtree values               |
| **Balanced tree**            | Height difference between left and right subtrees is at most `1`          |
| **Complete tree**            | Every level is full except possibly the last, which fills left to right   |

**The Standard Node Definition:**

```java
public class TreeNode {
    int val;
    TreeNode left;
    TreeNode right;

    TreeNode() {
    }

    TreeNode(int val) {
        this.val = val;
    }

    TreeNode(int val, TreeNode left, TreeNode right) {
        this.val = val;
        this.left = left;
        this.right = right;
    }
}
```

**Mental Model:**

Think of every tree problem as a set of decisions made at each node. At each node, you can:

1. Look at the value
2. Recurse into the left subtree
3. Recurse into the right subtree
4. Combine results from left and right
5. Return something upward

The order in which you do these things determines whether it is **preorder**, **inorder**, or **postorder** traversal.

**Interview Relevance:** Interviewers assume you know these terms. If you confuse depth and height, or cannot define a
BST invariant, it signals a gap in fundamentals. Spend 5 minutes reviewing this terminology before any tree-focused
interview.

### The Recursive Mental Model ("Leap of Faith")

1. **Base Case:** What should happen when `node == null`? (Usually return `0`, `true`, or `null`).
2. **Trust the Recursive Calls:** Assume `dfs(node.left)` and `dfs(node.right)` magically return the exact answer for
   the left and right subtrees.
3. **Combine at Current Node:** Use the left and right answers to compute the answer for the current `node`.

<p align="right"><a href="#top">↑ Back to Top</a></p>

---

## SECTION 3: Recursive DFS — Preorder, Inorder, Postorder

**Three Ways to Visit Nodes:**
The difference between preorder, inorder, and postorder is when you process the current node relative to its children.

| Traversal     | Order               | When to Use                                                                              |
|:--------------|:--------------------|:-----------------------------------------------------------------------------------------|
| **Preorder**  | `Node, Left, Right` | When you need to process the node before its children (copying a tree, serialization)    |
| **Inorder**   | `Left, Node, Right` | When you need sorted order from a BST                                                    |
| **Postorder** | `Left, Right, Node` | When you need children’s results before processing the node (computing height, diameter) |

| Traversal     | Order               | When to Use                                                                              |
|:--------------|:--------------------|:-----------------------------------------------------------------------------------------|
| **Preorder**  | `Node, Left, Right` | When you need to process the node before its children (copying a tree, serialization)    |
| **Inorder**   | `Left, Node, Right` | When you need sorted order from a BST                                                    |
| **Postorder** | `Left, Right, Node` | When you need children’s results before processing the node (computing height, diameter) |

**Templates:**

```java
public void preorder(TreeNode node) {
    if (node == null) {
        return;
    }
    process(node.val);
    preorder(node.left);
    preorder(node.right);
}

public void inorder(TreeNode node) {
    if (node == null) {
        return;
    }
    inorder(node.left);
    process(node.val);
    inorder(node.right);
}

public void postorder(TreeNode node) {
    if (node == null) {
        return;
    }
    postorder(node.left);
    postorder(node.right);
    process(node.val);
}
```

**Inorder on a BST Gives Sorted Order:**
If you perform an inorder traversal on a valid BST, the values come out in ascending order. This property is the basis
for validating a BST and for finding the `kth` smallest element.

**Interview Tip:** When an interviewer asks “traverse this tree,” ask which order they want. If they say “doesn’t
matter,” use preorder (it is the most intuitive). If the tree is a BST and order matters, use inorder.

**Interview Relevance:** The traversal order you choose signals whether you understand the problem structure. Using
postorder for a height problem and inorder for a BST problem shows you are thinking about information flow, not just
applying a template.

* **Time Complexity:** $O(N)$ — Every node is visited once.
* **Space Complexity:** $O(H)$ — Call stack height ($O(\log N)$ for balanced trees, $O(N)$ for skewed trees).

---
<p align="right"><a href="#top">↑ Back to Top</a></p>

## SECTION 4: Problem Walkthrough, Maximum Depth of Binary Tree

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

<p align="right"><a href="#top">↑ Back to Top</a></p>

## SECTION 4:  Problem Walkthrough, Maximum Depth of Binary Tree

**Problem: Maximum Depth of Binary Tree (LeetCode 104)**

Given the `root` of a binary tree, return its maximum depth. The maximum depth is the number of nodes along the longest
path from root to leaf.

```java
public int maxDepth(TreeNode root) {
    if (root == null) {
        return 0;
    }
    int leftDepth = maxDepth(root.left);
    int rightDepth = maxDepth(root.right);
    return Math.max(leftDepth, rightDepth) + 1;
}
```

**Trace on a sample tree:**

```text
        3
       / \
      9   20
         / \
        15   7

maxDepth(3):
  maxDepth(9):
    maxDepth(null) = 0
    maxDepth(null) = 0
    return Math.max(0, 0) + 1 = 1
  maxDepth(20):
    maxDepth(15) = 1
    maxDepth(7) = 1
    return Math.max(1, 1) + 1 = 2
  return Math.max(1, 2) + 1 = 3
```

**Result:** `3`

**Why This Is Postorder:**
You need the depths of both children before you can compute the depth of the current node. This means children are
processed first, then the current node. That is postorder.

**Base Case:**
When `root` is `null`, the depth is `0`. This is the standard base case for almost every tree recursion. A `null` node
contributes nothing.

**Interview Relevance:** Maximum Depth is the simplest tree recursion problem and is often the first tree question in an
interview. It establishes the pattern of “recurse left, recurse right, combine results, return upward” that applies to
nearly every DFS tree problem.

<p align="right"><a href="#top">↑ Back to Top</a></p>

---

## SECTION 5: Returning Values Upward in Recursion

**The Most Important Concept in Tree Problems:**

In tree recursion, information flows in two directions. Parameters carry information downward from parent to child.
Return values carry information upward from child to parent. Choosing what to return upward is the key design decision
in most tree problems.

**Examples of What Returns Upward:**

| Problem                    | What Each Recursive Call Returns                   | How the Parent Uses It                             |
|:---------------------------|:---------------------------------------------------|:---------------------------------------------------|
| **Maximum Depth**          | Height of the subtree                              | `Math.max(left, right) + 1`                        |
| **Diameter**               | Height of the subtree                              | Diameter at this node = `leftHeight + rightHeight` |
| **Is Balanced**            | Height of the subtree (or `-1` if unbalanced)      | Check if `Math.abs(left - right) > 1`              |
| **Path Sum**               | `true`/`false` (does a path with target sum exist) | Return `left                                       || right` |
| **Lowest Common Ancestor** | The LCA node if found in this subtree, else `null` | Combine `left` and `right` results                 |
| **Validate BST**           | `true`/`false` (is this subtree a valid BST)       | Return `false` if any subtree is invalid           |

**The Pattern:**
For each problem, ask two questions:

1. What does each recursive call need to return?
2. How does the current node combine the results from `left` and `right`?

If you can answer these two questions, the code writes itself.

**Common Mistake:**
Using a global variable to track state instead of returning values upward. Global variables work but make the code
harder to reason about and easier to break. Returning values upward is cleaner, more functional, and what interviewers
expect.

**Interview Relevance:** This section describes the single most important skill in tree problems. Every tree problem
from this point forward uses this “return upward” pattern. If you internalize it here, the remaining tree problems
become variations of the same idea.

<p align="right"><a href="#top">↑ Back to Top</a></p>

---

## SECTION 6: Problem Walkthrough, Diameter of Binary Tree

**Problem: Diameter of Binary Tree (LeetCode 543)**

The diameter is the length of the longest path between any two nodes. The path does not need to pass through the `root`.
The length is measured in number of edges.

**The Key Insight:**
At every node, the longest path through that node is `leftHeight + rightHeight`. The diameter of the tree is the maximum
of this value across all nodes. Each recursive call returns the height of its subtree (for the parent to use), but also
updates a maximum diameter tracker.

```java
class Solution {
    public int diameterOfBinaryTree(TreeNode root) {
        int[] maxDiameter = new int[1];
        height(root, maxDiameter);
        return maxDiameter[0];
    }

    private int height(TreeNode node, int[] maxDiameter) {
        if (node == null) {
            return 0;
        }
        int leftH = height(node.left, maxDiameter);
        int rightH = height(node.right, maxDiameter);

        maxDiameter[0] = Math.max(maxDiameter[0], leftH + rightH);
        return Math.max(leftH, rightH) + 1;
    }
}
```

**Complexity:**

* **Time:** `O(n)`, each node visited once.
* **Space:** `O(h)` for the recursion stack, where `h` is the height of the tree.

**Why `maxDiameter` Is an Array (`int[]`), Not a Primitive `int`:**
Java passes primitive types like `int` by value, so reassigning an `int` parameter inside `height()` would not update
the variable in `diameterOfBinaryTree()`. Passing a 1-element array `int[] maxDiameter = new int[1]` (or declaring
`private int maxDiameter = 0;` as a class field) lets recursive calls mutate the shared value cleanly across stack
frames.

**Interview Relevance:** Diameter of Binary Tree is a top-15 most-asked tree problem. It is the first problem most
candidates encounter where the return value (height) is different from the answer (diameter). Understanding this
distinction is critical.

<p align="right"><a href="#top">↑ Back to Top</a></p>

---

## SECTION 6B: Diameter, How Information Flows Up the Tree

**Trace:**

```text
        1
       / \
      2   3
     / \
    4   5

height(1):
  height(2):
    height(4):
      left = 0, right = 0
      diameter at 4: 0 + 0 = 0, maxDiameter[0] = 0
      return Math.max(0, 0) + 1 = 1
    height(5):
      left = 0, right = 0
      diameter at 5: 0 + 0 = 0, maxDiameter[0] = 0
      return 1
    diameter at 2: 1 + 1 = 2, maxDiameter[0] = 2
    return Math.max(1, 1) + 1 = 2
  height(3):
    left = 0, right = 0
    diameter at 3: 0 + 0 = 0, maxDiameter[0] = 2
    return 1
  diameter at 1: 2 + 1 = 3, maxDiameter[0] = 3
  return Math.max(2, 1) + 1 = 3

Final diameter: 3 (path: 4 -> 2 -> 1 -> 3)
```

**Two Different Values at Each Node:**

| At Node    | Height Returned Upward | Diameter Through This Node |
|:-----------|:-----------------------|:---------------------------|
| **Node 4** | `1`                    | `0`                        |
| **Node 5** | `1`                    | `0`                        |
| **Node 2** | `2`                    | `2` (path `4-2-5`)         |
| **Node 3** | `1`                    | `0`                        |
| **Node 1** | `3`                    | `3` (path `4-2-1-3`)       |

The height returns upward for the parent to use. The diameter is computed at each node and compared against the maximum
tracker. These are two separate computations happening in the same recursive call.

**Note It Down:** In many tree problems, the value you return upward is not the final answer. The return value serves
the parent. The answer is tracked separately (often in a class field or 1-element array). Recognizing when the return
value differs from the answer is the single most important insight for tree recursion.

**Interview Relevance:** Interviewers specifically test whether you can explain why the function returns height but the
answer is diameter. Being able to articulate this dual-purpose recursion separates strong candidates from those who
memorized the solution.

<p align="right"><a href="#top">↑ Back to Top</a></p>

---

## SECTION 7: Interview Practice, DFS Tree Patterns

**Test yourself. Identify what the recursive call should return before reading the answer.**

**Problem 1:**
Given a binary tree, determine if it is height-balanced (every node’s left and right subtree heights differ by at most
1).

What should each recursive call return?

Answer: The height of the subtree, or -1 as a sentinel indicating the subtree is unbalanced. At each node, compute left
and right heights. If either is -1 or the difference exceeds 1, return -1. Otherwise return `max(left, right) + 1`.
Check if the root’s result is not -1.

**Problem 2:**
Given a binary tree, invert it (mirror image). Every left child becomes the right child and vice versa.

What should each recursive call return?

Answer: The root of the inverted subtree. At each node, recursively invert left and right, then swap:
`node.left, node.right = node.right, node.left`. Return the node. This is preorder: swap first, then the recursive calls
handle the subtrees.

**Problem 3:**
Given two binary trees, check if they are the same tree (identical structure and values).

What should each recursive call return?

Answer: True or False. Base cases: both null returns True, one null returns False. Recursive case: values must match,
and both left subtrees and both right subtrees must be the same. Return
`p.val == q.val and same(p.left, q.left) and same(p.right, q.right)`.

**Interview Relevance:** These three problems all follow the “return upward” pattern from Slide 5. The skill is
identifying what to return before writing code. Practice this mental step for every tree problem.
<p align="right"><a href="#top">↑ Back to Top</a></p>

---

## SECTION 8: Iterative DFS with Explicit Stack

**Why Iterative DFS Exists:**
Recursive DFS uses the call stack implicitly. For very deep trees (depth exceeding the recursion limit), this causes a
stack overflow. Iterative DFS uses an explicit stack data structure, which has no depth limit.

**Iterative Preorder Template:**

```python
def preorder_iterative(root):
    if not root:
        return []
    result = []
    stack = [root]
    while stack:
        node = stack.pop()
        result.append(node.val)
        if node.right:
            stack.append(node.right)
        if node.left:
            stack.append(node.left)
    return result
```

**Why Right Is Pushed Before Left:**
The stack is LIFO. If you push right first, left is on top and gets processed first. This gives the correct preorder
sequence: node, left subtree, right subtree.

**Iterative Inorder Template:**

```python
def inorder_iterative(root):
    result = []
    stack = []
    current = root
    while current or stack:
        while current:
            stack.append(current)
            current = current.left
        current = stack.pop()
        result.append(current.val)
        current = current.right
    return result
```

Inorder is trickier because you need to go as far left as possible before processing. The inner while loop pushes all
left children onto the stack.

**When to Use Iterative vs Recursive:**

| Situation                                               | Use                                      |
|---------------------------------------------------------|------------------------------------------|
| Default for interviews                                  | Recursive (simpler to write and explain) |
| Tree might be very deep (100,000+ nodes)                | Iterative (avoids stack overflow)        |
| Interviewer asks for iterative explicitly               | Iterative                                |
| Need to process nodes in a specific non-recursive order | Iterative (more control over traversal)  |

**Interview Relevance:** Most interviewers accept recursive solutions. However, being able to write iterative DFS when
asked shows deeper understanding of how recursion works under the hood, connecting directly to the stack concepts from
the previous course.
<p align="right"><a href="#top">↑ Back to Top</a></p>

---

## SECTION 9: BFS and Level Order Traversal

**Recognition Signal:**
The problem asks about levels, layers, depth, or requires processing all nodes at the same depth before moving deeper.
Words like “level by level,” “shortest path in an unweighted tree,” or “layer” signal BFS.

**How BFS Works on Trees:**
Use a queue. Start with the root. For each node, process it and add its children to the queue. Process all nodes at the
current level before moving to the next level.

**Why BFS Processes Level by Level:**
The queue ensures FIFO (first in, first out) order. All nodes at depth d are added to the queue before any node at depth
d+1. So when you process the queue, you naturally process one level at a time.

**When to Use BFS vs DFS:**

| Use BFS When                            | Use DFS When                            |
|-----------------------------------------|-----------------------------------------|
| Need to process level by level          | Need to explore full paths to leaves    |
| Need shortest path (unweighted)         | Need to return information upward       |
| Need to find something at minimum depth | Need to check properties of subtrees    |
| Zigzag or level-specific operations     | Height, diameter, path sum calculations |

**Interview Tip:** If the problem mentions “level,” “depth,” “layer,” or “shortest,” default to BFS. If it mentions
“path,” “height,” “subtree,” or “validate,” default to DFS. This heuristic is correct about 90% of the time.

**Interview Relevance:** BFS on trees is simpler than BFS on graphs (no visited set needed, since trees have no cycles).
Mastering tree BFS first makes graph BFS in the next section easier to learn.
<p align="right"><a href="#top">↑ Back to Top</a></p>

---

## SECTION 10: BFS Template

<p align="right"><a href="#top">↑ Back to Top</a></p>

---

## SECTION 11: Problem Walkthrough, Binary Tree Level Order Traversal

<p align="right"><a href="#top">↑ Back to Top</a></p>

---

## SECTION 12: BST Invariants and Properties

<p align="right"><a href="#top">↑ Back to Top</a></p>

---

## SECTION 13: Problem Walkthrough, Validate Binary Search Tree

<p align="right"><a href="#top">↑ Back to Top</a></p>

---

## SECTION 13B: BST Validation, Range-Based Approach

<p align="right"><a href="#top">↑ Back to Top</a></p>

---

## SECTION 14: Interview Practice, BFS and BST Patterns

<p align="right"><a href="#top">↑ Back to Top</a></p>

---

## SECTION 15: Tree Path Problems

<p align="right"><a href="#top">↑ Back to Top</a></p>

---

## SECTION 16: Problem Walkthrough, Path Sum

<p align="right"><a href="#top">↑ Back to Top</a></p>

---

## SECTION 17: Problem Walkthrough, Lowest Common Ancestor

<p align="right"><a href="#top">↑ Back to Top</a></p>

---

## SECTION 17B: Lowest Common Ancestor, Tracing Paths Through the Tree

<p align="right"><a href="#top">↑ Back to Top</a></p>

---

## SECTION 18: DFS vs BFS Decision Framework for Trees

<p align="right"><a href="#top">↑ Back to Top</a></p>

---

## SECTION 19: Common Mistakes and Interview Tips

<p align="right"><a href="#top">↑ Back to Top</a></p>

---

## SECTION 20: Section Cheat Sheet

<p align="right"><a href="#top">↑ Back to Top</a></p>

---

## SECTION 21: Section Summary and Pattern Recognition Signals

<p align="right"><a href="#top">↑ Back to Top</a></p>

---

### Common Examples of What Flows Upward

* **Count Total Nodes:** `return 1 + left + right;` (Base case: `0`)
* **Sum of All Nodes:** `return node.val + left + right;` (Base case: `0`)
* **Check if Same Tree:** `return p.val == q.val && isSame(p.left, q.left) && isSame(p.right, q.right);`
* **Diameter / Balanced Tree:** Child returns `height` upward, while updating a global `maxDiameter` or checking
  `Math.abs(left - right) <= 1`.
