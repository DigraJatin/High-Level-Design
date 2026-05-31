# HLD Template — From Zero to Cracking the Round

> Built for a strong coder with **no backend experience**. Part 1 teaches every term (QPS, LB, cache, DB types, rate limiter…) in plain English. Part 2 is the generic 7-step script you run for **every** HLD question. Part 3 is a decision cheat-sheet ("if you see X, use Y").
>
> Read Part 1 once. Then for every practice problem, just run Part 2 and reach into Part 3.

---

# PART 1 — Concepts 101 (learn these words once)

You don't need deep backend skills. You need to know **what each building block is and when to reach for it.** Each below = *what it is → why it exists → when you say it.*

## Traffic & scale vocabulary
- **QPS (Queries Per Second)** — how many requests/sec the system handles. *Why:* it sizes everything. *Estimate it:* `daily active users × actions per user ÷ 86,400 (seconds/day)`. Peak ≈ 5–10× average.
- **Latency** — time for one request to complete (e.g., "p99 < 200ms" = 99% of requests faster than 200ms). *Lower = snappier.*
- **Throughput** — total work/sec the system can push through. *(QPS is throughput of requests.)*
- **Read-heavy vs write-heavy** — ratio of reads to writes. *Why it matters:* read-heavy → add caches + read replicas; write-heavy → shard + use queues.
- **Availability** — % uptime ("99.9%"). *Achieved by:* redundancy (no single point of failure).
- **Consistency** — do all users see the same data instantly? (see CAP below).

## The building blocks (your toolbox)

### Load Balancer (LB)
- **What:** a traffic cop sitting in front of many identical servers, spreading requests across them.
- **Why:** one server can't handle all traffic, and if it dies everything dies. LB gives scale + no single point of failure.
- **When you say it:** the moment you have more than one app server. "Clients hit a load balancer that distributes to stateless app servers."
- **Key idea:** app servers must be **stateless** (no user data stored on the server) so any server can handle any request.

### Cache (e.g., Redis)
- **What:** a super-fast in-memory key→value store that sits in front of the database.
- **Why:** reading from memory (microseconds) is ~1000× faster than disk/DB. Saves the DB from repeated work.
- **When you say it:** read-heavy data that's read far more than it changes (user profiles, hot tweets, config). "Cache the hot 20% of data with a TTL."
- **Terms:** **TTL** = time-to-live (auto-expire after N seconds). **Cache hit/miss** = found/not-found in cache. **Eviction** (LRU) = drop least-recently-used when full.

### CDN (Content Delivery Network)
- **What:** servers spread worldwide that store copies of static files (images, video, JS/CSS) close to users.
- **Why:** serving a video from a server near the user is fast; from across the world is slow.
- **When you say it:** any images/video/static assets. "Serve media from a CDN at the edge."

### Database — SQL vs NoSQL (the part you asked about)
- **SQL (relational: Postgres, MySQL)**
  - **What:** tables with rows/columns and strict schema; supports JOINs and ACID transactions.
  - **Use when:** data is **relational**, you need **transactions / strong consistency** (payments, orders, inventory, bookings — anything where being wrong = money lost).
- **NoSQL (DynamoDB, Cassandra, MongoDB)**
  - **What:** flexible, schema-less, built to scale horizontally across many machines. Usually accessed by a key.
  - **Use when:** **massive scale**, simple **lookup-by-key** access, flexible/changing schema, and **eventual consistency is OK** (feeds, sessions, metadata, logs, chat messages).
- **Rule of thumb:** *Need transactions / strong consistency / complex relations → SQL. Need huge scale + simple access + can tolerate slight delay → NoSQL.*
- **Shard key / partition key:** the field used to split data across machines (e.g., split by `userId`). Pick one that spreads load evenly.

### Database Replication
- **What:** keep copies of the DB. One **primary** takes writes; **replicas** serve reads.
- **Why:** scales reads + survives a machine dying.
- **When you say it:** read-heavy systems. "Writes go to primary, reads to replicas."

