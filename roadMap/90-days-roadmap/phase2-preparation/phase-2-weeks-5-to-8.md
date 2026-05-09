# Phase 2: React Mastery + Frontend System Design + Machine Coding (Weeks 5–8)

## Priority Order This Phase
1. 🧩 React Deep Dive (internals, patterns, performance)
2. 🏗️ Frontend System Design
3. 💻 Machine Coding Rounds
4. 🤖 AI-Native: Build AI-powered features

## Daily Schedule (3.5–4 hrs)

| Time Block | Activity | Duration |
|-----------|----------|----------|
| Morning (before work) | React deep dive | 1.5 hrs |
| Lunch break | System design concept (1 topic) | 30 min |
| Evening (after work) | Machine coding practice OR system design | 1.5–2 hrs |

---

## Track 1: React Deep Dive (Weeks 5–8)

### Week 5: React Internals & Rendering

**Day 1: Virtual DOM & Reconciliation**
- What is Virtual DOM? (lightweight JS representation of real DOM)
- Diffing algorithm — how React compares old vs new tree
- Key rules:
  - Elements of different types → destroy old, build new
  - Same type → update attributes, recurse on children
  - Keys help React identify which items changed in lists
- Why keys matter — demonstrate with/without keys
- Practice question: "Why shouldn't you use array index as key?"
  - Answer: Causes bugs when list items are reordered, added, or removed. React reuses wrong component instances.

