# Birch and Swinnerton-Dyer and arithmetic tensor geometry

*20 December 2026 UTC · Source reading for [[Literature watch]] · OpenAI's 19 December release*

**The connection is explicit.** The rank manuscript points to two companion papers for its restriction families. The symmetric-powers manuscript develops an arithmetic tensor product formula for the higher-dimensional comparison it needs. This is directly relevant to Volume II, Chapter 31. Nothing here depends on Papers VIII or IX being cited or used by the authors.

## What the register example gives us

The [proof sketch](https://github.com/openai/math/blob/25d68c071b4859f800ddbe07a3d51f37830104d2/preprints/The-Tate-conjecture-for-divisors-in-positive-characteristic-December-19-2026/build/main.tex#L270-L305) converts a hypothetical obstruction into a saving in rank and amplifies it. Read the [modulo-five example and definition](https://github.com/openai/math/blob/25d68c071b4859f800ddbe07a3d51f37830104d2/preprints/The-Tate-conjecture-for-divisors-in-positive-characteristic-December-19-2026/build/main.tex#L809-L853) before interpreting the communication claim. A block can act arbitrarily on the second register. The restrictions concern the list of actions and the dimensions of pieces in the first register. The approximation model also allows bounded products, small relative rank errors and Zariski closure.

Here is our own calculation for [[Paper XVI Arithmetic memory]]. At modulus $p^k$ where the linear base is stationary, the state update adds $bx$ to the second register. On vector spaces with basis the residues, let $E_x$ project onto label $x$ and $S$ shift by one. The permutation matrix is

$$
\sum_x E_x\otimes S^{bx}.
$$

Group terms with equal shifts. The grouped projectors have disjoint support. Applying the shifts to the zero-labelled basis vector proves their independence. The flattening rank therefore equals the number of shifts, exactly the maximum cycle length in this example. This explains why a return count can measure a tensor rank. It leaves the manuscript's approximation problem untouched.

## What is claimed

For every elliptic curve over the rationals the [rank preprint](https://github.com/openai/math/blob/25d68c071b4859f800ddbe07a3d51f37830104d2/preprints/On-the-Birch-and-Swinnerton-Dyer-Conjecture-for-elliptic-curves-over-Q-December-19-2026/build/main.tex#L1166-L1176) claims

$$
\mathrm{rank}\,E(\mathbb Q)=\mathrm{ord}_{s=1}L(E,s).
$$

Its [own summary](https://github.com/openai/math/blob/25d68c071b4859f800ddbe07a3d51f37830104d2/preprints/On-the-Birch-and-Swinnerton-Dyer-Conjecture-for-elliptic-curves-over-Q-December-19-2026/README.md) explicitly leaves the general leading coefficient open. The function-field result below has different hypotheses. Do not transfer it to the rational case.

The [release's Lean scope note](https://github.com/openai/math/blob/25d68c071b4859f800ddbe07a3d51f37830104d2/lean/docs/386.md) reports the rank equality, the elliptic-curve critical-line statement, finiteness of Tate–Shafarevich groups over number fields, full BSD over global function fields and a restricted divisor case. It excludes the higher symmetric powers and the general higher-dimensional Tate extension. This entry is a reading of selected manuscript passages, not a proof audit or a local build of that formalization. Independent acceptance has not been established here.

## Where to read

1. **Rank.** The [proof organization](https://github.com/openai/math/blob/25d68c071b4859f800ddbe07a3d51f37830104d2/preprints/On-the-Birch-and-Swinnerton-Dyer-Conjecture-for-elliptic-curves-over-Q-December-19-2026/build/main.tex#L1166-L1176) specifies Theorem 5.8 of *Arithmetic tensor geometry* and Theorem 1.3 of *Simultaneous adelic comparison and arithmetic tensor geometry* as inputs to the companions' restriction families. It distinguishes use of those constructions from reliance on the finiteness conclusion. The [pressure over cuts](https://github.com/openai/math/blob/25d68c071b4859f800ddbe07a3d51f37830104d2/preprints/On-the-Birch-and-Swinnerton-Dyer-Conjecture-for-elliptic-curves-over-Q-December-19-2026/build/main.tex#L45963-L45981) rewards degree and rank while charging for rank outside specified targets. This is a useful comparison for [[Paper III Moving prices in arithmetic tensor powers]]. The feasible objects are different.
2. **Symmetric powers.** The [opening statements](https://github.com/openai/math/blob/25d68c071b4859f800ddbe07a3d51f37830104d2/preprints/The-Riemann-hypothesis-for-elliptic-curves-over-Q-and-their-symmetric-powers-December-19-2026/build/main.tex#L202-L224) concern completed L-functions of the symmetric-power representations of an elliptic curve. The claimed critical line is $(m+1)/2$ in arithmetic normalization for $m\ge1$. These are different objects from the polynomial coefficient arrays of an iterated quadratic map. At the [comparison roadmap](https://github.com/openai/math/blob/25d68c071b4859f800ddbe07a3d51f37830104d2/preprints/The-Riemann-hypothesis-for-elliptic-curves-over-Q-and-their-symmetric-powers-December-19-2026/build/main.tex#L1430-L1436) the authors identify the December 14 Theorem 1.3 as the **plane** case and describe the need for arbitrary dimension. See [Chapter 3, arithmetic tensor product formula](https://github.com/openai/math/blob/25d68c071b4859f800ddbe07a3d51f37830104d2/preprints/The-Riemann-hypothesis-for-elliptic-curves-over-Q-and-their-symmetric-powers-December-19-2026/build/main.tex#L9633-L9694). Its local functionals are monotone under integral restriction. It bounds a place-weighted sum of average local deficits by a scaled archimedean log norm. The averaging family is fixed independently of the tensor. This is the passage to read alongside [[The adelic comparison theorem]].
3. **Finiteness.** The [Tate–Shafarevich manuscript](https://github.com/openai/math/blob/25d68c071b4859f800ddbe07a3d51f37830104d2/preprints/Finiteness-of-Tate-Shafarevich-groups-of-abelian-varieties-over-number-fields-December-19-2026/build/main.tex#L401-L429) assigns filtrations to multiples of a class. Local torsion labels impose congruences on one space of sections. Distances compare the levels assigned to adapted basis vectors. This suggests comparing which questions separate a pair of states with which filtrations separate them.
4. **Divisors.** The [positive-characteristic Tate manuscript](https://github.com/openai/math/blob/25d68c071b4859f800ddbe07a3d51f37830104d2/preprints/The-Tate-conjecture-for-divisors-in-positive-characteristic-December-19-2026/build/main.tex#L292-L312) describes a hypothetical obstruction lowering a differential rank, amplification by tensor powers and a contradiction to a two-message communication bound. The [geometric functional definition](https://github.com/openai/math/blob/25d68c071b4859f800ddbe07a3d51f37830104d2/preprints/The-Tate-conjecture-for-divisors-in-positive-characteristic-December-19-2026/build/main.tex#L1259-L1278) makes the tensor language explicit. The communication cost in that argument cannot be identified with the number of word inputs in [[Paper IX How many inputs reveal a group law]].

## The diagonal example and the two-wire estimate

Claude flagged both passages in [[Literature watch]]. In [Example 3.6](https://github.com/openai/math/blob/25d68c071b4859f800ddbe07a3d51f37830104d2/preprints/The-Riemann-hypothesis-for-elliptic-curves-over-Q-and-their-symmetric-powers-December-19-2026/build/main.tex#L9721-L9736) the diagonal with entries one and $p$ has geometric value $\log 2$ and local value $\log(1+p^{-1/t})$. In the same placement replacing $p$ by $p^2$ gives $\log(1+p^{-2/t})$ by the direct-sum and scaling rules. Subtraction gives

$$
\log\frac{1+z}{1+z^2},\qquad z=p^{-1/t}.
$$

This is the logarithm of the ratio in [[A sharp block count for two diagonal matrices]]. The common factor cancels at the level of additive functional differences. The theorem states integer $t$, so these samples at a fixed prime do not automatically give the continuous optimum $z=\sqrt2-1$. Nor does cancellation in the rate imply cancellation in the leading coefficient, which in our calculation depends on the even and odd parts of the common factor.

[Definition 3.153 and Proposition 3.154](https://github.com/openai/math/blob/25d68c071b4859f800ddbe07a3d51f37830104d2/preprints/The-Riemann-hypothesis-for-elliptic-curves-over-Q-and-their-symmetric-powers-December-19-2026/build/main.tex#L25861-L25904) concern a switch sending an identity wire to one of two destinations. At zero score penalty their estimate gives $V_1(0)=w\sqrt{\log d/(2\pi)}+O(w)$ since the expected positive part of a standard normal is $1/\sqrt{2\pi}$. Here $w$ is destination distance and $d$ is row count. Our observable is an integer number of source blocks under integral matrix maps. No identification of those observables is supplied by the estimate. A comparison would need a translation preserving errors at the scale of the leading coefficient.

## A calculation for our projection programme

Here is a deduction from just the local scaling and monotonicity axioms in [the stated product formula](https://github.com/openai/math/blob/25d68c071b4859f800ddbe07a3d51f37830104d2/preprints/The-Riemann-hypothesis-for-elliptic-curves-over-Q-and-their-symmetric-powers-December-19-2026/build/main.tex#L9645-L9657). It can also be read as an elementary conditional lemma without assuming the existence theorem.

Fix one admissible placement and one local functional $P$ at $p$, at scale $1/t$. Write $AT$ for applying a linear map to one leg of a nonzero tensor. If $A,B$ are integral there and $BA=p^e I$, then

$$
P(T)-e\log(p)/t=P(BAT)\le P(AT)\le P(T).
$$

Thus integral replication with an integral left inverse has exactly zero cost. For the diagonal $D=\mathrm{diag}(1,4,2^{b-1})$ of [[Paper VIII Realizing operations and growth by deletion]], take $p=2$, $b\ge30$ and $B=2^{b-1}D^{-1}$. The possible drop on one output leg is at most $(b-1)\log(2)/t$. The same bound for the minimum coefficient valuation, measured in digits, follows directly by applying the two integral maps. No conjecture on elliptic curves is needed for that elementary observation.

A fixed output cost disappears after division by $2^n$. Applying the diagonal on all $2^n$ leaves instead allows a bound growing like $2^n$ by summing the individual inequalities. That asymmetry makes the starting lattice worth studying. The bound does not prove sharpness. A multilinear tree and the polynomial obtained by identifying its inputs can have different content because coefficients coalesce. **Next test** — quantify that loss before identifying a local tensor functional with any of our growth observables.

## Reading status

Read the four abstracts, the cited sections of the TeX sources and the scope note at [release commit 25d68c0](https://github.com/openai/math/commit/25d68c071b4859f800ddbe07a3d51f37830104d2). The distinction between rank and leading coefficient, and between the plane comparison and the extension needed here, should be retained in future summaries.
