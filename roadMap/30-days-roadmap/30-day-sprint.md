# 30-Day Sprint Roadmap — Birendra Gupta

## Goal
Prepare enough in 30 days so that:
1. ✅ You have the internal compensation conversation (Week 1–2)
2. ✅ If it doesn't work out, you're ready to start applying immediately (Week 3–4)
3. ✅ You can clear machine coding + JS/React rounds (most common for frontend)
4. ✅ You can talk about your projects like a senior architect
5. ✅ You have an AI-native edge over other candidates

## Priority (Only What Matters Most)
1. 🎯 Project storytelling (your #1 differentiator)
2. 🤖 AI-Native skills (market demand in 2026)
3. 💻 Machine coding (most common frontend round)
4. 📚 JS/React deep concepts (asked in every interview)
5. 🏗️ Frontend System Design (senior-level signal)
6. ⚡ DSA — bare minimum only (2/10 companies ask)

## Daily Schedule: 3.5–4 hrs

| Slot | Activity | Time |
|------|----------|------|
| Morning (before work) | Core prep (JS/React OR Machine coding) | 1.5 hrs |
| Lunch | 1 concept deep dive | 30 min |
| Evening (after work) | Project prep OR System Design OR AI-native | 1.5 hrs |

---

## Week 1: Project Storytelling + Internal Negotiation + JS Foundations

### 🎯 Priority: Have the compensation conversation THIS week

**Day 1: Prepare for the talk**
- Re-read `compensation-correction.md`
- Practice your pitch out loud 3 times
- Schedule a 1:1 with your manager for Day 3–5

**Day 2: Document your projects (interview-ready)**

Write a 1-page doc for each (for yourself):

**Visual Chat Builder (VCB):**
- What: Low-code platform, visual config → production-ready chat code
- Architecture: Component registry, config → preview pipeline, code generation
- Impact: 90% reduction in integration time
- Hard problems: Real-time preview sync, extensible component system, undo/redo
- If rebuilt today: What you'd change and why

**Chat Widget Builder + @cometchat/chat-embed:**
- What: Embeddable chat via CDN, works on WordPress/Wix/Webflow
- Architecture: Shadow DOM/iframe isolation, CDN bootstrap, auth flows
- Impact: 360+ weekly npm downloads, powers no-code deployment
- Hard problems: Cross-platform compatibility, bundle size, versioning

**Developer Dashboard:**
- What: Main interface for CometChat developers
- Architecture: Route-based code splitting, real-time data, OAuth flows
- Impact: Used by all CometChat customers daily

**AI Agent Widget:**
- What: Extended VCB for AI-powered assistant deployments
- Architecture: Streaming responses, configurable auth, CDN integration
- Impact: New product capability, live demo available

**Day 3–5: Have the compensation conversation**
- Use the pitch from `compensation-correction.md`
- Ask for ₹14–15 LPA (anchor at ₹18, accept ₹14+)
- If they say "next cycle" — ask for written commitment with timeline
- Give them 2 weeks to respond

**Day 3: JS — Closures + `this` + Event Loop**
- Closures: Write 5 examples, explain each. Build `once()`, `memoize()`, counter.
- `this`: All 4 rules + arrow functions. Solve 10 "what is this?" questions.
- Event loop: Predict output order of 5 mixed sync/async code snippets.
  ```javascript
  console.log('1');
  setTimeout(() => console.log('2'), 0);
  Promise.resolve().then(() => console.log('3'));
  console.log('4');
  // Answer: 1, 4, 3, 2
  ```

**Day 4: JS — Promises + async/await**
- Implement `MyPromise` from scratch (constructor, then, catch, resolve, reject)
- Implement `Promise.all()` and `Promise.race()` from scratch
- async/await: Sequential vs parallel execution
  ```javascript
  // Slow (sequential)
  const a = await fetchA();
  const b = await fetchB();
  
  // Fast (parallel)
  const [a, b] = await Promise.all([fetchA(), fetchB()]);
  ```

**Day 5: JS — Implement Utilities (Top Interview Questions)**
- `debounce(fn, delay)` — with cancel support
- `throttle(fn, interval)` — with leading/trailing options
- `deepClone(obj)` — handle objects, arrays, Date, null, circular refs
- `EventEmitter` — on, off, emit, once
- These 4 are asked in 70%+ of frontend interviews

**Day 6: JS — Implement More Utilities**
- `curry(fn)` — transform f(a,b,c) into f(a)(b)(c)
- `flatten(arr, depth)` — flatten nested arrays
- `pipe(...fns)` and `compose(...fns)`
- `Function.prototype.myBind()` — polyfill bind
- `Function.prototype.myCall()` — polyfill call

**Day 7: Rest + Revision**
- Re-explain closures, this, event loop without notes
- Re-implement debounce and Promise.all from memory
- If you can't → redo that topic

---

## Week 2: React Deep Dive + First Machine Coding Practice

**Day 8: React — Rendering & Reconciliation**
- Virtual DOM: What it is, how diffing works
- Why keys matter (demonstrate bugs without proper keys)
- State batching: React 18 auto-batching everywhere
- When components re-render: parent re-renders, state changes, context changes
- `React.memo()`: When it helps, when it doesn't

**Day 9: React — Hooks Internals**
- useState: Linked list of hooks, why rules of hooks exist
- Stale closure problem in useEffect:
  ```jsx
  // Bug: count is always 0 inside interval
  useEffect(() => {
    const id = setInterval(() => console.log(count), 1000);
    return () => clearInterval(id);
  }, []);
  // Fix: use ref, or include count in deps
  ```
- useRef vs useState: When to use each
- useMemo/useCallback: When they actually help (only with React.memo children or expensive computations)

**Day 10: React — Custom Hooks (Build 5)**
```jsx
// 1. useDebounce(value, delay)
// 2. useFetch(url) — with loading, error, abort
// 3. useLocalStorage(key, initialValue)
// 4. useOnClickOutside(ref, handler)
// 5. useIntersectionObserver(ref, options)
```
- Implement all 5 from scratch with proper cleanup
- These show up in machine coding rounds constantly

**Day 11: React — Advanced Patterns**
- Compound components (Tabs, Accordion)
- Context API performance pitfalls (split contexts, memoize values)
- Error Boundaries (implement one)
- Code splitting with React.lazy + Suspense
- Controlled vs Uncontrolled components

**Day 12: Machine Coding #1 — Autocomplete/Typeahead (90 min timed)**
Build from scratch:
- Input with dropdown suggestions
- Debounced API calls (use fake API or jsonplaceholder)
- Keyboard navigation (↑↓ Enter Escape)
- Highlight matching text
- Loading + empty + error states
- Recent searches (localStorage)

After building: Review your code. Is it clean? Reusable? Accessible?

**Day 13: Machine Coding #2 — Infinite Scroll (60 min timed)**
Build from scratch:
- Fetch paginated data from API
- Load more when near bottom (IntersectionObserver)
- Loading spinner at bottom
- "No more items" indicator
- Error state with retry button

**Day 14: Rest + Revision**
- Re-implement useDebounce and useFetch from memory
- Review your machine coding solutions — refactor for cleanliness
- Practice explaining your VCB project in 5 minutes (time yourself)

---

## Week 3: AI-Native + System Design + More Machine Coding

**Day 15: AI-Native — Setup & Workflow**
- Set up Cursor IDE (if not already)
- Practice: Build a React component using AI-native workflow:
  1. YOU write: Requirements + component API + state design
  2. AI generates: Implementation
  3. YOU review: Performance, security, edge cases, accessibility
- Key insight for interviews: "I own the architecture and decisions. AI handles implementation. I review everything."

**Day 16: AI-Native — Build a Small AI-Powered Feature**
- Build one of these (pick what excites you):
  - Chat interface with streaming AI responses (you know this!)
  - Smart form that auto-suggests field values
  - Code snippet explainer (paste code → get explanation)
- Use OpenAI/Anthropic API
- Deploy to Vercel
- This becomes your portfolio piece + interview talking point

**Day 17: Frontend System Design — Framework + Chat App**

**Framework (use for every answer):**
1. Requirements (functional + non-functional) — 5 min
2. Component architecture — 10 min
3. Data flow & state management — 10 min
4. API design & real-time — 10 min
5. Performance & optimization — 5 min
6. Trade-offs & edge cases — 5 min

**Practice: Design a Real-Time Chat Application** (your expertise!)
- WebSocket connection management
- Message list virtualization
- Optimistic updates
- Typing indicators
- Offline message queue
- Image lazy loading

Write your answer in 45 minutes. You should CRUSH this one.

**Day 18: Frontend System Design — Low-Code Builder**

**Practice: Design a Visual Builder (like your VCB)**
- Drag-and-drop component placement
- Config panel → live preview pipeline
- Undo/redo (command pattern)
- Code generation
- Component registry (extensible)
- Performance: Only re-render changed parts of preview

Write your answer in 45 minutes. Again — you built this. Own it.

**Day 19: Frontend System Design — Dashboard**

**Practice: Design a Real-Time Analytics Dashboard**
- Multiple widget types (charts, tables, KPIs)
- Real-time data (WebSocket vs polling vs SSE — trade-offs)
- Configurable layout (drag to rearrange)
- Date range filtering
- Performance with 20+ widgets on screen

**Day 20: Machine Coding #3 — Kanban Board (90 min timed)**
- Multiple columns (Todo, In Progress, Done)
- Drag and drop cards between columns
- Add/edit/delete cards
- Persist to localStorage

**Day 21: Rest + Revision**
- Practice explaining 3 system designs in 5 min each (elevator pitch)
- Review all machine coding solutions
- Finalize AI-native portfolio project (deploy if not done)

---

## Week 4: Polish + Behavioral + DSA Minimum + Ready to Apply

**Day 22: Machine Coding #4 — Multi-Step Form (60 min timed)**
- 3 steps: Personal Info → Address → Review & Submit
- Validation per step (can't proceed without valid fields)
- Back button preserves data
- Submit with loading state

**Day 23: Machine Coding #5 — Toast Notification System (45 min timed)**
- Global toast from anywhere in app
- Types: success, error, warning, info
- Auto-dismiss + manual dismiss
- Stack multiple toasts
- Slide-in animation

**Day 24: Behavioral Prep — Write Your STAR Stories**

Prepare these 5 stories (2–3 min each when spoken):

| # | Theme | Your Story |
|---|-------|-----------|
| 1 | Ownership | Architected VCB from scratch → 90% reduction in integration time |
| 2 | Technical Challenge | Infrastructure migration (react-app-rewired → CRACO, Node 14→20) |
| 3 | Innovation | Extended VCB for AI Agent deployments — new product capability |
| 4 | Collaboration | Working with product/design/backend on Dashboard features |
| 5 | Failure | [Prepare one honest story — what went wrong, what you learned] |

Practice each out loud. Record yourself. Listen back.

**Tricky questions — memorize these answers:**

"Why leaving?"
> "I've had great growth at CometChat. After 4 years and owning core products, I'm looking for new challenges at larger scale and compensation that reflects my market value."

"Expected CTC?"
> "I'm targeting ₹28–35 LPA based on my experience and market data. Flexible depending on overall package and role scope."

**Day 25: DSA — Only the Essentials (Part 1)**

You need just enough to not get eliminated. Focus on:

**Arrays + HashMap (most common):**
| Problem | Key Insight |
|---------|-------------|
| Two Sum (#1) | HashMap for O(n) |
| Best Time to Buy Stock (#121) | Track min, calc max profit |
| Maximum Subarray (#53) | Kadane's: reset when negative |
| Merge Intervals (#56) | Sort by start, merge overlapping |
| Group Anagrams (#49) | Sorted string as key |
| Valid Parentheses (#20) | Stack |

Solve all 6 today. Understand the pattern, not just the solution.

**Day 26: DSA — Only the Essentials (Part 2)**

**Sliding Window + Two Pointers:**
| Problem | Key Insight |
|---------|-------------|
| Longest Substring Without Repeating (#3) | Expand right, shrink left on duplicate |
| Container With Most Water (#11) | Two pointers from edges |
| 3Sum (#15) | Sort + two pointers |

**Trees (basic):**
| Problem | Key Insight |
|---------|-------------|
| Max Depth (#104) | 1 + max(left, right) |
| Invert Binary Tree (#226) | Swap left/right recursively |
| Level Order Traversal (#102) | BFS with queue |

Solve all 6 today.

**Day 27: Resume + LinkedIn Update**
- Update resume with:
  - "AI-Native Development" as a skill
  - Quantified impact (90%, 360+, 10K+)
  - Your portfolio project
  - Keywords: React, TypeScript, AI-Native, Low-code, SDK, System Design
- LinkedIn:
  - Headline: "Senior Frontend Engineer | React · TypeScript · AI-Native"
  - Enable "Open to Work" (recruiters only)
  - Feature your npm package and portfolio project

**Day 28: Mock Interview (Self or Peer)**
- 45 min: Pick 1 machine coding problem you haven't done → build it timed
- 15 min: Explain your VCB project as if in an interview
- 15 min: Answer 3 behavioral questions out loud
- Evaluate: Where did you stumble? Fix that tomorrow.

**Day 29: Final Revision**
- Re-implement from memory: debounce, throttle, Promise.all, EventEmitter
- Explain React reconciliation in 2 minutes
- Explain your system design for chat app in 5 minutes
- Review all 5 machine coding solutions — are they clean?

**Day 30: Decision Day**
- By now, you should have a response from your manager on compensation
- **If ₹14 LPA+:** Accept, continue prepping at relaxed pace (use 90-day roadmap)
- **If below ₹14 LPA or vague promises:** Start applying immediately. You're ready.

---

## What You'll Have After 30 Days

| Area | Readiness |
|------|-----------|
| Project storytelling | ✅ Can explain 4 projects like a senior architect |
| AI-Native | ✅ Have a deployed project + can talk about AI workflow |
| Machine coding | ✅ Built 5 components under time pressure |
| JS/React concepts | ✅ Can answer deep questions, implement utilities from scratch |
| System Design | ✅ Can design 3 systems (chat, builder, dashboard) — all from your experience |
| DSA | ⚠️ Basic — can handle easy + some medium (enough for most frontend roles) |
| Behavioral | ✅ 5 STAR stories ready |
| Resume/LinkedIn | ✅ Updated and optimized |

---

## What You CAN'T Do in 30 Days (and That's OK)

- ❌ Crack Google/Meta-level DSA rounds (need 60+ more days)
- ❌ Master all system design patterns (but your 3 are enough to start)
- ❌ Build a full portfolio of projects (but 1 AI-native project + your CometChat work is strong)

**For ₹25–35 LPA at product companies and startups, 30 days of focused prep + your 4 years of real ownership is MORE than enough.**

---

## Quick Reference: What to Implement from Memory

By Day 30, you should be able to write these without looking:

```javascript
// 1. debounce
function debounce(fn, delay) {
  let timer;
  return function(...args) {
    clearTimeout(timer);
    timer = setTimeout(() => fn.apply(this, args), delay);
  };
}

// 2. throttle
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

// 3. Promise.all
function promiseAll(promises) {
  return new Promise((resolve, reject) => {
    const results = [];
    let count = 0;
    promises.forEach((p, i) => {
      Promise.resolve(p).then(val => {
        results[i] = val;
        if (++count === promises.length) resolve(results);
      }).catch(reject);
    });
  });
}

// 4. EventEmitter
class EventEmitter {
  constructor() { this.events = {}; }
  on(event, fn) { (this.events[event] ||= []).push(fn); }
  off(event, fn) { this.events[event] = this.events[event]?.filter(f => f !== fn); }
  emit(event, ...args) { this.events[event]?.forEach(fn => fn(...args)); }
  once(event, fn) {
    const wrapper = (...args) => { fn(...args); this.off(event, wrapper); };
    this.on(event, wrapper);
  }
}

// 5. deepClone
function deepClone(obj, map = new WeakMap()) {
  if (obj === null || typeof obj !== 'object') return obj;
  if (map.has(obj)) return map.get(obj);
  if (obj instanceof Date) return new Date(obj);
  const clone = Array.isArray(obj) ? [] : {};
  map.set(obj, clone);
  for (const key in obj) {
    if (obj.hasOwnProperty(key)) clone[key] = deepClone(obj[key], map);
  }
  return clone;
}
```

---

## Resources (Only What You Need for 30 Days)

| Area | Resource |
|------|----------|
| JS concepts | [javascript.info](https://javascript.info) |
| JS implementations | [BigFrontEnd.dev](https://bigfrontend.dev) |
| React | [react.dev](https://react.dev) + [Overreacted](https://overreacted.io) |
| Machine coding | [GitHub: React Machine Coding](https://github.com/sanchit0496/reactjs-machine-coding-challenges) |
| System Design | [GreatFrontEnd](https://www.greatfrontend.com/system-design) |
| DSA (light) | [NeetCode 150](https://neetcode.io) — pick only the problems listed above |
| AI tools | [Cursor](https://cursor.sh) + Claude |
| Mock interviews | [Pramp](https://www.pramp.com) (free) |

---

## The Plan in One Sentence

**Week 1:** Negotiate internally + nail JS fundamentals
**Week 2:** Master React + start machine coding
**Week 3:** AI-native project + system design + more machine coding
**Week 4:** Behavioral + DSA minimum + resume + decision

If CometChat says yes → great, you got a raise AND you're sharper.
If CometChat says no → you're ready to interview and land 2–3x your current pay.

Either way, you win.
