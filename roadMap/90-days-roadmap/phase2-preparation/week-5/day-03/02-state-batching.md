# State Batching — React 17 vs React 18

## What is Batching?

### Interview-Ready Definition

Batching means React **groups multiple setState calls into a single re-render** instead of re-rendering after each individual setState. This is a performance optimization — instead of rendering 3 times for 3 state changes, React renders once with all 3 changes applied.

---

## React 17 Batching — Only Inside Event Handlers

In React 17, batching ONLY worked inside **React synthetic event handlers**. Anywhere else, each setState triggered its own re-render.

### ✅ Batched (1 re-render)

```jsx
// React event handler — React controls the execution context
function handleClick() {
  setCount(1);      // queued
  setName('Bob');   // queued
  setIsOpen(true);  // queued
  // React batches → ONE re-render with all 3 changes
}
```

### ❌ NOT Batched in React 17 (3 separate re-renders!)

```jsx
// setTimeout — outside React's control
setTimeout(() => {
  setCount(1);    // re-render 1 → DOM updates
  setName('Bob'); // re-render 2 → DOM updates
  setIsOpen(true); // re-render 3 → DOM updates
}, 1000);

// Promise callback — outside React's control
fetch('/api/data').then(() => {
  setCount(1);    // re-render 1
  setName('Bob'); // re-render 2
});

// Native DOM event listener — outside React's control
document.getElementById('btn').addEventListener('click', () => {
  setCount(1);    // re-render 1
  setName('Bob'); // re-render 2
});
```

### Why Did React 17 Only Batch in Event Handlers?

React 17 used a synchronous execution model. It could only batch when IT controlled the call stack — meaning inside its own event system. In setTimeout/promises/native events, React had already "finished" its work, so each setState was processed independently.

---

## React 18 — Automatic Batching Everywhere

React 18 introduced **automatic batching** using the new concurrent renderer (createRoot). ALL setState calls are batched regardless of where they're called.

### ✅ ALL of these are now batched (1 re-render each)

```jsx
// setTimeout — NOW BATCHED ✅
setTimeout(() => {
  setCount(1);
  setName('Bob');
  // ONE re-render
}, 1000);

// Promise — NOW BATCHED ✅
fetch('/api/data').then(() => {
  setCount(1);
  setName('Bob');
  // ONE re-render
});

// Native event — NOW BATCHED ✅
document.getElementById('btn').addEventListener('click', () => {
  setCount(1);
  setName('Bob');
  // ONE re-render
});

// Even inside async/await — BATCHED ✅
async function handleSubmit() {
  const data = await fetch('/api');
  setCount(1);
  setName('Bob');
  // ONE re-render
}
```

### How React 18 Achieves This

React 18's scheduler doesn't process updates synchronously. Instead, it always queues updates and processes them in the next microtask. This means no matter WHERE setState is called, React can collect all pending updates before rendering.

---

## Comparison Table

| Scenario | React 17 | React 18 |
|----------|----------|----------|
| Inside React event handler | ✅ Batched (1 render) | ✅ Batched (1 render) |
| Inside setTimeout | ❌ Not batched (N renders) | ✅ Batched (1 render) |
| Inside Promise.then | ❌ Not batched (N renders) | ✅ Batched (1 render) |
| Inside native event listener | ❌ Not batched (N renders) | ✅ Batched (1 render) |
| Inside async/await | ❌ Not batched (N renders) | ✅ Batched (1 render) |

**Requirement for React 18 batching:** You must use `createRoot` (not the legacy `ReactDOM.render`).

```jsx
// ✅ React 18 — enables automatic batching
import { createRoot } from 'react-dom/client';
const root = createRoot(document.getElementById('root'));
root.render(<App />);

// ❌ Legacy — still behaves like React 17
import ReactDOM from 'react-dom';
ReactDOM.render(<App />, document.getElementById('root'));
```

---

## Opting OUT of Batching — flushSync

Sometimes you NEED React to update the DOM immediately between state changes (rare, but it happens).

```jsx
import { flushSync } from 'react-dom';

function handleClick() {
  flushSync(() => {
    setCount(1);
  });
  // DOM is updated RIGHT HERE — count is 1 on screen
  // You can now read from the DOM (e.g., measure element height)
  
  flushSync(() => {
    setName('Bob');
  });
  // DOM is updated RIGHT HERE — name is Bob on screen
}
```

### When to Use flushSync

| Use Case | Why |
|----------|-----|
| Need to measure DOM between updates | e.g., get element height after expanding, before animating |
| Third-party library integration | Library expects DOM to be updated synchronously |
| Scroll position management | Need to scroll to element that was just rendered |

**Rule:** If you're reaching for `flushSync`, you probably have a design issue. It's an escape hatch, not a pattern.

---

## Practical Example — Seeing Batching in Action

```jsx
function BatchingDemo() {
  const [count, setCount] = useState(0);
  const [flag, setFlag] = useState(false);
  
  console.log('🔄 Rendered! count:', count, 'flag:', flag);
  
  // BATCHED — you'll see ONE "Rendered!" log
  function handleClick() {
    setCount(c => c + 1);
    setFlag(f => !f);
    // Only 1 render, not 2
  }
  
  // In React 17 this would cause 2 renders
  // In React 18 this causes 1 render
  function handleAsync() {
    setTimeout(() => {
      setCount(c => c + 1);
      setFlag(f => !f);
      // React 17: 2 logs (2 renders)
      // React 18: 1 log (1 render)
    }, 0);
  }
  
  return (
    <>
      <button onClick={handleClick}>Sync Update</button>
      <button onClick={handleAsync}>Async Update</button>
    </>
  );
}
```

---

## Interview Q&A

**Q: What is state batching in React?**

**Ideal Answer:**

- **Batching** is React's optimization where multiple setState calls are grouped into a single re-render instead of triggering separate re-renders for each call
- In React 17, this only worked inside React event handlers — setState calls in setTimeout, promises, or native events each triggered their own render
- React 18 introduced **automatic batching** that works everywhere, regardless of the execution context, as long as you use `createRoot`
- If you need to opt out and force an immediate DOM update between state changes, you can use `flushSync` from react-dom

---

**Q: Why does React batch state updates?**

**Ideal Answer:**

- Performance
- If you have 3 setState calls in a handler, without batching React would: render → commit → paint → render → commit → paint → render → commit → paint — that's 3 full render cycles
- With batching, React collects all 3 updates, processes them together, and does one render → commit → paint cycle
- This avoids unnecessary intermediate DOM states that the user would never even see, and reduces layout thrashing

---

**Q: How would you force React to NOT batch updates?**

**Ideal Answer:**

- Use `flushSync` from react-dom
- Wrapping a setState call in `flushSync` forces React to synchronously process that update and commit to the DOM before continuing
- Useful when you need to read from the DOM between updates — for example, measuring an element's height after a state change causes it to expand
- But it's an escape hatch — using it frequently usually indicates a design problem

---

**Q: What's the difference between React 17 and React 18 batching?**

**Ideal Answer:**

- In **React 17**, batching only worked inside React's synthetic event handlers because React controlled the execution context there. In setTimeout, promises, native events, or any async callback, each setState triggered its own synchronous re-render
- In **React 18**, automatic batching works in ALL contexts — setTimeout, promises, native events, async/await — because the new concurrent renderer always queues updates and processes them together in the next microtask
- The only requirement is using `createRoot` instead of the legacy `ReactDOM.render`

---

*Previous: [useState Internals](./01-usestate-internals.md)*
*Back to: [Day 3 Summary](./summary.md)*
