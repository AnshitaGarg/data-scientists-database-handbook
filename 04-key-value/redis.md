# Redis

## Overview

Redis ("REmote DIctionary Server") is an open-source, in-memory data structure server. Unlike a typical key-value store that only maps strings to strings, Redis lets every value be a richly typed structure — a hash, a list, a set, a sorted set, a stream, or a probabilistic structure like a HyperLogLog — and it exposes atomic, low-latency operations on each of those types directly on the server. This is why the Redis project describes itself less as a "cache" and more as a "data structure server": the data types are not a convenience layer bolted on top of a byte-array store, they are the product.

Redis was created by Salvatore Sanfilippo in 2009 while he was trying to improve the scalability of a real-time web analytics startup. Existing key-value stores at the time only handled simple string values, which forced application developers to serialize and deserialize complex data on every read and write. Sanfilippo's insight was to push the data structures into the server itself, so operations like "increment a counter," "push onto a queue," or "add a member to a set" could happen atomically and in a single round trip, without a client ever needing to read-modify-write a blob. The project grew quickly beyond its original use case and is now maintained under the stewardship of Redis Ltd. (the company that also sells Redis Software/Redis Cloud), with the core distributed under the Redis Source Available License 2.0 (RSALv2) / Server Side Public License (SSPLv1) as of recent releases, alongside a Redis Open Source track.

The problems Redis solves are the ones that classic relational or document databases are too slow or too heavyweight for at sub-millisecond latency: caching hot data, session storage, rate limiting, leaderboards, real-time counters, job/message queues, distributed locks, and lightweight pub/sub messaging. Because the entire (or working) dataset lives in RAM, Redis routinely serves reads and writes in well under a millisecond, and its data structures let you move logic (like "give me the top 10 by score" or "atomically decrement this counter only if it's above zero") into the database instead of the application.

Redis's philosophy is deliberately narrow: keep the core simple, single-threaded for command execution (so there's no need to reason about lock contention on data structures), and fast, while offering optional durability (RDB snapshots, AOF logs) rather than baking in ACID transactional guarantees comparable to a disk-oriented RDBMS. Extensibility is handled through Lua/Functions scripting and modules rather than by constantly growing the core command set, and horizontal scale is handled by Redis Cluster's hash-slot sharding rather than a general-purpose distributed query planner.

## Key Features

- **Strings** — the base type; can hold text, serialized JSON/binary blobs, or numbers with atomic `INCR`/`INCRBY`/`INCRBYFLOAT`, plus bit-level operations (bitmaps, `BITFIELD`) for compact counters and flags.
- **Hashes** — field/value maps ideal for representing objects (e.g., a user record) without needing to serialize the whole object to update one field.
- **Lists** — linked lists of strings supporting O(1) push/pop from both ends (`LPUSH`/`RPUSH`/`LPOP`/`RPOP`), used for queues, activity feeds, and producer/consumer patterns (including blocking pops `BLPOP`/`BRPOP`).
- **Sets** — unordered collections of unique strings with O(1) membership tests and native set algebra (`SINTER`, `SUNION`, `SDIFF`) for tagging, deduplication, and relationship modeling.
- **Sorted sets (ZSETs)** — unique members ordered by a floating-point score, backing leaderboards, priority queues, and range/rank queries (`ZRANGE`, `ZRANGEBYSCORE`, `ZINCRBY`) in logarithmic time.
- **Streams** — an append-only log data type (`XADD`/`XREAD`/`XRANGE`) with consumer groups, used for event sourcing and lightweight message-queue workloads with at-least-once delivery semantics.
- **Pub/Sub** — `PUBLISH`/`SUBSCRIBE` messaging for fire-and-forget broadcast between clients; works cluster-wide, though messages are not persisted or replayable (Streams are the durable alternative).
- **Persistence: RDB and AOF** — RDB takes compact point-in-time binary snapshots (fork + copy-on-write) ideal for backups and fast restarts; AOF appends every write command to a log (with configurable `fsync` policy — always/everysec/no) for much stronger durability; the two can be combined, and Redis 7+ uses a multi-part AOF (base + incremental files plus a manifest).
- **Lua scripting and Functions** — `EVAL`/`EVALSHA` and server-side Functions let you execute custom logic atomically inside the server, avoiding round trips for multi-step operations.
- **Transactions** — `MULTI`/`EXEC`/`WATCH` provide optimistic-locking transactions that queue and atomically apply a batch of commands.
- **Redis Cluster** — native sharding across up to 16,384 hash slots, with masters and replicas, gossip-based failure detection, and automatic resharding without downtime.
- **Replication and Sentinel** — asynchronous primary-replica replication plus Redis Sentinel for automated monitoring, notification, and failover in non-clustered deployments.
- **Additional/extended data types** — geospatial indexes (`GEOADD`, `GEOSEARCH`), probabilistic structures (HyperLogLog, and via modules: Bloom/Cuckoo filters, Top-K, t-digest), JSON, time series, and vector sets for similarity search — some ship in core, others via Redis Stack modules.
- **Key expiration (TTL)** and multiple configurable eviction policies (LRU, LFU, random, volatile/allkeys variants) for cache-style usage.

