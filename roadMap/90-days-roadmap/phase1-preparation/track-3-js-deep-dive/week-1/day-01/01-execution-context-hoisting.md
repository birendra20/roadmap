# Execution Context & Hoisting

## Interview-Ready Definition

**Execution Context** is the environment in which JavaScript code is executed. 
Every execution context is created in two phases: 
the **Creation Phase** (where the engine scans for declarations and allocates memory — variables as `undefined`, function declarations with their full body, `let`/`const` in the Temporal Dead Zone) and 
the **Execution Phase** (where code runs line by line). These contexts are managed in a call stack — the Global Execution Context is pushed when the script starts, and a new Function Execution Context is pushed for each function call.

**Hoisting** is the behavior that results from the Creation Phase: variable and function declarations are processed before code execution, making them available throughout their scope — even on lines before they appear in the source code. `var` is hoisted and initialized to `undefined`, function declarations are hoisted with their full body, and `let`/`const` are hoisted but remain in the Temporal Dead Zone (accessing them throws a ReferenceError).

---

## Why This Matters

Execution context is the foundation of JavaScript. Every "what's the output?" question relies on understanding it. Strong candidates explain it precisely; weak ones hand-wave.

---

## What is Execution Context?

### Three Types

| Type | When created | Example |
|------|-------------|---------|
| **Global Execution Context (GEC)** | Once, when the script starts | The default context for all top-level code |
| **Function Execution Context (FEC)** | Every time a function is called | One FEC per function call |
| **Eval Execution Context** | When `eval()` is called | Rarely used — ignore for interviews |

### Mental Model: The Call Stack

> Imagine a stack. When your script starts, GEC is pushed. When a function is called, a new FEC is pushed on top. When the function returns, its FEC is popped. This is the **call stack**.

```javascript
function greet() {
  console.log('Hello');
}

function start() {
  greet();
}

start();

// Call stack flow:
// 1. GEC pushed (global code runs)
// 2. start() called → FEC for start pushed
// 3. greet() called → FEC for greet pushed
// 4. greet finishes → FEC for greet popped
// 5. start finishes → FEC for start popped
// 6. Script ends → GEC popped
```

---

## The Two Phases of Execution Context

**This is the MOST IMPORTANT concept for understanding hoisting.**

Every execution context is created in two phases:

### Phase 1: Creation Phase (Memory Allocation)

Before ANY code runs, the JS engine:

1. Scans the code for all variable and function declarations
2. Allocates memory for them:
   - **`var` variables** → initialized to `undefined`
   - **Function declarations** → stored fully (including the function body)
   - **`let` / `const`** → allocated but NOT initialized (Temporal Dead Zone)

### Phase 2: Execution Phase (Line-by-Line)

Now the code runs top to bottom:
- Variables get assigned their actual values
- Functions get called
- Everything executes normally

**This two-phase process IS what hoisting is.**

---

## Hoisting Explained Properly

### Common Wrong Explanation

> ❌ "Hoisting is when JavaScript moves declarations to the top of the file."

Nothing is physically moved.

### Correct Explanation

> ✅ "Hoisting is the behavior where variable and function declarations are processed during the Creation Phase, BEFORE code execution begins. This makes them available throughout their scope — even on lines before they're declared in the source code."

### How Different Declarations Hoist

```javascript
console.log(a);    // undefined (var hoisted, initialized to undefined)
console.log(b);    // ReferenceError: Cannot access 'b' before initialization
console.log(c);    // ReferenceError: Cannot access 'c' before initialization
console.log(fn1);  // [Function: fn1] (function declaration fully hoisted)
console.log(fn2);  // undefined (treated as var, body not hoisted)

var a = 5;
let b = 10;
const c = 15;

function fn1() { return 'hi'; }
var fn2 = function() { return 'hi'; };
```

### Hoisting Cheat Sheet

| Declaration | Creation Phase | Accessible Before Declaration? |
|-------------|---------------|-------------------------------|
| `var` | Initialized to `undefined` | ✅ Yes (gives `undefined`) |
| `let` / `const` | Allocated but in TDZ | ❌ No (ReferenceError) |
| Function declaration | Stored with full body | ✅ Yes (fully usable) |
| Function expression (`var foo = function()`) | Variable hoisted as `undefined` | ❌ No (TypeError: not a function) |
| Arrow function (`var foo = () => {}`) | Same as function expression | ❌ No |
| Class declaration | In TDZ like `let` | ❌ No (ReferenceError) |

---

## The Temporal Dead Zone (TDZ)

### What It Is

The period between when a `let`/`const` variable's scope begins and when it's actually declared in the code. During this time, the variable exists but cannot be accessed.

```javascript
{  // scope begins — `x` enters TDZ
  // TDZ starts for x
  console.log(x);  // ❌ ReferenceError: Cannot access 'x' before initialization
  let x = 5;       // TDZ ends here
  console.log(x);  // 5 ✅
}
```

### Why TDZ Exists

ES6 designers wanted `let`/`const` to behave more predictably than `var`. They're still hoisted (the name is reserved), but accessing them before declaration throws an error rather than silently giving `undefined`.

This prevents a whole class of bugs where you accidentally use a variable before defining it.

---

## Interview Practice Questions

### Question 1
```javascript
console.log(a);
var a = 5;
```
**Output:** `undefined`

**Why:** During creation phase, `var a` is hoisted and initialized to `undefined`. The assignment `= 5` happens in the execution phase, AFTER the console.log.

