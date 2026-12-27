# LLM Gateway and Evaluation Platform: Complete System Design

A system design for a platform that combines what LiteLLM or Portkey do (gateway) with what Langfuse, LangSmith or Braintrust do (tracing and evaluation), written for AI engineer interviews.

**How to read the numbers.** Figures with a linked source are published. Everything else is a planning assumption: say so in an interview, and replace it with measurements in real life. This is "how I would build it", not a description of any vendor's code.

**Viewing the diagrams.** They are written in Mermaid. GitHub, GitLab, Notion, Obsidian and mermaid.live render them.

**Related designs in this series.** Serving models on your own GPUs is covered in `ChatGPT_Scale_Inference_Platform_System_Design.md`. The agents that *use* this platform are covered in the support, search, voice and coding designs.

## Contents

1. [The problem in one page](#1-the-problem-in-one-page)
2. [Requirements](#2-requirements)
3. [Capacity estimation](#3-capacity-estimation)
4. [The first big decision: proxy or library?](#4-the-first-big-decision-proxy-or-library)
5. [High-level architecture](#5-high-level-architecture)
6. [Deep dive: the request path](#6-deep-dive-the-request-path)
7. [Deep dive: routing, retries and fallback](#7-deep-dive-routing-retries-and-fallback)
8. [Deep dive: limits, budgets and metering](#8-deep-dive-limits-budgets-and-metering)
9. [Deep dive: caching](#9-deep-dive-caching)
10. [Deep dive: traces](#10-deep-dive-traces)
11. [Deep dive: evaluation](#11-deep-dive-evaluation)
12. [Deep dive: statistics and release gates](#12-deep-dive-statistics-and-release-gates)
13. [The closed loop](#13-the-closed-loop)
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

**Running example.** A company has 300 applications that use language models. On Tuesday, three things happen:

- 10:00: the main provider starts to time out.
- 11:00: finance asks who spent $40,000 last weekend.
- 14:00: a team changes one sentence in its prompt. The average quality rises. Spanish answers become worse, and nobody notices for two weeks.

| Question | Without a platform | With a platform |
|---|---|---|
| Who is affected by the outage? | Ask 300 teams | One dashboard; traffic has already moved |
| Who spent the money? | One shared API key, no answer | Cost per team, app and feature |
| Did the change help? | "Looks good to me" | Measured on 400 cases, with a warning for Spanish |

**The core insight:** the gateway is the one place that sees every model call. So it can *control* calls, and it can *record* them. Recorded calls become test cases. Test results decide what the gateway sends next. **Gateway and evaluation form one loop.**

```mermaid
flowchart TB
    A["300 applications<br/>and agents"] -->|"one API"| G["LLM Gateway<br/>control"]
    G --> P["Model providers<br/>and own models"]
    G -->|"traces, cost"| T["Trace store<br/>record"]
    T --> E["Evaluation<br/>judge"]
    E -->|"which prompt and model<br/>may go live"| G
    H["Human reviewers"] -->|"labels"| E
```

## Three public incidents to know

| Incident | What happened | Lesson |
|---|---|---|
| **LiteLLM, March 2026** | Stolen publishing credentials were used to upload two backdoored versions of this popular gateway library, available for about three hours. They stole credentials [[1]](#22-sources) | A gateway holds the keys to everything. It is a prime target |
| **Claude quality, 2025** | Three infrastructure bugs lowered answer quality for weeks. A routing error first affected 0.8% of Sonnet 4 requests [[2]](#22-sources). The evaluations in use did not show what users reported [[3]](#22-sources) | Quality can fall with no error at all. Test in production, too |
| **Bank chatbot cache** | A user asking for ATM locations received instructions for checking a loan balance, matched with 80.9% confidence [[4]](#22-sources) | "Similar question" does not mean "same answer" |

---

# 2. Requirements

## 2.1 Questions to ask the interviewer first

1. Gateway, evaluation or both? *Both, joined.*
2. For one company or as a product for many? *Internal platform with 300 apps as tenants; the design also works as a product.*
3. Which providers? *Three external ones and some own models.*
4. May prompts be stored? *Depends on the app. Some may store only numbers.*
5. How much delay is acceptable? *A few milliseconds.*
6. Who uses the evaluation part? *Engineers, product managers and subject experts.*

## 2.2 Functional requirements

**Gateway**

- One API for chat, tools, embeddings and streaming, for all providers.
- Virtual keys per app; real provider keys stay hidden.
- Routing, retries, fallback, limits, budgets, caching, guardrails.
- Exact cost per team, app, feature and user.

**Evaluation**

- Traces for whole agent runs, not only single calls.
- Data sets with versions, built from real traces.
- Scoring by code, by model and by people.
- Comparison of two versions with honest statistics.
- Release gate in CI, and continuous scoring in production.

**Out of scope:** model training, GPU serving, building the agents.

## 2.3 Non-functional requirements

| Concern | Target |
|---|---|
| Added delay to first token | p50 ≤ 5 ms, p99 ≤ 25 ms, without blocking guardrails |
| Gateway availability | 99.99% |
| Traces lost | < 0.1%, counted, and never at the expense of a request |
| Usage records lost | None. They are money |
| Trace visible after a call | ≤ 60 s |
| Budget overrun | ≤ 1% above the limit |
| Key or prompt shown to another tenant | None |

## 2.4 Why the gateway needs 99.99%

A gateway in front of everything is a single point of failure, unless you build it well.

| Setup | Availability | Downtime per month |
|---|---|---|
| One provider at 99.5% | 99.5% | 3.6 hours |
| Two such providers, failures independent | 99.9975% | about 1 minute |
| Gateway at 99.99% before both | **≈ 99.99%** | about 5 minutes |
| Gateway at 99.5% before both | **≈ 99.5%** | 3.6 hours: nothing gained |

**A gateway only improves reliability if it is more reliable than the providers behind it.** Also, "independent" is optimistic: when one provider fails, its customers all rush to the others.

---

# 3. Capacity estimation

**Assumptions:** 100M model calls per day; average 4,000 input and 500 output tokens; 6 seconds per call; $0.003 per call.

| Quantity | Calculation | Result |
|---|---|---|
| Calls per second, average | 100M ÷ 86,400 | ≈ 1,160 |
| Peak | × 3 | ≈ 3,500 |
| Open streams at peak | 3,472 × 6 s (Little's Law) | ≈ 21,000 |
| Spans per day | 4 per call: model, tools, search, checks | 400M |
| Spans per second at peak | 400M ÷ 86,400 × 3 | ≈ 14,000 |
| Trace content per day | 100M × 20 KB | 2 TB raw |
| Compressed about 5× | | 0.4 TB |
| 30 days searchable | | 12 TB |
| CPU for the gateway | 3,500 × 2 ms, plus streaming | A few dozen cores |
| Model spend | 100M × $0.003 | $300,000 per day, $9M per month |
| Online scoring of 1% | 1M × $0.002 | $2,000 per day |

**What the numbers tell us**

1. **The gateway is light on computing and heavy on open connections.** It mostly waits. Use an asynchronous runtime.
2. **The trace store is the big-data part.** Spans contain whole prompts.
3. **Scoring everything with a strong model is too expensive; scoring 1% is cheap**, under 1% of the model spend.
4. At $9M per month, saving 10% pays for the whole platform team.

---

# 4. The first big decision: proxy or library?

```mermaid
flowchart TB
    subgraph A["Option A: Library in each app"]
        direction LR
        A1["App + library"] --> A2["Provider"]
    end
    subgraph B["Option B: Central proxy"]
        direction LR
        B1["App"] --> B2["Gateway"] --> B3["Provider"]
    end
    subgraph C["Option C: Proxy, plus a thin tracing library"]
        direction LR
        C1["App + tracing"] --> C2["Gateway"] --> C3["Provider"]
        C1 -.->|"agent steps"| C4["Trace store"]
        C2 -.->|"model calls"| C4
    end
    A ~~~ B ~~~ C
```

| | Library | Proxy |
|---|---|---|
| Extra network step | No | Yes, about a millisecond in the same zone |
| Keys | In every app | In one place |
| Update a rule | Redeploy 300 apps | Once |
| Languages | One library per language | Any |
| Enforce budgets | Only by trust | Yes |
| Sees agent steps between calls | Yes | No |
| Failure | Limited to the app | Everyone, if badly built |

**Decision: option C.** Control belongs in the proxy, where nobody can bypass it. The *story* of an agent run is only known inside the app, so a thin library sends those steps. Both share one trace ID.

---

# 5. High-level architecture

**Request path: must be fast and always available**

```mermaid
flowchart TB
    APP["App or agent"] --> LB["Regional load balancer"]
    LB --> GW["Gateway instances<br/>stateless"]
    GW --> AU["Key, tenant,<br/>policy from memory"]
    AU --> LI["Limits and budget"]
    LI --> CA["Exact cache"]
    CA --> GR["Input guardrails"]
    GR --> RO["Router and<br/>circuit breakers"]
    RO --> P1["Provider A"]
    RO --> P2["Provider B"]
    RO --> P3["Own models"]
    CP["Control plane<br/>keys, routes, prompts"] -.->|"pushed config"| GW
    GW -.->|"usage, never lost"| UL[("Usage log")]
    GW -.->|"trace, best effort"| TQ[("Trace queue")]
```

**Learning path: may be late, must be complete**

```mermaid
flowchart TB
    SDK["Tracing library<br/>in apps"] --> IN["Ingest API"]
    TQ[("Trace queue")] --> WK["Workers<br/>redact, price, join"]
    IN --> TQ
    WK --> OB[("Object storage<br/>full content")]
    WK --> CH[("Column store<br/>numbers, search")]
    CH --> ON["Online scoring<br/>sampled"]
    ON --> CH
    CH --> DS["Data sets"]
    HU["Human review"] --> DS
    DS --> EX["Experiment runner"]
    EX --> GA["Release gate"]
    GA -->|"approved version"| CP["Control plane"]
```

| Component | Job | Why separate |
|---|---|---|
| **Gateway** | Every call | Must not depend on anything slow |
| **Control plane** | Keys, routes, prompts, budgets | May fail for an hour with nobody noticing |
| **Usage log** | Money | Durable and exact |
| **Trace queue** | Diagnosis | Large, may be dropped in an emergency |
| **Column store** | Fast filters over billions of spans | Postgres is the wrong tool |
| **Object storage** | Full prompts and answers | Cheap |
| **Experiment runner** | Offline tests | Bursts of thousands of calls |

**Four rules that shape everything**

1. **Observing must never hurt the observed.** If tracing fails, requests continue.
2. **Money and traces travel separately**, because they tolerate loss differently.
3. **The gateway runs on its last known configuration** when the control plane is down.
4. **Every answer is traceable** to an exact prompt, model, parameter and code version.

**A published example of the learning path.** Langfuse writes raw events to object storage first and puts only a reference into the Redis queue; workers then write to ClickHouse [[5]](#22-sources). It moved away from Postgres after traffic spikes caused lost events and failed ingestion requests [[6]](#22-sources). Braintrust built its own engine on object storage with a search index, for the same reason: spans are far larger than ordinary ones [[7]](#22-sources).

---

# 6. Deep dive: the request path

```mermaid
sequenceDiagram
    autonumber
    participant A as App
    participant G as Gateway
    participant R as Redis
    participant P as Provider A
    participant Q as Logs
    A->>G: chat request, virtual key, trace ID
    G->>G: check key and policy in memory
    G->>R: reserve tokens and budget
    R-->>G: ok
    G->>G: resolve prompt version, translate format
    G->>P: request with real key
    P-->>G: first token
    G-->>A: first token
    loop stream
        P-->>G: tokens
        G-->>A: pass on, count, check
    end
    P-->>G: final usage
    G->>R: settle real cost
    G-)Q: usage record and trace
```

## 6.1 One API for all providers, honestly

Applications use one common format, usually the OpenAI style. The gateway translates. But providers differ, and pretending otherwise causes silent errors:

| Difference | Approach |
|---|---|
| Parameter does not exist elsewhere | Reject, or drop with a warning in the response. **Never silently** |
| Tool call formats | Translate and test with a shared test set |
| Reasoning content, signatures | Pass through; they only work with the same provider |
| Prompt caching marks | Translate where possible |
| Error codes | Map to a small common list: retry, do not retry, too long, blocked |
| New features | A **pass-through mode**: original format, still with key, limits and logs |

Pass-through matters. Without it, teams bypass the gateway as soon as a provider releases something new.

## 6.2 Streaming details

- Pass chunks on at once. Do not collect them.
- If the **client disconnects**, cancel upstream, and still record usage. The final usage message may never arrive, so estimate from counted tokens and mark it as estimated.
- Slow clients must not fill memory: limited buffers, then backpressure.
- An error after the first token cannot become an HTTP error code. Send an error event in the stream.

## 6.3 Prompt registry

Prompts live as versions with a label such as `production`. The app asks for `refund-answer@production` and sends only variables.

- Teams change prompts without redeploying, *but only through the release gate*.
- The gateway keeps the latest version in memory, so that an outage of the registry has no effect.
- A prompt version includes model, parameters and output format. They belong together.

---

# 7. Deep dive: routing, retries and fallback

## 7.1 The decision

```mermaid
flowchart TB
    A["Request for<br/>'support-large'"] --> B["Allowed targets:<br/>region, data rules, features,<br/>context size"]
    B --> C["Remove targets with<br/>open circuit"]
    C --> D["Order by policy:<br/>priority, weight, cost, speed"]
    D --> E["Call the first"]
    E --> F{"Result?"}
    F -->|"ok"| G["Stream to app"]
    F -->|"429, 5xx, timeout,<br/>nothing sent yet"| H{"Time and attempts<br/>left?"}
    H -->|"Yes"| I["Next target"]
    I --> E
    H -->|"No"| J["Clear error with<br/>retry time"]
    F -->|"400, blocked, too long"| K["Return error,<br/>no retry"]
    F -->|"failed after<br/>first token"| L["Error event<br/>in stream"]
```

**Applications ask for a role, not for a model.** `support-large` is mapped to real models in the configuration. Changing provider then needs no code change.

## 7.2 Four rules

1. **Fall back only before the first token has been sent.** Afterwards the user would read two different beginnings. (A cooperating client may restart the answer, but that is its decision.)
2. **Data rules also hold in an emergency.** An EU request must not fall back to a US endpoint. No allowed target means an error.
3. **A fallback model needs its own tested prompt.** A prompt tuned for one model may fail on another. An untested fallback is a second outage.
4. **Retry in one place.** If app, library and gateway each try three times, one failure becomes 27 calls.

## 7.3 Circuit breakers

A timeout is worse than an error, since each request waits the full time. After a few failures, stop asking for a while, then test with a single request.

```mermaid
stateDiagram-v2
    [*] --> Closed
    Closed --> Open: too many failures
    Open --> Half_open: pause is over
    Half_open --> Closed: test succeeds
```

If the test fails, the circuit goes back to *Open*. Keep a breaker per provider, model *and* region, since outages are often partial. Return slowly after an outage (5%, 25%, 100%).

**Runnable example**, Python standard library only:

```python
from collections import deque


class Breaker:
    """Stops sending to a failing provider, then tests it carefully."""
    def __init__(self, window=10, max_failures=3, pause=30):
        self.results = deque(maxlen=window)
        self.max_failures, self.pause, self.open_until = max_failures, pause, None

    def allows(self, now):
        return self.open_until is None or now >= self.open_until   # after the pause: one test

    def record(self, ok, now):
        if self.open_until is not None:                            # result of the test request
            self.open_until = None if ok else now + self.pause
            self.results.clear()
            return
        self.results.append(ok)
        if self.results.count(False) >= self.max_failures:
            self.open_until = now + self.pause


def primary(now):
    """Provider A hangs until the 10 s timeout during an outage from t=60 to t=180."""
    return (False, 10.0) if 60 <= now < 180 else (True, 0.8)


def backup(now):
    return True, 1.1


def simulate(use_breaker):
    breaker, waits, wasted = Breaker(), [], 0
    for now in range(300):                                         # one request per second
        waited = 0.0
        if not use_breaker or breaker.allows(now):
            ok, seconds = primary(now)
            waited += seconds
            breaker.record(ok, now)
            if ok:
                waits.append(waited)
                continue
            wasted += 1
        waits.append(waited + backup(now)[1])                      # no token was sent yet
    waits.sort()
    name = "with breaker" if use_breaker else "fallback only"
    print(f"{name:14} failed attempts {wasted:3}   median {waits[150]:.1f} s"
          f"   p95 {waits[285]:4.1f} s   slower than 5 s: {sum(w > 5 for w in waits)}")


simulate(False)
simulate(True)
```

Output:

```text
fallback only  failed attempts 120   median 0.8 s   p95 11.1 s   slower than 5 s: 120
with breaker   failed attempts   6   median 0.8 s   p95  1.1 s   slower than 5 s: 6
```

Fallback alone gave everyone an answer, but 120 people waited 11 seconds for it. The median shows nothing of this. The example is simplified: requests run one after another, whereas in reality several would be waiting before the breaker opens.

## 7.4 Smarter routing

| Method | Use | Caution |
|---|---|---|
| By weight | Gradual rollout, A/B test | Keep one user on one side |
| By price or speed | Same quality class | Prompt cache is lost when switching |
| By difficulty | Easy questions to a small model | The router itself needs evaluation |
| Cascade: small first, large if unsure | Many easy requests | Hard ones become slower and dearer |
| Hedging: second request if the first is slow | Strict latency | Costs double for this share |

**Keep a conversation on one provider.** Its prompt cache makes long chats much cheaper, and changing the model mid-conversation changes tone and format.

---

# 8. Deep dive: limits, budgets and metering

## 8.1 Reserve, then settle

The final cost is unknown at the start. So:

```mermaid
sequenceDiagram
    autonumber
    participant G as Gateway
    participant R as Counter store
    participant U as Usage log
    G->>R: reserve: input + maximum output = 5,000 tokens
    alt Limit would be exceeded
        R-->>G: no, try again in 12 s
    else Enough left
        R-->>G: ok, reservation 77, expires in 10 min
        G->>G: call model, 3,900 tokens used
        G->>R: settle 77: return 1,100
        G->>U: usage record, unique ID
    end
```

- Reserving and checking is **one atomic step** (a Lua script in Redis). "Read, then write" lets parallel requests overshoot.
- Reservations expire, so that a crashed gateway does not block budget for ever.
- Use a *typical* output length rather than the maximum when apps set very high limits, or most of the capacity stays unused.

## 8.2 Which limits

| Level | Example |
|---|---|
| Company | Total provider quota |
| Team | $20,000 per month |
| App | 2M tokens per minute |
| End user | 50 requests per hour, against abuse |
| Agent run | $2 per task, against endless loops |

**Soft and hard budgets.** Warn at 80%. At 100%, act according to the app: block a test tool, but only alert for a customer-facing product. Decide this beforehand, not at night.

**Sharing scarce provider quota.** Guarantee each important app a minimum, share the rest fairly, and let batch work wait.

## 8.3 If the counter store fails

Each gateway instance continues with a local share of the limit (limit ÷ instances). It is slightly inexact, but it neither blocks everyone nor opens the door completely.

## 8.4 Metering is accounting

- Each record has a **unique ID**. Double delivery is harmless.
- Write first to local disk or a durable log, *then* confirm. Usage may not travel through a queue that drops data.
- Store **tokens and price version**, not only dollars. Prices change, and corrections need recalculation.
- Count all kinds: new input, cached input, output, reasoning, images, tool fees.
- **Compare with the provider's invoice every month.** Differences show errors in counting or calls that bypass the gateway.

---

# 9. Deep dive: caching

| Kind | Hit when | Risk | Default |
|---|---|---|---|
| **Provider prompt cache** | Same beginning of the prompt | None for correctness | On; keep prompts stable |
| **Exact cache** | Identical request | Old answers | On for tests, embeddings, temperature 0 |
| **Semantic cache** | Similar meaning | **Wrong answers** | Off |

**Why semantic caching is off.** "What is the limit for 2025?" and "What is the limit for 2026?" are almost identical as vectors. A single threshold for all questions gives no guarantee about errors; the vCache research shows this and proposes a learned threshold per stored entry with an error limit that the user sets [[8]](#22-sources).

If you use one: only for general questions, never across tenants or users, never with personal data or tool calls, with short lifetimes, and with continuous checks. Send a small share of hits to the model anyway and compare the answers.

**Cache key of the exact cache:** tenant, model version, full messages, parameters, tools, prompt version. Anything left out becomes a bug.

---

# 10. Deep dive: traces

## 10.1 What a trace looks like

```mermaid
flowchart TB
    T["Trace: answer customer 4711<br/>4.1 s, $0.012"] --> A["Span: route question<br/>small model, 0.4 s"]
    T --> B["Span: search<br/>5 documents, 0.2 s"]
    T --> C["Span: write answer<br/>large model, 3.1 s"]
    C --> D["Attempt 1: provider A<br/>timeout"]
    C --> E["Attempt 2: provider B<br/>ok"]
    T --> F["Span: tool refund_status<br/>0.3 s"]
    T -.-> S["Later: score 0.4 from judge,<br/>thumbs down from user"]
```

**Differences from ordinary tracing**

| | Web tracing | LLM tracing |
|---|---|---|
| Size of a span | About 1 KB | 10 KB up to megabytes |
| Length of a trace | Milliseconds | Seconds to hours |
| "Error" | Exception | Often a normal answer that is wrong |
| Later additions | None | Scores, ratings, labels days later |
| Search | By ID and time | Also by text and meaning |

## 10.2 Which format?

Use OpenTelemetry for transport and IDs. For the attribute names there is a common vocabulary (`gen_ai.*`), but as of September 2026 all of it was still marked "Development", not stable [[9]](#22-sources). So map it to **your own internal schema with a version** at the entrance. A changed name upstream must not break your dashboards.

## 10.3 Storing it

```mermaid
flowchart TB
    A["Batch of spans"] --> B["Write raw batch to<br/>object storage"]
    B --> C["Queue: reference only"]
    C --> D["Worker"]
    D --> E["Redact by tenant rules"]
    E --> F["Large texts:<br/>store once by hash"]
    F --> G[("Object storage")]
    E --> H["Numbers, names, labels,<br/>first 1,000 characters"]
    H --> I[("Column store")]
```

- **Raw data first.** If a worker has a bug, replay the batch.
- **Remove repetition.** Agents send the same growing conversation with each call. Store messages by content hash *per tenant*, and refer to them.
- **Spans do not change.** Scores are separate rows, joined when reading.
- Sort by tenant, then time. That is how people search.
- Tiers: 30 days fast, one year cheap, or as short as the data rules demand.

## 10.4 Sampling

Keep numbers for 100% of calls. For full content, decide **after** the trace has ended (tail sampling): keep all errors, slow or expensive runs, bad ratings and new versions, and 5% of the ordinary ones. Deciding at the start would throw away most rare failures.

## 10.5 When the queue is full

Drop content first, then ordinary traces, and **count what was dropped**. A dashboard with a hidden gap is worse than one with a visible one.

---

# 11. Deep dive: evaluation

## 11.1 Three kinds of scorers

| Scorer | Good for | Cost | Trust |
|---|---|---|---|
| **Code** | Valid JSON, correct number, right tool, forbidden words, length | Nothing | Complete |
| **Model as judge** | Tone, helpfulness, supported by sources, completeness | About $0.002 | Only after calibration |
| **People** | Truth, new kinds of errors, calibration | Dollars | High, but people disagree too |

**Use the cheapest one that answers the question.** Teams often ask a model to judge what one line of code could check.

## 11.2 Data sets

```mermaid
flowchart TB
    A["Production traces"] --> B["Choose: failures,<br/>complaints, rare groups,<br/>random sample"]
    C["Experts write<br/>hard cases"] --> D
    B --> D["Remove personal data<br/>and duplicates"]
    D --> E["Label: expected facts<br/>or rubric"]
    E --> F["Data set v13<br/>frozen"]
    F --> G["Development part:<br/>use daily"]
    F --> H["Hidden part:<br/>use for release only"]
```

- 200 good real cases are worth more than 10,000 generated ones.
- **Tag each case** (language, topic, difficulty), or averages will hide problems.
- **Versions:** a comparison is only valid on the same version.
- **The hidden part** protects against slowly tuning the prompt to the test.
- Renew regularly. Users change, and old tests become too easy.

## 11.3 Making a judge trustworthy

Models as judges have known biases: they prefer a certain position, longer answers, and possibly their own style. The same study also found that strong judges agreed with people in over 80% of cases, about as often as people agree with each other [[10]](#22-sources).

| Bias | Countermeasure |
|---|---|
| Position | Compare in both orders; count only agreeing results |
| Length | Rubric about content; check whether score and length are related |
| Own style | Use a judge from another model family |
| Vague scale | Yes or no questions instead of 1 to 10 |
| Changes over time | Pin the version; run a fixed control set weekly |
| Instructions hidden in the answer | Mark the answer as data; the judge gets no tools |

**Calibration in five steps**

1. Two experts label 100 to 200 answers independently.
2. If *they* disagree often, the rubric is unclear. Fix this first.
3. Run the judge on the same answers.
4. Measure agreement beyond chance (kappa) and look at each disagreement.
5. Repeat whenever judge model, rubric or application changes.

**Why plain agreement misleads.** If 90% of answers are good, a judge that always says "good" agrees in 90% of cases and is useless. The example in section 12 shows it.

**Correct the known error.** Suppose the judge recognises 90% of good answers and 80% of bad ones, and it reports an 80% pass rate. The estimated true rate is (0.80 + 0.80 − 1) ÷ (0.90 + 0.80 − 1) = **86%**.

## 11.4 Evaluating agents

Test at three levels, since each finds different errors:

| Level | Question |
|---|---|
| **Result** | Was the task solved? Check the state of the system, not the text |
| **Path** | Sensible tools, no forbidden steps, cost and number of steps |
| **Step** | Given exactly this situation, was the next step right? |

Do not demand one exact path. There are often several good ones. Run each case several times, because agents vary.

## 11.5 Offline and online

| | Offline | Online |
|---|---|---|
| When | Before release | Always |
| Data | Known cases | Real, new cases |
| Correct answer known? | Often | Rarely |
| Finds | Regressions | Surprises, drift |
| Signals | Scores | Sampled scores, ratings, retries, corrections, task completed |

**User behaviour is often the best judge:** the answer was copied, edited, asked again, or a person was called.

---

# 12. Deep dive: statistics and release gates

## 12.1 How many test cases?

To detect a change from 80% to 83% reliably, two separate groups need about **2,700 cases each** (rule of thumb: 16 × p × (1 − p) ÷ difference²). With 200 cases per group, you can only detect differences of about **11 points**.

So most "2% better" claims on 100 examples are noise.

**The way out: test both versions on the same cases.** Most cases do not change. Looking only at the differences removes much of the noise and needs far fewer cases.

## 12.2 Runnable example: judge check and release gate

Python standard library only.

```python
import random


def kappa(human, judge):
    """Agreement beyond chance. 1 = perfect, 0 = no better than guessing."""
    n = len(human)
    agree = sum(h == j for h, j in zip(human, judge)) / n
    ph, pj = sum(human) / n, sum(judge) / n
    chance = ph * pj + (1 - ph) * (1 - pj)
    return agree, 0.0 if chance == 1 else (agree - chance) / (1 - chance)


def paired_interval(old, new, rounds=4_000, seed=1):
    """95% interval for the change in pass rate, on the same test cases."""
    rng, diff = random.Random(seed), [n - o for o, n in zip(old, new)]
    means = sorted(sum(rng.choices(diff, k=len(diff))) / len(diff) for _ in range(rounds))
    return sum(diff) / len(diff), means[int(.025 * rounds)], means[int(.975 * rounds)]


# 1. Can we trust the judge? 100 answers with human labels, 90 of them good.
human = [1] * 90 + [0] * 10
lazy = [1] * 100                                        # says "good" to everything
careful = [1] * 84 + [0] * 6 + [0] * 8 + [1] * 2
for name, judge in (("lazy judge", lazy), ("careful judge", careful)):
    agree, k = kappa(human, judge)
    print(f"{name:14} agreement {agree:.0%}   kappa {k:.2f}")

# 2. May the new prompt go live? The same 400 cases, old and new version.
rng = random.Random(3)
cases = []
for i in range(400):
    lang = "es" if i % 8 == 0 else "en"                 # 50 Spanish, 350 English
    old = rng.random() < 0.80
    p_new = (0.96 if old else 0.45) if lang == "en" else (0.70 if old else 0.15)
    cases.append((lang, int(old), int(rng.random() < p_new)))

ALLOWED_LOSS = -0.05                                    # no group may lose more than 5 points
for name in ("all", "en", "es"):
    part = [c for c in cases if name in ("all", c[0])]
    change, low, high = paired_interval([c[1] for c in part], [c[2] for c in part])
    verdict = "ok" if low > ALLOWED_LOSS else "HOLD"
    print(f"{name:4} n={len(part):3}   change {change:+.1%}   95% [{low:+.1%}, {high:+.1%}]   {verdict}")
```

Output:

```text
lazy judge     agreement 90%   kappa 0.00
careful judge  agreement 92%   kappa 0.62
all  n=400   change +4.2%   95% [+0.8%, +8.0%]   ok
en   n=350   change +6.9%   95% [+3.4%, +10.6%]   ok
es   n= 50   change -14.0%   95% [-30.0%, +0.0%]   HOLD
```

**What to learn from this**

- Two judges with almost equal agreement; one is worthless.
- The overall result is truly better, and still the release should wait because of Spanish.
- With 50 cases, the Spanish loss is not even *proven*, since the interval touches zero. So the gate does not ask "is it proven worse?" but "**can we exclude a serious loss?**" The answer is no. Collect more Spanish cases.
- Checking 20 groups produces false alarms by chance. Name the important groups beforehand.

## 12.3 The gate

```mermaid
flowchart TB
    A["Change to prompt, model,<br/>tool or parameters"] --> B["Code checks<br/>on all cases"]
    B --> C["Judge: old against new,<br/>same cases"]
    C --> D{"Any safety<br/>failure?"}
    D -->|"Yes"| X["Stop"]
    D -->|"No"| E{"Serious loss excluded,<br/>overall and per group?"}
    E -->|"No"| Y["Hold: more cases<br/>or fix"]
    E -->|"Yes"| F{"Cost and speed<br/>acceptable?"}
    F -->|"No"| Y
    F -->|"Yes"| G["Release to 5%"]
```

An owner may override the gate, but by name and with a reason that is recorded. A gate that nobody can pass will be bypassed.

---

# 13. The closed loop

This is why gateway and evaluation belong together.

```mermaid
flowchart TB
    A["1. Gateway serves<br/>version 12"] --> B["2. Traces and<br/>user signals"]
    B --> C["3. Sampled scoring<br/>finds weak topic"]
    C --> D["4. Failures become<br/>test cases"]
    D --> E["5. Team writes<br/>version 13"]
    E --> F["6. Offline gate"]
    F --> G["7. Shadow: copies of real<br/>requests, answers not shown"]
    G --> H["8. Gateway sends 5%<br/>to version 13"]
    H --> I{"9. Better online?"}
    I -->|"Yes"| J["100%"]
    I -->|"No"| K["Roll back by<br/>changing a label"]
    J --> B
    K --> E
```

**Shadow traffic, carefully:** the second version may read but not act. A copied request must not refund a customer twice. Replace tools with recorded answers. Shadowing costs a full second call, so sample.

**A/B test:** assign by user, choose the main measure beforehand, run for whole weeks, and watch cost and speed as well.

**When a provider changes its model silently,** a small fixed test set sent through the gateway every hour shows it. This is the cheapest protection against quality that drops without errors.

---

# 14. Latency

## 14.1 Budget for the added time

```mermaid
gantt
    title Time added by the gateway before the first token (stage lengths in ms)
    dateFormat x
    axisFormat %-S.%L s
    section In
    Network step 1.0 :a0, 0, 1ms
    Parse and check key 0.5 :a1, after a0, 1ms
    section Decide
    Reserve budget 1.0 :a2, after a1, 1ms
    Exact cache lookup 1.0 :a3, after a2, 1ms
    Route and translate 0.5 :a4, after a3, 1ms
    section Out
    Forward first token 0.5 :a5, after a4, 1ms
```

The chart rounds each bar to one millisecond. The sum of the real values is **4.5 ms**, against a target of 5 ms.

**Is this fast enough?** LiteLLM publishes 2 ms median and 8 ms p95 of added time with four instances at about 1,170 requests per second [[11]](#22-sources). Next to several hundred milliseconds for the first token, a few milliseconds do not matter. Vendors compare microseconds; you should look at **p99 under load, and at guardrails**.

## 14.2 What really costs time

| Item | Typical | Remedy |
|---|---|---|
| Guardrail with a model | 100–300 ms | Run in parallel with the call and stop if it fires; block only where necessary |
| New TLS connection to the provider | 50–150 ms | Keep connections open |
| Semantic cache lookup | 20–50 ms | Another reason to leave it off |
| Slow provider without breaker | 10 s | Circuit breaker, short time to first token limit |
| Synchronous logging | Varies | Never do this |

**Two different timeouts:** one for the first token (seconds), one for silence between tokens. A single overall limit would cut long but healthy answers.

**Measure both sides:** time in the gateway and time at the provider, in every response header. Otherwise the gateway is blamed for everything.

---

# 15. Data model and APIs

```mermaid
erDiagram
    TEAM ||--o{ APP : owns
    APP ||--o{ VIRTUAL_KEY : uses
    APP ||--o{ PROMPT : defines
    PROMPT ||--o{ PROMPT_VERSION : has
    APP ||--o{ TRACE : produces
    TRACE ||--o{ SPAN : contains
    SPAN ||--o| USAGE_RECORD : costs
    TRACE ||--o{ SCORE : receives
    APP ||--o{ DATASET : tests_with
    DATASET ||--o{ DATASET_ITEM : contains
    EXPERIMENT }o--|| DATASET : runs_on
    EXPERIMENT }o--|| PROMPT_VERSION : tests
    EXPERIMENT ||--o{ SCORE : produces
    PROMPT_VERSION {
        uuid id
        int version
        json messages
        json model_params
        string label "production, staging"
    }
    USAGE_RECORD {
        uuid id "unique, for repeats"
        json tokens_by_kind
        string price_version
        bool estimated
    }
    SPAN {
        uuid id
        uuid parent_id
        string kind "model, tool, search, check"
        string model
        string content_ref
        int duration_ms
    }
    SCORE {
        string name
        float value
        string source "code, judge, human, user"
        string scorer_version
    }
```

```text
POST /v1/chat/completions         common format
ANY  /passthrough/{provider}/...  original format, with key, limits, logs
POST /v1/traces                   OpenTelemetry
POST /v1/scores                   {trace_id, name, value, source}
GET  /v1/prompts/{name}?label=    prompt by label
POST /v1/datasets/{id}/items      from trace or by hand
POST /v1/experiments              {dataset_version, candidate, baseline, scorers}
GET  /v1/experiments/{id}/gate    pass, hold or stop, with reasons
```

**Response headers:** `x-trace-id`, `x-model-used`, `x-attempts`, `x-gateway-ms`, `x-cost`. When a fallback answered, the app must be able to see it.

| Data | Store |
|---|---|
| Teams, keys, prompts, data sets | Postgres |
| Counters, reservations | Redis |
| Usage records | Durable log, then column store |
| Spans, scores | Column store such as ClickHouse |
| Full content | Object storage |
| Provider keys | Vault, encrypted |

---

# 16. Case catalogue

## Gateway

| Case | Handling |
|---|---|
| Provider times out | Breaker opens, next target |
| Provider returns 429 | Respect the retry time; other target; slow down low priority |
| Partial outage: one model, one region | Breaker per provider, model and region |
| All targets fail | Fast, clear error; app shows its own fallback |
| Failure after first token | Error event; app decides about restart |
| Client disconnects | Cancel upstream, estimate usage |
| Prompt too long for the fallback model | Not an allowed target |
| Invalid JSON output | Structured output mode; one repair attempt; then error |
| Parameter not supported | Error or visible warning |
| Same request sent twice by the app | Optional idempotency key returns the first result |
| Agent in an endless loop | Budget per run, repeated call detection |
| App uses a provider directly | Block at the network, compare invoices |

## Money

| Case | Handling |
|---|---|
| Budget reached on Friday night | Action chosen beforehand: block, smaller model or alert |
| Provider changes prices | New price version, old records unchanged |
| Usage missing in response | Count tokens, mark as estimated |
| Leaked virtual key | Revoke in seconds, limits have capped the damage |
| Invoice differs by 5% | Reconcile by day and model |

## Traces

| Case | Handling |
|---|---|
| Queue full | Drop content, then ordinary traces; count it |
| Child span arrives before its parent | Accept, join when reading |
| Trace runs for hours | Show unfinished traces; close after a time limit |
| Span of 20 MB | Content to object storage, preview in the index |
| App without storage permission | Numbers only |
| Deletion request | Find by user ID; delete content, data set entries and copies |
| Clocks differ | Use durations and parent links, not only times |

## Evaluation

| Case | Handling |
|---|---|
| Judges disagree | Send to people; it is often an unclear rubric |
| New judge model | Recalibrate; never compare old scores with new ones |
| Average better, one group worse | Hold |
| Test set too easy: 99% pass | Add new failures |
| Provider outage during a test | Mark as "not run", not as "failed" |
| Same input, different results | Several runs per case |
| Test cases appear in the prompt as examples | Duplicate check between prompt and test set |
| Personal data in test cases | Redact, access rules, expiry |
| Everything passes, users complain | Look at real traces; the test set misses reality |

---

# 17. Cross-cutting concerns

## 17.1 Reliability

```mermaid
flowchart TB
    N["Normal"] -->|"control plane down"| A["Last configuration<br/>from memory and disk"]
    N -->|"Redis down"| B["Local share of limits"]
    N -->|"trace queue down"| C["Drop traces, count,<br/>requests continue"]
    N -->|"usage log down"| D["Write to local disk,<br/>send later"]
    N -->|"region down"| E["Next allowed region"]
    N -->|"gateway software broken"| F["Roll back, or emergency<br/>route for critical apps"]
```

- **No single release for all.** A bad gateway version would hit 300 apps at once. Release by zone, with automatic rollback.
- **Separate critical apps** into their own gateway group, so that a noisy test app cannot harm them.
- **Emergency route:** a prepared direct connection for the few most important apps, tested regularly, with keys that are normally switched off.
- **Practise provider outages** every month by opening a breaker on purpose. An untested fallback does not work.

## 17.2 Scalability

| Part | Scale on | Note |
|---|---|---|
| Gateway | Open connections, CPU | Stateless; drain for minutes before stopping |
| Counters | Operations per second | Split by tenant; hot tenants use local shares |
| Ingest | Queue age | More workers |
| Column store | Data volume, queries | Separate writing from reading |
| Experiments | Provider quota | Lowest priority; batch APIs at a discount |

**A test run is a load test.** 500 cases × 5 runs × 3 calls each = 7,500 calls within a minute. Without its own limit, an experiment takes quota from customers.

## 17.3 Security

```mermaid
flowchart TB
    subgraph A["Apps"]
        A1["Virtual key<br/>limited rights"]
    end
    subgraph G["Gateway zone"]
        G1["Policy"]
        G2["Provider keys<br/>in memory only"]
        G3["Outbound only<br/>to listed providers"]
    end
    subgraph S["Store zone"]
        S1["Redacted traces"]
        S2["Full content<br/>key per tenant"]
    end
    V["Vault"] --> G2
    A1 --> G1 --> G2 --> G3 --> P["Providers"]
    G1 --> S1
    G1 --> S2
```

**The gateway is one of the most valuable targets in the company:** all provider keys, all prompts, all answers.

| Threat | Defence |
|---|---|
| Compromised dependency, as with LiteLLM | Exact versions with hashes, own package mirror with a waiting period, few dependencies, outbound traffic only to providers |
| Stolen virtual key | Short life, bound to app and network, limits, quick revocation |
| Provider keys in logs | Never log headers; scan outputs |
| Reading other teams' traces | Tenant filter enforced in the data layer, tests for it |
| Dangerous content in the trace viewer | Show as text; load no remote images; escape everything |
| Hidden instructions for the judge | Answer marked as data, no tools for the judge |
| Injected fake scores | Signed sources; user scores never open a gate alone |

**The trace viewer is often forgotten.** It shows text written by strangers, inside the company network, to people with many rights.

## 17.4 Privacy and compliance

*Not legal advice; involve counsel.*

- Three storage levels per app: numbers only, redacted, full.
- Redact **before** writing. Automatic redaction misses things, so limit access as well.
- Region: request, trace, test run *and judge* must stay in the allowed region. The judge is often forgotten.
- Test sets made from real data are personal data. They need a purpose, an expiry date and deletion.
- Record every access to full content.
- Contracts with each provider about training and retention, enforced through routing: an app with health data can only reach approved targets.

## 17.5 Observing the platform itself

| Group | Metrics |
|---|---|
| Gateway | Added time p50/p99, error rate by cause, open streams |
| Providers | First token p95, errors, breaker state, share of fallbacks |
| Money | Spend per hour against normal, reservations never settled |
| Traces | Queue age, dropped share, unknown fields |
| Evaluation | Judge against human, share of scored traces, gate overrides |
| Use | Share of apps through the gateway, apps without any test set |

**Watch the share of fallbacks.** If 30% of traffic quietly runs on the second model, all your quality tests of the first one say little.

## 17.6 Deployment and versioning

- Configuration is code: reviewed, tested, released in steps. A wrong route is as harmful as a bug.
- Test every provider adapter daily with real calls, since providers change without notice.
- Keep the API stable; new fields only add.
- Scores always carry the version of the scorer.

## 17.7 Multi-tenancy

- Limits, keys, storage level, region and budget per app.
- Fair queues, and separate groups for critical apps.
- Teams see their own data; the platform team sees numbers, not content.

## 17.8 Cost

| Per month | Calculation | Cost |
|---|---|---|
| Model spend through the platform | 100M × 30 × $0.003 | $9,000,000 |
| Online scoring of 1% | 1M × 30 × $0.002 | $60,000 |
| Gateway, stores, queues | Assumption | $30,000 |
| **Platform in total** | | **$90,000, or 1% of model spend** |

**Where the platform saves money**

1. **Making cost visible.** Teams find waste themselves once they see it.
2. **Stable prompts** for the provider's cache.
3. **Small models where tests show equal quality.** Only possible with evaluation.
4. Stopping loops and forgotten test jobs.
5. Batch prices for work without hurry.

---

# 18. Build or buy, and rollout plan

| Part | Advice |
|---|---|
| Gateway | Use an existing one; write your own only for unusual needs |
| Trace store | Use an existing one; it is a database problem |
| Data sets, rubrics, labels | **Build yourself.** This knowledge is specific to you |
| Release rules | Build yourself, on top of the tool's API |

**Rollout**

1. **Record:** gateway with keys, cost and traces for three apps. No rules yet.
2. **Control:** limits, budgets, circuit breakers, tested fallback.
3. **Test:** 200 cases and code checks for the most important app.
4. **Judge:** calibrated model scoring, sampled online.
5. **Gate:** first as a warning, later as a block.
6. **All apps:** direct access to providers is closed.

Make the gateway *more attractive* than the direct way (automatic traces, fallback, no key handling) before you make it mandatory.

---

# 19. How to present this in 45 minutes

| Minutes | Do this |
|---|---|
| 0–5 | Clarify: gateway, evaluation or both; storage rules |
| 5–8 | Targets, and the availability argument |
| 8–11 | Capacity: connections, spans, judge cost |
| 11–17 | Two paths: fast and complete |
| 17–33 | Deep dives: **fallback and breakers, budgets, trace storage, judge and statistics** |
| 33–38 | The closed loop |
| 38–43 | Security, failure modes, cost |
| 43–45 | What to build first |

**Strong signals:** gateway more available than providers, no fallback after the first token, money separate from traces, kappa rather than agreement, paired comparison, results per group.

**Weak signals:** "just put LiteLLM in front", semantic cache as an easy win, "we ask GPT to rate from 1 to 10", a decision based on 20 examples.

---

# 20. Interview questions and answers

## A. Fundamentals

**Q1. Why do you need an LLM gateway?**
With one application, you do not. With many, it gives one place for keys, limits, cost, fallback and records. It also makes models exchangeable, since apps ask for a role and not for a model.

**Q2. Proxy or library?**
Proxy for everything that must be enforced. A thin library for the steps inside an agent, which the proxy cannot see. A shared trace ID joins both.

**Q3. Is the gateway a single point of failure?**
It can be. It is stateless, runs in several zones, works from its last configuration and depends on nothing slow. It must be more reliable than the providers, or it makes things worse. Critical apps have a tested emergency route.

**Q4. Why combine gateway and evaluation?**
The gateway sees real traffic, which is the best source of test cases, and it can send traffic in steps. Evaluation decides which version gets it. Together they make a loop that improves the product.

**Q5. What is lost by a unified API?**
Special features and exact behaviour. I translate the common part, show clearly what is not supported, and offer pass-through with the same keys, limits and logs.

## B. Reliability and routing

**Q6. The main provider hangs. What happens?**
The first requests reach the timeout for the first token and move to the second provider. After a few failures the breaker opens, and new requests go to the second one directly. Single test requests find out when the first is back. Traffic returns in steps.

**Q7. Why is a fallback alone not enough?**
Each request would first wait for the timeout. In my simulation, 120 people waited 11 seconds each. With a breaker there were 6.

**Q8. Can you fall back in the middle of a stream?**
Not transparently, since the user has already read the beginning. I send an error event, and the client may offer a restart. Continuing the text with another model is possible but risky in tone and content.

**Q9. How do you know that the fallback model works?**
It has its own prompt and passes the same tests. A small share of normal traffic runs on it permanently, and we switch deliberately every month.

**Q10. Which errors do you retry?**
Timeouts, 429 and 5xx, with random waiting time and limited attempts, in one layer only. Not invalid requests, blocked content or prompts that are too long.

**Q11. An EU customer's provider is down, and the US one works.**
The request fails, or uses another approved EU target. Data rules do not disappear in an outage. So two EU targets belong in the planning.

**Q12. How would you route by difficulty?**
Start with rules per use case. Then a small classifier, trained on where the small model fails. The router is evaluated like a model: quality and cost against "always large". Conversations stay on one model.

## C. Limits and cost

**Q13. How do you limit when the cost is only known afterwards?**
Reserve an estimate atomically, settle with the real number, and let reservations expire. Limits count tokens or money, not only requests.

**Q14. Redis is down. Do you let everything through?**
Neither everything nor nothing. Each instance uses its share of the limit locally. That is inexact for a short time, but protects both users and budget.

**Q15. How do you make sure that no usage is lost?**
Separate path from traces, written durably before it counts as done, with unique IDs so that repeats do no harm. I compare it with the invoice each month.

**Q16. Cost doubled overnight.**
Split by team, app, model, prompt version and token kind. Usual causes: a loop in an agent, a lost provider cache after a prompt change, longer context, or a fallback to a more expensive model. Alerts per hour, not per month.

**Q17. When is a semantic cache a good idea?**
For general questions with stable answers, without personal data, in one tenant, with constant checks. The savings are often smaller than hoped and the errors embarrassing. The provider's prompt cache has no such risk and comes first.

## D. Traces

**Q18. Why not store traces in Postgres?**
It works at the beginning. Later, large texts, many writes and analytical queries exceed it. A column store handles filters and sums, object storage holds the content, Postgres keeps the configuration.

**Q19. How do you handle a trace that lasts two hours?**
Spans arrive one by one and are immediately visible. The trace is a group of spans, not an object that must be complete. Scoring starts after a period of silence or an end mark.

**Q20. Head or tail sampling?**
Tail. Whether a run is interesting is only known at the end. Numbers are kept for everything; full content for errors, slow, expensive or badly rated runs, and a random share.

**Q21. How do you keep storage small?**
Store repeated messages once by hash, compress, move old data to cheap storage, sample ordinary runs. Agents repeat their whole context at each step, so removing repetition brings most.

**Q22. Would you rely on OpenTelemetry's GenAI conventions?**
For transport and structure, yes. The names are still under development, so I translate them into my own schema with a version.

## E. Evaluation

**Q23. How do you start with evaluation from zero?**
Read 50 to 100 real traces and note the errors. Group them. Write code checks for what is easy to check, and one judge question for each remaining important error type. Build 200 cases. A general "helpfulness score" does not help at the beginning.

**Q24. Can you trust an LLM as judge?**
After calibration, for a defined question. I compare it with expert labels, measure kappa, look at the disagreements and repeat this regularly. For facts and numbers I prefer code.

**Q25. Your judge agrees with humans in 90% of cases. Good?**
It depends on the distribution. If 90% of answers are good, "always yes" achieves the same. I ask for kappa and for the share of bad answers it finds.

**Q26. Yes/no or 1 to 10?**
Yes/no for defined criteria. Scales are used differently by people and models, and nobody can say what a 6 means. For comparing two versions, pairs in both orders work well.

**Q27. The new prompt is 2 points better on 100 cases. Release?**
That is probably noise. I compare per case, calculate an interval, look at important groups and add cases. If the change is cheap and a serious loss is excluded, I may release it to 5% and learn there.

**Q28. How do you evaluate an agent rather than a single answer?**
The result in the target system first, then the path (tools, cost, forbidden steps), then single critical steps. Several runs per case. No fixed ideal path.

**Q29. How do you prevent tuning to the test set?**
A hidden part only for releases, regular renewal from production, a limit on how often it is used, and a check for test cases in the prompt.

**Q30. Offline better, online worse.**
Test cases do not represent real use, the judge rewards something that users do not want, or latency has risen. I compare the groups, read traces and correct the test set.

**Q31. How do you notice that a provider silently changed its model?**
A small fixed test set through the gateway every hour, with alerts on scores, length and format. Pinned versions help where offered. The 2025 Claude incident shows that this can happen without anyone intending it.

**Q32. Do you score 100% of production traffic?**
Code checks yes, they cost nothing. Judges on a sample, with more weight on new versions, rare groups and suspicious cases. For totals, I calculate back to the real distribution.

## F. Security and operation

**Q33. What did the LiteLLM incident teach you?**
The gateway library itself was the entrance. So: fixed versions with hashes, a waiting period before new versions, a minimal image, outbound connections only to providers, and quick exchange of all keys as a practised procedure.

**Q34. How do you protect prompts in traces?**
Storage level per app, redaction before writing, encryption per tenant, restricted and recorded access, short retention. And no full content in ordinary logs.

**Q35. A user asks for deletion.**
Traces carry a pseudonymous user ID. A job deletes content, scores with text, test cases and copies, and reports completion. Billing numbers remain without personal data.

**Q36. How do you release a new gateway version?**
Zone by zone, with replayed traffic beforehand and automatic rollback. Old instances finish their open streams. Provider adapters have their own daily tests.

**Q37. One team's experiment slows down everyone.**
Experiments have the lowest priority, their own limits, and use batch interfaces. Critical apps have reserved quota.

## G. Judgement

**Q38. Teams avoid the gateway. What do you do?**
Find out why: missing features, delay, distrust. Offer pass-through, show the added time in each response and give them traces for free. Only then close direct access.

**Q39. You have six weeks and two engineers.**
An existing gateway with keys, cost and two providers. An existing trace tool. For one important app: 200 cases, code checks, one calibrated judge, a comparison in CI. No semantic cache, no smart routing.

**Q40. What is the weakest part of this design?**
The definition of quality. All mechanics are solvable, but rubrics and labels depend on experts with little time, and they age. I would invest in simple review tools and in regular reading of real traces.

**Q41. Will better models make evaluation unnecessary?**
No. Better models solve easy cases, and then products take on harder ones. Changes to models are themselves a reason for tests. What changes is the content of the test sets.

**Q42. How do you measure the success of the platform?**
Share of apps with a useful test set, time from idea to safe release, errors found before users see them, saved model cost, and outages that users did not notice.

---

# 21. Cheat sheet

**Say these sentences**

- "The gateway must be more reliable than what is behind it."
- "No fallback after the first token."
- "Observing must never hurt the observed."
- "Money and traces travel separately."
- "Agreement is not kappa."
- "Same cases, paired comparison."
- "Not 'is it proven worse', but 'can we exclude a serious loss'."
- "Yesterday's failure is tomorrow's test case."

**Numbers to remember**

| Item | Value |
|---|---|
| Example load | 100M calls per day, 3,500 per second at peak |
| Added time | About 5 ms |
| Cases to see 80% → 83% | About 2,700 per group |
| Visible with 200 cases per group | About 11 points |
| Judge on 1% of traffic | Under 1% of model spend |
| Three layers × three tries | 27 calls |

**Glossary**

| Term | Meaning |
|---|---|
| Circuit breaker | Stops calls to a failing target for a while |
| Confidence interval | Range in which the true value probably lies |
| Guardrail | Check on input or output |
| Judge | Model that scores answers |
| Kappa | Agreement beyond chance |
| Paired comparison | Both versions on the same cases |
| Pass-through | Request in the provider's original format |
| Shadow traffic | Copy of real requests; answers are not shown |
| Span, trace | One step; all steps of one run |
| Tail sampling | Deciding what to keep after the end |
| Virtual key | Key for the gateway, not for the provider |

---

# 22. Sources

Checked in December 2026. Vendor figures are the vendor's own and can favour it.

1. [Snyk: How a poisoned security scanner became the key to backdooring LiteLLM](https://snyk.io/articles/poisoned-security-scanner-backdooring-litellm)
2. [Anthropic: A postmortem of three recent issues](https://www.anthropic.com/engineering/a-postmortem-of-three-recent-issues)
3. [Simon Willison on the Anthropic postmortem](https://simonwillison.net/2025/Sep/17/anthropic-postmortem)
4. [InfoQ: Reducing false positives in semantic caching](https://www.infoq.com/articles/reducing-false-positives-retrieval-augmented-generation)
5. [Langfuse: ClickHouse at agent scale](https://langfuse.com/resources/engineering/clickhouse-at-agent-scale)
6. [Langfuse: v3 infrastructure evolution](https://langfuse.com/blog/2024-12-langfuse-v3-infrastructure-evolution)
7. [Braintrust: How Brainstore works](https://www.braintrust.dev/blog/brainstore-architecture)
8. [vCache: Verified semantic prompt caching, arXiv 2502.03771](https://arxiv.org/abs/2502.03771)
9. [Dash0: OpenTelemetry GenAI semantic conventions explained](https://www.dash0.com/knowledge/opentelemetry-genai-semantic-conventions-explained)
10. [Judging LLM-as-a-Judge, arXiv 2306.05685](https://arxiv.org/abs/2306.05685)
11. [LiteLLM: Benchmarks](https://docs.litellm.ai/docs/benchmarks)
