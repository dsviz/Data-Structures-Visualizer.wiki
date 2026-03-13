This page covers sorting algorithms and advanced algorithms visualized in DSViz, including time and space complexity for each.

---

## Sorting Algorithms

**Renderer:** HTML Canvas

All sorting visualizers operate on arrays of integers. Each step shows which elements are being compared, which are being swapped, and which are confirmed sorted.

### Bubble Sort

Repeatedly steps through the array, compares adjacent elements, and swaps them if they are in the wrong order. The largest unsorted element bubbles to its correct position on each pass.

| | |
|---|---|
| **Best Case** | O(n) |
| **Average Case** | O(n²) |
| **Worst Case** | O(n²) |
| **Space** | O(1) |
| **Stable** | Yes |

---

### Selection Sort

Finds the minimum element in the unsorted portion of the array and swaps it into its correct position. Does fewer swaps than bubble sort but the same number of comparisons.

| | |
|---|---|
| **Best Case** | O(n²) |
| **Average Case** | O(n²) |
| **Worst Case** | O(n²) |
| **Space** | O(1) |
| **Stable** | No |

---

### Insertion Sort

Builds the sorted array one element at a time by inserting each new element into its correct position among the already-sorted elements.

| | |
|---|---|
| **Best Case** | O(n) |
| **Average Case** | O(n²) |
| **Worst Case** | O(n²) |
| **Space** | O(1) |
| **Stable** | Yes |

---

### Merge Sort

Divides the array in half recursively until single-element subarrays remain, then merges the subarrays back together in sorted order. The visualization shows both the divide and merge phases.

| | |
|---|---|
| **Best Case** | O(n log n) |
| **Average Case** | O(n log n) |
| **Worst Case** | O(n log n) |
| **Space** | O(n) |
| **Stable** | Yes |

---

### Quick Sort

Selects a pivot element, partitions the array so all elements less than the pivot are to its left and all greater are to its right, then recursively sorts both partitions.

| | |
|---|---|
| **Best Case** | O(n log n) |
| **Average Case** | O(n log n) |
| **Worst Case** | O(n²) |
| **Space** | O(log n) |
| **Stable** | No |

---

## Graph Algorithms

For graph algorithm details see [[Data Structures#Graphs]]. Complexity summary:

| Algorithm | Time Complexity | Space Complexity |
|---|---|---|
| BFS | O(V + E) | O(V) |
| DFS | O(V + E) | O(V) |
| Dijkstra's | O((V + E) log V) | O(V) |
| A\* | O(E log V) | O(V) |
| Prim's MST | O(E log V) | O(V) |
| Kruskal's MST | O(E log V) | O(E) |
| Topological Sort | O(V + E) | O(V) |
| Ford-Fulkerson | O(E × max_flow) | O(V) |

*V = vertices, E = edges*

---

## Recursion

**Renderer:** SVG (call stack visualization)

### Fibonacci Sequence

Computes the nth Fibonacci number using naive recursion. The visualizer shows the recursive call tree expanding as calls are made and collapsing as they return, making it clear why naive recursion has exponential time complexity.

| | |
|---|---|
| **Time Complexity** | O(2ⁿ) |
| **Space Complexity** | O(n) — call stack depth |

### Factorial *(upcoming)*

Will visualize recursive factorial computation with call stack unwinding.

---

For data structure operations see [[Data Structures]]. For adding a new algorithm see [[Adding a New Algorithm]].