# Big Billion Days: Flash Sale E-commerce System Design (HLD)

A complete high-level design for an Indian e-commerce mega sale: the kind where millions of people open the app in the same minute to buy a limited number of discounted phones.

> **What this is.** An interview-ready reference design. It is *not* a description of Flipkart's internal architecture. Numbers marked **(reported)** come from the public sources in section 24. Everything else is a design assumption you should state aloud in an interview.

## Contents

1. [The problem in one minute](#1-the-problem-in-one-minute)
2. [Requirements](#2-requirements)
3. [Capacity estimation](#3-capacity-estimation)
4. [The six decisions that shape the design](#4-the-six-decisions-that-shape-the-design)
5. [High-level architecture](#5-high-level-architecture)
6. [Data model and storage choices](#6-data-model-and-storage-choices)
7. [API design](#7-api-design)
8. [Deep dive: sale opening and the read path](#8-deep-dive-sale-opening-and-the-read-path)
9. [Deep dive: waiting room and admission control](#9-deep-dive-waiting-room-and-admission-control)
10. [Deep dive: inventory without overselling](#10-deep-dive-inventory-without-overselling)
11. [Deep dive: checkout saga](#11-deep-dive-checkout-saga)
12. [Deep dive: payments](#12-deep-dive-payments)
13. [Deep dive: pricing, offers and coupons](#13-deep-dive-pricing-offers-and-coupons)
14. [Deep dive: search, cart and recommendations](#14-deep-dive-search-cart-and-recommendations)
15. [Post-order: fulfilment, returns, notifications](#15-post-order-fulfilment-returns-notifications)
16. [Event backbone](#16-event-backbone)
17. [Scalability and multi-region](#17-scalability-and-multi-region)
18. [Fault tolerance and graceful degradation](#18-fault-tolerance-and-graceful-degradation)
19. [Cross-cutting concerns](#19-cross-cutting-concerns)
20. [Edge case catalogue](#20-edge-case-catalogue)
21. [Sale readiness and day-of operations](#21-sale-readiness-and-day-of-operations)
22. [Trade-offs summary](#22-trade-offs-summary)
23. [Interview questions and answers](#23-interview-questions-and-answers)
24. [Sources](#24-sources)

---

## 1. The problem in one minute

A normal e-commerce site has smooth, predictable traffic. A mega sale breaks that in four ways:

| Challenge | Why it is hard |
|---|---|
| **Vertical spike** | Traffic jumps many times over within seconds of the sale opening. Autoscaling reacts in minutes, so it is too slow. |
| **Extreme skew** | A few deal products receive most of the demand. Adding servers does not help when everyone wants the same database row. |
| **Scarcity plus money** | 500,000 people want 50,000 phones. Selling 50,001 is a broken promise; selling 49,000 is lost revenue. |
| **External dependencies** | Banks, UPI and couriers are also at peak, and you do not control them. |

The strategy is a funnel. **Each layer absorbs traffic so the next, more expensive layer sees far less.**

```mermaid
flowchart TD
    A["10M concurrent users"] --> B["Edge: 2M requests/s"]
    B -->|"~85% served by CDN and edge cache"| C["Origin services: 300K requests/s"]
    C -->|"~95% of reads served by app and Redis cache"| D["Read databases: ~15K reads/s"]
    B -->|"Waiting room admits a controlled rate"| E["Checkout entry: 20K users/s"]
    E -->|"~50% place an order"| F["Orders: 10K/s"]
    F --> G["Payments: external providers"]
```

---

## 2. Requirements

### 2.1 Functional

| Area | In scope |
|---|---|
| **Discovery** | Home page, search, category browsing, product detail page (PDP), recommendations |
| **Sale mechanics** | Scheduled deals, early access for members, limited-quantity deals, per-customer limits |
| **Cart and checkout** | Cart, address and delivery promise, coupons, bank offers, order placement |
| **Payments** | UPI, cards, net banking, wallet, EMI, cash on delivery (COD), refunds |
| **Orders** | Tracking, cancellation, returns, multi-seller split shipments |
| **Sellers and operations** | Stock and price upload, deal configuration, kill switches |

**Out of scope** (say this in the interview): seller onboarding, ad auctions, warehouse robotics, ML model training.

### 2.2 Non-functional

| Quality | Target | Notes |
|---|---|---|
| **Browse availability** | 99.9% | May serve slightly stale data |
| **Checkout availability** | 99.95% | Over a 10-day sale this allows only ~7 minutes of downtime |
| **Latency, p99** | Cached PDP 200 ms, search 400 ms, place order 1 s | Place order excludes time the user spends paying |
| **Consistency** | Strong for stock, orders, payments; eventual elsewhere | See section 4 |
| **Durability** | No confirmed order lost on a node or zone failure (RPO 0) | Region loss: RPO up to 5 s, then reconcile |
| **Recovery time** | Zone: under 30 s. Region: under 5 min | |
| **Overselling** | Never by design in normal operation | Region failover is the one bounded exception (section 17.3) |
| **Fairness** | Bots must not take the deals | |

### 2.3 The key insight: different paths, different guarantees

```mermaid
flowchart LR
    subgraph AP["Browse path: availability first"]
        H["Home"] --- S["Search"] --- P["Product page"] --- R["Recommendations"]
    end
    subgraph CP["Money path: consistency first"]
        I["Stock reservation"] --- O["Order"] --- Y["Payment"] --- L["Ledger"]
    end
    AP -->|"Add to cart, then checkout"| CP
```

If browsing shows "in stock" for two seconds too long, nobody is harmed. If checkout does, you have oversold. **CAP choices are made per path, not per system.**

---

## 3. Capacity estimation

### 3.1 Public reference points

| Metric | Value |
|---|---|
| Concurrent users in the opening hour, 2026 | 6.3 million **(reported)** |
| Requests at sale open | 1.5 million per second **(reported)** |
| Order rate Flipkart said it was preparing for | Over 2,000 per second **(reported)** |
| Visits in the first 48 hours, 2025 | 606 million **(reported)** |
| Shipments fulfilled in one day, 2025 | Over 7.3 million **(reported)** |

### 3.2 Design targets

We design above the reported peaks, because running out of headroom is worse than some idle capacity.

| Metric | Target | Reasoning |
|---|---|---|
| Concurrent users | 10M | ~1.6x reported |
| Edge requests | 2M/s | ~1.3x reported |
| Order burst | 10K/s for 5 minutes | 5x reported, because checkout is where failure costs most |
| Orders on peak day | 15M | ~2x reported daily shipments |

### 3.3 Back-of-envelope maths

**Origin traffic**
2M/s x (1 - 0.85 edge offload) = **300K requests/s**

**Order writes**
10K orders/s x ~8 rows (order, 2 items, address, payment, outbox, history) = **80K row writes/s**
At a safe ~4K row writes/s per shard, that needs 20 shards. We provision **64 physical shards** (1,024 logical) for headroom and skew.

**Order storage**
15M orders x 5 KB = 75 GB/day; x 3 replicas = 225 GB/day; x 10 days = **~2.3 TB**. Storage is easy. Write rate and contention are the hard parts.

**Stock reservations**
10K orders/s x 2 items = **20K reservations/s** that succeed, plus far more attempts on hot deals.

**Cart**
10M users x 1 operation/minute = **~170K operations/s**

**Clickstream**
10M users x 1 event/5 s = 2M events/s x 500 bytes = **1 GB/s**
At ~10 MB/s per Kafka partition that is 100 partitions; provision 200.

**Bandwidth**
API: 2M/s x 10 KB = 20 GB/s = **160 Gbps**
Images: ~1M/s x 40 KB = 40 GB/s = **320 Gbps**, almost entirely from the CDN

> **Interview tip:** finish with the conclusion, not the arithmetic. *"Storage is small. The difficulty is a 2M/s read spike and a few extremely hot stock rows, so I will spend my time there."*

---

## 4. The six decisions that shape the design

| # | Decision | Why |
|---|---|---|
| 1 | **Scale up before the sale.** Autoscaling is only a safety net. | A spike in seconds beats any reactive scaler. |
| 2 | **Control admission to checkout** with a waiting room. | A known rate you can serve beats an unknown rate that takes everything down. |
| 3 | **Redis protects the stock database; it does not own stock.** | Redis replicates asynchronously, so a failover can forget decrements. The database is the authority. |
| 4 | **Reserve stock at "Place order", before payment.** | Reserving at add-to-cart lets people hoard. Reserving after payment means taking money for stock you lack. |
| 5 | **Use a saga, not a distributed transaction.** | Two-phase commit across services and a bank is slow and blocks on failure. |
| 6 | **Decide in advance what to switch off.** | Under stress, recommendations go first and checkout goes last. |

---

## 5. High-level architecture

```mermaid
flowchart TB
    U["Mobile apps and web"] --> DNS["GeoDNS / Anycast"]
    DNS --> CDN["CDN and edge compute<br/>static assets, cached pages"]
    CDN --> WAF["WAF, DDoS and bot defence"]
    WAF --> WR["Waiting room<br/>signed admission tokens"]
    WR --> GW["API gateway<br/>auth, rate limits, routing"]

    subgraph READ["Browse plane"]
        BFF["BFF / page composer"]
        CAT["Catalog"]
        SRCH["Search"]
        PRC["Pricing and offers"]
        REC["Recommendations"]
        AVL["Availability view"]
    end

    subgraph WRITE["Transaction plane: isolated capacity"]
        CART["Cart"]
        CHK["Checkout"]
        ORD["Order orchestrator"]
        INV["Inventory"]
        CPN["Coupon and quota"]
        PAY["Payment"]
    end

    subgraph POST["Post-order plane: asynchronous"]
        FUL["Fulfilment"]
        SHP["Shipping"]
        NOT["Notifications"]
        RET["Returns and refunds"]
    end

    GW --> BFF
    BFF --> CAT & SRCH & PRC & REC & AVL
    GW --> CART & CHK
    CHK --> ORD
    ORD --> INV & CPN & PAY
    PAY <--> PSP["Payment providers<br/>UPI, cards, banks"]

    ORD -->|"outbox / CDC"| K[["Kafka"]]
    INV -->|"outbox / CDC"| K
    PAY -->|"outbox / CDC"| K
    K --> FUL & NOT & RET
    FUL --> SHP
    K --> AVL
    K --> SRCH
    K --> OLAP["Stream processing,<br/>analytics, fraud"]
```

**Why three planes?** Each has separate compute, connection pools and databases. A recommendation bug can exhaust the browse plane and customers can still pay. A shipping outage only delays events in Kafka.

### 5.1 Service responsibilities

| Service | Owns | Critical property |
|---|---|---|
| **BFF / page composer** | Assembling screens | Partial responses: a missing widget never fails the page |
| **Catalog** | Titles, images, attributes | Read-heavy, highly cacheable |
| **Pricing and offers** | Price rules, deal schedule | Price quote is locked at checkout |
| **Availability view** | Approximate stock for display | Eventually consistent, derived from events |
| **Inventory** | True stock and reservations | Strongly consistent, no oversell |
| **Cart** | Items the user intends to buy | Highly available, no stock guarantee |
| **Order orchestrator** | Order state and the saga | Durable, resumable |
| **Coupon and quota** | Coupon budgets, per-user limits | Atomic reserve and release |
| **Payment** | Payment intents, provider routing, ledger | Idempotent, reconciled |
| **Fulfilment** | Warehouse allocation, pick, pack | Paced by warehouse capacity |

---

## 6. Data model and storage choices

### 6.1 Core entities

```mermaid
erDiagram
    ORDERS ||--|{ ORDER_ITEM : contains
    ORDERS ||--o{ PAYMENT : "paid by"
    ORDERS ||--|{ SHIPMENT : "ships as"
    ORDER_ITEM ||--|| RESERVATION : holds
    STOCK_BUCKET ||--o{ RESERVATION : "drawn from"
    SKU ||--|{ STOCK_BUCKET : "split into"
    PAYMENT ||--|{ LEDGER_ENTRY : records
    PAYMENT ||--o{ REFUND : "reversed by"

    ORDERS {
        bigint order_id PK
        bigint user_id "shard key"
        string idempotency_key UK
        string state
        bigint total_paise
        int version
    }
    ORDER_ITEM {
        bigint item_id PK
        bigint order_id FK
        bigint sku_id
        int qty
        bigint unit_price_paise "price snapshot"
    }
    STOCK_BUCKET {
        bigint sku_id PK
        string warehouse_id PK
        int bucket_id PK
        int available "never below 0"
    }
    RESERVATION {
        string reservation_id PK
        bigint order_item_id UK
        int bucket_id
        int qty
        string state
        datetime expires_at
    }
    PAYMENT {
        string payment_id PK
        bigint order_id FK
        string provider
        string provider_ref UK
        string state
    }
    LEDGER_ENTRY {
        bigint entry_id PK
        string payment_id FK
        string account
        bigint amount_paise "sums to zero"
    }
```

Money is stored as integers in paise, never floating point.

### 6.2 Which database, and why

| Data | Store | Partition key | Reason |
|---|---|---|---|
| Orders, payments, ledger | Sharded MySQL or distributed SQL | `user_id` | ACID within a user's order |
| Stock, reservations | Sharded MySQL or distributed SQL | `hash(sku, warehouse, bucket)` | Conditional updates; spreads hot products |
| Catalog | Document store plus Redis | `sku_id` | Flexible attributes, read-heavy |
| Cart | Replicated key-value store | `user_id` | Always writable, simple access |
| Search | Elasticsearch / OpenSearch | Document hash | Text search and facets |
| Sessions, caches, gates | Redis Cluster | Varies | Sub-millisecond |
| Events | Kafka | Entity ID | Ordering per entity, replay |
| Analytics | Object storage plus ClickHouse/Druid | Time | Cheap scans |

**How does a seller list their orders if orders are sharded by user?** Do not query all 64 shards. Order events feed a separate **seller-orders view** partitioned by `seller_id` (CQRS). It lags by a few seconds, which is acceptable.

**Order ID design:** `timestamp | logical shard | sequence`. Encoding the shard lets any service route by `order_id` alone, with no lookup table.

---

## 7. API design

| API | Notes |
|---|---|
| `GET /v1/products/{sku}` | CDN cacheable; no user data |
| `GET /v1/products/{sku}/offer?pincode=` | Price and availability; 1-5 s micro-cache |
| `GET /v1/search?q=&cursor=` | Cursor pagination, not offset |
| `PUT /v1/cart/items/{sku}` | Sets quantity, so retries are naturally safe |
| `POST /v1/checkout/quote` | Returns a signed, time-limited price quote |
| `POST /v1/orders` | Requires `Idempotency-Key` and an admission token |
| `GET /v1/orders/{id}` | Client polls this after payment |
| `POST /v1/webhooks/payments/{provider}` | Signature verified, deduplicated |
| `POST /v1/orders/{id}/cancel` | Allowed until packed |

```http
POST /v1/orders
Authorization: Bearer <token>
Idempotency-Key: 7f9c2d4e-...
X-Admission-Token: <signed by waiting room>

{ "quoteId": "q_8842", "addressId": "a_17", "paymentMethod": "UPI_INTENT" }
```

```http
201 Created
{
  "orderId": "OD4471...",
  "state": "AWAITING_PAYMENT",
  "payBefore": "2026-10-09T00:08:12+05:30",
  "payment": { "paymentId": "pay_91", "upiIntent": "upi://pay?..." }
}
```

| Status | Meaning | Client behaviour |
|---|---|---|
| `409 OUT_OF_STOCK` | Lost the race | Show alternatives; **do not retry** |
| `409 QUOTE_EXPIRED` | Price must be reconfirmed | Request a new quote |
| `422 LIMIT_EXCEEDED` | Per-customer cap reached | Show message |
| `429` + `Retry-After` | Rate limited | Back off with jitter |
| `503` + `Retry-After` | Load shed | Back off, reuse the **same** idempotency key |

---

## 8. Deep dive: sale opening and the read path

### 8.1 The midnight problem

At 00:00:00 prices change for everyone. The naive approach, purging the CDN at midnight, sends **every** request to origin at the worst possible second.

**Solution: prepare the new world in advance, then flip a pointer.**

```mermaid
sequenceDiagram
    autonumber
    participant Ops as Deal console
    participant Price as Pricing service
    participant Edge as CDN and Redis
    participant App as App

    Ops->>Price: Publish sale version v42 (starts 00:00)
    Note over Price: Locked and validated hours earlier
    Price->>Edge: 23:30 Warm v42 pages under new cache keys
    App->>Edge: 23:50 Fetch page for current version v41
    Edge-->>App: Page plus server time, no v42 prices
    Note over App: Countdown uses server time offset
    Note over Edge: 00:00 Edge switches active version to v42
    App->>Edge: Random 0-3 s jitter, then refresh
    Edge-->>App: v42 page, already warm
```

- **Versioned cache keys** (`pdp:v42:sku123`) mean no purge and instant rollback.
- **Server time, not phone time,** controls the countdown.
- **Client jitter** turns a one-second wall into a three-second slope.
- **Do not send upcoming prices to clients early.** Someone will read the payload and leak them.
- **The order service independently checks the sale start time**, so a modified client cannot buy early.

### 8.2 Split the product page by how fast it changes

| Fragment | Changes | Cache |
|---|---|---|
| Title, images, description | Rarely | CDN, hours |
| Price, offers | On sale events | Edge, 1-5 s, versioned |
| Availability | Constantly | Edge, 1-2 s, coarse: "In stock", "Few left", "Sold out" |
| Delivery date | By pincode | Redis, minutes, keyed by pincode zone |
| Recommendations | Per user | Optional; dropped under load |

Showing "Few left" rather than "37 left" is deliberate. An exact count changes on every sale and cannot be cached.

### 8.3 Multi-level cache

```mermaid
flowchart LR
    R["Request"] --> E{"Edge cache?"}
    E -->|hit| X["Respond"]
    E -->|miss| L1{"In-process L1<br/>1-2 s TTL"}
    L1 -->|hit| X
    L1 -->|miss| L2{"Redis L2"}
    L2 -->|hit| X
    L2 -->|miss| SF["Single-flight lock<br/>one loader per key"]
    SF --> DB[("Database replica")]
    DB --> FILL["Fill L2 and L1<br/>TTL plus jitter"]
    FILL --> X
    SF -.->|"others get stale value"| X
```

| Cache failure | What happens | Defence |
|---|---|---|
| **Stampede** | A hot key expires and thousands of requests hit the database | Single-flight, stale-while-revalidate |
| **Avalanche** | Many keys expire together | TTL jitter |
| **Penetration** | Requests for products that do not exist | Cache the negative result briefly; Bloom filter |
| **Hot key** | One Redis shard overloaded by one deal | L1 cache on every instance, plus key replicas `sku:1..N` |
| **Cold cache** | Redis cluster restarts empty | Rate-limited warming; replicas; database concurrency cap |

**Hot key maths:** 300K requests/s for one deal page would overwhelm a Redis shard at ~100K operations/s. With 500 app instances each holding a 1-second L1 entry, Redis sees at most ~500 requests/s.

---

## 9. Deep dive: waiting room and admission control

Browsing is cacheable, so let everyone browse. Checkout is not, so meter it.

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant E as Edge worker
    participant Q as Queue service
    participant C as Checkout

    U->>E: Tap Buy Now
    E->>E: Bot check, valid token?
    alt Has valid admission token
        E->>C: Forward
    else Capacity available
        E->>Q: Request admission
        Q-->>U: Signed token, 10 min expiry
    else At capacity
        E->>Q: Join queue
        Q-->>U: Ticket and estimated wait
        loop Poll every 5-10 s with jitter
            U->>E: Is my number up?
            E-->>U: Now serving N (cached at edge)
        end
        Q-->>U: Signed token
        U->>C: Checkout with token
    end
    C-->>Q: Health signal adjusts admit rate
```

**Design points**

- **Cheap polling.** The edge serves one cached "now serving" number for everybody. The client compares it with its own signed ticket, so ten million waiting users create almost no origin load.
- **Fair order.** People who arrive *before* opening are placed in random order, so refreshing early gives no advantage. After opening, it is first come, first served.
- **Token contents.** User, device, scope (site-wide or a single SKU), expiry, nonce, signature. It cannot be transferred or reused.
- **Honest failure.** If a deal has 10,000 units and you are number 400,000, say so now. Do not make people wait 20 minutes for nothing.
- **Adaptive rate.** Checkout p99 latency and error rate feed back into admission: raise slowly, cut quickly (AIMD, like TCP).

**Sizing with Little's Law:** admit 20K users/s, each spending 3 minutes in checkout (180 s), gives 20K x 180 = **3.6M concurrent checkout sessions**. Session storage must be sized for that, not for the 10K orders/s figure.

---

## 10. Deep dive: inventory without overselling

This is the heart of the interview. Build it up from the naive version.

### 10.1 Evolution of the solution

| Version | Approach | Problem |
|---|---|---|
| 1 | `SELECT` stock, check in code, `UPDATE` | Race: two buyers both read 1, both buy |
| 2 | `SELECT ... FOR UPDATE` | Correct, but everyone queues on one lock |
| 3 | Conditional atomic update | Correct and lock time is minimal, but one row handles only ~300 updates/s |
| 4 | Redis `DECR` as the source of truth | Fast, but a failover can lose decrements and **oversell** |
| 5 | **Redis gate + bucketed database rows** | Fast *and* correct. **Chosen** |

### 10.2 The chosen design

```mermaid
flowchart TB
    REQ["Reserve 1 unit of SKU 123"] --> GATE{"Redis gate<br/>tokens left?"}
    GATE -->|"no: ~95% of attempts stop here"| OUT["409 Out of stock"]
    GATE -->|yes| PICK["Pick a non-empty bucket"]
    PICK --> B1[("Bucket 0<br/>avail 781")]
    PICK --> B2[("Bucket 1<br/>avail 779")]
    PICK --> B3[("...")]
    PICK --> B4[("Bucket 63<br/>avail 783")]
    B1 & B2 & B3 & B4 --> TX{"Conditional update<br/>succeeded?"}
    TX -->|yes| HELD["Reservation HELD<br/>10 min expiry"]
    TX -->|"no: bucket empty"| RETRY["Try up to 3 other buckets"]
    RETRY --> TX
    RETRY -->|"all empty"| GIVE["Return gate token, 409"]
```

**Layer 1: Redis gate (speed).** Rejects the overwhelming majority of attempts in under a millisecond, without touching the database.

```lua
-- KEYS[1] = gate:{sku123:7}:tokens     KEYS[2] = gate:{sku123:7}:req:<requestId>
-- ARGV[1] = qty                        ARGV[2] = dedupe TTL in seconds
if redis.call('EXISTS', KEYS[2]) == 1 then return 1 end     -- retry: already admitted
local left = tonumber(redis.call('GET', KEYS[1]) or '0')
if left < tonumber(ARGV[1]) then return 0 end               -- sold out
redis.call('DECRBY', KEYS[1], ARGV[1])
redis.call('SET', KEYS[2], '1', 'EX', ARGV[2])
return 1
```

The `{sku123:7}` hash tag keeps both keys on one Redis shard. The gate itself is split too, so one SKU does not overload one shard.

**Layer 2: bucketed rows (correctness).** 50,000 units are split across 64 rows of ~781 each. Both statements run in one local transaction:

```sql
BEGIN;
UPDATE stock_bucket
   SET available = available - 1
 WHERE sku_id = 123 AND warehouse_id = 'BLR1' AND bucket_id = 7
   AND available >= 1;            -- 0 rows affected: ROLLBACK, try another bucket

INSERT INTO reservation
  (reservation_id, order_item_id, sku_id, warehouse_id, bucket_id, qty, state, expires_at)
VALUES
  ('R-123-BLR1-7-88f1', 9001, 123, 'BLR1', 7, 1, 'HELD', NOW() + INTERVAL 10 MINUTE);
  -- UNIQUE(order_item_id) on this shard stops double reservation in the same bucket
COMMIT;
```

**Throughput:** 64 buckets x ~300 updates/s = **~19K reservations/s for one product**. Since the shard key includes `bucket_id`, buckets spread across database shards.

**Making retries safe across buckets.** A unique constraint only works within one shard, so a retry that picks a *different* bucket could reserve twice. The orchestrator therefore writes its chosen bucket to the saga log **before** calling, and any retry goes to that same bucket first. It moves on only after a definite "bucket empty", never after a timeout.

### 10.3 Why this never oversells

> **Invariant, per bucket:** `initial stock + restocks = available + HELD + CONFIRMED`

`available` can never go below zero, because the check and the decrement are one atomic statement. **Redis is not part of the proof.** Whatever Redis does wrong:

| Redis problem | Effect | Result |
|---|---|---|
| Loses decrements on failover | Admits too many | Database rejects the extras. Safe. |
| Holds too few tokens (leaked) | Rejects too many | Temporary underselling; fixed by a reconciler every few seconds |
| Completely down | No gate | Fall back to a strict local rate limit per instance, then the database |

### 10.4 Reservation lifecycle

```mermaid
stateDiagram-v2
    [*] --> HELD: Place order
    HELD --> CONFIRMED: Payment captured, or COD accepted
    HELD --> RELEASED: Payment failed or user cancelled
    HELD --> EXPIRED: 10 min passed
    CONFIRMED --> RELEASED: Cancelled before packing
    CONFIRMED --> CONSUMED: Shipped
    RELEASED --> [*]: Stock returned
    EXPIRED --> [*]: Stock returned
    CONSUMED --> [*]
```

- Every transition is a compare-and-set: `UPDATE ... SET state='CONFIRMED' WHERE reservation_id=? AND state='HELD'`. If expiry and payment race, exactly one wins.
- Returning stock updates the reservation **and** the bucket in one transaction, so stock is returned exactly once.
- Confirming touches only the reservation row, not the hot bucket row. That halves the writes on the contended row.
- Payment links expire at **8 minutes** and holds at **10**. The two-minute gap absorbs late bank confirmations.

### 10.5 The last few units

With 5 units left across 64 buckets, random picking mostly hits empties. When stock falls below a threshold, a background job **merges the remainder into a few buckets**. Contention has dropped by then, because the gate rejects nearly everyone. This matters most for quantity-2 orders, which could otherwise fail while two single-unit buckets remain.

### 10.6 Multi-item orders

Items live on different shards, so there is no shared transaction. Reserve them in parallel and, if one fails, release the others and offer the user the remaining items. Holds expire on their own, so there is no deadlock.

---

## 11. Deep dive: checkout saga

### 11.1 Happy path

```mermaid
sequenceDiagram
    autonumber
    actor U as User
    participant O as Order orchestrator
    participant I as Inventory
    participant C as Coupon and quota
    participant P as Payment
    participant B as Provider / bank
    participant K as Kafka

    U->>O: POST /orders (idempotency key, quote)
    O->>O: Verify quote and admission token
    O->>O: Save order CREATED plus saga log
    par Reserve
        O->>I: Reserve items
        I-->>O: HELD
    and
        O->>C: Reserve coupon and user quota
        C-->>O: HELD
    end
    O->>P: Create payment intent
    P->>B: Create payment
    B-->>P: UPI intent
    P-->>O: paymentId
    O-->>U: 201 AWAITING_PAYMENT, pay within 8 min
    U->>B: Approve in UPI app
    B->>P: Webhook: captured
    P->>P: Verify, dedupe, write ledger
    P->>O: PaymentCaptured
    O->>I: Confirm reservation
    O->>C: Confirm coupon
    O->>O: Order CONFIRMED plus outbox row
    O--)K: OrderConfirmed (via CDC)
    K--)U: Notification
```

### 11.2 Compensations

| Step | If a later step fails |
|---|---|
| Create order | Mark `FAILED` with a reason |
| Reserve stock | Release |
| Reserve coupon and quota | Release |
| Create payment intent | Cancel intent; if captured, refund |
| Confirm order | No compensation: retry until it succeeds |

Payment capture is the **pivot**. Before it, failures roll *back*. After it, failures roll *forward* with retries, because the customer has paid. The one exception is when the stock hold cannot be confirmed or re-acquired, which leads to an automatic refund.

### 11.3 Orchestration or choreography?

We use **orchestration** for checkout: one service owns the state machine, so "where is this order stuck?" has one answer. We use **choreography** (events) after confirmation, where shipping, email and analytics should not know about each other.

### 11.4 Order state machine

```mermaid
stateDiagram-v2
    [*] --> CREATED
    CREATED --> AWAITING_PAYMENT: Reserved
    CREATED --> FAILED: Out of stock
    CREATED --> CONFIRMED: COD accepted
    AWAITING_PAYMENT --> CONFIRMED: Paid
    AWAITING_PAYMENT --> EXPIRED: No payment in time
    EXPIRED --> CONFIRMED: Late payment, stock re-reserved
    EXPIRED --> REFUND_PENDING: Late payment, no stock
    CONFIRMED --> PACKED
    CONFIRMED --> CANCELLED: User or seller cancels
    PACKED --> SHIPPED
    SHIPPED --> DELIVERED
    SHIPPED --> RETURNED: Delivery failed
    DELIVERED --> RETURNED: Customer return
    CANCELLED --> REFUND_PENDING: If prepaid
    RETURNED --> REFUND_PENDING: If money was collected
    REFUND_PENDING --> REFUNDED
```

Shipments have their own states. An order with three sellers shows a status derived from its shipments.

### 11.5 Idempotency end to end

| Hop | Mechanism |
|---|---|
| App to order service | `Idempotency-Key` with a unique constraint on `(user_id, key)`. Same key returns the original result; same key with a different body returns an error. |
| Order to inventory | Deterministic request ID, plus the unique constraint on `order_item_id` |
| Payment to provider | Payment ID sent as the provider's idempotency key |
| Provider webhook | Unique constraint on `(provider, event_id)` |
| Kafka consumers | `processed_events` table written in the same transaction as the side effect |

### 11.6 Transactional outbox

Writing to the database and then to Kafka can fail in between, leaving a paid order that never ships. Instead, the order row and an `outbox` row are saved in **one transaction**, and change data capture (CDC) publishes the outbox to Kafka. Delivery is at least once, so consumers must be idempotent.

### 11.7 What if the orchestrator crashes mid-saga?

The saga log is durable. A recovery worker picks up sagas with no progress for 30 seconds, using a lease with a version number so two workers cannot both continue. Every step is idempotent, so replaying is safe.

---

## 12. Deep dive: payments

### 12.1 Provider routing

```mermaid
flowchart LR
    P["Payment service"] --> RT{"Smart router<br/>success rate, latency, cost"}
    RT --> A["Provider A<br/>circuit closed"]
    RT --> B["Provider B<br/>circuit closed"]
    RT -.->|"circuit open"| C["Provider C<br/>failing"]
    A & B --> NET["UPI / card networks / banks"]
    P --> LED[("Double-entry ledger")]
    REC["Reconciliation job"] --> LED
    REC --> A & B & C
```

- Success rate is tracked per **provider, method and issuing bank**. One bank's outage should not open the circuit for everyone.
- If a bank is failing, tell the user *before* they choose it: "Bank X is slow right now, try UPI".
- **Never automatically retry a timed-out charge with another provider.** A timeout is *unknown*, not *failed*. Query the status first, or you may charge twice.

### 12.2 The hardest case: payment succeeds after the hold expires

```mermaid
sequenceDiagram
    autonumber
    participant B as Bank
    participant P as Payment
    participant O as Order orchestrator
    participant I as Inventory

    Note over O,I: Minute 10: hold expired, stock returned
    B->>P: Minute 12: captured (delayed)
    P->>P: Record in ledger, always
    P->>O: PaymentCaptured
    O->>I: Confirm reservation
    I-->>O: Rejected: EXPIRED
    O->>I: Try a fresh reservation
    alt Stock available
        I-->>O: HELD, then CONFIRMED
        O->>O: Order CONFIRMED
    else Sold out
        I-->>O: Out of stock
        O->>P: Start automatic refund
        O->>O: REFUND_PENDING, notify user
    end
```

### 12.3 Never rely on the webhook alone

Three independent paths learn the result:

1. **Webhook** from the provider: usually seconds.
2. **Status polling** at 30 s, 1 min, 2 min and so on, for payments still pending.
3. **Settlement reconciliation** each day against the provider's file, which catches everything else.

### 12.4 Ledger

Every movement is a set of immutable entries that sum to zero. Corrections are new entries, never edits. If the sum is not zero, an alert fires.

### 12.5 Payment-specific cases

| Case | Handling |
|---|---|
| Wallet + UPI split payment | Hold the wallet portion first; release it if UPI fails |
| User pays twice (two tabs) | One active intent per order; refund any second capture automatically |
| COD during a sale | Confirm immediately, but apply risk checks: value limit, return history, pincode |
| Refund fails | Retry with backoff, then alternative route, then an operations queue |
| Instant bank discount | Validated by card BIN at quote time and again at capture |

---

## 13. Deep dive: pricing, offers and coupons

**Price quote.** Prices can change between viewing and paying. At checkout we issue a **signed quote** valid for ~10 minutes with items, unit prices, discounts and expiry. The order service honours the quote or rejects it. It never silently charges a different amount.

**Offer evaluation.** Rules are compiled into an in-memory decision structure and pushed to every pricing instance. Evaluation is a local function call with no database access.

**Coupon budgets** ("first 10,000 customers get ₹500 off") are the same problem as limited stock, so reuse the same pattern: gate, buckets, reserve, confirm or release.

**Per-customer limits** ("1 per customer") use a conditional write, sharded by user:

```sql
-- Row is pre-created with used = 0 (INSERT IGNORE)
UPDATE user_deal_quota
   SET used = used + 1
 WHERE user_id = ? AND deal_id = ? AND used + 1 <= max_allowed;
```

One person with ten accounts bypasses this, so also check device ID, delivery address and payment instrument (section 19.1).

**Guard rails.** A typo that lists a ₹50,000 phone at ₹50 spreads in seconds. Require two-person approval for deep discounts, automatic rejection below a floor price, and a per-SKU kill switch that takes effect in under 10 seconds.

---

## 14. Deep dive: search, cart and recommendations

### 14.1 Search

```mermaid
flowchart LR
    CAT[("Catalog DB")] -->|CDC| K[["Kafka"]]
    PR["Price changes"] --> K
    ST["Stock status changes"] --> K
    K --> IDX["Indexer<br/>batch and coalesce"]
    IDX --> ES[("Search cluster")]
    Q["Query"] --> QC{"Query cache<br/>30-60 s"}
    QC -->|hit| OUT["Results"]
    QC -->|miss| ES
    ES --> RK["Re-rank"]
    RK --> HY["Overlay live price and stock"]
    HY --> OUT
```

- **Index only stock *transitions*** (in stock to sold out), not every unit sold. Otherwise indexing competes with queries.
- **Separate indexing nodes from query nodes.**
- Sale queries are heavily repeated ("iphone", "tv"), so a short query cache is very effective.
- Under load, replace ML re-ranking with a precomputed popularity score.

### 14.2 Cart

- Keyed by `user_id`, always writable, replicated. A cart **does not reserve stock**, and the interface says so.
- Guest carts merge at login. Conflict rule: take the higher quantity and never lose an item.
- Price and stock are revalidated when the cart opens and again at quote.
- Users fill carts days ahead, then all check out at midnight. Pre-warm the pricing and delivery promise data for products that appear in many carts.

### 14.3 Recommendations and home page

Precompute per user segment before the sale. The order of fallback is personalised, then segment, then a static curated page on the CDN. The home page must render even if every backend is down.

---

## 15. Post-order: fulfilment, returns, notifications

### 15.1 Buffering against physical reality

Orders may arrive at 10K/s, while warehouses pack thousands **per minute**. Kafka absorbs the gap. The fulfilment service pulls work at the rate each warehouse can handle, prioritised by promised delivery date.

The **delivery promise** shown at checkout must account for this backlog. If the nearest warehouse is full, promise a later date or route to another warehouse.

### 15.2 Cases

| Case | Handling |
|---|---|
| Multi-seller order | Split into shipments; each ships, cancels and refunds independently |
| Item missing at pick time | Try another warehouse, then another seller, then apologise and refund |
| Seller cancels | Refund, penalise seller score, pause the listing if repeated |
| Customer cancels before packing | Compare-and-set against `PACKED`; the winner of the race decides |
| Failed delivery | Three attempts, then return to origin and restock after inspection |
| Partial return | Refund the item price net of its share of any order-level discount |
| Returned item | Goes to inspection stock first, never straight back to sellable stock |

### 15.3 Notifications

Use **separate topics and workers by priority**: one-time passwords, then order updates, then marketing. A 100-million-user promotional push must never delay an OTP.

Marketing pushes are also a load generator. A "Sale is live!" message to everyone creates a self-inflicted traffic spike, so spread sends over 10-20 minutes and link to cached pages.

---

## 16. Event backbone

```mermaid
flowchart LR
    subgraph Producers
        O["Orders"]
        P["Payments"]
        I["Inventory"]
        C["Clickstream"]
    end
    subgraph Kafka
        T1[["order-events<br/>key: order_id"]]
        T2[["payment-events<br/>key: order_id"]]
        T3[["stock-events<br/>key: sku + bucket"]]
        T4[["click-events<br/>key: session_id"]]
    end
    O --> T1
    P --> T2
    I --> T3
    C --> T4
    T1 --> F["Fulfilment"] & N["Notifications"] & SV["Seller view"]
    T2 --> FR["Fraud and finance"]
    T3 --> AV["Availability view"] & SI["Search indexer"]
    T4 --> RT["Real-time dashboards"]
    F -.->|"after N retries"| DLQ[["Dead letter queue"]]
```

| Topic type | Settings | Why |
|---|---|---|
| Orders, payments | `acks=all`, RF 3, `min.insync.replicas=2`, idempotent producer | Losing an event loses an order |
| Clickstream | `acks=1`, compressed, sampled under load | Volume matters more than completeness |

- **Run separate clusters** for orders and clickstream. Analytics must not fill the disks that orders need.
- **Schema registry** with backward compatibility enforced in CI.
- **Poison messages** go to a dead letter queue after limited retries, so one bad message cannot block a partition.
- **Lag is a business metric.** Alert on "oldest unprocessed order: 90 seconds", not only on message counts.
- **Create enough partitions beforehand.** Adding them mid-sale changes key mapping and breaks ordering.

---

## 17. Scalability and multi-region

### 17.1 Cells

The transaction plane is divided into **cells**. Each cell is a full copy of checkout, order and payment services with its own databases, serving a fixed share of users.

```mermaid
flowchart TB
    R["Cell router<br/>user_id to cell"] --> C1 & C2 & C3
    subgraph C1["Cell 1: users 0-33%"]
        S1["Checkout, Order, Payment"] --> D1[("Order shards")]
    end
    subgraph C2["Cell 2: users 34-66%"]
        S2["Checkout, Order, Payment"] --> D2[("Order shards")]
    end
    subgraph C3["Cell 3: users 67-100%"]
        S3["Checkout, Order, Payment"] --> D3[("Order shards")]
    end
    S1 & S2 & S3 --> INV["Inventory service<br/>sharded by SKU + bucket"]
```

A bad deployment or corrupt shard affects one cell, not everyone. Cells also provide natural canary groups, and they can be load-tested to a known limit. Inventory stays outside the cells because a product is shared by all users. It is therefore the most carefully protected service.

### 17.2 Regions

```mermaid
flowchart TB
    G["Global traffic manager"] --> M & H
    subgraph M["Region: Mumbai"]
        M1["Browse: active"]
        M2["Checkout cells 1-2: home"]
        M3["Stock: west and south warehouses, home"]
        MZ["3 zones, synchronous quorum"]
    end
    subgraph H["Region: Hyderabad"]
        H1["Browse: active"]
        H2["Checkout cell 3: home"]
        H3["Stock: north and east warehouses, home"]
        HZ["3 zones, synchronous quorum"]
    end
    M <-->|"async replication, under 5 s"| H
```

- **Browse is active-active.** Read data is replicated everywhere, and any region can serve any user.
- **Transactions have one home region per user and per warehouse.** There is one writer for each row, so there are no write conflicts to resolve.
- **Zones replicate synchronously** (RPO 0). **Regions replicate asynchronously** (RPO up to 5 s), keeping cross-region latency out of every checkout.
- Each region must carry **100% of peak** if the other fails, with non-essential features off.

### 17.3 Region failover, honestly

Asynchronous replication can lose the last few seconds of writes. Lost *reservations* would make stock look higher than it is, creating a real oversell risk. The procedure is:

1. **Fence** the old region so it cannot accept writes, preventing split-brain.
2. Promote replicas in the healthy region.
3. **Withhold a safety buffer** of hot stock, larger than the maximum sales possible in the replication gap.
4. Resume checkout.
5. Rebuild lost orders by comparing with payment provider records, then release the buffer.

**Alternative:** synchronous replication across three regions gives RPO 0, but adds a cross-region round trip to every write. It is worth offering for the payment ledger if the interviewer demands zero loss.

### 17.4 Scaling plan by layer

| Layer | Approach |
|---|---|
| Stateless services | Pre-scaled to peak plus 30%; autoscaling only adds on top |
| Redis | More shards, plus L1 and key replicas for hot keys |
| Databases | Shards split **weeks** before; no resharding during the sale |
| Kafka | Partitions and brokers provisioned in advance |
| Connections | Pooling proxies; 1,000 pods x 50 connections would exhaust any database |
| Third parties | Contracted rate limits confirmed in writing and load tested |

---

## 18. Fault tolerance and graceful degradation

### 18.1 Standard protections on every call

| Pattern | Rule |
|---|---|
| **Timeout** | Always set. Pass a deadline downstream so nobody works on a request the user has abandoned. |
| **Retry** | Idempotent calls only, exponential backoff with jitter, at **one** layer |
| **Retry budget** | Retries capped at ~10% of traffic |
| **Circuit breaker** | Fail fast, probe for recovery |
| **Bulkhead** | A separate connection pool per dependency |
| **Load shedding** | Reject early and cheaply when the queue grows |

**Why retry at only one layer?** If four layers each make 3 attempts, one failed request becomes 3 x 3 x 3 x 3 = **81 calls** to a service that is already struggling.

### 18.2 Degradation ladder

Agreed with the business *before* the sale, each level controlled by feature flags:

```mermaid
flowchart LR
    L0["Level 0<br/>Everything on"] --> L1["Level 1<br/>No personalisation,<br/>reviews cached"]
    L1 --> L2["Level 2<br/>No recommendations,<br/>simple search ranking"]
    L2 --> L3["Level 3<br/>Static home page,<br/>stricter waiting room"]
    L3 --> L4["Level 4<br/>Checkout, payment and<br/>order status only"]
```

**Request priority when shedding load:** payment callbacks, then place order, then checkout, then cart, then search and PDP, then recommendations, then analytics. Payment callbacks come first because that money has already moved.

### 18.3 Failure matrix

| Failure | User impact | Response |
|---|---|---|
| Recommendation service down | Widget hidden | Fallback content |
| Search cluster slow | Simpler ranking | Cached results, category pages |
| Redis cache shard lost | Slightly slower | Replica promoted; L1 absorbs load; database concurrency capped |
| Redis stock gate lost | Some extra rejections | Database still correct; local rate limits |
| Order database primary lost | Under 30 s of errors in one shard | Quorum elects a new primary; client retries with the same key |
| Kafka unavailable | Delayed emails and shipping | Outbox accumulates; orders **still succeed** |
| One payment provider down | None or minor | Router moves traffic |
| All UPI down | Fewer methods | Promote cards and COD; extend holds only if stock allows |
| Zone lost | Brief errors | Capacity is already spread across three zones |
| Region lost | Up to 5 minutes | Failover procedure in section 17.3 |
| Bad configuration push | Potentially global | Staged rollout by cell, automatic rollback |

---

## 19. Cross-cutting concerns

### 19.1 Security and abuse

| Concern | Approach |
|---|---|
| **Authentication** | Short-lived JWT access tokens (~15 min), rotating refresh tokens. **Extend session life before the sale** so millions do not need OTPs at midnight. |
| **Authorisation** | Checked in each service: user A must not read order B by changing the ID |
| **Service to service** | mTLS and workload identity; no network-based trust |
| **Bots** | Device attestation, behavioural scoring, invisible challenges, then CAPTCHA only for suspicious traffic |
| **Rate limits** | Layered by IP, device, user and endpoint. Indian mobile carriers put thousands of users behind one IP, so **never limit by IP alone** |
| **Account takeover** | Risk scoring; step-up authentication for a new device plus a new address |
| **Reseller abuse** | Link accounts by device, address and payment instrument; review before shipping |
| **DDoS** | Anycast absorption at the CDN; origin accepts only CDN traffic |
| **Secrets** | Managed vault, automatic rotation, never in code or logs |
| **Encryption** | TLS 1.3 in transit, KMS-managed keys at rest, field-level encryption for personal data |

**Fraud timing.** Fast checks (under 50 ms) run at order placement. Deeper checks run asynchronously after confirmation and **before shipping**, which leaves hours to act without slowing checkout.

### 19.2 Privacy and compliance

- **Cards (PCI DSS):** raw card numbers never reach our servers. The provider's hosted fields tokenise them, shrinking audit scope. RBI rules require tokenisation for saved cards.
- **Payment data localisation:** RBI requires payment system data to be stored in India, so every region here is Indian.
- **Personal data (DPDP Act):** consent, purpose limitation, erasure. Orders needed for tax records are retained with personal fields minimised.
- **Logs:** no phone numbers, addresses, tokens or payment details. Mask at the logging library, not by convention.

*Confirm current legal requirements with a compliance team; rules change.*

### 19.3 Observability

```mermaid
flowchart LR
    S["Services<br/>OpenTelemetry"] --> C["Collectors"]
    C --> M[("Metrics")]
    C --> T[("Traces: errors and slow<br/>kept, rest sampled")]
    C --> L[("Structured logs")]
    M --> A["SLO burn-rate alerts"]
    M --> D["War room dashboard"]
    A --> ON["On-call and runbook"]
    A --> AUTO["Automatic action:<br/>rollback, degrade"]
```

**Watch business metrics first.** All servers can look healthy while customers cannot pay.

| Type | Examples |
|---|---|
| **Business** | Orders/s against forecast, payment success rate by bank, add-to-cart to order conversion |
| **Correctness** | Oversell count (must be 0), ledger imbalance (must be 0), paid orders not confirmed after 2 minutes |
| **Service** | Rate, errors, duration for each endpoint |
| **Saturation** | Connection pools, queue depth, Kafka lag, hot-shard load |

- Alert on **SLO burn rate**, not CPU.
- Propagate one trace ID from app to gateway to Kafka headers to consumers.
- Avoid high-cardinality metric labels such as `user_id`. Put those in traces and logs.
- **Observability must survive the spike.** Test the logging pipeline at peak too, and make logging non-blocking.

### 19.4 Configuration and feature flags

Flags are pushed to every instance and evaluated in memory. If the flag service dies, the last known values stay in effect. Each flag has an owner and a safe default. Practise using kill switches before the sale.

### 19.5 Deployment

- Code freeze about two weeks before, with emergency fixes only.
- Progressive rollout: one pod, one cell, one region, all.
- Automatic rollback on SLO regression.
- Database changes use **expand and contract**: add the new column, write both, backfill, switch reads, then remove the old column later.

### 19.6 Time and clocks

- Servers use NTP with drift monitoring. Business rules (start, expiry) use server time.
- Never use timestamps from different machines to order critical events. Use version numbers or a single database's sequence.
- Store UTC, display IST.

### 19.7 Client experience

- About 60% of demand comes from outside metros **(reported)**, so assume low-end phones and weak networks: small payloads, AVIF/WebP images, resumable flows.
- Force needed app updates *weeks* ahead, never on sale day.
- After a network drop during payment, the app reopens at order status rather than letting the user pay again.
- Support regional languages, screen readers and readable error messages.

### 19.8 Data governance and audit

Immutable, append-only audit log for price changes, stock adjustments, refunds and admin access: who, what, when, before, after. Retention is by data class: clickstream 90 days hot, then archived; financial records for the statutory period.

### 19.9 Cost

- Baseline on reserved capacity; sale peak on on-demand; interruptible batch work on spot instances.
- **Pause non-essential batch jobs** during the sale and lend their capacity to serving.
- Scale down in steps after the opening peak, because further peaks follow.
- Track **infrastructure cost per order**, which should *fall* during the sale.

### 19.10 Testing

| Test | Purpose |
|---|---|
| Unit, contract | Services agree on APIs and event schemas |
| Concurrency | 10,000 parallel buyers for 100 units: exactly 100 succeed |
| Load | Full production scale with realistic skew, not uniform traffic |
| Soak | 24+ hours to find memory and connection leaks |
| Chaos | Kill nodes, zones and providers **under load** |
| Disaster recovery | A real region failover, timed |

---

## 20. Edge case catalogue

### 20.1 Purchase flow

| # | Case | Handling |
|---|---|---|
| 1 | Two users, last unit | Atomic conditional update; one gets 409 |
| 2 | User double-taps "Place order" | Same idempotency key, same order returned |
| 3 | App times out but order was created | Retry with the same key returns that order |
| 4 | Price changes while in cart | Shown at cart open; quote locks it at checkout |
| 5 | Quote expires during payment | The order already holds a price snapshot, so it is honoured |
| 6 | One of three items sells out | Release the hold on the others, offer to continue without it |
| 7 | Coupon runs out at the final step | Order rejected with a new total to approve; never charged silently |
| 8 | User abandons payment | Hold expires, stock returns, next buyers can purchase |
| 9 | Quantity above limit across two orders | Quota table blocks the second |
| 10 | Pincode not serviceable | Checked on PDP and again at quote |
| 11 | Waiting room token expires mid-checkout | Grace period if a hold exists |
| 12 | Early-access member shares a link | Eligibility checked server-side at quote and order |

### 20.2 Payment

| # | Case | Handling |
|---|---|---|
| 13 | Money debited, webhook never arrives | Status polling, then daily reconciliation |
| 14 | Webhook arrives twice | Unique event ID; second is a no-op |
| 15 | Webhook arrives before our create call returns | Look up by our payment ID, which we generated and sent |
| 16 | "Failed" webhook arrives after "captured" | State machine rejects backward moves; verify with provider |
| 17 | Payment succeeds after expiry | Re-reserve or refund (section 12.2) |
| 18 | Forged webhook | Signature and amount verification |
| 19 | Amount differs from order total | Do not confirm; hold for review |
| 20 | User cancels while payment is in flight | Cancel is recorded; if capture lands, refund |

### 20.3 Infrastructure

| # | Case | Handling |
|---|---|---|
| 21 | Redis failover loses decrements | Database rejects the excess |
| 22 | Orchestrator dies mid-saga | Recovery worker resumes from the log |
| 23 | Consumer crashes after acting, before committing offset | Redelivered; idempotent consumer ignores it |
| 24 | Reservation call times out | Outcome unknown: retry the **same** bucket with the same ID |
| 25 | Expiry worker stops | Holds linger and stock undersells; alert on oldest overdue hold; run several workers with leases |
| 26 | Replica lag shows "no such order" right after purchase | Read from the primary for a user's own recent orders |
| 27 | Everyone's token expires together | Jittered expiry, sessions extended before the sale |
| 28 | Retry storm after recovery | Backoff with jitter, retry budgets, gradual re-admission |
| 29 | Celebrity live stream promotes one product | Hot-SKU detector increases gate shards and bucket count automatically |

### 20.4 Business

| # | Case | Handling |
|---|---|---|
| 30 | Wrong price goes live | Floor-price rule, kill switch, hold affected orders before shipping |
| 31 | Seller uploads stock of 10,000 instead of 100 | Anomaly check against history; approval for large jumps |
| 32 | Seller reduces stock below units already sold | Reject; reductions apply only to `available` |
| 33 | Deal sells out in 10 seconds | Edge flips to "Sold out", queue drained with an honest message, "Notify me" offered |
| 34 | Held stock is released | Quietly re-admit people from the queue |

---

## 21. Sale readiness and day-of operations

```mermaid
timeline
    title Road to the sale
    8 weeks before : Demand forecast : Capacity ordered : Partner limits agreed
    4 weeks before : Shards split : Full-scale load tests : Chaos drills
    2 weeks before : Code freeze : Failover rehearsal : Runbooks tested
    1 day before : Scale to peak : Deals locked : Batch jobs paused
    30 minutes before : Caches warmed : War room staffed : Waiting room armed
    Sale opens : Version flips : Admission ramps up : Business metrics watched
    After : Step down capacity : Reconcile : Blameless review
```

**War room rules**

- One incident commander decides; others advise.
- **Mitigate first, diagnose later.** Roll back or degrade before looking for the root cause.
- Every alert links to a runbook with exact steps.
- Pre-approved actions (degrade to Level 2, tighten admission) need no management sign-off.

---

## 22. Trade-offs summary

| Decision | Chosen | Rejected | Why, and what it costs |
|---|---|---|---|
| Stock authority | Database with Redis gate | Redis only | Correct through failover; costs an extra hop |
| Hot rows | Bucketed counters | Single row | ~64x throughput; costs merging logic near sell-out |
| When to reserve | At place order | At add to cart / after payment | Balances hoarding and broken promises; needs expiry logic |
| Place order | Synchronous reserve, async downstream | Fully queued ordering | Immediate answer for the user; needs admission control |
| Distributed consistency | Orchestrated saga | Two-phase commit | Stays available; intermediate states are visible |
| Capacity | Pre-provisioned | Autoscaling | Survives the spike; costs idle hours |
| Region strategy | Home region per user | Active-active writes | No write conflicts; costs failover work |
| Region replication | Asynchronous | Synchronous | Lower latency; up to 5 s at risk on region loss |
| Displayed stock | Approximate | Exact | Cacheable; may briefly show "in stock" wrongly |

---

## 23. Interview questions and answers

### 23.1 Using 45 minutes well

| Minutes | Focus |
|---|---|
| 0-5 | Requirements. Ask: how many units, how many users, is overselling ever acceptable? |
| 5-10 | Estimates, ending with the real bottleneck |
| 10-18 | High-level diagram: funnel and three planes |
| 18-35 | Deep dive: inventory, then checkout saga |
| 35-42 | Failures, degradation, multi-region |
| 42-45 | Trade-offs and what you would do next |

### 23.2 Fundamentals

**Q1. What makes a flash sale different from normal e-commerce?**
Three things together: a spike within seconds, demand concentrated on a few products, and scarce stock tied to money. More servers solve the first at best. The second needs contention handling and the third needs strong consistency. That is why I separate the browse path from the money path.

**Q2. Where would you choose consistency, and where availability?**
Stock reservation, orders, payments and ledger need strong consistency; I would rather return an error than oversell. Catalog, search, reviews, displayed stock and recommendations favour availability with staleness of seconds. The checkout step corrects any stale display.

**Q3. Why not simply rely on autoscaling?**
Detecting load, starting nodes, pulling images and warming caches takes minutes, while the spike takes seconds. Databases cannot scale that way at all. I pre-provision to forecast peak plus headroom, and use the waiting room as protection against forecast error.

### 23.3 Inventory

**Q4. How do you prevent overselling?**
With one atomic statement: `UPDATE ... SET available = available - 1 WHERE available >= 1`, in the same transaction as the reservation insert. Zero rows affected means out of stock. There is no gap between check and decrement, so no race is possible.

**Q5. That row becomes a bottleneck. What now?**
Split the stock into N bucket rows. At ~300 updates/s per row, 64 buckets give ~19K/s. I place a Redis gate in front so that attempts which cannot succeed never reach the database. Near sell-out, a job merges the remaining units into fewer buckets.

**Q6. Why not keep stock only in Redis? It is much faster.**
Redis replicates asynchronously. If a primary fails after acknowledging decrements that never reached the replica, those units are sold twice. Redis is ideal as a filter. The authority needs a durable, synchronously replicated store. *Follow-up: `WAIT` reduces the window but does not make Redis strongly consistent.*

**Q7. Would a distributed lock work instead?**
It would be both slower and weaker. A lock serialises everyone, and if the holder pauses past the lease, two holders can act at once unless you add fencing tokens. The conditional update gets the same safety from the database at lower cost.

**Q8. When do you reserve: at add to cart, at checkout, or after payment?**
At place order, with a 10-minute expiry. Add to cart lets people hoard stock they never buy. After payment means refunding people who already paid. Reserving just before payment limits both problems.

**Q9. A user pays at the moment their reservation expires. What happens?**
Both transitions are compare-and-set on `state = 'HELD'`, so exactly one succeeds. If payment wins, the order is confirmed. If expiry wins, we attempt a fresh reservation, and refund automatically if none is available. The payment link also expires two minutes before the hold, which makes this rare.

**Q10. How do you find stock that has "leaked"?**
A reconciler checks the invariant per bucket: initial stock plus restocks equals available plus held plus confirmed. It also looks for holds past expiry. Mismatches raise an alert and never auto-correct above a small threshold, because silent correction hides bugs.

### 23.4 Checkout and payments

**Q11. Why a saga rather than two-phase commit?**
2PC holds locks until every participant responds, and a coordinator crash leaves them blocked. A bank will not join our transaction anyway. A saga uses local transactions with compensations. The price is visible intermediate states, which I model explicitly as order states.

**Q12. The saga's compensation itself fails. Then what?**
Compensations are idempotent and retried with backoff from a durable log. If they keep failing, they go to a manual queue with an alert. Holds also expire independently, so stock is recovered even if the release call never works.

**Q13. How do you stop a customer being charged twice?**
Idempotency at every hop: a unique key on order creation, one active payment intent per order, and our payment ID passed to the provider. On a timeout, query the status and never blindly retry elsewhere. Reconciliation catches anything left and refunds it.

**Q14. The bank debited the customer but you received no webhook.**
The webhook is only the fastest of three paths. We poll the provider for pending payments, and daily settlement reconciliation is the final backstop. Meanwhile the user sees "Confirming your payment", not "Failed", which would invite them to pay again.

**Q15. How do you save an order and publish an event atomically?**
With a transactional outbox: write the order and event rows in one transaction, and let CDC publish them. It guarantees at-least-once delivery, so consumers deduplicate by event ID in the same transaction as their side effect.

**Q16. Can you get exactly-once processing?**
Not exactly-once *delivery* across a network. What I can achieve is an exactly-once *effect*: at-least-once delivery plus idempotent consumers. Kafka transactions help for Kafka-to-Kafka flows, but not for external calls such as sending an SMS or charging a card.

**Q17. Why not put every order on a queue and process it asynchronously?**
It is a valid option that flattens spikes well. The cost is experience: users wait without knowing whether they got the item, and payment starts late. I keep the reservation synchronous because it takes milliseconds, and make everything after confirmation asynchronous. If reservation could not meet the peak, I would switch to queued ordering with a status page.

### 23.5 Scale and performance

**Q18. One product gets 300K requests/s. How does the cache survive?**
Most of it is served at the edge. For the rest, each app instance keeps a 1-second in-process copy, so 500 instances produce at most ~500 Redis reads/s. Key replicas and single-flight loading cover the remaining risk.

**Q19. The cache expires exactly at midnight. What do you do?**
I avoid that situation. New prices are pre-warmed under versioned keys, and at midnight only the active version pointer changes. TTLs carry jitter, stale-while-revalidate serves old content during refresh, and clients refresh with random delay.

**Q20. How do you shard orders, and how does a seller see theirs?**
Shard by `user_id`, since users read their own orders most and it keeps an order's rows together. The shard is encoded in the order ID. Sellers read from a separate projection partitioned by `seller_id`, built from events.

**Q21. What if one seller or product becomes a hot partition in Kafka?**
Order events are keyed by `order_id`, which spreads evenly. Stock events use SKU plus bucket. In general I choose the finest key that still preserves the ordering I need; here that is per order, not per seller.

**Q22. Why a waiting room? Isn't it a poor experience?**
A visible queue with an honest estimate is better than random errors. Without one, overload lowers throughput for *everyone*, because work is wasted on requests that time out. It keeps checkout at its maximum sustainable rate, and only applies to checkout.

**Q23. How do you make the queue fair?**
Randomise everyone who arrives before opening, then use FIFO. Tokens are signed and bound to user and device. Bot scoring runs before entry, and per-customer limits apply at order time.

### 23.6 Reliability

**Q24. A whole region goes down during the peak. Walk me through it.**
Browse is active-active, so traffic shifts at once. For checkout: fence the failed region, promote replicas, and withhold a stock buffer larger than what could sell in the replication gap. Then resume, and reconstruct lost orders from payment provider records. Target is under 5 minutes, rehearsed beforehand.

**Q25. A dependency becomes slow rather than failing. Why is that worse?**
A failure returns quickly, while slowness holds threads and connections until callers run out, and the problem spreads upstream. Defences are tight timeouts, a separate pool per dependency, circuit breakers that count slow calls as failures, and deadline propagation.

**Q26. Traffic is 3x your forecast and rising. What do you do?**
In order: tighten the waiting room, move up the degradation ladder, then add capacity where the bottleneck is stateless. I protect payment callbacks and order placement above all. Root cause can wait.

**Q27. Kafka is down. Can customers still buy?**
Yes. Orders are written to the database with outbox rows, and events are published when Kafka returns. Emails and shipping are delayed. I would monitor outbox growth, since it is limited by disk.

**Q28. How do you test this before the sale?**
Production-scale load tests with realistic skew, since uniform traffic hides hot-row problems. Then chaos tests under that load, a concurrency test proving 100 units yield exactly 100 orders, and a full region failover rehearsal.

### 23.7 Cross-cutting and leadership

**Q29. How do you handle bots?**
In layers: edge reputation and device attestation, behavioural scoring, per-user and per-device limits, purchase quotas, and review before shipping. The last matters most, since an order caught before dispatch costs little. I accept some bots get through and avoid adding friction for real users.

**Q30. Which five metrics do you put on the main screen?**
Orders per second against forecast, payment success rate by method, checkout p99 latency, count of paid but unconfirmed orders, and oversell count. The first tells me something is wrong; the others tell me where.

**Q31. A ₹50,000 phone is listed for ₹50 and 2,000 orders are placed. Now what?**
Use the kill switch to stop the bleeding, then hold those orders before shipping. Whether to honour or cancel them is a business and legal decision, not an engineering one. Afterwards, fix the cause: floor-price validation and two-person approval.

**Q32. If you had half the budget, what would you cut?**
Personalisation at peak, full second-region checkout capacity (accepting tighter admission after failover), and exhaustive telemetry. I would not cut stock correctness, the ledger or load testing.

**Q33. What is the weakest part of your design?**
The inventory service. It is shared by all cells, so it has the widest blast radius. I mitigate with SKU-level sharding, the gate and strict change control. The next step would be allocating portions of stock to each cell in advance, trading some stranded stock for isolation.

**Q34. How would the design change for 1/100 of the scale?**
Much simpler: a modular monolith, one replicated PostgreSQL database, Redis, a CDN and a managed queue. I would keep conditional stock updates, idempotency keys, the outbox and reconciliation, because those protect *correctness*, which matters at any scale.

### 23.8 Common mistakes

- Drawing 20 services before asking how many units are on sale.
- Saying "use Redis" for stock without addressing failover.
- Treating a payment timeout as a failure.
- Mentioning Kafka without idempotent consumers.
- Forgetting reservation expiry, or the late payment that follows it.
- Applying strong consistency to everything.

### 23.9 One-minute summary to close with

> "The design is a funnel. The CDN and caches absorb browsing, and a waiting room meters checkout to a rate we have tested. Stock is protected by a Redis gate for speed and bucketed conditional updates in a durable database for correctness. An orchestrated saga with idempotent steps ties stock, coupons and payment together, and reconciliation catches whatever messages miss. Everything after confirmation is asynchronous. When things break, we switch off features in a pre-agreed order, and checkout is the last to go."

---

## 24. Sources

Public figures used for calibration:

- Concurrent users and non-metro demand, 2026: [BW Retail World](https://bwretailworld.com/sector/e-commerce-marketplaces/flipkart-big-billion-days-opens-with-6-3-mn-concurrent-users)
- Requests per second and order rate: [Flipkart Stories, Q&A with Jeyandran Venugopal](https://stories.flipkart.com/innovation-customer-first-qna-jeyandran-venugopal)
- Visits in 48 hours, 2025, and chaos engineering: [Analytics India Magazine](https://analyticsindiamag.com/ai-features/flipkart-first-breaks-its-code-to-plan-a-smooth-big-billion-day-sale/)
- Daily shipments, 2025: [Flipkart Stories](https://stories.flipkart.com/announcement/millions-served-lakhs-empowered-flipkart-s-festive-supply-chain-at-the-heart-of-bharat)

All other numbers, thresholds and technology choices are assumptions made for this design.
