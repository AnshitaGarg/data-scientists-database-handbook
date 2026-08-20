# SQLite

## Overview

SQLite is a **self-contained, serverless, zero-configuration, transactional SQL database engine**, distributed as a small C library that is compiled directly into the application using it, rather than run as a separate server process ([sqlite.org/about.html](https://www.sqlite.org/about.html)). Development began on May 9, 2000, and the project's own framing of its purpose is unusually specific: SQLite should be thought of "not as a replacement for Oracle but as a replacement for `fopen()`" — that is, it competes with ad hoc file I/O and custom file formats, not with client/server databases ([sqlite.org/whentouse.html](https://www.sqlite.org/whentouse.html)). The entire database — tables, indices, triggers, and views — lives in a single ordinary disk file that is cross-platform and freely copyable between 32-bit and 64-bit, big-endian and little-endian systems.

The problem SQLite solves is the enormous space of applications that need real SQL and real transactional guarantees but do not need (and would be actively harmed by the operational overhead of) a client/server database process. Its documented design goals are captured in its own tagline, "Small. Fast. Reliable. Choose any three," and its stated commitment to long-term maintenance: the project intends to support the current file format through at least the year 2050 ([sqlite.org/about.html](https://www.sqlite.org/about.html)). Because it requires no administration, no separate server to install or secure, and no network configuration, SQLite has become — by the project's own claim, and by widely cited industry usage — the most widely deployed database engine in the world, embedded in virtually every mobile OS, most web browsers, and countless desktop applications.

In the broader database landscape, SQLite occupies a fundamentally different slot than PostgreSQL or MySQL: it is not a competitor for multi-user, network-accessed, high-write-concurrency systems, but the default choice for **local, single-process (or low-concurrency multi-process) data storage** — embedded devices and IoT, application file formats, local caches of server data, data analysis and ad hoc querying of CSV-shaped data, and testing. The official documentation is explicit that SQLite is the wrong tool when data must be accessed concurrently by many writers, when the database is accessed over a network filesystem, or when the dataset outgrows what a single machine's disk can hold — in those situations it recommends a client/server engine like MySQL or PostgreSQL instead ([sqlite.org/whentouse.html](https://www.sqlite.org/whentouse.html)).

SQLite's core design philosophy is defined by extreme reliability engineering paired with extreme simplicity: full ACID transactions that survive power loss and OS crashes, a public-domain license placing the source in the public domain for any use, and a test suite the project describes as achieving 100% branch coverage across millions of test cases — an unusually rigorous verification standard for an open-source project, justified by how deeply embedded and unsupervised SQLite deployments typically are (inside phones, browsers, and appliances where there is no DBA to fix a corrupted file) ([sqlite.org/about.html](https://www.sqlite.org/about.html)).

## Key Features

- **Serverless, in-process architecture** — the database engine is a library linked directly into the host application; there is no separate server process, no network protocol, and no client/server round-trip.
- **Zero-configuration** — no installation, setup, startup, shutdown, or administration required; "just open a file."
- **Single-file database format** — an entire database (tables, indexes, triggers, views) is one ordinary disk file, portable across architectures and operating systems, making it a natural application file format.
- **Full ACID transactions** — atomic, consistent, isolated, and durable, including correct recovery after a crash or power failure.
- **Two journaling modes**: the traditional rollback journal, and **Write-Ahead Logging (WAL)** mode, which appends changes to a separate `-wal` file instead of overwriting the database in place, allowing readers and a single writer to proceed concurrently and reducing fsync overhead ([sqlite.org/wal.html](https://www.sqlite.org/wal.html)).
- **Full-featured SQL** including partial indexes, indexes on expressions, common table expressions (including recursive CTEs), and window functions.
- **JSON support via the JSON1 extension** (functions like `json_extract`, `json_each`, `json_set`) built into the standard amalgamation.
- **Dynamic/flexible typing** — SQLite uses type affinity rather than strict static column typing by default, though `STRICT` tables (available in modern SQLite) can enforce rigid typing when desired.
- **In-memory databases** — a database can live entirely in RAM (`:memory:`) for disposable, high-speed scratch storage, useful in testing and ephemeral computation.
- **Tiny footprint** — the compiled library is under 900 KiB with all features enabled, and can be made smaller by omitting optional features, making it suitable for embedded and resource-constrained devices.
- **Large capacity ceiling despite its simplicity** — a single database file can grow up to 281 terabytes (2^48 bytes), with row/BLOB sizes up to roughly 1 gigabyte, so "embedded" does not imply "toy-scale."
- **Extremely simple C API with bindings in dozens of languages**, plus a built-in TCL binding; Python ships SQLite support in its standard library (`sqlite3` module) with no separate driver install required.
- **Public domain source code** — free for any use, commercial or private, with no licensing friction.

## Architecture Notes

SQLite's defining architectural choice is that there is no server: the "database engine" is a linkable library (`libsqlite3` or the single-file "amalgamation" source) that executes entirely inside the calling process's address space. A SQL statement is compiled by SQLite's own query planner and virtual machine (a bytecode engine, conceptually similar to how a scripting language VM works) into a program that is then run against B-tree structures stored directly in the database file. There is no network stack, no authentication layer, and no separate process boundary between "the database" and "the application" — the operating system's normal file I/O and file-locking primitives are what SQLite uses to coordinate access between processes that open the same file, which is precisely why it performs poorly over network filesystems: those primitives (especially locking) are frequently unreliable or high-latency across NFS-style mounts ([sqlite.org/whentouse.html](https://www.sqlite.org/whentouse.html)).

Storage is organized as a single file containing one or more B-tree structures (one per table and one per index), and prior to WAL mode, transactional durability worked via a **rollback journal**: before modifying a page, SQLite copies its original content into a separate journal file, writes changes directly into the main database file, and deletes the journal on commit — giving atomicity by allowing full rollback to the pre-transaction state if a crash occurs mid-write. **WAL mode inverts this**: instead of touching the database file during a transaction, new/changed pages are appended sequentially to a separate `-wal` file, and a commit is just a marker written into that log; readers keep reading the unmodified main database file (or the WAL, for newer pages) while writers append, so readers and one writer can proceed concurrently without blocking each other. Periodically — by default once the WAL file reaches about 1000 pages (~4MB) — a **checkpoint** operation folds the WAL's contents back into the main database file. WAL mode is persistent per-database-file once enabled (`PRAGMA journal_mode=WAL;`), trades a modest read-side cost (readers must consult a growing WAL) for substantially better write throughput and concurrency, and comes with documented limits: it does not work over network filesystems (it needs shared memory), transactions larger than ~100MB perform poorly, and it produces extra `-wal`/`-shm` files that make WAL mode a poor fit if you need SQLite's single-file property preserved as an application file format ([sqlite.org/wal.html](https://www.sqlite.org/wal.html)).

The concurrency model that falls out of this architecture is simple and strict: **SQLite supports exactly one writer at a time per database file**, regardless of journal mode; multiple readers can proceed concurrently with each other, and (in WAL mode) concurrently with the single writer, but two writers cannot make progress simultaneously — the second blocks (or immediately fails with `SQLITE_BUSY`, depending on the configured busy timeout) until the first commits or rolls back. In practice individual write transactions are typically sub-millisecond to low-millisecond, so this limitation matters far less than it sounds for most local, single-application workloads, but it is the central architectural fact that governs whether SQLite is appropriate for a given system: as soon as a workload genuinely needs multiple independent processes writing to the same logical database at high concurrency, or needs the database to live on a different machine than the application (i.e., accessed over a network), SQLite's own documentation says to use a client/server database instead ([sqlite.org/whentouse.html](https://www.sqlite.org/whentouse.html)).

## When to Use / When Not To

| Use SQLite when... | Consider something else when... |
|---|---|
| The database and the application live on the same device/process (desktop apps, mobile apps, embedded/IoT devices) | Multiple machines need to read/write the same database over a network |
| You need an application file format (SQLite is explicitly designed to replace ad hoc file formats) | You need many concurrent writers hitting the same database simultaneously at high throughput |
| You're doing local data analysis — importing CSVs and querying them with real SQL | Your dataset is approaching multi-terabyte scale and needs to span multiple disks/machines |
| You need a lightweight local cache of data normally served by a bigger backend, to cut latency/network calls | You need row-level fine-grained access control or network-level authentication for many distinct client identities |
| You want zero-admin testing/CI fixtures or an in-memory database for fast unit tests | You need built-in replication, clustering, or high-availability failover (SQLite has none of this natively) |
| You're serving a low/medium-traffic website (the SQLite project itself serves ~400-500K requests/day from SQLite) | You're serving a high-traffic, write-heavy website that needs to scale writes across multiple servers |

## Installation & Setup

SQLite typically needs no separate server install at all — it ships as a library, and Python's standard library already includes it. The commands below are for the `sqlite3` command-line shell, useful for inspecting `.db` files directly.

```bash
# Docker (mainly useful for a consistent CLI environment / scripting, not a long-running server)
docker run --rm -it -v "$PWD:/data" keinos/sqlite3 sqlite3 /data/devdb.sqlite3

# macOS (Homebrew) — CLI shell; the library itself already ships with macOS/Python
brew install sqlite

# Debian/Ubuntu (native package) — CLI shell and headers
sudo apt update
sudo apt install -y sqlite3 libsqlite3-dev

# Open/connect via the sqlite3 CLI (creates the file if it doesn't exist)
sqlite3 devdb.sqlite3
```

## Working with Python

Python's standard library ships the `sqlite3` module — no separate install or driver required.

```python
import sqlite3

# 1. Connecting (a plain file path creates/opens a database file on disk)
conn = sqlite3.connect("devdb.sqlite3")
conn.row_factory = sqlite3.Row  # access columns by name
cur = conn.cursor()

# 2. Creating a schema/table
cur.executescript("""
    CREATE TABLE IF NOT EXISTS customers (
        id          INTEGER PRIMARY KEY AUTOINCREMENT,
        name        TEXT NOT NULL,
        email       TEXT NOT NULL UNIQUE,
        attributes  TEXT,  -- JSON stored as text, queried via JSON1 functions
        created_at  TEXT DEFAULT (datetime('now'))
    );
    CREATE TABLE IF NOT EXISTS orders (
        id           INTEGER PRIMARY KEY AUTOINCREMENT,
        customer_id  INTEGER NOT NULL REFERENCES customers(id),
        total_cents  INTEGER NOT NULL,
        placed_at    TEXT DEFAULT (datetime('now'))
    );
""")
conn.commit()

# 3. Inserting data (single + bulk with executemany)
cur.execute(
    "INSERT INTO customers (name, email, attributes) VALUES (?, ?, ?)",
    ("Ada Lovelace", "ada@example.com", '{"tier": "gold", "tags": ["vip", "beta"]}'),
)
ada_id = cur.lastrowid

orders = [(ada_id, 4599), (ada_id, 1299), (ada_id, 8800)]
cur.executemany(
    "INSERT INTO orders (customer_id, total_cents) VALUES (?, ?)",
    orders,
)
conn.commit()

# 4. Querying with a JOIN and an aggregate subquery
cur.execute("""
    SELECT c.name,
           c.email,
           agg.order_count,
           agg.lifetime_cents
    FROM customers c
    JOIN (
        SELECT customer_id,
               COUNT(*) AS order_count,
               SUM(total_cents) AS lifetime_cents
        FROM orders
        GROUP BY customer_id
    ) agg ON agg.customer_id = c.id
    ORDER BY agg.lifetime_cents DESC;
""")
for row in cur.fetchall():
    print(dict(row))

# 5. Advanced: WAL mode + an in-memory scratch database + JSON1 query
conn.execute("PRAGMA journal_mode=WAL;")               # enable WAL for concurrent readers/writer
conn.execute("PRAGMA synchronous=NORMAL;")             # common pairing with WAL for durability/speed balance

# Query JSON attributes using the JSON1 extension (built into modern SQLite)
cur.execute("""
    SELECT name, json_extract(attributes, '$.tier') AS tier
    FROM customers
    WHERE json_extract(attributes, '$.tier') = 'gold'
      AND EXISTS (
          SELECT 1 FROM json_each(attributes, '$.tags') WHERE value = 'vip'
      );
""")
for row in cur.fetchall():
    print(dict(row))

# A separate in-memory database for fast, disposable computation (e.g. test fixtures)
mem_conn = sqlite3.connect(":memory:")
mem_conn.execute("CREATE TABLE scratch (k TEXT, v INTEGER)")
mem_conn.execute("INSERT INTO scratch VALUES ('answer', 42)")
print(mem_conn.execute("SELECT * FROM scratch").fetchall())
mem_conn.close()

conn.close()
```

```sql
-- Equivalent ad hoc SQL, runnable directly in the sqlite3 CLI
PRAGMA journal_mode=WAL;
SELECT name, json_extract(attributes, '$.tier') AS tier
FROM customers
WHERE json_extract(attributes, '$.tier') = 'gold';
```

## Project Ideas

**1. Desktop application file format**
Build a small desktop note-taking or CAD-style app where every "document" is literally a single `.myapp` file that is, under the hood, a SQLite database (tables for note content, revision history, and attached blobs). This directly leverages SQLite's stated design goal of being an application file format rather than a server database — cross-platform portability of a single file, ACID guarantees on save, and no install/admin burden for the end user. Core tables: `documents(id, title, updated_at)`, `blocks(id, document_id, order_index, content)`, `revisions(id, document_id, snapshot, created_at)`.

**2. Offline-first mobile/edge sync cache**
Build a mobile or edge-device app that keeps a local SQLite database as the source of truth for offline use, using WAL mode so the UI (reader) and a background sync process (writer) don't block each other, and periodically reconciles with a remote server API. This showcases SQLite's serverless, zero-configuration nature on constrained devices and its WAL-mode concurrency model, which is exactly the profile (embedded, single device, one writer, need for responsive reads) the official documentation calls out as SQLite's sweet spot. Core tables: `local_records(id, remote_id, payload_json, dirty, updated_at)`, `sync_log(id, record_id, action, synced_at)`.

**3. CSV-to-SQL data analysis toolkit**
Build a CLI tool that ingests arbitrary CSV files into a fresh SQLite database (one table per file, inferring column types), then lets an analyst run arbitrary SQL — joins, window functions, CTEs — across the ingested files without setting up any server. This matches SQLite's officially documented "data analysis" use case (import CSVs, run reports) and is a great showcase of getting real relational analytics on ad hoc tabular data with zero infrastructure. Core tables/data flow: dynamically created `<source_filename>` tables per CSV, an optional `import_log(file, row_count, imported_at)` table, and read-only analysis queries against an in-memory (`:memory:`) copy for throwaway exploration.

## Official Resources

- [sqlite.org](https://www.sqlite.org/) — official project site
- [sqlite.org/about.html](https://www.sqlite.org/about.html) — what SQLite is, design philosophy, and history
- [sqlite.org/features.html](https://www.sqlite.org/features.html) — feature list (SQL support, JSON1, transactions, footprint)
- [sqlite.org/whentouse.html](https://www.sqlite.org/whentouse.html) — official guidance on appropriate vs. inappropriate use cases
- [sqlite.org/wal.html](https://www.sqlite.org/wal.html) — Write-Ahead Logging mode: mechanics, benefits, and limitations
- [sqlite.org/download.html](https://www.sqlite.org/download.html) — current release downloads (source, precompiled binaries, documentation)