## Architecture Notes

Redis's command execution engine is fundamentally single-threaded: one thread runs an event loop (built on epoll/kqueue/select depending on platform) that processes client commands one at a time. This eliminates the need for internal locking on data structures and makes every command's stated time-complexity (e.g., O(1) for `GET`, O(log N) for sorted-set operations) an accurate, uncontended cost. Since Redis 6, additional I/O threads can be enabled to parallelize the socket read/parse and write/flush stages around that single command-execution thread, which helps network-bound throughput without reintroducing data races on the core structures; background tasks like RDB writing, AOF rewriting, and lazy freeing of large keys are offloaded to child processes or separate threads so they don't block the main loop.

All data is stored in RAM in per-key data structures native to the type (e.g., a hash table for a Redis hash, a skip list plus hash table for a sorted set, a quicklist for a list). Memory is managed by an allocator (jemalloc by default on Linux) and the `maxmemory` setting combined with an eviction policy determines what happens when memory pressure is reached — Redis will evict keys (by LRU/LFU approximation or randomly) or, if configured with `noeviction`, start rejecting writes.

Because RAM is volatile, Redis persistence is opt-in and comes in two independent mechanisms that can be combined: RDB point-in-time snapshots (produced by a forked child process using copy-on-write, so the parent keeps serving traffic) and the AOF, which logs every write and can be replayed on restart with a tunable durability/performance trade-off via the `appendfsync` setting. Redis can also run with no persistence at all, which is common for pure caching deployments where losing data on restart is acceptable.

