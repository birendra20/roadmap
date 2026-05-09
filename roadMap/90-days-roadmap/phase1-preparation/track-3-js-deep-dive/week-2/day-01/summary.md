# Week 2, Day 1 — Callbacks & Callback Hell

## Topics Covered
1. [Callbacks & Callback Hell](./01-callbacks-callback-hell.md)

## Key Takeaways
- Callback = function passed to another function, called "back" later
- Two types: synchronous (`.map`, `.forEach`) and asynchronous (setTimeout, fetch, I/O)
- Error-first pattern (Node convention): `(err, result) => {...}`
- Callback hell = pyramid of doom from nested async ops
- **Inversion of control** problem: trusting caller to invoke callback correctly
- Promises solve: flat chains, unified errors, guaranteed single resolution
- `promisify` converts callback APIs to promise APIs

## Implementation Patterns
- `promisify(fn)` — generic converter
- `runInSequence(tasks, cb)` — each task waits for previous
- `runInParallel(tasks, cb)` — all tasks fire concurrently (how Promise.all works)

## Practice Questions (Answer Later)
- 4 "convert this" and "predict output" questions
- 2 "build it" implementations
- 5 interview Q&As

## Common Pitfalls Covered
- Inconsistent sync/async callback (Zalgo pattern)
- Forgetting to handle errors
- Callback called multiple times
- Callback never called (hang)
- Lost stack traces across async boundaries

---

*Next: [Day 2 — Implement Promise from Scratch](../day-02/summary.md)*
