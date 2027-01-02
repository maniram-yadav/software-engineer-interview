# Food Delivery (Swiggy, Zomato, DoorDash style): System Design (HLD)

A complete high-level design for a platform that connects customers, restaurants and delivery partners, with deep dives on **dispatch**, **delivery time promises**, **conflict resolution between three parties** and **peaks that no server can solve**.

> **What this is.** An interview-ready reference design. It is *not* a description of any company's internal architecture. Facts marked **(reported)** come from the public sources in section 27. Everything else is a design assumption that you should state aloud in an interview.

## Contents

1. [The problem in one minute](#1-the-problem-in-one-minute)
2. [Vocabulary](#2-vocabulary)
3. [Requirements](#3-requirements)
4. [Capacity estimation](#4-capacity-estimation)
5. [The eight decisions that shape the design](#5-the-eight-decisions-that-shape-the-design)
6. [High-level architecture](#6-high-level-architecture)
7. [Data model and storage](#7-data-model-and-storage)
8. [API design](#8-api-design)
9. [The order lifecycle](#9-the-order-lifecycle)
10. [Discovery: which restaurants can I order from?](#10-discovery-which-restaurants-can-i-order-from)
11. [Deep dive: the delivery time promise](#11-deep-dive-the-delivery-time-promise)
12. [Deep dive: dispatch](#12-deep-dive-dispatch)
13. [Deep dive: conflict resolution](#13-deep-dive-conflict-resolution)
14. [Deep dive: peaks, rain and busy kitchens](#14-deep-dive-peaks-rain-and-busy-kitchens)
15. [Live tracking](#15-live-tracking)
16. [The restaurant side](#16-the-restaurant-side)
17. [The delivery partner side](#17-the-delivery-partner-side)
18. [Payments, cancellations and refunds](#18-payments-cancellations-and-refunds)
19. [Event backbone](#19-event-backbone)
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

A customer wants biryani in 30 minutes. A kitchen must cook it, and a rider must arrive exactly when it is ready. Three people who have never met must coordinate within minutes, and each of them can change their mind, lose their connection or make a mistake.

| Challenge | Why it is hard |
|---|---|
| **Three sides** | A shop has buyers and stock. Here customer, restaurant and partner each act independently |
| **Perishable** | Food gets cold. A delay of 20 minutes cannot be repaired by a retry |
| **Uncertain cooking time** | The largest unknown, and the kitchen rarely tells us the truth in time |
| **Everything moves** | Partners, traffic and weather change every minute |
| **Physical limits** | You can add servers in minutes, but not riders or stoves |
| **Hunger has a schedule** | Most orders come at lunch and dinner |

The core idea fits in one sentence:

> **Treat the order as three cooperating state machines, decide who may change what, match riders to food in small rounds every few seconds, and limit demand to what kitchens and riders can really do.**

---

## 2. Vocabulary

| Term | Meaning |
|---|---|
| **Partner** | The delivery person |
| **Serviceable** | This restaurant can deliver to this address now |
| **Prep time** | From acceptance until the food is ready |
| **Dispatch** | Choosing the partner for an order |
| **First mile / last mile** | Partner to restaurant / restaurant to customer |
| **Batching** | One partner carries several orders |
| **Promise** | The time shown to the customer |
| **Zone** | A part of a city, the unit for dispatch |
| **Utilisation** | Share of time that partners spend delivering |
| **86'd / out of stock** | A dish is no longer available |
| **RTO** | Return: the order could not be delivered |

---

## 3. Requirements

### 3.1 Functional

- **Customer:** find restaurants, order, pay, track, cancel, rate, get help
- **Restaurant:** manage menu and opening hours, accept, prepare, mark ready
- **Partner:** go online, receive offers, navigate, collect, deliver, see earnings
- **Platform:** dispatch, promises, offers, support, refunds, fraud checks
- Scheduled orders, group orders, cash on delivery

**Out of scope** (say so): grocery warehouses, table booking, advertising auctions, recipe data.

### 3.2 Non-functional

| Quality | Target |
|---|---|
| **Availability, ordering** | 99.95%, with extra care at 12-14 h and 19-22 h |
| **Restaurant list, p95** | 300 ms |
| **Place order, p95** | 1 s without payment time |
| **Assignment decision** | Within 20 s of the moment when a partner is needed |
| **Location on the map** | At most ~10 s old |
| **Promise** | 90% delivered by the promised time |
| **One order, one partner** | Always. An invariant |
| **No lost order** | A paid order is never forgotten |

For comparison, Eternal said that 90% of its orders on New Year's Eve 2026 arrived on time **(reported)**.

### 3.3 Consistency by data type

| Data | Model | Why |
|---|---|---|
| Order, assignment, payment | Strong | One truth for three people |
| Menu and dish availability | Seconds old; checked again when ordering | Read very often |
| Partner location | Latest value only, may be lost | The next one comes in 5 s |
| Ratings, popularity | Minutes to hours | Not critical |

---

## 4. Capacity estimation

### 4.1 Public reference points

| Metric | Value |
|---|---|
| Zomato, July-September 2026 | 28.0 million monthly customers, 334,000 restaurants, 736,000 delivery partners **(reported)** |
| Swiggy, same quarter | 19.8 million monthly food customers, ~265,900 restaurants **(reported)** |
| DoorDash, same quarter | 993 million orders **(reported)**, about 10.8 million a day |
| Zomato and Blinkit together, 31 December 2026 | Over 11 million orders in one day, with over 600,000 partners **(reported)** |
| Swiggy, 31 December 2026 | 1,716 *biryani* orders per minute at the peak **(reported)** |

### 4.2 Design targets

| Metric | Calculation | Result |
|---|---|---|
| Orders per day | Assumption | 6 million |
| Dinner peak | 30% of the day in 2 hours: 1.8M / 7,200 s | **250 orders/s** |
| Short burst | After a match or at midnight | 1,000/s for minutes |
| Orders in progress | 250/s x 35 min (2,100 s) | **525,000** |
| Partners online | 250 x 3,600 / 2.5 orders per hour | **360,000** |
| Location updates | 360,000 / 5 s | **72,000/s** |
| People browsing | 3M at once, a request every 20 s | 150,000/s |
| Order data | 6M x 10 KB | 60 GB/day |

### 4.3 The most important number

One partner completes about **2.5 orders an hour**. So 360,000 partners can deliver 250 orders/s, and no more.

If 1,000 orders/s arrived for a whole hour, we would need **1.44 million partners**. Our database could accept those orders easily. They would simply arrive cold, three hours late.

> **Say this in the interview:** *"250 orders a second is a small load for a database. The scarce resources are riders and kitchens, so the system must measure them and limit what it promises."*

---

## 5. The eight decisions that shape the design

| # | Decision | Why |
|---|---|---|
| 1 | **Divide everything by city.** | An order in Pune never needs a rider in Delhi. |
| 2 | **Separate states for payment, kitchen and delivery.** | They progress independently and in parallel. |
| 3 | **One authority for each transition.** | Only the kitchen knows that cooking began. |
| 4 | **Match in rounds, not one by one.** | The nearest rider for one order is often the wrong one for all. |
| 5 | **Assign late.** | A rider who waits 15 minutes at the kitchen is wasted. |
| 6 | **The optimiser proposes, the database decides.** | Plans are based on old data by the time they are ready. |
| 7 | **Promise a range that we can keep.** | Trust is worth more than an attractive number. |
| 8 | **Limit demand before the kitchen collapses.** | Overload makes *everyone* late. |

---

## 6. High-level architecture

```mermaid
flowchart TB
    C["Customer app"] --> GW["API gateway"]
    R["Restaurant tablet or POS"] --> GW
    P["Partner app"] --> GW

    subgraph BROWSE["Discovery plane"]
        SV["Serviceability"]
        SE["Search and ranking"]
        MN["Menus"]
    end

    subgraph ORDER["Order plane"]
        CT["Cart and pricing"]
        OR["Order service<br/>state machines"]
        PY["Payment"]
        KT["Kitchen service"]
    end

    subgraph LOG["Logistics plane"]
        LOC["Location ingest"]
        DS["Dispatch coordinator<br/>one per zone"]
        OPT["Optimiser workers<br/>stateless"]
        ETA["Time predictions"]
        AS["Assignments"]
    end

    GW --> SV & SE & MN
    GW --> CT --> OR
    OR --> PY
    OR <--> KT
    GW --> LOC
    OR -->|"outbox"| K[["Kafka"]]
    K --> DS
    LOC --> LIVE[("Live positions<br/>in memory")]
    LIVE --> DS
    DS <--> OPT
    DS <--> ETA
    DS --> AS
    AS --> K
    K --> TR["Tracking"] --> C
    K --> NT["Notifications"]
    K --> SUP["Support, fraud, analytics"]
    KT --> R
    AS --> P
```

| Plane | If it fails |
|---|---|
| **Discovery** | Nobody finds new food, but running orders continue |
| **Order** | No new orders. Running deliveries continue |
| **Logistics** | Orders are accepted more slowly; simple assignment as fallback |

**Protect running orders above all.** A customer who cannot order is annoyed. A customer who has paid and waits for food that nobody collects is lost.

---

## 7. Data model and storage

```mermaid
erDiagram
    CUSTOMER ||--o{ ORDERS : places
    RESTAURANT ||--|{ MENU_ITEM : offers
    RESTAURANT ||--o{ ORDERS : cooks
    ORDERS ||--|{ ORDER_ITEM : contains
    ORDERS ||--o{ ASSIGNMENT : "carried through"
    PARTNER ||--o{ ASSIGNMENT : receives
    ORDERS ||--o{ ORDER_EVENT : records
    ORDERS ||--o{ ADJUSTMENT : "corrected by"
    PARTNER ||--o{ EARNING : gets

    ORDERS {
        string order_id PK "city and shard encoded"
        string customer_id
        string restaurant_id
        string payment_state
        string kitchen_state
        string delivery_state
        string cancelled_by "null if active"
        datetime promised_at
        int version
    }
    ORDER_ITEM {
        string order_id PK
        int line PK
        string item_id
        int qty
        bigint price_paise "as ordered"
    }
    MENU_ITEM {
        string item_id PK
        string restaurant_id FK
        bigint price_paise
        bool available
        int menu_version
    }
    PARTNER {
        string partner_id PK
        string status "ONLINE, OFFLINE, PAUSED"
        int active_orders
        int max_orders
        int version
    }
    ASSIGNMENT {
        string assignment_id PK
        string order_id FK
        string partner_id FK
        string state
        datetime offer_expires_at
    }
    ORDER_EVENT {
        string event_id PK
        string order_id FK
        string actor
        string kind
        datetime happened_at
        datetime received_at
    }
    ADJUSTMENT {
        string adjustment_id PK
        string order_id FK
        string reason
        string paid_by "restaurant or platform"
        bigint amount_paise
    }
```

| Data | Store | Key |
|---|---|---|
| Orders, assignments, partner status | SQL, sharded | `city`, then `order_id` |
| Menus | Document store, cached | `restaurant_id` |
| Search | Search index by city | `restaurant_id` |
| Live positions | Memory, cell index | `partner_id`, cell |
| Position history | Column store, short retention | `order_id`, time |
| Customer's order list | View built from events | `customer_id` |

**Copy the price and name of each dish into the order.** If the menu changes tomorrow, yesterday's bill must not.

---

## 8. API design

| API | Who | Notes |
|---|---|---|
| `POST /v1/restaurants/search` | Customer | Location in the body, not in the URL |
| `GET /v1/restaurants/{id}/menu` | Customer | Versioned, cached |
| `POST /v1/quotes` | Customer | Price, fees and promise, valid a few minutes |
| `POST /v1/orders` | Customer | Quote ID and idempotency key |
| `POST /v1/orders/{id}/cancel` | Any side | Result depends on state |
| `POST /v1/kitchen/orders/{id}/accept` | Restaurant | With a prep time |
| `POST /v1/kitchen/orders/{id}/ready` | Restaurant | |
| `PUT /v1/kitchen/items/{id}/availability` | Restaurant | Effective within seconds |
| `POST /v1/partners/me/locations` | Partner | In small batches |
| `POST /v1/offers/{id}/accept` | Partner | Guarded by state and time |
| `POST /v1/assignments/{id}/events` | Partner | Event ID and time of occurrence |

| Response to an order | Meaning | App shows |
|---|---|---|
| `201` | Created | Payment |
| `409 ITEM_UNAVAILABLE` | Dish is gone | Alternatives |
| `409 QUOTE_EXPIRED` | Price or time changed | New values, ask again |
| `409 RESTAURANT_CLOSED` or `BUSY` | Not accepting | Similar restaurants |
| `422 NOT_SERVICEABLE` | Address out of reach | Nearby options |

---

## 9. The order lifecycle

### 9.1 Three states in parallel

Many designs use one list: `PLACED, ACCEPTED, ASSIGNED, READY, PICKED_UP, DELIVERED`. It fails at once: a partner may be assigned *before or after* the food is ready. So we keep separate states:

```mermaid
stateDiagram-v2
    state "Active order" as A {
        [*] --> K1
        K1: Kitchen PENDING
        K2: Kitchen ACCEPTED
        K3: Kitchen COOKING
        K4: Kitchen READY
        K5: Kitchen HANDED_OVER
        K1 --> K2
        K2 --> K3
        K3 --> K4
        K4 --> K5
        --
        [*] --> D1
        D1: Delivery UNASSIGNED
        D2: Delivery ASSIGNED
        D3: Delivery AT_RESTAURANT
        D4: Delivery PICKED_UP
        D5: Delivery AT_CUSTOMER
        D6: Delivery DELIVERED
        D1 --> D2
        D2 --> D3
        D3 --> D4
        D4 --> D5
        D5 --> D6
        D2 --> D1: Partner drops out
    }
    [*] --> A: Paid, or cash
    A --> Completed
    A --> Cancelled
    A --> Undeliverable
```

They meet at one point: **pickup**. `HANDED_OVER` and `PICKED_UP` describe the same moment, seen from two sides.

### 9.2 One order from start to end

```mermaid
sequenceDiagram
    autonumber
    actor C as Customer
    participant O as Order service
    participant R as Restaurant
    participant D as Dispatch
    actor P as Partner

    C->>O: Order, quote, idempotency key
    O->>O: Check menu, price, capacity
    C->>O: Payment succeeded
    O->>R: New order
    R-->>O: Accepted, 18 min
    O--)D: Food expected at 20.18
    Note over D: Ride to the kitchen takes 6 min. Start looking early, assign late
    D->>P: Offer: 42 rupees, 3.1 km
    P-->>D: Accept
    R->>O: Ready
    P->>O: At restaurant, then picked up
    O--)C: On the way, live map
    P->>O: Delivered, code 4821
    O--)C: Rate your order
```

---

## 10. Discovery: which restaurants can I order from?

### 10.1 Serviceability

"Within 5 km" is not enough. A restaurant is available to an address only if *all* of this is true:

- Open now, and not paused
- The **road** distance is acceptable (a river may turn 1 km into 9 km)
- There are enough partners near the restaurant
- The kitchen is not overloaded
- The food survives the journey (ice cream less than biryani)

Swiggy's engineers describe the same: in a dense city over 1,000 restaurants may be serviceable from one place, and the decision needs road access, traffic and delivery capacity, not only a radius **(reported)**.

```mermaid
flowchart LR
    A["Customer's location"] --> B["Cell ID"]
    B --> C["Restaurants for this cell<br/>computed in advance"]
    C --> D["Filter: open, busy, partners<br/>updated every ~30 s"]
    D --> E["Rank: taste, time,<br/>rating, offers"]
    E --> F["List with time range"]
```

**Precompute the slow part** (roads), and filter with the fast part (state) at request time. Calculating routes to 1,000 restaurants for every request would be impossible.

### 10.2 Ranking and fairness

Rank by likely order, delivery time and quality. Pure popularity makes famous places *too* busy, and new ones invisible. So include the kitchen's load, and give newcomers a share. Advertisements must be marked.

### 10.3 Menus

- Cached with a version. Availability of dishes is a *small separate layer* with a cache time of seconds.
- The cart is checked when opened, and again when ordering. **The menu on the screen is a hint. The order service decides.**

---

## 11. Deep dive: the delivery time promise

### 11.1 It is not a simple sum

```mermaid
gantt
    title An order with a promise of 34 minutes
    dateFormat HH:mm
    axisFormat %H:%M
    section Kitchen
    Cooking                         :a1, 20:00, 18m
    section Partner
    Finishes another order          :a2, 20:00, 12m
    Ride to the restaurant          :a3, 20:12, 6m
    Ride to the customer            :a4, 20:18, 12m
    Parking, lift, handover         :a5, 20:30, 4m
```

Cooking and the ride to the restaurant happen **at the same time**. So:

> `time = max(cooking, finding a partner + ride to the restaurant) + ride to the customer + handover`

Here: max(18, 12 + 6) + 12 + 4 = **34 minutes**.

Adding everything would give 52 minutes, and nobody would order. Forgetting the `max` is a common mistake.

### 11.2 Predicting each part

| Part | Depends on | Difficulty |
|---|---|---|
| **Cooking** | Dish, quantity, current orders, hour, this kitchen's habits | **Highest** |
| Finding a partner | Partners nearby, weather, pay | Medium |
| Rides | Road, hour, vehicle | Medium; solved by map data |
| Handover | Building, floor, gate | Underestimated: a tower block may need 8 min |

**Why is cooking time so hard?** The training data is distorted. We often know only when the *partner* collected the food, not when it was ready. If a partner arrived late, the food had been waiting, and the recorded time is too long. DoorDash has described the same problem of incomplete observations when estimating prep time **(reported)**.

Better signals: kitchens that press "ready" honestly, the partner's "food is not ready yet", sensors, or cash register data.

### 11.3 Average or safe value?

If we show the average, **half of all orders are late**. So we show a range, and internally aim at a value reached in ~90% of cases.

| Too optimistic | Too careful |
|---|---|
| Angry customers, refunds, pressure on partners | Fewer orders, customers go elsewhere |

Measure both, and adjust by city and hour.

### 11.4 After ordering

- Recalculate continuously, but **do not show every change**. Update if the difference exceeds a few minutes.
- If it will be late, say so *early* and honestly. Bad news at 20:10 is better than silence at 20:45.
- **Never derive pressure on the partner from the promise.** Delay caused by the kitchen is not the rider's fault. In India, platforms withdrew promises of 10-minute delivery in 2026 after protests and government intervention **(reported)**.

---

## 12. Deep dive: dispatch

This is the heart of the system.

### 12.1 Why not simply the nearest rider?

Two orders, two partners. Times in minutes to the restaurant:

| | Order 1 | Order 2 |
|---|---|---|
| **Asif** | 2 | 3 |
| **Bina** | 3 | 12 |

| Method | Assignment | Total |
|---|---|---|
| **Nearest first** | Order 1 to Asif (2), so Order 2 to Bina (12) | 14 |
| **Together** | Order 1 to Bina (3), Order 2 to Asif (3) | **6** |

Order 1 waits one minute more, and Order 2 nine minutes less. So we collect orders for a few seconds, and decide for all **together**.

### 12.2 A round of matching

```mermaid
sequenceDiagram
    autonumber
    participant Z as Zone coordinator
    participant W as Optimiser workers
    participant E as Predictions
    participant DB as Assignments DB
    participant P as Partners

    loop Every ~10 s
        Z->>Z: Snapshot: open orders, partners, positions
        Z->>W: Split into small areas
        W->>E: Times for each possible pair
        W->>W: Calculate the best combination
        W-->>Z: Proposals
        Z->>Z: Resolve overlaps, apply rules
        Z->>DB: Reserve partner and order, if still free
        DB-->>Z: Most succeed, some refused
        Z->>P: Send offers
        Note over Z: Refused ones are in the next round
    end
```

DoorDash described a similar split in late 2026: a stateful coordinator that validates rules, and stateless workers that solve geographic parts in parallel. Throughput rose tenfold, with over 99.96% of runs finished within 20 seconds **(reported)**.

### 12.3 What is a good match?

Each pair gets a cost. Lower is better:

| Component | Reason |
|---|---|
| Food waits | Cold food |
| Partner waits | Wasted time and pay |
| Customer's delay | Broken promise, counts strongly |
| Distance without food | Fuel, and no income |
| **How long this order has been waiting** | Otherwise distant orders are *never* chosen |
| Fairness between partners | Nobody should be idle for hours |

Hard limits: vehicle, size, cash limit, working hours, and the partner's *wish to go home*.

With costs known, this is the classic **assignment problem**, and exact algorithms solve it quickly for a zone of a few hundred:

```python
def assign(costs, skip_cost):
    """costs[order][partner] in minutes, or None if impossible.
    Returns {order: partner} with the lowest total cost. Orders may stay unassigned."""
    from scipy.optimize import linear_sum_assignment
    import numpy as np
    orders, partners = len(costs), len(costs[0]) if costs else 0
    if orders == 0:
        return {}
    table = np.full((orders, partners + orders), float(skip_cost))   # extra columns = wait
    for o in range(orders):
        for p in range(partners):
            table[o, p] = 1e9 if costs[o][p] is None else costs[o][p]
    rows, cols = linear_sum_assignment(table)
    return {int(o): int(p) for o, p in zip(rows, cols) if p < partners and table[o, p] < 1e9}
```

`skip_cost` matters: **waiting for the next round can be better** than a bad match. It rises with the age of the order, so that nobody waits forever.

### 12.4 When to assign?

| Too early | Too late |
|---|---|
| Partner waits at the kitchen | Food waits and gets cold |
| Cannot use a better partner who becomes free | Nobody may be nearby |

Aim: **the partner arrives when the food is ready.** With 18 minutes of cooking and 6 minutes of riding, the partner should start at minute 12. The kitchen's estimate is uncertain, so we may *plan* earlier and change the plan, but **offer** late.

### 12.5 Batching: two orders, one rider

```python
from itertools import permutations

def best_route(start, now, orders, travel):
    """orders: {id: (pickup, ready_at, drop, due_at)}; travel(a, b) gives minutes.
    Returns (finish_time, stops), or None if some order would be late."""
    stops = [("pickup", o) for o in orders] + [("drop", o) for o in orders]
    best = None
    for route in permutations(stops):
        if any(route.index(("drop", o)) < route.index(("pickup", o)) for o in orders):
            continue
        time, place = now, start
        for kind, o in route:
            pickup, ready_at, drop, due_at = orders[o]
            target = pickup if kind == "pickup" else drop
            time, place = time + travel(place, target), target
            if kind == "pickup":
                time = max(time, ready_at)          # wait for the food
            elif time > due_at:
                break                               # a promise would be broken
        else:
            if best is None or time < best[0]:
                best = (time, route)
    return best
```

For two or three orders, trying all sequences is fast. For more, use heuristics.

**Rules for fairness to customers:** batch only if nobody becomes late, tell them ("Your partner has one delivery before yours"), do not mix hot and frozen for long, and never batch an order that is already late.

### 12.6 Offer, accept, decline

```mermaid
stateDiagram-v2
    [*] --> OFFERED: Partner and order reserved
    OFFERED --> ACCEPTED: Within 30 s
    OFFERED --> DECLINED: Partner says no
    OFFERED --> EXPIRED: No answer
    ACCEPTED --> PICKED_UP
    ACCEPTED --> REVOKED: Cancelled, or reassigned
    ACCEPTED --> DROPPED: Partner cannot continue
    PICKED_UP --> DELIVERED
    PICKED_UP --> RESCUE: Accident or breakdown
    DECLINED --> [*]: Next round
    EXPIRED --> [*]: Next round
    DROPPED --> [*]: Next round, high priority
    RESCUE --> [*]: Support decides
```

One offer at a time, or many at once?

| | One partner | Several partners, first wins |
|---|---|---|
| Speed | Slow after refusals | Fast |
| Partner's experience | Calm | A race while riding: **dangerous** |
| Quality of match | The planned one | The quickest thumb |

**One at a time.** After several refusals, raise the pay and widen the area. Refusals are information: perhaps the restaurant always keeps people waiting.

### 12.7 Changing the plan

A kitchen is late by 15 minutes, and a better partner becomes free. Reassignment is allowed **before pickup**, if the gain is clear. Each change costs trust, so the original partner is paid for the distance already ridden.

---

## 13. Deep dive: conflict resolution

Conflicts here are about **people with different views of one order**. Neither "last writer wins" nor merging is suitable.

### 13.1 Four principles

1. **Each transition has one authority.** Nobody else can perform it.
2. **Every change is conditional**: "set to COOKING *if* ACCEPTED and not cancelled".
3. **Who acted first is decided by the order service**, not by phones.
4. **Each conflict has a known payer.** Otherwise support argues for hours.

| Transition | Authority | Why |
|---|---|---|
| Accept, cooking, ready | Restaurant | Only they can know |
| Assigned | Dispatch | Needs a view of all partners |
| Arrived, picked up | Partner, confirmed by place | They are there |
| Delivered | Partner, **with the customer's code** or a photo | Two parties agree |
| Cancelled | Any side, **within limits** | See below |

### 13.2 Two zones want the same partner

Bina stands on the border of two zones, and both coordinators choose her in the same second.

```sql
CREATE TABLE partner (
  partner_id    text PRIMARY KEY,
  status        text NOT NULL,
  active_orders int  NOT NULL DEFAULT 0,
  max_orders    int  NOT NULL DEFAULT 2,
  version       int  NOT NULL DEFAULT 0,
  CHECK (active_orders BETWEEN 0 AND max_orders)
);

CREATE TABLE assignment (
  assignment_id    text PRIMARY KEY,
  order_id         text NOT NULL,
  partner_id       text NOT NULL REFERENCES partner,
  state            text NOT NULL,
  offer_expires_at timestamptz NOT NULL
);

CREATE UNIQUE INDEX one_partner_per_order ON assignment (order_id)
 WHERE state IN ('OFFERED', 'ACCEPTED', 'PICKED_UP');

-- One transaction: reserve the partner, then create the offer
UPDATE partner
   SET active_orders = active_orders + 1, version = version + 1
 WHERE partner_id = :partner AND status = 'ONLINE'
   AND active_orders < max_orders AND version = :version_seen;
-- 0 rows: the plan is out of date. Roll back, try in the next round
INSERT INTO assignment VALUES (:assignment, :order, :partner, 'OFFERED', now() + interval '30 seconds');
```

| Guard | Prevents |
|---|---|
| `version = version_seen` | Acting on an old plan: anything about this partner has changed |
| `active_orders < max_orders` | Too many orders for one partner |
| Unique index | Two partners for one order |

**The optimiser may be wrong or late; the database may not.** That allows the optimiser to work without locks, on slightly old data.

### 13.3 Accepting at the last moment

Bina presses "accept" at second 29.9. Her message arrives at 30.4, and the order has been offered to Asif.

`UPDATE assignment SET state='ACCEPTED' WHERE assignment_id=? AND state='OFFERED'` changes nothing, so she sees "This offer has expired". To make that rare, the app's countdown ends **two seconds earlier** than the server's.

### 13.4 Customer cancels, kitchen starts cooking

```mermaid
sequenceDiagram
    autonumber
    actor C as Customer
    participant O as Order service
    actor R as Restaurant

    Note over O: Kitchen ACCEPTED
    C->>O: Cancel
    R->>O: Start cooking
    alt Cancel is first
        O-->>C: Cancelled, full refund
        O-->>R: Do not cook, order was cancelled
    else Cooking is first
        O-->>R: OK, COOKING
        O-->>C: Already being cooked. Cancel anyway for a fee?
    end
```

Both are guarded updates on the same row:

```sql
CREATE TABLE orders (
  order_id      text PRIMARY KEY,
  kitchen_state text NOT NULL,
  cancelled_by  text
);

-- Kitchen starts
UPDATE orders SET kitchen_state = 'COOKING'
 WHERE order_id = :order AND kitchen_state = 'ACCEPTED' AND cancelled_by IS NULL;

-- Customer cancels free of charge
UPDATE orders SET cancelled_by = 'CUSTOMER'
 WHERE order_id = :order AND kitchen_state IN ('PENDING', 'ACCEPTED') AND cancelled_by IS NULL;
```

Exactly one succeeds. A cook who did not see the message and cooked anyway is **paid**, because our tablet may have been slow.

### 13.5 Messages from a phone without signal

In a basement kitchen, the partner's phone is offline. Later it sends, all at once and in the wrong order: "picked up 20:18", "arrived 20:14". Meanwhile the order might even have a different partner.

```python
STEPS = ["ASSIGNED", "AT_RESTAURANT", "PICKED_UP", "AT_CUSTOMER", "DELIVERED"]

def progress(events, current_assignment):
    """events: {event_id: event}. Any arrival order and any repetition give the same result."""
    times = {}
    for e in events.values():
        if e["assignment"] != current_assignment:
            continue                                   # from a partner who was replaced
        step = e["step"]
        times[step] = min(e["at"], times.get(step, e["at"]))
    state = max(times, key=STEPS.index, default="UNASSIGNED")
    return state, times
```

- State only moves **forward**. A late "arrived" fills in a time, but does not move the order back.
- Duplicates vanish through the event ID.
- **Old assignments are ignored here but not deleted.** If the replaced partner really has the food, that is a case for support.
- Phone times are checked against server time and position, since they influence pay.

### 13.6 Who is right?

| Dispute | Evidence | Default |
|---|---|---|
| "Delivered" against "I got nothing" | Code, photo, position, call log, history | With valid code: delivered. Otherwise refund, and examine patterns |
| "Ready" against "not ready" | Partner's arrival, photo, this kitchen's history | Partner does not bear the delay |
| Missing item | Sealed bag, kitchen photo, history | Refund the item; restaurant pays after repeated cases |
| Spilled food | Photo, packaging | Refund; restaurant *or* platform, by cause |
| "Customer not reachable" | Two calls, 10 min at the address | Order closed; partner is paid |

**The customer gets a fast answer, the blame is settled later.** Do not keep a hungry person waiting while two others argue.

### 13.7 Conflict catalogue

| Conflict | Rule | Loser's outcome |
|---|---|---|
| Two partners, one order | Unique index | Offer withdrawn |
| Two orders, one free place | Version and limit | Next round |
| Accept after expiry | State no longer `OFFERED` | "Expired" |
| Customer and restaurant both cancel | First counts; the payer differs | No change |
| Cancel after pickup | Not possible by the customer; through support | Fee |
| Dish sold out after payment | Restaurant proposes, customer decides within minutes; otherwise refund of the item | Partial refund |
| Price changed while in the cart | Quote applies until it expires | New quote |
| Address changed during delivery | Allowed if near; new time and fee | Refused if too far |
| Restaurant says ready, system says cooking | Restaurant is the authority | Learn from it |
| Reassigned while the partner is collecting | Pickup first: assignment stays | Revocation refused |
| Two people of a family change one group order | Cart version; changes of different lines are merged | Show the current cart |
| Same payment arrives twice | Payment design: one order, surplus is refunded | Refund |
| Restaurant closes with open orders | Accepted orders must be completed or cancelled one by one | Restaurant pays for cancellations |

---

## 14. Deep dive: peaks, rain and busy kitchens

On New Year's Eve at 20:00, or when rain starts, **demand rises while supply falls**: people do not want to go out, and neither do partners.

### 14.1 A spiral

```mermaid
flowchart LR
    A["Too many orders"] --> B["Kitchens are late"]
    B --> C["Partners wait<br/>at restaurants"]
    C --> D["Fewer partners free"]
    D --> E["Deliveries are late"]
    E --> F["Cancellations,<br/>support calls"]
    F --> G["Food and trips wasted"]
    G --> D
```

Beyond a certain point, **accepting more orders means delivering fewer.** So the task is to stay before that point.

### 14.2 Levers, from mild to strong

| Level | For customers | For partners and kitchens |
|---|---|---|
| 1 | Longer, honest times | Forecasts: "Busy from 19:00 in Koramangala" |
| 2 | Nearer restaurants first | Higher pay per order |
| 3 | Smaller delivery radius | More batching |
| 4 | Additional fee, shown clearly | Kitchens are throttled individually |
| 5 | "Not accepting orders for 15 min" | Only running orders |

These are decided **per zone**, every 1-2 minutes, from one number: `orders waiting / partners available`. To avoid jumping back and forth, a level has different thresholds for switching on and off.

### 14.3 The kitchen's limit

A kitchen that can cook 20 orders in 10 minutes should not receive 60. Each has a limit per time window, learned from its history:

- Below 70%: normal.
- 70-100%: longer times shown, lower in the list.
- Above: paused for new orders, for a few minutes.

Without that, a popular restaurant with an offer destroys its own evening.

### 14.4 The technical peak

| Area | Measure |
|---|---|
| Restaurant list | Cached by cell for ~30 s; personal order calculated afterwards |
| Orders | Few. Prepare the database, no need for a queue |
| Payment | Several providers, limits by bank, cash as an alternative |
| Dispatch | Smaller zones, shorter calculation, simpler method when late |
| Location | Update interval from 5 to 10 s |
| Notifications | Order updates before advertising |

**Do not send "50% off" to ten million people at 19:55.** Promotions should *shift* demand to 18:00, not increase the peak.

### 14.5 Known and unknown peaks

New Year's Eve and cricket finals are known: simulate, hire, prepare, freeze changes. Rain is known 30 minutes ahead through weather data. A sudden failure of a competitor is not known, so the automatic levers must work without people.

---

## 15. Live tracking

```mermaid
flowchart LR
    P["Partner app<br/>every 5 s"] --> I["Ingest"]
    I --> L[("Latest position<br/>in memory")]
    I --> K[["Kafka"]]
    L --> D["Dispatch"]
    K --> T["Tracking service<br/>snap to road, smooth"]
    T -->|"only to this order's customer"| W["WebSocket or push"]
    W --> C["Map, moving smoothly"]
    K --> H[("History<br/>short retention")]
```

- **One sender, one or two receivers.** So fan-out is trivial, unlike in a live stream.
- Only the latest position matters. If one is lost, do nothing.
- **Less frequent when nobody looks.** Updates to the customer stop when the app is in the background; then a notification at important moments is enough.
- Between updates the app moves the symbol along the route.
- With batching, the map must not reveal the other customer's address. Show "One stop before you".
- Tracking begins at assignment and **ends at delivery**. The customer may not see where the partner goes next.

---

## 16. The restaurant side

Technically the weakest link: a cheap tablet, kitchen noise, steam, poor Wi-Fi.

| Problem | Solution |
|---|---|
| Nobody sees the order | Loud sound until accepted, a call after ~90 s, cancellation with refund after ~5 min |
| Tablet offline | Detected by heartbeat within 30 s: no new orders, call for open ones |
| Order received twice | Order number; the tablet shows each once |
| Has its own POS | Integration with the same states, and a fallback to the tablet |
| "Ready" pressed too early | Compare with waiting times of partners; adjust predictions for this kitchen |
| Dish sold out | One touch, effective in seconds; automatically available again tomorrow |
| Last 10 portions | Counter with a guarded update, as with any limited stock |

**Acceptance:** automatic for reliable kitchens (fast), manual for others.

**Changes of menu** are checked: a price of ₹30 instead of ₹300 is stopped before it goes live.

---

## 17. The delivery partner side

- **Design for a cheap phone, sunlight, gloves and one hand.** Few, large buttons. No decisions while riding.
- **Battery and data:** position from the system service, batches, small maps.
- **Works offline:** address, route and phone number are loaded in advance. Events are saved and sent later.
- **Show pay before accepting**, with distance. Waiting time and extra distance are paid.
- **Phone numbers are masked** in both directions, and expire after delivery.
- **Safety:** emergency button, accident detection, no faster target than traffic rules allow, pauses, and heat and storm rules.
- **Explain decisions.** Why did I receive no orders? Why was I blocked? A person must review a block. India's Karnataka state law on platform workers contains rules on algorithmic transparency and protection against arbitrary termination **(reported)**.

---

## 18. Payments, cancellations and refunds

Payments follow your payment system design: save first, timeouts mean *unknown*, idempotency, ledger. Special to food:

### 18.1 One payment, many receivers

| ₹ | Customer pays 540 |
|---|---|
| Food | 400 |
| Packaging | 20 |
| Delivery and platform fee | 60 |
| Taxes | 30 |
| Tip | 30 |

The restaurant receives food and packaging minus commission, the partner receives pay plus **the whole tip**, and taxes go to the authorities. These are ledger entries whose sum is zero. Payouts are made daily or weekly, and partners can often withdraw at once.

### 18.2 Who pays for a cancellation?

| Cancelled by | Before cooking | While cooking | After pickup |
|---|---|---|---|
| **Customer** | Full refund | Pays for the food | Pays everything |
| **Restaurant** | Full refund, mark for the restaurant | Full refund, restaurant bears it | Impossible |
| **No partner found** | Full refund | Full refund, **platform pays the restaurant** | Impossible |
| **Accident** | - | - | Full refund or new order, platform pays everybody |

The **partner is always paid** for the distance already ridden, whoever cancelled.

### 18.3 Cash on delivery

The partner now holds company money. Set a limit per partner, above which only prepaid orders follow until the cash is deposited. Customers with repeated refusals lose cash as an option.

### 18.4 Refunds

Small and plausible: automatic, within seconds. Otherwise a person decides. A customer who reports missing food every week is a fraud case. A restaurant with many such reports is a quality case. **The same data answers both.**

---

## 19. Event backbone

| Topic | Key | Consumers |
|---|---|---|
| `order-events` | `order_id` | Dispatch, notifications, support, analytics |
| `kitchen-events` | `restaurant_id` | Predictions, kitchen limits |
| `assignment-events` | `order_id` | Tracking, pay |
| `locations` | `partner_id` | Tracking, history |
| `menu-changes` | `restaurant_id` | Search, cache |

- Orders and events are written in **one transaction** (outbox). A paid order that dispatch never hears about would be the worst failure.
- **Plus a watchdog:** every minute, a job finds orders that have not moved for too long, and repairs them or calls a person. Events can be lost through mistakes; hungry customers cannot wait for the cause to be found.
- Location data runs on its own cluster, so that its volume never delays orders.

---

## 20. Scalability and multi-region

```mermaid
flowchart TB
    G["Gateway<br/>which city?"] --> C1 & C2 & C3
    subgraph C1["Cell: Mumbai"]
        O1["Orders"] --- D1["Dispatch: 40 zones"]
        O1 --- DB1[("Database")]
    end
    subgraph C2["Cell: Bengaluru"]
        O2["Orders"] --- D2["Dispatch: 35 zones"]
        O2 --- DB2[("Database")]
    end
    subgraph C3["Cell: 60 small cities"]
        O3["Orders"] --- D3["Dispatch: 90 zones"]
        O3 --- DB3[("Database")]
    end
    C1 & C2 & C3 --> SH["Shared: accounts, payment,<br/>menus, search"]
```

- **City cells are the natural division.** A failure in Mumbai does not disturb Bengaluru. New versions start in a small city.
- **Dispatch grows with the square of the zone** (every order with every partner). So divide cities into zones of a few hundred partners, and consider only the nearest ~20 for each order.
- **Borders of zones** must overlap, or a partner 200 m away would not be found. Overlap creates the conflict in 13.2, which the database resolves.
- **One coordinator per zone,** with a lease and epoch. If it fails, another loads the state from the database and continues. At worst one round of 10 s is lost.
- **Regions:** each city has a home region with a synchronous copy in other zones, and an asynchronous copy elsewhere. After a region failure, compare orders with payments and **ask the partner apps**, which know what they are carrying.

---

## 21. Fault tolerance and graceful degradation

| Failure | What people notice | Response |
|---|---|---|
| Optimiser too slow or down | Slightly worse matches | Nearest free partner, simple rules |
| Coordinator of a zone dies | Up to ~20 s delay | Another takes over |
| Prediction models down | Less exact times | Averages per restaurant and hour |
| Location stream down | Map frozen | Dispatch uses last known cells; partners still work |
| Maps provider down | No routes | Second provider, straight distance x 1.4 |
| Order database primary lost | Seconds of errors | Standby; same idempotency key |
| Kafka down | Delayed updates | Outbox; dispatch reads open orders directly from the database |
| Payment provider down | One method missing | Others, or cash |
| SMS or calls down | Codes do not arrive | Code visible in the app |
| Restaurant offline | Order not seen | Call, otherwise refund |
| Partner app offline | No events | Position by customer or call; events arrive later |
| Whole city cell lost | City cannot order | Running orders are printed in the app: partners finish them |

**Switch off in this order:** recommendations, ratings, map animation, exact predictions, new orders in overloaded zones. **Last:** running orders, and the emergency button.

---

## 22. Cross-cutting concerns

### 22.1 Security and fraud

| Concern | Approach |
|---|---|
| **Faked position** | Compare with network, speed, sensors; impossible jumps |
| **Partner marks as delivered, keeps the food** | Customer's code, photo, place |
| **Fake orders between friends for bonuses** | Graph of accounts, devices, addresses |
| **Constant refund claims** | History, limits, photos |
| **Coupon abuse with many accounts** | Device, address, payment method |
| **Shared partner account** | Occasional selfie check, with an alternative for errors |
| **Access to others' orders** | Ownership checked in every service |
| **Support staff** | See only what the case needs; each access is logged |

Common base: TLS, mTLS between services, short tokens, secrets in a vault, rate limits by account and device.

### 22.2 Privacy

- An address, a phone number and daily habits are very sensitive. **Partners see the address only during the order.** Afterwards only the area remains.
- Masked numbers, no names on receipts beyond the first.
- Position history of partners: short retention, and only during work.
- Order history reveals religion, illness, family. Strict purpose limits.
- GDPR, India's DPDP Act: consent, export, deletion. Tax records remain as the law requires.

### 22.3 Law and food safety

- Restaurants need a valid food licence, shown in the app. Ingredients, allergens, vegetarian marks.
- **Allergies:** information comes from the restaurant; say so, and pass on notes clearly.
- Alcohol: age check at delivery, zones and hours.
- **Platform workers:** India's Social Security Code recognises them, and several states have their own laws. Karnataka ordered platforms in February 2026 to pay a welfare fee on payouts **(reported)**. Keep such rules configurable by state, and ask a legal team for the current position.

### 22.4 Observability

| Type | Metrics |
|---|---|
| **Correctness** (must be 0) | Orders with two partners, paid orders without progress for over 5 min |
| **Customer** | On time, promise against reality, cancellations, food complaints |
| **Partner** | Waiting time, pay per hour, distance without food, accidents |
| **Kitchen** | Acceptance time, error of prep estimates |
| **Dispatch** | Duration of a round, refused reservations, orders waiting, offers per order |
| **Technical** | Latency, errors, age of positions |

**Always by zone and hour.** 95% on time in a country can mean 40% in one zone tonight. Trace each order from tap to doorbell, with *both* technical and physical times.

### 22.5 Deployment and experiments

- No changes from 11:30 to 14:30 and from 18:30 to 23:00.
- City by city, beginning with a small one.
- Old partner apps remain in use for months on cheap phones. Keep interfaces compatible.
- **Experiments in dispatch cannot divide by customer.** Both groups share the same partners, so a better group takes them from the other. Instead, change the *whole zone* in alternating time windows (switchback). DoorDash reports using shadow traffic, and then switchback experiments, for its new dispatch **(reported)**.

### 22.6 Machine learning

Many parts use predictions. Each needs: a simple fallback, data as it was at decision time, monitoring by city, and protection against loops. **Example of a loop:** a kitchen gets long times, receives fewer orders, becomes fast, gets short times, and is flooded.

### 22.7 Time

Order of events is decided by the order service. Phone times are kept as additional information. Opening hours are local, and **may pass midnight**: 18:00 to 02:00 belongs to the previous day.

### 22.8 Accessibility and language

Regional languages for partners and kitchens, voice output, large text, screen readers, symbols beside colours, options for deaf partners and customers (messages instead of calls).

### 22.9 Cost

Map requests and messages are large items. Calculate routes only for the nearest candidates, store distances between cells, and send push instead of SMS. Measure **technical cost per order**: margins are only a few rupees.

---

## 23. Edge case catalogue

### 23.1 Ordering

| # | Case | Handling |
|---|---|---|
| 1 | Double tap | Idempotency key |
| 2 | Cart with two restaurants | Two orders, or replace the cart |
| 3 | Restaurant closes in 5 min | Accept only if it can be cooked before |
| 4 | Address pin in a lake | Check against buildings, ask |
| 5 | Two addresses with the same name | Show the map before paying |
| 6 | Dish sold out while paying | Refund or replacement |
| 7 | Scheduled for 20:00 | Released to the kitchen by prep time, not immediately |
| 8 | Order for somebody else | Recipient's number for code and calls |
| 9 | Order of 60 meals | Special process, several partners or a car |
| 10 | Payment succeeds after expiry | Refund, as in the payment design |

### 23.2 Kitchen and dispatch

| # | Case | Handling |
|---|---|---|
| 11 | Nobody accepts | Reminder, call, cancel |
| 12 | Food ready after 5 instead of 20 min | Dispatch at once, higher priority |
| 13 | Food takes 50 instead of 20 min | Partner released or paid for waiting; inform the customer |
| 14 | No partner for 15 min | More pay, wider area, then offer cancellation |
| 15 | All partners decline | Examine restaurant or area |
| 16 | Partner assigned, does not move | Ask after 3 min, reassign after 5 |
| 17 | Wrong bag collected | Code on the bag must match; otherwise support |
| 18 | Partner's phone dies after pickup | Customer calls support; position from before; pay is kept |
| 19 | Accident | Emergency process first, then a new order |
| 20 | Two restaurants in one building | Entry instructions, learned from earlier trips |

### 23.3 Delivery

| # | Case | Handling |
|---|---|---|
| 21 | Customer does not answer | Two calls, 10 min, then close |
| 22 | Guard does not let the partner in | Handover at the gate, learn for next time |
| 23 | Customer moves 3 km | New fee and time, or refuse |
| 24 | Wrong order delivered | Refund or new one; do not collect the food |
| 25 | Code does not work | Photo and place as an alternative |
| 26 | Customer has no change | Credit in the app |
| 27 | Road is flooded | Close the area, reroute, inform |
| 28 | Strike of partners | Reduce area honestly, no false promises |
| 29 | Partner wants to end the shift | No new offers after the current order |
| 30 | Customer asks for contactless delivery | Photo at the door, then notify |

---

## 24. Testing

| Test | What it proves |
|---|---|
| **City simulator** | Replays a real evening with changed rules. **The most important tool** |
| **Matching quality** | Comparison with an exact solution on small cases |
| **Race tests** | 1,000 zones want one partner: exactly one succeeds |
| **Events in any order** | The same final state |
| **Cancellation at every step** | Right refund, right payer, partner paid |
| **Failure at dinner** | Stop the optimiser, a coordinator, the predictions |
| **Shadow mode** | New dispatch calculates, the old one decides |
| **Bad phones** | Offline, weak battery, wrong clock |
| **Real trips** | Employees deliver. Nothing else shows so much |

---

## 25. Trade-offs summary

| Decision | Chosen | Rejected | Cost we accept |
|---|---|---|---|
| Order state | Three parallel | One list | More combinations |
| Matching | Rounds of ~10 s | Immediately, nearest | Some seconds of delay |
| Time of assignment | Late | At order | Risk that nobody is near |
| Offers | One at a time | First wins | Slower after refusals |
| Conflict in dispatch | Optimistic, database decides | Locks | Some plans are refused |
| Promise | ~90% safe | Average | Looks slower than competitors |
| Peak | Limit demand | Accept everything | Lost orders this evening |
| Division | By city | By customer | Large cities need more care |
| Batching | Only if nobody is late | Always | Higher cost per order |
| Disputes | Refund first, settle later | Settle first | Some fraud |

---

## 26. Interview questions and answers

### 26.1 Using 45 minutes well

| Minutes | Focus |
|---|---|
| 0-5 | Requirements. Ask: own riders? which region? batching? scheduled orders? |
| 5-9 | Estimates, ending with "riders are the limit, not servers" |
| 9-15 | Diagram with three planes, divided by city |
| 15-22 | Order states and the time promise |
| 22-32 | Dispatch |
| 32-39 | Conflicts and peaks |
| 39-45 | Failures, trade-offs |

### 26.2 Basics

**Q1. How does this differ from ride hailing?**
There is a third side. A ride starts when driver and passenger meet, but here the kitchen needs an uncertain time. The nearest rider now is not necessarily the right one in 18 minutes. Also, several orders can be combined, and food gets cold.

**Q2. What limits the system?**
Riders and kitchens. 250 orders a second is easy for a database, but needs about 360,000 riders at 2.5 orders an hour. So I measure physical capacity, and limit demand by zone.

**Q3. Why several states instead of one?**
Cooking and delivery run in parallel. A partner may be assigned before or after the food is ready. One list would need every combination. Three small state machines that meet at pickup are clearer.

**Q4. How do you divide the data?**
By city. Customer, restaurant and partner of one order are always in the same city, so transactions stay local. Failures and releases are also limited to a city. Large cities are divided further into zones for dispatch.

### 26.3 Discovery and promise

**Q5. How do you find restaurants that can deliver to me?**
I convert the location into a cell, and read a list computed in advance from road distances. Then I filter by opening, kitchen load and partners, which change every half minute. Calculating routes to 1,000 restaurants per request would be too slow.

**Q6. How do you calculate the delivery time?**
The larger of cooking time and partner arrival, plus the ride and the handover. Not the sum, because cooking and the first ride overlap. I show a value reached in about 90% of cases, not the average.

**Q7. Why is the cooking time difficult?**
It depends on the load of the kitchen, and the true value is rarely recorded. Often I only know when the partner picked the food up. If they came late, the record is too long. So I correct for it and collect better signals.

**Q8. The order will be late. When do you tell the customer?**
As soon as the forecast is clear, with a new time and a reason. Small changes are not shown. Honest early information reduces support calls and cancellations.

### 26.4 Dispatch

**Q9. Why not assign the nearest partner?**
It is best for one order, but not for all. In my example, the nearest-first method takes 14 minutes in total, and a joint decision 6. So I collect orders for about ten seconds and solve an assignment problem.

**Q10. What does the cost contain?**
Waiting of food and partner, expected delay, distance without food, and the age of the order, so that none is neglected. Hard limits such as vehicle or cash are not costs but exclusions.

**Q11. When do you assign?**
So that the partner arrives when the food is ready. Too early wastes the partner's time, too late lets food get cold. I plan early, but send the offer late.

**Q12. How do you scale the matching?**
By zone, considering only the nearest 20 or so partners per order. Workers without state calculate parts in parallel, and a coordinator combines them. If time runs out, a simple rule decides.

**Q13. When may one partner carry two orders?**
If the best route delivers both in time. For two or three orders, I try all sequences, with pickup before delivery. An order that is already late is never combined.

**Q14. Do you offer an order to several partners at once?**
No. It would be faster, but turns riding into a race with the phone. I offer to one, for 30 seconds. After refusals I raise the pay or widen the area.

### 26.5 Conflict resolution

**Q15. Two zones choose the same partner.**
Plans are only proposals. The database reserves the partner if the version is unchanged and a place is free. One update succeeds, the other changes nothing, and its order returns to the next round.

**Q16. The partner accepts exactly when the offer expires.**
The update requires the state `OFFERED`. If it has expired, the partner sees that. The app's countdown ends two seconds earlier, so it is rare.

**Q17. The customer cancels while the kitchen begins.**
Both are conditional updates on the same row, and exactly one succeeds. If cooking was first, the customer may still cancel, for a fee. If the kitchen cooked because our message was late, we pay.

**Q18. A phone was offline and sends old events.**
Events have IDs, times and the assignment. State only moves forward, so a late "arrived" adds a time without moving the order back. Events from a replaced partner do not change the order, but are kept for support.

**Q19. The partner says delivered, the customer says no.**
I look at the code, photo, position and calls. Without a valid code, the customer is refunded at once, and patterns for both are examined later. A quick answer matters more than perfect justice in one case.

**Q20. Why not last-writer-wins?**
The parties describe different facts and have different rights. A customer's late "cancel" must not overwrite "picked up". So each transition has one authority and a condition.

### 26.6 Peaks

**Q21. It starts raining at 19:30. What happens?**
Demand rises and partners become fewer. By zone, I lengthen times, prefer nearby restaurants, raise pay, reduce the radius and finally pause. The order of these steps is fixed in advance, and works automatically.

**Q22. Why refuse orders? That loses money.**
Beyond capacity, every further order delays all others. Partners wait at kitchens, food is wasted, and refunds follow. Fewer accepted orders can mean more delivered ones.

**Q23. How do you protect a popular restaurant?**
With a limit per time window, learned from history. Near the limit it gets longer times and a lower position, above it a pause of some minutes. Otherwise its success would ruin the evening.

**Q24. New Year's Eve: what do you prepare?**
Forecasts by zone, bonuses for partners in advance, load tests, frozen changes, limits for kitchens, several payment providers. Advertising is moved to earlier hours.

### 26.7 Reliability

**Q25. The optimiser fails at 20:00.**
The coordinator uses a simple rule: nearest free partner, oldest order first. The quality falls, but deliveries continue. This mode is tested regularly.

**Q26. How do you make sure that no paid order is forgotten?**
Order and event are saved in one transaction. In addition, a watchdog searches every minute for orders without progress. The second works even if the first has an error.

**Q27. Kafka fails.**
Orders are still saved, and events follow later from the outbox. Dispatch can read open orders directly from the database, at lower speed.

**Q28. A whole region fails.**
Cities are moved to a copy. Seconds of data may be missing, so I compare with payments and ask the partner apps what they carry. Partners finish running orders with data on the phone.

### 26.8 Cross-cutting and judgement

**Q29. How do you test a new dispatch algorithm?**
First in a simulator with real evenings, then in shadow mode, then as a switchback: the whole zone alternates between old and new by time. Dividing customers would be wrong, as both groups compete for the same partners.

**Q30. How do you detect faked positions?**
Impossible speed, missing sensor movement, differences from the network, and identical tracks on several phones. One signal is not enough for a punishment, since GPS makes mistakes. A person reviews blocks.

**Q31. How do you treat partners fairly?**
Pay is shown before accepting, waiting is paid, delays by kitchens do not count against them, and idle time is part of the matching cost. Decisions can be explained and appealed. Partly this is law, and it also keeps partners.

**Q32. Which metrics do you show first?**
On-time share by zone, paid orders without progress, orders waiting per partner, and the duration of a dispatch round. The national average hides local problems.

**Q33. How would you build this for one city as a startup?**
One application, PostgreSQL with PostGIS, Redis for positions, assignment by a person or the nearest partner. I would keep guarded transitions, the watchdog and honest times. Optimisation pays only with many orders per zone.

**Q34. What is the weakest part of your design?**
The prep time. Everything depends on it, and it comes from a busy cook with a tablet. I would invest in better signals before better algorithms. The second is the dependence on phones of partners in poor networks.

**Q35. What would you do differently for groceries in 10 to 20 minutes?**
Own small warehouses replace kitchens, so stock must be exact and prep time is predictable. Partners wait there, and dispatch becomes simple. The difficulty moves to inventory and the location of stores.

### 26.9 Common mistakes

- One status list for everything.
- Adding cooking time and ride time.
- Always the nearest partner.
- Assigning at the moment of ordering.
- Locking partners while the optimiser calculates.
- Seeing the peak only as a server problem.
- Forgetting the restaurant's tablet.
- Showing the average time.
- No answer to "who pays?".

### 26.10 One-minute summary to close with

> "Three parties share one order, so I use three state machines, with one authority for each transition and conditional updates. Everything is divided by city. The promise is the larger of cooking and partner arrival, plus the ride, at a value we keep nine times out of ten. Dispatch collects orders for some seconds and solves the matching together, then offers late, so that rider and food meet. Plans are proposals, and the database refuses outdated ones. The true limits are riders and kitchens, so in rain or on New Year's Eve I reduce demand by zone before everyone is late. If the optimiser fails, a simple rule continues, and a watchdog makes sure that no paid order is forgotten."

---

## 27. Sources

- New Year's Eve 2026, Eternal: over 11 million orders, 600,000 partners, 90% on time: [The Pioneer](https://dailypioneer.com/business/quick-commerce-food-delivery-platforms-clock-record-orders-as-india-rings-in-2027)
- 1,716 biryani orders per minute on Swiggy: [Business Standard](https://www.business-standard.com/industry/news/india-rings-in-2027-with-record-food-orders-celebratory-qcom-purchases-127010100856_1.html)
- Zomato customers, restaurants and partners, July-September 2026: [Zepio, from Eternal's letter](https://zepio.io/blog/online-food-delivery-statistics-india)
- Swiggy figures for the same quarter: [Swiggy shareholder letter (PDF)](https://www.swiggy.com/corporate/wp-content/uploads/2026/10/Q2-FY2027-Shareholder-letter.pdf)
- DoorDash, 993 million orders: [SEC filing](https://www.sec.gov/Archives/edgar/data/0001792789/000179278926000062/proddashex991-pressrelease.htm)
- DoorDash dispatch: coordinator, workers, shadow and switchback tests: [InfoQ, November 2026](https://infoq.com/news/2026/11/doordash-dispatch-redesign)
- Prep time with incomplete observations, and dispatch goals: [DoorDash blog](https://careersatdoordash.com/?p=5342)
- Serviceability at Swiggy: [Swiggy Bytes](https://bytes.swiggy.com/engineering-challenges-at-swiggy-430dea6c86a3)
- Withdrawal of the 10-minute promise: [Nikkei Asia, via Trilegal (PDF)](https://trilegal.com/wp-content/uploads/2026/01/For-Indias-gig-workers-Modi-reforms-skip-rights-protections-Nikkei-Asia-1.pdf)
- Karnataka welfare fee order: [The News Minute](https://www.thenewsminute.com/amp/story/karnataka/karnataka-directs-gig-platforms-to-pay-mandatory-welfare-fee-as-per-gig-workers-act)
- Karnataka rules on transparency and termination: [DLA Piper](https://knowledge.dlapiper.com/dlapiperknowledge/globalemploymentlatestdevelopments/2025/karnatakas-new-platform-based-gig-worker-protection)
- Status of platform workers in India: [TechCrunch](https://techcrunch.com/2025/11/24/indias-gig-workers-win-legal-status-but-access-to-social-security-remains-elusive)

All other numbers, thresholds and technology choices are assumptions made for this design.
