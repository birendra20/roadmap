# Week 4, Day 5 — Network & Performance APIs

## Interview-Ready Definition

**Fetch API** is the modern replacement for XMLHttpRequest. It returns Promises, supports streaming, AbortController for cancellation, and request/response interceptors via wrapper functions. Key gotcha: `fetch` does NOT reject on HTTP errors (404, 500) — only on network failures. You must check `response.ok`.

**Core Web Vitals** are Google's metrics for user experience: **LCP** (Largest Contentful Paint — when main content is visible, target < 2.5s), **INP** (Interaction to Next Paint — responsiveness, target < 200ms), and **CLS** (Cumulative Layout Shift — visual stability, target < 0.1). These directly affect SEO ranking.

## Fetch API Deep Dive

```javascript
// Basic fetch with error handling
async function fetchJSON(url, options = {}) {
  const response = await fetch(url, options);
  
  if (!response.ok) {
    throw new Error(`HTTP ${response.status}: ${response.statusText}`);
  }
  
  return response.json();
}

// With AbortController (cancellation)
const controller = new AbortController();

fetch('/api/data', { signal: controller.signal })
  .then(r => r.json())
  .catch(err => {
    if (err.name === 'AbortError') console.log('Cancelled');
    else throw err;
  });

// Cancel after 5 seconds
setTimeout(() => controller.abort(), 5000);

// Modern: AbortSignal.timeout (one-liner timeout)
fetch('/api/data', { signal: AbortSignal.timeout(5000) });
```

### Building a Fetch Wrapper

```javascript
async function api(url, options = {}) {
  const {
    timeout = 10000,
    retries = 0,
    baseURL = '/api',
    headers = {},
    ...fetchOptions
  } = options;

  const fullURL = url.startsWith('http') ? url : `${baseURL}${url}`;
  
  const config = {
    ...fetchOptions,
    headers: {
      'Content-Type': 'application/json',
      ...headers,
    },
    signal: AbortSignal.timeout(timeout),
  };

  let lastError;
  for (let attempt = 0; attempt <= retries; attempt++) {
    try {
      const response = await fetch(fullURL, config);
      
      if (!response.ok) {
        const body = await response.text();
        throw new Error(`HTTP ${response.status}: ${body}`);
      }
      
      return await response.json();
    } catch (err) {
      lastError = err;
      if (attempt < retries) {
        await new Promise(r => setTimeout(r, 1000 * Math.pow(2, attempt)));
      }
    }
  }
  
  throw lastError;
}

// Usage
const user = await api('/users/1', { timeout: 5000, retries: 2 });
```

## Performance API

```javascript
// Mark + Measure (custom timing)
performance.mark('fetch-start');
await fetch('/api/data');
performance.mark('fetch-end');
performance.measure('fetch-duration', 'fetch-start', 'fetch-end');

const measure = performance.getEntriesByName('fetch-duration')[0];
console.log(`Fetch took ${measure.duration}ms`);

// Navigation Timing
const nav = performance.getEntriesByType('navigation')[0];
console.log(`DOM Content Loaded: ${nav.domContentLoadedEventEnd}ms`);
console.log(`Full page load: ${nav.loadEventEnd}ms`);
console.log(`TTFB: ${nav.responseStart - nav.requestStart}ms`);
```

## Core Web Vitals

| Metric | What it measures | Good | Needs Work | Poor |
|--------|-----------------|------|-----------|------|
| **LCP** | When largest content element renders | < 2.5s | 2.5-4s | > 4s |
| **INP** | Delay between interaction and visual response | < 200ms | 200-500ms | > 500ms |
| **CLS** | How much layout shifts unexpectedly | < 0.1 | 0.1-0.25 | > 0.25 |

### How to Improve Each

| Metric | Common Causes | Fixes |
|--------|--------------|-------|
| LCP | Large images, render-blocking CSS/JS, slow server | Preload hero image, inline critical CSS, CDN, SSR |
| INP | Long tasks blocking main thread, heavy JS | Code split, defer non-critical JS, Web Workers |
| CLS | Images without dimensions, dynamic content injection, web fonts | Set width/height on images, reserve space, font-display: swap |

### Measuring in Code

```javascript
// Using web-vitals library
import { onLCP, onINP, onCLS } from 'web-vitals';

onLCP(metric => sendToAnalytics('LCP', metric.value));
onINP(metric => sendToAnalytics('INP', metric.value));
onCLS(metric => sendToAnalytics('CLS', metric.value));
```

## Key Points
- `fetch` doesn't reject on 404/500 — check `response.ok`
- AbortController for cancellation; `AbortSignal.timeout(ms)` for timeouts
- Performance.mark/measure for custom timing
- Core Web Vitals affect SEO ranking directly
- LCP = loading speed, INP = interactivity, CLS = visual stability
- Use `web-vitals` library to measure in production

## Practice
- Build a fetch wrapper with timeout, retry, and error handling
- Measure a page's Core Web Vitals using Performance API
- Explain how to improve LCP for a slow-loading page
