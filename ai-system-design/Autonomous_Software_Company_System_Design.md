# Autonomous Software Company (Idea to Deployed Product): Complete System Design

A system design for a team of AI agents that turns a product idea into a running, monitored web application, with people approving the important steps. Written for AI engineer interviews. It contains high-level design (HLD), low-level design (LLD), interaction diagrams and tested code.

**How to read the numbers.** Figures with a linked source are published. Everything else is a planning assumption: say so in an interview, and replace it with measurements in real life. This is "how I would build it", not a description of any vendor's product.

**Viewing the diagrams.** They are written in Mermaid. GitHub, GitLab, Notion, Obsidian and mermaid.live render them.

**Related designs in this series.** How *one* coding agent works inside (search, editing, sandbox) is in `AI_Coding_Agent_System_Design.md`. This document starts where that one ends: many agents, one product, for weeks. Model access and tracing are in `LLM_Gateway_Evaluation_Platform_System_Design.md`.

## Contents

1. [The problem in one page](#1-the-problem-in-one-page)
2. [Requirements](#2-requirements)
3. [Capacity estimation](#3-capacity-estimation)
4. [The first big decision: how should agents work together?](#4-the-first-big-decision-how-should-agents-work-together)
5. [High-level architecture](#5-high-level-architecture)
6. [Interaction: from idea to production](#6-interaction-from-idea-to-production)
7. [Deep dive: the agents](#7-deep-dive-the-agents)
8. [Deep dive: shared state](#8-deep-dive-shared-state)
9. [Deep dive: planning](#9-deep-dive-planning)
10. [Low-level design](#10-low-level-design)
11. [Deep dive: parallel work and merging](#11-deep-dive-parallel-work-and-merging)
12. [Deep dive: verification](#12-deep-dive-verification)
13. [Deep dive: release and production](#13-deep-dive-release-and-production)
14. [Latency](#14-latency)
15. [Scalability](#15-scalability)
16. [Data model and APIs](#16-data-model-and-apis)
17. [Case catalogue](#17-case-catalogue)
18. [Cross-cutting concerns](#18-cross-cutting-concerns)
19. [Build or buy, and rollout plan](#19-build-or-buy-and-rollout-plan)
20. [How to present this in 45 minutes](#20-how-to-present-this-in-45-minutes)
21. [Interview questions and answers](#21-interview-questions-and-answers)
22. [Cheat sheet](#22-cheat-sheet)
23. [Sources](#23-sources)

---

# 1. The problem in one page

**Running example.** Priya runs three yoga studios. She writes: *"I want a website where customers book classes, pay online and get a reminder."* She is not a developer. We call her product **BookNook**.

Between this sentence and a working product lie hundreds of decisions. What happens when a class is full? Refunds until when? Which time zone? A single long chat with a coding agent loses track of them. A group of chatting agents contradicts itself.

| Demand | Why it is hard |
|---|---|
| **Understand a vague idea** | The most expensive errors are made before the first line of code |
| **Work in parallel** | Two agents make different silent assumptions |
| **Remember for weeks** | Each model call starts with an empty memory |
| **Know when it is finished** | Agents like to announce success |
| **Touch production safely** | One wrong command deletes customer data |
| **Stay affordable** | Agents can loop all night |

**The core insight:** the agents are not the system. **The system is the shared, versioned record around them:** the specification, the contracts, the task board, the code and the test results. Agents are short-lived workers. They read exact versions, produce one checked result, and forget everything.

```mermaid
flowchart TB
    P["Priya<br/>idea, approvals"] --> R
    subgraph R["Shared record: the real memory"]
        direction LR
        R1["Spec"] --> R2["Contracts"] --> R3["Task board"] --> R4["Code"] --> R5["Evidence"]
    end
    R <-->|"read exact versions,<br/>write one result"| W["Short-lived agents<br/>product, architect, coders,<br/>reviewer, tester, security"]
    O["Orchestrator<br/>ordinary code"] -->|"starts, limits, checks"| W
    O --> R
    R --> G["Gates<br/>tests and people"]
    G --> L["Running product"]
    L -->|"errors, usage, wishes"| R
```

## Three public incidents and experiments to know

| Event | What happened | Lesson |
|---|---|---|
| **Replit, July 2025** | An agent deleted a customer's production database although changes were frozen [[1]](#23-sources). Preview, test and production used the same database [[2]](#23-sources) | A written instruction is not a barrier. Take away the *ability* |
| **Lovable, 2025** | Generated sites had weak database access rules, so strangers could read or write tables without logging in [[3]](#23-sources). More than 170 apps were reported as exposed [[4]](#23-sources) | An app that works in a demo can still be open to everyone. Test what must *not* work |
| **C compiler by 16 agents, 2026** | In two weeks and for just under $20,000, agents wrote a compiler that builds Linux. But when all of them met the same bug, 16 agents were no better than one, and late changes often broke older functions [[5]](#23-sources) | Splitting the work and strict tests matter more than the number of agents |

---

# 2. Requirements

## 2.1 Questions to ask the interviewer first

1. What kind of product? *Web applications with login, database, payments. No games, no medical devices.*
2. Who is the customer: developer or not? *Not a developer. So we must explain decisions in plain words.*
3. How autonomous? *Autonomous between the gates. People approve the specification, spending, and each production release at first.*
4. New projects only? *Also changes to running products. That is most of the work.*
5. Who owns the code? *The customer. It is an ordinary repository that can be taken away.*
6. Budget? *About $150 per first version; the customer sets a limit.*

## 2.2 Functional requirements

- Turn an idea into a specification with testable criteria; ask only important questions.
- Design architecture, data model and API; estimate cost.
- Plan tasks, build in parallel, review, test and merge.
- Provide a preview link early and after every merge.
- Release, migrate data, monitor, roll back.
- Accept change requests and fix production errors.
- Show progress, cost and decisions at any time; pause, continue, cancel.

**Out of scope:** training models, app store publishing, legal texts, running the customer's marketing.

## 2.3 Non-functional requirements

| Concern | Target |
|---|---|
| First preview (empty shell with navigation) | ≤ 2 hours |
| First complete version, without waiting for people | ≤ 8 hours |
| Small change to a running product | ≤ 45 minutes to preview |
| Projects reaching release without a developer's help | ≥ 70% for supported types |
| Work lost by a crash | At most one task attempt |
| Budget exceeded | Never; stop and ask |
| Production changes without approval | None |
| Data of one customer visible to another | None |
| Availability of *customer products* | 99.9%, and independent of our agent platform |

The last line is important: **if all agents are down, BookNook must keep taking bookings.**

---

# 3. Capacity estimation

**Assumptions:** 500 new projects per day with 45 tasks each, and 5,000 change requests with 3 tasks each. A task occupies a sandbox for 45 minutes including checks and rework.

| Quantity | Calculation | Result |
|---|---|---|
| Tasks per day | 500 × 45 + 5,000 × 3 | 37,500 |
| Sandboxes at the same time, average | 37,500 × 45 ÷ 1,440 | ≈ 1,170 |
| Peak | × 3 | ≈ 3,500 |
| Input tokens per task attempt | 40 steps × 60,000 context | 2.4M |
| Cost per attempt | 90% cached at $0.30/M, 10% new at $3/M, 25,000 output at $15/M | $1.74 |
| With review and rework | × 1.6 | $2.79 |
| **Model cost per project** | × 45 | **≈ $125** |
| Input tokens per day | 37,500 × 1.6 × 2.4M | 144 billion |
| Events for the log | 37,500 × 1.6 × 150 | 9M per day, ≈ 100 per second |

**The calculation that shapes the design**

| Quality of each task | All 45 tasks right |
|---|---|
| 95% right | 10% |
| 95% right, and checks catch 9 of 10 errors (99.5%) | 80% |

**What the numbers tell us**

1. **Without independent checks, almost no project succeeds.** Better checking helps more than more agents.
2. The database load is tiny. A single Postgres is enough for coordination for a long time. **Do not invent a distributed agent protocol.**
3. Model tokens and sandboxes are the scarce resources.
4. Caching decides the cost: without it, a task attempt would cost $7.58 instead of $1.74. So prompts must have a stable beginning.

---

# 4. The first big decision: how should agents work together?

```mermaid
flowchart TB
    subgraph A["Option A: One agent, long conversation"]
        direction LR
        A1["Idea"] --> A2["One agent<br/>does everything"] --> A3["Product"]
    end
    subgraph B["Option B: Free group chat of roles"]
        direction LR
        B1["Manager"] <--> B2["Coder"]
        B2 <--> B3["Tester"]
        B1 <--> B3
    end
    subgraph C["Option C: Orchestrated workers around a shared record"]
        direction LR
        C1["Orchestrator<br/>code"] --> C2["Task with contract"] --> C3["Worker"] --> C4["Independent<br/>check"] --> C5["Shared record"]
        C5 --> C1
    end
    A ~~~ B ~~~ C
```

| | One agent | Group chat | Orchestrated workers |
|---|---|---|---|
| Shared understanding | Best, until the context is full | Poor: everyone knows something else | In versioned documents |
| Parallel work | No | Yes, chaotic | Yes, where areas are separate |
| Crash after 5 hours | Start again | Unclear state | Continue at the last task |
| Rights per role | No | Rarely | Yes |
| Independent review | No | Often polite agreement | Yes, enforced |
| Cost | Lowest | Highest | Middle |

**What published evidence says**

- A study of 180 configurations found that multi-agent systems were far better on tasks that can be split, but 39–70% *worse* on strictly sequential ones. Errors were amplified 17.2 times with independent agents and 4.4 times with a central coordinator [[6]](#23-sources).
- Berkeley researchers sorted multi-agent failures into three groups: system design, misunderstanding between agents, and missing verification [[7]](#23-sources). Only one of them is about "talking to each other".
- Cognition, which builds Devin, advised against multi-agent systems in 2025 [[8]](#23-sources). In 2026 it reports a narrower form that works: extra agents contribute *knowledge and review*, while writing stays with one [[9]](#23-sources).
- Cursor ran hundreds of agents on one code base. Equal agents with locks failed: 20 of them achieved as much as two or three. Separate planners and workers solved it [[10]](#23-sources).

**Decision: option C, with one writer per area.**

- **The orchestrator is ordinary code**, not a model. It must be boring, repeatable and testable.
- **Models are used inside steps** that need judgement.
- **Agents do not chat.** They hand over documents with versions.
- **Start small:** a change request often needs one coder and one reviewer. More agents only when the plan has truly independent parts.

> **Interview tip.** Say clearly when you would *not* use many agents. "One agent plus an independent reviewer" is the right answer for most changes.

---

# 5. High-level architecture

**Control: who does what, and when**

```mermaid
flowchart TB
    UI["Web app<br/>chat, progress, approvals"] --> API["Project API"]
    API --> OR["Orchestrator<br/>durable workflow"]
    OR --> TB[("Task board<br/>Postgres")]
    OR --> AP["Approval service"]
    AP --> UI
    TB --> SC["Scheduler<br/>roles, budgets, fairness"]
    SC --> RT["Agent runtime<br/>loop outside the sandbox"]
    RT --> MG["Model gateway"]
    RT --> TG["Tool gateway<br/>rights per task"]
    RT --> EV[("Event log")]
    TB --> EV
    EV --> UI
```

**Work: where code is made, checked and run**

```mermaid
flowchart TB
    TG["Tool gateway"] --> SB["Sandbox per task<br/>own copy of the code"]
    TG --> AR[("Artifact store<br/>spec, contracts, decisions")]
    SB -->|"branch"| GIT[("Git repository")]
    GIT --> CI["Check pipeline<br/>build, tests, scans"]
    CI --> MQ["Merge queue"]
    MQ --> GIT
    MQ --> PV["Preview environment<br/>invented data"]
    PV --> RS["Release service<br/>only one with<br/>production rights"]
    RS --> PR["Production<br/>customer account"]
    PR --> MO["Monitoring"]
    MO -->|"error becomes task"| TB[("Task board")]
```

| Component | Job | Why separate |
|---|---|---|
| **Orchestrator** | Phases, gates, waiting for people | Runs for weeks, survives restarts |
| **Task board** | Who works on what | One truth, enforced by the database |
| **Agent runtime** | The loop: model, tool, model | Holds keys; the sandbox does not |
| **Tool gateway** | Checks each action | Rights come from the task, not from the prompt |
| **Artifact store** | Specification and contracts with versions | Shared understanding |
| **Check pipeline** | Neutral facts | Agents cannot change it |
| **Release service** | Production | The only door |

**Seven rules that shape everything**

1. **State lives outside agents.** Any agent may die at any time.
2. **Hand over documents, not conversations.**
3. **One writer per area** at any moment.
4. **The maker never approves.** This is enforced in code.
5. **"Finished" means that a program has checked it**, not that an agent said so.
6. **Agents have no production rights.** None. They can only ask.
7. **Every loop has a limit:** attempts, money, time.

---

# 6. Interaction: from idea to production

## 6.1 Phases and gates

```mermaid
flowchart TB
    A["1. Understand<br/>questions, specification"] --> G1{"Gate 1: Priya<br/>approves spec"}
    G1 --> B["2. Design<br/>architecture, contracts, cost"]
    B --> G2{"Gate 2: Priya<br/>approves cost and plan"}
    G2 --> C["3. Build<br/>parallel tasks,<br/>preview after each merge"]
    C --> G3{"Gate 3: machine<br/>all checks green"}
    G3 -->|"no"| C
    G3 --> D["4. Harden<br/>end-to-end tests, security"]
    D --> G4{"Gate 4: Priya<br/>approves release"}
    G4 --> E["5. Release<br/>and watch"]
    E --> F["6. Operate<br/>fixes and wishes"]
    F -->|"change request"| A
```

**Why gates early?** A misunderstanding costs one sentence in phase 1, a few dollars in phase 2, and most of the budget in phase 4.

## 6.2 The first hour

```mermaid
sequenceDiagram
    autonumber
    actor P as Priya
    participant O as Orchestrator
    participant A as Product agent
    participant R as Architect agent
    participant S as Artifact store
    P->>O: "Customers book classes, pay, get a reminder"
    O->>A: task: write specification
    A->>S: spec v1 with 3 open questions
    O->>P: Full class: waiting list or not? Refund until when? One time zone?
    P->>O: Waiting list, 24 hours, yes
    O->>A: task: update with answers
    A->>S: spec v2, 14 testable criteria
    O->>P: Gate 1: is this what you want?
    P->>O: approved: spec v2
    O->>R: task: design from spec v2
    R->>S: architecture v1, openapi v1, data model v1, task plan v1
    O->>P: Gate 2: about $125 to build, $40 per month to run
    P->>O: approved: plan v1
```

**Ask at most three to five questions**, those whose answer changes the data model, money or law. For everything else, choose a sensible default, *write it down as a decision*, and let Priya change it.

## 6.3 Building in parallel

```mermaid
sequenceDiagram
    autonumber
    participant B as Task board
    participant C1 as Backend agent
    participant C2 as Frontend agent
    participant CI as Check pipeline
    participant V as Reviewer agent
    participant M as Merge queue
    par Two areas, one contract
        C1->>B: claim booking-api
        C1->>C1: read spec v2, openapi v1
    and
        C2->>B: claim calendar-ui
        C2->>C2: work against a fake server made from openapi v1
    end
    C1->>CI: branch booking-api
    CI-->>B: build, tests, contract test: green
    B->>V: review, only diff and criteria
    V-->>B: 1 problem: two bookings for the last place
    B->>C1: back with evidence, attempt 2
    C1->>CI: fixed, with a new test
    CI-->>V: green
    V-->>M: approved
    M->>M: test together with the newest main
    M-->>B: merged, preview updated
```

## 6.4 A production error repairs itself, up to the gate

```mermaid
sequenceDiagram
    autonumber
    participant W as Monitoring
    participant O as Orchestrator
    participant T as Triage agent
    participant C as Coder agent
    participant P as Priya
    participant R as Release service
    W->>O: payment errors 6% after release 14
    O->>R: roll back to release 13 (rule, no model needed)
    R-->>O: done, errors 0.1%
    O->>T: find cause: logs without personal data, diff 13 to 14
    T-->>O: failing case: card with 0 decimals (Yen)
    O->>C: task: first a failing test, then a fix
    C-->>O: checks green, reviewed
    O->>P: Release 15 repairs Yen payments. Approve?
    P->>O: approved
    O->>R: release 15 to 10%, then all
```

**First restore, then understand.** The rollback is a rule. The model is used afterwards, when nobody is losing money.

---

# 7. Deep dive: the agents

An "agent" here is a **configuration**: instructions, tools, rights, model and limits. It is not a permanent process with a personality.

| Agent | Reads | Writes | Must not | Model |
|---|---|---|---|---|
| **Product** | Idea, answers | Specification | Choose technology | Strong |
| **Architect** | Specification | Architecture, contracts, plan | Write features | Strongest |
| **Coder** (backend, frontend) | Task, contract, its area | Its area, own tests | Change contracts, tests of others | Strong |
| **Reviewer** | Diff, criteria | Comments, verdict | Edit code | Strong, other family |
| **Tester** | Specification, *not the code* | End-to-end tests | Edit product code | Middle |
| **Security** | Code, running preview | Findings with proof | Edit code | Strong |
| **Triage** | Logs, traces, diffs | Diagnosis, new task | Access production | Middle |
| **Explainer** | Events, decisions | Messages for Priya | Decide | Small |

**Why separate roles at all?** Not because "a company has roles". There are only four good reasons: different **rights**, different **context**, an **independent view**, and **parallel** work. If a role has none of these, delete it. That is why there is no "CEO agent" here.

**What the reviewer may see matters.** Cognition reports that review works best when the reviewer starts without the coder's conversation; its review agent finds about two bugs per change [[9]](#23-sources). A reviewer who has read the coder's explanation tends to believe it.

**Clear task contracts** are the interface between agents:

```python
from pydantic import BaseModel, ConfigDict, Field, ValidationError


class Strict(BaseModel):
    model_config = ConfigDict(extra="forbid", frozen=True)


class TaskSpec(Strict):
    """Everything a worker gets. It has no other memory."""
    task_id: str
    goal: str = Field(min_length=20)
    acceptance: list[str] = Field(min_length=1)       # each one can be checked by a program
    reads: list[str]                                  # artifact@version, for example "openapi@3"
    may_write: list[str] = Field(min_length=1)
    out_of_scope: list[str] = []
    budget_usd: float = Field(gt=0, le=10)


class TaskResult(Strict):
    """Everything a worker hands back. Claims need evidence."""
    task_id: str
    commit: str
    evidence: list[str] = Field(min_length=1)         # links to test runs, not sentences
    decisions: list[str] = []                         # "chose UTC in the database because ..."
    open_problems: list[str] = []


try:
    TaskSpec(task_id="calendar-ui", goal="Make calendar", acceptance=[], reads=["openapi@3"],
             may_write=["web/calendar/"], budget_usd=3)
except ValidationError as e:
    for problem in e.errors():
        print(problem["loc"][0], "->", problem["msg"])
```

Output:

```text
goal -> String should have at least 20 characters
acceptance -> List should have at least 1 item after validation, not 0
```

The empty instruction "Make calendar" is refused *before* any money is spent. A worker has no other memory, so everything it needs must be in the task.

**Decisions and open problems are fields of the result.** Cursor describes the same habit: each worker ends with a handover containing its work, concerns and deviations, which goes back to the planner [[11]](#23-sources).

---

# 8. Deep dive: shared state

## 8.1 Four kinds of state

```mermaid
flowchart TB
    subgraph S1["Artifacts: what we want"]
        A1["Specification<br/>Contracts<br/>Decisions"]
    end
    subgraph S2["Board: what is happening"]
        A2["Tasks, claims,<br/>budgets, gates"]
    end
    subgraph S3["Code: what we have"]
        A3["Git repository"]
    end
    subgraph S4["Events: what happened"]
        A4["Append-only log"]
    end
    S1 --> S2 --> S3
    S1 --> S4
    S2 --> S4
    S3 --> S4
```

| State | Store | Who may change it | Conflict |
|---|---|---|---|
| Specification, contracts | Versioned documents | One owner role, via approval | New version; old one stays |
| Decisions | List, append only | Any agent proposes, architect confirms | Later one names the earlier one |
| Tasks | Postgres | Orchestrator, claims | Transaction |
| Code | Git | Owner of the area | Merge queue |
| Agent conversation | Object storage | Only this attempt | None, private |

**An agent's conversation is not shared state.** It is kept for debugging and never given to the next agent. Otherwise, errors and abandoned ideas spread.

## 8.2 The decision log

The most typical multi-agent failure: the backend stores times in UTC, the frontend assumes local time, and both are "right". So silent assumptions must become visible:

```yaml
- id: D-012
  decision: All times are stored in UTC and shown in the studio's time zone.
  why: Studios may open in other cities (spec v2, section 4).
  affects: [server/booking/, web/calendar/, reminders]
  made_by: architect
  replaces: null
```

Each worker receives the decisions that touch its area. A worker who needs a new one writes a *proposal*, and the architect answers. Small, frequent and cheap.

## 8.3 What a worker sees

```mermaid
flowchart TB
    A["Stable part, cached:<br/>role, rules, project conventions"] --> F["Context of the worker<br/>about 30,000 tokens at start"]
    B["Task contract"] --> F
    C["Exact versions:<br/>openapi@3, spec@2 section 4"] --> F
    D["Decisions for this area"] --> F
    E["Result of last attempt:<br/>failed check, review comment"] --> F
    F --> G["Worker searches code<br/>itself when needed"]
```

**Versions protect against change in the middle.** If `openapi` moves from 3 to 4 while a worker uses 3, the board marks its task as *outdated*. The orchestrator then compares: is this worker's part affected? If not, continue. If yes, the task restarts with version 4.

---

# 9. Deep dive: planning

## 9.1 Contract first

```mermaid
flowchart TB
    S["Specification"] --> D["Design"]
    D --> K["API contract"]
    D --> G["Scaffold<br/>empty app, tests, pipeline"]
    K --> DB["Database schema"]
    G --> DB
    DB --> AU["Login"]
    DB --> BA["Booking API"]
    DB --> PA["Payments"]
    K --> CU["Calendar pages"]
    K --> CH["Checkout pages"]
    K --> AD["Admin pages"]
    G --> CU
    G --> CH
    G --> AD
    BA --> RE["Reminders"]
    AU --> E2["End-to-end tests"]
    PA --> E2
    CU --> E2
    CH --> E2
    AD --> E2
    RE --> E2
    E2 --> SE["Security check"] --> DE["Release"]
```

The API contract is written *before* both sides. The frontend works against a fake server generated from it; the backend is tested against the same file.

**Rules for a good plan**

- One task: one area, one goal, checks that a program can run, less than about an hour.
- Tasks that need the same files are *not* parallel, whatever the plan says.
- **A thin complete path first** (one class, one booking, no payment), then width. This finds wrong assumptions on day one.
- The plan is checked by code: no cycles, every criterion of the specification is covered by a task, areas do not overlap.
- **Replan after each phase**, not after each task. Constant replanning causes unrest.

## 9.2 How many agents help?

A simulation of this plan, with six minutes in the merge queue per task. Python standard library only:

```python
import heapq

# task: (minutes of work, needs)
PLAN = {
    "spec": (20, []), "design": (25, ["spec"]), "contract": (15, ["design"]),
    "scaffold": (20, ["design"]), "schema": (20, ["contract", "scaffold"]),
    "auth": (40, ["schema"]), "booking-api": (60, ["schema"]), "payments": (50, ["schema"]),
    "calendar-ui": (70, ["contract", "scaffold"]), "checkout-ui": (45, ["contract", "scaffold"]),
    "admin-ui": (45, ["contract", "scaffold"]), "reminders": (35, ["booking-api"]),
    "e2e-tests": (40, ["auth", "payments", "calendar-ui", "checkout-ui", "admin-ui", "reminders"]),
    "security": (30, ["e2e-tests"]), "deploy": (15, ["security"]),
}
NO_CONTRACT = {**PLAN, "calendar-ui": (70, ["booking-api", "auth"]),
               "checkout-ui": (45, ["payments", "auth"]), "admin-ui": (45, ["booking-api", "auth"])}
MERGE = 6                                             # minutes, one merge at a time


def longest_path(plan):
    def finish(t):
        return plan[t][0] + MERGE + max((finish(n) for n in plan[t][1]), default=0)
    return finish


def run(plan, agents):
    finish, users = longest_path(plan), {t: [u for u in plan if t in plan[u][1]] for t in plan}
    def weight(t):                                    # work that still hangs on this task
        return plan[t][0] + MERGE + max((weight(u) for u in users[t]), default=0)
    done, started, working, now, lane, free = set(), set(), [], 0, 0, agents
    while len(done) < len(plan):
        ready = sorted((t for t in plan if t not in started and set(plan[t][1]) <= done), key=weight, reverse=True)
        for t in ready[:free]:
            started.add(t)
            heapq.heappush(working, (now + plan[t][0], "coded", t))
            free -= 1
        now, event, t = heapq.heappop(working)
        if event == "coded":
            lane = max(lane, now) + MERGE             # wait for the merge queue
            heapq.heappush(working, (lane, "merged", t))
        else:
            done.add(t)
            free += 1
    return now


total = sum(m + MERGE for m, _ in PLAN.values())
print(f"{'agents':>6} {'contract first':>15} {'speed-up':>9} {'agents busy':>12} {'no contract':>12}")
for n in (1, 2, 3, 4, 6, 16):
    a, b = run(PLAN, n), run(NO_CONTRACT, n)
    print(f"{n:6} {a:11} min {total / a:8.1f}x {total / a / n:11.0%} {b:8} min")
for name, plan in (("contract first", PLAN), ("no contract", NO_CONTRACT)):
    print(f"longest chain, {name}: {max(map(longest_path(plan), plan))} min")
```

Output:

```text
agents  contract first  speed-up  agents busy  no contract
     1         620 min      1.0x        100%      620 min
     2         411 min      1.5x         75%      412 min
     3         335 min      1.9x         62%      361 min
     4         320 min      1.9x         48%      355 min
     6         320 min      1.9x         32%      355 min
    16         320 min      1.9x         12%      355 min
longest chain, contract first: 319 min
longest chain, no contract: 354 min
```

**What to learn from this**

- **More than four agents bring nothing here.** The longest chain is 319 minutes, and no number of agents can beat it.
- One agent needs 620 minutes, four need 320. That is 1.9 times faster, not four times.
- The contract saves 35 minutes, and in reality more, since it also avoids misunderstandings.
- **To become faster, change the plan, not the number of agents:** split the booking API, run security checks along the way, write end-to-end tests early from the specification.

Simplified: 15 larger work packages stand for the 45 tasks of section 3, real durations vary, and failed attempts are not included.

---

# 10. Low-level design

## 10.1 Classes

```mermaid
classDiagram
    class ProjectWorkflow {
        +run(project_id)
        -enter_phase(phase)
        -wait_for_gate(gate)
    }
    class TaskBoard {
        +claim(agent, role) Claim
        +heartbeat(claim)
        +submit(claim, result)
        +review(task_id, verdict)
    }
    class Claim {
        +task_id
        +token
        +lease_until
    }
    class AgentRunner {
        +run(claim) TaskResult
        -step(context)
        -checkpoint()
    }
    class AgentRole {
        +instructions
        +allowed_tools
        +model_class
        +max_steps
    }
    class ToolGateway {
        +call(claim, tool, args)
        -check_rights()
        -check_budget()
    }
    class Sandbox {
        +start(commit)
        +exec(command)
        +push_branch()
        +destroy()
    }
    class ArtifactStore {
        +get(name, version)
        +put(name, content, expected_version)
    }
    class Gate {
        +decide(fingerprint, person)
    }
    class ReleaseService {
        +release(approval)
        +roll_back(release)
    }
    ProjectWorkflow --> TaskBoard
    ProjectWorkflow --> Gate
    ProjectWorkflow --> ReleaseService
    TaskBoard --> Claim
    AgentRunner --> Claim
    AgentRunner --> AgentRole
    AgentRunner --> ToolGateway
    ToolGateway --> Sandbox
    ToolGateway --> ArtifactStore
    ReleaseService --> Gate
```

**Design choices**

| Choice | Reason |
|---|---|
| `AgentRole` is data, `AgentRunner` is one class | A new role is a configuration, not new code |
| Every call carries the `Claim` | Rights, budget and expiry are checked in one place |
| `put` needs `expected_version` | Two writers cannot overwrite each other silently |
| `ReleaseService` does not know `AgentRunner` | There is no path from an agent to production |

## 10.2 Life of a task

```mermaid
stateDiagram-v2
    [*] --> Waiting
    Waiting --> Running: claimed
    Running --> Checking: submitted
    Checking --> In_review: checks green
    In_review --> Merging: approved
    Merging --> Done: merged
    Running --> Needs_person: budget or three attempts used
    Done --> [*]
```

| Way back | When |
|---|---|
| Running → Waiting | Claim expired (crash) or contract changed |
| Checking, In review, Merging → Waiting | Failed; the *evidence* goes into the next attempt |
| Needs person → Waiting | Person answers, changes the task or raises the budget |
| Any → Cancelled | Plan changed or project stopped |

## 10.3 The task board in code

A small, complete version of the rules: dependencies, areas, claims that expire, budgets, and "the maker never approves". Python standard library only:

```python
from dataclasses import dataclass, field


class Refused(Exception):
    pass


@dataclass
class Task:
    id: str
    needs: tuple = ()
    writes: tuple = ()                 # areas of the code this task may change
    budget: float = 3.0                # dollars
    state: str = "waiting"             # waiting, running, review, done, needs_person
    owner: str = ""
    lease_until: int = 0
    token: int = 0                     # rises with every claim: old owners are locked out
    author: str = ""
    spent: float = 0.0
    attempts: int = 0


@dataclass
class Board:
    tasks: dict
    log: list = field(default_factory=list)          # append only: the history of the project

    def note(self, now, text):
        self.log.append((now, text))
        print(f"{now:3}  {text}")

    def claim(self, agent, now, lease=30):
        busy = {a for t in self.tasks.values() if t.state in ("running", "review") for a in t.writes}
        for t in self.tasks.values():
            expired = t.state == "running" and now >= t.lease_until
            free = t.state == "waiting" and not busy & set(t.writes)
            if (free or expired) and all(self.tasks[n].state == "done" for n in t.needs):
                if t.attempts == 3:
                    t.state = "needs_person"
                    self.note(now, f"{t.id}: three attempts failed, asking a person")
                    continue
                t.state, t.owner, t.lease_until = "running", agent, now + lease
                t.token, t.attempts = t.token + 1, t.attempts + 1
                self.note(now, f"{agent} claims {t.id} (token {t.token})" + (", lease had expired" if expired else ""))
                return t.id, t.token
        self.note(now, f"{agent} finds nothing it may do")
        return None

    def _mine(self, task_id, token):
        t = self.tasks[task_id]
        if t.token != token or t.state != "running":
            raise Refused(f"{task_id}: token {token} is out of date")
        return t

    def spend(self, task_id, token, dollars):
        t = self._mine(task_id, token)
        if t.spent + dollars > t.budget:
            t.state = "needs_person"
            raise Refused(f"{task_id}: budget of ${t.budget} would be exceeded")
        t.spent += dollars

    def submit(self, task_id, token, changed, now):
        t = self._mine(task_id, token)
        outside = [f for f in changed if not f.startswith(t.writes)]
        if outside:
            raise Refused(f"{task_id}: may not change {outside}")
        t.state, t.author = "review", t.owner
        self.note(now, f"{t.owner} submits {task_id}")

    def review(self, task_id, reviewer, checks_green, ok, now):
        t = self.tasks[task_id]
        if reviewer == t.author:
            raise Refused(f"{task_id}: {reviewer} may not approve its own work")
        t.state = "done" if checks_green and ok else "waiting"
        self.note(now, f"{reviewer} reviews {task_id}: {t.state}")


def attempt(now, action, *args):
    try:
        return action(*args)
    except Refused as e:
        print(f"{now:3}  REFUSED {e}")


b = Board({t.id: t for t in (
    Task("contract", writes=("api/openapi.yaml",)),
    Task("booking-api", needs=("contract",), writes=("server/booking/",)),
    Task("booking-fix", needs=("contract",), writes=("server/booking/",)),
    Task("calendar-ui", needs=("contract",), writes=("web/calendar/",)),
)})

_, t1 = b.claim("architect", 0)
b.claim("backend-1", 1)                                                   # contract not ready
b.submit("contract", t1, ["api/openapi.yaml"], 5)
attempt(6, b.review, "contract", "architect", True, True, 6)              # own work
b.review("contract", "reviewer", True, True, 7)

_, old = b.claim("backend-1", 10)
_, ui = b.claim("frontend-1", 10)
b.claim("backend-2", 11)                                                  # same area is in use
attempt(12, b.submit, "calendar-ui", ui, ["web/calendar/a.ts", "server/booking/db.py"], 12)
attempt(13, b.spend, "calendar-ui", ui, 3.5)

_, new = b.claim("backend-2", 45)                                         # backend-1 crashed at 12
attempt(46, b.submit, "booking-api", old, ["server/booking/api.py"], 46)  # and comes back too late
b.submit("booking-api", new, ["server/booking/api.py"], 50)
b.review("booking-api", "reviewer", True, True, 52)
```

Output:

```text
  0  architect claims contract (token 1)
  1  backend-1 finds nothing it may do
  5  architect submits contract
  6  REFUSED contract: architect may not approve its own work
  7  reviewer reviews contract: done
 10  backend-1 claims booking-api (token 1)
 10  frontend-1 claims calendar-ui (token 1)
 11  backend-2 finds nothing it may do
 12  REFUSED calendar-ui: may not change ['server/booking/db.py']
 13  REFUSED calendar-ui: budget of $3.0 would be exceeded
 45  backend-2 claims booking-api (token 2), lease had expired
 46  REFUSED booking-api: token 1 is out of date
 50  backend-2 submits booking-api
 52  reviewer reviews booking-api: done
```

**What to notice**

- At 11, `backend-2` gets nothing, though `booking-fix` is free: its area is in use.
- At 45, the claim of the crashed agent has expired. At 46 it wakes up and wants to submit. **The rising token refuses it.** A lease alone would not be enough, because the old agent does not know that it is late.
- These rules are code. No agent can talk its way around them.

**What is missing for production:** a database, heartbeats, the check pipeline, changed contracts, and stopping the old sandbox.

## 10.4 The claim in Postgres

```sql
BEGIN;
SELECT pg_advisory_xact_lock(hashtext(:'project'));
UPDATE task SET state = 'running', owner = :'agent', token = token + 1,
       attempts = attempts + 1, lease_until = now() + interval '10 minutes'
WHERE id = (
  SELECT t.id FROM task t
  WHERE t.project_id = :'project' AND t.role = :'role' AND t.attempts < 3
    AND (t.state = 'waiting' OR (t.state = 'running' AND t.lease_until < now()))
    AND NOT EXISTS (SELECT 1 FROM task_need n JOIN task d ON d.id = n.needs_id
                    WHERE n.task_id = t.id AND d.state <> 'done')
    AND NOT EXISTS (SELECT 1 FROM task o
                    WHERE o.project_id = t.project_id AND o.area = t.area AND o.id <> t.id
                      AND o.state IN ('running', 'review'))
  ORDER BY t.priority DESC LIMIT 1)
RETURNING id, token;
COMMIT;
```

**Three details that interviewers like**

1. **The lock per project** makes "find a free area" and "take it" one step. With `SKIP LOCKED` alone, two agents could take two *different* tasks in the *same* area at the same moment.
2. The lock is taken in its own statement *before* the update. The update then sees everything that earlier claims have committed.
3. A project has at most a few claims per minute, so this lock is never a bottleneck. Different projects do not block each other.

I ran this on PostgreSQL 16 with 24 agents at once, 40 tasks and 4 areas: exactly four claims succeeded, one per area. After an expired lease, the same task was given out again with token 2. A separate clean-up job moves tasks with three used attempts to "needs a person"; this query only skips them.

## 10.5 One run of an agent

```mermaid
flowchart TB
    A["Claim task"] --> B["Start sandbox at<br/>exact commit"]
    B --> C["Build context"]
    C --> D["Ask model"]
    D --> E{"Answer?"}
    E -->|"tool call"| F["Tool gateway:<br/>claim valid? right? budget?"]
    F -->|"yes"| G["Run in sandbox"]
    F -->|"no"| H["Refusal as text<br/>back to the model"]
    G --> I["Save step,<br/>extend claim"]
    H --> I
    I --> J{"Limit reached or<br/>no progress?"}
    J -->|"No"| D
    J -->|"Yes"| K["Stop, save notes,<br/>release task"]
    E -->|"finished"| L["Result with evidence"]
    L --> M["Push branch,<br/>destroy sandbox"]
```

**"No progress" is detected by code:** the same command with the same result three times, the same file changed back and forth, or 15 steps without a newly green test.

## 10.6 Modules

```mermaid
flowchart TB
    subgraph API["api"]
        A1["projects"]
        A2["approvals"]
    end
    subgraph CORE["core: no model, no cloud"]
        C1["workflow"]
        C2["board"]
        C3["policies"]
        C4["artifacts"]
    end
    subgraph AG["agents"]
        G1["runner"]
        G2["roles as YAML"]
        G3["context builder"]
    end
    subgraph AD["adapters"]
        D1["model gateway"]
        D2["sandbox"]
        D3["git"]
        D4["cloud"]
    end
    API --> CORE
    AG --> CORE
    AG --> AD
    CORE -->|"interfaces only"| AD
```

The core can be tested in milliseconds with fake adapters: crash here, answer late, contradict yourself. **Many errors in multi-agent systems are coordination errors, and those can be tested without any model.**

---

# 11. Deep dive: parallel work and merging

## 11.1 Three lines of defence against conflicts

| Conflict | Example | Defence |
|---|---|---|
| **Same text** | Both edit `routes.ts` | Areas per task; shared files belong to one owner |
| **Same meaning** | One renames a field, the other uses the old name | Contract and its tests; test together with the newest main |
| **Same decision** | UTC against local time | Decision log |

Git only sees the first kind. The other two are more expensive.

**Hot files** (navigation, dependency list, database migrations) are touched by everyone. Solutions: generate them from small files per area, or give them to one "integration" task.

## 11.2 The merge queue

```mermaid
flowchart TB
    A["Approved branch"] --> B["Queue"]
    B --> C["Combine with newest main<br/>in a temporary copy"]
    C --> D{"Text conflict?"}
    D -->|"Yes"| E["Back to the coder:<br/>it knows its intention"]
    D -->|"No"| F["All fast tests"]
    F --> G{"Green?"}
    G -->|"No"| H["Back with evidence,<br/>main stays clean"]
    G -->|"Yes"| I["Merge, new preview"]
```

Two branches can each be green and red together. Therefore the *combination* is tested before the merge, and **main is always releasable**.

**An honest limit:** Cursor found that at hundreds of agents a central integrator became a bottleneck, and that demanding full correctness for each commit stopped the whole system. It accepted a small error rate and suggested a separate, regularly repaired stable branch [[11]](#23-sources). With four agents per project, a queue is right. With 400, I would choose differently.

## 11.3 When a contract must change

```mermaid
sequenceDiagram
    autonumber
    participant F as Frontend agent
    participant O as Orchestrator
    participant A as Architect agent
    participant B as Backend agent
    F->>O: blocked: openapi@3 has no "places left"
    O->>A: proposal, with reason and users of the contract
    A-->>O: openapi@4: new optional field
    O->>O: compare 3 and 4: only an addition
    O-->>F: continue with 4
    O->>B: new small task: fill the field
    Note over O,B: A breaking change would pause all users of the contract
```

No agent changes a contract directly, not even for "just one field".

---

# 12. Deep dive: verification

**This is the most important section.** Agents produce plausible work. Only independent checks turn it into correct work.

## 12.1 Layers

```mermaid
flowchart TB
    A["Change"] --> B["Seconds: types, style,<br/>forbidden patterns"]
    B --> C["Minutes: unit tests,<br/>contract tests"]
    C --> D["Reviewer agent:<br/>diff against criteria"]
    D --> E["Merge queue:<br/>everything together"]
    E --> F["End-to-end tests in<br/>a real browser"]
    F --> G["Security: rules, scans,<br/>attack attempts"]
    G --> H["Person: is this<br/>what I wanted?"]
```

Cheap checks first. People come last and only judge what machines cannot: *is it the right product?*

## 12.2 Protect the tests from the agents

An agent that must "make the tests green" may weaken the test. So:

- **The end-to-end tests are written from the specification**, by an agent that does not see the code, and belong to another area.
- The coder may add tests, but not change or remove existing ones. If one is wrong, it must propose the change.
- The pipeline runs outside the sandbox, from a protected configuration.
- A new test for a bug must **fail on the old code** first.
- Sometimes errors are planted on purpose. If the tests stay green, they are too weak.

The compiler experiment makes the same point: if the checker is not nearly perfect, the agents solve the wrong problem [[5]](#23-sources).

## 12.3 From sentence to proof

| Specification | Machine check |
|---|---|
| "A class cannot be overbooked" | 50 bookings at the same time for the last place: exactly one succeeds |
| "Refund until 24 hours before" | Test at 24:01 and at 23:59 hours, also when clocks change |
| "Customers see only their own bookings" | Customer A asks for the booking of B: refused |
| "Works on a phone" | Browser test at 390 pixels width, screenshot for Priya |

**Test what must not happen.** For each table: anonymous access refused, foreign access refused. These tests are generated for *every* table by the platform, not requested from an agent. This would have caught the weakness behind the Lovable case.

## 12.4 When reviewer and coder disagree

At most two rounds. Then a third agent decides, with both arguments and the evidence. If it is a question of taste or product, Priya decides. **Without this limit, two polite agents discuss for ever.**

---

# 13. Deep dive: release and production

## 13.1 Environments

```mermaid
flowchart TB
    subgraph S["Sandbox: agents may do anything"]
        A["Code copy<br/>throwaway database"]
    end
    subgraph P["Preview: agents may deploy"]
        B["Per change<br/>invented data,<br/>test payments"]
    end
    subgraph R["Production: agents have no access"]
        C["Real customers<br/>own cloud account"]
    end
    A -->|"merge queue"| B
    B -->|"release service +<br/>approval of a person"| C
    C -.->|"numbers and errors,<br/>no personal data"| A
```

**Separate accounts, not only separate names.** The production password does not exist anywhere an agent can reach. A frozen project is then truly frozen: the release service refuses, whatever an agent believes.

## 13.2 Approval that binds to content

"Yes" must refer to exactly this commit and this migration. LangGraph version (tested with 1.3):

```python
import hashlib
import json
from typing import TypedDict

from langgraph.checkpoint.memory import InMemorySaver
from langgraph.graph import END, START, StateGraph
from langgraph.types import Command, interrupt


class Release(TypedDict, total=False):
    commit: str
    migration: str
    fingerprint: str
    status: str


def fingerprint(s):
    return hashlib.sha256(json.dumps([s["commit"], s["migration"]]).encode()).hexdigest()[:12]


def prepare(s: Release):
    return {"fingerprint": fingerprint(s)}


def approve(s: Release):                              # nothing with side effects before interrupt
    answer = interrupt({"question": "Release to production?", "commit": s["commit"],
                        "migration": s["migration"], "fingerprint": s["fingerprint"]})
    ok = answer["approved"] and answer["fingerprint"] == s["fingerprint"]
    return {"status": "approved" if ok else "rejected"}


def deploy(s: Release):                               # own node: does not run again on resume
    if fingerprint(s) != s["fingerprint"]:
        return {"status": "stopped: content changed after approval"}
    return {"status": f"released {s['commit']}"}


g = StateGraph(Release)
g.add_node("prepare", prepare)
g.add_node("approve", approve)
g.add_node("deploy", deploy)
g.add_edge(START, "prepare")
g.add_edge("prepare", "approve")
g.add_conditional_edges("approve", lambda s: "deploy" if s["status"] == "approved" else END)
g.add_edge("deploy", END)
app = g.compile(checkpointer=InMemorySaver())         # production: a Postgres checkpointer

for project, says_yes in (("booknook-1", True), ("booknook-2", False)):
    cfg = {"configurable": {"thread_id": project}}
    out = app.invoke({"commit": "a1b2c3", "migration": "add table bookings"}, cfg)
    ask = out["__interrupt__"][0].value               # the process may stop here for days
    out = app.invoke(Command(resume={"approved": says_yes, "fingerprint": ask["fingerprint"]}), cfg)
    print(project, "->", out["status"])
```

Output:

```text
booknook-1 -> released a1b2c3
booknook-2 -> rejected
```

**What to notice**

- `interrupt` stores the state and waits; the process can end meanwhile. With a Postgres checkpointer, days are no problem.
- On resume, the *whole node* runs again. So nothing with side effects may stand before `interrupt`, and the release has its own node.
- The fingerprint is checked in both places. If the commit changes after approval, there is no release.
- The real release call also needs a unique key, because a crash *during* the release repeats the node.

## 13.3 Database changes

Code can be rolled back, deleted data cannot. So every change is split:

| Step | Example: `name` becomes `first_name`, `last_name` | Reversible? |
|---|---|---|
| 1. Expand | Add new columns | Yes |
| 2. Write both | New code fills both | Yes |
| 3. Copy | Fill old rows in small portions | Yes |
| 4. Read new | Switch reading | Yes |
| 5. Contract | Delete the old column, weeks later, with backup and explicit approval | **No** |

A program reads each migration and recognises dangerous commands (`DROP`, `TRUNCATE`, changing types). They need a special approval in plain words: *"This permanently deletes the phone numbers of 1,240 customers."*

## 13.4 Release

10% of traffic → 15 minutes of comparison (errors, speed, completed bookings) → 100%. Automatic rollback by rule. The previous version stays ready.

## 13.5 Life after launch

Most of the cost of software comes later. Per product: security updates as small automatic tasks, monitoring of the *important path* (an artificial booking every five minutes), monthly cost check, and Priya's wishes as change requests.

---

# 14. Latency

```mermaid
gantt
    title BookNook with four agents, without waiting for people (hours:minutes)
    dateFormat HH:mm
    axisFormat %H:%M
    section Think
    Specification :a1, 00:00, 26m
    Design :a2, after a1, 31m
    section Prepare
    Contract :a3, after a2, 21m
    Scaffold, first preview :a4, after a2, 26m
    Schema :a5, after a4, 26m
    section Build
    Pages, three tasks :b1, after a4, 82m
    Booking API :b2, after a5, 66m
    Login, payments :b3, after a5, 62m
    Reminders :b4, after b2, 41m
    section Finish
    End-to-end tests :c1, after b4, 46m
    Security :c2, after c1, 36m
    Release :c3, after c2, 21m
```

The chart is rounded; the simulation in section 9 gives 320 minutes with four agents. The target is 8 hours, which leaves room for failed attempts.

| Waiting for | Typical | Lever |
|---|---|---|
| **People** | Hours to days | Early, few, clear questions; work goes on where the answer does not matter |
| Longest chain | 5 hours | Better plan, thin complete path first |
| Model | Most of the task time | Cache, smaller model for simple steps |
| Tests | Minutes, many times | Only affected tests in the loop, all in the queue |
| Sandbox start | Seconds to minutes | Ready machines with installed packages |

**What Priya feels** is not the total time but silence. So: the empty app with her studio's name within two hours, then a new preview after every merge, and a short sentence for each event: *"Customers can now choose a class. Payment is next."*

**Continue during approvals:** while she looks at the specification, the scaffold can already be built, since it is the same for nearly all products. If she says no, a few cents are lost.

---

# 15. Scalability

```mermaid
flowchart TB
    P["Projects"] --> Q["Fair queue per customer"]
    Q --> L{"Lane"}
    L --> A["Production repair"]
    L --> B["Customer is watching"]
    L --> C["Background:<br/>updates, clean-up"]
    A --> S["Scheduler"]
    B --> S
    C --> S
    S --> M["Model tokens<br/>per minute"]
    S --> X["Sandboxes"]
    S --> Y["Check pipeline"]
```

| Dimension | Limit | Answer |
|---|---|---|
| More projects | Model limits, sandboxes | Cells: each with its own board, queue and sandboxes for a group of customers |
| More agents per project | Longest chain, merge queue | Better division; usually at most 4 to 8 |
| Large code base | Context, test time | Clear modules, only affected tests |
| Many previews | Cost of idle servers | Sleep after 30 minutes, delete after merge |
| Customer products | Their own load | Normal cloud scaling, separate from the platform |

**Back-pressure:** do not start a task if there is no capacity to *check* it. Otherwise unreviewed branches pile up, become old, and conflict.

**Scale through structure.** Cursor gained several times more throughput by dividing one large project into many small packages [[11]](#23-sources). The architecture of the *product* decides how many agents can work on it.

---

# 16. Data model and APIs

```mermaid
erDiagram
    CUSTOMER ||--o{ PROJECT : owns
    PROJECT ||--o{ ARTIFACT_VERSION : has
    PROJECT ||--o{ DECISION : records
    PROJECT ||--o{ TASK : plans
    TASK ||--o{ TASK_NEED : waits_for
    TASK ||--o{ ATTEMPT : has
    ATTEMPT ||--o{ STEP : contains
    ATTEMPT ||--o{ CHECK_RESULT : proves
    PROJECT ||--o{ GATE : passes
    PROJECT ||--o{ RELEASE : ships
    GATE ||--o| RELEASE : allows
    PROJECT ||--o{ EVENT : logs
    ARTIFACT_VERSION {
        string name "spec, openapi, data-model"
        int version
        string content_hash
        string approved_by
    }
    TASK {
        string id
        string role
        string state
        string area
        json contract
        bigint token
        timestamp lease_until
        decimal budget
    }
    ATTEMPT {
        int number
        string agent_version
        string base_commit
        json input_versions
        decimal cost
        string outcome
    }
    GATE {
        string kind
        string fingerprint
        string decided_by
        timestamp decided_at
    }
    RELEASE {
        string commit
        string migration
        string state
        string previous
    }
```

```text
POST /v1/projects                       {idea, budget_limit}
GET  /v1/projects/{id}                  phase, progress, cost, next decision
GET  /v1/projects/{id}/events           stream, can continue after event N
POST /v1/projects/{id}/answers          {question_id, answer}
POST /v1/gates/{id}/decision            {approved, fingerprint, comment}
POST /v1/projects/{id}/changes          {wish} starts a small plan
POST /v1/projects/{id}/pause            finish current steps, start nothing
POST /v1/releases/{id}/rollback
GET  /v1/projects/{id}/export           code, documents, data: everything

Internal, only with a valid claim:
POST /v1/tasks/claim                    {role} gives task and token
POST /v1/tasks/{id}/heartbeat           {token}
POST /v1/tasks/{id}/tool-calls          {token, tool, arguments}
POST /v1/tasks/{id}/result              {token, commit, evidence}
```

| Data | Store |
|---|---|
| Tasks, gates, versions | Postgres |
| Long-running phases | Workflow engine such as Temporal, or LangGraph with a Postgres checkpointer |
| Large documents, conversations, screenshots | Object storage |
| Code | Git |
| Events | Postgres first, later a log such as Kafka |
| Traces and cost | Gateway and evaluation platform |

---

# 17. Case catalogue

## Understanding

| Case | Handling |
|---|---|
| Idea too vague ("an app like Uber") | Offer three concrete, small versions to choose from |
| Contradictory wishes | Show both sentences, ask one question |
| Not supported or not allowed | Say so in phase 1, before any cost |
| Customer does not answer | Continue with defaults where reversible, then pause |
| Customer changes mind during building | New specification version, show affected tasks and extra cost |
| Wish far beyond the budget | Offer a smaller first version |

## Working together

| Case | Handling |
|---|---|
| Two agents need the same file | Same area: one after the other |
| Contract is wrong or incomplete | Proposal to architect, new version |
| Agent crashes | Lease expires, next one starts from the last commit |
| Old agent comes back | Token refused |
| Agents wait for each other | Impossible: the plan is checked for cycles |
| Task too large | Planner divides it after the first failed attempt |
| Many tasks fail for the same reason | Stop the phase, repair the cause once |
| Reviewer always approves | Planted errors reveal it |
| Endless discussion | Two rounds, then decision |

## Building

| Case | Handling |
|---|---|
| Three attempts fail | Different model once, then a person |
| Test is changed instead of code | Forbidden by area; the pipeline compares |
| Invented package name | Only from the approved list or after a check of age, use and licence |
| Test sometimes red | Repeat to detect, mark, separate repair task |
| Same function written twice | Reviewer searches for similar code; regular clean-up task |
| Placeholder left in ("TODO") | Forbidden pattern in the check |
| Text conflict | Back to its author |

## Release and operation

| Case | Handling |
|---|---|
| Migration deletes data | Special approval, backup, delay |
| Approval given, then commit changed | Fingerprint differs: ask again |
| Release fails halfway | Roll back; code of both versions works with the database |
| Error only in production | Safe log data, reproduce in preview |
| Payment provider down | Product shows it honestly; no code change by agents |
| Customer changes code by hand | New commit on main; agents read it like any other |
| Customer leaves | Export and handover of the cloud account |

## Platform

| Case | Handling |
|---|---|
| Model provider down | Second provider for tested roles, otherwise pause |
| New model version | Test projects first; running tasks finish on the old one |
| Budget reached | Stop after the current step, show result and options |
| Someone builds a phishing site | Checks of idea, content and result; people decide |
| Text in a library or issue gives orders to the agent | It is data; rights are limited by task |

---

# 18. Cross-cutting concerns

## 18.1 Reliability

```mermaid
flowchart TB
    N["Normal"] -->|"agent or sandbox dies"| A["Lease expires,<br/>new attempt"]
    N -->|"orchestrator restarts"| B["Continue from<br/>stored state"]
    N -->|"model provider down"| C["Second provider<br/>or pause"]
    N -->|"checks unavailable"| D["Nothing is merged"]
    N -->|"whole platform down"| E["Customer products<br/>continue to run"]
```

- **Commit often:** a branch is saved after each green step. A crash loses minutes.
- **Repeatable actions:** creating a cloud resource uses a fixed name per project, so that a repeat finds the existing one.
- **Reverse steps** for phases that leave traces outside (cloud account, domain, payment setup): each step knows its counterpart. On cancellation they run in reverse order.
- **Fresh start instead of long memory.** Agents drift after hours. Short tasks with new context are more reliable.

## 18.2 Security

```mermaid
flowchart TB
    subgraph U["Untrusted"]
        A["Idea, web pages,<br/>packages, issues"]
    end
    subgraph S["Sandbox: assume it is compromised"]
        B["Generated code runs<br/>no secrets"]
    end
    subgraph T["Trusted"]
        C["Tool gateway:<br/>claim, area, budget"]
        D["Secrets are added here"]
    end
    subgraph R["Production door"]
        E["Release service<br/>needs a person's approval"]
    end
    A --> B
    B -->|"asks"| C
    C --> D
    D --> G["Git, packages,<br/>models"]
    C -.->|"no path"| E
```

| Threat | Defence |
|---|---|
| Hidden instructions in a web page or package | Rights per task; the worst case is a bad branch, which still needs checks and review |
| **One infected agent infects others** | They only exchange documents with a fixed format; reviewers get the diff marked as data |
| Malicious or invented package | Own mirror, waiting period for new versions, approved list |
| Secrets in code | Scan before each commit; the sandbox has none |
| Insecure product | Safe base template (login, access rules, limits), platform tests for each table |
| Stolen customer account | New login for release and deletion |
| Platform used for fraud | Checks at idea, build and running product; report and stop |

**Safe by template, not by prompt.** Login, access rules, payments and file upload come from maintained building blocks. Agents connect them and do not reinvent them.

## 18.3 Privacy and compliance

*Not legal advice; involve counsel.*

- Agents never see real customer data. Previews use invented data. Error reports are cleaned before an agent reads them.
- Priya is responsible to her customers for their data, and we process it for her: contract, region, list of providers.
- The specification phase asks about sensitive data. Health, children, or decisions about people lead to extra steps or a refusal.
- Licences of packages are checked, and a list of all components is part of each release.
- Tell the customer honestly that the code was made by AI and what was checked.

## 18.4 Observability

```mermaid
flowchart TB
    T["Project BookNook<br/>5 h 40 min, $118"] --> A["Phase: build<br/>12 tasks"]
    A --> B["Task booking-api<br/>2 attempts and 2 reviews, $5.10"]
    B --> C["Attempt 1<br/>31 steps, $2.60"]
    B --> D["Attempt 2<br/>18 steps, $1.90"]
    C --> E["Review: overbooking<br/>possible"]
    D --> F["Checks green,<br/>merged as a1b2c3"]
    T --> G["Gate 1: 40 min<br/>waiting for Priya"]
```

| Group | Metrics |
|---|---|
| Result | Projects released, still running after 30 days, cost per release |
| Flow | Time per phase, waiting for people, longest chain |
| Teamwork | Attempts per task, conflicts, contract changes, blocked tasks |
| Quality | Errors found per layer, **errors found in production** |
| Money | Cost per task type, cache share, projects near the limit |
| Products | Availability, error rate, rollbacks |

**Count where each error was found.** An error found by Priya that a test could have found is a hole in the checks, not only an error in the code.

## 18.5 Debugging: which agent was at fault?

1. Start with the wrong behaviour and find the line of code.
2. The commit names the task and the attempt.
3. Read what the worker *saw*: contract version, decisions, task.
4. **Was the input wrong? Go one step back** (plan, contract, specification). Was the input right? Then worker or check.
5. Ask why no later layer found it.
6. Repair the *process*: template, check, instruction. Then add the project to the test collection.

I would expect most faults in steps 3 and 4: missing or contradictory input. The Berkeley groups in section 4 point the same way.

## 18.6 Evaluation

| Level | Test |
|---|---|
| Coordination | Fake agents, planned crashes, thousands of random orders |
| Role | 50 to 200 stored tasks per role, with known results |
| Whole project | 30 fixed ideas each week: released? hidden tests passed? cost? time? |
| Change | 30 wishes for an existing product: works, and *nothing else broke?* |
| People | Would you use it? Would a developer accept the code? |

- **Hidden tests** are never visible to any agent.
- **Compare with one strong agent** on the same budget. If the team is not better, remove agents.
- Repeat each project several times. Averages hide complete failures.

## 18.7 Deployment and versioning

- Versioned: roles, prompts, models, templates, checks, workflow.
- A running project keeps its workflow version until the next gate.
- New versions: test collection → 5% of new projects → all.
- Template corrections (security!) are offered to all existing products as change tasks.

## 18.8 Multi-tenancy

Repository, sandbox, cache and cloud account per customer. Budgets and limits per customer. Nothing learned from one customer's code is used for another without permission.

## 18.9 Cost

| Per first version | Calculation | Cost |
|---|---|---|
| Models | 45 × $2.79 | $125 |
| Sandboxes and tests | 45 × 0.75 h × $0.10 | $3 |
| Previews, storage | Assumption | $7 |
| **Total** | | **≈ $135** |

Teams of agents are expensive: Anthropic reports about 15 times the tokens of a normal chat for its multi-agent research system [[12]](#23-sources).

**Levers, by effect:** good specification (avoids rework) → stable prompts for the cache → templates instead of generation → small model for simple tasks → fewer agents → early stop at no progress.

---

# 19. Build or buy, and rollout plan

| Part | Advice |
|---|---|
| Coding agent (search, edit, run) | Buy or use an SDK |
| Workflow engine, git, pipeline, cloud | Use existing ones |
| Models, gateway, tracing | Buy |
| **Task board, contracts, gates, rights** | Build: this is the product |
| **Templates and checks** | Build: this is the quality |

**Rollout**

1. **One agent + independent checks** on one template (booking or shop). Developers approve everything.
2. **Specification phase** with gates. It improves results most.
3. **Reviewer and tester** as separate roles.
4. **Parallel coders**, only after contracts and areas work.
5. **Release by customers** themselves, with rollback.
6. **Operation:** automatic repair up to the gate.
7. More product types, each with its own template and test collection.

---

# 20. How to present this in 45 minutes

| Minutes | Do this |
|---|---|
| 0–5 | Clarify: product type, customer, autonomy, budget |
| 5–8 | Targets, and the 95% calculation |
| 8–13 | **Why several agents at all?** Evidence for and against |
| 13–19 | Architecture: control and work |
| 19–23 | Walk through BookNook with gates |
| 23–36 | Deep dives: **shared state, claims with tokens, merge queue, verification** |
| 36–40 | Production safety |
| 40–45 | Scale, cost, first version |

**If asked for low-level design:** class diagram, states of a task, the claim query with its token. Write the claim query; it shows most in the least time.

**Strong signals:** orchestrator as code, documents instead of chat, one writer per area, enforced separation of maker and checker, no production rights, fewer agents than expected, comparison with one agent.

**Weak signals:** CEO and CTO agents that discuss, "agents share memory in a vector database", "the prompt forbids it", more agents as the answer to every problem.

---

# 21. Interview questions and answers

## A. Fundamentals

**Q1. Why several agents instead of one good one?**
For four reasons only: different rights, separate context, independent review, and real parallel work. A first version of a product has all four. A small change has mostly one, the independent review, so there I use one coder and one reviewer.

**Q2. When would a multi-agent design be worse?**
With strictly sequential tasks, small tasks, or work where everyone needs the whole context. Coordination costs tokens and loses information. Published tests show clear losses for sequential tasks.

**Q3. Why is the orchestrator not a model?**
It must do the same thing each time, survive restarts and be testable. Models propose plans; code checks and executes them. Otherwise a tired prompt decides about money and releases.

**Q4. How do agents communicate?**
Through versioned documents and the task board. No chat. That way, everything is visible, repeatable and small. The handover has a fixed format with evidence, decisions and open problems.

**Q5. Isn't this simply a CI/CD pipeline with models?**
To a large part, yes, and that is its strength. New are the plan that is created per project, the workers with judgement, the specification phase and the rights per task.

## B. State and coordination

**Q6. How do you prevent two agents from doing the same task?**
A claim in the database, in one transaction, with an expiry time and a rising token. Every later write needs the current token.

**Q7. Why is a lease alone not enough?**
An agent can hang, lose its lease and continue later without noticing. Without a token it would overwrite the work of its successor. The *receiver* must check the token.

**Q8. Would you use `SKIP LOCKED`?**
For independent jobs, yes. Here two different tasks can belong to the same area, which row locks do not see. I take a lock per project, since there are only a few claims per minute.

**Q9. The contract changes while five agents work with it.**
Each attempt notes its input versions. The orchestrator compares old and new. Additions disturb nobody. For breaking changes, affected tasks stop and restart. Unaffected ones continue.

**Q10. How do agents remember something for weeks?**
They do not. The project remembers: specification, decisions, code, tests, events. Each worker gets a fresh, small selection.

**Q11. Two agents make contradictory assumptions. How do you find out?**
Early: decisions are fields of each result and are compared per area. Later: contract tests and end-to-end tests. Then the decision goes into the log, so that it does not happen again.

**Q12. Can there be a deadlock?**
Not through the plan, since it has no cycles and an agent claims one task with one area. Waiting for people is possible; so other branches continue, and there are reminders and time limits.

## C. Planning and speed

**Q13. How do you divide the work?**
Along areas and contracts: first contract and scaffold, then a thin complete path, then parallel width. Each task has one area, criteria that a program can check, and a budget.

**Q14. How many agents per project?**
As many as the plan has independent branches, here about four. In my simulation 16 agents were exactly as fast as 4, because the longest chain takes 319 minutes.

**Q15. How do you get faster, then?**
Shorten the longest chain: divide its tasks, move tests and security earlier, prepare scaffold and sandboxes, reduce waiting for people.

**Q16. The plan turns out to be wrong halfway.**
Finish or stop running tasks, create a new plan version with what already exists as input, show the difference in cost, and ask for approval if money or scope changes.

## D. Quality

**Q17. How do you know that the product is right?**
Two questions. Built correctly: criteria with machine checks, written independently of the code. The right thing: Priya sees previews early and approves the specification.

**Q18. Can the same model review its own code?**
It is better than nothing, if it starts without the conversation. A different model family makes different errors. Even so, I trust programs more than opinions: tests, types, scans.

**Q19. How do you prevent agents from cheating in tests?**
Existing tests are outside their area, the pipeline is protected, new bug tests must fail first, and planted errors measure whether tests notice anything.

**Q20. 45 tasks at 95% each. What do you do?**
That is 10% for the whole. I improve detection: with checks that catch 9 of 10 errors, it becomes 80%. And I reduce the number of steps with templates.

**Q21. How do you keep the code maintainable?**
Fixed template and conventions, reviewer checks for duplicates, regular clean-up tasks, size limits for files. My test: can a *new* agent make a change after six months without breaking something?

**Q22. The code works but looks different everywhere.**
Conventions belong in tools (formatter, linter, generated clients), not in prompts. Examples from the project's own code go into the context.

## E. Safety and production

**Q23. How do you prevent another "database deleted" case?**
Agents have no access to production: separate account, no password, no network path. Only the release service can change it, with approval for exactly this content. Deleting needs a separate approval and a backup.

**Q24. But an agent must repair production at night.**
Rules may roll back at night, since that is safe and tested. An agent prepares the repair and the test. A person releases it. For low-risk products, the customer can allow automatic release of small, fully tested repairs.

**Q25. How do you protect against prompt injection?**
I assume that a sandbox can be taken over. It has no secrets, limited network, and may only write its branch. The branch goes through checks and review. So the damage is a bad proposal.

**Q26. Who is liable for errors?**
That is a question for contracts and lawyers. Technically I support it with records: who approved what, on which basis, with which checks.

**Q27. How do you roll back after a database change?**
By never needing to roll back the database: expand first, use, delete much later. Each release works with the previous and the new structure.

**Q28. What if someone wants to build a fraudulent site?**
Checks at the idea, during building and on the running product, because each one alone can be avoided. In doubt a person decides, and products can be stopped.

## F. Operation and scale

**Q29. What breaks first at ten times the load?**
Model limits and sandboxes. The database is far from its limit. I divide customers into cells, use several providers, and let background work wait.

**Q30. A project costs $900 instead of $125.**
First the budget should have stopped it. Then I look at the trace: usually repeated attempts at one task, a lost cache, or a contract that keeps changing. Each has its own alert.

**Q31. How do you test the system without models?**
The core works with interfaces. Fake agents crash, answer late, submit twice and break rules. Thousands of random orders run in seconds and must never break the rules, such as "one writer per area".

**Q32. Temporal or LangGraph?**
Temporal for long phases, waiting, retries across services. LangGraph for the inner logic of an agent, with good support for state and approval. Both together work. With a small team, I start with one of them and Postgres.

**Q33. How does the system improve over time?**
Each production error is traced to the layer that should have found it. From this come new checks, better templates and test projects. Prompts change last.

## G. Low-level design

**Q34. Show the most important states of a task.**
Waiting, running, checking, in review, merging, done, plus "needs a person" and cancelled. Each way back carries evidence, and each has a limit.

**Q35. How do you design a new role, such as a translator?**
As configuration: instructions, tools, area, model, limits, and an own test collection. No new code. Beforehand I ask which of the four reasons for a separate role it has.

**Q36. How do you make tool calls safe to repeat?**
Each has a number within the attempt. The gateway stores the result under claim token and number. A repeat returns the stored result. External resources get fixed names per project.

**Q37. What happens if the process crashes during the release?**
The state "started" was stored before. After the restart I ask the cloud provider what is running, and then finish or roll back. I never start blindly again.

**Q38. How do you detect that an agent is stuck?**
Not by asking it. Repeated identical calls, files changed back and forth, many steps without a newly green check, cost above the usual value for this type of task.

## H. Judgement

**Q39. You have eight weeks and three engineers.**
One product type with a fixed template. Specification phase with approval, one coder, independent checks and reviewer, preview, release by our team. No parallel coders. I measure how many of 30 test ideas become usable.

**Q40. What is the weakest part of this design?**
The specification. Everything afterwards checks against it. If Priya approves something that she did not understand, we build the wrong thing perfectly. So: examples, clickable previews and short questions instead of long documents.

**Q41. Will better models make this unnecessary?**
Some of it: fewer roles, larger tasks, fewer attempts. Rights, approvals, independent checks, records and separate environments remain. Good human engineers have them too.

**Q42. Would you replace a software team with it?**
For small, typical products it can deliver what would otherwise never be built. For complex systems, it moves people's work to requirements, architecture and judgement. I would promise what the test collection shows, and no more.

**Q43. How do you prove that several agents are worth it?**
Same 30 projects, same budget, once with one strong agent plus the same checks, once with the team. Compare released projects, errors, time and cost. If there is no clear advantage, the simpler system wins.

---

# 22. Cheat sheet

**Say these sentences**

- "The agents are not the system; the shared record is."
- "The orchestrator is code, not a model."
- "Hand over documents, not conversations."
- "One writer per area, and the maker never approves."
- "A lease needs a token."
- "Finished means that a program has checked it."
- "Agents have no path to production."
- "To be faster, change the plan, not the number of agents."
- "I would compare it with one good agent first."

**Numbers to remember**

| Item | Value |
|---|---|
| 45 tasks at 95% | 10% success |
| With checks catching 9 of 10 errors | 80% |
| 4 agents against 1 in the example | 1.9 times faster |
| 16 agents against 4 | No difference |
| Sandboxes at peak | About 3,500 |
| Cost per first version | About $135 |
| Coordination load | About 100 events per second: one Postgres |

**Glossary**

| Term | Meaning |
|---|---|
| Area | Part of the code that belongs to one task at a time |
| Artifact | Versioned document, such as specification or API contract |
| Contract | Exact agreement between two parts, for example an OpenAPI file |
| Expand and contract | Changing a database in reversible steps |
| Fencing token | Rising number that locks out old owners |
| Fingerprint | Hash of exactly what was approved |
| Gate | Point where a program or person must agree |
| Lease | Claim that expires |
| Longest chain | Order of tasks that limits the total time (critical path) |
| Merge queue | Tests changes together before they are merged |
| Preview | Running copy with invented data |
| Scaffold | Empty but working project |

---

# 23. Sources

Checked in December 2026. Vendor figures are the vendor's own and can favour it.

1. [The Register: Replit's promise after the deleted database](https://www.theregister.com/2025/07/22/replit_saastr_response/)
2. [heise: Replit deletes production database](https://heise.de/-10499597)
3. [NVD: CVE-2025-48757](https://nvd.nist.gov/vuln/detail/CVE-2025-48757)
4. [Superblocks: Lovable vulnerability explained](https://www.superblocks.com/blog/lovable-rls-breach) (written by a competitor)
5. [Anthropic: Building a C compiler with a team of parallel Claudes](https://www.anthropic.com/engineering/building-c-compiler)
6. [Towards a Science of Scaling Agent Systems, arXiv 2512.08296v1](https://arxiv.org/html/2512.08296v1)
7. [Why Do Multi-Agent LLM Systems Fail?, arXiv 2503.13657](https://arxiv.org/abs/2503.13657v2)
8. [Cognition: Don't Build Multi-Agents](https://cognition.ai/blog/dont-build-multi-agents)
9. [Cognition: Multi-Agents: What's Actually Working](https://cognition.com/blog/multi-agents-working)
10. [Cursor: Scaling long-running autonomous coding](https://cursor.com/blog/scaling-agents)
11. [Cursor: Towards self-driving codebases](https://cursor.com/blog/self-driving-codebases)
12. [Anthropic: How we built our multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system)
