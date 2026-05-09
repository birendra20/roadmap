# Week 1 Revision — Core JavaScript Cheat Sheet

## Interview-Ready Definitions (All 5 Topics)

### 1. Execution Context & Hoisting

Execution Context is the environment in which JavaScript code runs. Created in two phases: **Creation Phase** (declarations allocated — `var` as undefined, functions with body, `let`/`const` in TDZ) and **Execution Phase** (code runs line by line). The call stack manages contexts. Hoisting is the behavior resulting from the Creation Phase — declarations are available throughout their scope before the actual declaration line.

### 2. Closures

A closure is the combination of a function and its lexical environment — the scope where it was created. When a function is defined inside another function and later called elsewhere, it still has access to variables from the outer function. Closures work because JavaScript captures variable *references* (not values), and the garbage collector keeps those variables alive as long as the closure references them.

### 3. The `this` Keyword

`this` refers to the context in which a function is executed. Unlike languages like Java, JS's `this` is determined dynamically by HOW the function is called, not where it's defined. Four binding rules in priority order: `new` binding > explicit binding (call/apply/bind) > implicit binding (obj.method) > default binding (global/undefined). Arrow functions are exempt — they inherit `this` lexically from the enclosing scope.

### 4. Prototypes & Inheritance

Every JS object has an internal `[[Prototype]]` link (via `__proto__`) pointing to another object. Property lookup walks up the prototype chain: object → prototype → prototype's prototype → `null`. Only functions have a `prototype` property, which becomes the `__proto__` of instances created with `new`. ES6 `class` is syntactic sugar over this prototype system (with a few additions like non-enumerable methods and strict mode).

### 5. Event Loop, Microtasks & Macrotasks

JS is single-threaded. The event loop coordinates the call stack, Web APIs, and task queues. Algorithm: run sync code → drain ENTIRE microtask queue → run ONE macrotask → repeat. Microtasks (Promise.then, queueMicrotask) have higher priority than macrotasks (setTimeout, I/O). Even `setTimeout(cb, 0)` runs after all pending microtasks. `await` suspends a function and queues its continuation as a microtask.

---

## Master Cheat Sheet

### Hoisting Quick Reference

| Declaration | Hoisted | Before declaration gives |
|-------------|---------|-------------------------|
| `var` | ✅ | `undefined` |
| `let`/`const` | ✅ (in TDZ) | ReferenceError |
| Function declaration | ✅ (full body) | Works normally |
| Function expression | Variable only | TypeError (not a function) |
| Arrow function | Variable only | TypeError |
| Class | ✅ (in TDZ) | ReferenceError |

### `this` Binding Rules (Priority)

| # | Rule | Example | `this` is |
|---|------|---------|-----------|
| 1 | `new` binding | `new Foo()` | New object |
| 2 | Explicit | `fn.call(obj)`, `fn.apply(obj)`, `fn.bind(obj)` | `obj` |
| 3 | Implicit | `obj.method()` | `obj` |
| 4 | Default | `fn()` | Global / undefined (strict) |
| - | Arrow | `() => ...` | Lexical (outer scope) |

### Event Loop Priority

```
1. Synchronous code
2. Microtasks:
   - process.nextTick (Node only — highest)
   - Promise.then / .catch / .finally
   - queueMicrotask
   - MutationObserver
   - await continuations
3. Macrotasks:
   - setTimeout / setInterval
   - setImmediate (Node)
   - I/O callbacks (fetch, fs)
   - UI events (click, scroll)
   - MessageChannel
4. Render (browser only, between tasks)
```

### Key Prototype Terms

| Term | Who has it | What it is |
|------|-----------|-----------|
| `__proto__` | Every object | Points to prototype (legacy syntax) |
| `Object.getPrototypeOf(o)` | N/A | Modern way to read proto |
| `prototype` | Only functions | Template for `new` instances |
| `constructor` | Every prototype | Points back to its constructor function |

### Closures Quick Reference

| Use Case | Pattern |
|----------|---------|
| Data privacy | Return object whose methods access private vars |
| Factory functions | Return function that captures config |
| Once / memoize | Capture state flag / cache |
| Fix loop bug | Use `let` (block scope) or IIFE |
| Partial application | Capture preset args, return function for rest |

---

## Mixed Practice Questions (Test Everything)

> **Answer each question, then check answers at the bottom.**

---

### Question 1 (Hoisting + Closures)

```javascript
var x = 10;

function outer() {
  console.log(x);  // A
  var x = 20;
  
  function inner() {
    console.log(x);  // B
  }
  
  return inner;
}

const fn = outer();
fn();
```

**Your answers:**

- A: _____
- B: _____

---

### Question 2 (`this` + Arrow)

