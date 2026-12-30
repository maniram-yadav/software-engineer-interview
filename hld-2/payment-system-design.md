# Payment System (Stripe style): System Design (HLD)

A complete high-level design for a payment platform that merchants use to accept money, refund it and get paid, with deep dives on **double charging** (its "dual booking"), **conflict resolution** and the **Tatkal rush**, when one merchant sends a wave of payments at exactly 10:00.

> **What this is.** An interview-ready reference design. It is *not* a description of Stripe's internal architecture. Facts marked **(reported)** come from the public sources in section 26. Everything else is a design assumption that you should state aloud in an interview.

> **How Tatkal and dual booking map here.** Payments sit directly behind railway booking, so the link is close:
>
> | Railway problem | Payment equivalent | Section |
> |---|---|---|
> | Tatkal opens at 10:00 | One merchant's payments jump many times over in seconds, all tied to 3-minute seat holds | [13](#13-deep-dive-the-tatkal-rush) |
> | One berth sold twice | One customer charged twice, or one balance paid out twice | [11](#11-deep-dive-dual-booking-of-money) |
> | A retry creates a second ticket | A retry creates a second charge | [10](#10-deep-dive-idempotency-and-the-unknown-state) |
> | Payment races with seat expiry | A bank confirms after the payment expired | [12](#12-deep-dive-conflict-resolution) |

## Contents

1. [The problem in one minute](#1-the-problem-in-one-minute)
2. [Vocabulary](#2-vocabulary)
3. [Requirements](#3-requirements)
4. [Capacity estimation](#4-capacity-estimation)
5. [The eight decisions that shape the design](#5-the-eight-decisions-that-shape-the-design)
6. [High-level architecture](#6-high-level-architecture)
7. [Data model and storage](#7-data-model-and-storage)
8. [API design](#8-api-design)
9. [The payment lifecycle](#9-the-payment-lifecycle)
10. [Deep dive: idempotency and the unknown state](#10-deep-dive-idempotency-and-the-unknown-state)
11. [Deep dive: dual booking of money](#11-deep-dive-dual-booking-of-money)
12. [Deep dive: conflict resolution](#12-deep-dive-conflict-resolution)
13. [Deep dive: the Tatkal rush](#13-deep-dive-the-tatkal-rush)
14. [Deep dive: the ledger](#14-deep-dive-the-ledger)
15. [Settlement, reconciliation and payouts](#15-settlement-reconciliation-and-payouts)
16. [Refunds and disputes](#16-refunds-and-disputes)
17. [Webhooks to merchants](#17-webhooks-to-merchants)
18. [Provider routing and fraud](#18-provider-routing-and-fraud)
19. [Scalability and multi-region](#19-scalability-and-multi-region)
20. [Fault tolerance and graceful degradation](#20-fault-tolerance-and-graceful-degradation)
21. [Cross-cutting concerns](#21-cross-cutting-concerns)
22. [Edge case catalogue](#22-edge-case-catalogue)
23. [Testing](#23-testing)
24. [Trade-offs summary](#24-trade-offs-summary)
25. [Interview questions and answers](#25-interview-questions-and-answers)
26. [Sources](#26-sources)

---

## 1. The problem in one minute

A customer pays ₹1,000. The merchant should receive ₹980, and the platform keeps a ₹20 fee. It sounds like three database updates. It is hard for four reasons:

| Challenge | Why it is hard |
|---|---|
| **You do not control the money** | It moves inside banks and networks. You only send messages and wait for answers. |
| **Answers get lost** | A timeout does not mean failure. The customer may already have been charged. |
| **Mistakes are expensive** | A lost "like" is nothing. A double charge is a refund, a complaint and perhaps a regulator. |
| **It is never finished quickly** | A refund may come after 3 months, and a dispute later still. Records must stay correct for years. |

Throughput is **not** the main difficulty. The core idea fits in one sentence:

> **Record the intention before calling a bank, treat every missing answer as unknown, make every step safe to repeat, and prove with a balanced ledger that no money appeared or vanished.**

---

## 2. Vocabulary

| Term | Meaning |
|---|---|
| **Payment (intent)** | "This customer wants to pay this amount for this order." It may need several tries |
| **Attempt** | One try with one method through one provider |
| **Authorise** | The bank reserves the money |
| **Capture** | The money is actually taken. Cards may do this later; UPI does both at once |
| **Void** | Cancel an authorisation before capture |
| **Refund** | Return captured money |
| **Dispute / chargeback** | The customer asks their *bank* to take the money back |
| **Issuer / acquirer** | The customer's bank / the merchant's side bank |
| **Provider** | Any outside party we send payments through: acquirer, UPI bank, wallet |
| **Settlement** | Providers actually send us the money, usually one or more days later |
| **Payout** | We send the merchant their money |
| **Ledger** | Permanent record of every movement, in balanced entries |
| **Reconciliation** | Comparing our records with those of banks |

---

## 3. Requirements

### 3.1 Functional

- Accept cards, UPI, net banking and wallets
- Authorise, capture, void, refund (full and partial)
- Let merchants query payments and receive webhooks
- Ledger, balances and payouts to merchants
- Daily reconciliation with providers
- Dispute handling
- Fraud checks and customer authentication (OTP, 3-D Secure, UPI PIN)

**Out of scope** (say so): lending, card issuing, cryptocurrency, tax calculation, subscription plans.

### 3.2 Non-functional

| Quality | Target |
|---|---|
| **Correctness** | No unexplained money. Every ledger transaction sums to zero. An invariant, not an SLO |
| **Double charges** | We never *cause* one. Any that slips through outside is detected and refunded automatically |
| **Availability of payment creation** | 99.999%, about 26 seconds a month |
| **Latency, p99** | Our own processing under 300 ms. The bank adds 1-3 s, and the customer's approval far more |
| **Durability** | No acknowledged payment is lost, even with a region (RPO 0) |
| **Webhook delay, p99** | Under 5 s when the merchant's server is healthy |
| **Auditability** | Any balance can be explained entry by entry, years later |
| **Security** | PCI DSS; card numbers isolated |

### 3.3 Consistency by data type

| Data | Model | Why |
|---|---|---|
| Payment state, ledger, spendable balance | Strong | Money |
| Merchant dashboard, analytics | Eventual, seconds | Display |
| Provider's state against ours | **Eventual by nature** | Two companies cannot share a transaction. Reconciliation closes the gap |

---

## 4. Capacity estimation

### 4.1 Public reference points

| Metric | Value |
|---|---|
| Stripe's peak, Black Friday weekend 2025 | Over 152,000 transactions a minute **(reported)**, about 2,500/s |
| Transactions over those four days | Over 578 million **(reported)** |
| Stripe's API uptime in that period | Over 99.9999% **(reported)** |
| Volume of businesses on Stripe, 2025 | $1.9 trillion **(reported)** |
| Peak API requests, 2023 | 27,395/s **(reported)**, at 93,304 transactions/min. That is ~18 requests per transaction |
| UPI across all of India, November 2026 | About 824 million payments a day **(reported)**, ~9,500/s on average |

### 4.2 Design targets

| Metric | Calculation | Target |
|---|---|---|
| Payments, burst | ~4x the reported peak | **10,000/s** |
| API requests | 10,000 x ~15 | **150,000/s** |
| Database rows | 10,000 x ~12 (payment, attempt, ledger, idempotency, outbox) | 120,000/s |
| Shards | 120,000 / 4,000 = 30 | **64** |
| Webhooks | 10,000 x 4 | 40,000/s |
| Storage | 60M payments/day x 10 KB | 600 GB/day, ~220 TB/year before copies |
| Waiting payments | 10,000/s x 60 s of customer time | **600,000 open at once** |

**What this tells us**

- 10,000/s is moderate. Any design that shards sensibly can do it.
- The *waiting* dominates: a payment spends milliseconds with us and up to minutes with a bank or customer. **Never hold a thread or database transaction while waiting.**
- One very large merchant can be a third of all traffic. Hot spots matter more than totals.

> **Say this in the interview:** *"Throughput is not what makes this difficult. The difficulty is that every external call can fail in a way that hides whether it worked. I will spend my time there."*

---

## 5. The eight decisions that shape the design

| # | Decision | Why |
|---|---|---|
| 1 | **Write first, then call.** | After a crash we know what we may have sent. |
| 2 | **"Unknown" is a real state.** | Treating a timeout as failure is how double charges happen. |
| 3 | **Idempotency at every hop.** | Everything is retried by somebody. |
| 4 | **One live attempt per payment.** | Two tries in parallel may both succeed. |
| 5 | **Facts are stored, status is computed.** | Late and disordered messages then cannot corrupt anything. |
| 6 | **Double-entry, append-only ledger.** | Errors become visible, and history cannot be edited. |
| 7 | **Reconcile everything.** | The only defence against what we never heard about. |
| 8 | **Isolate by merchant, bank and card data.** | One failing party must not affect the others, and fewer systems touch card numbers. |

---

## 6. High-level architecture

```mermaid
flowchart TB
    CU["Customer's browser or app"] -->|"card details go here only"| VLT["Card vault<br/>separate, PCI zone"]
    M["Merchant server"] --> GW["API gateway<br/>keys, limits, versioning"]

    subgraph CORE["Payment core"]
        GW --> PS["Payment service<br/>state, idempotency"]
        PS --> RISK["Fraud checks"]
        PS --> RT["Provider router"]
        RT --> CON["Provider connectors<br/>one pool per provider"]
        RF["Refunds and disputes"] --> CON
    end

    VLT --> CON
    CON <--> EXT["Banks, card networks, UPI, wallets"]
    EXT -->|"callbacks"| CB["Callback receiver"]
    CB --> PS

    PS --> DB[("Payment and journal DB<br/>sharded")]
    RF --> DB
    DB -->|"outbox / CDC"| K[["Kafka"]]
    K --> WH["Webhook sender"] --> M
    K --> BAL["Balance builder"] --> BDB[("Merchant balances")]
    K --> AN["Analytics, dashboard"]
    BDB --> PO["Payouts"] --> CON

    FILE["Settlement files"] --> REC["Reconciliation"]
    DB --> REC
    REC --> OPS["Exceptions queue"]
```

| Component | Job |
|---|---|
| **Card vault** | The only place with card numbers. Others see a token such as `tok_91` |
| **Payment service** | Owns payment state. Decides, never waits |
| **Provider connectors** | Translate to each provider's format. Each has its own limits, timeouts and circuit breaker |
| **Callback receiver** | Verifies, stores and acknowledges provider messages quickly |
| **Balance builder** | Adds up ledger entries per merchant |
| **Reconciliation** | Compares our books with everyone else's |

---

## 7. Data model and storage

```mermaid
erDiagram
    MERCHANT ||--o{ PAYMENT : receives
    PAYMENT ||--o{ ATTEMPT : "tried by"
    PAYMENT ||--o{ REFUND : "returned by"
    PAYMENT ||--o{ DISPUTE : "challenged by"
    PAYMENT ||--o{ PROVIDER_FACT : "described by"
    LEDGER_TXN ||--|{ LEDGER_ENTRY : "balanced by"
    MERCHANT ||--|| BALANCE : has
    MERCHANT ||--o{ PAYOUT : "is paid by"

    PAYMENT {
        string payment_id PK "shard is encoded"
        string merchant_id
        string merchant_ref "order number"
        bigint amount "minor units"
        string currency
        bigint captured
        bigint returned "refunds plus disputes"
        string status
        datetime expires_at
    }
    ATTEMPT {
        string attempt_id PK "also sent to the provider"
        string payment_id FK
        string provider
        string provider_ref
        string state "SENT, UNKNOWN, CAPTURED, FAILED"
    }
    PROVIDER_FACT {
        string provider PK
        string event_id PK
        string attempt_id FK
        string kind
        bigint amount
    }
    LEDGER_TXN {
        string txn_id PK
        string kind
        string source_id
    }
    LEDGER_ENTRY {
        string txn_id PK
        int line PK
        string account
        string currency
        bigint amount
    }
    BALANCE {
        string account PK
        bigint available
    }
    PAYOUT {
        string payout_id PK
        string merchant_id
        string cycle
        bigint amount
        string state
    }
```

### 7.1 Money rules

- **Integers in the smallest unit**: ₹1,000.00 is `100000` paise. Never floating point.
- **Always keep the currency with the amount.** Not all have two decimals: the yen has none, the Kuwaiti dinar has three.
- **Splitting must not lose a paisa.** Dividing ₹100 by three gives 33.34 + 33.33 + 33.33:

```python
def split(total, weights):
    """Split an integer amount by weights. The parts always add up to the total."""
    whole = sum(weights)
    parts = [total * w // whole for w in weights]
    rest = [total * w % whole for w in weights]
    for i in sorted(range(len(weights)), key=lambda i: -rest[i])[: total - sum(parts)]:
        parts[i] += 1
    return parts
```

### 7.2 How to shard

| Key | Good | Bad |
|---|---|---|
| `merchant_id` | All of a merchant's data together | **A large merchant overloads one shard at 10:00** |
| Random `payment_id` | Even load | Two requests for one order land on different shards, so no unique rule can catch them |
| **`hash(merchant_id, merchant_ref)`** (chosen) | Even load, **and** the same order always reaches the same shard | Listing by merchant needs a separate view |

`merchant_ref` is the merchant's order number. If it is missing, we use the idempotency key. The shard number is part of `payment_id`, so later calls find it without a lookup. Merchant lists come from a projection built from events, a few seconds behind.

The idempotency record, payment, attempts, facts and ledger transaction are **on one shard, so they are saved in one local transaction.** This is the most valuable property of the whole layout.

---

## 8. API design

| API | Purpose |
|---|---|
| `POST /v1/payments` | Create, with amount, currency, order number |
| `POST /v1/payments/{id}/confirm` | Try with a method |
| `POST /v1/payments/{id}/capture` | Take authorised money, fully or partly |
| `POST /v1/payments/{id}/cancel` | Cancel or void |
| `POST /v1/payments/{id}/refunds` | Return money |
| `GET /v1/payments/{id}` | **The truth**, if a webhook was missed |
| `GET /v1/balance`, `POST /v1/payouts` | Merchant money |

```http
POST /v1/payments
Authorization: Bearer sk_live_...
Idempotency-Key: 5d1c0f7e-...

{ "amount": 100000, "currency": "INR", "merchantRef": "PNR-HOLD-8812",
  "expiresInSeconds": 150, "onLateSuccess": "REFUND" }
```

| Response | Meaning | Merchant should |
|---|---|---|
| `201` | Created | Continue |
| `200`, same body as before | Recognised retry | Continue |
| `202 PROCESSING` | **Result not known yet** | Wait for the webhook or query. Do *not* create a new payment |
| `402 DECLINED` | The bank said no | Offer another method |
| `409 IN_PROGRESS` | Same key is being processed now | Retry shortly |
| `422 KEY_REUSED` | Same key, different content | Fix the bug |
| `429`, `503` | Too much load | Back off, **same key** |

`expiresInSeconds` and `onLateSuccess` matter for Tatkal: the merchant says how long the seat is held and what to do with late money.

---

## 9. The payment lifecycle

### 9.1 States

```mermaid
stateDiagram-v2
    [*] --> CREATED
    CREATED --> PROCESSING: Attempt sent
    PROCESSING --> NEEDS_ACTION: OTP or UPI approval
    NEEDS_ACTION --> PROCESSING: Customer acted
    PROCESSING --> AUTHORISED: Bank reserved the money
    PROCESSING --> SUCCEEDED: Captured at once
    PROCESSING --> CREATED: Definite decline, may try again
    PROCESSING --> UNKNOWN: No answer
    UNKNOWN --> SUCCEEDED: Provider says captured
    UNKNOWN --> CREATED: Provider says not charged
    AUTHORISED --> SUCCEEDED: Capture
    AUTHORISED --> CANCELLED: Void, or hold ran out
    CREATED --> CANCELLED: Merchant cancels
    CREATED --> EXPIRED: Time over
    EXPIRED --> LATE_REFUND: Late success, policy is refund
    SUCCEEDED --> PARTLY_RETURNED: Partial refund
    SUCCEEDED --> RETURNED: Full refund or lost dispute
    PARTLY_RETURNED --> RETURNED
```

### 9.2 A UPI payment, step by step

```mermaid
sequenceDiagram
    autonumber
    participant M as Merchant
    participant P as Payment service
    participant D as Database
    participant X as Provider
    actor C as Customer

    M->>P: Create and confirm (idempotency key)
    P->>D: Save payment, attempt A1 = SENT, idempotency key
    Note over P,D: Committed BEFORE calling anyone
    P->>X: Collect 1,000, reference A1
    X-->>P: Accepted, waiting for customer
    P-->>M: NEEDS_ACTION
    X->>C: Approve?
    C->>X: Enters UPI PIN
    X->>P: Callback: A1 captured
    P->>D: One transaction: fact, status, ledger entries, outbox
    P-->>X: 200 OK
    P--)M: Webhook: payment succeeded
    M->>M: Issue the ticket
```

Step 2 is the key. If the server dies after step 3, a recovery worker finds attempt A1 in state `SENT` and **asks the provider about A1**. Without step 2, nobody would know that a charge might exist.

---

## 10. Deep dive: idempotency and the unknown state

### 10.1 The three outcomes of a call

```mermaid
flowchart TD
    A["Send charge A1"] --> B{"Answer?"}
    B -->|"Yes: captured"| C["SUCCEEDED"]
    B -->|"Yes: declined"| D["Safe to try<br/>another method"]
    B -->|"Timeout, reset, 500"| E["UNKNOWN"]
    E --> F["Ask: what happened to A1?"]
    F -->|"captured"| C
    F -->|"declined, or closed as failed"| D
    F -->|"still pending or no answer"| G["Wait and ask again<br/>5 s, 15 s, 60 s, ..."]
    G --> F
    G -->|"payment expired"| H["Tell merchant: expired<br/>Keep asking in the background"]
    H -->|"later: captured"| I["Refund automatically"]
```

**"Not found" is not "declined".** The request could still be in a queue. Accept it as final only if the provider guarantees it, or after we cancel A1 and that cancellation is confirmed.

### 10.2 Idempotency at our API

```sql
CREATE TABLE idempotency (
  merchant_id  text        NOT NULL,
  key          text        NOT NULL,
  request_hash text        NOT NULL,
  response     jsonb,                        -- NULL while running
  locked_until timestamptz NOT NULL,
  PRIMARY KEY (merchant_id, key)
);

INSERT INTO idempotency (merchant_id, key, request_hash, locked_until)
VALUES (:merchant, :key, :hash, now() + interval '60 seconds')
ON CONFLICT DO NOTHING;
```

| Result of the insert | Action |
|---|---|
| 1 row | New request: continue |
| 0 rows, different `request_hash` | `422`, same key for different content |
| 0 rows, response present | Return the saved response |
| 0 rows, no response, lock valid | `409`, already running |
| 0 rows, no response, lock expired | The earlier server died. Take over and **resume from the saved payment state**, never from the beginning |

Stripe's documentation describes a similar contract: parameters are compared with the original, and keys may be removed after at least 24 hours **(reported)**. Because keys disappear, `merchant_ref` gives a second, permanent protection (section 11).

### 10.3 Idempotency on every hop

| Hop | Key |
|---|---|
| Customer's double click | Button disabled, same payment ID |
| Merchant to us | `Idempotency-Key`, plus `merchant_ref` |
| Us to the provider | `attempt_id`, identical on every resend |
| Provider callback to us | `(provider, event_id)` |
| Our event to our consumers | Event ID, saved with the effect |
| Us to the merchant's webhook | Event ID; the merchant must check it |
| Ledger | `(kind, source_id)` |

> **"Exactly once" does not exist across a network.** What we build is *at least once* delivery plus *idempotent* handling, giving an exactly-once **effect**.

---

## 11. Deep dive: dual booking of money

"Double payment" is really **eight** different problems. Naming them is the best way to impress here.

| # | Form | Example | Main defence |
|---|---|---|---|
| 1 | **Same request twice** | Merchant retries after a timeout | Idempotency key |
| 2 | **Same order, two payments** | Merchant's bug creates a new key per retry | Unique `merchant_ref` |
| 3 | **Same payment, two attempts** | UPI is slow, the customer also pays by card | One live attempt |
| 4 | **Failover charge** | Provider A times out, we try provider B, both succeed | Never fail over while unknown |
| 5 | **Delivered twice** | A webhook repeats, the merchant ships twice | Event ID, state check |
| 6 | **Refunded twice** | Two agents click refund, or refund plus chargeback | Guarded amount |
| 7 | **Paid out twice** | The payout job runs twice | Unique payout cycle |
| 8 | **Balance spent twice** | A refund and a payout use the same ₹1,000 | Guarded balance |

### 11.1 Forms 2 and 3: rules in the database

```sql
CREATE TABLE payment (
  payment_id   text   PRIMARY KEY,
  merchant_id  text   NOT NULL,
  merchant_ref text   NOT NULL,
  amount       bigint NOT NULL CHECK (amount > 0),
  currency     text   NOT NULL,
  captured     bigint NOT NULL DEFAULT 0,
  returned     bigint NOT NULL DEFAULT 0,
  status       text   NOT NULL,
  UNIQUE (merchant_id, merchant_ref),              -- one payment per order
  CHECK (captured BETWEEN 0 AND amount),
  CHECK (returned BETWEEN 0 AND captured)          -- never return more than taken
);

CREATE TABLE attempt (
  attempt_id text PRIMARY KEY,
  payment_id text NOT NULL REFERENCES payment,
  provider   text NOT NULL,
  state      text NOT NULL
);

CREATE UNIQUE INDEX one_live_attempt ON attempt (payment_id)
 WHERE state IN ('SENT', 'UNKNOWN', 'AUTHORISED', 'CAPTURED');
```

A second attempt is possible only after the first is **definitely** `FAILED` or `CANCELLED`. An `UNKNOWN` one blocks it.

**That creates a real dilemma.** The customer sees "UPI is not responding" and wants to pay by card *now*.

| Option | Effect |
|---|---|
| Make them wait until the first is resolved | No double charge, but lost sales |
| **Cancel the first at the provider; allow a new one once that is confirmed** (default) | Usually 1-2 seconds |
| Allow both, refund the second automatically | Best conversion, but some people are charged twice for a while. Offer only with merchant consent and clear text on the screen |

### 11.2 When two still succeed

A customer may approve an old UPI request after we marked it failed. So we need a safety net *behind* the prevention:

```mermaid
sequenceDiagram
    autonumber
    actor C as Customer
    participant P as Payment service
    participant A as Provider A (UPI)
    participant B as Provider B (card)

    P->>A: Attempt A1
    A-->>P: Failed: customer did not respond
    P->>B: Attempt B1
    B-->>P: Captured
    Note over P: Payment SUCCEEDED through B1
    C->>A: Approves the old request
    A->>P: Callback: A1 captured
    P->>P: Payment is already paid. Record A1's money in the ledger as "surplus"
    P->>A: Refund A1
    P--)C: You were charged twice. One is being returned
```

Note that the surplus is **recorded**, not ignored. The money really arrived, so the books must show it. Attempt A1 gets its own state, `SURPLUS`, with its own ledger account. It is not counted in the payment's `captured` amount, so the rules in 11.1 still hold.

### 11.3 Form 4: the failover trap

"If provider A fails, try provider B" is a popular interview answer and often wrong.

| Provider A's result | Try B? |
|---|---|
| Connection refused, never sent | Yes |
| Definite decline: technical | Yes |
| Definite decline: insufficient funds, stolen card | No, it will not help and hurts our reputation |
| **Timeout after sending** | **No.** First find out |

### 11.4 Forms 6 and 8: guarded amounts

```sql
-- Refund: reserve the amount BEFORE asking the provider
UPDATE payment SET returned = returned + :amount
 WHERE payment_id = :id AND returned + :amount <= captured;
-- 0 rows: refuse

-- Spend from a merchant's balance: payout, refund or fee
UPDATE balance SET available = available - :amount
 WHERE account = :account AND available >= :amount;
-- 0 rows: not enough money
```

Checking and changing are one atomic statement, as with the last berth on a train. Refund and chargeback share the column `returned`, so together they cannot exceed the captured amount.

If the provider **definitely** rejects the refund, the reserved amount is released again. If the answer is unknown, it stays reserved.

### 11.5 Form 7: payouts

```sql
CREATE TABLE payout (
  payout_id   text   PRIMARY KEY,
  merchant_id text   NOT NULL,
  cycle       text   NOT NULL,          -- for example '2026-12-30'
  amount      bigint NOT NULL CHECK (amount > 0),
  state       text   NOT NULL,          -- CREATED, SENT, UNKNOWN, PAID, FAILED
  UNIQUE (merchant_id, cycle)
);
```

A job that runs twice hits the unique rule. A payout with an unknown result is **queried, never resent under a new reference**. A wrong payout is worse than a wrong charge, because money sent out may never come back.

---

## 12. Deep dive: conflict resolution

### 12.1 Four witnesses, one payment

For one payment we may hear from four sources, in any order, more than once, and they may disagree:

| Witness | Speed | Trust |
|---|---|---|
| Direct response | Immediate | Good, but often lost |
| Callback | Seconds | Good after checking the signature |
| Status query | On demand | Good |
| **Settlement file** | Next day | **Highest: this is the actual money** |

### 12.2 Store facts, compute status

The fragile method is `UPDATE status = 'FAILED'` whenever a message says so. A delayed message can then overwrite a success.

Instead, each message becomes a **fact** that is added once and never changed. Status is *calculated from all facts*, so the order of arrival cannot matter:

```python
def status(facts):
    """facts: {event_id: (kind, amount)}. The same facts always give the same answer."""
    total = lambda *kinds: sum(a for k, a in facts.values() if k in kinds)
    kinds = {k for k, _ in facts.values()}
    captured = total("captured")
    returned = total("refunded", "charged_back") - total("dispute_won")
    if captured:
        if returned >= captured:
            return "RETURNED"
        return "PARTLY_RETURNED" if returned > 0 else "SUCCEEDED"
    if returned > 0:
        return "REVIEW"                       # a refund, but no capture heard of yet
    if "voided" in kinds:
        return "CANCELLED"
    if "authorised" in kinds:
        return "AUTHORISED"
    if "declined" in kinds:
        return "DECLINED"
    return "PROCESSING"
```

- **Duplicates vanish**, because the event ID is the key.
- **Order is irrelevant.** "Refunded" before "captured" gives the right result once both are there.
- **Money beats words.** A capture outranks a decline, since captured money needs an owner.

This is evaluated per attempt. The payment combines its attempts, and more than one captured attempt triggers the surplus refund of 11.2.

### 12.3 Two commands at once

*Facts* come from outside and are merged. *Commands* come from us and must be **ordered**. The merchant cancels while a capture is being sent:

```mermaid
sequenceDiagram
    autonumber
    participant M1 as Merchant: capture
    participant P as Payment row (version 7)
    participant M2 as Merchant: cancel

    M1->>P: Capture, if AUTHORISED and version 7
    M2->>P: Cancel, if AUTHORISED and version 7
    P-->>M1: OK: CAPTURING, version 8
    P-->>M2: Refused: already capturing. Use a refund
    Note over P: Exactly one command wins, before any bank is called
```

The rule: **claim the transition in the database first, then call the provider.** If you call first, both calls may go out.

### 12.4 Conflict catalogue

| Conflict | Rule | Loser's outcome |
|---|---|---|
| Capture and cancel together | First to claim the row | "Use a refund" or "already cancelled" |
| Late success after expiry | Merchant's policy: refund or accept | Automatic refund by default |
| Decline arrives after capture | Capture wins; verify with a query | Alert if the provider contradicts itself |
| Two partial refunds exceed the total | Guarded amount | The second is refused |
| Refund and chargeback together | Shared limit; contest the dispute with proof of refund | One return only |
| Refund and payout want the same money | Guarded balance | Payout reduced, or refund waits for funds |
| Callback amount differs from ours | **Never mark as paid.** Hold for review | Exceptions queue |
| Provider: captured. File: not present | Wait for the next file, then claim from the provider | Money marked as "in dispute with provider" |
| File: present. We: unknown | Money is real: create the fact | Settle or refund |
| Price changed during payment | Amount was fixed when created | New payment needed |
| Exchange rate moved | Rate locked in a quote with expiry | New quote |
| Two operators fix one exception | Case is claimed by one, second person approves | Refused |

### 12.5 Corrections never erase

A wrong ledger entry is fixed by a **reversing entry** that points to it, plus the correct one. Nothing is ever updated or deleted. An auditor can see the mistake, who corrected it and when.

---

## 13. Deep dive: the Tatkal rush

At 10:00 a railway merchant opens Tatkal. Its payments jump from 50/s to perhaps 5,000/s. Each belongs to a berth that is held for **3 minutes**. India's railway site has reported a peak of 31,814 *tickets* in one minute **(reported)**, and there are many more payment tries than tickets.

### 13.1 What is special

| Normal sale | Tatkal |
|---|---|
| Late payment is annoying | **Late payment is worthless:** the berth has gone |
| Failed payment can be retried in an hour | There are about 150 seconds |
| Load is spread over banks | A few large banks receive most of it at once |
| Any merchant | **One** merchant: one account, one webhook address, one ledger row |

### 13.2 The clock

```mermaid
gantt
    title One Tatkal payment within a 3 minute berth hold
    dateFormat mm:ss
    axisFormat %M:%S
    section Merchant
    Berth held                          :a1, 00:00, 180s
    section Customer
    May pay                             :a2, 00:00, 150s
    section Us
    Status checks if no answer          :a3, 00:10, 160s
    Safety gap for slow confirmations   :crit, a4, 02:30, 30s
    Late success is refunded            :a5, 03:00, 60s
```

- The payment **expires at 2:30**, before the berth does at 3:00. The merchant sets this with `expiresInSeconds`.
- The provider request gets the same expiry, so that the customer cannot approve it later. Not every provider honours this, so late success is still possible.
- After 3:00, `onLateSuccess: REFUND` returns the money **without the merchant doing anything**. During a rush, the merchant's own systems are the least able to clean up.

### 13.3 The banks are the bottleneck

We can add servers. We cannot add capacity at a bank.

```mermaid
flowchart LR
    IN["5,000 payments/s"] --> LIM{"Limiter per bank<br/>and provider"}
    LIM -->|"Bank A: healthy"| A["Send now"]
    LIM -->|"Bank B: near its limit"| B["Short queue,<br/>only if time remains"]
    LIM -->|"Bank C: failing"| C["Do not send"]
    B -->|"would miss 2:30"| C
    C --> D["Tell the customer at once:<br/>use another method"]
    H["Success rate per bank,<br/>every few seconds"] --> LIM
```

- **A quick, honest refusal beats a slow failure.** At 10:00:20 the customer can still switch. At 10:02:50 it is over.
- Show health *before* the choice: "Bank C is slow right now".
- **Do not send work that is already too late.** Each queue entry carries its deadline.
- Never overload a struggling bank with retries. That turns slowness into an outage.

### 13.4 The best fix: take payment out of the rush

| Method | Time at 10:00 |
|---|---|
| UPI approval or card with OTP | 20-90 s |
| Saved card, step-up only when risky, where rules allow | 5-15 s |
| **Wallet funded beforehand** | Under 1 s |
| **Amount blocked beforehand, charged on success** | Under 1 s |

The customer authenticates at 9:50, in peace. At 10:00 only an internal ledger movement or a capture remains. This is the strongest suggestion you can make in the interview, because it *removes* the problem.

### 13.5 One hot merchant

| Hot spot | Solution |
|---|---|
| Shard | Payments are spread by order number, not by merchant (section 7.2) |
| **Ledger account** | 5,000/s on one balance row is impossible. Entries are appended to many shards, and the balance is added up in batches (section 14.3) |
| API | Quotas and separate capacity, so other merchants do not notice |
| Webhooks | Own queue. If the merchant's server is slow, only their queue grows |
| Risk rules | A sudden spike looks like an attack. Planned events are registered in advance |

### 13.6 Webhooks arrive late just when they matter

The merchant's server is also under load at 10:00. So:

- Payment results have priority over reports and other events.
- The merchant should also **query** any payment with no result shortly before the hold ends.
- The customer returning to the merchant's page triggers a query as well. A returning browser is a *hint*, never proof of payment.

### 13.7 The same pattern elsewhere

Sales at midnight, concert tickets, salary day, and **our own** monthly subscriptions. Many merchants bill at 00:00 on the 1st. That rush is self-made, so spread it over hours.

---

## 14. Deep dive: the ledger

### 14.1 Double entry

Money never appears or vanishes. It moves between accounts. Each transaction has entries that **sum to zero**.

A ticket for ₹1,000, with a ₹20 fee for us and a ₹5 cost to the network. Positive means "into this account" for assets we hold, negative means what we owe or have earned:

| Step | Account | Amount (₹) |
|---|---|---|
| **Captured** | Receivable from provider | +1,000 |
| | Owed to merchant | -980 |
| | Fee income | -20 |
| **Provider settles** | Bank | +995 |
| | Network cost | +5 |
| | Receivable from provider | -1,000 |
| **Payout** | Owed to merchant | +980 |
| | Bank | -980 |

Every step sums to zero. At the end, the bank holds +15, which is exactly income 20 minus cost 5.

**Why not simply `balance = balance - 1000`?** If that is wrong, nobody can tell when, why or by how much. With entries, the error is visible and located.

### 14.2 Let the database enforce it

```sql
CREATE TABLE ledger_txn (
  txn_id    text PRIMARY KEY,
  kind      text NOT NULL,             -- CAPTURE, SETTLE, REFUND, PAYOUT
  source_id text NOT NULL,
  UNIQUE (kind, source_id)             -- the same event is never booked twice
);

CREATE TABLE ledger_entry (
  txn_id   text   NOT NULL REFERENCES ledger_txn,
  line     int    NOT NULL,
  account  text   NOT NULL,
  currency text   NOT NULL,
  amount   bigint NOT NULL CHECK (amount <> 0),
  PRIMARY KEY (txn_id, line)
);

CREATE FUNCTION must_balance() RETURNS trigger LANGUAGE plpgsql AS $$
BEGIN
  IF EXISTS (SELECT 1 FROM ledger_entry WHERE txn_id = NEW.txn_id
             GROUP BY currency HAVING sum(amount) <> 0) THEN
    RAISE EXCEPTION 'ledger transaction % does not balance', NEW.txn_id;
  END IF;
  RETURN NULL;
END $$;

CREATE CONSTRAINT TRIGGER balanced
  AFTER INSERT ON ledger_entry
  DEFERRABLE INITIALLY DEFERRED                -- checked at commit
  FOR EACH ROW EXECUTE FUNCTION must_balance();
```

The application's database user has no right to update or delete these tables. The balance is checked **per currency**: +100 rupees and -100 dollars do not balance. An exchange uses two balanced pairs through a currency account.

### 14.3 Hot accounts

```mermaid
flowchart LR
    P1["Shard 1<br/>entries"] --> AG["Balance builder<br/>adds up every second"]
    P2["Shard 2<br/>entries"] --> AG
    P3["Shard 64<br/>entries"] --> AG
    AG -->|"one credit per batch,<br/>with batch ID"| B[("Balance row<br/>available, at least 0")]
    B -->|"guarded debit"| O["Payouts, refunds"]
```

- **Credits** (thousands per second) are entries, appended in parallel with no contention. They reach the balance row in batches.
- **Debits** (few) use the guarded update, so the balance cannot go negative.
- Each batch has an ID, `(source shard, position)`, saved with the credit, so a repeated batch is not counted twice.
- The balance is always slightly *low*, never high. **That is the safe direction:** a merchant might wait a second longer, but can never spend money that does not exist.

### 14.4 Does the balance row match the entries?

A job constantly recomputes balances from the entries and compares them. A difference stops payouts for that merchant and raises an alert. **The entries are the truth, the balance is a cache.**

---

## 15. Settlement, reconciliation and payouts

### 15.1 Three-way matching

```mermaid
flowchart LR
    A["Our payments<br/>what we believe"] --> R{"Match by reference,<br/>amount, currency"}
    B["Provider's file<br/>what they claim"] --> R
    C["Bank statement<br/>what arrived"] --> R
    R -->|"all agree, ~99.9%"| OK["Settled"]
    R -->|"we have it, they do not"| X1["Wait a day, then claim"]
    R -->|"they have it, we do not"| X2["Lost callback:<br/>create fact, settle or refund"]
    R -->|"amounts differ"| X3["Fee, exchange rate or error:<br/>review"]
```

| Principle | Reason |
|---|---|
| Match by our `attempt_id`, not by amount and time | Two people often pay the same amount in one minute |
| Every difference becomes a **case** with an owner and age | Unexplained differences grow |
| Small known differences are booked automatically to a named account | So people see only what is unusual |
| Files may be late, repeated or corrected | Each file has an ID and checksum; loading twice changes nothing |

**At 60 million payments a day, 0.1% unmatched is 60,000 cases.** So automatic rules are essential, and "we check it manually" is not an answer.

### 15.2 Payouts

```mermaid
stateDiagram-v2
    [*] --> CREATED: Balance reduced, ledger entry
    CREATED --> SENT: File or API call with our reference
    SENT --> PAID: Bank confirms
    SENT --> UNKNOWN: No answer
    UNKNOWN --> PAID: Query or statement
    UNKNOWN --> FAILED: Bank confirms not paid
    SENT --> FAILED: Wrong account number
    FAILED --> [*]: Balance credited back
    PAID --> RETURNED: Bank sends it back later
    RETURNED --> [*]: Balance credited back
```

- Take the money from the balance **first**, then send it.
- Keep a **reserve** for risky merchants, because refunds and disputes come later.
- **Changing the payout account** is a favourite fraud. Require step-up authentication, notify the old contact and wait a day.
- Respect bank holidays and cut-off times.
- Merchant money sits in a separate account, never mixed with our own. In India, non-bank aggregators must use an escrow account, with settlement times agreed in the merchant contract **(reported)**.

---

## 16. Refunds and disputes

### 16.1 Refunds

| Case | Handling |
|---|---|
| Before capture | Void instead. The customer never sees a charge |
| Several partial refunds | Guarded total |
| Merchant's balance too low | Wait, take from the next sales, or use the reserve. Decided by contract |
| Card has expired | Bank usually forwards it; if refused, use another route |
| Provider says "unknown" | Query. Amount stays reserved |
| Ticket cancelled partly | Refund amount is decided by the *merchant's* rules, we only execute |

**A refund is a new payment in the other direction**, not the deletion of the old one. It has its own states, attempts, retries and ledger entries.

### 16.2 Disputes

```mermaid
stateDiagram-v2
    [*] --> OPEN: Bank takes the money back
    OPEN --> EVIDENCE: Merchant contests in time
    OPEN --> LOST: No answer by the deadline
    EVIDENCE --> WON: Bank agrees
    EVIDENCE --> LOST: Bank disagrees
    WON --> [*]: Money returned to merchant
    LOST --> [*]: Merchant pays amount and fee
```

- The money leaves *us* first. If the merchant has disappeared, **we** carry the loss. That is why we check merchants before accepting them.
- Collect evidence automatically: login, delivery, device, earlier purchases.
- Before refunding, check for an open dispute, otherwise the customer may be paid twice.

---

## 17. Webhooks to merchants

```mermaid
flowchart LR
    O[("Outbox")] --> K[["Kafka"]] --> D["Dispatcher"]
    D --> Q1["Queue: merchant 1"]
    D --> Q2["Queue: merchant 2"]
    Q1 --> S["Sender<br/>signs, 10 s timeout"]
    Q2 --> S
    S -->|"2xx"| OK["Done"]
    S -->|"error"| R["Retry with growing delay,<br/>up to 3 days"]
    R --> S
    R -->|"gives up"| X["Marked failed<br/>merchant can replay"]
```

| Promise | Detail |
|---|---|
| **At least once** | Duplicates happen. The merchant must remember event IDs |
| **No guaranteed order** | "Refunded" can arrive before "succeeded" |
| **Signed** | HMAC of timestamp and body, with an old-message limit |
| **Small** | Send the ID and type; the merchant fetches the current state |

Stripe documents the same behaviour: possible duplicates, no guaranteed order, and retries for up to three days **(reported)**.

```python
import hashlib, hmac

def sign(secret, body, timestamp):
    message = str(timestamp).encode() + b"." + body
    return hmac.new(secret, message, hashlib.sha256).hexdigest()

def verify(secrets, body, timestamp, signature, now, tolerance=300):
    """Several secrets are allowed, so a key can be changed without downtime."""
    fresh = abs(now - timestamp) <= tolerance
    known = any(hmac.compare_digest(sign(s, body, timestamp), signature) for s in secrets)
    return fresh and known
```

**On the merchant's side:** verify, save, reply `200` at once, *then* work. And never trust amounts in the browser.

**Security of sending:** merchants choose the URL, so an attacker could enter an internal address (SSRF). Send from an isolated network, block private addresses after DNS lookup, and do not follow redirects.

---

## 18. Provider routing and fraud

### 18.1 Routing

The router ranks providers for *this* payment by recent success rate, cost, supported features and remaining capacity. Success is measured per **provider + method + issuing bank**, because one bank's problem must not remove a healthy provider.

- **Circuit breaker:** open when technical failures rise. "Insufficient funds" is not a failure of the provider.
- **Explore a little:** send ~1% to others, otherwise you never notice that they have recovered.
- **Change gradually.** Moving everything at once overloads the next provider.
- Refunds always go **through the original provider**.

### 18.2 Fraud

```mermaid
flowchart LR
    P["Payment"] --> F["Features<br/>device, speed, history"]
    F --> S["Score, under 100 ms"]
    S -->|"low risk"| A["Allow"]
    S -->|"unclear"| B["Ask for more proof<br/>3-D Secure, OTP"]
    S -->|"high risk"| C["Block"]
    A & B & C --> L["Learn from<br/>later disputes"]
```

- **Both mistakes cost money:** missed fraud is a chargeback, a wrongly blocked customer is a lost sale.
- **Card testing:** criminals try thousands of stolen cards with tiny amounts. Watch the decline rate per merchant, device and card range.
- **If scoring is down:** use simple rules by amount. Small payments pass, large ones need extra authentication.
- Labels arrive weeks later, as disputes. Keep the features *as they were at decision time* for training.
- **India:** the RBI requires two-factor authentication for digital payments; its 2025 directions took effect on 1 April 2026 **(reported)**.

---

## 19. Scalability and multi-region

### 19.1 Cells

```mermaid
flowchart TB
    R["Router<br/>by payment ID or order number"] --> C1 & C2 & C3
    subgraph C1["Cell 1"]
        A1["Payment core"] --> D1[("Shards 1-20")]
    end
    subgraph C2["Cell 2"]
        A2["Payment core"] --> D2[("Shards 21-40")]
    end
    subgraph C3["Cell 3"]
        A3["Payment core"] --> D3[("Shards 41-64")]
    end
    C1 & C2 & C3 --> LIM["Shared limits per bank"]
    LIM --> CON["Provider connectors"]
```

A bad release or database affects one cell, which is a third of traffic and not all of it. The limits per bank are shared, because the bank sees the sum of all cells.

### 19.2 Regions

| Question | Answer |
|---|---|
| **Replication** | Synchronous to a second region for payments and ledger |
| **Is it not too slow?** | It adds ~20-40 ms to a process where the bank takes 1-3 *seconds*. Nobody notices |
| **Who writes?** | One home region per shard. A retry through another region is forwarded home, or idempotency would fail |
| **Data location** | India requires payment data to be stored in India, so both copies are in Indian regions |

```mermaid
sequenceDiagram
    autonumber
    participant R1 as Region 1 (home)
    participant W as Witness
    participant R2 as Region 2 (copy)
    participant X as Providers

    R1-xW: Region 1 is lost
    W->>R2: Take over, new epoch
    R2->>R2: Old region's writes are refused from now on
    R2->>R2: List attempts in SENT or UNKNOWN
    R2->>X: What happened to these attempts?
    X-->>R2: Captured, declined, pending
    R2->>R2: Record facts, continue normally
    Note over R2: Never resend blindly. Region 1 may have sent them already
```

**If the link between regions breaks,** we continue in the home region with local copies, raise an alert and block automatic failover until the copy has caught up. The alternative, stopping payments, is safer but contradicts 99.999%. Say aloud that this is a business decision.

### 19.3 Scaling by layer

| Layer | Approach |
|---|---|
| API and core | Stateless; scale out, and ahead of known events |
| Waiting payments | Rows and timers, not threads. 600,000 waiting rows cost almost nothing |
| Database | 64 shards by order number; old data moves to cheaper storage |
| Balances | Batched credits |
| Card vault | Small, separate, own scaling and own on-call team |

---

## 20. Fault tolerance and graceful degradation

| Failure | Effect | Response |
|---|---|---|
| Server dies before calling the provider | Attempt is `SENT`, never sent | Worker queries: not known there. Close it safely, then retry |
| Server dies after calling | Result unknown | Worker queries |
| Provider slow | Payments wait | Its own pool fills; others unaffected; breaker opens |
| Provider down | A method missing | Route *new* payments elsewhere; unknown ones wait |
| Database primary lost | Seconds of errors on one shard | Standby takes over; same idempotency key makes retries safe |
| Kafka down | Webhooks and balances late | Outbox grows. **Payments continue** |
| Merchant's server down | Its webhooks wait | Retries for days; other merchants unaffected |
| Fraud service down | Weaker decisions | Simple rules |
| Vault down | No new cards | UPI and wallets continue |
| Settlement file late | Money not confirmed | Delay payouts for that amount |
| Ledger does not balance | Something is badly wrong | **Stop payouts for the affected accounts, wake someone** |

**Order of sacrifice:** reports and exports, then dashboards, then new merchant sign-ups, then payouts (a few hours' delay is acceptable), then refunds, then new payments. **Provider callbacks go last**, because they describe money that has *already moved*.

**When in doubt, fail towards "pending".** Do not say "failed", or the customer pays again. Do not say "paid", or the merchant ships for nothing.

**Safe retries:** only idempotent calls, growing random delays, at one layer, with a total budget. Three layers with three tries each make 27 calls.

---

## 21. Cross-cutting concerns

### 21.1 Security

| Concern | Approach |
|---|---|
| **Card numbers** | Sent from the customer's browser directly to the vault. Merchant and core see only tokens |
| **PCI DSS** | The vault is its own network, team and deployment. Everything outside is kept out of scope |
| **CVV** | Never stored after authorisation, not even encrypted |
| **Encryption** | TLS 1.3; envelope encryption with keys in hardware modules (HSM), rotated |
| **API keys** | Separate test and live, limited permissions, shown once, stored hashed. Scan public code for leaks |
| **Merchant A reading B's data** | Merchant ID comes from the key, never from the request |
| **Provider callbacks** | Signature, address list, amount check, and confirm large ones by query |
| **Employees** | Two people for manual money movement. All access logged. No single person can move money |
| **Payout account change** | Step-up authentication, delay, notification |

### 21.2 Compliance

- **PCI DSS** for cards, **KYC and anti-money-laundering** checks for merchants, sanctions screening.
- **India:** RBI authorisation for payment aggregators, escrow, two-factor authentication, data stored in India, tokenised cards. Failed transactions have time limits: for UPI, automatic reversal within T+5 days when the customer was debited but the merchant got no confirmation, or ₹100 a day in compensation **(reported)**.
- **Privacy (DPDP Act, GDPR):** a deletion request does not remove financial records that the law requires. Remove or mask personal fields and keep the ledger, which holds only IDs.
- Rules change. Keep limits and deadlines as **versioned configuration**, and confirm them with a compliance team.

### 21.3 Observability

| Type | Metrics |
|---|---|
| **Correctness** (must be 0) | Unbalanced ledger, balance differing from entries, negative balance, double payouts |
| **Money at risk** | Number, value and **age** of `UNKNOWN` payments; unmatched amounts by age; surplus captures |
| **Business** | Success rate by bank, method and merchant; time to success |
| **Service** | Latency (ours and the provider's, *separately*), errors, webhook delay |

- **Alert on drops, not only on errors.** If payments from one bank stop, there are no errors to count.
- Compare with the same hour last week. At 10:00, a spike is normal.
- A **test payment** runs through every provider every minute.
- One trace ID from merchant to provider to webhook. **Card data can never reach a log:** the vault boundary and log scanning ensure it.

### 21.4 API versioning and deployment

- Merchants integrate once and may not change for ten years. **Never break an API version.** Translate old versions at the edge.
- New status values can break old code, so map them for older versions.
- Release cell by cell and stop automatically if success rate falls.
- Test new ledger logic in **shadow mode**: compute both, compare, and book only the old one.
- Database changes in steps: add, write both, fill, switch, remove.

### 21.5 Time

- Store UTC. "Day" for settlement means the provider's business day and time zone.
- Server time decides expiry. Clocks are synchronised and monitored.
- The order of commands comes from row versions, not clocks.

### 21.6 Audit

Every change stores who, what, when, why and the previous value. Manual entries need a reason and a second approval. The log is append-only, with copies in separate storage that administrators of the main system cannot change.

### 21.7 Customer experience and accessibility

- Honest words: "We are confirming with your bank. **Please do not pay again.**"
- After a lost connection, reopening shows the *current* state.
- Say why something failed and what to do: "Your bank is not responding. Try UPI".
- Name on the bank statement must be recognisable. Unclear names cause disputes.
- OTP pages must work with screen readers, small phones and slow networks; time limits must be reasonable.

### 21.8 Cost

Network and bank fees are far larger than servers. Smart routing and fewer failed attempts save more than any infrastructure tuning. Also watch: SMS cost, human time per exception, and storage of old records.

### 21.9 Software agents that pay

Assistants may buy on behalf of people. Give them a **limited permission**: maximum amount, merchant, expiry, revocable at any time. Mark such payments, and ask a person above a limit. An agent retries tirelessly, so idempotency matters even more.

---

## 22. Edge case catalogue

### 22.1 Paying

| # | Case | Handling |
|---|---|---|
| 1 | Customer double-clicks | Same payment ID |
| 2 | Browser closed after approval | Callback finishes it; browser not needed |
| 3 | Back button after payment | Page shows "Already paid" |
| 4 | Two tabs, two methods | One live attempt |
| 5 | Approved after expiry | Refund by policy |
| 6 | Customer pays ₹999 instead of ₹1,000 | Not accepted as paid; review or refund |
| 7 | Zero amount to save a card | Verification without a charge |
| 8 | Split payment: wallet and UPI | Reserve the wallet part; release it if UPI fails |
| 9 | Merchant blocked while a payment is running | Let it finish, hold the payout |
| 10 | Order cancelled during payment | Cancellation recorded; success is refunded |

### 22.2 Provider

| # | Case | Handling |
|---|---|---|
| 11 | Callback before our request returns | Our `attempt_id` was saved first, so it matches |
| 12 | Callback repeated or disordered | Facts, computed status |
| 13 | Callback for an unknown reference | Store and alert; never discard money |
| 14 | "Failed", later "captured" | Capture wins; order may be closed, so refund |
| 15 | Provider ignores our idempotency | Query before each resend |
| 16 | Provider's status page itself is wrong | Settlement file decides |
| 17 | Capture after the authorisation ran out | New authorisation needed |
| 18 | Provider contract ends | Keep refunds and disputes working for months |

### 22.3 Money

| # | Case | Handling |
|---|---|---|
| 19 | Two refunds at once | Guarded total |
| 20 | Refund larger than balance | Contract rule: wait, reserve, invoice |
| 21 | Refund after an exchange-rate change | Customer gets the original currency amount; the difference is booked separately |
| 22 | Chargeback after refund | Contest with proof |
| 23 | Payout returned weeks later | Credit back, ask for new details |
| 24 | Rounding when splitting | Largest remainder; parts equal the total |
| 25 | Merchant closes with open disputes | Reserve kept for months |
| 26 | Fee changed at midnight | Fee rule version saved per payment |

### 22.4 Operations

| # | Case | Handling |
|---|---|---|
| 27 | Payout job started twice | Unique cycle |
| 28 | Settlement file loaded twice | File ID and checksum |
| 29 | File is corrected later | New version; only differences are booked |
| 30 | Failover during a payout | Query first, never resend blindly |
| 31 | Idempotency key deleted after 24 hours, then a retry | `merchant_ref` still protects |
| 32 | Restoring an old database backup | **Never resume from old state.** Compare with providers first |

---

## 23. Testing

| Test | What it proves |
|---|---|
| **Crash at every line** | Kill the server at each step; no double charge, no lost payment |
| **Order and duplicates** | All orders of the same facts give the same status |
| **Hostile provider** | A simulator that times out *after* charging, repeats and contradicts itself |
| **Concurrency** | 1,000 parallel refunds of ₹100 on ₹1,000: exactly ten succeed |
| **Ledger property test** | Millions of random operations: total always zero, no balance negative |
| **Tatkal replay** | One merchant at 5,000/s while others keep normal latency |
| **Region failover** | In-flight payments resolved without resending |
| **Small real payments** | Real money through each provider, continuously |

Sandboxes of banks are too friendly. **Your own unfriendly simulator is the most valuable test tool in payments.**

---

## 24. Trade-offs summary

| Decision | Chosen | Rejected | Cost we accept |
|---|---|---|---|
| Timeout | Unknown, then ask | Treat as failed | Some customers wait |
| Failover | Only when surely not charged | Always | Lower conversion on timeouts |
| Attempts | One live | Several in parallel | Slower change of method |
| Status | Computed from facts | Overwritten | More storage and logic |
| Sharding | By order number | By merchant | Merchant lists need a projection |
| Balance | Batched credits, guarded debits | Live row per payment | Balance ~1 s behind |
| Ledger | Append-only, double entry | Balance column | More rows, corrections are new entries |
| Regions | Synchronous copy | Asynchronous | ~20-40 ms per write |
| Webhooks | At least once, no order | Ordered, exactly once | Merchants must deduplicate |
| Late success | Automatic refund | Deliver anyway | Some disappointed customers |

---

## 25. Interview questions and answers

### 25.1 Using 45 minutes well

| Minutes | Focus |
|---|---|
| 0-5 | Requirements. Ask: only accepting money, or payouts too? Which methods? One country? |
| 5-8 | Estimates, ending with "correctness, not throughput" |
| 8-15 | Architecture and one payment from start to end |
| 15-26 | Timeouts, idempotency, double charging |
| 26-34 | Ledger and reconciliation |
| 34-41 | Hot merchant, failover, security |
| 41-45 | Trade-offs |

### 25.2 Double charging

**Q1. The call to the bank times out. What do you do?**
I treat it as unknown. The attempt was saved before the call, so I ask the provider about that reference, repeating with growing delays. The customer sees "confirming". I never start a second charge until the first is definitely not going to succeed.

**Q2. How does an idempotency key work?**
The merchant sends a unique key. I insert it with a hash of the request, and the primary key lets only one request through. A repeat gets the stored response, a different body gives an error, and a running one gives 409. The key is on the same shard as the payment and is saved in the same transaction.

**Q3. The merchant generates a new key for every retry. Now what?**
The key cannot help. So I also have a unique rule on merchant and order number, and I shard by that pair so both requests meet the same database. The second request returns the existing payment.

**Q4. Is exactly-once possible?**
Not as delivery across a network, since the sender cannot distinguish a lost request from a lost reply. I combine at-least-once delivery with idempotent processing, so that the *effect* happens once.

**Q5. Provider A fails. Do you fail over to B?**
If the request surely never left, or there was a technical decline, yes. After a timeout, no: A may have charged the customer. That distinction is the most important rule in routing.

**Q6. The customer paid by UPI and card for the same order. What happens?**
Only one live attempt is allowed, so usually it is impossible. If an old UPI request is approved late, I record the money as surplus in the ledger and refund it automatically. Prevention first, then detection and repair.

**Q7. How do you prevent refunding too much?**
One atomic statement: increase the returned amount only if it stays within the captured amount. Refunds and chargebacks share that column. The amount is reserved before calling the provider.

**Q8. The payout job runs twice. Are merchants paid twice?**
No. A payout is unique per merchant and cycle, and the balance is reduced by a guarded update. If the bank's answer is unknown, I query with the same reference and never create a new one.

### 25.3 Conflicts

**Q9. "Refunded" arrives before "captured". How do you cope?**
I store messages as facts and compute the status from all of them, so order is irrelevant. With only the refund, the status is "review". When the capture arrives, it becomes "returned".

**Q10. Callback says failed, settlement file says captured. Who is right?**
The file, because it reflects real money. I add the capture as a fact, then complete the order or refund, depending on the merchant's policy. I also report the contradiction to the provider.

**Q11. Merchant captures and cancels at the same moment.**
Both must first claim the row with a condition on state and version. One wins, and only then is the bank called. The loser gets a clear answer: use a refund.

**Q12. How do you correct a mistake in the ledger?**
With a reversing entry and a correct one, linked to the original, with reason and second approval. Entries are never changed, or the audit trail would be worthless.

### 25.4 Tatkal rush

**Q13. A railway merchant sends 5,000 payments per second at 10:00. What breaks first?**
Not our servers, but the banks. I limit traffic per bank, watch success rates every few seconds, and quickly tell customers to use another method. Internally, the hot spot is the merchant's balance row, which I avoid with batched credits.

**Q14. The seat is held for 3 minutes. How do you design for that?**
The payment expires at 2:30, leaving 30 seconds for slow answers. The deadline goes with each request, so nothing is sent that would be too late. Money arriving after the hold is refunded automatically by us.

**Q15. How would you make Tatkal payments much faster?**
Move the slow part before 10:00: a funded wallet or a pre-approved block. Then at 10:00 only an internal movement or capture remains. This avoids OTP and bank delays entirely.

**Q16. How do you protect other merchants during the rush?**
Limits per merchant, separate webhook queues, sharding by order rather than merchant, and spare capacity. If necessary, the large merchant gets its own cell.

**Q17. The merchant's webhook server collapses at 10:01. Are the tickets lost?**
No. We retry for up to days, but that is too late for a 3-minute hold. So the merchant should query open payments before the hold ends. If they miss it, they must refund, since the payment itself was successful.

### 25.5 Ledger and reconciliation

**Q18. Why double-entry? Why not a balance column?**
A column tells you what, not why. With balanced entries each error shows up as a sum that is not zero, and any balance can be explained and rebuilt.

**Q19. How do you handle 5,000 updates per second on one account?**
I do not update it. Entries are appended across shards, and a builder adds them up into one credit per batch. Debits are rare and use a guarded update. The balance is slightly behind and always on the safe side.

**Q20. What is reconciliation, and why do you need it if your code is correct?**
Because banks' code, networks and files are not under my control. I compare payments, provider files and bank statements every day. It is the only way to find charges that I never heard about.

**Q21. 0.1% of payments do not match. Is that acceptable?**
At 60 million a day that is 60,000 cases. Most have known reasons, such as timing or fees, and rules resolve them. What matters is that each remaining case has an owner and an age, and that the old ones approach zero.

**Q22. How do you store money?**
As integers in the smallest unit, with the currency. Decimals differ by currency. For splits I use the largest-remainder method, so the parts equal the total.

### 25.6 Architecture

**Q23. SQL or NoSQL?**
SQL for payments and ledger, because I need transactions, unique rules and checks. Volume is fine with sharding. NoSQL or a warehouse is suitable for events, search and analytics.

**Q24. How do you shard?**
By merchant and order number. By merchant alone gives hot shards, and random IDs prevent the uniqueness rule. The payment ID contains its shard. Merchant lists come from an event-built view.

**Q25. Why not a distributed transaction with the bank?**
Banks do not offer one, and it would block during failures. I use a saga with recorded steps, compensation such as void or refund, and reconciliation.

**Q26. How do you publish events reliably?**
With an outbox: state, ledger entries and event are written in one transaction, then sent to Kafka. If Kafka is down, payments continue and events follow.

**Q27. A region fails with thousands of payments in flight.**
The second region has a synchronous copy. It takes a higher epoch, so that the old one cannot write. Then it asks the providers about each open attempt. It never resends blindly.

### 25.7 Security and judgement

**Q28. How do you handle card numbers?**
The browser sends them directly to an isolated vault, which returns a token. All other systems, including the merchant's, see only the token. This limits both risk and PCI scope.

**Q29. How do you secure webhooks?**
HMAC signature over timestamp and body, a five-minute limit against replay, and constant-time comparison. Two valid secrets allow rotation. On our side, block private addresses, because merchants choose the URL.

**Q30. How do you detect that something is wrong if there are no errors?**
By missing success. I compare payments per bank and merchant with the expected level, and send test payments continuously. A silent stop is worse than a loud error.

**Q31. Which alert would wake you at night?**
A ledger that does not balance, unknown payments growing in age or value, and a falling success rate. An unbalanced ledger stops the affected payouts immediately.

**Q32. Consistency or availability?**
For one payment, consistency: I prefer "pending" to a wrong answer. For the platform, availability: other banks, methods and merchants continue. Isolation gives both.

**Q33. How would you build this for a small startup?**
I would use an existing provider. My part: an orders table, idempotency keys, a webhook handler that deduplicates, a job that queries open payments, and a daily comparison with the provider's report. I would never store card numbers.

**Q34. What is the weakest part of your design?**
Dependence on what providers tell us. A provider with bad status queries leaves payments unknown for hours. I limit it with several providers, contracts, reconciliation and clear messages, but cannot remove it. Second is the uniqueness of order numbers, which depends on merchants using them properly.

**Q35. What would you build first, if you had only three months?**
The payment state machine with saved attempts, idempotency, the ledger, and reconciliation, with one provider. Routing, smart fraud models and dashboards can wait. The first four are nearly impossible to add correctly later.

### 25.8 Common mistakes

- Treating a timeout as a failure.
- Calling the bank before saving anything.
- Failing over to another provider without knowing the first result.
- Saying "exactly once" without explaining it.
- Using floating point for money.
- Holding a database transaction open during a bank call.
- One balance row updated for every payment.
- Forgetting reconciliation, refunds and disputes.
- Trusting the customer's browser as proof of payment.

### 25.9 One-minute summary to close with

> "I save every attempt before calling a bank, so after any crash I know what might have happened. A timeout means unknown: I ask, and never charge again until I am sure. Idempotency keys, a unique order number and one live attempt prevent double charges, and an automatic refund repairs those that slip through. Outside messages are stored as facts, so their order does not matter. Each movement is a balanced ledger entry, and daily reconciliation compares us with the real money. For a Tatkal rush, I limit traffic per bank, expire payments before the seat hold does, and move authentication before 10:00. If I am unsure, I say pending, because both 'failed' and 'paid' can cost someone money."

---

## 26. Sources

- Peak transactions, total and uptime, Black Friday weekend 2025: [Stripe newsroom](https://stripe.com/newsroom/news/bfcm2025) and [Stripe on X](https://x.com/stripe/status/1995944659139616972)
- $1.9 trillion volume in 2025: [Stripe newsroom](https://stripe.com/en-us/newsroom/news/stripe-2025-update)
- 27,395 requests/s and 93,304 transactions/min, 2023: [Crowdfund Insider](https://www.crowdfundinsider.com/2023/11/217262-businesses-reportedly-processed-over-18-6b-via-stripe-during-black-friday-and-cyber-monday/)
- Idempotency key behaviour: [Stripe API documentation](https://docs.stripe.com/api/idempotent_requests)
- Webhook duplicates, order, retries and signatures: [Stripe webhook documentation](https://docs.stripe.com/webhooks)
- UPI volume, November 2026: [Finance Outlook India, NPCI data](https://www.financeoutlookindia.com/news/upi-transactions-in-november-fall-294-to-2472-billion-npci-data-nwid-9217.html)
- Escrow requirement for payment aggregators: [Payment Security Pros](https://paymentsecuritypros.com/rbi-payment-aggregator-guidelines-checklist/)
- Merchant settlement by contract, and the UPI T+5 reversal rule: [YuVerse](https://www.yuverse.ai/blog/payment-gateway-settlement-delay)
- Two-factor authentication directions: [KPMG summary](https://assets.kpmg.com/content/dam/kpmgsites/in/pdf/2025/12/reserve-bank-of-india-rbi-authentication-mechanisms-for-digital-payment-transactions-directions-2025.pdf.coredownload.pdf)
- 31,814 railway tickets in one minute: [Hindusthan Samachar](https://english.hindusthansamachar.in//Encyc/2025/6/4/Improved-experience-enhanced-security-simplified.php)

All other numbers, thresholds and technology choices are assumptions made for this design. Check current rules before relying on them.
