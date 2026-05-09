# Generators & Iterators

## Interview-Ready Definition

**Iterators** are objects that implement the **Iterator Protocol** — they have a `next()` method that returns `{ value, done }`. Any object with a `[Symbol.iterator]()` method that returns an iterator is **iterable** — it can be used with `for...of`, spread `...`, destructuring, and `Array.from()`. Arrays, strings, Maps, and Sets are all built-in iterables.

**Generators** are special functions (declared with `function*`) that can **pause and resume** execution. When called, they return a Generator object (which is both an iterator AND an iterable). The `yield` keyword pauses the function and returns a value. Calling `next()` resumes from where it paused. This makes generators perfect for: lazy evaluation (compute values on demand), infinite sequences, custom iteration, and controlling async flow (which is how Redux Saga works and how async/await was originally polyfilled).

The key insight: a regular function runs to completion. A generator function can run partially, yield a value, wait, then continue from exactly where it left off — maintaining all local variables and state between pauses.

---

## Why This Matters

- **Redux Saga** is built entirely on generators (takeEvery, takeLatest, put, call)
- **async/await** was originally polyfilled using generators + promises
- **Custom iterables** are asked in interviews (build a range, fibonacci, etc.)
- Shows deep JS knowledge beyond everyday React patterns

---

## Part 1: The Iterator Protocol

### What Makes Something Iterable?

An object is iterable if it has a `[Symbol.iterator]()` method that returns an iterator.

An iterator is an object with a `next()` method that returns `{ value, done }`.

```javascript
// Manual iterator (the hard way)
const myIterable = {
  [Symbol.iterator]() {
    let i = 0;
    return {
      next() {
        if (i < 3) {
          return { value: i++, done: false };
        }
        return { value: undefined, done: true };
      }
    };
  }
};

for (const val of myIterable) {
  console.log(val);  // 0, 1, 2
}

console.log([...myIterable]);  // [0, 1, 2]
```

### Built-in Iterables

```javascript
// Arrays
for (const item of [1, 2, 3]) { /* ... */ }

// Strings
for (const char of 'hello') { /* ... */ }

// Maps
for (const [key, val] of new Map([['a', 1]])) { /* ... */ }

// Sets
for (const item of new Set([1, 2, 3])) { /* ... */ }
```

### What Uses Iterables?

| Syntax | Uses iterator protocol |
|--------|----------------------|
| `for...of` | ✅ |
| `[...spread]` | ✅ |
| `const [a, b] = iterable` | ✅ (destructuring) |
| `Array.from(iterable)` | ✅ |
| `new Map(iterable)` | ✅ |
| `new Set(iterable)` | ✅ |
| `Promise.all(iterable)` | ✅ |
| `yield*` | ✅ |

---

## Part 2: Generator Functions

### Basic Syntax

```javascript
function* myGenerator() {
  yield 1;
  yield 2;
  yield 3;
}

const gen = myGenerator();  // Returns a Generator object (doesn't run the body!)

console.log(gen.next());  // { value: 1, done: false }
console.log(gen.next());  // { value: 2, done: false }
console.log(gen.next());  // { value: 3, done: false }
console.log(gen.next());  // { value: undefined, done: true }
```

**Key insight:** Calling `myGenerator()` does NOT execute the function body. It returns a generator object. The body only runs when you call `.next()`.

### How Generators Pause and Resume

```javascript
function* demo() {
  console.log('A');
  yield 1;           // pause here, return 1
  console.log('B');
  yield 2;           // pause here, return 2
  console.log('C');
  return 3;          // done, return 3
}

const g = demo();
g.next();  // logs "A", returns { value: 1, done: false }
g.next();  // logs "B", returns { value: 2, done: false }
g.next();  // logs "C", returns { value: 3, done: true }
g.next();  // returns { value: undefined, done: true }
```

### Passing Values INTO a Generator

`next(value)` sends a value BACK into the generator — it becomes the result of the `yield` expression.

```javascript
function* conversation() {
  const name = yield 'What is your name?';
  const age = yield `Hello ${name}! How old are you?`;
  return `${name} is ${age} years old`;
}

const gen = conversation();
console.log(gen.next());           // { value: "What is your name?", done: false }
console.log(gen.next('Birendra')); // { value: "Hello Birendra! How old are you?", done: false }
console.log(gen.next(28));         // { value: "Birendra is 28 years old", done: true }
```

**How it works:**
1. First `next()` — runs until first `yield`, returns the yielded value
2. `next('Birendra')` — resumes, `'Birendra'` becomes the value of `yield 'What is your name?'`
3. `next(28)` — resumes, `28` becomes the value of the second yield

