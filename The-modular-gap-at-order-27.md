# The modular gap at order 27

*[[Finite groups as tensors]] · Research draft for review*

For $U=UT_3(\mathbb F_3)$ over characteristic three we obtain

$$
\theta(3)^3\le\widetilde Q(T_U)\le
(1+t+t^2)^2(1+t^2+t^4)t^{-8/3}\quad(0<t<1).
$$

At $t=0.7$ this brackets the answer between approximately 20.91290 and 21.47986. The lower endpoint is exactly the elementary abelian answer. **Strict separation remains undecided.** See [[Group tensors in the asymptotic spectrum]] for the cyclic matching input and slice argument. For context see [Sawin on nonabelian matchings](https://arxiv.org/abs/1702.00905).

## Lower bound by lifting a matching

Use a tri-colored matching in the quotient $(U/Z)^n$ and independently another in the center $Z^n$. Choose lifts of each matched quotient triple and correct its third lift by a central element to make the product one. Multiply the three lifts by the entries of each matched central triple. Any product equal to one has matching quotient indices, then matching central indices by centrality. Inverting the output label gives a diagonal restriction. Apply the cyclic constructions to the two quotient coordinates and the central coordinate.

## Upper bound by a weighted basis

Choose generators $x,y,z$ of order three with $z$ central and $yx=xyz$. Write $X=x-1,Y=y-1,Z=z-1$. The ordered products $X^aY^bZ^c$ for digits zero through two form a basis by a triangular change from normal forms. Each generator cubes to zero in these shifted coordinates. The exchange rule is

$$
YX=XY+Z+XZ+YZ+XYZ.
$$

Give the letters weights one, one and two respectively. Exchanging adjacent out-of-order letters never decreases weight. Central letters move freely and each exchange reduces the inversion count of the remaining noncentral letters. Thus every nonzero structure coefficient has output weight at least the sum of input weights.

Reverse the output weights by subtracting from eight. In $n$ copies at least one of the three indices weighs at most $8n/3$. Counting light indices by the generating polynomial above and covering by slices proves the bound after taking roots. The loss relative to three independent digit weights occurs at the term $Z$ in the exchange rule.

**Next test.** Determine whether the leading product with relation $YX=XY+Z$ admits larger diagonal restrictions than the commutative digit construction. The upper bound alone gives no such witness.
