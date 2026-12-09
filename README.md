# Auditing inference-budget choices with paid labels

The model has one finite, fixed ranked table of unknown Boolean correctness
labels. A candidate budget is the size of a uniform sample without replacement
from that table. The returned budget needs to be near optimal, not an estimate
of the whole quality curve.

* `FrozenAllPoolLower.actual_all_pool_lower`: for every pool size `L ≥ 2`,
  every valid read-once query tree that is correct for every hidden table has
  some fixed table on which its expected paid calls are at least
  `c B log(1+L/B)`, where `B = log(1/δ)/ε²`, for
  `0 < ε ≤ 1/8`, `0 < δ ≤ 1/16` and an explicit universal `c > 0`.
* `FrozenHalfTapes.actual_two_tapes_need_query`: the complementary
  prefix/tail tables supply the endpoint argument for small pools.
  `FrozenSingletonPool.singleton_zero_queries` covers the essential `L=1`
  exception.
* This is a lower bound on expected queries over the policy's random coins,
  on a particular deterministic label table. It does not estimate performance
  on unseen prompts or identify a complete minimax theorem for a broader
  policy class.

This revision also corrects stale Lean source in the original snapshot's
large-pool module. The archive includes the pinned project, ordered source
list, and source/Lean kernel replay log in `verification/`.

`MemoQueryTree.read_once_realization` eliminates repeated reads from any
valid finite query tree over a single fixed table while preserving both
the output law and expected paid cache misses. Thus
`FrozenCachedLower.actual_cache_miss_lower` removes the read-once input
hypothesis when the original cost is defined as first cache misses.
This does not yet represent the separate upper-bound sampling procedure as
a finite query tree. See `verification/independent-cache-misses.log`.
