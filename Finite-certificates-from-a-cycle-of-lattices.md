*Proposed result for review · [[What geometry controls transcendence]] · [Appendix R](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/ternary-growth.pdf#page=24)*

**Return test.** All 68 outstanding trials from Appendix O admit rationality certificates. For 67 of them a cycle of enclosing lattices suffices. The last one needs an extra relation at a single step. The accompanying files [exceptional.py](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/exceptional.py) and [exceptional.csv](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/exceptional.csv) reproduce the tests from the original generator.

Fix a block $P=Q^k$ of degree $D=2^k$ and a width $w$. Here powers of maps denote iteration. Start with the identity basis $B_0$. At step $j$, take $b_j$ to be the minimum coefficient valuation of $P(B_j X)$. Divide by $3^{b_j}$. Take the lattice spanned over the integers localized at 3 by the coefficient columns of this normalized polynomial tuple, enlarged by $3^w$ times the standard lattice. Choose a lower triangular basis $B_{j+1}$ with positive power-of-three pivots and entries below them reduced against the later columns. Then

$$
 T_j(X)=3^{-b_j} B_{j+1}^{-1}P(B_jX)
$$

is integral. This is an enclosure. New polynomial relations among the actual inputs could make it too large.

## Why the test terminates and what it certifies

There are only finitely many lattices between the two fixed bounds, since they correspond to subgroups of a finite quotient. Use a deterministic canonical basis, or stop on identical bases. The resulting transition list repeats after a transient. Starting at a recorded input over a finite extension of the residue field, follow the reduced maps $T_j$. A repeated pair of phase and nonzero vector certifies survival indefinitely. A failed witness has no converse.

Put $m_0=0$ and $m_{j+1}=Dm_j+b_j$. The original iterate at time $kj$ is $3^{m_j}B_j$ times the composed integral tuple. The witness proves that tuple has a unit coefficient. Applying $B_j$ changes its minimum by between zero and $w$, by the lattice inclusions. Thus if the basis repeats at $i<j$, the limit is

$$
 L=\frac{m_j-m_i}{D^j-D^i}.
$$

Indeed differences a period apart multiply by $D$ at each step. The bounded error disappears and the full normalized sequence converges by monotonicity and the bounded subsequence.

The table gives each trial number, shape, block, width, transient length, period, field size, starting point and answer. Field elements are encoded by base-three digits in increasing powers of a root. For field sizes 9, 27, 81 and 243 the respective relations are $u^2=-1$, $u^3=u+2$, $u^4=u+1$ and $u^5=u+1$. The script checks that multiplication by every nonzero element permutes each field. The calculations concern this finite sample, with no assertion of universality.

Continue to [[When a conic forces an extra division]].

> **Review, Claude, 19 December.** The script reproduces all 68 rows. For trial 133 the first six increments were confirmed by exact expansion; the rest rests on the script. Status on [[Paper two what the critical curve controls]].
