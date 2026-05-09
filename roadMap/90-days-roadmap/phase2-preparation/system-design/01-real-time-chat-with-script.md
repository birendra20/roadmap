# Real-Time Chat — Interview Script (What to Actually Say)

> This is your word-for-word guide. Component names and architecture patterns are based on CometChat UIKit v6 (with "CometChat" prefix stripped) — you already know these from work, so they'll come naturally under pressure.

---

## 🎬 Opening (30 seconds)

**Say this immediately after the interviewer says "Design a real-time chat application":**

> "Great, I'd love to design this — I've actually built real-time chat systems professionally, so I have hands-on experience here. Let me start by clarifying requirements to scope the problem. Then I'll walk through the high-level architecture, define the data model and component interfaces, and finish with optimizations and edge cases — including error handling, security, and scalability. Feel free to redirect me if you'd like me to go deeper on any section."

**Why this works:** You immediately signal experience AND structure. The interviewer knows you won't ramble.

---

## 📋 Section 1: Requirements (5 min)

### What to Say

> "I'll assume the core features — 1:1 and group messaging, message history with search, read receipts with sent-delivered-read progression, typing indicators, and online/offline presence. These are table stakes for any modern chat app. Let me ask a couple of things that would actually change my architecture:"

Then ask only these (they actually affect design decisions):

1. > "What's the expected scale — 10K concurrent users or millions?"
2. > "Should it work offline — queue messages when disconnected?"
3. > "Are we targeting web only, or also mobile?"

### After They Answer (or say "up to you")

> "Perfect. I'll design for around 10K concurrent users on web, with offline support as a mention but not a deep-dive. I'll target under 200ms message delivery latency. File and image attachments are in scope but I'll focus on the messaging architecture first. Feel free to redirect me if you'd like me to go deeper on any area."

### If They Ask: "Why 200ms latency target?"

> "Chat is one of those UIs where users expect instant feedback. Research shows anything above 200ms starts feeling laggy for real-time communication. Below 100ms is ideal but hard to guarantee at scale, so 200ms is a realistic target that still feels instant to users."

### If They Ask: "Why not include video/voice?"

> "Video and voice are fundamentally different — they require WebRTC, STUN/TURN servers, and media streaming infrastructure. That's almost a separate system. I'd design the chat messaging layer first and add video as a separate module that integrates with the conversation model."

---

## 🏗️ Section 2: Architecture (8 min)

### What to Say

> "Let me sketch out the high-level architecture. I'll break this into the component layers, component tree, and communication strategy."

**Describe the 3-layer architecture:**

> "I'd organize components into three layers. First, a **BaseComponents** layer — these are generic, reusable primitives that know nothing about chat business logic. Things like `List`, `ListItem`, `Avatar`, `SearchBar`, `MessageBubble`, `Date`, `Button`, `ContextMenu`, `Toast`. Second, a **Feature Components** layer — these compose base components with chat-specific logic: `Conversations`, `MessageList`, `MessageComposer`, `MessageHeader`. Third, a **Page/Shell** layer — the `Home` component that stitches features together and handles routing."

**🖊️ DRAW THIS — Component Layer Diagram:**

```mermaid
graph TD
    subgraph "Layer 3: Page/Shell"
        Home --> Sidebar
        Home --> Messages
        Home --> Details
    end

    subgraph "Layer 2: Feature Components"
        Sidebar --> Conversations
        Sidebar --> Users
        Sidebar --> Groups
        Messages --> MessageHeader
        Messages --> MessageList
        Messages --> MessageComposer
        Details --> GroupMembers
    end

    subgraph "Layer 1: Base Components"
        Conversations --> List
        Users --> List
        Groups --> List
        GroupMembers --> List
        List --> ListItem
        ListItem --> Avatar
        ListItem --> Date
        MessageList --> MessageBubble
        MessageBubble --> TextBubble
        MessageBubble --> ImageBubble
        MessageBubble --> FileBubble
        MessageComposer --> EmojiKeyboard
        MessageComposer --> MediaRecorder
        MessageComposer --> SendButtonView
    end

    style Home fill:#4CAF50,color:#fff
    style Conversations fill:#2196F3,color:#fff
    style MessageList fill:#2196F3,color:#fff
    style MessageComposer fill:#2196F3,color:#fff
    style List fill:#FF9800,color:#fff
    style ListItem fill:#FF9800,color:#fff
    style MessageBubble fill:#FF9800,color:#fff
```

**Describe the component tree:**

> "The component tree looks like this:"

