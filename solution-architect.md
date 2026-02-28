## SA Practice System

---

## The Core Skill: Thinking in Tradeoffs

Everything below trains one muscle: when you see any system, feature, or technical decision, your brain should automatically ask:

1. What problem does this solve?
2. What are the alternatives?
3. What does each alternative cost (money, complexity, time, reliability)?
4. What breaks? When? How do we recover?
5. What happens at 10x scale? 100x?

This isn't something you learn from a book. It's a thinking pattern you build through repetition.

---

## Daily Practice: The Architecture Journal

Buy a cheap notebook or use a Notion page. Every day, spend 10-15 minutes on ONE of these exercises. Rotate through them.

### Exercise 1: Reverse-Engineer Something You Use

Pick any app or service you used today. Draw its architecture. You'll be wrong — that's fine.

**Example:** You used Gumroad to sell a template.

Ask yourself:

- How does payment processing work? (Stripe integration, webhook for fulfillment)
- Where is the file stored? (S3 or similar, signed URLs for download)
- How does the creator dashboard get sales data? (Event stream or polling?)
- What happens if Stripe's webhook fails? (Retry? Queue? The buyer doesn't get their file?)
- How would this handle 10,000 simultaneous purchases?

Draw boxes. Draw arrows. Label what each connection is (HTTP, async queue, database read). You don't need to be right — you need to practice the thinking.

**Do this for:** Notion, GitHub Actions, your bank's app, Uber, a food delivery service, your email provider. Anything.

### Exercise 2: "What Would Break?"

Look at something you've built (or are building). Pick one component. Imagine it fails completely.

- Your database goes down for 30 minutes. What happens to users? What data is lost?
- Your payment provider returns errors for 2 hours. Do users get charged but not served? Do they get served but not charged?
- Your CI/CD pipeline breaks. Can you still deploy manually? How?
- Your Docker registry is unreachable. Can you still spin up new instances?

Write down: what breaks, who's affected, how you'd detect it, how you'd recover.

### Exercise 3: "I'd Do It Differently"

Read a tech blog post, case study, or architecture article (ByteByteGo is perfect for this). After reading, write down:

- What tradeoffs did they make?
- What would I do differently for MY scale (solo founder, hundreds of users, not millions)?
- What's the simplest version of this architecture that still works?

The SA skill isn't knowing how Netflix does it. It's knowing what Netflix's approach costs and why you shouldn't copy it at your scale.

### Exercise 4: The "$5/month Challenge"

Design a system architecture for a given problem that runs on $5/month. This constraint forces you to think about what actually matters vs what's nice to have.

**Prompts:**

- A URL shortener with analytics
- A webhook relay service (receive webhooks, fan out to multiple destinations)
- A simple uptime monitoring tool
- A link-in-bio page builder with custom domains
- A scheduled email reminder service

Draw the architecture. Pick the services. Estimate the costs. Identify what breaks first under load.

### Exercise 5: The "CEO Asked Me" Scenario

Imagine a non-technical person asks you one of these questions. Write your answer in plain language — no jargon.

- "Why can't we just use one big database for everything?"
- "Why does our app sometimes show old data after an update?"
- "Can we just add more servers to make it faster?"
- "Why did our AWS bill double this month?"
- "What happens if our cloud provider goes down?"
- "Why can't we just rebuild this over the weekend?"
- "Should we use microservices?"

If you can't explain it simply, you don't understand the tradeoff well enough. This is the actual SA job — translating technical reality into business decisions.

---

## Weekly Practice: Architecture Design Sessions

Once a week, spend 45-60 minutes on a full system design exercise. Treat it like a real SA engagement.

### The Format

1. **Define the problem** (5 min) — What are we building? Who uses it? What are the constraints?
2. **Identify requirements** (5 min) — Functional (what it does) and non-functional (performance, reliability, cost, security)
3. **High-level design** (15 min) — Draw the boxes and arrows. Major components, data flow, communication patterns.
4. **Deep dive on one component** (15 min) — Pick the hardest or riskiest part. Design it in detail.
5. **Tradeoff analysis** (10 min) — What did you choose and why? What alternatives exist? What breaks?
6. **Write it up** (5 min) — One paragraph summary of the architecture and its key tradeoffs.

### Prompts (escalating complexity)

**Beginner (Weeks 1-4):**

- Design a personal blog with comments and email subscription
- Design a URL shortener (the classic system design question)
- Design a file sharing service (upload, share link, download)
- Design a simple analytics dashboard for a SaaS product

**Intermediate (Weeks 5-8):**

- Design a multi-tenant SaaS application with per-tenant billing
- Design a notification system (email, push, in-app) with user preferences
- Design a webhook delivery system with retry logic and dead letter queue
- Design a real-time chat feature for a product (not a chat app — a feature)

**Advanced (Weeks 9-12):**

