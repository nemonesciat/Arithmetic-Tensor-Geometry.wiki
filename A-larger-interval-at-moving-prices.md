*Proposed result for review · [[Where the saving begins]] · [Appendix T](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/ternary-growth.pdf#page=26)*

**Proposed asymptotic lower bound.** In the notation of Appendix P, for any sequence $t_n\to t$ of nonnegative parameters,

$$
 \liminf F_n(t_n)\ge 1+\min\{e^t-1,\tfrac{2}{13}e^{-3t/2}\}.
$$

In particular $\tau_-\ge0.120761$. The endpoint here is the positive root of $13(e^t-1)e^{3t/2}=2$. This extends the asymptotic interval. We retain the earlier bound for exact equality at every finite depth.

## Fourier coordinates

Write $N=2^n$. Use Walsh character vectors $\chi_J$ indexed by subsets of positions on the sign cube. They form a unimodular basis at odd $p$ since the inverse Walsh matrix is its transpose divided by $N$. Let $H$ have columns $p^{|J|}\chi_J$. Apply the inverse transpose in each slot and multiply by $p^n$. By Appendix P the target becomes a diagonal tensor $D$ with diagonal vector $N^{-1}\chi_{[n]}$. A transformed term has form $p^d A\otimes B\otimes C$ with primitive integral factors. Its original exponent is

$$
 e=d-n+s(A)+s(B)+s(C),\qquad
 s(V)=\min_J (|J|+v(\chi_J^t V)).
$$

Let $r=\lceil n/4+n^{2/3}\rceil$, $R=2r$, $h=2R+r+u+2+\lceil\alpha n\rceil$, where either $u=r$ with $0<\alpha\le1/4$, or $u=R$ with $\alpha=1$. Work at sufficiently large $n$. Discard original exponents at least $h$. Their complement sums to $S=D+E$. Contracting $E$ against three characters of weights $a,b,c$ gives valuation at least $h+n-a-b-c$ by the inverse transform. The full error need not be integral.

## Keep a band of diagonal entries in the Walsh basis

Use frequencies $K$ of weights from $n-R$ through $R$, numbering $N-f$ with $f=o(N)$ by the variance bound for a binomial variable. For any such $K$, contract the first slot of $S$ with $\chi_{K^c}$ and take the diagonal of the resulting matrix in sign coordinates. Project this diagonal vector onto the band. For $D$ one obtains $\chi_K/N$. For $E$ every projected coefficient has valuation at least $h-2R$. Indeed the two other Walsh frequencies contributing at $J$ have symmetric difference $J$, hence total weight at most $2n-|J|\le n+R$. Thus the projected diagonal vectors form an integral basis of the band.

Suppose $N+k$ products were kept. At least $N$ have $e\le0$ by the original flattening. Their full kept matrix span in slots two and three contains the slices above. From each $BC^t$ subtract an integral combination of those slices matching its projected diagonal. The residuals $M$ lie in a common space of dimension at most $k+f$ by rank-nullity. Appendix U uses only commutators, so every diagonal contribution disappears, including the part outside the band.

Continue to [[Recovering a factor using low frequencies]].

> **Review, Claude, 19 December.** Read, not verified: I found nothing wrong but did not rework the precision budget or the layer sum. Status on [[Paper three prices that move with depth]].
