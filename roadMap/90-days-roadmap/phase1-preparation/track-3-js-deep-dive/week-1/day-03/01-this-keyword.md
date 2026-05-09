# The `this` Keyword — All Rules

## Interview-Ready Definition

`this` is a keyword in JavaScript that refers to the **context in which a function is executed**. Unlike most languages where `this` is determined by where a method is defined (like a class instance), JavaScript's `this` is **dynamic** — it's determined by HOW the function is called, not where it's defined. A function doesn't have a fixed `this`; it gets a new `this` on every invocation based on the call site.

There are 4 binding rules (in priority order): `new` binding, explicit binding (call/apply/bind), implicit binding (obj.method), and default binding (global/undefined). Arrow functions are the exception — they don't have their own `this` and inherit it lexically from the surrounding scope.

---

## Why This Matters

`this` is one of the top 3 most-asked JS interview topics. It's also one of the most misunderstood. Every company tests it because it exposes whether you truly understand how JS works or just memorized patterns.

---

## The Core Rule

> **`this` is NOT determined by where a function is DEFINED. It's determined by HOW it is CALLED.**

This is the single most important thing to understand. A function doesn't have a fixed `this` — it gets a new `this` every time you call it, based on the call site.

---

## The 5 Rules of `this` (In Priority Order)

### Rule 1: Default Binding (Lowest Priority)

When a function is called standalone (not as a method, not with `new`, not with `call`/`apply`/`bind`), `this` refers to:
- The **global object** (`window` in browser, `global` in Node.js) — in non-strict mode
- `undefined` — in strict mode

```javascript
function show() {
  console.log(this);
}

show();  // window (non-strict) or undefined (strict)

// Strict mode
'use strict';
function show() {
  console.log(this);
}
show();  // undefined
```

### Rule 2: Implicit Binding

When a function is called as a method of an object, `this` refers to the object before the dot.

```javascript
const obj = {
  name: 'Birendra',
  greet: function() {
    console.log(this.name);
  }
};

obj.greet();  // 'Birendra' — `this` is `obj`

// Nested
const user = {
  name: 'Alice',
  profile: {
    name: 'Profile name',
    show() {
      console.log(this.name);
    }
  }
};

user.profile.show();  // 'Profile name' — `this` is `user.profile` (immediate parent)
```

**The rule:** Look at the object BEFORE the dot in the call site.

### Rule 3: Explicit Binding — `call`, `apply`, `bind`

You can manually set `this` using these three methods.

```javascript
function greet(greeting, punctuation) {
  console.log(`${greeting}, ${this.name}${punctuation}`);
}

const person = { name: 'Birendra' };

// call — pass args individually
greet.call(person, 'Hello', '!');     // "Hello, Birendra!"

// apply — pass args as an array
greet.apply(person, ['Hi', '.']);     // "Hi, Birendra."

// bind — returns a NEW function with `this` locked
const greetBirendra = greet.bind(person);
greetBirendra('Hey', '?');            // "Hey, Birendra?"
```

| Method | Syntax | Executes immediately? |
|--------|--------|----------------------|
| `call` | `fn.call(thisArg, arg1, arg2)` | ✅ Yes |
| `apply` | `fn.apply(thisArg, [arg1, arg2])` | ✅ Yes |
| `bind` | `fn.bind(thisArg, arg1)` → returns new function | ❌ No (returns bound function) |

**Memory aid:** Call = Comma (args separated). Apply = Array. Bind = Bind for later.

### Rule 4: `new` Binding

When a function is called with `new`:
1. A brand new empty object is created
2. That new object is set as `this` inside the function
3. The new object is returned (unless the function returns another object)

```javascript
function Person(name) {
  // 1. `this` is a new empty object
  this.name = name;
  // 2. Object is automatically returned
}

const p = new Person('Birendra');
console.log(p.name);  // 'Birendra'
console.log(p instanceof Person);  // true
```

### Rule 5: Arrow Functions — Lexical `this`