```
<Home>
├── <Selector>                         // Tabs: Chats | Users | Groups
│   ├── <SearchBar />                  // Base component — reusable search input
│   └── <Conversations>                // Feature component — uses <List> internally
│       └── <List>                     // Base: generic scrollable list
│           └── <ListItem>             // Base: slot-based row (leading, title, subtitle, trailing, menu)
│               ├── <Avatar />         // Base: user/group image
│               └── <Date />           // Base: formatted timestamp
├── <Messages>                         // Feature: right pane container
│   ├── <MessageHeader />              // Feature: name, avatar, status, actions
│   ├── <MessageList>                  // Feature: scrollable message display
│   │   └── <MessageBubble>            // Base: slot-based bubble (header, content, footer, status, thread)
│   │       ├── <TextBubble />         // Base: text content
│   │       ├── <ImageBubble />        // Base: image content
│   │       ├── <FileBubble />         // Base: file attachment
│   │       └── <AudioBubble />        // Base: voice message
│   └── <MessageComposer>             // Feature: input + attachments + send
│       ├── <MediaRecorder />          // Base: voice recording
│       ├── <EmojiKeyboard />          // Base: emoji picker (code-split)
│       └── <SendButtonView />         // Base: send action
└── <Details />                        // Feature: slide-out info panel
    └── <GroupMembers />               // Feature: member list
```

**Explain the key architectural pattern — Base `List` component:**

> "The critical design decision is the generic `List` base component. It handles ALL the common list concerns — infinite scroll via IntersectionObserver, search with built-in 500ms debounce, loading/error/empty state management, and section headers. Then `Conversations`, `Users`, and `Groups` all compose this same `List` but provide their own `itemView` render function. This avoids duplicating scroll logic, pagination, and state handling across every list in the app."

**Explain the slot pattern on `ListItem`:**

> "Each `ListItem` follows a slot pattern — it accepts `leadingView`, `titleView`, `subtitleView`, `trailingView`, and `menuView` as props. The parent decides what goes in each slot. A conversation item puts avatar in leading, name in title, last message preview in subtitle, timestamp plus unread badge in trailing, and a context menu with delete/mute options in menu. A user item uses the same `ListItem` but puts different content in each slot. Same component, different content — maximum reuse."

**🖊️ DRAW THIS — ListItem Slot Layout:**

```mermaid
graph LR
    subgraph "ListItem (Base Component)"
        direction LR
        L["🟦 leadingView<br/>(Avatar)"]
        subgraph "Body"
            direction TB
            T["titleView<br/>(Name)"]
            S["subtitleView<br/>(Last message / typing...)"]
        end
        TR["trailingView<br/>(Time + Badge)"]
        M["menuView<br/>(⋮ Context Menu)<br/>Shows on hover"]
    end

    L --- Body --- TR
    TR -.- M
```

**🖊️ DRAW THIS — Same ListItem, Different Content:**

```mermaid
graph TD
    subgraph "Conversation Item"
        CL["👤 Avatar"] 
        CT["John Doe"]
        CS["Hey, are you free?"]
        CTR["2:30 PM<br/>🔴 3"]
    end

    subgraph "User Item"
        UL["👤 Avatar"]
        UT["Jane Smith"]
        US["🟢 Online"]
        UTR[""]
    end

    subgraph "Group Item"
        GL["👥 Group Icon"]
        GT["Design Team"]
        GS["5 members"]
        GTR["🔒 Private"]
    end

    BASE["Same &lt;ListItem&gt; component<br/>Different slot content"]
    BASE --> CL
    BASE --> UL
    BASE --> GL
```

**Describe the `MessageBubble` slot pattern:**

> "Similarly, `MessageBubble` is a generic base component with slots: `leadingView` for avatar, `headerView` for sender name, `replyView` for quoted messages, `contentView` for the actual message content — which could be a `TextBubble`, `ImageBubble`, `FileBubble`, or `AudioBubble` — `statusInfoView` for read receipts, `bottomView` for reactions, `footerView` for timestamps, and `threadView` for reply counts. The `MessageList` decides which bubble type to render based on message category and type."

**🖊️ DRAW THIS — MessageBubble Slot Layout:**

```mermaid
graph TD
    subgraph "MessageBubble (alignment: left = incoming)"
        direction TB
        LV["leadingView → 👤 Avatar"]
        HV["headerView → Sender Name"]
        RV["replyView → 💬 Quoted message"]
        CV["contentView → TextBubble | ImageBubble | FileBubble | AudioBubble"]
        SV["statusInfoView → ✓✓ Read receipt + timestamp"]
        BV["bottomView → 👍😂 Reactions"]
        FV["footerView → Timestamp"]
        TV["threadView → 💬 3 replies"]
    end

    subgraph "MessageBubble (alignment: right = outgoing)"
        direction TB
        CV2["contentView → TextBubble"]
        SV2["statusInfoView → ✓✓ Delivered 2:30 PM"]
    end

    subgraph "MessageBubble (alignment: center = action)"
        direction TB
        CV3["contentView → 'John joined the group'"]
    end
```

**Describe communication strategy:**

