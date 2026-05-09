# React Performance Profiling & Optimization — Full Guide

## The Mindset: Measure, Don't Guess

> "Premature optimization is the root of all evil" — Donald Knuth

**Rule:** Never optimize without profiling first. Your intuition about what's slow is usually wrong. The Profiler tells you exactly where time is spent.

---

## React DevTools Profiler — Complete Guide

### Setup

1. Install [React DevTools](https://chrome.google.com/webstore/detail/react-developer-tools/) browser extension
2. Open DevTools → **Profiler** tab
3. Settings (gear icon) → ✅ "Record why each component rendered"
4. Settings → ✅ "Highlight updates when components render"

### Recording a Profile

1. Click **Record** (blue circle)
2. Perform the interaction you want to analyze (click button, type in input, navigate)
3. Click **Stop**
4. Analyze the results

### Three Views Explained

#### 1. Flamegraph

```
┌─────────────────────────────────────────────────┐
│ App (2.1ms)                                      │
├──────────────────────┬──────────────────────────┤
│ Header (0.3ms)       │ Main (1.8ms)             │
│ (did not render)     ├────────────┬─────────────┤
│                      │ Sidebar    │ Content     │
│                      │ (0.2ms)    │ (1.5ms)     │
│                      │            ├──────┬──────┤
│                      │            │List  │Chart │
│                      │            │0.4ms │1.1ms │
└──────────────────────┴────────────┴──────┴──────┘
```

- **Width** = render time (wider = slower)
- **Color** = relative time (yellow/red = slow, blue/green = fast, gray = didn't render)
- **Gray bars** = components that did NOT render (good! means React.memo or no state change)

#### 2. Ranked View

Shows components sorted by render time (slowest first):

```
1. Chart         — 1.1ms  ← investigate this first
2. List          — 0.4ms
3. Header        — 0.3ms
4. Sidebar       — 0.2ms
```

#### 3. "Why did this render?" (Most Useful)

For each component that rendered, shows the REASON:

| Reason | What it means | Fix |
|--------|--------------|-----|
| "State changed" | This component's own state updated | Expected — probably fine |
| "Props changed: onClick, data" | Parent passed new prop references | useCallback/useMemo on parent |
| "Parent rendered" | Parent re-rendered, this component has no memo | Add React.memo if expensive |
| "Context changed" | A consumed context value changed | Split context or use selector library |
| "Hooks changed: [3]" | A hook (index 3) returned different value | Check which hook, memoize if needed |

---

## Identifying Performance Problems

### Step 1: Is There Actually a Problem?

| Render time | Verdict |
|-------------|---------|
| < 1ms | ✅ Fast — don't touch it |
| 1-5ms | ⚠️ Fine unless it renders 60x/second (animation) |
| 5-16ms | 🟡 Concerning if frequent — may drop frames |
| > 16ms | 🔴 Definitely optimize — dropping frames at 60fps |

**16ms = your budget per frame at 60fps.** If a single component takes 16ms+ to render, the UI will jank.

### Step 2: Why Is It Slow?

Common causes (in order of frequency):

#### Cause 1: Unnecessary Re-renders (80% of issues)

```jsx
// ❌ Parent re-renders → ExpensiveChild re-renders for NO reason
function Parent() {
  const [count, setCount] = useState(0);
  
  return (
    <div>
      <button onClick={() => setCount(c => c + 1)}>Count: {count}</button>
      <ExpensiveChild /> {/* Re-renders every time count changes! */}
    </div>
  );
}

function ExpensiveChild() {
  // Imagine this does heavy computation or renders 1000 items
  return <div>{/* ... */}</div>;
}
```

**How to detect:** Profiler shows ExpensiveChild rendered with reason "Parent rendered" — but its props didn't change.

**Fix:**

```jsx
const ExpensiveChild = React.memo(function ExpensiveChild() {
  return <div>{/* ... */}</div>;
});
// Now it only re-renders if its props actually change
```

#### Cause 2: Unstable Props (New References Every Render)

```jsx
// ❌ Even with React.memo, child re-renders because onClick is new every render
function Parent() {
  const [count, setCount] = useState(0);
  
  const handleClick = () => console.log('clicked'); // NEW function every render!
  const config = { theme: 'dark', size: 'lg' };    // NEW object every render!
  
  return <MemoizedChild onClick={handleClick} config={config} />;
}
```

**How to detect:** Profiler shows "Props changed: onClick, config" — but the VALUES are the same, just new references.

**Fix:**

```jsx
function Parent() {
  const [count, setCount] = useState(0);
  
  const handleClick = useCallback(() => console.log('clicked'), []);
  const config = useMemo(() => ({ theme: 'dark', size: 'lg' }), []);
  
  return <MemoizedChild onClick={handleClick} config={config} />;
}
```

#### Cause 3: Expensive Computation in Render

```jsx
// ❌ Sorts 10,000 items on EVERY render (even if products didn't change)
function ProductList({ products, sortBy, searchTerm }) {
  const filtered = products
    .filter(p => p.name.includes(searchTerm))
    .sort((a, b) => a[sortBy] - b[sortBy]); // O(n log n) every render!
  
  return filtered.map(p => <ProductCard key={p.id} product={p} />);
}
```

**How to detect:** Profiler shows this component takes 5-20ms. The computation itself is the bottleneck.

**Fix:**

```jsx
function ProductList({ products, sortBy, searchTerm }) {
  const filtered = useMemo(() => {
    return products
      .filter(p => p.name.includes(searchTerm))
      .sort((a, b) => a[sortBy] - b[sortBy]);
  }, [products, sortBy, searchTerm]); // Only recompute when inputs change
  
  return filtered.map(p => <ProductCard key={p.id} product={p} />);
}
```

#### Cause 4: Too Many DOM Nodes (Large Lists)

```jsx
// ❌ Renders 10,000 DOM nodes — browser struggles with layout/paint
function ChatHistory({ messages }) {
  return (
    <div>
      {messages.map(msg => (
        <MessageBubble key={msg.id} message={msg} />
      ))}
    </div>
  );
}
```

**How to detect:** Chrome DevTools Performance tab shows long "Layout" and "Paint" times. React renders fast, but the browser can't handle 10K DOM nodes.

**Fix: Virtualization**

```jsx
import { FixedSizeList } from 'react-window';

function ChatHistory({ messages }) {
  const Row = ({ index, style }) => (
    <div style={style}>
      <MessageBubble message={messages[index]} />
    </div>
  );

  return (
    <FixedSizeList
      height={600}
      itemCount={messages.length}
      itemSize={80}
      width="100%"
    >
      {Row}
    </FixedSizeList>
  );
}
// Only ~8-10 DOM nodes rendered at a time!
```

---

## Virtualization Deep Dive

### When to Virtualize

| List size | Virtualize? |
|-----------|------------|
| < 100 items | ❌ No — DOM handles it fine |
| 100-500 items | Maybe — profile first |
| 500-1000 items | 🟡 Probably yes |
| > 1000 items | ✅ Definitely yes |

### Libraries

| Library | Best for |
|---------|----------|
| react-window | Simple lists/grids, small bundle (6KB) |
| react-virtuoso | Variable height items, grouped lists, chat UIs |
| @tanstack/virtual | Framework-agnostic, headless (you control rendering) |

### Variable Height Items (react-virtuoso)

```jsx
import { Virtuoso } from 'react-virtuoso';

function MessageList({ messages }) {
  return (
    <Virtuoso
      data={messages}
      itemContent={(index, message) => (
        <MessageBubble message={message} />
        // Each message can be different height — Virtuoso handles it
      )}
      followOutput="smooth" // Auto-scroll to bottom on new messages
      initialTopMostItemIndex={messages.length - 1} // Start at bottom
    />
  );
}
```

---

## Chrome DevTools Performance Tab

For issues BEYOND React (browser layout, paint, network):

### What to Look For

| Metric | What it means | Target |
|--------|--------------|--------|
| Long Tasks (> 50ms) | Main thread blocked — UI frozen | None |
| Layout Shift | Elements moving after render | CLS < 0.1 |
| Largest Contentful Paint | When main content is visible | LCP < 2.5s |
| First Input Delay | Time until first interaction works | FID < 100ms |
| Total Blocking Time | Sum of long tasks during load | TBT < 200ms |

### Recording

1. DevTools → Performance tab
2. Click Record → interact → Stop
3. Look for:
   - Red bars at top = dropped frames
   - Yellow blocks = JavaScript execution
   - Purple blocks = Layout/Reflow
   - Green blocks = Paint

---

## Performance Optimization Patterns

### Pattern 1: Debounce Expensive Updates

```jsx
function SearchPage() {
  const [query, setQuery] = useState('');
  const debouncedQuery = useDebounce(query, 300);
  
  // Expensive filtering only runs after user stops typing
  const results = useMemo(() => {
    return filterLargeDataset(data, debouncedQuery);
  }, [data, debouncedQuery]);
  
  return (
    <div>
      <input value={query} onChange={e => setQuery(e.target.value)} />
      <ResultsList results={results} />
    </div>
  );
}
```

### Pattern 2: Defer Non-Critical Updates (startTransition)

```jsx
function FilterableList({ items }) {
  const [filter, setFilter] = useState('');
  const [filteredItems, setFilteredItems] = useState(items);
  
  function handleChange(e) {
    const value = e.target.value;
    setFilter(value); // HIGH priority — update input immediately
    
    startTransition(() => {
      // LOW priority — can be interrupted if user keeps typing
      setFilteredItems(items.filter(item => item.name.includes(value)));
    });
  }
  
  return (
    <div>
      <input value={filter} onChange={handleChange} />
      {isPending && <Spinner />}
      <List items={filteredItems} />
    </div>
  );
}
```

### Pattern 3: Lazy Load Below-the-Fold

```jsx
function ProductPage() {
  return (
    <div>
      {/* Above the fold — loads immediately */}
      <ProductHero />
      <ProductDetails />
      <AddToCart />
      
      {/* Below the fold — loads when scrolled into view */}
      <Suspense fallback={<ReviewsSkeleton />}>
        <LazyReviews />
      </Suspense>
      <Suspense fallback={<RecommendationsSkeleton />}>
        <LazyRecommendations />
      </Suspense>
    </div>
  );
}
```

### Pattern 4: Windowing with Intersection Observer

```jsx
function InfiniteList({ fetchMore }) {
  const [items, setItems] = useState([]);
  const sentinelRef = useRef(null);
  
  const entry = useIntersectionObserver(sentinelRef, { rootMargin: '200px' });
  
  useEffect(() => {
    if (entry?.isIntersecting) {
      fetchMore().then(newItems => {
        setItems(prev => [...prev, ...newItems]);
      });
    }
  }, [entry?.isIntersecting]);
  
  return (
    <div>
      {items.map(item => <Card key={item.id} item={item} />)}
      <div ref={sentinelRef} /> {/* Invisible trigger */}
    </div>
  );
}
```

---

## The Complete Optimization Checklist

### Before Optimizing
- [ ] Profile with React DevTools Profiler
- [ ] Identify the actual bottleneck (don't guess)
- [ ] Confirm it's causing a user-visible problem

### Render Optimization
- [ ] `React.memo` on expensive children that re-render with same props
- [ ] `useCallback` for function props passed to memoized children
- [ ] `useMemo` for expensive computations (> 1ms)
- [ ] `useMemo` for object/array props passed to memoized children
- [ ] Split Context by change frequency
- [ ] `startTransition` for non-urgent updates

### DOM Optimization
- [ ] Virtualize lists > 500 items (react-window, react-virtuoso)
- [ ] Lazy load below-the-fold content
- [ ] Paginate instead of rendering everything

### Asset Optimization
- [ ] Lazy load images (`loading="lazy"`)
- [ ] Use WebP/AVIF formats
- [ ] Responsive images (srcset)
- [ ] Code split routes (React.lazy)

---

## Interview Q&A

**Q: How do you identify and fix performance issues in a React app?**

**Ideal Answer:**

"I follow a systematic process:

1. **Measure** — I use React DevTools Profiler to record the slow interaction. The Flamegraph shows which components rendered and how long each took. The Ranked view shows the slowest first. I enable 'Why did this render?' to see if components are re-rendering unnecessarily.

2. **Identify the cause** — The most common issues are: unnecessary re-renders (parent re-renders causing children to re-render with same props), expensive computations running on every render, large lists rendering thousands of DOM nodes, or unstable prop references defeating React.memo.

3. **Apply the minimal fix** — For unnecessary re-renders: React.memo + useCallback/useMemo. For expensive computations: useMemo. For large lists: virtualization with react-window. For non-urgent updates: startTransition.

4. **Verify** — Profile again to confirm the improvement. I never optimize without measuring before and after."

---

**Q: What causes unnecessary re-renders and how do you prevent them?**

**Ideal Answer:**

"The most common cause is parent re-rendering. By default, when a parent's state changes, ALL its children re-render — even if their props are identical. This is because React doesn't do a deep comparison of props by default.

The fix is a two-part pattern: wrap the expensive child in React.memo (which does a shallow prop comparison), AND ensure the props you pass are stable references — useCallback for functions, useMemo for objects/arrays. Both pieces are needed: React.memo without stable props still sees 'different' props every render, and stable props without React.memo don't prevent the re-render.

Other causes include: Context value changes (all consumers re-render), inline object/function creation in JSX, and missing or incorrect keys in lists."

---

**Q: When would you use virtualization?**

**Ideal Answer:**

"When rendering a list with more than ~500 items. The issue isn't React's rendering speed — it's the browser struggling with thousands of DOM nodes for layout calculations and paint operations.

Virtualization (react-window, react-virtuoso) only renders the items currently visible in the viewport plus a small buffer. A list of 10,000 items might only have 15-20 actual DOM nodes at any time. As the user scrolls, items are recycled — old ones are removed and new ones are added.

I'd use react-window for simple fixed-height lists, and react-virtuoso for variable-height items, chat interfaces, or when I need features like auto-scroll-to-bottom or grouped items."

---

*Back to: [Day 4 Summary](./summary.md)*
