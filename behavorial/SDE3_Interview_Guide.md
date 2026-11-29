# SDE 3 / Senior Software Engineer Interview Guide
### Questions & Model Answers: Coding, System Design, LLD, CS Fundamentals, Behavioral, Leadership & Team Management

---

## How to Use This Guide

**What SDE 3 interviews test.** An SDE 3 (Senior / L5–L6 depending on the company) is evaluated less on "can you code" and more on:
1. **Technical depth & design:** Can you design and own large systems end to end?
2. **Scope & ownership:** Do you lead projects across teams and handle ambiguity?
3. **Multiplying others:** Do you mentor, raise the bar, and make the team better?
4. **Judgment:** Trade-offs, risk, operational excellence, business impact.

**Typical loop:** 1–2 coding (DSA) rounds · 1–2 High-Level Design (HLD) · 1 Low-Level Design (LLD) / machine coding · 1–2 behavioral / leadership / hiring-manager rounds · (sometimes) a bar raiser or project deep-dive.

**Answer versions.** Behavioral, leadership and team-management questions have **multiple answer versions**. Pick the one closest to your experience and fill in the `[placeholders]` with your real systems, numbers and names.

| Tag | Profile | Use it if you… |
|---|---|---|
| ⚙️ **A: Backend / Distributed Systems** | Services, APIs, scale, microservices, payments, data pipelines | Build backend systems at scale |
| 🖥️ **B: Full-Stack / Product Engineering** | Customer-facing features, web/mobile + backend | Work closely with PM/design on product features |
| ☁️ **C: Platform / Infra / DevOps / SRE** | CI/CD, Kubernetes, cloud, observability, developer tooling | Build internal platforms or own reliability |
| 🤖 **D: Data / ML / AI Engineering** | Data pipelines, ML systems, LLM features | Build data-heavy or ML/AI systems |
| 🏢 **E: Services / Startup / Small Team** | Consulting, product startups, small teams with wide scope | Wore many hats; client-facing or 0→1 work |

> **Golden rule:** At senior level, *every* answer should show **scope** (how big), **ownership** (what *you* did), **trade-offs** (why that way), and **impact** (measured results), plus **how you made others better**.

---

## Table of Contents

