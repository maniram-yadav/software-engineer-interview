# Questions to Ask Your Interviewer
### SDE 2 · SDE 3 · Technical Program Manager · Program Manager · Solutions Architect

> **The goal:** Each question should show the interviewer **how you already think in the role**. A good question tells them what you care about, suggests you have done this job before, and gets them talking about their real problems. That conversation is where they start to picture you on the team.

---

## 1. Why your questions matter (and what interviewers listen for)

Interviewers often decide in the last 5–10 minutes. Your questions tell them:

| What they listen for | What a weak question shows | What a strong question shows |
|---|---|---|
| **Seniority** | "What tech stack do you use?" | "How do you decide when to pay down tech debt versus ship features?" |
| **Ownership** | "What would my tasks be?" | "What would you want me to own outright by month six?" |
| **Business sense** | "Is the company doing well?" | "Which metric does this team move, and how does leadership judge it?" |
| **Self-awareness** | "Did I do OK?" | "Is there anything in my background you'd like me to clarify?" |
| **Interest in the role** | General questions you could Google | Questions that use what *they* told you earlier in the interview |

### The 4 rules for high-impact questions
1. **Anchor it:** Tie it to something said in the interview: *"You mentioned the migration to event-driven services. How is that going?"*
2. **Show your lens:** Start with a short statement of how you work, then ask. *"In my last role I set up SLOs before scaling a service. How does this team define reliability?"*
3. **Ask about problems, not perks:** Ask about challenges, trade-offs, failures and success metrics.
4. **Follow up:** Their answer is your chance to say how you'd approach it, in 1–2 sentences. Don't pitch hard.

---

## 2. The "Perspective + Question" formula ⭐

This is the technique with the most effect. Don't ask a bare question. Put your view in front of it:

> **[Brief experience or belief] + [Open question about their reality]**

| Bare question | Perspective + Question |
|---|---|
| "Do you do code reviews?" | "I've found code reviews work best as design checks rather than style checks. What role do reviews play here, and how long do they usually take?" |
| "How do you handle risks?" | "On my last program I kept a weekly-reviewed risk register tied to milestone dates, and it surfaced a vendor delay six weeks early. How do programs here surface risk before it becomes a fire?" |
| "Do you work with customers?" | "I usually start an architecture engagement by mapping the customer's business KPIs before touching services. How early do SAs get involved in the customer's business conversation here?" |

Keep the lead-in **under 20 seconds**. It adds context and shouldn't turn into a monologue.

---

## 3. Questions for every role

Use 1–2 of these, plus your role-specific questions.

### About success and expectations
- "What would make you say, six months from now, *'hiring this person was a great decision'*?"
- "What does a strong first 30/60/90 days look like in this role?"
- "What is the biggest problem you hope this hire solves?"
- "What separates people who are good in this role from people who are exceptional?"

### About the team and its challenges
- "What's the team's biggest challenge right now that isn't on the job description?"
- "What is the team especially good at, and where do you feel you're stretched?"
- "What's something the team tried recently that didn't work, and what did you learn?"

### About culture and how decisions get made
- "How are disagreements settled here? Can you give me a recent example?"
- "How does the team balance speed and quality when they conflict?"
- "How is feedback given, both formally and day to day?"

### Closing questions (always ask one)
- "Based on our conversation, is there anything about my background or experience that gives you pause? I'd value the chance to address it."
- "What are the next steps, and is there anything else I can share to help your decision?"

> 💡 The "gives you pause" question is the **most valuable closing question there is**. It lets you answer an objection before the debrief, where you can't. Ask it calmly and confidently, and don't sound anxious.

---

## 4. SDE 2 (mid-level engineer)

**What they want to see:** You deliver on your own, write quality code, learn fast, take ownership of features, and are growing toward system-level thinking.

### Engineering practices
- "What does the path from a merged PR to production look like here? How long does it take, and how confident is the team in it?"
- "How are code reviews done? Is the focus on correctness, design or knowledge sharing?"
- "What's the test strategy: unit, integration, contract tests? Where are the gaps today?"
- "How is on-call set up, and what has the team done to reduce operational load?"

### Ownership and impact
- "Could an SDE 2 own a feature end to end here, from design doc to launch to metrics? Can you give an example of someone who did?"
- "What's the most interesting technical problem the team solved in the last six months?"
- "How much input do engineers have in the roadmap, compared with getting requirements handed to them?"

