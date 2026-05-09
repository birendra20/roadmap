# Week 7, Day 5 — Code Splitting & Bundle Optimization

## Topics Covered
1. [Bundle Optimization](./01-bundle-optimization.md)

## Key Takeaways

### Code Splitting Strategies
- **Route-based** — each page is a separate chunk (React.lazy + Suspense)
- **Component-based** — heavy modals, charts, admin panels loaded on demand
- **Library-based** — import only what you need (`import { debounce } from 'lodash-es'`)

### Bundle Analysis Tools
- `webpack-bundle-analyzer` — visual treemap of bundle contents
- `source-map-explorer` — analyze what's in each chunk
- `bundlephobia.com` — check package size before installing

### Tree Shaking
- Eliminates dead code (unused exports) at build time
- **Requires ES modules** (`import/export`) — CommonJS (`require`) breaks it
- Named imports enable it: `import { map } from 'lodash-es'` ✅
- Default imports of large libraries break it: `import _ from 'lodash'` ❌

### Quick Wins

| Optimization | Impact |
|-------------|--------|
| Route-based splitting | Reduces initial load by 40-70% |
| Replace moment.js with date-fns or dayjs | Save ~70KB |
| Use lodash-es with named imports | Save ~70KB |
| Dynamic import heavy components | Reduces main chunk |
| Compression (gzip/brotli) | 60-80% size reduction |
| Image optimization (WebP, lazy) | Huge LCP improvement |

## Interview Questions Covered
- How would you reduce bundle size in a React app?
- What is tree shaking and what breaks it?
- How do you analyze what's in your bundle?