For scaling beyond a single node, Redis Cluster partitions the 16,384-slot key space across multiple master nodes (a key's slot is `CRC16(key) mod 16384`, with "hash tags" — `{...}` in the key name — letting you force related keys onto the same slot for multi-key operations). Each master can have one or more replicas for failover; nodes gossip cluster state over a binary cluster bus and use a Raft-inspired majority-agreement process to promote a replica when a master is detected as failed. Clients that hit the wrong node receive a `MOVED` or `ASK` redirection during resharding. Outside of Cluster mode, simpler primary-replica asynchronous replication plus Sentinel processes (that monitor primaries and orchestrate failover) is a common alternative for teams that don't need automatic sharding.

## When to Use / When Not To

**Use Redis when:**
- You need sub-millisecond reads/writes for hot data — caching (cache-aside, write-through), session stores, or feature flags.
- Your workload maps naturally onto its data structures — counters, leaderboards (sorted sets), queues (lists/streams), rate limiters (strings/sorted sets with TTL), real-time dashboards, deduplication (sets/HyperLogLog).
- You want atomic multi-step operations without a full transactional RDBMS (`INCR`, `MULTI`/`EXEC`, Lua scripts).
- You need lightweight pub/sub or a message broker for smaller-scale, latency-sensitive event distribution.
- Your working set reasonably fits in RAM (across one node or a cluster), or you're fine using Redis as a look-aside cache in front of a system-of-record database.

**Avoid or be cautious when:**
- Your dataset is large relative to available RAM and cost-per-GB matters more than latency — a disk-oriented store will be far cheaper.
- You need rich ad hoc querying (joins, secondary indexes, complex aggregations) — Redis is not a query engine; that belongs in a relational or document database.
- You need strong durability guarantees equivalent to a WAL-backed RDBMS by default — Redis persistence is optional and tunable, and the simplest configurations can lose recent writes on crash.
- You need Streams/pub-sub to behave like a full-fledged durable message broker (e.g., Kafka) with long retention, replay across arbitrary offsets at scale, and rich consumer semantics — Streams cover a lot of ground but aren't a drop-in Kafka replacement for heavy log-retention workloads.
- Licensing matters to your organization — recent Redis versions are distributed under RSALv2/SSPLv1 rather than a traditional OSI-approved open-source license; organizations that require OSI licensing sometimes turn to forks such as Valkey.

## Installation & Setup

```bash
# Docker (quickest way to try Redis locally)
docker run -d --name redis -p 6379:6379 redis:latest

# macOS (Homebrew)
brew install redis
brew services start redis

# Ubuntu/Debian
sudo apt-get update
sudo apt-get install redis-server
sudo systemctl enable --now redis-server

# Connect with the CLI
redis-cli -h 127.0.0.1 -p 6379
127.0.0.1:6379> PING
PONG
127.0.0.1:6379> SET greeting "hello"
OK
127.0.0.1:6379> GET greeting
"hello"
```

## Working with Python

Install the official client:

```bash
pip install redis
```

### 1. Connecting

```python
import redis

# Basic connection (decode_responses=True returns str instead of bytes)
r = redis.Redis(host="localhost", port=6379, db=0, decode_responses=True)

print(r.ping())  # True

# Connection pooling (recommended for applications with many concurrent calls)
pool = redis.ConnectionPool(host="localhost", port=6379, db=0, decode_responses=True)
r = redis.Redis(connection_pool=pool)
```

### 2. Basic set/get operations

```python
# Strings with an expiration (TTL) — classic cache pattern
r.set("user:1001:name", "Priya Shah", ex=3600)  # expires in 1 hour
print(r.get("user:1001:name"))                  # "Priya Shah"
print(r.ttl("user:1001:name"))                  # seconds remaining

# Atomic counters
r.incr("page:home:views")
r.incrby("page:home:views", 5)

# Hashes for structured objects
r.hset("user:1001", mapping={"name": "Priya Shah", "plan": "pro", "logins": 42})
print(r.hgetall("user:1001"))
r.hincrby("user:1001", "logins", 1)

# Lists as a simple queue
r.rpush("jobs:queue", "job:1", "job:2")
next_job = r.lpop("jobs:queue")

# Sets for tagging / membership
r.sadd("post:55:tags", "python", "databases", "redis")
print(r.sismember("post:55:tags", "redis"))  # True
```

### 3. Differentiating structures: sorted sets for a leaderboard, and Pub/Sub

```python
# --- Sorted set leaderboard ---
r.zadd("leaderboard:global", {"alice": 1500, "bob": 2100, "carol": 1800})
r.zincrby("leaderboard:global", 50, "alice")          # alice scores 50 more points

top_3 = r.zrevrange("leaderboard:global", 0, 2, withscores=True)
print("Top 3:", top_3)

rank = r.zrevrank("leaderboard:global", "alice")       # 0-indexed rank, highest first
print(f"Alice's rank: {rank}")

# --- Pub/Sub ---
def publisher():
    r.publish("notifications", "New order #4821 received")

def subscriber():
    pubsub = r.pubsub()
    pubsub.subscribe("notifications")
    for message in pubsub.listen():
        if message["type"] == "message":
            print("Received:", message["data"])
            break  # demo: stop after first message

# In real code these run in separate processes/threads;
# here we just show the API shape.
```

### 4. Advanced example: a sliding-window rate limiter and a session store

```python
import time
import uuid

# --- Rate limiter (sliding window using a sorted set) ---
def is_allowed(user_id: str, limit: int = 5, window_seconds: int = 60) -> bool:
    """Allow at most `limit` requests per `window_seconds` per user."""
    key = f"ratelimit:{user_id}"
    now = time.time()
    window_start = now - window_seconds

    pipe = r.pipeline()
    pipe.zremrangebyscore(key, 0, window_start)   # drop requests outside the window
    pipe.zadd(key, {str(uuid.uuid4()): now})       # record this request
    pipe.zcard(key)                                # count requests in the window
    pipe.expire(key, window_seconds)               # let the key self-clean
    _, _, count, _ = pipe.execute()

    return count <= limit

for i in range(7):
    allowed = is_allowed("user:42", limit=5, window_seconds=60)
    print(f"Request {i + 1}: {'allowed' if allowed else 'blocked'}")


# --- Session store ---
def create_session(user_id: str, ttl_seconds: int = 1800) -> str:
    session_id = str(uuid.uuid4())
    r.hset(f"session:{session_id}", mapping={"user_id": user_id, "created_at": time.time()})
    r.expire(f"session:{session_id}", ttl_seconds)
    return session_id

def get_session(session_id: str):
    data = r.hgetall(f"session:{session_id}")
    if not data:
        return None
    r.expire(f"session:{session_id}", 1800)  # refresh TTL on access ("sliding" session)
    return data

sid = create_session("user:42")
print("Session created:", sid)
print("Session data:", get_session(sid))
```

## Project Ideas

1. **Real-time leaderboard service for a game or trivia app.** Use sorted sets (`ZADD`/`ZINCRBY`/`ZREVRANGE`) keyed per game/season for score ranking, hashes for per-player profile metadata, and TTL-based keys for time-boxed events (e.g., "weekly leaderboard"). Expose a small FastAPI wrapper so scores update and rank lookups stay under a few milliseconds even under bursty traffic.
2. **API response cache with cache-aside pattern in front of a Postgres/analytics query.** Model cache keys as `endpoint:params_hash`, store JSON-serialized results as strings with an appropriate TTL, and use `SETNX`/`SET ... NX` plus short-lived locks to prevent cache-stampede on expensive queries. Track hit/miss counters with `INCR` to measure cache effectiveness over time.
3. **Event-driven pipeline using Redis Streams as a lightweight Kafka alternative.** Producers `XADD` events (e.g., clickstream or IoT sensor readings) to a stream; multiple consumer groups (`XREADGROUP`) process the same stream independently (one for real-time alerting, another for batch aggregation into a data warehouse), using `XACK`/`XPENDING` to track processing and handle retries/dead-lettering for failed messages.

## Official Resources

- Homepage: https://redis.io/
- Documentation: https://redis.io/docs/latest/
- Data types overview: https://redis.io/docs/latest/develop/data-types/
- Persistence (RDB/AOF): https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/
- Cluster specification: https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/
- Command reference: https://redis.io/docs/latest/commands/
- redis-py (Python client): https://github.com/redis/redis-py
- GitHub source: https://github.com/redis/redis