- Design an event-driven architecture for an e-commerce order flow
- Design a system that processes user-uploaded files (images, PDFs) at scale
- Design a feature flag system that supports gradual rollouts
- Design your "startup studio" — the technical platform that lets you spin up new products in days

### How to Self-Evaluate

After each session, check:

- [ ] Can I explain every box in my diagram and why it exists?
- [ ] Do I know what happens when each component fails?
- [ ] Have I considered cost? Could a solo founder afford this?
- [ ] Is there a simpler version that works for v1?
- [ ] Have I separated what needs to be real-time vs what can be async?
- [ ] Have I thought about data: where it lives, how it flows, how it's backed up?

---

## Monthly Practice: Architecture Review of Your Own Products

At the end of each month, pull up the architecture of whatever you're building and do a formal review. This is what SAs do in real companies — it's called an Architecture Review Board (ARB) or Well-Architected Review.

### The Review Checklist

**Reliability:**

- What's my biggest single point of failure right now?
- If my database crashes, how fast can I recover? Have I tested this?
- Are my backups actually working? When did I last verify?

**Performance:**

- What's my slowest API endpoint? Why?
- Am I caching what I should be caching?
- Are there N+1 query problems hiding in my code?

**Security:**

- Are secrets in environment variables, not in code?
- Am I using HTTPS everywhere?
- When did I last update dependencies?
- Could someone access data they shouldn't through my API?

**Cost:**

- What's my AWS/hosting bill this month?
- What's the most expensive line item? Is it necessary?
- What would my bill be at 10x users?

**Operability:**

- Can I deploy a fix in under 10 minutes?
- Do I have monitoring and alerting?
- If I got hit by a bus, could someone else figure out how this system works from the documentation and infrastructure code?

Write down findings. Fix the critical ones. Accept the rest as known risks.

---

## The Conversation Practice

An SA doesn't just think — they communicate. Practice these conversations:

### With Claude (or any AI)

Use me as your architecture sparring partner. Bring me real problems:

- "I'm designing X. Here's my architecture [diagram/description]. Poke holes in it."
- "I need to choose between A and B for this component. Here are my constraints. What would you recommend and why?"
- "This system needs to handle X users doing Y action Z times per day. Walk me through the capacity planning."
- "Here's my AWS bill. What am I overpaying for?"

Don't ask me to design it FOR you. Design it yourself, then ask me to challenge it. That's how the thinking develops.

### With Yourself (Rubber Duck Architecture)

Before implementing anything, explain the architecture out loud (or in writing) as if you're presenting to a CTO. If you can't articulate:

- Why each component exists
- How data flows through the system
- What happens during failure
- Why you chose X over Y

...then you don't understand the architecture well enough to build it.

---

## The Reading Layer

You already have the materials. Here's how to read them like an SA, not a student:

### DDIA: Read for Tradeoffs, Not Facts

Don't memorize B-tree page split mechanics. Instead, after each section, write:

- What problem does this solve?
- What's the tradeoff compared to alternatives?
- When would I choose this for MY products?

### ByteByteGo: Read for Vocabulary

These articles give you the words for concepts you'll encounter. After each one:

- Could I explain this to a non-technical founder?
- Have I seen this pattern in systems I use?
- Where would I apply this in my current project?

### AWS Course: Read for Options

Don't memorize service limits. Instead, build a mental catalog:

- "When I need X, the options are A, B, C, and the tradeoffs are..."
- "For my scale (solo founder), the right default is usually..."

---

## Progress Markers

You'll know you're becoming an SA when:

**Month 1-2:**

- You start noticing architecture decisions in every app you use
- You catch yourself asking "what happens when this fails?" automatically
- You can draw your own product's architecture from memory

**Month 3-4:**

- You design before you build, every time
- You can explain tradeoffs between 2-3 alternatives for any technical decision
- When AI generates code, you evaluate it architecturally, not just functionally

**Month 5-6:**

- You think about systems in terms of data flow, not code flow
- You naturally consider cost, scale, and failure modes in every design
- You can sketch a reasonable architecture for any SaaS product in 15 minutes

**Month 7-9:**

- Non-obvious tradeoffs become visible (consistency vs availability in YOUR specific case)
- You start having opinions on architecture patterns based on real experience
- You can review someone else's architecture and identify risks they missed

**Month 10-12:**

- Architecture thinking is automatic — you don't force it anymore
- You can design a complete system, hand the spec to AI, and trust the output
- You can walk into a consulting engagement and add value immediately
- When someone says "should we use X?", your answer starts with "it depends on..." followed by the right questions

---

## Start Today

Not tomorrow. Today. Open your notebook and do Exercise 1: reverse-engineer something you used today. Spend 15 minutes. Draw ugly boxes and arrows. Get things wrong.

That's the first rep. You need hundreds more. But the first one is today.
