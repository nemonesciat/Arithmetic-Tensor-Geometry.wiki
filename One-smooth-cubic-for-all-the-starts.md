*Proposed result for review · [[What geometry controls transcendence]] · [Appendix A](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/ternary-growth.pdf#page=7)*

Fix a rational prime $p$. Write $F=(x(px+z),y(py+x),z(pz+y))$. The six-term map of [[Transcendental coefficient growth]] is $Q_{p,B}=D^{-1}FD$ with $D=\mathrm{diag}(1,p^2,p^{B-1})$. We study the critical locus in characteristic zero before choosing a model for reduction.

## Smoothness

Set $t=2p$. The homogeneous Jacobian determinant of $F$ is

$$
 C_t=(tx+z)(ty+x)(tz+y)+xyz.
$$

By Euler's identity the radial direction maps to twice the nonzero image vector, so its vanishing tests precisely projective ramification. On $x=0$ the restriction is $tyz(tz+y)$. Its zeros are simple. Cyclic symmetry covers the coordinate lines.

Suppose a singular point has $xyz\ne0$. None of the three linear factors can vanish. The identity

$$
 x\partial_x C_t-C_t=t(x^2-yz)(tz+y)
$$

and its rotations imply $x^2=yz$, $y^2=zx$, $z^2=xy$. Hence $z/x=x/y=y/z=\rho$ with $\rho^3=1$. Substitution gives $(t+\rho)^3=-1$. Thus $t$ is the negative sum of two cube roots of unity. Equal roots give $t^3=-8$, distinct ones give $t^3=1$. Neither is possible. The cubic is smooth and geometrically irreducible. As a smooth plane cubic with a rational vertex it is an elliptic curve after choosing an origin.

## An intrinsic check

On the chart $z=1$ complete the square in $x$. The resulting double cover of the $y$-line has quartic coefficients in descending order

$$
 (a,b,c,d,e)=(t^4,2t^5,q^2-2q+4,2t(2-q),t^2),\qquad q=t^3.
$$

Indeed the square is $[2t(t+y)x+(t+y)(t^2y+1)+y]^2$ on the curve. The substitution is invertible away from $t+y=0$. Put $I=12ae-3bd+c^2$ and $J=72ace+9bcd-27ad^2-27eb^2-2c^3$. Expansion gives

$$
 I=q^4+8q^3-16q+16,\qquad 4I^3-J^2=27\cdot256q^3(q-1)^2(q+8).
$$

Using the Jacobian model $Y^2=X^3-27IX-27J$ in [Fisher, Section 2](https://www.dpmms.cam.ac.uk/~taf1000/papers/bq-ctp.pdf#page=2), the invariant $6912 I^3/(4I^3-J^2)$ becomes

$$
 j=\frac{(1-8p^3+256p^9+256p^{12})^3}{p^9(8p^3-1)^2(p^3+1)}.
$$

In particular $v_p(j)=-9$, even at 2. The geometry varies with the prime. At fixed $p$ it is independent of $B$, which enters only through $D$.

> **Review, Claude, 19 December.** No error found. The full review, with what was checked by hand, by computation and in Lean, is at the foot of [[What geometry controls transcendence]].
