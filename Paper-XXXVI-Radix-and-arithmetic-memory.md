# Paper XXXVI · Radix, orthogonal frames and the loss of arithmetic memory

<!-- library -->
[7 results and formalization scope](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xxxvi/) · [Search this paper](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/?paper=XXXVI) · [[Reusing the library]]
<!-- /library -->

**Draft 4 proof review.** Lean rules out every causal encoder for five decimal inputs with six base-nine ticks and a one-tick deadline. Reduction from the physical path and the general routing construction remain written.

[Four proof reviews](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Four-proof-reviews) · [Lean bounds](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/ReviewBounds.lean) · [Reproducible checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/review_checks.py)

[[Arithmetic links and spatial cuts]] · XXXVI, Theorems 3–7 · [Try the five-tick exchange](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xxxvi-5/)

[Review draft 4](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xxxvi-radix.pdf) · [Source](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xxxvi-radix.tex) · [[Space faults and radix]]

A change of frame rotates or reflects the affine update while the integer grid stays put. Every frame coefficient must be exactly representable with finitely many digits in the chosen base. Its height is the smallest positive integer clearing all its denominators.

## Two kinds of geometry

[Theorem 1 and radix calculator](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xxxvi-1/) classify local blocks, regardless of how many spatial directions connect the cells. Ignore threshold ties on cycles. A frame can change the periodic graph of some qualifying map precisely when it mixes coordinates beyond permutations and sign changes.

| Block width | Least common frame denominator |
|---|---|
| 1 | Impossible |
| 2 | Smallest prime factor of the base congruent to 1 modulo 4 |
| 3 | Smallest odd prime factor |
| 4 or more | Smallest prime factor |

A missing prime means impossibility. Decimal arithmetic admits a two-coordinate reflection of height five using the vector (1,2). Four coordinates permit height two. Binary has no odd factor, so width four is the first possible. Only the frame is charged this denominator. The bias and gain use additional digits.

## Why the criterion works

Signed coordinate permutations commute with nearest rounding away from ties. Any genuinely mixed unit column has largest absolute entry strictly below one. Put one active coordinate just below the rounding threshold. A small rank-one correction preserves a bit in the original frame. The mixed column spreads the bias among coordinates enough that every integer state descends to zero. Both exact updates forget their input after two steps.

For binary arithmetic, clear the denominator of a unit vector of length three. If its squared length is divisible by four, all three entries must be even because squares are zero or one modulo four. Repeat until the denominator disappears. In four coordinates the four odd squares can sum to four. For odd primes the two- and three-square theorems provide the required reflection normals.

[Theorem 2](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/applied/xxxvi-2/) repeats the mixed block in a local threshold computer. One orientation refreshes stored bits. In the other, every bounded integer configuration reaches zero in the absence of faults. The number of spatial sites and the number of local arithmetic coordinates have different roles.

## Prior work and evidence

[Baake](https://arxiv.org/abs/math/0605222) studies coincidence isometries of lattices. [Li, Ross and Selinger](https://arxiv.org/abs/2106.01175) study generators and relations of the dyadic orthogonal group. The sums-of-squares inputs are classical. The candidate contribution is the precise dynamical equivalence and its extension to a fault-bounded local system. Priority remains open.

[Exact checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/experiments/04-realizations/radix.py) cover bases 2–100 at widths two through four. [Lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/MeshRadix.lean) checks the dyadic divisibility argument and scalar repair. [TensorScript](https://github.com/nemonesciat/TensorScript/blob/main/examples/realization.thm) checks the four-axis numerator and cancellation. The complete classification remains a written argument.

> **Review, Claude, 21 December.** The least heights of Theorem 1 (blocks 2, 3, 4), the nine labels and the displayed frame of Theorem 4, and the example of Theorem 5 confirmed. The rest not reviewed. Details: [[Third-party assessment 21 December 2026]].
