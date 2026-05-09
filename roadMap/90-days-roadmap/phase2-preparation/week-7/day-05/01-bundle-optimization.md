# Code Splitting & Bundle Optimization

## Why Bundle Size Matters

| Bundle Size | First Load (3G) | User Experience |
|-------------|-----------------|-----------------|
| < 100KB | < 2s | Excellent |
| 100-300KB | 2-5s | Acceptable |
| 300KB-1MB | 5-15s | Poor |
| > 1MB | > 15s | Terrible |

Every 100ms of load time = ~1% drop in conversion (Amazon study).

---

## Code Splitting Strategies

### 1. Route-Based (Most Impact)

```jsx
const Home = lazy(() => import('./pages/Home'));
const Dashboard = lazy(() => import('./pages/Dashboard'));
const Admin = lazy(() => import('./pages/Admin'));
```

**Impact:** Reduces initial bundle by 40-70%. User only downloads the page they're visiting.

### 2. Component-Based (Heavy UI)

```jsx
// Only load chart library when user opens analytics tab
const Chart = lazy(() => import('./components/AnalyticsChart'));

// Only load editor when user clicks "Edit"
const RichEditor = lazy(() => import('./components/RichEditor'));
```

### 3. Library-Based (Import What You Need)

```javascript
// ❌ Imports entire lodash (~70KB)
import _ from 'lodash';
_.debounce(fn, 300);

// ✅ Imports only debounce (~1KB)
import { debounce } from 'lodash-es';
debounce(fn, 300);

// ✅ Or even more specific
import debounce from 'lodash/debounce';
```

---

## Tree Shaking

### What It Is

Tree shaking eliminates **dead code** (unused exports) from the final bundle at build time. The bundler analyzes which exports are actually imported and removes the rest.

### What Enables It

- **ES Modules** (`import`/`export`) — static analysis possible
- **Named imports** — bundler knows exactly what you use
- **`sideEffects: false`** in package.json — tells bundler it's safe to remove unused files

### What Breaks It

```javascript
// ❌ CommonJS — bundler can't statically analyze
const _ = require('lodash'); // Entire library included

// ❌ Dynamic property access — bundler can't know what's used
import * as utils from './utils';
const fn = utils[dynamicKey]; // Can't tree-shake

// ❌ Side effects in module scope
// file: analytics.js
console.log('loaded'); // Side effect — can't be removed even if nothing is imported
export const track = () => {};
```

### What Works

```javascript
// ✅ Named imports from ES module
import { map, filter } from 'lodash-es'; // Only map and filter in bundle

// ✅ Direct file imports
import Button from './components/Button'; // Only Button code
```

---

## Bundle Analysis

### webpack-bundle-analyzer

```bash
# Add to build script
npx webpack-bundle-analyzer dist/stats.json

# Or with Create React App
npm run build -- --stats
npx webpack-bundle-analyzer build/bundle-stats.json
```

Shows a visual treemap — immediately see which packages are largest.

### What to Look For

| Red Flag | Fix |
|----------|-----|
| moment.js (300KB+) | Replace with date-fns (~7KB) or dayjs (~2KB) |
| lodash (70KB) | Use lodash-es with named imports |
| Entire icon library | Import individual icons |
| Duplicate dependencies | Check with `npm dedupe` |
| Large polyfills | Target modern browsers, use browserslist |
| Source maps in production | Disable or use hidden source maps |

---

## Optimization Checklist

### Build-Time
- [ ] Route-based code splitting (React.lazy)
- [ ] Tree shaking enabled (ES modules, no CommonJS)
- [ ] Remove unused dependencies (`depcheck`)
- [ ] Replace heavy libraries with lighter alternatives
- [ ] Analyze bundle with webpack-bundle-analyzer
- [ ] Enable compression (gzip/brotli on server)

### Runtime
- [ ] Lazy load below-the-fold components
- [ ] Virtualize long lists (react-window)
- [ ] Lazy load images (`loading="lazy"`)
- [ ] Use WebP/AVIF image formats
- [ ] Preload critical resources (`<link rel="preload">`)
- [ ] Prefetch next-page chunks on hover (`<link rel="prefetch">`)

---

## Interview Q&A

**Q: How would you reduce bundle size in a React app?**

**Ideal Answer:**

- Start by analyzing the current bundle with webpack-bundle-analyzer to identify the biggest contributors
- Then apply these strategies in order of impact:
  - Route-based code splitting with React.lazy — each page loads its own chunk
  - Replace heavy libraries (moment→dayjs, lodash→lodash-es with named imports)
  - Component-based splitting for heavy UI (charts, editors, admin panels)
  - Ensure tree shaking works — use ES modules, check for CommonJS imports
  - Remove unused dependencies with depcheck
  - Enable gzip/brotli compression on the server
- Measure before and after each change to confirm the improvement

---

**Q: What is tree shaking?**

**Ideal Answer:**

- Tree shaking is a build-time optimization that eliminates dead code — specifically, unused exports from ES modules
- The bundler statically analyzes import statements to determine which exports are actually used, and removes everything else from the final bundle
- It requires **ES module syntax** (import/export) because these are statically analyzable — the bundler can determine at build time what's used without running the code
- CommonJS (`require`) is dynamic and can't be tree-shaken
- Common things that break tree shaking:
  - Importing entire libraries with `import *`
  - Using CommonJS modules
  - Modules with side effects in their top-level scope

---

*Back to: [Day 5 Summary](./summary.md)*
