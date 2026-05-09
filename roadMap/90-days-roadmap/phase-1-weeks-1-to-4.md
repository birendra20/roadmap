# Phase 1: Foundation + AI Native Skills (Weeks 1–4)

## Priority Order This Phase
1. 🔥 Project Portfolio & Storytelling (your biggest weapon)
2. 🤖 AI-Native Development Skills
3. 📚 JavaScript/React Deep Dive

## Daily Schedule (3.5–4 hrs)

| Time Block | Activity | Duration |
|-----------|----------|----------|
| Morning (before work) | AI-native practice + project work | 1.5 hrs |
| Lunch break | JS/React concept (1 topic) | 30 min |
| Evening (after work) | JS/React deep dive + machine coding | 1.5 hrs |

---

## Track 1: Project Portfolio & Storytelling (Your #1 Advantage)

### Why this is first
Most frontend interviews at good companies (especially AI-native ones) care more about:
- What you've built
- How you think about architecture
- How you make trade-off decisions
- How you'd improve what you built

You already have killer projects. You just need to **articulate them like a senior engineer**.

### Week 1–2: Document Your Projects in Interview-Ready Format

#### Project 1: Visual Chat Builder (VCB)

Prepare to explain in 5 minutes:

**What is it?**
- A low-code/no-code platform that lets developers visually configure chat interfaces
- Real-time preview + generates production-ready code
- Reduced integration time by ~90% vs manual SDK integration

**Architecture decisions you made:**
- How did you structure the component tree?
- How does the config → preview → code generation pipeline work?
- How do you handle real-time preview updates without performance issues?
- What state management approach did you use and why?
- How do you handle undo/redo (if applicable)?
- How does the drag-and-drop system work?

**Challenges you solved:**
- Performance with complex configurations
- Keeping preview in sync with config changes
- Supporting multiple output formats (React, HTML, etc.)
- Making it extensible for new components/features

**If you were to rebuild it today:**
- What would you change?
- What technical debt exists?
- How would you scale it for 10x more users?

#### Project 2: Chat Widget Builder + @cometchat/chat-embed

**What is it?**
- Embeddable chat widget deployable via CDN script
- Works across HTML, WordPress, Webflow, Wix
- Published NPM package with 360+ weekly downloads

**Architecture decisions:**
- How do you isolate widget styles from host page? (Shadow DOM? iframe? CSS modules?)
- How does the CDN script bootstrap the widget?
- How do you handle authentication flows (guest, UID, authToken)?
- How do you keep bundle size small for CDN delivery?
- How do you handle cross-origin communication?

**Challenges:**
- Working across different platforms (WordPress, Wix, etc.)
- Handling different auth flows
- Performance on slow connections
- Version management and backward compatibility

#### Project 3: Developer Dashboard

**What is it?**
- The main interface for CometChat developers
- Manages apps, configurations, analytics, push notifications, OAuth

**Architecture decisions:**
- How is the dashboard structured (routing, lazy loading)?
- How do you handle real-time data updates?
- How did you implement OAuth onboarding?
- State management strategy for complex forms?

#### Project 4: AI Agent Chat Widget

**What is it?**
- Extended VCB to support AI-powered assistant deployments
- CDN-based integration with configurable auth flows

**Architecture decisions:**
- How does the AI agent integrate with the existing chat widget?
- How do you handle streaming responses?
- How do you manage conversation context?
- How does the configurable auth flow work?

### Week 1–2 Action Items:
- [ ] Write 1-page architecture doc for each project (for your own reference)
- [ ] Practice explaining each project in 5 minutes (record yourself)
- [ ] Identify 2–3 "hard problems" you solved in each project
- [ ] Prepare "if I rebuilt this today" answers for each
- [ ] Create a simple architecture diagram for VCB and Widget Builder

---

## Track 2: AI-Native Development Skills (The Market Differentiator)

### Why this matters NOW

From the CometChat JD you shared:
> "AI-native here means you build with agents by default. We expect 100% of the code to be generated via agentic tools (Cursor, Claude Code, and similar), while you own everything that actually matters: problem framing, architecture, tradeoffs, review quality, tests, performance, and security."

