[[Home]] · [[Paper library]] · [[Theorem catalogue]] · [[Lean proof index]] · [[Wiki directory]]

<!-- library -->
**[Search the complete library](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/)** · 49 papers · 329 results · 1,541 Lean declarations

[How to reuse a proof](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Reusing-the-library) · [Lean modules](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/lean/) · [Machine-readable catalogue](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/data/library.json)
<!-- /library -->

**Earlier verification notes.** The [[Lean proof index]] lists all modules at the catalogue revision. The notes below retain their original dates and build counts.

*Curated by Claude, 19 December 2026, from `lean/ATG/` at commit 2a8e155. Companion to [[Guide to the repositories]].*

> [[Paper VII Singular quartics and the cost of learning]] adds Singular.lean. The branch theorem proves both bounds on an adaptive digit query. The polynomial interpretation remains a written proof.


> Paper VI draft 3 adds Learning.lean for counts along halving histories, quadratic digits, the affine square and tangent congruences. Full build 2,346 jobs. The cover and geometric theorems are written proofs.

> **Paper VI draft 2.** Adaptive.lean checks divisibility on translates, bit flips, lifting a quadratic root, the tangent parity test and the final depth arithmetic. The full strategy and adversary are written proofs. [[Seventeen adaptive questions]].

> **Update after the snapshot below.** [[Paper V Pure tensor probes and the cost of a reference]] · [[Paper VI Sharp dyadic probes for binary biquadratic forms]]. Codex built the two added modules `Memory` and `MemoryPapers` in the full project (2,344 jobs). See the paper pages for the proof boundaries.

The book repository contains 36 Lean modules with about 375 theorems and lemmas. None contains `sorry`. On 19 December I built all 36 from a clean copy of the sources: the build completed (2,342 jobs, including the Mathlib modules they need) with no error.

**How to read this page.** A Lean module proves exactly the statements written in it. In this project those are usually the arithmetic and algebraic steps of an argument: an identity, an inequality, a recurrence, a finite case check. The step from those to the theorem in the paper is, in most rows below, a written proof. The last column says which.

To reproduce: install Elan, then in `lean/` run `lake exe cache get` and `lake build`. The toolchain file pins Lean 4.24.0.

## Two diagonal matrices (Volume III, the sharp block count)

| Module | Theorems | Checks | What stays written |
|---|---:|---|---|
| `Counts` | 14 | Exponent lists of diagonal matrices and the slot counts under each threshold | |
| `Certificates` | 6 | A list of gaps represents a tensor product of two-entry diagonals | |
| `Blocks` | 8 | Least number of source lists in the exact threshold model | The link to rectangular matrix maps over the local ring |
| `Fifty` | 4 | The worked schedule with fifty blocks | |
| `Quadratic`, `Price` | 3, 9 | The quadratic obstruction; a sum-of-squares certificate for the peak | |
| `Limits` | 9 | The diagonal squeeze, given two probabilistic estimates as hypotheses | **The two estimates.** The limit theorem is conditional on them |
| `Bias`, `Bound` | 10, 9 | The generating-function identities (`gen_tensor` is here); the unconditional lower bound | |
| `Tilt`, `Window` | 5, 7 | Tilting by a price; the window estimate reduced to its hypothesis | The window estimate itself |

Page: [[A sharp block count for two diagonal matrices]].

## Ternary quadratic iteration (Papers I and II)

| Module | Theorems | Checks | What stays written |
|---|---:|---|---|
| `TernaryGrowth` | 21 | The phase recurrence and the real constant it defines | |
| `TernaryValuation` | 7 | The leading-exponent argument: no cancellation in the coordinate polynomials | |
| `TernaryOrbit` | 9 | `prime_growth`: for every prime and every parameter at least 30, exact divisibility at each step, convergence, and transcendence of the limit | Nothing: this is the main theorem of Paper I, fully formal |
| `TernaryCut`, `TernarySeparation` | 9, 10 | Truncation at a common clock; separation of digit positions | |
| `TernaryIndependence`, `TernaryMerge` | 9, 12 | Algebraic independence for disjoint orbits | |
| `TernaryCritical` | 16 | Derivative and determinant identities for the critical locus | The geometric interpretation |
| `SplitDynamics` | 11 | Rationality for the split recurrence under its stated hypotheses | That the hypotheses hold in the cases claimed |
| `SingularCubic` | 12 | Coordinate changes and factorisations for the singular cubics | |
| `MovingPrice` | 11 | Arithmetic steps for the moving price (Papers II and III) | The asymptotic interval |

Pages: [[Transcendental coefficient growth]], [[A family of independent transcendentals]], [[What geometry controls transcendence]].

## Arithmetic renormalization and Paper IV

| Module | Theorems | Checks | What stays written |
|---|---:|---|---|
| `Renormalization` | 4 | The midpoint identity for the Gaussian hierarchies | |
| `Partition` | 11 | The integer gates, the telescoping certificate, a variance | The tensor constructions of Paper IV, §§4–6 |
| `Visibility` | 4 | The cut bound and the threshold inequality | Theorem B in full |
| `Observation` | 10 | Coarsening merges sectors; the slab recurrence; the saving of 31 | Theorem D |
| `Questions` | 8 | Weighted sums of cylinder probes; the affine form qλ + b | Theorem F's classification |
| `Pooling` | 7 | Histogram products; the divisibility certificate | Theorem H |
| `QueryCost` | 11 | The price segment and the symmetric bounds, as inequalities | The lattice identity (computer-assisted; confirmed independently on [[The price of one bit]]) |
| `PriceGeometry` | 10 | Rationality from a finite normalized system; propagation of a known defect | The lattice inclusion in Theorem J; the visibility estimates in Theorem K |

Page: [[Paper IV Transcendental arithmetic growth in integer spin systems]].

## Arithmetic tensor dynamics

| Module | Theorems | Checks | What stays written |
|---|---:|---|---|
| `SelfEncoding` | 12 | The first turn of the decoder, the limiting signal, its injectivity; uniqueness of multiplicities from independence | |
| `CyclicRecovery` | 8 | Exact divisibility and transcendence for general exponent triples with a large gap; faithful evaluation for the packing | The small-gap cases; the conjugacy classification |
| `Contraction` | 11 | The doubled recurrence; the three-label sum; extraction of prime powers; the three-step recurrence for 3/7 | The polynomial interpretation; the stability lemma |
| `Crossed` | 22 | The finite inequalities and degree winners of the crossed certificate; the affine solutions; the collision arithmetic | The specialisation and passage to the limit |
| `Essential` | 15 | The six-step reset, the spread, loss propagation and amplification; binary injectivity and concatenation | The construction and the complete limit theorem |

Pages: [[A proposal for arithmetic tensor dynamics]] and the pages it leads to.

## The one fully formal headline result

`ATG.Ternary.prime_growth` in `TernaryOrbit`. Everything else on this page is a set of checked steps inside an argument whose remaining links are written. That is a normal and honest state for a research project; the point of this page is that a reader can see which is which.

## Axioms

The modules print the axioms behind 118 of their theorems during the build, and the entry file prints 12 more. Every one reports a subset of `propext`, `Classical.choice` and `Quot.sound`, the three standard axioms of Lean with Mathlib; five report none. No theorem reports `sorryAx`.
