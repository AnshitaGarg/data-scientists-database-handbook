# Memcached

## Overview

Memcached is a free, open-source, high-performance distributed memory object caching system. Its job description is intentionally narrow: it caches small chunks of arbitrary data (strings or serialized objects) in RAM, keyed by a string, so that applications can avoid repeating expensive work — most commonly, hitting a slow database or recomputing an expensive result. Memcached does not try to be a general-purpose database; it has no durability, no query language, no data structures beyond a flat value, and no built-in replication. That narrowness is the point.

The project was created in 2003 by Brad Fitzpatrick for LiveJournal, which was struggling to keep its database tier from being overwhelmed as the site grew. Fitzpatrick noticed that LiveJournal's fleet of web servers had large amounts of underused RAM and wrote memcached to pool that spare memory into a shared, network-accessible cache that any application server could read from and write to, dramatically cutting the number of repeated database queries. It was released as open source in 2004, was quickly adopted far beyond LiveJournal, and today underpins the caching layers of many large web-scale services, including Facebook, Twitter, YouTube, Wikipedia, and Reddit, among others.

The problem Memcached solves is the classic "read amplification" problem of dynamic web applications: the same expensive query or computation (a rendered page fragment, a session lookup, a join-heavy SQL query, an API call to a third-party service) gets requested repeatedly, and the backing store or computation is far too slow to serve that volume directly. By keeping a flat, in-memory key-value cache in front of that slow path, applications can absorb most read traffic in microseconds and only fall back to the slow path on a cache miss.

Memcached's philosophy is minimalism and predictability: a small, stable protocol; a slab-based allocator that avoids memory fragmentation; a multithreaded design that scales linearly with cores for a workload that's almost entirely independent key lookups; and a strict "cache, not store" contract — data can vanish at any time (via eviction or a restart, unless warm restart is used) and applications must always be able to regenerate it. This is a deliberate contrast to Redis and similar servers, which trade away some of that simplicity for richer data types, persistence options, and clustering, in exchange for more moving parts.

## Key Features

