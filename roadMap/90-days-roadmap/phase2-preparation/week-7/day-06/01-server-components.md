# React Server Components & Modern React

## What Are React Server Components?

### Interview-Ready Definition

React Server Components (RSC) are components that run **exclusively on the server**. They never ship JavaScript to the client, can directly access databases/file systems, and render to HTML that's streamed to the browser. They're the default in Next.js App Router — you only add `"use client"` when you need interactivity.

---

## Server Components vs Client Components

| | Server Components | Client Components |
|--|-------------------|-------------------|
| Where they run | Server only | Server (SSR) + Client (hydration) |
| Directive | None (default in App Router) | `"use client"` at top of file |
| Can use | async/await, DB queries, fs, env vars, heavy libs | useState, useEffect, event handlers, browser APIs |
| Cannot use | useState, useEffect, onClick, browser APIs | Direct DB/fs access (security) |
| Bundle impact | **Zero JS** sent to client | JS sent for interactivity |
| Re-renders | Never (static after initial render) | Yes (state changes trigger re-render) |
| Best for | Data fetching, static content, layouts | Interactivity, forms, animations, modals |

### Examples

```jsx
// Server Component (default — no directive needed)
async function UserProfile({ userId }) {
  // Direct database access — runs on server only
  const user = await db.users.findById(userId);
  
  return (
    <div>
      <h1>{user.name}</h1>
      <p>{user.bio}</p>
      <FollowButton userId={userId} /> {/* Client component for interactivity */}
    </div>
  );
}

// Client Component — needs "use client" directive
"use client";
import { useState } from 'react';

function FollowButton({ userId }) {
  const [following, setFollowing] = useState(false);
  
  async function handleClick() {
    await fetch(`/api/follow/${userId}`, { method: 'POST' });
    setFollowing(true);
  }
  
  return (
    <button onClick={handleClick}>
      {following ? 'Following' : 'Follow'}
    </button>
  );
}
```

### The Mental Model

> **Server Components** = the "static shell" (layout, data, navigation)
> **Client Components** = the "interactive islands" (buttons, forms, modals)

Default to Server. Add `"use client"` only where you NEED interactivity.

---

## SSR vs Server Components — They're Different!

| | Traditional SSR | Server Components |
|--|----------------|-------------------|
| What it does | Renders ALL components to HTML on server, then hydrates ALL on client | Some components ONLY run on server, never hydrate |
| JS sent | All component JS sent to client | Only Client Component JS sent |
| After initial load | Everything becomes interactive (full hydration) | Server Components stay static, only Client Components hydrate |
| Data fetching | useEffect on client or getServerSideProps | Directly in component (async/await) |
| Re-renders | All components can re-render on client | Server Components never re-render on client |

**Key insight:** SSR is about WHEN you render (server first, then client takes over). Server Components are about WHERE you render (some components ONLY on server, forever).

---

## Hydration

### What It Is

After the server sends HTML, the browser needs to make it interactive. Hydration is the process of:
1. Downloading the JavaScript bundle
2. Parsing and executing it
3. Attaching event listeners to the existing HTML
4. Making the page interactive

### Why It's Expensive

- Must download ALL JS for the page (even if user only interacts with one button)
- Must parse and execute ALL of it before anything is interactive
- During hydration, the page LOOKS ready but DOESN'T respond to clicks
- This gap is called "uncanny valley" — frustrating for users

### Selective Hydration (React 18)

Instead of hydrating everything at once:
1. Each Suspense boundary can hydrate independently
2. React prioritizes hydrating what the user is interacting with
3. If user clicks a section that hasn't hydrated yet → React hydrates it FIRST

```jsx
<Layout> {/* Hydrates first (small) */}
  <Suspense fallback={<NavSkeleton />}>
    <Navigation /> {/* Hydrates independently */}
  </Suspense>
  <Suspense fallback={<ContentSkeleton />}>
    <MainContent /> {/* Hydrates independently */}
  </Suspense>
  <Suspense fallback={<SidebarSkeleton />}>
    <Sidebar /> {/* Hydrates independently — last priority */}
  </Suspense>
</Layout>
```

---

## Streaming SSR

### Traditional SSR (Waterfall)

