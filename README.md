# Auditing inference-budget choices with paid labels

This collection studies fixed, finite candidate pools with unknown binary
correctness labels. The results are about statistical guarantees in this
model, not empirical evaluations of a particular model or a complete theory
of inference-time compute.

* `FrozenGeometricLower.actual_geometric_lower` lower-bounds the expected
  number of paid label calls on a fixed-pool reference distribution. The
  theorem uses actual Boolean pool regret and a valid adaptive read-once
  query tree.
* `FrozenSharedLower`, `FrozenFrontierRate`, `FrozenRichRate`, and
  `FrozenLargePoolLower` record related lower bounds and restricted
  parameter regimes. See each statement for its assumptions.
* The historical source and kernel replay logs are in `verification/`.
  The source modules are listed in dependency order in `modules.txt`.
  The Mathlib revision and Lean toolchain are pinned.
