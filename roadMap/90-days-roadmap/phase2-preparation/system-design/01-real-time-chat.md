# System Design: Real-Time Chat Application

> **Your strongest problem** — leverage CometChat experience. This is asked at Meta, Slack, OpenAI, Airbnb.

---

## R — Requirements (5 min)

### Questions to Ask the Interviewer

1. "Is this 1:1 messaging, group chat, or both?"
2. "What's the expected scale — hundreds or millions of concurrent users?"
3. "Do we need message history with search, or just recent messages?"
4. "Are file/image attachments in scope?"
5. "Do we need read receipts and typing indicators?"
6. "Should it work offline (queue messages)?"
7. "Is this web-only or also mobile?"

### Stated Assumptions

> "I'll design a web-based chat supporting both 1:1 and group messaging for ~10K concurrent users. Core features: real-time messaging, typing indicators, read receipts, message history with pagination, and online/offline presence. I'll mention file sharing and offline support but won't deep-dive unless you'd like me to."

### Functional Requirements (MVP)

- 1:1 and group messaging
- Real-time message delivery (< 200ms latency)
- Message history with infinite scroll (cursor pagination)
- Typing indicators
- Read receipts (sent → delivered → read)
- Online/offline presence
- Conversation list with unread counts

### Non-Functional Requirements

- **Performance:** Messages appear within 200ms of sending
- **Reliability:** No message loss (at-least-once delivery)
- **Scale:** 10K concurrent WebSocket connections
- **Offline:** Queue messages when disconnected, sync on reconnect
- **Accessibility:** Keyboard navigable, screen reader friendly

---

## A — Architecture (8 min)

### High-Level Layout

```
┌────────────────────────────────────────────────────────┐
│ ChatApp                                                 │
├─────────────────┬──────────────────────────────────────┤
│ ConversationPane│ ChatPane                              │
│                 │ ┌──────────────────────────────────┐  │
│ - Search        │ │ ChatHeader (name, status, actions)│  │
│ - Conv. List    │ ├──────────────────────────────────┤  │
│ - Each item:    │ │ MessageList (virtualized)         │  │
│   avatar,       │ │  - DateSeparator                 │  │
│   name,         │ │  - MessageBubble (mine/theirs)   │  │
│   last msg,     │ │  - SystemMessage                 │  │
│   unread badge  │ ├──────────────────────────────────┤  │
│                 │ │ TypingIndicator                   │  │
│                 │ ├──────────────────────────────────┤  │
│                 │ │ MessageInput (text, attach, send) │  │
│                 │ └──────────────────────────────────┘  │
└─────────────────┴──────────────────────────────────────┘
```

### Component Tree

```
<ChatApp>
├── <ConversationPane>
│   ├── <SearchBar />
│   └── <ConversationList>
│       └── <ConversationItem />        (× N conversations)
├── <ChatPane>
│   ├── <ChatHeader />
│   ├── <MessageList>                   (virtualized)
│   │   ├── <DateSeparator />
│   │   ├── <MessageBubble />           (× N messages)
│   │   │   ├── <Avatar />
│   │   │   ├── <MessageContent />      (text, image, file)
│   │   │   └── <MessageStatus />       (sent/delivered/read)
│   │   └── <SystemMessage />           (user joined, left)
│   ├── <TypingIndicator />
│   └── <MessageInput>
│       ├── <AttachmentButton />
│       ├── <TextArea />                (auto-resize)
│       └── <SendButton />
└── <ConnectionStatus />                (reconnecting banner)
```

### Data Flow

```
┌─────────────┐     ┌──────────────┐     ┌─────────────┐
│  Components │ ←── │  State Layer │ ←── │  WebSocket  │
│  (React)    │ ──→ │  (Zustand +  │ ──→ │  + REST API │
│             │     │  React Query)│     │             │
└─────────────┘     └──────────────┘     └─────────────┘
       ↑                                        ↑
       │            ┌──────────────┐            │
       └─────────── │  Event Bus   │ ───────────┘
                    │  (WS events) │
                    └──────────────┘
```

### Communication Strategy

| Operation | Protocol | Why |
|-----------|----------|-----|
| Load conversation list | REST GET | One-time fetch, cacheable |
| Load message history | REST GET (cursor pagination) | Historical data, cacheable |
| Send message | WebSocket | Real-time, bidirectional confirmation |
| Receive message | WebSocket (server push) | Instant delivery |
| Typing indicator | WebSocket | Low-latency, ephemeral |
| Presence updates | WebSocket | Real-time status |
| File upload | REST POST (multipart) | Large payload, progress tracking |
| Search messages | REST GET | Complex query, server-side |