### Sharding / Partitioning
- **What:** split one huge DB into many smaller ones by a key (e.g., users A–M on shard 1, N–Z on shard 2).
- **Why:** when data/writes are too big for one machine.
- **When you say it:** write-heavy or huge-data systems. Watch for **hot shards** (one shard getting too much traffic, e.g., a celebrity user).

### Message Queue (Kafka, SQS, RabbitMQ)
- **What:** a buffer between producers and consumers. You drop a task in; workers process it later.
- **Why:** **decouples** services, **absorbs traffic spikes**, enables **async** work (don't make the user wait).
- **When you say it:** anything that can happen in the background — sending emails/notifications, processing uploads, analytics. "Enqueue the job; workers process it with retries."

### Rate Limiter
- **What:** caps how many requests a client can make (e.g., 100/min per user).
- **Why:** prevents abuse, protects servers from overload, ensures fairness.
- **When you say it:** public APIs, login endpoints, anything abusable. Common algorithm: **token bucket** (each user has tokens that refill over time; each request spends one).

### Blob / Object Store (Amazon S3)
- **What:** cheap storage for large files (images, videos, backups).
- **Why:** databases are bad at storing big binary files.
- **When you say it:** "Store the file in S3, keep only its URL + metadata in the DB."

### CAP Theorem (consistency vs availability)
- In a distributed system, during a network failure you must choose: **Consistency** (everyone sees the latest data, or errors out) **or** **Availability** (always responds, but data might be slightly stale).
- **Strong consistency:** payments, inventory, bookings (can't double-sell a seat).
- **Eventual consistency:** likes, view counts, feeds (fine if a like shows up a second late).
- **The senior move:** state the choice *per data type* and *why*.

---

# PART 2 — The Generic 7-Step Script (run for EVERY question)

### Step 1 — Functional Requirements (3 min)
List only 3–5 core features. ("URL shortener: create short URL, redirect, custom alias, analytics.") Confirm scope with the interviewer before moving on.

### Step 2 — Non-Functional Requirements (3 min)
State targets out loud (juniors skip this):
- Scale (users, QPS)? · Latency target? · Read:write ratio? · Strong or eventual consistency? · Availability?

### Step 3 — Capacity Estimation (3 min, rough)
Show the method, round hard:
- QPS: `users × actions ÷ 86,400`, then ×10 for peak.
- Storage: `writes/day × size × retention`.
- That's enough — it justifies caches/sharding later.

### Step 4 — API Design (3 min)
Define a few endpoints (contract before architecture):
```
POST /shorten   {longUrl, alias?}  -> {shortUrl}
GET  /{shortId}                     -> 301 redirect
```
Mention auth, pagination (cursor-based), idempotency for writes.

### Step 5 — Data Model + Storage Choice (4 min)
- Sketch main entities + how they're accessed.
- Pick SQL vs NoSQL using Part 1's rule, and **say why**.
- Name the shard key if it's big.

### Step 6 — High-Level Architecture: the DEFAULT DIAGRAM (8–10 min)
Start from this every time, then specialize:
```
        Clients
          │
      [DNS / CDN]              ← static assets, media
          │
     [Load Balancer]
          │
   [API / App Servers]         ← stateless, scale horizontally
          │
   ┌──────┼───────────┬──────────────┐
[Cache]  [Database]  [Message Queue] [Blob Store]
(Redis) (primary +    (Kafka/SQS)     (S3)
         replicas)        │
                    [Async Workers]
```
Then **specialize**:
- URL shortener → focus on ID generation + cache + KV store.
- Typeahead → add a Trie/search service + Top-K trending.
- Chat → add a WebSocket gateway + presence service.
- Video → emphasize CDN + a transcoding pipeline (via queue + workers).

### Step 7 — Deep Dive + Bottlenecks (8–10 min)
Pick 1–2 components and go deep. Always address:
- **Hot keys / celebrity problem** → caching, fan-out trade-offs.
- **Single point of failure** → replication, multi-AZ.
- **Scale reads** → cache + replicas. **Scale writes** → shard + queue.
- **Where you chose eventual vs strong consistency** and why.

---

# PART 3 — Decision Cheat-Sheet ("if you see X, use Y")

| If the problem has… | Reach for… |
|---|---|
| More than one server | **Load Balancer** + stateless servers |
| Lots of reads of rarely-changing data | **Cache (Redis)** + **read replicas** |
| Images / video / static files | **CDN** + **Blob store (S3)** |
| Money, orders, inventory, bookings | **SQL** + **strong consistency** + transactions |
| Huge scale, key-based access, flexible schema | **NoSQL** (DynamoDB/Cassandra) + **eventual consistency** |
| Background work (emails, uploads, analytics) | **Message Queue** + async **workers** |
| Data too big for one DB | **Sharding** (pick a good shard key) |
| Abuse / fairness / public API | **Rate Limiter** (token bucket) |
| Autocomplete / search | **Trie / inverted index** |
| "Trending" / "top N" | **Top-K** (heap / count-min sketch) over a time window |
| "Nearby" / location queries | **Geo index** (geohash / QuadTree) |
| Celebrity user with millions of followers | **Hybrid fan-out** (push for normal, pull for celebs) |

## Fan-out on write vs read (classic feed trade-off)
- **Write (push):** precompute each follower's feed at post time → fast reads, expensive for celebrities.
- **Read (pull):** build feed at read time → cheap writes, slower reads.
- **Hybrid** → push for normal users, pull for celebrities. *(State this as the answer.)*

---

# PART 4 — Meta-Rules & Common Mistakes
- **You drive.** Narrate every step; don't wait to be asked.
- **Order matters:** requirements → estimate → API → data → architecture → deep dive → trade-offs.
- **Breadth first, depth on request.** Get a working whole before zooming in.
- **Always state trade-offs:** "I chose X over Y because…" — the #1 senior signal.
- **Time-box** each step; glance at the clock.

**Avoid:**
- Drawing boxes before stating requirements/scale.
- One giant DB with no caching/sharding story.
- Hand-waving consistency ("it'll just sync").
- Forgetting the queue for background work.
- Going silent — keep thinking out loud.

---

# PART 5 — The Interview Reflexes (memorize these)

> These are pattern-matched rules. Hear the trigger → say the move. Run down this list during any HLD problem; most of your design falls out of it automatically.

## A. Scaling reflexes
- **"Scale the system"** → **scale horizontally** (add more machines), not vertically (one bigger machine). Big systems scale out.
- **Many servers** → put a **Load Balancer** in front (spreads traffic + removes single point of failure).
- **Multiple servers** → make them **stateless** (no per-user data in local memory; keep shared state in a DB/cache). Stateless = interchangeable = freely add/remove.
- **Any component** → ask **"what if this one box dies?"** → add redundancy (replicas, multiple instances, multi-AZ). **No single point of failure (SPOF).**

## B. Read vs write reflexes
- **Read-heavy** → add a **cache** (Redis) for hot data + **read replicas** (primary for writes, replicas for reads).
- **Write-heavy / data too big for one machine** → **shard** (partition) the data; pick a shard key that spreads load **evenly** (hash the key).
- **Real systems use both:** **shard** the data *and* **replicate** each shard. (Sharding = split *different* data for write scaling; Replication = copy *same* data for read scaling + availability.)
- **Reads ≫ writes (e.g., 100:1)** → the estimate itself *justifies* the cache. Always do the math first, then "therefore, cache."

## C. Latency & geography reflexes
- **Images / video / static files, or global users** → serve from a **CDN** (edge servers near the user).
- **Big files** → store in a **blob store (S3)**, keep only the URL + metadata in the DB.
- **Hot/viral item** → it's naturally **cached**, so it's cheap — say so instead of over-engineering.

## D. Slow / background work reflexes
- **Slow, bulk, or fire-and-forget work** (emails, notifications, video transcoding, analytics, fan-out) → **don't do it in the request**; drop it on a **message queue** (Kafka/SQS) and process with **workers**.
- **Traffic spikes** → a **queue** absorbs the burst (tasks wait politely) so workers don't get crushed.
- **Work might fail** → queue gives you **retries** for free.

## E. Database choice reflexes
- **Money, orders, inventory, bookings, anything transactional/relational** → **SQL** + **strong consistency** + transactions.
- **Massive scale, simple key-based lookups, flexible schema, can tolerate slight staleness** → **NoSQL** (DynamoDB/Cassandra) + **eventual consistency**.
- **Rule of thumb:** *Need transactions/relations/correctness → SQL. Need huge scale + simple access → NoSQL.*

### DB decision flowchart
```
Need transactions / joins / relations?  ──YES──►  SQL (Postgres/MySQL)
         │
         NO
         │
         ▼
Simple key-based lookup?  ──YES──►  NoSQL (DynamoDB/Cassandra)
         │
         NO
         │
         ▼
Think harder about the access pattern.
```
Then layer on: **Need strong consistency?** → leans SQL. **Need massive scale + eventual OK?** → leans NoSQL. **Both seem fine?** → pick either, state the trade-off.

### Cache decision flowchart
```
Read-heavy (reads ≫ writes)?  ──YES──►  Add cache (Redis)
         │
         NO
         │
         ▼
Same data read repeatedly (hot keys)?  ──YES──►  Add cache
         │
         NO
         │
         ▼
Need sub-10ms reads?  ──YES──►  Add cache
         │
         NO
         │
         ▼
Probably don't need a cache.
```
**Cache is almost always yes** in interviews. If you computed read QPS > 1,000 or read:write > 10:1, just add it.

### Message Queue decision flowchart
```
Can this work happen AFTER the response?  ──YES──►  Queue it (Kafka/SQS)
         │                                          (emails, notifications,
         NO                                          transcoding, analytics,
         │                                           fan-out)
         ▼
Will traffic spike and crush workers?  ──YES──►  Queue it (absorbs bursts)
         │
         NO
         │
         ▼
Does the work need retries on failure?  ──YES──►  Queue it (retry for free)
         │
         NO
         │
         ▼
Do it synchronously in the request.
```
**Rule of thumb:** if the user doesn't need to *wait* for it, queue it.

### Interview ballpark guidelines (QPS)
| QPS Range | Feeling | Design implication |
|---|---|---|
| < 100 | **Trivial** | A single anything handles it |
| 100 – 1,000 | **Light** | Single DB is fine, cache optional |
| 1,000 – 10,000 | **Moderate** | Single DB works, add cache for reads |
| 10,000 – 100,000 | **Heavy** | Cache + read replicas; consider sharding writes |
| 100,000+ | **Massive** | Sharding mandatory, multi-layer caching |

### Interview ballpark guidelines (Storage)
| Size | Feeling | Design implication |
|---|---|---|
| < 1 TB | Small | Fits on one machine |
| 1 – 10 TB | Medium | One machine technically, replicate for safety |
| 10+ TB | Large | Start sharding |

### Capacity estimation pattern (memorize)
1. **Get the seed number** from interviewer (monthly users/requests)
2. **Write QPS** → seed ÷ 2.6M (seconds in a month)
3. **Read QPS** → write QPS × read:write ratio
4. **Peak** → 2–5× average
5. **Storage** → size per record × total records over N years
6. **Cache** → 20% of daily read volume × record size (Pareto rule)
7. **Say what the numbers mean** — which reflexes do they trigger?

## F. Consistency reflexes (the senior signal)
- **Never** say "I'll just make it consistent." State the choice **per data type**:
  - **Strong consistency** → payments, inventory, seat booking (wrong data = real loss; better to error than be wrong).
  - **Eventual consistency** → likes, view counts, feeds, follower counts (a 1-second delay is harmless; always-available wins).
- **Replication lag** exists → a freshly written value may be briefly stale on a replica. Acknowledge it; decide if it matters for that data.

## G. Specialized building-block reflexes
- **Abuse / fairness / public API** → **rate limiter** (token bucket) at the gateway.
- **Autocomplete / search** → **Trie / inverted index**.
- **"Trending" / "top N"** → **Top-K** (heap / count-min sketch) over a time window.
- **"Nearby" / location queries** → **geo index** (geohash / QuadTree).
- **Need unique IDs at scale** → **ID generation service** (counter+base62 with pre-allocated ranges, or pre-generated keys) — avoid one global counter (SPOF/bottleneck).
- **Feed/timeline with followers** → **fan-out**: push for normal users, **pull for celebrities** (hybrid). Pure push dies on celebrities; pure pull is slow.

## H. Process reflexes (how you carry yourself)
- **You drive.** Narrate everything; never go silent.
- **Order:** requirements → estimate → API → data model → architecture diagram → deep-dive → bottlenecks/trade-offs.
- **Breadth first, depth on request.** Get a working whole, then zoom in where asked.
- **Always justify:** "I chose X over Y **because**…" — the single biggest senior signal.
- **Start from the master skeleton** (Client → CDN → LB → stateless app → cache → DB primary/replicas → queue → workers), then keep/drop pieces per problem.

---

# PART 6 — Deep Dive Toolkit

## The Deep Dive Formula (apply to ANY component)
When the interviewer says "go deeper on X," run these four questions:

```
1. What if this component DIES?         → redundancy / failover
2. What if it becomes a BOTTLENECK?     → scale it / batch / pre-fetch
3. What if there's a RACE CONDITION?    → locking / atomic ops / pre-allocation
4. What if data is INCONSISTENT?        → replication strategy / conflict resolution
```

You already know the fixes from your reflexes. Deep dive = pick one box in your diagram and stress-test it with these four questions.

## Common Deep Dive Topics (covers 80% of interview deep dives)

| Topic | Problems it appears in | What to know |
|---|---|---|
| **ID generation** (KGS / Snowflake) | URL shortener, paste bin, unique ID system | Pre-generation, batching, base62, range allocation per server |
| **Cache strategy** | Any read-heavy system | **Write-around:** write to DB only, cache on read (most common). **Write-through:** write to both DB + cache. **Write-back:** write to cache only, async flush to DB (risky). |
| **Fan-out** (push vs pull) | News feed, Twitter, notifications | Push for normal users, pull for celebrities, hybrid = the answer |
| **Consistent hashing** | Any sharded/distributed system | Ring-based; adding/removing nodes moves minimal keys; use virtual nodes to avoid hotspots |
| **Message ordering & dedup** | Chat, payments, event processing | Sequence IDs per conversation/entity, idempotency keys to prevent double-processing |

## Cache Strategies — Quick Reference

| Strategy | Write path | Read path | Use when |
|---|---|---|---|
| **Write-around** | Write to DB only | Read: check cache → miss → read DB → backfill cache | Read-heavy, can tolerate first-read cache miss. **Default choice.** |
| **Write-through** | Write to DB + cache simultaneously | Read: always from cache | Data must be immediately available in cache after write |
| **Write-back** | Write to cache only, async flush to DB | Read: always from cache | Ultra-low write latency needed. Risk: cache dies → data lost |

**Interview default:** write-around + LRU eviction + TTL. Say it unless you have a reason not to.

---

## Practice Targets (run the 7-step script on each)
URL Shortener · Typeahead/Autocomplete · News Feed (Twitter) · Chat (WhatsApp) · Rate Limiter · Web Crawler · YouTube/Netflix streaming · Uber backend · Notification system · Distributed ID generator.
