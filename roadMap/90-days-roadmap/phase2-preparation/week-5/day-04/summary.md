# Week 5, Day 4 — useEffect Deep Dive

## Topics Covered
1. [useEffect Deep Dive](./01-useeffect-deep-dive.md)

## Key Takeaways
- useEffect = **synchronize side effects with state/props**, NOT lifecycle methods
- Runs **after browser paint** (non-blocking) — user sees UI before effect fires
- useLayoutEffect runs **before paint** (blocking) — only for DOM measurements
- Dependency array: no array = every render, `[]` = once, `[deps]` = when deps change
- React compares deps with `Object.is()` — objects/arrays create new references every render (trap!)
- Cleanup runs: before next effect execution + on unmount (with OLD closure values)
- **Stale closure:** empty deps = frozen closure. Fix with functional updates, useRef, or adding deps
- **Race conditions:** Use AbortController in cleanup to cancel stale requests
- **Debouncing pattern:** setTimeout in effect + clearTimeout in cleanup

## Common Patterns
- Data fetching with AbortController
- Event listeners (add in setup, remove in cleanup)
- Debounced search (setTimeout + cleanup)
- Custom `useInterval` hook (useRef for latest callback)

## Interview Questions Covered
- Explain useEffect and when it runs
- What is the stale closure problem in useEffect?
- What's the difference between useEffect and useLayoutEffect?
- How would you handle a race condition in useEffect data fetching?