---

## D — Data Model (7 min)

### Core Types

```typescript
interface User {
  id: string;
  name: string;
  avatar: string;
  status: 'online' | 'offline' | 'away';
  lastSeen: number;          // Unix timestamp
}

interface Message {
  id: string;
  conversationId: string;
  senderId: string;
  content: string;
  type: 'text' | 'image' | 'file' | 'system';
  timestamp: number;
  status: 'sending' | 'sent' | 'delivered' | 'read';
  replyTo?: string;          // message ID for threaded replies
  attachments?: Attachment[];
  editedAt?: number;
}

interface Attachment {
  id: string;
  type: 'image' | 'file';
  url: string;
  name: string;
  size: number;
  thumbnailUrl?: string;     // for images
}

interface Conversation {
  id: string;
  type: 'direct' | 'group';
  name?: string;             // for groups
  participants: string[];    // user IDs
  lastMessage: Message | null;
  unreadCount: number;
  updatedAt: number;
  muted: boolean;
}

interface TypingEvent {
  conversationId: string;
  userId: string;
  isTyping: boolean;
}
```

### Application State Shape

```typescript
interface ChatState {
  // Entities (normalized)
  users: Record<string, User>;
  conversations: Record<string, Conversation>;
  messages: Record<string, Message[]>;  // conversationId → messages (sorted by time)
  
  // UI State
  activeConversationId: string | null;
  searchQuery: string;
  
  // Real-time State
  connectionStatus: 'connected' | 'reconnecting' | 'disconnected';
  typingIndicators: Record<string, string[]>;  // conversationId → typing userIds
  
  // Pagination
  messageCursors: Record<string, { cursor: string; hasMore: boolean }>;
  
  // Optimistic Updates
  pendingMessages: Message[];  // messages sent but not confirmed
}
```

### State Ownership

| State | Where | Why |
|-------|-------|-----|
| Conversations list | React Query (server state) | Cacheable, background refetch |
| Messages per conversation | React Query + WS append | Historical = cached, new = pushed |
| Active conversation | Zustand (client state) | UI-only, no server sync needed |
| Typing indicators | Zustand (ephemeral) | Changes rapidly, no persistence |
| Connection status | Zustand | Global UI concern |
| Message draft | useState (local) | Per-component, no sharing needed |
| Search query | URL params | Shareable, back-button works |

---

## I — Interface / API Design (10 min)

### REST API

```typescript
// Conversations
GET    /api/conversations?limit=20&cursor=X
       → { data: Conversation[], nextCursor: string | null }

GET    /api/conversations/:id
       → Conversation

// Messages (cursor-based, newest first)
GET    /api/conversations/:id/messages?limit=30&before=cursor
       → { data: Message[], nextCursor: string | null, hasMore: boolean }

// Send message (also sent via WS, REST as fallback)
POST   /api/conversations/:id/messages
       Body: { content: string, type: 'text', replyTo?: string }
       → Message (with server-assigned id and timestamp)

// Mark as read
PATCH  /api/conversations/:id/read
       Body: { lastReadMessageId: string }
       → void

// File upload
POST   /api/upload
       Body: FormData (multipart)
       → { url: string, thumbnailUrl?: string, size: number }

// Search
GET    /api/messages/search?q=term&conversationId=X
       → { data: Message[], total: number }
```

### WebSocket Protocol

```typescript
// Connection
ws://api.example.com/ws/chat?token=JWT

// Client → Server Events
type ClientEvent =
  | { type: 'message:send'; payload: { conversationId: string; content: string; clientId: string } }
  | { type: 'typing:start'; payload: { conversationId: string } }
  | { type: 'typing:stop'; payload: { conversationId: string } }
  | { type: 'message:read'; payload: { conversationId: string; messageId: string } }
  | { type: 'ping' }  // heartbeat

// Server → Client Events
type ServerEvent =
  | { type: 'message:new'; payload: Message }
  | { type: 'message:status'; payload: { messageId: string; status: Message['status'] } }
  | { type: 'typing:update'; payload: { conversationId: string; userId: string; isTyping: boolean } }
  | { type: 'presence:update'; payload: { userId: string; status: User['status'] } }
  | { type: 'conversation:updated'; payload: Partial<Conversation> & { id: string } }
  | { type: 'pong' }  // heartbeat response
```

