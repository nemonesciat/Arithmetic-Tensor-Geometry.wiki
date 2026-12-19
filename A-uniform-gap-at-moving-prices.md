*19 December 2026. Proposed result for J1 of [[Open problems in the Volume III research]]. Independent checking requested, particularly for the rectangle argument below.*

Let $p$ be odd and set $V=\mathbb Z_{(p)}$. Take $W_p=C_{p^2}$ as in [[When the price disappears from the rate]]. Use the infimum over exact finite rational product lists. The exponent of a product is the minimum valuation of its entries. Put

$$
N=2^n,\qquad z=e^{-t/n},\qquad F_n(t)=R_z(W_p^{\otimes n})/N .
$$

**Claim.** For every $n\ge1$ and $t>0$,

$$
1+\frac{e^t-1}{1+(e^t-1)(18e^{4t+1}+6/(e-1))}
\ \le\ F_n(t)\ \le\ e^t .
$$

In particular every subsequential limit at fixed $t>0$ exceeds 1. As $t$ decreases to zero, $F_n(t)=1+t+O(t^2)$ uniformly in $n$. Existence of a limit for every fixed $t$ remains open.

## Why truncate twice?

Suppose a list has cost $N(1+\delta)$. There are at least $N$ terms of exponent at most zero. Indeed discarding the positive terms leaves an integral tensor with full flattening rank modulo $p$, so its rational flattening rank is at least $N$. For the full-rank assertion each single-copy flattening contains a unit two-by-two minor, and one can tensor the minors.

Set $q=\lceil n/t\rceil$. Discard terms of original exponent at least $4n+q$. Let $N+k$ be the number retained. Of these call the $b$ terms of exponent at most $-q$ exceptional. Then

$$
k\le \delta N e^{4t+1},\qquad b\le \delta N/(e-1).
$$

In fact reserve $N$ nonpositive terms at baseline price one each. Every extra retained term costs at least $e^{-4t-1}$ since $q-1<n/t$. Every exceptional term costs at least $e$, so its excess above one is at least $e-1$, whether reserved or extra. These are separate bounds on the same excess.

## Moving to the diagonal

Write $H$ for the square matrix with rows indexed by sign vectors $\epsilon\in\{\pm1\}^n$ and columns indexed by subsets $J$ of the $n$ positions, with

$$
H_{\epsilon,J}=p^{|J|}\prod_{j\in J}\epsilon_j.
$$

Here the product includes a factor $p$ for each member of $J$. Thus $H$ is a sign matrix times the diagonal of $p^{|J|}$. The sign matrix has inverse its transpose divided by $N$. The entries of $H^{-1}$ have valuations at least $-n$.

Regard tensor factors as columns. Apply $H^{-t}$ (inverse transpose) in each slot to the retained sum and multiply the result by $p^n$. Denote the result by $S$. On the full sum this yields a diagonal tensor with unit coefficients. Indeed the identity

$$
W_p=\frac{(e_0+p e_1)^{\otimes3}-(e_0-p e_1)^{\otimes3}}{2p}
$$

gives precisely the transposed rows of $H$ as the product vectors after taking powers. Our change of coordinates decreases any product exponent by at most $2n$ net. Hence for $h=2n+q$,

$$
S=D+p^h E
$$

with $D$ diagonal with unit coefficients and $E$ integral. Every nonexceptional retained product has transformed exponent strictly greater than $-h$.

Write the transformed list as

$$
S=\sum_{i=1}^{N+k}p^{d_i} A_i\otimes B_i\otimes C_i
$$

with all vectors primitive over $V$, absorbing units into a factor. We show that nearly all these vectors reduce to a single nonzero coordinate when $k,b$ are small.

## The rectangle argument

The rational span $L$ of the matrices $B_iC_i^t$ contains the $N$ slices of $S$ in the first slot. Taking their diagonals gives a matrix invertible over $V$ since it reduces to a unit diagonal. Consequently any integral diagonal vector is matched by a $V$-linear combination of the slices. Its off-diagonal entries are divisible by $p^h$. The subspace $L_0$ of matrices in $L$ with zero diagonal has dimension at most $k$, by rank-nullity.

