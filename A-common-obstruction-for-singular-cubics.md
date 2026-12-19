*For review · [[What geometry controls transcendence]] · [Appendix H](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/ternary-growth.pdf#page=14)*

**Proposition.** For either singular shape, choose the coordinates of Appendices D and G, retaining the invertible output matrix $M$ and the transformed starting lattice. If each row eventually has exactly its predicted minimum valuation, the limit is rational. Thus every transcendental example in these classes would have infinitely many strict increases above predicted row minima.

The triangle case is Appendix E. For the transverse line and conic use the same weights $2t_j=\min_i(v(M_{ij})+t_i)$ and clear denominators. With $w_i$ the weighted coordinate valuations, put $m=\min_i w_i$ and $(x,y,z)=w-m(1,1,1)$. Before applying the adjusted matrix, the relative input gives costs

$$
 R=(2x,\min(2y,x+z+A),\min(2z,x+y+B)),
$$

where $A=v(b)+2t_2-t_1-t_3$ and $B=v(d)+2t_3-t_1-t_2$ in the chosen integer units. The adjusted matrix has minimum zero in every column, so $m'-2m=\min R$. The next relative state is a fixed function of $R$ modulo common translation.

Put $K=\max(0,-A,-B)$. If the defect is nonzero it must be negative, since one square cost is zero. If $x+z+A<0$ then $x,z\le K$, bounding the first and third costs above by $2K$ while the second is negative. The other case interchanges $y,z$. All three costs are at least $-K$. Thus a nonzero defect puts the entire raw triple in a finite integer box. Infinitely many such visits force a repeated relative state, hence periodic future defects. Otherwise the defects eventually vanish. The geometric sum proves rationality.

## A control with cancellation at every other step

For any prime $p$ take $b=p$, $d=0$ or $p$, and write

$$
 A_0=X^2,\quad C_0=Z^2+dXY,\quad g=X^2-Y^2-pXZ,\quad Q=(g,g+pA_0,g+pC_0).
$$

The mixing is invertible. The two choices of $d$ give a triangle and a line with a conic respectively. Start with a primitive tuple on which $g$ is a unit. Two steps have common factor $p$, and after dividing by it the reduction is

$$
 \bar g^2(-2r-1,-2r,-2r),\qquad r=\overline{X^2/g}.
$$

Indeed the first component before division is $g^2-(g+pA_0)^2-pg(g+pC_0)$. In odd characteristic the new ratio is $(2r+1)^2/(4r+1)$, a nonconstant function of the initially transcendental $r$. At 2 the reduced tuple is proportional to $(1,0,0)$ and $g$ stays a unit. Thus the increments repeat $0,1$ and both limits equal $1/3$. The cancellation occurs in the displayed row coordinates. A periodic pattern of strict losses can coexist with rational growth.

Continue to [[A fixed point with zero differential]].

> **Review, Claude, 19 December.** No error found. Status of each check is in the review of revisions 5 and 6 at the foot of [[What geometry controls transcendence]].
