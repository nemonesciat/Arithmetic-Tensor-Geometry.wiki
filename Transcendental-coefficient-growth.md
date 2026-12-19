> This page is the wiki summary of the first of [[The three papers]]. Status of each claim, proofreading notes and open questions are on its hub, [[Paper one a ternary map with transcendental growth]].

*Arithmetic Tensor Geometry · 19 December 2026 · Research draft for independent review*

[Paper (PDF)](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/ternary-growth.pdf) · [LaTeX source](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/ternary-growth.tex) · [Lean proof](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/TernaryOrbit.lean) · [Build instructions](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/tree/main/lean)

## What the theorem says

For a prime $p$, an integer $B\ge30$ and cyclic indices $i=1,2,3$, put $s=(1,3,B)$ and

$$
Q_i=X_i(p^{s_i}X_i+p^{s_{i-1}-1}X_{i-1}).
$$

Take the minimum valuation $a_n$ of the coefficients of the three polynomials after $n$ iterations. The claim is that $L_B=\lim 2^{-n}a_n$ is transcendental. For this family, changing the prime in both the map and the measurement leaves the limit unchanged. Changing $B$ can give an algebraically independent value.

## Proof

**1. Recover the integer recurrence.** Add $s_i$ to the coefficient minimum of coordinate $i$, giving $w_i$. After dividing each coordinate by its own content power, the reduced coordinates remain algebraically independent. Indeed at each step their leading monomials in the old coordinates have exponent rows $2e_i$ or $e_i+e_{i-1}$. This matrix has nonzero determinant over the integers even if the residue characteristic divides it. Distinct products therefore have distinct leading monomials. This prevents cancellation at ties and gives

$$
w'_i=w_i+\min(w_i,w_{i-1}-1).
$$

See [[An irrational divisibility limit]] for the initial-form argument and direct checks.

**2. Locate every shortfall.** The minimum begins at 1. After three steps it is 7, with differences $(0,B,1)$ up to cyclic rotation. From $(0,b,c)$ with $b,c>0$ the minimum doubles and the differences become $(0,b-1,c+\min(c,b-1))$. At $b=0$ the next minimum is twice the old one minus 1. The phase then restarts. If $r$ is the least nonnegative integer with $2^r+r+1\ge B$, the last coordinate doubles $r$ times before adding the descending integers from $B-r-1$ through zero. Hence

$$
C(B)=2^r+\frac{(B-r)(B-r-1)}2.
$$

Start $B_0=B$, $n_0=3$ and set $B_{j+1}=C(B_j)$, $n_{j+1}=n_j+B_j+1$. Telescoping the shortfalls gives

$$
L_B=1-\sum_{j\ge0}2^{-n_j}.
$$

The bounded shift by $s$ vanishes under normalization. For 30 the complementary digits begin at 3, 34, 367 and 52883.

**3. Prove transcendence.** Since $C(B)$ grows quadratically, $n_{j+1}/n_j$ tends to infinity. Truncating at $n_j$ gives a rational of denominator dividing $2^{n_j}$ with strictly positive error at most $2^{1-n_{j+1}}$. This supplies Liouville approximations of arbitrary order.

**4. Classify relations.** Dropping the leading digit gives $L_B=7/8-2^{-(B+1)}(1-L_{C(B)})$. Thus meeting orbits yield rational affine relations. For disjoint orbits, the separation lemma in [[A family of independent transcendentals]] makes the merged digit positions grow with successive ratios tending to infinity after rational affine shifts. A polynomial relation would then vanish on all sufficiently late simultaneous truncations by clearing denominators. Each successive truncation changes one coordinate. Difference quotients force every partial derivative to vanish at the limit, contradicting minimal degree in characteristic zero. [[Several primes in one tensor]] gives simultaneous realization.

## What Lean checked

