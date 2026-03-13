# Architecture

DSViz is built around a strict separation between algorithm logic and visual rendering. This makes it easy to add new algorithms without touching the UI, and easy to change the rendering without breaking algorithm correctness.

---

## Core Principle

> Algorithms generate **logical steps**. The animation engine turns those steps into **visuals**.

An algorithm never says "highlight this node blue." It says "we are now comparing node A with node B." The animation engine decides what that looks like on screen.

---

## High-Level Flow
```mermaid
flowchart LR
    User[User Browser] --> UI[React + Vite Frontend]

    subgraph Frontend
      UI --> Routes[Pages and Router]
      UI --> Stores[Zustand Stores]
      UI --> Hooks[Visualizer Hooks]
      Hooks --> Components[Visualizer Components]
      UI --> AIClient[AI Service Client]
      UI --> Auth[Supabase Auth and Profile]
    end

    AIClient --> API[Express AI Backend]
    API --> Providers[Gemini or Groq or OpenAI]

    Auth --> Supabase[(Supabase)]

    subgraph AI Flow
      Key[User API Key in localStorage] --> AIClient
      AIClient --> ChatEndpoint["/api/chat"]
      AIClient --> IntentEndpoint["/api/intent"]
      AIClient --> NarrateEndpoint["/api/narrate"]
    end
```

---

## Layers Explained

### 1. UI Layer — React Components
Handles user interaction: selecting an algorithm, entering input, pressing play/pause, adjusting speed. Components are purely presentational — they read from the Zustand store and dispatch actions to it.

### 2. State Layer — Zustand Store
Central source of truth for:
- Which algorithm is active
- Current step index
- Playback state (playing, paused, speed)
- The full step array for the current run

Zustand was chosen over Redux for its minimal boilerplate and direct mutation style, which suits the tight animation loop well.

### 3. Algorithm Engine
Pure TypeScript functions — no React, no DOM. Each algorithm takes an input (e.g. an array to sort, a graph with a source node) and returns a flat array of step objects. Steps are generated eagerly upfront so rewind is free.

Example step shape for a sorting algorithm:
```typescript
type SortStep = {
  array: number[];
  comparing: [number, number] | null;
  swapped: [number, number] | null;
  sorted: number[];
  description: string;
}
```

### 4. Step Generator
Part of the algorithm engine. Each algorithm is written to yield steps at every meaningful decision point — a comparison, a swap, a pointer move, a node visit. The granularity of steps directly controls how much detail the user can see.

### 5. Animation Engine
A custom hook (`useAnimationEngine` or similar) that:
- Holds a reference to the step array
- Advances the step index on a timer (respecting speed setting)
- Exposes play, pause, stepForward, stepBackward, reset controls
- Fires a render callback with the current step on each tick

### 6. Rendering Layer
Two renderers, chosen based on the data structure:

| Renderer | Used For | Why |
|---|---|---|
| **HTML Canvas** | Arrays, sorting bars | Fast redraws for many elements |
| **SVG** | Trees, graphs, linked lists | Declarative, easy to animate nodes and edges with React state |

---

## Key Design Decisions

**Why step arrays instead of async generators?**
Pre-generating all steps upfront makes rewind trivially O(1) — just decrement the index. Async generators would require re-running the algorithm backwards, which is complex for many algorithms.

**Why Zustand over Context?**
React Context re-renders the entire subtree on every state change. The animation loop updates state many times per second, so a more targeted state manager is necessary.

**Why SVG for trees/graphs?**
SVG nodes are DOM elements — they can be individually targeted, transitioned with CSS, and composed with React's rendering model. Canvas would require manual hit-testing and redraw logic for pointer-based structures.

---

## Module Dependency Diagram
```
pages/
  └── uses → components/
                └── uses → hooks/
                             └── uses → utils/ (algorithm engine, step generators)
                                          └── reads → data/ (constants, metadata)
```

The `server/` directory is entirely independent of `src/` and communicates only via HTTP.

---

For the directory layout see [[Project Structure]]. For how to plug in a new algorithm see [[Adding a New Algorithm]].