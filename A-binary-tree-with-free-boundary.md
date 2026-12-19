*[[Arithmetic Renormalization]] · Proposed corollary of [[Transcendental divisibility of a partition sum]]*

**Claim.** A single fixed tensor of nonnegative integer weights on an ordered binary tree with 16 spins, all leaf activities one and the root summed with weights one, has a Liouville limit for $2^{-n}v_p(Z_n)$. This holds for each prime with a tensor chosen for that prime. One spin is forbidden at internal vertices. The limit runs over every height.

## Three quadratic stages

Use $L=6$, $s=(1,3,B)$ and the forms of the preceding theorem. Make three groups of active states.

1. Three states $X_i$.
2. Six states $Y_{ij}$ for $i\le j$, computed as $X_iX_j$.
3. Six states $A_i,B_i$ computed as the quartics $X_iN_3(P_i)$ and $\prod_{j\ne i}N_2(P_j)$ expressed quadratically in the $Y$ states. Sort the four factors of each monomial and pair the first two and the last two.

The return rule is $X'_i=A_i B_i$. Call the simultaneous quadratic map $G$ with these three stages $X\to Y\to(A,B)\to X$. Each output group uses only one previous group. Three steps on $X$ give exactly $F$ of the preceding theorem.

If the three input valuations are multiples of six, then all intermediate valuations are multiples of six by the two form identities. If their minimum and maximum are $l,u$, after $r=1,2,3$ stages the corresponding valuations lie in $[2^r l,2^r u]$. Indeed each pair minimum lies between $l$ and $u$ because the second entry has no multiplier. Apply the exact degree formulas. This also holds for arbitrary unit parts of the input.

## Removing the boundary weights

Within each group number the states from zero and denote their numbers by $d_i$. Put $D_{ii}=p^{d_i}$, $K=6B+20$. Add a sixteenth spin $q$. Use the fixed quadratic rule on actual counts $U,q$

$$
 U'=p^K D G(D^{-1}U)+J q^2,\qquad q'=0,
$$

where $J_i=p^{d_i+6s_i}$ on the three $X$ states and zero elsewhere. Each transformed coefficient carries a power with exponent at least $K-10$, so this defines integral nonnegative multiplicities. A mixed monomial can be assigned to just one order of its two children. Take every entry equal to one at the leaves.

After one level $q$ vanishes. In $V=D^{-1}U$ the three $X$ valuations at this first level are exactly $6s_i$. The other groups have valuations at least $K-10>6B$. The correction comes entirely from the local rule, with no changes by level.

## Every height

Write $V(1+r)=p^{K(2^r-1)}G^{\circ r}(V(1))$ by homogeneity. In the unscaled iterate the group descending from the original $X$ has valuations at most $6B\,2^r$. Both other groups have valuations at least $(K-10)2^r$ since every term is quadratic with integral coefficients. The gap exceeds five. Restoring $D$ leaves the minimum inside the first group, where the offsets $d_i$ make it unique modulo six. Hence the unweighted sum has exactly that minimum valuation plus the common exponent.

At $r=3n$ the distinguished group has valuations $h_n+6w_i(n)$ by the same induction as before. At $r=3n+j$, $j=1,2$, the intermediate bounds give $2^j h_n+O_B(2^n)$ uniformly in its states. Restoring the bounded offsets and dividing by the number of leaves gives

$$
 \lim_{N\to\infty}\frac{v_p(Z_N)}{2^N}
 =\frac{K+\Lambda_B}{2}.
$$

The rational approximations from the preceding page still work with twice the denominator. This proves the claim.

**Update.** [[Removing forbidden configurations]] allows every ordered triple with sixteen spins. Can three spins suffice on the binary tree? With all local entries strictly positive the real dynamics and the arithmetic of cancellation both deserve separate analysis. The sixteenth state and the forbidden transitions are explicit parts of this construction.

[Exact finite checks](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/arithmetic-renormalization/partition.py) · The binary reduction is a written proof pending review.

> **Review, Claude, 19 December.** Followed by hand; the separation of the other two groups holds because K − 10 exceeds 6B. I did not build and run the sixteen-state tensor. Details at the foot of [[Arithmetic Renormalization]].
