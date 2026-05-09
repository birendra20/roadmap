# Reconciliation — React's Diffing Algorithm

## What is Reconciliation?

### Interview-Ready Definition

Reconciliation is **React's algorithm for comparing two Virtual DOM trees** (the previous render vs the new render) to determine the minimum number of operations needed to update the real DOM.

The naive approach to tree comparison is O(n³) — meaning for 1000 elements, you'd need 1 billion comparisons. React reduces this to **O(n)** by making two key assumptions:

1. **Two elements of different types will produce different trees** — don't bother comparing their children
2. **The developer can hint which child elements are stable across renders using `key` props**

These two assumptions let React diff a tree in a single pass (top to bottom, left to right) instead of doing expensive deep comparisons.

---

## The Three Rules of Reconciliation

### Rule 1: Different Element Types → Destroy and Rebuild

When React compares two trees and finds that the **root element type changed**, it tears down the entire old tree and builds the new one from scratch.

```jsx
// Before:
<div>
  <Counter />
</div>

// After:
<span>
  <Counter />
</span>
```

**What happens:**
- React sees `<div>` changed to `<span>`
- It **destroys** the entire old `<div>` and all its children (including `<Counter />`)
- The `<Counter />` component gets **unmounted** — its state is lost
- React builds a fresh `<span>` with a brand new `<Counter />` inside
- The new `<Counter />` mounts from scratch with initial state

**Why this matters in interviews:** This is why wrapping a component in a different container can unexpectedly reset its state. If you change a `<div>` to a `<section>`, all children lose their state.

---

### Rule 2: Same Element Type → Update Attributes, Keep the Node

When React finds two elements of the **same type**, it keeps the same DOM node and only updates the changed attributes.

```jsx
// Before:
<div className="old" title="stuff" />

// After:
<div className="new" title="stuff" />
```

**What happens:**
- React sees both are `<div>` — keeps the same DOM node
- Compares attributes: `className` changed from "old" to "new"
- Calls `domNode.className = "new"` — that's it
- `title` didn't change, so React doesn't touch it

**For style attributes:**

```jsx
// Before:
<div style={{ color: 'red', fontSize: '14px' }} />

// After:
<div style={{ color: 'blue', fontSize: '14px' }} />
```

- React only updates `color` to blue. It knows `fontSize` didn't change.

**For components of the same type:**

```jsx
// Before:
<UserCard name="Alice" age={25} />

// After:
<UserCard name="Bob" age={25} />
```

- React keeps the **same component instance** (state is preserved!)
- Passes new props (`name: "Bob"`)
- Triggers a re-render of `<UserCard />`
- The component's internal state (e.g., `useState`) survives

---

### Rule 3: Recursing on Children — Where Keys Come In

When React recurses on children of a DOM node, it walks both lists of children simultaneously and generates a mutation whenever there's a difference.

**Simple case — change at the end (works fine):**

```jsx
// Before:
<ul>
  <li>Apple</li>
  <li>Banana</li>
</ul>

// After:
<ul>
  <li>Apple</li>
  <li>Banana</li>
  <li>Cherry</li>   ← added at end
</ul>
```

React compares:
1. `<li>Apple</li>` vs `<li>Apple</li>` → same, skip
2. `<li>Banana</li>` vs `<li>Banana</li>` → same, skip
3. No old child vs `<li>Cherry</li>` → insert new node

✅ Efficient — only 1 DOM insertion.

---

**Problem case — insertion at the beginning (breaks without keys):**

```jsx
// Before:
<ul>
  <li>Apple</li>
  <li>Banana</li>
</ul>

// After:
<ul>
  <li>Cherry</li>   ← added at beginning
  <li>Apple</li>
  <li>Banana</li>
</ul>
```

Without keys, React compares by **position**:
1. Position 0: `<li>Apple</li>` vs `<li>Cherry</li>` → different text! Mutate DOM node.
2. Position 1: `<li>Banana</li>` vs `<li>Apple</li>` → different text! Mutate DOM node.
3. Position 2: nothing vs `<li>Banana</li>` → insert new node.

❌ React mutated ALL THREE nodes instead of just inserting one at the top. This is O(n) mutations instead of O(1).

**This is exactly why keys exist.**

---

## How Keys Fix This

```jsx
// Before:
<ul>
  <li key="apple">Apple</li>
  <li key="banana">Banana</li>
</ul>

// After:
<ul>
  <li key="cherry">Cherry</li>
  <li key="apple">Apple</li>
  <li key="banana">Banana</li>
</ul>
```

With keys, React doesn't compare by position. It compares by **key**:
- "cherry" → new key, doesn't exist in old tree → create new node
- "apple" → exists in old tree → reuse, just move it
- "banana" → exists in old tree → reuse, just move it