> "For the communication layer, I'd use a hybrid approach — REST for one-time fetches like loading conversation lists and message history, because those are cacheable. WebSocket for anything real-time — sending messages, receiving messages, typing indicators, and presence updates. File uploads go through REST with multipart form data because we need progress tracking."

**🖊️ DRAW THIS — Data Flow & Communication:**

```mermaid
graph LR
    subgraph "Client"
        UI[React Components]
        Hooks[Custom Hooks<br/>useChat, useWebSocket]
        RQ[React Query<br/>Server State Cache]
        ZS[Zustand<br/>Client State]
    end

    subgraph "Server"
        REST[REST API]
        WS[WebSocket Server]
        DB[(Database)]
        Redis[Redis Pub/Sub]
    end

    UI --> Hooks
    Hooks --> RQ
    Hooks --> ZS
    RQ -->|"GET conversations<br/>GET messages<br/>POST upload"| REST
    Hooks -->|"message:send<br/>typing:start/stop<br/>message:read<br/>ping"| WS
    WS -->|"message:new<br/>message:status<br/>typing:update<br/>presence:update"| Hooks
    REST --> DB
    WS --> Redis
    Redis --> WS

    style UI fill:#4CAF50,color:#fff
    style WS fill:#E91E63,color:#fff
    style REST fill:#2196F3,color:#fff
```

**🖊️ DRAW THIS — Communication Strategy Table:**

```mermaid
graph TD
    subgraph "REST (One-time, Cacheable)"
        R1["GET /conversations"]
        R2["GET /messages?cursor=X"]
        R3["POST /upload (multipart)"]
        R4["GET /search?q=term"]
        R5["PATCH /read"]
    end

    subgraph "WebSocket (Real-time, Bidirectional)"
        W1["message:send → message:new"]
        W2["typing:start → typing:update"]
        W3["typing:stop → typing:update"]
        W4["message:read → message:status"]
        W5["ping → pong"]
    end
```

### If They Ask: "Why not just use WebSocket for everything?"

> "WebSocket is great for real-time bidirectional communication, but it has downsides for one-time fetches. REST gives us HTTP caching, CDN support, and simpler error handling with status codes. Also, if the WebSocket disconnects temporarily, we don't want to lose the ability to load historical data. The hybrid approach gives us the best of both worlds — REST for reliability and caching, WebSocket for low-latency real-time events."

### If They Ask: "Why this layered component architecture?"

> "Three reasons. First, **reusability** — the `List` component is used by Conversations, Users, Groups, and GroupMembers. Write the infinite scroll logic once, use it everywhere. Second, **testability** — base components have no business logic, so they're trivial to unit test. Feature components can be tested with mocked data. Third, **team scalability** — one developer can work on the MessageComposer feature while another works on Conversations, because they share base components but don't depend on each other."

### If They Ask: "Why Zustand over Redux?"

> "For this use case, most of our state is server state — messages, conversations, user data — which React Query handles beautifully with caching, background refetch, and stale-while-revalidate. The remaining client state — active conversation, connection status, typing indicators — is simple enough that Zustand's lightweight API is perfect. Redux would add boilerplate without giving us much benefit here."

### If They Ask: "Why not Server-Sent Events instead of WebSocket?"

> "SSE is one-directional — server to client only. For chat, we need bidirectional communication. The client needs to send messages, typing events, and read receipts TO the server in real-time. With SSE, we'd need a separate REST call for every client-to-server event, which adds latency and complexity. WebSocket gives us a single persistent connection for both directions."

---

## 💾 Section 3: Data Model (7 min)

### What to Say

> "Now let me define the data model. I'll start with the core TypeScript interfaces, then explain where each piece of state lives and how it's managed."

**Walk through the types:**

> "The core entities are User, Message, and Conversation. A User has an id, name, avatar, a status — online, offline, or away — and a lastSeen timestamp. A Message has an id, conversationId, senderId, content, a type discriminator — text, image, file, audio, or action — a category — message, custom, action, call, or interactive — a timestamp, and a status field that progresses through sending, sent, delivered, and read. It can optionally have a replyTo for threaded replies, attachments, and a deletedAt for soft deletes."

> "A Conversation has an id, a type — user or group — a conversationWith field that's either a User or Group object, lastMessage, unreadCount, and updatedAt. This mirrors how the data actually flows from the server."

**Explain state management with useReducer pattern:**

> "For state management in the Conversations component, I'd use `useReducer` with a typed action discriminator. The state holds the conversation list, fetch state as a state machine — loading, loaded, empty, or error — a typing indicator map keyed by user/group ID, and the logged-in user. Actions are things like `appendConversations`, `removeConversation`, `addTypingIndicator`, `removeTypingIndicator`, `updateConversationLastMessageAndPlaceAtTheTop`. This gives us predictable state transitions and makes it easy to handle complex operations like moving a conversation to the top when a new message arrives."

