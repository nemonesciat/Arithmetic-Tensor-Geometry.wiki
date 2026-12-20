[[Home]] · [[Paper library]] · [[Theorem catalogue]] · [[Lean proof index]] · [[Wiki directory]]

**When does iteration produce rational or transcendental growth?** Start with the ternary example in I. II tests the role of the critical cubic. X varies the input and XI counts the resulting distinctions.

[Paper I](#paper-i) · [Paper II](#paper-ii) · [Paper X](#paper-x) · [Paper XI](#paper-xi)

A Lean link identifies a supporting declaration. It may prove only one step under additional hypotheses. A dash means no specific declaration is mapped here. Use the statement link for the full hypotheses, and check the paper guide for the limits of formalization.

## Paper I

**Transcendental coefficient growth in ternary quadratic iteration**

[Guide](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Paper-I-Transcendental-coefficient-growth) · [PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/ternary-growth/paper-i-growth.pdf) · [TeX](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/ternary-growth/paper-i-growth.tex)

**Lean companions** · [`TernaryOrbit`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Lean-declarations-S-to-Z#ternaryorbit) · [`TernaryGrowth`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Lean-declarations-S-to-Z#ternarygrowth) · [`TernaryValuation`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Lean-declarations-S-to-Z#ternaryvaluation) · [`TernaryMerge`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Lean-declarations-S-to-Z#ternarymerge) · [`TernaryIndependence`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Lean-declarations-S-to-Z#ternaryindependence) · [`TernaryCut`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Lean-declarations-S-to-Z#ternarycut) · [`TernarySeparation`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Lean-declarations-S-to-Z#ternaryseparation)

Start with prime_growth for the valuation limit and algebraic_independence for the orbit representatives. Check the separate hypotheses for adjoining further constants.

| Statement | What to look for | Lean steps |
|---|---|---|
| [Theorem 1](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/ternary-growth/paper-i-growth.tex#L54-L65) | Regular ternary quadratics with Liouville growth and dependence by orbit | [`prime_growth`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/TernaryOrbit.lean#L156) · [`algebraic_independence`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/TernaryMerge.lean#L200) |
| [Lemma 1](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/ternary-growth/paper-i-growth.tex#L79-L84) | Recurrence for coordinate valuations | [`valuation_recurrence`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/TernaryValuation.lean#L192) |
| [Lemma 2](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/ternary-growth/paper-i-growth.tex#L118-L124) | Separation of successive countdown scales | [`phase_separation`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/TernarySeparation.lean#L93) |
| [Corollary 1](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/ternary-growth/paper-i-growth.tex#L145-L147) | Prescribing growth at finitely many primes | — |
| [Theorem 2](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/ternary-growth/paper-i-growth.tex#L188-L194) | Adjoining a number with the prescribed approximation bounds | — |
| [Corollary 2](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/ternary-growth/paper-i-growth.tex#L214-L216) | Exponential and logarithmic specializations | — |

## Paper II

**Critical geometry and finite tests for arithmetic growth**

[Guide](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Paper-II-Critical-geometry-and-finite-tests) · [PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/ternary-growth/paper-ii-geometry.pdf) · [TeX](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/ternary-growth/paper-ii-geometry.tex)

**Lean companions** · [`MovingPrice`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Lean-declarations-M-to-R#movingprice) · [`SingularCubic`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Lean-declarations-S-to-Z#singularcubic) · [`TernaryCritical`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Lean-declarations-S-to-Z#ternarycritical) · [`SplitDynamics`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Lean-declarations-S-to-Z#splitdynamics)

The Lean files include determinant, singularity and tail identities. Read the normalization hypotheses before applying any rationality test. The invariant-line proposal is separate from the opening conjecture.

| Statement | What to look for | Lean steps |
|---|---|---|
| [Theorem 1](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/ternary-growth/paper-ii-geometry.tex#L48) | Rationality, finitely many tails and bounded observations | [`tail_separation`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/MovingPrice.lean#L102) · [`repeated_tail`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/MovingPrice.lean#L112) |
| [Proposition 1](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/ternary-growth/paper-ii-geometry.tex#L107) | Normal forms for a split critical cubic | [`cycle_factor`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/SingularCubic.lean#L115) |
| [Proposition 2](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/ternary-growth/paper-ii-geometry.tex#L138) | Shapes of the singular critical cubic | [`singular_cases`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/SingularCubic.lean#L71) |
| [Proposition 3](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/ternary-growth/paper-ii-geometry.tex#L165) | Repeated content and a finite return test | — |
| [Proposition 4](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/ternary-growth/paper-ii-geometry.tex#L192) | A necessary reduction pattern for irrational growth | — |
| [Proposition 5](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/ternary-growth/paper-ii-geometry.tex#L232) | Sufficient test using a normalized return | — |
| [Proposition 6](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/ternary-growth/paper-ii-geometry.tex#L257) | All 68 remaining trials have rationality certificates | — |
| [Proposition 7](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/ternary-growth/paper-ii-geometry.tex#L314) | Rationality without persistent cancellation in the split case | — |
| [Proposition 8](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/ternary-growth/paper-ii-geometry.tex#L345) | Rationality under exact row minima for both singular shapes | — |
| [Proposition 9](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/ternary-growth/paper-ii-geometry.tex#L374) | The depth-seven example has rate 8/15 at three | — |
| [Proposed theorem](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/ternary-growth/paper-ii-geometry.tex#L437) | Totally invariant line and prime-dependent hypotheses | — |
| [Proposition 10](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/ternary-growth/paper-ii-geometry.tex#L547) | Finite countdown separates rational and Liouville rates | — |

## Paper X

**Open and exceptional regions of arithmetic growth**

[Guide](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Paper-X-Arithmetic-instability-under-a-fixed-cyclic-mask) · [PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-x-instability.pdf) · [TeX](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-x-instability.tex)

**Lean companions** · [`Instability`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Lean-declarations-E-to-L#instability) · [`OpenGrowth`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Lean-declarations-M-to-R#opengrowth) · [`Origins`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Lean-declarations-M-to-R#origins) · [`OutputGrowth`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Lean-declarations-M-to-R#outputgrowth)

The Lean files cover perturbation, branching, recoding and selected counts. The full classification uses the manuscript.

| Statement | What to look for | Lean steps |
|---|---|---|
| [Theorem 1](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-x-instability.tex#L48-L56) | Liouville baseline and rational perturbations | [`single`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/Instability.lean#L19) |
| [Lemma 2](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-x-instability.tex#L107-L109) | Unique mode at the first minimum | [`switch`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/Instability.lean#L23) |
| [Proposition 3](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-x-instability.tex#L146-L148) | Lipschitz rate and the thin Liouville locus | — |
| [Theorem 4](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-x-instability.tex#L162-L168) | Three-variable realization over an extension | — |
| [Theorem 5](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-x-instability.tex#L194-L200) | Open Liouville regions and their measure | — |
| [Proposition 6](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-x-instability.tex#L238-L244) | Open rational and Liouville regions for one quadratic | — |
| [Theorem 7](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-x-instability.tex#L270-L272) | Cantor survivor set and interval of rates | — |
| [Theorem 8](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-x-instability.tex#L332-L340) | Local constancy versus persistent distinctions | — |
| [Proposition 9](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-x-instability.tex#L353-L355) | Equal Liouville values with different local behaviour | — |
| [Proposition 10](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-x-instability.tex#L370-L372) | How long an off-line seed agrees with the baseline | — |
| [Theorem 11](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-x-instability.tex#L397-L399) | Concatenated binary blocks and local variation | — |
| [Theorem 12](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-x-instability.tex#L444-L451) | Output counts under linear conjugacy | — |
| [Theorem 13](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-x-instability.tex#L471-L476) | A count growing as n to the power 3/2 | [`highGap`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/lean/ATG/OutputGrowth.lean#L17) |
| [Theorem 14](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-x-instability.tex#L500-L502) | All chart itineraries and an interval of rates | — |
| [Theorem 15](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-x-instability.tex#L528-L530) | Regular quartic without a proper linear quotient | — |
| [Theorem 16](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-x-instability.tex#L566-L571) | Exact exponential counts on primitive dyadic inputs | — |
| [Theorem 17](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-x-instability.tex#L588-L590) | Exact digit-query cost | — |
| [Theorem 18](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-x-instability.tex#L607-L612) | Minimax price with and without reuse | — |

## Paper XI

**One tensor orbit, four arithmetic growth laws**

[Guide](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Paper-XI-One-tensor-orbit-three-arithmetic-spectra) · [PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xi-feedback.pdf) · [TeX](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xi-feedback.tex) · [Checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/feedback.py)

**Lean companions** · [`Feedback`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Lean-declarations-E-to-L#feedback) · [`FeedbackSpectrum`](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Lean-declarations-E-to-L#feedbackspectrum)

Feedback records matrix and return calculations. The classification and distribution results need the written argument.

| Statement | What to look for | Lean steps |
|---|---|---|
| [Theorem 1](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xi-feedback.tex#L40-L54) | Four output growth laws on one orbit | — |
| [Proposition 2](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xi-feedback.tex#L153-L155) | Two pure copies have maximal output count | — |
| [Theorem 3](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xi-feedback.tex#L213-L228) | Classification of determinant-one classes modulo four | — |
| [Proposition 4](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xi-feedback.tex#L266-L268) | Regularity and rank of polarized products | — |
| [Proposition 5](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/00c8ff7cfc4d8f261fed747874965cd26d43cc8a/notes/visibility/paper-xi-feedback.tex#L277-L279) | Fractional rate under independent Haar inputs | — |

[[Home]] · [[Paper library]] · [[Theorem catalogue]] · [[Lean proof index]] · [[Wiki directory]]
