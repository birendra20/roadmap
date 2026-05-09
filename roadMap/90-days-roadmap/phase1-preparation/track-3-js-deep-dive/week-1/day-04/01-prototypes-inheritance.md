# Prototypes & Inheritance

## Interview-Ready Definition

JavaScript uses **prototypal inheritance** — every object has an internal link (called `[[Prototype]]`, accessed via `__proto__` or `Object.getPrototypeOf()`) to another object called its **prototype**. When you access a property on an object, JavaScript first looks on the object itself. If not found, it follows the prototype link to the prototype object and searches there. This continues up the **prototype chain** until the property is found or the chain ends at `null` (the root of all prototypes).

This is different from class-based inheritance in languages like Java. JavaScript's `class` keyword (introduced in ES6) is **syntactic sugar** over prototypes — under the hood, classes still use the prototype chain. A constructor function's `prototype` property becomes the `[[Prototype]]` of every instance created with `new`.

The prototype chain enables inheritance, method sharing (all instances share the same method implementations via prototype), and is what `instanceof` checks when determining if an object is an instance of a constructor.

---

## Why This Matters

Prototypes are tested in almost every senior JS interview. They're also the foundation for understanding how `class`, inheritance, and `instanceof` work in JS.

---

## Three Critical Terms (Don't Confuse These)

| Term | What it is |
|------|-----------|
| `__proto__` | A property on EVERY object that points to its prototype (legacy syntax) |
| `Object.getPrototypeOf(obj)` | The modern way to get an object's prototype |
| `prototype` | A property on FUNCTIONS that becomes the `__proto__` of instances created with `new` |

**Critical distinction:**
- Every object has `__proto__` (its actual prototype link)
- Only functions have `prototype` (what instances will inherit from)

```javascript
function Person() {}

const p = new Person();

console.log(p.__proto__ === Person.prototype);              // true ✅
console.log(Object.getPrototypeOf(p) === Person.prototype);  // true ✅
console.log(p.prototype);                                    // undefined (only on functions)
console.log(Person.prototype);                               // {} (exists)
console.log(Person.__proto__);                               // Function.prototype (Person IS a function, so it has __proto__)
```

---

## The Prototype Chain

When you access a property on an object, JS walks up the chain:

```javascript
const arr = [1, 2, 3];

arr.map(x => x * 2);

// How map is found:
// 1. Look on arr itself → no .map
// 2. Look on arr.__proto__ (Array.prototype) → found .map ✅

// Full chain:
arr → Array.prototype → Object.prototype → null
```

### Visualizing the Chain

```
arr (instance)
  │ __proto__
  ▼
Array.prototype (has map, filter, reduce, ...)
  │ __proto__
  ▼
Object.prototype (has toString, hasOwnProperty, ...)
  │ __proto__
  ▼
null (end of chain)
```

When you call `arr.toString()`:
1. Check arr — no toString
2. Check Array.prototype — has toString (overrides Object's)
3. Use Array.prototype.toString

When you call `arr.hasOwnProperty()`:
1. Check arr — no
2. Check Array.prototype — no
3. Check Object.prototype — yes ✅

---

## Constructor Functions (Pre-ES6 Way)

Before `class`, developers used constructor functions:

```javascript
function Person(name, age) {
  this.name = name;
  this.age = age;
}

// Add methods to Person.prototype
Person.prototype.greet = function() {
  return `Hello, I'm ${this.name}`;
};

const alice = new Person('Alice', 30);
alice.greet();  // "Hello, I'm Alice"

// Under the hood:
// alice.__proto__ === Person.prototype  ✅
// alice.greet is found via prototype chain
```

### What `new` Actually Does

```javascript
// When you write: const alice = new Person('Alice', 30)
// JS does this:

function simulateNew(Constructor, ...args) {
  const obj = {};                                       // 1. Create empty object
  obj.__proto__ = Constructor.prototype;                // 2. Link prototype
  const result = Constructor.apply(obj, args);          // 3. Run constructor with `this` = obj
  return result instanceof Object ? result : obj;       // 4. Return obj (or returned object)
}

