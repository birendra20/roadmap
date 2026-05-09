# Closures (Deep)

## Interview-Ready Definition

A closure is the combination of a **function** and its **lexical environment** (the scope it was created in). When a function is defined inside another function, the inner function "remembers" the variables from the outer function's scope — even after the outer function has returned.

In simpler words: **a closure lets a function access variables from the scope where it was created, even when executed somewhere else.**

Closures work because JavaScript captures variable *references* (not values) when a function is created. As long as the closure exists, its captured variables stay alive in memory — the garbage collector doesn't clean them up because they're still reachable.

---

## Why Closures Matter

Closures power many core patterns: data privacy (true private variables), function factories, partial application, the module pattern, and fixing the classic `setTimeout` loop bug. Understanding them is essential for senior interviews.

---

## The Simplest Example

```javascript
function outer() {
  let count = 0;
  
  function inner() {
    count++;
    console.log(count);
  }
  
  return inner;
}

const counter = outer();
counter();  // 1
counter();  // 2
counter();  // 3
```

**The magic:** By the time we call `counter()`, `outer()` has already finished. Its execution context should be popped from the call stack, and `count` should be gone. BUT — `count` still exists.

**Why?** Because `inner` holds a reference to `count`. JavaScript's garbage collector sees that `count` is still reachable (via `inner`), so it doesn't clean it up. `inner` + its access to `count` = a **closure**.

---

## The Mental Model: The "Backpack"

Think of every function in JavaScript as carrying an invisible backpack. When a function is created, it picks up references to all the variables it uses from its enclosing scopes and puts them in its backpack.

```javascript
function outer() {
  let count = 0;
  
  return function inner() {  // ← when this function is CREATED...
    count++;                  // ← ...it packs a reference to `count`
    console.log(count);
  };
}

const counter = outer();  // returns inner + its backpack
counter();  // inner runs, looks in its backpack for `count`
```

**Key insight:** It's not that JS "looks up" variables later. When the function is CREATED, it captures references. Those references persist even after the outer function exits.

---

## Practical Uses

### Use Case 1: Data Privacy (Encapsulation)

```javascript
function createBankAccount(initialBalance) {
  let balance = initialBalance;  // PRIVATE
  
  return {
    deposit(amount) {
      if (amount > 0) balance += amount;
      return balance;
    },
    withdraw(amount) {
      if (amount <= balance) balance -= amount;
      return balance;
    },
    getBalance() {
      return balance;
    }
  };
}

const account = createBankAccount(100);
account.deposit(50);        // 150
account.balance;             // undefined — can't access directly!
account.balance = 1000000;   // doesn't affect the REAL balance
account.getBalance();        // still 150
```

`balance` is completely hidden. Only the returned methods can interact with it. This is **true privacy** — not convention-based like `_balance`.

### Use Case 2: Function Factories

```javascript
function multiplyBy(factor) {
  return function(n) {
    return n * factor;
  };
}

const double = multiplyBy(2);
const triple = multiplyBy(3);

double(5);  // 10
triple(5);  // 15
```

Each returned function "remembers" its own `factor`.

### Use Case 3: Partial Application

```javascript
function partial(fn, ...preset) {
  return function(...later) {
    return fn(...preset, ...later);
  };
}

const add = (a, b) => a + b;
const add5 = partial(add, 5);
add5(3);   // 8
add5(10);  // 15
```

---

## The Classic `setTimeout` Loop Problem

### The Bug (Asked in Every JS Interview)

```javascript
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 1000);
}
// Output: 3, 3, 3 — NOT 0, 1, 2
```

**Why?** `var` is function-scoped (not block-scoped). All three callbacks share the SAME `i`. By the time callbacks fire, the loop has finished and `i` is 3.

### Three Fixes

**Fix 1: Use `let` (block-scoped)**

```javascript
for (let i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 1000);
}
// Output: 0, 1, 2 ✅
```
Each iteration creates a new binding of `i`. Each callback captures its OWN `i`.

**Fix 2: IIFE (Immediately Invoked Function Expression)**

```javascript
for (var i = 0; i < 3; i++) {
  (function(j) {
    setTimeout(() => console.log(j), 1000);
  })(i);
}
// Output: 0, 1, 2 ✅
```
The IIFE creates a new function scope each iteration.

**Fix 3: Extract function with parameter**

