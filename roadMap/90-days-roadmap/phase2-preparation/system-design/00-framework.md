# Frontend System Design — The RADIO+ Framework

## Why You Need a Framework

Without a structure, candidates:
- Ramble and jump between topics
- Spend 30 minutes on components and 0 on data/performance
- Miss entire sections (edge cases, accessibility, offline)
- Can't manage time (run out before covering important parts)

**With a framework:** You hit every section, manage time, and sound structured — which is what interviewers expect at senior level.

---

## The RADIO+ Framework (45 Minutes)

Based on the industry-standard **RADIO** framework (Requirements, Architecture, Data Model, Interface, Optimizations) — enhanced with additional senior-level sections.

| # | Section | Time | What You Cover | RADIO Mapping |
|---|---------|------|---------------|---------------|
| 1 | **R**equirements | 5 min | Functional, non-functional, constraints, scale | R |
| 2 | **A**rchitecture | 8 min | Component hierarchy, data flow, modules, communication patterns | A |
| 3 | **D**ata Model | 7 min | State shape (TypeScript), API response types, data transformations | D |
| 4 | **I**nterface (API Design) | 10 min | Component APIs (props), REST/WS endpoints, hook interfaces, events | I |
| 5 | **O**ptimizations | 5 min | Performance, lazy loading, virtualization, caching | O |
| 6 | **+** Deep Dive (Edge Cases, Security, Scale) | 10 min | Error handling, offline, a11y, security, monitoring, "what at 10x?" | + |

**Memory aid:** RADIO+ = the radio dial, turned up to senior level.

---

## Why RADIO+ Over Plain RADIO

| RADIO (standard) | RADIO+ (our enhancement) |
|-----------------|--------------------------|
| Covers the basics well | Adds security, monitoring, scalability |
| Good for mid-level | Targets senior/staff level |
| 5 sections | 6 sections (Deep Dive combines edge cases + senior topics) |
| Stops at "optimizations" | Continues to "what breaks at scale?" |

---

## Section 1: Requirements Clarification (5 min)

### Why This Section Matters