### Growth (show ambition, not entitlement)
- "What separates an SDE 2 who gets promoted to SDE 3 here from one who doesn't?"
- "Which skills do your strongest engineers have that you'd want me to build in my first year?"
- "Are there design reviews or architecture forums where mid-level engineers can take part and learn?"

### Tech debt and quality
- "What's one area of the codebase the team would rewrite if it had time? What's holding that back?"

**Example with impact:**
> "In my current role I cut our build time by about 40% by parallelizing test suites, mostly because it was slowing everyone down. Are there developer-productivity pain points like that here that an engineer could pick up?"

---

## 5. SDE 3 (senior engineer)

**What they want to see:** Technical leadership, sound architecture judgment, influence across teams, mentoring, handling ambiguity, and business impact.

### Architecture and technical strategy
- "What are the 1–2 biggest architectural decisions the team will face in the next year?"
- "Where is the current architecture under the most strain: scale, reliability, cost or developer speed?"
- "How are big technical decisions made and recorded? Design docs, ADRs, architecture reviews?"
- "When a senior engineer disagrees with a direction set by a principal engineer or by leadership, what does a healthy pushback look like here?"
- "How do you trade off build versus buy, and what's a recent example?"

### Scope and influence
- "What's the expected scope for an SDE 3: one service, one team, or influence across teams?"
- "Can you describe a senior engineer here who you think is excellent? What do they do that others don't?"
- "How much of this role is hands-on coding compared with design, review and mentoring? Is that balance changing?"
- "Which cross-team dependencies slow the team down most today?"

### Operational excellence
- "What's your current availability or latency target, and how often do you miss it?"
- "Tell me about a recent major incident. What did the post-mortem change?"
- "How is engineering health measured: deployment frequency, change failure rate, MTTR?"

### People and mentoring
- "What's the team's seniority mix, and how do you expect a senior engineer to help junior engineers grow?"
- "Is there a technical vision for the team? Who owns it, and how would an SDE 3 contribute?"

### Business connection
- "Which business metric does this team move most directly? How do engineers see that impact?"

**Examples with impact:**
> "In my last role I led the move from a monolith to around 12 services. The hardest part wasn't the technology. It was getting five teams to agree on data ownership. Do you see similar alignment problems on the roadmap here?"

> "I tend to write a one-page design doc even for medium-sized changes, because it heads off arguments in code review. How heavy or light is design-doc culture here?"

---

## 6. Technical Program Manager (TPM)

**What they want to see:** Technical depth, managing cross-team dependencies, communicating risk, influence without authority, driving execution, and judgment about trade-offs.

### Program landscape
- "What are the 2–3 most critical programs this TPM would own, and which one is the riskiest right now?"
- "How many engineering teams does a typical program here span? Where do dependencies usually break down?"
- "Is this role tied to one product area or a cross-org platform program?"

### Execution and process
- "How are roadmaps and commitments set? Top-down dates, bottom-up estimates, or a negotiation?"
- "What does program reporting look like today: weekly status, dashboards, executive reviews? What would you change about it?"
- "How do you tell 'on track' from 'green but actually red' here?"
- "What tools and rituals do teams use: Jira, OKRs, quarterly planning? How standardized are they?"

### Technical depth
- "How technical are TPMs expected to be here? Would I be in design reviews and making trade-offs in architecture discussions?"
- "Can you describe a recent time a TPM changed a technical direction, for example by catching a scaling or integration risk early?"

### Influence and stakeholders
- "Who are the key stakeholders for this role, and where do their priorities conflict?"
- "When two teams disagree on priorities and both have VP backing, how does that get escalated and settled?"
- "How do engineering managers view TPMs here: as partners, coordinators or overhead? What would change that view?"

### Success measures
- "How is a TPM's impact judged: dates hit, risks retired, process improvements, business outcomes?"
- "Tell me about a program that failed or slipped badly. What did the organization learn?"

**Examples with impact:**
> "On my last program I mapped the dependency graph across 9 teams in the first two weeks and found that two teams were each waiting on the other. It moved the critical path by a month. How visible are cross-team dependencies here today?"

> "I try to report risk as 'decision needed by X date, or impact Y' instead of a color. How do your executives like to receive bad news?"

---

## 7. Program Manager (non-technical or business-focused)

**What they want to see:** Organizational skill, stakeholder management, communication, focus on outcomes, change management, and judgment about resources and budget.

