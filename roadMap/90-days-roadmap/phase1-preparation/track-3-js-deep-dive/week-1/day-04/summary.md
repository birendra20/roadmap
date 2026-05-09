# Week 1, Day 4 — Prototypes & Inheritance

## Topics Covered
1. [Prototypes & Inheritance](./01-prototypes-inheritance.md)

## Key Takeaways
- Every object has `__proto__` pointing to its prototype
- Only FUNCTIONS have `prototype` property (template for instances)
- Property lookup walks up the chain: obj → __proto__ → __proto__ → null
- `class` is syntactic sugar over prototype chain (with some additions)
- `new` = create object + link proto + run constructor + return
- Methods on prototype (shared) vs constructor (duplicated per instance)
- `instanceof` checks if `Constructor.prototype` is in the chain

## The Three Confusing Terms
| Term | What it is |
|------|-----------|
| `__proto__` | Every object has this — points to prototype |
| `Object.getPrototypeOf(obj)` | Modern way to read __proto__ |
| `prototype` | Only on functions — template for `new` instances |

## Practice Questions (Answer Later)
- 4 "predict the output" questions
- 3 "build it" implementations (Object.create, inheritance without class, instanceof)
- 5 interview Q&As

## Implementation Patterns to Memorize
- `Object.create` polyfill (temp constructor trick)
- Manual inheritance (call parent + Object.create + fix constructor)
- `instanceof` polyfill (walk chain, compare to Constructor.prototype)
- Restoring constructor after `Object.create`

---

*Previous: [Day 3 — The `this` Keyword](../day-03/summary.md)*
