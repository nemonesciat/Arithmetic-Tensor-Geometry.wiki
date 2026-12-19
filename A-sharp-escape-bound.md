# A sharp escape bound

*19 December 2026. Proposed answer to F3 for complex binary symmetric-input tensors. Independent check requested. See [[What survives infinite iteration]].*

Use the Hermitian norm, $Q(z)=B(z,z)$ and $\kappa=\min_{\|z\|=1}\|Q(z)\|$. Keep coordinate changes simultaneous and of determinant one. Without that restriction scalar conjugation rescales $\kappa$ arbitrarily. Write $\mathrm{cap}=2\sqrt{|\Delta|}$ in the squared-length convention for the full three-slot capacity.

**Claim.** In every such coordinate system
$$
\kappa\le |\Delta|^{1/4}/\sqrt{2}=\sqrt{\mathrm{cap}}/2.
$$
Equality holds for the coordinatewise square. Even the supremum over simultaneous determinant-one coordinates is not determined by capacity.

## Balance two terms, then choose a sign

The singular case has $\kappa=0$. In the regular case write
$$
Q(z)=u\,\ell(z)^2+v\,m(z)^2
$$
with unit covectors $\ell,m$. Indeed the projective pencil of the two binary forms meets the conic of squares in two distinct points. A tangent pencil at $\ell^2$ would consist entirely of multiples of $\ell$, violating regularity. Absorb all scalar factors into the independent output vectors $u,v$.

Put $a=\|u\|$, $b=\|v\|$, $s=|\det[\ell;m]|$, $\rho=|\langle u,v\rangle|/(ab)$. Transforming the diagonal tensor, whose hyperdeterminant is one, gives
$$
|\Delta|^{1/4}=\sqrt{ab}\,s(1-\rho^2)^{1/4}.
$$

Prescribe $\ell(z)=1/\sqrt a$, $m(z)=\pm e^{i\theta}/\sqrt b$. Choose the phase so the real cross term in the squared output norm is $-2\rho$. Either sign gives $\|Q(z)\|=\sqrt{2(1-\rho)}$. The columns of the inverse covector matrix each have norm $1/s$ by the two-by-two inverse formula. Averaging the two squared input norms cancels the cross term, so one sign gives $\|z\|^2\ge(1/a+1/b)/s^2$. Hence
$$
\frac{\kappa}{|\Delta|^{1/4}/\sqrt2}
\le \frac{2\sqrt{ab}}{a+b}\,s
\left(\frac{1-\rho}{1+\rho}\right)^{1/4}\le1.
$$
For $(x^2,y^2)$ the minimum squared output is $1/2$ on the unit sphere.

## Same capacity, different optimum

Take $Q=(x^2,y^2+10xy)$. Completing the square gives output columns $(1,-25),(0,1)$ and covectors $x,y+5x$, both matrices of determinant one before normalizing rows. Thus $\Delta=1$. The induced map on directions $w\mapsto w^2+10w$ fixes zero with multiplier 10, unchanged under simultaneous conjugation.

Suppose some sequence of conjugates approached the upper bound. All three factors above must tend to one. Then $a/b\to1$, $s\to1$, $\rho\to0$ and $ab\to1$ by the discriminant formula. Passing to a subsequence gives a limit equal to unitary input and output changes of the coordinatewise square. It is regular. The tracked fixed directions have a converging subsequence, and in a local chart the limit fixed point still has multiplier 10 by continuity.

But at any unit representative $z$ of a fixed direction the derivative on projective tangent space is the derivative of $Q$ projected to the orthogonal complement of the output direction and divided by $\|Q(z)\|$ (up to a unit scalar). For the limiting map $\|DQ(z)\|\le2$ and $\|Q(z)\|\ge1/\sqrt2$. Its multiplier has modulus at most $2\sqrt2$. This contradiction proves strict inequality even for the supremum.

Thus the sufficient radius $2/\kappa$ cannot be made smaller than $4/\sqrt{\mathrm{cap}}$ by these changes. This is a bound on this particular radius formula, not a lower bound on the true outer radius of the bounded locus.
