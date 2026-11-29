# PostgreSQL Indexes: Beginner-to-Advanced Guide

Indexes help PostgreSQL find rows fast without reading an entire table from disk from start to finish (a full sequential scan).

Because applications run very different kinds of queries—exact ID lookups, date ranges, GPS maps, JSON documents, or full-text search—PostgreSQL provides multiple specialized index types. Choosing the right one speeds queries up by orders of magnitude; choosing the wrong one wastes memory, slows writes down, or gets ignored completely by the query planner.

- [PostgreSQL Indexes: Beginner-to-Advanced Guide](#postgresql-indexes-beginner-to-advanced-guide)
  - [Index Basics: Key Terms in Plain English](#index-basics-key-terms-in-plain-english)
    - [Table Heap, Disk Pages, and Row Pointers (TID)](#table-heap-disk-pages-and-row-pointers-tid)
    - [How to Read EXPLAIN ANALYZE Scan Types](#how-to-read-explain-analyze-scan-types)
  - [1. B-Tree Indexes (The Everyday Default)](#1-b-tree-indexes-the-everyday-default)
    - [Analogy and How B-Trees Work](#analogy-and-how-b-trees-work)
    - [Supported Operators](#supported-operators)
    - [Practical Examples (Exact Match, Ranges, and Sorting)](#practical-examples-exact-match-ranges-and-sorting)
      - [Exact Match Lookup](#exact-match-lookup)
      - [Range and Reverse Sorting Lookup](#range-and-reverse-sorting-lookup)
    - [When to Choose B-Tree](#when-to-choose-b-tree)
  - [2. Hash Indexes (Exact Equality Only)](#2-hash-indexes-exact-equality-only)
    - [Analogy and How Hash Indexes Work](#analogy-and-how-hash-indexes-work)
    - [Supported Operators and Limitations](#supported-operators-and-limitations)
    - [Practical Example (Exact Match Lookup)](#practical-example-exact-match-lookup)
    - [When to Choose Hash Indexes](#when-to-choose-hash-indexes)
  - [3. GiST Indexes (Spatial, Ranges, Proximity, and Patterns)](#3-gist-indexes-spatial-ranges-proximity-and-patterns)
    - [Analogy and How GiST Bounding Boxes Work](#analogy-and-how-gist-bounding-boxes-work)
    - [Supported Operators](#supported-operators-1)
    - [Practical GiST Examples](#practical-gist-examples)
      - [Nearest-Neighbor Search (k-NN Distance)](#nearest-neighbor-search-k-nn-distance)
      - [2D Map Viewport Search (Contained By)](#2d-map-viewport-search-contained-by)
      - [Date and Time Range Overlaps](#date-and-time-range-overlaps)
      - [Preventing Double Bookings (Exclusion Constraint)](#preventing-double-bookings-exclusion-constraint)
      - [IP Subnet and CIDR Containment](#ip-subnet-and-cidr-containment)
      - [Fuzzy Substring Search (pg_trgm Trigrams)](#fuzzy-substring-search-pg_trgm-trigrams)
    - [When to Choose GiST](#when-to-choose-gist)
  - [4. GIN Indexes (Arrays and Full-Text Search)](#4-gin-indexes-arrays-and-full-text-search)
    - [Analogy and How Inverted Indexes Work](#analogy-and-how-inverted-indexes-work)
    - [GIN Operator Classes Overview](#gin-operator-classes-overview)
    - [Practical Examples (Arrays and Full-Text Search)](#practical-examples-arrays-and-full-text-search)
      - [Array Containment Search](#array-containment-search)
      - [Full-Text Keyword Search](#full-text-keyword-search)
    - [When to Choose GIN](#when-to-choose-gin)
  - [5. Indexing JSONB Columns (GIN Operator Classes and Traps)](#5-indexing-jsonb-columns-gin-operator-classes-and-traps)
    - [Why JSONB Works with GIN](#why-jsonb-works-with-gin)
    - [Understanding jsonb_ops vs. jsonb_path_ops](#understanding-jsonb_ops-vs-jsonb_path_ops)
    - [Three Ways to Index a JSONB Column](#three-ways-to-index-a-jsonb-column)
    - [Step-by-Step JSONB Walkthrough](#step-by-step-jsonb-walkthrough)
      - [Step 1: Table Setup and Baseline Seq Scan](#step-1-table-setup-and-baseline-seq-scan)
      - [Step 2: Default GIN Index (jsonb_ops)](#step-2-default-gin-index-jsonb_ops)
      - [Step 3: Faster, Smaller Containment with jsonb_path_ops](#step-3-faster-smaller-containment-with-jsonb_path_ops)
      - [Step 4: The Text-Extraction Trap (Arrow vs. Containment)](#step-4-the-text-extraction-trap-arrow-vs-containment)
      - [Step 5: Indexing a Specific Field Inside JSONB](#step-5-indexing-a-specific-field-inside-jsonb)
    - [JSONB Indexing Quick Decision Guide](#jsonb-indexing-quick-decision-guide)
  - [6. BRIN Indexes (Massive Chronological Tables)](#6-brin-indexes-massive-chronological-tables)
    - [Analogy and How Block Ranges Work](#analogy-and-how-block-ranges-work)
    - [Supported Operators](#supported-operators-2)
    - [Practical Examples (Disk Size and Range Scan)](#practical-examples-disk-size-and-range-scan)
      - [Comparing Storage Size: B-Tree vs. BRIN](#comparing-storage-size-b-tree-vs-brin)
      - [Date Range Query and Recheck Rows](#date-range-query-and-recheck-rows)
    - [When to Choose (and Avoid) BRIN](#when-to-choose-and-avoid-brin)
  - [Special Indexing Strategies](#special-indexing-strategies)
    - [1. Multicolumn (Composite) Indexes and the Leftmost Rule](#1-multicolumn-composite-indexes-and-the-leftmost-rule)
    - [2. Partial Indexes (Index Only the Rows You Query)](#2-partial-indexes-index-only-the-rows-you-query)
    - [3. Expression (Functional) Indexes (Index Computed Values)](#3-expression-functional-indexes-index-computed-values)
      - [Step 1: Regular Index Works on Raw Column Lookups](#step-1-regular-index-works-on-raw-column-lookups)
      - [Step 2: Wrapping the Column in LOWER() Breaks the Regular Index](#step-2-wrapping-the-column-in-lower-breaks-the-regular-index)
      - [Step 3: Create and Verify the Expression Index](#step-3-create-and-verify-the-expression-index)
      - [Common Rules and Pitfalls for Expression Indexes](#common-rules-and-pitfalls-for-expression-indexes)
  - [When NOT to Add an Index (5 Common Mistakes)](#when-not-to-add-an-index-5-common-mistakes)
    - [1. Small Tables (Under a Few Thousand Rows)](#1-small-tables-under-a-few-thousand-rows)
    - [2. Low-Cardinality Columns (Few Distinct Values)](#2-low-cardinality-columns-few-distinct-values)
    - [3. Write-Heavy Ingestion Tables with Rare Reads](#3-write-heavy-ingestion-tables-with-rare-reads)
    - [4. Columns Only Used in SELECT (Never in WHERE, JOIN, or ORDER BY)](#4-columns-only-used-in-select-never-in-where-join-or-order-by)
    - [5. Redundant Duplicate Prefix Indexes](#5-redundant-duplicate-prefix-indexes)
  - [Choosing the Right Index](#choosing-the-right-index)
    - [Index Decision Flowchart](#index-decision-flowchart)
    - [Master Index Comparison Table](#master-index-comparison-table)
  - [Index Management: Inspecting, Dropping, and Rebuilding Indexes](#index-management-inspecting-dropping-and-rebuilding-indexes)
    - [1. Listing Indexes with the pg_indexes SQL View](#1-listing-indexes-with-the-pg_indexes-sql-view)
    - [2. Quick Inspection in psql Using Meta-Commands](#2-quick-inspection-in-psql-using-meta-commands)
    - [3. Dropping Unused Indexes (DROP INDEX)](#3-dropping-unused-indexes-drop-index)
      - [How Locking Works: Normal DROP INDEX vs. CONCURRENTLY](#how-locking-works-normal-drop-index-vs-concurrently)
      - [Example: Spotting an Unused Index with EXPLAIN and Dropping It](#example-spotting-an-unused-index-with-explain-and-dropping-it)
    - [4. Rebuilding Indexes (REINDEX)](#4-rebuilding-indexes-reindex)
      - [Locking and Safety: REINDEX vs. Drop and Recreate](#locking-and-safety-reindex-vs-drop-and-recreate)
    - [5. Index Management Quick Cheat Sheet](#5-index-management-quick-cheat-sheet)

---

## Index Basics: Key Terms in Plain English

Before diving into specific index types, here are the core PostgreSQL terms that show up in every diagram and `EXPLAIN ANALYZE` output below.

### Table Heap, Disk Pages, and Row Pointers (TID)

PostgreSQL stores a table's actual rows in an unordered storage area called the **table heap**, split into fixed **8 KB disk pages** (blocks). Every row lives at an exact physical address called a **TID (Tuple ID)**, such as `(Page 4, Slot 2)`.

```text
┌─────────────────────────────────────────────────────────────────────────┐
│                    HOW AN INDEX FINDS A TABLE ROW                       │
└─────────────────────────────────────────────────────────────────────────┘

  [ INDEX ]  Stores:  Key ('alice') ──► Address (Page 4, Slot 2)   [TID]
                                             │
                                             ▼
  [ TABLE HEAP ]  Jumps straight to Page 4, Slot 2 to read the full row!
```

- Because **indexes do not replace the table**—they only store keys + pointers (`TID`s)—every `INSERT`, `UPDATE`, and `DELETE` has to update **both** the table heap and every index attached to it.

### How to Read EXPLAIN ANALYZE Scan Types

Prefixing any `SELECT` query with `EXPLAIN ANALYZE` runs the query and shows you **how PostgreSQL searched**, how long it estimated (`cost=...`), and how long it actually took (`actual time=...` in milliseconds).

```sql
-- Example: Check whether Postgres used a Seq Scan or an Index Scan
EXPLAIN ANALYZE
SELECT * FROM users WHERE username = 'user_4200';
```

| Scan Type in Output                       | Plain-English Meaning                                                                                                                                                           | Good or Bad?                                                                       |
| :---------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | :--------------------------------------------------------------------------------- |
| **`Seq Scan`** (Sequential Scan)          | Reads the whole table page by page from start to finish.                                                                                                                        | **Fast** on tiny tables or when reading >20% of rows; **slow** on huge tables.     |
| **`Index Scan`**                          | Walks the index directly to matching `TID`s and fetches each row immediately.                                                                                                   | **Best** when matching a handful of rows or reading pre-sorted results.            |
| **`Index Scan Backward`**                 | Reads a B-Tree index in reverse order (`ORDER BY col DESC`).                                                                                                                    | **Great**—avoids a separate sort step!                                             |
| **`Bitmap Index Scan` + `Bitmap Heap Scan`** | Builds a checklist ("bitmap") of all matching table pages from the index, then reads each page once in order. Often prints `Recheck Cond:` to confirm exact rows inside a page. | **Normal & fast** for GIN, BRIN, or queries matching dozens/hundreds of rows.     |

---

## 1. B-Tree Indexes (The Everyday Default)

B-Tree (Balanced Tree) is PostgreSQL's default index type. Whenever you run `CREATE INDEX` without specifying `USING`, or define a `PRIMARY KEY` or `UNIQUE` constraint, PostgreSQL creates a B-Tree.

### Analogy and How B-Trees Work

> **Analogy:** _A printed phone directory or dictionary._
>
> Names are kept in sorted alphabetical sections. To find `"Smith"`, you open near the middle (`"M"`), see `"S"` comes later, jump forward, and narrow it down in 3–4 page flips.
> Because everything is sorted, the same book handles both **exact lookups** (`"Smith, John"`) and **ranges** (`"everyone between Miller and Nelson"`).

Internally, PostgreSQL arranges values into a balanced multi-level tree where every **leaf page** sits at the exact same depth from the **root**:

- **Predictable `O(log N)` lookups**: Growing a table from 1,000 rows to 1,000,000 rows only adds 1 or 2 extra hops down the tree.
- **Doubly-linked leaf pages**: Neighboring leaf pages point left and right to each other like train cars. Once Postgres lands on the start of a range (like `>= '2024-01-01'`), it slides sideways through leaf pages without climbing back up the tree—or backwards for `ORDER BY ... DESC`.

```text
┌─────────────────────────────────────────────────────────────────────────┐
│                        B-TREE INTERNAL STRUCTURE                        │
├─────────────────────────────────────────────────────────────────────────┤
│                            [ ROOT NODE ]                                │
│                            | 20 , 50 |                                  │
│                           /     |     \                                 │
│             ┌────────────┘      |      └────────────┐                   │
│             ▼                   ▼                   ▼                   │
│       [ INTERNAL ]        [ INTERNAL ]        [ INTERNAL ]              │
│       | 5, 10, 15 |       | 30, 40 |          | 60, 70, 80 |            │
│          /   |   \                                                      │
│         ▼    ▼    ▼                                                     │
│   [ LEAF PAGE ] ◄──── Doubly-Linked Pointers ────► [ LEAF PAGE ]        │
│   ┌────────────────────┐                           ┌───────────────┐    │
│   │ Key: 5  -> Row TID │                           │ Key: 20 -> TID│    │
│   │ Key: 10 -> Row TID │                           │ Key: 30 -> TID│    │
│   └────────────────────┘                           └───────────────┘    │
│             │                                                           │
│             └─────► Jumps directly to matching Table Heap Page          │
└─────────────────────────────────────────────────────────────────────────┘
```

### Supported Operators

B-Tree works on any data type that can be sorted cleanly (numbers, text, dates, UUIDs, booleans):

- **Equality:** `=`, `IN`
- **Ranges:** `<`, `<=`, `>`, `>=`, `BETWEEN`
- **Prefix matching:** `LIKE 'abc%'` _(note: leading wildcards like `LIKE '%abc'` cannot use a standard B-Tree)_
- **Sorting:** `ORDER BY col ASC` / `DESC`
- **Null checks:** `IS NULL`, `IS NOT NULL`

### Practical Examples (Exact Match, Ranges, and Sorting)

First, create a `users` table with two B-Tree indexes (`USING btree` is optional since it is the default) and insert 10,000 rows:

```sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    username VARCHAR(50) NOT NULL,
    email VARCHAR(100) NOT NULL,
    created_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP
);

-- B-Tree is the default index type:
CREATE INDEX idx_users_username ON users USING btree (username);
CREATE INDEX idx_users_created_at ON users (created_at);

INSERT INTO users (username, email, created_at)
SELECT
    'user_' || seq,
    'user_' || seq || '@example.com',
    CURRENT_TIMESTAMP - (seq || ' minutes')::interval
FROM generate_series(1, 10000) AS seq;
```

#### Exact Match Lookup

```sql
EXPLAIN ANALYZE
SELECT * FROM users WHERE username = 'user_4200';
```

**Output:**

```text
Index Scan using idx_users_username on users  (cost=0.29..8.30 rows=1 width=57) (actual time=0.038..0.039 rows=1 loops=1)
  Index Cond: ((username)::text = 'user_4200'::text)
Planning Time: 0.125 ms
Execution Time: 0.054 ms
```

PostgreSQL walks `idx_users_username` straight to 1 row in **0.054 ms**.

#### Range and Reverse Sorting Lookup

```sql
EXPLAIN ANALYZE
SELECT id, username, created_at
FROM users
WHERE created_at >= CURRENT_TIMESTAMP - interval '2 hours'
ORDER BY created_at DESC;
```

**Output:**

```text
Index Scan Backward using idx_users_created_at on users  (cost=0.29..14.35 rows=120 width=36) (actual time=0.021..0.045 rows=120 loops=1)
  Index Cond: (created_at >= (CURRENT_TIMESTAMP - '02:00:00'::interval))
Planning Time: 0.110 ms
Execution Time: 0.065 ms
```

Notice `Index Scan Backward`: PostgreSQL walks the linked leaf pages in reverse order, giving you all 120 rows sorted newest-first without needing an extra sorting pass.

### When to Choose B-Tree

- **Your default starting point (~95% of indexes):** Primary keys, foreign keys, usernames, emails, timestamps, prices, and numeric IDs.
- **Any query needing sorting or ranges:** `<`, `>`, `BETWEEN`, `ORDER BY`, or `LIKE 'prefix%'`.

---

## 2. Hash Indexes (Exact Equality Only)

A **Hash index** trades away sorting and range searches in exchange for direct bucket lookups on exact `=` matches.

### Analogy and How Hash Indexes Work

> **Analogy:** _A coat check with numbered cubbies._
>
> You hand over your coat (`"john@example.com"`), a formula calculates cubby `#142`, and you get ticket `#142`. When you come back, the clerk walks straight to cubby `#142` in one step (`O(1)` time).
> **The catch:** If you ask _"Give me all coats alphabetically between A and D"_, the clerk cannot help—coats are scattered randomly by cubby number, not sorted!

Internally, PostgreSQL passes your column value through a 32-bit hash function, converts it into a small 4-byte hash code, finds that bucket, and follows the `TID` pointer to the row:

```text
┌─────────────────────────────────────────────────────────────────────────┐
│                       HASH INDEX LOOKUP MECHANISM                       │
├─────────────────────────────────────────────────────────────────────────┤
│  Input Value: "user_500@example.com"                                    │
│         │                                                               │
│         ▼                                                               │
│  [ Hash Function ] ──► 32-bit Hash Code: 0x8F3A129D (just 4 bytes!)     │
│                              │                                          │
│                              ▼                                          │
│  [ Bucket #142 ]   ──► Stores: { Hash: 0x8F3A129D, TID: (Page 4, #2) }  │
│                              │                                          │
│                              ▼                                          │
│  [ Table Heap ]    ──► Fetches row directly in O(1) constant steps!     │
└─────────────────────────────────────────────────────────────────────────┘
```

### Supported Operators and Limitations

- **Supported:** Exact equality `=` only.
- **Unsupported:** `<`, `<=`, `>`, `>=`, `BETWEEN`, `ORDER BY`, `LIKE`, multi-column composite indexes, and `UNIQUE` constraints.
- _(Good to know: Since PostgreSQL 10, Hash indexes are WAL-logged and crash-safe, so the old pre-PG10 corruption warning no longer applies.)_

### Practical Example (Exact Match Lookup)

```sql
-- Build a Hash index on users.email:
CREATE INDEX idx_users_email_hash ON users USING hash (email);

EXPLAIN ANALYZE
SELECT id, username, email
FROM users
WHERE email = 'user_500@example.com';
```

**Output:**

```text
Index Scan using idx_users_email_hash on users  (cost=0.00..8.02 rows=1 width=57) (actual time=0.015..0.016 rows=1 loops=1)
  Index Cond: ((email)::text = 'user_500@example.com'::text)
Planning Time: 0.082 ms
Execution Time: 0.029 ms
```

### When to Choose Hash Indexes

- **Very long strings with `=`-only lookups:** Long URLs, webhook tokens, or cryptographic hashes where a B-Tree would store huge strings in every page, while a Hash index stores only a compact 4-byte hash code.
- **Avoid Hash** whenever there is any chance you will later want `ORDER BY`, range queries, uniqueness, or multiple columns in one index.

---

## 3. GiST Indexes (Spatial, Ranges, Proximity, and Patterns)

**GiST (Generalized Search Tree)** is built for data that does not sit neatly on a simple 1-dimensional number line—such as 2D map coordinates, overlapping calendar time windows, IP subnets, and fuzzy string similarity.

### Analogy and How GiST Bounding Boxes Work

> **Analogy:** _Zooming into a map or nested Russian dolls._
>
> Instead of sorting places A–Z, GiST groups nearby items inside larger summary boxes: _"Is the diner inside North America? Yes. Inside New York? Yes. Inside Manhattan? Yes."_
> By checking the outer box first, PostgreSQL skips entire neighborhoods (subtrees) that cannot possibly match.

```text
┌─────────────────────────────────────────────────────────────────────────┐
│                     GiST BOUNDING BOX HIERARCHY                         │
├─────────────────────────────────────────────────────────────────────────┤
│  ROOT BOX [New York City]                                               │
│  ┌───────────────────────────────────────────────────────────────────┐  │
│  │  CHILD BOX A [Manhattan]            CHILD BOX B [Brooklyn]        │  │
│  │  ┌─────────────────────────────┐    ┌──────────────────────────┐  │  │
│  │  │ Point 1 (Times Square)      │    │ Point 3 (Prospect Park)  │  │  │
│  │  │ Point 2 (Empire State)      │    │ Point 4 (DUMBO)          │  │  │
│  │  └─────────────────────────────┘    └──────────────────────────┘  │  │
│  └───────────────────────────────────────────────────────────────────┘  │
│                                                                         │
│  Query: "Find points inside Manhattan"                                  │
│  GiST checks Box B [Brooklyn]: Zero overlap ──► Skips Box B completely! │
└─────────────────────────────────────────────────────────────────────────┘
```

### Supported Operators

- **2D Shapes / Maps:** Overlaps (`&&`), Strictly Left (`<<`), Strictly Right (`>>`), Contains (`@>`), Contained By (`<@`)
- **Nearest Neighbor (k-NN distance):** `<->` (find closest points sorted by distance)
- **Date / Number Ranges (`TSRANGE`, `DATERANGE`, `INT4RANGE`):** Overlaps (`&&`), Contains (`@>`), Adjacent (`-|-`)
- **IP Subnets (`INET` / `CIDR` with `inet_ops`):** Subnet containment (`<<=`, `>>=`)
- **Exclusion Constraints:** `EXCLUDE USING gist (...)` to prevent overlapping bookings
- **Fuzzy Text Search (`pg_trgm`):** `ILIKE '%substring%'`, regex `~`, similarity `<->`

### Practical GiST Examples

Let's start with a `restaurant_locations` table storing 2D `(latitude, longitude)` coordinates using Postgres's built-in `POINT` type:

```sql
CREATE TABLE restaurant_locations (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name TEXT NOT NULL,
    coordinates POINT NOT NULL
);

CREATE INDEX idx_restaurants_geo ON restaurant_locations USING gist (coordinates);

INSERT INTO restaurant_locations (name, coordinates) VALUES
    ('Downtown Diner', POINT(40.7128, -74.0060)),
    ('Uptown Bistro',  POINT(40.7829, -73.9654)),
    ('Brooklyn Pizza', POINT(40.6782, -73.9442));
```

#### Nearest-Neighbor Search (k-NN Distance)

Find the 2 closest restaurants to `(40.7100, -74.0000)` using `<->` (Euclidean distance):

```sql
EXPLAIN ANALYZE
SELECT name, coordinates <-> POINT(40.7100, -74.0000) AS distance
FROM restaurant_locations
ORDER BY coordinates <-> POINT(40.7100, -74.0000)
LIMIT 2;
```

**Output:**

```text
Limit  (cost=0.15..0.28 rows=2 width=44) (actual time=0.035..0.038 rows=2 loops=1)
  ->  Index Scan using idx_restaurants_geo on restaurant_locations  (cost=0.15..0.35 rows=3 width=44) (actual time=0.034..0.036 rows=2 loops=1)
        Order By: (coordinates <-> '(40.71,-74)'::point)
Planning Time: 0.089 ms
Execution Time: 0.052 ms
```

A B-Tree cannot sort by "closest in 2D space," whereas GiST returns the nearest neighbors directly via `Index Scan`.

#### 2D Map Viewport Search (Contained By)

When a user pans a map, your backend receives a bounding rectangle (`BOX`) and queries `<@` ("point is inside box"):

```sql
EXPLAIN ANALYZE
SELECT name, coordinates
FROM restaurant_locations
WHERE coordinates <@ BOX(POINT(40.7000, -74.0200), POINT(40.7500, -73.9800));
```

**Output:**

```text
Index Scan using idx_restaurants_geo on restaurant_locations  (cost=0.14..8.16 rows=1 width=48) (actual time=0.024..0.025 rows=1 loops=1)
  Index Cond: (coordinates <@ '(40.75,-73.98),(40.7,-74.02)'::box)
Planning Time: 0.095 ms
Execution Time: 0.041 ms
```

```text
┌─────────────────────────────────────────────────────────────────────────┐
│              GiST 2D BOUNDING BOX CONTAINMENT (<@)                      │
├─────────────────────────────────────────────────────────────────────────┤
│  Lat (X)                                                                │
│  40.80 ┤                       [ Uptown Bistro ]   (Outside ──► Pruned) │
│        │                                                                │
│  40.75 ┤    ┌──────────────────────┐  ◄── Query Viewport (BOX)          │
│        │    │  * Downtown Diner    │      (Overlaps Node A ──► Checked) │
│  40.70 ┤    └──────────────────────┘                                    │
│        │                                                                │
│  40.67 ┤                                    [ Brooklyn Pizza ] (Pruned) │
│        └────┴──────────┴───────────┴──────────┴──────────────────► Lon  │
│           -74.02     -74.00      -73.98     -73.94                      │
└─────────────────────────────────────────────────────────────────────────┘
```

#### Date and Time Range Overlaps

Checking whether two time spans overlap (`start_a < end_b AND end_a > start_b`) is awkward for B-Trees because a B-Tree only sorts cleanly by one column at a time. Storing intervals as a `TSRANGE` lets GiST answer overlaps (`&&`) and point-in-range checks (`@>`) in one index pass:

```sql
CREATE TABLE hotel_bookings (
    room_number INT NOT NULL,
    booking_period TSRANGE NOT NULL
);

CREATE INDEX idx_bookings_period ON hotel_bookings USING gist (booking_period);

INSERT INTO hotel_bookings (room_number, booking_period) VALUES
    (101, TSRANGE('2026-12-02 14:00', '2026-12-05 11:00')),
    (102, TSRANGE('2026-12-18 14:00', '2026-12-21 11:00')),
    (103, TSRANGE('2026-12-22 14:00', '2026-12-25 11:00'));

-- Find all bookings overlapping Dec 20..Dec 23:
EXPLAIN ANALYZE
SELECT room_number, booking_period
FROM hotel_bookings
WHERE booking_period && TSRANGE('2026-12-20 14:00', '2026-12-23 11:00');
```

**Output:**

```text
Bitmap Heap Scan on hotel_bookings  (cost=4.18..11.29 rows=4 width=36) (actual time=0.031..0.035 rows=2 loops=1)
  Recheck Cond: (booking_period && '["2026-12-20 14:00:00","2026-12-23 11:00:00")'::tsrange)
  Heap Blocks: exact=1
  ->  Bitmap Index Scan on idx_bookings_period  (cost=0.00..4.18 rows=4 width=0) (actual time=0.022..0.022 rows=2 loops=1)
        Index Cond: (booking_period && '["2026-12-20 14:00:00","2026-12-23 11:00:00")'::tsrange)
Planning Time: 0.104 ms
Execution Time: 0.058 ms
```

```text
┌─────────────────────────────────────────────────────────────────────────┐
│                GiST 1D INTERVAL OVERLAP SEARCH (&&)                     │
├─────────────────────────────────────────────────────────────────────────┤
│  Query Window:               [ Dec 20 ======== Dec 23 )                 │
│                                                                         │
│  [ NODE A: Summary Span (Dec 01 ── Dec 15) ]                            │
│    └── Row 1: [Dec 02 ── Dec 05)   ──► Node ends Dec 15 < Dec 20        │
│                                        ENTIRE SUBTREE SKIPPED!          │
│  [ NODE B: Summary Span (Dec 18 ──────────────────── Dec 28) ]          │
│    ├── Row 2: [Dec 18 ──── Dec 21) ──► Overlaps Query! (MATCH)          │
│    └── Row 3: [Dec 22 ──── Dec 25) ──► Overlaps Query! (MATCH)          │
│                                                                         │
│  Tip: `@>` checks (booking_period @> '2026-12-20 15:00'::timestamp)     │
│  also hit this same GiST index!                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

#### Preventing Double Bookings (Exclusion Constraint)

What if you want the database itself to reject double-booked rooms automatically, even under concurrent traffic?

Plain GiST handles ranges (`&&`), **not** plain integers like `room_number INT`. Enabling the built-in **`btree_gist`** extension teaches GiST how to check `room_number WITH =` and `booking_period WITH &&` together in an `EXCLUDE USING gist` constraint:

```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;

CREATE TABLE hotel_reservations (
    room_number INT NOT NULL,
    booking_period TSRANGE NOT NULL,
    -- Reject any two rows with the SAME room_number AND OVERLAPPING period:
    EXCLUDE USING gist (room_number WITH =, booking_period WITH &&)
);

INSERT INTO hotel_reservations VALUES (101, '[2026-12-20 14:00, 2026-12-23 11:00)');
INSERT INTO hotel_reservations VALUES (101, '[2026-12-22 14:00, 2026-12-25 11:00)');
```

**Output on the second `INSERT`:**

```text
ERROR:  conflicting key value violates exclusion constraint "hotel_reservations_room_number_booking_period_excl"
DETAIL:  Key (room_number, booking_period)=(101, ["2026-12-22 14:00:00","2026-12-25 11:00:00")) conflicts with existing key (room_number, booking_period)=(101, ["2026-12-20 14:00:00","2026-12-23 11:00:00")).
```

Because booking `Room 101` for Dec 22–25 overlaps Dec 20–23, PostgreSQL blocks the double-booking safely at the database level.

#### IP Subnet and CIDR Containment

For IP addresses (`INET`), GiST with the **`inet_ops`** operator class lets you ask _"which logs came from the `192.168.10.0/24` subnet?"_ using `<<=`:

```sql
CREATE TABLE access_logs (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    client_ip INET NOT NULL,
    requested_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP
);

-- `inet_ops` is required explicitly when using GiST on INET / CIDR columns:
CREATE INDEX idx_logs_ip_gist ON access_logs USING gist (client_ip inet_ops);

INSERT INTO access_logs (client_ip) VALUES
    ('10.0.0.5'), ('192.168.10.5'), ('192.168.10.42');

EXPLAIN ANALYZE
SELECT id, client_ip
FROM access_logs
WHERE client_ip <<= '192.168.10.0/24'::inet;
```

**Output:**

```text
Bitmap Heap Scan on access_logs  (cost=4.22..14.60 rows=12 width=24) (actual time=0.028..0.036 rows=2 loops=1)
  Recheck Cond: (client_ip <<= '192.168.10.0/24'::inet)
  Heap Blocks: exact=1
  ->  Bitmap Index Scan on idx_logs_ip_gist  (cost=0.00..4.21 rows=12 width=0) (actual time=0.019..0.019 rows=2 loops=1)
        Index Cond: (client_ip <<= '192.168.10.0/24'::inet)
Planning Time: 0.088 ms
Execution Time: 0.052 ms
```

GiST stores the smallest shared network prefix in parent nodes (`10.0.0.0/8` vs `192.168.0.0/16`) so unrelated network subtrees are pruned immediately.

#### Fuzzy Substring Search (pg_trgm Trigrams)

A normal B-Tree index breaks on leading wildcards like `ILIKE '%pizz%'` because it does not know the first letter.

With the built-in **`pg_trgm`** extension and `gist_trgm_ops`, Postgres splits text into 3-letter chunks called **trigrams** (`"pizza"` -> `"  p"`, `" pi"`, `"piz"`, `"izz"`, `"zza"`, `"za "`) and stores compact fingerprint bitmasks in the tree nodes:

```sql
CREATE EXTENSION IF NOT EXISTS pg_trgm;

CREATE INDEX idx_restaurants_name_trgm
ON restaurant_locations USING gist (name gist_trgm_ops);

EXPLAIN ANALYZE
SELECT name
FROM restaurant_locations
WHERE name ILIKE '%pizz%';
```

**Output:**

```text
Index Scan using idx_restaurants_name_trgm on restaurant_locations  (cost=0.14..8.16 rows=1 width=32) (actual time=0.042..0.043 rows=1 loops=1)
  Index Cond: (name ~~* '%pizz%'::text)
Planning Time: 0.145 ms
Execution Time: 0.061 ms
```

```text
┌─────────────────────────────────────────────────────────────────────────┐
│              GiST TRIGRAM FINGERPRINT TREE (gist_trgm_ops)              │
├─────────────────────────────────────────────────────────────────────────┤
│  Query: ILIKE '%pizz%'  ──► Required trigrams: { "piz", "izz" }         │
│  Query Bitmask:            [ 0 1 0 0 1 0 1 0 ]                          │
│                                                                         │
│  [ NODE A: "Diner", "Bistro" ] = [ 1 0 1 0 0 0 0 0 ] ──► Missing bits!  │
│                                                          PRUNED!        │
│  [ NODE B: "Brooklyn Pizza"  ] = [ 1 1 1 0 1 1 1 0 ] ──► Matches bits!  │
│    └── Rechecks `ILIKE '%pizz%'` on row ──► MATCH!                      │
└─────────────────────────────────────────────────────────────────────────┘
```

### When to Choose GiST

- **Maps and spatial coordinates:** GPS points, shapes, viewports (`<@`, `&&`), and "5 closest drivers" (`ORDER BY col <-> target LIMIT 5`).
- **Calendar / numeric intervals:** Overlap checks (`&&`) and double-booking prevention (`EXCLUDE USING gist`).
- **Network IP ranges (`inet_ops`)** or **fuzzy similarity (`pg_trgm` `<->`)**.

---

## 4. GIN Indexes (Arrays and Full-Text Search)

**GIN (Generalized Inverted Index)** is designed for **"composite" columns where one table cell holds many individual elements**—such as a tag array `TEXT[]`, a `tsvector` document for full-text search, or a `JSONB` object.

### Analogy and How Inverted Indexes Work

> **Analogy:** _The index at the back of a thick textbook._
>
> Instead of scanning 500 pages to find `"PostgreSQL"`, you flip to the back under `"P"`:
>
> - `PostgreSQL`: Pages 12, 45, 180
> - `Index`: Pages 45, 60, 95
>
> A normal B-Tree points **Row -> Value**.
> An **Inverted Index** points **Each Element / Word -> List of Row IDs ("Posting List")**.

```text
┌─────────────────────────────────────────────────────────────────────────┐
│                 GIN INVERTED INDEX INTERNAL STRUCTURE                   │
├─────────────────────────────────────────────────────────────────────────┤
│  TABLE ROWS:                                                            │
│  Row #1: tags = ['electronics', 'mobile']                               │
│  Row #2: tags = ['electronics', 'laptop']                               │
│  Row #3: tags = ['audio', 'accessories']                                │
│                                                                         │
│  GIN POSTING LISTS:                                                     │
│  ┌──────────────────┬────────────────────────────────────────────────┐  │
│  │ ELEMENT          │ ROW IDs CONTAINING IT                          │  │
│  ├──────────────────┼────────────────────────────────────────────────┤  │
│  │ 'accessories'    │ ──► [ Row 3 ]                                  │  │
│  │ 'audio'          │ ──► [ Row 3 ]                                  │  │
│  │ 'electronics'    │ ──► [ Row 1, Row 2 ]                           │  │
│  │ 'laptop'         │ ──► [ Row 2 ]                                  │  │
│  │ 'mobile'         │ ──► [ Row 1 ]                                  │  │
│  └──────────────────┴────────────────────────────────────────────────┘  │
│                                                                         │
│  Query: WHERE tags @> ARRAY['electronics', 'mobile']                    │
│  GIN intersects [1, 2] ∩ [1] ──► Immediately returns Row 1!             │
└─────────────────────────────────────────────────────────────────────────┘
```

### GIN Operator Classes Overview

An **operator class** is the rulebook that tells a `GIN` index how to unpack values and which query operators to speed up:

| Operator Class                | Column Type | Supported Operators                                                | Best Used For                                               |
| :---------------------------- | :---------- | :----------------------------------------------------------------- | :---------------------------------------------------------- |
| **`array_ops`** _(default)_   | `anyarray`  | `&&` (overlaps), `@>` (contains), `<@` (contained by), `=`         | Tag, category, or permission arrays (`TEXT[]`, `INT[]`)     |
| **`tsvector_ops`** _(default)_ | `tsvector`  | `@@` (text search match)                                           | Document full-text keyword search                           |
| **`jsonb_ops`** _(default)_   | `jsonb`     | `@>`, `@?`, `@@`, `?` (key exists), `?\|` (any key), `?&` (all keys) | General-purpose JSONB searches (including key-existence checks) |
| **`jsonb_path_ops`**          | `jsonb`     | `@>`, `@?`, `@@`                                                   | Faster, smaller JSONB containment / JSONPath searches       |

### Practical Examples (Arrays and Full-Text Search)

_(JSONB-specific GIN indexing is covered in full depth in the very next section.)_

```sql
CREATE TABLE product_catalog (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title TEXT NOT NULL,
    description TEXT NOT NULL,
    tags TEXT[] NOT NULL
);

-- 1. GIN index on a tag array:
CREATE INDEX idx_products_tags ON product_catalog USING gin (tags);

-- 2. GIN expression index for Full-Text Search on title + description:
CREATE INDEX idx_products_fts
ON product_catalog USING gin (to_tsvector('english', title || ' ' || description));

INSERT INTO product_catalog (title, description, tags) VALUES
    ('Pro Laptop', 'Fast aluminum workstation for software engineers', ARRAY['electronics', 'work', 'portable']),
    ('Gaming Desktop', 'High refresh desktop computer with water cooling', ARRAY['electronics', 'gaming', 'desktop']),
    ('Wireless Earbuds', 'Noise cancelling portable audio buds', ARRAY['electronics', 'audio', 'portable']);
```

#### Array Containment Search

Find every product whose `tags` array contains _both_ `'electronics'` and `'portable'` using `@>`:

```sql
EXPLAIN ANALYZE
SELECT title FROM product_catalog
WHERE tags @> ARRAY['electronics', 'portable'];
```

**Output:**

```text
Bitmap Heap Scan on product_catalog  (cost=8.02..12.29 rows=1 width=32) (actual time=0.038..0.040 rows=2 loops=1)
  Recheck Cond: (tags @> '{electronics,portable}'::text[])
  ->  Bitmap Index Scan on idx_products_tags  (cost=0.00..8.02 rows=1 width=0) (actual time=0.024..0.024 rows=2 loops=1)
        Index Cond: (tags @> '{electronics,portable}'::text[])
Planning Time: 0.088 ms
Execution Time: 0.061 ms
```

#### Full-Text Keyword Search

Match whole English words (`workstations`, `workstation`, `engineer`, `engineers` automatically stem cleanly with `'english'`) using `@@`:

```sql
EXPLAIN ANALYZE
SELECT title FROM product_catalog
WHERE to_tsvector('english', title || ' ' || description) @@ to_tsquery('english', 'workstation & engineer');
```

**Output:**

```text
Bitmap Heap Scan on product_catalog  (cost=8.02..12.28 rows=1 width=32) (actual time=0.034..0.035 rows=1 loops=1)
  Recheck Cond: (to_tsvector('english'::regconfig, ((title || ' '::text) || description)) @@ '''workstat'' & ''engin'''::tsquery)
  ->  Bitmap Index Scan on idx_products_fts  (cost=0.00..8.02 rows=1 width=0) (actual time=0.020..0.021 rows=1 loops=1)
        Index Cond: (to_tsvector('english'::regconfig, ((title || ' '::text) || description)) @@ '''workstat'' & ''engin'''::tsquery)
Planning Time: 0.140 ms
Execution Time: 0.056 ms
```

### When to Choose GIN

- **Arrays (`TEXT[]`, `INT[]`):** Checking overlapping tags, feature flags, or permissions (`@>`, `&&`).
- **Full-Text Search:** Matching words/phrases in articles or descriptions (`@@`).
- **JSONB Documents:** Filtering inside nested JSON objects (covered next).
- **Trade-off (Slower Writes):** Inserting 1 row with 15 words or tags updates 15 entries inside the GIN posting tree, so writes are heavier than a B-Tree.

---

## 5. Indexing JSONB Columns (GIN Operator Classes and Traps)

Applications frequently store flexible objects—user preferences, event metadata, API payloads—in `JSONB` columns. Without an index, filtering inside `JSONB` forces PostgreSQL to scan and inspect every document in the table.

### Why JSONB Works with GIN

PostgreSQL has two JSON column types:

- **`JSON`**: Stores the raw text string verbatim and re-parses it on every query. You generally **cannot** build a GIN index directly on `JSON`.
- **`JSONB` (Binary JSON)**: Parses the document once on write into a compact binary structure. Because keys and values are already separated, **`GIN` can index paths, keys, and nested values cleanly**.

### Understanding jsonb_ops vs. jsonb_path_ops

When indexing a `JSONB` column with `GIN`, choosing the right **operator class** makes a big difference in disk size and query speed:

```text
Document:  {"address": {"city": "Dallas"}, "active": true}

┌─────────────────────────────────────────────────────────────────────────┐
│ 1. jsonb_ops (Default) — Indexes EVERY key and value individually       │
│   Stored entries: "address", "city", "Dallas", "active", true           │
│   • Supports key-existence checks (?, ?|, ?&) AND @>, @?, @@            │
│   • Larger index size on disk                                           │
└─────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────┐
│ 2. jsonb_path_ops — Indexes only hashed FULL PATH -> VALUE pairs        │
│   Stored entries: hash("address"->"city"->"Dallas"), hash("active"->t)  │
│   • Much SMALLER index and faster for nested @>, @?, @@ lookups         │
│   • Does NOT support key-existence operators (?, ?|, ?&)                │
└─────────────────────────────────────────────────────────────────────────┘
```

### Three Ways to Index a JSONB Column

```sql
-- 1. Whole-column default GIN (jsonb_ops)
--    Best if you use ?, ?|, ?& key checks as well as @>, @?, @@
CREATE INDEX idx_json_default
ON table_name USING GIN (jsonb_column);

-- 2. Whole-column path-optimized GIN (jsonb_path_ops)
--    Smaller & faster if queries ONLY use @>, @?, or @@
CREATE INDEX idx_json_path
ON table_name USING GIN (jsonb_column jsonb_path_ops);

-- 3. Specific-field GIN expression index (double parens required!)
--    Tiny footprint when queries only look inside one JSON key or sub-object
CREATE INDEX idx_json_field
ON table_name USING GIN ((jsonb_column -> 'field_name') jsonb_path_ops);
```

### Step-by-Step JSONB Walkthrough

#### Step 1: Table Setup and Baseline Seq Scan

Create `customer_json` and populate it from `customer`, `address`, `city`, and `country` using `jsonb_build_object(...)`:

```sql
CREATE TABLE customer_json (
    id SERIAL PRIMARY KEY,
    data JSONB NOT NULL
);

WITH json_cte AS (
    SELECT
        jsonb_build_object(
            'first_name', c.first_name,
            'last_name',  c.last_name,
            'email',      c.email,
            'phone',      a.phone,
            'address',    jsonb_build_object(
                'address',     a.address,
                'city',        i.city,
                'postal_code', a.postal_code,
                'district',    a.district,
                'country',     o.country
            )
        )::jsonb AS data
    FROM
        customer c
        INNER JOIN address a ON a.address_id = c.address_id
        INNER JOIN city i ON i.city_id = a.city_id
        INNER JOIN country o ON o.country_id = i.country_id
)
INSERT INTO customer_json (data)
SELECT data FROM json_cte;
```

Query for `'John'` using containment (`@>`) before adding any index:

```sql
EXPLAIN ANALYZE
SELECT
    data ->> 'first_name' AS first_name,
    data ->> 'last_name'  AS last_name,
    data ->> 'phone'      AS phone
FROM
    customer_json
WHERE
    data @> '{"first_name": "John"}';
```

**Output:**

```text
 first_name | last_name  |    phone
------------+------------+-------------
 John       | Farnsworth | 51917807050
(1 row)
```

```text
                                               QUERY PLAN
---------------------------------------------------------------------------------------------------------
 Seq Scan on customer_json  (cost=0.00..31.50 rows=1 width=96) (actual time=0.063..0.118 rows=1 loops=1)
   Filter: (data @> '{"first_name": "John"}'::jsonb)
   Rows Removed by Filter: 598
 Planning Time: 1.109 ms
 Execution Time: 0.128 ms
(5 rows)
```

Without an index, PostgreSQL reads all 599 rows via `Seq Scan` (`0.128 ms`, throwing away 598 rows).

#### Step 2: Default GIN Index (jsonb_ops)

Add a default `GIN` index (`jsonb_ops`):

```sql
CREATE INDEX customer_json_index
ON customer_json USING GIN (data);

EXPLAIN ANALYZE
SELECT
    data ->> 'first_name' AS first_name,
    data ->> 'last_name'  AS last_name,
    data ->> 'phone'      AS phone
FROM
    customer_json
WHERE
    data @> '{"first_name": "John"}';
```

**Output:**

```text
                                                         QUERY PLAN
-----------------------------------------------------------------------------------------------------------------------------
 Bitmap Heap Scan on customer_json  (cost=21.51..25.53 rows=1 width=96) (actual time=0.024..0.024 rows=1 loops=1)
   Recheck Cond: (data @> '{"first_name": "John"}'::jsonb)
   Heap Blocks: exact=1
   ->  Bitmap Index Scan on customer_json_index  (cost=0.00..21.51 rows=1 width=0) (actual time=0.014..0.014 rows=1 loops=1)
         Index Cond: (data @> '{"first_name": "John"}'::jsonb)
 Planning Time: 0.164 ms
 Execution Time: 0.045 ms
(7 rows)
```

Because `jsonb_ops` indexes keys individually, it **also** accelerates key-existence queries (`?`):

```sql
-- Also uses customer_json_index (only works with jsonb_ops, NOT jsonb_path_ops!):
SELECT count(*) FROM customer_json WHERE data ? 'phone';
```

#### Step 3: Faster, Smaller Containment with jsonb_path_ops

If you only run containment (`@>`) or JSONPath (`@?`, `@@`) queries, `jsonb_path_ops` shrinks the index and speeds up lookups:

```sql
DROP INDEX customer_json_index;

CREATE INDEX customer_json_index
ON customer_json USING GIN (data jsonb_path_ops);

EXPLAIN ANALYZE
SELECT
    data ->> 'first_name' AS first_name,
    data ->> 'last_name'  AS last_name,
    data ->> 'phone'      AS phone
FROM
    customer_json
WHERE
    data @> '{"first_name": "John"}';
```

**Output:**

```text
                                                         QUERY PLAN
-----------------------------------------------------------------------------------------------------------------------------
 Bitmap Heap Scan on customer_json  (cost=12.82..16.84 rows=1 width=96) (actual time=0.014..0.015 rows=1 loops=1)
   Recheck Cond: (data @> '{"first_name": "John"}'::jsonb)
   Heap Blocks: exact=1
   ->  Bitmap Index Scan on customer_json_index  (cost=0.00..12.82 rows=1 width=0) (actual time=0.008..0.008 rows=1 loops=1)
         Index Cond: (data @> '{"first_name": "John"}'::jsonb)
 Planning Time: 0.120 ms
 Execution Time: 0.034 ms
(7 rows)
```

Estimated cost dropped (`12.82..16.84` vs `21.51..25.53`) and execution dropped to **`0.034 ms`**.

#### Step 4: The Text-Extraction Trap (Arrow vs. Containment)

Watch out for the **#1 beginner mistake with JSONB indexes**: writing `data ->> 'key' = 'value'` when you have a `GIN` index!

```sql
EXPLAIN ANALYZE
SELECT * FROM customer_json
WHERE data ->> 'first_name' = 'John';
```

**Output:**

```text
                                                QUERY PLAN
----------------------------------------------------------------------------------------------------------
 Seq Scan on customer_json  (cost=0.00..32.98 rows=3 width=275) (actual time=0.161..0.284 rows=1 loops=1)
   Filter: ((data ->> 'first_name'::text) = 'John'::text)
   Rows Removed by Filter: 598
 Planning Time: 0.085 ms
 Execution Time: 0.298 ms
(5 rows)
```

**Why did PostgreSQL ignore `customer_json_index`?**

```text
┌─────────────────────────────────────────────────────────────────────────┐
│ WHY data ->> 'first_name' = 'John' FELL BACK TO SEQ SCAN                │
├─────────────────────────────────────────────────────────────────────────┤
│  1. `->>` extracts a plain TEXT value ('John').                         │
│  2. `=` compares TEXT to TEXT.                                          │
│  3. Your GIN index only indexes JSONB operators (@>, @?, @@).           │
│                                                                         │
│  HOW TO FIX IT:                                                         │
│   • Fix A (Best for GIN): Rewrite filter with containment `@>`:         │
│       WHERE data @> '{"first_name": "John"}'                            │
│   • Fix B (If keeping `->> =`): Add a B-Tree expression index instead:  │
│       CREATE INDEX idx_fname ON customer_json ((data ->> 'first_name'));│
└─────────────────────────────────────────────────────────────────────────┘
```

#### Step 5: Indexing a Specific Field Inside JSONB

If your `JSONB` object has 40 keys and queries only ever filter one field (`first_name`), indexing the whole column wastes space. Index just `(data -> 'first_name')` instead:

```sql
DROP INDEX customer_json_index;

-- Single arrow `->` keeps the extracted field as JSONB for GIN:
CREATE INDEX customer_json_index
ON customer_json USING GIN ((data -> 'first_name'));

-- Note the JSON double quotes around '"John"' inside the single-quoted JSONB literal:
EXPLAIN ANALYZE
SELECT
    data ->> 'first_name' AS first_name,
    data ->> 'last_name'  AS last_name,
    data ->> 'phone'      AS phone
FROM
    customer_json
WHERE
    data -> 'first_name' @> '"John"';
```

**Output:**

```text
                                                         QUERY PLAN
----------------------------------------------------------------------------------------------------------------------------
 Bitmap Heap Scan on customer_json  (cost=8.58..23.72 rows=6 width=96) (actual time=0.031..0.032 rows=1 loops=1)
   Recheck Cond: ((data -> 'first_name'::text) @> '"John"'::jsonb)
   Heap Blocks: exact=1
   ->  Bitmap Index Scan on customer_json_index  (cost=0.00..8.58 rows=6 width=0) (actual time=0.015..0.015 rows=1 loops=1)
         Index Cond: ((data -> 'first_name'::text) @> '"John"'::jsonb)
 Planning Time: 0.167 ms
 Execution Time: 0.133 ms
(7 rows)
```

### JSONB Indexing Quick Decision Guide

| Query Pattern You Need                                                     | Recommended Index                | Example `CREATE INDEX`                                     |
| :------------------------------------------------------------------------- | :------------------------------- | :--------------------------------------------------------- |
| Key existence (`?`, `?\|`, `?&`) + containment (`@>`)                      | Default **GIN** (`jsonb_ops`)    | `CREATE INDEX idx ON tbl USING GIN (data);`                |
| Containment / JSONPath (`@>`, `@?`, `@@`) only (smaller & faster)          | **GIN** with `jsonb_path_ops`    | `CREATE INDEX idx ON tbl USING GIN (data jsonb_path_ops);` |
| Containment inside **one** nested object/field only                        | Field-scoped **GIN** expression  | `CREATE INDEX idx ON tbl USING GIN ((data -> 'field'));`   |
| Exact equality, `>`, `<`, or `ORDER BY` on an extracted text field         | **B-Tree** expression index      | `CREATE INDEX idx ON tbl ((data ->> 'field'));`            |

---

## 6. BRIN Indexes (Massive Chronological Tables)

**BRIN (Block Range Index)** is built for huge tables (10M to billions of rows) where new rows are appended in sorted order—like server logs, IoT sensor readings, or immutable audit trails.

### Analogy and How Block Ranges Work

> **Analogy:** _Labels on the outside of warehouse storage drawers._
>
> Instead of maintaining an index card for every single paper receipt inside, you stick one label on the outside of each drawer: _"Drawer 1: Jan 1 – Jan 31"_, _"Drawer 2: Feb 1 – Feb 28"_.
> Looking up Feb 14? You skip Drawer 1 completely and only flip through Drawer 2.

Instead of tracking every row, a BRIN index groups every **128 consecutive disk pages** (~1 MB of table data by default) into one **block range** and stores just two numbers per range: **`MIN` value** and **`MAX` value**.

```text
┌─────────────────────────────────────────────────────────────────────────┐
│                  BRIN INDEX DISK BLOCK RANGE STRUCTURE                  │
├─────────────────────────────────────────────────────────────────────────┤
│  TABLE ON DISK (10,000,000 Rows inserted chronologically):              │
│   [ Pages 0–127   ] ──► Rows saved in Jan 2024                          │
│   [ Pages 128–255 ] ──► Rows saved in Feb 2024                          │
│   [ Pages 256–383 ] ──► Rows saved in Mar 2024                          │
│                                                                         │
│  BRIN SUMMARY TABLE (~64 KB total!):                                    │
│  ┌──────────────────┬──────────────────────────┬─────────────────────┐  │
│  │ BLOCK RANGE      │ MIN VALUE                │ MAX VALUE           │  │
│  ├──────────────────┼──────────────────────────┼─────────────────────┤  │
│  │ Pages 0–127      │ 2024-01-01 00:00:00      │ 2024-01-31 23:59:59 │  │
│  │ Pages 128–255    │ 2024-02-01 00:00:00      │ 2024-02-28 23:59:59 │  │
│  │ Pages 256–383    │ 2024-03-01 00:00:00      │ 2024-03-31 23:59:59 │  │
│  └──────────────────┴──────────────────────────┴─────────────────────┘  │
│                                                                         │
│  Query: WHERE created_at BETWEEN '2024-03-10' AND '2024-03-15'          │
│  BRIN skips Pages 0–255 entirely and only reads Pages 256–383!          │
└─────────────────────────────────────────────────────────────────────────┘
```

### Supported Operators

- Equality & range comparisons (`=`, `<`, `<=`, `>`, `>=`, `BETWEEN`) on values that match physical disk order.

### Practical Examples (Disk Size and Range Scan)

Create an append-only `audit_logs` table with 1,000,000 timestamped rows:

```sql
CREATE TABLE audit_logs (
    id BIGINT GENERATED ALWAYS AS IDENTITY,
    service_name TEXT NOT NULL,
    log_message TEXT NOT NULL,
    created_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP
);

INSERT INTO audit_logs (service_name, log_message, created_at)
SELECT
    'auth_service',
    'User authenticated session_' || seq,
    TIMESTAMPTZ '2024-01-01 00:00:00' + (seq || ' seconds')::interval
FROM generate_series(1, 1000000) AS seq;

CREATE INDEX idx_audit_logs_brin_created_at ON audit_logs USING brin (created_at);
```

#### Comparing Storage Size: B-Tree vs. BRIN

```sql
CREATE INDEX idx_audit_logs_btree_created_at ON audit_logs USING btree (created_at);

SELECT
    pg_size_pretty(pg_relation_size('idx_audit_logs_btree_created_at')) AS btree_size,
    pg_size_pretty(pg_relation_size('idx_audit_logs_brin_created_at'))  AS brin_size;
```

**Output:**

```text
 btree_size | brin_size
------------+-----------
 21 MB      | 64 kB
(1 row)
```

On 1,000,000 rows, BRIN is **over 300x smaller** (`64 kB` vs `21 MB`)—tiny enough to stay in RAM effortlessly.

#### Date Range Query and Recheck Rows

```sql
EXPLAIN ANALYZE
SELECT count(*)
FROM audit_logs
WHERE created_at BETWEEN '2024-01-05 00:00:00' AND '2024-01-05 23:59:59';
```

**Output:**

```text
Aggregate  (cost=1240.50..1240.51 rows=1 width=8) (actual time=3.120..3.121 rows=1 loops=1)
  ->  Bitmap Heap Scan on audit_logs  (cost=24.50..1218.00 rows=9000 width=0) (actual time=0.245..2.450 rows=86400 loops=1)
        Recheck Cond: ((created_at >= '2024-01-05 00:00:00+00'::timestamptz) AND (created_at <= '2024-01-05 23:59:59+00'::timestamptz))
        Rows Removed by Index Recheck: 1200
        ->  Bitmap Index Scan on idx_audit_logs_brin_created_at  (cost=0.00..22.25 rows=9000 width=0) (actual time=0.210..0.210 rows=128 loops=1)
              Index Cond: ((created_at >= '2024-01-05 00:00:00+00'::timestamptz) AND (created_at <= '2024-01-05 23:59:59+00'::timestamptz))
Execution Time: 3.205 ms
```

- **What does `Rows Removed by Index Recheck: 1200` mean?** Because BRIN points to _whole 128-page blocks_, the boundary block at the start and end of Jan 5 also contained 1,200 rows from late Jan 4 / early Jan 6. Postgres scanned that matching block and quietly discarded those extra 1,200 rows during the recheck.

### When to Choose (and Avoid) BRIN

- **Choose BRIN when:** The table is massive (10M+ rows) AND new rows are physically appended in order (auto-incrementing `id`, chronological `created_at` logs, metrics).
- **Avoid BRIN when:** Rows are frequently updated, deleted, or inserted with random timestamps—every block range's `MIN..MAX` widens to overlap everything, making BRIN useless.

---

## Special Indexing Strategies

Beyond choosing _which_ index type (`btree`, `gin`, `gist`, `brin`), PostgreSQL lets you customize **which columns**, **which rows**, and **what formulas** get indexed.

### 1. Multicolumn (Composite) Indexes and the Leftmost Rule

You can index multiple columns together in one B-Tree (`(col_a, col_b)`). Column order matters enormously.

> **Analogy:** _A phone book sorted by `(Last Name, First Name)`._
>
> Finding `"Smith, Alice"` is instant. Finding everyone named `"Smith"` (just the first column) is also instant.
> Finding everyone whose _first_ name is `"Alice"` fails—all the Alices are scattered under Adams, Baker, Clark, and Smith!

```text
┌─────────────────────────────────────────────────────────────────────────┐
│                 THE LEADING COLUMN RULE (LEFT-TO-RIGHT)                 │
├─────────────────────────────────────────────────────────────────────────┤
│  Index defined on: (tenant_id, created_at DESC)                         │
│                                                                         │
│  Query 1: WHERE tenant_id = 10 AND created_at >= '2024-01-01'  ──► ✅   │
│  Query 2: WHERE tenant_id = 10                                 ──► ✅   │
│  Query 3: WHERE created_at >= '2024-01-01' (no tenant_id!)     ──► ❌   │
│           (B-Tree cannot skip column #1 ──► falls back to Seq Scan)     │
│                                                                         │
│  Column Order Rule: Put EQUALITY (=) columns FIRST, RANGE (>, <) LAST!  │
└─────────────────────────────────────────────────────────────────────────┘
```

```sql
CREATE TABLE orders (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    tenant_id BIGINT NOT NULL,
    customer_id BIGINT NOT NULL,
    status TEXT NOT NULL,
    total_amount NUMERIC(10,2) NOT NULL,
    created_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_tenant_orders ON orders (tenant_id, created_at DESC);

-- Uses BOTH columns in idx_tenant_orders:
EXPLAIN ANALYZE
SELECT * FROM orders WHERE tenant_id = 10 AND created_at >= '2024-01-01';
```

**Output (both columns match):**

```text
Index Scan using idx_tenant_orders on orders  (cost=0.29..12.45 rows=42 width=48) (actual time=0.025..0.041 rows=42 loops=1)
  Index Cond: ((tenant_id = 10) AND (created_at >= '2024-01-01 00:00:00+00'::timestamptz))
Execution Time: 0.058 ms
```

```sql
-- Skips the first column (`tenant_id`), so idx_tenant_orders CANNOT be scanned efficiently:
EXPLAIN ANALYZE
SELECT * FROM orders WHERE created_at >= '2024-01-01';
```

**Output (skipped leading column):**

```text
Seq Scan on orders  (cost=0.00..285.00 rows=4200 width=48) (actual time=0.018..4.820 rows=4200 loops=1)
  Filter: (created_at >= '2024-01-01 00:00:00+00'::timestamptz)
Execution Time: 5.140 ms
```

### 2. Partial Indexes (Index Only the Rows You Query)

A **partial index** adds a `WHERE` filter directly inside `CREATE INDEX`, indexing only the slice of rows you actually query.

> **Analogy:** _A VIP guest list instead of printing all 80,000 stadium ticket holders._
>
> If 99% of your orders are `'COMPLETED'` and your job queue only polls for the 1% that are `'PENDING'`, why index all 99% of finished orders?

```text
┌─────────────────────────────────────────────────────────────────────────┐
│                             PARTIAL INDEX                               │
├─────────────────────────────────────────────────────────────────────────┤
│  orders table: 10,000,000 rows                                          │
│   ├── 9,900,000 rows: status = 'COMPLETED'  (0 bytes in partial index!) │
│   └──   100,000 rows: status = 'PENDING'    (Indexed in tiny B-Tree)    │
└─────────────────────────────────────────────────────────────────────────┘
```

```sql
-- Index ONLY pending orders:
CREATE INDEX idx_orders_pending
ON orders (customer_id)
WHERE status = 'PENDING';

-- Uses idx_orders_pending (query proves status = 'PENDING'):
EXPLAIN ANALYZE
SELECT * FROM orders WHERE customer_id = 500 AND status = 'PENDING';
```

**Output:**

```text
Index Scan using idx_orders_pending on orders  (cost=0.14..8.16 rows=1 width=48) (actual time=0.018..0.019 rows=1 loops=1)
  Index Cond: (customer_id = 500)
Execution Time: 0.031 ms
```

```sql
-- Query asks for COMPLETED, which is NOT inside the partial index:
EXPLAIN ANALYZE
SELECT * FROM orders WHERE customer_id = 500 AND status = 'COMPLETED';
```

**Output:**

```text
Seq Scan on orders  (cost=0.00..285.00 rows=12 width=48) (actual time=0.045..4.110 rows=12 loops=1)
  Filter: ((customer_id = 500) AND (status = 'COMPLETED'::text))
Execution Time: 4.215 ms
```

- **Benefits:** Huge disk/RAM savings (often 90%+ smaller) and **zero index write cost** when inserting or updating `'COMPLETED'` orders. Just remember that queries **must** include matching filter conditions (`WHERE status = 'PENDING'`) so Postgres knows it is safe to use the partial index.

### 3. Expression (Functional) Indexes (Index Computed Values)

Normally an index stores raw column values (`last_name`). An **index on an expression** (also called a **functional index**) computes a formula or function (`LOWER(last_name)`, `DATE_TRUNC('day', created_at)`, or `price * quantity`) and stores that computed result inside the index tree.

> **Analogy:** _A pre-lowercased phone book._
>
> A regular index is sorted by exact mixed-case spelling (`'Purdy'` under capital `P`). If a user searches case-insensitively (`WHERE LOWER(last_name) = 'purdy'`), Postgres cannot jump straight into the regular index and has to scan every row calling `LOWER()` on the fly—unless you build an index specifically on `LOWER(last_name)`.

```text
Regular Index (idx_last_name)          Expression Index (idx_ic_last_name)
Stores RAW column values               Stores COMPUTED expression results
┌───────────────────────────────┐      ┌───────────────────────────────┐
│ 'Purdy'  ──► Row 333          │      │ 'purdy'  ──► Row 333          │
│ 'Smith'  ──► Row 104          │      │ 'smith'  ──► Row 104          │
│ 'purdy'  ──► (not here!)      │      │                               │
└───────────────────────────────┘      └───────────────────────────────┘
       ▲                                      ▲
       │ WHERE last_name = 'Purdy'            │ WHERE LOWER(last_name) = 'purdy'
       │ Uses regular index!                  │ Uses expression index!
       │
       ✗ WHERE LOWER(last_name) = 'purdy'
         Mixed casing could sit anywhere ──► Falls back to Seq Scan!
```

Let's see this play out step by step on a `customer` table that already has a regular B-Tree index (`idx_last_name`) on `last_name`.

#### Step 1: Regular Index Works on Raw Column Lookups

```sql
EXPLAIN ANALYZE
SELECT customer_id, first_name, last_name
FROM customer
WHERE last_name = 'Purdy';
```

**Output:**

```text
                                  QUERY PLAN
-------------------------------------------------------------------------------
 Index Scan using idx_last_name on customer  (cost=0.28..8.29 rows=1 width=17)
   Index Cond: ((last_name)::text = 'Purdy'::text)
(2 rows)
```

Matching the raw column directly uses `idx_last_name` cleanly (`333 | Andrew | Purdy`).

#### Step 2: Wrapping the Column in LOWER() Breaks the Regular Index

```sql
EXPLAIN
SELECT customer_id, first_name, last_name
FROM customer
WHERE LOWER(last_name) = 'purdy';
```

**Output:**

```text
                        QUERY PLAN
----------------------------------------------------------
 Seq Scan on customer  (cost=0.00..17.98 rows=3 width=17)
   Filter: (lower((last_name)::text) = 'purdy'::text)
(2 rows)
```

Once `last_name` is wrapped inside `LOWER(...)`, `idx_last_name` is useless—PostgreSQL falls back to a full **`Seq Scan`**.

#### Step 3: Create and Verify the Expression Index

Create an index directly on `LOWER(last_name)`:

```sql
CREATE INDEX idx_ic_last_name
ON customer (LOWER(last_name));

EXPLAIN
SELECT customer_id, first_name, last_name
FROM customer
WHERE LOWER(last_name) = 'purdy';
```

**Output:**

```text
                                  QUERY PLAN
-------------------------------------------------------------------------------
 Bitmap Heap Scan on customer  (cost=4.30..11.15 rows=3 width=17)
   Recheck Cond: (lower((last_name)::text) = 'purdy'::text)
   ->  Bitmap Index Scan on idx_ic_last_name  (cost=0.00..4.30 rows=3 width=0)
         Index Cond: (lower((last_name)::text) = 'purdy'::text)
(4 rows)
```

PostgreSQL immediately picks **`Bitmap Index Scan on idx_ic_last_name`**, avoiding the sequential scan. (The same index also accelerates `ORDER BY LOWER(last_name)` sorting queries.)

#### Common Rules and Pitfalls for Expression Indexes

| Pitfall / Rule                 | What Goes Wrong                                                                                           | How to Handle It                                                                                                        |
| :----------------------------- | :-------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------------- |
| **Expression must match query** | Indexing `LOWER(last_name)` does **not** help `WHERE UPPER(last_name) = 'PURDY'`                          | Write your `WHERE` / `ORDER BY` with the **exact same expression** used in `CREATE INDEX`                               |
| **Missing double parentheses** | `CREATE INDEX idx ON items (price * qty);` fails with a syntax error                                      | Wrap operator/math expressions in extra parens: `((price * qty))`                                                       |
| **Volatile functions fail**    | Functions whose answer changes over time (`NOW()`, `RANDOM()`) cannot be indexed                          | Only **`IMMUTABLE`** expressions (same input always gives same output, e.g., `LOWER()`, `price * qty`) are allowed      |
| **Write amplification**        | Heavy `INSERT` / `UPDATE` tables slow down because Postgres recomputes the expression on every row change | Add expression indexes only when fast reads outweigh bulk write speed                                                   |

```sql
-- Example with math/operator formula (note double parentheses):
CREATE INDEX idx_line_total ON order_items ((price * quantity));
```

---

## When NOT to Add an Index (5 Common Mistakes)

Indexes are **not free**. Before adding an index, weigh its benefits against these three hidden costs:

```text
┌─────────────────────────────────────────────────────────────────────────┐
│                          THE COST OF AN INDEX                           │
├─────────────────────────────────────────────────────────────────────────┤
│  1. Slower Writes (Write Amplification): Every INSERT, UPDATE, or       │
│     DELETE must also update and write logs for EVERY index on the table.│
│  2. Less RAM for Hot Data: Unused indexes compete for space inside      │
│     PostgreSQL's memory cache (shared_buffers).                         │
│  3. Extra Disk Space: On multi-index tables, indexes often take more    │
│     disk space than the table itself!                                   │
└─────────────────────────────────────────────────────────────────────────┘
```

### 1. Small Tables (Under a Few Thousand Rows)

If a table only has 200 rows, the entire table fits in just 1 or 2 disk pages. Reading 2 pages straight through (`Seq Scan`) takes less disk work than opening a root index page, leaf index page, and then jumping to a heap page—so **PostgreSQL ignores the index anyway**.

```sql
CREATE TABLE app_countries (
    code CHAR(2) PRIMARY KEY,
    name TEXT NOT NULL
); -- Suppose ~195 rows (~2 disk pages)

CREATE INDEX idx_countries_name ON app_countries (name);

EXPLAIN ANALYZE
SELECT * FROM app_countries WHERE name = 'Japan';
```

**Output:**

```text
Seq Scan on app_countries  (cost=0.00..3.44 rows=1 width=18) (actual time=0.015..0.024 rows=1 loops=1)
  Filter: (name = 'Japan'::text)
  Rows Removed by Filter: 194
Execution Time: 0.036 ms
-- idx_countries_name was ignored because Seq Scan is faster!
```

### 2. Low-Cardinality Columns (Few Distinct Values)

**Cardinality** simply means "how many different distinct values a column has." A boolean column (`is_active`: 50% `true`, 50% `false`) has **very low cardinality**. Fetching 50% of a table through an index would visit almost every heap page repeatedly via random I/O, so Postgres picks a clean linear `Seq Scan` instead.

```sql
CREATE INDEX idx_users_is_active ON users (is_active); -- 50% true, 50% false

EXPLAIN ANALYZE
SELECT id, username FROM users WHERE is_active = true;
```

**Output:**

```text
Seq Scan on users  (cost=0.00..1850.00 rows=50000 width=24) (actual time=0.018..14.200 rows=50000 loops=1)
  Filter: is_active
  Rows Removed by Filter: 50000
Execution Time: 16.850 ms
-- Planner skips idx_users_is_active because 50% of rows match!
```

_(Exception: If 99% of rows are `true` and you only query the rare 1% `false`, use a **Partial Index** `WHERE is_active = false`.)_

### 3. Write-Heavy Ingestion Tables with Rare Reads

Clickstream logs or event buffers receive thousands of `INSERT`s per second while being queried maybe once a night. Every extra index forces PostgreSQL to update another tree and write extra entries to its **WAL (Write-Ahead Log, Postgres's crash-recovery journal)** on every single row inserted:

```sql
CREATE TABLE clickstream_events (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    user_id BIGINT,
    page_url TEXT,
    referrer TEXT,
    created_at TIMESTAMPTZ DEFAULT now()
);

-- Anti-pattern: Adding 4 speculative indexes to an ingest-heavy table
CREATE INDEX idx_click_user ON clickstream_events (user_id);
CREATE INDEX idx_click_url  ON clickstream_events (page_url);
CREATE INDEX idx_click_ref  ON clickstream_events (referrer);
CREATE INDEX idx_click_time ON clickstream_events (created_at);

-- Result on bulk insert of 100,000 rows:
-- With 0 extra indexes: ~180 ms
-- With 4 extra B-Tree indexes: ~920 ms (5x slower inserts + 4x WAL write volume!)
```

### 4. Columns Only Used in SELECT (Never in WHERE, JOIN, or ORDER BY)

Indexes only help **locate, join, or sort rows** (`WHERE`, `JOIN ON`, `ORDER BY`, `GROUP BY`). Adding an index on `bio` just because your query runs `SELECT username, bio WHERE username = ...` wastes 100% of its disk and write cost:

```sql
CREATE INDEX idx_users_bio ON users (bio); -- Never appears in WHERE or ORDER BY!

EXPLAIN ANALYZE
SELECT username, bio FROM users WHERE username = 'user_4200';
```

**Output:**

```text
Index Scan using idx_users_username on users  (cost=0.29..8.30 rows=1 width=120) (actual time=0.031..0.032 rows=1 loops=1)
  Index Cond: ((username)::text = 'user_4200'::text)
-- idx_users_bio is untouched; `bio` is read directly from the heap page!
```

_(Note: If you intentionally want to skip reading the table heap altogether for an "Index-Only Scan," use `CREATE INDEX ... ON users (username) INCLUDE (bio);` rather than indexing `bio` on its own.)_

### 5. Redundant Duplicate Prefix Indexes

Remember the **Leftmost Rule**: a composite index on `(tenant_id, created_at)` is already sorted by `tenant_id` first, so it already handles `WHERE tenant_id = 10`. Creating a second standalone index on `(tenant_id)` doubles RAM and write overhead for nothing.

```sql
-- Existing composite index already handles tenant_id lookups:
CREATE INDEX idx_orders_tenant_created ON orders (tenant_id, created_at);

-- Redundant waste (drop this!):
CREATE INDEX idx_orders_tenant_only ON orders (tenant_id);

-- Check unused indexes with `idx_scan = 0`:
SELECT indexrelname, idx_scan, pg_size_pretty(pg_relation_size(indexrelid)) AS size
FROM pg_stat_user_indexes
WHERE relname = 'orders';
```

**Output:**

```text
       indexrelname        | idx_scan |  size
---------------------------+----------+--------
 idx_orders_tenant_created |   142890 | 42 MB
 idx_orders_tenant_only    |        0 | 21 MB   <-- Pure waste!
```

---

## Choosing the Right Index

### Index Decision Flowchart

```text
┌─────────────────────────────────────────────────────────────────────────┐
│                       WHICH INDEX SHOULD I USE?                         │
└─────────────────────────────────────────────────────────────────────────┘

  What kind of data & query do you have?
         │
         ├──► Huge table (10M+ rows) appended chronologically (logs/metrics)?
         │        └──► BRIN Index  (Tiny ~64 KB min/max block summary)
         │
         ├──► Arrays (TEXT[]), JSONB documents, or Full-Text search?
         │        ├── Key checks (?, ?|) or mixed JSONB? ──► GIN (default)
         │        └── Strict JSONB @> / @? containment?  ──► GIN (jsonb_path_ops)
         │
         ├──► GPS / maps, date range overlaps (&&), IP subnets, or `ILIKE '%x%'`?
         │        └──► GiST Index  (Bounding boxes, k-NN `<->`, `EXCLUDE`)
         │
         └──► Standard numbers, dates, IDs, strings, foreign keys?
                  ├── Long string + ONLY exact `=` (no sorting/ranges)?
                  │       └──► Hash Index  (Small 4-byte hash bucket)
                  ├── Only query a small subset (e.g. `status = 'PENDING'`)?
                  │       └──► Partial B-Tree  (`WHERE ...`)
                  ├── Filter wraps column in formula/function (`LOWER(col)`)?
                  │       └──► Expression B-Tree  (`(LOWER(col))`)
                  └── General lookups, ranges (`<`, `>`, `BETWEEN`), `ORDER BY`?
                          └──► Standard B-Tree  (Default choice 95% of the time!)
```

### Master Index Comparison Table

| Index Type     | How It Organizes Data                 | Supported Operators                                                 | Best Use Cases                                                       | Main Trade-Off                                           |
| :------------- | :------------------------------------ | :------------------------------------------------------------------ | :------------------------------------------------------------------- | :------------------------------------------------------- |
| **B-Tree**     | Balanced sorted tree                  | `=`, `<`, `<=`, `>`, `>=`, `BETWEEN`, `LIKE 'abc%'`, `ORDER BY`     | Primary keys, foreign keys, dates, names, general filtering          | Larger than BRIN; cannot index JSONB internals           |
| **Hash**       | 32-bit hash buckets                   | `=` only                                                            | Long URLs, tokens, hashes with strict equality lookups               | No ranges, no `ORDER BY`, no `UNIQUE`, single-column only |
| **GiST**       | Nested bounding boxes / signatures    | `&&`, `@>`, `<@`, `<->` (k-NN), `<<=`, `ILIKE '%x%'` (`pg_trgm`)    | Maps/GIS, calendar overlaps, double-booking prevention, IPs          | Slower build/updates than B-Tree                         |
| **GIN**        | Inverted list (`element -> rows`)     | `@>`, `<@`, `&&`, `?`, `?\|`, `?&`, `@@`, `@?`                      | `JSONB` documents, tag `ARRAY`s, Full-Text Search (`tsvector`)       | Slower writes (multiple entries updated per row)         |
| **BRIN**       | Block range `MIN` / `MAX`             | `=`, `<`, `<=`, `>`, `>=`, `BETWEEN`                                | Giant append-only tables (10M+ rows) sorted on disk                  | Useless if rows are randomly updated or unordered        |
| **Partial**    | Filtered B-Tree                       | Same as underlying type                                             | Skewed tables (99% done, only query 1% `PENDING`)                    | Only speeds up queries matching the `WHERE` condition    |
| **Expression** | Computed B-Tree                       | Same as underlying type                                             | Case-insensitive `LOWER()`, math formulas, `data ->> 'key'`          | Extra CPU on writes; function must be `IMMUTABLE`        |

---

## Index Management: Inspecting, Dropping, and Rebuilding Indexes

Creating an index is not "set it and forget it." Over an app's lifetime, you regularly need three maintenance skills:

```text
┌─────────────────────────────────────────────────────────────────────────┐
│                        THE INDEX LIFECYCLE                              │
└─────────────────────────────────────────────────────────────────────────┘

    [ 1. INSPECT ]                [ 2. PRUNE ]                [ 3. REBUILD ]
   pg_indexes / \d                DROP INDEX                  REINDEX
          │                            │                           │
          ▼                            ▼                           ▼
  "What indexes exist?"      "Is this index unused      "Is this index bloated,
  "What is their SQL?"        or slowing down writes?"   broken, or INVALID?"
```

### 1. Listing Indexes with the pg_indexes SQL View

Unlike MySQL, **PostgreSQL does not have a `SHOW INDEXES` command.** Instead, you query the built-in **`pg_indexes`** view from any SQL client (app code, DBeaver, pgAdmin, or `psql`).

It has **5 columns**:

| Column       | What It Shows                             | Why You Need It                                                     |
| :----------- | :---------------------------------------- | :------------------------------------------------------------------ |
| `schemaname` | Schema owning the table (usually `public`) | Filter out internal `pg_catalog` / `pg_toast` system indexes        |
| `tablename`  | Table the index belongs to                | Group or filter indexes per table                                   |
| `indexname`  | Index name (e.g. `customer_pkey`)         | Needed for `DROP INDEX` or `REINDEX`                                |
| `tablespace` | Disk tablespace (`NULL` = database default) | Check where index files live on storage                             |
| `indexdef`   | Full `CREATE INDEX ...` SQL statement     | See index type (`btree`, `gin`), columns, `UNIQUE`, or `WHERE` filter |

**Example A: List all indexes in the `public` schema (all 5 columns)**

```sql
SELECT
    schemaname,
    tablename,
    indexname,
    tablespace,
    indexdef
FROM
    pg_indexes
WHERE
    schemaname = 'public'
ORDER BY
    tablename,
    indexname;
```

**Output:**

```text
 schemaname | tablename |      indexname       | tablespace |                                  indexdef
------------+-----------+----------------------+------------+-----------------------------------------------------------------------------
 public     | actor     | actor_pkey           |            | CREATE UNIQUE INDEX actor_pkey ON public.actor USING btree (actor_id)
 public     | actor     | idx_actor_last_name  |            | CREATE INDEX idx_actor_last_name ON public.actor USING btree (last_name)
 public     | customer  | customer_pkey        |            | CREATE UNIQUE INDEX customer_pkey ON public.customer USING btree (customer_id)
 public     | customer  | idx_fk_address_id    |            | CREATE INDEX idx_fk_address_id ON public.customer USING btree (address_id)
 public     | customer  | idx_fk_store_id      |            | CREATE INDEX idx_fk_store_id ON public.customer USING btree (store_id)
 public     | customer  | idx_last_name        |            | CREATE INDEX idx_last_name ON public.customer USING btree (last_name)
```

**Example B: Filter indexes for one table (`customer`)**

```sql
SELECT indexname, indexdef
FROM pg_indexes
WHERE schemaname = 'public'
  AND tablename = 'customer';
```

**Output:**

```text
     indexname     |                                  indexdef
-------------------+-----------------------------------------------------------------------------
 customer_pkey     | CREATE UNIQUE INDEX customer_pkey ON public.customer USING btree (customer_id)
 idx_fk_store_id   | CREATE INDEX idx_fk_store_id ON public.customer USING btree (store_id)
 idx_fk_address_id | CREATE INDEX idx_fk_address_id ON public.customer USING btree (address_id)
 idx_last_name     | CREATE INDEX idx_last_name ON public.customer USING btree (last_name)
```

**Example C: Find indexes across tables starting with `'c'` (`LIKE 'c%'`)**

```sql
SELECT tablename, indexname, indexdef
FROM pg_indexes
WHERE schemaname = 'public'
  AND tablename LIKE 'c%'
ORDER BY tablename, indexname;
```

**Output:**

```text
 tablename |      indexname      |                                  indexdef
-----------+---------------------+-----------------------------------------------------------------------------
 category  | category_pkey       | CREATE UNIQUE INDEX category_pkey ON public.category USING btree (category_id)
 city      | city_pkey           | CREATE UNIQUE INDEX city_pkey ON public.city USING btree (city_id)
 city      | idx_fk_country_id   | CREATE INDEX idx_fk_country_id ON public.city USING btree (country_id)
 country   | country_pkey        | CREATE UNIQUE INDEX country_pkey ON public.country USING btree (country_id)
 customer  | customer_pkey       | CREATE UNIQUE INDEX customer_pkey ON public.customer USING btree (customer_id)
 customer  | idx_fk_address_id   | CREATE INDEX idx_fk_address_id ON public.customer USING btree (address_id)
 customer  | idx_fk_store_id     | CREATE INDEX idx_fk_store_id ON public.customer USING btree (store_id)
 customer  | idx_last_name       | CREATE INDEX idx_last_name ON public.customer USING btree (last_name)
```

### 2. Quick Inspection in psql Using Meta-Commands

When you are inside the `psql` CLI, `\d customer` gives you columns, indexes, foreign keys, and triggers in one shot:

```text
\d customer
```

**Output:**

```text
                                             Table "public.customer"
   Column    |            Type             | Collation | Nullable |                   Default
-------------+-----------------------------+-----------+----------+----------------------------------------------
 customer_id | integer                     |           | not null | nextval('customer_customer_id_seq'::regclass)
 store_id    | smallint                    |           | not null |
 first_name  | character varying(45)       |           | not null |
 last_name   | character varying(45)       |           | not null |
 email       | character varying(50)       |           |          |
 address_id  | smallint                    |           | not null |
 activebool  | boolean                     |           | not null | true
 create_date | date                        |           | not null | ('now'::text)::date
 last_update | timestamp without time zone |           |          | now()
 active      | integer                     |           |          |
Indexes:
    "customer_pkey" PRIMARY KEY, btree (customer_id)
    "idx_fk_address_id" btree (address_id)
    "idx_fk_store_id" btree (store_id)
    "idx_last_name" btree (last_name)
Foreign-key constraints:
    "customer_address_id_fkey" FOREIGN KEY (address_id) REFERENCES address(address_id) ON UPDATE CASCADE ON DELETE RESTRICT
    "customer_store_id_fkey" FOREIGN KEY (store_id) REFERENCES store(store_id) ON UPDATE CASCADE ON DELETE RESTRICT
Referenced by:
    TABLE "payment" CONSTRAINT "payment_customer_id_fkey" FOREIGN KEY (customer_id) REFERENCES customer(customer_id) ON UPDATE CASCADE ON DELETE RESTRICT
    TABLE "rental" CONSTRAINT "rental_customer_id_fkey" FOREIGN KEY (customer_id) REFERENCES customer(customer_id) ON UPDATE CASCADE ON DELETE RESTRICT
Triggers:
    last_updated BEFORE UPDATE ON customer FOR EACH ROW EXECUTE FUNCTION last_updated()
```

Other useful `psql` shortcuts:

- `\di`: Lists all indexes in your schema search path.
- `\di+`: Same list, plus the **disk size** of every index.
- _Bonus:_ If a `CREATE INDEX CONCURRENTLY` failed mid-way, `\d` marks that broken index with **`INVALID`** right in the `Indexes:` list.

| Tool                         | Best Used When                                                                          |
| :--------------------------- | :-------------------------------------------------------------------------------------- |
| `SELECT ... FROM pg_indexes` | GUI tools (DBeaver, pgAdmin), scripts, custom `WHERE` filters, exporting `CREATE INDEX` |
| `\d table` / `\di+`          | Interactive debugging in `psql` or quickly checking disk sizes                          |

### 3. Dropping Unused Indexes (DROP INDEX)

Removing unused or duplicate indexes speeds up writes (`INSERT`/`UPDATE`/`DELETE`) and frees RAM and disk space:

```sql
DROP INDEX [ CONCURRENTLY ]
[ IF EXISTS ] index_name [, ...]
[ CASCADE | RESTRICT ];
```

- **`IF EXISTS`**: Prints a friendly `NOTICE` instead of throwing an error if the index is already gone. Good habit for migrations.
- **`RESTRICT` (default)**: Refuses to drop the index if a constraint depends on it.
- **`CASCADE`**: Also drops dependent objects automatically (use with extreme care in production).
- **`CONCURRENTLY`**: Drops the index safely without blocking live user queries.

> **Why can't `DROP INDEX` remove a Primary Key or `UNIQUE` constraint index?**
> Indexes named `*_pkey` belong to a table constraint. Drop the constraint itself instead (`ALTER TABLE customer DROP CONSTRAINT customer_pkey;`).

#### How Locking Works: Normal DROP INDEX vs. CONCURRENTLY

```text
Normal: DROP INDEX idx_actor_first_name;
┌─────────────────────────────────────────────────────────────────────────┐
│ Acquires ACCESS EXCLUSIVE lock on the table                             │
│   ──► Blocks ALL reads (SELECT) AND ALL writes (INSERT/UPDATE/DELETE)   │
│   ──► Fast locally, RISKY outage hazard on busy production tables!      │
└─────────────────────────────────────────────────────────────────────────┘

Production-Safe: DROP INDEX CONCURRENTLY idx_actor_first_name;
┌─────────────────────────────────────────────────────────────────────────┐
│ Waits politely for active transactions using the index to finish        │
│   ──► Incoming SELECT, INSERT, UPDATE, DELETE keep running normally     │
│   ──► Takes slightly longer, but causes ZERO downtime for live traffic  │
└─────────────────────────────────────────────────────────────────────────┘
```

**Three rules for `DROP INDEX CONCURRENTLY`:**

1. **Cannot run inside a transaction block** (`BEGIN; ... COMMIT;`).
2. **Cannot be combined with `CASCADE`**.
3. **One index per statement** (unlike regular `DROP INDEX idx_a, idx_b;`).

#### Example: Spotting an Unused Index with EXPLAIN and Dropping It

Suppose someone added an index on `actor(first_name)`, and we inspect a query using `EXPLAIN`:

```sql
CREATE INDEX idx_actor_first_name ON actor (first_name);

EXPLAIN
SELECT actor_id, first_name, last_name
FROM actor
WHERE first_name = 'John';
```

**Output:**

```text
                             QUERY PLAN
--------------------------------------------------------------------
 Seq Scan on actor  (cost=0.00..4.50 rows=1 width=17)
   Filter: ((first_name)::text = 'John'::text)
```

PostgreSQL chose `Seq Scan` and completely ignored `idx_actor_first_name` (the `actor` table only has ~200 rows). Keeping an unused index only hurts writes, so let's remove it:

```sql
-- In development or a maintenance window:
DROP INDEX IF EXISTS idx_actor_first_name;

-- On a live production table with active traffic:
DROP INDEX CONCURRENTLY IF EXISTS idx_actor_first_name;

-- Or drop multiple indexes together (without CONCURRENTLY):
DROP INDEX IF EXISTS idx_actor_first_name, idx_old_email;
```

**Output:**

```text
DROP INDEX
```

### 4. Rebuilding Indexes (REINDEX)

Over time, an index can become unhealthy and need a clean rebuild from scratch with **`REINDEX`**:

1. **`INVALID` indexes:** Created if `CREATE INDEX CONCURRENTLY` fails or is cancelled mid-way.
2. **Severe index bloat:** Heavy `UPDATE`/`DELETE` churn leaves B-Tree pages half-empty; rebuilding packs them tight again.
3. **Corruption or OS locale updates:** Storage errors or OS glibc collation changes affecting text sorting.
4. **Moving tablespaces:** Relocating indexes to faster storage.

```sql
REINDEX [ ( option [, ...] ) ] { INDEX | TABLE | SCHEMA | DATABASE | SYSTEM } name;
```

| Target     | Example                          | What Gets Rebuilt                                 |
| :--------- | :------------------------------- | :------------------------------------------------ |
| `INDEX`    | `REINDEX INDEX idx_last_name;`   | One specific index                                |
| `TABLE`    | `REINDEX TABLE film;`            | All indexes on `film` (and its TOAST table, if any) |
| `SCHEMA`   | `REINDEX SCHEMA public;`         | Every index across all tables in `public`         |
| `DATABASE` | `REINDEX DATABASE dvdrental;`    | Every user index in that database                 |
| `SYSTEM`   | `REINDEX SYSTEM dvdrental;`      | Postgres's own internal `pg_catalog` indexes      |

**Key options inside `( ... )`:**

- **`VERBOSE`**: Prints progress (`INFO:` + elapsed time) as each index finishes rebuilding.
- **`TABLESPACE new_space`**: Moves rebuilt indexes to another disk tablespace.
- **`CONCURRENTLY`**: Rebuilds online without blocking live `SELECT`, `INSERT`, `UPDATE`, or `DELETE` traffic (builds a fresh copy alongside the old one and swaps atomically; uses ~2x index disk space temporarily and **cannot run inside a transaction block**).

**Example: Rebuild all indexes on `film` online with progress details**

```sql
REINDEX (VERBOSE, CONCURRENTLY) TABLE film;
```

**Output:**

```text
INFO:  index "film_pkey" was reindexed
DETAIL:  CPU: user: 0.00 s, system: 0.00 s, elapsed: 0.01 s.
INFO:  index "film_fulltext_idx" was reindexed
DETAIL:  CPU: user: 0.01 s, system: 0.00 s, elapsed: 0.02 s.
INFO:  index "idx_fk_language_id" was reindexed
DETAIL:  CPU: user: 0.00 s, system: 0.00 s, elapsed: 0.00 s.
INFO:  index "idx_fk_original_language_id" was reindexed
DETAIL:  CPU: user: 0.00 s, system: 0.00 s, elapsed: 0.00 s.
INFO:  index "idx_title" was reindexed
DETAIL:  CPU: user: 0.00 s, system: 0.00 s, elapsed: 0.00 s.
REINDEX
```

#### Locking and Safety: REINDEX vs. Drop and Recreate

Why use `REINDEX` instead of running `DROP INDEX` followed by `CREATE INDEX`?

```text
┌─────────────────────────────────────────────────────────────────────────┐
│ Option A: REINDEX TABLE film; (Non-concurrent)                          │
│  • Blocks writes (INSERT / UPDATE / DELETE) on `film`                   │
│  • Normal sequential reads allowed; queries needing THAT index wait     │
│  • Works cleanly on PRIMARY KEY and UNIQUE constraints                  │
└─────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────┐
│ Option B: REINDEX (CONCURRENTLY) TABLE film;  (Best for Production!)    │
│  • Normal SELECT, INSERT, UPDATE, and DELETE keep running uninterrupted │
│  • Swaps old -> new atomically (ZERO gap where queries lose the index!) │
└─────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────┐
│ Option C: DROP INDEX + CREATE INDEX (Manual)                            │
│  • Between DROP and CREATE finishing, the index DOES NOT EXIST          │
│      ──► Queries fall back to slow Seq Scans!                           │
│  • Fails directly on PRIMARY KEY / UNIQUE constraint indexes            │
└─────────────────────────────────────────────────────────────────────────┘
```

| Method                                            | Blocks `SELECT`?                 | Blocks Writes?                  | Works on PK / `UNIQUE`? | Gap Without Index?             |
| :------------------------------------------------ | :------------------------------- | :------------------------------ | :---------------------- | :----------------------------- |
| **`REINDEX`**                                     | Only queries using that index    | **Yes**                         | **Yes**                 | No                             |
| **`REINDEX CONCURRENTLY`**                        | **No** (brief setup/swap locks)  | **No** (brief setup/swap locks) | **Yes**                 | **No**                         |
| **`DROP` + `CREATE`**                             | **Yes**                          | **Yes**                         | Not directly            | **Yes**                        |
| **`DROP CONCURRENTLY` + `CREATE CONCURRENTLY`**   | **No**                           | **No**                          | Not directly            | **Yes** (slow during rebuild)  |

### 5. Index Management Quick Cheat Sheet

| Goal                                 | Command                                                   | Production Safe?         |
| :----------------------------------- | :-------------------------------------------------------- | :----------------------- |
| List all indexes via SQL             | `SELECT * FROM pg_indexes WHERE schemaname = 'public';`   | Yes (read-only)          |
| List indexes on one table (`psql`)   | `\d table_name`                                           | Yes (read-only)          |
| List all indexes + sizes (`psql`)    | `\di+`                                                    | Yes (read-only)          |
| Check unused indexes (`idx_scan = 0`) | `SELECT indexrelname, idx_scan FROM pg_stat_user_indexes;` | Yes (read-only)          |
| Drop an unused index safely          | `DROP INDEX CONCURRENTLY IF EXISTS idx_name;`             | Yes (outside transaction) |
| Rebuild one bloated/invalid index    | `REINDEX INDEX CONCURRENTLY idx_name;`                    | Yes (outside transaction) |
| Rebuild all indexes on a table       | `REINDEX (VERBOSE, CONCURRENTLY) TABLE table_name;`       | Yes (outside transaction) |
