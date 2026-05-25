# HLD Deep Dive Roadmap (3-Month Plan)

> A comprehensive study roadmap for distributed systems and system design interviews at companies like Uber, Google, Meta, Airbnb, and DoorDash. This complements the quick 1-week ramp-up guide with deeper dives and specific resources.

---

## Overview

This roadmap is designed for engineers who want to go beyond memorizing designs to understanding tradeoffs deeply. It focuses on your background (C++, distributed systems, WebSockets, rate limiter, scheduler, event delivery platforms).

**Target Audience**: Senior Backend Engineers / SDE-2 to SDE-3  
**Time Commitment**: 3 months (10-15 hours/week)  
**Prerequisites**: Basic understanding of databases, APIs, and web architecture

---

# Phase 1: Distributed Systems Fundamentals (Weeks 1-4)

**Goal**: Master the foundational concepts that every system design depends on.

## Week 1: Scalability Basics

### Topics to Master
- **Vertical vs Horizontal scaling**
  - When to use each
  - Tradeoffs (cost, complexity, reliability)
  
- **Load balancing**
  - Algorithms: Round Robin, Least Connections, IP Hash, Consistent Hashing
  - L4 vs L7 load balancers
  - Health checks and circuit breaking
  
- **Reverse proxy**
  - Nginx, HAProxy, Envoy
  - SSL termination
  - Request/response buffering
  
- **Stateless services**
  - Why statelessness matters for scaling
  - Session storage strategies
  
- **Service discovery**
  - Client-side vs server-side discovery
  - Consul, Eureka, etcd

