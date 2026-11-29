# Technical Product Manager (TPM) Interview Guide
### Questions & Model Answers, with Several Answer Versions for Different Backgrounds

---

## How to Use This Guide

Most questions have **two or three answer versions**, each written for a different background. Pick the one closest to your experience and fill in the `[placeholders]` with your real numbers, products and names.

| Tag | Profile | Use it if you… |
|---|---|---|
| 🛠️ **A: Ex-Engineer** | Moved from software engineering / tech lead into product | Have a coding or architecture background |
| 🏢 **B: B2B / SaaS / Platform** | Enterprise, APIs, internal platforms, DevTools | Built for businesses, developers or internal teams |
| 📱 **C: Consumer / Growth / AI** | B2C apps, marketplaces, fintech, AI/ML features | Worked on user-facing growth, engagement or AI products |
| 🔄 **D: Career Switcher** | From QA, BA, consulting, project management, support, data | Are moving into PM from a nearby role |

> **Golden rule:** Interviewers judge *how you think* more than the final answer. Always (1) clarify, (2) structure, (3) prioritize, (4) back it with data or a trade-off, (5) summarize.

---

## Table of Contents

1. [Introduction & Motivation](#1-introduction--motivation)
2. [Behavioral Questions (STAR)](#2-behavioral-questions-star)
3. [Product Sense & Product Design](#3-product-sense--product-design)
4. [Product Strategy & Vision](#4-product-strategy--vision)
5. [Metrics, Analytics & Experimentation](#5-metrics-analytics--experimentation)
6. [Prioritization & Execution](#6-prioritization--execution)
7. [Technical Depth: Fundamentals](#7-technical-depth-fundamentals)
8. [System Design for PMs](#8-system-design-for-pms)
9. [APIs, Platforms & Integrations](#9-apis-platforms--integrations)
10. [Data, Databases & Infrastructure](#10-data-databases--infrastructure)
11. [AI / ML Product Management](#11-ai--ml-product-management)
12. [Security, Privacy & Compliance](#12-security-privacy--compliance)
13. [Agile, SDLC & Delivery](#13-agile-sdlc--delivery)
14. [Stakeholder Management & Leadership](#14-stakeholder-management--leadership)
15. [Go-To-Market, Pricing & Business Acumen](#15-go-to-market-pricing--business-acumen)
16. [Estimation / Guesstimates](#16-estimation--guesstimates)
17. [Case Studies (Full Walkthroughs)](#17-case-studies-full-walkthroughs)
18. [Questions to Ask the Interviewer](#18-questions-to-ask-the-interviewer)
19. [Frameworks Cheat Sheet](#19-frameworks-cheat-sheet)
20. [Final Prep Checklist](#20-final-prep-checklist)

---

## 1. Introduction & Motivation

### Q1.1 Tell me about yourself.

**Structure (90 seconds):** Present → Past → Proof → Why this role.

**🛠️ A: Ex-Engineer**
> "I'm currently a Technical Product Manager at [Company], where I own [product area, e.g., the payments API platform] used by [N] developers. I started as a software engineer and spent [X] years building backend systems in [Java/Python/Go]. Over time I found I enjoyed *why* we built things as much as *how*: I was the engineer who sat in customer calls and wrote the design docs. I moved into product [X] years ago. My biggest win was [e.g., redesigning our API onboarding, which cut time-to-first-call from 3 days to 40 minutes and raised activation 35%]. I'm excited about this role because it needs exactly that mix: deep technical credibility with engineers and a clear focus on customer outcomes."

**🏢 B: B2B / SaaS / Platform**
> "I'm a product manager with [X] years in B2B SaaS, most recently owning [the integrations / admin / data platform] at [Company], serving [N] enterprise customers. I sit between customers, engineering and go-to-market: I translate messy enterprise requirements into scalable platform capabilities. For example, I led [SSO / an integrations marketplace], which unblocked [$X ARR] in stalled deals and cut support tickets by [Y%]. I'm looking for a role where I can work on harder technical problems at larger scale, which is why this role stands out."

**📱 C: Consumer / Growth / AI**
> "I'm a PM focused on consumer products and, recently, AI-powered features. At [Company] I owned [the recommendation feed / onboarding / an LLM assistant] for [N million] monthly users. I work in tight experiment loops: hypothesis, A/B test, learn. My headline result was [e.g., launching an AI-powered search that lifted conversion 12% while keeping latency under 300 ms]. I'm drawn to this role because [company] is applying AI to [problem] at scale, and I want to work where product judgment and model behavior meet."

**🔄 D: Career Switcher**
> "I've spent [X] years as a [business analyst / QA lead / consultant / project manager], and in each role I've drifted toward product work. As a [BA], I owned requirements for [system], ran user interviews, and worked with engineering on trade-offs. When our PM left, I covered the roadmap for [Y months] and shipped [feature], which [impact]. That confirmed this is the work I want to do. My background gives me an edge in [requirements rigor / quality / stakeholder alignment], and I'm now pursuing a dedicated TPM role."

---

### Q1.2 Why product management? Why *technical* PM?

**A: Ex-Engineer**
> "As an engineer I shipped well-built features nobody used. I realized the most expensive bug is building the wrong thing. I want to own the *what* and *why* while still using my technical depth to make credible trade-offs, spot feasibility risks early, and earn engineers' trust. A TPM role lets me do both."

**B/C: Business-side PMs**
> "I love problems where the solution is constrained by technology: scale, latency, data, AI. A technical PM has to understand architecture well enough to see what's cheap vs. expensive, what's reversible vs. a one-way door, and where the platform can create leverage. That's where I add the most value."

**D: Career Switcher**
> "In every role I've had, the parts I enjoyed most were understanding user problems and working with engineers to solve them. PM is the role where that's the whole job."

---

### Q1.3 Why this company? / Why this role?

**Formula:** Mission + Product insight + Your fit + Timing.
> "Three reasons. First, the mission: [specific]. Second, I've used [product] and noticed [specific insight, e.g., 'your API docs are excellent but onboarding for non-developer admins is harder'], which is the kind of problem I've solved before. Third, the role's focus on [platform / AI / scale] matches my experience with [X]. And with [recent launch / funding / market shift], now is a pivotal time to join."

> ✅ **Tip:** Always include one *specific observation* about their product. It shows genuine interest and product sense.

---

### Q1.4 What's the difference between a Product Manager, a Technical Product Manager, a Technical Program Manager and a Product Owner?

> - **Product Manager:** Owns the *what & why*: problem, customer, strategy, outcomes.
> - **Technical Product Manager:** A PM whose product is technical (APIs, platforms, infrastructure, ML, developer tools) or whose customers are engineers. Expected to go deep on architecture and trade-offs.
> - **Technical Program Manager:** Owns the *how & when* across multiple teams: dependencies, timelines, risk, cross-team execution. Less about *what* to build.
> - **Product Owner:** A Scrum role. Manages the backlog, writes stories and accepts work. Often a subset of the PM job, focused on execution with one team.

---

### Q1.5 What is your product management philosophy?

**Version 1: Outcome-first**
> "Fall in love with the problem, not the solution. I measure success by outcomes (behavior change, business results), not output (features shipped). I keep a tight loop: discover → hypothesize → ship the smallest thing → measure → iterate."

**Version 2: Technical leverage**
> "Build platforms, not one-offs. Each feature should make the next one cheaper. I look for the reusable capability behind three customer requests and invest there."

**Version 3: Team empowerment**
> "My job is to give the team context, not just tasks. If engineers understand the customer and the goal, they'll often find better solutions than I would. I share problems, not specs."

---

## 2. Behavioral Questions (STAR)

> **STAR = Situation → Task → Action → Result.** Spend ~60% of your time on *Action* and always quantify the *Result*. Add a "Learning" at the end for extra impact.

### Q2.1 Tell me about the product you're most proud of.

**A: Ex-Engineer (Platform/API)**
> **S:** Our public API had a 3-day average time-to-first-successful-call; 40% of sign-ups never made a call.
> **T:** As TPM, I owned developer activation.
> **A:** I instrumented the funnel and found two drop-offs: API key provisioning (manual approval) and auth errors (confusing OAuth flow). I worked with engineering to build self-serve sandbox keys, interactive docs with a "Try it" console, SDKs in 3 languages, and clearer error messages with fix suggestions.
> **R:** Time-to-first-call dropped to 40 minutes; activation went from 60% to 81%; support tickets fell 45%.
> **Learning:** Developer experience is a product, and errors are UX.

**B: B2B SaaS**
> **S:** Enterprise deals were stalling because we lacked SSO/SCIM; sales flagged $[X]M blocked pipeline.
> **T:** Ship enterprise identity within one quarter.
> **A:** I interviewed 12 IT admins, scoped an MVP (SAML SSO + SCIM provisioning for Okta/Azure AD, which covered 85% of requests), and deferred niche IdPs. I set up a beta with 5 design partners.
> **R:** Shipped in 10 weeks; unblocked $[X]M ARR; enterprise win rate up 18%.

**C: Consumer / AI**
> **S:** Search had a 35% "no results / exit" rate.
> **T:** Improve search relevance.
> **A:** Analyzed query logs, found that long natural-language queries failed keyword matching. Proposed hybrid search (keyword + embeddings), defined offline eval sets with 500 labeled queries, and ran a staged A/B test.
> **R:** Zero-result rate down 60%; search-to-purchase conversion +11%; p95 latency kept under 400 ms.

---

### Q2.2 Tell me about a time a product or feature failed.

**Version 1: Built without validation**
> "We built an advanced reporting dashboard because three large customers asked for it. Adoption after launch was 4%. When I dug in, the customers actually wanted the data exported into *their own* BI tools; they didn't want another dashboard. We pivoted to a data export API plus a Snowflake connector, and adoption hit 38%. **Lesson:** I now separate the *request* from the *underlying job-to-be-done*, and I validate with prototypes before committing engineering time."

**Version 2: Technical underestimation**
> "I committed to a launch date for real-time sync before we'd done a technical spike. Conflict resolution turned out to be much harder than expected, and we slipped six weeks. **Lesson:** For high-uncertainty work, I now time-box a spike first and give ranges ('6–10 weeks, 70% confidence') rather than single dates."

**Version 3: Metric mistake**
> "We optimized notification click-through and it went up 20%, but uninstalls also rose 8%. We'd picked a vanity metric. **Lesson:** I always pair a success metric with a guardrail metric."

---

### Q2.3 Tell me about a time you disagreed with engineering.

> **S:** The engineering lead wanted to rewrite our legacy billing service (4–5 months) before adding usage-based pricing.
> **T:** Balance tech health with a business-critical launch.
> **A:** I didn't dismiss the concern. I asked for the specific risks. Together we mapped which parts of the rewrite were *required* for usage-based billing (the metering pipeline) vs. nice-to-have (UI refactor). We agreed on a strangler-fig approach: build the new metering service alongside the old one, route new pricing through it, and migrate the rest over time. I also secured 20% capacity per sprint for tech debt.
> **R:** Usage-based pricing launched in 7 weeks; the legacy system was fully retired 2 quarters later with no downtime.
> **Key point:** Disagree on approach, align on goals, and use data and trade-offs, not authority.

---

### Q2.4 Tell me about a time you had to say no to a stakeholder or a big customer.

> "Our largest customer ($[X]M ARR) wanted a custom workflow that only they would use. Instead of a flat no, I (1) found the underlying need (approval routing for compliance), (2) showed the opportunity cost against the roadmap, and (3) offered an alternative: a configurable approval-rules engine that served them *and* 30 other customers. It took 2 extra weeks but became a selling point. The customer renewed and expanded."

**Short alternative:**
> "I say 'not now' with reasoning, show what we'd have to drop, and offer a workaround or a timeline to revisit."

---

### Q2.5 Tell me about a time you influenced without authority.

> "I needed the Data Platform team, which had different priorities, to expose an event stream my product depended on. I (1) learned their OKRs, (2) showed that three other teams also needed the same stream, so it served their platform-adoption goal, (3) offered my engineers to co-build it, and (4) wrote the RFC myself to reduce their workload. They prioritized it the next sprint."

---

### Q2.6 Describe a time you made a decision with incomplete data.

> "We had to decide whether to support on-prem deployment for a regulated prospect. There was no time for a full market study. I gathered what I could in a week: 8 sales calls, win/loss data showing 15% of lost deals cited on-prem, and an engineering estimate. I framed it as a reversible bet: a containerized 'private cloud' option instead of full on-prem, with a checkpoint after 2 customers. It won both deals, and we expanded later."
> **Key point:** Classify the decision as a one-way or two-way door, then move fast on two-way doors.

---

### Q2.7 Tell me about handling a production incident or crisis.

> "A deployment caused a 2-hour outage of our checkout API. As PM I (1) joined the incident bridge and owned customer communication: status page updates every 30 minutes and direct notes to top accounts; (2) kept engineering focused on mitigation by shielding them from stakeholder pings; (3) after recovery, ran a blameless postmortem. Root cause: a missing canary stage. Actions: canary deploys, automated rollback, and a contract test suite. We had zero incidents of that class in the following 12 months."

---

### Q2.8 Tell me about a time you used data to change someone's mind.

> "Leadership wanted to add a free tier to boost sign-ups. I analyzed cohort data: our trial users who converted had used 3+ collaborative features within 7 days. A free tier risked lowering engagement depth. I proposed an A/B test: extended trial vs. free tier. The extended trial gave 22% higher paid conversion, and leadership adopted it."

---

### Q2.9 Tell me about managing competing priorities.

> "In one quarter I had: a security audit fix (compliance deadline), a feature for a top-5 customer, and a growth experiment. I scored them with RICE plus risk, made the compliance work non-negotiable, negotiated a phased delivery with the customer (core in 3 weeks, extras in 6), and moved the experiment to the next quarter. I shared the trade-off doc openly so nobody was surprised."

---

### Q2.10 Tell me about a time you worked with a difficult team member.

> "A senior engineer often dismissed product requirements in meetings. In a 1:1, I asked about his frustrations. He felt specs arrived 'baked' with no room for engineering input. I changed my process: I started sharing problem statements early and invited him to co-author solution options. He became one of my strongest partners and led the technical design for our next major launch."

---

### Q2.11 Give an example of how you handled scope creep.

> "Mid-sprint, design and sales both added 'small' requests to our onboarding revamp. I made the cost visible: each addition went into a 'scope change log' with an estimate and its impact on the launch date. I reviewed it with stakeholders and we agreed to a v1/v1.1 split. We launched on time and shipped v1.1 three weeks later, informed by real usage data."

---

### Q2.12 What's your biggest weakness?

**Version 1:** "I tend to go too deep technically. As an ex-engineer, I can over-index on the *how*. I now deliberately leave solution design to engineering and focus my reviews on requirements and edge cases."
**Version 2:** "I used to over-commit to stakeholders. I now give ranges and confidence levels, and I protect team capacity."
**Version 3:** "I wasn't comfortable with ambiguity early on and over-researched. I now time-box discovery and use reversible experiments to learn faster."

---

## 3. Product Sense & Product Design

> **Framework (CIRCLES-style):**
> 1. **Clarify** the goal, constraints and scope
> 2. **Identify users** and segment them
> 3. **Report needs** (pain points, jobs-to-be-done)
> 4. **Cut / prioritize** a segment and its key pain point
> 5. **List solutions** (3+, including one bold option)
> 6. **Evaluate trade-offs** (impact, effort, risk)
> 7. **Summarize** with an MVP and success metrics

### Q3.1 Design a product for [X]. (Example: a parking app for a city)

**Clarify:** "Is this for drivers, parking operators or the city? Is the goal revenue, congestion reduction or user experience? Which geography?" (Assume: drivers in a dense city; goal is reducing time spent searching for parking.)

**Users:** Daily commuters, occasional visitors, delivery drivers, EV owners, drivers with disabilities.

**Pain points (commuters):** Unpredictable availability, payment friction, fines from expired meters, no price transparency.

**Prioritize:** Commuters, the highest-frequency segment, and their biggest pain: *"I don't know if a spot is available before I arrive."*

**Solutions:**
1. Real-time availability map (sensor + crowdsourced + operator data)
2. Reserve-ahead booking with guaranteed spots
3. Auto-extend payments with expiry alerts
4. *Bold:* Predictive "arrive-time availability" using ML on historical patterns

**Trade-offs:** Sensors are accurate but expensive; crowdsourcing is cheap but has a cold-start problem; predictions need data history.

**MVP:** Reserve-ahead with partner garages (supply guaranteed by contracts) + payment and auto-extend. Add predictions once data accumulates.

**Metrics:** North Star = *successful parks per week*. Supporting: average search time, reservation conversion, repeat rate. Guardrails: cancellation rate, garage partner churn.

---

### Q3.2 How would you improve [our product / your favorite product]?

**Template answer (e.g., improving Slack):**
> "Goal: increase engagement for new teams. Segment: small teams in their first 30 days. Pain point: channel overload and missed important messages. Ideas: (1) AI catch-up summaries per channel, (2) smart onboarding channel templates by team type, (3) a priority inbox. I'd prioritize AI summaries: high impact on the 'I'm lost' pain, and feasible with current LLMs. Metrics: day-30 retention of new teams, messages read per day; guardrail: notification opt-outs."

> ✅ **Tip:** Pick *one* segment and *one* problem. Breadth without depth is a red flag.

---

### Q3.3 Design a developer tool / API product. (Technical-PM favorite)

> **Example:** "Design a feature-flag service for internal engineering teams."
> - **Users:** Backend devs, frontend devs, QA, PMs (for rollouts), SRE.
> - **Needs:** Safe rollouts, instant kill switch, targeting (percentage / user / segment), audit trail, low latency.
> - **Core design:** SDKs evaluate flags locally from a cached ruleset (sub-ms latency, no network hop per request); a streaming update channel pushes changes; a control plane UI/API manages flags; audit logs.
> - **Non-functionals:** 99.99% availability, fail-safe defaults if the service is down, flag cleanup alerts for stale flags (tech debt).
> - **MVP:** Boolean flags + percentage rollout + kill switch + audit log, with SDKs for the top 2 languages.
> - **Metrics:** % of deploys behind flags, mean time to rollback, number of incidents prevented, stale-flag count.

---

### Q3.4 Design a product for an underserved user group (e.g., elderly users and a banking app).

> Key moves: empathize (vision, dexterity, trust, scam vulnerability); focus on *trust & safety* + *simplicity*. Features: large-text simplified mode, trusted-contact alerts for unusual transactions, voice-guided flows, a scam-call warning during active calls. Metric: task completion rate, fraud losses, support calls. Emphasize accessibility (WCAG) as a core requirement, not an add-on.

---

### Q3.5 What's a product you love and why? What's one you think is poorly designed?

> **Structure:** Who it's for → the problem it solves → a specific design choice that's brilliant → the business model link → one thing you'd improve.
> Example: "I love [Figma] because multiplayer-by-default turned design from a file into a collaboration surface. The technical choice (browser-based, real-time sync) *is* the product strategy, because every share is a growth loop. I'd improve developer handoff for large design systems."

---

### Q3.6 How do you decide what *not* to build?

> "I check against strategy (does it serve our target segment and North Star?), evidence (how many customers, how severe the pain), opportunity cost (what we'd delay), and maintenance burden (every feature is a long-term liability). I keep a visible 'not now' list with the reasoning, so stakeholders know they were heard."

---

## 4. Product Strategy & Vision

### Q4.1 How do you build a product strategy?

> 1. **Where are we?** Market, customers, competition, our strengths (SWOT, customer research, data).
> 2. **Where do we want to go?** Vision (3–5 years), measurable goals.
> 3. **Where will we play / how will we win?** Target segments, differentiation, moats (network effects, data, switching costs, integrations).
> 4. **What will we bet on?** 3–5 strategic themes → roadmap initiatives.
> 5. **How will we know?** OKRs, North Star metric, review cadence.

---

### Q4.2 Should [Company] enter [new market]? (e.g., Should Spotify launch audiobooks?)

> **Framework:** Market attractiveness × Right to win × Strategic fit × Risks.
> - **Market:** Size, growth, margins.
> - **Right to win:** Existing users, recommendation engine, distribution, data.
> - **Fit:** Increases time spent; strengthens the subscription value.
> - **Risks:** Publisher economics, cannibalization, incumbent (Audible) lock-in.
> - **Recommendation:** Enter via a bundled allowance in the premium tier (lower friction), measure engagement lift and churn reduction.

---

### Q4.3 Build vs. Buy vs. Partner?

> | Factor | Build | Buy | Partner |
> |---|---|---|---|
> | Core differentiator? | ✅ | ❌ | ❌ |
> | Time-to-market | Slow | Fast | Fastest |
> | Control / customization | High | Medium | Low |
> | Cost | High upfront | Licensing / acquisition | Revenue share |
> | Long-term maintenance | Yours | Vendor-dependent | Shared |
>
> "Build if it's core to differentiation or strategy; buy if it's commodity (auth, payments, email); partner when you need distribution or speed. Example: we bought auth (Auth0/Okta) and built our pricing engine, because pricing was our differentiator."

---

### Q4.4 How do you respond to a competitor launching a similar feature?

> "Don't panic-copy. (1) Assess: who it targets and whether our customers care (talk to sales, check churn reasons). (2) Check our differentiation. (3) Decide: ignore, match (if table stakes), or leapfrog (if strategic). Usually I'd double down on what makes us unique and match only table-stakes parity."

---

### Q4.5 What is a moat? What moats can a technical product have?

> Network effects, data advantage (proprietary data improves models), switching costs (deep integrations, workflows, stored data), ecosystem/platform (third-party developers), economies of scale (infrastructure cost), brand and trust (especially in security and fintech).

---

### Q4.6 How do you create a product roadmap?

> "Strategy → themes → outcomes → initiatives. I prefer **outcome-based, Now/Next/Later roadmaps** over date-based feature lists: 'Now' is committed and detailed, 'Next' is planned with problems defined, 'Later' is directional. I tailor views per audience: executives (themes + outcomes), sales (customer-facing capabilities with confidence levels), engineering (epics + dependencies). I revisit it quarterly."

---

### Q4.7 Platform vs. product: when do you invest in a platform?

> "When I see the 'rule of three': three or more teams or products rebuilding the same capability. A platform investment trades short-term speed for long-term leverage. I justify it by projecting reduced build time for future features, consistency and reliability gains, and new capabilities it enables (e.g., third-party extensibility). I'd still ship it incrementally, with a first internal 'customer' to validate it."

---

## 5. Metrics, Analytics & Experimentation

### Q5.1 How do you define success for a product/feature?

> **Layered metrics:**
> - **North Star:** The single metric capturing customer value (e.g., Airbnb: nights booked; Slack: messages sent by active teams; API platform: successful API calls by active developers).
> - **Input / driver metrics:** Levers the team can move (activation, frequency, breadth).
> - **Guardrails:** What must not get worse (latency, error rate, churn, support tickets, cost).
> - **Business metrics:** Revenue, ARR, NRR, CAC, LTV.

---

### Q5.2 Key frameworks: AARRR and HEART

> **AARRR (Pirate metrics):** Acquisition → Activation → Retention → Referral → Revenue.
> **HEART (Google):** Happiness, Engagement, Adoption, Retention, Task success, using a Goals → Signals → Metrics mapping.

---

### Q5.3 What metrics would you track for [product type]?

| Product Type | North Star | Key Metrics | Guardrails |
|---|---|---|---|
| **B2B SaaS** | Weekly active teams doing core action | Activation rate, seats/account, feature adoption, NRR, logo churn | Support tickets, time-to-value |
| **API / Developer platform** | Successful API calls by active apps | Time-to-first-call, active developers, error rate, SDK adoption, p95 latency | 5xx rate, uptime (SLA), cost per call |
| **Marketplace** | Successful transactions | Liquidity (match rate), GMV, take rate, repeat buyers | Cancellations, fraud, supplier churn |
| **Consumer social** | Daily active users with meaningful interaction | DAU/MAU, sessions, content created, D1/D7/D30 retention | Reports/blocks, uninstalls |
| **E-commerce** | Purchases per user | Conversion rate, AOV, cart abandonment | Returns, refunds, page load time |
| **AI assistant / LLM feature** | Tasks successfully completed with AI | Acceptance rate, edit distance, retention of AI users, thumbs-up % | Hallucination rate, safety flags, cost per query, latency |
| **Internal platform** | Teams onboarded / deploys via platform | Lead time, deployment frequency, developer satisfaction (NPS/DX survey) | Incidents, MTTR |
| **Fintech / payments** | Successful payment volume | Authorization rate, TPV, conversion at checkout | Fraud rate, chargebacks, false declines |

---

### Q5.4 A key metric dropped 15% this week. How do you investigate?

> **Framework: Diagnose systematically**
> 1. **Is it real?** Check tracking/instrumentation changes, data pipeline delays, dashboard bugs.
> 2. **Is it sudden or gradual?** Sudden → a release, outage or external event. Gradual → product-market or competitive issue.
> 3. **Internal factors:** Recent deploys, A/B tests, config changes, pricing changes, marketing campaigns stopped.
> 4. **External factors:** Seasonality, holidays, competitor launch, app store / OS changes, news, regulation.
> 5. **Segment it:** Platform (iOS/Android/web), geography, app version, new vs. existing users, acquisition channel, customer tier.
> 6. **Break the metric into its parts:** e.g., Revenue = Users × Conversion × AOV. Find which component moved.
> 7. **Hypothesize → validate → fix → monitor.**
>
> **Example:** "DAU dropped 15%. Segmentation shows it's only Android, only app version 5.2, starting the day of release. Crash logs show a login crash on Android 12. Roll back / hotfix."

---

### Q5.5 How do you design an A/B test?

> 1. **Hypothesis:** "If we [change], then [metric] will [improve] because [reason]."
> 2. **Primary metric + guardrails.**
> 3. **Unit of randomization:** User, session, account (B2B: account-level to avoid contamination).
> 4. **Sample size / power:** Based on baseline rate, minimum detectable effect (MDE), significance (α = 0.05), power (80%).
> 5. **Duration:** At least 1–2 full weekly cycles to avoid day-of-week effects; avoid peeking.
> 6. **Analyze:** Statistical significance + practical significance; check segment effects; watch for novelty effects.
> 7. **Decide:** Ship, iterate or kill, and document the learnings.

**Common pitfalls:** Peeking/early stopping, multiple comparisons, sample ratio mismatch (SRM), network effects (use cluster/geo tests), novelty effects, Simpson's paradox.

---

### Q5.6 When should you NOT A/B test?

> "When traffic is too low for significance (common in B2B), for ethical or legal reasons, for big strategic changes (rebrands, pricing structure), for bug fixes, or when the decision is obviously right. Alternatives: qualitative research, staged rollouts, before/after with holdouts, quasi-experiments (diff-in-diff)."

---

### Q5.7 Statistical significance vs. practical significance?

> "Statistical significance means the result is unlikely to be chance (p < 0.05). Practical significance means the effect is big enough to matter for the business. With huge samples, a 0.1% lift can be statistically significant but not worth the complexity. I set the MDE upfront based on business value."

---

### Q5.8 What's the difference between leading and lagging indicators?

> "Lagging metrics show results after the fact: revenue, churn, NRR. Leading metrics predict them: activation, weekly engagement, feature adoption, NPS. I manage the team on leading indicators because they're actionable within a sprint or quarter."

---

### Q5.9 How do you measure product-market fit?

> - **Sean Ellis test:** ≥40% of users would be "very disappointed" without the product.
> - **Retention curves flatten** (cohort retention stabilizes instead of trending to zero).
> - Organic growth / word-of-mouth, strong NRR (>100% in B2B), shorter sales cycles, inbound demand.

---

### Q5.10 What SQL/analytics skills should a TPM have? (Possible live question)

> "Write a query for weekly active users":
```sql
SELECT DATE_TRUNC('week', event_time) AS week,
       COUNT(DISTINCT user_id)        AS weekly_active_users
FROM events
WHERE event_name = 'core_action'
GROUP BY 1
ORDER BY 1;
```
> "Day-7 retention by signup cohort":
```sql
WITH cohorts AS (
  SELECT user_id, DATE(MIN(created_at)) AS signup_date
  FROM users GROUP BY user_id
)
SELECT c.signup_date,
       COUNT(DISTINCT c.user_id) AS cohort_size,
       COUNT(DISTINCT CASE WHEN DATE(e.event_time) = c.signup_date + INTERVAL '7 day'
                           THEN e.user_id END) * 1.0
         / COUNT(DISTINCT c.user_id) AS d7_retention
FROM cohorts c
LEFT JOIN events e ON e.user_id = c.user_id
GROUP BY c.signup_date
ORDER BY c.signup_date;
```
> Know: JOINs, GROUP BY, window functions (`ROW_NUMBER`, `LAG`), CTEs, funnels, cohorts.

---

## 6. Prioritization & Execution

### Q6.1 How do you prioritize features?

**Version 1: RICE (data-driven teams)**
> **RICE = (Reach × Impact × Confidence) / Effort**
> Reach = users per quarter; Impact = 0.25–3; Confidence = 50–100%; Effort = person-months.
> "I use RICE to make assumptions explicit and comparable, then apply judgment for strategy and dependencies."

**Version 2: Value vs. Effort / Cost of Delay (B2B)**
> "I map items on a 2×2 (value vs. effort): quick wins first, big bets planned, fill-ins as capacity allows, money pits avoided. For revenue-tied work I use Cost of Delay / WSJF (Weighted Shortest Job First) = Cost of Delay / Job Size."

**Version 3: Kano / MoSCoW (customer-focused or deadline-driven)**
> "Kano separates basic expectations (must have), performance features (more is better) and delighters. MoSCoW (Must/Should/Could/Won't) works well for fixed-deadline releases."

> ✅ **Always add:** "Frameworks support decisions; they don't make them. I add strategic alignment, risk, tech debt and dependencies on top."

---

### Q6.2 How do you balance tech debt vs. new features?

> "I treat tech debt as a product investment with ROI. I make it visible (a debt register with impact on velocity, incidents and cost), tie it to outcomes ('reduces deploy time 50%', 'removes our #1 incident source'), and reserve capacity: typically 15–25% per sprint, more after incidents or before scaling. I also bundle debt paydown with features that touch the same code."

---

### Q6.3 How do you write a PRD? What's in it?

> 1. **Problem statement & why now**
> 2. **Goals & non-goals**
> 3. **Target users / personas & use cases**
> 4. **Success metrics & guardrails**
> 5. **Requirements:** functional (user stories + acceptance criteria) & non-functional (performance, scalability, security, accessibility, localization)
> 6. **User flows / designs**
> 7. **Technical considerations / dependencies** (links to the engineering design doc)
> 8. **Risks, assumptions, open questions**
> 9. **Launch plan** (rollout, feature flags, GTM, support readiness)
> 10. **Analytics / instrumentation plan**

**User story format:** *As a [user], I want [action] so that [benefit].*
**Acceptance criteria (Gherkin):** *Given [context], When [action], Then [outcome].*

---

### Q6.4 How do you estimate and commit to timelines?

> "Engineering owns estimates; I own scope trade-offs. For uncertain work: a time-boxed spike first. I communicate ranges with confidence levels, track progress weekly, and flag risks early. When a date is fixed, scope is the flex lever (an MVP cut line agreed upfront)."

---

### Q6.5 The project is behind schedule. What do you do?

> 1. Understand why: scope creep, underestimation, dependency, people, tech surprise.
> 2. Assess impact and options: **cut scope** (preferred), **move the date**, **add resources** (rarely helps late, per Brooks's Law), **phase the release**.
> 3. Communicate early and transparently with the options and a recommendation.
> 4. Fix the process for next time (better spikes, buffer, dependency tracking).

---

### Q6.6 How do you plan a product launch?

> - **Readiness:** Feature complete, QA, performance/load test, security review, documentation.
> - **Rollout:** Feature flags → internal dogfood → beta (design partners) → percentage rollout (1% → 10% → 50% → 100%) with monitoring and rollback criteria.
> - **GTM:** Positioning, sales enablement, marketing, release notes, pricing/packaging.
> - **Support:** FAQs, runbooks, support training, escalation paths.
> - **Measurement:** Dashboards live before launch; review at 1 week / 30 / 90 days.

---

### Q6.7 How do you run product discovery?

> "Continuous discovery: weekly customer touchpoints; an opportunity-solution tree (outcome → opportunities → solutions → experiments); assumption mapping (desirability, viability, feasibility, usability); cheap tests first: interviews, fake-door tests, clickable prototypes, Wizard-of-Oz, concierge MVPs. For technical feasibility: spikes and proofs of concept with engineering."

---

### Q6.8 How do you handle dependencies on other teams?

> "Identify them early (in planning), document them with owners and dates, align incentives (show how it helps their goals), agree on API contracts upfront so teams can work in parallel with mocks, check in regularly, and escalate early with options if blocked, not complaints."

---

## 7. Technical Depth: Fundamentals

> TPMs are not expected to code in interviews (usually), but they **must explain concepts clearly and reason about trade-offs.**

### Q7.1 What happens when you type a URL into a browser and press Enter?

> 1. **DNS resolution:** The browser checks its cache → OS → resolver → root → TLD → authoritative DNS → IP address.
> 2. **TCP connection** (3-way handshake: SYN, SYN-ACK, ACK); **TLS handshake** for HTTPS (certificate verification, key exchange).
> 3. **HTTP request** sent (GET /path, headers, cookies).
> 4. The request may go through a **CDN** (cached static content) → **load balancer** → **web/app server**.
> 5. The server processes it: business logic, **cache** check (Redis), **database** queries, calls to other **microservices**.
> 6. **HTTP response** (status code, headers, HTML/JSON).
> 7. The browser **renders**: parses HTML → DOM, CSS → CSSOM, executes JS, fetches assets, paints.
>
> **PM angle:** "Every step is a latency opportunity: CDN, caching, connection reuse, compression, lazy loading."

---

### Q7.2 Explain client-server architecture, frontend vs. backend.

> - **Frontend (client):** What users see: web (React, Angular, Vue), mobile (Swift, Kotlin, React Native, Flutter). Handles UI and state, calls APIs.
> - **Backend (server):** Business logic, data, authentication, integrations (Java, Python, Node.js, Go, .NET).
> - **Database:** Persistent storage.
> - They communicate via **APIs** (usually HTTP/JSON).

---

### Q7.3 Monolith vs. microservices. Which would you choose?

| | Monolith | Microservices |
|---|---|---|
| Speed early on | ✅ Fast | ❌ Overhead |
| Independent deploy / scale | ❌ | ✅ |
| Team autonomy at scale | ❌ | ✅ |
| Operational complexity | Low | High (networking, observability, distributed failures) |
| Data consistency | Easy (one DB) | Hard (distributed transactions, eventual consistency) |

> "Start with a well-modularized monolith for early-stage products. Move to microservices when team size, scaling needs or deploy friction justify it. Usually extract services along domain boundaries (domain-driven design), using the strangler-fig pattern."

---

### Q7.4 What is latency vs. throughput vs. bandwidth?

> - **Latency:** Time for one request (ms). Users feel it.
> - **Throughput:** Requests processed per second (RPS/QPS).
> - **Bandwidth:** Maximum data transfer capacity.
> - **Percentiles:** p50 (median), p95, p99. "I track p95/p99 because averages hide the bad experiences of your heaviest users."

---

### Q7.5 What is caching? Where can you cache?

> Storing frequently accessed data in faster storage. Layers: browser cache → CDN (static assets, edge) → API gateway → application cache (in-memory) → distributed cache (Redis/Memcached) → database query cache.
> **Trade-off:** Speed vs. freshness (stale data). Strategies: TTL, cache-aside, write-through, invalidation on update.
> "There are only two hard things in computer science: cache invalidation and naming things."

---

### Q7.6 What's a load balancer? Horizontal vs. vertical scaling?

> - **Load balancer:** Distributes traffic across servers (round-robin, least connections), enables health checks and failover.
> - **Vertical scaling:** A bigger machine. Simple, but has a ceiling and is a single point of failure.
> - **Horizontal scaling:** More machines. Requires stateless services; more resilient; elastic with auto-scaling.

---

### Q7.7 Synchronous vs. asynchronous processing? What's a message queue?

> - **Sync:** The caller waits for a response (e.g., REST call for checkout).
> - **Async:** The caller hands off work and continues (e.g., sending emails, generating reports, video processing).
> - **Message queues / event streams:** Kafka, RabbitMQ, SQS, Pub/Sub. They decouple services, absorb traffic spikes, enable retries.
> **PM use case:** "We moved invoice PDF generation to an async queue; checkout p95 latency dropped from 2.1s to 400ms."

---

### Q7.8 What is the CAP theorem?

> In a distributed system with a **network Partition**, you must choose between **Consistency** (every read gets the latest write) and **Availability** (every request gets a response).
> - **CP:** Banking balances, inventory reservation.
> - **AP:** Social feeds, like counts, product catalog (eventual consistency is OK).
> "As a PM I translate this into a product question: can users tolerate stale data for a few seconds? That decides the architecture."

---

### Q7.9 What's the cloud? IaaS vs. PaaS vs. SaaS? Serverless?

> - **IaaS:** Rent infrastructure (AWS EC2, Azure VMs). You manage OS and above.
> - **PaaS:** Platform managed for you (Heroku, App Engine, managed databases).
> - **SaaS:** Complete software (Salesforce, Slack).
> - **Serverless:** Functions run on demand (AWS Lambda). Pay per execution, auto-scale; trade-offs are cold starts, vendor lock-in and execution limits.
> - **Containers & orchestration:** Docker packages apps; Kubernetes orchestrates them (scaling, self-healing, rollouts).

---

### Q7.10 What is CI/CD? DevOps?

> - **CI (Continuous Integration):** Merge code frequently; automated build + tests on each commit.
> - **CD (Continuous Delivery/Deployment):** Automatically release to staging/production.
> - **DevOps:** A culture combining development and operations: automation, monitoring, shared ownership.
> - **DORA metrics:** Deployment frequency, lead time for changes, change failure rate, mean time to recovery (MTTR).

---

### Q7.11 What are SLAs, SLOs and SLIs?

> - **SLI (Indicator):** The measurement (e.g., % of requests succeeding in <300ms).
> - **SLO (Objective):** The internal target (e.g., 99.9% monthly).
> - **SLA (Agreement):** The contractual promise to customers, with penalties (usually looser than the SLO).
> - **Error budget:** 100% − SLO. If budget remains, ship faster; if it's exhausted, prioritize reliability.
> - **99.9% = ~43 min downtime/month; 99.99% = ~4.3 min/month.**

---

### Q7.12 How do you handle technical debates as a TPM when you're not the expert?

> "I ask good questions: What are the options? What does each cost now vs. later? What's reversible? What are the failure modes? How does it affect users (latency, reliability)? Then I make sure the decision connects to business priorities, and I let engineering own the technical decision while I own the trade-off context."

---

### Q7.13 Explain a complex technical concept to a non-technical person. (e.g., "What's an API?")

> "An API is like a waiter in a restaurant. You (the app) don't go into the kitchen (the server/database). You give your order to the waiter in a standard format (the request), the waiter brings it to the kitchen, and returns with your food (the response). The menu is the API documentation: it tells you what you can order and how."

---

### Q7.14 What's the difference between authentication and authorization? OAuth? JWT?

> - **Authentication (AuthN):** *Who are you?* (login, MFA, SSO)
> - **Authorization (AuthZ):** *What can you do?* (roles, permissions, RBAC/ABAC)
> - **OAuth 2.0:** A delegated authorization protocol (e.g., "Sign in with Google", letting an app access your calendar without your password).
> - **OIDC:** An identity layer on top of OAuth for authentication.
> - **SAML:** XML-based enterprise SSO.
> - **JWT:** A signed token carrying claims (user ID, roles, expiry). Stateless verification.

---

## 8. System Design for PMs

> **TPM system design framework (adapted for PMs):**
> 1. **Clarify requirements:** functional + non-functional (scale, latency, availability, consistency, security)
> 2. **Estimate scale:** users, requests/sec, data volume
> 3. **High-level architecture:** clients, API gateway, services, data stores, caches, queues
> 4. **Deep-dive on 1–2 components**
> 5. **Trade-offs, bottlenecks, failure modes**
> 6. **Product considerations:** MVP vs. scale phases, metrics, rollout

### Q8.1 Design a URL shortener (like bit.ly).

> - **Functional:** Shorten a URL, redirect, custom aliases, expiry, analytics (clicks by geo/time).
> - **Non-functional:** Very read-heavy (100:1), low redirect latency (<50ms), high availability, unique keys.
> - **Scale:** 100M new URLs/month ≈ 40 writes/sec; 4,000 reads/sec.
> - **Design:** API service → key generation (base62 encoding of a unique ID, or a pre-generated key service) → key-value store (DynamoDB/Cassandra) → Redis cache for hot URLs → CDN/edge for redirects → async click events to Kafka → analytics store.
> - **Trade-offs:** 301 (permanent, cached by browser, so less analytics) vs. 302 (temporary, every click hits us, so better analytics).
> - **Product angle:** Abuse prevention (malware link scanning), free vs. paid (custom domains, analytics), API for developers.

---

### Q8.2 Design a notification system.

> - **Channels:** Push, email, SMS, in-app, webhook.
> - **Components:** Event producers → notification service (templates, user preferences, rate-limiting, dedup) → priority queues → channel workers → third-party providers (APNs/FCM, SendGrid, Twilio) → delivery tracking/retries.
> - **Key concerns:** User preferences and quiet hours, deduplication, idempotency, retries with exponential backoff, rate limits to avoid spam, fallbacks (push fails → email), localization.
> - **Metrics:** Delivery rate, open/CTR, opt-out rate (guardrail), latency for critical alerts (OTP < 10s).

---

### Q8.3 Design a ride-sharing matching system (like Uber).

> - Driver location updates every ~4 seconds → location service (geospatial index: geohash/quadtree/H3) in an in-memory store.
> - Rider request → matching service finds nearby available drivers → ranks them by ETA, rating, acceptance probability → dispatch with timeout and fallback.
> - Surge pricing service: supply/demand per geo cell.
> - Trip service (state machine: requested → accepted → arrived → in-progress → completed), payments, notifications (WebSockets for real-time).
> - **Trade-offs:** Matching speed vs. optimality; consistency of driver state (a driver must not be double-assigned).

---

### Q8.4 Design a news feed (like LinkedIn / Twitter).

> - **Fan-out on write (push):** Precompute followers' feeds at post time. Fast reads, expensive for celebrities.
> - **Fan-out on read (pull):** Assemble at read time. Flexible but slower.
> - **Hybrid:** Push for normal users, pull for high-follower accounts.
> - Ranking service (ML model: engagement prediction), feed cache, pagination (cursor-based), media via CDN.
> - **Product angle:** Ranking objectives (engagement vs. meaningful interactions vs. integrity), freshness, diversity.

---

### Q8.5 Design a rate limiter for a public API.

> - **Algorithms:** Token bucket (allows bursts), leaky bucket (smooth), fixed window, sliding window.
> - **Where:** API gateway; distributed counters in Redis.
> - **Product decisions:** Limits per plan tier (free: 100/min, pro: 1,000/min); headers (`X-RateLimit-Remaining`, `Retry-After`); HTTP 429 response; burst allowances; enterprise custom limits; dashboards so developers can see their usage.

---

### Q8.6 Design a chat application (like WhatsApp/Slack).

> - **Real-time:** WebSockets with persistent connections, connection gateway servers.
> - Message service → storage (Cassandra/HBase for time-series messages) → delivery receipts (sent/delivered/read).
> - Offline users: store and forward + push notifications.
> - Group chat fan-out, presence service, media upload to object storage + CDN.
> - **Security:** End-to-end encryption (Signal protocol) means the server can't read content; this limits features like server-side search (a product trade-off!).

---

### Q8.7 Design an LLM-powered customer support assistant.

> - **Flow:** User query → intent classification / guardrails → retrieval (RAG: vector DB over help-center articles, past tickets) → LLM generates answer with citations → confidence check → answer, or escalate to a human with context.
> - **Components:** Document ingestion pipeline (chunking, embeddings), vector DB, prompt orchestration, LLM gateway (model routing, caching, fallbacks), evaluation and logging, human handoff.
> - **Non-functionals:** Latency (streaming responses), cost per conversation, PII redaction, hallucination control.
> - **Metrics:** Resolution rate without escalation, CSAT, accuracy on eval set, escalation quality, cost/ticket.

---

## 9. APIs, Platforms & Integrations

### Q9.1 What's REST vs. GraphQL vs. gRPC vs. Webhooks?

| | REST | GraphQL | gRPC | Webhooks |
|---|---|---|---|---|
| Style | Resource-based URLs + HTTP verbs | Single endpoint, client-specified queries | RPC with Protocol Buffers over HTTP/2 | Server pushes events to a client URL |
| Best for | Public APIs, simplicity | Flexible frontends, avoiding over-/under-fetching | Internal microservices, low latency, streaming | Event notifications (payment succeeded) |
| Trade-off | Over-fetching, many calls | Complex caching, query cost control | Not browser-friendly, less readable | Delivery reliability, security (signing) |

---

### Q9.2 HTTP methods and status codes you should know.

> - **Methods:** GET (read), POST (create), PUT (replace), PATCH (partial update), DELETE.
> - **Idempotent:** GET, PUT, DELETE (repeating gives the same result). POST is not idempotent by default, so payment APIs use **idempotency keys**.
> - **Status codes:** 200 OK, 201 Created, 204 No Content, 301/302 Redirect, 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 409 Conflict, 422 Unprocessable, 429 Too Many Requests, 500 Internal Error, 502 Bad Gateway, 503 Unavailable, 504 Timeout.

---

### Q9.3 What makes a great API product?

> 1. **Easy onboarding:** Fast time-to-first-call, sandbox, quick-starts.
> 2. **Excellent docs:** Reference + guides + examples + interactive console.
> 3. **Consistency:** Naming, pagination, errors, versioning.
> 4. **Helpful errors:** Clear messages, error codes, docs links.
> 5. **SDKs & tools:** Client libraries, CLI, Postman collections.
> 6. **Reliability & transparency:** SLAs, status page, changelogs.
> 7. **Security:** Scoped API keys, OAuth, rotation.
> 8. **Backward compatibility & versioning.**
> 9. **Observability for developers:** Request logs, usage dashboards.
> *(Stripe and Twilio are the standard examples.)*

---

### Q9.4 How do you handle API versioning and breaking changes?

> "Avoid breaking changes where possible (additive changes only). If necessary: version (URL `/v2/`, header, or date-based like Stripe), communicate early, give deprecation timelines (6–12+ months), provide migration guides and tooling, track usage of deprecated endpoints, and contact top consumers directly. Never break production integrations silently."

---

### Q9.5 How do you prioritize an API/platform roadmap with many internal consumers?

> "I treat internal teams as customers: an intake process, published roadmap, SLAs, and prioritization by business impact across consumers (aggregate requests, unblock revenue, reduce duplicated effort). I aim for self-service to avoid becoming a bottleneck, and measure adoption, consumer satisfaction and time saved."

---

### Q9.6 How would you measure success of a developer platform?

> Time-to-first-call (activation), active developers/apps, API call volume and growth, error rates, retention of integrations, SDK adoption, docs engagement, support tickets per developer, developer NPS, and revenue driven by integrations.

---

### Q9.7 How do you design an integrations marketplace strategy?

> "Prioritize integrations by customer demand (sales data, churn reasons, requests) × strategic value (ecosystem lock-in, partner distribution). Build the top integrations yourself to set quality standards, then open a public API + partner program for the long tail. Measure: % of accounts with ≥1 integration (strong retention correlation), partner-sourced revenue."

---

## 10. Data, Databases & Infrastructure

### Q10.1 SQL vs. NoSQL: when to use which?

| | SQL (Postgres, MySQL) | NoSQL |
|---|---|---|
| Schema | Fixed, relational | Flexible |
| Transactions | Strong ACID | Varies (often eventual consistency) |
| Scaling | Vertical + read replicas, sharding is harder | Built for horizontal scale |
| Best for | Financial data, orders, relational queries | High-scale, flexible data |

> **NoSQL types:** Key-value (Redis, DynamoDB), Document (MongoDB), Wide-column (Cassandra), Graph (Neo4j), Search (Elasticsearch), Vector (Pinecone, pgvector, Weaviate), Time-series (InfluxDB, TimescaleDB).

---

### Q10.2 What is ACID?

> **Atomicity** (all or nothing), **Consistency** (valid state transitions), **Isolation** (concurrent transactions don't interfere), **Durability** (committed data survives crashes). Critical for payments and inventory.

---

### Q10.3 What's indexing, sharding, replication and partitioning?

> - **Index:** A data structure (B-tree) for fast lookups. It speeds up reads but slows writes and uses storage.
> - **Replication:** Copies of data (primary-replica) for read scaling and failover.
> - **Sharding:** Splitting data across databases by a key (user_id, region) for write scale. Choosing the shard key well matters (avoid hot spots).
> - **Partitioning:** Splitting tables (by date, for example) within a database.

---

### Q10.4 Explain data warehouse vs. data lake vs. lakehouse; ETL vs. ELT.

> - **Data warehouse:** Structured, cleaned data for analytics (Snowflake, BigQuery, Redshift).
> - **Data lake:** Raw data of any format in cheap storage (S3, ADLS).
> - **Lakehouse:** Combines both (Databricks, Delta Lake, Apache Iceberg).
> - **ETL:** Extract → Transform → Load (transform before loading).
> - **ELT:** Load raw first, transform inside the warehouse (modern stack: Fivetran + dbt).
> - **Batch vs. streaming:** Batch (daily jobs, Airflow) vs. real-time (Kafka, Flink, Spark Streaming).

---

### Q10.5 How would you define an event tracking / instrumentation plan?

> "Start from the questions we need to answer, then define events using an `object_action` naming convention (e.g., `report_exported`), with properties (user_id, account_id, plan, platform, source). Maintain a tracking plan document, validate events in QA, govern the schema, and avoid PII in event properties. Tools: Segment, Amplitude, Mixpanel, GA4, or in-house via Kafka → warehouse."

---

### Q10.6 What's observability? Logs vs. metrics vs. traces?

> - **Logs:** Detailed event records (debugging).
> - **Metrics:** Numeric time-series (CPU, latency, error rate) for dashboards and alerts.
> - **Traces:** A request's path across services (distributed tracing) for finding bottlenecks.
> Tools: Datadog, Grafana/Prometheus, New Relic, OpenTelemetry, Splunk.

---

### Q10.7 How do you think about cloud cost as a PM?

> "Cost is a product metric, especially for AI and data-heavy features. I track unit economics (cost per transaction / per active user / per AI query), work with engineering on optimizations (caching, right-sizing, reserved instances, tiered storage, model routing), and factor cost-to-serve into pricing and packaging decisions."

---

## 11. AI / ML Product Management

> Very high-frequency topic in 2025–2026 interviews. Even non-AI roles ask: *"How would you use AI to improve this product?"*

### Q11.1 How is managing an AI/ML product different from a traditional product?

> 1. **Probabilistic, not deterministic:** Outputs can be wrong, so design for error (confidence, fallbacks, human-in-the-loop, undo).
> 2. **Data is the product:** Quality, coverage and labeling drive performance.
> 3. **Evaluation is a core product artifact:** Offline evals, golden datasets, online metrics.
> 4. **Experimental timeline:** Research uncertainty, so plan in stages and set expectations.
> 5. **Ongoing maintenance:** Model drift, retraining, monitoring.
> 6. **Cost & latency:** Inference costs scale with usage; this affects pricing.
> 7. **Trust, safety & ethics:** Bias, hallucination, privacy, explainability, regulation (e.g., the EU AI Act).

---

### Q11.2 When should (and shouldn't) you use AI/ML?

> **Use when:** The problem involves patterns too complex for rules, there's sufficient data, some error is tolerable, and personalization/scale benefits exist.
> **Avoid when:** Simple rules work, it needs 100% accuracy with no fallback, data is scarce, explainability is legally required and the model can't provide it, or the cost outweighs the value.
> "I always ask: what's the baseline without ML? Often a heuristic gets 80% of the value."

---

### Q11.3 Explain precision vs. recall. When would you prioritize each?

> - **Precision:** Of the items predicted positive, how many were correct? (Avoid false positives.)
> - **Recall:** Of actual positives, how many did we catch? (Avoid false negatives.)
> - **Prioritize precision:** Spam filter (don't hide important emails), content recommendations, auto-actions.
> - **Prioritize recall:** Fraud detection, cancer screening, security threats (missing one is costly).
> - **F1 score:** Harmonic mean of the two. **Threshold tuning is a product decision**, based on the business cost of each error type.

---

### Q11.4 What are LLMs, RAG, fine-tuning and prompt engineering? When to use each?

> - **Prompt engineering:** Instructions + examples in the prompt. Cheapest, fastest; always start here.
> - **RAG (Retrieval-Augmented Generation):** Retrieve relevant documents (via embeddings/vector search) and pass them to the LLM as context. Best for proprietary/up-to-date knowledge, citations, and reducing hallucination.
> - **Fine-tuning:** Train the model further on your examples. Best for consistent style/format, domain-specific behavior, or smaller/cheaper models; needs quality data and maintenance.
> - **Agents / tool use:** The LLM calls tools/APIs and takes multi-step actions. Powerful, but needs guardrails, permissions and evaluation of whole trajectories.
> **Order of operations:** Prompting → RAG → fine-tuning (only if needed).

---

### Q11.5 How do you evaluate an LLM feature?

> - **Offline:** A golden dataset of representative + edge-case inputs; metrics such as accuracy, groundedness/faithfulness, relevance, format compliance, safety; human ratings; LLM-as-judge (calibrated against humans).
> - **Online:** Acceptance rate, edit rate, thumbs up/down, task completion, retention of AI users, escalation rate.
> - **Operational:** Latency (time-to-first-token), cost per request, error/timeout rates.
> - **Safety:** Jailbreak/red-team tests, PII leakage, toxicity, bias.
> - Run evals in CI so every prompt/model change is regression-tested.

---

### Q11.6 How do you handle hallucinations?

> Ground the answer with RAG + citations; constrain the output (structured outputs, schemas); instruct the model to say "I don't know"; use confidence thresholds and routing to humans; apply verification steps (checking against sources/tools); set UX expectations (labels, easy feedback, editability); and keep monitoring with evals.

---

### Q11.7 How would you add AI to [our product]?

> **Framework:**
> 1. Find high-friction, high-frequency user tasks (support logs, analytics).
> 2. Classify the AI opportunity type: *generate* (drafts), *summarize*, *search/answer*, *classify/route*, *predict*, *automate/agent*.
> 3. Pick based on value × feasibility (data available, error tolerance) × cost.
> 4. MVP with human-in-the-loop; measure; expand automation as trust grows.
> **Example (project management tool):** "AI meeting notes → automatically create tasks with owners. Start with suggestions users confirm; measure acceptance rate; move to auto-create for high-confidence cases."

---

### Q11.8 What is model drift? How do you manage it?

> "Data drift: input distribution changes (new user behavior). Concept drift: the relationship between inputs and outputs changes (fraud patterns evolve). Manage it with monitoring (input distributions, prediction distributions, outcome metrics), alerts, scheduled or triggered retraining, and champion/challenger model testing."

---

### Q11.9 Build vs. buy for AI: use a foundation model API or train your own?

> "Default to foundation model APIs for speed and quality. Consider open-source/self-hosted or custom models when: costs at scale are high, data residency/privacy requires it, latency needs are strict, or domain specialization creates a moat. Use an abstraction layer (an LLM gateway) to stay model-agnostic and route between models by cost/quality."

---

### Q11.10 What are responsible AI considerations?

> Fairness/bias testing across groups, transparency (disclose AI use, explain decisions where needed), privacy (data minimization, no training on customer data without consent), safety guardrails, human oversight for high-stakes decisions, accountability (audit logs), and regulatory compliance (EU AI Act risk tiers, sector rules).

---

### Q11.11 How do you price AI features?

> Options: include in existing tiers (drives adoption/retention), a premium add-on (per seat), usage-based (credits/tokens/tasks), or outcome-based (per resolved ticket). "Model the cost-to-serve per user, set usage limits/fair use, and align price with the value unit the customer recognizes."

---

## 12. Security, Privacy & Compliance

### Q12.1 How do you build security into the product lifecycle?

> "Shift left: threat modeling at design time, security requirements in PRDs, secure coding standards, automated scanning (SAST/DAST, dependency scanning), penetration tests before major launches, a bug bounty, and incident response plans. Principles: least privilege, defense in depth, encryption in transit (TLS) and at rest, secrets management, audit logging."

---

### Q12.2 Name common security vulnerabilities (OWASP Top 10).

> Broken access control, cryptographic failures, injection (SQL injection, XSS), insecure design, security misconfiguration, vulnerable/outdated components, authentication failures, data integrity failures, logging/monitoring failures, server-side request forgery (SSRF). **For AI products:** prompt injection, data leakage, insecure tool use by agents.

---

### Q12.3 What compliance frameworks should a TPM know?

> - **GDPR (EU) / CCPA/CPRA (California) / DPDP Act (India):** Consent, data subject rights (access, deletion), data minimization, breach notification.
> - **SOC 2 (Type I/II):** Security controls audit; a B2B SaaS sales requirement.
> - **ISO 27001:** Information security management.
> - **HIPAA:** US health data.
> - **PCI-DSS:** Card payment data.
> - **EU AI Act:** Risk-based AI regulation.
> "As a PM, compliance often unblocks enterprise revenue. I treat it as a product capability (audit logs, data residency, retention controls, admin controls)."

---

### Q12.4 How do you balance security and user experience?

> "Use risk-based friction: low-risk actions stay smooth; high-risk ones get step-up authentication (e.g., MFA on new device or large transfer). Use passkeys/SSO to improve both security and UX. Measure both: conversion and fraud/account-takeover rates."

---

## 13. Agile, SDLC & Delivery

### Q13.1 Explain Agile, Scrum and Kanban.

> - **Agile:** Iterative delivery, customer feedback, adapting to change.
> - **Scrum:** Time-boxed sprints (1–4 weeks); roles: Product Owner, Scrum Master, Dev Team; ceremonies: sprint planning, daily standup, sprint review, retrospective, backlog refinement; artifacts: product backlog, sprint backlog, increment.
> - **Kanban:** Continuous flow, WIP limits, a visual board; metrics: cycle time, throughput. Good for ops, support and platform teams with interrupt-driven work.
> - **SAFe / scaled agile:** Program increments (PI planning) for large organizations.

---

### Q13.2 What's the PM's role in Scrum ceremonies?

> - **Backlog refinement:** Bring well-defined, prioritized stories with acceptance criteria.
> - **Sprint planning:** Explain the *why* and the sprint goal; negotiate scope.
> - **Standup:** Listen, unblock, clarify (don't micromanage).
> - **Sprint review/demo:** Gather stakeholder feedback.
> - **Retro:** Participate as a team member; improve process.

---

### Q13.3 What's an epic, user story, task, story points and velocity?

> - **Epic:** A large body of work (multiple sprints).
> - **User story:** A small user-valued slice (fits in a sprint; INVEST: Independent, Negotiable, Valuable, Estimable, Small, Testable).
> - **Task:** A technical sub-step.
> - **Story points:** A relative estimate of effort and complexity (Fibonacci).
> - **Velocity:** Points completed per sprint, used for forecasting, **never for comparing teams.**
> - **Definition of Ready / Done:** Agreed criteria before starting / to call something complete (code reviewed, tested, documented, deployed behind a flag).

---

### Q13.4 How do you write a good user story? Give an example.

> **Story:** *As a workspace admin, I want to bulk-invite users via CSV so that I can onboard my team in minutes instead of hours.*
> **Acceptance criteria:**
> - Given a valid CSV (≤ 1,000 rows) with email and role, when I upload it, then invites are sent and a summary shows success/failure counts.
> - Given rows with invalid emails, when I upload, then those rows are flagged with reasons and the valid rows still process.
> - Given a seat limit, when the CSV exceeds available seats, then I'm warned before sending.
> **Non-functional:** Processing ≤ 30s for 1,000 rows; audit log entry created.

---

### Q13.5 What testing types should a TPM know?

> Unit, integration, end-to-end, regression, performance/load/stress, security, UAT (user acceptance), A/B, canary, chaos engineering. Release strategies: blue-green deployment, canary releases, feature flags, dark launches.

---

### Q13.6 Waterfall vs. Agile: when would Waterfall make sense?

> "When requirements are fixed and well understood, change is expensive (hardware, regulated systems, fixed-bid contracts), or there are strict sequential compliance gates. Even then, I'd use iterative practices within phases."

---

## 14. Stakeholder Management & Leadership

### Q14.1 How do you manage stakeholders?

> 1. **Map them:** Power/interest grid (manage closely, keep satisfied, keep informed, monitor).
> 2. **Understand their goals and incentives.**
> 3. **Communicate on a rhythm:** Weekly updates, monthly reviews, roadmap reviews.
> 4. **No surprises:** Share bad news early, with options.
> 5. **Clarify decision rights:** RACI/DACI (Driver, Approver, Contributors, Informed).

---

### Q14.2 How do you work with engineering, design, sales, marketing and support?

> - **Engineering:** Share context early, involve them in discovery, respect estimates, protect focus, own trade-offs together.
> - **Design:** Co-own problem framing; give feedback against user goals, not personal taste.
> - **Sales:** A feedback loop on deal blockers; enablement; honest roadmap commitments (no vaporware).
> - **Marketing:** Positioning, launch tiers, customer stories.
> - **Support/CS:** Ticket trends as discovery data, release readiness, escalation paths.

---

### Q14.3 How do you handle a conflict between two senior stakeholders?

> "Get each to state their goals and constraints separately, find shared objectives, lay out options with data and trade-offs in one doc, and propose a recommendation. If they still disagree, escalate together to the common decision-maker with a clear decision framing, not as a complaint. Then commit and communicate."

---

### Q14.4 How do you communicate a roadmap change or delay to executives and customers?

> "Lead with the bottom line, then the reason, the impact, the options considered and the new plan. For customers: be honest, give a revised timeline with confidence levels, and offer interim workarounds. Never overpromise to soften bad news."

---

### Q14.5 How do you motivate a team when you're not their manager?

> "Connect them to the customer (share calls, quotes, usage data), give context on why work matters, celebrate impact (not just shipping), give autonomy over solutions, remove blockers, and give credit publicly."

---

### Q14.6 How do you onboard into a new product in your first 30/60/90 days?

> - **30 days: Learn.** 1:1s with the team and stakeholders, customer calls, product deep-dive, data review, architecture walkthrough, understand OKRs. Score small quick wins.
> - **60 days: Diagnose & align.** Synthesize insights, identify the biggest opportunities and problems, propose priorities, build trust.
> - **90 days: Drive.** A refined strategy/roadmap agreed with stakeholders; ship meaningful improvements; set up metrics/dashboards and rituals.

---

## 15. Go-To-Market, Pricing & Business Acumen

### Q15.1 What are the key SaaS business metrics?

> - **ARR/MRR:** Recurring revenue.
> - **NRR (Net Revenue Retention):** (Start ARR + expansion − contraction − churn) / Start ARR. >100% means growth from existing customers; best-in-class is >120%.
> - **GRR (Gross Revenue Retention):** Excludes expansion; shows churn health.
> - **CAC:** Customer acquisition cost. **LTV:** Customer lifetime value. **LTV:CAC ≥ 3:1** is healthy.
> - **CAC payback period:** Months to recover CAC (<12–18 months is good).
> - **Churn (logo & revenue), ARPU/ACV, gross margin, Rule of 40** (growth % + profit margin % ≥ 40).

---

### Q15.2 How would you price a new product?

> 1. **Value-based:** What is it worth to the customer (time/money saved)?
> 2. **Competitive benchmark.**
> 3. **Cost floor:** Cost-to-serve (critical for AI/infrastructure).
> 4. **Value metric:** What scales with value: seats, usage (API calls, GB), outcomes.
> 5. **Packaging:** Good/better/best tiers; free tier or trial (PLG).
> 6. **Validate:** Customer interviews (Van Westendorp pricing survey), test with new cohorts.

---

### Q15.3 Product-led growth (PLG) vs. sales-led growth?

> - **PLG:** The product drives acquisition/conversion (free trial/freemium, self-serve, viral loops). Examples: Slack, Figma, Notion.
> - **Sales-led:** High ACV, complex procurement, outbound sales. Examples: SAP, Workday.
> - **Hybrid (product-led sales):** Self-serve adoption + sales for enterprise expansion, using product-qualified leads (PQLs).

---

### Q15.4 How do you position a product? What's a launch tier?

> **Positioning:** For [target customer] who [need], [Product] is a [category] that [key benefit]. Unlike [alternative], we [differentiator].
> **Launch tiers:** Tier 1 (major: press, events, full campaign), Tier 2 (notable: blog, email, sales enablement), Tier 3 (minor: release notes, in-app).

---

### Q15.5 What's the difference between TAM, SAM and SOM?

> - **TAM:** Total market demand.
> - **SAM:** The portion your product/business model can serve.
> - **SOM:** The realistic share you can capture near-term.

---

## 16. Estimation / Guesstimates

> **Approach:** Clarify → choose top-down or bottom-up → break into factors → state assumptions → calculate → sanity-check.

### Q16.1 How many API requests per second does a food-delivery app handle at peak?

> - Assume 10M daily active users; 20% place an order on a given day = 2M orders/day.
> - Each order session ≈ 50 API calls (browse, search, menu, cart, payment, tracking polls) → 100M calls; add non-ordering browsing sessions (8M × 15 calls = 120M). Total ≈ 220M calls/day.
> - Average: 220M / 86,400 ≈ 2,500 RPS.
> - Peak (dinner rush, ~3–4× average) ≈ **8,000–10,000 RPS.**
> - **Sanity check & product angle:** Tracking polls dominate, so switching to WebSockets/push could cut load significantly.

---

### Q16.2 How much storage does a photo-sharing app need per year?

> - 100M DAU, 10% upload 2 photos/day = 20M photos/day.
> - Average 2MB original + ~1MB for thumbnails/resized versions ≈ 3MB.
> - 20M × 3MB = 60TB/day → ~22PB/year (plus replication ×3 ≈ 66PB).
> - **Product/tech angle:** Compression (WebP/AVIF), tiered storage (hot → cold), deduplication.

---

### Q16.3 Estimate the market size for an AI coding assistant in your country.

> - Professional developers: [N] (e.g., India ~5–6M; US ~4–5M).
> - Addressable (working in companies that allow AI tools): ~60%.
> - Price: ~$20/user/month = $240/year.
> - TAM ≈ developers × addressable % × annual price. (e.g., 5M × 0.6 × $240 ≈ $720M/year.)
> - Add enterprise premium tiers and usage-based agent work for upside.

---

### Q16.4 How many engineers would you need to build [X]?

> "Break the scope into components, estimate each with engineering (t-shirt sizes → weeks), add integration/testing (~30%), and add buffer for uncertainty. Ask about existing reusable components. Give a range and the key assumptions, and highlight what would change the estimate."

---

## 17. Case Studies (Full Walkthroughs)

### Case 17.1 Engagement dropped for a B2B dashboard product after a redesign.

> 1. **Clarify:** Which metric (DAU, sessions, time-in-product)? When? All customers or segments?
> 2. **Validate data:** Did event names change with the redesign? (Common!)
> 3. **Segment:** Power users vs. casual users; roles; browser; account size.
> 4. **Hypotheses:** Key features moved or became harder to find; performance regression (heavier frontend); workflows broken for power users; *or* positive: users now complete tasks faster (time-in-product fell, but task success rose).
> 5. **Investigate:** Funnel analysis for core tasks, session recordings, support tickets, performance metrics (page load), customer interviews.
> 6. **Act:** Fix discoverability, offer a temporary "classic view" toggle for power users, fix performance, and communicate changes in-app.
> 7. **Prevent:** Staged rollouts with holdouts for future redesigns; task-success metrics instead of time-in-product.

---

### Case 17.2 You're the PM for an internal CI/CD platform. Developers complain builds are slow. What do you do?

> - **Quantify:** p50/p95 build times, queue time vs. execution time, by repo/team; developer survey.
> - **Root causes:** Queue time (runner capacity), no caching of dependencies, monolithic test suites, flaky tests causing reruns.
> - **Solutions by ROI:** Auto-scaling runners (fast win), dependency/build caching, test parallelization and selective testing (only affected modules), flaky test quarantine.
> - **Metrics:** Median build time, queue time, % of builds under 10 min, flaky rate, developer satisfaction; business link: lead time for changes (DORA).
> - **Rollout:** Pilot with 2 heavy-usage teams, then a broad rollout.

---

### Case 17.3 Your company wants to launch a public API. Walk me through how you'd do it.

> 1. **Why:** Strategic goals: ecosystem, integrations, enterprise requirements, new revenue.
> 2. **Who:** Partner developers, customers' internal developers, ISVs.
> 3. **Discovery:** Top use cases from customer requests and the sales pipeline.
> 4. **Scope v1:** The core resources covering the top 3 use cases; REST + webhooks; OAuth + API keys; rate limits; sandbox.
> 5. **Platform foundations:** API gateway, auth, versioning policy, docs portal, SDKs, monitoring.
> 6. **Beta:** 5–10 design partners; iterate on docs/DX.
> 7. **Launch:** Developer portal, pricing/limits per tier, partner program.
> 8. **Metrics:** Time-to-first-call, active integrations, API-driven retention lift, partner-sourced ARR, error rates.

---

### Case 17.4 Should we migrate from on-prem infrastructure to the cloud?

> - **Drivers:** Scalability, speed of delivery, cost model (CapEx → OpEx), reliability, talent, managed services (including AI).
> - **Concerns:** Migration cost/risk, data residency, vendor lock-in, egress costs, skills gap.
> - **Approach:** Assess workloads (the "6 Rs": rehost, replatform, refactor, repurchase, retire, retain); start with low-risk, high-value apps; build a landing zone (security, networking, IAM); migrate in waves; set up FinOps from day one.
> - **Metrics:** Infrastructure cost per transaction, deployment frequency, uptime, time to provision.

---

### Case 17.5 Design a feature to reduce churn for a subscription product.

> - **Diagnose churn:** Voluntary vs. involuntary (payment failures are often 20–40% of churn!), by cohort, plan, tenure; exit surveys.
> - **Solutions:**
>   - Involuntary: Smart payment retries, card updater, dunning emails.
>   - Early churn: Better onboarding to the "aha moment."
>   - Value-gap churn: Usage-based health scores → proactive CS outreach.
>   - Cancel flow: Pause option, downgrade offer, save offers (test carefully; avoid dark patterns).
> - **Metrics:** Monthly churn, save rate, recovered revenue, NRR; guardrail: CSAT, complaints.

---

## 18. Questions to Ask the Interviewer

**About the role:**
1. What does success look like in this role in the first 6–12 months?
2. What's the biggest challenge facing this product right now?
3. How technical is the day-to-day? How involved are PMs in architecture decisions?

**About the team & process:**
4. How do product, engineering and design collaborate here? Who owns which decisions?
5. How are roadmap priorities set, and how much autonomy does a PM have?
6. How do you balance tech debt against new features?

**About strategy & culture:**
7. How does this product connect to the company's overall strategy?
8. How is the company approaching AI in its products?
9. Can you share a recent product decision that didn't go as planned and what the team learned?
10. What do the best PMs here do differently?

---

## 19. Frameworks Cheat Sheet

| Need | Framework |
|---|---|
| Behavioral answers | **STAR** (+ Learning) |
| Product design | **CIRCLES**, user → pain → solution → metrics |
| Prioritization | **RICE**, **ICE**, **MoSCoW**, **Kano**, **WSJF / Cost of Delay**, Value vs. Effort |
| Metrics | **North Star + inputs + guardrails**, **AARRR**, **HEART** |
| Metric drop | Validate → internal/external → segment → break into parts → hypothesize |
| Strategy | **SWOT**, **Porter's Five Forces**, **Jobs-to-be-Done**, **3C** (Company, Customer, Competitor) |
| Discovery | **Opportunity Solution Tree**, assumption mapping, Lean Canvas |
| Decisions | **One-way vs. two-way doors**, **DACI / RACI** |
| Launch | Flags → dogfood → beta → % rollout → GA |
| System design | Requirements → scale → high-level → deep-dive → trade-offs → product angle |
| AI products | Baseline → data → eval set → MVP with human-in-the-loop → monitor drift/cost |
| Estimation | Clarify → top-down/bottom-up → assumptions → calculate → sanity-check |

---

## 20. Final Prep Checklist

- [ ] **Prepare 8–10 STAR stories** covering: success, failure, conflict, influence, prioritization, data-driven decision, ambiguity, crisis, customer obsession, leadership. Reuse each for multiple questions.
- [ ] **Quantify everything:** %, $, time saved, users affected.
- [ ] **Know your resume cold:** Every bullet point should have a story behind it.
- [ ] **Study the company's product:** Use it, find 2–3 improvement ideas, know competitors, read recent announcements and earnings/blog posts.
- [ ] **Practice out loud:** Mock interviews for product sense, metrics and system design.
- [ ] **Review technical basics:** APIs, databases, caching, scaling, cloud, CI/CD, security, AI/LLMs.
- [ ] **Practice SQL basics** (if the role is data-heavy).
- [ ] **Prepare your "Tell me about yourself"** (90 seconds) and "Why this company."
- [ ] **Prepare 3–5 thoughtful questions** for each interviewer.
- [ ] **During the interview:** Think aloud, clarify first, structure your answer, state assumptions, discuss trade-offs, summarize.
- [ ] **After:** Send a short thank-you note referencing a specific discussion point.

---

### Personal Story Bank Template (fill this in)

| # | Story Title | Situation | Action (your role) | Result (metrics) | Questions it answers |
|---|---|---|---|---|---|
| 1 | | | | | Proudest achievement, impact |
| 2 | | | | | Failure, learning |
| 3 | | | | | Conflict with engineering |
| 4 | | | | | Influence without authority |
| 5 | | | | | Prioritization / saying no |
| 6 | | | | | Data-driven decision |
| 7 | | | | | Ambiguity / incomplete data |
| 8 | | | | | Incident / crisis |
| 9 | | | | | Customer obsession |
| 10 | | | | | Technical trade-off decision |

---

**Good luck! 🚀** Remember: they're hiring someone they trust to make good decisions under uncertainty. Show clear thinking, customer focus, technical credibility and ownership.