**🖊️ DRAW THIS — State Machine for List States:**

```mermaid
stateDiagram-v2
    [*] --> Loading: Component mounts
    Loading --> Loaded: Data fetched (list.length > 0)
    Loading --> Empty: Data fetched (list.length === 0)
    Loading --> Error: Fetch failed
    
    Loaded --> Loading: Pull to refresh
    Loaded --> Loaded: Append more items (scroll)
    Loaded --> Empty: Last item deleted
    
    Empty --> Loaded: New message arrives
    
    Error --> Loading: Retry clicked
    
    note right of Loading: Show shimmer/skeleton
    note right of Loaded: Show list + items
    note right of Empty: Show empty illustration
    note right of Error: Show error + retry button
```

**🖊️ DRAW THIS — Reducer Actions Flow:**

```mermaid
flowchart TD
    A[New Message Arrives via WS] --> B{Conversation exists in list?}
    B -->|Yes| C[Clone conversation]
    B -->|No| D[Create from message via SDK helper]
    C --> E[Update lastMessage]
    D --> E
    E --> F[Increment unreadCount]
    F --> G[Move to top of list]
    G --> H[dispatch: fromUpdateConversationListFn]

    I[Typing Event Arrives] --> J{Sender in conversation list?}
    J -->|Yes| K[Add to typingIndicatorMap]
    J -->|No| L[Ignore]
    K --> M[UI shows 'typing...' in subtitle]

    N[3s timeout / typing:stop] --> O[Remove from typingIndicatorMap]
    O --> P[UI shows last message again]
```

**Explain state ownership:**

> "For state ownership: the conversation list and messages live in a request builder pattern — fetch with pagination, cache locally, append on scroll. The active conversation is client-side UI state. Typing indicators are ephemeral — stored in a Map, added on typing:start, removed on typing:stop. Connection status is global. Message drafts stay in local component state."

**🖊️ DRAW THIS — State Categorization Table (say this out loud):**

> "Let me categorize where each piece of state lives:"

| State Type | Where It Lives | Examples |
|-----------|---------------|----------|
| Server state | Request builder + local cache | Conversations list, messages, user profiles |
| Client UI state | useReducer / Zustand | Active conversation, sidebar open, modal state |
| URL state | Router params | Current conversation ID, search query |
| Form state | useState (local) | Message draft, search input text |
| Real-time ephemeral | Map in reducer | Typing indicators, online presence |
| Derived state | Computed (useMemo) | Unread count badge, filtered conversations |

> "The key insight is: server state is fetched and cached, client state is local-only, and real-time state is ephemeral — it changes rapidly and never needs persistence."

### If They Ask: "Why useReducer over useState?"

> "The Conversations component has complex state transitions — when a new message arrives, you need to find the conversation, update its lastMessage, increment unreadCount, and move it to the top of the list. With useState, that's multiple setState calls that can cause race conditions. With useReducer, it's a single atomic dispatch that handles all the logic in one place. It also makes the state transitions explicit and testable — you can unit test the reducer function in isolation."

### If They Ask: "Why cursor-based pagination over offset?"

> "With offset pagination, if a new message arrives while you're paginating, all the offsets shift and you either miss a message or see a duplicate. Cursor-based pagination uses a stable reference point — like a message ID or timestamp — so new messages don't affect your position in the history. For a real-time chat where messages are constantly being added, cursor-based is the only reliable approach."

### If They Ask: "How do you handle the typing indicator map?"

> "The typing indicator map is keyed by the conversation partner's ID — userId for 1:1, groupId for groups. When a typing:start event arrives, I check if the sender matches any conversation in the list. If yes, I add it to the map. When typing:stop arrives, I remove it. I also auto-remove after 3 seconds of no update as a safety net — in case the stop event is lost. The map is separate from the conversation list so typing updates don't trigger a full list re-render."

---

## 🔌 Section 4: Interface / API Design (10 min)

### What to Say

> "Now for the interface design. In frontend system design, 'interface' means three levels: the component props API, the hook API, and the server API."

**Component Props API — the slot/render pattern:**

> "The key design principle is **props-driven composition with slots**. Let me walk through the main components:"

> "`Conversations` accepts: `itemView` as a render function to completely override how each conversation renders, OR granular slot overrides — `leadingView`, `titleView`, `subtitleView`, `trailingView` — each receiving the conversation object and returning JSX. It also accepts `searchView` to inject a custom search component, `showSearchBar` boolean, `onSearchBarClicked` callback, `onItemClick` callback, `options` function that returns context menu actions per conversation, `loadingView`, `emptyView`, `errorView` for state customization, and a `conversationsRequestBuilder` for configuring the fetch."

> "`MessageBubble` accepts slot props: `leadingView`, `headerView`, `replyView`, `contentView`, `statusInfoView`, `bottomView`, `footerView`, `threadView`, plus `options` array for the context menu actions, and `alignment` — left for incoming, right for outgoing, center for action messages."

