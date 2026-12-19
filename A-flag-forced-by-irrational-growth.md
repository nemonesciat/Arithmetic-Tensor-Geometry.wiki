*Proposed result for review · [[What geometry controls transcendence]] · [Appendix N](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/ternary-growth.pdf#page=20)*

**Proposition.** Scale a regular ternary quadratic so the minimum coefficient valuation is zero. If its limit is irrational, then over the residue field a simultaneous linear change of variables puts its reduction in the form

$$
 (xy a + y^2 b + z L(x,y,z),\ z M(x,y,z),\ 0)
$$

for linear forms $L,M$. In particular the three reduced quadratic rows are linearly dependent. The same dependence holds for a normalized higher return if its reduced image is a line or point. A higher return may instead have a nonlinear image.

## Proof

Write $F$ for the first reduction. Appendix M forces $F^3=0$, where powers denote composition. Otherwise the limit of the scaled map is zero. More generally every normalized block must give a nilpotent reduction. Work geometrically over the algebraic closure. If $F$ were dominant it would remain dominant under iteration. Its projective image closure is thus a point or an irreducible curve.

Suppose this curve is nonlinear. The next image must be empty or a point by strict dimension drop on affine cones. Thus at least two independent linear combinations of the output coordinates vanish on the image curve when evaluated after applying $F$. If the three quadratic rows are independent these give independent quadrics vanishing on an irreducible nonlinear plane curve, impossible since its equation would divide both. Dependent rows already force the image into a line. This excludes the nonlinear case.

For a line image choose it as $z=0$. Its restriction either vanishes or maps to a point on that line which must itself be killed. Put that point at $[1:0:0]$, choosing any point if the restriction vanishes. Then the second row is divisible by $z$ and the first has no $x^2$ term. For a point image take the point at $[1:0:0]$ and any line through it. These choices descend to the residue field by taking the linear spans of the coefficient vectors. Conversely the displayed form dies in three steps.

## Consequence for the smoothness question

For the singular normal forms the three inner quadrics remain independent modulo the prime when their parameters are integral, by the three square monomials. Hence an integral output matrix with unit determinant in those coordinates excludes irrationality for the standard starting lattice. Even a singular output matrix must pass the flag test. If its rank is two, the surviving pencil must contain a member divisible by the image line, and its restriction must kill the resulting point.

The flag lives in the reduction. It need not lift to a totally invariant line in characteristic zero. This is where Appendix J leaves room for moving lines. The concrete challenge is to follow the flags of successive normalized returns, retaining the initial lattice.

## A cubic in the plane of lines

For the net $(X^2,Y^2+bXZ,Z^2+dXY)$ let the rank-two image line be $\ell=\alpha X+\beta Y+\gamma Z$. It must satisfy

$$
 b\beta^3+d\gamma^3+2\alpha\beta\gamma=0.
$$

Indeed a product $\ell(rX+sY+tZ)$ belongs to the net exactly when its $YZ$ coefficient vanishes and its $XZ,XY$ coefficients are $b,d$ times its $Y^2,Z^2$ coefficients respectively. The three equations on $(r,s,t)$ have rows $(0,\gamma,\beta)$, $(\gamma,-b\beta,\alpha)$ and $(\beta,\alpha,-d\gamma)$. Their determinant is the displayed cubic. Its vanishing tests the whole net. Membership in the surviving pencil is an additional constraint.

At odd residue characteristic with $bd\ne0$ this is an irreducible nodal cubic by the same linear-in-one-variable test as in Appendix G. With $b=d=0$ it is a triangle. In particular a rank-two reduction of a mixed diagonal map whose image line avoids all three coordinate points has zero limit for the primitive map. This cubic parametrizes line factors, distinct in meaning from both the source Jacobian and the discriminant in combination coordinates.

See also [[Changing the lattice after a transient]].

> **Review, Claude, 19 December.** No error found. Status of each check is in the review of revisions 5 and 6 at the foot of [[What geometry controls transcendence]].
