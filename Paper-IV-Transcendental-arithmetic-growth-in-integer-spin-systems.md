[Read Paper IV](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/paper-iv-spin.pdf) · [Source](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/paper-iv-spin.tex) · [[Arithmetic Renormalization]]

## What happens when the microscopic labels disappear?

Fix a prime $p$. On the binary tree in this paper, every spin assignment is allowed. Its weight is a product of positive integers, none divisible by $p$. At full resolution there is no common factor of $p$ at all. Sum the weights, however, and the valuation of that single integer per leaf has a Liouville limit.

The prime is chosen before constructing the model. The statement concerns arithmetic divisibility. It gives no conclusion about the transcendence of the real pressure.

## Results for review

| Result | Where |
|---|---|
| A three-spin model with eight children per vertex and strictly positive weights, unit boundary and a Liouville rate | Sections 2–4 |
| A sixteen-spin binary model with all 4,096 ordered entries positive and prime to $p$ | Sections 5–6 and [[Removing forbidden configurations]] |
| An exact criterion for recovering the full rate after partial summation | Section 7 and [[How much microscopic information can survive]] |
| All attainable rates for subtree cuts | Theorem C in Section 7 |
| How observation rules constrain the question | Section 8 and [[Permissible observations]] |
| Full recovery for arbitrary visible sets in the modified model | Section 9 and [[Arbitrary visible vertices]] |
| Same visible counts by level, rational versus Liouville | Section 10 and [[Same visibility different arithmetic]] |
| Exclusions for three-spin dyadic lifts | Sections 11–12 and [[Three binary spins at two]] |
| Which finite instructions preserve a Liouville component? | Section 13 and [[Which questions preserve transcendence]] |
| Can a question distinguish ordered inputs? | Section 14 and [[Which questions detect input order]] |

The clock comes from [[Paper I Transcendental coefficient growth]]. The new proof uses a different discount and a defect of fixed sign. [[Transcendental divisibility of a partition sum]] explains the auxiliary calculation. The positive binary rule replaces the sparse rule on [[A binary tree with free boundary]].

## Scope of verification

Draft 6 adds [[How a lattice evolves with price]] and [[Reading transcendence from price geometry]]. Theorem J treats all rational site prices under the unit hypothesis. Theorem K extracts Liouville approximations from a restricted block price. [Finite replay](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/tree/main/companions/price-geometry).

Draft 5 gives [[The price of one bit]] in Section 17 and the exact dyadic lifting test for the necessary equations of [[Three binary spins at two]] in Section 18. Start with [[Volume III project one]] for the learning sequence and verification checklist.

Draft 4 added [[When the boundaries disappear]] (Section 15) and a second-digit obstruction in [[Three binary spins at two]] (Section 16). [One-bit checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/arithmetic-renormalization/pool.py) · [Lift counts](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/arithmetic-renormalization/lifts.py) · [Lean steps](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/Pooling.lean). See [[Properties of tensors and questions]] for the related programme.

Draft 3 added [the phase calculator](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/arithmetic-renormalization/classify.py), [the histogram test](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/arithmetic-renormalization/detect.py), [selected Lean lemmas](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/Questions.lean) and [[Tensor Space observation experiments]]. The new theorems await independent review.

Draft 2 added [observation checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/arithmetic-renormalization/observations.py) and [Lean lemmas](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/Observation.lean). The two ordered rules have the same diagonal update. The necessity proof in Theorem D uses the added alternating term.

[Executable construction](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/arithmetic-renormalization/positive.py) · [Lean arithmetic](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/Partition.lean) · [Lean bounds](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/Visibility.lean).

The construction and infinite arguments await independent review. In particular, check the last-column constraint, the unique least valuation for every ordered input pair, and the passage from a uniform cut to an arbitrary collection of subtrees. For context see [De Simoi and Marmi](https://arxiv.org/abs/0708.0616) on renormalization maps for hierarchical spin systems. No priority claim is made.

**Next target.** Can three spins work with two children? At 2, all odd entries force all nine summands in each update to be odd starting from ones. Every conditional sum and the total then stay odd. Thus strict positivity alone is a different target from requiring every entry to be a unit.