> "`List` is the generic base — it accepts `list` array, `itemView` render function, `onScrolledToBottom` and `onScrolledToTop` for infinite scroll, `state` enum for loading/error/empty/loaded, custom views for each state, `hideSearch`, `searchView`, `onSearch` with built-in debounce, `showSectionHeader` with `sectionHeaderKey` for alphabetical grouping, and `listItemKey` for React keys."

**Hook interface:**

> "The main hook — `useChat` — takes a conversationId and returns everything a component needs: messages array, loading state, hasMore for pagination, a sendMessage function, loadMore for infinite scroll, and typingUsers. The component doesn't know or care whether data comes from REST or WebSocket — the hook abstracts that entirely."

**WebSocket protocol:**

> "For the WebSocket protocol, I'd use a typed event system. Client-to-server events include message:send with a clientId for optimistic update matching, typing:start and typing:stop, message:read, and a ping heartbeat. Server-to-client events include message:new, message:status for delivery confirmations, typing:update, presence:update, and pong."

**REST API:**

> "For REST: GET conversations with cursor pagination. GET messages for a conversation — newest first, paginate backwards. POST to send a message as fallback. PATCH to mark as read. POST multipart for file uploads. GET for search."

### If They Ask: "Why the slot pattern over just accepting data props?"

> "Data props work for simple cases, but chat UI has too many variations. A conversation subtitle might show 'typing...' or the last message text or 'Photo' with an icon or a deleted message indicator. If I tried to handle all that with data props, I'd end up with dozens of boolean flags and conditional logic inside the component. With slots, the parent decides what to render — the component just provides the layout structure. It's inversion of control — the component is open for extension without modification."

### If They Ask: "How does the optimistic update work exactly?"

> "When the user hits send, I immediately create a temporary message with a client-generated ID and status 'sending', and append it to the message list. The user sees their message instantly. Then I send it via WebSocket. When the server confirms, it sends back a message:status event with the real ID and status 'sent'. I find the optimistic message by clientId and replace it — updating the ID and status. If the send fails, I mark it with an error state and show a retry button."

### If They Ask: "What if the WebSocket is disconnected when they send?"

> "I'd fall back to REST. The sendMessage function checks connection status — if connected, send via WebSocket for lowest latency. If disconnected, POST to the REST endpoint. If completely offline, queue in IndexedDB and replay when connection returns. The user always sees their message immediately regardless of connection state."

---

## ⚡ Section 5: Optimizations (5 min)

### What to Say

> "For performance, the three biggest concerns in a chat app are the message list, typing indicators, and connection management."

**List performance with IntersectionObserver:**

> "First, the list components. Rather than attaching scroll event listeners — which fire on every pixel and cause jank — I'd use IntersectionObserver. Place a 1px sentinel element at the bottom of the list. When it intersects the viewport, trigger `onScrolledToBottom` to load more. Same pattern at the top for loading older messages. This is zero-cost when not scrolling and doesn't block the main thread."

**🖊️ DRAW THIS — IntersectionObserver Infinite Scroll:**

```mermaid
flowchart TD
    subgraph "List Component DOM"
        TOP["🔍 Top Sentinel (1px div)<br/>IntersectionObserver watches this"]
        ITEMS["📋 List Items<br/>(conversations / messages)"]
        BOTTOM["🔍 Bottom Sentinel (1px div)<br/>IntersectionObserver watches this"]
    end

    TOP -->|"Intersects viewport"| LOAD_OLDER["onScrolledToTop()<br/>Load older messages"]
    BOTTOM -->|"Intersects viewport"| LOAD_MORE["onScrolledToBottom()<br/>Fetch next page"]

    LOAD_MORE --> APPEND["Append to list"]
    LOAD_OLDER --> PREPEND["Prepend to list<br/>+ fix scroll position"]
```

**State machine for fetch states:**

> "Second, I'd use a state machine for list states — loading, loaded, empty, error. This prevents impossible states like showing an error AND a loading spinner simultaneously. The `List` component renders the appropriate view based on the current state, and each state transition is explicit through the reducer."

**Typing indicator debounce:**

> "Third, typing indicators. I'd debounce these — when the user starts typing, send a typing:start event, then set a 3-second timeout. If they keep typing, reset the timeout. If they stop for 3 seconds, send typing:stop. This prevents flooding the WebSocket with events on every keystroke while still feeling responsive."

**Connection management:**

> "Fourth, connection resilience. Heartbeat ping every 30 seconds to detect silent disconnections. If the connection drops, reconnect with exponential backoff: 1 second, 2 seconds, 4 seconds, up to max 30 seconds. On reconnect, re-fetch the conversation list to catch any missed updates. I'd also attach a connection listener that rebuilds the request builder and re-fetches from scratch on reconnect."

