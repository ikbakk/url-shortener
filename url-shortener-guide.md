# URL Shortener — Learning Guide

> A self-study guide to master system design through building a Bit.ly-like service.
> Use the **"Ask an agent"** prompts at the bottom to get explanations on demand.

---

## 1. Learning Outcomes

By the end of this guide you should be able to:

- [ ] Explain the trade-offs between **301, 302, and 307** redirects
- [ ] Compare **hash, auto-increment, random, and Snowflake** ID generation
- [ ] Design a **cache-aside** read path with stampede protection
- [ ] Estimate **capacity** (QPS, storage, bandwidth) using back-of-envelope math
- [ ] Choose between **SQL vs NoSQL** for this workload, and justify it
- [ ] Draw the full architecture: client → LB → API → cache → DB → analytics
- [ ] Identify bottlenecks at **10×, 100×, 1000×** current scale
- [ ] Implement a working MVP in one of: Node, Go, Python

---

## 2. Concepts to Master (grouped)

### A. HTTP & Networking
- HTTP status codes: **301 vs 302 vs 307 vs 308**
- DNS resolution, TTL
- TLS termination at the load balancer
- Webhooks (for analytics delivery)

### B. Hashing & Encoding
- **Base62** encoding (the alphabet of short codes)
- **MD5 / SHA-256** and their collision characteristics
- **MurmurHash** (used in sharding)
- **URL-safe** encoding (what `base64url` is and why)

### C. Database Fundamentals
- **Primary key** strategies: auto-increment vs UUID vs Snowflake
- **Indexes**: B-tree, composite, covering index
- **Read replicas** and replication lag
- **Sharding** by `hash(short_code)`
- **CAP theorem** — AP vs CP trade-off
- **SQL vs NoSQL** — when Postgres beats MongoDB

### D. Caching
- **Cache-aside** pattern (the default for this app)
- **Write-through** vs **write-behind**
- **TTL** and **LRU/LFU** eviction
- **Cache stampede** prevention: locking, request coalescing, stale-while-revalidate
- **Cache hit ratio** math: given 95% hit at 4K rps → only 200 rps hit DB
- **Negative caching** (cache "not found" briefly to absorb scan attacks)