- **Pure caching model** — Memcached stores opaque byte blobs (strings, serialized objects) against string keys; it has no concept of hashes, lists, sorted sets, or other server-side data structures. Any structure has to be serialized by the client before storage.
- **Slab allocator** — memory given to Memcached (via `-m`) is divided into fixed-size slabs of pre-allocated memory "pages" (default 1MB), which are then subdivided into fixed-size chunks per slab class; items are stored in the smallest chunk size that fits, which avoids fragmentation but means growth factor (`-f`) tuning matters for space efficiency.
- **LRU eviction per slab class** — each slab class maintains its own least-recently-used list; when a class is full, Memcached first reclaims expired items from the LRU tail and only evicts unexpired items as a last resort, tracked via `evictions` and `expired_unfetched` stats.
- **Multithreaded architecture** — worker threads (configurable via `-t`) each run their own libevent-based event loop and handle a subset of client connections, allowing Memcached to use multiple CPU cores for network I/O and request handling, unlike Redis's single-threaded command execution model.
- **Simplicity vs. Redis** — no persistence, no data structures, no scripting, no built-in pub/sub, no cluster protocol; clients are typically responsible for sharding across a pool of Memcached instances themselves (client-side consistent hashing), which keeps the server dead simple and horizontally scalable by just adding more nodes.
- **Multiple wire protocols** — a human-readable text protocol, a compact binary protocol, and the newer meta text protocol (`mg`, `ms`, `md`, etc.) that adds flags-based flexibility (e.g., conditional sets, opaque tokens) without the complexity of the binary protocol.
- **Multi-get** — clients can fetch many keys in a single round trip, which is the standard way to reduce network overhead when a page or request needs dozens of cached fragments at once.
- **Item expiration (TTL)** — every stored item can carry an expiration time (relative or absolute Unix timestamp); `0` means "never expire" (subject to eviction under memory pressure).
- **CAS (check-and-set)** — an optional compare-and-swap token lets clients implement optimistic concurrency control (only update an item if it hasn't changed since it was read).
- **Warm restart** — since 1.5.19-ish/newer releases, Memcached can restart its process (e.g., for a binary upgrade) and keep the previous cache contents in memory rather than starting cold, using a Unix domain socket handoff.
- **Extended storage / flash support** — newer versions support extending the cache onto flash/SSD-backed storage for larger, cheaper (if slower) capacity beyond pure RAM.
- **TLS and SASL authentication** — optional transport encryption and binary-protocol SASL auth for environments that need it, though Memcached deployments most commonly run inside a trusted private network without either.
- **No built-in replication or clustering** — high availability and horizontal scale are achieved by running a pool of independent, unaware-of-each-other Memcached nodes and letting the client library hash keys across them; if a node goes down, its keys are simply cache misses until it (or a replacement) comes back.

## Architecture Notes

Memcached's core is written in C and built around libevent for scalable, non-blocking network I/O. The server runs a configurable number of worker threads (`-t`, commonly matched to core count), each with its own event loop; incoming connections are distributed across threads, and each thread parses the protocol and executes commands for its assigned connections. Access to the shared item cache and hash table is coordinated with locks (historically a single global lock, evolved over versions into finer-grained locking to reduce contention), so the design scales close to linearly with cores for the highly parallel, mostly-independent-key workload Memcached is built for.

Memory management uses a slab allocator rather than generic malloc/free per item. At startup, the memory limit set with `-m` is carved into 1MB pages. The first time a page is needed for a given slab class (a size bucket, e.g., 96 bytes, 120 bytes, 152 bytes, growing by a configurable growth factor), it's split into fixed-size chunks for that class. An item is stored in the smallest class whose chunk size is greater than or equal to the item's total size (key + flags + data + per-item overhead, roughly 48-80 bytes depending on build/CAS options). Crucially, once a page is assigned to a slab class it cannot be reassigned to a different class in older versions (though newer Memcached versions can move pages between classes to rebalance based on usage patterns). Each slab class keeps its own LRU list, so eviction pressure in one item-size bucket doesn't affect others.

There is no persistence layer at all: Memcached keeps everything in RAM, with no on-disk snapshot, write-ahead log, or replication stream, and a process restart or crash empties the cache (unless warm restart is used, which hands the shared-memory segment to the new process via a Unix socket rather than serializing to disk). This is by design — Memcached assumes the cached data can always be regenerated from a system of record, so it optimizes purely for speed and simplicity rather than durability.

Scaling out is entirely a client concern: Memcached nodes do not talk to each other, gossip, or shard automatically. Client libraries implement consistent hashing (or similar) across a configured list of server addresses so that a given key consistently maps to the same node, and adding/removing nodes remaps only a fraction of keys. This pushes the complexity of topology management, retries, and failover to the client/application layer, which is exactly the trade Memcached makes for staying simple on the server side.

## When to Use / When Not To

**Use Memcached when:**
- You need a pure, high-throughput cache in front of a database or expensive computation and don't need server-side data structures, persistence, or messaging.
- Your access pattern is dominated by simple get/set/multi-get of opaque blobs (rendered HTML fragments, serialized objects, session blobs, computed results) at very large scale and low per-node overhead.
- You want to exploit many CPU cores on a single cache node without operational complexity — Memcached's multithreaded model handles that out of the box.
- You're comfortable (or already have tooling) doing client-side sharding across a pool of cache nodes, and you're fine with cache entries simply disappearing on eviction or restart.
- Memory efficiency and predictable per-item overhead matter more than feature richness — the slab allocator is very good at avoiding fragmentation for many same-sized small items.

**Avoid or be cautious when:**
- You need any of Redis's richer capabilities — sorted sets, lists, pub/sub, streams, transactions, Lua scripting, or built-in persistence/replication/clustering — Memcached simply doesn't have these.
- You need the cache to survive a restart or to be authoritative (a system of record) rather than a disposable cache — Memcached is not durable, and losing all cached data on restart is an expected, accepted behavior.
- You need atomic multi-key operations, complex conditional logic, or anything beyond simple get/set/incr/CAS on a single key.
- Your item sizes vary wildly and unpredictably — the slab allocator's fixed-size chunking can waste memory (internal fragmentation) if growth-factor tuning isn't done carefully.
- You need built-in high availability — there's no replica promotion or failover; you must build that at the client/application layer or simply tolerate cold cache misses on node loss.

## Installation & Setup

```bash
# Docker (quickest way to try Memcached locally)
docker run -d --name memcached -p 11211:11211 memcached:latest

# macOS (Homebrew)
brew install memcached
brew services start memcached

# Ubuntu/Debian
sudo apt-get update
sudo apt-get install memcached
sudo systemctl enable --now memcached

# Connect and issue a raw text-protocol command with netcat
printf 'set foo 0 0 5\r\nhello\r\n' | nc -q1 127.0.0.1 11211
# STORED

printf 'get foo\r\n' | nc -q1 127.0.0.1 11211
# VALUE foo 0 5
# hello
# END
```

## Working with Python

Install the recommended client:

```bash
pip install pymemcache
```

### 1. Connecting

```python
from pymemcache.client.base import Client
from pymemcache import serde

# Single-server connection.
# serde.pickle_serde lets us store Python objects (lists, dicts) transparently.
client = Client(("127.0.0.1", 11211), serde=serde.pickle_serde)

# For a pool of nodes, use HashClient for client-side consistent hashing.
from pymemcache.client.hash import HashClient

pool = HashClient(
    [("127.0.0.1", 11211), ("127.0.0.1", 11212)],
    serde=serde.pickle_serde,
)
```

### 2. Basic set/get operations

```python
# Simple string value with a 5-minute TTL (seconds)
client.set("user:1001:name", "Priya Shah", expire=300)
print(client.get("user:1001:name"))  # b"Priya Shah" or "Priya Shah" depending on serde

# Storing structured data (pickled automatically by serde.pickle_serde)
client.set("user:1001:profile", {"name": "Priya Shah", "plan": "pro", "logins": 42}, expire=300)
print(client.get("user:1001:profile"))

# Atomic counters (value must be stored as an integer/bytes first)
client.set("page:home:views", 0)
client.incr("page:home:views", 1)
client.incr("page:home:views", 5)
print(client.get("page:home:views"))

# Delete / check existence
client.delete("user:1001:name")
print(client.get("user:1001:name"))  # None
```

### 3. Differentiating pattern: multi-get and cache-aside

```python
# --- Multi-get: fetch many keys in a single round trip ---
client.set("product:1", {"name": "Keyboard", "price": 49.99}, expire=600)
client.set("product:2", {"name": "Mouse", "price": 19.99}, expire=600)
client.set("product:3", {"name": "Monitor", "price": 249.99}, expire=600)

keys = ["product:1", "product:2", "product:3", "product:4"]  # product:4 is a deliberate miss
results = client.get_many(keys)
print("Hits:", results)
missing = [k for k in keys if k not in results]
print("Misses (need DB fallback):", missing)


# --- Cache-aside pattern in front of a "slow" data source ---
import time

def slow_db_lookup(product_id: int) -> dict:
    """Stand-in for an expensive DB query or API call."""
    time.sleep(0.2)  # simulate latency
    return {"id": product_id, "name": f"Product {product_id}", "price": 9.99 * product_id}

def get_product(product_id: int) -> dict:
    cache_key = f"product:{product_id}"
    cached = client.get(cache_key)
    if cached is not None:
        return cached  # cache hit — fast path

    # cache miss — fall through to the slow path, then populate the cache
    value = slow_db_lookup(product_id)
    client.set(cache_key, value, expire=300)
    return value

print(get_product(42))  # slow the first time
print(get_product(42))  # fast — served from Memcached
```

### 4. Advanced example: a resilient caching layer with stampede protection and graceful degradation

```python
import time
import random
from pymemcache.exceptions import MemcacheError

def cached_query(cache_key: str, ttl: int, fetch_fn, lock_ttl: int = 10):
    """
    Cache-aside wrapper that:
      - serves from cache on hit
      - uses a short-lived lock key to prevent multiple processes from
        all recomputing the same expensive value at once (cache stampede)
      - degrades gracefully by calling fetch_fn directly if Memcached is unreachable
    """
    try:
        cached = client.get(cache_key)
        if cached is not None:
            return cached

        lock_key = f"lock:{cache_key}"
        # add() only succeeds if the key does not already exist -> acts as a mutex
        got_lock = client.add(lock_key, "1", expire=lock_ttl)

        if not got_lock:
            # Someone else is already recomputing this value; briefly wait and retry once.
            time.sleep(0.05 + random.random() * 0.1)
            cached = client.get(cache_key)
            if cached is not None:
                return cached
            # Fall through and compute anyway rather than blocking indefinitely.

        value = fetch_fn()
        client.set(cache_key, value, expire=ttl)
        client.delete(lock_key)
        return value

    except MemcacheError:
        # Memcached is down or unreachable — degrade to calling the source directly
        # rather than taking the whole application down with it.
        return fetch_fn()


def expensive_report():
    time.sleep(0.3)
    return {"generated_at": time.time(), "total_sales": 123456.78}

report = cached_query("report:daily_sales", ttl=60, fetch_fn=expensive_report)
print(report)
```

## Project Ideas

1. **Read-through cache layer for a Django/Flask app backed by Postgres.** Wrap the ORM's expensive queries (dashboard aggregates, product listings) in a cache-aside helper keyed by query signature, using `get_many`/`set_many` to batch-fetch related objects on list pages, and short TTLs (30-120s) to bound staleness without hammering the database.
2. **Session store for a horizontally scaled web tier.** Store session data as a pickled dict per `session_id`, with an expiration matching session lifetime, and use consistent hashing (`HashClient`) across a pool of Memcached nodes so any web server in the fleet can read/write any user's session without sticky routing.
3. **Fan-out API aggregator with multi-get.** Build an endpoint that assembles a page from many independent pieces (user profile, recommendations, notification count, ad targeting flags) — cache each piece under its own key with an appropriate TTL, and use a single `get_many` call to fetch everything in one round trip, falling back to per-piece cache-aside recomputation only for the misses.

## Official Resources

- Homepage: https://memcached.org/
- About page: https://memcached.org/about
- Documentation: https://docs.memcached.org/
- Wiki (design notes, internals): https://github.com/memcached/memcached/wiki
- GitHub source: https://github.com/memcached/memcached
- pymemcache (Python client): https://github.com/pinterest/pymemcache
