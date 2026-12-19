*Proposed application · [[Rationality for binary maps of any degree]]*

The conic $x^2+y^2=z^2$ has a rational parametrization by lines through a rational point. Clearing denominators gives $(m^2-n^2,2mn,m^2+n^2)$. Taking $n=1$ and even $m\ge2$ already gives infinitely many primitive triples. This is independent of Fermat's Last Theorem, which addresses exponents greater than two.

For coefficient growth the useful step is to replace numerical triples by a polynomial identity.

## A theorem at all odd primes

Let $Q=(P,R)$ be a regular integral binary quartic pair and suppose $P^2+R^2=H^2$ identically for a binary quartic $H$. Then the coefficient growth limit is rational at **every odd prime**, including 3.

Indeed, over an algebraic closure in characteristic zero, $P+iR$ and $P-iR$ are coprime, since a common projective zero would annul $P,R$. Their product is a square. Unique factorization and absorption of nonzero constants give

$$
 P+iR=U^2,\qquad P-iR=V^2
$$

for coprime binary quadratics $U,V$. Up to a projective automorphism on the output, the induced map is the composition $[X:Y]\mapsto[U:V]\mapsto[U^2:V^2]$. Local degrees multiply by substitution of local power series. The only possibilities are 1, 2, 4, so the general theorem applies.

More generally **every composition of two degree-two projective maps** has this property, even if the decomposition exists only over an extension. This is a local-degree argument. We do not change the coordinates in which the coefficient minimum is measured.

Over $\mathbb Q_2$ the two factors $P\pm iR$ cannot vanish at a rational input because $-1$ is not a square. Thus the final squaring in this decomposition cannot ramify at the intermediate image of any rational input. Local degree 4 is excluded there. Degree 2 is still possible.

## A family with a formula even at 2

Take $P+iR=\gamma(X+iY)^d$ for a nonzero Gaussian integer $\gamma$, with $P,R$ the real and imaginary coefficient parts. Fix an extension of $v_p$ to a field containing $i$. Then

$$
 L_p=\frac{\min(v_p(\gamma),v_p(\bar\gamma))}{d-1}.
$$

In the two linear coordinates $X\pm iY$ iteration raises each coordinate to the $d$th power and multiplies by its own scalar. At depth $n$ the scalar exponent is $(d^n-1)/(d-1)$. The two linear forms have unit content, as do their powers by the pure $X$ term. Recombining the two outputs changes the minimum by at most $v_p(2)$, since the forward matrix is integral and its inverse divides by 2. Divide by $d^n$ and pass to the limit. The minimum is independent of the choice of square root.

For $d=4$, put $A=X^4-6X^2Y^2+Y^4$, $B=4XY(X^2-Y^2)$. Then $A^2+B^2=(X^2+Y^2)^4$. Multiplication by $1+i$ gives $Q=(A-B,A+B)$ with **$L_2=1/6$**, since both Gaussian factors have valuation $1/2$. This last scaled example has norm twice a square. It illustrates the formula without assuming a square norm.

## A limitation

For any regular pair of binary quadratics $U,V$, the pair $(U^2-V^2,2UV)$ satisfies the Pythagorean identity. The two intermediate quadratics can still have complicated dynamics. Counting integer points on the conic does not control repeated returns near those critical points.
