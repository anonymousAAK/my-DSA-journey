# Weekly Digest — 2026-11-30 (ISO 2026-W49)

One case study, one pattern drill, one challenge. Rotated weekly. Read these in any order; the goal is one bite-sized prompt per week to keep recognition warm even when you can't sit down for a full session.

## Case study
**Bloom Filters for Safe Browsing**

Google's Safe Browsing service maintains a list of millions of URLs known to host malware or phishing. Chrome checks every URL you navigate to against this list and warns you before loading dangerous pages. The catch: shipping the entire list to every Chrome client is unreasonable — it's gigabytes. Querying Google for every URL you visit would leak your entire browsing history. So the local check has to be **on-device**, *fast*, and **compact**.

Read it in full: [`case_studies/real_world/10_bloom_filters_at_chrome.md`](case_studies/real_world/10_bloom_filters_at_chrome.md)

## Pattern drill
_From Week 30 (drill #10)._

> Given a list of `n ≤ 10^5` API endpoints and a stream of `q ≤ 10^7` calls, design an allow-list check that returns "matches the longest registered prefix" per call in under a microsecond.

Name the pattern in one word and justify in one sentence. Do **not** look at the answer key until you've written your guess down.

Drill source: [`Week 30/patterns.md`](Week 30/patterns.md)

## Hard-mode challenge
### Challenge 5 (Week 30): Two Pointers — Trapping Rain Water in O(n) Time, O(1) Space

**Spec**:
Read `n` and `n` non-negative heights. Compute the total volume of water trapped between bars after rain. Required: O(n) time, **O(1) extra space** (no prefix-max arrays). Technique: two pointers `l`, `r` with running `leftMax`, `rightMax`; at each step move the side with the smaller bar and accumulate water.

**Constraints**:
- `1 <= n <= 10^6`, heights in `[0, 10^5]`
- Time: O(n)
- Memory: O(1)

**Test inputs**:
| Input | Expected output |
|

Full spec: [`Week 30/challenges.md`](Week 30/challenges.md)

---

Subscribe via RSS: point your reader at `https://raw.githubusercontent.com/anonymousAAK/my-DSA-journey/main/feed.xml`. See [`docs/NEWSLETTER.md`](docs/NEWSLETTER.md) for details.
