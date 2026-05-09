# Fiber Architecture — What It Is & Why It Was Needed

## The Problem: Synchronous Rendering (React 15 and earlier)

### What was happening before Fiber?

Before React 16, reconciliation was **synchronous and uninterruptible**. When state changed:

1. React starts diffing from the top of the component tree
2. Walks through ALL nodes (could be 10,000+ in a big app)
3. Calculates ALL the changes
4. **Blocks the main thread the entire time**

### Why is blocking the main thread bad?

The browser's main thread handles EVERYTHING:

| Task | What it does |
|------|-------------|
| JavaScript execution | Running your React code, event handlers |
| DOM updates | Painting pixels on screen |
| User input | Responding to clicks, typing, scrolling |
| Animations | requestAnimationFrame, CSS transitions |

At 60fps, you have **16.6ms per frame**. If React's reconciliation takes 50ms, the browser:
- ❌ Cannot respond to clicks for 50ms
- ❌ Cannot show typed characters for 50ms
- ❌ Drops 3 frames — UI feels janky/frozen

### The core problem in one sentence

> React's old reconciler was like a worker who starts a task and CANNOT stop until it's finished — even if something more urgent comes up (like the user typing).

---

## What is Fiber?

### Interview-Ready Definition

Fiber is React's **reimplementation of the core reconciliation algorithm** (introduced in React 16) that makes rendering work **interruptible and prioritizable**.

Instead of processing the entire component tree in one synchronous pass, Fiber breaks the work into small **units of work** (called "fibers") that can be:

| Capability | What it means |
|-----------|---------------|
| **Paused** | Stop in the middle, let the browser handle urgent tasks (user input, animations) |
| **Resumed** | Come back and continue where you left off |
| **Aborted** | Throw away in-progress work if something higher priority comes in |
| **Reused** | Don't redo work that's already been calculated |

### What is a Fiber Node?

Each component in your app becomes a **fiber node** — a JavaScript object containing:

```javascript
// Simplified fiber node structure
{
  type: ComponentFunction,       // What component this is
  key: 'unique-key',            // For reconciliation
  stateNode: domElement,        // Reference to actual DOM node (or component instance)
  
  // Relationships (linked list, NOT a tree array)
  child: fiberNode,             // First child
  sibling: fiberNode,           // Next sibling
  return: fiberNode,            // Parent (called "return" because it's where work returns to)
  
  // Work tracking
  pendingProps: {},             // New props to process
  memoizedProps: {},            // Props from last render
  memoizedState: {},            // State from last render
  
  // Priority & scheduling
  lanes: 0b0001,               // Priority level (binary lanes system)
  flags: 'Update',             // What kind of work needs to be done (Placement, Update, Deletion)
}
```

**Key insight:** Fibers use a **linked list** structure (child → sibling → return) instead of a tree with arrays of children. This makes it easy to pause at any node and resume later — you always know where to go next.

### Analogy: Chef in a Kitchen

> **Before Fiber (React 15):** A chef who starts cooking a 10-course meal and CANNOT stop — even if the kitchen is on fire. Must finish all 10 courses before doing anything else.
>
> **After Fiber (React 16+):** A chef who cooks one dish at a time, checks between each dish: "Is there something more urgent? Is a customer waiting? Is the kitchen on fire?" If yes, handle that first, then come back to cooking.

- Each "dish" = a fiber (small unit of work)
- "Checking between dishes" = React yielding back to the browser
- "Kitchen on fire" = user typing, clicking, or high-priority update

---

## The Two Phases of Fiber

This is the most important concept to understand. Fiber splits rendering into **two distinct phases**:

```mermaid
graph LR
    A[State Change] --> B[RENDER PHASE<br/>Interruptible ⏸️]
    B --> C[COMMIT PHASE<br/>Synchronous ▶️]
    C --> D[DOM Updated<br/>User sees changes]
```

### Explanation:
- **State Change** triggers the whole process
- **Render Phase** does the thinking (diffing, calculating changes) — CAN be paused/aborted
- **Commit Phase** applies changes to the real DOM — CANNOT be interrupted (must be atomic)
- **Result** — user sees the updated UI

---

### Phase 1: Render Phase (Interruptible ⏸️)

**What happens here:**
- React walks through the fiber tree
- Calls your component functions (to get the new JSX)
- Compares old fibers with new fibers (reconciliation/diffing)
- Builds a **work-in-progress tree** (a copy of the fiber tree with changes marked)
- Marks fibers with "flags" (needs Update, needs Placement, needs Deletion)

**Critical property: This phase has NO side effects on the DOM.**

Nothing visible changes on screen during this phase. React is just *thinking* — figuring out what needs to change. Because there are no side effects, this work can be:
- Paused (yield to browser for user input)
- Restarted from scratch (if higher priority work comes in)
- Thrown away (if the update is no longer relevant)

