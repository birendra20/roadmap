# Render Props vs HOC vs Hooks

## The Evolution of Code Reuse in React

```
2015-2017: HOCs (Higher-Order Components)
2017-2019: Render Props
2019-now:  Custom Hooks ← current standard
```

All three solve the same problem: **how do I reuse stateful logic across components?**

---

## The Same Feature, Three Ways: Mouse Position Tracker

We want to share this logic: "track the mouse position and give me `{ x, y }` coordinates" to multiple components.

---

## Approach 1: Higher-Order Components (HOC)

### Interview-Ready Definition

A HOC is a **function that takes a component and returns a NEW component** with extra props injected. It's a pattern for reusing component logic by wrapping components.

### Implementation

```jsx
function withMousePosition(WrappedComponent) {
  return function MouseTracker(props) {
    const [position, setPosition] = useState({ x: 0, y: 0 });

    useEffect(() => {
      function handleMove(e) {
        setPosition({ x: e.clientX, y: e.clientY });
      }
      window.addEventListener('mousemove', handleMove);
      return () => window.removeEventListener('mousemove', handleMove);
    }, []);

    // Inject mouse position as props
    return <WrappedComponent {...props} mouse={position} />;
  };
}

// Usage
function Tooltip({ mouse, text }) {
  return (
    <div style={{ position: 'fixed', left: mouse.x + 10, top: mouse.y + 10 }}>
      {text}
    </div>
  );
}

const TooltipWithMouse = withMousePosition(Tooltip);

// In your app:
<TooltipWithMouse text="Hello!" />
```

### How It Works
1. `withMousePosition` accepts a component
2. Returns a NEW component that manages mouse state internally
3. The new component renders the original, passing mouse position as a prop
4. The original component receives `mouse` without knowing where it came from

### Problems with HOCs

| Problem | Explanation |
|---------|-------------|
| **Wrapper hell** | Multiple HOCs = deeply nested tree: `withAuth(withTheme(withMouse(Component)))` |
| **Prop collisions** | Two HOCs might inject a prop with the same name — silent override, hard to debug |
| **Unclear prop origin** | Looking at a component, you can't tell which props come from which HOC |
| **Static composition** | HOCs are applied at definition time, not render time — less flexible |
| **Hard to type** | TypeScript generics for HOCs are notoriously complex |
| **Ref forwarding** | HOCs break ref passing — need `React.forwardRef` workaround |
| **Extra DevTools nodes** | Each HOC adds a wrapper component in the React tree |

---

## Approach 2: Render Props

### Interview-Ready Definition

A render prop is a component that takes a **function as a prop** (or as children) and calls that function with shared data, letting the consumer decide what to render.

### Implementation (prop version)

```jsx
function MouseTracker({ render }) {
  const [position, setPosition] = useState({ x: 0, y: 0 });

  useEffect(() => {
    function handleMove(e) {
      setPosition({ x: e.clientX, y: e.clientY });
    }
    window.addEventListener('mousemove', handleMove);
    return () => window.removeEventListener('mousemove', handleMove);
  }, []);

  return render(position);
}

// Usage
<MouseTracker
  render={(mouse) => (
    <div style={{ position: 'fixed', left: mouse.x + 10, top: mouse.y + 10 }}>
      Tooltip at {mouse.x}, {mouse.y}
    </div>
  )}
/>
```

### Implementation (children as function — more common)

```jsx
function MouseTracker({ children }) {
  const [position, setPosition] = useState({ x: 0, y: 0 });

  useEffect(() => {
    function handleMove(e) {
      setPosition({ x: e.clientX, y: e.clientY });
    }
    window.addEventListener('mousemove', handleMove);
    return () => window.removeEventListener('mousemove', handleMove);
  }, []);

  return children(position);
}

// Usage
<MouseTracker>
  {(mouse) => <div>Mouse is at {mouse.x}, {mouse.y}</div>}
</MouseTracker>
```

### Advantages Over HOCs
- Dynamic composition (at render time, not definition time)
- No prop collisions (you name the variable yourself)
- Clear data origin (you see exactly where `mouse` comes from)

### Problems with Render Props

| Problem | Explanation |
|---------|-------------|
| **Callback hell** | Nesting multiple render props = deeply indented pyramid of doom |
| **Performance** | Inline function creates new reference every render (can break React.memo) |
| **Awkward syntax** | `{(data) => <Component />}` is less intuitive than calling a hook |
| **Extra DevTools nodes** | Still adds wrapper components to the tree |

### The Nesting Problem

```jsx
// ❌ Multiple render props = pyramid of doom
<MouseTracker>
  {(mouse) => (
    <WindowSize>
      {(size) => (
        <ThemeProvider>
          {(theme) => (
            <MyComponent mouse={mouse} size={size} theme={theme} />
          )}
        </ThemeProvider>
      )}
    </WindowSize>
  )}
</MouseTracker>
```

---

## Approach 3: Custom Hooks (Modern Standard)

### Implementation

```jsx
function useMousePosition() {
  const [position, setPosition] = useState({ x: 0, y: 0 });

  useEffect(() => {
    function handleMove(e) {
      setPosition({ x: e.clientX, y: e.clientY });
    }
    window.addEventListener('mousemove', handleMove);
    return () => window.removeEventListener('mousemove', handleMove);
  }, []);

  return position;
}

// Usage — just call the hook
function Tooltip({ text }) {
  const mouse = useMousePosition();

  return (
    <div style={{ position: 'fixed', left: mouse.x + 10, top: mouse.y + 10 }}>
      {text}
    </div>
  );
}
```

### Multiple Hooks Compose Flat

```jsx
// ✅ No nesting, no wrappers, no callbacks
function MyComponent() {
  const mouse = useMousePosition();
  const size = useWindowSize();
  const theme = useTheme();
  const { data } = useFetch('/api/user');

  return <div>...</div>;
}
```

