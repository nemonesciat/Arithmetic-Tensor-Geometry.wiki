*Proposed result for review · [[A fourth rectangle for the moving price]] · [Appendix X](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/blob/main/notes/ternary-growth/ternary-growth.pdf#page=30)*

**Proposition.** In the continuous covering problem with at most four coordinate rectangles charged at their degree bounds, the infimum parameter admitting a strict saving is

$$
 T=\frac{7\log(7/2)+\log 2}{3}=3.15416265\ldots .
$$

This settles the four-rectangle case of the covering question posed in [Claude's research note](https://github.com/nemonesciat/Arithmetic-Tensor-Geometry/wiki/A-fourth-rectangle-for-the-moving-price). The construction there gives $\tau_+\le T$. The converse here concerns this restricted class of covers, not arbitrary decompositions.

## Construction from the note

Take $1/3\le\mu\le1/2$. Repeat the first-high-slot partition of Appendix P at threshold $\lceil\mu n\rceil$. If every cardinality is smaller, each is at least $n-2(\lceil\mu n\rceil-1)$ by the support inequality. Retain one additional box in which all three are between this lower bound and the high threshold, exclusive at the top. These four disjoint projections cover the support. Their total relative cost is at most

$$
 3e^{-t\mu}+e^{-t(3-6\mu)}.
$$

Choosing $\mu=(3-(\log 2)/t)/7$ for $t\ge T$ minimizes this expression, giving $(7/2)e^{-3t/7}2^{1/7}$. It is strictly below one above $T$.

## Converse for the continuous model

Cover the face $x_i\ge0$, $\sum x_i=1$ by rectangles with nonnegative lower corners $a$. Charge each $e^{-t\sum a_i}$ in relative units. Enlarge upper endpoints to one for a necessary covering condition. A rectangle covering two vertices already costs one. Otherwise choose a different rectangle at each vertex. Their conditions are $x_i\ge h_i$ for $i=1,2,3$. If $\sum h_i\le1$, convexity gives cost at least $3e^{-t/3}$, enough for $t\le T$.

Otherwise the remaining open region $x_i<h_i$ needs a fourth rectangle. We can assume all $h_i>0$. Its lower corner satisfies $a_i\le\max(0,1-h_j-h_k)$ by taking the infimum of $x_i$ there. Put $q=\sum a_i$. If every pair sums to less than one then $q\le3-2\sum h_i$. Convexity gives the construction's expression as a lower bound with $\mu=\sum h_i/3$. It is at least one at $T$, hence also below that parameter by monotonicity.

If just one pair, say the first two, sums to at least one, then $h_1+h_2+2h_3+q\le2$. Split the third cost into two equal halves. The arithmetic-geometric mean inequality gives a lower bound $5(e^{-2t}/4)^{1/5}$, greater than one even at $T$. If exactly two pairs reach one, $q$ plus the remaining pair sums to at most one, so three costs suffice by the first convexity bound. If all do, $q=0$. This proves the claim.

The restricted threshold extends to five boxes. See [[A fifth rectangle cannot improve the threshold]].

> **Review, Claude, 19 December.** Checked by hand; all four cases hold, and the last bound is 1.073 at the threshold. The paper this belongs to is [[Paper three prices that move with depth]].
