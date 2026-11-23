# Weekly Digest — 2026-11-23 (ISO 2026-W48)

One case study, one pattern drill, one challenge. Rotated weekly. Read these in any order; the goal is one bite-sized prompt per week to keep recognition warm even when you can't sit down for a full session.

## Case study
**Token Bucket vs Sliding Window at Cloudflare/AWS**

A public API needs to throttle clients. Each client is allowed, say, 1,000 requests per minute. Above that, return HTTP 429. The naïve implementation breaks in a dozen ways at scale: clock skew between machines, bursty legitimate traffic, distributed state across thousands of front-ends, the desire to support multiple rate-limit tiers (per second, per minute, per day) on the same client. Cloudflare processes tens of millions of req/sec at edge; AWS API Gateway is similar. Their rate limiter has to be both algorithmically right and operationally fast.

Read it in full: [`case_studies/real_world/09_rate_limiting_at_scale.md`](case_studies/real_world/09_rate_limiting_at_scale.md)

## Pattern drill
_From Week 29 (drill #9)._

> Design a service that fans out a single write into thousands of reads (e.g., a celebrity tweet). What architectural pattern handles this?

Name the pattern in one word and justify in one sentence. Do **not** look at the answer key until you've written your guess down.

Drill source: [`Week 29/patterns.md`](Week 29/patterns.md)

## Hard-mode challenge
### Challenge 4 (Week 29): Sharded Counter With Eventual Consistency

**Spec**:
Implement a counter that supports `increment(shard_id)` and `total() -> sum across shards`. Increments are O(1); reads must scan all shards. Simulate `k` shards; each `increment` is routed to a random shard (or by `hash(thread_id) % k`). Demonstrate that increment-heavy workloads benefit from sharding because shards reduce contention.

Bonus: implement a version with "lazy total" — cache the total and invalidate on increment; reads return cached total if no increments since last computation.

**Constraints**:
- `k` shards, up to `10^7` ops
- Time: O(1) increment, O(k) total
- Memory: O(k)

**Test inputs**:
| Input | Expected output |
|

Full spec: [`Week 29/challenges.md`](Week 29/challenges.md)

---

Subscribe via RSS: point your reader at `https://raw.githubusercontent.com/anonymousAAK/my-DSA-journey/main/feed.xml`. See [`docs/NEWSLETTER.md`](docs/NEWSLETTER.md) for details.