### Why Hooks Won

| Advantage | Explanation |
|-----------|-------------|
| **Flat composition** | Multiple hooks = multiple lines, no nesting |
| **Clear data origin** | `const mouse = useMousePosition()` — obvious |
| **No wrapper components** | No extra nodes in the component tree |
| **Easy to type** | TypeScript works naturally with function return types |
| **Testable** | `renderHook()` from testing-library |
| **Composable** | Hooks can call other hooks — build complex from simple |
| **No prop collisions** | You name the return value yourself |

---

## Side-by-Side Comparison

| | HOC | Render Props | Hooks |
|--|-----|-------------|-------|
| **Syntax** | `withX(Component)` | `<X>{(data) => ...}</X>` | `const data = useX()` |
| **Composition** | Nested wrappers | Nested callbacks | Flat lines |
| **Prop collisions** | ⚠️ Yes (silent) | ✅ No | ✅ No |
| **Data origin** | ❌ Unclear | ✅ Clear | ✅ Clear |
| **TypeScript** | 😰 Complex generics | 😐 Moderate | 😊 Natural |
| **DevTools tree** | 🔴 Extra wrapper nodes | 🔴 Extra wrapper nodes | 🟢 Clean tree |
| **When introduced** | React ~2015 | React ~2017 | React 16.8 (2019) |
| **Current status** | Legacy (still works) | Niche use cases | ✅ Default choice |

---

## When Each Is Still Useful Today

### Hooks — Default Choice (95% of cases)
- Any new code
- Sharing stateful logic
- Composing multiple behaviors

### Render Props — Still Useful For:

**1. Flexible rendering control (inversion of control)**

```jsx
// Consumer decides HOW to render each item
<VirtualList items={items} rowHeight={50}>
  {(item, style) => (
    <div style={style}>
      <CustomCard item={item} />
    </div>
  )}
</VirtualList>
```

**2. Libraries supporting both class and function components**

**3. When the rendering decision depends on the shared data**

```jsx
<DataFetcher url="/api/users">
  {({ data, loading, error }) => {
    if (loading) return <CustomSpinner />;
    if (error) return <CustomError error={error} />;
    return <CustomTable data={data} />;
  }}
</DataFetcher>
```

### HOCs — Still Useful For:

**1. Cross-cutting concerns applied to many components**

```jsx
// Apply auth check to many route components
export default withAuth(DashboardPage);
export default withAuth(SettingsPage);
export default withAuth(ProfilePage);
```

**2. Legacy codebases not yet migrated to hooks**

**3. Modifying component at definition time (not render time)**

---

## Converting Between Patterns

### HOC → Hook

```jsx
// Before (HOC)
function withWindowSize(Component) {
  return function(props) {
    const [size, setSize] = useState({ width: window.innerWidth });
    useEffect(() => { /* listener */ }, []);
    return <Component {...props} windowSize={size} />;
  };
}
const EnhancedComponent = withWindowSize(MyComponent);

// After (Hook) — much simpler
function useWindowSize() {
  const [size, setSize] = useState({ width: window.innerWidth });
  useEffect(() => { /* listener */ }, []);
  return size;
}
function MyComponent() {
  const size = useWindowSize();
}
```

### Render Prop → Hook

```jsx
// Before (Render Prop)
<MouseTracker>
  {(mouse) => <Tooltip x={mouse.x} y={mouse.y} />}
</MouseTracker>

// After (Hook)
function Tooltip() {
  const mouse = useMousePosition();
  return <div style={{ left: mouse.x, top: mouse.y }}>...</div>;
}
```

---

## Interview Q&A

**Q: What are the three patterns for sharing logic in React?**

**Ideal Answer:**

- The three patterns are **Higher-Order Components**, **Render Props**, and **Custom Hooks** — they evolved in that order
- **HOCs** — functions that wrap a component and inject props. They work but suffer from wrapper hell, prop collisions, and unclear prop origins
- **Render Props** — components that take a function as children/prop and call it with shared data. They fix the prop collision problem but create callback nesting
- **Custom Hooks** — functions starting with 'use' that encapsulate stateful logic. They compose flat (no nesting), have clear data origin, add no wrapper nodes, and work naturally with TypeScript. They're the current standard for new code
- All three still work in React, but hooks are the default choice for new code. Render props are still useful for inversion-of-control patterns, and HOCs appear in legacy codebases

---

**Q: When would you still use a render prop over a hook?**

**Ideal Answer:**

- Use a render prop when you need **inversion of control over rendering** — when the component providing the logic shouldn't decide HOW to render the result
- Example: a virtualized list component that provides scroll position and visible items, but lets the consumer decide how to render each row. The consumer passes a function that receives the data and returns JSX
- Another case: libraries that need to support both class and function components — render props work in both, while hooks only work in function components
- But for most cases, use a hook and let the consuming component handle its own rendering

---

**Q: What problems do HOCs have that hooks solve?**

**Ideal Answer:**

- HOCs have five main problems that hooks eliminate:
  - **Wrapper hell** — multiple HOCs create deeply nested component trees. Hooks compose as flat lines
  - **Prop collisions** — two HOCs might inject the same prop name, silently overriding each other. With hooks, you name the return value yourself
  - **Unclear prop origin** — looking at a component wrapped in 3 HOCs, you can't tell which prop comes from where. With hooks, `const x = useX()` is explicit
  - **TypeScript complexity** — HOC generics are notoriously hard to type correctly. Hook return types are natural
  - **Static composition** — HOCs are applied at definition time. Hooks run at render time, so they can use props and state to conditionally compose logic

---

*Back to: [Day 3 Summary](./summary.md)*