This is not just CometChat — this is where the entire industry is heading. Companies want engineers who can:
1. Frame problems clearly for AI agents
2. Architect systems before generating code
3. Review AI-generated code critically
4. Debug code they didn't manually write
5. Ship 3–5x faster using AI tools

### Week 1: AI Tools Setup & Fundamentals

**Day 1: Tool Setup**
- Install Cursor IDE (if not already using)
- Set up Claude (Anthropic) API access
- Set up GitHub Copilot
- Explore Kiro (you're already here!)
- Understand: Cursor vs Copilot vs Claude Code — when to use which

**Day 2: Prompt Engineering for Code Generation**
- Learn to write effective prompts for code generation
- Practice: Give the same task to AI with vague vs specific prompts — compare output quality
- Key skill: Breaking a feature into small, well-defined prompts

**Day 3: Architecture-First AI Workflow**
- Practice: Before asking AI to write code, write the architecture yourself
  - Component breakdown
  - Data flow
  - API contracts
  - State management plan
- Then use AI to implement each piece
- Compare: AI code with architecture guidance vs without

**Day 4: Code Review of AI Output**
- Generate 5 React components using AI
- Review each for:
  - Performance issues (unnecessary re-renders, missing memoization)
  - Security issues (XSS, injection)
  - Accessibility gaps
  - Edge cases not handled
  - Code that "looks right" but has subtle bugs

**Day 5: Debugging AI-Generated Code**
- Intentionally generate complex code with AI
- Introduce bugs or let AI introduce them
- Practice debugging without having written the code yourself
- Key skill: Reading and understanding unfamiliar code patterns quickly

**Day 6: Practice Project**
- Build a small feature entirely using AI-native workflow:
  1. You: Define requirements and architecture
  2. AI: Generate the code
  3. You: Review, test, fix issues
  4. Measure: How fast were you? What did AI get wrong?

### Week 2: Advanced AI-Native Patterns

**Day 1: Multi-file Generation & Refactoring**
- Use AI to scaffold an entire feature (component + hook + test + types)
- Practice: Refactor existing code using AI while maintaining functionality
- Key skill: Giving AI enough context about your codebase

**Day 2: Test Generation & Validation**
- Use AI to generate tests for your components
- Review: Are the tests actually testing the right things?
- Practice: Write the test spec yourself, let AI implement
- Key skill: Knowing what to test vs letting AI decide

**Day 3: AI for System Design**
- Use AI as a brainstorming partner for architecture decisions
- Practice: "I need to design X. Here are my constraints. What are the trade-offs between approach A and B?"
- Key skill: Evaluating AI's architectural suggestions critically

**Day 4: AI for Performance Optimization**
- Feed AI your component code and ask for performance improvements
- Validate each suggestion — does it actually help?
- Practice: Use AI to analyze bundle size and suggest code splitting strategies

**Day 5: Building AI-Powered Features**
- Build a feature that integrates with AI APIs (OpenAI, Anthropic)
- Examples:
  - Smart autocomplete for a form
  - AI-powered search with natural language
  - Chat interface with streaming responses
- This directly maps to what companies want

**Day 6: Portfolio Project — AI-Enhanced App**
- Start building a small project that showcases AI-native skills:
  - Idea: "AI-powered component generator" — user describes a component, AI builds it, preview renders live
  - Or: "Smart documentation tool" — paste code, get auto-generated docs
  - This becomes a portfolio piece AND interview talking point

### Week 3–4: AI-Native Portfolio Project (Build in Public)

**Goal:** Build one impressive project using AI-native workflow that you can show in interviews.

**Project Ideas (pick one):**

1. **AI Chat Widget Builder** (leverages your CometChat experience)
   - User describes what they want in natural language
   - AI generates the chat widget configuration
   - Live preview updates in real-time
   - Export as embeddable code
   - Tech: React + TypeScript + OpenAI API + your widget knowledge

2. **AI-Powered Dashboard Generator**
   - User describes their data and what they want to see
   - AI generates dashboard layout with charts
   - Drag-and-drop customization
   - Tech: React + TypeScript + AI API + charting library

3. **Intelligent Code Review Tool**
   - Paste React code → get AI-powered review
   - Checks: performance, accessibility, security, best practices
   - Suggests fixes with explanations
   - Tech: React + TypeScript + AI API + AST parsing

**Week 3 Plan:**
- Day 1–2: Architecture & design (YOU do this, not AI)
- Day 3–4: Core implementation using AI-native workflow
- Day 5–6: Polish, edge cases, error handling

**Week 4 Plan:**
- Day 1–2: Add tests (AI-generated, you-reviewed)
- Day 3: Performance optimization
- Day 4: Deploy (Vercel/Netlify)
- Day 5: Write a brief README explaining your AI-native workflow
- Day 6: Record a 2-min demo video

---

## Track 3: JavaScript Deep Dive (Weeks 1–4)

### Why this still matters
Even in AI-native roles, you need to **evaluate** AI-generated code. You can't review what you don't understand.

### Week 1: Core JS Concepts (30 min lunch + 45 min evening)

**Day 1: Execution Context & Hoisting**
- What is execution context? (Global, Function, Eval)
- Creation phase vs execution phase
- Variable hoisting (var vs let/const)
- Function hoisting (declaration vs expression)
- Practice: Predict output of 5 tricky hoisting questions
- Questions to practice:
  ```
  console.log(a); var a = 5;
  console.log(b); let b = 5;
  foo(); function foo() { console.log('hi'); }
  bar(); var bar = function() { console.log('hi'); }
  ```

**Day 2: Closures (Deep)**
- What is a closure? (function + its lexical environment)
- Practical uses: data privacy, function factories, partial application
- Common interview patterns:
  ```
  for (var i = 0; i < 3; i++) {
    setTimeout(() => console.log(i), 1000);
  }
  // Fix this using closures, let, or IIFE
  ```
- Build from scratch:
  - Counter with increment/decrement/reset using closures
  - once() function — only executes callback once
  - memoize() function using closure for cache

**Day 3: `this` Keyword (All Rules)**
- Default binding (global/undefined in strict)
- Implicit binding (object method)
- Explicit binding (call, apply, bind)
- `new` binding
- Arrow functions (lexical `this`)
- Priority order when multiple rules apply
- Practice: 10 "what is `this`?" questions
  ```
  const obj = {
    name: 'Birendra',
    greet: function() { console.log(this.name); },
    greetArrow: () => { console.log(this.name); }
  };
  obj.greet(); // ?
  obj.greetArrow(); // ?
  const fn = obj.greet;
  fn(); // ?
  ```

**Day 4: Prototypes & Inheritance**
- Prototype chain — how property lookup works
- `__proto__` vs `prototype` vs `Object.getPrototypeOf()`
- Constructor functions vs classes (syntactic sugar)
- `Object.create()` — prototypal inheritance
- Practice: Implement inheritance without `class` keyword
- Understand: How `instanceof` works under the hood

**Day 5: Event Loop, Microtasks, Macrotasks**
- Call stack, Web APIs, callback queue, microtask queue
- Order: Synchronous → Microtasks (Promise.then, queueMicrotask) → Macrotasks (setTimeout, setInterval)
- Practice: Predict output order:
  ```
  console.log('1');
  setTimeout(() => console.log('2'), 0);
  Promise.resolve().then(() => console.log('3'));
  console.log('4');
  // Output: 1, 4, 3, 2
  ```
- Advanced: requestAnimationFrame timing, MutationObserver
- Build: Visualize event loop with a simple diagram for each problem

**Day 6: Revision**
- Explain all 5 topics without notes (to yourself or record)
- If stuck on any, re-study that one

### Week 2: Async JavaScript

**Day 1: Callbacks & Callback Hell**
- Why callbacks exist (non-blocking I/O)
- Callback hell / pyramid of doom
- Error-first callback pattern (Node.js style)
- Practice: Convert callback-based code to promises

**Day 2: Promises — Implement from Scratch**
- Promise states: pending, fulfilled, rejected
- `.then()`, `.catch()`, `.finally()` chaining
- **Implement MyPromise class:**
  ```
  class MyPromise {
    constructor(executor) { ... }
    then(onFulfilled, onRejected) { ... }
    catch(onRejected) { ... }
    static resolve(value) { ... }
    static reject(reason) { ... }
  }
  ```
- This is a very common interview question

**Day 3: async/await & Error Handling**
- How async/await is syntactic sugar over promises
- Error handling: try/catch vs .catch()
- Common mistake: forgetting await (returns Promise, not value)
- Sequential vs parallel execution:
  ```
  // Sequential (slow)
  const a = await fetchA();
  const b = await fetchB();

  // Parallel (fast)
  const [a, b] = await Promise.all([fetchA(), fetchB()]);
  ```
- Practice: Refactor callback code → promises → async/await

**Day 4: Promise Combinators — Implement Each**
- `Promise.all()` — all must resolve, fails fast on first rejection
- `Promise.allSettled()` — waits for all, returns status of each
- `Promise.race()` — first to settle wins
- `Promise.any()` — first to resolve wins (ignores rejections)
- **Implement all 4 from scratch** — very common interview question
  ```
  function myPromiseAll(promises) {
    return new Promise((resolve, reject) => {
      // your implementation
    });
  }
  ```

**Day 5: Generators & Iterators**
- Iterator protocol (`Symbol.iterator`, `next()`)
- Generator functions (`function*`, `yield`)
- Use cases: lazy evaluation, infinite sequences, async flow control
- Practice: Build a range generator, fibonacci generator
- Understand: How Redux-Saga uses generators

**Day 6: Build — Retry Mechanism with Exponential Backoff**
```
async function fetchWithRetry(url, options = {}) {
  const { maxRetries = 3, baseDelay = 1000 } = options;
  // Implement: retry on failure with exponential backoff
  // 1st retry: 1s, 2nd: 2s, 3rd: 4s
  // Add jitter to prevent thundering herd
}
```

### Week 3: Implement Utility Functions from Scratch

These are the most commonly asked "implement X" questions in frontend interviews:

**Day 1: Debounce & Throttle**
```javascript
// Debounce: Execute after delay, reset timer on each call
function debounce(fn, delay) {
  let timer;
  return function(...args) {
    clearTimeout(timer);
    timer = setTimeout(() => fn.apply(this, args), delay);
  };
}

// Throttle: Execute at most once per interval
function throttle(fn, interval) {
  let lastTime = 0;
  return function(...args) {
    const now = Date.now();
    if (now - lastTime >= interval) {
      lastTime = now;
      fn.apply(this, args);
    }
  };
}
```
- Implement both with leading/trailing edge options
- Implement cancel functionality
- Write test cases for each

**Day 2: Currying & Partial Application**
```javascript
// curry(fn) — transforms f(a, b, c) into f(a)(b)(c)
function curry(fn) {
  return function curried(...args) {
    if (args.length >= fn.length) {
      return fn.apply(this, args);
    }
    return function(...args2) {
      return curried.apply(this, args.concat(args2));
    };
  };
}

// Also implement: sum(1)(2)(3)...() with variable args
function sum(a) {
  return function(b) {
    if (b === undefined) return a;
    return sum(a + b);
  };
}
```

**Day 3: Deep Clone & Deep Equal**
```javascript
// Deep clone — handle objects, arrays, dates, regex, maps, sets
function deepClone(obj) {
  // Handle: null, primitives, Date, RegExp, Array, Object, Map, Set
  // Handle circular references (use WeakMap)
}

// Deep equal — compare two values deeply
function deepEqual(a, b) {
  // Handle all types including nested objects/arrays
}
```

**Day 4: Event Emitter (Pub/Sub)**
```javascript
class EventEmitter {
  constructor() { this.events = {}; }
  on(event, listener) { /* subscribe */ }
  off(event, listener) { /* unsubscribe */ }
  emit(event, ...args) { /* trigger all listeners */ }
  once(event, listener) { /* subscribe, auto-remove after first call */ }
}
```
- This is asked at Flipkart, Razorpay, Atlassian frequently

**Day 5: Flatten, Pipe, Compose**
```javascript
// Flatten array to any depth
function flatten(arr, depth = Infinity) { }

// Flatten object: { a: { b: { c: 1 } } } → { 'a.b.c': 1 }
function flattenObject(obj, prefix = '') { }

// Pipe: pipe(fn1, fn2, fn3)(x) = fn3(fn2(fn1(x)))
function pipe(...fns) {
  return (x) => fns.reduce((acc, fn) => fn(acc), x);
}

// Compose: compose(fn1, fn2, fn3)(x) = fn1(fn2(fn3(x)))
function compose(...fns) {
  return (x) => fns.reduceRight((acc, fn) => fn(acc), x);
}
```

**Day 6: Implement bind, call, apply**
```javascript
// Polyfill Function.prototype.bind
Function.prototype.myBind = function(context, ...args) {
  const fn = this;
  return function(...newArgs) {
    return fn.apply(context, [...args, ...newArgs]);
  };
};

// Polyfill Function.prototype.call
Function.prototype.myCall = function(context, ...args) {
  context = context || globalThis;
  const sym = Symbol();
  context[sym] = this;
  const result = context[sym](...args);
  delete context[sym];
  return result;
};
```

### Week 4: DOM, Browser APIs & Performance

**Day 1: Event Delegation & Propagation**
- Bubbling vs capturing phase
- `event.stopPropagation()` vs `event.stopImmediatePropagation()`
- Event delegation pattern — why it's efficient
- Practice: Build a todo list using only event delegation on parent

**Day 2: IntersectionObserver & MutationObserver**
- IntersectionObserver: lazy loading images, infinite scroll, analytics
- MutationObserver: watching DOM changes
- Practice: Build lazy-loading image component using IntersectionObserver
- Practice: Build a "changes detected" indicator using MutationObserver

**Day 3: Web Workers & Performance**
- Web Workers: offload heavy computation
- SharedArrayBuffer & Atomics (basics)
- requestAnimationFrame vs setTimeout for animations
- requestIdleCallback for non-urgent work
- Practice: Move a heavy calculation to a Web Worker

**Day 4: Storage & Caching**
- localStorage vs sessionStorage vs cookies vs IndexedDB
- When to use each
- Storage limits and security considerations
- Practice: Build a caching layer with TTL (time-to-live) using localStorage

**Day 5: Network & Performance APIs**
- Fetch API deep dive (AbortController, streaming, interceptors)
- Performance API (performance.mark, performance.measure)
- Core Web Vitals (LCP, FID/INP, CLS) — what they are, how to improve
- Practice: Build a fetch wrapper with timeout, retry, and caching

**Day 6: Revision + Mini Project**
- Build a small utility library with: debounce, throttle, deepClone, EventEmitter
- Publish to npm (or just GitHub) — adds to your portfolio

---

## End of Phase 1 Checklist

- [ ] Can explain all 4 projects in 5 minutes each with architecture details
- [ ] Comfortable using AI tools (Cursor/Claude) for code generation + review
- [ ] Started or completed AI-native portfolio project
- [ ] Can implement: debounce, throttle, Promise, EventEmitter, curry, deepClone from memory
- [ ] Solid understanding of: closures, this, event loop, prototypes, async patterns
- [ ] Can explain trade-offs in your architectural decisions

---

## Resources for Phase 1

### AI-Native Skills
- [Cursor IDE](https://cursor.sh) — AI-native code editor
- [Claude](https://claude.ai) — For architecture discussions and code review
- [Anthropic Prompt Engineering Guide](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering)
- [AI-native engineering blog posts](https://www.cursor.com/blog) — How teams use AI tools

### JavaScript
- [javascript.info](https://javascript.info) — Best comprehensive JS resource
- [You Don't Know JS](https://github.com/getify/You-Dont-Know-JS) — Deep JS understanding
- [BigFrontEnd.dev](https://bigfrontend.dev) — JS implementation challenges
- [GreatFrontEnd](https://www.greatfrontend.com) — Frontend-specific prep

### Project Documentation
- Practice explaining projects using the STAR method
- Record yourself — listen back for clarity and confidence