**What this means for your code:**
- Your component function body runs during this phase
- `render()` in class components runs here
- This phase may run **multiple times** for the same update (if interrupted and restarted)
- ⚠️ Never put side effects (API calls, DOM manipulation) directly in the render phase

---

### Phase 2: Commit Phase (Synchronous ▶️)

**What happens here:**
- React takes the work-in-progress tree (with all the flags)
- Applies ALL the DOM changes in one synchronous batch
- Calls lifecycle methods / effects:
  - `componentDidMount` / `componentDidUpdate`
  - `useLayoutEffect` (runs synchronously after DOM update)
  - `useEffect` (scheduled to run asynchronously after paint)

**Critical property: This phase CANNOT be interrupted.**

Once React starts committing to the DOM, it must finish. Otherwise you'd see a half-updated UI (some elements updated, others not). This must be atomic.

**The commit phase has 3 sub-phases:**

| Sub-phase | What happens | Example |
|-----------|-------------|---------|
| Before mutation | Read from DOM before changes | `getSnapshotBeforeUpdate` |
| Mutation | Actually mutate the DOM | Insert, update, delete DOM nodes |
| Layout | Run effects that need DOM measurements | `useLayoutEffect`, `componentDidMount` |

After layout, the browser paints, and then `useEffect` runs asynchronously.

---

### Why This Split Matters

| | Render Phase | Commit Phase |
|--|-------------|-------------|
| **Can be interrupted?** | ✅ Yes | ❌ No |
| **Touches the DOM?** | ❌ No | ✅ Yes |
| **May run multiple times?** | ✅ Yes (if restarted) | ❌ No (runs once) |
| **Side effects allowed?** | ❌ No (pure computation only) | ✅ Yes |
| **Your code that runs here** | Component function body, render() | useEffect, useLayoutEffect, componentDidMount/Update |

**Interview gold:** This is why React docs say "rendering should be pure." Your component function runs in the Render Phase, which can be called multiple times. If you put `fetch()` directly in your component body (not in useEffect), it could fire multiple times unexpectedly.

---

## The Work Loop — How Fiber Actually Processes Work

```javascript
// Simplified version of React's work loop
function workLoop(deadline) {
  let shouldYield = false;
  
  while (nextUnitOfWork && !shouldYield) {
    // Process one fiber node
    nextUnitOfWork = performUnitOfWork(nextUnitOfWork);
    
    // Check: does the browser need the thread back?
    shouldYield = deadline.timeRemaining() < 1;
  }
  
  // If there's still work, schedule it for later
  if (nextUnitOfWork) {
    requestIdleCallback(workLoop);
  } else {
    // All render work done — commit!
    commitRoot();
  }
}
```

### Line-by-line explanation:
- `nextUnitOfWork` — the current fiber node being processed
- `performUnitOfWork` — processes one fiber, returns the next one to process
- `deadline.timeRemaining()` — asks the browser "how much idle time do I have left?"
- If time is up → **yield** (give control back to browser), schedule remaining work for later
- If all work is done → **commit** (apply everything to DOM in one go)

**Note:** Modern React uses a custom scheduler (not `requestIdleCallback` directly) for better control, but the concept is the same.

---

## Double Buffering — Current Tree vs Work-in-Progress Tree

React maintains **two fiber trees** at all times:

```mermaid
graph TB
    subgraph "Current Tree (what's on screen)"
        A1[App] --> B1[Header]
        A1 --> C1[Content]
        C1 --> D1[List]
    end
    
    subgraph "Work-in-Progress Tree (being built)"
        A2[App] --> B2[Header]
        A2 --> C2[Content ⚡changed]
        C2 --> D2[List ⚡changed]
    end
    
    A1 -.->|alternate| A2
    B1 -.->|alternate| B2
    C1 -.->|alternate| C2
    D1 -.->|alternate| D2
```

### What this diagram shows:
- **Current tree** — represents what's currently displayed on screen
- **Work-in-progress (WIP) tree** — being built during the Render Phase with new changes
- **`alternate` pointers** — each fiber in the current tree has a pointer to its counterpart in the WIP tree (and vice versa)
- **On commit** — React swaps the pointers: WIP becomes current, old current becomes the next WIP (recycled, not garbage collected)

### Why double buffering?
- React can build the new tree without disturbing the current one
- If work is aborted, the current tree is still intact (user sees no glitch)
- Fiber nodes are reused between trees (less garbage collection pressure)

**Analogy:** Like a video editor rendering a new frame in the background while the current frame is still displayed. Only when the new frame is fully ready does it swap in.

---

## Concurrent Features Enabled by Fiber

Fiber's interruptible rendering is what makes these React 18+ features possible:

### 1. `startTransition` — Mark updates as low priority

```jsx
import { startTransition } from 'react';

function SearchPage() {
  const [query, setQuery] = useState('');
  const [results, setResults] = useState([]);

  function handleChange(e) {
    // HIGH priority — update input immediately (user sees their typing)
    setQuery(e.target.value);
    
    // LOW priority — can be interrupted if user keeps typing
    startTransition(() => {
      setResults(filterLargeList(e.target.value));
    });
  }
}
```

