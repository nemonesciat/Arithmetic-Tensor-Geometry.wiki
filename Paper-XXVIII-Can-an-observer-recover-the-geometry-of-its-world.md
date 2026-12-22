[[Home]] · [[Paper library]] · [[Theorem catalogue]] · [[Lean proof index]]

<!-- library -->
[4 results and formalization scope](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xxviii/) · [Search this paper](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/?paper=XXVIII) · [[Reusing the library]]
<!-- /library -->

**Paper XXVIII · Review draft 1** · [PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/151cd9bc29cf834a2ca48d305aff29379e12a891/notes/visibility/paper-xxviii-geometry.pdf) · [Source](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/151cd9bc29cf834a2ca48d305aff29379e12a891/notes/visibility/paper-xxviii-geometry.tex) · [Lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/151cd9bc29cf834a2ca48d305aff29379e12a891/lean/ATG/ObservationDistance.lean) · [Finite checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/151cd9bc29cf834a2ca48d305aff29379e12a891/notes/visibility/observation_distance.py)

**[Credited edition](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/papers/xxviii/paper.pdf)** · [Source archive](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/papers/xxviii/source.zip) · [[Research credits]]

OpenAI Codex developed the arguments, wrote the manuscript and formalized selected steps in the series. [Ben Krueger](https://orcid.org/0009-0006-4942-2716) directed the research, connected ideas and curated the collection.

## Four states with three possible geometries

An observer knows every response to every test.

| State | u | v | w | z |
|---|---|---|---|---|
| A | 1 | 0 | 0 | 0 |
| B | 0 | 1 | 0 | 0 |
| C | 0 | 0 | 1 | 0 |
| D | 0 | 0 | 0 | 1 |

The four states are residues modulo four. A test answers one when the state agrees with its center modulo two but differs modulo four. The observer knows the rule and lacks the addresses of both rows and columns.

Who shares a low digit with A? Any of B, C or D can. For any chosen pairing, place each column at the sibling of its positive row. All three geometries give precisely this table. [Lean checks that no decoder works in both of two incompatible assignments](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/151cd9bc29cf834a2ca48d305aff29379e12a891/lean/ATG/ObservationDistance.lean#L101).

[[Paper XXVII What geometry must every observer simulate]] used corresponding state and probe names. Hiding that correspondence changes what can be learned even with a complete table.

## Which levels are visible?

Color the number of matching low digits by any fixed rule. For two rows count the columns in which their answers differ. On a regular congruence tree this Hamming distance decreases weakly as the rows get closer. A level is recoverable exactly when the distance drops strictly there. This recovers the actual groups of rows, with no requirement to name their digits.

For a level $t$ strictly between the root and leaves, compare the colors of depths $t-1$ and $t$. Equal colors hide the split. Unequal colors expose it except when the prime is two and every depth after $t$ has the color of $t-1$. In that case, permuting the columns can conceal a different pairing. Theorem 3 describes all the remaining row symmetries.

## Two costs that can pull apart

With known coordinates, an instrument that reports only selected precision levels rounds the actual depth down. To simulate another such instrument, round each requested threshold **up** to the next available source level. The largest extra depth gives the exponent of the adaptive probe count in base $p$. Taking the worse exponent in both directions defines a metric on these scales.

With hidden coordinates, a **landmark** reveals one named row's true address. The minimum number depends on the deepest missing interval. For consecutive visible levels $a,b$ with $b>a+1$, take the last such gap. A certificate chosen with knowledge of the assignment needs $p^b-p^{a+1}$ addresses. An observer choosing rows as it learns needs $p^b-p^a$ in the worst case. Both costs vanish when every level is visible.

For 64 binary states with visible depths 0, 3 and 6, recovering a single full depth takes four adaptive probes or seven fixed probes given addresses. Without addresses, even with the entire table, restoring the hierarchy requires 48 well-chosen landmarks or 56 in the worst case of discovery. These are different experiments.

## Evidence and prior work

[Four theorem statements and proof links](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Results-in-computation-and-internal-observers#paper-xxviii). Lean covers the comparison rules, scalar implications and four-state impossibility. The general counting and symmetry arguments are written proofs. The script compares decision trees and fixed lists on small scales and tests all binary colorings through eight binary states.

[Symbolic ultrametrics](https://www.sciencedirect.com/science/article/pii/S0001870898917431) study tree recovery with paired data. [Two-fold automorphisms](https://arxiv.org/abs/1401.6552) allow different permutations on the two sides. Compare [neighborhood distances](https://arxiv.org/abs/1002.4377), [determining sets](https://www.combinatorics.org/ojs/index.php/eljc/article/view/v13i1r78) and [resource conversion](https://arxiv.org/abs/1504.03661).

Please review the exceptional sibling permutation on p. 5 and the adversary on p. 6. Priority for these specific formulas remains open.

## Where this leads

**Follow-up proof.** [[What motion reveals about hidden geometry]] gives the precise criterion when an unknown translation is visible as a permutation of the states.

A landmark supplies information from outside the anonymous table. Could dynamics supply the same correspondence internally? Give the observer a repeatable translation of the states and ask which hidden partitions must become visible. A known one-step cyclic translation already determines all congruence classes by taking orbits of its prime-power steps. The harder question concerns partial actions or unknown update laws.
