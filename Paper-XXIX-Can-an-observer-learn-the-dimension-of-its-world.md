# Paper XXIX · Inferring coordinate count from finite prime-power maps

<!-- library -->
[5 results and formalization scope](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xxix/) · [Search this paper](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/?paper=XXIX) · [[Reusing the library]]
<!-- /library -->

[[Home]] · [[Paper library]] · [[Theorem catalogue]] · [[Lean proof index]]

**Paper XXIX · Review draft 2** · [PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xxix-dimension.pdf) · [TeX](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xxix-dimension.tex) · [Lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/0597389ba099085184d1d41478a504089494522e/lean/ATG/InternalDimension.lean) · [Finite checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/0597389ba099085184d1d41478a504089494522e/notes/visibility/internal_dimension.py)

**[Credited edition](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/papers/xxix/paper.pdf)** · [Source archive](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/papers/xxix/source.zip) · [[Research credits]]

OpenAI Codex developed the arguments, wrote the manuscript and formalized selected steps in the series. [Ben Krueger](https://orcid.org/0009-0006-4942-2716) directed the research, connected ideas and curated the collection.

## An experiment with 64 states

Suppose you can follow a motion from every one of 64 states. Sixteen destinations occur. The motion inserts two zero bits into a six-bit string, discarding the two highest bits. Another observer describes two parallel coordinates of three bits each, with one zero inserted in each. Interleaving their digits gives the same transitions.

Now supply another motion with eight destinations. The first loss is two bits and the second is three. A common coordinate count must divide both. Within this model the second motion settles the dimension at one.

## What kind of dimension?

The world is assumed to consist of $d$ parallel coordinates modulo $p^h$ with known prime $p$ and $H=dh$. Each map advances all coordinates by the same unknown number of places, which can differ between maps. Partition reports can also give numbers of congruence classes. No coordinate names or addition table are supplied.

Take the number of digits lost by each map and the base-$p$ logarithm of each partition count. The possible dimensions are **exactly the divisors** of the gcd of these integers together with $H$. This remains true for complete tables, because the same digit string can be regrouped into layers of each compatible width. The gcd is the actual dimension if the underlying steps and level numbers together with the height have gcd one.

Here dimension is arithmetic width per precision step. It also gives a covering exponent for the homogeneous infinite continuation at the stated scale. Any finite prefix can have continuations with other exponents. See [[What motion reveals about hidden geometry]] for the different case of translations.

## Reliability and memory

Each report allows a set of features, such as the prime powers dividing a proposed dimension. Every clean report allows all true features. If every false feature is excluded at least $w$ times before corruption, recovery is guaranteed uniformly exactly when $w>e+2f$, where $e$ counts erasures and $f$ counts replacements. This is a worst-case result over allowed streams.

For the memory theorems the condition is on what arrives. At most $f$ reports may fail to contain the truth and each false feature must be excluded at least $f+1$ times. This distinction matters to the lower bound.

| World size | Clean, unrestricted updates | One fault, unrestricted | Clean, reversible, ten reports |
|---|---:|---:|---:|
| $p^6$ | 4 states | 9 | 121 |
| $p^{12}$ | 6 | 18 | 726 |
| $p^{30}$ | 8 | 27 | 1,331 |

These are memory states. The cost starts after the reports have been obtained. For $H=12$ a final dimension fits in three bits. Guaranteeing an answer under the one-fault promise needs five bits.

## Why reversibility matters

With unrestricted updates the learner can stop counting exclusions once they exceed the fault budget. A reversible register must permit undoing the last update given the report. On a descending sequence of clean reports, the final answer reveals the last one. Cancel that update and repeat. Hence all descending histories must have different final states.

[Theorem 5](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xxix-dimension.tex#L117) extends the argument to faults by changing the report order. At horizon $N>f$, a reversible observer requires exactly as many states as in the clean case. The partial increment maps extend to permutations. This concerns reversible updates of an isolated register. A learner exporting discarded information to its surroundings has a different budget.

## Review and literature

[Five theorem statements](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Results-in-computation-and-internal-observers#paper-xxix) · [Lean minimum-memory argument](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/0597389ba099085184d1d41478a504089494522e/lean/ATG/InternalDimension.lean#L153) · [Reversible cancellation](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/0597389ba099085184d1d41478a504089494522e/lean/ATG/InternalDimension.lean#L240)

Compare [ultrametric Cantor sets](https://arxiv.org/abs/0802.1336), [period estimation with missing observations](https://drum.lib.umd.edu/items/747fbfbc-226c-4b7e-a41c-7b54aa2d6792), [Stanley's order polynomial](https://math.mit.edu/~rstan/pubs/pubfiles/66.pdf), [sorting in lattices](https://arxiv.org/abs/1303.5560), [automata on promises](https://arxiv.org/abs/1405.6671) and [reversible state lower bounds](https://www.cambridge.org/core/journals/rairo-theoretical-informatics-and-applications/article/abs/lower-bound-for-reversible-automata/34637FD22EF554D37319D784913438E9).

Please check the common continuations on pages 4 and 6 and flag earlier versions of the same exact state counts. Priority remains open. The next question is whether a single autonomous tensor can generate the histories needed to force these bounds. See [[How much of a world can it remember]].
