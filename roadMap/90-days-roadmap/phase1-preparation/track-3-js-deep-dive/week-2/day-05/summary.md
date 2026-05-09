# Week 2, Day 5 — Generators & Iterators

## Topics Covered
1. [Generators & Iterators](./01-generators-iterators.md)

## Key Takeaways
- **Iterator Protocol:** `next()` → `{ value, done }`
- **Iterable:** has `[Symbol.iterator]()` → works with for...of, spread, destructuring
- **Generator:** `function*` + `yield` — pauses and resumes
- Calling generator function returns Generator object (doesn't run body)
- `yield` sends value OUT; `next(value)` sends value IN
- `yield*` delegates to another iterable
- Generators are both iterators AND iterables
- async/await was polyfilled with generators + promises (runner pattern)
- Redux Saga = generator runner processing yielded effects

## Practical Patterns
- Infinite sequences (naturals, fibonacci)
- Lazy evaluation (process only what's needed)
- `range(start, end, step)` generator
- `take(iterable, n)` utility
- Custom iterables via `[Symbol.iterator]`
- Async runner (foundation of async/await)

## Practice Questions (Answer Later)
- 1 "predict the output" (passing values into generator)
- 5 "build it" implementations (range, fibonacci, custom iterable, take, async runner)
- 4 interview Q&As

---

*Previous: [Day 4 — Promise Combinators](../day-04/summary.md)*
*Next: [Day 6 — Retry with Exponential Backoff](../day-06/summary.md)*
