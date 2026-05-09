# React.lazy, Suspense & Error Boundaries

## The Problem: Bundle Size

When you build a React app, the bundler combines ALL JavaScript into one file. For a large app:
- Login page code loads even if user is on the dashboard
- Admin panel code loads for regular users who'll never see it
- A heavy chart library loads on pages without charts

**Result:** Large initial bundle → slow first load → bad UX.

**Solution: Code Splitting** — load code only when it's needed.

---

## React.lazy — Dynamic Imports

### Interview-Ready Definition

`React.lazy` lets you define a component that is loaded lazily — its code is only fetched from the server when the component is first rendered. It takes a function that returns a dynamic `import()` Promise and must be wrapped in a `<Suspense>` boundary.

### Syntax

```jsx
// WITHOUT lazy — imported at build time, included in main bundle
import HeavyChart from './HeavyChart';

// WITH lazy — imported at RENDER time, separate chunk
const HeavyChart = React.lazy(() => import('./HeavyChart'));
```

### How It Works Internally

1. `React.lazy` takes a function that returns a `Promise` (dynamic `import()`)
2. On first render, React calls that function → triggers network request for the chunk
3. While loading, React "suspends" — needs a Suspense boundary to show fallback
4. Once loaded, React renders the component normally
5. On subsequent renders, the module is cached — no re-fetching

### Rules
- Dynamic import must return a module with a **default export**
- Must be wrapped in `<Suspense>` — otherwise React throws
- For named exports, create a wrapper:

```jsx
const HeavyChart = React.lazy(() =>
  import('./HeavyChart').then(module => ({ default: module.HeavyChart }))
);
```

---

## Suspense — Declarative Loading States

### Interview-Ready Definition

Suspense is a React component that wraps lazy-loaded (or async) components and shows a fallback UI while they're loading. It works by catching Promises "thrown" by suspended components — similar to how try/catch works for errors, but for async rendering.

### Basic Usage

```jsx
import { Suspense, lazy } from 'react';

const Dashboard = lazy(() => import('./Dashboard'));

function App() {
  return (
    <Suspense fallback={<LoadingSpinner />}>
      <Dashboard />
    </Suspense>
  );
}
```

### How Suspense Works (The Mechanism)

1. A lazy component "throws a Promise" when it's not ready yet
2. Suspense catches that Promise (like try/catch for async)
3. Suspense shows the `fallback` while the Promise is pending
4. When the Promise resolves (code loaded), Suspense re-renders with actual component

### Nested Suspense — Granular Loading States

```jsx
<Suspense fallback={<PageSkeleton />}>
  <Header />
  <Suspense fallback={<SidebarSkeleton />}>
    <Sidebar />
  </Suspense>
  <Suspense fallback={<ContentSpinner />}>
    <MainContent />
  </Suspense>
</Suspense>
```

**Why nest?** Each section loads independently with its own skeleton. Header appears immediately, sidebar and content load in parallel with their own fallbacks.

---

## Route-Based Code Splitting (Most Common Pattern)

```jsx
import { Suspense, lazy } from 'react';
import { BrowserRouter, Routes, Route } from 'react-router-dom';

const Home = lazy(() => import('./pages/Home'));
const Dashboard = lazy(() => import('./pages/Dashboard'));
const Settings = lazy(() => import('./pages/Settings'));
const AdminPanel = lazy(() => import('./pages/AdminPanel'));

function App() {
  return (
    <BrowserRouter>
      <Navigation /> {/* Always in main bundle */}
      <Suspense fallback={<PageLoader />}>
        <Routes>
          <Route path="/" element={<Home />} />
          <Route path="/dashboard" element={<Dashboard />} />
          <Route path="/settings" element={<Settings />} />
          <Route path="/admin" element={<AdminPanel />} />
        </Routes>
      </Suspense>
    </BrowserRouter>
  );
}
```

**What the bundler produces:**
```
main.js              → App shell, Navigation, routing
home.chunk.js        → Home page (loaded on "/" visit)
dashboard.chunk.js   → Dashboard (loaded on "/dashboard" visit)
settings.chunk.js    → Settings (loaded on "/settings" visit)
admin.chunk.js       → Admin (loaded on "/admin" visit)
```

---