**Day 2: Fiber Architecture**
- What is React Fiber? (reimplementation of React's core algorithm)
- Why it was needed (synchronous rendering blocked main thread)
- Fiber = unit of work (each component is a fiber node)
- Two phases:
  - Render phase (interruptible) — builds work-in-progress tree
  - Commit phase (synchronous) — applies changes to DOM
- Concurrent features: time slicing, priority-based rendering
- Practice: Explain how `startTransition` uses fiber priorities

**Day 3: useState & State Batching**
- How useState works internally (linked list of hooks)
- Rules of hooks — WHY they exist (hook order must be consistent)
- State batching:
  - React 17: Only batched in event handlers
  - React 18+: Automatic batching everywhere (setTimeout, promises, etc.)
  - `flushSync()` to opt out of batching
- Practice questions:
  ```jsx
  function Counter() {
    const [count, setCount] = useState(0);
    
    const handleClick = () => {
      setCount(count + 1);
      setCount(count + 1);
      setCount(count + 1);
      // What is count after click? Answer: 1 (not 3)
      // Fix: setCount(prev => prev + 1) three times → 3
    };
  }
  ```

**Day 4: useEffect Deep Dive**
- Lifecycle mapping: mount, update, unmount
- Dependency array:
  - `[]` → run once on mount
  - `[dep]` → run when dep changes
  - no array → run every render (usually a bug)
- Cleanup function — when and why it runs
- Stale closure problem:
  ```jsx
  useEffect(() => {
    const interval = setInterval(() => {
      console.log(count); // Always logs initial value!
    }, 1000);
    return () => clearInterval(interval);
  }, []); // count is stale because of empty deps
  ```
- Fix: useRef for mutable values, or include in deps
- Practice: Build a custom `useInterval` hook that handles stale closures

**Day 5: useRef vs useState**
- useState: triggers re-render on change, value persists across renders
- useRef: does NOT trigger re-render, value persists across renders
- When to use useRef:
  - DOM element access
  - Storing previous values
  - Mutable values that shouldn't cause re-render (timers, intervals)
  - Tracking if component is mounted
- Practice: Build `usePrevious` hook:
  ```jsx
  function usePrevious(value) {
    const ref = useRef();
    useEffect(() => { ref.current = value; });
    return ref.current;
  }
  ```

**Day 6: useMemo & useCallback — When They Actually Help**
- useMemo: memoize expensive computation result
- useCallback: memoize function reference
- When they DON'T help (most of the time):
  - Simple calculations
  - Functions that aren't passed to memoized children
- When they DO help:
  - Expensive computations (sorting large arrays, complex math)
  - Preventing re-renders of `React.memo()` wrapped children
  - Stable references for useEffect dependencies
- Practice: Profile a component with/without memoization using React DevTools
- Anti-pattern: Wrapping everything in useMemo/useCallback (adds overhead)

### Week 6: Advanced React Patterns

**Day 1: Custom Hooks — Build 6 Production-Quality Hooks**

```jsx
// 1. useDebounce
function useDebounce(value, delay) {
  const [debouncedValue, setDebouncedValue] = useState(value);
  useEffect(() => {
    const timer = setTimeout(() => setDebouncedValue(value), delay);
    return () => clearTimeout(timer);
  }, [value, delay]);
  return debouncedValue;
}

// 2. useFetch (with loading, error, abort)
function useFetch(url, options) {
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState(null);
  
  useEffect(() => {
    const controller = new AbortController();
    setLoading(true);
    fetch(url, { ...options, signal: controller.signal })
      .then(res => res.json())
      .then(setData)
      .catch(setError)
      .finally(() => setLoading(false));
    return () => controller.abort();
  }, [url]);
  
  return { data, loading, error };
}

// 3. useLocalStorage
// 4. useOnClickOutside
// 5. useMediaQuery
// 6. useIntersectionObserver
```
- Implement all 6 from scratch
- Write usage examples for each
- Consider: error handling, SSR compatibility, TypeScript types

**Day 2: Compound Components Pattern**
```jsx
// Pattern: Components that work together, sharing implicit state
// Example: Tabs component

const TabsContext = createContext();

function Tabs({ children, defaultTab }) {
  const [activeTab, setActiveTab] = useState(defaultTab);
  return (
    <TabsContext.Provider value={{ activeTab, setActiveTab }}>
      {children}
    </TabsContext.Provider>
  );
}

Tabs.List = function TabList({ children }) { return <div role="tablist">{children}</div>; };
Tabs.Tab = function Tab({ id, children }) {
  const { activeTab, setActiveTab } = useContext(TabsContext);
  return <button role="tab" aria-selected={activeTab === id} onClick={() => setActiveTab(id)}>{children}</button>;
};
Tabs.Panel = function TabPanel({ id, children }) {
  const { activeTab } = useContext(TabsContext);
  return activeTab === id ? <div role="tabpanel">{children}</div> : null;
};

// Usage:
<Tabs defaultTab="tab1">
  <Tabs.List>
    <Tabs.Tab id="tab1">Tab 1</Tabs.Tab>
    <Tabs.Tab id="tab2">Tab 2</Tabs.Tab>
  </Tabs.List>
  <Tabs.Panel id="tab1">Content 1</Tabs.Panel>
  <Tabs.Panel id="tab2">Content 2</Tabs.Panel>
</Tabs>
```
- Build: Accordion, Dropdown, Modal using compound pattern

**Day 3: Render Props vs HOC vs Hooks**
- Render Props: Share logic via a prop that is a function
- HOC: Wrap component to inject props (withAuth, withTheme)
- Hooks: Modern replacement for both (preferred)
- When each is still useful:
  - Render Props: When you need flexible rendering control
  - HOC: Legacy codebases, cross-cutting concerns
  - Hooks: Default choice for new code
- Practice: Implement the same logic (mouse position tracker) using all 3 patterns

**Day 4: Context API — Performance Pitfalls & Solutions**
- Problem: Context re-renders ALL consumers when value changes
- Solutions:
  1. Split contexts (separate frequently-changing from stable values)
  2. Memoize context value with useMemo
  3. Use `React.memo` on consumer components
  4. Consider Zustand/Jotai for high-frequency updates
- Practice: Build a theme + auth context system with proper splitting
- Anti-pattern: Using one giant context for everything

**Day 5: React.lazy, Suspense & Error Boundaries**
```jsx
// Code splitting with React.lazy
const HeavyComponent = React.lazy(() => import('./HeavyComponent'));

// Suspense for loading states
<Suspense fallback={<Spinner />}>
  <HeavyComponent />
</Suspense>

// Error Boundary (class component — no hook equivalent yet)
class ErrorBoundary extends React.Component {
  state = { hasError: false, error: null };
  static getDerivedStateFromError(error) {
    return { hasError: true, error };
  }
  componentDidCatch(error, info) {
    logErrorToService(error, info);
  }
  render() {
    if (this.state.hasError) return <ErrorFallback error={this.state.error} />;
    return this.props.children;
  }
}
```
- Practice: Build a route-based code splitting setup
- Understand: How Suspense works with data fetching (React 18+)

**Day 6: Controlled vs Uncontrolled + Form Patterns**
- Controlled: React state drives the input value
- Uncontrolled: DOM holds the value, access via ref
- When to use each:
  - Controlled: validation, conditional logic, derived state
  - Uncontrolled: simple forms, file inputs, integration with non-React code
- Build: Multi-step form with validation using controlled components
- Libraries to know: React Hook Form (uncontrolled + performant), Formik (controlled)

### Week 7: State Management & Performance

**Day 1: Redux Internals — Build Mini Redux**
```javascript
function createStore(reducer, initialState) {
  let state = initialState;
  let listeners = [];
  
  return {
    getState: () => state,
    dispatch: (action) => {
      state = reducer(state, action);
      listeners.forEach(listener => listener());
    },
    subscribe: (listener) => {
      listeners.push(listener);
      return () => { listeners = listeners.filter(l => l !== listener); };
    }
  };
}

// Implement middleware support (applyMiddleware)
// Implement combineReducers
```
- Understand: Why Redux uses immutable updates
- Understand: How React-Redux's `useSelector` prevents unnecessary re-renders

**Day 2: Redux Middleware — Thunk & Saga**
- Thunk: dispatch functions instead of objects (async actions)
  ```javascript
  // Implement thunk middleware (it's just 3 lines!)
  const thunk = store => next => action => {
    if (typeof action === 'function') return action(store.dispatch, store.getState);
    return next(action);
  };
  ```
- Saga: Use generators for complex async flows
  - takeEvery, takeLatest, put, call, select
  - When to use: complex async flows, cancellation, debouncing
- Practice: Implement a data fetching flow with loading/error states using both

**Day 3: Modern State Management (Zustand, Jotai)**
```javascript
// Zustand — simple, no boilerplate
import { create } from 'zustand';

const useStore = create((set) => ({
  count: 0,
  increment: () => set((state) => ({ count: state.count + 1 })),
  decrement: () => set((state) => ({ count: state.count - 1 })),
}));

// Jotai — atomic state management
import { atom, useAtom } from 'jotai';

const countAtom = atom(0);
const doubleAtom = atom((get) => get(countAtom) * 2); // derived
```
- When to use what:
  - Context: Simple, low-frequency state (theme, auth)
  - Zustand: Medium complexity, good performance
  - Redux: Large apps, complex async, time-travel debugging
  - Jotai: Fine-grained reactivity, many independent atoms
- Practice: Refactor a Redux app to Zustand

**Day 4: React Performance — Profiling & Optimization**
- React DevTools Profiler:
  - Flamegraph: Which components rendered and how long
  - Ranked: Slowest components first
  - Why did this render? (enable in settings)
- Common performance issues:
  1. Unnecessary re-renders (parent re-renders → all children re-render)
  2. Expensive calculations on every render
  3. Large lists without virtualization
  4. Unoptimized images/assets
- Solutions:
  1. `React.memo()` for pure components
  2. `useMemo` for expensive calculations
  3. Virtualization (react-window, react-virtuoso)
  4. Image optimization (lazy loading, srcset, WebP)
- Practice: Take a slow component, profile it, optimize it, measure improvement

**Day 5: Code Splitting & Bundle Optimization**
- Route-based splitting (React.lazy + Suspense)
- Component-based splitting (heavy modals, charts)
- Library splitting (import only what you need)
- Bundle analysis tools: webpack-bundle-analyzer, source-map-explorer
- Tree shaking: How it works, what breaks it (CommonJS imports)
- Practice: Analyze a React app's bundle, identify and fix bloat

**Day 6: React Server Components & Modern React**
- Server Components vs Client Components
- When to use each:
  - Server: Data fetching, heavy computation, no interactivity
  - Client: Event handlers, state, browser APIs
- Hydration: What it is, why it's expensive, selective hydration
- Streaming SSR: How it improves TTFB
- Note: You don't need deep Next.js knowledge, but understand the concepts

### Week 8: Testing & Architecture

**Day 1: React Testing Library — Component Testing**
```jsx
import { render, screen, fireEvent, waitFor } from '@testing-library/react';

// Test a counter component
test('increments counter on button click', () => {
  render(<Counter />);
  const button = screen.getByRole('button', { name: /increment/i });
  fireEvent.click(button);
  expect(screen.getByText('Count: 1')).toBeInTheDocument();
});

// Test async component
test('loads and displays user data', async () => {
  render(<UserProfile userId="123" />);
  expect(screen.getByText(/loading/i)).toBeInTheDocument();
  await waitFor(() => {
    expect(screen.getByText('Birendra')).toBeInTheDocument();
  });
});
```
- Philosophy: Test behavior, not implementation
- Query priority: getByRole > getByLabelText > getByText > getByTestId
- Practice: Write tests for a form component with validation

**Day 2: Testing Hooks & Async Operations**
```jsx
import { renderHook, act } from '@testing-library/react';

test('useCounter hook', () => {
  const { result } = renderHook(() => useCounter(0));
  act(() => { result.current.increment(); });
  expect(result.current.count).toBe(1);
});

// Testing async hooks
test('useFetch hook', async () => {
  global.fetch = jest.fn(() => Promise.resolve({ json: () => Promise.resolve({ name: 'test' }) }));
  const { result } = renderHook(() => useFetch('/api/user'));
  await waitFor(() => {
    expect(result.current.data).toEqual({ name: 'test' });
  });
});
```
- Mock strategies: jest.mock, MSW (Mock Service Worker)
- Practice: Test your custom hooks from Week 6

**Day 3: Integration Testing Patterns**
- Testing user flows (login → dashboard → action)
- MSW for API mocking (more realistic than jest.mock)
- Testing with context providers (wrap in test utilities)
- Snapshot testing: When it's useful vs when it's noise
- Practice: Write an integration test for a multi-step form

**Day 4: Component Architecture — Scalable Patterns**
- Atomic Design: Atoms → Molecules → Organisms → Templates → Pages
- Feature-based structure:
  ```
  src/
    features/
      auth/
        components/
        hooks/
        api/
        types/
        index.ts
      dashboard/
        components/
        hooks/
        api/
        types/
        index.ts
    shared/
      components/
      hooks/
      utils/
  ```
- Barrel exports (index.ts) — pros and cons
- Colocation principle: Keep related code together
- Practice: Restructure a messy project into feature-based architecture

**Day 5: Accessibility (a11y)**
- ARIA roles, states, and properties
- Keyboard navigation (focus management, tab order)
- Screen reader testing basics
- Common issues:
  - Missing alt text
  - Non-semantic HTML (div soup)
  - Color contrast
  - Focus traps in modals
  - Missing form labels
- Practice: Audit one of your projects for a11y issues, fix them
- Tools: axe DevTools, Lighthouse accessibility audit

**Day 6: Revision + Build**
- Build a small accessible, well-tested component library (3–4 components)
- Include: Button, Modal, Dropdown, Toast
- Each with: TypeScript, tests, a11y, keyboard support

---

## Track 2: Frontend System Design (Weeks 5–8)

### Framework for Every System Design Answer

Use this structure in every answer (5 min each section in a 45-min interview):

1. **Requirements Clarification** (5 min)
   - Functional requirements (what it does)
   - Non-functional requirements (performance, scale, offline)
   - Constraints (browser support, mobile, accessibility)

2. **High-Level Architecture** (10 min)
   - Component hierarchy diagram
   - Data flow (unidirectional)
   - Key modules and their responsibilities

3. **Component Design** (10 min)
   - Component breakdown
   - Props and state for each
   - Reusability considerations

4. **Data Layer** (10 min)
   - State management approach
   - API design (endpoints, request/response)
   - Caching strategy
   - Real-time updates (WebSocket, polling, SSE)

5. **Performance & Optimization** (5 min)
   - Lazy loading
   - Virtualization
   - Code splitting
   - Caching

6. **Edge Cases & Trade-offs** (5 min)
   - Error handling
   - Offline support
   - Accessibility
   - What you'd do differently with more time

### Week 5–6: System Design Problems (1 per day)

**Problem 1: Design a Real-Time Chat Application** ⭐ (Your expertise!)

Requirements:
- 1:1 and group messaging
- Real-time message delivery
- Message history with pagination
- Typing indicators
- Read receipts
- File/image sharing
- Online/offline status

Your answer should cover:
- WebSocket connection management (reconnection, heartbeat)
- Message queue and delivery guarantees
- Optimistic updates (show message immediately, confirm later)
- Virtualized message list (for long conversations)
- Image lazy loading and thumbnail generation
- Offline message queue (send when back online)
- State structure:
  ```
  {
    conversations: { [id]: { messages: [], participants: [], unreadCount } },
    activeConversation: string,
    connectionStatus: 'connected' | 'reconnecting' | 'disconnected',
    typingIndicators: { [conversationId]: [userId] }
  }
  ```

**Problem 2: Design a Low-Code/No-Code Builder** ⭐ (Your expertise!)

Requirements:
- Drag-and-drop component placement
- Property panel for configuration
- Real-time preview
- Code generation
- Undo/redo
- Save/load configurations

Your answer should cover:
- Component registry (pluggable architecture)
- Canvas rendering (absolute positioning vs flex layout)
- Configuration schema → UI mapping
- Undo/redo (command pattern or state snapshots)
- Code generation pipeline (config → AST → code string)
- Performance: Only re-render changed components in preview
- State structure:
  ```
  {
    canvas: { components: [], layout: {} },
    selectedComponent: string | null,
    history: { past: [], future: [] },
    preview: { mode: 'desktop' | 'mobile' | 'tablet' }
  }
  ```

**Problem 3: Design a Dashboard with Real-Time Analytics** ⭐ (Your expertise!)

Requirements:
- Multiple widget types (charts, tables, metrics)
- Real-time data updates
- Configurable layout (drag to rearrange)
- Date range filtering
- Export functionality

Your answer should cover:
- Widget component architecture (each widget is self-contained)
- Data fetching strategy (polling vs WebSocket vs SSE)
- Layout system (CSS Grid + drag-and-drop)
- Caching and data normalization
- Performance with many widgets (virtualization, lazy rendering)

**Problem 4: Design Google Docs (Collaborative Editor)**

Requirements:
- Rich text editing
- Real-time collaboration (multiple cursors)
- Version history
- Comments and suggestions
- Offline editing with sync

Your answer should cover:
- CRDT or OT for conflict resolution
- Cursor position broadcasting
- Document model (tree of blocks)
- Undo/redo per user
- Offline queue with merge on reconnect

**Problem 5: Design an Autocomplete/Typeahead System**

Requirements:
- Fast suggestions as user types
- Recent searches
- Trending searches
- Category-based results
- Keyboard navigation

Your answer should cover:
- Debouncing input (300ms typical)
- Caching previous results
- Request cancellation (AbortController)
- Highlighting matched text
- Accessibility (ARIA combobox pattern)
- Fallback: Show recent/trending when no input

**Problem 6: Design a Video Player (Netflix-like)**

Requirements:
- Adaptive bitrate streaming
- Custom controls (play, pause, seek, volume, fullscreen)
- Subtitles/captions
- Picture-in-picture
- Keyboard shortcuts
- Resume from where left off

**Problem 7: Design an E-commerce Product Page**

Requirements:
- Image gallery with zoom
- Variant selection (size, color)
- Add to cart with quantity
- Reviews with pagination
- Related products
- SEO optimization

**Problem 8: Design a Notification System**

Requirements:
- Real-time notifications (WebSocket)
- Toast notifications (in-app)
- Notification center (history)
- Read/unread state
- Notification preferences
- Push notifications (browser)

### Week 7–8: Practice Designing Under Time Pressure

- Set a 45-minute timer
- Pick a problem, design it end-to-end
- Write your answer in a document
- Review: Did you cover all 6 sections of the framework?
- Repeat with different problems

---

## Track 3: Machine Coding Practice (Weeks 7–8)

### Rules for Machine Coding Rounds
1. **Time limit:** 60–90 minutes
2. **What they evaluate:**
   - Component structure and reusability
   - State management decisions
   - Code cleanliness and readability
   - Edge case handling
   - CSS/styling (basic but clean)
   - Accessibility basics
3. **What to do first (2–3 min):**
   - Clarify requirements
   - Plan component structure on paper
   - Identify state and data flow

### Week 7: Core Machine Coding Problems

**Day 1: Autocomplete / Typeahead (60 min)**
Requirements:
- Input field with dropdown suggestions
- Debounced API calls (300ms)
- Keyboard navigation (up/down/enter/escape)
- Highlight matching text in suggestions
- Loading state
- "No results" state
- Recent searches (localStorage)

Key decisions:
- Controlled input
- useDebounce hook
- AbortController for request cancellation
- ARIA combobox for accessibility

**Day 2: Infinite Scroll List (60 min)**
Requirements:
- Fetch items from paginated API
- Load more when user scrolls near bottom
- Loading indicator at bottom
- Error state with retry
- Scroll position preservation
- "No more items" indicator

Key decisions:
- IntersectionObserver vs scroll event
- Virtualization for large lists (optional but impressive)
- Deduplication of items
- Loading state management

**Day 3: Kanban Board (90 min)**
Requirements:
- Multiple columns (Todo, In Progress, Done)
- Drag and drop cards between columns
- Add new card
- Edit card title
- Delete card
- Persist state (localStorage)

Key decisions:
- HTML Drag and Drop API vs library (react-dnd)
- State structure: `{ columns: { [id]: { title, cardIds } }, cards: { [id]: { title, description } } }`
- Optimistic updates during drag

**Day 4: Multi-Step Form with Validation (60 min)**
Requirements:
- 3–4 steps (personal info, address, payment, review)
- Field validation per step
- Can't proceed without valid current step
- Can go back without losing data
- Review step shows all data
- Submit with loading state

Key decisions:
- Single state object vs per-step state
- Validation strategy (on blur, on submit, on change)
- Progress indicator

**Day 5: File Explorer / Tree View (60 min)**
Requirements:
- Nested folder/file structure
- Expand/collapse folders
- Select file (highlight)
- Right-click context menu (rename, delete, new file)
- Keyboard navigation
- Search/filter

Key decisions:
- Recursive component rendering
- State: which folders are expanded
- Lazy loading children (for large trees)

**Day 6: Star Rating + Review System (45 min)**
Requirements:
- Clickable star rating (1–5)
- Hover preview
- Half-star support
- Review text input
- Display average rating
- Sort reviews (newest, highest, lowest)

### Week 8: Advanced Machine Coding

**Day 1: Real-Time Chat Interface (90 min)** ⭐ Use your CometChat knowledge!
Requirements:
- Message list with sender/receiver bubbles
- Input with send button
- Typing indicator
- Timestamp grouping (Today, Yesterday, Date)
- Auto-scroll to bottom on new message
- Image message support
- Emoji picker (basic)

**Day 2: Spreadsheet / Grid (90 min)**
Requirements:
- Editable cells (click to edit, blur to save)
- Column/row headers (A, B, C... / 1, 2, 3...)
- Basic formulas (=SUM(A1:A5), =A1+B1)
- Cell selection (click, shift+click for range)
- Tab/Enter navigation between cells

**Day 3: Calendar / Date Picker (60 min)**
Requirements:
- Month view with days grid
- Navigate between months (prev/next)
- Select a date
- Highlight today
- Disable past dates (optional prop)
- Range selection (start date → end date)

**Day 4: Polling App with Live Results (60 min)**
Requirements:
- Display question with options
- Vote on an option
- Show results as bar chart (percentage)
- Real-time updates (simulate with setInterval)
- Already voted state (can't vote twice)
- Total votes count

**Day 5: Toast Notification System (45 min)**
Requirements:
- Show toast from anywhere in app (global)
- Types: success, error, warning, info
- Auto-dismiss after timeout
- Manual dismiss (X button)
- Stack multiple toasts
- Position: top-right
- Animation: slide in/out

**Day 6: Modal Manager (60 min)**
Requirements:
- Open/close modal from anywhere
- Nested modals (modal opens another modal)
- Focus trap (tab stays within modal)
- Close on Escape key
- Close on backdrop click
- Prevent body scroll when open
- Accessible (ARIA dialog)

---

## End of Phase 2 Checklist

- [ ] Can explain React internals (fiber, reconciliation, batching) clearly
- [ ] Built 6+ custom hooks from scratch
- [ ] Understand state management trade-offs (Context vs Redux vs Zustand)
- [ ] Can profile and optimize React performance
- [ ] Can design 5+ frontend systems in 45 minutes each
- [ ] Can build a functional component in 60–90 minutes under pressure
- [ ] Comfortable with testing (RTL, hooks, async)
- [ ] Built accessible components with keyboard support

---

## Resources for Phase 2

### React
- [React docs (react.dev)](https://react.dev) — Official docs, excellent
- [React TypeScript Cheatsheet](https://react-typescript-cheatsheet.netlify.app/)
- [Overreacted (Dan Abramov's blog)](https://overreacted.io) — Deep React concepts
- [Kent C. Dodds blog](https://kentcdodds.com/blog) — Testing, patterns

### Frontend System Design
- [GreatFrontEnd System Design](https://www.greatfrontend.com/system-design)
- [Frontend System Design Handbook](https://www.systemdesignhandbook.com/guides/frontend-system-design/)
- [Frontendmasters — Enterprise Architecture](https://frontendmasters.com)
- [GeeksforGeeks — Top 25 Frontend System Design Questions](https://www.geeksforgeeks.org/top-25-front-end-system-design-interview-questions/)

### Machine Coding
- [React Machine Coding Challenges (GitHub)](https://github.com/sanchit0496/reactjs-machine-coding-challenges)
- [Frontend Mini Challenges (GitHub)](https://github.com/sadanandpai/frontend-mini-challenges)
- [BigFrontEnd.dev](https://bigfrontend.dev) — Timed challenges
- [Devtools Tech](https://github.com/Devtools-Tech-Team/front-end-interview-questions)