### E. ID Generation
- **Auto-increment** in Postgres (simple, hot shard)
- **Redis INCR** counter (fast, single point of failure)
- **Snowflake** (Twitter-style 64-bit, decentralized)
- **Ticket servers** (Flickr's approach)
- **UUID v7** (time-ordered, modern alternative)

### F. Load Balancing & Scaling
- **L4 vs L7** load balancing
- **Round-robin, least-connections, consistent hashing**
- **Horizontal vs vertical scaling**
- **Stateless vs stateful** services
- **Auto-scaling** triggers and cooldown

### G. Async & Analytics
- **Message queues**: Kafka, RabbitMQ, NATS
- **Producer–consumer** decoupling
- **Backpressure** and consumer lag
- **Batch writes** for analytics
- **Stream processing** basics (Flink, Spark)

### H. Observability & Reliability
- **Metrics**: RPS, p50/p95/p99 latency, error rate, cache hit ratio
- **Logging** structured (JSON) vs unstructured
- **Tracing** (OpenTelemetry) — when redirects span 3 services
- **Rate limiting**: token bucket, leaky bucket, sliding window
- **Circuit breakers**

### I. Security
- **Open redirects** (sanitize the long URL before storing)
- **SSRF** (don't blindly fetch on user's behalf)
- **Malware / phishing** URL scanning (Google Safe Browsing API)
- **Hot-linking** prevention
- **Rate limiting per IP** to stop enumeration attacks
- **HSTS** and proper TLS setup

---

## 3. Keyword Glossary (quick reference)

| Term | One-line meaning |
|---|---|
| **Cache-aside** | App reads cache, falls back to DB, repopulates cache |
| **Base62** | `[0-9A-Za-z]` — 62 symbols, perfect for short URLs |
| **Snowflake** | 64-bit ID: timestamp + machine + sequence |
| **CAP** | You can have at most 2 of {Consistency, Availability, Partition tolerance} |
| **Stampede** | Many clients ask for the same expired key at once |
| **Fan-out** | One event triggers many downstream actions |
| **p99** | 99th percentile latency — what slow users feel |
| **Hot key** | A key receiving disproportionate traffic |
| **TTL** | Time-to-live: when a cached entry expires |
| **Idempotency** | Same request twice → same result, no side effects |
| **Connection pooling** | Reuse DB connections instead of opening new ones |
| **Connection draining** | Let in-flight requests finish before killing a server |
| **Backpressure** | Signal upstream to slow down when downstream is full |
| **Negative caching** | Caching "not found" responses briefly |
| **Sharding** | Splitting one DB into N pieces by key range or hash |

---

## 4. Suggested Study Order

```
1. HTTP redirects         — read the spec, understand status codes
2. Base62 encoding        — implement it yourself
3. Cache-aside pattern
4. Postgres indexing
5. Redis basics
6. Load balancing
7. ID generation          — try all 3 strategies
8. Capacity estimation    — do the math by hand
9. Analytics pipeline
10. Security hardening
11. Build the MVP
12. Load test + optimize
```

---

## 5. Hands-on Milestones

- [ ] **M1.** Implement `base62_encode(n)` and `base62_decode(s)` in your language of choice
- [ ] **M2.** Build a single-file API: `POST /shorten`, `GET /:code` → redirect, store in memory
- [ ] **M3.** Swap memory for Postgres, add unique index on `short_code`
- [ ] **M4.** Add Redis cache-aside on the redirect path
- [ ] **M5.** Replace random/uuid with **counter → base62** short code generation
- [ ] **M6.** Add click analytics (async, write to a `clicks` table or Kafka)
- [ ] **M7.** Add rate limiting (per-IP) at the API
- [ ] **M8.** Add custom aliases and URL expiration
- [ ] **M9.** Containerize (Docker Compose: api + postgres + redis)
- [ ] **M10.** Load test with Locust or k6, find the bottleneck, fix it
- [ ] **M11.** Add observability: `/metrics` endpoint, structured logs
- [ ] **M12.** Write a 2-page design doc with diagrams

---

## 6. Self-Check Questions

After studying, you should be able to answer:

1. Why 302 instead of 301 for a URL shortener?
2. Why not use UUID as the short code?
3. What's the difference between cache-aside and write-through?
4. How do you prevent cache stampede on a viral link?
5. Why is auto-increment a write hotspot, and how do you fix it?
6. If the cache is down, what happens to your service?
7. How do you make short codes non-enumerable?
8. Where do you put the analytics write — before or after the redirect?
9. Why might you choose Postgres over Cassandra here?
10. How would you handle a single short code getting 100K req/sec (viral)?

---

## 7. "Ask an Agent" Prompt Templates

Copy-paste these to get deep explanations from a coding agent.

### About HTTP & redirects
> "Explain the difference between HTTP 301, 302, 307, and 308 redirects. For a URL shortener like Bit.ly, which should I use and why? Cover the implications for browser caching, analytics, and SEO."

### About Base62
> "Implement base62 encoding and decoding from scratch in Python. Explain why base62 is preferred over base64 for short URLs. Show me how to handle leading zeros."

### About ID generation
> "Compare these ID generation strategies for a URL shortener: (1) Postgres auto-increment, (2) Redis INCR, (3) Twitter Snowflake, (4) UUID v7. Show code for each and discuss throughput, fault tolerance, and predictability."

### About caching
> "Explain the cache-aside pattern. For a URL shortener that does 4000 reads/sec, design the Redis caching layer. How do I prevent cache stampede on a viral link? Show pseudocode for request coalescing."

### About capacity estimation
> "Walk me through back-of-envelope capacity estimation for a URL shortener serving 100M new URLs and 10B redirects per month. Compute QPS, storage, and bandwidth."

### About database choice
> "Should a URL shortener use Postgres or Cassandra (or DynamoDB)? Walk me through the trade-offs: schema, indexing, replication, cost, consistency guarantees. Conclude with a recommendation for 10M, 100M, and 1B URLs."

### About analytics
> "Design an analytics pipeline for click tracking on a URL shortener doing 10K req/sec. Compare sync DB writes vs Kafka + batch consumer. Show how to compute clicks-by-day in near real-time."

### About security
> "What are the top 5 security risks for a URL shortener and how do I mitigate each? Cover open redirects, SSRF, phishing abuse, enumeration attacks, and rate limiting."

### About load testing
> "Write a Locust script that simulates 10K req/sec against a URL shortener. The test should mix 1% writes (shorten) and 99% reads (redirect), and report p50/p95/p99 latency plus cache hit ratio. How do I find the bottleneck?"

### About the full design
> "Act as a senior system design interviewer. I'm designing a URL shortener. Ask me clarifying questions, then probe my design on: (1) ID generation, (2) cache strategy, (3) analytics, (4) scale-out, (5) failure modes. Give me a score and a list of gaps."

---

## 8. Recommended Resources

- **Book:** *System Design Interview Vol 1* by Alex Xu (Ch. 1 is URL shortener)
- **Blog:** highscalability.com — search "bit.ly", "tinyurl"
- **Paper:** *Snowflake* (Twitter engineering blog, 2010)
- **Paper:** *Dynamo: Amazon's Highly Available Key-value Store*
- **Video:** Hussein Nasser's "System Design" YouTube series
- **Practice:** Draw.io / Excalidraw for diagrams

---

## 9. When You're Done

Once M12 is complete, update `system-design-projects.md` to mark URL Shortener as ✅, then move to **Chat Application** (project #2).
