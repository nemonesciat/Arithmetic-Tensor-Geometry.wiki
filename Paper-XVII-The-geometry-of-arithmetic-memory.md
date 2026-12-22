# Paper XVII The geometry of arithmetic memory

<!-- library -->
[7 results and formalization scope](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xvii/) · [Search this paper](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/?paper=XVII) · [[Reusing the library]]
<!-- /library -->

[[Paper library]] · [Statement index for XVII](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Results-in-feedback-and-memory#paper-xvii) · [[Lean proof index]]

**[Credited edition](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/papers/xvii/paper.pdf)** · [Source archive](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/papers/xvii/source.zip) · [[Research credits]]

OpenAI Codex developed the arguments, wrote the manuscript and formalized selected steps in the series. [Ben Krueger](https://orcid.org/0009-0006-4942-2716) directed the research, connected ideas and curated the collection.

*The Geometry of Arithmetic Memory and the Emergence of Invariants · Review draft 2 · 20 December 2026 UTC*

[Paper](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xvii-emergence.pdf) · [Source](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xvii-emergence.tex) · [Lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/Emergence.lean) · [Checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/emergence.py)

**Thesis.** Which arithmetic invariants emerge depends on what information survives, which distinctions can be observed and how the answers change subsequent interactions.

**Draft 2.** [[Six rational directions]] settles rationality for the integer seeds of one regular tensor. [[The cost of irrational arithmetic growth]] gives a prime support obstruction, a forecast bound and the exact exchange between dyadic precision and answers. The algebraic type of the irrational seed (1,2) remains unresolved.

## The five investigations

| Question | Result in this draft | What remains |
|---|---|---|
| Memory geometry | Predictively equivalent states have the same future answers. The clock in [[A tensor that reads its own clock]] completes to the $p$-adic integers. | Which completed histories have integral realizations? |
| Arithmetic type | In a two-map model the least comparison degree for an irrational target equals its degree over the comparison field. | Can one regular tensor generate an algebraic irrational rate from an integer point? |
| Composition | Concatenating binary words gives an affine law on valuation coordinates. Grouping bounded blocks preserves the comparison bound. | Characterize pairs for which changing the schedule changes the available numbers. |
| Memory dimension | Algebraic irrational binary addresses have superlinear block complexity by Adamczewski and Bugeaud. | Relate finite-horizon diversity to precision and observation cost. |
| Reflexive dynamics | An observed valuation chooses the operation that writes the next valuation. A factorial computation admits $e$ after a scale shift. | Which comparisons can the tensor implement internally? |

## A geometry of decision boundaries

For the comparison model, draw the two valuations as a point $(a,b)$ with $0\le a<b$. Each iteration doubles the vertical coordinate and writes one bit into the horizontal coordinate. The limiting slope is the invariant.

For any finite list of polynomial comparisons, a direction away from all leading zero sets eventually gives fixed signs. Finite control then repeats. An irrational slope therefore has to land on a comparison boundary. [[Algebraic irrationals from arithmetic feedback]] gives the converse, the exact model and an example with integer tests.

## What survives without a selector?

For a single homogeneous map assume all orbit coordinates remain nonzero and the coordinate valuations divided by the degree to the power of time converge to a finite vector. If one monomial per output strictly minimizes the scalar product of its exponent vector with this limit, the winning terms eventually stabilize. The valuation update becomes affine with integer coefficients. Its normalized generating function is rational, so convergence forces a rational limit vector.

An irrational component requires a tie at the limiting scale. A tie need not produce an irrational number. The observation suggests examining what happens near ties in [[Paper XVI Arithmetic memory]] and [[An irrational divisibility limit]] while keeping orbit growth separate from coefficient growth.

## Reading and proof status

Start with [[Generation evolution and observation]], then compare [[Arithmetic memory in a Cantor set]] with the two memory measures in Section 5. Full Hausdorff dimension, frequency and number of distinguishable futures answer different questions.

Twelve Lean lemmas check elementary steps. The main necessity, realization and single-map proofs are on paper. The [regular map script](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/regular_memory.py) checks the rational exceptions, forecasts through horizon twelve and a sample of 8,192 pulses. The original integer checks verify four sets of 256 prefixes and the first twelve actual orbit gcds per example. Independent review and priority assessment remain pending.
