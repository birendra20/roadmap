# Build: Retry with Exponential Backoff

## Interview-Ready Definition

**Exponential backoff** is a retry strategy where the delay between attempts increases exponentially (1s, 2s, 4s, 8s...) instead of being fixed. This prevents overwhelming a recovering server with rapid retries. Adding **jitter** (random variation) prevents the "thundering herd" problem where many clients retry at the exact same time after a shared failure.

This is a common interview question because it combines: async/await, error handling, timing, and real-world production patterns. It's also directly relevant to building resilient frontend applications that handle network failures gracefully.

---

## The Complete Implementation

```javascript
async function fetchWithRetry(url, options = {}) {
  const {
    maxRetries = 3,
    baseDelay = 1000,
    maxDelay = 30000,
    backoffFactor = 2,
    jitter = true,
    retryOn = (err, response) => {
      // Retry on network errors and 5xx server errors
      if (err) return true;
      if (response && response.status >= 500) return true;
      return false;
    },
    onRetry = (attempt, delay, err) => {
      console.log(`Retry ${attempt}/${maxRetries} in ${delay}ms: ${err.message}`);
    }
  } = options;

  let lastError;

  for (let attempt = 0; attempt <= maxRetries; attempt++) {
    try {
      const response = await fetch(url);

      // Check if we should retry based on response status
      if (!response.ok && retryOn(null, response)) {
        throw new Error(`HTTP ${response.status}: ${response.statusText}`);
      }

      return response;  // Success!

    } catch (err) {
      lastError = err;

      // Don't retry if we've exhausted attempts
      if (attempt === maxRetries) break;

      // Don't retry if retryOn says no
      if (!retryOn(err, null)) throw err;

      // Calculate delay
      let delay = Math.min(
        baseDelay * Math.pow(backoffFactor, attempt),
        maxDelay
      );

      // Add jitter (±25% randomization)
      if (jitter) {
        const jitterAmount = delay * 0.25;
        delay += (Math.random() * jitterAmount * 2) - jitterAmount;
      }

      onRetry(attempt + 1, Math.round(delay), err);

      // Wait before retrying
      await new Promise(resolve => setTimeout(resolve, delay));
    }
  }

  throw lastError;
}
```

### Usage Examples

```javascript
// Basic usage
const response = await fetchWithRetry('/api/data');
const data = await response.json();

// Custom options
const response = await fetchWithRetry('/api/critical', {
  maxRetries: 5,
  baseDelay: 500,
  maxDelay: 10000,
  retryOn: (err, response) => {
    // Only retry on network errors and 503
    if (err) return true;
    if (response?.status === 503) return true;
    return false;  // Don't retry 400, 401, 404, etc.
  },
  onRetry: (attempt, delay, err) => {
    analytics.track('api_retry', { attempt, delay, error: err.message });
  }
});
```

---

## Line-by-Line Explanation

### The Delay Calculation

```javascript
let delay = Math.min(
  baseDelay * Math.pow(backoffFactor, attempt),
  maxDelay
);
```

| Attempt | Calculation | Delay |
|---------|-------------|-------|
| 0 | 1000 × 2⁰ = 1000 | 1s |
| 1 | 1000 × 2¹ = 2000 | 2s |
| 2 | 1000 × 2² = 4000 | 4s |
| 3 | 1000 × 2³ = 8000 | 8s |
| 4 | 1000 × 2⁴ = 16000 | 16s |
| 5 | 1000 × 2⁵ = 32000 → capped at 30000 | 30s |

`Math.min(..., maxDelay)` caps the delay so it doesn't grow infinitely.

### Why Jitter?

Without jitter: if 1000 clients all fail at the same time, they ALL retry after exactly 1s, then 2s, then 4s — creating synchronized spikes that can re-crash the server.

With jitter: each client retries at a slightly different time, spreading the load.

```javascript
// ±25% randomization
const jitterAmount = delay * 0.25;
delay += (Math.random() * jitterAmount * 2) - jitterAmount;
// 1000ms delay → actual delay between 750ms and 1250ms
```

### Why `retryOn` is Configurable

Not all errors should be retried:
- **Network error** → retry (server might be temporarily down)
- **500 Internal Server Error** → retry (server bug might be transient)
- **503 Service Unavailable** → retry (server is overloaded)
- **400 Bad Request** → DON'T retry (your request is wrong, retrying won't help)
- **401 Unauthorized** → DON'T retry (need to re-authenticate)
- **404 Not Found** → DON'T retry (resource doesn't exist)

---

## Simpler Version (Interview-Friendly)

If asked in an interview, start with this simpler version:

```javascript
async function fetchWithRetry(fn, maxRetries = 3, baseDelay = 1000) {
  for (let attempt = 0; attempt <= maxRetries; attempt++) {
    try {
      return await fn();
    } catch (err) {
      if (attempt === maxRetries) throw err;
      
      const delay = baseDelay * Math.pow(2, attempt);
      await new Promise(r => setTimeout(r, delay));
    }
  }
}

// Usage
const data = await fetchWithRetry(
  () => fetch('/api/data').then(r => r.json()),
  3,
  1000
);
```