### Scope and outcomes
- "What business outcome is this program meant to deliver, and how will we know it worked?"
- "Is the program already running, or would I be setting it up from scratch: charter, governance, metrics?"
- "What's the program's budget or resourcing model, and who has authority to make trade-offs?"

### Stakeholders and governance
- "Who is the executive sponsor, and how involved are they?"
- "Which stakeholder group is hardest to align, and why?"
- "How are decisions recorded and communicated across functions?"

### Change management and adoption
- "When this program delivers, who has to change how they work? How have past changes been received?"
- "What has gone wrong in past programs of this size here?"

### Process maturity
- "How mature is program management here? Is there a PMO, standard templates or a shared playbook, or does each PM build their own?"
- "What would you want me to standardize or improve across programs?"

**Example with impact:**
> "I've learned that most program failures are adoption failures, not delivery failures, so I plan change management from day one. Who are the end users of this program, and how involved are they now?"

---

## 8. Solutions Architect (SA)

**What they want to see:** Mixed technical and customer skills, business-value framing, trusted-advisor behavior, solution design under constraints, and (in pre-sales roles) contribution to revenue.

### Role clarity
- "Is this role mainly pre-sales, post-sales or delivery? What share of time goes to each?"
- "How are SAs aligned: by industry, by region, by account or by technology specialty?"
- "What's the typical engagement: a quick proof of concept, a multi-month design, or long-term advisory?"

### Customers and business
- "Who is the typical customer, and what problem are they usually trying to solve when they come to you?"
- "What objections or technical blockers come up most in deals today?"
- "How is SA success measured: revenue influenced, technical win rate, customer adoption, consumption growth?"
- "Can you tell me about a recent deal where the SA's architecture was the deciding factor?"

### Working with others
- "How do SAs work with account executives, product teams and professional services?"
- "How does customer feedback from SAs reach the product roadmap? Is there a formal loop?"
- "When a customer needs a feature the product doesn't have, how do SAs handle it?"

### Technical depth and growth
- "How much hands-on building is expected: reference architectures, demos, proofs of concept, code samples?"
- "How do SAs keep their technical skills current, through certifications, internal enablement or specialist communities?"
- "Do SAs create reusable assets such as reference architectures, blogs or talks, and does that count toward performance?"

**Examples with impact:**
> "I usually open a customer engagement by asking which business KPI they're accountable for, then work back to architecture. The design lands better because it's tied to their numbers. Is that kind of value-first conversation how SAs work here, or is it more requirements-driven?"

> "In one engagement I found the customer's real constraint was its compliance team, not scale. Changing the design for data residency won the deal. How often are non-functional constraints like compliance the real deciders for your customers?"

---

## 9. Tailor questions to **who** is interviewing you

| Interviewer | What they care about | Best questions to ask |
|---|---|---|
| **Recruiter** | Fit, logistics, process | "What made the last successful hire for this role stand out?" · "What's the timeline, and what will the panel focus on?" |
| **Hiring manager** | Will you solve their problem? Are you easy to manage? | "What's the biggest problem you hope this hire solves?" · "How do you like to work with your direct reports?" · "Is there anything that gives you pause about my background?" |
| **Peer engineer / TPM** | Would I want to work with you? | "What's a typical week like for you?" · "What do you wish you'd known when you joined?" · "What's the most annoying part of the dev process?" |
| **Senior engineer / principal** | Technical judgment | "What's the hardest technical trade-off the team made this year?" · "Where do you see the architecture in two years?" |
| **Skip-level / director** | Strategy, long-term value | "How does this team's work connect to the org's top priorities next year?" · "What would change your investment in this team?" |
| **Bar raiser / cross-team interviewer** | Raising the bar, values fit | "How does this team show [company value] day to day?" · "What do you see high performers here doing differently?" |
| **Customer-facing leader (SA)** | Revenue, customer trust | "What does a 'trusted advisor' look like to your top customers?" |

---

## 10. Questions to ask **during** the interview

Asking smart clarifying questions *during* technical rounds is a hiring signal in its own right.

### Coding round (SDE 2 / SDE 3)
- "What is the expected input size? Should I optimize for time or memory?"
- "Can the input contain nulls, duplicates or negative values? Is it sorted?"
- "Should I handle invalid input, or can I assume it's well-formed?"
- "I'll start with a brute-force approach and then optimize. Does that work for you?"
- "Would you like me to write tests or walk through edge cases at the end?"