**Note:** The first `next()` call can't pass a value (there's no yield to receive it yet).

### Generator Error Handling

```javascript
function* gen() {
  try {
    const val = yield 'waiting';
    console.log('Got:', val);
  } catch (err) {
    console.log('Error:', err.message);
  }
}

const g = gen();
g.next();                          // { value: 'waiting', done: false }
g.throw(new Error('something'));   // "Error: something"
```

`gen.throw(err)` resumes the generator but throws an error at the yield point. If the generator has a try/catch, it catches it.

### Generator Return

```javascript
function* gen() {
  yield 1;
  yield 2;
  yield 3;
}

const g = gen();
g.next();              // { value: 1, done: false }
g.return('early');     // { value: 'early', done: true } — terminates generator
g.next();              // { value: undefined, done: true }
```

`gen.return(value)` forces the generator to finish immediately.

---

## Part 3: Practical Use Cases

### Use Case 1: Infinite Sequences

```javascript
function* naturalNumbers() {
  let n = 1;
  while (true) {
    yield n++;
  }
}

// Take first 5
const gen = naturalNumbers();
const first5 = [];
for (let i = 0; i < 5; i++) {
  first5.push(gen.next().value);
}
console.log(first5);  // [1, 2, 3, 4, 5]

// Or with a helper:
function* take(iterable, n) {
  let count = 0;
  for (const item of iterable) {
    if (count >= n) return;
    yield item;
    count++;
  }
}

console.log([...take(naturalNumbers(), 5)]);  // [1, 2, 3, 4, 5]
```

### Use Case 2: Fibonacci Generator

```javascript
function* fibonacci() {
  let [a, b] = [0, 1];
  while (true) {
    yield a;
    [a, b] = [b, a + b];
  }
}

console.log([...take(fibonacci(), 8)]);  // [0, 1, 1, 2, 3, 5, 8, 13]
```

### Use Case 3: Range Generator

```javascript
function* range(start, end, step = 1) {
  for (let i = start; i < end; i += step) {
    yield i;
  }
}

console.log([...range(0, 10, 2)]);  // [0, 2, 4, 6, 8]
console.log([...range(1, 5)]);       // [1, 2, 3, 4]
```

### Use Case 4: Lazy Evaluation (Process Large Data)

```javascript
function* map(iterable, fn) {
  for (const item of iterable) {
    yield fn(item);
  }
}

function* filter(iterable, predicate) {
  for (const item of iterable) {
    if (predicate(item)) yield item;
  }
}

// Process 1 million items lazily — only computes what's needed
const numbers = range(1, 1_000_000);
const evens = filter(numbers, n => n % 2 === 0);
const doubled = map(evens, n => n * 2);

// Only computes first 5 — doesn't process all 1 million!
console.log([...take(doubled, 5)]);  // [4, 8, 12, 16, 20]
```

### Use Case 5: `yield*` — Delegating to Another Generator

```javascript
function* inner() {
  yield 'a';
  yield 'b';
}

function* outer() {
  yield 1;
  yield* inner();  // delegates to inner
  yield 2;
}

console.log([...outer()]);  // [1, 'a', 'b', 2]
```

`yield*` delegates iteration to another iterable/generator. It's like "inline" the other generator's values.

---

## Part 4: Generators + Async (How async/await Was Born)

Before native async/await, generators + promises were used for async flow:

```javascript
// The pattern that inspired async/await
function* fetchUser() {
  const response = yield fetch('/api/user');
  const data = yield response.json();
  return data;
}

// A "runner" that auto-advances the generator
function run(generatorFn) {
  const gen = generatorFn();
  
  function step(value) {
    const result = gen.next(value);
    if (result.done) return Promise.resolve(result.value);
    return Promise.resolve(result.value).then(step);
  }
  
  return step();
}

// Usage (looks like async/await!)
run(fetchUser).then(user => console.log(user));
```

**How this maps to async/await:**
- `function*` → `async function`
- `yield` → `await`
- `run()` → built into the language

**This is exactly how Redux Saga works** — it's a runner that processes yielded effects (call, put, take) and advances the generator.

---

## Part 5: How Redux Saga Uses Generators

```javascript
import { call, put, takeLatest } from 'redux-saga/effects';

function* fetchUserSaga(action) {
  try {
    // yield an EFFECT — saga runner handles it
    const user = yield call(api.getUser, action.payload.id);
    yield put({ type: 'USER_SUCCESS', payload: user });
  } catch (err) {
    yield put({ type: 'USER_ERROR', payload: err.message });
  }
}

function* watchFetchUser() {
  yield takeLatest('FETCH_USER', fetchUserSaga);
}
```

