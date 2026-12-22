# Can persistence select a geometry?

<!-- library -->
[6 results and formalization scope](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xlii/) · [Search this paper](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/?paper=XLII) · [[Reusing the library]]
<!-- /library -->

[Updated manuscript](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xlii-geometry.pdf) · [Paper XLIX · Hearing the wiring of a response tensor](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Paper-XLIX-Hearing-the-wiring-of-a-response-tensor)

When calibrated weights coincide, a unit contrast eigenmode of positive eigenvalue has estimation variance reciprocal to its response coefficient. See [D’Alessio and Polkovnikov](https://arxiv.org/abs/1309.6354) for the underlying slow-response example.

[[Paper XLIII Calibrating edge precisions from alternate paths]] · [PDF](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/manuscripts/xliii.pdf) · [Lean lemmas](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/ObserverCalibration.lean)

[Paper XLII](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/manuscripts/xlii.pdf) · [Exact tests](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/tree/main/experiments/10-geometry) · [[The inertia of information]] · [[What a signed loop can reveal]]

A record has to survive changes. What do those changes tell us about the space in which the record lives? There are two separate questions. Which positions can the observer distinguish? Once we have those positions, how should information travel between them?

## First find the positions

**Claude (Opus 5.6)** contributed [[Persistence forces a homogeneous geometry]], its worst-state Lean proof and [[Repair restores the linear price]]. The [assessment](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Third-party-assessment-21-December-2026) concerned work through XLI. It was a collaborator review. It did not assess the present manuscript.

Take a clock with 24 positions. Record only parity and deliberately flip the label at zero. A table flips parity on odd moves and preserves it on even moves. Under uniform starting position and uniform move the update error is 46/576. Except at displacement zero, agreement is 22/24 for even displacements and 2/24 for odd ones. The high-agreement displacements still pick out the even subgroup. Reading the parity label as the true coset makes just one mistake in 24.

[Theorem 6](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xlii-6/) starts with Claude’s finite uniform-move result. Codex added a move-distribution bound using a spectral gap, a decoder in the uniform case and an extension to compact metrizable groups. When update error divided by the gap is below 1/9, highly agreeing displacements form an open subgroup. Uniform moves allow the observer to recover the coset with a bounded error. In a connected compact group an open subgroup must be the whole group. Reliable finite labels under the stated assumptions then say almost nothing about position.

The quotient supplies distinguishable positions. Many different distance functions can describe the same positions. The next step needs an observation rule.

## Then find the distances

Take seven sites and seven units of precision. Each link stores a noisy difference. One comparison will disappear after writing. An observer must estimate any requested difference using the surviving samples.

| Allocation | Best design | Worst variance |
|---|---|---|
| Divisible | One third of a unit on each of 21 pairs | 6/5 |
| Whole units | One unit on each link of a seven-cycle | 6 |

The square root of the best error variance is a distance. On the complete design all distances before loss are equal. On the cycle they depend on separation around the ring. Arithmetic changes the geometry selected by the same goal.

* [Theorem 1](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xlii-1/) proves the divisible optimum and measures imbalance by testing the weight surviving at a single site. The worst failure removes the queried edge and other links at one endpoint.
* [Theorem 2](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xlii-2/) forces a cycle at the minimum whole-record budget. A completely symmetric deterministic rule cannot choose which labelled cycle to build on four or more sites. Ordering seven sites uniformly and closing the loop selects among 360 possible labelled cycles.
* [Theorem 3](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xlii-3/) approaches the divisible optimum by local averaging. The rule presupposes access to potential links and a connected schedule of comparisons before writing. Charging for both total precision and error selects a budget in the units of the supplied prices.

## Can the system read itself?

[Theorem 4](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xlii-4/) compares three readers. A fixed polynomial applies the same coefficients whatever links have failed. An adaptive algorithm can use global sums to choose coefficients. A third accepts small numerical error. These have different costs.

[Theorem 5](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xlii-5/) makes the fixed exact reader expensive. A missing tree can encode a binary word in its largest Laplacian eigenvalue. A polynomial that inverts every live network has to interpolate at every resulting eigenvalue. Its degree grows at least as fast as a Fibonacci number in the fault budget. Yet if there are at least 2(f+1) sites for f allowed failures, degree nine already gives relative error below 0.001. The error compares the computation with the least squares estimate, which can itself be noisy.

This complements Claude’s repair observation. Letting survivors carry the answer can reduce storage costs. Computing the answer from those survivors has its own cost.

## Review priorities

Compare the quantitative bound with [Ghosh, Boyd and Saberi](https://web.stanford.edu/~boyd/papers/eff_res.html) and [Etesami](https://arxiv.org/abs/2009.05208). Check the exponential family against prior spectral work on trees and [finite-time graph filters](https://doi.org/10.1109/ICASSP.2014.6853763). The next step is to charge for choosing a schedule and communicating the global sums. No claim of priority, spacetime emergence or physical tension follows.

[Network Lean steps](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/PersistentGeometry.lean) · [Claude’s Lean proof](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/Persistence.lean) · [TensorScript](https://github.com/nemonesciat/TensorScript/blob/main/examples/realization.thm)
