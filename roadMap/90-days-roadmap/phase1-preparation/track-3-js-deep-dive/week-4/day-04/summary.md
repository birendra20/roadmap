# Week 4, Day 4 — Storage & Caching

## Interview-Ready Definition

The browser provides multiple storage mechanisms, each with different capacity, persistence, and access patterns. Choosing the right one depends on: how much data, how long it should persist, whether it needs to be sent to the server, and whether it needs to be accessible across tabs.

**localStorage** — persistent key-value store (~5-10MB), survives browser close, synchronous API, shared across tabs of same origin.

**sessionStorage** — same as localStorage but scoped to a single tab/session. Cleared when tab closes.

**Cookies** — small (~4KB), sent with EVERY HTTP request to the server, can set expiration, httpOnly (not accessible via JS), secure (HTTPS only).

**IndexedDB** — large structured database (hundreds of MB+), async API, supports indexes and transactions. For complex data that doesn't fit in localStorage.

## Comparison Table

| Feature | localStorage | sessionStorage | Cookies | IndexedDB |
|---------|-------------|---------------|---------|-----------|
| Capacity | ~5-10MB | ~5-10MB | ~4KB | Hundreds of MB |
| Persistence | Until cleared | Until tab closes | Until expiry | Until cleared |
| Sent to server? | ❌ No | ❌ No | ✅ Every request | ❌ No |
| API | Sync | Sync | Document.cookie (messy) | Async |
| Access | Same origin | Same origin + tab | Same origin (+ path) | Same origin |
| Use case | User prefs, theme | Form drafts, wizard state | Auth tokens, tracking | Offline data, large cache |

## When to Use What

| Scenario | Storage |
|----------|---------|
| Auth token (sent to server) | Cookie (httpOnly, secure, SameSite) |
| User theme preference | localStorage |
| Multi-step form draft (current session) | sessionStorage |
| Offline-first app data | IndexedDB |
| Shopping cart (persist across sessions) | localStorage |
| Large dataset cache (API responses) | IndexedDB |
| CSRF token | Cookie (SameSite=Strict) |

## Building a Cache with TTL

```javascript
class CacheWithTTL {
  constructor(prefix = 'cache') {
    this.prefix = prefix;
  }
  
  set(key, value, ttlMs) {
    const item = {
      value,
      expiry: Date.now() + ttlMs
    };
    localStorage.setItem(`${this.prefix}:${key}`, JSON.stringify(item));
  }
  
  get(key) {
    const raw = localStorage.getItem(`${this.prefix}:${key}`);
    if (!raw) return null;
    
    const item = JSON.parse(raw);
    if (Date.now() > item.expiry) {
      this.delete(key);
      return null;  // expired
    }
    return item.value;
  }
  
  delete(key) {
    localStorage.removeItem(`${this.prefix}:${key}`);
  }
  
  clear() {
    Object.keys(localStorage)
      .filter(k => k.startsWith(`${this.prefix}:`))
      .forEach(k => localStorage.removeItem(k));
  }
}

// Usage
const cache = new CacheWithTTL('api');
cache.set('users', userData, 5 * 60 * 1000);  // 5 min TTL
const cached = cache.get('users');  // null if expired
```

## Security Considerations

| Risk | Prevention |
|------|-----------|
| XSS reads localStorage | Don't store sensitive tokens in localStorage |
| XSS reads cookies | Use `httpOnly` flag (JS can't access) |
| CSRF via cookies | Use `SameSite=Strict` or `SameSite=Lax` |
| Storage quota exceeded | try/catch around setItem, implement eviction |
| Stale data | TTL-based expiration, version keys |

## Key Points
- localStorage is SYNCHRONOUS — can block main thread with large data
- Cookies are sent with EVERY request — keep them small
- httpOnly cookies = invisible to JavaScript (XSS protection)
- IndexedDB is the only option for large/structured offline data
- Always try/catch localStorage (private browsing can throw)
- Storage events: `window.addEventListener('storage', fn)` — fires in OTHER tabs

## Practice
- Build a CacheWithTTL class using localStorage
- Explain when to use cookies vs localStorage for auth tokens
- Build a cross-tab communication system using storage events
