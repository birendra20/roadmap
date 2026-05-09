# Week 5, Day 3 — useState & State Batching

## Topics Covered
1. [useState Internals & Rules of Hooks](./01-usestate-internals.md)
2. [State Batching — React 17 vs 18](./02-state-batching.md)

## Key Takeaways
- Hooks are stored as a **linked list** on the fiber node — identified by call ORDER, not name
- Rules of hooks exist because conditional/loop hooks shift the linked list alignment
- setState is **asynchronous** — enqueues an update, doesn't change the value immediately
- `setState(value)` uses closure value (stale); `setState(prev => ...)` uses latest pending state
- `setCount(count + 1)` three times = 1; `setCount(prev => prev + 1)` three times = 3
- React 17: batching only in event handlers
- React 18: automatic batching everywhere (setTimeout, promises, native events)
- `flushSync` opts out of batching — forces immediate DOM update (escape hatch)

## Interview Questions Covered
- How does useState work internally?
- Why can't you call hooks inside conditions or loops?
- What's the difference between setState(value) and setState(prev => newValue)?
- What is state batching in React?
- Why does React batch state updates?
- How would you force React to NOT batch updates?
- What's the difference between React 17 and React 18 batching?
