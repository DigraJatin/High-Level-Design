# HLD Basics — Crash Course + Deep Dives

> Everything from the crash course and our Q&A in one place, for revision. Built for a C++ dev new to backend. Each concept = *what it is → why it exists → when you reach for it*, plus the **one-liners** to remember.

---

# PART 1 — The Life of a Growing App

Every building block exists because the previous setup broke under load. Learn the *story* and you can derive the architecture live.

## 0. What a "backend" even is
A user's device (**client**) sends a **request** over the internet to your computer (**server**), which does work and sends back a **response**. Data that must survive lives in a **database (DB)**.
```
[Client: phone/browser] ──request──► [Server: your code] ──► [Database]
                        ◄─response──                     ◄──
```
All of HLD = handling **more** of these, **faster**, without **losing data** or **going down**.

## 1. Day 1: one server, one DB
```
[Clients] ──► [1 Server] ──► [1 Database]
```
Fine for 100 users. Breaks when you get popular.

## 2. Too many users → scale
- **Vertical scaling (scale up):** buy a bigger server. Easy, but has a ceiling and is still one machine (SPOF).
- **Horizontal scaling (scale out):** add more servers. Near-infinite, survivable.
- **Reflex:** when asked to scale → **scale horizontally.**

## 3. Many servers → Load Balancer (LB)
```
                 ┌──► [Server A]
[Clients] ──► [LB]──► [Server B]
                 └──► [Server C]
```
- **What:** traffic cop in front of servers; client only knows the LB.
- **Why:** spreads load + if a server dies, LB stops routing to it → **no single point of failure (SPOF)**.

## 4. Trap: servers must be STATELESS
If Server A stores "user is logged in" in its own memory, the next request hitting Server B breaks.
- **Fix:** servers store **no per-user state locally**; shared state goes to a shared DB/cache.
- **Why it matters:** stateless servers are interchangeable → freely add/remove. (Recurring interview point.)

## 5–6. DB is the bottleneck → Cache
Apps are usually **read-heavy** (often ~100:1 reads:writes). First lever: **caching**.
- **What:** a fast **in-memory** store (e.g., **Redis**) in front of the DB holding hot data.
- **Why:** RAM is ~1000× faster than disk, and it offloads the DB.
```
[Server] ──► [Cache: Redis] ──(miss only)──► [Database]
```
**Cache-aside flow:**
```
1. Need user 42 → ask cache.
2. HIT  → return instantly.
   MISS → read DB → store in cache → return.
3. Next time → HIT.
```
- **TTL** = auto-expire after N seconds (avoid stale-forever).
- **Eviction (LRU)** = when full, drop Least Recently Used.
- **Reflex:** read-heavy + low latency → **add a cache** (say what you cache + the TTL).

**Master request path:** `Client → LB → stateless servers → cache → DB`.

---

# PART 2 — Scaling Data, Queues & Trade-offs

## 7. DB can die / too many reads → Replication
Keep **copies** of the DB. One **Primary (leader)** takes **writes**; **Replicas (followers)** copy it and serve **reads**.
```
                 ┌──► [Replica 1] ─┐
[Servers] write ─► [ PRIMARY ] ────┼──► reads from replicas
                 └──► [Replica 2] ─┘
```
- **Scales reads** + **survives failure** (a replica is promoted = **failover**).
- **Replication lag:** after a write, replicas are briefly **stale** (the copy takes a few ms). Seed of the consistency discussion.
- **Reflex:** read-heavy → primary for writes, replicas for reads.

## 8. Data too big / too many writes → Sharding
Replication copies the *whole* dataset. If the dataset itself is too big, **split** it.
```
            ┌─ Shard 1: users A–H
[Router] ───┼─ Shard 2: users I–P
            └─ Shard 3: users Q–Z
```
- **Shard key** = field you split on (usually a **hash** of `userId` so load spreads evenly).
- **Hot shard / hotspot:** one shard gets disproportionate traffic (celebrity, "today's data"). Fix: pick an even-spreading key.
- **Replication vs Sharding:**
  - Replication = *same* data copied → **read scaling + availability**.
  - Sharding = *different* data split → **write scaling + huge datasets**.
  - **Real systems use both: shard the data, and replicate each shard.**

## 9. Slow work → Message Queues
Don't make the user wait for slow/bulk work (video transcode, notifying 10k followers). Do it **async**.
```
[App Server] ──drop task──► [Queue: Kafka/SQS] ──► [Worker 1] [Worker 2]
```
- **Decouples** services (app just drops the task, replies instantly).
- **Absorbs spikes** (1M tasks wait politely instead of crashing workers).
- **Retries** for free if a worker fails.
- **Reflex:** slow / bulk / fire-and-forget (emails, notifications, transcoding, analytics, fan-out) → **queue + workers**.

