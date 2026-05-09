# useMemo & useCallback — When They Actually Help

## What They Do

### useMemo — Memoizes a Computed Value

```jsx
const expensiveResult = useMemo(() => {
  return sortAndFilter(hugeArray, searchTerm);
}, [hugeArray, searchTerm]);
```

"Only re-compute this value if dependencies changed. Otherwise, return the cached result from last render."

### useCallback — Memoizes a Function Reference

```jsx
const handleClick = useCallback(() => {
  doSomething(id);
}, [id]);
```

"Only create a new function reference if dependencies changed. Otherwise, return the same function object from last render."

### The Relationship

```jsx
// These are IDENTICAL:
useCallback(fn, deps)
useMemo(() => fn, deps)
```

`useCallback` is syntactic sugar — it's `useMemo` specifically for functions.

---

## How They Work Internally

Both hooks are stored in the same linked list as useState/useRef. On each render:

1. React checks the dependency array using `Object.is()` (same as useEffect)
2. If ALL deps are the same → return cached value (skip computation)
3. If ANY dep changed → run the factory function → cache and return new value

```javascript
// Simplified internal logic for useMemo
function useMemo(factory, deps) {
  const hook = getCurrentHook(); // from the linked list
  
  if (hook.memoizedState !== null) {
    const [prevValue, prevDeps] = hook.memoizedState;
    
    // Compare each dep with Object.is
    if (depsAreSame(prevDeps, deps)) {
      return prevValue; // Cache hit — skip computation
    }
  }
  
  // Cache miss — run the factory
  const newValue = factory();
  hook.memoizedState = [newValue, deps];
  return newValue;
}
```

**The overhead:** Even when returning cached values, React still:
- Allocates the dependency array `[dep1, dep2]`
- Compares each dep with the previous one
- Looks up the hook in the linked list

This overhead is tiny, but it's NOT zero. For cheap computations, this overhead can exceed the cost of just re-computing.

---

## When They DON'T Help (Most of the Time)

### ❌ Simple/Cheap Calculations

```jsx
// ❌ USELESS: String concatenation is nanoseconds
const fullName = useMemo(() => `${firstName} ${lastName}`, [firstName, lastName]);
// The useMemo overhead (comparing deps, linked list lookup) costs MORE than the computation

// ❌ USELESS: Simple math
const total = useMemo(() => price * quantity, [price, quantity]);
// Multiplication is essentially free — don't memoize it

// ❌ USELESS: Creating a simple object for own use
const style = useMemo(() => ({ color: 'red', fontSize: 14 }), []);
// Unless this is passed to a React.memo child, it doesn't matter
```

### ❌ Function Not Passed to a Memoized Child

```jsx
function Parent() {
  // ❌ USELESS: button is a plain HTML element
  const handleClick = useCallback(() => {
    console.log('clicked');
  }, []);
  
  return <button onClick={handleClick}>Click</button>;
}
```

