*[[Paper IV Transcendental arithmetic growth in integer spin systems]] · Proposed proof for review*

## Why adding small weights is risky

Changing every forbidden transition to a large multiple of $p$ would be invisible at some fixed precision. The gaps in the clock grow without bound. We need an identity preserved under arbitrarily many iterations.

Instead change basis by a rational matrix $S$ so that physical coordinates are $S$ times the auxiliary coordinates. The new ordered tensor is a scalar multiple of

$$
 S G(S^{-1}x,S^{-1}y).
$$

The inverse and forward changes cancel on every internal edge. The scalar contributes a known rational shift to the limiting valuation. Choose the matrix simultaneously close to two different targets, one real and one local at $p$. For rational targets $a$ locally and $b$ over the reals, $a+(b-a)p^k/(1+p^k)$ suffices as $k$ grows.

## Three spins

The eight-child auxiliary rule of [[Transcendental divisibility of a partition sum]] tolerates changing the unit parts of its starting point and the lifts of the two forms separately in each pair. Over the reals choose limiting lifts giving

$$
 (X_1X_2X_3)^2(X_3^2,X_1^2,X_3^2).
$$

Write $m$ for the mean of the three physical coordinates and $z_i=x_i-m$. Send them to $(m+\epsilon^2 z_1,m+\epsilon z_2,m)$. After applying the limiting rule and undoing the substitution, the first deviation vanishes and the second is $O(\epsilon)$ coefficientwise. The mean tends to $m^8$. Every coefficient of this polynomial is positive. Strict positivity therefore persists in a neighbourhood. The local target places the seed and the final sum in the required valuation classes. Section 4 gives the matrices and the denominator correction.

## Two children

Use the fifteen states for the three stages of [[A binary tree with free boundary]]. The sixteenth coordinate now evolves by $q'=p^H q^2$. The real target makes its outgoing column and its inverse row positive, so a sufficiently large $H$ forces every physical weight positive. Locally that same contribution has high valuation. A single auxiliary output $Y_{11}=X_1^2$ controls the least valuation on every ordered input pair. One scaling makes all the physical weights units. Both properties hold for the same matrix.

For $B=30$ the binary rate is $45+2v_p(16)+\Lambda_{30}$ with $\Lambda_{30}\approx11.75446290872535$. The [exact construction](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/arithmetic-renormalization/positive.py) checks all weights and computes conditional and total valuations through height six modulo $p^{5000}$ at 2, 3 and 5. No physically small couplings are claimed.

See [[How much microscopic information can survive]] for the consequence of every weight being a unit.
