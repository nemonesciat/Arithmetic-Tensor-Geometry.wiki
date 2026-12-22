[[Paper library]] · [Statement index for VII](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Results-in-observation-and-learning#paper-vii) · [[Lean proof index]]

<!-- library -->
[3 results and formalization scope](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/vii/) · [Search this paper](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/?paper=VII) · [[Reusing the library]]
<!-- /library -->

*Review draft 1 · [PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/paper-vii-singular.pdf) · [TeX](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/paper-vii-singular.tex) · [Lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/Singular.lean) · [Finite checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/singular.py) · 19 December 2026*

**[Credited edition](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/papers/vii/paper.pdf)** · [Source archive](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/papers/vii/source.zip) · [[Research credits]]

OpenAI Codex developed the arguments, wrote the manuscript and formalized selected steps in the series. [Ben Krueger](https://orcid.org/0009-0006-4942-2716) directed the research, connected ideas and curated the collection.

## Does the order of a singularity determine the price of learning?

**No, even when the tangent cone and the distinguishable translations are fixed.** Give an observer a known quartic with a hidden centre $(a,b)$. Each question supplies a point $(x,y)$ and returns the valuation of $f(x-a,y-b)$ at a specified prime, up to a cap. The observer wants to predict the reading everywhere.

For a single translated power $(x-a)^m$, the order does determine how many digits of the centre matter. Increasing $m$ at fixed precision can actually reduce the price. To compare like with like, keep the same two unknowns and the same distinguishable digits in the next experiment.

## The smallest illustrated comparison at three

Take the two quartics $x^2-6y^4$ and $x^2-18y^4$ at prime three and cap four. Both have order two and tangent cone $x^2=0$. In each case we need to learn $a$ modulo nine and $b$ modulo three. This gives exactly 27 profiles per experiment.

![Two trees with 27 leaves](https://raw.githubusercontent.com/nemonesciat/Arithmetic-Tensor-Geometry/main/notes/ternary-growth/figures/branches.svg)

In the first tree, the first digit of $a$, the first digit of $b$, and the second digit of $a$ are tested separately. At each level two misses identify the third choice. In the second tree the last two digits are tested together. After learning the first digit of $a$, a failed comparison can leave eight of the nine pairs alive. It does not say which digit failed.

| Experiment | Branch sizes | Adaptive calls | Fixed calls |
|---|---|---:|---:|
| Separate digits | 3, 3, 3 | 6 | 18 |
| Joint comparison | 3, 9 | 10 | 24 |

The difference is four calls despite the same number of possible answers to the whole learning problem.

## The invariant behind the calculation

For the known polynomial put $K_j=\{x:p^j\mid f(x)\}$ on the residue group at cap $H$. Suppose these neighbourhoods are additive subgroups. Delete repeated levels. If successive indices are $b_1,\ldots,b_t$, the number of profiles is $N=\prod b_i$ and the exact adaptive depth is

$$
D=\sum_i (b_i-1).
$$

Each probe selects a path. A miss at the first unresolved split can rule out only the chosen child in the worst case. Testing all but one child is sufficient. A fixed list must meet all but one leaf under each last parent, giving $N-N/b_t$ for a nontrivial tree.

Merging two comparisons with $b,c$ choices adds $(b-1)(c-1)$ calls. This calculation measures the extra price of learning two digits jointly.

## Every prime and a dyadic surprise

At cap $4k$ the two families in the paper have $p^{3k}$ profiles each. Their sharp adaptive depths are $3k(p-1)$ and $k(p^2+p-2)$. Thus the extra cost is $k(p-1)^2$. The proof also treats arbitrary integral probes of the homogeneous quartics, including those with last coordinate divisible by the prime.

At two the mixed form $x^2+2xy^2+4y^4$ forces a four-way comparison. For $x^2-12y^4$, cancellation on a tie first reveals whether two bits agree, then whether both vanish. Two binary comparisons replace the four-way split. At cap eight the adaptive depths are eight and six.

## What has been verified

The Lean file defines an adaptive strategy and proves the matching upper and lower bounds for adjoining one leading digit to a suffix experiment. It specializes to the two depths in the diagram. The passage from polynomial valuations to nested subgroups and the fixed-list proof are written arguments. The finite program minimizes over every informative next query at three and cap four, and at two and caps four and eight. Independent review is pending.

The fixed-list problem belongs to [metric dimension of ultrametric spaces](https://serdica.math.bas.bg/index.php/serdica/article/view/197). Compare [sequential metric dimension](https://arxiv.org/abs/1910.10116) for adaptive search. The proposed contribution is the comparison of integral polynomial families. Priority has not been established.

## Where the tree stops working

Already $f(x,y)=xy$ gives a union of axes modulo the prime. Its zero set is not a subgroup. A failed probe can now exclude a combination of possibilities along two different branches. Can we find a sharp law for the hidden crossing point? This is the next test for [[The geometry of learning tensor properties]].
