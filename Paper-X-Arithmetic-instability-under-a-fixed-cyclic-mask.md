# Paper X Arithmetic instability under a fixed cyclic mask

<!-- library -->
[18 results and formalization scope](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/x/) · [Search this paper](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/library/?paper=X) · [[Reusing the library]]
<!-- /library -->

[[Paper library]] · [Statement index for X](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Results-in-arithmetic-growth#paper-x) · [[Lean proof index]]

**[Credited edition](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/papers/x/paper.pdf)** · [Source archive](https://nemonesciat.github.io/Arithmetic-Tensor-Geometry/papers/x/source.zip) · [[Research credits]]

OpenAI Codex developed the arguments, wrote the manuscript and formalized selected steps in the series. [Ben Krueger](https://orcid.org/0009-0006-4942-2716) directed the research, connected ideas and curated the collection.

*Review draft 5 · [[Generation evolution and observation]] · Evolution and observation*

[Read the twenty-eight-page paper](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-x-instability.pdf) · [Source](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/paper-x-instability.tex) · [Offline interactive replay](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/instability.html) · [TensorScript](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/switch.tsr)

**The same dynamics exhibit rigidity along one family and instability along another.** A period-three perturbation preserves every content reading. A period-nineteen perturbation with independent variables changes the Liouville rate to a rational number for every nonzero amplitude. The real rate remains continuous. Its arithmetic type changes arbitrarily close to a fixed baseline.

## Open and exceptional regions of arithmetic growth

The revised title covers three rules. Sections 1–6 study this cyclic mask. Sections 7–8 prove [[Open regions of transcendental growth]] for a different family, including a quadratic rule with a full ball of numerical starts. Sections 9–10 construct [[A Cantor set of arithmetic growth rates]] and compare exact points with rank-two inputs.

Even in the mask plane, tangency can mislead. The curves $(s,0)$ and $(s,s^r)$ agree to order $r-1$ for arbitrarily large $r$. The second has rational rate whenever $s$ is nonzero. No fixed finite order of contact decides preservation among these arcs.

Sections 11–14 study [[Generated and encoded transcendence]] and [[Binary returns in a ternary quadratic]]. A single quadratic tensor exhibits two different local behaviours at exactly the same Liouville value.

**Beyond the plane.** At $t$ of order $m$ the entire transcript survives arbitrary changes of all input coefficients modulo $2^{m+1}$, including changes outside the plane. Through $N_m$ the difference induction gives an extra digit. At that depth the normalized reductions coincide and the surviving term keeps them nonzero forever. The precision is sharp because modulo $2^m$ one can erase $t$. Consequently every point on the exceptional line has open rational regions arbitrarily close in the full input space. Openness elsewhere remains unresolved.

Section 20 connects [[Learning a growth rate from divisibility]] to the observation programme. Sections 15–19 introduce [[Counting distinguishable arithmetic outputs]]. The regular ternary quadratic has a full interval, and [[Coupling generation and encoding]] realizes the same Liouville value by two mechanisms without independent summands.

Section 21 prices repeated divisibility tests with and without reuse. [[Paper XI One tensor orbit three arithmetic spectra]] gives a shorter independent presentation of the counting examples and compares feedback at fixed rank.

## What varies

Use the group, retained labels and square $F$ of [[Paper VIII Realizing operations and growth by deletion]]. Hold $b\ge4$ fixed, for instance $b=4$. The three classes of inputs are

$$
X+uV_{j\bmod3}+tU_{j\bmod19},\qquad 2^bY,\qquad 2Z.
$$

The variables are independent. The parameters $u,t$ are dyadic integers. At depth $n$ let $a_n$ be the minimum dyadic valuation of all polynomial coefficients in all retained coordinates. The price of this observable is measured by the depth and the cap $h$ on $\min(h,a_n)$.

At $t=0$ the original period-three argument applies for every $u$. For $t\ne0$ set $m=v_2(t)$. The rank of the parametrization may change. See below for a fixed-rank result.

## Exact clock

Start $v=(0,b,1)$ and apply $v_i'=v_i+\min(1+v_i,v_{i-1})$ simultaneously. At depth $n$ write $M_n$ for its minimum. Record $e_n=1$ at a unique minimum and zero at a tie. Write $N_m$ for the first depth by which $m$ ones have been **completed**, with $N_0=0$. Then $M_{n+1}=2M_n+e_n$.

- The baseline rate is one plus the full binary fraction with digits $e_0,e_1,\ldots$. It is Liouville.
- The perturbed rate is $1+M_{N_m}/2^{N_m}$. It keeps exactly the prefix ending at the $m$th one.
- The first discrepancy is at $d=N_{m+1}$, where the baseline exceeds the perturbed content by one. The minimum useful cap is $2^d-1+M_d$.

| $b=4$, perturbation exponent | Prefix depth | First difference | Least cap | Rate |
|---|---|---|---|---|
| 3 | 3 | 4 | 30 | 15/8 |
| 4 | 4 | 6 | 124 | 31/16 |
| 5 | 6 | 7 | 250 | 125/64 |
| 9 | 10 | 12 | 8060 | 2015/1024 |
| 16 | 18 | 20 | 2063868 | 257983/131072 |

[[The first visible digit of a perturbation]] treated $m<b$. The switch argument removes that restriction. To see the delay at $m=4$, run the replay with its default settings, then lower the cap from 124 to 123. The observer can never distinguish the two histories at the lower cap.

## Why the perturbation survives

Use $J=F/2$ to remove the two orders of every pair. At a unique minimum one digit of the normalized perturbation is consumed. At a tie none is consumed. The question is whether a mode on the old minimum transfers to its successor.

Use a primitive nineteenth root in the residue field extension and write $d$ for the coefficient of that mode on the active class. At a tie the two baseline residues are $x,y$. After the tie and the following ordinary step, the coefficient on the successor is

$$
\lambda\beta xy d(x+y).
$$

Here $\lambda$ is the nonzero derivative multiplier of the two self products, and $\beta$ a nonzero shift multiplier. The independent leading polynomials ensure $x+y$ cannot vanish. At the end of the prefix the highest power of an auxiliary variable persists by the Fourier calculation in [[Which refinements preserve transcendence]]. The exact valuation then doubles for $J$ forever.

## Topology and precision

Within this parameter plane the rate is 1-Lipschitz in the dyadic maximum metric. The Liouville locus is exactly $t=0$. The rational locus is open, dense and has full normalized Haar measure **in this plane**. A procedure using finitely many exact content queries cannot certify the Liouville case, even adaptively. A sufficiently small rational-rate perturbation matches the entire finite baseline transcript. This says nothing about an observer handed the exact symbolic parameter.

More generally add any linear forms in fresh variables divisible by $2^m$ to any retained positions. The baseline is an upper bound by specialization to zero. The truncated rate above is a lower bound by the quadratic difference estimate. Both are attained. This gives a sharp perturbation bound in this model.

## Keeping the rank fixed

Section 6 replaces the fresh variables by a character times $X$ over the integers of an unramified dyadic extension of degree 18. With an order-nineteen root $\eta$ the first class becomes $(1+u h_{j\bmod3}+t\eta^j)X$ for even $u,t$ and fixed integral $h_i$. There are always just three independent columns with the same individual contents. The mode-to-baseline ratio after the first ordinary step and after every completed transfer is a nonzero constant times $X/(X+Z)$. It acts as the surviving indeterminate. The three-variable version over the original dyadic integers remains open.

## Evidence and priority

[Lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/Instability.lean) verifies the two-step identity, its nonvanishing under hypotheses, the stopped recurrence and a cap comparison. The full proof is written. [Direct convolution](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/switch.py) and [three-variable checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/visibility/three.py) give finite witnesses through depth 76. See [[Literature watch]] for related local heights. No general novelty claim is made.

**Next problems.** Which lower-dimensional directions over the original ring preserve the mode? Can the Liouville locus be characterized among all fixed-rank linear seeds? Can a free input at every retained coordinate give transcendence for some other mask?
