# Week 1, Day 5 — Event Loop, Microtasks & Macrotasks

## Topics Covered
1. [Event Loop, Microtasks & Macrotasks](./01-event-loop.md)

## Key Takeaways

### The Algorithm (Memorize This)
```
1. Run all sync code (until stack is empty)
2. Drain ENTIRE microtask queue
3. Pick ONE macrotask
4. Repeat from step 2
```

### Priority Order
1. **Synchronous code** (runs first, blocking)
2. **Microtasks** — Promise.then, queueMicrotask, MutationObserver, (Node: process.nextTick)
3. **Macrotasks** — setTimeout, setInterval, I/O, UI events

### Critical Facts
- Microtasks drain COMPLETELY before any macrotask runs
- New microtasks added during draining → also run in same cycle
- Only ONE macrotask per cycle, then microtasks drain again
- `setTimeout(cb, 0)` runs AFTER current microtasks
- `await` pauses function; code after = microtask when resolved
- Infinite microtasks → page freezes (starvation)

### Common Traps
- setTimeout(0) doesn't mean "now" — runs after microtasks
- Chained `.then()` vs multiple independent chains → interleave via FIFO
- async function body runs synchronously UNTIL first await
- `process.nextTick` (Node) has even HIGHER priority than promises

## Practice Questions (Answer Later)
- 7 "predict the output" questions (easy → very hard)
- Explanation question for async/await interleaving
- 5 interview Q&As

## Interview Questions Covered
- What is the event loop?
- Microtasks vs macrotasks difference
- Why Promise fires before setTimeout(0)
- How async/await interacts with event loop
- Can infinite microtasks block the page?

---

*Previous: [Day 4 — Prototypes & Inheritance](../day-04/summary.md)*
