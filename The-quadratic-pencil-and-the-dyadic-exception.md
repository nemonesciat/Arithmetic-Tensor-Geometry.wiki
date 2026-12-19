*Reading note and proposed arithmetic application · [[Two variables at odd primes]]*

Ricardo Uribe-Vargas, [On the Geometry of the Quadratic Maps](https://arxiv.org/html/2611.30837v1), studies a real homogeneous quadratic map by restricting it to the unit sphere. Its critical values form the front. Theorem 1 computes the focal by a determinant of a symmetric matrix pencil. Theorem 2 describes intersections with lines via eigenvalues. Section 2 gives the polar duality theorem. Sections 3–6 develop singularities, including a sharp cusp bound for two outputs with at least three inputs (Theorem 11) and the geometry of three-manifolds in five-space.

For iteration we need critical points of the projective self-map. These need not be the critical points of the sphere restriction. Here is a way to use the degree-two part of the determinant to find exactly the relevant points. The calculation below is a separate application. It does not transfer real hyperbolicity to a local field.

## Two discriminants

Let the two regular binary forms be

$$
 P=aX^2+bXY+cY^2,\qquad R=dX^2+eXY+fY^2.
$$

Write $U=ae-bd$, $V=af-cd$, $W=bf-ce$. The Sylvester determinant is $\Delta=V^2-UW\ne0$. In characteristic zero the critical equation of $[P:R]$ is

$$
 K=\tfrac12\det D(P,R)=UX^2+2VXY+WY^2=0.
$$

Indeed on $Y=1$ the numerator of the quotient derivative is $P'R-PR'=K(X,1)$. Swap target or source charts at poles or infinity. Thus the discriminant of $K$ is $4\Delta$.

The homogeneous part at infinity of the focal equation uses the symmetric matrices of the two forms. Clearing halves before any reduction gives

$$
 D(s,t)=(bs+et)^2-4(as+dt)(cs+ft).
$$

This is $-4$ times the determinant of their pencil. Expanding its discriminant in $s,t$ gives $16\Delta$. The common quadratic splitting field follows. More concretely, each critical point $x$ corresponds to the singular pencil member with $[s:t]=[R(x):-P(x)]$. Its gradient vanishes at $x$ by the rank drop and Euler's identity. Conversely a singular member has a one-dimensional kernel, giving a critical point. Regularity excludes a zero matrix in the pencil.

## A test before computing a single iterate

At any prime the critical points are rational exactly when $\Delta$ is a square in the local field. At 2, write $\Delta=2^m u$ with $u$ odd. If $m$ is odd **or** $u\not\equiv1\bmod8$, [[Two variables at odd primes]] proves rationality of the coefficient limit by the no-rational-critical-point case. For completeness, odd squares are 1 modulo eight. Starting with a solution modulo eight, adding $2^{n-1}$ to an odd root toggles the next bit of its square modulo $2^{n+1}$ for $n\ge3$. This constructs a convergent lift.

For $(X^2+2Y^2,XY)$ one gets $\Delta=2$, so the test applies. For $(X^2+Y^2,XY)$ one gets $\Delta=1$ and critical points $\pm1$. The test is silent in the second case. The two examples also illustrate why dividing the Jacobian by 2 before reducing matters.

## What remains at 2

Splitting is necessary for an exception, far from sufficient. In the split case the involution exchanging the two points of a generic fibre is represented by

$$
 T=\begin{pmatrix}-V&-W\\ U&V\end{pmatrix},\qquad T^2=\Delta I.
$$

This follows by factoring $P(z)R(w)-P(w)R(z)$ as $(z-w)(Uzw+V(z+w)+W)$ in the affine charts. Its fixed points are the roots of $K$. After sending the two roots to zero and infinity, the involution is $z\mapsto-z$. In those coordinates the map factors through squaring followed by a Möbius map.

This explains the prime distinction without any choice of real metric. For a nonzero local parameter $z$, the other point in the fibre has distance $|2z|_p$ from $z$, whereas the branch point zero has distance $|z|_p$. At 2 a closed ball can contain both points of a fibre while missing the branch point itself. At every odd prime these distances agree. This is exactly the one-digit discrepancy in the minimum-depth argument. It explains why that proof stops and leaves open whether any actual increment sequence is nonperiodic.

For restrictions after the splitting test see [[The last dyadic normal form]], [[Doubling the deficit at a dyadic critical point]] and [[Returns modulo eight at two]].
