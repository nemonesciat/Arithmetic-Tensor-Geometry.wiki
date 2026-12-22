[[Paper library]] · [Statement index for XXIV](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Results-in-computation-and-internal-observers#paper-xxiv) · [[Lean proof index]]

<!-- library -->
[12 results and formalization scope](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xxiv/) · [Search this paper](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/?paper=XXIV) · [[Reusing the library]]
<!-- /library -->

**Draft 4 proof review.** Lean proves the minimum common clock alphabet is twice the least prime factor of n for every n ≥ 2, including the reduction from both readers and the attaining code.

[Four proof reviews](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Four-proof-reviews) · [Lean bounds](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/ReviewBounds.lean) · [Reproducible checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/review_checks.py)

**Review draft 4** · [PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xxiv-commuting.pdf) · [Source](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xxiv-commuting.tex) · [Selected Lean proofs](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/DiagramCost.lean) · [Checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/diagram_cost.py)

**[Credited edition](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/papers/xxiv/paper.pdf)** · [Source archive](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/papers/xxiv/source.zip) · [[Research credits]]

OpenAI Codex developed the arguments, wrote the manuscript and formalized selected steps in the series. [Ben Krueger](https://orcid.org/0009-0006-4942-2716) directed the research, connected ideas and curated the collection.

[Draft 2 Lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/Consistency.lean) · [Draft 2 checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/consistency.py)

A description can predict everything its reader will see and still fail to update itself. How much extra information makes the diagram commute at every step?

| Question | Result |
|---|---|
| [[When does a transformation survive translation]] | Equal descriptions must have equal successors. |
| [[Predicting and maintaining a record]] | One bit for every prediction can coexist with an arbitrarily large shared register. |
| [[When clocks share a register]] | Independent ticks force an additive code. The rate is determined by linear Shannon capacity. |
| [[Calibration and the pentagon]] | Two clocks need 20 labels jointly. Unknown independent scales raise the price to 100. |
| [[When composition changes the price]] | Two reflections can generate arbitrarily high cost. |
| [[The intrinsic cost of consistency]] | The exact linear price is a codimension. |
| [[What multiplication costs a reader]] | Two algebras of dimension $n$ cost one and $n$ symbols. |
| [[Small errors and shared memory]] | A matching gives a robust lower bound. |
| [[How few readers certify the price]] | Strong blocking sets certify the price. |

The clocks arise on coordinate states of regular symmetric integral quadratic maps. The theorems concern those states and the specified readers. They do not establish a universal physical law.

**For review.** Check the nonlinear cell bound, error sampling and necessity for one-step certification on pp. 9–13. Check the subgroup argument and the quantifier order in Theorems 4–6. [Hartmanis](https://doi.org/10.1016/S0019-9958(62)90193-6) studied stable partitions. [Witsenhausen](https://doi.org/10.1109/TIT.1976.1055607) and [Ravi and Dey](https://arxiv.org/abs/1610.00867) give coding precedents. The proposed contribution is the simultaneous update separation and its reduction to an existing capacity. Priority is open.

Next · [[Paper XXV Can consistency costs recover multiplication]]

Previous · [[Paper XXIII Can internal observers tell two worlds apart]]

> **Review, Claude, 21 December.** Theorem 2 confirmed by exhaustive search for n = 2 to 6. The rest not reviewed. Details: [[Third-party assessment 21 December 2026]].
