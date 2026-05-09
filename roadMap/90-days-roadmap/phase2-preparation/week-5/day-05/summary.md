# Week 5, Day 5 — useRef vs useState

## Topics Covered
1. [useRef vs useState](./01-useref-vs-usestate.md)

## Key Takeaways
- useRef = mutable `{ current }` box that React IGNORES (no re-render on change)
- useState = value that React WATCHES (re-render on change)
- Both persist across renders, but only useState triggers UI updates
- **Two use cases:** DOM element access + storing mutable values (timers, flags, previous values)
- `usePrevious` pattern: ref holds "one render behind" because effect updates after render
- **Decision rule:** "Does changing this affect what user sees?" → Yes = state, No = ref
- ref.current gives latest value IMMEDIATELY; state gives closure value from current render
- ⚠️ Never use ref.current as a useEffect dependency — React doesn't track mutations
- ⚠️ Never use useRef for values displayed in JSX — screen won't update

## Interview Questions Covered
- What's the difference between useRef and useState?
- When would you use useRef over useState?
- Implement a `usePrevious` hook