const alice = simulateNew(Person, 'Alice', 30);
```

### Why Methods Go on Prototype (Not Constructor)

```javascript
// ❌ BAD — creates new function for every instance
function Person(name) {
  this.name = name;
  this.greet = function() { return `Hi, ${this.name}`; };  // duplicated per instance
}

// ✅ GOOD — one function shared by all instances
function Person(name) {
  this.name = name;
}
Person.prototype.greet = function() { return `Hi, ${this.name}`; };
```

With 1 million Person instances, the first version creates 1 million greet functions. The second creates ONE greet function shared by all.

---

## ES6 `class` — Just Syntactic Sugar

```javascript
// ES6 class
class Person {
  constructor(name, age) {
    this.name = name;
    this.age = age;
  }
  
  greet() {
    return `Hello, I'm ${this.name}`;
  }
  
  static species() {
    return 'Homo sapiens';
  }
}

// This is EQUIVALENT to:
function Person(name, age) {
  this.name = name;
  this.age = age;
}
Person.prototype.greet = function() {
  return `Hello, I'm ${this.name}`;
};
Person.species = function() {
  return 'Homo sapiens';
};
```

**Proof that class is sugar:**

```javascript
class Foo {}
console.log(typeof Foo);         // "function" (classes are functions!)
console.log(Foo.prototype);      // {} (has prototype property)
const f = new Foo();
console.log(f.__proto__ === Foo.prototype);  // true
```

### Class Features Beyond Sugar

While mostly syntactic sugar, classes DO add:
- Methods are non-enumerable by default (don't show in for...in)
- `class` declarations are NOT hoisted (TDZ)
- Cannot call without `new` (throws TypeError)
- Strict mode by default inside class body
- `super` keyword for cleaner inheritance
- Private fields with `#` (ES2022)

---

## Inheritance — Extending Classes

### Pre-ES6 Way (Prototype Chain)

```javascript
function Animal(name) {
  this.name = name;
}
Animal.prototype.speak = function() {
  return `${this.name} makes a sound`;
};

function Dog(name, breed) {
  Animal.call(this, name);      // Call parent constructor
  this.breed = breed;
}

// Set up prototype chain
Dog.prototype = Object.create(Animal.prototype);  // Dog.prototype now inherits from Animal.prototype
Dog.prototype.constructor = Dog;                   // Fix constructor reference

Dog.prototype.bark = function() {
  return `${this.name} barks!`;
};

const rex = new Dog('Rex', 'Labrador');
rex.bark();    // "Rex barks!"
rex.speak();   // "Rex makes a sound" (inherited from Animal)

// Chain: rex → Dog.prototype → Animal.prototype → Object.prototype → null
```

### ES6 Way (Clean)

```javascript
class Animal {
  constructor(name) {
    this.name = name;
  }
  
  speak() {
    return `${this.name} makes a sound`;
  }
}

class Dog extends Animal {
  constructor(name, breed) {
    super(name);              // Call parent constructor
    this.breed = breed;
  }
  
  bark() {
    return `${this.name} barks!`;
  }
  
  // Override parent method
  speak() {
    return super.speak() + ' (a bark)';  // Call parent's version
  }
}

const rex = new Dog('Rex', 'Labrador');
rex.bark();   // "Rex barks!"
rex.speak();  // "Rex makes a sound (a bark)"
```

---

## `instanceof` — How It Actually Works

`instanceof` checks if a **constructor's prototype** appears in an **object's prototype chain**.

```javascript
class Animal {}
class Dog extends Animal {}

const rex = new Dog();

rex instanceof Dog;          // true
rex instanceof Animal;       // true (Dog.prototype → Animal.prototype)
rex instanceof Object;       // true (everything extends Object)

// Implementation:
function myInstanceOf(obj, Constructor) {
  let proto = Object.getPrototypeOf(obj);
  
  while (proto !== null) {
    if (proto === Constructor.prototype) return true;
    proto = Object.getPrototypeOf(proto);
  }
  
  return false;
}
```

---

