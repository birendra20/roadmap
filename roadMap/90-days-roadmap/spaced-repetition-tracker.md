# Spaced Repetition Tracker

## How to Use This Sheet

1. When you LEARN a topic → fill the "Learned" date
2. Revision schedule auto-calculates from learn date:
   - **R1 (Day 3):** Quick recall — explain in your own words without notes
   - **R2 (Day 7):** Revise — re-read notes, answer 2-3 practice questions
   - **R3 (Day 14):** Quick check — can you still explain clearly?
   - **R4 (Day 30):** Interview-ready — explain to someone (or record yourself)
3. Mark ✅ when done, ❌ if you struggled (re-learn and restart cycle)
4. **Confidence:** Rate 1-5 after each revision (5 = can explain in sleep)

## Status Legend
- ⬜ Not yet due
- 🟡 Due today/overdue
- ✅ Done
- ❌ Struggled (needs re-learn)
- 🔥 Mastered (confidence 5/5 on R4)

---

## TIER 1: CRITICAL (Asked in 90%+ of interviews)

These topics have dependencies — learn in this order.

### JavaScript Core (Foundation → Advanced)

| # | Topic | Keywords | Learned | R1 (Day 3) | R2 (Day 7) | R3 (Day 14) | R4 (Day 30) | Confidence |
|---|-------|----------|---------|-----------|-----------|------------|------------|------------|
| 1 | Execution Context & Hoisting | call stack, creation phase, execution phase, var/let/const, TDZ | May 6 | May 9 | May 13 | May 20 | Jun 5 | /5 |
| 2 | Closures | lexical scope, backpack, data privacy, factory, stale closure | | | | | | /5 |
| 3 | `this` Keyword | 4 binding rules, arrow lexical, call/apply/bind, lost this | | | | | | /5 |
| 4 | Event Loop | single-threaded, microtask, macrotask, Promise vs setTimeout, drain | | | | | | /5 |
| 5 | Prototypes & Inheritance | __proto__, prototype, chain, new, class sugar, instanceof | | | | | | /5 |
| 6 | Promises (Implement) | 3 states, then chaining, microtask, resolve/reject once | | | | | | /5 |
| 7 | async/await | sugar over promises, sequential vs parallel, forEach trap | | | | | | /5 |
| 8 | Promise Combinators | all, allSettled, race, any, empty array behavior | | | | | | /5 |

### React Core (Foundation → Advanced)

| # | Topic | Keywords | Learned | R1 (Day 3) | R2 (Day 7) | R3 (Day 14) | R4 (Day 30) | Confidence |
|---|-------|----------|---------|-----------|-----------|------------|------------|------------|
| 9 | Virtual DOM & Reconciliation | lightweight JS tree, O(n) diff, 3 rules, keys | | | | | | /5 |
| 10 | Fiber Architecture | interruptible, render phase, commit phase, work loop, lanes | | | | | | /5 |
| 11 | useState & Batching | linked list, closure trap, functional update, React 18 auto-batch | | | | | | /5 |
| 12 | useEffect | synchronization, after paint, deps array, cleanup, stale closure | | | | | | /5 |
| 13 | useRef vs useState | mutable box, no re-render, DOM access, usePrevious | | | | | | /5 |
| 14 | useMemo & useCallback | expensive computation, React.memo child, stable deps, anti-patterns | | | | | | /5 |
| 15 | Context Performance | no selectors, all consumers re-render, split, memoize value | | | | | | /5 |
| 16 | Custom Hooks | useDebounce, useFetch, useLocalStorage, useOnClickOutside | | | | | | /5 |

---

## TIER 2: HIGH PRIORITY (Asked in 70%+ of interviews)

| # | Topic | Keywords | Learned | R1 (Day 3) | R2 (Day 7) | R3 (Day 14) | R4 (Day 30) | Confidence |
|---|-------|----------|---------|-----------|-----------|------------|------------|------------|
| 17 | Debounce & Throttle | clearTimeout, Date.now, leading/trailing, cancel | | | | | | /5 |
| 18 | Compound Components | Context + Provider, dot notation, Tabs/Accordion/Dropdown | | | | | | /5 |
| 19 | Render Props vs HOC vs Hooks | evolution, wrapper hell, prop collision, flat composition | | | | | | /5 |
| 20 | React.lazy + Suspense + Error Boundaries | code splitting, fallback, class component, chunk failure | | | | | | /5 |
| 21 | Controlled vs Uncontrolled + Forms | state drives input, ref reads DOM, RHF vs Formik | | | | | | /5 |
| 22 | Redux Internals | createStore, dispatch, subscribe, combineReducers, middleware | | | | | | /5 |
| 23 | State Management Comparison | Context vs Redux vs Zustand vs Jotai, selectors, when to use | | | | | | /5 |
| 24 | React Performance | Profiler, unnecessary re-renders, React.memo, virtualization | | | | | | /5 |
| 25 | Testing (RTL) | getByRole, userEvent, waitFor, MSW, test behavior not implementation | | | | | | /5 |
| 26 | Accessibility | ARIA roles/states, keyboard nav, focus trap, color contrast | | | | | | /5 |

---

## TIER 3: IMPORTANT (Asked in 50%+ of interviews)

