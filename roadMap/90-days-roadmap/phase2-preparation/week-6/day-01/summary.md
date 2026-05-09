# Week 6, Day 1 — Custom Hooks (6 Production-Quality Hooks)

## Topics Covered
1. [Custom Hooks — Build 6 Production Hooks](./01-custom-hooks.md)

## Hooks Built

| # | Hook | Purpose | Key Concept |
|---|------|---------|-------------|
| 1 | useDebounce | Delay value updates until user stops changing | useEffect cleanup (clearTimeout) |
| 2 | useFetch | Data fetching with loading/error/abort | AbortController, async in effect |
| 3 | useLocalStorage | Persist state to browser storage | Lazy initialization, try/catch |
| 4 | useOnClickOutside | Detect clicks outside an element | Document event listeners, ref.contains() |
| 5 | useMediaQuery | Respond to CSS breakpoints in JS | window.matchMedia API |
| 6 | useIntersectionObserver | Detect element visibility in viewport | IntersectionObserver API |

## Key Takeaways
- Custom hook = function starting with `use` that calls other hooks
- Shares LOGIC, not UI — each consumer gets independent state
- Always handle cleanup (timers, listeners, abort controllers)
- Always handle edge cases (SSR, errors, null refs)
- Design the API from the consumer's perspective (what do they need back?)
- In production, prefer battle-tested libraries (React Query, SWR) but understanding internals matters

## Interview Questions Covered
- What is a custom hook?
- Build a useDebounce hook
- How would you handle race conditions in a useFetch hook?

## Practice
- [ ] Implement all 6 hooks from memory (without looking at notes)
- [ ] Add TypeScript types to each hook
- [ ] Write a usage example for each that you could demo in an interview
