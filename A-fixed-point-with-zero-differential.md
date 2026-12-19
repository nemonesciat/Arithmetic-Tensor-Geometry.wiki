*For review · [[What geometry controls transcendence]] · [Appendix I](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/ternary-growth.pdf#page=15)*

The next two tests allow arbitrary cancellations. They use the binary result in the companion note [Rational coefficient growth for binary maps, Section 1](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/binary-growth/binary-growth.pdf). For a regular binary quadratic at an odd prime the coefficient limit is rational. The same proof works over a finite extension of the base field: use uniformizer depth, the finite residue field and compactness of the projective line over that extension. Convert back by dividing by the ramification index. At 2 the binary result applies if there is no rational critical point over the chosen field.

## Projecting to a binary pair

Suppose a regular ternary quadratic has a fixed point with zero projective differential. Move it to $[0:0:1]$ by conjugation over a finite extension. The lift then has the form

$$
 (P(X,Y),R(X,Y),aZ^2+ZL(X,Y)+H(X,Y)),\qquad a\ne0,
$$

since the first two rows have neither a $Z^2$ term nor a term linear in $X,Y$ times $Z$. The binary pair is regular. Otherwise at a common projective root one could solve the third equation in $Z$. The Jacobian is the binary Jacobian times $2aZ+L$. The two binary critical directions are distinct, giving a triangle. Its vertex at the marked point is fixed. This condition holds, for example, when a map in the split normal form fixes the third coordinate point.

After the change of coordinates the input is an invertible linear tuple in the original generic variables. Its first two rows have rank two. An integral unimodular column operation puts their common kernel along the third coordinate by extending a primitive kernel vector to a basis. This preserves all Gauss valuations. The binary starting pair is now an invertible linear change of two generic variables. Its orbit equals a conjugate binary orbit followed by a fixed output change. The latter changes the minimum by a bounded amount.

## An escape alternative

Write $b_n$ for the binary minimum and $z_n$ for the valuation of the third coordinate. A fixed $C$ gives $b_{n+1}\ge 2b_n-C$. Choose an integer $K$ so large that $K>C+|v(a)|$ and that whenever $z_n<b_n-K$, the pure square in the last row strictly dominates the other terms. Such a choice follows by comparing $2z_n+v(a)$ with $z_n+b_n+v(L)$ and $2b_n+v(H)$, using coefficient minima for the forms.

If the inequality occurs once it persists and $z_{n+1}=2z_n+v(a)$ forever after. The normalized limit is then $(z_n+v(a))/2^n$. Otherwise the total minimum stays within $K$ of the binary minimum. Thus the limit is rational whenever the projected binary limit is rational, in particular at every odd prime. The argument allows singular reduction and places no condition on how often the other terms cancel.

Continue to [[A totally invariant line and a binary tail]].

> **Review, Claude, 19 December.** No error found. Status of each check is in the review of revisions 5 and 6 at the foot of [[What geometry controls transcendence]].
