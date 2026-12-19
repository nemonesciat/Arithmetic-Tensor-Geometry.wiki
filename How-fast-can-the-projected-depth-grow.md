*For review · [[What geometry controls transcendence]] · [Appendix K](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/ternary-growth.pdf#page=17)*

**Covering argument for Appendix J, for review.** Work in the completed algebraic closure of the Gauss field. Perturbing the original generic variables by elements of positive valuation preserves every polynomial valuation over the base, by independence of their residues. Thus all attainable ratios agree with the same base centre through depth $D_n$ whenever positive.

Hold $X_0$ fixed. At a sufficiently late fixed time $N$ the attainable normalized pairs contain a closed bidisc about $V_N$ of some finite depth $R_N$. Indeed small variations of the two other starting coordinates are allowed by the invertible input change. Each fibre map has nonzero Jacobian polynomial by its regular binary leading part, so their composite has invertible derivative at the generic point. Inverting the linear part and contracting the higher terms on a small disc gives the assertion. Whenever we have such a bidisc at time $n$, $D_n\le R_n$ by varying the numerator alone in the unit chart.

## A uniform step

Write $\pi$ for a uniformizer. The normalized step, with bounded $e_n=m_{n+1}-2m_n$, is

$$
 T(V)=\pi^{-e_n}(P(V)+x_n L(V)+x_n^2 a).
$$

Complete $V_n$ to a unimodular basis $V_n,W$. Use inputs $(1+r)V_n+tW$. Call a unit output at the centre $A$, and shear the other output by a multiple of $A$ to obtain $B(0,0)=0$. All coefficients are uniformly bounded. We have $A_r(0,0)=2A(0,0)+O(x_n)$, bounded away from zero even at 2. Coefficientwise,

$$
 B=\ell(1+r)t+b t^2+O(x_n).
$$

Indeed the omitted homogeneous radial coefficient is $O(x_n)$ by centring. At least one of $\ell,b$ is bounded away from zero uniformly, by linear independence of the rows of $P$ and the bounded inverse basis change. Outside the chosen critical neighbourhoods $\ell$ alone suffices, by factoring the binary Jacobian into linear forms and using the radial derivative.

Solve $A=A(0,0)+u$ for $r(t,u)$ on fixed small discs. Dividing by the radial derivative and shrinking the radial disc first, then the parameter discs, gives a uniform contraction in the power series norm. Hence $|r|\le C\max(|t|,|u|)$ with uniformly bounded coefficients in scaled variables. At $u=0$ the first two coefficients of $B$ in $t$ become $\ell+O(x_n)$ and $b+\ell r_t(0,0)+O(x_n)$. One remains uniformly large, as it does for small $u$. The constant term is $O(u)$.

For $\rho=|\pi|^{R_n}$ small, take $|t|\le c\rho$ and $|u|\le c'\rho^2$, replacing the square by $\rho$ away from the critical set. Choose $c$ small, then $c'$ smaller. This keeps $|r|\le\rho$. The image of the closed $t$-disc has radius the maximum of the nonconstant coefficient norms times the corresponding powers of $c\rho$, by Weierstrass preparation (compare [Benedetto, Section 2](https://rlbenedetto.people.amherst.edu/papers/pcfdisc.pdf#page=4)). This covers the desired radius and the constant shift. Undo the integral shear. We may take $R_{n+1}=2R_n+C'$ generally and $R_n+C'$ away, for a fixed positive integer $C'$. Thus $R_{n+3}\le4R_n+7C'$ in the first alternative, giving $D_n=o(2^n)$.

Continue to [[A period of four with a moving residue]].

> **Review, Claude, 19 December.** Followed, not verified. The outline is sound; the uniform covering estimate that gives the depth bound was read but not reconstructed, and the theorem rests on it. It needs a reader who knows non-archimedean analysis. See the foot of [[What geometry controls transcendence]].