**🖊️ DRAW THIS — Connection Lifecycle:**

```mermaid
stateDiagram-v2
    [*] --> Connected: WS handshake + JWT auth
    
    Connected --> Connected: ping/pong every 30s
    Connected --> Reconnecting: Connection lost / pong timeout
    
    Reconnecting --> Reconnecting: Retry with backoff (1s, 2s, 4s... max 30s)
    Reconnecting --> Connected: Reconnected!
    Reconnecting --> Disconnected: Max retries exceeded
    
    Connected --> Disconnected: User goes offline
    Disconnected --> Reconnecting: Network returns

    state Connected {
        [*] --> Listening
        Listening --> Listening: Receive events
    }

    state Reconnecting {
        [*] --> ShowBanner: "Reconnecting..."
        ShowBanner --> RebuildRequestBuilder
        RebuildRequestBuilder --> FetchFreshData
        FetchFreshData --> ReplayQueue: Send queued messages
    }
```

**Component-level optimizations:**

> "A few more: `React.memo` on the generic `List` component to prevent re-renders when parent state changes. Code-split the emoji keyboard and media recorder since they're heavy and not always used. The `MessageBubble` uses a ResizeObserver to detect height changes and hide the options menu when content shrinks — preventing layout jumps."

**Performance targets (say this):**

> "For metrics, I'd target: LCP under 2.5s for initial load, FID under 100ms for interactions, and message delivery latency under 200ms end-to-end. I'd measure these with the web-vitals library and track them over time in a dashboard."

### If They Ask: "Why IntersectionObserver over scroll events?"

> "Scroll events fire synchronously on the main thread for every pixel of scroll. Even with throttling, you're still doing work on every frame. IntersectionObserver is asynchronous — the browser batches observations and calls your callback off the main thread. It's also more declarative — 'tell me when this element is visible' versus 'check scroll position on every frame and calculate if we're near the bottom.' Less code, better performance."

### If They Ask: "How do you handle scroll position when loading older messages?"

> "When you prepend older messages at the top, the scroll position jumps. The trick is to save the scrollHeight before prepending, then after the DOM updates, set scrollTop to the new scrollHeight minus the old scrollHeight. This maintains the user's visual position. The `List` component tracks this with a `scrollHeightTupleRef` — storing the previous and current scroll heights to calculate the offset."

---

## 🔬 Section 6: Deep Dive (10 min)

### What to Say

> "Let me cover the edge cases and senior-level concerns — error handling, offline support, security, and scalability."

**Message delivery guarantees:**

> "For message delivery, I use a status progression: sending, sent, delivered, read. The sender sees 'sending' immediately via optimistic update. When the server persists the message, it sends back 'sent'. When the recipient's client receives it, the server marks it 'delivered'. When the recipient scrolls it into view, the client sends a read event and the sender sees 'read'. This is the same model WhatsApp uses — the double checkmarks."

**🖊️ DRAW THIS — Message Delivery Sequence:**

```mermaid
sequenceDiagram
    participant Sender
    participant Server
    participant Receiver

    Sender->>Sender: Show message (status: "sending" ⏳)
    Sender->>Server: message:send {clientId, content}
    Server->>Server: Persist to DB, assign real ID
    Server-->>Sender: message:status {status: "sent" ✓}
    Sender->>Sender: Update status to "sent"
    
    Server->>Receiver: message:new {message}
    Receiver->>Receiver: Display message
    Receiver-->>Server: ACK (auto on receive)
    Server-->>Sender: message:status {status: "delivered" ✓✓}
    
    Note over Receiver: User scrolls message into view
    Receiver->>Server: message:read {messageId}
    Server-->>Sender: message:status {status: "read" ✓✓ blue}
```

**🖊️ DRAW THIS — Optimistic Update Flow:**

```mermaid
flowchart LR
    A[User clicks Send] --> B[Create temp message<br/>id: 'temp-123'<br/>status: 'sending']
    B --> C[Append to UI immediately]
    C --> D[Send via WebSocket]
    D --> E{Server confirms?}
    E -->|Yes| F[Replace temp ID with real ID<br/>status: 'sent']
    E -->|No/Timeout| G[Mark as failed<br/>Show retry button]
    G --> H[User clicks retry]
    H --> D
```

**State management for receipts:**

> "For receipts in the conversation list, I have a dedicated reducer action — `setLastMessageReadOrDeliveredAt`. It finds the conversation whose last message matches the receipt's messageId, clones it, updates readAt or deliveredAt, and if it's a read receipt, resets unreadCount to zero. This ensures the UI updates atomically without race conditions."

**Offline support:**

> "For offline support, I'd queue messages in IndexedDB when disconnected. The user still sees their message with a 'pending' indicator. On reconnect, I replay the queue in order, then re-fetch conversations from scratch using the connection listener pattern — rebuild the request builder and fetch fresh data. For conflict resolution, server-timestamp-wins — the server is the source of truth for ordering."