### System design (SDE 3 / SA / TPM)
- "Who are the users, and what are the core use cases? Should I focus on read or write?"
- "What scale should I design for: daily active users, QPS, data volume, growth rate?"
- "What are the latency and availability targets? Is strong consistency needed, or is eventual consistency OK?"
- "Are there constraints I should know about, such as an existing stack, budget, compliance or regions?"
- "Should I go deep on a particular component, or keep it broad?"

### Program or scenario questions (TPM / PM)
- "What's the business driver here: revenue, compliance, cost or customer satisfaction?"
- "Is the deadline fixed, or is the scope negotiable?"
- "Who has the final say on trade-offs in this scenario?"
- "What resources and teams are available? Are any shared with other programs?"

### Behavioral questions
- "Would you like me to focus on the technical details or on the stakeholder side of this story?"
- (After your answer) "Would you like me to go deeper into any part of that?"

---

## 11. Questions to **avoid**

| ❌ Avoid | Why | ✅ Ask instead |
|---|---|---|
| "What does your company do?" | Shows no preparation | "I read about your launch of X. How has it changed the team's priorities?" |
| "How much vacation do I get?" (early rounds) | Sounds like perks matter more than impact | Save it for the recruiter or the offer stage |
| "How soon can I be promoted?" | Sounds entitled | "What does growth to the next level look like here?" |
| "Did I get the job?" / "How did I do?" | Puts the interviewer in an awkward spot | "Is there anything I can clarify about my experience?" |
| "Can I work from home all the time?" (early) | A deal-breaker question too soon | Ask the recruiter first: "What's the team's working model?" |
| Yes/no questions | Kill the conversation | Open questions: "How…", "What…", "Tell me about…" |
| Nothing at all ("No, I'm good") | Signals low interest | Always prepare at least **3 questions** |

---

## 12. Strategy and delivery tips

1. **Prepare 8–10, ask 2–3 per interviewer.** Rotate them so each panel member hears different questions. In the debrief, they'll compare notes.
2. **Ask the same key question to several interviewers** (for example, "What's the team's biggest challenge?"). Matching answers show you what's true. Different answers tell you something too.
3. **Take brief notes** on their answers. It shows respect and helps your thank-you note.
4. **Use their answer to show your value:** *"That's interesting. I faced something similar when… and what worked was…"* Keep it to 2–3 sentences.
5. **Watch the clock.** If 5 minutes are left, ask your single best question plus the closing "any concerns?" question.
6. **Research beforehand:** engineering blog, recent launches, earnings calls (for public companies), the interviewer's LinkedIn, and the team's product. One researched question beats five generic ones.
7. **Match the interviewer's energy:** strategic with executives, tactical with peers.
8. **Thank-you note within 24 hours:** mention one specific thing from their answer to your question. *"I enjoyed hearing about the dependency challenges on the payments migration. It's exactly the kind of problem I like solving."*

---

## 13. Quick cheat sheet: top 3 per role

| Role | #1 | #2 | #3 |
|---|---|---|---|
| **SDE 2** | "Could an SDE 2 own a feature end to end here? Can you give an example?" | "What does the path from PR to production look like, and how confident is the team in it?" | "What separates SDE 2s who grow to SDE 3 from those who don't?" |
| **SDE 3** | "What are the 1–2 biggest architectural decisions coming in the next year?" | "Where is the current architecture under the most strain?" | "What do your best senior engineers do that others don't?" |
| **TPM** | "Which critical program would I own, and what's its biggest risk right now?" | "How do you tell 'green' from 'green but actually red' here?" | "How do engineering teams view TPMs: as partners or overhead?" |
| **Program Manager** | "What business outcome does this program deliver, and how will we measure it?" | "Which stakeholder group is hardest to align, and why?" | "Who has to change how they work when this succeeds?" |
| **Solutions Architect** | "How is SA success measured: technical wins, revenue influenced, adoption?" | "What objections or blockers come up most in deals today?" | "Can you tell me about a deal where the SA's architecture was the deciding factor?" |
| **Every role (closing)** | "What would make this hire a great decision six months from now?" | "Is there anything in my background that gives you pause?" | "What are the next steps?" |

---

*Tip: Before each interview, copy the cheat sheet row for your role plus 2 universal questions onto a sticky note or your notepad. Then rewrite one question with the "Perspective + Question" formula using a real story from your own experience.*