## 10. Global users / big files → CDN
```
[User in India] ──► [CDN edge in Mumbai] ──(miss)──► [Origin in Virginia]
```
- **What:** global network of edge servers caching **static content** (images, video, JS/CSS) near users.
- **Why:** distance = latency; serving locally is far faster + offloads bandwidth.
- **Reflex:** images/video/static or global users → **CDN**. Big files → **blob store (S3)**, keep URL+metadata in DB.

## 11. CAP — Consistency vs Availability
During a **network partition** (machines can't talk), you must choose:
- **Consistency (C):** every read returns the latest data, or errors. (Never serve stale/wrong.)
- **Availability (A):** always respond, but data may be stale.

| Data type | Choose | Why |
|---|---|---|
| Bank balance, inventory, bookings | **Strong consistency** | wrong data = real loss; better to error |
| Likes, view counts, feeds, followers | **Eventual consistency** | 1s late is harmless; always-up wins |

- **Reflex (senior signal):** state the choice **per data type**, with *why*.

## Master diagram (the skeleton for every problem)
```
                    [Clients]
                       │
                 [DNS / CDN] ──► static files, global edge
                       │
                 [Load Balancer]
                       │
   ┌───────────────────┼───────────────────┐
[App] (stateless)  [App]               [App]
   │                                     │
[Cache: Redis]                    drop slow tasks
   │                                     │
[DB] PRIMARY(writes) ──► REPLICAS   [Queue] ──► [Workers]
 sharded by key                     (emails, notifications,
                                     transcoding, analytics)
```
**Every HLD = start from this, keep/drop pieces, deep-dive the hard part.**

---

# PART 3 — Deep Dives (from our Q&A)

## A. How do you get strong consistency in a sharded + replicated SQL DB?
Replication lag only happens with **asynchronous** replication — and you control that.

**Async vs Sync replication:**
```
ASYNC (lag):  Client─write─►PRIMARY──"OK"──►Client   (replies first)
                              └─(copies later)─► replicas      ← briefly stale

SYNC (no lag): Client─write─►PRIMARY──copy──►replicas ✓✓
                              └◄─wait for acks─┘
                              └──"OK"──►Client   (replies after)   ← slower
```

**Four mechanisms for strong consistency:**
1. **Read from the leader** — the primary always has the latest committed data; route critical reads there.
2. **Quorum reads/writes (W + R > N)** — write to W copies, read from R; if W+R>N they overlap → always see latest. (e.g., N=3,W=2,R=2.)
3. **Consensus (Raft/Paxos)** — replica group elects one leader; a write commits only when a **majority** agree → single consistent view.
4. **Transactions (ACID)** — all-or-nothing operations within the DB (why you pick SQL for money).

**Sharding twist:**
- **Single-shard transaction** = easy (normal ACID). → **Choose a shard key (e.g., `account_id`) so related data is co-located** and most ops stay single-shard.
- **Cross-shard transaction** = hard → **Two-Phase Commit (2PC)** (prepare → commit across both) or **Saga** (steps + compensating undo).
- Make payment writes **idempotent** (idempotency key) so a retry doesn't double-charge.

## B. "If I read from the leader, doesn't that overload it again?"
No — **route reads by freshness requirement:**
- **Must-be-fresh reads (rare):** "enough balance to authorize NOW?" → leader.
- **Stale-OK reads (the bulk):** history, statements, dashboards → the replicas.

Why leader load stays fine:
1. The critical balance check usually lives **inside the write transaction** (`SELECT ... FOR UPDATE`) — it was already going to the leader, not extra load.
2. Per-shard, the leader only handles its **slice** (e.g., 1/3), not the whole world.
3. If even fresh-read load is too high → **quorum reads** spread it across nodes (no single hotspot).

**One-liner:** *Send to the leader only reads that can't be stale (rare, often part of the write); everything else → replicas.*

## C. CAP — can't we drop P and keep C+A?
**No.** A **network partition** is a fact of nature, not a design choice — networks *will* fail. So in any distributed system, **P is mandatory**; the real choice is **C vs A during a partition**.
- Drop P only by being a **single non-distributed node** (then you lose scaling + availability anyway).
- **CP system:** during partition, refuse/error to stay correct (payments, inventory).
- **AP system:** during partition, answer with possibly-stale data to stay up (likes, feeds).
- CAP only bites **during** a partition; when healthy you get both.

**PACELC (fuller model):** *if **P**artition → choose **A** or **C**; **E**lse (normal) → choose **L**atency or **C**onsistency.* Even with no partition, more consistency = more waiting = more latency.

## D. Consistency = waiting = latency (sync vs quorum)
Strong consistency always means **waiting to coordinate with more nodes** before confirming/answering. Two families:

**Leader-based:**
| Knob | Gives consistency by | Latency cost |
|---|---|---|
| Synchronous replication | leader waits for replica acks | wait for slowest replica |
| Read from leader | leader has latest | concentrates fresh reads on leader |

**Leaderless (quorum):**
| Knob | Gives consistency by | Latency cost |
|---|---|---|
| W + R > N | write/read sets overlap | every read & write waits for multiple nodes |

**The dial:**
```
FAST/WEAK ◄──────────────────────────► SLOW/STRONG
async, W=1/R=1, read any replica   sync, W+R>N, read leader/quorum
"faster, briefly stale"            "slower, always correct"
```
- Leader-based uses **sync replication + read-leader**; leaderless uses **W+R>N quorum**. Same trick (wait for more nodes), different shape.

## E. Rate Limiter
- **What:** caps requests per client per window (e.g., 100/min); over-limit → HTTP **429**.
- **Why:** prevent abuse/DDoS, protect servers, fairness, cost control.
- **Where:** at the **API gateway / LB**, *before* app servers (drop junk early).
```
[Clients] ──► [Gateway + Rate Limiter] ──► [App Servers] ──► [DB]
                     └─ reject excess with 429
```
**Algorithms:**
- **Token bucket (default):** tokens refill at a rate; each request spends one; allows **bursts**. Name this one.
- **Leaky bucket:** processes at a steady rate; smooths bursts.
- **Fixed window counter:** count per calendar window; flaw = **edge bursting** at window boundary.
- **Sliding window:** rolling window from "now"; fixes edge bursting; slightly more cost.

**Distributed catch:** many gateway nodes with local counts → user bypasses limit by hitting different nodes (stateless problem again). **Fix:** store counters in **Redis** (shared, atomic `INCR`/Lua).

**Say:** *"Token-bucket rate limiter at the gateway; counters in Redis so the limit is global; over-limit → 429 with Retry-After."*

---

# PART 4 — Using the Estimation Numbers

**The numbers are ammunition to justify building blocks.** Order-of-magnitude is enough. Compute → compare to a threshold → reach for the block → say the chain.

| Number | Rough threshold | What it decides |
|---|---|---|
| **Writes/sec** | one primary ~1k–5k | high → **shard** + **queue** for spikes |
| **Reads/sec** | one DB ~low thousands; cache ~100k+ | high → **cache + replicas**; sets **# app servers** |
| **Storage** | one machine ~ few TB | bigger → **shard / NoSQL**; big files → **S3** |
| **Latency (p99)** | e.g., <100ms | tight → **cache, CDN**, in-memory, **async** slow work |
| **Availability** | 99.9% vs 99.99% | higher → **replication, multi-AZ/region, failover** |

**Flow:** `estimate → compare to "one machine does ~X" → if it exceeds, add the scaling block → say it out loud.`

**Scoring sentence:** *"~40k reads/sec at peak; a single DB tops out around a few thousand, so I'll add Redis + replicas — the DB only sees cache misses."*

---

# PART 5 — API Protocols (come up in Step 4: API design)

| Term | One-liner | When |
|---|---|---|
| **HTTPS** | encrypted HTTP | default for client-facing; assume it |
| **REST** | simple HTTP + JSON (GET/POST) | default client↔server, ~90% of the time |
| **gRPC** | fast binary, service-to-service | internal microservice calls where speed matters |
| **GraphQL** | client requests exactly the fields it wants | flexible queries / avoid over-fetching (mobile) |

**Say:** *"Client-facing REST over HTTPS; internal services talk gRPC."* Enough for most Amazon rounds.

---

# Quick Reflex Index (trigger → move)
- Scale → **horizontal**; many servers → **LB**; servers → **stateless**; every box → **kill SPOF**.
- Read-heavy → **cache + replicas**; write-heavy/big → **shard** (even key); real systems → **both**.
- Static/global/big files → **CDN / S3**.
- Slow/bulk/fire-and-forget → **queue + workers**.
- Money/relations → **SQL + strong consistency**; huge scale + key access → **NoSQL + eventual**.
- Consistency choice → **per data type**, and remember it costs **latency** (wait for more nodes).
- Abuse/public API → **rate limiter (token bucket) in Redis**.
- Always: **you drive, justify every choice, start from the master skeleton.**
