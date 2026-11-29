# PostgreSQL Administration

From connecting in the terminal to managing databases, schemas, permissions, row-level security, and disk layout.

## Table of Contents

- [How PostgreSQL Is Organized](#how-postgresql-is-organized)
- [Using `psql` (The PostgreSQL Terminal)](#using-psql-the-postgresql-terminal)
  - [Connecting and Switching Databases](#connecting-and-switching-databases)
  - [Essential `psql` Shortcuts](#essential-psql-shortcuts)
  - [Running Queries, Files, and Timing](#running-queries-files-and-timing)
  - [Editing Queries and Formatting Output](#editing-queries-and-formatting-output)
- [Inspecting Databases, Tables, and Objects](#inspecting-databases-tables-and-objects)
  - [MySQL vs. PostgreSQL Cheat Sheet](#mysql-vs-postgresql-cheat-sheet)
  - [Listing Databases](#listing-databases)
  - [Listing Tables, Schemas, Functions, and Views](#listing-tables-schemas-functions-and-views)
  - [Describing Table Columns, Indexes, and Constraints](#describing-table-columns-indexes-and-constraints)
- [Managing Databases](#managing-databases)
  - [Creating a Database](#creating-a-database)
  - [Altering a Database](#altering-a-database)
  - [Copying a Database](#copying-a-database)
  - [Dropping a Database](#dropping-a-database)
  - [Fixing "Database Is Being Accessed by Other Users"](#fixing-database-is-being-accessed-by-other-users)
- [Schemas (Folders Inside a Database)](#schemas-folders-inside-a-database)
  - [What Is a Schema?](#what-is-a-schema)
  - [The Default `public` Schema and `search_path`](#the-default-public-schema-and-search_path)
  - [Creating, Altering, and Dropping Schemas](#creating-altering-and-dropping-schemas)
  - [Schema Permissions (`USAGE` vs. `CREATE`)](#schema-permissions-usage-vs-create)
- [Roles, Users, and Permissions](#roles-users-and-permissions)
  - [Users vs. Group Roles](#users-vs-group-roles)
  - [Creating Roles and Setting Attributes](#creating-roles-and-setting-attributes)
  - [Superusers](#superusers)
  - [Listing and Modifying Roles (`ALTER ROLE`)](#listing-and-modifying-roles-alter-role)
  - [Granting and Revoking Table Privileges (`GRANT` & `REVOKE`)](#granting-and-revoking-table-privileges-grant--revoke)
  - [Group Membership (`INHERIT` vs. `NOINHERIT`)](#group-membership-inherit-vs-noinherit)
  - [Switching Roles (`SET ROLE`, `CURRENT_USER`, `SESSION_USER`)](#switching-roles-set-role-current_user-session_user)
  - [Dropping Roles Safely (`REASSIGN OWNED` & `DROP OWNED`)](#dropping-roles-safely-reassign-owned--drop-owned)
- [Row-Level Security (RLS)](#row-level-security-rls)
  - [What Is Row-Level Security?](#what-is-row-level-security)
  - [Enabling RLS and Writing Policies](#enabling-rls-and-writing-policies)
  - [Bypassing and Forcing RLS](#bypassing-and-forcing-rls)
  - [End-to-End RLS Example](#end-to-end-rls-example)
- [Managing Active Connections](#managing-active-connections)
  - [Viewing Sessions with `pg_stat_activity`](#viewing-sessions-with-pg_stat_activity)
  - [Stopping Connections (`pg_terminate_backend`)](#stopping-connections-pg_terminate_backend)
- [Checking Object and Disk Sizes](#checking-object-and-disk-sizes)
  - [Table, Index, and Total Sizes](#table-index-and-total-sizes)
  - [Database, Tablespace, and Value Sizes](#database-tablespace-and-value-sizes)
- [Tablespaces (Disk Storage Locations)](#tablespaces-disk-storage-locations)
  - [What Is a Tablespace?](#what-is-a-tablespace)
  - [Creating, Altering, and Dropping Tablespaces](#creating-altering-and-dropping-tablespaces)
- [Backing Up and Restoring Databases](#backing-up-and-restoring-databases)
  - [Logical vs. Physical Backups (And Which Tool to Use)](#logical-vs-physical-backups-and-which-tool-to-use)
  - [Backing Up a Single Database (`pg_dump`)](#backing-up-a-single-database-pg_dump)
  - [Backing Up the Whole Cluster (`pg_dumpall`)](#backing-up-the-whole-cluster-pg_dumpall)
  - [Automating Backups (`.pgpass` and Scripts)](#automating-backups-pgpass-and-scripts)
  - [Restoring Databases (`pg_restore` and `psql`)](#restoring-databases-pg_restore-and-psql)

---

## How PostgreSQL Is Organized

Before running admin commands, it helps to picture how a PostgreSQL server (called a **cluster**) organizes everything.

> **Analogy:** *An apartment building.*
>
> - **Cluster (Server)** = the building.
> - **Roles** = resident ID badges (shared across the whole building).
> - **Tablespaces** = storage rooms / physical disk drives where files are stored.
> - **Databases** = separate locked apartments (each database is isolated—you cannot query across two databases in a single SQL statement).
> - **Schemas** = rooms or folders inside an apartment (`public`, `sales`, `hr`).
> - **Tables / Views / Indexes** = filing cabinets inside each folder.
> - **Row-Level Security (RLS)** = a guard inside a cabinet who only hands you *your* folders.

```text
PostgreSQL Server (Cluster)
├── Roles (Cluster-wide: postgres, alice, sales_group)
├── Tablespaces (Disk folders: pg_default, pg_global, ts_fast_ssd)
└── Databases (Isolated containers)
    ├── Database: postgres
    └── Database: company_db
        ├── Schema: public (default folder)
        │   └── Table: users
        └── Schema: sales
            ├── Table: orders  (protected by RLS policies per row)
            └── View:  daily_orders
```

**Why this hierarchy matters:** Because **databases are completely isolated**, you cannot run a SQL `JOIN` across two different databases (`db1.orders JOIN db2.users` is impossible). If two parts of your app need to query or join each other's data, put them in **separate schemas inside the same database**, not separate databases.

---

## Using `psql` (The PostgreSQL Terminal)

`psql` is PostgreSQL's built-in command-line client.

> **Analogy:** *A walkie-talkie with two languages.*
>
> - Commands ending in a semicolon (`SELECT * FROM users;`) are **SQL** sent to the database engine.
> - Short commands starting with a backslash (`\dt`, `\l`, `\q`) are **`psql` shortcuts**—they run immediately without needing a semicolon `;`.

### Connecting and Switching Databases

Why pass `-W` or `sslmode=require`? `-W` forces a password prompt immediately (helpful when testing credentials), and `sslmode=require` encrypts your traffic over the internet so passwords and rows aren't sent in plain text.

```bash
# Connect to a local database (-d = database, -U = user, -W = ask for password):
psql -d dvdrental -U postgres -W

# Connect to a remote server (-h = host):
psql -h db.example.com -d dvdrental -U postgres -W

# Connect using SSL encryption:
psql -U myuser -h db.example.com "dbname=mydb sslmode=require"
```

**Output:**

```text
Password for user postgres:
dvdrental=#
```

Once connected, use `\c` to close your current connection and switch to another database (and optionally another user) without exiting `psql`:

```text
postgres=# \c dvdrental
You are now connected to database "dvdrental" as user "postgres".
dvdrental=#
```

### Essential `psql` Shortcuts

Why memorize these three? You never need to guess SQL syntax or open a browser—`\?` lists every `psql` shortcut, and `\h` prints the exact SQL manual page right in your terminal.

| Command | Purpose | Example |
| :--- | :--- | :--- |
| **`\?`** | List every `psql` backslash command | `\?` |
| **`\h [SQL]`** | Show official syntax for any SQL command | `\h ALTER TABLE` |
| **`\q`** | Quit `psql` and return to your shell | `\q` |

```text
dvdrental=# \h ALTER TABLE
Command:     ALTER TABLE
Description: change the definition of a table
Syntax:
ALTER TABLE [ IF EXISTS ] [ ONLY ] name [ * ]
    action [, ... ]
```

### Running Queries, Files, and Timing

- **Repeat your last query (`\g`):** Saves retyping when polling a table or re-checking row counts.
- **View or save history (`\s`):** Prints recent commands, or writes them to a file (`\s history.sql`) so you can turn ad-hoc debugging into a reusable script.
- **Run a `.sql` script file (`\i`):** Executes every SQL statement inside a file—the standard way to run local setup or seed scripts.
- **Measure query speed (`\timing`):** Toggles a millisecond stopwatch on/off so you can see immediately whether an index actually sped up your query.

```text
dvdrental=# \timing
Timing is on.

dvdrental=# SELECT count(*) FROM film;
 count
-------
  1000
(1 row)

Time: 1.495 ms

dvdrental=# \g                 -- Re-runs SELECT count(*) FROM film;
dvdrental=# \s my_history.sql  -- Saves command history to file
dvdrental=# \i setup.sql       -- Runs SQL statements inside setup.sql
```

### Editing Queries and Formatting Output

- **Edit in your text editor (`\e` and `\ef`):** Why use `\e`? Fixing a typo at the top of a 25-line SQL query inside a single-line terminal prompt is frustrating. `\e` opens your `$EDITOR` (`nano`, `vim`, VS Code) pre-loaded with your last query; when you **save and close**, `psql` runs it immediately! `\ef func_name` opens an existing database function cleanly for editing.
- **Change output formatting (`\a` and `\H`):** `\a` switches off padding (great for copying clean `|`-delimited lines into scripts or spreadsheets); `\H` outputs HTML `<table>` markup for reports or emails.

```text
dvdrental=# \a
Output format is unaligned.
dvdrental=# SELECT actor_id, first_name FROM actor LIMIT 2;
actor_id|first_name
1|PENELOPE
2|NICK
(2 rows)

dvdrental=# \H
Output format is html.
dvdrental=# SELECT actor_id, first_name FROM actor LIMIT 1;
<table border="1">
  <tr><th>actor_id</th><th>first_name</th></tr>
  <tr><td align="right">1</td><td align="left">PENELOPE</td></tr>
</table>
```

---

## Inspecting Databases, Tables, and Objects

> **Analogy:** *A pocket directory vs. a formal catalog query.*
>
> Use `psql` backslash commands when exploring quickly in your terminal; use SQL catalog queries (`pg_database`, `pg_tables`, `information_schema`) when writing scripts, backend code, or using GUI tools like pgAdmin.

### MySQL vs. PostgreSQL Cheat Sheet

Coming from MySQL? `SHOW DATABASES`, `SHOW TABLES`, and `DESCRIBE` do not exist in PostgreSQL—use these instead:

| Goal | MySQL | `psql` Shortcut | Standard SQL Query |
| :--- | :--- | :--- | :--- |
| **List databases** | `SHOW DATABASES;` | `\l` or `\l+` | `SELECT datname FROM pg_database;` |
| **List tables** | `SHOW TABLES;` | `\dt` or `\dt+` | `SELECT tablename FROM pg_catalog.pg_tables ...;` |
| **Describe a table** | `DESCRIBE film;` | `\d film` or `\d+ film` | `SELECT ... FROM information_schema.columns ...;` |

### Listing Databases

```text
postgres=# \l
                                  List of databases
   Name    |  Owner   | Encoding |   Collate   |    Ctype    | Access privileges
-----------+----------+----------+-------------+-------------+-------------------
 dvdrental | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 |
 postgres  | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 |
 template0 | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 | =c/postgres
 template1 | postgres | UTF8     | en_US.UTF-8 | en_US.UTF-8 | =c/postgres
```

*(Add `+` with `\l+` to also see disk size, tablespace, and descriptions.)*

```sql
-- SQL alternative (works in any client):
SELECT datname FROM pg_database;
```

**Output:**

```text
  datname
-----------
 postgres
 dvdrental
 template1
 template0
(4 rows)
```

### Listing Tables, Schemas, Functions, and Views

Inside `psql`, inspection commands only list objects in your **currently connected database** (which is why you run `\c dbname` first if you don't see your tables!):

- **`\dt` / `\dt+`**: List tables (`+` adds persistence, disk size, and description).
- **`\dn`**: List schemas (`public`, `sales`, etc.).
- **`\df`**: List functions.
- **`\dv`**: List views.

```text
dvdrental=# \dt+
                                 List of relations
 Schema |   Name   | Type  |  Owner   | Persistence | Access method |  Size   | Description
--------+----------+-------+----------+-------------+---------------+---------+-------------
 public | actor    | table | postgres | permanent   | heap          | 40 kB   |
 public | film     | table | postgres | permanent   | heap          | 736 kB  |
 public | rental   | table | postgres | permanent   | heap          | 1232 kB |

dvdrental=# \dn
  List of schemas
  Name  |  Owner
--------+----------
 public | postgres

dvdrental=# \df
                             List of functions
 Schema |     Name      | Result data type | Argument data types | Type
--------+---------------+------------------+---------------------+------
 public | film_in_stock | SETOF integer    | p_film_id integer   | func
```

Why filter `pg_catalog` and `information_schema` in SQL? Without that `WHERE` filter, PostgreSQL returns dozens of internal system tables mixed in with your application tables:

```sql
-- SQL alternative to list user tables only:
SELECT schemaname, tablename, tableowner, hasindexes, rowsecurity
FROM pg_catalog.pg_tables
WHERE schemaname NOT IN ('pg_catalog', 'information_schema');
```

**Output:**

```text
 schemaname | tablename | tableowner | hasindexes | rowsecurity
------------+-----------+------------+------------+-------------
 public     | actor     | postgres   | t          | f
 public     | film      | postgres   | t          | f
 public     | rental    | postgres   | t          | f
```

### Describing Table Columns, Indexes, and Constraints

Run `\d table_name` (or `\d+ table_name` for storage/compression details) to inspect columns, types, defaults, indexes, foreign keys, child references, and triggers all in one view—why this beats MySQL's `DESCRIBE` is that you immediately see *which indexes exist* and *which foreign keys block deletes*:

```text
dvdrental=# \d actor
                                            Table "public.actor"
   Column    |            Type             | Collation | Nullable |                 Default
-------------+-----------------------------+-----------+----------+-----------------------------------------
 actor_id    | integer                     |           | not null | nextval('actor_actor_id_seq'::regclass)
 first_name  | character varying(45)       |           | not null |
 last_name   | character varying(45)       |           | not null |
 last_update | timestamp without time zone |           | not null | now()
Indexes:
    "actor_pkey" PRIMARY KEY, btree (actor_id)
Referenced by:
    TABLE "film_actor" CONSTRAINT "film_actor_actor_id_fkey" FOREIGN KEY (actor_id) REFERENCES actor(actor_id)
Triggers:
    last_updated BEFORE UPDATE ON actor FOR EACH ROW EXECUTE FUNCTION last_updated()
```

```sql
-- SQL alternative using information_schema (portable across SQL tools):
SELECT column_name, data_type, character_maximum_length, is_nullable, column_default
FROM information_schema.columns
WHERE table_name = 'actor';
```

**Output:**

```text
 column_name |          data_type          | character_maximum_length | is_nullable |                 column_default
-------------+-----------------------------+--------------------------+-------------+-----------------------------------------
 actor_id    | integer                     |                     null | NO          | nextval('actor_actor_id_seq'::regclass)
 first_name  | character varying           |                       45 | NO          | null
 last_name   | character varying           |                       45 | NO          | null
 last_update | timestamp without time zone |                     null | NO          | now()
(4 rows)
```

---

## Managing Databases

**When to create a separate database vs. a schema:** Create a new **database** when data must be completely isolated (e.g., `production` vs. `staging`, or two unrelated apps). Create a **schema** inside the same database when modules need to `JOIN` tables across each other.

### Creating a Database

To create a database, you need `SUPERUSER` or the `CREATEDB` privilege.

```sql
CREATE DATABASE database_name
[WITH
    [OWNER = role_name]
    [TEMPLATE = template_db]
    [ENCODING = 'UTF8']
    [LC_COLLATE = 'en_US.UTF-8']
    [LC_CTYPE = 'en_US.UTF-8']
    [TABLESPACE = tablespace_name]
    [ALLOW_CONNECTIONS = true | false]
    [CONNECTION LIMIT = max_connections]
    [IS_TEMPLATE = true | false]
];
```

- **`OWNER`**: Role that owns the database (defaults to you). Assign a dedicated app role so the app doesn't run as `postgres`.
- **`TEMPLATE`**: Starting database to clone (`template1` by default). Why two templates exist: `template1` can be customized with extensions/tables you want in *every* new DB, while `template0` stays untouched so you can safely create a DB with a different `ENCODING` or locale.
- **`ENCODING`**: Character encoding (`UTF8` supports international text and emojis).
- **`LC_COLLATE` / `LC_CTYPE`**: Alphabetical sorting (`ORDER BY`) and character rules (uppercase/lowercase/digits).
- **`TABLESPACE`**: Physical disk folder for the database's files.
- **`ALLOW_CONNECTIONS`**: `true` by default; `false` blocks all new logins (useful before maintenance or locking down a template DB).
- **`CONNECTION LIMIT`**: Max simultaneous connections (`-1` means unlimited). Why set a cap? Prevents one noisy service on a shared server from consuming every connection slot and locking out admins.
- **`IS_TEMPLATE`**: `true` allows any `CREATEDB` user to clone this database without needing `SUPERUSER`.

**Examples:**

```sql
-- Simple database:
CREATE DATABASE sales;
-- Output: CREATE DATABASE

-- Database with explicit encoding and connection cap:
CREATE DATABASE hr
WITH
    ENCODING = 'UTF8'
    CONNECTION LIMIT = 100;
-- Output: CREATE DATABASE
```

**Using pgAdmin (GUI):** Right-click **Databases** → **Create > Database...** → fill **General** (name/owner), **Definition** (encoding, template, tablespace, limits), and **Security** → review the **SQL** tab → click **Save**.

### Altering a Database

`ALTER DATABASE` lets you adjust settings on an existing database without recreating it and losing data:

```sql
-- 1) Change connection/template attributes (superuser or owner):
ALTER DATABASE hr WITH CONNECTION LIMIT = 50;
ALTER DATABASE hr WITH ALLOW_CONNECTIONS = false;
ALTER DATABASE hr WITH IS_TEMPLATE = true;

-- 2) Rename a database (must be connected to a DIFFERENT DB like postgres; owner needs CREATEDB):
ALTER DATABASE testdb2 RENAME TO testhrdb;

-- 3) Change owner (superuser, or owner with CREATEDB who belongs to the new role):
ALTER DATABASE testhrdb OWNER TO hr;

-- 4) Move default tablespace to another disk folder (see Tablespaces below; DB must have NO active connections):
ALTER DATABASE testhrdb SET TABLESPACE hr_default;

-- 5) Override postgresql.conf defaults for future sessions on ONE DB (e.g., disable escape warnings or set timezone):
ALTER DATABASE testhrdb SET escape_string_warning = off;
ALTER DATABASE testhrdb SET timezone = 'UTC';
```

### Copying a Database

```text
Same Server (Fast File-Level Clone):
  sourcedb ──(CREATE DATABASE targetdb WITH TEMPLATE sourcedb)──► targetdb

Different Servers (Dump & Restore):
  Option 1 (Large DB / Slow network):   sourcedb ──► pg_dump file ──► copy ──► psql restore
  Option 2 (Small DB / Fast network):   pg_dump -C | psql (streamed directly over network)
```

**1. Same-server copy (`WITH TEMPLATE`):**

**When to use:** Quick test/staging clones on the same server. Why must `sourcedb` have **zero active connections** during `WITH TEMPLATE`? Because PostgreSQL copies the underlying data files directly on disk—if someone were inserting rows mid-copy, the clone could end up corrupted!

```sql
CREATE DATABASE dvdrental_test
WITH TEMPLATE dvdrental;
-- Output: CREATE DATABASE
```

**2. Cross-server copy (`pg_dump` and `psql`):**

**When to use:** Moving a database to a different server or PostgreSQL version. Dump to a file first for large DBs or slow networks (so a dropped network doesn't waste hours of progress), or pipe directly for small DBs on a fast LAN. Run `pg_dump` in your OS terminal (not inside `psql`):

```bash
# Option A: Dump to a file, transfer it, create target DB, and restore
# (-O skips ownership commands so any role can own the restored objects)
pg_dump -U postgres -O dvdrental -f dvdrental.sql
psql -h remote -U postgres -c "CREATE DATABASE dvdrental;"
psql -h remote -U postgres -d dvdrental -f dvdrental.sql

# Option B: Pipe directly over a fast network (-C includes CREATE DATABASE in the stream)
pg_dump -C -h localhost -U postgres dvdrental | psql -h remote -U postgres -d postgres
```

*(Note: Omit `-C` if restoring into a different database name `targetdb` that you pre-created.)*

### Dropping a Database

`DROP DATABASE` permanently deletes a database's catalog entry and disk files (**cannot be rolled back!**). You must be the owner or superuser, and **connected to a different database** (or use the `dropdb` CLI utility).

```sql
-- Safe drop in scripts (emits a NOTICE instead of crashing if already deleted):
DROP DATABASE IF EXISTS non_existing_database;
-- NOTICE:  database "non_existing_database" does not exist, skipping
-- DROP DATABASE

-- Standard drop (fails if anyone is connected):
DROP DATABASE hr;
-- DROP DATABASE

-- Force drop (PostgreSQL 13+): terminates active connections first, then drops!
DROP DATABASE test WITH (FORCE);
-- DROP DATABASE
```

### Fixing "Database Is Being Accessed by Other Users"

Running `ALTER DATABASE ... RENAME TO`, `SET TABLESPACE`, `WITH TEMPLATE`, or `DROP DATABASE` fails if even one idle app or `psql` tab is connected:

```text
ERROR:  database "hr" is being accessed by other users
DETAIL:  There is 1 other session using the database.
```

How to clear active connections cleanly (note: `ALTER DATABASE` and `WITH TEMPLATE` don't have `WITH (FORCE)`):

```sql
-- 1) Switch out of the target DB first:
\c postgres

-- 2) Block apps from auto-reconnecting while you work (optional):
ALTER DATABASE hr WITH ALLOW_CONNECTIONS = false;

-- 3) Terminate every open session on 'hr':
SELECT pg_terminate_backend(pid)
FROM pg_stat_activity
WHERE datname = 'hr'
  AND pid <> pg_backend_pid();

-- 4) Run your command, then re-allow connections:
ALTER DATABASE hr RENAME TO hr_v2;
ALTER DATABASE hr_v2 WITH ALLOW_CONNECTIONS = true;
```

---

## Schemas (Folders Inside a Database)

### What Is a Schema?

> **Analogy:** *Folders inside a hard drive.*
>
> A database is the hard drive; **schemas** are folders inside it (`public`, `sales`, `scm`). Why use schemas instead of creating separate databases? Because two schemas in the **same** database can hold tables with the exact same name (`public.staff` vs. `sales.staff`) without colliding, **and you can still `JOIN` across them in a single query**!

```text
Database: company_db
├── Schema: public  ──► Table: public.staff
└── Schema: sales   ──► Table: sales.staff, sales.orders
```

```sql
-- Reference tables explicitly with schema_name.table_name (and even JOIN across schemas!):
SELECT * FROM public.staff;
SELECT o.id, s.email FROM sales.orders o JOIN public.staff s ON o.rep_id = s.staff_id;
```

### The Default `public` Schema and `search_path`

Every new database starts with a **`public`** schema. Why does `search_path` exist? So you don't have to type `public.users` in every query. Whenever you omit a schema prefix (`SELECT * FROM staff;`), PostgreSQL checks **`search_path`** from left to right and picks the **first match**. (If a table lives in a schema *not* in `search_path`, Postgres says the table doesn't exist!)

```text
You run: SELECT * FROM staff;
             │
             ▼  Postgres checks search_path = "$user", public
  1. Schema matching your username (if it exists) ──► not found
  2. public                                       ──► FOUND public.staff!
```

```sql
SELECT current_schema();
-- Output: public

SHOW search_path;
-- Output: "$user", public

-- Put 'sales' first so unqualified names look in 'sales' before 'public':
SET search_path TO sales, public;
SELECT current_schema();         -- Now returns: sales (new tables go into 'sales' too!)
SELECT * FROM staff;             -- Reads sales.staff
SELECT * FROM public.staff;      -- Must qualify public.staff explicitly now!
```

### Creating, Altering, and Dropping Schemas

```sql
-- Create a schema (basic, safe, or owned by a specific user):
CREATE SCHEMA marketing;
CREATE SCHEMA IF NOT EXISTS doe AUTHORIZATION john;

-- Create a schema AND tables/views atomically in one statement (no inner semicolons!):
CREATE SCHEMA scm
    CREATE TABLE deliveries (id SERIAL PRIMARY KEY, ship_date DATE NOT NULL)
    CREATE VIEW delivery_due_list AS
        SELECT id, ship_date FROM deliveries WHERE ship_date <= CURRENT_DATE;

-- List schemas in current DB:
SELECT nspname FROM pg_catalog.pg_namespace ORDER BY nspname;
-- Output: information_schema, marketing, pg_catalog, pg_toast, public, sales, scm

-- Rename or transfer ownership (requires owner + database CREATE):
ALTER SCHEMA doe RENAME TO finance;
ALTER SCHEMA finance OWNER TO postgres;

-- Drop schemas:
DROP SCHEMA IF EXISTS accounting;              -- Drops empty schema
DROP SCHEMA IF EXISTS finance, marketing;      -- Drops multiple empty schemas
DROP SCHEMA scm;
-- Output: ERROR:  cannot drop schema scm because other objects depend on it
--         DETAIL:  table scm.deliveries depends on schema scm
--         HINT:  Use DROP ... CASCADE to drop the dependent objects too.

DROP SCHEMA scm CASCADE;                       -- Deletes schema AND everything inside it!
```

Why does `DROP SCHEMA` default to `RESTRICT` instead of `CASCADE`? So a single typo never silently wipes dozens of production tables and views—you must explicitly type `CASCADE` when you really mean *"delete everything inside."*

### Schema Permissions (`USAGE` vs. `CREATE`)

Why are there *two* permissions for schemas? Think of a locked room (`USAGE` = allowed to open the door and look at tables you have `SELECT` on; `CREATE` = allowed to build brand-new tables inside that room):

| Privilege | What It Allows | Example |
| :--- | :--- | :--- |
| **`USAGE`** | Lets the user "enter" the folder to read/query tables they have grants on | `GRANT USAGE ON SCHEMA sales TO john;` |
| **`CREATE`** | Lets the user create new tables, views, or functions inside the schema | `GRANT CREATE ON SCHEMA sales TO john;` |

> **Why PostgreSQL 15 Changed `public` Security:** Before PG 15, *every* user had `CREATE` on `public`, which meant an untrusted user could create a fake table inside `public` and trick another user's `search_path` into reading it! Starting in **PostgreSQL 15+**, non-owners only get `USAGE` on `public` by default.

**When to use custom schemas (vs. keeping everything in `public`):** Stick with `public` for small apps with a handful of tables. Create custom schemas when your app grows into distinct domains (`auth`, `billing`, `analytics`), when organizing raw vs. cleaned ETL data, or when isolating small sets of tenants inside one database.

---

## Roles, Users, and Permissions

### Users vs. Group Roles

> **Analogy:** *Employee badges and department keycards.*
>
> PostgreSQL doesn't split "users" and "groups"—everything is a **role** (shared across the whole server cluster).
> - **Login role** (`LOGIN` enabled) = an employee badge that lets someone log in.
> - **Group role** (usually no `LOGIN`) = a department keycard that holds shared table permissions.

**Why unify users and groups into one `ROLE` concept?** Because a **group role** can own tables directly! If `engineering` owns 200 tables and Alice leaves the company, you just remove Alice from `engineering` instead of transferring ownership of 200 tables.

### Creating Roles and Setting Attributes

Why do new roles start with **`Cannot login`** by default? Safety—so group roles and internal service accounts can never accept interactive password logins by accident unless you explicitly add `LOGIN`.

```sql
-- Non-login role (group or placeholder):
CREATE ROLE bob;

-- Login user with password:
CREATE ROLE alice LOGIN PASSWORD 'securePass1';

-- Role allowed to create databases:
CREATE ROLE dba CREATEDB LOGIN PASSWORD 'securePass1';

-- API user with an expiring password (great for temporary contractors/tokens)
-- and max 1,000 concurrent connections (stops one service from starving the whole DB):
CREATE ROLE dev_api LOGIN PASSWORD 'securePass1'
    VALID UNTIL '2050-01-01'
    CONNECTION LIMIT 1000;
```

Other key attributes: `CREATEROLE` (manage non-superusers), `INHERIT`/`NOINHERIT`, `REPLICATION`, and `BYPASSRLS`.

### Superusers

A **superuser** (like the default `postgres` account) bypasses **every permission check** except `LOGIN`. **Why never connect your backend app as a superuser?** Because one SQL injection bug or stray script skips every `GRANT` and Row-Level Security check and can drop the entire cluster.

```sql
CREATE ROLE spiderman SUPERUSER LOGIN PASSWORD 'moreSecurePass';
ALTER ROLE batman SUPERUSER;      -- Promote an existing role
ALTER ROLE spiderman NOSUPERUSER; -- Demote back to normal role (ALTER USER is an alias)
```

### Listing and Modifying Roles (`ALTER ROLE`)

```text
postgres=# \du
                             List of roles
 Role name |                         Attributes
-----------+------------------------------------------------------------
 alice     |
 bob       | Cannot login
 dba       | Create DB
 dev_api   | 1000 connections, Password valid until 2050-01-01 00:00:00
 postgres  | Superuser, Create role, Create DB, Replication, Bypass RLS
```

*(Use `\du+` to also show role descriptions.)*

```sql
-- List all roles (names starting with pg_* are built-in system roles):
SELECT rolname FROM pg_roles;
-- Output: pg_database_owner, pg_read_all_data, ..., postgres, alice, bob

-- List login users cleanly:
SELECT usename AS role_name, usesuper, usecreatedb
FROM pg_catalog.pg_user
ORDER BY role_name;
```

**Output:**

```text
 role_name | usesuper | usecreatedb
-----------+----------+-------------
 alice     | f        | f
 dba       | f        | t
 postgres  | t        | t
(3 rows)
```

**Modifying roles (`ALTER ROLE`):** Superusers can modify anyone; `CREATEROLE` roles can modify non-superusers; ordinary roles can only change their own password and defaults.

```sql
ALTER ROLE alice WITH PASSWORD 'newSecret123';      -- (Tip: in psql, use `\password alice` so password isn't saved in logs/history!)
ALTER ROLE alice VALID UNTIL '2050-12-31';
ALTER ROLE calf RENAME TO elephant;                 -- Must run from a DIFFERENT logged-in role (otherwise: ERROR: session user cannot be renamed)
ALTER ROLE elephant IN DATABASE dvdrental SET client_min_messages = NOTICE;
```

### Granting and Revoking Table Privileges (`GRANT` & `REVOKE`)

Why isn't `LOGIN` enough to query tables? Following the **principle of least privilege**, a new user starts with zero access to other users' tables—trying to `SELECT` immediately throws an error until explicitly granted (`SELECT`, `INSERT`, `UPDATE`, `DELETE`, `TRUNCATE`, or `ALL`):

```sql
-- As joe (before any GRANT):
SELECT * FROM candidates;
-- ERROR:  permission denied for table candidates

-- As postgres: grant read access, then write access, then all access on one table:
GRANT SELECT ON candidates TO joe;
GRANT INSERT, UPDATE, DELETE ON candidates TO joe;
GRANT ALL ON candidates TO joe;

-- Grant read-only access across ALL existing tables in public (ideal for analytics/BI tools):
GRANT SELECT ON ALL TABLES IN SCHEMA public TO reader;

-- Take privileges back with REVOKE:
REVOKE SELECT ON actor FROM jim;
REVOKE ALL ON film FROM jim;
```

### Group Membership (`INHERIT` vs. `NOINHERIT`)

Why use groups? Instead of running `GRANT SELECT` on 30 tables separately for 15 new hires, grant permissions **once** to a group role and add users to the group (**group comes first** in `GRANT group TO user`!). Circular membership loops (`A` in `B` and `B` in `A`) are forbidden.

```text
[ Table: rental ] ──(GRANT SELECT)──► [ Group: sales ]
                                             │
                  ┌──────────────────────────┴──────────────────────────┐
                  ▼ (INHERIT - default)                                 ▼ (NOINHERIT)
           [ alice ]                                             [ dave ]
           Reads rental immediately!                             Must run `SET ROLE sales;` first
```

- **Why use `NOINHERIT`?** Like `sudo` on Linux—an engineer logs in safely with low permissions (`dave`) so a careless query can't mutate production data, and only runs `SET ROLE admin_group;` during intentional maintenance!

```sql
CREATE ROLE sales;
GRANT SELECT ON rental TO sales;

CREATE ROLE alice WITH LOGIN PASSWORD 'SecurePass1';
GRANT sales TO alice;                                      -- Auto-inherits SELECT on rental

CREATE ROLE dave WITH LOGIN NOINHERIT PASSWORD 'SecurePass1';
GRANT sales TO dave;                                       -- Must use SET ROLE sales first

REVOKE sales FROM alice;                                   -- Remove alice from group
```

### Switching Roles (`SET ROLE`, `CURRENT_USER`, `SESSION_USER`)

- **`SET ROLE group_name;`**: Temporarily switches your active permissions to a group you belong to (`RESET ROLE;` switches back). You can only switch into roles you belong to (unless you are superuser).
- **`CURRENT_USER`**: Your **active** role right now (changes after `SET ROLE`).
- **`SESSION_USER`**: The original role you **logged in as** (never changes—great for audit logs to track *who* really ran a command even after `SET ROLE`!).

```sql
-- Logged in as 'lily' (member of 'marketing'):
SELECT CURRENT_USER, SESSION_USER;
-- Output: lily | lily

SET ROLE marketing;
SELECT CURRENT_USER, SESSION_USER;
-- Output: marketing | lily

SET ROLE postgres;
-- ERROR:  permission denied to set role "postgres"

RESET ROLE;
SELECT CURRENT_USER;
-- Output: lily
```

### Dropping Roles Safely (`REASSIGN OWNED` & `DROP OWNED`)

Why does `DROP ROLE alice;` fail if `alice` created tables or received permissions? PostgreSQL refuses to leave orphaned tables with no owner (`ERROR: role "alice" cannot be dropped because some objects depend on it`). Run this 3-step cleanup in **every database** where `alice` owns objects or has grants:

```text
1. REASSIGN OWNED BY alice TO postgres;   ──► Saves tables/data by transferring ownership
2. DROP OWNED BY alice;                   ──► Clears leftover GRANT privileges held by alice
3. DROP ROLE alice;                       ──► Safely deletes the role!
```

*(Why run both `REASSIGN OWNED` and `DROP OWNED`? `REASSIGN OWNED` transfers **objects** Alice owns so you don't lose tables, while `DROP OWNED` revokes any leftover **`GRANT` permissions** Alice received on other databases/schemas.)*

```sql
\c sales
REASSIGN OWNED BY alice TO postgres;
DROP OWNED BY alice;
DROP ROLE alice;
-- Output: DROP ROLE
```

**When to use which Role pattern:**
- **Dedicated `LOGIN` role with least-privilege `GRANT`s:** Use for every backend app and analytics/BI user (never `SUPERUSER`).
- **Group role + `INHERIT` users:** Use for teams of human developers or analysts so permissions stay attached to the team when people join or leave.
- **`NOINHERIT` + `SET ROLE`:** Use for engineers who normally run read-only queries and only temporarily step up to admin permissions during maintenance.

---

## Row-Level Security (RLS)

### What Is Row-Level Security?

> **Analogy:** *A keycard vs. an inside security guard.*
>
> `GRANT SELECT ON departments` gives a user the key to open the filing cabinet—meaning they see **every** row. **RLS** puts a guard inside the cabinet who checks each row against `current_user` and hands back only the rows that belong to that user.

**Why use RLS instead of only filtering with `WHERE` in your app code?** Defense in depth! If a developer forgets `WHERE tenant_id = ?` in one new API endpoint—or someone connects via a BI dashboard—PostgreSQL itself guarantees no user can ever read or overwrite another user's rows.

```text
Table: departments (id=1 Sales/alice, id=2 Marketing/bob, id=3 IT/jack)
  alice runs SELECT * FROM departments;  ──► sees ONLY row 1 (Sales)
  bob   runs SELECT * FROM departments;  ──► sees ONLY row 2 (Marketing)
```

### Enabling RLS and Writing Policies

1. **Enable RLS:** `ALTER TABLE table_name ENABLE ROW LEVEL SECURITY;`
   - **Why default-deny?** The instant RLS turns on, regular users see **0 rows** until you create a policy—preventing accidental data leaks while you write your rules.
2. **Create a Policy:**
   - **`USING (condition)`**: Controls which **existing rows** a user can see (`SELECT`), update, or delete.
   - **`WITH CHECK (condition)`**: Controls which **new or edited rows** a user can write (`INSERT`/`UPDATE`)—why separate? So `alice` can update her own row without sneaking in `manager = 'bob'` to move data into Bob's view!

```sql
ALTER TABLE departments ENABLE ROW LEVEL SECURITY;

-- Filter existing reads/writes so managers only see their own rows:
CREATE POLICY department_managers
ON departments
TO managers
USING (manager = current_user);

-- Separate insert check preventing alice from inserting a row for bob:
CREATE POLICY insert_own_dept
ON departments
FOR INSERT TO managers
WITH CHECK (manager = current_user);
```

### Bypassing and Forcing RLS

By default, **superusers**, **`BYPASSRLS` roles**, and **the table owner** bypass RLS. **Why does the table-owner bypass trip up beginners?** Because many backend apps connect using the same DB user that ran table migrations (making it the table owner)—so RLS silently skips filtering unless you add `FORCE ROW LEVEL SECURITY`!

```sql
-- Apply RLS policies even to the table owner (superusers & BYPASSRLS still bypass):
ALTER TABLE departments FORCE ROW LEVEL SECURITY;

-- Dedicated reporting/backup role allowed to bypass RLS across tables:
CREATE ROLE auditor LOGIN PASSWORD 'AuditPass1' BYPASSRLS;
```

### End-to-End RLS Example

```sql
-- 1) Setup table and sample rows (as postgres):
CREATE DATABASE hr;
\c hr

CREATE TABLE departments (
    id SERIAL PRIMARY KEY,
    name VARCHAR(255) NOT NULL UNIQUE,
    manager VARCHAR(255) NOT NULL
);

INSERT INTO departments (name, manager)
VALUES ('Sales', 'alice'), ('Marketing', 'bob'), ('IT', 'jack');

-- 2) Create group & users:
CREATE ROLE managers;
GRANT SELECT ON ALL TABLES IN SCHEMA public TO managers;

CREATE ROLE alice WITH LOGIN PASSWORD 'SecurePass1' IN ROLE managers;
CREATE ROLE bob   WITH LOGIN PASSWORD 'SecurePass2' IN ROLE managers;

-- 3) Turn on RLS and add policy:
ALTER TABLE departments ENABLE ROW LEVEL SECURITY;
CREATE POLICY department_managers ON departments TO managers USING (manager = current_user);
```

Test in separate sessions (`psql -U alice -d hr` and `psql -U bob -d hr`):

```sql
-- As alice:
SELECT * FROM departments;
```

```text
 id | name  | manager
----+-------+---------
  1 | Sales | alice
(1 row)
```

```sql
-- As bob:
SELECT * FROM departments;
```

```text
 id |   name    | manager
----+-----------+---------
  2 | Marketing | bob
(1 row)
```

**When to use RLS (and when to keep filtering in app code):** Use RLS for multi-tenant B2B apps (isolating rows by `tenant_id` or `current_user`), when clients or BI tools query Postgres directly, or when strict compliance requires database-enforced isolation. Skip RLS on single-tenant internal tables where simple app queries suffice—and always index the columns referenced in `USING (...)` (like `manager` or `tenant_id`) so row checks stay fast at scale.

---

## Managing Active Connections

Every client connected to PostgreSQL gets a **backend process** with a Process ID (**`pid`**). **Why do admins need to inspect or kill sessions?** Because a runaway analytics query can max out CPU, a forgotten idle transaction can hold table locks that stall migrations, or an open `psql` tab can block `ALTER DATABASE` / `DROP DATABASE`.

```text
  [ Stuck App / Query ] ◄── session ──► [ Backend Process (pid = 2600) ]
                                                       ▲
                                                       │ kills connection
                                         SELECT pg_terminate_backend(2600);
```

### Viewing Sessions with `pg_stat_activity`

Always exclude your own `pid` with `pg_backend_pid()` so you don't accidentally kill your own terminal session!

```sql
-- Find slow, currently running queries (longest first):
SELECT
    pid,
    usename,
    application_name,
    state,
    now() - query_start AS duration,
    query
FROM pg_stat_activity
WHERE state <> 'idle'
  AND pid <> pg_backend_pid()
ORDER BY duration DESC;
```

**Output:**

```text
 pid  | usename  | application_name | state  |    duration     |           query
------+----------+------------------+--------+-----------------+----------------------------
 2600 | api_user | worker_service   | active | 00:04:12.481021 | SELECT * FROM large_logs...
(1 row)
```

### Stopping Connections (`pg_terminate_backend`)

```sql
pg_terminate_backend(pid integer, timeout bigint DEFAULT 0) → boolean
```

- **Without `timeout`:** Fires the kill signal and returns `true` (`t`) right away without waiting for cleanup.
- **With `timeout` (ms):** Waits up to `timeout` ms and returns `true` if exited, or `false` (`f`) if timed out.
- **Gentle vs. Hard stop:** `pg_cancel_backend(pid)` stops *only* the currently running query (keeping the client connected), while `pg_terminate_backend(pid)` kills the *entire connection* and rolls back uncommitted work.

```sql
SELECT pg_terminate_backend(2600);       -- Fire-and-forget
-- Output: t

SELECT pg_terminate_backend(2600, 5000); -- Wait up to 5 seconds for exit
-- Output: t
```

**Permissions:** You can always kill your own role's connections. Killing other users' connections requires `SUPERUSER` or `pg_signal_backend` (on managed platforms without superuser access, inspect `usename` and `application_name` in `pg_stat_activity` so the owner can stop it).

**When to use `pg_cancel_backend` vs. `pg_terminate_backend`:** Always try **`pg_cancel_backend(pid)`** first when a user accidentally runs a slow `SELECT`—it safely cancels the query without disconnecting them. Use **`pg_terminate_backend(pid)`** when a session is `idle in transaction` holding locks, unresponsive to cancel, or blocking `ALTER DATABASE` / `DROP DATABASE`.

---

## Checking Object and Disk Sizes

> **Analogy:** *Living room vs. the whole property.*
>
> `pg_relation_size()` measures just the **table's main rows**. `pg_total_relation_size()` measures **everything** that table consumes on disk (main rows + indexes + TOAST compressed data + visibility/free-space maps).

```text
┌───────────────────────────── pg_total_relation_size (72 kB) ──────────────────────────────┐
│  [ pg_relation_size (16 kB) ]  +  [ pg_indexes_size (32 kB) ]  +  [ TOAST & Maps (24 kB) ]│
│     (Main table rows only)           (All attached indexes)        (Large values & maps)  │
└───────────────────────────────────────────────────────────────────────────────────────────┘
```

*(That extra `24 kB` for TOAST and internal Free Space / Visibility Maps is why `table_only` + `indexes_only` is often smaller than `total_size`!)*

### Table, Index, and Total Sizes

Wrap any size function in **`pg_size_pretty()`** to turn raw byte integers into readable `kB`, `MB`, or `GB`:

```sql
SELECT
    pg_relation_size('actor') AS raw_bytes,
    pg_size_pretty(pg_relation_size('actor')) AS table_only,
    pg_size_pretty(pg_indexes_size('actor')) AS indexes_only,
    pg_size_pretty(pg_total_relation_size('actor')) AS total_size;
```

**Output:**

```text
 raw_bytes | table_only | indexes_only | total_size
-----------+------------+--------------+------------
     16384 | 16 kB      | 32 kB        | 72 kB
(1 row)
```

**Why check the top biggest tables?** When disk fills up or backups slow down, usually 2 or 3 log/event tables (or oversized indexes!) account for 80% of storage:

```sql
SELECT
    relname AS relation,
    pg_size_pretty(pg_total_relation_size(C.oid)) AS total_size
FROM pg_class C
LEFT JOIN pg_namespace N ON N.oid = C.relnamespace
WHERE nspname NOT IN ('pg_catalog', 'information_schema')
  AND C.relkind <> 'i'
  AND nspname !~ '^pg_toast'
ORDER BY pg_total_relation_size(C.oid) DESC
LIMIT 5;
```

**Output:**

```text
  relation  | total_size
------------+------------
 rental     | 2352 kB
 payment    | 1816 kB
 film       | 936 kB
 film_actor | 488 kB
 inventory  | 440 kB
(5 rows)
```

### Database, Tablespace, and Value Sizes

```sql
-- Size of one database, and all databases on the server:
SELECT pg_size_pretty(pg_database_size('dvdrental')) AS size;
-- Output: 15 MB

SELECT datname, pg_size_pretty(pg_database_size(datname)) AS size FROM pg_database;
```

**Output:**

```text
  datname  |  size
-----------+---------
 postgres  | 8452 kB
 template1 | 7892 kB
 template0 | 7681 kB
 dvdrental | 15 MB
(4 rows)
```

```sql
-- Size of a tablespace:
SELECT pg_size_pretty(pg_tablespace_size('pg_default')) AS size;
-- Output: 48 MB

-- Why pick SMALLINT vs BIGINT? Check exact bytes used per value:
SELECT
    pg_column_size(5::smallint) AS smallint_bytes,
    pg_column_size(5::int) AS int_bytes,
    pg_column_size(5::bigint) AS bigint_bytes;
```

**Output:**

```text
 smallint_bytes | int_bytes | bigint_bytes
----------------+-----------+--------------
              2 |         4 |            8
(1 row)
```

---

## Tablespaces (Disk Storage Locations)

### What Is a Tablespace?

> **Analogy:** *A nickname pointing to a physical hard drive folder.*
>
> A **tablespace** lets you map a logical name in PostgreSQL to a specific folder on disk. **Why use them?** On self-hosted servers, if your primary drive fills up you can mount a second drive without reinstalling Postgres—or keep hot indexes on a **fast NVMe SSD** while moving old archive tables to a **cheap HDD**. *(Note: On managed cloud Postgres, disks usually scale automatically so you rarely need custom tablespaces.)*

Built-in tablespaces:
- **`pg_default`**: Default storage for normal user databases and tables.
- **`pg_global`**: Storage for server-wide system catalogs (roles, databases).

```text
pg_default       ──► /var/lib/postgresql/data/base   (default disk)
ts_fast_ssd      ──► /mnt/nvme_ssd/pg_fast           (hot tables & indexes)
ts_archive_hdd   ──► /mnt/slow_hdd/pg_archive        (old logs & archives)
```

List tablespaces in `psql` with **`\db`** (names/paths) or **`\db+`** (adds size and permissions):

```text
postgres=# \db+
                                 List of tablespaces
    Name    |  Owner   |     Location      | Access privileges | Options |  Size   | Description
------------+----------+-------------------+-------------------+---------+---------+-------------
 pg_default | postgres |                   |                   |         | 62 MB   |
 pg_global  | postgres |                   |                   |         | 591 kB  |
 ts_primary | postgres | /tmp/pgdata/prim  |                   |         | 8004 kB |
(3 rows)
```

### Creating, Altering, and Dropping Tablespaces

**When to create a custom tablespace (and when NOT to):**
- **When to use one:** On self-hosted/bare-metal servers when your main disk partition fills up and you attach a new drive, or when putting hot tables/indexes on an **NVMe SSD** and cold archive tables on a **cheap HDD**.
- **When NOT to use one:** On managed cloud databases (Neon, RDS, Cloud SQL—where disks resize automatically) or single-SSD servers. Splitting folders on the *same* physical disk gives zero speed benefit and adds extra manual setup during restores.

**Prerequisites for `CREATE TABLESPACE`:**
1. The target folder must **already exist**, be **empty**, and be owned by the OS `postgres` user (Postgres won't create OS folders for you).
2. The tablespace name cannot start with `pg_`.

```bash
# Create the empty folder in your OS terminal first:
mkdir -p /tmp/pgdata/primary
```

```sql
-- 1) Create tablespace & assign it to a new database (or table/index):
CREATE TABLESPACE ts_primary LOCATION '/tmp/pgdata/primary';
CREATE DATABASE logistics TABLESPACE ts_primary;

-- 2) Alter a tablespace (owner or superuser only):
ALTER TABLESPACE ts_primary RENAME TO ts_fast_ssd;
ALTER TABLESPACE ts_fast_ssd OWNER TO hr;

-- Why tune random_page_cost on SSDs? Default 4.0 assumes slow spinning HDDs;
-- lowering to 1.1 tells Postgres that random index lookups on this SSD are fast!
ALTER TABLESPACE ts_fast_ssd SET (random_page_cost = 1.1);

-- 3) Drop a tablespace (MUST be empty first—otherwise Postgres throws an error!):
DROP TABLESPACE ts_fast_ssd;
-- ERROR:  tablespace "ts_fast_ssd" is not empty

-- Move objects out safely first, then drop:
ALTER DATABASE logistics SET TABLESPACE pg_default;
DROP TABLESPACE IF EXISTS ts_fast_ssd;
-- Output: DROP TABLESPACE
```

---

## Backing Up and Restoring Databases

Regular backups protect you from accidental `DROP TABLE` / `DELETE` mistakes, failed migrations, and hardware crashes.

### Logical vs. Physical Backups (And Which Tool to Use)

> **Analogy:** *A recipe book vs. photocopying the entire building.*
>
> - **Logical backups (`pg_dump`, `pg_dumpall`):** Export SQL statements or compact archive files containing your tables, data, and schemas. **Why use them?** They are portable across OSes and PostgreSQL versions, let you restore a single table without touching the rest of the server, and automatically capture a **consistent point-in-time snapshot** (even while users keep writing rows!).
> - **Physical backups (`pg_basebackup`):** Copy the raw binary files on disk—best for huge multi-terabyte clusters and continuous point-in-time recovery.

```text
What Do You Want to Back Up?
│
├── One database (tables, data, indexes) ──► pg_dump
│     ├─ Plain SQL (.sql)          ──► Restore with: psql -f backup.sql
│     └─ Archive (-F c / t / d)    ──► Restore with: pg_restore
│
└── Entire server (ALL DBs + Roles + Tablespaces) ──► pg_dumpall
      └─ Plain SQL (.sql)          ──► Restore with: psql -f all_databases.sql
```

### Backing Up a Single Database (`pg_dump`)

Run `pg_dump` from your OS terminal (not inside `psql`):

```bash
pg_dump [connection_options] [options] [dbname]
```

| Option | Purpose |
| :--- | :--- |
| `-U`, `--username` | Database user to connect as |
| `-h`, `--host` / `-p`, `--port` | Server hostname and port (defaults: `localhost`, `5432`) |
| `-d`, `--dbname` | Database to back up |
| `-n`, `--schema` / `-t`, `--table` | Back up only specific schema(s) or table(s) (comma-separated) |
| `-F`, `--format` | Output format: `p` (plain SQL), `c` (custom compressed), `t` (tar), `d` (directory) |
| `-f`, `--file` | Output file or directory path |
| `-W` / `-w` | Force password prompt (`-W`) or never prompt (`-w`, relies on `.pgpass`) |
| `-c`, `--clean` / `-C`, `--create` | Add `DROP` statements before recreating (`-c`), or add `CREATE DATABASE` (`-C`) |
| `-a`, `--data-only` / `-s`, `--schema-only` | Dump only row data (`-a`) or only table/index definitions (`-s`) |
| `-x`, `--no-privileges` / `-O`, `--no-owner` | Skip `GRANT`/`REVOKE` (`-x`) or `OWNER TO` statements (`-O`—great when restoring to a different user!) |

**Why pick `-F custom` (`-F c`) or `-F tar` over plain `.sql`?** Plain `.sql` files are easy to read in a text editor, whereas `custom` and `tar` archives work with `pg_restore` so you can selectively restore **one table** out of a 50 GB backup—and `custom` format is automatically compressed and supports parallel multi-core restores (`-j`).

**Examples:**

```bash
# 1) Back up dvdrental as a tar archive (make sure the backup folder exists first!):
pg_dump -U postgres -d dvdrental -F tar -f /tmp/backup/dvdrental.tar
# Password:
# (Creates /tmp/backup/dvdrental.tar)

# 2) Back up as compressed custom format (recommended for large DBs):
pg_dump -U postgres -d dvdrental -F c -f /tmp/backup/dvdrental.dump

# 3) Back up just one table's schema + data as plain readable SQL:
pg_dump -U postgres -d dvdrental -t actor -f /tmp/backup/actor.sql
```

*(Best practice: Always copy or write backups to a **different disk or remote server** so a hardware failure doesn't destroy both the database and its backups.)*

### Backing Up the Whole Cluster (`pg_dumpall`)

Why isn't `pg_dump` enough when migrating an entire server? Because `pg_dump` only backs up **one database** and ignores cluster-wide **roles (users/groups)** and **tablespaces**. **`pg_dumpall`** dumps every database *plus* all roles and tablespaces into a single SQL script:

```bash
pg_dumpall [connection_options] [options] > backup_file.sql
```

| Option | Purpose |
| :--- | :--- |
| `-g`, `--globals-only` | Dump only cluster-wide roles and tablespaces (no databases) |
| `-r`, `--roles-only` / `-t`, `--tablespaces-only` | Dump only role definitions (`-r`) or tablespace definitions (`-t`) |
| `-c` / `-C` / `-s` / `-x` / `-O` | Clean (`-c`), create (`-C`), schema-only (`-s`), no privileges (`-x`), no owner (`-O`) |
| `-w` / `-v` | Never prompt for password (`-w`) / print verbose progress (`-v`) |

**Examples:**

```bash
# 1) Back up ALL databases, roles, and tablespaces into one SQL file:
pg_dumpall -U postgres > /tmp/backup/all_databases.sql

# 2) Same command without interactive prompts (requires .pgpass file):
pg_dumpall -U postgres -w > /tmp/backup/all_databases.sql

# 3) Back up definitions only (useful for spinning up an empty staging server without live data):
pg_dumpall -U postgres --schema-only > /tmp/backup/all_schemas.sql
pg_dumpall -U postgres --roles-only > /tmp/backup/roles.sql
pg_dumpall -U postgres --tablespaces-only > /tmp/backup/tablespaces.sql
```

### Automating Backups (`.pgpass` and Scripts)

Why do automated `cron` / Task Scheduler scripts fail if you don't set up a password file? Because background schedulers have no human at the keyboard to type a password—causing `pg_dump` to hang or fail immediately.

Create a **`.pgpass`** file in your home folder (`~/.pgpass` on Linux/macOS, `%APPDATA%\postgresql\pgpass.conf` on Windows) using this format:

```text
hostname:port:database:username:password
```

```text
# Example ~/.pgpass entry (* means match any database):
localhost:5432:*:postgres:SecurePass1
```

On **Linux / macOS**, PostgreSQL refuses to read `~/.pgpass` unless you lock down its file permissions so other users can't see your password:

```bash
chmod 600 ~/.pgpass
```

**Linux / macOS automated script (`backup.sh` — schedule via `cron`):**

```bash
#!/bin/bash

PGUSER=your_username
PGDATABASE=your_database_name
BACKUP_DIR=/path/to/backup/directory

datestamp=$(date +'%Y-%m-%d')
timestamp=$(date +'%H%M')

pg_dump -U "$PGUSER" -d "$PGDATABASE" -w -F c -f "$BACKUP_DIR/${PGDATABASE}_${datestamp}_${timestamp}.dump"
```

```bash
chmod +x backup.sh
./backup.sh
```

**Windows automated script (`backup.bat` — schedule via Windows Task Scheduler):**

```bat
@echo off
set PGUSER=your_username
set PGDATABASE=your_database_name
set BACKUP_DIR=C:\path\to\backup\directory

for /f "tokens=2-4 delims=/ " %%a in ('date /t') do (set "datestamp=%%c-%%a-%%b")
for /f "tokens=1-2 delims=: " %%a in ('time /t') do (set "timestamp=%%a%%b")

pg_dump -U %PGUSER% -d %PGDATABASE% -w -f "%BACKUP_DIR%\%PGDATABASE%_%datestamp%_%timestamp%.sql"
```

### Restoring Databases (`pg_restore` and `psql`)

A classic beginner mistake is running `pg_restore` on a plain `.sql` file and getting an error (`input file appears to be a text format dump. Please use psql.`). Remember this simple rule:
- **Plain `.sql` dumps (or `pg_dumpall` files):** Restore with **`psql -f`**.
- **Archive dumps (`-F custom`, `-F tar`, `-F directory`):** Restore with **`pg_restore`**.

```bash
pg_restore [connection_options] [options] [archive_file]
```

| Option | Purpose |
| :--- | :--- |
| `-U`, `--username` / `-h` / `-p` | Connection user, host, and port |
| `-d`, `--dbname` | Target database to restore into |
| `-c`, `--clean` / `-C`, `--create` | Drop existing objects before recreating (`-c`), or create the database first (`-C`) |
| `-t`, `--table` / `-n`, `--schema` | Restore only specific table(s) or schema(s) |
| `-j`, `--jobs=NUM` | Restore using `NUM` parallel workers (much faster on large custom/directory dumps!) |
| `-e`, `--exit-on-error` / `-v` | Stop immediately on any error (`-e`) / show verbose progress (`-v`) |
| `--tablespace=NAME` | Place restored tables into a specific tablespace |

**Step-by-Step Restore Example (using `dvdrental.tar`):**

```bash
# 1) Create a tar backup first:
pg_dump -U postgres -d dvdrental -F tar -f /tmp/backup/dvdrental.tar

# 2) Drop the old database and create a clean empty target database in psql:
psql -U postgres -c "DROP DATABASE IF EXISTS dvdrental;"
psql -U postgres -c "CREATE DATABASE dvdrental;"

# 3) Restore the archive into the empty database:
pg_restore -U postgres -d dvdrental /tmp/backup/dvdrental.tar

# (Tip: For a large -F c custom dump, add -j 4 to restore 4x faster in parallel!)
# pg_restore -U postgres -d dvdrental -j 4 /tmp/backup/dvdrental.dump

# 4) Verify all restored tables appear:
psql -U postgres -d dvdrental -c "\dt"
```

**Output:**

```text
             List of relations
 Schema |     Name      | Type  |  Owner
--------+---------------+-------+----------
 public | actor         | table | postgres
 public | address       | table | postgres
 public | category      | table | postgres
 ...
 public | rental        | table | postgres
(15 rows)
```

*(And if restoring a plain `.sql` or `pg_dumpall` cluster backup, run: `psql -U postgres -f /tmp/backup/all_databases.sql`.)*

**When to choose which backup strategy:**
- **Single-DB production/staging backups (`pg_dump -F c`):** Compressed, fast parallel restores (`-j`), and lets you extract individual tables.
- **Schema-only diffs / tiny DBs (`pg_dump -s` plain `.sql`):** Human-readable and easy to inspect or version in Git.
- **Full server migration (`pg_dumpall`):** Required when you need *all* databases plus cluster-wide roles and tablespaces.
- **Multi-TB clusters / point-in-time recovery (`pg_basebackup`):** Physical binary backup when logical dumps take too long or you need second-level recovery.
