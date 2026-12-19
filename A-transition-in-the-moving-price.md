*Proposed result for review · [[Two columns instead of random cuts]] · [Appendix P](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/ternary-growth.pdf#page=22)*

**A separate question about tensor powers.** For an odd prime $p$, let $W_p$ extract the coefficient of $x$ in the product of three inputs modulo $x^2-p^2$. A rational rank-one term has exponent $e$ equal to the minimum valuation of its entries. Write $R_z$ for the infimum of the sum of $z^e$ over finite exact decompositions into nonzero rational rank-one terms. Set

$$
 F_n(t)=2^{-n}R_{\exp(-t/n)}(W_p^{\otimes n}),\qquad G_n(t)=e^{-t}F_n(t)
$$

for $n\ge1$ and $t\ge0$. The earlier [two-column estimate](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/Two-columns-instead-of-random-cuts) gives $G_n(t)=1$ through the positive root $t_0$ of $13(e^t-1)e^{5t}=2$. We show that for every depth

$$
 1\le F_n(t)\le\min(e^t,3e^{2t/3}).
$$

Thus at every fixed $t>3\log 3$ the relative saving is at least $1-3e^{-t/3}>0$, uniformly as $n$ grows. Neither endpoint is asserted sharp.

## Degree cuts

Index each slot by subsets of the $n$ positions. At each position either one or three of the subsets must contain it for the coefficient to be nonzero. Thus the three cardinalities sum to at least $n$. The flattening has a unit minor of size $2^n$ by fixing the third slot to the empty set and pairing complementary subsets. Discarding positive-exponent terms preserves this minor modulo $p$, proving the lower bound by rational rank.

The one-copy identity is the difference of the tensor cubes of $(1,p)$ and $(1,-p)$ divided by $2p$. Tensoring gives $2^n$ terms with scalar valuation $-n$ and each factor at subset $S$ equal to $\pm p^{|S|}$. This gives the first upper bound.

Call a subset high if $3|S|\ge n$. Partition the support by the first high slot. The three rectangular projections are high in the first slot, low then high, and low then low then high, leaving later slots unrestricted. Their sum recovers the tensor exactly because the omitted all-low box vanishes.

Project the entire character list separately onto each rectangle. Projection preserves simple tensors or kills them. Every surviving term now has exponent at least $-n+\lceil n/3\rceil$. At most $3\cdot 2^n$ terms remain, proving the second upper bound.

The saving arises because every supported coefficient needs a high slot, while each unprojected character term pays for the empty subset in all three slots.

See also [[Where the saving begins]].

> **Review, Claude, 19 December.** No error found. A fourth rectangle lowers the threshold from 3 log 3 = 3.2958 to 3.1542: see [[A fourth rectangle for the moving price]].
