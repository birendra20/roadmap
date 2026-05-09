# Event Loop, Microtasks & Macrotasks

## Interview-Ready Definition

JavaScript is **single-threaded** — it has ONE call stack and can only do one thing at a time. The **Event Loop** is the mechanism that lets JavaScript handle asynchronous operations (like timers, network requests, and user events) without blocking, even though it's single-threaded.

The event loop coordinates between three parts:
1. **Call Stack** — where synchronous code runs
2. **Web APIs / Browser** — handles async work (timers, fetch, DOM events) outside the JS engine
3. **Task Queues** — the **Microtask Queue** (for Promises, `queueMicrotask`, MutationObserver) and the **Macrotask Queue** (for setTimeout, setInterval, I/O, UI events)

The event loop's job: when the call stack is empty, it first drains the entire microtask queue, then picks ONE macrotask and executes it, then drains microtasks again, and so on. **Microtasks have higher priority than macrotasks** — every microtask must complete before the next macrotask runs. This is why `Promise.resolve().then()` fires before `setTimeout(..., 0)` even though both are "async."

Understanding this order is essential because it determines the exact sequence in which async code executes.

---

## Why This Matters

Event loop questions are asked in EVERY senior JS interview. "What's the output order?" questions with `setTimeout`, `Promise`, and `async/await` are designed to test if you truly understand how JS executes async code — or if you just guess.

---

## The Big Picture

```
┌──────────────────────────────────────────────────────────────┐
│                    JavaScript Runtime                          │
│                                                                │
│   ┌──────────────┐       ┌─────────────────┐                 │
│   │              │       │                 │                  │
│   │  Call Stack  │       │   Heap (memory) │                  │
│   │              │       │                 │                  │
│   └──────────────┘       └─────────────────┘                  │
└──────────────────────────────────────────────────────────────┘
              ↑
              │ (event loop pushes callbacks to stack when stack is empty)
              │
┌─────────────┴────────────────────────────────────────────────┐
│                      Event Loop                                │
│    Priority: Drain Microtasks → Execute 1 Macrotask → Repeat  │
└───────────────────────────────────────────────────────────────┘
              ↑
              │ (callbacks queued here when async work completes)
              │
┌─────────────┴─────────────┬──────────────────────────────────┐
│  Microtask Queue (HIGH)    │  Macrotask Queue (LOW)           │
│                            │                                   │
│  - Promise.then / catch    │  - setTimeout                    │
│  - queueMicrotask          │  - setInterval                   │
│  - MutationObserver        │  - setImmediate (Node)           │
│  - process.nextTick (Node) │  - I/O (fetch, fs)               │
│                            │  - UI events (click, scroll)     │
│                            │  - requestAnimationFrame*        │
└────────────────────────────┴──────────────────────────────────┘
              ↑
              │ (browser/Node APIs add callbacks when work completes)
              │
┌─────────────┴────────────────────────────────────────────────┐
│         Web APIs / Browser / Node C++ APIs                    │
│         (Timers, Network, DOM, etc. — outside JS)             │
└───────────────────────────────────────────────────────────────┘
```

*Note: requestAnimationFrame has its own queue but runs at a specific time in the render cycle (treated similar to macrotasks for most interview purposes).

---

## The Three Components

### 1. Call Stack

Where synchronous code executes. Functions are pushed on when called, popped off when they return. If the stack isn't empty, async callbacks wait.

```javascript
function a() { b(); }
function b() { c(); }
function c() { console.log('hi'); }

a();
// Stack: [a]
// Stack: [a, b]
// Stack: [a, b, c]
// c logs "hi", pops
// b pops, a pops
// Stack: []
```

### 2. Web APIs (Browser) / C++ APIs (Node)

These are NOT part of JavaScript — they're the runtime environment. When you call `setTimeout`, `fetch`, or attach a DOM event listener, the work happens HERE, not in JS.

When the async work completes (timer expires, response arrives), the callback is placed in the appropriate queue.

### 3. Task Queues

Two queues with different priorities:

**Microtask Queue (HIGH priority)**
- `Promise.then()`, `.catch()`, `.finally()`
- `queueMicrotask(callback)`
- `await` (implicitly — the code after await becomes a microtask)
- `MutationObserver` callbacks
- Node-only: `process.nextTick` (even higher priority than promises!)

**Macrotask Queue (LOW priority)** — also called "Task Queue"
- `setTimeout`, `setInterval`
- `setImmediate` (Node)
- I/O callbacks (file reads, network responses in Node)
- UI events (click, scroll, keypress)
- MessageChannel

