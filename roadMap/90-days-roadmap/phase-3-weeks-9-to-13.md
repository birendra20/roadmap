# Phase 3: DSA (Light) + Behavioral + Mock Interviews + Apply (Weeks 9–13)

## Priority Order This Phase
1. 🎯 Mock Interviews & Application
2. 💻 DSA — Only What's Needed (light prep)
3. 🗣️ Behavioral / Culture Fit / Hiring Manager Round
4. 🤖 AI-Native: Finalize portfolio project
5. 📝 Resume & LinkedIn Optimization

## Daily Schedule (3.5–4 hrs)

| Time Block | Activity | Duration |
|-----------|----------|----------|
| Morning (before work) | DSA practice (focused patterns) | 1.5 hrs |
| Lunch break | Behavioral prep / company research | 30 min |
| Evening (after work) | Mock interviews OR applications | 1.5–2 hrs |

---

## Track 1: DSA — Light but Focused (Weeks 9–11)

### Why Light DSA?

Your colleague's feedback confirms: only 2/10 companies ask DSA for frontend roles. But those 2 might be the highest-paying ones (Razorpay, Flipkart, Google, etc.). So we prep enough to not get eliminated, without spending 60% of time on it.

### Strategy: Focus on 6 Patterns That Cover 80% of Frontend DSA Questions

Frontend DSA rounds are typically easier than backend — mostly Easy-Medium LeetCode. Focus on patterns, not grinding 300 problems.

### Pattern 1: Arrays + Two Pointers (Week 9, Day 1–2)

**Concept:** Use two pointers to avoid nested loops (O(n) instead of O(n²))

