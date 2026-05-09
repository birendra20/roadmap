# Week 6, Day 3 — Render Props vs HOC vs Hooks

## Topics Covered
1. [Render Props vs HOC vs Hooks](./01-render-props-hoc-hooks.md)

## Key Takeaways

### The Evolution
```
HOCs (2015) → Render Props (2017) → Hooks (2019) ← current standard
```

### Quick Comparison

| | HOC | Render Props | Hooks |
|--|-----|-------------|-------|
| Syntax | `withX(Component)` | `<X>{(data) => ...}</X>` | `const data = useX()` |
| Composition | Nested wrappers | Nested callbacks | **Flat lines** |
| Prop collisions | ⚠️ Yes | ✅ No | ✅ No |
| DevTools | Extra nodes | Extra nodes | **Clean** |
| Default choice? | ❌ Legacy | Niche | ✅ **Yes** |

### When to Use Each (Today)
- **Hooks (95%)** — any new code, sharing stateful logic
- **Render Props** — inversion of control (consumer decides rendering), library support for class components
- **HOCs** — legacy code, cross-cutting concerns applied to many components at definition time

### The Key Insight
All three solve the same problem (sharing stateful logic). Hooks won because they compose flat, have no prop collisions, add no wrapper nodes, and work naturally with TypeScript.

## Interview Questions Covered
- What are the three patterns for sharing logic in React?
- When would you still use a render prop over a hook?
- What problems do HOCs have that hooks solve?
