# Data Structures & Algorithms Visualizer

**DSViz** is an open-source, interactive web application that helps students and developers understand data structures and algorithms through step-by-step visual animations — not just reading about them, but *watching* them execute.

<p align="center">
  <img src="https://dsviz.app/Site_logo.png" alt="Data Structures Visualizer logo" width="120" />
</p>

🌐 **Live App:** [dsviz.app](https://dsviz.app) &nbsp;|&nbsp; 📁 **Repository:** [github.com/dsviz/Data-Structures-Visualizer](https://github.com/dsviz/Data-Structures-Visualizer)

---

## What It Does

Most people learn DSA by reading pseudocode or tracing through examples on paper. DSViz makes that process visual and interactive. You can:

- Watch an algorithm execute **one step at a time**
- **Pause, rewind, and replay** any operation
- **Control the speed** — slow it down while learning, speed it up when reviewing
- See exactly **what the algorithm is doing** at each step, with a plain-English description

Every data structure and algorithm is implemented as a step generator — a sequence of discrete logical states the animation engine walks through. This means playback controls work universally across every visualizer in the app.

---

## Covered Topics

| Category | Topics |
|---|---|
| **Arrays** | Search, Insert, Remove, Reversal, Two Sum |
| **Linked Lists** | Singly, Doubly, Circular — Traversal, Cycle Detection, Merge, Palindrome |
| **Stacks** | Push/Pop/Peek, Balanced Parentheses, Postfix Evaluator, Browser History |
| **Queues** | Enqueue/Dequeue, Binary Number Generator, Hot Potato |
| **Trees** | BST, AVL — Insert, Delete, Traversals, LCA, Views |
| **Graphs** | BFS, DFS, Dijkstra, A\*, Prim, Kruskal, Topological Sort, Ford-Fulkerson |
| **Sorting** | Bubble, Selection, Insertion, Merge, Quick |
| **Recursion** | Fibonacci (with call stack visualization) |

---

## Tech Stack

Built with **React**, **TypeScript**, and **Vite** on the frontend. Visualizations use **SVG** for pointer-based structures (trees, graphs, linked lists) and **HTML Canvas** for index-based structures (arrays, sorting). State is managed with **Zustand**. The optional backend runs **Express + Prisma + PostgreSQL**.

---

## Wiki Pages

| Page | Description |
|---|---|
| [[Getting Started]] | Install, configure, and run the app locally |
| [[Architecture]] | How the layers connect — algorithm engine, step generator, animation engine |
| [[Project Structure]] | Directory map and what each folder does |
| [[Data Structures]] | Every data structure covered and its supported operations |
| [[Algorithms]] | Sorting, graph, and recursion algorithms with complexity tables |
| [[API Reference]] | Backend endpoints, request/response shapes, auth flow |
| [[Adding a New Algorithm]] | Step-by-step guide for contributors |
| [[Testing]] | How to run the test suite and write new tests |
| [[Deployment]] | How dsviz.app is deployed and environment variables needed |
| [[Roadmap]] | What's done, what's planned |
| [[Contributing]] | Fork/PR workflow, branch naming, coding standards |
| [[Code of Conduct]] | Community guidelines |
| [[The Ultimate LeetCode Practice Hub]] | The Ultimate LeetCode Practice Hub |

---

## Quick Start
```bash
git clone https://github.com/dsviz/Data-Structures-Visualizer.git
cd Data-Structures-Visualizer
npm install
npm run dev
```

Then open `http://localhost:3000`. For full setup including the backend, see [[Getting Started]].

---

## Contributing

Contributions are welcome — new algorithms, bug fixes, docs improvements, or UI polish. Read [[Contributing]] and [[Adding a New Algorithm]] to get started, then open a PR.

---

## License

MIT — see [LICENSE](https://github.com/dsviz/Data-Structures-Visualizer/blob/main/LICENSE).