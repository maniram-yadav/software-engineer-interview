# IRCTC Railway Ticket Booking: System Design (HLD)

A complete high-level design for an Indian Railways style reservation system, with deep dives on **Tatkal booking**, **conflict resolution** and **double booking**.

> **What this is.** An interview-ready reference design. It is *not* a description of the internal architecture of IRCTC or CRIS. Numbers marked **(reported)** come from the public sources in section 24. Everything else is a design assumption that you should state aloud in an interview. Railway rules change often, so this design treats them as configuration.

## Contents

1. [The problem in one minute](#1-the-problem-in-one-minute)
2. [Railway vocabulary](#2-railway-vocabulary)
3. [Requirements](#3-requirements)
4. [Capacity estimation](#4-capacity-estimation)
5. [The seven decisions that shape the design](#5-the-seven-decisions-that-shape-the-design)
6. [High-level architecture](#6-high-level-architecture)
7. [Data model and storage](#7-data-model-and-storage)
8. [API design](#8-api-design)
9. [Deep dive: segment-based berth inventory](#9-deep-dive-segment-based-berth-inventory)
10. [Deep dive: double booking](#10-deep-dive-double-booking)
11. [Deep dive: conflict resolution](#11-deep-dive-conflict-resolution)
12. [Deep dive: Tatkal booking](#12-deep-dive-tatkal-booking)
13. [Deep dive: booking and payment flow](#13-deep-dive-booking-and-payment-flow)
14. [Deep dive: RAC, waitlist and cancellation](#14-deep-dive-rac-waitlist-and-cancellation)
15. [Deep dive: chart preparation](#15-deep-dive-chart-preparation)
16. [Deep dive: search and availability](#16-deep-dive-search-and-availability)
17. [Scalability and multi-region](#17-scalability-and-multi-region)
18. [Fault tolerance and graceful degradation](#18-fault-tolerance-and-graceful-degradation)
19. [Cross-cutting concerns](#19-cross-cutting-concerns)
20. [Edge case catalogue](#20-edge-case-catalogue)
21. [Testing and daily operations](#21-testing-and-daily-operations)
22. [Trade-offs summary](#22-trade-offs-summary)
23. [Interview questions and answers](#23-interview-questions-and-answers)
24. [Sources](#24-sources)

---

## 1. The problem in one minute

Railway booking looks like buying a product with limited stock. It is harder, for five reasons:

| Challenge | Why it is hard |
|---|---|
| **A berth is not one item** | The same berth can be sold Delhi to Kanpur, and then Kanpur to Patna. Stock is a *set of time slices*, so a simple counter is wrong. |
| **Every berth is unique** | Berth S4-32 can go to only one person. You cannot swap in an identical unit, as you can with phones. |
| **A spike every single day** | Tatkal opens at 10:00 and 11:00 daily. There is no off-season to recover in. |
| **"Sold out" is not the end** | RAC and waitlisted passengers must be promoted fairly as others cancel. |
| **Many sales channels** | Website, app, station counters and agents all sell the same berths at the same moment. |

The core idea of this design fits in one sentence:

> **All changes to one train on one date pass through one writer, and the database makes an overlapping sale impossible even if that writer misbehaves.**

---

## 2. Railway vocabulary

Know these before the interview. Using them correctly shows domain understanding.

| Term | Meaning |
|---|---|
| **PNR** | 10-digit booking reference covering all passengers on one ticket |
| **Train run** | One train on one origin date, for example 12301 starting 28 Dec. **The key unit of this design.** |
| **Segment** | The stretch between two consecutive stops |
| **Quota** | A pool of berths reserved for a purpose: General, Tatkal, Ladies, Senior Citizen, Remote Location and others |
| **CNF** | Confirmed berth |
| **RAC** | Reservation Against Cancellation: you may board, but two people share one side-lower berth |
| **WL** | Waitlist: no berth yet |
| **ARP** | Advance reservation period: 60 days **(reported)** |
| **Tatkal** | Last-minute quota that opens one day before the journey |
| **Chart** | The final passenger list. First chart, then a second shortly before departure |
| **TTE / HHT** | Ticket examiner on board, and the handheld terminal they use |
| **TDR** | Online refund claim filed after charting |

---

## 3. Requirements

### 3.1 Functional

- Search trains between stations and see availability by class, quota and date
- Book up to 6 passengers per PNR (4 for Tatkal)
- Tatkal booking with identity verification
- RAC and waitlist with automatic promotion
- Payment, cancellation (full or partial) and refund
- Chart preparation and current booking (selling what is left after charting)
- PNR status, notifications, boarding station change
- Station counters, agents and app all sharing one inventory

**Out of scope** (say so): unreserved tickets, catering, live train tracking, freight.

### 3.2 Tatkal rules the system must enforce

| Rule | Value (as reported in 2026) |
|---|---|
| Opening time, AC classes | 10:00, one day before the journey |
| Opening time, non-AC classes | 11:00, one day before the journey |
| Identity | Aadhaar-authenticated account, plus an Aadhaar OTP at booking |
| Agents | Blocked for the first 30 minutes of each window |
| Passengers | At most 4 per PNR |
| Refund | None on a confirmed ticket, except cases such as train cancellation or a delay over 3 hours |

Keep these in a **versioned rule engine with effective dates**, never in code. They have changed several times recently.

### 3.3 Non-functional

| Quality | Target |
|---|---|
| **Double-sold berths** | Zero. This is a hard invariant, not an SLO. |
| **Booking availability, 09:45-11:30** | 99.95%, which allows only ~1.6 minutes of failure per *month* of Tatkal windows |
| **Search availability** | 99.9%; data may be a few seconds old |
| **Latency, p99** | Search 500 ms; berth hold 1 s once admitted |
| **Durability** | No confirmed ticket lost, even if a region fails (RPO 0) |
| **Recovery** | Single writer: under 5 s. Region: under 5 min |
| **Fairness** | No benefit from bots, refreshing or multiple accounts |
| **Auditability** | Every allocation can be explained later: who, when and why |

---

## 4. Capacity estimation

### 4.1 Public reference points

| Metric | Value |
|---|---|
| Highest tickets booked in one minute (22 May 2025) | 31,814 **(reported)** |
| Capacity goal of the new reservation system | Over 1.5 lakh (150,000) tickets per minute **(reported)** |
| Enquiry goal | Over 40 lakh (4 million) per minute **(reported)** |
| Average daily logins, FY 2024-25 | 82.57 lakh (8.26 million) **(reported)** |
| Tickets booked per day | ~1.56 million **(reported)** |
| Bot share of logins in the first 5 minutes of Tatkal | Up to 50% **(reported)** |

### 4.2 Design targets

| Metric | Calculation | Target |
|---|---|---|
| Bookings | 150,000 / 60 = 2,500/s | 2,500/s sustained, **5,000/s burst** |
| Enquiries | 4M / 60 = ~67,000/s | **200,000/s** |
| Concurrent users at 10:00 | Assumption | 5 million |

### 4.3 The numbers that decide the design

**Inventory is tiny.** Assume 5,000 reserved train runs per day, 60 days open:

- 5,000 x 60 = **300,000 live train runs**
- ~1,200 berths each x 16 bytes of occupancy bits = ~19 KB per run
- 300,000 x 19 KB = **under 6 GB**. The occupancy of the whole network fits in one server's memory.

**Contention is brutal.** One popular train at 10:00:

- 300 Tatkal berths / 2 passengers per ticket = **150 winning tickets**
- 200,000 people try = **over 1,300 attempts per winning ticket**

**Writes are modest.** 5,000 tickets/s x ~6 rows = 30,000 rows/s. At ~4,000 rows/s per shard that is 8 shards; provision 32.

**History is small.** 1.56M tickets x 3 KB = ~4.7 GB/day, or ~5 TB/year with three copies.

> **Say this in the interview:** *"Data size is not the problem. The problem is that 200,000 people want the same 300 berths in the same second, and almost all of them must be told no quickly, fairly and correctly."*

---

## 5. The seven decisions that shape the design

| # | Decision | Why |
|---|---|---|
| 1 | **Partition by train run.** | Every booking conflict lives inside one train run. Two different trains never conflict. |
| 2 | **One writer per train run.** | Ordering replaces locking. Races become a queue. |
| 3 | **A database constraint is the final guard.** | A software writer can have bugs or a stale twin. The constraint cannot be talked out of it. |
| 4 | **Track occupancy per segment.** | Allows one berth to be sold to several non-overlapping passengers. |
| 5 | **Hold the berth briefly, then take payment.** | Nobody pays for a berth they cannot get. The hold is short, so it cannot be abused for long. |
| 6 | **Queue per train, not one global queue.** | Someone booking a quiet train should not wait behind 200,000 people wanting a popular one. |
| 7 | **Synchronous replication across regions for tickets.** | A lost write here means a re-sold berth. Batching makes the extra latency affordable. |

---

## 6. High-level architecture

```mermaid
flowchart TB
    U["App and website"] --> CDN["CDN, WAF, bot defence"]
    AG["Authorised agents"] --> CDN
    CDN --> WR["Per-train waiting room"]
    WR --> GW["API gateway"]
    PC["Station counters"] --> CG["Counter gateway<br/>private network"]

    subgraph READ["Enquiry plane"]
        S["Search and timetable"]
        AV["Availability"]
        PS["PNR status"]
    end

    subgraph WRITE["Booking plane: isolated capacity"]
        ID["Identity and OTP"]
        BK["Booking orchestrator"]
        RE["Rules and fares"]
        IA["Inventory allocator<br/>one writer per train run"]
        PY["Payment and refund"]
    end

    GW --> S & AV & PS
    GW --> ID & BK
    CG --> BK
    BK --> RE
    BK --> IA
    BK --> PY
    ID <--> UID["Aadhaar authentication"]
    PY <--> PG["Payment gateways"]
    IA --> DB[("Inventory and PNR DB<br/>sharded by train run")]
    DB -->|"outbox / CDC"| K[["Kafka"]]
    K --> AV & PS
    K --> NT["Notifications"]
    K --> CH["Charting"]
    K --> AN["Fraud and analytics"]
    CH --> IA
    CH --> TTE["TTE handheld devices"]
```

**Two things to point out:**

- **Counters and online users reach the same allocator.** If counters had their own path to the database, you would have two writers and a double-booking risk.
- **Charting also goes through the allocator.** Nothing modifies berths any other way.

| Service | Owns | Consistency |
|---|---|---|
| **Search and timetable** | Routes, stops, running days | Eventual; changes rarely |
| **Availability** | Approximate counts for display | Seconds behind |
| **Inventory allocator** | Berths, holds, RAC, waitlist | Strict, serial per train run |
| **Booking orchestrator** | Workflow from intent to PNR | Durable saga |
| **Rules and fares** | Timings, quotas, refund slabs, fares | Versioned |
| **Identity** | Login, Aadhaar status, OTP | Strong |
| **Payment and refund** | Payment intents, ledger | Strong, reconciled |

---

## 7. Data model and storage

```mermaid
erDiagram
    TRAIN ||--|{ TRAIN_RUN : "runs as"
    TRAIN ||--|{ ROUTE_STOP : "stops at"
    TRAIN_RUN ||--|{ BERTH_UNIT : has
    TRAIN_RUN ||--o{ BOOKING : receives
    BOOKING ||--|{ PASSENGER : covers
    BOOKING ||--o{ PAYMENT : "paid by"
    PASSENGER ||--o{ BERTH_ALLOCATION : "is given"
    BERTH_UNIT ||--o{ BERTH_ALLOCATION : "sold as"
    PASSENGER ||--o| WAITLIST_ENTRY : "may queue in"

    TRAIN_RUN {
        bigint run_id PK
        string train_no
        date origin_date
        string phase "OPEN, CHARTED, etc"
        bigint owner_epoch "fencing token"
    }
    BERTH_UNIT {
        bigint run_id PK
        int unit_id PK
        string coach
        string berth_type
        string quota
    }
    BERTH_ALLOCATION {
        bigint allocation_id PK
        bigint run_id FK
        int unit_id FK
        int4range seg "half open segment range"
        string state "HELD, CONFIRMED, RELEASED"
        datetime hold_expires_at
    }
    BOOKING {
        string booking_id PK
        string pnr UK
        bigint run_id FK
        string user_id
        string quota
        string state
        bigint fare_paise
    }
    PASSENGER {
        string booking_id PK
        int passenger_no PK
        string id_hash "keyed hash or null"
        string status "CNF, RAC, WL, CAN"
    }
    WAITLIST_ENTRY {
        bigint run_id PK
        string class PK
        string list_type PK
        int position PK
        int4range seg
    }
```

**Booking state and passenger status are different things.** One paid booking can hold two CNF and two WL passengers. Mixing them into one field is a common modelling mistake.

| Data | Store | Partition key | Reason |
|---|---|---|---|
| Berths, bookings, waitlist | PostgreSQL shards | `run_id` | Everything that must change together sits on one shard |
| Payments, ledger | PostgreSQL | `booking_id` | ACID, auditable |
| PNR to train run lookup | Key-value store | `pnr` | Routes a PNR query to its shard |
| "My bookings" | Projection from events | `user_id` | Avoids querying all shards |
| Timetable and routes | In-memory index | Replicated | Small, read constantly |
| Availability | Redis plus replicas of occupancy | `run_id` | Fast reads |
| Events | Kafka | `run_id` | Ordering per train run |

**PNR generation.** Ten digits allow 10 billion values, enough for ~17 years at 1.56M per day. Allocate number blocks to servers, then scramble them with a reversible permutation, so nobody can guess the next PNR. Do not use a random number without a uniqueness check.

---

## 8. API design

| API | Notes |
|---|---|
| `GET /v1/trains?from=&to=&date=` | Cacheable |
| `GET /v1/availability?run=&class=&quota=&from=&to=` | Approximate, a few seconds old |
| `POST /v1/queue/{runId}/join` | Per-train waiting room |
| `POST /v1/bookings` | Creates the hold. Needs an idempotency key and admission token |
| `POST /v1/bookings/{id}/pay` | Starts payment |
| `GET /v1/bookings/{id}` | Client polls after payment |
| `POST /v1/bookings/{id}/cancel` | Full, or by passenger number |
| `GET /v1/pnr/{pnr}` | Rate limited; masked passenger data |

```http
POST /v1/bookings
Idempotency-Key: 3b1f...
X-Admission-Token: <signed, for this train run>

{
  "runId": "12301-2026-12-28", "class": "3A", "quota": "TATKAL",
  "from": "NDLS", "to": "PNBE",
  "passengers": [ { "savedPassengerId": "p1", "preference": "LOWER" } ],
  "ifNotConfirmed": "REJECT"
}
```

`ifNotConfirmed` lets the user decide **in advance**: `REJECT`, `ACCEPT_WAITLIST`, or `ALL_OR_NOTHING` for a family. There is no time to ask at 10:00:03.

| Response | Meaning | Client behaviour |
|---|---|---|
| `201 HELD` | Berths held, pay before the given time | Go to payment |
| `409 NOT_AVAILABLE` | No berth on this stretch | Offer other trains; **do not retry** |
| `409 DUPLICATE_PASSENGER` | Same verified person already on this train | Show the existing PNR |
| `425 NOT_OPEN` | Window not open yet | Wait using server time |
| `403 CHANNEL_BLOCKED` | For example, an agent at 10:05 | Show when it opens |
| `503` + `Retry-After` | Overloaded | Back off, same idempotency key |

---

## 9. Deep dive: segment-based berth inventory

### 9.1 Why a counter does not work

Take a train with five stops, A to E, and therefore four segments:

| Berth | Seg 0: A-B | Seg 1: B-C | Seg 2: C-D | Seg 3: D-E |
|---|---|---|---|---|
| **S1-1** | Ravi | Ravi | free | free |
| **S1-2** | free | free | Meena | Meena |
| **S1-3** | Arun | Arun | Arun | Arun |

- Someone wanting **C to E** can take S1-1, although Ravi is on it from A to C.
- Someone wanting **A to E** cannot travel on *any* single berth, although every segment has one free berth.

A counter reading "1 seat left" is wrong for one of them. Availability is a function of **(from, to)**.

### 9.2 Occupancy as bits

Each berth stores one bit per segment. A journey from stop `i` to stop `j` uses segments `i` to `j-1`:

```python
def journey_mask(i, j):            # half open: the arrival stop is not included
    return ((1 << (j - i)) - 1) << i

def is_free(occupied, i, j):
    return occupied & journey_mask(i, j) == 0

# Ravi A to C      -> mask 0011
# Someone C to E   -> mask 1100
# 0011 & 1100 == 0 -> no conflict, same berth is fine
```

Checking all 1,200 berths takes microseconds. Use 128 bits, because some long routes have more than 64 stops.

**The overlap rule to remember:** two journeys `[a, b)` and `[c, d)` conflict exactly when **`a < d` and `c < b`**. Half-open ranges matter: a passenger leaving at C does not conflict with one boarding at C.

### 9.3 Which berth to give?

A careless choice fragments the train and blocks long journeys. Use **best fit**: choose the free berth whose surrounding gap is the tightest.

```python
def gap_waste(occupied, i, j, n):
    """Free segments left stranded on each side of this journey."""
    left = i
    while left > 0 and not (occupied >> (left - 1)) & 1:
        left -= 1
    right = j
    while right < n and not (occupied >> right) & 1:
        right += 1
    return (i - left) + (right - j)

def choose(berths, i, j, n, preference_cost):
    free = [b for b in berths if is_free(b.occupied, i, j)]
    return min(free, default=None,
               key=lambda b: (gap_waste(b.occupied, i, j, n), preference_cost(b), b.id))
```

For a C to E passenger, S1-1 (a gap of exactly C to E) beats an empty berth, which stays whole for an A to E passenger. In practice the score also weighs family members sitting together and lower berths for older passengers.

### 9.4 An insight worth mentioning

If berth numbers were assigned only at charting, you would never suffer fragmentation. Intervals can always be packed into as many berths as the busiest segment needs (interval graph colouring). So "count per segment, assign later" sells more journeys. We still assign at booking, because passengers expect a berth number on a confirmed ticket. Naming this trade-off is a strong senior signal.

### 9.5 Quotas

Every berth unit belongs to one quota pool, such as General or Tatkal. A pool is simply a filter over berths. Moving a berth between pools is a command to the same writer, so it cannot race with a booking.

### 9.6 RAC berths

An RAC side-lower berth is modelled as **two half-units**. Two RAC passengers take one half each. A confirmed passenger on that berth takes **both** halves. The same overlap rule then covers RAC with no special logic.

---

## 10. Deep dive: double booking

"Double booking" hides **six different problems**. Naming them separately is the best way to impress here.

| # | Type | Example | Main defence |
|---|---|---|---|
| 1 | **Same berth, two people** | Two users both get S4-32 on overlapping stretches | Single writer plus exclusion constraint |
| 2 | **Same request, twice** | Double tap or retry after a timeout | Idempotency key |
| 3 | **Same person, two tickets** | A passenger on two PNRs on one train to improve their odds | Verified-ID constraint per train run |
| 4 | **Same user, parallel sessions** | Five tabs or devices, five holds | One active hold per verified user |
| 5 | **Same booking, paid twice** | UPI times out, the user pays by card, both succeed | One live intent, automatic refund |
| 6 | **Same berth, two channels** | A counter and the app sell together, or the TTE allots a berth being sold online | One allocator for all channels; ownership handover |

### 10.1 Type 1: three layers of defence

```mermaid
flowchart TB
    R["Requests for run 12301, 28 Dec<br/>app, counter, agent"] --> Q["Ordered command queue"]
    Q --> W{"Layer 1<br/>Single writer checks<br/>in-memory bits"}
    W -->|"no berth free"| N["Reject, no DB write"]
    W -->|"berth chosen"| F{"Layer 2<br/>Fencing: is my<br/>epoch current?"}
    F -->|"no: I am a stale owner"| STOP["Abort and shut down"]
    F -->|yes| C{"Layer 3<br/>DB exclusion constraint:<br/>any overlap?"}
    C -->|"overlap"| RL["Abort, reload state,<br/>raise critical alert"]
    C -->|"none"| OK["Commit: berth is held"]
```

**Layer 1, single writer.** One process owns each train run. It takes commands one at a time, checks the bits in memory and picks a berth. Two requests cannot interleave.

**Layer 2, fencing.** Suppose the owner freezes during a long pause and a new owner takes over. Then the old one wakes up. Each owner carries an epoch number, and every transaction starts by checking it:

```sql
-- Taking ownership
UPDATE train_run SET owner_epoch = owner_epoch + 1 WHERE run_id = :run RETURNING owner_epoch;

-- First statement of every allocator transaction
SELECT 1 FROM train_run WHERE run_id = :run AND owner_epoch = :my_epoch FOR UPDATE;
-- No row returned: I am no longer the owner. Roll back and exit.
```

**Layer 3, the constraint.** PostgreSQL can reject overlapping ranges itself:

```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;

CREATE TABLE berth_allocation (
  run_id          bigint      NOT NULL,
  allocation_id   bigint      NOT NULL,
  unit_id         int         NOT NULL,
  seg             int4range   NOT NULL,          -- '[2,4)' means segments 2 and 3
  booking_id      text        NOT NULL,
  passenger_no    int         NOT NULL,
  state           text        NOT NULL,          -- HELD, CONFIRMED, RELEASED
  hold_expires_at timestamptz,
  PRIMARY KEY (run_id, allocation_id),
  CHECK (NOT isempty(seg)),
  CONSTRAINT no_double_booking EXCLUDE USING gist (
    run_id  WITH =,
    unit_id WITH =,
    seg     WITH &&
  ) WHERE (state IN ('HELD', 'CONFIRMED'))
);
```

In plain words: *for the same train run and the same berth, no two active allocations may have overlapping segments.*

**If your database lacks exclusion constraints** (MySQL, for example), use one row per berth per segment with `PRIMARY KEY (run_id, unit_id, segment_no)`. Overlap then becomes an ordinary duplicate-key error, at the cost of more rows.

**Why have all three?** The writer gives speed and fair order. Fencing handles failover. The constraint covers bugs. In normal operation layer 3 never fires, so if it does, wake someone up.

### 10.2 Alternatives considered

| Approach | Correct? | Problem at Tatkal scale |
|---|---|---|
| `SELECT ... FOR UPDATE` on berths | Yes | Thousands of blocked connections; deadlocks on multi-berth bookings |
| `FOR UPDATE SKIP LOCKED` | Yes | Good for simple seat maps. Skips locked berths, so may report "full" wrongly, and gives no fair order |
| Optimistic versioning | Yes | Under heavy contention nearly every attempt fails and retries |
| Serializable isolation | Yes | Same: mostly aborts on hot trains |
| Redis lock per berth | Not alone | Lease expiry and failover can create two holders |
| **Single writer + constraint** | **Yes** | Needs ownership and failover logic, which we accept |

For a small system, a conditional update plus the constraint is enough. **Do not introduce the single writer unless contention justifies it.**

### 10.3 Type 2: same request twice

The client generates an `Idempotency-Key` when the user opens the review page, not when they tap the button. A retry therefore carries the same key.

- The booking service has `UNIQUE (user_id, idempotency_key)` and returns the original result.
- The allocator stores `(run_id, command_id)` with its result **in the same transaction** as the allocation. If the reply is lost, a retry gets the *same berths*, not new ones.

### 10.4 Type 3: same person on two tickets

```sql
-- On the passenger table. id_hash is a keyed hash of a verified ID reference.
CONSTRAINT one_active_ticket_per_person EXCLUDE USING gist (
  run_id  WITH =,
  id_hash WITH =,
  seg     WITH &&
) WHERE (id_hash IS NOT NULL AND status IN ('CNF', 'RAC', 'WL'))
```

- It uses overlap, so someone may legitimately hold A to C and C to E on the same train.
- **Never block on name, age and gender alone.** Two different people called Rahul Kumar, aged 30, will be on the same train. Flag it for review instead.
- Two tickets on *different* trains at overlapping times may be allowed by policy. Treat it as a fraud signal, not an error.

### 10.5 Type 4: parallel sessions

One active Tatkal hold per verified identity, enforced by a unique row `active_hold(identity_ref)` that is removed on payment, release or expiry. Five tabs give one hold and four copies of the same screen. This key belongs to a *user*, not a train, so it is a separate step in the saga with its own expiry.

### 10.6 Type 6: counters and on-board staff

All channels use the same allocator, so a counter sale and an app sale are just two commands in one queue. On-board allotment happens after the final chart, when **ownership of the remaining berths passes to the TTE's device** and online selling for that stretch has closed. At any moment a berth has exactly one owner.

---

## 11. Deep dive: conflict resolution

### 11.1 The general method

1. **Bring every conflicting action to one place.** Here that is the train run's command queue.
2. **Make the order the decision.** First in the queue wins. No voting, no merging.
3. **Write every action as a guarded transition**, for example "release *if still held*".
4. **Give the loser a defined outcome:** waitlist, alternative, or refund. Never a silent failure.

```mermaid
flowchart LR
    B["Book"] --> Q
    P["Payment confirmed"] --> Q
    X["Hold expired"] --> Q
    C["Cancel"] --> Q
    T["Release quota"] --> Q
    H["Prepare chart"] --> Q
    M["Coach changed"] --> Q
    Q[["Command queue<br/>one per train run"]] --> W["Single writer"]
    W --> S[("Berths, waitlist, phase")]
```

### 11.2 Conflict matrix

| Conflict | Rule | Loser's outcome |
|---|---|---|
| Two bookings, last berth | Queue order | Waitlist or reject, as chosen beforehand |
| Two bookings, overlapping stretches | Overlap test; try another berth first | Waitlist or reject |
| Two bookings, same preferred lower berth | Queue order; preference is a wish, not a guarantee | Gets another berth type |
| Party of 4, only 3 berths | `ALL_OR_NOTHING` or partial | Whole party rejected, or one on WL |
| Payment vs hold expiry | Guard on state `HELD`; earlier command wins | Refund if expiry won |
| Cancellation vs new booking | Freed berth goes to the **waitlist first** | New booker joins the end |
| Two cancellations at once | Processed one by one; each promotes in order | None |
| Cancellation vs charting | Before the freeze it is a cancellation; after it, a refund claim | Different refund rule |
| Booking vs charting | Chart changes the phase; later commands see it | Routed to current booking |
| Quota release vs booking in that quota | Queue order | Falls to General rules |
| Cancel requested twice | The second finds nothing active | Same result returned |
| User cancels while payment is in flight | Cancellation recorded; a late payment is refunded | Refund |
| Coach removed or replaced | Remap by berth type; keep parties together; notify | Next best berth, downgrade refund |
| Train cancelled | All allocations released in one command | Automatic full refund |
| Two allocators both think they own the run | Higher epoch wins | Stale one aborts |
| TTE device was offline | Server is the authority until handover, the device after it | Discrepancy report |

### 11.3 Worked example: payment races expiry

```mermaid
sequenceDiagram
    autonumber
    participant PG as Payment gateway
    participant B as Booking orchestrator
    participant A as Allocator (run owner)
    participant T as Expiry timer

    Note over A: Berth 32 HELD until 10:03:00
    PG->>B: 10:02:59.9 Payment captured
    T->>A: 10:03:00.0 Expire hold
    B->>A: 10:03:00.1 Confirm hold
    Note over A: Queue order: Expire, then Confirm
    A->>A: Expire: HELD to RELEASED, promote waitlist
    A-->>B: Confirm rejected: not HELD
    B->>PG: Refund in full
    B-->>B: Tell user the berth was released
```

It is unlucky for this user, but **both systems agree** and nobody shares a berth. To make it rare, the payment page closes at 2:30 while the hold lasts 3:00, giving slow confirmations 30 seconds to arrive.

### 11.4 Ordering and time

Order comes from the position in the queue, **never from client timestamps**. A client clock can be wrong or forged. Even server clocks differ by milliseconds, so the queue assigns the only sequence number that counts.

---

## 12. Deep dive: Tatkal booking

### 12.1 What happens in a Tatkal morning

```mermaid
timeline
    title One Tatkal morning
    09.30 : Capacity already at peak : Hot trains predicted and spread out
    09.45 : Login waves : Passenger details prefilled : Bot screening
    09.55 : Waiting rooms open per train : Allocators warmed : Config frozen
    10.00 : AC Tatkal opens : Random draw of early arrivals : Holds begin
    10.03 : First unpaid holds expire : Berths go to the next person
    10.30 : Agents allowed for AC
    11.00 : Non-AC Tatkal opens : Same cycle repeats
    11.30 : Agents allowed for non-AC : Step down capacity
```

### 12.2 End-to-end flow

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant E as Edge and waiting room
    participant I as Identity
    participant B as Booking
    participant A as Allocator
    participant P as Payment

    U->>E: 09:55 Join queue for train 12301, 3A
    E->>E: Bot score, verified account, one ticket per identity
    E-->>U: In the pool. Opens in 04:58 (server time)
    Note over E: 10:00:00 Early arrivals are shuffled once
    E-->>U: Your place: 212
    U->>I: Aadhaar OTP check
    I-->>U: Verified, short-lived proof
    E-->>U: Admitted, signed token
    U->>B: Book, with token, OTP proof, idempotency key
    B->>B: Check window, channel, max 4 passengers
    B->>A: Allocate for quota TATKAL
    A->>A: Pick berths, commit HELD for 3 min
    A-->>B: Berths held
    B-->>U: S4-32 held, pay by 10:03:20
    U->>P: Pay by UPI
    P->>B: Payment captured
    B->>A: Confirm
    A-->>B: CONFIRMED
    B-->>U: PNR issued
```

### 12.3 Design choices, one by one

**Queue per train run and class.** The 200,000 people after one train wait in *its* queue. Everyone else is unaffected.

**Shuffle, then first come first served.** Everyone who joins before 10:00 goes into a random draw. After 10:00, order is by arrival. Being 10 ms faster, or running a script at 10:00:00.000, brings no advantage. This removes most of the *incentive* for bots.

**Admit in small groups.** With 150 winning tickets, admit perhaps 200 people first. As holds expire or fail, admit more. Telling person 40,000 straight away that a berth is unlikely is kinder than a spinner that ends in failure.

**OTP before the hold.** OTP messages can take 30 seconds. If the berth were already held, it would sit idle and unsold. So verify first, then hold. If policy allows, let users complete OTP in the minutes before opening, which also spreads load on the Aadhaar service.

**Short hold.** 3 minutes for Tatkal, ~8 minutes for general booking. Long holds in a 3-minute sale would lock out real buyers.

**Rules checked on the server.** The opening time is verified by the booking service *and* again by the allocator, using server time. A modified app cannot book at 09:59:59.

**Reject from memory.** Once the Tatkal pool is empty, the allocator answers without touching the database. It also tells the edge, which then shows "Tatkal sold out" from cache.

### 12.4 Where 200,000 requests go

```mermaid
flowchart TD
    A["200,000 people want train 12301"] --> B["Bot and duplicate filter<br/>~100,000 remain"]
    B --> C["Queue, admitted in groups<br/>~400 over a few minutes"]
    C --> D["Allocator decisions<br/>~400"]
    D --> E["Holds written<br/>~200"]
    E --> F["Paid and confirmed<br/>~150 tickets, 300 berths"]
    C -.->|"everyone else"| G["Fast, honest answer:<br/>sold out, try these trains"]
```

The database sees a few hundred writes for the most wanted train in the country. **That is the purpose of the entire front half of the design.**

### 12.5 Bot and abuse defence

| Layer | Measure |
|---|---|
| Edge | IP reputation, TLS and device fingerprinting, rate limits |
| Account | Aadhaar-verified; new or disposable-email accounts restricted |
| Behaviour | A form completed in 200 ms was not completed by a person |
| Structure | Random draw, one queue place and one hold per identity |
| Economics | Repeated unpaid holds lower priority the next day |
| Afterwards | Graph analysis of shared devices, payment accounts and passengers |

Rate-limit by identity and device first. Mobile operators put thousands of genuine users behind one IP address.

### 12.6 Tatkal-specific cases

| Case | Handling |
|---|---|
| OTP arrives late | The user's place is kept for a short grace period, then released. No berth is locked meanwhile. |
| Aadhaar service is down | Policy decision made *in advance*: pause Tatkal and announce, or accept a fallback. Never improvise at 10:00. |
| Payment gateway fails at 10:01 | Route to another gateway within the same hold; extend holds only if the failure is on our side |
| All berths held but unpaid | Show "All berths are being booked", not "Sold out". Expired holds go to the next people in the queue. |
| Agent tries at 10:10 | Rejected by channel rule, by the server |
| Agent uses a personal account | Pattern detection; account action |
| Train starts yesterday from its origin | The window is based on the date at the **originating** station, not the boarding station |
| User requests 5 passengers | Rejected at validation, before joining the queue |
| Tatkal waitlist | Moves straight to confirmed when a Tatkal berth frees up; there is no RAC stage |
| Unsold Tatkal berths | Released to other lists at charting |

---

## 13. Deep dive: booking and payment flow

### 13.1 Hold first or pay first?

| | Hold, then pay (**chosen**) | Pay, then allocate |
|---|---|---|
| User knows the berth before paying | Yes | No |
| Refund volume at peak | Low | Very high |
| Berths idle during payment | Yes, up to 3 min | No |
| Exposure to hold abuse | Yes, needs limits | No |

Paying first keeps every berth moving, but at Tatkal it would charge thousands of people for berths that no longer exist. A useful middle option is a **prepaid wallet or pre-approved mandate**: payment takes milliseconds, so the hold is almost unnecessary.

### 13.2 Booking state machine

```mermaid
stateDiagram-v2
    [*] --> INITIATED
    INITIATED --> HELD: Berth or waitlist place reserved
    INITIATED --> REJECTED: Not available or rule failed
    HELD --> BOOKED: Payment captured
    HELD --> EXPIRED: Hold time over
    HELD --> ABANDONED: User cancelled
    EXPIRED --> REFUND_PENDING: Late payment arrived
    ABANDONED --> REFUND_PENDING: Late payment arrived
    BOOKED --> PARTLY_CANCELLED: Some passengers cancelled
    BOOKED --> CANCELLED: All cancelled
    PARTLY_CANCELLED --> CANCELLED: Rest cancelled
    CANCELLED --> REFUND_PENDING: If a refund is due
    BOOKED --> TRAVELLED: Journey over
    REFUND_PENDING --> REFUNDED
```

### 13.3 Saga steps

| Step | Undo |
|---|---|
| Record intent (idempotent) | Mark rejected |
| Claim the user's single active hold | Remove it |
| Allocate berths as `HELD` | Release; also expires by itself |
| Create payment | Cancel, or refund if captured |
| Confirm berths and issue PNR | None. Retry until it succeeds. |

Payment is the point of no return. Before it, roll back. After it, push forward, or refund if the berth is truly gone.

### 13.4 When payment is uncertain

A timeout means **unknown**, not failed. Three independent ways to learn the truth:

1. Webhook from the gateway
2. Polling the gateway for pending payments
3. Daily reconciliation against the settlement file

A **late** payment, after the hold has expired, is refunded automatically. We do not quietly allocate a different berth or a waitlist place, unless the user chose `ACCEPT_WAITLIST`.

### 13.5 Outbox

The PNR and its event are saved in the same transaction, and CDC publishes the event to Kafka. Consumers handle duplicates. So a ticket can never exist without its SMS eventually being sent, and Kafka being down never blocks a booking.

---

## 14. Deep dive: RAC, waitlist and cancellation

### 14.1 Passenger status

```mermaid
stateDiagram-v2
    [*] --> CNF: Berth available
    [*] --> RAC: Berths full, RAC open
    [*] --> WL: RAC full, waitlist open
    WL --> RAC: Promoted
    WL --> CNF: Promoted, for example Tatkal list
    RAC --> CNF: Promoted
    CNF --> CAN: Cancelled
    RAC --> CAN: Cancelled
    WL --> CAN: Cancelled
    WL --> DROPPED: Still waitlisted at charting
    DROPPED --> [*]: Automatic refund for e-tickets
```

Beyond the waitlist limit, booking closes ("REGRET"). The limit is set per class and has been revised more than once, so keep it in configuration.

### 14.2 Promotion is segment-aware

When a berth is freed, scan the waitlist in order and promote **the first person whose journey fits the free stretch**.

Example: Ravi cancels B to D.

| Waitlist | Journey | Fits? | Result |
|---|---|---|---|
| WL 1 | A to E | No | Stays WL 1 |
| WL 2 | B to C | Yes | Confirmed on B to C |
| WL 3 | C to D | Yes, on what remains | Confirmed on C to D |

So **WL 3 can be confirmed before WL 1**. This looks unfair but is correct, because WL 1 could not have used that berth. Explain it in the app to prevent complaints.

### 14.3 Cancellation flow

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant B as Booking
    participant A as Allocator
    participant R as Rules
    participant P as Refund

    U->>B: Cancel passenger 2
    B->>R: Quote refund (rule version, server time)
    R-->>U: You will receive this amount. Confirm?
    U->>B: Confirm
    B->>A: Release passenger 2
    A->>A: One transaction: release, promote RAC and WL, write outbox
    A-->>B: Released
    B->>P: Refund, idempotent by booking and passenger
    A--)U: Promoted passengers are notified (via Kafka)
```

Release and promotion happen in **one transaction**, so there is never a moment when a new booker can grab a berth that belongs to the waitlist.

### 14.4 Refund rules

Amounts depend on class, time to departure, status and quota. The slabs were revised again in 2026. Store them as versioned data with an effective date, save the rule version on each refund, and show the amount before the user confirms.

---

## 15. Deep dive: chart preparation

Charting turns a live inventory into a fixed list. Reported timings: by 21:00 the previous day for trains departing between 05:00 and 14:00, and 8 hours before departure for others. A second chart follows 30 to 5 minutes before departure.

```mermaid
stateDiagram-v2
    [*] --> NOT_OPEN
    NOT_OPEN --> OPEN: 60 days before
    OPEN --> FREEZING: Chart time reached
    FREEZING --> CHARTED: Lists settled
    CHARTED --> CURRENT_BOOKING: Berths left over
    CHARTED --> FINAL: Second chart
    CURRENT_BOOKING --> FINAL: Second chart
    FINAL --> DEPARTED
    OPEN --> TRAIN_CANCELLED
    CHARTED --> TRAIN_CANCELLED
    DEPARTED --> [*]
    TRAIN_CANCELLED --> [*]
```

**Steps, all executed by the train run's single writer:**

1. Change the phase to `FREEZING`. Later bookings are turned away with a clear message.
2. Wait for unpaid holds to finish (at most a few minutes) or expire them.
3. Release unused quota berths into the common pool.
4. Promote RAC and waitlisted passengers.
5. Apply upgrades, and place families together where possible.
6. Drop passengers still on the waitlist and trigger refunds.
7. Publish an immutable, numbered chart. Notify passengers and send it to TTE devices.
8. Open current booking for berths that remain.

**Making it safe:**

- **Restartable.** Each step records completion, so a crash resumes rather than restarts.
- **Spread out.** Many trains share the 21:00 deadline. Start early in batches, busiest trains first.
- **Deterministic.** The same input gives the same chart, so any decision can be explained in a dispute.

**After the final chart,** the TTE's device owns the berths and works offline. It records no-shows and on-board allotments, and syncs when it has a signal. A vacant berth found at one station can be offered to stations ahead only after the device reports it as released.

---

## 16. Deep dive: search and availability

```mermaid
flowchart LR
    Q["Search: NDLS to PNBE, 28 Dec"] --> TT["Timetable index<br/>in memory"]
    TT --> L["Matching trains"]
    L --> C{"Availability cache<br/>2-10 s"}
    C -->|hit| R["Results"]
    C -->|miss| V["Compute from<br/>occupancy replica"]
    V --> C
    V --> R
    AL["Allocator"] -->|"events"| K[["Kafka"]] --> V
```

- **Search is a graph lookup, not text search.** For each station keep the list of trains with stop order and day offset. Intersect the two lists, and keep trains where *from* comes before *to*.
- **Do not precompute every pair.** 30 stops give 435 station pairs. Multiplied by class, quota and 300,000 train runs, that is billions of values, most never viewed. Computing one answer from bits takes microseconds.
- **Cache time follows demand:** about 2 seconds for tomorrow's trains, minutes for next month's.
- **During Tatkal, slow the enquiry plane down on purpose.** Longer cache times at 10:00 protect capacity. The number shown is a hint; only the hold is a promise.

> **Classic bug:** a train leaves its origin on 27 Dec and reaches your station at 01:30 on 28 Dec. The user searches for **28 Dec**, but the train run is **27 Dec**. Always convert the boarding date to the origin date using the stop's day offset.

---

## 17. Scalability and multi-region

### 17.1 Scaling by train run

```mermaid
flowchart TB
    R["Router: run_id to owner"] --> P1 & P2 & P3
    subgraph P1["Allocator pod 1"]
        A1["12301, 28 Dec<br/>HOT: alone here"]
    end
    subgraph P2["Allocator pod 2"]
        A2["Hundreds of quiet runs"]
    end
    subgraph P3["Allocator pod 3"]
        A3["Hundreds of quiet runs"]
    end
    P1 --> D1[("DB shard 7")]
    P2 --> D2[("DB shard 12")]
    P3 --> D1
    P1 -.->|"warm standby"| P2
```

- Adding pods spreads train runs more thinly. There is no global bottleneck.
- Hot trains are predictable: festivals, weekends, past waitlists. Give them dedicated pods **before** 09:55.
- **Group commit** raises throughput. The writer gathers up to 100 commands or 5 ms of work, and commits once.

**Can one writer handle one train?** With a 25 ms commit that includes another region, that is 40 commits/s x 100 commands = **4,000 decisions/s**. The busiest train needs a few hundred writes in total, because rejections never reach the database.

### 17.2 Regions: why synchronous here

With asynchronous replication, losing a region loses the last few seconds of writes. For a shop, that is a reconciliation task. Here, a lost write means **berth S4-32 looks free and is sold again**, while the first passenger already holds a ticket.

So the inventory database commits only after a replica in the second region confirms.

```mermaid
flowchart LR
    subgraph R1["Region 1: home for half the train runs"]
        W1["Allocators"] --> DB1[("Primary shards")]
        DB1 --> S1[("Local standby")]
        E1["Enquiry: active"]
    end
    subgraph R2["Region 2: home for the other half"]
        W2["Allocators"] --> DB2[("Primary shards")]
        DB2 --> S2[("Local standby")]
        E2["Enquiry: active"]
    end
    DB1 <-->|"synchronous, for bookings"| DB2
    E1 <-.->|"asynchronous, for reads"| E2
```

- Each train run has **one home region**, so there are never two writers in two regions.
- **If the link between regions breaks,** the system must choose. We prefer to continue in the home region with local copies only, raise an alert, and **block automatic region failover** until replication catches up. Otherwise a failover could lose tickets.
- **Region failover:** a third-site witness confirms the failure, owners in the surviving region take a higher epoch, and booking resumes in under 5 minutes.
- Peak must fit in one region, with enquiries degraded.

### 17.3 Scaling plan

| Layer | Approach |
|---|---|
| CDN and edge | Static content, queue pages, cached availability |
| Stateless services | Scheduled scale-up at 09:30 every day; the peak is on the calendar |
| Allocators | More pods, hot runs isolated |
| Database | 32 shards by hash of `run_id`, old journeys archived |
| Aadhaar and payment partners | Agreed limits, client-side throttling, several gateways |

---

## 18. Fault tolerance and graceful degradation

### 18.1 Allocator failover

```mermaid
sequenceDiagram
    autonumber
    participant O as Old owner (epoch 41)
    participant C as Lease service
    participant N as New owner
    participant D as Database

    O-xC: Pause, misses lease renewals
    C->>N: Lease expired, take over
    N->>D: owner_epoch becomes 42
    N->>D: Load allocations, holds, waitlist
    Note over N: Ready, under 5 s in total
    O->>D: Wakes up, tries to commit with epoch 41
    D-->>O: No matching row
    O->>O: Shuts down
```

Clients see a short delay and retry with the same idempotency key. Loading 19 KB of state is quick, which is why a tiny per-train aggregate is so useful.

### 18.2 Degradation ladder

| Level | Trigger | Action |
|---|---|---|
| 0 | Normal | Everything on |
| 1 | Latency rising | Longer cache times; no suggestions or offers |
| 2 | Enquiry overload | Availability refreshed every 30 s; PNR status queued |
| 3 | Booking plane stressed | Slower admission; general booking queued behind Tatkal |
| 4 | Severe | Only Tatkal booking, payment callbacks and cancellations |

**Shed in this order:** promotions, then availability enquiries, then PNR status, then new bookings. **Protect payment callbacks above everything,** because that money has already moved.

### 18.3 Failure matrix

| Failure | Effect | Response |
|---|---|---|
| Allocator pod dies | Its trains pause for under 5 s | Standby takes over with a higher epoch |
| Database primary dies | Some trains pause for under 30 s | Synchronous standby promoted, nothing lost |
| Redis dies | Slower enquiries | Compute from replicas; booking unaffected |
| Kafka dies | Late SMS and stale availability | Outbox accumulates; booking continues |
| One payment gateway fails | None or minor | Circuit breaker, route to another |
| Aadhaar service slow | Tatkal admission slows | Throttle admission to match; follow the agreed policy |
| Waiting room fails | Risk of stampede | **Fail closed** for hot trains, open for quiet ones |
| Region lost | Up to 5 min for its trains | Controlled failover |
| Bad deployment | Limited to one group of trains | Canary by train run, automatic rollback |

### 18.4 Standard protections

Timeouts with deadline propagation, retries with jitter at one layer only, retry budgets, circuit breakers, separate connection pools for booking and enquiry, bounded queues, and rejecting work whose deadline has already passed.

---

## 19. Cross-cutting concerns

### 19.1 Security

| Concern | Approach |
|---|---|
| **Login** | Short access tokens, rotating refresh tokens, device binding; step-up check for Tatkal |
| **Authorisation** | Ownership checked on every booking; a PNR alone never permits cancellation |
| **PNR enumeration** | Unpredictable numbers, rate limits, masked names in public status |
| **Admission tokens** | Signed; bound to user, train run and expiry; single use |
| **Channels** | Counters on a private network with mTLS and named operators; agents with separate credentials and limits |
| **Insider abuse** | Quota changes and manual allotments need two people and leave an audit record |
| **Encryption** | TLS 1.3 in transit, KMS-managed keys at rest |
| **DDoS** | Absorbed at the CDN; origin accepts only CDN traffic |

### 19.2 Privacy and compliance

- **Aadhaar:** do not store the number in the booking system. Keep a reference token, with any required storage in a separate, tightly controlled vault. Never write it to logs.
- **Cards:** handled by the gateway's hosted fields and network tokens, which limits PCI DSS scope.
- **Payment data** stays in India, so both regions are Indian.
- **Personal data (DPDP Act):** purpose limits, retention limits, and deletion after legal retention periods.
- **Passenger lists are sensitive.** They show who is where, and when. Log and review every bulk export.

*Confirm current legal requirements with a compliance team.*

### 19.3 Observability

| Type | Metrics |
|---|---|
| **Correctness** (must be 0) | Exclusion constraint violations, paid but unticketed bookings older than 2 min, ledger imbalance |
| **Business** | Tickets per minute, hold-to-paid conversion, time to sell out per train |
| **Fairness** | Share of Tatkal won per device, payment account and network |
| **Technical** | Command queue depth per run, commit time, epoch changes, replication lag |
| **Partners** | OTP delivery time, payment success by bank |

One trace ID runs from app to queue to allocator to payment. Alerts use SLO burn rate, with **tighter thresholds between 09:45 and 11:30**, because a five-minute detection delay would miss the entire sale.

A nightly job independently re-checks every train run for overlapping allocations. It should always find nothing.

### 19.4 Audit and explainability

Record every command, its sequence number, input and outcome in an append-only log. "Why did WL 3 confirm before WL 1?" and "Was this berth given out of turn?" will be asked by passengers, courts and right-to-information requests. Replaying the log must reproduce the same result.

### 19.5 Configuration and rules

Quotas, timings, limits, fares and refund slabs are versioned with an effective date and approved by two people. Changes are blocked from 09:30 to 11:45. Each booking stores the rule version used.

### 19.6 Deployment

No deployments during Tatkal windows or evening charting. Allocators move with a graceful handover: stop taking commands, finish the batch, release the lease, and let the new owner take a new epoch. Database changes use expand and contract.

### 19.7 Time

NTP everywhere, with drift alerts. The database clock decides whether a window is open. Clients count down using the server's offset. Store UTC and display IST. Holds that would expire during a failover receive a short extension.

### 19.8 Client experience and accessibility

- Small pages and low-data mode, because many users are on weak networks
- After a disconnection, the app reopens at the current booking state
- Regional languages, screen reader support, and an audio alternative to visual CAPTCHA
- Clear statuses: "Held for you, pay in 2:14" is better than "Processing"

### 19.9 Cost

The peak is short and scheduled, so scale by the clock. Two hours of extra capacity per day costs far less than running at peak for 24. Run analytics and archiving at night.

---

## 20. Edge case catalogue

### 20.1 Booking and berths

| # | Case | Handling |
|---|---|---|
| 1 | Two users, last berth | Queue order; the loser gets their pre-chosen outcome |
| 2 | A to C and C to E on one berth | Allowed; ranges are half-open |
| 3 | Every segment has space, but no single berth does | Not available for that journey; may suggest a split journey |
| 4 | Party of 4 across coaches | Prefer the same bay, then coach, then any |
| 5 | Double tap | Same key, same booking |
| 6 | Response lost after the hold | Retry returns the same berths |
| 7 | Booking exactly at 10:00:00 | Allocator's own clock check decides |
| 8 | Child without a berth | On the PNR, no allocation |
| 9 | Ladies quota with a male passenger | Rule engine rejects at validation |
| 10 | Boarding station moved later | Fare unchanged; the skipped stretch may be released, by policy |
| 11 | Overnight train, date confusion | Convert to origin date |
| 12 | Same person booked twice | Verified-ID constraint; soft flag if unverified |

### 20.2 Payment

| # | Case | Handling |
|---|---|---|
| 13 | Debited but no webhook | Polling, then reconciliation |
| 14 | Paid after the hold expired | Automatic refund |
| 15 | Paid twice | Keep the first, refund the second |
| 16 | Duplicate or out-of-order webhooks | Unique event ID; state cannot move backwards |
| 17 | User closes the app after paying | Booking completes on the server; SMS is sent |
| 18 | Refund fails | Retry, alternative route, then an operations queue |

### 20.3 Waitlist and charting

| # | Case | Handling |
|---|---|---|
| 19 | WL 3 confirms before WL 1 | Correct: segment fit. Explain it in the app |
| 20 | PNR with 2 CNF and 2 WL at charting | Confirmed passengers travel; refund for the others follows the rules |
| 21 | Cancellation at the instant of charting | Queue order decides which refund rule applies |
| 22 | Charting job crashes midway | Resumes at the last completed step |
| 23 | One RAC passenger cancels | The other gets the full berth |
| 24 | Berth freed after the first chart | Offered through current booking |

### 20.4 Operations

| # | Case | Handling |
|---|---|---|
| 25 | Coach replaced with a different layout | Bulk remap; refund the difference on downgrades |
| 26 | Train cancelled | One command releases all; refunds are automatic |
| 27 | Train partly cancelled or diverted | Bookings touching the affected segments are identified by range overlap |
| 28 | Extra coach added | New units; waitlist promoted first, then open sale |
| 29 | Train delayed over 3 hours | Refund claims allowed, checked against running data |
| 30 | New stop added to a route | **Do not renumber segments on live runs.** Apply from a future date, or use a versioned route |
| 31 | Counter loses its network | No offline sale from shared stock. Queue the customer or use another counter |
| 32 | Clock drift on a server | Removed from service above a set limit |

---

## 21. Testing and daily operations

| Test | What it proves |
|---|---|
| **Property-based** | Millions of random book, cancel, expire and chart sequences never create an overlap |
| **Concurrency** | 10,000 parallel requests for 100 berths give exactly 100 allocations |
| **Split-brain** | Pause an owner, promote another, wake the first: the stale commit is refused |
| **Replay** | A real 10:00 recording replayed at 3x speed |
| **Chaos** | Kill the pod that owns the hottest train at the peak |
| **Region drill** | A timed failover, outside Tatkal hours |
| **Date tests** | Overnight runs, month ends, 29 February |

**Daily routine:** 09:30 scale up and freeze changes; 09:45 synthetic booking on a test train; 09:55 staff on watch; 11:45 stand down and review sell-out times, errors and fairness.

---

## 22. Trade-offs summary

| Decision | Chosen | Rejected | Cost we accept |
|---|---|---|---|
| Concurrency | Single writer per train run | Row locks | Ownership and failover logic |
| Final guard | Exclusion constraint | Trusting application code | Some write overhead |
| Berth assignment | At booking | At charting | Some fragmentation |
| Payment order | Hold, then pay | Pay, then allocate | Berths idle for up to 3 min |
| Fairness | Random draw, then FIFO | Fastest finger first | Early arrivals get no reward |
| Replication | Synchronous across regions | Asynchronous | ~20 ms per commit |
| Availability | Approximate | Exact | The display may differ from the result |
| Rules | Versioned configuration | Code | A rule engine to build and test |
| Link failure between regions | Continue locally, block failover | Stop selling | A second failure at that moment risks data |

---

## 23. Interview questions and answers

### 23.1 Using 45 minutes well

| Minutes | Focus |
|---|---|
| 0-5 | Requirements. Ask: do we handle partial journeys? RAC and waitlist? Tatkal? |
| 5-9 | Estimates, ending with "contention, not data size" |
| 9-16 | High-level diagram |
| 16-27 | Segment inventory and double booking |
| 27-36 | Tatkal flow, fairness, payment races |
| 36-42 | Failover, regions, degradation |
| 42-45 | Trade-offs |

### 23.2 Inventory and double booking

**Q1. How is this different from booking a cinema seat?**
A cinema seat is sold once per show. A train berth can be sold many times per run to passengers whose journeys do not overlap. Availability therefore depends on the origin and destination, and "sold" is a range, not a flag. There are also quotas, RAC and a waitlist that must be promoted.

**Q2. How do you represent availability?**
Each berth has one bit per segment. A journey is a mask, and the berth is free if `occupied & mask == 0`. A whole train is about 19 KB, so checks happen in memory in microseconds.

**Q3. How do you guarantee two people never get the same berth?**
Three layers. A single writer per train run orders all requests. A fencing epoch stops an outdated writer from committing. A database exclusion constraint rejects overlapping ranges for the same berth. The first gives speed; the last gives the guarantee.

**Q4. If the constraint guarantees it, why have a single writer?**
For performance and fairness. With only the constraint, hundreds of requests would choose the same berth, one would win, and the rest would fail and retry. The single writer picks a different berth for each request and keeps arrival order.

**Q5. Isn't a single writer a bottleneck and a single point of failure?**
It is one writer *per train run*, so there are hundreds of thousands of independent ones. With group commit each handles thousands of decisions per second, while the hottest train needs a few hundred writes. On failure, a standby loads 19 KB of state and takes over in under 5 seconds.

**Q6. The old writer was only paused, not dead. What happens?**
The new owner has raised the epoch in the database. The old one's next transaction checks its epoch, finds no matching row and aborts. This is why a lease alone is not enough: the check must happen where the data is written.

**Q7. Why not a Redis lock for each berth?**
The lease can expire while the holder is paused, and asynchronous replication can lose the lock on failover. Either way two clients may proceed. It also gives no fair ordering. Redis is useful here for caching, not for ownership.

**Q8. What about `SELECT FOR UPDATE SKIP LOCKED`?**
A good answer at smaller scale. Each transaction takes an unlocked berth, so there is little waiting. Its weaknesses are that berths locked by transactions that later roll back look unavailable, there is no fair order, and thousands of open transactions exhaust connections during Tatkal.

**Q9. The user's request timed out after the berth was held. They retry. Do they get a second berth?**
No. The allocator stores the command ID with its result in the same transaction as the allocation. The retry carries the same key and receives the same berths.

**Q10. How do you stop one person booking on several PNRs for the same train?**
An exclusion constraint on train run, hashed verified ID and segment range. Overlap matters, since A to C and C to E is legitimate. For unverified passengers I only flag, because names and ages are not unique.

**Q11. What is fragmentation, and how do you reduce it?**
Every segment has a free berth but no single berth is free throughout, so long journeys fail. Best-fit allocation reduces it by filling the tightest gaps first. Assigning berth numbers at charting would remove it entirely, but passengers expect a number on a confirmed ticket.

### 23.3 Tatkal

**Q12. 200,000 people press Book at 10:00:00 for 300 berths. Walk me through it.**
Bots and duplicate identities are filtered at the edge. Early arrivals are already in this train's waiting room and are shuffled once at 10:00. People are admitted in small groups, verify their OTP, and get a 3-minute hold. When berths run out, the edge answers from cache. The database sees only a few hundred writes.

**Q13. Why randomise? Isn't first come, first served fairer?**
When everyone arrives in the same second, "first" measures network latency and scripting skill, not commitment. A random draw treats a village on 3G and a data centre equally, and removes the reason to run a bot. After opening, normal arrival order applies.

**Q14. Why one queue per train?**
Demand is per train. A global queue would make someone wanting a half-empty train wait behind 200,000 others, while that train's berths go unsold. Per-train queues also match the inventory partition, so admission can follow real remaining stock.

**Q15. Where do you place OTP verification, and why?**
Before the hold. OTP delivery is slow and outside our control. Verifying after the hold would freeze scarce berths while people wait for an SMS.

**Q16. How do you stop people holding berths without paying?**
Short holds, one active hold per verified identity, and lower priority after repeated unpaid holds. Expired berths go directly to the next person in the queue, so the harm lasts minutes.

**Q17. A bot operator has 1,000 verified accounts. Now what?**
Structure limits each to one queue entry, so they have 1,000 chances and not a million. Then link analysis finds shared devices, payment accounts and passengers. I would monitor concentration of wins as a metric, and act before travel, since tickets carry names checked on board.

**Q18. How do you enforce the 30-minute agent restriction?**
Channel is part of the authenticated credential, not a request field. The rule engine checks channel, class and server time, and the allocator re-checks. Agents using personal accounts are a fraud detection problem, not a validation problem.

### 23.4 Conflicts, waitlist and charting

**Q19. A payment succeeds just as the hold expires. Who wins?**
Whichever command reaches the train run's queue first. Both are conditional on the state being `HELD`, so exactly one works. If expiry wins, the payment is refunded. The payment page closes 30 seconds before the hold does, so this is rare.

**Q20. Someone cancels while a new user is booking. Who gets the berth?**
The waitlist. Release and promotion occur in one transaction, so the berth never appears free in between. The new user joins the end of the list.

**Q21. WL 3 was confirmed but WL 1 was not. Is that a bug?**
Usually not. The freed stretch may fit WL 3's shorter journey but not WL 1's. We scan in order and promote the first that *fits*. The audit log can prove it for any complaint.

**Q22. How do you avoid races between booking and charting?**
Charting is a command in the same queue. Its first step changes the phase, and every later booking sees that. There is no moment when both believe the train is open.

**Q23. How do you handle a coach being replaced the night before?**
Submit a remap command. It maps each allocation to an equivalent berth, keeps parties together, honours lower berth needs, and records downgrades for refund. All passengers of that coach move in one transaction, so nobody is left without a berth halfway.

### 23.5 Payments and consistency

**Q24. Would you take payment before or after allocating a berth?**
After a short hold. Paying first keeps berths moving, but at Tatkal it charges thousands of people who then need refunds. With a preloaded wallet the choice hardly matters, because payment is nearly instant.

**Q25. Money was debited but there is no ticket. How do you handle it?**
Treat the payment as unknown until verified. Webhook, polling and daily reconciliation each find it independently. If the hold is still valid, issue the ticket; otherwise refund automatically. I alert on any payment without a ticket after 2 minutes.

**Q26. Where do you use strong consistency, and where eventual?**
Strong for berths, holds, waitlist, payments and PNRs. Eventual for search, displayed availability, PNR status and notifications. Under a network partition the booking side prefers to refuse rather than risk selling twice.

**Q27. Why synchronous replication across regions, when many designs avoid it?**
Because of what a lost write means. Here it is a berth sold twice to people standing on the same platform. Group commit spreads the ~20 ms cost over up to 100 commands, so throughput stays sufficient. In a shop I might accept asynchronous replication and reconcile.

### 23.6 Scale and reliability

**Q28. How do you serve 200,000 availability queries per second?**
Cache at the edge and in Redis for 2 to 10 seconds, and compute misses from in-memory occupancy replicas. During Tatkal I lengthen the cache time. The number is a hint, and only the hold is binding.

**Q29. Why not precompute availability for all station pairs?**
Hundreds of pairs multiplied by class, quota and 300,000 train runs is billions of values, and one booking changes many of them. Computing on demand from bits is fast and always consistent with one source.

**Q30. What if the pod with the hottest train dies at 10:00:05?**
Its lease expires, a warm standby takes a higher epoch, loads state and continues, all in under 5 seconds. The waiting room holds users meanwhile. Committed holds are safe, and clients retry with the same key.

**Q31. Would autoscaling handle Tatkal?**
Reactive scaling would not, because the peak arrives in one second. Scheduled scaling does, since the time is known. No amount of scaling helps the single hot train, though; only admission control does.

**Q32. The Aadhaar service fails at 09:58. What do you do?**
Follow the policy agreed in advance. The likely choices are to delay the opening with a clear announcement or to accept an approved fallback. Technically I need a switch per window, a circuit breaker, and admission that slows to match what the service can handle.

### 23.7 Judgement

**Q33. What is the weakest part of this design?**
Dependence on external identity and payment services at the same minute every day. I can queue, throttle and route, but not replace them. The second is the synchronous link between regions, where I had to choose between stopping sales and accepting temporary risk.

**Q34. How would you build this for a small bus company?**
One PostgreSQL database with the same exclusion constraint, a conditional hold with an expiry, idempotency keys and payment reconciliation. No single writer, no Kafka, no waiting room. The correctness ideas remain and the scale machinery goes.

**Q35. How would you migrate from a 40-year-old system without stopping sales?**
Train run by train run. Both systems never own the same run, so there is no dual-write problem. A router knows which system owns each run. Start with quiet trains, run in shadow mode to compare allocations, and move only runs newly opening for booking. Keep a way back until the first journeys complete.

### 23.8 Common mistakes

- Storing `available_seats = 72` as a single counter.
- Forgetting that berths can be reused after a passenger leaves.
- Including the arrival stop in the range, so adjacent journeys appear to conflict.
- Saying "distributed lock" without discussing lease expiry and fencing.
- Letting counters bypass the shared inventory.
- Treating a payment timeout as a failure.
- Offering a freed berth to new users ahead of the waitlist.
- Using the boarding date as the train's date.

### 23.9 One-minute summary to close with

> "Every conflict in railway booking lives inside one train on one date, so I partition by train run and give each a single writer. Berths are tracked per segment, so they can be reused along the route. A fencing epoch and a database exclusion constraint make double booking impossible, even during failover. For Tatkal, a per-train waiting room with a random draw turns 200,000 requests into a few hundred writes. Berths are held briefly, then paid for, and late payments are refunded. Cancellation, waitlist promotion and charting pass through the same queue, so they cannot race. Bookings replicate synchronously, because a lost write would mean a berth sold twice."

---

## 24. Sources

Public facts used for rules and calibration:

- New reservation system capacity: [Press Information Bureau, Ministry of Railways](https://www.pib.gov.in/PressReleasePage.aspx?PRID=2140614&reg=48&lang=2)
- Record of 31,814 tickets in a minute: [Hindusthan Samachar](https://english.hindusthansamachar.in//Encyc/2025/6/4/Improved-experience-enhanced-security-simplified.php)
- Daily logins: [DD News](https://ddnews.gov.in/en/indian-railways-launches-ai-driven-crackdown-on-automated-ticket-bookings-records-highest-ever-per-minute-ticketing/)
- Bot share of login attempts: [Press Information Bureau](https://pib.gov.in/PressReleasePage.aspx?PRID=2133796)
- Tickets per day and 60-day advance period: [Wikipedia, IRCTC](https://en.wikipedia.org/wiki/Indian_Railway_Catering_and_Tourism_Corporation)
- Tatkal timings, Aadhaar OTP and agent restriction: [Tatkal Ticket Booking 2026](https://www.aaptaxlaw.com/IRCTC/Tatkal-Ticket-Booking-IRCTC-Charges-Indian-Railway-Tatkal-Ticket-booking-Timing.html)
- Four passengers per Tatkal PNR and refund exceptions: [ixigo](https://blog.ixigo.com/trains/tatkal-railway-reservation)
- First chart timings: [Parliament of India reply (PDF)](https://eparlib.sansad.in/bitstream/123456789/2993611/1/AS395_T5ptjK.pdf); second chart: [ThePrint](https://theprint.in/india/now-reservation-charts-at-9-pm-for-next-day-5-am-2-pm-trains-8-hours-in-advance-for-others/2677685)

All other numbers, thresholds and technology choices are assumptions made for this design. Check current railway rules before relying on them.