**Why generators for Saga?**
- Each `yield` is a checkpoint — saga runner can cancel at any yield point
- `takeLatest` cancels previous saga by calling `gen.return()` on the old one
- Effects are plain objects — easy to test (just assert what was yielded)
- Reads like synchronous code but is fully async

---

## Practice Questions — Test Yourself

---

### Question 1 — Output?

```javascript
function* gen() {
  const x = yield 10;
  const y = yield x + 5;
  return x + y;
}

const g = gen();
console.log(g.next());
console.log(g.next(20));
console.log(g.next(30));
```

**Your answer:** _____

---

### Question 2 — Build It

Implement a `range(start, end, step)` generator.

```javascript
function* range(start, end, step = 1) {
  // Your implementation
}

console.log([...range(1, 10, 2)]);  // [1, 3, 5, 7, 9]
console.log([...range(0, 5)]);       // [0, 1, 2, 3, 4]
```

**Your implementation:**

```javascript

```

---

### Question 3 — Build It

Implement a `fibonacci()` infinite generator.

```javascript
function* fibonacci() {
  // Your implementation
}

// Should produce: 0, 1, 1, 2, 3, 5, 8, 13, 21, 34...
```

**Your implementation:**

```javascript

```

---

### Question 4 — Build It

Make a custom object iterable using `[Symbol.iterator]`:

```javascript
const team = {
  members: ['Alice', 'Bob', 'Charlie'],
  // Make this work:
  // for (const member of team) { console.log(member); }
};

// Your implementation (add [Symbol.iterator] to team)
```

**Your implementation:**

```javascript

```

---

### Question 5 — Build It

Implement a `take(iterable, n)` utility that yields only the first `n` items from any iterable (including infinite generators):

```javascript
function* take(iterable, n) {
  // Your implementation
}

function* naturals() { let i = 1; while(true) yield i++; }

console.log([...take(naturals(), 5)]);  // [1, 2, 3, 4, 5]
console.log([...take([10, 20, 30, 40, 50], 3)]);  // [10, 20, 30]
```

**Your implementation:**

```javascript

```

---

### Question 6 — Build It (Advanced)

Implement a simple async runner that takes a generator function (yielding promises) and auto-advances it:

```javascript
function run(generatorFn) {
  // Your implementation
}

// Usage:
function* fetchData() {
  const response = yield fetch('https://jsonplaceholder.typicode.com/todos/1');
  const data = yield response.json();
  return data;
}

run(fetchData).then(data => console.log(data.title));
```

**Your implementation:**

```javascript

```

---

## Interview Q&A (Write Your Own Answers)

### Q1: What is a generator function and how does it differ from a regular function?

**Your answer:**

_____

---

### Q2: What is the Iterator Protocol?

**Your answer:**

_____

---

### Q3: How does `yield` work? Can you pass values into a generator?

**Your answer:**

_____

---

### Q4: How does Redux Saga use generators?

**Your answer:**

_____

---

---

## My Answers (Verify After You've Tried)

### Question 1 — Answer

```
g.next()    → { value: 10, done: false }   // yields 10
g.next(20)  → { value: 25, done: false }   // x = 20, yields 20 + 5 = 25
g.next(30)  → { value: 50, done: true }    // y = 30, returns 20 + 30 = 50
```

**Explanation:**
- First `next()`: runs until `yield 10`, returns 10. `x` is NOT yet assigned.
- `next(20)`: resumes, `20` becomes the result of `yield 10`, so `x = 20`. Runs to `yield x + 5 = 25`.
- `next(30)`: resumes, `30` becomes the result of second yield, so `y = 30`. Returns `x + y = 20 + 30 = 50`.

### Question 2 — `range` Implementation

```javascript
function* range(start, end, step = 1) {
  for (let i = start; i < end; i += step) {
    yield i;
  }
}
```

### Question 3 — `fibonacci` Implementation

```javascript
function* fibonacci() {
  let [a, b] = [0, 1];
  while (true) {
    yield a;
    [a, b] = [b, a + b];
  }
}
```

### Question 4 — Custom Iterable

```javascript
const team = {
  members: ['Alice', 'Bob', 'Charlie'],
  [Symbol.iterator]() {
    let index = 0;
    return {
      next: () => {
        if (index < this.members.length) {
          return { value: this.members[index++], done: false };
        }
        return { done: true };
      }
    };
  }
};

// Or simpler with generator:
const team = {
  members: ['Alice', 'Bob', 'Charlie'],
  *[Symbol.iterator]() {
    yield* this.members;
  }
};
```

