# Collaborative Editor (Google Docs style): System Design (HLD)

A complete high-level design for a real-time document editor, with deep dives on **conflict resolution**, the **sudden rush onto one document** (its "Tatkal moment") and **double application and double ownership** (its "dual booking").

> **What this is.** An interview-ready reference design. It is *not* a description of Google's or Figma's internal architecture. Facts marked **(reported)** come from the public sources in section 25. Everything else is a design assumption that you should state aloud in an interview.

> **How Tatkal and dual booking map here.** Those are railway terms, but the same engineering problems appear in an editor:
>
> | Railway problem | Editor equivalent | Section |
> |---|---|---|
> | Tatkal opens at 10:00 and everyone rushes one train | A link is shared and thousands open one document in the same minute | [12](#12-deep-dive-the-tatkal-moment-a-rush-onto-one-document) |
> | Two people want the last berth | Two people claim the same slot in a sign-up table | [13](#13-deep-dive-dual-booking-in-an-editor) |
> | One berth sold by two systems | Two servers both believe they own a document | [13](#13-deep-dive-dual-booking-in-an-editor) |
> | A retry creates a second ticket | A retry inserts the same text twice | [13](#13-deep-dive-dual-booking-in-an-editor) |
> | Booking conflict | Two people edit the same sentence at once | [9](#9-deep-dive-conflict-resolution), [10](#10-conflict-catalogue) |

## Contents

1. [The problem in one minute](#1-the-problem-in-one-minute)
2. [Vocabulary](#2-vocabulary)
3. [Requirements](#3-requirements)
4. [Capacity estimation](#4-capacity-estimation)
5. [The seven decisions that shape the design](#5-the-seven-decisions-that-shape-the-design)
6. [High-level architecture](#6-high-level-architecture)
7. [Data model and storage](#7-data-model-and-storage)
8. [API and real-time protocol](#8-api-and-real-time-protocol)
9. [Deep dive: conflict resolution](#9-deep-dive-conflict-resolution)
10. [Conflict catalogue](#10-conflict-catalogue)
11. [Deep dive: the client, offline and undo](#11-deep-dive-the-client-offline-and-undo)
12. [Deep dive: the Tatkal moment, a rush onto one document](#12-deep-dive-the-tatkal-moment-a-rush-onto-one-document)
13. [Deep dive: dual booking in an editor](#13-deep-dive-dual-booking-in-an-editor)
14. [Deep dive: durability, snapshots and version history](#14-deep-dive-durability-snapshots-and-version-history)
15. [Presence, comments and suggestions](#15-presence-comments-and-suggestions)
16. [Sharing and permissions](#16-sharing-and-permissions)
17. [Search, export and other asynchronous work](#17-search-export-and-other-asynchronous-work)
18. [Scalability and multi-region](#18-scalability-and-multi-region)
19. [Fault tolerance and graceful degradation](#19-fault-tolerance-and-graceful-degradation)
20. [Cross-cutting concerns](#20-cross-cutting-concerns)
21. [Edge case catalogue](#21-edge-case-catalogue)
22. [Testing](#22-testing)
23. [Trade-offs summary](#23-trade-offs-summary)
24. [Interview questions and answers](#24-interview-questions-and-answers)
25. [Sources](#25-sources)

---

## 1. The problem in one minute

Several people type in the same document at once. Everyone must see their own keystrokes instantly, everyone else's soon after, and **all of them must end with exactly the same text**.

| Challenge | Why it is hard |
|---|---|
| **No waiting** | A keystroke must appear in ~16 ms, but a server round trip takes 20-200 ms. Clients must apply edits *before* the server agrees. |
| **So copies always diverge** | Every screen is briefly different. The system must bring them back together without losing work. |
| **Positions move** | "Insert at 5" means a different place once someone has typed at position 2. |
| **Stateful servers** | Live documents sit in memory on particular machines. You cannot send a request to just any server. |
| **Trust** | Losing someone's paragraph is unforgivable. "Saved" must mean saved. |

The core idea fits in one sentence:

> **Each document has one sequencer that puts all edits in a single order. Clients edit optimistically and transform their edits to fit that order.**

---

## 2. Vocabulary

| Term | Meaning |
|---|---|
| **Operation (op)** | A small change: keep 5 characters, insert "hi", delete 2 |
| **Revision** | A document's position in its ordered edit log: 1, 2, 3... |
| **Convergence** | Everyone who has seen the same edits has the same document |
| **Intention preservation** | A merged edit still does what its author meant |
| **OT** | Operational Transformation: adjust an op's positions to account for concurrent ops |
| **CRDT** | Conflict-free Replicated Data Type: give every character a permanent ID, so merging needs no central order |
| **Sequencer / session server** | The one server that currently orders a document's edits |
| **Snapshot** | The full document at one revision, so we need not replay from the start |
| **Presence** | Who is here, their cursors and selections |

---

## 3. Requirements

### 3.1 Functional

- Create, open and edit rich text: formatting, lists, tables, images
- Many people editing at once, with live cursors
- Comments and suggested edits
- Offline editing with automatic merge
- Version history, naming and restore
- Sharing: owner, editor, commenter, viewer, and links
- Search, export to PDF and DOCX

**Out of scope** (say so): spreadsheet formulas, video calls, page layout engine.

### 3.2 Non-functional

| Quality | Target |
|---|---|
| **Convergence** | Always. A hard invariant, not an SLO. |
| **Own keystroke on screen** | Under 16 ms, never waiting for the network |
| **Others see it, p95** | 200 ms in one region, 400 ms across continents |
| **Document open, p95** | 1 s for a typical document |
| **Durability** | An acknowledged edit survives the loss of a server or a zone (RPO 0) |
| **Availability** | 99.95% for editing (~22 minutes a month). If the server is down, users keep typing locally. |
| **Recovery** | Document moves to a new server in under 10 s |
| **Editors per document** | 100 live editors; far more read-only viewers |
| **Document size** | ~1 million characters |

Google Docs reports similar limits: up to 100 people working on a file at the same time and 1.02 million characters **(reported)**.

### 3.3 CAP, stated carefully

The *ordered log* is strongly consistent: during a partition, only one side may extend it. The *client* stays available, because it keeps accepting edits locally and merges later. **CP on the server, AP for the user.**

---

## 4. Capacity estimation

| Metric | Assumption or calculation | Result |
|---|---|---|
| Daily active users | Assumption | 100 million |
| Peak open sessions | 10% of daily users | **10 million WebSockets** |
| Open documents | 10M / 2.5 people each | **4 million** |
| People typing right now | 20% of sessions | 2 million |
| Edits | One batch per second each | **2 million/s** |
| Broadcasts | Each edit to 1.5 other people | 3 million/s |
| Edit log volume | 2M/s x 100 bytes | 200 MB/s at peak |
| Log per day | Average 25% of peak | ~4.3 TB, or ~13 TB with three copies |
| Memory for live documents | 4M x ~200 KB | ~800 GB across the fleet |

**Servers**

- Gateways: 10M / 100,000 connections each = 100; provision **200**
- Session servers: 4M documents / 10,000 each = **400**. Each holds ~2 GB of documents and orders ~5,000 edits/s, which is comfortable.

**What this tells us**

- Total load is large, but it **splits perfectly by document**.
- One document is small. A hundred people typing is only ~100 edits/s. **A single sequencer per document is easily fast enough.**
- The real difficulties are correctness, stateful connections and the rare document that everyone opens at once.

> **Say this in the interview:** *"No document needs more than one machine to order its edits. So I choose one sequencer per document, and spend my time on merging, failover and hot documents."*

---

## 5. The seven decisions that shape the design

| # | Decision | Why |
|---|---|---|
| 1 | **One sequencer per document.** | A single order makes merging much simpler and gives a clean history. |
| 2 | **OT with a central server.** | Compact data and simple positions. We need a server anyway for permissions and storage. |
| 3 | **Clients apply edits immediately.** | Typing can never wait for a network. |
| 4 | **Acknowledge only after a durable write.** | "Saved" must be true. |
| 5 | **Every edit has a unique ID.** | Makes retries safe. |
| 6 | **Separate edits from presence.** | Edits must never be lost. Cursor positions may be dropped freely. |
| 7 | **Separate editors from the audience.** | 100 editors need a sequencer; 50,000 viewers need a broadcast system. |

---

## 6. High-level architecture

```mermaid
flowchart TB
    C["Browser and mobile clients<br/>local copy, pending edits"] --> LB["CDN, WAF, load balancer"]
    LB --> API["REST API"]
    LB --> GW["WebSocket gateways"]

    subgraph RT["Real-time plane"]
        GW --> DIR["Document directory<br/>doc to owner, epoch"]
        GW --> SS["Session servers<br/>one sequencer per document"]
        GW --> PR["Presence"]
        SS --> BC["Audience broadcast<br/>for large viewer counts"]
    end

    subgraph CTRL["Request plane"]
        API --> META["Document metadata"]
        API --> ACL["Permissions"]
        API --> CMT["Comments"]
        API --> AST["Images and files"]
        API --> VER["Version history"]
    end

    SS --> LOG[("Edit log<br/>replicated, append only")]
    SS --> ACL
    LOG --> SNAP["Snapshot builder"]
    SNAP --> OBJ[("Object storage<br/>snapshots")]
    LOG -->|"change stream"| K[["Kafka"]]
    K --> SE["Search indexer"]
    K --> NT["Notifications"]
    K --> EX["Export and previews"]
    K --> AU["Audit"]
```

| Component | Job | State |
|---|---|---|
| **Gateway** | Holds connections, authenticates, routes to the right session server | Connections only |
| **Directory** | Says which server owns a document, and at which epoch | Small and strongly consistent |
| **Session server** | Orders, transforms, saves and broadcasts edits | Live documents in memory |
| **Edit log** | The source of truth | Durable |
| **Snapshot builder** | Turns long logs into fast-loading copies | None |
| **Presence** | Cursors and "who is here" | Temporary, in memory |
| **Broadcast tier** | Sends updates to large audiences | None |

**Why split gateways from session servers?** Gateways hold connections and rarely change. Session servers hold logic and are deployed often. When a document moves to another session server, the user's connection stays open.

---

## 7. Data model and storage

```mermaid
erDiagram
    DOCUMENT ||--o{ DOC_OP : "changed by"
    DOCUMENT ||--o{ SNAPSHOT : "saved as"
    DOCUMENT ||--|| DOC_OWNER : "sequenced by"
    DOCUMENT ||--o{ ACL_ENTRY : "shared through"
    DOCUMENT ||--o{ COMMENT_THREAD : has
    COMMENT_THREAD ||--|{ COMMENT : contains
    DOCUMENT ||--o{ NAMED_VERSION : marks

    DOCUMENT {
        string doc_id PK
        string title
        string home_region
        string state "ACTIVE, TRASHED, DELETED"
    }
    DOC_OP {
        string doc_id PK
        bigint revision PK
        string client_id UK
        bigint client_seq UK
        string user_id
        json op
        datetime committed_at
    }
    DOC_OWNER {
        string doc_id PK
        string server_id
        bigint epoch "fencing token"
    }
    SNAPSHOT {
        string doc_id PK
        bigint revision PK
        string storage_key
        string checksum
    }
    ACL_ENTRY {
        string doc_id PK
        string principal PK
        string role
    }
    COMMENT_THREAD {
        string thread_id PK
        string doc_id FK
        string anchor "tracked range"
        string state "OPEN, RESOLVED"
    }
```

| Data | Store | Partition key | Reason |
|---|---|---|---|
| Edit log | Replicated log or distributed KV | `doc_id` | Ordered appends, range reads |
| Snapshots, images | Object storage | `doc_id` | Cheap and very durable |
| Metadata, permissions, comments | Distributed SQL | `doc_id` | Transactions |
| "My documents" list | Projection from events | `user_id` | Avoids querying every shard |
| Directory | Consensus store such as etcd | `doc_id` range | Strong consistency |
| Presence | In memory | `doc_id` | Temporary by nature |

### 7.1 The append contract

Everything rests on one operation:

> `append(doc, expected_revision, epoch, client_id, client_seq, op)` succeeds **only if** the caller is the current owner, the revision is the next one, and this edit was not saved before.

At moderate scale, a SQL table provides it directly:

```sql
CREATE TABLE doc_owner (
  doc_id    text   PRIMARY KEY,
  server_id text   NOT NULL,
  epoch     bigint NOT NULL
);

CREATE TABLE doc_op (
  doc_id     text   NOT NULL,
  revision   bigint NOT NULL,
  client_id  text   NOT NULL,
  client_seq bigint NOT NULL,
  op         jsonb  NOT NULL,
  PRIMARY KEY (doc_id, revision),              -- one edit per revision: one history
  UNIQUE (doc_id, client_id, client_seq)       -- a retry cannot be saved twice
);

-- In one transaction:
SELECT 1 FROM doc_owner WHERE doc_id = :doc AND epoch = :my_epoch FOR SHARE;
-- No row returned: I am no longer the owner. Stop.
INSERT INTO doc_op VALUES (:doc, :next_revision, :client_id, :client_seq, :op);
```

At 2 million edits/s, one row per edit is too costly. Group documents into ~4,096 **log partitions**, each owned by one session server. The server commits a batch from many documents every ~10 ms, giving ~400,000 appends/s instead of 2 million. The contract stays the same, with the epoch checked per partition.

---

## 8. API and real-time protocol

### 8.1 REST

| API | Purpose |
|---|---|
| `POST /v1/docs` | Create |
| `GET /v1/docs/{id}` | Metadata, latest snapshot link, WebSocket ticket |
| `POST /v1/docs/{id}/shares` | Change permissions |
| `GET /v1/docs/{id}/versions` | History |
| `POST /v1/docs/{id}/restore` | Restore, implemented as a new edit |
| `POST /v1/docs/{id}/comments` | Comment |
| `POST /v1/docs/{id}/exports` | Start an export job |

### 8.2 WebSocket messages

| Direction | Message | Important fields |
|---|---|---|
| Client to server | `hello` | ticket, last revision, client ID |
| Client to server | `submit` | `baseRevision`, `clientSeq`, `op` |
| Server to client | `ack` | `clientSeq`, `revision` |
| Server to client | `remote` | `revision`, `op`, author |
| Server to client | `resync` | "You are too far behind, load this snapshot" |
| Both | `presence` | cursor, selection; may be dropped |
| Server to client | `reject` | reason, such as permission lost |

### 8.3 Opening a document

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant A as REST API
    participant O as Object storage / CDN
    participant G as Gateway
    participant S as Session server

    U->>A: Open document
    A->>A: Check permission
    A-->>U: Snapshot link (revision 9000), short-lived ticket
    U->>O: Download snapshot
    Note over U: Text is visible and readable
    U->>G: WebSocket hello, I have revision 9000
    G->>S: Join, routed by the directory
    S-->>U: Edits 9001 to 9042, then live updates
    Note over U: Fully live
```

The slow part, the snapshot, comes from object storage or the CDN. The session server sends only the short tail.

---

## 9. Deep dive: conflict resolution

This is the heart of the interview. Start with the problem, not the algorithm.

### 9.1 Why naive approaches fail

The text is `cat`. At the same moment:

- **Asha** inserts `s` at position 3, aiming for `cats`
- **Ben** inserts `the ` at position 0, aiming for `the cat`

If Asha's edit is applied literally after Ben's, the result is `thes cat`. Her position 3 now points somewhere else.

| Approach | Problem |
|---|---|
| **Last write wins on the document** | One person's work vanishes |
| **Lock the document or paragraph** | Not collaborative; a closed laptop holds the lock |
| **Diff and merge like Git** | Needs a person to settle conflicts, many times a second |
| **OT or CRDT** | Merges automatically. **Choose one of these.** |

### 9.2 Operational Transformation

Shift the later edit to account for the earlier one. Ben's was ordered first and added 4 characters, so Asha's position becomes 3 + 4 = 7:

```mermaid
flowchart TB
    S0["cat"] -->|"Ben: insert 'the ' at 0"| S1["the cat"]
    S0 -->|"Asha: insert 's' at 3"| S2["cats"]
    S1 -->|"Asha, transformed: insert 's' at 7"| S3["the cats"]
    S2 -->|"Ben, unchanged: insert 'the ' at 0"| S3
```

Both paths reach the same text. This property is called **TP1**, and it is all we need *because a central server fixes the order*. Without a server you also need a stronger property, TP2, which has defeated many published algorithms. **This is the main reason to keep a sequencer.**

### 9.3 A working implementation

An op is a list of steps: a positive number keeps characters, a negative number deletes, and a string inserts.

```python
def apply(text, op):
    out, i = [], 0
    for step in op:
        if isinstance(step, str):
            out.append(step)                 # insert
        elif step > 0:
            out.append(text[i:i + step])     # keep
            i += step
        else:
            i += -step                       # delete
    return "".join(out) + text[i:]           # the rest is kept


def _consume(steps, n):
    """Remove n characters' worth from the keep/delete step on top."""
    step = steps.pop()
    rest = abs(step) - n
    if rest:
        steps.append(rest if step > 0 else -rest)


def transform(a, b, a_first):
    """Rewrite a so it can be applied after b. a_first settles inserts at one spot."""
    A, B, out = list(reversed(a)), list(reversed(b)), []
    while A or B:
        x = A[-1] if A else None
        y = B[-1] if B else None
        if isinstance(x, str) and (a_first or not isinstance(y, str)):
            out.append(A.pop())              # my insert stays
        elif isinstance(y, str):
            out.append(len(B.pop()))         # skip over their insert
        elif x is None:
            break
        elif y is None:
            out.append(A.pop())
        else:
            n = min(abs(x), abs(y))
            if y > 0:                        # they kept this text
                out.append(n if x > 0 else -n)
            # otherwise they deleted it, so there is nothing left for me to do
            _consume(A, n)
            _consume(B, n)
    return out
```

Two rules hide in there:

- **Two people delete the same word:** it is deleted once.
- **Two people insert at the same spot:** both are kept, and the edit ordered first goes first.

### 9.4 The server

```python
class Sequencer:
    def __init__(self, text=""):
        self.text, self.log, self.seen = text, [], {}

    def submit(self, client_id, seq, base_revision, op):
        if (client_id, seq) in self.seen:            # retry: return the earlier answer
            return self.seen[(client_id, seq)], None
        for committed in self.log[base_revision:]:   # everything the client had not seen
            op = transform(op, committed, a_first=False)
        self.text = apply(self.text, op)
        self.log.append(op)                          # real system: durable append first
        self.seen[(client_id, seq)] = len(self.log)
        return len(self.log), op                     # new revision, op to broadcast
```

### 9.5 The client

The client tracks three things: the last server revision, **one edit in flight**, and a queue of pending edits.

```python
class Client:
    def __init__(self, client_id, text="", revision=0):
        self.id, self.text, self.revision = client_id, text, revision
        self.in_flight, self.pending, self.seq = None, [], 0

    def edit(self, op):
        self.text = apply(self.text, op)             # show it immediately
        self.pending.append(op)

    def next_message(self):
        if self.in_flight is None and self.pending:
            self.in_flight, self.seq = self.pending.pop(0), self.seq + 1
        if self.in_flight is None:
            return None
        return self.id, self.seq, self.revision, self.in_flight

    def on_ack(self):
        self.revision += 1
        self.in_flight = None

    def on_remote(self, op):
        self.revision += 1
        waiting = ([self.in_flight] if self.in_flight is not None else []) + self.pending
        updated = []
        for mine in waiting:                         # both sides move past each other
            updated.append(transform(mine, op, a_first=False))
            op = transform(op, mine, a_first=True)
        if self.in_flight is not None:
            self.in_flight, updated = updated[0], updated[1:]
        self.pending = updated
        self.text = apply(self.text, op)
```

**A message, once sent, must be resent unchanged.** After a disconnect the client resends the *original* `(seq, base_revision, op)`, or first catches up and sends the transformed one. Both are correct, because the server deduplicates by ID.

**Why only one edit in flight?** The server then always knows exactly what the client had seen. While waiting, new keystrokes are combined into the next batch, so a slow connection sends *fewer, larger* messages automatically.

### 9.6 The full exchange

```mermaid
sequenceDiagram
    autonumber
    participant A as Asha
    participant S as Sequencer
    participant L as Edit log
    participant B as Ben

    Note over A,B: Both have "cat" at revision 10
    A->>A: Type s, show "cats"
    B->>B: Type the, show "the cat"
    B->>S: submit base 10, insert "the " at 0
    A->>S: submit base 10, insert "s" at 3
    S->>L: append revision 11 (Ben)
    S-->>B: ack 11
    S-->>A: remote 11
    A->>A: Transform, show "the cats"
    S->>S: Transform Asha's edit past 11: position 7
    S->>L: append revision 12 (Asha)
    S-->>A: ack 12
    S-->>B: remote 12
    Note over A,B: Both show "the cats" at revision 12
```

### 9.7 OT or CRDT?

| | OT with a server | CRDT (Yjs, Automerge) |
|---|---|---|
| Needs a central order | Yes | No |
| Position | Plain number | Permanent ID per character |
| Memory | Low | Higher: IDs and deleted-character markers |
| Peer to peer, end-to-end encryption | Poor fit | Good fit |
| Long offline branches | Slow to merge | Better |
| Main difficulty | Transform rules for each op type | Metadata growth, some odd interleaving |

**Choice: OT**, because we already need a server for permissions, storage and history. **A CRDT is an equally defensible answer** if the product is offline-first, peer-to-peer or end-to-end encrypted.

Two points that show depth:

- **The field is converging.** Eg-walker, published at EuroSys 2025, stores plain positions like OT, but merges long branches quickly like a CRDT **(reported)**. It is a strong candidate for the offline path.
- **Not every editor needs either.** Figma's engineers described a server that decides order, with last-writer-wins on each property of each object **(reported)**. That suits shapes on a canvas. It does not suit text, where two edits to one paragraph should both survive.

### 9.8 Rich text and structure

| Content | Merge rule |
|---|---|
| **Characters** | OT, as above |
| **Bold, colour, font** | Different attributes merge; for the same attribute, the later in server order wins |
| **Paragraph type** (heading, list) | Last writer wins on the paragraph marker |
| **Images, embeds** | One "character" with properties; last writer wins on each property |
| **Tables** | Rows, columns and cells have stable IDs. Edits target the ID, not "row 3" |
| **Moving a block** | A real *move* op. Delete-plus-insert would duplicate a block that two people move |
| **Blocks nested in blocks** | The server rejects a move that would create a cycle |

---

## 10. Conflict catalogue

| Conflict | Result | Why |
|---|---|---|
| Two people type in different paragraphs | Both kept | No real conflict |
| Two people type at the same spot | Both kept, in server order | Losing text is worse than awkward order |
| One deletes a paragraph while another types in it | The paragraph goes, the new typing remains | Never discard fresh work silently |
| Both delete the same word | Deleted once | Not an error |
| Overlapping deletions | The union is deleted | Both intentions respected |
| One replaces a word, another fixes a typo in it | May look odd, for example both versions side by side | The machine cannot know the meaning; users see and fix it |
| Same text, two colours | Later one wins | A single value |
| Bold by one, italic by another | Bold and italic | Independent |
| One moves a paragraph, another edits it | The edit follows the paragraph | Edits target the block ID |
| Two people move one block to two places | Later one wins, a single copy | A move op, not delete plus insert |
| Row deleted while a cell in it is edited | Row goes; the cell edit stays in history | Structure wins |
| Edit arrives after access was removed | Rejected; the user may keep a copy | Permission wins |
| Restore an old version while others type | Restore is a normal edit; their typing is merged | History never rewinds |
| Two people accept the same suggestion | Applied once | Guarded state change |
| A long offline branch meets a rewritten document | Merged or saved as a copy, see 11.2 | Technically mergeable is not the same as sensible |

> **The most important sentence about conflicts:** OT and CRDTs guarantee that everyone sees **the same** document. They do not guarantee that it is **sensible**, and they **cannot enforce business rules** such as "only one name per slot". Section 13 deals with that.

---

## 11. Deep dive: the client, offline and undo

### 11.1 Client states

```mermaid
stateDiagram-v2
    [*] --> Loading
    Loading --> Synced: Snapshot and tail applied
    Synced --> Sending: User types
    Sending --> Synced: Ack, nothing pending
    Sending --> Sending: Ack, more pending
    Synced --> Offline: Connection lost
    Sending --> Offline: Connection lost
    Offline --> CatchingUp: Reconnected
    CatchingUp --> Sending: Edits transformed and resent
    CatchingUp --> Loading: Too far behind, resync
    Sending --> ReadOnly: Permission lost
    Synced --> ReadOnly: Permission lost
```

The status shown to the user must be honest: **"Saving"**, **"Saved"** (acknowledged) or **"Offline, saved on this device"**.

### 11.2 Offline editing

1. Store every edit in IndexedDB *before* showing it as safe locally.
2. On reconnect, send the last known revision.
3. Receive the missed edits, transform local ones past them, and send.

| Time offline | Handling |
|---|---|
| Seconds to minutes | Normal path; nobody notices |
| Hours | Same path, run in a background worker, with a summary of what changed |
| Days, with heavy changes on both sides | Offer a comparison: merge, or keep mine as a copy |

Transform cost grows with (my edits) x (missed edits): 5,000 local and 20,000 remote is 100 million steps. Combine edits first, or use an Eg-walker style merge for this path.

### 11.3 Undo

**Undo must reverse *my* last change, not the last change in the document.** Otherwise pressing Ctrl+Z deletes a colleague's sentence.

- Each client keeps the *inverse* of its own edits.
- Those inverses are transformed as other people's edits arrive.
- Undo sends the inverse as an ordinary new edit. Nothing is removed from history.

---

## 12. Deep dive: the Tatkal moment, a rush onto one document

At 10:00 a company posts a link to its all-hands notes. **50,000 people open the same document within a minute.** Like Tatkal, the overall system is fine, but one item is overwhelmed.

### 12.1 What breaks

| Naive result | Numbers |
|---|---|
| Everyone loads from the session server | 50,000 x 500 KB = 25 GB from one machine |
| Every edit goes to everyone | 20 edits/s x 50,000 = 1 million messages/s |
| Every cursor goes to everyone | 50,000 cursors x 50,000 people: impossible |
| Server fails, all reconnect | 50,000 joins in the same second, and it fails again |

### 12.2 Separate the stage from the audience

```mermaid
flowchart TB
    subgraph STAGE["Stage: up to 100 editors"]
        E["Editors"] <--> SQ["Sequencer"]
    end
    subgraph AUD["Audience: 50,000 viewers"]
        V1["Viewers"]
        V2["Viewers"]
        V3["Viewers"]
    end
    SQ --> LOG[("Edit log")]
    SQ -->|"one combined update<br/>every 0.5-1 s"| R["Relay root"]
    R --> G1["Gateway 1"] & G2["Gateway 2"] & G3["Gateway 3"]
    G1 --> V1
    G2 --> V2
    G3 --> V3
    LOG --> SNAP["Snapshot"] --> CDN["Object storage / CDN"]
    CDN -->|"initial load"| V1 & V2 & V3
```

| Technique | Effect |
|---|---|
| **Snapshot from the CDN** | The session server never sends a full document |
| **Relay tree** | The sequencer sends one copy; ~50 gateways each serve ~1,000 people |
| **Combine updates for viewers** | One message per second, not 20. The audience does not notice. |
| **No individual cursors** | Show "50,000 viewing" instead; editors still see each other |
| **Hot document isolation** | Move it to a dedicated session server, as with a hot train |

### 12.3 Admission: who gets an editing place?

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant G as Gateway
    participant S as Sequencer

    U->>G: Open document, has edit permission
    G->>S: Request an editing place
    alt Fewer than 100 editors
        S-->>U: Live editing
    else Full
        S-->>U: Live viewing, comments allowed
        Note over U,S: Place in a first come, first served queue
        S-->>U: A place is free. Start editing?
    end
    Note over S: Idle editors give up their place after ~10 min
```

- **Owner and named editors have reserved places**, so link visitors cannot lock out the author.
- Editing starts only when someone types. Most people with edit permission only read, so everyone joins as a viewer and is **promoted on the first keystroke**. This one change removes most of the pressure.
- **Permission is not capacity.** Tell the user "The document is busy", not "Access denied".

### 12.4 Reconnection storm

When a session server restarts, clients reconnect after a random delay of 0-10 s that doubles on failure. Viewers reconnect to relays, not to the sequencer. **Users keep typing meanwhile**, because edits are held locally. A failure that would be an outage elsewhere is a brief "Saving..." here.

### 12.5 The document that literally is a Tatkal counter

Someone shares a sign-up table with 30 training places, and 500 people open it at 10:00. Everyone types their name in the first empty row. The rush is solved above. The *double booking* is not, and it is the subject of the next section.

---

## 13. Deep dive: dual booking in an editor

"Dual booking" appears in **six forms**. Name them separately.

| # | Form | Example | Defence |
|---|---|---|---|
| 1 | **Two people, one slot** | Two names in row 7 of a sign-up table | A guarded claim, not text merging |
| 2 | **One edit, applied twice** | Reconnect resends a paste, and it appears twice | Unique edit ID |
| 3 | **Two servers own one document** | A frozen server wakes up after failover | Epoch fencing plus unique revision |
| 4 | **One user, many tabs** | Two tabs share one offline store and send the same edits | One client ID per tab, one tab owns the store |
| 5 | **One action, two people** | Both accept a suggestion | Guarded state change |
| 6 | **Same content, two authors** | Two people paste the same agenda | Not a system error: both kept, users decide |

### 13.1 Form 1: why merging cannot solve it

Asha and Ben both type into the empty row 7. OT works perfectly and produces `AshaBen`. Everyone sees the same thing, and it is wrong. **Convergence is not correctness.** "One name per slot" is a business rule, and it needs a decision, not a merge.

So a slot is a special element with its own operation:

```sql
CREATE TABLE signup_slot (
  sheet_id   text NOT NULL,
  slot_no    int  NOT NULL,
  claimed_by text,
  PRIMARY KEY (sheet_id, slot_no),
  UNIQUE (sheet_id, claimed_by)        -- one slot per person; empty slots are allowed
);

UPDATE signup_slot SET claimed_by = :user
 WHERE sheet_id = :sheet AND slot_no = :slot AND claimed_by IS NULL;
-- 1 row changed: it is yours. 0 rows: someone was first.
```

```mermaid
sequenceDiagram
    autonumber
    participant A as Asha
    participant S as Sequencer
    participant B as Ben

    A->>S: claim slot 7
    B->>S: claim slot 7
    Note over A,B: Both screens show "Claiming...", not "Confirmed"
    S->>S: Asha is first in order: slot 7 is hers
    S-->>A: Confirmed
    S-->>B: Taken by Asha. Slot 9 is free
    S-->>A: Slot 7: Asha (broadcast to everyone)
```

**The general rule:**

| Type of change | Method |
|---|---|
| Any result is acceptable, nothing may be lost (text) | Optimistic, merge |
| A rule must hold (slots, votes, approvals, unique names) | **Server decides; show "pending" until it does** |

An **offline** claim cannot be promised. Show "Will try when you are online".

### 13.2 Form 2: the same edit twice

The network drops after the server saves an edit but before the acknowledgement arrives. The client must resend. The `(client_id, client_seq)` pair is saved **in the same write as the edit**, so the server recognises the repeat and returns the original revision.

Keeping the ID only in memory is a bug: after a failover the new server would not know it.

### 13.3 Form 3: two owners

```mermaid
sequenceDiagram
    autonumber
    participant O as Server A (epoch 7)
    participant D as Directory
    participant N as Server B
    participant L as Edit log

    O-xD: Long pause, lease not renewed
    D->>N: You own the document, epoch 8
    N->>L: Set epoch 8, load up to revision 500
    N->>L: Append 501 with epoch 8: accepted
    O->>L: Wakes up, appends 501 with epoch 7
    L-->>O: Refused, epoch is old
    O->>O: Drops the document, closes sessions
    Note over O,N: Clients reconnect to B and resend unacknowledged edits
```

There are two independent guards. The **epoch** stops the old owner. The **unique revision** means that even with a bug, revision 501 can exist only once, so history can never split in two.

A lease alone is not enough. The old server may believe its lease is valid while it is paused. **The check must happen where the data is written.**

### 13.4 Form 4: two tabs

Two tabs are simply two clients, as if two people were typing. Each has its own client ID. Danger arises only with shared offline storage, where both could send the same saved edits. A browser lock (Web Locks API) elects one tab to own that store. If both send anyway, the edit IDs protect us.

### 13.5 Form 5: accepting a suggestion

`UPDATE suggestion SET state='ACCEPTED' WHERE id=? AND state='OPEN'`. The first person wins, and the text change is recorded in the same step. The second sees "Already accepted by Asha".

---

## 14. Deep dive: durability, snapshots and version history

### 14.1 The write path

```mermaid
flowchart LR
    E["Edit arrives"] --> T["Transform"]
    T --> A["Append to log<br/>majority of 3 zones"]
    A --> K["Ack to author"]
    A --> B["Broadcast to others"]
    A -.->|"every 500 edits<br/>or when idle"| S["Build snapshot"]
    S --> O[("Object storage")]
```

**Save first, then acknowledge and broadcast.** If we broadcast first and then crashed, others would have seen an edit that no longer exists, and copies would diverge. Batching keeps the added delay to ~10 ms plus the write.

### 14.2 Snapshots

A document with 200,000 edits would load slowly from the beginning. We save a full copy every 500 edits or when the document goes quiet. Loading means **latest snapshot + the edits after it**, never more than a few hundred.

- Snapshots are built by separate workers, so typing is never interrupted.
- A snapshot is a *cache*. If one is corrupt, use an older one and replay more edits.
- Verify it: replaying from the previous snapshot must give the same checksum.

### 14.3 Version history

- The log already contains every version. The history screen groups edits by author and time gap.
- **Restore creates a new edit** that changes the current text into the old one. History is never rewritten, and a restore can itself be undone.
- **Retention:** keep fine detail for ~30 days, then hourly and named versions. Old logs move to cheaper storage.

---

## 15. Presence, comments and suggestions

### 15.1 Presence

| | Edits | Presence |
|---|---|---|
| Lost message | Never acceptable | Harmless, another follows |
| Stored | Yes | No, memory only |
| Rate | Every batch | At most ~10/s per user, only the latest kept |
| Under load | Protected | **First to be dropped** |

Cursor positions refer to a revision, so clients transform them exactly like edits. Otherwise cursors drift. A user disappears 30 s after the last heartbeat.

### 15.2 Comments

A comment is anchored to a **tracked range**, not a fixed position. The range moves as text changes. If all of its text is deleted, the comment becomes "orphaned" and is shown with its original quotation. It is never silently removed.

### 15.3 Suggestions

Suggested text lives in the document with a "proposed by" attribute, so it merges like any other text. Accepting removes the mark; rejecting removes the text.

### 15.4 AI assistants

Treat an assistant as another collaborator: its own client ID, limited permissions, and edits submitted as **suggestions** by default. Limit its rate, since it can produce text far faster than people. Text inside a document may contain instructions aimed at the assistant, so treat document content as data, not commands.

---

## 16. Sharing and permissions

| Role | View | Comment | Edit | Share |
|---|---|---|---|---|
| Viewer | Yes | | | |
| Commenter | Yes | Yes | | |
| Editor | Yes | Yes | Yes | If the owner allows |
| Owner | Yes | Yes | Yes | Yes |

Permissions may come from the user, a group, a folder, the organisation or a link. The effective role is the highest one, unless an organisation policy blocks it.

### 16.1 Removing access during a live session

This is a favourite follow-up. Checking only when the document opens leaves removed people connected for hours.

```mermaid
sequenceDiagram
    autonumber
    participant O as Owner
    participant P as Permissions
    participant S as Session server
    participant X as Removed user

    O->>P: Remove access for X
    P->>P: Save, increase permission version
    P--)S: Permission changed (push)
    S->>S: Re-check everyone on this document
    S-->>X: Access removed, disconnect
    S->>S: Reject later edits from X
    Note over S,P: Safety net: re-check each session every 60 s
```

We cannot remove what someone already read. Be honest about that in the interview.

---

## 17. Search, export and other asynchronous work

- **Search:** index a document a few seconds after typing stops, not on every keystroke. **Filter results by permission at query time**, and never show a title or extract the user may not see.
- **Export to PDF or DOCX:** a queued job at a fixed revision, so the result is consistent even while people type. Run converters in a sandbox, because uploaded files can be malicious.
- **Import:** convert into one initial snapshot, not a million insert edits.
- **Notifications:** group them. "3 people edited your document" is better than 300 emails.
- **Images:** upload directly to object storage with a signed URL, scan, then insert a reference. Never send images through the edit stream.

---

## 18. Scalability and multi-region

### 18.1 Routing and ownership

```mermaid
flowchart TB
    C["Clients of doc 42"] --> G1["Gateway 1"] & G2["Gateway 2"]
    G1 & G2 --> D["Directory<br/>partition 17 belongs to server B, epoch 8"]
    G1 & G2 --> SB["Session server B<br/>sequencer for doc 42"]
    SB --> LP[("Log partition 17")]
    SA["Session server A"] --> LP2[("Partitions 1 to 10")]
```

- `doc_id` maps to one of 4,096 partitions, and partitions are assigned to servers.
- Gateways cache the mapping. If they reach the wrong server, it answers "not mine" and the gateway looks it up again.
- **Moving a partition:** stop accepting, finish the current batch, save, hand over, raise the epoch. Users see under a second of "Saving".
- **Idle documents are unloaded** after a few minutes. Most documents are never open.

### 18.2 Regions

```mermaid
flowchart LR
    subgraph IN["Region: Mumbai"]
        GI["Gateways"]
        SI["Sequencers for documents<br/>with home in Mumbai"]
        LI[("Log, 3 zones")]
        SI --> LI
    end
    subgraph EU["Region: Frankfurt"]
        GE["Gateways"]
        SE["Sequencers for documents<br/>with home in Frankfurt"]
        LE[("Log, 3 zones")]
        SE --> LE
    end
    UI["User in India"] --> GI
    UE["User in Germany"] --> GE
    GE -->|"edits for a Mumbai document"| SI
    GI --> SI
    LI -.->|"async copy, under 1 s"| LE
    LE -.->|"async copy"| LI
```

- Each document has **one home region**, chosen near its usual editors and changed when they move.
- A German user on a Mumbai document connects to Frankfurt, and traffic crosses on our private network. **Typing still feels instant**, because edits are applied locally. Only other people's edits arrive ~150 ms later.
- **Data residency** can fix the home region, and its copies, by policy.

### 18.3 Losing a region

Copies between regions are asynchronous, so up to ~1 s of acknowledged edits might be missing after a failover. Here the design has an unusual helper: **the clients hold copies too.**

1. Fence the old region and raise the epoch.
2. The new sequencer loads its log, for example up to revision 500.
3. A reconnecting client says, "I have 503".
4. It uploads edits 501-503. Each carries a server signature, so a client cannot invent history.
5. The new sequencer verifies and appends them, then continues.

To make this work, clients keep acknowledged edits for a few minutes. If every client has gone, that last second may be lost. If that is unacceptable, replicate synchronously and pay the latency. Users will not feel it while typing, but "Saved" appears later.

---

## 19. Fault tolerance and graceful degradation

| Failure | What users notice | Response |
|---|---|---|
| Session server dies | "Saving..." for a few seconds | New owner, higher epoch, clients resend |
| Gateway dies | Brief reconnect | Another gateway, random delay |
| Log slow | "Saving..." for longer | Larger batches; local edits are safe |
| Log unavailable | Work continues locally | **Never acknowledge.** Show "Offline, saved on this device" |
| Directory unavailable | Open documents unaffected; new ones may not open | Cached mapping. Owners stop when their lease ends |
| Presence down | No cursors | Ignore |
| Snapshot storage down | Slow opening | Replica region; longer replay |
| Permission service down | Existing sessions continue briefly; new access refused | **Fail closed** after a short grace period |
| Kafka down | Search and email delayed | Catch up from the log |
| One client is slow | Only that person | Its queue is limited; when full, drop it and send `resync` |
| One corrupt edit | One document | Reject by validation; isolate the document, not the server |

**Degradation order:** drop cursors, slow down viewer updates, pause indexing and previews, move new joiners to view-only, and finally limit editing on the hottest documents. **Saving edits is the last thing we give up.**

**Divergence detection.** Clients occasionally send a checksum with their revision. If it differs from the server's, keep the pending edits, reload the document, and raise an alert, because it indicates a bug in the merge code.

---

## 20. Cross-cutting concerns

### 20.1 Security

| Concern | Approach |
|---|---|
| **Authentication** | OAuth/OIDC and SSO; a short-lived, single-use ticket opens the WebSocket, so no tokens appear in URLs |
| **Authorisation** | Checked on open, on every edit (from memory) and when permissions change |
| **Cross-site hijacking** | Check the `Origin` header on WebSocket connections |
| **Script injection** | Documents store structured data, never raw HTML. Pasted content is cleaned by an allow-list on client *and* server |
| **Malformed edits** | Server checks lengths, positions and attributes. A bad edit could break every client on the document |
| **Resource abuse** | Limits on edit rate, edit size, document size and connections |
| **Links** | Long random IDs, optional expiry, organisation-only option |
| **Files** | Virus scan, separate download domain, sandboxed converters |

### 20.2 Encryption and end-to-end encryption

TLS 1.3 in transit. At rest, each document has its own key, wrapped by KMS; large customers may bring their own.

**End-to-end encryption changes the architecture.** The server cannot transform text it cannot read, so merging moves to the clients, which means a CRDT. Server-side search, export and AI features disappear. Raise this trade-off yourself.

### 20.3 Privacy and compliance

- **Deletion against an append-only log:** destroying a document's key makes all copies and backups unreadable (crypto-shredding).
- **Hidden history:** deleted text remains in the history. Warn before sharing, and offer "share without history".
- Data residency, legal hold, retention policies, and audit of views, shares and exports.
- GDPR and India's DPDP Act: consent, export and erasure. Confirm details with a compliance team.
- **Never write document text into logs or traces.** Record IDs, sizes and revisions only.

### 20.4 Observability

| Type | Metrics |
|---|---|
| **Correctness** (must be 0) | Checksum mismatches, history gaps, acknowledged edits missing |
| **User experience** | Keystroke to screen, edit to other screens, time to open, share of time in "Saving" |
| **System** | Edits per document, transform distance, commit time, connections per gateway, epoch changes |
| **Hot spots** | Top documents by viewers and by edits |

Measure latency **on real clients**, by stamping an edit when typed and when shown elsewhere. Server graphs cannot see the user's network. Alert on SLO burn rate.

### 20.5 Compatibility and deployment

- **Old clients are always present.** A tab may stay open for weeks. Version the protocol and support at least two versions; ask very old ones to refresh, *after* saving local edits.
- **Client and server must transform identically.** Share one implementation, for example Rust compiled to WebAssembly, or test both against the same recorded cases.
- **Edit formats live forever**, because old logs must remain readable. Add types; never change what an existing one means.
- **Drain, do not kill.** Session servers hand over their documents before stopping, a few at a time.
- Release to a small share of documents first, since everyone in one document needs the same behaviour.

### 20.6 Time

Order comes from revisions, never from clocks. Client time is only for display, and server time appears in history.

### 20.7 Accessibility and client performance

- Announce remote edits to screen readers sparingly, or they become unusable.
- Do not identify people by cursor colour alone; add names.
- Remote edits must not move the page under a reader. Hold the scroll position.
- Input methods for Indian and East Asian languages compose several keystrokes into one character. **Do not apply remote edits inside an active composition.** Count positions the same way on every platform (UTF-16 units or code points), and never split an emoji.
- Render only the visible part of a long document.

### 20.8 Cost

Connections and memory dominate. Unload idle documents, close hidden tabs' live connections after a while, combine edits, compress messages, and archive old logs. Watch **cost per active editing hour**.

---

## 21. Edge case catalogue

| # | Case | Handling |
|---|---|---|
| 1 | Two inserts at the same place | Both kept, server order |
| 2 | Edit on text someone else deleted | Deletion stays, new text stays |
| 3 | Ack lost | Resend; the ID is recognised |
| 4 | Edit for a future revision | Reject and resync: client or server state is wrong |
| 5 | Client 50,000 edits behind | Send a snapshot, not the edits |
| 6 | Paste of 500,000 characters | Size check, split, progress shown |
| 7 | Document reaches its size limit | Refuse inserts, still allow deletions |
| 8 | Two edits together exceed the limit | Server order; the second is refused with a message |
| 9 | Laptop closed while saving | Edits are in local storage; sent on next open |
| 10 | Browser storage cleared while offline | Unsent edits are lost; warn before going offline |
| 11 | Access removed while offline | Edits rejected on return; offer a private copy |
| 12 | Document deleted while others edit | Moves to trash; sessions become read-only |
| 13 | Restore during live editing | A normal edit; typing is merged |
| 14 | Undo after a colleague changed the same text | Inverse is transformed; may have no effect |
| 15 | Comment on text that was removed | Kept as orphaned, with its quotation |
| 16 | Two tabs, one user | Two clients; one owns offline storage |
| 17 | Two people claim one slot | Guarded claim; the second is offered another |
| 18 | One person claims two slots | Unique constraint |
| 19 | 101st editor | Views live, waits for a place |
| 20 | Flapping connection | Delay with jitter; session kept for 30 s |
| 21 | Document copied during edits | Copied at a fixed revision |
| 22 | Clients in two versions | Protocol negotiation |
| 23 | Right-to-left and left-to-right text mixed | Store logical order; display is the client's job |
| 24 | Find and replace all, 5,000 matches | One combined edit, so one undo |
| 25 | Script flooding edits | Rate limit per client, then disconnect |
| 26 | Snapshot corrupt | Use an older one, replay more |

---

## 22. Testing

| Test | What it proves |
|---|---|
| **Property-based convergence** | Millions of random edits, delays and reconnects always end with identical text |
| **TP1 check** | For every pair of op types, both orders give the same result |
| **Shared cases** | Client and server code give the same answers |
| **Split-brain** | A paused old owner cannot write |
| **Crash at every step** | Kill the server before and after each write; nothing acknowledged is lost |
| **Duplicate delivery** | Every message sent twice changes nothing |
| **Load** | 100 editors, 50,000 viewers, one document |
| **Bad networks** | 2 s latency, 10% loss, constant reconnects |

Random testing is essential. Merge bugs appear in combinations that nobody thinks of writing by hand.

---

## 23. Trade-offs summary

| Decision | Chosen | Rejected | Cost we accept |
|---|---|---|---|
| Merge method | OT with a server | CRDT | Weaker for peer-to-peer and long offline work |
| Ordering | One sequencer per document | Many writers | Failover logic |
| Typing | Optimistic | Wait for the server | Client is complex |
| Edits in flight | One | Many | Others see changes in small groups on slow links |
| Acknowledge | After durable write | After memory | ~10 ms plus the write |
| Business rules | Server decides | Merge | Short "pending" state, no offline promise |
| Large audiences | Combined updates through relays | Direct broadcast | Viewers up to 1 s behind |
| Regions | One home per document | Writes in all regions | Distant users see others' edits later |
| Region copies | Asynchronous, clients help | Synchronous | Rare loss of up to ~1 s |
| History | Append-only | Overwrite | Storage; deletion needs key destruction |

---

## 24. Interview questions and answers

### 24.1 Using 45 minutes well

| Minutes | Focus |
|---|---|
| 0-5 | Requirements. Ask: offline? how many editors? rich text? encryption? |
| 5-9 | Estimates, ending with "splits perfectly by document" |
| 9-16 | High-level diagram: gateway, sequencer, log |
| 16-28 | Conflict resolution with one worked example |
| 28-36 | Failover, duplicates, durability |
| 36-42 | Hot document, regions, permissions |
| 42-45 | Trade-offs |

### 24.2 Conflict resolution

**Q1. Two people type at the same position at the same time. What happens?**
Both see their own text immediately. The server puts the edits in an order and transforms the second to account for the first. Both insertions are kept, and every client ends with the same text in server order.

**Q2. Explain OT with an example.**
Text `cat`. Ben inserts "the " at 0, and Asha inserts "s" at 3. If Ben is ordered first, Asha's position shifts by 4 to become 7, giving "the cats". Asha's client had already applied her edit, so it applies Ben's at 0 and reaches the same text.

**Q3. OT or CRDT?**
I choose OT, since a server is needed for permissions and storage, and OT keeps data compact. I would choose a CRDT for peer-to-peer, offline-first or end-to-end encrypted products. Newer work such as Eg-walker narrows the gap, so I would keep the merge layer behind an interface.

**Q4. Why is OT considered hard, and how do you make it manageable?**
Without a central order, transformations must be correct for any sequence of concurrent edits (TP2), and several published algorithms turned out wrong. With one sequencer, only pairs matter (TP1). I also keep the number of op types small and test with random edits.

**Q5. Why not lock a paragraph while someone edits it?**
It stops real collaboration, leaves locks behind when connections drop, and needs a round trip before typing. Locks suit things that cannot be merged, such as a video clip.

**Q6. Why not last writer wins?**
For a colour or a shape's position it is right, because there is one value and either choice is reasonable. For text it throws away someone's sentence.

**Q7. Does OT guarantee the result makes sense?**
No. It guarantees everyone sees the same thing. Two people rewriting one sentence may produce an odd mixture. Live cursors reduce that, and history allows repair. This is also why rules such as unique slots need a server decision.

**Q8. Why allow only one unacknowledged edit per client?**
The server then knows exactly what the client had seen, so transformation is simple. Later keystrokes are combined while waiting, so slow networks send fewer, larger messages. Throughput is not a concern, because people type slowly.

### 24.3 Dual booking and exactly-once

**Q9. Two people claim the same row in a sign-up sheet. How do you prevent it?**
Not with OT, which would produce both names. A claim is a separate server-side operation: set the name only if the slot is empty. The interface shows "Claiming" until the server confirms. The loser is offered another slot.

**Q10. The connection drops after a paste. Could it appear twice?**
The client resends, since it cannot know. The edit carries a client ID and sequence number, stored in the same write as the edit. The server recognises it and returns the original revision.

**Q11. How do you make sure two servers never sequence the same document?**
A lease decides who should be the owner. An epoch number, checked by the log on every append, enforces it. A unique constraint on (document, revision) is the final guard, so history cannot fork.

**Q12. Why is the lease not enough?**
A server can pause for longer than its lease, then continue without noticing. Its next write must be refused at the storage layer, because that is the only place that sees both servers.

**Q13. A user has the document open in two tabs. Any problem?**
Live editing is fine; each tab is a separate client. The shared offline store is the risk, so one tab holds a browser lock on it. Edit IDs protect us if that fails.

### 24.4 Tatkal moment and scale

**Q14. A link goes to 50,000 employees at once. What happens?**
The first load comes from a snapshot on the CDN. Everyone joins as a viewer, behind relays that send one combined update per second. Only people who start typing take one of the 100 editing places. The sequencer therefore serves about 100 editors and one relay.

**Q15. How do you decide who may edit when places are full?**
Owner and named editors have reserved places. Others join a first come, first served queue while watching live. Idle editors lose their place. The message explains that the document is busy, not that access is denied.

**Q16. Isn't one sequencer per document a bottleneck?**
A hundred people produce about 100 edits per second, while one server handles thousands. The limit is broadcasting, which I move to relays. For much larger cases, I would split the document into independently ordered sections and accept that moves between them are harder.

**Q17. How do you route users to the right server?**
Documents map to partitions, and a strongly consistent directory maps partitions to servers. Gateways cache this. A wrong server replies "not mine", and the gateway refreshes. I prefer this to pure hashing, because I can move a hot document on purpose.

**Q18. WebSocket, SSE or polling?**
WebSocket, because edits and cursors flow both ways constantly. Viewers could use SSE, which is simpler and one-way. Long polling remains as a fallback for restrictive networks.

**Q19. How do you deploy without disconnecting millions of people?**
Gateways change rarely and drain slowly. Session servers hand over partitions one at a time, and the user's connection to the gateway stays open. They see under a second of "Saving".

### 24.5 Durability and failure

**Q20. When do you tell the user "Saved"?**
After the edit is written to a majority of zones. Before that it is "Saving". If offline, I say it is saved on this device. A false "Saved" destroys trust.

**Q21. The server crashes after saving but before broadcasting. Is anything lost?**
No. The new owner loads the log, which includes the edit. Clients reconnect with their last revision and receive it. The author resends, and it is recognised as a duplicate.

**Q22. Why save before broadcasting? It adds latency.**
If others see an edit that is then lost, their copies differ from the server's. The cost is about 10 ms plus the write, which nobody notices in *someone else's* typing.

**Q23. How do you open a document with a million edits quickly?**
Load the latest snapshot and only the edits after it, at most a few hundred. Snapshots are built in the background and can always be rebuilt from the log.

**Q24. What happens when a whole region fails?**
Fence it, raise the epoch, and start sequencers elsewhere. Region copies are asynchronous, so up to a second may be missing. Reconnecting clients can return those signed edits. If even that risk is unacceptable, I would replicate synchronously.

**Q25. The edit log is down. Do you stop users typing?**
No. They continue locally with a clear message, and nothing is acknowledged. When the log returns, clients send their edits. Admission is gradual so that recovery is not another spike.

### 24.6 Product behaviour

**Q26. How does undo work with several editors?**
It undoes my last edit, not the document's. I keep the inverse of each of my edits, transform it as others type, and send it as a new edit.

**Q27. Someone worked offline for a week. Now what?**
Technically I can transform and merge. In practice, if both sides changed a lot, I show a comparison and let the user merge or keep a copy. Long branches are expensive with OT, so I combine edits first or use an Eg-walker style merge.

**Q28. How do comments stay attached as the text changes?**
They are anchored to a tracked range that is transformed with every edit. If the text disappears, the comment is kept as orphaned with its quotation.

**Q29. You remove someone's access while they have the document open. When does it take effect?**
Within about a second. The permission service pushes a change to the session server, which re-checks everyone and disconnects them. A check every 60 seconds covers a lost message. What they already read cannot be taken back.

### 24.7 Cross-cutting and judgement

**Q30. How do you handle end-to-end encryption?**
The server can no longer read or transform content, so clients merge with a CRDT, and the server only stores and forwards encrypted edits. Search, export and AI features must move to the client. Key sharing and access removal become the hard parts.

**Q31. How do you honour a deletion request when the log is append-only?**
Each document has its own encryption key. Destroying the key makes the log, snapshots and backups unreadable at once.

**Q32. Which metrics would you watch first?**
Checksum mismatches, which must be zero. Then edit-to-screen latency measured on real clients, and the share of time users see "Saving".

**Q33. How would you detect that two users see different text?**
Clients periodically send a checksum with their revision. On a mismatch I keep their pending edits, reload the document, and record the preceding edits so the bug can be reproduced.

**Q34. How would you build this for a startup in one month?**
Use an existing library such as Yjs with a rich text editor, one WebSocket service, PostgreSQL for updates, and object storage for snapshots. I would keep permission checks, idempotent saving and honest status messages. I would not write my own merge algorithm.

**Q35. What is the weakest part of your design?**
The merge logic exists on both client and server and must match exactly, across versions that live for weeks. I reduce the risk with shared code, random testing and checksum monitoring. Second is long offline work, where the design merges correctly but not always helpfully.

### 24.8 Common mistakes

- Naming OT or CRDT without working through one example.
- Sending the entire document on every keystroke.
- Making the user wait for the server before showing a character.
- Forgetting that a retry can insert text twice.
- Assuming a lease prevents two owners.
- Treating cursors as seriously as edits.
- Checking permission only when the document opens.
- Believing convergence enforces business rules.

### 24.9 One-minute summary to close with

> "Each document has one sequencer that orders all edits, because no single document is too busy for one machine. Clients show edits at once, and operational transformation fits them into the server's order. An edit is acknowledged only after a durable write, and its unique ID makes retries safe. An epoch and a unique revision stop two servers from splitting history. For a sudden rush, snapshots come from the CDN, viewers sit behind relays, and only people who type take an editing place. Merging guarantees the same document for everyone, but not business rules, so things like slot claims are decided by the server."

---

## 25. Sources

- Up to 100 people on a file at the same time: [Google Docs Editors Help](https://support.google.com/a/users/answer/9305685?hl=en)
- 1.02 million character limit: [Google Drive Help](https://support.google.com/drive/answer/37603)
- Revision log, pending changes and OT in Google Docs: [Google Drive Blog, 2010](https://drive.googleblog.com/2010/09/whats-different-about-new-google-docs.html)
- Server-ordered last-writer-wins at Figma: [How Figma's multiplayer technology works](https://madebyevan.com/figma/how-figmas-multiplayer-technology-works/)
- Eg-walker, OT and CRDT trade-offs: [Gentle and Kleppmann, EuroSys 2025](https://arxiv.org/abs/2409.14252)
- Client-server OT and its trade-offs: [Apache Wave OT whitepaper](https://svn.apache.org/repos/asf/incubator/wave/trunk/whitepapers/operational-transform/operational-transform.html?p=1400000)

All other numbers, thresholds and technology choices are assumptions made for this design.