### Question 2
```javascript
console.log(b);
let b = 5;
```
**Output:** `ReferenceError: Cannot access 'b' before initialization`

**Why:** `let b` is hoisted but in the TDZ. Accessing it before the declaration line throws.

### Question 3
```javascript
foo();
function foo() { console.log('hi'); }
```
**Output:** `hi`

**Why:** Function declarations are fully hoisted — the entire function (including body) is available from the start of the scope.

### Question 4
```javascript
bar();
var bar = function() { console.log('hi'); };
```
**Output:** `TypeError: bar is not a function`

**Why:** `var bar` is hoisted and initialized to `undefined`. At the time of `bar()`, `bar` is still `undefined`. Calling `undefined` as a function throws a TypeError.

### Question 5 — The Classic Trap
```javascript
var x = 1;
function test() {
  console.log(x);
  var x = 2;
}
test();
```
**Output:** `undefined`

**Why:** Inside `test()`, the local `var x = 2` is hoisted to the top of the function. So `x` exists in the function's scope as `undefined` when `console.log(x)` runs. The global `x = 1` is SHADOWED by the local `x`.

**If you changed `var x = 2` to `let x = 2`:** You'd get a ReferenceError (TDZ).

**If you removed `var x = 2` entirely:** You'd get `1` (closure over global `x`).

---

## The Hoisting Priority Rule

When multiple declarations have the same name, these are the rules:

1. Function declarations are hoisted FIRST (fully)
2. `var` declarations are hoisted SECOND (as `undefined`)
3. If both exist with same name, function declaration wins
4. Duplicate `var` declarations are ignored (no error)
5. Duplicate `let`/`const` declarations throw SyntaxError

```javascript
console.log(foo);  // [Function: foo] — function beats var

var foo = 'bar';
function foo() {}

console.log(foo);  // 'bar' — assignment happened in execution phase
```

---

## Strict Mode Differences

In strict mode (`'use strict'`):

| Without strict mode | With strict mode |
|--------------------|------------------|
| Assigning to undeclared variable creates global | Throws ReferenceError |
| `this` in functions = `window`/`global` | `this` = `undefined` |
| Duplicate parameter names allowed | SyntaxError |

```javascript
'use strict';
x = 5;  // ❌ ReferenceError: x is not defined
```

---

## Interview Q&A

**Q: What is execution context?**

**Ideal Answer:**

- Execution context is the environment in which JavaScript code runs
- Two main types:
  - **Global Execution Context** — created once when the script starts
  - **Function Execution Contexts** — created each time a function is called
- These contexts are managed in a **call stack**:
  - When a function is called, its context is pushed onto the stack
  - When it returns, the context is popped
- Every execution context is created in **two phases**:
  - **Creation Phase** — engine scans for declarations and allocates memory:
    - Variables as `undefined`
    - Function declarations fully stored
    - `let`/`const` in the Temporal Dead Zone
  - **Execution Phase** — code runs line by line
- This two-phase process is what we call hoisting

---

**Q: What is hoisting? Is it literally moving code to the top?**

**Ideal Answer:**

- No, hoisting is NOT literally moving code to the top
- **Definition:** Hoisting is the JS engine's process of scanning for declarations and allocating memory for them during the **Creation Phase** of an execution context — before any line of code executes. By the time your code runs (Execution Phase), those declarations already exist in memory.
- Different declarations hoist differently:
  - **`var`** — hoisted and initialized to `undefined`, so you can access it before the declaration line without an error
  - **Function declarations** — hoisted WITH their full body, so you can call them before the declaration
  - **`let` and `const`** — hoisted into a Temporal Dead Zone — the memory is allocated, but accessing them before the declaration throws a ReferenceError

---

**Q: What is the Temporal Dead Zone?**

**Ideal Answer:**

- The Temporal Dead Zone is the period between when a `let` or `const` variable's scope begins and when its declaration is actually executed
- During this window:
  - The variable is hoisted (its name is reserved in memory)
  - But accessing it throws a ReferenceError
- Why it was introduced (ES6):
  - To prevent bugs where you might accidentally use a variable before defining it
  - With `var`, such access silently gives `undefined`, which often masks bugs
  - With `let` and `const`, you get an explicit error pointing you to the problem

---

**Q: What's the difference between function declarations and function expressions in terms of hoisting?**

**Ideal Answer:**

- **Function declarations** — fully hoisted:
  - Both the name and the body are available from the start of the scope
  - You can call them before they appear in the source code
- **Function expressions** — hoisted only as variables:
  - If you write `var foo = function() {}`, the variable `foo` is hoisted and initialized to `undefined`
  - The function body is only assigned when the line executes
  - Calling `foo()` before that line throws a TypeError (you're trying to call `undefined`)
- **Arrow functions** — behave the same as function expressions
- With `let` or `const`, the variable is in the Temporal Dead Zone, so you'd get a ReferenceError instead

---

## Key Takeaways

- Execution context = environment for code execution
- Creation Phase (memory) → Execution Phase (runs code)
- Hoisting is the result of the Creation Phase
- `var` → hoisted as `undefined`
- `let`/`const` → hoisted but in TDZ (ReferenceError)
- Function declarations → fully hoisted (body included)
- Function expressions → variable hoisted, body not
- Call stack manages execution contexts (push/pop)

---

*Next: [Day 2 — Closures](../day-02/summary.md)*