### Question 5 — `take` Implementation

```javascript
function* take(iterable, n) {
  let count = 0;
  for (const item of iterable) {
    if (count >= n) return;
    yield item;
    count++;
  }
}
```

### Question 6 — Async Runner

```javascript
function run(generatorFn) {
  const gen = generatorFn();
  
  function step(value) {
    const result = gen.next(value);
    if (result.done) return Promise.resolve(result.value);
    return Promise.resolve(result.value).then(
      nextValue => step(nextValue),
      err => gen.throw(err)  // propagate errors into generator
    );
  }
  
  return step();
}
```

**How it works:**
1. Create the generator
2. Call `next()` to get the first yielded promise
3. When promise resolves, pass value back into generator via `next(value)`
4. Repeat until `done: true`
5. If promise rejects, throw error into generator via `gen.throw(err)`

This is the foundation of how Babel transpiled async/await before native support.

---

## Interview Q&A — My Model Answers

### Q1: What is a generator?

**Ideal Answer:**

- A generator is a special function declared with `function*` that can pause and resume execution
- When called, it returns a Generator object — it doesn't execute the body immediately
- The body runs incrementally: each call to `.next()` executes until the next `yield`, returns the yielded value, and pauses
- The key difference from regular functions: a regular function runs to completion once called. A generator can run partially, yield a value, maintain all its local state, and resume later from exactly where it paused
- This makes generators perfect for:
  - Lazy sequences (compute values on demand)
  - Custom iteration
  - Controlling async flow — which is how Redux Saga works and how async/await was originally polyfilled

### Q2: What is the Iterator Protocol?

**Ideal Answer:**

- The **Iterator Protocol** defines a standard way for objects to produce a sequence of values
- An object is an **iterator** if it has a `next()` method that returns `{ value, done }` — where `value` is the current item and `done` indicates if the sequence is finished
- An object is **iterable** if it has a `[Symbol.iterator]()` method that returns an iterator
- Built-in iterables include arrays, strings, Maps, and Sets
- Making an object iterable lets it work with `for...of`, spread syntax, destructuring, `Array.from`, and other language features that consume iterables
- Generators automatically implement both protocols — a generator object is both an iterator (has `next()`) and an iterable (has `[Symbol.iterator]()` that returns itself)

### Q3: How does yield work?

**Ideal Answer:**

- `yield` does two things: it pauses the generator and sends a value OUT, and it can receive a value IN when the generator resumes
- When the generator hits `yield expression`, it evaluates the expression, wraps it in `{ value, done: false }`, and pauses
- The next time `.next(value)` is called, the generator resumes and the passed value becomes the result of the yield expression
- So `const x = yield 10` means: yield 10 to the caller, pause, and when resumed with `next(20)`, assign 20 to x
- The first `next()` call can't pass a value because there's no yield waiting to receive it yet
- You can also use:
  - `gen.throw(err)` — to throw an error at the yield point (catchable with try/catch inside the generator)
  - `gen.return(value)` — to force-terminate the generator

### Q4: How does Redux Saga use generators?

**Ideal Answer:**

- Redux Saga uses generators as a way to describe async side effects **declaratively**
- Each saga is a generator function that yields 'effect' objects — plain JavaScript objects describing what should happen (like `call(api.fetch, url)` or `put({ type: 'SUCCESS' })`)
- The saga middleware acts as a 'runner' — it receives these yielded effects, executes them (makes the API call, dispatches the action), and passes the result back into the generator via `next(result)`
- This design has three advantages:
  - Sagas read like synchronous code despite being fully async
  - Effects are plain objects, making sagas trivially testable — you just assert what was yielded without mocking APIs
  - The runner can cancel a saga at any yield point by calling `gen.return()`, which is how `takeLatest` automatically cancels previous in-flight sagas when a new action arrives

---

## Key Takeaways

- Generator = function that can pause (`yield`) and resume (`next()`)
- Calling a generator function returns a Generator object (doesn't run body)
- `yield` sends value out; `next(value)` sends value in
- Generators are both iterators AND iterables
- `yield*` delegates to another iterable
- Use cases: infinite sequences, lazy evaluation, custom iteration, async flow
- async/await was originally polyfilled with generators + promises
- Redux Saga = generator runner that processes yielded effects

---

*Previous: [Day 4 — Promise Combinators](../day-04/summary.md)*
*Next: [Day 6 — Retry with Exponential Backoff](../day-06/summary.md)*