✅ Only 1 DOM insertion + 2 moves. Much more efficient.

---

## Why You Should NEVER Use Array Index as Key

```jsx
// ❌ BAD:
{items.map((item, index) => (
  <TodoItem key={index} item={item} />
))}
```

**The problem:** When you add/remove/reorder items, the indices shift, and React thinks different items are the same component.

**Example — deleting the first item:**

| Index | Before | After (first item deleted) |
|-------|--------|---------------------------|
| 0 | "Buy milk" | "Walk dog" ← React thinks this is the SAME component as "Buy milk" |
| 1 | "Walk dog" | "Read book" ← React thinks this is the SAME component as "Walk dog" |
| 2 | "Read book" | (removed) ← React removes this one |

React sees:
- key=0 still exists → update its props (changes "Buy milk" to "Walk dog")
- key=1 still exists → update its props (changes "Walk dog" to "Read book")
- key=2 is gone → unmount it

**Result:** React updated 2 components and removed the wrong one. If these components had internal state (like a checkbox "completed"), the state stays with the INDEX, not the item. So "Walk dog" inherits "Buy milk"'s checkbox state.

**✅ FIX: Use a stable, unique identifier:**

```jsx
{items.map((item) => (
  <TodoItem key={item.id} item={item} />
))}
```

---

## When Index as Key is Actually OK

It's acceptable ONLY when ALL of these are true:
1. The list is **static** (never reordered, filtered, or items added/removed)
2. Items have **no internal state** (no inputs, checkboxes, etc.)
3. Items have **no unique ID** available

In practice, this is rare. Default to unique IDs.

---

## Visual Summary: Reconciliation Decision Tree

```mermaid
graph TD
    A[Compare Old Node vs New Node] --> B{Same element type?}
    B -->|No| C[Destroy old tree completely<br/>Build new tree from scratch<br/>All child state is LOST]
    B -->|Yes| D{Is it a DOM element?}
    D -->|Yes - e.g. div, span| E[Keep same DOM node<br/>Update only changed attributes<br/>Recurse on children]
    D -->|No - it's a Component| F[Keep same instance<br/>Update props<br/>Trigger re-render<br/>State is PRESERVED]
    E --> G{Children have keys?}
    G -->|Yes| H[Match children by key<br/>Reuse/move existing nodes<br/>Only create truly new ones]
    G -->|No| I[Match children by position<br/>May mutate nodes unnecessarily<br/>Inefficient for insertions/reorders]
```

### What this diagram shows:
- **Starting point:** React compares each node in the old tree with the corresponding node in the new tree
- **First decision:** Are they the same type? If not, everything below is destroyed (expensive!)
- **If same type:** React preserves the node/instance and only updates what changed
- **For children:** Keys let React match children intelligently instead of by position
- **Key takeaway:** Same type = state preserved. Different type = state lost. Keys = efficient list updates.

---

## Interview Q&A

**Q: Explain React's reconciliation algorithm.**

**Ideal Answer (hit these points in order):**

1. "Reconciliation is how React diffs two Virtual DOM trees to find the minimum DOM updates needed."

2. "A naive tree diff is O(n³), but React makes it O(n) with two heuristics:"
   - "Elements of different types produce entirely different trees — React won't try to match their children"
   - "Keys let developers hint which children are stable across renders"

3. "The three rules are:"
   - "Different type → destroy old, build new (state lost)"
   - "Same type → keep node, update attributes, recurse on children (state preserved)"
   - "For child lists → use keys to match by identity instead of position"

4. "This is why keys matter — without them, inserting at the beginning of a list causes React to mutate every child instead of just inserting one."

---

**Q: Why shouldn't you use array index as key?**

**Ideal Answer:**

"When you use index as key and the list is reordered, items are added, or items are removed, the indices shift. React matches components by key, so it thinks a component at index 0 is the same component as before — but it's actually a different item now. This causes two problems:

1. **Performance** — React updates props on existing components instead of simply moving them
2. **Bugs** — If components have internal state (like form inputs or checkboxes), that state stays attached to the index, not the item. So after reordering, the wrong item has the wrong state.

The fix is to use a stable unique identifier like a database ID or UUID."

---

**Q: What happens to component state when its parent's element type changes?**

**Ideal Answer:**

"If a parent element changes type — say from `<div>` to `<section>` — React destroys the entire old subtree and rebuilds from scratch. All child components are unmounted and remounted, which means all their internal state (useState, useRef) is lost. This is actually a useful trick — if you want to force a component to reset its state, you can change its key, which makes React treat it as a completely new component."

---

*Previous: [Virtual DOM](./01-virtual-dom.md)*
*Next: [Keys Deep Dive — Patterns & Gotchas](./03-keys-deep-dive.md)*