### WebSocket Manager (Hook Interface)

```typescript
function useWebSocket() {
  return {
    // State
    status: 'connected' | 'reconnecting' | 'disconnected';
    
    // Actions
    send: (event: ClientEvent) => void;
    
    // Subscription
    on: (eventType: string, handler: (payload: any) => void) => () => void;  // returns unsubscribe
  };
}
```

### Key Component Interfaces

```typescript
interface MessageListProps {
  conversationId: string;
}
// Internally: uses useMessages(conversationId) hook
// Handles: virtualization, infinite scroll up, auto-scroll down

interface MessageInputProps {
  conversationId: string;
  replyTo?: Message | null;
  onCancelReply: () => void;
}
// Internally: manages draft state, typing events, file attachments

interface ConversationListProps {
  // No props — reads from global state
}
// Internally: uses useConversations() hook, handles search filtering
```

### Custom Hooks (Core Logic)

```typescript
// Main chat hook — orchestrates everything
function useChat(conversationId: string) {
  const { data: messages, fetchNextPage, hasNextPage, isLoading } = 
    useInfiniteQuery(['messages', conversationId], fetchMessages);
  
  const ws = useWebSocket();
  const [typingUsers, setTypingUsers] = useState<string[]>([]);
  
  // Listen for new messages via WebSocket
  useEffect(() => {
    const unsub = ws.on('message:new', (msg: Message) => {
      if (msg.conversationId === conversationId) {
        queryClient.setQueryData(['messages', conversationId], (old) => 
          appendMessage(old, msg)
        );
      }
    });
    return unsub;
  }, [conversationId]);
  
  // Send with optimistic update
  function sendMessage(content: string) {
    const optimisticMsg: Message = {
      id: `temp-${Date.now()}`,
      conversationId,
      senderId: currentUser.id,
      content,
      type: 'text',
      timestamp: Date.now(),
      status: 'sending',
    };
    
    // Show immediately
    queryClient.setQueryData(['messages', conversationId], (old) =>
      appendMessage(old, optimisticMsg)
    );
    
    // Send via WebSocket
    ws.send({
      type: 'message:send',
      payload: { conversationId, content, clientId: optimisticMsg.id }
    });
  }
  
  return { messages, isLoading, hasNextPage, fetchNextPage, sendMessage, typingUsers };
}
```

---

## O — Optimizations (5 min)

### 1. Message List Virtualization

```typescript
// Only render visible messages (~15-20 DOM nodes for 10,000+ messages)
import { Virtuoso } from 'react-virtuoso';

function MessageList({ conversationId }) {
  const { messages, fetchNextPage, hasNextPage } = useChat(conversationId);
  
  return (
    <Virtuoso
      data={messages}
      initialTopMostItemIndex={messages.length - 1}  // Start at bottom
      followOutput="smooth"                           // Auto-scroll on new message
      startReached={() => hasNextPage && fetchNextPage()}  // Load older on scroll up
      itemContent={(index, message) => <MessageBubble message={message} />}
    />
  );
}
```

### 2. Debounced Typing Indicator

```typescript
function useTypingIndicator(conversationId: string) {
  const ws = useWebSocket();
  const timeoutRef = useRef<NodeJS.Timeout>();
  
  function startTyping() {
    ws.send({ type: 'typing:start', payload: { conversationId } });
    
    // Auto-stop after 3 seconds of no typing
    clearTimeout(timeoutRef.current);
    timeoutRef.current = setTimeout(() => {
      ws.send({ type: 'typing:stop', payload: { conversationId } });
    }, 3000);
  }
  
  function stopTyping() {
    clearTimeout(timeoutRef.current);
    ws.send({ type: 'typing:stop', payload: { conversationId } });
  }
  
  return { startTyping, stopTyping };
}
```

### 3. Image Optimization

- Thumbnails for preview (server generates on upload)
- Lazy load full image on click/scroll into view
- Progressive JPEG for large images
- Blurhash placeholder while loading

### 4. Connection Optimization

- **Heartbeat:** Ping every 30s to detect silent disconnections
- **Reconnection:** Exponential backoff (1s, 2s, 4s, 8s, max 30s)
- **Missed events:** On reconnect, fetch messages since last received timestamp
- **Batching:** Group multiple typing events into single WS frame

### 5. Bundle Optimization

