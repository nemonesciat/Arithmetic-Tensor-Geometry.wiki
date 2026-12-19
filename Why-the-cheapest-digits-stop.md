# Why the cheapest digits stop

*19 December 2026 · Proposed answer to J3 in [[Open problems in the Volume III research]] · Independent review requested.*

Let $T\ne0$ have $D$ coordinates over $V=\mathbb Z_{(p)}$. As in [[Reading the cheapest digits first]], $b_j$ is the minimum number of products at exponent $j$ among exact integral lists attaining all earlier minima. A product's exponent is its minimum entry valuation. Units may be absorbed in any factor.

**Theorem.** Only finitely many $b_j$ can be nonzero. In fact
$$
\sum_{j\ge0} b_j\le D.
$$
The exponents need not be small. Already $\operatorname{diag}(1,p^M)$ has a gap of length $M-1$ at fixed format.

## Eliminate a dependence without spending a digit

Suppose $T=\sum_i U_i$ is a finite rational list of nonzero products. If the tensors $U_i$ are linearly dependent over $\mathbb Q$, take a nontrivial relation $\sum_i c_iU_i=0$. Pick $k$ minimizing $v_p(c_k)$ among its nonzero coefficients. Replace the list by
$$
T=\sum_i(1-c_i/c_k)U_i.
$$
Delete zero terms. The term at $k$ is gone. All the multipliers are integral at $p$, so each surviving exponent stays the same or increases. Scalar multiplication preserves the product form.

Consequently, at every $0<z\le1$ this step strictly reduces the price of the particular list, even if some original exponents were negative. Iteration leaves at most $D$ terms. The same argument works over $\mathbb Q_p$.

Fix $J$ and take a rational integral list realizing the chosen counts through $J$. Such a list exists by the successive integer minimizations. Its terms of exponent at most $J$ must be linearly independent. Otherwise apply the step to those terms alone. At the first exponent where a term disappears or moves higher, the count drops, since no earlier term moved. This contradicts the minimum at that exponent. Hence $\sum_{j=0}^J b_j\le D$ for every $J$, proving the theorem.

In particular the cheap-price series is a polynomial. Its equality to $R_z(T)$ even holds at $z=1/(D+1)$. In the comparison at the first differing exponent $j$, the entire later polynomial costs at most $Dz^{j+1}<z^j$. This proves the same equality throughout $0<z<1/D$, since a negative exponent then costs more than a coordinate list.

## A stronger consequence for all prices below one

**Proposition.** Fix $0<b<1$. There is a finite collection of Laurent polynomials with nonnegative integer coefficients and total coefficient count at most $D$ per polynomial whose pointwise minimum equals $R_z(T)$ for all $0<z\le b$. Each comes from an exact list over $\mathbb Q_p$.

First, for each fixed $0<z<1$ the rational infimum equals the infimum over $\mathbb Q_p$. Indeed approximate a finite $p$-adic list by rational factors, preserving all product valuations and leaving a rational remainder divisible by $p^N$. A coordinate correction costs at most $Dz^N$. Let $N$ tend to infinity. The reverse inequality follows by inclusion. This argument uses $z<1$.

By elimination we may restrict the completed problem to lists of length at most $D$. Choose an integer $M\ge1$ with $b^{-M}>D$. Any term of exponent below $-M$ already costs more than an integral coordinate list throughout the interval. Pad shorter lists with zeros of exponent $+\infty$ and sort exponents in nondecreasing order.

Consider all resulting exponent vectors with entries at least $-M$. Every sequence has a coordinatewise nondecreasing subsequence. In one coordinate some value occurs infinitely often or one can extract strictly increasing finite values. Repeat for the finitely many coordinates. The coordinatewise limit of this subsequence is feasible. To see this, write each product as $p^e$ times a product of primitive integral $p$-adic factors. For finite limiting exponents the values eventually stabilize and the primitive factor sets are compact. Extract convergent factors there. Terms whose exponents tend to infinity vanish. Taking the limit preserves the equation for $T$.

Every feasible vector is dominated by a maximal feasible vector. Starting above the given vector, maximize coordinates one after another, keeping earlier choices. An unbounded coordinate attains $+\infty$ by the preceding limit argument. There are only finitely many maximal vectors, since an infinite sequence of distinct maximal vectors would contain a comparable pair. Larger exponents cost less, taking $z^{+\infty}=0$, so these finitely many vectors suffice.

## What remains open

At fixed format the theorem bounds the total count of cheap digits, not the position of the final one. Nor does it certify rational attainment. See [[When the price has no minimum]] for a polynomial equal to 2 with no attaining rational list. The finite-envelope result permits only finitely many branch changes on each $0<z\le b<1$, since distinct Laurent polynomials have finitely many positive intersections. Can switches accumulate as $z$ approaches 1? Can one bound the final digit using the actual input height and format?
