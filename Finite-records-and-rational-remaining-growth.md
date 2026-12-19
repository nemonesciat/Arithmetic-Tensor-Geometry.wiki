*[[Paper II Critical geometry and finite tests]] · Proposed proof for review*

A regular ternary quadratic is a triple $Q$ of homogeneous quadratics over $\mathbb Z_p$ with no common projective zero in characteristic zero over an algebraic closure. Let $a_n$ be the least valuation of any coefficient of its $n$th iterate, starting with the identity. Normalize $v(p)=1$. Write $Y_n=p^{-a_n}Q^{\circ n}$ and $e_n=a_{n+1}-2a_n$. The critical cubic is the determinant of the derivative in the input plane, considered geometrically in characteristic zero.

There is an integer $C$ with $0\le e_n\le C$. Indeed powers of the variables belong to the ideal of the rows over the fraction field by regularity and the Nullstellensatz. Clear denominators by $p^C$ and substitute a primitive tuple. Some coordinate has unit Gauss norm, so the output minimum is at most $C$. Hence

$$
 L=\lim 2^{-n}a_n,\qquad R_n=2^nL-a_n=\sum_{j\ge0}2^{-j-1}e_{n+j}\in[0,C].
$$

Think of $R_n$ as the remaining growth from the primitive input $Y_n$. Our working conjecture is that $L$ is rational whenever the critical cubic is singular. This is stronger than the assertion that transcendence requires smoothness.

## A precise bounded-degree question

For positive integers $D,H$, record which homogeneous polynomials over $\mathbb Z/p^H$ of degree at most $D$ vanish identically after substituting $Y_n$ modulo $p^H$. These are polynomial identities, not pointwise tests on a finite set. Call this finite record $S_n(D,H)$. It includes tests modulo smaller powers by multiplying the polynomial by powers of $p$.

**Theorem 1.** For each fixed regular map and prime the following conditions are equivalent.

1. The limit $L$ is rational.
2. The remaining growth values $R_n$ form a finite set.
3. For some finite $D,H$ there is a single function of $S_n(D,H)$ alone giving $R_n$ at every depth.

The function may depend on the map and prime. Neither the depth nor the already accumulated minimum is supplied to it. No deterministic update of the entire record is required. A test for rationality that presupposes a denominator bound is not yet an algorithm for finding one.

## Proof and limits of the criterion

If $L=A/B$ with integer $B>0$, every $R_n$ is a multiple of $1/B$ in $[0,C]$. Conversely a repeated value $R_i=R_j$ with $i<j$ gives

$$
 L=(a_j-a_i)/(2^j-2^i).
$$

A finite record has finite range. It remains to see why finitely many remaining values can be distinguished by finite records.

Choose $k\ge1$ so that $C/2^k$ is smaller than the least separation of distinct values. For a singleton any $k$ works. The integer

$$
 b_n=a_{n+k}-2^k a_n=\min v(\text{coefficients of }Q^{\circ k}(Y_n))
$$

lies between zero and $C(2^k-1)$. It is determined by the record with $D=2^k$ and $H=C(2^k-1)+1$, testing the three rows modulo successive powers. Since $2^kR_n=b_n+R_{n+k}$, equal records place the two values in the same interval of length $C/2^k$, proving equality. This proves Theorem 1. If a denominator $B$ is given it suffices to take $2^k>BC$.

## Why this formulation matters

A finite number of possible remaining values does not assert periodicity of the increments. The update $R_{n+1}=2R_n-e_n$ can have several allowable integer labels at one value. For instance, for any sequence $u_n$ of zeros and ones, use abstract remaining values $1+u_n$ and increments $1+2u_n-u_{n+1}$. These are bounded nonnegative increments with rational initial value even for a nonperiodic sequence. This example concerns the recurrence alone.

A stronger sufficient test would propagate records deterministically and read each increment from the state. A finite state would then recur and force periodicity. The lattice certificates below take another route. They bound the error in cumulative valuation while a reduced orbit certifies that this error stays bounded.

**Open problem.** In the singular case, prove directly that equal bounded records imply equal remaining growth, or give a counterexample. The proof above supplies no a priori separation without a rationality argument. One possible route is to prove that every failure of a lattice enclosure can be resolved by adding relations of bounded degree and precision with only finitely many resulting states.

See [[Two bounds that cannot be required]].
