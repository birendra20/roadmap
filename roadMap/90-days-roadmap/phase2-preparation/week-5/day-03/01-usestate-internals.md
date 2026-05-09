# useState Internals & Rules of Hooks

## How useState Works Internally — The Linked List

### Interview-Ready Definition

React stores all hooks for a component as a **linked list** attached to the component's fiber node. Each time your component renders, React walks this list **in order** — the first `useState` call gets the first hook node, the second call gets the second node, and so on. React identifies hooks purely by their **call order**, not by any name or key.

### The Internal Structure

When you write:

```jsx
function Counter() {
  const [count, setCount] = useState(0);
  const [name, setName] = useState('Birendra');
  const [isOpen, setIsOpen] = useState(false);
}
```

React internally creates this linked list on the fiber:

```
Fiber (Counter)
  └── memoizedState ──→ Hook 1 (count: 0)
                              └── next ──→ Hook 2 (name: 'Birendra')
                                                └── next ──→ Hook 3 (isOpen: false)
                                                                  └── next ──→ null
```

```mermaid
graph LR
    F[Fiber Node<br/>memoizedState] --> H1[Hook 1<br/>state: 0<br/>queue: updateQueue]
    H1 --> H2[Hook 2<br/>state: 'Birendra'<br/>queue: updateQueue]
    H2 --> H3[Hook 3<br/>state: false<br/>queue: updateQueue]
    H3 --> NULL[null]
```

### Explanation of the diagram:
- **Fiber Node** — the component's internal representation, holds a pointer to the first hook
- **Each Hook Node** — stores the current state value and an update queue (for pending setState calls)
- **`next` pointer** — links to the next hook in the chain
- **Order matters** — React walks this list sequentially on every render. First useState call = Hook 1, second = Hook 2, etc.

---

## Why Conditional Hooks Break Everything

### The Broken Code

```jsx
function Broken() {
  const [count, setCount] = useState(0);
  
  if (count > 0) {
    const [name, setName] = useState('test'); // ❌ CONDITIONAL HOOK
  }
  
  const [isOpen, setIsOpen] = useState(false);
}
```

### What Happens — Step by Step

**First render (count = 0):**

| Call # | Hook | Gets linked list node | Value |
|--------|------|----------------------|-------|
| 1 | `useState(0)` | Hook 1 | count = 0 ✅ |
| 2 | `useState(false)` | Hook 2 | isOpen = false ✅ |

The `if` is false → middle useState doesn't run. React sees 2 hooks.

**Second render (count = 1, after setCount(1)):**

| Call # | Hook | Gets linked list node | Expected | Actual value stored |
|--------|------|----------------------|----------|-------------------|
| 1 | `useState(0)` | Hook 1 | count | count = 1 ✅ |
| 2 | `useState('test')` | Hook 2 | name | **isOpen = false** 💥 |
| 3 | `useState(false)` | Hook 3 | isOpen | **doesn't exist** 💥 |

The `if` is now true → conditional useState runs. But React still walks the same linked list in order:
- Call 2 grabs Hook 2, which stored `isOpen`'s value — **wrong data!**
- Call 3 tries to grab Hook 3, which doesn't exist — **crash!**

### The Root Cause

React has NO way to identify hooks by name. It only knows: "the Nth useState call gets the Nth hook node." If the number or order of calls changes between renders, the entire linked list gets misaligned.

---

## The Rules of Hooks — Now They Make Sense

| Rule | Why (linked list reason) |
|------|--------------------------|
| Don't call hooks inside `if/else` | Condition might change → hook count changes between renders |
| Don't call hooks inside loops | Iteration count might change → hook count changes |
| Don't call hooks inside nested functions | They might not execute every render |
| Only call hooks at the **top level** | Guarantees identical order on every single render |
| Only call hooks from React function components or custom hooks | Regular JS functions don't have a fiber node to attach the linked list to |

**These aren't arbitrary rules. They're a direct consequence of the linked list implementation.**

---

## What Happens When You Call setState

### The Flow