## Component-Based Code Splitting

Split heavy components that aren't always visible:

```jsx
// Heavy modal — only load when user clicks "Open"
const HeavyModal = lazy(() => import('./HeavyModal'));

function Page() {
  const [showModal, setShowModal] = useState(false);

  return (
    <div>
      <button onClick={() => setShowModal(true)}>Open Report</button>
      {showModal && (
        <Suspense fallback={<ModalSkeleton />}>
          <HeavyModal onClose={() => setShowModal(false)} />
        </Suspense>
      )}
    </div>
  );
}

// Heavy chart — only load when tab is active
const AnalyticsChart = lazy(() => import('./AnalyticsChart'));

function Dashboard() {
  const [activeTab, setActiveTab] = useState('overview');

  return (
    <div>
      <TabBar active={activeTab} onChange={setActiveTab} />
      {activeTab === 'analytics' && (
        <Suspense fallback={<ChartSkeleton />}>
          <AnalyticsChart />
        </Suspense>
      )}
    </div>
  );
}
```

---

## Error Boundaries

### Interview-Ready Definition

An Error Boundary is a React **class component** that catches JavaScript errors in its child component tree during rendering, lifecycle methods, and constructors. It's the ONLY pattern in React that still requires a class component — there is no hook equivalent.

### Implementation

```jsx
class ErrorBoundary extends React.Component {
  constructor(props) {
    super(props);
    this.state = { hasError: false, error: null };
  }

  // Called during RENDER phase — update state to show fallback
  static getDerivedStateFromError(error) {
    return { hasError: true, error };
  }

  // Called during COMMIT phase — log the error
  componentDidCatch(error, errorInfo) {
    console.error('Error caught by boundary:', error);
    console.error('Component stack:', errorInfo.componentStack);
    // Send to error tracking (Sentry, DataDog, etc.)
    logErrorToService(error, errorInfo);
  }

  render() {
    if (this.state.hasError) {
      return this.props.fallback || (
        <div role="alert">
          <h2>Something went wrong</h2>
          <p>{this.state.error?.message}</p>
          <button onClick={() => this.setState({ hasError: false })}>
            Try Again
          </button>
        </div>
      );
    }
    return this.props.children;
  }
}
```

### Usage — Combine with Suspense

```jsx
<ErrorBoundary fallback={<ErrorPage />}>
  <Suspense fallback={<LoadingSpinner />}>
    <LazyComponent />
  </Suspense>
</ErrorBoundary>
```

### What Catches What

| Piece | Handles | Shows |
|-------|---------|-------|
| Suspense | Loading state (Promise pending) | Loading spinner/skeleton |
| ErrorBoundary | Errors (Promise rejected, render crash) | Error UI with retry |

### What Error Boundaries DON'T Catch

| Not caught | Why | Fix |
|-----------|-----|-----|
| Event handlers | Not during rendering | try/catch inside handler |
| Async code (setTimeout, fetch) | Not during rendering | try/catch in async function |
| Server-side rendering | Different execution model | Server error handling |
| Errors in the boundary itself | Can't catch own errors | Wrap in another boundary |

---

## Suspense for Data Fetching (React 18+)

### The Concept

Suspense isn't just for lazy loading — it works for ANY async operation. A component can "suspend" while waiting for data.

```jsx
// With React 19's `use` hook or Suspense-compatible library
function UserProfile({ userId }) {
  const user = use(fetchUser(userId)); // Suspends while loading
  return <div>{user.name}</div>; // Only runs after data is ready
}

<Suspense fallback={<ProfileSkeleton />}>
  <UserProfile userId="123" />
</Suspense>
```

### Suspense-Compatible Data Sources
- React Query (`suspense: true` option)
- Relay
- Next.js App Router (uses Suspense internally)
- React 19's `use()` hook
- Any library that "throws a Promise" during render

### You CANNOT Just Throw a Promise

```jsx
// ❌ This doesn't work — you need a proper Suspense integration
function BadComponent() {
  const [data, setData] = useState(null);
  if (!data) throw fetch('/api/data'); // Don't do this!
}
```

You need a caching layer that:
1. Throws the Promise on first read (triggers Suspense)
2. Caches the result
3. Returns the cached result on subsequent reads

---

