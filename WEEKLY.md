# Weekly Digest — 2026-12-07 (ISO 2026-W50)

One case study, one pattern drill, one challenge. Rotated weekly. Read these in any order; the goal is one bite-sized prompt per week to keep recognition warm even when you can't sit down for a full session.

## Case study
**B-trees vs LSM Trees vs Hash Indexes**

A relational database needs to find rows fast. The table might have a billion rows; finding by primary key needs to be sub-millisecond. The database also needs to insert, update, and delete rows, *and* support range queries (`WHERE created_at BETWEEN ? AND ?`). All this while the data lives on disk — far slower than RAM — and while concurrent transactions are mutating things.

Read it in full: [`case_studies/real_world/11_database_indexes_btree.md`](case_studies/real_world/11_database_indexes_btree.md)

## Pattern drill
_From Week 1 (drill #1)._

> A vending machine accepts a single integer denoting cents. Print the value in dollars and cents formatted as `$D.CC`. Input fits in a 32-bit int; one query.

Name the pattern in one word and justify in one sentence. Do **not** look at the answer key until you've written your guess down.

Drill source: [`Week 1/patterns.md`](Week 1/patterns.md)

## Hard-mode challenge
### Challenge 1 (Week 1): Safe Integer Average

**Spec**:
Read two integers from standard input (each can be any value in the 32-bit signed range) and print their integer average truncated toward zero. Your program must not overflow, even when both inputs are near `Integer.MAX_VALUE` or `Integer.MIN_VALUE`. Do not promote the inputs to a wider type as your only defense — explain in your journal why a naive `(a+b)/2` is wrong and demonstrate a safe formula.

**Constraints**:
- Input size: two integers, each in `[-2^31, 2^31 - 1]`
- Time: O(1)
- Memory: O(1)

**Test inputs**:
| Input | Expected output |
|

Full spec: [`Week 1/challenges.md`](Week 1/challenges.md)

---

Subscribe via RSS: point your reader at `https://raw.githubusercontent.com/anonymousAAK/my-DSA-journey/main/feed.xml`. See [`docs/NEWSLETTER.md`](docs/NEWSLETTER.md) for details.
