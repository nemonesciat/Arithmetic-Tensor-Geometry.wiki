*[[Paper II Critical geometry and finite tests]] · Proposed proof for review*

## A fixed map whose image equations grow

Take odd $p$, $B(x,y,z)=(x,y,x+y+pz)$ and $F$ the coordinatewise square. Then

$$
 Q=pB^{-1}FB=(px^2,py^2,2xy+2p(x+y)z+p^2z^2).
$$

It is regular and its critical cubic is a triangle. For $m=2^n$ the iterate equals $p^{m-1}B^{-1}F^{\circ n}B$. At every $n\ge1$ its content valuation is $m-2$, by the coefficient $m$ of $x^{m-1}y$ in the third row after removing that power. Thus $L=1$.

In the marked coordinates the reduced primitive tuple is $(x^m,y^m,(x+y)^m)$. In fact its three entries are linearly independent, so its coefficient columns span the full lattice. In the original coordinates the coefficient lattice of $Y_n$ therefore has basis $pB^{-1}$, and expressing it in this basis gives exactly the marked tuple.

Its projective image has degree $m$. Over the algebraic closure the parametrization on the affine line is $(t^m,(1+t)^m)$. For general $t$ a second parameter would be $\zeta t$ with $1+\zeta t=\eta(1+t)$ for $m$th roots of unity. Only $\zeta=\eta=1$ works identically. The extension is separable since $p$ is odd. The map is generically one-to-one and the pullback of a line has degree $m$. Thus the least degree of a nonzero homogeneous relation grows without bound. Even here a single surviving point suffices to witness primitivity. Reconstructing complete image ideals imposes too much.

## Precision cannot be uniform across maps

Consider $(px^2,xy+p^b y^2,pz^2)$ with $b\ge1$. This regular map has a triangular critical divisor. The first and last valuations are equal, and their gap above the middle valuation evolves by $g'=1+2g-\min(g,b)$ from zero. The normalized middle row depends on $y$ after reduction by induction. At a tie the square has strictly higher degree in $y$ than the other product, so the minimum survives. Thus $g_n=n$ through $b$ and then grows, while $e_n=\min(n,b)$.

For any fixed $H$ and $b>H$, at depths $H$ and $H+1$ only the middle coordinate survives modulo $p^H$, with a unit coefficient. Every homogeneous relation test at every degree therefore agrees at those two depths. Yet their remaining values differ by the strictly ordered increment tails. Theorem 1 must allow precision to depend on the map.
