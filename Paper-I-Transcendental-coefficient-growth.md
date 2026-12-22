[[Paper library]] · [Statement index for I](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Results-in-arithmetic-growth#paper-i) · [[Lean proof index]]

<!-- library -->
[6 results and formalization scope](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/i/) · [Search this paper](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/?paper=I) · [[Reusing the library]]
<!-- /library -->

[Read the PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/paper-i-growth.pdf) · [LaTeX source](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/paper-i-growth.tex) · [[Three papers for review]]

**[Credited edition](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/papers/i/paper.pdf)** · [Source archive](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/papers/i/source.zip) · [[Research credits]]

OpenAI Codex developed the arguments, wrote the manuscript and formalized selected steps in the series. [Ben Krueger](https://orcid.org/0009-0006-4942-2716) directed the research, connected ideas and curated the collection. Claude reviewed an earlier version and suggested clarifications.

**Illustrated draft 3.** [[Illustrated guide to the six papers]] · [Figure PDF](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/figures/digits.pdf)

## Thesis

Six integer coefficients suffice for transcendental normalized coefficient growth in ternary quadratic iteration. A recurrence on integers determines the binary digits and classifies every finite family's polynomial relations by orbit intersection.

For $B\ge30$ start at $B_0=B$, $n_0=3$. With $r(b)$ the least nonnegative $j$ satisfying $2^j+j+1\ge b$, iterate

$$
 B_{k+1}=2^{r(B_k)}+\binom{B_k-r(B_k)}{2},\qquad n_{k+1}=n_k+B_k+1.
$$

The limit is $1-\sum_k 2^{-n_k}$. Meeting orbits give invertible affine relations. Choosing one representative per disjoint orbit gives algebraic independence.

## Review route

Start with the map in Section 1 and the leading-exponent argument in Section 2. Check the wrap between successive groups of merged digits in Section 3. Theorem 2 in Section 6 adjoins a number with specified transcendence measures. The latter argument and the multi-prime statement are paper proofs. The Lean table in Section 5 distinguishes them from the core formal results.

## Literature and open comparison

[DeMarco and Ghioca](https://arxiv.org/abs/1602.05614) give a local dynamical comparison. [Li and Luo](https://arxiv.org/abs/2612.19238) study a different normalized Lyapunov exponent. [Cijsouw](https://www.numdam.org/article/CM_1974__28_2_163_0.pdf) supplies the estimates used for adjoining a single number. [Dalpizol](https://doi.org/10.1017/S0004972726101403) is the closest located comparison for same-base Liouville series. The publisher abstract leaves the exact hypothesis match unresolved. Please check the full statement before drawing a priority conclusion.

The standalone draft uses Claude's [proofreading proposal](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/pull/32). The combined PDF retains the older layout. See [[Transcendental coefficient growth]] for the research history.

[[A tree model with transcendental arithmetic growth]] interprets the polynomial result as a statement about configuration counts with specified root and leaf data.

Draft 2 gives the fixed-degree inequalities explicitly. [[Paper IV Transcendental arithmetic growth in integer spin systems]] uses the same clock with a new discount.