## `Object.create()` — Direct Prototype Linking

```javascript
// Create an object with a specific prototype (no constructor needed)
const animal = {
  speak() {
    return `${this.name} makes a sound`;
  }
};

const dog = Object.create(animal);
dog.name = 'Rex';
dog.speak();  // "Rex makes a sound"

// dog.__proto__ === animal
```

**Use cases:**
- Pure prototypal inheritance (no constructor)
- Setting up class inheritance (before ES6)
- Creating objects without Object.prototype: `Object.create(null)`

---

## Practice Questions — Test Yourself

> **Answer each question first, then check "My Answers" section at the bottom.**

---

### Question 1

```javascript
function Person(name) {
  this.name = name;
}

Person.prototype.greet = function() {
  return `Hello, ${this.name}`;
};

const alice = new Person('Alice');

console.log(alice.__proto__ === Person.prototype);
console.log(Person.prototype.__proto__ === Object.prototype);
console.log(Object.prototype.__proto__);
console.log(alice.greet === Person.prototype.greet);
```

**Your answers:**

1. _____
2. _____
3. _____
4. _____

---

### Question 2

```javascript
function Animal() {}
Animal.prototype.sound = 'generic';

function Dog() {}
Dog.prototype = Object.create(Animal.prototype);

const d = new Dog();
console.log(d.sound);

d.sound = 'woof';
console.log(d.sound);
console.log(Dog.prototype.sound);
console.log(Animal.prototype.sound);
```

**Your answers:**

1. First `d.sound` → _____
2. Second `d.sound` → _____
3. `Dog.prototype.sound` → _____
4. `Animal.prototype.sound` → _____

---

### Question 3

```javascript
class A {
  constructor() {
    this.x = 1;
  }
  getX() { return this.x; }
}

class B extends A {
  constructor() {
    super();
    this.y = 2;
  }
  getY() { return this.y; }
}

const b = new B();

console.log(b instanceof B);
console.log(b instanceof A);
console.log(b instanceof Object);
console.log(b.getX());
console.log(b.getY());
```

**Your answers:**

1. _____
2. _____
3. _____
4. _____
5. _____

---

### Question 4 (Tricky)

```javascript
class Parent {
  constructor() {
    this.name = 'Parent';
  }
}

class Child extends Parent {
  constructor() {
    // super() NOT called
    this.name = 'Child';  // What happens here?
  }
}

const c = new Child();
```

**What happens?** _____

**Why?** _____

---

### Question 5 — Build It

Implement a polyfill for `Object.create`.

```javascript
function myObjectCreate(proto) {
  // Your implementation
}

// Example usage:
const animal = {
  speak() { return `${this.name} speaks`; }
};

const dog = myObjectCreate(animal);
dog.name = 'Rex';
console.log(dog.speak());                      // "Rex speaks"
console.log(Object.getPrototypeOf(dog) === animal);  // true
```

**Your implementation:**

```javascript
// Write your solution here
```

---

### Question 6 — Build It

Implement inheritance WITHOUT using the `class` keyword. Create `Animal` and `Dog` constructors where `Dog` inherits from `Animal`.

Requirements:
- `Animal(name)` sets `this.name`
- `Animal.prototype.speak()` returns `"{name} makes a sound"`
- `Dog(name, breed)` inherits from Animal, sets `this.breed`
- `Dog.prototype.bark()` returns `"{name} barks!"`
- `dog instanceof Dog` is true
- `dog instanceof Animal` is true

**Your implementation:**

```javascript
// Write your solution here
```

---

### Question 7 — Build It

Implement a polyfill for `instanceof`.

```javascript
function myInstanceOf(obj, Constructor) {
  // Your implementation
}

// Example usage:
class Animal {}
class Dog extends Animal {}
const d = new Dog();

console.log(myInstanceOf(d, Dog));      // true
console.log(myInstanceOf(d, Animal));   // true
console.log(myInstanceOf(d, Object));   // true
console.log(myInstanceOf(d, Array));    // false
```

**Your implementation:**

```javascript
// Write your solution here
```

---

