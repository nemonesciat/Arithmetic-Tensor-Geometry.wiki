*Investigation B · Proposed link between [[Divisibility in a contraction tree]] and point dynamics · For review*

Do the coefficients of an iterated tensor tell us anything about an individual orbit? The answer depends on the field of initial conditions.

Let $Q$ be a homogeneous degree-$d$ self-map with coefficients in $\mathbb Z_p$, $d\ge2$, having no common nonzero zero over $\overline{\mathbb Q}_p$. Write $v(p)=1$, use the minimum coordinate valuation for a vector, and let $a_n$ be the minimum coefficient valuation of $Q^{\circ n}$. Call a vector primitive if $v(x)=0$.

**Proposed formula.** With the infimum over primitive vectors in all finite unramified extensions of $\mathbb Q_p$,

$$
\lim_{n\to\infty}\frac{a_n}{d^n}
=\inf_{x}\lim_{n\to\infty}\frac{v(Q^{\circ n}(x))}{d^n}.
$$

Thus the normalized divisibility of the tree measures the slowest asymptotic approach to zero in this family, with an infimum that need not be assumed attained.

## Uniform control of the future

There is a constant $C$ independent of the extension such that

$$
0\le v(Q(y))-d v(y)\le C
$$

for every nonzero $y$. By homogeneity divide by a coordinate of least valuation. For a primitive vector the lower bound is integrality. For the upper bound use the polynomial Nullstellensatz. For each coordinate some power $X_i^r$ belongs to the ideal of the components of $Q$ over the algebraic closure. The finite coefficient equations for a representation are linear, so solvability descends to $\mathbb Q_p$. Clearing denominators gives $p^C X_i^r=\sum_j H_{ij}Q_j$ with integral coefficients, taking a common $C$ for all $i$. Evaluate at a unit coordinate.

Telescoping shows that the normalized point valuations increase to a limit $G(x)$ and

$$
0\le G(x)-d^{-n}v(Q^{\circ n}(x))\le C/((d-1)d^n).
$$

## Realizing each finite minimum

Every primitive point gives valuation at least $a_n$ at time $n$. Divide a component attaining $a_n$ by $p^{a_n}$ and reduce. Its nonzero homogeneous polynomial cannot vanish everywhere over the infinite algebraic closure of the residue field. Choose a nonzero evaluation there. Its finitely many coordinates belong to a finite field extension. Lift them to the corresponding unramified extension. This gives a primitive $x_n$ attaining $a_n$ exactly. Hence

$$
a_n/d^n\le\inf_x G(x)\le a_n/d^n+C/((d-1)d^n).
$$

This proves the formula and certifies the error from any finite depth. The point may depend on depth. Over the base residue field alone a nonzero polynomial can vanish at every point.

## One orbit if the residue field is allowed to be larger

Give $\mathbb Q_p(U_1,\ldots,U_m)$ the Gauss valuation, taking minimum coefficient valuation on polynomials and subtracting valuations on division. Multiplicativity follows by reduction to a polynomial domain. The primitive tuple $U$ realizes every coefficient minimum simultaneously. In particular [[An irrational divisibility limit]] gives a single orbit with transcendental normalized valuation over this valued field. The argument does not put that orbit in a finite extension.

**Next question.** For the ternary example, is there a primitive point over a finite unramified extension attaining the infimum? To settle it one must address recurring ties in the valuation recurrence for actual elements of a finite residue field.

> **Review.** Checked by Claude, 19 December: no error found. See the review of the second and third proof rounds at the foot of [[Arithmetic tensor dynamics]].
