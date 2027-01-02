# Object Storage (S3-like): System Design

**What this is.** A reference design for interview practice: a service where anyone can store a file under a name and read it back years later. It is **not** Amazon's real architecture. Facts marked **(reported)** come from the public sources at the end. Every other number is an assumption that you can change.

**The use case.** A video company stores camera originals, edited masters, thumbnails, logs and analytics tables in one store. Editors upload 200 GB files over poor networks. Two encoders sometimes write the same file name at once. A lawyer puts one file on hold while a clean-up rule is deleting old ones. A data centre loses power. Nobody may ever lose a byte.

## Contents

1. [The problem in one page](#1-the-problem-in-one-page)
2. [Requirements](#2-requirements)
3. [Numbers](#3-numbers)
4. [The main idea: three maps](#4-the-main-idea-three-maps)
5. [Architecture](#5-architecture)
6. [API](#6-api)
7. [Data model](#7-data-model)
8. [Write path](#8-write-path)
9. [Read path](#9-read-path)
10. [Durability: copies and erasure coding](#10-durability-copies-and-erasure-coding)
11. [The index: names, listing and hot ranges](#11-the-index-names-listing-and-hot-ranges)
12. [Large files: multipart upload](#12-large-files-multipart-upload)
13. [Conflict resolution](#13-conflict-resolution)
14. [Delete, garbage and compaction](#14-delete-garbage-and-compaction)
15. [Placement, heat and repair](#15-placement-heat-and-repair)
16. [Versioning, locks and lifecycle](#16-versioning-locks-and-lifecycle)
17. [Replication between regions](#17-replication-between-regions)
18. [Events](#18-events)
19. [All the use cases](#19-all-the-use-cases)
20. [Failure matrix](#20-failure-matrix)
21. [Cross-cutting concerns](#21-cross-cutting-concerns)
22. [Edge cases](#22-edge-cases)
23. [Testing](#23-testing)
24. [Trade-offs](#24-trade-offs)
25. [What to build first](#25-what-to-build-first)
26. [Interview questions and answers](#26-interview-questions-and-answers)
27. [Sources](#27-sources)

---

## 1. The problem in one page

An object store has three operations that matter: **PUT** a name and some bytes, **GET** them back, **DELETE** them. There is no "change byte 500". You replace the whole object.

That limit is a gift. Bytes never change after they are written, so they can be copied, cached, split and moved without locks. All the difficult "who was first?" questions move to one small record: **which bytes does this name point to right now?**

| Hard part | Why | Answer in this design |
|---|---|---|
| Never lose data | Disks fail every day at this size | Pieces across three zones, constant checking and repair (10) |
| Two writers, one name | Both uploads are valid | One commit point per name, conditional writes (13) |
| Read the newest at once | Caches and copies may be old | Ask the one leader that owns the name (9) |
| Trillions of names, listed in order | Too big for one machine | Index split by key range (11) |
| Delete without harming readers or slow uploads | Clean-up races with everything | Leases, compare-and-set, a waiting period (14) |
| Disks are big but slow | One disk does ~120 random reads a second (reported) | Spread the heat (15) |

**Object, file or block?**

| | Block (a disk) | File (a shared drive) | Object |
|---|---|---|---|
| Unit | Fixed blocks | Files in folders | Whole object under a flat name |
| Change in place | Yes | Yes | No, replace it |
| Access | One or few machines | Many, with file locks | Anyone over HTTP |
| Use | Databases | Shared folders | Media, backups, logs, data lakes |

## 2. Requirements

**Functional**

- Create and delete buckets. PUT, GET, HEAD, DELETE, COPY objects.
- Read a byte range. List by prefix and with a delimiter, in key order.
- Multipart upload for large files, with resume.
- Conditional writes: "only if absent", "only if unchanged".
- Versioning, delete markers, object lock, legal hold.
- Lifecycle rules, storage classes, restore from cold.
- Replication to another region, events, pre-signed links.

**Non-functional**

| Quality | Target |
|---|---|
| Durability | 99.999999999% a year (11 nines) by design |
| Availability | 99.99% for standard storage |
| Consistency | After a successful write, every later GET and LIST in the region sees it |
| First byte, small object | p50 30 ms, p99 200 ms |
| Failure | One whole zone plus one more disk, with no data loss |
| Scale | No limit on objects per bucket |

**Not in scope:** changing bytes in place, transactions over many objects, file locks, search inside the content.

> **Durability and availability are different promises.** Durability: the bytes still exist. Availability: you can read them now. A power cut harms availability. A bug in the clean-up job harms durability, and no retry brings the data back.

**What 11 nines means.** With 10 trillion objects, one loss per 100 billion objects a year is still about 100 objects a year. "11 nines" does not mean "never", and the number covers only the failures in the model.

## 3. Numbers

Public scale of Amazon S3 **(reported)**: more than 500 trillion objects, more than 200 million requests a second, and hundreds of exabytes, in 39 regions. This design covers **one region**:

| Item | Assumption or result |
|---|---|
| Objects | 10 trillion, 500 KB on average |
| User data | 5 EB |
| GET | 1 million a second → 500 GB/s out |
| PUT | 100,000 a second → 50 GB/s in, 4.3 PB a day |
| Raw size with 9+6 coding (1.67x) | 8.3 EB |
| Raw size with three copies (3x) | 15 EB |
| Disks: 24 TB, filled to 80% | about 434,000 (three copies: about 781,000) |
| Random reads available at 120 per disk | about 52 million a second |
| Disks that fail per day at 1.3% a year | about 15 |
| Index: 10 trillion × 500 B | 5 PB, or 15 PB with three copies on SSD |
| Index shards of 50 GB | 100,000 |
| Volumes of 9 GB | about 556 million |
| Volume map: 556 million × 200 B | about 111 GB |

The 1.3% a year is the fleet failure rate that Backblaze published for Q3 2026 **(reported)**.

**What the numbers say**

1. The index is small next to the data (0.1%) but is the harder part. It needs ordering and consistency. The data does not.
2. Choosing erasure coding instead of three copies saves about 347,000 disks.
3. A disk fails roughly every 90 minutes. Repair is normal daily work and must need no human.
4. Total disk reads are enough on average. The problem is **uneven** load, so section 15 matters.

## 4. The main idea: three maps

To read `videos/movie.mp4`, the system follows three maps. Each changes at its own speed.

```mermaid
flowchart LR
    N["Name<br/>bucket + key + version"] -->|"1. Index<br/>changes on every PUT"| L["Location<br/>volume 812, offset, length"]
    L -->|"2. Volume map<br/>changes on repair"| P["15 pieces<br/>on 15 disks"]
    P -->|"3. Disk's own table<br/>changes on local clean-up"| B["Bytes"]
```

Why not store disk addresses in the index? When one disk dies, the pieces of about 19,000 volumes move. Those volumes hold hundreds of millions of objects. With three maps, repair updates one record per volume and **touches no index row**.

A **volume** is a 9 GB append-only container shared by many objects. Small objects are packed together in it. Large objects are cut into 16 MB chunks that go to many volumes.

## 5. Architecture

```mermaid
flowchart TB
    U["Client or SDK"] --> LB["DNS and load balancers<br/>in 3 zones"]
    LB --> FE["Front ends<br/>HTTP, signature, policy, limits"]
    FE --> AU["Identity and policy cache"]
    FE --> IX["Index shards<br/>ordered by key, one leader each"]
    FE --> VS["Volume service<br/>which disks hold which volume"]
    FE --> OV["Open volumes on SSD<br/>3 copies, 3 zones"]
    FE --> SV["Sealed volumes on hard disks<br/>9 data + 6 parity pieces"]
    OV -->|"seal and encode"| SV

    subgraph BG["Background workers"]
        RP["Repair"]
        SC["Scrub and audit"]
        CP["Compaction"]
        LC["Lifecycle"]
        RE["Region replication"]
        EV["Events"]
        BI["Metering"]
    end

    IX -->|"change log"| RE
    IX -->|"change log"| EV
    IX -->|"change log"| BI
    RP --> SV
    SC --> SV
    CP --> SV
    LC --> IX
    CPN["Control plane<br/>buckets, policies, keys"] -.->|"settings are pushed"| AU
```

| Part | Keeps state? | If it stops |
|---|---|---|
| Front ends | No | Others take over |
| Index shard | Yes, three copies with consensus | New leader in a few seconds |
| Volume service | Yes, sharded, and cached in front ends | Reads go on with the cached map |
| Storage nodes | Yes | Reads rebuild from other pieces |
| Background workers | Checkpoints only | Work waits; alarms on its age |
| Control plane | Yes | No new buckets; **existing data still works** |

The last row is an important rule. The data path must never need the control plane to answer a request.

## 6. API

```http
PUT /{bucket}/{key}
If-None-Match: *                 # create only
x-checksum-crc64: 7f3a9c0011223344
→ 200  ETag: "9b2c…"  x-version-id: 01J…

PUT /{bucket}/{key}
If-Match: "9b2c…"                # replace only what I read
→ 200 | 412 changed by someone | 404 no longer there | 409 conflict, retry

GET /{bucket}/{key}?versionId=01J…
Range: bytes=0-1048575
→ 206 Partial Content

GET /{bucket}?prefix=videos/&delimiter=/&max-keys=1000&token=…
→ keys, common prefixes, next token

POST   /{bucket}/{key}?uploads                    → uploadId
PUT    /{bucket}/{key}?uploadId=…&partNumber=7    → ETag of the part
POST   /{bucket}/{key}?uploadId=…   [list of part numbers and ETags]
DELETE /{bucket}/{key}?uploadId=…                 → abort
```

| Code | Meaning | Should the client retry? |
|---|---|---|
| 412 | Your condition is false | No. Read again, then decide |
| 409 | Another request interfered | Yes, after a new read if needed |
| 403 | Not allowed, or hidden | No |
| 503 Slow Down | Too fast for this key range | Yes, with growing random waits |
| 500 or timeout | **Unknown result** | Yes, but see [section 13](#13-conflict-resolution) |

A missing key gives 404 only to callers who may list the bucket. Others get 403, so the API does not reveal which names exist.

## 7. Data model

```mermaid
erDiagram
    BUCKET ||--o{ OBJECT_HEAD : contains
    OBJECT_HEAD ||--|{ OBJECT_VERSION : "has history"
    OBJECT_VERSION ||--o{ CHUNK : "is made of"
    BUCKET ||--o{ UPLOAD : "has open"
    UPLOAD ||--o{ UPLOAD_PART : collects
    CHUNK }o--|| VOLUME : "lies in"
    VOLUME ||--|{ PIECE : "is stored as"
    PIECE }o--|| DISK : "sits on"

    OBJECT_HEAD {
        bigint bucket_id PK
        string key PK
        bigint seq "newest"
        string etag
        bool is_marker
    }
    OBJECT_VERSION {
        bigint bucket_id PK
        string key PK
        bigint seq PK
        string version_id
        bigint size
        string checksum
        datetime retain_until
        bool legal_hold
    }
    CHUNK {
        bigint volume_id
        bigint offset
        int length
        string checksum
    }
    VOLUME {
        bigint volume_id PK
        string state "OPEN SEALED CODED RETIRED"
        int layout_version
    }
    PIECE {
        bigint volume_id PK
        int piece_no PK
        bigint disk_id
    }
```

The index is a custom ordered key-value store. The SQL below only shows its rules in a form you can run.

```sql
CREATE SEQUENCE commit_log;  -- stands for the shard's log position

CREATE TABLE object_head (
  bucket_id bigint NOT NULL,
  key       text COLLATE "C" NOT NULL,
  seq       bigint NOT NULL,
  etag      text,
  is_marker boolean NOT NULL DEFAULT false,
  PRIMARY KEY (bucket_id, key)
);

CREATE TABLE object_version (
  bucket_id    bigint NOT NULL,
  key          text COLLATE "C" NOT NULL,
  seq          bigint NOT NULL,
  etag         text,
  is_marker    boolean NOT NULL DEFAULT false,
  location     text,
  retain_until timestamptz,
  legal_hold   boolean NOT NULL DEFAULT false,
  PRIMARY KEY (bucket_id, key, seq)
);

CREATE TABLE upload (
  upload_id  text PRIMARY KEY,
  state      text NOT NULL DEFAULT 'OPEN'
             CHECK (state IN ('OPEN', 'COMPLETED', 'ABORTED')),
  expires_at timestamptz NOT NULL
);
```

`seq` is the position in the shard's commit log, given out by the leader. It is the real order of writes. Wall-clock time is stored only for people to read and for merging between regions.

**Why not a counter for each key?** After a full delete and a new PUT, such a counter starts again at 1. Event receivers that remember 42 would then ignore the new object. A log position only rises. When two shards merge, the new log starts above both.

## 8. Write path

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant F as Front end
    participant V as Open volume, 3 zones
    participant I as Index leader
    C->>F: PUT with checksum
    F->>F: Check signature, policy, quota
    par Same bytes to 3 zones
        F->>V: Append to copy A
        F->>V: Append to copy B
        F->>V: Append to copy C
    end
    V-->>F: Safe on SSD in all three
    F->>F: Received bytes match the checksum?
    F->>I: Commit name, location, condition
    I->>I: Check the condition, give next seq, majority stores it
    I-->>F: Committed
    F-->>C: 200 with ETag and version
    Note over V: Later: seal, encode, move to hard disks
```

**The order is the whole design: bytes first, name second.**

- Crash before the commit: some bytes have no name. That is waste, and the clean-up job removes it.
- The other order would give a name with no bytes. That is data loss as seen by a reader.

**What if one of three copies is slow or fails?** Do not wait for it. Seal the volume at the last length that all three confirmed, open a new volume on healthy disks and write there. So there is never a vote about which copy is right: an object is confirmed only when all three have it.

**When a whole zone is down:** put the three copies in the two zones that are left, on different racks. Writing goes on. Encoding later restores the three-zone spread.

**Life of a volume**

```mermaid
stateDiagram-v2
    [*] --> Open: three copies on SSD
    Open --> Sealed: full, 1 hour old, or a copy failed
    Sealed --> Coded: 15 pieces written and checked
    Coded --> Coded: lost piece rebuilt
    Coded --> Retired: compaction moved the live data
    Retired --> [*]: pieces deleted after 24 hours
```

The three copies are deleted only after the 15 pieces have been **read back and checked**.

## 9. Read path

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant F as Front end
    participant I as Index leader
    participant D as Disks
    C->>F: GET movie.mp4, bytes 0 to 1 MB
    F->>F: Signature, policy
    F->>I: Newest version of this name?
    I-->>F: Volume 812, offset, length, checksums
    F->>F: Volume map from cache
    F->>D: Read the one data piece that holds the range
    alt Answer in time
        D-->>F: Bytes
    else Slow or lost
        F->>D: Read 9 other pieces, same range
        D-->>F: Rebuild the bytes
    end
    F->>F: Verify checksum
    F-->>C: 206 with the bytes
```

**Strong consistency.** The newest version comes from the shard leader, which holds a time-limited lease. A new leader starts only after the old lease has ended, so two leaders never answer at once. The leader keeps hot rows in memory.

**Can we cache the index row in the front end?** Yes, if it is checked. The cache asks a tiny in-memory service, "is seq 41 still the newest for this key?" and uses its copy only if the answer is yes. If that service does not know, go to the leader. Public talks about S3 describe a replicated journal and a *witness* with a similar job **(reported)**.

**Bytes can be cached freely.** A location never gets new content, so a cached chunk can be old in use but never wrong.

**Stale volume map.** If a disk answers "I do not have this piece", refresh the map and try again. An old map costs one extra trip. It cannot return wrong data, because every chunk has a checksum and a header with its own identity.

**Overwrite during a long download.** The reader started with version 41 and its locations. Version 42 arrives. The reader finishes with 41, complete and unmixed. For ranged parallel downloads, send `If-Match` with the ETag on each range. Otherwise part 1 may come from version 41 and part 2 from version 42.

## 10. Durability: copies and erasure coding

**Idea of erasure coding.** Cut the data into 9 pieces and calculate 6 extra pieces. **Any 9 of the 15** give the data back.

```mermaid
flowchart TB
    V["Sealed volume, 9 GB"] --> E["Encode: 9 data + 6 parity"]
    E --> Z1
    E --> Z2
    E --> Z3
    subgraph Z1["Zone A: 5 pieces, 5 racks"]
        A["D1 D2 D3 P1 P2"]
    end
    subgraph Z2["Zone B: 5 pieces, 5 racks"]
        B["D4 D5 D6 P3 P4"]
    end
    subgraph Z3["Zone C: 5 pieces, 5 racks"]
        C["D7 D8 D9 P5 P6"]
    end
```

Lose zone B: 10 pieces are left and 9 are needed. One more disk may fail and the data is still readable. This one sentence explains the choice of 9+6.

| Scheme | Raw size | Any lost pieces survived | Zone lost, then | Read to rebuild one piece |
|---|---|---|---|---|
| Three copies | 3.0x | 2 | 1 more | 1x |
| 6 + 3, three zones | 1.5x | 3 | **0 more** | 6x |
| **9 + 6, three zones** | **1.67x** | **6** | **1 more** | 9x |
| 12 + 4 in one zone | 1.33x | 4 | Data unavailable | 12x |

Local reconstruction codes, described by Microsoft for Azure, add small local groups so that the common repair of one lost piece reads fewer others **(reported)**. Mention them when the interviewer asks about repair traffic.

**The maths is small enough to show.** Each byte position is a curve through 9 points. The parity pieces are 6 more points on the same curve. Any 9 points fix the curve. Arithmetic is done on bytes (the field GF(256)), so nothing overflows.

```python
# Reed-Solomon by interpolation. Clear, not fast: real systems use SIMD libraries.
EXP, LOG = [0] * 512, [0] * 256
x = 1
for i in range(255):
    EXP[i] = EXP[i + 255] = x
    LOG[x] = i
    x <<= 1
    if x & 0x100:
        x ^= 0x11D

def mul(a, b):
    return 0 if a == 0 or b == 0 else EXP[LOG[a] + LOG[b]]

def div(a, b):
    return 0 if a == 0 else EXP[LOG[a] - LOG[b] + 255]

def rebuild(known, want):
    """known: {piece number: bytes}, exactly k of them. Returns piece `want`."""
    out = bytearray(len(next(iter(known.values()))))
    for i, piece in known.items():
        c = 1
        for j in known:
            if j != i:
                c = mul(c, div(want ^ j, i ^ j))
        for pos, byte in enumerate(piece):
            out[pos] ^= mul(c, byte)
    return bytes(out)

def encode(data_pieces, parity):
    known = dict(enumerate(data_pieces))
    k = len(data_pieces)
    return list(data_pieces) + [rebuild(known, k + p) for p in range(parity)]
```

**Is this enough for 11 nines?** A simple model: 2% of disks fail per year, each failure is repaired within 12 hours, failures are independent.

| Scheme | Chance that one group is lost in a year |
|---|---|
| Three copies | about 5 in 100 billion |
| 9 + 6 | about 4 in 10 million billion billion |

The second number is absurdly small, and that is the lesson. **Independent disk failures are not what loses data.** These are:

| Real danger | Protection |
|---|---|
| Bug in clean-up deletes live data | Waiting periods, two independent checks, slow start, limits on deletes per hour |
| Bad release corrupts new data | Checksum from client to disk, read-back after encoding, roll out zone by zone |
| Many disks of one model fail together | Mix models and batches inside each group |
| Silent bit rot | Scrub: read and check every piece about once a month |
| Pieces quietly placed on one rack | Placement auditor, separate from the placement code |
| Operator error or stolen keys | Two-person approval, versioning, object lock |
| The repair is too slow | Alarm on the number of groups with two or more lost pieces |

## 11. The index: names, listing and hot ranges

The index is one huge sorted list of `bucket, key, seq`, cut into 100,000 ranges. Each range is a shard with three copies in three zones and one leader.

**Why by range and not by hash?** Listing must return keys in order by prefix. With a hash, each LIST would ask all shards. With ranges it asks one or two. The price is hot ranges.

**Folders do not exist.** `videos/2027/a.mp4` is one flat name. `delimiter=/` makes the list look like folders. The trick is to **jump** over a group and not read its million keys:

```python
from bisect import bisect_left, bisect_right

def list_page(keys, prefix="", delimiter="", after="", limit=1000):
    """keys: sorted. Returns (items, next_after). Groups are returned as 'prefix/'."""
    items = []
    i = bisect_left(keys, prefix)
    if after:
        if delimiter and after.endswith(delimiter) and after > prefix:
            i = max(i, bisect_left(keys, after + "\U0010ffff"))  # skip the whole group
        else:
            i = max(i, bisect_right(keys, after))
    while i < len(keys) and keys[i].startswith(prefix):
        key = keys[i]
        cut = key.find(delimiter, len(prefix)) if delimiter else -1
        item = key if cut < 0 else key[:cut + len(delimiter)]
        if len(items) == limit:
            return items, items[-1]
        items.append(item)
        i = i + 1 if cut < 0 else bisect_left(keys, item + "\U0010ffff")
    return items, None
```

The token holds the last name and not a position such as "item 5,000", so inserts and deletes between pages do not shift the rest. Each page is correct at its own moment. A list over many pages is **not** one frozen picture.

**Hot ranges**

```mermaid
flowchart LR
    H["Shard logs/2027-01-01 to logs/2027-01-31<br/>20,000 writes a second"] -->|"load too high<br/>for 5 minutes"| S["Split at the middle<br/>of the LOAD, not of the keys"]
    S --> A["Shard: up to 01-02T09"]
    S --> B["Shard: from 01-02T09"]
    B -->|"all new keys<br/>still go here"| X["Time-ordered names<br/>defeat splitting"]
    X --> F["Fix the names:<br/>put a hash or customer ID first"]
```

- S3 documents at least 3,500 writes and 5,500 reads a second per partitioned prefix, growing as load continues **(reported)**.
- Splitting takes minutes. Until then the answer is 503 Slow Down, and clients wait and retry.
- Split by load. Merge cold neighbours later.
- **Increasing names** (dates, counters) send all writes to the last shard, however often it splits. Put something spread out first: `a7/customer-19/2027-01-02.log`.

**How a split stays safe.** The leader writes "range ends here now" in its own log, then the new shard starts at the next log entry. Requests with an old map get "not mine, refresh". No key is ever owned by two shards, because the change is one entry in one ordered log.

## 12. Large files: multipart upload

An editor uploads 200 GB over a hotel network. One broken connection must not restart everything.

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant F as Front end
    participant I as Index
    C->>F: Start upload
    F->>I: Save upload, state OPEN
    I-->>C: Upload ID
    par Parts in any order, in parallel
        C->>F: Part 1
        C->>F: Part 2
        C->>F: Part 3 fails, sent again
    end
    F->>I: Save part number, ETag, location
    C->>F: Complete, with list of parts and ETags
    F->>I: Every part present and equal?
    I->>I: OPEN to COMPLETED and new version, one commit
    I-->>C: 200, the object appears all at once
```

Limits at S3 **(reported)**: parts from 5 MiB to 5 GiB, at most 10,000 parts, objects up to 50 TB. So part size must grow with the file: a 50 TB file with 8 MB parts would need more than six million parts. Choose `max(8 MB, size / 10,000)`, rounded up.

| Situation | Result |
|---|---|
| Part 3 is sent twice | The last finished one counts. Complete names the ETag, so a mix-up is refused |
| Complete is sent twice | The same answer again, because the finished result is stored under the upload ID |
| Complete and abort at the same time | One compare-and-set on `state`; exactly one wins |
| Client disappears | Upload expires after 7 days; its parts become garbage. They cost money until then, so show them to the customer |
| Two uploads for one name | Both may complete. The later commit is the newest version |
| 50 TB object has 3 million chunks | The chunk list is itself stored as chunks. The index row only points to it |

```sql
-- Complete and abort race. Both use the same guard; the loser changes 0 rows.
UPDATE upload SET state = 'COMPLETED'
 WHERE upload_id = $1 AND state = 'OPEN' AND expires_at > now()
RETURNING upload_id;
```

## 13. Conflict resolution

**The rule:** the leader of a key's shard handles commits for that key one after another. So two writes are never "equal". One is first. The question is only what the second should do.

### 13.1 Which policy?

| Policy | Request | Use it for |
|---|---|---|
| Last commit wins | Plain PUT | One writer, or any version is fine |
| First wins | `If-None-Match: *` | Create once, job output, a simple lock |
| Only if unchanged | `If-Match: etag` | Read, change, write back |
| Keep all | Versioning on | Mistakes must be reversible |
| Never touch | Object lock | Legal records |

### 13.2 The lost update

```mermaid
sequenceDiagram
    autonumber
    participant A as Encoder A
    participant S as Store
    participant B as Encoder B
    A->>S: GET playlist.json
    S-->>A: ETag v1
    B->>S: GET playlist.json
    S-->>B: ETag v1
    A->>S: PUT with my clip, If-Match v1
    S-->>A: 200, ETag v2
    B->>S: PUT with my clip, If-Match v1
    S-->>B: 412, somebody changed it
    B->>S: GET again
    S-->>B: ETag v2, with the clip from A
    B->>S: PUT both clips, If-Match v2
    S-->>B: 200, ETag v3
```

Without `If-Match`, both get 200 and A's clip is gone. Strong consistency does **not** prevent this. It promises that you read the newest value, not that the value stays still while you think.

```sql
-- If-None-Match: *   create, or replace a delete marker. 0 rows = 412.
INSERT INTO object_head AS h (bucket_id, key, seq, etag, is_marker)
VALUES ($1, $2, nextval('commit_log'), $3, false)
ON CONFLICT (bucket_id, key) DO UPDATE
   SET seq = EXCLUDED.seq, etag = EXCLUDED.etag, is_marker = false
 WHERE h.is_marker
RETURNING seq;
```

```sql
-- If-Match: etag   0 rows = 412 (different ETag) or 404 (absent or deleted).
UPDATE object_head
   SET seq = nextval('commit_log'), etag = $4
 WHERE bucket_id = $1 AND key = $2 AND etag = $3 AND NOT is_marker
RETURNING seq;
```

### 13.3 The timeout that lies

A client sends `If-None-Match: *`. The commit succeeds, but the answer is lost. The client tries again and gets **412**. It believes that someone else won. In fact it won itself.

**Solution.** Send a random writer ID as object metadata. After a 412 that follows a timeout, do a HEAD. If the writer ID is yours, your first try succeeded.

With a plain PUT, a late retry is worse: it can overwrite a *newer* write by another client. If several clients write one name, use `If-Match`.

### 13.4 Conflict catalogue

| # | Conflict | Winner | Mechanism |
|---|---|---|---|
| 1 | Two plain PUTs | Later commit | One leader, `seq` |
| 2 | Two "create only" PUTs | First commit; the other gets 412 | Condition is checked inside the commit |
| 3 | Two `If-Match` with the same ETag | First; the other gets 412 | Compare-and-set |
| 4 | PUT starts first, finishes last | It is the newest: commit time counts, not start time | `seq` at commit |
| 5 | DELETE against conditional PUT | In commit order; the PUT may get 404, 409 or succeed | Same leader |
| 6 | DELETE of a name against a version just written (versioning on) | Marker on top, both versions kept | Delete adds, it does not remove |
| 7 | Complete against abort | First state change | Guard on `state` |
| 8 | Compaction moves bytes while the object is deleted | Delete | Compare-and-set on location |
| 9 | Clean-up against a slow upload | The upload, if it is inside its lease | Section 14 |
| 10 | Lifecycle deletes against a new legal hold | Hold, if it commits first | Checked inside the delete |
| 11 | Lifecycle "expire" against a fresh overwrite | New version | Rule names the exact `seq` |
| 12 | Repair by two workers | One | `layout_version` in the volume map |
| 13 | Old shard leader wakes up | New leader | Lease and term number |
| 14 | Same key written in two regions | Higher (time, region) | Section 17 |
| 15 | Policy "allow" against "deny" | Deny | Fixed evaluation order |
| 16 | Two accounts create the same bucket name | First | Global name registry with one leader per name |

### 13.5 Changing many objects together

There is no transaction over several objects. Use one **pointer**:

1. Write all new files under new, unique names.
2. Write a manifest that lists them.
3. Replace `current.json` with `If-Match`.

Readers start at `current.json`, so they see all of the old set or all of the new set. Table formats for data lakes work on this idea.

### 13.6 Using an object as a lock

`If-None-Match: *` on `locks/job-7` gives a lock. Be careful: if the holder pauses for a minute and its lock is taken over, two holders exist. Put a growing number (a fencing token) in the lock, and let the protected system refuse smaller numbers. If it cannot do that, the lock only saves work and does not give safety.

## 14. Delete, garbage and compaction

DELETE changes only the index, so it is fast. The bytes remain in a shared volume with other objects. They are removed later by **compaction**: when more than 30% of a volume is dead, copy the live parts to a new volume and retire the old one.

```mermaid
sequenceDiagram
    autonumber
    participant K as Compaction
    participant I as Index
    participant U as User
    K->>K: Copy object X from volume 812 to 977
    U->>I: DELETE X
    I-->>U: Done
    K->>I: Move X to 977, only if it still points to 812
    I-->>K: 0 rows, X is gone
    K->>K: Forget the copy, it is garbage in 977
    Note over K: Volume 812 is deleted 24 hours later, for slow readers
```

```sql
-- The bytes moved. Change the address only if nobody changed the row.
UPDATE object_version
   SET location = $5
 WHERE bucket_id = $1 AND key = $2 AND seq = $3 AND location = $4
RETURNING seq;
```

**The most dangerous race in the system.** An upload has stored its bytes but not yet its name. To the clean-up job, these bytes look like garbage.

- Wrong: "no index row, so delete".
- Right: a **lease**. An upload must commit within 1 hour of its first byte, and **the index refuses a later commit**. Clean-up touches only unnamed bytes that are older than 24 hours.

The refusal is the part that people forget. A waiting period alone only makes the race rare. With the refusal it cannot happen, as long as the clocks differ by less than 23 hours. Parts of multipart uploads are named in the upload table, so they are not "unnamed".

**Second net.** Retired volumes are kept for 24 hours before the disks free the space. A separate program, written by another team, compares a sample of index rows with the bytes every hour. If one is missing, **all deletion stops automatically**.

**"Delete my personal data" requests.** Dead bytes may stay for days. Two answers: a deadline for compaction (for example 30 days), and a key per object. Destroy the key and the bytes are unreadable at once, also in backups.

## 15. Placement, heat and repair

**Heat** is the number of requests on a disk at one moment. Disks keep growing but still do about 120 random reads a second **(reported)**. A 24 TB disk therefore has about 6 reads a second for each terabyte stored.

| Technique | Effect |
|---|---|
| Spread each volume over 15 disks chosen from thousands | A busy customer touches many disks |
| Mix old (cold) and new (hot) data on each disk | Young data is read more; no disk is "all new" |
| For each piece pick 2 random disks and use the emptier one | Much more even than one random choice |
| Cache hot chunks in memory and on SSD | One famous object does not reach the disks |
| Rebuild from 9 others when a disk is busy | A slow disk does not make a slow read |

The "two choices" effect, measured with a small simulation (1,000 disks, 100 pieces per disk on average): with one random choice the fullest disk holds about 134 pieces, and with two choices about 102. Why not always the emptiest of all? Then every writer chooses the same new disk at the same time and overloads it.

**Repair**

```mermaid
flowchart LR
    D["Disk silent<br/>for 15 minutes"] --> Q["Its volumes enter<br/>the repair queue"]
    Q --> P{"How many pieces<br/>are missing?"}
    P -->|"3 or more"| H["First, with most bandwidth"]
    P -->|"2"| M["Next"]
    P -->|"1"| L["Normal speed"]
    H --> R["Read 9 pieces, rebuild,<br/>write to a healthy disk"]
    M --> R
    L --> R
    R --> V["Volume map:<br/>new disk, layout + 1"]
```

- **Work of repair.** One 24 TB disk holds 19.2 TB. Rebuilding reads 9 times that, 173 TB. At 15 disks a day this is about 2.7 PB a day, or 31 GB/s, all day long.
- **Many to many.** The other pieces lie on thousands of disks, and the new ones go to thousands of disks. So repair takes hours, where copying to one spare disk would take more than a day.
- **Do not overreact.** A whole zone goes silent: 145,000 disks. Rebuilding them would overload everything and is useless if power returns in an hour. Rule: when more than 2% of disks go silent together, stop automatic repair of single losses, repair only volumes that are close to danger, and call a human.
- **A disk comes back.** Its pieces may be outdated. Compare the layout version and delete those that were replaced.

## 16. Versioning, locks and lifecycle

**Versioning**

| Action | Without versioning | With versioning |
|---|---|---|
| PUT on an existing name | Old bytes become garbage | New version on top |
| DELETE the name | Gone | A **delete marker** on top; GET gives 404, old versions remain |
| DELETE the marker | – | The object is back |
| DELETE with a version ID | – | That version is really gone |

**Object lock.** A version cannot be deleted before a date, or while a legal hold exists. In strict mode, not even the account owner can shorten it. The check lives **inside** the delete in the index, not in the front end, so that no internal job can go around it.

```sql
-- Lifecycle and users go through the same guarded delete.
DELETE FROM object_version
 WHERE bucket_id = $1 AND key = $2 AND seq = $3
   AND NOT legal_hold
   AND (retain_until IS NULL OR retain_until <= now())
RETURNING location;
```

**Storage classes**

```mermaid
stateDiagram-v2
    [*] --> Standard
    Standard --> Infrequent: 30 days
    Infrequent --> Cold: 90 days
    Cold --> Restoring: restore request
    Restoring --> TemporaryCopy: minutes to hours
    TemporaryCopy --> Cold: copy expires
    Standard --> Expired: rule
    Cold --> Expired: rule
    Expired --> [*]
```

Cheaper classes cost more to read and have a minimum storage time. **Trap:** a request fee per object is charged for each move. Moving a billion 10 KB objects can cost more than it saves. Give a minimum size for rules, or pack small objects first.

**Lifecycle at scale.** Do not scan 10 trillion rows daily from outside. Each shard checks its own rows when it rewrites its files. Objects past their date may live a little longer, but they are not billed.

## 17. Replication between regions

Copying between regions is asynchronous. A PUT in Mumbai does not wait for Frankfurt, which is more than 100 ms away.

```mermaid
flowchart LR
    subgraph M["Mumbai"]
        PM["PUT"] --> IM["Index shard"] --> LM["Change log"]
    end
    subgraph F["Frankfurt"]
        RF["Replicator"] --> IF["Index shard"]
        IF --> LF["Change log"]
    end
    LM -->|"name, version, time, origin"| RF
    LF -->|"skip entries whose<br/>origin is Mumbai"| RM["Replicator"]
    RM --> IM
```

- **Lag.** Target: 99.9% within 15 minutes. Show the age of the oldest waiting item, not the average.
- **Loops.** Every version keeps its region of origin and its original ID. A copy is never copied back.
- **Order.** Each version carries its own stamp, so arrival order does not matter.
- **Deletes.** Markers are copied if the customer chooses so. Permanent deletes of a version are **not** copied by default, so an attacker in one region cannot empty both.

**Same key written in both regions.** There is no common leader, so a fixed rule is needed: the higher stamp wins, and the region name decides ties. Both versions are kept in the history.

```python
def merge(history, incoming):
    """history: {(time, region, version_id): value}. Order and repeats do not matter."""
    merged = dict(history)
    merged.update(incoming)
    return merged

def newest(history):
    return history[max(history)] if history else None
```

Use a hybrid clock (wall time, pushed forward if a later stamp has been seen). Then a new write in one region always beats the version that it replaced, even if the local clock is behind.

**What this cannot do.** "Create only" works inside one region. Two regions can both accept `If-None-Match: *`. If a name must be unique in the world, send all its conditional writes to one home region.

**Failover.** Switching to the other region loses what was still on the way. Say the number: "up to 15 minutes of writes". Afterwards the returning region sends its late entries, and the merge rule puts them in the history.

## 18. Events

"When a file arrives, make a thumbnail." Events come from the same change log as the commit, so no committed write is without an event.

Delivery is **at least once and possibly out of order**, as it is for S3 **(reported)**. Each event carries the `seq` of its key. The receiver keeps the highest one seen:

```sql
CREATE TABLE seen (bucket_id bigint, key text, seq bigint, PRIMARY KEY (bucket_id, key));
```

```sql
-- 1 row = new event, do the work. 0 rows = old or repeated, ignore.
INSERT INTO seen AS s (bucket_id, key, seq) VALUES ($1, $2, $3)
ON CONFLICT (bucket_id, key) DO UPDATE SET seq = EXCLUDED.seq
 WHERE EXCLUDED.seq > s.seq
RETURNING seq;
```

Do the work and this update in one transaction, or make the work repeatable. Use a name that depends on the input, for example `thumbs/{key}/{seq}.jpg`.

**Endless loop.** A function writes its result into the bucket that triggers it. Use another bucket or a prefix filter, and let the platform stop chains that are too long.

## 19. All the use cases

| Use case | Special need | How it works here |
|---|---|---|
| Browser uploads a photo | No secret in the browser | Pre-signed link for one name, size limit, 10 minutes |
| Video streaming | Many range reads, one hot object | CDN in front, 16 MB chunks, range reads |
| Backup | Attacker must not delete | Versioning, lock, other account and region |
| Data lake | Thousands of parallel readers, atomic tables | Spread prefixes, manifest pointer |
| Logs | Many small objects | Collect to 64 MB files before writing |
| AI training | Very high throughput | Large files, parallel ranges, cache near the machines |
| Static website | Public read | Public through the CDN only, bucket private |
| Legal archive | Cannot be changed | Strict object lock, cold class |
| Share with a partner | Limited access | Role with conditions, not shared keys |
| Move from a local data centre | Petabytes | Parallel multipart with checksums, or ship disks |
| Database snapshots | Consistent set | Unique names, then the manifest |
| Delete a customer | Everything, provably | Key per customer, destroy it, then lifecycle |

## 20. Failure matrix

| Failure | What users see | What the system does |
|---|---|---|
| One disk | Nothing | Reads rebuild; repair starts after 15 minutes |
| One server | Nothing | Same |
| Rack | Nothing | At most one piece per volume is lost |
| Whole zone | Some retries, slower reads | Front ends, leaders and new volumes move; zone repair is held |
| Zone and one more disk | Slower reads | Exactly 9 pieces left: highest repair priority |
| Index leader | Errors for that range for a few seconds | New leader after the lease ends |
| Index loses 2 of 3 copies | That range refuses writes and strong reads | Restore from log and snapshot; never guess |
| Volume service | Nothing for known volumes | Front ends use their cached map |
| Encoding stops | Nothing | SSD fills: alarm at 60%, slow down intake at 85% |
| Bad checksum on read | Nothing | Use other pieces, mark the piece for repair |
| Key service down | Encrypted objects fail after the key cache ends | Short cache of data keys; say this dependency openly |
| Control plane down | No new buckets or policy changes | Data path works with the last settings |
| Bad release | Errors in one zone | Automatic rollback; zones are released one at a time |
| Retry storm | 503 for some | Retry budgets in SDKs, shed load early, serve cheap requests first |
| Region lost | Other region serves copies | Customer switches; late writes may be missing |
| Clock far wrong on one server | Nothing | Order uses `seq`; that server is removed |

**When the index has no majority, refuse.** An old answer would break the consistency promise, and applications have been built on that promise.

## 21. Cross-cutting concerns

### 21.1 Security

- **Private by default.** Public access needs two separate switches, and it is shown in red.
- **Signed requests.** The secret is never sent. The signature covers method, name, headers, time and body hash, and it expires after 15 minutes.
- **Policy order.** Explicit deny, then explicit allow, otherwise deny. The caller's policy and the bucket's policy are both checked.
- **Pre-signed links** are bearer tokens: anyone who has the link can use it. Keep them short-lived, for one name, with a size limit, and never in logs.
- **Confused deputy.** When a service acts for a customer, it passes on the customer's account, and the policy checks it.
- **Bucket names reused.** A deleted bucket's name could be taken by an attacker while old programs still write to it. Reserve names for the old owner, and let clients send the expected account ID.
- **Uploaded files are hostile.** Serve user content from a separate domain with `nosniff` and `Content-Disposition: attachment`. Otherwise an HTML file runs in your site's name.

### 21.2 Encryption

Each object gets its own data key. The data key is encrypted with the customer's key and stored beside the object. Changing the customer's key re-encrypts only the small data keys, not exabytes.

If a customer destroys the key, the data is gone for ever, and support cannot help. Use a waiting period of 7 to 30 days.

### 21.3 Integrity

```mermaid
flowchart LR
    A["Client SDK<br/>calculates CRC"] --> B["Front end<br/>checks"] --> C["Each storage node<br/>checks"] --> D["Encoder<br/>reads back and checks"] --> E["Scrub<br/>monthly"] --> F["Every read<br/>checks"]
```

The checksum is calculated **before** the first network hop and travels with the data. TCP's own checksum is too weak for petabytes. ETag is an identity for a version, and it is not always the MD5 of the content, for example after multipart upload.

### 21.4 Many customers on one system

Limits per account, bucket and key range. Fair queues in front ends and on disks. A bulk job must not slow down a customer with three requests a second. Each account uses a small, mixed set of front ends, so one harmful customer meets few others (shuffle sharding).

### 21.5 Observability

| Signal | Alarm |
|---|---|
| Volumes with 2 or more lost pieces | Above normal for 30 minutes |
| Volumes with 5 or more lost pieces | **Any** |
| Audit: index row without bytes | **Any: stop all deletion, call people** |
| Age of oldest unsealed volume | More than 2 hours |
| GET first byte p99, per zone and size class | Above 200 ms for small objects |
| 503 per key range | Above 1% for 10 minutes |
| Replication: age of the oldest item | More than 15 minutes |
| Canary: write, read, list, delete every second per zone | One failure in three |

Averages hide one angry customer. Measure availability **per customer**.

### 21.6 Cost

Large parts are capacity, traffic out and requests. Ways to save: lifecycle rules, erasure coding, packing small objects, compression on the client side, removing abandoned multipart uploads and old versions. Metering comes from the change log and carries an event ID, so a repeated message is not billed twice.

### 21.7 Privacy and law

Data stays in the region that the customer chose, and this includes names, logs and support tools. Object names often hold personal data, such as `invoice-priya-sharma.pdf`, so treat names as sensitive. When a legal hold and an erasure request meet, the hold normally wins, and lawyers decide.

### 21.8 Releases and operations

One server, one rack, one zone, one region, with waiting time between. New storage formats: first release code that can *read* both, then code that writes the new one. Without this, a rollback cannot read its own data. Durability changes need a written review: "what could this lose?"

### 21.9 Capacity

Disks take months to buy. Forecast from growth, and keep enough free space for one lost zone's worth of writes. Above 85% full, placement has little choice and heat becomes uneven.

## 22. Edge cases

| # | Case | Behaviour |
|---|---|---|
| 1 | Object with 0 bytes | Index row only, valid |
| 2 | Name ends with `/` | A normal object; tools show it as a folder |
| 3 | `a//b`, `.`, `..` in names | Kept exactly as sent; clients that map to files must be careful |
| 4 | Two names look equal in Unicode | Different bytes, so different objects |
| 5 | Rename | No such operation: copy, then delete. Not atomic |
| 6 | Rename a "folder" with a million keys | A million copies. Use a pointer instead |
| 7 | Upload cut off half-way | Length or checksum differs, no commit, nothing visible |
| 8 | Client sends a wrong checksum | 400, nothing stored |
| 9 | Overwrite during download | Old version is finished, unmixed |
| 10 | Delete during download | Download finishes within the 24-hour grace |
| 11 | Ranges from two versions | `If-Match` on every range gives 412 |
| 12 | Range behind the end | 416 |
| 13 | DELETE on a missing name | 204, so retries are safe. With versioning, it adds a marker |
| 14 | 100,000 versions of one key | Listing slows; limit versions by rule |
| 15 | Copy onto itself | Allowed only if metadata, class or key changes |
| 16 | LIST while keys are added | New keys behind the token may be missed |
| 17 | Delete bucket during an upload | Bucket must be empty and has a "closing" state; commits are refused |
| 18 | New bucket, old "not found" cached | Front ends ask again on "unknown bucket" |
| 19 | Policy is changed, old one cached | Takes effect within about a minute; say so in the documents |
| 20 | Link signed by a user who was then removed | Refused: the signer's rights are checked at use |
| 21 | Client clock is wrong by an hour | Signature error that includes the server time |
| 22 | Expiry and lock on the same version | Lock wins |
| 23 | Restore requested twice | Same restore, longer expiry |
| 24 | Customer key disabled | 403 for reads; works again when enabled |
| 25 | One object gets 1 million reads a second | Front-end cache and CDN |
| 26 | Millions of 1 KB objects | Packed in volumes, but request fees dominate: bundle them |
| 27 | Replication target bucket deleted | Queue stops with an alarm and is not dropped silently |
| 28 | Replication turned on for an old bucket | New writes only; old ones by a batch job |
| 29 | Two parity pieces on one rack after a repair | Auditor finds it and moves one |
| 30 | Leap second or clock jump | No effect on write order inside a region |
| 31 | Name fully deleted, then created again | `seq` still rises, so events and caches are not fooled |

## 23. Testing

- **Model checking** for the index commit, shard split and compaction. Amazon's engineers published how they use lightweight formal methods for a storage node **(reported)**.
- **Random histories:** many clients with mixed conditional writes, then check that one valid order explains all answers.
- **Crash at every step** of PUT, seal, encode, compact and repair. Afterwards every confirmed object must be readable.
- **Corruption:** flip bits in up to 6 pieces. Reads must still be right.
- **Zone loss every month,** in production, announced.
- **Delete safety:** a test account with known content, compared fully every day.
- **Old formats:** keep a volume from every past version and read it with each new release.

**Checked for this document:** the code here was run. Erasure coding rebuilt the data from every possible choice of 9 out of 15 pieces. Listing equalled a simple slow version in random tests. The SQL rules were run on PostgreSQL. The full system and its scale numbers were **not** tested.

## 24. Trade-offs

| Decision | Chosen | Instead of | Price |
|---|---|---|---|
| Immutable objects | Replace whole object | Change in place | Small changes rewrite everything |
| Bytes, then name | Garbage is possible | Name first | Needs a clean-up job |
| Strong reads in the region | Ask the leader | Any copy | Range pauses for seconds on failover |
| 9 + 6 coding | 1.67x | Three copies, 3x | Repair reads 9 times more |
| First SSD copies, then coding | Fast writes | Code directly | Data written twice |
| Shared volumes | Few, large disk writes | File per object | Compaction |
| Index by range | Fast lists | Hash | Hot ranges |
| Three maps | Cheap repair | Disk address in the index | One more lookup (cached) |
| Async regions | Fast writes | Wait for both | Last minutes may be lost |
| No transactions over objects | Simple, scalable | Distributed commits | Pointer pattern in the application |

## 25. What to build first

1. **Phase 1:** one region, three copies, index on an existing distributed database, PUT, GET, LIST, DELETE, checksums. Enough for a few petabytes.
2. **Phase 2:** multipart, conditional writes, versioning, scrub and the independent auditor.
3. **Phase 3:** volumes with erasure coding, compaction, own index with load-based splitting.
4. **Phase 4:** lifecycle and cold classes, lock, region replication, events.

If you need storage for a product and not a storage product, buy it. Running your own becomes interesting only at a very large size or under special legal rules.

---

## 26. Interview questions and answers

**A plan for 45 minutes**

| Minutes | What to do |
|---|---|
| 0–5 | Requirements; say durability and availability separately |
| 5–10 | Numbers: 5 EB, 1.67x, disks, failures per day |
| 10–20 | Three maps, architecture, PUT and GET |
| 20–30 | Erasure coding with zones; index by range |
| 30–40 | Conflicts: conditional writes, clean-up race |
| 40–45 | Failures, cost, what you would do next |

### Basics

**1. Why not use a file system or a database?**
A file system keeps folders and locks that are hard to spread over thousands of machines. A database is built for small rows that change. Here the bytes are large and never change, so I keep them in a simple store and put only the small name record in a consistent, database-like index.

**2. Why separate metadata from data?**
They need opposite things. Metadata is small, ordered and must be consistent, so it sits on SSD with consensus. Data is large, immutable and only has to survive, so it sits on cheap disks with erasure coding. Each grows separately.

**3. Explain durability and availability.**
Durability: the data still exists. Availability: I can get it now. In a zone outage availability may suffer for seconds while durability is untouched. I design them separately: pieces and repair for the first, redundant paths for the second.

**4. Does 11 nines mean no loss?**
No. With 10 trillion objects it still allows about 100 a year. It also covers only the modelled failures. Bugs and human errors are outside the model, so I add auditors, slow deletes and version history.

**5. What happens in a PUT, step by step?**
Check signature and policy, write the bytes to three zones, compare the checksum, then commit the name in the index with the condition. Only then answer 200. Encoding to 9+6 happens later.

**6. Why bytes before the name?**
A crash between the steps must leave something harmless. Bytes without a name are waste. A name without bytes is a broken object.

### Durability

**7. Why 9+6 and not 6+3?**
With three zones, 6+3 puts 3 pieces in each. If a zone is lost, exactly 6 remain, which is the minimum, so the next bad disk loses data. 9+6 leaves 10 with 9 needed. The size grows only from 1.5x to 1.67x.

**8. Why not erasure-code everything directly on write?**
Small objects would become 15 tiny writes, and the write would wait for the slowest of 15 disks. Three SSD copies are fast, and the coding later works on full 9 GB volumes. For large objects direct coding is a sensible option.

**9. Does a read of 500 KB touch 9 disks?**
Normally one. The first 9 pieces are the plain data, so I read only the piece that holds the range. Nine reads are needed only to rebuild a slow or lost piece.

**10. What is the cost of erasure coding?**
Repair. One lost piece needs 9 reads. At 15 failed disks a day that is about 31 GB/s all the time. Local reconstruction codes reduce it, for a little more space or a little less protection.

**11. Two disks fail in the same volume. What now?**
Nothing visible: 13 pieces remain. That volume moves up in the repair queue, because priority depends on how few pieces are left, not on waiting time.

**12. How do you find silent corruption?**
Checksums on every read, and a scrub that reads every piece about monthly. Without the scrub, cold data could lose pieces one after another, and we would notice on the day we need them.

**13. A zone goes dark. Do you start to rebuild it?**
No, not at once. That is a third of all data, and the traffic could break the healthy zones. Data is still readable. I repair only volumes that are near the limit, and a human decides about the rest.

### Consistency and conflicts

**14. How do you give read-after-write consistency?**
Every key belongs to one shard with one leader, which holds a lease. Commits and strong reads go through it. Caches are used only after a check that their version is still the newest.

**15. What does CAP mean here?**
If a shard cannot reach a majority, it refuses. So I choose consistency over availability, but only for that one key range and normally only for seconds.

**16. Two clients PUT the same name at the same moment.**
Both uploads go to different locations, so the bytes never mix. The leader commits them one after another. The later one is current. With versioning the other is kept.

**17. Strong consistency exists. Why can an update still be lost?**
Read, think, write is three steps. Somebody can write between them. I need `If-Match`, which makes the check and the write one step. The loser gets 412, reads again and merges.

**18. What is the difference between 409 and 412?**
412: the condition was checked and is false. Retrying the same request is pointless. 409: another operation interfered, so the same request may succeed on retry.

**19. You retry a create-only PUT after a timeout and get 412. Who won?**
Maybe you. The first try could have committed while the answer was lost. Store a random writer ID in the metadata and compare it with a HEAD.

**20. Can I use the store as a lock service?**
For saving double work, yes, with `If-None-Match`. For correctness I need fencing numbers that the protected system checks, because a paused holder can wake up after losing the lock.

**21. Update 50 files atomically?**
Write 50 new names, then a manifest, then replace one pointer object with `If-Match`. Readers follow the pointer.

**22. Two regions accept a write for the same key.**
The higher (time, region) is current in both, and both versions stay in the history. That gives the same result everywhere, but one user's write is hidden. If this is not acceptable, give each key a home region.

### Index and scale

**23. Why not hash the keys?**
Then listing by prefix has to ask all 100,000 shards. Ranges make listing cheap. I accept hot ranges and solve them by splitting by load.

**24. A customer writes logs with the date first and gets 503. Why does splitting not help?**
All new names sort to the end, so all writes reach the last shard, also after each split. The name needs a spread-out first part, such as a hash or a customer ID.

**25. How do you list a folder with 100 sub-folders of a million files each?**
With a delimiter I return 100 common prefixes. After each I jump to the first key behind it. That is about 100 seeks and not 100 million rows.

**26. Is a long listing a snapshot?**
No. Each page is correct at its moment. For a fixed picture I use an inventory job or a manifest.

**27. What about billions of tiny objects?**
On disk they are packed into volumes, so space is fine. The index is the cost: a 500-byte row for a 1 KB object. I would advise the customer to bundle them.

**28. One object becomes famous.**
CDN first, then memory cache in the front ends, with one fetch shared by all waiting requests. Because content at a location never changes, caching is simple. Only the "which version" check must be fresh.

### Deletion and operations

**29. How can garbage collection destroy good data?**
An upload stored its bytes, and the collector runs before the commit. To prevent this, the index refuses commits after 1 hour, and the collector touches only bytes older than 24 hours. Both rules are needed.

**30. A disk is replaced. How many index rows change?**
None. The index points to a volume, and only the volume map changes. That is why there are three maps.

**31. Compaction copies an object while the user overwrites it.**
Compaction changes the address only if the row still has the old one. It changes 0 rows, and its copy is garbage.

**32. How would you defend against ransomware with stolen keys?**
Versioning, so overwriting hides nothing. Object lock in strict mode, so nobody can delete. Copies in a separate account with different credentials. Permanent deletes are not replicated. An alarm on unusual delete rates.

**33. A customer demands erasure, but the bytes are in shared volumes.**
I destroy the object's data key, so it is unreadable at once, including in other copies. Compaction removes the bytes before a fixed deadline. If a legal hold exists, I stop and ask the legal team.

**34. Which single alarm would you keep?**
The auditor's: an index row without readable bytes. It means real loss, and it automatically stops all deletion. Every other problem can wait for the morning.

**35. Ten times more data. What breaks first?**
Not the disks; I add more. Repair bandwidth and the scrub time grow with capacity, while each disk stays as slow as before. Then come the busiest index ranges. I would look at local reconstruction codes, more SSD caching and smaller failure groups.

### Common mistakes

- Saying "three replicas" and stopping, without size or zones.
- Storing disk addresses in the object index.
- Writing the name before the bytes.
- Believing that strong consistency prevents lost updates.
- Collecting garbage without a lease on uploads.
- Checking the legal hold in the front end only.
- Using wall-clock time to order writes inside a region.
- Rebuilding a whole zone automatically.
- Forgetting multipart leftovers, which cost money and stay invisible.

### One-minute closing summary

"Objects never change, so I separate the bytes from the name. Bytes go to three zones first, then one leader per key range commits the name. That gives strong reads and a clear order, and conditional writes prevent lost updates. Later, volumes are encoded as 9+6 over three zones at 1.67x, so we survive a zone and one more disk. A separate volume map makes repair cheap. The greatest risk is our own deletion, so uploads have leases, moves use compare-and-set, and an independent auditor can stop all clean-up. Regions copy asynchronously with a fixed merge rule. With more time I would go deeper into repair traffic and hot key ranges."

---

## 27. Sources

Public facts marked **(reported)**:

- AWS News Blog, *Twenty years of Amazon S3 and building what's next* (March 2026), objects, requests, regions: https://aws.amazon.com/blogs/aws/twenty-years-of-amazon-s3-and-building-whats-next/
- Andy Warfield, *Building and operating a pretty big storage system called S3* (2023), 120 operations a second per disk, heat: https://allthingsdistributed.com/2023/07/building-and-operating-a-pretty-big-storage-system.html
- Werner Vogels, *Diving Deep on S3 Consistency* (2021): https://allthingsdistributed.com/2021/04/s3-strong-consistency.html
- Notes on the re:Invent 2025 talk *Deep dive on Amazon S3* (secondary source), replicated journal and witness: https://dev.to/kazuya_dev/aws-reinvent-2025-deep-dive-on-amazon-s3-stg407-37ne
- Amazon S3 User Guide, conditional writes, status codes: https://docs.aws.amazon.com/AmazonS3/latest/userguide/conditional-writes.html
- Amazon S3 User Guide, objects, size limit: https://docs.aws.amazon.com/AmazonS3/latest/userguide/UsingObjects.html
- Secondary source for part sizes: https://encore.dev/articles/s3-multipart-upload
- Secondary source for request rates per prefix: https://open-exam-prep.com/study-guides/aws-data-engineer/batch-data-ingestion-migration/s3-batch-bulk-ingestion
- Amazon S3 User Guide, event notifications: https://docs.aws.amazon.com/AmazonS3/latest/userguide/EventNotifications.md
- Bornholt and others, *Using Lightweight Formal Methods to Validate a Key-Value Storage Node in Amazon S3* (SOSP 2021): https://www.cs.utexas.edu/%7Ebornholt/papers/shardstore-sosp21.pdf
- Huang and others, *Erasure Coding in Windows Azure Storage* (USENIX ATC 2012): https://www.usenix.org/conference/atc12/technical-sessions/presentation/huang
- Backblaze Drive Stats for Q3 2026; the 1.30% is taken from a news report on it: https://ghacks.net/2026/12/16/backblaze-drive-stats-q3-2026-failure-rates/

Everything else, including all sizes, limits, time values and component choices, is an assumption of this design.