```javascript
function logAfterDelay(i) {
  setTimeout(() => console.log(i), 1000);
}

for (var i = 0; i < 3; i++) {
  logAfterDelay(i);
}
// Output: 0, 1, 2 ✅
```

---

## Practice Questions — Test Yourself

> **Answer each question first, then scroll to the "My Answer" section at the bottom to verify.**

---

### Question 1

```javascript
function createCounters() {
  const counters = [];
  for (var i = 0; i < 3; i++) {
    counters.push(() => i);
  }
  return counters;
}

const [a, b, c] = createCounters();
console.log(a(), b(), c());
```

**Your answer:** _____

**Your explanation:** _____

---

### Question 2

```javascript
function createAdder(x) {
  return function(y) {
    return function(z) {
      return x + y + z;
    };
  };
}

console.log(createAdder(1)(2)(3));
```

**Your answer:** _____

**Your explanation:** _____

---

### Question 3 (Tricky — tests hoisting + closures)

```javascript
function outer() {
  let x = 10;
  function inner() {
    console.log(x);
    let x = 20;
  }
  inner();
}

outer();
```

**Your answer:** _____

**Your explanation:** _____

---

### Question 4

```javascript
function createFunctions() {
  const fns = [];
  for (let i = 0; i < 3; i++) {
    fns.push(function() { return i; });
  }
  return fns;
}

const [f1, f2, f3] = createFunctions();
console.log(f1(), f2(), f3());
```

**Your answer:** _____

**Your explanation:** _____

---

### Question 5 — Build It

Implement a `once()` function that takes a function and returns a new function. The new function should only call the original function the FIRST time it's invoked. Subsequent calls should return the result of that first call.

```javascript
function once(fn) {
  // Your implementation
}

// Example usage:
const init = once(() => {
  console.log('Initializing...');
  return 'initialized';
});

console.log(init());  // 'Initializing...' then 'initialized'
console.log(init());  // 'initialized' (no log — already called)
console.log(init());  // 'initialized'
```

**Your implementation:**

```javascript
// Write your solution here
```

---

### Question 6 — Build It

Implement a `memoize()` function that caches the results of a pure function. If the same arguments are passed again, return the cached result instead of recomputing.

```javascript
function memoize(fn) {
  // Your implementation
}

// Example usage:
const slowSquare = (n) => {
  console.log(`Computing ${n}²...`);
  return n * n;
};

const fastSquare = memoize(slowSquare);
fastSquare(5);  // "Computing 5²..." → 25
fastSquare(5);  // 25 (cached, no log)
fastSquare(6);  // "Computing 6²..." → 36
fastSquare(5);  // 25 (still cached)
```

**Your implementation:**

```javascript
// Write your solution here
```

---

### Question 7 — Build It

Create a counter factory that returns a counter object with `increment`, `decrement`, `reset`, and `get` methods. The count should NOT be accessible from outside.

```javascript
function createCounter() {
  // Your implementation
}

// Example usage:
const counter = createCounter();
counter.increment();
counter.increment();
counter.increment();
counter.get();        // 3
counter.decrement();
counter.get();        // 2
counter.reset();
counter.get();        // 0
counter.count;         // undefined (private!)
```

**Your implementation:**

```javascript
// Write your solution here
```

---

## Interview Q&A (Write Your Own Answers)

### Q1: What is a closure?

**Your answer in your own words:**

_____

---

### Q2: How do closures work under the hood?

**Your answer:**

_____

---

### Q3: Give a real-world use case for closures.

**Your answer:**

_____

---

### Q4: What's the output of this and why?

```javascript
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 1000);
}
```

**Your answer:**

_____

**How would you fix it?**

_____

---

## My Answers (Verify After You've Tried)

### Question 1 — Answer: `3 3 3`

All three arrow functions share the same `i` (function-scoped `var`). By the time `a()`, `b()`, `c()` are called, the loop has finished and `i = 3`.

### Question 2 — Answer: `6`

`createAdder(1)` returns a function that remembers `x = 1`. Calling it with `2` returns another function remembering `x = 1, y = 2`. Calling with `3` returns `1 + 2 + 3 = 6`. Each level of nesting creates a closure.

### Question 3 — Answer: `ReferenceError: Cannot access 'x' before initialization`

The `inner` function has its own `let x = 20` declaration. Due to hoisting, `x` is in the TDZ at the top of `inner`. When `console.log(x)` runs, it tries to access the LOCAL `x` (which is in TDZ), not the outer `x`. This is the TDZ error — not undefined, not 10.