**Must-solve problems:**
| # | Problem | Difficulty | Key Insight |
|---|---------|-----------|-------------|
| 1 | Two Sum (#1) | Easy | HashMap for O(n) lookup |
| 15 | 3Sum | Medium | Sort + two pointers |
| 11 | Container With Most Water | Medium | Shrink from wider side |
| 121 | Best Time to Buy Stock | Easy | Track min price, max profit |
| 53 | Maximum Subarray (Kadane's) | Medium | Reset running sum when negative |
| 56 | Merge Intervals | Medium | Sort by start, merge overlapping |
| 238 | Product of Array Except Self | Medium | Left pass × right pass |

**How to approach:**
1. Read problem → identify if two pointers or hashmap helps
2. Think about: Can sorting help? Can I use extra space for O(n)?
3. Code solution → test with edge cases (empty array, single element, all same)

### Pattern 2: Sliding Window (Week 9, Day 3)

**Concept:** Maintain a window of elements, expand/shrink based on condition

**Must-solve problems:**
| # | Problem | Difficulty | Key Insight |
|---|---------|-----------|-------------|
| 3 | Longest Substring Without Repeating | Medium | Expand right, shrink left when duplicate |
| 209 | Minimum Size Subarray Sum | Medium | Shrink window when sum >= target |
| 438 | Find All Anagrams in a String | Medium | Fixed window + frequency map |
| 76 | Minimum Window Substring | Hard | Expand to include all chars, shrink to minimize |

**Template:**
```javascript
function slidingWindow(s) {
  let left = 0;
  let result = 0;
  const window = {}; // or Set, or count
  
  for (let right = 0; right < s.length; right++) {
    // Expand: add s[right] to window
    
    // Shrink: while window is invalid
    while (/* condition */) {
      // Remove s[left] from window
      left++;
    }
    
    // Update result
    result = Math.max(result, right - left + 1);
  }
  return result;
}
```

### Pattern 3: Hash Maps & Frequency (Week 9, Day 4)

**Must-solve problems:**
| # | Problem | Difficulty | Key Insight |
|---|---------|-----------|-------------|
| 1 | Two Sum | Easy | Store complement in map |
| 347 | Top K Frequent Elements | Medium | Frequency map + bucket sort |
| 49 | Group Anagrams | Medium | Sorted string as key |
| 128 | Longest Consecutive Sequence | Medium | Set for O(1) lookup, find sequence starts |
| 560 | Subarray Sum Equals K | Medium | Prefix sum + hashmap |

### Pattern 4: Stacks & Queues (Week 9, Day 5)

**Must-solve problems:**
| # | Problem | Difficulty | Key Insight |
|---|---------|-----------|-------------|
| 20 | Valid Parentheses | Easy | Stack for matching brackets |
| 155 | Min Stack | Medium | Auxiliary stack for minimums |
| 739 | Daily Temperatures | Medium | Monotonic decreasing stack |
| 232 | Implement Queue using Stacks | Easy | Two stacks (push stack + pop stack) |
| 150 | Evaluate Reverse Polish Notation | Medium | Stack for operands |

### Pattern 5: Trees & BFS/DFS (Week 10, Day 1–2)

**Must-solve problems:**
| # | Problem | Difficulty | Key Insight |
|---|---------|-----------|-------------|
| 104 | Maximum Depth of Binary Tree | Easy | Recursion: 1 + max(left, right) |
| 226 | Invert Binary Tree | Easy | Swap left and right recursively |
| 102 | Level Order Traversal | Medium | BFS with queue |
| 98 | Validate BST | Medium | Pass min/max bounds down |
| 236 | LCA of Binary Tree | Medium | If found in both subtrees, current is LCA |
| 200 | Number of Islands | Medium | DFS/BFS to mark visited |

**Tree traversal template:**
```javascript
// DFS (recursive)
function dfs(node) {
  if (!node) return;
  // preorder: process here
  dfs(node.left);
  // inorder: process here
  dfs(node.right);
  // postorder: process here
}

// BFS (iterative)
function bfs(root) {
  const queue = [root];
  while (queue.length) {
    const size = queue.length;
    for (let i = 0; i < size; i++) {
      const node = queue.shift();
      // process node
      if (node.left) queue.push(node.left);
      if (node.right) queue.push(node.right);
    }
  }
}
```

### Pattern 6: Dynamic Programming — Only Basics (Week 10, Day 3–4)

**Must-solve problems (only these — don't go deeper):**
| # | Problem | Difficulty | Key Insight |
|---|---------|-----------|-------------|
| 70 | Climbing Stairs | Easy | dp[i] = dp[i-1] + dp[i-2] |
| 198 | House Robber | Medium | dp[i] = max(dp[i-1], dp[i-2] + nums[i]) |
| 322 | Coin Change | Medium | dp[amount] = min coins to make amount |
| 62 | Unique Paths | Medium | dp[i][j] = dp[i-1][j] + dp[i][j-1] |
| 300 | Longest Increasing Subsequence | Medium | dp[i] = longest ending at i |

**DP approach:**
1. Define state: What does dp[i] represent?
2. Find recurrence: How does dp[i] relate to previous states?
3. Base case: What's dp[0] or dp[1]?
4. Build bottom-up (iterative) or top-down (recursive + memo)

### Week 10, Day 5–6: Mixed Practice

- Do 2 random medium problems per day from the above patterns
- Time yourself: 25 min per problem max
- If stuck after 10 min, look at hint. If stuck after 20 min, look at solution and understand it.
- Redo problems you couldn't solve 2 days later

### Week 11: Timed Practice (Simulate Real Interviews)

| Day | Activity | Time |
|-----|----------|------|
| 1 | 2 medium problems, 45 min total | Timed |
| 2 | 2 medium problems, 45 min total | Timed |
| 3 | 1 medium + 1 easy, 35 min total | Timed |
| 4 | 2 medium problems, 45 min total | Timed |
| 5 | Revision: Redo all problems you failed | Untimed |
| 6 | Rest | — |

### DSA Tips for Frontend Interviews

- **Use JavaScript** — interviewers expect it for frontend roles
- **Know JS-specific gotchas:** `===` vs `==`, array methods (map, filter, reduce), Set/Map
- **Communicate while coding** — explain your approach before writing
- **Start with brute force** — then optimize. Don't jump to optimal.
- **Test with examples** — walk through your code with the given example
- **Edge cases to always check:** empty input, single element, all same values, negative numbers

---

## Track 2: Behavioral / Culture Fit / Hiring Manager Round (Weeks 9–13)

### Why This Matters More Than You Think

At ₹25+ LPA roles, behavioral rounds are **elimination rounds**, not formalities. Companies want to know:
- Can you own things end-to-end?
- Can you communicate clearly?
- Do you handle ambiguity well?
- Are you a multiplier for the team?

### STAR Method — Your Stories

Prepare 8 stories. Each should be 2–3 minutes when told aloud.

**Story 1: Ownership / Impact**
- **Situation:** CometChat needed a way for developers to integrate chat without writing code
- **Task:** I was tasked with building the Visual Chat Builder from scratch
- **Action:** I architected the entire system — component registry, config-to-preview pipeline, code generation. Made key decisions on state management, real-time preview rendering, and extensibility.
- **Result:** Reduced integration time by ~90%. Developers who previously took days to integrate can now do it in minutes. Powers the no-code deployment capability of CometChat.

**Story 2: Technical Challenge**
- **Situation:** Our frontend build system was outdated (react-app-rewired, Node 14), causing slow builds and blocking upgrades
- **Task:** Modernize the infrastructure without breaking production
- **Action:** Led migration from react-app-rewired to CRACO, upgraded Node.js v14 → v20. Had to handle breaking changes in dependencies, update CI/CD pipelines, and ensure zero downtime.
- **Result:** Faster builds, access to modern tooling, unblocked future upgrades. Team productivity improved.

**Story 3: Shipping Under Pressure**
- **Situation:** [Think of a time you had a tight deadline]
- **Task:** [What needed to be delivered]
- **Action:** [How you prioritized, what trade-offs you made]
- **Result:** [Shipped on time, what you learned]

**Story 4: Collaboration / Cross-team**
- **Situation:** Building the Developer Dashboard required close coordination with product, design, and backend teams
- **Task:** Deliver features that satisfied product requirements, matched design specs, and worked with backend APIs
- **Action:** Set up regular syncs, created shared documentation, proposed API contracts early, gave feedback on designs for feasibility
- **Result:** Smooth delivery, fewer back-and-forth cycles, better product quality

**Story 5: Failure / Learning**
- **Situation:** [Think of something that went wrong — a bug in production, a wrong architecture decision, a missed deadline]
- **Task:** [What was expected]
- **Action:** [What went wrong, how you identified it, how you fixed it]
- **Result:** [What you learned, what you changed to prevent it]

**Story 6: Mentoring / Leadership**
- **Situation:** As the primary frontend owner, junior developers needed guidance on the codebase
- **Task:** Help them become productive without bottlenecking on me
- **Action:** Created documentation, established coding patterns, did code reviews with explanations, pair-programmed on complex features
- **Result:** Team became self-sufficient on routine tasks, code quality improved

**Story 7: Innovation / Initiative**
- **Situation:** AI agents were becoming a key product direction for CometChat
- **Task:** No one had figured out how to deploy AI agents via the existing widget system
- **Action:** I extended the VCB to support AI Agent chat deployments — designed configurable auth flows (guest, UID, authToken), CDN-based integration
- **Result:** New capability launched, documented, live demo available. Opened a new product surface.

**Story 8: AI-Native / Modern Engineering**
- **Situation:** [Prepare a story about using AI tools to ship faster]
- **Task:** [Feature or project]
- **Action:** [How you used Cursor/Claude/Copilot, what you still owned (architecture, review, testing)]
- **Result:** [Shipped X% faster, maintained quality]

### Common Behavioral Questions & Which Story to Use

| Question | Use Story # |
|----------|-------------|
| "Tell me about a project you're proud of" | 1 or 7 |
| "Tell me about a technical challenge" | 2 |
| "How do you handle tight deadlines?" | 3 |
| "How do you work with other teams?" | 4 |
| "Tell me about a failure" | 5 |
| "How do you help others grow?" | 6 |
| "Tell me about a time you took initiative" | 7 |
| "How do you use AI in your workflow?" | 8 |
| "Why are you looking to leave?" | See below |
| "What's your expected compensation?" | See below |

### Tricky Questions — Prepared Answers

**"Why are you looking to leave CometChat?"**
> "I've had an incredible growth journey at CometChat — from Trainee to Senior, owning core products. I'm grateful for that. But after 4 years, I'm looking for new challenges at a larger scale, and I want to work on problems that push me further technically. I'm also looking for compensation that reflects my current market value and impact."

**Never say:** "I'm underpaid" or "My colleagues earn more" — it sounds bitter.

**"What's your expected compensation?"**
> "Based on my experience, the scope of my work, and current market data, I'm targeting ₹28–35 LPA. I'm flexible depending on the overall package, role scope, and growth opportunity."

**Tips:**
- Always give a range, not a single number
- Anchor high — they'll negotiate down
- If they push for current salary: "I'd prefer to focus on the value I bring to this role rather than my current compensation, which I believe is below market."

**"Where do you see yourself in 3–5 years?"**
> "I want to be leading frontend architecture at a product company — making decisions that impact millions of users. I'm also deeply interested in the AI-native engineering space and want to be at the forefront of how AI changes software development."

### Hiring Manager Round — What They're Really Asking

| They ask | They mean |
|----------|-----------|
| "Walk me through your career" | Can you tell a coherent story? Do you have growth trajectory? |
| "What interests you about this role?" | Did you research us? Are you genuinely interested? |
| "How do you prioritize?" | Can you handle ambiguity and make trade-offs? |
| "What's your management style preference?" | Will you fit with my style? |
| "Do you have questions for me?" | Are you thoughtful? Do you care about the team/product? |

### Questions YOU Should Ask (Always have 3–4 ready)

1. "What does the frontend architecture look like today? What are the biggest technical challenges?"
2. "How does the team make technical decisions? Is there a tech lead or is it collaborative?"
3. "What does success look like in this role in the first 6 months?"
4. "How is the team using AI tools in their development workflow?"
5. "What's the team's approach to technical debt vs feature delivery?"

---

## Track 3: Mock Interviews & Application (Weeks 11–13)

### Week 11: Start Applying

**Resume Optimization:**
- Lead with impact numbers (90% reduction, 360+ downloads, 10K+ downloads)
- Add "AI-Native" keywords — companies are actively searching for this
- Tailor resume slightly for each tier of company
- Keep to 1 page (you have 4 years, not 15)

**Where to Apply:**

| Channel | Action |
|---------|--------|
| LinkedIn | Set "Open to Work" (recruiters only). Update headline to "Senior Frontend Engineer · React · TypeScript · AI-Native" |
| Company career pages | Apply directly to 15–20 target companies |
| Referrals | Message connections at target companies. Even weak connections work. |
| Recruiters | Respond to LinkedIn messages. Be clear: "Looking for ₹25 LPA+ frontend roles" |
| Remote platforms | Create profiles on Toptal, Arc.dev, Turing |
| AngelList/Wellfound | Startup roles with equity |

**Application tracker (create a spreadsheet):**
| Company | Role | Applied Date | Status | Next Step | Notes |
|---------|------|-------------|--------|-----------|-------|
| Razorpay | Senior FE | May 10 | Applied | — | Via referral |
| ... | ... | ... | ... | ... | ... |

### Week 12: Mock Interviews

**Do at least 4–6 mock interviews:**

| Day | Type | Platform |
|-----|------|----------|
| 1 | DSA mock (2 problems, 45 min) | Pramp (free) or interviewing.io |
| 2 | Machine coding mock (1 problem, 90 min) | Peer practice or Pramp |
| 3 | System design mock (1 problem, 45 min) | Peer or paid (Exponent) |
| 4 | Behavioral mock | Record yourself, or ask a friend |
| 5 | Full loop simulation (DSA + System Design) | Self-timed |
| 6 | Review feedback, identify weak areas | — |

**After each mock:**
- What went well?
- Where did I stumble?
- What would I do differently?
- Practice that specific weakness tomorrow

### Week 13: Interview Sprint

By now you should have:
- 5–10 applications in pipeline
- 2–3 companies in active interview process
- Confidence from mock interviews

**Daily routine during active interviews:**
| Time | Activity |
|------|----------|
| Morning | 1 hr DSA warm-up (2 easy/medium problems) |
| Before interview | 30 min: Review company, role, your stories |
| After interview | Write down what was asked, how you answered, what to improve |
| Evening | Prep for next day's interview |

**Batch your interviews:**
- Schedule all final rounds within 2–3 weeks
- This lets you compare offers and negotiate with leverage
- "I have another offer at ₹X" is the strongest negotiation tool

---

## Track 4: AI-Native Portfolio — Finalize (Week 9–10)

### Complete your AI-native project from Phase 1

By Week 10, you should have:
- [ ] Working deployed project (Vercel/Netlify)
- [ ] Clean README explaining:
  - What it does
  - Your AI-native workflow (how you used AI tools)
  - Architecture decisions YOU made
  - What AI generated vs what you designed
- [ ] 2-minute demo video (Loom)
- [ ] GitHub repo with clean commit history

### How to talk about it in interviews:

> "I built [project name] using an AI-native workflow. I designed the architecture, defined component boundaries, and made all trade-off decisions. The implementation was generated using Cursor/Claude, and I reviewed every line for performance, security, and correctness. I shipped it in [X days] — which would have taken [3X days] manually. This is how I believe modern engineering works: you own the thinking, AI handles the typing."

This directly addresses what companies like CometChat (and many others) are looking for in 2026.

---

## Track 5: Resume & LinkedIn (Week 11)

### Resume — Key Changes

**Current headline:** Senior Software Engineer, CometChat
**New headline:** Senior Frontend Engineer | React · TypeScript · AI-Native | Building Scalable SaaS Products

**Key additions:**
1. Add "AI-Native Development" as a skill
2. Add your portfolio project
3. Quantify everything:
   - "Reduced integration time by 90%"
   - "360+ weekly npm downloads"
   - "10K+ weekly npm downloads"
   - "2B+ messages processed through platform"
4. Add keywords companies search for: "React", "TypeScript", "System Design", "AI-Native", "Low-code", "SDK", "Performance Optimization"

### LinkedIn Optimization

1. **Headline:** "Senior Frontend Engineer | React · TypeScript · AI-Native | Building products used by 10K+ developers"
2. **About section:** 3–4 sentences about what you do and what you're looking for
3. **Featured:** Pin your portfolio project, npm package, any blog posts
4. **Open to Work:** Enable (visible to recruiters only)
5. **Skills:** Add and get endorsements for: React.js, TypeScript, JavaScript, System Design, Frontend Architecture

---

## Final Checklist — Ready to Interview?

### Technical
- [ ] Can solve 2 medium LeetCode problems in 45 min
- [ ] Can build a functional React component in 60 min under pressure
- [ ] Can design a frontend system in 45 min (chat app, dashboard, builder)
- [ ] Can explain React internals (fiber, reconciliation, hooks)
- [ ] Can implement: debounce, throttle, Promise, EventEmitter from memory
- [ ] Have a deployed AI-native portfolio project

### Behavioral
- [ ] Have 6+ STAR stories prepared and practiced
- [ ] Can explain "why leaving" without negativity
- [ ] Have salary expectation ready (₹28–35 LPA)
- [ ] Have 3–4 questions to ask interviewers

### Logistics
- [ ] Resume updated and tailored
- [ ] LinkedIn optimized
- [ ] Applied to 15+ companies
- [ ] Have 2–3 active interview pipelines
- [ ] Mock interviews done (4+)

---

## Salary Negotiation — When You Get Offers

### Rules:
1. **Never accept the first offer** — always negotiate
2. **Have multiple offers** — this is your strongest leverage
3. **Negotiate on total comp** — base + bonus + stock + benefits
4. **Use competing offers:** "I have an offer at ₹X from [Company]. Can you match or improve?"
5. **Be specific:** "I was hoping for ₹32 LPA. Can we get there?" (not "can you do better?")

### Script when you get an offer:

> "Thank you for the offer — I'm excited about the role and the team. I'd like to take 2–3 days to review the full package. Could you send me the detailed breakdown?"

Then:
- Compare with other offers
- Research if the number is fair for that company
- Come back with a specific counter: "Based on my experience and the market, I was targeting ₹32 LPA. The role scope and my ownership experience justify this. Can we close at ₹30?"

### What's negotiable:
- Base salary
- Joining bonus (one-time, easier for companies to give)
- Stock/ESOPs
- Title (Senior → Staff can mean more later)
- Remote work flexibility
- Learning budget
- Notice period buyout

---

## Timeline Summary

| Week | Focus | Milestone |
|------|-------|-----------|
| 1–2 | Project storytelling + AI tools + JS basics | Can explain projects like a senior |
| 3–4 | AI portfolio project + JS advanced | Portfolio project started, JS polyfills mastered |
| 5–6 | React internals + System Design | Can design systems, understand React deeply |
| 7–8 | Machine coding + Testing | Can build components under time pressure |
| 9–10 | DSA patterns + Portfolio finalize | Can solve mediums, project deployed |
| 11 | Resume + Apply + Behavioral prep | Applications sent, stories ready |
| 12 | Mock interviews | Feedback incorporated, confidence built |
| 13+ | Real interviews + Negotiate | Offers in hand, negotiate for ₹25–35 LPA |

---

## Resources Summary

### DSA (Light)
- [NeetCode 150](https://neetcode.io) — Curated, pattern-based
- [Blind 75](https://leetcode.com/discuss/general-discussion/460599/blind-75-leetcode-questions) — Classic list
- [GreatFrontEnd DSA](https://www.greatfrontend.com/questions/javascript-dsa-interview-questions) — JS-specific

### Behavioral
- [STAR Method Guide](https://www.themuse.com/advice/star-interview-method)
- Practice with a friend or record yourself

### Mock Interviews
- [Pramp](https://www.pramp.com) — Free peer mocks
- [interviewing.io](https://interviewing.io) — Anonymous, with real engineers
- [Exponent](https://www.tryexponent.com) — System design focused

### Job Platforms
- [LinkedIn Jobs](https://www.linkedin.com/jobs/)
- [Wellfound (AngelList)](https://wellfound.com)
- [Toptal](https://www.toptal.com)
- [Arc.dev](https://arc.dev)
- [Turing](https://www.turing.com)
- [We Work Remotely](https://weworkremotely.com)
- [RemoteFront](https://remotefront.com)

### Salary Research
- [Levels.fyi](https://www.levels.fyi) — Best for comparing offers
- [6figr.com](https://6figr.com) — India-specific
- [Glassdoor](https://www.glassdoor.co.in) — Company reviews + salary

---

## You've Got This 💪

Remember:
- Your experience is genuinely strong — you've built real products used by real developers
- The gap between ₹8 LPA and ₹30 LPA is not a skills gap — it's a market awareness gap
- One good switch fixes 4 years of underpayment
- Companies are desperate for engineers who can own products AND use AI tools effectively
- You're not starting from zero — you're starting from a position of strength

Good luck, Birendra. Go get what you deserve.
