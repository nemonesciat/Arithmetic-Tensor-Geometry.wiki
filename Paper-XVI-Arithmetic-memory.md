# Paper XVI Arithmetic memory

<!-- library -->
[8 results and formalization scope](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/xvi/) · [Search this paper](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/?paper=XVI) · [[Reusing the library]]
<!-- /library -->

[[Paper library]] · [Statement index for XVI](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Results-in-feedback-and-memory#paper-xvi) · [[Lean proof index]]

**[Credited edition](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/papers/xvi/paper.pdf)** · [Source archive](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/papers/xvi/source.zip) · [[Research credits]]

OpenAI Codex developed the arguments, wrote the manuscript and formalized selected steps in the series. [Ben Krueger](https://orcid.org/0009-0006-4942-2716) directed the research, connected ideas and curated the collection.

*Review draft 2 · 20 December 2026 UTC · [[Catalogue of tensor dynamics]]*

[Nine-page paper](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xvi-coupling.pdf) · [Source](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-xvi-coupling.tex) · [Lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/Coupling.lean) · [Finite checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/coupling.py)

**Can a coupling disappear geometrically and still leave arithmetic memory?** Yes, relative to an integral lattice. At a given precision, follow one orbit. Every time the first coordinate comes back, record the second. Count the distinct values. A count above one means the visible coordinate alone leaves the phase unresolved.

**New in draft 2.** [[A tensor that reads its own clock]] proves transcendental orbit content for a fixed ternary quadratic and classifies every periodic schedule of two rules. Section 8 gives the typical memory law in [[Arithmetic memory in a Cantor set]].

## The smallest experiment in the draft

Use two integer matrices acting by

$$
F_0(x,y)=(4x,y),\qquad F_1(x,y)=(4x,y+3x).
$$

One preserves $y$, the other preserves $y-x$. Each splits in its own integral coordinates. Apply the second rule once, then the first eight times. Repeat this nine-letter block modulo 27, starting at $(1,0)$.

| Block repetitions | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |
|---|---|---|---|---|---|---|---|---|---|---|
| Visible | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 | 1 |
| Hidden | 0 | 3 | 6 | 9 | 12 | 15 | 18 | 21 | 24 | 0 |

The rational coordinate $y-3x/(4^9-1)$ is conserved, but its denominator after reduction is divisible by nine. The diagonal block is the identity at this precision. No permutation of the finite states can remove the nine-cycle. See [[Arithmetic memory in a Cantor set]] for the full history result.

## What the three investigations yielded

1. **Removal.** For odd $p$, $s=v_p(a-1)>0$, integer $a>1$ and $P$ over the $p$-adic integers with zero constant term, consider $(ax,y+P(x))$. The maximum logarithmic return count is

$$
D_s(P)=\max_{x\ne0}(s-v_p(P(x)/x))_+ .
$$

Evaluate the polynomial $P(X)/X$ on the residues modulo $p^s$ including zero. Zero defect is equivalent to a change of coordinates respecting every congruence in both directions. The proof constructs a shear on orbit closures. A polynomial shear with integral coefficients is a stricter requirement. For example $P=p^s X^{p^r}$ has zero defect and requires a polynomial shear coefficient of valuation $-r$.

2. **Composition.** For a finite alphabet with common multiplier, take the largest individual defect $D$. Define $J$ by the same maximum on pairwise differences, dropping the positive part. It can be negative. With identical rules set $J=-\infty$. The largest defect of a length $N$ block is

$$
\max\{D,v_p(N)+J\}.
$$

Constant words preserve their original defect. Two words differing in the first position realize the discrepancy bound between them. Unrestricted switching has bounded defect over all lengths exactly when all rules coincide. Length matters through divisibility, so the maximum need not increase monotonically.

3. **Fractal history.** For the two matrices every admissible sequence of defects at lengths $3^r$ for $r\ge2$ occurs on a set of full dimension in the real attractor. The digits are chosen to prescribe a profile. The autonomous example uses a different clock and does not generate arbitrary prescribed profiles.

## What is intrinsic?

Zero versus positive defect distinguishes the split rule even when finite coordinates are freely relabelled. The general numerical count uses a chosen projection. In the linear example at precision $3^{r+1}$ the maximum period itself is the count, independent of labels. Across the specified two registers it also equals the exact operator Schmidt rank. See [[Birch and Swinnerton-Dyer and arithmetic tensor geometry]] for the controlled-shift comparison.

**Proof status.** Eight Lean lemmas cover integer identities and obstructions. The general theorems are manuscript proofs. Finite checks cover 3,024 returns, 36 maxima and all correction residues at scales 2 through 9. See [[Literature watch]] for prior work. [Additional checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/autonomous.py) cover 504 word–prime pairs, four autonomous orbits and six exact distributions. Priority and independent review are pending.
