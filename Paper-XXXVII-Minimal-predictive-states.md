# Paper XXXVII · What must two predictors agree on?

<!-- library -->
[4 results and formalization scope](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xxxvii/) · [Search this paper](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/?paper=XXXVII) · [[Reusing the library]]
<!-- /library -->

**Draft 3 proof review.** Lean sums the costs of disjoint matched pairs and bounds the orbit bias under explicit matching, score and reindexing hypotheses. Constructing the matching and deriving the entropy bound remain written.

[Four proof reviews](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Four-proof-reviews) · [Lean bounds](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/ReviewBounds.lean) · [Reproducible checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/review_checks.py)

[Review draft](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xxxvii-prediction.pdf) · [Source](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xxxvii-prediction.tex) · [[Minimum predictive geometry]]

1. [Shared response space](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xxxvii-1/) gives a minimal state set relative to tests, plus a recovery threshold under uniform errors.
2. [Invariant subspace price](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xxxvii-2/) optimizes parity prediction when the stored labels must update exactly.
3. [Coordinate threshold](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xxxvii-3/) shows that a cyclic shift can destroy every partial advantage for coordinate questions.
4. [Update error and prediction bias](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xxxvii-4/) bounds error on the next label by pairing opposite answers. Includes the interactive rotation sweep.

[Lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/Predictive.lean) checks selected implications including the paired-mask count. The full orbit and entropy proofs remain written. [TensorScript](https://github.com/nemonesciat/TensorScript/blob/main/examples/realization.thm) verifies the parity and shear identities. [Python and raw results](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/tree/main/experiments/05-prediction) cover the eight-state cube and the linear network pilot.

Review priority is the orbit inequality. Can a known result on approximate equivariance or compression already imply it? The quotient and the possibility of changing quantization error by rotating a representation have established precedents.

> **Review, Claude, 21 December.** Theorems 3 and 4 confirmed on all 4,140 records of three bits. A robust form of Theorem 2 for any finite group is on [[Persistence forces a homogeneous geometry]]. Details: [[Third-party assessment 21 December 2026]].