```javascript
const user = {
  name: 'Alice',
  regular: function() {
    return this.name;
  },
  arrow: () => this?.name
};

console.log(user.regular());
console.log(user.arrow());

const regularExtracted = user.regular;
console.log(regularExtracted());

const bound = user.regular.bind({ name: 'Bob' });
console.log(bound());
```

**Your answers (4 outputs):** _____

---

### Question 3 (Prototype + `instanceof`)

```javascript
class Animal {}
class Dog extends Animal {}

const rex = new Dog();

console.log(rex instanceof Dog);
console.log(rex instanceof Animal);
console.log(Dog.prototype instanceof Animal);
console.log(Dog.__proto__ === Animal);
console.log(Dog.prototype.__proto__ === Animal.prototype);
```

**Your answers (5 outputs):** _____

---

### Question 4 (Event Loop — Classic)

```javascript
console.log('A');

setTimeout(() => console.log('B'), 0);

Promise.resolve()
  .then(() => console.log('C'))
  .then(() => console.log('D'));

Promise.resolve().then(() => console.log('E'));

console.log('F');
```

**Your answer (output order):** _____

---

### Question 5 (async/await + Event Loop)

```javascript
async function fn() {
  console.log('1');
  await Promise.resolve();
  console.log('2');
  await Promise.resolve();
  console.log('3');
}

console.log('4');
fn();
console.log('5');
```

**Your answer (output order):** _____

---

### Question 6 (`this` + Closure — Tricky)

```javascript
const obj = {
  value: 100,
  getValue: function() {
    const inner = () => this.value;
    return inner();
  }
};

const extracted = obj.getValue;
console.log(obj.getValue());
console.log(extracted());
console.log(extracted.call({ value: 999 }));
```

**Your answers (3 outputs):** _____

---

### Question 7 (Build It)

Implement a function `curry` that converts any function with multiple parameters into a chain of unary functions. It should also work with partial application (multiple args at once).

```javascript
function curry(fn) {
  // Your implementation
}

// Tests
const add = (a, b, c) => a + b + c;
const curriedAdd = curry(add);

console.log(curriedAdd(1)(2)(3));       // 6
console.log(curriedAdd(1, 2)(3));        // 6
console.log(curriedAdd(1)(2, 3));        // 6
console.log(curriedAdd(1, 2, 3));        // 6
```

**Your implementation:**

```javascript

```

---

### Question 8 (Build It — Combines Closure + `this`)

Implement a class `Counter` where:
- Each instance has its own count (starting at 0)
- `increment()` method increases count
- `getCount()` returns current count
- Should work when passed as callback (without losing `this`)

```javascript
// Your implementation here
class Counter {
  // ...
}

// Test
const c = new Counter();
c.increment();
c.increment();
console.log(c.getCount());  // 2

// Should still work when extracted!
const inc = c.increment;
inc();
console.log(c.getCount());  // 3
```

---

### Question 9 (Hoisting + Event Loop)

```javascript
console.log(a);  // A
var a = 5;

setTimeout(() => console.log(b), 0);  // B
const b = 10;

Promise.resolve().then(() => console.log(c));  // C
let c = 15;
```

**Your answers:**

- A: _____
- B: _____
- C: _____

---

### Question 10 (Comprehensive — All Topics)

```javascript
class Parent {
  constructor(name) {
    this.name = name;
  }
  
  async greet() {
    console.log(`1: ${this.name}`);
    await new Promise(r => setTimeout(r, 0));
    console.log(`2: ${this.name}`);
  }
}

const p = new Parent('Alice');
const { greet } = p;

console.log('3: start');
p.greet();
greet.call({ name: 'Bob' });
setTimeout(() => console.log('4: timeout'), 0);
console.log('5: end');
```

**Your answer (output order):** _____

---

## Interview Q&A — Mixed Topics

### Q1: Walk me through what happens when I write `const obj = new Foo('test')`.

**Your answer:**

_____

---

### Q2: I have a button click handler that calls `this.doSomething()` but `this` is undefined. Why and how to fix?

**Your answer:**

_____

---

### Q3: Explain why this logs 3 three times: `for (var i = 0; i < 3; i++) setTimeout(() => console.log(i), 1000);`

**Your answer:**

_____

---

### Q4: Given this code, predict output and explain: `console.log(1); setTimeout(() => console.log(2)); Promise.resolve().then(() => console.log(3)); console.log(4);`

**Your answer:**

_____

---

### Q5: What's the difference between `Object.create(null)` and `{}`?

**Your answer:**

_____

---

## My Answers (Verify After You've Tried)

### Question 1 — Answer: `A: undefined, B: 20`

