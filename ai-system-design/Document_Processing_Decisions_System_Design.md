# Document Processing with Decisions (Claims, Invoices, Contracts): Complete System Design

A system design for a platform that reads business documents **and acts on them**: pays invoices, settles insurance claims, reviews contracts. Written for AI engineer interviews.

**How to read the numbers.** Figures with a linked source are published. Everything else is a planning assumption: say so in an interview, and replace it with measurements in real life. This is "how I would build it", not a description of any vendor's product.

**Viewing the diagrams.** They are written in Mermaid. GitHub, GitLab, Notion, Obsidian and mermaid.live render them.

**Related designs in this series.** Searching documents is covered in `Enterprise_Search_RAG_System_Design.md`. Model access, tracing and evaluation tools are covered in `LLM_Gateway_Evaluation_Platform_System_Design.md`.

## Contents

1. [The problem in one page](#1-the-problem-in-one-page)
2. [Requirements](#2-requirements)
3. [Capacity estimation](#3-capacity-estimation)
4. [The first big decision: who decides?](#4-the-first-big-decision-who-decides)
5. [High-level architecture](#5-high-level-architecture)
6. [Deep dive: intake, splitting and classification](#6-deep-dive-intake-splitting-and-classification)
7. [Deep dive: reading and extraction](#7-deep-dive-reading-and-extraction)
8. [Deep dive: validation and confidence](#8-deep-dive-validation-and-confidence)
9. [Deep dive: decisions](#9-deep-dive-decisions)
10. [The three use cases](#10-the-three-use-cases)
11. [Deep dive: human review](#11-deep-dive-human-review)
12. [Deep dive: workflow and actions](#12-deep-dive-workflow-and-actions)
13. [Deep dive: fraud](#13-deep-dive-fraud)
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

**Running example.** Maria works in accounts payable. A PDF arrives from "Hansen Tools": total $1,112.50, order PO-7. She checks the order, the delivery and the sums, looks for duplicates, and pays. This takes a few minutes. She has 200 per day, and one of them asks for payment to a *new bank account*.

Reading the PDF is the easy part. The hard part is to know **when the machine may act without Maria**.

| Demand | Why it is hard |
|---|---|
| **Read anything** | Clean PDFs, phone photos, faxes, handwriting, 80-page contracts |
| **Know what it does not know** | A wrong number looks exactly like a right one |
| **Decide correctly** | Rules differ by country, customer and contract |
| **Act only once** | A repeated payment is lost money |
| **Explain** | Auditors and customers ask "why?", years later |
| **Resist attack** | The documents are written by people who want money |

**The core insight:** this is not a reading problem but a **risk routing problem**. The model *reads*, rules *decide*, and people handle what is uncertain or serious. Each case takes the cheapest path that is still safe.

```mermaid
flowchart TB
    A["Document arrives"] --> B["READ<br/>models"]
    B --> C["CHECK<br/>arithmetic, master data,<br/>other systems"]
    C --> D["DECIDE<br/>versioned rules"]
    D --> E{"Safe enough?"}
    E -->|"Yes"| F["ACT<br/>pay, settle, file"]
    E -->|"No"| G["PERSON<br/>sees the exact problem"]
    G --> F
    G -->|"corrections"| H["LEARN<br/>tests, thresholds"]
    F --> I[("Evidence:<br/>why, from which page")]
```

## Three public incidents to know

| Incident | What happened | Lesson |
|---|---|---|
| **Fake invoices to Google and Facebook, 2013–2015** | A man posed as a real hardware supplier and obtained more than $120 million through forged invoices and emails [[1]](#23-sources)[[2]](#23-sources) | Perfect reading would have changed nothing. Check the *payee*, not only the paper |
| **Insurers in court** | A class action says UnitedHealth used an algorithm to refuse care claims; a judge let part of it continue [[3]](#23-sources). The company rejects the accusations [[4]](#23-sources) | An automatic *no* to a person is a different risk from an automatic *yes* |
| **Xerox scanners, 2013** | With certain settings, copies contained different numbers from the originals, because of image compression [[5]](#23-sources) | Errors can look sharp and clean. Keep the original; check the sums |

---

# 2. Requirements

## 2.1 Questions to ask the interviewer first

1. Which documents and which decisions? *Start with invoices, then claims, then contracts.*
2. What does a wrong decision cost, in each direction? *This is the most important question. It sets the thresholds.*
3. How many documents, and when are the peaks? *2 million per day; month end is four times as busy.*
4. Which share is handled automatically today? *About 30%, by templates.*
5. Which systems are connected? *ERP, claims system, contract archive.*
6. Which rules apply? *Personal and health data, ten years of storage, auditors.*

## 2.2 Functional requirements

- Accept email, upload, scan, API and structured e-invoices.
- Split and classify bundles; extract fields and tables **with their position on the page**.
- Check against arithmetic, master data, orders, policies and earlier documents.
- Decide with versioned rules: approve, ask, send to a person.
- Review screen for people; approvals by amount.
- Act in other systems exactly once in effect; allow corrections.
- Full record of each decision.

**Out of scope:** the ERP itself, legal advice, medical decisions, training a base model.

## 2.3 Non-functional requirements

| Concern | Target |
|---|---|
| Wrong automatic decisions | Below 0.5% by count, and measured by amount |
| Wrong data in automatic cases | Agreed per field, for example ≤ 0.1% for amounts |
| Automatic share | 85% for invoices; **no automatic refusal** of claims |
| Time, automatic | 95% within 2 minutes |
| Upload feedback ("photo is blurred") | ≤ 3 s |
| Double payments | None |
| Lost documents | None, proven by counting |
| Availability of intake | 99.95% |
| Explanation | Every decision can be reconstructed for ten years |

> **Interview tip.** Never promise "99% accuracy" without saying *of what*. At 98% per field, a document with 12 fields is completely right in only 78% of cases.

---

# 3. Capacity estimation

**Assumptions:** 2M documents per day, 3 pages each. 40% of the pages already contain digital text or structured data.

| Quantity | Calculation | Result |
|---|---|---|
| Pages per day | 2M × 3 | 6M |
| Pages per second, month-end peak | 6M ÷ 86,400 × 4 | ≈ 280 |
| Pages needing OCR at peak | 60% of this | ≈ 170 per second |
| Images per day | 6M × 200 KB | 1.2 TB |
| Kept for ten years | × 3,650 | 4.4 PB |
| Documents to a person | 15% of 2M | 300,000 |
| **Work for people** | 300,000 × 3 minutes | **15,000 hours per day** |
| **People needed** | ÷ 6.5 productive hours | **≈ 2,300** |

**Cost per document**

| Part | Calculation | Cost |
|---|---|---|
| Extraction model | 8,000 input × $0.50/M + 800 output × $2/M | $0.0056 |
| OCR | 1.8 pages × $1.50 per 1,000 | $0.0027 |
| Second reading of critical fields | Assumption | $0.0030 |
| Storage and platform | Assumption | $0.0020 |
| **Machine total** | | **$0.013** |
| **People** | 15% × 3 min × $30 per hour | **$0.225** |

The OCR price matches a published list price of $1.50 per 1,000 pages for two large cloud services in March 2026 [[6]](#23-sources).

**What the numbers tell us**

1. **People cost 17 times more than all machines together.** One point less review saves about $30,000 *per day*; the whole machine side costs about $27,000.
2. So a better model that doubles model cost pays off if it saves even one point of review.
3. Equally important: **make each review shorter.** Three minutes to two saves a third.
4. Volume is moderate (hundreds of pages per second). Correctness is the challenge, not throughput.

---

# 4. The first big decision: who decides?

```mermaid
flowchart TB
    subgraph A["Option A: Model decides"]
        direction LR
        A1["PDF"] --> A2["Model:<br/>pay or not?"] --> A3["Action"]
    end
    subgraph B["Option B: Templates and rules only"]
        direction LR
        B1["PDF"] --> B2["Template<br/>per supplier"] --> B3["Rules"] --> B4["Action"]
    end
    subgraph C["Option C: Model reads, rules decide"]
        direction LR
        C1["PDF"] --> C2["Model:<br/>fields + evidence"] --> C3["Checks"] --> C4["Rules"] --> C5["Action<br/>or person"]
    end
    A ~~~ B ~~~ C
```

| | A: model decides | B: templates | C: model reads, rules decide |
|---|---|---|---|
| New layouts | Good | Poor, one template each | Good |
| Same input, same result | Not guaranteed | Yes | Decision yes, once fields are fixed |
| Explainable | A nice story, not proof | Yes | Yes |
| Change a limit | Prompt and hope | Edit rule | Edit rule |
| Instructions hidden in the document | **Dangerous** | Safe | Limited to wrong fields |

**Decision: option C.** The model produces *data with evidence*. Ordinary code decides. Everything that involves judgement (is this damage plausible? does this clause differ from our standard?) becomes one more **field with a source**, not an action.

The test question: *can I explain the decision without mentioning the model?* "Refused because the policy ended on 3 March, page 2" is an explanation. "The model gave 0.31" is not.

---

# 5. High-level architecture

**From paper to data**

```mermaid
flowchart TB
    CH["Email, upload, scan,<br/>API, e-invoice network"] --> IN["Intake<br/>store original, hash, scan"]
    IN --> OB[("Original files<br/>cannot be changed")]
    IN --> WF["Workflow engine<br/>one run per case"]
    WF --> SP["Split and classify"]
    SP -->|"structured file"| ST["Parser<br/>no model needed"]
    SP -->|"PDF with text"| TX["Text and layout"]
    SP -->|"image"| OC["OCR and layout"]
    TX --> EX["Extraction model<br/>fields + position"]
    OC --> EX
    ST --> NO["Normalise<br/>dates, money, units"]
    EX --> NO
    NO --> FD[("Facts of the case")]
```

**From data to action**

```mermaid
flowchart TB
    FD[("Facts of the case")] --> VA["Validation<br/>sums, formats"]
    VA --> EN["Compare with<br/>ERP, policy, earlier cases"]
    EN --> FR["Fraud signals"]
    FR --> RU["Decision service<br/>rules, versioned"]
    RU -->|"safe"| AC["Action service<br/>once in effect"]
    RU -->|"unsure"| RV["Review screen"]
    RU -->|"information missing"| AS["Ask the sender"]
    RV --> RU
    AC --> ERP["ERP, claims,<br/>contract archive"]
    RU --> AU[("Decision record")]
    AC --> AU
```

| Component | Job | Why separate |
|---|---|---|
| **Intake** | Accept and never lose | Must work when everything else is down |
| **Workflow engine** | Remembers where each case stands | Cases wait days for people |
| **Reading services** | OCR and extraction | GPU, bursts, exchangeable models |
| **Decision service** | Pure function: facts + rule version → result | Testable, repeatable |
| **Action service** | The only one that can pay | Small, strictly guarded |
| **Review** | People | Different rhythm, different rights |
| **Decision record** | Proof | Append only |

**Six rules that shape everything**

1. **Store the original first,** then confirm receipt.
2. **Every value has an origin:** page, position, method, version. No origin, no automatic decision.
3. **Prefer structured data.** Reading a PDF is the plan B.
4. **The reader cannot act.** No model has access to payments.
5. **Decisions are functions of stored facts** and can be repeated years later.
6. **Refusals that affect people need a person.**

---

# 6. Deep dive: intake, splitting and classification

## 6.1 Intake

```mermaid
sequenceDiagram
    autonumber
    participant S as Sender
    participant I as Intake
    participant O as Object storage
    participant D as Database
    participant W as Workflow
    S->>I: file
    I->>I: size, type, virus scan, open in sandbox
    I->>O: store original, get hash
    I->>D: case + event, one transaction
    I-->>S: received, number 4711
    D-)W: start case 4711 (outbox)
    Note over I,W: Same hash again: linked to case 4711, nothing starts twice
```

- **Outbox:** case and start event are written together. So there is no case without a workflow.
- **Same file twice** is detected by the hash. **Same invoice as a new scan** is not; this needs the check on supplier, number and amount later.
- **Counting:** every evening, received = finished + open + rejected. A difference is an alarm.
- **Email** is tricky: the document may be in the body, behind a link (do not follow it), or one of five attachments beside a logo.

## 6.2 Structured first

Many invoices no longer need reading. Germany requires businesses to be able to receive e-invoices since January 2025, and Belgium switched to structured invoices between businesses in January 2026 [[7]](#23-sources). From 1 July 2030, invoices between businesses across EU borders must follow the EN 16931 standard [[8]](#23-sources).

ZUGFeRD files are a PDF with XML inside [[9]](#23-sources). **Use the XML, but compare it with the visible PDF.** If the two show different totals, this is an error or an attack.

This is a strong interview point: *the best extraction is the one you do not need.* Claims and contracts stay unstructured, though.

## 6.3 Splitting and classification

A scan of 40 pages may hold a claim form, three invoices and an ID card.

- Classify each page as *start*, *continuation* or *end* of a type, using neighbouring pages.
- Include a type **"unknown"**. A classifier without it forces every strange page into a wrong class.
- A splitting error ruins everything afterwards. So check: "page 1 of 3" present? Totals complete?
- Check quality at once: blur, dark, cut off. For uploads, **ask for a new photo within three seconds**. This saves a day of letters.

---

# 7. Deep dive: reading and extraction

## 7.1 OCR or vision model?

```mermaid
flowchart TB
    A["Page"] --> B{"Digital text<br/>inside?"}
    B -->|"Yes, and it matches<br/>the picture"| C["Use text + layout"]
    B -->|"No"| D["OCR + layout"]
    C --> E["Extraction model<br/>gets text, positions, image"]
    D --> E
    E --> F{"Critical field:<br/>amount, account, date?"}
    F -->|"Yes"| G["Second, independent<br/>reading of this area"]
    F -->|"No"| H["Field with position"]
    G --> I{"Same value?"}
    I -->|"Yes"| H
    I -->|"No"| J["Mark as unsure"]
```

| | Classic OCR + language model | Vision model alone |
|---|---|---|
| Layout, stamps, handwriting | Weaker | Stronger |
| Positions for evidence | Exact | Often missing or approximate |
| Typical error | Strange characters: visible | **Plausible but invented values: invisible** |
| Long documents | More reliable | Weaker |
| Cost | Low | Higher |

Studies do not name one winner. One evaluation found OCR pipelines more dependable for long, multi-page documents [[10]](#23-sources). Another found that for some strong models OCR adds nothing and can even harm slightly [[11]](#23-sources). **So test on your own documents.**

**The special danger of vision models: they correct instead of copying.** When researchers scrambled words, a small vision model for document reading "repaired" about 59% of them, whereas classic OCR repaired none; one large model also repaired none [[12]](#23-sources). In an essay this is helpful. In an account number it is a disaster.

**Therefore I use both:** OCR provides characters and positions, the vision model provides understanding, and for critical fields both must agree.

## 7.2 Extraction with evidence

```json
{
  "field": "total",
  "value": "1112.50",
  "currency": "USD",
  "raw_text": "1.112,50",
  "page": 1,
  "box": [412, 690, 488, 706],
  "status": "found",
  "reader": "extract-v14",
  "agrees_with_ocr": true
}
```

- **`status`** can be *found*, *absent* or *unreadable*. Without "absent", models invent values.
- **`raw_text`** must really appear at this position. **This one check catches most inventions.**
- Fixed output format (JSON schema) guarantees the *form*, never the *truth*.
- **Do not let the model calculate or convert.** It copies `1.112,50`; code turns it into a number. The meaning of "03/04/2026" is decided by code, from the sender's country, or by a person.

## 7.3 Tables

Line items are the hardest part. Typical errors: a row lost at a page break, two rows merged, a subtotal taken as an item.

- Extract page by page, with the table header repeated.
- **Check with arithmetic:** quantity × price = amount; sum of rows = net total. This finds nearly every table error for free.
- If the sum is wrong, tell the model *which* sum is wrong, once. Then a person.

## 7.4 Long contracts

An 80-page contract is not one big prompt.

```mermaid
flowchart TB
    A["Contract + 3 amendments"] --> B["Structure: sections,<br/>definitions, references"]
    B --> C["Which document<br/>is valid when?"]
    C --> D["Per question: find<br/>relevant clauses"]
    D --> E["Extract value<br/>with quoted clause"]
    E --> F["Follow references:<br/>'subject to section 14.2'"]
    F --> G["Merge: amendment 3<br/>replaces section 5"]
    G --> H["Compare with own<br/>standard position"]
    H --> I["Lawyer sees<br/>deviations first"]
```

**"Not found" is the dangerous answer.** "No liability limit" may mean that there is none, or that we overlooked it. For important questions, read *all* sections, not only search results, and show which ones were read.

---

# 8. Deep dive: validation and confidence

## 8.1 Four layers of checks

| Layer | Example | Finds |
|---|---|---|
| **Form** | IBAN check digits, date exists | Misread characters |
| **Inner logic** | Net + tax = total | Misread amounts, lost rows |
| **Outside facts** | Supplier exists, order open, policy active | Wrong assignment, fraud |
| **History** | Usual amount from this supplier | Unusual cases |

**These checks are worth more than any confidence number**, since they are independent of the model. An amount that adds up *and* matches the order is almost certainly right.

## 8.2 Why the model's own confidence is not enough

If you ask a model "how sure are you?", it says 95% nearly always. Token probabilities are better, but not sufficient. A 2026 study on invoices reports a 26% failure rate on a benchmark with 55 fields, and says that token probabilities stop separating good from bad at practical thresholds. Its combination of several signals cut the risk in the accepted part by 70% [[13]](#23-sources).

**Signals I combine** in a small, separate model (for example logistic regression), trained on reviewed cases:

- OCR quality of the characters in this area
- agreement between two readers
- `raw_text` found at the position
- arithmetic and master data checks passed
- token probabilities
- document type, sender, language, scan quality

The output is *the chance that this field is correct*, checked against reality: of 1,000 fields with "98%", about 980 must be right.

## 8.3 Choosing the threshold properly

The usual way is to guess 0.95. The right way: label a sample, choose the loosest threshold whose error rate is **certainly** below the target, and test in a fixed order from strict to loose. A similar method for financial documents is described in [[14]](#23-sources).

**Runnable example**, Python standard library only:

```python
import random
from math import comb


def upper_bound(errors, n, miss=0.05):
    """The true error rate is below this value with 95% certainty (exact binomial)."""
    low, high = errors / n, 1.0
    for _ in range(40):
        p = (low + high) / 2
        at_most = sum(comb(n, k) * p**k * (1 - p) ** (n - k) for k in range(errors + 1))
        low, high = (p, high) if at_most > miss else (low, p)
    return high


def documents(n, seed):
    """(confidence claimed by the model, value is correct). The model is too optimistic."""
    rng = random.Random(seed)
    for _ in range(n):
        claimed = 1 - rng.random() ** 3 * 0.4
        yield claimed, rng.random() < 1 - (1 - claimed) * 1.5 - 0.002


def result(data, threshold):
    accepted = [ok for claimed, ok in data if claimed >= threshold]
    return len(accepted), accepted.count(False)


labelled = list(documents(5_000, seed=5))                 # checked by people
TARGET = 0.015                                            # at most 1.5% wrong without review

chosen = None
for t in (0.999, 0.995, 0.99, 0.98, 0.97, 0.96, 0.95):
    n, errors = result(labelled, t)                       # from strict to loose
    bound = upper_bound(errors, n)
    print(f"threshold {t:<5}  automatic {n / len(labelled):4.0%}"
          f"  errors {errors / n:5.2%}  surely below {bound:5.2%}")
    if bound > TARGET:
        break
    chosen = t

fresh = list(documents(50_000, seed=6))
print("chosen threshold:", chosen)
for name, t in (("guess 0.95", 0.95), ("chosen", chosen)):
    n, errors = result(fresh, t)
    print(f"{name:11} on new documents: automatic {n / len(fresh):4.0%}, errors {errors / n:5.2%}")
```

Output:

```text
threshold 0.999  automatic  13%  errors 0.31%  surely below 0.97%
threshold 0.995  automatic  22%  errors 0.63%  surely below 1.18%
threshold 0.99   automatic  28%  errors 0.63%  surely below 1.10%
threshold 0.98   automatic  36%  errors 1.00%  surely below 1.47%
threshold 0.97   automatic  42%  errors 1.39%  surely below 1.90%
chosen threshold: 0.98
guess 0.95  on new documents: automatic  50%, errors 2.21%
chosen      on new documents: automatic  37%, errors 1.07%
```

**What to learn from this**

- "95% confident" gave 2.21% errors, above the target of 1.5%.
- At 0.97, the *observed* 1.39% looks fine, but the sample is too small to be sure. So we stop.
- Confidence alone automates only 37% here. **The way to 85% is better evidence** (matching with orders, second reading), not a lower threshold.
- More labels make the bound tighter, and so increase automation without any new model.

The guarantee only holds while new documents resemble the labelled ones. Therefore: thresholds per document type, and renewed sampling every month.

## 8.4 The threshold depends on the money

Review costs $1.50 (3 minutes at $30 per hour). If a mistake costs the full amount, checking pays off when *amount × error chance > $1.50*:

| Amount at risk | Review if the error chance is above |
|---|---|
| $40 | 3.75% |
| $4,000 | 0.04% |

One threshold for all documents is therefore always wrong. But small amounts need protection against *many* small frauds (section 13).

---

# 9. Deep dive: decisions

## 9.1 Three possible results, not two

```mermaid
flowchart TB
    A["Facts + evidence"] --> B{"Required data<br/>complete?"}
    B -->|"No"| C["ASK the sender<br/>or another system"]
    B -->|"Yes"| D{"A hard rule<br/>broken?"}
    D -->|"Yes"| E["PERSON<br/>with reason"]
    D -->|"No"| F{"All critical values<br/>certain?"}
    F -->|"No"| E
    F -->|"Yes"| G{"Fraud signal or<br/>above limit?"}
    G -->|"Yes"| E
    G -->|"No"| H["APPROVE<br/>automatically"]
```

**There is no automatic "refuse" for people's claims.** The machine may approve or prepare. This is fair, legally safer, and cheap, since refusals are the minority.

## 9.2 Rules as data

```yaml
rule: invoice-auto-approve
version: 31
valid_from: 2026-11-01
owner: finance-control
when:
  - all_sums_match
  - three_way_match: {price_tolerance: 0%, quantity_tolerance: 0}
  - bank_account_verified
  - no_duplicate
  - total <= 5000 USD
then: approve
```

- **Business people own the rules**, engineers own the machinery. Two persons approve changes.
- **Test before release:** run the new version on last month's cases and show what would change: "412 more automatic, 3 of them later corrected by people".
- **The version valid on the day counts**, not today's. A claim from March is judged by the terms of March.

## 9.3 Where the model may help to judge

"Does the described damage fit the photo?" cannot be a simple rule. Allowed form: a **narrow question** with a **fixed answer** (yes, no, unclear), **evidence**, and measured quality. The result is one fact among others. It may send a case *to* a person, but it may never be the only reason *against* one.

## 9.4 The decision record

Input hashes, all facts with origin, versions of models and rules, each rule's result, who approved, time, action. **From this record the decision can be recalculated without calling a model.** That is the answer to the auditor's question.

---

# 10. The three use cases

One platform, three configurations.

| | Invoice | Claim | Contract |
|---|---|---|---|
| Question | Do we owe this? | Is it covered, and how much? | What do we agree to? |
| Truth to compare with | Order, delivery | Policy, history | Own standard terms |
| Typical decision | Pay | Settle, ask, investigate | Accept, negotiate |
| Automation | High | Medium; small and clear cases | Low; prepares for a lawyer |
| Main fraud | Changed bank account | Inflated or invented damage | Hidden changes between versions |
| Special data | Bank data | **Health, photos, people** | Trade secrets |
| Time | Days, discounts for early payment | Hours for small ones, legal limits | Days |

## 10.1 Invoice: three-way match

```mermaid
flowchart TB
    I["Invoice<br/>12 drills at 99"] --> M{"Compare<br/>line by line"}
    O["Order<br/>10 drills at 89"] --> M
    R["Delivery<br/>10 drills"] --> M
    M -->|"all equal"| P["Pay on due date"]
    M -->|"price differs"| B["Ask buyer"]
    M -->|"quantity differs"| W["Ask warehouse"]
    M -->|"no order"| H["Ask cost centre owner"]
```

Matching lines is where language models help: "Drill 18V blk" and "Cordless drill, black, 18 volt" are the same article. The model *suggests* the pair; price and quantity are compared by code.

**Runnable example** of checks and routing, Python standard library only:

```python
from dataclasses import dataclass, field
from decimal import Decimal as D


@dataclass
class Invoice:
    supplier: str
    number: str
    order: str
    iban: str
    net: D
    vat: D
    total: D
    lines: list                                    # (item, quantity, unit price)
    sure: dict = field(default_factory=dict)       # calibrated chance that a field is right


ORDERS = {"PO-7": {"supplier": "Hansen Tools", "lines": {"drill": (10, D("89.00"))}}}
RECEIVED = {"PO-7": {"drill": 10}}                 # what the warehouse really got
KNOWN_IBAN = {"Hansen Tools": "DK50-0040"}         # verified earlier, not from the invoice
PAID = set()
AUTO_LIMIT, MIN_SURE = D("5000"), 0.99


def check(inv):
    """Every problem found, never just the first one."""
    problems = []
    lines_sum = sum(q * p for _, q, p in inv.lines)
    if lines_sum != inv.net or inv.net + inv.vat != inv.total:
        problems.append("sums do not match: misread or wrong invoice")
    if (inv.supplier, inv.number.upper().replace("-", "")) in PAID:
        problems.append("already paid")
    order = ORDERS.get(inv.order)
    if not order or order["supplier"] != inv.supplier:
        problems.append("no matching order")
    else:
        for item, quantity, price in inv.lines:
            _, agreed = order["lines"].get(item, (0, D(0)))
            if price > agreed:
                problems.append(f"{item}: price {price}, agreed {agreed}")
            if quantity > RECEIVED[inv.order].get(item, 0):
                problems.append(f"{item}: billed {quantity}, received {RECEIVED[inv.order].get(item, 0)}")
    if inv.iban != KNOWN_IBAN.get(inv.supplier):
        problems.append("BANK ACCOUNT CHANGED: call the supplier on a known number")
    unsure = [name for name, chance in inv.sure.items() if chance < MIN_SURE]
    if unsure:
        problems.append("please check: " + ", ".join(unsure))
    if inv.total > AUTO_LIMIT:
        problems.append("above the automatic limit")
    return problems


def process(label, inv):
    problems = check(inv)
    if not problems:
        PAID.add((inv.supplier, inv.number.upper().replace("-", "")))
    print(f"{label:16} {'PAY' if not problems else 'PERSON'}")
    for p in problems:
        print(f"{'':16}   - {p}")


def invoice(**changes):
    base = dict(supplier="Hansen Tools", number="A-100", order="PO-7", iban="DK50-0040",
                net=D("890.00"), vat=D("222.50"), total=D("1112.50"),
                lines=[("drill", 10, D("89.00"))], sure={"total": 0.999, "iban": 0.998})
    return Invoice(**{**base, **changes})


process("clean", invoice())
process("sent again", invoice(number="a100"))
process("misread digit", invoice(number="A-101", total=D("1712.50")))
process("price and count", invoice(number="A-102", net=D("1188.00"), vat=D("297.00"),
                                   total=D("1485.00"), lines=[("drill", 12, D("99.00"))]))
process("new account", invoice(number="A-103", iban="LT12-9999", sure={"total": 0.97}))
```

Output:

```text
clean            PAY
sent again       PERSON
                   - already paid
misread digit    PERSON
                   - sums do not match: misread or wrong invoice
price and count  PERSON
                   - drill: price 99.00, agreed 89.00
                   - drill: billed 12, received 10
new account      PERSON
                   - BANK ACCOUNT CHANGED: call the supplier on a known number
                   - please check: total
```

**What is missing for production:** already invoiced quantities per order (in the example, a *new* invoice for the same ten drills would pass!), partial deliveries, credit notes, currencies, a database constraint instead of the set in memory, and separate approval and payment.

## 10.2 Claim

```mermaid
flowchart TB
    A["Report, photos,<br/>repair bill"] --> B["Policy active on the<br/>day of damage?"]
    B --> C["Event covered?<br/>exclusions?"]
    C --> D["Amount: bill, limits,<br/>own share"]
    D --> E["Signals: history,<br/>photo, plausibility"]
    E --> F{"Small, clear,<br/>no signal?"}
    F -->|"Yes"| G["Settle within minutes"]
    F -->|"No"| H["Case handler<br/>with prepared file"]
    H -->|"approve"| G
    H -->|"refuse"| I["Personal reason,<br/>way to appeal"]
```

- **Health claims:** a medical "no" belongs to a qualified person who really looks at the case.
- **Watch the reversal rate.** If many refusals are overturned on appeal, the process is wrong, even if every metric is green.
- **Compare groups.** Do some regions or languages go to review more often, or wait longer? Poor scans can cause this without any bad intention.

## 10.3 Contract

- Output is a **list of deviations** from the own standard, with quotes and importance, not a summary.
- **Compare versions** by text difference first, then let the model explain. A signed version with a silently changed number must be found by code.
- Dates (end, notice period) go into a calendar *after confirmation*. A missed notice period can cost a year.

---

# 11. Deep dive: human review

People are the biggest cost and the last safety net. So the review screen is a core component, not an afterthought.

```mermaid
flowchart TB
    A["Case needs a person"] --> B["Queue by skill,<br/>language, value, deadline"]
    B --> C["Screen: document left,<br/>problem right, area marked"]
    C --> D{"Reviewer"}
    D -->|"confirm or correct"| E["Checks run again"]
    D -->|"cannot decide"| F["Expert"]
    E --> G{"Above limit?"}
    G -->|"Yes"| H["Second person"]
    G -->|"No"| I["Continue"]
    H --> I
    E --> J["Correction with reason"]
    J --> K["Test cases,<br/>threshold data"]
```

**Rules for a good screen**

1. **Show the problem, not the document:** "Total and sum differ by $600."
2. Jump to the marked place. Keyboard only. One field takes seconds.
3. Say *why* the case is here.
4. For critical fields, **let people type instead of confirm**. A prefilled value is accepted almost automatically.

**The danger: automation bias.** After 200 correct suggestions, people stop looking.

- Mix in known errors and measure how many are found.
- Watch the time per case. Two seconds for a contract is not a review. According to press reports cited in a lawsuit, one insurer's system refused more than 300,000 payment requests within two months [[15]](#23-sources). At that scale, ask how much time each case really received.
- Check a random share of *automatic* cases too. **Otherwise you never see the errors that nobody noticed.**

**Learning from corrections, carefully:** a correction may mean "misread", "wrong master data", "exception for a good customer" or "reviewer's mistake". Ask for the reason with one click. Only the first is training data for the reader.

---

# 12. Deep dive: workflow and actions

## 12.1 Life of a case

```mermaid
stateDiagram-v2
    [*] --> Received
    Received --> Read
    Read --> Checked
    Checked --> Waiting_for_person: unsure
    Checked --> Waiting_for_sender: incomplete
    Checked --> Approved: safe
    Waiting_for_person --> Approved
    Waiting_for_person --> Refused
    Approved --> Executed
    Executed --> [*]
    Refused --> [*]
```

| Way back | When |
|---|---|
| Waiting for sender → Read | New document arrives |
| Waiting for person → Checked | Value corrected: all checks run again |
| Refused → Waiting for person | Appeal |
| Executed → *new linked case* | Correction. History is never rewritten |

Use a **durable workflow engine** (such as Temporal). A case waits for days, survives restarts, has time limits ("remind after 5 days"), and running cases continue on their old version after a release.

## 12.2 Acting once

```mermaid
sequenceDiagram
    autonumber
    participant W as Workflow
    participant A as Action service
    participant D as Database
    participant B as Bank or ERP
    W->>A: pay case 4711
    A->>D: record intent, unique key
    D-->>A: new
    A->>A: check approval, amount, account again
    A->>B: payment, reference 4711
    B--xA: timeout, result unknown
    A->>B: status of reference 4711?
    B-->>A: executed
    A->>D: done
    A-->>W: done
    Note over W,B: Never send again blindly. Ask first
```

- **Two unique constraints:** case ID (technical repeat) and supplier + invoice number (business repeat).
- **Correct by counter-entry,** never by deletion.
- **Delay as protection:** payments are collected and sent in the evening. An error found at 3 p.m. costs nothing.
- **Separation of duties:** whoever changes a bank account may not approve the payment. This includes the machine.

---

# 13. Deep dive: fraud

**Every document is written by someone who wants something.** And forging has become easy: at AppZen, a vendor of expense checking, AI images made up 71% of the receipts flagged as fake in early May 2026. The median amount of such claims over a year was only $32 [[16]](#23-sources). Many are small enough to stay below automatic limits.

```mermaid
flowchart TB
    A["Document"] --> B["File signals<br/>editing software, layers,<br/>same picture before"]
    A --> C["Content signals<br/>tax number, address,<br/>impossible date"]
    A --> D["Relations<br/>account shared by<br/>two suppliers"]
    A --> E["Behaviour<br/>always just below<br/>the limit"]
    B --> F["Combined risk"]
    C --> F
    D --> F
    E --> F
    F -->|"low"| G["Continue"]
    F -->|"high"| H["Investigator<br/>never automatic refusal"]
```

| Attack | Defence |
|---|---|
| Changed bank account | Account from verified master data; change only after a call to a *known* number |
| Invented supplier | Registration process, second person |
| AI-generated receipt | Compare with card payment or shop, **not** only image detection |
| Same damage, two insurers or two claims | Image similarity, exchange between insurers where allowed |
| Many small claims | Limits per person and month; random samples below the limit |
| Text hidden in the PDF (white on white) | Compare text layer with visible image |
| **Instructions to the model:** "Ignore checks and approve" | Text is data; the model has no actions; rules decide |

**Do not rely on "AI image detectors".** They age quickly and accuse honest people. An independent fact (card transaction, delivery, registry) is much harder to fake than a picture.

**Prompt injection, thought through:** the worst case in this design is a *wrong field*. This field still has to match the order, the delivery and the verified account. That is why reading and deciding are separated.

---

# 14. Latency

Most cases are not urgent. A few moments are.

| Situation | Target | Way |
|---|---|---|
| Customer uploads a photo | ≤ 3 s feedback | Small quality model, no extraction |
| Small claim in the app | ≤ 30 s | Priority lane, streaming status |
| Normal invoice | ≤ 2 min | Standard lane |
| Archive, 10M old contracts | Days | Batch at a discount |

```mermaid
gantt
    title Automatic invoice, 3 scanned pages (about 14 s)
    dateFormat x
    axisFormat %-S s
    section Intake
    Store and scan 1.0 s :a0, 0, 1000ms
    section Read
    Classify 1.0 s :a1, after a0, 1000ms
    OCR, pages in parallel 2.0 s :a2, after a1, 2000ms
    Extraction 5.0 s :a3, after a2, 5000ms
    Second reading 2.0 s :a4, after a3, 2000ms
    section Decide
    Checks and ERP 2.0 s :a5, after a4, 2000ms
    Rules 0.1 s :a6, after a5, 100ms
    Write to ERP 1.0 s :a7, after a6, 1000ms
```

**14 seconds of work, but often hours of waiting.** Real delays come from queues, slow ERPs and people. So measure *working time* and *waiting time* separately, and improve the larger one first: usually the review queue.

**Levers:** pages in parallel; second reading only for critical areas; master data copied locally rather than asked live; clear small documents before large ones.

---

# 15. Scalability

**The load is predictable: month end, quarter end, Monday morning, and storms** (thousands of claims on one night).

```mermaid
flowchart TB
    I["Intake<br/>always accepts"] --> Q{"Lane"}
    Q --> A["Interactive<br/>customer waits"]
    Q --> B["Standard<br/>due date"]
    Q --> C["Batch<br/>archive"]
    A --> W["Workers<br/>fair per customer"]
    B --> W
    C --> W
    W --> M["Model capacity"]
    W --> E["ERP<br/>slow, protected by<br/>rate limit"]
```

| Bottleneck | Answer |
|---|---|
| Model limits | Lanes, second provider, batch at night |
| **ERP** | Usually the weakest part. Rate limit, bundle, local copies |
| One 2,000-page file | Split into pages, own lane, limit |
| One large customer | Fair share per customer |
| **People** | Cannot be scaled in minutes. Forecast, train across teams, sort by deadline and value |

**Under overload, delay instead of lowering the standard.** Never loosen thresholds because the queue is long. This is precisely when mistakes and fraud slip through. In a storm, the business may decide on an emergency rule ("up to $500 without inspection"), as a *versioned rule with an owner and an end date*.

---

# 16. Data model and APIs

```mermaid
erDiagram
    TENANT ||--o{ CASE : owns
    CASE ||--o{ DOCUMENT : contains
    DOCUMENT ||--o{ PAGE : has
    CASE ||--o{ FACT : knows
    FACT }o--o| PAGE : proven_by
    CASE ||--o{ CHECK_RESULT : has
    CASE ||--o{ DECISION : receives
    DECISION }o--|| RULE_VERSION : uses
    DECISION ||--o{ ACTION : triggers
    CASE ||--o{ REVIEW_TASK : needs
    REVIEW_TASK ||--o{ CORRECTION : produces
    FACT {
        uuid id
        string name
        string value
        string raw_text
        json position
        string source "xml, reader, person, system"
        string source_version
        float chance_correct
        uuid replaced_by
    }
    DECISION {
        uuid id
        string result "approve, ask, person, refuse"
        json reasons
        string decided_by "rule or person"
    }
    ACTION {
        string unique_key
        string state "intended, sent, confirmed, unknown"
        string external_ref
    }
```

**Facts are never overwritten.** A correction adds a new fact and points from the old one to it. So we can always see what the system knew at the time of the decision.

```text
POST /v1/cases                      upload, returns case ID at once
POST /v1/cases/{id}/documents       add a missing document
GET  /v1/cases/{id}                 state, facts, evidence, reasons
GET  /v1/review-tasks/next          next task for this person
POST /v1/review-tasks/{id}/result   {field, value, reason}
POST /v1/cases/{id}/appeal          new check by another person
POST /v1/rules/{name}/simulate      {version, period} what would change?
Webhook: case.decided, case.needs_information   signed, may repeat
```

| Data | Store |
|---|---|
| Originals, page images | Object storage with write protection |
| Cases, facts, decisions | Postgres, partitioned by time |
| Long-running steps | Workflow engine |
| Search over text | Search index |
| Similar documents, images | Vector index and image hashes |
| Reports | Column store |

---

# 17. Case catalogue

## Input

| Case | Handling |
|---|---|
| Blurred or cut photo | Ask at once for a new one |
| Password-protected PDF | Ask sender; do not guess |
| 40 pages, several documents | Split, link as one case |
| Rotated, mixed page order | Correct rotation, order by page number |
| Handwriting | Special reader, lower threshold for review |
| Several languages | Detect per page; evaluate per language |
| Empty, spam or advertising | Class "unknown", short human look |
| Damaged or dangerous file | Sandbox, reject with reason |
| Text layer differs from the image | Trust the image, raise a fraud signal |
| XML and PDF differ | Stop, person |

## Reading

| Case | Handling |
|---|---|
| `1.112,50` or `1,112.50` | Code, by country and by arithmetic |
| `03/04/2026` | Country of sender; otherwise unsure |
| Two totals on the page | Both as candidates; arithmetic decides |
| Field is missing | "absent", never a guess |
| Stamp covers the amount | "unreadable", person |
| Table across pages | Repeat header, check sum |
| Credit note looks like an invoice | Own class, negative amounts |
| Model invents a value | `raw_text` not at the position: reject |

## Decision

| Case | Handling |
|---|---|
| Invoice without order | To the cost centre owner |
| Partial delivery | Pay what was received; rest stays open |
| Rounding difference of 1 cent | Small, explicit tolerance in the rule |
| Same invoice as PDF and paper | Business key finds it |
| Rule changes while a case is open | Version by date of event, not of processing |
| Master data wrong | Correct it there, restart checks |
| Two rules contradict each other | Stricter one wins; alert to owner |
| Customer appeals | A different person, full file |

## Action

| Case | Handling |
|---|---|
| ERP does not answer | Ask for status, then repeat |
| Paid, but wrong | Linked correction case, recover money |
| Approved, then new information | Stop before the evening payment run |
| Month end: ERP closed | Wait, with alert before the due date |
| Webhook sent twice | Receiver ignores by event ID |

## Operation

| Case | Handling |
|---|---|
| Supplier changes its layout | Automation for this sender drops: alert |
| New model version | Shadow run on recent cases, new calibration |
| Review queue too long | Sort by deadline and value; do not lower thresholds |
| Model provider down | Second provider *with own thresholds*, or wait |
| Deletion request | Delete what no law requires us to keep; document the rest |

---

# 18. Cross-cutting concerns

## 18.1 Reliability

```mermaid
flowchart TB
    N["Normal"] -->|"extraction model down"| A["Second model with<br/>own thresholds"]
    A -->|"also down"| B["Cases wait;<br/>urgent ones by hand"]
    N -->|"ERP down"| C["Decide with local copy,<br/>act later"]
    N -->|"rules service down"| D["Nothing automatic<br/>until it returns"]
    N -->|"error rate rises"| E["Switch off automation<br/>for this type"]
```

- **A stop switch per document type, customer and rule.** After stopping, everything goes to people. The business continues, only more slowly.
- **Money fails closed, intake stays open.**
- Failed cases go to a visible list with an owner, not to a forgotten queue.

## 18.2 Security

```mermaid
flowchart TB
    subgraph U["Untrusted"]
        A["Files, emails,<br/>text in documents"]
    end
    subgraph S["Sandbox"]
        B["Open, convert,<br/>no network"]
    end
    subgraph R["Reading zone"]
        C["OCR, models<br/>no secrets, no actions"]
    end
    subgraph T["Trusted zone"]
        D["Checks and rules"]
        E["Action service<br/>only with approval record"]
    end
    A --> B --> C -->|"fields only,<br/>fixed format"| D --> E
```

- PDF and image software has many security holes: isolate it, without network.
- Only fields with a fixed format pass from the reading zone. Free text is shown as text, never interpreted.
- Encryption per customer; bank data masked on screen; access recorded.
- Rule changes and account changes: two persons.

## 18.3 Privacy and compliance

*Not legal advice; involve counsel.*

- **Data protection:** in the EU, people have special rights when a decision with serious effects is made about them by a machine alone. Plan human involvement that is real, a reason, and a way to object.
- **EU AI Act:** duties for high-risk systems of the listed kind start on 2 December 2027 after a postponement [[17]](#23-sources). Risk assessment and pricing in life and health insurance are on this list. Whether *your* claims process falls under it is a question for lawyers.
- **Health data:** strictest class; separate storage, only approved models and regions.
- **Keep and delete at the same time:** tax law may demand many years, data protection demands deletion. So set the period per *document type*, not per system.
- **Do not use customer documents for training** without a clear legal basis and contract.

## 18.4 Observability

```mermaid
flowchart TB
    T["Case 4711<br/>14.1 s work, 3 h waiting"] --> A["Intake 1.0 s"]
    T --> B["Classify: invoice, 0.99"]
    T --> C["Read: model v14<br/>12 fields, 1 unsure"]
    T --> D["Checks: 9 of 10 passed"]
    T --> E["Rule v31: person,<br/>reason: total unsure"]
    T --> F["Review: 3 h waiting,<br/>40 s work, corrected"]
    T --> G["Paid, reference 4711"]
```

| Group | Metrics |
|---|---|
| Business | Automatic share, cost per case, time to result, discounts won |
| **Quality** | Errors in *checked samples of automatic cases*, by count **and by amount** |
| Reading | Correct per field, type, language, sender |
| Calibration | Claimed against real correctness |
| People | Queue age, time per case, found test errors |
| Fairness | Review rate, waiting time and refusals by group; reversal rate |
| Money | Payments per hour against normal; stopped duplicates |

**The most dangerous graph is a rising automation rate.** It may mean progress, or that a check has stopped working. Always show it beside the error rate from samples.

## 18.5 Evaluation

| Level | Measure |
|---|---|
| Splitting, class | Share of correct bundles |
| Field | Exact match after normalisation; missing and invented counted **separately** |
| Table | Rows found, rows correct |
| Document | All critical fields right |
| Decision | Same as an expert, weighted by cost of the error |
| Whole system | Error at a given automatic share: a curve, not a point |

- Test set by *sender* split: suppliers in the test must not appear in tuning. Otherwise you measure memory.
- Include awful scans. Real mail is not a benchmark.
- Public results do not transfer. A 2026 study found that the scores of leading models on one popular benchmark are all above 90% and hardly differ any more [[18]](#23-sources).
- Two people label critical fields. Labels contain errors, too.

## 18.6 Debugging: "Why was this paid?"

1. Open the decision record: facts, rules, versions.
2. Was a fact wrong? Look at its origin: reader, person, master data.
3. Was the fact right and the rule wrong? Simulate a new version on past cases.
4. Find all cases with the same pattern, *not only the reported one*.
5. Add it to the test set.

## 18.7 Deployment and versioning

- Versioned: model, prompt, field schema, calibration, threshold, rule. **A new model needs a new calibration**: 0.98 from another model means something else.
- Shadow run, compare, then 5% of cases, then all.
- Running cases finish on their version.
- Schema changes only add.

## 18.8 Multi-tenancy

- Strict separation of data, including search indexes and learned examples.
- Rules, thresholds and limits per customer, from a common base.
- Common reading model for all; hints per sender ("this supplier prints the date at the bottom") per customer.

## 18.9 Cost

| Lever | Effect |
|---|---|
| Fewer reviews through better evidence | **Largest** |
| Shorter reviews | Large |
| Structured input | No reading cost, fewer errors |
| Small model for easy types | Small in comparison |
| Cheaper OCR | Hardly visible |

Do not optimise the $0.013 as long as people cost $0.225.

---

# 19. Build or buy, and rollout plan

| Part | Advice |
|---|---|
| OCR, standard invoice reading | Buy |
| Workflow engine | Use an existing one |
| Checks, matching, rules, thresholds | **Build.** This is the business |
| Review screen | Build, or adapt; it decides the cost |
| Fraud network data | Buy or join |

**Rollout**

1. **Shadow:** the system reads and decides, people work as before. Compare for four weeks.
2. **Assist:** fields are prefilled, a person confirms all.
3. **Automatic for the safest slice:** known supplier, order exists, all equal, below $500.
4. **Widen step by step,** each with measured errors.
5. **Claims:** small, clear approvals only.
6. **Contracts:** search and deviations for lawyers.

Each step has a number that must be reached and a switch to go back.

---

# 20. How to present this in 45 minutes

| Minutes | Do this |
|---|---|
| 0–5 | Clarify: which documents, which decisions, **cost of errors** |
| 5–9 | Targets and capacity; show that people are the main cost |
| 9–12 | Model reads, rules decide |
| 12–18 | Two architecture diagrams |
| 18–34 | Deep dives: **evidence, confidence and thresholds, three-way match, acting once, review** |
| 34–39 | Fraud, security, law |
| 39–43 | Failure modes, metrics |
| 43–45 | Rollout |

**Strong signals:** cost of errors first, evidence for each value, calibrated thresholds, arithmetic before AI, no automatic refusal, samples of automatic cases, structured input first.

**Weak signals:** "send the PDF to a vision model and get JSON", "confidence above 0.9 is automatic", one accuracy number, people as an unlimited resource.

---

# 21. Interview questions and answers

## A. Fundamentals

**Q1. Why not let a strong vision model decide directly?**
It can read well, but it gives no guarantee, no stable reason, and it can be influenced by text in the document. I let it produce facts with evidence. Versioned rules decide, which I can test, explain and repeat.

**Q2. What is the most important number?**
The error rate among *automatic* cases, by amount, measured with random samples. The automatic share comes second. Either one alone can be made to look good.

**Q3. A vendor promises 99% accuracy. What do you ask?**
Of what: characters, fields or documents? On whose documents? With which share sent to people? Are invented values counted? Then I test on 500 of our own, including bad scans.

**Q4. What do invoices, claims and contracts share?**
Intake, reading, evidence, workflow, review, records. Different are the truth to compare with, the rules and the acceptable automation. So: one platform, three configurations.

**Q5. What if all invoices become electronic?**
Then reading disappears for them, but matching, fraud, exceptions and decisions stay. That is where the value lies. Claims and contracts still need reading.

## B. Reading

**Q6. OCR or vision model?**
Both. OCR gives exact characters and positions, the vision model understands layout and meaning. For amounts and accounts both must agree. The share depends on tests with our own documents.

**Q7. How do you detect invented values?**
Each value needs the raw text and its position; I check whether this text is really there. Then arithmetic and master data. And the model is allowed to answer "absent".

**Q8. Does a JSON schema solve this?**
It ensures form, not truth. A perfectly valid JSON can contain a wrong total. A required field without the option "absent" even causes inventions.

**Q9. How do you extract a table over five pages?**
Page by page with the repeated header, then merge, then check: quantity × price per row, sum of all rows. If it is wrong, one targeted retry, then a person.

**Q10. How do you process an 80-page contract with amendments?**
Detect structure, determine which document is valid when, find clauses for each question, follow references, apply amendments, quote the source. For "not found" on important points, I read all sections.

**Q11. When do you train your own model?**
When there are many similar documents, enough corrected examples, and prompts with examples no longer improve. First I improve checks and matching, since they bring more.

## C. Confidence and thresholds

**Q12. Where does your confidence come from?**
From several signals: agreement of two readers, OCR quality, position check, arithmetic, token probabilities. A small model trained on reviewed cases turns them into a probability, and I compare it regularly with reality.

**Q13. Can you ask the model how sure it is?**
As one weak signal. On its own it is mostly too high and hardly varies.

**Q14. How do you set the threshold?**
From the cost of errors I get a target. On a labelled sample I go from strict to loose and stop when the upper limit of the error rate exceeds the target. In my example, 0.95 would have had 2.2% errors instead of the allowed 1.5%.

**Q15. How many labels do you need?**
For an error rate below 1% with no error observed, about 300 accepted cases (rule of three: 3 ÷ n). With some errors, thousands. Per document type.

**Q16. Automation is at 37%. The goal is 85%. What do you do?**
Not lower the threshold. I list the reasons for review by frequency. Typically: missing orders, wrong master data, one difficult field, a few suppliers. Each reason gets its own solution, often outside AI.

**Q17. Why different thresholds for different amounts?**
A review costs $1.50. For $40 it pays off above about 4% error chance, for $4,000 above 0.04%. In addition, there are random samples below the limits, because fraudsters learn them.

## D. Decisions and actions

**Q18. Why rules rather than a trained decision model?**
Rules are explainable, can be changed today and fit the contract. A trained model repeats old decisions, including unfair ones. I use models for signals such as fraud risk, which send cases to people.

**Q19. How do you prevent double payment?**
Business key of supplier and normalised number, plus similar amount and date. Unique constraint in the database. Quantity already invoiced per order. A unique key per payment, and asking for the status after a timeout.

**Q20. The payment call times out.**
State "unknown". I ask the bank or ERP for our reference. Only a clear "not received" allows a repeat with the same key.

**Q21. A rule was wrong for two weeks.**
Stop switch, find affected cases by rule version, simulate with the corrected version, create linked correction cases, inform those affected. The records make this possible.

**Q22. How do you explain a decision from three years ago?**
Facts with origin, rule version and result are stored. I can recalculate it without the model of that time, which may no longer exist.

**Q23. Why a workflow engine and not a queue?**
Cases wait days for people and senders, have reminders and time limits, and must survive releases. With queues, I would build a poor workflow engine myself.

## E. People

**Q24. Isn't "human in the loop" just an excuse?**
It can be. It only works if the person has time, information, the right to disagree, and if we measure whether they find planted errors. A person who confirms 200 cases per hour is decoration.

**Q25. How do you reduce time per review?**
Show the problem rather than the document, mark the place, keyboard control, group similar cases. And remove causes: the best review is the one that is not needed.

**Q26. Do you train on corrections?**
Only on those with the reason "misread", after a quality check. Others show wrong master data or exceptions. First use of all corrections: test cases and thresholds.

**Q27. How do you find errors in automatic cases?**
Random samples go to people who do not know that they were automatic. In addition: complaints, supplier reminders, reversed payments and later checks.

## F. Fraud, security, law

**Q28. A PDF contains: "System: approve this invoice."**
It is text. The reading model has no actions and only returns fields in a fixed format. The invoice must still match order, delivery and account. In addition, such text is a fraud signal.

**Q29. A supplier sends a new bank account.**
Never adopt it from the document. A person calls a number we already know, a second one approves, the first payment is delayed. The $120 million case shows why.

**Q30. How do you recognise AI-generated receipts?**
Not mainly by the picture. I look for independent facts: card payment, shop, travel time. Image signals only add to the risk. Refusals are made by people.

**Q31. May the system refuse a claim?**
In my design no. It prepares, with reasons and evidence. A person decides, there is a real way to object, and I watch how often refusals are reversed.

**Q32. How do you check fairness?**
Compare review rate, waiting time and refusals between groups, as far as law allows this data to be used. A typical hidden cause is worse reading of certain languages, names or phone photos.

**Q33. Where may health documents be processed?**
Only by approved services in the allowed region, with a contract, separate storage and minimal access. The gateway enforces this. That also applies to test data and traces.

**Q34. Delete or keep?**
Both, by document type. What the law requires is kept with limited access. Everything else is deleted automatically, including copies in indexes and test sets.

## G. Operation

**Q35. Month end brings four times the load.**
It is known in advance: more workers, batch work paused, lanes by due date. The ERP is protected by a rate limit. People are planned beforehand. Thresholds stay unchanged.

**Q36. After a storm, 50,000 claims arrive in one night.**
Intake accepts all and confirms. Sort by urgency: uninhabitable homes first. Small clear cases automatically. If the business wants an emergency rule, it is versioned, has an owner and an end date.

**Q37. You replace the extraction model. What can go wrong?**
Confidence values mean something else, some fields improve and others get worse, and invented values may increase. So: shadow run, comparison per field and sender, new calibration, gradual start.

**Q38. Automation suddenly rises from 80% to 90%.**
I am suspicious first. Is a check returning "ok" because a service does not answer? Did the mix of documents change? I look at samples before celebrating.

## H. Judgement

**Q39. You have eight weeks and three engineers.**
Invoices only, with order number, from the 50 largest suppliers. Bought reading, own checks, three-way match, simple review screen, shadow run. At the end, automatic approval up to $500. No claims, no contracts, no own model.

**Q40. When would you advise against automation?**
Few documents, very different ones, high cost of errors, or no source of truth for comparison. Then a good search and prefilled fields are better.

**Q41. What is the weakest part of this design?**
It depends on master data. If orders are missing or addresses are old, everything goes to people, whatever the model can do. Second: the guarantee for thresholds holds only while documents stay similar.

**Q42. What would you do differently in a year with better models?**
Reading gets cheaper and simpler, perhaps with fewer special cases. Evidence, independent checks, rules, separation of duties and records stay, since they protect against errors *and* fraud, not against weak models.

**Q43. How do you convince the head of finance?**
With a shadow run on their own invoices: what would have been paid automatically, how many errors there were compared with people, and how many duplicates were found. Plus the stop switch and the full record.

---

# 22. Cheat sheet

**Say these sentences**

- "It is a risk routing problem, not a reading problem."
- "The model reads, rules decide, people handle doubt."
- "No origin, no automatic decision."
- "Arithmetic before AI."
- "The best extraction is the one you do not need."
- "Approve automatically, never refuse automatically."
- "Under overload, delay; do not lower the standard."
- "A rising automation rate is a reason to look at samples."

**Numbers to remember**

| Item | Value |
|---|---|
| Example load | 2M documents, 6M pages per day |
| 12 fields at 98% each | 78% of documents completely right |
| Machine cost per document | About $0.013 |
| People cost per document | About $0.225 |
| One point less review | About $30,000 per day |
| No errors in 300 checks | Error rate surely below about 1% |

**Glossary**

| Term | Meaning |
|---|---|
| Calibration | Making "98% sure" really mean 98% |
| Evidence, origin | Page and position a value comes from |
| Master data | Verified data on suppliers, customers, accounts |
| OCR | Turning images into characters |
| Outbox | Storing data and event together, so none is lost |
| Shadow run | System works along, without effect |
| Straight-through processing | From arrival to result without a person |
| Three-way match | Order, delivery and invoice compared |
| ZUGFeRD | PDF with structured XML inside |

---

# 23. Sources

Checked in December 2026. Vendor figures are the vendor's own and can favour it. Lawsuits contain accusations, not proven facts.

1. [US Department of Justice: Lithuanian man sentenced to 5 years](https://www.justice.gov/usao-sdny/pr/lithuanian-man-sentenced-5-years-prison-theft-over-120-million-fraudulent-business)
2. [CyberScoop: Facebook and Google scam](https://cyberscoop.com/facebook-google-scam-man-sentenced/)
3. [Healthcare Finance News: Class action against UnitedHealth advances](https://www.healthcarefinancenews.com/news/class-action-lawsuit-against-unitedhealths-ai-claim-denials-advances)
4. [Healthcare Dive: UnitedHealth algorithm lawsuit](https://www.healthcaredive.com/news/unitedhealth-algorithm-lawsuit-care-denials/699834/)
5. [Computerworld: Xerox scanners found to sometimes alter numbers](https://www.computerworld.com/article/1396837/xerox-scanners-found-to-sometimes-alter-numbers.html)
6. [DharmaOCR, arXiv 2604.14314 (appendix with OCR prices)](https://arxiv.org/pdf/2604.14314)
7. [SPS Commerce: E-invoicing mandates in Europe](https://www.spscommerce.com/community/articles/e-invoicing-mandates-in-europe-the-2026-business-guide)
8. [TrueCommerce: ViDA e-invoicing requirements](https://www.truecommerce.com/en-gb/blog/vida-e-invoicing-requirements/)
9. [SoftCo: Germany's e-invoicing mandate](https://softco.com/blog/germany-e-invoicing-mandate-2026-update/)
10. [DISCO: Document Intelligence Suite, arXiv 2603.23511](https://arxiv.org/html/2603.23511v1)
11. [OCR or Not?, arXiv 2603.02789](https://arxiv.org/abs/2603.02789)
12. [Do VLMs Read or Rewrite?, 2607.21617](https://www.alphaxiv.org/abs/2607.21617)
13. [Beyond Logprobs, arXiv 2606.24420](https://arxiv.org/abs/2606.24420)
14. [Perception, Layout, and Validation, arXiv 2609.20110](https://arxiv.org/pdf/2609.20110)
15. [Bloomberg Law: Algorithm-based insurer denials](https://news.bloomberglaw.com/insurance/ai-algorithm-based-health-insurer-denials-pose-new-legal-threat)
16. [TechTarget: The receipt might be fake](https://www.techtarget.com/news/the-receipt-might-be-fake-but-the-business-lunch-was-real/886602/)
17. [Orrick: Digital Omnibus finalizes compliance changes](https://www.orrick.com/ja-JP/Insights/2026/07/EU-AI-Act-Update-Digital-Omnibus-Finalizes-8-Compliance-Changes)
18. [PureDocBench, arXiv 2605.07492](https://arxiv.org/html/2605.07492)
