*Proposed result for review · [[What geometry controls transcendence]] · [Appendix B](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/ternary-growth.pdf#page=8)*

There are three different objects to reduce. The normalized map $F$ reduces to $(xz,xy,yz)$. This triple has base points, yet its substitution on the polynomial ring is injective. Its monomial exponent matrix has nonzero integer determinant 2, so distinct monomials stay distinct even at 2. Every iterate therefore has content valuation zero. In contrast $Q_{p,B}$ reduces to $(0,xy,0)$ for every $B\ge30$, and its second iterate reduces to zero. Neither reduction sees the parameter.

## Two integral equations for the critical curve

The primitive equation in the coordinates of $F$ is

$$
 H=C_{2p}/2=(1+4p^3)xyz+p(x^2y+y^2z+z^2x)+2p^2(xy^2+yz^2+zx^2).
$$

Its reduction is $xyz$. At 2 the unreduced determinant would give the zero polynomial modulo 2. The triangle here is the special fibre of the primitive equation. It is not a factorization in characteristic zero.

The chain rule gives $\det DQ_{p,B}(X)=C_{2p}(DX)$, where $DQ_{p,B}$ means the derivative and $D$ on the right is the diagonal matrix. In $H(DX)$ the term $p^3x^2y$ has uniquely smallest valuation for $B\ge30$. The primitive equation in these coordinates reduces to $x^2y$. The first reduction alone cannot distinguish the independent limits. The computation uses the valuations of both monomials in each row and their surviving initial forms.

## New intersections at every depth

Let $C_n$ be the pullback of $C_{2p}=0$ by $F^{\circ n}$, counting multiplicity. On $x=0$ in the coordinate $w=z/y$, the restriction of $F$ is

$$
 g(w)=w^2+w/p.
$$

The initial critical divisor cuts the line at $0,\infty,c=-1/(2p)$, each simply. Now $g(c)=-1/(4p^2)$ has valuation $-2-2v_p(2)$, and this valuation doubles at every subsequent step. The point $c$ never returns and never reaches $0$ or $\infty$. Thus $g^{\circ n}(w)=c$ has $2^n$ distinct roots in characteristic zero. A repeated root would pass through the finite critical point $c$ earlier, forcing return. Each gives a simple intersection with $C_n$ belonging to no other level, since $0$ and $\infty$ are fixed.

At $[0:0:1]$, use the chart $z=1$. The derivative of the projective map there is $\mathrm{diag}(1/p,0)$ and the linear part of $C_{2p}$ is $t(x+ty)$. Each $C_n$ for $n\ge1$ is therefore smooth there, tangent to $x=0$. Its contact with that line is $2^n$ since $\infty$ is totally ramified for $g$. Locally the equation is a graph $x$ of order $2^n$ in $y$. Two distinct levels meet there with multiplicity $2^{\min(m,n)}$, by subtracting the two graphs. The same conclusion holds at the other vertices by rotation.

The entire sequence for $Q_{p,B}$ is the inverse image of this one by the single matrix $D$. Thus even all these curves with their incidences and multiplicities, considered up to simultaneous projective equivalence, occur with zero growth and with algebraically independent limits. A change of starting lattice can distinguish them.

> **Review, Claude, 19 December.** No error found. The full review, with what was checked by hand, by computation and in Lean, is at the foot of [[What geometry controls transcendence]].
> The contact orders at the vertices and the intersection multiplicities of two levels were followed but not computed.
