# Paper XVIII The cost of an arithmetic invariant

<!-- library -->
[10 results and formalization scope](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xviii/) · [Search this paper](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/?paper=XVIII) · [[Reusing the library]]
<!-- /library -->

[[Paper library]] · [Statement index for XVIII](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Results-in-prices-and-resources#paper-xviii) · [[Lean proof index]]

**[Credited edition](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/papers/xviii/paper.pdf)** · [Source archive](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/papers/xviii/source.zip) · [[Research credits]]

OpenAI Codex developed the arguments, wrote the manuscript and formalized selected steps in the series. [Ben Krueger](https://orcid.org/0009-0006-4942-2716) directed the research, connected ideas and curated the collection.

*Review draft 3 · 20 December 2026 UTC · [[Paper XVII The geometry of arithmetic memory]]*

[Paper](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xviii-resources.pdf) · [Source](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xviii-resources.tex) · [Checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/resources.py) · [Lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/MemoryResources.lean)

**Can the complexity of an invariant be distributed among geometry, the coefficient field, the seed and the observations available during evolution?**

Yes in specific models. The first decision is what has to stay the same when resources change.

| Task | Requirement | What can be exchanged? |
|---|---|---|
| Realization | Every requested output must occur for some allowed input. | A choice of rules can enlarge what the seed family generates. |
| Prediction | Recover the output for every admissible input. | Known residue digits can reduce the number of answers required. |
| Persistence | One orbit must continue to meet the restriction. | A fresh seed is no longer available. Prime support can become a barrier. |

**Draft 3.** Section 14 treats any finite compatible set of odd primes. See [[Two primes and the cost of a history]] and [[Paper XIX What does a change of basis cost]] for the distinct roles of prime rank and ambient dimension.

**Draft 2.** [[The geometry of resource exchange]] computes the feasible region for polynomial observations, proves invariance under transported rational coordinates, and explains the restriction on a finite list of changing bases. [[Two primes and the cost of a history]] solves the lower limiting exponent.

## A general bound

Take a finite family of outputs $W$, with $T$ possible deterministic rules, at most $N$ seeds per rule, and a predictor given a label in $Z$ and up to $b$ extra answer bits. Then

$$
|W|\le\min(TN, |Z|2^b).
$$

Each distinct output needs a distinct realization. At a fixed label, a binary tree of depth $b$ has at most $2^b$ leaves. If arbitrary questions are allowed, the exact answer cost is the ceiling of the binary logarithm of the largest number of distinct outputs sharing a label. Count possible control words as inputs when answers change the evolution.

Section 2 makes the budgets arithmetic. With fixed number field $K$, fixed set of places $S$ including the infinite places, and $r-1$ nonzero seed ratios restricted to $S$-units of height at most $H$, the seed count is bounded by a constant times

$$
(1+\log H)^{(|S|-1)(r-1)}.
$$

At a local place with residue field size $q$, a primitive projective observation at precision $k$ has at most

$$
q^{(r-1)(k-1)}\frac{q^r-1}{q-1}
$$

possible values. Both inequalities must hold. Merely enlarging the field cannot help a predictor if no new labels are used.

## A sharp test and a warning

[[The price of restricting the seed primes]] exhibits the same finite pulse words and the same extra answer cost with radically different seed heights. [[The cost of irrational arithmetic growth]] explains why even that finite equivalence cannot sustain an irrational orbit inside one fixed finite prime alphabet.

The height of a displayed integer, its shortest description and the cost of computing it are separate. The exponent in a signed power of three may be inexpensive to describe even when expanding the power requires enormous storage.

## When a field extension saves work

In the binary controller of [[Algebraic irrationals from arithmetic feedback]], prescribe a finite menu of real algebraic irrational targets between zero and one. Allow a finite starting mode per target and arbitrary finite controller memory. Charge the sum of total degrees of distinct polynomial tests. The sharp price is the sum of degrees of the **distinct** minimal polynomials over the real comparison field.

The product of all leading forms evaluated at $(X,1)$ must vanish at every target. Conversely one midpoint test serves every requested root of the same polynomial once a finite prefix selects its interval and orientation. A deterministic selector needs at least as many initial labels as targets if that label is the sole choice.

For $(2\pm\sqrt2)/4$ one rational quadratic test serves both. Over the field containing the square root the largest individual degree falls to one, while the total stays two. For $\sqrt2-1$ and $\sqrt3-1$ the total falls from four to two after adjoining both roots.

## Status and next questions

The draft proposes a family of bounds. A universal conserved numerical quantity has not been proved. The individual models have different accounting rules. [[Literature watch]] records antecedents. Eight supporting Lean lemmas and finite computations accompany manuscript proofs. Independent review and priority assessment remain open.

Next price the field description, settle finite adaptive costs and determine the full upper height exponent for three and five.