**Part I: Behavioral, Leadership & Team Management**
1. [Introduction & Career Narrative](#1-introduction--career-narrative)
2. [Ownership, Impact & Delivery](#2-ownership-impact--delivery)
3. [Technical Leadership & Decision-Making](#3-technical-leadership--decision-making)
4. [Conflict, Disagreement & Influence](#4-conflict-disagreement--influence)
5. [Mentoring & Team Management](#5-mentoring--team-management)
6. [Failure, Mistakes, Incidents & Learning](#6-failure-mistakes-incidents--learning)
7. [Ambiguity, Prioritization & Customer Focus](#7-ambiguity-prioritization--customer-focus)
8. [Project Deep-Dive Round](#8-project-deep-dive-round)
9. [Amazon Leadership Principles Mapping](#9-amazon-leadership-principles-mapping)

**Part II: Technical**
10. [Coding / DSA: Patterns & Must-Know Problems](#10-coding--dsa-patterns--must-know-problems)
11. [Core CS Fundamentals](#11-core-cs-fundamentals)
12. [OOP, SOLID & Design Patterns](#12-oop-solid--design-patterns)
13. [Low-Level Design (LLD) / Machine Coding](#13-low-level-design-lld--machine-coding)
14. [System Design (HLD) Fundamentals](#14-system-design-hld-fundamentals)
15. [System Design: Full Walkthroughs](#15-system-design-full-walkthroughs)
16. [Databases & Storage](#16-databases--storage)
17. [Distributed Systems Deep-Dive](#17-distributed-systems-deep-dive)
18. [Concurrency & Multithreading](#18-concurrency--multithreading)
19. [Language-Specific: Java / Python / Go / JS](#19-language-specific-java--python--go--js)
20. [Microservices, APIs & Cloud-Native](#20-microservices-apis--cloud-native)
21. [Reliability, Observability & Operations](#21-reliability-observability--operations)
22. [Security](#22-security)
23. [Testing, Code Quality & Engineering Practices](#23-testing-code-quality--engineering-practices)
24. [AI/LLM Systems for Engineers](#24-aillm-systems-for-engineers)

**Part III: Wrap-Up**
25. [Questions to Ask the Interviewer](#25-questions-to-ask-the-interviewer)
26. [Story Bank Template](#26-story-bank-template)
27. [Final Prep Checklist & 4-Week Plan](#27-final-prep-checklist--4-week-plan)

---

# PART I: BEHAVIORAL, LEADERSHIP & TEAM MANAGEMENT

> **Format: STAR + L**: **S**ituation (brief) → **T**ask (your responsibility) → **A**ction (60% of the answer: *"I"*, not *"we"*) → **R**esult (numbers) → **L**earning (what you'd do differently / now do always).
> Senior signal: mention **trade-offs you considered**, **people you aligned**, and **mechanisms you created** so the problem doesn't recur.

---

## 1. Introduction & Career Narrative

### Q1.1 Tell me about yourself.

**Structure (90–120 seconds):** Current role & scope → technical highlights → 1–2 headline impacts → leadership/mentoring → why this role.

**⚙️ A: Backend / Distributed Systems**
> "I'm a senior backend engineer at [Company] with [X] years of experience, currently owning [the order management / payments / search] platform, which handles [N] requests per second and [$X / N transactions] per day. I work mostly in [Java/Spring, Go, Kafka, Postgres, AWS]. My biggest recent project was [re-architecting our monolithic order service into event-driven microservices], which cut p99 latency from [1.2s to 250ms] and let [4] teams deploy independently. Beyond my own code, I lead design reviews for my org, mentor [3] engineers, and run our on-call improvement program, which reduced pages by [60%]. I'm looking for an SDE 3 role where I can own larger, cross-team systems, which is why this position stands out."

**🖥️ B: Full-Stack / Product Engineering**
> "I'm a full-stack engineer with [X] years of experience, most recently at [Company] leading development of [the checkout / onboarding / collaboration] experience used by [N million] users. I work across [React/TypeScript and Node/Java backends]. I enjoy the space between product and engineering: I partner with PM and design to shape requirements, then lead the technical execution. My headline result was [rebuilding the checkout flow, which improved conversion by 9% and cut page load time 45%]. I also mentor junior engineers and own our frontend architecture standards."

**☁️ C: Platform / Infra / SRE**
> "I'm a platform engineer with [X] years of experience building the infrastructure other engineers ship on. At [Company] I lead [our Kubernetes platform / CI/CD system / observability stack] serving [N] services and [M] engineers. My key project was [migrating 200 services to Kubernetes with zero customer-facing downtime], which cut infrastructure cost by [30%] and deployment time from [hours to minutes]. I care about developer experience and reliability, and I've driven our SLO and incident-review practices across [the org]."

**🤖 D: Data / ML / AI**
> "I'm a senior engineer focused on data and ML systems. At [Company] I own [the real-time feature pipeline / recommendation serving / LLM platform], processing [N TB/day] or serving [N] predictions per second. I recently led [building a RAG-based assistant / migrating batch pipelines to streaming], which [impact]. I bridge data science and production engineering, turning models into reliable, low-latency, cost-efficient services."

**🏢 E: Services / Startup**
> "I have [X] years of experience across [a services firm and a startup], where I've often been the technical lead on small teams with wide scope. At [Startup] I was one of the first [5] engineers and built [the core platform] from scratch to [N customers]. I've owned everything from architecture and cloud setup to hiring and client communication. That breadth taught me to make pragmatic trade-offs fast. Now I want to go deeper on scale and engineering rigor in a larger organization."

---

### Q1.2 Why are you looking for a change? / Why this company?

**Version 1: Growth in scope**
> "I've grown a lot at [Company], but my scope has plateaued. I want bigger, more ambiguous problems at larger scale. [Company]'s work on [specific system/product] is exactly that."

**Version 2: Mission/domain**
> "I'm excited about [domain, e.g., fintech/AI/developer tools]. I've followed [specific product/blog post/open-source project] and I'd like to apply my experience with [X] there."

**Version 3: Engineering culture**
> "I'm looking for a strong engineering culture: high bar, design reviews, ownership of operations. From [engineering blog / people I know], [Company] values exactly that."

> ❌ Never criticize your current employer. Frame everything as moving *toward* something.

---

### Q1.3 What does being an SDE 3 / senior engineer mean to you?

> "Three things. **First, ownership of outcomes, not tickets:** I own a system or problem end to end, including design, delivery, operations and the business result. **Second, technical judgment:** choosing the simplest design that meets today's needs and leaves room for tomorrow, and knowing which decisions are one-way doors. **Third, multiplying the team:** mentoring, raising code and design quality, writing docs, improving processes. A senior engineer makes the people around them better, not just their own output."

---

### Q1.4 Where do you see yourself in 3–5 years?

**Version 1 (IC track):** "On the Staff/Principal path: owning architecture across multiple teams and setting technical direction for an org."
**Version 2 (Management-curious):** "I enjoy both technical leadership and growing people. In 3–5 years I see myself as either a Staff engineer or an Engineering Manager. I'd like to explore both through tech-lead work here."
**Version 3 (Domain expert):** "A recognized expert in [distributed systems / ML infra / payments], the person teams come to for the hardest problems in that area."

---

## 2. Ownership, Impact & Delivery

### Q2.1 Tell me about the most complex / impactful project you've led.

**⚙️ A: Backend (Monolith → Microservices)**
> **S:** Our order monolith (~400K LOC) had 45-minute deploys, frequent cross-team merge conflicts, and p99 latency of 1.2s during sales peaks.
> **T:** As tech lead, I owned the decomposition plan and the delivery of the first three services.
> **A:** I wrote the design doc using domain-driven design to define boundaries (Orders, Inventory, Pricing). I chose the strangler-fig pattern: put an API gateway in front and route endpoints one by one, instead of a big-bang rewrite. For data, I used the outbox pattern + Kafka to publish domain events, avoiding dual writes. I set up contract tests between services, and shadow traffic to compare old and new responses before cutover. I split the work across 6 engineers, ran weekly design syncs, and took the hardest piece myself (the inventory reservation consistency logic, using sagas with compensations).
> **R:** Migrated 3 domains in 5 months with zero customer-facing incidents. p99 dropped to 250ms, deploy time to 8 minutes, and deploy frequency rose from weekly to ~20/day.
> **L:** Investing early in observability (distributed tracing) was the best decision. It made every cutover verifiable.

**🖥️ B: Full-Stack (Checkout rebuild)**
> **S:** The checkout page had a 68% abandonment rate and a 5.2s load time on mobile; the code was a 6-year-old jQuery + server-rendered app.
> **T:** Lead the rebuild without freezing feature development.
> **A:** I proposed an incremental migration to React with server-side rendering, built a shared component library, introduced a BFF (backend-for-frontend) layer to collapse 9 API calls into 2, and set performance budgets in CI (Lighthouse checks). I ran A/B tests for each step with the PM.
> **R:** Load time fell to 1.9s, abandonment dropped 9 points, and conversion rose 9% (≈$[X]M annual revenue).

**☁️ C: Platform (Kubernetes migration)**
> **S:** 200 services ran on hand-managed VMs; provisioning took 2 days and infrastructure cost was growing 40% YoY.
> **T:** Lead the migration to Kubernetes.
> **A:** I built a golden-path template (Helm chart + CI pipeline + observability defaults), migrated 5 pilot services with their teams, wrote runbooks, ran office hours, and automated 80% of the migration with a CLI tool. I set up autoscaling (HPA) and right-sizing reports.
> **R:** 200 services migrated in 9 months, zero downtime, infrastructure cost down 30%, provisioning time from 2 days to 10 minutes.

**🤖 D: Data / ML (Batch → streaming features)**
> **S:** Fraud models used features computed in nightly batch jobs, so fraud patterns went undetected for up to 24 hours.
> **T:** Build real-time feature computation.
> **A:** Designed a Kafka + Flink pipeline computing windowed aggregates, stored in Redis for online serving and in the lakehouse for training (to avoid training/serving skew). Implemented exactly-once processing with checkpointing, plus backfill tooling.
> **R:** Feature freshness went from 24h to under 5s; fraud losses fell [25%]; p99 serving latency was 12ms.

**🏢 E: Startup (0→1 platform)**
> **S:** As one of the first engineers, I needed to build our multi-tenant SaaS backend before the first enterprise pilot in 3 months.
> **A:** Chose a modular monolith (speed over premature microservices), Postgres with row-level security for tenant isolation, a managed cloud (ECS + RDS), and CI/CD from day one.
> **R:** Launched on time; scaled to [50] customers on the same architecture; passed the first SOC 2 audit with minimal rework.

---

### Q2.2 Tell me about a time you went above and beyond / took ownership outside your scope.

**Version 1: Fixing an org-wide problem**
> "Our org had flaky integration tests causing ~30% of CI runs to fail randomly. It wasn't my team's job, but it cost everyone hours. I analyzed 2 months of CI data, found 40 tests causing 85% of the flakes, built a quarantine mechanism that auto-retried and flagged them, and drove owners to fix them through a weekly dashboard. CI pass rate went from 70% to 96%, and leadership adopted the quarantine tool org-wide."

**Version 2: An on-call problem nobody owned**
> "We had a recurring midnight page about a cron job that belonged to a team that had been dissolved. Instead of acknowledging it every week, I traced the dependency, found the job was feeding a reporting table still used by finance, rewrote it as an idempotent job with alerts routed correctly, and documented the ownership. Pages dropped to zero."

**Version 3: Customer-facing**
> "A key customer escalated slow report exports. It was outside my sprint, but I profiled the query, found a missing composite index and an N+1 query in the ORM, and fixed both. Export time went from 4 minutes to 6 seconds, and the customer renewed."

---

### Q2.3 Tell me about a time you delivered under a tight deadline.

> **S:** A regulatory requirement (e.g., [data residency / RBI / GDPR]) required us to [store customer data in-region] in 8 weeks or face penalties.
> **A:** I broke the work into must-haves vs. nice-to-haves with the PM, set up a regional deployment using our existing IaC templates, and implemented tenant-based routing at the gateway. I ran daily 15-minute syncs, took the riskiest piece (data migration with dual-write verification) myself, and pre-negotiated a phased rollout with compliance.
> **R:** Delivered in 7 weeks; migrated [X TB] with checksum verification and zero data loss.
> **L:** Cutting scope early beats heroics late. I explicitly deferred the admin UI, which compliance didn't need.

---

### Q2.4 Tell me about a time you had to make a trade-off between speed and quality.

**Version 1: Chose speed with guardrails**
> "For a launch tied to a marketing event, we shipped a simpler synchronous design instead of the event-driven one I preferred. I made it a conscious trade-off: put it behind a feature flag, added load tests for 3× expected traffic, documented the tech debt with a ticket and owner, and scheduled the refactor for the following sprint. It handled launch traffic, and we refactored two weeks later."

**Version 2: Pushed back for quality**
> "The PM wanted to skip migration rollback scripts to save 3 days. Because it was a one-way schema change on a payments table, I pushed back with a risk analysis showing how long recovery would take without rollback. We kept the rollback plan, and it saved us when a downstream consumer broke on the new schema."

---

### Q2.5 Tell me about a project that delivered significant business impact.

> "I noticed our cloud bill had grown 60% in a year while traffic grew 20%. I built a cost-attribution dashboard by tagging resources per service, found that 3 services accounted for 50% of spend (over-provisioned instances, unbounded log retention, and an unindexed query causing heavy DB CPU), and drove fixes with each team. We saved $[X]K/year (≈25%), and cost became a metric in our design reviews."

---

### Q2.6 How do you ensure your projects are delivered on time?

> "I de-risk early: technical spikes for unknowns, a design doc reviewed before coding, and milestones that each deliver working software. I track risks openly, raise slips as soon as I see them along with options (cut scope / add time / phase it), and keep dependencies visible with owners and dates. I also make sure the 'done' definition includes monitoring, docs and rollout, not just merged code."

---

## 3. Technical Leadership & Decision-Making

### Q3.1 Tell me about a significant technical decision you made. How did you make it?

**⚙️ A: Database choice**
> "We needed a store for a high-write event log (~50K writes/sec) with time-range queries. The options were Postgres with partitioning, Cassandra, and DynamoDB. I wrote a decision doc comparing write throughput, query patterns, operational burden, cost and team expertise, and ran a 1-week benchmark. Cassandra had the best write performance, but we had no operational expertise. DynamoDB met the requirements, was fully managed, and the cost projection was acceptable. We chose DynamoDB with a carefully designed partition key (tenant_id + time bucket) to avoid hot partitions. It has run for 2 years with near-zero operational toil."

**🖥️ B: Frontend architecture**
> "We had to choose between a single-page app and server-side rendering for our marketing + app pages. SEO and first-load performance mattered for marketing; interactivity mattered for the app. I proposed Next.js with hybrid rendering (static for marketing, client-side for the app), validated with a prototype and Lighthouse benchmarks, and got buy-in through an RFC."

**☁️ C: Infra choice**
> "We debated a self-managed Kafka cluster vs. a managed service. I modeled the total cost of ownership including on-call hours and upgrades. The managed service cost 20% more in raw infra but saved roughly 1 engineer-year annually. We chose managed."

**Key framework to mention:** *Requirements → options (≥2) → evaluation criteria → prototype/benchmark → written decision doc (ADR) → review → decide → revisit triggers.*

---

### Q3.2 How do you write and review a design document?

> **What I include:** Context & problem · Goals / non-goals · Requirements (functional + non-functional with numbers) · Proposed design (diagrams, APIs, data model) · Alternatives considered and why rejected · Scalability, reliability, security, cost · Rollout & migration plan · Observability · Risks & open questions.
> **When I review:** I check whether the problem is clearly stated, look for failure modes (what if X is down or slow?), data consistency, operational burden, whether a simpler option exists, and whether the migration/rollback path is safe. I comment with questions rather than directives, and separate blocking concerns from nits.

---

### Q3.3 How do you handle technical debt?

> "I make it visible and tie it to impact. I keep a tech-debt register with the cost of each item (incidents, slower delivery, on-call load), prioritize by ROI, and negotiate a standing ~20% capacity allocation with my manager/PM. I also follow the 'boy scout' rule: refactor code you're touching for a feature. For large debt, I write a proposal with a business case. Example: '[Refactoring our retry logic] removes the cause of 40% of our pages.'"

---

### Q3.4 Tell me about a time you introduced a new technology or practice to your team.

**Version 1: Practice**
> "I introduced lightweight RFCs/ADRs. Previously decisions were made in Slack and forgotten. I wrote a template, wrote the first three myself, and asked for feedback in team meetings. Within a quarter, every significant change had an ADR, and onboarding time for new engineers dropped because the history was documented."

**Version 2: Technology**
> "I proposed OpenTelemetry for distributed tracing. I built a proof of concept on 2 services, showed it finding a latency bottleneck in 10 minutes that previously took days, then rolled it out with a shared library so teams got it nearly for free."

**Version 3: Testing**
> "I introduced contract testing (Pact) between our frontend and backend teams after repeated integration breakages. Integration bugs in staging fell by ~70%."

---

### Q3.5 How do you decide between building something in-house vs. using a third-party/open-source solution?

> "I ask: is it core to our differentiation? What are the total cost of ownership (build + maintenance + on-call) vs. licensing costs? What are the risks of vendor lock-in, security/compliance and community health? How quickly do we need it? I default to buying/using open source for commodity problems (auth, queues, observability) and building where it's our competitive edge or where existing tools fundamentally don't fit."

---

### Q3.6 How do you raise the engineering bar in your team?

> "Through mechanisms, not heroics: code review guidelines with examples, design review sessions, a reliability checklist for launches (alerts, dashboards, runbooks, load tests), blameless postmortems with tracked action items, pairing on tricky areas, and tech talks. I model the behavior: my own PRs are small, tested and well described."

---

## 4. Conflict, Disagreement & Influence

### Q4.1 Tell me about a time you disagreed with your manager or a senior engineer.

**Version 1: Disagree with a senior engineer on design**
> **S:** A principal engineer proposed adopting a new service mesh across all services for a reliability initiative.
> **A:** I believed it added operational complexity our team couldn't support yet. Instead of arguing opinions, I gathered data: our top incidents over 6 months showed that 70% were caused by missing timeouts/retries, which a shared client library could fix in weeks. I wrote a short doc comparing both approaches and presented it respectfully, acknowledging the mesh's long-term benefits.
> **R:** We agreed on the library now and the mesh evaluation later. Incidents in that category dropped 60% in a quarter. I committed fully to the mesh pilot when it came a year later.
> **L:** Disagree with data, propose an alternative, and commit once a decision is made.

**Version 2: Disagree with a manager on priority**
> "My manager wanted to prioritize a new feature over fixing a scaling bottleneck. I showed a traffic projection: we'd hit DB connection limits within ~6 weeks at current growth. We agreed to a 2-week fix first. Traffic grew faster than expected, and the fix landed with only a week to spare."

**Version 3: Disagree and commit**
> "I preferred gRPC for a new internal API; the team chose REST for familiarity and tooling. I raised my concerns, they were heard, the decision went the other way, and I committed fully. I even wrote the OpenAPI standards doc for it. It worked fine, and I learned that team velocity can outweigh a theoretically better technology."

---

### Q4.2 Tell me about a conflict within your team. How did you resolve it?

> **S:** Two engineers on my team clashed repeatedly in code reviews. One left very detailed, blunt comments; the other felt attacked and started avoiding reviews.
> **A:** I spoke to each privately to understand their perspective. The reviewer cared about quality; the author felt the tone was personal and the nits were blocking. I proposed team-wide review guidelines: label comments as "blocking" or "nit", prefer questions over commands, and take long debates to a quick call. I also paired them on a feature so they could build rapport.
> **R:** Review turnaround improved from ~2 days to under 1, and both later said their working relationship had improved.

---

### Q4.3 Tell me about a time you influenced another team without authority.

**⚙️ A / ☁️ C version**
> "My service depended on an identity team's API that had no rate-limit headers and frequently returned 500s under load. Instead of escalating, I (1) gathered data on the error rates and the impact on our customers, (2) learned their priorities: they were measured on availability, (3) showed that client-side retry storms were actually causing their outages, and (4) offered to contribute a PR adding rate-limit headers plus a client SDK with backoff. They accepted, and error rates dropped 90%."

**🖥️ B version**
> "I wanted the design team to adopt a shared component library to reduce UI inconsistencies. I built a prototype showing that a single update propagated across 12 pages, quantified the duplicate engineering effort it saved (~3 sprints per quarter), and co-presented with a designer who championed it."

---

### Q4.4 Tell me about a time you received critical feedback.

> "My manager told me that in design reviews I often jumped to solutions and didn't let junior engineers think through problems. I was surprised but asked for specific examples. I changed my approach: I started asking questions first, saying my opinion last, and giving juniors time to present their thinking. Six months later, two of them were leading design reviews themselves, and my manager pointed to that as growth in my leadership."

---

### Q4.5 How do you handle a stakeholder (PM/business) pushing an unrealistic deadline?

> "I don't just say no. I show options: 'For [date], we can ship A and B; C needs 3 more weeks. Alternatively, we can ship all of it in 5 weeks with the risks listed here.' I make trade-offs explicit and written, and let the business choose. Most of the time a phased release satisfies everyone."

---

### Q4.6 Tell me about a time you had to convince people to adopt your idea.

> "I proposed moving our synchronous notification calls to an async queue. Resistance: 'it adds complexity.' I built a 2-day prototype, showed latency for the main user action dropping from 900ms to 200ms, documented the failure handling (dead-letter queue, retries, idempotency), and offered to own the on-call for the first month. The team agreed, and it became the default pattern for side effects."

---

## 5. Mentoring & Team Management

> SDE 3s are expected to **lead without being managers**: mentor, delegate, unblock, and grow others. Some roles (tech lead / lead engineer) include direct people leadership.

### Q5.1 Tell me about a time you mentored someone. What was the result?

**Version 1: Junior engineer growth**
> **S:** A new graduate on my team was struggling. PRs took weeks, and he hesitated to ask questions.
> **A:** I set up weekly 1:1s, paired with him on his first two features, broke work into smaller tickets with clear acceptance criteria, and taught him to write a short plan before coding. I gave him a low-risk but visible project (an internal metrics dashboard) to build confidence, and gradually reduced my involvement.
> **R:** Within 6 months he was independently delivering features, and within a year he was promoted to SDE 2. He now mentors interns himself.

**Version 2: Mid-level to senior**
> "I mentored an SDE 2 aiming for promotion. The gap was scope and design. I gave her ownership of a cross-team integration, coached her through writing her first design doc (reviewing drafts privately before the public review), and had her lead the on-call retro. I gave regular feedback focused on influence and communication. She was promoted to SDE 3 the next cycle."

**Version 3: Onboarding at scale**
> "Our team grew from 5 to 12 in a year. I created an onboarding program: a 30-day plan, a 'first PR in week one' starter task list, an architecture walkthrough video, and a buddy system. Time to first meaningful PR dropped from ~4 weeks to ~1."

---

### Q5.2 How do you delegate work? How do you decide what to do yourself?

> "I delegate based on growth and risk. I keep work that's critical-path and high-risk where my experience matters most, or I pair on it. I delegate work that stretches someone slightly beyond their current level, with clear context (the 'why'), success criteria and check-in points. I delegate outcomes, not instructions, and I make sure the credit goes to the person who did the work."

---

### Q5.3 How do you handle an underperforming team member?

**Version 1: As a tech lead (no formal authority)**
> "I first try to understand the cause: unclear expectations, skill gaps, personal issues or motivation. With one engineer, missed deadlines turned out to come from unclear requirements and fear of asking questions. I clarified expectations, broke tasks down, and paired more often. Performance improved within a month. When issues continue, I give specific, timely feedback and loop in their manager with facts, not opinions."

**Version 2: As a manager / lead with people responsibilities**
> "I set clear, written expectations, give regular feedback with concrete examples, provide support (training, pairing, a lighter scope), and agree on a time-bound improvement plan with measurable goals. I document progress. Most people improve with clarity and support. If not, I work with HR fairly and respectfully, because keeping an underperformer hurts the team's morale."

---

### Q5.4 How do you build a high-performing team culture?

> "Psychological safety (people can admit mistakes and ask questions), clear goals and context, ownership (teams own services end to end), high standards with kind feedback, and celebrating learning, not just launches. Concretely: blameless postmortems, a demo day every sprint, rotating responsibilities (on-call lead, release captain), and making sure quieter engineers get airtime in design discussions."

---

### Q5.5 How do you handle a team member who disagrees with the team's direction?

> "I listen first. Often they've spotted a real risk. I invite them to write up their concerns or an alternative, and we discuss it on its merits. If the team still decides differently, I make sure their concerns are recorded (with revisit triggers) so they feel heard, and I ask them to commit. If they turn out to be right, we change course, and I credit them publicly."

---

### Q5.6 How do you manage a team across time zones / distributed teams?

> "Default to written, async communication: design docs, decision logs, recorded demos. Keep a small overlap window for synchronous rituals, and rotate meeting times so the burden is fair. Make ownership clear per region to reduce hand-offs, and use detailed hand-off notes for on-call. I check in 1:1 with remote members more often so nobody is invisible."

---

### Q5.7 How do you run effective technical interviews / contribute to hiring?

> "I've conducted [N]+ interviews. I use structured questions with a rubric, evaluate problem solving and communication over trivia, give hints to see how candidates learn, and write detailed feedback right after. I also improved our process by [creating a calibrated question bank / shadowing program for new interviewers]. I aim to hire people better than me in some dimension."

---

### Q5.8 How do you motivate a team during a difficult period (layoffs, crunch, repeated incidents)?

> "Be honest about the situation, share the 'why', protect the team from churn (cut non-essential work), make wins visible, and take care of people (rotate on-call, enforce time off after crunch). During a period of repeated incidents, I organized a 'reliability sprint' where the team chose which problems to fix. The ownership boosted morale, and incidents fell 50%."

---

### Q5.9 Give an example of growing someone into a leadership role.

> "I noticed an engineer who was great at debugging but quiet in meetings. I asked her to lead our incident review process: a structured role that played to her strengths. I coached her on facilitation, gave her feedback after each session, and let her present the quarterly reliability report to leadership. She became the team's reliability lead and later the tech lead for a new service."

---

### Q5.10 How do you balance your own coding with leadership responsibilities?

> "I typically aim for ~50–60% hands-on coding and ~40–50% design, reviews, mentoring and coordination, adjusting by project phase. I avoid putting myself on the critical path for everything, since that makes me a bottleneck. Instead I take tasks that unblock others or carry high technical risk, and I protect focus time blocks on my calendar."

---

## 6. Failure, Mistakes, Incidents & Learning

### Q6.1 Tell me about a time you failed / made a significant mistake.

**Version 1: Production incident caused by your change**
> **S:** I deployed a config change that reduced the DB connection pool size, believing it would fix a memory issue.
> **A:** It caused connection exhaustion at peak traffic, and checkout errors spiked for 20 minutes. I noticed the alert, rolled back immediately, and communicated on the incident channel. In the postmortem, I owned the mistake openly. Root causes: no load test for config changes, and config was deployed globally rather than through canaries.
> **R:** I implemented progressive rollout for config (canary → 10% → 100%) with automated rollback on error-rate thresholds, and added the config change to our load-testing suite. We had no similar incident in the following year.
> **L:** Treat config as code. Every change, however small, should go through the same safety nets.

**Version 2: Over-engineering**
> "I built a highly generic plugin framework for a feature that ended up having only two use cases. It took 3× longer and confused other engineers. I learned YAGNI the hard way. Now I build for the current, known requirements and design seams for extension only where change is likely."

**Version 3: Estimation/communication failure**
> "I underestimated a data migration by 4 weeks because I didn't account for data quality issues. Worse, I flagged it late. Now I always run a sample migration first, give estimates as ranges, and raise risks the moment I see them."

---

### Q6.2 Walk me through a major production incident you handled.

> **S:** At 2 AM, our payment service started timing out. 30% of transactions were failing.
> **A:** As incident commander: (1) **Mitigate first:** checked recent deploys (none), then dashboards showed DB CPU at 100%. Found a long-running analytics query that someone had run against the primary, so I killed it and traffic recovered in 8 minutes. (2) **Communicate:** status page updates every 15 minutes, notified support and leadership. (3) **Postmortem:** blameless, timeline-based. Root causes: analysts had write-capable access to the primary, there was no statement timeout, and there was no read replica for analytics.
> **R:** Action items: read replica for analytics, statement timeouts, least-privilege DB roles, and an alert on long-running queries. All completed within 2 weeks.
> **L:** Mitigation before root cause; then fix the system, not the person.

---

### Q6.3 Tell me about a time you had to debug a very difficult issue.

**⚙️ A: Memory leak / latency**
> "A Java service's p99 latency gradually rose over days until it needed a restart. GC logs showed growing old-gen usage. I took heap dumps at intervals, compared them with Eclipse MAT, and found an unbounded in-memory cache keyed by request parameters that included a timestamp, so it never hit. I replaced it with a bounded Caffeine cache (LRU + TTL). Latency became flat, and we added heap/GC alerting."

**☁️ C: Network/infra**
> "Intermittent 502s on 0.5% of requests. Correlating load balancer logs with pod events showed that 502s happened during pod terminations: the load balancer kept sending traffic to terminating pods. The fix was a preStop hook with a sleep, plus correct readiness probe behavior and connection draining. 502s went to zero."

**🖥️ B: Frontend**
> "Users reported a random UI freeze. Using Chrome performance profiles from affected sessions, I found a re-render loop triggered by an unstable object reference in a React effect dependency. Memoizing the value fixed it, and I added an ESLint rule to catch the pattern."

**🤖 D: Data**
> "Model accuracy dropped silently in production. I compared feature distributions between training and serving and found a timezone bug: serving used UTC while training used local time for 'hour of day' features. We unified feature computation in a shared library to prevent training/serving skew."

---

### Q6.4 What's the biggest lesson you've learned in your career?

**Version 1:** "Simple systems win. The most reliable systems I've worked on were boring and well understood."
**Version 2:** "Communication is an engineering skill. Most project failures I've seen were alignment failures, not technical ones."
**Version 3:** "Measure before optimizing. My intuition about bottlenecks has been wrong more often than right."

---

## 7. Ambiguity, Prioritization & Customer Focus

### Q7.1 Tell me about a time you worked on an ambiguous problem.

> **S:** Leadership said "our platform is slow; fix it", with no clear metric or scope.
> **A:** I defined the problem first: instrumented key user journeys, set up RUM (real user monitoring) and backend tracing, and found that 3 journeys accounted for 80% of complaints. I proposed specific targets (p95 under 1s for those journeys), got agreement, and created a prioritized plan: caching product data, removing N+1 queries, and lazy-loading heavy components.
> **R:** p95 improved from 3.4s to 0.9s in 2 months; complaints about slowness dropped 70%.
> **L:** In ambiguity, the first deliverable is a clear problem definition and success metric.

---

### Q7.2 How do you prioritize when everything is urgent?

> "I evaluate by impact (customers/revenue affected), urgency (deadline/cost of delay), effort and risk. Production incidents and security issues come first, then commitments with external deadlines, then the highest-ROI work. I make priorities explicit and get my manager/PM to confirm them when there's conflict, so I'm not silently deciding the business trade-offs."

---

### Q7.3 Tell me about a time you put the customer first even when it was hard.

> "Before a launch, I found an edge case where a data sync could silently drop records for customers with more than 10K items. It affected ~2% of customers, and fixing it meant delaying the launch by a week. I raised it with the PM, showing the data-loss risk; we delayed for those customers only (feature-flagged) and launched for the rest on time. Silent data loss would have destroyed trust."

---

### Q7.4 Tell me about a time you simplified something complex.

> "Our deployment process had 14 manual steps documented across 3 wiki pages, and releases took half a day. I automated it into a single pipeline with automated checks and one-click rollback. Release time went to 20 minutes, and any engineer could release safely."

---

### Q7.5 Tell me about a time you used data to make a decision.

> "We debated whether to add a cache to our product-catalog service. I analyzed access logs: 5% of products received 70% of reads, so a small LRU cache would give a high hit rate. I estimated ~85% hit rate; after launch it was 88%, and DB load dropped 65%."

---

## 8. Project Deep-Dive Round

> Interviewers pick **one project** and go very deep: architecture, your decisions, trade-offs, numbers, failures, what you'd change. Prepare **two projects** thoroughly.

### Preparation template for each project

| Area | Be ready to explain |
|---|---|
| **Context** | Business problem, users, why it mattered |
| **Scale** | QPS, data size, users, latency/availability targets |
| **Architecture** | Diagram you can draw in 2 minutes: components, data flow, storage |
| **Your role** | Exactly what *you* designed/built/led vs. others |
| **Key decisions** | 2–3 decisions, alternatives considered, why you chose what you chose |
| **Challenges** | The hardest technical problem and how you solved it |
| **Failures** | What went wrong, incidents, how you handled them |
| **Results** | Metrics before/after, business impact |
| **Retrospective** | What you'd do differently with hindsight |
| **Scaling** | What breaks at 10× scale and how you'd fix it |

### Common deep-dive questions
1. Draw the architecture. Walk me through a request end to end.
2. Why did you choose [database/queue/framework]? What else did you consider?
3. How did you handle failures (downstream timeouts, retries, partial failures)?
4. How did you ensure data consistency?
5. How did you test it? How did you roll it out?
6. What metrics/alerts did you set up?
7. What was the hardest bug?
8. What would break at 10× traffic?
9. What would you do differently today?
10. What part are you proudest of, and what part are you least happy with?

> ✅ **Tip:** Saying "In hindsight, I'd have chosen X because Y" is a *strong* senior signal. It shows reflection, not weakness.

---

## 9. Amazon Leadership Principles Mapping

> Many companies (Amazon especially, but also others) use these themes. Map your stories to them.

| Leadership Principle | Sample question | Story from this guide |
|---|---|---|
| **Customer Obsession** | Tell me about a time you went the extra mile for a customer. | Q7.3, Q2.2 (v3) |
| **Ownership** | Tell me about a time you took on something outside your responsibility. | Q2.2 |
| **Invent and Simplify** | Tell me about a time you simplified a complex process. | Q7.4, Q4.6 |
| **Are Right, A Lot** | Tell me about a time you made a decision with incomplete information. | Q3.1, Q7.5 |
| **Learn and Be Curious** | Tell me about something new you learned recently. | Q3.4 |
| **Hire and Develop the Best** | Tell me about a time you mentored someone. | Q5.1, Q5.7, Q5.9 |
| **Insist on the Highest Standards** | Tell me about a time you refused to compromise on quality. | Q2.4 (v2), Q3.6 |
| **Think Big** | Tell me about a bold idea you proposed. | Q2.1, Q3.4 |
| **Bias for Action** | Tell me about a time you made a quick decision. | Q6.2 |
| **Frugality** | Tell me about a time you achieved more with less. | Q2.5 |
| **Earn Trust** | Tell me about a time you admitted a mistake. | Q6.1, Q4.4 |
| **Dive Deep** | Tell me about a tough debugging problem. | Q6.3 |
| **Have Backbone; Disagree and Commit** | Tell me about a time you disagreed with your manager. | Q4.1 |
| **Deliver Results** | Tell me about delivering under a tight deadline. | Q2.3 |
| **Strive to be Earth's Best Employer** | How did you improve your team's work environment? | Q5.4, Q5.8 |
| **Success and Scale Bring Broad Responsibility** | Tell me about a decision that considered wider impact. | Q7.3 |

---

# PART II: TECHNICAL

## 10. Coding / DSA: Patterns & Must-Know Problems

> **How to approach every coding question (senior style):**
> 1. **Clarify:** inputs, constraints, edge cases (empty, duplicates, negatives, very large inputs).
> 2. **Examples:** walk through one small case.
> 3. **Brute force first** (state its complexity), then **optimize**.
> 4. **Explain the approach before coding.**
> 5. **Write clean code:** meaningful names, helper functions.
> 6. **Test:** dry-run with normal + edge cases.
> 7. **Complexity:** time & space.
> 8. **Discuss extensions:** streaming input, distributed scale, concurrency.

### 10.1 Pattern Map (recognize the pattern = half the solution)

| Pattern | Signals | Classic problems |
|---|---|---|
| **Hashing** | Lookup, counting, duplicates | Two Sum, Group Anagrams, Longest Consecutive Sequence |
| **Two Pointers** | Sorted array, pairs, palindrome | 3Sum, Container With Most Water, Trapping Rain Water |
| **Sliding Window** | Contiguous subarray/substring with constraint | Longest Substring Without Repeating Chars, Minimum Window Substring |
| **Prefix Sum** | Range sums, subarray sum = k | Subarray Sum Equals K, Product of Array Except Self |
| **Binary Search** | Sorted / monotonic answer space | Search Rotated Array, Koko Eating Bananas, Median of Two Sorted Arrays |
| **Stack / Monotonic Stack** | Next greater/smaller, parentheses | Daily Temperatures, Largest Rectangle in Histogram, Valid Parentheses |
| **Linked List** | Fast/slow pointers, reversal | Reverse List, Detect Cycle, Merge K Sorted Lists, LRU Cache |
| **Trees (DFS/BFS)** | Hierarchical data | Level Order, LCA, Serialize/Deserialize, Validate BST |
| **Heap / Priority Queue** | Top-K, streaming median, scheduling | Kth Largest, Top K Frequent, Find Median from Data Stream |
| **Graphs (BFS/DFS)** | Connectivity, shortest path (unweighted) | Number of Islands, Clone Graph, Word Ladder |
| **Topological Sort** | Dependencies, ordering | Course Schedule I/II, Alien Dictionary |
| **Union-Find** | Dynamic connectivity, grouping | Number of Provinces, Redundant Connection, Accounts Merge |
| **Dijkstra / Shortest Path** | Weighted shortest path | Network Delay Time, Cheapest Flights Within K Stops |
| **Backtracking** | All combinations/permutations | Subsets, Permutations, N-Queens, Word Search |
| **Dynamic Programming** | Optimal substructure + overlapping subproblems | Coin Change, LIS, Edit Distance, Knapsack, Word Break |
| **Greedy / Intervals** | Local optimal → global, intervals | Merge Intervals, Meeting Rooms II, Jump Game |
| **Trie** | Prefix search | Implement Trie, Word Search II, Autocomplete |
| **Bit Manipulation** | XOR tricks, masks | Single Number, Counting Bits |

### 10.2 Must-Know Templates (Python)

**Sliding window (variable size):**
```python
def length_of_longest_substring(s: str) -> int:
    last_seen = {}
    left = best = 0
    for right, ch in enumerate(s):
        if ch in last_seen and last_seen[ch] >= left:
            left = last_seen[ch] + 1
        last_seen[ch] = right
        best = max(best, right - left + 1)
    return best   # O(n) time, O(k) space
```

**Binary search on the answer:**
```python
def min_eating_speed(piles, h):
    lo, hi = 1, max(piles)
    while lo < hi:
        mid = (lo + hi) // 2
        hours = sum((p + mid - 1) // mid for p in piles)
        if hours <= h:
            hi = mid
        else:
            lo = mid + 1
    return lo   # O(n log M)
```

**BFS on a grid:**
```python
from collections import deque
def num_islands(grid):
    if not grid: return 0
    rows, cols, count = len(grid), len(grid[0]), 0
    for r in range(rows):
        for c in range(cols):
            if grid[r][c] == '1':
                count += 1
                q = deque([(r, c)]); grid[r][c] = '0'
                while q:
                    x, y = q.popleft()
                    for dx, dy in ((1,0),(-1,0),(0,1),(0,-1)):
                        nx, ny = x+dx, y+dy
                        if 0 <= nx < rows and 0 <= ny < cols and grid[nx][ny] == '1':
                            grid[nx][ny] = '0'; q.append((nx, ny))
    return count   # O(R*C)
```

**Topological sort (Kahn's algorithm):**
```python
from collections import deque, defaultdict
def can_finish(num_courses, prerequisites):
    graph, indeg = defaultdict(list), [0] * num_courses
    for course, pre in prerequisites:
        graph[pre].append(course); indeg[course] += 1
    q = deque(i for i in range(num_courses) if indeg[i] == 0)
    done = 0
    while q:
        node = q.popleft(); done += 1
        for nxt in graph[node]:
            indeg[nxt] -= 1
            if indeg[nxt] == 0: q.append(nxt)
    return done == num_courses   # O(V+E)
```

**Union-Find with path compression + union by rank:**
```python
class DSU:
    def __init__(self, n):
        self.parent = list(range(n)); self.rank = [0] * n
    def find(self, x):
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])
        return self.parent[x]
    def union(self, a, b):
        ra, rb = self.find(a), self.find(b)
        if ra == rb: return False
        if self.rank[ra] < self.rank[rb]: ra, rb = rb, ra
        self.parent[rb] = ra
        if self.rank[ra] == self.rank[rb]: self.rank[ra] += 1
        return True   # near O(1) amortized (inverse Ackermann)
```

**Dijkstra:**
```python
import heapq
def dijkstra(n, edges, src):
    graph = [[] for _ in range(n)]
    for u, v, w in edges: graph[u].append((v, w))
    dist = [float('inf')] * n; dist[src] = 0
    pq = [(0, src)]
    while pq:
        d, u = heapq.heappop(pq)
        if d > dist[u]: continue
        for v, w in graph[u]:
            if d + w < dist[v]:
                dist[v] = d + w; heapq.heappush(pq, (dist[v], v))
    return dist   # O((V+E) log V)
```

**Top-K frequent (heap):**
```python
import heapq
from collections import Counter
def top_k_frequent(nums, k):
    return [x for x, _ in heapq.nlargest(k, Counter(nums).items(), key=lambda p: p[1])]
    # O(n log k)
```

**Dynamic programming: Coin Change (bottom-up):**
```python
def coin_change(coins, amount):
    dp = [0] + [float('inf')] * amount
    for a in range(1, amount + 1):
        for c in coins:
            if c <= a: dp[a] = min(dp[a], dp[a - c] + 1)
    return dp[amount] if dp[amount] != float('inf') else -1   # O(amount * coins)
```

**LRU Cache (very frequently asked):**
```python
from collections import OrderedDict
class LRUCache:
    def __init__(self, capacity: int):
        self.cap = capacity; self.data = OrderedDict()
    def get(self, key: int) -> int:
        if key not in self.data: return -1
        self.data.move_to_end(key); return self.data[key]
    def put(self, key: int, value: int) -> None:
        if key in self.data: self.data.move_to_end(key)
        self.data[key] = value
        if len(self.data) > self.cap: self.data.popitem(last=False)
    # O(1) get/put. Follow-up: implement with HashMap + doubly linked list,
    # make it thread-safe (lock / segmented locks), add TTL.
```

**Merge intervals:**
```python
def merge(intervals):
    intervals.sort(key=lambda x: x[0]); out = []
    for s, e in intervals:
        if out and s <= out[-1][1]: out[-1][1] = max(out[-1][1], e)
        else: out.append([s, e])
    return out   # O(n log n)
```

**Meeting Rooms II (min rooms):**
```python
import heapq
def min_meeting_rooms(intervals):
    intervals.sort(); ends = []
    for s, e in intervals:
        if ends and ends[0] <= s: heapq.heappop(ends)
        heapq.heappush(ends, e)
    return len(ends)
```

**Trie:**
```python
class Trie:
    def __init__(self): self.root = {}
    def insert(self, word):
        node = self.root
        for ch in word: node = node.setdefault(ch, {})
        node['$'] = True
    def search(self, word, prefix=False):
        node = self.root
        for ch in word:
            if ch not in node: return False
            node = node[ch]
        return True if prefix else '$' in node
```

### 10.3 Top 75 Must-Practice Problems (by category)

- **Arrays/Hashing:** Two Sum · Contains Duplicate · Group Anagrams · Top K Frequent · Product of Array Except Self · Longest Consecutive Sequence · Encode/Decode Strings
- **Two Pointers:** Valid Palindrome · 3Sum · Container With Most Water · Trapping Rain Water
- **Sliding Window:** Best Time to Buy/Sell Stock · Longest Substring Without Repeating · Longest Repeating Character Replacement · Minimum Window Substring · Sliding Window Maximum
- **Stack:** Valid Parentheses · Min Stack · Daily Temperatures · Largest Rectangle in Histogram · Evaluate RPN
- **Binary Search:** Search in Rotated Sorted Array · Find Min in Rotated Array · Koko Eating Bananas · Median of Two Sorted Arrays · Time-Based Key-Value Store
- **Linked List:** Reverse Linked List · Merge Two Lists · Linked List Cycle · Reorder List · Remove Nth Node · Merge K Sorted Lists · LRU Cache · Copy List with Random Pointer
- **Trees:** Invert Tree · Max Depth · Same Tree · Subtree · LCA of BST/Binary Tree · Level Order · Validate BST · Kth Smallest in BST · Construct from Preorder/Inorder · Binary Tree Max Path Sum · Serialize/Deserialize
- **Heap:** Kth Largest in Stream · K Closest Points · Task Scheduler · Find Median from Data Stream
- **Graphs:** Number of Islands · Clone Graph · Pacific Atlantic · Course Schedule I/II · Rotting Oranges · Word Ladder · Graph Valid Tree · Alien Dictionary · Network Delay Time
- **Backtracking:** Subsets · Combination Sum · Permutations · Word Search · N-Queens
- **DP:** Climbing Stairs · House Robber I/II · Coin Change · Longest Increasing Subsequence · Longest Common Subsequence · Word Break · Edit Distance · Partition Equal Subset Sum · Decode Ways · Unique Paths
- **Intervals/Greedy:** Merge Intervals · Insert Interval · Non-overlapping Intervals · Meeting Rooms II · Jump Game · Gas Station
- **Design-style coding:** LRU/LFU Cache · Rate Limiter · Design Hit Counter · Design Twitter · Snapshot Array

### 10.4 Complexity Cheat Sheet

| Operation | Array | Hash Map | BST (balanced) | Heap | Linked List |
|---|---|---|---|---|---|
| Access | O(1) | — | O(log n) | O(1) min/max | O(n) |
| Search | O(n) | O(1) avg | O(log n) | O(n) | O(n) |
| Insert | O(n) | O(1) avg | O(log n) | O(log n) | O(1) at known node |
| Delete | O(n) | O(1) avg | O(log n) | O(log n) | O(1) at known node |

Sorting: Merge sort O(n log n) stable · Quick sort O(n log n) avg, O(n²) worst · Heap sort O(n log n) · Counting/Radix O(n + k).

> **Input size → target complexity:** n ≤ 20 → O(2ⁿ) · n ≤ 500 → O(n³) · n ≤ 5,000 → O(n²) · n ≤ 10⁶ → O(n log n) · n ≤ 10⁸ → O(n).

---

## 11. Core CS Fundamentals

### Operating Systems

**Q11.1 Process vs. thread?**
> A **process** has its own memory space; it is isolated, with heavier context switches, and communicates via IPC. A **thread** lives inside a process and shares its memory; it is lightweight, but needs synchronization. Use processes for isolation/fault tolerance (and for CPU parallelism in Python because of the GIL), threads for shared-state concurrency.

**Q11.2 What is a context switch? Why is it expensive?**
> Saving one thread/process's CPU state and loading another's. Costs: saving/restoring registers, scheduler overhead, CPU cache and TLB pollution. Thread switches are cheaper than process switches (no address-space change).

**Q11.3 What is virtual memory, paging and thrashing?**
> Virtual memory gives each process the illusion of a large contiguous address space, mapped to physical memory through page tables (with the TLB as cache). Pages not in RAM cause page faults and are loaded from disk. **Thrashing** happens when the system spends more time swapping pages than executing, because the working set exceeds RAM.

**Q11.4 What is a deadlock? Conditions? Prevention?**
> **Coffman conditions:** mutual exclusion, hold and wait, no preemption, circular wait. **Prevention:** break one of them, most commonly by enforcing a global **lock ordering**, using timeouts (`tryLock`), or acquiring all locks at once. Detection: wait-for graphs.

**Q11.5 Mutex vs. semaphore vs. spinlock?**
> **Mutex:** one owner at a time; the owner must release it. **Semaphore:** a counter allowing N concurrent holders (e.g., connection pool limits). **Spinlock:** busy-waits instead of sleeping; good for very short critical sections on multi-core CPUs, wasteful otherwise.

**Q11.6 What happens when you run a program?**
> The loader reads the executable → creates the process (PCB, address space) → maps code/data segments, sets up stack and heap → loads dynamic libraries → jumps to the entry point → the scheduler assigns CPU time.

### Networking

**Q11.7 TCP vs. UDP?**
> **TCP:** connection-oriented, reliable, ordered, flow and congestion control (HTTP/1.1–2, databases). **UDP:** connectionless, no delivery guarantee, low overhead (DNS, video streaming, gaming, QUIC/HTTP-3 builds reliability on top of UDP).

**Q11.8 What happens when you type a URL in the browser?**
> DNS resolution (browser cache → OS → resolver → root → TLD → authoritative) → TCP handshake → TLS handshake (certificate validation, key exchange) → HTTP request → CDN / load balancer → app server → cache / DB → response → browser parses HTML, builds DOM/CSSOM, executes JS, renders.

**Q11.9 HTTP/1.1 vs. HTTP/2 vs. HTTP/3?**
> **HTTP/1.1:** text-based, one request at a time per connection (head-of-line blocking), keep-alive. **HTTP/2:** binary framing, multiplexing many streams over one TCP connection, header compression (HPACK). TCP-level head-of-line blocking remains. **HTTP/3:** over QUIC (UDP), independent streams with no TCP HOL blocking, faster handshakes (0-RTT), connection migration.

**Q11.10 How does HTTPS/TLS work?**
> The client sends supported ciphers → the server sends its certificate → the client verifies the cert chain against trusted CAs → key exchange (ECDHE) establishes a shared symmetric session key → encrypted communication with symmetric encryption (AES-GCM). TLS 1.3 completes the handshake in 1-RTT.

**Q11.11 What's a WebSocket? Long polling vs. SSE vs. WebSocket?**
> **Long polling:** the client holds a request open until data arrives, then reconnects. **SSE (Server-Sent Events):** one-way server → client stream over HTTP. **WebSocket:** full-duplex persistent connection (chat, multiplayer, live collaboration). Choose SSE for one-way feeds (and LLM token streaming), WebSockets for bidirectional real-time.

**Q11.12 What is DNS? What are common record types?**
> DNS maps names to addresses. Records: A (IPv4), AAAA (IPv6), CNAME (alias), MX (mail), TXT (verification/SPF), NS (name servers). TTLs control caching; low TTLs enable faster failover but more lookups.

---

## 12. OOP, SOLID & Design Patterns

**Q12.1 Four pillars of OOP?**
> **Encapsulation** (hide state behind methods), **Abstraction** (expose what, hide how), **Inheritance** (reuse via is-a), **Polymorphism** (one interface, many implementations: overriding at runtime, overloading at compile time).

**Q12.2 Explain SOLID with examples.**
> - **S: Single Responsibility:** A class has one reason to change. `InvoiceCalculator` shouldn't also send emails.
> - **O: Open/Closed:** Open for extension, closed for modification. Add new `PaymentMethod` implementations without editing the `Checkout` class.
> - **L: Liskov Substitution:** Subtypes must be usable wherever the base type is. The classic `Square extends Rectangle` violation breaks `setWidth`.
> - **I: Interface Segregation:** Many small interfaces over one fat interface. `Printable`, `Scannable` rather than `MultiFunctionDevice`.
> - **D: Dependency Inversion:** Depend on abstractions; inject dependencies. `OrderService(PaymentGateway gateway)` instead of `new StripeClient()` inside.

**Q12.3 Composition vs. inheritance?**
> "Favor composition. Inheritance creates tight coupling and fragile hierarchies; composition lets you swap behaviors at runtime (Strategy pattern) and is easier to test. Use inheritance only for true is-a relationships with stable base classes."

**Q12.4 Must-know design patterns**

| Category | Pattern | When to use | Real example |
|---|---|---|---|
| Creational | **Singleton** | Exactly one instance (be careful: global state, testability) | Config, connection pool manager |
| Creational | **Factory / Abstract Factory** | Create objects without specifying concrete classes | `NotificationFactory.create("sms")` |
| Creational | **Builder** | Complex objects with many optional fields | HTTP request builder, immutable DTOs |
| Structural | **Adapter** | Make incompatible interfaces work together | Wrapping a third-party payment SDK |
| Structural | **Decorator** | Add behavior dynamically | Logging/caching/retry wrappers, Java I/O streams |
| Structural | **Facade** | Simple interface over a complex subsystem | `OrderFacade` hiding inventory + payment + shipping |
| Structural | **Proxy** | Control access (lazy load, cache, auth) | ORM lazy loading, API gateway |
| Behavioral | **Strategy** | Swap algorithms at runtime | Pricing strategies, rate-limit algorithms |
| Behavioral | **Observer / Pub-Sub** | Notify many subscribers of changes | Event bus, UI listeners |
| Behavioral | **Command** | Encapsulate requests (undo/redo, queues) | Job queue tasks, editor undo |
| Behavioral | **State** | Behavior depends on internal state | Order lifecycle, vending machine |
| Behavioral | **Chain of Responsibility** | Pass a request along handlers | Middleware, approval workflows, logging levels |
| Behavioral | **Template Method** | Skeleton algorithm with overridable steps | Data import pipeline (read → validate → save) |

**Thread-safe Singleton (Java):**
```java
public final class ConfigManager {
    private ConfigManager() {}
    private static class Holder { static final ConfigManager INSTANCE = new ConfigManager(); }
    public static ConfigManager getInstance() { return Holder.INSTANCE; } // lazy, thread-safe
}
```

---

## 13. Low-Level Design (LLD) / Machine Coding

> **LLD approach (45–90 min):**
> 1. Clarify requirements & scope (core vs. optional features).
> 2. Identify entities (nouns) and behaviors (verbs).
> 3. Define classes, interfaces, relationships (class diagram).
> 4. Apply patterns where natural (Strategy, State, Factory, Observer).
> 5. Write clean, extensible, testable code with separation of concerns.
> 6. Handle concurrency and edge cases.
> 7. Discuss extensibility ("how would you add X?").

### 13.1 Design a Parking Lot

**Requirements:** Multiple floors; spot types (compact, regular, large, EV); vehicle types (bike, car, truck); entry/exit gates; tickets; pricing per hour by vehicle type; display of available spots.

**Key classes:**
```
ParkingLot (singleton) ── floors: List<ParkingFloor>
ParkingFloor ── spots: Map<SpotType, List<ParkingSpot>>
ParkingSpot { id, type, isFree, vehicle }
Vehicle (abstract) → Bike, Car, Truck
Ticket { id, vehicle, spot, entryTime, exitTime }
SpotAllocationStrategy (interface) → NearestFirst, FloorWiseFill
PricingStrategy (interface) → HourlyPricing, FlatPricing, WeekendPricing
Payment (interface) → CardPayment, UpiPayment, CashPayment
EntryGate.issueTicket(vehicle), ExitGate.processExit(ticket)
```

**Core code sketch (Java):**
```java
interface SpotAllocationStrategy { Optional<ParkingSpot> findSpot(List<ParkingFloor> floors, Vehicle v); }
interface PricingStrategy { BigDecimal calculate(Ticket t); }

class ParkingSpot {
    private final String id; private final SpotType type;
    private Vehicle vehicle;
    synchronized boolean assign(Vehicle v) {           // prevents double allocation
        if (vehicle != null) return false; vehicle = v; return true;
    }
    synchronized void release() { vehicle = null; }
    boolean canFit(Vehicle v) { return vehicle == null && type.fits(v.getType()); }
}

class ParkingLotService {
    private final List<ParkingFloor> floors;
    private final SpotAllocationStrategy allocation;
    private final PricingStrategy pricing;

    public Ticket park(Vehicle v) {
        while (true) {
            ParkingSpot spot = allocation.findSpot(floors, v)
                .orElseThrow(() -> new ParkingFullException(v.getType()));
            if (spot.assign(v)) return new Ticket(UUID.randomUUID().toString(), v, spot, Instant.now());
            // another thread took it; retry
        }
    }
    public BigDecimal unpark(Ticket t) {
        t.setExitTime(Instant.now());
        BigDecimal fee = pricing.calculate(t);
        t.getSpot().release();
        return fee;
    }
}
```
**Discussion points:** Strategy for allocation/pricing (Open/Closed), synchronization on the spot to prevent double booking, Observer for display boards, extensibility (reservations, EV charging).

---

### 13.2 Design a Rate Limiter (LLD)

```java
interface RateLimiter { boolean allow(String clientId); }

class TokenBucketRateLimiter implements RateLimiter {
    private final long capacity; private final double refillPerMs;
    private final ConcurrentHashMap<String, Bucket> buckets = new ConcurrentHashMap<>();

    TokenBucketRateLimiter(long capacity, long refillPerSecond) {
        this.capacity = capacity; this.refillPerMs = refillPerSecond / 1000.0;
    }
    public boolean allow(String clientId) {
        Bucket b = buckets.computeIfAbsent(clientId, k -> new Bucket(capacity));
        synchronized (b) {
            long now = System.currentTimeMillis();
            b.tokens = Math.min(capacity, b.tokens + (now - b.lastRefill) * refillPerMs);
            b.lastRefill = now;
            if (b.tokens >= 1) { b.tokens -= 1; return true; }
            return false;
        }
    }
    private static class Bucket {
        double tokens; long lastRefill = System.currentTimeMillis();
        Bucket(long t) { tokens = t; }
    }
}
```
**Follow-ups:** Sliding window log vs. sliding window counter vs. fixed window; distributed version with Redis (Lua script for atomicity); per-tier limits; cleaning up idle buckets.

---

### 13.3 Other Common LLD Problems: Key Design Points

| Problem | Key entities | Patterns / key ideas |
|---|---|---|
| **Elevator system** | Elevator, Request, Controller, Direction, State | State (Idle/MovingUp/MovingDown), Strategy (scheduling: SCAN/LOOK), Observer for displays |
| **BookMyShow / movie ticket booking** | Movie, Theatre, Screen, Show, Seat, Booking, Payment | Seat locking with TTL (temporary hold), optimistic locking or `SELECT … FOR UPDATE`, State for booking lifecycle |
| **Splitwise** | User, Group, Expense, Split (Equal/Exact/Percent), BalanceSheet | Strategy for split types, debt simplification (min cash flow with heaps) |
| **Snake & Ladder / Chess / Tic-Tac-Toe** | Board, Player, Piece, Move, Game | Strategy for move validation (chess pieces), State for game status, Command for undo |
| **Vending machine** | Machine, Product, Inventory, Coin, State | State pattern (Idle → HasMoney → Dispensing), change calculation |
| **Logger framework** | Logger, Level, Appender (Console/File), Formatter | Chain of Responsibility (levels), Singleton, Strategy for formatters, async logging queue |
| **Cache (LRU/LFU) with eviction** | Cache, EvictionPolicy, Storage | Strategy for eviction, HashMap + DLL, thread safety (ReadWriteLock / striped locks) |
| **Pub-sub / message queue** | Topic, Publisher, Subscriber, Message, Offset | Observer, per-subscriber offsets, thread pools, retries / dead-letter |
| **Library management** | Book, BookItem, Member, Loan, Fine, Search | Search strategies, notification observer, fine calculation strategy |
| **Food delivery (Swiggy/Zomato) LLD** | Restaurant, Menu, Order, Cart, DeliveryAgent, Payment | State for order lifecycle, Strategy for agent assignment, Observer for notifications |
| **URL shortener LLD** | UrlMapping, KeyGenerator, Repository | Strategy for key generation (base62 counter vs. hash), repository interface |
| **Task scheduler / job scheduler** | Job, Trigger, Scheduler, Worker | PriorityQueue by next run time, thread pool, retry/backoff policy |

---

## 14. System Design (HLD) Fundamentals

> **HLD framework (45–60 min):**
> 1. **Requirements (5 min):** Functional (core features, 3–5 only) + non-functional (scale, latency, availability, consistency, durability).
> 2. **Estimation (5 min):** DAU, QPS (avg & peak), storage, bandwidth.
> 3. **API design (5 min):** Key endpoints.
> 4. **Data model (5 min):** Entities, choice of DB, partition key.
> 5. **High-level design (10 min):** Clients → LB/gateway → services → caches → DBs → queues.
> 6. **Deep dives (15 min):** The 2–3 hardest parts (scaling, consistency, hot spots).
> 7. **Bottlenecks, failures & trade-offs (5 min):** SPOFs, monitoring, what changes at 10×.
>
> **Senior signals:** drive the conversation, quantify, justify each choice, discuss failure modes, operations and cost.

### 14.1 Back-of-the-envelope numbers

| Metric | Value |
|---|---|
| Seconds per day | ~86,400 ≈ 10⁵ |
| 1M requests/day | ≈ 12 QPS |
| 100M requests/day | ≈ 1,200 QPS (peak ~2–3×) |
| L1 cache reference | ~1 ns |
| Main memory reference | ~100 ns |
| SSD random read | ~16–100 µs |
| Network round trip within datacenter | ~0.5 ms |
| Disk seek (HDD) | ~10 ms |
| Cross-continent round trip | ~150 ms |
| One server (typical) | ~1K–10K+ QPS for simple requests |
| Redis | ~100K+ ops/sec per node |
| Availability 99.9% / 99.99% / 99.999% | ~43.8 min / ~4.4 min / ~26 s downtime per month |

### 14.2 Core building blocks (know the trade-offs)

| Building block | Purpose | Key trade-offs / notes |
|---|---|---|
| **Load balancer (L4/L7)** | Distribute traffic, health checks | L4 fast (TCP), L7 smart (path routing, TLS termination); algorithms: round robin, least connections, consistent hashing |
| **API gateway** | Auth, rate limiting, routing, aggregation | Can become a bottleneck/SPOF; keep it thin |
| **CDN** | Cache static/edge content near users | Cache invalidation, cost; push vs. pull CDN |
| **Cache (Redis/Memcached)** | Reduce latency and DB load | Cache-aside / write-through / write-back; TTL; stampede protection; hot keys |
| **Relational DB** | ACID, joins, transactions | Scale with read replicas, partitioning, sharding |
| **NoSQL** | Horizontal scale, flexible schema | Eventual consistency, query flexibility limited by keys |
| **Message queue / log (Kafka, SQS, RabbitMQ)** | Decouple, buffer spikes, async processing | Delivery semantics (at-least-once), ordering per partition, consumer lag |
| **Object storage (S3/GCS)** | Blobs: images, video, backups | Cheap, durable (11 9s), higher latency; use pre-signed URLs |
| **Search (Elasticsearch/OpenSearch)** | Full-text search, facets | Eventually consistent with the source DB; index pipeline |
| **Consistent hashing** | Distribute keys across nodes with minimal remapping | Virtual nodes for balance |
| **Rate limiter** | Protect services | Token bucket, sliding window; distributed counters |
| **Service discovery / config** | Find services, dynamic config | Consul, etcd, Kubernetes DNS |
| **Blob processing / workers** | Async heavy jobs | Idempotency, retries, DLQ |

### 14.3 Caching strategies

> - **Cache-aside (lazy loading):** App reads the cache → on a miss, reads the DB and populates the cache. Most common.
> - **Write-through:** Write to cache and DB synchronously. Consistent, slower writes.
> - **Write-behind (write-back):** Write to cache, flush to DB asynchronously. Fast writes, risk of data loss.
> - **Eviction:** LRU, LFU, TTL.
> - **Problems:** **Cache stampede** (use request coalescing/locks, jittered TTLs, early refresh), **hot keys** (replicate or split the key, add local caching), **stale data** (TTL + invalidation on write), **cache penetration** (cache negative results, Bloom filters).

### 14.4 Scaling the database

> 1. Optimize queries and indexes. 2. Add caching. 3. Read replicas for read-heavy loads (watch replication lag; read-your-writes consistency). 4. Vertical scaling. 5. Partitioning (by time, for example). 6. **Sharding** by key (user_id, tenant_id): avoid hot shards, plan for resharding (consistent hashing, directory-based sharding). 7. CQRS: separate read models. 8. Move specific workloads to specialized stores (search, time-series, analytics warehouse).

---

## 15. System Design: Full Walkthroughs

### 15.1 Design a URL Shortener (TinyURL / bit.ly)

**Requirements:** Shorten URL; redirect; optional custom alias & expiry; analytics. Non-functional: read-heavy (100:1), p99 redirect < 50ms, 99.99% availability, short codes must be unique.
**Estimates:** 100M new URLs/month ≈ 40 writes/s; ~4K reads/s (peak ~10K). 5 years × 1.2B/year × ~500 bytes ≈ 3TB.
**API:** `POST /urls {longUrl, alias?, expiry?} → {shortUrl}` · `GET /{code} → 302 Location`
**Key generation options:**
> 1. **Hash (MD5/SHA) + truncate:** Collisions possible; needs a check-and-retry.
> 2. **Counter + base62:** Unique; a single counter is a bottleneck → use range allocation (each app server leases a block of IDs from ZooKeeper/DB) or Snowflake-style IDs. 7 base62 characters ≈ 3.5 trillion codes.
> 3. **Pre-generated key service (KGS):** Keys generated offline and handed out in batches.

**Storage:** Key-value store (DynamoDB/Cassandra) keyed by code; Redis cache for hot links (80/20 rule).
**Redirect:** 301 (cached by browser, lower load, weaker analytics) vs. **302** (every hit reaches us, better analytics).
**Analytics:** Emit click events to Kafka asynchronously → stream processor → OLAP store (ClickHouse/Druid).
**Extras:** Malicious-URL scanning, rate limiting on create, expiry cleanup via TTL.

---

### 15.2 Design a Chat System (WhatsApp / Slack)

**Requirements:** 1:1 and group chat, online presence, delivery/read receipts, offline delivery, media, message history. Scale: e.g., 500M DAU, 50B messages/day (≈ 600K msgs/s).
**Architecture:**
> - Clients maintain **WebSocket** connections to **chat gateway servers** (stateful; a connection registry in Redis maps user → gateway).
> - **Message service:** Validates the message, assigns an ID (Snowflake: time-ordered), persists it, routes it to the recipient's gateway (or a queue if offline), and triggers push notifications for offline users.
> - **Storage:** Wide-column store (Cassandra/ScyllaDB/HBase) partitioned by `conversation_id`, clustered by `message_id`, which suits append-heavy, time-ordered reads.
> - **Group chat:** Fan-out on write for small groups; for very large groups/channels, fan-out on read.
> - **Presence:** Heartbeats with TTL in Redis; publish presence changes only to interested contacts.
> - **Media:** Upload to object storage via pre-signed URLs; send only the reference in the message; CDN for downloads.
> - **Receipts:** Sent (server ack) → delivered (device ack) → read, stored per message per recipient (or the last-read pointer per conversation, which is cheaper).
> - **Ordering & dedup:** Per-conversation sequence numbers; client-generated message IDs for idempotent retries.
> - **E2E encryption:** Signal protocol. Trade-off: no server-side search or content moderation.

---

### 15.3 Design a News Feed (Twitter/X / Instagram / LinkedIn)

**Requirements:** Post, follow, home timeline, likes/comments. Scale: 300M DAU, each reading the feed ~10×/day ≈ 35K feed reads/s.
**Fan-out models:**
> - **Fan-out on write (push):** On post, insert the post ID into each follower's timeline cache. Reads are O(1); expensive for celebrities with millions of followers.
> - **Fan-out on read (pull):** Merge posts from followees at read time. Cheap writes, slow reads.
> - **Hybrid (industry standard):** Push for regular users; pull for celebrity accounts and merge at read time.

**Components:** Post service (DB + object storage for media) → fan-out workers via Kafka → timeline cache (Redis lists of post IDs, capped at ~800) → feed service hydrates posts (batch fetch from cache/DB) → ranking service (ML model scoring candidates) → cursor-based pagination.
**Deep-dive topics:** Ranking (candidate generation → scoring → re-ranking for diversity), hot-key handling for viral posts, counters (likes) using sharded counters or approximate counting, cache warm-up for inactive users.

---

### 15.4 Design a Distributed Rate Limiter

> - **Where:** API gateway/middleware; per user/API key/IP; different limits per tier.
> - **Algorithm:** Token bucket (allows bursts) or sliding-window counter (accurate and memory-efficient).
> - **Storage:** Redis with atomic Lua scripts (`INCR` + `EXPIRE`, or token bucket state); key = `rate:{client}:{window}`.
> - **Scale:** Redis cluster sharded by client key; local in-memory pre-checks to reduce Redis calls; tolerate slight over-admission for availability.
> - **Failure mode decision:** If Redis is down, **fail open** (allow traffic, which protects availability) or **fail closed** (protects the backend). It depends on what the limiter protects.
> - **Response:** HTTP 429 + `Retry-After` and `X-RateLimit-*` headers.

---

### 15.5 Design a Notification System

> - **Inputs:** Events from services (order shipped, OTP, marketing campaign) via API or Kafka.
> - **Notification service:** Validate → user preferences/opt-outs & quiet hours → template rendering & localization → dedup (idempotency key) → rate limit per user → prioritize.
> - **Priority queues:** Critical (OTP, security) separate from bulk marketing so bulk campaigns never delay OTPs.
> - **Channel workers:** Push (APNs/FCM), email (SES/SendGrid), SMS (Twilio), in-app (WebSocket), with retries + exponential backoff + jitter, provider failover, and a dead-letter queue.
> - **Tracking:** Delivery status, opens/clicks stored for analytics.
> - **Scale:** Horizontally scaled stateless workers; batching for campaigns; a scheduler for future sends.

---

### 15.6 Design a Distributed Cache (like Redis Cluster / Memcached)

> - **Partitioning:** Consistent hashing with virtual nodes (or fixed hash slots: Redis uses 16,384 slots).
> - **Replication:** Primary-replica per shard, async replication, automatic failover with a quorum of monitors (sentinel).
> - **Eviction:** LRU/LFU approximations, TTL.
> - **Consistency:** Usually eventual. Reads from replicas can be stale.
> - **Client:** Smart client routing or a proxy layer; connection pooling.
> - **Hot keys:** Detect them, then replicate hot keys or add a near-cache in the application.
> - **Persistence (optional):** Snapshots (RDB) + append-only file (AOF).

---

### 15.7 Design a Video Streaming Platform (YouTube / Netflix)

> - **Upload:** Pre-signed URL → object storage → event → transcoding pipeline (split into chunks, transcode in parallel to multiple resolutions/codecs: H.264/H.265/AV1) → package as HLS/DASH segments → CDN.
> - **Streaming:** Adaptive bitrate (the client switches quality based on bandwidth); manifest files; CDN edge caching (Netflix Open Connect places caches inside ISPs).
> - **Metadata:** Video metadata in a DB + search index; view counts via streaming aggregation.
> - **Recommendations:** Offline training, online candidate retrieval + ranking.
> - **Deep dives:** Transcoding job orchestration (DAG, retries), cost (storage tiers for long-tail videos), DRM, resumable uploads.

---

### 15.8 Design a Ride-Hailing System (Uber / Ola)

> - **Location ingestion:** Drivers send GPS every ~4s → location service → geospatial index (Geohash / S2 / H3 cells) in memory (Redis GEO or a custom in-memory grid sharded by region).
> - **Matching:** Rider request → find nearby available drivers in neighboring cells → rank by ETA (routing service), acceptance probability → dispatch offer with timeout → fall back to the next driver. Prevent double-dispatch via distributed locks or atomic state transitions on the driver.
> - **Trip service:** State machine (requested → matched → arriving → in-trip → completed/cancelled), persisted with strong consistency.
> - **Pricing:** Surge computed per cell from supply/demand in near-real-time.
> - **Real-time updates:** WebSockets/push to rider and driver apps.
> - **Payments:** Async after the trip, idempotent charges.
> - **Scale:** Partition by city/region; most queries are local.

---

### 15.9 Design a Payment System

> - **Core principles:** Correctness over latency, **idempotency** everywhere, audit trail, reconciliation.
> - **Flow:** Client → payment service (creates a payment intent with an idempotency key) → risk/fraud check → payment service provider (PSP: Stripe/Adyen/Razorpay) → webhook/callback updates status → **double-entry ledger** (immutable, append-only entries: every debit has a matching credit) → wallet/balances.
> - **Consistency:** ACID relational DB for the ledger; outbox pattern to publish events reliably; sagas for multi-step flows with compensations (refund).
> - **Failure handling:** Timeouts with unknown PSP outcome → status polling/reconciliation, never blind retries without idempotency keys.
> - **Reconciliation:** Daily batch comparing internal ledger with PSP settlement files; alert on mismatches.
> - **Security/compliance:** PCI-DSS (tokenize cards, never store raw PANs), encryption, least privilege, audit logs.

---

### 15.10 Design a Web Crawler

> - Seed URLs → **URL frontier** (priority queues + per-host politeness queues) → fetcher workers (respect robots.txt, rate per domain, DNS caching) → content store (object storage) → parser extracts links → **dedup** (URL-seen Bloom filter + content fingerprint like SimHash) → back to the frontier.
> - Scale: Billions of pages → distribute by host hash; checkpointing; re-crawl scheduling based on change frequency.
> - Traps: Infinite URLs (calendar pages), spider traps → max depth, URL normalization.

---

### 15.11 Design a Search Autocomplete / Typeahead

> - **Data:** Query logs aggregated (batch/streaming) into top-K completions per prefix.
> - **Serving:** Trie with top-K suggestions precomputed at each node, or a prefix → top-K map in Redis/in-memory; sharded by prefix.
> - **Latency target:** < 100 ms; clients debounce keystrokes, browsers cache results.
> - **Updates:** Rebuild periodically (hourly/daily) + a real-time trending layer.
> - **Extras:** Personalization, filtering offensive terms, multi-language support.

---

### 15.12 Design a Distributed Job Scheduler (cron at scale)

> - **Job store:** DB with job definitions, next_run_time indexed.
> - **Schedulers:** Multiple instances that pick due jobs using leases (`SELECT … FOR UPDATE SKIP LOCKED`, or partitions assigned via leader election/ZooKeeper) → push them to a queue.
> - **Workers:** Execute with timeouts, heartbeats, retries with backoff, DLQ; **idempotent jobs** because delivery is at-least-once.
> - **Observability:** Job history, SLA alerts for missed runs.
> - **Extras:** DAG dependencies (like Airflow), priority, multi-tenant fairness.

---

### 15.13 Design a Collaborative Document Editor (Google Docs)

> - Real-time sync via WebSockets; a document session server per doc (consistent hashing on doc_id).
> - **Conflict resolution:** **OT (Operational Transformation)**, which needs a central server to transform ops, or **CRDTs** (conflict-free replicated data types), which merge automatically and work offline/peer-to-peer.
> - Persistence: Operation log + periodic snapshots; version history.
> - Presence/cursors via ephemeral pub-sub.
> - Permissions, comments and offline mode as extensions.

---

### 15.14 Design an E-commerce Flash Sale / Inventory System

> - **Problem:** Huge spikes, oversell prevention.
> - **Approach:** CDN + static pages; a queue/waiting room to throttle traffic; inventory decremented atomically in Redis (Lua script) as a fast pre-check, then a durable order created asynchronously; DB with optimistic locking (`UPDATE stock SET qty = qty-1 WHERE id=? AND qty > 0`); a reservation with TTL during payment; release on timeout.
> - Idempotent order creation, rate limiting per user, bot protection.

---

### 15.15 Design a Metrics / Logging / Monitoring System

> - Agents → collectors → Kafka → stream processing (aggregation, downsampling) → time-series DB (Prometheus/M3/InfluxDB) for metrics; Elasticsearch/ClickHouse/Loki for logs; object storage for cold data.
> - Query layer + dashboards + alerting engine (rules evaluated over windows; dedup and routing to on-call).
> - Challenges: High-cardinality labels, retention tiers, write amplification, cost.

---

## 16. Databases & Storage

**Q16.1 SQL vs. NoSQL: how do you choose?**
> "Start from access patterns and consistency needs. Relational DBs for complex queries, joins, transactions, and when the schema is stable (orders, payments, users). NoSQL when the scale requires horizontal partitioning, access patterns are simple and key-based, the schema varies, or write throughput is massive (event logs, sessions, feeds). Many systems use both (polyglot persistence)."

**Q16.2 ACID and isolation levels?**
> ACID = Atomicity, Consistency, Isolation, Durability.
> | Isolation level | Dirty read | Non-repeatable read | Phantom read |
> |---|---|---|---|
> | Read uncommitted | ✅ possible | ✅ | ✅ |
> | Read committed (Postgres default) | ❌ | ✅ | ✅ |
> | Repeatable read (MySQL InnoDB default) | ❌ | ❌ | Possible (InnoDB prevents most with gap locks) |
> | Serializable | ❌ | ❌ | ❌ |
> Also: **write skew** (prevented only by serializable or explicit locking). **MVCC** lets readers not block writers.

**Q16.3 How do indexes work? When can they hurt?**
> Most are B+ trees (sorted, balanced, range-friendly); hash indexes for equality lookups. **Composite index** order matters (leftmost prefix rule). **Covering index** includes all queried columns (no table lookup). Indexes hurt write performance, use storage, and are ignored with low selectivity or functions on columns (`WHERE LOWER(email) = …` unless there's a functional index).

**Q16.4 How do you debug a slow query?**
> Use `EXPLAIN ANALYZE` → look for sequential scans on large tables, bad join order, row-estimate mismatches (stale statistics → `ANALYZE`), missing/unused indexes, sorting on disk. Fixes: add/adjust indexes, rewrite the query (avoid `SELECT *`, N+1 queries, OR conditions), pagination by keyset instead of OFFSET, denormalization, caching.

**Q16.5 Optimistic vs. pessimistic locking?**
> **Pessimistic:** Lock rows before updating (`SELECT … FOR UPDATE`). Safe under high contention; risk of deadlocks and lower throughput.
> **Optimistic:** A version column; `UPDATE … WHERE id=? AND version=?`; retry on conflict. Best for low-contention workloads.

**Q16.6 Replication: sync vs. async? Leader-follower vs. multi-leader vs. leaderless?**
> - **Sync:** No data loss on failover; higher write latency. **Async:** Fast; possible loss of recent writes and replication lag.
> - **Leader-follower:** Simple; writes go to one node.
> - **Multi-leader:** Multi-region writes; needs conflict resolution.
> - **Leaderless (Dynamo-style, Cassandra):** Quorums (W + R > N for strong-ish consistency), read repair, hinted handoff.

**Q16.7 Sharding strategies and pitfalls?**
> Range-based (easy range queries, hot spots), hash-based (even distribution, no range queries), directory-based (flexible, lookup overhead), geo-based. Pitfalls: hot shards (celebrity users), cross-shard joins/transactions, resharding complexity. Choose shard keys with high cardinality that match the main access pattern.

**Q16.8 What is the N+1 query problem?**
> Fetching a list (1 query) and then related data for each item (N queries). Fix with joins, batch loading (`WHERE id IN (…)`), ORM eager loading, or DataLoader-style batching in GraphQL.

**Q16.9 LSM tree vs. B-tree storage engines?**
> **B-tree** (Postgres, MySQL): in-place updates, fast reads, slower random writes. **LSM tree** (Cassandra, RocksDB, LevelDB): writes go to an in-memory memtable + WAL, then flush to immutable sorted files (SSTables) with background compaction. Very fast writes; reads may check multiple files (helped by Bloom filters); write/space amplification from compaction.

**Q16.10 Pagination: offset vs. cursor (keyset)?**
> OFFSET becomes slow for deep pages (the DB scans and discards rows) and is unstable with concurrent inserts. Keyset/cursor pagination (`WHERE (created_at, id) < (?, ?) ORDER BY created_at DESC, id DESC LIMIT 20`) is O(log n) and stable.

---

## 17. Distributed Systems Deep-Dive

**Q17.1 CAP theorem and PACELC?**
> **CAP:** Under a network Partition, choose Consistency or Availability. **PACELC:** If Partition → A or C; Else → Latency or Consistency. Example: DynamoDB/Cassandra are PA/EL (tunable); traditional RDBMS with sync replication are PC/EC; Spanner is PC/EC using TrueTime.

**Q17.2 Consistency models?**
> Strong/linearizable → sequential → causal → read-your-writes / monotonic reads (session guarantees) → eventual. Pick based on product needs: bank balances need strong; social likes can be eventual; a user editing their profile needs at least read-your-writes.

**Q17.3 What's consensus? Explain Raft at a high level.**
> Consensus = nodes agreeing on a value/log despite failures. **Raft:** leader election (terms, randomized timeouts, majority votes) → the leader appends entries and replicates them to followers → an entry is committed once a majority acknowledges → committed entries are applied to the state machine. It tolerates f failures with 2f+1 nodes. Used in etcd, Consul, CockroachDB, Kafka KRaft.

**Q17.4 Delivery semantics: at-most-once, at-least-once, exactly-once?**
> **At-most-once:** May lose messages. **At-least-once:** May duplicate (the most common). **Exactly-once:** Practically = at-least-once delivery + **idempotent processing** (dedup keys, transactional writes; Kafka transactions for read-process-write within Kafka).

**Q17.5 How do you make an API idempotent?**
> The client sends an `Idempotency-Key`; the server stores key → result (with a TTL) in a durable store, inside the same transaction as the side effect where possible. A repeat request returns the stored result. Also use natural idempotency (PUT semantics, upserts, unique constraints).

**Q17.6 How do you handle distributed transactions?**
> - **2PC (two-phase commit):** Coordinator prepares all participants, then commits. Strong consistency, but blocking and the coordinator is a single point of failure, so it's rarely used across microservices.
> - **Saga:** A sequence of local transactions with **compensating actions** on failure. **Choreography** (services react to events) or **orchestration** (a central coordinator, e.g., Temporal/Step Functions).
> - **Outbox pattern:** Write the business change + event to an outbox table in one local transaction; a relay (CDC/Debezium or poller) publishes to Kafka. Solves the dual-write problem.

**Q17.7 Retries, timeouts, circuit breakers, bulkheads, backpressure?**
> - **Timeouts:** Every network call needs one (shorter than the caller's timeout).
> - **Retries:** Only for transient errors, with exponential backoff + **jitter**, a retry budget, and only on idempotent operations.
> - **Circuit breaker:** Stop calling a failing dependency (closed → open → half-open) to fail fast and allow recovery.
> - **Bulkhead:** Isolate resources (separate thread pools/connection pools per dependency).
> - **Backpressure / load shedding:** Reject or queue excess load gracefully (HTTP 503, priority-based shedding).

**Q17.8 What is a thundering herd / retry storm, and how do you prevent it?**
> Many clients retry or reconnect at once after a failure, overwhelming a recovering service. Prevent it with jittered backoff, retry budgets, circuit breakers, request coalescing, staggered cache TTLs, and gradual traffic ramp-up.

**Q17.9 How do you generate unique IDs in a distributed system?**
> UUIDv4 (random, no coordination, poor index locality), **UUIDv7/ULID** (time-ordered, better index locality), **Snowflake** (timestamp + machine ID + sequence: 64-bit, sortable; watch for clock skew), DB sequences with range allocation.

**Q17.10 Clocks: why can't you trust timestamps?**
> Clock skew/drift and NTP adjustments mean wall clocks can jump. Use logical clocks (Lamport) for ordering, vector clocks for detecting concurrency, hybrid logical clocks, or bounded-uncertainty time (Spanner's TrueTime). Never rely on timestamps for correctness-critical ordering across machines without these.

**Q17.11 Leader election: how and why?**
> To ensure a single node performs a role (scheduler, partition owner). Use a consensus system (etcd/ZooKeeper leases, Kubernetes lease objects). Guard against split brain with **fencing tokens** (monotonically increasing tokens checked by the storage layer).

**Q17.12 How does Kafka work? Key concepts.**
> Topics split into **partitions** (ordered, append-only logs); messages with the same key go to the same partition (per-key ordering). Producers set `acks` (0/1/all) for durability. Brokers replicate partitions (leader + ISR). **Consumer groups:** each partition is consumed by one consumer in the group, so parallelism ≤ number of partitions. Offsets are committed per group. Retention by time/size; log compaction keeps the latest value per key. Watch **consumer lag**.

**Q17.13 Kafka vs. RabbitMQ vs. SQS?**
> **Kafka:** High-throughput durable log, replayable, stream processing, ordering per partition. **RabbitMQ:** Flexible routing (exchanges), per-message acks, traditional queues, lower throughput. **SQS:** Fully managed, simple, at-least-once (FIFO queues for ordering + dedup), no replay.

---

## 18. Concurrency & Multithreading

**Q18.1 What is a race condition? How do you prevent it?**
> When outcome depends on the timing of concurrent operations on shared state (e.g., `count++` is read-modify-write). Prevent with locks/synchronization, atomic operations (CAS, `AtomicInteger`), immutable data, thread confinement, or concurrent data structures.

**Q18.2 `synchronized` vs. `ReentrantLock` vs. `ReadWriteLock` (Java)?**
> `synchronized`: simple, automatic release, intrinsic lock. `ReentrantLock`: `tryLock` with timeouts, interruptible waits, fairness option, multiple conditions. `ReadWriteLock`: many concurrent readers, exclusive writers, good for read-heavy caches. `StampedLock`: optimistic reads.

**Q18.3 What does `volatile` do?**
> Guarantees visibility (reads see the latest write) and prevents certain reorderings (happens-before), but does **not** make compound operations atomic. Use it for flags, not counters.

**Q18.4 How does `ConcurrentHashMap` work?**
> Java 8+: an array of bins; reads are lock-free (volatile reads), writes use CAS for empty bins and synchronize on the bin's head node otherwise; bins become red-black trees when they grow large. Size uses striped counters. Null keys/values are not allowed.

**Q18.5 Producer-consumer with a blocking queue (Java):**
```java
BlockingQueue<Task> queue = new ArrayBlockingQueue<>(1000);   // bounded = backpressure
ExecutorService producers = Executors.newFixedThreadPool(2);
ExecutorService consumers = Executors.newFixedThreadPool(4);

producers.submit(() -> { while (running) queue.put(nextTask()); return null; });       // blocks when full
for (int i = 0; i < 4; i++)
    consumers.submit(() -> { while (running) process(queue.take()); return null; }); // blocks when empty
```

**Q18.6 Print odd/even numbers alternately with two threads (classic):**
```java
class OddEven {
    private int n = 1; private final int max;
    OddEven(int max) { this.max = max; }
    synchronized void print(boolean odd) throws InterruptedException {
        while (n <= max) {
            while (n <= max && (n % 2 == 1) != odd) wait();
            if (n <= max) { System.out.println(Thread.currentThread().getName() + ": " + n++); notifyAll(); }
        }
    }
}
// new Thread(() -> oe.print(true), "odd").start(); new Thread(() -> oe.print(false), "even").start();
```

**Q18.7 Thread pools: how do you size them?**
> CPU-bound: ~number of cores. I/O-bound: cores × (1 + wait time / compute time). Always use **bounded queues** and a rejection policy; separate pools per dependency (bulkhead). Java 21+ **virtual threads** make thread-per-request cheap for I/O-bound work. You still need to limit concurrency to downstream resources (e.g., with semaphores).

**Q18.8 `CompletableFuture`, async/await and event loops?**
> `CompletableFuture` composes async tasks (`thenApply`, `thenCompose`, `allOf`) with explicit executors. Node.js/Python asyncio use a single-threaded **event loop** with non-blocking I/O, so CPU-heavy work blocks the loop: offload it to workers/processes.

**Q18.9 What's the Python GIL and how do you work around it?**
> The Global Interpreter Lock lets only one thread execute Python bytecode at a time, so threads don't speed up CPU-bound work (they're fine for I/O). Workarounds: `multiprocessing`/`ProcessPoolExecutor`, native extensions (NumPy releases the GIL), asyncio for I/O. Python 3.13+ has an experimental free-threaded (no-GIL) build.

**Q18.10 Go concurrency: goroutines and channels?**
> Goroutines are lightweight green threads multiplexed onto OS threads by the Go scheduler. Channels are for communication ("share memory by communicating"); `select` multiplexes channels; `sync.WaitGroup`, `sync.Mutex` and `context.Context` handle coordination and cancellation. Watch for goroutine leaks (always have a cancellation path).

---

## 19. Language-Specific: Java / Python / Go / JS

### Java (most common for SDE 3 backend roles)
**Q19.1 How does HashMap work internally?**
> An array of buckets; `hashCode()` → spread bits → index = hash & (n−1). Collisions form a linked list, which becomes a red-black tree when there are more than 8 entries (and capacity ≥ 64). Resizes at a load factor of 0.75 (capacity doubles; entries rehash). Mutable keys break lookups; `equals`/`hashCode` must be consistent.

**Q19.2 JVM memory model & garbage collection?**
> Heap (young gen: Eden + survivors; old gen), metaspace (class metadata), thread stacks. GC: generational; collectors include **G1** (default, region-based, pause targets), **ZGC/Shenandoah** (low-pause, concurrent; generational ZGC in Java 21+), Parallel (throughput). Tune with heap sizing, GC logs; diagnose with heap dumps, `jstat`, JFR, async-profiler.

**Q19.3 `equals()` and `hashCode()` contract?**
> Equal objects must have equal hash codes; override both together; use immutable fields.

**Q19.4 Checked vs. unchecked exceptions?**
> Checked (compile-time enforced: `IOException`) for recoverable conditions; unchecked (`RuntimeException`) for programming errors. Modern practice favors unchecked exceptions with clear handling at boundaries.

**Q19.5 What's new in modern Java (17/21+) worth mentioning?**
> Records, sealed classes, pattern matching for `switch`/`instanceof`, text blocks, virtual threads (Project Loom), structured concurrency (preview), sequenced collections.

**Q19.6 Spring Boot essentials?**
> Dependency injection (IoC container, bean scopes), `@Transactional` (proxy-based: self-invocation doesn't apply it; propagation/isolation settings), auto-configuration, Actuator for health/metrics, Spring Data JPA pitfalls (N+1, lazy loading outside a transaction).

### Python
> - Mutable default arguments (`def f(x=[])`) are shared across calls; use `None`.
> - Generators/iterators for memory-efficient streaming (`yield`).
> - Decorators, context managers (`with`), `dataclasses`, type hints + mypy.
> - `dict` is insertion-ordered (3.7+); list vs. tuple vs. set complexity.
> - FastAPI/asyncio for async services; Celery/RQ for background jobs.

### Go
> - Interfaces are implicit; small interfaces (`io.Reader`).
> - Error handling via returned errors (`errors.Is`/`As`, wrapping with `%w`).
> - Slices share backing arrays (watch for aliasing bugs); maps aren't thread-safe.
> - `context` for deadlines/cancellation through call chains.

### JavaScript / TypeScript / Node
> - Event loop: call stack, microtasks (promises) before macrotasks (`setTimeout`).
> - Closures, `this` binding, `==` vs. `===`, hoisting.
> - Node: non-blocking I/O, worker threads for CPU work, streams and backpressure.
> - React (for full-stack): reconciliation, keys, hooks rules, memoization, SSR/hydration.

---

## 20. Microservices, APIs & Cloud-Native

**Q20.1 Monolith vs. microservices: when would you split?**
> "Start with a modular monolith. Split when there's a clear need: independent scaling, team autonomy (many teams contending in one codebase), different reliability/compliance requirements, or deploy bottlenecks. Split along business domains (bounded contexts), each service owning its data. Costs: network latency, distributed failures, data consistency, observability and operational overhead."

**Q20.2 How should microservices communicate?**
> Synchronous (REST/gRPC) for queries needing an immediate answer; asynchronous events (Kafka) for decoupling, side effects and propagating state changes. Avoid long synchronous call chains (latency + failure multiplication). Use **API composition** or **CQRS read models** for cross-service queries.

**Q20.3 REST vs. gRPC vs. GraphQL?**
> REST: universal, cacheable, simple for public APIs. gRPC: binary Protobuf, HTTP/2, streaming, strongly typed contracts, ideal for internal service-to-service. GraphQL: client-driven queries, great for diverse frontends; needs query cost limits, N+1 prevention (DataLoader) and more complex caching.

**Q20.4 What makes a good API design?**
> Resource-oriented naming, consistent conventions, proper HTTP methods & status codes, pagination (cursor), filtering, versioning strategy, idempotency keys for unsafe operations, clear error schema (code, message, details), rate-limit headers, backward-compatible evolution (additive changes), authentication (OAuth2/JWT), and documentation (OpenAPI).

**Q20.5 What is a service mesh?**
> A sidecar/ambient proxy layer (Istio, Linkerd) providing mTLS, retries, timeouts, traffic shifting and telemetry without changing app code. Trade-off: operational complexity and latency overhead.

**Q20.6 Docker & Kubernetes essentials?**
> - **Container:** A packaged app + dependencies, sharing the host kernel (namespaces + cgroups).
> - **Kubernetes objects:** Pod, Deployment (rolling updates), Service (stable networking), Ingress/Gateway, ConfigMap/Secret, StatefulSet, DaemonSet, Job/CronJob, HPA (autoscaling).
> - **Probes:** Liveness (restart if dead), readiness (remove from load balancing when not ready), startup.
> - **Resources:** Requests (scheduling) vs. limits (throttling/OOM kill).
> - **Graceful shutdown:** Handle SIGTERM, preStop hook, connection draining.

**Q20.7 Deployment strategies?**
> Rolling update, **blue-green** (two environments, instant switch/rollback), **canary** (small % of traffic, automated analysis, gradual increase), shadow/dark traffic, feature flags (decouple deploy from release).

**Q20.8 Twelve-factor app principles (highlights)?**
> Config in the environment, stateless processes, backing services as attached resources, logs as event streams, dev/prod parity, disposability (fast startup, graceful shutdown).

**Q20.9 Serverless: pros and cons?**
> Pros: no server management, scale to zero, pay per use. Cons: cold starts, execution time limits, vendor lock-in, harder local testing, cost at sustained high volume.

---

## 21. Reliability, Observability & Operations

**Q21.1 SLI, SLO, SLA and error budgets?**
> SLI = the measurement (e.g., % of requests succeeding under 300ms). SLO = the internal target (99.9%). SLA = the contractual promise with penalties. **Error budget** = 1 − SLO. While budget remains, ship features; when it's burned, prioritize reliability. Alert on **burn rate** (multi-window) rather than raw thresholds.

**Q21.2 Logs vs. metrics vs. traces?**
> **Metrics:** Cheap numeric time series for dashboards and alerts (RED: Rate, Errors, Duration; USE: Utilization, Saturation, Errors). **Logs:** Detailed events; use structured JSON with correlation IDs. **Traces:** A request's journey across services (OpenTelemetry), for finding latency bottlenecks.

**Q21.3 How do you design good alerts?**
> Alert on symptoms users feel (error rate, latency, SLO burn), not every cause (CPU at 80%). Every page must be actionable, urgent and have a runbook. Route non-urgent issues to tickets. Review noisy alerts regularly; the goal is fewer, higher-quality pages.

**Q21.4 How do you run a blameless postmortem?**
> Timeline, impact, detection, response, root cause(s) via "5 whys" / contributing factors, what went well, what went poorly, action items (owner + due date + tracking), and focus on system and process gaps, not individuals. Share the learnings widely.

**Q21.5 How do you make a system highly available?**
> Remove single points of failure (redundancy across AZs/regions), health checks + automatic failover, stateless services, replicated data, graceful degradation (serve cached/partial results), timeouts/retries/circuit breakers, capacity planning + autoscaling, chaos testing, and safe deploys (canaries, fast rollback).

**Q21.6 Multi-region: active-passive vs. active-active?**
> Active-passive: simpler; failover time (RTO) and potential data loss (RPO) depend on replication. Active-active: lower latency, higher availability; requires conflict resolution or data partitioned by region (users "homed" to a region), and global load balancing.

**Q21.7 RTO vs. RPO?**
> **RTO** (Recovery Time Objective): how fast you must recover. **RPO** (Recovery Point Objective): how much data loss is acceptable (time). They drive backup frequency, replication mode and DR strategy (backup/restore → pilot light → warm standby → active-active).

**Q21.8 How do you do capacity planning?**
> Measure current utilization and per-request resource cost, forecast growth (including seasonal peaks), load test to find limits, plan headroom (e.g., 30–50%), and set autoscaling policies plus alerts on saturation.

---

## 22. Security

**Q22.1 Authentication vs. authorization; OAuth2, OIDC, JWT?**
> AuthN = who you are; AuthZ = what you can do. **OAuth2:** delegated authorization (authorization code + PKCE for apps; client credentials for service-to-service). **OIDC:** an identity layer on OAuth2 (ID token). **JWT:** signed claims; short expiry + refresh tokens; validate signature, `exp`, `aud`, `iss`; revocation is hard (use short TTLs or denylists).

**Q22.2 OWASP Top 10 highlights and mitigations?**
> - **Injection** (SQL/command) → parameterized queries, input validation.
> - **Broken access control** → server-side checks on every request, deny by default, avoid IDOR (check resource ownership).
> - **XSS** → output encoding, Content Security Policy, avoid `innerHTML`.
> - **CSRF** → SameSite cookies, CSRF tokens.
> - **SSRF** → allowlist outbound destinations, block metadata IPs.
> - **Vulnerable dependencies** → SCA scanning, patching cadence.
> - **Security misconfiguration / secrets in code** → secret managers, least privilege, config scanning.

**Q22.3 How do you store passwords?**
> Never plain text or a fast hash. Use **Argon2id**, **bcrypt** or **scrypt** with a per-user salt (built into these algorithms) and a tuned cost factor. Add rate limiting, MFA and breach detection.

**Q22.4 Encryption at rest and in transit?**
> In transit: TLS 1.2+/1.3 everywhere, mTLS internally. At rest: AES-256 with keys managed in a KMS, envelope encryption, key rotation, and field-level encryption for highly sensitive data.

**Q22.5 How do you secure service-to-service communication?**
> mTLS (service identities, e.g., SPIFFE), short-lived credentials, network policies, least-privilege IAM roles, and request signing where appropriate.

---

## 23. Testing, Code Quality & Engineering Practices

**Q23.1 What's your testing strategy?**
> The test pyramid: many fast **unit tests**, fewer **integration tests** (real DB via Testcontainers), a small number of **end-to-end tests** on critical journeys. Plus **contract tests** between services, **load/performance tests** before major launches, and **chaos testing** for resilience. Tests run in CI on every PR; flaky tests are quarantined and fixed.

**Q23.2 What do you look for in a code review?**
> Correctness and edge cases; design/readability (would a new engineer understand it?); tests; error handling and failure modes; security (input validation, authorization); performance (N+1, unbounded loops/memory); observability (logs/metrics); backward compatibility. I keep comments kind and specific, label nits, and approve quickly when it's good enough. Small PRs make for better reviews.

**Q23.3 What does clean code mean to you?**
> Clear names, small focused functions, no surprises, consistent style, no duplication of knowledge (DRY, applied wisely), explicit error handling, and code that's easy to change and test. "Code is read far more often than it's written."

**Q23.4 How do you handle a legacy codebase with no tests?**
> Add characterization tests around the behavior you need to change, refactor in small steps, use seams (dependency injection) to isolate parts, apply the strangler-fig pattern for larger replacements, and improve as you go rather than in a big-bang rewrite.

**Q23.5 Trunk-based development vs. GitFlow?**
> Trunk-based with short-lived branches, feature flags and CI/CD gives faster integration and fewer merge conflicts; it's the modern default for continuous delivery. GitFlow suits versioned releases (mobile apps, on-prem software).

**Q23.6 How do you handle backward-compatible database schema changes (zero downtime)?**
> **Expand and contract:** (1) Add the new column/table (nullable). (2) Deploy code that writes both old and new. (3) Backfill. (4) Switch reads to the new. (5) Stop writing the old. (6) Drop the old column later. Avoid long table locks (use online schema change tools for big tables).

---

## 24. AI/LLM Systems for Engineers

> Increasingly asked in 2025–2026 SDE 3 loops, especially "design an LLM-powered feature" or "how do you use AI coding tools responsibly?"

**Q24.1 Design a RAG-based Q&A system over company documents.**
> - **Ingestion:** Connectors → parse/clean → chunk (by structure, with overlap) → embeddings → vector DB (pgvector, OpenSearch, Pinecone) + metadata (source, ACLs, timestamps).
> - **Query:** Embed the query → hybrid retrieval (vector + BM25 keyword) → **permission filtering** (users must only see docs they can access) → re-rank → build the prompt with the top chunks → LLM generates an answer with citations → stream the response (SSE).
> - **Quality:** An offline eval set (question → expected answer/sources), metrics for retrieval recall and answer faithfulness, feedback logging.
> - **Ops:** LLM gateway (model routing, retries, fallbacks, rate limits), semantic caching, cost tracking per request, PII redaction, prompt-injection defenses (treat retrieved content as untrusted data).

**Q24.2 How do you reduce LLM latency and cost?**
> Streaming responses, smaller models for simple tasks (routing), prompt caching, semantic caching of repeated queries, shorter prompts/context, batching for offline jobs, and parallelizing independent calls.

**Q24.3 How do you test LLM-based features?**
> Golden datasets with automated evals (exact match, schema validation, LLM-as-judge calibrated against human ratings), regression tests in CI for prompt/model changes, red-teaming for safety and prompt injection, and online monitoring (user feedback, error/refusal rates).

**Q24.4 How do you use AI coding assistants responsibly on a team?**
> "As a productivity multiplier, not a replacement for understanding: I review generated code as carefully as a junior engineer's PR, keep tests as the safety net, never paste secrets or sensitive data into unapproved tools, follow licensing/IP guidelines, and use AI for boilerplate, tests, refactors and exploration while owning the design decisions."

---

# PART III: WRAP-UP

## 25. Questions to Ask the Interviewer

**Technical / team:**
1. What are the biggest technical challenges the team faces in the next 6–12 months?
2. How are architecture decisions made, and how much influence do SDE 3s have?
3. What does on-call look like? How are incidents and postmortems handled?
4. How do you balance tech debt against feature work?

**Role & growth:**
5. What distinguishes a strong SDE 3 here from a good one? What does the path to Staff look like?
6. What would success look like in this role after 6 months?
7. How is mentoring and leadership work recognized in performance reviews?

**Culture:**
8. Can you tell me about a recent project that didn't go as planned, and what the team learned?
9. How do engineering and product collaborate on the roadmap?
10. How is the team using AI tools in its development workflow?

---

## 26. Story Bank Template

> Prepare **8–12 stories**. Each story can answer 3–5 questions. Fill this in before your interview.

| # | Story title | Situation & scale | Your actions (I…) | Result (metrics) | Learning | Questions it covers |
|---|---|---|---|---|---|---|
| 1 | | | | | | Most complex project, deep-dive, Think Big |
| 2 | | | | | | Failure / mistake, Earn Trust |
| 3 | | | | | | Production incident, Bias for Action |
| 4 | | | | | | Disagreement with manager/senior, Backbone |
| 5 | | | | | | Conflict within the team |
| 6 | | | | | | Influence another team |
| 7 | | | | | | Mentoring / growing someone |
| 8 | | | | | | Tough debugging, Dive Deep |
| 9 | | | | | | Tight deadline, Deliver Results |
| 10 | | | | | | Ambiguity, defining the problem |
| 11 | | | | | | Simplification / cost savings, Frugality |
| 12 | | | | | | Customer obsession / quality bar |

---

## 27. Final Prep Checklist & 4-Week Plan

### 4-Week Plan

| Week | Coding (daily ~1.5 hrs) | Design (~1 hr) | Behavioral (~30 min) |
|---|---|---|---|
| **1** | Arrays, hashing, two pointers, sliding window, binary search, stacks (25 problems) | HLD fundamentals (Section 14), caching, DBs | Write 6 STAR stories |
| **2** | Linked lists, trees, heaps, graphs, topological sort, union-find (25 problems) | 4 full HLD walkthroughs (URL shortener, chat, feed, rate limiter) | Write 6 more stories; map to Section 9 |
| **3** | DP, backtracking, intervals, tries, design-style coding (LRU, rate limiter) (25 problems) | 4 more HLDs (payment, notification, ride-hailing, video) + 3 LLDs | Prepare 2 project deep-dives (Section 8 template) |
| **4** | Mixed timed mocks (2 problems in 45 min); revisit weak areas | Timed mock HLD + LLD with a peer; review distributed systems (Section 17) | Mock behavioral interview; refine "Tell me about yourself" |

### Day-of Checklist
- [ ] **Coding:** Clarify → examples → brute force → optimize → code → test → complexity. Think aloud.
- [ ] **HLD:** Drive the conversation. Requirements → estimation → API → data model → architecture → deep dive → trade-offs. Watch the clock.
- [ ] **LLD:** Entities → relationships → patterns → clean, runnable code → extensibility and concurrency.
- [ ] **Behavioral:** STAR + Learning, use "I", quantify results, show scope and how you helped others grow.
- [ ] **Deep-dive:** Know your numbers (QPS, latency, data size), your decisions and what you'd change.
- [ ] **Ask** 2–3 thoughtful questions per round.
- [ ] **Send** a short thank-you note afterward.

### Senior-Level Red Flags to Avoid
- ❌ Jumping into code/design without clarifying requirements
- ❌ "We did…" without explaining *your* contribution
- ❌ No numbers (scale, latency, impact)
- ❌ Choosing technologies without justifying trade-offs
- ❌ Ignoring failure modes, monitoring and operations
- ❌ Blaming others in conflict or failure stories
- ❌ No examples of mentoring or improving the team

---

**Good luck! 🚀** At SDE 3 level, the interviewers are asking one question: *"Can I trust this person to own a critical system and make the engineers around them better?"* Every answer should help them say yes.