---

## The Event Loop Algorithm

Here's the EXACT algorithm (memorize this):

```
while (true) {
  // 1. Run all synchronous code until stack is empty
  runSyncCode();
  
  // 2. Drain the ENTIRE microtask queue
  while (microtaskQueue.length > 0) {
    const microtask = microtaskQueue.shift();
    runMicrotask(microtask);
    // If this microtask adds more microtasks, they run in this loop too!
  }
  
  // 3. Take ONE macrotask (if any)
  if (macrotaskQueue.length > 0) {
    const macrotask = macrotaskQueue.shift();
    runMacrotask(macrotask);
  }
  
  // 4. (In browsers) Render if needed
  renderIfNeeded();
  
  // 5. Go back to step 2
}
```

**Critical rules:**
- Microtasks drain COMPLETELY before any macrotask runs
- New microtasks added during microtask draining → also run in same cycle
- Only ONE macrotask runs per cycle, then microtasks drain again
- Never interleave: can't run half microtasks, then macrotask, then rest of microtasks

---

## The Classic Example

```javascript
console.log('1 - sync start');

setTimeout(() => console.log('2 - macrotask'), 0);

Promise.resolve().then(() => console.log('3 - microtask'));

console.log('4 - sync end');
```

**Output: `1, 4, 3, 2`**

### Step-by-step:

```
1. "1 - sync start" logs (call stack)
2. setTimeout → schedules macrotask (not queued yet, timer runs in Web API)
3. Promise.resolve().then() → microtask queued immediately
4. "4 - sync end" logs (call stack)
5. Synchronous code done → call stack empty
6. Event loop: drain microtasks → "3 - microtask" logs
7. Event loop: pick macrotask → "2 - macrotask" logs
```

**Even though setTimeout was 0ms, the microtask runs first.**

---

## More Complex Example

```javascript
console.log('A');

setTimeout(() => console.log('B'), 0);

Promise.resolve().then(() => {
  console.log('C');
  Promise.resolve().then(() => console.log('D'));  // microtask INSIDE microtask
});

setTimeout(() => console.log('E'), 0);

Promise.resolve().then(() => console.log('F'));

console.log('G');
```

**Output: `A, G, C, F, D, B, E`**

### Step-by-step:

```
Sync phase:
- "A" logs
- setTimeout B scheduled → macrotask queue: [B]
- Promise.then C scheduled → microtask queue: [C]
- setTimeout E scheduled → macrotask queue: [B, E]
- Promise.then F scheduled → microtask queue: [C, F]
- "G" logs

Sync done. Stack empty. Event loop starts.

Drain microtasks:
- Run C → "C" logs. Inside C, another Promise.then D is scheduled.
- microtask queue: [F, D] (new microtasks added)
- Run F → "F" logs
- Run D → "D" logs
- Microtask queue empty.

Pick one macrotask:
- Run B → "B" logs.

Drain microtasks (empty, nothing to do).

Pick next macrotask:
- Run E → "E" logs.
```

**Key insight:** `D` is added during microtask draining, but since microtasks drain completely before any macrotask, D runs before B and E.

---

## async/await and the Event Loop

`async/await` is built on promises, so `await` involves microtasks.

```javascript
async function foo() {
  console.log('A');
  await Promise.resolve();       // pause here, queue rest as microtask
  console.log('B');
}

async function bar() {
  console.log('C');
  await Promise.resolve();
  console.log('D');
}

foo();
bar();
console.log('E');
```

**Output: `A, C, E, B, D`**

### Step-by-step:

```
- foo() starts: "A" logs
- await hits → foo suspended, "rest of foo" becomes microtask
- bar() starts: "C" logs
- await hits → bar suspended, "rest of bar" becomes microtask
- "E" logs (main script continues)

Sync done. Drain microtasks:
- "B" logs (resume foo)
- "D" logs (resume bar)
```

### Important: `await` vs `.then()`

```javascript
// These are roughly equivalent:

async function f() {
  const result = await someAsync();
  console.log(result);
}

// Similar to:
function f() {
  return someAsync().then(result => {
    console.log(result);
  });
}
```

The code AFTER `await` runs as a microtask after the awaited promise resolves.

---

## Node.js Specific Differences

Node has additional phases in its event loop:

1. **Timers** — expired setTimeout / setInterval callbacks
2. **Pending callbacks** — I/O callbacks deferred
3. **Idle, prepare** — internal
4. **Poll** — retrieve new I/O events
5. **Check** — setImmediate callbacks
6. **Close callbacks** — e.g., socket.on('close')

