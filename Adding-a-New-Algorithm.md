This guide walks through exactly how to add a new algorithm or data structure operation to DSViz. Following the existing pattern keeps the codebase consistent and ensures your algorithm works with the playback controls automatically.

---

## Overview

Adding an algorithm involves three steps:

1. **Write the algorithm engine** — pure logic that generates steps
2. **Register the metadata** — name, category, complexity
3. **Wire up the UI** — connect the step array to the visualizer component

---

## Step 1 — Write the Step Generator

All algorithm logic lives in `src/utils/`. Create a new file or add to an existing one.

A step generator is a pure function that takes input and returns an array of step objects. It must not touch the DOM, React, or any global state.

### Define Your Step Type
```typescript
// src/utils/algorithms/yourAlgorithm.ts

export type YourAlgorithmStep = {
  // snapshot of data structure state at this step
  array: number[];
  // indices or nodes being acted on
  activeIndex: number | null;
  // plain-English description shown to the user
  description: string;
}
```

### Write the Generator
```typescript
export function generateYourAlgorithmSteps(input: number[]): YourAlgorithmStep[] {
  const steps: YourAlgorithmStep[] = [];
  const arr = [...input]; // always work on a copy

  // --- your algorithm logic here ---
  // push a step at every meaningful decision point

  steps.push({
    array: [...arr],
    activeIndex: null,
    description: 'Starting the algorithm.'
  });

  // ... more logic and steps ...

  steps.push({
    array: [...arr],
    activeIndex: null,
    description: 'Algorithm complete.'
  });

  return steps;
}
```

**Rules for step generators:**
- Always snapshot the array at each step (`[...arr]`) — never store a reference
- Push a step at every comparison, swap, pointer move, or node visit
- Write the `description` as if explaining to a beginner
- No side effects — the function must be pure

---

## Step 2 — Register Metadata

Add an entry to the algorithm catalog in `src/data/algorithms.ts`:
```typescript
{
  id: 'your-algorithm',
  name: 'Your Algorithm',
  category: 'Sorting', // Arrays | Linked Lists | Trees | Graphs | Sorting | Recursion
  timeComplexity: {
    best: 'O(n)',
    average: 'O(n log n)',
    worst: 'O(n²)',
  },
  spaceComplexity: 'O(1)',
  description: 'A short description of what the algorithm does and when to use it.',
  stable: true, // for sorting algorithms
}
```

If the backend is in use, also add the same entry to `server/prisma/seed.ts` so the database stays in sync with the frontend constants.

---

## Step 3 — Wire Up the UI

### Connect to the Visualizer Hook

In the relevant page (e.g. `src/pages/SortingPage.tsx`), import your step generator and pass it to the visualizer hook:
```typescript
import { generateYourAlgorithmSteps } from '../utils/algorithms/yourAlgorithm';

// Inside the component:
const steps = generateYourAlgorithmSteps(inputArray);
```

The animation hook takes the steps array and handles all playback automatically — you don't need to write any timer or index logic.

### Render the Steps

Pass the current step to your renderer component. For array-based algorithms, the Canvas renderer reads `step.array` and `step.activeIndex`. For pointer-based structures, the SVG renderer reads node and edge state from the step.

If you are adding a completely new data structure type, you will need to create a new renderer component in `src/components/`. Follow the pattern of an existing renderer — it receives a single step object as a prop and is otherwise stateless.

---

## Checklist Before Opening a PR

- [ ] Step generator is a pure function with no side effects
- [ ] Every meaningful decision point in the algorithm pushes a step
- [ ] Each step has a clear `description` string
- [ ] Metadata added to `src/data/algorithms.ts`
- [ ] Metadata added to `server/prisma/seed.ts` if using backend
- [ ] The algorithm is connected to a page and renders correctly
- [ ] Tested with edge cases (empty input, single element, already sorted, etc.)

---

See [[Architecture]] for how the step generator fits into the broader system. See [[Contributing]] for the PR workflow.