**Arrow functions do NOT have their own `this`.** They inherit `this` from their enclosing lexical scope (the place where they're defined).

```javascript
const obj = {
  name: 'Birendra',
  greetRegular: function() {
    console.log(this.name);  // 'Birendra' — regular function, this = obj
  },
  greetArrow: () => {
    console.log(this.name);  // undefined — arrow, this = outer scope (global)
  }
};

obj.greetRegular();  // 'Birendra'
obj.greetArrow();    // undefined
```

**Why arrows are useful:** They solve the classic "lost `this`" problem.

```javascript
const obj = {
  name: 'Birendra',
  greetLater: function() {
    // ❌ Regular function inside setTimeout loses `this`
    setTimeout(function() {
      console.log(this.name);  // undefined
    }, 1000);
    
    // ✅ Arrow function keeps `this` from greetLater
    setTimeout(() => {
      console.log(this.name);  // 'Birendra'
    }, 1000);
  }
};

obj.greetLater();
```

**Critical:** Arrow functions cannot be used as methods if you need `this`:

```javascript
const obj = {
  name: 'Birendra',
  greet: () => console.log(this.name)  // ❌ Arrow as method
};

obj.greet();  // undefined — `this` is NOT `obj`, it's the enclosing scope
```

---

## Priority Order (When Multiple Rules Apply)

If you're confused about which rule wins:

```
1. new binding          (highest)
2. Explicit binding (call/apply/bind)
3. Implicit binding (obj.method())
4. Default binding      (lowest)
```

**Arrow functions ignore all these rules** — they only care about lexical scope.

```javascript
function Greet() {
  this.name = 'A';
}

const obj = { name: 'B' };

const bound = Greet.bind(obj);
const instance = new bound();  // new wins over bind!
console.log(instance.name);     // 'A' — new created fresh object
```

---

## Common Patterns That Lose `this`

### Pattern 1: Assigning Method to Variable

```javascript
const obj = {
  name: 'Birendra',
  greet() { console.log(this.name); }
};

const greet = obj.greet;  // extracted — `this` lost
greet();                   // undefined

obj.greet();              // 'Birendra' ✅
```

### Pattern 2: Passing Method as Callback

```javascript
const obj = {
  name: 'Birendra',
  greet() { console.log(this.name); }
};

setTimeout(obj.greet, 1000);          // undefined — `this` lost
setTimeout(() => obj.greet(), 1000);  // 'Birendra' ✅ (arrow preserves)
setTimeout(obj.greet.bind(obj), 1000);// 'Birendra' ✅ (bind fixes)
```

### Pattern 3: Event Handlers in Class

```javascript
class Button {
  constructor() {
    this.label = 'Click me';
  }
  
  handleClick() {
    console.log(this.label);
  }
  
  attach(element) {
    element.addEventListener('click', this.handleClick);          // ❌ `this` = element
    element.addEventListener('click', this.handleClick.bind(this)); // ✅
    element.addEventListener('click', () => this.handleClick());    // ✅
  }
}
```

---

## Practice Questions — Test Yourself

> **Answer each question first, then check "My Answers" section at the bottom.**

---

### Question 1

```javascript
const obj = {
  name: 'Birendra',
  greet: function() { console.log(this.name); },
  greetArrow: () => console.log(this.name)
};

obj.greet();
obj.greetArrow();
const fn = obj.greet;
fn();
```

**Your answers:**

1. `obj.greet()` → _____
2. `obj.greetArrow()` → _____
3. `fn()` → _____

---

### Question 2

```javascript
const user = {
  name: 'Alice',
  hobbies: ['reading', 'coding'],
  showHobbies: function() {
    this.hobbies.forEach(function(hobby) {
      console.log(`${this.name} likes ${hobby}`);
    });
  }
};

user.showHobbies();
```

**Your answer:** _____

**How to fix it so `this.name` works?** _____

---

### Question 3

```javascript
function Car(model) {
  this.model = model;
}

const car1 = Car('Tesla');           // Called WITHOUT new
const car2 = new Car('BMW');          // Called WITH new

console.log(car1);                     
console.log(car2);                     
console.log(car2.model);               
```

**Your answers:**

1. `console.log(car1)` → _____
2. `console.log(car2)` → _____
3. `console.log(car2.model)` → _____

---

### Question 4

```javascript
const obj = {
  name: 'Birendra',
  getName: function() {
    return this.name;
  }
};

const anotherObj = { name: 'Alice' };

console.log(obj.getName());
console.log(obj.getName.call(anotherObj));
console.log(obj.getName.apply(anotherObj));
console.log(obj.getName.bind(anotherObj)());
```

**Your answers:**

1. `obj.getName()` → _____
2. `obj.getName.call(anotherObj)` → _____
3. `obj.getName.apply(anotherObj)` → _____
4. `obj.getName.bind(anotherObj)()` → _____

---

### Question 5 — Tricky

```javascript
const obj = {
  name: 'Birendra',
  greet: function() {
    const inner = function() {
      console.log(this.name);
    };
    inner();
  }
};

obj.greet();
```

**Your answer:** _____

**How to fix it so `this.name` is `'Birendra'`? Give 3 ways.**

1. _____
2. _____
3. _____

---

### Question 6 — Build It

Implement your own `bind` function as a polyfill.

```javascript
Function.prototype.myBind = function(context, ...boundArgs) {
  // Your implementation
};

// Example usage:
function greet(greeting, punctuation) {
  return `${greeting}, ${this.name}${punctuation}`;
}

const person = { name: 'Birendra' };
const greetHello = greet.myBind(person, 'Hello');
console.log(greetHello('!'));  // "Hello, Birendra!"
```

**Your implementation:**

```javascript
// Write your solution here
```

---

### Question 7 — Build It

Implement `call` and `apply` polyfills.

```javascript
Function.prototype.myCall = function(context, ...args) {
  // Your implementation
};

Function.prototype.myApply = function(context, argsArray) {
  // Your implementation
};

// Example usage:
function greet(greeting) {
  return `${greeting}, ${this.name}`;
}

const person = { name: 'Birendra' };
console.log(greet.myCall(person, 'Hello'));      // "Hello, Birendra"
console.log(greet.myApply(person, ['Hi']));      // "Hi, Birendra"
```

**Your implementation:**

```javascript
// Write your solution here
```

---

## Interview Q&A (Write Your Own Answers)

### Q1: What is `this` in JavaScript?

**Your answer in your own words:**

_____

---

### Q2: What are the 4 ways `this` is determined?

**Your answer:**

_____

---

### Q3: What's the difference between `call`, `apply`, and `bind`?

**Your answer:**

_____

---

### Q4: How does `this` work in arrow functions?

**Your answer:**

_____

---

### Q5: What's the problem with passing a class method as a callback?

**Your answer:**

_____

---

## My Answers (Verify After You've Tried)

### Question 1 — Answers

1. `obj.greet()` → **'Birendra'** (implicit binding, `this = obj`)
2. `obj.greetArrow()` → **undefined** (arrow has no own `this`, inherits from module scope where `this` is `undefined` in modules or `window` in scripts)
3. `fn()` → **undefined** (default binding — extracted method, `this` is `undefined` in strict mode)

### Question 2 — Answer

Output: `"undefined likes reading"`, `"undefined likes coding"` (twice)

**Why:** Inside the `forEach` callback, `this` is `undefined` (default binding — plain function call). The callback loses the outer `this`.

**3 ways to fix:**

```javascript
// Fix 1: Arrow function (modern, cleanest)
this.hobbies.forEach((hobby) => {
  console.log(`${this.name} likes ${hobby}`);
});

// Fix 2: Bind
this.hobbies.forEach(function(hobby) {
  console.log(`${this.name} likes ${hobby}`);
}.bind(this));

// Fix 3: Second argument of forEach
this.hobbies.forEach(function(hobby) {
  console.log(`${this.name} likes ${hobby}`);
}, this);  // forEach accepts thisArg as 2nd param

// Fix 4: Store in variable (old-school)
const self = this;
this.hobbies.forEach(function(hobby) {
  console.log(`${self.name} likes ${hobby}`);
});
```

### Question 3 — Answers

1. `console.log(car1)` → **undefined** (Without `new`, `Car()` just runs normally. `this` is global/undefined, and the function returns nothing explicitly. In strict mode this would throw because `this` is `undefined` and you can't set property on `undefined`.)

2. `console.log(car2)` → **Car { model: 'BMW' }** (With `new`, a new object is created, `this` is bound to it, and it's returned.)

3. `console.log(car2.model)` → **'BMW'**

### Question 4 — Answers

1. `obj.getName()` → **'Birendra'** (implicit binding)
2. `obj.getName.call(anotherObj)` → **'Alice'** (explicit binding via call)
3. `obj.getName.apply(anotherObj)` → **'Alice'** (explicit binding via apply)
4. `obj.getName.bind(anotherObj)()` → **'Alice'** (bind returns new function, then called)

### Question 5 — Answer

Output: **undefined**

**Why:** `inner` is a regular function called standalone (no object before dot, no `new`, no call/apply/bind). Default binding applies → `this` is global/undefined, so `this.name` is undefined.

**3 fixes:**

**Fix 1: Arrow function (best)**
```javascript
const inner = () => {
  console.log(this.name);  // inherits `this` from greet (which is obj)
};
```

**Fix 2: Bind**
```javascript
const inner = function() {
  console.log(this.name);
}.bind(this);
```

**Fix 3: Capture in variable**
```javascript
const self = this;
const inner = function() {
  console.log(self.name);
};
```

### Question 6 — `myBind` Implementation

```javascript
Function.prototype.myBind = function(context, ...boundArgs) {
  const fn = this;  // the function that myBind was called on
  
  return function(...newArgs) {
    return fn.apply(context, [...boundArgs, ...newArgs]);
  };
};
```

**Key points:**
- `this` inside myBind = the function it was called on
- Return a new function that applies the original with merged args
- Preserves partial application (args passed to bind + args passed later)

**Production-grade version (handles `new`):**

```javascript
Function.prototype.myBind = function(context, ...boundArgs) {
  const fn = this;
  
  return function(...newArgs) {
    // If called with `new`, ignore the bound context
    const isNew = this instanceof fn;
    return fn.apply(isNew ? this : context, [...boundArgs, ...newArgs]);
  };
};
```

### Question 7 — `myCall` and `myApply` Implementations

```javascript
Function.prototype.myCall = function(context, ...args) {
  context = context ?? globalThis;  // handle null/undefined
  const sym = Symbol();              // unique key to avoid collision
  context[sym] = this;               // attach function to context
  const result = context[sym](...args);
  delete context[sym];               // clean up
  return result;
};

Function.prototype.myApply = function(context, argsArray = []) {
  context = context ?? globalThis;
  const sym = Symbol();
  context[sym] = this;
  const result = context[sym](...argsArray);
  delete context[sym];
  return result;
};
```

**Why `Symbol`:** Using a regular string key might collide with an existing property. Symbol is guaranteed unique.

**The trick:** Attaching `this` (the function) as a method on `context`, then calling it as `context[sym]()` uses implicit binding — `this` inside the function becomes `context`.

---

## Interview Q&A — My Model Answers

### Q1: What is `this` in JavaScript?

**Ideal Answer:**

- `this` is a keyword that refers to the context in which a function is executed
- Unlike most languages where `this` is determined by where a method is defined (like a class instance), JavaScript's `this` is **dynamic** — it's determined by HOW the function is called, not where it's defined
- A function doesn't have a fixed `this`; it gets a new `this` on every invocation based on the call site

### Q2: What are the 4 ways `this` is determined?

**Ideal Answer:**

- There are four binding rules, in priority order:
  - **new binding** (highest priority) — When called with `new`, `this` is a brand new object that's automatically returned
  - **Explicit binding** — Using `call`, `apply`, or `bind` to manually set `this` to a specific object
  - **Implicit binding** — When called as a method (`obj.method()`), `this` is the object before the dot
  - **Default binding** (lowest priority) — When called standalone, `this` is the global object (non-strict) or `undefined` (strict mode)
- Arrow functions are the exception — they don't have their own `this`. They inherit it lexically from the surrounding scope, ignoring all four binding rules

### Q3: Difference between call, apply, and bind?

**Ideal Answer:**

- All three let you explicitly set `this`, but they differ in how they handle arguments and whether they execute immediately:
  - **call** — executes the function immediately and accepts arguments individually after the context: `fn.call(thisArg, arg1, arg2)`
  - **apply** — executes immediately but accepts arguments as an array: `fn.apply(thisArg, [arg1, arg2])`
  - **bind** — doesn't execute — it returns a NEW function with `this` permanently locked to the given context: `const bound = fn.bind(thisArg)`. You invoke that bound function later
- Mnemonic: Call = Comma, Apply = Array, Bind = Bind for later

### Q4: How does `this` work in arrow functions?

**Ideal Answer:**

- Arrow functions don't have their own `this` binding
- Instead, they inherit `this` from the enclosing **lexical scope** — the scope where they were DEFINED, not where they're called
- This means `call`, `apply`, `bind`, and `new` don't affect an arrow function's `this`
- This makes arrow functions perfect for callbacks that should preserve the outer `this`, like setTimeout callbacks inside a class method
- But it also means arrow functions are a bad choice for object methods when you need `this` to refer to the object — because `this` will be the outer scope, not the object

### Q5: Problem with class methods as callbacks?

**Ideal Answer:**

- When you pass a class method as a callback — like `element.addEventListener('click', this.handleClick)` — the method loses its `this` binding because it's extracted from the object
- When the event fires, the handler is called standalone, so `this` becomes `undefined` (strict mode) or the event target
- Three common fixes:
  - Use `.bind(this)` to create a bound version
  - Wrap it in an arrow function like `() => this.handleClick()`
  - Define the method as a class field arrow function `handleClick = () => {...}` so it's lexically bound at construction time
- React codebases typically use the class field syntax to avoid repetitive binding in constructors

---

## Key Takeaways

- `this` = determined by HOW function is called, not where defined
- 4 binding rules (new > explicit > implicit > default)
- Arrow functions = lexical `this` (inherit from outer scope)
- `call`/`apply` = execute now, `bind` = return new function
- Common bug: losing `this` when passing methods as callbacks
- Fixes: arrow wrapper, bind, class field arrow

---

*Previous: [Day 2 — Closures](../day-02/summary.md)*
*Next: [Day 4 — Prototypes & Inheritance](../day-04/summary.md)*
