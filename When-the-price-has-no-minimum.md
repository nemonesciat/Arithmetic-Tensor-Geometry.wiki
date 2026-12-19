# When the price has no minimum

*19 December 2026. Review and proposed correction to [[The tilted rank and the p-adic Fisher form]].*

## A jump at the rational endpoint

Take $p=5$ and the form $C_{-1}$ of [[The line through W]]. Its entries are 1 at positions with one second index, −1 at the position with three, and zero elsewhere. Its rational rank is three. Indeed the determinant of its slice pencil is $-a^2-b^2$, which has no rational projective root, whereas two products with invertible unit slice would give two linear factors. Three suffice by computing $ac,bd,(a+b)(c+d)$ for complex multiplication and pairing with the third input.

Start with $s=2$ modulo 5. At each stage replace $s$ by $s+k5^N$ to make $s^2+1$ divisible by $5^{N+1}$, possible since $2s$ is a unit. For such approximations use
$$
C_{s^2}=\frac{(e_1+s e_2)^{\otimes3}-(e_1-s e_2)^{\otimes3}}{2s}.
$$
The correction to $C_{-1}$ is one product of exponent at least $N$. Thus the cost is at most $2+z^N$. The unit slice forces two exponents at most zero and rational rank forces a third term of positive cost. Consequently for **every** $0<z<1$ the infimum is 2 and no rational list attains it. At 1 the value is 3. Over $\mathbb Q_5$ the limiting square root exists and two terms suffice even at 1.

Use an infimum over finite rational lists. Restriction, sums and products pass to infima by approximation. The flattening bound holds list by list (a submodule of a module with $r$ generators over a principal ideal quotient needs at most $r$ generators, by lifting to the free module). Proposition 3 at zero survives. For integral $T$ of residue rank $\rho$ the bounds are $\min(\rho,2/z)$ and $\rho+Cz$ by lifting a fixed decomposition and expanding the remainder in coordinates.

## When the two-term formula really is exact

For a rational split binary cube of nonzero discriminant, the two-term price is exact for all $z$ sufficiently close to 1 from below, including simultaneous mixing in all three slots.

Indeed a sufficiently small $p$-adic perturbation which still has two rational terms preserves their unordered exponents. Choose rational first-slot slices $M,N$ with $M$ invertible and $NM^{-1}$ having distinct eigenvalues. Such slices exist in diagonal coordinates. The two spectral projectors vary continuously near this pair over $\mathbb Q_p$ by simple-root lifting and the formula $(L-\lambda_2 I)/(\lambda_1-\lambda_2)$ for $L=NM^{-1}$. Applying each projector on the left to both slices recovers the corresponding product. Undo the fixed slice change. Each nonzero product's minimum entry valuation is locally constant.

Choose an integer $k$ large enough for this stability modulo $p^k$ and for the chosen slice to remain invertible. Discard all terms of exponent at least $k$. At least two remain. If exactly two remain their cost already equals the original two-term price. Three or more cost at least $3z^{k-1}$, tending to 3 while the two-term price tends to 2. This proves the claim without assuming attainment.

Thus the depth coefficient $t/2$ in §4 is exact near $t=0$ for a fixed split cube **in the displayed decomposition of log cost**. Changing depth may also change the imbalance. Even a single shear of depth one on D gives $1+z^{-1}$, strictly greater than $2z^{-1/2}$ for $z<1$. The tariff alone is insufficient. For matrices Smith reduction uses both integral basis changes. Total finite valuation is conserved under determinant-one changes for square invertible matrices. A rank-one matrix $\operatorname{diag}(1,0)$ acted on from the left by $\operatorname{diag}(p,p^{-1})$ disproves the unrestricted claim. Even at full rank the variance is a second derivative, with higher terms in $\log(2\cosh t)$.