## Interview Q&A (Write Your Own Answers)

### Q1: Explain the prototype chain.

**Your answer in your own words:**

_____

---

### Q2: What's the difference between `__proto__` and `prototype`?

**Your answer:**

_____

---

### Q3: Is `class` in JavaScript "real" classes or syntactic sugar?

**Your answer:**

_____

---

### Q4: How does `new` work under the hood?

**Your answer:**

_____

---

### Q5: Why do we put methods on the prototype instead of inside the constructor?

**Your answer:**

_____

---

## My Answers (Verify After You've Tried)

### Question 1 — Answers

1. **true** — instance's `__proto__` points to its constructor's prototype
2. **true** — `Person.prototype` is a plain object, inherits from `Object.prototype`
3. **null** — `Object.prototype` is the root; its `__proto__` is `null`
4. **true** — `alice.greet` is found via prototype chain, same reference

### Question 2 — Answers

1. `'generic'` — inherited from Animal.prototype via chain: d → Dog.prototype → Animal.prototype
2. `'woof'` — direct property on `d` now shadows the prototype
3. `undefined` — we only set `d.sound`, not `Dog.prototype.sound`
4. `'generic'` — untouched

**Key insight:** When you assign to a property, you CREATE it on the object itself (own property). Reading follows the chain, writing creates locally.

### Question 3 — Answers

1. **true** — b was created with `new B()`
2. **true** — `B extends A`, so `B.prototype.__proto__` is `A.prototype`
3. **true** — everything eventually inherits from Object.prototype
4. **1** — `getX` inherited from A, `this.x` was set in A's constructor via `super()`
5. **2** — `getY` defined on B.prototype, `this.y` set in B's constructor

### Question 4 — Answer

**Result: `ReferenceError: Must call super constructor in derived class before accessing 'this' or returning from derived constructor`**

**Why:** In a derived class (one that extends another), `this` is NOT initialized until `super()` is called. Trying to access `this` before `super()` throws. This is a design decision — the parent constructor must run first to set up the instance.

### Question 5 — `myObjectCreate` Implementation

```javascript
function myObjectCreate(proto) {
  function F() {}           // temporary constructor
  F.prototype = proto;      // set its prototype
  return new F();           // instance will have proto as __proto__
}

// Modern version using Object.setPrototypeOf:
function myObjectCreate(proto) {
  const obj = {};
  Object.setPrototypeOf(obj, proto);
  return obj;
}
```

**Why this works:** The trick is creating an object whose `__proto__` is the specified prototype. Using a temporary constructor whose `.prototype` is set to the desired proto achieves this.

### Question 6 — Inheritance Without class

```javascript
function Animal(name) {
  this.name = name;
}

Animal.prototype.speak = function() {
  return `${this.name} makes a sound`;
};

function Dog(name, breed) {
  Animal.call(this, name);    // Call parent constructor to set `name`
  this.breed = breed;
}

// Set up prototype chain: Dog.prototype inherits from Animal.prototype
Dog.prototype = Object.create(Animal.prototype);
Dog.prototype.constructor = Dog;  // Restore constructor reference

Dog.prototype.bark = function() {
  return `${this.name} barks!`;
};

// Test
const rex = new Dog('Rex', 'Labrador');
console.log(rex.name);             // 'Rex'
console.log(rex.breed);            // 'Labrador'
console.log(rex.speak());          // 'Rex makes a sound'
console.log(rex.bark());           // 'Rex barks!'
console.log(rex instanceof Dog);    // true
console.log(rex instanceof Animal); // true
```

**Three critical steps:**
1. `Animal.call(this, name)` — run parent constructor with child's `this`
2. `Object.create(Animal.prototype)` — link prototype chain
3. `Dog.prototype.constructor = Dog` — restore constructor (was overwritten in step 2)

### Question 7 — `myInstanceOf` Implementation