Then mention: "In production, I'd add jitter, max delay cap, configurable retry conditions, and an onRetry callback for logging."

---

## AbortController Integration

For a production-ready version, support cancellation:

```javascript
async function fetchWithRetry(url, options = {}) {
  const { maxRetries = 3, baseDelay = 1000, signal } = options;

  for (let attempt = 0; attempt <= maxRetries; attempt++) {
    // Check if cancelled before each attempt
    if (signal?.aborted) {
      throw new DOMException('Aborted', 'AbortError');
    }

    try {
      return await fetch(url, { signal });
    } catch (err) {
      if (err.name === 'AbortError') throw err;  // Don't retry aborts
      if (attempt === maxRetries) throw err;

      const delay = baseDelay * Math.pow(2, attempt);
      
      // Cancellable delay
      await new Promise((resolve, reject) => {
        const timer = setTimeout(resolve, delay);
        signal?.addEventListener('abort', () => {
          clearTimeout(timer);
          reject(new DOMException('Aborted', 'AbortError'));
        }, { once: true });
      });
    }
  }
}

// Usage with cancellation
const controller = new AbortController();
fetchWithRetry('/api/data', { signal: controller.signal });

// Cancel after 10 seconds
setTimeout(() => controller.abort(), 10000);
```

---

## Related Patterns

### Circuit Breaker

After N consecutive failures, STOP retrying for a cooldown period:

```javascript
class CircuitBreaker {
  constructor(fn, { threshold = 5, cooldown = 30000 } = {}) {
    this.fn = fn;
    this.threshold = threshold;
    this.cooldown = cooldown;
    this.failures = 0;
    this.state = 'closed';  // closed = normal, open = blocking
    this.nextAttempt = 0;
  }

  async call(...args) {
    if (this.state === 'open') {
      if (Date.now() < this.nextAttempt) {
        throw new Error('Circuit breaker is open');
      }
      this.state = 'half-open';  // try one request
    }

    try {
      const result = await this.fn(...args);
      this.failures = 0;
      this.state = 'closed';
      return result;
    } catch (err) {
      this.failures++;
      if (this.failures >= this.threshold) {
        this.state = 'open';
        this.nextAttempt = Date.now() + this.cooldown;
      }
      throw err;
    }
  }
}
```

### Retry Queue (Offline Support)

```javascript
class RetryQueue {
  constructor() {
    this.queue = [];
    this.processing = false;
  }

  add(fn) {
    this.queue.push(fn);
    this.process();
  }

  async process() {
    if (this.processing) return;
    this.processing = true;

    while (this.queue.length > 0) {
      const fn = this.queue[0];
      try {
        await fetchWithRetry(fn);
        this.queue.shift();  // success — remove from queue
      } catch {
        // Still failing — wait and try again later
        await new Promise(r => setTimeout(r, 5000));
      }
    }

    this.processing = false;
  }
}
```

---

## Practice Questions — Test Yourself

---

### Question 1 — Build It (Interview Version)

Implement `fetchWithRetry(fn, maxRetries, baseDelay)` from scratch. Keep it simple — no jitter, no configurable retry conditions. Just the core pattern.

```javascript
async function fetchWithRetry(fn, maxRetries = 3, baseDelay = 1000) {
  // Your implementation
}
```

**Your implementation:**

```javascript

```

---

### Question 2 — Build It (With Jitter)

Add jitter to your implementation. Explain why jitter matters.

**Your implementation:**

```javascript

```

**Why jitter?** _____

---

### Question 3 — Build It

Implement a `withTimeout(promise, ms)` that rejects if the promise doesn't resolve within `ms` milliseconds:

```javascript
function withTimeout(promise, ms) {
  // Your implementation
}
```

**Your implementation:**

```javascript

```

---

### Question 4 — Build It (Advanced)

Combine retry + timeout: retry up to 3 times, but each individual attempt has a 5-second timeout:

```javascript
async function fetchWithRetryAndTimeout(url, options = {}) {
  // Your implementation
}
```

**Your implementation:**

```javascript

```

---

## Interview Q&A (Write Your Own Answers)

### Q1: What is exponential backoff and why use it?

**Your answer:**

_____

---

### Q2: What is the thundering herd problem and how does jitter solve it?

**Your answer:**

_____

---

### Q3: When should you NOT retry a failed request?

**Your answer:**

_____

---

## My Answers

### Question 1 — Simple Implementation

```javascript
async function fetchWithRetry(fn, maxRetries = 3, baseDelay = 1000) {
  for (let attempt = 0; attempt <= maxRetries; attempt++) {
    try {
      return await fn();
    } catch (err) {
      if (attempt === maxRetries) throw err;
      const delay = baseDelay * Math.pow(2, attempt);
      await new Promise(r => setTimeout(r, delay));
    }
  }
}
```

