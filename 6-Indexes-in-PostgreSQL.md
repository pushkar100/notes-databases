
# PostgreSQL Indexes: Beginner-to-Advanced Guide

Indexes speed up query performance in PostgreSQL by allowing the database engine to locate target rows directly without scanning an entire table from disk (a full sequential scan).
Indexes help PostgreSQL find rows fast without reading an entire table from disk from start to finish (a full sequential scan).

However, PostgreSQL provides several specialized index types. Choosing the wrong index type can waste disk space, degrade write performance, or be completely ignored by the query planner.
Because applications run very different kinds of queries—exact ID lookups, date ranges, GPS maps, JSON documents, or full-text search—PostgreSQL provides multiple specialized index types. Choosing the right one speeds queries up by orders of magnitude; choosing the wrong one wastes memory, slows writes down, or gets ignored completely by the query planner.

- [PostgreSQL Index Types: Architectural Guide and Decision Framework](#postgresql-index-types-architectural-guide-and-decision-framework)
  - [B-Tree Indexes (Balanced Tree)](#b-tree-indexes-balanced-tree)
    - [The Real-World Analogy](#the-real-world-analogy)
    - [How B-Trees Work Internally](#how-b-trees-work-internally)
- [PostgreSQL Indexes: Beginner-to-Advanced Guide](#postgresql-indexes-beginner-to-advanced-guide)
  - [Index Basics: Key Terms in Plain English](#index-basics-key-terms-in-plain-english)
    - [Table Heap, Disk Pages, and Row Pointers (TID)](#table-heap-disk-pages-and-row-pointers-tid)
    - [How to Read EXPLAIN ANALYZE Scan Types](#how-to-read-explain-analyze-scan-types)
  - [1. B-Tree Indexes (The Everyday Default)](#1-b-tree-indexes-the-everyday-default)
    - [Analogy and How B-Trees Work](#analogy-and-how-b-trees-work)
    - [Supported Operators](#supported-operators)
    - [Practical Code Example](#practical-code-example)
    - [Practical Examples (Exact Match, Ranges, and Sorting)](#practical-examples-exact-match-ranges-and-sorting)
      - [Exact Match Lookup](#exact-match-lookup)
      - [Range and Sorting Lookup](#range-and-sorting-lookup)
      - [Range and Reverse Sorting Lookup](#range-and-reverse-sorting-lookup)
    - [When to Choose B-Tree](#when-to-choose-b-tree)
  - [Hash Indexes](#hash-indexes)
    - [The Real-World Analogy](#the-real-world-analogy-1)
    - [How Hash Indexes Work Internally](#how-hash-indexes-work-internally)
  - [2. Hash Indexes (Exact Equality Only)](#2-hash-indexes-exact-equality-only)
    - [Analogy and How Hash Indexes Work](#analogy-and-how-hash-indexes-work)
    - [Supported Operators and Limitations](#supported-operators-and-limitations)
    - [Practical Example (Exact Match Lookup)](#practical-example-exact-match-lookup)
    - [When to Choose Hash Indexes](#when-to-choose-hash-indexes)
  - [3. GiST Indexes (Spatial, Ranges, Proximity, and Patterns)](#3-gist-indexes-spatial-ranges-proximity-and-patterns)
    - [Analogy and How GiST Bounding Boxes Work](#analogy-and-how-gist-bounding-boxes-work)
    - [Supported Operators](#supported-operators-1)
    - [Practical Code Example](#practical-code-example-1)
      - [Query: Exact Equality](#query-exact-equality)
    - [When to Choose Hash Indexes](#when-to-choose-hash-indexes)
  - [GiST Indexes (Generalized Search Tree)](#gist-indexes-generalized-search-tree)
    - [The Real-World Analogy](#the-real-world-analogy-2)
    - [How GiST Indexes Work Internally](#how-gist-indexes-work-internally)
    - [Supported Operators](#supported-operators-2)
    - [Practical Code Example](#practical-code-example-2)
      - [Nearest Neighbor Search (k-NN)](#nearest-neighbor-search-k-nn)
      - [2D Map Viewport / Bounding Box Search (`<@`)](#2d-map-viewport--bounding-box-search-)
      - [Date & Time Range Overlap (`&&` and `@>`)](#date--time-range-overlap--and-)
      - [IP Subnet / CIDR Containment (`<<=`)](#ip-subnet--cidr-containment-)
      - [Fuzzy Substring & Similarity Search (`pg_trgm`)](#fuzzy-substring--similarity-search-pg_trgm)
    - [Practical GiST Examples](#practical-gist-examples)
      - [Nearest-Neighbor Search (k-NN Distance)](#nearest-neighbor-search-k-nn-distance)
      - [2D Map Viewport Search (Contained By)](#2d-map-viewport-search-contained-by)
      - [Date and Time Range Overlaps](#date-and-time-range-overlaps)
      - [Preventing Double Bookings (Exclusion Constraint)](#preventing-double-bookings-exclusion-constraint)
      - [IP Subnet and CIDR Containment](#ip-subnet-and-cidr-containment)
      - [Fuzzy Substring Search (pg_trgm Trigrams)](#fuzzy-substring-search-pg_trgm-trigrams)
    - [When to Choose GiST](#when-to-choose-gist)
  - [GIN Indexes (Generalized Inverted Index)](#gin-indexes-generalized-inverted-index)
    - [The Real-World Analogy](#the-real-world-analogy-3)
    - [How GIN Indexes Work Internally](#how-gin-indexes-work-internally)
    - [Supported Operators](#supported-operators-3)
    - [Practical Code Example](#practical-code-example-3)
  - [4. GIN Indexes (Arrays and Full-Text Search)](#4-gin-indexes-arrays-and-full-text-search)
    - [Analogy and How Inverted Indexes Work](#analogy-and-how-inverted-indexes-work)
    - [GIN Operator Classes Overview](#gin-operator-classes-overview)
    - [Practical Examples (Arrays and Full-Text Search)](#practical-examples-arrays-and-full-text-search)
      - [Array Containment Search](#array-containment-search)
      - [JSONB Path Filtering](#jsonb-path-filtering)
      - [Full-Text Keyword Search](#full-text-keyword-search)
    - [When to Choose GIN](#when-to-choose-gin)
  - [BRIN Indexes (Block Range Index)](#brin-indexes-block-range-index)
    - [The Real-World Analogy](#the-real-world-analogy-4)
    - [How BRIN Indexes Work Internally](#how-brin-indexes-work-internally)
    - [Supported Operators](#supported-operators-4)
    - [Practical Code Example](#practical-code-example-4)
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
      - [Query: Date Range Scan](#query-date-range-scan)
    - [When to Choose BRIN](#when-to-choose-brin)
  - [Advanced Indexing Strategies](#advanced-indexing-strategies)
    - [Multicolumn Indexes (Composite B-Tree)](#multicolumn-indexes-composite-b-tree)
      - [The Real-World Analogy](#the-real-world-analogy-5)
    - [Partial Indexes](#partial-indexes)
      - [The Real-World Analogy](#the-real-world-analogy-6)
    - [Expression / Functional Indexes](#expression-functional-indexes)
      - [The Real-World Analogy](#the-real-world-analogy-7)
  - [When NOT to Add an Index (Anti-Patterns and Traps)](#when-not-to-add-an-index-anti-patterns-and-traps)
    - [Avoid Adding an Index in These Scenarios:](#avoid-adding-an-index-in-these-scenarios)
      - [1. Small Tables (< a few thousand rows)](#1-small-tables--a-few-thousand-rows)
      - [2. Low-Cardinality Columns (e.g., Boolean `is_active`, `gender`)](#2-low-cardinality-columns-eg-boolean-is_active-gender)
      - [3. Write-Heavy / Ingestion Tables with Rare Reads](#3-write-heavy--ingestion-tables-with-rare-reads)
      - [4. Columns Never Used in Filtering, Joining, or Sorting](#4-columns-never-used-in-filtering-joining-or-sorting)
      - [5. Redundant Duplicate Indexes](#5-redundant-duplicate-indexes)
  - [Decision Flowchart: Which Index Should You Choose?](#decision-flowchart-which-index-should-you-choose)
  - [Master Index Comparison Table](#master-index-comparison-table)
  - [Index Management: Listing, Dropping, and Rebuilding Indexes](#index-management-listing-dropping-and-rebuilding-indexes)
    - [1. Listing and Inspecting Indexes](#1-listing-and-inspecting-indexes)
      - [Viewing Indexes with the pg_indexes System View](#viewing-indexes-with-the-pg_indexes-system-view)
      - [Quick Inspection in psql Using Meta-Commands](#quick-inspection-in-psql-using-meta-commands)
    - [2. Dropping Unused Indexes (DROP INDEX)](#2-dropping-unused-indexes-drop-index)
      - [DROP INDEX Syntax and Options](#drop-index-syntax-and-options)
      - [How DROP INDEX Locking Works: Normal vs. CONCURRENTLY](#how-drop-index-locking-works-normal-vs-concurrently)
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
    - [3. Rebuilding Indexes (REINDEX)](#3-rebuilding-indexes-reindex)
      - [REINDEX Syntax and Targets](#reindex-syntax-and-targets)
      - [Useful REINDEX Options (VERBOSE, TABLESPACE, CONCURRENTLY)](#useful-reindex-options-verbose-tablespace-concurrently)
      - [Example: Rebuilding Table Indexes with Progress Output](#example-rebuilding-table-indexes-with-progress-output)
    - [4. Rebuilding Indexes (REINDEX)](#4-rebuilding-indexes-reindex)
      - [Locking and Safety: REINDEX vs. Drop and Recreate](#locking-and-safety-reindex-vs-drop-and-recreate)
      - [Index Management Quick Cheat Sheet](#index-management-quick-cheat-sheet)
  - [Indexing JSONB Data (PostgreSQL JSON Indexes)](#indexing-jsonb-data-postgresql-json-indexes)
    - [Why Index JSONB Data and How GIN Fits In](#why-index-jsonb-data-and-how-gin-fits-in)
    - [Understanding GIN Operator Classes for JSONB](#understanding-gin-operator-classes-for-jsonb)
    - [Three Ways to Index a JSONB Column](#three-ways-to-index-a-jsonb-column)
    - [Step-by-Step Hands-On Examples (With EXPLAIN ANALYZE)](#step-by-step-hands-on-examples-with-explain-analyze)
      - [Step 1: Setting Up the Sample Table and Baseline Seq Scan](#step-1-setting-up-the-sample-table-and-baseline-seq-scan)
      - [Step 2: Creating a Default GIN Index (jsonb_ops)](#step-2-creating-a-default-gin-index-jsonb_ops)
      - [Step 3: Using jsonb_path_ops and Avoiding the Text-Extraction Trap](#step-3-using-jsonb_path_ops-and-avoiding-the-text-extraction-trap)
      - [Step 4: Indexing a Specific Field Inside JSONB](#step-4-indexing-a-specific-field-inside-jsonb)
    - [JSONB Indexing Quick Decision Guide](#jsonb-indexing-quick-decision-guide)
  - [Indexes on Expressions (Functional Indexes Deep Dive)](#indexes-on-expressions-functional-indexes-deep-dive)
    - [What Is an Index on an Expression and Why Do Queries Break Regular Indexes?](#what-is-an-index-on-an-expression-and-why-do-queries-break-regular-indexes)
    - [Syntax and Expression Rules](#syntax-and-expression-rules)
    - [Step-by-Step Walkthrough on the customer Table](#step-by-step-walkthrough-on-the-customer-table)
      - [Step 1: Normal Lookup Uses the Column Index (Index Scan)](#step-1-normal-lookup-uses-the-column-index-index-scan)
      - [Step 2: Wrapping the Column in LOWER() Forces a Seq Scan](#step-2-wrapping-the-column-in-lower-forces-a-seq-scan)
      - [Step 3: Creating the Expression Index](#step-3-creating-the-expression-index)
      - [Step 4: Re-Running EXPLAIN Shows Bitmap Index Scan](#step-4-re-running-explain-shows-bitmap-index-scan)
    - [Common Pitfalls and Best Practices](#common-pitfalls-and-best-practices)
    - [5. Index Management Quick Cheat Sheet](#5-index-management-quick-cheat-sheet)

---

## B-Tree Indexes (Balanced Tree)

## Index Basics: Key Terms in Plain English

### The Real-World Analogy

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

| Scan Type in Output                          | Plain-English Meaning                                                                                                                                                                            | Good or Bad?                                                                               |
| :------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :----------------------------------------------------------------------------------------- |
| **`Seq Scan`** (Sequential Scan)             | Reads the whole table page by page from start to finish.                                                                                                                                         | **Fast** on tiny tables or when reading >20% of rows; **slow** on huge tables for 1 row.   |
| **`Index Scan`**                             | Walks the index directly to matching `TID`s and fetches each row immediately.                                                                                                                    | **Best** when matching a handful of rows or reading pre-sorted results.                    |
| **`Index Scan Backward`**                    | Reads a B-Tree index in reverse order (`ORDER BY col DESC`).                                                                                                                                     | **Great**—avoids a separate sort step!                                                     |
| **`Bitmap Index Scan` + `Bitmap Heap Scan`** | First builds a checklist ("bitmap") of all matching table pages from the index, then reads each table page once in order. Often shows `Recheck Cond:` to confirm exact rows inside a page/block. | **Normal & fast** for GIN, BRIN, or queries matching dozens/hundreds of rows across pages. |

---

## 1. B-Tree Indexes (The Everyday Default)

B-Tree (Balanced Tree) is PostgreSQL's default index type. Whenever you run `CREATE INDEX` without specifying `USING`, or define a `PRIMARY KEY` or `UNIQUE` constraint, PostgreSQL creates a B-Tree.

### Analogy and How B-Trees Work

> **Analogy:** _A printed phone directory or dictionary._
>
> Words are arranged alphabetically in balanced alphabetical sections. If you want to find "Smith", you jump to the middle ("M"), see that "S" comes after, jump forward, and narrow it down in a few quick flips.
> Because words are sorted, it works equally well for:
>
> 1. An exact lookup: `"Find 'Smith, John'"`
> 2. A range search: `"Find everyone whose last name is between 'Miller' and 'Nelson'"`
>    Names are kept in sorted alphabetical sections. To find `"Smith"`, you open near the middle (`"M"`), see `"S"` comes later, jump forward, and narrow it down in 3–4 page flips.
>    Because everything is sorted, the same book handles both **exact lookups** (`"Smith, John"`) and **ranges** (`"everyone between Miller and Nelson"`).

### How B-Trees Work Internally

Internally, PostgreSQL arranges values into a balanced multi-level tree where every **leaf page** sits at the exact same depth from the **root**:

A B-Tree (Balanced Tree) index organizes column values in a multi-level hierarchical tree structure. All leaf nodes reside at the exact same depth from the root, guaranteeing predictable $O(\log N)$ search time.

- **Predictable `O(log N)` lookups**: Growing a table from 1,000 rows to 1,000,000 rows only adds 1 or 2 extra hops down the tree!
- **Doubly-linked leaf pages**: Neighboring leaf pages point left and right to each other like train cars. Once Postgres lands on the start of a range (like `>= '2024-01-01'`), it slides sideways through leaf pages without climbing back up the tree—or backwards for `ORDER BY ... DESC`.

```text
+--------------------------------------------------------------------------+
|                        B-TREE INTERNAL STRUCTURE                         |
+--------------------------------------------------------------------------+
|                              [ ROOT NODE ]                               |
|                              | Keys: 20, 50 |                            |
|                             /       |       \                            |
|               ┌────────────┘        |        └────────────┐              |
|               v                     v                     v              |
|      [ INTERNAL NODE ]      [ INTERNAL NODE ]      [ INTERNAL NODE ]     |
|      | Keys: 5, 10, 15 |    | Keys: 30, 40 |       | Keys: 60, 70, 80 |  |
|         /    |    \                                                      |
|        v     v     v                                                     |
|      [ LEAF PAGE ] <─────── Doubly-Linked Pointers ───────> [ LEAF PAGE ]|
|   ┌───────────────────┐                                 ┌───────────────┐|
|   │ Key: 5  -> Row TID│                                 │ Key: 20 -> TID│|
|   │ Key: 10 -> Row TID│                                 │ Key: 30 -> TID│|
|   └───────────────────┘                                 └───────────────┘|
|             │                                                            |
|             └─────── Points directly to Physical Heap Disk Page ─────────┘|
+--------------------------------------------------------------------------+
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

B-Tree indexes support any data type that can be sorted into a deterministic order using the standard comparison operators:
B-Tree works on any data type that can be sorted cleanly (numbers, text, dates, UUIDs, booleans):

- Equality: `=`, `IN`
- Range comparisons: `<`, `<=`, `>`, `>=`
- Pattern prefixes: `LIKE 'prefix%'`, `ILIKE 'prefix%'` (with appropriate collation)
- Sorting: `ORDER BY col ASC/DESC`
- Null lookups: `IS NULL`, `IS NOT NULL`

* **Equality:** `=`, `IN`
* **Ranges:** `<`, `<=`, `>`, `>=`, `BETWEEN`
* **Prefix matching:** `LIKE 'abc%'` _(note: leading wildcards like `LIKE '%abc'` cannot use a standard B-Tree)_
* **Sorting:** `ORDER BY col ASC` / `DESC`
* **Null checks:** `IS NULL`, `IS NOT NULL`

### Practical Code Example

### Practical Examples (Exact Match, Ranges, and Sorting)

First, create a `users` table with two B-Tree indexes (`USING btree` is optional since it is the default) and insert 10,000 rows:

```sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    username VARCHAR(50) NOT NULL,
    email VARCHAR(100) NOT NULL,
    created_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP
);

-- B-Tree is the default index type in PostgreSQL (USING btree is optional):
-- B-Tree is the default index type:
CREATE INDEX idx_users_username ON users USING btree (username);
CREATE INDEX idx_users_created_at ON users (created_at);

-- Populate sample data:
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

#### Range and Sorting Lookup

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

Notice `Index Scan Backward`: PostgreSQL walks the linked leaf pages in reverse order, giving you all 120 rows sorted newest-first without needing an extra sorting pass!

### When to Choose B-Tree

- **Default choice:** Use for 95% of standard primary keys, foreign keys, status columns, names, dates, and timestamps.
- Whenever queries require inequality (`<`, `>`, `<=`, `>=`), `BETWEEN`, or `ORDER BY`.

* **Your default starting point (~95% of indexes):** Primary keys, foreign keys, usernames, emails, timestamps, prices, and numeric IDs.
* **Any query needing sorting or ranges:** `<`, `>`, `BETWEEN`, `ORDER BY`, or `LIKE 'prefix%'`.

## Hash Indexes

---

### The Real-World Analogy

## 2. Hash Indexes (Exact Equality Only)

> **Analogy:** _A gym coat check with numbered cubbies._
> A **Hash index** trades away sorting and range searches in exchange for direct bucket lookups on exact `=` matches.

### Analogy and How Hash Indexes Work

> **Analogy:** _A coat check with numbered cubbies._
>
> You hand over your coat (email address), a function computes your cubby number (cubby #42), and the clerk hands you ticket #42.
> When you return, the clerk doesn't search through any coats; they walk directly to cubby #42 in $O(1)$ constant time.
> **The Catch:** If you ask the clerk: _"Give me all coats between cubby #40 and #50"_, they cannot help you because coats are scattered randomly by their hash number, not organized alphabetically or chronologically.
> You hand over your coat (`"john@example.com"`), a formula calculates cubby `#142`, and you get ticket `#142`. When you come back, the clerk walks straight to cubby `#142` in one step (`O(1)` time).
> **The catch:** If you ask _"Give me all coats alphabetically between A and D"_, the clerk cannot help—coats are scattered randomly by cubby number, not sorted!

### How Hash Indexes Work Internally

Internally, PostgreSQL passes your column value through a 32-bit hash function, converts it into a small 4-byte hash code, finds that bucket, and follows the `TID` pointer to the row:

A Hash index runs the column's value through an internal 32-bit hash function, maps the resulting hash value to a bucket, and stores a pointer to the physical row.

```text
+--------------------------------------------------------------------------+
|                       HASH INDEX LOOKUP MECHANISM                        |
+--------------------------------------------------------------------------+
|  Input Value: "john@example.com"                                         |
|         │                                                                |
|         v                                                                |
|  [ Hash Function ] ──> Hash Code: 0x8F3A129D                             |
|                              │                                           |
|                              v                                           |
|  [ Bucket Directory ] ──> Bucket #142                                    |
|                              │                                           |
|                              v                                           |
|  [ Bucket Page #142 ] ──> Stores: { Hash: 0x8F3A129D, TID: (Page 4, Item 2) }
|                              │                                           |
|                              v                                           |
|  [ Table Heap ]      ──> Row retrieved directly in O(1) time!            |
+--------------------------------------------------------------------------+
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

### Supported Operators

### Supported Operators and Limitations

- **Equality only:** `=`
- **Unsupported:** `<`, `>`, `<=`, `>=`, `BETWEEN`, `ORDER BY`, `LIKE 'prefix%'`.

* **Supported:** Exact equality `=` only.
* **Unsupported:** `<`, `<=`, `>`, `>=`, `BETWEEN`, `ORDER BY`, `LIKE`, multi-column composite indexes, and `UNIQUE` constraints.
* _(Good to know: Since PostgreSQL 10, Hash indexes are WAL-logged and crash-safe, so the old pre-PG10 corruption warning no longer applies.)_

### Practical Code Example

### Practical Example (Exact Match Lookup)

```sql
-- Create a Hash index explicitly on the email column:
-- Build a Hash index on users.email:
CREATE INDEX idx_users_email_hash ON users USING hash (email);
```

#### Query: Exact Equality

```sql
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

- **Long strings with exact equality searches:** Long URLs, UUIDs (as text), cryptographic signatures, or API access keys where queries **only ever do exact `=` comparisons**.
- **Smaller index footprint on long strings:** A B-Tree index stores the full string in the index page; a Hash index only stores the 4-byte hash code, saving significant RAM for long keys.
- **Never choose Hash indexes** if you ever need `ORDER BY`, range scans, prefix pattern matching, or multi-column composite indexing.

* **Very long strings with `=`-only lookups:** Long URLs, webhook tokens, or cryptographic hashes where a B-Tree would store huge strings in every page, while a Hash index stores only a compact 4-byte hash code.
* **Avoid Hash** whenever there is any chance you will later want `ORDER BY`, range queries, uniqueness, or multiple columns in one index.

## GiST Indexes (Generalized Search Tree)

---

### The Real-World Analogy

## 3. GiST Indexes (Spatial, Ranges, Proximity, and Patterns)

> **Analogy:** _Nested Russian Matryoshka dolls or zooming into a map._
>
> "Is the restaurant you are looking for in North America? Yes. Inside the USA? Yes. Inside New York State? Yes. Inside Manhattan? Yes."
> Instead of ordering items along a 1-dimensional line (like numbers 1, 2, 3), GiST organizes multidimensional geometric shapes, GPS points, network IP subnets, and date ranges into **overlapping bounding boxes**.
> **GiST (Generalized Search Tree)** is built for data that does not sit neatly on a simple 1-dimensional number line—such as 2D map coordinates, overlapping calendar time windows, IP subnets, and fuzzy string similarity.

### How GiST Indexes Work Internally

### Analogy and How GiST Bounding Boxes Work

A GiST index is a tree where each node represents a bounding box (or geometric bounding area). Every child node represents a smaller area completely contained within the parent's area.

> **Analogy:** _Zooming into a map or nested Russian dolls._
>
> Instead of sorting places A–Z, GiST groups nearby items inside larger summary boxes: _"Is the diner inside North America? Yes. Inside New York? Yes. Inside Manhattan? Yes."_
> By checking the outer box first, PostgreSQL skips entire neighborhoods (subtrees) that cannot possibly match.

```text
+--------------------------------------------------------------------------+
|                     GiST BOUNDING BOX HIERARCHY                          |
+--------------------------------------------------------------------------+
|  ROOT BOX [World / Entire City]                                          |
|  ┌────────────────────────────────────────────────────────────────────┐  |
|  │  CHILD BOX A [Manhattan]             CHILD BOX B [Brooklyn]        │  |
|  │  ┌──────────────────────────────┐    ┌──────────────────────────┐  │  |
|  │  │ Point 1 (Times Square)       │    │ Point 3 (Prospect Park)  │  │  |
|  │  │ Point 2 (Empire State)       │    │ Point 4 (DUMBO)          │  │  |
|  │  └──────────────────────────────┘    └──────────────────────────┘  │  |
|  └────────────────────────────────────────────────────────────────────┘  |
|                                                                          |
|  Query: "Find points within 1 km of Central Park"                        |
|  GiST checks: Does the search circle overlap Box A? YES. Overlap Box B? NO|
|  PostgreSQL completely discards Box B without inspecting any rows!       |
+--------------------------------------------------------------------------+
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

- **Geometric / Spatial:** Overlaps (`&&`), Strictly Left (`<<`), Strictly Right (`>>`), Contains (`@>`), Contained By (`<@`)
- **Nearest Neighbor (k-NN distance):** `<->` (Find closest points ordered by distance)
- **Range Types:** Overlaps (`&&`), Adjacent (`-|-`), Contains (`@>`)
- **Exclusion Constraints:** `EXCLUDE USING gist (...)` to prevent double-booking room reservations.

* **2D Shapes / Maps:** Overlaps (`&&`), Strictly Left (`<<`), Strictly Right (`>>`), Contains (`@>`), Contained By (`<@`)
* **Nearest Neighbor (k-NN distance):** `<->` (find closest points sorted by distance)
* **Date / Number Ranges (`TSRANGE`, `DATERANGE`, `INT4RANGE`):** Overlaps (`&&`), Contains (`@>`), Adjacent (`-|-`)
* **IP Subnets (`INET` / `CIDR` with `inet_ops`):** Subnet containment (`<<=`, `>>=`)
* **Exclusion Constraints:** `EXCLUDE USING gist (...)` to prevent overlapping bookings
* **Fuzzy Text Search (`pg_trgm`):** `ILIKE '%substring%'`, regex `~`, similarity `<->`

### Practical Code Example

### Practical GiST Examples

Let's start with a `restaurant_locations` table storing 2D `(latitude, longitude)` coordinates using Postgres's built-in `POINT` type:

```sql
-- Enable PostGIS for geospatial coordinates (or use native geometric types):
CREATE TABLE restaurant_locations (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name TEXT NOT NULL,
    coordinates POINT NOT NULL
);

-- Create GiST index on 2D coordinates:
CREATE INDEX idx_restaurants_geo ON restaurant_locations USING gist (coordinates);

-- Insert sample coordinate points (x = longitude, y = latitude):
INSERT INTO restaurant_locations (name, coordinates) VALUES
    ('Downtown Diner', POINT(40.7128, -74.0060)),
    ('Uptown Bistro',  POINT(40.7829, -73.9654)),
    ('Brooklyn Pizza', POINT(40.6782, -73.9442));
```

#### Nearest Neighbor Search (k-NN)

#### Nearest-Neighbor Search (k-NN Distance)

Find the 2 closest restaurants to `(40.7100, -74.0000)` using `<->` (Euclidean distance):

```sql
-- Find the 2 closest restaurants to coordinate (40.7100, -74.0000):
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

#### 2D Map Viewport / Bounding Box Search (`<@`)

A B-Tree cannot sort by "closest in 2D space," whereas GiST returns the nearest neighbors directly via `Index Scan`.

When a user pans or zooms a map UI, the application sends a rectangular viewport (`BOX`) or radius (`CIRCLE`) to find every location inside it. The `<@` ("contained by") operator uses `idx_restaurants_geo` directly—unlike `ST_X(p) BETWEEN ...` or separate `x`/`y` range filters, which cannot use a single 2D spatial index effectively.

#### 2D Map Viewport Search (Contained By)

When a user pans a map, your backend receives a bounding rectangle (`BOX`) and queries `<@` ("point is inside box"):

```sql
-- Find all restaurants inside a rectangular map viewport:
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
+--------------------------------------------------------------------------+
|               GiST 2D BOUNDING BOX CONTAINMENT (<@)                      |
+--------------------------------------------------------------------------+
|   Lat (X)                                                                |
|   40.80 ┤                       [ Uptown Bistro ]  (Outside -> Pruned)   |
|         │                                                                |
|   40.75 ┤    ┌──────────────────────┐  <-- Query Viewport (BOX)          |
|         │    │  * Downtown Diner    │      (Overlaps Node A -> Descend)  |
|   40.70 ┤    └──────────────────────┘                                    |
|         │                                                                |
|   40.67 ┤                                    [ Brooklyn Pizza ] (Pruned) |
|         └────┴──────────┴───────────┴──────────┴──────────────────> Lon  |
|            -74.02     -74.00      -73.98     -73.94                      |
|                                                                          |
|  How GiST hits the index:                                                |
|  1. Each internal node stores a Minimum Bounding Rectangle (MBR).        |
|  2. GiST checks if the node's MBR overlaps the query BOX.                |
|  3. Non-overlapping subtrees (Uptown, Brooklyn) are skipped entirely.    |
+--------------------------------------------------------------------------+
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

#### Date & Time Range Overlap (`&&` and `@>`)

#### Date and Time Range Overlaps

B-Tree indexes struggle when querying whether two intervals overlap (`start_a < end_b AND end_a > start_b`), because B-Tree can only efficiently scan one boundary at a time. GiST indexes on `TSRANGE` or `DATERANGE` natively index the entire interval using `&&` (overlaps) and `@>` (contains).
Checking whether two time spans overlap (`start_a < end_b AND end_a > start_b`) is awkward for B-Trees because a B-Tree only sorts cleanly by one column at a time. Storing intervals as a `TSRANGE` lets GiST answer overlaps (`&&`) and point-in-range checks (`@>`) in one index pass:

```sql
-- Uses hotel_reservations (defined in the Exclusion Constraint section below):
CREATE INDEX idx_reservations_period ON hotel_reservations USING gist (booking_period);
CREATE TABLE hotel_bookings (
    room_number INT NOT NULL,
    booking_period TSRANGE NOT NULL
);

-- Find all reservations overlapping a requested 3-day stay window:
CREATE INDEX idx_bookings_period ON hotel_bookings USING gist (booking_period);

INSERT INTO hotel_bookings (room_number, booking_period) VALUES
    (101, TSRANGE('2026-12-02 14:00', '2026-12-05 11:00')),
    (102, TSRANGE('2026-12-18 14:00', '2026-12-21 11:00')),
    (103, TSRANGE('2026-12-22 14:00', '2026-12-25 11:00'));

-- Find all bookings overlapping Dec 20..Dec 23:
EXPLAIN ANALYZE
SELECT room_number, booking_period
FROM hotel_reservations
FROM hotel_bookings
WHERE booking_period && TSRANGE('2026-12-20 14:00', '2026-12-23 11:00');
```

**Output:**

```text
Bitmap Heap Scan on hotel_reservations  (cost=4.18..11.29 rows=4 width=36) (actual time=0.031..0.035 rows=2 loops=1)
Bitmap Heap Scan on hotel_bookings  (cost=4.18..11.29 rows=4 width=36) (actual time=0.031..0.035 rows=2 loops=1)
  Recheck Cond: (booking_period && '["2026-12-20 14:00:00","2026-12-23 11:00:00")'::tsrange)
  Heap Blocks: exact=1
  ->  Bitmap Index Scan on idx_reservations_period  (cost=0.00..4.18 rows=4 width=0) (actual time=0.022..0.022 rows=2 loops=1)
  ->  Bitmap Index Scan on idx_bookings_period  (cost=0.00..4.18 rows=4 width=0) (actual time=0.022..0.022 rows=2 loops=1)
        Index Cond: (booking_period && '["2026-12-20 14:00:00","2026-12-23 11:00:00")'::tsrange)
Planning Time: 0.104 ms
Execution Time: 0.058 ms
```

```text
+--------------------------------------------------------------------------+
|                 GiST 1D INTERVAL OVERLAP SEARCH (&&)                     |
+--------------------------------------------------------------------------+
|  Query Window:               [ Dec 20 ======== Dec 23 )                  |
|                                                                          |
|  [ NODE A: Bounding Span (Dec 01 ── Dec 15) ]                            |
|    ├── Row 1: [Dec 02 ── Dec 05)   ──> Node A ends Dec 15 < Dec 20       |
|    └── Row 2: [Dec 10 ── Dec 15)   ──> ENTIRE SUBTREE SKIPPED!           |
|                                                                          |
|  [ NODE B: Bounding Span (Dec 18 ──────────────────── Dec 28) ]          |
|    ├── Row 3: [Dec 18 ──── Dec 21) ──> Overlaps Query! (MATCH)           |
|    ├── Row 4: [Dec 22 ──── Dec 25) ──> Overlaps Query! (MATCH)           |
|    └── Row 5: [Dec 26 ── Dec 28)   ──> Leaf checked, no overlap.         |
|                                                                          |
|  Note: A query using `@>` (e.g., `booking_period @> '2026-12-22'::ts`)   |
|  hits the exact same GiST index by treating the point as a zero-width    |
|  interval and pruning any node whose bounding span excludes it.          |
+--------------------------------------------------------------------------+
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

#### IP Subnet / CIDR Containment (`<<=`)

#### Preventing Double Bookings (Exclusion Constraint)

When storing IPv4/IPv6 addresses or CIDR blocks in an `INET` column, GiST with the `inet_ops` operator class indexes network hierarchies. This lets you find all logs belonging to a subnet (`<<=`) or find which subnet rule contains a specific IP (`>>=`) without converting IPs to integer ranges.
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

Because booking `Room 101` for Dec 22–25 overlaps Dec 20–23, PostgreSQL blocks the double-booking safely at the database level!

#### IP Subnet and CIDR Containment

For IP addresses (`INET`), GiST with the **`inet_ops`** operator class lets you ask _"which logs came from the `192.168.10.0/24` subnet?"_ using `<<=`:

```sql
CREATE TABLE access_logs (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    client_ip INET NOT NULL,
    requested_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP
);

-- Note: inet_ops is required explicitly for GiST on INET/CIDR columns:
-- `inet_ops` is required explicitly when using GiST on INET / CIDR columns:
CREATE INDEX idx_logs_ip_gist ON access_logs USING gist (client_ip inet_ops);

-- Find all requests originating from the 192.168.10.0/24 subnet:
INSERT INTO access_logs (client_ip) VALUES
    ('10.0.0.5'), ('192.168.10.5'), ('192.168.10.42');

EXPLAIN ANALYZE
SELECT id, client_ip
FROM access_logs
WHERE client_ip <<= '192.168.10.0/24'::inet;
```

**Output:**

```text
Bitmap Heap Scan on access_logs  (cost=4.22..14.60 rows=12 width=24) (actual time=0.028..0.036 rows=10 loops=1)
Bitmap Heap Scan on access_logs  (cost=4.22..14.60 rows=12 width=24) (actual time=0.028..0.036 rows=2 loops=1)
  Recheck Cond: (client_ip <<= '192.168.10.0/24'::inet)
  Heap Blocks: exact=2
  ->  Bitmap Index Scan on idx_logs_ip_gist  (cost=0.00..4.21 rows=12 width=0) (actual time=0.019..0.019 rows=10 loops=1)
  Heap Blocks: exact=1
  ->  Bitmap Index Scan on idx_logs_ip_gist  (cost=0.00..4.21 rows=12 width=0) (actual time=0.019..0.019 rows=2 loops=1)
        Index Cond: (client_ip <<= '192.168.10.0/24'::inet)
Planning Time: 0.088 ms
Execution Time: 0.052 ms
```

```text
+--------------------------------------------------------------------------+
|                GiST IP / CIDR SUBNET CONTAINMENT (<<=)                   |
+--------------------------------------------------------------------------+
|                         [ ROOT: 0.0.0.0/0 ]                              |
|                          /                \                              |
|         [ NODE A: 10.0.0.0/8 ]        [ NODE B: 192.168.0.0/16 ]         |
|         (Does NOT overlap             (Contains 192.168.10.0/24          |
|          192.168.10.0/24               ──> Descend into Node B)          |
|          ──> Pruned!)                        │                           |
|                                              v                           |
|                                  [ LEAF: 192.168.10.0/24 ]               |
|                                    ├── 192.168.10.5   (MATCH)            |
|                                    └── 192.168.10.42  (MATCH)            |
|                                                                          |
|  Each GiST node stores the smallest common CIDR prefix (bounding subnet) |
|  covering all child IPs, allowing instant pruning of unrelated networks. |
+--------------------------------------------------------------------------+
```

GiST stores the smallest shared network prefix in parent nodes (`10.0.0.0/8` vs `192.168.0.0/16`) so unrelated network subtrees are pruned immediately.

#### Fuzzy Substring & Similarity Search (`pg_trgm`)

#### Fuzzy Substring Search (pg_trgm Trigrams)

Standard B-Tree indexes fail on leading-wildcard queries (`ILIKE '%pizza%'`) because the prefix is unknown. Using the `pg_trgm` extension with `gist_trgm_ops`, GiST decomposes strings into 3-character trigrams and compresses each node's trigrams into a **fixed-size bitmask signature** (RD-Tree). It supports `ILIKE '%...%'`, regex (`~`), and trigram similarity (`%` and `<->` ordering).
A normal B-Tree index breaks on leading wildcards like `ILIKE '%pizz%'` because it does not know the first letter.

With the built-in **`pg_trgm`** extension and `gist_trgm_ops`, Postgres splits text into 3-letter chunks called **trigrams** (`"pizza"` → `"  p"`, `" pi"`, `"piz"`, `"izz"`, `"zza"`, `"za "`) and stores compact fingerprint bitmasks in the tree nodes:

```sql
CREATE EXTENSION IF NOT EXISTS pg_trgm;

-- Create a GiST trigram index on restaurant names:
CREATE INDEX idx_restaurants_name_trgm ON restaurant_locations USING gist (name gist_trgm_ops);
CREATE INDEX idx_restaurants_name_trgm
ON restaurant_locations USING gist (name gist_trgm_ops);

-- Leading-wildcard substring search (impossible for standard B-Tree):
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
+--------------------------------------------------------------------------+
|              GiST TRIGRAM SIGNATURE TREE (gist_trgm_ops)                 |
+--------------------------------------------------------------------------+
|  Query: ILIKE '%pizz%'  ──> Trigrams: { "piz", "izz" }                   |
|  Query Bitmask Signature:   [ 0 1 0 0 1 0 1 0 ]  (bits for "piz", "izz") |
|                                                                          |
|  [ NODE A: Union Signature = 1 0 1 0 0 0 0 0 ]                           |
|    ("Diner", "Bistro") -> Missing required query bits ──> PRUNED!        |
|                                                                          |
|  [ NODE B: Union Signature = 1 1 1 0 1 1 1 0 ]                           |
|    Bitwise AND matches query signature ──> Descend to Leaf!              |
|      └── Row: "Brooklyn Pizza" -> Recheck `ILIKE '%pizz%'` ──> MATCH!    |
|                                                                          |
|  Why GiST here? Unlike GIN (exact posting lists), GiST uses lossy bit    |
|  signatures that are smaller and also support k-NN similarity (`<->`).   |
+--------------------------------------------------------------------------+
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

#### Preventing Double Bookings (Exclusion Constraint)

### When to Choose GiST

```sql
CREATE EXTENSION IF NOT EXISTS btree_gist;
* **Maps and spatial coordinates:** GPS points, shapes, viewports (`<@`, `&&`), and "5 closest drivers" (`ORDER BY col <-> target LIMIT 5`).
* **Calendar / numeric intervals:** Overlap checks (`&&`) and double-booking prevention (`EXCLUDE USING gist`).
* **Network IP ranges (`inet_ops`)** or **fuzzy similarity (`pg_trgm` `<->`)**.

CREATE TABLE hotel_reservations (
    room_number INT NOT NULL,
    booking_period TSRANGE NOT NULL,
    -- Prevent overlapping bookings for the exact same room:
    EXCLUDE USING gist (room_number WITH =, booking_period WITH &&)
);
```

---

### When to Choose GiST

## 4. GIN Indexes (Arrays and Full-Text Search)

- **Geographic Information Systems (GIS):** GPS points, polygons, lines, routes, and boundary areas.
- **Nearest-Neighbor searches:** "Find the 5 closest drivers to this rider" (`ORDER BY geo <-> target LIMIT 5`).
- **Date/Time Range Overlaps:** Checking if date ranges collide using PostgreSQL `tsrange` or `daterange`.
  **GIN (Generalized Inverted Index)** is designed for **"composite" columns where one table cell holds many individual elements**—such as a tag array `TEXT[]`, a `tsvector` document for full-text search, or a `JSONB` object.

## GIN Indexes (Generalized Inverted Index)

### Analogy and How Inverted Indexes Work

### The Real-World Analogy

> **Analogy:** _The index at the very back of a thick textbook._
> **Analogy:** _The index at the back of a thick textbook._
>
> Instead of reading through 500 pages to find where "PostgreSQL" is mentioned, you turn to the back of the book under the letter "P":
> Instead of scanning 500 pages to find `"PostgreSQL"`, you flip to the back under `"P"`:
>
> - `PostgreSQL`: Pages 12, 45, 180
> - `Index`: Pages 45, 60, 95
>
> * `PostgreSQL`: Pages 12, 45, 180, 320
> * `Index`: Pages 45, 60, 95
>
> A regular database index points **Row ➔ Value**.
> An **Inverted Index** reverses this: it points **Each Individual Keyword/Element ➔ List of Rows that contain it**.
> A normal B-Tree points **Row ➔ Value**.
> An **Inverted Index** points **Each Element / Word ➔ List of Row IDs ("Posting List")**.

### How GIN Indexes Work Internally

A GIN index splits every composite item (arrays, JSONB documents, or text paragraphs) into individual component elements, stores those elements in a sorted B-Tree, and attaches a posting list of matching row IDs to each element.

```text
+--------------------------------------------------------------------------+
|                  GIN INVERTED INDEX INTERNAL ARCHITECTURE                |
+--------------------------------------------------------------------------+
|  TABLE DATA:                                                             |
|  Row #1: tags = ['electronics', 'mobile']                                |
|  Row #2: tags = ['electronics', 'laptop']                                |
|  Row #3: tags = ['audio', 'accessories']                                 |
|                                                                          |
|  GIN INVERTED INDEX (Posting Lists):                                     |
|  ┌──────────────────┬─────────────────────────────────────────────────┐  |
|  │ ELEMENT (KEY)    │ POSTING LIST (ROW IDs)                          │  |
|  ├──────────────────┼─────────────────────────────────────────────────┤  |
|  │ 'accessories'    │ ──> [ Row 3 ]                                   │  |
|  │ 'audio'          │ ──> [ Row 3 ]                                   │  |
|  │ 'electronics'    │ ──> [ Row 1, Row 2 ]                            │  |
|  │ 'laptop'         │ ──> [ Row 2 ]                                   │  |
|  │ 'mobile'         │ ──> [ Row 1 ]                                   │  |
|  └──────────────────┴─────────────────────────────────────────────────┘  |
|                                                                          |
|  Query: WHERE tags @> ARRAY['electronics', 'mobile']                     |
|  GIN takes list for 'electronics' [1, 2] and intersects it with          |
|  list for 'mobile' [1] ──> Match = Row 1 in microseconds!                |
+--------------------------------------------------------------------------+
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

### Supported Operators

### GIN Operator Classes Overview

- **Arrays:** Contains (`@>`), Contained by (`<@`), Overlaps / Any (`&&`), Equals (`=`)
- **JSONB:** Key exists (`?`), Any key exists (`?|`), All keys exist (`?&`), Contains JSON path (`@>`)
- **Full-Text Search:** Match text query (`@@`) using `tsvector`
  An **operator class** is the rulebook that tells a `GIN` index how to unpack values and which query operators to speed up:

### Practical Code Example

| Operator Class                 | Column Type | Supported Operators                                                  | Best Used For                                                   |
| :----------------------------- | :---------- | :------------------------------------------------------------------- | :-------------------------------------------------------------- |
| **`array_ops`** _(default)_    | `anyarray`  | `&&` (overlaps), `@>` (contains), `<@` (contained by), `=`           | Tag, category, or permission arrays (`TEXT[]`, `INT[]`)         |
| **`tsvector_ops`** _(default)_ | `tsvector`  | `@@` (text search match)                                             | Document full-text keyword search                               |
| **`jsonb_ops`** _(default)_    | `jsonb`     | `@>`, `@?`, `@@`, `?` (key exists), `?\|` (any key), `?&` (all keys) | General-purpose JSONB searches (including key-existence checks) |
| **`jsonb_path_ops`**           | `jsonb`     | `@>`, `@?`, `@@`                                                     | Faster, smaller JSONB containment / JSONPath searches           |

### Practical Examples (Arrays and Full-Text Search)

_(JSONB-specific GIN indexing is covered in full depth in the very next section.)_

```sql
CREATE TABLE product_catalog (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title TEXT NOT NULL,
    tags TEXT[] NOT NULL,
    attributes JSONB NOT NULL
    description TEXT NOT NULL,
    tags TEXT[] NOT NULL
);

-- 1. GIN index on standard PostgreSQL array:
-- 1. GIN index on a tag array:
CREATE INDEX idx_products_tags ON product_catalog USING gin (tags);

-- 2. GIN index on arbitrary nested JSONB documents:
CREATE INDEX idx_products_attributes ON product_catalog USING gin (attributes);
-- 2. GIN expression index for Full-Text Search on title + description:
CREATE INDEX idx_products_fts
ON product_catalog USING gin (to_tsvector('english', title || ' ' || description));

-- Populate sample data:
INSERT INTO product_catalog (title, tags, attributes) VALUES
    ('Pro Laptop', ARRAY['electronics', 'work', 'portable'], '{"specs": {"ram": 32, "cpu": "m3"}}'::jsonb),
    ('Gaming Desktop', ARRAY['electronics', 'gaming', 'desktop'], '{"specs": {"ram": 64, "gpu": "rtx4090"}}'::jsonb),
    ('Wireless Earbuds', ARRAY['electronics', 'audio', 'portable'], '{"specs": {"battery_hours": 24}}'::jsonb);
INSERT INTO product_catalog (title, description, tags) VALUES
    ('Pro Laptop', 'Fast aluminum workstation for software engineers', ARRAY['electronics', 'work', 'portable']),
    ('Gaming Desktop', 'High refresh desktop computer with water cooling', ARRAY['electronics', 'gaming', 'desktop']),
    ('Wireless Earbuds', 'Noise cancelling portable audio buds', ARRAY['electronics', 'audio', 'portable']);
```

#### Array Containment Search

Find every product whose `tags` array contains _both_ `'electronics'` and `'portable'` using `@>`:

```sql
EXPLAIN ANALYZE
SELECT title FROM product_catalog WHERE tags @> ARRAY['electronics', 'portable'];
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

#### JSONB Path Filtering

#### Full-Text Keyword Search

Match whole English words (`workstations`, `workstation`, `engineer`, `engineers` automatically stem cleanly with `'english'`) using `@@`:

```sql
EXPLAIN ANALYZE
SELECT title FROM product_catalog WHERE attributes @> '{"specs": {"ram": 32}}'::jsonb;
SELECT title FROM product_catalog
WHERE to_tsvector('english', title || ' ' || description) @@ to_tsquery('english', 'workstation & engineer');
```

**Output:**

```text
Bitmap Heap Scan on product_catalog  (cost=8.02..12.29 rows=1 width=32) (actual time=0.032..0.033 rows=1 loops=1)
  Recheck Cond: (attributes @> '{"specs": {"ram": 32}}'::jsonb)
  ->  Bitmap Index Scan on idx_products_attributes  (cost=0.00..8.02 rows=1 width=0) (actual time=0.021..0.021 rows=1 loops=1)
        Index Cond: (attributes @> '{"specs": {"ram": 32}}'::jsonb)
Planning Time: 0.082 ms
Execution Time: 0.051 ms
Bitmap Heap Scan on product_catalog  (cost=8.02..12.28 rows=1 width=32) (actual time=0.034..0.035 rows=1 loops=1)
  Recheck Cond: (to_tsvector('english'::regconfig, ((title || ' '::text) || description)) @@ '''workstat'' & ''engin'''::tsquery)
  ->  Bitmap Index Scan on idx_products_fts  (cost=0.00..8.02 rows=1 width=0) (actual time=0.020..0.021 rows=1 loops=1)
        Index Cond: (to_tsvector('english'::regconfig, ((title || ' '::text) || description)) @@ '''workstat'' & ''engin'''::tsquery)
Planning Time: 0.140 ms
Execution Time: 0.056 ms
```

### When to Choose GIN

- **JSONB Documents:** When users filter by dynamic keys or nested JSON attributes.
- **Array Columns:** When searching for tags, categories, or permissions.
- **Full-Text Search:** Searching keywords across articles or product descriptions using `to_tsvector()`.
- **Trade-off:** GIN indexes are slower to update during writes because inserting 1 row with 10 tags updates 10 entries in the GIN posting tree.

* **Arrays (`TEXT[]`, `INT[]`):** Checking overlapping tags, feature flags, or permissions (`@>`, `&&`).
* **Full-Text Search:** Matching words/phrases in articles or descriptions (`@@`).
* **JSONB Documents:** Filtering inside nested JSON objects (covered next!).
* **Trade-off (Slower Writes):** Inserting 1 row with 15 words or tags updates 15 entries inside the GIN posting tree, so writes are heavier than a B-Tree.

## BRIN Indexes (Block Range Index)

---

### The Real-World Analogy

## 5. Indexing JSONB Columns (GIN Operator Classes and Traps)

> **Analogy:** _Labels on the outside of warehouse storage aisles or filing cabinet drawers._
>
> "Drawer 1 contains invoices #1 to #5,000. Drawer 2 contains invoices #5,001 to #10,000."
> You do **not** create an individual index card for every single invoice. You only write the minimum and maximum values on the outside of each drawer.
> If an auditor asks for Invoice #7,412, you immediately skip Drawer 1, open Drawer 2, and quickly browse through it.
> Applications frequently store flexible objects—user preferences, event metadata, API payloads—in `JSONB` columns. Without an index, filtering inside `JSONB` forces PostgreSQL to scan and inspect every document in the table.

### How BRIN Indexes Work Internally

### Why JSONB Works with GIN

A BRIN index does not store individual row pointers. Instead, it groups physical disk blocks (by default, 128 table pages = ~1 MB of data) into ranges and records only two numbers per range: **Minimum Value** and **Maximum Value**.
PostgreSQL has two JSON column types:

- **`JSON`**: Stores the raw text string verbatim and re-parses it on every query. You generally **cannot** build a GIN index directly on `JSON`.
- **`JSONB` (Binary JSON)**: Parses the document once on write into a compact binary structure. Because keys and values are already separated, **`GIN` can index paths, keys, and nested values cleanly**.

### Understanding jsonb_ops vs. jsonb_path_ops

When indexing a `JSONB` column with `GIN`, choosing the right **operator class** makes a big difference in disk size and query speed:

```text
+--------------------------------------------------------------------------+
|                  BRIN INDEX DISK BLOCK RANGE STRUCTURE                   |
+--------------------------------------------------------------------------+
|  TABLE ON DISK (10,000,000 Rows ordered by created_at):                  |
|                                                                          |
|  [ Pages 0-127 ]   ──> Physical rows inserted in Jan 2024                |
|  [ Pages 128-255 ] ──> Physical rows inserted in Feb 2024                |
|  [ Pages 256-383 ] ──> Physical rows inserted in Mar 2024                |
|                                                                          |
|  BRIN INDEX SUMMARY (Tiny in-memory table: ~64 KB!):                     |
|  ┌──────────────────┬──────────────────────────┬──────────────────────┐  |
|  │ BLOCK RANGE      │ MIN VALUE                │ MAX VALUE            │  |
|  ├──────────────────┼──────────────────────────┼──────────────────────┤  |
|  │ Blocks 0-127     │ 2024-01-01 00:00:00      │ 2024-01-31 23:59:59  │  |
|  │ Blocks 128-255   │ 2024-02-01 00:00:00      │ 2024-02-28 23:59:59  │  |
|  │ Blocks 256-383   │ 2024-03-01 00:00:00      │ 2024-03-31 23:59:59  │  |
|  └──────────────────┴──────────────────────────┴──────────────────────┘  |
|                                                                          |
|  Query: WHERE created_at BETWEEN '2024-03-10' AND '2024-03-15'           |
|  BRIN skips Blocks 0-255 completely! Only reads Blocks 256-383 from disk.|
+--------------------------------------------------------------------------+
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

| Query Pattern You Need                                             | Recommended Index               | Example `CREATE INDEX`                                     |
| :----------------------------------------------------------------- | :------------------------------ | :--------------------------------------------------------- |
| Key existence (`?`, `?\|`, `?&`) + containment (`@>`)              | Default **GIN** (`jsonb_ops`)   | `CREATE INDEX idx ON tbl USING GIN (data);`                |
| Containment / JSONPath (`@>`, `@?`, `@@`) only (smaller & faster)  | **GIN** with `jsonb_path_ops`   | `CREATE INDEX idx ON tbl USING GIN (data jsonb_path_ops);` |
| Containment inside **one** nested object/field only                | Field-scoped **GIN** expression | `CREATE INDEX idx ON tbl USING GIN ((data -> 'field'));`   |
| Exact equality, `>`, `<`, or `ORDER BY` on an extracted text field | **B-Tree** expression index     | `CREATE INDEX idx ON tbl ((data ->> 'field'));`            |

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

- Comparison and range operators: `=`, `<`, `<=`, `>`, `>=`, `BETWEEN` on naturally ordered data.

* Equality & range comparisons (`=`, `<`, `<=`, `>`, `>=`, `BETWEEN`) on values that match physical disk order.

### Practical Code Example

### Practical Examples (Disk Size and Range Scan)

Create an append-only `audit_logs` table with 1,000,000 timestamped rows:

```sql
CREATE TABLE audit_logs (
    id BIGINT GENERATED ALWAYS AS IDENTITY,
    service_name TEXT NOT NULL,
    log_message TEXT NOT NULL,
    created_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP
);

-- Insert 1,000,000 append-only timestamped rows:
INSERT INTO audit_logs (service_name, log_message, created_at)
SELECT
    'auth_service',
    'User authenticated successfully session_' || seq,
    'User authenticated session_' || seq,
    TIMESTAMPTZ '2024-01-01 00:00:00' + (seq || ' seconds')::interval
FROM generate_series(1, 1000000) AS seq;

-- Create BRIN index:
CREATE INDEX idx_audit_logs_brin_created_at ON audit_logs USING brin (created_at);
```

#### Comparing Storage Size: B-Tree vs. BRIN

```sql
-- Compare index sizes:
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

> [!NOTE]
> The BRIN index is **over 300 times smaller** (64 KB vs 21 MB) while providing near-identical query response times for date range scans!
> On 1,000,000 rows, BRIN is **over 300x smaller** (`64 kB` vs `21 MB`)—tiny enough to stay in RAM effortlessly!

#### Query: Date Range Scan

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

### When to Choose BRIN

- **What does `Rows Removed by Index Recheck: 1200` mean?** Because BRIN points to _whole 128-page blocks_, the boundary block at the start and end of Jan 5 also contained 1,200 rows from late Jan 4 / early Jan 6. Postgres scanned that matching block and quietly discarded those extra 1,200 rows during the recheck.

* **Massive tables (10M to billions of rows):** IoT sensor data, time-series metrics, append-only financial ledgers, web server audit logs.
* **Physical correlation is high:** Data must be physically inserted in chronological or sequential order (e.g., auto-incrementing `id` or `created_at`).
* **Never choose BRIN** if rows are heavily updated, deleted, or inserted out-of-order, as the min/max values for block ranges will widen and degrade scan efficiency.

### When to Choose (and Avoid) BRIN

## Advanced Indexing Strategies

- **Choose BRIN when:** The table is massive (10M+ rows) AND new rows are physically appended in order (auto-incrementing `id`, chronological `created_at` logs, metrics).
- **Avoid BRIN when:** Rows are frequently updated, deleted, or inserted with random timestamps—every block range's `MIN..MAX` widens to overlap everything, making BRIN useless!

### Multicolumn Indexes (Composite B-Tree)

---

#### The Real-World Analogy

## Special Indexing Strategies

Beyond choosing _which_ index type (`btree`, `gin`, `gist`, `brin`), PostgreSQL lets you customize **which columns**, **which rows**, and **what formulas** get indexed.

### 1. Multicolumn (Composite) Indexes and the Leftmost Rule

You can index multiple columns together in one B-Tree (`(col_a, col_b)`). Column order matters enormously!

> **Analogy:** _A phone book sorted by `(Last Name, First Name)`._
>
> You can easily find `"Smith, Alice"` (both columns specified).
> You can also easily find everyone named `"Smith"` (leftmost column specified).
> But you **cannot** use this phone book to find everyone whose first name is `"Alice"`, because people named Alice are scattered under Adams, Baker, Clark, and Smith.
> Finding `"Smith, Alice"` is instant. Finding everyone named `"Smith"` (just the first column) is also instant.
> Finding everyone whose _first_ name is `"Alice"` fails—all the Alices are scattered under Adams, Baker, Clark, and Smith!

```text
+--------------------------------------------------------------------------+
|                  THE LEADING COLUMN RULE (LEFT-TO-RIGHT)                 |
+--------------------------------------------------------------------------+
|  Index defined on: (tenant_id, created_at)                               |
|                                                                          |
|  Query 1: WHERE tenant_id = 42 AND created_at > '2024-01-01'  ──>  ✅ FAST
|  Query 2: WHERE tenant_id = 42                                 ──>  ✅ FAST
|  Query 3: WHERE created_at > '2024-01-01'                      ──>  ❌ NO!
|           (B-Tree cannot skip the first column; falls back to Seq Scan)  |
+--------------------------------------------------------------------------+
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

-- Fast Index Scan (uses both columns):
-- Uses BOTH columns in idx_tenant_orders:
EXPLAIN ANALYZE
SELECT * FROM orders WHERE tenant_id = 10 AND created_at >= '2024-01-01';
```

-- Fast Index Scan (uses leading column):
SELECT \* FROM orders WHERE tenant_id = 10;
**Output (both columns match):**

```text
Index Scan using idx_tenant_orders on orders  (cost=0.29..12.45 rows=42 width=48) (actual time=0.025..0.041 rows=42 loops=1)
  Index Cond: ((tenant_id = 10) AND (created_at >= '2024-01-01 00:00:00+00'::timestamptz))
Execution Time: 0.058 ms
```

### Partial Indexes

```sql
-- Skips the first column (`tenant_id`), so idx_tenant_orders CANNOT be scanned efficiently:
EXPLAIN ANALYZE
SELECT * FROM orders WHERE created_at >= '2024-01-01';
```

#### The Real-World Analogy

**Output (skipped leading column):**

> **Analogy:** _A VIP guest list instead of a list of all 80,000 stadium ticket holders._

```text
Seq Scan on orders  (cost=0.00..285.00 rows=4200 width=48) (actual time=0.018..4.820 rows=4200 loops=1)
  Filter: (created_at >= '2024-01-01 00:00:00+00'::timestamptz)
Execution Time: 5.140 ms
```

### 2. Partial Indexes (Index Only the Rows You Query)

A **partial index** adds a `WHERE` filter directly inside `CREATE INDEX`, indexing only the slice of rows you actually query.

> **Analogy:** _A VIP guest list instead of printing all 80,000 stadium ticket holders._
>
> If 99% of orders in your database are `"COMPLETED"`, and your background workers only ever query for `"PENDING"` orders (1% of the table), why index the 99%? A partial index only includes rows that meet a `WHERE` condition.
> If 99% of your orders are `'COMPLETED'` and your job queue only polls for the 1% that are `'PENDING'`, why index all 99% of finished orders?

```text
+--------------------------------------------------------------------------+
|                              PARTIAL INDEX                               |
+--------------------------------------------------------------------------+
|  Table: 10,000,000 Orders                                                |
|  ├── 9,900,000 rows: status = 'COMPLETED' (Ignored! 0 index bytes used)  |
|  └──   100,000 rows: status = 'PENDING'   (Indexed in tiny fast B-Tree)  |
+--------------------------------------------------------------------------+
┌─────────────────────────────────────────────────────────────────────────┐
│                             PARTIAL INDEX                               │
├─────────────────────────────────────────────────────────────────────────┤
│  orders table: 10,000,000 rows                                          │
│   ├── 9,900,000 rows: status = 'COMPLETED'  (0 bytes in partial index!) │
│   └──   100,000 rows: status = 'PENDING'    (Indexed in tiny B-Tree)    │
└─────────────────────────────────────────────────────────────────────────┘
```

```sql
CREATE TABLE orders (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    customer_id BIGINT NOT NULL,
    status TEXT NOT NULL,
    total_amount NUMERIC(10,2) NOT NULL
);

-- Partial index covering ONLY pending orders:
CREATE INDEX idx_orders_pending ON orders (customer_id)
-- Index ONLY pending orders:
CREATE INDEX idx_orders_pending
ON orders (customer_id)
WHERE status = 'PENDING';

-- Uses index:
-- Uses idx_orders_pending (query proves status = 'PENDING'):
EXPLAIN ANALYZE
SELECT * FROM orders WHERE customer_id = 500 AND status = 'PENDING';
```

-- Does NOT use index (falls back to table scan or other indexes):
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

- **Benefits:** Massive disk and memory savings (often 90%+ smaller) and zero write penalty when updating completed orders.
  **Output:**

### Expression / Functional Indexes

```text
Seq Scan on orders  (cost=0.00..285.00 rows=12 width=48) (actual time=0.045..4.110 rows=12 loops=1)
  Filter: ((customer_id = 500) AND (status = 'COMPLETED'::text))
Execution Time: 4.215 ms
```

#### The Real-World Analogy

- **Benefits:** Huge disk/RAM savings (often 90%+ smaller) and **zero index write cost** when inserting or updating `'COMPLETED'` orders! Just remember that queries **must** include matching filter conditions (`WHERE status = 'PENDING'`) so Postgres knows it is safe to use the partial index.

> **Analogy:** _Pre-translating names so you don't translate them on every lookup._

### 3. Expression (Functional) Indexes (Index Computed Values)

Normally an index stores raw column values (`last_name`). An **index on an expression** (also called a **functional index**) computes a formula or function (`LOWER(last_name)`, `DATE_TRUNC('day', created_at)`, or `price * quantity`) and stores that computed result inside the index tree.

> **Analogy:** _A pre-lowercased phone book._
>
> If users type `"Alice@Example.Com"`, `"alice@example.com"`, or `"ALICE@EXAMPLE.COM"`, running `WHERE LOWER(email) = 'alice@example.com'` requires PostgreSQL to calculate `LOWER()` on all 10 million rows. An expression index pre-calculates the lowercase values into the index tree.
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
-- Create an index on the evaluated expression:
CREATE INDEX idx_users_lower_email ON users (LOWER(email));

-- Fast Index Scan:
EXPLAIN ANALYZE
SELECT * FROM users WHERE LOWER(email) = 'john_doe@example.com';
SELECT customer_id, first_name, last_name
FROM customer
WHERE last_name = 'Purdy';
```

**Output:**

```text
Index Scan using idx_users_lower_email on users  (cost=0.29..8.30 rows=1 width=57) (actual time=0.032..0.033 rows=1 loops=1)
  Index Cond: (lower((email)::text) = 'john_doe@example.com'::text)
Planning Time: 0.110 ms
Execution Time: 0.048 ms
                                  QUERY PLAN
-------------------------------------------------------------------------------
 Index Scan using idx_last_name on customer  (cost=0.28..8.29 rows=1 width=17)
   Index Cond: ((last_name)::text = 'Purdy'::text)
(2 rows)
```

## When NOT to Add an Index (Anti-Patterns and Traps)

Matching the raw column directly uses `idx_last_name` cleanly (`333 | Andrew | Purdy`).

Indexes are not free. Every index adds overhead that must be balanced against query performance.

#### Step 2: Wrapping the Column in LOWER() Breaks the Regular Index

```sql
EXPLAIN
SELECT customer_id, first_name, last_name
FROM customer
WHERE LOWER(last_name) = 'purdy';
```

**Output:**

```text
+--------------------------------------------------------------------------+
|                         THE COST OF AN INDEX                             |
+--------------------------------------------------------------------------+
|  1. Write Amplification: Every INSERT, UPDATE, or DELETE on the table    |
|     must also write to and rebalance every single index on that table.   |
|  2. Memory Consumption: Unused indexes compete with active tables for    |
|     valuable RAM in PostgreSQL's shared_buffers cache.                   |
|  3. Disk Storage: On write-heavy tables, index storage can easily exceed |
|     the physical size of the table itself!                               |
+--------------------------------------------------------------------------+
                        QUERY PLAN
----------------------------------------------------------
 Seq Scan on customer  (cost=0.00..17.98 rows=3 width=17)
   Filter: (lower((last_name)::text) = 'purdy'::text)
(2 rows)
```

### Avoid Adding an Index in These Scenarios:

Once `last_name` is wrapped inside `LOWER(...)`, `idx_last_name` is useless—PostgreSQL falls back to a full **`Seq Scan`**.

#### 1. Small Tables (< a few thousand rows)

#### Step 3: Create and Verify the Expression Index

If a table has only a few hundred rows, it fits into just 3 or 4 contiguous 8 KB disk pages. Traversing an index requires reading root, branch, leaf, and heap pages—more total I/O than just reading the table sequentially. PostgreSQL's planner will **ignore the index** and choose a `Seq Scan` anyway, meaning the index only wastes disk space and slows down writes.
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

PostgreSQL immediately picks **`Bitmap Index Scan on idx_ic_last_name`**! (The same index also accelerates `ORDER BY LOWER(last_name)` sorting queries.)

#### Common Rules and Pitfalls for Expression Indexes

1. **Exact expression match required:** Indexing `LOWER(last_name)` will **not** help `WHERE UPPER(last_name) = 'PURDY'`. Write your `WHERE` / `ORDER BY` using the exact same expression as `CREATE INDEX`.
2. **Double parentheses for formulas and operators:** A single function call needs one pair of parentheses (`ON customer (LOWER(last_name))`), whereas math formulas or JSON operators (`*`, `+`, `->>`) require **double parentheses**:
   ```sql
   CREATE INDEX idx_line_total ON order_items ((price * quantity));
   ```
3. **Functions must be `IMMUTABLE`:** Postgres rejects functions whose result changes with time (such as `NOW()` or `RANDOM()`), because an index stores pre-computed results on disk that must remain valid tomorrow.
4. **Write cost trade-off:** Postgres evaluates the expression on every `INSERT` and `UPDATE`. Use expression indexes when fast reads outweigh bulk write speed.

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
); -- 195 rows (~2 disk pages)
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
Planning Time: 0.085 ms
Execution Time: 0.036 ms
-- Notice: idx_countries_name was completely IGNORED!
-- idx_countries_name was ignored because Seq Scan is faster!
```

```text
+--------------------------------------------------------------------------+
|               SMALL TABLE: SEQ SCAN BEATS INDEX SCAN                     |
+--------------------------------------------------------------------------+
|  Sequential Scan (2 contiguous reads):                                   |
|  [ Heap Page 1 ] ──> [ Heap Page 2 ] ──> Done! (0.02 ms)                 |
|                                                                          |
|  Index Scan (3+ scattered reads, if forced):                             |
|  [ Index Root ] ──> [ Index Leaf ] ──> [ Heap Page 2 ] (More I/O!)       |
+--------------------------------------------------------------------------+
```

### 2. Low-Cardinality Columns (Few Distinct Values)

#### 2. Low-Cardinality Columns (e.g., Boolean `is_active`, `gender`)

**Cardinality** simply means "how many different distinct values a column has." A boolean column (`is_active`: 50% `true`, 50% `false`) has **very low cardinality**. Fetching 50% of a table through an index would visit almost every heap page repeatedly via random I/O, so Postgres picks a clean linear `Seq Scan` instead.

If a column has only 2 distinct values (50% `true`, 50% `false`), an index lookup would still need to fetch half the rows in the table via random heap jumps. PostgreSQL's planner knows that reading 50% of a table via random I/O is far slower than a single linear `Seq Scan`, so it ignores the index. _(Exception: Use a **Partial Index** if 99% of rows are `true` and you only query the 1% `false`.)_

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
-- Planner rejects idx_users_is_active because selectivity is too low (50%)!
-- Planner skips idx_users_is_active because 50% of rows match!
```

```text
+--------------------------------------------------------------------------+
|            LOW CARDINALITY: RANDOM I/O vs. SEQUENTIAL SWEEP              |
+--------------------------------------------------------------------------+
|  Index Scan (50% match):                                                 |
|  [ Leaf ] ─┬─> Heap Page 1 (Row 2)                                       |
|            ├─> Heap Page 1 (Row 5)  <-- Visits almost EVERY heap page    |
|            ├─> Heap Page 2 (Row 1)      multiple times via random jumps! |
|            └─> Heap Page 3 (Row 4)                                       |
|                                                                          |
|  Seq Scan (chosen by planner):                                           |
|  [ Page 1 ] ──> [ Page 2 ] ──> [ Page 3 ]  (1 clean linear pass)         |
+--------------------------------------------------------------------------+
```

_(Exception: If 99% of rows are `true` and you only query the rare 1% `false`, use a **Partial Index** `WHERE is_active = false`.)_

#### 3. Write-Heavy / Ingestion Tables with Rare Reads

### 3. Write-Heavy Ingestion Tables with Rare Reads

Tables logging clickstreams, telemetry, or ingestion buffers often receive thousands of `INSERT`s per second while being queried only once a night in a bulk batch. Every extra index forces PostgreSQL to update and WAL-log multiple B-Trees on every single row inserted, turning fast append-only writes into a bottleneck.
Clickstream logs or event buffers receive thousands of `INSERT`s per second while being queried maybe once a night. Every extra index forces PostgreSQL to update another tree and write extra entries to its **WAL (Write-Ahead Log, Postgres's crash-recovery journal)** on every single row inserted:

```sql
CREATE TABLE clickstream_events (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    user_id BIGINT,
    page_url TEXT,
    referrer TEXT,
    created_at TIMESTAMPTZ DEFAULT now()
);

-- Anti-pattern: Adding 4 speculative indexes on an ingest-heavy table
-- Anti-pattern: Adding 4 speculative indexes to an ingest-heavy table
CREATE INDEX idx_click_user ON clickstream_events (user_id);
CREATE INDEX idx_click_url  ON clickstream_events (page_url);
CREATE INDEX idx_click_ref  ON clickstream_events (referrer);
CREATE INDEX idx_click_time ON clickstream_events (created_at);

-- Bulk insert 100,000 rows:
-- Result on bulk insert of 100,000 rows:
-- With 0 extra indexes: ~180 ms
-- With 4 extra B-Tree indexes: ~920 ms (5x slower writes + 4x WAL volume!)
-- With 4 extra B-Tree indexes: ~920 ms (5x slower inserts + 4x WAL write volume!)
```

```text
+--------------------------------------------------------------------------+
|               WRITE AMPLIFICATION ON INGEST-HEAVY TABLES                 |
+--------------------------------------------------------------------------+
|  INSERT 1 Row into `clickstream_events`                                  |
|         │                                                                |
|         ├──> Write to Table Heap (1x)                                    |
|         ├──> Update PK B-Tree (1x)                                       |
|         ├──> Update idx_click_user (2x)  ─┐                              |
|         ├──> Update idx_click_url  (3x)   │  4x extra page splits,       |
|         ├──> Update idx_click_ref  (4x)   │  WAL writes & lock contention|
|         └──> Update idx_click_time (5x)  ─┘                              |
+--------------------------------------------------------------------------+
```

### 4. Columns Only Used in SELECT (Never in WHERE, JOIN, or ORDER BY)

#### 4. Columns Never Used in Filtering, Joining, or Sorting

Indexes only help **locate, join, or sort rows** (`WHERE`, `JOIN ON`, `ORDER BY`, `GROUP BY`). Adding an index on `bio` just because your query runs `SELECT username, bio WHERE username = ...` wastes 100% of its disk and write cost:

Indexes are only used to locate, join, or sort rows (`WHERE`, `JOIN ON`, `ORDER BY`, `GROUP BY`). Indexing a column that only ever appears in the `SELECT` list gives zero query speedup—PostgreSQL already has to visit the table heap for the matching row anyway (unless you intentionally build a covering index with `INCLUDE`).

```sql
CREATE INDEX idx_users_bio ON users (bio); -- `bio` is never in WHERE/ORDER BY
CREATE INDEX idx_users_bio ON users (bio); -- Never appears in WHERE or ORDER BY!

-- Query filters on `username`, only reads `bio` in SELECT:
EXPLAIN ANALYZE
SELECT username, bio FROM users WHERE username = 'user_4200';
```

**Output:**

```text
Index Scan using idx_users_username on users  (cost=0.29..8.30 rows=1 width=120) (actual time=0.031..0.032 rows=1 loops=1)
  Index Cond: ((username)::text = 'user_4200'::text)
-- `idx_users_bio` is NEVER touched; `bio` is fetched from the Heap Page!
-- idx_users_bio is untouched; `bio` is read directly from the heap page!
```

```text
+--------------------------------------------------------------------------+
|            UNUSED INDEX ON SELECT-ONLY COLUMN (`bio`)                    |
+--------------------------------------------------------------------------+
|  Query: SELECT username, bio FROM users WHERE username = 'user_4200';    |
|                                                                          |
|  [ idx_users_username ] ──> Finds TID (Page 42, Slot 7)                  |
|                                  │                                       |
|                                  v                                       |
|                           [ Heap Page 42 ] ──> Reads `bio` directly!     |
|                                                                          |
|  [ idx_users_bio ] ──> Sits idle on disk (0 scans, 100% write overhead)  |
+--------------------------------------------------------------------------+
```

_(Note: If you intentionally want to skip reading the table heap altogether for an "Index-Only Scan," use `CREATE INDEX ... ON users (username) INCLUDE (bio);` rather than indexing `bio` on its own.)_

#### 5. Redundant Duplicate Indexes

### 5. Redundant Duplicate Prefix Indexes

Because a composite B-Tree index `(tenant_id, created_at)` is sorted first by `tenant_id`, it can already serve every query that filters solely on `tenant_id`. Creating a separate standalone index on `(tenant_id)` is 100% redundant—it doubles RAM consumption in `shared_buffers` and doubles write I/O for zero benefit.
Remember the **Leftmost Rule**: a composite index on `(tenant_id, created_at)` is already sorted by `tenant_id` first, so it already handles `WHERE tenant_id = 10`. Creating a second standalone index on `(tenant_id)` doubles RAM and write overhead for nothing!

```sql
-- Existing composite index:
-- Existing composite index already handles tenant_id lookups:
CREATE INDEX idx_orders_tenant_created ON orders (tenant_id, created_at);

-- Redundant index (REMOVE THIS!):
-- Redundant waste (drop this!):
CREATE INDEX idx_orders_tenant_only ON orders (tenant_id);

-- Check unused/redundant index scans in PostgreSQL:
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
 idx_orders_tenant_only    |        0 | 21 MB  <-- Pure waste!
 idx_orders_tenant_only    |        0 | 21 MB   <-- Pure waste!
```

```text
+--------------------------------------------------------------------------+
|                 REDUNDANT PREFIX INDEX WASTE                             |
+--------------------------------------------------------------------------+
|  idx_orders_tenant_created:  (tenant_id, created_at)  [42 MB]            |
|  ├── Serves: WHERE tenant_id = 10 AND created_at > ...  ✅               |
|  └── Serves: WHERE tenant_id = 10                       ✅               |
|                                                                          |
|  idx_orders_tenant_only:     (tenant_id)              [21 MB]            |
|  └── Serves: WHERE tenant_id = 10  (Already covered above!) ❌ WASTED RAM|
+--------------------------------------------------------------------------+
```

---

## Decision Flowchart: Which Index Should You Choose?

## Choosing the Right Index

### Index Decision Flowchart

```text
                                  [ Index Decision Tree ]
                                             │
                          What type of data and query are you running?
                                             │
      ┌────────────────────────┬─────────────┴────────────┬────────────────────────┐
      │                        │                          │                        │
      v                        v                          v                        v
[ Numbers / Dates /      [ Multi-Value Elements:    [ Spatial / GIS /      [ Huge Append-Only
  Strings / Foreign Keys ] Arrays, JSONB, Text ]     Overlap Ranges ]       Time-Series Table ]
      │                        │                          │                        │
  Does it require range,       │                      Does it require              │
  sorting, or equality?        v                      nearest neighbor or          │
      │                  [ GIN INDEX ]                geometric overlap?           v
      │                  • jsonb @> '{"id":1}'             │                 [ BRIN INDEX ]
      │                  • tags @> ARRAY['web']            v                 • 10M+ rows
      │                  • Full-text search (tsvector) [ GiST INDEX ]        • Sequential timestamps
      │                                                • PostGIS points      • Tiny RAM footprint (64KB)
      ├────────────────────────┐                       • Range overlaps
      │                        │                         (tsrange &&)
      v                        v
[ B-TREE INDEX ]        [ HASH INDEX ]
(Default choice for     (Rare: Only if column
 95% of queries)         is long string AND
• Equality (=)           queries ONLY use =)
• Range (<, >, BETWEEN)
• ORDER BY sorting
• Pattern (LIKE 'abc%')
```

┌─────────────────────────────────────────────────────────────────────────┐
│ WHICH INDEX SHOULD I USE? │
└─────────────────────────────────────────────────────────────────────────┘

```mermaid
flowchart TD
    Start["New Index Decision"] --> Q1{"Is table massive (10M+ rows) and physically sorted by time/ID?"}
    Q1 -- "Yes" --> BRIN["Use BRIN Index<br/>(Ultra-compact, range summaries)"]
    Q1 -- "No" --> Q2{"Are you indexing JSONB, Arrays, or Full-Text?"}

    Q2 -- "Yes" --> GIN["Use GIN Index<br/>(Inverted index for multi-value elements)"]
    Q2 -- "No" --> Q3{"Are you indexing GIS points, shapes, or overlapping ranges?"}

    Q3 -- "Yes" --> GiST["Use GiST Index<br/>(Spatial bounding boxes, nearest-neighbor)"]
    Q3 -- "No" --> Q4{"Is it a long string queried strictly with exact equality (=)?"}

    Q4 -- "Yes" --> Hash["Use Hash Index<br/>(O(1) exact match, no sorting)"]
    Q4 -- "No" --> Q5{"Do queries only target a small subset (e.g. status='PENDING')?"}

    Q5 -- "Yes" --> Partial["Use Partial B-Tree Index<br/>(CREATE INDEX ... WHERE ...)"]
    Q5 -- "No" --> BTree["Use Standard B-Tree Index<br/>(Default: Equality, Ranges, Sorting)"]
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

## Master Index Comparison Table

### Master Index Comparison Table

| Index Type     | Underlying Algorithm               | Supported Operators                                                        | Best Use Cases                                                 | Trade-offs & Limitations                                  |
| :------------- | :--------------------------------- | :------------------------------------------------------------------------- | :------------------------------------------------------------- | :-------------------------------------------------------- |
| **B-Tree**     | Balanced Tree                      | `=`, `<`, `<=`, `>`, `>=`, `BETWEEN`, `LIKE 'prefix%'`, `ORDER BY`         | Primary keys, foreign keys, dates, names, general filtering    | Larger disk size than BRIN; moderate write overhead       |
| **Hash**       | 32-bit Hash Table                  | `=` only                                                                   | Exact match on long strings, UUIDs, or hashes                  | No range support, no sorting, cannot be composite         |
| **GiST**       | Generalized Search Tree            | Overlaps (`&&`), Contains (`@>`), Distance (`<->`), Geometric              | PostGIS spatial queries, nearest neighbor, calendar ranges     | Slower build and update times than B-Tree                 |
| **GIN**        | Inverted Index                     | Contains (`@>`), Overlaps (`&&`), Key exists (`?`), Text (`@@`)            | JSONB documents, tag arrays, document full-text search         | High write overhead; larger disk size                     |
| **BRIN**       | Block Range Min/Max                | `=`, `<`, `<=`, `>`, `>=`, `BETWEEN`                                       | Giant append-only tables (10M+ rows), audit logs, sensor pings | Ineffective if data is not physically ordered on disk     |
| **Partial**    | Filtered B-Tree                    | Same as underlying type                                                    | Skewed data (e.g. 99% inactive, 1% active)                     | Only speeds up queries matching the `WHERE` clause        |
| **Expression** | Computed B-Tree                    | Same as underlying type                                                    | Case-insensitive search (`LOWER()`), dates (`DATE_TRUNC`)      | Write penalty when computing expressions during insert    |
| Index Type     | How It Organizes Data              | Supported Operators                                                        | Best Use Cases                                                 | Main Trade-Off                                            |
| :---           | :---                               | :---                                                                       | :---                                                           | :---                                                      |
| **B-Tree**     | Balanced sorted tree               | `=`, `<`, `<=`, `>`, `>=`, `BETWEEN`, `LIKE 'abc%'`, `ORDER BY`, `IS NULL` | Primary keys, foreign keys, dates, names, general filtering    | Larger than BRIN; cannot index JSONB internals            |
| **Hash**       | 32-bit hash buckets                | `=` only                                                                   | Long URLs, tokens, hashes with strict equality lookups         | No ranges, no `ORDER BY`, no `UNIQUE`, single-column only |
| **GiST**       | Nested bounding boxes / signatures | `&&`, `@>`, `<@`, `<->` (k-NN), `<<=`, `ILIKE '%x%'` (`pg_trgm`)           | Maps/GIS, calendar overlaps, double-booking prevention, IPs    | Slower build/updates than B-Tree                          |
| **GIN**        | Inverted list (`element -> rows`)  | `@>`, `<@`, `&&`, `?`, `?\|`, `?&`, `@@`, `@?`                             | `JSONB` documents, tag `ARRAY`s, Full-Text Search (`tsvector`) | Slower writes (multiple entries updated per row)          |
| **BRIN**       | Block range `MIN` / `MAX`          | `=`, `<`, `<=`, `>`, `>=`, `BETWEEN`                                       | Giant append-only tables (10M+ rows) sorted on disk            | Useless if rows are randomly updated or unordered         |
| **Partial**    | Filtered B-Tree                    | Same as underlying type                                                    | Skewed tables (99% done, only query 1% `PENDING`)              | Only speeds up queries matching the `WHERE` condition     |
| **Expression** | Computed B-Tree                    | Same as underlying type                                                    | Case-insensitive `LOWER()`, math formulas, `data ->> 'key'`    | Extra CPU on writes; function must be `IMMUTABLE`         |

---

## Index Management: Listing, Dropping, and Rebuilding Indexes

## Index Management: Inspecting, Dropping, and Rebuilding Indexes

Creating an index is not "set it and forget it." As your application grows and queries change, you need three routine maintenance skills:
Creating an index is not "set it and forget it." Over an app's lifetime, you regularly need three maintenance skills:

1. **Inspecting** what indexes already exist so you do not create redundant duplicates.
2. **Dropping** unused indexes so writes (`INSERT`, `UPDATE`, `DELETE`) stop paying an unnecessary tax.
3. **Rebuilding** indexes that became invalid, corrupted, or bloated over time.

> **Analogy:** Think of indexes like a library's card catalog drawers. Over time, as books are added, edited, and thrown away, you occasionally need to **take inventory** of the drawers (`pg_indexes` / `\d`), **throw out** drawers nobody uses (`DROP INDEX`), and **reprint** worn-out or misordered cards from scratch (`REINDEX`).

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

### 1. Listing and Inspecting Indexes

### 1. Listing Indexes with the pg_indexes SQL View

If you have used MySQL before, you might look for a `SHOW INDEXES` command. **PostgreSQL does not have a `SHOW INDEXES` command.** Instead, it exposes index metadata in two easy ways:
Unlike MySQL, **PostgreSQL does not have a `SHOW INDEXES` command.** Instead, you query the built-in **`pg_indexes`** view from any SQL client (app code, DBeaver, pgAdmin, or `psql`).

- **The `pg_indexes` system view**: A standard SQL query you can run from anywhere (application code, GUI tools like DBeaver/pgAdmin, or `psql`).
- **The `\d` meta-command in `psql`**: A fast terminal shortcut for interactive debugging.
  It has **5 columns**:

#### Viewing Indexes with the pg_indexes System View

`pg_indexes` is a built-in, read-only system view that lists every index in the current database using **5 human-readable columns**:

| Column | What It Shows | Why You Care |
| Column | What It Shows | Why You Need It |
| :--- | :--- | :--- |
| `schemaname` | Schema containing the table (usually `public`) | Lets you filter out Postgres's internal `pg_catalog` indexes |
| `tablename` | Name of the table the index belongs to | Find every index attached to a specific table |
| `indexname` | Name of the index (e.g. `customer_pkey`) | Exact name needed if you want to run `DROP INDEX` or `REINDEX` |
| `tablespace` | Tablespace storing the index (`NULL` = default) | Verify whether an index lives on a custom disk/tablespace |
| `indexdef` | Full `CREATE INDEX ...` SQL definition | Inspect index type (`btree`, `gin`), uniqueness, column order, or `WHERE` filter |
| `schemaname` | Schema owning the table (usually `public`) | Filter out internal `pg_catalog` / `pg_toast` system indexes |
| `tablename` | Table the index belongs to | Group or filter indexes per table |
| `indexname` | Index name (e.g. `customer_pkey`) | Needed for `DROP INDEX` or `REINDEX` |
| `tablespace` | Disk tablespace (`NULL` = database default) | Check where index files live on storage |
| `indexdef` | Full `CREATE INDEX ...` SQL statement | See index type (`btree`, `gin`), columns, `UNIQUE`, or `WHERE` filter |

> **Beginner Tip:** Always filter by `schemaname = 'public'` (or your app's schema name). Without it, `pg_indexes` also lists dozens of PostgreSQL's own internal `pg_catalog` and `pg_toast` indexes, which clutters the output.
> **Example A: List all indexes in the `public` schema (all 5 columns)**

**Example 1: List all indexes in the `public` schema (all 5 columns)**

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

Notice how `tablespace` is blank (`NULL`) because all of these indexes live in the database's default tablespace, and `indexdef` gives you the exact SQL recipe used to build each one.
**Example B: Filter indexes for one table (`customer`)**

**Example 2: Show all indexes on one specific table (`customer`)**

```sql
SELECT
    indexname,
    indexdef
FROM
    pg_indexes
WHERE
    schemaname = 'public'
    AND tablename = 'customer';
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

**Example 3: Find indexes for tables matching a pattern (`LIKE 'c%'`)**
**Example C: Find indexes across tables starting with `'c'` (`LIKE 'c%'`)**

If you want to inspect all tables whose names start with `c` (such as `category`, `city`, `country`, `customer`), use `LIKE` on `tablename`:

```sql
SELECT
    tablename,
    indexname,
    indexdef
FROM
    pg_indexes
WHERE
    schemaname = 'public'
    AND tablename LIKE 'c%'
ORDER BY
    tablename,
    indexname;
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

#### Quick Inspection in psql Using Meta-Commands

### 2. Quick Inspection in psql Using Meta-Commands

When you are already inside the `psql` terminal, `\d` ("describe") is much faster than typing a `SELECT` query.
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

Notice everything `\d` gives you in one glance:

- **Columns & types** at the top.
- **`Indexes:`** showing each index name, whether it is a `PRIMARY KEY` / `UNIQUE`, the index type (`btree`), and the indexed column(s). (If an index failed during `CREATE INDEX CONCURRENTLY`, Postgres also prints `INVALID` right here!)
- **`Foreign-key constraints:`**, **`Referenced by:`**, and **`Triggers:`** right below so you understand how the table relates to the rest of the database.
  Other useful `psql` shortcuts:
- `\di`: Lists all indexes in your schema search path.
- `\di+`: Same list, plus the **disk size** of every index!
- _Bonus:_ If a `CREATE INDEX CONCURRENTLY` failed mid-way, `\d` marks that broken index with **`INVALID`** right in the `Indexes:` list.

Other handy `psql` shortcuts:

- `\d+ customer`: Shows the exact same info plus column storage details.
- `\di`: Lists all indexes in your current schema search path across all tables.
- `\di+`: Same list, plus the **disk size** of each index (great for spotting huge indexes!).

| Tool                         | Best Used When                                                                                       |
| :--------------------------- | :--------------------------------------------------------------------------------------------------- |
| `SELECT ... FROM pg_indexes` | Writing SQL scripts, filtering with `WHERE`, running from GUI clients (DBeaver, pgAdmin) or app code |
| `\d table_name` / `\di+`     | Exploring interactively in `psql`, checking disk size, or seeing constraints + indexes together      |
| `SELECT ... FROM pg_indexes` | GUI tools (DBeaver, pgAdmin), scripts, custom `WHERE` filters, exporting `CREATE INDEX` SQL          |
| `\d table` / `\di+`          | Interactive debugging in `psql` or quickly checking disk sizes                                       |

---

### 3. Dropping Unused Indexes (DROP INDEX)

### 2. Dropping Unused Indexes (DROP INDEX)

Removing unused or duplicate indexes speeds up writes (`INSERT`/`UPDATE`/`DELETE`) and frees RAM and disk space:

Every extra index comes with a hidden cost:

- Every `INSERT`, `UPDATE`, and `DELETE` on the table must update **all** of its indexes, slowing writes down.
- Unused indexes occupy disk space and compete for precious RAM cache (`shared_buffers`).

When you find an index that queries never use (or a duplicate of another index), you remove it with `DROP INDEX`.

#### DROP INDEX Syntax and Options

```sql
DROP INDEX [ CONCURRENTLY ]
[ IF EXISTS ] index_name [, ...]
[ CASCADE | RESTRICT ];
```

Here is what each option does:

- **`IF EXISTS`**: Prints a friendly `NOTICE` instead of throwing an error if the index is already gone. Great habit for migrations!
- **`RESTRICT` (default)**: Refuses to drop the index if a constraint depends on it.
- **`CASCADE`**: Also drops dependent objects automatically (use with extreme care in production!).
- **`CONCURRENTLY`**: Drops the index safely without blocking live user queries.

- **`IF EXISTS`**: Does not throw an error if the index is already missing; instead, Postgres prints a polite `NOTICE` and moves on. Always use this in migration scripts!
- **`index_name [, ...]`**: One index name (or several comma-separated names when doing a regular drop).
- **`RESTRICT` (default)**: Refuses to drop the index if other database objects depend on it (for example, a constraint).
- **`CASCADE`**: Automatically drops dependent objects too. Be careful—if you didn't expect anything to depend on an index, `CASCADE` could silently remove a constraint!
- **`CONCURRENTLY`**: Drops the index without locking out live reads (`SELECT`) and writes (`INSERT`, `UPDATE`, `DELETE`) on the table.
  > **Why can't `DROP INDEX` remove a Primary Key or `UNIQUE` constraint index?**
  > Indexes named `*_pkey` belong to a table constraint. Drop the constraint itself instead (`ALTER TABLE customer DROP CONSTRAINT customer_pkey;`).

> **Why can't `DROP INDEX` delete a Primary Key's index directly?**
> Indexes named `*_pkey` or created by a `UNIQUE` constraint are _owned_ by that constraint. If you try `DROP INDEX customer_pkey;`, Postgres blocks you and tells you to run `ALTER TABLE customer DROP CONSTRAINT customer_pkey;` instead.

#### How Locking Works: Normal DROP INDEX vs. CONCURRENTLY

#### How DROP INDEX Locking Works: Normal vs. CONCURRENTLY

This is one of the most important production lessons in PostgreSQL:

```text
Regular: DROP INDEX idx_actor_first_name;
Normal: DROP INDEX idx_actor_first_name;
┌─────────────────────────────────────────────────────────────────────────┐
│ Acquires an ACCESS EXCLUSIVE lock on the table                          │
│ Acquires ACCESS EXCLUSIVE lock on the table                             │
│   ──► Blocks ALL reads (SELECT) AND ALL writes (INSERT/UPDATE/DELETE)   │
│   ──► Instant on a tiny local DB, RISKY on a busy production table!     │
│   ──► Fast locally, RISKY outage hazard on busy production tables!      │
└─────────────────────────────────────────────────────────────────────────┘

Production-Safe: DROP INDEX CONCURRENTLY idx_actor_first_name;
┌─────────────────────────────────────────────────────────────────────────┐
│ Waits politely for in-flight transactions using the index to finish     │
│ Waits politely for active transactions using the index to finish        │
│   ──► Incoming SELECT, INSERT, UPDATE, DELETE keep running normally     │
│   ──► Takes longer to complete, but causes ZERO downtime for users      │
│   ──► Takes slightly longer, but causes ZERO downtime for live traffic  │
└─────────────────────────────────────────────────────────────────────────┘
```

**Important rules when using `DROP INDEX CONCURRENTLY`:**

1. **Cannot run inside a transaction block** (`BEGIN; ... COMMIT;`). If your migration runner wraps every file in a transaction automatically, `DROP INDEX CONCURRENTLY` will fail until you disable transactions for that migration.
2. **Cannot use `CASCADE`** together with `CONCURRENTLY`.
3. **Only one index at a time**: Unlike regular `DROP INDEX idx_a, idx_b;`, you must drop indexes one statement at a time with `CONCURRENTLY`.
   **Three rules for `DROP INDEX CONCURRENTLY`:**
4. **Cannot run inside a transaction block** (`BEGIN; ... COMMIT;`).
5. **Cannot be combined with `CASCADE`**.
6. **One index per statement** (unlike regular `DROP INDEX idx_a, idx_b;`).

#### Example: Spotting an Unused Index with EXPLAIN and Dropping It

Suppose someone created an index on `actor(first_name)`:
Suppose someone added an index on `actor(first_name)`, and we inspect a query using `EXPLAIN`:

```sql
CREATE INDEX idx_actor_first_name
ON actor (first_name);
```

CREATE INDEX idx_actor_first_name ON actor (first_name);

Now we check how PostgreSQL executes a lookup for `'John'` using `EXPLAIN`:

```sql
EXPLAIN
SELECT
    actor_id,
    first_name,
    last_name
FROM
    actor
WHERE
    first_name = 'John';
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

Look closely at that first line: **`Seq Scan on actor`**. Why did PostgreSQL ignore `idx_actor_first_name`?
Because `actor` only has ~200 rows, fitting in just 1–2 disk pages. Scanning the whole table in one sequential pass is actually _cheaper_ than opening the B-Tree index first and then jumping back to the table!
PostgreSQL chose `Seq Scan` and completely ignored `idx_actor_first_name` (the `actor` table only has ~200 rows!). Keeping an unused index only hurts writes, so let's remove it:

Since the planner ignores this index, keeping it around only slows down writes. Let's drop it:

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

And if you are dropping an unused index on a **live production table** with active traffic, add `CONCURRENTLY`:

### 4. Rebuilding Indexes (REINDEX)

```sql
DROP INDEX CONCURRENTLY IF EXISTS idx_actor_first_name;
```

Over time, an index can become unhealthy and need a clean rebuild from scratch with **`REINDEX`**:

1. **`INVALID` indexes:** Created if `CREATE INDEX CONCURRENTLY` fails or is cancelled mid-way.
2. **Severe index bloat:** Heavy `UPDATE`/`DELETE` churn leaves B-Tree pages half-empty; rebuilding packs them tight again.
3. **Corruption or OS locale updates:** Storage errors or OS glibc collation changes affecting text sorting.
4. **Moving tablespaces:** Relocating indexes to faster storage.

If you want to drop **multiple** unused indexes at once in a maintenance window (without `CONCURRENTLY`), pass a comma-separated list:

```sql
DROP INDEX IF EXISTS idx_actor_first_name, idx_old_email;
```

---

### 3. Rebuilding Indexes (REINDEX)

Normally PostgreSQL keeps indexes in sync automatically. However, over time or after unusual events, an index may need to be rebuilt from scratch using `REINDEX`:

1. **Corrupted indexes**: Hardware glitches, power loss, or storage bugs can leave an index page corrupted.
2. **`INVALID` indexes**: If `CREATE INDEX CONCURRENTLY` fails, crashes, or gets cancelled midway, Postgres leaves behind an `INVALID` index. Queries refuse to use it, yet writes still slow down updating it!
3. **Severe index bloat**: Heavy `UPDATE` and `DELETE` churn leaves many half-empty pages inside a B-Tree. Rebuilding repacks the tree tightly, shrinking disk usage and making scans faster.
4. **OS / collation changes or disk moves**: Moving indexes to a faster SSD tablespace, or fixing text index ordering after an OS locale/glibc upgrade.

> **Analogy:** If `DROP INDEX` throws away an unused filing drawer, `REINDEX` **creates a fresh, neatly packed drawer** by re-reading the table's current rows, then swaps the old messy drawer out for the crisp new one.

#### REINDEX Syntax and Targets

```sql
REINDEX [ ( option [, ...] ) ] { INDEX | TABLE | SCHEMA | DATABASE | SYSTEM } name;
```

You can choose how wide the rebuild scope should be:

| Target     | Example                        | What Gets Rebuilt                                         |
| :--------- | :----------------------------- | :-------------------------------------------------------- |
| `INDEX`    | `REINDEX INDEX idx_last_name;` | One specific index                                        |
| `TABLE`    | `REINDEX TABLE film;`          | All indexes on `film` (and its TOAST table, if any)       |
| `SCHEMA`   | `REINDEX SCHEMA public;`       | Every index across all tables in the `public` schema      |
| `DATABASE` | `REINDEX DATABASE dvdrental;`  | Every user index in the `dvdrental` database              |
| `SYSTEM`   | `REINDEX SYSTEM dvdrental;`    | Indexes on Postgres's internal `pg_catalog` system tables |
| `SCHEMA`   | `REINDEX SCHEMA public;`       | Every index across all tables in `public`                 |
| `DATABASE` | `REINDEX DATABASE dvdrental;`  | Every user index in that database                         |
| `SYSTEM`   | `REINDEX SYSTEM dvdrental;`    | Postgres's own internal `pg_catalog` indexes              |

#### Useful REINDEX Options (VERBOSE, TABLESPACE, CONCURRENTLY)

**Key options inside `( ... )`:**

- **`VERBOSE`**: Prints progress (`INFO:` + elapsed time) as each index finishes rebuilding.
- **`TABLESPACE new_space`**: Moves rebuilt indexes to another disk tablespace.
- **`CONCURRENTLY`**: Rebuilds online without blocking live `SELECT`, `INSERT`, `UPDATE`, or `DELETE` traffic (builds a fresh copy alongside the old one and swaps atomically; uses ~2x index disk space temporarily and **cannot run inside a transaction block**).

Inside the optional `( ... )` list before the target, you can pass one or more options:
**Example: Rebuild all indexes on `film` online with progress details**

- **`VERBOSE`**: Prints an `INFO` progress line for every index rebuilt, plus elapsed CPU and wall-clock time. Great when rebuilding large tables so you know Postgres isn't frozen.
- **`TABLESPACE new_tablespace`**: Moves the rebuilt index(es) into a different tablespace (for instance, migrating indexes onto faster NVMe storage).
- **`CONCURRENTLY`**: Rebuilds the index **without blocking normal `SELECT`, `INSERT`, `UPDATE`, or `DELETE` queries** during the heavy build phase.
  - _Trade-off 1_: It takes longer than a regular `REINDEX` and briefly uses ~2x index disk space because the new copy is built alongside the old one before swapping.
  - _Trade-off 2_: Just like `DROP INDEX CONCURRENTLY`, it **cannot run inside a transaction block**, and still takes very brief lightweight locks at the beginning and end of the swap.

#### Example: Rebuilding Table Indexes with Progress Output

**Example 1: Rebuild a single broken or bloated index**

```sql
REINDEX INDEX CONCURRENTLY idx_actor_first_name;
```

**Example 2: Rebuild all indexes on `film` safely online with progress details**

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

Every index on `film`—including its primary key (`film_pkey`), GIN full-text index (`film_fulltext_idx`), foreign key indexes, and title index—is freshly rebuilt without causing downtime.

**Example 3: Rebuild an entire schema during a maintenance window**

```sql
REINDEX SCHEMA public;
```

#### Locking and Safety: REINDEX vs. Drop and Recreate

Beginners often ask: _"Why does `REINDEX` exist when I could just run `DROP INDEX` and `CREATE INDEX`?"_
Look at what happens to live application traffic in each approach:
Why use `REINDEX` instead of running `DROP INDEX` followed by `CREATE INDEX`?

```text
Option A: REINDEX TABLE film;  (Without CONCURRENTLY)
┌─────────────────────────────────────────────────────────────────────────┐
│ • Locks writes (INSERT / UPDATE / DELETE) on the table                  │
│ • Table reads using THAT index wait; sequential reads still work        │
│ • Works cleanly on PRIMARY KEY and UNIQUE constraints                   │
│ Option A: REINDEX TABLE film; (Non-concurrent)                          │
│  • Blocks writes (INSERT / UPDATE / DELETE) on `film`                   │
│  • Normal sequential reads allowed; queries needing THAT index wait     │
│  • Works cleanly on PRIMARY KEY and UNIQUE constraints                  │
└─────────────────────────────────────────────────────────────────────────┘

Option B: REINDEX (CONCURRENTLY) TABLE film;  (Best for Production!)
┌─────────────────────────────────────────────────────────────────────────┐
│ • Normal SELECT, INSERT, UPDATE, and DELETE keep running                │
│ • Builds the fresh index alongside the old one, then swaps atomically   │
│ • ZERO gap where queries suddenly lose their index!                     │
│ Option B: REINDEX (CONCURRENTLY) TABLE film;  (Best for Production!)    │
│  • Normal SELECT, INSERT, UPDATE, and DELETE keep running uninterrupted │
│  • Swaps old -> new atomically (ZERO gap where queries lose the index!) │
└─────────────────────────────────────────────────────────────────────────┘

Option C: DROP INDEX + CREATE INDEX  (Manual)
┌─────────────────────────────────────────────────────────────────────────┐
│ • Between DROP and CREATE finishing, the index DOES NOT EXIST           │
│     ──► Queries fall back to slow Seq Scans!                            │
│ • Cannot directly drop PRIMARY KEY / UNIQUE indexes without altering    │
│   the constraint first (which can also break foreign keys!)             │
│ Option C: DROP INDEX + CREATE INDEX (Manual)                            │
│  • Between DROP and CREATE finishing, the index DOES NOT EXIST          │
│      ──► Queries fall back to slow Seq Scans!                           │
│  • Fails directly on PRIMARY KEY / UNIQUE constraint indexes            │
└─────────────────────────────────────────────────────────────────────────┘
```

| Method | Blocks `SELECT`? | Blocks Writes (`INSERT`/`UPDATE`/`DELETE`)? | Works on PK / `UNIQUE` Indexes? | Gap Where Index Is Missing? |
| Method | Blocks `SELECT`? | Blocks Writes? | Works on PK / `UNIQUE`? | Gap Without Index? |
| :--- | :--- | :--- | :--- | :--- |
| **`REINDEX`** | Only queries using that index | **Yes** | **Yes** | No |
| **`REINDEX CONCURRENTLY`** | **No** (brief setup/swap locks only) | **No** (brief setup/swap locks only) | **Yes** | **No** |
| **`DROP INDEX` + `CREATE INDEX`** | **Yes** (during `DROP` + `CREATE` locks) | **Yes** | Not directly (must drop constraint) | **Yes** (slow queries in between) |
| **`DROP INDEX CONCURRENTLY` + `CREATE INDEX CONCURRENTLY`** | **No** | **No** | Not directly (must drop constraint) | **Yes** (slow queries while rebuilding) |
| **`DROP` + `CREATE`** | **Yes** | **Yes** | Not directly | **Yes** |
| **`DROP CONCURRENTLY` + `CREATE CONCURRENTLY`** | **No** | **No** | Not directly | **Yes** (slow queries during rebuild) |

> **Rule of Thumb:**
>
> - Need to rebuild an existing index on a **live production app**? Use `REINDEX (CONCURRENTLY) ...`.
> - Rebuilding inside an **offline maintenance window** or small dev DB? Plain `REINDEX ...` is faster and uses less temporary disk space.

### 5. Index Management Quick Cheat Sheet

#### Index Management Quick Cheat Sheet

| Goal                               | Command                                                 | Production Safe?              |
| :--------------------------------- | :------------------------------------------------------ | :---------------------------- |
| List all indexes via SQL           | `SELECT * FROM pg_indexes WHERE schemaname = 'public';` | Yes (read-only)               |
| List indexes on one table (`psql`) | `\d table_name`                                         | Yes (read-only)               |
| List all indexes + sizes (`psql`)  | `\di+`                                                  | Yes (read-only)               |
| Drop an unused index safely        | `DROP INDEX CONCURRENTLY IF EXISTS idx_name;`           | Yes (run outside transaction) |
| Rebuild one bloated/invalid index  | `REINDEX INDEX CONCURRENTLY idx_name;`                  | Yes (run outside transaction) |
| Rebuild all indexes on a table     | `REINDEX (VERBOSE, CONCURRENTLY) TABLE table_name;`     | Yes (run outside transaction) |

---

## Indexing JSONB Data (PostgreSQL JSON Indexes)

Modern applications often store flexible, semi-structured data (user preferences, product specs, API payloads, event metadata) inside PostgreSQL `JSONB` columns. While `JSONB` makes schema design flexible, filtering through thousands or millions of nested JSON objects can get slow fast if PostgreSQL has to open and inspect every row sequentially.

This section shows how PostgreSQL indexes `JSONB` data using **`GIN` (Generalized Inverted Index)**, how operator classes (`jsonb_ops` vs. `jsonb_path_ops`) change performance and size, and the most common beginner traps to avoid.

### Why Index JSONB Data and How GIN Fits In

First, why `JSONB` instead of `JSON`?

- `JSON` stores an exact copy of your raw input text, so Postgres has to **re-parse the string every time** you query it.
- `JSONB` ("Binary JSON") parses the JSON once when inserted and stores it in a decomposed binary tree format. Because it is already structured, **PostgreSQL can index individual keys, values, and paths inside a `JSONB` column using `GIN`**.

Remember from earlier that a **B-Tree** index expects one single value per cell (e.g., `price = 49.99`). A single `JSONB` cell, however, contains _many_ keys and values (`first_name`, `last_name`, nested `address.city`, tags, etc.). A **`GIN` (Generalized Inverted Index)** unpacks each JSON document into searchable pieces and maps each piece back to the rows containing it.

> **Analogy:** A B-Tree index is like looking up a book by its **Title**. A GIN index on a `JSONB` column is like indexing **every sticky note and keyword inside every chapter**—so you can ask _"Give me every customer whose JSON card says `city = Dallas`"_ without reading every file in the cabinet.

_(Aside: PostgreSQL also uses `GIN` for full-text search `tsvector` columns and PostgreSQL arrays like `TEXT[]`.)_

### Understanding GIN Operator Classes for JSONB

When you create a `GIN` index, you can optionally specify an **operator class**. Think of an operator class as the **rulebook** that decides:

1. **What entries** get written into the index on disk, and
2. **Which query operators** (`@>`, `?`, `@?`, `@@`) are allowed to use that index.

For `JSONB`, PostgreSQL gives you two GIN operator classes: **`jsonb_ops` (the default)** and **`jsonb_path_ops`**.

```text
Document:  {"address": {"city": "Dallas"}, "active": true}

┌─────────────────────────────────────────────────────────────────────────┐
│ 1. jsonb_ops (Default) — Indexes EVERY key and value separately         │
│   Entries stored: "address", "city", "Dallas", "active", true           │
│   Pros: Supports ALL JSONB operators (@>, @?, @@, ?, ?|, ?&)            │
│   Cons: Larger index size on disk                                       │
└─────────────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────────────┐
│ 2. jsonb_path_ops — Indexes only hashed FULL PATH -> VALUE pairs        │
│   Entries stored: hash("address"->"city"->"Dallas"), hash("active"->t)  │
│   Pros: Much SMALLER index & faster containment / JSONPath lookups      │
│   Cons: Does NOT support key-existence operators (?, ?|, ?&)            │
└─────────────────────────────────────────────────────────────────────────┘
```

Here are all built-in PostgreSQL `GIN` operator classes and the exact operators each one accelerates:

| Operator Class                 | Data Type  | Indexable Operators                                                                                                                                       | Notes                                                                                        |
| :----------------------------- | :--------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------- |
| **`jsonb_ops`** _(default)_    | `jsonb`    | `@>` `(jsonb, jsonb)`<br>`@?` `(jsonb, jsonpath)`<br>`@@` `(jsonb, jsonpath)`<br>`?` `(jsonb, text)`<br>`?\|` `(jsonb, text[])`<br>`?&` `(jsonb, text[])` | General-purpose default; supports both containment (`@>`) and key-existence (`?`) queries    |
| **`jsonb_path_ops`**           | `jsonb`    | `@>` `(jsonb, jsonb)`<br>`@?` `(jsonb, jsonpath)`<br>`@@` `(jsonb, jsonpath)`                                                                             | Smaller & faster for containment (`@>`) and JSONPath (`@?`, `@@`), especially on nested JSON |
| **`array_ops`** _(default)_    | `anyarray` | `&&`, `@>`, `<@`, `=`                                                                                                                                     | Array overlap, containment, and equality                                                     |
| **`tsvector_ops`** _(default)_ | `tsvector` | `@@` `(tsvector, tsquery)`                                                                                                                                | Full-text search queries                                                                     |

> **Beginner Rule of Thumb:**
>
> - Start with default **`jsonb_ops`** if you use key-existence checks like `WHERE data ? 'discount_code'` as well as containment queries (`@>`).
> - Switch to **`jsonb_path_ops`** if you **only** use `@>`, `@?`, or `@@`—you get a much smaller, faster index with lower memory usage!

### Three Ways to Index a JSONB Column

Depending on your queries, you have three clean ways to create a `GIN` index on a `JSONB` column:

```sql
-- 1. Whole-column default GIN (uses jsonb_ops)
--    Best general-purpose choice when using @>, ?, ?|, ?&, @?, @@
CREATE INDEX index_name
ON table_name
USING GIN (jsonb_column);

-- 2. Whole-column path-optimized GIN (uses jsonb_path_ops)
--    Smaller & faster if you ONLY query with @>, @?, or @@
CREATE INDEX index_name
ON table_name
USING GIN (jsonb_column jsonb_path_ops);

-- 3. Specific-field GIN expression index
--    Much smaller if queries only inspect one nested object/field inside data
CREATE INDEX index_name
ON table_name
USING GIN ((data -> 'field_name') jsonb_path_ops);
```

Notice the double parentheses in option #3: `USING GIN ((data -> 'field_name') ...)`. PostgreSQL requires outer parentheses whenever you index an expression rather than a plain column name.

### Step-by-Step Hands-On Examples (With EXPLAIN ANALYZE)

Let's walk through a realistic example using customer data (built from `customer`, `address`, `city`, and `country` tables) and measure the query plan before and after each index!

#### Step 1: Setting Up the Sample Table and Baseline Seq Scan

First, create a `customer_json` table holding each customer's profile and nested address as a single `JSONB` document:

```sql
CREATE TABLE customer_json (
    id SERIAL PRIMARY KEY,
    data JSONB NOT NULL
);
```

Next, populate `customer_json` using `jsonb_build_object(...)`:

```sql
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

Now query for the customer whose `first_name` is `'John'` using the `@>` ("contains") operator:

```sql
SELECT
    data ->> 'first_name' AS first_name,
    data ->> 'last_name' AS last_name,
    data ->> 'phone' AS phone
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

Let's check what PostgreSQL had to do under the hood using `EXPLAIN ANALYZE`:

```sql
EXPLAIN ANALYZE
SELECT
    data ->> 'first_name' AS first_name,
    data ->> 'last_name' AS last_name,
    data ->> 'phone' AS phone
FROM
    customer_json
WHERE
    data @> '{"first_name": "John"}';
```

**Output:**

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

With no index, PostgreSQL performs a **`Seq Scan`**: it opens all 599 rows, parses/checks every document, throws away 598 non-matching rows, and finishes in **0.128 ms**. On 5 million rows, this full scan would take seconds!

#### Step 2: Creating a Default GIN Index (jsonb_ops)

Now add a general-purpose `GIN` index on `customer_json(data)`:

```sql
CREATE INDEX customer_json_index
ON customer_json
USING GIN (data);
```

Run the exact same `EXPLAIN ANALYZE` query again:

```sql
EXPLAIN ANALYZE
SELECT
    data ->> 'first_name' AS first_name,
    data ->> 'last_name' AS last_name,
    data ->> 'phone' AS phone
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

Notice the difference:

- PostgreSQL switched from `Seq Scan` to **`Bitmap Index Scan on customer_json_index`** + **`Bitmap Heap Scan`**.
- Why a `Bitmap` scan? GIN indexes store matching row locations in a bitmap first and then fetch only those exact table pages (`Heap Blocks: exact=1`) in one tidy pass.
- Execution time dropped from **`0.128 ms`** down to **`0.045 ms`** (~2.8x faster even on a tiny 599-row sample table; on huge tables the speedup is 100x–1000x!).

#### Step 3: Using jsonb_path_ops and Avoiding the Text-Extraction Trap

Now let's replace the default index with **`jsonb_path_ops`** so the index stores compact hashed paths instead of every separate key:

```sql
DROP INDEX customer_json_index;

CREATE INDEX customer_json_index
ON customer_json
USING GIN (data jsonb_path_ops);
```

Re-run `EXPLAIN ANALYZE` on our containment query (`@>`):

```sql
EXPLAIN ANALYZE
SELECT
    data ->> 'first_name' AS first_name,
    data ->> 'last_name' AS last_name,
    data ->> 'phone' AS phone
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

The planner cost dropped even further (`12.82..16.84` vs `21.51..25.53`), and execution time fell to **`0.034 ms`**.

Now watch out for the **#1 beginner mistake with JSONB indexes**! What happens if we write the query using `->>` and `=` instead of `@>`?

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

PostgreSQL ignored `customer_json_index` and fell back to **`Seq Scan`** (`0.298 ms`)! **Why?**

```text
┌─────────────────────────────────────────────────────────────────────────┐
│ WHY data ->> 'first_name' = 'John' IGNORED THE GIN INDEX                │
├─────────────────────────────────────────────────────────────────────────┤
│  1. data ->> 'first_name' extracts a plain TEXT string ('John').        │
│  2. '=' compares TEXT to TEXT.                                          │
│  3. Our GIN index only understands JSONB operators (@>, @?, @@).        │
│                                                                         │
│  HOW TO FIX IT (Pick One):                                              │
│   • Option A: Rewrite query using containment (@>):                     │
│       WHERE data @> '{"first_name": "John"}'                            │
│   • Option B: If you MUST keep `->> =`, add a B-Tree expression index:  │
│       CREATE INDEX idx_fname_btree ON customer_json                     │
│       ((data ->> 'first_name'));                                        │
└─────────────────────────────────────────────────────────────────────────┘
```

#### Step 4: Indexing a Specific Field Inside JSONB

Sometimes a `JSONB` document has 40 keys, and indexing the entire document creates a bloated index you do not need—especially if your application only searches one field (such as `first_name` or nested `address`).

You can index just that specific JSON field instead:

```sql
DROP INDEX customer_json_index;

CREATE INDEX customer_json_index
ON customer_json
USING GIN ((data -> 'first_name'));
```

_(Note the single arrow `->`, which keeps the value as `JSONB` rather than converting it to `TEXT`! You can also append `jsonb_path_ops` inside `GIN ((data -> 'first_name') jsonb_path_ops)` if you only need `@>`, `@?`, `@@`.)_

Now query that indexed field with `@>`:

```sql
EXPLAIN ANALYZE
SELECT
    data ->> 'first_name' AS first_name,
    data ->> 'last_name' AS last_name,
    data ->> 'phone' AS phone
FROM
    customer_json
WHERE
    data -> 'first_name' @> '"John"';
```

_(Notice `'"John"'` inside single quotes: because `data -> 'first_name'` returns a JSONB value, a JSON string inside it must be double-quoted like `"John"`.)_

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

PostgreSQL once again uses **`Bitmap Index Scan on customer_json_index`**, while keeping the index strictly scoped to the `'first_name'` field instead of the whole JSON document.

### JSONB Indexing Quick Decision Guide

| Query Pattern You Need                                                      | Recommended Index Type          | Example Index Definition                                   |
| :-------------------------------------------------------------------------- | :------------------------------ | :--------------------------------------------------------- |
| Key existence (`?`, `?&`, `?\|`) + containment (`@>`)                       | Default **GIN** (`jsonb_ops`)   | `CREATE INDEX idx ON tbl USING GIN (data);`                |
| Nested `@>`, `@?`, `@@` lookups only (smallest size & fastest)              | **GIN** with `jsonb_path_ops`   | `CREATE INDEX idx ON tbl USING GIN (data jsonb_path_ops);` |
| Searching `@>` / `?` inside **one** sub-object or field only                | Field-scoped **GIN** expression | `CREATE INDEX idx ON tbl USING GIN ((data -> 'field'));`   |
| Exact equality / sorting on one extracted string (`data ->> 'key' = 'val'`) | **B-Tree** expression index     | `CREATE INDEX idx ON tbl ((data ->> 'field'));`            |

---

## Indexes on Expressions (Functional Indexes Deep Dive)

Earlier we briefly saw how `LOWER(email)` speeds up case-insensitive logins. Here we go deeper into **indexes on expressions** (also called **functional indexes**): _why_ wrapping an already-indexed column in a function breaks normal indexes, how PostgreSQL builds and maintains expression indexes, and how to verify them with `EXPLAIN`.

### What Is an Index on an Expression and Why Do Queries Break Regular Indexes?

Normally, a PostgreSQL index stores the **raw values** of one or more columns (for example, `last_name = 'Purdy'`).

An **index on an expression** instead calculates a formula or function across column values and stores the **computed result** inside the index tree (for example, `LOWER(last_name) = 'purdy'`).

Why do you need a special index for this? Imagine `customer.last_name` already has a B-Tree index (`idx_last_name`). Beginners are often surprised when `WHERE LOWER(last_name) = 'purdy'` ignores that existing index and falls back to a slow full-table scan:

```text
Regular Index (idx_last_name)          Expression Index (idx_ic_last_name)
Stores RAW column values               Stores COMPUTED expression results
┌───────────────────────────────┐      ┌───────────────────────────────┐
│ 'Purdy'  ──► Row 333          │      │ 'purdy'  ──► Row 333          │
│ 'Smith'  ──► Row 104          │      │ 'smith'  ──► Row 104          │
│ 'purdy'  ──► (missing here!)  │      │                               │
└───────────────────────────────┘      └───────────────────────────────┘
       ▲                                      ▲
       │  WHERE last_name = 'Purdy'           │  WHERE LOWER(last_name) = 'purdy'
       │  Works! Direct match.                │  Works! Matches computed key.
       │
       ✗  WHERE LOWER(last_name) = 'purdy'
          Postgres cannot guess where all possible casing combinations
          ('PURDY', 'Purdy', 'pUrDy') sit in idx_last_name ──► Seq Scan!
```

> **Analogy:** Think of a phone book sorted strictly by exact spelling (`Purdy` under capital `P`). If someone asks you to find every variation regardless of capitalization without creating a normalized all-lowercase list first, you have to flip through every page (`Seq Scan`). Creating an expression index pre-computes that lowercase phone book once when rows are saved.

### Syntax and Expression Rules

The syntax looks almost identical to a standard `CREATE INDEX`, except you write an **expression** involving column(s) inside `ON table_name (...)`:

```sql
CREATE INDEX index_name
ON table_name (expression);
```

- **`index_name`**: Name of your new index.
- **`table_name`**: Table being indexed.
- **`expression`**: A function call or formula built from columns of `table_name` (such as `LOWER(last_name)`, `DATE_TRUNC('day', created_at)`, or `(price * quantity)`).

> **Parentheses Gotcha:** When your expression is a **single function call** like `LOWER(last_name)`, one pair of parentheses is enough: `ON customer (LOWER(last_name))`. Whenever your expression uses **operators** like `+`, `*`, or `->>` (for example `price * quantity`), PostgreSQL requires an extra pair of parentheses around the expression:
>
> ```sql
> CREATE INDEX idx_line_total ON order_items ((price * quantity));
> ```

**Where PostgreSQL uses expression indexes:**

- Inside **`WHERE`** clauses matching the indexed expression (`WHERE LOWER(last_name) = 'purdy'`).
- Inside **`ORDER BY`** clauses sorting by that exact expression (`ORDER BY LOWER(last_name)`).

**The Write-Speed Trade-Off:**
Maintaining an expression index is **not free**. Every time you `INSERT` or `UPDATE` a row, PostgreSQL must evaluate the expression for that row and write the updated result into the index tree. Therefore, expression indexes work best when **read / lookup speed is much more important than bulk insert/update throughput**.

### Step-by-Step Walkthrough on the customer Table

Let's walk through a concrete example on a `customer` table that already has a regular B-Tree index (`idx_last_name`) on the `last_name` column.

#### Step 1: Normal Lookup Uses the Column Index (Index Scan)

First, run a normal case-sensitive lookup for `'Purdy'`:

```sql
SELECT
    customer_id,
    first_name,
    last_name
FROM
    customer
WHERE
    last_name = 'Purdy';
```

**Output:**

```text
 customer_id | first_name | last_name
-------------+------------+-----------
         333 | Andrew     | Purdy
(1 row)
```

Now inspect the query plan with `EXPLAIN`:

```sql
EXPLAIN
SELECT
    customer_id,
    first_name,
    last_name
FROM
    customer
WHERE
    last_name = 'Purdy';
```

**Output:**

```text
                                  QUERY PLAN
-------------------------------------------------------------------------------
 Index Scan using idx_last_name on customer  (cost=0.28..8.29 rows=1 width=17)
   Index Cond: ((last_name)::text = 'Purdy'::text)
(2 rows)
```

As expected, PostgreSQL performs an **`Index Scan using idx_last_name`** directly to row `333`.

#### Step 2: Wrapping the Column in LOWER() Forces a Seq Scan

Now suppose our search bar lets users type `'purdy'` in lowercase, so our query wraps the column in `LOWER(last_name)`:

```sql
EXPLAIN
SELECT
    customer_id,
    first_name,
    last_name
FROM
    customer
WHERE
    LOWER(last_name) = 'purdy';
```

**Output:**

```text
                        QUERY PLAN
----------------------------------------------------------
 Seq Scan on customer  (cost=0.00..17.98 rows=3 width=17)
   Filter: (lower((last_name)::text) = 'purdy'::text)
(2 rows)
```

Even though `last_name` already has `idx_last_name`, PostgreSQL fell back to a **`Seq Scan`**! Why? Because `idx_last_name` contains `'Purdy'`, not `LOWER('Purdy')`. Postgres has no choice but to read every customer row, compute `LOWER(last_name)` on the fly, and filter out non-matches.

#### Step 3: Creating the Expression Index

To fix that, define an index directly on the `LOWER(last_name)` expression:

```sql
CREATE INDEX idx_ic_last_name
ON customer (LOWER(last_name));
```

PostgreSQL evaluates `LOWER(last_name)` once for every existing row, builds the B-Tree from those lowercase results, and automatically keeps it updated on future writes.

#### Step 4: Re-Running EXPLAIN Shows Bitmap Index Scan

Now re-run the exact same lowercase lookup with `EXPLAIN`:

```sql
EXPLAIN
SELECT
    customer_id,
    first_name,
    last_name
FROM
    customer
WHERE
    LOWER(last_name) = 'purdy';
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

PostgreSQL immediately picks **`Bitmap Index Scan on idx_ic_last_name`**, avoiding the sequential scan! (The same `idx_ic_last_name` index can also accelerate `ORDER BY LOWER(last_name)` sorting queries.)

### Common Pitfalls and Best Practices

| Pitfall / Rule                        | What Goes Wrong                                                                                           | How to Handle It                                                                                                                                     |
| :------------------------------------ | :-------------------------------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Expression must match query**       | Indexing `LOWER(last_name)` does **not** help `WHERE UPPER(last_name) = 'PURDY'`                          | Write your `WHERE` / `ORDER BY` with the **exact same expression** used in `CREATE INDEX`                                                            |
| **Missing double parentheses**        | `CREATE INDEX idx ON items (price * qty);` fails with a syntax error                                      | Wrap operator/math expressions in extra parens: `((price * qty))`                                                                                    |
| **Volatile functions fail**           | Functions whose answer changes with time (`NOW()`, `RANDOM()`) cannot be indexed                          | Only **`IMMUTABLE`** expressions (same input always gives same output, like `LOWER()`, `price * qty`, `EXTRACT(... AT TIME ZONE 'UTC')`) are allowed |
| **Write amplification**               | Heavy `INSERT` / `UPDATE` tables slow down because Postgres recomputes the expression on every row change | Add expression indexes only for read-heavy queries where latency matters                                                                             |
| Check unused indexes (`idx_scan = 0`) | `SELECT indexrelname, idx_scan FROM pg_stat_user_indexes;`                                                | Yes (read-only)                                                                                                                                      |
| Drop an unused index safely           | `DROP INDEX CONCURRENTLY IF EXISTS idx_name;`                                                             | Yes (outside transaction)                                                                                                                            |
| Rebuild one bloated/invalid index     | `REINDEX INDEX CONCURRENTLY idx_name;`                                                                    | Yes (outside transaction)                                                                                                                            |
| Rebuild all indexes on a table        | `REINDEX (VERBOSE, CONCURRENTLY) TABLE table_name;`                                                       | Yes (outside transaction)                                                                                                                            |
