# Week 7, Day 4 — React Performance Profiling & Optimization

## Topics Covered
1. [Performance Profiling & Optimization](./01-performance-profiling.md)

## Key Takeaways

### React DevTools Profiler
- **Flamegraph** — which components rendered and how long each took
- **Ranked** — slowest components first
- **"Why did this render?"** — enable in settings to see which props/state changed

### Common Performance Issues & Fixes

| Issue | Symptom | Fix |
|-------|---------|-----|
| Unnecessary re-renders | Parent re-renders → all children re-render | `React.memo` + stable props (useCallback/useMemo) |
| Expensive calculations every render | Slow component (>16ms) | `useMemo` for heavy computation |
| Large lists without virtualization | Scroll jank, high memory | react-window or react-virtuoso |
| Unoptimized images | Slow LCP, large bundle | Lazy loading, srcset, WebP, next/image |
| Too many DOM nodes | Slow paint/layout | Virtualization, pagination |

### The Optimization Process
1. **Measure first** — don't guess, use Profiler
2. **Identify the bottleneck** — which component is slow? Why?
3. **Apply minimal fix** — React.memo, useMemo, virtualization
4. **Measure again** — confirm improvement

### Rule: Don't Optimize Prematurely
- Component renders in < 1ms → don't touch it
- Component renders in 1-16ms → consider if it renders frequently
- Component renders in > 16ms → definitely optimize

## Interview Questions Covered
- How do you identify performance issues in a React app?
- What causes unnecessary re-renders and how do you fix them?
- When would you use virtualization?