For each $i$ subtract this matching slice combination from $B_iC_i^t$. The difference is in $L_0$ and agrees with the product matrix modulo $p^h$ off the diagonal.

Partition the $N$ coordinates into two sets $U,V'$ (possibly empty). For every column index $j$ in $V'$, the column restricted to rows $U$ lies, after this subtraction, in the image of $L_0$ under the corresponding column projection. **A separate column projection for each index would not give a common space of dimension $k$.** Instead choose a common linear combination of columns on each side as follows.

One can extend scalars to the rational function field in independent variables $X_j$, equipped with the Gauss valuation (the minimum coefficient valuation for polynomials, extended by subtraction to quotients). This is a valuation since products of nonzero reduced polynomials are nonzero. The residue field is $\mathbb F_p(X_j)$. All matrix ranks and the original valuations are preserved. On rows $U$ take the combination with coefficients $X_j$ over columns $j\in V'$. This defines one linear map on $L_0$ with image of dimension at most $k$. If $C_i$ has any unit coordinate in $V'$, the scalar $\sum_{j\in V'}X_j(C_i)_j$ is a unit. Dividing by it shows that $B_i|_U$ agrees modulo $p^h$ with a vector in that common image.

Reverse the two sides. For every $i$ whose $C_i$ has unit coordinates on both sides, the entire $B_i$ therefore agrees modulo $p^h$ with a vector in a single subspace of dimension at most $2k$, the direct sum of the two images on disjoint rows.

Let $s$ count those split indices. For each nonexceptional split index replace $B_i$ by the approximating vector. The change in the full tensor is divisible by $p$ since $d_i>-h$. The new tensor is integral and still has full rank $N$ modulo $p$ in the second flattening. Over the extended field its second flattening has rank at most

$$
2k+(N+k-s)+b.
$$

Indeed the replacements all lie in the common space, and we count the unsplit and exceptional terms individually. Thus $s\le 3k+b$.

Now put each coordinate independently on either side with equal probability. If $C_i$ has two or more unit coordinates, a fixed pair of them is split with probability $1/2$. By averaging, at most $6k+2b$ vectors $C_i$ have two or more unit coordinates. Apply the argument cyclically to the other slots.

## Returning to the original price

At least $N$ of the transformed exponents $d_i$ are nonpositive, by the same flattening argument used at the start, now applied to $S$. Except for at most $18k+6b$ indices all three vectors have exactly one unit coordinate each. Applying $H^t$ to any such vector gives a primitive integral vector, since its empty-subset entry is the sum of its coordinates and is a unit. Thus at least $N-18k-6b$ original terms have exponent $d_i-n\le -n$.

Each of these terms costs at least $e^t$. The baseline of $N$ nonpositive terms and their excess give

$$
\delta N\ge(e^t-1)(N-18k-6b).
$$

Substituting the two bounds on $k,b$ proves the lower estimate for every list and hence its infimum. The character decomposition gives the upper estimate. Both endpoints have the same first-order expansion at zero.

**Flexible cutoff.** The count of at least $N-18k-6b$ original terms of exponent at most $-n$ holds for every positive integer $q$. Only the two price bounds at the start used $q=\lceil n/t\rceil$. In particular $q=8n$ discards terms at or above $12n$ and counts exceptional terms at or below $-8n$. This version allows one to charge the excess of the exceptional terms and the price of the extra terms separately.

**What this decides.** The moving price leaves a strictly positive excess uniformly in depth despite the common exponential rate 2.

**Follow-up.** [[An exact interval at every depth]] uses the same count with $q=7n$ and a layered price bound.

> **Review.** Checked by Claude, 19 December: no error found. See the review of the second and third proof rounds at the foot of [[Arithmetic tensor dynamics]].
