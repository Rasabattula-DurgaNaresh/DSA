<style>
  code {
    color: #d73a49 !important;
    background-color: #f6f8fa !important;
    padding: 2px 4px;
    border-radius: 4px;
  }
</style>

# Section 1: Tree Patterns

[SLIDE 1: Section Intro, Tree Patterns](#slide-1-section-intro-tree-patterns)

[SLIDE 2: Tree Terminology and Mental Model](#slide-2-tree-terminology-and-mental-model)

[SLIDE 3: Recursive DFS, Preorder, Inorder, Postorder](#slide-3-recursive-dfs-preorder-inorder-postorder)

[SLIDE 4: Problem Walkthrough, Maximum Depth of Binary Tree](#slide-4-problem-walkthrough-maximum-depth-of-binary-tree)

[SLIDE 5: Returning Values Upward in Recursion](#slide-5-returning-values-upward-in-recursion)

---

### SLIDE 1: Section Intro, Tree Patterns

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

### SLIDE 2: Tree Terminology and Mental Model

Content for slide 2 goes here...
