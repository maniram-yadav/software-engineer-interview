# ChatGPT-Scale Chat and Inference Platform: Complete System Design

A system design for a consumer chat product with a billion users and the inference platform beneath it, written for AI engineer interviews.

**How to read the numbers.** Figures with a linked source are published. Everything else is a planning assumption: say so in an interview, and replace it with load tests in real life. Labs publish only part of their internals, so this is "how I would build it", not a description of OpenAI's code.

**Viewing the diagrams.** They are written in Mermaid. GitHub, GitLab, Notion, Obsidian and mermaid.live render them.

**Related documents in this series.** GPU mathematics, quantisation, kernels and engine tuning are covered in `Inference_Engineering_Complete_Guide.md`. This document covers the **whole platform**: product, state, streaming, routing, scheduling, capacity, safety and operations.

## Contents

1. [The problem in one page](#1-the-problem-in-one-page)
2. [Requirements](#2-requirements)
3. [Capacity estimation](#3-capacity-estimation)
4. [High-level architecture](#4-high-level-architecture)
5. [Life of a message](#5-life-of-a-message)
6. [Deep dive: streaming that survives bad networks](#6-deep-dive-streaming-that-survives-bad-networks)
7. [Deep dive: conversation storage](#7-deep-dive-conversation-storage)
8. [Deep dive: the inference engine layer](#8-deep-dive-the-inference-engine-layer)
9. [Deep dive: routing requests to GPUs](#9-deep-dive-routing-requests-to-gpus)
10. [Deep dive: scheduling, fairness and limits](#10-deep-dive-scheduling-fairness-and-limits)
11. [Deep dive: capacity, regions and scaling](#11-deep-dive-capacity-regions-and-scaling)
12. [Context, memory, tools and long tasks](#12-context-memory-tools-and-long-tasks)
13. [Latency](#13-latency)
14. [Data model and APIs](#14-data-model-and-apis)
15. [Case catalogue](#15-case-catalogue)
16. [Cross-cutting concerns](#16-cross-cutting-concerns)
17. [Build or buy, and rollout plan](#17-build-or-buy-and-rollout-plan)
18. [How to present this in 45 minutes](#18-how-to-present-this-in-45-minutes)
19. [Interview questions and answers](#19-interview-questions-and-answers)
20. [Cheat sheet](#20-cheat-sheet)
21. [Sources](#21-sources)

---

# 1. The problem in one page

**Running example.** Leo is on a train. He opens a chat he started yesterday on his laptop and asks: *"Now make the plan cheaper."* Words appear within a second. The train enters a tunnel, the connection drops, and it returns ten seconds later. The answer is complete, and nothing was lost.

| What this moment demands | Why it is hard |
|---|---|
| Yesterday's chat on another device | Durable state for a billion people |
| Words within a second | The model must first re-read the whole conversation |
| Smooth text for 30 seconds | One request holds GPU memory all that time |
| Survives the tunnel | The connection and the generation must be separate things |
| Affordable for free users | Every word costs GPU time |
| Safe | Checks may not add noticeable delay |

**The core insight:** this is two systems joined by a stream. One is a **classic web system** with millions of cheap, short requests and precious data. The other is a **GPU factory** with slow, stateful, expensive requests and disposable data. Design, scale and protect them separately.

```mermaid
flowchart TB
    U["Users<br/>web, mobile, desktop"] <-->|"messages, streams"| P["Chat product<br/>accounts, chats, files, tools"]
    D["Developers"] <-->|"API"| G["Inference platform<br/>routing, GPUs, models"]
    P <-->|"prompts, tokens"| G
    R["Research"] -->|"new model versions"| G
    G -->|"usage, quality"| R
```

## Three public incidents to know

| Incident | What happened | Lesson |
|---|---|---|
| **March 2023** | A bug in a Redis client library let some users see chat titles of other active users. Cancelled requests left data behind in shared connections [[1]](#21-sources) | Isolation must also hold when requests are cancelled |
| **December 2024** | A new monitoring service overloaded the Kubernetes control planes. All services were down or degraded for over four hours [[2]](#21-sources) | Serving must not depend on the control plane |
| **June 2025** | A routine operating system update cut the network of many GPU servers. ChatGPT errors peaked at about 35% [[3]](#21-sources) | Roll out infrastructure in small steps, like code |

None of these was a model problem.

---

# 2. Requirements

## 2.1 Questions to ask the interviewer first

1. The product, the inference platform, or both? *Both. Ask where to go deep.*
2. How many users? *About a billion a week.*
3. One model or several? *Several: a small one, a large one and a reasoning mode.*
4. Also a developer API? *Yes, on the same GPUs.*
5. Files, images, tools? *Yes, at a high level.*
6. Do we train the models? *No. We receive checkpoints.*

## 2.2 Functional requirements

- Send a message and stream the answer. Stop, retry, edit and branch.
- See all chats on all devices, search them, share and delete them.
- Choose a model, or let the system choose.
- Upload files, use web search and code execution, remember preferences.
- Long tasks that continue after the app is closed.
- Free, paid, business and API tiers with different limits.

## 2.3 Non-functional requirements

| Concern | Target |
|---|---|
| Time to first token (TTFT), instant mode | p50 ≤ 600 ms, p95 ≤ 2 s |
| Time per output token (TPOT) | p50 ≤ 45 ms, or about 22 tokens per second |
| Reasoning mode | A progress signal within 1 s |
| Chat history available | 99.99% |
| Sending messages available | 99.9%, with graceful degradation |
| Accepted messages lost | None |
| Data shown to the wrong user | None |
| Cost | Tracked per message and tier |

> **Interview tip:** 22 tokens per second is roughly 16 words per second, faster than most people read. For visible text, a quick *start* matters more than a faster *finish*. For hidden reasoning and agents the opposite is true.

---

# 3. Capacity estimation

## 3.1 What is public

OpenAI announced more than 1 billion weekly users in August 2026 [[4]](#21-sources), and 1.2 billion were reported in September [[5]](#21-sources). The last widely quoted volume is 2.5 billion prompts per day, from mid-2025 [[5]](#21-sources).

## 3.2 Traffic

**Assumptions:** 3B messages per day; average input 3,000 tokens, since every turn re-sends the conversation; average output 700 tokens, including hidden reasoning on some messages.

| Quantity | Calculation | Result |
|---|---|---|
| Messages per second, average | 3B ÷ 86,400 | ≈ 35,000 |
| Peak | × 2, since the world's time zones flatten it | ≈ 70,000 |
| Output tokens per second at peak | 69,400 × 700 | ≈ 49M |
| Input tokens per second at peak | 69,400 × 3,000 | ≈ 208M |
| Input to compute at a 60% cache hit rate | × 0.4 | ≈ 83M |
| Stream duration | TTFT + 700 × 45 ms | ≈ 32 s |
| Streams open at peak | 69,400 × 32 (Little's Law) | ≈ 2.2M |
| New data per day | 3B × 6 KB | 18 TB, ≈ 6.6 PB per year before copies |

## 3.3 GPUs

DeepSeek published production figures for a 671B mixture-of-experts model: about 14,800 output tokens per second on a decode node with eight H800 GPUs [[6]](#21-sources). An analysis of the same report gives 32,200 *computed* input tokens per second on a prefill node, and 88 parallel requests per decode GPU [[7]](#21-sources). I use these as a reality check for our large model.

| Step | Calculation | Result |
|---|---|---|
| Prefill nodes | 83.3M ÷ 32,200 | ≈ 2,590 |
| Decode nodes | 48.6M ÷ 14,800 | ≈ 3,280 |
| GPUs, everything on the large model | 5,870 × 8 | ≈ 47,000 |
| With 30% headroom | × 1.3 | ≈ 61,000 |
| 75% of tokens on a model that is 4× cheaper | × 0.4375 | ≈ **27,000** |

**Cross-check:** 3,280 decode nodes × 8 GPUs × 88 requests ≈ 2.3M parallel streams. Little's Law asked for 2.2M. Two independent routes agree, so the estimate is plausible.

**What the numbers tell us**

1. **Model choice per message is the largest lever.** Sending easy questions to a small model more than halves the fleet.
2. **Without the prefix cache, prefill needs 2.5 times as many nodes.** So routing must respect the cache.
3. **Open streams, not requests per second, define decode capacity.**
4. The web part is large but ordinary. The GPU part is unusual and dominates cost.

---

# 4. High-level architecture

**Product plane: precious data, cheap requests**

```mermaid
flowchart TB
    C["Clients"] --> E["Edge<br/>TLS, attack protection"]
    E --> GW["API Gateway<br/>sign-in, limits"]
    GW --> CH["Chat Service"]
    GW --> ST["Stream Service"]
    CH <--> DB[("Conversation store")]
    CH <--> AC["Accounts, plans,<br/>usage"]
    CH --> OR["Orchestrator<br/>context, tools, safety"]
    OR <--> TO["Tools<br/>search, code, files"]
    OR <--> ME["Memory and<br/>file retrieval"]
    OR -->|"token request"| IG["Inference Gateway"]
    OR -->|"numbered chunks"| SB[("Stream buffer")]
    SB --> ST
    ST -->|"live text"| C
```

**Inference plane: disposable data, expensive requests**

```mermaid
flowchart TB
    IG["Inference Gateway<br/>chat product and API"] --> AD["Admission<br/>token limits, priority"]
    AD --> GR["Global Router<br/>model, region, cell"]
    GR --> CR["Cell Router<br/>cache and load aware"]
    CR --> PF["Prefill workers<br/>read the prompt"]
    CR --> DE["Decode workers<br/>write tokens"]
    PF -->|"KV cache transfer"| DE
    PF <--> KV[("KV cache tiers<br/>CPU memory, SSD")]
    DE -->|"tokens"| IG
    MR[("Model registry<br/>weights, versions")] -.-> PF
    MR -.-> DE
    CP["Capacity planner<br/>and autoscaler"] -.-> CR
```

| Component | Job | Why separate |
|---|---|---|
| **Chat Service** | Chats, messages, edits | Must work even when no GPU answers |
| **Stream Service** | Holds 2M+ open connections | Connections drop constantly; generation must not care |
| **Orchestrator** | Runs one answer: context, model, tools | Survives as a job, independent of the client |
| **Inference Gateway** | One entrance for product and API | Shared limits, metering, model names |
| **Routers** | Choose region, cell and replica | Their quality decides cache hits and tail latency |
| **Prefill and decode workers** | GPU work | Different bottlenecks, so sized separately |
| **KV cache tiers** | Keep old conversations' model state | Cheaper than recomputing |
| **Model registry** | Immutable model versions | Rollback in minutes |

**Four rules that shape everything**

1. **Save the user's message before asking a GPU.**
2. **The generation belongs to the server, not to the connection.**
3. **GPU state can always be thrown away and rebuilt from text.**
4. **Build cells.** A cell is an independent copy of the inference stack with a few thousand GPUs. A fault stays inside its cell.

---

# 5. Life of a message

```mermaid
sequenceDiagram
    autonumber
    participant U as Leo's phone
    participant C as Chat Service
    participant O as Orchestrator
    participant R as Routers
    participant P as Prefill worker
    participant D as Decode worker
    participant S as Stream buffer
    U->>C: message, client ID m-77, parent message
    C->>C: check plan, save message
    C-->>U: accepted, answer ID a-88
    C->>O: start job a-88
    par
        O->>O: load chat, memory, settings
    and
        O->>O: safety check, choose model
    end
    O->>R: prompt, priority, budget
    R->>P: replica that holds most of this chat's cache
    P->>P: compute only the new part
    P->>D: hand over KV cache
    loop every step
        D-->>O: new tokens
        O->>S: chunk with number
        S-->>U: chunk
    end
    O->>C: save final answer and usage
```

**What Leo's tunnel changes: nothing on the server.** The job continues to write into the buffer. His phone reconnects and asks for everything after chunk 41.

---

# 6. Deep dive: streaming that survives bad networks

## 6.1 Separate generation from connection

The naive design holds one HTTP request from phone to GPU. When the phone disconnects, either the answer is lost or the GPU writes for nobody.

```mermaid
flowchart TB
    A["Orchestrator job a-88"] -->|"append 1, 2, 3 ..."| B[("Stream buffer<br/>kept for minutes")]
    B --> C["Stream server 1"] --> D["Phone<br/>drops at chunk 41"]
    B --> E["Stream server 2"] --> F["Phone returns<br/>resume after 41"]
    B --> G["Stream server 3"] --> H["Laptop opens<br/>the same chat"]
    A --> I[("Conversation store<br/>final answer")]
```

- Every chunk has a **sequence number**. The client reconnects with the last one it has. Server-sent events have a standard header for this, `Last-Event-ID`.
- After the buffer expires, the client simply loads the saved answer.
- Several devices can watch the same answer.
- Any stream server can serve any client, so deploying one only causes a quick reconnect.

## 6.2 SSE or WebSocket?

| | Server-sent events | WebSocket |
|---|---|---|
| Direction | Server to client | Both |
| Works through proxies | Very well, it is plain HTTP | Usually |
| Resume | Built-in idea | Build it yourself |
| Good for | Text answers | Voice, live collaboration |

**Choice:** SSE for text. Stop and new messages are ordinary requests.

## 6.3 Details that matter

- **Combine tokens** into a chunk every 30 to 50 ms. One event per token wastes bandwidth, since the wrapping is larger than the token.
- **Turn off proxy buffering**, or users see nothing and then everything.
- **Send a heartbeat** about every 15 seconds during reasoning, or middleboxes close the connection.
- **Slow clients** must not slow the GPU. The buffer absorbs the difference.
- **Stop means stop.** The Stop button cancels the job, and the decode slot becomes free at the next step. A *disconnect* is not a stop: continue for ordinary answers. For API clients, cancel on disconnect.
- **Save partial answers.** After a stop or a failure, the text so far is stored and marked.
- **Reconnect storms.** If a stream server with 50,000 connections fails, clients wait a random time before reconnecting.

---

# 7. Deep dive: conversation storage

## 7.1 A chat is a tree

Editing an earlier message or pressing "retry" creates a branch. Each message stores its parent; the chat stores the current end.

```mermaid
flowchart TB
    A["User: plan a trip"] --> B["Answer 1"]
    A --> C["Answer 2, retry"]
    B --> D["User: make it cheaper"]
    D --> E["Answer"]
    B --> F["User, edited: make it shorter"]
    F --> G["Answer, current end"]
```

Messages never change after they are complete. That makes caching, replication and prompt building simple.

## 7.2 Where to store it

| Data | Access pattern | Store |
|---|---|---|
| Messages | Read a whole chat, append | Sharded wide-column or document store, partitioned by chat ID |
| Chat list | Newest 30 for one user | Same store, partitioned by user ID, sorted by time |
| Accounts, plans, payments | Relations, transactions | Postgres |
| Live streams | Append, read tail, expire | Redis Streams or similar |
| Files | Large, rarely read | Object storage |
| Search over own chats | Text and meaning | Search index partitioned by user |
| Usage | Append only, sum | Kafka, then analytics store |

**Do you need sharding from day one?** OpenAI reported serving 800 million users with *one* primary PostgreSQL instance and almost 50 read replicas, at millions of queries per second [[8]](#21-sources). The lesson is to keep writes low, move reads to replicas, and shard what actually grows. The weak point is that a single writer does not scale for writes. Our message volume of up to 140,000 writes per second (question and answer at peak) goes to a sharded store.

## 7.3 Correctness

- **Idempotent send.** The client creates the message ID. A retry after a lost reply returns the existing answer instead of generating twice.
- **Two devices at once.** Both messages have the same parent, so they become two branches. Nothing is overwritten.
- **Read your own writes.** After sending, read from the primary or carry a version token, so that a lagging replica does not hide the new message.
- **Delete.** Hide at once, then remove from the store, search, files, memory and caches in a tracked job. Backups expire on schedule.
- **Isolation.** Every read checks the owner *on the returned record*, not only in the query. This cheap check would catch the March 2023 kind of error.

---

# 8. Deep dive: the inference engine layer

## 8.1 Two different jobs

| | Prefill | Decode |
|---|---|---|
| Work | Read the whole prompt at once | Write one token per step |
| Limited by | Compute | Memory bandwidth and capacity |
| User feels | Time to first token | Speed of the text |
| Batch by | Tokens | Many requests |

Mixed on one GPU, a long prompt makes everyone else's text stutter.

```mermaid
flowchart TB
    subgraph A["Together, with chunked prefill"]
        direction LR
        A1["Long prompt<br/>cut into pieces"] --> A2["Each step: one piece<br/>plus all decodes"]
    end
    subgraph B["Separated, or disaggregated"]
        direction LR
        B1["Prefill pool"] -->|"KV cache over<br/>fast network"| B2["Decode pool"]
    end
    A ~~~ B
```

**Choice:** separated for the large models at our scale, because each pool can be sized and tuned alone. Together for small models and low traffic, because it is simpler and needs no transfer. Short prompts can skip the separate pool entirely.

## 8.2 The techniques, and what each one buys

| Technique | Helps | Cost |
|---|---|---|
| Continuous batching | Throughput: requests join and leave at every step | Scheduler complexity |
| Paged KV cache | More parallel requests per GPU | Small overhead |
| Prefix cache | TTFT and prefill cost | Routing must cooperate |
| Low-precision weights | Memory and speed | Small quality risk, test it |
| Compressed attention (GQA, MLA) | Much smaller KV cache | Chosen when the model is trained |
| Mixture of experts | Less compute per token | Balancing experts across GPUs |
| Speculative decoding | TPOT | Extra compute; weak at full load |
| Structured output | Valid JSON and tool calls | Some CPU time per token |

## 8.3 Memory decides how many users fit

From the inference guide: a Llama-3-70B needs 320 KiB of KV cache per token, so a 4,000-token chat holds about 1.25 GiB. A design with compressed attention such as DeepSeek-V3 needs about 70 KB (61 layers × 576 values × 2 bytes). With 88 chats of 3,700 tokens, that is 23 GB on an 80 GB GPU.

## 8.4 The KV cache hierarchy

Leo returns after 20 minutes. Is his chat still in GPU memory? Surely not. But it may be one level lower.

```mermaid
flowchart TB
    A["Prompt arrives"] --> B{"Prefix in<br/>GPU memory?"}
    B -->|"Yes"| C["Use at once"]
    B -->|"No"| D{"In CPU memory<br/>of this node?"}
    D -->|"Yes"| E["Copy up,<br/>milliseconds"]
    D -->|"No"| F{"On SSD or a<br/>neighbour node?"}
    F -->|"Yes, and loading beats<br/>computing"| G["Load over<br/>fast network"]
    F -->|"No"| H["Compute again<br/>from text"]
```

- The cache holds no truth. It can always be rebuilt from the saved text.
- The key contains the model version, the precision, the isolation group and the hash of all tokens before it. A new model version starts with a cold cache.
- Keep by *value*: expected reuse × compute saved ÷ size. Long recent chats win over short old ones.

---

# 9. Deep dive: routing requests to GPUs

## 9.1 Why ordinary load balancing fails

Requests differ by a factor of 1,000 in cost, last up to minutes, and are much cheaper on the replica that remembers the chat. Round robin ignores all three facts.

Red Hat reports that cache-aware routing in llm-d cut TTFT by more than 99% and more than doubled throughput in shared-prefix benchmarks [[9]](#21-sources). An independent test adds the necessary caution: on repeated prefixes median TTFT fell from 834 ms to 115–132 ms, but **with unique prompts no router beat plain load balancing on the median** [[10]](#21-sources). The gain comes from reuse, not from magic.

## 9.2 Three levels of decisions

```mermaid
flowchart TB
    A["Request"] --> B["Which model?<br/>user choice, difficulty, plan"]
    B --> C["Which region and cell?<br/>data rules, capacity, distance,<br/>where the chat was last served"]
    C --> D["Which replica?<br/>predicted time to first token"]
    D --> E{"Prediction above<br/>the target?"}
    E -->|"No"| F["Send"]
    E -->|"Yes"| G["Queue by priority,<br/>other cell, or smaller model"]
```

**Replica choice.** Predict for each candidate:

`TTFT = queue time + (prompt tokens − cached tokens) ÷ measured speed + loading time`

Choose the smallest. One formula covers cache, load and hardware differences.

## 9.3 Runnable example

Python standard library only. Eight replicas, chats that grow each turn, and a few heavy agent chats.

```python
import random
from collections import OrderedDict

REPLICAS, SPEED, CACHE = 8, 20_000, 60          # prefill tokens/s, cached chats per replica
SYSTEM = 1_000                                  # shared system prompt, cached everywhere


def workload(n=6_000, rate=24, seed=7):
    """Chats that grow each turn. A few heavy agent chats send most of the tokens."""
    rng, now, size = random.Random(seed), 0.0, {}
    for _ in range(n):
        now += rng.expovariate(rate)
        heavy = rng.random() < 0.15
        user = ("agent", rng.randrange(6)) if heavy else ("chat", rng.randrange(300))
        number, tokens = size.get(user, (0, SYSTEM))
        tokens += 2_500 if heavy else 400
        if tokens > 40_000:                     # too long: the user starts a new chat
            number, tokens = number + 1, SYSTEM + 400
        size[user] = number, tokens
        yield now, (*user, number), tokens


class Replica:
    def __init__(self, speed):
        self.speed, self.free_at, self.cache = speed, 0.0, OrderedDict()

    def wait(self, now):
        return max(0.0, self.free_at - now)

    def missing(self, chat, new):
        """Prompt tokens that are not cached here and must be computed."""
        return new - self.cache.get(chat, SYSTEM)

    def predict(self, now, chat, new):
        """Expected time to first token: queue plus prefill."""
        return self.wait(now) + self.missing(chat, new) / self.speed

    def run(self, now, chat, new):
        ttft = self.predict(now, chat, new)
        self.free_at = now + ttft
        self.cache[chat] = new
        self.cache.move_to_end(chat)
        if len(self.cache) > CACHE:
            self.cache.popitem(last=False)
        return ttft


def simulate(policy, slow):
    pool = [Replica(SPEED * (slow if i == 0 else 1)) for i in range(REPLICAS)]
    ttfts, computed, total = [], 0, 0
    for i, (now, chat, new) in enumerate(workload()):
        if policy == "round robin":
            r = pool[i % REPLICAS]
        elif policy == "sticky":                    # same chat, same replica, always
            r = pool[(chat[1] + 3 * (chat[0] == "agent")) % REPLICAS]
        else:
            r = min(pool, key=lambda p: p.predict(now, chat, new))
        computed += r.missing(chat, new)
        total += new
        ttfts.append(r.run(now, chat, new))
    ttfts.sort()
    p50, p95 = (1000 * ttfts[int(q * len(ttfts))] for q in (.5, .95))
    print(f"  {policy:12} cache hit {1 - computed / total:4.0%}"
          f"   TTFT p50 {p50:6.0f} ms   p95 {p95:7.0f} ms")


for title, slow in (("All replicas healthy", 1), ("One replica at 10% speed", 0.1)):
    print(title)
    for policy in ("round robin", "sticky", "predicted"):
        simulate(policy, slow)
```

Output:

```text
All replicas healthy
  round robin  cache hit  38%   TTFT p50    280 ms   p95    1575 ms
  sticky       cache hit  90%   TTFT p50     20 ms   p95     125 ms
  predicted    cache hit  84%   TTFT p50     20 ms   p95     239 ms
One replica at 10% speed
  round robin  cache hit  38%   TTFT p50    360 ms   p95  645589 ms
  sticky       cache hit  90%   TTFT p50     20 ms   p95   56531 ms
  predicted    cache hit  84%   TTFT p50     20 ms   p95     239 ms
```

**Read this carefully, because it is a good interview discussion.**

- Round robin destroys the cache. Chats meet a cold replica again and again.
- Simple stickiness is excellent *while everything is healthy*, even a little better than prediction.
- When one replica slows down, sticky users are stuck with it. Prediction walks around the problem. (In the last case, the slow replica's queue simply grows without end, hence the absurd numbers.)
- Real systems therefore start from stickiness and leave when the predicted wait is too long.

The model is simplified: it ignores decode and assumes perfect knowledge. Real routers work with data that is slightly old, so they should choose between the best few at random. Otherwise, all routers rush to the same "best" replica at once.

---

# 10. Deep dive: scheduling, fairness and limits

## 10.1 Count tokens, not requests

One request may cost 100 tokens or 200,000. The limiter therefore works in tokens: **reserve** an estimate at the start (input plus maximum output, weighted by price), then **settle** with the true number at the end. Without settling, users are punished for high output limits.

| Limit | Protects |
|---|---|
| Messages per hours for a plan | Business model |
| Tokens per minute for an API key | Fairness, planning |
| Parallel streams per user | Decode memory |
| Maximum output and reasoning tokens | Runaway cost |

Counters live in a regional store, with small local allowances so that not every request needs a round trip. Slightly inexact limits are acceptable; slow ones are not.

## 10.2 Priority classes

```mermaid
flowchart TB
    A["Business and<br/>reserved API"] --> S["Scheduler"]
    B["Paid interactive"] --> S
    C["Free interactive"] --> S
    D["Background tasks"] --> S
    E["Batch jobs"] --> S
    S --> F{"Free capacity?"}
    F -->|"Plenty"| G["Run everything"]
    F -->|"Tight"| H["Pause batch,<br/>then background"]
    F -->|"Scarce"| I["Smaller model or queue<br/>for free users"]
    F -->|"Critical"| J["Reject early<br/>with retry time"]
```

- **Weighted fairness inside each class**, so that one heavy customer cannot fill it.
- **Reserve a minimum** for lower classes, or they starve for hours.
- **Batch work fills the night.** It runs with a discount, can be paused at any time and raises utilisation.
- **Reject early.** An error after 50 ms is better than one after 30 seconds. A queue longer than the user's patience only produces work that nobody reads.

## 10.3 Overload inside a replica

When KV memory is full, the engine must pause somebody. Options: move the KV cache to CPU memory, or drop it and compute it again later. Prefer the newest request with the lowest priority. Better still, admit less: *a replica at 95% memory is slower for everyone than one at 85%.*

---

# 11. Deep dive: capacity, regions and scaling

## 11.1 Regions and cells

```mermaid
flowchart TB
    G["Global routing"]
    G --> A["Region A"]
    G --> B["Region B"]
    G --> C["Region EU<br/>EU data stays here"]
    A --> A1["Cell A1"]
    A --> A2["Cell A2"]
    B --> B1["Cell B1"]
    B --> B2["Cell B2"]
    C --> C1["Cell C1"]
    C --> C2["Cell C2"]
```

- **Conversation data has a home region** near the user, with a copy elsewhere under the same legal rules.
- **GPU work may travel.** 100 ms of extra network is small next to generation. Send a prompt to a distant region with free GPUs, if the user's data rules allow it. It loses the cache, so move whole chats rather than single messages.
- **Follow the sun.** When Asia sleeps, its GPUs serve Europe.
- **Size for the loss of a cell without users noticing, and the loss of a region with degradation.** Keeping a full region of idle GPUs is too expensive. Smaller models for free users during such hours are the affordable plan.

## 11.2 Autoscaling is different with GPUs

| Ordinary web service | GPU model server |
|---|---|
| Starts in seconds | Minutes: machine, image, weights, warm-up |
| Unlimited cloud capacity | GPUs are bought months ahead |
| CPU use is a good signal | GPU "utilisation" shows 100% with one request |

**Good signals:** tokens waiting in the queue, KV memory in use, predicted TTFT against target.

**Loading a 671 GB model** at 10 GB/s takes 67 seconds, at 1 GB/s over 11 minutes. So: keep weights on local SSD, copy between neighbours, load in parallel, and precompile. Then scaling becomes mostly **moving GPUs between models**: a warm node swaps the large model for the small one as demand shifts.

```mermaid
flowchart TB
    A["Forecast by hour,<br/>region, model"] --> B["Plan: GPUs per model<br/>and per pool"]
    B --> C["Shift nodes<br/>ahead of the peak"]
    D["Live signals:<br/>queue, KV memory"] --> E{"Forecast wrong?"}
    E -->|"A little"| F["Pause batch,<br/>shift nodes"]
    E -->|"Badly"| G["Degrade by plan,<br/>call a human"]
    C --> D
```

## 11.3 Launch day

New feature, ten times the traffic, and everyone wants the new model.

1. Release by percentage and plan, not to the world at once.
2. Prepare switches: smaller images, lower limits, queue with an honest waiting time.
3. Pre-warm caches and capacity.
4. Watch the databases too. Launch traffic writes a lot, and storage can fail before the GPUs do.

---

# 12. Context, memory, tools and long tasks

## 12.1 Building the prompt for the cache

```text
1. System rules, tool definitions      same for all users of a version   } cached
2. User settings and memory            changes rarely                    } cached per user
3. Conversation, oldest first          only grows                        } cached per chat
4. Fresh results: files, search        new
5. The new message                     new
```

**Never put the current time at the top.** It would change the prefix and invalidate everything after it. The same applies to unstable ordering of tools or JSON keys.

**When the chat is too long:** summarise the older part *once*, in a big step, and continue from there. Dropping one old message every turn changes the prefix every turn and ruins the cache.

## 12.2 Memory

Small facts the user can see, edit and delete. Written in the background after a chat, stored per user, loaded as a short block. Off in temporary chats. Treat memory as data: a web page must not be able to plant instructions in it.

## 12.3 Tools

The orchestrator runs a loop: model, tool call, tool result, model. Each round trip is a new model request, so good cache hits matter even more.

- **Code execution** runs in a small virtual machine per session: no access to our network, limits on CPU, memory and time, destroyed afterwards.
- **Web search** results are untrusted text.
- While a slow tool runs, **give the GPU slot back** and keep the KV cache in CPU memory.

## 12.4 Tasks that take minutes or hours

```mermaid
stateDiagram-v2
    [*] --> Queued
    Queued --> Running: worker takes lease
    Running --> Waiting: tool, question or approval
    Running --> Done: finished
    Running --> Failed: budget used up
    Done --> [*]
    Failed --> [*]
```

A waiting job runs again when the tool result or the user's reply arrives. If a worker is lost, the job returns to the queue and resumes from its last checkpoint. A job can be cancelled at any time. Save a checkpoint after each step, use idempotency keys for tool actions, and notify the user at the end. These jobs run in the background class and fill quiet hours.

---

# 13. Latency

## 13.1 Budget to the first word

```mermaid
gantt
    title Median time to first token, instant mode (stage lengths in ms)
    dateFormat x
    axisFormat %-S.%L s
    section Product
    Network in and gateway 50 :a0, 0, 50ms
    Save message, load chat 25 :a1, after a0, 25ms
    Safety and model choice 60 :a2, after a1, 60ms
    Build prompt 10 :a3, after a2, 10ms
    section Inference
    Routing and queue 50 :a4, after a3, 50ms
    Prefill new tokens 150 :crit, a5, after a4, 150ms
    Move KV cache 20 :a6, after a5, 20ms
    First decode step 45 :a7, after a6, 45ms
    section Return
    Output check, network out 50 :a8, after a7, 50ms
```

**Sum of medians: 460 ms.** The target of 600 ms leaves room.

At p95, queueing and cache misses dominate. A cold 30,000-token chat needs a hundred times the prefill of a warm short one.

## 13.2 Levers in order

| Lever | Effect |
|---|---|
| Cache-aware routing, stable prefix | Removes most of the prefill |
| Short queues through admission control | Protects p95 |
| Load the chat when the user *opens* it, and warm its cache when they *start typing* | Hides several stages |
| Prefill pool separate from decode | No interference |
| Parallel safety check, streamed output check | No extra stage |
| Kept-open connections and nearby edge | Saves handshakes |

**Warming on typing** costs GPU time for messages that are never sent. Use it only with spare capacity.

## 13.3 Reasoning modes

Ten to sixty seconds before the answer. Show real progress ("Searching three sources"), allow the user to stop or skip, and set a thinking budget from the difficulty of the question. For these requests, optimise *total time* and tokens per second, not only TTFT.

---

# 14. Data model and APIs

```mermaid
erDiagram
    USER ||--o{ CONVERSATION : owns
    USER ||--|| PLAN : has
    USER ||--o{ MEMORY : keeps
    CONVERSATION ||--o{ MESSAGE : contains
    MESSAGE ||--o{ MESSAGE : parent_of
    MESSAGE ||--o{ ATTACHMENT : includes
    MESSAGE ||--o| GENERATION : produced_by
    GENERATION ||--o{ USAGE_EVENT : meters
    CONVERSATION {
        uuid id
        uuid user_id
        string home_region
        uuid current_message_id
        timestamp updated_at
    }
    MESSAGE {
        uuid id "created by the client"
        uuid parent_id
        string role
        json content
        string status "streaming, complete, stopped, failed"
    }
    GENERATION {
        uuid id
        string model_version
        string cell
        int input_tokens
        int cached_tokens
        int output_tokens
        int ttft_ms
        string finish_reason
    }
```

```text
POST   /v1/conversations/{id}/messages     {client_message_id, parent_id, content, model}
GET    /v1/generations/{id}/stream         SSE, Last-Event-ID to resume
POST   /v1/generations/{id}/cancel
GET    /v1/conversations?cursor=           list
DELETE /v1/conversations/{id}
POST   /v1/responses                       developer API, streaming or not
POST   /v1/batches                         cheap, done within 24 hours
```

**Stream events:** `started`, `progress`, `delta`, `tool`, `warning`, `completed` (with usage), `error` (with "retry possible: yes or no").

**Internal request to the inference layer:** tokens, model version, priority, deadline, maximum output, cache isolation group, trace ID. *No user name, no email.* The GPU side does not need to know who is asking.

---

# 15. Case catalogue

## User behaviour

| Case | Handling |
|---|---|
| Presses Send twice | Same client message ID, one answer |
| Presses Stop | Cancel job, free the slot, save partial text |
| Edits an old message | New branch |
| Retries because the answer was bad | New branch, log as a quality signal |
| Closes the app | Job continues, notification for long tasks |
| Same chat on two devices | Both can watch; two messages become two branches |
| Pastes a 300-page document | Store as file, retrieve relevant parts or use a long-context model |
| Very long chat | Summarise once in a large step |
| Sends 50 messages in a minute | Token and parallel limits |
| Shares a chat | Frozen copy without personal data such as memory |
| Temporary chat | No memory, no history, short retention |
| Deletes the account | Tracked deletion through all stores |

## Generation

| Case | Handling |
|---|---|
| Model repeats itself without end | Repetition detection, maximum tokens |
| Output limit reached | Mark it, offer "Continue" |
| Invalid JSON for a tool | Constrained decoding |
| Decode worker dies mid-answer | Resume elsewhere: prompt plus tokens sent so far |
| Text already shown becomes unsafe | Stop, replace with a notice |
| Different answers to the same question | Normal; sampling and batching both cause it |
| Empty or damaged output from a bad GPU | Health checks with known prompts, remove node |

## Infrastructure

| Case | Handling |
|---|---|
| Cell lost | Route to others, chats start with cold cache |
| Region lost | Move users, use smaller models |
| Conversation store slow | Continue the current chat from cache; hide the list |
| Conversation store down | Do not accept messages that cannot be saved |
| Stream buffer lost | Client falls back to reading the saved answer |
| Rate limit store down | Local allowances, stricter for new accounts |
| Safety service down | Fail closed for risky categories; small local model otherwise |
| Control plane down | Running servers continue with their last known configuration |
| Clients retry all at once | Random waiting, retry budgets, "retry after" header |
| New model version is worse | Roll back within minutes; old version stays warm |
| Cache is cold after a release | Shift traffic slowly, or the cold cache overloads prefill |

---

# 16. Cross-cutting concerns

## 16.1 Reliability

```mermaid
flowchart TB
    N["Normal service"] -->|"demand above plan"| A["Pause batch<br/>and background"]
    A -->|"still tight"| B["Shorter limits,<br/>less reasoning"]
    B -->|"still tight"| C["Smaller model<br/>for free users"]
    C -->|"critical"| D["Queue with<br/>honest waiting time"]
    N -->|"all GPUs unreachable"| E["Read-only mode:<br/>history still works"]
```

Each step is a tested switch with an owner. **Tell users when a smaller model answers.**

**Retry with care.** If each of three layers retries three times, one failure becomes 27 requests (3 × 3 × 3). Retry at one layer only, with a budget of about 10% extra traffic.

**GPUs fail often.** At 27,000 GPUs, daily hardware faults are normal. Detect them automatically (memory errors, slow links, wrong results on test prompts), drain, replace. A worker built from many GPUs fails if any single one fails, so keep these groups as small as the model allows.

**Control plane independence.** The December 2024 outage spread because DNS depended on the Kubernetes control plane [[2]](#21-sources). So: cached addresses, static fallback, limits on control plane calls, and an emergency route for engineers. **Regularly test serving with the control plane switched off.**

## 16.2 Security

```mermaid
flowchart TB
    subgraph U["Untrusted"]
        A["User text, files"]
        B["Web pages,<br/>tool results"]
    end
    subgraph P["Product zone"]
        G["Gateway"]
        O["Orchestrator"]
        X["Sandbox<br/>no internal network"]
    end
    subgraph I["Inference zone"]
        M["GPU workers<br/>no internet, no user identity"]
        W[("Encrypted weights")]
    end
    A --> G --> O
    B --> O
    O <--> X
    O <--> M
    W --> M
```

| Threat | Defence |
|---|---|
| Data of one user reaches another | Owner check on returned records; reset or discard connections after cancellation; tests with cancelled requests |
| **Timing attack on a shared prompt cache** | Share only the public system prompt; isolate everything else per user or organisation |
| Theft of model weights | Encryption, few people with access, outbound traffic limits, signed images |
| Account theft, stolen API keys | Second factor, leak scanning, spend limits, anomaly alerts |
| Bots and free tier abuse | Device signals, challenge, limits for new accounts |
| Attack with expensive prompts | Limits in tokens, admission before GPU work |
| Copying the model through its answers | Volume patterns, limits |
| Prompt injection through web pages | Results are data; confirmation for actions with effect |
| Escape from the code sandbox | Virtual machine boundary, one per session |

**The cache attack in one sentence:** if a prompt answers unusually fast, somebody else has sent the same text recently. Researchers found such sharing between users at seven API providers in a 2025 audit [[11]](#21-sources).

## 16.3 Safety

| Stage | Method | Delay |
|---|---|---|
| Input | Small classifier, parallel to preparation | Almost none |
| Model | Training and system rules | None |
| Output | Classifier on the stream, a few tokens behind | About one chunk |
| After | Stronger review of a sample and of flagged chats | None |

- For the most dangerous topics, hold the output until it has been checked. For the rest, check while streaming.
- Extra protection for minors and people in crisis, with local help information.
- Appeals and human review for account decisions.

## 16.4 Privacy and compliance

*Not legal advice; involve counsel.*

- Clear choice on use for training; business and API data excluded by default.
- Home region for storage *and* processing where promised. This also limits where GPU overflow may go.
- Short retention for prompts in the inference zone: memory only, no prompt text in engine logs.
- Export and deletion for users, with proof of completion.
- KV caches are personal data too. They expire, are encrypted on disk and belong to one isolation group.
- Staff access to chats only for a reason, with approval and an audit log.

## 16.5 Observability

```mermaid
flowchart LR
    T["Trace: message m-77"] --> A["Product<br/>save 12 ms, context 20 ms"]
    T --> B["Router<br/>cell A2, predicted 210 ms"]
    T --> C["Queue 35 ms"]
    T --> D["Prefill<br/>3,100 tokens, 2,400 cached"]
    T --> E["Decode<br/>412 tokens, 41 ms each"]
    T --> F["Stream<br/>1 reconnect"]
```

| Group | Metrics |
|---|---|
| User | TTFT, TPOT, stutter (longest pause), errors, stopped answers |
| Goodput | Tokens per second *within target*, not raw throughput |
| Cache | Hit rate by tokens, by tier; hit rate the router expected against the real one |
| GPU | KV memory used, batch size, queue in tokens, memory errors |
| Quality | Retry rate, ratings, automatic scores per version |
| Cost | Per message, per million tokens, per plan |

- Measure at the *client* as well. Servers cannot see proxy buffering or slow phones.
- Split by model version, region, cell, prompt length and plan.
- **Monitoring is itself a risk.** Roll it out in stages and limit its load, as the December 2024 incident shows.

## 16.6 Evaluation and model release

```mermaid
flowchart TB
    A["New checkpoint"] --> B["Convert, lower precision"]
    B --> C["Same quality as<br/>the original?"]
    C --> D["Quality and safety tests"]
    D --> E["Load test: goodput,<br/>cost, memory"]
    E --> F["Shadow traffic"]
    F --> G["1% of users,<br/>compare with control"]
    G --> H{"Quality, latency,<br/>cost, safety fine?"}
    H -->|"No"| R["Back to old version"]
    H -->|"Yes"| I["5%, 25%, 100%<br/>as caches warm up"]
```

- **Engine changes can change answers.** A new kernel, precision or batching bug may reduce quality without any error. Compare token probabilities with a reference, and run a small quality test on *production* servers every hour.
- **Ratings mislead.** People like agreement and flattery. Combine them with task success, expert review and long-term use.
- Keep the old version warm until the new one has survived a full weekly peak.

## 16.7 Deployment

- Application code: many times a day, by cell.
- Engine and drivers: one cell, wait, then more. Never two cells in one region at once.
- Operating system and network: the same discipline. The June 2025 incident was "a routine update" [[3]](#21-sources).
- Drain decode workers: accept nothing new, let answers finish (usually under a minute), move the rest by resuming them elsewhere.

## 16.8 Cost

At $3 per GPU-hour. One market index stood at $2.82 for an H100 in October 2026 [[12]](#21-sources); list prices of large providers are higher.

| Scenario | GPUs | Per day | Per 1,000 messages |
|---|---|---|---|
| Everything on the large model | 61,000 | $4.4M | $1.46 |
| 75% of tokens on the small model | 26,700 | $1.9M | **$0.64** |

For one billion weekly users, the second line is about **$0.06 per user per month**. *This is a lower bound.* It leaves out larger frontier models, images, video, tools, storage, networks, training and people.

**Levers, in order of effect**

1. **Choose the model per message.** More than half of the fleet in our example.
2. **Raise the prefix cache hit rate.** From 60% to 80% halves prefill work.
3. **Fill the night** with batch work. Average load is half of peak.
4. **Control reasoning length.** Hidden tokens cost as much as visible ones.
5. **Engine improvements:** precision, separation, speculative decoding.
6. **Better chips and contracts.**

---

# 17. Build or buy, and rollout plan

| Situation | Choice |
|---|---|
| Up to a few million messages per day | Use model APIs and build only the product plane |
| Open models, steady load, data rules | vLLM or SGLang on rented GPUs, with an open router such as llm-d or Dynamo |
| Tens of thousands of GPUs | Own routing, scheduling and engine changes |

**Growth path**

1. **One region, one model by API.** Get streaming, storage and limits right.
2. **Own inference gateway** in front of several providers. Metering and fallback.
3. **First own GPUs** for the small model.
4. **Cache-aware routing**, when chats need several replicas.
5. **Separate prefill and decode**, when measurements show interference.
6. **Cells and regions**, when one failure affects too many people.

Do not start with step 6.

---

# 18. How to present this in 45 minutes

| Minutes | Do this |
|---|---|
| 0–5 | Clarify the focus: product, inference or both |
| 5–8 | Targets: TTFT, TPOT, availability |
| 8–14 | Capacity, with the cross-check through Little's Law |
| 14–20 | Two planes, and one message through them |
| 20–34 | Deep dives: **streaming and resume, cache-aware routing, scheduling** |
| 34–41 | Failures, isolation, release, cost |
| 41–45 | Trade-offs and what to build first |

**Strong signals:** two planes, generation separate from connection, tokens as the unit, cache and load together, cells, goodput, degradation plan, cold cache after a release.

**Weak signals:** "put the model behind a load balancer and autoscale on GPU utilisation", no estimate of open streams, a queue without a limit, ignoring prefill.

---

# 19. Interview questions and answers

## A. Fundamentals

**Q1. What makes this different from an ordinary web system?**
Requests are long, differ enormously in cost, hold state in GPU memory, and run on hardware that cannot be added in seconds. The chat product around it is ordinary. I separate the two so that each can use the right methods.

**Q2. What happens between Send and the first word?**
The message is saved, limits and safety are checked, the context is assembled, and a router selects a replica that has most of the prompt cached. Prefill computes the rest, the KV cache moves to a decode worker, and the first token goes through the stream buffer to the phone. About half a second at the median.

**Q3. Explain prefill and decode.**
Prefill reads the whole prompt at once and is limited by compute. Decode writes one token at a time, reads all active weights each step, and is limited by memory bandwidth. Prefill determines TTFT, decode determines the speed of the text.

**Q4. How do you estimate the GPUs?**
Messages per second at peak times tokens gives input and output rates. Subtract cached input. Divide each by measured throughput per node *within the latency target*. Add headroom. Then check with Little's Law: open streams against parallel requests per GPU.

**Q5. TTFT or throughput?**
They conflict, because larger batches raise throughput and delay. I set latency targets and then maximise goodput, meaning throughput that meets them. Batch jobs without a deadline use pure throughput.

## B. Streaming and state

**Q6. The phone loses its connection in the middle of an answer.**
The job continues and writes numbered chunks to a buffer. The phone reconnects with the last number and receives the rest. If the buffer has expired, it loads the saved answer.

**Q7. Is a disconnect the same as Stop?**
No. Stop is an explicit request that cancels the job. After a disconnect in the chat product, I continue, because the user will probably return. In the API, I cancel, because the client is gone and pays for the tokens.

**Q8. SSE or WebSocket?**
SSE for text: one direction, plain HTTP, simple resume. WebSocket or WebRTC for voice, where both sides send continuously.

**Q9. How do you store conversations?**
As a tree of messages that never change after completion, partitioned by chat. A second table lists chats by user and time. Accounts and payments stay in a relational database.

**Q10. A user presses Send and the network fails before the reply. How do you avoid two answers?**
The client creates the message ID. The server inserts it under a unique key. The retry finds the existing message and returns its generation ID.

**Q11. Would you use Postgres?**
For accounts and other relational data, yes. OpenAI has shown that one primary with many replicas goes very far for reads. For heavy, append-only message writes, I would use a sharded store.

**Q12. A decode worker dies after 300 tokens.**
The orchestrator has these tokens. It sends the prompt plus the 300 tokens to another worker, which computes them as prefill and continues. The user sees a short pause. The continuation is a normal sample, not an identical copy of what would have followed.

## C. Inference and routing

**Q13. Why does round robin fail?**
It ignores request size and cache location. Chats land on cold replicas and recompute their history, and some replicas collect the long requests. In my simulation the cache hit rate dropped from about 90% to 38%.

**Q14. Why not simply send each chat to the same replica?**
That works well while all is healthy. It fails when a replica is slow, overloaded or restarted. I predict TTFT from queue, missing tokens and measured speed. It prefers the warm replica but leaves it when waiting costs more than recomputing.

**Q15. Many routers all choose the "best" replica at the same moment. What happens?**
A stampede, because their information is slightly old. I choose at random among the best few, count requests that I have just sent, and update often.

**Q16. When do you separate prefill and decode?**
When long prompts disturb running answers and there is enough traffic to fill both pools. It costs KV transfer and operational effort. For small models or low traffic, chunked prefill on the same GPU is better.

**Q17. How do you size the two pools?**
From the ratio of computed input to output tokens and the throughput of each. The ratio changes through the day and with the cache hit rate, so nodes must be able to change roles.

**Q18. GPU utilisation shows 100%. Do you scale up?**
Not because of that. The number only says that something was running. I look at queued tokens, KV memory and predicted TTFT.

**Q19. What limits the number of parallel chats on a GPU?**
Usually KV memory: bytes per token times tokens per chat. Then the token speed target, since larger batches slow each step. Compressed attention and lower precision raise the first limit.

**Q20. How does speculative decoding help, and when not?**
A small model proposes several tokens, and the large one checks them in one step. It uses spare compute to save memory-bound steps. In very full batches there is no spare compute, so the gain shrinks or disappears.

**Q21. A user returns after an hour. Where is the KV cache?**
Probably on CPU memory or SSD, or gone. The engine compares loading time with computing time. For long chats loading is usually better. In any case the text in the database is the truth.

## D. Scale and reliability

**Q22. Traffic is suddenly three times the forecast.**
New GPUs do not appear in minutes. First pause batch and background work, then shift nodes between models, shorten limits and reasoning, use the small model for free users, and finally show a queue. All of these are prepared switches.

**Q23. Why cells?**
To limit damage. A bad release, a poisoned cache or a control plane failure affects one cell. They also give a natural unit for rollouts and load tests. The price is some lost pooling of capacity.

**Q24. A region fails.**
Conversation data has a copy in another region with the same legal status. GPU traffic spreads over the rest with cold caches, so prefill rises exactly when capacity falls. I limit admission and use smaller models until caches are warm.

**Q25. The Kubernetes control plane is down. What happens to users?**
Nothing, if designed properly. Running servers continue, addresses are cached, and routers use their last configuration. We cannot deploy or scale. I test this regularly, because hidden dependencies such as DNS are easy to miss.

**Q26. How do you release a new model without an outage?**
Shadow test, then 1% against a control group, then stepwise. I shift slowly because every new version starts with an empty cache, and a quick change would overload prefill. The old version stays warm.

**Q27. How do you avoid retry storms?**
Retry at one layer only, with random delay and a budget. Servers send a retry time. Overloaded services reject early rather than queue.

**Q28. How do you scale down at night?**
Mostly I do not switch off; the GPUs are paid for. I fill them with batch work, evaluation and other regions' traffic. Rented on-demand capacity is returned.

## E. Fairness and limits

**Q29. How do you design rate limits for LLMs?**
In tokens, weighted by cost. Reserve an estimate, settle at the end. Add a limit on parallel streams, because a stream holds memory. Regional counters with local allowances keep it fast.

**Q30. One API customer sends 200,000-token prompts and slows down others.**
Limits by tokens, weighted fair queues, separate pools for very long prompts and chunked prefill. If it is a real need, sell reserved capacity.

**Q31. Free or paid users first?**
Paid and business traffic has priority, but free users keep a guaranteed minimum. In shortage they receive a smaller model or a queue, with an honest message.

## F. Quality, latency and debugging

**Q32. p95 TTFT doubled, p50 is unchanged.**
Split by cell, prompt length, cache hit and version. Typical causes: a changed prompt prefix, one unhealthy cell, longer prompts from a new feature, or a router working with old data. I compare the *expected* cache hit from the router with the *real* one from the engine.

**Q33. Users say the model became worse, but nothing was released.**
Check what really changed: engine version, precision, system prompt, routing to smaller models, tool failures, a faulty node. Compare production output with a reference model on fixed prompts by node. And take reports seriously even when dashboards look fine.

**Q34. Text appears in bursts instead of smoothly.**
Look for proxy buffering, chunk settings, long prefills disturbing decode, preemption because of full KV memory, or a blocked CPU loop in the engine. Client measurements show whether it occurs before or after our edge.

**Q35. Why is the same prompt answered differently at temperature zero?**
Batches differ, and floating-point sums depend on order. Different hardware and kernels add to this. Deterministic kernels exist but cost speed. I use them for debugging and evaluation.

**Q36. How would you cut TTFT by half?**
Read the trace first. Usually: raise the cache hit rate through stable prompts and better routing, shorten queues, run preparation in parallel, load the chat when it is opened.

## G. Security and cost

**Q37. How can a prompt cache leak data?**
Through timing. If my prompt starts fast, someone may have sent the same prefix. So only the public system prompt is shared; everything else is keyed by user or organisation.

**Q38. How do you prevent one user from seeing another's chats?**
Owner in the partition key, authorisation check on each returned record, no shared mutable buffers, and safe handling of cancelled requests. The 2023 incident came from exactly that last point.

**Q39. How do you moderate a stream without delaying it?**
Check the input in parallel with preparation, and the output a few tokens behind the visible text. For the most dangerous categories, hold the text until it has been checked.

**Q40. Cut the inference cost by 40%.**
Better model choice per message, higher cache hit rate, limits on reasoning length, batch work at night, then engine work. Every step has a quality test and a control group, since a cheap answer that must be repeated is not cheap.

**Q41. Rent or buy GPUs?**
Buy or reserve for the steady base, rent for peaks and experiments. The decision depends on utilisation over years, power, and how quickly new chips reduce the value of old ones.

## H. Judgement

**Q42. You have three engineers and eight weeks.**
Product plane with a model API: saved messages, resumable streaming, token limits, tracing, a fallback provider. No own GPUs. I would build the inference gateway as a thin layer so that own models can come later.

**Q43. What is the weakest part of this design?**
Correlated failure. Caches, routers and retries make the system efficient in normal times and unstable after large failures, because cold caches increase load just when capacity is low. I would invest in regular failure exercises and strict admission control.

**Q44. What would you change if most traffic came from agents?**
Longer sessions, many tool rounds, huge repeated prefixes and less sensitivity to TTFT. I would move capacity to KV cache storage, keep sessions close to their cache, schedule whole tasks rather than single requests, and price by tokens or tasks.

---

# 20. Cheat sheet

**Say these sentences**

- "Two planes: precious data with cheap requests, disposable data with expensive requests."
- "The generation belongs to the server, not to the connection."
- "Count tokens, not requests."
- "Prefer the warm replica, but not at any price."
- "Goodput, not throughput."
- "A new version starts with a cold cache."
- "Reject early."
- "The control plane may fail; serving may not."

**Numbers to remember**

| Item | Value |
|---|---|
| Example load | 3B messages per day, 70,000 per second at peak |
| Open streams | About 2.2M |
| Fleet in our example | About 27,000 GPUs with mixed models |
| DeepSeek reference per 8-GPU node | 14,800 output tokens per second |
| TTFT and TPOT targets | 600 ms and 45 ms at the median |
| Three layers × three tries | 27 requests |

**Formulas**

```text
Open streams     = arrival rate × duration                  (Little's Law)
Duration         = TTFT + output tokens × TPOT
Prefill nodes    = peak input × (1 − hit rate) ÷ prefill speed
Decode nodes     = peak output ÷ decode speed
KV per chat      = KV bytes per token × tokens
Cost per message = GPUs × price per hour × 24 ÷ messages per day
```

**Glossary**

| Term | Meaning |
|---|---|
| Admission control | Deciding whether to accept work at all |
| Cell | Independent copy of the stack that limits damage |
| Continuous batching | Requests join and leave the batch at each step |
| Disaggregation | Prefill and decode on separate machines |
| Goodput | Throughput that meets the latency targets |
| KV cache | The model's stored reading of earlier tokens |
| MoE | Mixture of experts: only part of the model works on each token |
| Prefix cache | KV cache reused by requests with the same beginning |
| SSE | Server-sent events: a one-way text stream over HTTP |
| TPOT | Time per output token |
| TTFT | Time to first token |

---

# 21. Sources

Checked in December 2026. Company figures are their own and can favour them.

1. [OpenAI: March 20 ChatGPT outage](https://openai.com/index/march-20-chatgpt-outage)
2. [OpenAI status: December 11, 2024 post-mortem](https://status.openai.com/incidents/ctrsv3lwd797/write-up)
3. [OpenAI status: June 10, 2025 write-up](https://status.openai.com/incidents/01JXCAW3K3JAE0EP56AEZ7CBG3/write-up)
4. [SQ Magazine: ChatGPT statistics 2026](https://sqmagazine.co.uk/chatgpt-statistics.md)
5. [Colorlib: ChatGPT statistics 2026](https://colorlib.com/wp/?p=348503)
6. [DeepSeek: V3/R1 inference system overview](https://github.com/deepseek-ai/open-infra-index/blob/main/202502OpenSourceWeek/day_6_one_more_thing_deepseekV3R1_inference_system_overview.md)
7. [AI Token Economics, arXiv 2612.10291](https://arxiv.org/abs/2612.10291)
8. [InfoQ: OpenAI scales single-primary PostgreSQL](https://www.infoq.com/news/2026/02/openai-runs-chatgpt-postgres)
9. [Red Hat: Intelligent inference scheduling with llm-d](https://developers.redhat.com/articles/2026/06/11/intelligent-inference-scheduling-llm-d-red-hat-ai)
10. [Todea: comparison of cache-aware routers](https://www.wantedly.com/companies/todea/post_articles/1111887)
11. [Auditing Prompt Caching in Language Model APIs, arXiv 2502.07776](https://arxiv.org/abs/2502.07776)
12. [IntuitionLabs: NVIDIA H100 pricing](https://intuitionlabs.ai/articles/nvidia-ai-gpu-pricing-guide)
