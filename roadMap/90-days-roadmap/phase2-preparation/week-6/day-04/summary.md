# Week 6, Day 4 — Context API: Performance Pitfalls & Solutions

## Topics Covered
1. [Context Performance Pitfalls & Solutions](./01-context-performance.md)

## Key Takeaways

### The Core Problem
> When Context value changes, ALL consumers re-render — even if they only use a part that didn't change. Context has NO selector mechanism.

### The 5 Solutions (in order of importance)

| # | Solution | What it does |
|---|----------|-------------|
| 1 | **Split contexts** | Separate by change frequency — sidebar toggle doesn't re-render auth consumers |
| 2 | **useMemo the value** | Prevents new object reference when provider re-renders but state didn't change |
| 3 | **Separate state from dispatch** | Components that only update (buttons) don't re-render when state changes |
| 4 | **React.memo on consumers** | Prevents parent-caused re-renders (NOT context-caused) |
| 5 | **Use Zustand/Jotai** | When you need selectors or high-frequency updates |

### When to Use Context vs External Library

| Context ✅ | External Library ✅ |
|-----------|---------------------|
| Theme, auth, locale | Form state, search input |
| Rarely changes | Changes every keystroke |
| Few consumers | Many consumers needing different slices |
| Simple state | Complex state with selectors needed |

### The Anti-Pattern
❌ Never put everything in one giant context. Typing one character re-renders 50+ components.

## Interview Questions Covered
- What's the performance problem with React Context?
- How would you structure Context in a large application?
- When would you choose Zustand over Context?