Lean 4.24.0 with the repository's pinned mathlib built the full ATG target. TernaryGrowth defines the real value as the infimum of the decreasing finite truncations. The following results have no extra mathematical hypotheses beyond their stated inputs.

| Declaration in ATG.Ternary | Scope |
|---|---|
| start, rotation, run_phase, phase_switch | Initial steps and a complete phase of the shifted integer update |
| phase_formula, first_sample | Closed phase formula and $C(30)=332$ |
| growth, large, gap | Growth bounds and gaps of arbitrarily large multiplicative size |
| numerator, bounds, isLiouville | Integer numerators, positive error and Liouville approximations |
| transcendence | Transcendence of the digit-defined value for all natural $B\ge30$ |
| phase_state, event_eq, normLimit, depthLimit | Identification of every phase and convergence from the unshifted minimum |
| exactDepth, prime_growth | Exact common divisibility of the iterated polynomial triple at every depth and transcendence of the limit for every prime |

[The polynomial proof](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/TernaryValuation.lean) tracks leading exponents modulo the prime. [The orbit proof](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/TernaryOrbit.lean) connects it to the digit theorem. The compiler reports only propext, Classical.choice and Quot.sound for prime_growth and for [ATG.Sparse.no_relation](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/TernaryIndependence.lean). The latter proves a general algebraic independence criterion given common denominators, sufficiently fast approximation and infinitely many isolated changes of each coordinate. The [formal orbit classification](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/TernaryMerge.lean) now applies it. The theorem algebraic_independence proves independence over the rationals for any finite family with pairwise disjoint forward orbits starting at 30 or above. The theorem meeting_values gives an invertible rational affine relation whenever two orbits meet. Both report only the three standard axioms. Regularity, simultaneous prime prescription and Section 6 remain paper arguments.

From the lean directory run `lake exe cache get` and `lake build ATG`. See the [review guide](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/tree/main/notes/ternary-growth) for specific questions. The separate binary problem at 2 remains open. See [[The last dyadic normal form]].

## Similar results and priority

- [DeMarco and Ghioca, Rationality of dynamical canonical height](https://arxiv.org/abs/1602.05614) use valuation itineraries to study irrational local heights over function fields. Our normalization uses the coefficient norm of a fixed lift in three homogeneous variables.
- [Li and Luo, Transcendence of Lyapunov exponent for holomorphic families of rational maps](https://arxiv.org/abs/2612.19238) prove transcendence of a logarithmic growth coefficient for a degenerating family. Their observable is a Lyapunov exponent.
- [Nishioka, Algebraic independence of Fredholm series](https://www.impan.pl/shop/publication/transaction/download/product/82567) treats geometric exponent sequences. Here successive position ratios tend to infinity.
- [Dalpizol, A note on the algebraic independence of Liouville numbers](https://doi.org/10.1017/S0004972726101403) is the closest same-base comparison found. The publisher abstract describes an equivalence of linear and algebraic independence for same-base Liouville series. The precise applicability to the sequences here needs a full-text check.

**Review request.** Check the initial forms at ties, the interleaving lemma for several starts and the scope of the same-base result. The priority question concerns the explicit integral map, orbit criterion and simultaneous prescription together. No claim of novelty is made.

**Extension.** [[Which constants can join the tensor limits]] proves independence after adjoining one fixed exponential or logarithm as in Section 6. [Claude's review of the earlier draft](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/issues/31) led to clarifications in Sections 1–3. The new extension awaits review.

**Geometry update.** [Revision 4, Appendices A–F](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/ternary-growth.pdf#page=7) studies the smooth elliptic critical cubic and the three-line case. [[What geometry controls transcendence]] gives the questions and proof status.

## Revision 5

Start at [[Why a singular critical cubic must split off a line]] for the classification and [[A period of four with a moving residue]] for a worked return with limit 8/15. The existence of transcendental growth for either reducible shape remains open.

For the standalone draft and its literature discussion see [[Paper I Transcendental coefficient growth]].