```
Server: Fetch ALL data (3s) → Render ALL HTML → Send complete HTML
Browser: Receive HTML → Download ALL JS → Hydrate ALL → Interactive
```

User sees nothing for 3+ seconds.

### Streaming SSR (Progressive)

```
Server: Start sending HTML immediately
  → Header HTML sent (instant)
  → Navigation HTML sent (200ms)
  → Main content still loading... send skeleton
  → Main content ready → stream it in (2s)
Browser: Start rendering as chunks arrive
  → Hydrate header immediately
  → Hydrate nav when its JS loads
  → Show skeleton for main content
  → Replace skeleton when content streams in
```

User sees content progressively — much better perceived performance.

### How Suspense Enables Streaming

```jsx
// Each Suspense boundary = a streaming point
async function Page() {
  return (
    <div>
      <Header /> {/* Streams immediately (no data needed) */}
      
      <Suspense fallback={<ProductsSkeleton />}>
        <ProductList /> {/* Streams when DB query completes */}
      </Suspense>
      
      <Suspense fallback={<ReviewsSkeleton />}>
        <Reviews /> {/* Streams when reviews API responds */}
      </Suspense>
    </div>
  );
}
```

Slow data (reviews from external API) doesn't block fast content (header, products from DB).

---

## The Composition Rules

### ✅ Server Component can render Client Component

```jsx
// Server Component
async function Page() {
  const data = await fetchData();
  return <ClientForm initialData={data} />; // ✅ Pass data as props
}
```

### ❌ Client Component cannot import Server Component

```jsx
"use client";
import ServerComponent from './ServerComponent'; // ❌ Error!

function ClientWrapper() {
  return <ServerComponent />; // Can't do this
}
```

### ✅ Client Component can render Server Component via children

```jsx
// Server Component passes Server Component as children to Client Component
async function Page() {
  return (
    <ClientLayout> {/* Client Component */}
      <ServerContent /> {/* Server Component passed as children — works! */}
    </ClientLayout>
  );
}

"use client";
function ClientLayout({ children }) {
  const [sidebar, setSidebar] = useState(true);
  return (
    <div>
      <button onClick={() => setSidebar(!sidebar)}>Toggle</button>
      {children} {/* Server Component renders here ✅ */}
    </div>
  );
}
```

---

## Interview Q&A

**Q: What are React Server Components?**

**Ideal Answer:**

"Server Components are React components that run exclusively on the server and never ship JavaScript to the client. They can directly access databases, file systems, and environment variables. Their output is streamed as HTML/RSC payload to the browser.

The key benefit is zero bundle impact — a Server Component can use a 500KB markdown parser, and the client downloads 0 bytes of that library. Only the rendered HTML is sent.

In Next.js App Router, components are Server Components by default. You add 'use client' only when you need interactivity (useState, useEffect, event handlers). The mental model is: Server Components are the static shell, Client Components are interactive islands within that shell."

---

**Q: What's the difference between SSR and Server Components?**

**Ideal Answer:**

"SSR is about WHEN you render — the server renders components to HTML first for fast initial paint, then the client downloads all the JavaScript and hydrates everything to make it interactive. All components eventually run on the client.

Server Components are about WHERE you render — some components ONLY ever run on the server. They never hydrate, never ship JS to the client, and never re-render on the client. Only components marked with 'use client' send JavaScript to the browser.

SSR reduces time-to-first-paint. Server Components reduce bundle size and enable direct server-side data access. They're complementary — in Next.js App Router, you get both: Server Components are SSR'd and streamed, Client Components are SSR'd and then hydrated."

---

**Q: What is hydration and why is it expensive?**

**Ideal Answer:**

"Hydration is the process of making server-rendered HTML interactive. After the browser receives HTML from the server, it downloads the JavaScript bundle, parses it, executes it, and attaches event listeners to the existing DOM nodes.

It's expensive because the browser must download, parse, and execute ALL the JavaScript before anything becomes interactive. During this time, the page looks ready but doesn't respond to clicks — called the 'uncanny valley.' For large apps, this can take several seconds on slow devices.

React 18 improves this with selective hydration — each Suspense boundary hydrates independently, and React prioritizes hydrating whatever the user is trying to interact with. Server Components further reduce the problem by eliminating JS entirely for static parts of the page."

---

*Back to: [Day 6 Summary](./summary.md)*