| # | Topic | Keywords | Learned | R1 (Day 3) | R2 (Day 7) | R3 (Day 14) | R4 (Day 30) | Confidence |
|---|-------|----------|---------|-----------|-----------|------------|------------|------------|
| 27 | Currying & Partial Application | fn.length, recursive return, infinite sum | | | | | | /5 |
| 28 | Deep Clone & Deep Equal | WeakMap circular, Date/Map/Set, structuredClone | | | | | | /5 |
| 29 | Event Emitter (Pub/Sub) | on, off, emit, once, Flipkart/Razorpay favorite | | | | | | /5 |
| 30 | bind/call/apply Polyfills | Symbol trick, temporary method, apply for bind | | | | | | /5 |
| 31 | Event Delegation & Propagation | bubbling, capturing, stopPropagation, closest() | | | | | | /5 |
| 32 | Generators & Iterators | function*, yield, next(value), Symbol.iterator, Redux Saga | | | | | | /5 |
| 33 | Flatten / Pipe / Compose | reduce, reduceRight, object flatten with prefix | | | | | | /5 |
| 34 | Server Components | RSC vs Client, "use client", hydration, streaming SSR | | | | | | /5 |
| 35 | Bundle Optimization | tree shaking, code splitting, lazy load, webpack-bundle-analyzer | | | | | | /5 |

---

## TIER 4: GOOD TO KNOW (Asked in 30%+ of interviews)

| # | Topic | Keywords | Learned | R1 (Day 3) | R2 (Day 7) | R3 (Day 14) | R4 (Day 30) | Confidence |
|---|-------|----------|---------|-----------|-----------|------------|------------|------------|
| 36 | Web Workers | separate thread, postMessage, no DOM, heavy computation | | | | | | /5 |
| 37 | IntersectionObserver | lazy load, infinite scroll, rootMargin, threshold | | | | | | /5 |
| 38 | Storage (localStorage/cookies/IndexedDB) | capacity, persistence, httpOnly, SameSite | | | | | | /5 |
| 39 | Core Web Vitals | LCP < 2.5s, INP < 200ms, CLS < 0.1, how to improve | | | | | | /5 |
| 40 | Fetch API & AbortController | doesn't reject on 404, signal, timeout, retry | | | | | | /5 |
| 41 | Thunk & Saga | middleware, async actions, takeLatest, generators | | | | | | /5 |
| 42 | Component Architecture | feature-based, atomic design, colocation, barrel exports | | | | | | /5 |

---

## SYSTEM DESIGN (Separate Track)

| # | Problem | Keywords | Learned | R1 | R2 | R3 | R4 | Confidence |
|---|---------|----------|---------|----|----|----|----|------------|
| S1 | RADIO+ Framework | requirements, architecture, data model, interface, optimizations, deep dive | | | | | | /5 |
| S2 | Real-Time Chat | WebSocket, optimistic updates, virtualization, reconnection, delivery status | | | | | | /5 |
| S3 | Low-Code Builder | JSON tree, plugin registry, command pattern, undo/redo, schema-driven UI | | | | | | /5 |
| S4 | Real-Time Dashboard | widget self-containment, query batching, hybrid refresh, canvas vs SVG | | | | | | /5 |
| S5 | Autocomplete | debounce, AbortController, cache, keyboard nav, ARIA combobox | | | | | | /5 |
| S6 | Collaborative Editor | CRDT/OT, cursor broadcasting, offline merge, document model | | | | | | /5 |
| S7 | Notification System | WebSocket push, toast stack, read/unread, preferences | | | | | | /5 |

---

## IMPLEMENTATIONS (Can You Write From Memory?)

| # | Function | Lines | Last Practiced | Can Write in 5 min? |
|---|----------|-------|---------------|---------------------|
| I1 | `debounce(fn, delay)` | ~5 | | ☐ |
| I2 | `throttle(fn, interval)` | ~8 | | ☐ |
| I3 | `curry(fn)` | ~8 | | ☐ |
| I4 | `deepClone(obj)` | ~25 | | ☐ |
| I5 | `EventEmitter` class | ~30 | | ☐ |
| I6 | `MyPromise` class | ~50 | | ☐ |
| I7 | `Promise.all` | ~15 | | ☐ |
| I8 | `Promise.race` | ~5 | | ☐ |
| I9 | `myBind` polyfill | ~5 | | ☐ |
| I10 | `myCall` polyfill | ~6 | | ☐ |
| I11 | `flatten(arr, depth)` | ~8 | | ☐ |
| I12 | `pipe(...fns)` | ~3 | | ☐ |
| I13 | `retryAsync(fn, retries)` | ~10 | | ☐ |
| I14 | `promisify(fn)` | ~8 | | ☐ |

---

## How to Use This With Me

When you study, tell me:
- **"Learned topic #5"** → I'll note the date and remind you of revision schedule
- **"Revise topic #3"** → I'll quiz you with 2-3 questions, verify your answers
- **"Struggled with #7"** → I'll re-explain and reset the cycle
- **"Quick test me on Tier 1"** → I'll rapid-fire questions across all Tier 1 topics

---

## Tips for Effective Spaced Repetition

1. **Don't skip revisions** — the whole point is catching forgetting BEFORE it happens
2. **Active recall > passive reading** — try to explain WITHOUT looking at notes first
3. **If you struggle on R1** — re-learn immediately, don't wait for R2
4. **Keywords are your trigger** — glance at keywords, try to reconstruct the full explanation
5. **Record yourself** — 1-min explanation per topic, listen back for clarity
6. **Teach someone** — explaining to another person is the ultimate test
7. **Focus on Tier 1 first** — these are your foundation; everything else builds on them