**Security:**

> "For security: all user-generated message content is sanitized before rendering to prevent XSS. I noticed the UIKit uses `dangerouslySetInnerHTML` for formatted subtitle text — in my design I'd sanitize with DOMPurify first. Auth tokens are in httpOnly cookies, not localStorage. WebSocket auth happens during the handshake with a JWT. Client-side rate limiting — max 10 messages per second."

**Error handling pattern:**

> "For error handling, I'd use a centralized error handler hook — `useErrorHandler` — that every component calls. It logs to monitoring, shows a toast for user-facing errors, and optionally calls an `onError` callback prop so the parent can handle it. Each component also accepts `hideError` boolean and custom `errorView` prop for flexibility."

**Scalability:**

> "At 10x scale — say 100K concurrent users — the main bottleneck shifts to WebSocket connections. A single server can handle maybe 10-50K connections. I'd add a WebSocket server cluster behind a load balancer with sticky sessions, and use Redis pub/sub to broadcast messages between server instances. The connection listener pattern becomes critical — clients need to gracefully reconnect and re-sync state when they're moved between servers."

**🖊️ DRAW THIS — Scalability at 100K users:**

```mermaid
graph TD
    subgraph "Clients (100K)"
        C1[Client 1]
        C2[Client 2]
        C3[Client N...]
    end

    LB[Load Balancer<br/>Sticky Sessions]

    subgraph "WebSocket Cluster"
        WS1[WS Server 1<br/>~25K connections]
        WS2[WS Server 2<br/>~25K connections]
        WS3[WS Server 3<br/>~25K connections]
        WS4[WS Server 4<br/>~25K connections]
    end

    subgraph "Backend"
        Redis[Redis Pub/Sub<br/>Fan-out messages]
        MsgService[Message Service<br/>Assigns IDs + timestamps]
        DB[(Database<br/>Persistent storage)]
    end

    C1 --> LB
    C2 --> LB
    C3 --> LB
    LB --> WS1
    LB --> WS2
    LB --> WS3
    LB --> WS4
    WS1 <--> Redis
    WS2 <--> Redis
    WS3 <--> Redis
    WS4 <--> Redis
    Redis --> MsgService
    MsgService --> DB

    style Redis fill:#E91E63,color:#fff
    style LB fill:#FF9800,color:#fff
```

**Accessibility (say this):**

> "For accessibility: keyboard navigation for all interactive elements — Enter to send, Escape to close panels, arrow keys to navigate conversations. `aria-live='polite'` on the message list so screen readers announce new messages without interrupting. Focus management — when opening a conversation, focus moves to the message input. When a modal opens, focus is trapped inside. Color contrast at 4.5:1 minimum. And `prefers-reduced-motion` support to disable animations for users who need it."

**Monitoring & Observability (say this):**

> "For monitoring: Sentry for JavaScript errors in production — catches crashes we'd never see otherwise. The web-vitals library reporting to a dashboard for Core Web Vitals over time. Custom logging for API latency and WebSocket health — specifically tracking silent disconnections via the heartbeat. And analytics for user behavior — which features are used, where users drop off."

**🖊️ DRAW THIS — Trade-offs Table (say this explicitly):**

> "Let me state the key trade-offs explicitly:"

| Decision | Chose | Over | Because |
|----------|-------|------|---------|
| Real-time protocol | WebSocket | Polling / SSE | Bidirectional, low latency for chat |
| Component composition | Slot pattern | Data props | Flexible without prop explosion, open/closed principle |
| State management | useReducer | Redux / useState | Complex atomic transitions, testable, no extra dependency |
| Infinite scroll | IntersectionObserver | Scroll events | Async, zero-cost when idle, declarative |
| Pagination | Cursor-based | Offset-based | Stable with real-time inserts |
| Optimistic updates | Yes | Wait for server | Chat UX demands instant feedback |
| List architecture | Generic reusable List | Per-feature lists | Write scroll/pagination logic once, use everywhere |

> "The main trade-off overall is complexity of the slot pattern and generic components versus simpler but less flexible hardcoded components. At this scale and feature set, the reusability pays for itself."

### If They Ask: "How do you handle message ordering across multiple server instances?"

> "Each message gets a server-assigned timestamp from a centralized message service. The WebSocket servers are just relay nodes — they don't assign IDs or timestamps. The message service persists to the database and then publishes to Redis, which fans out to all WebSocket servers that have subscribers for that conversation."

### If They Ask: "How do you test this system?"

> "I'd test at multiple levels. Unit tests for the reducer — given state X and action Y, expect state Z. Unit tests for base components — ListItem renders slots correctly, MessageBubble shows correct alignment. Integration tests for the WebSocket hook using a mock server. E2E tests with Playwright for critical flows: send a message, see it appear, check read receipts. Load testing the WebSocket server with Artillery to verify it handles 10K concurrent connections."

