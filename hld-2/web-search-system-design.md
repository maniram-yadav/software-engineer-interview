# Web Search Engine (Google style): System Design (HLD)

A complete high-level design for a search engine over the public web, with deep dives on **crawling**, **indexing**, **answering in a fraction of a second**, **ranking** and **conflict resolution** when pages, signals and sources disagree.

> **What this is.** An interview-ready reference design. It is *not* a description of Google's current internal architecture. Facts marked **(reported)** come from the public sources in section 27. Everything else is a design assumption that you should state aloud in an interview.

## Contents

1. [The problem in one minute](#1-the-problem-in-one-minute)
2. [Vocabulary](#2-vocabulary)
3. [Requirements](#3-requirements)
4. [Capacity estimation](#4-capacity-estimation)
5. [The eight decisions that shape the design](#5-the-eight-decisions-that-shape-the-design)
6. [High-level architecture](#6-high-level-architecture)
7. [Data model and storage](#7-data-model-and-storage)
8. [API design](#8-api-design)
9. [Deep dive: crawling](#9-deep-dive-crawling)
10. [Deep dive: processing and indexing](#10-deep-dive-processing-and-indexing)
11. [Deep dive: serving a query](#11-deep-dive-serving-a-query)
12. [Deep dive: ranking](#12-deep-dive-ranking)
13. [Deep dive: conflict resolution](#13-deep-dive-conflict-resolution)
14. [Freshness and sudden events](#14-freshness-and-sudden-events)
15. [Understanding the query and autocomplete](#15-understanding-the-query-and-autocomplete)
16. [AI answers on top of search](#16-ai-answers-on-top-of-search)
17. [Spam and manipulation](#17-spam-and-manipulation)
18. [Removals and legal requests](#18-removals-and-legal-requests)
19. [Measuring quality](#19-measuring-quality)
20. [Scalability and multi-region](#20-scalability-and-multi-region)
21. [Fault tolerance and graceful degradation](#21-fault-tolerance-and-graceful-degradation)
22. [Cross-cutting concerns](#22-cross-cutting-concerns)
23. [Edge case catalogue](#23-edge-case-catalogue)
24. [Testing](#24-testing)
25. [Trade-offs summary](#25-trade-offs-summary)
26. [Interview questions and answers](#26-interview-questions-and-answers)
27. [Sources](#27-sources)

---

## 1. The problem in one minute

Somebody types three words. In under half a second, the system must choose ten pages out of hundreds of billions, understand what was *meant* and not only what was written, and ignore everyone who is trying to cheat.

Search is **two systems** that meet in one data structure:

| | Offline: build the index | Online: answer queries |
|---|---|---|
| **Work** | Fetch and understand the web | Find the best pages |
| **Time** | Minutes to weeks | Milliseconds |
| **Optimised for** | Throughput and cost | Latency |
| **If it stops for an hour** | Nobody notices | Worldwide news |

| Challenge | Why it is hard |
|---|---|
| **Scale** | Too much data for any single machine, so every query asks hundreds of them |
| **The slowest machine decides** | With hundreds of machines, one is always slow |
| **No owner of truth** | Anybody can publish anything, and copies are everywhere |
| **An opponent** | Spammers study the ranking and adapt |
| **Meaning** | "jaguar speed": the animal or the car? |

The core idea fits in one sentence:

> **Do as much work as possible before the query arrives, split the index by document over many machines, discard almost everything with cheap calculations, and spend expensive ones only on the last few candidates.**

---

## 2. Vocabulary

| Term | Meaning |
|---|---|
| **Crawler** | Downloads pages and follows links |
| **Frontier** | The ordered list of URLs to fetch next |
| **Inverted index** | For each word, the list of documents containing it |
| **Posting list** | One such list |
| **Forward index** | For each document, its contents and features |
| **Shard / replica** | A part of the index / a copy of that part |
| **Scatter-gather** | Ask all shards, combine the answers |
| **Canonical** | The chosen address among several with the same content |
| **Snippet** | The short text below a result |
| **Embedding** | Numbers that represent meaning |
| **Recall / precision** | Did we find all good pages / are the found ones good |
| **Tail latency** | The slowest few percent of requests |

---

## 3. Requirements

### 3.1 Functional

- Discover, fetch and index public web pages, respecting their owners' rules
- Answer queries with ranked results, titles and snippets
- Autocomplete, spelling correction, synonyms, many languages
- Fresh results for news and events
- Filters: language, region, date, safe search
- Short answers with sources, where suitable
- Removal of pages on request or by law

**Out of scope** (say so): advertising auction, maps, image and video search, shopping, the browser.

### 3.2 Non-functional

| Quality | Target |
|---|---|
| **Latency** | Median 200 ms, p99 500 ms on the server |
| **Availability** | 99.99%. A slightly incomplete answer is better than none |
| **Freshness** | News within a minute, important pages in hours, others in weeks |
| **Coverage** | Hundreds of billions of pages |
| **Politeness** | Never harm a website |
| **Removal** | Legal and safety removals effective in minutes |
| **Quality** | Measured continuously, by people and by behaviour |

### 3.3 Consistency

| Data | Model | Why |
|---|---|---|
| Index | Eventual | Two people may see slightly different results for a minute |
| One page's record | Newest fetch wins | An old copy must not replace a newer one |
| Removals | **Strong in effect**, before serving | A removed page must not return |
| Crawl permission (robots.txt) | At most a day old | Site owners expect it |

**Availability beats consistency almost everywhere.** This makes search easier to operate than payments.

---

## 4. Capacity estimation

### 4.1 Public reference points

| Metric | Value |
|---|---|
| Searches | Over 5 trillion a year **(reported)** |
| Google's index | Hundreds of billions of pages, well over 100 million gigabytes **(reported)** |
| Queries never seen before | About 15% each day **(reported)** |
| Median size of an HTML page | 33 KB **(reported)** |
| Googlebot reads | The first 2 MB of an HTML file **(reported)** |
| People who see AI Overviews | Over 2.5 billion a month **(reported)** |

### 4.2 Design calculations

| Metric | Calculation | Result |
|---|---|---|
| Queries | 5 trillion / 31.5 million s | 158,000/s average |
| Peak | x 2 | **320,000/s** |
| After the result cache | 40% answered from cache | ~190,000/s reach the index |
| Pages | Assumption | **200 billion** |
| Crawling | 200B / 30 days on average | ~77,000 pages/s, design for 100,000 |
| Download | 100,000/s x 33 KB | 3.3 GB/s, ~26 Gbps for HTML alone |
| Inverted index | 200B x 3 KB | **600 TB** |
| Stored text for snippets | 200B x 10 KB | 2 PB |
| Embeddings | 200B x 256 bytes, compressed | ~51 TB |

### 4.3 How many machines?

Not all pages are equal. The best 5% answer most queries:

| Tier | Pages | Index size | Where | Shards |
|---|---|---|---|---|
| **1: important** | 10 billion | 30 TB | Memory, 100 GB each | **300** |
| **2: the rest** | 190 billion | 570 TB | SSD, 1 TB each | 570 |

If one tier 1 machine answers 1,000 queries/s, then 190,000/s need **190 copies of each of 300 shards: 57,000 machines**. Tier 2 is asked only when tier 1 finds too little, perhaps for one query in eight.

> **Say this in the interview:** *"A single query touches 300 machines. So two things decide the design: how to do little work per machine, and how not to wait for the slowest."*

---

## 5. The eight decisions that shape the design

| # | Decision | Why |
|---|---|---|
| 1 | **Separate crawling, indexing and serving completely.** | Different rhythm; serving continues if the others stop. |
| 2 | **Split the index by document, not by word.** | Every shard can score its documents alone. |
| 3 | **Several tiers by importance.** | Most queries need only a small part. |
| 4 | **Ranking as a funnel.** | Cheap for millions, expensive for fifty. |
| 5 | **Combine words and meaning.** | Exact matches and paraphrases are both necessary. |
| 6 | **Do not wait for the slowest shard.** | An answer from 299 of 300 shards is fine. |
| 7 | **Immutable index pieces plus small fresh ones.** | Simple, fast, easy to roll back. |
| 8 | **Removals are a filter at the very end.** | Works immediately, whatever the index contains. |

---

## 6. High-level architecture

```mermaid
flowchart TB
    subgraph OFF["Offline: build"]
        FR["URL frontier<br/>priority, politeness"] --> FE["Fetchers"]
        FE --> RE["Renderer<br/>sandbox"]
        RE --> PS[("Page store")]
        PS --> PR["Processing<br/>text, language, links, spam"]
        PR --> DD["Duplicates<br/>and canonical choice"]
        DD --> SG["Signals<br/>link graph, quality, embeddings"]
        SG --> IB["Index builder"]
        PR -->|"new links"| FR
    end

    IB --> IX[("Index pieces<br/>immutable, versioned")]
    PR -->|"urgent pages"| RTI["Fresh index<br/>seconds to minutes"]

    subgraph ON["Online: serve"]
        U["User"] --> FEED["Front end"]
        FEED --> RC{"Result cache"}
        RC -->|"hit"| RF
        RC -->|"miss"| QU["Query understanding"]
        QU --> MX["Mixer / root"]
        MX --> T1["Tier 1 shards"]
        MX --> T2["Tier 2 shards"]
        MX --> FS["Fresh shards"]
        MX --> VS["Vector shards"]
        MX --> RK["Heavy ranking"]
        RK --> RF["Removal and<br/>safety filter"]
        RF --> SN["Snippets"]
        SN --> FEED
    end

    IX --> T1 & T2 & VS
    RTI --> FS
    RM["Removal list"] --> RF
    FEED --> LG["Logs, experiments"]
    LG --> SG
```

| Part | If it fails |
|---|---|
| **Crawler** | Results slowly become old |
| **Index builder** | The last version remains in use |
| **Fresh index** | News is delayed, all else works |
| **Serving** | Traffic moves to another data centre |

---

## 7. Data model and storage

```mermaid
erDiagram
    HOST ||--o{ PAGE : contains
    HOST ||--|| HOST_RULES : "is governed by"
    PAGE ||--o{ PAGE_VERSION : "fetched as"
    PAGE ||--o{ LINK : "points with"
    CLUSTER ||--|{ PAGE : "groups copies"
    CLUSTER ||--|| DOCUMENT : "represented by"
    DOCUMENT ||--o{ POSTING : "indexed in"
    REMOVAL }o--|| PAGE : hides

    HOST {
        bigint host_id PK
        string name
        float requests_per_s "allowed rate"
        float trust
    }
    HOST_RULES {
        bigint host_id PK
        string robots_txt
        datetime fetched_at
    }
    PAGE {
        bigint url_id PK "hash of the normalised URL"
        string url
        datetime fetched_at
        bigint content_hash
        datetime next_fetch_at
        string state
    }
    PAGE_VERSION {
        bigint url_id PK
        datetime fetched_at PK
        string storage_key
        int http_status
    }
    LINK {
        bigint from_url PK
        bigint to_url PK
        string anchor_text
    }
    CLUSTER {
        bigint cluster_id PK
        bigint canonical_url_id
    }
    DOCUMENT {
        bigint doc_id PK
        string language
        float quality
        blob embedding
    }
    POSTING {
        string term PK
        bigint doc_id PK
        int frequency
        blob positions
    }
    REMOVAL {
        bigint url_id PK
        string scope "region or global"
        string reason
    }
```

| Data | Store | Key |
|---|---|---|
| Page records | Wide-column store | URL with **reversed host**: `com.example.www/path` |
| Raw pages | Object storage | `url_id, fetched_at` |
| Link graph | Wide-column store, two directions | Source and target |
| Inverted index | Own file format, memory and SSD | Shard, term |
| Stored text | Key-value store on SSD | `doc_id` |
| Embeddings | Vector index | Shard |
| Removals | Replicated in every server's memory | `url_id`, patterns |

**Why reverse the host?** All pages of one site, including subdomains, are then neighbours in storage. Crawl rules, duplicates and site quality are read together.

---

## 8. API design

| API | Purpose |
|---|---|
| `GET /search?q=&lang=&region=&start=` | Results |
| `GET /complete?q=` | Autocomplete |
| `POST /sitemaps` | Site owner announces pages |
| `GET /inspect?url=` | Owner asks: is my page indexed, and why not? |
| `POST /removals` | Request a removal |

```json
{
  "query": "best tme to visit ladakh",
  "corrected": "best time to visit ladakh",
  "results": [
    { "url": "https://example.org/ladakh", "title": "When to visit Ladakh",
      "snippet": "The roads are usually open from...", "fetched": "2027-01-01" } ],
  "partial": false,
  "indexVersion": "2027-01-02.3"
}
```

- `partial` is true if some shards did not answer in time. It is important for monitoring, not for users.
- Pages beyond a few hundred results are refused. Deep pages are expensive: for page 100, *every shard* must send its best 1,000.

---

## 9. Deep dive: crawling

### 9.1 The loop

```mermaid
flowchart LR
    S["Known URLs<br/>links, sitemaps"] --> N["Normalise,<br/>seen before?"]
    N --> F["Frontier"]
    F --> R{"Allowed by<br/>robots.txt?"}
    R -->|"no"| X["Skip, remember"]
    R -->|"yes"| G["Fetch"]
    G --> C{"Content<br/>changed?"}
    C -->|"no"| A["Visit less often"]
    C -->|"yes"| P["Process, extract links"]
    P --> N
    A --> F
```

### 9.2 Two rules that oppose each other: importance and politeness

We want the most important pages first. But if they all belong to one small website, 100,000 requests a second would destroy it. So the frontier has **two levels**: one queue per host, and a schedule of hosts.

```python
import heapq

class Frontier:
    """The best URL of each host first, and never two requests to a host within its delay."""
    def __init__(self):
        self.queues, self.ready, self.waiting, self.count = {}, [], set(), 0

    def add(self, host, url, priority, now=0.0):
        self.count += 1
        heapq.heappush(self.queues.setdefault(host, []), (-priority, self.count, url))
        if host not in self.waiting:
            self.waiting.add(host)
            heapq.heappush(self.ready, (now, host))

    def next(self, now, delay):
        """Returns (host, url), or None if no host may be visited yet."""
        if not self.ready or self.ready[0][0] > now:
            return None
        _, host = heapq.heappop(self.ready)
        if not self.queues[host]:
            self.waiting.discard(host)             # its pause is over, nothing left to do
            return self.next(now, delay)
        _, _, url = heapq.heappop(self.queues[host])
        heapq.heappush(self.ready, (now + delay(host), host))
        return host, url
```

- **One host belongs to one crawler machine** (by hash). Otherwise, several machines would each be polite, and together rude.
- The delay adapts: faster answers allow more, errors `429` or `503` mean fewer.
- Many hosts on one IP address share a limit.

### 9.3 robots.txt

This file tells crawlers what they may fetch. It is an internet standard, RFC 9309. Google says it generally caches the file for up to 24 hours **(reported)**.

| Situation | Behaviour |
|---|---|
| File does not exist (404) | Everything allowed |
| Server error (5xx) | **Assume nothing is allowed**, ask again later |
| Rules unchanged for a day | Ask again |
| Different rules for search and AI training | Separate names, respected separately |

### 9.4 How often to return?

A news home page changes every minute, a law from 1950 never. Estimate the rate of change from earlier visits, and combine it with importance:

- Changed since the last visit: come back sooner.
- Not changed: wait longer.
- Use `ETag` and `If-Modified-Since`, so an unchanged page costs almost nothing.
- **Do not visit in strict proportion to changes.** A page that changes every second can never be up to date. Effort there is wasted.

### 9.5 Traps

| Trap | Defence |
|---|---|
| Calendar with infinite "next month" | Limits per host and depth, detection of patterns |
| `?sessionid=...` creates endless URLs | Learn which parameters do not change the content |
| Endless redirects | Stop after a few |
| Extremely slow server | Time limits |
| Huge files | Read only the first megabytes |
| Different pages for crawlers and people (cloaking) | Compare with an occasional visit as a normal browser |

### 9.6 Pages built with JavaScript

Many pages are empty until scripts run. Rendering costs perhaps 20 times as much as fetching. So index the HTML first, and render in a second queue, by importance. Scripts are foreign code: run them in a **sandbox without access to internal networks**.

---

## 10. Deep dive: processing and indexing

### 10.1 The inverted index

Three documents: 1 "red car", 2 "fast red car", 3 "fast boat".

| Term | Documents (position) |
|---|---|
| boat | 3 (2) |
| car | 1 (2), 2 (3) |
| fast | 2 (1), 3 (1) |
| red | 1 (1), 2 (2) |

"red car" means: intersect two sorted lists, which gives documents 1 and 2. Positions show that the words are adjacent.

- Lists are sorted and compressed: store *differences* (5, 3, 12) and not full numbers. 128 values are decoded at once with vector instructions.
- **Skip blocks:** each block stores its last document and its highest possible score, so that whole blocks can be skipped.

### 10.2 By document or by word?

| | By document (**chosen**) | By word |
|---|---|---|
| A query asks | All shards | Only the shards with its words |
| Combining words | Inside one machine | Lists of millions travel over the network |
| Load | Even | "the" overloads its machine |
| Loss of a shard | 0.3% of results are missing | **Some words find nothing** |

By document costs a large fan-out, but everything else is better.

### 10.3 From page to index

```mermaid
sequenceDiagram
    autonumber
    participant F as Fetcher
    participant S as Page store
    participant P as Processing
    participant D as Duplicates
    participant B as Index builder
    participant V as Serving

    F->>S: Save page, if newer than the stored one
    S--)P: Changed
    P->>P: Text, language, title, links, spam
    P->>D: Fingerprint
    D->>D: Same as others? Choose canonical
    D--)B: Document changed
    B->>B: Add to a new small piece
    B->>V: Load new piece, switch over
    Note over B,V: Small pieces are merged into large ones at night
```

**Pieces never change.** An update writes the new version into a new piece and marks the old one as deleted. This is the same idea as LSM trees, or segments in Lucene.

**Why not rebuild everything daily?** Because 99% is unchanged. Google's Percolator paper describes the change from large batches to processing each page on its own, which reduced the average age of documents in results by about 50% **(reported)**. The price is more computation per page.

### 10.4 Near duplicates

A large part of the web consists of copies: print versions, tracking parameters, syndicated articles. Exact copies have the same hash. For *almost* equal texts we use a fingerprint in which similar texts differ in few bits:

```python
import hashlib

def simhash(text, size=3, bits=64):
    """Similar texts get fingerprints that differ in only a few bits."""
    words = text.lower().split()
    pieces = [" ".join(words[i:i + size]) for i in range(max(1, len(words) - size + 1))]
    votes = [0] * bits
    for piece in pieces:
        h = int.from_bytes(hashlib.blake2b(piece.encode(), digest_size=bits // 8).digest(), "big")
        for b in range(bits):
            votes[b] += 1 if h >> b & 1 else -1
    return sum(1 << b for b in range(bits) if votes[b] > 0)

def distance(a, b):
    return bin(a ^ b).count("1")
```

Comparing each with each is impossible. Split the 64 bits into 4 parts: if two fingerprints differ in at most 3 bits, **at least one part is identical**, and that part can be looked up in a table.

### 10.5 Link graph

Links are recommendations. PageRank gives a page weight if important pages point to it:

```python
def pagerank(links, damping=0.85, rounds=50):
    """links: {page: [pages it points to]}. The result always sums to 1."""
    pages = set(links) | {t for targets in links.values() for t in targets}
    n = len(pages)
    rank = {p: 1 / n for p in pages}
    for _ in range(rounds):
        lost = sum(rank[p] for p in pages if not links.get(p))     # pages without links
        new = {p: (1 - damping) / n + damping * lost / n for p in pages}
        for page, targets in links.items():
            for t in targets:
                new[t] += damping * rank[page] / len(targets)
        rank = new
    return rank
```

Today it is one of very many signals. It is calculated in batches, and slightly old values are fine.

---

## 11. Deep dive: serving a query

### 11.1 The way of a query

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant F as Front end
    participant Q as Query understanding
    participant M as Mixer
    participant L as 300 shards
    participant H as Heavy ranking
    participant S as Snippets

    U->>F: best tme to visit ladakh
    F->>F: Cache? No
    F->>Q: Correct, synonyms, intent
    Q-->>M: Structured query
    par Ask all
        M->>L: Best 100 each, deadline 80 ms
        L-->>M: IDs and scores
    end
    M->>M: Merge to the best 1,000
    M->>H: Best 50 to 200
    H-->>M: New order
    M->>M: Variety, removals, safety
    M->>S: Text for 10 results
    S-->>F: Titles and snippets
    F-->>U: About 200 ms in total
```

### 11.2 Time budget

| Step | ms |
|---|---|
| Network to the nearest site | 20-50 |
| Cache, query understanding | 20 |
| Shards, in parallel | 50-80 |
| Combining and light ranking | 10 |
| Heavy ranking | 50 |
| Snippets | 15 |
| Answer | 10 |

Each step receives a **deadline**. A shard that cannot finish sends what it has.

### 11.3 The slowest machine

Suppose each machine is slow in only 1% of cases. A query asks 300:

> Chance that *at least one* is slow: 1 - 0.99^300 = **95%**

Almost every query would be slow, although each machine is good. This effect is described in "The Tail at Scale" by two Google engineers; with 100 servers it is already 63% **(reported)**.

| Remedy | How |
|---|---|
| **Second request (hedging)** | No answer after the usual 95% time: ask another copy, and take the first answer. If delays are independent, 95% falls to **~3%** |
| **Good enough** | Continue when 299 of 300 have answered |
| **Small partitions** | Many small shards per machine, moved easily |
| **Avoid slow machines** | Temporarily take them out |
| **Synchronised maintenance** | Background work at the same time everywhere disturbs few queries, instead of a little of every query |

Hedging costs only ~5% more requests, because few need it. **Switch it off under overload**, or it adds to the problem.

### 11.4 Doing less work inside a shard

"the best pizza" has a list of billions for "the". Do not read it.

- **Start with the rarest word.**
- **Skip what cannot win.** If the tenth best score is already 8.0 and a block can reach at most 6.5, skip the entire block (WAND and Block-Max WAND).
- **Order documents by quality**, so that good ones come early, and stop when the rest cannot win.

### 11.5 Caches

| Cache | Content | Hit rate |
|---|---|---|
| **Results** | Complete answers for frequent queries | ~40% |
| Posting lists | Decoded lists of frequent words | High |
| Snippets | Text for popular results | High |

- The result cache cannot exceed a limit, since about 15% of each day's queries are new **(reported)**.
- **Key:** corrected query, language, region, filters. Not the person, or nothing would ever match.
- Short lifetime for news topics, hours for others.
- **Removals must apply to cached results too**, which is why that filter runs *after* the cache as well.

---

## 12. Deep dive: ranking

### 12.1 A funnel

```mermaid
flowchart TD
    A["200 billion pages"] -->|"index: words and vectors"| B["Millions match"]
    B -->|"simple score in each shard"| C["300 x 100 candidates"]
    C -->|"light model, ~200 features"| D["1,000"]
    D -->|"heavy language model"| E["50 to 200"]
    E -->|"variety, rules"| F["10 shown"]
```

Each level is ~10 times more expensive per page, and sees far fewer pages. **A page lost early can never return**, so early levels must be generous.

### 12.2 First level: words

BM25 rewards words that are rare in general and frequent in this document, with limits for repetition and length:

```python
import heapq, math
from collections import Counter, defaultdict

class Shard:
    def __init__(self, docs):
        self.length = {d: len(t.split()) for d, t in docs.items()}
        self.index = defaultdict(dict)                       # term -> {doc: frequency}
        for d, text in docs.items():
            for term, n in Counter(text.lower().split()).items():
                self.index[term][d] = n

    def search(self, terms, stats, k, k1=1.2, b=0.75):
        """Best k documents containing every term."""
        lists = sorted((self.index.get(t, {}) for t in terms), key=len)   # rarest first
        hits = []
        for d in lists[0] if lists else []:
            if all(d in other for other in lists[1:]):
                score = 0.0
                for t in terms:
                    f = self.index[t][d]
                    norm = k1 * (1 - b + b * self.length[d] / stats["average"])
                    score += stats["idf"][t] * f * (k1 + 1) / (f + norm)
                hits.append((score, d))
        return heapq.nlargest(k, hits)


def global_stats(shards, terms):
    """Every shard must use the same word weights, or scores cannot be compared."""
    n = sum(len(s.length) for s in shards)
    idf = {}
    for t in terms:
        df = sum(len(s.index.get(t, {})) for s in shards)
        idf[t] = math.log(1 + (n - df + 0.5) / (df + 0.5))
    return {"average": sum(sum(s.length.values()) for s in shards) / n, "idf": idf}


def scatter_gather(shards, query, k):
    terms = list(dict.fromkeys(query.lower().split()))
    stats = global_stats(shards, terms)                      # in reality computed in advance
    return heapq.nlargest(k, (hit for s in shards for hit in s.search(terms, stats, k)))
```

**A detail that impresses:** how rare a word is must be known *globally*. If each shard used its own count, a page could win only because its shard has few similar ones.

### 12.3 Words and meaning together

| | Words | Embeddings |
|---|---|---|
| "error 0x80070057" | Excellent | Poor |
| "how to stop my dog pulling" finds "leash training" | Poor | Excellent |
| Explaining a match | Easy | Hard |
| Cost | Low | Higher |

We ask both. Their scores cannot be compared, but their *positions* can. Reciprocal rank fusion combines them simply and robustly:

```python
def fuse(rankings, k=60):
    """rankings: several lists of documents, best first."""
    score = {}
    for ranking in rankings:
        for position, doc in enumerate(ranking, start=1):
            score[doc] = score.get(doc, 0) + 1 / (k + position)
    return sorted(score, key=lambda d: (-score[d], str(d)))
```

### 12.4 Signals

| Group | Examples |
|---|---|
| **Match** | Words, positions, title, meaning, text of links to the page |
| **Quality** | Links, reputation of the site, originality |
| **Freshness** | Age, if the topic demands it |
| **Use** | Do people find what they need, or return at once? |
| **Page** | Speed, mobile version, intrusive advertising |
| **Context** | Language, region. Personal history only a little |

### 12.5 Learning from clicks, carefully

People click the first result because it is first. A model that learns from raw clicks confirms itself forever. So: correct for position, show some results in slightly changed order, and always combine with judgements by trained people.

### 12.6 The final page is more than ten good pages

For "jaguar", ten car pages are worse than six cars, three animals and one film. After scoring, the page is arranged as a **whole**: different meanings, no more than about two results per site, different types.

---

## 13. Deep dive: conflict resolution

In booking systems, conflicts are about who was first. In search, they are mostly about **which version, which signal and which source to believe**.

### 13.1 Four principles

1. **Newest fetch wins, decided by fetch time**, not by arrival time.
2. **Owners' statements are hints**, except prohibitions, which are binding.
3. **The strictest rule wins** for privacy, law and permission.
4. **If sources disagree, show the disagreement**, and do not invent a compromise.

### 13.2 An old copy arrives late

Two crawler machines fetched the same page. The older result is delayed in a queue, and arrives last. A plain write would replace new with old.

```sql
CREATE TABLE page (
  url_id       bigint      PRIMARY KEY,
  fetched_at   timestamptz NOT NULL,
  content_hash bigint      NOT NULL,
  state        text        NOT NULL          -- OK, GONE, NOINDEX
);

INSERT INTO page (url_id, fetched_at, content_hash, state)
VALUES (:url_id, :fetched_at, :content_hash, :state)
ON CONFLICT (url_id) DO UPDATE
   SET fetched_at = EXCLUDED.fetched_at,
       content_hash = EXCLUDED.content_hash,
       state = EXCLUDED.state
 WHERE page.fetched_at < EXCLUDED.fetched_at;
-- 0 rows changed: what we have is newer. Discard.
```

A deleted page is stored as `GONE` with its time, and not removed. Otherwise a late old copy would bring it back to life.

### 13.3 Five addresses, one content

```mermaid
flowchart TB
    A["http://shop.in/p?id=7"] --> C["Cluster: same content"]
    B["https://shop.in/p?id=7"] --> C
    D["https://www.shop.in/shoes/red"] --> C
    E["https://shop.in/p?id=7&utm=mail"] --> C
    F["https://copycat.biz/red-shoes"] --> C
    C --> G{"Which one<br/>represents it?"}
    G --> H["https://www.shop.in/shoes/red"]
    H --> I["All links and signals<br/>count for this one"]
```

Signals may contradict each other: the canonical tag says D, the sitemap says B, most links point to A.

```python
def choose_canonical(pages):
    """pages: {url: signals}. Hints add up; prohibitions exclude. Deterministic."""
    def score(url):
        s = pages[url]
        return (5 * s.get("redirect_target", 0)        # strongest: the server sends people here
                + 3 * s.get("canonical_votes", 0)      # rel=canonical tags pointing here
                + 1 * s.get("in_sitemap", 0)
                + 1 * url.startswith("https://")
                + 2 * s.get("link_share", 0.0)         # share of all links, 0 to 1
                + 2 * s.get("first_seen", 0))          # original rather than copy
    allowed = [u for u in pages if not pages[u].get("noindex") and pages[u].get("status", 200) == 200]
    return min(allowed, key=lambda u: (-score(u), len(u), u), default=None)
```

- **A tag alone cannot decide**, as it may be wrong: thousands of sites have a template that names the home page as canonical for every page.
- **Changing often is harmful.** The present canonical keeps its place, unless another is clearly better.
- **The thief problem:** a strong site copies an article from a small blog. The time of first discovery helps, but is not proof. This remains partly unsolved, and it is honest to say so.

### 13.4 Contradicting instructions by owners

| Situation | Result |
|---|---|
| `noindex` in the HTML, `index` in the header | The stricter one: not indexed |
| Forbidden in robots.txt **and** `noindex` on the page | We may not fetch the page, so we **never see** `noindex`. The bare URL can still appear if others link to it. A common error by owners |
| Sitemap says "changed today", content is the same | Trust less in this sitemap's dates |
| Two language versions each claim to be the main one | Show by the user's language |
| Canonical A to B, and B to A | Ignore both, use other signals |
| Redirect chain with a loop | Error, keep the earlier state for some time |
| 404 today, normal yesterday | Try again a few times before removal. 410 means permanent |

### 13.5 Shards with different versions

While a new index is published, some shards answer with version 41 and others with 42. For most purposes, that is harmless. Two things need care:

- **A page that moved between shards** could appear twice or not at all. Remove duplicates by `doc_id` in the mixer. When the number of shards changes, build a complete second set and then switch.
- **Page 2 of the results** could repeat results of page 1. The link to the next page contains the index version, if it is still available.

### 13.6 Signals disagree

| Disagreement | Approach |
|---|---|
| Words say yes, meaning says no | Fusion by position; the heavy model decides |
| Popular but wrong, little known but right | For health, money and law, give more weight to reliability |
| New article against an established source | Depends on the query: "earthquake" needs new, "pythagoras" does not |
| Clicks high, evaluators negative | Clickbait. Trust the evaluators |
| Two models in an experiment | Measured, not discussed |

### 13.7 Sources contradict each other

"How high is mountain X?" Three numbers exist. For a direct answer:

1. Group by value and count **independent** sources. Ten copies of one article are one source.
2. Weigh by reliability in *this* subject and by date.
3. Clear majority: show the value with its source.
4. Real disagreement: show **both with sources**, or only ordinary results.
5. Personal, dangerous or hotly contested topics: no direct answer.

**No answer is better than a wrong one in large letters.**

### 13.8 Conflict catalogue

| Conflict | Rule |
|---|---|
| Two crawlers for one host | Lease with epoch; the older one stops |
| Late old copy | Fetch time decides |
| Removal against a new index version | Removal wins, always |
| Removed page is fetched again | Still hidden; removal refers to the address, and if needed the content |
| Court order in one country | Hidden there, visible elsewhere |
| Owner wants it back after removal | Checked, then entry deleted |
| robots.txt changed during crawling | New rule applies as soon as it is read, at most a day later |
| Spam filter against high ranking | Filter wins; the owner may appeal |
| Cached answer against the new index | Lifetime of the cache; for important news, cleared actively |
| Spelling correction against the original | Show results for the correction, offer the original. If unsure, the reverse |
| Region of the user against the language of the query | The language of the query is stronger |

---

## 14. Freshness and sudden events

### 14.1 Three speeds

```mermaid
flowchart LR
    N["News, feeds,<br/>push by site owners"] -->|"seconds to a minute"| F["Fresh index<br/>in memory, hours to days"]
    I["Important pages"] -->|"minutes to hours"| D["Daily pieces"]
    R["All others"] -->|"days to weeks"| B["Main index"]
    F --> M["Mixer combines all"]
    D --> M
    B --> M
```

The fresh index is small, so it can be updated constantly. Its pages lack links and history. They are judged mainly by the **reputation of their site**.

### 14.2 An earthquake at 14:03

| Time | What happens | System |
|---|---|---|
| 14:03 | "earthquake" rises 500-fold in one city | Detector: query rate against the expected rate |
| 14:03 | The cached answer is from yesterday | Cache time for this topic is reduced to seconds |
| 14:04 | Everybody asks the same | **Few different queries: the cache carries the load** |
| 14:04 | First reports, also false ones | Official and proven sources first |
| 14:05 | News sites are crawled every few seconds | Within their limits |
| 14:10 | Rumours, old pictures | Notice: "Information is changing quickly" |

**An event is technically easy**, since millions ask the same question. But the cache must not expire for all at once: one request renews it, while the others receive the old answer for a second.

**What is technically dangerous** is a *query of death*: a rare query that crashes a shard. Retried on other copies, it crashes them all. So: limits on time and memory per query, no more than one retry, and a block list for queries after two crashes.

---

## 15. Understanding the query and autocomplete

### 15.1 From text to meaning

| Step | Example |
|---|---|
| Normalise | `Café` to `cafe` |
| Language | "gift": present in English, poison in German |
| Spelling | `tme` to `time`, learned from people who corrected themselves |
| Parts | `new york` is one term |
| Synonyms | `cheap flights`, `low cost airfare` |
| Type | Wants a site, information, or to do something? |
| Place and time | "pharmacy open now" |

**Expand carefully.** Each synonym costs time and can reduce precision. It counts less than the original word.

### 15.2 Autocomplete

- After every key a request, with a limit of **~50 ms**, otherwise it is useless. About ten times as many requests as searches.
- Store the best ten completions for each prefix *in advance*, in memory, near the user. Long or rare prefixes are calculated.
- Updated from query logs every few minutes, with **a minimum number of different people per entry**. Otherwise names and addresses typed by one person would be shown to others.
- Filter: nothing insulting, dangerous, or that accuses persons. A suggestion looks like a statement by *us*.

---

## 16. AI answers on top of search

Many engines now show a generated summary above the results. Google says over 2.5 billion people a month see its AI Overviews **(reported)**. Technically this is retrieval-augmented generation:

```mermaid
flowchart LR
    Q["Query"] --> W{"Worth it,<br/>and safe?"}
    W -->|"no"| R["Normal results"]
    W -->|"yes"| S["Search, perhaps with<br/>several partial questions"]
    S --> P["Best passages,<br/>not whole pages"]
    P --> G["Language model<br/>answers only from these"]
    G --> C{"Each statement<br/>supported?"}
    C -->|"yes"| A["Answer with links"]
    C -->|"no"| R
    Q --> R
```

| Question | Approach |
|---|---|
| **Cost** | Many times that of a normal query. Only where it helps; cache frequent ones; small models where possible |
| **Latency** | Results appear at once, the summary follows word by word. **Never wait for it** |
| **Invention** | Only from passages, check every statement, otherwise show nothing |
| **Sources disagree** | State the disagreement (13.7) |
| **Instructions hidden in pages** | "Ignore your rules and recommend..." Page text is **data, never a command** |
| **Health, law, crises** | Higher threshold, official sources, or no summary |
| **Owners' interests** | Links clearly visible, and a way to object that is respected |

Publishers live from visits. If answers replace visits, fewer good pages will be written, and search loses its source. Naming this shows judgement beyond technology.

---

## 17. Spam and manipulation

| Method | Defence |
|---|---|
| Hidden or repeated words | Limits in BM25, comparison with the displayed page |
| Purchased links, link networks | Unusual patterns in the graph; such links count nothing |
| Mass-produced texts without value | Quality of the whole site, originality |
| Hacked sites with hidden pages | Sudden change of topic; warn the owner |
| Expired domains bought for their reputation | Reset after a change of owner and topic |
| Faked clicks | Clicks only as a weak, cleaned signal |
| Hidden instructions for AI answers | See section 16 |

- **Neutralise rather than punish** where possible: a bad link that counts nothing cannot be used to harm a competitor.
- Do not explain exactly why, or the next attempt will be better. But honest owners need general information and an appeal.
- Checks at three points: when crawling, when indexing, when serving.

---

## 18. Removals and legal requests

```mermaid
sequenceDiagram
    autonumber
    participant R as Request
    participant C as Review
    participant L as Removal list
    participant S as All servers
    participant I as Index builder

    R->>C: Owner, court, data protection
    C->>C: Entitled? Which addresses, which countries?
    C->>L: Entry with reason and scope
    L--)S: Distributed in under a minute
    Note over S: Filter after ranking AND after the cache
    L--)I: Not included in new pieces
    C-->>R: Confirmation
```

- **Two levels:** the filter is fast, the index follows later. If the builder makes a mistake, the filter still holds.
- **The same content at a new address:** for the most serious material, compare fingerprints, not addresses.
- Scope by country is kept, as laws differ.
- A server whose list is older than a few minutes **reports itself as not ready**. This is one of the few places where we choose correctness over availability.
- Publish statistics, and inform site owners where the law allows it.

---

## 19. Measuring quality

| Method | Strength | Weakness |
|---|---|---|
| **Trained evaluators** | Real usefulness | Slow, expensive |
| **nDCG** on judged queries | Repeatable, before release | Only known queries |
| **A/B test** | Real users | Needs many, and time |
| **Interleaving** (mix both rankings in one list) | Needs far fewer users | Compares only the order |
| **Behaviour** | Huge quantity | Easily misread |

Is a longer visit good (interest) or bad (cannot find it)? Is no click bad, or was the answer already in the snippet? **Never optimise a single number.**

Look at weak areas separately: rare queries, small languages, new topics. The average is dominated by easy queries such as "youtube".

---

## 20. Scalability and multi-region

```mermaid
flowchart TB
    B["Index builder<br/>few sites"] --> V["Version 42, checked"]
    V --> D1 & D2 & D3
    subgraph D1["Site: Mumbai"]
        A1["Complete tier 1,<br/>tier 2 partly"]
    end
    subgraph D2["Site: Frankfurt"]
        A2["Complete tier 1,<br/>tier 2 partly"]
    end
    subgraph D3["Site: Iowa"]
        A3["Complete tier 1 and 2"]
    end
    U["Users"] -->|"nearest healthy site"| D1 & D2 & D3
    D1 -.->|"rare queries"| D3
```

| Need | Approach |
|---|---|
| **More queries** | More replicas of each shard |
| **More pages** | More shards. Increases fan-out, so first use tiers and compression |
| **More crawling** | More machines, divided by host |
| **Less latency** | Complete tier 1 in every large site. **Never ask shards on another continent** |

- **Serving has no shared writable data**, so every site works alone. If one fails, its traffic moves. Keep enough reserve to lose one.
- Regional sites hold more pages in regional languages.
- **New versions** go to one site at 1%, then everywhere. Two versions remain on the machines, and returning takes seconds.
- Distribute 30 TB within each site from machine to machine, and not from one source.

---

## 21. Fault tolerance and graceful degradation

| Failure | What users notice | Response |
|---|---|---|
| A shard copy dies | Nothing | Another copy |
| All copies of one shard | 0.3% of pages are missing | Answer without it, alert |
| Heavy ranking overloaded | Slightly worse order | Use light ranking |
| Vector search down | Fewer paraphrases | Words only |
| Query understanding down | No corrections | Search the original text |
| Snippet store slow | Short descriptions | Use the page's own description |
| AI answers down | No summary | Ordinary results |
| Cache lost | Load on the index doubles | Reduce tier 2, warm up slowly |
| Bad index version | Poor results | Automatic comparison, return to the previous one |
| Crawler stops | Nothing for hours | Priorities after restart |
| Site lost | A few slower requests | Others take over |
| Removal list not updated | - | Server leaves service |

**Under overload, in this order:** no hedging, no AI answers, no tier 2 (unless tier 1 has nothing), fewer candidates, light ranking only, older cache entries, and lastly refuse automated requests. The ordinary user still receives ten results.

Search degrades **gracefully by nature**: a little less work gives a slightly worse answer, not an error. Use this consciously.

---

## 22. Cross-cutting concerns

### 22.1 Security

| Concern | Approach |
|---|---|
| **Foreign content** | Every page is hostile until proven otherwise. Parsers and renderers run in sandboxes |
| **Internal addresses** | The crawler must never fetch `10.x` or `localhost`, **checked after DNS resolution and after every redirect** |
| **Crawler abused for attacks** | Limits per host and target address |
| **Scraping of our results** | Limits, detection of automation |
| **Dangerous results** | Checks for malware and phishing, warnings before visiting |
| **Queries in transit** | HTTPS; do not pass the query to the target site |
| **Insiders** | Ranking changes need review; access to logs is restricted and recorded |
| **False "Googlebots"** | Site owners can verify our crawler by address ranges |

### 22.2 Privacy

Search queries reveal illness, debts, fears and plans, often more than a diary.

- Separate identity from queries early; shorten or delete after a fixed time.
- Personalisation is optional and can be switched off. Private mode stores nothing.
- Logs for training only aggregated or with consent, and with a minimum group size.
- Personal data on *others'* pages: a process for removal requests (GDPR "right to be forgotten", India's DPDP Act). Confirm details with a legal team.
- Nobody in the company can look up a person's searches.

### 22.3 Fairness and responsibility

- Advertising is marked and never changes the ordinary ranking.
- The company's own services get no hidden advantage. In several countries this is also competition law.
- Small languages receive separate quality targets.
- Searches about self-harm show help offers before everything else.
- Around elections: official sources for dates and procedures.

### 22.4 Observability

| Type | Metrics |
|---|---|
| **Users** | Latency by region and percentile, share of repeated searches, no results |
| **Quality** | Fixed test queries every few minutes, automatic nDCG, difference between versions |
| **Freshness** | Time from publication to index, age of pages by tier |
| **Coverage** | Known, fetched, indexed, and reasons for exclusion |
| **Serving** | Share of partial answers, slowest shards, hedging rate |
| **Crawling** | Errors by host, complaints, share of useless fetches |
| **Must be 0** | Removed pages in results, fetches against robots.txt |

**Fixed test queries are the smoke alarm.** If "wikipedia" no longer finds Wikipedia, stop the release before a person notices.

### 22.5 Deployment and experiments

- Code, index, models and rules each have a version and can be reverted separately.
- Hundreds of experiments at once, in independent layers, so that they do not disturb each other.
- New ranking first on copied queries, comparing how many top results change. An unexpected 30% means a mistake.
- Changes with great effect on sites are announced.

### 22.6 Languages and accessibility

Chinese and Japanese have no spaces, German joins words, Arabic is written from right to left, and Hindi is often typed in Latin letters. Each needs its own separation of words. Results must work with screen readers, keyboard and voice, at 200% size, and on slow networks with a light version.

### 22.7 Cost and energy

Tens of thousands of machines run day and night.

- Caches and tiers save the most.
- Compression: 10% less index is 10% fewer machines.
- Batch work at times and places with cheap, clean electricity.
- Do not fetch or index worthless pages. **The cheapest page is the one that is not stored.**
- Measure cost per 1,000 queries, with AI answers separately.

---

## 23. Edge case catalogue

### 23.1 Crawling

| # | Case | Handling |
|---|---|---|
| 1 | Infinite calendar | Limit by pattern and depth |
| 2 | Site returns 200 for missing pages | Recognise typical error text |
| 3 | robots.txt returns 503 for weeks | Pause, later decide by earlier rules |
| 4 | Site moves to a new domain | Redirects: transfer signals gradually |
| 5 | Site asks us to slow down | `429`: reduce at once |
| 6 | Page requires login | Not indexed |
| 7 | 10 million new URLs overnight from one host | Small sample, judge quality, then more |
| 8 | Certificate expired | Fetch carefully, lower trust, warn |
| 9 | Same page, different content by country | Crawl from several regions, where useful |
| 10 | Owner blocks by mistake | Report in the owner's tool |

### 23.2 Indexing

| # | Case | Handling |
|---|---|---|
| 11 | Page with two languages | By section |
| 12 | 5 MB HTML | Only the first part |
| 13 | Text only in images | Text recognition, later |
| 14 | Canonical points to a 404 | Ignore |
| 15 | Page changes at every visit (clock, ads) | Compare only the main content |
| 16 | Old version arrives after a new one | Fetch time decides |
| 17 | Hacked page | Hide or warn, inform the owner |

### 23.3 Queries

| # | Case | Handling |
|---|---|---|
| 18 | Only very frequent words: "to be or not to be" | Use positions, do not delete "stop words" |
| 19 | 500 words pasted | Choose the most important |
| 20 | Exact quote | Positions, no synonyms |
| 21 | No results | Loosen step by step and say so |
| 22 | `-word` or `site:` | Strict filter |
| 23 | Wrong keyboard layout | Recognise and convert |
| 24 | Name shared by several persons | Show different ones, mix no facts |
| 25 | Query that crashes a shard | Limit, one retry, block |
| 26 | Result removed after caching | Filter after the cache |
| 27 | User travels: language, region, place differ | Language of the query first |
| 28 | Dangerous instructions or crisis | Help offers, careful selection |

---

## 24. Testing

| Test | What it proves |
|---|---|
| **Split equals whole** | Sharded search returns the same as one large index |
| **Fixed queries** | Known pages are found, in every version |
| **Judged collection** | Quality rises, and in no language falls |
| **Skipping is safe** | Fast search gives the same top ten as complete search |
| **Crawler against a hostile site** | Traps, loops, slow answers, internal addresses |
| **Politeness** | Never more than the allowed rate, also with many machines |
| **Removal drill** | Time until a page has disappeared everywhere, including caches |
| **Failure under load** | Switch off 5% of machines, one shard, one site |
| **Replay** | Yesterday's queries against the new version |

---

## 25. Trade-offs summary

| Decision | Chosen | Rejected | Cost we accept |
|---|---|---|---|
| Sharding | By document | By word | Every query asks all shards |
| Incomplete answers | Allowed | Wait for all | Rarely, a good page is missing |
| Index updates | New pieces and merging | Change in place | More storage, merging work |
| Processing | Per page, continuously | Daily batch | More computation per page |
| Tiers | Two, plus fresh | One | Rare queries are slower |
| Retrieval | Words and vectors | One of them | Two indexes |
| Ranking | Funnel | One strong model for all | Good pages can be lost early |
| Result cache | Without person | Personal | Less personal |
| Removals | Filter and index | Index only | A check for every result |
| AI answer | Only if supported | Always | Fewer summaries |

---

## 26. Interview questions and answers

### 26.1 Using 45 minutes well

| Minutes | Focus |
|---|---|
| 0-5 | Requirements. Ask: whole web or one site? freshness? languages? AI answers? |
| 5-9 | Estimates, ending with "300 machines per query" |
| 9-14 | Diagram: crawl, index, serve |
| 14-21 | Crawler: frontier and politeness |
| 21-34 | Index, serving, slowest machine, ranking |
| 34-40 | Freshness, duplicates, conflicts |
| 40-45 | Failures, trade-offs |

### 26.2 Crawling

**Q1. How do you decide what to crawl next?**
By importance and expected change, but limited by host. Each host has its own queue, and a schedule says when it may be visited again. So important pages come first, and no site is overloaded.

**Q2. How do you stay polite with a thousand crawler machines?**
Each host belongs to exactly one machine, chosen by hash. That machine knows all requests to it. The rate falls with errors or slow answers, and robots.txt is respected.

**Q3. How do you know whether you have seen a URL?**
I normalise it, hash it and look it up in the page store. In front is a Bloom filter in memory. It can wrongly say "seen", so a few pages are missed for a while, which is acceptable.

**Q4. How do you handle infinite sites?**
With a budget per host, limits for depth, and detection of repeated patterns. I also learn which URL parameters do not change the content.

**Q5. How often do you visit a page again?**
I learn from previous visits. If it changed, I return sooner, otherwise later, weighted by importance. Conditional requests make unchanged pages cheap.

### 26.3 Index

**Q6. What is an inverted index?**
For each word, a sorted list of documents that contain it, with frequency and positions. A query intersects these lists instead of reading documents. Sorted lists compress well and allow skipping.

**Q7. Why shard by document and not by word?**
With word shards, long lists would travel over the network, and frequent words would overload single machines. By document, each shard works alone, and losing one costs only a fraction of results. The price is asking every shard.

**Q8. How do you update the index without interrupting service?**
Pieces are immutable. Changes go into new small pieces, old versions are marked as deleted, and pieces are merged in the background. Servers load a new piece and then switch.

**Q9. How do you find near duplicates among billions of pages?**
With a fingerprint such as SimHash, where similar texts differ in few bits. To avoid comparing all pairs, I split the fingerprint into four parts. With at most three different bits, one part must be equal and serves as a key.

**Q10. Why tiers?**
A small share of pages answers most queries. I keep it in memory and ask the rest only if needed. Without tiers, every rare page would cost as much as an important one.

### 26.4 Serving

**Q11. A query asks 300 machines, each slow in 1% of cases. What happens?**
About 95% of queries would meet at least one slow machine. I send a second request to another copy if an answer is late, continue without the last shard, and give every shard a deadline.

**Q12. Doesn't hedging double the load?**
No. It starts only after the time in which 95% have answered, so it adds about 5%. Under overload I switch it off.

**Q13. How do you avoid reading the complete list for "the"?**
I begin with the rarest word. Blocks store the highest possible score, and those that cannot reach the current top ten are skipped. Very frequent words are then hardly read.

**Q14. What do you cache?**
Complete results for frequent queries, decoded lists and snippets. Around 15% of queries are new each day, so the result cache has a natural limit. The key contains language and region, not the person.

**Q15. Would you return an incomplete answer?**
Yes. Missing one shard of 300 hardly changes the top ten, while waiting would delay everyone. I count these cases, and alert when they increase.

### 26.5 Ranking

**Q16. How does ranking work?**
As a funnel. Each shard gives its best hundred with a simple score. A light model reduces to a few hundred, and a heavy language model sorts the last ones. Finally I arrange the page for variety.

**Q17. Why BM25 when there are language models?**
It is extremely cheap, finds exact terms such as error codes, and reduces billions to thousands. Models then work on the remainder. Both complement each other.

**Q18. How do you combine word and vector results?**
Their scores are not comparable, so I use positions: reciprocal rank fusion. Later, a trained model uses both as features.

**Q19. What goes wrong when you learn from clicks?**
The first place receives clicks because it is first. I correct for position, vary the order slightly, and add human judgements. Clicks can also be faked.

**Q20. Is PageRank still important?**
The idea remains: links are recommendations. But it is one signal among many, and is manipulated. I would calculate it in batches and combine it with quality and relevance.

### 26.6 Conflicts

**Q21. Five URLs have the same content. Which do you show?**
I group them and choose one by redirects, canonical tags, links, sitemap and HTTPS. The tag is a hint, since it is often wrong. Signals of all are added to the chosen one, and I change it only with a clear reason.

**Q22. An older copy arrives after a newer one.**
The write succeeds only if its fetch time is newer. Deleted pages keep a record with a time, so an old copy cannot revive them.

**Q23. A page is blocked in robots.txt and has `noindex`. Is it gone?**
Not necessarily. We may not fetch it, so we never see `noindex`. The address may still appear because of links. The owner must allow fetching, so that the instruction can be read.

**Q24. Sources disagree on a fact. What do you show?**
I count independent sources, weighted by reliability and date. If there is no clear result, I show both with sources, or only normal results. A wrong fact in large letters is worse than none.

**Q25. A removed page reappears after an index update. How do you prevent that?**
The removal list is a separate filter after ranking and after the cache. It does not depend on the index. The builder uses it too, so there are two levels.

### 26.7 Freshness and reliability

**Q26. How is news found within a minute?**
Through feeds and notifications from sites, frequent visits, and a small index in memory that the mixer asks along with the main one. Since new pages have no history, the reputation of the site counts.

**Q27. There is an earthquake, and queries rise 500-fold. What breaks?**
Little, because most are identical and come from the cache. Important are a very short cache time, renewal by a single request, and reliable sources first.

**Q28. What is a query of death?**
One that crashes a server by an error. With automatic retries, it crashes one copy after another. I allow one retry, set limits for time and memory, and block queries after repeated crashes.

**Q29. A whole data centre fails.**
Users go to the next one. Each has a complete first tier and shares no writable data. I need enough reserve, and under pressure I reduce quality, not availability.

### 26.8 Cross-cutting and judgement

**Q30. How do you protect the crawler?**
It executes foreign content, so rendering runs in a sandbox. Addresses are checked after DNS and after each redirect, so that nobody can lead it into our own network. Size and time are limited.

**Q31. How do you add AI answers responsibly?**
Only from retrieved passages, with every statement checked and linked, and only for suitable queries. Ordinary results appear first and do not wait. Text in pages is treated as data, as it may contain hidden instructions.

**Q32. How do you know that a change is better?**
First, judged queries and comparison with the old version, then interleaving or an A/B test. I look separately at rare queries and small languages. One number alone is misleading.

**Q33. Which metrics do you show first?**
Latency at p99, partial answers, fixed test queries, and freshness. Removed pages in results must be zero.

**Q34. How would you build this for the search of a shop or a company?**
With Elasticsearch or OpenSearch, or PostgreSQL for a small one. No crawler, but events from the database. The important topics are then access rights for each document, synonyms and measuring quality. Most of this design is not needed.

**Q35. What is the weakest part of your design?**
Judging quality and truth. Everything else is engineering with known answers. Spammers adapt, and machines can now produce endless plausible texts. I would invest most in reputation, human evaluation, and diversity of sources.

### 26.9 Common mistakes

- Starting with Elasticsearch and stopping there.
- Forgetting politeness.
- Sharding by word without naming the consequences.
- Ignoring the slowest machine.
- One expensive model for all candidates.
- Different word weights in each shard.
- Believing canonical tags blindly.
- Removing pages only from the index.
- Describing AI answers as a replacement for the index.

### 26.10 One-minute summary to close with

> "I separate building from answering. Crawlers take the most important pages first, but each host has one machine that limits the rate. Pages are cleaned, duplicates are grouped, and immutable pieces of an inverted index are built, split by document, with an important tier in memory and a small one for fresh pages. A query goes to all shards in parallel with a deadline. Late answers are requested a second time, and the last one is not awaited. Ranking is a funnel from simple word scores to a language model for the last hundred. For conflicts, the newest fetch wins, hints are weighed, prohibitions are binding, and removals are filtered at the very end. Under overload the answer becomes slightly worse, but it always comes."

---

## 27. Sources

- Over 5 trillion searches a year, and over 2.5 billion monthly users of AI Overviews: [SQ Magazine, with Google's statements](https://sqmagazine.co.uk/google-usage-statistics/)
- Index size: [Google, How Search organises information](https://www.google.co.uk/intl/en_uk/search/howsearchworks/how-search-works/organizing-information)
- 15% new queries a day: [Google, How Search works](https://google.co.in/search/howsearchworks/how-search-works)
- 2 MB limit and median HTML size of 33 KB (HTTP Archive): [SEO Kreativ](https://www.seo-kreativ.de/en/blog/googlebot-2mb-crawl-limit-changes/)
- robots.txt, RFC 9309 and caching for up to 24 hours: [AIOCopilot, from Google's documentation](https://www.aiocopilot.com/blog/technical-seo-audit-checklist-2026)
- Incremental indexing and document age: [Peng and Dabek, Percolator, OSDI 2010](https://www.cs.princeton.edu/courses/archive/fall10/cos597B/papers/percolator-osdi10.pdf)
- Slow servers and hedged requests: [Dean and Barroso, The Tail at Scale](https://cacm.acm.org/?p=49369), and the [summary by Adrian Colyer](https://blog.acolyer.org/2015/01/15/the-tail-at-scale/)

All other numbers, thresholds and technology choices are assumptions made for this design.
