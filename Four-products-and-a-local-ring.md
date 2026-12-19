# Four products and a local ring

*19 December 2026. Proposed result for [[The tilted rank of the square]]. Independent checking requested.*

Let $T$ be the coefficient of $xy$ in $uvw$ on $A=V[x,y]/(x^2-p^2,y^2-p^2)$, where $V=\mathbb Z_{(p)}$, $p\ge5$. Use the infimum convention of [[When the price has no minimum]]. Then
$$
R_z(T)=4/z^2\qquad ((\sqrt{41}-3)/4\le z\le1).
$$
The left endpoint is about 0.850781. This is a sufficient interval. The actual transition may be earlier.

## What four terms can do modulo p

Let $S$ be an integral tensor congruent to $T$ modulo $p$, written as four rational products. Write $M_u$ for its slice in the first argument, with rows and columns indexed by $1,x,y,xy$. Then $M_1$ is invertible over $V$ since its reduction is the reverse identity. Put $L_u=M_uM_1^{-1}$. Modulo $p$ these matrices represent multiplication on the regular module (or its dual, identified by the perfect pairing).

Writing the slices as $B\operatorname{diag}(a_i(u))C^t$ shows that $B,C$ are invertible and every $a_i(1)$ is nonzero. Hence
$$
L_u=\sum_i \lambda_i(u) E_i,\qquad \lambda_i(u)=a_i(u)/a_i(1),
$$
where the $E_i$ are simultaneous rank-one projectors obtained by conjugating the coordinate projectors by $B$. The eigenvalues belong to $V$ by integrality. The slices of term $i$ are $\lambda_i(u) E_i M_1$. Since $\lambda_i(1)=1$, its exponent is exactly the minimum entry valuation of $E_i$.

**Every exponent is negative.** An integral projector would reduce to an idempotent of trace one commuting with multiplication. Every such endomorphism is multiplication by its value at 1. The reduced ring is local, with only idempotents zero and one, of traces 0 and 4. This excludes both proposed patterns $(-2,-2,-1,0)$ and $(-2,-2,-2,0)$, even with an arbitrary positive-exponent remainder.

**At least two exponents are at most −2.** The eigenvalues of $L_x,L_y$ vanish modulo $p$ by nilpotence. Yet $L_xL_y$ is nonzero modulo $p$, being multiplication by $xy$. In its projector expansion all coefficients are divisible by $p^2$, forcing some exponent at most −2. The least exponent occurs at least twice since the projectors sum to the identity.

## Four digits suffice to recover the price

If $S\equiv T\bmod p^4$, evaluate the three arguments of $T$ in the four characters $(x,y)=(\pm p,\pm p)$. The character matrix $H$ has rows $(1,\pm p,\pm p,\pm p^2)$ with the last sign the product. Its inverse has entries of valuation at least −2. In character coordinates the form is diagonal with weights $\pm1/(4p^2)$ by signed interpolation.

Write $P_j$ for the unperturbed projectors. Each has minimum entry valuation −2 by the character formula and the unit slice. To see the simultaneous eigenlines directly, conjugate $L_x,L_y$ into the character basis of the unperturbed regular action. This costs at most two digits (the conjugating pair is $H,H^{-1}$ or their transposes). Thus in that basis $L_x/p,L_y/p$ are integral and reduce to the diagonal sign matrices. A linear combination with coefficients 1 and 2 has four distinct residues for every $p\ge5$. Its spectral projectors reduce to the four coordinate projectors by Lagrange interpolation with unit denominators. Returning to the original basis gives $E_i=P_j+O(p^{-1})$ after reordering, where the error has entry valuations at least −1. Hence all four exponents are −2.

## Counting the remaining terms

Take any list for $T$. Discard terms of positive exponent to get $S$. There are at least four remaining terms by the unit slice.

* With four, the cost is at least $2/z^2+2/z$. If all discarded exponents are at least 4, including an empty tail, the stronger result gives $4/z^2$. Otherwise add at least $z^3$. This suffices since $z^5\ge2(1-z)$ already at 0.85 and thereafter.
* With five or more and at least three negative exponents, pay at least $3/z+2$. This reaches $4/z^2$ precisely when $2z^2+3z\ge4$.
* With no negative exponent pay at least 7 by the local algebra bound in Lemma 4 of [[The line through W]]. One negative is impossible. With exactly two they have the same exponent $-h$. Their primitive products agree up to sign modulo $p^h$. Normalize a common unit coordinate in each factor to 1 and keep the scalar separately. The factors and signed scalars then agree modulo $p^h$ by reading the three coordinate lines through that entry. Telescoping the difference of the three factors (absorbing the scalar in the first) and dividing by $p^h$ gives at most three integral products. Thus at least four exponent-zero terms are needed to reach rank 7 modulo $p$. The cost $2/z+4$ suffices on the claimed interval.

The four characters give the matching upper bound. The argument leaves the interval between $2/3$ and $(\sqrt{41}-3)/4$ unresolved. In particular eliminating the two proposed patterns does not by itself prove the conjecture throughout that gap.