```javascript
function myInstanceOf(obj, Constructor) {
  // Handle edge cases
  if (obj === null || obj === undefined) return false;
  if (typeof Constructor !== 'function') {
    throw new TypeError('Right-hand side must be a function');
  }
  
  const target = Constructor.prototype;
  let proto = Object.getPrototypeOf(obj);
  
  while (proto !== null) {
    if (proto === target) return true;
    proto = Object.getPrototypeOf(proto);
  }
  
  return false;
}
```

**How it works:** Walk up the prototype chain. At each step, check if the current prototype equals `Constructor.prototype`. If yes → true. If chain ends (null) → false.

---

## Interview Q&A — My Model Answers

### Q1: Explain the prototype chain.

**Ideal Answer:**

- Every object in JavaScript has an internal link called `[[Prototype]]` (accessible via `__proto__` or `Object.getPrototypeOf()`) that points to another object called its prototype
- When you access a property on an object, JS first looks on the object itself. If not found, it follows the prototype link to search the prototype object
- This continues up the chain until the property is found or the chain ends at `null` (which is `Object.prototype.__proto__`)
- This chain-based lookup is how inheritance works in JavaScript
- A Dog instance can access methods defined on Animal.prototype because following the chain goes: instance → Dog.prototype → Animal.prototype → Object.prototype → null

### Q2: Difference between __proto__ and prototype?

**Ideal Answer:**

- They're completely different things, but the names are confusingly similar
- `__proto__` — exists on EVERY object and points to its prototype — the object it inherits from. It's the actual reference used during property lookup
- `prototype` — a property that ONLY exists on functions (specifically, functions that can be used as constructors). It holds the object that will become the `__proto__` of any instance created with `new`
- So when you do `new Person()`, JS does `instance.__proto__ = Person.prototype`. The function's `prototype` property becomes the instance's `__proto__`

### Q3: Is class real or syntactic sugar?

**Ideal Answer:**

- It's primarily syntactic sugar over prototypes
- Internally, a class is still a function with a prototype property, and instances still inherit via the prototype chain
- You can verify: `typeof MyClass === 'function'` and `MyClass.prototype` exists
- However, classes add some behaviors that aren't pure sugar:
  - Methods are non-enumerable by default
  - Class bodies run in strict mode
  - The class itself is in a TDZ (can't be used before declaration)
  - Calling without `new` throws
  - ES2022 added private fields with `#` that genuinely aren't possible with plain prototypes — they're enforced at the engine level
- So classes are syntactic sugar with some real additions, but the core inheritance mechanism is still prototypal

### Q4: How does `new` work?

**Ideal Answer:**

- When you call a function with `new`, four things happen:
  - A brand new empty object is created
  - The new object's internal prototype is set to the constructor's `prototype` property — so `obj.__proto__ = Constructor.prototype`
  - The constructor is called with `this` bound to the new object
  - The new object is returned automatically — unless the constructor explicitly returns another object, in which case that's returned instead
- This is what enables both property assignment on `this` and prototype-based method inheritance

### Q5: Why put methods on the prototype?

**Ideal Answer:**

- Two reasons: **memory efficiency** and **shared behavior**
- If you put methods inside the constructor with `this.method = function()`, every instance creates its own copy of that function — with a million instances, that's a million function objects — wasteful
- Putting the method on the prototype means there's ONE function shared by all instances
- They all access it via the prototype chain during lookup
- This is both more memory-efficient and makes it easier to update behavior — you change one place and all instances see the change
- The only time to put a method on an instance directly is if each instance needs its own bound version — for example, in React class components where event handlers were often bound in the constructor

---

## Key Takeaways

- Every object has `__proto__` pointing to its prototype
- Only FUNCTIONS have `prototype` (what instances inherit from)
- Property lookup walks up the prototype chain until found or null
- `class` is syntactic sugar (with a few additions)
- `new` creates object → links prototype → runs constructor → returns object
- Methods on `prototype` (shared) vs constructor (duplicated per instance)
- `instanceof` checks if `Constructor.prototype` is in the chain
- Chain always ends at `Object.prototype.__proto__ === null`

---

*Previous: [Day 3 — The `this` Keyword](../day-03/summary.md)*
*Next: [Day 5 — Event Loop](../day-05/summary.md)*
