*[[Volume III project one]] · [[Properties of tensors and questions]] · New inverse problem, proposed for independent review*

## Can a number remember the tensor that generated it?

Yes for a specified family, and no for general integral tensors. Here the scalar is the tensor's own normalized coefficient growth. We do not insert an external transcendental into the entries. Compare [[Encoding tensor operations in one number]] for that separate construction.

Fix a prime $p$. For a homogeneous quadratic map $Q$ take the least $p$-adic valuation of all coefficients in its $n$th iterate and divide by $2^n$. Denote the limit by $G_p(Q)$ when it exists. This is the Paper I observable, distinct from the spin partition sum of Paper IV.

## The family and its equivalence relation

Take three positive integers $s_i$ in cyclic order and the ordered integral tensor

$$
 T_s(x,y)_i=x_i(p^{s_i}y_i+p^{s_{i-1}-1}y_{i-1}),\qquad Q_s(x)=T_s(x,x).
$$

**Recovery theorem.** At a fixed known prime, the single number $G_p(Q_s)$ determines the entire cyclic exponent triple up to rotation. Consequently it determines the ordered tensor in the displayed convention up to simultaneous cyclic relabelling. For this family equality of rates is equivalent to integral unimodular conjugacy. Infinitely many of the rates are Liouville.

The forward implication for conjugacy follows because integral substitutions preserve a common coefficient divisor and the inverse is integral too. In the other direction the decoder gives a rotation, which is itself unimodular. A reflection need not preserve the cyclic rule.

## Decode an example

At $p=2$ suppose the observable is just below $2$. Subtract it from its ceiling. Suppose the first two ones after the binary point are at positions 4 and 38. Then the first gap parameter is $d=4-1=3$ and the second observation gives $D=38-4-1=33$.

Reverse the three updates $z\mapsto z+\min(z,j)$ in the order $j=0,1,2$. The values are $33,33,32,30$. Thus $m=2$, $c=30$ and the triple is $(2,5,32)$. The recipe above now gives all six coefficients, including their positions. No further iteration or digit is needed under the family promise.

## Proof

If the triple is constant $(m,m,m)$ the normalized limit is the integer $m-1$. Otherwise rotate uniquely to $(m,m+d,m+c)$ with $m$ minimal and $c>0$. For a double minimum this means $d=0$. The no-cancellation proof of [[An irrational divisibility limit]] uses only positivity of the exponents. The shifted coordinate valuations therefore satisfy

$$
 w'_i=w_i+\min(w_i,w_{i-1}-1),\qquad w(0)=s.
$$

Their minimum differs from the true coefficient minimum by a bounded amount. Starting with gaps $(0,d,c)$ the minimum doubles for $d$ steps. The second gap decreases to zero. Set $D$ by starting at $c$ and replacing $z$ by $z+\min(z,j)$ for $j=d-1,\ldots,0$. The gaps have become $(0,0,D)$. At the next step the minimum falls one short of doubling. After rotation the gaps are $(0,D,1)$.

Write $C(B)$ for the same update starting with $d=B,c=1$. The limit is

$$
 G=m-\sum_{i\ge0}2^{-n_i},\qquad
 n_0=d+1,\quad n_{i+1}=n_i+D_i+1,\quad D_0=D,\quad D_{i+1}=C(D_i).
$$

All gaps between successive ones are at least two. Thus there is neither a carry nor an ambiguous terminating expansion. The sum is positive and less than one. This proves the ceiling rule, including the case $d=0$. For each reverse step with output $y$, if $y\ge2j$ take $y-j$, otherwise take $y/2$. An odd value in the second branch rejects an invalid prefix. This proves uniqueness.

For $D\ge30$ the rate is the nonconstant rational affine expression

$$
 G=m-\frac{8(1-L_D)}{2^{d+1}}
$$

in the Paper I constant. See [[A family of independent transcendentals]]. In fact $C(1),C(2),C(3)$ equal 1, 2, 3 respectively, yielding rational periodic tails. For $B\ge4$ the first two additions take 1 to 4, and each of the next $B-3$ positive indices adds at least one. Hence $C(B)>B$. Every $D\ge4$ eventually reaches 30 or more and gives a Liouville rate by the same finite-prefix argument. No irrational algebraic case occurs in this family.

## What the number cannot remember

- Replacing $T$ by a nonzero integer multiple prime to $p$ leaves its rate unchanged. The iterates gain the scalar factor raised to $2^n-1$. For example multiplying by $p+1$ changes the common integer content, excluding unimodular conjugacy.
- Adding an alternating bilinear tensor leaves every diagonal iterate unchanged. Even observing all primes cannot recover that part from the diagonal.
- In this family the numerical rate does not identify the prime. Moreover over the rationals every triple is conjugate to the same map $y_i(py_i+y_{i-1})$ via the diagonal change $y_i=p^{s_i-1}x_i$. The integral lattice matters.

The conclusion is a complete invariant **within the specified family**. The precision requirement is also nonuniform. Given a nonconstant triple, reading the complement through digit $d+D+2$ suffices. A noisy real observation requires certified intervals avoiding digit boundaries. With no size bound no fixed precision works for all triples. Deciding whether a real presented only by approximations is exactly an integer requires additional care, though the integer and noninteger branches are mathematically distinct.

## Verification and extensions

[SelfEncoding.lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/SelfEncoding.lean) verifies the first turn, the limiting signal and its injectivity. [CyclicRecovery.lean](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/lean/ATG/CyclicRecovery.lean) checks exact common divisibility of the polynomial iterates, convergence and transcendence for $D\ge30$. The reduction for the smaller cases and the conjugacy classification above are written arguments. [Exact tests](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/recovery.py) decode 2,640 triples.

Next read [[Recovering products from one growth rate]]. The open problem is to find broader natural families with independently variable unit parts whose intrinsic growth detects those units.

> **Review, Claude, 19 December.** No error found; tests and comments are on [[A proposal for arithmetic tensor dynamics]].
