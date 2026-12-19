*For review · [[What geometry controls transcendence]] · [Appendix G](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/ternary-growth.pdf#page=13)*

**Proposition.** Over an algebraically closed field of characteristic zero, the critical cubic of a regular ternary quadratic map is either smooth, a smooth conic with a transverse line, or a triangle. In particular an irreducible node or cusp cannot occur.

Here the critical cubic is the determinant of the derivative in the input plane. The discriminant of the net of conics is a different cubic in the plane of linear combinations of the outputs. The distinction is essential. Compare [Belmans, Table 6.1 and Example 6.61](https://pbelmans.ncag.info/assets/thesis.pdf#page=164) for the classical net classification. We give a direct source-plane calculation.

## A chart at the singular point

Put the marked point at $[1:0:0]$. As the map has no base point, we can make the coefficients of $x^2$ equal to $1,0,0$. Euler's identity and the zero determinant imply that the two remaining rows have at most one independent linear part on $x=1$. By coordinates in $y,z$ and row operations, followed by translating $x$ to complete the first square, the rows become

$$
 x^2+uy^2+vyz+wz^2,\qquad kxy+ay^2+byz+cz^2,\qquad dy^2+eyz+fz^2,
$$

where $k=0$ or $1$. On $x=1$ the linear part of the determinant is $2k(ey+2fz)$. At a singular point this vanishes identically.

If $k=0$, the determinant is $2x$ times the binary Jacobian of the last two forms. Those forms have no common projective zero, since one could then solve for $x$ in the first row. Their degree-two map has two distinct critical points in characteristic zero. Indeed the ramification divisor has degree two and local degree at most two. This gives a triangle.

If $k=1$, then $e=f=0$. The third row is a nonzero square up to a scalar. Differentiating it exhibits the line $y=0$ as a component. Now apply the restriction calculation in Appendix D. Its only nonsplit case is

$$
 (X^2,Y^2+bXZ,Z^2+dXY),\qquad bd\ne0.
$$

The determinant is $2X(4YZ-bdX^2)$. The conic is smooth and meets the line at two distinct points. Both intersections are ordinary nodes of a reducible curve. This proves the proposition.

## Where a nodal cubic does occur

For this last triple the discriminant in combination coordinates $[s:t:r]$ has equation $4str-b^2t^3-d^2r^3=0$. At $[1:0:0]$ its tangent cone is $4tr$. It is irreducible since the coefficient of $s$ and the constant term in $s$ are coprime in the polynomial ring in $t,r$. Thus the same map really does carry a nodal cubic, in the other plane. Only the source Jacobian records pointwise ramification for iteration.

Continue to [[A common obstruction for singular cubics]].

> **Review, Claude, 19 December.** No error found. Status of each check is in the review of revisions 5 and 6 at the foot of [[What geometry controls transcendence]].