- Shows you don't jump to solutions without understanding the problem
- Narrows scope (you can't design everything in 45 min)
- Demonstrates product thinking (not just engineering)
- Gives you time to THINK while asking questions

### What to Ask

**Functional Requirements (What does it DO?):**
- "What are the core features? What's the MVP vs nice-to-have?"
- "Who are the users? What's the primary use case?"
- "What actions can users take?"

**Non-Functional Requirements (How well does it do it?):**
- "What's the expected scale? (users, data volume, concurrent connections)"
- "What are the performance targets? (load time, interaction latency)"
- "Does it need to work offline?"
- "Is real-time important? How real-time? (ms vs seconds)"

**Constraints:**
- "What browsers/devices must we support?"
- "Any accessibility requirements? (WCAG level)"
- "Is SEO important?"
- "Are there existing APIs or is the API design up to me?"

### How to Present

> "Before I dive into the design, let me clarify a few requirements..."
> *(Ask 3-5 questions)*
> "Great. Based on that, I'll focus on [core features] and mention [nice-to-haves] at the end if we have time."

### Pro Tip: State Your Assumptions

If the interviewer says "up to you," state your assumption explicitly:

> "I'll assume we're targeting modern browsers, ~10K concurrent users, and real-time updates within 1-2 seconds. I'll call out where my design would change at higher scale."

---

## Section 2: Architecture (8 min)

### What to Cover

1. **Component hierarchy** — top-level layout, major sections
2. **Data flow** — unidirectional, where state lives, how it flows
3. **Key modules** — what are the 3-5 major pieces and their responsibilities?
4. **Communication patterns** — REST, WebSocket, SSE, polling?
5. **Component layers** — container vs presentational vs shared

### How to Present

Draw (or describe) a diagram:

```
┌─────────────────────────────────────────────┐
│ App Shell                                    │
├──────────┬──────────────────────────────────┤
│ Sidebar  │ Main Content                      │
│          │ ┌──────────────────────────────┐  │
│ - Nav    │ │ Header (search, user menu)   │  │
│ - Lists  │ ├──────────────────────────────┤  │
│          │ │ Content Area                 │  │
│          │ │ (varies by route/feature)    │  │
│          │ ├──────────────────────────────┤  │
│          │ │ Footer / Action Bar          │  │
│          │ └──────────────────────────────┘  │
└──────────┴──────────────────────────────────┘
```

Then describe the component tree:

```
<App>
  ├── <ConversationList>          // Props: conversations[], onSelect
  │     └── <ConversationItem>    // Props: conversation, isActive
  ├── <ChatWindow>                // Props: activeConversation
  │     ├── <MessageList>         // Props: messages[], isLoading
  │     │     └── <Message>       // Props: message, isMine
  │     ├── <TypingIndicator>     // Props: typingUsers[]
  │     └── <MessageInput>        // State: draft, attachments
  └── <UserPresence>              // Props: onlineUsers[]
```

Then explain the data flow:

```
User Action → Event Handler → State Update → Re-render
                                    ↕
                              API Layer (REST/WS)
                                    ↕
                              Server/Backend
```

### Component Layers

| Layer | Responsibility | Example |
|-------|---------------|---------|
| Page/Container | Data fetching, routing, orchestration | ChatPage |
| Feature | Business logic, state management | ChatWindow |
| UI/Presentational | Pure rendering, no business logic | MessageBubble |
| Shared/Design System | Reusable across features | Button, Modal, Avatar |

### Communication Patterns

| Pattern | Use when | Example |
|---------|----------|---------|
| REST (HTTP) | CRUD operations, one-time fetches | Load messages, send message |
| WebSocket | Bidirectional real-time | Chat, collaborative editing |
| Server-Sent Events (SSE) | Server → client only (one-way) | Notifications, live scores |
| Polling | Simple real-time, no WS infrastructure | Dashboard refresh every 30s |
| GraphQL | Complex data requirements, multiple entities | Social feed with nested data |

### Key Phrases to Use

- "The architecture follows a unidirectional data flow..."
- "I'd separate this into N major modules: [list them with responsibilities]..."
- "The communication layer uses [WebSocket/REST/SSE] because [specific reason]..."
- "State is managed at [this level] because [reason — colocation, sharing, persistence]..."
- "I'd use a layered component architecture: pages → features → UI → shared..."

---

## Section 3: Data Model (7 min)

### Why This Section Exists Separately

Many candidates jump from "here are my components" to "here's the API endpoint." They skip the crucial middle: **what does the data actually look like?**

Interviewers want to see you think about:
- What is the shape of state? (TypeScript interfaces)
- Where does each piece of state live? (server vs client vs URL)
- How is data normalized? (avoid duplication)
- What transformations happen between API response and UI?

### What to Cover

**1. Client State Shape (TypeScript)**

```typescript
// Define the core data types
interface Message {
  id: string;
  conversationId: string;
  senderId: string;
  content: string;
  timestamp: number;
  status: 'sending' | 'sent' | 'delivered' | 'read';
  attachments?: Attachment[];
}

interface Conversation {
  id: string;
  participants: User[];
  lastMessage: Message | null;
  unreadCount: number;
  type: 'direct' | 'group';
}

// Application state shape
interface AppState {
  conversations: Record<string, Conversation>;  // normalized by ID
  messages: Record<string, Message[]>;           // grouped by conversationId
  activeConversationId: string | null;
  connectionStatus: 'connected' | 'reconnecting' | 'disconnected';
  typingIndicators: Record<string, string[]>;    // conversationId → userIds
}
```

**2. State Categorization**

| State Type | Where It Lives | Example |
|-----------|---------------|---------|
| Server state | React Query / SWR cache | Messages, user profiles, conversations |
| Client UI state | Zustand / useState | Active conversation, sidebar open, modal state |
| URL state | Router params / searchParams | Current conversation ID, search query |
| Form state | React Hook Form / useState | Message draft, search input |
| Real-time state | WebSocket + local update | Typing indicators, online status, new messages |
| Derived state | Computed (useMemo / selectors) | Unread count, filtered list, sorted conversations |

**3. Data Normalization**

```typescript
// ❌ Nested (duplicated data, hard to update)
{
  conversations: [
    { id: '1', lastMessage: { id: 'm1', sender: { id: 'u1', name: 'Alice' } } },
    { id: '2', lastMessage: { id: 'm2', sender: { id: 'u1', name: 'Alice' } } }
  ]
}
// If Alice changes her name, you must update EVERY occurrence

// ✅ Normalized (single source of truth)
{
  users: { 'u1': { id: 'u1', name: 'Alice' } },
  messages: { 'm1': { id: 'm1', senderId: 'u1', ... } },
  conversations: { '1': { id: '1', lastMessageId: 'm1', ... } }
}
// Update Alice's name in ONE place
```

### Key Phrases

- "I'd normalize the data to avoid duplication — entities stored by ID in a flat map..."
- "The state shape separates server state (React Query) from client UI state (Zustand)..."
- "Derived state like unread counts is computed via selectors, not stored separately..."

---

## Section 4: Interface / API Design (10 min)

### What "Interface" Means in Frontend System Design

It's NOT just REST endpoints. It's THREE levels of interface:

1. **Server ↔ Client API** — REST endpoints, WebSocket events, GraphQL queries
2. **Component ↔ Component API** — Props, callbacks, context, events
3. **Hook API** — What custom hooks expose to components

### Level 1: Server API Design

```typescript
// REST Endpoints
GET    /api/conversations                    → ConversationList
GET    /api/conversations/:id/messages?cursor=X&limit=20  → MessagePage
POST   /api/conversations/:id/messages       → Message (created)
PATCH  /api/messages/:id/read               → void
GET    /api/users/search?q=term             → User[]

// WebSocket Events (bidirectional)
// Client → Server:
{ type: 'message:send', payload: { conversationId, content } }
{ type: 'typing:start', payload: { conversationId } }
{ type: 'typing:stop', payload: { conversationId } }

// Server → Client:
{ type: 'message:new', payload: Message }
{ type: 'message:status', payload: { messageId, status } }
{ type: 'typing:update', payload: { conversationId, userId, isTyping } }
{ type: 'presence:update', payload: { userId, status } }
```

**Pagination strategy:**

| Strategy | Use when |
|----------|----------|
| Cursor-based | Real-time data, infinite scroll (messages, feeds) |
| Offset-based | Static data, page numbers (search results) |

### Level 2: Component Interface (Props API)

```typescript
// Key component interfaces
interface MessageListProps {
  conversationId: string;
  onScrollToTop: () => void;      // trigger load more
  onMessageVisible: (id: string) => void;  // mark as read
}

interface MessageInputProps {
  conversationId: string;
  onSend: (content: string, attachments?: File[]) => void;
  onTypingStart: () => void;
  onTypingStop: () => void;
  disabled?: boolean;
  placeholder?: string;
}

interface ConversationListProps {
  conversations: Conversation[];
  activeId: string | null;
  onSelect: (id: string) => void;
  onSearch: (query: string) => void;
}
```

### Level 3: Hook Interface

```typescript
// What the hook exposes — its "API"
function useChat(conversationId: string) {
  return {
    // Data
    messages: Message[];
    isLoading: boolean;
    error: Error | null;
    hasMore: boolean;
    
    // Actions
    sendMessage: (content: string) => void;
    loadMore: () => void;
    markAsRead: (messageId: string) => void;
    
    // Real-time
    typingUsers: User[];
    connectionStatus: 'connected' | 'reconnecting' | 'disconnected';
  };
}
```

### Key Phrases

- "The component API is designed for flexibility — MessageList doesn't know WHERE messages come from..."
- "I'd use cursor-based pagination for messages because new items are constantly added at the top..."
- "The WebSocket protocol uses a typed event system — each event has a `type` discriminator..."
- "The hook abstracts the complexity — components don't know about WebSocket vs REST..."

---

---

## Section 5: Performance & Optimization (5 min)

### What to Cover

Pick 3-4 most relevant optimizations for THIS specific problem:

| Optimization | When to Mention |
|-------------|----------------|
| Virtualization | Long lists (messages, products, feeds) |
| Code splitting | Multiple routes/heavy features |
| Lazy loading | Images, below-fold content |
| Debouncing | Search input, resize handlers |
| Memoization | Expensive derived data, stable callbacks |
| Pagination/Infinite scroll | Large datasets |
| Image optimization | Image-heavy UIs (e-commerce, gallery) |
| Web Workers | Heavy computation (search, sorting) |
| Service Worker | Offline support, caching |

### How to Present

> "For performance, the three biggest concerns here are:
> 1. **Message list** — could have thousands of messages, so I'd virtualize with react-virtuoso
> 2. **Image attachments** — lazy load with IntersectionObserver, serve WebP with fallback
> 3. **Search** — debounce input by 300ms, cancel previous requests with AbortController"

### Pro Tip: Mention Metrics

> "I'd target: LCP under 2.5s, FID under 100ms, and message delivery latency under 200ms."

---

## Section 6: Deep Dive — Edge Cases, Security, Scale (10 min)

### Why This Section Separates Senior from Mid-Level

Mid-level candidates stop at "it works." Senior candidates ask: "What happens when it DOESN'T work? What happens at 10x scale? What are the security implications?"

### 6A: Error Handling & Resilience

| Scenario | Strategy |
|----------|---------|
| API failure (500) | Retry with exponential backoff (1s, 2s, 4s, max 30s), show error toast, offer retry button |
| Network offline | Queue actions locally, sync when back online, show "offline" banner |
| WebSocket disconnect | Auto-reconnect with backoff, show "reconnecting..." status, replay missed events |
| Stale data | Show stale with "last updated X ago" indicator, background refetch |
| Optimistic update failure | Rollback UI state, show error, offer retry |
| Chunk load failure (deploy) | Error boundary with "New version available, please refresh" |
| Rate limiting (429) | Respect Retry-After header, queue requests, show throttle indicator |

### 6B: Offline Support (if applicable)

```
Online → Normal operation
         ↓ (network drops)
Offline → Queue writes locally (IndexedDB/localStorage)
         → Show "offline" indicator
         → Read from cache (stale data is better than no data)
         ↓ (network returns)
Sync    → Replay queued writes in order
         → Resolve conflicts (last-write-wins or merge)
         → Refresh stale data
         → Remove "offline" indicator
```

### 6C: Security Considerations

| Threat | Prevention |
|--------|-----------|
| **XSS** (Cross-Site Scripting) | Sanitize user-generated content before rendering. Never use `dangerouslySetInnerHTML` with user input. Use DOMPurify for rich text. |
| **CSRF** | Use SameSite cookies, CSRF tokens for state-changing requests |
| **Auth token exposure** | Store in httpOnly cookies (not localStorage). Short-lived access tokens + refresh tokens. |
| **Input injection** | Validate and sanitize all inputs client-side AND server-side |
| **Sensitive data in state** | Don't store passwords/tokens in Redux/Zustand (visible in DevTools) |
| **Dependency attacks** | Lock versions, audit with `npm audit`, use Snyk/Socket |
| **Open redirects** | Validate redirect URLs against allowlist |

### 6D: Accessibility

- Keyboard navigation for all interactive elements
- ARIA roles for custom widgets (tabs, modals, comboboxes)
- Focus management (trap in modals, restore on close)
- Screen reader announcements for dynamic content (`aria-live`)
- Color contrast (4.5:1 minimum)
- Reduced motion support (`prefers-reduced-motion`)

### 6E: Monitoring & Observability

| What to Monitor | Tool | Why |
|----------------|------|-----|
| JavaScript errors | Sentry, DataDog RUM | Catch production crashes |
| Performance metrics (Core Web Vitals) | web-vitals library, Lighthouse CI | Track LCP, FID, CLS over time |
| API latency & errors | Custom logging, DataDog | Detect backend degradation |
| User behavior | Analytics (Mixpanel, Amplitude) | Understand usage patterns |
| WebSocket health | Custom heartbeat monitoring | Detect silent disconnections |

### 6F: Scalability — "What Changes at 10x?"

This is a FAVORITE follow-up question. Prepare for it:

| Current Scale | At 10x | What Changes |
|--------------|--------|-------------|
| 1K concurrent users | 10K users | WebSocket → need connection pooling, consider SSE for read-only |
| 100 messages/sec | 1K messages/sec | Virtualization mandatory, batch DOM updates |
| 10 conversations | 100 conversations | Pagination + search, lazy load conversation data |
| 1MB bundle | 10MB bundle | Aggressive code splitting, micro-frontends consideration |
| Single region | Global users | CDN for static assets, edge caching, consider regional API servers |

**How to present:**

> "At current scale, this design works well. If we 10x to [number], I'd change [specific thing] because [reason]. The bottleneck would shift from [X] to [Y]."

### 6G: Trade-offs to Articulate

**Always state trade-offs explicitly.** This is the #1 signal of senior thinking.

Format: "I chose X over Y because Z. The downside is W, which I'd accept because..."

| Decision | Trade-off |
|----------|----------|
| WebSocket vs Polling | Lower latency vs simpler infrastructure |
| Optimistic updates vs Wait | Better UX vs more complex error handling |
| Client-side search vs Server | Instant results vs limited dataset size |
| Normalize state vs Nested | Easier updates vs more complex selectors |
| React Query vs Redux | Better for server state vs more control over cache |
| SSR vs CSR | Better SEO/FCP vs more complex deployment |

---

---

## Time Management Tips

| Situation | What to Do |
|-----------|-----------|
| Interviewer asks deep follow-up | Go deep on that section, skip/shorten others |
| Running out of time | Mention remaining sections briefly: "For performance, I'd focus on virtualization and code splitting. For edge cases, offline queue and error boundaries." |
| Interviewer is quiet | Keep going through your framework — silence means you're doing well |
| You don't know something | "I'm not sure about the exact implementation of [X], but my approach would be [Y] because [reasoning]" |
| Multiple valid approaches | Present both, state trade-offs, pick one with reasoning |

---

## The Opening Statement (Memorize This)

When the interviewer says "Design a [X]":

> "Great. I'll start by clarifying requirements to scope the problem. Then I'll walk through the high-level architecture, define the data model and component interfaces, and finish with optimizations and edge cases — including error handling, security, and scalability. Feel free to redirect me if you'd like me to go deeper on any section."

This tells the interviewer:
- You have a structured approach (RADIO+)
- You won't ramble
- You'll cover senior-level topics (security, scale)
- They can steer the conversation

---

## The Closing Statement

> "To summarize: I've designed [X] with [key architectural decisions]. The main trade-offs are [1-2 trade-offs]. If I had more time, I'd explore [2-3 things]. At 10x scale, the first thing I'd change is [specific thing]."

---

---

## Interview Q&A

**Q: How do you approach a frontend system design question?**

**Ideal Answer:**

- I follow a structured 6-section framework:
  - First, I **clarify requirements** — functional, non-functional, and constraints — to scope the problem
  - Then I sketch the **high-level architecture**: component hierarchy, data flow, and communication patterns
  - Next, I dive into **component design** (key components, their props/state, reusability) and the **data layer** (state management, API design, caching, real-time)
  - I finish with **performance optimizations** specific to the problem and **edge cases** like error handling, offline support, and accessibility
- Throughout, I articulate **trade-offs** — what I chose, what I sacrificed, and why

---

*Next: [01 — Real-Time Chat Application](./01-real-time-chat.md)*