- Code split: emoji picker, file preview, search modal (heavy, not always used)
- Lazy load conversation content (only active conversation loads messages)

---

## + Deep Dive (10 min)

### Message Delivery Guarantees

```
Sender                    Server                    Receiver
  │                         │                         │
  │── message:send ────────→│                         │
  │   (clientId: "temp-1")  │                         │
  │                         │── message:new ─────────→│
  │                         │                         │
  │←── message:status ─────│                         │
  │    (status: "sent")     │                         │
  │                         │←── message:read ────────│
  │←── message:status ─────│                         │
  │    (status: "read")     │                         │
```

- **Optimistic:** Show message immediately with "sending" status
- **Confirmation:** Server responds with real ID and "sent" status
- **Delivery:** When receiver's client acknowledges receipt
- **Read:** When receiver scrolls message into view

### Offline Support

```typescript
// Queue messages when offline
function sendMessage(content: string) {
  const msg = createOptimisticMessage(content);
  
  if (connectionStatus === 'disconnected') {
    // Store in IndexedDB queue
    offlineQueue.push(msg);
    // Show with "pending" indicator
  } else {
    ws.send({ type: 'message:send', payload: msg });
  }
}

// On reconnect: replay queue
function onReconnect() {
  const queued = offlineQueue.getAll();
  queued.forEach(msg => ws.send({ type: 'message:send', payload: msg }));
  offlineQueue.clear();
  
  // Fetch missed messages since last received
  fetchMessagesSince(lastReceivedTimestamp);
}
```

### Multi-Tab Synchronization

```typescript
// Use BroadcastChannel to sync state across tabs
const channel = new BroadcastChannel('chat-sync');

// When one tab receives a message, broadcast to others
ws.on('message:new', (msg) => {
  updateLocalState(msg);
  channel.postMessage({ type: 'message:new', payload: msg });
});

// Other tabs listen
channel.onmessage = (event) => {
  updateLocalState(event.data.payload);
};
```

### Security

- **XSS:** Sanitize message content before rendering (DOMPurify for rich text)
- **Auth:** JWT in WebSocket handshake, refresh before expiry
- **Rate limiting:** Client-side throttle (max 10 messages/second)
- **File validation:** Check file type/size client-side before upload, server validates again

### Accessibility

- `aria-live="polite"` on message list (announce new messages)
- Keyboard shortcuts: Enter to send, Escape to close, Ctrl+K for search
- Focus management: new conversation → focus input
- Screen reader: "Message from [name] at [time]: [content]"

### Scalability — "What at 10x?"

| At 10K users | At 100K users | Change needed |
|-------------|---------------|---------------|
| Single WS server | WS server cluster + load balancer | Sticky sessions or pub/sub (Redis) |
| All messages in memory | Paginated, lazy loaded | Aggressive virtualization + IndexedDB cache |
| Simple presence | Presence at scale | Distributed presence service, batch updates |
| Client-side search | Server-side search | Elasticsearch, debounced API calls |

### Trade-offs Made

| Decision | Chose | Over | Because |
|----------|-------|------|---------|
| Real-time protocol | WebSocket | Polling/SSE | Bidirectional, low latency for chat |
| Message storage | React Query + WS append | Redux | Server state pattern, automatic cache management |
| Virtualization | react-virtuoso | react-window | Variable height messages, auto-scroll, grouped items |
| Optimistic updates | Yes | Wait for server | Chat UX demands instant feedback |
| Typing indicator | Debounced WS | Polling | Real-time feel, low overhead with debounce |

---

## Summary — How to Present This in 45 Minutes

**Opening:** "I'll design a real-time chat application. Let me start with requirements..."

**Key points to hit:**
1. WebSocket for real-time + REST for historical data (explain WHY both)
2. Optimistic updates with status progression (sending → sent → delivered → read)
3. Virtualized message list (explain WHY — thousands of messages)
4. Reconnection strategy with missed-event recovery
5. State split: React Query for server state, Zustand for UI/real-time

**Closing:** "The main trade-off is complexity of WebSocket management vs simplicity of polling. At this scale, WebSocket is worth it. At 100K users, I'd add a pub/sub layer (Redis) between WS servers. If I had more time, I'd deep-dive into conflict resolution for offline edits and end-to-end encryption."

---

*Previous: [00 — Framework](./00-framework.md)*
*Next: [02 — Low-Code Builder](./02-low-code-builder.md)*
