# An irrational divisibility limit

*19 December 2026 · Proposed answer to J2 · [[Divisibility in a contraction tree]] · Independent review requested*

**Claim.** For every prime $p$ there is a regular homogeneous quadratic self-map in three variables whose normalized coefficient valuation is transcendental. The map is given by an integral bilinear tensor evaluated twice on the same input.

## The map

Number the coordinates cyclically and let $s=(1,3,30)$. Take
$$
Q_i(X)=X_i\big(p^{s_i}X_i+p^{s_{i-1}-1}X_{i-1}\big).
$$
If one coordinate of a common zero is zero, the next one vanishes and so do all three. If none vanishes, multiplying the three linear relations would give $p^3=-1$. Thus $Q$ is regular even over the algebraic closure of $\mathbb Q_p$.

Write $F_n=Q^{\circ n}$, with $F_0$ the identity. For a polynomial use the minimum valuation of its coefficients. Put
$$
v_i(n)=v_p(F_{n,i}),\qquad w_i(n)=v_i(n)+s_i,\qquad M_n=\min_i w_i(n).
$$
The limit of $M_n/2^n$ agrees with the desired limit $L_p(Q)$ because the shift changes the minimum by at most 30.

## No hidden cancellation

The exact recurrence is
$$
w_i(n+1)=w_i(n)+\min\{w_i(n),w_{i-1}(n)-1\},\qquad w(0)=s.
$$
To justify it at ties, keep the three polynomials obtained by dividing each coordinate by its own content power $p^{v_i(n)}$ and reducing modulo $p$. They are algebraically independent at step zero. At the next step, dividing by the predicted powers, the new polynomials in the old ones have the forms
$$
Y_i^2,\qquad Y_iY_{i-1},\qquad Y_i^2+Y_iY_{i-1}.
$$
Any triple obtained this way is algebraically independent in indeterminates $Y$. Indeed choose a monomial order. Each leading exponent row is $2e_i$ or $e_i+e_{i-1}$. If any square is chosen, the determinant is the product of the diagonal entries. If all three cross terms are chosen, it is 2. The rows are independent over the rationals, so distinct monomials in the three outputs have distinct leading monomials. This works in characteristic two as well, since exponents are integers. Substitution of the old independent polynomials preserves independence. In particular none vanishes, proving the recurrence by induction.

## A clock with growing gaps

Subtract the minimum from the three shifted values. The first four triples of differences are
$$
(0,2,29),\quad(0,1,30),\quad(0,0,30),\quad(1,0,30).
$$
At the last step the minimum changed from 4 to 7. Rotate the coordinates cyclically to start a phase at $(0,B,1)$ with $B=30$.

For a state $(0,b,c)$ with $b,c\ge1$, the minimum doubles and the new differences are
$$
(0,b-1,c+\min(c,b-1)).
$$
This continues for $B$ steps until $(0,0,C)$. The next step changes the minimum from $M$ to $2M-1$ and gives $(1,0,C)$, which rotates to $(0,C,1)$. Thus the next phase has length $C+1$ including its final switch.

Here is a lower bound on $C$. During the first $h=\lfloor B/2\rfloor$ steps, at step $j=0,\ldots,h-1$ we have $b=B-j$ and $c\ge j+1$ by induction. Also $b-1\ge j+1$. Hence
$$
C\ge 1+\frac{h(h+1)}2.
$$
For $B\ge30$ this exceeds $2B$ and the ratio $C/B$ tends to infinity as $B$ grows. In fact the first two phase parameters are 30 and 332.

## Reading the number

Let $n_j$ be the arrival times at which the minimum falls one short of doubling. They begin $3,34,367$. Each successive gap is the phase parameter plus one. These gaps more than double from this starting sequence (the displayed bound gives $C>2B+1$), and successive gap ratios tend to infinity. Consequently $n_{j+1}/n_j\to\infty$, since the sum of the preceding gaps is at most twice the last of them.

Starting with $M_0=1$, divide the recurrence by the current power of two and sum to get
$$
\boxed{L_p(Q)=1-\sum_{j\ge1}2^{-n_j}.}
$$
The binary expansion of the sum has infinitely many ones and arbitrarily long strings of zeros. This already excludes rationality.

For the stronger conclusion, truncate the displayed expression at $j$ to get $r_j$ with denominator dividing $2^{n_j}$ and error at most $2^{1-n_{j+1}}$. If a nonzero integer polynomial $P$ of degree $d$ vanished at the limit, then for all sufficiently large $j$,
$$
2^{-dn_j}\le |P(r_j)|\le \max_{[0,1]}|P'|\,2^{1-n_{j+1}}.
$$
The first bound follows by clearing denominators and the fact that only finitely many distinct truncations can be roots. The second is the mean value theorem. The bounds contradict the growth of $n_{j+1}/n_j$.

## What remains

The finite test for positivity still holds. Even though the original map has integral coefficients and no projective base point in characteristic zero, the normalized growth value can encode unbounded gaps. The proof uses a cycle of length three. Does an irrational value occur in two variables? Does it occur when the reduction is required to have a specified nonzero nilpotence index? The displayed example reduces to $(0,X_1X_2,0)$, of index two.

**Orbit interpretation.** [[From tree coefficients to orbits]] identifies this limit with the infimum of pointwise limits over primitive vectors in finite unramified extensions.
