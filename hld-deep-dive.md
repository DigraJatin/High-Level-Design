# HLD Deep Dives — The 5 Topics That Cover 80% of Interviews

> For each topic: *what it is → how it works → what can go wrong → the interview "say" line.*
> Built for a C++ dev — analogies to things you already know.

---

# 1. ID Generation (KGS / Snowflake)

## The problem
You need unique IDs at scale. A single auto-increment counter (like SQL's `AUTO_INCREMENT`) is a SPOF and bottleneck — every write must talk to one machine.

## Approach A: Key Generation Service (KGS)

**What:** A service that pre-generates millions of unique IDs ahead of time. App servers grab IDs in batches.

```
KGS DB:
┌──────────────────────────┐
│  available_keys table     │    ┌──────────────────┐
│  x7f2k9                  │    │  used_keys table  │
│  m3p8q1                  │    │  abc1234          │
│  r9t4w2                  │    │  def5678          │
│  ... (millions more)     │    │  ...              │
└──────────────────────────┘    └──────────────────┘
```

**How it works:**
1. On startup, KGS generates all possible 7-char base62 strings (or a large subset).
2. App server requests a batch (e.g., 1,000 keys).
3. KGS atomically moves those 1,000 keys from `available` → `used`.
4. App server keeps them in local memory, hands them out one-by-one to requests.
5. When batch runs low → fetch another batch from KGS.

**Why base62?** `[a-z, A-Z, 0-9]` = 62 characters. 7 chars = 62^7 = ~3.5 trillion combinations. URL-safe, no special characters.

**Deep dive (the 4 questions):**

| Question | Answer |
|---|---|
| KGS dies? | Run 2+ KGS instances, each assigned non-overlapping key ranges. If one dies, the other keeps serving. Lost unused keys are negligible. |
| Bottleneck? | Batching solves it — KGS is called once per 1,000 writes, not once per write. |
| Race condition? | Impossible — KGS hands out each key exactly once via atomic DB operation. Batches are exclusive per server. |
| App server dies with unused keys? | Those keys are lost. Out of trillions, losing 500 keys is meaningless. |

**C++ analogy:** Think of it like a memory pool allocator — pre-allocate a chunk, hand out pieces, grab a new chunk when empty.

## Approach B: Snowflake ID (Twitter's approach)

**What:** Generate a 64-bit unique ID by combining:

```
| 1 bit unused | 41 bits timestamp | 10 bits machine ID | 12 bits sequence |
```

- **Timestamp (41 bits):** milliseconds since a custom epoch → ~69 years of IDs.
- **Machine ID (10 bits):** up to 1,024 machines generating IDs in parallel.
- **Sequence (12 bits):** up to 4,096 IDs per millisecond per machine.

**Result:** each machine generates unique IDs independently — no coordination needed.

**When to use which:**

| | KGS | Snowflake |
|---|---|---|
| ID type | Short strings (base62) | 64-bit integers |
| Best for | URL shortener, paste bin (need short human-readable IDs) | Internal IDs, database keys (order doesn't matter to user) |
| Coordination | KGS is a shared service (but batching minimizes calls) | Zero coordination — each machine is independent |
| Ordering | No natural order | Roughly time-ordered (timestamp is the high bits) |

---

# 2. Caching (Redis) — Everything You Need

## What Redis is
An **in-memory key→value store**. Think of it as a giant `std::unordered_map` that lives on a separate server, shared by all your app servers.

```
C++ equivalent (conceptually):
std::unordered_map<std::string, std::string> redis;
redis["abc1234"] = "https://example.com/long-url";
auto result = redis.find("abc1234");  // ~0.1ms vs ~5-10ms for DB
```

**Why it's fast:** data lives in RAM (~100ns access) vs disk (~10ms for spinning disk, ~0.1ms for SSD).

## Core operations (what you'd "call" in your app)

```
GET key              → returns value or null (cache miss)
SET key value        → stores it
SET key value EX 300 → stores with 300-second TTL (auto-expires)
DEL key              → manual delete
MGET key1 key2 key3  → batch get (multiple keys at once)
```

## Cache strategies (when to write to cache)

### Write-around (DEFAULT — use this unless you have a reason not to)
```
WRITE: App → DB only (cache is not touched)
READ:  App → Cache → miss → DB → backfill cache
```
- First read is slow (cache miss), all subsequent reads are fast.
- Best for: **read-heavy systems** where most data is read far more than written.
- **URL shortener uses this.** Write the mapping to DB. On first redirect, cache miss → read DB → store in cache. All future redirects hit cache.

### Write-through
```
WRITE: App → DB + Cache simultaneously
READ:  App → Cache (almost always a hit)
```
- No cold-start miss — data is in cache immediately after write.
- Best for: systems where data is read immediately after writing (e.g., user profile update → user sees it right away).
- Downside: every write is slower (two writes instead of one).

### Write-back (write-behind)
```
WRITE: App → Cache only (DB updated later, async)
READ:  App → Cache (always a hit)
```
- Fastest writes — cache is in memory, DB write happens in background.
- Best for: write-heavy systems where slight data loss is acceptable (e.g., view counts, analytics).
- **RISK:** if cache dies before flushing to DB, data is **lost**. Never use for critical data.

### Summary table

| Strategy | Write speed | Read speed | Data safety | Default? |
|---|---|---|---|---|
| Write-around | Fast (1 write) | First read slow, then fast | Safe | **YES** |
| Write-through | Slower (2 writes) | Always fast | Safe | Sometimes |
| Write-back | Fastest | Always fast | **Risky** | Rarely |

## Cache eviction (cache is full — what to remove?)

| Policy | Rule | When to use |
|---|---|---|
| **LRU** (Least Recently Used) | Remove the item not accessed for the longest time | **Default choice** — works for most access patterns |
| **LFU** (Least Frequently Used) | Remove the item accessed fewest times overall | When some items are consistently popular over long periods |
| **TTL** | Every entry expires after N seconds | Guarantee freshness (e.g., don't serve stale data older than 5 min) |
| **Random** | Remove a random item | Simple, surprisingly decent, but unpredictable |

**Interview default:** LRU + TTL. Always say both.

## Cache problems (interview follow-ups)

### Cache stampede / thundering herd
**What:** A popular cache entry expires → thousands of requests simultaneously hit the DB for the same key.

```
Cache entry "trending-post" expires
→ 10,000 concurrent requests all get cache miss
→ All 10,000 hit the DB for the same row
→ DB gets crushed
```

**Fix:** **Locking.** First request that gets a cache miss acquires a lock and fetches from DB. All other requests wait for the lock (or get a slightly stale value). Only one DB query happens.

```
Thread 1: cache miss → acquire lock → query DB → update cache → release lock
Thread 2: cache miss → lock taken → wait → lock released → read from cache
Thread 3: cache miss → lock taken → wait → lock released → read from cache
```

**C++ analogy:** exactly like `std::mutex` protecting a shared resource. Same concept, distributed.

### Cache penetration
**What:** Requests for keys that **don't exist** in DB either. Every request is a cache miss AND a DB miss. Attacker could exploit this.

```
GET /nonexistent-key → cache miss → DB miss → cache miss → DB miss → ...
```

**Fix:** Cache the **null result** with a short TTL. "This key doesn't exist" is also worth caching.

```
Cache: "nonexistent-key" → NULL, TTL=60s
Next request: cache hit → return 404 immediately, DB not touched.
```

Alternative: **Bloom filter** in front of cache — quickly tells you "definitely not in DB" without checking.

### Cache avalanche
**What:** Many cache entries expire at the **same time** → massive DB spike.

**Fix:** Add a **random jitter** to TTLs. Instead of all entries expiring at exactly 3600s, use 3600 ± random(0, 300)s. Spreads out expiration.

## Redis architecture (just enough for interviews)

```
Single Redis:
[App Servers] ──► [Redis node]

Redis with replica (for availability):
[App Servers] ──► [Redis Primary] ──replicates──► [Redis Replica]
                       │                              │
                  (reads + writes)              (reads + failover)

Redis Cluster (for scale):
[App Servers] ──► [Redis Node 1: keys a-m] ──► [Replica 1]
              ──► [Redis Node 2: keys n-z] ──► [Replica 2]
              (data sharded across nodes)
```

**Interview sizing rule of thumb:**
- Single Redis node handles ~100K ops/sec and up to ~100GB RAM.
- For our URL shortener (4K reads/sec, 17GB cache): one node + one replica is plenty.
- At massive scale: Redis Cluster shards the keyspace automatically.

---

# 3. Message Queues (Kafka / SQS)

## The problem
Some work is slow, can fail, or doesn't need to happen before responding to the user. Doing it synchronously makes the user wait and makes your system fragile.

```
WITHOUT queue (synchronous):
User → App → [send email + update analytics + notify followers] → respond to user
              ↑ slow, if email fails the whole request fails

WITH queue (asynchronous):
User → App → respond to user (fast!)
              └→ drop tasks on queue → workers process later
                                       (email worker, analytics worker, etc.)
```

## What a message queue is

**C++ analogy:** A thread-safe `std::queue` shared between producer and consumer threads. But distributed across machines.

```cpp
// Conceptually:
std::queue<Task> messageQueue;  // shared, thread-safe, persistent

// Producer (app server):
messageQueue.push({"send_email", "user@example.com", "Welcome!"});

// Consumer (worker):
auto task = messageQueue.front();
messageQueue.pop();
processTask(task);  // send the email
```

The queue is a **separate service** (Kafka, SQS, RabbitMQ) that:
1. **Persists messages** — if a worker dies, the message isn't lost.
2. **Decouples** producers from consumers — they don't need to know about each other.
3. **Absorbs spikes** — if 10,000 messages arrive in 1 second, workers process them at their own pace.
4. **Retries** — if processing fails, the message goes back on the queue.

## Kafka vs SQS vs RabbitMQ (interview-level)

| | Kafka | SQS | RabbitMQ |
|---|---|---|---|
| **Model** | Distributed log (append-only) | Simple managed queue | Traditional message broker |
| **Ordering** | Per-partition ordering | No strict ordering (FIFO option exists) | Per-queue ordering |
| **Throughput** | Millions/sec | Thousands/sec | Tens of thousands/sec |
| **Retention** | Keeps messages for days/weeks (replayable) | Deletes after consumption | Deletes after consumption |
| **Managed?** | Self-hosted or managed (MSK) | Fully managed (AWS) | Self-hosted or managed |
| **Use when** | High-throughput event streaming, logs, analytics, event sourcing | Simple async tasks, decoupling services | Traditional pub/sub, routing |

**Interview rule of thumb:**
- Say **Kafka** when: high throughput, event streaming, need to replay events, analytics pipeline.
- Say **SQS** when: simple task queue, AWS ecosystem, don't want to manage infrastructure.
- Don't overthink it — either is fine for most problems. Name one and justify.

## Kafka architecture (enough for interviews)

```
                    ┌──────────────────────────────────┐
                    │          Kafka Cluster            │
                    │                                    │
Producers ────►     │  Topic: "url-analytics"            │     ────► Consumers
(App Servers)       │  ┌────────┐ ┌────────┐ ┌────────┐ │          (Workers)
                    │  │ Part 0 │ │ Part 1 │ │ Part 2 │ │
                    │  │ msg1   │ │ msg2   │ │ msg3   │ │
                    │  │ msg4   │ │ msg5   │ │ msg6   │ │
                    │  │ ...    │ │ ...    │ │ ...    │ │
                    │  └────────┘ └────────┘ └────────┘ │
                    └──────────────────────────────────┘
```

### Key concepts:

**Topic** — A named channel/category of messages. Like a mailbox label.
- Example: `url-analytics`, `email-notifications`, `payment-events`.
- You create one topic per type of event.

**Partition** — A topic is split into partitions. Each partition is an **ordered, append-only log**.
- Messages within one partition are **strictly ordered**.
- Different partitions are processed **in parallel** by different consumers.
- **Partition key** determines which partition a message goes to (e.g., hash of userId → same user's events always go to the same partition → ordered per user).

**Consumer group** — A set of consumers that share the work. Each partition is read by exactly one consumer in the group.
```
Partition 0 → Consumer A
Partition 1 → Consumer B
Partition 2 → Consumer C
(3 partitions, 3 consumers = perfect parallelism)
```

**Offset** — Each message has a position number in its partition. Consumers track their offset (how far they've read). If a consumer dies and restarts, it picks up from its last offset — no messages lost.

**Replication** — Each partition is replicated across multiple brokers (Kafka servers). If one broker dies, a replica takes over.

### Why Kafka is powerful

| Feature | What it means |
|---|---|
| **Durability** | Messages are written to disk + replicated. Nothing is lost. |
| **Replayability** | Messages are kept for days/weeks. A new consumer can read from the beginning. You can reprocess data. |
| **Ordering** | Messages are ordered within a partition. Use partition key to group related events. |
| **Scalability** | Add more partitions = more parallelism. Add more brokers = more capacity. |
| **Decoupling** | Producers don't know about consumers. Add new consumers without changing producers. |

### Kafka in our URL shortener (if analytics is added)

```
User clicks short URL
     │
     ▼
App Server: redirect user (302) immediately
     │
     └──► Produce event to Kafka topic "url-clicks":
          { shortId: "abc1234", timestamp: "...", ip: "...", referrer: "..." }
                │
                ▼
          Kafka topic "url-clicks" (partitioned by shortId)
                │
                ▼
          Analytics Workers consume events:
          → increment click count in analytics DB
          → aggregate by geo, referrer, time
          → populate dashboard
```

The user gets their redirect in ~1ms. Analytics happens async — nobody waits for it.

## When to use a queue — decision recap

```
Can the work happen AFTER the response?      → Queue it
Will traffic spike and crush workers?         → Queue it (absorbs bursts)
Does the work need retries on failure?        → Queue it (retry for free)
Do multiple services need the same event?     → Queue it (pub/sub)
Is the work fast and the user needs the result? → Do it synchronously
```

---

# 4. Fan-out (Push vs Pull vs Hybrid)

## The problem
User A posts something. Users B, C, D, ... Z follow A. How do they see the post in their feed?

## Push (fan-out on write)

```
A posts → immediately write the post to B's feed, C's feed, D's feed, ..., Z's feed
```

**Pros:** Reading the feed is instant — it's pre-computed.
**Cons:** If A has 10 million followers, you do 10 million writes. Slow and expensive.

```
Post event → Fan-out service → write to 10M feeds
                                (this takes minutes via queue + workers)
```

## Pull (fan-out on read)

```
B opens their feed → fetch all posts from people B follows → sort by time → display
```

**Pros:** Writing a post is instant — no fan-out at all.
**Cons:** Reading the feed is slow — must query multiple users' posts and merge.

## Hybrid (THE answer)

```
Normal users (< 10K followers) → PUSH: fan-out their posts to followers' feeds
Celebrities (> 10K followers)  → PULL: followers fetch celebrity posts at read time
```

```
B opens feed:
1. Read pre-computed feed (pushed posts from normal users) ← instant
2. Fetch latest posts from celebrities B follows ← small number of queries
3. Merge and sort ← fast
```

**Interview "say" line:**

> "Hybrid fan-out. Push for normal users — pre-compute feeds. Pull for celebrities — avoids writing to millions of feeds. On read, merge the pre-computed feed with fresh celebrity posts."

---

# 5. Consistent Hashing

## The problem
You have N cache/DB servers. You need to decide which server stores which key. Simple approach: `server = hash(key) % N`.

**Problem:** when you add or remove a server (N changes), `hash(key) % N` changes for almost EVERY key → massive cache invalidation / data reshuffling.

```
3 servers: hash("abc") % 3 = 1  → Server 1
4 servers: hash("abc") % 4 = 2  → Server 2  ← MOVED! cache miss!

Almost every key moves. Terrible.
```

## The solution: consistent hashing

**Imagine a circle (ring) from 0 to 2^32:**

```
                    0
                  /   \
               S1       S2
              /           \
            /               \
           |                 |
            \               /
              \           /
               S3       S4
                  \   /
                  2^32
```

1. Hash each **server name** → place it on the ring.
2. Hash each **key** → place it on the ring.
3. Walk clockwise from the key's position → first server you hit = that's where the key lives.

**When a server is added:** only keys between the new server and its predecessor move. Everything else stays put.

**When a server is removed:** only that server's keys move to the next server clockwise. Everything else stays put.

```
Remove S3:
- Only S3's keys move to S4 (the next clockwise server)
- S1 and S2's keys don't move at all
- Minimal disruption!
```

## Virtual nodes (solving uneven distribution)

With only 4 servers on the ring, the distribution might be uneven (one server gets 60% of keys). **Fix:** place each server at multiple points on the ring.

```
S1 → hash("S1-1"), hash("S1-2"), hash("S1-3")  ← 3 virtual nodes
S2 → hash("S2-1"), hash("S2-2"), hash("S2-3")
S3 → hash("S3-1"), hash("S3-2"), hash("S3-3")
```

More points on the ring → more even distribution. Typically 100-200 virtual nodes per server.

**C++ analogy:** Like using `std::map<int, ServerID>` where the int is the hash position on the ring. To find which server handles a key, do `map.lower_bound(hash(key))` and wrap around.

## When it comes up

- **Any system with sharding** — distributing data across DB nodes.
- **Distributed cache** — distributing cached keys across Redis nodes.
- **Load balancing** — consistent routing (same user always hits same server for session stickiness).

**Interview "say" line:**

> "I'd use consistent hashing to distribute keys across cache/DB nodes. When we add or remove a node, only a fraction of keys move — not all of them. With virtual nodes for even distribution."

---

# 6. Message Ordering & Deduplication

## Ordering problem
Messages arrive out of order. In chat: "Hello" arrives after "How are you?" — confusing.

**Fix per-entity ordering:**
- Assign a **sequence number** per conversation/entity.
- Consumer processes messages in sequence order.
- In Kafka: use the entity ID (e.g., `conversationId`) as the **partition key** → all messages for one conversation go to the same partition → ordered within that partition.

```
Message { conversationId: "chat-42", seqNo: 1, text: "Hello" }
Message { conversationId: "chat-42", seqNo: 2, text: "How are you?" }
→ Both go to the same Kafka partition (keyed by "chat-42")
→ Consumed in order: seqNo 1, then seqNo 2
```

## Deduplication problem
A message gets processed twice (network retry, consumer crash before committing offset).

**Fix — idempotency key:**
- Each message has a unique `idempotencyKey` (e.g., UUID).
- Before processing, check: "have I seen this key before?"
- If yes → skip. If no → process + record the key.

```
Worker receives: { idempotencyKey: "uuid-123", action: "charge $50" }
→ Check DB: "uuid-123" processed before? NO → charge $50, record "uuid-123"

Worker receives same message again (retry):
→ Check DB: "uuid-123" processed before? YES → skip. No double charge.
```

**C++ analogy:** Like checking a `std::unordered_set<std::string> processedKeys` before doing work.

**Interview "say" line:**

> "Ordering via partition key — all events for the same entity go to the same partition, processed in order. Deduplication via idempotency keys — each message has a unique ID, workers check before processing to prevent double-execution."

---

# Quick Reference — Which Deep Dive for Which Problem

| Problem | Most likely deep dive |
|---|---|
| URL Shortener | ID generation (KGS), cache strategy |
| Twitter / News Feed | Fan-out (push/pull/hybrid), cache strategy |
| Chat (WhatsApp) | Message ordering, WebSocket vs polling |
| Rate Limiter | Token bucket / sliding window, distributed counting |
| Distributed Cache | Consistent hashing, eviction, cache stampede |
| Payment System | Idempotency, exactly-once processing, saga pattern |
| YouTube / Netflix | CDN, transcoding pipeline (queue + workers) |
| Notification System | Fan-out, queue, priority queues |
| Uber / ride-sharing | Geo indexing (geohash/QuadTree), matching |
| Web Crawler | URL frontier (queue), politeness, dedup (bloom filter) |
