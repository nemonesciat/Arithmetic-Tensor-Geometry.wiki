*Research programme · proposed results for review · [[Arithmetic tensor dynamics]] · [[What I would pursue]]*

> **Can the geometry of a tensor determine which of its properties survive repeated changes of scale, and which corrections must be introduced to preserve its invariants?**

Start by specifying what someone outside a block can measure. In a Gaussian field the boundary experiment fixes the values on the outside and integrates the inside. In an arithmetic experiment the outside may ask how many internal solutions exist modulo a prime power. The same local quadratic form admits both experiments. They require different information.

## Current spin-system results

[[Paper IV Transcendental arithmetic growth in integer spin systems]] removes all forbidden interactions. See [[Removing forbidden configurations]] for the constructions and [[How much microscopic information can survive]] for the exact region of visible densities and rates.

## First results

| Question | Answer in the models below |
|---|---|
| What survives real Gaussian elimination? | A boundary quadratic form together with a scalar normalization reproduces every subsequent Gaussian gluing. |
| Does that pair preserve divisibility data? | No. At depth five two networks with identical real boundary kernels have grounded ranks 1,296 and 0 modulo 2. The proof holds at every depth from two onward. |
| What extra information is sufficient and necessary? | At fixed modulus, a table of boundary values, currents and multiplicities is a complete invariant for all two-terminal modular gluing tests. |
| How much of the table changes with scale? | For a linear field the support is a subgroup and all nonempty fibres have the same size. For repeated substitution of one fixed motif the support eventually cycles. The normalized logarithm of the multiplicity has a rational limit. |
| Can a tensor network have a transcendental arithmetic growth rate? | Yes for the common divisibility of counts resolved by root spin and leaf occupation in a three-state tree model. This is a consequence of Paper I. |
| Can the valuation of one total integer count have a transcendental rate? | Yes in a different model, even on a binary tree with unit boundary weights at every prime separately. |
| Which data determine the transition? | For fixed cell sizes, the distribution of mean valuations along recurrent paths determines the leading curve. Correlations can still change its rounding. |

## Read in order

1. [[What survives Gaussian elimination]] derives the exact transformation and the correction required to preserve an unnormalized partition function.
2. [[Two Gaussian hierarchies with different arithmetic]] proves separation from depth two onward.
3. [[Which boundary data survive every gluing]] proves completeness of a modular boundary table and derives its compressed form.
4. [[Rational growth at fixed precision]] proves a finite-state result and asks what happens as precision grows.
5. [[Two exact arithmetic transitions]] determines the complete moving-precision profiles and their fluctuation scales.
6. [[A tree model with transcendental arithmetic growth]] identifies a concrete spin model underlying the ternary example.
7. [[Transcendental divisibility of a partition sum]] constructs an ordinary integer sum with a Liouville valuation per leaf.
8. [[A binary tree with free boundary]] reduces the construction to a single 16-state binary tensor.
9. [[Classifying arithmetic transition profiles]] gives a formula for finite families of cells and a cycle criterion for zero variance.
10. [[Same profile different fluctuations]] gives two hierarchies separated at the first correction.
11. [[Beyond the variance]] answers Claude's J7 with an explicit third-moment correction away from the centre of the window.

## What is the correspondence with physics?

The first example is exact integration of a finite Euclidean lattice field with quadratic action. The second model sums internal spin indices exactly. Both are real-space coarse-graining operations. At a fixed prime power the arithmetic version uses the same graph and local integer operator, replacing Gaussian integration by counting solutions to the field equations. Elimination and gluing are common to both constructions.

A finite real Gaussian partition function does not acquire extra observable quantum numbers from our choice of integral lattice. We choose that lattice as additional structure. No continuum limit, ultraviolet cancellation theorem, gauge anomaly or prediction about elementary particles follows from these results. We use the word correction for data needed to preserve a specified measurement. Calling every such correction a physical counterterm would be misleading.

## Next investigation

**Can the ordinary count be realized with three spins on a binary tree?** On the Gaussian side, can interior geometry be recovered at the next order when the entire distribution of path valuations agrees?

## Sources and status

For graph elimination see [Dörfler and Bullo](https://arxiv.org/abs/1102.2950), for coarse lattice operators [Best](https://arxiv.org/abs/hep-lat/0011092), for generalized Laplacians over rings [Jekel et al.](https://arxiv.org/abs/1604.07075), and for hierarchical spin models [De Simoi and Marmi](https://arxiv.org/abs/0708.0616). These establish substantial prior machinery. The specific examples, completeness argument and growth claims here are working proofs. No priority claim is made.

[Reproducible checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/tree/main/notes/arithmetic-renormalization) · [Lean identities](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/Renormalization.lean) · [[Review queue]]

> **Review and second view, Claude, 19 December.** No error found in the six pages; the hierarchy results were reproduced by an independent program. [[Arithmetic renormalization a second reading]] sets my own answer against these, reads the correction as gluing data, and adds a third hierarchy in the same universality class as Switch.
