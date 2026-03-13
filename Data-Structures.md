This page covers every data structure visualized in DSViz — what operations are supported, what application problems are demonstrated, and how each one is rendered.

---

## Arrays

**Renderer:** HTML Canvas

### Standard Operations
| Operation | Description |
|---|---|
| Linear Search | Scans each element left to right until the target is found |
| Binary Search | Repeatedly halves the search space on a sorted array |
| Insert | Inserts a value at a given index, shifting elements right |
| Remove | Removes a value at a given index, shifting elements left |
| Update | Replaces the value at a given index |

### Application Problems
| Problem | Description |
|---|---|
| Array Reversal | Reverses the array in-place using two pointers |
| Two Sum (Sorted) | Finds two elements that sum to a target using two pointers |
| Cycle Detection | Treats the array as a graph and detects cycles |

---

## Linked Lists

**Renderer:** SVG

Supports three variants: **Singly**, **Doubly**, and **Circular** linked lists.

### Standard Operations
| Operation | Description |
|---|---|
| Traversal (Iterative) | Walks the list node by node from head to tail |
| Traversal (Recursive) | Walks the list using recursive calls, showing the call stack |
| Insertion | Inserts a node at the head, tail, or a given position |
| Deletion | Removes a node by value or position |
| Search | Finds a node with a given value |
| Reverse | Reverses the list in-place by re-wiring next pointers |

### Application Problems
| Problem | Description |
|---|---|
| Cycle Detection (Floyd's) | Detects a cycle using slow and fast pointers |
| Merge Two Sorted Lists | Merges two sorted lists into one sorted list |
| Palindrome Check | Checks whether the list reads the same forwards and backwards |
| Intersection Point | Finds the node where two lists merge |
| Odd-Even Rearrangement | Groups nodes at odd indices before nodes at even indices |

---

## Stacks

**Renderer:** SVG

### Standard Operations
| Operation | Description |
|---|---|
| Push | Adds an element to the top of the stack |
| Pop | Removes the top element |
| Peek | Views the top element without removing it |

### Application Problems
| Problem | Description |
|---|---|
| Reverse a String | Pushes characters onto the stack, pops to reverse |
| Balanced Parentheses | Validates bracket pairs using a stack |
| Postfix Evaluator | Evaluates a postfix expression using an operand stack |
| Browser History Simulator | Models back/forward navigation with two stacks |

---

## Queues

**Renderer:** SVG

### Standard Operations
| Operation | Description |
|---|---|
| Enqueue | Adds an element to the rear |
| Dequeue | Removes an element from the front |
| Peek | Views the front element without removing it |

### Application Problems
| Problem | Description |
|---|---|
| Binary Number Generator | Generates binary numbers by enqueuing transformed values |
| Hot Potato Simulator | Eliminates players in a circle using a queue |

---

## Trees

**Renderer:** SVG

Supports three variants: **General Tree**, **Binary Search Tree (BST)**, and **AVL Tree** (self-balancing BST).

### Standard Operations
| Operation | Description |
|---|---|
| Insert | Inserts a value maintaining BST/AVL properties |
| Delete | Removes a node, re-wiring the tree to maintain properties |
| Search | Finds a node with a given value |
| In-order Traversal | Left → Root → Right |
| Pre-order Traversal | Root → Left → Right |
| Post-order Traversal | Left → Right → Root |
| BFS | Level-by-level traversal using a queue |
| Zig-Zag Traversal | BFS alternating left-to-right and right-to-left by level |
| Find Min / Max | Finds the minimum or maximum value node |

### Application Problems
| Problem | Description |
|---|---|
| Validate BST | Verifies the tree satisfies BST ordering at every node |
| Calculate Height | Finds the longest path from root to leaf |
| Calculate Diameter | Finds the longest path between any two nodes |
| Lowest Common Ancestor (LCA) | Finds the deepest node that is an ancestor of two given nodes |
| Left View | Nodes visible when the tree is viewed from the left |
| Right View | Nodes visible when the tree is viewed from the right |
| Top View | Nodes visible when the tree is viewed from above |
| Bottom View | Nodes visible when the tree is viewed from below |

---

## Graphs

**Renderer:** SVG

Supports three variants: **Directed**, **Undirected**, and **Weighted** graphs.

### Standard Operations
| Operation | Description |
|---|---|
| BFS | Explores nodes level by level from a source node |
| DFS | Explores as deep as possible before backtracking |
| Check Connectivity | Determines whether the graph is fully connected |
| Detect Cycle | Detects the presence of a cycle in the graph |
| Highlight Neighbors | Highlights all adjacent nodes of a selected node |

### Application Problems
| Problem | Algorithm |
|---|---|
| Shortest Path | Dijkstra's Algorithm |
| Shortest Path (heuristic) | A\* Search |
| Minimum Spanning Tree | Prim's Algorithm |
| Minimum Spanning Tree | Kruskal's Algorithm |
| Topological Sort | Kahn's Algorithm (BFS-based) |
| Network Flow | Ford-Fulkerson Algorithm |

---

For sorting algorithms and recursion see [[Algorithms]].