```mermaid
graph TD
    A[setCount 5] --> B[Create update object<br/>action: 5, next: null]
    B --> C[Attach to hook's update queue]
    C --> D[Schedule re-render<br/>mark fiber with priority lanes]
    D --> E[... later, Render Phase starts ...]
    E --> F[Process update queue<br/>current: 0 → apply action → new: 5]
    F --> G[Component function runs again<br/>useState returns 5, setCount]
```

### Explanation:
- **setState doesn't change state immediately** — it creates an "update object" and enqueues it
- **Scheduling** — React marks the fiber as needing work and assigns priority
- **Processing** — During the next Render Phase, React processes the queue and calculates new state
- **Re-render** — Component function runs again, useState returns the new value

### Why This Matters — The Closure Trap

```jsx
const [count, setCount] = useState(0);

function handleClick() {
  setCount(1);
  console.log(count); // ⚠️ Still 0! Not 1!
}
```

**Why?** `count` is a **closure** — it captured the value at the time the component last rendered. `setCount` doesn't mutate the existing variable; it schedules a new render where `useState` will return the updated value.

**Mental model:** Think of each render as a "snapshot." Within one snapshot, all values are frozen. `setState` requests a NEW snapshot with different values.

---

## The Classic Interview Puzzle

```jsx
function Counter() {
  const [count, setCount] = useState(0);
  
  const handleClick = () => {
    setCount(count + 1);
    setCount(count + 1);
    setCount(count + 1);
    // What is count after click?
  };
}
```

### Answer: count becomes 1, NOT 3.

**Why?** All three calls read the SAME `count` value from the closure (0). Each enqueues: "set state to 0 + 1 = 1". React processes the queue: 1, 1, 1 → final state = 1.

### The Fix — Functional Updates

```jsx
const handleClick = () => {
  setCount(prev => prev + 1);  // 0 → 1
  setCount(prev => prev + 1);  // 1 → 2
  setCount(prev => prev + 1);  // 2 → 3
  // count becomes 3 ✅
};
```

**Why this works:** With functional updates, each updater function receives the **latest pending state** (not the closure value). React processes the queue sequentially: `fn(0)=1`, `fn(1)=2`, `fn(2)=3`.

### When to Use Which

| Pattern | Use when |
|---------|----------|
| `setState(newValue)` | New state doesn't depend on previous state (e.g., `setName('Bob')`) |
| `setState(prev => ...)` | New state is derived from previous state (e.g., incrementing, toggling, appending to array) |

**Rule of thumb:** If your new state calculation uses the current state variable, use the functional form.

---

## Interview Q&A

**Q: How does useState work internally?**

**Ideal Answer:**

"React stores hooks as a linked list on the component's fiber node. Each useState call corresponds to a node in this list, identified purely by call order — not by name or key. On every render, React walks the list sequentially: first useState call gets the first node, second gets the second, and so on.

When you call the setter function, React doesn't update state immediately. It creates an update object, enqueues it on that hook's update queue, and schedules a re-render. During the next Render Phase, React processes the queue to calculate the new state, then runs the component function again where useState returns the updated value.

This linked list design is exactly why hooks have rules — if you put a hook inside a condition, the call order can change between renders, causing React to read the wrong hook's data."

---

**Q: Why can't you call hooks inside conditions or loops?**

**Ideal Answer:**

"Because React identifies hooks by their call ORDER, not by name. Hooks are stored as a linked list on the fiber — first call maps to first node, second to second, etc. If you put a hook inside a condition that's sometimes true and sometimes false, the number of hook calls changes between renders. This shifts the entire linked list alignment — React grabs the wrong hook's state for subsequent calls, causing bugs or crashes."

---

**Q: What's the difference between `setState(value)` and `setState(prev => newValue)`?**

**Ideal Answer:**

"With `setState(value)`, you're passing a concrete value that was calculated using the state variable from the current closure. If you call it multiple times in the same event handler, each call reads the same stale closure value.

With `setState(prev => newValue)`, you're passing an updater function. React calls this function with the latest pending state — including any updates that were enqueued earlier in the same batch. This is why `setState(prev => prev + 1)` three times gives you +3, while `setState(count + 1)` three times gives you +1.

Use the functional form whenever the new state depends on the previous state."

---

*Next: [State Batching — React 17 vs 18](./02-state-batching.md)*