**How Fiber makes this work:**
- The `setQuery` update gets high-priority lanes → processed immediately
- The `setResults` update gets transition lanes → can be interrupted
- If the user types another character before results finish rendering, React **aborts** the in-progress results render and starts a new one with the latest query
- Without Fiber, both updates would block the thread equally

### 2. `useDeferredValue` — Defer a value to low priority

```jsx
function SearchResults({ query }) {
  const deferredQuery = useDeferredValue(query);
  
  // This renders with the OLD query while new results are being prepared
  // Prevents the input from feeling sluggish
  return <HeavyList filter={deferredQuery} />;
}
```

### 3. Suspense for Data Fetching

Fiber allows React to "suspend" rendering of a component (pause its fiber), show a fallback, and resume when data is ready — without blocking other parts of the tree.

### 4. Automatic Batching (React 18)

Fiber's scheduler can batch multiple state updates into a single render pass, even in async contexts (setTimeout, promises, event listeners) — something React 17 couldn't do outside event handlers.

---

## Priority Levels (Lanes)

React uses a **lanes** system (binary bitmask) to assign priority:

| Priority | Example | Lane |
|----------|---------|------|
| Immediate (Sync) | `flushSync()`, discrete user input | SyncLane |
| User-blocking | Click, keypress | InputContinuousLane |
| Normal | `setState` in event handler | DefaultLane |
| Transition | `startTransition` | TransitionLanes |
| Idle | Offscreen, prerendering | IdleLane |

Higher priority work can interrupt lower priority work. This is how typing stays responsive even when a heavy list is re-rendering.

---

## Common Mistakes & Misconceptions

| Misconception | Reality |
|--------------|---------|
| "Fiber makes React faster" | Fiber doesn't make individual renders faster. It makes the UI MORE RESPONSIVE by not blocking the thread. |
| "Every render is interruptible" | Only concurrent features (startTransition, Suspense) use interruptible rendering. Normal setState is still synchronous in practice. |
| "Fiber is the Virtual DOM" | Fiber is the ENGINE that processes the Virtual DOM. The VDOM is the data structure; Fiber is the algorithm that works on it. |
| "Component functions only run once per update" | In concurrent mode, the Render Phase may restart, causing your function to run multiple times. Keep it pure! |

---

## Interview Q&A

**Q: What is React Fiber?**

**Ideal Answer (structured — 4 points):**

- **What it is:** Fiber is React's reimplementation of the reconciliation algorithm, introduced in React 16. It replaces the old synchronous, recursive reconciler with an incremental one
- **The problem it solved:** Before Fiber, when React reconciled a large component tree, it blocked the main thread for the entire duration. This meant user interactions (typing, clicking) couldn't be processed, causing jank and unresponsive UIs
- **How it works:** Fiber breaks rendering work into small units called 'fibers' — one per component. It processes them one at a time in a work loop, checking between each unit whether the browser needs the thread back. Work is split into two phases: the **Render Phase** (interruptible, no DOM changes, pure computation) and the **Commit Phase** (synchronous, applies all DOM changes atomically)
- **What it enables:** This architecture enables concurrent features in React 18 — `startTransition` for priority-based rendering, Suspense for async rendering, and automatic batching. High-priority updates (user typing) can interrupt low-priority updates (filtering a large list)

---

**Q: What are the two phases of Fiber rendering?**

**Ideal Answer:**

- Fiber splits rendering into the **Render Phase** and the **Commit Phase**
- **Render Phase:**
  - React does the diffing — calls component functions, compares old and new fibers, builds a work-in-progress tree with flags marking what changed
  - This phase is **interruptible** — React can pause, abort, or restart it
  - No DOM is touched here, so there are no visible side effects
- **Commit Phase:**
  - Takes the completed work-in-progress tree and applies all DOM mutations synchronously
  - This phase **cannot be interrupted** because you can't show a half-updated UI
  - After DOM mutations, React runs effects (`useLayoutEffect` synchronously, `useEffect` asynchronously after paint)
- Key implication: your component function body runs in the Render Phase and may execute multiple times, so it must be pure — no side effects, no API calls directly in the function body

---

**Q: How does `startTransition` work under the hood?**

**Ideal Answer:**

- `startTransition` marks a state update with a lower priority lane
- When React's scheduler processes the work loop, it checks priority — if a higher-priority update comes in (like user typing), React can interrupt the in-progress transition render, discard that work-in-progress tree, and process the urgent update first
- Once the urgent work is committed, React restarts the transition render with the latest state
- The user never sees a stale or half-rendered transition — either the old UI stays visible or the fully-completed new UI swaps in

---

*Previous: [Day 1 — Virtual DOM & Reconciliation](../day-01/summary.md)*
*Next: [Day 3 — useState & State Batching](../day-03/summary.md)*
