# Week 4, Day 6 — Revision + Mini Project

## Interview-Ready Definition

This day consolidates all Week 3-4 knowledge into a practical mini utility library. Building and publishing (even to GitHub) demonstrates you can ship production-quality code, not just solve interview puzzles.

## Mini Project: Build a Utility Library

Create a small library with these utilities (all implemented from scratch):

```
my-utils/
├── src/
│   ├── debounce.js
│   ├── throttle.js
│   ├── deepClone.js
│   ├── deepEqual.js
│   ├── EventEmitter.js
│   ├── curry.js
│   ├── flatten.js
│   ├── pipe.js
│   └── index.js          (barrel export)
├── tests/
│   └── (one test file per utility)
├── package.json
└── README.md
```

## Week 3-4 Master Checklist

### Implementations You Should Write From Memory

| Function | Can you write it in < 5 min? |
|----------|------------------------------|
| `debounce(fn, delay)` | ☐ |
| `throttle(fn, interval)` | ☐ |
| `curry(fn)` | ☐ |
| `deepClone(obj)` | ☐ |
| `deepEqual(a, b)` | ☐ |
| `EventEmitter` class | ☐ |
| `flatten(arr, depth)` | ☐ |
| `flattenObject(obj)` | ☐ |
| `pipe(...fns)` / `compose(...fns)` | ☐ |
| `myBind` / `myCall` / `myApply` | ☐ |

### Concepts You Should Explain Clearly

| Concept | Can you explain in 1 min? |
|---------|---------------------------|
| Event delegation + propagation | ☐ |
| IntersectionObserver use cases | ☐ |
| Web Workers (when and why) | ☐ |
| localStorage vs sessionStorage vs cookies vs IndexedDB | ☐ |
| Core Web Vitals (LCP, INP, CLS) | ☐ |
| Fetch API gotchas (doesn't reject on 404) | ☐ |
| AbortController for cancellation | ☐ |
| requestAnimationFrame vs setTimeout | ☐ |

## Phase 1 Track 3 — Complete Summary

### Week 1: Core JS
- Execution Context & Hoisting
- Closures
- `this` keyword (4 binding rules)
- Prototypes & Inheritance
- Event Loop (microtasks vs macrotasks)

### Week 2: Async
- Callbacks → Promises → async/await
- Promise implementation from scratch
- All 4 combinators from scratch
- Generators & iterators
- Retry with exponential backoff

### Week 3: Implementations
- debounce, throttle
- curry, partial
- deepClone, deepEqual
- EventEmitter
- flatten, pipe, compose
- bind, call, apply polyfills

### Week 4: Browser
- Event delegation & propagation
- IntersectionObserver & MutationObserver
- Web Workers, rAF, requestIdleCallback
- Storage (localStorage, cookies, IndexedDB)
- Fetch API, Performance API, Core Web Vitals

---

## 🎉 Phase 1 Track 3 COMPLETE!

You now have comprehensive notes covering every major JavaScript interview topic for a senior frontend role. The combination of:
- Deep conceptual understanding (Week 1)
- Async mastery with implementations (Week 2)
- "Build X from scratch" readiness (Week 3)
- Browser/DOM/Performance knowledge (Week 4)

...covers 90%+ of what's asked in JavaScript rounds at any company.
