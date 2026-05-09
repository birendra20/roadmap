# Week 4, Day 1 — Event Delegation & Propagation

## Interview-Ready Definition

**Event propagation** is the mechanism by which DOM events travel through the document tree in three phases: **Capturing** (top-down, from window to target), **Target** (the element that triggered the event), and **Bubbling** (bottom-up, from target back to window). By default, event listeners fire during the bubbling phase.

**Event delegation** is a pattern where you attach a SINGLE event listener to a parent element instead of individual listeners on each child. When a child event bubbles up to the parent, you check `event.target` to determine which child was clicked. This is more performant (fewer listeners), works with dynamically added elements, and reduces memory usage.

## Key Concepts

### The Three Phases

```
Window → Document → <html> → <body> → <div> → <button>  (CAPTURING ↓)
                                                          (TARGET)
Window ← Document ← <html> ← <body> ← <div> ← <button>  (BUBBLING ↑)
```

### Stopping Propagation

```javascript
event.stopPropagation();          // Stops event from going further (up or down)
event.stopImmediatePropagation(); // Stops + prevents other listeners on SAME element
event.preventDefault();            // Prevents default browser action (NOT propagation)
```

### Event Delegation Pattern

```javascript
// ❌ Bad: listener on every item (100 items = 100 listeners)
document.querySelectorAll('.item').forEach(item => {
  item.addEventListener('click', handleClick);
});

// ✅ Good: ONE listener on parent (handles all items, including future ones)
document.getElementById('list').addEventListener('click', (e) => {
  const item = e.target.closest('.item');  // find the clicked item
  if (!item) return;                       // clicked outside any item
  handleClick(item);
});
```

### Why `closest()` Instead of `e.target`

```html
<li class="item">
  <span class="icon">🎯</span>
  <span class="text">Click me</span>
</li>
```

If user clicks the icon, `e.target` is `<span class="icon">`, NOT `<li class="item">`. Using `e.target.closest('.item')` walks UP from the target to find the matching ancestor.

## Key Points
- Default: listeners fire during BUBBLING (bottom-up)
- `addEventListener(event, fn, true)` or `{ capture: true }` → fires during CAPTURING
- `stopPropagation` stops travel; `preventDefault` stops default action (different!)
- Delegation: ONE parent listener + `e.target.closest()` for matching
- Delegation works with dynamically added elements (no re-binding needed)
- Performance: 1 listener vs N listeners for N items

## Practice
- Build a todo list using ONLY event delegation on the parent `<ul>`
- Explain the difference between stopPropagation and preventDefault
- Explain capturing vs bubbling with a diagram