**Why useless?** When Parent re-renders, the `<button>` re-renders regardless (it's a child element). A stable function reference doesn't prevent anything here. `React.memo` is not involved.

### ❌ Wrapping Everything "Just in Case"

```jsx
// ❌ ANTI-PATTERN: Memoizing everything
function OverOptimized({ items }) {
  const length = useMemo(() => items.length, [items]); // 🤦 .length is O(1)
  const doubled = useMemo(() => length * 2, [length]); // 🤦 multiplication is free
  const handleClick = useCallback(() => alert(doubled), [doubled]); // 🤦 not passed to memo child
  
  return <button onClick={handleClick}>{doubled}</button>;
}
```

This adds 3x hook overhead for zero benefit. The code is harder to read AND slightly slower.

---

## When They DO Help (The Three Valid Cases)

### ✅ Case 1: Expensive Computation

```jsx
function ProductList({ products, filters }) {
  // ✅ Sorting/filtering 10,000 items is genuinely expensive
  const filteredProducts = useMemo(() => {
    console.log('Computing...'); // Only logs when deps change
    return products
      .filter(p => p.category === filters.category)
      .filter(p => p.price >= filters.minPrice)
      .sort((a, b) => a.price - b.price);
  }, [products, filters.category, filters.minPrice]);
  
  return filteredProducts.map(p => <ProductCard key={p.id} product={p} />);
}
```

**Rule of thumb:** If the computation takes more than ~1ms (sorting large arrays, complex math, tree traversals), memoize it. If it's under 1ms, don't bother.

### ✅ Case 2: Preventing Re-renders of React.memo Children

This is the most common VALID use case:

```jsx
// Step 1: Wrap expensive child in React.memo
const MemoizedChart = React.memo(function ExpensiveChart({ data, onClick }) {
  console.log('Chart rendered'); // Should only log when data/onClick actually change
  return <HeavyVisualization data={data} />;
});

// Step 2: Memoize the props you pass to it
function Dashboard() {
  const [count, setCount] = useState(0);
  const [chartData] = useState(generateLargeDataset());
  
  // ✅ Without this, every count change → new function ref → Chart re-renders
  const handleChartClick = useCallback((point) => {
    analytics.track('chart_click', point);
  }, []);
  
  // ✅ Without this, if chartData were computed, it'd be a new ref every render
  const processedData = useMemo(() => {
    return transformData(chartData);
  }, [chartData]);
  
  return (
    <>
      <p>Count: {count}</p>
      <button onClick={() => setCount(c => c + 1)}>+1</button>
      {/* Chart does NOT re-render when count changes ✅ */}
      <MemoizedChart data={processedData} onClick={handleChartClick} />
    </>
  );
}
```

**The chain:** `React.memo` on child + `useCallback`/`useMemo` on props = child skips re-render when parent re-renders for unrelated reasons.

**Without BOTH pieces, it doesn't work:**
- `React.memo` without stable props → still re-renders (new function/object ref every time)
- Stable props without `React.memo` → child re-renders anyway (memo isn't checking)

### ✅ Case 3: Stable Reference for useEffect Dependency

```jsx
// ❌ Without useCallback — effect runs every render (infinite loop risk!)
function SearchPage({ query }) {
  const fetchResults = () => fetch(`/api/search?q=${query}`);
  
  useEffect(() => {
    fetchResults();
  }, [fetchResults]); // New function every render → effect always re-runs!
}

// ✅ With useCallback — effect only re-runs when query changes
function SearchPage({ query }) {
  const fetchResults = useCallback(() => {
    return fetch(`/api/search?q=${query}`);
  }, [query]);
  
  useEffect(() => {
    fetchResults();
  }, [fetchResults]); // Stable ref — only changes when query changes ✅
}

// ✅✅ BETTER: Just move the function inside the effect
function SearchPage({ query }) {
  useEffect(() => {
    fetch(`/api/search?q=${query}`); // No need for useCallback at all
  }, [query]);
}
```

**Note:** Often the best fix is restructuring to avoid the dependency entirely (move function inside effect, or extract deps as primitives).

---

## The Decision Framework

```mermaid
graph TD
    A[Should I use useMemo/useCallback?] --> B{Is the computation expensive?<br/>More than ~1ms?}
    B -->|Yes| C[✅ useMemo]
    B -->|No| D{Is the value/function passed to<br/>a React.memo wrapped child?}
    D -->|Yes| E[✅ useMemo/useCallback]
    D -->|No| F{Is it used as a dependency<br/>in useEffect/useMemo?}
    F -->|Yes| G[✅ useCallback<br/>Or restructure to avoid]
    F -->|No| H[❌ Don't memoize<br/>You're adding overhead for nothing]
```

### Explanation:
- **Start** — ask if the computation itself is expensive
- **If expensive** → memoize to avoid re-computing on every render
- **If cheap** → ask if it's passed to a `React.memo` child
- **If passed to memo child** → memoize to keep the reference stable (prevent child re-render)
- **If not** → ask if it's a useEffect dependency
- **If it's a dep** → memoize for stability (or better: restructure)
- **If none of the above** → don't memoize. It's wasted overhead.

---

## React.memo — The Missing Piece

useMemo/useCallback are often useless WITHOUT `React.memo` on the child. Let's understand it:

```jsx
// React.memo = "Only re-render this component if its props actually changed"
const MemoizedComponent = React.memo(function MyComponent({ name, onClick }) {
  return <div onClick={onClick}>{name}</div>;
});

// React.memo with custom comparison
const MemoizedComponent = React.memo(
  function MyComponent({ data }) {
    return <ExpensiveRender data={data} />;
  },
  (prevProps, nextProps) => {
    // Return true to SKIP re-render, false to re-render
    return prevProps.data.id === nextProps.data.id;
  }
);
```

**How React.memo works:**
1. Before re-rendering, React shallow-compares previous props with new props
2. If ALL props are the same (by reference for objects/functions) → skip re-render
3. If ANY prop is different → re-render as normal

**This is why useCallback matters:** Without it, `onClick` is a new function reference every render → React.memo sees "different prop" → re-renders anyway.

---

## Profiling — Don't Guess, Measure

Before adding useMemo/useCallback, **profile first:**

### React DevTools Profiler

1. Open React DevTools → Profiler tab
2. Click Record → interact with your app → Stop
3. Look at:
   - **Flamegraph:** Which components rendered and how long each took
   - **Ranked:** Slowest components first
   - **"Why did this render?"** (enable in settings) — shows which props/state changed

### When to Optimize

| Profiler shows | Action |
|---------------|--------|
| Component renders in < 1ms | Don't optimize — it's already fast |
| Component renders in 1-16ms | Consider memoizing if it renders frequently |
| Component renders in > 16ms | Definitely optimize — it's dropping frames |
| Component re-renders but props didn't change | Wrap in React.memo + memoize props |

---

## Common Anti-Patterns

### Anti-Pattern 1: Memoizing Everything

```jsx
// ❌ "Performance-optimized" code that's actually slower
function OverEngineered({ user }) {
  const name = useMemo(() => user.name, [user.name]);
  const age = useMemo(() => user.age, [user.age]);
  const greeting = useMemo(() => `Hello ${name}`, [name]);
  const handleClick = useCallback(() => alert(greeting), [greeting]);
  
  return <div onClick={handleClick}>{greeting}, age {age}</div>;
}

// ✅ Just write it normally
function Simple({ user }) {
  const greeting = `Hello ${user.name}`;
  return <div onClick={() => alert(greeting)}>{greeting}, age {user.age}</div>;
}
```

### Anti-Pattern 2: useMemo with Empty Deps for Constants

```jsx
// ❌ Unnecessary — just define it outside the component
const options = useMemo(() => ['apple', 'banana', 'cherry'], []);

// ✅ Move constants outside
const OPTIONS = ['apple', 'banana', 'cherry'];
function MyComponent() {
  // Use OPTIONS directly — it's already a stable reference
}
```

### Anti-Pattern 3: useCallback Without React.memo on Child

```jsx
// ❌ useCallback does nothing here — Child isn't memoized
function Parent() {
  const handleClick = useCallback(() => { /* ... */ }, []);
  return <Child onClick={handleClick} />; // Child re-renders anyway!
}

// ✅ Need BOTH pieces
const MemoChild = React.memo(Child);
function Parent() {
  const handleClick = useCallback(() => { /* ... */ }, []);
  return <MemoChild onClick={handleClick} />; // Now it works ✅
}
```

---

## Summary Table

| Hook | What it memoizes | Use when |
|------|-----------------|----------|
| `useMemo` | A computed value | Expensive computation OR stable object/array for memo child |
| `useCallback` | A function reference | Function passed to React.memo child OR used as useEffect dep |
| `React.memo` | A component's render | Component is expensive AND parent re-renders often with same props |

**The trio works together:**
- `React.memo` on the child (checks if props changed)
- `useCallback` on function props (keeps reference stable)
- `useMemo` on object/array props (keeps reference stable)

Remove any one piece and the optimization breaks.

---

## Interview Q&A

**Q: What's the difference between useMemo and useCallback?**

**Ideal Answer:**

"useMemo memoizes a computed VALUE — it caches the result of a function and only re-computes when dependencies change. useCallback memoizes a FUNCTION REFERENCE — it returns the same function object across renders unless dependencies change.

In fact, `useCallback(fn, deps)` is equivalent to `useMemo(() => fn, deps)`. useCallback is just syntactic sugar for the common case of memoizing functions.

The key point is: both are optimizations for specific scenarios. useMemo prevents expensive re-computation. useCallback prevents unnecessary re-renders of React.memo children that receive the function as a prop. Without React.memo on the child, useCallback alone does nothing useful."

---

**Q: When should you NOT use useMemo/useCallback?**

**Ideal Answer:**

"Most of the time, actually. These hooks add overhead — dependency array allocation, comparison logic, linked list lookup. For cheap computations like string concatenation or simple math, the memoization overhead exceeds the computation cost.

I don't use them when:
1. The computation is trivial (under 1ms)
2. The value isn't passed to a React.memo wrapped child
3. The function isn't used as a useEffect dependency

I only reach for them when profiling shows a genuine performance problem — an expensive computation running too often, or a memoized child re-rendering unnecessarily because of unstable prop references."

---

**Q: How do useMemo, useCallback, and React.memo work together?**

**Ideal Answer:**

"They form a chain. React.memo on a child component tells React to skip re-rendering if props haven't changed. But 'haven't changed' means reference equality for objects and functions. Without useMemo/useCallback, every parent re-render creates new object/function references, so React.memo always sees 'different' props and re-renders anyway.

The pattern is: React.memo on the child + useCallback for function props + useMemo for object/array props. All three pieces are needed. Remove React.memo and the stable references are pointless. Remove useCallback/useMemo and React.memo can't detect that props are the same.

I think of it as: React.memo is the gate, and useMemo/useCallback are what keep the gate closed."

---

**Q: How would you decide whether to add memoization to a component?**

**Ideal Answer:**

"I'd profile first using React DevTools Profiler. I look at:
1. How long does this component take to render? (If under 1ms, don't bother)
2. How often does it re-render? (If rarely, don't bother)
3. Are the re-renders caused by unchanged props from a parent? (If yes, React.memo helps)

Then I apply the minimum optimization needed. If a child is expensive and re-renders due to parent state changes that don't affect it, I wrap it in React.memo and memoize the props it receives. I never memoize everything 'just in case' — that adds code complexity and maintenance burden for no measurable benefit."

---

*Back to: [Day 6 Summary](./summary.md)*