## Streaming SSR & Selective Hydration

### Traditional SSR
1. Server renders ENTIRE page to HTML → waits for ALL data
2. Sends complete HTML to browser
3. Browser downloads ALL JavaScript
4. Hydrates ENTIRE page at once

### Streaming SSR with Suspense (React 18)
1. Server starts sending HTML immediately
2. When a Suspense boundary's content is ready, it streams that chunk
3. Browser can start hydrating parts that arrived first
4. Slow parts show their fallback, then stream in when ready

```jsx
// Header streams immediately, Dashboard streams when data is ready
<Suspense fallback={<HeaderSkeleton />}>
  <Header />
</Suspense>
<Suspense fallback={<DashboardSkeleton />}>
  <Dashboard /> {/* Waits for data, streams when ready */}
</Suspense>
```

### Selective Hydration
React can hydrate components independently. If user clicks on a section that hasn't hydrated yet, React **prioritizes** hydrating THAT section first — making it interactive sooner.

---

## The Complete Pattern

```jsx
function App() {
  return (
    <ErrorBoundary fallback={<ErrorPage />}>
      <Navigation />
      <Suspense fallback={<PageLoader />}>
        <Routes>
          <Route path="/" element={<Home />} />
          <Route path="/dashboard" element={<LazyDashboard />} />
        </Routes>
      </Suspense>
    </ErrorBoundary>
  );
}
```

---

## Interview Q&A

**Q: What is code splitting and how does React implement it?**

**Ideal Answer:**

- Code splitting is the technique of breaking your JavaScript bundle into smaller chunks that are loaded on demand, rather than loading everything upfront
- React implements this with `React.lazy` and dynamic `import()`
- `React.lazy` takes a function that returns a dynamic import Promise. The first time the component renders, React triggers the import, and the bundler (Webpack/Vite) has already split that module into a separate chunk file
- While the chunk downloads, React needs a **Suspense boundary** to show a fallback. Once loaded, the module is cached and renders normally
- The most common pattern is route-based splitting — each page is a separate chunk loaded only when the user navigates there
- You can also split heavy components like modals or charts that aren't always visible

---

**Q: How does Suspense work?**

**Ideal Answer:**

- Suspense is a component that handles async rendering by catching Promises thrown by its children
- When a child component isn't ready — either because its code is still loading (React.lazy) or its data isn't available yet (Suspense for data fetching) — it throws a Promise
- Suspense catches that Promise and shows a fallback UI. When the Promise resolves, Suspense re-renders and the child component renders normally
- You can nest Suspense boundaries for granular loading states — each section of the page can have its own skeleton
- In React 18, Suspense also enables:
  - **Streaming SSR** — the server can send HTML progressively as each Suspense boundary resolves
  - **Selective hydration** — React prioritizes hydrating the section the user is interacting with

---

**Q: What is an Error Boundary and why is it a class component?**

**Ideal Answer:**

- An Error Boundary is a component that catches JavaScript errors in its child tree during rendering and shows a fallback UI instead of crashing the entire app
- It uses two lifecycle methods:
  - `getDerivedStateFromError` — to update state and show the fallback
  - `componentDidCatch` — to log the error
- It must be a class component because there's no hook equivalent for catching render-phase errors
- The React team hasn't added a `useErrorBoundary` hook because error boundaries need to catch errors thrown during rendering of CHILDREN — which is fundamentally different from how hooks work (they run inside a single component)
- Libraries like react-error-boundary provide a wrapper that makes it feel more modern, but under the hood it's still a class
- Error boundaries don't catch errors in event handlers, async code, or server-side rendering — only errors during the React render/commit lifecycle

---

**Q: How would you handle a failed lazy import (chunk load failure)?**

**Ideal Answer:**

- Wrap the Suspense boundary in an Error Boundary
- When a lazy import fails — due to network error, server down, or a stale chunk after deployment — the Promise rejects, which triggers the Error Boundary
- The Error Boundary shows an error UI with a retry button
- For the retry, either reload the page or implement a retry mechanism that re-attempts the dynamic import
- A common pattern after deployments is to catch chunk load errors specifically and prompt the user to refresh, since the old chunk URLs may no longer exist on the server

---

*Back to: [Day 5 Summary](./summary.md)*