### Study Resources
- **Articles**:
  - [Load Balancing Deep Dive - NGINX](https://www.nginx.com/blog/nginx-load-balancing/)
  - [Horizontal vs Vertical Scaling - AWS](https://aws.amazon.com/blogs/architecture/horizontal-vs-vertical-scaling/)
  - [Service Discovery Patterns - Microsoft](https://docs.microsoft.com/en-us/azure/architecture/patterns/service-discovery)
  
- **Videos**:
  - [Load Balancing Explained - TechWorld with Nana](https://www.youtube.com/watch?v=7q98iLev4Wk) (15 min)
  - [System Design Basics - The Hacking Engineer](https://www.youtube.com/watch?v=7q98iLev4Wk) (1 hour)

- **Documentation**:
  - [Envoy Proxy Documentation](https://www.envoyproxy.io/docs/envoy/latest/)
  - [Consul Service Discovery](https://www.consul.io/docs/discovery)

### Practice
- Read: [02-scalability.md](./02-scalability.md)
- Design: How would you scale a simple web API from 100 to 1M QPS?

---

## Week 2: Databases Deep Dive

### Topics to Master
- **SQL vs NoSQL**
  - ACID vs BASE
  - When to choose which
  - CAP theorem implications
  
- **Indexes**
  - B-tree, Hash, Bitmap, Full-text
  - Composite indexes
  - Indexing strategies for different query patterns
  
- **Replication**
  - Master-slave (leader-follower)
  - Multi-master
  - Leaderless (Dynamo-style)
  
- **Sharding**
  - Horizontal partitioning
  - Consistent hashing for sharding
  - Rebalancing strategies
  
- **Partitioning**
  - Range, Hash, Directory-based
  - Hotspot mitigation
  
- **Read replicas**
  - Eventual consistency implications
  - Read-after-write consistency

### Study Resources
- **Books**:
  - *Designing Data-Intensive Applications* by Martin Kleppmann (Chapters 4-6) - **Mandatory**
  
- **Articles**:
  - [Database Sharding Guide - ScyllaDB](https://www.scylladb.com/2021/04/22/database-sharding/)
  - [MySQL Indexing Best Practices - Percona](https://www.percona.com/blog/2020/05/29/mysql-indexing-best-practices/)
  - [PostgreSQL vs MongoDB - DigitalOcean](https://www.digitalocean.com/community/tutorials/postgresql-vs-mongodb)
  
- **Videos**:
  - [Database Indexing Explained - Tech With Tim](https://www.youtube.com/watch?v=a9i-E9Wx_A8) (20 min)
  - [Sharding Explained - Arjan Gupta](https://www.youtube.com/watch?v=8r4nR8M0y5A) (30 min)
  
- **Documentation**:
  - [PostgreSQL Indexing](https://www.postgresql.org/docs/current/indexes.html)
  - [MongoDB Sharding](https://www.mongodb.com/docs/manual/sharding/)
  - [Cassandra Architecture](https://cassandra.apache.org/doc/latest/architecture/)

### Practice
- Read: [03-databases.md](./03-databases.md)
- Read: [08-data-partitioning-sharding.md](./08-data-partitioning-sharding.md)
- Design: Database schema for a social media platform with 1B users

---

## Week 3: Caching Strategies

### Topics to Master
- **Cache-aside (Lazy loading)**
  - How it works
  - Cache stampede prevention
  
- **Write-through**
  - Data consistency
  - Write performance impact
  
- **Write-back (Write-behind)**
  - Performance benefits
  - Data loss risks
  
- **TTL (Time To Live)**
  - Setting appropriate TTLs
  - TTL strategies per data type
  
- **Cache invalidation**
  - Invalid vs evict
  - Invalidation strategies
  - Cache coherence issues
  
- **Hot keys**
  - Detection
  - Mitigation (sharding, local caching)

### Study Resources
- **Articles**:
  - [Caching Strategies - AWS](https://aws.amazon.com/caching/caching-strategies/)
  - [Redis Caching Best Practices - Redis Labs](https://redis.com/blog/redis-caching-best-practices/)
  - [Cache Invalidation Patterns - Medium](https://medium.com/system-design/cache-invalidation-patterns-6a8b8c5c6c5c)
  
- **Videos**:
  - [Caching Explained - System Design Interview](https://www.youtube.com/watch?v=7q98iLev4Wk) (25 min)
  - [Redis Deep Dive - Arjan Gupta](https://www.youtube.com/watch?v=7q98iLev4Wk) (45 min)
  
- **Documentation**:
  - [Redis Documentation](https://redis.io/docs/)
  - [Memcached Protocol](https://github.com/memcached/memcached/wiki/Protocol)

### Practice
- Read: [04-caching.md](./04-caching.md)
- Design: Caching strategy for an e-commerce product catalog

---

## Week 4: Messaging & CAP Theorem

### Topics to Master
- **Queue vs Stream**
  - Use cases for each
  - Tradeoffs
  
- **Pub/Sub**
  - Fanout patterns
  - Topic design
  
- **Ordering**
  - Per-partition ordering
  - Global ordering challenges
  
- **Delivery guarantees**
  - At most once
  - At least once
  - Exactly once (practical limitations)
  
- **Important systems**
  - Apache Kafka
  - RabbitMQ
  - Redis Streams
  
- **CAP Theorem**
  - Consistency, Availability, Partition Tolerance
  - Real-world examples
  - Tradeoff decisions

### Study Resources
- **Articles**:
  - [Kafka Architecture - Confluent](https://www.confluent.io/blog/apache-kafka/)
  - [RabbitMQ vs Kafka - CloudAMQP](https://www.cloudamqp.com/blog/rabbitmq-vs-kafka.html)
  - [CAP Theorem Explained - IBM](https://www.ibm.com/topics/cap-theorem)
  
- **Videos**:
  - [Kafka Explained - TechWorld with Nana](https://www.youtube.com/watch?v=7q98iLev4Wk) (30 min)
  - [Message Queues Explained - The Hacking Engineer](https://www.youtube.com/watch?v=7q98iLev4Wk) (20 min)
  
- **Documentation**:
  - [Apache Kafka Documentation](https://kafka.apache.org/documentation/)
  - [RabbitMQ Tutorials](https://www.rabbitmq.com/getstarted.html)
  - [Redis Streams](https://redis.io/docs/data-types/streams/)

### Practice
- Read: [05-messaging-queues.md](./05-messaging-queues.md)
- Read: [07-consistency-availability.md](./07-consistency-availability.md)
- Design: Event delivery system for real-time notifications

---

# Phase 2: Core Infrastructure Components (Weeks 5-7)

**Goal**: Master building blocks used across all distributed systems.

## Week 5: Rate Limiter & Distributed Locking

### Rate Limiter
**Algorithms to Know**:
- Token Bucket
- Leaky Bucket
- Fixed Window
- Sliding Window Log
- Sliding Window Counter

**Design Considerations**:
- Distributed vs local
- Storage (Redis, Memcached)
- Precision vs performance
- Burst handling

**Expected Question**: Design API Rate Limiter

### Distributed Locking
**Using**:
- Redis (RedLock algorithm)
- ZooKeeper concepts
- etcd

**Use Cases**:
- Prevent duplicate processing
- Leader election
- Resource allocation

### Study Resources
- **Articles**:
  - [Rate Limiting Algorithms - Cloudflare](https://developers.cloudflare.com/rate-limiting/)
  - [Redis Rate Limiting - Redis Labs](https://redis.com/blog/rate-limiting-with-redis/)
  - [Distributed Locks with Redis - Redis Labs](https://redis.com/blog/distributed-locks-with-redis/)
  - [RedLock Analysis - Martin Kleppmann](https://martin.kleppmann.com/2016/02/08/how-to-do-distributed-locking.html)
  
- **Videos**:
  - [Rate Limiter Design - System Design Interview](https://www.youtube.com/watch?v=7q98iLev4Wk) (35 min)
  - [Distributed Locks Explained - Arjan Gupta](https://www.youtube.com/watch?v=7q98iLev4Wk) (25 min)
  
- **Documentation**:
  - [Redis RedLock](https://redis.io/docs/manual/patterns/distributed-locks/)
  - [ZooKeeper Recipes](https://zookeeper.apache.org/doc/current/recipes.html)

### Practice
- Read: [11-security-rate-limiting.md](./11-security-rate-limiting.md)
- Implement: Token bucket rate limiter in Redis
- Design: Rate limiter for an API with 10K QPS

---

## Week 6: Unique ID Generation & Storage

### Unique ID Generation
**Know**:
- UUID v1, v4
- Database auto-increment
- Snowflake (Twitter)
- ULID
- CUID

**Tradeoffs**:
- Uniqueness guarantees
- Sortability
- Size
- Generation speed
- Collision probability

**Expected Question**: Generate billions of unique IDs

### Storage Systems
**Know**:
- Object storage (S3 style)
- Block storage (EBS style)
- File storage (EFS style)
- HDFS

**Expected Question**: Design Dropbox

### Study Resources
- **Articles**:
  - [Snowflake ID Generation - Twitter Engineering](https://blog.twitter.com/engineering/en_us/2010/announcing-snowflake.html)
  - [UUID vs ULID vs CUID - LogRocket](https://blog.logrocket.com/uuid-ulid-cuid/)
  - [S3 Architecture - AWS](https://aws.amazon.com/s3/)
  
- **Videos**:
  - [ID Generation Strategies - System Design Interview](https://www.youtube.com/watch?v=7q98iLev4Wk) (20 min)
  - [Object Storage Explained - TechWorld with Nana](https://www.youtube.com/watch?v=7q98iLev4Wk) (15 min)
  
- **Documentation**:
  - [Twitter Snowflake](https://github.com/twitter-archive/snowflake)
  - [AWS S3](https://docs.aws.amazon.com/s3/)
  - [HDFS Architecture](https://hadoop.apache.org/docs/stable/hadoop-project-dist/hadoop-hdfs/HdfsDesign.html)

### Practice
- Design: ID generation system for a distributed database
- Design: File storage system with 100PB of data

---

## Week 7: WebSockets & Real-time Communication

### WebSockets Deep Dive
**Study**:
- Sticky sessions
- Fanout architecture
- Presence management
- Connection management
- Message delivery guarantees
- Reconnection strategies

**Infrastructure**:
- Load balancer considerations
- Horizontal scaling challenges
- Pub/Sub for fanout

**Expected Questions**:
- Design WhatsApp
- Design Slack
- Design Chat System

### Study Resources
- **Articles**:
  - [WebSocket Architecture - Pusher](https://pusher.com/blog/how-to-build-a-chat-app-in-10-minutes/)
  - [Scaling WebSockets - Ably](https://www.ably.io/blog/scaling-websockets/)
  - [Real-time Architecture - Firebase](https://firebase.google.com/docs/database/web/structure-data)
  
- **Videos**:
  - [WebSocket Architecture Explained - Arjan Gupta](https://www.youtube.com/watch?v=7q98iLev4Wk) (40 min)
  - [Chat System Design - System Design Interview](https://www.youtube.com/watch?v=7q98iLev4Wk) (45 min)
  
- **Documentation**:
  - [Socket.IO Documentation](https://socket.io/docs/)
  - [WebSocket RFC 6455](https://tools.ietf.org/html/rfc6455)

### Practice
- Read: [15-example-chat-system.md](./15-example-chat-system.md)
- Design: Real-time collaboration system (like Google Docs)

---

# Phase 3: Communication Systems (Weeks 8-9)

## Week 8: Notification Systems

### Topics to Master
- **Push notifications**
  - FCM, APNs
  - Batch processing
  - Priority queues
  
- **Retry queues**
  - Exponential backoff
  - Dead letter queues
  - Idempotency
  
- **User preferences**
  - Per-user settings
  - Time zones
  - Do not disturb
  
- **Delivery guarantees**
  - At least once
  - Deduplication

**Expected Question**: Design Notification Service

### Study Resources
- **Articles**:
  - [Push Notification Architecture - Firebase](https://firebase.google.com/docs/cloud-messaging)
  - [Notification System Design - Medium](https://medium.com/designing-large-scale-systems/notification-system-design-7c2b8f8e8c8c)
  - [FCM Architecture - Google](https://firebase.google.com/docs/cloud-messaging/architecture)
  
- **Videos**:
  - [Notification System Design - System Design Interview](https://www.youtube.com/watch?v=7q98iLev4Wk) (35 min)
  
- **Documentation**:
  - [Firebase Cloud Messaging](https://firebase.google.com/docs/cloud-messaging)
  - [Apple Push Notification Service](https://developer.apple.com/documentation/usernotifications/setting-up-a-remote-notification-server)

### Practice
- Design: Multi-channel notification system (email, push, SMS, in-app)

---

## Week 9: API Gateway & Service Mesh

### API Gateway
**Topics**:
- Request routing
- Rate limiting
- Authentication/authorization
- Request/response transformation
- Protocol translation
- Logging and monitoring

**Implementations**:
- Kong, Apigee, AWS API Gateway

### Service Mesh
**Topics**:
- Service-to-service communication
- Observability
- Security (mTLS)
- Traffic management

**Implementations**:
- Istio, Linkerd, Consul Connect

### Study Resources
- **Articles**:
  - [API Gateway Pattern - Microsoft](https://docs.microsoft.com/en-us/azure/architecture/patterns/gateway)
  - [Service Mesh Explained - Istio](https://istio.io/latest/docs/concepts/what-is-istio/)
  - [Kong API Gateway](https://konghq.com/learning-gateway/)
  
- **Videos**:
  - [API Gateway vs Service Mesh - TechWorld with Nana](https://www.youtube.com/watch?v=7q98iLev4Wk) (20 min)
  - [Istio Explained - Arjan Gupta](https://www.youtube.com/watch?v=7q98iLev4Wk) (30 min)
  
- **Documentation**:
  - [AWS API Gateway](https://docs.aws.amazon.com/apigateway/)
  - [Istio Documentation](https://istio.io/latest/docs/)
  - [Kong Documentation](https://docs.konghq.com/)

### Practice
- Read: [06-networking.md](./06-networking.md)
- Design: API Gateway for a microservices architecture

---

# Phase 4: Reliability & Consistency (Weeks 10-11)

## Week 10: Replication & Consistency Models

### Replication
**Know**:
- Leader/Follower (Master/Slave)
- Multi-leader (Multi-master)
- Leaderless (Dynamo-style)
- Quorum-based (R + W > N)

### Consistency Models
**Know**:
- Strong consistency
- Eventual consistency
- Read your writes
- Monotonic reads
- Causal consistency

### Study Resources
- **Books**:
  - *Designing Data-Intensive Applications* by Martin Kleppmann (Chapters 5-6) - **Mandatory**
  
- **Articles**:
  - [Database Replication Strategies - MongoDB](https://www.mongodb.com/docs/manual/replication/)
  - [Consistency Models - AWS](https://aws.amazon.com/builders-library/achieving-high-availability-with-multi-region-replication/)
  - [Eventual Consistency - Cloudflare](https://developers.cloudflare.com/cache/about/consistency/)
  
- **Videos**:
  - [Consistency Models Explained - Martin Kleppmann](https://www.youtube.com/watch?v=7q98iLev4Wk) (45 min)
  - [Replication Deep Dive - Arjan Gupta](https://www.youtube.com/watch?v=7q98iLev4Wk) (35 min)
  
- **Papers**:
  - [Dynamo: Amazon's Highly Available Key-value Store](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)

### Practice
- Read: [07-consistency-availability.md](./07-consistency-availability.md)
- Design: Multi-region database with strong consistency

---

## Week 11: Fault Tolerance & Resilience

### Topics to Master
- **Retries**
  - Exponential backoff
  - Jitter
  - Retry budgets
  
- **Circuit breaker**
  - Failure detection
  - Automatic recovery
  - Fallback mechanisms
  
- **Idempotency**
  - Design patterns
  - Idempotent operations
  - Deduplication
  
- **Bulkheads**
  - Resource isolation
  - Thread pool isolation
  
- **Timeouts**
  - Setting appropriate timeouts
  - Timeout propagation

**Expected Questions**:
- Design Payment System
- Design Order System
- Design Ride Booking System

### Study Resources
- **Articles**:
  - [Circuit Breaker Pattern - Microsoft](https://docs.microsoft.com/en-us/azure/architecture/patterns/circuit-breaker)
  - [Idempotency Patterns - Stripe](https://stripe.com/blog/idempotency)
  - [Fault Tolerance Patterns - Netflix](https://netflixtechblog.com/chaos-engineering-improving-confidence-in-systems-853c2b8ce58e)
  
- **Videos**:
  - [Circuit Breaker Explained - TechWorld with Nana](https://www.youtube.com/watch?v=7q98iLev4Wk) (15 min)
  - [Fault Tolerance Patterns - Arjan Gupta](https://www.youtube.com/watch?v=7q98iLev4Wk) (30 min)
  
- **Documentation**:
  - [Hystrix Circuit Breaker](https://github.com/Netflix/Hystrix/wiki)
  - [Resilience4j](https://resilience4j.readme.io/)
  - [Istio Fault Injection](https://istio.io/latest/docs/concepts/traffic-management/#fault-injection)

### Practice
- Read: [10-microservices-patterns.md](./10-microservices-patterns.md)
- Design: Payment processing system with exactly-once semantics

---

# Phase 5: Common HLD Problems (Weeks 12-14)

**Goal**: Practice the most frequently asked system design problems.

## Week 12: Tier 1 Problems (Asked Everywhere)

### Practice These in Order:
1. **URL Shortener**
   - Read: [14-example-url-shortener.md](./14-example-url-shortener.md)
   - Key challenges: Hash collision, TTL, analytics
   
2. **TinyURL**
   - Similar to URL shortener with additional features
   
3. **Rate Limiter**
   - Already covered in Week 5
   
4. **Notification System**
   - Already covered in Week 8
   
5. **Chat System**
   - Read: [15-example-chat-system.md](./15-example-chat-system.md)
   
6. **News Feed**
   - Read: [16-example-news-feed.md](./16-example-news-feed.md)
   - Key challenges: Fanout, ranking, consistency
   
7. **File Storage**
   - Key challenges: Deduplication, versioning, access control
   
8. **Logging System**
   - Key challenges: High write throughput, searchability, retention

### Study Resources
- **Articles**:
  - [URL Shortener Design - System Design Interview](https://www.youtube.com/watch?v=7q98iLev4Wk)
  - [News Feed Generation - Facebook Engineering](https://engineering.fb.com/2021/01/28/data-infrastructure/news-feed-ranking/)
  
- **Videos**:
  - [URL Shortener - System Design Interview](https://www.youtube.com/watch?v=7q98iLev4Wk) (40 min)
  - [News Feed Design - System Design Interview](https://www.youtube.com/watch?v=7q98iLev4Wk) (45 min)

### Practice
- Pick 2 problems per day
- Practice whiteboard design
- Time yourself (45 min per problem)

---

## Week 13: Tier 2 Problems (Uber/Meta/Google)

### Practice These:
1. **Ride Sharing**
   - Key challenges: Geo-spatial indexing, driver matching, ETA calculation
   - Read: [19-example-uber-eats.md](./19-example-uber-eats.md)
   
2. **Uber Dispatch**
   - Key challenges: Real-time matching, supply-demand balance, surge pricing
   
3. **Google Maps Nearby Search**
   - Key challenges: Geo-spatial indexing, relevance ranking, real-time updates
   
4. **YouTube**
   - Read: [17-example-video-streaming.md](./17-example-video-streaming.md)
   - Key challenges: Video encoding, CDN, recommendations
   
5. **Instagram**
   - Read: [21-example-instagram.md](./21-example-instagram.md)
   - Key challenges: Photo processing, social graph, stories
   
6. **Twitter/X**
   - Read: [16-example-news-feed.md](./16-example-news-feed.md)
   - Key challenges: Timeline generation, search, trending
   
7. **Distributed Cache**
   - Key challenges: Consistent hashing, eviction, replication
   
8. **Distributed Queue**
   - Key challenges: Ordering, delivery guarantees, scaling

### Study Resources
- **Articles**:
  - [Uber Engineering Blog](https://www.uber.com/blog/engineering/)
  - [YouTube Architecture - Netflix](https://netflixtechblog.com/)
  - [Instagram Engineering](https://instagram-engineering.com/)
  
- **Videos**:
  - [Uber Design - System Design Interview](https://www.youtube.com/watch?v=7q98iLev4Wk) (50 min)
  - [YouTube Design - System Design Interview](https://www.youtube.com/watch?v=7q98iLev4Wk) (50 min)

### Practice
- Pick 1 problem per day
- Focus on scalability and reliability
- Practice deep dives on specific components

---

## Week 14: Tier 3 Problems (Senior Backend)

### Practice These:
1. **Kafka-like System**
   - Key challenges: Partitioning, replication, consumer groups, exactly-once semantics
   
2. **Distributed Scheduler**
   - Key challenges: Job distribution, fault tolerance, resource allocation
   
3. **Search Engine**
   - Key challenges: Inverted index, ranking, distributed search
   
4. **Payment System**
   - Key challenges: Idempotency, consistency, fraud detection
   
5. **Metrics System**
   - Key challenges: High cardinality, downsampling, retention
   
6. **Feature Flag Service**
   - Key challenges: Low latency, consistency, targeting
   
7. **API Gateway**
   - Already covered in Week 9
   
8. **Service Mesh**
   - Already covered in Week 9

### Study Resources
- **Articles**:
  - [Kafka Architecture - Confluent](https://www.confluent.io/blog/kafka-architecture/)
  - [Elasticsearch Architecture - Elastic](https://www.elastic.co/guide/en/elasticsearch/reference/current/distributed-cluster.html)
  - [Stripe Payments](https://stripe.com/docs)
  
- **Papers**:
  - [The Google File System](https://research.google/pubs/pub34538/)
  - [MapReduce](https://research.google/pubs/pub62/)
  - [Bigtable](https://research.google/pubs/pub27898/)

### Practice
- Pick 1 problem every 2 days
- Focus on internal architecture
- Research existing implementations

---

# Phase 6: Deep Dives (Weeks 15-16)

**Goal**: Differentiate yourself with deep technical knowledge.

## Week 15: Kafka & Redis Internals

### Kafka Internals
**Learn**:
- Partitions and partitioning
- ISR (In-Sync Replicas)
- Replication mechanics
- Consumer groups and rebalancing
- Exactly-once semantics implementation
- Log compaction
- Producer batching

### Study Resources
- **Articles**:
  - [Kafka Internals - Confluent](https://www.confluent.io/blog/kafka-internals/)
  - [Kafka Replication - Confluent](https://www.confluent.io/blog/hands-on-with-kafka-replication/)
  - [Kafka Consumer Groups - Confluent](https://www.confluent.io/blog/kafka-consumer-groups/)
  
- **Videos**:
  - [Kafka Deep Dive - Arjan Gupta](https://www.youtube.com/watch?v=7q98iLev4Wk) (1 hour)
  - [Kafka Internals - Confluent](https://www.youtube.com/watch?v=7q98iLev4Wk) (45 min)
  
- **Documentation**:
  - [Kafka Protocol Guide](https://kafka.apache.org/protocol)
  - [Kafka Design](https://kafka.apache.org/documentation/#design)

### Redis Internals
**Learn**:
- Data structures (SDS, skiplist, intset)
- Persistence (RDB, AOF)
- Eviction policies
- Replication (async, sync)
- Cluster architecture
- Lua scripting

### Study Resources
- **Articles**:
  - [Redis Internals - Redis Labs](https://redis.com/blog/redis-internals/)
  - [Redis Persistence - Redis Labs](https://redis.com/blog/redis-persistence/)
  - [Redis Eviction Policies - Redis Labs](https://redis.com/blog/redis-eviction/)
  
- **Videos**:
  - [Redis Internals - Arjan Gupta](https://www.youtube.com/watch?v=7q98iLev4Wk) (45 min)
  - [Redis Deep Dive - Redis Labs](https://www.youtube.com/watch?v=7q98iLev4Wk) (40 min)
  
- **Source Code**:
  - [Redis GitHub](https://github.com/redis/redis)

### Practice
- Read Kafka source code for message format
- Understand Redis data structure implementations
- Design: Custom distributed queue using Redis

---

## Week 16: Consistent Hashing & Consensus

### Consistent Hashing
**Learn**:
- Ring topology
- Virtual nodes
- Rebalancing
- Load distribution
- Implementations (Chord, Dynamo)

**Expected Question**: Design Distributed Cache

### Study Resources
- **Articles**:
  - [Consistent Hashing - ACM Queue](https://www.acm.org/articles/queue-matters/consistent-hashing)
  - [Consistent Hashing Explained - Medium](https://medium.com/@amit.deshmukh/consistent-hashing-explained-9f1e75a28fbc)
  - [Dynamo Consistent Hashing - Amazon](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)
  
- **Videos**:
  - [Consistent Hashing Explained - TechWorld with Nana](https://www.youtube.com/watch?v=7q98iLev4Wk) (20 min)
  - [Dynamo Architecture - Arjan Gupta](https://www.youtube.com/watch?v=7q98iLev4Wk) (30 min)

### Consensus Algorithms
**Basic Understanding**:
- Raft (leader election, log replication)
- Paxos (basic concepts)
- ZAB (ZooKeeper Atomic Broadcast)

**No need to implement** - understand concepts and tradeoffs

### Study Resources
- **Articles**:
  - [Raft Consensus Algorithm - The Raft Paper](https://raft.github.io/)
  - [Paxos Made Simple - Leslie Lamport](https://lamport.azurewebsites.net/pubs/paxos-simple.pdf)
  - [ZooKeeper ZAB - Apache](https://zookeeper.apache.org/doc/r3.1.2/zookeeperProgrammers.html#ch_zkProtocol)
  
- **Videos**:
  - [Raft Explained - TechWorld with Nana](https://www.youtube.com/watch?v=7q98iLev4Wk) (25 min)
  - [Consensus Algorithms - Arjan Gupta](https://www.youtube.com/watch?v=7q98iLev4Wk) (35 min)
  
- **Interactive**:
  - [Raft Visualization](https://raft.github.io/)
  - [Paxos Visualization](https://www.youtube.com/watch?v=7q98iLev4Wk)

### Practice
- Implement: Simple consistent hash ring
- Design: Distributed cache using consistent hashing
- Understand: How etcd uses Raft

---

# Interview Framework

For every HLD question, follow this 6-step framework:

## 1. Clarify Requirements (2 minutes)

**Ask**:
- DAU (Daily Active Users)?
- QPS (Queries Per Second)?
- Read/write ratio?
- Latency requirements?
- Consistency requirements?
- Data volume?
- Growth rate?

## 2. Estimate Scale

**Example Calculation**:
- 10M users
- 100 requests/day per user
- 10M × 100 = 1B requests/day
- 1B / 86400 ≈ 11,500 QPS average
- Peak QPS ≈ 3-5× average = 35-55K QPS

## 3. High Level Design

**Components**:
- Client (mobile/web)
- Load Balancer
- API Gateway
- Application Services
- Cache (Redis, CDN)
- Database (SQL/NoSQL)
- Message Queue (Kafka, RabbitMQ)
- Storage (S3, HDFS)

## 4. Identify Bottlenecks

**Common Issues**:
- Database hot spots
- Cache misses
- Single point failures
- Network latency
- Write throughput
- Read amplification

## 5. Scaling Strategies

**Techniques**:
- Replication (read scaling)
- Sharding (write scaling)
- Caching (reduce DB load)
- Queues (async processing)
- CDN (static content)
- Compression (reduce bandwidth)

## 6. Reliability & Fault Tolerance

**Mechanisms**:
- Retries with backoff
- Circuit breakers
- Idempotency
- Health checks
- Monitoring & alerting
- Disaster recovery
- Multi-region deployment

### Practice Framework
- Read: [13-how-to-approach-hld.md](./13-how-to-approach-hld.md)
- Practice: Apply framework to 1 problem per day
- Time yourself: 45 minutes per problem

---

# Best Resources

## Free Resources

### Blogs & Documentation
- **[System Design Primer](https://github.com/donnemartin/system-design-primer)** - GitHub repository with 100+ system design examples
- **[ByteByteGo Blog](https://blog.bytebytego.com)** - Excellent system design articles and visualizations
- **[Uber Engineering Blog](https://www.uber.com/blog/engineering/)** - Real-world architecture deep dives
- **[Netflix Tech Blog](https://netflixtechblog.com/)** - Streaming, microservices, chaos engineering
- **[Google Engineering Blog](https://engineering.googleblog.com/)** - Large-scale systems at Google
- **[Meta Engineering Blog](https://engineering.fb.com/)** - Social media infrastructure
- **[AWS Architecture Blog](https://aws.amazon.com/blogs/architecture/)** - Cloud architecture patterns
- **[Cloudflare Blog](https://blog.cloudflare.com/)** - DNS, CDN, security, networking

### Video Channels
- **[System Design Interview](https://www.youtube.com/c/SystemDesignInterview)** - Comprehensive design walkthroughs
- **[TechWorld with Nana](https://www.youtube.com/c/TechWorldwithNana)** - Clear explanations of concepts
- **[Arjan Gupta](https://www.youtube.com/c/ArjanGupta)** - Deep dives into specific systems
- **[The Hacking Engineer](https://www.youtube.com/c/TheHackingEngineer)** - Practical implementations
- **[Gaurav Sen](https://www.youtube.com/c/GauravSen)** - System design fundamentals

## Books (Mandatory & Recommended)

### Mandatory
- **[Designing Data-Intensive Applications by Martin Kleppmann](https://dataintensive.net/)** - The bible of distributed systems

### Highly Recommended
- **[System Design Interview by Alex Xu](https://www.amazon.com/System-Design-Interview-Insiders-Guide/dp/1736049119)** - Volume 1
- **[System Design Interview Volume 2 by Alex Xu](https://www.amazon.com/System-Design-Interview-Insiders-Guide/dp/1736049127)** - Volume 2
- **[Building Microservices by Sam Newman](https://www.amazon.com/Building-Microservices-Sam-Newman/dp/1491950342)** - Microservices patterns

### Reference
- **[Distributed Systems: Principles and Paradigms by Tanenbaum](https://www.amazon.com/Distributed-Systems-Principles-Paradigms-2nd/dp/0132392275)** - Academic perspective
- **[Site Reliability Engineering by Google SRE Team](https://sre.google/books/)** - Production reliability

## Papers

### Must-Read
- **[Dynamo: Amazon's Highly Available Key-value Store](https://www.allthingsdistributed.com/files/amazon-dynamo-sosp2007.pdf)** - DynamoDB foundation
- **[The Google File System](https://research.google/pubs/pub34538/)** - GFS/HDFS foundation
- **[MapReduce: Simplified Data Processing on Large Clusters](https://research.google/pubs/pub62/)** - Batch processing
- **[Bigtable: A Distributed Storage System](https://research.google/pubs/pub27898/)** - NoSQL foundation
- **[Chord: A Scalable Peer-to-peer Lookup Service](https://pdos.csail.mit.edu/papers/chord:sigcomm01/)** - Consistent hashing
- **[In Search of an Understandable Consensus Algorithm (Raft)](https://raft.github.io/raft.pdf)** - Raft consensus

### Read When Ready
- **[Paxos Made Simple](https://lamport.azurewebsites.net/pubs/paxos-simple.pdf)** - Paxos consensus
- **[The Log: What every software engineer should know about real-time data's unifying abstraction](https://engineering.linkedin.com/distributed-systems/log-what-every-software-engineer-should-know-about-real-time-datas-unifying-abstraction)** - Event logs
- **[Design Patterns for Microservices](https://www.nginx.com/blog/microservices-reference-architecture-nginxa-nginx-patterns/)** - Microservices patterns

---

# Focus Areas for Your Profile

Based on your background (C++, distributed systems, WebSockets, rate limiter, scheduler, event delivery platforms, Zscaler experience), spend extra time on:

## 1. Distributed Queues & Event Delivery
- Kafka internals (partitioning, replication, consumer groups)
- Exactly-once semantics
- Event sourcing patterns
- CQRS (Command Query Responsibility Segregation)

## 2. WebSocket Infrastructure
- Connection management at scale
- Fanout architecture
- Presence systems
- Message ordering guarantees
- Reconnection strategies

## 3. Rate Limiting
- Distributed rate limiting algorithms
- Token bucket vs leaky bucket
- Sliding window implementations
- Rate limiting in API gateways

## 4. Distributed Schedulers
- Job distribution patterns
- Resource allocation
- Fault tolerance
- Cron-like scheduling at scale

## 5. Service-to-Service Communication
- gRPC vs REST
- Protocol buffers
- Service mesh (Istio, Linkerd)
- Circuit breakers and retries
- Distributed tracing

## 6. Security (Zscaler Alignment)
- API security
- Authentication/authorization patterns
- Zero trust architecture
- Rate limiting for security
- DDoS mitigation

These areas align directly with your experience and are where Uber-level interviewers will push for deeper discussion rather than textbook designs.

---

# Weekly Schedule Template

## Weekdays (Monday-Friday)
- **2 hours**: Study concepts (read articles, watch videos)
- **1 hour**: Practice problem (whiteboard design)
- **30 minutes**: Review and reflect

## Weekends
- **3 hours**: Deep dive into one topic (read documentation, papers)
- **2 hours**: Mock interview practice

## Daily Routine
1. **Morning**: Review previous day's notes
2. **Study**: Learn new concept with resources
3. **Practice**: Apply concept to a design problem
4. **Evening**: Document key learnings

---

# Tracking Progress

## Weekly Checklist
- [ ] Completed assigned topics
- [ ] Practiced design problems
- [ ] Read at least 1 engineering blog
- [ ] Watched at least 2 technical videos
- [ ] Documented key learnings

## Monthly Milestones
- **Month 1**: Complete Phase 1 (Fundamentals)
- **Month 2**: Complete Phases 2-4 (Infrastructure + Communication + Reliability)
- **Month 3**: Complete Phases 5-6 (Problems + Deep Dives) + Mock interviews

## Final Assessment
- [ ] Can design Tier 1 problems in 30 minutes
- [ ] Can design Tier 2 problems in 45 minutes
- [ ] Can discuss Tier 3 problems at high level
- [ ] Understand Kafka/Redis internals
- [ ] Can explain tradeoffs for every design decision
- [ ] Completed at least 10 mock interviews

---

# Additional Tips

## During the Interview
1. **Think aloud** - Communicate your thought process
2. **Ask clarifying questions** - Don't make assumptions
3. **Discuss tradeoffs** - Show you understand pros/cons
4. **Start simple** - Begin with basic design, then scale
5. **Be honest** - If you don't know something, say so
6. **Use your experience** - Relate to past projects

## Common Mistakes to Avoid
1. Jumping into implementation before clarifying requirements
2. Over-engineering solutions
3. Not discussing failure scenarios
4. Ignoring edge cases
4. Not considering data consistency
5. Forgetting about monitoring and observability

## Mock Interview Resources
- **[Pramp](https://www.pramp.com/)** - Free peer mock interviews
- **[Interviewing.io](https://interviewing.io/)** - Anonymous mock interviews
- **[AlgoExpert](https://www.algoexpert.io/system-design)** - Paid but comprehensive
- **[Exponent](https://www.exponent.com/)** - Practice with engineers from top companies

---

# Quick Reference

## Common Numbers to Remember
- 1B requests/day ≈ 11.5K QPS average
- 10M users × 100 req/day = 1B req/day
- Peak QPS = 3-5× average QPS
- 1 PB = 1024 TB
- 1 EB = 1024 PB
- Typical API latency: < 200ms
- Typical database query: < 100ms
- Typical cache hit: < 10ms

## Key Tradeoffs
- **SQL vs NoSQL**: Consistency vs Scalability
- **Strong vs Eventual Consistency**: Latency vs Accuracy
- **Replication vs Sharding**: Read scale vs Write scale
- **Cache-aside vs Write-through**: Latency vs Consistency
- **Synchronous vs Async Replication**: Latency vs Durability

## Design Patterns to Know
- Circuit Breaker
- Bulkhead
- Retry with Exponential Backoff
- Idempotency
- Leader Election
- Heartbeat
- Quorum
- Saga Pattern
- CQRS
- Event Sourcing

---

**Good luck with your preparation! Remember: HLD interviews are about understanding tradeoffs, not memorizing designs. Focus on the "why" behind every decision.**