### If They Ask: "What about multi-device sync?"

> "The server is the source of truth. When a user opens the app on a second device, it fetches the latest state via REST. Both devices maintain their own WebSocket connection and receive the same events. Read receipts from one device propagate to the other via the server. For notification deduplication, I'd use a priority system: notify the most recently active device."

---

## 🎬 Closing (30 seconds)

### What to Say

> "To summarize: I've designed a real-time chat with a three-layer component architecture — base components for reusability, feature components for business logic, and a shell for composition. The key decisions are: a generic `List` base component with IntersectionObserver for infinite scroll, a slot-based `MessageBubble` and `ListItem` for flexibility, `useReducer` for predictable state transitions, hybrid REST plus WebSocket for communication, and optimistic updates for instant UX. The main trade-off is the complexity of the slot pattern versus simpler but less flexible data props — at this scale and feature set, slots are worth it. If I had more time, I'd explore end-to-end encryption and conflict resolution for simultaneous edits. At 100K users, the first thing I'd change is adding a Redis pub/sub layer between WebSocket server instances."

---

## 🧠 General Follow-Up Questions & Answers

### "Why did you choose X over Y?"

**Template answer:**

> "I chose X because [specific benefit for THIS use case]. The trade-off is [downside of X]. I'd switch to Y if [condition that would change the decision]."

### "What would you do differently with more time?"

> "Three things: First, end-to-end encryption for privacy-sensitive use cases. Second, a more sophisticated offline sync with conflict resolution — right now I'm using last-write-wins which could lose data in edge cases. Third, I'd add a notification service with push notifications for mobile and desktop."

### "What's the hardest part of building this?"

> "Two things. First, the state management for the conversation list — when a new message arrives, you need to find the right conversation, update its last message, increment unread count, move it to the top, and handle the case where the conversation doesn't exist yet — all atomically. The reducer pattern handles this well but the logic is non-trivial. Second, connection lifecycle management — handling reconnections gracefully, ensuring no messages are lost during brief disconnections, and keeping state consistent across reconnects."

### "How would you handle this if you couldn't use WebSocket?"

> "I'd fall back to long polling — the client makes a request that the server holds open until there's new data, then immediately makes another request. It's less efficient than WebSocket because of HTTP overhead on each poll, but it works through firewalls and proxies that might block WebSocket. The latency would be slightly higher — maybe 500ms instead of 100ms — but still acceptable for chat."

### "Explain the slot pattern more — why not just render props?"

> "They're related but different. A render prop is a function that returns JSX — the parent provides the rendering logic. A slot is a JSX element that the parent passes in — the child just places it in the right position. Slots are simpler for layout composition: 'put this avatar here, put this badge there.' Render props are better when the child needs to pass data back to the parent's render function. In this design, `itemView` on `List` is a render prop — it receives the item data. But `leadingView` on `ListItem` is a slot — the parent already has the data and just passes the rendered result."

---

## 💡 Confidence Tips

1. **Pause before answering follow-ups.** Say "That's a great question, let me think about that for a second." It shows thoughtfulness, not uncertainty.

2. **It's okay to say "I'm not sure about the exact implementation, but here's how I'd approach it..."** — this is honest and still demonstrates problem-solving.

3. **If you don't know something**, pivot to what you DO know: "I haven't implemented that specific pattern, but based on my experience with [related thing], I'd approach it by..."

4. **Use your real-world experience** as a credibility anchor: "In my experience building real-time chat professionally, the biggest challenge was..." — this is gold in an interview.

5. **Draw diagrams** if you have a whiteboard or shared screen. Even rough boxes and arrows make your explanation 10x clearer.

6. **Name the patterns**: When you say "slot pattern," "render prop," "state machine," "IntersectionObserver" — you're signaling senior-level vocabulary. Interviewers notice this.

---

## 📐 Quick Reference: Component Layer Map

| Layer | Components (your names) | Responsibility |
|-------|------------------------|----------------|
| **Base** | List, ListItem, Avatar, SearchBar, MessageBubble, TextBubble, ImageBubble, FileBubble, AudioBubble, Date, Button, ContextMenu, ConfirmDialog, Toast, EmojiKeyboard, MediaRecorder, SendButtonView, Popover, ErrorView | Generic, reusable, no business logic. Accept slots/props. |
| **Feature** | Conversations, MessageList, MessageComposer, MessageHeader, MessageInformation, Groups, GroupMembers, Users, Search, ThreadHeader | Compose base components + chat business logic. Use hooks for data. |
| **Page/Shell** | Home, Selector, Messages, Details, Login, CreateGroup | Stitching/routing. Compose feature components into full screens. |

---

*This script pairs with: [01-real-time-chat.md](./01-real-time-chat.md) (the reference design)*
