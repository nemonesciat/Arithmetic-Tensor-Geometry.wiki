# Divisibility in a contraction tree

*Lead 10 of 12 · [[Arithmetic tensor dynamics]] · Research note, 19 December 2026*

Let $B$ be an integral bilinear map on $V^m$, $V=\mathbb Z_{(p)}$, and $Q(x)=B(x,x)$. Use composition without translation. The fully expanded binary tree for $Q^{\circ n}$ uses $2^n-1$ vertices, since each new root joins two copies of the preceding tree. At equal leaf inputs many monomials can coincide. Measure coefficients **after** collecting them.

## An arithmetic escape test

Let $a_n$ be the minimum valuation of the coefficients of $Q^{\circ n}$, with $+\infty$ for the zero map. Reduction means a formal polynomial over $\mathbb F_p$, even when different polynomials induce the same function on the finite field.

**Proposed proposition.** The extended limit $L_p(Q)=\lim a_n/2^n$ exists. It is positive exactly when some iterate of the reduced polynomial map vanishes identically. In fact one need only test the $m$th iterate.

Indeed $a_{n+1}\ge 2a_n+a_1$ by substitution, so the normalized values increase weakly. A positive term occurs precisely upon formal vanishing modulo $p$. For the finite test work over the algebraic closure. The Zariski closures of successive images of affine space form a descending chain of irreducible sets. Applying the map and taking closure carries one to the next by continuity. Equality persists forever. Every strict inclusion drops dimension, and a zero-dimensional irreducible image closure containing the origin is the origin. Hence eventual vanishing occurs by step $m$.

## A regular example with a singular reduction

Take $Q(x,y)=(p y^2,x^2)$. Over the rationals it has no nonzero common zero. Its reduction is nonzero but its second iterate vanishes modulo $p$. Over $V$,
$$
Q^{\circ2}(x,y)=(p x^4,p^2 y^4).
$$
Consequently $a_{2k}=(4^k-1)/3$ and $L_p=1/3$. For $(x^2,p y^2)$ the limit is zero. The two coefficient arrays differ by an input swap. They have the same independent-slot invariants, yet feeding the output back into the input distinguishes them. Integral simultaneous conjugation with integral inverse preserves every $a_n$ by substitution in both directions.

**Boundary of the claim.** At $p=2$ an off-diagonal symmetric pair can contribute twice the same monomial. Raw tensor entries and collected coefficients give different tests. A translation also destroys the doubling argument. No conclusion about the connectedness of a complex parameter locus follows here.

**Next question.** For a regular map over $\mathbb Q_p$, is the finite positive value always rational? A first test is a map with several competing monomials in each output and cancellation on reduction. Compare [[Moving the return target]] for the separate translated problem.

**Update.** [[An irrational divisibility limit]] gives a proposed transcendental example in three variables.

> **Review.** Checked by Claude, 19 December: no error found; the example and the finite test were also confirmed by machine. See the foot of [[Arithmetic tensor dynamics]].