- **A:** `var x = 20` inside `outer` is hoisted to the top of `outer`'s function scope as `undefined`. The outer `x = 10` is shadowed.
- **B:** By the time `inner()` runs (after `fn()` is called), `outer`'s local `x` has been assigned `20`. `inner` closes over that local `x`.

### Question 2 — Answers

1. `user.regular()` → **'Alice'** (implicit binding)
2. `user.arrow()` → **undefined** (arrow: `this` is outer scope, no `name`)
3. `regularExtracted()` → **undefined** or **error** (default binding, `this` is undefined/global)
4. `bound()` → **'Bob'** (explicit binding via bind)

### Question 3 — Answers

1. `rex instanceof Dog` → **true**
2. `rex instanceof Animal` → **true** (Dog extends Animal)
3. `Dog.prototype instanceof Animal` → **true** (Dog.prototype is an instance of Animal through the chain)
4. `Dog.__proto__ === Animal` → **true** (child class's __proto__ is parent class — for static inheritance)
5. `Dog.prototype.__proto__ === Animal.prototype` → **true** (instance inheritance)

**Key insight:** `extends` sets up TWO inheritance chains:
- Instance chain: `Dog.prototype.__proto__ === Animal.prototype`
- Static chain: `Dog.__proto__ === Animal`

### Question 4 — Answer: `A, F, C, E, D, B`

```
Sync: A, F
Microtasks queued: [then1(C), then3(E)]

Drain microtasks:
- C logs. Queues then2(D) → [then3(E), then2(D)]
- E logs.
- D logs.

Pick macrotask: B
```

### Question 5 — Answer: `4, 1, 5, 2, 3`

```
Sync:
- "4" logs
- fn() called → "1" logs
- await pauses fn. Continuation (code after first await) queued as microtask.
- Main continues → "5" logs

Drain microtasks:
- fn resumes → "2" logs
- Hits second await → pauses again, continuation queued

Drain microtasks again:
- fn resumes → "3" logs
```

**Note:** This requires 2 microtask cycles because each `await` creates a new microtask for the next chunk.

### Question 6 — Answers

1. `obj.getValue()` → **100** (implicit binding → this = obj → inner arrow inherits this = obj)
2. `extracted()` → **undefined** or **TypeError** (default binding → this is undefined/global → this.value is undefined; if strict, can't access .value on undefined)
3. `extracted.call({ value: 999 })` → **999** (explicit binding → this = {value:999} → inner arrow inherits)

### Question 7 — `curry` Implementation

```javascript
function curry(fn) {
  return function curried(...args) {
    if (args.length >= fn.length) {
      return fn.apply(this, args);
    }
    return function(...moreArgs) {
      return curried.apply(this, [...args, ...moreArgs]);
    };
  };
}
```

**How it works:**
- `fn.length` = number of declared parameters
- If we have enough args, call fn
- Otherwise, return a new function that collects more args

### Question 8 — `Counter` Implementation

```javascript
class Counter {
  constructor() {
    this.count = 0;
    // Bind method so `this` is always this instance
    this.increment = this.increment.bind(this);
  }
  
  increment() {
    this.count++;
  }
  
  getCount() {
    return this.count;
  }
}

// Modern alternative: class field arrow function
class Counter {
  count = 0;
  
  increment = () => {
    this.count++;
  };
  
  getCount() {
    return this.count;
  }
}
```

**Why bind in constructor:** When `const inc = c.increment` extracts the method, it loses `this`. Binding in constructor ensures `this` is always the instance.

**Arrow class fields** are a cleaner modern alternative (no need for explicit bind).

### Question 9 — Answers

- **A: undefined** (var hoisted, not yet assigned)
- **B: 10** (const hoisted but in TDZ; however, setTimeout runs AFTER sync code, by which time `b` is defined)
- **C: 15** (same reasoning — Promise callback runs after sync, `c` is defined by then)

**Key insight:** `setTimeout` and `Promise.then` callbacks don't run immediately. They run AFTER all synchronous code completes. By then, all declarations have been initialized.

### Question 10 — Answer: `3: start, 1: Alice, 1: Bob, 5: end, 2: Alice, 2: Bob, 4: timeout`

```
Sync:
- "3: start"
- p.greet() called:
  - "1: Alice"
  - await → pauses, schedules setTimeout microtask (wait for promise resolve)
- greet.call({name:'Bob'}) called:
  - "1: Bob"
  - await → pauses, schedules setTimeout microtask
- setTimeout "4: timeout" queued to macrotask
- "5: end"

Both greet() calls are waiting on their setTimeout(0) promises.
Those setTimeouts are macrotasks. They resolve their promises after sync code.

Order of macrotasks:
- setTimeout from first greet (oldest, queued first)
- setTimeout from second greet
- setTimeout "4: timeout"

Macrotask 1: promise1 resolves → async1 resume queued as microtask
Drain microtasks: "2: Alice"
Macrotask 2: promise2 resolves → async2 resume queued as microtask
Drain microtasks: "2: Bob"
Macrotask 3: "4: timeout"
```

---

## Interview Q&A — My Model Answers

### Q1: What happens with `new Foo('test')`?

**Ideal Answer:**

"Four things happen:
1. A brand new empty object is created
2. The new object's `[[Prototype]]` is set to `Foo.prototype` (so `obj.__proto__ === Foo.prototype`)
3. `Foo` is called with `this` bound to the new object, and `'test'` as the argument — any property assignments to `this` inside `Foo` become properties on the new object
4. The new object is returned automatically — unless `Foo` explicitly returns another object, in which case that's returned instead

This is how `new` sets up both property initialization (via the constructor body) and inheritance (via the prototype link)."

### Q2: `this` is undefined in click handler — why and how to fix?

**Ideal Answer:**

"When you pass `this.doSomething` as an event listener like `button.addEventListener('click', this.doSomething)`, the method is EXTRACTED from the object. At the time of invocation, it's called as a plain function by the event system, so `this` becomes undefined in strict mode (which class bodies are by default).

Three fixes:
1. **Bind in constructor:** `this.doSomething = this.doSomething.bind(this)` — explicit but verbose
2. **Arrow wrapper:** `addEventListener('click', () => this.doSomething())` — lexical this preserved
3. **Class field arrow:** `doSomething = () => {...}` — modern, clean, auto-bound on construction

In React class components, pattern 3 became the standard because it avoids repetitive binding in constructors."

### Q3: Why does `for (var i...)` setTimeout log 3 three times?

**Ideal Answer:**

"Three reasons working together:

1. **`var` is function-scoped**, not block-scoped. There's only ONE `i` variable shared by all three iterations.

2. **Closures capture references, not values.** All three setTimeout callbacks capture the SAME `i` reference.

3. **setTimeout is async.** The callbacks don't run until after the synchronous loop completes. By then, `i` has incremented to 3.

So when the callbacks finally fire, they all read the current value of `i`, which is 3.

**Fix:** Use `let` instead of `var`. `let` is block-scoped, so each iteration creates a NEW binding of `i`. Each callback captures its OWN `i` at its point of creation. Output: 0, 1, 2."

### Q4: Predict and explain `1, timeout, promise, 4`

**Ideal Answer:**

"The output is `1, 4, 3, 2` — NOT in source order.

Here's why:
1. `console.log(1)` — synchronous, runs immediately
2. `setTimeout(() => console.log(2))` — schedules a MACROTASK
3. `Promise.resolve().then(() => console.log(3))` — schedules a MICROTASK
4. `console.log(4)` — synchronous

After sync code finishes, the event loop drains the microtask queue FIRST (so 3 runs), then picks a macrotask (so 2 runs).

The key insight is that even with `setTimeout(..., 0)`, macrotasks wait for all microtasks to complete. Promise callbacks are microtasks with higher priority than timer callbacks."

### Q5: `Object.create(null)` vs `{}`?

**Ideal Answer:**

"`{}` creates an object whose prototype chain goes `{} → Object.prototype → null`. This means it inherits all of Object.prototype's methods: `toString`, `hasOwnProperty`, `isPrototypeOf`, etc.

`Object.create(null)` creates a 'pure' object with NO prototype — its `__proto__` is directly `null`. It has no inherited methods at all.

This matters in a few scenarios:
1. **Dictionaries / hashmaps** — using `{}` as a map is risky because user input like `__proto__` or `toString` can clash with inherited properties. `Object.create(null)` prevents this.
2. **Security** — no inherited methods means no prototype pollution attacks.
3. **Cleaner for...in** — no inherited enumerable properties.

The tradeoff: you lose `.hasOwnProperty()` and other conveniences, so you'd use `Object.hasOwn(obj, key)` instead."

---

## Week 1 Completion Checklist

- [ ] Can explain all 5 concepts in 2-3 paragraphs each (interview-ready definitions)
- [ ] Can predict output of 10+ event loop questions correctly
- [ ] Can write `bind`, `call`, `apply`, `Object.create`, `instanceof`, `curry`, `memoize`, `once` polyfills
- [ ] Can spot and fix the `for (var i) setTimeout` bug 3 different ways
- [ ] Understand why `async` function body runs sync until first `await`
- [ ] Can explain why `Promise.resolve().then()` fires before `setTimeout(0)`
- [ ] Know the difference between `__proto__` and `prototype`

---

*Previous: [Day 5 — Event Loop](../day-05/summary.md)*
*Next: [Week 2 Day 1 — Callbacks & Callback Hell](../../week-2/day-01/summary.md)*