Between each phase, Node drains:
- `process.nextTick` queue (HIGHER priority than promises)
- Microtask queue (promises)

```javascript
// Node only
setImmediate(() => console.log('setImmediate'));
setTimeout(() => console.log('setTimeout'), 0);
Promise.resolve().then(() => console.log('promise'));
process.nextTick(() => console.log('nextTick'));

// Output: nextTick, promise, setTimeout (or setImmediate*), setImmediate (or setTimeout*)
// *Timer vs setImmediate order isn't guaranteed when called from main module
```

---

## Common Interview Traps

### Trap 1: Thinking setTimeout(0) Runs "Immediately"

```javascript
setTimeout(() => console.log('timeout'), 0);
console.log('sync');

// Output: "sync", then "timeout"
```

Even with 0ms, setTimeout is a macrotask and runs AFTER sync code.

### Trap 2: Multiple `.then()` Chains Interleaving

```javascript
Promise.resolve().then(() => console.log('A1')).then(() => console.log('A2'));
Promise.resolve().then(() => console.log('B1')).then(() => console.log('B2'));

// Output: A1, B1, A2, B2 (NOT A1, A2, B1, B2)
```

**Why:** Each `.then` is ONE microtask. When A1 runs, the next .then in A's chain is queued. But B1 was queued BEFORE that. Microtasks run in FIFO order.

Queue order over time:
```
[A1, B1]          ← initial
[B1, A2]          ← A1 ran, scheduled A2
[A2, B2]          ← B1 ran, scheduled B2
[B2]              ← A2 ran
[]                ← B2 ran
```

### Trap 3: Async Function Return vs Throw

```javascript
async function f() {
  return 1;  // or throw new Error();
}

f().then(v => console.log(v));
console.log('sync');

// Output: sync, 1
```

`async` functions ALWAYS return promises. `f()` returns a promise, `.then` queues a microtask. Sync "sync" runs first.

### Trap 4: The Microtask Explosion

```javascript
// This can starve macrotasks!
function scheduleForever() {
  Promise.resolve().then(scheduleForever);
}
scheduleForever();

setTimeout(() => console.log('never runs!'), 0);
```

Each microtask schedules another microtask. Since microtasks drain completely, the macrotask NEVER runs. The event loop is stuck.

---

## Practice Questions — Test Yourself

> **Answer each question first, then check "My Answers" section at the bottom.**

---

### Question 1 (Easy)

```javascript
console.log('1');
setTimeout(() => console.log('2'), 0);
Promise.resolve().then(() => console.log('3'));
console.log('4');
```

**Your answer (output order):** _____

---

### Question 2 (Medium)

```javascript
console.log('start');

setTimeout(() => {
  console.log('timeout 1');
  Promise.resolve().then(() => console.log('promise inside timeout'));
}, 0);

Promise.resolve().then(() => {
  console.log('promise 1');
  setTimeout(() => console.log('timeout inside promise'), 0);
});

setTimeout(() => console.log('timeout 2'), 0);

Promise.resolve().then(() => console.log('promise 2'));

console.log('end');
```

**Your answer (output order):** _____

---

### Question 3 (Hard — async/await)

```javascript
async function first() {
  console.log('1');
  await second();
  console.log('2');
}

async function second() {
  console.log('3');
}

first();
console.log('4');
```

**Your answer (output order):** _____

---

### Question 4 (Hard)

```javascript
console.log('A');

setTimeout(() => {
  console.log('B');
  Promise.resolve().then(() => console.log('C'));
}, 0);

Promise.resolve().then(() => {
  console.log('D');
  setTimeout(() => console.log('E'), 0);
});

setTimeout(() => {
  console.log('F');
}, 0);

console.log('G');
```

**Your answer (output order):** _____

---

### Question 5 (Tricky — chained promises)

```javascript
Promise.resolve()
  .then(() => console.log('1'))
  .then(() => console.log('2'));

Promise.resolve()
  .then(() => console.log('3'))
  .then(() => console.log('4'));

console.log('5');
```

**Your answer (output order):** _____

---

### Question 6 (Very Hard — interleaved async)

```javascript
async function async1() {
  console.log('async1 start');
  await async2();
  console.log('async1 end');
}

async function async2() {
  console.log('async2');
}

console.log('script start');

setTimeout(() => console.log('setTimeout'), 0);

async1();

new Promise(resolve => {
  console.log('promise1');
  resolve();
}).then(() => console.log('promise2'));

console.log('script end');
```