### Question 4 — Answer: `0 1 2`

`let` is block-scoped. Each iteration creates a NEW binding of `i`. Each function captures its own `i` at the moment it was created.

### Question 5 — `once()` Implementation

```javascript
function once(fn) {
  let called = false;
  let result;
  
  return function(...args) {
    if (!called) {
      called = true;
      result = fn.apply(this, args);
    }
    return result;
  };
}
```

**Key points:**
- `called` and `result` are captured in closure
- First call: set `called = true`, compute `result`
- Subsequent calls: skip fn, return cached result
- `fn.apply(this, args)` preserves the calling context

### Question 6 — `memoize()` Implementation

```javascript
function memoize(fn) {
  const cache = new Map();
  
  return function(...args) {
    const key = JSON.stringify(args);
    
    if (cache.has(key)) {
      return cache.get(key);
    }
    
    const result = fn.apply(this, args);
    cache.set(key, result);
    return result;
  };
}
```

**Key points:**
- `cache` is captured in closure (private, persists across calls)
- `JSON.stringify(args)` creates a unique key for each argument combination
- Return cached if exists, otherwise compute + cache
- Use `Map` over plain object for better performance and type safety

**Caveats:** `JSON.stringify` doesn't work for functions, circular references, or DOM elements as args. Production versions often use more sophisticated key generation.

### Question 7 — Counter Implementation

```javascript
function createCounter() {
  let count = 0;  // private — closed over
  
  return {
    increment() { count++; },
    decrement() { count--; },
    reset() { count = 0; },
    get() { return count; }
  };
}
```

**Why this works:** `count` is a local variable inside `createCounter`. The returned methods close over it. No one outside can access or modify `count` except through the exposed methods. This is true encapsulation.

---

## Interview Q&A — My Model Answers

### Q1: What is a closure?

**Ideal Answer:**

- A closure is a function bundled with references to its surrounding (lexical) scope
- When you define a function inside another function and return it, that inner function maintains access to the outer function's variables — even after the outer function has finished executing
- This is because JavaScript closures capture variable **REFERENCES**, not values
- The garbage collector keeps those variables alive as long as the closure holds a reference to them

### Q2: How do closures work under the hood?

**Ideal Answer:**

- When a function is created, it captures references to variables in its enclosing scopes — think of it as carrying an invisible backpack of references
- These references point to the actual variables in memory
- When the outer function returns, its execution context is popped from the call stack, but the variables it contained aren't garbage collected because the returned inner function still references them
- The JS engine's garbage collector only cleans up memory that's completely unreachable
- As long as the closure exists, its captured variables are reachable

### Q3: Real-world use cases for closures?

**Ideal Answer:**

- Four main uses come up in practice:
  - **Data privacy** — variables inside a function are completely hidden from outside access. This is how you create truly private state before ES2022's `#private` fields
  - **Function factories** — generating specialized versions of functions, like creating multiple event handlers that each have their own configuration captured
  - **Partial application and currying** — pre-filling arguments to create specialized functions from generic ones
  - **Module pattern** — exposing a public API while keeping implementation details private. This was the standard pattern before ES6 modules

### Q4: The setTimeout loop problem

**Ideal Answer:**

- The output is `3 3 3` because `var` is function-scoped, so all three setTimeout callbacks share the SAME `i`
- By the time the callbacks fire (after the synchronous loop completes), `i` has already incremented to 3
- The cleanest fix is to use `let` instead of `var` — `let` is block-scoped, so each iteration creates a new binding of `i` that each callback captures independently
- Historically, before ES6, developers used IIFEs to create new function scopes for each iteration: wrapping the loop body in `(function(j) { ... })(i)` to capture `i` as a new variable `j`
- With modern JS, just using `let` is the idiomatic solution

---

## Key Takeaways

- Closure = function + its lexical environment (captured references)
- Functions carry a "backpack" of variable references when created
- Variables captured by closures are NOT garbage collected
- Enable: privacy, factories, partial application, module pattern
- `var` in loops → all iterations share same binding (common bug)
- `let` in loops → new binding per iteration (fix)

---

*Previous: [Day 1 — Execution Context & Hoisting](../day-01/summary.md)*
*Next: [Day 3 — `this` Keyword](../day-03/summary.md)*
