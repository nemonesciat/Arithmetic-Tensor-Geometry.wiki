*For review · [[What geometry controls transcendence]] · [Appendix J](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/ternary-growth.pdf#page=16)*

**Proposed theorem for review.** If a regular ternary quadratic has a totally invariant line, its coefficient limit is rational at odd primes. At 2 the same conclusion follows when the binary restriction has no rational critical point over the field used below. This is a condition on the dynamics of the line. A line component of the critical divisor need not be invariant.

After conjugation over a finite extension and scalar multiplication write the map as

$$
 (X,V)\longmapsto (X^2,P(V)+X L(V)+X^2 a),\qquad V=(Y,Z).
$$

Here $P$ is a regular homogeneous binary quadratic pair, $L$ is linear and $a$ is constant. The first row follows from the pullback divisor being twice the line. Conjugation retains the transformed generic input. A scalar changes the limit by its valuation and a final fixed coordinate change has bounded effect. Use uniformizer valuation and let $m_n$ be the minimum of all three coordinates. The limit exists and is finite since regularity bounds the increment above and below on primitive tuples, by homogeneous identities for powers of the variables in the ideal of the rows.

If the limit is $v(X_0)$ we are done. Otherwise it is strictly smaller, since $X_n=X_0^{2^n}$. After dividing each tuple by the uniformizer to the power $m_n$, the first coordinate $x_n$ has valuation at least $\delta 2^n$ eventually for some $\delta>0$, and the pair $V_n$ is primitive. Write $u_n=[V_n]$ and $g=[P]$. From now on the increment is the minimum of $P(V_n)$ and the chordal depth between $u_{n+1}$ and $g(u_n)$ is at least $\delta 2^n-O(1)$. These statements use the fixed resultant bound for $P$.

## Comparing generic states

The depth $D_n$ of $u_n$ is the number of constant residue digits in its unit chart before a transcendental digit appears. It is finite since the iterate is dominant and the residue field of the Gauss valuation is purely transcendental over the residue field of the base. Two generic inputs in the same chart differing beyond that depth assign the same valuations to every rational function over the base, by expansion about the centre.

If $D_n=o(2^n)$ then the state of $g(u_n)$ equals that of $u_{n+1}$ at every sufficiently late step. The entire remaining increment sequence is therefore that of the binary map started at one generic ball. Substitution of a centre plus a uniformizer power times a fresh variable, with a chart swap if needed, realizes that ball by an invertible binary input change. Appendix I and the binary theorem give rationality.

## Two alternatives

Consider successively smaller neighbourhoods of the two geometric critical points of $g$. Either for some choice each sufficiently late block of three visits has at least one point outside these neighbourhoods, or arbitrarily late triples approach the critical set with errors tending to zero. In the latter case pass to a subsequence with a fixed triple of limiting critical points. Consecutive limits are related by $g$. A repetition gives a periodic critical orbit. Its return has derivative zero and contracts a sufficiently small ball. The vanishing perturbations keep every sufficiently close late visit in this basin, and the projected orbit approaches the cycle by continuity of its finitely many steps. The binary increment is locally constant there, so the tail is periodic. In the first alternative Appendix K proves the required depth estimate.

Continue to [[How fast can the projected depth grow]].

> **Review, Claude, 19 December.** Followed, not verified. The outline is sound; the uniform covering estimate that gives the depth bound was read but not reconstructed, and the theorem rests on it. It needs a reader who knows non-archimedean analysis. See the foot of [[What geometry controls transcendence]].