**Your answer (output order):** _____

---

### Question 7 — Explain

For Question 6, explain WHY `async1 end` appears where it does in the output.

**Your answer:** _____

---

## Interview Q&A (Write Your Own Answers)

### Q1: What is the event loop?

**Your answer:**

_____

---

### Q2: What's the difference between microtasks and macrotasks?

**Your answer:**

_____

---

### Q3: Why does `Promise.resolve().then(cb)` fire before `setTimeout(cb, 0)`?

**Your answer:**

_____

---

### Q4: How does `async/await` interact with the event loop?

**Your answer:**

_____

---

### Q5: Can an infinite microtask loop block the page?

**Your answer:**

_____

---

## My Answers (Verify After You've Tried)

### Question 1 — Answer: `1, 4, 3, 2`

```
Sync:
- "1" logs
- setTimeout scheduled (macrotask)
- Promise.then scheduled (microtask)
- "4" logs
Sync done.
Drain microtasks: "3" logs.
Pick macrotask: "2" logs.
```

### Question 2 — Answer: `start, end, promise 1, promise 2, timeout 1, promise inside timeout, timeout 2, timeout inside promise`

```
Sync phase:
- "start"
- setTimeout (timeout 1) queued → macro: [t1]
- Promise.then (promise 1) queued → micro: [p1]
- setTimeout (timeout 2) queued → macro: [t1, t2]
- Promise.then (promise 2) queued → micro: [p1, p2]
- "end"

Drain microtasks:
- "promise 1" logs. Schedules setTimeout (tIP) → macro: [t1, t2, tIP]
- "promise 2" logs.

Pick macrotask t1:
- "timeout 1" logs. Schedules Promise.then (pIT) → micro: [pIT]

Drain microtasks:
- "promise inside timeout" logs.

Pick macrotask t2:
- "timeout 2" logs.

(No microtasks.)

Pick macrotask tIP:
- "timeout inside promise" logs.
```

### Question 3 — Answer: `1, 3, 4, 2`

```
Sync:
- first() called
- "1" logs
- second() called (synchronously inside first before await)
- "3" logs (inside second, sync part)
- second() returns a resolved promise
- await suspends first → "rest of first" queued as microtask
- Back to main: "4" logs

Drain microtasks:
- Resume first → "2" logs
```

**Key insight:** Even though `second()` is async, its body up to the first `await` (or until it returns) runs synchronously. Only the code AFTER `await` becomes a microtask.

### Question 4 — Answer: `A, G, D, B, C, F, E`

```
Sync:
- "A"
- setTimeout B queued
- Promise.then D queued
- setTimeout F queued
- "G"

Drain microtasks:
- "D" logs. Schedules setTimeout E → macro: [B, F, E]

Pick macrotask B:
- "B" logs. Schedules Promise.then C → micro: [C]

Drain microtasks:
- "C" logs.

Pick macrotask F:
- "F" logs.

Pick macrotask E:
- "E" logs.
```

### Question 5 — Answer: `5, 1, 3, 2, 4`

```
Sync:
- Both Promise.resolve().then() queue their first .then as microtasks
- micro: [T1a, T1b]  (T1a = first chain's first .then, T1b = second chain's first .then)
- "5" logs

Drain microtasks:
- T1a runs → "1" logs, schedules T2a (second .then in first chain) → micro: [T1b, T2a]
- T1b runs → "3" logs, schedules T2b → micro: [T2a, T2b]
- T2a runs → "2" logs
- T2b runs → "4" logs
```

**Why interleaved (1, 3, 2, 4 not 1, 2, 3, 4):** Each `.then` is scheduled only after the previous one runs. When T1a runs, T2a is scheduled — but T1b was already in the queue before T2a. FIFO order.

### Question 6 — Answer:

```
script start
async1 start
async2
promise1
script end
async1 end
promise2
setTimeout
```

### Question 7 — Explanation

```
1. "script start" — sync
2. setTimeout queued → macro: [sT]
3. async1() called:
   - "async1 start" logs
   - async2() called synchronously
   - "async2" logs (async2's sync part)
   - async2 returns resolved promise
   - await pauses async1 → "async1 end" scheduled as microtask
4. new Promise runs EXECUTOR SYNCHRONOUSLY:
   - "promise1" logs
   - resolve() called → .then queued as microtask
5. "script end" logs

State: micro: [async1Resume, promise2], macro: [sT]

Drain microtasks:
- async1Resume runs → "async1 end"
- promise2 runs → "promise2"

Pick macrotask:
- "setTimeout"
```

