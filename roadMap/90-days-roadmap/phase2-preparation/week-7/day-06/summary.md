# Week 7, Day 6 — React Server Components & Modern React

## Topics Covered
1. [React Server Components](./01-server-components.md)

## Key Takeaways

### Server Components vs Client Components

| | Server Components | Client Components |
|--|-------------------|-------------------|
| Where they run | Server only | Server (SSR) + Client (hydration) |
| Directive | None (default in App Router) | `"use client"` at top |
| Can use | async/await, DB access, fs, env vars | useState, useEffect, event handlers, browser APIs |
| Cannot use | useState, useEffect, onClick, browser APIs | Direct DB/fs access |
| Bundle impact | Zero JS sent to client | JS sent for interactivity |
| Best for | Data fetching, static content, heavy computation | Interactivity, forms, animations |

### Mental Model
- **Server Components** = the "static shell" (layout, data display, navigation)
- **Client Components** = the "interactive islands" (buttons, forms, modals)
- Default to Server, add `"use client"` only where you need interactivity

### Hydration
- Server renders HTML → sent to browser (user sees content fast)
- Browser downloads JS → "hydrates" (attaches event listeners to existing HTML)
- Expensive: must download, parse, and execute JS for entire page
- **Selective hydration** (React 18): hydrate sections independently, prioritize user interaction

### Streaming SSR
- Server sends HTML progressively (not all at once)
- Each Suspense boundary streams independently
- User sees content faster (TTFB improvement)
- Slow data doesn't block fast content

## Interview Questions Covered
- What are React Server Components?
- What's the difference between SSR and Server Components?
- What is hydration and why is it expensive?
- How does streaming SSR improve performance?