### Question 2 — With Jitter

```javascript
async function fetchWithRetry(fn, maxRetries = 3, baseDelay = 1000) {
  for (let attempt = 0; attempt <= maxRetries; attempt++) {
    try {
      return await fn();
    } catch (err) {
      if (attempt === maxRetries) throw err;
      const delay = baseDelay * Math.pow(2, attempt);
      const jitter = delay * 0.25 * (Math.random() * 2 - 1);
      await new Promise(r => setTimeout(r, delay + jitter));
    }
  }
}
```

**Why jitter:** Without jitter, if 1000 clients all experience a failure at the same time, they all retry at exactly the same intervals (1s, 2s, 4s). This creates synchronized retry spikes that can re-crash a recovering server. Jitter adds random variation so retries are spread out over time, reducing peak load on the server.

### Question 3 — `withTimeout`

```javascript
function withTimeout(promise, ms) {
  return Promise.race([
    promise,
    new Promise((_, reject) =>
      setTimeout(() => reject(new Error(`Timeout after ${ms}ms`)), ms)
    )
  ]);
}
```

### Question 4 — Retry + Timeout Combined

```javascript
async function fetchWithRetryAndTimeout(url, { maxRetries = 3, baseDelay = 1000, timeout = 5000 } = {}) {
  for (let attempt = 0; attempt <= maxRetries; attempt++) {
    try {
      const controller = new AbortController();
      const timeoutId = setTimeout(() => controller.abort(), timeout);
      
      const response = await fetch(url, { signal: controller.signal });
      clearTimeout(timeoutId);
      
      if (!response.ok) throw new Error(`HTTP ${response.status}`);
      return response;
    } catch (err) {
      if (attempt === maxRetries) throw err;
      const delay = baseDelay * Math.pow(2, attempt);
      await new Promise(r => setTimeout(r, delay));
    }
  }
}
```

---

## Interview Q&A — My Model Answers

### Q1: What is exponential backoff?

**Ideal Answer:**

- Exponential backoff is a retry strategy where the wait time between attempts grows exponentially — typically doubling each time (1s, 2s, 4s, 8s)
- This is better than fixed-interval retries because it gives a failing server progressively more time to recover
- If the server is overloaded, hammering it with retries every second makes things worse — exponential backoff naturally reduces pressure over time
- Also add a **max delay cap** (e.g., 30 seconds) so the wait doesn't grow indefinitely
- And **jitter** (random variation) to prevent the thundering herd problem where many clients retry simultaneously

### Q2: Thundering herd and jitter?

**Ideal Answer:**

- The **thundering herd problem** occurs when many clients experience a failure at the same time — like a server going down
- Without jitter, all clients using the same backoff formula retry at exactly the same intervals — so after 1 second, 1000 clients all hit the server simultaneously. If it just recovered, this spike can crash it again
- **Jitter** adds random variation to the delay — typically ±25%
- So instead of all clients retrying at exactly 1000ms, they retry between 750ms and 1250ms, spreading the load
- This gives the server a smoother recovery curve instead of sharp spikes

### Q3: When NOT to retry?

**Ideal Answer:**

- Don't retry when the error is **deterministic** — meaning retrying won't change the outcome:
  - **400 Bad Request** — your request is malformed, sending it again won't fix it
  - **401/403 Unauthorized/Forbidden** — you need to re-authenticate, not retry
  - **404 Not Found** — the resource doesn't exist
  - **422 Validation Error** — your data is invalid
- DO retry on:
  - **Network errors** — connection might be temporarily down
  - **500 Internal Server Error** — might be a transient bug
  - **503 Service Unavailable** — server is overloaded but might recover
  - **429 Too Many Requests** — respect the Retry-After header and try later
  - **Timeout** — server might have been temporarily slow
- The key principle: retry on TRANSIENT failures (might work next time), don't retry on PERMANENT failures (will always fail with same input)

---

## Key Takeaways

- Exponential backoff: `delay = baseDelay × 2^attempt`
- Cap with `Math.min(delay, maxDelay)` to prevent infinite growth
- Jitter prevents thundering herd (±25% randomization)
- Don't retry deterministic errors (400, 401, 404)
- DO retry transient errors (network, 500, 503, timeout)
- AbortController for cancellable retries
- Circuit breaker for "stop trying after N failures"
- Interview version: ~10 lines. Production version: ~40 lines.

---

## Week 2 Complete! 🎉

You now have deep understanding of:
1. Callbacks → why they're problematic
2. Promises → built from scratch
3. async/await → sugar over promises, error handling, parallel patterns
4. Combinators → all 4 implemented from scratch
5. Generators → pause/resume, iterators, async runner
6. Retry → production-ready pattern with backoff + jitter

---

*Previous: [Day 5 — Generators & Iterators](../day-05/summary.md)*
*Back to: [Week 2 Overview](../../progress.md)*