**Why async1 end comes before promise2:** Both were queued as microtasks. The await's continuation was queued FIRST (during async1() call), before the `.then()` on the new Promise.

---

## Interview Q&A — My Model Answers

### Q1: What is the event loop?

**Ideal Answer:**

- JavaScript is single-threaded, meaning it has one call stack and can only execute one piece of code at a time
- The event loop is the mechanism that enables async operations without blocking this single thread
- It coordinates between the call stack, the browser's Web APIs (or Node's C++ APIs for things like timers and I/O), and two task queues: the **microtask queue** and the **macrotask queue**
- The event loop continuously checks: when the call stack is empty, it drains the entire microtask queue, then picks ONE macrotask, executes it, drains microtasks again, and so on
- This design ensures async callbacks don't run in the middle of synchronous code, and that high-priority tasks like promise callbacks run before lower-priority tasks like setTimeout callbacks

### Q2: Difference between microtasks and macrotasks?

**Ideal Answer:**

- They're both queues of async callbacks, but they have different priorities and different sources
- **Microtasks** include:
  - Promise callbacks (`.then`, `.catch`, `.finally`)
  - `queueMicrotask`
  - MutationObserver callbacks
  - In Node, `process.nextTick`
  - Used for short, high-priority work that should happen as soon as the current synchronous code finishes
- **Macrotasks** include:
  - setTimeout, setInterval
  - I/O callbacks
  - UI events
  - MessageChannel
  - Represent tasks that can wait — the user can afford a small delay before they run
- The critical difference is priority: the event loop drains the ENTIRE microtask queue before picking even ONE macrotask
- If a microtask schedules more microtasks, those run before any macrotask
- This is why `Promise.resolve().then(cb)` fires before `setTimeout(cb, 0)` — the Promise callback is a microtask, setTimeout is a macrotask

### Q3: Why does Promise fire before setTimeout(0)?

**Ideal Answer:**

- Because Promise callbacks are **microtasks** and setTimeout callbacks are **macrotasks**
- After the synchronous code finishes and the call stack is empty, the event loop always drains the microtask queue completely before picking any macrotask
- Even with a 0ms timeout, the setTimeout callback must wait for all pending microtasks to run
- This prioritization exists because promises are used for internal language mechanics (like async/await), and they need guaranteed timing — if you chain `.then().then()`, you don't want other tasks sneaking in between
- Macrotasks represent 'external' work (timers, I/O) that can tolerate some delay

### Q4: How does async/await interact with event loop?

**Ideal Answer:**

- async/await is syntactic sugar over promises
- When you call an async function, it starts executing synchronously until it hits an `await`
- At that point, the function pauses, and the rest of the function becomes a microtask that's queued when the awaited promise resolves
- So `await Promise.resolve()` doesn't actually block — it suspends the function, and JavaScript continues running other code
- When the call stack is empty and it's time to drain microtasks, the paused function resumes
- This means the code BEFORE the first await runs synchronously as part of the calling function, but everything AFTER await runs asynchronously as a microtask

### Q5: Can infinite microtasks block the page?

**Ideal Answer:**

- Yes, and this is a real problem
- Because microtasks are drained COMPLETELY before any macrotask runs, if a microtask keeps scheduling more microtasks, the event loop will never reach the macrotask queue
- This means:
  - setTimeout callbacks never run
  - UI events don't process
  - The page becomes unresponsive
  - Rendering is blocked
- This is called **microtask starvation**
- Example: `function f() { Promise.resolve().then(f); }` creates an infinite microtask loop that freezes the page
- To avoid this, if you have recursive async work, use `setTimeout(fn, 0)` to yield back to the macrotask queue instead of `.then(fn)` which stays in the microtask queue
- This allows the browser to process UI events and render between iterations

---

## Key Takeaways

- JS is single-threaded — one call stack, one thread
- Event loop = coordinator between stack, Web APIs, and queues
- Microtasks (Promise.then, queueMicrotask) > Macrotasks (setTimeout, I/O)
- Drain ALL microtasks → run ONE macrotask → drain microtasks → repeat
- `await` pauses function; code after await = microtask when promise resolves
- `setTimeout(cb, 0)` runs AFTER current microtasks (even if 0ms)
- Infinite microtask recursion can freeze the page
- Node has additional phases + `process.nextTick` (highest priority)

---

*Previous: [Day 4 — Prototypes & Inheritance](../day-04/summary.md)*
*Next: [Day 6 — Revision](../day-06/summary.md)*
