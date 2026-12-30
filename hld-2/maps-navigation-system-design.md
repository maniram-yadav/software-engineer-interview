# Maps and Navigation (Google Maps style): System Design (HLD)

A complete high-level design for a map, search, routing and live navigation service, with deep dives on **conflict resolution**, the **sudden rush onto a few roads** (its "Tatkal moment") and **double booking and double counting**.

> **What this is.** An interview-ready reference design. It is *not* a description of Google's internal architecture. Facts marked **(reported)** come from the public sources in section 26. Everything else is a design assumption that you should state aloud in an interview.

> **How Tatkal and dual booking map here.** Those are railway terms, but the same engineering problems appear in navigation:
>
> | Railway problem | Maps equivalent | Section |
> |---|---|---|
> | Tatkal opens and everyone wants one train | A stadium empties and 20,000 cars want the same road | [13](#13-deep-dive-the-tatkal-moment-a-rush-onto-a-few-roads) |
> | One berth, two passengers | One EV charger, two drivers reserve the same time | [14](#14-deep-dive-dual-booking-and-double-counting) |
> | One request processed twice | One GPS upload counted twice, creating a false jam | [14](#14-deep-dive-dual-booking-and-double-counting) |
> | One passenger on two tickets | One café listed twice on the map | [14](#14-deep-dive-dual-booking-and-double-counting) |
> | Booking conflict | The government says a road is open, drivers say it is closed | [12](#12-deep-dive-conflict-resolution) |

## Contents

1. [The problem in one minute](#1-the-problem-in-one-minute)
2. [Vocabulary](#2-vocabulary)
3. [Requirements](#3-requirements)
4. [Capacity estimation](#4-capacity-estimation)
5. [The seven decisions that shape the design](#5-the-seven-decisions-that-shape-the-design)
6. [High-level architecture](#6-high-level-architecture)
7. [Data model and storage](#7-data-model-and-storage)
8. [API design](#8-api-design)
9. [Deep dive: map tiles](#9-deep-dive-map-tiles)
10. [Deep dive: routing](#10-deep-dive-routing)
11. [Deep dive: live traffic, ETA and navigation](#11-deep-dive-live-traffic-eta-and-navigation)
12. [Deep dive: conflict resolution](#12-deep-dive-conflict-resolution)
13. [Deep dive: the Tatkal moment, a rush onto a few roads](#13-deep-dive-the-tatkal-moment-a-rush-onto-a-few-roads)
14. [Deep dive: dual booking and double counting](#14-deep-dive-dual-booking-and-double-counting)
15. [Place search and geocoding](#15-place-search-and-geocoding)
16. [Offline maps and poor GPS](#16-offline-maps-and-poor-gps)
17. [Location sharing](#17-location-sharing)
18. [Map build and publishing](#18-map-build-and-publishing)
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

"Design Google Maps" is really **four systems** that share one map:

| System | Question it answers | Main difficulty |
|---|---|---|
| **Map display** | What is around here? | Enormous read volume |
| **Place search** | Where is it? | Fuzzy text combined with distance |
| **Routing and ETA** | How do I get there, and when will I arrive? | Fast answers on a graph with a billion roads, whose costs keep changing |
| **Live navigation** | Am I still on the right road? | Millions of moving users, noisy GPS, weak networks |

Three things make it interesting:

- **Data at different speeds.** Roads change over weeks, traffic every minute, your position every second. They need different pipelines.
- **The readers are also the writers.** Drivers who use traffic data also produce it. Advice to drivers changes the traffic that the advice was based on.
- **Truth is uncertain.** No source knows for sure whether a road is open right now.

The core idea fits in one sentence:

> **Publish the slow-changing map as immutable versions, lay fast-changing traffic on top as small updates, and let the phone keep navigating even when the server cannot be reached.**

---

## 2. Vocabulary

| Term | Meaning |
|---|---|
| **Tile** | A square piece of the map at one zoom level |
| **Vector tile** | A tile holding shapes and labels; the phone draws it |
| **Segment** | A stretch of road between two junctions, in one direction. An edge in the graph |
| **Cell** | A small area with an ID, for example from S2, H3 or geohash |
| **Probe** | An anonymous position report from a moving phone |
| **Map matching** | Deciding which road a noisy GPS point belongs to |
| **Metric** | The current cost of every segment, such as travel time |
| **ETA** | Estimated time of arrival |
| **POI / place** | A shop, station, hospital or other named location |
| **Geocoding** | Address to coordinates. Reverse geocoding is the opposite |

---

## 3. Requirements

### 3.1 Functional

- Show and zoom a map; traffic layer
- Search places and addresses, with autocomplete
- Routes for driving, walking, cycling and two-wheelers, with alternatives
- Turn-by-turn navigation with rerouting
- Live traffic, incidents and road closures
- Reports and edits from users; edits from businesses and authorities
- Offline maps
- Share live location
- Reserve a scarce resource at the destination, such as an EV charger or parking space

**Out of scope** (say so): street-level imagery, reviews, public transport timetables, self-driving maps.

### 3.2 Non-functional

| Quality | Target |
|---|---|
| **Tile load, p95** | 100 ms from the CDN |
| **Autocomplete, p95** | 150 ms |
| **Route, p95** | 500 ms |
| **Traffic freshness** | Under 2 minutes from road to screen |
| **Official closure** | On active routes in under 1 minute |
| **Availability** | 99.99% for tiles and routing. Active navigation continues with no server at all |
| **ETA quality** | Measured on real trips: share within a set error, by city and trip length |
| **Consistency** | Eventual for the map and traffic; **strong for reservations** |
| **Privacy** | Location history is among the most sensitive data there is |

### 3.3 Consistency by data type

| Data | Model | Why |
|---|---|---|
| Tiles, road graph | Immutable versions | Old but complete is better than new but mixed |
| Traffic | Eventual, seconds to minutes | It is an estimate anyway |
| Place edits | Versioned, reviewed | Conflicts are common |
| Charger or parking reservation | Strong | One physical space |

---

## 4. Capacity estimation

### 4.1 Public reference points

| Metric | Value |
|---|---|
| Monthly users | Over 2 billion **(reported)** |
| Map updates per day | Over 100 million **(reported)** |
| Distance driven with it per day | Over 1 billion km **(reported, 2020)** |
| Trips with an accurate ETA | Over 97% **(reported, 2020)** |

### 4.2 Design calculations

| Metric | Calculation | Result |
|---|---|---|
| Daily users | Assumption | 500 million |
| Tile requests | 500M x 100 / 86,400 = 580K/s; x 3 for peak | **1.7M/s** |
| Tiles from origin | 5% miss the CDN | 87K/s |
| Tile bandwidth | 1.7M x 30 KB | ~52 GB/s, or ~420 Gbps, mostly CDN |
| Route requests | 1B per day = 11.6K/s; x 3 | **35K/s** |
| Navigation sessions at once | 200M/day x 20 min / 1,440 = 2.8M; x 3 | ~8M, design for **10M** |
| Position points | 10M x 1 per second | 10M/s created on phones |
| Upload requests | Batched every 15 s | **~670K/s** |
| Position data | 10M/s x 20 bytes | 200 MB/s |
| Map edits | 100M / 86,400 | ~1,200/s |

### 4.3 How big is the world?

**Tiles.** The number at zoom `z` is 4^z.

- Up to zoom 14 there are ~358 million tiles. About 30% cover land, and 15 KB each gives **~1.6 TB**.
- At zoom 21 there would be 4.4 *trillion*. So we stop at 14 and let the phone enlarge **vector** data. Images could not do this.

**Road graph.** Assume 500 million junctions and 1.2 billion directed segments.

- ~32 bytes per segment = **~40 GB**, so it fits in one large server's memory.
- One metric (4 bytes per segment) is only **~5 GB**.

> **Say this in the interview:** *"The whole world's road graph fits in memory, so routing is not a storage problem. It is an algorithm problem: ordinary Dijkstra would visit hundreds of millions of junctions, and I have 500 ms."*

---

## 5. The seven decisions that shape the design

| # | Decision | Why |
|---|---|---|
| 1 | **Immutable, versioned map releases.** | Safe caching, instant rollback, no mixture of old and new. |
| 2 | **Vector tiles through a CDN.** | Small, sharp at any zoom, styled on the phone. |
| 3 | **Separate the road network from its costs.** | The network changes weekly, costs every minute. |
| 4 | **Precompute shortcuts by region.** | Makes long routes fast, and traffic updates cheap. |
| 5 | **The phone navigates by itself.** | Tunnels and dead zones are normal. |
| 6 | **Batch and anonymise positions early.** | Saves battery, network and, above all, privacy. |
| 7 | **Spread drivers across routes.** | If all get the same "best" road, it stops being the best. |

---

## 6. High-level architecture

```mermaid
flowchart TB
    APP["Phone app<br/>map drawing, GPS, local navigation"] --> CDN["CDN<br/>tiles and offline packs"]
    APP --> GW["API gateway"]

    subgraph SERVE["Serving plane"]
        GW --> SR["Place search"]
        GW --> RT["Routing and ETA"]
        GW --> NAV["Navigation updates"]
        GW --> RES["Reservations"]
    end

    subgraph FAST["Traffic plane: seconds to minutes"]
        GW --> ING["Position ingest"]
        ING --> K[["Kafka"]]
        K --> MM["Map matching"]
        MM --> AGG["Speed per segment"]
        AGG --> PRED["Traffic prediction"]
        PRED --> TS[("Live traffic store")]
    end

    subgraph SLOW["Map plane: hours to days"]
        SRC["Authorities, imagery,<br/>users, businesses"] --> CONF["Conflict resolution"]
        CONF --> MDB[("Master map DB")]
        MDB --> BUILD["Map build"]
        BUILD --> REL[("Immutable releases")]
    end

    REL --> CDN
    REL --> RT
    REL --> SR
    TS --> RT
    TS --> NAV
    RES --> RDB[("Reservation DB")]
```

| Plane | Rhythm | Failure effect |
|---|---|---|
| **Serving** | Milliseconds | Users notice at once |
| **Traffic** | Minutes | Routes use typical speeds instead of live ones |
| **Map** | Hours to days | Yesterday's map, which almost nobody notices |

**This separation is the main availability idea.** Slow parts can fail for hours without stopping navigation.

---

## 7. Data model and storage

```mermaid
erDiagram
    JUNCTION ||--o{ SEGMENT : "starts"
    SEGMENT ||--o{ TURN_RULE : "limited by"
    SEGMENT ||--o{ SEGMENT_SPEED : "has live"
    SEGMENT ||--o{ INCIDENT : "affected by"
    PLACE ||--o{ PLACE_CLAIM : "described by"
    PLACE ||--o{ CONNECTOR : offers
    CONNECTOR ||--o{ RESERVATION : "reserved through"

    SEGMENT {
        bigint segment_id PK "stable across releases"
        bigint from_junction FK
        bigint to_junction FK
        int length_m
        string road_class
        string access_rules
    }
    TURN_RULE {
        bigint from_segment PK
        bigint to_segment PK
        string rule "BANNED or delay"
    }
    SEGMENT_SPEED {
        bigint segment_id PK
        datetime window_start PK
        float speed_kmh
        float confidence
    }
    INCIDENT {
        string incident_id PK
        string type
        string state "SUSPECTED, CONFIRMED, CLEARED"
        datetime expires_at
    }
    PLACE {
        string place_id PK
        string name
        bigint cell_id "spatial index"
        int version
    }
    PLACE_CLAIM {
        string claim_id PK
        string place_id FK
        string field
        string value
        string source
        float trust
        datetime observed_at
    }
    RESERVATION {
        string reservation_id PK
        string connector_id FK
        string vehicle_id
        tstzrange during
        string state
    }
```

| Data | Store | Key | Reason |
|---|---|---|---|
| Tiles | Object storage and CDN | `version/z/x/y` | Immutable files |
| Road graph | Memory-mapped files on routing servers | Region | No network calls during a search |
| Live speeds | In-memory KV, pushed to routing servers | `segment_id` | Small and fast-changing |
| Past speeds | Column store | `segment_id`, time of week | Typical patterns, training |
| Places | Distributed SQL, plus a search index | `place_id` | Edits need transactions |
| Reservations | PostgreSQL or similar | `site_id` | Exclusion constraints |
| Raw positions | Kafka, short retention | Temporary session ID | Privacy |

### 7.1 Spatial indexing

A normal index sorts one value, but location has two. Cell systems turn two dimensions into one ID, so nearby places usually have nearby IDs.

| System | Shape | Good for | Watch out for |
|---|---|---|---|
| **Geohash** | Rectangles | Simple prefix queries | Neighbours can have very different codes at borders |
| **Quadtree** | Squares that split where data is dense | Uneven density | Must be maintained |
| **S2** | Near-equal squares on a sphere | Range queries, any region shape | More complex library |
| **H3** | Hexagons | Density, neighbours, demand maps | Children do not fit exactly inside parents |

We use **S2-style cells** for lookups and map partitioning. **Always search the neighbouring cells too.** The nearest petrol pump may be 20 m away across a cell border.

---

## 8. API design

| API | Notes |
|---|---|
| `GET /tiles/{version}/{z}/{x}/{y}.pbf` | Immutable, cached for a year |
| `GET /v1/map/manifest` | Current map version; cached for a minute |
| `GET /v1/autocomplete?q=&session=` | Location is sent in a header or body, not the URL |
| `POST /v1/routes` | Origin, destination, mode, departure time |
| `POST /v1/navigation/{id}/updates` | Position batch up, route news down |
| `POST /v1/reports` | Crash, closure, wrong turn |
| `POST /v1/places/{id}/edits` | Includes the version that was edited |
| `POST /v1/reservations` | Idempotency key required |

Route requests use `POST`, although they only read. A URL containing someone's home and clinic would end up in many logs.

```json
{
  "mapVersion": "2026-12-29.1",
  "trafficAsOf": "2026-12-30T10:04:00Z",
  "routes": [
    { "id": "r1", "durationS": 1740, "typicalS": 1500,
      "segments": "<encoded>", "polyline": "<encoded>",
      "steps": [ { "turn": "LEFT", "road": "MG Road", "distanceM": 400 } ] }
  ]
}
```

The response names its **map version**. The phone then knows whether its tiles, offline data and route belong together.

---

## 9. Deep dive: map tiles

### 9.1 From coordinates to a tile

```python
import math

def lonlat_to_tile(lon, lat, z):
    """Web Mercator: which tile contains this point at zoom z?"""
    n = 2 ** z
    x = int((lon + 180.0) / 360.0 * n)
    y = int((1.0 - math.asinh(math.tan(math.radians(lat))) / math.pi) / 2.0 * n)
    return min(max(x, 0), n - 1), min(max(y, 0), n - 1)
```

A phone screen needs about 6 to 20 tiles. It also fetches the next ring and the next zoom level in advance.

### 9.2 Raster or vector?

| | Raster images | Vector tiles (**chosen**) |
|---|---|---|
| Who draws | Server | Phone |
| Rotation, tilt, night mode | New images each time | Restyle locally |
| Languages | One set each | Labels chosen on the phone |
| Storage | Needs every zoom level | Stop at zoom 14 |
| Old phones | Easy | Needs graphics power |

Satellite pictures remain raster.

### 9.3 Never purge: version instead

```mermaid
sequenceDiagram
    autonumber
    participant B as Map build
    participant O as Object storage
    participant M as Manifest
    participant C as CDN
    participant P as Phone

    B->>O: Upload tiles under /v42/ (v41 stays)
    B->>B: Validate v42
    B->>M: Current version is v42 for 1% of users
    P->>M: Which version?
    M-->>P: v42
    P->>C: GET /v42/14/11723/7596
    C->>O: Miss: fetch once
    O-->>C: Tile, cache for a year
    C-->>P: Tile
    Note over M: Problem found: point back to v41. No purge needed
```

**Do not make every release cold.** If all tiles got new URLs daily, the CDN would have to fetch everything again. Name tiles by *content hash*, or give each region its own version, so unchanged tiles stay cached.

**Traffic colours are a separate layer** with a cache time of about a minute. They never touch the base map.

---

## 10. Deep dive: routing

This is the algorithmic heart. Build it up in steps.

### 10.1 From Dijkstra to precomputation

| Step | Algorithm | On a continent | Limitation |
|---|---|---|---|
| 1 | **Dijkstra** | Seconds | Explores in every direction |
| 2 | **A\*** | Faster | Uses distance to the target as a guide; still visits very many junctions |
| 3 | **Both ends at once** | Faster again | Still too slow at 35K/s |
| 4 | **Contraction hierarchies** | Well under a millisecond | Shortcuts depend on the costs. New traffic means costly rebuilding |
| 5 | **Partition overlay (CRP)** | Milliseconds | Slightly slower queries, but **new costs in about a second (reported)** |

**Choice: step 5**, because traffic changes the costs every minute. This is the idea of *Customizable Route Planning*, whose authors report real-time queries, and about a second or less to apply new costs even on continental networks **(reported)**.

### 10.2 The overlay idea

Driving from Mumbai to Delhi, you do not think about side streets in Jaipur. You only need to know: *if I enter this area here and leave there, how long does it take?*

```mermaid
flowchart LR
    subgraph A["Start cell: every street"]
        S(("Start")) --> a1["side street"] --> A1(("exit A1"))
        S --> a2["side street"] --> A2(("exit A2"))
    end
    subgraph M["Middle cell: border shortcuts only"]
        M1(("M1")) -->|"41 min"| M3(("M3"))
        M1 -->|"55 min"| M4(("M4"))
        M2(("M2")) -->|"38 min"| M4
    end
    subgraph B["End cell: every street"]
        B1(("entry B1")) --> b1["side street"] --> T(("End"))
    end
    A1 --> M1
    A2 --> M2
    M3 --> B1
    M4 --> B1
```

Three phases, each with its own rhythm:

```mermaid
flowchart LR
    P["1. Partition<br/>split the map into cells<br/>weekly, hours"] --> C["2. Customise<br/>compute border-to-border times<br/>every minute, about a second"]
    T["Live traffic"] --> C
    C --> Q["3. Query<br/>streets near both ends,<br/>shortcuts in between<br/>milliseconds"]
```

**The key benefit:** if traffic changes in one cell, **only that cell** is recomputed. Cells are independent, so this runs in parallel.

### 10.3 Working code, one level

```python
import heapq

def search(neighbours, source, target=None):
    dist, heap = {source: 0}, [(0, source)]
    while heap:
        d, u = heapq.heappop(heap)
        if u == target:
            return d
        if d > dist[u]:
            continue
        for v, w in neighbours(u):
            if d + w < dist.get(v, float("inf")):
                dist[v] = d + w
                heapq.heappush(heap, (d + w, v))
    return dist if target is None else float("inf")


class Overlay:
    """graph[u] = [(v, cost), ...] and cell[u] = the cell containing junction u."""

    def __init__(self, graph, cell):
        self.graph, self.cell = graph, cell
        self.border = {c: set() for c in set(cell.values())}
        for u in graph:
            for v, _ in graph[u]:
                if cell[u] != cell[v]:
                    self.border[cell[u]].add(u)
                    self.border[cell[v]].add(v)
        self.shortcuts = {}
        for c in self.border:
            self.customise(c)

    def customise(self, c):
        """Run again for one cell when its traffic changes."""
        inside = lambda u: [(v, w) for v, w in self.graph[u] if self.cell[v] == c]
        self.shortcuts[c] = {}
        for b in self.border[c]:
            dist = search(inside, b)
            self.shortcuts[c][b] = [(x, dist[x]) for x in self.border[c] if x != b and x in dist]

    def query(self, s, t):
        ends = {self.cell[s], self.cell[t]}
        def neighbours(u):
            c = self.cell[u]
            if c in ends:
                return self.graph[u]                      # full detail near both ends
            crossing = [(v, w) for v, w in self.graph[u] if self.cell[v] != c]
            return self.shortcuts[c][u] + crossing        # shortcuts elsewhere
        return search(neighbours, s, t)
```

A real system uses several levels (city, state, country), searches from both ends, and then unpacks shortcuts into actual roads.

### 10.4 What real routing adds

| Need | Approach |
|---|---|
| **Turn bans and delays** | Costs on *pairs* of segments, not junctions. An unprotected right turn may cost 40 s |
| **Travel time in the future** | The road 2 hours ahead must use *its* speed in 2 hours |
| **Avoid tolls, two-wheelers, trucks** | One metric per profile (~5 GB each), same partition |
| **Alternatives** | Must be sensible: not much longer, clearly different, with no silly detours |
| **Stable choice** | Suggest a change only if it saves a meaningful amount, for example over 3 minutes and 10% |

---

## 11. Deep dive: live traffic, ETA and navigation

### 11.1 From phones to traffic colours

```mermaid
flowchart LR
    P["Phones<br/>1 point/s, sent every 15 s"] --> G["Ingest<br/>dedupe, temporary ID"]
    G --> K[["Kafka<br/>by session"]]
    K --> M["Map matching"]
    M --> K2[["Kafka<br/>by segment"]]
    K2 --> W["1-min windows<br/>robust speed"]
    W --> F["Blend with typical<br/>speed by confidence"]
    F --> C["Customise<br/>changed cells"]
    F --> L["Traffic colours"]
    F --> H[("History")]
    H --> ML["Prediction model"]
    ML --> C
```

**Why two Kafka topics?** Matching needs one phone's points *in order*, so the first key is the session. Averaging needs all vehicles on one road, so the second key is the segment.

**Robust speed.** Use the median, not the mean. One parked delivery van should not turn a road red. Recognise buses, bicycles and pedestrians, and leave them out of car speeds.

**Few vehicles, little trust.** Blend live and typical values:

> `speed = confidence x live + (1 - confidence) x typical for this time of week`

With one car at 3 a.m., rely mostly on history. **No data does not mean no traffic**, and it does not mean a jam either.

### 11.2 Map matching

GPS is often wrong by 5-20 m, and by more among tall buildings. The nearest road can be the wrong one, for example a flyover above a service road.

```mermaid
flowchart LR
    subgraph T1["Point 1"]
        A1["Highway: 6 m"]
        B1["Service road: 4 m"]
    end
    subgraph T2["Point 2"]
        A2["Highway: 5 m"]
        B2["Service road: 9 m"]
    end
    subgraph T3["Point 3"]
        A3["Highway: 4 m"]
        B3["Side street: 7 m"]
    end
    A1 ==>|"likely"| A2
    B1 -->|"possible"| B2
    B1 -.->|"no link: unlikely"| A2
    A2 ==>|"likely"| A3
    B2 -->|"possible"| B3
```

A **hidden Markov model** scores each candidate by distance from the GPS point, and each step by whether one could really drive between the two roads in that time. The Viterbi algorithm picks the best *whole path*. Point 1 is nearer to the service road, but the path as a whole says highway.

### 11.3 ETA

`ETA = sum of the predicted time on each segment when you will reach it + turns and signals`

A model combines live speeds, typical patterns, road type, weather and events. DeepMind described graph neural networks over groups of adjacent roads, "supersegments", for this in Google Maps **(reported)**.

- **Train on completed trips, and check by city and time of day.** A good global average can hide a bad city.
- **Fallback:** if the model fails, use typical speeds. An ETA is never simply missing.
- **Late is worse than early.** For the airport, show a range, not false precision.

### 11.4 Navigation: the phone is in charge

```mermaid
stateDiagram-v2
    [*] --> Planning
    Planning --> OnRoute: Route, alternatives and map data on the phone
    OnRoute --> OnRoute: Position matched, instruction spoken
    OnRoute --> Suspect: Position does not fit the route
    Suspect --> OnRoute: Only GPS noise
    Suspect --> OffRoute: Several points and heading agree
    OffRoute --> OnRoute: New route from server or phone
    OnRoute --> NoSignal: Network or GPS lost
    NoSignal --> OnRoute: Signal is back
    OnRoute --> Arrived
    Arrived --> [*]
```

| Task | Where | Why |
|---|---|---|
| Matching, voice, off-route detection | Phone | Must work instantly and in tunnels |
| First reroute | Phone if possible | Too important to wait for a network |
| Better route because of traffic | Server | Needs live data |
| Closure on the current route | Server, pushed | Only the server knows |

**Server work stays small.** The server registers which *road stretches* active routes use. When a stretch changes significantly, only those trips are re-evaluated. Recomputing 10 million routes every minute would waste almost all of the effort.

---

## 12. Deep dive: conflict resolution

In a booking system, conflicts are about *who was first*. In maps, they are mostly about ***who is right***.

### 12.1 Sources disagree

A road: the city says **open**. Two users report **closed**. No vehicle has passed for 20 minutes, though 15 are usual. Which is true?

| Source | Strength | Weakness |
|---|---|---|
| Authority feed | Trusted, planned closures | Often late or not updated |
| Vehicle positions | Current and hard to fake at volume | Quiet roads give no signal |
| User reports | Fast, with detail | Mistakes and vandalism |
| Imagery | Shows the physical road | Weeks or months old |
| Business owner | Knows opening hours | May exaggerate or misplace |

**Method: store claims, not facts.** Every source adds a *claim* with a trust score and time. The published value is **computed** from all claims, so it can be explained and recomputed when a source proves unreliable.

```mermaid
flowchart TB
    A["Authority: open<br/>trust 0.9, 5 days old"] --> E["Evidence score<br/>trust x freshness x independence"]
    B["2 users: closed<br/>trust 0.6, 3 min old"] --> E
    C["No vehicles for 20 min,<br/>15 expected"] --> E
    E --> D{"Confidence<br/>of closure"}
    D -->|"high"| X["Close, reroute drivers"]
    D -->|"medium"| Y["Warn, add a time penalty,<br/>ask nearby drivers"]
    D -->|"low"| Z["No change"]
    X --> R["Keep checking:<br/>vehicles passing reopens it"]
```

**Independence matters.** Fifty reports from one device group are one report.

### 12.2 The two mistakes do not cost the same

| Mistake | Cost |
|---|---|
| Show a closed road as open | A detour, or real danger at a flooded underpass or broken bridge |
| Show an open road as closed | Drivers sent the long way; shops lose visitors |

So thresholds depend on the *type*: act on weak evidence for **danger**, and demand strong evidence for **permanent** changes. **Every temporary closure expires** unless renewed, or the map fills with old ones.

### 12.3 Road closure states

```mermaid
stateDiagram-v2
    [*] --> SUSPECTED: First report, or vehicles vanish
    SUSPECTED --> CONFIRMED: Authority, or enough independent evidence
    SUSPECTED --> [*]: Expires, or vehicles pass
    CONFIRMED --> CLEARING: Several vehicles pass
    CLEARING --> CONFIRMED: Vehicles stop passing
    CLEARING --> [*]: Traffic is normal
    CONFIRMED --> PERMANENT: Reviewed by a person
    PERMANENT --> [*]: Road removed in the next map release
```

**Beware of the feedback loop:** once we close a road, we send nobody there, so no vehicles pass, which looks like proof that it is closed. Look at vehicles *not* following our advice, and let closures expire.

### 12.4 Two people edit the same place

Edits carry the version they were based on:

```sql
UPDATE place
   SET opening_hours = :hours, version = version + 1
 WHERE place_id = :id AND version = :base_version;
-- 0 rows changed: someone edited first. Load the new version and compare.
```

- **Different fields** (hours and phone number): merge both.
- **Same field:** compare trust. A verified owner outranks a visitor on opening hours; for the *location*, evidence from visits may outrank the owner.
- **Repeated back-and-forth edits:** lock the field and send it to a reviewer.

### 12.5 Conflict catalogue

| Conflict | Rule |
|---|---|
| Official and observed state differ | Weighted evidence; recent strong evidence beats old official data |
| Two edits to one place | Version check, merge by field, then trust |
| Speed limits from sign and database differ | Use the more recent verified source; show the lower one while uncertain |
| Phone and server suggest different routes | The driver's current route stays unless the saving is meaningful |
| Route from map v41, tiles from v42 | The trip keeps its version; translate or recompute |
| Live and predicted speeds differ | Live for the next minutes, prediction further ahead |
| Traffic windows arrive late or out of order | Event time with a short wait; later data corrects history only |
| Two builds try to publish | One publisher, guarded version step (section 18) |
| Neighbouring regions disagree at a border road | Shared junctions belong to one region; the build fails if they do not match |
| Disputed borders and names | Policy and local law decide what each market sees; engineering provides separate views |
| User is on a road the map does not have | Do not force a match. Many such drives become evidence of a new road |

---

## 13. Deep dive: the Tatkal moment, a rush onto a few roads

At 22:00 a match ends. **20,000 cars leave one stadium within an hour**, all asking for a route from the same place. Two different things break, and strong candidates separate them.

```mermaid
flowchart TB
    E["Match ends, 20,000 drivers"] --> D["Digital rush"]
    E --> P["Physical rush"]
    D --> D1["Same tiles, same cell,<br/>same routes requested at once"]
    P --> P1["Roads carry a fixed number<br/>of cars per hour"]
    D1 --> S1["Solved with caching<br/>and precomputation"]
    P1 --> S2["Cannot be scaled:<br/>must be shared fairly"]
```

### 13.1 The digital rush is the easy part

- Tiles for the area are already on the CDN.
- Many people ask for almost the same route. **Compute popular stretches once** and share them; only the first and last streets differ.
- Hot cells get extra replicas. Events are known in advance, as Tatkal is, so prepare before 22:00.
- The upload interval for that area can rise from 15 to 30 s. With thousands of vehicles, a sample is enough.

### 13.2 The physical rush: herding

A road lane is scarce stock, like berths. One example, for 6,000 cars going in one direction in an hour:

| Route | Empty road | Capacity |
|---|---|---|
| **A** | 20 min | 3,600 cars/h |
| **B** | 24 min | 1,800 cars/h |
| **C** | 28 min | 1,800 cars/h |

Using the standard BPR formula from traffic engineering, `time = empty time x (1 + 0.15 x (cars / capacity)^4)`:

| Strategy | Result |
|---|---|
| **Everyone gets the "fastest" route A** | A slows from 20 to **~43 min** |
| **A looks bad, so everyone is sent to B** | B collapses far beyond capacity, then everyone is sent back |
| **Share: ~4,360 on A and ~1,640 on B** | Both take **~26.5 min**. C is not needed |

The second line is **oscillation**. It is the traffic version of a retry storm.

### 13.3 How we share the roads

```mermaid
sequenceDiagram
    autonumber
    participant D as Drivers
    participant R as Routing
    participant L as Road load forecast

    D->>R: Route from the stadium
    R->>L: How many cars have we already sent to A and B?
    L-->>R: A at 95% of capacity soon, B at 40%
    R->>R: Predict times including those cars
    R-->>D: Similar drivers get A or B, weighted
    R->>L: Add this trip to the forecast
    Note over R,L: Measured speeds correct the forecast every minute
```

| Technique | Purpose |
|---|---|
| **Count our own advice** | Include cars already sent, not only cars measured now |
| **Weighted choice** among routes of similar time | Avoid everyone choosing the same one |
| **Do not switch too easily** | Reroute only for a real saving, and stagger the changes |
| **Stable choice per trip** | Refreshing the app must not flip the answer |

**Fairness and honesty:** never send someone on a clearly slower route for the good of others without telling them. Choose among routes that are close to equal. Also respect limits on small residential streets, schools and hospitals.

**We see only part of the traffic.** Other apps and local drivers exist, so measured speeds always correct the forecast.

### 13.4 Emergencies

In a flood or evacuation, the priorities change:

1. Official closures and evacuation routes override our own optimisation.
2. Safety beats speed: avoid risky roads even with weak evidence.
3. Protect routing and closures; switch off extras.
4. Push the area's offline map early, because mobile networks may fail.

### 13.5 The literal Tatkal: 8 chargers, 200 cars

On a holiday, 200 electric cars drive along a highway with 8 fast chargers. If we send everyone to the best station, they queue for hours. If two drivers reserve the same plug, one is stranded. That is true double booking, and it comes next.

---

## 14. Deep dive: dual booking and double counting

Six forms. Name them separately.

| # | Form | Example | Defence |
|---|---|---|---|
| 1 | **One place, two drivers** | Two cars reserve charger 3 at 14:00 | Exclusion constraint on time |
| 2 | **One driver, two places** | A car reserves three stations "just in case" | One active reservation per vehicle and time |
| 3 | **One event, counted twice** | A retried upload doubles the number of cars | Batch ID and idempotent counting |
| 4 | **One incident, many reports** | 40 reports of one crash appear as 40 crashes | Cluster by road, time and type |
| 5 | **One place, two listings** | A café exists twice with different hours | Entity matching and merge |
| 6 | **One trip, two sessions** | Phone and car display both navigate and both send positions | One primary device per trip |

### 14.1 Reserving a charger

A reservation is a **time range** on one plug, just as a berth is a range of stations. The same database rule works:

```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;

CREATE TABLE reservation (
  reservation_id  text        PRIMARY KEY,
  connector_id    text        NOT NULL,
  vehicle_id      text        NOT NULL,
  during          tstzrange   NOT NULL,         -- '[14:00, 14:40)' plus a buffer
  state           text        NOT NULL,         -- HELD, CONFIRMED, CANCELLED, EXPIRED
  hold_expires_at timestamptz,
  CHECK (NOT isempty(during)),
  CONSTRAINT one_car_per_connector EXCLUDE USING gist (
    connector_id WITH =, during WITH &&
  ) WHERE (state IN ('HELD', 'CONFIRMED')),
  CONSTRAINT one_place_per_car EXCLUDE USING gist (
    vehicle_id WITH =, during WITH &&
  ) WHERE (state IN ('HELD', 'CONFIRMED'))
);

-- In the same transaction as a new hold, first clear expired ones:
UPDATE reservation SET state = 'EXPIRED'
 WHERE connector_id = :connector AND state = 'HELD' AND hold_expires_at < now();
```

The first constraint solves form 1 and the second form 2. **An expired hold still blocks others until its state changes**, because the constraint does not look at the clock. That is why expired holds are cleared first.

The table is partitioned by station operator or area. The per-vehicle rule crosses those partitions, so at large scale it becomes a separate record keyed by vehicle, claimed first.

```mermaid
sequenceDiagram
    autonumber
    participant A as Asha's car
    participant R as Reservation service
    participant S as Charging station
    participant B as Ben's car

    A->>R: Hold plug 3, 14:00-14:40 (ETA 13:55)
    B->>R: Hold plug 3, 14:10-14:50
    R-->>A: Held for 2 min, then confirmed
    R-->>B: Not free. Plug 3 from 14:45, or 12 km on from 14:15
    Note over R: 13:50 Traffic: Asha's ETA is now 14:20
    R->>R: Move to 14:20-15:00 if it fits, otherwise keep a grace period
    A->>S: Arrives, starts charging
    S->>R: Plug 3 in use
```

**What makes this different from trains: arrival time is a prediction.**

| Case | Handling |
|---|---|
| Driver will be late | Move the slot if possible; otherwise a grace period of ~10 min, then release |
| Driver never comes | Released automatically; repeated no-shows lose the privilege |
| Plug is broken | Station status overrides the reservation; rebook and notify |
| A car without a reservation is plugged in | **The physical world wins.** Rebook the driver, tell the operator |
| Station belongs to another company | *Their* system is the authority. We hold through their API and never confirm on our own |

The last case is the most important. A second copy of the truth is how double booking happens.

### 14.2 Counting each position once

A phone in poor coverage sends a batch, gets no reply, and sends it again. Counted twice, a quiet road can look crowded.

- Each batch has an ID: temporary session + sequence number. The ingest layer drops repeats.
- Count **distinct vehicles** per segment and window, never points. A slow car sends many points; it is still one car.
- Stream processing uses checkpoints and writes results by key `(segment, window)`, so a recomputation **overwrites** instead of adding.

### 14.3 Forty reports, one crash

Group reports that match in type, road, direction, and closeness in space and time. Later reports **strengthen** the incident and extend its life. A crash on the opposite carriageway is a *different* incident, although it is only 10 m away.

### 14.4 Duplicate places

```mermaid
flowchart LR
    N["New or changed place"] --> B["Candidates in the same<br/>and neighbouring cells"]
    B --> S["Compare name, address,<br/>phone, category, distance"]
    S --> D{"Match score"}
    D -->|"high"| M["Merge<br/>keep one ID, redirect the other"]
    D -->|"unsure"| H["Human review"]
    D -->|"low"| K["Separate places"]
```

- **Compare only nearby places.** Comparing all 250 million with each other is impossible.
- **Merging must be reversible.** Keep the original claims, so a wrong merge can be split.
- **The old ID redirects.** Saved places and links must keep working.
- **Similar is not the same.** Two ATMs of one bank in one building, or a chain's shops on both sides of a street, are separate.

### 14.5 Phone and car display

Each trip has one primary device, held with a lease. The other mirrors it. If the phone's battery dies, the car takes over with a higher trip version, and later messages from the phone are ignored.

---

## 15. Place search and geocoding

```mermaid
flowchart LR
    Q["'coffee near'"] --> U["Understand<br/>category, name or address?"]
    U --> C["Candidates<br/>text index within cells"]
    C --> N{"Enough<br/>results?"}
    N -->|no| W["Widen the area"] --> C
    N -->|yes| R["Rank<br/>relevance, distance, open now, quality"]
    R --> O["Results"]
```

- **Ranking balances text match and distance.** For "coffee", 300 m matters. For "Taj Mahal", the famous one wins from any distance.
- **Autocomplete:** precomputed suggestions by prefix and area, a short delay between keystrokes, and one billing and ranking *session* until a choice is made.
- **Addresses are hard.** Many have no house number, only "behind the temple, near the petrol pump". Combine landmarks, postcodes and short location codes. Return a *confidence*, and say so when it is only approximate.
- **Entrance, not centre.** The middle of an airport's area may be a runway. Store entry points for cars and for pedestrians.
- **Many scripts and spellings:** transliteration and local names.
- **Distance as the crow flies misleads.** For the first few results, use real travel time.

---

## 16. Offline maps and poor GPS

| Situation | Handling |
|---|---|
| Offline area | A pack with tiles, road graph, places and typical speeds. Updated by *difference*, on Wi-Fi |
| Route offline | Same algorithm on the phone, without live traffic; the app says so |
| Tunnel | Continue with speed, gyroscope and road shape (dead reckoning) |
| Tall buildings | Map matching, sensors and Wi-Fi hints; wider "off route" tolerance |
| Parallel flyover and road | Uncertain: keep both possibilities, ask, or wait for the next junction |
| Offline pack is old | Warn; use the server's route when connected |
| Edits made offline | Sent later with their base version, so conflicts are detected |

**Versions must match.** A phone may have an offline pack from v38 while the server uses v42. Segment IDs stay stable where possible. Otherwise, routes are exchanged as *road descriptions* (shape, class, direction), which both sides can match to their own map.

---

## 17. Location sharing

"Share my trip with family" is a small real-time system:

- The sender publishes every ~10 s. The server keeps **only the last position**, with an expiry.
- Viewers receive updates by WebSocket or push. The number of viewers per trip is small, so fan-out is easy.
- **Consent is explicit, limited in time and always visible** to the sender. Remind them while sharing is on, because this feature can be abused to control someone.
- Stopping takes effect immediately, and the last position is deleted.

---

## 18. Map build and publishing

```mermaid
flowchart LR
    M[("Master map<br/>claims resolved")] --> S["Frozen snapshot"]
    S --> G["Road graph<br/>and partition"]
    S --> T["Vector tiles"]
    S --> I["Search index"]
    S --> O["Offline packs"]
    G & T & I & O --> V{"Validation"}
    V -->|"fail"| X["Stop. Old version stays"]
    V -->|"pass"| P["Publish as one release<br/>1%, 10%, 100%"]
    P --> R["Rollback: move the pointer back"]
```

- **All parts come from one snapshot**, so a road shown on the map also exists for routing.
- **Validation catches disasters:** compare with the previous release. Alarm if a city becomes unreachable, 2% of roads vanish, or reference routes change by over 20%.
- **Urgent changes do not wait** for a release. Closures travel through the traffic plane in seconds.

### 18.1 Two builds publish at once

Build 42 is slow. Build 43 finishes first and publishes. Then 42 finishes and would replace newer data with older. A guarded step prevents it:

```sql
UPDATE map_release SET current_version = :new_version
 WHERE region = :region AND current_version < :new_version;
-- 0 rows changed: a newer release is already live. Discard this one.
```

Rollback is a separate, deliberate command that moves the pointer back to the old release and **pauses automatic publishing** for that region, so a waiting build cannot undo it.

---

## 19. Scalability and multi-region

```mermaid
flowchart TB
    U["Users"] --> E["Nearest edge: tiles"]
    U --> R1 & R2
    subgraph R1["Region: Asia"]
        S1["Routing: full Asia graph,<br/>world motorways"]
        T1["Traffic pipeline: Asian roads"]
        P1["Search replicas"]
    end
    subgraph R2["Region: Europe"]
        S2["Routing: full Europe graph,<br/>world motorways"]
        T2["Traffic pipeline: European roads"]
        P2["Search replicas"]
    end
    REL[("Immutable releases")] --> R1 & R2
    T1 <-.->|"segment speeds only,<br/>never positions"| T2
```

| Layer | Approach |
|---|---|
| **Tiles** | CDN; origin protected by a second cache layer |
| **Routing** | Stateless copies; any replica can answer. Partitioned by continent, not by city, to avoid calls between servers during a search |
| **Traffic** | Partitioned by segment; a road's data is processed near that road |
| **Search** | Index split by area; hot cities get more replicas |
| **Reservations** | Home region of the station; one writer |

**Multi-region is easier here than for a shop**, because almost everything is a read-only copy. Any region can answer, and if one fails, traffic moves. Only edits and reservations need a home.

**Hot areas:** Mumbai has far more load than the Himalayas. Partition by *load*, not area: small cells in cities, large ones elsewhere.

---

## 20. Fault tolerance and graceful degradation

| Failure | What users notice | Response |
|---|---|---|
| Server unreachable while driving | Nothing at first | The phone continues with its route |
| Traffic pipeline stops | Slightly worse ETAs | Live speeds *fade* into typical ones as they age. **Never show old traffic as live** |
| Customisation is late | Older traffic in routes | Keep the last good metric; mark its age |
| ETA model fails | Slightly worse ETAs | Typical speeds |
| Routing server fails | None | Another replica |
| CDN provider fails | Slower tiles | Second CDN; tiles on the phone |
| Search down | No new searches | Recent and saved places work locally |
| Bad map release | Wrong roads | Staged rollout, automatic rollback |
| Reservation service down | Cannot reserve | Refuse; existing reservations stay valid. **Never guess** |
| Region lost | Brief slowdown | Traffic moves to the next region |
| GPS jammed or faked in an area | Positions jump | Detect impossible movements, widen uncertainty, warn |

**What to switch off first:** photos and extras, then alternatives, then prediction, then live traffic, then new searches. **Closures and active navigation go last, because wrong directions can hurt people.**

**Avoid a stampede on recovery:** phones retry with random delays, and saved positions from the outage are *not* all uploaded. Old positions are useless for live traffic.

---

## 21. Cross-cutting concerns

### 21.1 Privacy: the most important one here

A few days of positions reveal home, workplace, religion and health. Removing the name is **not** enough, because the route from home to work identifies a person.

| Measure | Detail |
|---|---|
| **Collect less** | Traffic needs speeds on roads, not identities |
| **Temporary IDs** | A random ID per trip, rotated, never joined with the account in the traffic plane |
| **Cut the ends** | Drop the first and last few hundred metres |
| **Minimum group size** | Publish a speed only with several vehicles, otherwise use typical data |
| **Short retention** | Raw points deleted in hours; only aggregates remain |
| **History belongs to the user** | Opt-in, preferably on the device, with automatic deletion |
| **Access control** | No employee can look up a person's movements; every access is logged |
| **Sensitive places** | Do not infer visits to clinics or places of worship |

Follow the GDPR and India's DPDP Act: consent, purpose, erasure. India also has specific rules for geospatial data. Confirm the current details with a compliance team.

### 21.2 Security and manipulation

| Threat | Defence |
|---|---|
| **False traffic** | In 2020 an artist pulled 99 phones in a cart and made an empty street appear jammed **(reported)**. Require diverse devices, plausible vehicle movement and agreement with passing cars |
| **False closures** to empty a street | Trust scores, independent evidence, cross-check with vehicles |
| **Fake businesses** and changed phone numbers | Verification, delay for sensitive fields, anomaly detection |
| **API scraping** | Keys, quotas, pattern detection |
| **Dangerous destinations** | Validate against known hazards; review of sensitive areas |
| **Stalking through sharing** | Expiry, visible indicator, reminders |

Also: OAuth/OIDC, TLS everywhere, mTLS between services, encryption at rest, and rate limits by device and account.

### 21.3 Safety

Map errors can kill. A wrong turn onto a missing bridge is not an ordinary bug.

- Safety reports go to a fast queue with people on duty.
- Prefer larger, known roads at night or in floods when time is similar.
- No typing while driving; voice, large buttons, few interruptions.
- Never announce a manoeuvre too late to be safe. Better to miss the turn and reroute.

### 21.4 Observability

| Type | Metrics |
|---|---|
| **Quality** | ETA error by city, unexpected reroutes, "missing road" reports, share of positions that match no road |
| **Freshness** | Age of traffic per region, time from closure report to drivers |
| **Correctness** (must be 0) | Overlapping reservations, routes through confirmed closures |
| **Service** | Tile, search and route latency; CDN hit rate |
| **Feedback effects** | Share of drivers sent to the same road; flip-flopping routes |

**Ground truth:** compare predicted and actual arrival for completed trips. **Probe continuously** with a fixed set of reference routes; a sudden change signals a bad release before users complain. Do not log exact coordinates.

### 21.5 Deployment and compatibility

- Code, map data and ML models are **released separately**, each with its own gradual rollout and rollback.
- Phones may be a year old. Tile and route formats only gain optional fields.
- Compare a new routing engine on copied traffic (shadow mode) before it answers anyone.
- Do not switch a running trip to a new map version.

### 21.6 Time

Use event time from the phone, corrected by server offset, for traffic windows. Discard points from the future or older than a few minutes. Route calculation uses the **local time at each road**: a trip may cross time zones, and restrictions such as "no trucks 8-20" are local.

### 21.7 Battery, data and accessibility

- GPS, screen and network drain the battery. Use slower sampling on motorways and batch uploads.
- Data saver mode, small tiles, early loading on Wi-Fi.
- Screen reader support, voice in regional languages, colours that work with colour blindness (traffic is red and green!), wheelchair-accessible routes.

### 21.8 Cost

Tile traffic and routing memory dominate. Improve CDN hit rate, simplify geometry at low zoom, and keep rare vehicle profiles on fewer servers. Track **cost per navigation hour**.

---

## 22. Edge case catalogue

| # | Case | Handling |
|---|---|---|
| 1 | Search near a cell border | Include neighbouring cells |
| 2 | Longitude ±180° | Split the area; wrap around |
| 3 | Poles | Web Mercator stops near 85°; use another projection |
| 4 | Start point far from any road | Walk to the nearest reachable road; show the gap |
| 5 | Destination on an island | Ferry with timetable, or "no route" |
| 6 | Start on a one-way or divided road | Use heading to choose the direction |
| 7 | No route possible | Say so clearly; offer the nearest reachable point |
| 8 | U-turn suggested on a motorway | Turn rules forbid it |
| 9 | Driver ignores the route repeatedly | Learn from it; stop insisting |
| 10 | Driver stops for fuel | Not off route; pause gently |
| 11 | Road reverses direction in rush hour | Direction depends on time |
| 12 | Trip crosses midnight or a time zone | Local time for every segment |
| 13 | Ferry or train carrying the car | Unusual speed, do not count as traffic |
| 14 | Bus lane or motorbikes passing a jam | Separate by vehicle type |
| 15 | Large car park appears as a jam | Match to the car park, not to the road |
| 16 | Brand new road | Repeated unmatched drives raise a candidate |
| 17 | Two crashes, opposite carriageways | Two incidents |
| 18 | Business moved | New position, old one marked as moved |
| 19 | Same name, different town | Distance and context decide; show both |
| 20 | Charger reserved but occupied | Physical state wins, rebook |
| 21 | Reservation and late ETA | Move, grace period, release |
| 22 | Retry after a reservation timeout | Same idempotency key, same reservation |
| 23 | Phone clock wrong | Corrected with server time |
| 24 | App restarted during a trip | Restore the trip from local storage |
| 25 | Map release during a trip | The trip keeps its version |
| 26 | Entire area without data | Typical speeds, low confidence, no green colour |

---

## 23. Testing

| Test | What it proves |
|---|---|
| **Route equality** | The overlay gives the same cost as plain Dijkstra on millions of random pairs |
| **After a traffic change** | Recomputing one cell gives the same result as recomputing all |
| **Replay of real trips** | ETA error before each model release |
| **Reference routes** | A new map release does not break known journeys |
| **GPS noise** | Matching works in tunnels, cities and under flyovers |
| **Herding simulation** | 20,000 simulated drivers do not oscillate |
| **Reservation race** | 1,000 requests for one plug and time give exactly one success |
| **Chaos** | Stop the traffic pipeline during rush hour |
| **Flight mode** | Navigation completes a trip with no network |

---

## 24. Trade-offs summary

| Decision | Chosen | Rejected | Cost we accept |
|---|---|---|---|
| Tiles | Vector | Raster | More work on the phone |
| Map updates | Immutable releases | Change in place | Ordinary edits take hours |
| Routing | Partition overlay | Contraction hierarchies | Slower queries, still milliseconds |
| Navigation | Phone in charge | Server in charge | More complex app |
| Position upload | Batches of 15 s | Every second | Traffic slightly later |
| Truth | Computed from claims | Last edit wins | More storage and logic |
| Route choice | Shared among similar routes | Same best route for all | Some get a slightly slower one |
| Multi-region | Read copies everywhere | One global system | Memory for several copies |
| Reservations | Strong, one writer | Eventual | Unavailable during a partition |
| Privacy | Aggregate early | Keep raw traces | Less data for analysis |

---

## 25. Interview questions and answers

### 25.1 Using 45 minutes well

| Minutes | Focus |
|---|---|
| 0-5 | Narrow the scope. *"Maps is several products. Shall I focus on routing, traffic and navigation?"* |
| 5-9 | Estimates: tiles are bandwidth, the graph fits in memory |
| 9-16 | Three planes: serving, traffic, map |
| 16-27 | Routing with changing traffic |
| 27-36 | Position pipeline, ETA, phone navigation |
| 36-42 | Rush, conflicts, failures, privacy |
| 42-45 | Trade-offs |

### 25.2 Tiles and spatial data

**Q1. How do you serve a world map quickly?**
Cut it into tiles, precompute them, and serve them from a CDN with permanent caching. Each release or changed tile has a new URL, so nothing is ever purged. The phone draws vector tiles, so I need only about 15 zoom levels.

**Q2. Why vector tiles instead of images?**
They are small, stay sharp when enlarged, and allow rotation, night mode and other languages without new downloads. The cost is drawing work on the phone.

**Q3. How do you find places within 2 km?**
Compute the cells that cover the circle, read them from an index sorted by cell ID, then filter by exact distance. I must include cells that only partly overlap. In dense areas I use smaller cells.

**Q4. Geohash, quadtree, S2 or H3?**
Geohash is the simplest. A quadtree adapts to density. S2 has good properties on a sphere and suits range queries. H3's hexagons suit neighbour and density analysis. For an interview any is fine if I handle borders between cells.

### 25.3 Routing

**Q5. Why not run Dijkstra for each request?**
A long route would visit a large part of hundreds of millions of junctions, taking seconds. At 35,000 requests per second that is impossible. Precomputed shortcuts reduce the search to a tiny fraction.

**Q6. Which algorithm, and why?**
A partition-based overlay, as in Customizable Route Planning. Contraction hierarchies have faster queries, but their shortcuts depend on the costs, and traffic changes those every minute. With the overlay, only affected cells are recomputed, which takes about a second.

**Q7. How do you include traffic in the route?**
Costs are separate from the network. A stream job produces speeds per segment, changed cells are recomputed, and routing servers swap in the new cost table at once. For long trips, distant roads use the *predicted* speed at arrival time.

**Q8. How do you handle turn restrictions?**
Costs belong to pairs of segments, not to junctions. A banned turn has infinite cost. This makes the graph larger, but ignoring it produces illegal directions.

**Q9. Why not split routing servers by city?**
A search would jump between servers, and each network call costs more than the whole computation. Since a continent fits in memory, I replicate rather than split.

**Q10. What makes a good alternative route?**
It should be nearly as fast, share limited distance with the first, and have no pointless detours. Showing three versions that differ by one street is useless.

### 25.4 Traffic, ETA and navigation

**Q11. Walk me through GPS point to red road.**
The phone samples every second and sends a batch every 15 seconds with a temporary ID. The server removes duplicates and matches points to roads. Speeds are grouped per segment per minute using the median, then blended with typical speed by confidence. The result updates the colours and the routing costs.

**Q12. GPS is noisy. How do you know which road I am on?**
I look at the sequence, not one point. A hidden Markov model scores nearby roads by distance, and transitions by whether they are drivable in that time. Viterbi finds the best path. Heading, speed and sensors help with parallel roads.

**Q13. A road has no data. Is it empty or blocked?**
Unknown. I compare with the number of vehicles expected at that hour. At 3 a.m. silence is normal. On a main road at 6 p.m. it is a strong sign of closure. The colour should not be green without evidence.

**Q14. How do you compute ETA?**
Sum the predicted time per segment at the moment the driver reaches it, plus turns. A model combines live and typical data, weather and events. I measure it on finished trips, by city, and fall back to typical speeds if the model fails.

**Q15. Where does rerouting happen?**
Leaving the route is detected on the phone, which must react without a network. The phone may also calculate the first new route. Better routes due to traffic come from the server, which only re-evaluates trips that use the changed roads.

**Q16. How does navigation work in a tunnel?**
The route, map and instructions are already on the phone. Position is estimated from the last speed, sensors and road shape, then corrected when the signal returns.

### 25.5 Tatkal moment

**Q17. 20,000 cars leave a stadium at once. What do you do?**
The digital side is caching and shared computation. The physical side is harder: roads have fixed capacity. I count the cars that we have already sent, predict times with them included, and spread drivers across routes of similar duration. Measured speeds correct this every minute.

**Q18. What happens if everyone gets the fastest route?**
It stops being the fastest. Then everyone is moved to the next one, which jams too. This oscillation is like a retry storm. The remedies are forecasting our own effect, weighted choice, and rerouting only for a real saving.

**Q19. Is it fair to give someone a slower route?**
Only among routes that are practically equal, and I would show the times honestly. If the difference is meaningful, the driver should see the faster one. It is a product and ethics decision as well as a technical one.

**Q20. How do you prepare for a known event?**
As for Tatkal: warm caches, add replicas for the area, load planned closures, use past events to predict demand, and reduce upload frequency because there will be more data than needed.

### 25.6 Conflicts and dual booking

**Q21. The city says a road is open, users say it is closed. Whom do you trust?**
Neither blindly. Each is a claim with trust and age. I add vehicle evidence, which is hardest to fake. With medium confidence, I warn drivers, add a time penalty and ask those nearby. Closures expire unless confirmed again.

**Q22. Your closure removes all traffic, so nothing shows that the road reopened. How do you solve it?**
That is a feedback loop. Closures have an expiry, and I watch vehicles that ignore our advice. After some time I ask nearby drivers or lower the penalty gradually.

**Q23. Two drivers reserve the same charger. How do you prevent it?**
With a database exclusion constraint: for one plug, active reservations may not overlap in time. The second request fails and gets alternatives. If another company runs the station, its system decides, and I confirm only after its answer.

**Q24. A driver with a reservation is late. What happens?**
We know, because we have the ETA. The slot is moved if there is room; otherwise there is a grace period, then it is released. This is the difference from trains: the start time is a prediction.

**Q25. How do you avoid counting a car twice?**
Each batch has a unique ID, so retries are dropped. I count distinct vehicles per road and window, not points. Results are written by key, so repeated processing overwrites.

**Q26. How do you find duplicate places?**
Compare each place only with those in nearby cells, using name, address, phone and category. High scores merge automatically, unclear ones go to a person. Merges keep the original claims and can be undone, and old IDs redirect.

**Q27. Two users edit one place at the same time.**
Each edit names the version it was based on. Different fields merge. For the same field, source trust decides, and repeated disputes go to review.

### 25.7 Reliability

**Q28. The traffic pipeline fails during rush hour. What do users see?**
Live speeds fade into typical ones over some minutes, and the traffic layer shows its age or disappears. Routing continues. The worst choice would be to show 40-minute-old traffic as live.

**Q29. How do you release map data safely?**
Each release is immutable and built from one snapshot. Automatic checks compare it with the last one, for example roads lost and reference routes changed. It goes to 1% first, and rollback only moves a pointer.

**Q30. How do you design for multiple regions?**
Nearly everything is read-only, so each region holds copies and can replace another. Traffic is processed near the road. Only edits and reservations have a home region with one writer.

### 25.8 Cross-cutting and judgement

**Q31. How do you protect location privacy?**
Collect the minimum, use temporary IDs, cut the ends of trips, publish only for groups of vehicles, and delete raw points in hours. Names alone are not the problem, since the route from home to work identifies a person.

**Q32. Someone pulls a cart with 99 phones to fake a jam. How do you detect it?**
It happened in 2020. The phones move together at walking speed, have no typical vehicle behaviour, and other cars pass at normal speed. I weigh independent vehicles, not devices, and require agreement before changing a road.

**Q33. Which metrics matter most?**
ETA error on real trips, traffic age, and routes sent through confirmed closures, which must be zero. Latency and hit rate matter, but a fast wrong route is worse than a slow correct one.

**Q34. How would you build this for one city as a startup?**
OpenStreetMap data, an open-source routing engine, ready-made vector tiles on a CDN, and PostgreSQL with PostGIS for places. I would begin with typical speeds, and add live traffic only once enough vehicles exist to measure it.

**Q35. What is the weakest part of your design?**
Judging truth from uncertain evidence. Thresholds that work in Bengaluru may fail in a village with three cars a day. I would tune by area, keep people in the loop for safety cases, and measure both kinds of mistakes. Second is the forecast of our own influence, because we do not see all traffic.

### 25.9 Common mistakes

- Trying to design all of Google Maps in 45 minutes.
- Suggesting plain Dijkstra or A* without noticing the scale.
- Precomputing all pairs of routes.
- Forgetting that traffic breaks precomputed shortcuts.
- Sending each GPS point in its own request.
- Making navigation depend on the server.
- Ignoring neighbouring cells.
- Giving everyone the same fastest route.
- Forgetting privacy until the interviewer asks.

### 25.10 One-minute summary to close with

> "I separate data by how fast it changes. The map is an immutable release, served from a CDN and held in memory by routing servers. Traffic is a small layer on top, updated every minute from anonymous, batched positions. Routing uses a partition overlay, so new traffic only recomputes the affected cells. The phone navigates by itself, so tunnels and outages do not stop anyone. When thousands leave one place, I forecast the effect of our own advice and spread drivers over similar routes. Conflicting reports become weighted claims, and anything physical, such as a charger, is protected by a database constraint. Location is sensitive, so I aggregate early and delete quickly."

---

## 26. Sources

- Over 2 billion monthly users and over 100 million map updates a day: [Google, The Keyword](https://blog.google/products-and-platforms/products/maps/gemini-google-maps-navigation-updates/)
- Over 1 billion km driven daily: [Google, The Keyword, 2020](https://blog.google/products/maps/Google-maps-101-how-ai-helps-predict-traffic-and-determine-routes)
- ETA accuracy above 97% and graph neural networks: [DeepMind, 2020](https://deepmind.google/blog/traffic-prediction-with-advanced-graph-neural-networks/)
- Customizable Route Planning, its phases and update time: [Delling et al., extended abstract](https://ojs.aaai.org/index.php/SOCS/article/view/18272) and [Microsoft Research](https://www.microsoft.com/en-us/research/publication/customizable-route-planning/)
- 250 million places: [Google Japan blog](https://blog.google/intl/ja-jp/products/explore-get-answers/google)
- The cart with 99 phones: [Android Authority](https://androidauthority.com/google-maps-hack-1079604)

All other numbers, thresholds and technology choices are assumptions made for this design.
