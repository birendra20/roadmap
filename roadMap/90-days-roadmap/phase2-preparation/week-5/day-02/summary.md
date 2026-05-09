# Week 5, Day 2 — Fiber Architecture

## Topics Covered
1. [Fiber Architecture — What, Why, How](./01-fiber-architecture.md)

## Key Takeaways
- Before Fiber (React 15): synchronous reconciliation blocked the main thread — UI froze during large updates
- Fiber = small units of work (one per component) that can be paused, resumed, aborted
- Two phases: Render Phase (interruptible, no DOM) and Commit Phase (synchronous, applies DOM changes)
- Double buffering: current tree + work-in-progress tree, swapped on commit
- Enables React 18 concurrent features: startTransition, Suspense, automatic batching
- Priority lanes system: user input > normal updates > transitions > idle work

## Interview Questions Covered
- What is React Fiber?
- What are the two phases of Fiber rendering?
- How does startTransition work under the hood?
